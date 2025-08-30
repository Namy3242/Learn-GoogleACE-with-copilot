# 03 デプロイと実装 Use Cases

## UC1: コンテナをCloud Runへ
Need: スパイク対応HTTP API。
Steps:
1. Dockerfile用意
2. ARへpush
3. Cloud Run deploy
Check: `gcloud run services describe`
Exam Point: リクエストベース課金, 自動スケール0→N。

## UC2: GKE Blue/Green
Strategy: 新Deployment v2, Serviceでトラフィック切替。
Exam: ローリング vs Blue/Green の違い。

## UC3: App Engine バージョンスプリット
`gcloud app deploy --no-promote` -> テスト後 web console で traffic split。

## UC4: MIG によるVM自動復旧
1. Instance Template
2. MIG作成 + health check
3. 負荷増 -> 自動スケール
Exam: Unhealthy判定で再作成。

## UC5: Cloud Build でCI
`cloudbuild.yaml` で build+test+deploy。
Exam: Substitutions, Triggers。

## UC6: Terraform でVM & Firewall
Key: state保管 (Cloud Storage backend + Lock: Cloud Firestore)。
Exam: 変更プラン `terraform plan` 確認。

## UC7: FirestoreトリガーCloud Functions
イベント駆動: serverless連携。

## 試験シナリオパターン (Deploy & Implement)
1. 問題文 (サーバレス選択 / 突発トラフィック / ゼロスケール): 新規パブリック REST API。要件: アイドル時コスト極小 / 突発スパイク自動吸収 / コンテナ既存。最適基盤は?
	A. Compute Engine 単一 VM 常時稼働
	B. Cloud Run サービス
	C. GKE Standard クラスタ常時稼働
	D. App Engine Flexible カスタムランタイム
2. 問題文 (GPU 専用 / 長時間安定 / コスト最適化): 特殊 GPU ドライバ必要・長時間連続稼働・台数少数固定。割引最大化 & 安定確保の組合せは?
	A. Cloud Run + オートスケール
	B. GKE Autopilot + スポット Pod
	C. Compute Engine 専用 GPU マシン + CUD (Committed Use Discount)
	D. App Engine Standard
3. 問題文 (マイクロサービス / gRPC / NetworkPolicy 拡張性): 5 マイクロサービス双方向 gRPC + L3/L4 制御 (NetworkPolicy) + 将来サービスメッシュ余地。適切基盤?
	A. Cloud Functions
	B. Cloud Run
	C. GKE Standard (自己管理ノード)
	D. App Engine Standard
4. 問題文 (カナリア配信 / 段階トラフィック / 最小構成): 10%→全量 カナリア。監視しつつスムーズ移行。最短で実現する機能は?
	A. Cloud Run リビジョンのトラフィックスプリット
	B. 単一 VM 上で Nginx 手動設定
	C. Cloud DNS 手動で重み付け
	D. GCE イメージコピー
5. 問題文 (可用性向上 / 自動復旧 / IaC): 単一VM障害復旧15分遅延。要: 自動自己修復 + ゾーン耐性 + コード管理。移行先は?
	A. インスタンスを増やさずスクリプト再起動
	B. マネージドインスタンスグループ (Regional MIG) + Terraform 管理
	C. Cloud Run へ移行
	D. Cloud Functions へ変換
6. 問題文 (IaC 導入 / 差分レビュー / ドリフト検出): 現状 gcloud スクリプト手動。PR上で plan 可視化 & drift 把握したい。最適策?
	A. スクリプトをそのまま残す
	B. Terraform 導入 + Remote State + CI で plan コメント
	C. Cloud DNS に記録
	D. ローカルファイルにログ
7. 問題文 (シークレット外部化 / ローテーション容易化): イメージ内にDBパスワード焼付け→再ビルド必須。目的: 動的更新 & 秘匿性向上。再設計は?
	A. イメージ内に暗号化ファイル保持
	B. Secret Manager + 実行時取得 (環境変数/ボリューム)
	C. パスワードをベースイメージに焼き込み
	D. Git に暗号化して保存
8. 問題文 (レジストリ選択 / 低レイテンシ / Rate 限界回避): 同一イメージを GKE バッチ + Cloud Run API 共有。リージョン近接 & 制限回避。どこへ配置?
	A. Artifact Registry (リージョン近接) へ push
	B. Docker Hub を継続利用
	C. GitHub Packages のみ
	D. Cloud Storage に tar 配置
9. 問題文 (CI 制御フロー / フェイルファスト): テスト失敗でも deploy 実行事故。要: テスト失敗で即停止・後続実行防止。構成は?
	A. すべての step に `ignoreExitStatus: true`
	B. Cloud Build steps を依存順序で並べ test 失敗で終了させ deploy は後段
	C. デプロイを最初に移動
	D. 並列実行へ変更
