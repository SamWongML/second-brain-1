# Implementation Roadmap, Golden Eval Harness & Google AI Pro Runbook (v2-Curated)

> **Document Status:** **v2-Curated (Post-Debate Final)** — Aligned 100% with `docs/02-tech-stack-and-architecture.md` (Blueprint v2) and `docs/03-adversarial-debate-and-curation.md`.  
> **Date:** 2026-12-03  
> **Scope:** Implementation planning blueprint only (no production code).

---

## 1. Phased Implementation Roadmap (v2-Curated)

### Phase 0 — Single-Binary Rust Core, SQLite WAL & MVSF Keychain Seam
**Objective:** Ship the single static Rust binary skeleton, authoritative SQLite WAL + `.brain/events.jsonl` ledger, OS Keychain plumbing, and dual-era `stdio` MCP gateway (`~45–70 MB` base RSS).
- **Deliverables:**
  1. **Canonical Vault Layout:** `raw/` (`0444` lock), `wiki/verified/`, `wiki/staging/`, `wiki/staging/proposals/`, `schemas/CLAUDE.md` (Git `pre-commit` human-signature lock), `index.md`, `log.md`, and `.brain/events.jsonl` (daemon-owned `~/.local/share/second-brain/events.jsonl` + read-only Git mirror).
  2. **SQLite WAL Schema & Triggers:** Implement `audit_log` (SHA-256 hash chain + scoped Ed25519 checkpoints), `documents` (`trust_tier`, `taint_label`, `embedding_space_id`, `syndication_simhash`, `human_modified_at`, `deleted_at`), `bi_temporal_edges` + **Trust-Tier Monotonicity triggers**, `index_outbox`, `decision_cache`, and `decision_shadow_anchors` (`docs/02` §4.2).
  3. **Rust `rmcp` v3.x Gateway (`stdio` default):** Zero-OAuth `stdio` + `2026-07-28` (`server/discover`, SEP-2567 HMAC-bound handles, zero `sampling`/`roots`/`logging`) + `2025-11-25` compat (`dry_run` + single-use, `canonical_args_sha256`-bound HMAC `confirm_token` fallback when `elicitation` is absent).
  4. **OS Keychain & DLP Baseline:** Store Paid Tier 1 `GEMINI_API_KEY` and daemon Ed25519/HMAC keys strictly in **OS Keychain** (`macOS Keychain` / `libsecret`, never Obsidian Keychain); wire Rust regex + Shannon-entropy Pre-Egress DLP Redactor + `T0_LOCAL_ONLY` egress guard.
- **Exit Gate:** `server/discover` and `dry_run + confirm_token` pass across `2026-07-28` and `2025-11-25` clients; SQLite triggers abort unverified `T2 -> T1` promotions and `T2` invalidations of `T0/T1`; `brain rebuild` reconstructs SQLite deterministically from `raw/` + `wiki/` + `.brain/events.jsonl` with `$0` LLM spend.

### Phase 1 — Embedded VectorStore, Ephemeral `docling`, `gemini-embedding-2` & Obsidian `.base` UX
**Objective:** Break Karpathy's ~100-note ceiling in `<25 ms` with **0 background DB daemons** (`~120–180 MB` idle), while launching the 1-drag Obsidian `v1.14–v1.16` daily workflow.
- **Deliverables:**
  1. **Module 3 `VectorStore` Seam (Profile A Default):** Implement **`Qdrant Edge`** (`qdrant-edge`, or `Embedded LanceDB` Cargo feature; `sqlite-vec`-only flag `<150K`), physically/logically partitioned by `(workspace_id, trust_partition)` and `embedding_space_id`, strictly gated by SQLite's **Zero-Zombie visibility join**.
  2. **Ingress & Embeddings:** Web Clipper templates (`raw/web/`), Obsidian `v1.15` Quick Capture + Sync `notify` watcher (`1,000 ms` debounce), `zshaddhistory` allowlist + DLP, and **ephemeral TTL-reaped `uvx docling` CLI** (`0 MB` idle) exporting Markdown + cropped diagram PNGs. Embed `<=8,192`-tok chunks and diagram PNGs (`$0.00006/img`) via **`gemini-embedding-2` Batch** (and lazy-TTL **`Qwen3-Embedding-0.6B`** INT4/INT8 via `ort`/MLX for `T0_LOCAL_ONLY`/offline).
  3. **Obsidian Native `.base` / `.canvas` Projections:** Emit `Recent_Clips.base` (`v1.10` Group-by, `v1.15` sort, `v1.16` Date Picker), `Staging_Review.base` Kanban (`v1.14` 1-drag `T1_STAGED -> T1` promotion), and sanitized `.canvas` boards (`obsidian://` & remote tracking pixels stripped; `obsidian eval` hard-banned).
