---
name: literature-search
description: Conduct a systematic literature search on a topic in Applied Microeconomics or Labor Economics. Maps the frontier, identifies key papers and methods, and flags white space for new research.
---

# Skill: Literature Search

## When to use
Use this skill when you want to **map the existing literature** on a topic, question, or mechanism. Good for:
- Starting a new project and needing to know what's already done
- Writing a related literature section for a paper
- Preparing for a seminar, referee report, or teaching
- Exploring whether a research idea is novel before investing in it

---

## INPUTS — Fill these in if not already provided

```
TOPIC=                  # e.g. "effects of automation on health outcomes"
FIELD=                  # e.g. "labor economics" / "health economics" / "public economics"
COUNTRY_CONTEXT=        # e.g. "Netherlands" / "Europe" / "cross-country" / "any"
PURPOSE=                # e.g. "related literature for paper" / "assess novelty of idea" / "seminar prep"

CORE_QUESTION=
"""
[1–3 sentences. What is the specific causal or empirical question you want to map?
Be as precise as possible — not "automation and workers" but "effect of robot adoption on
long-run health outcomes of displaced manufacturing workers".]
"""

MECHANISMS_OF_INTEREST=
"""
[Optional. List 2–5 specific mechanisms or channels you want covered.
Example: income loss channel, job stress channel, occupational re-entry, mortality]
"""

IDENTIFICATION_METHODS=
"""
[Optional. List methods you're particularly interested in.
Example: DiD, RDD, IV/shift-share, event study, synthetic control]
"""

COUNTRY_SPECIFIC_SOURCES=
"""
[Optional. Country-specific databases, policy institutes, or journals.
Examples for NL: CBS Statistische Trends, SCP rapporten, WRR publicaties, MEV, ESB
Examples for US: Census Bureau, BLS, NBER Digest, EPI]
"""

OUTPUT_PATH=            # e.g. "research/MyProject/literature_map.md"
                        # Leave blank to just display in chat.
```

---

## EXECUTION

### Step 1: Define the search perimeter

Before searching, briefly articulate:
- The **core causal question** (what causes what, for whom)
- The **adjacent questions** that are relevant but not central
- What would count as a **close match** vs. a **loose relative**

This prevents the search from drifting. Flag it if the topic seems too broad.

---

### Step 2: Search across clusters in parallel

Search Google Scholar, NBER, IZA, SSRN, and RePEC (and [COUNTRY_SPECIFIC_SOURCES] if provided). Run searches across all clusters simultaneously.

For each paper found, note: **authors, year, outlet, main finding, identification strategy, data, one-line relevance note.**

**Cluster A — Direct evidence**
Papers that directly estimate the causal effect of interest. Most important cluster. Flag with **[DIRECT]**.

**Cluster B — Related mechanisms**
Papers on adjacent channels or outcomes that inform the mechanism. Useful for constructing the argument.

**Cluster C — Methodological anchors**
Papers that establish or refine the identification strategy most relevant here (DiD, RDD, IV, etc.). Note key assumptions and how they're validated.

**Cluster D — Survey and meta-analytic evidence**
Reviews, meta-analyses, or handbook chapters that give a bird's-eye view of the literature. Useful for framing and calibrating effect sizes.

**Cluster E — Country/sector context**
Evidence from [COUNTRY_CONTEXT]. Includes national policy reports, administrative statistics, institutional documentation. Note: even descriptive papers here are useful for background.

---

### Step 3: Map the frontier

Based on the search, answer:

1. **What is the state of causal identification?**
   - Is there clean causal evidence, or mostly correlational?
   - Which identification strategies have been used, and how credible are they?

2. **What is the consensus (if any)?**
   - Where do papers agree on direction and magnitude?
   - Where is there genuine disagreement, and why?

3. **What is well-studied vs. understudied?**

Present as a table:

| Dimension | State of evidence | Notes |
|---|---|---|
| [Outcome / mechanism] | Strong causal ID / Suggestive / Descriptive only / Gap | Key paper(s) |

---

### Step 4: Flag white space

Identify 2–4 specific gaps where:
- The question is unanswered or only partially answered
- The evidence is correlational where causal identification is feasible
- Existing evidence is from a context that doesn't generalize (wrong country, period, sector)
- A new dataset or setting could shift the frontier

For each gap: **what's missing, why it matters, what kind of variation or data would fill it.**

---

### Step 5: Compile the literature map

Structure the output as follows:

```
# Literature Map: [TOPIC]

## Search perimeter
[Core question, adjacent questions, what counts as a close match]

## Key papers by cluster
### Cluster A — Direct evidence
...
### Cluster B — Related mechanisms
...
[etc.]

## State of the frontier
[Prose summary + table]

## White space
[Gaps with brief explanations]

## Full bibliography
[Economics working paper format. English sources first, then country-specific.]
```

If OUTPUT_PATH is set, save to that file. Otherwise display in chat.

---

## Notes for execution

- Prioritize top economics journals (AER, QJE, JPE, REStat, JEEA, Labour Economics, JHE, JOLE, ILR Review) and strong working papers (NBER, IZA, SSRN, CESifo).
- A `journal_rankings.csv` with the top-100 economics journals is bundled in this repo (lower rank = higher quality). Copy it anywhere convenient and add its path to your CLAUDE.md (e.g. `journal rankings: ~/reference/journal_rankings.csv`). When that path is set, use it to weight papers by outlet quality.
- Flag papers that are especially close to the core question with **[CLOSE MATCH]**.
- Flag papers that use a particularly credible or innovative identification strategy with **[CLEAN ID]**.
- Do not report papers you cannot verify exist — if a search returns a plausible-sounding paper you cannot confirm, say so rather than hallucinating a citation.
