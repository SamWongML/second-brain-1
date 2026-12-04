# Curated Architecture Blueprint v2 (Post-Debate Final): Polyglot R&D & MCP Second Brain

> **Document Status:** **Curated Architecture Blueprint v2 (Post-Debate Final)** — Battle-tested and pruned through **R3 Multi-Subagent Adversarial Debate** (Rounds 1 & 2 across Systems/DB, Security/Provenance, Polyglot R&D/AI Retrieval, and Pragmatism/UX critics).  
> **Date:** 2026-12-03  
> **Scope:** Design & architecture blueprint only (no production code). Grounded strictly in `docs/01-research-synthesis.md`, verified Gemini API documentation (`decisions-api.md`, `interactions-overview.md`, `pricing.md`, `usage-policies.md`, `logs-datasets.md`, `file-input-methods.md`, `models/gemini-embedding-2.md`, `google-ai-plans.md`, `billing.md`), and `docs/03-adversarial-debate-and-curation.md`.

---

## 1. Architectural Shift: From Candidate v1 Sprawl to Blueprint v2-Curated

Candidate v1 suffered from multi-daemon sprawl (~38.5–50+ GB RAM, 7+ processes/Docker VM, 7 local ML models, 6 local SCIP compiler toolchains), two verified Gemini API spec mismatches (`media_resolution` on `document` blocks; 32K vs. `8,192` token limit on `gemini-embedding-2`), a `store=true` 55-day cloud retention trap, `T2 -> T1` provenance laundering, and a Dec 1, 2026 `$4/$20` Gemini 4 double-billing paradox.

**Blueprint v2-Curated** delivers superior retrieval accuracy, stronger epistemic security, and effortless solo-workstation ergonomics inside **1 static Rust binary + 0 default background daemons/Docker**:

| Dimension | Candidate Blueprint v1 (Pre-Debate) | Curated Blueprint v2 (Post-Debate Final) |
| :--- | :--- | :--- |
| **Processes & Daemons** | 7+ processes (Rust + Python sidecar + Qdrant + FalkorDB Docker VM + Zoekt + 6 SCIP + Lazy LSPs) | **1 static Rust binary** + **0 default daemons/Docker** (ephemeral TTL-reaped `uvx docling` CLI on PDFs) |
| **RAM Footprint (Laptop)** | ~38.5–50+ GB concurrent active (~15+ GB idle) | **~120–180 MB idle / ~0.9–1.4 GB active peak** (`~150–320 MB` in Light Profile) |
| **Authoritative Storage** | 3-way split-brain (`SQLite` + `Qdrant` + `FalkorDB` SSPLv1) | **SQLite WAL** (metadata, `FTS5`, bi-temporal edges, Outbox, SHA-256 chain) + **`.brain/events.jsonl`** + **Rust CSR+CSC PPR** + **`Qdrant Edge`** (or `LanceDB` / `sqlite-vec` `<150K`; standalone `qdrant` binary Profile B `>500K`) |
| **Visual PDFs & Embeddings** | Always-on `ColQwen2.5` (14–24 GB) + `MUVERA` + `jina-code-1.5b` + `Qwen3-0.6B/4B` | `Docling` cropped PNGs + **`gemini-embedding-2` Batch** (`$0.00006/img`, `<=8,192` tok AST chunks) + single TTL-reaped **`Qwen3-Embedding-0.6B`** (`T0_LOCAL_ONLY`/offline) |
| **Stage 1.5 & Stage 2** | Optional Stage 1.5 + `Packed-20` `gemini-decision-1` (`9,660` tok = `$0.000966`/q, `10,352` q/`$10`) | **Lazy-TTL `ort` INT8 Stage 1.5** (`50 -> 8`) + **Trust-Partitioned Pattern B-8** (`6,220–6,570` tok = **`$0.000622–$0.000657`/q**, **`15,220–16,077` q/`$10`**; Light Profile B-15 tie-breaker) |
| **Stage 3 & Interactive MCP** | Invoked `gemini-4-hydrogen`/`argon`/`carbon` inside MCP (`$0.30`/call double-bill) | **`direct_return`** evidence bundle default; headless CLI `gemini-4-hydrogen` (`store=false`); `argon` **REJECTED** |
| **Polyglot Code & Shadow** | `Zoekt` + 6 `scip-*` compilers + `Serena` LSP + brittle `scip_id` PK | In-process Rust **`grep-searcher` + `Tree-sitter` + `ast-grep-core` + `RepoGraph` CSR**; **3-Tier Resilient `logical_symbol_urn`** (`git diff -M -C`); Zoekt/CI-SCIP/LSP opt-in |
| **Security & Governance** | RFC 6962 Merkle + internal proxy + INT8 supervisor; gaps in `store=true`, `T2` bleed, `obsidian eval` | **MVSF (8 Controls):** `store=false`, `T0_LOCAL_ONLY` + DLP Redactor, OS Keychain, ban `obsidian eval`, `T2` Monotonicity triggers, `T1_STAGED` Kanban, HMAC handles, `stdio` zero-OAuth |

---

## 2. Design Principles & Canonical Domain Model

### 2.1 Architectural Principles

