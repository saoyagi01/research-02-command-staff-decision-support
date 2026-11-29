# 予備的文献レビュー（プロトコル提出前）

## 位置づけ

この文書は、Study Protocolの科学的合理性を示すために、プロトコル提出前に実施した**予備的**文献確認の記録である。Phase 1の構造化文献レビューの代わりではなく、(1) 研究の合理的根拠、(2) 設計判断に対応する既存文献の有無、(3) 検索対象の設定を確認するために行った。分類軸や設計判断を事後的に正当化するための選択的な引用を避けるため、**確認できなかった文献と、根拠が確認できていない設計判断も同じ表に残す**。

- 確認日：2026-11-30。確認は公開されているウェブ上の本文に限る。
- 「確認済み」は、本文の該当箇所を読み、下記の主張を直接確認したことを指す。論文全体を精読したことは意味しない。
- 全文を読めなかった文献は「未確認の手がかり」とし、本文の根拠として引用しない。
- PDFは第三者のテキスト抽出サービス（`r.jina.ai`）経由で公開PDFの本文を取得した。内部資料や個人情報は送っていない。

## 確認済み文献と確認した主張

| ID | 文献 | 確認範囲 | 確認した主張（言い換え） | 本稿での用途と限界 |
|---|---|---|---|---|
| L1 | Collier, D. (2011). Understanding process tracing. *PS: Political Science & Politics*, 44(4), 823–830. https://doi.org/10.1017/S1049096511001429 | 出版社ページの本文の前半（Descriptive inference、Causal inference の冒頭〜hoop testsの手前）。後半は未読 | プロセストレーシングは、記述的推論と因果推論の基礎となる診断的証拠を見つけることを要する。記述の側面は、変化や順序の観察ではなく、特定時点の的確な「スナップショット」から始まる。因果推論の道具としては、出来事や状況の時間的な展開に焦点を当てる | 研究方法としてのProcess Tracingと、本ガイドの記録カテゴリー（過程関連証拠）を区別する根拠。方法そのものの全体評価ではない |
| L2 | Artstein, R., & Poesio, M. (2008). Inter-coder agreement for computational linguistics. *Computational Linguistics*, 34(4), 555–596. https://doi.org/10.1162/coli.07-034-R2 | 第1節、2.1、2.2、2.6.1（Krippendorffのα）の本文 | (a) データが信頼できるのは、研究目的に応じた程度で評価者がカテゴリー付与に一致するとき。信頼性は妥当性の前提だが、高い一致は妥当性を保証しない。(b) 「許容される一致水準」には議論がある。(c) 偶然一致の計算方法（評価者別の周辺分布か、プールした分布か）の違いにより、同じデータでも一致値が受容閾値の異なる側に入り得るため、両方の報告が推奨されたという議論がある。(d) αは距離関数の選択で多様なラベルに適用できるが、ラベルが集合の場合、集合間の距離の測り方によって同じデータでもα値が変わり、解釈が難しくなる | 一致指標を事前指定する理由、閾値を単純な合否としない理由、複数選択ラベルの扱いを事前規定する理由。計算言語学の注釈研究であり、組織研究への直接の妥当性根拠ではない |
| L3 | Krippendorff, K. (2011). *Computing Krippendorff's alpha-reliability*. Annenberg School for Communication, University of Pennsylvania（2013年9月13日に文献更新）. https://www.asc.upenn.edu/sites/default/files/2021-03/Computing%20Krippendorff%27s%20Alpha-Reliability.pdf | 文書の冒頭〜名義データの計算例（A〜C節）。D〜E節は一部のみ | αは任意の数の観察者、任意のカテゴリー数、名義・順序等の測定水準、欠測データ、大小の標本に適用できる。1が完全な信頼性、0が偶然水準。1変数ずつ評価する | 単一名義ラベルの主指標候補とする根拠。実際の指標は第6.3節の規則で選ぶ |
| L4 | Moher, D., Shamseer, L., Clarke, M., Ghersi, D., Liberati, A., Petticrew, M., Shekelle, P., Stewart, L. A., & PRISMA-P Group. (2015). Preferred reporting items for systematic review and meta-analysis protocols (PRISMA-P) 2015 statement. *Systematic Reviews*, 4, 1. https://doi.org/10.1186/2046-4053-4-1 | Abstract、Background、Terminology、Scope の本文 | プロトコルは、レビュー開始前に計画を記録することで、実施の一貫性、説明責任、透明性を高め、データの抽出・利用における恣意性を減らす。公開されたプロトコルは、完成したレビューでの計画からの逸脱と選択的報告の検出を可能にする。登録（PROSPERO）は計画を事前に公開する。チェックリストは主に保健医療の系統的レビュー向けだが、他のレビュー型でも「必要に応じて」使うことが推奨されている | Phase 1のレビュー・プロトコル、事前登録、逸脱報告を設計する根拠。保健医療向け指針であり、本稿の分類評価研究へそのまま適用できるとは主張しない |
| L5 | Nosek, B. A., Ebersole, C. R., DeHaven, A. C., & Mellor, D. T. (2018). The preregistration revolution. *PNAS*, 115(11), 2600–2606. https://doi.org/10.1073/pnas.1708274114 | Abstractと冒頭〜「Mental constraints」節の途中まで | 事前登録は、結果を観察する前に研究質問と分析計画を定めること。予測と事後的説明を区別し、後知恵バイアスによる事後説明の過信を防ぐ。既存データの場合を含む実務的方策も論じられている（要旨による。本文は未読） | 計画の事前固定と、固定後の変更管理を設計する根拠。後半は未読のため、個別の運用手順は引用しない |
| L6 | Center for Open Science. *Registered Reports*. https://www.cos.io/initiatives/registered-reports （2026-11-30閲覧） | ページ本文の冒頭部 | Registered Reportsは、データ収集前に査読を行う出版形式。質の高いプロトコルは、登録した方法に従う限り仮受理される。受理されたStage 1プロトコルはOSF Registryで登録できる | 投稿類型と登録の選択肢を整理する根拠。投稿先の個別要件の確認ではない |
| L7 | Gräßler, I., Thiele, H., Grewe, B., & Hieb, M. (2022). Responsibility assignment in systems engineering. *Proceedings of the Design Society: International Design Conference – DESIGN 2022*, 1875–1884（10頁）. https://doi.org/10.1017/pds.2022.190 | 第1〜2節および第3節の冒頭 | RACI（Responsible, Accountable, Consulted, Informed）は、業務の関与者の役割と責任を可視化するのに一般に使われる。各タスクの説明責任者（A）は1名とすべきだと整理され、小規模チームでは同一人物がRとAを兼ねることがある。支援（S）等を加えた変種がある。役割と、その役割を担う人は別であり、一人が複数の役割を持ち得る。責任の割当は工程と成果物に基づく | 比較対象となる既存手法（RACI型）の特徴を記述する根拠。二次的な説明であり、RACIの原典（Costello 2012等）は未確認。権限と実質的影響の区別をRACIが記録できるかは、本稿の比較で確認する課題 |
| L8 | Feltus, C., Petit, M., & Dubois, E. (2009). Strengthening employee's responsibility to enhance governance of IT: COBIT RACI chart case study. *Proceedings of the 1st ACM Workshop on Information Security Governance (WISG '09)*, 23–32. https://doi.org/10.1145/1655168.1655174 （参照したのは大学リポジトリのプレプリント版） | 要旨と第1節、第2節の冒頭 | 責任に関わる各種フレームワークは固有の責任モデルを含み、責任の概念要素について共通の合意はまだ存在しないと論じる | 責任配置の枠組み間で概念が揃っていないことを示す手がかり。プレプリントで、IT統治の文脈であり、組織全般に一般化しない |
| L9 | Moe, N. B., Šmite, D., Paasivaara, M., & Lassenius, C. (2021). Finding the sweet spot for organizational control and team autonomy in large-scale agile software development. *Empirical Software Engineering*, 26(5), Article 101. https://doi.org/10.1007/s10664-021-09967-3 | 第1節（Introduction）の本文 | 大規模アジャイル開発では、意思決定の所在が分散し、チーム間の調整や責任の所在、意思決定構造が未解決の課題として挙げられている。自律チームの権限は、プロジェクトと文脈に応じて調整する必要がある | PMO・Agile CoE等の文脈で、権限・責任・調整を意思決定単位で記録する必要を検討する背景。ソフトウェア開発の事例研究であり、分類手順の根拠ではない |
| L10 | Python Software Foundation. (2026). PEP 1 and PEP 13. https://peps.python.org/pep-0001/ ; https://peps.python.org/pep-0013/ | ページ本文（PEPの目的、ワークフロー、権限、改訂、評議会） | PEPは、提案者、スポンサー、PEP-Delegate、編集者、議論・改訂履歴、採否権限者を文書上区別し、撤回・更新可能な公開設計提案として管理される。これにより、正式な提案権限と、意見形成・提案支援・最終的な採否権限を追跡できる公開事例候補となる | 候補コーパスの可否を検討する実在資料の候補。個々のPEPの記録充足や、影響の証拠としての利用適合は未確認 |
| L11 | F1000Research. (n.d.). Guidelines for Article Preparation for Submission: Study Protocols. https://f1000research.com/for-authors/article-guidelines/study-protocols | Study Protocolガイドラインの本文（Criteria、Main Sections、Data、Ethics、Reporting Guidelines等） | Study Protocolは任意の研究デザインであり、provisional study designsも可とする。英語原稿、合理的根拠、詳細なプロトコル、標本、分析計画、倫理、データ公開、著者貢献等を求める。臨床試験以外は本分類研究と直接比較しない。 | 候補投稿先としての適合候補を確認。投稿先未選定 |
| L12 | Center for Open Science. OSF Registrations & Preregistrations help. https://help.osf.io/article/330-welcome-to-registrations | 登録・事前登録の説明 | 事前登録はデータ収集・分析の開始前にタイムスタンプ付きの読み取り専用計画を公開すること。登録にはテンプレート、更新、プライバシー設定、エンバーゴ、永続URLがある | 事前登録の運用を候補として定義。登録先は未確定 |
| L13 | Python Software Foundation. PEP 572、621、8107。https://peps.python.org/pep-0572/ ; https://peps.python.org/pep-0621/ ; https://peps.python.org/pep-8107/ | PEP本文（作成者、議論、反対案、採否記録、選挙方式・候補・結果） | 複数の公開意思決定事例は、提案、提案者、議論、競合案、採否記録、実行後の修正履歴を異なる形で残す。PEP 8107は候補者、選挙期間、投票方式、結果まで記録する | 候補コーパスの実施可能性確認に使用。個別事例がすべての適格基準を満たすかは未確認 |

