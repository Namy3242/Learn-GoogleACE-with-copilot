# 02 設計と構成 Use Cases

## UC1: 外部IP禁止ポリシー
Need: セキュリティ基準順守。
Org Policy: `constraints/compute.vmExternalIpAccess` を deny.
Exam: 組織ポリシーはOrg/Folder/Project階層適用。

## UC2: 地域制限
Policy: `constraints/gcp.resourceLocations` -> allow: `in:asia-northeast1,asia-northeast2`
Use: データ越境リスク低減。

## UC3: 請求予算と閾値
Budget: 50, 90, 100% 通知。
Cloud Monitoring アラートと異なる領域 (Billing API)。

## UC4: ラベル運用標準
Keys: env, cost-center, owner, data-class.
Exam: ラベルは課金レポートフィルタリング可。

## UC5: IAM最小権限分析
UserがGCSアクセスのみ要求→ `roles/storage.objectViewer`。Editor渡さない。

## UC6: SA分離
CI用: cloudbuild + deploy
gke-workload: runtime SA (Workload Identity)

## 試験でよくあるシナリオ出題パターン (例)
以下は実際の問題文調に近づけた詳細シナリオ。設問末尾の「最適な対応はどれか?」を想定。

1. 問題文 (リソース階層設計 / 監査継承 / 権限分離): 新規プロダクトライン追加で単一プロジェクト集中が運用/権限衝突を誘発。Goal: (a) セキュリティ部門は横断監査閲覧継続 (Viewer/Logs Viewer) (b) 各プロダクトは他プロダクトへ書込不能 (c) 追加プロダクト時の運用増最小。最小再設計は?
	A. 既存単一プロジェクトを継続しラベルで論理分離
	B. Product ごとに新規プロジェクト作成し共通親フォルダを作成、監査ロールをフォルダ付与
	C. すべての権限を組織レベル Owner に統合
	D. BigQuery データセットを分けるだけでプロジェクトは単一
2. 問題文 (Org Policy / 外部IP禁止 / 継続適用): 新基準: 本番 VM に外部IP禁止 (既存+将来両方強制 / 例外最小)。人的運用 (手動削除) はスケールしない。中央ガードレールとして最適な選択は?
	A. 各VM に手動で外部IP削除し運用表で管理
	B. Firewall で 0.0.0.0/0 を deny
	C. Org Policy `constraints/compute.vmExternalIpAccess` を本番フォルダに適用
	D. IAM から Compute Admin を剥奪
3. 問題文 (リージョン制限 / データ越境対策 / 失敗による強制): PII ワークロードは an1 / an2 のみ。誤リージョン指定時はデプロイそのものを阻止 (通知だけでなく強制ブロック) したい。どの設定?
	A. Org Policy `constraints/gcp.resourceLocations` で allow を対象リージョン
	B. Firewall で他リージョン IP を拒否
	C. ラベルにリージョンを書くだけ
	D. Billing アカウントをリージョン別に分割
4. 問題文 (コスト監視 / 予算アラート / Pub/Sub 連携): 月次コスト急増。要件: 実使用額 % で 50/90/100% 通知 (Billing ベース) + 他システム連携 (自動処理)。最適実装は?
	A. Cloud Monitoring の CPU メトリクにしきい値
	B. Billing Budget で閾値通知 + Pub/Sub 経由連携
	C. Terraform plan で費用推定
	D. Cloud Logging の ERROR 数
5. 問題文 (最小権限 / リソースレベル IAM / スコープ選択): 新人は特定バケットのオブジェクト閲覧のみ必要 (他GCS操作/他リソース不要)。過剰権限回避し最小スコープ付与は?
	A. 組織レベルに roles/storage.objectViewer
	B. 対象バケットリソースに roles/storage.objectViewer
	C. プロジェクトに Owner
	D. プロジェクトに roles/storage.admin
6. 問題文 (権限分離 / 職務分掌): Cloud Build 用単一 SA にプロダクト/インフラ両方の広範権限集中 → リスク。Goal: 職務分離 + 最小権限。最適再設計?
	A. 既存 SA を継続しログ監査のみ強化
	B. 役割別に SA を分離し必要最小ロールのみ付与
	C. 全ての権限を Editor に縮小
	D. ユーザ個人アカウントでビルド実行
