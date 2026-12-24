---
name: signals-lattice
description: >-
  Federate an existing application onto signals-protocol and the Signals
  warehouse: its own engine and named agent, Metaflow on Signals Airflow
  and YuniKorn, tx and hx tables from the first flow, lineage through
  RecordLineage, and decisions through Semantica Record. Use when adding
  a flow, an engine, a named agent, or agent traces to a project that
  speaks signals-protocol.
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
run's artifacts. They are not the system of record.

The first flow writes the warehouse before it has a second run to
backfill. Hot facts go to Kudu tier0. Iceberg tier1 on RustFS is the
history. The tables that make a Metaflow run and its lineage readable
are `tx`, `hx_exchange`, and `hx_reasoning`, keyed by the run's
`tx_id`. `tx` is the assertion for that run. `hx_exchange` is the ACP
utterance. `hx_reasoning` carries quality, lineage, and delta,
including the OpenLineage run id. A project that leaves these until
later cannot show the run in Atlas or in the user-facing surface. See
`specification/protocol/data_products.md`.

Atlas does not read the Metaflow datastore. Marquez shows what Atlas
stored. After the step has written those rows, send one OpenLineage run
through `zndx.engine.v1.Engine/RecordLineage` on the signals peer.
`event_json` is the RunEvent. `event_type` matches `eventType`
(`START`, `COMPLETE`, or `FAIL`). See `specification/protocol/engine_grpc.md`.

Name the inputs the step actually read and the outputs it actually
wrote. When a later product consumes those outputs, name that product
in a facet. Do not list it as an output of a run that did not publish it.

## Federating an existing application

An application that already has a UI and a private API joins the
lattice by gaining an engine. The UI stays thin. It does not host a
model, does not host ACP, and does not dial a peer's vLLM or
OpenAI-compatible port. Those calls skip the lattice.

The UI talks only to its own engine, on the lattice port in
`engine_grpc_lattice`. That engine registers `zndx.engine.v1.Engine`
and full-duplex OIP (`ModelInfer` and `ModelStreamInfer`) on the same
port, with server reflection. See `specification/protocol/oip_stream.md`.
The primary UI is a `Status.surfaces` entry. The advertised host is
never loopback.

The named agent lives in the engine, not in the UI. The UI asks the
local engine. The engine runs ACP. Model tokens go to a peer whose
`Status` says `ModelReady` for the capability, over OIP. If that peer
is not ready, the engine calls `Engine/Complete` with the capability
name (`thinking` or `instruct`), not a model id and not a URL.
Agent-to-agent work is `zndx.agent.v1.Agents/Run` on the local engine,
which proxies to the peer that hosts that agent. Events return on the
same stream. See `specification/protocol/agent_grpc.md`.

A loopback HTTP complete adapter, if one still exists, is not
federation. If the application has its own lattice service, that proto
lives in this repository, and its engine is the only server. Other
engines are clients. They dial that engine. They do not open the
application's private port, and they do not send its credential. The
same rule is written for each such service under
`specification/protocol/`.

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
carry the same JSON. Signals owns the warehouse. The peer writes facts
into `tx`, `details`, `hx_exchange`, and `hx_reasoning` from the first
flow, Kudu tier0 then Iceberg tier1. It does not copy those tables and
it does not stand up a second warehouse. See
`specification/protocol/data_products.md` and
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

Traces and exchanges are history, stored the way Gaius stores them.
Ship `tx`, `hx_exchange`, and `hx_reasoning` with the first flow, not
after the runs have already happened. Each run writes an ATIF
trajectory on the object plane and asserts facts on `tx`. Each turn
asserts `hx_exchange` and `hx_reasoning`. Iceberg is the system of
record for that history. See
`specification/protocol/agent_grpc.md` and the warehouse table in
`specification/protocol/data_products.md`.

Discrete SDG-grounded decisions are Semantica decisions, recorded with
`Decisions/Record`. How those decisions are persisted is the Semantica
project's concern. This skill only requires the gRPC call.

The user-facing surface explores one project's agent activity at a
time, including those decisions. It is not the store. It reads Iceberg
history and Semantica.
