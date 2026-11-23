---
title: "2026-11-20 - Radius Server - Learning Point 77"
tags:
  - learning
  - radius-server
created: 2026-11-20
---

# Why RADIUS Answers Differently on the Second Try: Statelessness and the Session Cache

## English

RADIUS is often described as a stateless protocol, and in the narrow sense that is true: every Access-Request is a self-contained datagram, and the server does not need to remember the previous packet to answer the next one. But real deployments quietly break that purity. Step-up authentication, EAP conversations, and Simultaneous-Use counting all need the server to remember something between one packet and the next. The trick is that RADIUS keeps this memory out of the protocol and inside the server, using a session cache keyed by attributes like User-Name, NAS-IP-Address, NAS-Port, and Calling-Station-Id. When the second Access-Request arrives, the server looks up the session, not the packet's history.

Think of it like a barista who does not remember your face, but does keep a ticket with your order number. The ticket is the cache entry; the order number is the composite key derived from attributes. If the key changes between packets — say the NAS rewrites the User-Name to add a realm, or the Calling-Station-Id format shifts between firmware versions — the lookup misses, and the server treats the second request as a brand new user. This is one of the most common causes of mysterious behaviour where a login works once and then fails on retry, or where a step-up challenge is issued twice in a row.

In FreeRADIUS the cache is usually implemented as a table in a SQL backend (radacct or a custom session table) or as the built-in `cache` module, which stores entries in memory and can expire them by TTL. The `Simultaneous-Use` check is a classic example: on Access-Request the server counts active sessions for that user, compares against a limit, and either returns Access-Accept or a reject. On Accounting-Stop it decrements. The state lives in the database, not in the protocol, and the protocol is happy because it never had to carry it.

This design has consequences. First, a restart of the RADIUS server can lose in-memory cache entries, so any deployment that relies on them for security decisions should back them with durable storage. Second, load balancers that spread requests across multiple RADIUS servers must either use sticky sessions or a shared cache — otherwise the second packet lands on a server that has never seen the first. Third, the cache key must be stable across the whole authentication flow. If it is not, you get a class of bugs that look like protocol failures but are really cache misses.

The lesson is that RADIUS is stateless at the wire level but stateful at the deployment level, and the state is your responsibility. When you design a login flow that spans multiple packets, ask explicitly: what is the key, where is the store, what is the TTL, and what happens if the store is empty? If you can answer those four questions, you can build step-up, session limits, and EAP without surprises. If you cannot, you are relying on a cache you do not control.

## 中文

RADIUS 常被形容為無狀態協定，狹義上這是對的：每個 Access-Request 都是自成一體的資料包，伺服器不必記住上一個封包就能回應下一個。但真實部署會悄悄破壞這種純粹性。逐步提升認證（step-up）、EAP 對話，以及 Simultaneous-Use 計數，都需要伺服器在封包與封包之間記住某些東西。巧妙之處在於，RADIUS 把這份記憶放在協定之外、伺服器之內，用一個 session 快取來儲存，鍵值由 User-Name、NAS-IP-Address、NAS-Port、Calling-Station-Id 等屬性組合而成。第二個 Access-Request 到達時，伺服器查的是 session，而不是封包的歷史。

打個比方：咖啡師不記得你的臉，但會保留一張寫著你訂單號碼的單子。單子就是快取條目；訂單號碼就是由屬性推匯出來的複合鍵。如果鍵在兩個封包之間變了——例如 NAS 在 User-Name 加上 realm、或 Calling-Station-Id 的格式隨韌體版本改變——查詢就會落空，伺服器會把第二個請求當成全新使用者。這是「第一次登入成功、重試卻失敗」或「step-up 挑戰連續發出兩次」這類神秘行為最常見的成因之一。

在 FreeRADIUS 裡，快取通常實作成 SQL 後端的一張表（radacct 或自訂 session 表），或使用內建的 `cache` 模組，把條目存在記憶體中並可依 TTL 過期。`Simultaneous-Use` 檢查是經典例子：Access-Request 時伺服器數一數該使用者目前的活躍 session、與上限比較，然後回 Access-Accept 或拒絕；Accounting-Stop 時遞減。狀態活在資料庫裡，不在協定裡，而協定樂得輕鬆，因為它從來不需要攜帶這些狀態。

這個設計有幾個後果。第一，RADIUS 伺服器重啟可能遺失記憶體中的快取條目，所以任何靠它做安全決策的部署都應該用持久儲存作後盾。第二，把請求分散到多臺 RADIUS 伺服器的負載平衡器，必須使用 sticky session 或共享快取——否則第二個封包會落到從未見過第一個封包的伺服器上。第三，快取鍵必須在整個認證流程中保持穩定；若不穩定，就會出現一批看起來像協定故障、實際上只是快取落空的 bug。

教訓是：RADIUS 線上路層面無狀態，但在部署層面有狀態，而這份狀態是你的責任。當你設計一個跨多個封包的登入流程時，請明確自問：鍵是什麼、存在哪裡、TTL 多長、儲存空了會怎樣？這四個問題答得出來，你就能安全地實作 step-up、session 上限與 EAP；答不出來，你就是在依賴一個自己無法控制的快取。

## Key Takeaway

RADIUS is stateless on the wire but stateful in practice, and the session cache keyed by NAS attributes is where that state lives — design it deliberately or debug it forever.

## Related Concepts
- Simultaneous-Use session counting
- Sticky sessions and shared cache in RADIUS load balancing

## Diagram
```mermaid
flowchart TD
    A[First Access Request] --> B[Build Composite Key]
    B --> C[Lookup Session Cache]
    C --> D[Cache Hit]
    C --> E[Cache Miss]
    D --> F[Continue Session Step Up]
    E --> G[Treat As New User]
    F --> H[Second Access Request]
    G --> H
    H --> B
```
