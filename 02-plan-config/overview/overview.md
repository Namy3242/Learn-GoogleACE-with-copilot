# 02 設計と構成 Overview

## 目的
ワークロードに適切なリソース階層・IAM・課金・組織ポリシーを設計。

## 主題
- リソース階層と継承
- IAM ポリシーモデル (Allowベース / 事前定義ロール優先)
- サービスアカウント戦略 (1ワークロード1 SA)
- 組織ポリシー例: 外部IP禁止, CMEK必須, 地域制限
- Billing 管理: 予算とアラート
- ラベル / Tags / フォルダ分類

## 代表CLI
```
gcloud projects add-iam-policy-binding <PRJ> --member=serviceAccount:deploy@<PRJ>.iam.gserviceaccount.com --role=roles/cloudbuild.builds.builder
gcloud billing budgets list --billing-account=<BILLING_ID>
```

## 試験重点
- いつ組織ポリシー vs IAM
- 予算とアラートの通知経路
- サービスアカウントキーは避ける
- CMEKが必要なケース (規制/データ主権)
