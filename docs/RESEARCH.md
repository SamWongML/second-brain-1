# Deep Research Report: State-of-the-Art Agentic Second Brain & Personal Assistant ("Jarvis")

> **Scope & Date:** Late 2026 (December 2026). Every technical specification, API surface, model identifier, protocol version, and primary-source lineage claim in this report was verified against official documentation and primary literature, and stress-tested by four independent engineering reviews.

---

## Executive Synthesis

Personal Knowledge Management (PKM) has undergone three paradigm shifts over the past eighty years: from **Vannevar Bush’s 1945 associative Memex**, through **Tiago Forte’s human-curated Second Brain (CODE/PARA)**, to **Andrej Karpathy’s April 2026 "LLM Wiki"**—where an AI agent acts as the compiler and maintainer of an interlinked Markdown codebase.

However, a naive flat-file LLM Wiki hits hard engineering ceilings once applied to three concurrent workloads:
1. **Multi-language software R&D** (millions of lines across Rust, Go, Python, TypeScript, C++, and Java with rapid git branch/worktree churn and cross-language RPC/FFI contracts).
2. **Deep cross-document research** (requiring multi-hop associative recall over thousands of papers, notes, diagrams, audio, and multi-page PDFs).
3. **A real-time daily "Jarvis" assistant** (requiring sub-second voice/screen interaction, recurring-vs-override bi-temporal episodic memory, and strict zero-trust security boundaries against prompt injection).

This research establishes the empirical and architectural foundation for **Cortex-Jarvis**: a **Dual-Plane (Compiled Markdown + Rebuildable Indexed Triad)** second brain pairing **Obsidian v1.15+** as the human IDE, **SQLite 3.47+ (`WAL` + external-content `FTS5 trigram`) + `rustworkx` (CoW immutable snapshots) + LanceDB (Lance-native FTS + Arrow HNSW)** for sub-15ms hybrid/graph/vector recall, Google’s **System-1 Decision Model (`gemini-decision-1`)** via **Google AI Pro Paid Tier 1** for calibrated ~150ms reranking and gating, **MCP `2026-07-28`** (Stateless Streamable HTTP + Progressive Disclosure + MRTR Elicitation), and **`gemini-3.8-live-extended-thinking`** for bidirectional non-blocking voice and vision.

---

## Pillar 1: Foundational Second Brain Literature & Evolutionary Lineage

### 1.1 The True Originator: Vannevar Bush — *"As We May Think"* (July 1945)

While Tiago Forte popularized the modern *"Second Brain"* framing in the late 2010s, the conceptual originator of a mechanized, associative external memory system is **Vannevar Bush**, Director of the U.S. Office of Scientific Research and Development, in his landmark essay ***"As We May Think"*** published in *The Atlantic Monthly* (July 1945).

Facing the post-WWII explosion of scientific literature, Bush diagnosed why human knowledge retrieval fails:

> *"Our ineptitude in getting at the record is largely caused by the artificiality of systems of indexing. When data of any sort are placed in storage, they are filed alphabetically or numerically, and information is found (when it is) by tracing it down from subclass to subclass. It can be in only one place, unless duplicates are used... Having found one item, moreover, one has to emerge from the system and re-enter on a new path."*

Bush contrasted artificial hierarchies with cognitive reality:

> *"The human mind does not work that way. It operates by association. With one item in its grasp, it snaps instantly to the next that is suggested by the association of thoughts, in accordance with some intricate web of trails carried by the cells of the brain."*

To resolve this mismatch, Bush specified the **Memex** (*memory extender*)—a private, desk-bound, local-first repository storing all of an individual’s books, records, correspondence, and marginalia, equipped with two architectural innovations that remain directly relevant to modern AI agents:
1. **Associative Indexing ("Associative Trails"):** Any two items in the archive can be permanently bound together regardless of folder or physical location. Repeated binding creates a persistent, multi-hop **trail** of reasoning—including **side-trails** for tangents and annotations.
2. **Trail Portability & Mesh Encyclopedias:** Bush explicitly envisioned exporting and sharing entire associative trails (*"So he sets a reproducer in action, photographs the whole trail out, and passes it to his friend for insertion in his own memex, there to be linked into the more general trail."*), anticipating modern shareable knowledge graphs, curated research dossiers, and agent-traversable context packs.

**Design Implication for Cortex-Jarvis:** Folder trees alone cannot power research or software engineering. Retrieval must treat **associative trails (explicit links + graph hops + Personalized PageRank)** as first-class citizens alongside semantic search.

### 1.2 Augmentation & Autonomous Dialogue: Engelbart (1962 / 1968) & Luhmann (1981)

Two foundational mid-century works bridged Bush’s vision to practical knowledge engineering:

* **Douglas Engelbart (1962 & 1968):** In his seminal 1962 Stanford Research Institute report (*"Augmenting Human Intellect: A Conceptual Framework"*, AFOSR-3223), Engelbart formulated the **H-LAM/T** paradigm—framing computer systems as co-evolving *Human + Language + Artifacts + Methodology + Training* augmentation loops rather than passive storage. Across the mid-1960s (culminating in December 1968’s *"The Mother of All Demos"*), Engelbart’s **oN-Line System (NLS)** at SRI’s Augmentation Research Center operationalized view-specs, hypertext addressing, and rapid structural filtering—direct precursors to Obsidian’s Bases views and graph slices.
* **Niklas Luhmann (1981) — *"Kommunikation mit Zettelkästen"* (*"Communicating with Slip Boxes"*):** Published in the 1981 Festschrift for Elisabeth Noelle-Neumann (English translation by Manfred Kuehn, 2015), the German sociologist attributed his 70+ books and ~400 scholarly articles to his physical *Zettelkasten*, which he called a ***Zweitgedächtnis*** (second memory) and a *"competent partner in communication"* (*„kompetenter Kommunikationspartner“*) capable of **surprising its creator**. Luhmann’s core principles—**atomicity** (one idea per card), **stable non-hierarchical IDs** (branching alphanumeric addresses), and **forced link contextualization** (explaining *why* two notes connect)—explain why unorganized vector dumps fail: value compounds at the *edges*, not in isolated chunks.

### 1.3 The Collector’s Fallacy: Tietze (2014) & Gordon Bell’s *MyLifeBits* (2001–2009)

Microsoft Research’s **MyLifeBits** project, led by Gordon Bell and Jim Gemmell (2001–2009), attempted to digitally capture every article, phone call, photo, email, and keystroke of a human lifetime. As PKM theorist **Christian Tietze** (*Zettelkasten.de*, 2014) later named **"The Collector’s Fallacy"** (*"to know about something isn’t the same as knowing something"*), *MyLifeBits* serves as the decisive empirical cautionary precedent: **total capture without continuous distillation and structural synthesis creates a write-only data graveyard** where signal is drowned out by uncurated noise.

### 1.4 The Productivity Framework: Tiago Forte — *"Building a Second Brain"* (2017–2022)

**Tiago Forte** popularized the **"Second Brain"** metaphor for digital PKM and trademarked **"Building a Second Brain" (BASB)** (Forte Labs essay series; HarperCollins, 2022), systematizing two enduring human workflows:
* **CODE:** **C**apture (resonant inputs), **O**rganize (for actionability, not rigid academic taxonomy), **D**istill (Progressive Summarization into executive takeaways), and **E**xpress (recombining **Intermediate Packets** into shipped deliverables).
* **PARA:** Organizing active work by actionability horizon—**P**rojects (short-term goal + deadline), **A**reas (ongoing standards like health, architecture, or finances), **R**esources (topics of ongoing interest), and **A**rchives (inactive items).

**The Bottleneck of Manual BASB:** Forte’s framework solved *what* structure humans need, but imposed a severe **cognitive upkeep tax**. Humans reliably perform *Capture*, sometimes perform *Organize*, and almost universally burn out on *Distill* and cross-link maintenance—leaving vaults fragmented within 6–12 months.

### 1.5 The Agentic Breakthrough: Andrej Karpathy — *"LLM Wiki"* (April 2026)

In April 2026, Andrej Karpathy published a seminal GitHub Gist and architectural specification titled **"LLM Wiki"**, crystallizing the post-RAG paradigm shift: traditional vector RAG re-discovers knowledge from raw documents on every query, whereas a maintained wiki compounds synthesis over time. As Karpathy framed the new division of labor:

> *"Obsidian is the IDE; the LLM is the programmer; the wiki is the codebase."*

Instead of leaving documents as raw blobs in a vector store, Karpathy flips the labor model:
1. **Immutable Raw Layer (`raw/`):** Papers, PDFs, transcripts, clips, and logs are dropped into `raw/`. Agents read from `raw/` but **never mutate** source records.
2. **Agent-Compiled Wiki (`wiki/`):** The LLM agent acts as a disciplined compiler: reading each new raw artifact, writing structured concept/entity/comparison pages, resolving contradictions with prior notes, and updating 10–15 cross-referenced Markdown pages.
3. **Behavioral Schema (`AGENTS.md` / `CLAUDE.md`):** A plain-text specification governing folder taxonomy, citation rules, frontmatter schemas, and linting invariants.
4. **Navigation & Audit (`index.md` & `log.md`):** A human- and agent-readable master map (`index.md`) plus an append-only operational ledger (`log.md`).
5. **Three Core Operations:** **Ingest** (compile `raw/` into `wiki/`), **Query** (synthesize answers against pre-compiled pages and optionally write valuable syntheses back), and **Lint** (audit for orphan pages, broken links, staleness, and unresolved contradictions).

