---
title: "2026-11-23 - Encryption & Decryption - Learning Point 81"
tags:
  - learning
  - encryption
created: 2026-11-23
---

# The Encryption Contract: What a Cipher Guarantees and What It Silently Leaves to You

## English

A cipher is not a magic box that makes data safe; it is a function with a written-down contract. For a modern authenticated cipher the contract reads roughly like this: given a key you do not know, the ciphertext reveals nothing about the plaintext beyond its length and the moment it was produced, and any modification to the ciphertext is detected. Everything else is outside the contract. The cipher does not promise that the plaintext was true, that the sender is who they claim, that the file will still be readable in ten years, or that the key was generated with enough entropy. When engineers say a system is 'encrypted', they usually mean the contract was satisfied at one layer while five other promises were quietly assumed.

A useful analogy is a tamper-evident courier box. The box guarantees that nobody opened it in transit and that the contents are unchanged. It says nothing about whether the sender lied on the customs form, whether the address is correct, or whether the recipient will understand the language inside. Those are separate problems that need separate mechanisms: signatures for authorship, certificates for identity, schema versioning for readability, and key management for the key itself.

Concretely, this is why authenticated encryption with associated data (AEAD) has two inputs beyond the key. The plaintext is encrypted and authenticated; the associated data (often a header, a user ID, or a protocol version) is authenticated but not encrypted, so the receiver can check that the context has not been swapped. If you encrypt a message but leave the recipient field as plaintext metadata, an attacker can redirect the ciphertext to a different user and the cipher will happily decrypt it. The cipher kept its promise; the system broke a promise it never made explicitly.

Reading specifications with this lens changes how you review code. Ask: what exactly does this primitive guarantee, under what assumptions, and what does the surrounding code assume it guarantees? A common bug is treating a MAC as proof of identity. A MAC proves that someone holding the key produced the tag, which is not the same as proving who that someone is when the key is shared among many parties. Another is assuming that because the ciphertext is unreadable, the file name, size, and access pattern are also hidden. They are not.

The practical takeaway is to write the contract down. For every encrypted field or file in a system, note what is encrypted, what is authenticated, what metadata leaks, who holds the key, and what the receiver is allowed to conclude. A one-page contract per data flow catches more design bugs than any amount of code review, because most cryptographic failures are not failures of the cipher but failures of the assumptions around it.

## 中文

密碼算法並非一個能令資料自動安全的魔法盒，而是一個有明確合約的函數。對於現代帶認證的密碼，合約大致是這樣寫的：在攻擊者不知道密鑰的前提下，密文除了長度和產生時間之外，不會洩露任何關於明文的資訊；而密文的任何改動都會被偵測到。除此之外的一切，都在合約之外。密碼並不保證明文內容真確、不保證寄件人身份、不保證十年後仍能解讀、也不保證密鑰是用足夠熵產生的。當工程師說一個系統「已加密」，他們通常只是指某一層滿足了合約，而另外五個承諾則被默默假設了。

一個好用的比喻是防拆快遞箱。箱子保證運送途中無人打開過、內容未變。但它不會告訴你寄件人有否在報關表上說謊、地址是否正確、收件人是否看得懂箱內的語言。那些是另外的問題，需要另外的機制：署名需要簽章、身份需要憑證、可讀性需要結構版本控制、密鑰本身則需要密鑰管理。

具體來說，這正是帶關聯資料的認證加密（AEAD）除了密鑰之外還有兩個輸入的原因。明文會被加密並認證；關聯資料（通常是標頭、使用者 ID 或協議版本）只會被認證而不會被加密，令接收方可以檢查上下文有否被掉包。如果你加密了訊息，但把收件人欄位留作明文元資料，攻擊者可以把密文改寄給另一個使用者，而密碼會若無其事地解密。密碼守住了它的承諾；是系統違背了一個從未明言的承諾。

用這個角度讀規格書，會改變你審查程式碼的方式。要問：這個原語究竟保證甚麼、在甚麼假設之下保證、而周邊程式碼又假設它保證了甚麼？常見的錯誤是把 MAC 當成身份證明。MAC 只證明某個持有密鑰的人產生了標籤，當密鑰由多方共享時，這並不等於證明那個人是誰。另一個錯誤是以為密文不可讀就等於檔名、大小和存取模式也被隱藏——它們並沒有。

實務上的結論是把合約寫下來。對系統中每一個加密欄位或檔案，記下：甚麼被加密、甚麼被認證、洩露了哪些元資料、誰持有密鑰、接收方可以得出甚麼結論。每條資料流寫一頁合約，比任何程度的程式碼審查更能捉到設計錯誤，因為大多數密碼學失效都不是密碼本身失效，而是圍繞它的假設失效。

## Key Takeaway

A cipher only promises confidentiality and integrity under stated assumptions; everything else a system needs — identity, freshness, metadata privacy, key hygiene — must be promised by something else.

## Related Concepts
- Authenticated Encryption with Associated Data
- Threat Modeling

## Diagram
```mermaid
flowchart TD
    A[Plaintext] --> B[AEAD Cipher]
    K[Secret Key] --> B
    H[Associated Data] --> B
    B --> C[Ciphertext]
    B --> D[Auth Tag]
    C --> E[Receiver Decrypts]
    D --> E
    H --> E
    E --> F[Accepts Or Rejects]
```
