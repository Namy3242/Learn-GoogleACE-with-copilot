# 02 設計と構成 サービス選択強化 S問題 解答・解説

対象: `use-cases.md` の S1〜S10

| 問題 | 正解 | 解説 |
|------|------|------|
|S1|A|Functions + Workflows + RM API + Terraform で最小構成プロビジョン自動化。|
|S2|B|Billing Budget Pub/Sub 通知でイベント駆動。|
|S3|B|Asset Inventory search-all-iam-policies が横断 IAM 抽出最適。|
|S4|C|外部IP禁止は Org で設定し継承。|
|S5|B|Asset (現状) + Audit Logs(操作) 突合。|
|S6|B|API 有効化を IaC 宣言: google_project_service。|
|S7|A|Policy Controller/Gatekeeper による Admission 制御。|
|S8|A|Asset 差分 + Function でドリフト検知。|
|S9|B|対象 Folder の一時 override が最小影響。|
|S10|A|IAM Recommender 定期分析。|
