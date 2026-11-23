---
title: "2026-11-19 - Encryption & Decryption - Learning Point 70"
tags:
  - learning
  - encryption
created: 2026-11-19
---

# Why Breaking a Cipher Rarely Means Solving the Math

## English

Textbook cryptography presents attacks as mathematical feats: factoring a huge number, solving a discrete logarithm, or finding a flaw in a substitution table. Real-world cryptanalysis almost never looks like that. When a deployed system is broken, the cause is overwhelmingly a mismatch between the algorithm's assumptions and the environment it was placed in — a leaked key, a reused nonce, a timing signal, an error message, a debug endpoint, a backup tape. The cipher itself is usually the last thing to fall, because ciphers are the part that gets the most scrutiny from the most people. Everything around the cipher gets far less attention, and therefore fails first.

Consider the classic categories of real-world attack. The first is key compromise: the key was generated with a weak random source, or stored in a config file that ended up in a public repository, or shared between environments so that a staging leak becomes a production leak. The second is protocol misuse: the algorithm is fine, but the way it is invoked is not — a nonce reused across messages, an IV derived from a counter that resets on reboot, a MAC checked after the plaintext has already been acted upon. The third is implementation leakage: timing differences, cache behaviour, power consumption, or error messages that reveal whether a padding check passed. The fourth is operational: unpatched libraries, disabled certificate validation in a test build that shipped to production, keys that were supposed to be rotated but were not.

A useful mental model is to think of the cipher as a very strong lock on a door, and the rest of the system as the walls, the hinges, the window, and the person holding the key. An attacker who wants in will not spend years picking the lock if the window is open. Cryptographic failures are almost always failures of the surrounding architecture, which is why security engineering spends so much time on threat modelling, code review, and operational discipline rather than on inventing new ciphers. The mathematics of AES is not the bottleneck; the discipline of using it correctly is.

This is also why 'we use AES-256' is not a security claim. It tells you which lock was chosen, not whether the door is installed correctly. A system could use AES-256 in ECB mode (leaking structure), with a hardcoded key (leaking everything), and with no integrity check (allowing bit-flipping). All three of those are failures of usage, not of the cipher. The question to ask is never 'which algorithm?' but 'which algorithm, in which mode, with which key management, with which integrity protection, with which error handling, and with which operational process?'

For a student learning cryptography, the practical implication is that reading the algorithm specification is necessary but not sufficient. You also need to read the API documentation carefully — does this function require a unique nonce? Does it fail closed or fail open? Does it return an error on authentication failure, and could that error be observed by an attacker? Does it handle the empty-message case? Does it zero out key material after use? Those questions sound mundane compared to elliptic curves, but they are where real systems break, and they are where a careful engineer adds more security value than a clever one.

## 中文

教科書上的密碼學把攻擊描述成數學壯舉：分解一個巨大的數、解離散對數，或在替換表中找到缺陷。真實世界的密碼分析幾乎從不長這樣。當一個已部署的系統被攻破，原因壓倒性地是演算法的假設與它所處的環境不匹配——洩漏的金鑰、重複使用的 nonce、時間訊號、錯誤訊息、除錯端點、備份磁帶。密碼本身通常是最後才倒下的，因為密碼是受最多人最嚴格審視的部分。密碼周圍的一切受到的關注少得多，因此最先失效。

想想真實世界攻擊的經典類別。第一是金鑰洩漏：金鑰用弱的隨機源產生，或存放在最終落入公開儲存庫的設定檔中，或在環境之間共用，以致測試環境的洩漏變成生產環境的洩漏。第二是協定誤用：演算法沒問題，但調用方式有問題——nonce 在多條訊息間重複使用、IV 由重開機就重置的計數器衍生、MAC 在明文已被處理之後才檢查。第三是實作洩漏：時間差異、快取行為、功耗，或洩漏填充檢查是否通過的錯誤訊息。第四是運維：未修補的函式庫、在測試版中停用的憑證驗證隨產品出貨到生產環境、本應輪換卻沒有輪換的金鑰。

一個有用的心智模型是把密碼想像成門上一把非常堅固的鎖，而系統其餘部分是牆、鉸鏈、窗，以及拿著鑰匙的人。想進來的攻擊者不會花幾年去撬鎖，如果窗是開著的。密碼學的失敗幾乎總是周圍架構的失敗，這就是為何安全工程花那麼多時間在威脅建模、程式碼審查和運維紀律上，而不是發明新密碼。AES 的數學不是瓶頸；正確使用它的紀律才是。

這也是為何「我們用 AES-256」不是一個安全聲明。它告訴你選了哪把鎖，而不是門是否安裝正確。一個系統可以用 ECB 模式的 AES-256（洩漏結構）、用寫死的金鑰（洩漏一切）、且沒有完整性檢查（允許位元翻轉）。這三者都是使用上的失敗，而不是密碼的失敗。要問的問題從來不是「哪個演算法？」，而是「哪個演算法、哪種模式、哪種金鑰管理、哪種完整性保護、哪種錯誤處理、哪種運維流程？」

對學習密碼學的學生來說，實際的含義是：讀演算法規格是必要的，但不足夠。你也需要仔細讀 API 文件——這個函式是否要求唯一的 nonce？它失效時是關閉還是開放？認證失敗時是否回傳錯誤，而該錯誤是否可能被攻擊者觀察到？它如何處理空訊息？使用後是否清零金鑰材料？這些問題比起橢圓曲線聽起來平淡，但它們是真實系統出錯的地方，也是細心的工程師比聰明的工程師更能增加安全價值的地方。

## Key Takeaway

Real cryptosystems are broken through key management, protocol misuse, implementation leakage, and operational neglect far more often than through flaws in the underlying cipher.

## Related Concepts
- Threat Modelling
- Cryptographic Failure Modes

## Diagram
```mermaid
flowchart TD
    A[Deployed System] --> B[Cipher Core]
    A --> C[Key Handling]
    A --> D[Protocol Use]
    A --> E[Implementation]
    A --> F[Operations]
    B --> G[Strong Math Scrutiny]
    C --> H[Real World Break]
    D --> H
    E --> H
    F --> H
```
