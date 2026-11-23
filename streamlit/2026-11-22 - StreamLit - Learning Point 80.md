---
title: "2026-11-22 - StreamLit - Learning Point 80"
tags:
  - learning
  - streamlit
created: 2026-11-22
---

# What the Browser Actually Sees: The Delta Stream and Why View Source Shows Nothing

## English

If you have ever right-clicked a deployed Streamlit app and chosen 'View Page Source', you will have noticed something odd: the HTML is nearly empty. There is a `<div id="root">`, some script tags, and not much else. None of your `st.title`, `st.dataframe`, or `st.button` output appears in the initial HTML. This is because Streamlit is a single-page application whose DOM is built at runtime by JavaScript, driven by a stream of delta messages that arrive over a WebSocket after the page loads.

Here is the sequence. The browser requests the app URL and receives a small HTML shell plus the compiled frontend JavaScript bundle. The JS opens a WebSocket back to the server, sends a handshake that identifies the session, and then the server's ScriptRunner begins executing your script. Every call to `st.write`, `st.dataframe`, `st.markdown`, and so on does not return HTML — it appends a protobuf message to a queue. Those messages are forwarded to the frontend, which interprets each one as an instruction: 'create a text element with this content', 'add a dataframe with these columns and rows', 'place a button with this label and this widget id'. The frontend maintains its own element tree and reconciles it against incoming deltas.

This design has real consequences. First, nothing about your app is crawlable or indexable in the traditional sense — search engines see an empty shell. Second, you cannot fetch a Streamlit page with `curl` and get your content; you get the shell, not the rendered output. Third, the size of what you send matters enormously: a `st.dataframe` with a million rows is serialised into the delta stream, and while Streamlit does some pagination and truncation, the wire cost is real. Fourth, the browser is doing the layout, so CSS that you inject via `st.markdown(unsafe_allow_html=True)` interacts with a DOM you do not fully control — elements may be wrapped or re-parented in ways your selectors do not expect.

The delta stream is also why Streamlit feels 'instant' for small updates and 'sluggish' for large ones. A `st.write("hi")` is a tiny message and the frontend paints it immediately. A 50 MB dataframe is a fat message that has to be serialised, sent, deserialised, and rendered, and the user stares at a spinner the whole time. The framework cannot make the second case fast; it can only make it survivable, via pagination, column selection, and `st.cache_data` so you are not re-serialising the same object every run.

Understanding this pipeline turns 'why does my app look like that?' questions into tractable debugging. If the HTML is empty, that is expected. If an element is missing, the delta never arrived — check the Python side. If an element is in the wrong place, the frontend reconciled it differently than you assumed — check the element tree. The browser is a rendering target, not the source of truth. Your Python script is.

## 中文

如果你試過右 click 一個已部署嘅 Streamlit app 揀「檢視網頁原始碼」，你會發現一件奇怪嘅事：HTML 幾乎係空嘅。得一個 `<div id="root">`、幾個 script tag，就冇乜其他嘢。你嘅 `st.title`、`st.dataframe`、`st.button` 輸出，冇一個喺初始 HTML 入面。原因係 Streamlit 係一個 single-page application，佢嘅 DOM 係由 JavaScript 喺 runtime 建立，由一連串 delta 訊息驅動，而呢啲訊息係喺頁面載入之後經 WebSocket 送到嘅。

次序係咁：瀏覽器請求 app URL，收到一個細細嘅 HTML 外殼，加埋編譯好嘅前端 JavaScript bundle。JS 開一條 WebSocket 連返 server，送一個識別 session 嘅 handshake，然後 server 嘅 ScriptRunner 開始執行你嘅 script。每一個 `st.write`、`st.dataframe`、`st.markdown` 等等嘅呼叫，都唔係回傳 HTML——而係將一條 protobuf 訊息 append 落一個 queue。呢啲訊息會轉發去前端，前端逐條解讀成指令：「建立一個有呢個內容嘅文字元素」、「加一個有呢啲欄同列嘅 dataframe」、「放一個有呢個 label 同 widget id 嘅掣」。前端自己維護一棵 element tree，並對照入嚟嘅 delta 做 reconcile。

呢個設計有幾個真實後果。第一，你個 app 喺傳統意義上係冇得被 crawl 或者 index 嘅——搜尋引擎見到嘅係一個空殼。第二，你唔可以用 `curl` 去攞一個 Streamlit 頁面然後得到你嘅內容；你攞到嘅係外殼，唔係 render 出嚟嘅輸出。第三，你送幾多嘢嘅大細非常緊要：一個一百萬行嘅 `st.dataframe` 會被序列化入 delta stream，雖然 Streamlit 有做啲 pagination 同 truncation，但 wire cost 係真實嘅。第四，layout 係由瀏覽器做，所以你經 `st.markdown(unsafe_allow_html=True)` 注入嘅 CSS，係同一個你唔完全控制嘅 DOM 互動——啲元素可能會被包裝或者重新 parent，方式係你嘅 selector 預期唔到嘅。

Delta stream 亦都解釋咗點解 Streamlit 對細更新感覺「即時」，對大更新就感覺「窒」。一個 `st.write("hi")` 係一條細訊息，前端即刻畫到。一個 50 MB 嘅 dataframe 係一條肥訊息，要序列化、傳送、反序列化、再 render，用戶就對住個 spinner 等。Framework 冇辦法令第二種情況變快；佢只可以令佢頂得住，透過 pagination、揀欄，同埋 `st.cache_data`，令你唔使每次 run 都重新序列化同一個物件。

明白呢條 pipeline，「點解我個 app 會咁嘅樣？」呢類問題就會變成可處理嘅 debugging。如果 HTML 係空嘅，係預期之內。如果某個元素唔見咗，即係條 delta 冇嚟到——查 Python 嗰邊。如果某個元素去錯咗位，即係前端 reconcile 嘅方式同你假設唔同——查 element tree。瀏覽器係一個 render 目標，唔係真相來源。你嘅 Python script 先係。

## Key Takeaway

Streamlit's HTML shell is nearly empty because the DOM is built at runtime from a WebSocket delta stream, so the browser is a rendering target, not the source of truth.

## Related Concepts
- The Streamlit Wire Protocol
- The Element Tree

## Diagram
```mermaid
flowchart TD
    A[Browser requests app URL] --> B[Server returns empty HTML shell]
    B --> C[Frontend JS bundle loads]
    C --> D[WebSocket handshake opens session]
    D --> E[ScriptRunner executes user script]
    E --> F[st calls append protobuf deltas to queue]
    F --> G[Deltas streamed to frontend]
    G --> H[Frontend builds DOM and reconciles elements]
```
