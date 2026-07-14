---
name: find-references
description: Find missing BibTeX references by cite key. Extracts undefined keys from a LaTeX project, searches CrossRef then Semantic Scholar then IDEAS/web, uses project context to disambiguate, and returns DOIs or BibTeX entries ready for Zotero import.
---

# Skill: find-references

## Purpose

Resolve undefined cite keys in a LaTeX project. For each missing key, search three tiers (CrossRef → Semantic Scholar → web), use the citation context sentence and project background to pick the most plausible paper, and return a DOI or BibTeX entry. Flag genuine ambiguity rather than guessing.

## Trigger

Invoked when you have undefined citations in a LaTeX project and want to find the real references.

---

## INPUTS

Ask for these if not provided:

```
PAPER_DIR=      # path to folder with .tex and .bib files, e.g. "paper/"
YOUR_EMAIL=     # your email address for CrossRef's polite pool.
                # Can also be set in CLAUDE.md as a persistent config value.
```

Project context (field, topic, key mechanisms) is read from CLAUDE.md in the working directory. If not available, ask for a 2–3 sentence description.

---

## STEP 1 — Find missing keys

**Option A — diff tex against bib (preferred):**

```bash
# Extract all cite keys from .tex files
grep -ohP '\\\\cite[pt*]?\\{[^}]+\\}' PAPER_DIR/*.tex \
  | grep -oP '\\{[^}]+\\}' \
  | tr -d '{}' \
  | tr ',' '\n' \
  | sed 's/^ *//' \
  | sort -u > /tmp/tex_keys.txt

# Extract all keys defined in .bib
grep -oP '(?<=@\w{1,20}\{)[^,]+' PAPER_DIR/*.bib \
  | sed 's/^ *//' \
  | sort -u > /tmp/bib_keys.txt

# Missing = in tex but not in bib
comm -23 /tmp/tex_keys.txt /tmp/bib_keys.txt
```

**Option B — LaTeX log (fallback if .log exists):**

```bash
grep "Citation .* undefined" PAPER_DIR/*.log \
  | grep -oP "Citation \`[^']+'" \
  | grep -oP "[^\`']+" \
  | sort -u
```

If the key list is empty, report "no missing keys found" and stop.

---

## STEP 2 — Get citation context

For each missing key, retrieve the sentence(s) in which it appears — this is the primary disambiguation signal.

```bash
grep -n -P "\\\\cite[pt*]?\\{[^}]*KEYNAME[^}]*\\}" PAPER_DIR/*.tex
```

Extract the surrounding 1–2 sentences of prose. If the key appears in multiple places, use the most informative context sentence (prefer body text over introduction boilerplate).

---

## STEP 3 — Parse the key

For each key, extract:
- **Authors**: split on CamelCase word boundaries before the year; strip "EtAl" suffix
- **Year**: the 4-digit number at the end of the key
- **Title word** (optional): any trailing token after author names that is not a year

| Key | Authors | Year | Title word |
|-----|---------|------|-----------|
| `Card1994` | [Card] | 1994 | — |
| `CardKrueger1994` | [Card, Krueger] | 1994 | — |
| `AutorDornHanson2013` | [Autor, Dorn, Hanson] | 2013 | — |
| `AutorDornHansonEtAl2013` | [Autor, Dorn, Hanson] | 2013 | — |
| `Autor2003Skills` | [Autor] | 2003 | Skills |

If the parse is ambiguous, try both splits (e.g. `BoundJohnson1992` could be [Bound, Johnson] or [BoundJohnson]).

---

## STEP 4 — Three-tier search cascade

Run tiers in order. Stop at the first tier that returns a confident match (exact year + first-author match with plausible title given context).

### Tier 1: CrossRef

Use WebFetch:

```
https://api.crossref.org/works?query.author={first_author}&query.bibliographic={year}&rows=5&mailto={YOUR_EMAIL}
```

Include `mailto` in every CrossRef request (polite pool). Parse JSON response: check `published.date-parts[0][0]` for year and `author[0].family` for first author.

If a title word is in the key, check whether it appears in the returned title (fuzzy match).

### Tier 2: Semantic Scholar

Use WebFetch:

```
https://api.semanticscholar.org/graph/v1/paper/search?query={first_author}+{year}&fields=title,authors,year,externalIds,venue&limit=5
```

Useful for working papers and papers whose DOIs are not in CrossRef. Check `externalIds.DOI` if present.

### Tier 3: Web search fallback

Use WebSearch:

1. `"{first_author}" {year} site:ideas.repec.org`
2. If no result: `{authors} {year} {title_word_if_any} economics`

Use for NBER/IZA/CEPR working papers. Parse page for DOI, handle, or BibTeX link from IDEAS if found.

---

## STEP 5 — Disambiguate with project context

For each key with multiple candidates, pick the most plausible paper using:

1. **Year must match exactly** — hard filter
2. **First-author last name must match** — hard filter (fuzzy: "Autor" = "Autor D." = "David Autor")
3. **Citation context sentence** — what is the cited paper being used to support?
4. **Project context** — read from CLAUDE.md in the working directory (field, research topics, preferred journals). If CLAUDE.md is not present, ask for a brief description before searching.

**Flag as ambiguous** (do not guess) if two candidates survive all filters and the context does not resolve them. Present both options and ask the user to choose.

---

## STEP 6 — Output

Report one block per key:

**Found:**
```
KEY: AutorDornHanson2013
STATUS: ✓ Found
TITLE: The China Syndrome: Local Labor Market Effects of Import Competition in the United States
AUTHORS: David H. Autor, David Dorn, Gordon H. Hanson
YEAR: 2013
JOURNAL: American Economic Review
DOI: 10.1257/aer.103.6.2121
```

**Ambiguous:**
```
KEY: Autor2003
STATUS: ⚠ Ambiguous — 2 candidates
OPTION A: "The Skill Content of Recent Technological Change" (QJE 2003, Autor, Levy, Murnane) — DOI: 10.1162/003355303322552801
OPTION B: "Outsourcing at Will" (JLE 2003, Autor) — DOI: 10.1086/374180
CONTEXT: "...routine task intensity as defined by [Autor2003]..."
LIKELY: Option A (RTI context matches the Levy-Murnane task framework paper)
→ Please confirm.
```

**Not found:**
```
KEY: Smith2019
STATUS: ✗ Not found after three tiers
SEARCHED: CrossRef, Semantic Scholar, IDEAS web search
NEXT STEP: Search manually at https://ideas.repec.org/search.html?q=Smith+2019
```

After all keys are resolved, print a summary line: `X found, Y ambiguous (awaiting confirmation), Z not found.`

---

## STEP 7 — Zotero import (optional)

Offer to collect all confirmed DOIs into a list you can paste into Zotero's **Add by Identifier** dialog (File → Import → DOI list, or use the magic wand icon).

---

## Rules

- Never invent a reference. If not found after three tiers, report as not found.
- Never claim a match on author alone — year must also match exactly.
- Always include `mailto={YOUR_EMAIL}` in CrossRef requests.
- Fetch at most 5 results per API call — do not paginate.
- If the key list is long (>15), process in batches and report progress.
- BibTeX entry is acceptable output only when no DOI is available anywhere (e.g., pure working paper with no journal version and no DOI handle). In that case, construct BibTeX from the metadata retrieved.
