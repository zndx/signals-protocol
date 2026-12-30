# OIP stream hop

**Status:** additive v1. The service is `zndx.inference.v1.Inference` in
[`proto/zndx/inference/v1/inference.proto`](../../proto/zndx/inference/v1/inference.proto).
It subsumes the KServe `inference.GRPCInferenceService` proto: the same RPCs
and the same message field numbers, plus `ModelStreamInfer`. A
signals-protocol client discovers it on the same gRPC server as
`zndx.engine.v1.Engine`. This page is the frame vocabulary and the routing
rules. Do not add a second streaming RPC, and do not fork the tensor schema.

`ModelStreamInfer` is a bi-directional stream of `ModelInferRequest` and
`ModelInferResponse`. `Engine/Complete` stays the unary capability convenience
and lowers onto the same tensors. A product UI that wants tokens while the
model works holds this stream open on its **local** engine.

## Topology

The Iroh hub and the Signals engine are one node. The opslab engine attaches
to that node over Iroh. Signals is the only party that calls another
engine's signals-protocol implementation. Laptop, Signals, and the hosting
engine speak this one protocol. OIP is `zndx.inference.v1.Inference`, not a
second service.

```
opslab engine
  --Iroh-->  Signals node  --ModelStreamInfer-->  hosting engine  --private HTTP-->  vLLM
```

Frames return on that same stream: the hosting engine writes them, the
Signals node copies them onto the Iroh stream, and the opslab engine reads
them. The hosting engine does not dial the opslab engine. The opslab engine
does not dial the hosting engine.

- The request names a **capability** (`thinking`, `instruct`), never a model
  id and never a vLLM URL.
- The Signals node hosts the capability only when it runs the model.
  Otherwise it forwards. `Status.endpoints` lists hosted capabilities only.
  Empty is honest. No silent substitution (`instruct` is never served as
  `thinking`).
- The hosting engine is the only process that dials vLLM. That URL is
  engine-private and does not appear in `Status`, `ServerQuery`, or a frame.
- vLLM's own token stream stops at the hosting engine. On the wire every
  frame is a `ModelInferResponse`.

## Routing

This is a pairwise query, the Matrix federation shape: one request, one
response, no gossip and no room DAG
([Server-Server API v1.20](https://spec.matrix.org/v1.20/server-server-api/)).
Signals is the server the opslab engine homes to. The hosting engine is the
other server.

Seeds, in order, skipping self: `directory_targets`, `SIGNALS_ENGINE_TARGET`,
then the peer contract. For capability `C`:

1. `Engine/Status` on the seed. Keep it when some `endpoints[]` entry has
   `capability == C` and `healthy`.
2. `ModelReady(C)` on `zndx.inference.v1.Inference` at that engine. A miss
   tries the next seed. Do not call a second inference service.
3. Open `ModelStreamInfer` to that same implementation. Copy every frame
   back onto the stream that arrived from the opslab engine. Do not rewrite
   a foreign host onto the Signals node, and do not give that host to the
   opslab engine.

No healthy peer is `FAILED_PRECONDITION` naming the targets asked. The
Signals node then emits one `progress` frame (`phase=routing`) and relays
every upstream frame unchanged.

`Announce` remains the TTL join hint. It is not the model hop and it is not
written to Atlas.

## Frames

All of these are BYTES tensors on the existing `ModelInferResponse`. A frame
carries one of them. The final frame of a generation carries `completion` and
the full `reasoning_content`.

| tensor | when |
|---|---|
| `progress` | JSON object `{"phase","detail"}`. `routing` is the forwarder. `generating` is the host, before the first token. |
| `reasoning_delta` | the next piece of the thinking trace |
| `text_delta` | the next piece of the answer |
| `completion` | the answer so far, on the final frame |
| `reasoning_content` | the trace so far, on the final frame. Readers also accept `reasoning`. |

`parameters.finish_reason` is set on the final frame:

| value | meaning |
|---|---|
| `stop` | the model finished |
| `length` | the token budget finished |
| `cancelled` | the client sent `control=cancel` |
| `superseded` | the client sent a new prompt while this generation was running |

`parameters.capability` echoes the request. `parameters.model` is the hosted
model id, not a routing key.

## Reverse direction

The client may send another `ModelInferRequest` on the same stream while
frames are arriving.

| request | effect |
|---|---|
| `parameters.control = "cancel"` | the host stops, then a final frame with `finish_reason=cancelled` |
| a new `prompt` or `messages` | the host stops the in-flight generation (`finish_reason=superseded`) and starts this one |

The forwarder does not interpret these. It copies the request upstream.

## Operating profile

The **hosting** engine aligns the profile from the capability
([capabilities.md](capabilities.md)). `thinking` is thinking on, effort
`xhigh`. `instruct` is thinking on, effort `low`. The forwarder does not set
effort and does not name the model.

## Embed

Capability `embed`, and the hosted model id
`mistralai/Mistral-Multimodal-Embed-1B`, are not a generation.
`ModelMetadata` for either name advertises one input and one output:

| tensor | datatype | shape | meaning |
|---|---|---|---|
| `frames` | `BYTES` | `[16]` | sixteen `image/png` frames, one window |
| `embedding` | `FP32` | `[1024]` | one vector |

`properties` repeats that contract: `encoding=image/png`, `frames=16`,
`embedding_dim=1024`. A `video` `BYTES[1]` input and a `completion`
output are the thinking schema. They are not this one.

`ModelInfer` and the final `ModelStreamInfer` frame return the `embedding`
tensor as `FP32` contents. A window that is not sixteen PNG frames is
`INVALID_ARGUMENT`. The caller compares the vector. This hop does not.

## What is not this hop

`WatchWorkload` is the workload-profile stream. `zndx.agent.v1.Agents/Run` is
an agent session. Neither carries model tokens. Product HTTP is not a
substitute for `ModelStreamInfer`.
