---
title: "2026-11-28 - Encryption & Decryption - Learning Point 101"
tags:
  - learning
  - encryption
created: 2026-11-28
---

# Interoperability Is the Hidden Requirement: Why Ciphertext Must Be Portable

## English

A ciphertext is not just a scrambled message; it is a message that must be readable by a different program, possibly on a different machine, written by different people, possibly years later. This makes encryption as much an interoperability problem as a mathematical one. Two programs that both implement the same algorithm can still fail to communicate if they disagree about how the ciphertext is structured — where the nonce goes, whether the tag is appended or prepended, how the key is derived, what character encoding is used for the plaintext.

A simple example illustrates the problem. Suppose one program encrypts a message with AES-GCM and stores the output as a single blob of bytes: nonce first, then ciphertext, then authentication tag. Another program, written independently, expects the tag first, then the nonce, then the ciphertext. Both programs use the same algorithm and the same key, yet neither can decrypt the other's output. The math is fine; the format is wrong. This is why ciphertext formats are usually specified explicitly, often with a version byte at the front so that future readers can tell which layout they are looking at.

Interoperability also depends on agreements that are easy to overlook. Which cipher mode is being used? Which key size? Is the plaintext encoded as UTF-8, UTF-16, or something else? Is the message length included in the authenticated data, so that a truncation attack can be detected? Are there padding rules, and if so, are they PKCS#7 or a custom scheme? Each of these is a small decision that becomes a compatibility contract once data has been written.

Real-world systems handle this by defining a ciphertext envelope — a structured format that bundles the algorithm identifier, key identifier, nonce, ciphertext, tag, and any associated metadata into a single self-describing blob. The envelope is what makes it possible to rotate algorithms, support multiple key versions, and allow different implementations to interoperate. Without an envelope, a system is locked into one exact combination of choices, and changing any of them breaks every stored ciphertext.

The lesson is that encryption is not just a transformation from plaintext to ciphertext; it is a contract between the encryptor and every future decryptor. Designing that contract carefully — with versioning, explicit format documentation, and test vectors — is what allows encrypted data to outlive the program that created it.

## 中文

密文不只是被打亂的訊息；它是一則必須能被另一個程式讀取的訊息，那個程式可能在另一臺機器上、由不同的人撰寫，甚至可能是數年之後。這使加密既是數學問題，也同樣是互通性問題。兩個都實作同一演演算法的程式，仍可能無法溝通，如果它們對密文的結構看法不一致——nonce 放在哪裡、tag 是附加還是前置、金鑰如何衍生、明文使用哪種字元編碼。

一個簡單的例子可說明問題。假設一個程式用 AES-GCM 加密訊息，並把輸出存成單一位元組區塊：先 nonce、再密文、再認證標籤。另一個獨立撰寫的程式則期望先標籤、再 nonce、再密文。兩個程式使用相同演演算法與相同金鑰，卻都無法解密對方的輸出。數學沒問題；格式錯了。這就是為何密文格式通常會被明確規定，且往往在最前面放一個版本位元組，讓未來的讀取者能判斷自己看到的是哪種佈局。

互通性也依賴一些容易被忽略的約定。使用哪種加密模式？哪種金鑰長度？明文編碼為 UTF-8、UTF-16，還是其他？訊息長度是否包含在認證資料中，以便偵測截斷攻擊？是否有填充規則，若有，是 PKCS#7 還是自訂方案？這些每一個都是小決定，但一旦資料被寫入，就成為相容性契約。

真實系統透過定義密文封套來處理這件事——一種結構化格式，把演演算法識別碼、金鑰識別碼、nonce、密文、標籤，以及任何相關中介資料，打包成單一自我描述的區塊。封套讓演演算法輪換、支援多個金鑰版本，以及讓不同實作互通成為可能。沒有封套，系統就被鎖死在某一組確切的選擇上，改變其中任何一項都會破壞所有已儲存的密文。

教訓是：加密不只是從明文到密文的轉換；它是加密者與每一位未來解密者之間的契約。仔細設計這份契約——包含版本控制、明確的格式檔案，以及測試向量——才能讓加密資料比創造它的程式活得更久。

## Key Takeaway

Ciphertext is a contract between programs, not just a scrambled message, so explicit formats, versioning, and test vectors are what make encrypted data portable across implementations and time.

## Related Concepts
- Ciphertext envelopes and self-describing formats
- Test vectors and known-answer tests

## Diagram
```mermaid
flowchart TD
    A[Plaintext Message] --> B[Encode Plaintext]
    B --> C[Choose Algorithm And Key]
    C --> D[Encrypt With AES GCM]
    D --> E[Build Ciphertext Envelope]
    E --> F[Store Or Transmit Bytes]
    F --> G[Reader Parses Envelope]
    G --> H[Decrypt And Decode]
```
