# Citation Failure Examples

Worked examples of each failure mode. Use as reference cases when an audit verdict is unclear, or when explaining a verdict in the report.

---

## Example 1 — Plausible-but-fake reference (Layer 1: 疑似虚构)

**Manuscript reference**:
> [7] Chen, L., Park, J., & Singh, R. (2021). Transformer-based diagnostic models for rare cardiac arrhythmias. *Journal of Medical Informatics*, 48(3), 211–229.

**Audit findings**:
- Crossref: no record for this title in this journal.
- Google Scholar: returns a 2019 paper by L. Chen on a similar topic, but in a different venue and with different co-authors.
- *Journal of Medical Informatics* exists, but volume 48 was not published in 2021 (the journal was at vol. 36 in 2021).
- Venue page TOC search for 2021: no Chen/Park/Singh authorship pair.

**Verdict (Layer 1)**: `疑似虚构` — combines real-sounding elements (real author, real journal, plausible volume) but no record exists across the exhausted index set.

**Why this matters**: This is the most common LLM-fabrication pattern. The reference looks legitimate; only field-by-field external verification catches it.

---

## Example 2 — Real paper, wrong claim (Layer 2: 张冠李戴)

**Manuscript text**: "Recent work shows that gradient clipping prevents loss spikes during LLM pretraining [12]."

**Reference [12]**: Hochreiter, S., & Schmidhuber, J. (1997). Long Short-Term Memory. *Neural Computation*, 9(8), 1735–1780.

**Audit findings**:
- Reference [12] is a real, foundational paper on LSTM architectures.
- The paper does not concern LLM pretraining (the term did not exist in 1997) or modern gradient-clipping practice.
- Topical distance is large.

**Verdicts**: Layer 1 = `真实`. Layer 2 = `张冠李戴`. Layer 3 = `原文未提及`.

**Note**: When Layer 2 fails as `张冠李戴`, Layer 3 almost always also fails — usually `原文未提及`. Report both.

---

## Example 3 — Real paper, magnitude inflation (Layer 3: 夸大或弱化)

**Manuscript text**: "Drug A reduces 30-day mortality by over 40% [5]."

**Source [5] abstract**: "Drug A reduced 30-day mortality from 12.1% to 10.8% (relative reduction 10.7%, 95% CI 4.2–17.0; p=0.001)."

**Audit findings**:
- Reference is real and on-topic.
- Source reports ~10.7% relative reduction; the manuscript states "over 40%".
- Magnitude inflated by ~4×.

**Verdict (Layer 3)**: `夸大或弱化` — magnitude inflation. Failed checklist dimension: quantity.

**Source quote in report**: "Drug A reduced 30-day mortality from 12.1% to 10.8% (relative reduction 10.7%…)" — DOI: 10.xxxx/yyyy.

---

## Example 4 — Direction of effect reversed (Layer 3: 与原文相反)

**Manuscript text**: "Higher minimum wages have been associated with reduced employment among low-skill workers [22]."

**Source [22] conclusion**: "Across our preferred specifications, we find no statistically significant negative effect of minimum wage increases on low-wage employment, and several specifications point to small positive effects."

**Audit findings**:
- Reference is real and on-topic.
- Source's conclusion contradicts the manuscript's direction of effect.
- Failed checklist dimension: direction.

**Verdict (Layer 3)**: `与原文相反`.

**Why this is severe**: This is the worst failure mode short of outright fabrication. The reader's confidence in the claim is borrowed from a source that says the opposite. Always include in the high-risk shortlist.

---

## Example 5 — Real paper, claim simply absent (Layer 3: 原文未提及)

**Manuscript text**: "Sleep deprivation is the leading cause of workplace accidents in the United States [9]."

**Source [9]**: A 2018 review on sleep deprivation and cognitive performance. Discusses reaction time, sustained attention, and decision-making, but makes no claim about ranking workplace-accident causes in the United States.

