---
title: "2026-12-11 - Certificate Signing - Learning Point 135"
tags:
  - learning
  - cert-signing
created: 2026-12-11
---

# Signing the Same CSR Twice: Why Re-Issuance Produces Different Bytes From Identical Input

## English

A CSR is a fixed bundle of bytes: the subject name, the public key, and a signature over both. If the CA reads that exact bundle twice and signs it twice with the same key and the same algorithm, you might expect byte-identical certificates. In practice you usually get two different certificates, and understanding why teaches you what a signature actually commits to. The first reason is the serial number: CAs must assign a unique serial per certificate, often random or counter-based, and the serial lives inside the TBS (to-be-signed) portion. Change one byte of the TBS and the hash changes, so the signature changes too. The second reason is time: the notBefore and notAfter fields are part of the TBS and are stamped at issuance, so two requests minutes apart get different validity windows. The third reason is that many signature schemes are randomised: ECDSA picks a fresh random nonce k for every signature, and RSA-PSS uses a random salt. Even with identical TBS bytes, those algorithms produce different signature bytes each time.

This is the practical meaning of the phrase 'signing is deterministic but not reproducible.' The verification function is deterministic: given a certificate, the check either passes or fails, and every verifier in the world computes the same answer. But the signing function is not a pure function of the CSR alone; it also consumes a serial number, a clock reading, and possibly randomness. So you cannot take a CSR, sign it twice, and expect a byte-for-byte match as a test of correctness. If you want to prove that a CA behaved correctly, you compare the fields that should be stable (subject, public key, extensions) and verify each signature independently, not the raw files.

There is a security consequence too. Because two certificates can describe the same key and the same name but carry different serials and validity windows, revocation is per-certificate, not per-key. Revoking one does not revoke the other. This is why a CA that re-issues a certificate after a mistake must also revoke the old one; otherwise two valid answers to the same question exist simultaneously. It is also why Certificate Transparency logs matter: if the same CSR yields three certificates you did not ask for, the logs are where you find out.

A useful exercise is to sign a CSR twice with a local test CA using the same key and compare the outputs with openssl x509 -text. You will see the serial and dates differ, and if you used ECDSA, the signature bytes differ as well, while the TBS minus those fields is identical. That comparison makes the boundary between 'what the CA copies from your request' and 'what the CA injects' concrete.

The takeaway is that a signature certifies a specific byte string, not a general intention, and re-signing the same request produces a new byte string with its own identity.

## 中文

CSR 是一束固定的位元組：主體名稱、公鑰，以及對兩者的簽名。如果 CA 把這束位元組讀兩次、用同一把金鑰和同一種演算法簽兩次，你可能會以為會得到位元組完全相同的憑證。實際上你通常會得到兩張不同的憑證，而理解原因正好教你「簽名到底承諾了什麼」。第一個原因是序號：CA 必須為每張憑證分配唯一序號，通常是隨機或計數器產生，而序號位於 TBS（待簽署部分）之內。TBS 改了一個位元組，雜湊就變，簽名也跟著變。第二個原因是時間：notBefore 與 notAfter 屬於 TBS，在簽發當刻蓋章，所以相隔幾分鐘的兩次請求會得到不同的有效期。第三個原因是許多簽名方案本身帶隨機性：ECDSA 每次簽名都挑一個新的隨機 nonce k，RSA-PSS 則使用隨機鹽。即使 TBS 位元組完全相同，這些演算法每次產生的簽名位元組也不同。

這就是「簽名是確定性的，但不可重現」這句話的實際含義。驗證函數是確定性的：給定一張憑證，檢查要麼通過要麼失敗，世上每個驗證者算出的答案都一樣。但簽名函數不是只依賴 CSR 的純函數；它還消耗序號、時鐘讀數，可能還有隨機性。所以你不能拿一份 CSR 簽兩次、期待位元組完全一致，來當作正確性的測試。若想證明 CA 行為正確，你應該比較應該穩定的欄位（主體、公鑰、擴展），並各自獨立驗證每個簽名，而不是比對原始檔案。

這裡也有安全後果。因為兩張憑證可以描述同一把金鑰、同一個名稱，卻帶不同序號與有效期，弔銷是逐張憑證計算，而非逐把金鑰。弔銷一張不等於弔銷另一張。這就是為何 CA 在出錯後重新簽發時，必須同時弔銷舊的那張；否則同一個問題會同時存在兩個有效答案。這也是憑證透明度（Certificate Transparency）日誌重要的原因：若同一份 CSR 產出三張你沒要求的憑證，日誌就是你能發現的地方。

一個實用練習是用本地測試 CA 把同一份 CSR 簽兩次，並用 openssl x509 -text 比較輸出。你會看到序號與日期不同；若用 ECDSA，簽名位元組也不同，而扣掉這些欄位後的 TBS 則完全相同。這個比較會讓「CA 從你的請求複製什麼」與「CA 注入什麼」之間的界線變得具體。

重點是：簽名認證的是一個特定的位元組字串，而不是一個籠統的意圖；重簽同一份請求會產生一個帶有自己身份的新位元組字串。

## Key Takeaway

Re-signing the same CSR yields a new certificate because serial, validity dates, and randomised signature nonces all live inside or feed the signing operation.

## Related Concepts
- Certificate serial numbers
- Deterministic verification

## Diagram
```mermaid
flowchart TD
    A[CSR fixed bytes] --> B[CA reads CSR]
    B --> C[Assign unique serial]
    B --> D[Stamp notBefore and notAfter]
    B --> E[Choose signature algorithm]
    C --> F[Build TBS with serial and times]
    D --> F
    E --> G[Sign TBS with randomness]
    F --> G
    G --> H[Different certificate bytes each time]
```
