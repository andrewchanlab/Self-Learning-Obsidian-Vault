---
title: "2026-12-10 - Certificate Signing - Learning Point 132"
tags:
  - learning
  - cert-signing
created: 2026-12-10
---

# What a Signature Proves About the Key: Possession Versus Control

## English

A certificate signature is often described as the CA vouching for your key, but it is worth being precise about what that means. The CA signs a TBS (to-be-signed) structure that contains your public key. By doing so, it is making a statement of the form: 'The entity that controls the private key corresponding to this public key has demonstrated control of this name, as of this moment.' The signature itself does not prove you hold the private key — that was proven earlier, during the CSR step, when you signed the CSR with the same key. The certificate signature is a second, separate statement layered on top.

This distinction matters because the two statements can diverge in time. Suppose you generate a key pair, get a certificate issued, and then copy the private key to a second machine. The certificate's signature is unchanged, but now two machines can present it. The CA's signature says nothing about how many copies of the private key exist or who currently holds them. It only says that at issuance time, somebody demonstrated control. From the verifier's perspective, both machines are equally valid holders of the name, because the certificate binds a name to a key, not to a physical host or a person.

A useful analogy is a signed letter of introduction. The signature on the letter confirms that the writer knows you and endorses you. It does not stop you from photocopying the letter and giving copies to friends. If a friend presents the photocopy, the recipient checks the signature, sees it is genuine, and accepts the friend as you — unless the recipient also demands some live proof (like a challenge signed with the private key, which is what TLS does during the handshake). The certificate signature alone is a static endorsement; the handshake is what turns it into a live authentication.

This is why key custody, not certificate custody, is the security-critical operation. A certificate file can be public — it travels in every TLS handshake, sits in Certificate Transparency logs, and is scraped by crawlers. The private key is the asset. If it leaks, the certificate is still cryptographically valid, but the endorsement it carries now applies to whoever has the key. Revocation exists precisely to withdraw the endorsement, but revocation is slow and unreliable in practice, which is why the industry is moving toward short-lived certificates that expire before a compromise has time to be exploited.

In hands-on terms, this is why you can safely paste a certificate into a ticket, email it to a colleague, or commit it to a repository (though you probably should not, for hygiene reasons), but you must never do the same with the private key. The mental model to keep: the certificate is a public statement about a key; the key is the thing that makes the statement true for you and only you.

## 中文

憑證簽章常被說成是 CA 為你的金鑰背書，但值得精確一點理解這句話的意思。CA 簽署的是一個 TBS（to-be-signed，待簽署）結構，裡麵包含你的公鑰。這樣做等於在陳述：「控制此公鑰對應私鑰的實體，已經在某個時刻證明瞭自己對這個名稱的控制權。」簽章本身並不證明你持有私鑰——那是在更早的 CSR 步驟中、你用同一把金鑰簽署 CSR 時就已經證明過的。憑證簽章是疊加在上面的第二個、獨立的陳述。

這個區分之所以重要，是因為兩個陳述在時間上可以分道揚鑣。假設你生成一對金鑰、取得憑證，然後把私鑰複製到第二臺機器。憑證的簽章完全沒變，但現在有兩臺機器可以出示它。CA 的簽章沒有說私鑰存在幾份副本，也沒有說目前由誰持有。它只說：在簽發那一刻，有人證明瞭控制權。從驗證者的角度，兩臺機器都是同樣合法的名稱持有者，因為憑證是把名稱繫結到金鑰，而不是繫結到實體主機或某個人。

一個有用的類比是簽名的介紹信。信上的簽名確認寫信人認識你、為你背書。但它不能阻止你把信影印一份交給朋友。如果朋友拿著影印本去見收信人，收信人檢查簽名、確認真確，就會把朋友當成你——除非收信人同時要求某種即時證明（例如用私鑰簽署一個挑戰，這正是 TLS 握手所做的事）。憑證簽章本身只是一份靜態的背書；握手才是把它變成即時認證的環節。

這就是為何金鑰保管、而非憑證保管，才是安全上的關鍵操作。憑證檔案可以是公開的——它會在每次 TLS 握手時傳送、會出現在 Certificate Transparency 日誌裡、會被爬蟲抓取。私鑰才是真正的資產。如果它洩漏了，憑證在密碼學上仍然有效，但它所承載的背書如今適用於任何持有該金鑰的人。撤銷機制存在的目的正是要收回背書，但實務上撤銷既慢又不可靠，所以業界正轉向短壽命憑證，讓它們在洩漏被利用之前就已過期。

用實作角度說，這就是為何你可以安全地把憑證貼進工單、電郵給同事、甚至提交到程式碼倉庫（雖然基於衞生理由最好別這樣做），但私鑰絕對不可以。要記住的心智模型：憑證是關於某把金鑰的公開陳述；金鑰才是讓那句陳述對你、且只對你成真的東西。

## Key Takeaway

A certificate signature endorses a key, not a machine or a person — which is why protecting the private key matters more than protecting the certificate file.

## Related Concepts
- Proof of possession
- Key custody and rotation

## Diagram
```mermaid
flowchart TD
    A[Generate key pair] --> B[Sign CSR with private key]
    B --> C[CA verifies control]
    C --> D[CA signs TBS with public key]
    D --> E[Certificate binds name to key]
    E --> F[Private key copied to host two]
    F --> G[Both hosts present certificate]
    G --> H[TLS handshake proves live possession]
```
