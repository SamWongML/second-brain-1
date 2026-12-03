# SOTA Multi-Aspect Engineering Review Log

To ensure **Cortex-Jarvis** meets late-2026 State-of-the-Art (SOTA) standards across storage reliability, Obsidian internals, polyglot software engineering, MCP protocol conformance, real-time voice/vision, and zero-trust security, initial drafts of [RESEARCH.md](file:///Users/demon/codes/second-brain-1/docs/RESEARCH.md) and [ARCHITECTURE.md](file:///Users/demon/codes/second-brain-1/docs/ARCHITECTURE.md) were audited in parallel by **four independent specialist review subagents**.

Every `CRITICAL`, `MAJOR`, and `MINOR` finding raised was resolved directly in both documents. This log records the complete audit trail.

---

## Review Panel Summary

| Reviewer Role | Core Audit Mandate | Findings Raised | Resolution Status |
| :--- | :--- | :--- | :--- |
| **1. Retrieval & Database SOTA Reviewer** | SQLite WAL + `rustworkx` + LanceDB consistency, `gemini-embedding-2` bounds, `gemini-decision-1` calibration, HippoRAG 2 PPR | 6 Critical, 8 Major, 4 Minor | **100% Resolved** |
| **2. Obsidian & PKM Lineage Reviewer** | Bush/Engelbart/Luhmann/Bell/Forte/Karpathy primary accuracy, Obsidian v1.8–v1.15 features, `.base` YAML syntax, CLI IPC & sync races | 3 Critical, 4 Major, 5 Minor | **100% Resolved** |
| **3. Polyglot Code & MCP Protocol Reviewer** | Multi-language `cAST`/SCIP, git branch/worktree isolation, contract linking, MCP `2026-07-28` (`SEP-2243`, `SEP-2322`, `SEP-2575`) | 5 Critical, 5 Major, 4 Minor | **100% Resolved** |
| **4. Jarvis Assistant & Security Reviewer** | Bi-temporal habits vs overrides, `gemini-3.8-live-extended-thinking` lifecycle, OOB approval, Zero-Trust "Lethal Trifecta" | 5 Critical, 8 Major, 3 Minor | **100% Resolved** |

---

## Detailed Audit Findings & Applied Architectural Mitigations

### 1. Retrieval, Databases & System-1 Reranking (`Retrieval & Database SOTA Reviewer`)

| Severity | Finding Summary | Mitigation Applied in `ARCHITECTURE.md` & `RESEARCH.md` |
| :--- | :--- | :--- |
| **CRITICAL** | Standalone `chunks_trigram` FTS5 table lacked delete/update triggers, causing orphaned ghost hits and failing on `<3`-char tokens. | Converted `chunks_trigram` to an **external-content FTS5 table** (`content='chunks', content_rowid='rowid_id', tokenize='trigram case_sensitive 1'`) with `AFTER INSERT/UPDATE/DELETE` triggers and `<3`-char B-tree prefix fallback (§4.1, §5.1). |
| **CRITICAL** | `rustworkx` mislabeled as static CSR; in-place `PyDiGraph` mutations risk index-hole races during concurrent `rx.pagerank()`; `ON DELETE SET NULL` orphaned entities. | Clarified `PyDiGraph` arena mechanics; introduced **Copy-on-Write (CoW) immutable `GraphSnapshot`** swaps, binary Arrow edge-list cold-start caches, `ON DELETE CASCADE` for doc-owned passage nodes, and `ON DELETE RESTRICT` provenance on `edges.evidence_chunk` (§4.1, §4.2). |
| **CRITICAL** | Transactional Outbox broke on renames, file shrinks (zombie chunks in LanceDB), and crash replay duplicates. | Replaced per-chunk `UPSERT_CHUNK` with document-epoch **`REPLACE_DOC_CHUNKS`**, `RENAME_DOC`, `dedup_key`, `locked_by`, `lease_until_ms`, and `doc_epoch`-filtered LanceDB `delete + merge_insert` (§4.1, §4.2). |
| **CRITICAL** | `gemini-embedding-2` hard limits violated (8,192 silent truncation, max 1 PDF / 6 pages per request, 180s audio / 120s video, missing prompt prefixes). | Added 1-page PDF splitting (`PyMuPDF`), `<= 6,000`-token hard chunk ceiling, ASR/OCR-first `text_for_bm25` extraction, task-aware prefixes (`task: code retrieval | query:`), and audio/video cost guardrails (§1.2, §5.3). |
| **CRITICAL** | `rerank_micro_batch` lacked `\n\n---\n\n` delimiters (`decisions-api.md` requirement) and mixed `untrusted_external` chunks with `batch_sufficient`. | Added explicit `\n\n---\n\n` delimiters, strict isolation of `untrusted_external` chunks away from trusted sufficiency gates, and safety-400 bisect/fallback to `LocalCrossEncoderAdapter` (§5.1). |
| **CRITICAL** | Per-micro-batch `batch_sufficient` caused premature stopping when Batch 1 looked locally complete ("unknown unknowns"). | Removed `batch_sufficient` from per-batch reranks; added a single **Global Post-Rerank Sufficiency Gate** over the merged Top-8 trusted passages (§5.1). |
| **MAJOR** | LanceDB deprecated Tantivy parameters and degrades without `table.optimize()`; `chunks.lance` lacked `int64` epoch timestamps for scalar pre-filters. | Switched to **Lance-native FTS** (`create_fts_index`), scheduled `table.optimize()` compaction triggers, and upgraded `CHUNKS_ARROW_SCHEMA` with `int64` timestamps + `doc_epoch` + `symbol_fqn` + `metric="cosine"` (§4.2). |
| **MAJOR** | Hub-node damping $1/\log(1+\deg)$ was too weak; directed `PyDiGraph` trapped PPR in `out_degree=0` sinks; `decision_score = score/3.0` collapsed distributions; `hop_budget=0` was unreachable; `mmap_size=2GB` risked `SIGBUS` on macOS APFS. | Upgraded PPR to **`1 / deg(dst)^0.85`** + `0.05` passage reset + bidirectional `MENTIONS` + runtime edge masking; added tail-probability utility (`P(3) + 0.6*P(2) - 0.5*P(0)`), multi-domain probability activation, reachable `0`-hop lookups, `800k TPM` limiter, and capped `mmap_size <= 256 MiB` with bootstrap-only `WAL` (§4.1, §5.1). |
| **MAJOR / MINOR** | Budget omitted `$6.50–$12/1M` audio/video embedding rates and Live/TTS/Deep Research costs; `gemini-3.8-flash-lite-tts` naming nuance. | Rebalanced §1.2 budget around ASR-first multimodal ingestion + explicit Live/TTS/Deep Research line items + \$5 prepay setup note. |

---

### 2. Obsidian v1.8–v1.15+ & PKM Intellectual Lineage (`Obsidian & PKM Lineage Reviewer`)

| Severity | Finding Summary | Mitigation Applied in `ARCHITECTURE.md` & `RESEARCH.md` |
| :--- | :--- | :--- |
| **CRITICAL** | `bases/adrs.base` used invalid Notion/Dataview syntax (`dateDiff(...)`, `prop('...')`, `.is_empty()`, scalar `groupBy: status`). | Rewrote `bases/adrs.base` into valid Obsidian v1.14+ Bases YAML (`note.valid_from`, `(today() - date(note.valid_from)).days.round(0)`, `.isEmpty()`, `groupBy: { property: note.status, direction: ASC }`, `groupOrder`) (§3.2). |
| **CRITICAL** | `obsidian version` CLI liveness probe spawns GUI unexpectedly or hangs headless servers; missing `vault="<name>"` targeting; omitted `obsidian-headless` (`ob`). | Replaced CLI probe with OS-level process/IPC-socket check + `OBSIDIAN_CLI_IPC_ENABLED`; mandated `vault="<name>"` and banned `obsidian eval`; documented `obsidian-headless` (`ob sync`) mutual-exclusion rule (§3.3, `RESEARCH.md` Pillar 2). |
| **CRITICAL** | Bases write-backs clobber SHA-256 `echo_suppression`; iCloud Drive creates `.icloud` / `* 2.md` races; unpaired zone markers fail open. | Added `ruamel.yaml` round-trip YAML merge + pre-replace optimistic SHA-256 verification, fail-closed `<!-- cortex:compiled:start/end -->` pairs, explicit prohibition of iCloud Drive co-hosting, and `watchfiles` exclusions for `.git/`, `.obsidian/`, `.trash/`, `*.sync-conflict-*` (§3.3). |
| **MAJOR / MINOR** | Obsidian v1.8–v1.15 changelog misattributions (external `.md` & Quick Look are v1.14, `kanban` is v1.14, `Maps` is separate plugin, v1.15 Pele/Relevance sort/heading append); singular `tag`/`alias`/`cssclass` removed in v1.9; `obsidianmd/obsidian-skills` namespace. | Corrected every v1.8–v1.15 row in `RESEARCH.md` Pillar 2, added plural `tags`/`aliases` invariant in `ARCHITECTURE.md` §3.2, and updated namespace to `obsidianmd/obsidian-skills`. |
| **MAJOR / MINOR** | "The Collector's Fallacy" credited to *MyLifeBits* instead of Christian Tietze (2014); Engelbart 1962 vs NLS (1968) conflated; Luhmann 1981 Festschrift citation & Karpathy quote precision. | Credited Tietze (2014) alongside Bell & Gemmell; separated Engelbart 1962 (`H-LAM/T`) from NLS (1968); fixed Luhmann 1981 Festschrift + Kuehn (2015) translation, Bush ellipsis/clause, Forte phrasing, and Karpathy semicolon quote (`RESEARCH.md` Pillar 1). |

---

### 3. Polyglot Code R&D & MCP `2026-07-28` (`Polyglot Code & MCP Protocol Reviewer`)

| Severity | Finding Summary | Mitigation Applied in `ARCHITECTURE.md` & `RESEARCH.md` |
| :--- | :--- | :--- |
| **CRITICAL** | Branch switches, `git worktree`s, and detached `HEAD` destroy or cross-pollute `documents`/`chunks`/`entities`/`edges`. | Content-addressed `chunks` by `(content_sha256, chunker_version)`; added `repo_snapshots` + `snapshot_files` (`scip_base`, `dirty_overlay`, `tombstone`) and scoped `entities.scope_key` (§4.1, §5.2). |
| **CRITICAL** | Stateless MCP `2026-07-28` (`SEP-2575`) eliminated sessions, breaking turn-scoped taint tracking. | Treated all external stateless MCP callers as conservatively tainted by default for `L2`/`L3`, gating `vault_mutate` and `jarvis_act` via MRTR confirmation or staging review (§5.4, §5.5). |
| **CRITICAL** | Conflated protocol-level `server/discover` with `capabilities_discover` / dynamic `tools/list` (prohibited by `SEP-2575`). | Implemented `server/discover` as a protocol-level method, froze `tools/list` as static/cacheable (`<= 1,000` tokens across 7 static tools), and renamed #7 to static `workflow_guide` + `resources/read` (§5.4). |
| **CRITICAL** | Missing `SEP-2243` HTTP header cross-validation, `_meta` capability checks, and AEAD/nonce replay protection on `SEP-2322` `requestState`. | Added FastAPI `Mcp-Method`/`Mcp-Name` middleware (`400` on mismatch), `_meta` inspection, `AES-256-GCM` `requestState` sealing, and `mrtr_consumed_nonces` replay protection (§4.1, §5.4). |
| **CRITICAL** | `cAST` lacked generated-code filtering (`*.pb.go`, `*_pb2.py`), greedy sibling merge, attribute/macro attachment, and line-overlap SCIP joins. | Added generated/vendored filters, true `cAST` split-then-merge (`<= 6,000` hard cap, file imports stored once), `attribute_item` attachment, and SCIP line-range overlap joins (§5.2). |
| **MAJOR / MINOR** | Unscoped contract URIs colliding across polyrepos; noisy ADR lint polluting `NOW.md`; `jarvis_action` conflating `L0`/`L3` and missing Form Mode flat-primitive schema limits; unrealistic local `scip-rust`/`scip-clang`/`scip-java` commit hooks; `vault_mutate` missing `.obsidian/` & `realpath` guards. | Scoped `contract://...` URIs by `(repo_id, version)`; routed semantic ADR lint (`noul >= 0.85`, `conf >= 0.75`) to `bases/adr-alerts.base`; split `jarvis_read` vs `jarvis_act` (`idempotency_key`, `dry_run`, flat-primitive `requestedSchema`); moved SCIP to CI artifacts + isolated build dirs; hardened `VaultBridge` allowlist + `realpath` (§3.3, §5.2, §5.4). |

---

### 4. Daily "Jarvis", Live 3.8 API & Zero-Trust Security (`Jarvis Assistant & Security Reviewer`)

| Severity | Finding Summary | Mitigation Applied in `ARCHITECTURE.md` & `RESEARCH.md` |
| :--- | :--- | :--- |
| **CRITICAL** | Turn-scoped tainting failed against cross-turn sleeper injections in stateful Live/`Interactions` sessions, and `KnowledgeCompiler` could launder `raw/clips/` into `trusted_agent`. | Upgraded to **Monotonic Session Taint Latch (`session_tainted`)**, quarantined tool-less `store=False` reader for untrusted docs, and **monotonic taint inheritance** across `KnowledgeCompiler` & `VaultBridge` (§5.3, §5.5). |
| **CRITICAL** | `NOW.md` / `bases/` / `.obsidian/` / `.git/hooks/` lacked `L2` protection, and `jarvis_memory` lacked a capability tier. | Classified `jarvis_memory` writes as **`L2` minimum** (blocked when tainted) and locked all Tier-1 control files behind strict allowlist + `L2`/`L3` checks (§5.4, §5.5). |
| **CRITICAL** | Naive `valid_to` closure destroyed weekly recurring rules when applying one-off schedule overrides. | Added `fact_kind` (`standing_rule`, `occurrence_override`, `cancellation`, `state_fact`), `rrule`, `schedule_tz`, `overrides_edge_id`, and a **Two-Layer Temporal Resolver** (§4.1, §5.1). |
| **CRITICAL** | `gemini-3.8-live-extended-thinking` lacked `ContextWindowCompression` & `SessionResumption` (causing 2m/15m drops), ignored `tool_call_cancellation`, and risked stale `send_tool_response` or `IN_PROGRESS` deadlocks. | Rewrote `run_jarvis_live_session` with `ContextWindowCompressionConfig`, `SessionResumptionConfig`, `go_away` reconnect, `interaction_status`, `cancelled_call_ids` guard, `try/except` non-deadlocking `FunctionResponse`, serialized `send_lock`, and delta-gated `pump_video()` (§5.5). |
| **MAJOR / MINOR** | Live Voice `L3` MCP Elicitation deadlock/self-confirmation; Plane 1 vs Plane 2 episodic split-brain; compaction destroying `evidence_chunk`; missing `quiet_hours`/cooldowns & `proactive_audio` gating; missing `entity_aliases` & untrusted-repo defaults. | Added **Out-of-Band Approval Bridge** (`out_of_band_challenges`), `jarvis/episodic/YYYY-MM.jsonl` canonical Plane-1 ledger, `COMPACTED_FROM` append-only compaction, `notification_gate` + PTT/wake-word mic gating, `entity_aliases`, and `untrusted_external` defaults for 3P repos/PRs (§3.1, §4.1, §5.3, §5.5). |
