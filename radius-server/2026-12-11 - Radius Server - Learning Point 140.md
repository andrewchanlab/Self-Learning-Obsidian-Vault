---
title: "2026-12-11 - Radius Server - Learning Point 140"
tags:
  - learning
  - radius-server
created: 2026-12-11
---

# The Request That Never Arrives Intact: MTU, Fragmentation, and EAP Over UDP

## English

RADIUS rides on UDP, and that choice has a very concrete consequence: the protocol has a hard ceiling on how big a single packet can be. The Length field in the RADIUS header is two octets, so the theoretical maximum is 65535 bytes, but in practice the limit is far smaller because the packet must fit inside an IP datagram that must fit inside a link-layer frame. If a switch's RADIUS client and the server sit on the same Ethernet segment with a 1500-byte MTU, the usable RADIUS payload is roughly 1500 minus the IP header (20 bytes) minus the UDP header (8 bytes), so around 1472 bytes. Anything larger must be fragmented at the IP layer, and IP fragmentation is exactly where many RADIUS deployments quietly break.

Why does size matter so much? Because EAP authentication conversations are carried inside RADIUS as a sequence of EAP-Message attributes. A TLS handshake for PEAP or EAP-TTLS includes certificate chains, and a server certificate plus intermediate certificates can easily be several kilobytes. The supplicant and server are supposed to negotiate a TLS record size that fits, but bugs and misconfigurations exist, and older supplicants sometimes emit records that produce RADIUS packets larger than the path MTU. When that happens, the packet gets fragmented, and any middlebox that drops fragments, or any NAT device that reassembles badly, or any firewall that only inspects the first fragment, will silently discard part of the conversation. The user sees a login that hangs and then times out with no useful error.

A second subtlety is that RADIUS itself does not fragment at the application layer. Unlike some protocols, there is no RADIUS-level chunking or reassembly; if a packet is too big for the path, IP has to do the work, and IP fragmentation over UDP is unreliable on the modern internet. Many operators therefore deliberately cap the EAP fragment size on the server, using options like fragment_size in FreeRADIUS's EAP module, so that no RADIUS packet ever exceeds a safe size. The tradeoff is more round trips: smaller fragments mean more packets, more latency, and more chances for something to go wrong, but fewer catastrophic failures.

A useful mental model is to think of RADIUS packets as postcards rather than letters. A postcard has a fixed maximum size, and if you try to write more, the postal system either returns it or splits it into pieces that may or may not arrive together. The shared secret and the Message-Authenticator protect the content, but they cannot protect the delivery. So when a login fails with no clear reason, checking the MTU and the EAP fragment size is one of the first things a network engineer should do, right alongside checking the shared secret and the certificate.

In practice, this is why so many deployment guides tell you to keep the RADIUS path simple: a single L2 segment, no NAT, no aggressive firewalls between the NAS and the server. It is also why RadSec, which runs RADIUS over TCP and TLS, is attractive for EAP-heavy environments, because TCP handles segmentation and retransmission properly and removes the MTU guessing game. The protocol itself did not change; only the transport underneath it did, and that change is often the difference between a login that works reliably and one that fails once a week for no apparent reason.

## 中文

RADIUS 跑在 UDP 之上，這個選擇有一個非常具體的後果：協定對單一封包的大小有硬性上限。RADIUS 表頭裡的 Length 欄位是兩個 octet，所以理論最大值是 65535 bytes，但實務上限制遠比這小，因為封包必須塞進一個 IP datagram，而 IP datagram 又必須塞進一個 link-layer frame。如果交換機的 RADIUS client 和伺服器在同一個乙太網段、MTU 是 1500 bytes，那麼可用的 RADIUS payload 大約是 1500 減去 IP 表頭（20 bytes）再減去 UDP 表頭（8 bytes），也就是大約 1472 bytes。任何更大的東西都必須在 IP 層被分段，而 IP 分段正是許多 RADIUS 部署悄悄壞掉的地方。

為什麼大小這麼重要？因為 EAP 認證對話是以一連串 EAP-Message attributes 的形式塞在 RADIUS 裡傳送的。PEAP 或 EAP-TTLS 的 TLS handshake 包含憑證鏈，而一張伺服器憑證加上中繼憑證輕易就能有好幾 KB。supplicant 和伺服器本來應該協商出一個塞得進去的 TLS record 大小，但 bug 和設定錯誤是存在的，較舊的 supplicant 有時會送出產生超過 path MTU 的 RADIUS 封包的 record。一旦發生，封包就會被分段，而任何會丟棄分段的 middlebox、任何重組不當的 NAT 裝置、任何只檢查第一個分段的防火牆，都會無聲無息地丟掉對話的一部分。使用者看到的是一個卡住、然後逾時、而且沒有任何有用錯誤訊息的登入。

第二個微妙之處是 RADIUS 本身並不在應用層做分段。和某些協定不同，RADIUS 沒有自己的 chunking 或 reassembly；如果封包對路徑來說太大，就得靠 IP 來處理，而 UDP 上的 IP 分段在現代網際網路上並不可靠。因此許多維運者會刻意在伺服器上限制 EAP 分段大小，例如用 FreeRADIUS EAP 模組裡的 fragment_size 選項，讓任何 RADIUS 封包都不會超過安全大小。代價是更多 round trip：分段越小代表封包越多、延遲越高、出錯機會越多，但災難性失敗越少。

一個好用的心智模型是把 RADIUS 封包想成明信片而不是信件。明信片有固定的最大尺寸，如果你想寫更多，郵政系統要嘛退回、要嘛把它拆成好幾片，而這些碎片不一定會一起到達。shared secret 和 Message-Authenticator 保護的是內容，但它們保護不了投遞。所以當登入失敗又沒有清楚原因時，檢查 MTU 和 EAP 分段大小，是網路工程師應該最先做的事之一，和檢查 shared secret、檢查憑證並列。

實務上，這就是為什麼那麼多部署指南叫你讓 RADIUS 路徑保持簡單：單一 L2 網段、沒有 NAT、NAS 和伺服器之間沒有積極的防火牆。這也是為什麼 RadSec（把 RADIUS 跑在 TCP 和 TLS 上）對 EAP 密集的環境很有吸引力，因為 TCP 會正確處理分段和重傳，把 MTU 猜謎遊戲整個拿掉。協定本身沒有變，變的只是底下的 transport，而這個改變往往就是「登入穩定可用」和「每週莫名失敗一次」之間的差別。

## Key Takeaway

RADIUS packets must fit inside a single IP datagram, so oversized EAP conversations get fragmented and silently dropped by middleboxes unless you cap the EAP fragment size or move to RadSec.

## Related Concepts
- EAP-Message attribute
- Path MTU discovery

## Diagram
```mermaid
flowchart TD
    A[EAP TLS Handshake] --> B[Large RADIUS Packet]
    B --> C[Exceeds Path MTU]
    C --> D[IP Fragmentation]
    D --> E[Middlebox Drops Fragments]
    E --> F[Partial Conversation Lost]
    F --> G[Login Hangs]
    G --> H[Timeout No Error]
```
