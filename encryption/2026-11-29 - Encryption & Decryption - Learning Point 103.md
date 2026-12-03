---
title: "2026-11-29 - Encryption & Decryption - Learning Point 103"
tags:
  - learning
  - encryption
created: 2026-11-29
---

# Compliance Is Not Security: What Standards and Audits Actually Certify

## English

Organisations often treat a compliance checkbox — PCI DSS, HIPAA, ISO 27001, FIPS 140 validation — as proof that their encryption is sound. It is not, and conflating the two is one of the most common reasons real systems stay broken while passing audits. Compliance frameworks certify that a documented process exists and that certain controls are in place. They do not certify that the cryptography in your particular application is correct. A team can pass an audit by showing that 'data is encrypted at rest with AES-256' while, in practice, storing the encryption key in the same database as the ciphertext, or reusing a nonce across every record. Both facts are invisible to an auditor checking a policy document.

FIPS 140 is a useful case to examine because it is often misunderstood. It validates cryptographic modules — the implementation of algorithms — against a published standard, at defined security levels. A module being FIPS-validated tells you something real about how that module was built and tested. But it says nothing about whether your application called it correctly. You can use a validated AES-GCM module and still destroy your security by reusing a nonce. The validation covers the tool, not the carpenter. Similarly, a 'FIPS-approved algorithm' list tells you which algorithms are acceptable in a regulated context; it does not tell you whether your key management, your nonce discipline, or your error handling are safe.

This gap matters because auditors and attackers are looking at different things. The auditor asks: is there a policy, a documented procedure, a record of key rotation? The attacker asks: can I recover the key, replay a message, or exploit an error message? These are orthogonal questions. A system can be fully compliant and trivially breakable, or non-compliant in paperwork yet cryptographically solid. The dangerous outcome is a team that treats 'we passed the audit' as 'we can stop thinking about security' — because the audit was never designed to answer the question the attacker is asking.

The constructive way to hold both ideas is to treat compliance as a floor, not a ceiling. Compliance gives you institutional pressure to have key management, logging, and documented procedures — all genuinely useful. But the security work happens at the level of the actual data flow: where keys live, how nonces are generated, what happens on decryption failure, whether error messages leak. Those questions are answered by threat modelling and code review, not by a certificate. A good habit is to ask, for any 'we are compliant' claim, the follow-up question: 'and what specifically have we verified about how our code uses the primitive?' If the answer is vague, the certificate is hiding a gap rather than closing one.

## 中文

機構往往把一張合規勾選表——PCI DSS、HIPAA、ISO 27001、FIPS 140 驗證——當成其加密穩妥的證明。事實並非如此，而把兩者混為一談，正是真實系統在通過審計的同時仍然破破爛爛的最常見原因之一。合規框架認證的是：存在一套有文件記錄的流程，以及某些控制措施已經到位。它們並不認證你這個特定應用程式裡的密碼學是否正確。一個團隊可以靠展示「靜態資料以 AES-256 加密」而通過審計，但實際上把加密金鑰存放在與密文同一個資料庫裡，或者對每一筆記錄重用同一個 nonce。這兩件事，對於只檢查政策文件的審計員來說，都是隱形的。

FIPS 140 是一個值得細看的例子，因為它經常被誤解。它驗證的是密碼學模組——即演算法的實作——是否符合一個已發布的標準，並按定義的安全等級評定。一個模組獲得 FIPS 驗證，確實告訴你一些關於該模組如何被建構和測試的真實資訊。但它完全沒有說明你的應用程式有沒有正確地呼叫它。你可以用一個已驗證的 AES-GCM 模組，卻因為重用 nonce 而徹底摧毀自己的安全性。驗證涵蓋的是工具，不是木匠。同樣地，「FIPS 認可演算法」清單告訴你哪些演算法在受監管環境中可被接受；它不會告訴你你的金鑰管理、你的 nonce 紀律，或你的錯誤處理是否安全。

這個落差之所以重要，是因為審計員和攻擊者看的東西不同。審計員問：有沒有政策、有沒有文件化的程序、有沒有金鑰輪替的記錄？攻擊者問：我能不能還原金鑰、重播訊息，或利用錯誤訊息？這些是正交的問題。一個系統可以完全合規卻輕易被攻破，也可以在紙面上不合規但密碼學上紮實。危險的結果，是一個團隊把「我們通過了審計」當成「我們可以不再思考安全」——因為審計從來就不是設計來回答攻擊者正在問的那個問題。

同時掌握這兩個觀念的建設性做法，是把合規當成地板，而不是天花板。合規給你制度上的壓力去擁有金鑰管理、日誌記錄和文件化程序——這些都真正有用。但安全工作發生在實際資料流這個層面：金鑰住在哪裡、nonce 如何產生、解密失敗時會發生什麼、錯誤訊息會不會洩漏。這些問題要靠威脅建模和程式碼審查來回答，而不是靠一張證書。一個好習慣是：對任何「我們合規」的說法，追問一句：「那麼，關於我們的程式碼如何使用這個原語，我們具體驗證了什麼？」如果答案含糊，那張證書就是在掩蓋一個缺口，而不是把它補上。

## Key Takeaway

Compliance certifies that a process and controls exist, not that your application uses cryptography correctly — it is a floor for institutional discipline, never proof of security.

## Related Concepts
- FIPS 140
- Threat Modelling

## Diagram
```mermaid
flowchart TD
    A[Compliance Audit] --> B[Policy Documented]
    A --> C[Controls Present]
    B --> D[Audit Passed]
    C --> D
    D --> E[Assumed Secure]
    F[Attacker] --> G[Key Recovered]
    F --> H[Nonce Reused]
    G --> I[System Broken]
    H --> I
    E --> I
```
