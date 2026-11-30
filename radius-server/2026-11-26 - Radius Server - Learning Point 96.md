---
title: "2026-11-26 - Radius Server - Learning Point 96"
tags:
  - learning
  - radius-server
created: 2026-11-26
---

# The Realm as a Routing Key and a Trust Boundary

## English

In RADIUS, a realm is the server-side policy label used to decide which server should handle a proxied request. It is usually taken from the part of the User-Name after the '@' (RFC 2865's 'named realm'), but the RFC explicitly allows a 'numbered realm' where the forwarding server routes on other criteria such as Called-Station-Id. There is no generic RADIUS 'Realm' attribute on the wire — realms are configuration, not protocol fields. When a user types alice@engineering.example, the server can split the string at the @ and use the suffix as a routing key: requests for @engineering.example go to the engineering policy tree, requests for @contractors.example go to a quarantined tree with stricter rules, and requests for @partner.example get proxied to a partner organisation's RADIUS server. This is how a single RADIUS tier serves many populations without a forest of separate servers. The realm is essentially a postal code on an envelope; the sorting office reads the code, not the name inside.

But the realm is also a trust boundary, and this is where deployments get into trouble. In EAP methods such as PEAP and TTLS, the outer User-Name is normally sent in cleartext before any TLS tunnel exists (unless EAP identity obfuscation, RFC 3748, is in use), so the realm is visible to anyone on the path. That means the realm leaks information: an attacker watching the wire learns which departments exist, which partners are federated, and roughly how many users belong to each. Worse, if the realm is used to decide which credential store to consult, an attacker who can rewrite the outer realm can steer an authentication attempt toward a weaker backend. A responsible design treats the outer realm as untrusted input and re-derives the authoritative realm from the inner identity after the tunnel opens.

Realm handling also interacts with identity normalisation. Two users may type Alice@Engineering.Example and alice@engineering.example, and the server must decide whether these are the same principal. Case-folding, stripping whitespace, and rejecting malformed realms before any lookup are cheap defences that prevent duplicate accounts and confusing audit trails. Some deployments go further and rewrite the User-Name before the lookup, replacing a legacy realm with a canonical one so that old clients keep working while the directory stays clean.

Finally, realms are the natural unit for delegated administration and for policy scoping. A university can hand the @students realm to one team and the @staff realm to another, each with its own group mappings, VLAN assignments, and accounting retention. When realms are used this way, they become a contract: the realm name is a promise about which policy tree will evaluate the request, and changing it is a breaking change that must be coordinated with every supplicant and proxy on the path.

## 中文

在 RADIUS 裡，realm（領域）是伺服器端用來決定「哪一台伺服器應該處理這筆代理請求」的策略標籤。它通常取自 User-Name 中 @ 號之後的部分（RFC 2865 所稱的「named realm」），但 RFC 亦明確容許「numbered realm」，即代理伺服器可依其他準則（例如 Called-Station-Id）來路由。線路上並不存在通用的 RADIUS「Realm」屬性——realm 是設定項，而不是協定欄位，而它絕不僅僅是裝飾。當使用者輸入 alice@engineering.example，伺服器可以在 @ 處切開字串，把字尾當成路由鍵：@engineering.example 的請求送去工程部的政策樹、@contractors.example 的請求送去規則更嚴的隔離樹、@partner.example 的請求則代理去夥伴機構的 RADIUS 伺服器。這就是一套 RADIUS 層可以服務多個族群、而不需要開一大堆獨立伺服器的方法。領域基本上就是信封上的郵區編碼；分揀中心看的是編碼，不是裡面的名字。

但領域同時也是一條信任邊界，這正是部署最容易出事的地方。在 PEAP、TTLS 這類 EAP 方法中，外層的 User-Name 預設是在任何 TLS 隧道建立之前以明文送出的（除非採用 EAP identity obfuscation，RFC 3748），所以路徑上任何人都看得到領域。換句話說，領域會洩漏資訊：線路上監聽的攻擊者會知道有哪些部門存在、哪些夥伴做了聯邦、每個族群大約有多少使用者。更糟的是，如果領域被用來決定查哪一個憑證儲存庫，一個能改寫外層領域的攻擊者，就可以把認證嘗試引導去較弱的後端。負責任的設計會把外層領域當成不可信輸入，並在隧道開啟之後，從內層身份重新推導出權威的領域。

領域處理亦與身份正規化（normalisation）互相牽扯。兩個使用者可能分別輸入 Alice@Engineering.Example 和 alice@engineering.example，伺服器必須決定這是否同一個主體。統一大小寫、去掉空白、以及在查詢之前先拒絕格式錯誤的領域，都是便宜又有效的防禦，可以避免重複帳號和混亂的稽核軌跡。有些部署走得更遠，在查詢之前改寫 User-Name，把舊領域換成標準領域，令舊客戶端繼續可用，同時保持目錄乾淨。

最後，領域是委派管理和政策劃分的自然單位。一所大學可以把 @students 領域交給一隊人、把 @staff 領域交給另一隊人，各自有自己的群組對應、VLAN 指派、以及會計保留政策。當領域這樣被使用時，它就變成一份契約：領域名稱是「哪一棵政策樹會評估這個請求」的承諾，改動它就是破壞性變更，必須與路徑上每一個 supplicant 和代理協調。

## Key Takeaway

The realm is both a routing key and an untrusted, leaky outer identity, so treat it as input to be validated and re-derive the authoritative identity after the tunnel opens.

## Related Concepts
- Outer vs inner identity in EAP
- Identity normalisation before lookup

## Diagram
```mermaid
flowchart TD
    A[User enters alice at engineering dot example] --> B[Split User Name at the at sign]
    B --> C[Extract outer realm suffix]
    C --> D[Realm as routing key]
    D --> E[Engineering policy tree]
    D --> F[Contractor quarantined tree]
    D --> G[Partner RADIUS proxy]
    C --> H[Realm as untrusted trust boundary]
    H --> I[Re derive realm from inner identity after tunnel]
```
