# Report Template

Use this exact structure for every audit report. Adapt only the heading language (Chinese vs English) to match the manuscript's primary language. Keep all sections in order; do not omit any.

## Section 〇 — 审计前置披露 / Preflight Disclosure

State at the top of the report, before any per-item verdicts, in plain language:

- **Retrieval tools available**: name each — Crossref, Semantic Scholar, OpenAlex, doi.org resolver, Google Scholar, PubMed, arXiv, CNKI / 万方, web fetch, full-text retrieval, none. Do not say "tools available" abstractly; enumerate.
- **Full-text access**: paywalled PDFs reachable / abstract-only / metadata-only / nothing. Be specific about which publishers / databases.
- **Bibliography completeness**: present? numbered or alphabetized? complete? any obviously missing entries?
- **Citation-mapping clarity**: any ambiguous markers, unmappable footnotes, or dangling references? List counts.
- **Hard rule reminder**: if no external retrieval is available, no positive verdict (`真实` / `对应正确` / `完全一致` / `大致一致`) appears anywhere in this report. Repeat this in plain language so the reader cannot miss it.

## Section 一 — 参考文献真实性核查 / Reference Authenticity

Single table, one row per bibliography entry:

| # | 文献条目 / Entry | Layer 1 判定 / Verdict | 证据 / Evidence (DOI/URL) | 搜索日志 / Search log | 字段问题 / Field issues | 结构性标签 / Structural tag |
|---|------------------|------------------------|---------------------------|-----------------------|--------------------------|------------------------------|
| 1 | (author + year + first 4–8 title words) | 真实 / 字段有误 / 疑似虚构 / 无法核实 | 10.xxxx/yyyy (resolved to listed paper) | Crossref: hit; OpenAlex: hit; doi.org: resolves; venue page: TOC hit | — / 年份 / DOI 指向另一篇 / 卷号 | — / 撤稿或更正 / 版本不一致 |

**Rules for the reference table:**
- Every `真实` row requires a non-empty Evidence column **and** a search-log entry showing ≥ 2 indexes plus DOI resolution (where a DOI is given).
- Every `字段有误` row must list the specific wrong field(s) and the corrected value retrieved from the index.
- Every `疑似虚构` row must show a complete-miss search log (Crossref + ≥ 1 alternative + DOI-resolution attempt + venue page + relevant domain index).
- Every `无法核实` row must say *why* coverage was incomplete (which DBs were unreachable, which venues unindexed, which language barriers blocked verification).
- Structural-tag column: leave blank (`—`) unless the entry triggers a Structural / Mapping verdict (`撤稿或更正`, `版本不一致`).

## Section 二 — 正文引用核查 / In-text Citation Audit

For each in-text citation, write a self-contained block. **Co-cited markers expand to one block per cited reference; do not collapse.** A sentence with multiple atomic claims gets per-claim Layer 3 verdicts inside the block.

### 引用 #N — 位置 / Location: 第 X 段 / 第 Y 句 (or `§ heading`, page p)

- **正文主张 / Claim (verbatim)**: "…" *(verbatim quote of the surrounding sentence, ≤ 50 words)*
- **原子主张 / Atomic claims**:
  - C1: …
  - C2: …
  - C3: …
- **被引文献 / Cited reference**: [N] author, year, title (short form). For co-citations, repeat the block per reference and label as `引用 #N-a`, `#N-b`, etc.
- **Checked sources / 已检索来源**: list each external source actually queried for *this* citation (Crossref, Semantic Scholar, doi.org, publisher site, retrieved PDF, Google Scholar, etc.). If no external retrieval was available, write `无 / none`.
- **Access status / 访问状态**: `full text` / `abstract only` / `TOC only` / `metadata only` / `nothing`.
- **Checked location / 已查证位置**: which section / page / figure / table / line range of the source was actually opened (e.g., "abstract; Methods §3.2; Table 2; pp. 1738–1740"). If access is metadata-only, write `仅元数据`.
- **结构性 / Structural**: `<Layer 0 label or —>` — one-sentence rationale (`引用群部分支持` / `复合主张部分支持` / `二手转引` / `撤稿或更正` / `版本不一致` / `引用目标不明` / `悬空引用`). For citation clusters list per-reference verdicts; for compound claims list per-claim verdicts.
- **对应性 / Correspondence (Layer 2)**: `<label>` — rationale citing topic / scope / evidence type / level-of-generality match. State which dimensions were checked and which (if any) failed.
- **一致性 / Consistency (Layer 3)**: per atomic claim. For each claim list the checklist dimensions checked and which failed (if any):
  - C1: `<label>` — failed dimensions: (e.g., quantity, units). Source quote: "…" — DOI / URL / page.
  - C2: `<label>` — failed dimensions: …. Source quote: "…" — locator.
  - C3: `<label>` — …
