---
title: "2026-12-14 - Encryption & Decryption - Learning Point 146"
tags:
  - learning
  - encryption
created: 2026-12-14
---

# The Decryption Oracle: Why 'Did It Work?' Is a Dangerous Question

## English

An oracle, in cryptography, is any observable behaviour that answers a question the attacker could not answer alone. A decryption oracle is the most common kind: a system that tells an attacker, through some side effect, whether a ciphertext was valid or what went wrong. The side effect need not be a helpful error message. A different HTTP status code, a different response time, a different log line, or a connection that closes at a different point are all oracles.

The classic demonstration is the padding oracle attack against CBC mode. In CBC, the plaintext is decrypted block by block and the last block is padded to a multiple of the block size. If the receiver reports 'bad padding' versus 'bad MAC' versus 'success', an attacker can flip bytes in the previous ciphertext block, observe which error comes back, and recover the plaintext one byte at a time. No key is ever broken; the cipher is fine. The bug is that the system answered a question it should have refused to answer.

Modern authenticated encryption (AEAD) is designed to make this hard: the tag is checked before any plaintext is released, and a failure is a single, uniform 'authentication failed'. But even that is not enough if the timing differs. A constant-time comparison of the tag matters because a naive byte-by-byte compare returns early on the first mismatch, and the timing difference leaks how many bytes matched. This is why libraries expose constant-time comparison primitives and why you should never write `==` on a MAC.

The defensive principle is uniform failure. Whatever went wrong, the caller sees one error, one status code, one timing profile. Log the detail server-side where the attacker cannot see it; return a single opaque failure to the client. Rate-limit repeated failures, because even a perfect oracle is useless if the attacker only gets a handful of guesses. And validate structure before decryption: reject malformed lengths and unknown version bytes early, so the expensive path is only reached for well-formed input.

A useful analogy is a bank teller who is trained to say only 'that transaction could not be completed'. Whether the account number was wrong, the PIN was wrong, or the account was frozen, the answer is identical. The teller knows the difference; the customer does not. That is the posture every decryption path should adopt.

## 中文

在密碼學裡，預言機（oracle）是指任何可觀察到的行為，能回答攻擊者原本無法獨自回答的問題。解密預言機是最常見的一種：一個系統透過某種副作用，告訴攻擊者某段密文是否有效，或哪裡出了錯。這個副作用不必是貼心的錯誤訊息。不同的 HTTP 狀態碼、不同的回應時間、不同的日誌行，或是在不同時間點關閉的連線，全都是預言機。

最經典的示範是針對 CBC 模式的填充預言機攻擊（padding oracle attack）。在 CBC 中，明文會逐區塊解密，最後一個區塊會填充到區塊大小的倍數。如果接收端分別回報「填充錯誤」、「MAC 錯誤」與「成功」，攻擊者就能翻轉前一個密文區塊的位元，觀察回傳哪種錯誤，然後一個位元組一個位元組地還原明文。金鑰從頭到尾沒被破解，密碼本身也沒問題。問題在於系統回答了它本該拒絕回答的問題。

現代的認證加密（AEAD）就是設計來讓這件事變難：在任何明文被釋出之前先檢查 tag，失敗時只回一個統一、一致的「認證失敗」。但如果時間有差異，這樣還不夠。tag 的常數時間比較（constant-time comparison）很重要，因為天真的逐位元組比較會在第一個不吻合處提早返回，時間差就洩漏了有多少位元組吻合。這就是為什麼函式庫會提供常數時間比較的原語，也是為什麼你永遠不該對 MAC 寫 `==`。

防禦原則是統一失敗（uniform failure）。無論哪裡出錯，呼叫端只看到一種錯誤、一個狀態碼、一種時間輪廓。把細節記在伺服器端攻擊者看不到的地方；對客戶端只回一個不透明的失敗。對重複失敗做速率限制，因為再完美的預言機，如果攻擊者只能猜幾次也毫無用處。並且在解密前先驗證結構：提早拒絕長度不對或版本位元組未知的輸入，讓昂貴的路徑只為格式正確的輸入而走。

一個好用的類比是受過訓練的銀行櫃員，只會說「這筆交易無法完成」。無論是帳號錯、PIN 錯，還是帳戶被凍結，答案都一模一樣。櫃員知道差別；客戶不知道。這就是每一條解密路徑都該採取的姿態。

## Key Takeaway

Any observable difference in how decryption fails is an oracle; uniform failure responses, constant-time tag comparison, and rate limiting are the defences.

## Related Concepts
- Padding oracle attacks
- Constant-time thinking

## Diagram
```mermaid
flowchart TD
    A[Attacker sends modified ciphertext] --> B[Receiver decrypts block]
    B --> C[Padding check]
    C -->|bad| D[Distinct error response]
    C -->|ok| E[MAC tag check]
    E -->|bad| F[Distinct error response]
    E -->|ok| G[Success response]
    D --> H[Attacker learns one byte]
    F --> H
    H --> A
```
