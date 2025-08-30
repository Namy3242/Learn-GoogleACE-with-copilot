# 05 運用 / 監視 Use Cases

## UC1: Log Router で不要除外
大量 DEBUG ログを課金影響前に除外。

## UC2: 例外自動通知
Error Reporting + Cloud Monitoring アラート。

## UC3: SLO Burn Rate アラート
2w SLO: 99.9%. 5m/1h ウィンドウ組合せで早期逸脱検知。

## 試験シナリオ例 (Ops & Monitoring)
1. 問題文 (ログ保持コスト最適): 90日超は低頻度参照。最適な多層保持戦略は?
	A. 0-30日 BigQuery, 31-365日 GCS Archive
	B. 全期間メモリ
	C. 即削除
	D. ローカル
2. 問題文 (ノイズ削減): DEBUG 過多で有効信号埋没。第一手は?
	A. Exclusion フィルタ + 適切レベル運用
	B. すべて ERROR
	C. 無視
	D. 監査ログ無効
3. 問題文 (遅延根因特定): 分散サービスp95増。最適な診断組合せ?
	A. Cloud Trace + Logging 相関
	B. BigQuery Export のみ
	C. DNS 解析
	D. Cloud NAT 監視
4. 問題文 (例外急増検知): 直近10分例外スパイク。即通知構成は?
	A. Error Reporting + アラートポリシ
	B. 月次メール
	C. DNS TTL
	D. VPC Flow Logs
5. 問題文 (SLO 運用 / デプロイ判断): エラーバジェット枯渇近い。最適なアクションは?
	A. デプロイフリーズ + 改善優先
	B. さらに高速リリース
	C. 監視停止
	D. ラベル削除
6. 問題文 (コスト異常検知 / 早期): 日次費用急上昇。取り得る初期自動検知仕組みは?
	A. 変化率アラート (Billing Export + 定期クエリ)
	B. 週次手動
	C. 放置
	D. DNS 変更
7. 問題文 (サービス間依存 / SLA): 依存API遅延でカスケード。早期把握指標は?
	A. 外部依存のレイテンシ個別メトリク
	B. インスタンス名
	C. DNSレコード数
	D. GCSオブジェクト数
8. 問題文 (運用 Runbook 自動化): 再現性高く一次対応を自動/半自動化したい。初手は?
	A. 定型手順を Cloud Functions / Workflows 化
	B. 担当者の記憶
	C. 監査ログ停止
	D. 反復タスクを手動維持
9. 問題文 (Profiling / CPU ピーク): 常時 CPU 高騰。調査第一歩は?
	A. Cloud Profiler でホットスポット特定
	B. GCS バケット数
	C. DNS クエリ
	D. NAT ポート
10. 問題文 (デプロイ後エラー増 / 自動ロールバック判定): 新バージョン後エラーレート増。最適な自動判定は?
	A. カナリア + Monitoring 指標判定
	B. 手動メール
	C. 無視
	D. TTL 延長
11. 問題文 (ログ→メトリク): 特定 ERROR パターン閾値でアラート。手段は?
	A. Log-based Metric + Alert Policy
	B. DNS Log
	C. 手動 grep
	D. 無効
12. 問題文 (集中ドメイン問題判別): 例外の多くが1マイクロサービス集中。効率的特定手段は?
	A. Error Reporting サービス別集計
	B. DNS 比較
	C. GCS サイズ
	D. NAT ルーティング
13. 問題文 (トレースサンプリング調整): トラフィック増でコスト上昇。精度確保しコスト管理する調整は?
	A. サンプリング率最適化 + 代表トランザクション確保
	B. 全削除
	C. 100%固定
	D. 0%
14. 問題文 (ログ多段出力抑制): 重複ログ (アプリ+LB) が課金増。軽減策は?
	A. 重複無効化 or 除外フィルタ
	B. 全レベルDEBUG
	C. 何もしない
	D. 監査ログ停止
15. 問題文 (構成変更監査): IAM 改変ドリフトを週次検出。データソースは?
	A. Admin Activity Audit Logs -> BigQuery 差分
	B. DNS ログ
	C. GCS アクセスログのみ
	D. Profiler
16. 問題文 (容量予兆検知): ディスク増加トレンド早期検知。手法は?
	A. 増加率ベースのアラート (指標派生)
	B. 満杯後対応
	C. ログ削除
	D. DNS TTL
17. 問題文 (アラートノイズ最適化): 頻発アラートで疲弊。改善優先度は?
	A. 重複抑制 / 階層化 / 通知チャネル最適化
	B. 通知宛先増加
	C. すべてメール
	D. 無視
18. 問題文 (MTTR 改善 / Runbook): インシデント初動属人化。改善策は?
	A. 標準化 Runbook + 自動化ステップ
	B. 口頭伝承
	C. 後回し
	D. 無視
19. 問題文 (リージョン障害可視化): 外形監視不足。追加すべき?
	A. Uptime Check + SLA 指標連動
	B. DNS TTL
	C. GCS バケット
	D. NAT ポート
20. 問題文 (カナリア評価指標選定): 成功/失敗判断で最も直接的影響指標は?
	A. 適切なユーザ中心レイテンシ + エラーレート
	B. デプロイ時間
	C. DNS 数
	D. インスタンス名

## 暗記Check
- Burn Rate: 短期&長期組合せ
- Log-based Metric → Alert
- Error Reporting: スタック自動集約
