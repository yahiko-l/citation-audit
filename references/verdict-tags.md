# Verdict Tags

Every audit verdict must use exactly one of the labels below. Do not invent new labels. Do not soften with adjectives. Do not skip a layer. A single citation may receive at most one Structural / Mapping verdict (if applicable) plus one verdict per Layer 1, Layer 2, and Layer 3.

## Structural / Mapping Status (applied before Layer 1/2/3)

These cover problems that are not about content but about how the citation is wired into the manuscript and bibliography. Apply *before* Layer 1/2/3 — sometimes a structural verdict is the only one a citation can receive (a dangling marker has nothing to verify against).

| Label (中) | Label (EN) | When to use |
|-----------|-----------|-------------|
| 引用目标不明 | Ambiguous citation target | The in-text marker cannot be unambiguously resolved to a single bibliography entry (e.g., "see Smith" with three Smith entries; numeric `[12]` with two entries numbered 12; "张三等" with multiple matching authors; Roman-numeral footnote that maps to multiple endnotes). |
| 悬空引用 | Dangling citation | The marker has no corresponding bibliography entry, OR a bibliography entry is never cited in the body. State which direction in the rationale. |
| 引用群部分支持 | Citation cluster: partial support | Co-cited references like `[3,7,12]` — only some support the claim; others do not. Always supply per-reference Layer 2/3 verdicts in the citation block. |
| 复合主张部分支持 | Compound claim: partial support | The cited sentence contains multiple atomic claims; the cited reference supports some but not all. Always supply per-claim Layer 3 verdicts in the citation block. |
| 版本不一致 | Version inconsistency | Manuscript cites a version (preprint vs published, edition v1 vs v2, technical report vs journal version) whose content differs materially from what the manuscript asserts. Record both versions' identifiers (e.g., arXiv ID + DOI). |
| 二手转引 | Secondary citation | The cited source itself attributes the claim to a different primary source. Manuscript should cite the primary source (or use "as cited in"). Record the primary source if identifiable. |
| 撤稿或更正 | Retracted / corrected | The cited record has been retracted, or has a published correction / erratum that affects the claim. Always include the retraction / corrigendum URL in the rationale. |

Structural verdicts are independent of Layer 1 verdicts. A retracted paper still has a Layer 1 verdict (typically `真实` — the paper was published; the retraction is its own status), Layer 2 / Layer 3 verdicts (against the retraction-flagged content as it stands), plus the structural `撤稿或更正`.

## Layer 1 — Reference Authenticity