7. 問題文 (一時アクセス / 時限付与 / 最小権限): 外部ベンダー 2 週間限定 SELECT (書込不要)。終了後撤去容易が重要。最適?
	A. roles/bigquery.admin を恒久付与
	B. プロジェクト Viewer 付与 + ドキュメントで制限
	C. 対象データセットに roles/bigquery.dataViewer を期限付き付与
	D. サービスアカウントキーを共有
8. 問題文 (コスト配賦 / ラベル標準化 / ガバナンス初手): 部門別課金集計がラベル不統一で不正確。Goal: まず現状把握→標準制定→欠落検知。最初の実行アクションは?
	A. ラベル未使用リソースを削除
	B. ラベル命名規約策定 + 既存資産インベントリで欠落検出
	C. Billing アカウントを部門数だけ追加
	D. 監査ログをすべて BigQuery に出力
9. 問題文 (インシデント初動 / 秘密情報露出 / 恒久対策): SA キー誤コミット。要求: 即時無効化 + 将来再発防止(鍵レス化)。適切な組合せは?
	A. 何もしない
	B. キー無効化/再生成 + WIF への移行計画
	C. すべての SA に Owner 付与
	D. Cloud NAT を有効化
10. 問題文 (監査調査 / 変更追跡): 過去90日で VPC 削除操作主体特定。行為=管理操作。どのログとエクスポート構成が妥当?
	A. VPC Flow Logs を BigQuery
	B. Admin Activity Audit Logs を BigQuery へエクスポート
	C. Cloud DNS ログを GCS
	D. Error Reporting
11. 問題文 (クロスプロジェクト Pub/Sub / 最小権限): プロジェクトAのCloud Run SA がプロジェクトBの Pub/Sub Topic publish 失敗(PERMISSION_DENIED)。必要な最小 IAM 付与は?
	A. トピックの IAM に serviceAccount:xxx へ roles/pubsub.publisher
	B. Cloud Run へ Owner 付与
	C. Billing Account User 付与
	D. トピック削除後再作成
12. 問題文 (CMEK 適用範囲限定 / ポリシー強制): 一部 BQ データセットのみ CMEK 強制 (他は標準鍵)。過剰影響避けつつコンプライアンス確実化の適切構成は?
	A. 組織全体で暗号化タイプを CMEK 強制ポリシー
	B. 対象データセット毎に CMEK 設定 + Org Policy で強制 (該当範囲)
	C. KMS キー削除
	D. Cloud Storage に移動
13. 問題文 (環境分離 / 誤操作リスク低減): dev/prod 同居で権限誤付与。Goal: 明確境界 + 継承管理効率。適切な再配置は?
	A. 本番と開発を別プロジェクト+共通フォルダ管理
	B. すべて単一プロジェクト維持
	C. 組織を分割
	D. ラベルのみで区別
14. 問題文 (役割分離 / 管理 vs 閲覧): Cloud SQL 設定変更乱発→性能劣化。Goal: 変更権限を限定し閲覧者は read-only。設計は?
	A. 全員 Editor
	B. 調整者へ roles/cloudsql.admin, 閲覧のみ roles/cloudsql.viewer
	C. 全員 Owner
	D. 誰にも権限を付与しない
15. 問題文 (ネットワークアーキ初期設計 / CIDR 予備計画): 今後3リージョン展開。要: 重複CIDR回避 + 再現性。最適初期戦略?
	A. Auto mode VPC で後から調整
	B. Custom mode VPC + CIDR 設計ドキュメント化
	C. 任意に割当後重複したら削除
	D. 各リージョン同一 CIDR
16. 問題文 (権限変更追跡 / 定期レポート): IAM 追加/削除行為の週次集計必要。対象 = 管理操作。どのログ + 分析基盤?
	A. Data Access Logs -> Pub/Sub
	B. Admin Activity Audit Logs -> BigQuery エクスポート
	C. VPC Flow Logs -> GCS
	D. Error Reporting -> Cloud Functions
17. 問題文 (一時的ポリシー緩和 / 安全なリバート): フォルダ配下で外部IP禁止 Org Policy 適用中。メンテ期間のみ許容→終了後自動/簡単に元へ。最小スコープ調整は?
	A. Org Policy を全解除
	B. フォルダレベルで一時的に許可 override 設定
	C. 各VM に外部IP手動付与
	D. Firewall を開放
