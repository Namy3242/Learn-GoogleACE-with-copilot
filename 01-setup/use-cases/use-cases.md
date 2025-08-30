# 01 環境準備 Use Cases

## UC1: 新規プロジェクトと課金紐付け
シナリオ: 開発用 sandbox を迅速に作成。
Steps:
1. `gcloud projects create dev-sandbox-<UNIQ>`
2. `gcloud beta billing projects link dev-sandbox-<UNIQ> --billing-account=<BILLING_ID>`
3. `gcloud services enable compute.googleapis.com artifactregistry.googleapis.com`
Check: `gcloud compute regions list`
Pitfall: Billing未紐付けだとAPI有効化失敗。

## UC2: 権限最小化したデプロイ担当ロール
Goal: Compute Engine のみ操作可能。
1. `roles/compute.instanceAdmin.v1` + `roles/iam.serviceAccountUser`
2. ネットワーク作成権限必要なら `roles/compute.networkAdmin`
確認: `gcloud projects get-iam-policy <PROJECT>`

## UC3: サービスアカウント & キー不要運用
Goal: GitHub Actions から Terraform 実行。
Approach: Workload Identity Federation (OIDC)。
Key Points: フェデレーションプール -> プロバイダ -> SA とバインド。
試験観点: キー漏洩リスク低減。

## UC4: 複数構成プロファイル
Goal: dev と prod プロジェクトを簡単に切替。
```
gcloud config configurations create dev
gcloud config set project prj-dev-app
...
gcloud config configurations create prod
```
List: `gcloud config configurations list`
Activate: `gcloud config configurations activate prod`

## UC5: API有効化スクリプト
```
APIS=(compute.googleapis.com run.googleapis.com container.googleapis.com cloudbuild.googleapis.com logging.googleapis.com monitoring.googleapis.com sqladmin.googleapis.com)
for A in ${APIS[@]}; do gcloud services enable $A; done
```
Note: 並列化不可で順序気にせずOK。

## UC6: 組織/フォルダ構造設計
Scenario: 事業部x環境。 `folders/{division}/{env}/{project}`
Rationale: IAM継承で運用軽減。
Exam: Folderレベルで監査/制限したい要件を識別。

## 試験シナリオパターン (Setup)
1. 問題文 (階層設計と権限継承): 大企業が買収したスタートアップ環境を統合する。以後増える関連プロジェクトをセキュリティ部門が自動的に監査閲覧 (Viewer/Logs Viewer) でき、開発側へ過剰権限を与えない標準構成を最小運用で確立したい。どの設計が将来拡張と最小運用を同時達成するか?
	A. 全プロジェクトに手動で Owner をセキュリティ部門へ付与
	B. 各新規プロジェクトごとに Logs Viewer を個別付与
	C. 新規 Folder を作成しそこへプロジェクトを移動、Folder に Viewer/Logs Viewer 付与
	D. ラベル監査のみで権限付与は行わない
2. 問題文 (API 有効化): 新任エンジニアが `gcloud compute instances list` 実行で "API not enabled"。IAM 権限は Viewer で要件満たす。追加のロール拡張を避けつつ、最速かつ恒久的に解消する対応は?
	A. Editor ロールを追加する
	B. `gcloud init` を再実行
	C. Compute Engine API を有効化する
	D. 新規プロジェクトを作り直す
3. 問題文 (環境取り違え防止): CLI 作業で dev と prod を頻繁に誤り本番誤デプロイが発生。CLI 運用を継続しつつ誤操作リスクを構成で低減する最も直接的な対策は?
	A. Owner ロールを付与し失敗を防ぐ
	B. gcloud configuration を環境別に分離し明示切替
	C. 両環境を同一プロジェクトへ統合
	D. Default Compute サービスアカウントを共通利用
4. 問題文 (鍵レス移行戦略): サービスアカウントキー (JSON) が様々な自動化で散在。稼働中ワークフローを止めず段階的に漏洩リスクを低減する推奨戦略は?
	A. 直ちに全キー削除
	B. 新キー発行し旧キー並行保持
	C. Workload Identity Federation 導入し段階的にキー無効化
	D. キーを暗号化してリポジトリに整理保存
