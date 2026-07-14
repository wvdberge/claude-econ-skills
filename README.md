# claude-econ-skills

Claude Code skills for economics research — literature search, BibTeX generation, and missing reference resolution.

## Skills

**`/literature-search`** — Systematic literature search for applied micro / labor economics. Maps the frontier across five clusters (direct evidence, mechanisms, methods, surveys, country context), identifies white space, and produces a structured literature map.

**`/literature-bibtex`** — Turns a literature map or paper list into a Zotero-importable `.bib` file with verified DOIs. Handles NBER and arXiv preprints; never fabricates DOIs.

**`/find-references`** — Resolves undefined `\cite{}` keys in a LaTeX project. Searches CrossRef → Semantic Scholar → IDEAS/web and flags genuine ambiguity rather than guessing.

A `journal_rankings.csv` (top-100 economics journals by quality) is included. Copy it somewhere convenient and add its path to your `CLAUDE.md`.

## Installation

Copy the skill folders into your Claude Code skills directory:

```bash
cp -r literature-search literature-bibtex find-references ~/.claude/skills/
```

The skills then appear as `/literature-search`, `/literature-bibtex`, and `/find-references` in Claude Code.

### Optional configuration in your CLAUDE.md

```
user email: you@university.edu          # used for CrossRef polite pool
journal rankings: ~/path/to/journal_rankings.csv
```

## Notes

- These skills are designed for applied microeconomics and labor economics. They work well for me, but YMMV. They could work for other fields but prompts and examples are biased toward the applied micro context.
- Use at your own risk. The DOI verification steps are explicit about what they check, but errors are possible — always verify citations before submitting.
- Tested with Claude Sonnet 4.6 and Claude Opus 4.

## Feedback and suggestions

Open an issue or reach out via [GitHub](https://github.com/wvdberge/claude-econ-skills).
