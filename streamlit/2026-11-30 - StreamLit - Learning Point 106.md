---
title: "2026-11-30 - StreamLit - Learning Point 106"
tags:
  - learning
  - streamlit
created: 2026-11-30
---

# st.progress, st.spinner, and st.empty: Building a Live Status Line Without Leaving the Script Model

## English

A Streamlit script runs top to bottom, and each widget call appends an element to the page in order. So how do you show progress that updates while a loop is still running? The answer is that certain elements return a handle you can mutate in place. st.progress(0) returns an object with an update method; calling handle.progress(50) does not append a new progress bar — it changes the existing one in the browser. The same trick works with st.empty(), which returns a placeholder whose .write(), .markdown(), or .metric() calls replace whatever was there. Under the hood these are not magic: each mutation sends a small delta over the WebSocket that targets a specific element ID, and the frontend patches just that node. This is why a loop like `bar = st.progress(0); for i in range(100): bar.progress(i + 1)` shows a smoothly filling bar rather than a hundred stacked bars. It is also why st.spinner('Loading...') is a context manager: entering the block sends a spinner element, exiting removes it. The catch is that these updates only reach the browser if the script yields control long enough for the delta to flush. A tight CPU loop with no I/O may still show nothing until the loop ends, because the server thread is busy. If you need visible progress on a heavy computation, break it into chunks and let the loop naturally yield (or use st.fragment for scoped reruns). The mental model: progress bars and placeholders are mutable slots in the element tree, not new elements, and the browser sees each mutation as a targeted patch rather than a full redraw.

## 中文

Streamlit script 由頭行到尾，每個 widget 呼叫都會按次序喺頁面加一個元素。咁你點樣喺個 loop 仲行緊嘅時候顯示會更新嘅進度？答案係：有啲元素會回傳一個你可以就地改嘅 handle。st.progress(0) 回傳一個有 update 方法嘅物件；呼叫 handle.progress(50) 唔會加多條進度條——佢係改緊現有嗰條，喺瀏覽器度。同樣道理適用於 st.empty()，佢回傳一個 placeholder，你呼叫佢嘅 .write()、.markdown() 或者 .metric() 就會取代原本嗰個。底層唔係魔法：每次改動都係經 WebSocket 送一個細細粒嘅 delta，指定去某個元素 ID，前端就淨係補嗰個 node。所以 `bar = st.progress(0); for i in range(100): bar.progress(i + 1)` 呢個 loop 會顯示一條順滑填滿嘅進度條，而唔係一百條疊埋一齊。亦都解釋咗點解 st.spinner('Loading...') 係 context manager：入到 block 就送 spinner 元素，出 block 就移除。陷阱係：呢啲更新要個 script 讓出控制權夠長時間，啲 delta 先 flush 得到去瀏覽器。一個密密食 CPU、冇 I/O 嘅 loop 可能到 loop 完都乜都唔顯示，因為 server thread 忙緊。如果你想喺重運算度見到進度，就斬件做，等個 loop 自然讓出控制權（或者用 st.fragment 做 scoped rerun）。心法係：進度條同 placeholder 係元素樹入面可以改嘅格，唔係新元素，而瀏覽器見到每次改動都係針對性嘅 patch，唔係成頁重畫。

## Key Takeaway

Handles returned by st.progress and st.empty are mutable slots in the element tree — calling methods on them patches the existing node instead of appending a new one, which is how you get live progress inside a single script run.

## Related Concepts
- The Element Tree: How Streamlit Decides What to Draw, Move, and Erase
- The st.empty Placeholder as a Mutable Slot in the Element Tree

## Diagram
```mermaid
flowchart TD
    A[Script runs top to bottom] --> B[st.progress returns handle]
    B --> C[Handle stored in variable]
    C --> D[Loop calls handle.progress]
    D --> E[Delta sent over WebSocket]
    E --> F[Frontend patches element ID]
    F --> G[Same bar updates in place]
    D --> H[Loop must yield to flush]
    H --> E
```
