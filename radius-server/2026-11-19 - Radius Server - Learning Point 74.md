---
title: "2026-11-19 - Radius Server - Learning Point 74"
tags:
  - learning
  - radius-server
created: 2026-11-19
---

# The Identifier Field and Request Pipelining: How One UDP Socket Tracks Many Logins

## English

Every RADIUS packet carries a one-byte Identifier field, and that single octet is the only thing tying a reply to its request. A NAS that has fifty supplicants authenticating at the same moment does not open fifty sockets; it sends all fifty Access-Requests from the same source port to the same server port, and the server answers each one with the same Identifier it received. When the reply comes back, the NAS matches it to the outstanding request by the pair (source IP, source port, Identifier) — plus the shared secret, which lets it verify the Response Authenticator was actually computed over that request. This is why the Identifier is not decorative: it is a demultiplexing key, and the protocol only gives you 256 of them.

The practical consequence is a per-source-port ceiling rather than a hard limit. RFC 2865 §2.5 notes that a NAS needing more than 256 IDs for outstanding requests MAY use additional source ports and track IDs per source port, 'This allows up to 16 million or so outstanding requests at one time to a single server.' So 256 is the number of Identifier *values per source port*, not a cap on in-flight requests to one server. Within one source port the Identifier wraps from 255 back to 0, and a server that receives a duplicate Identifier from the same client before the first exchange has completed should treat it as a retransmission, not a new request.

This is also why the shared secret quietly participates in demultiplexing. The Response Authenticator is a hash over the response packet with the request's Authenticator mixed in, so a client can reject a reply whose Identifier matches but whose cryptographic binding does not. Without that check, an attacker who could guess or observe Identifiers might inject a forged Access-Accept. The Identifier alone is not a security control — it is a routing label — but it is bound to the request by the secret, so the two work together.

A useful analogy: think of the Identifier as the ticket number at a busy deli counter. The counter does not need your name; it needs the number to hand you the right sandwich. If two customers hold ticket 47 at once, the counter has a problem. RADIUS has the same problem, and it solves it by making clients throttle rather than by inventing a bigger number.

When you debug a busy deployment, watch for Identifier exhaustion symptoms: logins that succeed on a quiet network but time out during a rush, or a NAS that shows a growing queue of pending requests. Raising timeouts does not fix this; reducing the number of concurrent requests per client, or spreading clients across more servers, does. It is one of the few places where a single byte of the protocol shapes your capacity planning.

## 中文

每一個 RADIUS 封包都帶有一個一位元組的 Identifier 欄位，而這一個位元組，就是唯一把請求和回應綁在一起的東西。一部同時有五十個使用者端正在認證的 NAS，不會開五十個 socket；它會從同一個來源埠、送到同一個伺服器埠，而伺服器會用收到的那個 Identifier 回覆。回應回來時，NAS 用（來源 IP、來源埠、Identifier）這組三元組把回應對應到尚未完成的請求——再加上共享金鑰，讓它能驗證 Response Authenticator 確實是針對那個請求計算出來的。這就是為何 Identifier 不是裝飾品：它是解多工（demultiplexing）的鍵，而協定只給你 256 個。

實務上的後果是「每個來源埠」的容量上限，而不是硬性總上限。RFC 2865 §2.5 指出：若 NAS 需要超過 256 個 ID 來處理在途請求，可以（MAY）使用額外的來源埠，並逐埠追蹤 ID——「This allows up to 16 million or so outstanding requests at one time to a single server.」所以 256 是**每個來源埠**的 Identifier 取值數，而不是對單一伺服器在途請求的總上限。在同一個來源埠之內，Identifier 從 255 繞回 0，而伺服器若在第一個交換完成前，從同一使用者端收到重複的 Identifier，應該把它當成重傳，而不是新請求。

這也是共享金鑰默默參與解多工的原因。Response Authenticator 是對回應封包做雜湊、並把請求的 Authenticator 混進去算出來的，所以使用者端可以拒絕一個 Identifier 對得上、但密碼學繫結對不上的回應。沒有這個檢查，能猜中或觀察到 Identifier 的攻擊者，就可能注入偽造的 Access-Accept。Identifier 本身不是安全控制——它是路由標籤——但它透過金鑰與請求綁在一起，兩者協同運作。

一個好用的類比：把 Identifier 想成繁忙熟食店櫃檯的號碼牌。櫃檯不需要你的名字，它需要號碼才能把對的三明治交給你。如果兩位客人同時拿著 47 號，櫃檯就出問題了。RADIUS 有同樣的問題，而它的解法是讓使用者端節流，而不是發明一個更大的號碼。

除錯繁忙部署時，要留意 Identifier 耗盡的徵兆：在安靜網路上會成功的登入，在尖峰時卻逾時；或者 NAS 顯示待處理請求的佇列不斷增長。調高逾時不會解決這件事；減少每個使用者端的並行請求數，或把使用者端分散到更多伺服器，才會。這是協定中少數幾個「一個位元組就能左右容量規劃」的地方。

## Key Takeaway

The one-byte Identifier is RADIUS's demultiplexing key; a NAS can have at most 256 outstanding requests per source port to a server, and RFC 2865 allows additional source ports to scale that to roughly 16 million outstanding requests.

## Related Concepts
- Retransmission and duplicate detection
- RADIUS client failover and dead detection

## Diagram
```mermaid
flowchart TD
    A[NAS sends many Access Requests] --> B[Same source IP and port]
    B --> C[Each request gets Identifier 0 to 255]
    C --> D[Server replies with same Identifier]
    D --> E[NAS matches by IP port Identifier]
    E --> F[Shared secret verifies Response Authenticator]
    F --> G[Reply accepted or rejected]
    C --> H[More than 256 per source port: use extra source ports per RFC 2865 2.5]
```
