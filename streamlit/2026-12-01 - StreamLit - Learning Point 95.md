---
title: "2026-12-01 - StreamLit - Learning Point 95"
tags:
  - learning
  - streamlit
created: 2026-12-01
---

# The st.fragment Decorator in Depth: Scoped Reruns, Return Values, and the Fragment Boundary

## English

A fragment is a function decorated with @st.fragment that Streamlit treats as its own rerun unit. When a widget inside a fragment fires, only that fragment's body re-executes; the rest of the script — the expensive query, the model load, the header rendering — is left alone. This is the single biggest lever for making a Streamlit app feel responsive, because the default model reruns the entire script top to bottom on every interaction. The mental model is a boundary: everything inside the decorated function is a mini-script, everything outside is the surrounding page that only reruns when something outside the fragment changes.

Fragments can also be invoked with a run_every argument, which turns them into a polling loop. The fragment re-executes on a timer, and because it is scoped, the poll does not drag the whole page with it. This is how you build a live dashboard tile that refreshes every few seconds while the rest of the page stays still. The timer lives on the server; the browser is not polling. If the fragment's body is slow, the next tick waits for the current one to finish rather than piling up, so a run_every of one second against a two-second body effectively becomes a two-second cadence.

The subtle part is the fragment boundary and state. Widgets inside a fragment still have keys, and those keys still participate in session_state, but a widget inside a fragment cannot be read from outside the fragment in the same run — the outer script has already executed by the time the fragment runs. If you need to communicate outward, the fragment should write to st.session_state explicitly, and the outer script reads that value on its next rerun. The reverse direction works naturally: the fragment reads session_state at the start of its body like any other code. Think of it as a one-way mirror during a fragment run, with session_state as the message board between runs.

Fragments return values, and this is underused. If your fragment function ends with a return statement, the caller receives that value on the run where the fragment executes. That lets you write a fragment that renders a small form and returns the parsed result, then branch on it outside. Be careful with ordering: on a run triggered by a widget inside the fragment, the outer script runs first (using the previous return value), then the fragment runs and produces a new one. The new value is only visible on the next outer rerun. If you find yourself surprised by stale values, you are almost certainly reading a fragment's return before it has produced the fresh one.

Finally, fragments are not free. Each fragment introduces a boundary that Streamlit must track, and nesting fragments or having many of them on a page adds bookkeeping. The rule of thumb: use a fragment when the work inside is expensive relative to the work outside, or when you want a self-contained interactive island (a chat input, a live chart, a small editor). Do not fragment everything reflexively — if the whole page is cheap, the default rerun is simpler and easier to reason about. And remember that a fragment does not isolate exceptions: an uncaught error inside a fragment still surfaces in the app, and the fragment's own state on the next tick may be inconsistent with what the user last saw.

## 中文

Fragment 係一個用 @st.fragment 裝飾嘅函數，Streamlit 會將佢當成自己嘅 rerun 單位。當 fragment 入面嘅組件觸發，只有嗰個 fragment 嘅內容會重新執行；腳本其餘部分——昂貴嘅查詢、模型載入、頁首渲染——都唔受影響。呢個係令 Streamlit 應用感覺靈敏嘅最大槓桿，因為預設模型係每次互動都成個腳本由頭到尾重跑。心智模型係一條界線：裝飾函數入面所有嘢係一個迷你腳本，外面係周圍嘅頁面，只有當外面嘅嘢變咗先會重跑。

Fragment 亦可以用 run_every 參數呼叫，令佢變成一個輪詢迴圈。Fragment 會按計時器重新執行，而因為佢係有範圍嘅，輪詢唔會拖住成頁。呢個就係點樣建立一個每幾秒刷新嘅即時儀表板磚，而頁面其餘部分保持靜止。計時器住喺伺服器；瀏覽器冇喺度輪詢。如果 fragment 內容慢，下一個 tick 會等當前嗰個完成，唔會堆積，所以對一個兩秒內容設定 run_every 一秒，實際上會變成兩秒節奏。

微妙嘅地方係 fragment 邊界同狀態。Fragment 入面嘅組件仍然有 key，嗰啲 key 仍然參與 session_state，但 fragment 入面嘅組件喺同一次執行入面冇辦法由外面讀取——因為 fragment 執行嗰陣，外層腳本已經跑完。如果你需要向外溝通，fragment 應該明確寫入 st.session_state，而外層腳本喺下一次 rerun 讀返嗰個值。反方向自然運作：fragment 喺佢內容開頭讀 session_state，同其他程式碼一樣。將佢想像成 fragment 執行期間嘅單向鏡，而 session_state 係執行之間嘅留言板。

Fragment 會回傳值，而呢點比較少人用。如果你嘅 fragment 函數以 return 結尾，呼叫者會喺 fragment 執行嗰次收到嗰個值。咁你就可以寫一個渲染小表單並回傳解析結果嘅 fragment，然後喺外面分支。要小心次序：當一次執行係由 fragment 入面嘅組件觸發，外層腳本會先跑（用緊上一個回傳值），然後 fragment 跑並產生新嘅。新值要等到下一次外層 rerun 先見到。如果你發現自己被過時嘅值嚇親，你幾乎肯定係喺 fragment 產生新值之前就讀咗佢嘅回傳。

最後，fragment 唔係免費。每個 fragment 都引入一條 Streamlit 要追蹤嘅界線，而巢狀 fragment 或者一頁有好多個都會增加簿記開銷。經驗法則：當入面嘅工作相對外面昂貴，或者你想要一個自成一體嘅互動小島（聊天輸入、即時圖表、小型編輯器）先至用 fragment。唔好反射式咁將所有嘢 fragment 化——如果成頁都便宜，預設 rerun 更簡單亦更容易推理。仲要記住 fragment 唔會隔離例外：fragment 入面未捕捉嘅錯誤仍然會喺應用浮現，而 fragment 喺下一個 tick 嘅狀態可能同用戶最後見到嘅唔一致。

## Key Takeaway

A fragment is a scoped rerun boundary: it isolates expensive work and enables timer-based polling, but its return value and session_state writes only become visible to the outer script on the next rerun.

## Related Concepts
- @st.fragment
- run_every polling

## Diagram
```mermaid
flowchart TD
    A[User interaction inside fragment] --> B{Widget inside fragment}
    B --> C[Only fragment body reruns]
    C --> D[Outer script stays untouched]
    D --> E[Fragment reads session state]
    E --> F[Fragment writes session state]
    F --> G[Outer script reruns later]
    G --> H[Outer script reads state]
```