1. **Canonical Truth + Tamper-Evident Replay Log:** Human-readable, Git-versioned Markdown (`raw/` + `wiki/verified/` + `wiki/staging/` + Obsidian `.base`/`.canvas`) **plus** an append-only, hash-chained, Ed25519-checkpointed **`.brain/events.jsonl`** ledger form the canonical truth. Deleting SQLite, `Qdrant Edge`/`LanceDB`, and the Rust CSR graph enables **100% deterministic, `$0`-LLM offline rebuilds**.
2. **Zero-Daemon Single-Binary Core with Clean Seams:** Complexity lives inside cohesive Rust **Modules** behind testable **Interfaces** (`VectorStore`, `Reranker`, `CodeEngine`, `ObsidianBridge`, `IngestionAdapter`). Heavy optional adapters (`docling` CLI, standalone `qdrant` binary, `Zoekt`, CI `.scip`, Lazy LSP) snap in without altering core protocols.
3. **Headless-First Obsidian `v1.9–v1.16` Compatibility:** Core reads/writes Markdown, YAML Properties, `.base`, and `.canvas` directly on disk; desktop CLI (`v1.12+`) and Local REST (`127.0.0.1:27124`) remain strictly optional read/navigation adapters with **`obsidian eval` hard-banned**.
4. **Epistemic Partitioning & Bi-Temporal Monotonicity:** Untrusted external inputs (`T2`) are structurally isolated from `T0`/`T1` in storage, retrieval, and `gemini-decision-1` evaluation. `T2` can never auto-promote to `T1` ("corroborated `T2 -> T1`" is banned) and can never close `invalid_at` on `T0`/`T1` facts without human action.
5. **Single-Pass Trust-Partitioned Decision Control & Zero Double-Billing:** Interactive IDE MCP hosts receive ranked, citation-packed evidence (`direct_return`) in `<300 ms` without double-billing `gemini-4-*`.

### 2.2 Canonical Domain Glossary (v2)

| Canonical Term | Precise Domain Meaning |
| :--- | :--- |
| **Raw Episode** | An immutable captured artifact (`raw/web/`, `raw/papers/`, `raw/voice/`, `raw/shell/`) hashed (`SHA-256`) at ingress and protected (`0444`/Git lock); never edited by agents. |
| **Compiled Wiki Note** | An Evergreen Markdown note in **`wiki/verified/`** (`T0`/`T1` trusted knowledge) or **`wiki/staging/`** (`T1_STAGED` agent draft awaiting human drag-to-verify in Obsidian `v1.14` Kanban). |
| **Trust Tier** | Authoritative provenance classification: **`T0_LOCAL_ONLY`** (sensitive local R&D code/secrets; **hard-blocked from all cloud APIs**), **`T0`** (human-authored ADRs, verified local commits), **`T1`** (human-approved `wiki/verified/` syntheses), **`T1_STAGED`** (agent digests from `T2`, excluded from authoritative truth), **`T2`** (quarantined external clips/emails/Slack/external repos). |
| **Taint Label** | Security state attached to records: `CLEAN`, `UNTRUSTED_EXTERNAL`, or `SECRET_REDACTED_FAIL`. |
| **Bi-Temporal Fact** | A relationship stamped with **Valid Time** (`valid_at`..`invalid_at`, `NULL` = active) and **Ingestion Time** (`in_at`), governed by SQLite **Trust-Tier Monotonicity** triggers. |
| **Canonical Event Log (`.brain/events.jsonl`)** | Hash-chained, daemon-owned append-only ledger (mirrored read-only to Git) recording every `bi_temporal_edges` insert/invalidation, `HUMAN_ELICITATION` promotion, and `deleted_at` tombstone with periodic Ed25519 checkpoints. |
| **Decision Shadow (`logical_symbol_urn`)** | Resilient causal trace anchoring code symbols via `repo_id + ast_qualified_path + ast_structural_signature_hash` + `git diff -M -C` rename lineage (`RENAMED_FROM`/`SPLIT_INTO`) to ADRs/RFCs (`governs`), commits/Lore trailers (`Constraint:`/`Related:`/`Rejected:`), and CI benchmark metrics (`measured_by`). |
| **Scoped `AER-1` Receipt** | An **Ed25519-signed** provenance record (signing key in OS Keychain) reserved strictly for **external side-effectful MCP calls** and **human promotion / `.brain/events.jsonl` checkpoints**, complementing SQLite's internal SHA-256 hash chain. |

---

## 3. Curated Polyglot Backend Tech Stack (v2 Final)

