---
title: "2026-12-15 - StreamLit - Learning Point 149"
tags:
  - learning
  - streamlit
created: 2026-12-15
---

# Streamlit Behind a Load Balancer: Sticky Sessions, WebSocket Affinity, and Scaling Out

## English

Streamlit is not a stateless HTTP app in the usual sense. Once the page loads, the browser opens a long-lived WebSocket connection to the server, and all subsequent interaction — widget changes, reruns, deltas — travels over that single connection to a specific Python process that holds your session state in memory. That design is what makes the script model feel instant, and it is also what makes horizontal scaling surprisingly awkward. If you put two replicas behind a load balancer, a user's WebSocket must land on the same replica for the whole session, or their session state vanishes mid-interaction.

The practical implication is that you need session affinity (often called sticky sessions) at the load balancer. For HTTP-only proxies this is usually cookie-based affinity; for WebSocket connections you need the balancer to honour the upgrade request and keep the TCP connection pinned to one backend. Many managed platforms do this automatically, but many do not, and the failure mode is nasty — but not the one people usually imagine. Widget interactions and reruns travel over the same WebSocket to the process that owns the session, so a rerun is never routed to a fresh process. What actually breaks without affinity is the HTTP-served content: media files (`MediaFileStorageError: Bad filename`) and file uploads, because those requests carry no session context and can land on another replica. If your app works locally and misbehaves in production, check affinity for your media and uploads before you check your code.

Even with perfect affinity, replicas do not share memory. Each process has its own `st.session_state`, its own `st.cache_data` and `st.cache_resource` contents, and its own module globals. So a user who reconnects after a network blip may land on a different replica and find a blank session; a cache warmed by one user is cold for the next if they hit a different process. Cache warming therefore does not scale for free — either accept per-replica caches, or move the expensive shared state into an external store such as Redis or a database and keep the Streamlit process thin.

Reconnects deserve their own attention. The browser client attempts to re-establish the WebSocket when the connection drops, and Streamlit has a session identity mechanism so a reconnect can be associated with the previous session rather than starting fresh. But that identity lives in the server process that owns the session; if the reconnect is routed elsewhere, the old session is orphaned and eventually garbage-collected, and the user is effectively new. Short idle timeouts at the proxy make this more likely, so keep proxy read timeouts comfortably longer than your expected idle period and make sure the heartbeat is not being killed by an aggressive timeout.

Finally, remember that a single Streamlit process is not a single user. Multiple sessions run concurrently inside one process, sharing memory and CPU, and each session's script runs in its own script thread while the server thread runs the ASGI server. A long blocking call therefore stalls that session (and competes for the GIL) rather than blocking the event loop's ability to serve everyone else. Scaling out with more replicas is one answer; making the script non-blocking, or isolating heavy work into fragments and background tasks, is the other. The two levers are independent, and most production incidents come from fixing only one of them.

## 中文

Streamlit 唔係一般意義上嘅無狀態 HTTP 應用。頁面載入之後，瀏覽器會向伺服器開一條長壽嘅 WebSocket 連線，之後所有互動——元件改動、rerun、delta——都經呢條單一連線傳去一個特定嘅 Python 行程，而你嘅 session state 就住喺嗰個行程嘅記憶體入面。呢個設計令指令碼模型感覺即時，同時亦令水平擴充套件出奇地棘手。如果你將兩個副本放喺負載平衡器後面，使用者嘅 WebSocket 必須喺整個 session 內都落喺同一個副本，否則佢嘅 session state 會喺互動中途消失。

實際含意係：你需要在負載平衡器層面做 session affinity（通常叫 sticky sessions）。純 HTTP 代理通常用基於 cookie 嘅親和性；對於 WebSocket 連線，你需要平衡器尊重 upgrade 請求，並將該條 TCP 連線釘死喺同一個後端。好多託管平臺會自動做，但好多都唔會，而失敗模式相當難查——但唔係大家通常想像嗰個。元件互動同 rerun 都經同一條 WebSocket 送到擁有該 session 嘅行程，所以 rerun 唔會被路由到一個全新行程。真正冇親和性就會壞嘅，係以 HTTP 提供的內容：媒體檔案（`MediaFileStorageError: Bad filename`）同檔案上傳，因為呢啲請求冇帶 session 脈絡，可能落到另一個副本。如果應用喺本機正常、喺生產環境就唔對，先檢查媒體同上傳嘅親和性，再檢查你嘅程式碼。

即使親和性完美，副本之間都唔會共用記憶體。每個行程有自己嘅 `st.session_state`、自己嘅 `st.cache_data` 同 `st.cache_resource` 內容、自己嘅模組全域變數。所以一個使用者喺網路抖動後重連，可能落喺另一個副本而發現 session 空白；一個使用者暖起嘅快取，下一個使用者如果打到另一個行程就係凍嘅。因此快取預熱唔會免費擴充套件——要嘛接受每個副本各自嘅快取，要嘛將昂貴嘅共用狀態搬去外部儲存（例如 Redis 或資料庫），令 Streamlit 行程保持薄身。

重連值得另外留意。連線中斷時瀏覽器客戶端會嘗試重建 WebSocket，而 Streamlit 有 session 身分機制，令重連可以同之前嘅 session 關聯，而唔係由零開始。但嗰個身分住喺擁有該 session 嘅伺服器行程入面；如果重連被路由去其他地方，舊 session 就會變成孤兒並最終被回收，使用者實際上就係新使用者。代理層嘅短閒置逾時會令呢件事更常發生，所以代理嘅讀取逾時要明顯長過你預期嘅閒置時間，並確保心跳唔會被過於積極嘅逾時殺死。

最後，記住一個 Streamlit 行程唔等於一個使用者。多個 session 會喺同一個行程內並行，共用記憶體同 CPU；每個 session 嘅指令碼各自喺自己嘅 script thread 執行，而伺服器 thread 負責行 ASGI 伺服器。所以一個長時間阻塞呼叫，卡住嘅係嗰個 session（並且同其他執行緒爭 GIL），而唔係阻塞事件迴圈服務其他人。用更多副本擴充套件係一個答案；令指令碼非阻塞、或者將重工作隔離到 fragment 同背景任務，係另一個。兩個槓桿互相獨立，而大部分生產事故都係因為只修好其中一個。

## Key Takeaway

Because Streamlit pins each session to a single in-memory Python process over a WebSocket, scaling out requires sticky sessions at the proxy and an explicit decision about where shared cache and state actually live.

## Related Concepts
- WebSocket transport layer
- Session identity and reconnects

## Diagram
```mermaid
flowchart TD
A[Browser Loads Page] --> B[Load Balancer]
B --> C[Replica One Process]
B --> D[Replica Two Process]
C --> E[WebSocket Pinned]
D --> F[Session State In Memory]
E --> G[Widget Rerun Same Process]
G --> H[State Preserved]
F --> H
```
