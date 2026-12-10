---
title: "2026-12-11 - Certificate Signing - Learning Point 136"
tags:
  - learning
  - cert-signing
created: 2026-12-11
---

# The Signature Does Not Protect the Envelope: What an Attacker Can Change Without Breaking the Math

## English

A signed certificate is often imagined as a sealed letter: tamper with it and the seal breaks. That intuition is half right. The CA's signature covers the TBS certificate, a precisely defined structure of fields. It does not cover the outer encoding that carries those fields, the file format they arrive in, or any metadata shipped alongside. If you change the PEM armour, add blank lines, re-wrap the base64 at different column widths, or convert DER to PEM and back, the signature still verifies, because the verifier decodes the envelope first and then checks the payload. This is by design: the signature protects meaning, not packaging.

The gap becomes interesting when you ask what else travels with a certificate and is not signed. The chain your server sends is a list of separate certificates, each with its own signature; nothing signs the list as a whole. So an attacker who can tamper with the handshake can drop an intermediate, reorder the chain, or append an unrelated certificate, and no cryptographic check on any individual certificate will notice. The client must rebuild the path itself and decide whether the set it received is sufficient. Similarly, the server's choice of which certificate to present for a given hostname is a runtime decision, not a signed one; a server holding certificates for ten domains can present the wrong one and the signature will be perfectly valid, just irrelevant.

Another unsigned surface is the mapping between the certificate and the thing it is served by. The signature binds a name to a public key. It says nothing about which IP address, process, or container holds the matching private key, or whether that party is authorised to use it. If a private key leaks, the attacker can present the same signed certificate from anywhere and the math will not complain. Revocation exists precisely because the signature cannot express 'this key is no longer under the owner's control.'

Even the certificate's own extensions sit inside the TBS and are therefore signed, but how a client treats them is policy, not cryptography. A critical extension the client does not understand must cause rejection; a non-critical one may be ignored. Two clients can read the same signed bytes and reach different verdicts because their policy differs. That is not a flaw in the signature; it is a reminder that the signature only guarantees the bytes have not changed since the CA wrote them.

A good mental model is a signed document inside a plain manila envelope. The signature proves the document is authentic. It says nothing about who carried the envelope, whether pages were added around it, or whether the recipient read the right document. When debugging TLS, ask separately: is the signed payload intact, and is the unsigned context around it correct?

The takeaway is that a certificate signature protects a well-defined payload and nothing else, so chain assembly, certificate selection, and key custody are all unsigned jobs that the verifier and the server must get right on their own.

## 中文

人們常把已簽署的憑證想像成一封蓋了火漆的信：一動就破。這個直覺只對一半。CA 的簽名覆蓋的是 TBS 憑證，一個精確定義的欄位結構。它不覆蓋承載這些欄位的外層編碼、它們抵達時的檔案格式，也不覆蓋隨附的中繼資料。你若改動 PEM 外殼、加入空行、用不同欄寬重新折行 base64，或把 DER 轉成 PEM 再轉回，簽名依然驗證透過，因為驗證者先解開外層，再檢查內層。這是刻意設計：簽名保護的是意義，不是包裝。

當你問「還有什麼東西隨憑證一起旅行、卻沒有被簽名」時，這個落差就變得有趣。你的伺服器送出的憑證鏈是一串各自帶簽名的獨立憑證；沒有任何東西對整串清單簽名。所以能篡改交握的攻擊者可以丟掉一張中繼憑證、重排順序，或塞入一張無關憑證，而對任何單張憑證的密碼學檢查都不會察覺。客戶端必須自行重建路徑，並判斷收到的集合是否足夠。同樣地，伺服器針對某個主機名稱選擇出示哪張憑證，是執行期決定而非簽名決定；一臺持有十個網域憑證的伺服器可以出示錯的那張，簽名完全有效，只是不相關。

另一個未簽名的表面，是憑證與「由誰提供服務」之間的對應關係。簽名把名稱綁到公鑰，卻沒說哪個 IP、哪個行程、哪個容器持有對應私鑰，也沒說該方是否有權使用。私鑰一旦外洩，攻擊者可以從任何地方出示同一張已簽署憑證，數學不會抱怨。弔銷之所以存在，正因為簽名無法表達「這把金鑰已不在擁有者控制之下」。

憑證自身的擴充套件位於 TBS 之內，因此也被簽名；但客戶端如何處理它們屬於政策，而非密碼學。客戶端看不懂的 critical 擴充套件必須導致拒絕；非 critical 的可以忽略。兩個客戶端可以讀同一堆已簽署位元組，卻得出不同結論，因為政策不同。這不是簽名的缺陷，而是提醒：簽名只保證位元組自 CA 寫下後未曾改變。

好的心智模型是：一份已簽署的檔案放在普通牛皮紙信封裡。簽名證明檔案是真的，卻沒說誰送信封、旁邊有沒有被夾頁，或收件人有沒有讀對檔案。除錯 TLS 時要分開問：已簽署的內層是否完好？外層那些未簽名的脈絡是否正確？

重點是：憑證簽名只保護一個明確定義的內層，其他一概不管；因此鏈組裝、憑證選擇與金鑰保管，都是驗證者與伺服器必須自行做對的未簽名工作。

## Key Takeaway

The CA signs the TBS payload only, so chain order, certificate selection, and private-key custody are unsigned problems the surrounding system must solve.

## Related Concepts
- TBS certificate
- Chain assembly

## Diagram
```mermaid
flowchart TD
    A[Certificate File Arrives] --> B[Decode Envelope]
    B --> C[Signed TBS Payload]
    B --> D[Unsigned Packaging]
    D --> E[PEM Armour Changes]
    D --> F[Base64 Rewrap]
    D --> G[DER to PEM Convert]
    C --> H[Signature Verifies]
    E --> H
    F --> H
    G --> H
```
