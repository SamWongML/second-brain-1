# R3 Multi-Subagent Adversarial Design Review & Curation Ledger

> **Document Status:** **R3 Final Debate Synthesis** (Rounds 1 & 2 Cross-Rebuttals + Binding Consensus & Recorded Dissents)  
> **Date:** 2026-12-03  
> **Input Artifacts Reviewed:** Candidate Blueprint v1 (`docs/02`), Draft Roadmap v1 (`docs/04`), R1 Synthesis (`docs/01`), Live Gemini API Docs, and Round 1/2 Position Papers from Debaters A, B, C, and D.

---

## 1. Panel Composition & Adversarial Lenses

To prevent single-perspective bias on Candidate Blueprint v1 ("maximum SOTA" proposal), four specialized subagent debaters stress-tested the architecture across **Round 1 (Independent Audits & Cross-Examination Challenges)** and **Round 2 (Direct Cross-Rebuttals & Final Curation Votes)**:

| Debater | Assigned Adversarial Lens | Primary Focus |
| :--- | :--- | :--- |
| **Debater A** | **Systems & Database Architect** | Storage durability, crash recovery, write amplification, licensing (`SSPLv1` vs `Apache-2.0`/`MIT`), IPC/serialization overhead, and rebuild determinism. |
| **Debater B** | **Security, Provenance & Epistemic Integrity Critic** | `T2` prompt-injection laundering, bi-temporal `invalid_at` sabotage, `gemini-decision-1` cross-contamination, cloud data retention (`store=true`), MCP `2026-07-28` auth/handles/SSRF, and cryptographic ceremony vs. real blast radius. |
| **Debater C** | **Polyglot R&D & AI Retrieval Challenger** | Live Gemini API spec verification (`decisions-api.md`, `models/gemini-embedding-2.md`), BEIR/CoIR evaluation rigor, multimodal redundancy, SCIP/LSP fragility, and eager-vs-lazy graph token burn. |
| **Debater D** | **Pragmatism, Ops Minimalist & Personal Assistant UX Critic** | 16–32 GB Apple Silicon RAM/battery reality, Obsidian `v1.9–v1.16` daily ergonomics, `2025-11-25` MCP client fragmentation, Dec 1, 2026 Gemini 4 pricing, and Karpathy's `llm-wiki.md` simplicity. |

---

## 2. Key Round 1 Discoveries & Empirical Falsifications

Independent verification during Round 1 uncovered **eight high-impact empirical defects** in Candidate Blueprint v1:

