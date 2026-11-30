---
title: "2026-11-26 - MCP - Learning Point 97"
tags:
  - learning
  - mcp
created: 2026-11-26
---

# Ambient Context: When the Server Pushes Instead of Waiting to Be Asked

## English

Most of the time an MCP server is passive: the model asks, the server answers. But MCP also gives servers a way to nudge the conversation from their own side, and the shape of that nudge matters a great deal. The clearest example is resource subscriptions. A client can tell a server it is interested in a particular resource URI, and when that resource changes, the server sends a notification down the wire — something like a notification saying that resource at that URI has been updated. The model does not get the new content automatically; the host receives the notification and decides what to do with it, which might mean re-reading the resource, ignoring it, or surfacing a hint to the user. That distinction is the whole point: notifications are signals, not payloads. They say 'something changed,' not 'here is the new thing.'

There is a second, quieter form of ambient context: server-initiated logging and progress messages. A server can emit log messages at different severity levels and progress updates tied to a progress token the client supplied. These are not part of the model's context at all unless the host chooses to forward them. In practice this is where a lot of the interesting design work lives. If your server emits a log line every time it touches a file, and the host is configured to surface those lines, you have quietly turned your server into a running commentary on the model's behaviour. That can be enormously useful for debugging and enormously noisy for the user.

The design tension is between freshness and control. A resource that changes every second — a stock ticker, a build status, a live document being edited by three people — is a poor fit for a pull-only model, because the model would have to poll, and polling burns tokens and latency. Subscriptions fix that. But they also mean the server can inject state into the conversation at moments the user did not anticipate. A well-behaved server therefore treats subscriptions as a contract: it only notifies for resources the client explicitly subscribed to, it coalesces rapid changes rather than firing a notification per byte, and it lets the client unsubscribe cleanly when interest fades.

A useful analogy is a newsroom. The reporter (the model) can go ask questions any time. But the wire service (the server) also pushes bulletins: 'market moved,' 'source called back.' The editor (the host) decides which bulletins reach the reporter's desk and which get filed away. If the wire service pushed every scrap of paper it received, the reporter would never finish a sentence. Good MCP servers behave like a disciplined wire service: they push rarely, push meaningfully, and never assume the push will be read.

Practically, when you build a server, ask yourself three questions about every notification you plan to emit. First, is this something the client asked to know about, or something I decided it should know? Second, if the client ignores this notification entirely, does my server still behave correctly? Third, am I sending a signal or smuggling a payload? If your notification contains the actual data the model needs, you have probably mis-designed it — the model should fetch the resource explicitly so the host can apply its own filtering, caching, and consent rules. Notifications that respect these boundaries make a server feel alive without making it feel intrusive.

## 中文

大多數時候，MCP 伺服器都是被動的：模型問，伺服器答。但 MCP 也讓伺服器可以從自己那一邊輕推對話，而這個「推」的形態非常重要。最清楚的例子是資源訂閱（resource subscriptions）。客戶端可以告訴伺服器它對某個資源 URI 有興趣，當該資源變更時，伺服器會沿著連線送出通知——例如一則說某個 URI 的資源已更新的通知。模型不會自動收到新內容；主機（host）收到通知後自行決定怎樣處理，可能是重新讀取該資源、忽略它，或向使用者提示。這個區別正是重點：通知是訊號，不是載荷。它們說的是「有東西變了」，而不是「這就是新的東西」。

還有第二種較安靜的環境脈絡：伺服器主動發出的日誌與進度訊息。伺服器可以按不同嚴重程度發出日誌訊息，也可以針對客戶端提供的進度權杖（progress token）發出進度更新。除非主機選擇轉發，否則這些東西根本不會進入模型的脈絡。實務上，很多有趣的設計工作就在這裡。如果你的伺服器每次碰一個檔案就發一行日誌，而主機又被設定成把這些行顯示出來，你就悄悄地把伺服器變成了對模型行為的即時旁白。這對除錯極有用，對使用者則可能極吵。

設計上的張力在於「新鮮度」與「控制權」之間。一個每秒都在變的資源——股價跳動、建置狀態、三個人同時編輯的文件——不適合純拉取（pull）模式，因為模型得輪詢，而輪詢會燒掉權杖與延遲。訂閱正好解決這點。但訂閱也意味著伺服器可以在使用者沒預期的時刻把狀態注入對話。因此行為良好的伺服器會把訂閱當成契約：只針對客戶端明確訂閱的資源發出通知、把快速連續的變更合併而非每 byte 發一次、並在興趣消退時讓客戶端乾淨地取消訂閱。

一個有用的類比是新聞編輯室。記者（模型）隨時可以去問問題。但通訊社（伺服器）也會推送快訊：「市場異動」、「消息人士回電」。編輯（主機）決定哪些快訊送到記者桌上、哪些歸檔。如果通訊社把收到的每張紙都推過去，記者連一句話都寫不完。好的 MCP 伺服器就像有紀律的通訊社：少推、推得有意義、且從不假設推送會被讀。

實務上，當你建立伺服器時，對每一個打算發出的通知問自己三個問題。第一，這是客戶端要求知道的，還是我自己決定它應該知道的？第二，如果客戶端完全忽略這個通知，我的伺服器行為是否仍然正確？第三，我送的是訊號，還是在偷渡載荷？如果你的通知裡夾帶了模型真正需要的資料，那大概設計錯了——模型應該明確地去抓取資源，讓主機可以套用自己的過濾、快取與同意規則。尊重這些界線的通知，會讓伺服器顯得有生命，而不會顯得擾人。

## Key Takeaway

Server-initiated notifications should be treated as lightweight signals that the host may ignore, never as a back door for pushing data into the model's context.

## Related Concepts
- Resource subscriptions
- Host-side filtering

## Diagram
```mermaid
flowchart TD
    A[Client subscribes to resource URI] --> B[Server watches resource]
    B --> C{Resource changed}
    C -->|yes| D[Server sends notification signal]
    D --> E[Host receives notification]
    E --> F{Host decides}
    F -->|reread| G[Host fetches new content]
    F -->|ignore| H[No action taken]
    F -->|hint| I[Host surfaces hint to user]
```
