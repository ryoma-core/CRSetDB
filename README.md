# CRSetDB

**CRSetDB is a database platform for search, knowledge, and reusable engineering experience.**

The project aims to provide a purpose-built data foundation for CRAI (Cognitive Runtime AI), with the long-term goal of replacing Elasticsearch in CRAI workloads while introducing a dedicated store for validated task experiences.

CRSetDB is designed around one shared database engine that can run as multiple independent instances with different data models, index configurations, and operational policies.

> **Project status: Initial design / early development.**
> The capabilities described below are project goals, not claims about features already implemented. CRSetDB is not production-ready.

---

## Why CRSetDB?

CRAI needs more than a conventional document store.

Its workloads include:

- Large-scale document and code indexing.
- Full-text, metadata, and vector retrieval.
- Hybrid search across lexical and semantic signals.
- Persistent storage for engineering tasks and their outcomes.
- Traceable evidence connecting claims, sources, implementations, and verification results.
- Reusable records of successful and unsuccessful approaches.
- Reliable storage, recovery, and lifecycle management.

Elasticsearch currently provides important search infrastructure for CRAI. CRSetDB explores whether these workloads can be served by a database engine designed specifically around CRAI's requirements, while keeping knowledge retrieval and engineering experience as distinct data responsibilities.

The goal is not simply to wrap an existing search engine. The goal is to build and validate an independent database platform.

## Two Instances, One Engine

CRSetDB is intended to run as two independent instances backed by the same engine.

```text
                         CRAI Runtime
                              |
                 Query / Retrieval / Learning
                              |
                    CRSetDB Client Layer
                              |
                +-------------+-------------+
                |                           |
        CRSetDB Search                CRSetDB Experience
          Instance A                    Instance B
                |                           |
        Knowledge & Workspace        Engineering Experience
                |                           |
                +-------------+-------------+
                              |
                      Shared CRSetDB Engine
                              |
          Storage / Indexing / Query / WAL / Recovery
```

### 1. CRSetDB Search

**Purpose: replace Elasticsearch for CRAI search and knowledge workloads.**

This instance is responsible for documents, source code, chunks, metadata, and retrieval indexes.

Planned capabilities:

- Document and chunk storage.
- Inverted indexes and full-text search.
- BM25-based lexical ranking.
- Metadata indexing and filtering.
- Vector indexing and approximate nearest-neighbor search.
- Hybrid retrieval combining lexical and vector signals.
- Bulk ingestion and index management.
- Aggregations and faceted queries where required by CRAI.
- Persistence, snapshots, and crash recovery.

CRSetDB Search must be evaluated against the Elasticsearch behavior CRAI depends on before Elasticsearch can be retired.

### 2. CRSetDB Experience

**Purpose: store reusable, traceable engineering experience.**

This instance stores structured records of what CRAI investigated, attempted, implemented, and verified.

An experience may contain:

- **Task:** the original objective and requirements.
- **Context:** project, environment, versions, and constraints.
- **Investigation:** explored sources, hypotheses, and findings.
- **Implementation:** changes, commands, and technical decisions.
- **Evidence:** source references, logs, test results, and other supporting material.
- **Outcome:** success, failure, partial success, or unresolved status.
- **Assessment:** verification state, confidence, and review results.
- **Relationships:** links to related tasks, documents, components, and prior experiences.

Both successful and unsuccessful experiences matter. Failed approaches can prevent repeated mistakes, while verified solutions can provide reusable starting points for future work.

Experience records may also become candidates for future supervised fine-tuning or preference-training datasets. Storing an experience does **not** itself train or modify an LLM. Dataset selection, quality control, and model training are separate processes.

## Design Principles

### Shared engine, separate responsibilities

Search and Experience should share core infrastructure without becoming one coupled data model. Each instance can have its own schema, index layout, retention policy, and workload configuration.

### Evidence and traceability

Important engineering conclusions should be traceable to concrete evidence such as source files, document and chunk identifiers, official specifications, command output, or test results.