1. **`decisions-api.md` Chunk 16 — `media_resolution` Unsupported on `document` Blocks (Debater C):** Candidate v1 §4.2 passed `media_resolution: "medium"/"high"` on PDF `document` blocks. Official `decisions-api.md` Chunks 10 & 16 state: *"audio and document blocks don't use resolution settings."* Sending 20 raw 20-page PDFs costs `224,000` tokens (`$0.0224`/q—28x bloat) and hits `HTTP 400` above 468 pages. **Fix:** Pre-render PDF pages to PNG `image` blocks with `resolution="low"` (`~280` tok/page).
2. **`decisions-api.md` Chunks 17 & 19 — `Packed-20` Hurts Accuracy & Fails Security Isolation (Debaters B & C):** Chunk 19 confirms questions in `v1beta/decisions` cannot see each other (zero listwise benefit), while Chunk 17 warns *"Unrelated content lowers accuracy"* and *"User-supplied text can argue for its own classification."* Packing `[C0]..[C19]` diluted attention, conflated `"outdated context"` into `score` level `2`, and exposed `T0` ADRs to `T2` logit hijacking and **55-day abuse-monitoring human review** (`usage-policies.md`). **Fix:** Trust-Partitioned **Pattern B-8**.
3. **`models/gemini-embedding-2.md` — `8,192` Token Limit Bug (Debater C):** Candidate v1 assumed `gemini-embedding-2` backed 32K code chunks; live spec caps input at **`8,192` tokens**. **Fix:** AST chunks target `512–4,096` tokens (`<=8,192`) for `gemini-embedding-2` Batch API (`$0.00006/img` for cropped `Docling` diagrams); whole-file/`T0_LOCAL_ONLY`/offline uses lazy-TTL `Qwen3-Embedding-0.6B` INT4/INT8 partitioned by `embedding_space_id`.
4. **`interactions-overview.md` Chunk 6 & `logs-datasets.md` — `store=true` 55-Day Retention Trap (Debater B):** Even on Paid Tier 1 (`Used to improve products: No`), `interactions.create` and post-Oct-26-2026 `generateContent` default to `store=true` (**55-day server retention**), and Gemini Files API persists uploads for **48 hours**. **Fix:** Hardcode **`store=false`** and call **`files.delete()`** immediately after `decisions.create`.
5. **Dec 1, 2026 Gemini 4 Pricing Shock & Double-Billing Paradox (Debater D, verified by C):** `gemini-api-guides/pricing.md` shows `gemini-4-carbon` and `gemini-4-argon` jumped to **`$4.00 / 1M` input and `$20.00 / 1M` output (incl. thinking)** on Dec 1, 2026 (`$0.30`/call = 33 calls wipe out `$10`). Invoking Stage 3 inside interactive MCP tools double-bills Cursor/Claude/Antigravity hosts. **Fix:** Mandatory **`direct_return`** for MCP; reject `gemini-4-argon`; restrict `gemini-4-hydrogen` (`$0.75/$3.75` Batch/Flex) to headless CLI/batch.
6. **Workstation RAM Audit — ~38.5–50+ GB Concurrent Footprint (Debater D):** 7+ processes (Docker VM 2–4 GB + FalkorDB 0.5–1.5 GB + Qdrant 1.5–4 GB + Zoekt 0.5–2 GB + lazy `rust-analyzer` 2–6 GB + Python sidecar) plus 7 local models (`ColQwen2.5` 10–24 GB, `jina-code-1.5b` 2.5–4 GB, `Qwen3` 2–10 GB, `BGE` 1.5–4 GB, `Whisper` 4–10 GB, `Docling`, `INT8 supervisor`) OOMs 16–32 GB Macs immediately.
7. **Broken Rebuild Determinism & Split-Brain Crash Matrix (Debater A):** Burying non-deterministic LLM-extracted bi-temporal edges in FalkorDB broke v1's claim of `$0`-LLM deterministic rebuilds from `raw/` + `wiki/`, and 3 uncoordinated WAL/AOF engines risked zombie retrieval. **Fix:** SQLite WAL + Transactional `index_outbox` + canonical **`.brain/events.jsonl`**.
8. **Provenance-Laundering, Syndicated Echo & `obsidian eval` (Debater B):** Citing `raw/email/#sha256` proved untrusted *origin*, not *validity*, while *"corroborated `T2 -> T1`"* enabled **Syndicated Echo Amplification** (`arXiv:2611.27095`), `T2` could close `invalid_at` on `T0`, Obsidian Keychain exposed `GEMINI_API_KEY` to Electron plugins, and `obsidian eval` allowed arbitrary JS execution.

---

## 3. Round 2 Cross-Rebuttal Resolution of the 6 Battlegrounds

