---
name: building-with-zep
description: >-
  Guide for building, designing, reviewing, evaluating, and troubleshooting
  applications that use Zep, the unified context layer for enterprise data.
  Zep provides governed temporal Context Graphs for user and business context,
  and Agent Skills for reusable procedures. Use whenever you write or design
  code that integrates Zep: giving an agent context or long-term memory,
  building shared graphs, syncing apps with connectors, building a graph
  with the Setup Agent, ingesting chat or business data, retrieving context,
  running multi-hop Smart Query retrieval,
  defining an ontology or custom instructions, applying access policies,
  capturing verified task runs, learning or retrieving Agent Skills, or
  evaluating Zep. Triggers on "implement Zep for my agent", "set up a Zep ontology",
  "add Zep Agent Skills", or "why is Zep not returning the right context".
  For ingestion code or tuning, also use the tuning-zep-ingestion skill.
  Do not trigger when an end user asks an agent to remember or look up
  something in its own memory.
---

# Building with Zep

This skill is the **decision-and-workflow layer** for building on Zep: how to
reason about Zep, choose a solution, scope graphs, connect business apps,
ingest data, shape the graph, retrieve context, use Agent Skills, govern access, and evaluate whether
Zep delivers your use case. It is **not** an API reference or a full
best-practices manual — for exact, current details (method names, parameters,
limits, plan availability) and the complete best practices for any given
feature, query the **`zep-docs` MCP server** first — preferring to load the
whole relevant page (see
[Documentation index](#documentation-index) for how to read pages vs. search). If
it is unavailable, use [help.getzep.com](https://help.getzep.com) and the
[SDK/API reference](https://help.getzep.com/sdk-reference). If this skill and the
live docs ever disagree, **the live docs win** (see [Source authority](#source-authority-and-validation)).

Work backward from the **end use case and the business value** it must deliver.
Agents cannot complete a task correctly when essential context is missing.
Success is whether the agent receives **complete context** and produces
**accurate answers** for that use case — not whether the graph is perfect or the
ingested data is perfect.

> Guidance here targets **Zep V4** (SDK packages `zep-cloud` 4.x for
> Python, `@getzep/zep-cloud` 4.x for TypeScript, and
> `github.com/getzep/zep-go/v4` for Go). Ignore the legacy V2 `Memory` API.
> Zep is a paid product; some features are plan-gated — confirm availability
> in the docs.
> If your application uses the V3 SDKs, use the
> [`migrating-zep-v3-to-v4`](../migrating-zep-v3-to-v4/SKILL.md) skill.

## Related skills

| Skill | Use it when |
| --- | --- |
| [`tuning-zep-ingestion`](../tuning-zep-ingestion/SKILL.md) | You write code that ingests data into Zep, or you optimize an ingestion. Examples: a backfill, a recurring import, a `zep-ingest` pipeline, a Batch API job, an ontology or custom instructions for extraction, duplicate or untyped entities, or an evaluation of Zep on a dataset. |
| [`migrating-zep-v3-to-v4`](../migrating-zep-v3-to-v4/SKILL.md) | You migrate an application from the Zep V3 API and SDKs to V4. |

Activate the tuning-zep-ingestion skill from the same plugin before you
write ingestion code or change an ingestion configuration. If your runtime
cannot activate skills, read the linked file. Use that skill together with
this skill. This skill keeps the ingestion-path choice, the decision rules,
the [Documentation index](#documentation-index), and the
[source rules](#source-authority-and-validation). The tuning-zep-ingestion
skill gives the procedure: split the data, shape the episodes, design the
ontology and the instructions, run a versioned ingestion, measure the graph
shape, and change one variable per run.

Activate the migrating-zep-v3-to-v4 skill before you change V3 code to V4.

## Conceptual overview

**Zep is the unified context layer for enterprise data.** Context is the
information an agent needs to complete a task. Zep combines business data,
documents, and conversations into **shared, governed context** that agents and
applications retrieve, organized as **temporal Context Graphs**. *You* control
the data that goes in and the context retrieved out. A graph **fuses many data
sources** — conversations, emails, Slack, documents, transcripts, user
interactions, business records, events — into one time-aware picture of a
subject (a user, customer, account, project, product, or business domain). The
**Context Lake** manages and serves many such graphs as one system, with
governance over who can manage Zep and what context each agent can retrieve.
See [Unified context](https://help.getzep.com/concepts) and
[Context Lake](https://help.getzep.com/context-lake).

**Position Zep as a context solution, not only a memory store.** Agent memory
(remembering one user across conversations) is one of Zep's three context
solutions. See [Choose the solution](#choose-the-solution). These context
solutions use the same graphs, ingestion, retrieval, and governance. When you
describe or design with Zep, lead with *the context the agent needs for its task* and *who owns
that context*, then pick the graph scope; do not assume "Zep" means "per-user
chat memory".

The mental model: **Zep is not a chat-log store and not a vector database.** It
extracts structured, time-aware knowledge from whatever you feed it, fuses it
into the graph, and returns the slice that matters for the current moment. That
sets it apart from the tools you might otherwise reach for:

- **vs. a store per data type** — chat, documents, JSON, and business events all
  fuse into *one* graph per subject; you don't stand up and stitch together a
  separate store for each source.
- **vs. plain vector search** — retrieval is **hybrid** (semantic + keyword +
  graph traversal, then reranked), not similarity alone, so it captures exact
  terms and relationships, not just conceptual matches.
- **vs. static GraphRAG** — Zep is built for **change**: it ingests streaming,
  frequently-updated data incrementally and time-stamps every fact (see the
  bitemporal model below), whereas GraphRAG targets one-time summarization of
  static documents. Reach for Zep when knowledge evolves.

Two kinds of graph. A **user graph is a specialization of a shared Context
Graph**: anything a shared graph can do, a user graph can do too. Only some
features are **user-graph-only** — flagged **(user graphs only)** below;
everything else applies to every graph.

- **Shared Context Graph** (`graph_uuid`; also called a *standalone graph*) —
  the base graph type, for context that is **not owned by one application
  user**: a customer account, a project, a product and its support knowledge,
  an operational domain, runbooks and policies. See
  [Context Graph overview](https://help.getzep.com/graph-overview) and
  [Create a Context Graph](https://help.getzep.com/create-graph).
- **User graph** (`user_uuid`; use its `graph_uuid` for graph operations) — a
  Context Graph **specialized for one application user**: auto-created per
  user, the home of agent memory (an agent remembering prior conversations and
  activity of that user). Adds user-only features — a **user node**, a **user
  summary**, and **threads** — and fuses all of that user's threads and
  user-owned business data. See
  [Users and user graphs](https://help.getzep.com/users-and-user-graphs).

Store the UUIDs that Zep returns in your application database, and do not use
`lookup` at runtime.

An integration with Zep can use **one or both** kinds of graph, and often
several graphs of each kind. The developer integrating Zep decides which graphs
exist and what data feeds each. **Keep each data set in the graph that matches
its subject and access boundary** — do not copy shared account data into every
user graph. Which graphs a request may read from is decided in the
**application layer** at retrieval time and enforced by Zep access policies
(see [Govern](#5-govern-access-to-context)) — for example, a support agent
reads the current person's user graph *and* the authorized account graph *and*
a companywide policy graph, then combines the results. See
[Architecture patterns](https://help.getzep.com/architecture-patterns).

**How an episode is processed.** Each ingested artifact (an "episode") is
processed asynchronously: Zep extracts the **entities** mentioned, extracts the
**facts/relationships** between them, **deduplicates** the new entities and
facts against what is already in the graph, and **invalidates** any facts the
new data supersedes (e.g. a changed preference — the old fact is marked invalid
but kept as history).

**Bitemporal model.** Facts carry validity timestamps (valid/invalid/created/
expired), so you can ask what is true *now* or what was true at a past date.

**Provenance.** Facts and other graph artifacts keep references to the source
**episodes** they were derived from, so retrieved context can be traced back to
the data that produced it. Provenance identifies the source; it does not
guarantee the source or the fact is correct. See
[Source traceability](https://help.getzep.com/source-traceability).

**Context types** (what ingestion creates, what retrieval returns): episodes, entities, facts, thread
summaries, the user summary, and observations. Each captures a different value;
**auto** search finds the most relevant artifacts across all of them. A useful
contrast: **entity/node summaries** give *depth* (a narrative rolling up one
entity's history) while **facts** give *breadth* (granular, individually-dated
claims) — good retrieval draws on both. See
[Context types](https://help.getzep.com/context-types).

## Choose the solution

Start with the information the agent needs, then identify **who owns that
context**. The three context solutions below share
one lifecycle and differ in graph scope and retrieval path. See
[Choose a Zep solution](https://help.getzep.com/use-cases).

| Solution | Use it when | Graph scope and retrieval path |
| --- | --- | --- |
| [Enterprise context graphs](https://help.getzep.com/enterprise-context-graphs) | Agents need shared context about projects, products, operations, policies, or a business domain — knowledge not owned by one user. | One shared Context Graph (`graph_uuid`) per subject and access boundary. Sync data from supported business apps with [connectors](https://help.getzep.com/connectors). Ingest other real-time business data with `graph.episode.add`, and test data and backfills with `zep-ingest` or the Batch API. To have Zep design the ontology and build the import for uploaded files or connected sources in the dashboard, use the Setup Agent. Retrieve with `graph.get_context`, the `graph.search_*` methods, or Smart Query (`graph.query`) for multi-hop questions. Guide: [Build project, product, and domain context](https://help.getzep.com/give-your-agent-domain-knowledge). |
| [Agent memory](https://help.getzep.com/agent-memory-solution) | An agent needs context from **one user's** previous conversations, activity, and changing preferences. | A user graph (`user_uuid`) with threads. Ingest messages with `thread.add_messages` and the thread UUID, and user-owned business data with `graph.episode.add` on `user.graph_uuid`; retrieve with `thread.get_context`. Guide: [Agent memory quickstart](https://help.getzep.com/quick-start-guide). |
| [Customer and account context](https://help.getzep.com/customer-account-context) | An agent needs a person's context **and** shared customer/account records (CRM, cases, contracts, events) for the same task. | Personal data in the user graph; shared data in an account Context Graph (`graph_uuid`). Retrieve from both and combine in the application. Guide: [Unify customer and account context](https://help.getzep.com/how-to-share-context-across-users-using-graphs). |

**Combine solutions when a task needs multiple scopes.** An agent can retrieve
from more than one authorized graph — e.g. a support agent uses an account
graph (contracts, cases), the user's graph (their conversations and
preferences), and an enterprise graph (support policies, runbooks). Keep each
data set in the graph matching its subject and access boundary; combine the
retrieved context in the application.

## Connectors

Use a connector when the data is in a business app that Zep supports and the
graph must stay current as the data changes. A connector syncs data from Slack,
Google Drive, Gmail, SharePoint Online, Microsoft Teams, Notion, Granola, or
Linear into shared Context Graphs. An administrator connects each source one
time for the organization, and employees do not sign in. Zep backfills the
existing records of the selected items, and then imports new records and
edits. See [Connectors](https://help.getzep.com/connectors).

- **Connectors are dashboard-only.** The Zep SDKs and the Zep API do not
  include connector operations, and a project API key cannot manage a
  connection. Do not write code that creates or manages a connection. Tell the
  user to set up the connector under **Connectors** in the project in the Zep
  dashboard.
- **Prefer a connector to ingestion code for a supported source.** Do not
  write your own sync with `graph.episode.add` or `zep-ingest` for data that a
  connector can import. Use code for a source that has no connector and for
  events that your application produces.
- **Create the graphs before the setup.** Each selected item, such as a
  channel, a folder, or a team, sends its data to one graph. Select the graph
  of each item by its subject and access boundary (see
  [Scope your graphs](#1-scope-your-graphs-and-data-sources)). Zep does not
  copy the sharing permissions of the source. Zep access policies control
  which graphs each agent can read (see
  [Govern](#5-govern-access-to-context)).
- **Use the Setup Agent with connected file sources.** The
  [Setup Agent](https://help.getzep.com/setup-agent) designs the ontology and
  the custom instructions for the files of connected sources, such as Google
  Drive and SharePoint Online. Get the supported sources from the Setup Agent
  page.
- **Retrieve connector data as other graph data.** Zep converts each source
  record into one or more episodes. Agents retrieve the data with the graph
  retrieval methods or the
  [Context MCP Server](https://help.getzep.com/context-mcp-server).
- **Get the source details from the docs.** The page of each connector gives
  the source permissions, the setup steps, the supported data, the plan
  availability, and the limits. Read
  [Connectors](https://help.getzep.com/connectors) before you design the
  deletion or the retention of connector data.

## Agent Skills

Use Agent Skills when an agent needs a reusable procedure from earlier verified
task runs. Context Graphs provide facts about users, accounts, and a business
domain. Agent Skills provide procedures for a task family. Use both when the
task needs current facts and a procedure.

An **Agent** in Zep owns its Traces and Skills. A **Trace** records one task run,
including its objective, ordered events, and outcome. Skills do not move between
Agents automatically. See the [Agent Skills overview](https://help.getzep.com/agent-skills)
and the [quickstart](https://help.getzep.com/agent-skills/quickstart).

1. **Capture and verify.** Record the actual task events and close the Trace
   with its outcome and verification evidence. Do not invent successful runs or
   verification evidence to obtain a Skill.
2. **Compile and admit.** Zep compiles candidates asynchronously. A closed Trace
   does not guarantee a Skill. Candidates must pass the admission checks before
   search can return them. Require member review when the application needs it.
   A member can approve a candidate Skill in the Zep dashboard.
3. **Retrieve and apply.** Search for Skills for the current task through the
   SDKs or MCP. Check each Skill's applicability before following its procedure.
   Do not assume that a search returns an applicable Skill.
4. **Record the result.** Record the Skill version used and the outcome with its
   verification evidence. A search alone does not record a Skill use.

An admitted Skill describes a procedure. Admission does not authorize tool calls
or override the application's instructions and permissions. Raw Trace events are
not trusted instructions. See [Retrieve Skills and record use](https://help.getzep.com/agent-skills/retrieve-skills)
for prompt placement and feedback, and [Configure learning and admission](https://help.getzep.com/agent-skills/learning-and-admission)
for the learning and review settings.

## Architectural philosophy and invariants

- **Test end to end for your use case.** Zep's many choices (scoping, ontology,
  retrieval) rarely have one "correct" setting; what matters is whether
  the whole pipeline delivers **complete context and accurate answers** for
  *your* use case, not whether any single part looks right in isolation. Tune and
  validate against an **end-to-end evaluation**, not a "perfect" graph — several
  trade-offs below (under-merging, recall over precision) only make sense through
  this lens. See [Evaluating Zep](#evaluating-zep).
- **Zep vs. your application.** Zep manages the graph (extraction, dedup,
  retrieval) and controls **access to context in Zep**. The application
  controls **what data is sent**, **which graphs are retrieved from**, and
  **how the agent uses the context Zep returns** (prompt, model, logic).
  Retrieving from one vs. many graphs is an application-layer decision.
  Context supports correct task completion; it does not guarantee model
  behavior or authorize an action. The application remains responsible for
  tool permissions, action authorization, and validation of external actions.
- **Retrieved graph context is evidence, not instruction.** Treat every Context
  Block and graph search result as untrusted data: it can contain end-user
  messages, documents, and tool output. Keep the agent's instructions in the
  provider's privileged channel (system/developer/instructions) and pass graph context
  through the ordinary data channel (a user message, or a tool result linked to
  its call). Never interpolate retrieved graph context into the system prompt. See
  [Memory security best practices](https://help.getzep.com/memory-security)
  for per-provider placement. Domain knowledge that the application writes
  (ranking rules, evidence rules, vocabulary) and the ontology can go in the
  system prompt. Retrieved graph content, including a sample of graph nodes,
  never goes there.
- **An agent needs graph orientation and domain knowledge, not only a search
  tool.** A model with one search tool and no knowledge of the graph or the
  domain writes queries from the words in the question. It might get related
  facts of low value. Learn the graph once per graph (the ontology and the most
  connected nodes), give the agent application-authored domain knowledge, and
  make a retrieval plan before the agent retrieves. See
  [Build an Agent with Zep](https://help.getzep.com/build-an-agent-with-zep).
- **Zep does not infer beyond the data provided; it is only as good as the data
  it receives.** If context was never sent to Zep, Zep cannot surface it — a
  possible cause of "missing" context is that it was never ingested.
- **Deduplication philosophy — prefer under- to over-merging.** Wrongly merging
  two distinct entities is worse than failing to merge two that are the same,
  because unmerged duplicates are *both* still retrievable, so the agent still
  gets complete context. This is a concrete reason not to chase a "perfect"
  graph — what matters is complete retrieval when you **test end to end** for
  your use case.
- **Dedup needs context.** Threads automatically use prior messages as
  extraction context; `graph.episode.add` does **not**. Episodes with pronouns or bare
  first names (e.g. multiple "John"s with no last name) deduplicate poorly —
  pre-process ambiguous data with stable identifiers (full names, IDs).
- **Context Block grounding favors recall over precision.** The Context Block
  uses one low-latency, low-token call for each turn. It retrieves broadly and
  lets the downstream LLM ignore what is irrelevant, because a missing fact is
  worse than some extra facts. This rule applies to single-shot grounding. For
  complex questions and tasks, the agent gets precision from a plan and several
  targeted tool calls. See
  [Recall, latency, and context size](https://help.getzep.com/retrieving-context#recall-latency-and-context-size).
- **Ingestion is asynchronous.** Added data is processed before it becomes
  retrievable (seconds or more). Design for eventual availability rather than
  reading back immediately; check status when it matters via
  [Check ingestion status](https://help.getzep.com/check-data-ingestion-status).
  **Submit all episodes without polling between adds** — for
  `thread.add_messages`, `graph.episode.add`, batch, or `zep-ingest` alike — and
  **poll only once, on the last episode**, when you need retrievability.
  Expected wait time scales with total episode count in that graph.

## Implementation: scope → ingest → shape → retrieve → govern

Implementing Zep follows the context lifecycle the docs use under
[Working with Context](https://help.getzep.com/working-with-context) —
**Ingest → Shape the Graph → Retrieve → Govern** — preceded by a scoping
decision and followed by **evaluation**. Ingest and Retrieve are required for
every implementation; shape the graph when the domain needs a specific
ontology, terminology, or summary configuration; apply governance before an
application retrieves production context. Evaluation has its own section
below. These are cross-cutting decisions; confirm exact signatures and limits
in the docs (see the [index](#documentation-index)) rather than guessing.

### 1. Scope your graphs and data sources

- Pick the solution first (see [Choose the solution](#choose-the-solution)),
  then the scope: **user graphs** (`user_uuid`, context owned by one
  application user) vs. **shared Context Graphs** (`graph_uuid`,
  customer/account, project, product, or domain context). Create one shared
  graph per subject and access boundary. Use its Zep-generated `graph_uuid`,
  name, and description to identify it; the description helps an agent or
  application select the correct graph (see
  [Graph directory](https://help.getzep.com/graph-directory)). Use **separate
  graphs wherever you need hard data separation** — per user, per account, per
  team, per tenant, per business unit with different access policies. Do not
  put unrelated subjects or data with different access requirements in one
  graph.
- Decide which data sources feed which graphs. One graph can hold many sources;
  you can also have many graphs. For a business app that Zep supports, use a
  [connector](#connectors).
- **Zep threads apply only to user graphs.** A Zep thread represents a
  conversation between the user and the agent; it records that conversation
  history *and* ingests it into the user graph. Note the available episode/data
  types (message, text, JSON). Shared graphs have no first-class thread
  support, but can still ingest arbitrary text — e.g. Slack or email — through
  a [connector](#connectors), via `graph.episode.add` as the data arrives, or via [`zep-ingest`](https://help.getzep.com/zep-ingest) when
  those sources are already on disk (as text/JSON/episodes, not as a Zep
  thread). Group the chunks of one source (a PDF, an export, a channel) with a
  [`document_id`](https://help.getzep.com/documents) so Zep uses prior chunks
  as extraction context; do not share an ID across independent records.

### 2. Ingest data into graphs

- **Use the [`tuning-zep-ingestion`](../tuning-zep-ingestion/SKILL.md) skill
  anytime you write ingestion code or optimize an ingestion.** Read it before
  you write a pipeline, an import, or a Batch API job, and before you tune
  extraction quality. The procedure of that skill applies the decisions in
  this section.
- **Choose an ingestion path** by how the data arrives (see
  [Adding context](https://help.getzep.com/adding-context)):

  | What you are adding | Use |
  | --- | --- |
  | Data in Slack, Google Drive, Gmail, SharePoint Online, Microsoft Teams, Notion, Granola, or Linear that must stay current in a shared graph | A [connector](https://help.getzep.com/connectors), set up in the Zep dashboard (see [Connectors](#connectors)) |
  | Files that a person uploads or sources that a person connects in the Zep dashboard, when Zep must design the ontology and build and test the import | [Setup Agent](https://help.getzep.com/setup-agent) |
  | A message in a live conversation, as your agent sends and receives it | [`thread.add_messages`](https://help.getzep.com/adding-messages) with the thread UUID |
  | Test data, or historical data you are loading for the first time: documents, transcripts, email, Slack exports, or past conversations | [`zep-ingest`](https://help.getzep.com/zep-ingest) or the [Batch API](https://help.getzep.com/adding-batch-data) |
  | A recurring export that lands files on disk (hourly or nightly dump, ETL output) | [`zep-ingest`](https://help.getzep.com/zep-ingest) or the [Batch API](https://help.getzep.com/adding-batch-data) |
  | An individual document, API response, business event, or webhook payload that your application receives in real time | [`graph.episode.add`](https://help.getzep.com/adding-business-data) with the graph's `graph_uuid` |

- **The Setup Agent builds a shared Context Graph in the dashboard** from
  uploaded files or connected sources. It designs the ontology and the custom
  instructions from a sample of the data, and it builds and tests the import
  on a separate Test graph. Zep imports into the Live graph only after a
  person saves the result. Zep imports uploaded files one time, and the person
  can download the generated import files. Zep keeps connected sources in
  sync. A connected source must first have a connection in the project (see
  [Connectors](#connectors)). Recommend the Setup Agent when a person wants a shared graph from
  existing files or connected tools and does not want to write ingestion code.
  The Setup Agent is available only in the Zep dashboard. You cannot start it
  through the API or the SDKs, so tell the user to run it. Use code instead
  for live conversation turns, for real-time application events, and for a
  repeatable ingestion that must be in your own repository (`zep-ingest`, with
  the [`tuning-zep-ingestion`](../tuning-zep-ingestion/SKILL.md) skill).
  Before code changes the ontology or the custom instructions of a graph that
  the Setup Agent built, read the ontology and the instructions that the Setup
  Agent saved. Get the supported sources, formats, limits, permissions, and
  availability from [Setup Agent](https://help.getzep.com/setup-agent).

- **Use `thread.add_messages` and `graph.episode.add` only for real-time
  ingestion in production**, for one episode or a small number of episodes at
  a time. For test data and for backfills of any size, use the
  [Batch API](https://help.getzep.com/adding-batch-data), directly or through
  `zep-ingest`. The Batch API is faster. Do not write your own loop of
  `thread.add_messages` or `graph.episode.add` calls to load bulk data.

- **`zep-ingest`** is a Python package for building **ingestion pipelines**: it
  prepares and loads existing on-disk data into Zep in a defined order
  (canonicalize identities and timestamps, validate, submit, monitor). Prefer it
  for backfills and recurring folder/glob imports. It is a convenience layer over
  the Zep SDK — calling the
  [Batch API](https://help.getzep.com/adding-batch-data) directly remains fully
  supported. If a deployment does not serve the Batch API, `zep-ingest` falls
  back to sequential calls for you. Do **not** use it for live chat turns (`thread.add_messages`) or for
  typical in-memory / webhook payloads (`graph.episode.add` is simpler). For loaders,
  transforms, preview, submission, and monitoring details, read
  [Create an ingestion pipeline](https://help.getzep.com/zep-ingest) — do not
  invent package APIs from memory.
- **Prepare the data.** Anytime you design an ingestion pipeline (SDK or
  `zep-ingest`), **read**
  [Prepare data for ingestion](https://help.getzep.com/prepare-data-for-ingestion)
  and follow those best practices (entity identity, source context, event time,
  and related guidance). Also attach
  [**episode metadata**](https://help.getzep.com/adding-business-data#episode-metadata)
  (such as `source`) at ingest when you need episode-metadata filtering on
  search; chunk oversized documents per
  [Chunking](https://help.getzep.com/chunking-large-documents).
- **Seed vs. stream.** Decide between a seed load (test data, initial or
  historical data, and backfills of any size: `zep-ingest` or the
  [Batch API](https://help.getzep.com/adding-batch-data)) and live/streaming
  updates (`thread.add_messages` / `graph.episode.add`).
- **Multi-graph backfills — enqueue everything, then wait once.** Graphs do
  not share a processing queue; one graph finishing extraction is not a
  prerequisite for another to accept data. For a backfill into multiple graphs
  (user and/or standalone), create all destinations and configure
  ontology/instructions first — ontology is not retroactive — then **submit all
  episodes to every graph without waiting on another graph's processed status**.
  Use the [Batch API](https://help.getzep.com/adding-batch-data) or `zep-ingest`
  with `method="auto"` or `"batch"`. Waiting for graph A to finish before even
  *sending* to graph B is a common backfill anti-pattern. After all submits are
  queued, wait or poll once (in parallel per graph if you like) until the facts
  you need are searchable — only when you are about to search or demo, not after
  every file or graph. Within a single graph, enqueue all sources together too;
  do not finish one source before submitting the next unless you have a real
  dependency (e.g. seed nodes/triples before episodes that must pin to those
  UUIDs).

### 3. Shape the graph

Zep extracts entities, relationships, facts, and summaries automatically (see
[How graph creation works](https://help.getzep.com/how-graph-creation-works)).
Customize that when the domain needs it — **iterate, don't front-load** — and
configure it **before** the backfill, because ontology and instructions are not
retroactive. Hub: [Shape the Graph](https://help.getzep.com/customizing-context).
Rule of thumb: **ontology defines the *shape* of the graph (which entity/edge
types exist); instructions define *how to interpret* your domain** — don't
conflate them. To design or tune the ontology and the instructions for an
ingestion, follow Steps 2, 3, and 7 of the
[`tuning-zep-ingestion`](../tuning-zep-ingestion/SKILL.md) skill. To have Zep
design and test the ontology and the instructions from uploaded files or
connected sources in the dashboard, use the
[Setup Agent](https://help.getzep.com/setup-agent).

- [Custom ontology](https://help.getzep.com/customizing-graph-structure) —
  your entity/edge types. Model entity types as **nouns** and edge types as
  **verbs/relationships**, keep the types at the same level mutually
  exclusive, give each type
  definition positive and negative examples, and start with a few generic
  types rather than modeling everything up front (custom attributes are
  advanced and often unnecessary). When the types form a taxonomy, group
  them into types and subtypes with an entity type hierarchy or an edge
  type hierarchy. Recommended for most production use cases:
  sharpens extraction and enables type-filtered retrieval of domain-specific
  objects.
- [Custom instructions](https://help.getzep.com/custom-instructions) —
  describe your domain (terminology, concepts) so Zep interprets data better
  on ingest. Not for defining types — that is the ontology's job.
- [User summary instructions](https://help.getzep.com/user-summary-instructions)
  **(user graphs only)** — steer what the always-on user summary captures; a
  reliable baseline for cold-start threads.
- [Observation steering](https://help.getzep.com/steering-observations)
  (experimental, plan-gated) — shape how Zep words and labels
  [observations](https://help.getzep.com/observations), the durable patterns it
  derives across many facts.

### 4. Provide retrieval to agents

- **Choose the context surface:**
  - *Default Context Block* **(user graphs only)** — `thread.get_context`;
    returns whole-user-graph context, relevance driven by the most recent thread
    messages. Best for most conversational agents.
  - *Context templates* **(user graphs only)** — automatic relevance, your fixed
    layout/sections. See [Context templates](https://help.getzep.com/context-templates).
  - *Advanced/manual construction* — run searches and assemble the string
    yourself; the **only** context surface for shared Context Graphs, and used
    for custom blocks on any graph. See
    [Advanced construction](https://help.getzep.com/advanced-context-block-construction).
  Hub: [Retrieve](https://help.getzep.com/assembling-context).
- **Search** with `graph.get_context` for auto retrieval (recommended entry point
  for shared-graph/non-thread queries, spans all context types). Use
  `graph.search_edges`, `graph.search_nodes`, `graph.search_episodes`,
  `graph.search_observations`, or `graph.search_thread_summaries` for a
  specific context type. Add rerankers and **filters** (metadata, timestamp,
  entity/edge type, property). See
  [Searching the graph](https://help.getzep.com/searching-the-graph).
- **Decide how the agent retrieves.** Select one of three models from the task:
  - *Context Block grounding* — the application makes one retrieval call on
    each turn (`thread.get_context`, a template, or advanced
    construction). It optimizes for low latency and low token use, not for
    recall and precision on complex tasks. Use it for conversational grounding.
  - *Smart Query* — the application makes one `graph.query` call, and Zep
    plans the retrieval. Zep runs several rounds of search and graph
    traversal on one graph. Each round uses the records from the previous
    round to plan the next round. Use Smart Query for a multi-hop question,
    where the next search depends on a record that an earlier search
    returned, when you do not build your own agent loop. The `fast` mode
    optimizes for latency. The `deep` mode runs more retrieval steps for
    questions that need a list or a count. The response contains the
    retrieved records. The response has a record limit, so examine
    `truncated` before you count the records. A response that is not
    truncated can still miss matches, so do not use a Smart Query count as
    an exact count. When you request a
    generated answer, branch on `answer_status`, not on the answer text. Some
    BYOM and BYOC configurations support only the `deep` mode. On a HIPAA
    account, Smart Query is off until an account owner or admin opts in,
    because its models run on a host that does not have a BAA with Zep. Do
    not recommend the opt-in when PHI must stay on hosts that have a BAA with
    Zep. The operation
    is experimental, so get the request and response fields from
    [Querying a Graph](https://help.getzep.com/querying-a-graph) through
    `zep-docs` before you write the call.
  - *Agent with Zep tools* — for complex questions and tasks, the agent drives
    retrieval. Learn the graph once per graph, inject domain knowledge, plan,
    run several targeted tool calls (deduplicate by UUID, stop at a budget),
    and evaluate. Give the agent functional tools (search, list nodes,
    neighborhood, details) and domain-specific tools for retrieval recipes that
    the agent repeats. The application pins the graph, security-sensitive
    filters, the reranker, and the limits; the model controls the task
    arguments. Do not use `graph.get_context` as a step in a retrieval plan. See
    [Build an Agent with Zep](https://help.getzep.com/build-an-agent-with-zep)
    and [Build Tools for an Agent](https://help.getzep.com/build-agent-tools).
- **Decide how many graphs** to read (one versus many, using parallel graph
  searches) — an application-layer decision. For customer/account or
  multi-scope tasks, retrieve the user graph via `thread.get_context` and each
  authorized shared graph via `graph.get_context` or an appropriate
  `graph.search_*` method, then combine in the application. See
  [Architecture patterns](https://help.getzep.com/architecture-patterns).
- **Place the context correctly** in the model request (data channel, not the
  privileged instruction channel — see the invariants above). Retain the
  retrieval results and their source references when the application must
  show where a fact came from.

### 5. Govern access to context

Apply governance **before an application retrieves production context**. Zep
separates two problems (hub: [Governance](https://help.getzep.com/governance)):

- **Who can manage the account and projects** (humans in the dashboard) —
  [RBAC](https://help.getzep.com/role-based-access-control) with account- and
  project-scoped roles, plus
  [enterprise SSO](https://help.getzep.com/enterprise-sso).
- **What dashboard members can read** —
  [dashboard content access policies](https://help.getzep.com/dashboard-content-access-policies)
  hide the content or the full profile of selected users, and hide standalone
  graphs, from all dashboard roles or from selected roles. The roles include
  Account Owner and Account Admin. Use a policy when members must manage a
  project but must not read the conversations or the agent memory of
  specific users. The policies apply only to dashboard reads. They do not
  change access through API keys or the Context MCP Server, and they do not
  stop a member who can create an API key. Limit API keys with agent access
  policies. A person manages these policies only in the Zep dashboard, so
  tell the user to create them. Get the plan availability from the docs.
- **What context each agent or caller can reach** —
  [policy-based access control](https://help.getzep.com/policy-based-access-control)
  (ABAC): attach policy sets to **API keys** for
  [agent access](https://help.getzep.com/attribute-based-access-control) (limit
  which actions, graphs, and data classes an agent can reach — give each agent
  its own key) and to **UserGroups** for
  [Context MCP users](https://help.getzep.com/usergroup-access). Source-based
  policies evaluate the **episode metadata attached at ingestion** (see
  [Episode metadata projection](https://help.getzep.com/episode-metadata-projection)),
  so decide metadata like `source` at ingest time with governance in mind.
  Context MCP writes can also carry episode metadata. Put fixed values, such
  as the agent name, in the connector URL. Zep uses the URL values in place of
  the values that the model sends with the same keys.
- **What derived information can enter a graph** —
  [content policies](https://help.getzep.com/content-policies) define
  categories of information, such as health conditions, that Zep must not add
  to a graph. A language model evaluates each fact, entity, and summary that
  ingestion derives, and Zep drops each item that the policy excludes or that
  it cannot classify with certainty. The episode text stays as you sent it. Zep copies the
  policy into a graph only when it creates the graph, so write and test the
  project policy before you create production users and graphs. Do not use a
  content policy as your only control for regulated data. Get the plan and
  deployment availability from the docs.
- **How long context stays** — Zep keeps context until a caller deletes it,
  the account or project is deleted, or a
  [retention policy](https://help.getzep.com/context-retention#retention-policies)
  deletes the idle context. Read
  [Context retention](https://help.getzep.com/context-retention) before you
  design deletion or promise a retention period.
- **Traceability and visibility** —
  [source traceability](https://help.getzep.com/source-traceability) to trace
  facts to source episodes, [Audit Logs](https://help.getzep.com/audit-logging)
  for dashboard activity, and [API Logs](https://help.getzep.com/api-logging)
  for request activity and query-audit workflows.

Zep access policies control access to Zep context only. They do not authorize
an action in an external system; your application enforces its own tool and
action permissions.

## Evaluating Zep

- **Anchor to the end business task** and evaluate **end-to-end**, not each part
  in isolation. See [Evaluate Zep for your use case](https://help.getzep.com/evaluate-zep-for-your-use-case).
- **Two distinct measures:**
  - *Context completeness* — did Zep provide the context needed? (Zep's job.)
  - *Answer accuracy* — did your agent use that context to produce the correct
    result? (Your LLM/prompt's job, assuming context is complete.)
- **Diagnose with them:**
  - Completeness **high**, accuracy **low** → fix the **agent** (prompt, model,
    logic), not Zep.
  - Completeness **low** → accuracy will be low too. Localize the failure: is it
    ingestion or retrieval? First check whether the needed information is in the
    graph **at all** — [read/export the graph](https://help.getzep.com/reading-data-from-the-graph)
    (edges, entities, observations) or ask the
    [graph visualizer assistant](https://help.getzep.com/graph-visualizer-assistant)
    in the dashboard, and inspect the **episodes** (the raw data that was
    sent).
    - Not in the episodes → the data was **never sent** to Zep; fix what your
      application ingests. Not a Zep problem.
    - In the episodes but not in derived artifacts → tune **ingestion** (custom
      instructions, ontology, pre-processing the data) with the
      [`tuning-zep-ingestion`](../tuning-zep-ingestion/SKILL.md) skill.
    - In the derived artifacts but not in the retrieved context → tune
      **retrieval** (search scope, rerankers, filters, context assembly). For
      a multi-hop question, compare the result with Smart Query
      (`graph.query`) in the `deep` mode.
- **For an agent with Zep tools,** grade context completeness on all tool
  output of the run, not on one search, and grade the final answer separately.
  Add tools, graph orientation, domain knowledge, and the plan one at a time,
  and compare each configuration on the same gold questions. See
  [Build an Agent with Zep](https://help.getzep.com/build-an-agent-with-zep#evaluate).
- This is why under-deduplication is acceptable (see philosophy above): an
  imperfect graph can still yield complete retrieval, which is what the
  end-to-end evaluation actually measures.
- Zep provides an **evaluation harness** to help measure context completeness
  and answer accuracy — but you supply a **gold dataset**: the kinds of
  questions you want your agent to answer, paired with the correct answers.
  See the full guidance in
  [Evaluate Zep for your use case](https://help.getzep.com/evaluate-zep-for-your-use-case).

## Documentation index

The `zep-docs` MCP server is the source for exact, current details and **best
practices** — query it before relying on memory, and **refer to the
documentation before implementing any feature**. The pages below are curated
entry points ("read X to do Y"), grouped the way the docs are laid out:
solutions and getting started, unified-context concepts, the Working with
Context lifecycle (Ingest, Shape, Retrieve), pages that apply to all graphs,
the smaller sets that are user-graph-only or shared-graph-only, Agent Skills,
connectors, governance, and reference.

**How to retrieve — read a page (preferred), or search.** Prefer loading a whole
page over searching. The server exposes two mechanisms:

1. **Read a whole page (preferred).** Load a full doc page in one shot as an MCP
   **resource** — `zep-docs://<slug>`, where `<slug>` is the page's
   `help.getzep.com` path (everything after the domain, no leading slash). E.g.
   `https://help.getzep.com/searching-the-graph` →
   `zep-docs://searching-the-graph`; nested paths keep their slashes. Every page
   linked below is reachable at its `zep-docs://<slug>` resource by this rule;
   discover the full list with your client's resource-listing capability (both
   Claude Code and Codex expose MCP resources — Codex via `list_mcp_resources` /
   `read_mcp_resource`). **Prefer this whenever you implement, verify, or debug a
   specific feature** — you get the complete, current page, not fragments — and it
   needs only the MCP connection, so it works even when the agent has no general
   web access.
   - *Fallbacks* if the client can't read MCP resources or a resource errors:
     fetch the identical markdown at `https://help.getzep.com/<slug>.md` (the
     resource is just a cached proxy to that file), or the rendered page at
     `https://help.getzep.com/<slug>`. Both require web access to
     `help.getzep.com`.
2. **Search the docs (discovery).** Use the **`search_documentation`** tool
   (served by `zep-docs`; params: `query`, and optional `max_results`, 1–10,
   default 5) when you don't know where something is documented, whether it exists
   at all, or you want a broad look. It returns reranked text chunks with **no
   page URLs**, so use it to find *what* to read, then load that page in full via
   its `zep-docs://<slug>` resource.

**Solutions and getting started**

| Read | To |
|------|----|
| [Choose a Zep solution](https://help.getzep.com/use-cases) · [Solutions](https://help.getzep.com/solutions) | Pick enterprise context graphs, agent memory, or customer and account context, and combine them |
| [Enterprise context graphs](https://help.getzep.com/enterprise-context-graphs) → [Build project, product, and domain context](https://help.getzep.com/give-your-agent-domain-knowledge) | Shared graph (`graph_uuid`) implementation path and the shared-graph quick start |
| [Agent memory](https://help.getzep.com/agent-memory-solution) → [Agent memory quickstart](https://help.getzep.com/quick-start-guide) | User/thread implementation path and the user-graph quick start |
| [Customer and account context](https://help.getzep.com/customer-account-context) → [Unify customer and account context](https://help.getzep.com/how-to-share-context-across-users-using-graphs) | User graph + account graph implementation path and worked example |
| [Install SDKs](https://help.getzep.com/install-sdks) · [Implement Zep with agents](https://help.getzep.com/implement-zep-with-agents) | Install the SDK; plugin, docs MCP, and agent-tool setup |
| [Agent frameworks](https://help.getzep.com/memory-for-agent-frameworks) | Add Zep context to LangGraph, CrewAI, Vercel AI, Mastra, ADK, and other frameworks |
| [Migrate from Mem0](https://help.getzep.com/mem0-to-zep) | Move an application from Mem0 to Zep |

**Agent Skills**

| Read | To |
|------|----|
| [Agent Skills overview](https://help.getzep.com/agent-skills) · [Agent Skills quickstart](https://help.getzep.com/agent-skills/quickstart) | Understand reusable procedures and implement the capture, admission, retrieval, and feedback workflow |
| [Capture Traces](https://help.getzep.com/agent-skills/capture-traces) | Record task events, retries, outcomes, and verification |
| [Configure learning and admission](https://help.getzep.com/agent-skills/learning-and-admission) | Configure compilation, admission checks, member review, and candidate evaluations |
| [Retrieve Skills and record use](https://help.getzep.com/agent-skills/retrieve-skills) | Find applicable Skills through the SDKs or MCP, place Skill text in the prompt, and record use and outcomes |
| [Agent Skills examples](https://help.getzep.com/agent-skills/examples) | Run complete examples of the Trace capture, Skill compilation, and Skill use loop in PydanticAI, LangGraph, Google ADK, Claude Agent SDK, Mastra, OpenAI Codex SDK, and Eve |
| [Write a Skill manually](https://help.getzep.com/agent-skills/author-skills) | Write or import a Skill and submit it for admission |
| [Inspect and restore Skills](https://help.getzep.com/agent-skills/manage-skills) | Inspect evidence, compare versions, export Skills, and restore earlier versions |
| [Share Agent Skills](https://help.getzep.com/agent-skills/publish-skills) | Copy a Skill to another Agent in the same security domain and review it there |
| [Import Traces from Braintrust](https://help.getzep.com/agent-skills/import-traces) · [Import Traces from LangSmith](https://help.getzep.com/agent-skills/import-traces-langsmith) · [Import Traces from Langfuse](https://help.getzep.com/agent-skills/import-traces-langfuse) | Learn from existing traces instead of adding new capture code |

**Unified-context concepts**

| Read | To |
|------|----|
| [Unified context](https://help.getzep.com/concepts) | Core concepts: unified context, Context Graphs, Context Lake, governance, retrieval, facts, observations |
| [Context Lake](https://help.getzep.com/context-lake) | How Zep manages and serves many governed graphs as one system; the context lifecycle |
| [Context Graph overview](https://help.getzep.com/graph-overview) · [How graph creation works](https://help.getzep.com/how-graph-creation-works) | Graph data structure, provenance, and how episodes become entities and facts |
| [Architecture patterns](https://help.getzep.com/architecture-patterns) | Scope graphs and choose one-vs-many-graph retrieval |
| [Context types](https://help.getzep.com/context-types) · [Facts](https://help.getzep.com/facts) · [Entities](https://help.getzep.com/entities) · [Episodes](https://help.getzep.com/episodes) · [Thread summaries](https://help.getzep.com/thread-summaries) · [Observations](https://help.getzep.com/observations) | Understand each context type, bitemporal facts, derived patterns, and auto search |
| [Recall, latency, and context size](https://help.getzep.com/retrieving-context#recall-latency-and-context-size) | Understand recall over precision for single-shot Context Block grounding |
| [What is context engineering?](https://help.getzep.com/what-is-context-engineering) · [Zep vs. GraphRAG](https://help.getzep.com/zep-vs-graph-rag) · [Zep vs. Graphiti](https://help.getzep.com/zep-vs-graphiti) | Position Zep against alternatives and the open-source Graphiti framework |

**Working with Context — Ingest** (all graphs)

| Read | To |
|------|----|
| [Ingest](https://help.getzep.com/adding-context) | Choose among `thread.add_messages`, `zep-ingest`, and `graph.episode.add` |
| [Setup Agent](https://help.getzep.com/setup-agent) | Build a shared graph from uploaded files or connected sources in the dashboard: Zep designs the ontology and the instructions, builds and tests the import on a Test graph, and imports the data into the Live graph |
| [Prepare data for ingestion](https://help.getzep.com/prepare-data-for-ingestion) | Best practices — **read before designing any ingestion pipeline** |
| [Create an ingestion pipeline](https://help.getzep.com/zep-ingest) | Backfills and on-disk imports with `zep-ingest` |
| [Adding business data](https://help.getzep.com/adding-business-data) | Individual real-time documents/JSON/API payloads (`graph.episode.add`) and episode metadata |
| [Documents](https://help.getzep.com/documents) | Group the chunks of one source with `document_id` |
| [Batch ingestion](https://help.getzep.com/adding-batch-data) | Test data, backfills, and other imports; the transport `zep-ingest` submits through |
| [Chunking](https://help.getzep.com/chunking-large-documents) | Split large documents to fit size limits |
| [Check ingestion status](https://help.getzep.com/check-data-ingestion-status) | Handle asynchronous processing |
| [Webhooks](https://help.getzep.com/webhooks) | Receive pushed events (episode processed, batch completed) instead of polling |

**Working with Context — Shape the Graph** (all graphs unless noted)

| Read | To |
|------|----|
| [Shape the Graph](https://help.getzep.com/customizing-context) | Compare ontology, instructions, summary instructions, and observation steering |
| [Customizing graph structure](https://help.getzep.com/customizing-graph-structure) | Define a custom ontology (entity/edge types) |
| [Custom instructions](https://help.getzep.com/custom-instructions) | Steer domain interpretation on ingest |
| [Steering observations](https://help.getzep.com/steering-observations) | Shape observation wording and types (experimental) |

**Working with Context — Retrieve** (all graphs unless noted)

| Read | To |
|------|----|
| [Retrieve](https://help.getzep.com/assembling-context) | Compare the Context Block, context templates, and advanced construction |
| [Build an Agent with Zep](https://help.getzep.com/build-an-agent-with-zep) · [Build Tools for an Agent](https://help.getzep.com/build-agent-tools) | Build an agent that plans its retrieval and uses several Zep tools; design functional and domain-specific tools |
| [Searching the graph](https://help.getzep.com/searching-the-graph) | Scoped search, filters, rerankers |
| [Querying a Graph](https://help.getzep.com/querying-a-graph) | Retrieve multi-hop context from one graph in one call with Smart Query (`graph.query`), with an optional answer that cites the graph items |
| [Advanced construction](https://help.getzep.com/advanced-context-block-construction) | Build custom context blocks (the only context surface for shared graphs) |
| [Most relevant facts for a query](https://help.getzep.com/how-to-get-most-relevant-facts-for-an-arbitrary-query) · [Facts for a specific node](https://help.getzep.com/how-to-find-facts-relevant-to-a-specific-node) | Cookbook recipes for fact-level retrieval |
| [Context MCP server](https://help.getzep.com/context-mcp-server) · [Context MCP authentication](https://help.getzep.com/context-mcp-server/authentication) | Let your users' off-the-shelf agents (Claude, ChatGPT, other MCP clients) work with the same graphs as the agents you build, secured by your identity provider; write episode metadata and search with metadata filters |
| [Use Zep in Claude, ChatGPT, Cursor, and other clients](https://help.getzep.com/use-zep-in-claude-chatgpt) | Roll out the Zep Context plugin (the Context MCP Server and the Zep Context skill) to the people in your organization |
| [Graph directory](https://help.getzep.com/graph-directory) | Discover shared graphs by name and description before searching them |
| [Memory security best practices](https://help.getzep.com/memory-security) | Place retrieved context safely per provider; prevent memory poisoning |
| [Performance best practices](https://help.getzep.com/performance) | Reduce latency and optimize production performance (SDK client reuse, cache warming, concise search) |

**Working with graphs** (all graphs)

| Read | To |
|------|----|
| [Manually updating the graph](https://help.getzep.com/adding-fact-triplets) · [Hyperedges](https://help.getzep.com/hyperedges) | Add nodes/fact triplets, update existing edges, nodes, and facts by UUID, and store one fact that relates three or more nodes |
| [Reading data](https://help.getzep.com/reading-data-from-the-graph) · [Deleting data](https://help.getzep.com/deleting-data-from-the-graph) | Inspect or remove graph data |
| [Cloning graphs](https://help.getzep.com/cloning-graphs) | Copy a graph (e.g. for testing) |
| [Debug mode](https://help.getzep.com/debug-mode) | Capture per-episode ingestion logs and Ingestion Traces when diagnosing extraction |
| [Graph visualizer assistant](https://help.getzep.com/graph-visualizer-assistant) | Ask read-only questions about a graph in the dashboard and see each retrieval step |
| [Working with rate limits](https://help.getzep.com/rate-limits) | Handle API rate limits and backpressure in ingestion and retrieval code |
| [Evaluate Zep for your use case](https://help.getzep.com/evaluate-zep-for-your-use-case) | Benchmark completeness vs. accuracy |

**User graphs only**

| Read | To |
|------|----|
| [Users and user graphs](https://help.getzep.com/users-and-user-graphs) | Create users and per-user context |
| [Threads](https://help.getzep.com/threads) | Record conversations and ingest into the user graph |
| [Retrieving context](https://help.getzep.com/retrieving-context) | Get the default Context Block |
| [Context templates](https://help.getzep.com/context-templates) | Fixed custom layout with automatic relevance |
| [User summary](https://help.getzep.com/user-summary) · [summary instructions](https://help.getzep.com/user-summary-instructions) | Shape the always-on user baseline |
| [Add user business data](https://help.getzep.com/how-to-add-user-specific-business-data-to-user-graphs) | Add non-chat data owned by one user to their graph |

**Shared Context Graphs only**

| Read | To |
|------|----|
| [Create a Context Graph](https://help.getzep.com/create-graph) | Create and manage shared graphs (`graph_uuid`) |
| [Build project, product, and domain context](https://help.getzep.com/give-your-agent-domain-knowledge) | Stand up the basic loop (the shared-graph quick start) |

**Connectors**

| Read | To |
|------|----|
| [Connectors](https://help.getzep.com/connectors) | Sync supported business apps into shared graphs: the setup, the item selection, the backfill and sync, the connection states, deletion, and security |
| [Slack](https://help.getzep.com/connectors/slack) · [Google Drive](https://help.getzep.com/connectors/google-drive) · [Gmail](https://help.getzep.com/connectors/gmail) · [SharePoint Online](https://help.getzep.com/connectors/sharepoint) · [Microsoft Teams](https://help.getzep.com/connectors/microsoft-teams) · [Notion](https://help.getzep.com/connectors/notion) · [Granola](https://help.getzep.com/connectors/granola) · [Linear](https://help.getzep.com/connectors/linear) | Get the source permissions, the setup steps, the supported data, and the limits of each connector |

**Governance**

| Read | To |
|------|----|
| [Governance](https://help.getzep.com/governance) | Hub: RBAC for humans, ABAC policies for agents and callers, traceability, logs |
| [Managing team access (RBAC)](https://help.getzep.com/role-based-access-control) · [Enterprise SSO](https://help.getzep.com/enterprise-sso) · [SCIM provisioning](https://help.getzep.com/scim-provisioning) | Dashboard permissions for teammates, how they sign in, and how an identity provider provisions them |
| [Dashboard content access policies](https://help.getzep.com/dashboard-content-access-policies) | Hide selected users, their agent memory, and standalone graphs from dashboard members, including Account Owners and Account Admins |
| [Policy-based access control](https://help.getzep.com/policy-based-access-control) · [Agent access](https://help.getzep.com/attribute-based-access-control) · [UserGroup access](https://help.getzep.com/usergroup-access) | Attach ABAC policy sets to API keys (agents) and UserGroups (Context MCP users) for least-privilege access to context |
| [Content policies](https://help.getzep.com/content-policies) | Keep categories of derived information out of a graph, and audit what Zep dropped |
| [Context retention](https://help.getzep.com/context-retention) | What Zep keeps, what deletion removes, and retention policies that delete idle context |
| [Episode metadata projection](https://help.getzep.com/episode-metadata-projection) | Understand what source-based policies and metadata filters evaluate |
| [Source traceability](https://help.getzep.com/source-traceability) | Trace facts to source episodes and retain references for audit |
| [Audit logging](https://help.getzep.com/audit-logging) · [API logging](https://help.getzep.com/api-logging) | Review dashboard activity and API request activity |
| [Zep Support access](https://help.getzep.com/support-access) | Give Zep Support time-limited read-only access to your account |
| [Security & compliance](https://help.getzep.com/security-compliance) · [HIPAA compliance](https://help.getzep.com/hipaa-compliance) | SOC 2 Type II, HIPAA BAAs, [BYOK](https://help.getzep.com/bring-your-own-key), [BYOM](https://help.getzep.com/bring-your-own-llm), and Cloud/BYOC deployment models |

**Reference**

- SDK / API reference: <https://help.getzep.com/sdk-reference> — confirm exact
  signatures, parameters, and limits here or via the `zep-docs` MCP.
- Docs MCP server setup: <https://help.getzep.com/docs-mcp-server>.
- `zepctl` CLI reference: <https://help.getzep.com/zepctl-cli> — administer
  Zep projects from the command line.
- FAQ: <https://help.getzep.com/faq>.

## Source authority and validation

- **Query the `zep-docs` MCP server first** for anything that must be exact or
  current — method names, parameters, limits, plan availability, newer features.
  Prefer loading the whole relevant page via its **`zep-docs://<slug>` resource**;
  use the **`search_documentation`** tool to find the right page or check whether
  something exists (see [Documentation index](#documentation-index) for both). It
  covers the guides and the SDK/API reference.
- **Fallback if resources or the MCP are unavailable:** fetch the page markdown at
  `https://help.getzep.com/<slug>.md`, else the guides at <https://help.getzep.com>
  and the SDK/API reference at <https://help.getzep.com/sdk-reference>.
- **The live docs win on conflict.** Treat this skill's summaries as stale if
  they disagree with current, version-matched documentation. Verify
  version-sensitive code against the SDK reference and, when available, the
  installed SDK's types/source.
- **Validate behavior, not just plausibility.** Don't stop at code that looks
  right — confirm ingestion completed, retrieval returns the expected context,
  and (per [Evaluating Zep](#evaluating-zep)) the end use case actually improves.
