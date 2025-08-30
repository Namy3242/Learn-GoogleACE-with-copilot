# 06 セキュリティ / コンプライアンス Use Cases

## UC1: 秘密平文除去
Git に資格情報混入→ Secret Manager へ移行。

## UC2: バイナリ署名検証
Binary Authorization で未署名コンテナ拒否。

## UC3: データ越境制御
VPC Service Controls + Org Policy で流出境界。

## 試験シナリオ (Security)
1. 問題文 (鍵管理 / ローテ): 手動鍵管理遅延。推奨策は?
	A. Cloud KMS 自動ローテ
	B. 平文管理
	C. 無期限固定
	D. アプリ内暗号
2. 問題文 (シークレットアクセス最小化): 複数マイクロサービスで DB パス共有最少権限に。構成は?
	A. Secret Manager + サービス毎 IAM
	B. Git 平文
	C. 環境変数ハードコード
	D. 共有キー
3. 問題文 (データ分類 / マスキング): PII 含有不明。第一歩は?
	A. DLP API スキャンで分類
	B. 無視
	C. 暗号化禁止
	D. すべて削除
4. 問題文 (エグレス制御 / データ境界): 本番データの外部 exfil 防止。構成は?
	A. VPC Service Controls + IAP + Private Access
	B. すべて Public IP
	C. Cloud DNS のみ
	D. NAT 無効
5. 問題文 (署名検証 / サプライチェーン): GKE へ未スキャンイメージ拒否。構成は?
	A. Artifact Scanning + Binary Authorization ポリシ
	B. 無検証
	C. ログのみ
	D. DNS TTL
6. 問題文 (権限過剰検出 / 推奨活用): 不使用権限縮小。利用サービスは?
	A. IAM Recommender
	B. Cloud Profiler
	C. Cloud CDN
	D. Cloud Tasks
7. 問題文 (境界防御 / OWASP): 公開 HTTP サービスに L7 防御追加。最適は?
	A. Cloud Armor WAF + Rate Limiting
	B. VPC SC のみ
	C. NAT のみ
	D. GCS
8. 問題文 (アイデンティティフロント): 内部アプリ公開せずユーザ認証/IAM 制御。サービスは?
	A. Identity-Aware Proxy
	B. Cloud CDN
	C. Cloud SQL
	D. Cloud DNS
9. 問題文 (秘密アクセス監査): 誰が秘密にアクセスしたか調査。ソースは?
	A. Cloud Audit Logs (Secret Manager Data Access)
	B. VPC Flow Logs
	C. Cloud NAT Stats
	D. DNS Logs
10. 問題文 (キー漏洩即時対処): 外部流出疑い。初動は?
	A. 該当キー無効化/ローテ + 監査ログ調査
	B. 放置
	C. 全削除
	D. DNS 更新
11. 問題文 (KMS アクセス最小化): 暗号化/復号権限分離。ロール設計は?
	A. Encrypt/Decrypt を別サービスアカウント
	B. 全員 owner
	C. 共有キー
	D. viewer のみ
12. 問題文 (データ境界逸脱検知): 境界外アクセス試行早期検出。どのログ?
	A. VPC SC Access Denied ログ
	B. Cloud DNS
	C. Profiler
	D. Billing
13. 問題文 (PII 最小権限アクセス): 分析チーム読み取りのみ。構成は?
	A. BQ データセット dataViewer + 列マスキング (必要なら)
	B. admin 付与
	C. Owner
	D. 無制限
14. 問題文 (ネットワーク内製化 / 公開防止): GKE 内部サービスを外部へ晒さず使用。アプローチは?
	A. 内部 Load Balancer + Cloud Armor (内部) + IAP (要件次第)
	B. Public LB
	C. Public IP Pod
	D. 全開放 FW
15. 問題文 (脆弱性対応パイプライン): 新 CVE 対応高速化。自動化は?
	A. スキャン結果 Pub/Sub + チケット自動生成
	B. 放置
	C. 手動メール
	D. DNS TTL
16. 問題文 (秘密バージョンローテ): ロールアウト安全性担保。戦略は?
	A. 新バージョン並行発行→段階切替
	B. 即削除
	C. 変更しない
	D. 平文
17. 問題文 (構成ドリフト検知 / 監査): IAM 改変リアルタイム把握。手段は?
	A. Admin Activity ログ → Log-based Metric + アラート
	B. 毎年棚卸
	C. 放置
	D. DNS ログ
18. 問題文 (データ暗号鍵要件): 顧客提供キー利用 (BYOK) 必須。機能は?
	A. CMEK or CSEK (CMEK 推奨)
	B. 共有鍵
	C. 平文
	D. 自前暗号無使用
19. 問題文 (境界外コピー防止): GCS から Public コピー防止。構成は?
	A. VPC SC + IAM 制約 + Org Policy publicAccessPrevention=enforced
	B. Public ACL
	C. 無視
	D. DNS 変更
20. 問題文 (イメージ信頼鎖): 署名チェーン適用。必要要素は?
	A. 署名→Binary Authorization Policy→Enforce
	B. 無署名
	C. 暗号化不要
	D. CDN

## 暗記Check
- VPC SC: データ境界
- Binary Authorization: 署名検証
- Secret Manager: バージョン管理 + Audit
