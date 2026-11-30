---
title: "2026-11-26 - Certificate Signing - Learning Point 90"
tags:
  - learning
  - cert-signing
created: 2026-11-26
---

# Who Checks the Signature, and When: The Verifier's Job Is Bigger Than the Math

## English

It is easy to imagine that a certificate is 'validated' the moment it is signed, but signing is a one-time act performed by the CA, while verification is an act repeated by every client, on every connection, forever. When your browser opens a TLS connection, it does not merely run one signature check. It builds a candidate chain from the leaf certificate up toward a trust anchor it already trusts, then walks that chain link by link, verifying each signature over each child's TBS (the 'to be signed' portion of the certificate, note that the signature covers only the TBS, not the outer signatureAlgorithm field). Only if every link verifies does the chain count as cryptographically sound. After that come the non-cryptographic checks: is the current time inside NotBefore/NotAfter for every certificate in the chain? Does the leaf's subjectAltName actually match the hostname you asked for? Is any certificate in the chain revoked, according to CRL or OCSP data? Does the leaf's keyUsage/extendedKeyUsage permit server authentication? Does a name constraint on some intermediate forbid this leaf? These are separate gates, and a perfect signature passes only the first one.

This matters because the verifier is not neutral. Different clients ship different trust stores, apply different policy rules, and tolerate different degrees of chain sloppiness. A certificate chain that a desktop browser accepts without complaint may be rejected by a Java client, an older Android version, or a command-line tool like curl built against a different CA bundle. None of these clients is 'wrong' in the cryptographic sense; they simply disagree about which roots to trust and which extensions to enforce. The signature is a fact about bytes; the decision to accept is a policy judgement layered on top of that fact.

A useful analogy: a signature on a passport is checked by a border officer, not by the passport holder. The officer must also check that the passport has not expired, that the photo matches the person, that the issuing country is one their government recognises, and that the passport is not on a watchlist. The signature alone, however perfect, never settles those questions. Likewise, a certificate's signature is necessary but never sufficient, and the entity doing the deciding is the verifier, not the CA.

Practically, this means debugging certificate problems usually starts with 'which verifier is complaining, and what does it actually check?' Running openssl s_client against a server shows you the chain as delivered; running openssl verify -CAfile against your local trust bundle shows you whether a particular verifier would accept it. The two answers can differ, and knowing which one you are looking at saves hours. The signature is the same in both cases; the surrounding policy is not.

## 中文

很多人會以為憑證「一簽就等於有效」，但簽署係憑證授權機構（CA）一次性做嘅動作，而驗證就係每一個客戶端、每一次連線、永遠都要重複做嘅事。當你嘅瀏覽器開啟 TLS 連線，佢唔止做一次簽名檢查。佢會由 leaf 憑證向上構建一條候選鏈，直到一個佢本身已經信任嘅信任錨（trust anchor），然後逐環驗證：每一張子憑證嘅 TBS（即「將被簽署」嘅部分，請注意，簽章只涵蓋 TBS，並不涵蓋外層的 signatureAlgorithm 欄位）上面嘅簽名。只有每一環都驗證通過，條鏈先算得上密碼學上完整。之後仲有一連串非密碼學嘅檢查：現在時間係唔係落喺鏈上每一張憑證嘅 NotBefore/NotAfter 之內？leaf 嘅 subjectAltName 係唔係真係符合你要求嘅主機名？鏈上有冇任何憑證喺 CRL 或 OCSP 資料入面顯示已被撤銷？leaf 嘅 keyUsage/extendedKeyUsage 有冇允許伺服器認證？某個中繼憑證嘅 name constraint 有冇禁止呢張 leaf？呢啲係一道道獨立嘅閘，一個完美嘅簽名只係過咗第一道。

呢點重要，因為驗證者唔係中立嘅。唔同客戶端內建唔同嘅信任儲存庫、套用唔同嘅政策規則、對鏈嘅鬆散程度亦有唔同容忍度。一條桌面瀏覽器毫無怨言接受嘅憑證鏈，可能被 Java 客戶端、舊版 Android、或者用另一個 CA bundle 編譯嘅 curl 拒絕。呢啲客戶端喺密碼學意義上都唔算「錯」；佢哋只係對「邊啲根憑證值得信」同「邊啲擴展要強制執行」有分歧。簽名係關於位元組嘅事實；接受與否係疊喺呢個事實上面嘅政策判斷。

一個好用嘅比喻：護照上嘅簽名係由邊境人員檢查，唔係由護照持有人檢查。邊境人員仲要查護照有冇過期、相片係唔係本人、簽發國係唔係佢哋政府承認、護照有冇喺監察名單上。簽名本身幾完美都好，都唔會解答呢啲問題。同樣道理，憑證嘅簽名係必要但永遠唔充分，而做決定嘅係驗證者，唔係 CA。

實務上，呢點意味住排解憑證問題通常由「邊個驗證者喺投訴，佢實際檢查啲乜？」開始。對伺服器跑 openssl s_client 會顯示實際送達嘅鏈；對你本機嘅信任 bundle 跑 openssl verify -CAfile 就會顯示某個特定驗證者會唔會接受。兩個答案可以唔同，知道你自己睇緊邊個，可以慳返幾個鐘。兩個情況入面簽名都一樣；唔同嘅係周圍嘅政策。

## Key Takeaway

Signing happens once at the CA, but verification happens on every connection at every client, and each verifier applies its own trust store and policy on top of the same signature.

## Related Concepts
- Trust store
- Chain building

## Diagram
```mermaid
flowchart TD
    A[Client opens TLS connection] --> B[Build candidate chain from leaf to trusted root]
    B --> C[Verify each signature over each child TBS]
    C --> D{All links verify}
    D -->|No| E[Reject chain]
    D -->|Yes| F[Check time validity SAN revocation keyUsage name constraints]
    F --> G{All policy gates pass}
    G -->|No| E
    G -->|Yes| H[Accept certificate]
```
