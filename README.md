# paper-citation-tracer

**中文** · [English](#english)

<a id="chinese"></a>

**给论文写作用的引文溯源工具：给一段引文，自动在 PDF 原文里定位对应句子并标黄——核验"这句引文到底出不出自这篇文献"。**
Trace any quote back to its exact source in the PDF — and highlight it.

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Python](https://img.shields.io/badge/python-3.9%2B-blue.svg)
![PyMuPDF](https://img.shields.io/badge/PyMuPDF-%3E%3D1.24-green.svg)

![before/after preview](examples/preview.png)

## 为什么需要它 / Why

当我们在借助 agent/AI 辅助写论文，找引用文献时，往往很难确定引用的文献是否合理，
引用的位置是否合理，甚至产生错误引用的情况，人工核验引用的合理性耗时长，
而自己搜索文献补充引用or定位引文的引用段落，又非常的传统且耗时，
为解决此问题，故而设计了 paper-citation-tracer。

## 经典用法 / Classic Workflow

1. **一段带引用的论文正文**——你刚让 AI 写完或润色的部分，中英文都行；
2. **对应的参考文献 PDF**——被引文献的原文文件；
3. 调用本 skill——它从引文中提取要害短语，在 PDF 全文中定位对应段落并标黄。

本 skill 将在各方面严肃核查引用的合理性与准确性，给出判断，供你抉择。

它的本质能力只有一句话：**在任意 PDF 里定位一段文字的原始出处并高亮**。
核验 AI 引用是它最常见的用途；手动写综述时想确认某句话到底出自哪篇文献的
哪一段，同样适用。

## 怎么用：复制这段提示词 / Prompt Template

在 WorkBuddy 等 agent 里，把下面这段话连同 PDF 一起发出去即可：

```text
请核验下面这段文字里 AI 插入的引用是否合理。

正文（引自我的论文草稿）：
"After 2000 there was an increase in the number and variety of card decks
produced … The best known example is Methods [30] …"

被引文献 PDF：Methods.pdf
请在 PDF 中定位被引内容的原文位置并高亮，然后逐条告诉我：
每条引用能不能对上原文、有没有转述走样。
```

agent 会自动完成：从引文中提取要害短语 → 在 PDF 全文定位标黄 → 逐条报告
命中页码。**支持一次核验多篇引用 但不建议一次进行章节级的全部核验**：


---

## 安装 / Install

```bash
pip install pymupdf
```

## 命令行使用 / CLI Quick Start

```bash
# 基本用法：可重复 -q 传入关键短语
python highlight_citations.py paper.pdf \
    -q "holistic in nature and involves" \
    -q "cognitive, affective, emotional, social and physical"

# 限定页码范围、限制每个短语最多标注次数、保存后验证
python highlight_citations.py paper.pdf \
    -q "a customer's internal and subjective response" \
    --pages 1-8 --max-n 2 --verify

# 只看会命中哪里，不写文件（dry run）
python highlight_citations.py paper.pdf --quotes-file quotes.txt --dry-run
```

| 参数 | 默认 | 说明 |
|---|---|---|
| `-q / --quote` | — | 关键短语，可重复；建议 8–25 字符的独特短语 |
| `--quotes-file` | — | 每行一个短语的文本文件（`#` 开头为注释） |
| `-o / --output` | `*_highlighted.pdf` | 输出路径（**永远不会覆盖原 PDF**） |
| `--pages` | `all` | 页码范围，如 `1-8`、`3-`、`-5` |
| `--max-n` | `3` | 每个短语最多标注次数（防止整页变黄） |
| `--color` | `yellow` | `yellow/green/blue/red` 或 `r,g,b`（0–1） |
| `--opacity` | `0.5` | 高亮不透明度 0–1；保持 <1.0，避免部分阅读器把高亮盖在文字上 |
| `--keep-references` | 关 | 默认扫到 References/Bibliography 就停 |
| `--dry-run` | 关 | 只报告命中位置，不写文件 |
| `--verify` | 关 | 保存后把每处高亮下的文本打印出来，人工核对 |

> **短语怎么选？** 用"动词 + 宾语 + 限定词"的独特短语，不要含标点/年份，
> 不要用全文出现 30+ 次的通用词。同一概念给 2–3 个不同短语做冗余匹配。
> See `--help` for the full option list.

## 作为 Agent Skill 使用 / Use as an Agent Skill

仓库根目录的 [`SKILL.md`](SKILL.md) 是一份完整的 agent skill（WorkBuddy /
Claude Code 等 agent-skill 格式）：把整个文件夹放进你的 skills 目录，agent
就能在你写综述时自动完成"读引文 → 选关键词 → 标注 → 验证"的全流程，
包括"第一篇引文对不上经典出处"这类需要判断力的场景。

在 **WorkBuddy** 中：`安装技能 → 从文件夹导入`，或直接把本目录复制到
`~/.workbuddy/skills/`。

## 目录结构 / Repository Layout

```
paper-citation-tracer/
├── SKILL.md                  # agent skill 定义（工作流 + 已知陷阱，核心文档）
├── highlight_citations.py    # 独立 CLI（无 agent 环境也能用）
├── requirements.txt
├── LICENSE                   # MIT
└── examples/
    ├── make_demo.py          # 生成含三大陷阱的示例 PDF
    ├── make_preview.py       # 生成 README 对比图
    ├── sample_paper.pdf      # 示例输入
    └── sample_paper_highlighted.pdf  # 示例输出
```


## 已知陷阱 / Known Pitfalls

完整的实战经验清单（扫描版 OCR 文档、`max_n` 失控、xref 警告、"第一篇引文
对不上出处"）见 [SKILL.md 的「已知陷阱」章节](SKILL.md#已知陷阱)。

## 相关技能 / Related Skills

- **[ref-check](https://github.com/Imad7777/ref-check)** —— 参考文献真实性核验：逐条比对
  Crossref / arXiv 官方元数据，检测伪造与错配引用（回答"这篇文献存不存在"；
  与本工具正交互补：本工具回答"引得对不对"）。
- **[chi-review](https://github.com/Imad7777/CHI-Review)** —— CHI/HCI 论文审稿全流程
  Agent Skill：撰写 / 自查 / 外部审查三模式，每条批评挂证据锚点。

## License

[MIT](LICENSE)

---

<a id="english"></a>

# paper-citation-tracer

[中文](#chinese) · **English**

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

## Related Skills

- **[ref-check](https://github.com/Imad7777/ref-check)** — reference-authenticity verification: checks every citation against official Crossref / arXiv metadata to catch fabricated or mismatched references (answers "does this paper exist"; orthogonal to this tool, which answers "is it cited correctly").
- **[chi-review](https://github.com/Imad7777/CHI-Review)** — a full-workflow agent skill for reviewing CHI/HCI papers: drafting, self-audit, and external-review modes, with every criticism anchored to evidence.

## License

[MIT](LICENSE)
