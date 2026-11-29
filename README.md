# 意思決定エピソード分類手順の方法論的提案

研究2の作業リポジトリです。軍事的な指揮権限を企業へ移植するのではなく、指揮官－幕僚システムを発見的レンズとして限定利用し、意思決定エピソード内の権限・影響・支援・実行を記録する方法を検討します。

> **状態：最新査読判定 Major Revision。指摘を反映中の方法論的提案の作業版**
>
> 現稿は検証前の評価プロトコルです。中心RQをプロトコル論文に整合させ、番号付き証拠クラスを非排他的な名義カテゴリーへ変更し、複合エピソード、境界確信度、倫理・情報管理を追記しています。日本の防衛研究機関の公表資料も任意の探索対象に加えましたが、全文と研究上の関連性を確認できた資料に限って採用し、無理に参考文献へ加えません。構造化文献レビュー、同一事例での既存手法比較、実資料コーパスによるパイロット、独立評価者による一致確認は未実施です。実資料コーパスと独立評価者がないため、実証結果は主張していません。

## 正式成果物候補

- Markdown：[`manuscript/指揮幕僚機能に基づく組織的意思決定支援の概念モデル.md`](manuscript/指揮幕僚機能に基づく組織的意思決定支援の概念モデル.md)
- PDF：未生成
- 図版：[`figures/`](figures/)
- 暫定分類ガイド：[`conceptual_model/coding_guide_v0.3.md`](conceptual_model/coding_guide_v0.3.md)
- 構造化文献レビュー案：[`literature_review/search_strategy.md`](literature_review/search_strategy.md)
- 上位研究プログラム原本（ユーザー提供・無変更保存）：[`research_plan/research_program_command_staff_agile_detailed_v2.md`](research_plan/research_program_command_staff_agile_detailed_v2.md)
- 研究計画：[`research_plan/research_plan_v2.md`](research_plan/research_plan_v2.md)
- 概念モデル定義：[`conceptual_model/model_definition.md`](conceptual_model/model_definition.md)
- 文献監査：[`review_notes/citation_audit.md`](review_notes/citation_audit.md)
- 前回のゼロベース査読記録（旧稿対象）：[`review_notes/zero_based_review_2026-11-30.md`](review_notes/zero_based_review_2026-11-30.md)
- 最新Major Revisionへの改訂・未完了事項：[`review_notes/revision_log.md`](review_notes/revision_log.md)／[`review_notes/self_review.md`](review_notes/self_review.md)

## 図版

- [図1：指揮官－幕僚システムの機能的抽象化（PNG）](figures/図1_指揮官幕僚システムの機能的抽象化.png)（編集元：[SVG](figures/図1_指揮官幕僚システムの機能的抽象化.svg)）
- [図2：意思決定エピソードの分類・記録項目（PNG）](figures/図2_意思決定権限と意思決定支援機能の概念モデル.png)（編集元：[SVG](figures/図2_意思決定権限と意思決定支援機能の概念モデル.svg)）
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
