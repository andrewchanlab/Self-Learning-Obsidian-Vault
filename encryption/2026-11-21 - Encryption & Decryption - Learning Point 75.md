---
title: "2026-11-21 - Encryption & Decryption - Learning Point 75"
tags:
  - learning
  - encryption
created: 2026-11-21
---

# The Key Is the Cipher: Why the Secret Must Be the Only Secret

## English

Every encryption scheme you will ever use reduces to a single assumption: the attacker knows the algorithm completely, knows the ciphertext, and knows the plaintext format, but does not know the key. This is the operational meaning of Kerckhoffs's Principle, and it has a very concrete consequence — the security of the whole system is exactly the difficulty of recovering the key, nothing more. If your key is 'hunter2' and your cipher is AES-256, the attacker does not attack AES; they attack 'hunter2'.

Think of a lock on a door. A good lock is not good because the thief cannot see how it works — locks are mass-produced, anyone can buy one and take it apart. A good lock is good because without the right physical key, the tumblers will not line up. Cryptography works the same way: the algorithm is the lock mechanism, publicly documented and stress-tested by thousands of researchers, and the key is the only piece of information that must stay secret.

This is why cryptographers are so hostile to 'secret algorithms'. If your security depends on nobody knowing how your cipher works, then the day one person reverse-engineers it — or leaks it, or leaves a job — your entire protection evaporates. Worse, you never got the free security audit that comes from public scrutiny. A secret algorithm is a lock whose design nobody has ever tried to pick, which is exactly the lock you should trust least.

The practical corollary is that all your engineering effort should go into key management, not into picking unusual algorithms. Generating keys with a proper CSPRNG (cryptographically secure pseudo-random number generator), storing them where an attacker cannot read them, rotating them before they are exposed, and destroying them when they are no longer needed — these are the hard problems. AES-256 versus ChaCha20 is a rounding error in comparison.

A useful mental test: imagine your source code, your protocol documentation, and your ciphertext are all published on a billboard. If the system is still safe, you have built it correctly. If publishing the code would break it, you have not built cryptography — you have built obscurity, and obscurity has a shelf life measured in months.

## 中文

你日後用到的每一種加密方案，歸根究柢都依賴同一個假設：攻擊者完全知道演演算法、知道密文、也知道明文的格式，但就是不知道金鑰。這就是 Kerckhoffs 原則在實務上的意思，而它有一個非常具體的後果 —— 整個系統的安全性，就等於還原金鑰的難度，僅此而已。如果你的金鑰是「hunter2」，而你的密碼演演算法是 AES-256，攻擊者根本不會去攻擊 AES，他們會去攻擊「hunter2」。

想像一道門上的鎖。一把好鎖之所以好，不是因為小偷看不到它的結構 —— 鎖是大量生產的，任何人都可以買一把回家拆開研究。好鎖之所以好，是因為沒有正確的實體鑰匙，鎖內的彈子就對不齊。密碼學也是同一個道理：演演算法就是鎖的機械結構，公開記錄、被成千上萬的研究者反覆測試；金鑰則是唯一必須保密的資訊。

這就是為何密碼學家如此反對「秘密演演算法」。如果你的安全依賴於沒有人知道你的密碼怎麼運作，那麼只要有一個人逆向工程成功 —— 或者洩漏了、或者離職了 —— 你所有的保護就瞬間化為烏有。更糟的是，你從來沒有得到過公開審視所帶來的免費安全審計。秘密演演算法就像一把從來沒有人嘗試撬過的鎖，而這正正就是最不應該信任的鎖。

實務上的推論是：你所有的工程心力都應該放在金鑰管理上，而不是放在挑選冷門演演算法上。用正確的 CSPRNG（密碼學安全偽隨機數產生器）產生金鑰、把金鑰存放在攻擊者讀不到的地方、在洩漏之前輪換金鑰、不再需要時銷毀金鑰 —— 這些才是真正的難題。相比之下，AES-256 對比 ChaCha20 的選擇只是捨入誤差。

一個有用的心理測試：想像你的原始碼、你的協定檔案、以及你的密文，全部都被貼在告示板上公開。如果系統依然安全，你就建對了。如果公開程式碼就會令系統崩潰，那你建的不是密碼學，而是隱蔽性 —— 而隱蔽性的保鮮期，是以月計的。

## Key Takeaway

All security lives in the key, so spend your effort on generating, storing, rotating, and destroying keys — not on hiding your algorithm.

## Related Concepts
- Kerckhoffs's Principle
- Key Management Lifecycle

## Diagram
```mermaid
flowchart TD
    A[Attacker knows algorithm] --> B[Attacker knows ciphertext]
    B --> C[Attacker knows plaintext format]
    C --> D[Attacker does not know key]
    D --> E[Attack targets key not cipher]
    E --> F[Key strength decides security]
    F --> G[Use CSPRNG for keys]
    G --> H[Store rotate destroy keys]
```