### Battleground 1 & 2: Storage Sprawl & FalkorDB (`SSPLv1`) vs. Embedded Zero-Daemon Core
- **Round 1 Clash:** Debater A initially defended keeping standalone `Qdrant` daemon solely for `ColQwen2.5 + MUVERA` while cutting `FalkorDB`. Debater D countered with `Embedded LanceDB` / `Qdrant Edge` + `SQLite WAL` + Rust CSR; Debater C warned that naive `petgraph` CSR loses FalkorDB Cypher inline temporal/trust filtering and directional `ADR <- governs - symbol` walks.
- **Round 2 Resolution & Concessions:**
  - **Unanimous Rejection of `FalkorDB` (`SSPLv1`) & `Graphiti` runtime** (plus `Kuzu` archived, `CozoDB` unmaintained, `DuckDB vss` no WAL).
  - **A's Major Concession:** Because Debater C proved `ColQwen2.5 + MUVERA` (`7.32 GB` raw MaxSim at 40K pages + 7B VLM) is redundant with `Docling` PNGs + `gemini-embedding-2` Batch (`$0.00006/img`), Qdrant's default daemon tax (`1.5–4 GB`) is no longer justified.
  - **C's CSR Invariants Adopted:** SQLite WAL stores `bi_temporal_edges` with Trust-Tier Monotonicity triggers, and Rust CSR+CSC executes HippoRAG 2/RepoGraph PPR (`1–5 ms` up to `2M` edges) with (1) in-loop `invalid_at`/`trust_tier` bitmasking, (2) bidirectional CSR+CSC typed edge weights, and (3) lock-free delta overlay + `ArcSwap<CsrGraph>`.
  - **B's Ledger Security Adopted:** `.brain/events.jsonl` is daemon-write-isolated (`~/.local/share/...` + read-only Git mirror), hash-chained, Ed25519-checkpointed, and validated for Trust-Tier Monotonicity on replay; 100% of vector hits pass SQLite's Zero-Zombie visibility join.
  - **VectorStore Seam:** Profile A (zero-daemon default `<500K`): **`Qdrant Edge`** (`qdrant-edge`) or **`Embedded LanceDB`** (`sqlite-vec` `<150K`); Profile B (opt-in `>500K` / `MUVERA`): standalone Apache-2.0 **`qdrant` v1.17+** binary (`127.0.0.1` + API key).

### Battleground 3: Rust + Python Sidecar vs. Pure Rust + Ephemeral CLI
- **Resolution (4–0 Unanimous):** Reject the persistent Python `mcp` v2.x sidecar (`6–16 GB` PyTorch arena, GIL, JSON-RPC tensor serialization). **1 static Rust binary** (`rmcp` v3.x + `reqwest` + `ort` INT8 lazy-TTL) handles everything; heavy PDF layout parsing runs in an **ephemeral TTL-reaped `uvx docling` CLI subprocess (`0 MB` idle)**.

### Battleground 4: Stage 1.5 Local Reranker vs. `gemini-decision-1` Direct
- **Round 1 Clash:** Debaters A & D wanted Stage 1.5 offline-only; Debater C exposed the BEIR `nDCG@10` blind spot and `decisions-api.md` Chunk 17/19 `Packed-20` flaws, proving **Stage 1.5 (50→8) + Pattern B-8** is **32.0%–35.6% cheaper** than `Packed-20`.
- **Round 2 Resolution (A, B, D Concede to C + Rust `ort` Mod):**
  - **Unanimous Adoption of Trust-Partitioned Pattern B-8:** Stage 1.5 runs in-process inside Rust via **`ort` (ONNX Runtime) INT8 + 120–300s idle TTL unload** (`Qwen3-Reranker-0.6B` INT4/INT8 `~480–850 MB` active or `BGE-Reranker-v2-M3` INT8 `~720 MB` active, **`0 MB` idle**; `FlashRank` `~80–140 MB` on 8 GB laptops).
  - **Token & Privacy Win:** `6,220–6,570` tokens/query (`$0.000622–$0.000657`/q → **`15,220–16,077` queries/`$10`**), zero `T2 -> T0` bleed, zero 55-day abuse co-packing.
  - **Golden Ablation Tie-Breaker:** Keep Light Profile (`Pattern B-15 Direct`, `0 MB` local reranker RAM) behind `Module 4`'s seam; if Golden Ablation shows `<= 2%` `nDCG@10` delta, Light becomes universal default.