18. 問題文 (ガバナンス / フォルダ増殖抑制): 開発者が自由にフォルダを望む→スプロール懸念。必要最低限の柔軟性 + 管理性確保する権限設計は?
	A. 全員に Folder Admin
	B. 限定メンバーへ roles/resourcemanager.folderCreator + 運用ガイド + 定期棚卸
	C. 組織 Viewer のみ
	D. Owner 権限
19. 問題文 (資産可視化 / 横断検索): 複数プロジェクト横断で特定命名 Cloud SQL インスタンス一覧。最短手段は?
	A. gcloud logging read
	B. Cloud Asset Inventory search-all-resources
	C. Cloud DNS list
	D. Cloud Monitoring uptime
20. 問題文 (コスト可視化迅速化 / データ基盤整備): ラベル付与状況不明で費用内訳示せず。短期で分析精度上げる第一歩は?
	A. Billing Export を BigQuery 有効化 + 現行ラベル適用度可視化
	B. すべてのラベルを削除
	C. 組織を複製
	D. Cloud Functions を増設
21. 問題文 (過剰権限要求への対応 / データ駆動説得): 開発者が Editor 必要と主張。Goal: 過剰権限回避 + 実績ベース説明。どのアプローチ?
	A. 反論せず Editor 付与
	B. IAM Recommender / ロール内権限可視化と職務別カスタムロール検討
	C. Owner 付与
	D. 監査ログを無効化
22. 問題文 (スケーラブル権限付与 / IaC): 多数データセットへ一括 read 権限付与 (再現性/将来変更容易)。最適手段?
	A. Console で 1 つずつ設定
	B. Terraform / スクリプトで datasets に dataViewer 付与
	C. 全員に bigquery.admin
	D. プロジェクト削除
23. 問題文 (サンセット手順 / 可観測性): プロジェクト終了前に (a) 資産一覧 (b) コスト内訳 を自動収集。適切な組合せは?
	A. Cloud Asset Inventory + Billing Export レポート
	B. Cloud DNS + Cloud CDN
	C. Error Reporting
	D. Cloud NAT
24. 問題文 (権限ドリフト復旧 / スナップショット): フォルダ階層改変で IAM 継承破損。過去状態差分比較して復旧したい。参照元は?
	A. Cloud Asset Inventory の過去スナップショット (Time Travel)
	B. VPC Flow Logs
	C. Cloud Profiler
	D. Container Registry
25. 問題文 (Budget イベント統合 / ノイズ削減): 予算 Email ノイズ。要求: 同イベントを中央処理パイプラインへ集約。構成は?
	A. Billing Budget 通知を Pub/Sub へ出力し Cloud Monitoring Alert / Sink 連携
	B. Cloud DNS 更新
	C. Cloud SQL レプリカ
	D. GCS Lifecycle
26. 問題文 (ポリシー一時拡張 / 承認ワークフロー / 自動リバート): 一時的に利用可能リージョン増 (承認後) → 期間終了で自動戻し。安全な運用方式は?
	A. Org Policy を直接恒久開放
	B. Workflows + 変更記録 + 限定期間 override + 自動リバート
	C. 手動メールだけ
	D. すべてのユーザに policyAdmin
27. 問題文 (IaC ドリフト検出): 手動作成リソース混入。状態ファイルとの差分自動検出アプローチは?
	A. Terraform state と Cloud Asset Inventory 差分
	B. Cloud DNS レコード比較
	C. Cloud NAT 設定比較
	D. Cloud CDN キャッシュ一覧
28. 問題文 (コストランキング自動化): 週次で上位10プロジェクト費用をメール。ベースデータ抽出最適構成は?
	A. Billing Export (BigQuery) + スケジュールクエリ/メール通知
	B. Cloud Logging ERROR
	C. Cloud DNS
	D. Cloud Scheduler のみ
29. 問題文 (ライフサイクル自動終了 / コスト抑制): 使い捨てプロジェクトを 30 日後自動削除 (忘却防止)。最小構成は?
	A. Cloud Scheduler + Cloud Functions で経過チェック後 `gcloud projects delete`
	B. 手動メモ
	C. ラベルのみ
	D. Terraform で何もしない
