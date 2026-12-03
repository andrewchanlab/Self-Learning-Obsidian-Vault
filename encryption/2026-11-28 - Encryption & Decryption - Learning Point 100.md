---
title: "2026-11-28 - Encryption & Decryption - Learning Point 100"
tags:
  - learning
  - encryption
created: 2026-11-28
---

# The Plaintext Is the Enemy: Why Decryption Endangers the Data It Reveals

## English

Most discussions of encryption focus on protecting ciphertext from attackers, but the moment data is decrypted, it becomes vulnerable in ways that ciphertext never was. Plaintext can be read, copied, indexed, searched, logged, cached, and accidentally emailed — all things that ciphertext resists by design. This is why security engineers sometimes say the hardest part of encryption is not keeping secrets secret, but keeping plaintext contained once it has been revealed.

Consider a database column that stores encrypted credit card numbers. As long as the data sits in the database, an attacker who steals a backup gets only ciphertext. But every time an application needs to charge a card, it must decrypt the number into memory, hand it to a payment processor, and then — ideally — discard it. In practice, that plaintext often ends up in application logs, in a debugging trace, in a crash dump, or in a temporary file that the operating system forgot to delete. The encryption protected the data at rest, but the plaintext leaked through the application around it.

The same pattern appears in many areas. Encrypted emails are decrypted in the recipient's mail client, where they may be indexed by a search feature, backed up to a cloud service, or displayed on a screen that someone else can see. Encrypted files are decrypted to a temporary directory while being edited, and that directory may persist on disk. Encrypted messages in a chat app are decrypted into the app's memory, where a screen-recording tool or a malicious keyboard extension can capture them.

A useful mental model is that encryption moves the security boundary from the storage medium to the endpoint where decryption happens. The ciphertext is safe in transit and at rest, but the plaintext is only as safe as the device and process that reveal it. This is why threat models for encryption must always ask: where does the plaintext actually live, and who or what can reach it there?

Defending against plaintext leakage requires discipline rather than a single technique. Minimizing the time plaintext exists, avoiding logging of sensitive fields, clearing buffers after use, restricting which processes can read decrypted data, and treating the decryption endpoint as an attack surface — all of these matter. The lesson is that encryption is not a property of the data itself; it is a property of a particular state of the data, and every transition out of that state is a new risk.

## 中文

大多數關於加密的討論都集中在保護密文免受攻擊者侵害，但資料一旦被解密，就會以密文從未有過的方式變得脆弱。明文可以被讀取、複製、建立索引、搜尋、記錄、快取，甚至不小心被電郵出去——這些都是密文在設計上能抵抗的事。這就是為何安全工程師有時會說，加密最難的部分不是保守秘密，而是當明文被揭露後如何把它圍堵住。

試想一個儲存加密信用卡號的資料庫欄位。只要資料留在資料庫裡，偷走備份的攻擊者只會拿到密文。但每次應用程式需要向信用卡收費時，它必須把號碼解密到記憶體中，交給支付處理商，然後——理想情況下——丟棄它。實務上，那段明文往往最後出現在應用程式日誌、除錯追蹤、當機傾印，或作業系統忘了刪除的暫存檔中。加密保護了靜態資料，但明文卻透過應用程式從旁邊洩漏出去。

同樣的模式出現在許多領域。加密電郵在收件人的郵件使用者端中被解密，在那裡可能被搜尋功能建立索引、備份到雲端服務，或顯示在別人看得到的螢幕上。加密檔案在編輯時被解密到暫存目錄，而該目錄可能留在磁碟上。聊天應用程式中的加密訊息被解密到應用程式記憶體中，螢幕錄影工具或惡意鍵盤擴充功能可以在那裡擷取它們。

一個有用的心智模型是：加密把安全邊界從儲存媒體移到解密發生的端點。密文在傳輸中與靜態時是安全的，但明文只跟揭露它的裝置與行程一樣安全。這就是為何加密的威脅模型必須永遠問：明文實際上存在哪裡，而在那裡誰或什麼能接觸到它？

防禦明文洩漏需要紀律，而非單一技術。縮短明文存在的時間、避免記錄敏感欄位、使用後清除緩衝區、限制哪些行程能讀取解密後的資料，以及把解密端點視為攻擊面——這些都很重要。教訓是：加密不是資料本身的屬性；它是資料在某一特定狀態下的屬性，而每一次離開該狀態的轉換都是新的風險。

## Key Takeaway

Encryption protects data only while it is ciphertext; the moment it becomes plaintext, a new set of risks begins, and containing that plaintext is often harder than the encryption itself.

## Related Concepts
- Threat modeling for decryption endpoints
- Sensitive data minimization in logs

## Diagram
```mermaid
flowchart TD
    A[Encrypted Data At Rest] --> B[Application Needs Value]
    B --> C[Decryption Into Memory]
    C --> D[Plaintext Exposed]
    D --> E[Logs And Traces]
    D --> F[Crash Dumps]
    D --> G[Temp Files And Caches]
    D --> H[Displays And Backups]
    E --> I[Data Leak]
    F --> I
    G --> I
    H --> I
```
