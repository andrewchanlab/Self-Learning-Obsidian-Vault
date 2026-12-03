---
title: "2026-11-28 - Certificate Signing - Learning Point 100"
tags:
  - learning
  - cert-signing
created: 2026-11-28
---

# Signing for Ephemeral and Short-Lived Identities: Certificates for Containers, Workloads, and Services

## English

Traditional certificate signing assumes a stable identity: a server with a hostname, a person with a name, a device with a serial number. Modern infrastructure breaks that assumption. A container may live for minutes, a serverless function for seconds, and a workload identity may be tied to a service account that is itself short-lived. Signing a certificate for an identity that will not exist tomorrow raises questions that classic PKI does not answer well: who is the subject when the subject is a pod that will be rescheduled? What validity window makes sense when the workload will be replaced before the certificate expires? And how do you avoid a signing bottleneck when thousands of workloads need certificates per hour?

The dominant answer in modern systems is to sign very short-lived certificates — often measured in hours or even minutes — and to automate the signing entirely. The certificate becomes a bearer token with a cryptographic proof of origin, not a long-term identity document. A workload proves who it is to an internal signing service (often using a platform-issued token, a cloud instance identity document, or a Kubernetes service account token projected into the pod), the signing service verifies that proof against an authorisation policy, and then signs a certificate whose subject reflects the workload's current identity. Because the certificate expires quickly, revocation becomes almost irrelevant: by the time a compromised certificate could be abused, it has already expired. This is the same logic as short-lived SSH certificates, applied to TLS.

A key design question is what the certificate's subject and SANs should contain. For workload identity, the subject is often a SPIFFE ID — a URI of the form spiffe://trust-domain/path — rather than a DNS name. SPIFFE (Secure Production Identity Framework for Everyone) is a specification that defines how workloads are identified and how those identities are encoded in X.509 certificates. Using a URI SAN instead of a DNS SAN avoids the ambiguity of hostname verification: the client does not need to resolve a name, it needs to check that the peer's certificate carries the expected SPIFFE ID. This is a subtle but important shift: the certificate is no longer proving 'this is www.example.com', it is proving 'this workload is the payments service in the production trust domain'. The verifier's job changes from hostname matching to policy matching, and the policy is usually expressed as an authorisation rule in a service mesh or an identity-aware proxy.

Short-lived signing introduces a new operational dependency: the signing service itself. If the signing service is down, new workloads cannot start, because they cannot obtain a certificate. This is a hard availability requirement that classic CAs do not face in the same way — a public CA being slow affects renewals, but a workload signing service being slow affects every pod start. The usual mitigation is to run the signing service with high availability, to cache recently issued certificates where safe, and to design workloads so that a failure to obtain a certificate causes a graceful failure rather than a cascading outage. Some systems also issue a 'bootstrap' certificate with a slightly longer validity for the workload to use while it obtains its primary certificate, though this reintroduces the revocation problem the short validity was meant to solve.

Finally, short-lived signing changes the audit story. With long-lived certificates, the audit trail is the certificate itself: it was issued at time T, it expires at time T+N, and any use outside that window is suspicious. With short-lived certificates, the audit trail is the signing service's log: which workload requested a certificate, what proof it presented, what policy allowed the request, and what certificate was issued. That log becomes the primary evidence of identity, and it must be protected accordingly. If an attacker can forge entries in the signing log, they can obtain a certificate for any workload identity they like, and the cryptographic signature on the resulting certificate will be perfectly valid. The signature proves the signing service approved the request; it does not prove the request was legitimate. That distinction is the same one that applies to any CA, but it becomes operationally critical when the CA is a service running inside your own cluster.

## 中文

傳統憑證簽署假設身份是穩定的：有主機名稱的伺服器、有名字的人、有序號的裝置。現代基礎設施打破了這個假設。容器可能只存活幾分鐘，無伺服器函式只存活幾秒，而工作負載身份可能繫結在本身也是短命的服務帳戶上。為一個明天就不存在的身份簽署憑證，會引出經典 PKI 無法好好回答的問題：當主體是一個會被重新排程的 pod 時，主體是誰？當工作負載會在憑證到期前被替換時，什麼有效期視窗才合理？而當每小時有數千個工作負載需要憑證時，如何避免簽署瓶頸？

