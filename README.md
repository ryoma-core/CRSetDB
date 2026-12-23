# CRSetDB

**CRSetDB is a data-driven Set database platform for search, knowledge, and reusable engineering experience.**

CRSetDB is an independent Rust database project for the CRAI ecosystem. It provides two independent database instances, **Search** and **Experience**, on a shared engine. Search is intended to replace the Elasticsearch workloads currently used by CRAI. Experience stores traceable engineering tasks, investigations, implementations, evidence, outcomes, and reusable experience.

Its defining principle is that developers do not need to predefine every domain category. CRAI analyzes incoming data and supplies classification and relationship information. CRSetDB validates and persists that information, forms and evolves Workspace Sets, maintains relationships, and indexes the resulting data.

> **Project status: architecture and early design.** The capabilities and repository structure below are design targets, not claims that they are implemented or production-ready.

---

## 1. Goals and Responsibilities

CRSetDB is intended to provide:

- A persistent database engine shared by independent Search and Experience instances.
- Data-driven Workspace and Set organization instead of a fixed, manually maintained taxonomy.
- Storage and retrieval for documents, code, assets, metadata, vectors, and structured experience records.
- Hierarchical Set traversal and cross-Set relationship queries.
- Efficient subtree deletion and lifecycle management for temporary retrieval data.
- A common query engine for interactive shell, native Rust SDK, and remote API.
- Runtime startup, readiness, health monitoring, graceful shutdown, and crash recovery.
- Measurable compatibility with the Elasticsearch behavior currently required by CRAI.

**Responsibility boundary:** CRAI Agents and LLMs analyze data and propose semantic classifications and relationships. CRSetDB provides durable storage, validation of structural references, Set and Record management, indexing, query execution, and lifecycle operations. CRSetDB is not an LLM and does not replace CRAI reasoning or verification.

## 2. Two Independent Instances, One Shared Engine

When CRAI starts, CRAI Backend starts or connects to two CRSetDB instances:

1. **CRSetDB Search** — knowledge, source material, and retrieval data.
2. **CRSetDB Experience** — structured engineering experience and evidence.

Both instances use the same foundational engine and Set model, but have independent database files, Workspace data, indexes, configurations, and lifecycle policies.

```text
                         CRAI Runtime
                              |
                        CRAI Backend
                              |
                   CRSetDB Runtime Manager
                       /             \
                      /               \
             Search Runtime       Experience Runtime
             Search Shell         Experience Shell
                  |                     |
             search.crset         experience.crset
                  |                     |
                  +----------+----------+
                             |
                    Shared CRSetDB Engine
                             |
           Set / Relationship / Query / Index / Storage
                             |
                   WAL / Recovery / Files
```

### CRAI Backend responsibilities

CRAI Backend is the lifecycle manager and primary application client when CRSetDB is used by CRAI. It is expected to:

1. Load both instance configurations.
2. Start or connect to Search and Experience runtimes.
3. Wait for recovery and initialization to finish and both instances to report readiness.
4. Initialize CRAI services that depend on database access.
5. Send query and mutation requests to the appropriate instance.
6. Monitor health and operational metrics.
7. Stop both instances gracefully during CRAI shutdown.

Each runtime provides an interactive shell for human operators. CRAI Backend should use the same query interface through a supported native SDK or local IPC/API client. It should not automate keystrokes into a terminal. Shell, SDK, and API must share query semantics and converge on the same Query Engine.

A `.crset` file is persistent database data, not an executable program. Opening it through the CRSetDB CLI or a Windows file association starts a runtime that opens and manages the file.

The working name for the command language is **CRQL**. Its grammar is not yet finalized.

Illustrative syntax only:

```sql
SHOW DATABASE;
SHOW SETS;

SEARCH RECORDS
IN WORKSPACE 'project-alpha'
MATCH content = 'Bevy Animation'
LIMIT 20;

DELETE FROM SET 'set-id'
INCLUDING DESCENDANTS;
```

## 3. Data-Driven Workspace and Set Organization

### Core principle

**Data is analyzed first. Sets are formed from the analysis. The structure evolves as new data and evidence arrive.**

