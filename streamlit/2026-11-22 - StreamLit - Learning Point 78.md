---
title: "2026-11-22 - StreamLit - Learning Point 78"
tags:
  - learning
  - streamlit
created: 2026-11-22
---

# The Widget Tree vs. the Python Call Stack: Why Widgets Do Not Remember Their Own Values

## English

A common mental model bug: people assume that because `st.slider()` returns a number, the slider itself is storing that number somewhere. It is not. On every rerun, the Python interpreter starts at line one of your script, hits `st.slider(...)` again, and Streamlit looks up the widget's identity in a per-session registry keyed by (label, key, type, and other parameters). If a matching entry exists, the current frontend value is returned; if not, the widget is created fresh and its `value=` default is used. The number you get back is a lookup result, not a stored attribute of the widget object.

This explains a whole family of confusing behaviours. If you construct a slider label dynamically — say `st.slider(f"Threshold {n}")` inside a loop — and `n` changes, the label changes, the identity key changes, and Streamlit treats it as a brand-new widget. The user's previous drag disappears and the slider snaps back to its default. The fix is to pass a stable `key=` argument so the identity survives label churn. Similarly, if you conditionally show a widget inside an `if` block that stops being true, the widget's entry is eventually garbage-collected from the session state, and its value is gone.

The registry lives in `st.session_state` under the hood (widget state is exposed through `st.session_state[key]` once you assign a key). That is why `st.session_state` and widgets can appear to fight each other: setting `st.session_state["my_key"] = 5` before a widget with `key="my_key"` is instantiated will seed that widget's value on the next run. Setting it after the widget has already been instantiated in the same run raises an error, because the widget already consumed the value for this pass.

Another consequence: widgets are not objects you can pass around and mutate. There is no `slider.set_value(3)` API. To change a widget's value programmatically you must change `st.session_state[<key>]` and then trigger a rerun (either naturally, by the user interacting with something else, or explicitly via `st.rerun()`). This is the same pattern as a controlled component in React: the framework owns the DOM value, and Python owns the source of truth via state.

Once you internalise this, the framework stops feeling magical and starts feeling predictable. Every widget call is a request: 'give me the current value for this identity, or create one with this default.' The Python variable you assign it to is just a local binding for the duration of one script run. Nothing persists except the registry, and the registry is keyed by identity, not by variable name.

## 中文

一個常見嘅心智模型錯誤：好多人以為 `st.slider()` 會回傳一個數字，就等於個 slider 自己喺某處儲住嗰個數字。其實唔係。每次重跑，Python 解釋器都由你 script 第一行開始行，再次撞到 `st.slider(...)`，然後 Streamlit 就喺每個 session 嘅 registry 入面，用（label、key、type 同其他參數）做 key 去搵呢個 widget 嘅身份。如果搵到相符嘅 entry，就回傳前端目前嘅值；如果搵唔到，就當係全新 widget，用你俾嘅 `value=` 做預設值。你攞到手嘅數字係一個 lookup 結果，唔係 widget 物件自己嘅屬性。

咁就解釋咗一堆令人抓狂嘅行為。例如你喺 loop 入面用動態 label 建 slider——`st.slider(f"Threshold {n}")`——而 `n` 一變，label 就變，身份 key 就變，Streamlit 就當佢係一個全新 widget。用戶之前拉過嘅位置即刻消失，slider 彈返去預設值。解法係俾一個穩定嘅 `key=` 參數，令身份唔受 label 改動影響。同樣道理，如果你喺一個 `if` block 入面有條件咁顯示 widget，而個條件之後唔再成立，嗰個 widget 嘅 entry 最終會被 session state 回收，佢嘅值就冇咗。

個 registry 其實收埋喺 `st.session_state` 底下（你一俾 key，widget state 就會經 `st.session_state[key]` 曝露出嚟）。所以 `st.session_state` 同 widget 有時會好似打架：如果你喺 widget 被實例化之前設定 `st.session_state["my_key"] = 5`，下一次 run 就會用呢個值去 seed 嗰個 widget。但如果你喺同一 run 入面、widget 已經實例化之後才設定，就會報錯，因為 widget 喺呢一輪已經消耗咗個值。

另一個後果：widget 唔係你可以周圍傳同改嘅物件。冇 `slider.set_value(3)` 呢種 API。想用程式改 widget 嘅值，你要改 `st.session_state[<key>]`，然後觸發重跑（可以係用戶同其他嘢互動自然觸發，或者用 `st.rerun()` 明示）。呢個同 React 嘅 controlled component 一樣：framework 擁有 DOM 值，Python 透過 state 擁有真實來源。

一旦你內化咗呢點，個 framework 就唔再神奇，而係變得可預測。每個 widget 呼叫都係一個請求：「俾我呢個身份目前嘅值，或者用呢個預設值開一個。」你 assign 落去嘅 Python 變數，只係一次 script run 期間嘅 local binding。除咗個 registry 之外，乜都唔會持久，而個 registry 係用身份做 key，唔係用變數名。

## Key Takeaway

Widgets do not store their own values; Streamlit looks them up by identity on every rerun, so stable keys are what make widget state feel persistent.

## Related Concepts
- The Widget Identity System
- st.session_state

## Diagram
```mermaid
flowchart TD
    A[Script rerun starts at line one] --> B[st slider call reached]
    B --> C[Build identity key from label key type params]
    C --> D{Matching entry in session registry}
    D -->|Yes| E[Return current frontend value]
    D -->|No| F[Create fresh widget]
    F --> G[Use value default]
    E --> H[Value is lookup result not stored attribute]
    G --> H
```
