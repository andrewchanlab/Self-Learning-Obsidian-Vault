---
title: "2026-12-01 - Certificate Signing - Learning Point 95"
tags:
  - learning
  - cert-signing
created: 2026-12-01
---

# The Certificate You Receive Is Not the Certificate That Was Signed: Envelope Versus Payload

## English

When a certificate travels from a CA to your server, it passes through several layers of wrapping: PEM armour with base64 and header lines, sometimes a PKCS#12 container, sometimes a TLS handshake message. It is tempting to think the signature protects all of that. It does not. The signature covers only the tbsCertificate — the inner payload — and everything else is envelope. Confusing the two leads to a specific class of bug: people assume that if the file is intact, the signature must be fine, or conversely that a corrupted PEM header means the certificate is compromised.

The envelope includes the PEM headers (-----BEGIN CERTIFICATE----- and its matching footer), the base64 encoding with its line breaks, the outer SEQUENCE wrapper of the X.509 Certificate structure, the signatureAlgorithm field that appears outside the tbsCertificate, and the signatureValue BIT STRING itself. None of these are covered by the signature in the sense that altering them does not change the hash of the signed bytes. But altering them does break parsing or verification in other ways: a mangled base64 line produces a different byte sequence, which is then interpreted as a different certificate — usually a parse error, occasionally a different but valid-looking one.

The signatureAlgorithm field deserves special attention because it appears twice: once inside the tbsCertificate and once outside. This redundancy is historical and is meant to let a verifier check that the algorithm the CA intended to use matches the algorithm actually used. In practice, verifiers must check that the two agree; if they disagree, the certificate is malformed and should be rejected. This is a small but real defence against certain substitution attacks, and it is the reason both fields exist despite looking redundant.

The practical consequence is that 'the certificate file is intact' and 'the certificate is validly signed' are different claims. You can have a perfectly intact PEM file whose signature is invalid (the tbsCertificate was tampered with before signing, or the signature was forged). You can also have a file whose outer envelope has been re-wrapped — converted between PEM and DER, bundled into a PKCS#12, extracted again — while the signature remains perfectly valid, because the tbsCertificate bytes survived the round trip unchanged. Most tooling gets this right, but hand-editing certificates or writing custom parsers is where the distinction bites.

When debugging, separate the two questions. First, does the file parse into a well-formed X.509 structure? That is an envelope question. Second, does the signature over the tbsCertificate verify against the issuer's public key? That is a payload question. Answering them in that order — parse, then verify — matches how real verifiers work and prevents the common mistake of blaming the signature for what is actually a transport or encoding problem.

## 中文

當憑證從 CA 傳到你的伺服器時，會經過好幾層包裝：帶有 base64 與標頭行的 PEM 外殼、有時是 PKCS#12 容器、有時是 TLS 握手訊息。人們很容易以為簽章保護了這一切。其實不然。簽章只涵蓋 tbsCertificate——內層的內容——其餘都只是信封。混淆這兩者會導致一類特定的錯誤：人們以為只要檔案完整，簽章就一定沒問題；或者反過來，以為 PEM 標頭壞掉就代表憑證被入侵了。

信封包括 PEM 標頭（-----BEGIN CERTIFICATE----- 及其對應的結尾行）、帶換行的 base64 編碼、X.509 Certificate 結構的外層 SEQUENCE 包裝、出現在 tbsCertificate 之外的 signatureAlgorithm 欄位，以及 signatureValue 這個 BIT STRING 本身。這些都不在簽章的涵蓋範圍內——就「改動它們不會改變被簽署位元組的雜湊」這個意義而言。但改動它們會以其他方式破壞解析或驗證：一行被弄壞的 base64 會產生不同的位元組序列，於是被解讀成另一張憑證——通常是解析錯誤，偶爾會變成另一張看起來有效但不同的憑證。

signatureAlgorithm 欄位特別值得注意，因為它出現兩次：一次在 tbsCertificate 內，一次在外。這種重複是歷史因素，用意是讓驗證者能檢查 CA 打算使用的演算法，是否與實際使用的演算法一致。實務上，驗證者必須確認兩者相符；若不一致，該憑證即為格式錯誤，應予拒絕。這是針對某些替換攻擊的一種雖小但真實的防禦，也是這兩個欄位儘管看似多餘卻都存在的原因。

實務上的結論是：「憑證檔案完整」和「憑證的簽章有效」是兩個不同的主張。你可能有完全無損的 PEM 檔，簽章卻無效（tbsCertificate 在簽署前就被動過手腳，或簽章是偽造的）。你也可能有外層信封被重新包裝過的檔案——在 PEM 與 DER 之間轉換、打包進 PKCS#12、再取出來——而簽章依然完全有效，因為 tbsCertificate 的位元組在來回轉換中毫髮無傷。多數工具都能正確處理，但手動編輯憑證或自行撰寫解析器時，這個區別就會咬人。

除錯時，把兩個問題分開問。第一，這個檔案能否解析成結構良好的 X.509？這是信封問題。第二，tbsCertificate 上的簽章能否用簽發者公鑰驗證通過？這是內容問題。按這個順序回答——先解析，再驗證——正好符合真實驗證器的運作方式，也能避免把傳輸或編碼問題誤怪到簽章頭上的常見錯誤。

## Key Takeaway

The signature protects only the inner tbsCertificate payload, so always separate 'does the file parse?' from 'does the signature verify?' when debugging.

## Related Concepts
- PEM and DER Encoding
- X.509 Certificate Structure

## Diagram
```mermaid
flowchart TD
    A[Certificate File Received] --> B[PEM Armour Envelope]
    B --> C[Base64 Decoding]
    C --> D[Outer X509 SEQUENCE]
    D --> E[Outer signatureAlgorithm Field]
    D --> F[Inner tbsCertificate Payload]
    D --> G[signatureValue BIT STRING]
    F --> H[Signature Covers Only This]
    E --> H
    G --> H
```
