---
title: "2026-11-22 - Encryption & Decryption - Learning Point 80"
tags:
  - learning
  - encryption
created: 2026-11-22
---

# Why You Should Not Roll Your Own Crypto — And What That Actually Means

## English

'Don't roll your own crypto' is one of the most repeated pieces of advice in the field, and also one of the most misunderstood. It does not mean you are forbidden from using cryptography. It means you should not invent new cryptographic primitives (the low-level building blocks like ciphers and hash functions) or new modes of operation, because the bar for getting them right is extraordinarily high and the failure modes are silent. A cipher that looks correct, passes some tests, and produces output that looks random can still be catastrophically broken in a way that only a trained cryptanalyst would notice.

Why is it so hard? Because a cipher must resist an adversary who is actively trying to break it, with unlimited time to study it, using attacks the designer may never have imagined. Differential cryptanalysis, linear cryptanalysis, algebraic attacks, related-key attacks, slide attacks — these are entire research fields, and each one has to be ruled out. When a new cipher is proposed, the cryptographic community spends years trying to break it before trusting it. AES went through this; so did ChaCha20. A design that has not survived that process has no real security guarantee, no matter how clever it looks.

Even when the primitive is sound, the way you use it can be wrong. You might choose a mode of operation that is not authenticated, so an attacker can flip bits in the ciphertext and change the plaintext predictably. You might reuse a nonce. You might compare authentication tags in a way that leaks timing information. You might derive keys from passwords without a proper key derivation function. You might handle padding incorrectly. Each of these is a real vulnerability that has broken real systems, and none of them requires breaking the underlying cipher.

The right approach is to use well-established, high-level constructions. Instead of assembling AES and HMAC and a nonce generator yourself, use a library that exposes an authenticated encryption API like AES-GCM or ChaCha20-Poly1305, with the nonce management handled for you. Instead of implementing key exchange, use a vetted TLS library. Instead of writing your own password hashing scheme, use Argon2id. The goal is not to avoid cryptography — it is to stand on the shoulders of systems that have been attacked by experts for years and survived.

There is a subtle trap here too: 'don't roll your own' does not mean 'trust every library blindly'. Libraries have bugs, get abandoned, or ship insecure defaults. You still need to understand what the library promises, what it does not, and whether your usage matches its assumptions. The advice is really about respecting the depth of the field: use the tools the experts have built and tested, and understand them well enough to use them correctly. That is a very different thing from reinventing them.

## 中文

「不要自己造密碼學」是這個領域最常被重複的建議之一，也是最常被誤解的建議之一。它不是說你不能使用密碼學；它是說你不應該自己發明新的密碼原語（primitive，也就是密碼、雜湊函式這類低階積木），或新的運作模式，因為要把它們做對的門檻高得離譜，而失敗模式又是無聲的。一個看起來正確、透過一些測試、輸出看起來隨機的密碼，仍然可能以一種只有受過訓練的密碼分析師才看得出來的方式，災難性地被破解。

為什麼這麼難？因為密碼必須抵抗一個正在積極嘗試破解它、有無限時間研究它、使用設計者可能從未想過的攻擊的對手。差分密碼分析、線性密碼分析、代數攻擊、相關金鑰攻擊、滑動攻擊——這些都是整片研究領域，每一種都必須被排除。當一個新密碼被提出時，密碼學社群會花好幾年試圖破解它，然後才願意信任它。AES 經歷過這個過程；ChaCha20 也是。一個沒有透過這個過程的設計，無論看起來多聰明，都沒有真正的安全保證。

即使原語本身健全，你使用它的方式也可能是錯的。你可能選了一個沒有認證的運作模式，讓攻擊者可以翻轉密文中的位元，可預測地改變明文。你可能重複使用了 nonce。你可能用會洩漏計時資訊的方式比對認證標籤。你可能沒有用適當的金鑰衍生函式，就從密碼衍生金鑰。你可能把填充處理錯了。每一個都是真實的漏洞，都破解過真實的系統，而且沒有一個需要破解底層的密碼。

正確的做法是使用成熟的高階建構。與其自己把 AES、HMAC 和 nonce 產生器拼起來，不如用一個直接提供 AES-GCM 或 ChaCha20-Poly1305 這類認證加密 API、並幫你處理好 nonce 管理的函式庫。與其自己實作金鑰交換，不如用受過檢驗的 TLS 函式庫。與其自己寫密碼雜湊方案，不如用 Argon2id。目標不是避開密碼學，而是站在那些被專家攻擊了好幾年還活下來的系統的肩膀上。

這裡還有一個微妙的陷阱：「不要自己造」不代表「盲目信任每個函式庫」。函式庫有 bug、會被棄置、會出貨不安全的預設值。你仍然需要了解這個函式庫承諾什麼、不承諾什麼，以及你的用法是否符合它的假設。這個建議真正講的是尊重這個領域的深度：使用專家打造並測試過的工具，並且瞭解得夠清楚，才能正確使用它們。這跟重新發明它們，是完全不同的事。

## Key Takeaway

Don't invent new primitives or modes — use vetted high-level constructions like AES-GCM or ChaCha20-Poly1305, and understand their assumptions well enough to use them correctly.

## Related Concepts
- Authenticated Encryption
- Kerckhoffs's Principle

## Diagram
```mermaid
flowchart TD
    A[Developer needs crypto] --> B[Choose approach]
    B --> C[Invent new primitive]
    B --> D[Invent new mode]
    B --> E[Use vetted standard]
    C --> F[Silent weakness likely]
    D --> F
    E --> G[Years of public analysis]
    G --> H[Trusted security]
    F --> I[Catastrophic break]
```