### Data integrity before performance

Durability, consistency, recovery, and predictable behavior come before performance claims. Performance improvements must be demonstrated through repeatable benchmarks.

### Model independence

CRSetDB should not depend on a specific LLM vendor or model family. Knowledge and experience should remain useful when CRAI changes its underlying model.

### Measurable Elasticsearch migration

Search compatibility, relevance, latency, throughput, resource consumption, and recovery behavior must be measured against representative Elasticsearch workloads. Elasticsearch should not be removed until the migration criteria are met.

## Planned Architecture Areas

| Area | Responsibility |
|---|---|
| Storage Engine | Persistent data layout and storage access |
| Transaction & WAL | Write ordering, durability, and recovery |
| Index Engine | Inverted, metadata, and vector indexes |
| Query Engine | Query planning, execution, and filtering |
| Search & Ranking | Full-text, BM25, vector, and hybrid retrieval |
| Experience Engine | Experience schemas, lifecycle, and retrieval |
| Relationship Layer | Links between documents, evidence, and experiences |
| Instance Management | Independent configuration and operation of instances |
| Observability | Metrics, diagnostics, and performance profiling |

These are architectural areas to be developed and validated. Their final boundaries may evolve as implementation and benchmarking reveal the right abstractions.

## Development Roadmap

The initial development sequence is expected to be:

1. **Baseline audit** — identify the Elasticsearch features, APIs, mappings, queries, and data flows currently used by CRAI.
2. **Core contracts** — define storage, identifiers, schemas, query interfaces, and error semantics.
3. **Storage foundation** — implement persistence, write-ahead logging, recovery, and integrity checks.
4. **Index foundation** — build indexing and metadata filtering.
5. **Full-text search** — implement lexical retrieval and ranking.
6. **Vector search** — implement and evaluate ANN indexing.
7. **Hybrid retrieval** — combine lexical and semantic retrieval.
8. **Experience data model** — define task, implementation, evidence, assessment, and relationship records.
9. **Experience engine** — implement storage, retrieval, and lifecycle operations.
10. **Dual-instance operation** — run Search and Experience independently on the shared engine.
11. **Migration and compatibility** — migrate representative CRAI data and compare behavior with Elasticsearch.
12. **Benchmark and validation** — measure correctness, relevance, latency, throughput, memory use, and recovery.
13. **CRAI integration** — integrate the validated interfaces into CRAI Runtime and its cognitive components.

The roadmap is subject to change as the baseline audit and implementation progress.

## Validation Goals

CRSetDB will be judged by measurable results, not by feature names or architecture diagrams.

Key evaluation areas include:

- Search correctness and relevance compared with the current Elasticsearch baseline.
- Indexing throughput and query latency, including P50 and P95.
- Vector recall and ANN performance.
- Hybrid retrieval quality.
- Memory, disk, and CPU utilization.
- Concurrent read/write behavior.
- Crash recovery and data integrity.
- Experience retrieval usefulness and evidence traceability.
- Operational simplicity when running both instances.

No performance advantage over Elasticsearch is assumed in advance.

## Scope and Non-Goals

CRSetDB is intended to become a database foundation for CRAI, not an LLM or an autonomous agent.

It does not, by itself:

- Train or fine-tune language models.
- Guarantee that stored experiences are correct.
- Replace CRAI's verification and evaluation responsibilities.
- Guarantee compatibility with every Elasticsearch API or plugin.
- Claim production readiness before durability, correctness, and operational behavior have been validated.

## Project Relationship

CRSetDB is developed as an independent project for the CRAI ecosystem.

- **CRAI** — the local-first cognitive assistant and engineering runtime.
- **CRSetDB Search** — the intended search and knowledge data platform.
- **CRSetDB Experience** — the structured engineering experience store.

The database should remain independently testable and reusable, while providing the data capabilities CRAI needs.

---

**Build the data foundation. Preserve the evidence. Make experience reusable.**