### Battleground 5: Epistemic Guard Ceremony vs. Minimum Viable Security Floor (MVSF)
- **Resolution (4–0 Unanimous Convergence):** Reject RFC 6962 Merkle transparency logs, internal proxy hops between daemon modules, and the resident INT8 prose supervisor. Adopt all **8 MVSF Controls** (`store=false` + `files.delete()`, `T0_LOCAL_ONLY` + Pre-Egress DLP + `zshaddhistory` allowlist, OS Keychain only, hard-ban `obsidian eval`, `T2` Monotonicity SQLite triggers, ban `corroborated T2 -> T1` + SimHash clustering + `wiki/staging/` Kanban, scoped external Ed25519 `AER-1` + SQLite SHA-256 chain, server-side `elicitation` / `dry_run + confirm_token` + HMAC handles).

### Battleground 6: Polyglot Code Intelligence, Decision Shadow & Daily Connectors
- **Resolution (4–0 Unanimous):** Core = Rust `grep-searcher` (`ripgrep`) + `Tree-sitter` + `ast-grep-core` + `RepoMap/RepoGraph` CSR PPR (`0` daemons, works on dirty buffers). Demote `Zoekt` (`>=50` repos), CI `.scip` artifact consumption (never 6 local `scip-*` builds), and Lazy `Serena` LSP (`max_live_lsp = 1–2`, 120s TTL, blocked on untrusted `T2` repos) to opt-in adapters. Replace mutable `scip_id` PK with **3-Tier Resilient Anchor (`logical_symbol_urn` + `git diff -M -C`)**. Prune 24/7 IMAP/Slack/MS Graph/Whisper daemons to Obsidian `v1.15` Quick Capture + Sync watcher + on-demand pull MCP triage tools.

---

## 4. Complete 20-Item Feature & Tech Stack Curation Ledger

