---
title: "2026-12-11 - Radius Server - Learning Point 141"
tags:
  - learning
  - radius-server
created: 2026-12-11
---

# The Shared Secret Is Per-Hop, Not End-to-End: Trust in a Proxy Chain

## English

One of the most common mental mistakes about RADIUS is to imagine that the shared secret between the NAS and the server protects the whole conversation from end to end. It does not. The shared secret is a per-hop secret: it protects the message between exactly two parties, the client and the server that share that string. When a RADIUS request passes through a proxy, the chain looks like NAS → proxy A → proxy B → home server, and each arrow has its own shared secret. The NAS and proxy A share one string, proxy A and proxy B share another, and proxy B and the home server share a third. None of these parties necessarily knows the others' secrets, and that is by design.

This per-hop model has real consequences. Consider the User-Password attribute, which is encrypted using the shared secret and the Request Authenticator. When proxy A receives the request, it must be able to read or at least forward it, but if it re-encrypts the password for the next hop, it must know the plaintext, which means the proxy has to decrypt the password using the first hop's secret. In practice, proxies often do exactly that: they decrypt, re-encrypt, and forward. That means every proxy in the chain is a point where the user's credentials exist in cleartext in memory, and every proxy must be trusted as much as the home server. This is why many organisations avoid credential-carrying proxies and instead use EAP methods where the credentials are protected inside TLS, because then the proxy sees only opaque EAP payloads and cannot read the inner authentication.

Even when credentials are protected, the per-hop model shapes what the protocol can prove. The Message-Authenticator attribute, which is an HMAC over the packet, is computed with the shared secret of the hop that created it. A proxy that modifies attributes must recompute the Message-Authenticator with its own secret, and the receiving party can only verify it against the secret it shares with the sender. So the home server can verify that proxy B sent the packet intact, but it cannot verify what the NAS originally sent. The chain of custody is a chain of trust, and each link vouches only for its own integrity. If an attacker compromises one proxy, they can forge packets to the next hop without the home server ever knowing.

There is also a privacy dimension. Because each hop decrypts and re-encrypts, a proxy can see every attribute in the request and reply, including things like Calling-Station-Id (the MAC address), NAS-Identifier, and the outer User-Name. If the proxy is operated by a different organisation, such as an eduroam roaming partner or a guest Wi-Fi aggregator, that organisation sees metadata about every login it forwards. The protocol does not have a way to hide this from a proxy, because the proxy must be able to route on the realm and must be able to rewrite attributes if needed. This is why roaming federations publish detailed policy about what proxies may log and how long they may keep it.

The practical lesson is to think of RADIUS trust as a series of hops, not a tunnel. When you design a proxy tier, ask who shares which secret with whom, what each hop can see, and what happens if one hop is compromised. When you troubleshoot a proxy, remember that a failure at any hop is invisible to the others, and the diagnostic you see at the home server may be a rewritten version of what the NAS actually sent. And when you choose between PAP-in-RADIUS and EAP, remember that the per-hop model is the reason EAP is preferred across trust boundaries: it moves the secret that matters into a TLS tunnel that proxies cannot open.

## 中文

關於 RADIUS 最常見的心智錯誤之一，是以為 NAS 和伺服器之間的 shared secret 會端到端保護整個對話。它不會。shared secret 是逐跳（per-hop）的秘密：它只保護剛好兩個共享那串字元的當事人之間的訊息。當一個 RADIUS 請求穿過 proxy，鏈條看起來像 NAS → proxy A → proxy B → home server，而每一個箭頭都有自己的 shared secret。NAS 和 proxy A 共享一串，proxy A 和 proxy B 共享另一串，proxy B 和 home server 共享第三串。這些當事人不一定知道別人的秘密，而這是刻意設計的。

這個逐跳模型有真實的後果。想想 User-Password attribute，它是用 shared secret 和 Request Authenticator 加密的。當 proxy A 收到請求，它必須能讀取、或至少轉送，但如果它要為下一跳重新加密密碼，它就必須知道明文，也就是 proxy 必須用第一跳的 secret 解密密碼。實務上 proxy 往往就是這麼做：解密、重新加密、轉送。這意味著鏈條上每一個 proxy 都是使用者憑證以明文存在記憶體裡的點，每一個 proxy 都必須被信任到和 home server 一樣的程度。這就是為什麼許多組織避免使用會攜帶憑證的 proxy，改用憑證被保護在 TLS 裡的 EAP 方法，因為這樣 proxy 只看到不透明的 EAP payload，讀不到內層認證。

即使憑證受到保護，逐跳模型仍然塑造了協定能證明什麼。Message-Authenticator attribute 是對封包做的 HMAC，用建立它的那一跳的 shared secret 計算。修改 attributes 的 proxy 必須用自己的 secret 重新計算 Message-Authenticator，而接收方只能用它和寄件者共享的 secret 來驗證。所以 home server 能驗證 proxy B 完整送出了封包，但它無法驗證 NAS 原本送了什麼。保管鏈就是信任鏈，每一環只為自己的完整性背書。如果攻擊者攻陷了某個 proxy，他們就能對下一跳偽造封包，而 home server 永遠不會知道。

還有一個隱私面向。因為每一跳都解密再重新加密，proxy 能看到請求和回覆裡的每一個 attribute，包括 Calling-Station-Id（MAC 位址）、NAS-Identifier、外層 User-Name 之類的東西。如果 proxy 由另一個組織營運，例如 eduroam 漫遊夥伴或訪客 Wi-Fi 聚合商，那個組織就會看到它轉送的每一次登入的中繼資料。協定沒有辦法對 proxy 隱藏這些，因為 proxy 必須能依 realm 路由，也必須能在需要時改寫 attributes。這就是為什麼漫遊聯盟會公佈詳細政策，規定 proxy 可以記錄什麼、可以保留多久。

實務教訓是把 RADIUS 信任想成一連串的跳，而不是一條隧道。設計 proxy 層時，要問誰和誰共享哪個 secret、每一跳能看到什麼、某一跳被攻陷會怎樣。排查 proxy 時，要記得任何一跳的失敗對其他跳都是隱形的，而你在 home server 看到的診斷，可能是 NAS 原本送出內容的改寫版。而在 PAP-in-RADIUS 和 EAP 之間做選擇時，要記得逐跳模型正是跨信任邊界偏好 EAP 的原因：它把真正重要的秘密搬進 proxy 打不開的 TLS 隧道裡。

## Key Takeaway

The RADIUS shared secret protects only one hop at a time, so every proxy in a chain is a trust boundary that can read, rewrite, or forge what passes through it.

## Related Concepts
- Proxy-State attribute
- EAP tunneled methods

## Diagram
```mermaid
flowchart TD
    NAS[NAS] --> PA[Proxy A]
    PA --> PB[Proxy B]
    PB --> HS[Home Server]
    NAS -- secret1 --> PA
    PA -- secret2 --> PB
    PB -- secret3 --> HS
    PA --> DEC[Decrypts password]
    DEC --> REENC[Reencrypts for next hop]
    REENC --> PB
    PA --> TRUST[Proxy must be trusted]
    TRUST --> HS
```
