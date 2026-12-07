# AttoLang channel gateway reference architecture v1

**Status: deployment/design draft.** This document defines two deployable shapes for a persistent TCP/WebSocket edge that dispatches short-lived work to Lambda/functions. It is not an executable deployment bundle and the Atto source sketch below is not yet compiler-verified.

## The central split

A client connection must be owned by a live process. A Lambda/function invocation is not that process. Keep the persistent edge separate from ephemeral worker execution.

~~~text
Client
  |
  | persistent TCP / WebSocket
  v
ListenerService (Atto process; supervisor owns bind/accept)
  |
  +-- ConnectionSession actor (one per live client socket)
  |      owns framing, heartbeat, request IDs, ordered writer
  |
  +-- ChannelActor (one per tenant/channel or queue partition)
         owns subscription, authorization, queue bridge and routing
          |
          +--> durable request queue --> ephemeral Worker/Lambda/function
          |                               |
          |<---------- durable reply queue/result topic <----------+
          |
          +--> bounded reply delivery to live session epoch
~~~

A ChannelActor can serve many ConnectionSession actors. Do not create one raw TCP reader/writer per logical request. Do not share a socket between actors. For raw TCP, the session owner serializes access; a registered protocol codec is required before multiplexing multiple logical streams.

## AttoLang source shape

The following is an **illustrative source contract target**, not a claim that all current compilers accept these exact names/signatures. The existing building blocks are Async TCP (spec chapter 26), affine connections/split reader-writer halves, actors, typed ActorGroup/Topic/Subscription and host-owned listener capabilities. Queue and cloud adapters remain explicit host capabilities.

~~~atto
// Supervisor/host creates the listener after NET/TLS/endpoint policy admission.
// Each accepted socket is moved into exactly one ConnectionSession actor.
define actor ConnectionSession as
    // Owns one connection (or the two affine halves produced by split()).
    // Parses a bounded frame, authenticates it, then routes to a ChannelActor.
    suspends receive(SessionMail mail) as
        match mail over
            Connect(socket) ->
                await run_session(socket)
            ChannelReply(reply) ->
                await write_ordered(reply)
            Stop ->
                await close_session()
        end
    end
end

// One logical actor per tenant/channel or partition; many sessions may attach.
define actor ChannelActor as
    suspends receive(ChannelMail mail) as
        match mail over
            ClientRequest(request) ->
                // Admission is durable before the client receives Accepted.
                let accepted = await worker_queue.enqueue_async(
                    request.with_server_minted_scope()
                )
                await reply_to_session(request.session_id,
                                       request.connection_epoch,
                                       Accepted(accepted.request_id))
            WorkerResult(result) ->
                // Ignore results for old connection epochs.
                if session_registry.is_current(
                    result.session_id, result.connection_epoch
                ) then
                    await session_registry.send_bounded(result)
                else
                    await result_store.retain_or_expire(result)
                end
            end
        end
    end
end
~~~

This sketch intentionally omits exact syntax for the future Queue, session registry and host listener capability. Do not replace the missing host adapter with a guest-visible raw socket, queue name, tenant ID or arbitrary URL.

## AWS deployment profile

~~~text
Client -- TCP/TLS --> Network Load Balancer
                         |
                         v
                  ECS/Fargate Atto listener
                         |
             ChannelActor / session registry
                         |
                    SQS request queue
                         |
              SQS event source mapping
                         |
                    Lambda worker
                         |
                SQS reply queue/topic
                         |
                Atto ChannelActor
                         |
                  live session writer
~~~

Use ECS/Fargate or EKS for the always-on raw TCP listener. NLB distributes TCP connections; it does not execute Lambda and does not wake a process that is absent.

Important operational settings:
- AWS documents NLB TCP idle timeout range 60–6000 seconds (default 350 seconds). Align target ENI TCP-established tracking timeout with NLB when increasing it.
- Configure TCP keepalive and application ping/pong below the smallest relevant idle timeout; retain reconnect/resume because network state can still disappear.
- SQS event source mapping owns worker activation. The listener enqueues durable work and never blocks the connection waiting for Lambda cold start.
- Lambda result publication is separate from request acceptance. Use idempotency keys and a durable effect receipt/outbox.
- If using API Gateway WebSocket instead of NLB + Atto session sockets, account for 2-hour maximum connection duration, 10-minute idle timeout, 32 KiB frame and 128 KiB message quotas.

## Google Cloud deployment profile

~~~text
Raw TCP client -- external TCP load balancer --> GKE Atto listener
                                                    |
                                            ChannelActor/session map
                                                    |
                                             Pub/Sub request topic
                                                    |
                                          authenticated push subscription
                                                    |
                                             Cloud Run worker/function
                                                    |
                                              Pub/Sub reply topic
                                                    |
                                         live ChannelActor / session
~~~

Use GKE or Compute Engine behind an external TCP load balancer when arbitrary raw TCP sessions must remain open. A process that scales to zero cannot accept a raw TCP connection or run a pull loop.

