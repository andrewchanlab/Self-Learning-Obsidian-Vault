---
title: "2026-11-25 - Encryption & Decryption - Learning Point 87"
tags:
  - learning
  - encryption
created: 2026-11-25
---

# Why Encrypted Data Still Needs a Trusted Path: Man-in-the-Middle and Key Substitution

## English

Encryption is often imagined as a sealed pipe between two parties, but the mathematics of a cipher says nothing about who is holding the other end of the pipe. A cipher guarantees that whoever holds the correct key can recover the plaintext, and that anyone without it learns essentially nothing. It does not guarantee that the key you used belongs to the person you think it does. This gap is where man-in-the-middle attacks live: an attacker positions themselves between two parties, establishes one key with each side, decrypts and re-encrypts traffic, and both sides believe they are talking directly to each other. The cipher is never broken; the trust relationship is.

The classic illustration is a public-key exchange without authentication. Suppose two people want to talk and each publishes a public key. An attacker can intercept both public keys, substitute their own, and then relay messages. Each party encrypts to what they believe is the other's key, but the attacker can decrypt, read, optionally modify, and re-encrypt toward the real recipient. Every cryptographic operation succeeds. Every message arrives intact. The attacker simply sits in the middle and owns the conversation. This is why key exchange protocols are always paired with authentication of the exchanged material.

In real systems, that authentication is usually provided by a certificate chain anchored in a set of trusted root authorities, or by a pre-shared secret, or by a key fingerprint the humans compare out of band. TLS servers present a certificate; the client checks that the certificate chains to a trusted root and matches the expected hostname. If either check is skipped, or if the client is configured to accept any certificate, the encryption still runs but the authentication evaporates. A surprising number of real-world breaches come from exactly this: a client library that disables certificate validation by default, a mobile app that pins nothing, an internal tool that trusts a self-signed certificate because it was convenient.

The lesson is that encryption is one half of a two-part promise. The other half is identity: proving that the key you are using actually belongs to the party you intend to talk to. Cryptographers call this entity authentication, and it is separate from message authentication (proving a message was not tampered with). A system that encrypts but does not authenticate the peer is like a mail slot that delivers letters correctly to whoever labeled the envelope, without checking whether the label is true. The envelope is sealed; the address is a rumor.

When you build or review a system, ask two questions separately. First, what cipher and mode is used, and is it used correctly? Second, how does each side know the other side's key is genuine? If the second answer is vague, such as "it uses TLS" without saying how the certificate is validated, the system has a trust problem that no amount of stronger encryption will fix. The strongest cipher in the world, wrapped around a key you handed to an impostor, protects nothing that matters.

## 中文

很多人想像加密就是兩個人在一條密封的管道裡對話，但密碼學的數學其實完全不管管道另一端是誰。一個加密演演算法只保證一件事：持有正確金鑰的人可以還原明文，而沒有金鑰的人基本上學不到任何東西。它不保證你手上的那把金鑰真的屬於你以為的那個人。這個落差就是中間人攻擊（man-in-the-middle attack）的溫床：攻擊者卡在兩方之間，分別與兩邊各建立一把金鑰，把訊息解密再重新加密轉發，而兩邊都以為自己在跟對方直接對話。密碼本身從未被破解，被破解的是信任關係。

最經典的例子是沒有身分驗證的公鑰交換。假設兩個人想通訊，各自公開自己的公鑰。攻擊者可以攔截兩把公鑰、換成自己的，然後代為轉發。每一方都用「對方」的公鑰加密，但攻擊者能解密、閱讀、選擇性修改，再加密給真正的收件人。每一個密碼學操作都成功，每一則訊息都完整送達，攻擊者只是坐在中間，掌握了整段對話。這就是為什麼金鑰交換協定永遠要搭配對交換內容的身分驗證。

在真實系統裡，這種驗證通常靠憑證鏈（certificate chain）——由一組受信任的根憑證機構當錨點——或者靠事先共享的秘密，或者靠人類在頻道外比對金鑰指紋。TLS 伺服器會出示憑證，使用者端檢查憑證是否鏈到受信任的根、是否符合預期的主機名稱。只要其中一項被跳過，或使用者端被設定成接受任何憑證，加密照樣跑，但身分驗證就蒸發了。現實中不少外洩事件正是這樣來的：某個使用者端函式庫預設關掉憑證驗證、某個手機 App 完全沒有憑證繫結（certificate pinning）、某個內部工具因為方便就信任自簽憑證。

教訓是：加密只是兩段承諾的其中一段。另一段是身分（identity）——證明你用的金鑰真的屬於你想通訊的物件。密碼學家把這件事叫實體驗證（entity authentication），它跟訊息驗證（message authentication，證明訊息沒被篡改）是兩回事。一個只加密、不驗證對方身分的系統，就像一個會把信準確投進信封上寫的地址的郵筒，卻從不檢查地址是不是真的。信封是密封的，地址卻只是傳聞。

當你在建置或審查一個系統時，要把兩個問題分開問。第一，用的是哪個加密演演算法與模式，用得對不對？第二，雙方如何確認對方的金鑰是真的？如果第二個問題的答案是含糊的，例如只說「用了 TLS」卻沒說憑證怎麼驗證，那這個系統有一個再強的加密也補不了的信任漏洞。全世界最強的密碼，包著一把你親手交給冒牌貨的鑰匙，保護不了任何真正重要的東西。

## Key Takeaway

Encryption only protects the channel; without authenticating whose key you are using, an attacker can sit in the middle and read everything while every cipher operation still succeeds.

## Related Concepts
- Public Key Infrastructure and the Chain of Trust
- The Secure Channel: What TLS Actually Guarantees Beyond Encryption

## Diagram
```mermaid
flowchart TD
    A[Alice wants Bob key] --> B[Attacker intercepts keys]
    B --> C[Attacker substitutes own keys]
    C --> D[Alice encrypts to attacker key]
    C --> E[Bob encrypts to attacker key]
    D --> F[Attacker decrypts and reads]
    E --> F
    F --> G[Attacker reencrypts and relays]
    G --> H[Both believe direct channel]
```