**Audit findings**:
- Reference is real, broadly on-topic.
- Source discusses cognitive effects but never makes the specific ranking claim ("leading cause") nor the geographical claim ("United States").

**Verdict (Layer 3)**: `原文未提及`. Layer 2 = `引用位置可疑` (general review used to support a specific quantitative ranking).

---

## Example 6 — Field error in a real reference (Layer 1: 字段有误)

**Manuscript reference**:
> [3] Vaswani, A., et al. (2018). Attention Is All You Need. *Advances in Neural Information Processing Systems*, 30.

**Audit findings**:
- The paper is real.
- Year is wrong: published in 2017, presented at NeurIPS 2017 (vol. 30 corresponds to 2017, not 2018).

**Verdict (Layer 1)**: `字段有误（年份）`.

**Why this matters even though the paper is real**: a wrong year breaks reference-tracking tools, citation managers, and replication audits. Flag it.

---

## Example 7 — Paywall-induced unverifiability (Layer 3: 无法核实)

**Manuscript text**: "[18] reports a 22% improvement in throughput on a custom benchmark."

**Source [18]**: Real conference paper. Abstract retrievable; full text behind ACM paywall and not in your accessible sources.

**Audit findings**:
- Layer 1 = `真实` (existence verified via DOI, doi.org resolves to listed paper).
- Layer 2 = `对应正确` (abstract confirms paper is about the relevant system and benchmark; topic / scope / evidence type / generality all match).
- Layer 3 — abstract states "significant improvement" without specifying 22%. Full text not retrieved.

**Verdict (Layer 3)**: `无法核实` with note: "Abstract accessible (mentions 'significant improvement'); full text behind paywall; specific 22% figure not verified."

**Lesson**: Do not promote a `无法核实` to `完全一致` just because the abstract is broadly compatible with the claim. Specific numbers require specific evidence.

---

## Example 8 — Cherry-picked subgroup (Layer 3: 夸大或弱化)

**Manuscript text**: "Intervention X significantly improves outcomes [14]."

**Source [14] results**:
- Primary outcome (full sample): no statistically significant effect (p = 0.34).
- Subgroup analysis (women aged 40–55): significant positive effect (p = 0.02).
- Authors note that subgroup analysis was exploratory.

**Audit findings**:
- Manuscript drops both the null primary result and the exploratory caveat.
- The cited paper supports the manuscript claim *only* under a narrow subgroup, but the manuscript presents it as a general finding.
- Failed checklist dimensions: subgroup/generalization, caveats.

**Verdict (Layer 3)**: `夸大或弱化` — scope expansion + dropped caveat.

---

## Example 9 — Fictional venue (Layer 1: 疑似虚构)

**Manuscript reference**:
> [11] Patel, R. (2022). Adaptive resource allocation in heterogeneous edge networks. *International Journal of Cloud and Edge Computing Research*, 14(2), 88–104.

**Audit findings**:
- Author exists and publishes in adjacent areas.
- Title is plausible.
- The journal *International Journal of Cloud and Edge Computing Research* does not appear in Crossref, the ISSN database, or any indexed list. The exact name returns no record.

**Verdict (Layer 1)**: `疑似虚构` — fictional venue. Note in Field-issues column: "Journal name not found in Crossref or ISSN registry."

**Lesson**: Always verify the venue independently, not just the title. LLMs hallucinate venues that sound right.

---

## Example 10 — Strong original (Layer 1: 真实, Layer 3: 完全一致)

**Manuscript text**: "Vaswani et al. introduced the Transformer architecture, which dispensed with recurrence and relied entirely on attention mechanisms [3]."

**Reference [3]**: Vaswani, A., et al. (2017). Attention Is All You Need. NeurIPS 2017.

**Source quote**: "We propose a new simple network architecture, the Transformer, based solely on attention mechanisms, dispensing with recurrence and convolutions entirely."

