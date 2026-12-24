---
name: tech-writing
description: >-
  Write, revise, review, or illustrate technical articles, blog posts, algorithm
  tutorials, and engineering deep-dives using strict forward-only dependency,
  plain human language, formal LaTeX math modeling, minimalist full-step
  diagrams, and a mandatory Don't Repeat Yourself (DRY) pass. Use whenever
  drafting, rewriting, polishing, or auditing a technical article or tutorial.
user-invocable: true
origin: learn
---

# Technical Writing Guidelines

Apply these rules whenever drafting, revising, illustrating, or reviewing a technical article, blog post, or algorithm tutorial.

## 1. Reader Context & Public Hygiene

- **Zero drafting baggage**: Write for a standalone reader with no conversation history. Never leave meta-commentary from the drafting process (e.g., comparing against an earlier roadmap, explaining why an earlier draft changed).
- **Scrub internal production details**: When using a real business scenario to motivate an algorithm or architecture in a public post, abstract it into a general engineering problem. Remove internal product/company names, database/collection identifiers, production vector dimensions, and internal sampling constants unless writing an explicitly internal document.

## 2. Opening Flow & Forward-Only Dependency

Open in four natural beats, in this exact order:

1. **Context & goal**: What the task is, why teams need it, and what a good outcome looks like.
2. **Core difficulty**: What makes the real data distribution or system constraint hard.
3. **Why standard baselines fail**: Concrete reasons obvious choices (e.g., fixed-$K$ K-Means, single-JSON embedding) break down here.
4. **Chosen approach & plain transition**: Name the chosen method and transition calmly (e.g., "下面从图论基本概念出发，逐步拆解……"). Never write self-promotional blurbs ("这篇文章不需要任何前置知识，带你从头拆到尾").

Enforce **strict forward-only information dependency** (`只在后文引用前文，绝不在前文预支后文`):

- Never reference a later chapter's concept, operation, or parameter before introducing it (e.g., when defining self-loops in a graph basics section, define self-loops and degree accounting only; do not foreshadow "later aggregation steps will use this").
- Motivate the problem first, then introduce the mechanism or parameter (e.g., explain background cosine-similarity noise before introducing cutoff threshold $\tau$; explain raw record fields and failure modes of single-vector JSON before introducing dual-vector splitting).

## 3. Titles & Section Headings

- **Article title**: Direct, calm, and timeless (e.g., `从图论基础到 Leiden 算法`). Avoid dated thesis templates (`……原理：以……为例`) and clickbait.
- **Section headings**: Name the *topic or question the reader can already understand at that point* in plain words (`图论基本概念`, `如何计算两条故障的相似度`, `过滤背景噪音`).
- **No spoilers or coined jargon in headings**: Never put unintroduced parameters, conclusions, or cute metaphors into headings (avoid `图论的六个最小零件`, `表象信息与事后排查结论为什么要拆开表示`, `过滤背景噪音：最低连边阈值 τ`).

## 4. Voice, Diction & Sentence Mechanics

- **Plain human language (`说人话，不讲工程黑话`)**: Do not invent cute metaphors or corporate/engineering buzzwords (`人头税`, `最小零件`, `组合拳`, `心智负担`).
- **Steady, consistent register**: Maintain one calm, clear written voice throughout. Do not drop sudden colloquialisms (`老毛病`) into analytical prose, and avoid awkward modifiers (`更稳妥的做法` → use `更合理的做法`).
- **Cut hyperbolic adjectives**: Delete `非常棘手`, `极其严重`, `完美解决`. State plain facts (`会遇到几个问题`) and let equations or data show the magnitude.
- **Explicit subjects**: Make sentence subjects explicit across paragraph transitions (`故障归类的难点，在于……`, not a dangling `难处在于，……`).
- **No emojis** unless explicitly requested.

## 5. Mathematical Modeling & Concrete Counterexamples