| Layer | Curated v2 Choice | License | Why Curated Over v1 (R3 Debate Resolution) |
| :--- | :--- | :--- | :--- |
| **Single-Binary Core & MCP Gateway** | **Rust** (`tokio` + **`rmcp` v3.x** + `reqwest` + `ort` INT8 + `notify`) | MIT / Apache-2.0 | Eliminates persistent Python `mcp` v2.x sidecar, IPC tensor copies, GIL, and PyTorch arena bloat; Rust calls Gemini REST directly (`<1 ms`) and manages lazy-TTL `ort` sessions. |
| **Authoritative Ledger, FTS, Bi-Temporal & Outbox** | **SQLite (WAL mode)** + **`FTS5`** + **`.brain/events.jsonl`** | Public Domain / MIT | Single ACID commit domain for metadata, exact identifier `FTS5`, `[[wikilink]]`/RepoMap cache, bi-temporal edges + monotonicity triggers, `index_outbox`, SHA-256 `audit_log`, and `decision_cache`. |
| **Bi-Temporal & Multi-Hop Graph Engine** | **In-Process Rust Bidirectional CSR+CSC PPR** (`petgraph` + `ArcSwap<CsrGraph>`) | MIT / Apache-2.0 | **Replaces FalkorDB (`SSPLv1`, Docker/Redis) & Graphiti runtime.** Executes HippoRAG 2 dual-node + RepoGraph PPR in `1–5 ms` (`<=2M` edges) with in-loop `invalid_at`/trust bitmasking. *(Opt-in MIT `LadybugDB` adapter behind seam.)* |
| **Vector & Sparse Hybrid Store (`Module 3` Seam)** | **Profile A (Default, `<500K`):** **`Qdrant Edge`** (`qdrant-edge` Rust crate) *(or `Embedded LanceDB` adapter; `sqlite-vec` `<150K`)*<br>**Profile B (Opt-In `>500K` / `MUVERA`):** Standalone **`qdrant` v1.17+** binary (`127.0.0.1` + API key) | Apache-2.0 | Eliminates Qdrant daemon tax (`1.5–4 GB`) for 95% of solo devs once `ColQwen2.5+MUVERA` is pruned. `Qdrant Edge` avoids Arrow/DataFusion compile bloat, supports native pre-RRF `Filter`, and snapshots losslessly to Profile B. |
| **Document Parsing (PDF/DOCX)** | **Ephemeral `uvx docling` CLI** (spawned on-demand via SEP-1686 Task, TTL-reaped) | MIT | `0 MB` idle RAM; exports layout-aware Markdown/tables + cropped diagram PNGs (`raw/papers/`). |
| **Embeddings (`embedding_space_id` Partitioned)** | **Default Online:** **`gemini-embedding-2` Batch** (`<=8,192` tok AST/MD chunks + `$0.00006/img` diagrams) & `gemini-embedding-001`<br>**`T0_LOCAL_ONLY` / Offline:** Single lazy-TTL **`Qwen3-Embedding-0.6B`** (`ort`/MLX INT4/INT8) | Managed / Apache-2.0 | Fixes v1's 32K `gemini-embedding-2` spec bug (`8,192` tok limit); drops `jina-code-embeddings-1.5b` and always-on `ColQwen2.5` (`14–24 GB` saved). |
| **Stage 1.5 Local Cross-Encoder** | **Always-On Lazy-TTL `ort` INT8** (`Qwen3-Reranker-0.6B` INT4/INT8 `~480–850 MB` or `BGE-Reranker-v2-M3` INT8 `~720 MB`, `0 MB` idle; `FlashRank` `~80–140 MB` on 8 GB) *(Ablation tie-breaker vs Light Pattern B-15)* | Apache-2.0 / MIT | Trims Top-50 → Top-8 locally with proven BEIR/CoIR base, cutting `gemini-decision-1` cost **32.0%–35.6%**, eliminating `T2` bleed, and preserving offline/`T0_LOCAL_ONLY` capability. |
| **Stage 2 Decision Control Plane** | **`gemini-decision-1`** (`POST /v1beta/decisions`) via **Trust-Partitioned Pattern B-8** (`$10/mo` AI Pro credit bridge) | Managed Paid Tier 1 | Isolated per-candidate `score` calls (`T2` XML-nonce + `contains_instruction_injection` `noul`), `T0/T1`-only Top-5 routing, pre-rendered PNG `resolution="low"`, immediate `files.delete()`: **`$0.000622–$0.000657`/q** (`15,220–16,077` q/`$10`). |
| **Stage 3 Synthesis** | **MCP Default:** **`direct_return`** (`direct_evidence_bundle`)<br>**Headless CLI/Batch:** **`gemini-4-hydrogen`** (`$0.75/$3.75` Batch/Flex, hardcoded **`store=false`**); `carbon` (`$4/$20`) opt-in `--deep-carbon` | Managed Paid Tier 1 | Solves Dec 1, 2026 `$4/$20` `carbon`/`argon` double-billing paradox; **`gemini-4-argon` REJECTED**. |
| **Polyglot Code Intelligence** | **Core:** In-process Rust **`grep-searcher` + `Tree-sitter` + `ast-grep-core` + `RepoGraph` CSR**<br>**Opt-In Adapters:** `Zoekt` (`>=50` repos), CI `.scip` consumer, Lazy `Serena` LSP (`max_live_lsp = 1–2`, 120s TTL) | MIT / Apache-2.0 | Zero daemon/toolchain fragility; works on dirty uncommitted buffers; avoids duplicating IDE LSPs (`2–6 GB` `rust-analyzer`). |
| **Human Knowledge IDE & Capture** | **Obsidian `v1.9–v1.16`** (disk-first `.base` Kanban/Table/Maps + `.canvas` + Web Clipper + `v1.15` Quick Capture voice + Sync watcher) | Open formats / Proprietary client | Frictionless 1-drag `Staging_Review.base` promotion (`T1_STAGED -> T1`), `Recent_Clips.base` instant visibility, `human_modified_at` protection, zero `obsidian eval`. |

---

## 4. Deep-Module Architecture & Core Invariants

### 4.1 System Topology (Zero-Daemon Core + Opt-In Scale/Code Adapters)

```
┌────────────────────────────────────────────────────────────────────────────┐
│                  MCP 2026-07-28 / 2025-11-25 Clients & IDE                 │
│  Cursor / Claude Desktop / Gemini CLI (stdio default)   Obsidian v1.9–1.16 │
│  Remote Assistants (Streamable HTTP + OAuth 2.1 + CIMD) (.md/.base/.canvas)│
└───────────────────────────────┬─────────────────────────────▲──────────────┘
                                ▼                             │ Disk-First
┌─────────────────────────────────────────────────────────────┴──────────────┐
│           SINGLE STATIC RUST BINARY (second-brain, ~120–180 MB idle)       │
│                                                                            │
│  [M6: MCP Gateway (rmcp v3.x)]                                             │
│   • stdio zero-OAuth | Loopback Bearer+Host/Origin | Remote OAuth2.1+CIMD  │
│   • HMAC-bound SEP-2567/1686 handles | elicitation + dry_run/confirm_token │
│                                │                                           │
│  [M5: In-Process Epistemic Guard & DLP]                                    │
│   • Pre-Egress Secret/PII Redactor + T0_LOCAL_ONLY hard block              │
│   • Scoped Ed25519 AER-1 (external tools & human checkpoints only)         │
│                                │                                           │
│  ┌──────────────┬──────────────┼──────────────┬──────────────────────────┐ │
│  ▼              ▼              ▼              ▼                          │ │
│ [M1: Ingress]  [M2: Code]     [M3: Memory]   [M4: Decision Plane]        │ │
│ • Clipper/Sync • grep-searcher• SQLite WAL   • Stage 1.5 ort INT8 (TTL)  │ │
│ • zsh allowlist• Tree-sitter  • FTS5/Outbox  • Trust-Partitioned B-8     │ │
│ • TTL docling  • ast-grep     • CSR+CSC PPR  • direct_return / hydrogen  │ │
│   CLI (0 MB)   • RepoGraph    • Qdrant Edge  • store=false + files.del() │ │
│  (Opt: Pull    (Opt: Zoekt,   (Opt: LanceDB,                             │ │
│   IMAP/Slack)   CI SCIP, LSP)  sqlite-vec,   [M7: Sleep-Time & .base]    │ │
│                                Qdrant Srv)   • memory-lint + LazyGraphRAG│ │
│                                              • Staging_Review.base Kanban│ │
└────────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Module 3: SQLite WAL Schema, Triggers & Zero-Zombie Invariants

SQLite WAL is the **single authoritative ACID commit domain**. Vector stores (`Qdrant Edge` / `LanceDB` / `qdrant` server) are strictly derived and physically/logically partitioned into **`t0_local_only`**, **`trusted`** (`T0` + human-verified `T1`), and **`quarantine`** (`T2` + `T1_STAGED`), plus partitioned by **`embedding_space_id`**.

```sql
PRAGMA journal_mode = WAL;
PRAGMA synchronous = FULL;
PRAGMA foreign_keys = ON;
PRAGMA recursive_triggers = ON; -- Ensures INSERT OR REPLACE fires BEFORE DELETE triggers