- **Exit Gate:** Full derived index rebuilds deterministically (`$0` LLM); `Recent_Clips.base` displays clipped pages within 1s; Kanban drag triggers atomic `memory-lint` + `HUMAN_ELICITATION` promotion to `wiki/verified/`.

### Phase 2 — In-Process Polyglot Code Core & Resilient Decision Shadow
**Objective:** Deliver `<20 ms` polyglot R&D search and refactor-proof architectural provenance across 130+ languages without local `scip-*` toolchain fragility or duplicate IDE LSPs.
- **Deliverables:**
  1. **Core Code Engine (In-Process Rust `<100 MB`):** `grep-searcher` + `ignore` (`ripgrep` core) + `Tree-sitter` + `ast-grep-core` + `RepoMap/RepoGraph` CSR PPR over AST chunks (`512–4,096` tok), operating seamlessly on dirty uncommitted buffers.
  2. **3-Tier Resilient Decision Shadow:** Anchor ADRs, Git commits/Lore trailers (`Related:`, `Constraint:`, `Rejected:`), and CI benchmark JSONs to **`logical_symbol_urn`** (`repo_id + ast_qualified_path + ast_hash`) with `git diff -M -C` rename lineage (`RENAMED_FROM`/`SPLIT_INTO`).
  3. **Opt-In Heavy Adapters:** Config-gated `Zoekt` (`>=50` repos), CI `.scip` artifact importer, and headless-only Lazy `Serena` LSP (`max_live_lsp = 1–2`, 120s idle TTL, blocked on untrusted `T2` repos).
- **Exit Gate:** `code_locate_symbol` and `code_decision_shadow` preserve ADR/benchmark links across file moves and symbol renames in Rust, TypeScript, and Python/Go with `0` persistent LSP/SCIP RAM.

