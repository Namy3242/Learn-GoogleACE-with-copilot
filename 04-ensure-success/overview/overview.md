# 04 成功保証 (コスト/信頼性/パフォーマンス) Overview

## 目的
デプロイ後の安定稼働・コスト最適化。

## キー概念
- 可用性: ゾーン (Zonal) vs リージョン (Regional) リソース
- SLO/SLA: サービス選定と冗長化
- コスト管理: 予約 (Committed Use), 自動スケール, プリエンプティブ
- パフォーマンス: マシンタイプ選定, キャッシュ (Cloud CDN), データベースリージョン
- レジリエンス: マルチゾーンMIG, Regional LB, バックアップ/DR

## コスト最適化例
| 項目 | アクション |
|------|------------|
| 利用率低 | 自動スケール / スケジュール停止 |
| 安定長期 | CUD / AUTOSCALER上限最適化 |
| 短時間バッチ | Spot VM (プリエンプティブ) |
| ネット配信 | Cloud CDN 有効化 |

## パフォーマンス監視指標
- CPU, メモリ, レイテンシ, エラーレート
- GKE: Pod Pending率, Node利用率
- Cloud Run: Concurrency, Instance時間

## Tips
- Cloud SQL: 高可用性 (HA) = Regional / 自動フェイルオーバー
- BigQuery: スロット (ACEは深掘り少)
