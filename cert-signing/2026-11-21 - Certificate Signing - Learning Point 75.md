---
title: "2026-11-21 - Certificate Signing - Learning Point 75"
tags:
  - learning
  - cert-signing
created: 2026-11-21
---

# What a Certificate Signature Does Not Protect: Integrity of the Envelope vs. Integrity of the Meaning

## English

A digital signature on an X.509 certificate guarantees one narrow thing: that the bytes of the to-be-signed (TBS) portion have not changed since the signer produced them, and that whoever holds the signer's private key produced them. It says nothing about whether the field values inside those bytes are sensible, current, or honest. Imagine a notary who stamps a sealed envelope: the wax proves the envelope was closed by the notary and untouched since, but it does not prove the letter inside is true. If a CA is tricked into signing a certificate for a domain the requester does not control, or if a CA's validation process is sloppy, the resulting certificate still carries a mathematically perfect signature. Verification tools will happily accept it because the math is correct. This is why mis-issuance is a policy failure, not a cryptographic one, and why schemes like Certificate Transparency exist: they do not make signatures stronger, they make bad-but-valid signatures visible.

A second thing the signature does not cover is the surrounding encoding. In PEM, the certificate is Base64 text wrapped in BEGIN/END lines; in DER, it is raw binary; in PKCS#7 or PKCS#12 bundles, it is embedded inside a larger structure. Signature verification happens over the DER-encoded TBS bytes, not over the PEM text you see in a file. If you convert PEM to DER and back, the signature still verifies because the underlying TBS bytes are unchanged. But if any tool re-encodes the certificate in a way that alters the TBS (for example, by changing string types or reordering extensions), the signature will fail even though every human-readable field looks identical. This is why byte-exactness matters and why you should never hand-edit a certificate file.

A third limit is semantic: the signature binds a name to a public key, not to a machine, a service, or a behaviour. If the private key behind that public key is later stolen, the signature on the certificate remains valid until expiry or revocation. The certificate does not know its key has leaked. Similarly, if the server behind the certificate is compromised and starts serving malware, the certificate still verifies. The signature is a statement about identity binding at signing time, not a warranty about what the holder will do next. Treat it as a claim, not a guarantee.

Finally, the signature does not tell you whether the signer was authorised to sign. A certificate can be signed by any key; whether a client trusts that key depends entirely on the client's trust store and path-building rules. In a test environment, you can sign a certificate for any domain with your own CA and the signature will be perfect; browsers reject it because your CA is not in their trust store, not because the signature is wrong. This separation between mathematical validity and trust is the single most important thing to internalise when debugging TLS problems: a failed handshake is usually a trust or name problem, not a signature problem.

## 中文

X.509 憑證上的數位簽章只保證一件很窄的事：待簽署部分（TBS, to-be-signed）的位元組自簽署者產生之後沒有被改動過，而且是由持有簽署者私鑰的人所產生。它完全沒有說明那些位元組內的欄位值是否合理、是否最新、是否誠實。想像一位公證人在密封信封上蓋章：蠟印證明信封由公證人封上、之後未被動過，但並不證明信件的內容是真的。如果 CA 被騙去為一個申請人並不控制的網域簽發憑證，或者 CA 的驗證流程馬虎，所產生的憑證仍然帶著數學上完美的簽章。驗證工具會欣然接受，因為數學是對的。這就是為何錯誤簽發是政策失效而非密碼學失效，也是為何存在 Certificate Transparency 之類的機制：它們不會令簽章更強，而是令「有效但糟糕」的簽章變得可見。

簽章不覆蓋的第二件事是周邊的編碼。在 PEM 中，憑證是包在 BEGIN/END 行內的 Base64 文字；在 DER 中，它是原始二進位；在 PKCS#7 或 PKCS#12 捆綁包中，它嵌在更大的結構內。簽章驗證是對 DER 編碼的 TBS 位元組進行，而不是對你在檔案中看到的 PEM 文字。如果你把 PEM 轉成 DER 再轉回，簽章仍然驗證通過，因為底層 TBS 位元組沒有改變。但如果任何工具以改變 TBS 的方式重新編碼憑證（例如改變字串類型或重新排序擴展），簽章就會失敗，即使每個人類可讀的欄位看起來一模一樣。這就是為何位元組精確性重要，也是為何你不應手動編輯憑證檔案。

第三個限制是語意上的：簽章把一個名稱綁定到一個公鑰，而不是綁定到一部機器、一個服務或一種行為。如果該公鑰背後的私鑰後來被盜，憑證上的簽章在到期或被撤銷之前仍然有效。憑證不知道自己的金鑰已洩漏。同樣地，如果憑證背後的伺服器被入侵並開始提供惡意軟件，憑證仍然驗證通過。簽章是關於簽署那一刻身分綁定的陳述，而不是對持有人下一步行為的保證。把它當作一項聲明，而不是保證。

最後，簽章不會告訴你簽署者是否有權簽署。任何金鑰都可以簽署憑證；客戶端是否信任該金鑰，完全取決於客戶端的信任儲存與路徑建構規則。在測試環境中，你可以用自己的 CA 為任何網域簽署憑證，簽章會完美無瑕；瀏覽器拒絕它，是因為你的 CA 不在它們的信任儲存中，而不是因為簽章錯了。這種數學有效性與信任之間的分離，是除錯 TLS 問題時最需要內化的一點：握手失敗通常是信任或名稱問題，而不是簽章問題。

## Key Takeaway

A valid signature proves the bytes were not tampered with and came from the holder of a key — it proves nothing about whether the claims inside are true, current, or trusted.

## Related Concepts
- Trust store and path building
- Certificate Transparency

## Diagram
```mermaid
flowchart TD
    A[CA Private Key] --> B[Sign TBS Bytes]
    B --> C[Certificate Signature]
    C --> D[Verifier Checks Math]
    D --> E[Signature Valid]
    E --> F[Field Values Accepted]
    E --> G[Encoding Accepted]
    F --> H[Misissuance Possible]
    G --> H
```
