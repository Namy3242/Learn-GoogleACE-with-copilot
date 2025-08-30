# 03 デプロイと実装 1〜30問 解答・解説

| # | 正解 | 解説 |
|---|------|------|
|1|B|アイドルゼロ/突発スケール/コンテナ→Cloud Run。|
|2|C|長時間 GPU + 安定少数→ 専用 GCE + CUD が割引最大。|
|3|C|NetworkPolicy/将来メッシュ→ GKE Standard。|
|4|A|Cloud Run リビジョンで割合調整。|
|5|B|Regional MIG + Terraform で自動復旧/冗長 & IaC。|
|6|B|Terraform 導入 + plan 差分でレビュー/ドリフト検知基盤。|
|7|B|Secret Manager ランタイム取得でローテ容易。|
|8|A|Artifact Registry 近接リージョンで高速/制限回避。|
|9|B|依存順序と失敗即停止で安全。|
|10|B|Terraform が主流/コミュニティ豊富。|
|11|A|複数リージョン Run + Global LB (Serverless NEG)。|
|12|A|Autopilot がノード管理不要 + Pod 単位。|
|13|A|Run のロールバック容易。|
|14|A|長時間処理向け (Run Jobs / GCE / GKE)。|
|15|A|CI で plan を Slack Webhook 通知。|
|16|A|共有ステップ化し再利用。|
|17|A|宣言的ツールで冪等性。|
|18|A|カナリア/Blue-Green + メトリク判定で自動化 & 安全。|
|19|A|Tag push トリガ + substitution でバージョン付与。|
|20|A|Service トラフィック戻し (Blue/Green)。|
|21|A|IaC + Policy as Code + plan 差分。|
|22|A|変更ディレクトリ検出で対象限定。|
|23|A|Cloud Deploy Canary + Monitoring 指標。|
|24|A|環境別 Secret バージョン管理。|
|25|A|Run で同時実行/ネットワーク/VPC 等差異考慮。|
|26|A|第2世代: 高リソース上限/コンカレンシー改善。|
|27|A|並列バッチは Run Jobs か GKE; 単一 GCE 不適。|
|28|A|公式メトリク concurrency/latency。|
|29|A|軽量ベース + distroless でサイズ縮小。|
|30|A|モジュール化が最初の再利用向上。|
