# zndx.semantica.v1 — Semantica on the lattice

**Status:** v1 (2026-12-13), additive. The proto is the contract. This page is who serves it and how a peer calls it.

## One server

The Semantica engine is the only process that registers `zndx.semantica.v1`. It does so on its lattice port, beside `zndx.engine.v1.Engine`, OIP, and `zndx.agent.v1.Agents`. Reflection lists the services there. Lab port `:50751`.

Every other engine compiles these protos and is a client. It does not register the services. A product process talks only to its own engine. That engine dials the Semantica engine (server-to-server gRPC, later the same bytes over iroh) and places the call. The Semantica engine is the only process that calls Semantica HTTP, and the only process that holds a Semantica credential.

`Engine/ServerQuery` does not carry these RPCs. The OIP relay does not either. The method path is the service path in this package, for example `/zndx.semantica.v1.Decisions/Record`.

## Caller

Mutations require gRPC metadata `x-signals-project`. `x-signals-agent`, `x-signals-run-id`, and `x-signals-tx-id` are stored when the caller sends them. Reads forward whatever of those four the caller sent and do not require them. The peer does not send a Semantica API key, session cookie, or password.

## Services

| service | what a peer engine uses it for |
|---|---|
| `Ontology` | Search, entity, SKOS, alignments, SHACL. A table or column is one side of an `OntologyAlignment`; the other side is a class or property (`EntityDetail` domain and range). |
| `Vocabulary` | Schemes, concepts, hierarchy, import. |
| `Graph` | Node, neighbors, path, search, distances. `Watch` is a method on `Graph`. |
| `Decisions` | Record, link, chain, explain, precedents, compliance. |
| `Sparql` | Ask the ontology. |
| `Enrichment` | Extract, link prediction, dedup, reason, merge. |
| `Markdown` | Read or apply the markdown of a context node or an agent memory. |
| `Provenance`, `Temporal`, `Analytics`, `Annotations`, `Memories`, `Transfer`, `Info` | The rest of the Semantica surface, same client, same port. |

IRI fields are strings. The package does not import `zndx/engine/v1/engine.proto`.

## Agenda

`PutAgendaItem` still carries pointers, not document bytes. An attachment whose `uri` is `semantica://markdown/context-node` or `semantica://markdown/agent-memory` names a Semantica resource: `name` is the resource id, `media_type` is `text/markdown; charset=utf-8`, `role` is `materials` or `other`. The engine that opens the item calls `Markdown.Read`. It does not copy the body into object storage.

## Evolution

Additive inside v1. A break is `zndx.semantica.v2`. Edit the proto in this repository. Engines pick it up by submodule bump and their existing `protoc` run (`-I proto`). Generated stubs in an engine tree are not a second source of truth.
