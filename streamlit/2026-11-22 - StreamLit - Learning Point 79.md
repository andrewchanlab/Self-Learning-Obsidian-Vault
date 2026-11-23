---
title: "2026-11-22 - StreamLit - Learning Point 79"
tags:
  - learning
  - streamlit
created: 2026-11-22
---

# Long-Running Work: Why a Blocking Script Freezes Every User in the Session

## English

Streamlit's script model has a sharp consequence that surprises people the first time they hit it in production: while your script is running, the user's browser is effectively frozen. There is no incremental update stream from arbitrary Python — the frontend shows a spinner, the WebSocket stays open, and the browser waits. If your script calls `requests.get()` on a slow API, runs a 30-second pandas groupby, or trains a tiny model, the user cannot click another widget, cannot change a slider, cannot navigate away cleanly. They just wait.

The reason is architectural. The server runs your script on a thread within a ScriptRunner associated with that session. Widget events arriving over the WebSocket during a run are queued but not processed until the current run finishes. This is not a bug to be worked around with clever hacks; it is the design. Streamlit assumes script runs are short (sub-second to a few seconds) and optimises for that. When they are not, you feel it.

The first mitigation is caching, which you already know about: `st.cache_data` for pure functions of inputs, `st.cache_resource` for expensive objects like database connections or loaded models. The second is fragments — decorated with `@st.fragment` — which allow a section of the script to rerun independently without touching the rest, so a slow sub-section can update without freezing unrelated controls. The third is to push work off the request path entirely: kick off a background job, write progress to a file or database, and have the Streamlit app poll on a timer or a refresh button. The fourth is honest UX: `st.spinner`, `st.status`, and `st.progress` at least tell the user something is happening.

What you should not do is wrap blocking calls in `asyncio.run()` inside your script and hope Streamlit will magically parallelise them. Streamlit is not an async framework in the way FastAPI is; the script is executed synchronously from the ScriptRunner's perspective, and `asyncio.run()` will simply block the same thread it always blocked. If you genuinely need concurrent I/O inside one run, use `concurrent.futures.ThreadPoolExecutor` with a bounded pool and be careful about thread-safety of any shared state.

The mental model that helps: a Streamlit session is a single-lane road. One car (one script run) at a time. If a car stops in the middle of the road to unload cargo, everyone behind it waits. Design your app so that the cars are small and fast, and heavy cargo gets shipped by a separate process that the road merely reports on.

## 中文

Streamlit 嘅 script 模型有一個好尖銳嘅後果，第一次喺 production 撞到會好驚訝：你 script 執行期間，用戶個瀏覽器實際上係凍結嘅。冇任何由任意 Python  incremental 更新嘅機制——前端只係顯示一個 spinner，WebSocket 保持打開，瀏覽器等。如果你 script 呼叫 `requests.get()` 打一個慢 API、跑一個 30 秒嘅 pandas groupby、或者 train 一個細模型，用戶就唔可以撳其他 widget、唔可以拉 slider、唔可以乾淨咁離開。佢就只有等。

原因係架構性嘅。Server 喺屬於嗰個 session 嘅 ScriptRunner 入面，用一條 thread 去行你嘅 script。執行期間經 WebSocket 入嚟嘅 widget 事件會排隊，但唔會處理，直到目前呢次 run 完為止。呢個唔係一個要用巧妙 hack 繞過嘅 bug，而係設計本身。Streamlit 假設 script run 係短嘅（亞秒到幾秒），並且圍繞呢個假設做優化。當唔係咁，你就會感受到。

第一個緩解方法係 caching，你已經識：`st.cache_data` 用喺純函數，`st.cache_resource` 用喺 database connection 或者已載入嘅 model 呢類昂貴物件。第二個係 fragment——用 `@st.fragment` 裝飾——俾 script 某一節獨立重跑而唔影響其餘部分，咁一個慢嘅小節就可以更新而唔會凍結無關嘅控制項。第三個係將工作完全推離 request path：開一個背景 job，將進度寫入檔案或者 database，然後俾 Streamlit app 用 timer 或者 refresh 掣去 poll。第四個係誠實嘅 UX：`st.spinner`、`st.status`、`st.progress` 至少話俾用戶知有嘢發生緊。

你唔應該做嘅，係喺 script 入面用 `asyncio.run()` 包住 blocking call，然後期望 Streamlit 會神奇咁並行化佢。Streamlit 唔係 FastAPI 嗰種 async framework；由 ScriptRunner 嘅角度，script 係同步執行嘅，`asyncio.run()` 只會照樣 block 住同一條 thread。如果你真係需要喺一次 run 入面做並發 I/O，用 `concurrent.futures.ThreadPoolExecutor`，開一個有上限嘅 pool，並且小心任何共享 state 嘅 thread-safety。

有幫助嘅心智模型：一個 Streamlit session 係一條單線程嘅馬路。一次只可以有一架車（一次 script run）。如果一架車喺馬路中間停低卸貨，後面所有人都要等。設計你嘅 app 時，就要令啲車細細架、行得快，重型貨物就交俾另一個 process 運，條馬路只負責報告。

## Key Takeaway

A Streamlit session processes one script run at a time, so any blocking call freezes the user's UI; use caching, fragments, or off-request background work instead of pretending the script is async.

## Related Concepts
- Fragments and Partial Reruns
- st.cache_resource

## Diagram
```mermaid
flowchart TD
    A[User clicks widget] --> B[Event sent over WebSocket]
    B --> C[ScriptRunner runs script on thread]
    C --> D[Blocking call slow API or groupby]
    D --> E[New events queued not processed]
    E --> F[Browser frozen with spinner]
    F --> G[Run finishes queue drains]
    G --> H[UI updates user waits]
```
