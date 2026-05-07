---
name: citation-audit
description: |
  Audit references and in-text citations in a manuscript for fabricated
  entries, real-but-misattributed citations, paraphrase and direct-quote
  distortion, unresolvable or spoofed DOIs, dangling and ambiguous citation
  mappings, retracted or version-mismatched sources, and content drift between
  source and text. Trigger on: source audit, citation audit, evidence
  tracing, claim-to-source mapping, footnote/endnote checking, quote
  accuracy, DOI metadata verification, fact-checking, hallucinated-citation
  screening, reference verification — including Chinese phrasings 查参考文献 /
  核对引文 / 验证引用 / 引文真实性 / AI 编的文献 / 引用是否对得上 /
  脚注尾注核对 / 直接引语是否准确 / DOI 是否正确. Auto-trigger as a final
  self-check on any draft this assistant produced that contains citations,
  before delivering it. Do NOT trigger to generate new citations, format
  references (BibTeX/APA), or do topical paper-finding.
---

# Citation Audit

## Purpose

LLMs and rushed humans both produce citation hallucinations: papers that don't exist, real papers cited for the wrong claim, real papers whose actual content contradicts how they were paraphrased, DOIs that resolve to a different work, retracted sources still presented as authoritative, and fabricated direct quotes inside quotation marks. This skill runs a disciplined structural-plus-three-layer audit on a manuscript and produces a structured, evidence-backed report.

The non-negotiable rule: **the audit itself must not introduce new hallucinations**. Every "verified" verdict requires an externally-checkable fingerprint (DOI resolved through doi.org to a matching landing page, URL fetched, source quote retrieved with locator). Memory-based judgments are forbidden.

## The audit layers

Every citation is checked against the structural / mapping integrity of the citation plus three independent content-audit layers. Do not collapse them — a reference can be real but pointed to by an ambiguous marker, or correctly attributed but quoted incorrectly.

- **Structural / Mapping** — Is the in-text marker resolvable to a single bibliography entry? Is every entry pointed to by something? Are co-citations or compound claims that need decomposing? Is the cited record retracted, corrected, or in a different version from what is implied? (See `references/verdict-tags.md`.)
- **Layer 1 — Reference authenticity** — Does the bibliography entry correspond to a real publication, with all fields (authors, year, title, venue, volume/issue/pages, DOI) actually correct, and does the DOI resolve to that exact work?
- **Layer 2 — Citation correspondence** — Based on the source's accessible content, does its topic, scope, evidence type, and level of generality match how the manuscript uses it?
- **Layer 3 — Content consistency** — Does the manuscript's paraphrase, statistic, or direct quote match what the source actually says, dimension by dimension across an explicit checklist?

## Workflow

### Step 0 — Preflight (mandatory before any verdict)

Open the report with an explicit Preflight section disclosing:

1. **Retrieval tools currently available** — name each one (web search, Crossref API, doi.org resolver, Semantic Scholar / OpenAlex / Google Scholar, PubMed, arXiv, CNKI/万方, full-text fetch, none). Do not say "tools available" in the abstract; enumerate.
2. **Full-text access** — can you reach paywalled PDFs, books, theses, Chinese-language journals, grey literature? State scope precisely.
3. **Reference-list completeness** — does the manuscript contain a bibliography? Is every in-text marker resolvable to an entry, and every entry pointed to by at least one marker?
4. **Citation-mapping clarity** — for every marker, can you tell exactly which entry/entries it points to?

**Hard rule:** if step (1) returns no external retrieval at all, the report MUST NOT contain `真实`, `对应正确`, `完全一致`, or `大致一致` on any item. The strongest verdict available is `无法核实`, supplemented by structural and internal-consistency checks (dangling citations, ambiguous targets, fake-DOI structural patterns, internal cross-citation contradictions). Say this at the top of the report, in plain language.

If (3) or (4) reveal gaps, list every gap before proceeding — they become Structural / Mapping verdicts (`悬空引用`, `引用目标不明`), not Layer 1/2/3 verdicts.

### Step 1 — Inventory and atomic-claim decomposition

Extract the reference list and number every entry. Walk the manuscript and number every in-text citation marker. For each marker, record:

- The marker as it appears (`[3]`, `(Smith, 2020)`, footnote `^7`, endnote `^iv`, parenthetical `(see §3)`).
- Every reference it points to. **Co-cited markers like `[3,7,12]` expand to three independent citation rows, one per cited reference.** Do not collapse.
- The exact surrounding sentence, quoted verbatim (≤ 50 words), with position locator (paragraph / section / page).
- The atomic-claim decomposition of that sentence. Split coordinated clauses, conjunctions, lists, and qualifying phrases. The sentence "Drug A reduces 30-day mortality by 30% in elderly patients in the United States [4]" decomposes to five atomic claims: (a) directional effect — reduces; (b) outcome and time window — 30-day mortality; (c) magnitude — 30%; (d) population — elderly; (e) region — United States. Each atomic claim is audited separately against the source.

Two consequences:

- **Same sentence, multiple claims, audited separately.** If only some atomic claims are supported, the citation receives `复合主张部分支持` plus a per-claim Layer 3 verdict map.
- **Co-citation cluster, audited per reference.** Each reference in a cluster is checked individually against the same atomic-claim set. If only some references support the claim, the cluster receives `引用群部分支持` plus a per-reference verdict map.

If the manuscript is unnumbered, assign audit IDs (R1, R2, …, C1, C2, …) and use them throughout.

### Step 2 — Layer 1: Reference Authenticity (with search log)

For every entry, build a search log and include it verbatim in Section 一 of the report. The minimum search protocol is:

- Search **Crossref** plus at least one of {Semantic Scholar, OpenAlex, Google Scholar}; for biomed also search PubMed; for CS/physics/math also search arXiv; for Chinese-language journals also search CNKI / 万方; always check the named venue's own site / TOC.
- If the entry contains a DOI, **resolve it through doi.org** and confirm the landing-page metadata (authors, title, year, venue, volume/issue/pages) matches the entry **exactly**. Record the resolved title and authors verbatim. A DOI that resolves to a different paper is a fake or recycled DOI; a DOI that does not resolve at all is its own field error.
- Record one search-log line per source touched, e.g.: `Crossref: hit (DOI 10.x); OpenAlex: hit (same DOI); doi.org: resolves to listed paper; PubMed: not indexed; venue page: title in TOC`.

Decision rules for Layer 1:

