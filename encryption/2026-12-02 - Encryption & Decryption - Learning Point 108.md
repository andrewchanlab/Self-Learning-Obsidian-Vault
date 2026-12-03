---
title: "2026-12-02 - Encryption & Decryption - Learning Point 108"
tags:
  - learning
  - encryption
created: 2026-12-02
---

# The Key Schedule Is Where the Algorithm Lives or Dies

## English

A block cipher like AES takes a fixed-size key (say 128 bits) and must produce enough key material to drive every round of encryption — AES-128 uses 10 rounds, AES-256 uses 14. The key schedule is the deterministic procedure that expands the original key into one round key per round. It is not an afterthought: it is a designed component with its own security requirements, and it is where some of the most instructive failures in cipher history occurred.

Consider why round keys must not be trivially related. If round key 2 were just round key 1 with one bit flipped, an attacker who recovered any single round key could infer the others, and the cipher would collapse to roughly the strength of one round. Good key schedules use nonlinear operations (AES's SubWord, which applies the S-box to bytes of the key) and round constants (the Rcon values, which differ per round) so that round keys look unrelated to each other and to the master key. The round constants also break symmetry: without them, a key made of all identical bytes could produce round keys with exploitable structure.

AES's own key schedule has a subtle property: it is invertible. Given any round key, you can run the schedule backwards to recover the master key. This is normally harmless, but it means that if an attacker ever obtains a round key — for instance through a side-channel leak that exposes intermediate state — the master key follows. Some ciphers deliberately use non-invertible schedules to limit this damage.

History offers a cautionary tale. The block cipher IDEA derives its round keys by repeatedly rotating the master key left by 25 bits. Researchers later found weak-key classes — specific master keys whose round keys collide or fall into predictable patterns — precisely because the schedule was so simple. The lesson: the key schedule is part of the attack surface, and a cipher's security proof or design rationale must account for it explicitly.

When you read a cipher specification, do not skim the key schedule section. Ask: is it nonlinear? Does it use round constants? Is it invertible, and does that matter for my threat model? Does it produce independent-looking round keys for every round? These questions distinguish an engineer who understands the cipher from one who merely calls a library.

## 中文

區塊加密法（block cipher）例如 AES，接收固定長度的密鑰（例如 128 位元），卻必須產生足夠的密鑰材料去驅動每一輪加密——AES-128 用 10 輪，AES-256 用 14 輪。密鑰排程（key schedule）就是把原始密鑰擴展成每輪一把輪密鑰的確定性程序。它絕非事後補丁：它是一個有自身安全需求的設計元件，也是加密法歷史上一些最具啟發性的失敗所在。

想想為何輪密鑰之間不能有平凡的關聯。若第二把輪密鑰只是第一把翻轉一個位元，那麼攻擊者只要恢復任何一把輪密鑰，就能推斷其餘所有輪密鑰，整個加密法就塌縮到大約一輪的強度。良好的密鑰排程會使用非線性運算（AES 的 SubWord，對密鑰的位元組套用 S-box）以及輪常數（Rcon 值，每輪不同），使輪密鑰彼此看起來毫無關聯，也與主密鑰無關。輪常數同時打破對稱性：沒有它們，一個全部位元組相同的密鑰可能產生具有可利用結構的輪密鑰。

AES 自身的密鑰排程有個微妙的性質：它是可逆的。給定任何一把輪密鑰，你可以反向執行排程而還原主密鑰。這通常無害，但意味著一旦攻擊者取得某把輪密鑰——例如透過洩漏中間狀態的旁通道——主密鑰就隨之曝光。有些加密法刻意使用不可逆的排程來限制這種損害。

歷史提供了警示。區塊加密法 IDEA 以反覆將主密鑰左旋 25 位元來推導輪密鑰。研究者後來發現了弱密鑰類別——某些特定主密鑰的輪密鑰會碰撞或落入可預測的模式——正因為排程太過簡單。教訓是：密鑰排程是攻擊面的一部分，加密法的安全論證或設計理由必須明確地把它納入考量。

當你閱讀加密法規格時，不要略過密鑰排程那一節。要問：它是非線性的嗎？它使用輪常數嗎？它可逆嗎，而這對我的威脅模型有影響嗎？它是否為每一輪產生看似獨立的輪密鑰？這些問題能區分真正理解該加密法的工程師，與只是呼叫函式庫的人。

## Key Takeaway

The key schedule is a designed, attack-relevant component of a cipher, not a formality — always read it as carefully as the round function.

## Related Concepts
- The Key Schedule: How One Short Key Becomes Many Round Keys
- AES in Practice: The Substitution-Permutation Network and Why the S-Box Matters

## Diagram
```mermaid
flowchart TD
    A[Master Key 128 bits] --> B[Key Schedule]
    B --> C[Round Key 1]
    B --> D[Round Key 2]
    B --> E[Round Key N]
    C --> F[Nonlinear SubWord]
    D --> G[Round Constants Rcon]
    E --> H[Invertible Backwards]
    H --> I[Master Key Recovered]
```