## 設計判断と根拠の対応

| 設計判断 | 確認済みの根拠 | 根拠の状態 |
|---|---|---|
| D1 意思決定エピソードを分析単位とする | PEP 1/13は提案・審議・採否という公開記録例を示す（実例候補のみ） | **一般理論の根拠は未確認**。意思決定過程・組織エピソードの文献（Mintzberg et al., 1976; Langley, 1999等）の全文確認が必要 |
| D2 正式権限と実質的影響を分ける | PEP 1/13は提案支援と最終的な採否権限を区別する（実例候補のみ）。Moe et al. (2021)は権限と調整の文脈を示す | **一般理論の根拠は未確認**。Aghion & Tirole (1997) の全文確認が必要 |
| D3 支援と実行を分けて記録する | L7（RACIはR・A・C・I・Sを区別する） | 部分的。既存手法が役割を区別する例を確認。支援と実行の区別が必要である理論的根拠は未確認 |
| D4 一人の主体に複数の機能を併記する | L7（一人が複数の役割を持ち得る） | 部分的（二次的な説明） |
| D5 影響の証拠を名義的・非排他的な記録カテゴリーとする | L1（Process Tracingとの混同回避） | カテゴリー設計そのものの根拠は**未確認**。暫定的な設計判断。命名の混同回避のみL1で支持 |
| D6 未評価・欠測・不明・係争中を区別する | L3（欠測データを扱える一致指標） | 部分的。欠測の扱いのみ。四区分の妥当性は未確認 |
| D7 独立分類と一致評価を行う | L2、L3 | 確認済み（計算言語学・内容分析の文脈） |
| D8 複数選択ラベルの一致方法を事前に指定する | L2（集合ラベルでは距離の取り方でα値が変わる） | 確認済み |
| D9 境界感度分析を行う | なし | **根拠未確認**。暫定的な設計判断 |
| D10 事前登録と変更管理 | L4、L5、L6、L12 | 確認済み（保健医療・心理学等の文脈とOSFの登録運用。本稿の分野への適用は設計判断） |
| D11 既存手法（RACI型等）との同一事例比較 | L7、L8 | 部分的。比較対象の候補とその概念の不統一を確認。RAPID、意思決定ログ、権限表の原典は未確認 |

