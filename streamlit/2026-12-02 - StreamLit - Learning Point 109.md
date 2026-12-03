---
title: "2026-12-02 - StreamLit - Learning Point 109"
tags:
  - learning
  - streamlit
created: 2026-12-02
---

# Streamlit's Session Identity: Cookies, Reconnects, and What Counts as the Same User

## English

A Streamlit app distinguishes users not by login but by a session identifier, and understanding how that identifier is created and maintained explains a whole class of confusing behaviours. When a browser first connects, the server assigns a session ID and the frontend keeps it; on reconnect, the browser presents the ID and the server attempts to resume the existing session, including its `st.session_state`. This is why refreshing the page in a normal browser usually preserves your widget values and session state, while opening the same URL in a new incognito window gives you a completely fresh session with empty state.

The mechanism is a combination of the WebSocket connection and, depending on configuration and version, a browser-side token. Because Streamlit is not a cookie-based authentication framework, it does not by default tie sessions to an identity you control. Two people on the same machine using the same browser profile may share a session; two tabs in the same browser may or may not, depending on how the frontend handles the session token. This is not a bug but a consequence of Streamlit being designed for internal tools and data apps where the perimeter is the network, not the app.

The practical implication is that `st.session_state` is not a security boundary. If you store a user's role or a tenant ID in session state, you are trusting that the session cannot be spoofed or shared. For anything sensitive, you need an explicit authentication layer — typically an OAuth proxy, a reverse-proxy auth header, or a third-party auth component — and you should treat session state as a cache of already-authorised facts, not as the authorisation itself.

Reconnection behaviour is the other half of the story. When the WebSocket drops and reconnects within the grace period, the session resumes and the user barely notices. When the grace period expires, the session is torn down and a new one is created; session state is gone, cached resources may be released, and the user is effectively a new visitor. This is why long-running apps behind aggressive proxies sometimes 'lose' state: the proxy is killing idle WebSockets and the client is reconnecting into a fresh session.

Designing around this means being explicit about what must survive a reconnect. Anything that must persist — a saved report, a user preference — belongs in a real store (a database, a file, an external service), not in `st.session_state`. Session state is for the lifetime of an interaction, and the interaction's lifetime is defined by the transport, not by you.

## 中文

Streamlit 應用分辨用戶唔係靠登入，而係靠一個工作階段識別碼；明白呢個識別碼點樣產生同維持，就可以解釋一整類令人困惑嘅行為。當瀏覽器第一次連線，伺服器會指派一個工作階段 ID，前端會保存佢；重連嗰陣，瀏覽器會出示呢個 ID，伺服器就嘗試恢復現有嘅工作階段，包括佢嘅 `st.session_state`。呢個就係為何喺正常瀏覽器重新載入頁面通常會保留你嘅組件值同工作階段狀態，而喺新嘅無痕視窗開啟同一個 URL 就會得到一個全新、狀態空白嘅工作階段。

呢個機制係 WebSocket 連線同（視乎設定同版本）瀏覽器端 token 嘅組合。因為 Streamlit 唔係一個基於 cookie 嘅認證框架，佢預設唔會將工作階段綁定到一個你控制嘅身份。同一部機器上面用同一個瀏覽器設定檔嘅兩個人可能共用一個工作階段；同一個瀏覽器嘅兩個分頁可能共用，亦可能唔共用，視乎前端點處理工作階段 token。呢個唔係 bug，而係 Streamlit 被設計成內部工具同數據應用嘅後果——佢嘅安全邊界係網絡，而唔係應用本身。

實際含意就係，`st.session_state` 唔係一個安全邊界。如果你喺工作階段狀態入面儲存用戶角色或者租戶 ID，你就係信任呢個工作階段唔會被偽造或者共用。對於任何敏感嘅嘢，你需要一個明確嘅認證層——通常係 OAuth 代理、反向代理認證標頭，或者第三方認證組件——而你應該將工作階段狀態視為「已授權事實」嘅快取，而唔係授權本身。

重連行為就係故事嘅另一半。當 WebSocket 斷咗並喺寬限期內重連，工作階段會恢復，用戶幾乎察覺唔到。當寬限期屆滿，工作階段就會被拆解並建立一個新嘅；工作階段狀態消失、快取資源可能被釋放，用戶實際上就係一個新訪客。呢個就係為何喺進取嘅代理後面嘅長時間執行應用有時會「失去」狀態：代理殺咗閒置嘅 WebSocket，而客戶端就重連到一個全新嘅工作階段。

圍繞呢點設計，就係要明確講出咩必須喺重連之後仍然存在。任何必須持久嘅嘢——一份已儲存嘅報告、一個用戶偏好——都應該放喺真正嘅儲存（資料庫、檔案、外部服務），而唔係 `st.session_state`。工作階段狀態係為一次互動嘅壽命而設，而互動嘅壽命係由傳輸層定義，唔係由你定義。

## Key Takeaway

Streamlit identifies users by session ID over the WebSocket, not by login, so session state is an interaction cache and never an authorisation boundary.

## Related Concepts
- Session resume and grace period
- Reverse-proxy authentication

## Diagram
```mermaid
flowchart TD
    A[Browser Connects] --> B[Server Assigns Session ID]
    B --> C[Frontend Keeps Session ID]
    C --> D[Refresh or Reconnect]
    D --> E[Browser Presents Session ID]
    E --> F[Server Resumes Session State]
    D --> G[New Incognito Window]
    G --> H[Fresh Empty Session]
```
