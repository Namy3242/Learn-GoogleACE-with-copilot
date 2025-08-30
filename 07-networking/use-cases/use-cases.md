# 07 ネットワーキング Use Cases

## UC1: Shared VPC
複数プロジェクト (Service) を中央 Host VPC で接続。

## UC2: Private Service Connect (PSC)
内部クライアントから Google API / あるいは自社サービスをプライベート公開。

## UC3: Cloud NAT
外部向けのみ egress 必要な Private VM 群。

## シナリオ問題 (Networking)
1. 問題文 (非透過 Peering 認識): 3 VPC A-B, B-C 接続。A-C 通信必要。最小追加は?
	A. A-C Peering
	B. 何もしない
	C. B を Transit として利用可
	D. DNS 変更
2. 問題文 (オンプレ接続 / 帯域要件): 安定大容量。選択は?
	A. Dedicated Interconnect
	B. Cloud VPN 単独
	C. Cloud NAT
	D. CDN
3. 問題文 (ハイブリッド冗長): VPN フェイルオーバ + 高帯域。構成は?
	A. Interconnect + Cloud VPN (HA)
	B. 単一 VPN
	C. NAT
	D. DNS
4. 問題文 (内部サービス公開 / 認証): 内部 HTTP サービスを外部 Public 化せず社内ユーザのみ。選択は?
	A. IAP + Internal HTTPS LB
	B. External LB 公開
	C. Cloud DNS Public
	D. Anycast BGP
5. 問題文 (サーバレス私設接続): Cloud Run から Cloud SQL Private 接続。必要構成は?
	A. Serverless VPC Connector
	B. Cloud NAT のみ
	C. Public IP
	D. DNS 切替
6. 問題文 (egress 固定IP): 外部SaaS にソースIP ホワイトリスト。サーバレス。解決は?
	A. Serverless VPC Connector + Cloud NAT 固定IP
	B. Public IP 共有
	C. GCE 経由転送
	D. 不可
7. 問題文 (負荷分散種別): グローバルHTTPS + WAF + CDN 必須。構成は?
	A. Global External HTTPS LB + Cloud Armor + Cloud CDN
	B. Regional TCP LB
	C. Internal LB
	D. DNS RR
8. 問題文 (プライベート API アクセス): プライベートのみで Cloud Storage へ。必要は?
	A. Private Service Connect エンドポイント or Private Google Access
	B. Public proxy
	C. NAT 無
	D. DNS Public
9. 問題文 (サービス間通信制御 / L7): Pod 間 L7 制御強化。採用は?
	A. Service Mesh (Anthos Service Mesh) + Policy
	B. 単純 FW
	C. DNS
	D. NAT
10. 問題文 (VPC SC vs IAP 違い): どちらが API/Data exfil 境界強化? -> VPC SC

## 暗記Check
- Peering 非透過
- Serverless Private = VPC Connector
- Interconnect 帯域 / VPN 暗号化
