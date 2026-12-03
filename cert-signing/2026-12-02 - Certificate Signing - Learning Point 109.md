---
title: "2026-12-02 - Certificate Signing - Learning Point 109"
tags:
  - learning
  - cert-signing
created: 2026-12-02
---

# Critical vs Non-Critical Extensions: The Flag That Decides Whether Ignorance Is Fatal

## English

Every X.509 v3 extension carries a single boolean flag called 'critical'. It looks like a minor detail, but it encodes a profound contract between the CA and every verifier in the world: if you do not understand this extension, you must reject the certificate. Non-critical means the opposite: if you do not understand it, you may ignore it and continue. This flag is how the PKI evolves without breaking old software. A new extension can be introduced as non-critical so that legacy clients keep working, then later become critical once enough of the ecosystem supports it.

Consider keyUsage. It is normally marked critical, because it constrains what the public key may be used for — sign code, sign TLS handshakes, encrypt email — and a verifier that ignores it could accept a certificate used outside its intended purpose. Basic constraints, which mark a certificate as a CA or not, is also critical in CA certificates. By contrast, the subjectAltName extension is often non-critical in practice, even though clients almost always read it; the reasoning is that a client that does not understand SANs will fall back to the common name, which is a behaviour the CA can anticipate. Certificate transparency SCTs and OCSP must-staple are typically non-critical so that clients unaware of them still process the certificate.

The failure mode of a critical extension is loud and specific. If a client encounters a critical extension it does not recognise, it must reject the certificate outright — not warn, not downgrade, not partially accept. This is why you occasionally see a certificate that works in one browser but fails in another: the older client does not implement a newer critical extension and correctly refuses. The fix is usually on the CA side (mark the extension non-critical if it is optional) rather than on the client.

Reading the critical flag is easy with `openssl x509 -text -noout`, which prints each extension with the word 'critical' when set. When debugging a handshake failure, scan the extensions block for critical flags first. A critical extension you do not recognise is almost always the culprit, and the error message may not name it clearly. The flag is a small piece of data with an outsized role: it is the PKI's mechanism for saying 'this matters, and pretending otherwise is not allowed.'

## 中文

每個 X.509 v3 擴充都帶有一個稱為 critical 的布林旗標。它看起來像個小細節，卻編碼了 CA 與全世界每個驗證者之間一份深遠的契約：如果你不瞭解這個擴充，你必須拒絕這張憑證。非關鍵（non-critical）的意思相反：如果你不瞭解它，你可以忽略它並繼續。這個旗標正是 PKI 能在不破壞舊軟體的前提下演進的方式。新擴充可以先以非關鍵形式引入，讓舊客戶端繼續運作，等生態系支援足夠後再改為關鍵。

以 keyUsage 為例。它通常標記為關鍵，因為它限制公鑰可用於哪些用途——簽署程式碼、簽署 TLS 握手、加密電子郵件——忽略它的驗證者可能接受一張被用於預期用途之外的憑證。Basic constraints 用來標記某張憑證是否為 CA，在 CA 憑證中同樣是關鍵的。相對地，subjectAltName 擴充在實務上常是非關鍵的，即使客戶端幾乎總會讀取它；理由是：不瞭解 SAN 的客戶端會退回使用 common name，而這個行為是 CA 可以預期的。憑證透明度（CT）的 SCT 與 OCSP must-staple 通常也是非關鍵的，讓不認識它們的客戶端仍能處理該憑證。

關鍵擴充的失敗模式響亮且明確。如果客戶端遇到它不認識的關鍵擴充，它必須直接拒絕該憑證——不是警告、不是降級、不是部分接受。這就是為何你偶爾會看到一張憑證在某個瀏覽器可用、在另一個卻失敗：較舊的客戶端沒有實作某個較新的關鍵擴充，於是正確地拒絕。修正通常在 CA 端（若該擴充是可選的，就改標為非關鍵），而不是在客戶端。

用 `openssl x509 -text -noout` 讀取關鍵旗標很容易，它會在設定時印出 critical 字樣。除錯握手失敗時，先掃描擴充區塊中的關鍵旗標。你不認識的關鍵擴充幾乎總是元兇，而錯誤訊息未必會清楚指出它。這個旗標是一小塊資料，卻扮演極大的角色：它是 PKI 用來表達「這件事很重要，假裝不知道是不被允許的」的機制。

## Key Takeaway

A critical extension is a promise that ignoring it must cause rejection, which is how PKI evolves without silently breaking old clients.

## Related Concepts
- X.509 v3 extensions
- basic constraints

## Diagram
```mermaid
flowchart TD
    A[Certificate has extension] --> B[Check critical flag]
    B --> C[Critical true]
    B --> D[Critical false]
    C --> E[Verifier understands]
    C --> F[Verifier does not understand]
    D --> G[Verifier understands]
    D --> H[Verifier does not understand]
    E --> I[Accept certificate]
    G --> I
    F --> J[Reject certificate]
    H --> I
```