CRSetDB must not assume that users have already created categories such as Rust, Bevy, C++, Asset, or Rendering. These are examples of categories that may be discovered from actual Workspace data, not mandatory top-level categories.

A **Workspace** is the scope in which data is collected, analyzed, organized, indexed, and queried. It may contain source code, documents, assets, logs, metadata, structured records, and other supported data types.

### Division of responsibility

CRAI performs semantic analysis. An Agent or LLM may inspect incoming data and propose:

- What the data represents.
- Which categories or Sets it belongs to.
- Which existing Records or Sets it relates to.
- What metadata and extracted properties should be stored.
- What evidence supports the classification.
- Whether the result is uncertain and needs later analysis.

CRSetDB receives that result and performs database responsibilities:

- Validate Workspace, Set, Record, and relationship references.
- Create or resolve Set identities.
- Store Records and source references.
- Apply memberships and relationships without duplicating the underlying Record.
- Persist classification provenance and metadata.
- Update required indexes.
- Support later reclassification and relationship updates.

CRSetDB must not silently treat an LLM-generated classification as unquestionable truth. It should preserve origin, analyzer/model/version metadata where supplied, confidence or assessment where applicable, and supporting evidence. Uncertain data must be representable without forcing it into a false category.

### Ingestion lifecycle

```text
Source Data
    |
    v
Discovery and Ingestion
    |
    v
Raw Source Preservation
    |
    v
Extraction and Structural Analysis
    |
    v
CRAI Agent / LLM Analysis
    |
    v
Classification and Relationship Proposals
    |
    v
CRSetDB Structural Validation
    |
    v
Set Resolution / Set Formation
    |
    v
Record and Membership Persistence
    |
    v
Relationship and Index Updates
    |
    v
Workspace Available for Query
    |
    +----> Re-analysis when new data or stronger evidence arrives
```

Raw input must be preserved or have a durable source reference. Normalized and extracted representations are derived data and must not silently replace the original source. Reprocessing the same source should not create uncontrolled duplicate Records, Sets, memberships, or relationships.

### Foundational data concepts

| Concept | Responsibility |
|---|---|
| Workspace | Data and lifecycle boundary |
| Set | Logical grouping formed or refined from analysis |
| Record | Stored source item or derived representation |
| Membership | Associates a Record with one or more Sets |
| Relationship | Links Records, Sets, sources, and concepts |
| Evidence | Supports an analysis or relationship |
| Metadata | Source properties and extracted/derived attributes |

A Set is a logical data structure, not necessarily a directory or rigid taxonomy node. A Record may belong to multiple Sets. Memberships and graph relationships must not require duplicating the underlying Record.

### Hierarchy, relationship graph, and indexes

CRSetDB combines three complementary structures:

- **Set hierarchy:** broad-to-specific organization and subtree traversal.
- **Relationship graph:** cross-Set and cross-Record references, dependencies, provenance, and other links.
- **Indexes:** efficient lookup, filtering, ranking, membership resolution, and relationship traversal.

For example, a 3D asset discovered in a Workspace may be classified under an Asset-related Set and related to animation data, a Bevy component, source code, and a rendering subsystem. The Record remains one stored identity even though it has multiple memberships and relationships.

### Workspace evolution

New data and improved analyzers may lead to adding Records to existing Sets, forming new Sets, adding or revising relationships, reclassifying Records, and retaining uncertain classifications for later analysis. Set identity, membership changes, and reclassification must be traceable, repeatable, and protected against uncontrolled duplicates.

## 4. CRSetDB Search

**Purpose: provide CRAI's knowledge and retrieval data platform and, after compatibility validation, replace its Elasticsearch workloads.**

Search stores and indexes source material and derived representations, including:

- Documents and chunks.
- Source code and extracted symbols.
- Assets and asset metadata.
- Logs and structured data.
- Embeddings and vector representations.
- Set memberships, relationships, and source provenance.

Planned capabilities:

- Full-text search and BM25 ranking.
- Metadata filtering and structured queries.
- Vector similarity and approximate nearest-neighbor search.
- Hybrid lexical and vector retrieval.
- Set-scoped and subtree-scoped retrieval.
- Relationship traversal and related-record retrieval.
- Bulk ingestion, updates, and deletion.
- Query explanation and diagnostics.