30. 問題文 (大規模 IAM 変更 / 段階適用 / 検証): フォルダ再編で大量バインディング変更予定。Goal: 影響最小化・誤設定回避。適切プロセスは?
	A. 直接本番適用一括変更
	B. テスト環境で段階検証 + terraform plan レビュー + 小分割適用
	C. すべて手動コンソール変更
	D. 変更せず運用で回避

各シナリオで問われるのは「どの層 (Org/Folders/Project/Resource) に何を設定するか」「IAMかOrg Policyか」「どの事前定義ロールか」「コスト/セキュリティ/運用負荷のトレードオフ」の最適解。

### サービス選択強化問題 (Service Selection Focus)
S1. 問題文 (プロビジョン自動化 / 承認ワークフロー / IaC): プロジェクト申請→承認→自動作成を標準化しコード化 (再現性) + コンポーネント最小。最適組合せは?
	A. Cloud Functions + Workflows + Cloud Resource Manager API + Terraform
	B. Cloud Scheduler + Pub/Sub + Cloud SQL + gcloud 手動
	C. App Engine Cron + Memorystore + Deployment Manager
	D. Cloud Run Jobs + Secret Manager のみ
S2. 問題文 (費用しきい値イベント駆動 / Pub/Sub): プロジェクト費用急増を準リアルタイム検知→自動ワークフロー起動 (Pub/Sub)。直接予算到達イベントを提供する仕組みは?
	A. Cloud Monitoring Metric Alert のみ
	B. Billing Budget (通知) + Pub/Sub Sink
	C. Cloud Logging Log-based Metric + Alert
	D. Vertex AI Pipelines
S3. 問題文 (組織 IAM 可視化 / 差分レポート): Org 全体 IAM 週次差分抽出。API で横断検索しスクリプト化容易な選択は?
	A. Cloud Logging + BigQuery でログクエリ
	B. Cloud Asset Inventory search-all-iam-policies + スクリプト
	C. GKE Audit Logs のみ
	D. Secret Manager API
S4. 問題文 (ガードレール適用レベル選択 / 継承活用): 複数既存 + 将来フォルダへ外部IP禁止を均一強制。どの階層に設定すべき?
	A. 各プロジェクト
	B. 各フォルダ個別
	C. 組織(Org) ルート
	D. Billing Account レベル
S5. 問題文 (未使用権限発見 / クリーンアップ): 90日操作無しユーザ (Viewer+ 高権限) を抽出し権限縮小。利用するデータソースは?
	A. Cloud Monitoring Uptime Check
	B. Cloud Asset Inventory + Audit Logs (Admin Activity)
	C. Error Reporting
	D. Cloud DNS Query Log
S6. 問題文 (API 有効化の IaC / Idempotency): Terraform で利用 API を明示宣言し漏れ防止。標準リソースは?
	A. google_project_iam_binding
	B. google_project_service
	C. google_folder
	D. google_organization_policy_violation
S7. 問題文 (ポリシー左シフト / 準拠性ゲート): ラベル必須 (env,cost-center,owner) をデプロイ前に拒否する admission 制御。適切なサービスは?
	A. Policy Controller (Gatekeeper) / Config Sync
	B. Cloud Scheduler
	C. Billing Export
	D. Cloud Armor
S8. 問題文 (ドリフト検出自動化): 手動リソースを検出し PR コメントに差分。最小構成の組合せは?
	A. Cloud Functions + Cloud Asset Inventory 差分
	B. Cloud Storage Lifecycle
	C. Pub/Sub Lite
	D. Cloud SQL レプリカ
S9. 問題文 (一時リージョン緩和 / スコープ最適化): Org Policy リージョン制限を短期緩和→終了後元戻し。最小影響の適用単位は?
	A. Org Policy を恒久的に全解除
	B. 影響する特定 Folder のポリシー一時上書き (override)
	C. プロジェクト毎に IAM 書換
	D. Billing アカウント設定変更
S10. 問題文 (未使用権限最適化 / 推奨活用): ロール権限縮小の自動提案を定期レポート化し継続改善。利用機能は?
	A. Recommender (IAM Recommender)
	B. Cloud Profiler
	C. Dataflow Flex Template
	D. GKE Autopilot

## 暗記Check
- Org Policy で禁止→IAMで許可されても不可
- 予算通知: Pub/Sub, Email, Cloud Monitoring連携