- **修订建议 / Revision action**: pick one or more — *remove*, *replace with primary source*, *retrieve full text and re-check*, *weaken claim*, *split claim and cite separately*, *fix field X*, *update DOI*, *flag retraction*, *cite published version instead of preprint*, *resolve ambiguous target*, *add bibliography entry for dangling marker*.

**Rules for citation blocks:**
- The Claim field must be a verbatim quote.
- The Source-quote in each Layer 3 entry must come from the actual source document, not training data. If you cannot retrieve the source, the verdict cannot be `完全一致` or `大致一致` — use `无法核实`.
- Every `完全一致 / 大致一致 / 夸大或弱化 / 与原文相反 / 原文未提及` verdict requires a verbatim source quote with locator.
- For quoted text in the manuscript (anything in quotation marks), confirm the exact string appears in the source. If it does not, the Layer 3 verdict is `原文未提及` and the rationale must say "fake direct quote".

## Section 三 — 汇总 / Summary

Provide each of these elements:

- **参考文献统计 / Reference counts**: total = X; 真实 = a, 字段有误 = b, 疑似虚构 = c, 无法核实 = d. Plus structural overlays: 撤稿或更正 = e, 版本不一致 = f.
- **引用统计 / Citation counts**: total = Y; 无问题 = …; 有问题 = …; distribution by problem type.
- **高风险条目 / High-risk shortlist** — split into two parts to preserve the layer distinction (do not say "citation flagged as 疑似虚构"; that label belongs to bibliography entries, not in-text citations):
  - **参考文献层 / Reference-level (bibliography entries)**: list every entry tagged `疑似虚构`, `字段有误（DOI / 年份 / 卷号 / …）`, `撤稿或更正`, or `版本不一致`. For each, a one-line editor-actionable note.
  - **正文引用层 / Citation-level (in-text citations)**: list every citation tagged `张冠李戴`, `与原文相反`, `夸大或弱化`, `原文未提及`, `二手转引`, `引用群部分支持`, `复合主张部分支持`, `悬空引用`, or `引用目标不明` (and any citation whose Layer 3 contains a fake direct quote). For each, a one-line editor-actionable note.
- **修订建议 / Revision actions**: per item — remove / replace / weaken / add caveat / fix field / retrieve and re-check / split compound claim / resolve ambiguity / cite published version. Do not invent generic advice; tie each suggestion to a specific item ID.
- **审计局限 / Audit limits**: list everything you couldn't check and why. Be specific: which references were paywalled, which language barriers blocked verification, which markers had ambiguous targets, which databases were unreachable.

## Section 四 — 声明 / Disclosure

End every report with a one-paragraph disclosure containing:

- Which databases / sources were actually queried (Crossref, Semantic Scholar, OpenAlex, PubMed, arXiv, CNKI / 万方, Google Scholar, doi.org, publisher site).
- Which sources were not accessible (paywall list, language barrier, geographical block, tool unavailable in this session).
- Anything in the manuscript the audit explicitly did not cover (figures, supplementary materials, footnotes / endnotes if not pasted, appendix references, in-line URLs to external commentary).
- A reminder that the audit is only as reliable as the access available — for high-stakes work, the user should re-run checks against full-text PDFs they retrieve themselves.

## Tone and length

- Be terse. Each citation block should fit in 8–14 lines (longer than the previous template because of atomic-claim breakdown and the new Checked-sources / Access-status / Checked-location / Revision-action fields).
- Do not editorialize the author's overall scholarship. Stick to per-citation verdicts and an aggregate summary.
- Do not soften clear failures. The point of the audit is to surface problems, not to be polite.