- **Define symbols first, then use formal LaTeX**: Define mathematical objects upfront ($G = (V, E)$, weighted degree $k_u$, why total undirected degree is $2m = \sum_{u \in V} k_u$ because each edge has two endpoints, cross-cluster weight $e_{AB}$), and write formulas in proper LaTeX (`$...$` / `$$...$$`).
- **No pseudo-formula code boxes**: Never put word equations (`ΔQ = 实际连线权重 - 期望基准值` or `及格线 = 6 × (6 ÷ 20)`) inside `<pre><code>` blocks or SVG rectangles as a substitute for mathematical notation.
- **Prove counterintuitive claims with minimal numerical examples**: Whenever a behavior is non-obvious (e.g., modularity's resolution limit when $2m$ grows from $20$ to $20000$, why one bottom-up aggregation pass is non-idempotent, why single-node local move gets trapped at $\Delta Q < 0$), walk through a small concrete graph with exact numbers.

## 6. Figures, Flowcharts & Interactive Steppers

- **Place figures inline at the point of need**: Add a simple domain-free diagram for foundational definitions, a topology sketch before numerical counterexamples, and place each algorithm's `Mermaid` flowchart right after introducing its loop (never dump flowcharts at the end of the post; place multiple flowcharts sequentially rather than side by side).
- **Pair flowcharts with full step-by-step execution traces**: High-level flowcharts alone are too abstract to teach algorithm mechanics. Pair them with complete step-by-step traces covering initialization, every node move, diamond Yes/No check, loop back-edge, aggregation level, and termination. **Never** collapse a 12-step execution into 3–4 "core steps" in the name of simplicity.
- **Minimalist visual shell, complete analytical detail**:
  - Strip dashboard chrome: match the host blog's native typography and simple two-theme palette; avoid multi-row tab bars, nested card boxes, decorative badges, or flashy colors.
  - Lock interactive frame height across all steps so Prev/Next controls never shift under the cursor.
  - Keep key data persistently readable (e.g., always show edge weights across all threshold slider values; provide click-to-zoom vector lightbox for dense flowcharts and SVGs).
  - **Match layout direction to column width**: In narrow prose columns (`~38–42rem`), stack wide comparison panels **vertically (top/bottom)** at 1:1 readable font size rather than cramming them into left/right columns.

## 7. Mandatory Final DRY Pass (Don't Repeat Yourself)

Before finishing a draft, audit text, equations, and figures to eliminate repetition:

- **One distinct job per slot**:
  - *Static SVG*: topology and parameter labels only — do not print equations inside SVG boxes when display LaTeX right below already derives them.
  - *Prose vs. figure*: state the general rule in prose without reciting every number already printed inside the adjacent figure; keep `<figcaption>` to one concise descriptive sentence.
  - *Mermaid nodes*: crisp single-clause control-flow actions, not multi-sentence paragraphs copied from prose.
  - *Interactive stepper*: top bar = live state variables only (`level`, `Queue`, `group count`); bottom bar = step counter + action (`04 / 12 · ...`); `<figcaption>` = causal insight without repeating `(04/12)`; canvas interior = structural labels only, no stage-announcement banners.
- **Deduplicate shared steps across consecutive algorithms**: When tracing an improved algorithm on the same example graph, do not re-copy identical arithmetic from the baseline trace; reference it briefly and focus captions on what changed (e.g., queue push/pop selectivity).
- **End cleanly**: Stop once the final substantive point is made. Do not append a summary flowchart or closing recap that merely repeats the article's headings.

## 8. Pre-Delivery Checklist

1. Does the opening explain *why* the task matters before stating what makes it hard and why simple baselines fail?
2. Are there zero forward references to concepts/parameters introduced in later sections, and zero spoilers in headings?
3. Are there zero buzzwords, hyperbolic adjectives, dangling subjectless transitions, drafting leftovers, or leaked internal production details?
4. Are all mathematical formulas formally defined and rendered in LaTeX (zero raw `$` or `.katex-error`), with concrete numbers for counterintuitive steps?
5. Do comparison diagrams stack vertically in narrow columns, keep uniform height across interactive steps, and show all algorithmic steps rather than abridged "core steps"?
6. Does every equation, state label, and numerical derivation appear once in its rightful place (DRY), with a clean ending?
