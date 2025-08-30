# 08 データ / ストレージ Use Cases

## UC1: BigQuery 料金最適化
Partition + Cluster + 少列 SELECT。

## UC2: Cloud SQL HA
Regional フェイルオーバ + 自動バックアップ。

## UC3: Bigtable RowKey 設計
ホットスポット回避 (salt / 時間逆順)。

## シナリオ (Data)
1. 問題文 (分析 vs トランザクション): グローバルトランザクション強整合 + 水平スケール。選択は?
	A. Spanner
	B. BigQuery
	C. Firestore
	D. Bigtable
2. 問題文 (アドホック分析 / スキーマ柔軟): 大量ログ集計 SQL。最適は?
	A. BigQuery
	B. Cloud SQL
	C. GCS のみ
	D. Cloud Functions
3. 問題文 (低レイテンシ時系列): センサ 1ms 単位書込。選択は?
	A. Bigtable
	B. Cloud SQL
	C. BigQuery
	D. Filestore
4. 問題文 (ドキュメントモデル / オフライン同期): モバイルアプリ。選択は?
	A. Firestore
	B. Spanner
	C. BigQuery
	D. Pub/Sub
5. 問題文 (RDB 移行): 既存 PostgreSQL 中規模。移行先?
	A. Cloud SQL PostgreSQL
	B. Firestore
	C. Bigtable
	D. Dataproc
6. 問題文 (BQ コスト抑制): スキャン量増。第一対策は?
	A. パーティション / クラスタ / 必要列のみ
	B. 常に select *
	C. 何もしない
	D. CSV へコピー
7. 問題文 (行キーホットスポット): 連番キーで Bigtable 遅延。改善は?
	A. キーにランダム/ハッシュプリフィクス
	B. 順序維持
	C. 1 ノード増
	D. 無変更
8. 問題文 (マルチリージョン耐久性 / オブジェクト): 高耐久 + 広域配信。ストレージクラスは?
	A. Multi-Region (Standard) or Dual-Region
	B. Coldline
	C. Nearline
	D. ローカル
9. 問題文 (ライフサイクル): 30日後 Nearline, 90日後 Archive。設定は?
	A. GCS Lifecycle ルール
	B. 手動削除
	C. DNS TTL
	D. Error Reporting
10. 問題文 (BQ セキュリティ / 列レベル): PII 列制限。手段は?
	A. 列アクセスポリシ + 透過的データマスキング
	B. 全体 viewer
	C. 無制限
	D. Export
11. 問題文 (トランザクション + 水平): 可用性重視 + グローバル急拡張。選択は?
	A. Spanner
	B. Firestore
	C. Cloud SQL
	D. GCS
12. 問題文 (短期頻繁アクセス -> アーカイブ): 冷却戦略は?
	A. GCS Lifecycle + ストレージクラス移行
	B. 何もしない
	C. 削除
	D. 常時保持
13. 問題文 (BQ Slot 管理): パフォーマンス保証必要。手段は?
	A. 定額予約 (flat-rate / reservations)
	B. オンデマンドのみ
	C. 無視
	D. Export
14. 問題文 (BQ パーティションキー選択): 日時ベースクエリ主体。適切キーは?
	A. DATE 列パーティション
	B. ランダム列
	C. 常に整数
	D. 無パーティション
15. 問題文 (Cloud SQL スケール): 読取集中。改善策は?
	A. Read Replica + ルーティング
	B. 単一大 VM
	C. 無変更
	D. Export
16. 問題文 (海外レイテンシ): グローバル読み取り性能改善。選択は?
	A. Spanner マルチリージョン or BQ レプリケーション (要件次第)
	B. 単一リージョン維持
	C. DNS
	D. NAT
17. 問題文 (BQ 課金最適化 / 未使用): 利用されないテーブル多数。改善は?
	A. 未参照テーブルエイジ分析→アーカイブ/削除
	B. 放置
	C. 全追加入力
	D. Export
18. 問題文 (Firestore vs RealtimeDB): 新規選定 基準? -> セキュリティルール柔軟 + クエリ性能 で Firestore
19. 問題文 (Bigtable vs Spanner): 強整合トランザクション必要? ない→ Bigtable
20. 問題文 (データマスキング): PII 動的匿名化。DLP / BQ 透過マスキング

## 暗記Check
- BigQuery: 列志向, スキャン課金
- Cloud SQL: 垂直 + リードレプリカ
- Spanner: 水平, 強整合
