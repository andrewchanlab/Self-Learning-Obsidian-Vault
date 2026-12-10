---
title: "2026-12-06 - Certificate Signing - Learning Point 122"
tags:
  - learning
  - cert-signing
created: 2026-12-06
---

# Signing Is Per-Connection, Verification Is Per-Handshake: What the Signature Does and Does Not Protect at Runtime

## English

It is tempting to think of the certificate signature as a seal that protects the connection. It does not. The signature on a certificate is a static fact about a file: a particular key signed a particular TBS byte string at some point in time. What protects the connection is a different signature entirely — the one the server produces during the TLS handshake, using the private key corresponding to the certificate's public key, over the handshake transcript. These are two distinct signatures with two distinct purposes, and conflating them leads to confused debugging. The certificate's signature proves the CA vouched for the binding of name to key. The handshake's signature proves the server currently holds the private key for that certificate. Neither one alone is sufficient; both must check out.

In TLS 1.3, the handshake signature is created with a signature scheme negotiated in the 'signature_algorithms' extension and covers the transcript hash, which includes the ClientHello, ServerHello, and the key exchange parameters. The server sends a CertificateVerify message containing the signature, and the client verifies it against the public key in the leaf certificate. This is the moment where 'the server really has the private key' is proven. In TLS 1.2 and earlier, the equivalent is the ServerKeyExchange message (for ECDHE) or the CertificateVerify (for client authentication). The certificate's own signature is checked separately, during chain validation, and does not involve the server at all — it could have been checked offline, days before the connection, and the result would be the same.

This separation has practical consequences for how you think about key compromise. If the private key leaks, the attacker can forge handshake signatures and impersonate the server until the certificate expires or is revoked. The certificate's signature is still valid — the CA's math is untouched — but the binding it certified is now a lie, because the key it named is in the wrong hands. This is why revocation exists and why 'the signature is fine' is not a reassuring statement on its own. Conversely, if the CA's signature turns out to be invalid (a bug in the CA, a corrupted file), the server may still hold the correct private key and be able to produce valid handshake signatures — but clients will reject the certificate before they ever get to the handshake signature check, because chain validation fails first.

The order of checks matters. A typical client validates the certificate chain first (signature from CA, validity window, name match, extensions, revocation), and only then proceeds to the handshake signature. If the chain fails, the handshake signature is never checked. This means a client can be talking to the genuine server, holding the genuine private key, and still refuse to connect because the certificate's own signature chain is broken — for example, because an intermediate expired yesterday. The server's ability to prove possession of the key is irrelevant if the certificate that names that key is not trusted. Debugging tools that only show 'handshake failed' hide this ordering; you need to look at the certificate validation step separately.

Finally, this is why 'signing' and 'serving' are different operations with different threat models. Signing happens once, at the CA, over a file. Serving happens on every connection, on your server, over a live transcript. The CA's signature protects the file from tampering in transit and from forgery by anyone who does not hold the CA's key. The handshake signature protects the connection from an attacker who does not hold your server's key. Neither protects against an attacker who holds both, or against an attacker who can convince a CA to sign a certificate for a name they do not control. Understanding which signature is doing which job is the difference between a correct mental model and a vague sense that 'the certificate makes it secure'.

## 中文

我們很容易把憑證簽章想像成保護連線的封印。它不是。憑證上的簽章是關於一個檔案的一個靜態事實：某把金鑰在某個時間點簽了某個 TBS 位元組字串。真正保護連線的是另一個完全不同的簽章——伺服器在 TLS 握手期間，用對應於憑證公鑰的私鑰，對握手轉錄（transcript）所產生的那一個。這是兩個不同的簽章，有兩個不同的目的，把它們混為一談會導致混亂的除錯。憑證的簽章證明 CA 為「名稱綁定金鑰」背書。握手的簽章證明伺服器當下持有該憑證的私鑰。兩者單獨都不足夠；兩者都必須通過。

在 TLS 1.3 中，握手簽章是用在 'signature_algorithms' 擴展中協商的簽章方案產生，覆蓋轉錄雜湊，其中包括 ClientHello、ServerHello 與金鑰交換參數。伺服器送出一個包含簽章的 CertificateVerify 訊息，客戶端用葉憑證中的公鑰驗證它。這就是「伺服器真的擁有私鑰」被證明的時刻。在 TLS 1.2 及更早版本中，對應的是 ServerKeyExchange 訊息（用於 ECDHE）或 CertificateVerify（用於客戶端認證）。憑證本身的簽章則另外在鏈驗證期間檢查，完全不涉及伺服器——它可以在連線前數天離線檢查，結果也一樣。

這種分離對你如何看待金鑰洩漏有實際後果。如果私鑰洩漏，攻擊者可以偽造握手簽章並冒充伺服器，直到憑證過期或被撤銷為止。憑證的簽章仍然有效——CA 的數學沒有被動過——但它所認證的綁定現在是個謊言，因為它指名的金鑰落入他人手中。這就是為何存在撤銷機制，也是為何「簽章沒問題」本身不是一句令人安心的話。反過來說，如果 CA 的簽章結果是無效的（CA 的程式錯誤、檔案損壞），伺服器可能仍持有正確的私鑰，能產生有效的握手簽章——但客戶端會在到達握手簽章檢查之前就拒絕該憑證，因為鏈驗證先失敗。

檢查的順序很重要。典型的客戶端會先驗證憑證鏈（來自 CA 的簽章、有效期視窗、名稱相符、擴展、撤銷），然後才進行握手簽章。如果鏈失敗，握手簽章永遠不會被檢查。這意味著客戶端可能正在與真正的伺服器通訊，對方持有真正的私鑰，卻仍拒絕連線，因為憑證本身的簽章鏈是斷的——例如某張中繼憑證昨天過期了。如果指名該金鑰的憑證不受信任，伺服器證明擁有該金鑰的能力就無關緊要。只顯示「handshake failed」的除錯工具會掩蓋這個順序；你需要分開檢視憑證驗證步驟。

最後，這就是為何「簽署」與「服務」是兩種不同操作，有不同威脅模型。簽署在 CA 發生一次，對一個檔案。服務在每次連線上、在你的伺服器上、對一份活的轉錄發生。CA 的簽章保護檔案在傳輸中不被篡改，也防止任何不持有 CA 金鑰的人偽造。握手簽章保護連線，防止不持有你伺服器金鑰的攻擊者。兩者都無法防止同時持有兩者的攻擊者，也無法防止能說服 CA 為他們不控制的名稱簽署憑證的攻擊者。理解哪個簽章在做哪份工作，就是正確心智模型與「憑證令它安全」這種模糊感覺之間的差別。

## Key Takeaway

The certificate's signature proves the CA's binding of name to key once; the handshake's signature proves the server holds that key now — both must pass, and they fail for different reasons.

## Related Concepts
- TLS 1.3 CertificateVerify
- Chain validation ordering

## Diagram
```mermaid
flowchart TD
    A[ClientHello] --> B[ServerHello]
    B --> C[KeyExchangeParams]
    C --> D[CertificateMessage]
    D --> E[CertificateVerify]
    E --> F[ClientVerifiesHandshakeSignature]
    D --> G[ChainValidation]
    G --> H[CertificateSignatureChecked]
    F --> H
```