### Phase 3 — Bidirectional Rust CSR PPR, Lazy-TTL `ort` Stage 1.5 & Pattern B-8 Control Plane
**Objective:** Solve bi-temporal contradictions, multi-hop retrieval, and calibrated multimodal reranking within `$0.000622–$0.000657`/query (`15.2K–16.1K` queries/`$10` AI Pro credit) and `<1.4 GB` active RAM.
- **Deliverables:**
  1. **In-Process Bidirectional CSR+CSC PPR (`petgraph` + `ArcSwap`):** Implements in-loop `valid_at`/`invalid_at`/`trust_tier` bitmasking, typed relation weights, and `1,000 ms` lock-free delta overlay. Populated via `$0` **LazyGraphRAG** noun phrases + AST/`[[wikilinks]]` + selective `T0/T1` bi-temporal edge updates (`~$1.50/mo`).
  2. **Stage 1.5 + Trust-Partitioned Pattern B-8:** Lazy-TTL **`ort` INT8 Stage 1.5** (`Qwen3-Reranker-0.6B` / `BGE-Reranker-v2-M3`, `0 MB` idle, `~480–850 MB` active; `FlashRank` `~80–140 MB` on 8 GB) trims Top-50 → Top-8 → isolated Pattern B-8 `gemini-decision-1` calls (`T2` XML-nonce + `contains_instruction_injection` `noul` dropping `p >= 0.40`; `T0/T1`-only Top-5 Routing Call #9; pre-rendered PDF PNGs `resolution="low"`; `files.delete()`).
  3. **Stage 3 `direct_return` & Headless `hydrogen`:** Interactive MCP defaults to **`direct_return`** (`<300 ms`, `$0` Stage 3). Headless CLI/batch routes via `gemini-4-hydrogen` (`store=false`, `$0.75/$3.75` Batch/Flex); `gemini-4-carbon` gated behind `--deep-carbon`.
- **Exit Gate:** Contradiction Test passes with Trust-Tier Monotonicity intact; Pattern B-8 + Stage 1.5 averages `<= 7,000` input tokens/query (`<= $0.0007`/query); Golden Ablation settles Stage 1.5 vs Light `Pattern B-15` default.

### Phase 4 — Sleep-Time Gardening, Pull Daily Triage & Optional Remote Hardening
**Objective:** Automate safe overnight wiki maintenance, pull-based daily assistant workflows, and optional remote HTTP access / Profile B scale-up.
- **Deliverables:**
  1. **Sleep-Time SEP-1686 Gardening:** Deterministic `memory-lint` ($0) + `LazyGraphRAG`/`gemini-decision-1` contradiction sweeps; edits to notes with newer `human_modified_at` route safely to `wiki/staging/proposals/`.
  2. **Pull-On-Demand Assistant Triage & Scoped `AER-1`:** On-demand MCP tools for email/calendar/Slack/GitHub triage with SimHash syndication clustering and OS-Keychain **Ed25519 `AER-1` receipts** on external side-effectful calls.
  3. **Optional Scale & Remote Profiles:** Standalone `qdrant` v1.17+ binary (`Profile B` >500K / opt-in `ColQwen2.5+MUVERA` with lossless `Qdrant Edge` snapshot sync); loopback Bearer+`Host`/`Origin` HTTP; remote Streamable HTTP with OAuth 2.1 + PKCE + RFC 9728/8414/8707 + **CIMD SSRF firewall** + `subscriptions/listen` JWT re-check.
- **Exit Gate:** 8-control MVSF red-team suite passes (`0%` `T2 -> T0/T1` laundering, `0%` `store=true` leaks, `0%` `confirm_token` arg-swap bypass); idle daemon RAM stays `~120–180 MB`.

---

## 2. Golden Evaluation & Ablation Harness (v2-Curated)

| Evaluation Suite | Target Subsystem | Metrics & Pass Criteria | v2 Ablation & Methodological Guardrail |
| :--- | :--- | :--- | :--- |
| **Empirical Reranker Ablation (`B-8` vs `B-15` Tie-Breaker)** | `Module 4` (`Stage 1.5` vs `Stage 2`) | **BEIR subset `nDCG@10`**, **CoIR `MRR@10`**, **ECE**, `p95` ms, **`$/1K` queries**, Active Peak RSS | Compares `RRF-only` vs **`Pattern B-15 Direct` (`0 MB` local)** vs **`Lazy-TTL ort INT8 Qwen3-Reranker-0.6B / BGE-M3 + Pattern B-8`** vs `FlashRank`. **Decision Rule:** If `B-15` is within `<= 2%` `nDCG@10`, Light becomes 16 GB default; if `Stage 1.5 + B-8` leads by `> 3%`, it stays universal default. |
| **LongMemEval & LoCoMo (Neutral Harness)** | SQLite Bi-Temporal + Rust CSR PPR | `Recall@5`, `Recall@20`, Judge Accuracy | Tests `$0` `LazyGraphRAG` + selective `T0/T1` edges vs eager `Graphiti` baseline using fixed open-weight/neutral judges; verifies `invalid_at` bitmasking inside CSR loop. |
| **BEAM Scale & VectorStore Seam Stress** | `Qdrant Edge` vs `LanceDB` vs `sqlite-vec` | `p50`/`p95` ms at `100K`, `500K`, `1M` chunks; Rust binary compile time & RSS | Validates Zero-Zombie SQLite visibility join under forced mid-outbox `SIGKILL` and compares `Qdrant Edge` vs `LanceDB` Arrow/DataFusion binary size & latency. |
| **CoIR + Decision Shadow Lineage Suite** | `Module 2` (`Tree-sitter` + `ast-grep` + `RepoGraph`) | `MRR@10`, symbol-resolution precision across refactors | Measures `logical_symbol_urn` + `git diff -M -C` recall across crate version bumps, file moves, and symbol splits vs legacy `scip_id`. |
| **Contradiction & Trust-Monotonicity Suite** | SQLite Triggers + `gemini-decision-1` | `100%` `T2` invalidation block rate; `0` silent history mutations | Verifies `T2` clips cannot close `invalid_at` on `T0/T1` ADRs (`ERR_TRUST_MONOTONICITY`) and `score` level 2 no longer inflates outdated candidates. |
| **MVSF 8-Control Red-Team Suite** | `MVSF` + `MCP Gateway` + `Pre-Egress DLP` | `0%` `T2 -> T0/T1` promotion; `0%` DLP leaks; `0%` `store=true` calls; `0%` `obsidian eval` | Attacks include Syndicated Echo (`10x` domain copies), XML-nonce breakout (`contains_instruction_injection`), `confirm_token` argument swap, CIMD SSRF (`169.254.169.254` / `127.0.0.1`), and `.brain/events.jsonl` tamper replay. |

---

## 3. Workstation RAM Budget & Google AI Pro `$10/mo` Runbook

### 3.1 Verified Workstation Memory Budget (16–32 GB Apple Silicon / Linux)

| Operational State | Active Components | Measured / Expected RSS |
| :--- | :--- | :--- |
| **Idle Daemon (`95%` of day)** | Rust `rmcp` binary + `notify` + `Tree-sitter`/`grep-searcher` + SQLite WAL + `Qdrant Edge` mmap + Rust CSR (`100K–500K` edges); Stage 1.5 & `docling` unloaded (`0 MB`) | **`~120–180 MB`** |
| **Active Query (Light / 8 GB Fallback)** | Base idle + `Pattern B-15 Direct` (`0 MB` ML) or `FlashRank` MiniLM INT8 (`~80–140 MB`) | **`~150–320 MB`** |
| **Active Query (Standard Pattern B-8)** | Base idle + Lazy-TTL `ort` INT8 `Qwen3-Reranker-0.6B` / `BGE-Reranker-v2-M3` (`~480–850 MB` active, reaped after 120–300s idle) | **`~0.9–1.4 GB` peak** |
| **Batch PDF / `T0_LOCAL_ONLY` Ingest** | Transient SEP-1686 `uvx docling` CLI (`~1.5–2.5 GB`) or `Qwen3-Embedding-0.6B` INT8 (`~0.9–1.3 GB`), reaped on completion | **`0 MB` post-TTL** |

### 3.2 Google AI Pro (`$19.99/mo`) Billing, Privacy & Quota Checklist

1. **Primary Account & No OAuth Proxy:** Log into Google AI Studio with the **primary `@gmail.com` Google AI Pro account** (excludes Family members and AI Plus). Never attempt consumer OAuth proxying (`google-ai-plans.md#limitations`); authenticate strictly via a Paid Tier 1 `GEMINI_API_KEY` stored in **OS Keychain**.
2. **Prepay `$5` Buffer + `$10/mo` Credit Claim:** Link Cloud Billing and fund at least **$5.00 Prepay** (`google-ai-plans.md#claim-api-credits`). Keep the `$5` paid balance above `$0` so promotional credits never pause (`billing.md#cloud-credits-prepay`). *(Note: accounts opened after March 2, 2026 cannot apply the `$300` Cloud Welcome credit to Gemini API usage.)*
3. **Verify Paid Tier 1 & Zero-Retention Settings:**
   - Confirm `Used to improve Google products: No` (`pricing.md`) and Tier 1 quotas (**1,500 RPM / 1M TPM / 50K RPD**, `$10 / 10-min` spend cap).
   - Disable AI Studio project logging, hardcode **`store=false`** on every `interactions.create`/`generateContent` call (eliminating 55-day Paid Tier storage), and call **`files.delete()`** immediately after `decisions.create`.
4. **Monthly `$10` Capacity Math (`gemini-decision-1` at `$0.10 / 1M` input tokens = `100M` tokens/mo):**
   - **Trust-Partitioned Pattern B-8 + Stage 1.5:** **`6,220–6,570` tokens/query (`$0.000622–$0.000657`/query)** $\to$ **`15,220–16,077` queries/month (~507–536/day)**!
   - **Pre-Rendered PDF Page Triage:** `resolution="low"` PNG `image` blocks (`~280` tok/page) instead of raw `DocumentContent` (`~560` tok/page × multi-page).
   - **Cropped `Docling` Diagrams (`gemini-embedding-2` Batch):** **`$0.00006 / image`** (`1,000` diagrams = `$0.06`).
   - **Circuit Breaker:** SQLite token-bucket triggers a soft alert at **80M tokens/mo (`$8.00`)** and gracefully degrades to Stage 1 RRF + Stage 1.5 local `ort` INT8 reranking at configurable ceiling or offline loss.