For browser/mobile WebSocket workloads where bounded connection age is acceptable, Cloud Run can host the WebSocket endpoint:
- WebSocket requests are subject to the Cloud Run request timeout, currently up to 60 minutes; client reconnect is required.
- Session affinity is best-effort; reconnect may land on another instance.
- Share channel events through an external service such as Redis Pub/Sub or Firestore realtime updates, not another instance's in-memory actor.
- Pub/Sub push can invoke an HTTPS Cloud Run service/function. A success response acknowledges delivery; failures/ack-deadline expiry can cause redelivery. Acknowledge only after the next durable hop has accepted the work.

## Two queue-consumer deployment modes

The Atto ChannelActor can be used in either of two ways:

- **Managed trigger:** Atto publishes to SQS/PubSub. SQS event-source mapping activates Lambda, or Pub/Sub push activates Cloud Run. This is the natural scale-to-zero worker mode.
- **Atto resident puller:** keep one ChannelActor per configured queue/channel/partition alive as a specialized queue listener. It pulls bounded messages, mostly passes them through to the configured Lambda/Cloud Run worker, and routes correlated results to sessions. It needs at least one running dispatcher replica and cannot scale to zero while expected to poll.

For AWS resident pull, the ChannelActor polls SQS and asynchronously invokes the approved Lambda or worker endpoint. Delete the SQS message only after the next hop durably accepts it; async Lambda acceptance is not the business-effect receipt. For GCP resident pull, it pulls Pub/Sub, dispatches to authenticated Cloud Run, and ACKs only after durable worker/request acceptance. Extend visibility/ack deadlines while bounded work is in flight; on known failure release/NACK or allow redelivery.

Keep separate budgets for raw listener replicas and resident queue-dispatcher replicas. A managed API Gateway/Cloud Run WebSocket edge can own the physical session while an Atto resident queue actor stays live elsewhere. Do not run a provider-managed subscription and Atto puller against the same consumer group unless competing consumers are explicitly intended.

## Decision table

| Requirement | AWS fit | GCP fit |
|---|---|---|
| Indefinite raw TCP client sessions | ECS/Fargate or EKS + NLB | GKE or Compute Engine + external TCP LB |
| Bounded browser WebSocket edge | API Gateway WebSocket (2h max) | Cloud Run WebSocket (up to 60m request timeout) |
| Ephemeral request worker | Lambda via SQS event source mapping | Cloud Run function/service via Pub/Sub push |
| Cross-instance fanout | SQS/SNS/EventBridge or Redis service | Pub/Sub / Memorystore Redis / Firestore realtime |
| Always-on Atto channel consumer | ECS/Fargate task | GKE Deployment or always-on service |

## Canonical design and deployment references

- [AttoLang channel gateway specification proposal](https://github.com/atto-lang/atto-spec/pull/586)
- [Shared session/channel gateway contract](https://github.com/atto-lang/atto-common-source/pull/287)
- [22-case platform conformance registry](https://github.com/atto-lang/atto-platform-conformance/pull/1561)
- [AWS Network Load Balancer TCP idle timeout](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/network-load-balancers.html)
- [AWS API Gateway WebSocket quotas](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-execution-service-websocket-limits-table.html)
- [Cloud Run WebSockets](https://docs.cloud.google.com/run/docs/triggering/websockets)
- [Pub/Sub push delivery](https://docs.cloud.google.com/pubsub/docs/push)

## AttoCo deployment companions

- [Connection gateway deployment intent — atto-cloud-control-plane.rs #10](https://github.com/atto-co/atto-cloud-control-plane.rs/pull/10).
- [Network ingress/session policy — atto-network.rs #5](https://github.com/atto-co/atto-network.rs/pull/5).
- [AWS/GCP IaC blueprints — atto-infra #3](https://github.com/atto-co/atto-infra/pull/3).

## Correctness rules

1. Queue admission is not worker completion.
2. Worker completion is not client delivery.
3. A reconnect creates a new connection epoch; old replies must not target the new socket.
4. Duplicate queue delivery is normal; effect idempotency is mandatory.
5. Slow clients stop receiving credits; no unbounded actor-mailbox buffering.
6. Draining a deployment stops new accepts and waits for physical I/O/buffer quiescence.
7. Provider limits are pinned deployment facts, not portable language guarantees.
8. Browser Wasm is normally a client/host-WebSocket profile, not a public raw TCP listener profile.

## Verified foundations and remaining work

Existing Atto foundations include Async TCP and split connections (spec chapter 26), Java VmNioTcpListener / AsyncNioTcp, ActorGroup/typed pub-sub, trusted TCP shared-pool contracts, Java TCP lease ledgers, LLVM native socket/readiness components, .NET TCP pool/lease components, Forge's trusted host SocketBroker and Wasm WebSocket host primitives.

Still required:
- supervisor-owned non-loopback listener admission with TLS and endpoint policy;
- session registry, resume token and connection epoch;
- typed queue request/reply adapter and provider-specific receipts;
- channel-actor source lowering and worker event-source adapters;
- exact guest execution and cross-backend/provider evidence.

Do not interpret host-only socket tests, source fixtures, or registry integrity checks as a running AttoLang gateway.
