---
title: "2026-11-19 - StreamLit - Learning Point 71"
tags:
  - learning
  - streamlit
created: 2026-11-19
---

# Streamlit's Error Surface: Exceptions, st.exception, and the Traceback the User Sees

## English

When an exception escapes your script, Streamlit does not crash the server. It catches the exception at the script-run boundary, renders a formatted traceback into the app area where execution stopped, and leaves the rest of the page intact. This is a deliberate design choice: a data scientist iterating on a model can see the full Python stack trace in the browser without opening a terminal. But it is also a production hazard, because that traceback may contain file paths, variable values in the exception message, or library internals you would rather not expose to end users.

The distinction between a caught and an uncaught exception matters for what the user experiences. If you wrap risky code in a try/except and call `st.error("Could not load data")`, you control the message and the app continues rendering subsequent elements. If you let the exception propagate, Streamlit renders a red traceback box and, critically, stops executing the remainder of the script for that run. Elements above the failure point are already on screen; elements below never get emitted. On the next interaction, the script reruns from the top, hits the same exception, and the user is stuck looking at the same error.

Streamlit provides `st.exception(e)` to render an exception object deliberately, which is useful inside an except block when you want the traceback visible for debugging but the app to continue. There is also `st.error`, `st.warning`, and `st.info` for plain styled messages without a traceback. The choice between them is a choice about audience: `st.exception` is for developers, `st.error` is for users. In a shared or deployed app, prefer the latter and log the full traceback server-side where it belongs.

A related subtlety is that exceptions inside callbacks behave differently from exceptions in the main script body. A widget callback runs before the script reruns, and an uncaught exception there can leave the app in an awkward state where the widget value has changed but the page has not updated as expected. The safe pattern is to keep callbacks small and defensive: validate inputs, set session state flags, and let the main script body decide how to render error states. This keeps the failure visible in one predictable place rather than scattered across callback boundaries.

Finally, remember that the traceback you see in development is not the only error surface. Network failures, WebSocket disconnects, and frontend rendering errors produce their own messages that do not come from your Python code at all. When debugging a mysterious blank area or a 'please wait' spinner that never resolves, the Python traceback is often a red herring; the real cause may be a serialization failure when Streamlit tries to send an object to the browser, or a component that threw inside its iframe. Reading the browser console alongside the server log is the habit that separates quick fixes from long debugging sessions.

## 中文

當一個例外衝出你嘅指令碼，Streamlit 唔會令伺服器崩潰。佢會喺指令碼執行邊界接住個例外，將格式化咗嘅 traceback 渲染到執行停低嗰個 app 區域，並且保留頁面其餘部分不變。呢個係刻意嘅設計選擇：一個反覆迭代模型嘅資料科學家可以喺瀏覽器睇到完整嘅 Python 堆疊追蹤，唔使開終端機。但呢個亦係生產環境嘅隱患，因為嗰個 traceback 可能包含檔案路徑、例外訊息入面嘅變數值，或者你唔想俾終端使用者睇到嘅函式庫內部細節。

捕捉到同冇捕捉到嘅例外，對使用者體驗嘅分別好大。如果你將有風險嘅程式碼包喺 try/except 入面，再呼叫 `st.error("Could not load data")`，你就控制咗訊息，而 app 會繼續渲染後面嘅元素。如果你任由例外傳播，Streamlit 會渲染一個紅色 traceback 盒，而且關鍵係，佢會停止執行該次執行剩低嘅指令碼。失敗點以上嘅元素已經喺畫面上面；以下嘅元素就永遠唔會發出。下次互動，指令碼會由頭重跑，撞到同一個例外，使用者就困喺同一個錯誤度。

Streamlit 提供 `st.exception(e)` 去刻意渲染一個例外物件，喺 except 區塊入面想睇到 traceback 但又想 app 繼續行嘅時候好有用。另外仲有 `st.error`、`st.warning`、`st.info` 用嚟顯示冇 traceback 嘅純樣式訊息。揀邊個，就係揀觀眾：`st.exception` 係俾開發者睇，`st.error` 係俾使用者睇。喺共享或者已部署嘅 app 入面，寧願用後者，並將完整 traceback 記錄喺伺服器端，嗰度先係佢應該去嘅地方。

一個相關嘅微妙位係，callback 入面嘅例外同主指令碼主體入面嘅例外行為唔同。元件 callback 喺指令碼重跑之前執行，嗰度一個冇捕捉嘅例外可以令 app 陷入尷尬狀態：元件值已經變咗，但頁面冇如預期咁更新。安全嘅模式係將 callback 保持細小同防禦性：驗證輸入、設定 session state 旗標，再等主指令碼主體決定點渲染錯誤狀態。咁樣就令失敗喺一個可預測嘅地方可見，而唔係散落喺 callback 邊界。

最後，記住你喺開發時見到嘅 traceback 並唔係唯一嘅錯誤表面。網路故障、WebSocket 斷線、前端渲染錯誤都會產生佢哋自己嘅訊息，完全唔係嚟自你嘅 Python 程式碼。當你除錯一個神秘嘅空白區域，或者一個永遠唔會結束嘅「請稍候」轉圈，Python traceback 通常係轉移視線；真正原因可能係 Streamlit 嘗試將物件送去瀏覽器時嘅序列化失敗，或者係一個喺自己 iframe 入面拋錯嘅元件。同時閱讀瀏覽器 console 同伺服器日誌，就係分辨快速修復同漫長除錯嘅習慣。

## Key Takeaway

Uncaught exceptions stop the rest of the run and show a traceback to whoever is looking, so catch and translate errors for users while logging the full traceback server-side.

## Related Concepts
- st.exception
- Callback execution order

## Diagram
```mermaid
flowchart TD
    A[Script Runs] --> B[Exception Raised]
    B --> C{Exception Caught}
    C -->|Yes| D[st.error Message Shown]
    D --> E[Script Continues Below]
    C -->|No| F[Streamlit Catches At Boundary]
    F --> G[Red Traceback Rendered]
    G --> H[Script Stops For This Run]
    H --> I[Next Rerun Repeats Error]
```