CREATE TABLE audit_log (
    seq                  INTEGER PRIMARY KEY AUTOINCREMENT,
    receipt_id           TEXT UNIQUE NOT NULL,
    actor                TEXT NOT NULL CHECK (actor IN ('HUMAN_ELICITATION', 'DAEMON', 'EXT_MCP')),
    action               TEXT NOT NULL,
    payload_sha256       TEXT NOT NULL,
    prev_row_hash        TEXT NOT NULL,
    row_hash             TEXT NOT NULL, -- SHA256(prev_row_hash || payload_sha256 || seq)
    ed25519_sig          TEXT,          -- Mandatory for EXT_MCP & HUMAN_ELICITATION checkpoints
    created_at           TEXT NOT NULL
);

CREATE TABLE documents (
    doc_id               TEXT PRIMARY KEY,
    workspace_id         TEXT NOT NULL,
    canonical_path       TEXT NOT NULL,
    sha256               TEXT NOT NULL,
    trust_tier           TEXT NOT NULL CHECK (trust_tier IN (
                             'T0_LOCAL_ONLY', 'T0', 'T1', 'T1_STAGED', 'T2'
                         )),
    taint_label          TEXT NOT NULL CHECK (taint_label IN (
                             'CLEAN', 'UNTRUSTED_EXTERNAL', 'SECRET_REDACTED_FAIL'
                         )),
    embedding_space_id   TEXT NOT NULL,
    syndication_simhash  INTEGER,       -- 64-bit SimHash for Anti-Syndicated Echo clustering
    origin_domain        TEXT,
    human_modified_at    TEXT,          -- Protects manual Obsidian edits from gardening clobber
    promotion_receipt_id TEXT REFERENCES audit_log(receipt_id),
    deleted_at           TEXT,          -- Tombstone for Zero Zombie Retrieval Gate
    updated_at           TEXT NOT NULL
);

CREATE TABLE bi_temporal_edges (
    edge_id              TEXT PRIMARY KEY,
    workspace_id         TEXT NOT NULL,
    src_entity_id        TEXT NOT NULL,
    dst_entity_id        TEXT NOT NULL,
    rel_type             TEXT NOT NULL,
    trust_tier           TEXT NOT NULL CHECK (trust_tier IN (
                             'T0_LOCAL_ONLY', 'T0', 'T1', 'T1_STAGED', 'T2'
                         )),
    valid_at             TEXT NOT NULL,
    invalid_at           TEXT,          -- NULL = currently valid
    in_at                TEXT NOT NULL,
    source_doc_id        TEXT NOT NULL REFERENCES documents(doc_id),
    superseding_edge_id  TEXT REFERENCES bi_temporal_edges(edge_id),
    approval_receipt_id  TEXT REFERENCES audit_log(receipt_id),
    fact_hash            TEXT NOT NULL
);

CREATE TABLE index_outbox (
    outbox_id            INTEGER PRIMARY KEY AUTOINCREMENT,
    workspace_id         TEXT NOT NULL,
    target_partition     TEXT NOT NULL CHECK (target_partition IN (
                             't0_local_only', 'trusted', 'quarantine'
                         )),
    op                   TEXT NOT NULL CHECK (op IN ('UPSERT_DOC', 'DELETE_DOC', 'MOVE_PARTITION')),
    doc_id               TEXT NOT NULL,
    generation           INTEGER NOT NULL,
    status               TEXT NOT NULL DEFAULT 'PENDING' CHECK (status IN ('PENDING', 'DONE')),
    created_at           TEXT NOT NULL
);

CREATE TABLE decision_cache (
    cache_key            TEXT PRIMARY KEY, -- SHA256(query || candidate_hash || rubric_version)
    verdict_json         TEXT NOT NULL,
    tokens_saved         INTEGER NOT NULL,
    created_at           TEXT NOT NULL,
    expires_at           TEXT NOT NULL
);

CREATE TABLE decision_shadow_anchors (
    logical_symbol_urn   TEXT PRIMARY KEY, -- repo_id || ':' || ast_qualified_path || ':' || ast_hash
    repo_id              TEXT NOT NULL,
    ast_qualified_path   TEXT NOT NULL,
    ast_signature_hash   TEXT NOT NULL,
    lineage_parent_urn   TEXT REFERENCES decision_shadow_anchors(logical_symbol_urn),
    lineage_kind         TEXT CHECK (lineage_kind IN ('RENAMED_FROM', 'SPLIT_INTO')),
    ephemeral_scip_id    TEXT,             -- Derived alias only, never PK
    updated_at           TEXT NOT NULL
);

