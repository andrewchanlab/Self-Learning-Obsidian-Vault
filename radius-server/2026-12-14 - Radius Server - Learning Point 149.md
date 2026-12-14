---
title: "2026-12-14 - Radius Server - Learning Point 149"
tags:
  - learning
  - radius-server
created: 2026-12-14
---

# The Port You Never Noticed: NAS-Port-Id, Port Numbers, and the Physical Topology RADIUS Reconstructs

## English

RADIUS has several attributes that describe *which door* a user came through, and they are easy to confuse. NAS-Port (attribute 5) is a 32-bit integer the NAS assigns to the physical or logical port: on a switch it is usually the ifIndex, on a wireless controller it is often a session counter. NAS-Port-Id (attribute 87) is a free-form string meant for humans and for policy, such as "GigabitEthernet1/0/12" or "AP-Floor3-Slot2". NAS-Port-Type (attribute 61) is an enumerated value describing the *kind* of port: Ethernet, Wireless-IEEE-802.11, Virtual, Async, and so on. A typical authorization policy reads all three: match NAS-Port-Type to distinguish wired from wireless, use NAS-Port-Id to pick a VLAN or Filter-Id for a specific switch port, and use NAS-Port as a stable numeric key for accounting and correlation.

The subtlety is that these attributes are *asserted by the NAS*, not verified by the server. The RADIUS server has no independent way to know that the string "GigabitEthernet1/0/12" really corresponds to the cable in the wall. If an attacker can compromise the NAS or spoof its shared secret, they can lie about the port. This is why the shared secret is per-hop and per-device: the trust in NAS-Port-Id is exactly the trust you place in that switch. In a proxy chain, the original NAS-Port-Id is normally preserved, but a proxy can rewrite it, and a rewrite is invisible to the downstream server unless you log both values.

Operationally, NAS-Port-Id is what lets you build a *map* of the network from AAA data alone. If every switch reports a consistent naming convention, you can join RADIUS accounting records with your asset inventory and answer questions like "which wall jack did this laptop plug into at 14:03?" That is enormously useful for incident response: a compromised account's session can be traced to a specific physical location. It also makes VLAN assignment auditable, because the Filter-Id or Tunnel-Private-Group-Id in the reply can be tied back to a named port.

The trap is inconsistency. Vendors differ on whether NAS-Port-Id includes the stack member, whether it uses long or short interface names, and whether it is stable across reboots. A policy that hard-codes "Gi1/0/12" will silently stop matching after an IOS upgrade renames the interface. The robust approach is to treat NAS-Port-Id as a lookup key into a maintained inventory, not as a literal string in the policy, and to alert when a NAS sends a port identifier the inventory has never seen.

Finally, remember the asymmetry: NAS-Port-Type is an enum with a fixed IANA registry, so it is safe to branch on numerically, while NAS-Port-Id is opaque text. Parse it defensively, never assume it is unique across NASes (it is only unique per NAS), and always pair it with NAS-Identifier or NAS-IP-Address when you store it. The combination (NAS-Identifier, NAS-Port) is the closest thing RADIUS has to a globally unique port identity.

## 中文

RADIUS 有幾個屬性用來描述使用者是從「哪一扇門」進來的，它們很容易混淆。NAS-Port（屬性 5）是 NAS 指派給實體或邏輯埠的 32 位元整數：在交換器上通常是 ifIndex，在無線控制器上往往是連線計數器。NAS-Port-Id（屬性 87）則是人類可讀的自由格式字串，例如「GigabitEthernet1/0/12」或「AP-Floor3-Slot2」。NAS-Port-Type（屬性 61）是列舉值，描述埠的「種類」：Ethernet、Wireless-IEEE-802.11、Virtual、Async 等等。典型的授權政策會同時讀取三者：用 NAS-Port-Type 區分有線與無線，用 NAS-Port-Id 為特定交換器埠挑選 VLAN 或 Filter-Id，並用 NAS-Port 作為會計與關聯的穩定數值鍵。

微妙之處在於，這些屬性是由 NAS「宣稱」的，伺服器並不驗證。RADIUS 伺服器沒有獨立方法確認「GigabitEthernet1/0/12」真的對應牆上那條線。若攻擊者能入侵 NAS 或偽造其共享金鑰，就能對埠撒謊。這正是共享金鑰必須逐跳、逐裝置的原因：你對 NAS-Port-Id 的信任，恰好等於你對那臺交換器的信任。在代理鏈中，原始 NAS-Port-Id 通常會被保留，但代理可以改寫它，而除非你同時記錄兩個值，否則下游伺服器看不到改寫。

在營運上，NAS-Port-Id 正是讓你單靠 AAA 資料就能繪製網路地圖的關鍵。若每臺交換器都回報一致的命名慣例，你就能把 RADIUS 會計紀錄與資產清冊串接起來，回答「這臺筆電在 14:03 插進了哪個牆座？」這對事件應變極有價值：遭入侵帳號的連線可被追蹤到具體實體位置。它也讓 VLAN 指派可稽核，因為回覆中的 Filter-Id 或 Tunnel-Private-Group-Id 可以回推到具名埠。

陷阱在於不一致。各廠商對 NAS-Port-Id 是否包含堆疊成員、使用長或短介面名稱、以及是否跨重啟穩定，做法都不同。把「Gi1/0/12」寫死在政策裡，會在 IOS 升級改名後無聲地停止匹配。穩健做法是把 NAS-Port-Id 當成查詢已維護清冊的鍵，而非政策中的字面字串，並在 NAS 送出清冊從未見過的埠識別碼時告警。

最後記住這種不對稱：NAS-Port-Type 是 IANA 註冊的固定列舉，可安全地以數值分支；NAS-Port-Id 則是不透明文字。要防禦性地解析它，絕不假設它跨 NAS 唯一（它只在單一 NAS 內唯一），儲存時永遠搭配 NAS-Identifier 或 NAS-IP-Address。組合（NAS-Identifier, NAS-Port）是 RADIUS 最接近全域唯一埠身分的東西。

## Key Takeaway

NAS-Port-Id is a human-readable string the NAS asserts about which physical port a session arrived on, and its trustworthiness is exactly the trustworthiness of that NAS.

## Related Concepts
- NAS-Port-Type enumeration
- Asset inventory correlation from AAA data

## Diagram
```mermaid
flowchart TD
    A[Client Device] --> B[Network Access Server]
    B --> C[RADIUS Attributes]
    C --> D[NAS Port Type]
    C --> E[NAS Port Id]
    C --> F[NAS Port]
    D --> G[Policy Decision]
    E --> G
    F --> H[Accounting Map]
    G --> I[Access Granted]
    H --> I
```
