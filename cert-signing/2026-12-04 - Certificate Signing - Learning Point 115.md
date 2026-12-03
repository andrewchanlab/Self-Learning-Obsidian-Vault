---
title: "2026-12-04 - Certificate Signing - Learning Point 115"
tags:
  - learning
  - cert-signing
created: 2026-12-04
---

# The Envelope Problem: Why 'Signed' Certificates Still Need a Trusted Path

## English

A signature is a local, self-contained fact: given the TBS bytes, the signature bytes, and the issuer's public key, anyone can verify it. That fact says nothing about whether the issuer's public key belongs to someone you trust. This is the envelope problem: the signature proves internal consistency, but trust is supplied by the path from your trust store to the leaf. A certificate can be perfectly signed and still be worthless because the signer is not in your trust store, or because the chain to a trusted root is broken.

Consider a certificate signed by a private CA inside an organisation. The signature verifies flawlessly against the private CA's public key. But a browser on a laptop outside that organisation has no reason to trust that private CA, so the handshake fails. The math is identical; the trust anchor differs. This is why internal PKI deployments must distribute their root to every client that needs to trust the internal services, and why 'install our root CA' is a real operational task, not a formality.

A second envelope issue is path building. Even if the leaf is signed by an intermediate that chains to a trusted root, the verifier must be able to construct that path from the certificates it has. If the server sends only the leaf, the verifier may fail to find the intermediate and report an incomplete chain. The signature on the leaf is fine; the envelope of certificates needed to reach a trust anchor is missing. This is distinct from the signature being wrong.

A third issue is policy. A verifier may accept the signature and the path but reject the certificate because of name constraints, key usage, extended key usage, or a policy OID it does not accept. The signature is necessary but not sufficient; policy is applied on top.

So when you see 'certificate verify failed', separate the questions: does the signature verify against the issuer's key? Does the issuer chain to a trust anchor I have? Does policy allow this certificate for this purpose? Treating these as one question leads to chasing the wrong fix.

## 中文

簽章是一個區域性、自足的事實：給定 TBS 位元組、簽章位元組與簽發者的公開金鑰，任何人都能驗證它。但這個事實完全沒說簽發者的公開金鑰是否屬於你信任的物件。這就是信封問題：簽章證明內部一致性，但信任是由你的信任儲存到葉憑證之間的路徑所提供的。一張憑證可以被完美簽署，卻因為簽發者不在你的信任儲存中，或通往受信任根憑證的鏈斷了，而變得一文不值。

設想某組織內部私有 CA 簽發的憑證。用該私有 CA 的公開金鑰驗證簽章，完美透過。但組織外一臺筆記型電腦上的瀏覽器沒有理由信任那個私有 CA，所以握手失敗。數學完全相同，信任錨不同。這就是為什麼內部 PKI 部署必須把它的根憑證散佈到每一個需要信任內部服務的使用者端，也是為什麼「安裝我們的根 CA」是一項真實的營運任務，而不是形式。

第二個信封問題是路徑建立。即使葉憑證由可鏈到受信任根的中繼憑證簽署，驗證者仍必須能從手上的憑證建構出那條路徑。如果伺服器只送葉憑證，驗證者可能找不到中繼憑證，回報鏈不完整。葉憑證上的簽章沒問題；缺少的是通往信任錨所需的憑證信封。這與簽章錯誤是不同的事。

第三個問題是政策。驗證者可能接受簽章與路徑，卻因為名稱約束、金鑰用途、擴充金鑰用途，或它不接受的策略 OID 而拒絕這張憑證。簽章是必要條件，不是充分條件；政策是在其上額外施加的。

所以當你看到「certificate verify failed」，要把問題分開問：簽章對簽發者金鑰是否驗證透過？簽發者是否鏈到我持有的信任錨？政策是否允許這張憑證用於這個目的？把這些當成同一個問題，就會追錯修正方向。

## Key Takeaway

A valid signature only proves internal consistency; trust comes from a path to a trust anchor plus policy, and each must be checked separately.

## Related Concepts
- Trust anchor
- Path building

## Diagram
```mermaid
flowchart TD
    A[Leaf Certificate] --> B[Signature Verification]
    B --> C{Issuer Public Key Trusted}
    C -->|No| D[Trust Anchor Missing]
    C -->|Yes| E{Path To Root Built}
    E -->|No| F[Incomplete Chain]
    E -->|Yes| G{Policy Checks Pass}
    G -->|No| H[Policy Rejected]
    G -->|Yes| I[Certificate Accepted]
```
