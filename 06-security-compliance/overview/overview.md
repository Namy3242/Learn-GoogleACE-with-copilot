# 06 セキュリティ / コンプライアンス Overview

## ドメイン範囲
IAM, KMS, Secret, VPC SC, DLP, SCC, Org Policy, Identity-Aware Proxy, Binary Authorization。

## キー概念
- 最小権限: プリンシパルに必要最小ロール
- データ保護: CMEK vs CSEK, DLP分類
- 周辺防御: Cloud Armor, IAP, VPC Service Controls
- Supply Chain: Artifact Scanning + Binary Authorization

## KMS ベストプラクティス
- キーローテーション自動化
- IAM (Encrypt/Decrypt) 分離
- アクセスログ監査

## 秘密管理
Secret Manager バージョン + IAM でアクセス制御、Cloud Audit Logs で追跡。