## 未確認の手がかり（本文の根拠として引用しない）

| 文献 | 未確認の理由 | 次の作業 |
|---|---|---|
| Aghion, P., & Tirole, J. (1997). Formal and real authority in organizations. *Journal of Political Economy*, 105(1), 1–29. https://doi.org/10.1086/262063 | 出版社はCAPTCHAで遮断。Harvard DASHの公開PDFは429（アクセス過多）で取得できなかった | 別の時点または図書館経由で全文を確認し、D2の根拠として主張単位で確認する |
| Galbraith, J. R. (1974). Organization design: An information processing view. *Interfaces*, 4(3), 28–36. https://doi.org/10.1287/inte.4.3.28 | 公開本文なし（有料） | 図書館経由で確認 |
| Malone, T. W., & Crowston, K. (1994). The interdisciplinary study of coordination. *ACM Computing Surveys*. https://doi.org/10.1145/174666.174668 | ACMページが403／CAPTCHA。抄録のみ確認済み（探索ログ）。巻号・頁は未確認 | 全文を確認し、調整と依存関係の記述の根拠を確認 |
| Mintzberg, H., Raisinghani, D., & Théorêt, A. (1976). The structure of “unstructured” decision processes. *Administrative Science Quarterly*. https://doi.org/10.2307/2392045 | 公開本文なし（有料）。巻号・頁は未確認 | 図書館経由で確認し、D1の根拠を確認 |
| Langley, A. (1999). Strategies for theorizing from process data. *Academy of Management Review*. https://doi.org/10.5465/amr.1999.2553248 | 公開本文なし（有料）。巻号・頁は未確認 | 図書館経由で確認し、D1・D9の根拠を確認 |
| Hobbs, B., & Aubry, M. (2007). *Project Management Journal*, 38(1). https://doi.org/10.1177/875697280703800108 | 抄録のみ確認済み | 全文確認 |
| Moher et al. 以外のStudy Protocol報告指針（SPIRIT 2013等）、RAPID（Rogers & Blenko）、Hayes & Krippendorff (2007)、Costello (2012) | 今回は取得していない | Phase 1の検索で取得し確認 |

## 結論と次の作業

予備的確認の結果、D3・D4・D6・D11は部分的に、D7・D8・D10は確認済みの根拠を得た。PEP資料はD1の候補コーパスを示し、提案・審議・採否の記録を具体化する実例候補を提供するが、意思決定エピソードを一般的な分析単位として支持する理論的根拠にはならない。D2はPEPの権限・支援・採否の区別を示す実例候補を与えるが、正式権限と実質的影響を分離する一般理論は未確認である。したがってD1・D2は原則として未確認のまま、F1000Researchは候補投稿先として確認し、OSFは登録方法の候補として確認した。D5・D9は、**確認済みの根拠がない暫定的な設計判断**である。したがって、本稿はこれらを研究質問に対する既存研究の結論として扱わず、Phase 1と本文の2.4節で「根拠未確認」と明示する。この文書は、組織理論と分析単位に関する中核文献（Aghion & Tirole、Galbraith、Malone & Crowston、Mintzberg et al.、Langley 等）を、著者が全文へアクセスできる経路で確認するまで、完成したと扱わない。