| Label (中) | Label (EN) | When to use |
|-----------|-----------|-------------|
| 真实 | Authentic | At least two external indexes returned the entry; if a DOI is present, doi.org resolved to the same work; every field (authors, year, title, venue, volume/issue/pages) matches the indexed record. The Evidence column carries a resolved DOI or stable URL. |
| 字段有误 | Field error | The publication is identifiable, but at least one field is wrong. State which field(s): `字段有误（年份）`, `字段有误（卷号、起止页）`, `字段有误（DOI 指向另一篇）`, `字段有误（DOI 不可解析）`, `字段有误（作者顺序）`, etc. Provide the corrected value retrieved from the index. |
| 疑似虚构 | Likely fabricated | After **exhausting all available indexes** (Crossref + ≥1 alternative {Semantic Scholar / OpenAlex / Google Scholar} + the relevant domain-specific index where one exists {PubMed / arXiv / CNKI / 万方} + DOI-resolution attempt + named venue's own site / TOC), no matching record was found. The search log in the Field-issues column must show the complete miss. |
| 无法核实 | Unverifiable | Search tools were unavailable, blocked, or coverage was incomplete (niche venue not indexed in any reachable DB and venue page unreachable; tool failure; language barrier). **Distinct from 疑似虚构** — do not conflate. The Field-issues column must say *which* sources were unreachable. |

**Decision rule for the 无法核实 / 疑似虚构 boundary.** Use `疑似虚构` only when the search log shows a **complete miss across every reachable index**, *plus* the venue's own page, *plus* a DOI-resolution attempt. Anything less than complete coverage gets `无法核实`. The user must be able to tell whether a missing record means "the paper isn't real" or "we couldn't look there".

## Layer 2 — Citation Correspondence

The earlier "plausibly supports" criterion is removed. Layer 2 verdicts must be based on the source's **accessible content** (≥ abstract / TOC, ideally relevant section or full text), compared on four dimensions: topic, scope, evidence type, level of generality. Without enough access to judge those four, the verdict is `无法核实`.

| Label (中) | Label (EN) | When to use |
|-----------|-----------|-------------|
| 对应正确 | Correctly attributed | Accessible source content (≥ abstract / TOC) confirms the source's topic, scope, evidence type, and level of generality match how the manuscript cites it. Mark which dimensions were checked in the rationale. |
| 张冠李戴 | Misattributed | The cited reference is real but its topic does not concern the claim — wrong paper. Layer 3 will almost always also fail (typically `原文未提及`); report both. |
| 引用位置可疑 | Position suspicious | Source is roughly on-topic but is being used out of scope: review cited as primary; case study cited as a generalization; methodology paper cited for an empirical result; general claim used to support a specific assertion (or vice versa); single-cohort study used as a population-wide claim. |
| 无法核实 | Unverifiable | The source's accessible content is insufficient to judge any of the four dimensions (only metadata available; abstract not retrievable; language barrier; tool blocked). |

## Layer 3 — Content Consistency

Layer 3 is the per-atomic-claim check. Apply the 11-dimension consistency checklist (direction, quantity, units, denominator, time, region/setting, sample, causal vs correlational, qualifiers, caveats, subgroup/generalization). A single failed dimension pushes the verdict away from `完全一致`. Quote fidelity (verbatim quotes appearing verbatim in the source) is a separate strict rule layered on top.

| Label (中) | Label (EN) | When to use |
|-----------|-----------|-------------|
| 完全一致 | Fully consistent | All applicable checklist dimensions match in substance, magnitude, direction, scope, qualifiers, and caveats. A verbatim source quote is recorded with locator. |
| 大致一致 | Substantially consistent | Differences confined to wording or non-load-bearing qualifiers; all 11 checklist dimensions match. Note the wording differences explicitly. |
| 夸大或弱化 | Exaggerated or weakened | At least one of {magnitude, scope, generality, hedges/caveats, subgroup framing} is shifted in a direction that strengthens or softens the claim relative to the source. List the dimension. |
| 与原文相反 | Contradicted by source | The manuscript asserts the opposite of the source on direction, conclusion, recommendation, or causal/correlational stance. |
| 原文未提及 | Not in source | The source does not contain the cited atomic claim. Includes fake direct quotes — quotation-marked text that does not appear verbatim in the source — and fabricated statistics not present anywhere in the source. |
| 无法核实 | Unverifiable | The relevant section of the source is inaccessible (paywall, missing pages, language barrier, full-text not retrieved). Specify what was checked, e.g., "abstract accessible, full text not retrieved". |

## Boundary cases (read carefully)

### `疑似虚构` (Layer 1) vs `原文未提及` (Layer 3)
- `疑似虚构` = the publication itself does not appear to exist after exhaustive search.
- `原文未提及` = the publication exists, but does not contain the asserted atomic claim.

Always run Layer 1 first. If `真实` or `字段有误`, Layer 3 may still find `原文未提及`.

### `张冠李戴` (Layer 2) vs `原文未提及` (Layer 3)
- `张冠李戴` = the cited paper is on the wrong topic; the right paper exists somewhere else and the author should swap the reference.
- `原文未提及` = the cited paper is on the right topic but does not make this specific claim; the author needs a different supporting source or weaker phrasing.

Large topical distance → `张冠李戴`. Small topical distance, missing specific assertion → `原文未提及`.

### `无法核实` (Layer 1) vs `疑似虚构` (Layer 1)
- `无法核实` = could not search at all, or search coverage was incomplete (niche venue not indexed in available DBs, venue page unreachable, tools blocked, language barrier).
- `疑似虚构` = full search coverage attempted (Crossref + ≥1 alternative + DOI-resolution attempt + venue page + relevant domain index where applicable) and all returned nothing.

Default to `无法核实` whenever in doubt; the bar for `疑似虚构` is high precisely because it is a strong accusation.

### `无法核实` (Layer 2) vs `对应正确` (Layer 2)
- `对应正确` requires accessible content (≥ abstract / TOC) sufficient to judge all four dimensions. If access is metadata-only, `对应正确` is **not allowed**; the verdict is `无法核实`.
- The `对应正确` bar is intentionally high. Do not assign it as a default to keep a citation block looking clean.

### `无法核实` (Layer 3) vs `完全一致` / `大致一致` (Layer 3)
- A `无法核实` cannot be promoted to `完全一致` or `大致一致` because the abstract is "broadly compatible" with the claim. Specific numerical, temporal, geographical, or population assertions require specific evidence retrieved verbatim from the source.

## "Substantially consistent" guard

`大致一致 / Substantially consistent` is a real category but the easiest to over-use as a hedge. Apply it only when:

- All 11 checklist dimensions match, AND
- Differences are limited to wording, sentence structure, or non-load-bearing qualifiers.

If any of {direction, quantity, units, denominator, time, region, sample, causal/correlational, hedges, caveats, subgroup framing} differ in a way a careful reader would notice, do not use `大致一致` — use `夸大或弱化`, `与原文相反`, or `原文未提及` as appropriate.

## Quote-fidelity rule (overlay on Layer 3)

If the manuscript places text inside quotation marks (English `"…"`, Chinese `"…"`/「…」), do a verbatim string search against the source. The verdict logic is:

- Quoted string appears verbatim in the source → ordinary Layer 3 verdict applies.
- Quoted string does not appear verbatim, but a near-paraphrase exists → Layer 3 = `原文未提及` (rationale: "fake direct quote; near-paraphrase exists at <locator>").
- Quoted string does not appear in any form, and the source asserts the opposite → Layer 3 = `与原文相反` (rationale: "fake direct quote; source contradicts the quoted claim").
