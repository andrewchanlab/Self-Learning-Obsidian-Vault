---
title: "2026-11-25 - StreamLit - Learning Point 89"
tags:
  - learning
  - streamlit
created: 2026-11-25
---

# Error Boundaries in a Rerun App: Catching Exceptions Without Killing the Session

## English

In a normal Python script, an uncaught exception prints a traceback and the process exits. In Streamlit, an uncaught exception in the script body does not kill the server — the script runner catches it and renders it in the browser for that user, according to the `client.showErrorDetails` setting, and the next interaction triggers a fresh rerun that starts from the top. That sounds forgiving, but it has sharp edges. First, anything after the exception in the script does not run, so widgets declared later disappear from the page — and their stored values are dropped from Session State too, whether or not you used explicit keys, because Streamlit deletes the state of any widget that was not called during the run. If you need a value to survive a run in which its widget was not rendered, give it a key and set `persist_state`. Second, the exception is caught by the ScriptRunner, but the session state persists, so a user can get stuck in a loop where every rerun hits the same exception because the bad input is still in session state. Third, what the user is shown depends on configuration: `client.showErrorDetails` controls the visibility of error details, with the options `full`, `stacktrace`, `type` and `none`. With `full` the user gets the developer traceback — full file paths, line numbers, sometimes secrets in the message — and with `none` the frontend shows a generic, redacted message instead. The practical pattern is to wrap risky sections in try/except and render the error yourself with st.error(...) plus a sanitized message, rather than letting the framework surface the raw traceback. Note that st.exception(e) is the documented way to display an exception you have caught, and it obeys the same `client.showErrorDetails` settings as any other error surface — so it is not a development-only tool, but neither is it a way around the configuration. In production, log the full traceback server-side and show the user a short message. Also consider st.stop() inside the except block to halt the script cleanly, so later widgets do not render against half-initialised state. The mental model: an exception in Streamlit is a control-flow event that ends the current run, not a process crash — but it is your job to decide what the user sees and what state survives.

## 中文

喺普通 Python 指令碼裡面，未捕獲嘅異常會印出 traceback 然後個 process 結束。喺 Streamlit 度，指令碼主體嘅未捕獲異常唔會殺死伺服器——script runner 會捉住佢，然後按 `client.showErrorDetails` 嘅設定喺該使用者嘅瀏覽器渲染出嚟，而下一次互動會觸發一次全新重跑，由頭開始。聽落好仁慈，但其實有幾個尖銳嘅邊緣。第一，異常之後嘅嘢唔會行，所以之後宣告嘅元件會喺頁面消失——而佢哋儲存嘅值亦會喺 Session State 度被丟棄，有冇用明確嘅 key 都一樣，因為 Streamlit 會刪除今次運行冇被呼叫嘅組件嘅狀態。如果你想某個值喺佢嘅組件冇被渲染嘅運行入面都保留落嚟，就俾佢一個 key，再設定 `persist_state`。第二，異常係由 ScriptRunner 捕捉，但 session state 會保留，所以使用者可以卡喺一個迴圈度：每次重跑都撞同一個異常，因為壞輸入仲喺 session state 度。第三，使用者睇到啲乜係由設定決定：`client.showErrorDetails` 控制錯誤細節嘅可見程度，選項有 `full`、`stacktrace`、`type` 同 `none`。設成 `full`，使用者就會睇到開發者 traceback——完整檔案路徑、行號，有時仲有訊息裡面嘅秘密；設成 `none`，前端只會顯示一句通用而經過塗黑嘅訊息。實用嘅模式係將有風險嘅段落包喺 try/except 度，自己用 st.error(...) 加一句消毒過嘅訊息去渲染錯誤，而唔係畀框架露出原始 traceback。要留意 st.exception(e) 係官方建議用嚟顯示你捕獲到嘅異常嘅方法，而佢同其他錯誤介面一樣受 `client.showErrorDetails` 設定所限制——所以佢唔係「只喺開發時用」，但亦唔係繞過設定嘅手段。生產環境就喺伺服器端記錄完整 traceback，畀使用者睇一句短訊息。另外可以考慮喺 except 區塊入面用 st.stop() 乾淨咁停止指令碼，咁之後嘅元件就唔會對住半初始化嘅狀態渲染。心法係：Streamlit 裡面嘅異常係一個結束本次執行嘅控制流事件，唔係 process 崩潰——但使用者睇到咩、邊啲狀態會存活，係你嘅責任。

## Key Takeaway

An uncaught exception ends the current script run but not the session, so wrap risky code in try/except, log the full traceback server-side, and show the user a sanitized message.

## Related Concepts
- The Error Surface
- st.rerun, st.stop, and Control-Flow Primitives

## Diagram
```mermaid
flowchart TD
    A[User interaction triggers rerun] --> B[ScriptRunner starts script from top]
    B --> C{Risky section wrapped in try except}
    C -->|No| D[Uncaught exception ends run]
    D --> E[Error rendered per client showErrorDetails]
    E --> F[Later widgets missing and state at risk]
    C -->|Yes| G[Except block catches error]
    G --> H[Log server side and show sanitized st error then st stop]
    F --> A
    H --> A
```
