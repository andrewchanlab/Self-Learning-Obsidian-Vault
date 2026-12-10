---
title: "2026-12-07 - Radius Server - Learning Point 128"
tags:
  - learning
  - radius-server
created: 2026-12-07
---

# The Server Certificate Name Is the Whole Ballgame: EAP Server Identity Verification

## English

When a supplicant (the client software on a laptop or phone) joins a WPA2/WPA3-Enterprise network, it validates the RADIUS server's certificate during the EAP-TLS handshake. The critical step is not just checking that the certificate chains to a trusted root — it is checking that the certificate's subject or subjectAltName matches the realm (domain) the supplicant expects. If the supplicant is configured to trust "corp.example.com" and the server presents a certificate for "radius.internal.local" issued by the same CA, the supplicant should reject the connection. This is the EAP equivalent of HTTPS hostname verification, and it is the single most commonly skipped step in enterprise Wi-Fi deployments.

The reason it gets skipped is that many supplicants make it optional. Windows, macOS, iOS, and Android all offer a toggle like "Validate server certificate" or "Trust any server certificate." When that toggle is off, the supplicant will complete the TLS handshake with any certificate signed by any CA in its trust store — including a certificate an attacker obtained from a public CA for a domain they control. The attacker runs a rogue access point (a "evil twin") broadcasting the same SSID, the supplicant connects, the attacker presents a valid certificate for attacker.example.com, and the supplicant hands over the outer identity and, depending on the EAP method, potentially credential material inside the tunnel.

The correct configuration pins both the CA and the expected server name. On Windows, this is the "Connect to these servers" field plus the "Trusted Root Certification Authorities" list. On macOS/iOS via a mobile device management (MDM) profile, it is the TLSTrustedServerNames array. On Android, it is the "Domain" field in the Wi-Fi configuration (and since Android 11, the CA certificate must be explicitly selected or the network is treated as unvalidated). On Linux with wpa_supplicant, it is the domain_match or domain_suffix_match directive in the network block, combined with ca_cert. Without these, the TLS tunnel is encrypted but not authenticated — which is worse than no encryption at all, because it creates false confidence.

The subtlety is that the name in the certificate must match what the supplicant is told to expect, and organizations often get this wrong in one of two ways. First, they issue the RADIUS server certificate with a subjectAltName of the server's internal FQDN, but configure supplicants with the realm used in the outer EAP identity (often the same as the email domain). Second, they use a wildcard certificate like *.example.com, which technically matches but weakens the binding because any host in the domain can impersonate the server. The clean pattern is a dedicated certificate for the RADIUS service with a subjectAltName of the exact FQDN the supplicants are configured to trust, issued by an internal CA whose root is deployed to supplicants via MDM or group policy.

A useful mental model: the TLS tunnel in EAP is like a phone call where the caller says "I'm the bank." Without server identity verification, the supplicant believes the caller because the call came from a phone number that looks plausible. With verification, the supplicant checks that the caller's voice matches a known recording (the pinned CA) and that the caller states the exact name the supplicant expected to hear (the subjectAltName). Both checks matter; either one alone is insufficient. The practical lesson is to treat the supplicant's server-name check as a hard requirement, bake it into your device provisioning profile, and test it by deliberately presenting a wrong-name certificate and confirming the supplicant refuses.

## 中文

當一個 supplicant（筆記本電腦或手機上的客戶端軟件）加入 WPA2/WPA3-Enterprise 網絡時，它會在 EAP-TLS 握手期間驗證 RADIUS 伺服器的憑證。關鍵步驟不僅是檢查憑證是否鏈到受信任的根，而是檢查憑證的 subject 或 subjectAltName 是否匹配 supplicant 所期望的 realm（域名）。如果 supplicant 被配置為信任「corp.example.com」，而伺服器出示的是同一 CA 簽發、但主體為「radius.internal.local」的憑證，supplicant 應該拒絕連接。這是 EAP 版的 HTTPS 主機名驗證，也是企業 Wi-Fi 部署中最常被跳過的一步。

之所以被跳過，是因為許多 supplicant 把它做成可選項。Windows、macOS、iOS 和 Android 都提供類似「驗證伺服器憑證」或「信任任何伺服器憑證」的開關。當該開關關閉時，supplicant 會與其信任庫中任何 CA 簽發的任何憑證完成 TLS 握手——包括攻擊者從公共 CA 為其控制的域名獲得的憑證。攻擊者運行一個廣播相同 SSID 的流氓接入點（「邪惡雙胞胎」），supplicant 連接，攻擊者出示 attacker.example.com 的有效憑證，supplicant 便交出了外部身份，並且視 EAP 方法而定，可能交出隧道內的憑證材料。

正確的配置同時釘住 CA 和預期的伺服器名。在 Windows 上，這是「連接到這些伺服器」字段加上「受信任的根憑證授權單位」列表。在 macOS/iOS 上通過移動設備管理（MDM）配置文件，是 TLSTrustedServerNames 數組。在 Android 上，是 Wi-Fi 配置中的「域」字段（自 Android 11 起，必須顯式選擇 CA 憑證，否則網絡被視為未驗證）。在 Linux 上使用 wpa_supplicant，是 network 塊中的 domain_match 或 domain_suffix_match 指令，配合 ca_cert。沒有這些，TLS 隧道是加密的但未經認證——這比完全不加密更糟，因為它製造了虛假的安全感。

微妙之處在於憑證中的名稱必須匹配 supplicant 被告知要期望的名稱，而組織常常以兩種方式之一搞錯。第一，他們簽發的 RADIUS 伺服器憑證的 subjectAltName 是伺服器的內部 FQDN，但配置 supplicant 時卻用外部 EAP 身份中的 realm（通常與郵件域相同）。第二，他們使用 *.example.com 這樣的通配符憑證，技術上匹配但削弱了綁定，因為該域中的任何主機都能冒充伺服器。乾淨的模式是為 RADIUS 服務使用專用憑證，其 subjectAltName 是 supplicant 被配置信任的確切 FQDN，由內部 CA 簽發，該 CA 的根通過 MDM 或組策略部署到 supplicant。

一個有用的心智模型：EAP 中的 TLS 隧道就像一通電話，來電者說「我是銀行」。沒有伺服器身份驗證，supplicant 相信來電者，因為來電號碼看起來合理。有了驗證，supplicant 檢查來電者的聲音是否匹配已知錄音（釘住的 CA），以及來電者是否說出 supplicant 期望聽到的確切名稱（subjectAltName）。兩項檢查都重要；單獨任何一項都不夠。實際教訓是把 supplicant 的伺服器名檢查當作硬性要求，將其烘焙進設備配置配置文件，並通過故意出示錯誤名稱的憑證並確認 supplicant 拒絕來測試它。

## Key Takeaway

EAP server identity verification requires both a pinned CA and an exact expected server name — skipping either turns the encrypted tunnel into a false sense of security.

## Related Concepts
- EAP-TLS handshake
- Certificate pinning in supplicants

## Diagram
```mermaid
flowchart TD
    A[Supplicant joins enterprise SSID] --> B[EAP TLS handshake starts]
    B --> C[Server presents certificate]
    C --> D[Check chain to trusted root]
    D --> E[Check subjectAltName matches expected realm]
    E --> F{Name matches}
    F -->|Yes| G[Complete handshake and connect]
    F -->|No| H[Reject connection]
```
