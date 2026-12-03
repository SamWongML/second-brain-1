# Deep UI/UX Design Research: SOTA Minimalist Agentic Second Brain ("Cortex-Jarvis")

> **Purpose:** Ground the interactive HTML design of **Cortex-Jarvis** in verified, best-in-class web & PKM UI exemplars, Edward Tufte / Dieter Rams visual minimalism, late-2026 agentic UX patterns, and Modern Web Guidance platform standards—before subjecting every proposed screen, feature, and UI component to an adversarial multi-agent justification debate.

---

## 1. Benchmark Study: Best-in-Class Minimalist Second Brain & Calm Instrument Exemplars

### 1.1 Analog Ink, Digital Paper & High Data-Ink Ratio
| Exemplar | Signature Pattern | Lesson for Cortex-Jarvis |
| :--- | :--- | :--- |
| **Flexoki & Obsidian Minimal** (Steph Ango / kepano) | Subtractive ink-on-warm-paper neutrals (`#FFFCF0` paper / `#100F0F` inky charcoal) with muted chromatic accents calibrated to avoid glare in light and harsh pure-black contrast in dark mode. | Adopt a tactile, warm-paper light mode + inky-obsidian dark mode via CSS `light-dark()` and `color-scheme: light dark`, eliminating generic sterile white or neon-purple AI gradients. |
| **iA Writer & Readwise Reader** | Zero persistent formatting toolbars; optimal `60ch–68ch` reading measure; warm highlighter treatments; typography *is* the interface. | Treat the compiled Markdown wiki surface as a quiet reading/writing manuscript—no permanent chrome or noisy icon strips. |
| **Edward Tufte & Gwern Branwen** | Maximize data-ink ratio; eliminate heavy card boxes and vertical table gridlines in favor of single 1px hairlines, lining tabular numerals, and **margin sidenotes (marginalia)**. | Style Obsidian `.base` tables and provenance metadata using hairline rules, tabular numerals, and clean margin/inspector disclosures rather than boxed dashboard widgets. |
| **Sublime & MyMind** | Zero folder-tree anxiety; serene whitespace; curated visual typography that turns clips and notes into calm artifacts instead of a "Collector's Fallacy" attic. | Reject permanent multi-level folder trees as the primary navigation; surface knowledge through active focus, associative trails, and instant recall (`⌘K`). |

### 1.2 Associative Navigation Without the "Graph Hairball"
| Exemplar | Signature Pattern | Lesson for Cortex-Jarvis |
| :--- | :--- | :--- |
| **Vannevar Bush (Memex, 1945) & Andy Matuschak (Sliding Panes)** | Clicking an associative link extends a visible **Associative Trail** (horizontally stacked panes / trail rail) rather than destroying prior context. | Make Bush's Associative Trails first-class: show the active reasoning chain (e.g., `Go VerifyToken` → `contract://proto/auth` → `Rust sign_ed25519` → `ADR-2026-014`) with zero context loss. |
| **Local Egocentric Neighborhoods & Graph Breadcrumbs** | Global force-directed "galaxy brain" graphs degrade into unreadable hairballs past 500 nodes. Effective PKM UIs show only the **1–2 hop egocentric neighborhood** with typed semantic edges (`CALLS_RPC`, `GOVERNED_BY_ADR`, `MENTIONS`). | Do **not** build a decorative floating physics hairball. Render a structured, scannable, interactive local neighborhood + associative trail with typed edges and HippoRAG 2 PPR weights on demand. |
| **Reflect & Capacities** | Instant inline link hovercards/peeks and object-type clarity (`ADR`, `Concept`, `Code Symbol`, `Raw Clip`, `Episodic Rule`) using restrained muted ink accents. | Use native `popover="hint"` / hover previews for wikilinks and citations so users can verify provenance without breaking flow. |

