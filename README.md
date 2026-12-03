# Cortex-Jarvis: SOTA Agentic Second Brain & Personal Assistant

**Cortex-Jarvis** is the research synthesis and late-2026 State-of-the-Art (SOTA) backend architecture for an AI-native Second Brain combining:
- **Human-Inspectable Knowledge IDE:** **Obsidian v1.15.x** (`.md`, `.base` YAML databases with v1.14 `kanban`/`table` views, `.canvas`, Keychain, `obsidian` CLI IPC, and `obsidian-headless`) grounded in **Vannevar Bush’s Memex (1945)**, **Tiago Forte’s CODE/PARA**, and **Andrej Karpathy’s LLM Wiki (2026)**.
- **Sub-15ms Rebuildable Indexed Triad:** **SQLite 3.47+ (`WAL` + external-content `FTS5 trigram`)**, **`rustworkx`** (Copy-on-Write immutable `PyDiGraph` snapshots for HippoRAG 2 Personalized PageRank & polyglot call graphs), and **LanceDB** (Arrow `IVF-HNSW-SQ` + Lance-native FTS BM25).
- **Google AI Pro System-1 Reranking & Frontier Stack:** **`gemini-decision-1`** (`v1beta` Decisions API, Paid Tier 1 via Google AI Pro \$10/mo developer credits), **`gemini-embedding-2`** (`1536d` unified multimodal), **`gemini-4-argon`/`carbon`** (`v1` Interactions), **`deep-research-preview-04-2026`**, and **`gemini-3.8-live-extended-thinking`** (`behavior="NON_BLOCKING"` real-time voice & vision).
- **Polyglot Software R&D & MCP `2026-07-28`:** Content-addressed Tree-sitter `cAST` chunking, CI **SCIP** + Git Working-Tree Delta Overlay, scoped cross-language contracts (`.proto`, OpenAPI, GraphQL, FFI), and **Stateless Streamable HTTP MCP** (`SEP-2243`, `SEP-2322`, `SEP-2575`) with Zero-Trust quarantine.

---

## Architecture Summary Matrix

| Subsystem | SOTA Stack Choice | Key Engineering Guarantee |
| :--- | :--- | :--- |
| **Plane 1 (Truth)** | Obsidian v1.15+ (`raw/`, `wiki/`, `bases/`, `jarvis/`, `episodic/*.jsonl`) + Git | 100% human-readable; Plane 2 indexes are deterministically rebuildable from Plane 1. |
| **Plane 2A (Ops + Graph)** | SQLite 3.47+ WAL (`FTS5 trigram`, Outbox) + `rustworkx` CoW (`LadybugDB` scale-up seam) | <0.3ms exact symbol search; <3ms lock-free HippoRAG 2 PPR; crash-safe `REPLACE_DOC_CHUNKS` Outbox. |
| **Plane 2B (Hybrid Vector)** | LanceDB Embedded (`1536d` cosine HNSW + Lance-native FTS, `Qdrant` scale-up seam) | 4–12ms P95 hybrid recall with `int64` temporal pre-filters and scheduled `table.optimize()`. |
| **System-1 Reranker** | `gemini-decision-1` (`v1beta`, Paid Tier 1) + `LocalCrossEncoderAdapter` fallback | ~150ms calibrated scoring (0 output tokens, \$0.10/1M in), isolated untrusted batches, Global Sufficiency Gate. |
| **Polyglot Code** | `tree-sitter-language-pack` `cAST` + CI `index.scip` + Git Delta Overlay | Zero branch-checkout re-embedding waste; generated-code filtering; cross-language `contract://` edges. |
| **Jarvis & Security** | `gemini-3.8-live` / `extended-thinking` + Two-Layer Temporal Resolver + Monotonic Taint Latch | `Compression + Resumption + GoAway` resilience; recurring habits vs one-off overrides; Out-of-Band `L3` approvals. |

---

## Document Index

