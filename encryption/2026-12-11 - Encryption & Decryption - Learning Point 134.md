---
title: "2026-12-11 - Encryption & Decryption - Learning Point 134"
tags:
  - learning
  - encryption
created: 2026-12-11
---

# The Random Oracle Model: Why Cryptographers Pretend a Hash Function Is Magic

## English

Many cryptographic schemes — signatures, key derivation, password hashing, even some encryption constructions — are proved secure by assuming that a hash function behaves like a random oracle. A random oracle is an imaginary function that, for every input you have never queried, returns a truly random output, and for every input you have queried before, returns the same answer as last time. Think of it as a magical black box with a perfect memory: ask it about 'hello' and it gives you a random-looking string; ask again and you get the identical string; ask about 'hellp' and you get something completely unrelated. It is the platonic ideal of a hash function, and it is obviously not something any real algorithm can be.

Why pretend? Because proofs need something to hold onto. If you model SHA-256 as a random oracle, you can write a clean mathematical argument: 'if an attacker could forge this signature, they would have to find a collision in a random oracle, which is impossible.' These proofs are called proofs in the random oracle model (ROM), and they are enormously useful. They catch real design flaws, they give confidence that a scheme is not trivially broken, and they let cryptographers compare constructions rigorously. The ROM is a tool for reasoning, not a claim about the physical world.

The catch is that real hash functions are not random oracles. They are deterministic algorithms built from fixed operations, and they have structure — length-extension properties, differential characteristics, algebraic relationships. A scheme proved secure in the ROM can still be broken when instantiated with a real hash, because the proof assumed a property the real function does not have. This is not a hypothetical: there have been constructions proven secure in the ROM that were later shown to be insecure with any concrete hash function. The ROM proof was correct; the model was just too generous.

This is why cryptographers distinguish between a proof in the ROM and a proof in the standard model. A standard-model proof makes weaker, more realistic assumptions — typically just that some computational problem is hard — and is therefore stronger, but such proofs are much harder to obtain and many practical schemes have none. When you see 'provably secure' in a paper, the first question to ask is: secure under what assumptions? If the answer is 'the random oracle model,' you are getting a heuristic, not a guarantee.

For a practitioner, none of this means you should distrust SHA-256 or SHA-3. It means you should understand what kind of assurance you have. The ROM is a ladder: it lets cryptographers climb to useful conclusions, but you should not confuse the ladder with the building. Real hash functions like SHA-2 and SHA-3 have survived decades of intense analysis and are trusted in practice; the ROM is simply the language in which we explain why, and the reminder that 'proved secure' always carries an invisible asterisk describing the assumptions behind it.

## 中文

許多密碼學方案——簽章、金鑰衍生、密碼雜湊，甚至某些加密構造——都是靠假設雜湊函式的行為像隨機預言機（random oracle）來證明其安全性。隨機預言機是一個想像出來的函式：對你從未查詢過的輸入，它回傳真正隨機的輸出；對你查詢過的輸入，它回傳跟上次一模一樣的答案。把它想成一個有完美記憶力的魔法黑箱：問它「hello」，它給你一串看起來隨機的字串；再問一次，得到完全相同的字串；問「hellp」，得到毫不相干的東西。它是雜湊函式的柏拉圖式理想，而它顯然不是任何真實演演算法能達成的東西。

為什麼要假裝？因為證明需要一個可以抓住的東西。如果你把 SHA-256 建模成隨機預言機，你就能寫出乾淨的數學論證：「如果攻擊者能偽造這個簽章，他們就得在隨機預言機裡找到碰撞，而那是不可能的。」這類證明稱為隨機預言機模型（random oracle model，簡稱 ROM）下的證明，用途極大。它們能抓出真正的設計缺陷、讓人對「這個方案不是輕易可破」有信心，也讓密碼學家能嚴謹地比較不同構造。ROM 是推理的工具，不是對物理世界的宣稱。

問題在於，真實的雜湊函式不是隨機預言機。它們是由固定運算構成的確定性演演算法，具有結構——長度擴充套件性質、差分特徵、代數關係。一個在 ROM 下被證明安全的方案，用真實雜湊函式實作時仍可能被攻破，因為證明假設了真實函式沒有的性質。這不是假想：歷史上確實有在 ROM 下被證明安全、後來卻被證明用任何具體雜湊函式都不安全的構造。ROM 證明本身沒錯，錯的是模型太寬容。

這就是為何密碼學家要區分 ROM 下的證明與標準模型（standard model）下的證明。標準模型的證明做出更弱、更貼近現實的假設——通常只是「某個計算問題很難」——因此更強，但這類證明難得多，許多實務方案根本沒有。當你在論文裡看到「可證明安全」，第一個該問的問題是：在什麼假設下安全？如果答案是「隨機預言機模型」，你拿到的是一個啟發式論證，不是保證。

對實作者而言，這一切並不代表你該不信任 SHA-256 或 SHA-3。它代表你該理解自己擁有的是哪一種保證。ROM 是一把梯子：它讓密碼學家爬到有用的結論，但你不該把梯子誤當成建築物。像 SHA-2 與 SHA-3 這樣的真實雜湊函式已歷經數十年密集分析，實務上值得信賴；ROM 只是我們用來解釋「為什麼」的語言，同時也提醒我們：「已證明安全」背後永遠藏著一個看不見的星號，說明它依賴的假設。

## Key Takeaway

A proof in the random oracle model is a powerful heuristic, not a guarantee — always ask what assumptions a 'provably secure' claim actually rests on.

## Related Concepts
- Random oracle model
- Standard model proofs

## Diagram
```mermaid
flowchart TD
    A[Scheme Security Goal] --> B[Model Hash as Random Oracle]
    B --> C[Attacker Queries Oracle]
    C --> D[New Input Gets Random Output]
    C --> E[Repeated Input Gets Same Output]
    D --> F[Collision or Forgery Must Break Randomness]
    E --> F
    F --> G[Proof of Security in ROM]
    G --> H[Instantiate With Real Hash]
    H --> I[Structure May Break Proof Assumptions]
```
