---
title: "2026-12-07 - StreamLit - Learning Point 123"
tags:
  - learning
  - streamlit
created: 2026-12-07
---

# The Browser Tab Is Not the App: Multi-Tab Behaviour and Session Ambiguity

## English

Most people assume that opening a Streamlit app in a second browser tab gives them a second, independent app. It usually does not behave the way you expect. Streamlit identifies a session primarily through a session token that the frontend holds and passes to the server over the WebSocket connection. Duplicating a tab is not the same as opening a fresh page load: depending on the browser and how the tab was duplicated, the new tab may inherit or re-establish the same session token, or it may negotiate a new one. The practical consequence is that two tabs can end up sharing a single server-side session, which means they share one st.session_state dictionary and one script run context. Typing in a widget in tab A can therefore be reflected in tab B after the next rerun, and both tabs compete over the same widget state.

The mechanism behind this is that the server does not key sessions on cookies the way a conventional web framework might. The frontend JavaScript holds the session identifier and connects via WebSocket; the server maps that connection to a ScriptRunner and a session state object. If two tabs present the same identifier, the server has no reason to treat them as different people. This is why a hard refresh (a full page reload) is the reliable way to get a clean session, while duplicating a tab is a gamble.

For developers this matters in two directions. First, it makes local testing confusing: you may think you have two independent users when you actually have one, and a bug that only appears with genuinely separate state will hide from you. Second, it makes certain designs dangerous. If your app writes to a shared resource keyed on session state — a temp file, an in-memory dataframe, a cached object — two tabs sharing a session will stomp on each other in ways that look like nondeterministic bugs.

The honest mental model is: a session is a conversation between one browser context and one server-side ScriptRunner, and the browser context is not guaranteed to be isolated per tab. If you need true isolation for testing, use two different browsers, a private/incognito window, or a second machine. If you need isolation in production, do not rely on tab boundaries to enforce it; enforce it in your data layer with explicit identifiers.

A related trap is that the same user reconnecting after a network blip may or may not resume the same session depending on timing and how the client re-establishes the WebSocket. Streamlit tries to preserve the session across short reconnects, but a long disconnect can drop the session and its state entirely. Design your app so that losing session state is survivable: keep durable data in your database or in a query parameter, and treat st.session_state as a convenience cache, not a source of truth.

## 中文

多數人以為喺第二個瀏覽器分頁打開 Streamlit 應用，就會得到第二個獨立嘅 app。實際上通常唔係咁。Streamlit 主要靠前端持有、並經 WebSocket 傳去伺服器嘅 session token 去識別一個 session。複製分頁同真正重新載入頁面唔係同一回事：視乎瀏覽器同你點複製，新分頁可能繼承或者重新建立同一個 session token，亦可能協商一個新嘅。實際後果係，兩個分頁可能共用同一個伺服器端 session，即係共用同一個 st.session_state 字典同同一個腳本執行上下文。所以喺 A 分頁嘅組件打字，下一次 rerun 之後 B 分頁都可能見到，兩個分頁亦會爭用同一份組件狀態。

背後機制係：伺服器唔似傳統 web 框架咁用 cookie 去認 session。前端 JavaScript 持有 session 識別碼，經 WebSocket 連線；伺服器將嗰條連線對應到一個 ScriptRunner 同一個 session state 物件。如果兩個分頁帶住同一個識別碼，伺服器冇理由當佢哋係兩個人。所以硬刷新（完整重新載入頁面）係取得乾淨 session 嘅可靠方法，而複製分頁就係賭博。

對開發者嚟講，呢件事有兩個方向嘅影響。第一，令本地測試好混亂：你以為有兩個獨立使用者，實際上只有一個，啲只會喺真正獨立狀態下出現嘅 bug 就會避開你。第二，令某啲設計變危險。如果你嘅 app 寫入一個以 session state 為 key 嘅共享資源——暫存檔、記憶體內 dataframe、快取物件——兩個分頁共用一個 session 就會互相覆蓋，睇落似隨機 bug。

誠實嘅心智模型係：session 係一個瀏覽器上下文同一個伺服器端 ScriptRunner 之間嘅對話，而瀏覽器上下文唔保證每個分頁都隔離。如果你測試時需要真正隔離，用兩個唔同瀏覽器、無痕視窗，或者第二部機。如果生產環境需要隔離，唔好靠分頁邊界去實現，喺數據層用明確識別碼去實現。

另一個相關陷阱係：同一個使用者喺網絡中斷之後重連，可能會或者唔會恢復同一個 session，視乎時序同客戶端點重建 WebSocket。Streamlit 會嘗試喺短暫重連中保留 session，但長時間斷線可以令 session 同佢嘅狀態完全消失。設計 app 時要令失去 session state 都捱得住：持久數據放喺資料庫或者 query parameter，將 st.session_state 當成方便嘅快取，而唔係真相來源。

## Key Takeaway

A browser tab is not a guaranteed unit of isolation; treat session state as a convenience cache and keep durable data outside it.

## Related Concepts
- Streamlit's Session Identity: Cookies, Reconnects, and What Counts as the Same User
- Streamlit's Concurrency Model: What Happens When Two Users Hit Your App

## Diagram
```mermaid
flowchart TD
    A[User Opens Tab] --> B[Frontend Holds Session Token]
    B --> C[WebSocket Connect]
    C --> D[Server Maps Token To Session]
    D --> E[One Session State]
    E --> F[Tabs Share State]
    F --> G[Widget Edits Leak]
    F --> H[Shared Resource Conflicts]
```