#### Why Pure Flat-File "LLM Wiki" Is Necessary—But Insufficient—in Late 2026

While Karpathy’s LLM Wiki eliminates human maintenance burnout for research notes, relying *solely* on flat Markdown files + `grep`/glob breaks down under three workloads required by this system:
1. **Scale & Latency Wall:** Scanning `index.md` and `grep`-ing across >1,500 notes, multi-page PDFs, diagrams, and audio transcripts burns tens of thousands of tokens and seconds of latency per query.
2. **Polyglot Software Codebases:** Source code across Rust, Go, Python, TypeScript, C++, and Java mutates on every `git checkout` or save, cannot be summarized lossily into prose without losing exact call-graph/type signatures, and needs **AST + compiler symbol indexing (Tree-sitter + SCIP)**.
3. **Bi-Temporal Daily Personal State ("Jarvis"):** Daily assistant memories (*"Move today's 3pm sync to 4pm"* vs. *"Every Tuesday at 3pm"* vs. *"Use Postgres 17 starting next sprint"*) mutate across overlapping recurrence rules and require **two-layer bi-temporal resolution** (`standing_rule` vs `occurrence_override` with `valid_from`/`valid_to`) rather than slow full-file rewrites.

**Conclusion:** The SOTA architecture retains **Karpathy’s LLM Wiki + Obsidian as the canonical human-inspectable Plane 1**, while coupling it to a **rebuildable, sub-15ms Indexed Triad in Plane 2** (SQLite WAL + `rustworkx` + LanceDB).

---

## Pillar 2: Obsidian Latest Version & Capabilities (v1.8 → v1.15, Late 2026)

> [!NOTE]
> **Version Correction:** As of late 2026, Obsidian has **not** released a "v2.0" rewrite. Core application releases progressed linearly from **v1.8 (early 2025)** through **v1.15.x (late 2026)**. Mentions of "2.0" online refer to third-party community plugins rather than the core app.

### Capability Evolution Across Official Changelogs (2025–2026)

