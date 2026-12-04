---
title: "2026-12-05 - HSM - Learning Point 123"
tags:
  - learning
  - hsm
created: 2026-12-05
---

# The Vault That Speaks in Handles: Why the HSM Never Returns the Key, Only a Reference

## English

When you ask a normal cryptographic library to encrypt something, you hand it a key and some plaintext, and it hands back ciphertext. When you ask an HSM to do the same thing, you never hand it a key at all. Instead, you refer to the key by an opaque identifier — a handle in PKCS#11 terminology, an alias or key ID in most REST-style interfaces — and the device looks up the actual key material inside its own protected memory. The key never crosses the boundary in either direction. This sounds like a small implementation detail, but it changes the shape of every system built on top of it.

Consider what a handle really is. It is a short-lived, session-scoped token that the HSM issues to a client that has authenticated and been granted access to a particular object. It carries no cryptographic meaning on its own: intercepting a handle gives an attacker nothing, because the handle is only valid within an authenticated session and only for the object it names. If the session ends, the handle becomes useless. If the client logs out, the handle becomes useless. If the HSM reboots, the handle becomes useless. The handle is a capability, not a secret — closer to a file descriptor than to a password.

This design has a striking consequence for how you think about key material in your architecture. There is no moment in the life of a well-designed system when the raw key exists in application memory, in a log file, in a crash dump, or in a swap partition. The key exists only inside the HSM, and everything else in the world refers to it indirectly. That eliminates a whole category of incident — the leaked key in a GitHub repository, the key captured in a heap dump, the key accidentally written to a debug log — because there is no key to leak. What can leak is the handle, and a leaked handle is worthless outside its session.

But the handle model also imposes constraints. Because the key is not a value your code can hold, you cannot easily do things that ordinary software takes for granted: you cannot compare two keys for equality, you cannot derive a subkey by hashing the key with something, you cannot serialise a key into a config file. Every operation that touches the key must be routed through the HSM, which means every such operation is bounded by the HSM's throughput and availability. The handle model is a promise that the key stays inside, and that promise has a cost measured in round trips.

There is also a subtler consequence for testing and debugging. In a software-only system, you can print a key, inspect it, and reason about it. With an HSM, the key is genuinely invisible — you can only observe its effects. This forces a different debugging discipline: you verify behaviour by checking signatures, decrypting outputs, and reading audit logs, never by inspecting the key itself. It is a small daily friction that buys a very large structural guarantee. The vault speaks in handles because that is the only vocabulary that keeps the secret a secret.

## 中文

當你要求一個普通的密碼學函式庫加密某些東西，你會交給它一條金鑰和一些明文，它會交回密文。當你要求 HSM 做同一件事，你根本不會交給它任何金鑰。你改為用一個不透明的識別碼來指涉金鑰——在 PKCS#11 的術語裡叫 handle，在大多數 REST 風格介面裡叫 alias 或 key ID——裝置便會在自己受保護的記憶體裡查詢真正的金鑰材料。金鑰在兩個方向上都不會跨越邊界。這聽起來像一個微小的實作細節，但它改變了建立於其上的每一個系統的形態。

想想 handle 究竟是什麼。它是一個短暫的、以工作階段為範圍的令牌，由 HSM 發給一個已透過認證並獲授權存取某個物件的使用者端。它本身不帶任何密碼學意義：擷取一個 handle 對攻擊者毫無用處，因為 handle 只在一個已認證的工作階段內有效，而且只對它所命名的物件有效。工作階段結束，handle 就失效。使用者端登出，handle 就失效。HSM 重新啟動，handle 就失效。handle 是一種能力憑證，而不是一個秘密——它更接近檔案描述符，而不是密碼。

這個設計對你如何看待架構中的金鑰材料有驚人的後果。在一個設計良好的系統的生命週期裡，原始金鑰從不存在於應用程式記憶體、日誌檔、當機傾印或交換分割區之中。金鑰只存在於 HSM 之內，世上其他一切都只是間接地指涉它。這就消滅了一整類事故——洩漏在 GitHub 儲存庫裡的金鑰、被捕捉在堆積傾印中的金鑰、不小心寫進除錯日誌的金鑰——因為根本沒有金鑰可洩。可以洩漏的是 handle，而一個洩漏的 handle 在其工作階段之外毫無價值。

但 handle 模型也施加了限制。因為金鑰不是你的程式碼可以持有的值，你不能輕易做普通軟體視為理所當然的事：你不能比較兩條金鑰是否相等、不能把金鑰與某物一起雜湊來衍生子金鑰、不能把金鑰序列化進設定檔。每一個觸及金鑰的操作都必須經由 HSM 路由，這意味著每一個這樣的操作都受制於 HSM 的吞吐量和可用性。handle 模型是一個承諾——金鑰留在裡面——而這個承諾的代價以往返次數計算。

對測試與除錯還有一個更微妙的後果。在純軟體系統裡，你可以把金鑰印出來、檢查它、對它推理。有了 HSM，金鑰真正是不可見的——你只能觀察它的效果。這迫使你採用另一種除錯紀律：你透過檢查簽章、解密輸出、閱讀審計日誌來驗證行為，而從不透過檢查金鑰本身。這是每天一點小小的摩擦，換來一個非常巨大的結構性保證。金庫以 handle 說話，因為那是唯一能讓秘密保持為秘密的詞彙。

## Key Takeaway

The HSM exposes keys only as session-scoped handles, so there is no raw key material to leak outside the boundary — at the cost of routing every key operation through the device.

## Related Concepts
- Opaque key handles
- Session-scoped capabilities

## Diagram
```mermaid
flowchart TD
    A[Application] --> B[Request with Handle]
    B --> C[HSM Authenticated Session]
    C --> D[Lookup Key Inside HSM]
    D --> E[Encrypt or Decrypt]
    E --> F[Return Result Only]
    F --> A
    C --> G[Handle Expires on Logout or Reboot]
```
