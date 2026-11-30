---
title: "2026-11-24 - Certificate Signing - Learning Point 86"
tags:
  - learning
  - cert-signing
created: 2026-11-24
---

# Where the Signature Is Checked in the Handshake, and Why Order Matters

## English

During a TLS handshake, the server presents its certificate chain and then proves it holds the corresponding private key by signing a transcript of the handshake so far. The client must verify both of these signatures, but they are different signatures made by different keys for different purposes, and the order in which the client checks things is not arbitrary. Understanding the sequence explains a lot of otherwise puzzling error messages.

The first signature the client encounters is the one on the certificate itself — the CA's signature over the TBS. Verifying it requires building a chain from the leaf up through any intermediates to a root that is present in the client's trust store. The client does not need the root to be sent; it needs to be able to find a root it already trusts whose public key verifies the signature on the topmost intermediate. This is why servers should send the leaf plus intermediates but usually not the root: sending the root is redundant, and sending the wrong intermediates produces the classic 'unable to get local issuer certificate' error, which means the chain could not be completed, not that the signature was forged.

Once the chain verifies, the client performs the additional policy checks described elsewhere — name, dates, extensions — and only then proceeds. If any of these fail, the handshake aborts before the server ever gets to prove possession of its key. This ordering is deliberate: there is no point in challenging a server to sign a handshake transcript if the certificate it presented is not acceptable in the first place.

The second signature is the CertificateVerify message. The server signs a hash of all handshake messages exchanged so far, using the private key corresponding to the public key in its certificate. The client verifies this with the public key it just validated. This is what actually binds the certificate to the live connection: without it, an attacker could replay someone else's certificate but would be unable to complete the handshake, because they do not hold the private key. In TLS 1.3 the signature scheme is negotiated explicitly and appears in the CertificateVerify message; in TLS 1.2 it is embedded in the ServerKeyExchange for ephemeral key exchanges.

A practical consequence: when you see 'certificate verify failed', the problem is upstream of any key-possession check — look at the chain, the trust store, the hostname, and the clock. When you see a failure after the certificate is accepted, suspect the key exchange or the CertificateVerify step, which usually points at a mismatched key pair (certificate and private key that do not belong together) or a protocol mismatch. Separating 'the certificate was rejected' from 'the server could not prove it owns the key' narrows the search enormously, and both are visible in openssl s_client output if you read it carefully.

## 中文

在 TLS 握手過程中，伺服器會送出它的憑證鏈，接著透過對「到目前為止的握手內容摘要」簽名，來證明自己持有對應的私鑰。使用者端必須驗證這兩個簽名，但它們是由不同金鑰、為不同目的所做的不同簽名，而使用者端檢查事情的順序並不是隨意的。理解這個順序，能解釋許多原本令人費解的錯誤訊息。

使用者端遇到的第一個簽名，是憑證本身的簽名——CA 對 TBS 所做的簽名。要驗證它，必須從葉憑證（leaf）往上，經過任何中繼憑證，一路建到一張存在於使用者端信任儲存區（trust store）裡的根憑證。使用者端不需要伺服器送出根憑證；它需要的是能找到一張自己本來就信任的根憑證，而該根憑證的公鑰可以驗證最上層中繼憑證上的簽名。這就是為什麼伺服器應該送出葉憑證加中繼憑證、但通常不送根憑證：送根憑證是多餘的，而送錯中繼憑證則會產生經典的「unable to get local issuer certificate」錯誤——它的意思是連結不起來，不是簽名被偽造。

鏈驗證透過之後，使用者端會執行別處描述的那些額外政策檢查——名稱、日期、擴充欄位——然後才繼續往下走。其中任何一項失敗，握手就會在伺服器有機會證明金鑰持有權之前中止。這個順序是刻意的：如果伺服器送出的憑證本身就不被接受，那麼要求它對握手摘要簽名根本沒有意義。

第二個簽名是 CertificateVerify 訊息。伺服器用它憑證中公鑰所對應的私鑰，對「至今所有握手訊息的雜湊」簽名。使用者端則用它剛剛驗證過的公鑰來驗這個簽名。這才是真正把憑證綁到這條活連線上的機制：少了它，攻擊者可以重播別人的憑證，卻無法完成握手，因為它並不持有那把私鑰。在 TLS 1.3 中，簽名方案會被明確協商，並出現在 CertificateVerify 訊息裡；在 TLS 1.2 中，它則嵌在暫時性金鑰交換所用的 ServerKeyExchange 裡。

一個實務上的推論：當你看到「certificate verify failed」，問題出在任何金鑰持有權檢查的上游——去看鏈、信任儲存區、主機名稱和時鐘。當憑證已被接受之後才出現失敗，就要懷疑金鑰交換或 CertificateVerify 這一步，那通常指向金鑰對不匹配（憑證與私鑰根本不屬於彼此）或協定不相容。把「憑證被拒絕」與「伺服器無法證明它擁有金鑰」分開來看，能大幅縮小搜尋範圍；只要仔細讀，兩者在 openssl s_client 的輸出裡都看得到。

## Key Takeaway

The handshake verifies two distinct signatures in a deliberate order — the CA's signature on the certificate first, then the server's CertificateVerify signature — and knowing which step failed tells you where to look.

## Related Concepts
- TLS handshake CertificateVerify
- Chain building to a trust anchor

## Diagram
```mermaid
flowchart TD
    A[Server sends certificate chain] --> B[Client verifies CA signature on certificate]
    B --> C{Chain reaches trusted root}
    C -->|No| D[Error unable to get local issuer certificate]
    C -->|Yes| E[Client runs policy checks name dates extensions]
    E --> F{Policy checks pass}
    F -->|No| G[Handshake aborts]
    F -->|Yes| H[Server sends CertificateVerify signature over transcript]
    H --> I[Client verifies CertificateVerify with public key]
    I --> J[Handshake proceeds]
```
