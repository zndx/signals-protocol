# zndx.foundry.v1 — Foundry on the lattice

**Status:** v1 (2026-12-21), additive. The proto is the contract. This page is who serves it and how a peer calls it.

## One server

The Foundry engine is the only process that registers `zndx.foundry.v1.Foundry`. It does so on its lattice port, beside `zndx.engine.v1.Engine` and OIP. Reflection lists the service there. Lab port `:51051`.

Every other engine compiles this proto and is a client. It does not register the service. A product process talks only to its own engine. That engine dials the Foundry engine and places the call. The Foundry engine is the only process that calls the Foundry API, and the only process that holds the install token.

`Engine/ServerQuery` does not carry these RPCs. The method path is `/zndx.foundry.v1.Foundry/<Method>`.

The product capability on `Engine/Status` stays `ontology`. This package is how a peer uses that capability once the peer is announced.

## Caller

`JoinWorkspace`, `CreateWorkspace`, and `ArchiveWorkspace` require gRPC metadata `x-signals-project`. That value is the project joining or commissioning the facility. Reads forward whatever caller metadata was sent and do not require it. The peer does not send a Foundry token, session cookie, or password.

## Workspace and facility

A workspace is a facility.

| field | meaning | this box |
|---|---|---|
| `slug` | Kerberos location segment | `vista` |
| `display_name` | facility name | `Buena Vista` |
| `status` | `active` or `archived` | `active` |

An empty `GetWorkspace` slug is the peer's home workspace. On this box that workspace already exists: slug `vista`, display name `Buena Vista`.

A project on this facility joins it. `JoinWorkspace` with an empty slug, and `x-signals-project` set to the caller, is that message. Signals Hardware (`signals-hardware`) sends it to add itself to Buena Vista. The Signals project (`signals`) sends the same message to associate itself with the workspace this install already created. Joining again returns the same membership. `ListMembers` reads who has joined. An unknown slug is `NOT_FOUND`. An archived workspace refuses the join.

`CreateWorkspace` is the other message. The Signals instance commissioned with a new facility calls it, with `x-signals-project` of `signals`, and the facility's slug and display name. That instance is creating its own workspace over this protocol. A project that is not that Signals instance gets `FAILED_PRECONDITION` and joins the workspace that already exists. `ArchiveWorkspace` is the same Signals instance, when that facility is decommissioned.

## Helix

`ReadGraph` and `WriteGraph` are the Helix door. The Foundry engine performs the gateway call on the host where that ontology's database runs. A peer on another host dials `:51051` and does not open Helix's port. `body_json` is the Foundry read request or the Foundry load request. The caller does not choose a Helix URL.

`Ask` is one question, the same way: the engine calls the local API, the peer dials this service.

## Models

This service does not host a model and it does not run vLLM.

A flow that needs a completion calls `zndx.engine.v1.Engine/Complete` on the peer whose `Status` lists that capability healthy. The hosting peer runs the model in vLLM on its own process. The Kubernetes pod that runs the flow is admitted by YuniKorn and does not load the weights. Signals Airflow is the clock that starts the flow.

Gaius generates CLT and SAE traces on its own schedule. Foundry harvests the traces a peer has already written. Foundry does not run those extractors.

Gaius serves local decision and extraction models, including Cloudflare models it deploys on that machine. A Metaflow flow calls `Engine/Decide` or the extraction capability on that peer when the run needs them. The call is gRPC. The model stays in the hosting process.

Interactive and near-real-time work may use an external inference API. YuniKorn has a queue for that admission. The flow still asks its own engine, and the engine follows this protocol to the peer that owns the call. Hermes Agent is the example: AgentRTC, through signals-plugins, calls Cerebras. The weights are not in the flow's pod.

## Evolution

Additive inside v1. A break is `zndx.foundry.v2`. Edit the proto in this repository. Engines pick it up by submodule bump and their existing `protoc` run (`-I proto`). Generated stubs in an engine tree are not a second source of truth.