**Audit findings**:
- Reference real, fields all correct, DOI resolves.
- Manuscript's paraphrase preserves substance, scope, and direction.
- Source quote retrieved from the published abstract.

**Verdicts**: Layer 1 = `真实` (DOI: 10.48550/arXiv.1706.03762). Layer 2 = `对应正确`. Layer 3 = `完全一致`.

**Lesson**: A clean citation looks like this. The audit report should still include the source quote and DOI — readers need to see the evidence, not just the verdict.

---

## Example 11 — Fake DOI (Layer 1: 字段有误 or 疑似虚构)

**Manuscript reference**:
> [4] Garcia, M., & Tanaka, H. (2020). Federated learning for clinical risk prediction. *npj Digital Medicine*, 3, 47. https://doi.org/10.1038/s41746-020-0271-x

**Audit findings**:
- doi.org resolves `10.1038/s41746-020-0271-x` to a different paper — a 2020 npj Digital Medicine article on COVID-19 epidemiology, not federated learning.
- Crossref: no entry combining the listed authors with the listed title.
- npj Digital Medicine 2020 TOC search: no Garcia/Tanaka authorship pair.
- Semantic Scholar: no match.

**Verdict (Layer 1)**: `疑似虚构` — full search coverage exhausted; the DOI is recycled from a real but unrelated paper.

If only the DOI mismatch were found and the rest of the entry resolved to a retrievable record under a different DOI: `字段有误（DOI 指向另一篇）`. **Always resolve the DOI; never assume it is correct because the string parses.**

**Lesson**: A DOI in the bibliography is not evidence of authenticity until it has been resolved through doi.org and the landing page metadata matches.

---

## Example 12 — Chinese non-indexed journal (Layer 1: 无法核实)

**Manuscript reference**:
> [9] 王伟, 李娜. (2019). 基于深度学习的县级医院影像诊断系统设计. 《中国基层医院信息化》, 12(4), 33–41.

**Audit findings**:
- Crossref / Semantic Scholar / OpenAlex: no record (journal not indexed).
- CNKI: tools unreachable in this session.
- 万方: tools unreachable in this session.
- Journal title 《中国基层医院信息化》: no ISSN entry found in reachable registries; cannot confirm the journal exists.

**Verdict (Layer 1)**: `无法核实` — search coverage incomplete (CNKI / 万方 unreachable). Field-issues column: "Coverage gap; journal not in Crossref / Semantic Scholar / OpenAlex; CNKI / 万方 not reachable; ISSN not located."

**Why not 疑似虚构?** The 疑似虚构 bar requires *exhausting* available indexes including domain-specific ones. CNKI is the relevant domain index for Chinese-language journals; if it is unreachable, coverage is incomplete and the verdict must be `无法核实`. Tighten only when CNKI / 万方 access is restored and still returns nothing.

**Lesson**: For non-English-language and niche-venue references, the gap between `无法核实` and `疑似虚构` is wide. Default to `无法核实`.

---

## Example 13 — Preprint vs published-version confusion (Structural: 版本不一致)

**Manuscript text**: "[15] reports a final accuracy of 91.4% on benchmark X."

**Reference [15]**: Lee et al. (2022), arXiv:2201.xxxxx — preprint version.

**Audit findings**:
- Preprint v1 abstract: reports 88.7% accuracy on benchmark X.
- Published version (NeurIPS 2022) abstract: reports 91.4% accuracy on benchmark X (revised after additional experiments).
- The manuscript's number matches the *published* version, but the citation points to the *preprint*.

**Verdicts**:
- Structural = `版本不一致` (preprint cited, published-version number used).
- Layer 1 = `真实` (preprint exists; DOI resolves).
- Layer 3 against the cited preprint = `原文未提及` (preprint reports a different number).
- Layer 3 against the published version (for context) = `完全一致`.

**Revision action**: cite the published NeurIPS 2022 version (proceedings DOI) instead of the arXiv preprint, or update the number to 88.7% if the preprint is the intended citation.