### 1.3 Command-First Ergonomics, Ambient Voice & Bi-Temporal Calm
| Exemplar | Signature Pattern | Lesson for Cortex-Jarvis |
| :--- | :--- | :--- |
| **Linear & Raycast** | Ultra-crisp `⌘K` universal command/recall palette, keyboard-first navigation, hairline borders, weight contrast over size bloat, zero visual waste. | Centralize navigation, search, mode switches, and infrequent preferences inside a native `<dialog>` Command Palette (`⌘K`), keeping top chrome single-row and under 10% viewport height. |
| **Granola** | "Ditch the chatbot window." Ambient voice & AI compilation silently structure notes in-place rather than appending endless vertical chat bubbles. | Replace a noisy chat-wall with a calm, compact **Ambient Jarvis Bar** (PTT/wake-word state, live transcript pulse, non-blocking tool badge) that updates workspace artifacts or triggers a calm approval card. |
| **Notion Calendar (Cron) & Things 3** | Borderless editorial daily agenda; muted micro-typography for timestamps; quiet "Now" indicator; clear visual distinction between recurring rules and single-day overrides. | Visualize Cortex-Jarvis's **Two-Layer Bi-Temporal Resolver** (`standing_rule` vs `occurrence_override`) cleanly in the daily timeline—showing *why* today's 3pm sync moved to 4pm without deleting next Tuesday's recurring rule. |
| **Obsidian v1.14+ Bases** | Native `.base` YAML files rendering live **Table** and **Kanban** views with computed formulas (`age_days`, `is_active`) directly over Markdown frontmatter. | Include a serene Tufte-styled `.base` surface supporting real Table ↔ Kanban switching and sortable columns over authentic ADR & task records. |

### 1.4 Calm Agentic Trust, Provenance & Zero-Trust HITL Approvals
| Pattern | Best Practice (2025–2026) | Application to Cortex-Jarvis |
| :--- | :--- | :--- |
| **Risk-Tiered Calm (`L0`–`L3`)** | Low-risk `L0`/`L1` actions stay quiet; only irreversible `L3` external actions interrupt with an explicit review surface. | Reserve high-contrast amber/rust accents exclusively for `untrusted_external` taint status, ADR invariant conflicts, and pending `L3` Out-of-Band approvals. |
| **Minimalist Approval Sheet (OOB `L3`)** | Plain-language intent statement + exact payload diff + cryptographic challenge metadata + crisp `Approve` / `Edit` / `Deny` actions; collapses into a quiet audit receipt after resolution. | Use a native modal `<dialog>` for Out-of-Band `L3` approvals (matching stakes to interruption), never auto-approving via voice. |
| **Progressive Disclosure of AI Internals** | Avoid cluttering prose with noisy percentages; keep `gemini-decision-1` triage/rerank/sufficiency telemetry behind an opt-in inspector or dedicated recall trace, displaying categorical confidence bands by default with exact calibrated values on demand. | Make the System-1 retrieval trace genuinely inspectable (Stage 0 triage, Stage 1–2 Quad-Channel + PPR, Stage 3 micro-batch utility + Global Sufficiency Gate) without turning the writing canvas into a telemetry cockpit. |

---

## 2. Modern Web Platform Constraints (from Modern Web Guidance)

1. **Content-First Noise Reduction:** Single-row persistent top chrome well under 12% viewport height; secondary panels behind `<details>` or `popover`; blocking modal `<dialog>` reserved for consequential actions (`L3` approval & `⌘K` command surface).
2. **Color & Theming:** `<meta name="color-scheme" content="light dark">` + tiny inline FOUC-prevention script; `:root:has(> head > meta[name="color-scheme"][content=...])` mapping; `light-dark()` with `@media (prefers-color-scheme: dark)` fallback; WCAG ≥4.5:1 text contrast and ≥3:1 non-text boundary/focus contrast; Forced Colors Mode (`@media (forced-colors: active)`) fallbacks; `color-mix(in oklab, ...)` only.
3. **Typography & Layout:** `rem` font sizes only (never `px`); unitless `line-height`; `min-block-size` (never fixed `height` on text controls); `60ch–68ch` reading measure; `text-wrap: balance` on headings/`<th>` and `text-wrap: pretty` on prose; `@layer reset, base, theme, components, utilities;` without global `*` resets; container queries (`container-type: inline-size`) for responsive adaptation.
4. **Native Overlays & Transitions:** `<dialog closedby="any">` + `showModal()` + `closedBy` fallback + `overscroll-behavior: contain` (`dialog:modal` + `overflow: hidden` on `::backdrop`); `@starting-style` + `transition-behavior: allow-discrete` + `overlay` with reduced-motion guards; `document.startViewTransition()` with `prefers-reduced-motion: reduce` and programmatic heading focus routing (`tabindex="-1"`).
5. **Accessible Semantic Tables & Disclosures:** Semantic `<table>` with `<caption>`, `<th scope="col"><button type="button" aria-description="Sortable">`, `aria-sort` on `<th>`, `Intl.Collator` sorting moving existing `<tr>` nodes via `moveBefore` (with fallback), single visually-hidden `role="status"` announcer; native `<details>` + `::details-content` + `interpolate-size: allow-keywords` without headings inside `<summary>`.

