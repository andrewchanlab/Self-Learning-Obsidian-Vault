---
title: "2026-11-28 - Encryption & Decryption - Learning Point 99"
tags:
  - learning
  - encryption
created: 2026-11-28
---

# The Lifecycle of a Secret: How a Key Travels From Randomness to Oblivion

## English

A key is not a static thing that exists forever; it is born, used, and eventually destroyed, and every phase of that lifecycle has its own failure modes. The lifecycle begins with generation, where a key must come from a cryptographically secure random number generator (CSPRNG) — a source of randomness designed so that no attacker can predict its output even knowing everything else about the system. A key generated from a weak source, like a timestamp or a poorly seeded pseudo-random generator, can be brute-forced even if the algorithm using it is perfect.

Next comes distribution: the key must reach every party that needs it without ever crossing a channel that an attacker can observe. This is the hardest phase in practice, because it usually relies on a human or organizational process rather than pure mathematics. A key can be perfectly strong and still be compromised because someone emailed it, pasted it into a chat, or stored it in a configuration file committed to source control.

During its usable life, a key sits in memory, gets loaded into a process, and is used to encrypt or decrypt data. Every one of those moments is a chance for leakage — through swap files, core dumps, crash reports, logging statements, or a debugger attached to a running process. Good key custody practices try to minimize the number of places a key exists and the length of time it stays there. Some systems keep keys inside hardware security modules (HSMs) precisely so the raw bytes never enter general-purpose memory at all.

Rotation is the practice of replacing a key periodically or after a suspected compromise, re-encrypting data with the new key while retiring the old one. Rotation limits the damage of an undetected leak: if a key is compromised but rotates every 24 hours, the attacker only gets 24 hours of plaintext, not years. But rotation is not free — it requires re-encryption, coordination across systems, and careful handling of data still encrypted under the old key.

Finally, destruction: when a key is no longer needed, it should be securely erased so that an attacker who later gains access to the storage medium cannot recover it. This is harder than it sounds because memory can be cached, copied by the operating system, or left in freed pages. The full lifecycle view matters because a system's real security is only as strong as its weakest phase, and in practice the weakest phase is almost never the math.

## 中文

密鑰不是一個永遠存在的靜態物件；它有誕生、使用，最終被銷毀的過程，而生命週期的每一個階段都有各自的失效模式。生命週期由生成開始，密鑰必須來自密碼學安全的隨機數生成器（CSPRNG）——一種設計成即使攻擊者知道系統其他一切資訊，也無法預測其輸出的隨機來源。若密鑰來自弱隨機源，例如時間戳或種子不良的偽隨機生成器，即使使用它的演算法完美無瑕，也可能被暴力破解。

接著是分發：密鑰必須送到每一個需要它的參與者手上，而且全程不能經過攻擊者可觀察的通道。這是實務上最難的階段，因為它通常依賴人為或組織流程，而非純數學。一把密鑰可以強度完美，卻因為有人用電郵寄出、貼進聊天室，或存進提交到原始碼控制系統的設定檔而洩漏。

在可用壽命期間，密鑰會存在於記憶體中、被載入行程，並用來加解密資料。每一個這樣的時刻都是洩漏的機會——透過置換檔、核心傾印、當機報告、日誌陳述，或附加到執行中行程的除錯器。良好的密鑰保管實務會盡量減少密鑰存在的位置數量，以及停留的時間長度。有些系統把密鑰保存在硬體安全模組（HSM）內，正是為了讓原始位元組永遠不進入一般用途記憶體。

輪換是定期或在懷疑洩漏後替換密鑰的實務，用新密鑰重新加密資料，同時讓舊密鑰退役。輪換可限制未被偵測到的洩漏所造成的損害：若一把密鑰被洩漏但每 24 小時輪換一次，攻擊者只拿到 24 小時的明文，而非數年。但輪換不是免費的——它需要重新加密、跨系統協調，以及小心處理仍以舊密鑰加密的資料。

最後是銷毀：當密鑰不再需要時，應安全抹除，使日後取得儲存媒體的攻擊者無法復原它。這比聽起來更難，因為記憶體可能被快取、被作業系統複製，或遺留在已釋放的頁面中。完整生命週期的視角很重要，因為一個系統的真正安全性只等於它最弱階段的強度，而實務上最弱的階段幾乎從來不是數學。

## Key Takeaway

A key's real security is only as strong as the weakest phase of its lifecycle — generation, distribution, use, rotation, or destruction — and that weakest phase is rarely the math.

## Related Concepts
- Cryptographically secure random number generation
- Key rotation and retirement

## Diagram
```mermaid
flowchart TD
    A[Generation CSPRNG] --> B[Distribution Secure Channel]
    B --> C[Usable Life In Memory]
    C --> D[Rotation Replace Key]
    D --> E[Retirement Old Key]
    E --> F[Destruction Oblivion]
    A --> G[Weak Randomness Risk]
    B --> H[Human Leak Risk]
    C --> I[Memory Leak Risk]
```