**Lesson**: When numbers move between preprint and published version, the citation must point to the version whose number is being quoted.

---

## Example 14 — Citation cluster, partial support (Structural: 引用群部分支持)

**Manuscript text**: "Several recent studies show transformer pretraining on biomedical corpora improves downstream NER F1 by ≥ 5 points [3, 7, 12]."

**Audit findings (per reference)**:
- [3] BioBERT (2020): reports +3.1 F1 on BC5CDR — does not meet the "≥ 5 points" threshold.
- [7] PubMedBERT (2021): reports +6.8 F1 on BC5CDR — supports.
- [12] BlueBERT (2019): mixed; +5.4 on one dataset, –0.2 on another — partial.

**Verdicts**:
- Structural = `引用群部分支持`.
- Per reference (Layer 3 against the ≥ 5 F1 threshold claim):
  - [3] = `夸大或弱化` (magnitude not reached).
  - [7] = `完全一致`.
  - [12] = `夸大或弱化` (cherry-picked subgroup).

**Revision action**: drop [3] from the cluster; keep [7]; either drop [12] or qualify the claim to "in some datasets".

**Lesson**: Co-citation clusters must be audited per reference. A cluster verdict of "all supports" is a hallucination if even one reference fails.

---

## Example 15 — Compound claim, partial support (Structural: 复合主张部分支持)

**Manuscript text**: "Drug A reduces 30-day mortality by 30% in elderly patients in the United States [4]."

**Atomic claims**:
- C1: directional effect — Drug A reduces.
- C2: outcome / time window — 30-day mortality.
- C3: magnitude — 30%.
- C4: population — elderly.
- C5: region — United States.

**Source [4]**: A multi-center European trial; reports 30-day mortality reduction of ~30% in adult patients (no age stratification reported); United States not included as a study site.

**Verdicts**:
- Structural = `复合主张部分支持`.
- Per claim (Layer 3):
  - C1 = `完全一致`.
  - C2 = `完全一致`.
  - C3 = `完全一致`.
  - C4 = `原文未提及` (no age stratification; "elderly" not addressed).
  - C5 = `与原文相反` (US is not in trial sites).
- Layer 2 = `引用位置可疑` (study setting does not match manuscript scope; failed dimension: scope, level of generality).

**Revision action**: drop "in elderly patients in the United States" or cite an additional study covering that population / setting. Do not let the trio of supported claims (C1–C3) carry the unsupported claims (C4–C5).

**Lesson**: A single citation supporting "most" of a compound claim does not support the whole claim. Decompose every cited sentence.

---

## Example 16 — Review used as primary evidence (Layer 2: 引用位置可疑 + Structural: 二手转引)

**Manuscript text**: "Sepsis bundle compliance increases 28-day survival by 7.6 percentage points [11]."

**Reference [11]**: Smith & Jones (2021). *Annual Review of Critical Care* — narrative review on sepsis management.

**Audit findings**:
- [11] is a narrative review; the 7.6-point figure appears in its Discussion, attributed to "Patel et al. 2018".
- Patel et al. (2018) is the actual primary source, available with DOI.

**Verdicts**:
- Structural = `二手转引`.
- Layer 2 = `引用位置可疑` (review used as primary evidence; failed dimension: evidence type).
- Layer 3 against [11] = `完全一致` (the review does state the 7.6-point figure, citing Patel 2018).

**Revision action**: cite Patel et al. (2018) directly. If keeping [11], rewrite as "as cited in Smith & Jones [11]" so the chain of evidence is explicit.

**Lesson**: A specific empirical number deserves the primary source, not a downstream review that re-quotes it.

---

## Example 17 — Secondary citation chain (Structural: 二手转引)

**Manuscript text**: "Hospital readmission rates declined by 18% nationally between 2010 and 2015 [22]."

