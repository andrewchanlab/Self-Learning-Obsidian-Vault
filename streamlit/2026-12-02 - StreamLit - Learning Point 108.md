---
title: "2026-12-02 - StreamLit - Learning Point 108"
tags:
  - learning
  - streamlit
created: 2026-12-02
---

# Streamlit's Dependency on Tornado and the WebSocket Transport Layer

## English

Streamlit's server is built on Tornado, an asynchronous Python web framework and networking library. When you run `streamlit run app.py`, Tornado starts an HTTP server that serves the static frontend assets (JavaScript, CSS, HTML) and, crucially, upgrades a connection to a WebSocket for each browser tab that connects. The WebSocket is the bidirectional pipe over which the browser sends widget events and the server pushes UI deltas. Understanding this matters because it explains several behaviours that otherwise look mysterious: why a Streamlit app needs a persistent connection rather than plain request-response, why a proxy or load balancer that strips WebSocket upgrade headers will make your app hang on a blank page, and why network interruptions produce the 'Connection error' banner rather than a graceful reload.

Tornado's IOLoop is an event loop, but Streamlit does not run your script inside it. Your script executes in a separate thread (managed by the ScriptRunner), and communication back to Tornado happens through thread-safe callbacks. This split is deliberate: your script is ordinary blocking Python, and forcing it onto an async event loop would break every library that does synchronous I/O. The cost is that the event loop thread and the script thread must coordinate carefully, and a script that blocks for a long time does not block Tornado itself but does block the delivery of its own deltas.

The practical consequence is that Streamlit's performance ceiling is often not your Python code but the WebSocket transport: how fast deltas can be serialised, framed, sent, and parsed by the browser. Large dataframes, big images, and rapid `st.empty` updates all compete for the same pipe. If you have ever noticed that a page with many charts feels sluggish even though each chart computes quickly, the bottleneck is likely serialisation and transport, not computation.

Knowing the transport also clarifies deployment. Streamlit exposes options such as `server.enableCORS` and `server.enableXsrfProtection` in `config.toml`, and these exist because the WebSocket connection is subject to cross-origin and CSRF concerns just like any HTTP endpoint. Behind a reverse proxy you must ensure the `Upgrade` and `Connection` headers are forwarded, and you must allow long-lived connections; otherwise the handshake fails silently and users see a spinner that never resolves.

Finally, the transport explains why Streamlit apps behave poorly on flaky mobile networks. A dropped WebSocket triggers a reconnect attempt, and during that window the session may be re-established or lost depending on configuration. Treating the connection as a first-class part of your app's design — keeping payloads small, avoiding unnecessary reruns, and testing behind the same proxy you will deploy — is more valuable than micro-optimising Python.

## 中文

Streamlit 嘅伺服器建基於 Tornado，一個非同步嘅 Python 網頁框架同網路庫。當你執行 `streamlit run app.py`，Tornado 會啟動一個 HTTP 伺服器，負責提供靜態前端資源（JavaScript、CSS、HTML），並且最關鍵嘅係，為每個連線嘅瀏覽器分頁將連線升級為 WebSocket。WebSocket 就係嗰條雙向管道，瀏覽器透過佢傳送元件事件，伺服器就透過佢推送 UI 差異（delta）。明白呢一點，就可以解釋幾個原本睇落好神秘嘅行為：為何 Streamlit 應用需要持續連線而唔係單純嘅請求-回應、為何一個會剝走 WebSocket 升級標頭嘅代理或負載平衡器會令你嘅應用卡喺白畫面、以及為何網路中斷會出現「連線錯誤」橫幅而唔係優雅地重新載入。

Tornado 嘅 IOLoop 係一個事件迴圈，但 Streamlit 並唔會喺入面執行你嘅指令碼。你嘅指令碼喺另一個執行緒（由 ScriptRunner 管理）執行，同 Tornado 嘅通訊就透過執行緒安全嘅回呼進行。呢個分工係刻意嘅：你嘅指令碼係普通嘅阻塞式 Python，如果強迫佢跑喺非同步事件迴圈上面，就會破壞所有做同步 I/O 嘅函式庫。代價就係事件迴圈執行緒同指令碼執行緒必須小心協調，而一個阻塞好耐嘅指令碼雖然唔會阻塞 Tornado 本身，但就會阻塞佢自己嗰啲 delta 嘅傳送。

實際後果就係，Streamlit 嘅效能上限往往唔係你嘅 Python 程式碼，而係 WebSocket 傳輸層：delta 可以幾快被序列化、分幀、傳送同被瀏覽器解析。大型 dataframe、大圖片、以及頻繁嘅 `st.empty` 更新，全部都要爭同一條管道。如果你曾經留意到一個有好多圖表嘅頁面感覺好慢，即使每個圖表都計算得好快，瓶頸好可能係序列化同傳輸，而唔係計算。

知道傳輸層亦可以釐清部署問題。Streamlit 喺 `config.toml` 入面提供 `server.enableCORS` 同 `server.enableXsrfProtection` 等選項，呢啲選項存在，正因為 WebSocket 連線同任何 HTTP 端點一樣，都要面對跨來源同 CSRF 嘅問題。喺反向代理後面，你必須確保 `Upgrade` 同 `Connection` 標頭被轉發，並且允許長時間連線；否則握手會無聲無息咁失敗，使用者只會見到一個永遠轉唔完嘅 spinner。

最後，傳輸層亦解釋咗為何 Streamlit 應用喺唔穩定嘅手機網路上面表現差。一個斷咗嘅 WebSocket 會觸發重連嘗試，喺嗰個視窗期內，工作階段可能會視乎設定而被重新建立或者遺失。將連線視為應用設計嘅第一等公民——保持負載細、避免不必要嘅重跑、並且喺你實際部署用嘅同一個代理後面做測試——比微最佳化 Python 更有價值。

## Key Takeaway

Streamlit's real transport is a Tornado WebSocket, so connection handling, proxy configuration, and payload size matter as much as your Python logic.

## Related Concepts
- Tornado event loop
- WebSocket upgrade headers

## Diagram
```mermaid
flowchart TD
    A[streamlit run app py] --> B[Tornado HTTP server]
    B --> C[Serves static frontend assets]
    B --> D[Upgrades connection to WebSocket]
    D --> E[Browser sends widget events]
    D --> F[Server pushes UI deltas]
    G[ScriptRunner thread runs user script] --> H[Thread safe callbacks to Tornado]
    H --> F
    E --> G
```
