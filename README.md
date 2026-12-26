# 工学論文の投稿前チェック用スキル

自分で書いた論文を投稿前に読み直すための AI スキルです。日本語、英語、日英混在の原稿に対応します。標準設定では、指摘は日本語で、修正文案は原文の言語で提示します。

## 使い方

1. [配布用ZIP](https://github.com/satoshimorita-oss/engineering-paper-review/raw/refs/heads/main/engineering-paper-review.zip) をダウンロードして展開します。
2. Codex の場合は、SKILL.md を含む engineering-paper-review フォルダを ~/.agents/skills/ に置き、必要に応じて再起動します。
3. 自分の原稿（PDF、Word、LaTeX、Markdown）を添えて、次のように依頼します。

> engineering-paper-review で論文全体を確認してください。重要な指摘から順に、該当箇所と根拠を示してください。

> engineering-paper-review で第3章の感度式を確認してください。特に符号と単位に注目してください。

## 確認する内容

- 研究の目的や新規性、主張と根拠の対応
- 数式の導出、記号の定義、次元や単位
- 図表と本文の整合性、引用元が記述を裏付けているか
- 追加の解析や実験が主張を支えるために必要か

原稿は明示的に依頼しない限り編集しません。閲覧できない文献や判読できない数式は未確認として記録します。指摘の採否は著者が判断してください。機密情報の取り扱いは所属先や投稿先の規定に従ってください。

## English documentation

# engineering-paper-review

Reusable review skill for engineering academic manuscripts.

## Installation
Copy the `engineering-paper-review` folder into your agent's skills directory (for Codex, typically `~/.agents/skills/`; on Windows `%USERPROFILE%\.agents\skills\`). Restart or reload the agent if necessary. Other agent platforms may use a different skills path.

## Example requests
- `Use engineering-paper-review to review the entire attached manuscript for technical validity and argument consistency. Output the review report and revision proposals in Japanese.`
- `Use engineering-paper-review to review only Sections 3.2–3.4, especially sensitivity derivations, units, and notation. Do not modify the original.`

## Limits
Review quality depends on accessible manuscript content and supporting materials. The skill does not independently prove a theorem or verify numerical results without sufficient inputs.

## Language settings
Japanese and English manuscripts are supported, including mixed-language papers. Defaults: automatic manuscript language detection, Japanese review reports, and revisions in the original manuscript language. Override with `review_language=en` or `bilingual`, and `revision_language=ja` or `en`. See `references/bilingual-style-guide.md`.


### v1.3 full-review default
The first review of a submitted manuscript is exhaustive: all sections, equations, figures, tables, references, and appendices. It reports justified valid assessments as well as problems and explicitly tracks items not verifiable. Journal-specific formatting is excluded unless requested. For long manuscripts the report may be delivered in labeled installments without pretending the whole review is finished.


## v1.3 strict audit
Mandatory: actual visual inspection of every figure/table, rigorous per-equation derivation and adjacent explicit definitions of all symbols, global symbol collision registry, external verification of every reference and citation occurrence. Use `references/strict-audit.md` and `templates/audit-registers.md`. Report blocked items separately; never claim full verification with unresolved coverage.

## v1.5
Academic publication adequacy is the primary standard. NASA V&V guidance is optional technical background, not a mandatory publication checklist. Additional analyses and experiments must be justified by specific material claims; optional research extensions are separated from required corrections. All v1.3 strict manuscript audits and justified positive assessments remain mandatory. See SKILL.md and references/engineering-rigor.md.