| # | Candidate v1 Feature / Tech Choice | Final Verdict | R2 Votes (A / B / C / D) | Curated v2 Specification & Rationale |
| :---: | :--- | :---: | :---: | :--- |
| **1** | **Canonical Markdown Vault (`raw/` + `wiki/` + `.base`/`.canvas`)** | **MODIFY** | A:Acc / B:Mod / C:Mod / D:Acc | Keep Markdown/Obsidian canonical; add daemon-owned/Git-mirrored **`.brain/events.jsonl`** (`$0`-LLM deterministic rebuilds), `wiki/staging/`, `human_modified_at` guard, and `0444`/Git locks on `raw/` & `schemas/`. |
| **2** | **Rust (`tokio` + `rmcp` v3.x) Core & Direct Gemini REST** | **ACCEPT** | **4/4 ACCEPT** | Single static Rust binary owns `rmcp` v3.x, `reqwest` Gemini REST (`<1 ms`), `ort` INT8, CSR PPR, `Tree-sitter`/`ast-grep`/`grep-searcher`, DLP redactor, and `memory-lint` (`~120–180 MB` idle). |
| **3** | **Persistent Python 3.12+ ML Sidecar (`mcp` v2.x)** | **REJECT** | **4/4 REJECT** | Eliminated (`6–16 GB` PyTorch arena bloat, GIL, JSON-RPC tensor copy penalties). Replaced by Rust `ort` INT8 + ephemeral TTL-reaped `uvx docling` CLI (`0 MB` idle). |
| **4** | **Qdrant (`v1.17+`) Daemon vs. Embedded VectorStore Seam** | **REPLACE (Default)** | A:Acc(L) / B:Mod / C:Mod / D:Acc(QE) | Prune Qdrant server daemon from default once `ColQwen2.5+MUVERA` is dropped. **Profile A default:** `Qdrant Edge` (`qdrant-edge`) or `Embedded LanceDB` (`sqlite-vec` `<150K`); **Profile B opt-in:** standalone `qdrant` binary (`127.0.0.1` + key). |
| **5** | **SQLite (WAL) + `FTS5` + Transactional Outbox** | **ACCEPT (Elevate)** | **4/4 ACCEPT** | Elevated to single authoritative ACID ledger: metadata, `FTS5`, `[[wikilinks]]`, bi-temporal edges + monotonicity triggers, `index_outbox`, `decision_cache`, `decision_shadow_anchors`, and SHA-256 `audit_log`. |
| **6** | **FalkorDB (`SSPLv1`, Docker/Redis `:6379`)** | **REJECT** | **4/4 REJECT** | Disqualified on `SSPLv1` viral risk, 2–4 GB Docker VM overhead, Redis AOF 1s crash loss, and duplicate HNSW RAM. Replaced by SQLite WAL + **in-process Rust CSR+CSC PPR** (`1–5 ms`, `<=2M` edges). |
| **7** | **Eager `Graphiti` Runtime & `HippoRAG 2` OpenIE** | **REPLACE** | **4/4 REJECT (Eager)** | Eager OpenIE burns `~$30/mo`. Keep Graphiti's `valid_at`/`invalid_at`/`in_at` schema + HippoRAG 2 dual-node CSR PPR fed by `$0` **LazyGraphRAG** noun phrases + AST/`[[wikilinks]]` + selective `T0/T1` updates (`~$1.50/mo`). |
| **8** | **Always-On `ColQwen2.5` (7B VLM) + `MUVERA` PDF Index** | **REJECT (Default)** | **4/4 REJECT** | Saves `14–24 GB` VLM RAM and `7.32 GB` MaxSim disk bloat. Replaced by `Docling` cropped PNGs + `gemini-embedding-2` Batch (`$0.00006/img`) + `gemini-decision-1` PNG triage. Opt-in Profile B only. |
| **9** | **Dual 32K Local Embedders (`jina-code-1.5b` + `Qwen3-4B`)** | **MODIFY / PRUNE** | **4/4 MODIFY** | Fixed `gemini-embedding-2` `8,192`-tok cap bug. Default online = `gemini-embedding-2` Batch (`<=8,192` tok AST chunks); `T0_LOCAL_ONLY`/offline = single lazy-TTL **`Qwen3-Embedding-0.6B`** (`ort`/MLX), partitioned by `embedding_space_id`. |
| **10** | **Stage 1.5 Cross-Encoder (`Qwen3-Reranker-0.6B` / `BGE-M3`)** | **MODIFY (Lazy `ort`)** | A:Mod / B:Mod / C:Acc(Mod) / D:Acc(Mod) | Reject resident FP16 (`1.5–4 GB`). Adopt **Always-On Lazy-TTL `ort` INT8** (`~480–850 MB` active, `0 MB` idle; `FlashRank` `~80–140 MB` on 8 GB) trimming Top-50 → Top-8. Light `Pattern B-15` retained for Golden Ablation tie-breaker. |
| **11** | **`gemini-decision-1` (`v1beta/decisions`) + `$10/mo` AI Pro** | **MODIFY (Pattern B-8)** | **4/4 MODIFY** | Reject `Packed-20`, `document.media_resolution`, and staleness-blended `score` level `2`. Adopt **Trust-Partitioned Pattern B-8** (`$0.000622–$0.000657`/q = `15.2K–16.1K` q/`$10`), pre-rendered PNG `resolution="low"`, `files.delete()`, and `decision_cache`. |
| **12** | **Stage-3 `gemini-4-hydrogen` / `argon` / `carbon`** | **MODIFY** | **4/4 MODIFY** | **Reject `gemini-4-argon`**. Default MCP to **`direct_return`** (zero double-billing); restrict `gemini-4-hydrogen` (Batch/Flex, hardcoded **`store=false`**) to headless CLI/sleep-time (`carbon` opt-in `--deep-carbon` only). |
| **13** | **Zoekt Trigram Daemon** | **MODIFY (Opt-In)** | **4/4 MODIFY** | Default to in-process Rust **`grep-searcher` + `ignore`** (`<50` repos / `<2 GB`, `<20 ms`, `0` daemons, works on dirty buffers); keep `Zoekt` opt-in for `>=50` repos. |
| **14** | **Tree-sitter + `ast-grep` + RepoMap / RepoGraph** | **ACCEPT** | **4/4 ACCEPT** | Pure Rust crates (`tree-sitter`, `ast-grep-core`), fault-tolerant across 130+ languages, zero compiler prerequisites, feeds CSR PPR. |
| **15** | **SCIP (6 Local Toolchains) + Lazy Serena LSP Pool** | **MODIFY (Opt-In)** | **4/4 MODIFY** | Reject 6 local `scip-*` compilers as core; demote to opt-in CI `.scip` artifact consumer + headless-only Lazy LSP (`max_live_lsp = 1–2`, 120s TTL), blocked on untrusted `T2` repos. |
| **16** | **Decision Shadow Graph (`scip_id` FK)** | **MODIFY (`logical_symbol_urn`)** | **4/4 MODIFY** | Replace brittle `scip_id` PK with **3-Tier Resilient Anchor** (`repo_id + ast_qualified_path + ast_hash` + `git diff -M -C` lineage); store `scip_id` only as derived alias. |
| **17** | **Epistemic Guard (`RFC 6962` Merkle + Proxy + INT8 Supervisor)** | **MODIFY (MVSF 8)** | **4/4 MODIFY** | Reject RFC 6962 Merkle, internal proxy, and resident INT8 supervisor. Adopt **MVSF 8 Controls**: SQLite SHA-256 chain + scoped external Ed25519 `AER-1`, `T0_LOCAL_ONLY` + DLP Redactor, `T2` Monotonicity, ban `corroborated T2 -> T1`, OS Keychain. |
| **18** | **MCP `2026-07-28` (`OAuth 2.1`, `elicitation`, `ext-apps`)** | **MODIFY** | **4/4 MODIFY** | `stdio` zero-OAuth default (`2025-11-25` + `2026-07-28` compat); loopback Bearer+`Host`/`Origin`; remote-only OAuth 2.1 + CIMD SSRF firewall; HMAC SEP-2567/1686 handles; `elicitation` + `dry_run/confirm_token` fallback; **reject `ext-apps`** Phase 1–3. |
| **19** | **24/7 IMAP / MS Graph / Slack Socket / Local `Whisper` Daemons** | **REJECT (Daemons)** | **4/4 REJECT** | Replace with Obsidian `v1.15` Quick Capture voice + Sync watcher, `zshaddhistory` allowlist + DLP, and on-demand pull MCP triage tools (batch webhooks opt-in Phase 4). |
| **20** | **Obsidian `v1.9–v1.16` Disk-First + CLI/REST + Keychain** | **MODIFY** | **4/4 MODIFY** | Keep `.base`/`.canvas` disk-first (`Recent_Clips.base`, `Staging_Review.base` Kanban `v1.14`, `human_modified_at` guard). **Hard-ban `obsidian eval`**; mandate **OS Keychain** (reject Obsidian Keychain for `GEMINI_API_KEY`). |

