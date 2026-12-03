---
title: "2026-11-30 - Radius Server - Learning Point 110"
tags:
  - learning
  - radius-server
created: 2026-11-30
---

# The Proxy Chain and the Hop-by-Hop Trust Model

## English

RADIUS rarely runs as a single box talking directly to a NAS. In real deployments there is often a chain: the NAS talks to a local relay, the relay forwards to a regional proxy, the proxy forwards to a home server that actually holds the credentials. Each hop is a separate trust relationship with its own shared secret, and crucially, each hop re-signs the packet it forwards. This is why the Response Authenticator a proxy sends back to the NAS is computed with the proxy's secret, not the home server's. The NAS never sees the home server's secret and never verifies the home server's signature. It only trusts its immediate neighbour. Think of it like a chain of couriers: each one hands the parcel to the next with a fresh wax seal, and the recipient only checks the seal of the person who actually handed it over. If one courier is compromised, the attacker can forge anything to the next hop down the chain, but not to hops above it.

This hop-by-hop design has practical consequences that surprise people. First, end-to-end integrity between the original NAS and the final authentication server does not exist in plain RADIUS. A malicious or misconfigured proxy in the middle can rewrite attributes, strip Reply-Message, change a Filter-Id, or even convert a Reject into an Accept as far as the NAS is concerned. The Message-Authenticator attribute helps here, because it is computed over the whole packet including the shared secret of the hop that last touched it, so tampering by a third party who does not know the secret is detectable. But a legitimate hop that knows its own secret can still alter the packet and re-sign it cleanly. The only real defence against a hostile proxy is to trust the proxy itself, or to use RadSec, where TLS provides end-to-end integrity across hops that tunnel rather than terminate.

Another consequence is that Proxy-State attributes accumulate along the path. Each proxy that forwards a request appends its own Proxy-State value before sending, and each proxy that receives a reply strips its own value before forwarding back. This is how a reply finds its way home when a single proxy multiplexes many upstream servers. If a proxy crashes and restarts, its in-memory mapping may be lost, and replies can arrive at the wrong place or be dropped. This is one reason why proxies should be stateless where possible: the Proxy-State attribute carries the routing memory, so the proxy does not need to keep a session table, only to faithfully echo back what it added.

A final angle is failure semantics across the chain. When the home server is unreachable from the proxy, the proxy has to decide whether to fail, retry another home server, or synthesise an Access-Reject. The NAS, unaware of the chain, just sees a timeout or a reject. Debugging a chain failure means walking the hops in order: check the NAS-to-proxy leg with radclient against the proxy's secret, then the proxy-to-home leg with radclient against the home secret, and only then look at policy. A common mistake is to test only against the home server and conclude everything is fine, while the proxy has a stale secret or a broken realm rule.

## 中文

RADIUS 極少以單一主機直接與 NAS 對話的方式執行。在真實部署中，通常存在一條鏈：NAS 與本地中繼對話，中繼轉發至區域代理，代理再轉發至真正持有憑證的歸屬伺服器。每一跳都是一段獨立的信任關係，各自擁有共享金鑰；而且關鍵在於，每一跳都會重新簽署它所轉發的封包。這就是為何代理回傳給 NAS 的 Response Authenticator 是用代理自己的金鑰計算，而非歸屬伺服器的金鑰。NAS 從未見過歸屬伺服器的金鑰，也從不驗證歸屬伺服器的簽章；它只信任緊鄰的鄰居。可以想像成快遞接力：每位快遞員把包裹交給下一位時，都重新蓋上自己的火漆印，而收件人只檢查親手交付那位的印章。若某一環節被攻破，攻擊者可以向下遊任何一跳偽造，但無法向上遊偽造。

這種逐跳設計帶來一些令人意外的實際後果。第一，在純 RADIUS 中，原始 NAS 與最終認證伺服器之間不存在端到端的完整性。中間一個惡意或設定錯誤的代理，可以改寫屬性、剝除 Reply-Message、更改 Filter-Id，甚至就 NAS 所見而言，把 Reject 轉成 Accept。Message-Authenticator 屬性在此有幫助，因為它覆蓋整個封包並包含最後觸碰該封包那一跳的共享金鑰，因此不知金鑰的第三方竄改可被偵測。但一個知道自身金鑰的合法跳，仍可乾淨地改寫並重新簽署。對抗敵意代理的唯一真正防線，是信任該代理本身，或採用 RadSec——在該模式下，TLS 為隧道式（而非終止式）的跨跳連線提供端到端完整性。

另一個後果是 Proxy-State 屬性會沿路徑累積。每個轉發請求的代理，在送出前附加自己的 Proxy-State 值；每個收到回應的代理，在轉發回去前剝除自己的值。這就是當單一代理多工服務多個上游伺服器時，回應如何找到回家的路。若代理崩潰後重啟，其記憶體中的對應表可能遺失，回應可能送錯地方或被丟棄。這也是代理應盡量無狀態的原因之一：路由記憶由 Proxy-State 屬性承載，代理不需維護會話表，只需忠實回傳它所附加的內容。

最後一個角度是整條鏈的失敗語意。當代理無法觸及歸屬伺服器時，它必須決定是失敗、重試另一臺歸屬伺服器，還是合成一個 Access-Reject。不知情的 NAS 只看到逾時或拒絕。除錯鏈式失敗意味著按順序走訪各跳：先用 radclient 以代理的金鑰測試 NAS 到代理這一段，再以歸屬伺服器的金鑰測試代理到歸屬這一段，最後才看政策。常見錯誤是隻對歸屬伺服器測試便斷定一切正常，而代理其實有著過期的金鑰或損壞的 realm 規則。

## Key Takeaway

Plain RADIUS offers only hop-by-hop integrity, so each proxy in a chain is a trust anchor you must vet, and debugging means testing every leg separately.

## Related Concepts
- Proxy-State attribute
- RadSec end-to-end integrity

## Diagram
```mermaid
flowchart TD
    A[Client Device] --> B[NAS]
    B --> C[Local Relay]
    C --> D[Regional Proxy]
    D --> E[Home Server]
    E --> D
    D --> C
    C --> B
    B --> A
    F[Attacker at Proxy] --> D
    D --> G[Rewritten Packet]
    G --> C
```
