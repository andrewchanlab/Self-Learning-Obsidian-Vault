---
title: "2026-11-19 - Certificate Signing - Learning Point 71"
tags:
  - learning
  - cert-signing
created: 2026-11-19
---

# Signing for Machines That Never See a Browser: Client Certificates and Mutual TLS

## English

Almost every discussion of certificate signing assumes the server holds the certificate and the browser checks it. But the same machinery works in the opposite direction: a client can hold a certificate, and the server can demand one during the TLS handshake. This is mutual TLS, often abbreviated mTLS. The server presents its certificate as usual, but it also sends a CertificateRequest message listing acceptable issuer names, and the client responds with its own certificate plus proof that it holds the matching private key. If the client's certificate does not chain to an issuer the server trusts, the handshake fails before any application data is exchanged.

The signing story here is subtly different from the web PKI. Public CAs will not issue certificates to arbitrary clients, because there is no domain name to validate and no meaningful public identity to bind. So mTLS almost always uses a private CA — an internal CA whose root is distributed to the servers that need to trust clients. The CA signs a CSR whose subject identifies the client, often with a CN like a service name or a device identifier, and the issued certificate is installed on the client alongside its private key. The trust decision is entirely local: the server's trust store contains the internal root, and nothing outside that boundary is trusted.

This changes what the signature means. In the web PKI, a signature says 'a publicly trusted CA asserts this name belongs to this key.' In mTLS, a signature says 'our internal CA asserts this key belongs to this service or device.' The second claim is narrower but often stronger in practice, because the internal CA can enforce whatever issuance policy the organisation wants: proof of possession, approval by a team, short lifetimes measured in hours, and revocation that takes effect immediately because the server controls the trust store. The trade-off is that you now own the entire lifecycle — issuance, distribution, rotation, and revocation — and there is no browser vendor to blame when it breaks.

A common and instructive mistake is confusing client authentication with authorisation. A valid client certificate proves the client holds a key that the CA signed; it does not prove the client is allowed to call a particular endpoint. That second decision belongs to the application, which must map the certificate's identity (often a subject field, a SAN entry, or a fingerprint) to permissions. Treating 'the handshake succeeded' as 'this client may do anything' is how mTLS deployments quietly become authorisation bypasses.

Operationally, the hard parts are rotation and revocation. Short-lived client certificates are attractive because they shrink the revocation problem, but they demand automation to distribute new certificates before the old ones expire. Revocation in mTLS usually relies on the server checking a CRL or calling OCSP, or on a shorter-lived design where the certificate simply expires. Either way, the signature is only the entry ticket; the operational discipline around who gets signed, for how long, and how fast a bad certificate stops working is what actually secures the system.

## 中文

幾乎所有關於憑證簽署的討論，都假設伺服器持有憑證、瀏覽器負責檢查。但同一套機制可以反方向運作：由使用者端持有憑證，伺服器在 TLS 握手時主動要求對方出示。這就是 mutual TLS，常簡稱 mTLS。伺服器照常出示自己的憑證，但同時送出 CertificateRequest 訊息，列出可接受的簽發者名稱；使用者端則回送自己的憑證，並證明自己持有對應的私鑰。若使用者端的憑證無法鏈到伺服器信任的簽發者，握手會在交換任何應用資料之前就失敗。

這裡的簽署故事與公開網站 PKI 有微妙差異。公開 CA 不會隨便簽發憑證給使用者端，因為沒有網域名稱可驗證，也沒有有意義的公開身分可繫結。所以 mTLS 幾乎總是使用私有 CA——一張內部 CA，其根憑證被分發到需要信任使用者端的伺服器上。CA 簽署一張 CSR，其主體標識使用者端，CN 常見是服務名稱或裝置識別碼；簽出的憑證連同私鑰安裝在使用者端。信任判斷完全在地化：伺服器的信任儲存含有內部根憑證，邊界之外一概不信任。

這改變了簽章的意義。在公開網站 PKI 裡，簽章表示「某個受公開信任的 CA 主張這個名稱屬於這把金鑰」。在 mTLS 裡，簽章表示「我們的內部 CA 主張這把金鑰屬於這個服務或裝置」。第二種主張範圍較窄，但實務上往往更強，因為內部 CA 可以執行組織想要的任何簽發政策：持有證明、團隊核准、以小時計的短壽命，以及因為伺服器自己控制信任儲存而能立即生效的撤銷。代價是你得自己承擔整個生命週期——簽發、分發、輪替、撤銷——出問題時沒有瀏覽器廠商可以怪罪。

一個常見且很有教育意義的錯誤，是把使用者端認證與授權混為一談。有效的使用者端憑證只證明該使用者端持有 CA 簽過的金鑰；它不證明該使用者端有權呼叫某個端點。第二個判斷屬於應用程式，必須把憑證身分（常見是主體欄位、SAN 專案或指紋）對應到許可權。把「握手成功」當成「這個使用者端什麼都能做」，正是 mTLS 部署悄悄變成授權繞過的方式。

在營運上，難題是輪替與撤銷。短壽命的使用者端憑證很吸引人，因為它縮小了撤銷問題，但需要自動化在舊憑證到期前分發新憑證。mTLS 的撤銷通常靠伺服器檢查 CRL 或呼叫 OCSP，或者採用更短壽命的設計讓憑證自然到期。無論哪種，簽章只是入場券；真正保障系統安全的，是圍繞「誰被簽、簽多久、壞憑證多快失效」的營運紀律。

## Key Takeaway

In mutual TLS the signature is issued by a private CA and means 'this key belongs to this service', which shifts the entire lifecycle and authorisation burden onto the operator.

## Related Concepts
- mutual TLS
- private CA

## Diagram
```mermaid
flowchart TD
    A[Client Starts TLS Handshake] --> B[Server Sends Certificate]
    B --> C[Server Sends CertificateRequest]
    C --> D[Client Sends Client Certificate]
    D --> E[Client Proves Private Key]
    E --> F[Server Checks Chain To Internal Root]
    F -->|Trusted| G[Handshake Completes]
    F -->|Untrusted| H[Handshake Fails]
```
