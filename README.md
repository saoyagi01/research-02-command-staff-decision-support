# 意思決定エピソード分類手順を評価する研究プロトコル

研究2の作業リポジトリです。軍事的な指揮権限を企業へ移植するのではなく、指揮官－幕僚システムを発見的レンズとして限定利用し、意思決定エピソード内の権限・影響・支援・実行を記録する方法を検討します。

> **状態：最新査読判定 Major Revision。方法開発・評価研究のStudy Protocolとして再構成中の作業版**
>
> 実証結果を報告する論文ではなく、実証前のStudy Protocolとして位置づけています。九つの研究フェーズ、現時点で固定する事項と後続で固定する事項、資料コーパス選定計画、評価者要件、標本数・指標・閾値の選択規則、変更管理、登録・公開方針、Declarations（暫定）を追記し、証拠カテゴリーを「過程関連証拠」へ改称して分類ガイドをv0.4にしました。公開本文を確認できた予備的レビューを加えましたが、組織理論と分析単位に関する中核文献は未確認で、一部の設計判断は「根拠未確認（暫定）」です。D5の証拠カテゴリー変更条件、D9の境界ロバストネス確認位置づけを追加し、PEP 572/621/8107を候補事例として確認しました。F1000Researchを候補投稿先、OSFを登録候補として確認しましたが、いずれも採用確定ではありません。構造化文献レビュー、同一事例での既存手法比較、実資料コーパスによるパイロット、独立評価者による一致確認は未実施です。投稿先の選定、事前登録、倫理審査要否の判定、第二評価者の確保も未完了で、実証結果は主張していません。

| 原稿の版 | 分類ガイド | 備考 |
|---|---|---|
| 0.9.2 | v0.4 | Study Protocolへ再構成（コミット`e1442ad`） |
| 0.9.3 | v0.4 | 予備的文献レビューと選択規則を追加。ガイドは変更なし |
| 0.9.4 | v0.4 | PEP公開事例、F1000Research投稿要件、OSF登録候補を確認して記録。ガイドは変更なし |
| 0.9.5 | v0.4 | D5の改訂条件とD9の境界ロバストネス位置づけを追加。PEP 572/621/8107を候補事例として記録 |

## 正式成果物候補

- Markdown：[`manuscript/指揮幕僚機能に基づく組織的意思決定支援の概念モデル.md`](manuscript/指揮幕僚機能に基づく組織的意思決定支援の概念モデル.md)
- PDF：未生成
- 図版：[`figures/`](figures/)
- 暫定分類ガイド：[`conceptual_model/coding_guide_v0.4.md`](conceptual_model/coding_guide_v0.4.md)
- 投稿先要件の確認表：[`submission/venue_requirements.md`](submission/venue_requirements.md)
- 構造化文献レビュー案：[`literature_review/search_strategy.md`](literature_review/search_strategy.md)
- 予備的文献レビュー（確認済み文献、設計判断との対応、未確認の手がかり）：[`literature_review/preliminary_review.md`](literature_review/preliminary_review.md)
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
