---
title: "2026-11-29 - Encryption & Decryption - Learning Point 102"
tags:
  - learning
  - encryption
created: 2026-11-29
---

# The Cost of Getting It Wrong: Why Cryptographic Bugs Are Catastrophic and Silent

## English

Most software bugs are annoying; cryptographic bugs are catastrophic. The reason is a property called 'silent failure': a broken cipher almost never throws an exception, crashes, or produces visibly wrong output. If you encrypt a message with a reused nonce, you still get back a perfectly plausible-looking blob of ciphertext. If you accept a forged authentication tag, the decryption still returns bytes. The system reports success while the security guarantee has quietly evaporated. Compare this to a database bug that returns the wrong row — your tests catch it because the answer is wrong. Cryptographic failures produce the right-looking answer with the wrong security properties, and no test that checks outputs alone can detect that. This is why the discipline of cryptography is so obsessed with process: test vectors, review, formal proofs, and libraries that make the dangerous path hard to call.

A concrete example makes this vivid. Imagine two programs encrypt with AES-CTR using the same key and the same starting counter. Each ciphertext looks random and each decrypts correctly on its own. But XOR the two ciphertexts together and the keystream cancels out, leaving the XOR of the two plaintexts — a classic 'two-time pad' failure. Nothing in the output signals a problem. An attacker who knows one plaintext recovers the other instantly. The code passed every round-trip test. The bug is invisible to the very tests most developers write.

This asymmetry between 'looks fine' and 'is fine' is why cryptographic code is judged by different standards than ordinary code. Ordinary code is judged by behaviour on inputs; crypto code must be judged against an adversary who chooses inputs specifically to break it. That adversary is not in your test suite. The only defences are: use well-reviewed libraries, follow their usage contracts exactly (never improvise on nonces, keys, or modes), and treat any deviation from the documented pattern as a potential total break rather than a minor issue.

The practical lesson is to treat cryptography as a place where 'works on my machine' means nothing. A round-trip test proves the encryptor and decryptor agree; it proves nothing about confidentiality. When you review crypto code, ask not 'does it produce the right output?' but 'what does an attacker who sees this output learn?' If you cannot answer that question confidently, the safest move is to replace the code with a higher-level primitive (an AEAD library, a well-known protocol implementation) rather than patch it. The cost of a subtle bug is not a wrong answer — it is a silent, total loss of the property the system was built to provide.

## 中文

大部分軟件錯誤只是令人煩厭，但密碼學的錯誤卻是災難性的。原因在於一種叫「靜默失敗」的性質：一個壞掉的加密幾乎永遠不會拋出異常、不會崩潰，也不會產生明顯錯誤的輸出。如果你用重複的 nonce 去加密訊息，你仍然會得到一段看起來完全合理的密文。如果你接受了一個偽造的認證標籤，解密仍然會回傳位元組。系統報告成功，但安全保證已經悄悄消失了。相比之下，一個資料庫錯誤會回傳錯的行——你的測試會抓到它，因為答案是錯的。密碼學的失敗卻會產生「看起來正確」的答案，但安全性質是錯的，而任何只檢查輸出的測試都無法偵測到這一點。這就是為何密碼學這門學科如此執著於流程：測試向量、審查、形式化證明，以及令危險路徑難以被呼叫的函式庫。

一個具體例子可以令這一點更鮮明。想像兩個程式用 AES-CTR，用同一條金鑰、同一個起始計數器去加密。每段密文看起來都是隨機的，各自解密也都正確。但把兩段密文 XOR 在一起，金鑰流就會互相抵消，剩下兩段明文的 XOR——這是經典的「兩次一次性密碼本」失敗。輸出中沒有任何東西顯示有問題。攻擊者只要知道其中一段明文，就立即還原另一段。這段程式通過了每一個來回加解密測試。這個錯誤對大多數開發者會寫的測試來說，是完全隱形的。

「看起來沒問題」與「真的沒問題」之間這種不對稱，正是密碼學程式碼要用不同標準去衡量的原因。普通程式碼以「對輸入的行為」來判斷；密碼學程式碼則必須以「一個專門挑選輸入來攻破它的對手」來判斷。那個對手並不在你的測試套件裡。唯一的防禦是：使用經過充分審查的函式庫、嚴格遵守它們的使用契約（在 nonce、金鑰或模式上絕不即興發揮），並把任何偏離文件所述模式的改動，視為可能的全面破解，而不是小問題。

實際的教訓，是把密碼學視為一個「在我機器上跑得通」毫無意義的地方。一個來回加解密測試只證明加密器和解密器彼此同意；它對機密性一無所證明。當你審查密碼學程式碼時，不要問「它是否產生正確輸出？」，而要問「看到這段輸出的攻擊者能學到什麼？」。如果你無法有把握地回答這個問題，最安全的做法是用更高階的原語（一個 AEAD 函式庫、一個知名協定實作）取代這段程式碼，而不是修補它。一個微妙錯誤的代價不是錯誤答案——而是系統本來要提供的那個性質，被靜默而徹底地喪失。

## Key Takeaway

Cryptographic bugs fail silently — the output still looks correct — so round-trip tests prove nothing about security, and the only real defence is using well-reviewed primitives exactly as documented.

## Related Concepts
- Silent Failure
- Two-Time Pad

## Diagram
```mermaid
flowchart TD
    A[Crypto Bug Introduced] --> B[No Exception Raised]
    B --> C[Output Looks Random And Valid]
    C --> D[Round Trip Tests Pass]
    D --> E[System Reports Success]
    E --> F[Security Guarantee Silently Gone]
    F --> G[Adversary Exploits Weakness]
    G --> H[Catastrophic Breach Undetected]
```