---

## 3. Strawman Candidate Proposal (Input to Multi-Agent Design Debate)

To ensure **every single screen, feature, and UI component earns its pixels**, the following intentionally broad strawman proposal is submitted to our 3-agent design debate panel for ruthless pruning, merging, or justification:

### Candidate Screens (6 Proposed — Debate Target: Cut/Merge to the Vital Few)
1. **Screen A — `Today` (Jarvis Daily Focus & Bi-Temporal Stream):** Morning briefing, `NOW.md` sprint focus, Bi-Temporal timeline (standing rules vs occurrence overrides), pending Out-of-Band `L3` approval card, quick capture input, daily stats widget (notes compiled, tokens spent, streak).
2. **Screen B — `Wiki & Trails` (Karpathy Dual-Plane Reader + Memex Sliding Trail):** Compiled Markdown note with `<!-- cortex:compiled -->` boundary indicators, frontmatter properties panel, raw source diff toggle (`raw/` vs `wiki/`), Andy Matuschak horizontal sliding trail / pane stack, inline wikilink hover previews, Tufte marginalia sidenotes.
3. **Screen C — `Recall & System-1` (Hybrid Search + `gemini-decision-1` Inspector):** Unified natural-language / symbol search bar, Stage 0 domain probabilities & hop budget visualization, Stage 1–2 Quad-Channel (LanceDB, SQLite FTS5 trigram, rustworkx PPR, Bi-Temporal) recall breakdown, Stage 3 micro-batch tail-utility rerank scores, Global Sufficiency Gate indicator, untrusted-batch isolation lane.
4. **Screen D — `Bases` (Obsidian v1.14+ `.base` Database Views):** Switch between `adrs.base`, `adr-alerts.base`, and `jarvis-tasks.base`; Table view (sortable, live formula columns like `age_days`) + Kanban view (`draft` / `accepted` / `superseded`); inline filter bar; YAML source peek.
5. **Screen E — `Code & Graph` (Polyglot SCIP Call-Graph + Local Neighborhood):** Interactive force-directed/egocentric knowledge & code graph linking Rust/Go symbols via `contract://proto/...` to ADRs, Git Working-Tree Delta Overlay status (`scip_base` / `dirty_overlay` / `tombstone`), code chunk viewer (`cAST`).
6. **Screen F — `Jarvis Live & Guard` (Voice Console, Zero-Trust Audit & Budget):** Full-screen voice waveform & transcript chat log, Monotonic Session Taint Latch switch & quarantined reader simulator, MCP `2026-07-28` 7-tool inspector, Google AI Pro \$10/mo budget meter, Nightly Lint ledger (`log.md`).

### Candidate Persistent Chrome & Global Components (Debate Every Single One)
- **C1:** Top Navigation Bar (Brand wordmark + Screen tabs + `⌘K` search pill + Taint Latch indicator + Theme toggle + Live Voice trigger + Budget badge)
- **C2:** Left Persistent Sidebar (Vault folder tree: `raw/`, `wiki/`, `projects/`, `bases/`, `jarvis/`, `daily/` + Recent files + Tag cloud)
- **C3:** Right Persistent Inspector Panel (Local mini-graph + Backlinks + Outgoing links + Frontmatter YAML editor)
- **C4:** Floating Bottom Ambient Voice Pill (`gemini-3.8-live` PTT / waveform / active non-blocking tool pill)
- **C5:** Command Palette Modal (`<dialog>` triggered by `⌘K` / `/`)
- **C6:** Out-of-Band `L3` Approval Modal (`<dialog>` for cryptographic challenge sign-off)
- **C7:** Inline Wikilink / Citation Hovercards (`popover="hint"`)
- **C8:** Toast Notification Stack (Non-blocking feedback respecting `notification_gate`)