5. 問題文 (一時環境コスト最適化): 放置サンドボックスが月次コスト増。人的運用を増やさず自動的に期限切れ資源を停止/削除しコスト最適化する仕組みは?
	A. CUD 契約を購入
	B. VM に Autoscaler 付与
	C. 期限ラベル + Scheduler/Function で停止/削除
	D. Production フォルダへ移動して監視
6. 問題文 (API 有効化の IaC): 手動 API 有効化漏れで CI が失敗。環境再現性と idempotent 性を確保する最善アプローチは?
	A. 毎回手動有効化チェックリスト運用
	B. Terraform `google_project_service` 等で明示宣言
	C. 全員に Editor 権限付与
	D. Cloud Shell 再起動
7. 問題文 (プロジェクト復旧): 誤って削除して 10 日経過のプロジェクトを最速で復旧したい。適切な手順は?
	A. 新規作成し再設定
	B. 60日後スナップショット復旧
	C. 削除保留中プロジェクトを Undelete
	D. 設定ファイル複製で再構築
8. 問題文 (ドメイン制限): 個人 Gmail 等のアカウントが本番プロジェクトへ権限付与される事故を技術的に防止したい。組織レベルで適用すべき制御は?
	A. IAM で個人アカウントを削除し続ける運用
	B. Org Policy `constraints/iam.allowedPolicyMemberDomains` を設定
	C. Billing で個人使用拒否
	D. ラベルで区別
9. 問題文 (未使用 SA キー検出): 90 日以上使われていないサービスアカウントキーを特定したい。どの監査データを確認するか?
	A. Cloud Audit Logs の Service Account Key usage ログ
	B. Cloud Monitoring CPU メトリク
	C. Cloud Build ログ
	D. gcloud config list 出力
10. 問題文 (ツールチェーン標準化): ローカル端末で gcloud バージョン差異が不具合原因。追加構築コストを抑えつつ統一する最も簡易な方法は?
	A. 各自手動アップデート通知
	B. Cloud Shell のみ利用強制
	C. コンテナ化した標準 developer image を配布
	D. OSごとに異なる設定推奨
11. 問題文 (命名標準化): 将来の検索性 / 自動化 / 多環境対応を考慮し、命名規則へリージョン・環境コードなどの構造化接頭辞を含めるべきか。最適な方針は?
	A. 何も入れない
	B. 一意 ID のみ
	C. 目的/環境/リージョンを意味的接頭辞で標準化
	D. ランダムUUIDのみ
12. 問題文 (デフォルト VPC 排除): 新規プロジェクト作成後のデフォルト VPC (不要) を自動で安全に除去し標準ネットワークを強制する手段は?
	A. 毎回手動削除手順書
	B. org policy で自動削除
	C. Cloud Function / Cloud Build Trigger で作成イベント後スクリプト実行
	D. 無視
13. 問題文 (最小権限付与): Terraform 実行用 SA が GCE インスタンス作成失敗 (PERMISSION_DENIED)。必要最小限で追加すべきロール組合せは?
	A. roles/owner
	B. roles/compute.instanceAdmin.v1 + roles/iam.serviceAccountUser
	C. roles/editor
	D. roles/viewer
14. 問題文 (API 廃止手順): 利用されていない API を安全に無効化したい。影響最小化のため最初に行うべき作業は?
	A. 全部即無効
	B. 利用ログ分析
	C. Editor に委譲
	D. コスト額のみ見る
15. 問題文 (操作主体検証): CI / ローカル実行前に意図しないアカウント/プロジェクトでの操作を自動検出するために確認すべきコマンド出力は?
	A. gcloud components list
	B. gcloud auth list と active configuration
	C. gcloud feedback
	D. gcloud topic list
16. 問題文 (オンボーディング自動化): 新入社員向けに標準ツール/権限/設定を一括適用しヒューマンエラーと時間を最小化したい。最も再現性が高いアプローチは?
	A. 手順書
	B. 動画
	C. IaC + スクリプト一括
	D. 個別指導
