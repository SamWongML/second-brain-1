# SOTA Agent Second Brain & Polyglot R&D Backend — Architecture Blueprint (v2-Curated)

> **Scope Notice:** This repository contains **planning, deep research, adversarial debate, and architecture blueprint deliverables only** (Markdown design documents and the self-contained interactive review page `index.html`). No production application code or package manifests live here.

## Interactive Review Deliverable

- **[`index.html`](./index.html)** — Comprehensive, self-contained, offline-ready interactive HTML review page presenting all four pillars (R1 Deep Research & Source Matrix, R2 Curated Blueprint v2 with inline SVG architecture & Pattern B-8 diagrams, R3 Multi-Subagent Adversarial Debate & 20-Item Curation Ledger, and R4 Roadmap, Golden Eval & `$10/mo` Google AI Pro Budget Calculator).

## Design & Research Documents (`docs/`)

1. **[`docs/01-research-synthesis.md`](./docs/01-research-synthesis.md)** — **R1 Deep Research Synthesis:** Grounded survey of Obsidian (`v1.9`–`v1.16.0 EA`), Andrej Karpathy's `llm-wiki.md` (3 layers, 3 operations, scaling ceilings), TypeSafe AI `jev` & Google `gemini-decision-1` (`v1beta/decisions` + Google AI Pro `$10/mo` credit bridge), hybrid/graph databases (including Kuzu archival, CozoDB unmaintained, DuckDB `vss` persistence hazards), multi-hop retrieval (`HippoRAG 2`, `LazyGraphRAG`, `Graphiti`, `RepoGraph`, `MUVERA`), MCP `2026-07-28`, polyglot code intelligence, and Epistemic Guard (`arXiv:2611.27095`).
2. **[`docs/02-tech-stack-and-architecture.md`](./docs/02-tech-stack-and-architecture.md)** — **R2 Curated Architecture Blueprint v2 (Post-Debate Final):** Single static Rust binary (`rmcp` v3.x + `reqwest` + `ort` INT8 + `petgraph` bidirectional CSR+CSC PPR + `Tree-sitter`/`ast-grep-core`/`grep-searcher`) + SQLite WAL (with Trust-Tier Monotonicity triggers & Transactional Outbox) + `.brain/events.jsonl` + `Qdrant Edge` (`qdrant-edge` / `LanceDB` / `sqlite-vec` `<150K`; standalone `qdrant` Profile B `>500K`), Trust-Partitioned Pattern B-8 `gemini-decision-1` (`$0.000622–$0.000657`/query), 8-control Minimum Viable Security Floor (MVSF), Obsidian `.base`/`.canvas` UX, and ADRs (`ADR-001`..`ADR-007`).
3. **[`docs/03-adversarial-debate-and-curation.md`](./docs/03-adversarial-debate-and-curation.md)** — **R3 Multi-Subagent Adversarial Design Review:** Full Round 1 & Round 2 cross-rebuttals across 4 specialized debaters (Systems/DB, Security/Provenance, Polyglot R&D/AI Retrieval, Pragmatism/UX), 8 empirical falsifications, 6 battleground resolutions, complete **20-Item Accepted/Modified/Rejected Curation Ledger**, and recorded minor dissents (`Qdrant Edge` vs `Embedded LanceDB`; Pattern B-15 Light tie-breaker).
4. **[`docs/04-implementation-roadmap-and-evals.md`](./docs/04-implementation-roadmap-and-evals.md)** — **R4 Phased Roadmap, Golden Eval Harness & Google AI Pro Runbook:** Phases 0–4 exit gates, Golden Ablation tie-breaker, workstation RAM budgets (`~120–180 MB` idle / `~0.9–1.4 GB` active peak), and Paid Tier 1 billing/privacy/quota guardrails.

## Headline v1 → v2-Curated Impact

| Metric | Candidate v1 (Pre-Debate) | Curated v2 (Final) |
| :--- | :--- | :--- |
| **Default Daemons / Docker** | 7+ processes + Docker VM | **1 static Rust binary, 0 daemons** |
| **Workstation RAM Footprint** | ~38.5–50+ GB concurrent active | **~120–180 MB idle / ~0.9–1.4 GB active** |
| **`gemini-decision-1` Cost / Query** | `$0.000966` (`10,352` q / `$10`) | **`$0.000622–$0.000657`** (`15,220–16,077` q / `$10`) |
| **Interactive MCP Synthesis** | `$0.30`/call `carbon` double-bill | **`direct_return` (<300 ms, $0 Stage 3)** |
