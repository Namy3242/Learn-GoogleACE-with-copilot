# 08 データ / ストレージ Overview

## サービス概要
- BigQuery: DWH (列志向 / 分析)
- Cloud SQL: RDB (管理型 MySQL/PostgreSQL/SQLServer)
- Spanner: 水平スケール強整合 RDB
- Bigtable: 低レイテンシ Wide-column (時系列/IoT)
- Firestore: ドキュメント型
- GCS: オブジェクトストレージ

## パターン選定指標
| ユースケース | 推奨 |
|--------------|------|
| 強整合グローバルトランザクション | Spanner |
| 分析大規模クエリ | BigQuery |
| 時系列低レイテンシ | Bigtable |
| ドキュメント/モバイル | Firestore |
| 構造化中小規模トランザクション | Cloud SQL |

## BigQuery 最適化
- パーティション + クラスタ列選択
- 必要列のみ SELECT
- ストレージ: Active vs Long-term
