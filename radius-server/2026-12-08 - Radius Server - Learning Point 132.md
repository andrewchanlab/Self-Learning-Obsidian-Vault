---
title: "2026-12-08 - Radius Server - Learning Point 132"
tags:
  - learning
  - radius-server
created: 2026-12-08
---

# The Outer Identity and the Privacy Leak You Did Not Notice

## English

When EAP is tunneled inside TLS — as with PEAP or EAP-TTLS — the supplicant first sends an outer identity in cleartext, before the encrypted tunnel exists. That outer identity usually looks like 'anonymous@example.com' or 'user@realm', and it is carried in the EAP-Response/Identity message, which the NAS forwards inside a RADIUS EAP-Message attribute. Because RADIUS itself does not encrypt payloads (only the password field and a few attributes are protected), anyone who can observe the NAS-to-server link — or the wireless medium, in the case of 802.1X over Wi-Fi — can read that outer identity. It is not a secret, and it was never designed to be one.

The inner identity, sent after the TLS tunnel is established, is the real username. This is the whole point of tunneling: the supplicant proves who it is to the server inside an encrypted channel, so the network never sees the actual username on the wire. The outer identity exists only so the server can decide which realm or policy to route the request to. In a well-designed deployment, the outer identity is either a fixed placeholder ('anonymous') or a realm-only hint ('@staff.example.com'), never the real username.

But here is the leak that surprises people: even when the outer identity is anonymised, other attributes in the Access-Request still describe the user. Calling-Station-Id carries the MAC address of the supplicant. NAS-Port-Id and NAS-Port-Type identify the physical or virtual port. Framed-IP-Address or a DHCP hint may be present. The User-Name attribute may be the anonymous placeholder, but the rest of the packet is a fingerprint. An observer who sees the same MAC address repeatedly can build a presence log: when a device arrived, how long it stayed, which access point it used. That is a privacy problem even though no username was ever leaked.

A useful way to think about it: the outer identity is the envelope, the inner identity is the letter. Tunneling encrypts the letter but leaves the envelope readable. The envelope still has a stamp, a postmark, and a return address. If the goal is to hide who is logging in, you have to think about the envelope's metadata too — the MAC address, the timing, the location — not just the username field.

In practice, defending against this means several things. First, configure supplicants to send an anonymous outer identity, and configure the server to accept it and use the inner identity for the actual lookup. Second, be aware that MAC randomisation on modern phones reduces but does not eliminate the fingerprint. Third, if the NAS-to-server link crosses an untrusted network, use RadSec (RADIUS over TLS) so the whole packet, including the MAC address and outer identity, is encrypted end to end. Fourth, remember that logs on the server side reconstruct the full picture anyway — the privacy question is not just what is on the wire but who has access to the logs afterwards.

## 中文

當 EAP 被包喺 TLS 隧道入面——好似 PEAP 或者 EAP-TTLS 咁——supplicant 首先會喺加密隧道建立之前，用明文送出一個 outer identity。呢個 outer identity 通常長成「anonymous@example.com」或者「user@realm」，佢係放喺 EAP-Response/Identity 訊息入面，由 NAS 轉發喺一個 RADIUS EAP-Message 屬性入面。因為 RADIUS 本身唔會加密 payload（只有密碼欄位同少數屬性有保護），任何可以觀察 NAS 去伺服器嗰段 link 嘅人——或者喺 Wi-Fi 上做 802.1X 時嘅無線媒介——都可以讀到嗰個 outer identity。佢唔係秘密，亦從來冇設計成秘密。

Inner identity 係喺 TLS 隧道建立之後先至送出，佢先至係真正嘅使用者名稱。呢個就係隧道嘅重點：supplicant 喺一條加密 channel 入面同伺服器證明自己係邊個，所以網路喺線路上永遠見唔到真正嘅使用者名稱。Outer identity 存在嘅唯一目的，就係等伺服器可以決定將個請求路由去邊個 realm 或者邊套政策。喺設計良好嘅部署入面，outer identity 要麼係一個固定嘅佔位符（「anonymous」），要麼係一個只有 realm 嘅提示（「@staff.example.com」），永遠都唔會係真正嘅使用者名稱。

但係有個令人意外嘅洩漏位：就算 outer identity 已經匿名化，Access-Request 入面其他屬性依然描述緊個使用者。Calling-Station-Id 帶住 supplicant 嘅 MAC 位址。NAS-Port-Id 同 NAS-Port-Type 辨識實體或者虛擬 port。Framed-IP-Address 或者 DHCP 提示可能都會出現。User-Name 屬性可能係匿名佔位符，但封包其餘部分就係一個指紋。一個觀察者如果重複見到同一個 MAC 位址，就可以建立一個出勤紀錄：部裝置幾時到、留咗幾耐、用邊個接入點。呢個係私隱問題，即使從來冇洩漏過使用者名稱。

一個好用嘅思考方式：outer identity 係信封，inner identity 係封信。隧道加密咗封信，但個信封仍然係讀得到嘅。個信封上面仲有郵票、郵戳同回郵地址。如果目標係隱藏邊個登入緊，你就要連信封嘅 metadata 都諗埋——MAC 位址、時間、位置——唔止係使用者名稱嗰個欄位。

實際上，防禦呢個問題有幾件事要做。第一，設定 supplicant 送出匿名 outer identity，並設定伺服器接受佢、用 inner identity 去做真正嘅查詢。第二，要意識到現代手機嘅 MAC 隨機化會減少但唔會消除指紋。第三，如果 NAS 去伺服器嗰段 link 橫跨一個唔可信嘅網路，就用 RadSec（RADIUS over TLS），咁成個封包，包括 MAC 位址同 outer identity，都會端對端加密。第四，記住伺服器端嘅 log 無論如何都會重構返成幅圖——私隱問題唔止係線路上有咩，仲有之後邊個有權睇啲 log。

## Key Takeaway

Tunneling hides the inner identity but leaves the outer identity and surrounding attributes readable, so real privacy requires anonymised outer identities, MAC randomisation, and RadSec on untrusted links.

## Related Concepts
- EAP-TTLS and PEAP
- Calling-Station-Id fingerprinting

## Diagram
```mermaid
flowchart TD
    A[Supplicant starts EAP] --> B[Outer Identity sent in clear]
    B --> C[NAS forwards EAP Message in RADIUS]
    C --> D[Observer reads outer identity and attributes]
    D --> E[TLS tunnel established]
    E --> F[Inner Identity real username inside tunnel]
    D --> G[Calling Station Id MAC logged]
    G --> H[Presence log built from repeated MAC]
```