10. 問題文 (IaC 移行先選定 / メンテ性 / エコシステム): Deployment Manager 老朽化。広いコミュニティ/将来性優先。移行先?
	A. 手動コンソール
	B. Terraform
	C. 独自シェル
	D. Cloud Build substitutions
11. 問題文 (多リージョン / グローバル配信 / Serverless LB): Cloud Run を3リージョン配置 → 近接 & フェイルオーバ。最小運用でグローバル配信する構成は?
	A. Cloud Run 複数リージョン + Global HTTPS LB (Serverless NEG)
	B. 単一リージョン Cloud Run
	C. GCE 単一ゾーン
	D. Cloud DNS ラウンドロビンのみ
12. 問題文 (運用削減 / ノード管理排除): GKE Standard 管理コスト高。目標: ノード自動管理 + Pod単位課金。選択は?
	A. GKE Autopilot
	B. GCE
	C. Cloud Functions
	D. App Engine Standard
13. 問題文 (即時ロールバック / リビジョン管理): 新バージョン不具合→直前状態へ即戻す必要。最もシンプルな手段?
	A. Cloud Run リビジョンロールバック
	B. GCE 手動イメージ差替
	C. Docker Hub から再 pull
	D. Cloud DNS 更新
14. 問題文 (長時間バッチ / Timeout 超過): 8時間バッチが Functions 制限超過。より適切な長時間実行基盤は?
	A. Cloud Run Jobs / GCE / GKE いずれか長時間対応
	B. Pub/Sub
	C. Cloud DNS
	D. Cloud Armor
15. 問題文 (変更可視化 / Chat 通知 / IaC): PR 時に plan 差分を Slack 共有しレビュー効率化。構成は?
	A. Terraform plan -> Cloud Build -> Slack Webhook
	B. BigQuery scheduled query
	C. Cloud Storage trigger
	D. Manual copy
16. 問題文 (CI 標準化 / 再利用性): 共通ビルドロジックを各リポに重複なく展開。最適アプローチ?
	A. 共通ビルドステップを専用リポで管理し `cloudbuild.yaml` で参照
	B. 毎回コピー&ペースト
	C. すべてシェルスクリプト
	D. Slack へ貼り付け
17. 問題文 (構成ドリフト / 宣言的化): 非冪等起動スクリプトで再現性低。宣言的 & 冪等な仕組みへ。何を?
	A. Terraform or Ansible など宣言的プロビジョニング
	B. 同じスクリプト複製
	C. 手動メモ
	D. 無対策
18. 問題文 (デリバリ高速化 / 自動判定): 頻繁デプロイで手動承認遅延。安全性確保しつつ自動化する戦略は?
	A. Canary/Blue-Green + 自動メトリック判定
	B. すべて手動承認
	C. リリース頻度低下
	D. ロールバック禁止
19. 問題文 (バージョニング自動化 / Tag Trigger): Git タグ push でビルドしイメージへ対応バージョンタグ。利用すべきトリガ設定は?
	A. Tag trigger + _TAG 変数利用
	B. 手動入力
	C. 時刻ハードコード
	D. 無タグ
20. 問題文 (Blue/Green ロールバック / 即時復旧): 新版エラーレート高→旧安定へ迅速復帰。最小操作は?
	A. Service のトラフィックを旧 Deployment/Revision へ戻す
	B. 旧リソース削除
	C. DNS TTL 待ち
	D. GCE 再起動
21. 問題文 (ドリフト予防 / Policy as Code): 手動変更流入リスク。予防(強制) + 検出(差分) の適切組合せ?
	A. Terraform + CI で plan 差分 + Policy as Code
	B. 手動コンソールのみ
	C. 口頭申告
	D. ログ監視なし
22. 問題文 (モノレポ最適化 / 変更検出): モノレポ内変更のあるサービスのみビルドしたい。設計は?
	A. 変更ディレクトリ検出 (path filter) で対象サービスのみビルド
	B. 常に全サービス再ビルド
	C. 手動判定
	D. 1 サービスに統合
23. 問題文 (自動ロールバック / SLO 連携): デプロイ後 SLO 不達で自動巻き戻し。どの機能組合せ?
	A. Cloud Deploy Canary + Monitoring 指標
	B. 手動監視のみ
	C. DNS 切替
	D. Error Reporting 無効化
24. 問題文 (環境別設定 / シークレット管理): 各環境の DB 接続等を安全に供給し再ビルド不要。設計は?
	A. Secret Manager バージョン + 環境別キー
	B. イメージに平文埋め込み
	C. Git 管理
	D. Slack 投稿
25. 問題文 (プラットフォーム差異 / 移行考慮): App Engine Standard → Cloud Run 移行。主に調整すべき設定群は?
	A. インスタンス同時実行数, リージョン, VPC コネクタ, 環境変数
	B. 物理ラック
	C. BIOS 設定
	D. ハイパーバイザ種別
