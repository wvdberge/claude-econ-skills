---
name: literature-bibtex
description: Follow-up to /literature-search. Turns a set of identified papers (a literature map, a research note, or a pasted list) into a Zotero-importable BibTeX file, resolving a verified DOI for every entry where one exists — including NBER (10.3386/w*) and arXiv (10.48550/arXiv.*) preprints. Never fabricates DOIs; falls back to a stable URL only when no source yields one.
---

# Skill: literature-bibtex

## Purpose

Take the papers surfaced by a literature search (or any list you hand over) and
produce a clean `.bib` file ready to import into Zotero, with a **verified DOI on as
many entries as possible**. The hard part this skill exists to get right: DOIs for
working papers. NBER and arXiv both mint DOIs in a deterministic form, and journal
articles almost always have one in CrossRef — so "no DOI" should be rare and always
justified, never the default.

This is the natural second step after `/literature-search`: that skill maps the
frontier and lists papers; this one makes them citable.

## Trigger

Invoked when you have a set of papers (from `/literature-search`, a notes file, or
pasted text) and want a Zotero-importable `.bib` with DOIs maximized.

## Relationship to other skills

- **`/literature-search`** produces the input (the literature map). This skill consumes it.
- **`/find-references`** solves the *inverse* problem — resolving undefined `\cite{}`
  keys in a `.tex` project. Its three-tier search cascade (CrossRef → Semantic Scholar
  → web/IDEAS) is the same engine used here; reuse that logic rather than reinventing it.
  Use `find-references` when starting from cite keys in a draft; use this skill when
  starting from a list of papers you already have full metadata for.

---

## INPUTS

Ask for whichever is not obvious:

```
SOURCE=         # path to the literature map / note, OR "pasted" if the list is in chat.
                # Default: the most recent literature map in the project folder.
OUTPUT_PATH=    # where to write the .bib. Default: same folder and basename as SOURCE,
                # with a .bib extension (e.g. research/my-project/literature.bib).
YOUR_EMAIL=     # your email address for CrossRef's polite pool (required for Step 3).
                # Can also be set in CLAUDE.md as a persistent config value.
```

Field/topic context is read from CLAUDE.md in the working directory — used only to
disambiguate when a search returns multiple plausible matches.

---

## STEP 1 — Extract the paper list

From SOURCE, pull every distinct reference: **authors, year, title, venue** (and any
arXiv/NBER/SSRN id already present). A `/literature-search` map usually has a "Full
bibliography" block — parse that. If working from a prose note, scan for citations.
De-duplicate. Present the count and ask to confirm the list before resolving
DOIs if it is long (>20) or if any entry is ambiguous.

---

## STEP 2 — Classify each entry by publication type

The DOI route depends on type. Classify before searching:

| Type | DOI source | Form |
|---|---|---|
| Journal article (published) | CrossRef | publisher-specific, e.g. `10.1257/aer...`, `10.1093/restud/...` |
| NBER working paper | deterministic from WP number | `10.3386/w{NNNNN}` |
| arXiv preprint | deterministic from arXiv id | `10.48550/arXiv.{YYMM.NNNNN}` |
| IZA / CESifo / SSRN / other WP | CrossRef or Semantic Scholar | varies; many have no DOI |
| Book / chapter | CrossRef | publisher DOI |

**Rule of precedence:** if a paper has *both* a published journal version and a
preprint, use the **journal DOI**. Record the preprint id in a `note` only if useful.
Check whether a WP was later published before settling for the WP DOI (Semantic
Scholar and CrossRef both surface the journal version).

---

## STEP 3 — Resolve a DOI for every entry

Run per entry, stop at the first tier that gives a **verified** match.

### Tier 1 — CrossRef (journal articles, many WPs)
```
https://api.crossref.org/works?query.author={first_author}&query.bibliographic={year}+{title_words}&rows=5&mailto={YOUR_EMAIL}
```
Confirm `published.date-parts[0][0]` == year **and** `author[0].family` == first
author **and** the returned title matches. Take `DOI`. Always include `mailto`.
**Do not hand-construct or guess a journal DOI suffix** — that is how wrong DOIs get
in (e.g. old Wiley/Blackwell suffixes are not guessable). Look it up.

