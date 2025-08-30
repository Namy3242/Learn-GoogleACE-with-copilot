# 09 アプリモダナイゼーション Use Cases

## UC1: レガシーモノリス分割
Strangler Fig + API Gateway で新機能外出し。

## UC2: 監視強化
Service Mesh + Telemetry。

## シナリオ (App Modernization)
1. 問題文 (段階移行 / リスク低減): モノリス段階移行。パターンは?
	A. Strangler Fig
	B. Big Bang
	C. 手動一括
	D. 何もしない
2. 問題文 (サービス間通信 / Policy): mTLS + ルーティング制御 + 可視性。採用は?
	A. Service Mesh (ASM)
	B. 単純 LB
	C. NAT
	D. DNS
3. 問題文 (レイテンシ可視化 / 分散): 依存遅延特定。サービス?
	A. Cloud Trace / Service Mesh Telemetry
	B. DNS
	C. GCS
	D. NAT
4. 問題文 (構成差異管理 / 多環境): 環境差異が手動設定散在。解決策?
	A. IaC + Config as Code (Terraform + ConfigMaps/Secrets)
	B. 手動
	C. Git に貼付
	D. 共有ドキュメント
5. 問題文 (デプロイ頻度向上 / リスク管理): 安全高速リリース。組合せは?
	A. CI/CD + Canary + 自動ロールバック判定
	B. 年1回
	C. 手動のみ
	D. 直本番
6. 問題文 (イベント駆動疎結合): マイクロサービス間非同期。選択は?
	A. Pub/Sub
	B. Cloud CDN
	C. Cloud DNS
	D. NAT
7. 問題文 (シークレット外部化 / ランタイム取得): 既存コード改変最小でシークレット安全供給。
	A. Secret Manager
	B. 平文 env
	C. Git
	D. ハードコード
8. 問題文 (レポジトリ戦略 / 変更検出): モノレポで影響部分のみビルド。仕組みは?
	A. 変更パスフィルタ + Cloud Build
	B. 常時全ビルド
	C. 手動
	D. 放置
9. 問題文 (アーティファクト信頼 / 改ざん防止): 署名 & 検証パイプライン。構成は?
	A. Artifact Registry + 署名 + Binary Authorization
	B. 平文保存
	C. 署名無し
	D. FTP
10. 問題文 (メトリク改善 / DevOps 指標): MTTR 短縮指標? -> 主要 SLO 達成までの平均復旧時間

## 暗記Check
- Strangler Fig = 境界で段階移行
- Service Mesh = mTLS + traffic control + telemetry