-- INVARIANT 1A: Block tainted or unverified external trusted-tier inserts (and block INSERT OR REPLACE promotion)
CREATE TRIGGER trg_doc_no_tainted_insert
BEFORE INSERT ON documents
WHEN NEW.trust_tier IN ('T1', 'T0', 'T0_LOCAL_ONLY')
BEGIN
    SELECT CASE
        WHEN NEW.taint_label != 'CLEAN' THEN
            RAISE(ABORT, 'ERR_PROVENANCE_TAINTED_INSERT: trusted document must have CLEAN taint_label')
        WHEN NEW.trust_tier = 'T1'
          AND NEW.origin_domain IS NOT NULL
          AND (
              NEW.promotion_receipt_id IS NULL
              OR NOT EXISTS (
                  SELECT 1 FROM audit_log
                  WHERE receipt_id = NEW.promotion_receipt_id AND actor = 'HUMAN_ELICITATION'
              )
          ) THEN
            RAISE(ABORT, 'ERR_PROVENANCE_UNVERIFIED_EXTERNAL_T1: external T1 insert requires HUMAN_ELICITATION receipt')
    END;
END;

-- INVARIANT 1B: Block hard deletes on documents (forces deleted_at tombstones & blocks INSERT OR REPLACE bypass)
CREATE TRIGGER trg_doc_no_hard_delete
BEFORE DELETE ON documents
BEGIN
    SELECT RAISE(ABORT, 'ERR_USE_SOFT_DELETE_TOMBSTONE: hard delete prohibited; set deleted_at instead');
END;

-- INVARIANT 1C: Ban "corroborated T2 -> T1" silent promotion; require HUMAN_ELICITATION receipt
CREATE TRIGGER trg_doc_no_unverified_promotion
BEFORE UPDATE OF trust_tier ON documents
WHEN OLD.trust_tier IN ('T2', 'T1_STAGED')
 AND NEW.trust_tier IN ('T1', 'T0', 'T0_LOCAL_ONLY')
BEGIN
    SELECT CASE
        WHEN NEW.promotion_receipt_id IS NULL
          OR NOT EXISTS (
              SELECT 1 FROM audit_log
              WHERE receipt_id = NEW.promotion_receipt_id AND actor = 'HUMAN_ELICITATION'
          )
        THEN RAISE(ABORT, 'ERR_PROVENANCE_LAUNDERING: T2/T1_STAGED cannot promote without HUMAN_ELICITATION receipt')
    END;
END;

-- INVARIANT 2A: Edge trust_tier cannot exceed its source document's trust_tier (blocks T0 edge backed by T2 doc)
CREATE TRIGGER trg_edge_insert_trust_match
BEFORE INSERT ON bi_temporal_edges
BEGIN
    SELECT CASE
        WHEN (
            CASE NEW.trust_tier
                WHEN 'T0_LOCAL_ONLY' THEN 0 WHEN 'T0' THEN 0
                WHEN 'T1' THEN 1 WHEN 'T1_STAGED' THEN 2 WHEN 'T2' THEN 3
            END
        ) < (
            SELECT CASE trust_tier
                WHEN 'T0_LOCAL_ONLY' THEN 0 WHEN 'T0' THEN 0
                WHEN 'T1' THEN 1 WHEN 'T1_STAGED' THEN 2 WHEN 'T2' THEN 3
            END
            FROM documents WHERE doc_id = NEW.source_doc_id
        ) OR (
            (SELECT trust_tier FROM documents WHERE doc_id = NEW.source_doc_id) = 'T0_LOCAL_ONLY'
            AND NEW.trust_tier = 'T0'
        ) THEN
            RAISE(ABORT, 'ERR_EDGE_TRUST_SPOOF: edge trust_tier cannot exceed source_doc trust_tier')
    END;
END;

-- INVARIANT 2B: Edge provenance fields are immutable (blocks upgrading an open T2 edge to T0)
CREATE TRIGGER trg_edge_provenance_immutable
BEFORE UPDATE OF trust_tier, source_doc_id, valid_at, in_at, fact_hash ON bi_temporal_edges
BEGIN
    SELECT RAISE(ABORT, 'ERR_EDGE_PROVENANCE_IMMUTABLE: edge provenance fields cannot be mutated');
END;

-- INVARIANT 2C: Closed bi-temporal history is strictly immutable
CREATE TRIGGER trg_edge_closed_immutable
BEFORE UPDATE ON bi_temporal_edges
WHEN OLD.invalid_at IS NOT NULL
BEGIN
    SELECT RAISE(ABORT, 'ERR_TEMPORAL_IMMUTABLE: closed invalid_at edge cannot be modified');
END;

-- INVARIANT 3: Trust-Tier Monotonicity (T2/T1_STAGED cannot close invalid_at on T0/T1 without human approval)
CREATE TRIGGER trg_edge_trust_monotonicity
BEFORE UPDATE OF invalid_at ON bi_temporal_edges
WHEN OLD.invalid_at IS NULL AND NEW.invalid_at IS NOT NULL
BEGIN
    SELECT CASE
        WHEN NEW.superseding_edge_id IS NULL THEN
            RAISE(ABORT, 'ERR_TRUST_MONOTONICITY: superseding_edge_id required to close invalid_at')
        WHEN (
            (SELECT CASE trust_tier
                WHEN 'T0_LOCAL_ONLY' THEN 0 WHEN 'T0' THEN 0
                WHEN 'T1' THEN 1 WHEN 'T1_STAGED' THEN 2 WHEN 'T2' THEN 3 END
             FROM bi_temporal_edges WHERE edge_id = NEW.superseding_edge_id)
            >
            (CASE OLD.trust_tier
                WHEN 'T0_LOCAL_ONLY' THEN 0 WHEN 'T0' THEN 0
                WHEN 'T1' THEN 1 WHEN 'T1_STAGED' THEN 2 WHEN 'T2' THEN 3 END)
            AND (
                NEW.approval_receipt_id IS NULL
                OR NOT EXISTS (
                    SELECT 1 FROM audit_log
                    WHERE receipt_id = NEW.approval_receipt_id AND actor = 'HUMAN_ELICITATION'
                )
            )
        ) THEN
            RAISE(ABORT, 'ERR_TRUST_MONOTONICITY: lower-trust tier cannot invalidate higher-trust fact without human approval')
    END;
