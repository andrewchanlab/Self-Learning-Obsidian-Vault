---
title: "2026-12-13 - Certificate Signing - Learning Point 141"
tags:
  - learning
  - cert-signing
created: 2026-12-13
---

# Certificate Signing Without a Signature: Proof of Possession and the CSR as a Self-Signature

## English

Most people think the story of certificate signing begins at the CA. It actually begins earlier, when you build the CSR. To create a CSR you must sign the embedded public key with the matching private key. That self-signature is called the proof of possession, and it is the only thing in the whole pipeline that proves you actually control the key you are asking to have certified. Without it, anyone could submit a CSR containing somebody else's public key and walk away with a certificate binding a name to a key they cannot use. The CA cannot verify this by looking at the key — a public key is just numbers, and numbers do not know who owns them.

Mechanically, the CSR is a PKCS#10 structure: a CertificationRequestInfo (version, subject name, subject public key, optional attributes) plus a signatureAlgorithm and a signature value. The signature is computed over the CertificationRequestInfo using the private key corresponding to the embedded public key. When the CA parses the CSR, it extracts the public key from the CertificationRequestInfo, recomputes the hash of the same bytes, and verifies the signature against that public key. If it verifies, the applicant demonstrably held the private key at the moment the CSR was created. This is a neat trick: a signature that is verified with the very key it protects.

There is a subtlety. The proof of possession is only a proof at a point in time. It says nothing about whether the applicant still holds the key, or whether the key will be used responsibly. It also says nothing about whether the applicant is authorised to request a certificate for the name in the subject field. That is why domain control validation (DCV) exists as a separate step: the CA must independently confirm that whoever submitted the CSR actually controls the identifier they want certified. Possession of a key and control of a name are two distinct claims, and a certificate only becomes meaningful when both are true.

A useful mental model: the CSR is a sealed envelope containing a public key, a proposed name, and a wax seal made with the matching private key. The CA can break the seal, check it was made by the holder of the private key, and then decide whether to trust the name written on the envelope. If the seal is missing or wrong, the envelope is just a piece of paper with numbers on it. This is why a CSR cannot be forged without the private key, and why a CSR alone is never sufficient for issuance.

In practice, when a CSR fails the proof-of-possession check, tooling usually reports a generic 'invalid CSR' or 'signature verification failed' error, which can be confusing because the subject and public key fields look perfectly fine. The fix is almost always to regenerate the CSR from the same private key that produced it — do not hand-edit a CSR or transplant a public key into a template, because the self-signature will no longer match the bytes it covers.

## 中文

多數人以為憑證簽署的故事由 CA 開始，其實更早——由你建立 CSR 那一刻就開始。要建立 CSR，你必須用對應的私鑰簽署內含的公鑰。這個自簽名稱為「持有證明」（proof of possession），是整條流程中唯一能證明你確實掌控那把申請憑證的公鑰的東西。沒有它，任何人都可以提交一份內含他人公鑰的 CSR，然後取得一張把名字綁到一把自己用不到的鑰匙上的憑證。CA 單看公鑰是無法驗證這一點的——公鑰只是一堆數字，數字不會知道自己屬於誰。

從機制上說，CSR 是一個 PKCS#10 結構：一個 CertificationRequestInfo（包含版本、主體名稱、主體公鑰、可選屬性），加上一個 signatureAlgorithm 和一個 signature 值。簽名是用內含公鑰對應的私鑰，對 CertificationRequestInfo 計算出來的。CA 解析 CSR 時，會從 CertificationRequestInfo 取出公鑰，重新計算同一段位元組的雜湊，再用該公鑰驗證簽名。若驗證通過，即證明申請人在建立 CSR 的那一刻確實持有私鑰。這是個巧妙的設計：用被保護的鑰匙本身來驗證保護它的簽名。

這裡有個微妙之處。持有證明只是某個時間點的證明，它不說明申請人之後是否仍持有該鑰匙，也不說明該鑰匙會被如何負責任地使用。它更不說明申請人是否有權為 subject 欄位中的名稱申請憑證。這就是為何域名控制驗證（DCV）要作為獨立步驟存在：CA 必須另外確認提交 CSR 的人確實控制那個想要被認證的識別碼。持有鑰匙與控制名稱是兩個不同的主張，只有兩者同時成立，憑證才有意義。

一個好用的心智模型：CSR 是一個密封信封，裡面裝著一把公鑰、一個建議的名稱，以及一個用對應私鑰蓋上的蠟封。CA 可以拆開封印，確認它是由私鑰持有人所蓋，然後再決定是否信任信封上寫的名字。若封印缺失或錯誤，信封就只是一張寫著數字的紙。這就是為何沒有私鑰就無法偽造 CSR，也是為何單靠 CSR 永遠不足以完成簽發。

實務上，當 CSR 過不了持有證明檢查時，工具通常只回報籠統的「invalid CSR」或「signature verification failed」，令人困惑，因為 subject 和公鑰欄位看起來完全正常。解決方法幾乎總是用產生該 CSR 的同一把私鑰重新產生 CSR——不要手動編輯 CSR，也不要把公鑰移植進範本，因為自簽名將不再與它所覆蓋的位元組吻合。

## Key Takeaway

A CSR carries its own self-signature made with the private key, and that proof of possession is the first and most basic check in the whole signing pipeline.

## Related Concepts
- Proof of Possession
- PKCS#10 CertificationRequestInfo

## Diagram
```mermaid
flowchart TD
    A[Applicant builds CertificationRequestInfo] --> B[Hash the CertificationRequestInfo]
    B --> C[Sign hash with private key]
    C --> D[CSR contains info plus signature]
    D --> E[CA parses CSR and extracts public key]
    E --> F[CA recomputes hash and verifies signature]
    F --> G[Proof of possession confirmed]
    G --> H[Separate domain control validation follows]
```