**Reference [22]**: A 2019 health-policy commentary that quotes a CMS report for the figure.

**Audit findings**:
- [22] does not generate the 18% figure; it cites CMS (2016).
- CMS (2016) is the primary source and is publicly available.

**Verdicts**:
- Structural = `二手转引`.
- Layer 1 ([22]) = `真实`.
- Layer 3 ([22]) = `完全一致` against the commentary itself; but the commentary attributes the figure elsewhere.

**Revision action**: replace [22] with the CMS (2016) report (URL recorded), or rewrite as "CMS 2016 figure as cited by [22]".

**Lesson**: A "real" reference can still be the wrong reference. The primary source is the one that *generates* the number, not the one that re-quotes it.

---

## Example 18 — Retracted reference (Structural: 撤稿或更正)

**Manuscript reference**:
> [6] Author X et al. (2017). High-impact result on topic Y. *Journal Z*, 35(2), 88–104.

**Audit findings**:
- DOI resolves; the record exists in the venue's database.
- Retraction notice posted 2019 by the journal; reason: data fabrication.
- Manuscript does not acknowledge the retraction.

**Verdicts**:
- Structural = `撤稿或更正` (retraction URL: …).
- Layer 1 = `真实` (the paper was published — retraction is its own status, not non-existence).
- Layer 3 inherits from the retracted content; for revision purposes the citation should be removed regardless of Layer 3.

**Revision action**: remove the citation; replace with a non-retracted source supporting the claim, or weaken the claim. If the retraction is itself the topic of discussion, cite both the original and the retraction notice explicitly.

**Lesson**: Retraction status is a separate dimension from authenticity. Always check the venue's retraction watch / corrigendum listings.

---

## Example 19 — Fake direct quote (Layer 3: 原文未提及)

**Manuscript text**: As Hinton (2015) put it, "the era of feature engineering is over and the era of representation learning has begun" [8].

**Reference [8]**: Hinton, G. (2015). Real talk; transcript / paper accessible.

**Audit findings**:
- Verbatim string search of the source for "the era of feature engineering is over and the era of representation learning has begun": no hit anywhere in the document.
- Source contains adjacent ideas (e.g., "we should let the network learn its own features") but the quoted string is fabricated.

**Verdict (Layer 3)**: `原文未提及` — fake direct quote. Rationale: "Quoted string not present in source after full-text search; source contains adjacent but distinct phrasing."

**Why severe**: quotation marks claim word-for-word fidelity. A near-quote with substituted words is a content-integrity failure, not a wording difference. **Always do a verbatim string search of the source for any text inside quotation marks.**

**Lesson**: Quote fidelity is checked before paraphrase fidelity. If the manuscript uses quotation marks, the string must appear verbatim or the verdict is `原文未提及`.

---

## Example 20 — Famous-paper field-level micro-error (Layer 1: 字段有误)

**Manuscript reference**:
> [3] Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., Kaiser, L., & Polosukhin, I. (2017). Attention Is All You Need. *Advances in Neural Information Processing Systems*, 31, 5998–6008.

**Audit findings**:
- Paper is real, well-known. Authors and title correct; year correct.
- NeurIPS volume number wrong: 2017 proceedings is volume 30, not 31. (Volume 31 corresponds to NeurIPS 2018.)
- Page range: verify against the actual proceedings; off-by-N drift is common.

**Verdict (Layer 1)**: `字段有误（卷号）`. If page range is also wrong: `字段有误（卷号、起止页）`.

**Why this matters even though the paper is famous**: a wrong volume number indicates the bibliography was generated by something that pattern-matched canonical references without verifying — exactly the LLM-fabrication signal that motivates this audit. Treat micro-errors on famous papers as a tell that the rest of the bibliography needs harder scrutiny.

**Lesson**: Famous papers are *more* likely to have field-level micro-errors in LLM-generated bibliographies, not less, because their canonical fields are guessable but not always correct.
