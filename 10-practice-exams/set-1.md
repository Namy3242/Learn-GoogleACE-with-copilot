# Practice Exam Set 1 (Draft)

各設問: 最も適切な選択肢を1つ。最後に回答一覧。

## Q1
可用性99.95%を求める2層Webアプリ。最小運用負荷でHTTP公開しゾーン障害耐性。選択は?
A. 単一ゾーンGCE + Startup Script
B. Regional MIG + Global HTTPS LB
C. Cloud Functions + Cloud SQL
D. Cloud Run 単一リージョン + Cloud SQL

## Q2
GitHub Actions から鍵レスでGCPデプロイ。推奨?
A. サービスアカウントキーJSON暗号化しリポジトリ格納
B. Workload Identity Federation OIDC
C. OS Login無効化
D. gcloud auth login 手動

## Q3
短時間バッチが1日50回、コスト最小。Compute選択?
A. 標準VM
B. Spot VM
C. App Engine Flex
D. Cloud Run 常駐

## Q4
GCS バケットの誤削除防止 & バージョン管理。組合せ?
A. Retention Policy + Object Versioning
B. CMEK + Lifecycle
C. IAM Owner削減のみ
D. Nearlineクラス変更

## Q5
監査ログ長期分析 (SQL)。推奨パイプライン?
A. Logging -> Pub/Sub -> Cloud Functions -> Cloud SQL
B. Logging Sink -> BigQuery
C. Export手動ダウンロード
D. Logging -> GCS -> 手動分析

---
Answers: 1:B 2:B 3:B 4:A 5:B
