---
title: "2026-12-10 - Radius Server - Learning Point 139"
tags:
  - learning
  - radius-server
created: 2026-12-10
---

# What the Supplicant Trusts: The Client Side of the Trust Equation

## English

The RADIUS server spends a lot of effort proving things about the user, but the trust runs in both directions and the client side is where it is most often quietly broken. When a supplicant connects to a wireless network using PEAP or TTLS, it receives a server certificate during the TLS handshake. That certificate is the server's proof of identity. If the supplicant does not validate it properly, an attacker with a laptop and a fake access point can stand up their own RADIUS server, present any certificate, capture the user's credentials inside the tunnel, and the user will never know anything was wrong.

The most common misconfiguration is disabling certificate validation altogether, often described in vendor documentation as a convenience for testing. A supplicant configured this way will accept any certificate from any server. The second most common is validating the certificate chain but not the name: the device checks that the certificate is signed by a trusted authority, but not that it was issued for the expected realm or hostname. That still allows an attacker with any valid certificate from the same authority to impersonate the network.

A correct configuration pins both: the certificate chain must validate against a trusted root, and the subject or subject alternative name must match the expected server identity, typically something like the realm the organisation uses for EAP. Many supplicants also allow certificate pinning, where a specific certificate or public key hash is baked into the profile, which survives even a compromised certificate authority. The trade-off is operational: pinning means certificate rotation requires a supplicant profile update, which is why it is often paired with a management system that can push profiles to devices.

This matters because the whole EAP architecture rests on the assumption that the tunnel is to the right server. If the client cannot tell the difference between the real server and an impostor, then the mutual authentication that PEAP and TTLS advertise is only half mutual. The user authenticates to the network, but the network never authenticates to the user in any meaningful way.

The practical takeaway for anyone operating a RADIUS deployment is that the client configuration is part of your security perimeter, even though it lives on devices you do not own. Documenting the required supplicant settings, shipping them through mobile device management where possible, and testing that a deliberately wrong certificate is actually rejected are all part of running the system honestly. A RADIUS server that is perfectly configured but trusted blindly by its clients is a chain with a soft link at the far end.

## 中文

RADIUS 伺服器花好多功夫證明使用者嘅身份，但信任係雙向嘅，而客戶端一方往往係最容易被無聲破壞嘅地方。當 supplicant 用 PEAP 或 TTLS 連線無線網路，佢會喺 TLS 握手期間收到一張伺服器證書。呢張證書就係伺服器嘅身份證明。如果 supplicant 冇好好驗證佢，一個帶住手提電腦同假基地臺嘅攻擊者就可以架起自己嘅 RADIUS 伺服器，出示任何證書，喺隧道入面擷取使用者憑證，而使用者完全唔會察覺有問題。

最常見嘅錯誤設定係索性關閉證書驗證，廠商檔案通常會話呢個係測試時嘅方便做法。咁樣設定嘅 supplicant 會接受任何伺服器嘅任何證書。第二常見嘅係驗證證書鏈但唔驗證名稱：裝置檢查證書係由受信任機構簽發，但冇檢查佢係唔係為預期 realm 或主機名而發。咁樣仍然容許持有同一機構任何有效證書嘅攻擊者冒充網路。

正確嘅設定要釘死兩樣：證書鏈必須對受信任根憑證驗證透過，而且 subject 或 subject alternative name 必須符合預期嘅伺服器身份，通常係組織用嚟做 EAP 嘅 realm 名稱。好多 supplicant 亦支援證書釘選（certificate pinning），將特定證書或公鑰雜湊寫入設定檔，即使憑證機構被攻破都仍然有效。代價係運維上嘅：釘選意味住證書輪換需要更新 supplicant 設定檔，所以通常會配合可以推送設定檔嘅管理系統。

呢點重要，因為整個 EAP 架構都建立在「隧道係通往正確伺服器」嘅假設上。如果客戶端分辨唔到真伺服器同冒充者，咁 PEAP 同 TTLS 標榜嘅雙向認證就只係一半雙向。使用者向網路認證咗，但網路從來冇以有意義嘅方式向使用者認證。

對任何執行 RADIUS 部署嘅人嚟講，實際嘅結論係：客戶端設定係你安全邊界嘅一部分，即使佢住喺你唔擁有嘅裝置上。記錄所需嘅 supplicant 設定、盡量透過流動裝置管理推送、並且測試一張故意錯誤嘅證書係唔係真係會被拒絕，全部都係誠實運維嘅一部分。一個設定完美但被客戶端盲目信任嘅 RADIUS 伺服器，就係一條遠端有個軟環嘅鏈。

## Key Takeaway

Mutual authentication in EAP only works if the supplicant actually validates the server certificate, so client-side configuration is part of the RADIUS security perimeter even though it lives on devices the operator does not control.

## Related Concepts
- EAP server certificate validation
- Certificate pinning in supplicants

## Diagram
```mermaid
flowchart TD
    A[Supplicant connects to wireless network] --> B[TLS handshake with RADIUS server]
    B --> C[Server presents certificate]
    C --> D{Certificate validation}
    D -->|disabled| E[Accept any certificate]
    D -->|chain only| F[Trust any cert from same authority]
    D -->|chain and name| G[Verify trusted root and expected identity]
    E --> H[Attacker captures credentials]
    F --> H
    G --> I[Connection trusted]
```
