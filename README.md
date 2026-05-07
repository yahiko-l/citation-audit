# citation-audit

A Claude Code Agent Skill for auditing references and in-text citations in a manuscript — fabrication, misattribution, paraphrase or direct-quote distortion, broken / spoofed DOIs, dangling and ambiguous markers, retracted sources, and content drift — without itself hallucinating any verdict.

## 中文简介

对论文、报告或综述里的参考文献和正文引用做"结构 + 三层"审计：结构/映射 → 真实性 → 对应性 → 一致性。专门抓 LLM 编造的文献、张冠李戴的引用、夸大或反向的转述、无效或挂错的 DOI、撤稿文献、二手转引、假直接引语等问题。

最关键的设计目标：**审计本身不允许出现幻觉**。没有外部检索工具时，整份报告只能出现"无法核实"，绝不会出现"真实 / 对应正确 / 完全一致 / 大致一致"。中英文手稿自动匹配输出语言。

## What the skill checks

Every citation is checked against four independent questions:

| Pass | Question | Sample verdicts |
|------|----------|-----------------|
| Structural / Mapping | Is the marker resolvable to a single bibliography entry? Co-cited cluster? Compound claim? Retracted? Wrong version? | `引用群部分支持`, `复合主张部分支持`, `二手转引`, `撤稿或更正`, `版本不一致`, `悬空引用`, `引用目标不明` |
| Layer 1 — Reference Authenticity | Does the entry correspond to a real publication, with every field correct, and does the DOI resolve to that exact work? | `真实`, `字段有误`, `疑似虚构`, `无法核实` |
| Layer 2 — Citation Correspondence | Does the cited reference's accessible content match how the manuscript uses it (topic / scope / evidence type / level of generality)? | `对应正确`, `张冠李戴`, `引用位置可疑`, `无法核实` |
| Layer 3 — Content Consistency | Does the manuscript's paraphrase or quoted statistic match the source, dimension by dimension across an 11-item checklist (direction, quantity, units, denominator, time, region, sample, causal vs correlational, qualifiers, caveats, subgroup/generalization)? | `完全一致`, `大致一致`, `夸大或弱化`, `与原文相反`, `原文未提及`, `无法核实` |

A separate **quote-fidelity** rule applies on top of Layer 3: text inside quotation marks must appear verbatim in the source.

## When to trigger