END;

-- INVARIANT 4: Append-only protection on bi_temporal_edges & audit_log
CREATE TRIGGER trg_no_delete_edges BEFORE DELETE ON bi_temporal_edges
BEGIN SELECT RAISE(ABORT, 'ERR_APPEND_ONLY_EDGES'); END;
CREATE TRIGGER trg_no_mutate_audit BEFORE UPDATE ON audit_log
BEGIN SELECT RAISE(ABORT, 'ERR_APPEND_ONLY_AUDIT'); END;
CREATE TRIGGER trg_no_delete_audit BEFORE DELETE ON audit_log
BEGIN SELECT RAISE(ABORT, 'ERR_APPEND_ONLY_AUDIT'); END;
```

**Additional Module 3 Guarantees:**
- **Zero Zombie Retrieval Gate:** 100% of vector hits from `Qdrant Edge` / `LanceDB` / `qdrant` must pass an immediate SQLite join (`workspace_id = ?`, `deleted_at IS NULL`, `trust_tier IN (...)`, `invalid_at IS NULL`) before entering Stage 1.5 or any prompt.
- **Canonical `.brain/events.jsonl` Write-Path Isolation:** Live authoritative `events.jsonl` is stored in a daemon-owned OS path (`~/.local/share/second-brain/events.jsonl`, `0600`) with a read-only Git mirror `.brain/events.jsonl`. Every event carries `seq`, `prev_hash`, `raw_sha256`, `trust_tier`, and `actor_principal`; periodic checkpoints and all `T2 -> T1` / `T0` events carry an OS-Keychain **Ed25519 signature**. Replay verifies signatures and Trust-Tier Monotonicity, aborting on tamper.
- **In-Process Rust Bidirectional CSR+CSC Graph (`petgraph` + `ArcSwap`):**
  1. *In-Loop Bitmasking:* Parallel compact edge arrays (`edge_valid_at`, `edge_invalid_at`, `edge_tier`, `edge_rel`) filter superseded/quarantined edges **inside** the PPR power-iteration loop for `as_of` queries.
  2. *Bidirectional Typed CSR+CSC:* Supports outgoing (`CSR`) and incoming (`CSC` transpose) walks (`ADR <- governs - symbol <- calls - caller`) with relation-specific damping weights (`governs`/`calls` > `co_occurs_noun_phrase`).
  3. *Lock-Free Delta Overlay:* `1,000 ms` debounced edits write to a delta buffer and atomically swap `ArcSwap<CsrGraph>` asynchronously when delta edges exceed `1–2%`.
  4. *Graph Population (`~$1.50/mo` vs `$30/mo`):* Deterministic `[[wikilinks]]`, AST/RepoGraph calls, and `$0` **LazyGraphRAG** noun phrases populate the CSR graph; LLM bi-temporal extraction runs *only* on promoted `T0`/`T1`/ADR writes.

### 4.3 Module 2: Polyglot Code Intelligence & Resilient Decision Shadow

- **Core (In-Process Rust, `<100 MB`, works on dirty buffers across 130+ languages):** `grep-searcher` + `ignore` (`ripgrep` core, `<20 ms` for `<50` repos / `<2 GB`) + `Tree-sitter` + `ast-grep-core` + `RepoMap/RepoGraph` CSR PPR.
- **Opt-In Heavy Adapters:** `Zoekt` (`>=50` repos or multi-GB monorepos); CI `.scip` artifact consumer (no local 6-compiler requirement); Lazy `Serena` LSP (`max_live_lsp = 1–2`, 120s idle TTL, never duplicates open IDE LSPs and **blocked on untrusted `T2` repos** without confirmation/sandbox).
- **3-Tier Resilient Decision Shadow Anchor:** `logical_symbol_urn` (`repo_id + ast_qualified_path + ast_structural_signature_hash`) + Git post-commit `git diff -M -C` AST similarity lineage (`RENAMED_FROM`/`SPLIT_INTO`) + granular binding tiers (Module/Path-Glob for ADRs, Commit-Hunk $\cap$ AST for Lore trailers, Benchmark Target for CI JSONs). Version-stripped `scip_id` is stored purely as an optional derived alias.

---

## 5. Trust-Partitioned Pattern B-8 & `$10/mo` Google AI Pro Control Plane

### 5.1 Resolving `decisions-api.md` & `gemini-embedding-2.md` Findings

Round 1 & 2 verification against live Gemini docs (`decisions-api.md` Chunks 10, 16, 17, 19; `models/gemini-embedding-2.md`; `interactions-overview.md`; `pricing.md`) fixed four v1 defects:
1. **`media_resolution` is unsupported on `document` blocks** (`decisions-api.md` Chunk 16). Multimodal PDFs are pre-rendered by `Docling`/rasterizer into page PNG **`image` blocks with `resolution: "low"`** (`~280` tok/page vs `~560` tok/page × 20 pages), preventing a 28x token explosion and `HTTP 400` (>468 pages).
2. **`Packed-20` gives zero listwise benefit and degrades accuracy** (`decisions-api.md` Chunk 17 & 19: questions cannot see each other; unrelated content lowers accuracy; user text argues for its own classification).
3. **Staleness must be orthogonal:** `score` level `2` no longer mentions `"outdated context"`; bi-temporal filtering runs pre-RRF (`invalid_at IS NULL`) and `is_outdated` runs as an orthogonal `noul`.
4. **`gemini-embedding-2` caps at `8,192` tokens** (not 32K). AST chunks target `512–4,096` tokens (`<=8,192`); whole-file/offline/`T0_LOCAL_ONLY` uses lazy-TTL `Qwen3-Embedding-0.6B` INT4/INT8.

### 5.2 Pipeline Flow & Verified Budget Math

```
Query ──► [Stage 1: Local Hybrid RRF — $0, <20 ms]
           SQLite FTS5 + Qdrant Edge (dense+sparse, invalid_at IS NULL, partition filter)
           + Bidirectional Rust CSR PPR ──► SQLite Zero-Zombie Join ──► Top-50
             │
             ▼ [Stage 1.5: Always-On Lazy-TTL ort INT8 — $0, ~20–45 ms, 0 MB idle]
               Qwen3-Reranker-0.6B INT4/INT8 (~480–850 MB active) or BGE-Reranker-v2-M3 INT8 (~720 MB)
               (8 GB laptop fallback: FlashRank MiniLM INT8 ~80–140 MB) ──► Top-8 Survivors
               │
               ├──► [Pass A: Isolated T2 Calls] (e.g., 3x T2)
               │     XML nonce wrap <untrusted_clip nonce="..."> + 2 questions:
               │     1) `rel` (score 0..3)   2) `contains_instruction_injection` (noul)
               │     ► Drop if p(injection) >= 0.40; forbid `a_direct_extract`
               │
               ├──► [Pass B: Isolated T0/T1 Calls] (e.g., 5x T0/T1; T0_LOCAL_ONLY stays 100% local)
               │     1) `rel` (score 0..3)   2) optional `is_outdated` (noul)
               │
               ▼ [Call #9: T0/T1-Only Top-5 Routing Call]
                 `needs_multi_hop` (noul) | `has_contradiction` (noul) | `target_reasoning_tier` (choice)
                 │
                 ├── Interactive MCP Default ──► `direct_return` (citation-packed evidence, <300 ms, $0 Stage 3)
                 └── Headless CLI / Batch    ──► `gemini-4-hydrogen` (`store=false`, $0.75/$3.75 Batch/Flex)
                                                 (`gemini-4-carbon` strictly opt-in `--deep-carbon`)
```

**Verified `$10/mo` AI Pro Token & Capacity Math** (`$0.10 / 1M` input tokens, `$0` output, `100M` tokens/mo, `400`-token chunks, `50`-token query, `70`-token single-Q / `210`-token route-Q overhead):
- **Typical Mixed Query (4 `T0/T1` + 4 `T2` + 4-chunk `T0/T1` Route):** `4×520 + 4×570 + (50 + 4×400 + 210)` = **`6,220` tokens (`$0.000622`/q → `16,077` queries/`$10`)**.
- **Typical (5 `T0/T1` + 3 `T2` + 5-chunk `T0/T1` Route):** `5×520 + 3×570 + (50 + 5×400 + 210)` = **`6,570` tokens (`$0.000657`/q → `15,220` queries/`$10`)** — saving **32.0%–35.6%** vs. `Packed-20` (`9,660` tokens / `$0.000966`). *(If all 8 survivors are `T2` (`t01 = 0`), Call #9 is skipped (`route = 0` tokens; `8×570 = 4,560` tokens), ensuring zero `T2` chunks ever enter Call #9.)*
- **Light Profile Recorded Alternative (`Pattern B-15 Direct`, `0 MB` local reranker RAM):** `10,700–11,120` tokens (`$0.00107–$0.00111`/q → `~8,993–9,346` queries/`$10`), maintained behind `Module 4`'s seam pending the Golden Ablation (`<= 2%` `nDCG@10` delta tie-breaker).

---

## 6. Minimum Viable Security Floor (MVSF — 8 Controls), MCP `2026-07-28` & Obsidian UX

### 6.1 The 8 Non-Negotiable MVSF Controls (Pruned of RFC 6962 / Proxy / INT8 Supervisor)

1. **Ban `corroborated T2 -> T1` + Bi-Temporal Trust Monotonicity:** SQLite triggers (`trg_doc_no_tainted_insert`, `trg_doc_no_hard_delete`, `trg_doc_no_unverified_promotion`, `trg_edge_insert_trust_match`, `trg_edge_provenance_immutable`, `trg_edge_closed_immutable`, `trg_edge_trust_monotonicity`) block tainted `T0`/`T1` inserts, hard-delete/`INSERT OR REPLACE` bypasses, `T2 -> T1` promotion, `T2`-backed `T0` edge spoofing, open-edge trust upgrades, and `T2` closing `invalid_at` on `T0`/`T1`. Incoming `T2` items cluster by `origin_domain + syndication_simhash` (defeating Syndicated Echo Amplification).
2. **Schema, `raw/`, and `.brain/events.jsonl` Write Lock:** `0444` / daemon-owned OS permissions + path-jailed MCP write tools + Git `pre-commit` human signature checks protect `schemas/CLAUDE.md`, `AGENTS.md`, `raw/`, and `.brain/events.jsonl`.
3. **Pre-Egress DLP Redactor + `T0_LOCAL_ONLY` + `zshaddhistory` Allowlist:** Rust regex + Shannon-entropy scanner scrubs API keys, Bearer tokens, PEM blocks, and DB URIs *before* `raw/shell/` storage and *before* every outbound Gemini call; `T0_LOCAL_ONLY` never leaves localhost.
4. **Cloud Privacy & Secret Hygiene:** Hardcode **`store=false`** on all Stage-3 `interactions.create`/`generateContent` calls (preventing 55-day Paid Tier retention), disable AI Studio project logging, call **`files.delete()` immediately** after `decisions.create`, and store `GEMINI_API_KEY` + daemon keys exclusively in **OS Keychain** (`macOS Keychain`/`libsecret`, never Obsidian Keychain).
5. **Trust-Partitioned Pattern B-8:** Isolate candidates per HTTP call, wrap `T2` in randomized XML nonces with `contains_instruction_injection` (`drop p >= 0.40`), and isolate `T0/T1` in Routing Call #9 (eliminating 55-day abuse-monitoring co-packing).
6. **Server-Side Confirmation Gate + Transport-Scoped ACLs:** Enforce `elicitation/create` (`2026-07-28`) or **`dry_run` + single-use, `canonical_args_sha256`-bound HMAC `confirm_token`** (`2025-11-25` compat). `stdio` = zero OAuth; loopback HTTP = Bearer + `Host`/`Origin` check; remote HTTP = OAuth 2.1 + PKCE + RFC 9728/8414/8707 + **CIMD SSRF firewall** + stream JWT re-check; HMAC-bound SEP-2567/1686 handles; server-overwritten `Mcp-Method`/`Mcp-Name`. (`ext-apps` rejected Phase 1–3.)
7. **Hash-Chained SQLite + Signed `.brain/events.jsonl` + Scoped External `AER-1`:** SQLite SHA-256 hash chain + SQLite Zero-Zombie visibility filter; Ed25519 `AER-1` receipts reserved strictly for **external side-effectful MCP calls** and **human promotion / `.brain/events.jsonl` checkpoints**.
8. **Obsidian & Code-Toolchain RCE Guard:** **Hard-ban `obsidian eval`**, strip `obsidian://` action URIs and remote `![](https://...)` beacons from `wiki/staging/` and `.canvas`, and forbid running `scip-*`/LSPs on untrusted `T2` repos without sandbox/confirmation.

### 6.2 Frictionless Obsidian `v1.14–v1.16` Workflow

- **`Recent_Clips.base` (`v1.10` Group-by + `v1.15` Accent-Insensitive Sort + `v1.16` Date Picker):** Web Clipper and `v1.15` Quick Capture voice notes appear immediately in `raw/web/` (`trust_tier: T2`, `status: inbox | reviewed | distilled`)—fully visible and searchable within 1 second.
- **`Staging_Review.base` Kanban (`v1.14`) + `human_modified_at` Guard:** A **tool-less** summarizer writes `T2` digests and syndication-clustered summaries into `wiki/staging/` (`trust_tier: T1_STAGED`, `status: needs_review`). Any gardening edit touching a note with newer `human_modified_at` lands in `wiki/staging/proposals/`. Dragging a Kanban card to **`Approve -> Verified (T1)`** triggers the `notify` watcher + `memory-lint` to atomically promote the note to `wiki/verified/`, record a `HUMAN_ELICITATION` receipt in SQLite + `.brain/events.jsonl`, and flip `trust_tier: T1`.

---

## 7. Final Architecture Decision Records (ADR-001..ADR-007)

- **ADR-001 — Canonical Markdown + `.brain/events.jsonl`:** Markdown (`raw/`, `wiki/verified/`, `wiki/staging/`, `.base`, `.canvas`) plus hash-chained/Ed25519-checkpointed `.brain/events.jsonl` ensure `$0`-LLM deterministic rebuilds of all derived stores.
- **ADR-002 — Embedded Zero-Daemon Core (`SQLite WAL + Rust CSR+CSC + Qdrant Edge` / `LanceDB`):** Eliminates `FalkorDB` (`SSPLv1`, Docker/Redis) and default `qdrant` daemon tax (`1.5–4 GB`), while retaining `sqlite-vec` (`<150K`) and standalone `qdrant` binary (`>500K` / opt-in `MUVERA`) behind `Module 3`'s `VectorStore` seam.
- **ADR-003 — Single Static Rust Binary (`rmcp` v3.x + `ort` INT8) + Ephemeral `docling` CLI:** Eliminates persistent Python `mcp` v2.x sidecar, GIL, and JSON-RPC tensor serialization; keeps idle footprint at `~120–180 MB`.
- **ADR-004 — Trust-Partitioned Pattern B-8 + Lazy-TTL `ort` INT8 Stage 1.5:** Fixes `decisions-api.md` Chunk 16/17/19 errors, cuts Gemini token cost 32.0%–35.6% (`$0.000622–$0.000657`/q), and blocks `T2` injection & abuse co-packing. *(Pattern B-15 Direct retained behind `Module 4` seam pending Golden Ablation tie-breaker.)*
- **ADR-005 — `direct_return` Interactive MCP Default + `store=false` Headless `gemini-4-hydrogen`:** Eliminates Dec 1, 2026 `$4/$20` double-billing and 55-day Paid Tier cloud retention (`gemini-4-argon` rejected).
- **ADR-006 — In-Process Rust Code Core + 3-Tier Resilient `logical_symbol_urn`:** Replaces mandatory `Zoekt` + 6 local `scip-*` toolchains + mutable `scip_id` PKs with `grep-searcher` + `Tree-sitter` + `ast-grep-core` + `RepoGraph` + Git `-M -C` lineage.
- **ADR-007 — Minimum Viable Security Floor (8 Controls) & Dual-Era MCP `2026-07-28`/`2025-11-25`:** Replaces RFC 6962 Merkle / internal proxy / resident INT8 supervisor with SQLite triggers, Pre-Egress DLP, OS Keychain, `obsidian eval` ban, `stdio` zero-OAuth, and `dry_run + confirm_token` fallback.
