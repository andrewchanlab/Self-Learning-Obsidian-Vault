---
title: "2026-12-12 - Radius Server - Learning Point 145"
tags:
  - learning
  - radius-server
created: 2026-12-12
---

# The Identifier Byte: Demultiplexing Many Logins on One Socket

## English

A RADIUS server typically listens on a single UDP socket on port 1812. Yet at any moment it may be handling dozens or hundreds of in-flight authentications from the same NAS, interleaved with each other. How does the server know which reply belongs to which request? The answer is a single byte: the Identifier field, which the client chooses and the server must echo back unchanged. It is the RADIUS equivalent of a transaction ID, and it is the only thing that lets a stateless UDP server match a response to a question.

Because the field is one byte, a client can have at most 256 distinct identifiers in flight to a given server at once. That sounds generous, but consider a busy wireless controller handling thousands of EAP logins per minute. The controller must allocate identifiers carefully, and it must not reuse an identifier while a reply for the previous use is still outstanding — otherwise a late reply to the old request could be mistaken for the reply to the new one. Implementations typically keep a table of 256 slots, each tagged with the destination server, the time the request was sent, and the state needed to interpret the reply.

The server's side is simpler. The identifier is opaque; the server copies it from request to reply and does not care what it means. It does not use it to look up session state, because RADIUS servers are stateless between packets by design — any state needed to interpret a reply (for example, an EAP conversation) is carried in the State attribute, not in the identifier. This separation is deliberate: it means the identifier is purely a client-side demultiplexing tool, and the server can answer requests from many clients on one socket without confusion because each reply is addressed to the source IP and port of the request that carried that identifier.

There is a subtle trap here. If two different NAS devices behind the same NAT happen to send requests with the same identifier to the same server, and the NAT rewrites them to appear from the same source port, the server's replies will both go back to the same address — and the NAS that receives the wrong reply will see an identifier that does not match any outstanding request and drop it. This is one reason NAT between a NAS and a RADIUS server is discouraged; RADIUS identifies a client by IP address, and any layer that rewrites source addresses can break the identifier matching.

For operators, the identifier is a debugging aid. When you capture traffic you can follow a single login by tracking its identifier from Access-Request to Access-Accept or Access-Challenge, which is far easier than reading every packet. When you see a NAS retransmitting, the retransmissions will usually reuse the same identifier (they are the same request), so you can count them. And when a NAS reports 'unexpected response' in its logs, it usually means it received a reply whose identifier did not match anything it was waiting for — a sign of duplicate requests, a stale reply from a retransmission that arrived after the NAS gave up, or a misbehaving proxy that rewrote identifiers on the way back.

## 中文

一臺 RADIUS 伺服器通常只在 UDP 連線埠 1812 上監聽一個 socket。然而在任何時刻，它可能正在處理來自同一臺 NAS 的數十或數百個進行中的認證，彼此交錯。伺服器怎麼知道哪個回應對應哪個請求？答案是一個位元組：Identifier（識別碼）欄位，由客戶端選擇，伺服器必須原封不動地回傳。它是 RADIUS 相當於交易 ID 的東西，也是讓無狀態的 UDP 伺服器能把回應與問題配對的唯一機制。

因為這個欄位只有一個位元組，客戶端對某個特定伺服器最多隻能同時有 256 個不同的識別碼在進行中。聽起來很寬裕，但想想一臺忙碌的無線控制器每分鐘處理數千個 EAP 登入。控制器必須小心分配識別碼，而且在前一次使用的回應還沒回來之前，不能重複使用同一個識別碼——否則對舊請求的遲到回應可能會被誤認為對新請求的回應。實作通常會維護一個 256 格的表，每一格標記目的地伺服器、請求送出的時間，以及解讀回應所需的狀態。

伺服器那一邊比較簡單。識別碼是不透明的；伺服器把它從請求複製到回應，並不在乎它的意義。它不用識別碼來查詢工作階段狀態，因為 RADIUS 伺服器在封包之間是無狀態的——解讀回應所需的任何狀態（例如 EAP 對話）都放在 State 屬性中，而不是識別碼裡。這種分離是刻意的：意思是識別碼純粹是客戶端的多工工具，而伺服器可以在一個 socket 上回答來自許多客戶端的請求而不混淆，因為每個回應都送回攜帶該識別碼的請求的來源 IP 與連線埠。

這裡有一個微妙的陷阱。如果同一臺 NAT 後面的兩臺不同 NAS 碰巧送出相同識別碼的請求給同一臺伺服器，而 NAT 把它們改寫成看起來來自同一個來源連線埠，伺服器的兩個回應都會回到同一個位址——而收到錯誤回應的 NAS 會看到一個不符合任何進行中請求的識別碼，然後把它丟掉。這是為什麼不鼓勵在 NAS 與 RADIUS 伺服器之間使用 NAT 的原因之一；RADIUS 用 IP 位址識別客戶端，任何改寫來源位址的層都可能破壞識別碼的配對。

對維運人員來說，識別碼是偵錯的幫手。當你擷取流量時，你可以追蹤單一登入的識別碼，從 Access-Request 一路跟到 Access-Accept 或 Access-Challenge，這比讀每一個封包容易得多。當你看到 NAS 在重傳時，重傳通常會重複使用同一個識別碼（它們是同一個請求），所以你可以數次數。而當 NAS 在日誌中回報「非預期的回應」時，通常表示它收到了一個識別碼不符合任何它正在等待的請求的回應——這是重複請求、NAS 放棄後才到達的過期重傳回應，或是在回程上改寫了識別碼的異常代理的徵兆。

## Key Takeaway

The one-byte Identifier is RADIUS's only demultiplexing key, capping in-flight requests per client-server pair at 256 and making NAT between NAS and server a hazard.

## Related Concepts
- Request/response matching
- NAT and RADIUS client identity

## Diagram
```mermaid
flowchart TD
    A[NAS Client] --> B[Allocate Identifier Byte]
    B --> C[Send Request On UDP 1812]
    C --> D[Server Single Socket]
    D --> E[Copy Identifier Unchanged]
    E --> F[Reply To Source IP And Port]
    F --> G[Client Matches Identifier Slot]
    G --> H[Interpret Reply State]
```
