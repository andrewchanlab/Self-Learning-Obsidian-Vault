---
title: "2026-12-11 - StreamLit - Learning Point 135"
tags:
  - learning
  - streamlit
created: 2026-12-11
---

# The Script's Second Job: Why Side Effects Must Be Repeatable

## English

Every Streamlit script run is a fresh execution, so any side effect you write — writing a file, calling a payment API, sending an email, appending a row to a database — will fire again and again unless you deliberately guard it. This is the practical consequence of the rerun model, and it is the single most common source of bugs in real Streamlit apps. A script that looks like a straightforward linear program behaves more like a function called once per user interaction, and the framework does not warn you when your code is not idempotent.

Consider a button that submits an order. The naive version calls `submit_order(...)` at module level, right after the button widget. That works the first time, but the next time any widget changes, the whole script reruns and `submit_order` fires again — possibly with the same arguments, possibly with different ones, but always unguarded. The fix is not to wrap everything in `if st.button(...)`, because that only helps when the button was the thing clicked; the fix is to make the side effect conditional on a specific, explicit trigger and to record that you have already done it, typically in `st.session_state` or via a callback that runs exactly once per event.

The mental model that helps is to think of the script body as a pure function from inputs to a rendered page, with side effects pushed to the edges. Anything that mutates the outside world — filesystem, network, database, external service — should live behind an explicit event or a callback, never in the straight-line path. A useful discipline is to ask, for every line: 'If this line ran three more times right now, would anything break?' If the answer is yes, that line needs a guard.

Caching interacts with this in a subtle way. `st.cache_data` will not call your function again when the arguments hash to the same value, which means a cached function that has a side effect will do the side effect once and then silently skip it forever — not what you want if the side effect was the point. Caching is for pure computations; side effects belong in callbacks or in code paths guarded by explicit session state flags.

A practical habit: separate your script into a 'compute' section (pure functions, cacheable, safe to rerun) and an 'act' section (side effects, guarded, triggered by events). When you review a Streamlit app, look at every line that touches the outside world and ask what happens on the next rerun. If the answer is 'it runs again', you have found the bug before the user does.

## 中文

每一次 Streamlit 腳本運行都係一次全新執行，所以任何副作用——寫檔案、呼叫付款 API、寄電郵、喺資料庫加一行——除非你刻意加咗守衛，否則會一次又一次咁觸發。呢個就係 rerun 模型嘅實際後果，亦係真實 Streamlit 應用最常見嘅 bug 來源。一個睇落好似普通線性程式嘅腳本，其實更似一個「每次使用者互動就呼叫一次」嘅函數，而框架唔會喺你嘅程式碼唔係 idempotent 嘅時候提醒你。

試想像一個提交訂單嘅按鈕。最天真嘅寫法係喺按鈕 widget 之後，喺模組層面直接呼叫 `submit_order(...)`。第一次冇問題，但下次任何 widget 一變，整個腳本重跑，`submit_order` 又再觸發——可能參數一樣，可能唔同，但總之冇守衛。正確做法唔係將所有嘢塞入 `if st.button(...)`，因為咁樣只喺「撳嘅就係嗰粒掣」嘅時候有效；正確做法係令副作用只喺一個明確、具體嘅觸發條件下發生，並且記錄低你已經做過，通常放喺 `st.session_state`，或者用一個每次事件只跑一次嘅 callback。

有幫助嘅心智模型係：將腳本主體睇成一個由輸入到渲染頁面嘅純函數，副作用全部推到邊緣。任何會改變外部世界嘅嘢——檔案系統、網絡、資料庫、外部服務——都應該收喺明確事件或者 callback 後面，唔好行喺直線路徑上面。一個好用嘅紀律：對每一行問一句「如果呢行而家再跑多三次，會唔會有嘢爆？」如果答案係「會」，嗰行就需要守衛。

快取同呢件事嘅互動幾微妙。當參數 hash 到同一個值，`st.cache_data` 唔會再呼叫你嘅函數，即係一個有副作用嘅快取函數會做一次副作用，之後永遠靜靜雞跳過——如果副作用先係重點，咁就唔係你想要嘅嘢。快取係俾純計算用；副作用應該放喺 callback，或者放喺由明確 session state 標記守衛嘅程式路徑。

一個實用習慣：將腳本分成「計算」部分（純函數、可快取、重跑安全）同「行動」部分（副作用、有守衛、由事件觸發）。當你 review 一個 Streamlit 應用，睇下每一行掂到外部世界嘅程式碼，問下「下一次 rerun 會發生咩事」。如果答案係「佢會再跑一次」，你就喺使用者之前搵到個 bug 喇。

## Key Takeaway

Treat the script body as a pure function of inputs and push every side effect behind an explicit event guard, because the next rerun will happily run it again.

## Related Concepts
- Idempotent script bodies
- Callbacks vs inline code

## Diagram
```mermaid
flowchart TD
    A[User interaction] --> B[Script reruns from top]
    B --> C[Side effect line at module level]
    C --> D[Side effect fires again]
    D --> E[Duplicate order or email or row]
    B --> F[Guard with explicit trigger]
    F --> G[Record in session state]
    G --> H[Side effect runs once]
```
