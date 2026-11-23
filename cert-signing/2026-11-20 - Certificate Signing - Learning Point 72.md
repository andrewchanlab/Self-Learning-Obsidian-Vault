---
title: "2026-11-20 - Certificate Signing - Learning Point 72"
tags:
  - learning
  - cert-signing
created: 2026-11-20
---

# The Signature Is Public Knowledge: Anyone Can Verify, So Why Can't Anyone Forge?

## English

A digital signature on a certificate is often described as a 'seal', which makes it sound like something you can look at but not reproduce. The truth is stranger: the signature is completely public. It travels in every copy of the certificate, in every TLS handshake, in every CT log entry. Anyone with the certificate can read it byte for byte. So the security cannot come from hiding the signature — it must come from the fact that producing a valid signature requires something you cannot copy from it.

The mechanism is asymmetric cryptography. The CA holds a private key and publishes the matching public key inside its own CA certificate. To sign, the CA hashes the TBS (to-be-signed) portion of your certificate with a hash function such as SHA-256, then applies a signing operation to that hash using the private key. To verify, a client re-hashes the same TBS bytes and applies a mathematical check using the public key. The check succeeds only if the signature was produced by the private key corresponding to that public key. This is why the private key is the crown jewel: the public key can be shouted from the rooftops, but recovering the private key from it is believed computationally infeasible for well-chosen key sizes.

A useful analogy: a wax seal is easy to verify by eye but easy to forge with a mould; a signature under RSA or ECDSA is more like a padlock that only one person can close. Everyone can see the padlock is closed (the signature verifies), but only the keyholder could have closed it. Copying the closed padlock gains you nothing — you already had a copy. This is precisely why 'the signature is visible' is not a weakness.

There is a subtlety worth knowing: the verifier does not verify the signature against the certificate's contents alone. It must reconstruct the exact TBS byte sequence the CA signed. If even one byte differs — a reordering of extensions, a different encoding of a string, a trailing newline — the hash changes and the signature fails. This is why DER encoding is canonical and why re-encoding a certificate can break its signature. The math is unforgiving about byte-exactness.

Finally, the security of this scheme is not absolute; it rests on assumptions. If the private key leaks, the signature becomes forgeable by the attacker. If the hash function is broken (collisions become findable), an attacker could craft a different TBS with the same hash and reuse a legitimate signature. If the key size becomes small relative to computing power, the private key can be recovered. Every one of these failure modes is about the key and the algorithm, never about the visibility of the signature itself.

## 中文

憑證上的數碼簽名常被形容為「印章」，聽起來像是可以看但無法複製的東西。真相其實更奇怪：簽名是完全公開的。它會隨每一份憑證副本、每一次 TLS 握手、每一筆 CT 日誌紀錄一起傳播。任何拿到憑證的人都可以逐位元組地讀取它。所以安全性不可能來自「隱藏簽名」——它必須來自另一個事實：要產生一個有效簽名，需要一些你無法從簽名本身複製過來的東西。

機制是非對稱密碼學。CA 持有一把私鑰，並在自己的 CA 憑證裡公開對應的公鑰。簽名時，CA 先用 SHA-256 之類的雜湊函式對你憑證中「待簽部分」（TBS，to-be-signed）做雜湊，再用私鑰對該雜湊執行簽名運算。驗證時，客戶端重新對同一段 TBS 位元組做雜湊，再用公鑰執行數學檢查。只有當簽名確實由該公鑰對應的私鑰產生時，檢查才會透過。這正是私鑰是「皇冠上的寶石」的原因：公鑰可以公告天下，但從公鑰推回私鑰，在金鑰長度選擇得宜的前提下，被認為在計算上不可行。

一個好用的類比：蠟封用眼睛就能驗，但用模具也很容易偽造；RSA 或 ECDSA 下的簽名，更像是一把只有一個人能扣上的掛鎖。所有人都能看到鎖已扣上（簽名驗證透過），但只有持鑰者能扣上它。複製一把已扣上的鎖對你毫無好處——你本來就有一份副本。這正是「簽名可見」不構成弱點的原因。

有一個值得知道的細節：驗證者並不是拿簽名去對「憑證的內容」做驗證，而是必須重建 CA 當初簽下的那串 TBS 位元組。只要差一個位元組——擴充套件欄位順序不同、字串編碼不同、多了一個結尾換行——雜湊就變了，簽名就失敗。這就是 DER 編碼必須是規範形式、而重新編碼一份憑證可能弄壞其簽名的原因。數學對位元組精確性毫不留情。

最後，這套機制的安全性不是絕對的，它建立在若干假設上。私鑰洩漏，攻擊者就能偽造簽名。雜湊函式被攻破（能找到碰撞），攻擊者就能構造另一段 TBS 卻擁有相同雜湊，重複使用一個合法簽名。金鑰長度相對算力變得過小，私鑰就能被還原。以上每一種失效模式，都關於金鑰與演演算法，從來不關於「簽名被看見」本身。

## Key Takeaway

The signature is public by design; security comes from the private key being the only thing that can produce it, not from the signature being hidden.

## Related Concepts
- Asymmetric cryptography
- Hash collision resistance

## Diagram
```mermaid
flowchart TD
    A[CA private key] --> B[Hash TBS bytes]
    B --> C[Sign hash with private key]
    C --> D[Signature travels in certificate]
    D --> E[Client reads public signature]
    E --> F[Rehash TBS bytes]
    F --> G[Verify with CA public key]
    G --> H[Check succeeds only if private key matched]
```
