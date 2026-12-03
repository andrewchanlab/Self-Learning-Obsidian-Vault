---
title: "2026-11-28 - StreamLit - Learning Point 101"
tags:
  - learning
  - streamlit
created: 2026-11-28
---

# The st.stop Contract: Halting a Script Without Breaking the Session

## English

Streamlit's control-flow primitives are small but load-bearing, and st.stop is the one most often misunderstood. Calling st.stop raises a special exception that the ScriptRunner catches, marks the current run as finished, and leaves the session alive and waiting for the next interaction. Nothing after the st.stop line executes, but the elements emitted before it remain on the page. This is different from raising a normal exception, which also halts the script but causes Streamlit to display an exception element in the app and log a traceback. The distinction matters: st.stop is a deliberate, clean early-exit; an exception is an error. Using st.stop for 'the user has not uploaded a file yet, so don't render the rest' is idiomatic; using it to swallow a real bug is not.

The common pattern is a guard clause at the top of the script. If st.session_state does not yet hold a configuration object, render a friendly message with st.info and call st.stop. Everything below — the expensive query, the model inference, the chart — never runs. This is more than cosmetic: because the rerun model executes the whole script top to bottom, an unguarded script would run expensive work on every interaction even when the required inputs are missing, and then crash or produce nonsense. The guard clause turns 'missing prerequisite' from a crash into a defined state.

A subtlety: st.stop stops the current run, not the app. The next widget interaction triggers a fresh run from the top, and the guard clause is evaluated again. This means you cannot use st.stop to 'freeze' the app in a particular state — the user can still click anything that is still rendered. If you want the UI to be genuinely inert, you have to avoid rendering the interactive widgets, not just stop below them. Similarly, st.stop inside a callback or a fragment behaves slightly differently: inside a fragment it halts only the fragment's run, not the whole script, which is usually what you want but can surprise you if you assumed otherwise.

st.rerun is the sibling primitive and the complement. Where st.stop says 'end this run now', st.rerun says 'end this run now and immediately start a new one'. A typical use is after a state mutation that should be reflected immediately — for example, a button that clears a filter stored in st.session_state. Without st.rerun, the rest of the script would continue with the old value still in scope, and the user would see a stale view until their next interaction. With st.rerun, the script aborts and a clean run begins with the new state. The cost is an extra full script execution, so use it deliberately rather than sprinkling it after every state change.

A final caution: both primitives interact with try/except in ways that can bite. If you wrap a block in a broad except Exception, you will catch the internal exception that st.stop and st.rerun raise, and your handler will swallow the control-flow signal. The script will then continue as if nothing happened, producing confusing behaviour. The fix is to catch specific exception types, or to re-raise anything that is not one of yours. Treating control flow as a kind of exception is a common Python idiom, but it demands that your error handling be precise rather than lazy.

## 中文

Streamlit 嘅控制流程原語數目唔多，但每一件都係承重牆，而 st.stop 就係最常被誤解嗰件。呼叫 st.stop 會拋出一個特殊例外，ScriptRunner 會接住佢、把今次執行標記為完成，並且令 session 繼續生存、等下一次互動。st.stop 之後嘅嘢一律唔會執行，但喺佢之前已經發出嘅元素會留喺頁面度。呢點同拋出普通例外唔同：普通例外都會中止腳本，但 Streamlit 會喺應用度顯示一個例外元素，並且記錄 traceback。呢個分別好重要：st.stop 係一個刻意、乾淨嘅提早結束；例外就係一個錯誤。用 st.stop 處理「用家仲未上載檔案，所以唔好渲染其餘部分」係地道做法；用佢嚟掩蓋真正嘅 bug 就唔係。

最常見嘅模式係喺腳本頂部放一個守衛子句。如果 st.session_state 仲未有一個配置物件，就用 st.info 顯示一句友善訊息，然後呼叫 st.stop。下面所有嘢——昂貴嘅查詢、模型推論、圖表——都唔會執行。呢個唔止係美觀問題：因為 rerun 模型會由頭到尾執行成個腳本，一個冇守衛嘅腳本會喺每次互動都執行昂貴工作，即使所需輸入根本未齊，然後崩潰或者產生無意義嘅結果。守衛子句把「前置條件未滿足」由一個崩潰變成一個已定義嘅狀態。

一個微妙之處：st.stop 停止嘅係今次執行，唔係成個應用。下一次組件互動會由頂部觸發一次全新執行，守衛子句會再被評估。即係話你唔可以用 st.stop 把應用「凍結」喺某個狀態——用家仍然可以撳任何仍然渲染咗出嚟嘅嘢。如果你想 UI 真正惰性，你要避免渲染啲互動組件，而唔係只係喺佢哋下面停低。同樣地，st.stop 喺 callback 或者 fragment 入面行為略有不同：喺 fragment 入面，佢只會中止嗰個 fragment 嘅執行，唔會中止成個腳本——通常正合你意，但如果你以為佢係全局嘅，就會被嚇一跳。

st.rerun 係佢嘅兄弟原語，亦係互補嘅。st.stop 話「即刻結束今次執行」；st.rerun 就話「即刻結束今次執行，並且立即開始新一次」。典型用法係喺一個應該即時反映嘅狀態變更之後——例如一個按鈕，用嚟清除存喺 st.session_state 嘅篩選。冇 st.rerun 嘅話，腳本其餘部分會帶住舊值繼續行，用家要等到下次互動先見到更新。有 st.rerun 嘅話，腳本中止，一次乾淨嘅執行帶住新狀態開始。代價係多一次完整腳本執行，所以要刻意使用，唔好每次狀態變更都撒一粒。

最後一個警告：兩個原語同 try/except 嘅互動都會咬人。如果你用一個闊嘅 except Exception 包住一段程式碼，你會接住 st.stop 同 st.rerun 內部拋出嘅例外，你嘅處理器就會吞咗個控制流程訊號。腳本之後會當冇事發生咁繼續行，產生令人困惑嘅行為。解決方法係只捕捉特定例外類型，或者把唔屬於你嘅例外重新拋出。把控制流程當作一種例外係常見嘅 Python 慣用法，但佢要求你嘅錯誤處理要精準，而唔係求其。

## Key Takeaway

st.stop is a clean early-exit that keeps the session alive, but broad except clauses can swallow it — catch specific exception types instead.

## Related Concepts
- Guard clauses and prerequisite checks
- st.rerun and control-flow primitives

## Diagram
```mermaid
flowchart TD
    A[Script run starts] --> B[Guard clause checks prerequisites]
    B --> C{Prerequisite present}
    C -->|No| D[Render st.info message]
    D --> E[Call st.stop]
    E --> F[ScriptRunner catches exception]
    F --> G[Run marked finished session alive]
    C -->|Yes| H[Expensive work and widgets render]
```