26. 問題文 (Gen2 特徴 / 性能拡張): Functions 第2世代採用の主メリット (上限/ネットワーク/コンカレンシ)。適切な記述は?
	A. 第1世代より高リソース上限・コンカレンシー・VPC機能改善
	B. 料金が常に 0
	C. 自動的に GPU 付与
	D. OS root 権限常時付与
27. 問題文 (大規模並列バッチ / サーバレスバースト): 数千ジョブ短時間実行。最適基盤選定は?
	A. Cloud Run Jobs (並列数設定) / GKE バッチ いずれか要件比較
	B. 単一 GCE
	C. Cloud DNS
	D. Error Reporting
28. 問題文 (チューニング指標 / Concurrency / レイテンシ): Cloud Run の適正 concurrency を決める観測ソースは?
	A. Cloud Monitoring / Cloud Run メトリク (concurrency, latency)
	B. Cloud DNS ログ
	C. VPC Flow Logs
	D. Cloud NAT ポート統計
29. 問題文 (イメージ最適化 / サイズ削減): Multi-stage 後も肥大。次の実効性高い削減策は?
	A. ベースイメージ軽量化 / distroless 採用
	B. 依存増加
	C. レイヤフリーズ
	D. 大容量ログ保存
30. 問題文 (IaC リファクタ / モジュール化初手): Terraform 重複散在。最初の改善ステップは?
	A. 共通リソースをモジュールとして切り出しバージョン管理
	B. すべて main.tf に統合
	C. コメントで分離
	D. 何もしない

### サービス選択強化問題 (Service Selection Focus)
S1. 問題文 (コールドスタート低減 / 起動高速化): HTTP API 可変負荷。起動遅延低減しつつサーバレス利点保持。設定は?
	A. GCE 単一 VM + 手動スケール
	B. Cloud Run + 最小インスタンス (min-instances) 指定
	C. App Engine Flexible + cron
	D. Cloud Functions 第1世代
S2. 問題文 (パイプライン可視化 / 段階ゲート): Build→解析→Test→承認→Release のステージ化と宣言的定義。構成は?
	A. Cloud Build 単独 YAML のみ
	B. Cloud Deploy (パイプライン) + Cloud Build
	C. Dataproc ワークフロー
	D. Composer (Airflow) 本番デプロイ
S3. 問題文 (長時間ジョブ / サーバレス): 10時間バッチ & 再試行管理。最適サービス?
	A. Cloud Run Jobs
	B. Cloud Functions
	C. App Engine Standard
	D. Cloud Tasks
S4. 問題文 (Supply Chain Security / 強制検証): GKE デプロイ前に脆弱性スキャン & 署名検証を必須化。組合せは?
	A. Artifact Registry Vulnerability Scanning + Binary Authorization
	B. Cloud CDN + WAF
	C. Secret Manager + Pub/Sub
	D. Cloud Logging + Log-based Metrics
S5. 問題文 (単発軽量ツール / ゼロスケール): 1回性データロード HTTPS 呼出し・最小運用。適サービス?
	A. Cloud Run
	B. GCE
	C. GKE Standard
	D. App Engine Flexible
S6. 問題文 (鍵レス CI / OIDC): GitHub OIDC 経由でキー不要 push。必要構成は?
	A. サービスアカウントキー + gcloud auth activate-service-account
	B. Workload Identity Federation プール + プロバイダ + IAM 権限
	C. Cloud NAT + Firewall ルール
	D. Cloud VPN + Cloud Router
S7. 問題文 (plan 可視化 / PR コメント自動化): インフラ差分を PR で明示。手段は?
	A. Terraform plan 出力 + Cloud Build PR コメント
	B. Cloud SQL Export
	C. Pub/Sub Lite シーク
	D. Dataflow SQL
S8. 問題文 (自動カナリア解析 / メトリク判定): トラフィック段階配分 & 自動評価。利用機能は?
	A. Cloud Deploy + カナリア分析 (自動判定) + Cloud Monitoring
	B. Cloud Scheduler 単独
	C. Cloud Storage Versioning
	D. IAM Recommender
S9. 問題文 (環境エフェメラル化 / 宣言的自動化): テスト用VMの都度作成/破棄をコード化したい。採用技術?
	A. 手動ダッシュボード
	B. Terraform + モジュール化 + Remote State
	C. Cloud NAT
	D. Cloud Armor
S10. 問題文 (ランタイムシークレット取得 / 動的更新): コンテナ再ビルド無しで最新シークレット取込。サービス?
	A. Secret Manager
	B. Cloud CDN
	C. Cloud DNS
	D. Filestore

## 暗記Check
- Cloud Run リビジョン間トラフィック分割可?
- MIG: どこで自動修復? -> health check失敗