Search must be benchmarked against the actual Elasticsearch mappings, queries, relevance expectations, and data flows used by CRAI. No performance or compatibility advantage is assumed before measurement.

## 5. Search Deletion and Hierarchy Index

Search must support efficient deletion from any Set, including all descendants, without requiring the application to recursively issue a separate delete for every child Set and Record.

A hierarchy-aware index is required to identify a Set's subtree and associated memberships and Records efficiently. Potential approaches include Materialized Path, a dedicated subtree range index, or another structure selected through workload benchmarks. The exact implementation is not yet decided.

Intended logical operation:

```text
Delete Set (optionally including descendants)
                  |
                  v
         Resolve subtree range
                  |
                  v
       Identify affected memberships
                  |
                  v
          Apply logical deletion
                  |
                  v
       Update search-visible indexes
                  |
                  v
       Background physical reclamation
```

Requirements:

- Identify descendants without an application-level recursive request per node.
- Account for Records with memberships in multiple Sets. Removing one membership must not delete a shared Record that remains reachable through another valid membership.
- Define deletion scope explicitly: Set only, Set plus descendants, memberships, Records exclusively owned by the subtree, or a selected combination.
- Stop exposing logically deleted data according to defined visibility guarantees.
- Permit asynchronous physical space reclamation.
- Make deletion recoverable and observable.

A hierarchy index can reduce the cost of finding the deletion scope, but it cannot make physical deletion of an arbitrary number of Records constant-time. Logical deletion latency and eventual reclamation must be measured separately.

## 6. Search Retrieval and Verification Lifecycle

CRAI retrieves Search Records and uses Agents and LLMs to investigate, reason, and verify them. Retrieval must support repeated verification without repeatedly delivering the same candidate within the same task/session.

The lifecycle of a durable source Record must be separate from the lifecycle of a temporary retrieval candidate.

| Object | Meaning |
|---|---|
| Source Record | Durable document, code, asset, chunk, or knowledge item |
| Retrieval Session | Task-scoped search and processing context |
| Retrieval Candidate | Session-specific reference to a selected Source Record |
| Verification Evidence | Result and supporting evidence produced during verification |

The original Knowledge Record must not be deleted merely because one task has finished processing it. Temporary candidate state can be cleaned without destroying reusable source knowledge.

### Intended lifecycle

```text
Search Query
    |
    v
Create / Resume Retrieval Session
    |
    v
Select eligible Source Records
    |
    v
Register candidates to prevent duplicate delivery
    |
    v
Agent Investigation and Verification
    |
    +---------------------------+
    |                           |
    v                           v
Verified / terminal        Not yet verified
    |                           |
    v                           v
Persist outcome and        Retain candidate state
evidence                   for permitted retry
    |                           |
    +-------------+-------------+
                  |
                  v
        Session / batch completion
                  |
                  v
       Apply configured cleanup policy
                  |
                  v
       Close session or schedule retry
```

### Duplicate prevention

Duplicate prevention is scoped to a task or retrieval session, not globally to a Record. The same knowledge Record may be useful to another task.

A candidate identity should include a scope equivalent to:

```text
Workspace ID + Task / Retrieval Session ID + Record ID
```

The lifecycle must support candidate registration/claim before delivery, duplicate prevention within the applicable scope, processing state and retry information, recovery after runtime interruption, and release or expiration of abandoned claims.

### Cleanup safety and CRAI compatibility

CRSetDB must distinguish cleanup of temporary Retrieval Candidates from deletion of source Knowledge Records.

When a batch or session completes, CRSetDB applies the cleanup behavior requested by CRAI's lifecycle policy. Candidates that must be retried remain addressable until the retry policy says they are terminal or the session is explicitly closed. Temporary candidate entries may then be removed or expired without deleting underlying source Records.

The exact rule for when an unverified candidate is retained, retried, or cleaned up must be confirmed against CRAI's current retrieval implementation. It must not be guessed inside the storage engine. The database needs enough state and operations to faithfully implement that policy.

## 7. CRSetDB Experience

**Purpose: store reusable and traceable engineering experience.**

Experience stores what CRAI investigated, attempted, implemented, and verified. It uses the shared Workspace, Set, Record, Membership, and Relationship foundation while maintaining experience-specific schemas and lifecycle rules.

