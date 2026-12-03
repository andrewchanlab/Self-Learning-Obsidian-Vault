---
title: "2026-11-29 - Encryption & Decryption - Learning Point 104"
tags:
  - learning
  - encryption
created: 2026-11-29
---

# Crypto Debt: How Weak Encryption Accumulates and Why It Is Hard to Repay

## English

Technical debt is the familiar idea that a quick shortcut today makes future changes harder. Cryptographic debt is a special, nastier species of it, because the shortcut is often invisible and the interest is paid in security rather than in maintainability. A team that stores a password with a fast hash instead of a proper password-hashing function, or that hardcodes a key in a config file 'for now', is borrowing against the future. Unlike ordinary debt, cryptographic debt does not slow you down or produce bugs you can feel — it just sits there, silently weakening the system, until the day an attacker collects.

The reason crypto debt is so hard to repay is that it tends to be baked into data formats and stored artifacts. If you encrypted a million records with a scheme that turns out to be flawed — a homemade mode, a reused nonce, a key that has since leaked — you cannot simply fix the code. The old ciphertext still exists, encrypted under the old scheme, and any fix must handle both old and new data. This is why the ability to version ciphertexts (embedding an algorithm identifier and parameters alongside the ciphertext) is so valuable: it is the equivalent of keeping the old loan documents so you can refinance. Systems that did not plan for this face a painful migration: decrypt everything, re-encrypt everything, coordinate across services, and hope nothing is missed.

There is also a human dimension. Crypto debt often goes unrecorded because it does not manifest as a bug. Nobody files a ticket saying 'our nonce generation is subtly wrong' if the system appears to work. The debt is invisible until either an audit, a security review, or a breach surfaces it. By then the code may have been copied into a dozen other services, each carrying the same flaw. Debt propagates through copy-paste far more easily than it propagates through careful design.

The practical response is to treat cryptographic decisions as architectural decisions with long lifetimes, not as implementation details to be settled quickly. When you choose a scheme, ask: if this turns out to be wrong in three years, how hard is it to migrate? Can I tell which records use which scheme? Can I re-encrypt incrementally without downtime? Is the key separable from the data? These questions cost little to answer up front and save enormous pain later. The best time to design for migration is before you need it — because by the time you need it, you are usually already in the middle of an incident. Paying down crypto debt is rarely glamorous, but it is the difference between a system that can evolve and one that has to be replaced.

## 中文

技術債是大家熟悉的概念：今天走的一條捷徑，會令將來的改動更難。密碼學債務是它一個特別討厭的變種，因為那條捷徑往往隱形，而利息是以安全性、而非可維護性來支付的。一個團隊用快速雜湊而非恰當的密碼雜湊函數來儲存密碼，或者「暫時」把金鑰寫死在設定檔裡，就是在向未來借貸。與普通債務不同，密碼學債務不會拖慢你，也不會產生你感受得到的錯誤——它只是靜靜地待在那裡，悄悄削弱系統，直到攻擊者來收款的那一天。

密碼學債務之所以如此難以償還，是因為它往往被烙進資料格式和已儲存的產物之中。如果你用一套後來發現有缺陷的方案（自製的模式、重用的 nonce、一條後來洩漏了的金鑰）加密了一百萬筆記錄，你不可能單單修好程式碼就算數。舊的密文仍然存在，是用舊方案加密的，任何修復都必須同時處理舊資料和新資料。這就是為何「為密文加上版本」（把演算法識別碼和參數與密文一併嵌入）如此有價值：它等同於保留舊的貸款文件，讓你可以再融資。沒有為此規劃的系統，就要面對痛苦的遷移：解密全部、重新加密全部、跨服務協調，然後祈禱沒有遺漏。

還有一個人的層面。密碼學債務往往因為不會以錯誤的形式顯現，而沒有被記錄下來。如果系統表面上運作正常，沒有人會開一張工單說「我們的 nonce 產生方式有微妙的錯誤」。這筆債務一直隱形，直到審計、安全審查或一次外洩把它揭露出來。到那時，這段程式碼可能已經被複製到另外十幾個服務裡，每一個都帶著同一個缺陷。債務透過複製貼上傳播，遠比透過謹慎設計傳播容易得多。

實際的應對方式，是把密碼學決策當成壽命很長的架構決策，而不是可以快速敲定的實作細節。當你選擇一套方案時，要問：如果三年後發現它是錯的，遷移有多難？我能不能分辨哪些記錄用了哪套方案？我能不能在不中斷服務的情況下逐步重新加密？金鑰能不能與資料分離？這些問題事先回答代價很小，日後卻能省下巨大的痛苦。為遷移做設計的最佳時機，是在你需要它之前——因為當你需要它的時候，你通常已經身處一場事故之中。償還密碼學債務很少是光鮮的事，但它決定了系統是能夠演進，還是必須被替換。

## Key Takeaway

Cryptographic debt hides in data formats and stored ciphertexts, so the cheapest time to design for migration and re-encryption is before you discover the flaw.

## Related Concepts
- Ciphertext Versioning
- Cryptographic Agility

## Diagram
```mermaid
flowchart TD
    A[Quick Crypto Shortcut] --> B[Invisible Weakness]
    B --> C[Stored Artifacts]
    C --> D[Hard To Repay]
    B --> E[No Bug Reported]
    E --> F[Debt Unrecorded]
    F --> G[Code Copied]
    G --> H[Flaw Spreads]
    D --> H
```
