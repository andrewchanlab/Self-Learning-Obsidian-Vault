---
title: "2026-11-27 - Encryption & Decryption - Learning Point 98"
tags:
  - learning
  - encryption
created: 2026-11-27
---

# Test Vectors and Known-Answer Tests: Proving Your Cipher Does What the Spec Says

## English

How do you know your implementation of AES-GCM is correct? You cannot tell by looking at the output, because good ciphertext looks like random noise, and bad ciphertext also looks like random noise. The only practical way is a known-answer test (KAT): a published triple of key, plaintext, and expected ciphertext, usually with a fixed nonce, taken from the algorithm's specification or a standards document. If your implementation reproduces the expected bytes exactly, you have strong evidence it matches the spec.

Test vectors matter because the failure modes of crypto code are silent. A single wrong byte in a lookup table, an off-by-one in a counter, or a swapped endianness convention will still produce output that looks random and decrypts to something, just not the right something. Without a KAT, that bug can ship and only surface years later when two systems disagree, at which point the data may already be unreadable.

KATs also protect you during refactors and upgrades. If you rewrite the inner loop for performance, or swap a library for a faster one, the KATs tell you whether the observable behaviour changed. They are cheap to run, they catch regressions immediately, and they do not require you to understand the math. You should keep them in the test suite forever, not just during initial development.

Beyond single KATs, good crypto test suites include negative tests: wrong key must fail, tampered tag must fail, truncated ciphertext must fail, and a nonce of the wrong length must be rejected. These are just as important as the positive cases, because they confirm your error handling is actually doing its job rather than silently accepting bad input. A decryptor that returns garbage instead of an error is a decryptor that hides bugs.

Finally, remember that a KAT proves conformance, not security. It shows your code matches the spec on the tested inputs; it does not prove your key management is sound, your nonces are unique, or your error messages do not leak. Those require separate review. Test vectors are a necessary foundation, not a substitute for thinking about the whole system.

## 中文

你點知自己嘅 AES-GCM 實作係啱嘅？你冇辦法靠望輸出嚟判斷，因為好嘅密文睇落似隨機噪音，壞嘅密文都一樣似隨機噪音。唯一實際可行嘅方法係 known-answer test（KAT）：一組公佈咗嘅密鑰、明文同預期密文三件套，通常配一個固定 nonce，嚟自演算法規格或者標準文件。如果你嘅實作能夠一字不差咁重現預期位元組，你就有一個強烈證據證明佢符合規格。

Test vector 之所以重要，係因為密碼程式碼嘅失敗模式係無聲嘅。查表入面一個錯位元組、計數器入面一個 off-by-one，或者調轉咗嘅位元組序慣例，都仍然會產生睇落隨機嘅輸出，而且解得出啲嘢——只不過唔係正確嗰啲嘢。冇 KAT 嘅話，呢個 bug 可以出貨，直到幾年後兩個系統唔一致先浮面，而嗰陣啲資料可能已經讀唔返。

KAT 亦喺重構同升級期間保護你。如果你為咗效能重寫內層迴圈，或者換咗個更快嘅函式庫，KAT 會話俾你知可觀察行為有冇變。佢哋跑起上嚟好便宜，可以即刻捉到退化，而且唔需要你明個數學。你應該將佢哋永遠留喺測試套件入面，唔好淨係喺最初開發嗰陣用。

除咗單一 KAT，好嘅密碼測試套件仲包括負面測試：錯密鑰必須失敗、被篡改嘅標籤必須失敗、被截斷嘅密文必須失敗、長度唔啱嘅 nonce 必須被拒絕。呢啲同正面案例一樣重要，因為佢哋確認你嘅錯誤處理真係做緊嘢，而唔係靜靜雞接受壞輸入。一個回傳垃圾而唔係回傳錯誤嘅解密器，就係一個收埋 bug 嘅解密器。

最後要記住，KAT 證明嘅係符合規格，唔係安全。佢顯示你嘅程式碼喺受測輸入上符合規格；佢冇證明你嘅密鑰管理穩健、你嘅 nonce 唯一，或者你嘅錯誤訊息唔會洩漏。呢啲需要另外審查。Test vector 係必要嘅基礎，但唔可以代替你對整個系統嘅思考。

## Key Takeaway

Known-answer tests are the only reliable way to prove a cipher implementation matches its specification, and they must be paired with negative tests for error handling.

## Related Concepts
- Known-answer tests (KATs)
- Regression testing cryptographic code

## Diagram
```mermaid
flowchart TD
    A[Implementation] --> B[Run Known Answer Test]
    B --> C[Compare Output Bytes]
    C --> D{Match Expected}
    D -->|Yes| E[Evidence Spec Correct]
    D -->|No| F[Bug Detected]
    F --> G[Fix Code]
    G --> B
    E --> H[Add Negative Tests]
    H --> I[Keep Forever]
```
