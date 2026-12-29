# paper-citation-tracer

[中文](README.md) · **English**

**A citation-tracing tool for academic writing: feed it a quote, and it locates the exact sentence in the source PDF and highlights it — so you can verify "does this quote actually come from this paper?"**

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Python](https://img.shields.io/badge/python-3.9%2B-blue.svg)
![PyMuPDF](https://img.shields.io/badge/PyMuPDF-%3E%3D1.24-green.svg)

![before/after preview](examples/preview.png)

## Why

When you use AI agents to help write a paper, it's hard to be sure the citations they insert are real, relevant, or even placed correctly. Hallucinated or misattributed citations are common, and checking every one by hand is slow — manually digging through a PDF to find the paragraph a quote came from is even worse. paper-citation-tracer was built to close exactly that gap.

## Classic Workflow

1. **A passage of your draft with citations in it** — typically something an AI just wrote or polished for you. Any language works;
2. **The referenced PDF** — the actual paper being cited;
3. Call this skill — it extracts distinctive short phrases from your quote, locates the matching passage anywhere in the PDF, and highlights it.

The skill then seriously checks whether each citation is faithful and appropriate, and reports its judgment for you to act on.

The core capability in one sentence: **find where a piece of text originally appears in any PDF, and highlight it.** Verifying AI-generated citations is the most common use case, but it works just as well when you're writing a literature review by hand and want to confirm which paragraph of which paper a sentence actually comes from.

## Prompt Template

In WorkBuddy or any other agent, send the following prompt together with the PDF:

```text
Please verify whether the citations the AI inserted in the passage below are legitimate.

Passage (from my paper draft):
"After 2000 there was an increase in the number and variety of card decks
produced … The best known example is Methods [30] …"

Cited paper (PDF): Methods.pdf
Locate the original passage in the PDF, highlight it, and then tell me,
item by item: does each citation match the source, and has anything been
distorted in paraphrasing?
```

The agent will handle the rest: extract distinctive phrases from the quote → locate and highlight them in the PDF → report the matching page for each citation. **Verifying multiple citations in one pass is supported, but avoid trying to verify an entire section at once.**

---

## Install

```bash
pip install pymupdf
```

## CLI Quick Start

```bash
# Basic usage: pass distinctive phrases with repeatable -q flags
python highlight_citations.py paper.pdf \
    -q "holistic in nature and involves" \
    -q "cognitive, affective, emotional, social and physical"

# Limit the page range, cap highlights per phrase, verify after saving
python highlight_citations.py paper.pdf \
    -q "a customer's internal and subjective response" \
    --pages 1-8 --max-n 2 --verify

# Report matches only, without writing any file (dry run)
python highlight_citations.py paper.pdf --quotes-file quotes.txt --dry-run
```

| Option | Default | Description |
|---|---|---|
| `-q / --quote` | — | Distinctive phrase, repeatable; aim for a unique 8–25 character phrase |
| `--quotes-file` | — | Text file with one phrase per line (`#` lines are comments) |
| `-o / --output` | `*_highlighted.pdf` | Output path (**the original PDF is never overwritten**) |
| `--pages` | `all` | Page range, e.g. `1-8`, `3-`, `-5` |
| `--max-n` | `3` | Max highlights per phrase (prevents a page turning all yellow) |
| `--color` | `yellow` | `yellow/green/blue/red` or `r,g,b` (0–1) |
| `--opacity` | `0.5` | Highlight opacity 0–1; keep below 1.0, or some viewers may render the highlight over the text |
| `--keep-references` | off | By default, scanning stops at References/Bibliography |
| `--dry-run` | off | Report matches only, without writing a file |
| `--verify` | off | After saving, print the text under every highlight for manual checking |

> **How to pick phrases?** Use distinctive "verb + object + qualifier" phrases, without punctuation or years, and avoid common words that appear 30+ times in the paper. Give 2–3 different phrases per concept for redundant matching.
> See `--help` for the full option list.

## Use as an Agent Skill

[`SKILL.md`](SKILL.md) at the repo root is a complete agent skill (in the WorkBuddy / Claude Code agent-skill format): drop the whole folder into your skills directory, and the agent can run the full pipeline — read the quote → pick keywords → highlight → verify — while you write your literature review, including judgment-heavy situations such as "the first citation doesn't match its classic source."

In **WorkBuddy**: `Install Skill → Import from folder`, or simply copy this directory to `~/.workbuddy/skills/`.

## Repository Layout

```
paper-citation-tracer/
├── SKILL.md                  # agent skill definition (workflow + known pitfalls, core doc)
├── highlight_citations.py    # standalone CLI (usable without an agent environment)
├── requirements.txt
├── LICENSE                   # MIT
└── examples/
    ├── make_demo.py          # generates a sample PDF containing the three traps
    ├── make_preview.py       # generates the README before/after image
    ├── sample_paper.pdf      # sample input
    └── sample_paper_highlighted.pdf  # sample output
```

## Known Pitfalls

The full battle-tested checklist (scanned/OCR'd documents, `max_n` blowups, xref warnings, "the first citation doesn't match its classic source") lives in the [Known Pitfalls section of SKILL.md](SKILL.md#已知陷阱).

## License

[MIT](LICENSE)