An experience may include:

- **Task:** objective, requirements, and expected outcome.
- **Context:** Workspace, project, environment, versions, and constraints.
- **Investigation:** sources, hypotheses, experiments, and findings.
- **Implementation:** code changes, commands, and technical decisions.
- **Evidence:** source references, logs, test results, and verification artifacts.
- **Outcome:** success, failure, partial success, or unresolved status.
- **Assessment:** verification state, confidence, and review results.
- **Relationships:** links to relevant knowledge Records, Sets, components, and other experiences.

Both successful and unsuccessful experiences are useful. Storing experience does not itself train or modify an LLM. Any future training dataset curation and model training are separate processes.

## 8. Query Engine and CRQL

The Query Engine is the shared execution layer for both instances. It should support Workspace and Set administration, Record CRUD, Membership and Relationship operations, hierarchy and subtree queries, full-text/metadata/vector/hybrid search, Retrieval Session and Candidate lifecycle operations, query explanation, and diagnostics.

CRQL, SDK requests, and remote API requests map into typed query/command structures. Validation, planning, and execution are shared rather than reimplemented by each interface. The final grammar and transaction semantics will be defined in dedicated specifications.

## 9. Runtime, Storage, and Safety

Each database file must have a clear runtime owner. Initially, each file should have one authoritative writer unless a tested multi-process coordination protocol is implemented.

Required design properties:

- Durable writes and defined transaction boundaries.
- WAL and crash recovery.
- Explicit readiness after recovery and initialization.
- Graceful shutdown and file-handle closure.
- Protection against unsupported concurrent writers.
- Consistent visibility of logical deletion and index updates.
- Recoverable indexing and background reclamation.
- Health, storage, query, and retrieval lifecycle observability.

The deployment mode may use separate processes, an embedded runtime, or a supported combination. The chosen mode must preserve clear file ownership and common query semantics.

## 10. Proposed Rust Repository Structure

This is a proposed logical starting structure, not a statement that these crates or files already exist. Crate boundaries may change after dependency and implementation validation.