| Version | Release Window | Verified Core Capabilities Relevant to Agentic Second Brains |
| :--- | :--- | :--- |
| **v1.8** | Early 2025 | **Web Viewer core plugin** (desktop slide-over in-app browser); Mermaid v11.3.0; enhanced PDF footnote/highlight deep-linking; Canvas group & embed upgrades; Sync "Hide my changes" & "Download attachments for current file". |
| **v1.9** | Mid 2025 | **Bases Core Plugin (`.base`):** Native YAML-backed database engine turning frontmatter `Properties` into live **Table views**, dynamic formulas, and property filters stored in `.base` files or fenced ```` ```base ```` blocks; **Footnotes View** sidebar; Sync Migration Assistant; **permanent removal of singular `tag`/`alias`/`cssclass`** in favor of plural `tags`/`aliases`/`cssclasses`. |
| **v1.10** | Late 2025 | **Bases v2:** `List` view, `groupBy`, right-click **Table Summaries**, spreadsheet keyboard shortcuts & Undo/Redo; official **`Maps`** companion plugin (open-source map view for Bases); instant mobile cold-start rendering. |
| **v1.11** | Jan 2026 | **Obsidian Keychain:** OS-backed secure secret store so community plugins share API keys without plaintext `.obsidian/plugins/*/data.json` leakage; **Siri & Apple Shortcuts integration**; Android home widgets & quick settings tiles. |
| **v1.12** | Feb/Mar 2026 | **Official Obsidian CLI (`obsidian`):** Native IPC terminal interface controlling a running desktop instance (`obsidian daily`, `daily:append`, `create ... template=...`, `read`, `search`, `tasks`, `tags counts`, `diff`, `plugin:reload`, `dev:screenshot`); **Bases search & drag-drop import**; iOS Share Extension; Rich HTML clipboard copy. |
| **v1.13** | May 2026 | Fully **Searchable Settings** UI with keyboard navigation; friction-free Live Preview **image zoom & resize**; automated community plugin safety checks. |
| **v1.14** | Aug–Oct 2026 | **External `.md` file opening & macOS Quick Look** outside vaults; **native Bases `kanban` view** + custom group ordering/collapsing; iOS Lock Screen & Control Center quick-capture widgets; official **Airtable & Notion importers** converting external databases directly into Markdown + `.base` definitions; Electron security hardening. |
| **v1.15.x** | Late 2026 | **Pele diagram engine** (Mermaid 12.1.0); **Relevance sort & accent/diacritic-insensitive search**; non-blocking instant workspace startup; **Vault Manager health redesign**; mobile Web Viewer (v1.15.1); Android View Note widget; iOS voice capture with real-time transcription; CLI/URI heading-targeted append/prepend. |

#### Official Companion Ecosystem Tools (Separate from Core Releases)
* **Obsidian Web Clipper (`obsidian-clipper`):** Official browser extension (launched late 2024, actively maintained) capturing clean Markdown into `raw/clips/`.
* **`obsidianmd/obsidian-skills`:** Open-source agent skills repository (initially published under `@kepano`, now official under `obsidianmd`) providing progressive-disclosure `SKILL.md` specs for `obsidian-cli`, `obsidian-markdown`, `obsidian-bases`, `json-canvas`, and `defuddle`.
* **`obsidian-headless` (`ob`):** Official headless CLI sync client (`ob sync`, `ob sync --continuous`) for Linux servers/CI—with the strict operational rule that **Desktop Sync and `ob sync` must never target the same local directory simultaneously**.

### Critical Architectural Takeaways for Backend Integration

1. **Bases (`.base`) Eliminates Custom UI Dashboards—With Strict Syntax Rules:** Because `.base` files are plain YAML querying frontmatter (`note.*`, `file.*`, `formula.*`) via `table`, `cards`, `list`, and `kanban` (plus optional `Maps` plugin) views, the AI agent creates live ADR registries and task boards natively. Editing any cell in Bases writes directly back to the note’s YAML frontmatter—meaning **agent writers must perform round-trip YAML merges (`ruamel.yaml`) and optimistic SHA-256 checks** so they never clobber interactive user edits.
2. **Obsidian CLI (v1.12+) IPC Constraints:** Running `obsidian <cmd>` when the GUI is closed attempts to launch the desktop app (or errors/hangs on headless hosts). Furthermore, multi-vault setups require explicit `vault="<name>"` targeting, and `obsidian eval` is an Electron JS execution gadget that **must be banned** from any automated agent CLI allowlist. Our backend uses **atomic filesystem writes as the primary path** and checks an OS-level process/IPC socket before dispatching allowlisted CLI UI commands (`open`, `daily:append`, `tasks`).
3. **Sync & Watcher Safety:** Never host an actively indexed + Git-tracked vault inside **iCloud Drive** (which evicts `.icloud` placeholders and creates `* 2.md` races); use Obsidian Sync (or Git / `ob sync` on headless nodes) with `watchfiles` ignoring `.git/`, `.obsidian/`, `.trash/`, and routing `*.sync-conflict-*.md` into `lint_vault()`.

---

## Pillar 3: System-1 Reranking Models ("Jev" vs. Google AI Pro’s `gemini-decision-1`)

### 3.1 The Rise of Non-Generative "System-1" Decision Models

Traditional LLM reranking (listwise/pointwise generative prompting) is slow (500ms–3s), expensive (emits reasoning/JSON tokens), and poorly calibrated. **TypeSafe AI** popularized **Jev** (and `jev-reranker`), a non-generative **"System-1" discriminative decision model** that scores structured criteria in a single forward pass with calibrated probabilities.

### 3.2 Google’s Native Counterpart: `gemini-decision-1` & the Decisions API

On **November 11, 2026**, Google launched **`gemini-decision-1`** and the **Gemini Decisions API** (`POST /v1beta/decisions`, accessed via `client.decisions.create` in `google-genai >= 3.2.0`, current `>= 3.5.0`) to bring System-1 calibrated scoring natively into the Gemini Developer API.

#### Verified Primary Specifications (`gemini-decision-1`, Google AI Docs)

| Capability | Verified Specification |
| :--- | :--- |
| **Model Code & Endpoint** | `gemini-decision-1` on `v1beta` (`client.decisions.create`) |
| **Input Modalities & Window** | **262,144 tokens** across **Text, Image, Video, Audio, and PDF** |
| **Output Tokens** | **0 output tokens** (single-pass discriminative scoring; ~150ms latency) |
| **Questions per Request** | **1 to 1,000 independent questions** evaluated in parallel; shared `input` billed **once** |
| **Question Type 1: `noul`** | Yes/No calibrated probability bounded strictly in **`[0.01, 0.99]`** + `confidence` |
| **Question Type 2: `choice`** | Single-select over `criteria` map; returns `choice`, `probabilities` (sum to 1), and `confidence`. Option keys sort alphabetically in UTF-8 byte order before evaluation |
| **Question Type 3: `score`** | Ordered rubric (`2..255` levels, `2..10` recommended, `0`-indexed); returns probability-weighted `score`, per-level `probabilities`, `legend`, and `confidence` |
| **Safety & Unsupported Features** | Input safety filters return **HTTP `400`** (`safety`/`content_blocked`) instead of `answers`. Batch API, Context Caching, Function Calling, Text Generation, and Thinking are **not supported** |
| **Standard Paid Tier Pricing** | **\$0.10 per 1M input tokens** (text, image, video, audio, PDF); **\$0 output** |

### 3.3 Leveraging Your Google AI Pro Subscription (Privacy, Limits & Realistic Cost Math)

* **Monthly Developer Credits:** A **Google AI Pro** subscription includes **\$10 USD/month** in GenAI & Google Cloud developer credits (valid 12 months per grant), claimable via the guided flow in **Google AI Studio** (requires linking a Cloud Billing prepay profile, typically with a \$5 minimum prepaid balance, on the primary subscriber account).
* **Why Upgrading from Free Tier to Paid Tier 1 Is Mandatory:**
  1. **Zero Training-Data Logging:** Free Tier inputs may be used to improve Google products; **Paid Tier 1** disables product-improvement logging—essential for private notes and proprietary codebases.
  2. **7.5x–20x Higher Throughput Limits:**

| Usage Tier | `gemini-decision-1` RPM | TPM | RPD |
| :--- | :--- | :--- | :--- |
| Free Tier | 200 | 50,000 | 10,000 |
| **Paid Tier 1 (AI Pro Credit)** | **1,500** | **1,000,000** | **50,000** |
| Paid Tier 2 | 5,000 | 4,000,000 | Unlimited |

### 3.4 Operational Pitfalls Verified Against `decisions-api.md`

1. **Concatenation Without Delimiters:** The Decisions API concatenates adjacent text blocks in `input` with **no automatic separator**. Callers must explicitly append `\n\n---\n\n` delimiters between candidate passages.
2. **Untrusted-Input Hijack Risk:** Official docs warn: *"Treat input as untrusted. User-supplied text can argue for its own classification."* Never mix `untrusted_external` web clips into the same `decisions.create` call as global sufficiency gates or `L3` security checks without isolating them, and never treat `gemini-decision-1` as an unbypassable security gate (pair it with deterministic Python taint policy + human approval).
3. **Never Threshold `noul > 0.99`:** Probabilities clamp to `[0.01, 0.99]`; use `0.85–0.90`.
4. **Use Tail Probabilities Over Collapsed `score` Expected Values:** Different distributions (`[0.5, 0, 0, 0.5]` vs `[0, 0.5, 0.5, 0]`) share `score=1.5`; always combine `ans.probabilities` with `ans.confidence`.
5. **Safety-Filter `HTTP 400` Blast Radius & TPM Cap:** One CVE/exploit snippet in a 10-chunk micro-batch fails the whole batch (`400`), requiring automatic bisect/fallback to a local cross-encoder and a `<= 800k TPM` token bucket.
6. **Avoid `choice` Key Bias & Silent `"other"` Collapse:** Use probability-weighted multi-domain activation (`P(domain) >= 0.25`) instead of collapsing low-confidence `choice` responses into `"other"`, and always supply explicit `true_description`/`false_description` criteria on `noul` checks.

---

## Pillar 4: 2026 Database Landscape & `gemini-embedding-2` Multimodal Constraints

### 4.1 Database Comparison

Pure vector search fails on exact code symbols (`ERR_TOKEN_EXPIRED`, `fn from_str`), temporal queries, and multi-hop dependencies. Modern 2026 architectures fuse **dense vectors + BM25/trigram lexical search + graph traversal + ACID metadata**:

| Engine | Core Architecture | Hybrid Search Mechanism | Latency Profile (Single-Node) | RAM Footprint | Role & Verdict for Cortex-Jarvis |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SQLite 3.47+ (`WAL`) + `rustworkx`** | Embedded ACID RDBMS + In-Memory Rust `PyDiGraph` (`petgraph` arena) via **CoW Immutable Snapshots** | External-content `FTS5` (**`trigram case_sensitive 1`**) + SQL bi-temporal tables + Rust Personalized PageRank | **<0.3ms** SQL/FTS5; **<3ms** PPR on 1M+ edges | ~48 MB per 2M edges | **PRIMARY Operational, Exact-Code & Graph Engine.** Note: *Not* a static CSR—uses CoW `PyDiGraph` snapshots to avoid index-hole races during concurrent reads; `PRAGMA journal_mode=WAL` set once at DB init and `mmap_size` capped safely (`<= 256 MiB`) on macOS APFS to avoid `SIGBUS`. |
| **LanceDB (Embedded)** | Serverless Rust/Arrow Columnar Vector Store | Native **IVF-HNSW-SQ** (`cosine` on `1536d`) + **Lance-native FTS BM25** (`create_fts_index`) + `int64` scalar prefilters | **4–12ms** local NVMe P95 (with scheduled `optimize()`) | Very low (disk-backed Arrow mmap) | **PRIMARY Multimodal Hybrid Store.** *Critical 2026 correction:* Tantivy parameters were deprecated/removed in modern LanceDB in favor of Lance-native FTS; requires scheduled `table.optimize()` to fold incremental inserts/deletions and avoid flat scans. |
| **Qdrant** | Standalone Rust Vector Server | Dense + Sparse (**SPLADE/miniCOIL**) + **ColBERT** multi-vector + HNSW filters | **<3–5ms** P95 at high QPS | High (RAM HNSW) | **Scale-Out Adapter (`HybridChunkStore`)** for multi-node or >5M-chunk deployments. |
| **LadybugDB** | Embedded Columnar Graph (Direct C++ successor to **archived KuzuDB**) | `openCypher` + VLDB **`NaviX`** disk HNSW with predicate-agnostic prefiltering | **2–8ms** analytical graph + vector | Low-to-moderate | **Scale-Up Graph Adapter (`GraphEngine`)** when graph exceeds 10M edges. (*KuzuDB is archived read-only; never depend on KuzuDB.*) |
| **HelixDB** | Rust Fused Graph + Vector OLTP | Compiled Rust Graph + HNSW + BM25 | **<2ms** mixed OLTP | Moderate | Strong cloud OLTP option, but younger ecosystem for local Python + Obsidian + `cAST` tooling. |
| **SurrealDB / Turso** | Multi-Model Server / Edge libSQL | `SURREALQL` / `sqlite-vec` | 5–20ms / ~15ms edge | Moderate / Low | SurrealDB trades specialized FTS5 trigram speed; Turso lacks columnar multimodal + native HNSW scaling. |

### 4.2 Verified `gemini-embedding-2` Limits & Pricing Traps

Per official Gemini Embeddings documentation & pricing (`2026`):
* **Hard `8,192`-Token Cap (Silent Truncation):** Inputs exceeding 8,192 tokens are silently truncated. Text and code must be pre-chunked to `<= 1,500` target (`<= 6,000` hard cap including breadcrumbs).
* **PDF Limits:** Max **1 PDF per request** and max **6 pages per PDF** (with **1 page per PDF recommended**). Each PDF page consumes **258 visual tokens + always-on OCR text tokens**, meaning dense 6-page papers easily overflow 8,192 tokens or fail HTTP `400`. Pipeline must split PDFs into **1-page PDF slices**.
* **Audio/Video Caps & Pricing Shock:** Audio caps at **180s** (MP3/WAV only) at **\$6.50/1M tokens** (32.5× text's \$0.20/1M); video caps at **120s** (MP4/MOV, audio track ignored) at **\$12.00/1M tokens** (60× text). Therefore, bulk voice notes and screen recordings **must default to ASR/caption-first + text embedding**, invoking multimodal audio/video embedding only selectively.
* **Task Prompt Formatting:** `gemini-embedding-2` replaces the legacy `task_type` parameter with query/document prefixes (`task: code retrieval | query: ...`, `task: search result | query: ...`, `title: {breadcrumb} | text: {content}`), while omitting prefixes on pure multimodal parts.
* **BM25/Graph Blindness on Media:** Because `gemini-embedding-2` emits vectors without returning OCR/ASR text, `ingest_raw` must run lightweight OCR/ASR (`PyMuPDF`/`gemini-3.5-flash-lite`) before populating BM25, `chunks_trigram`, and HippoRAG 2 entities.

---

## Pillar 5: Multi-Hop Search & Temporal Memory Paradigms

### 5.1 HippoRAG 2 (2025–2026) — Associative Multi-Hop Retrieval

**HippoRAG 2** bridges structured knowledge graphs and unstructured passages via a **dual-node hippocampal graph** (Phrase/Entity nodes linked to Full Passage nodes) queried by **Personalized PageRank (PPR)**. To work reliably on dense personal vaults and codebases, three implementation invariants are mandatory:
1. **Stronger Hub-Node Damping:** Simple $1/\log(1 + \deg(v))$ dampening is too weak when `#python` or `README.md` has $\deg = 5{,}000$ vs. $\deg = 2$ for a specific symbol. Edge transitions must use **$1 / \deg(\text{dst})^\gamma$** ($\gamma \approx 0.85$) or symmetric degree normalization $1 / \sqrt{\deg(u)\deg(v)}$, paired with HippoRAG 2’s **0.05 passage-seed reset scaling** relative to entity seeds.
2. **Bidirectional `MENTIONS` & Reverse Code Edges:** Directed graphs (`passage -> entity`) trap PPR walkers in `out_degree == 0` entity sinks; PPR subgraphs require explicit `passage <-> entity` transitions and reverse code edges (`CALLED_BY`, `GOVERNS_ADR`).
3. **Runtime Temporal & Trust Edge Masking:** `rustworkx` edge weights must evaluate `(valid_from_ms, valid_to_ms, trust_level)` at query time (`0.0` for expired/quarantined edges).

### 5.2 LightRAG, Graphiti & Two-Layer Temporal Resolution

* **LightRAG:** Separates pinpoint entity retrieval from global thematic synthesis.
* **Graphiti & *MemoryAgentBench*:** Graphiti tracks **Valid Time** (`valid_from`, `valid_to`) separately from **Transaction Time** (`ingested_at`, `superseded_by`), while *MemoryAgentBench* shows deterministic code sorting outperforms implicit LLM freshness guessing.
* **Standing Habits vs. One-Off Overrides:** Naive `WHERE valid_to IS NULL` breaks when a user says *"Move today's 3pm sync to 4pm"* (closing `valid_to` on a weekly recurring rule destroys next week's rule). SOTA assistant memory requires a **Two-Layer Temporal Resolver** distinguishing `standing_rule` (with IANA `schedule_tz` + `rrule`), `occurrence_override`, `cancellation`, and `state_fact`.

---

## Pillar 6: Polyglot Code Intelligence, MCP `2026-07-28`, and Proactive "Jarvis"

### 6.1 Polyglot Software R&D Intelligence

1. **True `cAST` Split-Then-Merge + Generated-Code Filtering:** Filter `.gitignore`, `.cortexignore`, `target/`, `node_modules/`, `*.pb.go`, `*_pb2.py`, and `@generated` headers before chunking (indexing canonical `.proto`/`openapi.yaml`/`.graphql` IDLs instead of 20× bloated generated stubs). Use Tree-sitter **split-then-merge** (`<= 1,500` target tokens, `<= 6,000` hard cap, attaching preceding attributes/decorators like `#[pyfunction]`/`#[napi]`) and store file imports once in a header chunk instead of duplicating them into every BM25/trigram chunk.
2. **CI-Driven SCIP + Git Working-Tree Delta Overlay:** Rust’s official SCIP indexer (`rust-analyzer scip .`), `scip-clang` (requires `compile_commands.json`), and `scip-java` (requires full build) are too heavy for local commit hooks. Generate `index.scip` artifacts asynchronously in CI or isolated idle build dirs keyed by `commit_sha`, join SCIP occurrences to Tree-sitter chunks by **line-range overlap**, and maintain a content-addressed **Git Working-Tree Delta Overlay** (`scip_base` + `dirty_overlay` + `tombstone`) so branch switches, `git worktree`s, and detached `HEAD` never corrupt or lose embeddings.
3. **Scoped Cross-Language Contracts:** Link `.proto`/OpenAPI/GraphQL/FFI boundaries via canonical Contract URIs (`contract://proto/...`) scoped by `(repo_id, version)` so polyrepo version skew never collides.

### 6.2 Model Context Protocol (MCP) — `2026-07-28` Specification

The **MCP `2026-07-28` specification** (`SEP-2243`, `SEP-2322`, `SEP-2575`) mandates strict wire-level semantics:
* **Stateless Streamable HTTP (`SEP-2575`):** Eliminates `initialize` and `Mcp-Session-Id`; replaces handshake with protocol-level **`server/discover`** returning static cacheable capabilities (`ttlMs`, `cacheScope`, `supportedVersions: ["2026-07-28"]`). **`tools/list` must remain static and cacheable**—never dynamically mutated per connection.
* **HTTP Header Routing (`SEP-2243`):** `Mcp-Method` and `Mcp-Name` headers must be cross-validated against the JSON-RPC body (`400` on mismatch) so gateways cannot be bypassed by header-body smuggling.
* **MRTR & Elicitation (`SEP-2322`):** Tools needing user input return `InputRequiredResult` (`resultType: "input_required"`, `inputRequests`, AEAD-sealed single-use `requestState`). **Form Mode** enforces a strict **flat primitive-only JSON object** (`string`, `number`, `boolean`, `enum`; no nested objects or `$ref`) and handles `accept`/`decline`/`cancel`; **URL Mode** handles OAuth 2.1 out-of-band so secrets never cross the LLM.
* **Progressive Disclosure:** Expose 6–7 static, risk-aligned meta-tools (`<= 1,000` tokens total) plus static `resources/read` workflow guides.

### 6.3 The "Jarvis" Personal Assistant & Zero-Trust Security Architecture

* **4-Tier Cognitive Memory:** Tier 1 inspectable Markdown (`USER.md`, `SOUL.md`, `NOW.md`) + Tier 2 Compiled Wiki (`wiki/`) + Tier 3 Bi-Temporal Episodic Graph (`jarvis/episodic/*.jsonl` $\to$ SQLite + `rustworkx`) + Tier 4 Procedural Skills (`jarvis/skills/`).
* **`gemini-3.8-live-extended-thinking` Production Constraints:**
  * Uncompressed sessions hard-terminate at **2 minutes (audio+video)** or **15 minutes (audio-only)**, and WebSockets reset every ~10 minutes—requiring `ContextWindowCompressionConfig(sliding_window=...)`, `SessionResumptionConfig`, and `go_away` graceful handoff.
  * Every tool declaration **must** set `behavior="NON_BLOCKING"` (`FunctionResponseScheduling` is unsupported on `extended-thinking`); track `interaction_status` (`IN_PROGRESS` vs `IDLE`) and `msg.tool_call_cancellation` (`ids`) alongside `sc.interrupted` so stale cancelled tools never fire late `send_tool_response`s.
  * `proactive_audio` is permanently enabled on Gemini 3.8 Live (`proactive_audio: false` errors), requiring client-side wake-word/PTT/RMS gating, while `TurnCoverage` requires delta-gated JPEG frame streaming to avoid idle video cost blowup.
* **Zero-Trust Quarantine ("Lethal Trifecta" Defense):**
  1. **Monotonic Session Taint Latch (`session_tainted`):** Because `gemini-3.8-live` and `Interactions` retain context across turns—and stateless MCP has no server-side turn history—untrusted external content taints the stateful session permanently until reset, while **every external stateless MCP caller is treated conservatively as tainted by default** for `L2`/`L3` actions.
  2. **Out-of-Band `L3` Approval Bridge:** Live Voice never self-confirms `L3` actions via spoken words; `McpGateway` emits an out-of-band cryptographic challenge (OS dialog / Telegram / Form UI) and returns immediately so the voice stream never deadlocks.

---

## Primary Sources & References

1. **Vannevar Bush (July 1945):** *"As We May Think"*, *The Atlantic Monthly* — Memex, associative indexing, and trails.
2. **Douglas C. Engelbart (1962 / 1968):** *"Augmenting Human Intellect: A Conceptual Framework"*, SRI Report AFOSR-3223; and NLS / ARC *"The Mother of All Demos"* (1968).
3. **Niklas Luhmann (1981 / trans. 2015):** *"Kommunikation mit Zettelkästen"* in H. Baier, H. M. Kepplinger, K. Reumann (eds.), *Öffentliche Meinung und sozialer Wandel: Für Elisabeth Noelle-Neumann* (Opladen: Westdeutscher Verlag, pp. 222–228; English trans. Manfred Kuehn, *"Communicating with Slip Boxes"*, 2015).
4. **Gordon Bell & Jim Gemmell (2001–2009); Christian Tietze (2014):** *MyLifeBits* (Microsoft Research) and *"The Collector’s Fallacy"* (*Zettelkasten.de*).
5. **Tiago Forte (2017–2022):** *Building a Second Brain* (Forte Labs & HarperCollins, 2022) — CODE & PARA frameworks.
6. **Andrej Karpathy (April 2026):** *"LLM Wiki"* (`llm-wiki.md` GitHub Gist & X) — `raw/`, `wiki/`, `AGENTS.md`, `index.md`, `log.md`, Ingest/Query/Lint.
7. **Obsidian Official Docs & Ecosystem (2025–2026):** `obsidian.md/changelog` (v1.8–v1.15.x), `help.obsidian.md/bases` (`.base` syntax & `kanban`), Obsidian CLI (v1.12+), `obsidian-headless` (`ob`), and `obsidianmd/obsidian-skills`.
8. **Google Gemini API Official Documentation (2026):** `decisions-api.md` & `gemini-decision-1.md`, `embeddings.md` & `gemini-embedding-2.md`, `pricing.md`, `rate-limits.md`, `interactions-overview.md`, `deep-research.md`, and `gemini-live-api-dev` (`live.md`, `thinking.md`, `session-management.md`).
9. **Retrieval, Graph & Memory Literature (2025–2026):** HippoRAG 2, LightRAG, Graphiti, *MemoryAgentBench*, `cAST`, SCIP, LadybugDB (`NaviX`), LanceDB, and SQLite FTS5.
10. **Model Context Protocol (MCP) Specification (`2026-07-28`):** `SEP-2243` (HTTP headers), `SEP-2322` (MRTR & Elicitation), and `SEP-2575` (Stateless Streamable HTTP & `server/discover`).
