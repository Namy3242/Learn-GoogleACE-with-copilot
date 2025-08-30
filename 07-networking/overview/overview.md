# 07 ネットワーキング Overview

## 要点
- VPC: Global 論理ネットワーク / サブネットはリージョン
- Peering: 非透過 (transitive でない)
- Private Service Connect: サービスをプライベートエンドポイント公開
- Cloud Load Balancing: Global HTTPS / Internal / TCP/UDP
- Cloud NAT: 外向きのみ
- VPC SC: データ境界 (API レベル)

## アドレス計画
重複回避 / 余裕 CIDR / 拡張余地。

## LB 選定 quick
| 要件 | 種類 |
|------|------|
| Global HTTP(S) | External HTTPS LB |
| 内部 L7 | Internal HTTPS LB |
| TCP/UDP リージョン | Network / Internal TCP/UDP LB |
| Private Serverless | Serverless NEG + LB |
