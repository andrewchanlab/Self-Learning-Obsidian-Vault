---
title: "2026-12-05 - StreamLit - Learning Point 118"
tags:
  - learning
  - streamlit
created: 2026-12-05
---

# Reading the Widget Return Value Without Falling Into the None Trap

## English

Every Streamlit widget call returns a value, and that value is a plain Python object — a string, a number, a list, a dict, a boolean. There is no wrapper, no observable, no proxy. This simplicity is one of Streamlit's great strengths, but it hides a subtle trap that trips up almost everyone the first time. The trap is this: the value you get back on this run is not necessarily the value the user has chosen in the browser right now. It is the value that was recorded in the widget's state at the start of this run. If the user changes a slider and that change triggers a rerun, the new run sees the new value. But if your code changes the widget's parameters mid-run — for example, you call `st.slider('x', 0, 10)` and later in the same script call `st.slider('x', 0, 100)` — the second call refers to the same widget identity, and Streamlit will complain or behave in ways that surprise you. A related trap is the default value. `st.text_input('Name')` returns an empty string on the first run, not None. `st.selectbox('Pick', ['a', 'b'])` returns 'a', not None. `st.checkbox('Agree')` returns False. `st.button('Go')` returns False until clicked. If your code does `if st.button('Go'): do_something()` — that is fine, because you are checking truthiness on this run. But if your code does `value = st.button('Go')` and then uses `value` on a later run without re-calling the widget, you will get whatever was captured, which is almost always the wrong thing. The reliable pattern is: call the widget every run, capture its return value into a local variable, and use that variable only within the same run. If you need the value to survive across runs, put it in st.session_state explicitly. This is why the Streamlit docs warn against treating widget return values as persistent state: they are snapshots of the widget's state at the moment the script ran, not live handles into the browser.

## 中文

每個 Streamlit widget 呼叫都會回傳一個值，而嗰個值係一個普通嘅 Python 物件——字串、數字、list、dict、boolean。冇 wrapper、冇 observable、冇 proxy。呢種簡單性係 Streamlit 嘅一大優勢，但佢亦都藏住一個幾乎人人第一次都會踩嘅陷阱。個陷阱係咁嘅：你今次 run 攞到嘅值，唔一定係用戶而家喺瀏覽器揀緊嘅值。佢係今次 run 開始嗰陣，記錄喺 widget state 入面嘅值。如果用戶改咗個 slider，而嗰個改動觸發重跑，新一次 run 就會見到新值。但如果你嘅程式碼喺 run 中途改咗 widget 嘅參數——例如你呼叫 `st.slider('x', 0, 10)`，然後喺同一個 script 稍後再呼叫 `st.slider('x', 0, 100)`——第二次呼叫指住同一個 widget 身份，Streamlit 會投訴或者做出令你意外嘅行為。另一個相關陷阱係預設值。`st.text_input('Name')` 第一次 run 回傳空字串，唔係 None。`st.selectbox('Pick', ['a', 'b'])` 回傳 'a'，唔係 None。`st.checkbox('Agree')` 回傳 False。`st.button('Go')` 未撳之前回傳 False。如果你寫 `if st.button('Go'): do_something()`——冇問題，因為你係喺今次 run 檢查 truthiness。但如果你寫 `value = st.button('Go')`，然後喺之後一次 run 用 `value` 而唔重新呼叫個 widget，你就會攞到當時捕捉咗嘅嘢，而嗰樣嘢幾乎每次都係錯嘅。可靠嘅做法係：每次 run 都呼叫個 widget，將回傳值存入 local 變數，並且只喺同一次 run 入面用嗰個變數。如果你需要個值跨 run 生存，就明確咁放入 st.session_state。呢個就係點解 Streamlit 文件會警告唔好將 widget 回傳值當成持久狀態：佢哋係 script 執行嗰一刻 widget 狀態嘅快照，而唔係直達瀏覽器嘅實時手柄。

## Key Takeaway

Widget return values are per-run snapshots, not live handles — call the widget every run, use its return value only within that run, and put anything that must persist into st.session_state.

## Related Concepts
- Widget Return Values and the Default-Value Trap
- The Widget Tree vs. the Python Call Stack: Why Widgets Do Not Remember Their Own Values

## Diagram
```mermaid
flowchart TD
    A[Run script starts] --> B[Call widget every run]
    B --> C[Widget returns plain Python value]
    C --> D[Capture value in local variable]
    D --> E[Use variable only this run]
    E --> F{Need value across runs}
    F -->|Yes| G[Store in session_state]
    F -->|No| H[Discard on rerun]
    G --> H
```
