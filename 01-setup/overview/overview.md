# 01 環境準備 Overview

## 目的
Google Cloud を安全かつ再現性高く操作するための初期セットアップ。

## キー概念
- プロジェクト: 課金・IAM・API有効化の単位
- 課金アカウント: プロジェクトに紐付け (複数紐付け可)
- リソース階層: Org -> Folder -> Project -> Resource
- IAM 継承: 上位から下位
- サービスアカウント: Least Privilege + 鍵レス (Workload Identity Federation)
- gcloud configurations による環境分離
- Org Policy: 外部IP禁止/許可リージョン 等 ガードレール

## 初期チェックリスト
- 組織存在確認
- Folder 戦略 (環境/事業部)
- 命名規約 (prj-<env>-<workload>)
- Billing 紐付け
- 最小 IAM 付与
- 必要 API 有効化
- キー運用方針 (段階的鍵レス)