現代系統的主流答案是簽發極短命的憑證——往往以小時甚至分鐘計——並把簽署完全自動化。憑證變成一個帶有密碼學來源證明的持有者權杖，而不是長期身份檔案。工作負載向內部簽署服務證明自己是誰（通常使用平臺簽發的權杖、雲端執行個體身份檔案，或投射進 pod 的 Kubernetes 服務帳戶權杖），簽署服務對照授權政策驗證該證明，然後簽發一張主體反映工作負載當前身份的憑證。因為憑證很快到期，吊銷幾乎變得無關緊要：等到被入侵的憑證可能被濫用時，它早已過期。這與短命 SSH 憑證的邏輯相同，只是套用到 TLS 上。

一個關鍵設計問題是憑證的主體與 SAN 應該包含什麼。對於工作負載身份，主體往往是一個 SPIFFE ID——形式為 spiffe://trust-domain/path 的 URI——而不是 DNS 名稱。SPIFFE（Secure Production Identity Framework for Everyone，人人可用的安全生產身份框架）是一份規範，定義工作負載如何被識別，以及這些身份如何編碼進 X.509 憑證。使用 URI SAN 而非 DNS SAN，避免了主機名稱驗證的歧義：客戶端不需要解析名稱，它需要檢查對端憑證是否帶有預期的 SPIFFE ID。這是一個微妙但重要的轉變：憑證不再證明「這是 www.example.com」，而是證明「這個工作負載是生產信任網域中的付款服務」。驗證者的工作從主機名稱比對變成政策比對，而政策通常表達為服務網格或身份感知代理中的授權規則。

短命簽署引入了一個新的營運依賴：簽署服務本身。如果簽署服務掛掉，新工作負載就無法啟動，因為它們拿不到憑證。這是經典 CA 不會以同樣方式面對的硬性可用性要求——公共 CA 慢隻影響續期，但工作負載簽署服務慢會影響每一次 pod 啟動。常見的緩解方式是讓簽署服務以高可用方式執行、在安全的前提下快取最近簽發的憑證，並把工作負載設計成拿不到憑證時優雅失敗而非連鎖故障。有些系統也會簽發一張有效期稍長的「引導」憑證，讓工作負載在取得主憑證期間使用，但這會重新引入短有效期本來要解決的吊銷問題。

最後，短命簽署改變了稽核故事。對於長命憑證，稽核軌跡就是憑證本身：它在時間 T 簽發，在 T+N 到期，任何在此視窗之外的使用都可疑。對於短命憑證，稽核軌跡是簽署服務的日誌：哪個工作負載請求了憑證、它出示了什麼證明、什麼政策允許了該請求、簽發了什麼憑證。那份日誌成為身份的主要證據，必須相應地保護。如果攻擊者能偽造簽署日誌的條目，他們就能為任何想要的工作負載身份取得憑證，而所得憑證上的密碼學簽章會完全有效。簽章證明簽署服務批准了請求；它不證明請求是合法的。這個區別適用於任何 CA，但當 CA 是你自己叢集裡執行的一個服務時，它在營運上變得至關重要。

## Key Takeaway

When identities are ephemeral, signing shifts from issuing long-lived documents to running a high-availability identity service whose log, not the certificate, becomes the real audit trail.

## Related Concepts
- SPIFFE workload identity
- Short-lived certificates

## Diagram
```mermaid
flowchart TD
    A[Workload Starts] --> B[Obtain Platform Token]
    B --> C[Request Certificate]
    C --> D[Signing Service]
    D --> E[Verify Proof]
    E --> F[Check Policy]
    F --> G[Issue Short Lived Cert]
    G --> H[Workload Uses Cert]
```
