---
title: "2026-11-23 - Radius Server - Learning Point 86"
tags:
  - learning
  - radius-server
created: 2026-11-23
---

# The RADIUS Server as an Authentication Broker: Delegating the Hard Part

## English

A RADIUS server rarely decides on its own whether a password is correct. In most real deployments it acts as a broker: it terminates the network-facing protocol, then hands the actual credential check to something else — an LDAP directory, a Kerberos realm, a SQL table, a RADIUS upstream, or a token validation service. The RADIUS server's job is to translate a network access request into whatever the identity store understands, then translate the answer back into RADIUS attributes. This separation matters because credential storage, password policy, and account lifecycle usually belong to a directory team, while network admission belongs to the network team. The RADIUS tier becomes the meeting point.

The translation is where the subtle bugs live. A directory may return a distinguished name, group memberships, and an account-locked flag; RADIUS needs a yes/no plus optional reply attributes. Mapping is never automatic. For example, an LDAP bind that succeeds proves the password, but it says nothing about whether the account is disabled in a separate HR system — so a well-built RADIUS policy often layers an extra check (like an LDAP filter on an attribute) before issuing Access-Accept. Similarly, group membership must be mapped to a policy decision: is 'cn=staff' enough, or does the user also need 'cn=vpn-users'?

There is also an important distinction between authentication delegation and authorization delegation. Some backends (like a plain LDAP bind) only answer 'is this credential valid?'. Others (like a RADIUS upstream or an OAuth introspection endpoint) can return rich authorization data. When the backend is dumb, the RADIUS server must own the policy. When the backend is smart, the RADIUS server becomes a thinner translator. Deciding which side owns policy is a design choice you must make deliberately, because splitting it accidentally produces systems where nobody can explain why a particular user got in.

Failure semantics differ sharply across backends. If LDAP is unreachable, do you reject the user (fail-closed) or fall back to a local cache of recent successful logins (fail-open-ish)? If a token service times out, does the whole login hang for the NAS timeout, or does the RADIUS server return Access-Reject quickly? These choices interact with the NAS's retransmission behaviour, so a slow backend can look like a dead RADIUS server from the switch's point of view. Good deployments set explicit backend timeouts shorter than the NAS retransmit interval, so the RADIUS server always answers in time with a meaningful code.

Finally, brokering has security implications. Every credential passed from RADIUS to a backend is a secret in transit; if the hop is plain LDAP on port 389, the password crosses the wire in a form the network can read. Modern practice wraps these hops in TLS or uses SASL with integrity protection. The mental model is: RADIUS is not the vault, it is the clerk at the counter who walks your request to the vault and brings back an answer — so the corridor between clerk and vault must be as guarded as the vault itself.

## 中文

RADIUS 伺服器通常唔會單靠自己判斷密碼啱唔啱。喺大多數真實部署入面，佢扮演嘅係「中間人」角色：先接收面向網路嘅協定，然後將真正嘅憑證核對交畀其他系統——可能係 LDAP 目錄、Kerberos 領域、SQL 資料表、上游 RADIUS，或者權杖驗證服務。RADIUS 伺服器嘅工作，就係將一個網路存取請求翻譯成身分儲存庫明白嘅嘢，再將答案翻譯返做 RADIUS 屬性。呢個分工好重要，因為憑證儲存、密碼政策同帳戶生命週期通常屬於目錄團隊，而網路准入就屬於網路團隊。RADIUS 層就係兩者交匯嘅地方。

翻譯嘅過程就係微妙 bug 嘅溫床。目錄可能回傳一個辨別名稱（distinguished name）、群組成員資格，同一個帳戶鎖定旗標；但 RADIUS 只需要一個「是／否」加埋可選嘅回覆屬性。呢個對應永遠唔會自動發生。舉例：一次 LDAP bind 成功，證明咗密碼正確，但完全冇講到個帳戶喺另一個 HR 系統入面係咪已經停用——所以一個做得好嘅 RADIUS 政策，往往會喺發出 Access-Accept 之前加多一層檢查（例如用 LDAP filter 查某個屬性）。同樣道理，群組成員資格要對應到政策決定：淨係『cn=staff』夠唔夠？定係要同時有『cn=vpn-users』？

仲有一個重要分別：認證委派同授權委派係兩回事。有啲後端（例如純 LDAP bind）只會答『呢個憑證有冇效？』。另一些後端（例如上游 RADIUS 或者 OAuth introspection 端點）就可以回傳豐富嘅授權資料。當後端好笨嘅時候，RADIUS 伺服器就要自己揸住政策；當後端好聰明嘅時候，RADIUS 伺服器就變成一個較薄嘅翻譯層。邊一方擁有政策，係一個你必須刻意作出嘅設計選擇，因為一旦唔小心將佢哋拆開，就會出現「冇人解釋得到點解某個使用者入到嚟」嘅系統。

唔同後端嘅失敗語意差異好大。如果 LDAP 連唔到，你會拒絕使用者（fail-closed），定係退返去一個最近成功登入嘅本機快取（偏 fail-open）？如果權杖服務逾時，成個登入會唔會卡到 NAS 逾時為止，定係 RADIUS 伺服器會快快趣回一個 Access-Reject？呢啲選擇會同 NAS 嘅重傳行為互相影響，所以一個慢嘅後端，喺交換機眼中就好似一部死咗嘅 RADIUS 伺服器。好嘅部署會設定明確嘅後端逾時，短過 NAS 重傳間隔，令 RADIUS 伺服器永遠都能夠及時回答一個有意思嘅程式碼。

最後，中間人角色有保安含意。每一個由 RADIUS 傳去後端嘅憑證，都係傳輸中嘅秘密；如果嗰一跳係 port 389 嘅明文 LDAP，密碼就會以網路讀得到嘅形式經過線路。現代做法會用 TLS 包住呢啲跳，或者用有完整性保護嘅 SASL。個心智模型係：RADIUS 唔係保險庫，佢係櫃檯嗰位職員，幫你行去保險庫攞答案返嚟——所以職員同保險庫之間嘅走廊，要同保險庫本身一樣咁受保護。

## Key Takeaway

A RADIUS server usually brokers authentication to a directory or token service rather than deciding alone, so the backend's failure semantics and the policy ownership split must be designed deliberately.

## Related Concepts
- LDAP bind and directory delegation
- Fail-open versus fail-closed backend handling

## Diagram
```mermaid
flowchart TD
    A[Network Access Request] --> B[RADIUS Server]
    B --> C[Translate to Identity Store]
    C --> D[LDAP Directory]
    C --> E[Kerberos Realm]
    C --> F[SQL Table]
    C --> G[Token Service]
    D --> H[Translate Answer to RADIUS]
    E --> H
    F --> H
    G --> H
    H --> I[Access Accept or Reject]
```