### Tier 2 — Deterministic preprint DOIs
- **NBER:** find the working-paper number (search `nber.org/papers/w...` or Semantic
  Scholar). Then DOI = `10.3386/w{NNNNN}`. Verify `https://doi.org/10.3386/w{NNNNN}`
  resolves to the right paper. (A *conference draft* or SI mimeo with no WP number
  has no NBER DOI — do not invent one.)
- **arXiv:** from the arXiv id `{YYMM.NNNNN}`, DOI = `10.48550/arXiv.{YYMM.NNNNN}`.
  Verify the id at `arxiv.org/abs/{id}`. All arXiv submissions carry this DOI.

### Tier 3 — Semantic Scholar (fills gaps for WPs)
```
https://api.semanticscholar.org/graph/v1/paper/search?query={first_author}+{year}+{title_words}&fields=title,authors,year,externalIds,venue&limit=5
```
Use `externalIds.DOI`, else `externalIds.ArXiv` (→ build the arXiv DOI), else
`externalIds` for an NBER handle.

### Tier 4 — Web fallback
`WebSearch` for the paper + "doi". Use to find an SSRN/IZA/CESifo DOI or confirm a
publisher landing page. Parse the DOI from the page.

If **no tier** yields a DOI, fall back to a **stable URL** (publisher page, JSTOR
stable link, NBER/arXiv/IZA landing page, or RePEc handle). Never leave an entry with
neither a DOI nor a URL.

---

## STEP 4 — Verify before writing

For every resolved DOI, confirm the metadata it points to matches (title, first
author, year). A near-title match is not a match — flag it instead. For deterministic
NBER/arXiv DOIs, confirm the landing page is the right paper, not just that the id is
well-formed. This verification step is the whole point of the skill; skipping it
reintroduces the guessing it exists to prevent.

---

## STEP 5 — Write the .bib

- **Entry type:** `@article` for journal articles; `@misc` (or `@techreport`) for
  working papers/preprints, with `howpublished`/`institution` and a `note` flagging
  WP status and any "check for published version".
- **Cite keys:** Better-BibTeX style — `{firstauthorlastname}{year}{firsttitleword}`,
  lowercase (e.g. `rambachan2023credible`). **Warn** that if Zotero BBT is
  set to auto-generate keys, it may overwrite these on import, so don't hard-cite the
  keys in `.tex` until you confirm what BBT assigns.
- **Fields:** include `doi` when verified; include `url` when no DOI (and optionally
  alongside a preprint DOI). For arXiv add `eprint`, `archivePrefix`, `primaryClass`.
- Escape LaTeX-special characters in names (e.g. `M{\o}en`, `D'Haultf{\oe}uille`).
- Add a header comment: source, date, and which entries are URL-only and why.

---

## STEP 6 — Report and offer next step

Print a one-line summary:
`N entries — M with verified DOI, K URL-only ({reason per entry})`.

List explicitly any entry that is URL-only and why (no DOI exists / conference draft /
DOI suffix unverifiable). Offer to also emit a **plain DOI list** you can paste into
Zotero's *Add by Identifier* dialog.

---

## Rules

- **Never fabricate or guess a DOI.** Construct NBER/arXiv DOIs only from a *verified*
  identifier; resolve all others via CrossRef/Semantic Scholar/publisher and verify.
- **No DOI should be the exception, not the default.** If an entry ends up URL-only,
  state the reason — "no DOI exists" must be a finding, not a shrug.
- Prefer the published journal DOI over a preprint DOI; note when only a preprint exists.
- Always include `mailto={YOUR_EMAIL}` in CrossRef requests; fetch ≤5 results, no pagination.
- Don't translate non-English titles or names; keep institutional terms as-is.
- If the list is long (>20), resolve in batches and report progress.
