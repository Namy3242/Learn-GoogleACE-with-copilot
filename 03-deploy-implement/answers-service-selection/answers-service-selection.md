# 03 デプロイと実装 サービス選択強化 S問題 解答・解説

| 問題 | 正解 | 解説 |
|------|------|------|
|S1|B|Cloud Run + min-instances でコールドスタート低減と突発スケール。|
|S2|B|Cloud Deploy で段階パイプライン + ゲート、Cloud Build がビルド/テスト。|
|S3|A|長時間バッチ/再試行管理は Cloud Run Jobs。Functions 第1世代は実行時間制限。|
|S4|A|Artifact Registry Scanning で脆弱性、Binary Authorization で署名/ポリシー。|
|S5|A|少量トラフィック HTTP API を最小運用で → Cloud Run。|
|S6|B|WIF で GitHub OIDC 直接、キー不要。|
|S7|A|Terraform plan を Cloud Build が PR コメント化で差分可視化。|
|S8|A|Cloud Deploy カナリア + 監視連携で自動解析/判定。|
|S9|B|Terraform モジュール化 + remote state で宣言的管理。|
|S10|A|Secret Manager から runtime 取得で再ビルド不要。|
