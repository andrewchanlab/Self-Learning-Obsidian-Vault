---
title: "2026-11-29 - Certificate Signing - Learning Point 102"
tags:
  - learning
  - cert-signing
created: 2026-11-29
---

# The Certificate the CA Signs Is Not the One Your Server Sends: Chain Assembly as a Server-Side Job

## English

When a CA signs your CSR, it hands you back exactly one thing: your end-entity certificate. It does not hand you the intermediate that signed it, and it certainly does not hand you a ready-to-serve bundle. The server's job is to assemble the chain, and this is where most real-world TLS failures are born. A browser that receives only the leaf certificate can verify the leaf's signature against an intermediate it may already know about, but many clients (notably older Android versions, some Java clients, and various embedded HTTP libraries) do not cache intermediates and will simply fail with an error like 'unable to get local issuer certificate'.

The correct configuration is to send the leaf plus every intermediate needed to reach a root the client already trusts, in order from leaf upward. The root itself is usually omitted: the client already has it in its trust store, and shipping it wastes bytes and can even cause problems if the client's copy differs. In nginx this is the ssl_certificate directive pointing at a concatenated PEM file; in Apache httpd it is SSLCertificateFile for the leaf plus SSLCertificateChainFile (older versions) or a combined file (2.4.8 and later). The order matters: leaf first, then intermediates, each PEM block one after the other.

A useful mental model is a passport and its supporting letters. The leaf is your passport, the intermediate is the embassy that issued it, and the root is the foreign ministry that recognises the embassy. You carry the passport and the embassy letter; you do not need to carry the ministry's charter because the border guard already has it. If you only carry the passport and the guard has never heard of your embassy, you are stuck at the desk.

Diagnosis is straightforward once you know what to look for. Running openssl s_client -connect host:443 -showcerts prints the chain the server actually sends; if you see only one certificate block, the server is misconfigured. Comparing that output against the chain your CA published tells you immediately whether an intermediate is missing. Many CAs now publish a 'fullchain.pem' file precisely to make this hard to get wrong, and the practical lesson is: always serve the full chain, and always verify what you are actually serving with an external tool rather than trusting your config file.

## 中文

當 CA 簽署你的 CSR 之後，它只會交回一樣東西：你的終端實體憑證（end-entity certificate，即 leaf）。它不會順便給你簽發它的那張中繼憑證（intermediate），更不會給你一個可以直接拿去用的完整鏈檔案。組裝憑證鏈是伺服器端的責任，而這正是現實世界裡大多數 TLS 故障的源頭。瀏覽器如果只收到 leaf 憑證，它可以拿自己已知的中繼憑證去驗證 leaf 的簽章；但很多客戶端（尤其是較舊的 Android 版本、部分 Java 客戶端，以及各種嵌入式 HTTP 函式庫）並不會快取中繼憑證，於是就會直接失敗，出現類似「unable to get local issuer certificate」的錯誤。

正確的設定是：送出 leaf，再加上所有能讓客戶端一路接到它已信任之根憑證的中繼憑證，順序由 leaf 往上。根憑證本身通常不用送：客戶端自己的信任儲存庫裡已經有了，多送只是浪費位元組，而且如果客戶端那份與你送的那份不同，反而可能引起問題。在 nginx 裡，這對應到 ssl_certificate 指令指向一個串接好的 PEM 檔案；在 Apache httpd 裡，則是 SSLCertificateFile 指向 leaf，再加上 SSLCertificateChainFile（舊版）或一個合併檔案（2.4.8 之後）。順序很重要：leaf 在前，然後是中繼憑證，每個 PEM 區塊一個接一個。

一個好用的心智模型是護照與其佐證文件。leaf 是你的護照，中繼憑證是簽發護照的大使館，根憑證是承認該大使館的外交部。你隨身帶著護照與大使館的信；你不需要帶著外交部的章程，因為邊境檢查官本來就有。如果你只帶護照，而檢查官從未聽過你的大使館，你就會卡在櫃檯前。

一旦知道要看什麼，診斷就很直接。執行 openssl s_client -connect host:443 -showcerts 會印出伺服器實際送出的鏈；如果你只看到一個憑證區塊，那就是伺服器設定錯了。把這個輸出跟你的 CA 公布的鏈一比對，馬上就知道是不是少了某張中繼憑證。現在很多 CA 會直接提供 fullchain.pem 這類檔案，正是為了讓人不容易出錯；實務上的教訓是：永遠送出完整鏈，而且永遠用外部工具去驗證你實際送出的東西，而不是相信你的設定檔。

## Key Takeaway

The CA signs only your leaf certificate; assembling and serving the full chain is your server's job, and missing intermediates are the most common cause of 'valid certificate but still broken' errors.

## Related Concepts
- Certificate chain assembly
- openssl s_client diagnostics

## Diagram
```mermaid
flowchart TD
    A[CA signs CSR] --> B[Returns leaf certificate only]
    B --> C[Server must assemble chain]
    C --> D[Leaf first]
    D --> E[Then intermediates]
    E --> F[Omit root]
    F --> G[Client verifies against trust store]
    G -->|success| H[Handshake completes]
    G -->|missing intermediate| I[Unable to get local issuer]
```
