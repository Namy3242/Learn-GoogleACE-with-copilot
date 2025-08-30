# 05 運用 / 監視 Overview

## 目的
可観測性 (Observability) を確立し、異常を迅速検知/対応。

## コア要素
- Logging: Log Router, ルータシンク, Exclusion
- Metrics: Cloud Monitoring 指標 (システム/カスタム/ログベース)
- Tracing: Cloud Trace (レイテンシ分解)
- Error Reporting: 例外集約
- Profiler: CPU/メモリホットスポット
- Debugger: 実行中コードの変数確認

## SLO とアラート
SLO 定義 → Burn rate アラート (短期+長期ウィンドウ)。

## ログエクスポート設計
- 長期分析: BigQuery
- アーカイブ: Cloud Storage (低コスト)
- SIEM 連携: Pub/Sub

## ベストプラクティス
- 例外集約基盤 (Error Reporting) を有効化
- ラベル (env, service, version) で次元付与
- ログレベル適正化 (INFO 過多削減)
