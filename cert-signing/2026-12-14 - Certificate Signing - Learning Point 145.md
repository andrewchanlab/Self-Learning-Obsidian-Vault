---
title: "2026-12-14 - Certificate Signing - Learning Point 145"
tags:
  - learning
  - cert-signing
created: 2026-12-14
---

# The Verifier's Budget: Why Checking a Signature Is Cheap and Checking Everything Else Is Not

## English

Verifying a certificate signature is one of the cheapest operations in a TLS handshake. An ECDSA P-256 verification takes on the order of a fraction of a millisecond on modern hardware; an RSA-2048 verification is also fast, because the public exponent is small. Hashing the TBS bytes is likewise trivial. Yet a full certificate check involves far more than math: walking the chain, matching hostnames, checking validity windows against the local clock, applying name constraints, consulting revocation data (or deciding not to), and enforcing policy about which roots are trusted for which purposes. Each of those steps costs time, network access, or both — and verifiers have a budget.

This budget is why real-world verification is full of shortcuts that are not cryptographic. OCSP (Online Certificate Status Protocol) requires a network round trip to the CA's responder, which adds latency to every handshake; OCSP stapling moves that cost to the server, which fetches a signed status response and attaches it. CRLs (Certificate Revocation Lists) can be megabytes in size and are often cached for hours. Some clients, notably browsers, have historically treated certain revocation failures as soft-fail — if the responder is unreachable, the connection proceeds. That is a policy choice, not a mathematical one, and it means a perfectly valid signature can sail through while the revocation check quietly did nothing.

Hostname verification is another place where the budget matters. Matching a SAN entry against the name the client asked for is not a simple string comparison: wildcards have rules (a single label, not a partial match), IDNs require punycode normalisation, and trailing dots or case differences need handling. Getting this wrong is a classic source of security bugs, but getting it right is also more work than it looks. The verifier has to decide how strict to be, and different client libraries have historically disagreed on edge cases.

Chain building itself is a search problem. The client is given some set of certificates and must find a path to a trusted root, respecting basic constraints, path length constraints, and name constraints along the way. In most cases the path is obvious because the server sent the right intermediates in the right order. But when the chain is incomplete or ambiguous, the verifier must try alternatives, and some implementations give up faster than others. This is why the same certificate bundle can work in one browser and fail in another.

The lesson is that 'the certificate is valid' is shorthand for 'this particular verifier, with its particular budget and policy, decided to accept it.' That decision depends on time, network reachability, local configuration, and the client's tolerance for ambiguity. Understanding the budget helps you predict which failures you will actually see in the wild — and why a signature that is mathematically perfect can still be rejected, or worse, accepted when it should not be.

## 中文

驗證憑證簽章，是整個 TLS 握手之中最便宜的操作之一。在現代硬件上，一次 ECDSA P-256 驗證只需不到一毫秒的一小部分；RSA-2048 驗證也很快，因為公開指數很小。對 TBS 位元組做雜湊也同樣微不足道。但完整的憑證檢查遠不止數學：要走憑證鏈、比對主機名、用本機時鐘檢查有效期、套用名稱約束、查詢撤銷資料（或決定不查），還要執行「哪些根憑證可用於哪些用途」的政策。每一步都要花時間、要網絡，或者兩者都要——而驗證方是有預算的。

正因為這個預算，真實世界的驗證充滿了「非密碼學」的捷徑。OCSP（線上憑證狀態協定）要向 CA 的 responder 做一次網絡往返，令每次握手都增加延遲；OCSP stapling 把這個成本轉移到伺服器，由伺服器預先取得已簽署的狀態回應並附上。CRL（憑證撤銷清單）可以大到數 MB，而且通常快取數小時。有些客戶端（尤其是瀏覽器）歷史上把某些撤銷查詢失敗當作 soft-fail——responder 連不上就照樣連線。這是政策選擇，不是數學選擇；也就是說，一個數學上完美的簽章可以順利過關，而撤銷檢查其實悄悄甚麼都沒做。

主機名驗證是另一個預算敏感的地方。把 SAN 條目與客戶端要求的名稱比對，並不是簡單的字串比較：萬用字元有規則（只匹配一個標籤，不能部分匹配）、IDN 需要 punycode 正規化、尾隨點與大小寫差異都要處理。做錯是經典的安全漏洞來源，但做對也比看起來費工。驗證方要決定有多嚴格，而不同客戶端函式庫在邊界情況上歷來就有分歧。

建鏈本身是一個搜尋問題。客戶端拿到一組憑證，要在尊重 basic constraints、path length constraints、name constraints 的前提下，找出一條通往受信任根憑證的路徑。大多數情況下路徑很明顯，因為伺服器已按正確次序送出中繼憑證。但當鏈不完整或有歧義時，驗證方要嘗試替代路徑，而某些實作會比其他的更早放棄。這就是為甚麼同一份憑證組合，在一個瀏覽器能用、在另一個卻失敗。

教訓是：「憑證有效」只是簡寫，完整意思是「這個特定的驗證方，帶著它特定的預算與政策，決定接受它」。這個決定取決於時間、網絡可達性、本機設定，以及客戶端對歧義的容忍度。理解這個預算，有助你預測在真實世界會見到哪些失敗——以及為甚麼一個數學上完美的簽章仍然可能被拒，甚至更糟：在本應拒絕時被接受。

## Key Takeaway

Signature math is cheap; everything else a verifier must do costs time and policy, which is why identical certificates succeed or fail depending on the client.

## Related Concepts
- OCSP Stapling
- Path Building and Chain Construction

## Diagram
```mermaid
flowchart TD
    A[Client Starts Handshake] --> B[Verify Certificate Signature]
    B --> C[Hash TBS Bytes]
    C --> D[Walk Chain]
    D --> E[Match Hostname]
    E --> F[Check Validity Window]
    F --> G[Check Revocation]
    G --> H[Enforce Trust Policy]
    G -->|soft fail| H
```