---

## 5. Recorded Minor Dissents & Empirical Tie-Breakers

In accordance with transparent engineering governance, two narrow implementation choices had split preferences after full Round 2 convergence and are preserved explicitly behind clean Rust trait seams:

1. **Module 3 Embedded `VectorStore` Default (`Qdrant Edge` vs. `Embedded LanceDB`):**
   - **Debater D (supported by C as valid option):** Prefers **`Qdrant Edge` (`qdrant-edge`)** as the zero-daemon embedded default because it avoids pulling Apache Arrow + DataFusion + `sqlparser` compile/binary bloat (`+25–40+ MB`), supports native pre-RRF `Filter` over dense+sparse `Prefetch`, and snapshots losslessly into Profile B (`qdrant` server).
   - **Debater A (supported by C as Arrow option):** Prefers **`Embedded LanceDB`** because Lance is architected from day one around NVMe `mmap`, `IVF_HNSW_SQ`, Lance-native BM25 FTS, and Arrow/MVCC time-travel manifests—whereas `Qdrant Edge` shares fewer server-mode WAL guarantees (`docs/01` §4.2).
   - **Resolution:** Both satisfy zero-daemon, Apache-2.0, `<450 MB` active RAM, and SQLite Zero-Zombie join invariants behind `Module 3`'s `VectorStore` trait. Profile A ships with `Qdrant Edge` (or `LanceDB` behind a Cargo feature flag), benchmarked head-to-head on BEAM 1M + binary compile time in Phase 1.
