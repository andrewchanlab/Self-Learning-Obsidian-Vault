---
title: "2026-12-06 - Radius Server - Learning Point 126"
tags:
  - learning
  - radius-server
created: 2026-12-06
---

# The Certificate You Did Not Know You Were Trusting: RADIUS Server Identity and the Supplicant's Blind Spot

## English

In an EAP-TLS, PEAP, or TTLS deployment, the supplicant validates the server's certificate before it sends any credential. That sounds like strong mutual authentication, but the security of the whole exchange depends on one configuration detail that is routinely wrong: what the supplicant is told to check. If the client profile says "trust any certificate from this CA" without pinning the expected server name, then any certificate signed by that CA — including one issued to an attacker's machine — will be accepted. The supplicant will happily build a TLS tunnel to the wrong server and hand over the inner credential.

The correct check has two parts. First, the certificate must chain to a trusted CA and be valid at the current time; this is standard X.509 path validation. Second, the subject or subjectAltName must match the expected identity of the RADIUS server, and that expectation must be configured explicitly on the supplicant, not inferred. Many enterprise Wi-Fi profiles expose a field for exactly this, and leaving it blank is the single most common cause of rogue-AP credential theft. The server name should match what is in the certificate's subjectAltName (usually a DNS name), and the comparison must be exact rather than a substring match.

There is a second layer: the certificate itself must be issued to the right entity with the right key usage. A server certificate for EAP should carry the serverAuth extended key usage and the appropriate subjectAltName; a certificate issued for client authentication is not a substitute. Some deployments also expect the EAP server to present a certificate whose subject matches the realm being authenticated, which lets a single RADIUS tier serve multiple realms while each realm's supplicants pin their own expected name. This is where certificate lifecycle discipline meets network access: an expired or misissued server certificate does not merely break one login, it breaks every login that pins that name.

On the server side, the mirror image matters too. The RADIUS server must validate the client certificate presented by the supplicant against the issuing CA, check revocation (CRL or OCSP), and reject certificates whose extended key usage does not permit client authentication. A server that accepts any client certificate signed by a broadly trusted CA is effectively accepting any device with a certificate from that CA, which may be far wider than the intended population. Revocation checking is the part most often skipped, and it is the only mechanism that lets you withdraw trust from a stolen laptop without reissuing every other certificate.

A practical way to reason about this is to treat the certificate as the server's name tag and the supplicant's pinning configuration as the guest list. The name tag can be forged if the guest list is not checked, and the guest list is useless if nobody updates it when people leave. Both sides of the EAP exchange therefore need an explicit, version-controlled configuration that states which CA, which name, and which revocation source are acceptable — and that configuration needs to be testable, because a misconfigured supplicant fails silently in the worst direction: it connects successfully to the wrong server.

## 中文

在 EAP-TLS、PEAP 或 TTLS 部署中，supplicant 會在送出任何憑證之前先驗證伺服器憑證。這聽起來像是強雙向認證，但整個交換的安全性取決於一個經常被設定錯誤的細節：supplicant 被要求檢查什麼。若客戶端設定檔寫著「信任此 CA 簽發的任何憑證」而沒有釘選預期的伺服器名稱，那麼由該 CA 簽發的任何憑證——包括簽給攻擊者機器的憑證——都會被接受。supplicant 會欣然與錯誤的伺服器建立 TLS 通道，並把內層憑證交出去。

正確的檢查有兩部分。第一，憑證必須鏈到受信任的 CA 且在當前時間有效；這是標準的 X.509 路徑驗證。第二，subject 或 subjectAltName 必須符合 RADIUS 伺服器的預期身分，而這份預期必須在 supplicant 上明確設定，不能靠推斷。許多企業 Wi-Fi 設定檔正好提供這樣一個欄位，而把它留空正是流氓 AP 竊取憑證最常見的單一原因。伺服器名稱應與憑證 subjectAltName 中的內容相符（通常是 DNS 名稱），而且比對必須是精確比對，不能是子字串比對。

還有第二層：憑證本身必須簽發給正確的實體，並帶有正確的金鑰用途。用於 EAP 的伺服器憑證應帶有 serverAuth 擴充金鑰用途與適當的 subjectAltName；簽發用於客戶端認證的憑證不能替代。有些部署還要求 EAP 伺服器出示的憑證其 subject 符合正在認證的 realm，這樣單一 RADIUS 層就能服務多個 realm，而每個 realm 的 supplicant 各自釘選自己的預期名稱。這正是憑證生命週期紀律與網路存取的交接點：一張過期或錯發的伺服器憑證，不只壞掉一次登入，而是壞掉所有釘選該名稱的登入。

在伺服器端，鏡像的那一面同樣重要。RADIUS 伺服器必須依據簽發 CA 驗證 supplicant 出示的客戶端憑證、檢查撤銷狀態（CRL 或 OCSP），並拒絕擴充金鑰用途不允許客戶端認證的憑證。若伺服器接受任何由廣泛受信任 CA 簽發的客戶端憑證，實際上等於接受該 CA 簽發憑證的任何裝置，而這個範圍可能遠大於原本的對象。撤銷檢查是最常被跳過的部分，而它正是唯一能讓你從被竊筆電撤回信任、而不必重簽其他所有憑證的機制。

一個實用的思考方式是：把憑證當成伺服器的名牌，把 supplicant 的釘選設定當成賓客名單。若不核對賓客名單，名牌可以被偽造；若有人離職時沒人更新名單，名單就形同虛設。因此 EAP 交換的兩端都需要一份明確、納入版本控制的設定，寫明可接受的 CA、名稱與撤銷來源——而且這份設定必須可測試，因為設定錯誤的 supplicant 會朝最糟的方向無聲失敗：它成功地連上了錯誤的伺服器。

## Key Takeaway

EAP mutual authentication is only as strong as the supplicant's server-name pinning and the server's client-certificate revocation checking; leave either implicit and the TLS tunnel protects the wrong conversation.

## Related Concepts
- TLS certificate lifecycle inside RADIUS
- Tunneling EAP: PEAP and TTLS

## Diagram
```mermaid
flowchart TD
    A[Supplicant starts EAP] --> B[Server presents certificate]
    B --> C{Chains to trusted CA and valid}
    C -->|no| D[Abort connection]
    C -->|yes| E{Server name pinned and exact match}
    E -->|no| F[Accept wrong server and leak credential]
    E -->|yes| G[Build TLS tunnel to real server]
    G --> H[Send inner credential safely]
```
