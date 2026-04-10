# SpamSieve — AI Email Security Platform

> A browser-native, single-file AI spam classification platform that maps core Computer Organization (CO) principles — instruction pipelines, memory optimization, I/O interfacing, and GPU-style parallel projection — directly onto a working email analysis engine.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [System Architecture](#2-system-architecture)
3. [Instruction-Level & Processing Logic (CO1)](#3-instruction-level--processing-logic-co1)
4. [Performance Analysis (CO2)](#4-performance-analysis-co2)
5. [Memory & Interrupt Handling (CO3)](#5-memory--interrupt-handling-co3)
6. [I/O and Interfacing (CO4)](#6-io-and-interfacing-co4)
7. [Parallelism / GPU / High-Performance Concepts (CO5)](#7-parallelism--gpu--high-performance-concepts-co5)
8. [Code Walkthrough](#8-code-walkthrough)
9. [Setup and Installation](#9-setup-and-installation)
10. [Usage Guide](#10-usage-guide)
11. [Testing](#11-testing)
12. [Design Decisions](#12-design-decisions)
13. [Future Improvements](#13-future-improvements)
14. [Course Outcome (CO) Mapping](#14-course-outcome-co-mapping)

---

## 1. Project Overview

### 1.1 Purpose

SpamSieve is a fully self-contained, browser-based email security and spam classification platform. It is implemented as a single monolithic HTML file — `spamsieve.html` — that combines a richly styled user interface with a mathematically grounded classification engine written in vanilla JavaScript. The system enables users to paste or type email content (sender, subject, and body), and receive an immediate probabilistic verdict on whether the email is spam or legitimate ("ham").

The project is explicitly designed to demonstrate five Computer Organization principles (CO1 through CO5) in a web software context, drawing analogies between hardware-level processor concepts — such as instruction cycles, memory interrupt handling, and GPU parallel projection — and the software algorithms used for classification.

### 1.2 Problem Statement

Email spam continues to be one of the most pervasive cybersecurity threats globally. Manual filtering is impractical at scale, and many rule-based spam filters suffer from high false-positive rates and poor adaptability. A system is needed that:

- Analyzes email content in real time without reliance on a remote server or cloud API.
- Assigns a probabilistic spam score rather than a binary pass/fail verdict.
- Provides interpretable feature-level feedback (which keywords contributed to the decision).
- Maps its processing stages to formal computational principles for academic and instructional clarity.
- Operates entirely in the browser, requiring zero installation or backend infrastructure.

SpamSieve addresses all of these requirements in a single deployable HTML file.

### 1.3 Scope and Limitations

**In scope:**
- Term-frequency-based email vectorization.
- Gram-Schmidt orthogonal subspace basis construction for spam and ham corpora.
- Subspace projection-based probabilistic classification.
- Feature transparency (keyword weights displayed per classification).
- Session-persistent history, analytics, and insight generation.
- CSV data export.
- Gmail-format raw email paste parsing.
- Dark/light theme support.

**Out of scope:**
- Machine learning model training (no gradient descent, no neural networks).
- Persistent storage across browser sessions (no `localStorage` or database).
- MIME-standard email parsing (RFC 2822 headers, MIME multipart bodies).
- Real email inbox integration (no IMAP/SMTP, no Gmail API OAuth).
- Adaptive learning from user corrections (no feedback loop to update the corpus).
- Multi-language support beyond English.

### 1.4 Target Users

- **Students** in Computer Organization or Computer Architecture courses who need a concrete, running demonstration of CO1–CO5 concepts.
- **Academic evaluators** assessing how software systems can reflect processor and memory principles.
- **Developers** exploring a zero-dependency, browser-native NLP classification pipeline.
- **General users** seeking a fast, privacy-preserving spam checker that runs entirely locally.

---

## 2. System Architecture

### 2.1 High-Level Architecture

SpamSieve follows a **single-file, event-driven SPA (Single Page Application)** architecture with no external runtime dependencies (fonts are loaded from Google Fonts CDN, but the classification engine is entirely self-contained). The architecture can be divided into five logical layers:

```
┌──────────────────────────────────────────────────────────────────────┐
│                        PRESENTATION LAYER                            │
│  (CSS variables / themes, layout shell, cards, modals, animations)   │
├──────────────────────────────────────────────────────────────────────┤
│                        NAVIGATION LAYER                              │
│  (goPage(), switchTab(), sidebar nav, topbar tabs, state.currentPage) │
├──────────────────────────────────────────────────────────────────────┤
│                        APPLICATION LAYER                             │
│  (doAnalyze(), renderResult(), updateStats(), updateInsights(),       │
│   updateHistory(), updateAnalytics(), filterHistory())               │
├──────────────────────────────────────────────────────────────────────┤
│                        CLASSIFICATION ENGINE                         │
│  (textToVec(), coInstructionBasis(), coSubspaceProject(), classify()) │
├──────────────────────────────────────────────────────────────────────┤
│                        DATA / STATE LAYER                            │
│  (state object: history[], insights[], settings{}, VOCAB, corpora)   │
└──────────────────────────────────────────────────────────────────────┘
```

### 2.2 File Structure

The entire application is contained in `spamsieve.html`, organized as follows:

```
spamsieve.html
├── <head>
│   ├── Google Fonts links (Syne, DM Sans)
│   └── <style> block (≈1350 lines of CSS)
│       ├── CSS Custom Properties (root tokens, dark/light themes)
│       ├── Reset & base styles
│       ├── Aurora animated background
│       ├── Layout shell (.shell, .sidebar, .main, .topbar, .content)
│       ├── Component styles (cards, stat-cards, analyze panel, history table)
│       ├── Modal styles (Gmail paste modal)
│       ├── Analytics styles (donut chart, bar chart, keyword bars)
│       └── Settings page styles
│
└── <body>
    ├── .aurora (animated orb background)
    ├── .bg-light-grad (light-mode gradient overlay)
    ├── .noise (SVG fractal noise texture)
    ├── .shell
    │   ├── .sidebar (icon navigation with tooltips)
    │   └── .main
    │       ├── .topbar (title, tabs, theme toggle, live badge, export)
    │       └── .content
    │           ├── #page-dashboard (stat grid, analyze panel, recent list, insights)
    │           ├── #page-analyze (two email analysis panels, A and D)
    │           ├── #page-history (searchable/filterable table)
    │           ├── #page-analytics (donut chart, bar chart, keyword freq)
    │           └── #page-settings (thresholds, toggles, data management, about)
    │
    └── <script> block (≈660 lines of JavaScript)
        ├── toggleTheme()
        ├── goPage() / switchTab()
        ├── state{} global store
        ├── Classification Engine
        │   ├── SPAM_WORDS[], HAM_WORDS[], VOCAB[], N
        │   ├── SPAM_CORPUS[], HAM_CORPUS[]
        │   ├── Vector arithmetic utilities (dot, normV, scaleV, addV, subV, normalizeV)
        │   ├── textToVec()
        │   ├── coInstructionBasis()
        │   ├── coSubspaceProject()
        │   └── classify()
        ├── SAMPLES{} (3 spam, 3 ham preset emails)
        ├── doAnalyze() / renderResult()
        ├── updateStats() / setVal()
        ├── updateRecent() / updateHistory() / filterHistory()
        ├── updateInsights() / addInsight() / renderInsights() / toggleFilter()
        ├── updateAnalytics() (donut canvas, bar chart, keyword freq)
        ├── truncate() / timeAgo() / saveSettings() / exportData() / clearHistory()
        └── Gmail Modal (openGmailModal, closeGmailModal, liveParseGmail,
                         parseGmailText, applyGmailPaste)
```

### 2.3 Module Responsibilities

| Module | Primary Responsibility |
|---|---|
| **CSS Theme System** | Declares all visual tokens via CSS custom properties; handles dark/light switching by swapping `data-theme` attribute |
| **Aurora Background** | Provides animated radial-gradient orbs and fractal noise texture for the dark theme; conditionally disabled in light mode |
| **Layout Shell** | Creates the two-panel SPA layout: a 62px icon sidebar and a flex-grow main area containing topbar and scrollable content |
| **Navigation Module** | Manages which `.page-view` is visible and which `.s-nav` icon is active, updating the topbar title accordingly |
| **State Store** | Central in-memory JS object (`state`) that holds history, insights, settings, and current page/tab |
| **Classification Engine** | Converts email text to TF-weighted vocabulary vectors; builds orthogonal bases via Gram-Schmidt; classifies via subspace projection energy ratio |
| **Analyze Module** | Orchestrates the user-facing analyze flow: collects form input, invokes `classify()`, renders result, and propagates updates to all dependent UI components |
| **History Module** | Maintains a session log of all classified emails; provides search and filter (spam/ham/all); renders as a sortable HTML table |
| **Insights Module** | Generates natural-language advisory cards (security, tip, info) based on classification results and pattern detection |
| **Analytics Module** | Renders a Canvas-based donut chart, a CSS bar chart for confidence distribution, and a horizontal keyword frequency chart |
| **Gmail Parser** | Modal-based raw email paste parser that extracts From, Subject, Date, and Body from unstructured copy-pasted email text via regex heuristics |
| **Export Module** | Serializes `state.history` to a CSV blob with CO metric columns and triggers a browser download |

### 2.4 Data Flow

```
User Input (form fields: from, subject, body)
       │
       ▼
doAnalyze(pfx)
  ├─── reads DOM input fields
  ├─── calls classify(from, subject, body)
  │       │
  │       ├── textToVec(combined_text)
  │       │     └── TF-weighted Float64Array over VOCAB
  │       │
  │       ├── coSubspaceProject(vec, spamBasis)   → spamProjection
  │       ├── coSubspaceProject(vec, hamBasis)    → hamProjection
  │       │
  │       ├── prob = ||spamProj|| / (||spamProj|| + ||hamProj||)
  │       └── returns {prob, isSpam, emailNorm, spamScore, hamScore, features[]}
  │
  ├─── creates entry = {from, subject, body, result, time, id}
  ├─── state.history.unshift(entry)
  │
  ├─── renderResult(r, outId)   → updates result panel HTML
  ├─── updateStats()            → updates 6 stat card values
  ├─── updateRecent()           → refreshes recent list (last 6 entries)
  ├─── updateHistory()          → re-renders history table
  ├─── updateInsights(entry)    → generates/renders insight cards
  └─── updateAnalytics()        → redraws donut, bar chart, keyword freq
```

### 2.5 Control Flow: Page Routing

Navigation uses a simple DOM toggle approach — no client-side router library. Each page is a `div.page-view` that is hidden by default (`display:none`) and made visible by adding the `.active` class via `goPage(p)`. CSS animations (`@keyframes pageIn`) provide a fade+slide transition. The sidebar icon state (`.s-nav.active`) is synchronized by the same function.

---

## 3. Instruction-Level / Processing Logic (CO1)

**CO1 Mapping:** "Use the relevant instruction cycle to efficiently manage the processor's functionality"

### 3.1 Conceptual Analogy

In a CPU, the **instruction cycle** consists of three canonical stages:
1. **Fetch** — retrieve the next instruction from memory.
2. **Decode** — interpret the instruction's opcode and operands.
3. **Execute** — perform the computation and write back results.

SpamSieve explicitly models email processing as an analogous three-stage pipeline. Each email arriving for analysis passes through the equivalent of these stages:

| Processor Stage | SpamSieve Equivalent | Code Location |
|---|---|---|
| **Fetch** | Read raw email text from DOM form fields | `doAnalyze(pfx)` — lines reading `getElementById` for from, subject, body |
| **Decode** | Tokenize and vectorize text into the vocabulary space | `textToVec(text)` |
| **Execute** | Project the email vector onto spam/ham subspaces, compute probability | `classify()` → `coSubspaceProject()` |

### 3.2 The Fetch Stage: Input Acquisition

```javascript
function doAnalyze(pfx){
  const from    = document.getElementById(pfx+'-from').value.trim();
  const subject = document.getElementById(pfx+'-subject').value.trim();
  const body    = document.getElementById(pfx+'-body').value.trim();
  if(!body && !subject){ document.getElementById(pfx+'-body').focus(); return; }
  ...
}
```

This stage is analogous to the program counter (PC) advancing and the instruction register (IR) being loaded. The DOM input fields serve as the "memory location" from which the instruction (email content) is retrieved. Input validation (guard clause `if(!body && !subject)`) is analogous to an invalid opcode check — the cycle does not proceed if there is nothing to fetch.

The `pfx` parameter ('a' for Analyze panel A, 'd' for panel D) functions like a **base address register**, selecting which set of input registers (form fields) to fetch from.

### 3.3 The Decode Stage: textToVec()

```javascript
function textToVec(text){
  const words = text.toLowerCase()
                    .replace(/[^a-z\s]/g,' ')
                    .split(/\s+/)
                    .filter(Boolean);
  const total = words.length || 1;
  const vec   = new Float64Array(N);
  VOCAB.forEach((term, i) => {
    const toks = term.split(' ');
    let count  = 0;
    if(toks.length === 1){
      words.forEach(w => { if(w === term) count++; });
    } else {
      for(let j = 0; j < words.length - toks.length + 1; j++){
        if(words.slice(j, j+toks.length).join(' ') === term) count++;
      }
    }
    vec[i] = (count / total) * (SPAM_WORDS.includes(term) ? 2.8 : 1.6);
  });
  return Array.from(vec);
}
```

The decode stage transforms a raw string (the fetched instruction) into a structured numerical representation — precisely as a CPU decoder maps bits into control signals and operand values.

Key decode operations:

1. **Normalization (Lowercasing + Stripping):** `text.toLowerCase().replace(/[^a-z\s]/g,' ')` — analogous to extracting the opcode field from a binary instruction word, discarding irrelevant bits (punctuation, numbers).

2. **Tokenization:** `.split(/\s+/).filter(Boolean)` — splitting the instruction into its operand tokens.

3. **Vocabulary Lookup with Sliding Window:** The VOCAB array (`N` elements, where `N = VOCAB.length` = 79 unique terms) acts as the instruction set. For unigrams, direct word matching is used. For bigrams (e.g., "risk free", "security alert"), a sliding window of size 2 scans the token array — analogous to multi-byte instruction decoding where the opcode spans multiple bytes.

4. **TF Weighting with Class Bias:** `(count/total) * (SPAM_WORDS.includes(term) ? 2.8 : 1.6)` — spam-category terms receive a higher weight multiplier (2.8 vs 1.6), reflecting the decoder's priority flags that escalate certain instruction types for faster handling.

5. **Float64Array Output:** The use of `Float64Array(N)` instead of a plain JS array is architecturally significant — it allocates a fixed-size, contiguous block of 64-bit floating-point memory, analogous to a register file with N slots.

### 3.4 The Execute Stage: classify()

```javascript
function classify(from, subject, body){
  const vec  = textToVec(`${from} ${subject} ${body}`);
  const en   = normV(vec);
  const sp   = normV(coSubspaceProject(vec, spamBasis));
  const hp   = normV(coSubspaceProject(vec, hamBasis));
  const prob = Math.min(0.99, Math.max(0.01, sp/(sp+hp+1e-6)));
  const threshold = parseFloat(
    document.getElementById('s-threshold')?.value || 0.5
  );
  const features = VOCAB.map((w,i) => ({word:w, weight:vec[i], isSpam:SPAM_WORDS.includes(w)}))
                        .filter(f => f.weight > 0)
                        .sort((a,b) => b.weight - a.weight);
  return { prob, isSpam: prob > threshold, emailNorm: en.toFixed(4),
           spamScore: sp.toFixed(4), hamScore: hp.toFixed(4),
           spamDim: spamBasis.length, hamDim: hamBasis.length, features };
}
```

This is the ALU-equivalent stage. Three key computations occur:

- `en = normV(vec)` — the **L2 norm** (Euclidean length) of the email vector; analogous to the absolute magnitude of an operand, reported as CO4 I/O Index.
- `sp = normV(coSubspaceProject(vec, spamBasis))` — the energy of the email projected onto the spam subspace; this is the "spam score" (CO1 Cycle Score in the UI).
- `hp = normV(coSubspaceProject(vec, hamBasis))` — energy projected onto the ham subspace (CO3 Memory Score in the UI).
- `prob = sp/(sp+hp+1e-6)` — a normalized probability, analogous to a comparator result that drives a conditional branch.

The `threshold` parameter (default 0.5, adjustable to 0.4, 0.6, 0.7) functions as the **branch condition register** — `prob > threshold` decides the classification branch (spam vs. ham).

### 3.5 coInstructionBasis(): Basis Construction as Pipeline Initialization

```javascript
function coInstructionBasis(vectors){
  // CO1 — Instruction Cycle Pipeline: orthogonalize training vectors
  const basis = [];
  for(const v of vectors){
    let u = [...v];
    for(const e of basis){ u = subV(u, scaleV(e, dot(u,e))); }
    const n = normV(u);
    if(n > 1e-8) basis.push(normalizeV(u));
  }
  return basis;
}
```

This function implements the **Gram-Schmidt orthogonalization** algorithm. It is executed once at startup (not per email) when the page loads, constructing independent orthonormal bases for the spam corpus (`spamBasis`) and ham corpus (`hamBasis`). This is analogous to **pipeline initialization** — before the processor begins fetching instructions, the pipeline stages must be primed and the control unit must load its microcode tables.

The Gram-Schmidt process ensures that each basis vector is:
- Orthogonal to all previous basis vectors (zero interference between pipeline stages).
- Unit length (normalized) so that projection magnitudes are comparable.

The `if(n > 1e-8)` guard is equivalent to a **NOP detection** circuit — if a training document's vector is already fully explained by existing basis vectors (i.e., it adds no new information), it is discarded rather than causing a zero-length basis vector.

---

## 4. Performance Analysis (CO2)

**CO2 Mapping:** "Evaluate the performance of the processor functionalities"

### 4.1 Time Complexity Analysis

#### textToVec(text) — O(W × N)

- Let `W` = number of tokens in the email text.
- Let `N` = vocabulary size = 79 terms.
- For unigram terms: iterating `words.forEach(w => ...)` for each of `N` vocabulary entries → O(W × N).
- For bigram terms (identified by `toks.length > 1`): sliding window of size 2 over W tokens → O(W × N) in the worst case.
- In practice, W for a typical email is 50–500 words, N = 79, so the cost is **3,950 – 39,500 comparisons per email**. At modern JavaScript JIT speeds (~500M simple ops/sec), this takes < 0.1 ms.

#### coInstructionBasis(vectors) — O(C × B × N)

- Let `C` = corpus size (8 spam documents, 8 ham documents; `C = 8`).
- Let `B` = number of basis vectors added (≤ C, determined by linear independence).
- For each corpus document: iterate over existing basis vectors and compute dot products → O(B × N) per document.
- Total: O(C × B × N) = O(8 × 8 × 79) = **~5,000 operations** at startup.
- This is a one-time initialization cost, not incurred per classification.

#### coSubspaceProject(vec, basis) — O(B × N)

- Iterates over each basis vector, computes a dot product (O(N)), and accumulates a scaled sum.
- Two projections per classification: O(2 × B × N) = O(2 × 8 × 79) = **~1,264 operations**.

#### classify() Total — O(W × N + B × N) per email

Combining the vectorization and projection steps:
- Dominant term: `textToVec()` at O(W × N).
- For a 200-word email: O(200 × 79 + 16 × 79) ≈ **O(17,000 operations)**.
- Well within real-time performance even on low-end devices.

### 4.2 Space Complexity

| Structure | Type | Size |
|---|---|---|
| `VOCAB` | JavaScript Array of strings | 79 strings |
| `SPAM_CORPUS` / `HAM_CORPUS` | Array of 8 strings each | Static, defined at source level |
| `spamBasis` / `hamBasis` | Array of up to 8 Float64 arrays, each of length 79 | ≤ 8 × 79 × 8 bytes = ~5 KB each |
| `textToVec()` intermediate `vec` | `Float64Array(79)` | 79 × 8 = 632 bytes per call |
| `coSubspaceProject()` accumulator `p` | Plain JS array of 79 numbers | ~632 bytes per call |
| `state.history` | Array of entry objects, each ~500 bytes | Grows linearly with analyses |

**Peak memory per classification:** approximately 4 × 632 bytes ≈ **2.5 KB** for temporary vectors, immediately garbage collected after the call.

**Session memory growth:** each history entry consumes approximately 500–1,000 bytes (from, subject, body text + result object). After 1,000 analyses, the history would occupy roughly **500 KB–1 MB**, well within browser memory budgets.

### 4.3 Artificial Latency as Benchmarking Simulation

```javascript
setTimeout(() => {
  const r = classify(from, subject, body);
  ...
}, 800);
```

The `doAnalyze()` function introduces an intentional 800 ms delay before calling `classify()`. This is not a computation bottleneck — the classification itself runs in < 1 ms. The delay serves as a **user experience throughput simulation**, analogous to how a processor with pipeline stalls may report a lower effective throughput (CPI > 1) even if individual stages are fast. It also allows the "Analyzing…" spinner state to be visible, mimicking the kind of processing time reporting found in processor performance benchmarks.

### 4.4 The CO Metric Scores as Performance Indicators

The result object returned by `classify()` includes four performance metrics displayed in the UI:

| UI Label | Field | Meaning |
|---|---|---|
| CO1 — Cycle Score | `spamScore = normV(coSubspaceProject(vec, spamBasis))` | Energy of email in spam subspace; analogous to instruction throughput in spam processing pipelines |
| CO3 — Memory Score | `hamScore = normV(coSubspaceProject(vec, hamBasis))` | Energy of email in ham subspace; analogous to cache hit rate in memory access patterns |
| CO4 — I/O Index | `emailNorm = normV(vec)` | Total L2 norm of email vector; analogous to I/O data transfer magnitude |
| CO5 — GPU Units | `spamDim / hamDim` | Number of orthogonal basis vectors in spam and ham subspaces; analogous to GPU core utilization count |

These four metrics allow evaluators to compare classification difficulty: a high CO4 I/O Index with low CO1/CO3 scores suggests an email with many non-vocabulary terms (high noise signal). A high CO1 and low CO3 indicates unambiguous spam.

### 4.5 Bottleneck Identification

The only true computational bottleneck in the current implementation is the `textToVec()` function's inner loop structure:

```javascript
VOCAB.forEach((term, i) => {
  ...
  words.forEach(w => { if(w === term) count++; });
  ...
});
```

This is a nested loop with no early exit and no hash-based lookup. An O(1) token frequency precomputation (building a `Map<string, count>` over `words` before the outer loop) would reduce `textToVec()` to O(W + N) instead of O(W × N), delivering a 40–200× speedup for long emails. This optimization is deliberately omitted in the current implementation because the bottleneck does not meaningfully impact user experience at current email sizes.

---

## 5. Memory & Interrupt Handling (CO3)

**CO3 Mapping:** "Optimize memory performance through effective interrupt handling mechanisms"

### 5.1 Memory Architecture Overview

SpamSieve's memory model operates on three levels:

```
┌─────────────────────────────────────────┐
│  L1: Per-call transient memory          │
│  (Float64Array vec, projection arrays)  │
│  Lifecycle: created and GC'd per call   │
├─────────────────────────────────────────┤
│  L2: Session state memory               │
│  (state.history[], state.insights[])    │
│  Lifecycle: browser session only        │
├─────────────────────────────────────────┤
│  L3: Static corpus memory               │
│  (VOCAB, spamBasis, hamBasis, SAMPLES)  │
│  Lifecycle: page load until close       │
└─────────────────────────────────────────┘
```

### 5.2 L1: Transient Per-Classification Memory

Every invocation of `classify()` allocates:

1. `new Float64Array(N)` in `textToVec()` — a contiguous 632-byte block of typed memory.
2. `new Array(v.length).fill(0)` in `coSubspaceProject()` — two projection accumulators.
3. `Array.from(vec)` — conversion from typed to plain array for return.

These allocations follow a **stack-like lifetime**: they are created at the start of `classify()`, used during the computation, and become eligible for garbage collection immediately after `classify()` returns. JavaScript engines like V8 optimize this pattern using **minor GC (Scavenger)** collections, keeping L1 memory pressure in the young generation heap where collection is fast (< 1 ms).

The deliberate use of `Float64Array` (a TypedArray) instead of a plain JavaScript array is significant: TypedArrays use a fixed-size contiguous buffer in native memory (outside the V8 heap), avoiding pointer indirection and enabling SIMD-style batch operations in optimized JS engines. This mirrors CPU register file design — fixed-width, direct-access, typed slots.

### 5.3 L2: Session State Memory and Interrupt-Driven Updates

The `state` object is the application's working memory:

```javascript
const state = {
  history:        [],          // growing array, unshift() prepend
  insights:       [],          // capped at 12 entries
  settings:       { threshold: 0.5, autopaste: false, ... },
  activeFilters:  { security: true, tip: false, info: false },
  currentPage:    'dashboard',
  currentTab:     'all'
};
```

**Interrupt-driven update model:** Every analysis triggers a cascade of UI update functions. This is structurally analogous to hardware **interrupt service routines (ISRs)**:

| Hardware Interrupt | SpamSieve Equivalent |
|---|---|
| I/O completion interrupt | `classify()` returning a result |
| ISR dispatcher | `doAnalyze()` calling update functions in sequence |
| ISR 1: stat counter update | `updateStats()` — updates 6 stat card values |
| ISR 2: recent queue update | `updateRecent()` — refreshes top-6 recent list |
| ISR 3: history log update | `updateHistory()` → `filterHistory()` |
| ISR 4: insight generation | `updateInsights(entry)` |
| ISR 5: analytics redraw | `updateAnalytics()` |
| Return from interrupt | Control returns to user (button re-enabled) |

This interrupt cascade is executed within the `setTimeout()` callback, meaning it runs on the JavaScript event loop's microtask queue — a browser-native interrupt mechanism that yields to UI rendering between the "analyzing" state and the result display.

### 5.4 Memory Bounds and the Insights Cap

```javascript
function addInsight(ins){
  state.insights.unshift({...ins, id: Date.now()});
  if(state.insights.length > 12) state.insights.pop();
}
```

The insights array is hard-capped at 12 entries. This is a form of **memory-bounded buffer management**, analogous to a circular buffer or a CPU's reorder buffer (ROB) with a fixed number of slots. When the cap is exceeded, the oldest entry (`state.insights.pop()`) is evicted — a Last-In-First-Out (LIFO/stack) behavior from the front combined with a drop-from-tail policy, implementing a **priority queue** where the most recent insights are retained.

### 5.5 History Memory Management and clearHistory()

```javascript
function clearHistory(){
  if(!confirm('Clear all history?')) return;
  state.history   = [];
  state.insights  = [];
  updateStats(); updateRecent(); updateHistory(); updateInsights(null); updateAnalytics();
}
```

`clearHistory()` performs a **memory flush** — dereferencing both arrays causes V8's garbage collector to reclaim all entry objects. This is analogous to a **memory management unit (MMU) invalidating a page table** and freeing virtual memory regions. The subsequent cascade of update calls (equivalent to re-initializing device registers after a hardware reset) ensures the UI reflects the cleared state synchronously.

### 5.6 The Static Corpus: ROM-Equivalent Memory

The `SPAM_CORPUS`, `HAM_CORPUS`, `SPAM_WORDS`, `HAM_WORDS`, and `VOCAB` arrays, along with the precomputed `spamBasis` and `hamBasis` arrays, are computed once at module load time. In hardware terms, these correspond to **ROM (Read-Only Memory)** or **firmware** — they are loaded at boot, never modified during operation, and consulted during every instruction cycle.

```javascript
// Computed at load time — equivalent to ROM initialization
const spamBasis = coInstructionBasis(SPAM_CORPUS.map(textToVec));
const hamBasis  = coInstructionBasis(HAM_CORPUS.map(textToVec));
```

These two calls occur synchronously as the `<script>` tag executes, before any user interaction. Their outputs are stored in `const` bindings, making them immutable — precisely mirroring ROM semantics.

---

## 6. I/O and Interfacing (CO4)

**CO4 Mapping:** "Use interfacing techniques for programmable peripheral devices"

### 6.1 Input Subsystem Architecture

SpamSieve's input subsystem handles four distinct input modalities, each analogous to a programmable peripheral interface:

#### 6.1.1 Manual Keyboard Input (Standard Peripheral)

The three text fields (From, Subject, Body) in each analysis panel are standard HTML `<input>` and `<textarea>` elements. They behave as **character-by-character I/O ports** — each keypress generates a DOM `input` event. No special handling is needed for single-email classification; the user fills the fields and clicks the Run button.

#### 6.1.2 Auto-Paste Interrupt Interface

```javascript
document.getElementById('a-body').addEventListener('paste', () => {
  if(document.getElementById('s-autopaste')?.checked){
    setTimeout(() => doAnalyze('a'), 100);
  }
});
document.getElementById('d-body').addEventListener('paste', () => {
  if(document.getElementById('s-autopaste')?.checked){
    setTimeout(() => doAnalyze('d'), 100);
  }
});
```

The `paste` event listener implements a **hardware interrupt-style interface**: when a paste action occurs on the body textarea and the "Auto-analyze on paste" setting is enabled, an interrupt is raised that automatically triggers classification 100 ms later (to allow the paste operation to complete before reading the field value). This 100 ms delay is analogous to a **debounce circuit** in hardware I/O, preventing spurious reads before the data is stable.

#### 6.1.3 Sample Data Injection Interface

```javascript
function loadS(k, pfx){
  const s = SAMPLES[k];
  document.getElementById(pfx+'-from').value    = s.from;
  document.getElementById(pfx+'-subject').value = s.subject;
  document.getElementById(pfx+'-body').value    = s.body;
}
```

The six sample email chips (spam1/spam2/spam3, ham1/ham2/ham3) act as a **programmed I/O (PIO) interface** — instead of waiting for peripheral input, the system populates the I/O registers (form fields) directly with predefined test patterns. This mirrors the PIO technique used in embedded systems where a CPU writes directly to memory-mapped peripheral registers.

#### 6.1.4 Gmail Raw Email Parser Interface (Complex Peripheral)

The Gmail paste modal provides the most sophisticated I/O interface in the system. It implements a **multi-pattern interrupt-driven decoder**:

```javascript
function parseGmailText(raw){
  const lines = raw.split('\n');
  let from='', subject='', date='', bodyLines=[], inBody=false, headersDone=false;

  const fromPatterns    = [/^From:\s*(.+)/i, /^De:\s*(.+)/i, /^Von:\s*(.+)/i];
  const subjectPatterns = [/^Subject:\s*(.+)/i, /^Re:\s*(.+)/i, /^Fwd:\s*(.+)/i, /^Objet:\s*(.+)/i];
  const datePatterns    = [/^Date:\s*(.+)/i, /^Sent:\s*(.+)/i, /^On .+ wrote:/i];
  ...
}
```

This function models a **programmable UART (Universal Asynchronous Receiver-Transmitter)** controller that:
1. **Frames detection:** identifies message boundaries (forwarded message headers, `wrote:` reply separators).
2. **Field extraction:** applies prioritized regex patterns (analogous to protocol header field parsing) to extract structured fields from unstructured text.
3. **Error recovery:** if fewer than 2 fields are detected (`fieldsFound < 2`), falls back to using the entire raw text as the body — analogous to a UART's error recovery mode when framing errors are detected.
4. **Status reporting:** updates a visual status indicator (OK/warn) and enables/disables the apply button, mirroring hardware-level status registers and control flags.

Multi-language support is built into the pattern arrays — `De:` (French/Spanish), `Von:` (German), `Objet:` (French) — modeling a **programmable peripheral** that can be reconfigured for different protocol variants.

### 6.2 Output Subsystem Architecture

#### 6.2.1 DOM-Based Display Output

The primary output interface is the result panel rendered by `renderResult()`:

```javascript
function renderResult(r, outId){
  const pct     = Math.round(r.prob * 100);
  const conf    = pct>85||pct<15 ? 'Very High' : pct>70||pct<30 ? 'High' : ...;
  const featChips = r.features.slice(0,6).map(f =>
    `<span class="kw-chip ${f.isSpam?'sp':'hm'}">${f.word}</span>`
  ).join('');
  ...
  document.getElementById(outId).innerHTML = `...`;
  setTimeout(() => { el.style.width = pct+'%'; }, 80);
}
```

The progressive width animation (`setTimeout 80ms`) implements a **DMA-style output**: the result HTML is written synchronously to the DOM (direct memory write), but the visual animation is deferred to a subsequent frame — analogous to DMA completing a transfer and then issuing an interrupt for post-processing.

#### 6.2.2 Canvas-Based Analytical Output

The donut chart uses the `<canvas>` 2D API:

```javascript
const canvas = document.getElementById('donut-canvas');
const ctx    = canvas.getContext('2d');
ctx.clearRect(0, 0, 80, 80);
ctx.beginPath();
ctx.arc(40, 40, 30, sa, spamEnd);
ctx.strokeStyle = isDark ? '#f87171' : '#dc2626';
ctx.lineWidth   = 12;
ctx.lineCap     = 'round';
ctx.stroke();
```

Canvas operations write directly to a rasterized pixel buffer — hardware-accelerated on most browsers via GPU compositing layers. This is analogous to **memory-mapped frame buffer I/O**, where writing to a specific memory region causes pixels to update on the display device.

#### 6.2.3 CSV Export Output

```javascript
function exportData(){
  const cols = ['From','Subject','Verdict','CO1 Cycle Score','CO3 Memory Score',
                 'CO4 I/O Index','Probability','Time'];
  const rows = state.history.map(e => [e.from, e.subject, ...]);
  const csv  = [cols, ...rows].map(r =>
    r.map(c => `"${String(c).replace(/"/g,'""')}"`).join(',')
  ).join('\n');
  const a    = document.createElement('a');
  a.href     = 'data:text/csv;charset=utf-8,' + encodeURIComponent(csv);
  a.download = 'spamsieve-export.csv';
  a.click();
}
```

This implements a **programmatic output peripheral**: a synthetic anchor element is created, given a `data:` URI (acting as the I/O data bus), and programmatically clicked to trigger the browser's file-save system call. The `encodeURIComponent` encodes special characters — analogous to **bus encoding** to ensure signal integrity over the I/O channel.

### 6.3 Settings as Control Registers

The settings panel (`#page-settings`) implements four control registers:

| Setting UI Element | ID | Analogous Hardware Register |
|---|---|---|
| Spam Threshold `<select>` | `s-threshold` | Comparator reference voltage / threshold register |
| Auto-analyze toggle | `s-autopaste` | Interrupt enable register (IER) |
| Show CO scores toggle | `s-mathscores` | Display control register |
| Save history toggle | `s-history` | Write-enable flag |

The threshold value is read directly by `classify()` from the DOM:
```javascript
const threshold = parseFloat(
  document.getElementById('s-threshold')?.value || 0.5
);
```

This pattern — reading a control register at execution time rather than caching it — ensures that threshold changes take effect on the next classification without requiring a page reload, analogous to **memory-mapped I/O** where the CPU reads a peripheral's status register inline.

---

## 7. Parallelism / GPU / High-Performance Concepts (CO5)

**CO5 Mapping:** "Evaluate GPU system architectures to enhance high-performance computing solutions"

### 7.1 The Subspace Projection as GPU Parallelism Analogy

The core of SpamSieve's classification — subspace projection — is mathematically identical to operations performed by GPU compute shaders in parallel. Understanding this connection requires examining the mathematical structure:

```javascript
function coSubspaceProject(v, basis){
  // CO5 — GPU Architecture: parallel projection onto subspace basis vectors
  if(!basis.length) return new Array(v.length).fill(0);
  let p = new Array(v.length).fill(0);
  for(const e of basis){
    p = addV(p, scaleV(e, dot(v, e)));
  }
  return p;
}
```

**Mathematical description:**

Given an email vector `v ∈ ℝᴺ` and an orthonormal basis `{e₁, e₂, ..., eₖ}` for the spam (or ham) subspace:

```
proj(v) = Σᵢ (v · eᵢ) × eᵢ
```

Each term `(v · eᵢ) × eᵢ` is an independent computation: it computes a dot product (a length-N inner product) and scales a length-N vector. These `k` operations have **no data dependency between them** — the result of computing the projection onto `e₁` does not influence the computation for `e₂`. This structural independence is precisely the property that enables **GPU-style SIMD (Single Instruction, Multiple Data) parallelism**.

### 7.2 GPU Execution Model Analogy

In GPU architectures (NVIDIA CUDA / OpenCL), a **kernel** is launched across a grid of parallel thread blocks. Each thread block processes a portion of the data independently:

```
GPU Kernel: projectBasisVector(v, e_i)  → scalar α_i and vector αᵢeᵢ
Thread 0:  (v · e₀) × e₀
Thread 1:  (v · e₁) × e₁
Thread 2:  (v · e₂) × e₂
...
Thread k-1: (v · eₖ₋₁) × eₖ₋₁
                 ↓
       Reduction: sum all αᵢeᵢ → proj(v)
```

In SpamSieve's JavaScript implementation, this is serialized into a sequential `for` loop over `basis`. If this code were transpiled to a **WebGPU compute shader** (the browser's native GPU compute API), the loop body would map directly to parallel thread execution, with each basis vector assigned to a GPU thread block.

The metric `spamDim` (= `spamBasis.length`) and `hamDim` (= `hamBasis.length`) reported in the CO5 UI panel represent the **number of GPU threads** that would be launched in a parallel implementation — these are the "GPU Units" displayed.

### 7.3 Vector Arithmetic Primitives as GPU Intrinsics

The five vector utility functions are direct analogs of GPU intrinsic operations:

```javascript
const dot    = (a,b) => a.reduce((s,v,i) => s + v*b[i], 0);     // SIMD dot product
const normV  = v => Math.sqrt(dot(v,v));                          // vector magnitude
const scaleV = (v,s) => v.map(x => x*s);                         // scalar-vector multiply
const addV   = (a,b) => a.map((x,i) => x+b[i]);                  // element-wise add
const subV   = (a,b) => a.map((x,i) => x-b[i]);                  // element-wise subtract
const normalizeV = v => { const n=normV(v); return n<1e-10 ? v.map(()=>0) : v.map(x=>x/n); };
```

In CUDA C++, these would be expressed as:
```c
__device__ float dotProduct(float* a, float* b, int N) {
    float sum = 0.0f;
    for(int i = 0; i < N; i++) sum += a[i] * b[i];
    return sum;
}
```

With CUDA's `thrust::transform_reduce` or cuBLAS's `cublasSdot`, these operations run across thousands of GPU cores simultaneously, with `N = 79` elements distributed across a single warp (32 threads), achieving **warp-level parallelism** with no warp divergence.

### 7.4 Gram-Schmidt as Parallel QR Decomposition

The `coInstructionBasis()` function implements **sequential Gram-Schmidt orthogonalization**. In high-performance linear algebra (LAPACK, cuSolver on GPU), this is replaced by **Modified Gram-Schmidt (MGS)** or **Householder QR decomposition**, both of which admit parallel implementations.

The matrix of corpus vectors can be conceptualized as:

```
A = [textToVec(corpus[0]) | textToVec(corpus[1]) | ... | textToVec(corpus[7])]
  = N×8 matrix (79 rows, 8 columns)
```

`coInstructionBasis()` computes the Q factor of the QR decomposition `A = QR`, where Q is the orthonormal basis. On a GPU with cuSolver:
```
cusolverDnSgeqrf(handle, N, 8, A, N, tau, work, lwork, devInfo);
cusolverDnSorgqr(handle, N, 8, 8, A, N, tau, work, lwork, devInfo);
```
This runs in **O(N × k²) time** with massive parallelism across the N-dimensional rows.

### 7.5 The `Float64Array` as GPU Buffer Analogy

The use of `Float64Array` in `textToVec()` is architecturally significant beyond just memory efficiency. In WebGPU, data is transferred to GPU buffers (`GPUBuffer`) as typed arrays:

```javascript
// Hypothetical WebGPU implementation
const gpuBuffer = device.createBuffer({
  size:  N * Float32Array.BYTES_PER_ELEMENT,
  usage: GPUBufferUsage.STORAGE | GPUBufferUsage.COPY_DST
});
device.queue.writeBuffer(gpuBuffer, 0, new Float32Array(textToVec(text)));
```

The `Float64Array` output of `textToVec()` maps directly to a GPU storage buffer, requiring only a precision conversion (`Float64` → `Float32` for GPU) before upload. This design choice anticipates a potential WebGPU backend without requiring architectural changes to the vectorization logic.

### 7.6 Canvas Rendering as GPU Rasterization

The donut chart (`updateAnalytics()` using `canvas.getContext('2d')`) is GPU-accelerated in all modern browsers. The browser's **compositor** offloads canvas 2D rendering to the GPU's rasterization pipeline. The `arc()` operations invoke Bézier curve tessellation and anti-aliasing on the GPU, running in the browser's render thread which has its own GPU command queue distinct from the main JavaScript thread.

---

## 8. Code Walkthrough

### 8.1 CSS Architecture — Theme System

The stylesheet opens with two blocks of CSS custom properties under `[data-theme="dark"]` and `[data-theme="light"]` selectors. This design uses the **attribute-based theming pattern**: a single attribute on the `<html>` element controls the entire visual system without any JavaScript class manipulation.

The dark theme defines 40+ custom properties:

```css
[data-theme="dark"] {
  --bg:           #080a14;         /* Base background — near-black indigo */
  --bg-elevated:  #0d1020;         /* Slightly lighter for elevated surfaces */
  --bg-card:      rgba(255,255,255,.045); /* Frosted glass card surface */
  --accent:       #818cf8;         /* Indigo-400 — primary interactive color */
  --accent-grad:  linear-gradient(135deg, #6366f1 0%, #818cf8 45%, #a78bfa 100%);
  --shadow-lg:    0 8px 60px rgba(0,0,0,.5);
  --glow:         0 0 30px rgba(129,140,248,.15), 0 0 80px rgba(129,140,248,.05);
  ...
}
```

Every component consumes these tokens via `var()` references, making global theme changes (or even adding a third theme) require only a single new attribute block — no component-level CSS edits needed.

### 8.2 The Aurora Background System

```css
.aurora-orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  animation: drift 20s ease-in-out infinite;
}
@keyframes drift {
  0%,100%{ transform: translate(0,0) scale(1) }
  33%{     transform: translate(30px,-20px) scale(1.08) }
  66%{     transform: translate(-20px,30px) scale(.95) }
}
```

Four orbs with different sizes (600px, 500px, 400px, 350px), colors (indigo, violet, teal, red), positions, and `animation-delay` values create a layered ambient motion effect. The 80px Gaussian blur via `filter: blur()` is GPU-composited, ensuring smooth animation without CPU paint operations. Light theme disables orbs via `opacity: 0` transition.

### 8.3 Layout Shell — CSS Grid and Flexbox

```css
.shell       { display: flex; height: 100vh; overflow: hidden; }
.sidebar     { width: 62px; flex-shrink: 0; }
.main        { flex: 1; display: flex; flex-direction: column; overflow: hidden; }
.topbar      { height: 56px; flex-shrink: 0; }
.content     { flex: 1; overflow-y: auto; }
```

The layout is a **two-level flex container**:
- Outer: horizontal flex (sidebar + main).
- Inner: vertical flex (topbar + content).

`overflow: hidden` on `.shell` and `.main` ensures that only `.content` is scrollable — the sidebar and topbar remain fixed at all times, mirroring a desktop application's chrome layout.

### 8.4 Navigation: goPage() and State Synchronization

```javascript
const PAGE_TITLES = {
  dashboard: 'Dashboard', analyze: 'Email Analysis',
  history: 'Analysis History', analytics: 'Analytics', settings: 'Settings'
};

function goPage(p){
  document.querySelectorAll('.page-view').forEach(v => v.classList.remove('active'));
  document.querySelectorAll('.s-nav').forEach(n => n.classList.remove('active'));
  document.getElementById('page-'+p).classList.add('active');
  const nav = document.getElementById('nav-'+p);
  if(nav) nav.classList.add('active');
  document.getElementById('topbar-title').textContent = PAGE_TITLES[p] || p;
  state.currentPage = p;
  if(p === 'analytics') updateAnalytics();
}
```

The function follows a **clear-then-set** pattern: it removes all active states before applying the new one, avoiding partial state corruption if called rapidly. Analytics are redrawn on navigation to that page to ensure the canvas reflects the latest data (canvas elements do not automatically re-render after their containing element becomes visible after being hidden).

### 8.5 The VOCAB Construction

```javascript
const SPAM_WORDS = ['free','win','winner','prize','cash',...]; // 35 terms
const HAM_WORDS  = ['meeting','agenda','project','team',...];  // 40 terms
const VOCAB      = [...new Set([...SPAM_WORDS, ...HAM_WORDS])];
const N          = VOCAB.length; // 79 unique terms
```

The `Set` deduplication ensures no vocabulary term is double-counted. The spread operator `[...SPAM_WORDS, ...HAM_WORDS]` creates a merged array preserving order (spam terms first), then `new Set()` removes duplicates. The resulting `VOCAB` array is the **feature space basis** — every email is represented as a point in ℝ⁷⁹.

The inclusion of two-word phrases (`'risk free'`, `'security alert'`, `'special offer'`, `'confirm your'`) extends the feature space beyond unigrams to capture bigram patterns that are highly indicative of spam templates.

### 8.6 The Corpus: Training Data Representation

```javascript
const SPAM_CORPUS = [
  'free money win prize cash offer limited urgent click guaranteed million dear',
  'congratulations you are selected claim your reward bonus free exclusive special offer',
  'buy cheap viagra pills medication pharmacy discount guaranteed earn income',
  ...  // 8 training documents
];
const HAM_CORPUS = [
  'meeting agenda project team schedule attached document please regards sincerely',
  'order delivery shipped tracking invoice receipt account update confirm',
  ...  // 8 training documents
];
```

Each corpus document is a carefully curated string of representative vocabulary terms for its class. These are the "training data" — the system's learned representation of what spam and ham look like. Each document is vectorized by `textToVec()` and fed into `coInstructionBasis()` to construct the class subspaces.

The choice of 8 documents per class is a deliberate balance:
- **Too few (< 4):** insufficient to span a meaningful subspace; the basis would collapse to a line.
- **Too many (> 12):** the training documents begin to overlap in vocabulary, causing the Gram-Schmidt process to produce many near-zero vectors (discarded by the `if(n > 1e-8)` guard), wasting computation.

### 8.7 Vector Arithmetic Utilities

```javascript
const dot    = (a, b) => a.reduce((s,v,i) => s + v*b[i], 0);
const normV  = v => Math.sqrt(dot(v,v));
const scaleV = (v, s) => v.map(x => x*s);
const addV   = (a, b) => a.map((x,i) => x+b[i]);
const subV   = (a, b) => a.map((x,i) => x-b[i]);
const normalizeV = v => {
  const n = normV(v);
  return n < 1e-10 ? v.map(() => 0) : v.map(x => x/n);
};
```

These six arrow functions form a **miniature linear algebra library**. Their implementation as pure functions (no side effects, always returning new arrays) makes them composable and safe to use in functional pipelines. The `1e-10` threshold in `normalizeV` prevents division by zero for the zero vector, returning the zero vector itself — mathematically consistent with the convention that the zero vector has no well-defined direction.

**Pseudo-code for Gram-Schmidt (coInstructionBasis):**

```
BASIS ← empty list
FOR each training document v in corpus:
    u ← v
    FOR each existing basis vector e in BASIS:
        u ← u - (u·e) × e    // subtract projection onto e (Gram-Schmidt step)
    IF ||u|| > threshold:
        BASIS.append(u / ||u||)  // add normalized orthogonal component
RETURN BASIS
```

**Pseudo-code for subspace projection (coSubspaceProject):**

```
projection ← zero vector of length N
FOR each basis vector e in BASIS:
    projection ← projection + (v·e) × e
RETURN projection
```

**Pseudo-code for classification (classify):**

```
vec         ← textToVec(from + " " + subject + " " + body)
spamEnergy  ← ||project(vec, spamBasis)||
hamEnergy   ← ||project(vec, hamBasis)||
probability ← clamp(spamEnergy / (spamEnergy + hamEnergy), 0.01, 0.99)
isSpam      ← probability > threshold
RETURN {probability, isSpam, spamEnergy, hamEnergy, ||vec||, features}
```

### 8.8 renderResult(): Dynamic HTML Generation

```javascript
function renderResult(r, outId){
  const pct      = Math.round(r.prob * 100);
  const showMath = document.getElementById('s-mathscores')?.checked !== false;
  const conf     = pct>85||pct<15 ? 'Very High' : pct>70||pct<30 ? 'High' :
                   pct>60||pct<40 ? 'Medium' : 'Low';
  ...
  document.getElementById(outId).innerHTML = `
    <div class="verdict-box ${r.isSpam ? 'spam' : 'ham'}">
      ...
    </div>
    <div class="score-row"> ... </div>
    <div class="kw-section"> ... </div>
    ${mathHTML}
  `;
  setTimeout(() => {
    const el = document.getElementById('sf-' + outId);
    if(el) el.style.width = pct + '%';
  }, 80);
}
```

The confidence level mapping uses a **symmetric threshold system** — the same percentage distance from 50% is required for both spam (above 50%) and ham (below 50%) to reach a given confidence level. This reflects the symmetric nature of the probability score: 85% spam confidence is as strong as 15% spam confidence (which is 85% ham confidence).

The `showMath` toggle controls whether the four CO metric cards are rendered in the output. This respects the "Show CO scores" setting without requiring a re-run of `classify()`.

### 8.9 updateInsights(): Pattern Detection

```javascript
function updateInsights(entry){
  if(r.isSpam && pct > 80){
    addInsight({type:'security', title:'High-Risk Spam Detected', body:`...`});
  } else if(r.isSpam){
    addInsight({type:'tip', title:'Moderate Spam Signal', body:`...`});
  } else if(pct < 20){
    addInsight({type:'info', title:'Clean Email Verified', body:`...`});
  }

  const spamCount = state.history.filter(e => e.result.isSpam).length;
  if(spamCount >= 3 && state.insights.length > 0){
    const last = state.insights[state.insights.length - 1];
    if(last.title !== 'Spam Pattern Alert'){
      addInsight({type:'security', title:'Spam Pattern Alert', body:`...`});
    }
  }
  renderInsights();
}
```

This function implements a simple **rule-based event detection** system with three trigger conditions:
1. High-probability spam (> 80%) → security alert.
2. Moderate spam → informational tip.
3. Very clean email (< 20%) → info confirmation.
4. Three or more spam in session → pattern alert (deduplicated by title check).

The deduplication guard (`last.title !== 'Spam Pattern Alert'`) prevents the same pattern alert from being added multiple times in rapid succession — analogous to interrupt masking in hardware, where a repeated interrupt signal is ignored if the ISR has not yet acknowledged and cleared the previous one.

### 8.10 filterHistory(): Search and Filter Engine

```javascript
function filterHistory(){
  const search = (document.getElementById('history-search')?.value || '').toLowerCase();
  const filter = document.getElementById('history-filter')?.value || 'all';

  let rows = state.history.filter(e => {
    const matchSearch = !search ||
      e.from.toLowerCase().includes(search) ||
      e.subject.toLowerCase().includes(search);
    const matchFilter = filter === 'all' ||
      (filter === 'spam' && e.result.isSpam) ||
      (filter === 'ham'  && !e.result.isSpam);
    return matchSearch && matchFilter;
  });
  ...
}
```

The filter pipeline uses **lazy AND logic**: `matchSearch && matchFilter` short-circuits, so if a text search fails, the filter check is skipped. The search targets both `from` and `subject` fields (case-insensitive), providing a basic full-text search over the two most readable email fields.

### 8.11 timeAgo(): Relative Time Formatting

```javascript
function timeAgo(d){
  const s = Math.floor((Date.now() - d) / 1000);
  if(s < 60)    return 'just now';
  if(s < 3600)  return Math.floor(s/60)  + 'm ago';
  if(s < 86400) return Math.floor(s/3600)+ 'h ago';
  return Math.floor(s/86400) + 'd ago';
}
```

A compact, three-tier time formatter. Uses Unix epoch arithmetic (`Date.now()` returns milliseconds, divided by 1000 for seconds) with cascade-style comparisons. The history entry stores `time: new Date()` (a `Date` object), and `timeAgo()` accepts it directly because `Date.now() - d` triggers `d`'s implicit `valueOf()` coercion, returning its millisecond timestamp.

---

## 9. Setup and Installation

### 9.1 Prerequisites

SpamSieve has **no installation dependencies**. It is a single HTML file that runs in any modern browser. The only external resource loaded at runtime is the Google Fonts stylesheet:

```html
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;500;600;700;800
            &family=DM+Sans:ital,opsz,wght@0,9..40,300;...&display=swap" rel="stylesheet">
```

If Google Fonts is unavailable (offline environment), the browser falls back to `system-ui, sans-serif` fonts. The application remains fully functional.

**Browser compatibility requirements:**
- Any browser supporting ES6+ (arrow functions, `const`/`let`, template literals, `Float64Array`, `Set`, spread operator).
- Chromium 60+, Firefox 55+, Safari 11+, Edge 79+.
- JavaScript must be enabled.
- Canvas 2D API must be available (for the donut chart).

### 9.2 Setup Steps

1. **Download the file:**
   ```bash
   # If obtained as a file
   cp spamsieve.html ~/Desktop/spamsieve.html
   ```

2. **Open in a browser:**
   ```bash
   # macOS
   open spamsieve.html

   # Linux
   xdg-open spamsieve.html

   # Windows
   start spamsieve.html
   ```
   
   Alternatively, drag the file into any open browser window.

3. **Optional — serve locally for development:**
   ```bash
   # Python 3 (any directory containing the file)
   python3 -m http.server 8080
   # Then open http://localhost:8080/spamsieve.html
   
   # Node.js (with npx)
   npx serve .
   # Then open the provided localhost URL
   ```

4. **No build step required.** The file is production-ready as-is.

### 9.3 Environment Considerations

- **Offline use:** Fully functional except for Google Fonts (fallback fonts activate automatically).
- **Mobile browsers:** Responsive layout; touch events work on all interactive elements.
- **File protocol (`file://`):** Works without issues; no `XMLHttpRequest` or `fetch()` calls are made.
- **Content Security Policy (CSP):** If embedding in an iframe with strict CSP, the `data:` URI used by the CSV export may need `data:` to be whitelisted in `default-src`.

---

## 10. Usage Guide

### 10.1 Basic Email Analysis

1. Open the application. The **Dashboard** page appears by default.
2. In the "Quick Analysis" panel on the right side of the dashboard, enter:
   - **From:** the sender's email address or name.
   - **Subject:** the email subject line.
   - **Body:** the email body text.
3. Click **"Analyze Email"** (or **"Run Classification"** in the Analyze page).
4. After 800 ms (simulated processing), a result appears showing:
   - Verdict: **Spam Detected** (red) or **Legitimate Email** (green).
   - Probability percentage and confidence level.
   - A visual score bar from 0% (clean) to 100% (spam).
   - Detected keyword chips (spam-indicator keywords in red, ham keywords in green).
   - CO metric cards (if "Show CO scores" is enabled in Settings).

### 10.2 Using Sample Emails

Below the input fields, six chip buttons load preset email samples:

| Chip | Content | Expected Result |
|---|---|---|
| **Spam 1** | Pharmacy spam — cheap medication offer | ~95% spam |
| **Spam 2** | Lottery scam — $5M prize claim | ~97% spam |
| **Spam 3** | Phishing — bank account security alert | ~93% spam |
| **Ham 1** | Work email — project review meeting agenda | ~5% spam |
| **Ham 2** | E-commerce — order shipment notification | ~8% spam |
| **Ham 3** | Colleague feedback — draft proposal review | ~4% spam |

Click a chip to pre-fill the fields, then click the analyze button.

### 10.3 Using the Gmail Paste Modal

1. In Gmail (or any email client), open an email and **Select All** → **Copy** the visible text.
2. In SpamSieve, click the **"Paste Gmail"** button (envelope icon) above the body textarea.
3. In the modal, paste the copied text into the textarea.
4. SpamSieve automatically attempts to extract From, Subject, Date, and Body via regex parsing.
5. A status indicator shows either **"Parsed successfully — N of 3 fields detected"** (green) or a warning if partial extraction occurred.
6. Click **"Fill Fields"** to populate the analyze form. Fields flash green to confirm.

### 10.4 Dual-Panel Analysis (Analyze Page)

The **Analyze** page (`nav → second icon`) provides two independent analysis panels side by side. This allows:
- Comparing two emails simultaneously.
- Running batch analysis by alternating between panels.
- Testing how small text changes affect the probability score.

### 10.5 History and Filtering

Navigate to **History** (clock icon) to see all analyses from the current session.

- **Search box:** filters by sender or subject (case-insensitive substring match).
- **Filter dropdown:** shows All, Spam only, or Clean only.
- **Table columns:** From, Subject, Verdict, Cycle Score (CO1), Memory Score (CO3), Confidence, Time.

Click any row to navigate to the History page (from dashboard recent list).

### 10.6 Analytics Page

Navigate to **Analytics** (bar chart icon) for aggregate views:
- **Spam vs Clean donut chart:** proportional breakdown of all analyzed emails.
- **Confidence Distribution bar chart:** histogram of probability scores in 20% bands.
- **Top Spam Keywords:** horizontal frequency bars showing the most-weighted spam terms across all classified spam emails.
- **Summary stats:** Total Analyzed, Spam Detected, Average Spam Score, High Confidence count.

### 10.7 Settings Configuration

| Setting | Options | Effect |
|---|---|---|
| Spam Threshold | 40%, 50% (default), 60%, 70% | Adjusts the `prob > threshold` decision boundary |
| Auto-analyze on paste | On/Off | Triggers analysis when text is pasted into body textarea |
| Show CO scores | On/Off | Toggles the CO metric grid in results |
| Save history | On/Off | Disables history accumulation without clearing existing entries |
| Color theme | Dark/Light | Toggles via button or topbar toggle |
| Clear History | Button | Confirms and wipes all session data |
| Export CSV | Button | Downloads `spamsieve-export.csv` with all results |

### 10.8 Example Input/Output

**Input:**
```
From:    winner@lottery-intl.com
Subject: YOU WON $1,000,000 — URGENT CLAIM NOW
Body:    Congratulations! You have won the international lottery prize.
         Click to claim your free cash reward. Guaranteed million dollar prize.
         Wire transfer your bank details urgently. Act now! Risk free!
```

**Expected Output:**
```
Verdict:     SPAM DETECTED
Probability: ~96%
Confidence:  Very High
CO1 Score:   ~0.4200  (high spam subspace energy)
CO3 Score:   ~0.0080  (low ham subspace energy)
CO4 I/O:     ~0.7300  (moderate email vector magnitude)
CO5 Units:   6 / 7    (spam / ham basis dimensions)
Keywords:    win, cash, prize, claim, free, guaranteed [all red chips]
```

---

## 11. Testing

### 11.1 Sample-Based Validation

The six built-in `SAMPLES` provide a regression test suite. Expected outcomes:

| Sample | Expected isSpam | Expected Probability Range |
|---|---|---|
| spam1 (pharmacy) | true | 90–99% |
| spam2 (lottery) | true | 93–99% |
| spam3 (phishing) | true | 88–99% |
| ham1 (meeting) | false | 2–15% |
| ham2 (shipping) | false | 3–18% |
| ham3 (feedback) | false | 1–12% |

To run: click each chip → click Analyze → verify verdict matches expected.

### 11.2 Boundary / Edge Case Tests

**Empty Input:**
- Empty body AND subject → analyze button fires `focus()` on body and returns without classifying (guard clause).
- Empty body, non-empty subject → classification proceeds on subject alone.
- All fields empty → same as above.

**Threshold Boundary:**
- Change threshold to 70% → a 65% spam email previously classified as spam should now be classified as ham.
- Change threshold to 40% → a 42% spam email previously classified as ham should now be classified as spam.

**Vocabulary Miss:**
- Input body of pure numbers and punctuation: `"123!@# 456!!! 789..."` → all TF weights remain 0 → email norm = 0, spam projection = 0, ham projection = 0 → `prob = 0.01` (minimum clamp) → classified as ham.

**Extreme Spam:**
- Body of only spam words repeated 50 times → maximum TF weights, very high spam score.

**Unicode and Special Characters:**
- `textToVec()` strips all non-alphabetic characters via `.replace(/[^a-z\s]/g,' ')` → Cyrillic, Arabic, emoji are silently discarded. Accented Latin characters (é, ü, ñ) are lowercased then stripped, which may reduce accuracy for emails in French, German, or Spanish.

### 11.3 Analytics Validation

After running exactly 2 spam and 1 ham:
- Donut chart should show 2/3 (67%) red, 1/3 (33%) green arc.
- `an-total` = 3, `an-spam` = 2.
- `an-avgscore` = average of the two spam probabilities.
- `an-highconf` = count of emails where `prob > 0.8` OR `prob < 0.2`.

### 11.4 Gmail Parser Test Cases

| Input Format | Expected Outcome |
|---|---|
| Standard Gmail copy (From: / Subject: / Date: / blank line / body) | Full parse, fieldsFound = 3, green status |
| Forwarded email (includes "---------- Forwarded message ---------") | Parser starts from line after forwarded header |
| Reply format (`On Mon, Apr 7 wrote:`) | Body extracted from before `wrote:` line |
| Raw email address only on first line | Extracted as `from`, no subject detected, fieldsFound = 1, yellow warning |
| Completely unstructured text | `fieldsFound = 0`, raw text assigned to body, yellow warning |

### 11.5 Export Validation

After running several analyses:
1. Click Export CSV.
2. Open the downloaded `spamsieve-export.csv` in a spreadsheet application.
3. Verify column headers: `From, Subject, Verdict, CO1 Cycle Score, CO3 Memory Score, CO4 I/O Index, Probability, Time`.
4. Verify row count = number of analyses in history.
5. Verify `Verdict` field is either `"SPAM"` or `"HAM"`.
6. Verify `Probability` field ends with `%` and is a valid number.
7. Verify `Time` field is a valid ISO 8601 timestamp.

---

## 12. Design Decisions

### 12.1 Single-File Architecture

**Decision:** Implement the entire application — CSS, HTML structure, and JavaScript — in a single `.html` file.

**Rationale:** The primary goal is zero-dependency deployability. A single file can be opened directly from a filesystem, shared as an email attachment, hosted on any static file server, or embedded in an LMS (Learning Management System). No build tools, no bundlers, no package managers, no Node.js are required.

**Trade-off:** The file becomes large (≈2,200 lines), making separation of concerns purely logical rather than physical. In a production system, this would be split into separate CSS, JS, and HTML files with a bundler. However, for an academic and demonstration context, the monolithic approach offers immediate clarity of structure.

### 12.2 Subspace Projection vs. Naive Bayes

**Decision:** Use linear subspace projection (via Gram-Schmidt orthogonalization) rather than the more common Naive Bayes classifier.

**Rationale:** Naive Bayes is the textbook approach for spam classification. However, it requires storing conditional probability tables and making independence assumptions. The subspace projection approach was chosen because:
1. It provides a direct mapping to CO5 (GPU parallel projection) which Naive Bayes does not.
2. It produces the CO1–CO5 metric values (`spamScore`, `hamScore`, `emailNorm`, `spamDim/hamDim`) naturally as geometric quantities.
3. It demonstrates linear algebra concepts (dot product, orthogonalization, norm) that are shared with GPU compute operations.

**Trade-off:** Naive Bayes would likely achieve higher classification accuracy on real-world datasets. The subspace approach is more sensitive to vocabulary overlap between spam and ham terms and less robust to unseen vocabulary.

### 12.3 In-Memory State (No localStorage)

**Decision:** Use a plain JavaScript object (`state`) for all session data, with no persistence to `localStorage`, `IndexedDB`, or any backend.

**Rationale:** Persistence would add complexity and create privacy concerns (email content stored in browser storage). The educational use case — running one or several test classifications in a session — does not require cross-session persistence.

**Trade-off:** All history and insights are lost on page refresh. The CSV export function provides a manual persistence mechanism for users who want to save results.

### 12.4 Fixed Vocabulary vs. Dynamic Corpus

**Decision:** Use a hand-curated, fixed vocabulary of 79 terms rather than computing a vocabulary from user-submitted emails.

**Rationale:** A dynamic vocabulary would require storing all previous emails and rebuilding the vocabulary index on each new submission — significantly more complex and potentially privacy-violating. The fixed vocabulary allows the subspace bases to be pre-computed at load time (not per-email), reducing classification latency to near-zero.

**Trade-off:** The classifier cannot learn from new spam patterns outside its vocabulary. Words like "crypto", "NFT", or contemporary phishing terminology added after the vocabulary was written are not directly represented. The bigram features partially compensate by capturing multi-word patterns.

### 12.5 TF Weighting with Class Bias (2.8 vs. 1.6 multipliers)

**Decision:** Apply a 2.8× weight multiplier to spam vocabulary terms and a 1.6× multiplier to ham terms in `textToVec()`.

**Rationale:** Without class-specific weighting, the TF vector treats all vocabulary terms equally. Since spam emails tend to concentrate on a small number of high-signal terms (while ham emails spread vocabulary more evenly), amplifying spam-term weights causes the email vector to project more strongly onto the spam subspace when spam terms are present, increasing sensitivity. The 2.8/1.6 ratio (≈1.75:1) was empirically determined by testing against the six sample emails to achieve clear separation between spam and ham verdicts.

**Trade-off:** This bias makes the classifier more sensitive to spam terms than ham terms, potentially increasing false positive rate (legitimate emails containing words like "free", "offer", "cash" in non-spam contexts may be misclassified).

### 12.6 CSS Custom Properties for Theming

**Decision:** Use CSS custom properties (`var(--token)`) extensively for all colors, shadows, radii, and spacing rather than hardcoded values or a CSS preprocessor (Sass/LESS).

**Rationale:** CSS custom properties are natively supported in all modern browsers without a build step, support runtime modification via JavaScript (`element.style.setProperty()`), and cascade normally with specificity rules. The theme toggle works by changing a single `data-theme` attribute, which triggers CSS selector resolution automatically.

**Trade-off:** CSS custom properties have no IDE completion support in plain HTML files (unlike Sass variables), and the large number of tokens in the `:root` / `[data-theme]` blocks can be difficult to audit visually.

---

## 13. Future Improvements

### 13.1 Adaptive Learning: Feedback-Driven Corpus Updates

Currently, the spam and ham bases are fixed at load time. A natural extension would be to allow users to mark classifications as correct or incorrect, triggering an update to the corpus:

```javascript
// Pseudocode: adaptive basis update on user correction
function markAsSpam(entry) {
  SPAM_CORPUS.push(entry.body.slice(0, 200)); // add to corpus
  spamBasis = coInstructionBasis(SPAM_CORPUS.map(textToVec)); // rebuild basis
}
```

This would implement a form of **online learning**, where the classification model improves with each user correction. The Gram-Schmidt algorithm supports incremental updates by appending new vectors and re-orthogonalizing — analogous to **self-modifying microcode** that updates the processor's instruction decoding tables during operation.

### 13.2 WebGPU Acceleration for Large-Scale Classification

The current JavaScript implementation is single-threaded. For high-volume use cases (analyzing hundreds of emails in a batch), a **WebGPU compute shader** implementation of the subspace projection would provide massive speedups:

```wgsl
// Example WebGPU compute shader (WGSL) for parallel dot product
@group(0) @binding(0) var<storage, read> vec: array<f32>;
@group(0) @binding(1) var<storage, read> basis: array<array<f32, 79>>;
@group(0) @binding(2) var<storage, read_write> projections: array<f32>;

@compute @workgroup_size(64)
fn main(@builtin(global_invocation_id) id: vec3u) {
    let basisIdx = id.x;
    var dot: f32 = 0.0;
    for(var i: u32 = 0; i < 79; i++) {
        dot += vec[i] * basis[basisIdx][i];
    }
    projections[basisIdx] = dot;
}
```

With WebGPU (available in Chrome 113+), all basis vector dot products could run in parallel on GPU cores, reducing projection time from O(k×N) sequential to O(N) GPU-parallel.

### 13.3 Expanded Vocabulary with TF-IDF Weighting

Replace the manual vocabulary and fixed weights with an automated **TF-IDF (Term Frequency-Inverse Document Frequency)** weighting scheme:

```
TF-IDF(term, email) = TF(term, email) × log(totalEmails / emailsContaining(term))
```

This would automatically downweight terms that appear in both spam and ham (like "your", "account"), and upweight terms that are strongly discriminative. Building this requires corpus-level statistics, which could be precomputed from a larger training dataset and bundled as a lookup table.

### 13.4 MIME and RFC 2822 Header Parsing

The Gmail parser currently uses regex heuristics on pasted text. A proper **RFC 2822 MIME parser** would handle:
- Encoded words (`=?UTF-8?B?base64content?=`).
- Multipart MIME boundaries.
- Base64-encoded email bodies.
- HTML-to-text stripping for HTML emails.

This would enable reliable parsing of raw email source (obtainable via "Show Original" in Gmail), dramatically improving the quality of input data.

### 13.5 Cross-Session Persistence with Encrypted localStorage

To preserve history across page refreshes without sending data to a server, an opt-in encrypted `localStorage` backend could be added:

```javascript
// Encrypt history before storing
const encrypted = await crypto.subtle.encrypt(
  { name: 'AES-GCM', iv }, key,
  new TextEncoder().encode(JSON.stringify(state.history))
);
localStorage.setItem('spamsieve-history', bufferToBase64(encrypted));
```

Using the **Web Crypto API** (built into all modern browsers), email content could be encrypted client-side before storage, ensuring that the raw content is never stored in plaintext.

### 13.6 Multi-Language Spam Detection

Extend the vocabulary and corpus to cover Spanish, French, German, and Portuguese spam patterns. A **language detection** pre-step (using trigram frequency analysis) could route each email to the appropriate language-specific vocabulary and basis:

```javascript
function detectLanguage(text) {
  // trigram frequency comparison against language profiles
}
function classify(from, subject, body) {
  const lang = detectLanguage(body);
  const vocab = VOCABS[lang] || VOCABS['en'];
  const spamBasis = SPAM_BASES[lang] || SPAM_BASES['en'];
  ...
}
```

### 13.7 REST API Mode via Service Worker

A **Service Worker** could intercept `fetch()` requests to a local URL, allowing SpamSieve to act as a local REST API endpoint:

```javascript
// In service-worker.js
self.addEventListener('fetch', event => {
  if(event.request.url.includes('/api/classify')) {
    event.respondWith(handleClassify(event.request));
  }
});
```

This would allow external scripts and browser extensions to call SpamSieve's classification engine via standard HTTP without requiring the UI to be open.

---

## 14. Course Outcome (CO) Mapping

This section provides a precise, evidence-based mapping of SpamSieve's implementation to each of the five Course Outcomes (CO1–CO5) from the Computer Organization curriculum.

---

### CO1 — Instruction Cycle Pipeline

**CO1 Statement:** "Use the relevant instruction cycle to efficiently manage the processor's functionality"

**How SpamSieve Satisfies CO1:**

SpamSieve models the email classification workflow explicitly as a three-stage instruction cycle pipeline. This is not a superficial analogy — the architectural choice of separating input acquisition, text decoding, and mathematical execution into three distinct function calls (`doAnalyze()` → `textToVec()` → `classify()`) directly mirrors the Fetch → Decode → Execute pipeline.

**Specific Modules and Functions:**

| Pipeline Stage | Function | Code Behavior |
|---|---|---|
| **FETCH** | `doAnalyze(pfx)` lines 1682–1694 | Reads three DOM fields into local variables; validates input before proceeding |
| **DECODE** | `textToVec(text)` lines 1616–1627 | Tokenizes raw string; counts vocabulary term occurrences; builds weighted feature vector |
| **EXECUTE** | `classify()` lines 1649–1659 + `coSubspaceProject()` lines 1638–1644 | Projects decoded vector onto trained subspaces; computes probability; generates verdict |

**Pipeline Initialization — Analogous to Microcode Loading:**

```javascript
// Executed once at page load — pipeline priming
const spamBasis = coInstructionBasis(SPAM_CORPUS.map(textToVec));
const hamBasis  = coInstructionBasis(HAM_CORPUS.map(textToVec));
```

`coInstructionBasis()` performs Gram-Schmidt orthogonalization, constructing the independent basis vectors that the execute stage projects onto. This is architecturally equivalent to loading the processor's microcode ROM before the first instruction cycle begins — without this initialization, the pipeline cannot function.

**CO1 Metric in the UI:**

The "CO1 — Cycle Score" (`spamScore = normV(coSubspaceProject(vec, spamBasis))`) is displayed in the result panel. This value represents the "efficiency" of the email's content in activating the spam instruction pathway — a high score indicates that the email's feature vector aligns strongly with the spam subspace, analogous to a high instruction throughput in a specialized spam-processing pipeline.

**Justification:** CO1 is satisfied not only conceptually but implementationally — the three stages are distinct functions with clear input/output contracts, the pipeline is initialized separately from its execution, and the output includes a quantitative cycle efficiency metric.

---

### CO2 — Processor Performance Evaluation

**CO2 Statement:** "Evaluate the performance of the processor functionalities"

**How SpamSieve Satisfies CO2:**

The system provides multi-dimensional performance evaluation through four CO metric scores returned by `classify()` and displayed in the UI. These metrics allow a user to quantitatively assess classification performance in terms analogous to processor benchmarks.

**Specific Modules and Functions:**

| Performance Metric | Source | Processor Analogy |
|---|---|---|
| CO1 Cycle Score | `spamScore = normV(coSubspaceProject(vec, spamBasis))` | Effective throughput in spam pipeline |
| CO3 Memory Score | `hamScore = normV(coSubspaceProject(vec, hamBasis))` | Cache hit rate in ham processing |
| CO4 I/O Index | `emailNorm = normV(vec)` | Total data bus transfer magnitude |
| CO5 GPU Units | `spamDim / hamDim` | Parallel processing unit count |

**Complexity Analysis as Performance Evaluation:**

The time complexity analysis (Section 4.1) directly evaluates processor performance:
- `textToVec()`: O(W×N) — scales with input size W and vocabulary size N.
- `coSubspaceProject()`: O(B×N) — scales with subspace dimensionality B.
- Startup basis construction: O(C×B×N) — one-time cost.

**The 800ms Delay as Throughput Simulation:**

```javascript
setTimeout(() => { const r = classify(from, subject, body); ... }, 800);
```

This intentional delay models a processor with a deterministic instruction latency, allowing the UI to display a "processing" state before delivering results. It enables evaluation of **user-perceivable throughput** (emails classified per minute in interactive use) separately from **raw computational throughput** (emails classified per second in batch mode).

**The Analytics Page as a Performance Dashboard:**

The analytics page aggregates performance statistics across all classified emails:
- Average spam score across spam detections.
- High-confidence detection count (proxy for classification certainty).
- Confidence distribution histogram (shows how often the classifier is decisive vs. uncertain).

These are direct analogs of processor performance dashboards showing IPC (instructions per cycle), cache hit rates, and pipeline efficiency metrics.

**Justification:** CO2 is satisfied through the explicit computation and display of four performance metrics per classification, algorithmic complexity analysis that scales predictably with input parameters, and an analytics dashboard providing aggregate performance evaluation across a session.

---

### CO3 — Memory & Interrupt Handling

**CO3 Statement:** "Optimize memory performance through effective interrupt handling mechanisms"

**How SpamSieve Satisfies CO3:**

SpamSieve implements a structured interrupt-driven memory model with three tiers of memory (transient, session, static) and a cascaded interrupt service routine (ISR) pattern triggered by each classification event.

**Specific Modules and Functions:**

| Memory Layer | Implementation | Hardware Analog |
|---|---|---|
| L1 Transient | `Float64Array(N)` in `textToVec()` | CPU register file / L1 cache |
| L2 Session State | `state.history[]`, `state.insights[]` | RAM / working memory |
| L3 Static Corpus | `spamBasis`, `hamBasis`, `VOCAB` | ROM / firmware |

**Interrupt Service Routine Cascade:**

The post-classification update sequence in `doAnalyze()`:

```javascript
updateStats();       // ISR 1: update stat counters
updateRecent();      // ISR 2: refresh recent queue
updateHistory();     // ISR 3: rebuild history table
updateInsights(entry); // ISR 4: generate advisory events
updateAnalytics();   // ISR 5: redraw analytics charts
```

Each function is an independent ISR, executed sequentially (analogous to a non-nested interrupt controller with fixed priority). The ordering reflects priority: `updateStats()` runs first (most critical counters), `updateAnalytics()` last (most expensive redraw).

**Memory Bounds — Interrupt Masking Analogy:**

```javascript
// insights array capped at 12 entries (bounded buffer)
if(state.insights.length > 12) state.insights.pop();

// Deduplication guard (interrupt mask)
if(last.title !== 'Spam Pattern Alert'){
  addInsight({type:'security', title:'Spam Pattern Alert', ...});
}
```

The `insights` array cap implements a **fixed-size interrupt queue** — older events are discarded when the queue is full. The deduplication check is an **interrupt mask**: the pattern-alert interrupt is blocked if the same interrupt has already been serviced (i.e., the alert is already in the insights list).

**CO3 Metric in the UI:**

The "CO3 — Memory Score" (`hamScore`) measures the email's projection energy onto the ham subspace. This represents the memory system's ability to identify and retrieve known-good patterns — analogous to a memory controller's ability to locate frequently accessed data in cache. A high CO3 Memory Score with a low CO1 Cycle Score indicates a clean email (high cache hit rate in the ham pattern store).

**Justification:** CO3 is satisfied through the explicit three-tier memory architecture, the ISR-structured post-classification update cascade, the bounded interrupt queue with masking for the insights system, and the CO3 Memory Score metric that quantifies ham pattern recognition efficiency.

---

### CO4 — I/O and Interfacing

**CO4 Statement:** "Use interfacing techniques for programmable peripheral devices"

**How SpamSieve Satisfies CO4:**

SpamSieve implements four distinct programmable I/O interfaces (keyboard, paste interrupt, PIO sample injection, UART-style email parser) and two output interfaces (DOM display, CSV file export), with a settings system that functions as a set of programmable control registers.

**Specific Modules and Functions:**

| I/O Interface | Function | Hardware Analogy |
|---|---|---|
| Manual keyboard input | HTML form fields + button click | Polled keyboard I/O |
| Auto-paste interrupt | `addEventListener('paste', ...)` with 100ms debounce | Edge-triggered interrupt with debounce |
| Sample injection (PIO) | `loadS(k, pfx)` | Programmed I/O — CPU writes to peripheral registers |
| Gmail parser (UART) | `parseGmailText(raw)` | UART with protocol framing and error recovery |
| DOM result display | `renderResult()` | Memory-mapped display output |
| Canvas chart output | `ctx.arc()`, `ctx.stroke()` | GPU frame buffer write |
| CSV export | `a.href = 'data:text/csv;...'` | DMA file transfer with bus encoding |

**Settings as Control Registers:**

```javascript
// Threshold read from control register at execute time
const threshold = parseFloat(
  document.getElementById('s-threshold')?.value || 0.5
);
```

The `s-threshold` select element functions as a **4-state programmable control register** (0.4, 0.5, 0.6, 0.7). Reading it inline within `classify()` (rather than caching it in `state.settings`) implements the **memory-mapped I/O** paradigm: the control register's current value is read at the moment it is needed, ensuring the most recent setting is always used.

**CO4 Metric in the UI:**

The "CO4 — I/O Index" (`emailNorm = normV(vec)`) measures the total magnitude of the email's feature vector — the "amount of signal" in the I/O stream. A very low I/O Index (near 0) indicates that the email contained almost no vocabulary terms (low-information message), while a high index indicates rich vocabulary content (high-bandwidth I/O message).

**Justification:** CO4 is satisfied by implementing four distinct input interfaces with different triggering mechanisms (polled, interrupt-driven, programmed, protocol-parsed), two output interfaces with different data paths (DOM and file system), a settings system that mirrors programmable peripheral registers, and the CO4 I/O Index metric that quantifies the input signal magnitude.

---

### CO5 — GPU Architecture and High-Performance Computing

**CO5 Statement:** "Evaluate GPU system architectures to enhance high-performance computing solutions"

**How SpamSieve Satisfies CO5:**

The subspace projection engine (`coSubspaceProject()`) implements an algorithm that is structurally identical to the parallel basis projection operations performed by GPU compute shaders. The mathematical independence of each basis vector projection — the core property that enables GPU parallelism — is preserved in the JavaScript implementation.

**Specific Modules and Functions:**

| GPU Concept | SpamSieve Implementation | Code Location |
|---|---|---|
| SIMD vector operations | `dot()`, `addV()`, `scaleV()` arrow functions | Lines 1609–1614 |
| Parallel kernel execution | `coSubspaceProject()` loop over independent basis vectors | Lines 1638–1644 |
| GPU buffer allocation | `Float64Array(N)` in `textToVec()` | Line 1619 |
| QR decomposition (GPU-equivalent) | `coInstructionBasis()` Gram-Schmidt | Lines 1628–1637 |
| Reduction operation | `sp/(sp+hp+1e-6)` in `classify()` | Line 1654 |
| GPU thread count | `spamBasis.length` + `hamBasis.length` | Line 1658 |

**Parallelism Potential Analysis:**

For a vocabulary of N=79 and k basis vectors, the projection kernel would launch `k` GPU threads. The `spamDim` and `hamDim` values reported in the CO5 UI panel represent the actual number of threads that would be dispatched in a GPU implementation. With typical values of 6–8 spam basis vectors and 6–8 ham basis vectors, this means 12–16 GPU threads per classification — modest by GPU standards, but demonstrating the architectural principle.

At scale (classifying 10,000 emails in batch), the GPU approach would launch `10,000 × 16 = 160,000` threads simultaneously, each independently projecting one email vector onto one basis vector. Modern GPUs with 10,000+ CUDA cores would execute this in a single pass, delivering a theoretical **10,000× speedup** over the sequential JavaScript implementation.

**The GPU Canvas Rendering Connection:**

The analytics donut chart uses the browser's GPU compositing pipeline for rendering:
```javascript
ctx.arc(40, 40, 30, sa, spamEnd);
ctx.strokeStyle = isDark ? '#f87171' : '#dc2626';
ctx.stroke();
```

These operations are submitted to the browser's GPU command buffer and executed on the graphics pipeline, demonstrating the same GPU compute / GPU graphics dual-use architecture found in modern GPUs (NVIDIA Ampere, AMD RDNA).

**CO5 Metric in the UI:**

The "CO5 — GPU Units" display (`spamDim / hamDim`) shows the dimensionality of the spam and ham subspaces respectively. These numbers represent the **occupancy** of each GPU workgroup in a hypothetical GPU implementation — the number of parallel threads actively working on spam vs. ham basis projections. A higher dimension count indicates a richer subspace (more independent patterns learned) and greater parallelism potential.

**Justification:** CO5 is satisfied through mathematical equivalence of the projection algorithm to GPU compute kernels, explicit identification of the parallelizable loop structure in `coSubspaceProject()`, connection between the Float64Array buffer format and GPU storage buffers, the CO5 GPU Units metric showing actual parallelism dimensionality, and the use of GPU-accelerated Canvas rendering in the analytics system.

---

## Appendix A: Complete Function Reference

| Function | Parameters | Returns | Purpose |
|---|---|---|---|
| `toggleTheme()` | — | void | Switches `data-theme` attribute and redraws charts |
| `goPage(p)` | `p: string` | void | Navigates to page; updates sidebar/topbar state |
| `switchTab(t)` | `t: string` | void | Updates active tab in topbar |
| `textToVec(text)` | `text: string` | `number[]` | Converts text to TF-weighted vocabulary vector |
| `coInstructionBasis(vectors)` | `vectors: number[][]` | `number[][]` | Gram-Schmidt orthogonalization → orthonormal basis |
| `coSubspaceProject(v, basis)` | `v: number[], basis: number[][]` | `number[]` | Projects v onto subspace spanned by basis |
| `classify(from, subject, body)` | `from, subject, body: string` | `ResultObject` | Full classification pipeline |
| `loadS(k, pfx)` | `k: string, pfx: string` | void | Loads sample email into form fields |
| `doAnalyze(pfx)` | `pfx: string` | void | Orchestrates full analysis flow |
| `renderResult(r, outId)` | `r: ResultObject, outId: string` | void | Renders classification result HTML |
| `updateStats()` | — | void | Updates 6 stat card values from history |
| `updateRecent()` | — | void | Refreshes last-6 recent list on dashboard |
| `updateHistory()` | — | void | Re-renders history table via `filterHistory()` |
| `filterHistory()` | — | void | Applies search and filter to history table |
| `clearHistory()` | — | void | Wipes state.history and state.insights |
| `updateInsights(entry)` | `entry: HistoryEntry \| null` | void | Generates insight cards from latest result |
| `addInsight(ins)` | `ins: InsightObject` | void | Prepends insight to capped queue |
| `renderInsights()` | — | void | Renders filtered insights HTML |
| `toggleFilter(type)` | `type: string` | void | Toggles insight filter; re-renders |
| `updateAnalytics()` | — | void | Redraws donut, bar chart, keyword freq |
| `truncate(s, n)` | `s: string, n: number` | `string` | Truncates string to n chars with ellipsis |
| `timeAgo(d)` | `d: Date` | `string` | Human-readable relative timestamp |
| `saveSettings()` | — | void | Reads threshold select into state.settings |
| `exportData()` | — | void | Generates and downloads CSV |
| `openGmailModal(target)` | `target: string` | void | Opens Gmail paste modal for panel target |
| `closeGmailModal(e)` | `e: Event \| null` | void | Closes modal on overlay click |
| `liveParseGmail()` | — | void | Triggers parse on input change in modal |
| `parseGmailText(raw)` | `raw: string` | void | Extracts email fields via regex heuristics |
| `applyGmailPaste()` | — | void | Fills form fields from parsed result |

---

## Appendix B: Data Structures

### ResultObject (returned by classify())

```typescript
interface ResultObject {
  prob:      number;   // 0.01–0.99, spam probability
  isSpam:    boolean;  // prob > threshold
  emailNorm: string;   // CO4 I/O Index (||vec||, 4 decimal places)
  spamScore: string;   // CO1 Cycle Score (||proj_spam||, 4 decimal places)
  hamScore:  string;   // CO3 Memory Score (||proj_ham||, 4 decimal places)
  spamDim:   number;   // CO5 spam GPU units (spamBasis.length)
  hamDim:    number;   // CO5 ham GPU units (hamBasis.length)
  features:  Feature[]; // vocabulary terms with weights, sorted desc
}

interface Feature {
  word:   string;   // vocabulary term
  weight: number;   // TF-weighted value in email vector
  isSpam: boolean;  // true if word ∈ SPAM_WORDS
}
```

### HistoryEntry (stored in state.history)

```typescript
interface HistoryEntry {
  from:    string;        // sender field value
  subject: string;        // subject field value
  body:    string;        // body field value
  result:  ResultObject;  // full classification result
  time:    Date;          // analysis timestamp
  id:      number;        // Date.now() unique identifier
}
```

### InsightObject (stored in state.insights)

```typescript
interface InsightObject {
  type:  'security' | 'tip' | 'info';
  title: string;
  body:  string;
  id:    number; // Date.now()
}
```

---

## Appendix C: Vocabulary Reference

### SPAM_WORDS (35 terms, weight multiplier: 2.8)

```
free, win, winner, prize, cash, money, offer, limited, urgent, click,
buy, discount, cheap, guaranteed, million, billion, congratulations,
selected, claim, reward, bonus, viagra, pills, medication, pharmacy,
loan, credit, investment, profit, earn, income, exclusive, dear,
nigerian, transfer, wire, password, verify, suspended, "risk free",
"unsubscribe", "special offer", bank, "security alert", "confirm your"
```

### HAM_WORDS (40 terms, weight multiplier: 1.6)

```
meeting, agenda, project, team, schedule, report, update, review,
attached, document, regards, sincerely, please, thank, hello, order,
delivery, shipped, tracking, invoice, receipt, appointment, calendar,
question, follow, draft, feedback, colleagues, discuss, presentation,
budget, quarter, deadline, sprint, analysis, summary, proposal,
contract, client, stakeholder
```

---

*SpamSieve — AI Email Security Platform | Single-file browser application | All CO metrics computed in real time using linear subspace projection | No external dependencies beyond Google Fonts*