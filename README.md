# 意思決定エピソード分類手順の方法論的提案

研究2の作業リポジトリです。軍事的な指揮権限を企業へ移植するのではなく、指揮官－幕僚システムを発見的レンズとして限定利用し、意思決定エピソード内の権限・影響・支援・実行を記録する方法を検討します。

> **状態：査読指摘を反映した方法論的提案の作業版**
>
> 査読指摘を受け、完成した概念理論ではなく方法論的提案として再構成し、エピソード境界、実質的影響の記録、境界事例、出力項目、レビュー・パイロット手順を明示しました。証拠クラスと影響機序を分離した暫定ガイド v0.2 を作成しています。FM 6-0（2014年刊、2015/2016年変更）の限定された根拠段落は確認済みですが、構造化文献レビュー、競合理論との比較、引用監査、分類規則の検証、PDF生成・表示確認は未完了です。実資料コーパスと独立評価者がないため、実証パイロットは実施していません。

## 正式成果物候補

- Markdown：[`manuscript/指揮幕僚機能に基づく組織的意思決定支援の概念モデル.md`](manuscript/指揮幕僚機能に基づく組織的意思決定支援の概念モデル.md)
- PDF：未生成
- 図版：[`figures/`](figures/)
- 暫定分類ガイド：[`conceptual_model/coding_guide_v0.2.md`](conceptual_model/coding_guide_v0.2.md)
- 構造化文献レビュー案：[`literature_review/search_strategy.md`](literature_review/search_strategy.md)
- 上位研究プログラム原本（ユーザー提供・無変更保存）：[`research_plan/research_program_command_staff_agile_detailed_v2.md`](research_plan/research_program_command_staff_agile_detailed_v2.md)
- 研究計画：[`research_plan/research_plan_v2.md`](research_plan/research_plan_v2.md)
- 概念モデル定義：[`conceptual_model/model_definition.md`](conceptual_model/model_definition.md)
- 文献監査：[`review_notes/citation_audit.md`](review_notes/citation_audit.md)
- ゼロベース査読記録：[`review_notes/zero_based_review_2026-11-30.md`](review_notes/zero_based_review_2026-11-30.md)

## 図版

- [図1：指揮官－幕僚システムの機能的抽象化（PNG）](figures/図1_指揮官幕僚システムの機能的抽象化.png)（編集元：[SVG](figures/図1_指揮官幕僚システムの機能的抽象化.svg)）
- [図2：意思決定エピソードの機能配置を記述する診断枠組み（PNG）](figures/図2_意思決定権限と意思決定支援機能の概念モデル.png)（編集元：[SVG](figures/図2_意思決定権限と意思決定支援機能の概念モデル.svg)）
- [図3：軍事領域から知識労働組織への再文脈化手順（PNG）](figures/図3_軍事領域から知識労働組織への再文脈化モデル.png)（編集元：[SVG](figures/図3_軍事領域から知識労働組織への再文脈化モデル.svg)）

## 作業規則

- Markdownを論文本体の正本とし、PDFは確定稿から生成します。
- 軍事組織と知識労働組織の制度的・倫理的差異を維持し、対応づけるのは機能に限ります。
- PMOやAgile CoEを一枚岩の役割として扱わず、実際の機能・権限配置で記述します。
- 文献情報の存在確認と、文献が本文の主張を支持するかの確認を分けます。
- 論文の論証・文献確認・方法の透明性・限界の明示は、修士論文相当の品質を目安にします。未実施の文献レビューや実証を実施済みとして記述しません。
- VS Codeの「file changed」確認が表示され、「Keep」を選べる場合は、状況に応じて確認を待たずに選択して構いません。変更を破棄する選択肢は、明示的な依頼がない限り選びません。
- GitHub非公開リポジトリ：[saoyagi01/research-02-command-staff-decision-support](https://github.com/saoyagi01/research-02-command-staff-decision-support)。ローカルの`main`は`origin/main`を追跡します。
- commitメッセージは原則日本語とし、commit後にremoteと対象ブランチを確認してpushします。

## PDF生成

前回論文で使用したMarkdown PDF Plus拡張（2.0.0）とA4・20 mm余白・日本語フォント指定のCSSを踏襲する予定です。再現可能な出力コマンドとPDFの実表示確認を確定するまでは、PDF成果物を作業完了扱いにしません。
