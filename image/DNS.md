# タイトル

Special Thanks  
https://github.com/tky0084/Azure-DNS-Log-Analysis/tree/main

## 1 概要と目的

## 2 Azure Hub & Spoke/オンプレミス接続構成とは
今回のハンズオン構成は、Azure上に社内ネットワークを作り、Azure Firewallで通信を管理しながら、オンプレミスのActive DirectoryをDNSサーバーとして利用する環境。

まず次の3つの役割を理解する
| | |
| ---- | ---- |
| Hub & Spoke | ネットワークを役割ごとに分ける仕組み |
| Azure Firewall | ネットワーク間の通信を制御する仕組み |
| Azure DNS Private Resolver | AzureとオンプレミスのDNS名前解決をつなぐ仕組み|

<br>

## 2-1 Hub & Spoke
Hub & Spoke は、ネットワークを「中心」と「枝」に分ける構成方式。

| ネットワーク | 役割 | 今回の用途 |
| ---- | ---- | ---- |
| Hub | 中心となるネットワーク | Firewall、DNS、VPN Gatewayを配置 |
| Spoke | Hubにつながるネットワーク | Azure VMなどの業務リソースを配置 |

身近な例でいうと、会社の建物に例えられます。
- Hub：会社の受付・管理室
- Spoke：各部署の部屋
- Azure Firewall：会社の出入口にいる警備員
- VPN Gateway：本社と別拠点をつなぐ専用通路

Spokeから外部や別ネットワークへ通信するときに、Hubに配置したAzure Firewallを経由させることで、通信を一元管理できる。

<br>

>なぜHubとSpokeに分けるの？
主な理由は3つ。
1. セキュリティの集中管理：FirewallをHubに集約できる。
2. 管理の効率化：複数のSpokeで共通のネットワーク機能を利用できる。
3. 拡張性：Spokeを追加してもHubの共通機能を再利用できる。

<br>

## 3 Azureリソースについて

## 3-1 Azure Firewall
**役割：通信を監視・制御する**  
Azure内のネットワークや外部ネットワークとの通信を制御するサービス  
※今回の構成では、Spokeからの通信をAzure Firewallに経由させる  

→そのために使用するのが **ルートテーブル（UDR）**

〔設定例〕
| 設定項目 | 設定例 |
| ---- | ---- |
| アドレスプレフィックス | 0.0.0.0/0 |
| ネクストホップの種類 | Virtual appliance |
| ネクストホップアドレス | Azure FirewallのプライベートIP |

> 上記の解説
1. VMがインターネットにアクセスしようとする
2. ルートテーブルによってAzure Firewallに転送
3. Azure Firewallが通信を許可するか確認する
4. 許可された通信がインターネットへ

※0.0.0.0/0 は、より具体的なルートが存在しない場合の、すべてのIPv4宛て通信を表します。

<br>

## 3-2 Azure DNS Private Resolver
**役割：Azure VMからオンプレミスのDNSサーバーへ問い合わせを転送する**
Azureと**オンプレミスのDNS**をつなぐサービス

> DNSとは何？

例えば、ブラウザで以下のURLにアクセスする。

`server.test.co.jp`

コンピューターは通信するためにIPアドレスが必要。  
DNSは、ドメイン名からIPアドレスを調べる仕組み。

つまり、DNSはインターネットや社内ネットワークにおける電話帳のようなもの。

今回のハンズオン構成では、DNS Private Resolverに2種類のEndpointを作成。

<br>

> Inbound Endpoint（インバウンドエンドポイント）
＝受け取る側
- Azure内のVMなどからDNS問い合わせを受け取る。
- DNS問い合わせを受け付けるための**プライベートIPアドレス**を持つ。
- 今回はSpokeからのDNS問い合わせを受け取る。

<br>

> Outbound Endpoint（アウトバウンドエンドポイント）
＝送り出す側
- Azureから外部のDNSサーバーへDNS問い合わせを転送する。
- 今回は***オンプレミスのActive Directory**にDNS問い合わせを転送する。

| Endpoint | 今回の役割 |
| ---- | ---- |
| Inbound | SpokeからのDNS問い合わせを受信 |
| Outbound | オンプレミスのADへ問い合わせを転送 |

※注意：InboundとOutboundにはそれぞれ専用のサブネットが必要。  
　　　　他のリソースと共用できません。

<br>

## 3-3 DNS Forwarding Ruleset（DNS転送ルールセット）
DNS問い合わせをどこに転送するか決めるルール  
DNS Private ResolverのOutbound Endpointと関連付けて利用する。

〔設定例〕
| 項目 | 設定例 |
| ---- | ---- |
| ドメイン名 | test.co.jp |
| 転送先DNSサーバー | ADサーバー1のIP |
| 代替DNSサーバー | ADサーバー2のIP |
| ポート | 53 |
| プロトコル | UDP/TCP |

この設定によって、test.co.jp の名前解決要求を**オンプレミスのADサーバー**へ転送できます。

※補足： DNS Forwarding RulesetをHub VNetに適用するには、Hub VNetとルールセットのVirtual Network Linkを構成する。  
今回のようにSpokeのDNSサーバーをHubのInbound Endpointに指定する方式では、Hub側で受信したDNS問い合わせにルールセットを適用する構成が考えられる。  
Inbound EndpointのあるHubに、Inbound Endpoint自身へ転送するルールを設定するとDNSループになるため注意する。

<br>

## 3-4 VPN Gateway
**役割：AzureのHub VNetとオンプレミスネットワークをVPN接続する**
Azureとオンプレミスを安全につなぐサービス

VPNを利用することで、インターネットなどの公衆ネットワークを経由しながら、暗号化された通信経路を構築できる。

今回の構成では、Azure側とオンプレミス側にそれぞれVPN接続のための仕組みを用意。
- Azure側：VPN Gateway
- オンプレミス側：VPN装置、またはVPN接続を構成したゲートウェイ

<br>

## 3-5 Log Analytics Workspace
**役割：Azure内のさまざまなログを集めて、問題の調査や通信状況の確認に利用する**
ログを集約して検索・分析する場所

今回の構成では、主に以下のログを集約。
- 仮想ネットワークフローログの分析結果
- DNS Resolver Policyの診断ログ

例えば、以下のような調査ができる。
- どのIPアドレスから通信が発生したのか？
- どのIPアドレスに通信したのか？
- DNSでどのドメイン名を問い合わせたのか？
- DNSの問い合わせが許可されたのか、ブロックされたのか？