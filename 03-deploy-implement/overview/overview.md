# 03 デプロイと実装 Overview

## 対象サービス
- Compute Engine (VM, MIG, Instance Template)
- Google Kubernetes Engine (Standard/Autopilot)
- Cloud Run (コンテナServerless)
- App Engine (Standard/Flexible)
- Cloud Functions (関数)
- Cloud Build / Artifact Registry / Cloud Deploy
- Infrastructure as Code: Terraform, Deployment Manager(旧)

## 選択指針 (試験頻出)
| 要件 | 推奨 | 理由 |
|------|------|------|
| 最低運用, 自動スケール, HTTP | Cloud Run | 無停止デプロイ, per-request billing |
| 長時間処理, カスタムOS | Compute Engine | フル制御 |
| 複数サービス, gRPC, 内部通信 | GKE | ネットワーク/Pod制御 |
| レガシー簡易Web, トラフィック分割 | App Engine | バージョン切替容易 |
| 単機能イベント駆動 | Cloud Functions | トリガー豊富 |

## デプロイ基本フロー例 (Cloud Run)
```
gcloud builds submit --tag asia-northeast1-docker.pkg.dev/<PRJ>/app/hello:v1
gcloud run deploy hello \
  --image=asia-northeast1-docker.pkg.dev/<PRJ>/app/hello:v1 \
  --region=asia-northeast1 --allow-unauthenticated
```

## ロールアウト戦略
- blue/green (App Engine versions, Cloud Run revisions traffic split)
- rolling update (GKE, MIG)
- canary (Cloud Deploy + Cloud Run/GKE)

## 構成管理
- Instance Template + MIG
- Terraform: 冪等/コードレビュー

## 試験Tips
- Cloud Run memory/timeout上限認識
- GKE Autopilot: ノード管理不要, Pod課金
- MIGはリージョン/ゾーン可; ヘルスチェックで自動修復
