---
title: "2026-11-26 - Encryption & Decryption - Learning Point 92"
tags:
  - learning
  - encryption
created: 2026-11-26
---

# The Trusted Path Problem: Encryption Is Only as Strong as the Endpoints

## English

Encryption protects data in transit and at rest, but it does not protect data while it is being used. When a message is decrypted, it becomes plaintext in memory, and at that moment the cipher offers nothing. This is the trusted path problem: the ciphertext is safe on the wire and on disk, but the moment it reaches the application, the application must handle the plaintext correctly. If the application logs the plaintext, sends it to a crash reporter, or displays it in a debugging console, the encryption has been undone by the software around it. The strongest cipher in the world cannot protect a secret that the program itself leaks.

Consider a messaging app with excellent end-to-end encryption. The messages are encrypted on the sender's device and decrypted only on the recipient's device. But if the app also uploads crash logs that include the last screen state, or if the notification preview shows the message text on the lock screen, the plaintext has escaped the cipher's boundary. The encryption was never broken; the boundary was. This is why threat modeling matters: you must ask not only 'is the data encrypted' but 'where does the plaintext exist, and who can see it there'.

The same issue appears in server-side decryption. A database may store encrypted columns, but the application server decrypts them to serve a query. If the server is compromised, the attacker gets the plaintext directly, bypassing the encryption entirely. The ciphertext on disk is irrelevant if the attacker can read the plaintext from memory or from a debug endpoint. This is why high-security systems sometimes keep keys in hardware security modules (HSMs) so the *key* never appears in general-purpose memory. Note that the plaintext still has to cross the bus back into the host application, so even that only shifts the boundary, it does not eliminate it.

A useful analogy is a sealed letter. The envelope protects the contents in transit. But once the recipient opens it, the letter is on the table, and anyone in the room can read it. Encryption is the envelope, not the locked drawer. If you need the letter to stay secret after it is opened, you need a locked drawer, a private room, and a policy about who has the key. Cryptography gives you the envelope; the rest of the system gives you the drawer, the room, and the policy.

So when designing a system, draw the boundary explicitly. Mark where plaintext exists, who can access it, how long it lives, and how it is destroyed. The cipher protects everything outside that boundary. Inside the boundary, you need access control, memory hygiene, logging discipline, and operational security. Encryption is a powerful tool, but it is one layer in a stack, and the stack is only as strong as its weakest layer. The trusted path is the layer most systems forget to draw.

## 中文

加密保護傳輸中的資料和靜止的資料，但它不保護使用中的資料。當一則訊息被解密，它就變成記憶體中的明文，而在那一刻，密碼什麼都保護不了。這就是可信路徑問題：密文在網路上和磁碟上是安全的，但當它抵達應用程式的那一刻，應用程式必須正確處理明文。如果應用程式把明文寫進日誌、送去當機回報系統、或在除錯主控臺顯示它，加密就被周邊的軟體抵銷了。世界上最強的密碼，也保護不了一個被程式自己洩漏的秘密。

想像一個端對端加密做得極好的通訊軟體。訊息在寄件者裝置上加密，只在收件者裝置上解密。但如果這個應用程式同時上傳包含最後畫面狀態的當機日誌，或者通知預覽在鎖定畫面上顯示訊息內容，明文就已經逃出了密碼的邊界。加密從來沒有被破解，是邊界被打破了。這就是為什麼威脅建模很重要：你不只要問「資料有沒有加密」，還要問「明文存在於哪裡，誰能在那裡看到它」。

同樣的問題也出現在伺服器端解密。資料庫可能把欄位加密儲存，但應用程式伺服器會把它們解密以回應查詢。如果伺服器被入侵，攻擊者直接拿到明文，完全繞過加密。如果攻擊者能從記憶體或除錯端點讀到明文，磁碟上的密文就毫無意義。這就是為什麼高安全性的系統有時會把金鑰放在硬體安全模組（HSM）裡，讓**金鑰**永遠不出現在一般用途的記憶體中。但要注意，明文仍然必須經匯流排回到主機應用程式，因此即使這樣也只是移動了邊界，並沒有消除它。

一個好用的比喻是密封的信件。信封在傳輸過程中保護內容物。但當收件者開啟它，信就攤在桌上，房間裡任何人都能讀。加密是信封，不是上鎖的抽屜。如果你需要信在被開啟後仍然保密，你需要一個上鎖的抽屜、一間私人房間，以及一套誰有鑰匙的政策。密碼學給你信封；系統的其他部分給你抽屜、房間和政策。

所以設計系統時，請明確畫出邊界。標示明文存在於何處、誰能存取、存在多久、如何銷毀。密碼保護邊界以外的一切。在邊界以內，你需要存取控制、記憶體衛生、日誌紀律和營運安全。加密是強大的工具，但它只是堆疊中的一層，而堆疊的強度等於最弱的那一層。可信路徑正是大多數系統忘記畫出來的那一層。

## Key Takeaway

Encryption protects data outside the trusted path; inside it, you need access control, memory hygiene, and logging discipline.

## Related Concepts
- Threat Modeling
- End-to-End Encryption

## Diagram
```mermaid
flowchart TD
    A[Plaintext Created] --> B[Encrypted On Sender]
    B --> C[Ciphertext On Wire]
    C --> D[Decrypted At Recipient]
    D --> E[Plaintext In Memory]
    E --> F[Application Handles It]
    F --> G[Safe Use]
    F --> H[Leak Logs Screens Crashes]
    H --> E
```
