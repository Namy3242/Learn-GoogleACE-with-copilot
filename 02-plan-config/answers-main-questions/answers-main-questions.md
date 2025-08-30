# 02 設計と構成 1〜30問 解答・解説

対象: `use-cases.md` の番号付き 1〜30 問 (S問題除く)

| # | 正解 | 解説 |
|---|------|------|
|1|B|プロダクト毎にプロジェクト分離 + 共通親フォルダで監査ロール継承。ラベルのみでは IAM 境界分離不可。|
|2|C|外部IP禁止は Org Policy を本番階層へ。Firewall/IAM では作成自体阻止不可。|
|3|A|`gcp.resourceLocations` Org Policy で許可リージョン限定。|
|4|B|Billing Budget 閾値通知が課金使用量ベースで最適。|
|5|B|最小権限は対象バケット資源に objectViewer。組織やプロジェクト全体不要。|
|6|B|職務分離: Build/Infra 等で SA 分離し最小ロール付与。|
|7|C|データセット単位 dataViewer + 期限管理が最小権限/撤去容易。|
|8|B|標準命名/必須キー定義 + Asset Inventory で欠落検出が第一歩。|
|9|B|即時キー無効化/再生成 + 中期的に鍵レス(WIF)へ。|
|10|B|Admin Activity Audit Logs に構成変更操作が記録。|
|11|A|Publish にはトピック IAM へ publisher 追加。|
|12|B|対象データセットで CMEK 指定 + Org Policy enforce 範囲限定。|
|13|A|本番/開発を別プロジェクト化しフォルダで統制。|
|14|B|管理/調整ロールと閲覧ロール分離。|
|15|B|Custom VPC + 事前 CIDR 設計。Auto mode は意図 CIDR に不向き。|
|16|B|ロール追加操作は Admin Activity Logs。BigQueryへ出力で集計。|
|17|B|フォルダレベル一時 override が最小影響で容易に戻せる。|
|18|B|限定的な folderCreator 権限 + ガバナンス。|
|19|B|Cloud Asset Inventory でリソース横断検索。|
|20|A|Billing Export + ラベル適用率分析で短期改善。|
|21|B|Recommender による過剰権限可視化とカスタムロール提案。|
|22|B|コード/スクリプトで一括付与し再現性確保。|
|23|A|資産/権限は Asset Inventory、コストは Billing Export。|
|24|A|Asset Inventory の時点復元照会で権限/階層差分確認。|
|25|A|Budget 通知を Pub/Sub 連携し Monitoring 側に統合。|
|26|B|期間限定 override + 承認ワークフロー + 自動リバートが安全。|
|27|A|state と実リソース差分 (Asset) でドリフト検知。|
|28|A|BigQuery Billing Export で週次クエリ集計。|
|29|A|Scheduler + Function で TTL ラベル等判定し削除。|
|30|B|計画/段階/plan レビュー/小分割でリスク低減。|

## 復習優先
- Org Policy vs IAM 境界 (Q2,3,17,26)
- ラベル/コスト配賦 (Q8,20,25,28)
- Asset Inventory / Audit Logs 活用 (Q10,16,19,24,27)

S問題解答: `../answers-service-selection/answers-service-selection.md`
