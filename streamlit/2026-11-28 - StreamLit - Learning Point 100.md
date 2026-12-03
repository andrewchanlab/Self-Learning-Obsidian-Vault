---
title: "2026-11-28 - StreamLit - Learning Point 100"
tags:
  - learning
  - streamlit
created: 2026-11-28
---

# Reading the Delta Stream: Why st.write Prints Nothing to Your Terminal

## English

A beginner's first confusion with Streamlit is often 'my st.write didn't print anything'. It did — but not to the terminal. Streamlit's rendering model is a delta protocol: when your script calls st.write, st.dataframe, or any output function, the Python process does not produce HTML. Instead it appends a serialised message to a queue, and that queue is forwarded over the app's WebSocket connection to the browser, where the frontend turns each delta into a DOM element. The terminal, meanwhile, only sees whatever your script explicitly prints with print() or emits via logging. This separation is why you can have a script that runs cleanly with no output in the console and yet draws a full dashboard in the browser — the two streams are entirely different channels.

Understanding the delta stream explains several behaviours that otherwise look like bugs. First, why 'view source' shows nothing useful: the HTML the browser receives is a thin shell that boots a JavaScript bundle, and everything you see is constructed client-side from deltas. Second, why a long loop of st.write calls feels sluggish: each call is a separate delta message, and the browser has to apply them one by one; batching output into a single st.markdown or st.dataframe call is dramatically faster. Third, why st.empty() exists at all: a placeholder is a named slot in the element tree, and calling it again sends a delta that replaces the contents of that slot rather than appending. The frontend is not re-running your script — it is just applying the latest instruction for that slot.

The delta stream also explains the 'ghost element' phenomenon. When a script runs, Streamlit does not necessarily clear the whole page first. It tracks which elements the script produced on this run and removes any that are no longer produced, but the removal is itself a delta. If your script crashes halfway through, the deltas for the elements it had already emitted have already been sent, and the elements from the previous run that would have been removed may linger. This is why a partially-rendered page after an exception can look like a mix of old and new state. Wrapping risky sections in try/except and using st.empty() to control placement is the practical mitigation.

Because deltas are messages, they also have a cost profile. Sending a large DataFrame as a delta means serialising it — Streamlit uses Arrow for tabular data, which is efficient, but the data still has to cross the WebSocket. A one-megabyte table sent on every rerun, when the user is only tweaking an unrelated slider, is wasted bandwidth and wasted serialisation time. The fix is not exotic: cache the query that produces the table, and consider whether the table needs to be re-sent at all if its inputs did not change. Fragments help here, because a fragment rerun only sends deltas for the elements inside the fragment's boundary, not the whole page.

The mental model to keep is this: your script is a producer of instructions, the browser is a consumer that applies them, and the WebSocket is the pipe between them. print() talks to you, the developer; st.write talks to the browser. Once you internalise that split, most of Streamlit's 'weird' behaviour — missing output in logs, stale elements after an error, sluggish loops, view-source emptiness — stops being mysterious and becomes a predictable consequence of a message-passing architecture.

## 中文

啱啱學 Streamlit 嘅人，第一個困惑通常係「我個 st.write 冇印任何嘢出嚟」。其實有印——不過唔係印去終端機。Streamlit 嘅渲染模型係一套 delta 協定：當你嘅指令碼呼叫 st.write、st.dataframe 或者任何輸出函式，Python 程序並唔會產生 HTML。佢做嘅係把一條序列化咗嘅訊息加入一個佇列，呢個佇列再經應用嘅 WebSocket 連線轉發去瀏覽器，前端就把每一條 delta 變成一個 DOM 元素。至於終端機，佢只會見到你指令碼用 print() 或者 logging 明示輸出嘅嘢。呢個分離就係點解你可以有一個指令碼，喺 console 度乾乾淨淨冇任何輸出，但瀏覽器度畫出成個儀錶板——兩條係完全唔同嘅通道。

明白咗 delta 流，就可以解釋幾個本來睇落似 bug 嘅行為。第一，點解「檢視原始碼」睇唔到有用嘅嘢：瀏覽器收到嘅 HTML 只係一層薄薄嘅外殼，負責啟動一個 JavaScript bundle，你見到嘅所有嘢都係喺客戶端由 delta 砌出嚟。第二，點解一個長長嘅 st.write 迴圈會覺得慢：每次呼叫都係一條獨立嘅 delta 訊息，瀏覽器要逐條套用；把輸出合併成一次 st.markdown 或者 st.dataframe 呼叫，快好多。第三，點解會有 st.empty() 呢樣嘢：一個 placeholder 就係元素樹入面一個有名字嘅插槽，再呼叫佢就係送一條 delta 去取代嗰個插槽嘅內容，而唔係追加。前端並冇重新執行你嘅指令碼——佢只係套用嗰個插槽最新嘅指示。

Delta 流亦都解釋咗「幽靈元素」現象。當指令碼執行，Streamlit 唔一定會先清空成個頁面。佢會追蹤今次執行產生咗邊啲元素，然後移除唔再產生嘅；但呢個移除本身都係一條 delta。如果你嘅指令碼執行到一半就崩潰，已經發出嘅元素 delta 已經送咗出去，而上一輪本來應該被移除嘅元素可能仍然留低。呢個就係點解有例外之後，個頁面會睇落似新舊狀態混合。實際嘅緩解方法係：把有風險嘅部分包喺 try/except 度，並用 st.empty() 控制位置。

因為 delta 係訊息，佢哋亦有成本特性。傳送一個大 DataFrame 做 delta，就意味住要序列化佢——Streamlit 對表格資料用 Arrow，效率唔錯，但資料始終要跨過 WebSocket。一個一 MB 嘅表，喺用家只係調校一個無關嘅 slider 時每次都重送，係浪費頻寬同序列化時間。解決方法唔係咩奇技：把產生表格嘅查詢 cache 住，並且諗清楚如果佢嘅輸入冇變，個表係咪真係需要重送。Fragment 喺呢度幫到手，因為 fragment 重跑只會送 fragment 邊界以內元素嘅 delta，唔會送成頁。

要記住嘅心智模型係：你嘅指令碼係指示嘅生產者，瀏覽器係套用指示嘅消費者，WebSocket 就係兩者之間嘅管道。print() 係同你（開發者）講嘢；st.write 係同瀏覽器講嘢。一旦你內化咗呢個分工，Streamlit 大部分「古怪」行為——log 冇輸出、出錯後殘留舊元素、迴圈慢、原始碼空白——都唔再神秘，而係訊息傳遞架構嘅可預測後果。

## Key Takeaway

Your script emits deltas to the browser over a WebSocket, not HTML or terminal output, which explains stale elements, sluggish loops, and empty view-source.

## Related Concepts
- The element tree and st.empty
- Fragments and partial reruns

## Diagram
```mermaid
flowchart TD
    A[Python script runs] --> B[st.write call]
    B --> C[Serialize delta message]
    C --> D[Append to queue]
    D --> E[Forward over WebSocket]
    E --> F[Browser frontend]
    F --> G[Apply delta to DOM]
    G --> H[Element appears]
    A --> I[print call]
    I --> J[Terminal output]
```
