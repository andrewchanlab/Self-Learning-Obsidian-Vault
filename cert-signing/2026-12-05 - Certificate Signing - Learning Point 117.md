---
title: "2026-12-05 - Certificate Signing - Learning Point 117"
tags:
  - learning
  - cert-signing
created: 2026-12-05
---

# The Signed Certificate Is a Public Key Wrapper: What the Signature Actually Protects

## English

A certificate is, at its core, a public key with a name attached and a signature over the pair. The signature does not protect the private key — that never appears in the file — and it does not protect the server. It protects one specific claim: that the entity named in the Subject (or Subject Alternative Name) field is bound to this particular public key, and that a CA with authority over that name vouches for the binding. Think of it like a passport: the passport office signs a booklet that binds your photo and name to a number, but the passport does not protect you, your luggage, or your travel plans. It only certifies that the person in the photo is the person named.

When a client receives a certificate during a TLS handshake, it does three things in sequence. First, it verifies the CA's signature over the TBS (to-be-signed) portion — the bytes that contain the version, serial number, issuer, validity, subject, public key, and extensions. Second, it checks that the name it wanted to reach matches a SAN entry. Third, it checks validity dates and revocation status. The public key inside the certificate is what the client will use to verify the server's signature over the handshake transcript, proving the server holds the matching private key. So the certificate's job is not to authenticate traffic; it is to deliver a trustworthy public key that makes the later handshake signature meaningful.

This is why a certificate can be perfectly signed and still useless. If the SAN does not match the hostname, the signature does not save you. If the certificate has expired, the signature is still mathematically valid but the trust contract has lapsed. If the key inside the certificate is not the one the server actually holds, the handshake will fail at the CertificateVerify step even though the certificate itself is genuine. The signature is a seal on a data structure, not a guarantee about the system that uses it.

A useful mental model is that the certificate is a signed envelope containing one important item — a public key — plus a label describing who it belongs to. The CA's signature is a wax seal on the envelope. The seal tells you the envelope was produced by someone with authority, and that the contents have not been altered since sealing. It does not tell you the key is strong, the server is patched, or the operator is honest. Those are separate questions that the certificate format simply does not encode.

When debugging, always ask: which of the four checks is failing? Signature over TBS, name match, validity window, or proof of possession of the private key? Each failure produces a different error message, and each points to a different fix. Treating them as interchangeable — 'the certificate is broken' — wastes hours. The signature is one link in a chain of assertions, and it is the most reliable one, but it is not the whole story.

## 中文

憑證的核心，是一把公鑰加上一個名字，再對這兩者的組合簽名。簽名保護的並不是私鑰——私鑰從不出現在檔案裡——也不保護伺服器本身。它保護的是一個非常具體的主張：Subject（或 Subject Alternative Name）欄位所載明的實體，與這把特定的公鑰綁定在一起，而某個對該名字有管轄權的 CA 為這個綁定背書。可以想像成護照：護照辦事處在一本小冊子上簽名，把你的人臉與姓名綁定到一個號碼，但護照並不保護你、你的行李或你的旅行計劃，它只證明照片中的人就是名字所載的那個人。

當客戶端在 TLS 握手時收到憑證，它會依序做三件事。第一，驗證 CA 對 TBS（to-be-signed，待簽部分）的簽名——也就是包含版本、序號、簽發者、有效期限、主體、公鑰與擴充欄位的那段位元組。第二，檢查它想連線的主機名是否對應到某個 SAN 條目。第三，檢查有效期限與吊銷狀態。憑證裡的公鑰，是客戶端之後用來驗證伺服器對握手記錄的簽名，以證明伺服器確實持有對應的私鑰。所以憑證的工作不是認證流量，而是傳遞一把值得信任的公鑰，讓後續的握手簽名變得有意義。

這就是為什麼一張憑證可以簽得完美無瑕，卻依然毫無用處。如果 SAN 與主機名不符，簽名救不了你。如果憑證過期，簽名在數學上依然有效，但信任契約已經失效。如果憑證裡的公鑰不是伺服器實際持有的那把，握手會在 CertificateVerify 步驟失敗，即使憑證本身貨真價實。簽名是蓋在一個資料結構上的封蠟，而不是對使用該結構之系統的保證。

一個好用的心智模型是：憑證是一個已簽名的信封，裡面裝著一件重要物品——一把公鑰——外加一張說明它屬於誰的標籤。CA 的簽名就是信封上的封蠟。封蠟告訴你這個信封出自有權威的人之手，而且封好之後內容沒有被動過。它不會告訴你這把鑰匙夠不夠強、伺服器有沒有打補丁、營運者誠不誠實。那些是憑證格式根本沒有編碼進去的獨立問題。

除錯時永遠要問：四項檢查中哪一項失敗了？對 TBS 的簽名、名字比對、有效期限，還是對私鑰的持有證明？每一種失敗都會產生不同的錯誤訊息，也指向不同的修法。把它們當成同一件事——「憑證壞了」——只會浪費好幾個小時。簽名是整條斷言鏈中的一環，而且是最可靠的一環，但它不是全部。

## Key Takeaway

The CA's signature seals a name-to-public-key binding, not the server, the private key, or the traffic — so a valid signature never means the connection is safe.

## Related Concepts
- TLS handshake CertificateVerify step
- Subject Alternative Name matching

## Diagram
```mermaid
flowchart TD
    A[Client receives certificate] --> B[Verify CA signature over TBS]
    B --> C[Check SAN matches hostname]
    C --> D[Check validity dates and revocation]
    D --> E[Extract public key from certificate]
    E --> F[Verify server signature over handshake transcript]
    F --> G[Server proves possession of private key]
    G --> H[Trusted key binding established]
```
