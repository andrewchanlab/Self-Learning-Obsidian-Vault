---
title: "2026-11-21 - Encryption & Decryption - Learning Point 77"
tags:
  - learning
  - encryption
created: 2026-11-21
---

# Why You Cannot Test Your Way to Cryptographic Safety

## English

A programmer's instinct when something is wrong is to write a test. If the test passes, the code is correct. Cryptography breaks this instinct in a fundamental way: there is no test you can write that says 'this encryption is secure'. You can test that decrypt(encrypt(m)) == m, but that only proves the code is not obviously broken — it proves nothing about whether an attacker can recover m without the key. A cipher that returns the plaintext in the clear would also pass that test.

This is why cryptographic code is judged by different standards than ordinary code. Ordinary code has a specification you can check against: given input X, output Y. Cryptographic code has a specification you cannot check: 'no efficient adversary can distinguish the output from random'. You cannot run that as a unit test, because the adversary is hypothetical. What you can do is either (a) use an implementation that has been formally analysed or extensively attacked by experts, or (b) prove a reduction — show that breaking your construction implies solving a problem believed to be hard.

This has a very practical consequence for how you should behave as an engineer: never write your own cipher, and be deeply suspicious of anyone who rolls their own crypto 'for performance' or 'because the library was awkward'. The library was awkward because the library author knew about the ten ways the naive version leaks. Your clever reimplementation almost certainly reintroduces several of them, and your tests will not catch any of them, because the tests check the thing you were thinking about, not the thing you were not.

A useful analogy is a bridge. You can test that a bridge holds a certain weight by driving trucks over it, and you can also prove that it holds by calculating the stresses in each beam. Testing alone is not enough for a bridge, because the failure mode is catastrophic and rare — you cannot test every possible load and wind condition. Cryptography is the same: the failure mode is 'someone reads your data', and the failure is silent. A broken cipher produces perfectly plausible-looking ciphertext.

So how do you gain confidence? You rely on the accumulated weight of public analysis. AES is trusted because for over two decades, thousands of cryptanalysts have tried to break it and failed. That is not proof — but it is a much stronger form of evidence than any test suite you could write. The correct posture is humility: treat cryptographic primitives as black boxes you do not understand, use them exactly as documented, and let the community's scrutiny stand in for the test you cannot write.

## 中文

程式設計師遇到問題的本能反應，就是寫一個測試。測試透過了，程式碼就是正確的。密碼學從根本上打破了這個本能：你寫不出任何一個測試，可以宣告「這個加密是安全的」。你可以測試 decrypt(encrypt(m)) == m，但這只證明程式碼沒有明顯壞掉 —— 它完全沒有證明攻擊者在沒有金鑰的情況下能否還原 m。一個直接把明文原封不動吐出來的密碼，也一樣會透過這個測試。

這就是為何密碼學程式碼要用與普通程式碼不同的標準來評判。普通程式碼有一個可以對照的規格：給定輸入 X，輸出 Y。密碼學程式碼有一個你無法對照的規格：「沒有任何有效率的對手，能把輸出與隨機區分開來」。你無法把它當成單元測試來跑，因為那個對手是假想的。你能做的，要麼是（甲）使用一個已被形式化分析、或被專家廣泛攻擊過的實作，要麼是（乙）證明一個歸約 —— 證明破解你的構造，等同於解決一個公認困難的問題。

這對工程師的行為有非常實際的後果：永遠不要自己寫密碼，並且要對任何「為了效能」或「因為那個函式庫太難用」而自己造密碼的人高度懷疑。那個函式庫之所以難用，是因為函式庫作者知道天真版本會洩漏的十種方式。你那個聰明的重新實作，幾乎肯定會重新引入其中好幾種，而你的測試一個都抓不到，因為測試檢查的是你有想過的東西，而不是你沒想到的東西。

一個有用的類比是橋樑。你可以用卡車壓過去，測試橋能承受某個重量；你也可以透過計算每根樑的應力，去證明它能承受。單靠測試對橋樑來說並不足夠，因為失效模式是災難性而且罕見的 —— 你無法測試每一種可能的負載和風況。密碼學也一樣：失效模式是「有人讀到你的資料」，而且失效是無聲的。一個壞掉的密碼，產生的密文看起來完全合理。

那麼你如何建立信心？你依靠公開分析的累積重量。AES 之所以被信任，是因為二十多年來，成千上萬的密碼分析者嘗試破解它而失敗。那不是證明 —— 但那是一種比你寫得出的任何測試套件都強得多的證據。正確的姿態是謙卑：把密碼學原語當成你不瞭解的黑色盒子，完全按照檔案使用它們，並讓社群的審視，去代替那個你寫不出來的測試。

## Key Takeaway

No test can prove encryption is secure — rely on public cryptanalysis and use primitives exactly as documented rather than trusting your own test suite.

## Related Concepts
- Cryptographic Proofs and Reductions
- Why You Cannot Tell Good Encryption from Bad by Looking

## Diagram
```mermaid
flowchart TD
    A[Something feels wrong] --> B[Write a test]
    B --> C[Test passes]
    C --> D[Assume code is secure]
    D --> E[Hidden flaw remains]
    E --> F[Attacker recovers plaintext]
    G[Use vetted library] --> H[Experts analysed it]
    H --> E
```
