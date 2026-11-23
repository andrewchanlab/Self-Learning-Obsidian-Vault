---
title: "2026-11-22 - Encryption & Decryption - Learning Point 79"
tags:
  - learning
  - encryption
created: 2026-11-22
---

# Key Compromise: What Happens After the Secret Leaks

## English

Most discussions of encryption focus on preventing the key from leaking. But security engineering has to assume that, eventually, some key will leak — through a stolen laptop, a misconfigured backup, an insider, a bug in a logging system that captured a secret, or a subpoena. The interesting question is not 'can the key leak?' but 'what happens to everything that key ever protected once it does?' This is sometimes called the blast radius of a key, and thinking in those terms changes how you design systems.

Imagine a single symmetric key used to encrypt every message your application has ever sent, going back five years. If that one key leaks, every message ever sent becomes readable at once. Now imagine instead that each message is encrypted with its own short-lived key, and that per-message key is itself encrypted under a long-term key, which is rotated regularly. If the long-term key leaks today, the attacker can read messages from the current period, but the older per-message keys were already destroyed after use. The blast radius is small. This is the idea behind forward secrecy, and the same logic applies to data at rest through envelope encryption and key rotation.

A related concept is key separation. One key should do one job. If the same key is used both to encrypt data and to compute a MAC (message authentication code), an attacker who can get one of those operations to misbehave may be able to attack the other. Using separate keys for separate purposes — encryption, authentication, key wrapping, backup — means that a compromise in one area does not automatically spread to the others. This is why serious key management systems issue distinct keys per purpose and per tenant, not one master key for everything.

There is also the question of what 'compromise' even means. A key can be exposed without anyone noticing: it may sit in a crash dump, a debug log, a memory snapshot, or a container image for months. Because you cannot always detect exposure, good systems are designed so that the damage is bounded even if exposure is never discovered. Rotation limits how long a leaked key remains useful. Short-lived session keys limit what a single leak can unlock. Hardware security modules (HSMs) limit whether the key can be extracted at all, even by an administrator.

The uncomfortable truth is that key compromise is not an edge case — it is a normal event in the lifetime of any long-running system. Good cryptographic design does not pretend otherwise. It assumes that keys will be lost, rotated, retired, and sometimes stolen, and it arranges things so that when that day comes, the attacker gets a small window rather than the entire history.

## 中文

大部分關於加密的討論，都集中在如何防止金鑰洩漏。但安全工程必須假設：總有一天，某把金鑰會洩漏——透過被偷的筆電、設定錯誤的備份、內部人員、某個記錄了秘密的日誌系統 bug，或者一張傳票。真正有意思的問題不是「金鑰會不會洩漏？」，而是「一旦洩漏，這把金鑰保護過的所有東西會怎樣？」這有時被稱為金鑰的爆炸半徑（blast radius），用這個角度思考，會改變你設計系統的方式。

想像一把對稱金鑰，用來加密你的應用程式過去五年送出的每一則訊息。這把金鑰一旦洩漏，所有訊息會同時變得可讀。現在換個想像：每則訊息都用自己短命的金鑰加密，而那把逐訊息金鑰本身又被一把長期金鑰加密，長期金鑰則定期輪替。如果長期金鑰今天洩漏，攻擊者能讀到當前這段時間的訊息，但舊的逐訊息金鑰早已在用完後銷毀。爆炸半徑很小。這就是前向保密（forward secrecy）背後的想法，而同樣的邏輯透過信封加密與金鑰輪替，也適用於靜態資料。

一個相關概念是金鑰分離（key separation）。一把金鑰應該只做一件事。如果同一把金鑰既用來加密資料，又用來計算 MAC（message authentication code，訊息認證碼），那麼能讓其中一個操作出錯的攻擊者，可能就能攻擊另一個。為不同用途使用不同金鑰——加密、認證、金鑰包裝、備份——意味著某一處被攻破，不會自動蔓延到其他處。這就是為什麼認真的金鑰管理系統會為每個用途、每個租戶發出不同的金鑰，而不是一把萬能主鑰匙。

還有個問題是：「被攻破」到底是什麼意思。一把金鑰可能被暴露了卻沒人發現：它可能躺在當機傾印、除錯日誌、記憶體快照或容器映像裡好幾個月。既然你無法總是偵測到暴露，好的系統就會設計成即使暴露永遠沒被發現，損害也是有限的。輪替限制了洩漏金鑰還能用多久。短命的 session key 限制了單次洩漏能解鎖什麼。硬體安全模組（HSM）則限制了金鑰到底能不能被取出，即使是管理員也不行。

令人不舒服的真相是：金鑰被攻破不是邊緣案例，而是任何長期運作系統生命週期中的正常事件。好的密碼設計不會假裝不是。它假設金鑰會遺失、會輪替、會退役，有時會被偷，並把一切安排成：當那一天來臨，攻擊者只拿到一個小視窗，而不是整段歷史。

## Key Takeaway

Design for the day a key leaks: limit the blast radius through rotation, short-lived keys, and key separation, because compromise is a normal event, not an exception.

## Related Concepts
- Forward Secrecy
- Key Separation

## Diagram
```mermaid
flowchart TD
    A[Single Shared Key] --> B[Every Message Readable]
    C[Long Term Key] --> D[Wraps Per Message Keys]
    D --> E[Per Message Keys Destroyed]
    C --> F[Rotate Regularly]
    F --> G[Small Blast Radius]
    H[Key Separation] --> I[One Key One Job]
    I --> G
```