```text
CRSetDB/
+-- Cargo.toml
+-- Cargo.lock
+-- rust-toolchain.toml
+-- README.md
+-- LICENSE
+-- .gitignore
|
+-- crates/
|   +-- crsetdb-core/
|   |   +-- Cargo.toml
|   |   +-- src/{lib.rs,error.rs,ids.rs,config.rs,types.rs}
|   |
|   +-- crsetdb-storage/
|   |   +-- Cargo.toml
|   |   +-- src/{lib.rs,database.rs,page.rs,file.rs}
|   |   +-- src/{buffer/,transaction/,wal/,recovery/}
|   |
|   +-- crsetdb-set/
|   |   +-- Cargo.toml
|   |   +-- src/{lib.rs,workspace.rs,set.rs,record.rs,membership.rs,lifecycle.rs}
|   |
|   +-- crsetdb-relationship/
|   |   +-- Cargo.toml
|   |   +-- src/{lib.rs,edge.rs,graph.rs,traversal.rs}
|   |
|   +-- crsetdb-analysis/
|   |   +-- Cargo.toml
|   |   +-- src/{lib.rs,discovery.rs,extraction.rs,classification.rs}
|   |   +-- src/{normalization.rs,provenance.rs,analyzers/}
|   |
|   +-- crsetdb-index/
|   |   +-- Cargo.toml
|   |   +-- src/{lib.rs,hierarchy/,inverted/,metadata/,vector/,relationship/}
|   |
|   +-- crsetdb-query/
|   |   +-- Cargo.toml
|   |   +-- src/{lib.rs,ast/,planner/,executor/,explain/}
|   |
|   +-- crsetdb-search/
|   |   +-- Cargo.toml
|   |   +-- src/{lib.rs,fulltext.rs,ranking.rs,vector.rs,hybrid.rs,deletion.rs}
|   |
|   +-- crsetdb-retrieval/
|   |   +-- Cargo.toml
|   |   +-- src/{lib.rs,session.rs,candidate.rs,cleanup.rs,retry.rs}
|   |
|   +-- crsetdb-experience/
|   |   +-- Cargo.toml
|   |   +-- src/{lib.rs,task.rs,investigation.rs,implementation.rs}
|   |   +-- src/{evidence.rs,outcome.rs,assessment.rs}
|   |
|   +-- crsetdb-runtime/
|   |   +-- Cargo.toml
|   |   +-- src/{lib.rs,instance.rs,manager.rs,lifecycle.rs,health.rs}
|   |
|   +-- crsetdb-crql/
|   |   +-- Cargo.toml
|   |   +-- src/{lib.rs,lexer.rs,parser.rs,commands/}
|   |
|   +-- crsetdb-sdk/
|   |   +-- Cargo.toml
|   |   +-- src/lib.rs
|   |
|   +-- crsetdb-api/
|   |   +-- Cargo.toml
|   |   +-- src/{lib.rs,routes/}
|   |
|   +-- crsetdb-cli/
|       +-- Cargo.toml
|       +-- src/main.rs
|
+-- apps/
|   +-- crsetdb-server/
|   +-- crsetdb-shell/
|
+-- tests/
|   +-- integration/
|   +-- storage/
|   +-- recovery/
|   +-- deletion/
|   +-- retrieval/
|   +-- compatibility/
|   +-- fixtures/
|
+-- benches/
|   +-- ingestion/
|   +-- hierarchy/
|   +-- deletion/
|   +-- fulltext/
|   +-- vector/
|   +-- hybrid/
|   +-- retrieval/
|
+-- docs/
|   +-- architecture/
|   |   +-- overview.md
|   |   +-- set-data-model.md
|   |   +-- workspace-lifecycle.md
|   |   +-- ingestion-pipeline.md
|   |   +-- relationship-model.md
|   |   +-- hierarchy-index.md
|   |   +-- deletion-lifecycle.md
|   |   +-- retrieval-lifecycle.md
|   |   +-- query-engine.md
|   |   +-- runtime-lifecycle.md
|   +-- design-decisions/
|   +-- query-language/
|   +-- operations/
|   +-- compatibility/
|
+-- examples/
|   +-- basic-query/
|   +-- workspace-ingestion/
|   +-- set-traversal/
|   +-- retrieval-session/
|
+-- scripts/
|
+-- workspaces/                 # Runtime data; excluded from Git
    +-- search/
    |   +-- database.crset
    |   +-- wal/
    |   +-- indexes/
    |   +-- manifests/
    +-- experience/
        +-- database.crset
        +-- wal/
        +-- indexes/
        +-- manifests/
```

### Crate responsibilities

| Crate | Responsibility |
|---|---|
| `crsetdb-core` | Shared IDs, errors, configuration, foundational contracts |
| `crsetdb-storage` | Database files, pages, transactions, WAL, recovery |
| `crsetdb-set` | Workspace, Set, Record, Membership, lifecycle |
| `crsetdb-relationship` | Relationship graph and traversal |
| `crsetdb-analysis` | Discovery, extraction, classification, normalization, provenance contracts |
| `crsetdb-index` | Hierarchy, inverted, metadata, vector, relationship indexes |
| `crsetdb-query` | Typed query representation, planning, execution |
| `crsetdb-search` | Search, ranking, hybrid retrieval, deletion orchestration |
| `crsetdb-retrieval` | Sessions, Candidates, duplicate prevention, retry, cleanup |
| `crsetdb-experience` | Experience-specific data structures and operations |
| `crsetdb-runtime` | Instance startup, ownership, readiness, health, shutdown |
| `crsetdb-crql` | CRQL parsing and shell command definitions |
| `crsetdb-sdk` | Native Rust client interface |
| `crsetdb-api` | Remote client interface |
| `crsetdb-cli` | Runtime launcher and shell entry point |

This structure is a starting point, not a requirement to create every crate immediately. Dependencies must remain acyclic. Storage must not depend on CRAI, LLMs, or domain-specific analyzers. Search and Experience reuse foundational engines rather than forking them. Runtime database files, WAL, indexes, and generated Workspace data must not be committed to the source repository; their locations must be configurable.

## 11. Development Roadmap

