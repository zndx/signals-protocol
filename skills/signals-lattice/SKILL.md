---
name: signals-lattice
description: >-
  Integrate a project with the Signals lattice: Metaflow scheduled by
  Signals Airflow on YuniKorn, lineage through RecordLineage, decisions
  through Semantica Record, and data products on shared RustFS. Use when
  adding a flow, an ACP session, a data product, or agent traces to a
  project that speaks signals-protocol.
---

# Signals lattice

The proto in this repository is the contract. A page under
`specification/protocol/` says how to call it. A generated stub is not a
second spec. When an RPC cannot state a fact the project must record,
extend the proto here and keep the change additive inside v1.

Projects on the lattice talk gRPC to each other. A product process dials
its own engine. That engine dials the peer that owns the service. Do not
post to Atlas or to Semantica HTTP from the project.

## Orchestration

The project's Metaflow flow is the procedure. Signals Airflow schedules
it. The pod runs on a YuniKorn queue. `self` fields on a step are the
run's artifacts.

Atlas does not read the Metaflow datastore. Marquez shows what Atlas
stored. After the step has its artifacts, send one OpenLineage run
through `zndx.engine.v1.Engine/RecordLineage` on the signals peer.
`event_json` is the RunEvent. `event_type` matches `eventType`
(`START`, `COMPLETE`, or `FAIL`). See `specification/protocol/engine_grpc.md`.

Name the inputs the step actually read and the outputs it actually
wrote. When a later product consumes those outputs, name that product
in a facet. Do not list it as an output of a run that did not publish it.

## Ontology

Use SDG IRIs. SDG is grounded in CCO. CCO is grounded in BFO. A class or
property the module does not contain is not available to the step.

A Data Element is a complete logical group of slots. A slot may itself
be a Data Element. The group is not one database table; its slots may
map into many third-normal-form tables. A crawled text may state only
some leaves. Ask the extractor for the leaves of the elements chosen
for that text. HermiT applies a class only when the harvest entails it,
and fills a slot only when the applied class entails that slot.

## Decisions

An ACP session that chooses, searches, or assigns writes Semantica
decisions through `zndx.semantica.v1.Decisions/Record` on the semantica
peer. Caller identity is gRPC metadata: `x-signals-project`,
`x-signals-agent`, `x-signals-run-id`, `x-signals-tx-id`. The peer does
not send a Semantica credential. See
`specification/protocol/semantica_grpc.md`.

One session decision uses `https://signals.zndx.org/sdg#DecisionMakingProcess`.
Each choice the session made is a
`https://signals.zndx.org/sdg#DecisionAction` with `caused_by` set to the
decision that led to it and relationship `CAUSED`. A search the session
ran is a decision caused by the choice it informed. The outcome names
what was chosen. Entities are the ontology IRIs of that choice.

## Data products

`product_id` is `{peer}.{domain}.{name}`. Do not reuse another peer's
prefix. `tx_id` is a UUID version 7. Each version is one immutable
object on shared RustFS. The CloudEvent type is
`dev.signals.dataproduct.updated`. The Metaflow artifact and the object
carry the same JSON. Signals owns the warehouse tables. The peer does
not copy them and does not invent an Iceberg table it does not publish.
See `specification/protocol/data_products.md` and
`specification/protocol/tx_id.md`.

The product a person uses is the project's projection. Intermediate
mappings and extractions are products that feed it.

## ACP sessions

One session owns one objective. Give it a directory: the inputs, the
catalog of allowed ontology terms, a task group it may do together or
in sequence, and a checker. The checker is the result. The chat is not.
A tool the session may call, such as a web search, writes its notes
into that directory and becomes a decision. The token for the tool
stays in the environment.

A session that has not been shown to meet its objective is a prototype.
Say so in the module a later agent will read. A failed check leaves the
step open. Do not run the same procedure again when it has already
failed the same way.

## Agent traces

A run is a session with a deliverable. The trajectory is the record of
that session. `zndx.agent.v1` names it: `RunDone.trajectory_uri` is an
ATIF document, and that document is a data product. See
`specification/protocol/agent_grpc.md`. Record the session's decisions
and its lineage run in the same Metaflow run as the trajectory. Do not
keep a second trace store. Surfacing those traces in a workspace is the
job of the project that hosts the workspace, over the same gRPC peers.