1. **[Deep Research Report (`docs/RESEARCH.md`)](file:///Users/demon/codes/second-brain-1/docs/RESEARCH.md)** — Primary-source synthesis covering Vannevar Bush (*As We May Think*, 1945), Engelbart, Luhmann, Bell/Tietze, Forte, Karpathy’s *LLM Wiki* (2026), Obsidian v1.8–v1.15.x, `Jev` vs. `gemini-decision-1` on Google AI Pro, 2026 hybrid/graph databases, HippoRAG 2 / Graphiti / *MemoryAgentBench*, polyglot `cAST`/SCIP, MCP `2026-07-28`, and Jarvis security.
2. **[System Architecture & Design (`docs/ARCHITECTURE.md`)](file:///Users/demon/codes/second-brain-1/docs/ARCHITECTURE.md)** — Complete technical specification including Mermaid diagrams, Obsidian vault & `.base` schemas, SQLite & LanceDB DDL, deep-module interfaces, working `google-genai >= 3.5.0` Python reference code, MCP `2026-07-28` wire security, Zero-Trust quarantine, \$10/mo Google AI Pro budget, and 4-phase implementation roadmap.
3. **[SOTA Multi-Aspect Review Log (`docs/SOTA_REVIEW_LOG.md`)](file:///Users/demon/codes/second-brain-1/docs/SOTA_REVIEW_LOG.md)** — Complete audit trail of the 4 parallel specialist reviews (Retrieval/DB, Obsidian/PKM, Polyglot/MCP, Jarvis/Security) and every architectural fix incorporated.
4. **[Minimalist Interactive HTML Prototype (`index.html`)](file:///Users/demon/codes/second-brain-1/index.html)** — Zero-dependency, Flexoki Paper & Obsidian Ink interactive UI prototype embodying the 4 debate-justified workspaces (`Today`, `Trails`, `Recall`, `Bases`) and calm overlays (`Guard`, `⌘K`, `L3` Out-of-Band Sign-Off, provenance hovercards, and ambient `Voice`).
5. **[Deep UI/UX Design Research (`docs/UI_DESIGN_RESEARCH.md`)](file:///Users/demon/codes/second-brain-1/docs/UI_DESIGN_RESEARCH.md)** — Benchmark analysis of leading minimalist second brain & calm-software exemplars (Flexoki/Obsidian Minimal, iA Writer, Tufte/Gwern, Matuschak/Memex sliding panes, Linear/Raycast, Granola, Cron/Things 3).
6. **[Multi-Agent UI Design Debate Log (`docs/UI_DEBATE_LOG.md`)](file:///Users/demon/codes/second-brain-1/docs/UI_DEBATE_LOG.md)** — Two-round, three-agent adversarial justification debate pruning 6 screens and 8 global chrome items down to every pixel-earned component.
7. **[Multi-Aspect UI Review & Verification Log (`docs/UI_REVIEW_LOG.md`)](file:///Users/demon/codes/second-brain-1/docs/UI_REVIEW_LOG.md)** — Three-reviewer audit (Aesthetic/Minimalism, Modern Web & WCAG 2.2 AA Accessibility, Domain Fidelity & QA) plus live Chromium verification outcomes.

---

## Quickstart Implementation Roadmap

1. **Provision Google AI Pro Paid Tier 1:** Claim your \$10/month Google Developer Program credits in Google AI Studio (with Cloud Billing prepay linked) to disable training-data logging and unlock 1,500 RPM / 1M TPM on `gemini-decision-1`.
2. **Phase 1 — Core Triad & Vault Compiler:** Stand up `SQLite WAL + Ext-Content FTS5 + Outbox`, `LanceDB`, `rustworkx` CoW snapshots, `VaultBridge` (`ruamel.yaml`), and `RetrievalEngine`.
3. **Phase 2 — Polyglot Code & MCP `2026-07-28`:** Add `cAST` + CI `index.scip` + Git Delta Overlay and expose the 7 static MCP meta-tools (`<= 1,000` tokens) to your coding agents.
4. **Phase 3 & 4 — Jarvis Episodic, Proactive & Live Voice:** Enable `episodic/*.jsonl` Two-Layer Temporal Resolution, `notification_gate`, Monotonic Taint Latch + Out-of-Band `L3` approvals, and the `gemini-3.8-live-extended-thinking` WebSocket supervisor.