1. **Repository and CRAI baseline audit** — inspect the repository and document CRAI's actual Elasticsearch APIs, mappings, queries, retrieval flow, and deletion behavior.
2. **Architecture contracts** — define IDs, Workspace, Set, Record, Membership, Relationship, instance configuration, and error semantics.
3. **Storage foundation** — implement database files, transactions, WAL, recovery, and integrity tests.
4. **Set foundation** — implement Workspace, Set, Record, Membership, identity, and hierarchy operations.
5. **Relationship foundation** — implement cross-Set and cross-Record relationships and traversal.
6. **Ingestion contracts** — accept CRAI analysis results, validate them, preserve source provenance, and make ingestion repeatable.
7. **Hierarchy and deletion indexes** — implement and benchmark subtree resolution, logical deletion, index visibility, and physical reclamation.
8. **Query Engine and CRQL** — provide common typed commands for shell, SDK, and API.
9. **Search capabilities** — implement metadata, full-text, BM25, vector, and hybrid retrieval.
10. **Retrieval lifecycle** — implement Session/Candidate state, duplicate prevention, retry, cleanup, and interruption recovery based on CRAI's verified behavior.
11. **Experience instance** — implement experience records and links to Knowledge, Sets, and verification evidence.
12. **Dual-instance runtime** — launch, monitor, and stop Search and Experience independently.
13. **CRAI integration** — connect Backend through the supported query interface and validate real workflows.
14. **Migration and benchmarking** — compare correctness, relevance, latency, throughput, resource use, deletion, and recovery with the Elasticsearch baseline.

## 12. Validation Requirements

**Storage and runtime**
- Data integrity after normal and abnormal shutdown.
- WAL replay and recovery correctness.
- Single-writer enforcement and file ownership.
- Readiness and graceful shutdown behavior.

**Set and ingestion**
- Stable identity and idempotent ingestion.
- Classification provenance and reclassification.
- Multiple memberships without duplicate underlying Records.
- Relationship integrity and traversal correctness.

**Deletion**
- Correct descendant-range identification.
- Correct behavior for Records shared across multiple Sets.
- Search visibility after logical deletion.
- Crash-safe deletion and eventual physical reclamation.
- Benchmarks across shallow, deep, and large Set hierarchies.

**Retrieval lifecycle**
- No duplicate candidate delivery within the defined task/session scope.
- Retry and recovery after interrupted processing.
- Correct distinction between source Record and temporary Candidate.
- Cleanup consistent with CRAI's actual lifecycle policy.
- No accidental deletion of reusable source knowledge.

**Search and migration**
- Search correctness and relevance against Elasticsearch.
- P50/P95 query latency and ingestion throughput.
- Vector recall and hybrid retrieval quality.
- CPU, memory, and disk utilization.
- Compatibility with the CRAI query patterns required for migration.

No performance advantage over Elasticsearch is assumed in advance.

## 13. Decisions Requiring Detailed Specifications

The architecture direction is established, but these implementation details require specifications and baseline inspection:

- Exact Set identity and hierarchy-index representation.
- How CRAI proposes new Sets and how CRSetDB resolves duplicate or conflicting proposals.
- Classification provenance and reclassification rules.
- Record ownership and deletion semantics when a Record belongs to multiple Sets.
- Logical deletion, physical deletion, and reclamation behavior.
- Retrieval Candidate states, claim/lease behavior, retry limits, and session completion.
- Exact cleanup trigger for unverified candidates in the existing CRAI flow.
- Transaction boundaries across Record, Membership, Relationship, and index updates.
- Process/IPC/API deployment mode and concurrency model.
- Final CRQL grammar and public SDK contract.

These decisions must be grounded in actual CRAI behavior where compatibility is required, not invented from assumptions.

## 14. Scope and Non-Goals

CRSetDB is a database platform, not an LLM or autonomous agent. It does not by itself:

- Perform semantic reasoning in place of CRAI Agents and LLMs.
- Guarantee that an LLM classification or stored experience is correct.
- Train or fine-tune a model merely by storing data.
- Replace CRAI's verification responsibility.
- Guarantee compatibility with every Elasticsearch API or plugin.
- Claim production readiness before correctness, durability, recovery, and operational behavior are validated.

---

**Analyze the data. Form the Sets. Preserve relationships. Make knowledge and experience reusable.**
