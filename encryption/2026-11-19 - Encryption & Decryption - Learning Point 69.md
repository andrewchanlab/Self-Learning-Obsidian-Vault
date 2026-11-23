---
title: "2026-11-19 - Encryption & Decryption - Learning Point 69"
tags:
  - learning
  - encryption
created: 2026-11-19
---

# Key Distribution Is the Unsolved Human Problem

## English

Every cipher reduces to one awkward fact: the two parties must already share something secret before they can talk secretly. The math of AES or ChaCha20 is not the hard part; getting the same 256-bit key onto two machines without an eavesdropper seeing it is. This is why the history of cryptography is really a history of key distribution. In the pre-electronic era, governments solved it with trusted couriers and codebooks: a diplomatic bag full of one-time pad pages, physically guarded, replaced on a schedule, and destroyed when compromised. The problem with that approach is not that it fails, but that it scales linearly with the number of people who need to talk. If ten embassies each need a private channel to every other embassy, you need forty-five distinct key sets, and every one of them is a physical object that can be stolen, photographed, or forgotten in a taxi.

The scale problem is worth pausing on. For n parties who all need pairwise secret communication, the number of distinct keys is n(n-1)/2, which grows quadratically. A company with 1,000 employees needing pairwise channels would need roughly 500,000 keys. This is precisely the combinatorial wall that public-key cryptography knocked down: with asymmetric keys, each party publishes one public key and keeps one private key, and anyone can initiate a secure channel to anyone else without a prior shared secret. That is the real value of Diffie-Hellman and RSA — not that they encrypt faster (they are far slower than symmetric ciphers), but that they collapse a quadratic key-distribution problem into a linear one.

But asymmetric cryptography does not eliminate the problem; it relocates it. Now the question becomes: how do you know that the public key labelled 'bank.example' actually belongs to your bank and not to an impostor who intercepted the connection? That is the role of certificates and certificate authorities, which is itself a key-distribution problem — you have to trust the root certificates baked into your operating system or browser, and those roots are distributed by vendors through software updates. In other words, the trust ultimately rests on a small number of pre-shared secrets (root CA public keys) that ship with your device. The chain of trust is long, but it is not infinite; it terminates in something you physically installed or someone you trust installed for you.

In practice, most systems use a hybrid: a slow asymmetric exchange establishes a short-lived symmetric session key, and the bulk data is encrypted with that fast symmetric key. This is exactly what TLS does, and the session key lives for minutes or hours rather than years. The advantage is that if a session key leaks, only that session is compromised, and the long-term private key never touches the bulk data. This is a design pattern worth internalising: use asymmetric cryptography to solve key distribution, and use symmetric cryptography to do the actual work.

The practical lesson for anyone building a system is that key distribution is where the invisible complexity lives. You can pick a perfectly good cipher and still ship an insecure product if your key management is sloppy — keys emailed in plaintext, keys stored in source code, keys shared between environments, keys that never rotate. When you design a system, ask early: who generates the key, how does it reach the other party, how is it stored at rest, how is it rotated, and how is it destroyed? If any of those answers is 'we will figure it out later', that is where the breach will come from.

## 中文

每一種密碼最終都歸結到一個尷尬的事實：雙方必須先共享某個秘密，才能秘密地通訊。AES 或 ChaCha20 的數學不是難點；難點在於如何把同一條 256 位元金鑰送到兩部機器上，而不讓竊聽者看到。這就是為何密碼學的歷史，本質上是一部金鑰分發史。在電子時代之前，政府靠可信的信差和密碼本解決：一個外交郵袋裝滿一次性密碼本頁面，由專人保管，按時間表更換，洩漏時銷毀。這種做法的問題不在於會失敗，而在於它隨需要通訊的人數線性膨脹。如果十個大使館各自需要與其他每個大使館建立私密通道，你就需要四十五套不同的金鑰，而每一套都是實物，可以被偷、被拍照，或遺留在計程車裡。

值得停下來想一想規模問題。對於 n 個需要兩兩秘密通訊的參與者，不同金鑰的數量是 n(n-1)/2，呈二次增長。一家有 1,000 名員工、需要兩兩通道的公司，大約需要 50 萬條金鑰。這正是公鑰密碼學推倒的組合牆：有了非對稱金鑰，每一方公開一條公鑰、保留一條私鑰，任何人都可以向任何其他人發起安全通道，而無需事先共享秘密。這才是 Diffie-Hellman 和 RSA 的真正價值——不是它們加密更快（它們比對稱密碼慢得多），而是它們把二次的金鑰分發問題壓縮成線性。

但非對稱密碼學並沒有消除問題，只是把它搬了家。現在的問題變成：你怎麼知道標記為「bank.example」的公鑰真的屬於你的銀行，而不是一個攔截了連線的冒充者？這就是憑證和憑證授權機構的角色，而這本身又是一個金鑰分發問題——你必須信任作業系統或瀏覽器中預先植入的根憑證，而這些根憑證是由廠商透過軟體更新分發的。換句話說，信任最終落在少量預先共享的秘密（根 CA 公鑰）上，而這些秘密隨你的裝置一起出貨。信任鏈很長，但不是無限的；它終止於你親手安裝、或你信任的人為你安裝的東西。

實務上，大多數系統採用混合方式：緩慢的非對稱交換建立一條短命的對稱會話金鑰，而大量資料則用這條快速的對稱金鑰加密。這正是 TLS 的做法，會話金鑰只存活幾分鐘或幾小時，而不是幾年。好處是：如果會話金鑰洩漏，只有該次會話被攻破，長期私鑰從不接觸大量資料。這是一個值得內化的設計模式：用非對稱密碼學解決金鑰分發，用對稱密碼學做實際工作。

對任何建構系統的人來說，實用的教訓是：金鑰分發才是隱形複雜性所在。你可以選一個完美的密碼，卻仍然交付一個不安全的產品，如果你的金鑰管理馬虎——金鑰以明文電郵、金鑰寫在原始碼裡、金鑰在環境之間共用、金鑰從不輪換。設計系統時要及早問：誰產生金鑰、金鑰如何到達對方、靜態時如何儲存、如何輪換、如何銷毀？如果其中任何一個答案是「我們之後再想」，那就是洩漏會發生的地方。

## Key Takeaway

Asymmetric cryptography does not abolish the shared-secret problem; it shrinks it from a quadratic key-distribution nightmare into a small set of root-of-trust secrets that must be bootstrapped out of band.

## Related Concepts
- Public Key Infrastructure
- Certificate Authorities

## Diagram
```mermaid
flowchart TD
    A[Need Secret Communication] --> B[Share Secret Key First]
    B --> C[Physical Couriers and Codebooks]
    C --> D[Keys Grow Quadratic]
    D --> E[Combinatorial Wall]
    E --> F[Public Key Cryptography]
    F --> G[Problem Relocated]
    G --> H[Trust Public Key Ownership]
```
