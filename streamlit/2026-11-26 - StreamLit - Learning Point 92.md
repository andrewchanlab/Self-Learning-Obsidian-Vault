---
title: "2026-11-26 - StreamLit - Learning Point 92"
tags:
  - learning
  - streamlit
created: 2026-11-26
---

# The Gap Between What You Write and What the User Sees: Rendering Latency and the Delta Queue

## English

When you call st.dataframe(df) in your script, the call returns almost instantly. That does not mean the user has seen anything. The call appends a delta — a small message describing 'add a dataframe element with this payload' — to an outbound queue, and a separate thread on the server flushes that queue to the browser over the WebSocket connection. The script keeps running while the browser is still receiving and rendering. This is why a script that emits a hundred elements in a tight loop can finish in milliseconds yet leave the user staring at a blank page for seconds: the bottleneck is not your Python, it is the serialisation and transport of the deltas, plus the browser's work to turn them into DOM.

Understanding this gap changes how you design slow pages. If you emit a spinner, do the heavy work, then emit the result, the user sees the spinner because the spinner delta was flushed before the work started — but only if the server actually gets a chance to flush it. In practice Streamlit does flush eagerly enough that st.spinner and st.status behave as you expect, but the principle holds: anything you want the user to see before a long operation must be emitted before that operation, not after. The framework cannot retroactively show a loading indicator for work that already blocked the thread.

The gap also explains why 'the app feels slow' is often a payload problem, not a compute problem. A dataframe with a million rows and two hundred columns is cheap to build in pandas but expensive to serialise and ship; the browser then has to parse it and lay out a virtualised table. Trimming columns, downsampling rows, or using st.dataframe with a column_config that hides unused fields often does more for perceived speed than any caching change. The same applies to charts: a scatter plot with half a million points is heavy at every stage — Python, wire, and browser.

There is a further subtlety around ordering. Deltas are applied in the order they were emitted, but the browser may coalesce or batch them, and layout containers can cause elements to be inserted rather than appended. This is why you sometimes see an element 'jump' into place: the container delta arrived, then the child delta arrived, and the browser re-laid out the region. It is also why writing into a container that was declared earlier in the script but filled later can cause visible reordering if you are not careful. The element tree is the source of truth, and the browser is always reconciling towards it.

Practical guidance: emit a lightweight skeleton first (headers, labels, a spinner), do the expensive work, then emit the heavy payloads. Keep individual payloads small. `st.dataframe` 冇內建分頁功能——佢係以虛擬化捲動嘅 grid 呈現。用 `column_config` 可以剪走你唔想運送嘅內容（將某欄嘅 config 設為 `None` 就會隱藏），而分頁要你自己用 `st.selectbox` 或者 `st.number_input` 做切片，或者引入第三方 grid（例如 `streamlit-aggrid`）。 And when a page feels sluggish, reach for the browser's network panel or Streamlit's own timing logs before you reach for a cache decorator — the problem may be downstream of your Python entirely.

## 中文

當你喺指令碼入面呼叫 st.dataframe(df)，呢個呼叫幾乎即刻回傳。但呢個唔代表使用者已經見到任何嘢。呢個呼叫會將一個 delta——一個細細嘅訊息，描述「加一個 dataframe 元素，附帶呢個 payload」——追加到一個出站佇列，然後伺服器上另一個執行緒會經 WebSocket 連線將佇列 flush 去瀏覽器。指令碼會繼續執行，而瀏覽器仲喺度接收同渲染。呢個就係點解一個喺緊密迴圈入面送出成百個元素嘅指令碼可以幾毫秒就完成，但使用者仍然對住個空白頁幾秒鐘：瓶頸唔係你嘅 Python，而係 delta 嘅序列化同傳輸，加埋瀏覽器將佢哋變成 DOM 嘅工作。

明白呢個差距，會改變你點設計慢頁面。如果你送出 spinner、做沉重嘅工作、然後送出結果，使用者會見到 spinner，因為 spinner 嘅 delta 喺工作開始之前已經 flush 咗——但前提係伺服器真係有機會 flush 佢。實務上 Streamlit flush 得夠積極，st.spinner 同 st.status 嘅行為同你預期一樣，但原則仍然成立：任何你想使用者在漫長操作之前見到嘅嘢，都必須喺嗰個操作之前送出，而唔係之後。框架冇辦法為一個已經阻塞咗執行緒嘅工作，事後補一個載入指示。

呢個差距亦解釋咗點解「個 app 好慢」通常係 payload 問題，而唔係運算問題。一個一百萬行、二百欄嘅 dataframe，喺 pandas 入面建立好便宜，但序列化同傳輸就好貴；之後瀏覽器要解析佢，再排版一個虛擬化表格。削減欄位、對行做降取樣，或者用 st.dataframe 嘅 column_config 隱藏冇用嘅欄位，對感知速度嘅幫助通常大過任何快取改動。圖表都一樣：一個五十萬點嘅散點圖，喺每個階段都沉重——Python、wire、瀏覽器。

仲有一個關於排序嘅微妙位。Delta 會按照送出嘅順序套用，但瀏覽器可能會合併或者批次處理佢哋，而佈局容器會令元素被插入而唔係追加。呢個就係點解你有時會見到元素「跳」入位置：container delta 到咗，然後 child delta 到咗，瀏覽器就重新排版嗰個區域。亦都係點解，如果你唔小心，寫入一個喺指令碼較早位置宣告但較後填充嘅 container，可能會造成可見嘅重新排序。Element tree 係真相來源，瀏覽器永遠都係向佢對齊。

實用指引：先送出輕量骨架（標題、標籤、spinner），做昂貴嘅工作，然後送出沉重嘅 payload。保持每個 payload 細小。`st.dataframe` 冇內建分頁功能——佢係虛擬化捲動嘅 grid。用 `column_config` 可以剪走你唔想運送嘅內容（將某欄嘅 config 設為 `None` 就會隱藏），分頁要自己用 `st.selectbox` 或者 `st.number_input` 做切片，或者引入第三方 grid（例如 `streamlit-aggrid`）。當頁面感覺遲鈍，先去睇瀏覽器嘅 network panel 或者 Streamlit 自己嘅計時日誌，先至考慮快取裝飾器——問題可能完全喺你 Python 嘅下游。

## Key Takeaway

Your Python call returns long before the browser paints; the real cost of a slow page is often serialising and shipping deltas, so emit skeletons early and keep payloads small.

## Related Concepts
- The Element Tree: How Streamlit Decides What to Draw, Move, and Erase
- Streamlit's Data Model: What 'Sending Data to the Browser' Actually Costs

## Diagram
```mermaid
flowchart TD
    A[Script calls st.dataframe] --> B[Delta appended to outbound queue]
    B --> C[Script keeps running]
    B --> D[Server thread flushes queue]
    D --> E[WebSocket transport]
    E --> F[Browser receives deltas]
    F --> G[Browser parses and builds DOM]
    G --> H[User sees content]
    C --> H
```
