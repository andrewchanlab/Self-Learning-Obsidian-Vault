---
title: "2026-12-05 - Encryption & Decryption - Learning Point 118"
tags:
  - learning
  - encryption
created: 2026-12-05
---

# Format-Preserving Encryption: Encrypting Data That Must Still Look Like Data

## English

Sometimes you cannot change the shape of the data. A credit card number must remain 16 digits so the payment switch downstream can route it. A Social Security number must stay nine digits. A database column typed as CHAR(11) cannot accept a 48-byte ciphertext blob without a schema migration that may take months and touch dozens of systems. Standard encryption does not help here, because AES output is a uniformly random-looking bit string of a different length. Format-preserving encryption (FPE) solves this by encrypting values within their original alphabet and length: a 16-digit number encrypts to a different 16-digit number, a 9-digit to a 9-digit, a valid date to a valid date.

The dominant construction is a mode called FF1, standardised in NIST SP 800-38G, which builds a pseudorandom permutation over an arbitrary finite domain using a Feistel network driven by AES. The idea is to split the input into two halves, repeatedly apply a round function keyed by AES, and recombine, so that the overall map is a permutation of the domain — every input has exactly one output, and every output is reachable from exactly one input. This bijectivity is essential: if two different card numbers encrypted to the same ciphertext, decryption would be ambiguous.

FPE is genuinely useful in regulated environments where the ciphertext must flow through legacy systems that validate format. But it comes with sharp warnings. First, the domain of a 9-digit number is only 10^9 possibilities, which is far too small to resist a determined attacker with a dictionary. FPE is a privacy tool for reducing exposure in downstream systems, not a substitute for strong encryption of the underlying data. Second, tweaks — FPE's equivalent of a nonce — must be managed carefully; if you reuse tweaks across rows, identical plaintexts encrypt identically, reintroducing the deterministic-encryption problem.

A common mistake is to think FPE lets you keep the same database indexes and queries. It does not: the ciphertext of a 16-digit number is still a 16-digit number, but it is a different one, so range queries, prefix searches, and equality lookups on the encrypted value behave unpredictably unless you design specifically for them. FPE is often paired with tokenisation (replacing the value with a surrogate) or with a separate index built over a deterministic transform, and choosing between these is a system-design decision, not a cryptographic one.

For a student, FPE is a good reminder that cryptography is often constrained by the shape of the systems around it. The mathematically clean answer — encrypt to a blob and change the schema — is correct but sometimes impossible in the timeframe available. FPE is the engineering compromise: it preserves the interface at the cost of a smaller security margin. Knowing when that trade is acceptable is exactly the kind of judgement the field rewards.

## 中文

有時候你不能改變資料的形狀。信用卡號必須保持 16 位數字，下游的支付交換機才能路由。社會安全號碼必須保持九位數字。一個宣告為 CHAR(11) 的資料庫欄位，無法在不進行可能耗時數月、牽動數十個系統的結構遷移下，接受 48 位元組的密文區塊。標準加密在這裡幫不上忙，因為 AES 的輸出是一串看起來均勻隨機、長度不同的位元字串。格式保留加密（format-preserving encryption，FPE）的解法，是在原本的字母表與長度之內加密：16 位數字加密成另一個 16 位數字，9 位加密成 9 位，合法日期加密成合法日期。

主流構造是一種稱為 FF1 的模式，標準化於 NIST SP 800-38G，它用 AES 驅動的 Feistel 網路，在任意有限定義域上構造偽隨機置換。作法是將輸入拆成兩半，反覆套用以 AES 為金鑰的輪函式，再合併，使整體對映成為定義域上的一個置換——每個輸入恰好對應一個輸出，每個輸出也恰好由一個輸入得來。這種雙射性是必要的：若兩個不同的卡號加密成同一個密文，解密就會有歧義。

FPE 在受監管環境中確實有用，因為密文必須流經會驗證格式的舊系統。但它伴隨嚴厲警告。第一，9 位數字的定義域只有 10^9 種可能，遠不足以抵擋有心的字典攻擊者。FPE 是降低下游系統曝露的隱私工具，不是底層資料強加密的替代品。第二，tweak（FPE 相當於 nonce 的東西）必須小心管理；若跨列重複使用 tweak，相同的明文會加密成相同的密文，重新引入確定性加密的問題。

常見的誤解是以為 FPE 讓你保留相同的資料庫索引與查詢。事實不然：16 位數字的密文仍是 16 位數字，但已是另一個數字，所以對加密值做範圍查詢、字首搜尋、等值查詢，行為會變得難以預測，除非你專門為此設計。FPE 常與程式碼化（tokenisation，用代理值取代原值）搭配，或在確定性轉換上另建索引；在這些之間取捨是系統設計決策，不是密碼學決策。

對學生而言，FPE 是個好提醒：密碼學往往受制於周遭系統的形狀。數學上乾淨的答案——加密成一個區塊並改結構——正確但有時在可用時間內做不到。FPE 是工程折衷：保住介面，代價是較小的安全邊際。判斷這種取捨何時可接受，正是這個領域所獎勵的判斷力。

## Key Takeaway

Format-preserving encryption keeps data in its original alphabet and length so legacy systems keep working, at the cost of a much smaller security domain.

## Related Concepts
- Feistel networks
- Tokenisation

## Diagram
```mermaid
flowchart TD
    A[Plaintext Fixed Format] --> B[Split Into Two Halves]
    B --> C[Apply AES Round Function]
    C --> D[Recombine Halves]
    D --> E{More Rounds}
    E -->|Yes| B
    E -->|No| F[Output Same Format Ciphertext]
    F --> G[Decrypt With Reverse Rounds]
    G --> H[Recover Original Plaintext]
```