- "Are these references real?" / 查参考文献 / 引文真实性
- "Do the citations actually support the claims?" / 引用是否对得上
- DOI metadata verification, footnote / endnote checking, quote-accuracy review.
- Source audit / evidence tracing / claim-to-source mapping.
- LLM-hallucinated-citation screening on a draft (your own or someone else's).
- Self-check pass after this assistant produces any draft containing citations.

## When NOT to trigger

- You want to *generate* new citations (use a paper-search skill).
- You want BibTeX / APA *formatting* fixes (this is not a reference-formatter).
- You want a *topical* literature search.

## Quick example

**Manuscript:**
> Drug A reduces 30-day mortality by over 40% [5].

**Reference [5]** (real paper): "Drug A reduced 30-day mortality from 12.1% to 10.8% (relative reduction 10.7%, 95% CI 4.2–17.0; p=0.001)."

**Audit output (excerpt):**

```
引用 #5 — § Results, ¶3
正文主张: "Drug A reduces 30-day mortality by over 40% [5]."
原子主张: C1 direction(reduces); C2 outcome(30-day mortality); C3 magnitude(>40%)
Checked sources: Crossref, doi.org, publisher abstract
Access status: abstract only
Checked location: abstract paragraph 1
Layer 1: 真实 (DOI 10.xxxx/yyyy, resolved to listed paper)
Layer 2: 对应正确 (topic/scope/evidence type/generality all match)
Layer 3 — C1: 完全一致; C2: 完全一致; C3: 夸大或弱化 (failed: quantity — 10.7% vs >40%)
Source quote: "Drug A reduced 30-day mortality from 12.1% to 10.8% (relative reduction 10.7%…)" (DOI 10.xxxx/yyyy, abstract)
Revision action: weaken to "~10.7% relative reduction" or fix the magnitude.
```

## Anti-hallucination design

The unique selling point of this skill — and the reason its rules are sharper than they look:

1. **Step 0 Preflight discloses tool access.** If no external retrieval is available, the report cannot contain `真实`, `对应正确`, `完全一致`, or `大致一致` anywhere. The strongest verdict allowed is `无法核实`.
2. **DOIs must be resolved through doi.org** and the landing-page metadata must match the bibliography entry. A DOI string is not evidence of authenticity on its own; recycled / spoofed DOIs are explicitly handled.
3. **`无法核实` ≠ `疑似虚构`.** Fabrication is only assignable after a complete-miss search log across Crossref + ≥ 1 alternative {Semantic Scholar / OpenAlex / Google Scholar} + the relevant domain index {PubMed / arXiv / CNKI / 万方} + DOI-resolution attempt + venue page. Anything less defaults to `无法核实`.
4. **Layer 2 requires accessible source content** (≥ abstract / TOC). Title-only or memory-based correspondence judgements are explicitly forbidden.
5. **Layer 3 verdicts require a verbatim source quote** with a locator (DOI / URL / page / section / figure / table).
6. **Quote fidelity is checked verbatim.** A near-quote with substituted words is `原文未提及` and reported as a fake direct quote.
7. **Atomic-claim decomposition.** Each cited sentence is split into atomic claims; partial support is recorded as `复合主张部分支持` with per-claim verdicts. Co-citation clusters (`[3,7,12]`) are audited per reference, not collapsed.

## What the report contains

| Section | Content |
|---------|---------|
| 〇 Preflight | Retrieval tools available, full-text access scope, bibliography completeness, citation-mapping clarity, hard-rule reminder. |
| 一 Reference Authenticity | One row per bibliography entry: verdict, evidence (resolved DOI/URL), search log, field issues, structural tag. |
| 二 In-text Citation Audit | One self-contained block per in-text citation: verbatim claim, atomic-claim list, checked sources, access status, checked location, per-layer verdicts, source quote with locator, revision action. |
| 三 Summary | Reference and citation counts; high-risk shortlist split into **reference-level** (`疑似虚构`, `字段有误`, `撤稿或更正`, `版本不一致`) and **citation-level** (`张冠李戴`, `与原文相反`, `夸大或弱化`, `原文未提及`, `二手转引`, `引用群部分支持`, `复合主张部分支持`, `悬空引用`, `引用目标不明`); revision actions; audit limits. |
| 四 Disclosure | Databases queried, sources unreachable, content out of scope, reliability reminder. |

Output language follows the manuscript: Chinese manuscript → Chinese report; English → English.

## File layout

```
citation-audit/
├── SKILL.md                         # Workflow (Steps 0–8), anti-hallucination rules, common failure modes
├── README.md                        # This file
└── references/
    ├── verdict-tags.md              # Full taxonomy: Structural + Layer 1/2/3, with boundary decision rules
    ├── output-template.md           # Exact report skeleton with required fields
    └── examples.md                  # 20 worked examples, one per failure mode
```

The skill auto-loads `SKILL.md`. The three reference files are loaded on demand:
- `verdict-tags.md` — before assigning verdicts.
- `output-template.md` — when producing the final report.
- `examples.md` — when a citation is ambiguous or to anchor a verdict to a reference case.

## Installation

Drop the `citation-audit/` folder into your skills directory:

- Project-level: `.claude/skills/citation-audit/`
- User-level: `~/.claude/skills/citation-audit/`

The skill self-triggers on relevant requests; no manual invocation needed. To force-invoke, type `/citation-audit` (if your harness exposes skills as slash commands) or simply ask "audit the citations in this manuscript" / "查一下这篇论文的引用".

## Requirements

The skill produces its strongest output when the runtime has access to:

- Web search or direct API access to **Crossref**, **Semantic Scholar**, **OpenAlex**, **Google Scholar**, **PubMed**, **arXiv**, **CNKI / 万方** (for Chinese journals).
- **doi.org** resolver.
- **Full-text fetch** for paywalled PDFs.

Without external retrieval, the skill still runs but produces only structural / mapping verdicts and `无法核实` placeholders for everything content-dependent. Step 0 Preflight makes this state explicit at the top of every report, so the user is never misled.

## Limitations

- Coverage is index-bound. Niche venues — small Chinese-language journals not in CNKI / 万方, obscure proceedings, grey literature, technical reports — often default to `无法核实` even when the paper is real.
- Books, theses, datasets, software, standards, and patents receive less stringent Layer 3 checks because they often lack retrievable structured content.
- The skill audits citations as supplied. It does not propose replacement citations, generate missing references, or rewrite claims.
- Figure captions, supplementary materials, and embedded URLs are out of scope unless explicitly included in the input.
- Multi-sentence claims that share a single citation must be flagged manually; the auditor will decompose to atomic claims but cannot guess sentence-spanning citation intent.

## Failure modes the skill explicitly catches

- Plausible-but-fake authors / venues / DOIs.
- Famous-paper field-level micro-errors (canonical reference with wrong volume / page).
- Right claim, wrong paper (`张冠李戴`).
- Drift between abstract and body.
- Magnitude flip, direction reversal, dropped hedges and caveats.
- Cherry-picked subgroup presented as general result.
- Real paper, claim absent (`原文未提及`).
- Fictional venue, fake DOI, recycled DOI.
- Preprint vs published-version divergence.
- Retracted paper still cited without retraction notice.
- Secondary citation passed off as primary (review cited for an empirical number it merely re-quoted).
- Fake direct quote (quotation marks around words not appearing verbatim in the source).

See `references/examples.md` for a worked example of each.

## Versioning

Current version: **1.0**. The skill is bilingual (English structure, Chinese verdict labels) and self-localizing on output.

## License

[MIT](LICENSE) © 2026 yahiko.

## Feedback

Issues, regressions, and missing failure-mode coverage are welcome. When reporting, please include: (a) the manuscript snippet, (b) the bibliography entry, (c) the verdict the skill produced, and (d) the verdict you believe is correct, with evidence.
