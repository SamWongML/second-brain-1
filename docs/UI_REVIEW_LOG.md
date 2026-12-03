# Cortex-Jarvis UI Research, Multi-Aspect Review & Verification Log

To ensure the interactive HTML interface ([index.html](file:///Users/demon/.gemini/antigravity/worktrees/second-brain-1/modern_web_guidance_sota/index.html)) and design rationale ([UI_RESEARCH_AND_DEBATE.md](file:///Users/demon/.gemini/antigravity/worktrees/second-brain-1/modern_web_guidance_sota/docs/UI_RESEARCH_AND_DEBATE.md)) meet late-2026 standards for **minimalist aesthetics, PKM ergonomics, Cortex-Jarvis architectural/security fidelity, and Modern Web Guidance**, the implementation was audited by independent specialist review subagents and deterministic static/contrast/syntax verification.

---

## Review Panel Summary

| Reviewer | Audit Mandate | Outcome / Findings | Resolution Status |
| :--- | :--- | :--- | :--- |
| **1. Live Browser Visual & UX QA Auditor** (`browser`) | Live Chrome DevTools rendering, Desktop (`1440x900`) & Mobile (`375x812`), Light/Dark themes, interactive flow QA | **Blocked in Host Environment** (`EPERM: operation not permitted` reading Chrome `DevToolsActivePort`) | Reported transparently; automated JS syntax (`node --check`), DOM/CSS static audit, and WCAG contrast verification ran cleanly instead |
| **2. Minimalist Design & PKM Ergonomics Reviewer** | `3 + 1` minimalism, Round 2 debate guardrails, anti-Collector’s-Fallacy rules, Bush/Luhmann/Forte fidelity, keyboard ergonomics | **0 Critical, 5 Major, 7 Minor** | **100% Resolved** |
| **3. Cortex-Jarvis SOTA Architecture & Security Reviewer** | `RESEARCH.md` / `ARCHITECTURE.md` / `SOTA_REVIEW_LOG.md` blocklist, Zero-Trust `session_tainted` enforcement, `L3` `SEP-2322`, Bi-Temporal resolver | **3 Critical, 2 Major, 4 Minor** | **100% Resolved** |
| **4. Modern Web Guidance & Accessibility Reviewer** | WCAG 2.2 AA contrast, Forced Colors / High Contrast cascade, WAI-ARIA `tablist`, `sortable-table` `moveBefore()`, focus preservation, IME safety | **4 Critical, 10 Major, 9 Minor** | **100% Resolved** |

---

## Key Findings & Mitigations Applied

### 1. Security & SOTA Architectural Fixes (Reviewer 3)
| Severity | Finding | Mitigation Applied in `index.html` |
| :--- | :--- | :--- |
| **CRITICAL** | `updateAdrStatus()` (`.base` table `<select>`, Kanban move, `patchNote`) and `btn-commit-trail` bypassed `state.sessionTainted` `L2` enforcement; `btn-commit-trail` could also launder untrusted clips into `trusted_agent`. | Enforced `if (state.sessionTainted)` fail-closed staging diversion in `updateAdrStatus()`, `compileRawItem()` (for trusted items), and `btn-commit-trail`. `btn-commit-trail` now inherits `trust_level: 'untrusted_external'` monotonically whenever `preset.untrustedCount > 0`, enqueues `REPLACE_DOC_CHUNKS`, and logs to `eventsLog`. |
| **CRITICAL** | `#l3-new-time` `required` blocked `Cancel` / `Decline` submit buttons in `#l3-dialog`. | Added `formnovalidate` to `Cancel` and `Decline` buttons inside `#l3-form`. |
| **MAJOR** | `#l3-dialog` ignored `#l3-notify`, lacked `HH:MM` / `jti` / expiry validation, mutated `standing_rule` in-place, and omitted OAuth 2.1 URL Mode. | Added `^([01]\d|2[0-3]):[0-5]\d$` validation, nonce/expiry check, `#l3-notify` read & audit log, proper `validTo` closure when editing a `standing_rule`, and interactive **Form Mode / URL Mode (OAuth 2.1 + PKCE)** switcher. |
| **MAJOR / MINOR** | Non-monotonic `outboxPending` `seq` across flushes; Live Voice `IN_PROGRESS` trap after `L3` resolved; drag-drop filename overwritten; `Cmd+K` empty `Enter` hit blocked `obsidian eval` first; Sufficiency Gate pill omitted `conf >= 0.75`; `.base` `age_days` omitted `.isEmpty()`. | Added monotonic `enqueueOutbox()`, 600ms completion back to `IDLE`, `preserveFilename` guard on drop, reordered `Cmd+K` hits with `ArrowUp`/`ArrowDown` selection, added `conf` to Sufficiency Gate pill, restored `.isEmpty()` formula guard, and wired snapshot-specific code excerpts in `#snap-select`. |

### 2. Modern Web Guidance & Accessibility Fixes (Reviewer 4)
| Severity | Finding | Mitigation Applied in `index.html` |
| :--- | :--- | :--- |
| **CRITICAL** | Dark-mode `.btn-primary` had `2.11:1` contrast (`#fffdf8` on `#7db8df`). | Added `--on-accent` token (`#fffdf8` light / `#111b22` dark, `> 8:1` contrast in both modes). |
| **CRITICAL** | `:root:has(> head > meta[name="color-scheme"])` `(0,4,0)` specificity overrode `@media (forced-colors: active)` and `@media (prefers-contrast: more)`. | Included `:root:has(> head > meta[name="color-scheme"])` inside both `@media (prefers-contrast: more)` and `@media (forced-colors: active)` blocks so High Contrast & Forced Colors always win. |
| **CRITICAL** | Vault `.lens-tabs` lacked roving `tabindex`, `ArrowLeft`/`ArrowRight`/`Home`/`End`, `aria-controls`, `role="tabpanel"`, and focus retention. | Implemented full WAI-ARIA `tablist`/`tab`/`tabpanel` contract with roving `tabindex`, keyboard arrow navigation, `aria-controls`, and focus restoration onto the active tab. |
| **CRITICAL** | `#adrs-base-table` sort rebuilt DOM via `replaceChildren()`, losing button focus and violating `sortable-table`. | Implemented `sortAdrTableInPlace()` using `tbody.moveBefore(row, null)` (with `appendChild` fallback), `table.startViewTransition()`, `aria-sort` sync (starting on `'age'`), and preserved sort-button focus. |
| **MAJOR / MINOR** | `renderWorkspace()` wiped focus across controls; `#cmdk-dialog` retained stale text and missed `<button type="submit">` + focus on reopen; static `aria-label` hid dynamic header text; inert `#sr-alert` behind `#ingest-dialog`; missing `aria-pressed` on segmented pills; `.hop-card.is-masked` opacity dropped contrast; missing modifier guard on shortcuts; inline `style` attributes & coarse-pointer touch target regression. | Added `preserveFocusAndScroll()` with stable `data-focus-key`s; reset & focus `#cmdk-input` on open + added `<button type="submit">` & `submit` handler; removed static `aria-label` overrides and added `storage` + `matchMedia` theme sync; added in-modal `#ingest-error` `role="alert"`; added `aria-pressed` / `aria-expanded` / `aria-controls`; removed opacity drop on `.is-masked`; guarded global shortcuts against `metaKey || ctrlKey || altKey`; removed all inline `style` attributes and unified primary `<nav>` `<ul>`. |

### 3. Minimalist & PKM Ergonomics Fixes (Reviewer 2)
| Severity | Finding | Mitigation Applied in `index.html` & `UI_RESEARCH_AND_DEBATE.md` |
| :--- | :--- | :--- |
| **MAJOR** | `1 · Desk` `raw/` disclosure opened by default; missing `j/k` list/hop navigation; backlink inside `.base` Side-Peek clobbered `.base` view; row/card click didn't open Side-Peek; `rawQueue >= 7` failed silently for sighted users. | Collapsed `raw/` `<details>` by default per Round 2 Guardrail; implemented `j/k` stepping across Desk queue, Vault notes, and Trails hops (`aria-current="step"`); backlinks inside Side-Peek now update `sidePeekNoteId` in place; clicking `.base` rows/Kanban cards opens Side-Peek; added visible `#ingest-error` banner. |
| **MINOR** | `[` / `]` drift vs `UI_RESEARCH_AND_DEBATE.md`; `Esc` didn't close non-modal Side-Peek / Voice strip; Trail exports omitted edge marginalia & preset provenance; `Desk` showed `BYDAY=TU` on Thursday Dec 3. | Bound `[` / `]` to cycle `Notes · Bases · Lint` and `\` to toggle Vault index; wired `Esc` to close Side-Peek/Raw Platen/Voice strip; included preset-scoped `edgeNotes` in Context Pack, `.canvas`, and `Promote Trail to wiki/`; aligned `ep-rule-arch-sync` to `BYDAY=TH` (`Thu Dec 3` $\leftrightarrow$ `Next Thu Dec 10`). |
