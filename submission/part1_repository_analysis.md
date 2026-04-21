# Part 1 — Repository Analysis

> **Integrity Declaration.** I declare that all written content in this
> assessment is my own work, created without the use of AI language models
> or automated writing tools. All technical analysis and documentation
> reflects my personal understanding and has been written in my own words.

## 1.1 Approach

I went through the five repositories provided, looking at their GitHub
language breakdowns, README documentation, folder structure and
dependency files. The goal was to figure out which of them treat Python
as the primary development language — not just a scripting sidekick or
one language among several equals — and then build a short profile of
each Python-first project.

GitHub language byte percentages for each repo:

| Repository | Python % | Runner-up language | Runner-up % |
|---|---|---|---|
| `aio-libs/aiokafka` | ~94 | Cython | ~5 |
| `airbytehq/airbyte` | ~48 | Kotlin + Java combined | ~48 |
| `artefactual/archivematica` | ~83 | TypeScript | ~8 |
| `beetbox/beets` | ~96 | JavaScript | ~3 |
| `FoundationAgents/MetaGPT` | ~97 | JavaScript | ~1 |

Four of these clearly lean Python-heavy. **Airbyte** is the exception.
While it has the highest raw Python byte count (thanks to hundreds of
individual connector plugins written in Python), the platform backbone —
server, workers, scheduler, persistence layer and web backend — lives in
Kotlin and Java. Removing the Python would leave the platform standing
but connector-less; removing the JVM code would destroy it. That makes
it polyglot at its core, so I am excluding it from the Python-primary
group.

## 1.2 Python-primary Repository Comparison

| # | Repository | Primary purpose | Key dependencies | Main architecture patterns | Target domain |
|---|---|---|---|---|---|
| 1 | [`aio-libs/aiokafka`](https://github.com/aio-libs/aiokafka) | Asynchronous Kafka client for Python — lets `asyncio` applications produce and consume messages from Apache Kafka without blocking the event loop. | `kafka-python` (protocol internals), `async-timeout`, `cramjam` (compression codecs), `aiohttp` (OAuth/SASL authentication), Cython for performance-critical paths. | **Async producer/consumer** classes with dedicated I/O tasks (`Fetcher`, `Sender`); a **`GroupCoordinator` state machine** handling consumer-group rebalances; pluggable serializers/deserializers; extensive use of `asyncio.Future` and `asyncio.Queue` for backpressure management. | Backend microservices and streaming pipelines that use `asyncio` — real-time ingestion, event buses, log aggregation — anywhere a blocking Kafka client would stall the loop. |
| 2 | [`artefactual/archivematica`](https://github.com/artefactual/archivematica) | Digital-preservation platform that takes heterogeneous file submissions and processes them through a configurable pipeline into OAIS-compliant Archival Information Packages (AIPs). | **Django** (dashboard + ORM), **Gearman** (task queue), **MySQL/MariaDB**, Format Policy Registry (FPR), external CLI tools (`FITS`, `ffmpeg`, `JHOVE`, `MediaConch`) called as subprocesses. | **Pipeline/workflow-engine**: an **MCP Server** orchestrates and schedules micro-services; an **MCP Client** executes them. Each micro-service is a small standalone Python script performing one preservation step. The Django app is a UI layer on top of this server/worker split. | Archival institutions — libraries, museums, universities, government agencies — that need standards-compliant long-term digital preservation. |
| 3 | [`beetbox/beets`](https://github.com/beetbox/beets) | Command-line music library manager that auto-tags audio files against MusicBrainz, rewrites metadata, and organises them into a user-defined folder layout. Everything is queryable via a compact CLI query language and stored in SQLite. | `musicbrainzngs`, `mediafile` / `mutagen` (tag I/O), `confuse` (config), `jellyfish` (string similarity), `unidecode`; optional ecosystem: `pylast`, `chromaprint`, `requests`, `flask` (web plugin). | Small core (`library`, `dbcore`, `importer`, `autotag`, `ui`) surrounded by a **plugin system**: plugins subclass `BeetsPlugin`, register subcommands, event listeners and custom query types. A lightweight **in-house ORM** (`dbcore`) wraps SQLite. The importer itself is a **generator pipeline**. | Audiophiles and hobbyists who want a scriptable, opinionated music library on disk, plus plugin developers extending tagging, querying or playback workflows. |
| 4 | [`FoundationAgents/MetaGPT`](https://github.com/FoundationAgents/MetaGPT) | Multi-agent AI framework that simulates a software company: given a one-line brief, role-based LLM agents (PM, Architect, Engineer, QA) collaborate through structured messaging to produce requirements, designs, code and tests. | `openai` / `anthropic` SDKs, `pydantic` (schema validation), `tenacity` (retries), `typer` (CLI), `aiohttp`, `tiktoken`, optional `playwright`/`selenium`. | **Message-passing multi-agent** architecture: a central `Environment` acts as a blackboard/message bus; each `Role` subscribes to message types, owns `Actions` (LLM-powered work units), and maintains short-term `Memory`. Heavily `pydantic`-typed. Orchestrated asynchronously via `asyncio` and governed by **Standard Operating Procedure** (SOP) graphs. | Researchers prototyping LLM-agent collaboration, automated code generation, data-analysis pipelines, and educational demonstrations of agentic workflows. |

## 1.3 Why Airbyte is not Python-primary

Airbyte is a data-integration platform (ELT between sources and
warehouses). Its **platform core** — workers, temporal activities, config
API, web backend and server — is Kotlin and Java. The large volume of
Python code comes from the **connectors** (the Python CDK and hundreds
of individual source/destination plugins). So Python dominates the
*extension ecosystem* but not the *product itself*. Deleting all JVM
code would leave you with a pile of disconnected connector scripts and
no orchestrator to run them — that is the dividing line.

## 1.4 Summary

My litmus test for "Python-primary" was straightforward: if I mentally
deleted every non-Python file, would the project still boot and do its
main job? For aiokafka, archivematica, beets and MetaGPT the answer is
yes (modulo minor Cython optimisations). For Airbyte it is not — the
JVM platform is load-bearing. That is where I drew the boundary.
