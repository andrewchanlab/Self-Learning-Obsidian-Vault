---
title: "2026-12-09 - StreamLit - Learning Point 131"
tags:
  - learning
  - streamlit
created: 2026-12-09
---

# st.status, st.spinner, and st.progress: Telling the User Time Is Passing

## English

A Streamlit script is synchronous from the user's point of view: they click a button, the server runs the script, and the browser updates when deltas arrive. For anything that takes more than a second, the user needs feedback or they will assume the app is broken and refresh. Streamlit offers three primitives for this, and they are not interchangeable. `st.spinner` is a context manager that shows a small spinner next to a message while the block runs; it is the simplest and least informative. `st.progress` shows a horizontal bar that you advance yourself by calling `.progress(fraction)` with a value between 0 and 1. `st.status` is the richest: a collapsible box with a state label ("running", "complete", "error") that you can update as work proceeds.

The important mechanic is that all three are placeholders in the element tree, not terminal output. When you call `st.progress(0.0)` you get back an object; calling `.progress(0.4)` on that same object updates the existing element rather than appending a new bar. This is how you can animate a bar inside a loop without flooding the page with hundreds of bars. The same object-mutation pattern applies to `st.status`: you get back a status object and call `.update(label=..., state=...)` on it. If you instead call `st.progress(...)` fresh inside a loop, you will stack bars on top of each other, which is almost never what you want.

`st.status` deserves special attention because it is designed for multi-step work. You open it with `with st.status("Fetching data", expanded=True) as status:`, write messages inside with `st.write` or `st.code`, and then call `status.update(label="Done", state="complete")` at the end. The `state` parameter accepts `"running"`, `"complete"`, and `"error"`, and the visual treatment changes accordingly — the icon and colour shift, and an error state will typically collapse the box. This makes it a natural fit for a pipeline where you want the user to see which step is running and which step failed, without building a custom log view.

One caveat: these primitives do not make the script asynchronous. The browser sees updates only when the server flushes deltas, and Streamlit flushes between certain calls, not continuously. In practice, a tight loop that calls `.progress(i/n)` a thousand times will not paint a thousand intermediate frames; the browser will receive a handful of updates at whatever cadence the server chooses. If you need genuinely smooth progress, update the bar on a coarser schedule — every percent, or every ten items — and accept that the visual is indicative, not frame-accurate. The spinner is similar: it is a hint that work is happening, not a precise measure.

Finally, remember that these elements live inside the script's normal flow. If the user changes a widget mid-run, the run is not cancelled — Streamlit does not interrupt a running script when a new event arrives, it queues the event and reruns when the current run finishes. So a long spinner followed by a new click means the user waits for the first run, then the second. For truly long jobs, the honest pattern is to move the work out of the request path entirely — a background queue, a file the app polls, or a fragment that reruns independently — rather than to lean harder on spinners and progress bars.

## 中文

由用戶角度睇，Streamlit 腳本係同步嘅：佢哋撳一個掣，伺服器運行腳本，瀏覽器喺 delta 到達時更新。對於任何超過一秒嘅工作，用戶需要反饋，否則佢哋會以為 app 壞咗然後重新整理。Streamlit 提供三個原語做呢件事，而佢哋唔可以互換。`st.spinner` 係一個 context manager，喺區塊運行時喺訊息旁邊顯示一個細細嘅轉圈；佢最簡單亦最冇資訊量。`st.progress` 顯示一條水平條，你自己呼叫 `.progress(fraction)` 用 0 到 1 之間嘅值推進。`st.status` 最豐富：一個可摺疊嘅盒，有狀態標籤（「運行中」、「完成」、「錯誤」），你可以隨工作進展更新。

重要嘅機制係呢三個都係元素樹入面嘅 placeholder，唔係終端輸出。當你呼叫 `st.progress(0.0)` 你會攞返一個物件；喺同一個物件上面呼叫 `.progress(0.4)` 會更新現有元素而唔係附加一條新 bar。呢個就係你點樣喺迴圈入面動畫化一條 bar 而唔會用幾百條 bar 淹沒頁面。同樣嘅物件變更模式適用於 `st.status`：你攞返一個 status 物件然後喺上面呼叫 `.update(label=..., state=...)`。如果你反而喺迴圈入面重新呼叫 `st.progress(...)`，你會將 bar 疊喺彼此上面，幾乎永遠都唔係你想要嘅。

`st.status` 值得特別注意，因為佢係為多步工作而設。你用 `with st.status("抓取數據", expanded=True) as status:` 打開佢，用 `st.write` 或者 `st.code` 喺入面寫訊息，最後呼叫 `status.update(label="完成", state="complete")`。`state` 參數接受 `"running"`、`"complete"`、`"error"`，視覺處理會相應改變——圖示同顏色會轉，而錯誤狀態通常會摺埋個盒。呢個令佢成為 pipeline 嘅自然選擇，你想用戶睇到邊步運行緊、邊步失敗咗，而唔需要建立自訂 log 視圖。

一個注意事項：呢啲原語唔會令腳本變成異步。瀏覽器只會喺伺服器 flush delta 嘅時候見到更新，而 Streamlit 喺某些呼叫之間 flush，唔係連續 flush。實際上，一個呼叫 `.progress(i/n)` 一千次嘅緊密迴圈唔會畫一千格中間畫面；瀏覽器只會收到幾次更新，節奏由伺服器決定。如果你需要真正平滑嘅進度，用較粗嘅時間表更新 bar——每百分之一，或者每十項——並且接受視覺係示意性，唔係逐格準確。Spinner 都類似：佢係工作進行緊嘅提示，唔係精確量度。

最後，記住呢啲元素住喺腳本嘅正常流程入面。如果用戶喺運行中途改變一個組件，運行唔會被取消——Streamlit 唔會喺新事件到達時中斷運行緊嘅腳本，佢會將事件排隊，喺當前運行完成之後重跑。所以一個長 spinner 跟住一個新點擊，即係用戶要等第一次運行，然後第二次。對於真正長嘅工作，誠實嘅做法係將工作完全移出請求路徑——背景隊列、app 輪詢嘅檔案、或者獨立重跑嘅 fragment——而唔係更加用力咁倚賴 spinner 同進度條。

## Key Takeaway

Spinner, progress, and status are mutable placeholders in the element tree, and they signal that work is happening without making the script any less blocking.

## Related Concepts
- Long-running work: why a blocking script freezes every user in the session
- The st.empty placeholder as a mutable slot in the element tree

## Diagram
```mermaid
flowchart TD
    A[Script runs] --> B[Create placeholder]
    B --> C[Get object back]
    C --> D[Call progress or update]
    D --> E[Existing element updates]
    E --> F[No new element added]
    E --> G[User sees feedback]
    D --> H[Loop repeats]
```