2. **Stage 1.5 Always-On Lazy-TTL (`Pattern B-8`) vs. Light Profile (`Pattern B-15 Direct`):**
   - **Consensus:** Default Blueprint v2 adopts **Always-On Lazy-TTL `ort` INT8 Stage 1.5 (`50 -> 8`) + Trust-Partitioned Pattern B-8** (`$0.000622–$0.000657`/q, `0 MB` idle, `~480–850 MB` active, `FlashRank` `~80–140 MB` on 8 GB).
   - **Tie-Breaker Condition (Debater C & D):** Maintain **`Pattern B-15 Direct`** (`0 MB` local reranker RAM, `~$0.00107–$0.00111`/q) behind `Module 4`'s seam. Run the **Golden Ablation Suite** (`docs/04` §2): if `Pattern B-15 Direct` scores within **`<= 2%` `nDCG@10` / `MRR@10`** of Stage 1.5 + Pattern B-8, Light Profile becomes the default for 16 GB IDE-heavy workstations; if Stage 1.5 leads by **`> 3%`**, Lazy-TTL `ort` INT8 remains universal default.

---

## 6. SOTA Justification Summary

Blueprint v2-Curated achieves genuine 2026 SOTA status not by stacking every benchmarked component at once, but by fusing four orthogonal breakthroughs in **1 static Rust binary (`~120–180 MB` idle)**:
1. **Retrieval SOTA:** **HippoRAG 2** dual-node PPR + **LazyGraphRAG** (`$0` noun phrases) in an in-loop bi-temporally masked **Rust CSR+CSC** graph + hybrid dense/BM25/`FTS5` + **Lazy-TTL `ort` INT8 Stage 1.5** (`Qwen3-Reranker-0.6B` / `BGE-Reranker-v2-M3`) + **Trust-Partitioned `gemini-decision-1` Pattern B-8** (`15.2K–16.1K` queries per `$10` AI Pro credit).
2. **Polyglot Code SOTA:** Zero-daemon **`grep-searcher` + `Tree-sitter` + `ast-grep-core` + `RepoGraph`** working on dirty buffers across 130+ languages, anchored by a **3-Tier Resilient `logical_symbol_urn`** (`git diff -M -C`) that preserves ADR/Lore/CI Decision Shadows across refactors.
3. **Epistemic Security SOTA:** Database-enforced **Trust-Tier Monotonicity** (`SQLite WAL` triggers + hash-chained/Ed25519-checkpointed `.brain/events.jsonl`), **Pre-Egress DLP + `T0_LOCAL_ONLY`**, **hardcoded `store=false`**, **XML-nonce `T2` injection gating**, and **`stdio`-first MCP `2026-07-28`/`2025-11-25`** dual-era confirmation.
4. **Human PKM Ergonomics SOTA:** Karpathy's `llm-wiki.md` 3-layer workflow supercharged by **Obsidian `v1.9–v1.16`** (`.base` Kanban 1-drag promotion, `Recent_Clips.base`, Quick Capture voice, `.canvas`, and `human_modified_at` safety).
