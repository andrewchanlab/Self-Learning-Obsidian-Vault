---
title: "2026-12-01 - Encryption & Decryption - Learning Point 93"
tags:
  - learning
  - encryption
created: 2026-12-01
---

# The Encryptor and Decryptor Are Two Different Programs

## English

People often imagine encryption and decryption as mirror images, like a door that locks and unlocks with the same motion. In real systems they are usually two separate pieces of code with different jobs, different risks, and different lifetimes. The encryptor runs on a machine that already holds the plaintext and the key; its job is to produce bytes that leak nothing. The decryptor runs somewhere else, often much later, on data that arrived from an untrusted network or a disk that may have been tampered with. That asymmetry matters because the decryptor is the one that must be suspicious.

Think of a sealed envelope. Sealing it is easy and forgiving: if you fold the paper slightly wrong, the letter still goes out. Opening it is the moment where everything must be exactly right. The decryptor must parse a blob of bytes, check version numbers, verify an authentication tag, and only then hand plaintext to the rest of the program. Every one of those steps is a place where a bug can turn into a leak. A decryptor that says 'bad padding' versus 'bad MAC' out loud is being helpful to the wrong person.

This is why cryptographic libraries separate the two directions so carefully. Encryption is typically a pure function: given key, nonce, plaintext, produce ciphertext. Decryption is a parser, and parsers are famous for being fragile. It receives attacker-controlled input by definition, because anyone can send you ciphertext. So the decryptor needs strict length checks, constant-time comparison of tags, and a single generic error message that reveals nothing about why it failed.

A useful mental model: the encryptor is a writer, the decryptor is a reader of hostile mail. The writer can be sloppy in ways that only hurt performance. The reader must assume every input is crafted to make it misbehave. When you design a system, spend your review time on the decrypt path, not the encrypt path. That is where the interesting failures live.

In practice this means treating decryption as an untrusted-input boundary, the same way you would treat a JSON parser fed by the internet. Validate sizes before allocating buffers. Reject unknown version bytes early. Never branch on secret data. And remember that the plaintext only becomes safe to use after every check has passed — not halfway through.

## 中文

很多人會想像加密與解密係一對映象，好似一道門用同一個動作上鎖同開鎖。但喺真實系統入面，佢哋通常係兩段唔同嘅程式碼，有唔同嘅工作、唔同嘅風險、唔同嘅壽命。加密器喺一部已經持有明文同金鑰嘅機器上面執行，佢嘅工作係產生一啲乜都唔會洩漏嘅位元組。解密器就喺另一個地方執行，好多時係好耐之後，喺一啲嚟自唔可信網路、或者可能被人改過嘅磁碟上面嘅資料。呢個唔對稱好重要，因為要懷疑嘅係解密器嗰邊。

想像一個密封信封。封口好容易、好寬容：就算你摺紙摺得有啲歪，封信都照樣寄得出。開信就係一切都必須啱到十足嘅一刻。解密器要解析一舊位元組、檢查版本號、驗證認證標籤，然後先至可以將明文交俾程式其餘部分。以上每一步都係一個位，一個 bug 就可以變成一次洩漏。一個會講「填充錯誤」定「MAC 錯誤」嘅解密器，其實係幫緊錯嘅人。

所以密碼學函式庫會咁小心咁分開兩個方向。加密通常係一個純函式：俾金鑰、nonce、明文，就產生密文。解密就係一個解析器，而解析器出名脆弱。佢收到嘅輸入，定義上就係攻擊者控制嘅，因為任何人都可以送密文俾你。所以解密器需要嚴格嘅長度檢查、對標籤做常數時間比較、同埋一個乜都唔透露嘅通用錯誤訊息。

一個好用嘅心智模型：加密器係作者，解密器係讀一封敵意郵件嘅人。作者可以求其到隻影響效能。讀者就必須假設每一份輸入都係精心設計嚟令佢出錯。當你設計系統嘅時候，將審查時間放喺解密路徑，唔係加密路徑。有趣嘅失敗都住喺嗰度。

實務上，即係要將解密當成一個唔可信輸入嘅邊界，好似你對待一個由網際網路餵入嚟嘅 JSON 解析器咁。分配緩衝區之前先驗證大小。早早就拒絕未知嘅版本位元組。永遠唔好喺秘密資料上面分支。而且要記住，明文要等到所有檢查都透過之後，先至算安全可用——唔係做到一半就當得。

## Key Takeaway

Encryption is a forgiving writer; decryption is a paranoid reader of hostile input, so review and harden the decrypt path first.

## Related Concepts
- The Decryption Path Is Where Systems Break
- Decryption Is an Attack Surface

## Diagram
```mermaid
flowchart TD
    A[Plaintext and Key] --> B[Encryptor Writer]
    B --> C[Ciphertext Bytes]
    C --> D[Untrusted Network or Disk]
    D --> E[Decryptor Reader]
    E --> F[Strict Length Check]
    F --> G[Verify Auth Tag]
    G --> H[Plaintext Output]
    G --> I[Generic Error]
```