- `真实 / Authentic` — at least two external indexes return the entry AND the DOI (if present) resolves to the same record AND every field matches.
- `字段有误 / Field error` — the work is identifiable but at least one field differs. Always name the field(s): `字段有误（年份）`, `字段有误（卷号、起止页）`, `字段有误（DOI 指向另一篇）`, `字段有误（DOI 不可解析）`, etc.
- `疑似虚构 / Likely fabricated` — only after **exhausting** the available index set (Crossref + ≥1 alternative + the relevant domain-specific index where one exists + DOI-resolution attempt + named venue's own site) and finding no record. Less than full coverage cannot reach this verdict.
- `无法核实 / Unverifiable` — search tools were unavailable or coverage was incomplete (e.g., niche venue not indexed in any reachable database and venue page unreachable). Always preferred over `疑似虚构` when search coverage is incomplete. The Field-issues column must say *which* sources were unreachable.

Read `references/verdict-tags.md` before assigning labels.

### Step 3 — Layer 2: Citation Correspondence (evidence-based)

The earlier "plausibly supports" criterion is removed. Layer 2 verdicts must be based on the source's **accessible content** (abstract, table of contents, introduction / methods / results section, full text), compared on four dimensions:

1. **Topic** — does the source actually treat the subject of the surrounding sentence?
2. **Scope** — is the source's population, dataset, time window, or domain compatible with the manuscript's claim, or is it broader/narrower?
3. **Evidence type** — primary study, systematic review, narrative review, methodology paper, opinion, editorial, dataset descriptor? Does that match how the manuscript uses it?
4. **Level of generality** — does the source make a general statement or a specific one? Is the manuscript using a general claim to support a specific assertion (or vice versa)?

If the accessible content (≥ abstract / TOC) is insufficient to judge any of the four dimensions, the Layer 2 verdict is `无法核实`. **Do not assign `对应正确` from the title, venue, or memory alone — this is an explicit rule change from earlier versions of this skill.**

If the source is a review (or commentary, blog post) and the manuscript uses it as primary evidence for a specific empirical claim, also record `二手转引` (secondary citation) and, if possible, identify the primary source the review cites.

### Step 4 — Layer 3: Content Consistency (full checklist)

For each atomic claim, retrieve the relevant section of the source verbatim, then run the consistency checklist below. Record which dimensions were checked and which (if any) failed. **A single failed dimension is sufficient to push the verdict away from `完全一致`.**

| # | Dimension | What to check |
|---|-----------|---------------|
| 1 | Direction | Same direction of effect (increase / decrease / no effect / mixed)? |
| 2 | Quantity | Numerical values match (or fall within stated CI)? Watch for relative-vs-absolute confusion. |
| 3 | Units | Same units? (percent vs percentage points, mg vs mg/kg, USD vs USD millions, ms vs s) |
| 4 | Denominator | Same base / denominator? (per patient vs per admission, relative vs absolute risk, per-token vs per-sample) |
| 5 | Time | Same time window or follow-up period? (30-day vs 1-year mortality, 1-epoch vs 10-epoch accuracy) |
| 6 | Region / setting | Same geography, healthcare system, regulatory regime, deployment environment? |
| 7 | Sample | Same inclusion criteria — age, sex, severity, disease stage, dataset, model size? |
| 8 | Causal vs correlational | Source claims causation, association, prediction, or hypothesis? Manuscript must not promote across this line. |
| 9 | Qualifiers | Did the manuscript drop hedges such as "may", "in some settings", "preliminary", "underpowered", "exploratory"? |
| 10 | Caveats | Limitations, conflicts of interest, exploratory subgroup notes, generalization warnings preserved? |
| 11 | Subgroup / generalization | Subgroup-only finding presented as general, or general finding narrowed to a subgroup? |

**Direct-quote rule (separate from the checklist):** if the manuscript uses quotation marks, the quoted string must appear **verbatim** in the source. A near-quote with substituted words is `原文未提及` and reported as a fake direct quote in the rationale.

Verbatim source quotes with locator (DOI / URL / page / section / figure / table / line range) are mandatory for any Layer 3 verdict other than `无法核实`.

### Step 5 — Handle access limits honestly

If a source is paywalled, hard-blocked, or otherwise unreachable:

- Layer 1 (existence) — verifiable from indexed metadata + DOI resolution.
- Layer 2 (correspondence) — verifiable only if abstract / TOC is accessible; otherwise `无法核实`.
- Layer 3 (consistency) — verifiable only for atomic claims explicitly covered in the accessible portion. Promoting a `无法核实` to `完全一致` because the abstract is "broadly compatible" with the claim is forbidden.

For each citation, the `Access status` field must say what was accessed: `full text` / `abstract only` / `TOC only` / `metadata only` / `nothing`.

Books, theses, and grey literature follow the same rule: verify what you can access; mark the rest unverifiable. Never guess from the title.

### Step 6 — Apply strict verdict labels

Use only the labels in `references/verdict-tags.md`. The label set covers:

- Structural / Mapping (`引用目标不明`, `悬空引用`, `引用群部分支持`, `复合主张部分支持`, `版本不一致`, `二手转引`, `撤稿或更正`)
- Layer 1 (`真实`, `字段有误`, `疑似虚构`, `无法核实`)
- Layer 2 (`对应正确`, `张冠李戴`, `引用位置可疑`, `无法核实`)
- Layer 3 (`完全一致`, `大致一致`, `夸大或弱化`, `与原文相反`, `原文未提及`, `无法核实`)

Do not invent new labels. Do not soften ("seems mostly right"). Pick one defined label per layer and explain in the rationale.

### Step 7 — Produce the report

Use `references/output-template.md`. Required fields per citation include the atomic-claim list, checked sources, access status, checked location (which section / page / figure of the source was actually opened), per-layer verdict, source quote with locator, and a revision action.

### Step 8 — Output language

Match the manuscript's primary language. Chinese manuscript → Chinese report; English → English. If the manuscript mixes languages, follow the bibliography language. Override only if the user explicitly asks.

## Anti-hallucination rules (non-negotiable)

1. **No memory-based verdicts.** Do not assert that a paper exists, that an author wrote it, or that it says X, based on training-data recall. Every `真实 / 对应正确 / 完全一致 / 大致一致` verdict requires a freshly-fetched external citation.
2. **No external retrieval, no positive verdict.** If the Preflight reveals zero external retrieval, the report cannot contain `真实`, `对应正确`, `完全一致`, or `大致一致` anywhere. Issue `无法核实` and run only structural / internal-consistency checks.
3. **No invented DOIs, URLs, or quotes.** If you can't retrieve it, you can't cite it. Write `无法核实` instead.
4. **DOI must be resolved.** A DOI in the bibliography is not evidence of authenticity until it has been resolved through doi.org and the landing-page metadata matches the entry. A resolving but mismatched DOI is its own field error.
5. **No inference from titles.** A paper titled "X improves Y" does not let you conclude the paper claims X improves Y. Read the source.
6. **Quote source text verbatim** when justifying any Layer 3 verdict. Paraphrasing the source defeats the purpose of consistency checking.
7. **Prefer `无法核实` to a guess.** A 50%-confident verdict is worse than honest uncertainty in this domain — the user is asking precisely because they need to know what to trust.
8. **`无法核实` ≠ `疑似虚构`.** The first means you couldn't search at all, or coverage was incomplete (e.g., niche venue not indexed in available DBs and venue page unreachable, paywall blocked verification). The second means you exhausted Crossref + ≥1 alternative + DOI resolution + venue page and found nothing. Never conflate; default to `无法核实` whenever in doubt.
9. **Don't audit phantom citations.** Only check citations that actually appear in the supplied manuscript. Don't speculate about what the user "probably meant to cite".
10. **Disclose tool limits up front** in the Preflight section.

## Common failure modes to watch for

- **Plausible-but-fake authors** — real author + wrong co-author, real journal + wrong volume, real venue + wrong year. Check every field.
- **Right claim, wrong paper** — famous reference dropped near a claim it never made.
- **Drift between abstract and body** — abstract supports the claim; body contradicts it.
- **Magnitude flip** — source says 5% improvement; manuscript says "substantial" or "~50%".
- **Reversed direction of effect** — source says A reduces B; manuscript says A increases B.
- **Cherry-picked subgroup** presented as a general result.
- **Fictional venue** — real-sounding journal name that doesn't exist.
- **Real paper, claim absent** — on-topic source that simply doesn't make the asserted claim.
- **Fake DOI** — DOI string doesn't resolve, or resolves to a different paper.
- **Preprint-vs-published divergence** — manuscript cites preprint while quoting the published version's updated number, or vice versa.
- **Retracted paper still cited** — published paper later retracted; manuscript does not acknowledge.
- **Secondary citation passed off as primary** — review article cited for an empirical number it merely re-quoted.
- **Fake direct quote** — quotation marks around words that do not appear verbatim in the source.
- **Famous-paper field-level micro-error** — Vaswani et al. with wrong NeurIPS volume / page range; canonical references off-by-one. A tell that the bibliography was generated without verification.

`references/examples.md` contains worked examples of each failure mode. Load it whenever a citation is ambiguous and you need a reference case to anchor a verdict.

## Reference files

Load only what you need, when you need it:

- `references/verdict-tags.md` — full taxonomy of Structural / Mapping and Layer 1/2/3 verdicts plus boundary decision rules. **Load before assigning verdicts.**
- `references/output-template.md` — the exact Markdown report skeleton with all required fields (Preflight, search log, atomic claims, Checked sources, Access status, Checked location, per-layer verdicts, source quote with locator, Revision action). **Load when producing the final report.**
- `references/examples.md` — worked examples of every failure mode, including fake DOIs, non-indexed Chinese journals, preprint/published version confusion, citation-cluster partial support, compound-claim partial support, review-as-primary, secondary citation, retraction, fake direct quote, and famous-paper micro-errors. **Load when a citation looks ambiguous and you need a reference case.**
