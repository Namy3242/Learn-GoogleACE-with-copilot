# Google Associate Cloud Engineer 学習ロードマップ

このリポジトリはACE合格に必要な実践的知識をドメイン/ユースケース別に体系化したものです。

## ドメイン構成
1. 環境準備 (`01-setup`) - アカウント/課金/プロジェクト/CLI/権限
2. 設計と構成 (`02-plan-config`) - リソース階層, IAM, Billing, 組織ポリシー
3. デプロイと実装 (`03-deploy-implement`) - Compute Engine, GKE, App Engine, Cloud Run, Cloud Functions, IaC
4. 成功保証 (`04-ensure-success`) - コスト, 信頼性, スケール, パフォーマンス
5. 運用とモニタリング (`05-ops-monitor`) - Cloud Logging, Monitoring, Error Reporting, Incident Response
6. セキュリティとコンプライアンス (`06-security-compliance`) - IAM, KMS, Secret Manager, VPC SC
7. ネットワーキング (`07-networking`) - VPC, Subnet, Firewall, Load Balancing, Hybrid, DNS
8. データとストレージ (`08-data-storage`) - GCS, Cloud SQL, Spanner, Bigtable, Pub/Sub, Dataflow 基礎
9. アプリモダナイゼーション (`09-app-modernization`) - コンテナ化, CI/CD, Serverless, Artifact Registry
10. 模擬試験・演習 (`10-practice-exams`) - 分野横断シナリオ & 確認テスト

各フォルダ: `overview.md` (要約) と `use-cases.md` (試験的シナリオ+CLI/コンソール手順) を中心に追加します。

## 推奨学習サイクル
1. Overviewで概念把握
2. Use Casesで手を動かす (gcloud & Terraform)
3. Checkセクションで暗記確認
4. Practice Examsで総合練習

## 試験時間
120分 / ~50-60問 / 合格ライン非公開 (7割目標)

---
更新: 初期セットアップ (v0.1)