17. 問題文 (オフボーディング管理): 退職後もアクセスが残るリスクを排除するため、自動検出/除去を可能にする仕組みは?
	A. 手動棚卸
	B. 条件付きロール追加
	C. Directory 連携 + Cloud Asset 差分
	D. プロジェクト削除
18. 問題文 (外部 CI 連携): GitHub など外部 OIDC プロバイダから鍵レスで短期資格を発行し GCP へアクセスしたい。利用する機能は?
	A. SAキー発行
	B. Workload Identity Federation
	C. Cloud NAT
	D. Shielded VM
19. 問題文 (Billing 前置チェック): 新規プロジェクトへの課金アカウント紐付け忘れでデプロイ失敗が発生。どのパイプライン段階に自動チェックを組み込むべきか?
	A. デプロイ後
	B. Cloud Build / Terraform plan 前
	C. ログイン時
	D. 本番のみ
20. 問題文 (Billing 移行): 個人カードで紐付いた Billing Account を組織管理アカウントへ中断なく移行する安全な手順は?
	A. 即削除
	B. プロジェクト停止
	C. 新Billingリンク→確認→旧解除
	D. 何もしない
21. 問題文 (プロビジョンガバナンス): プロジェクト作成をワークフローによる承認制にし、記録と再現性を持たせたい。最適なサーバレス構成は?
	A. Owner乱用
	B. Functions + Workflows + Admin API
	C. 手動メール
	D. Slack通知のみ
22. 問題文 (利用レポート自動化): 週次で API 利用状況を取得し可視化/通知したい。最小構成の自動化手段は?
	A. 手動コピー
	B. Scheduler で gcloud 実行
	C. 監査ログ無効
	D. DNS 設定
23. 問題文 (過剰権限防止): Default Compute SA に Editor を付与するプラクティスを禁止・検出したい。最も継続的な抑止策は?
	A. 放置
	B. Deny のみ
	C. CI ポリシーチェック + ガイド
	D. 全員Owner
24. 問題文 (Billing 切替順序): 稼働中プロジェクトの Billing Account を切替える際の推奨順序は?
	A. 旧削除→新付与
	B. 新リンク→確認→旧解除
	C. 全API無効→移行
	D. ランダム
25. 問題文 (廃止情報トラッキング): Deprecation 情報を自動取得し影響評価を行いたい。最初に仕込むべき検知手段は?
	A. Release Notes 自動取得
	B. 何もしない
	C. 手動チェック
	D. 口コミ
26. 問題文 (一括ラベリング): 100 プロジェクトへ統一的に owner ラベルを適用し継続可能な形にしたい。どのアプローチが再現性と保守性が高いか?
	A. 手動
	B. Asset + スクリプト or Terraform ループ
	C. メール
	D. 放置
27. 問題文 (階層リファクタ): Organization 直下に大量プロジェクトが散在し権限/ポリシー適用が煩雑。再構成の最初のアクションは?
	A. 削除
	B. Folder 階層設計
	C. Owner 追加
	D. ラベル付与
28. 問題文 (Billing 権限制御): 個人ユーザが勝手に Billing Account を新規プロジェクトへ紐付ける行為を防止する制御は?
	A. Billing Admin 限定
	B. Editor 任せ
	C. ラベル制御
	D. Cloud NAT
29. 問題文 (入力生産性向上): gcloud コマンド typo による手戻りを減らし生産性を改善する手軽な手段は?
	A. 手動再入力
	B. エイリアス/スニペット
	C. 放置
	D. Owner 付与
30. 問題文 (Cloud Shell 容量管理): Cloud Shell のホーム容量不足が頻発。永続ストレージ代替として推奨される運用は?
	A. 外部(GCS/Repo)へ退避
	B. 放置
	C. 新プロジェクト
	D. Owner 付与

## 暗記Check
- プロジェクト削除猶予? -> 30日
- API有効化コマンド? -> `gcloud services enable`
- SAにユーザがインスタンス起動権限付与? -> `roles/iam.serviceAccountUser`
