---
title: "2026-11-20 - StreamLit - Learning Point 73"
tags:
  - learning
  - streamlit
created: 2026-11-20
---

# Streamlit as a Stateless HTTP Shell Around a Stateful Python Process

## English

It is tempting to think of a Streamlit app as a website, but the mental model that actually predicts its behaviour is different: the browser holds almost no logic, and the Python process holds almost all of it. The browser is a thin renderer. It receives a stream of element descriptions over a WebSocket, draws them, and sends back small event messages when you click a button or move a slider. It does not run your Python, it does not know what your variables contain, and if you reload the tab it forgets everything except what the server chooses to resend. This is why the framework can feel both magical (no frontend code) and confusing (why did my variable reset?).

On the server side, each connected browser session gets a SessionState object that lives in memory for as long as the WebSocket stays open. That object holds your st.session_state dictionary, the current widget values, and a reference to the script that will be re-executed. When an event arrives, Streamlit does not call a handler function the way Flask or Django would; it re-runs your whole script from the top, with the session's state available as globals. The script is not a request handler. It is a description of what the page should look like right now, given the current state. This is the single most important thing to internalise: your code is not a sequence of events, it is a pure-ish function from state to UI.

The consequence is that anything you want to survive between events must live somewhere the rerun can find it: st.session_state, a cached resource, a file, or an external database. A plain local variable assigned inside an `if` block will be recreated (or not) on every run depending on whether the condition still holds, which is why the classic bug is `count = 0` at the top of the script followed by `count += 1` inside a button's if-block — it always shows 1. The framework is not forgetting your variable; it is faithfully re-running your script, and your script says to start from zero.

Because the session lives in server memory, scaling has a sharp edge. If you run two replicas behind a load balancer without sticky sessions, a user's second request can land on a process that has never seen them, and their session state vanishes mid-interaction. The WebSocket makes this worse than in a normal stateless web app, because the connection is long-lived and pinned to one process. The usual fixes are session affinity at the proxy, or accepting that state must be externalised to Redis or a database so any replica can serve any user. Streamlit's own hosting sidesteps this by keeping one process per app, but self-hosted deployments behind Kubernetes need to think about it explicitly.

Understanding the split also explains latency. Every widget interaction is a round trip: browser sends event, server reruns script, server sends back the delta of changed elements, browser patches the DOM. If your script takes 800 ms to run, every slider drag feels like 800 ms of lag, because each drag triggers a full rerun. That is why fragments, forms, and caching matter so much — they are not optimisations bolted on afterwards, they are ways of shrinking the amount of Python that must execute per event. Once you see the app as a stateless shell around a stateful process, the performance advice stops being folklore and becomes obvious.

## 中文

好容易會將 Streamlit 應用諗成一個網站，但真正能夠預測佢行為嘅心智模型唔同：瀏覽器幾乎唔持有任何邏輯，Python 進程就幾乎持有全部。瀏覽器只係一個薄薄嘅渲染器。佢透過 WebSocket 收到一連串元素描述，畫出嚟，喺你撳掣或者拖滑桿時送回細小嘅事件訊息。佢唔會執行你嘅 Python，唔知道你嘅變數入面有咩，而如果你重新載入分頁，除咗伺服器選擇重送嘅嘢之外，佢會忘掉一切。呢個就解釋咗點解個框架有時好神奇（唔使寫前端），有時又好令人困惑（我個變數點解重設咗？）。

伺服器端方面，每個連接嘅瀏覽器 session 都會有一個 SessionState 物件，只要 WebSocket 仍然開住，佢就會留喺記憶體。呢個物件裝住你嘅 st.session_state 字典、目前嘅組件值，同埋一個將會被重新執行嘅腳本引用。事件一到，Streamlit 唔會好似 Flask 或 Django 咁呼叫處理函數；佢會由頭重跑你整個腳本，並以 session 狀態作為全域變數。腳本唔係請求處理器，佢係「喺目前狀態下，頁面而家應該係咩樣」嘅描述。呢點係最需要內化嘅：你嘅程式碼唔係一連串事件，而係一個由狀態到 UI 嘅（近乎）純函數。

後果就係：任何你想喺事件之間保留嘅嘢，都必須放喺重跑搵得到嘅地方——st.session_state、緩存資源、檔案，或者外部資料庫。喺 `if` 區塊入面賦值嘅普通區域變數，每次運行都會按條件仲成唔成立而重新建立（或者唔建立），所以經典 bug 就係腳本頂部寫 `count = 0`，然後喺按鈕嘅 if 區塊入面 `count += 1`——永遠顯示 1。框架冇忘記你嘅變數；佢只係忠實地重跑你嘅腳本，而你嘅腳本話由零開始。

因為 session 住喺伺服器記憶體，擴展就有個尖銳嘅邊緣。如果你喺負載平衡器後面跑兩個副本而冇黏性 session，用戶嘅第二個請求可能落到一個從未見過佢嘅進程，佢嘅 session 狀態就會喺互動中途消失。WebSocket 令呢個問題比一般無狀態網站更嚴重，因為連線係長壽命而且綁死喺單一進程。常見解法係喺代理層做 session 親和，或者接受狀態必須外置到 Redis 或資料庫，令任何副本都可以服務任何用戶。Streamlit 自家託管靠每個應用一個進程避開呢個問題，但自託管喺 Kubernetes 上就要明確處理。

明白呢個分工亦解釋咗延遲。每次組件互動都係一次來回：瀏覽器送事件、伺服器重跑腳本、伺服器送回有變元素嘅差異、瀏覽器更新 DOM。如果你嘅腳本要跑 800 毫秒，每次拖滑桿都會覺得有 800 毫秒延遲，因為每次拖動都觸發完整重跑。呢個就係點解 fragment、form 同緩存咁重要——佢哋唔係事後加上去嘅優化，而係縮細每個事件需要執行嘅 Python 份量嘅方法。一旦你將應用睇成一個有狀態進程外面嘅無狀態外殼，效能建議就唔再係口耳相傳，而係顯而易見。

## Key Takeaway

A Streamlit app is a thin browser shell talking over a WebSocket to a long-lived Python process that re-runs your script as a function of session state, so state must live in session_state or external stores, and scaling requires session affinity.

## Related Concepts
- WebSocket session affinity
- State-to-UI function

## Diagram
```mermaid
flowchart TD
    Browser[Browser thin renderer] -->|event message| WebSocket[WebSocket connection]
    WebSocket --> SessionState[SessionState in memory]
    SessionState --> Rerun[Re run whole script]
    Rerun -->|reads state| SessionState
    Rerun -->|writes state| SessionState
    Rerun --> Elements[Stream of element descriptions]
    Elements -->|over WebSocket| Browser
    External[External store file db cache] -.->|survives rerun| Rerun
```
