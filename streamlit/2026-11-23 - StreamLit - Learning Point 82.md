---
title: "2026-11-23 - StreamLit - Learning Point 82"
tags:
  - learning
  - streamlit
created: 2026-11-23
---

# Widgets That Return Nothing: Buttons, Downloads, and the Value You Never Get

## English

Most Streamlit widgets return a value you can inspect: st.slider gives you a number, st.text_input gives you a string. A handful of widgets break that pattern. st.button returns True only on the rerun that immediately follows a click, and False on every other run. st.download_button behaves similarly. st.form_submit_button returns True only on the rerun triggered by submission. This is not a quirk — it is a direct consequence of the script model. There is no persistent 'the button is pressed' state, because the button does not exist between runs; it is re-created every time your script executes.

That one-shot return value is why the classic pattern looks like this: `if st.button("Go"): do_work()`. The condition is true for exactly one script run. If you want the result of that work to survive into later runs, you must put it somewhere durable — session state, a cache, a file, a database. If you forget, the next widget interaction (say, moving a slider) triggers a fresh run where the button returns False, and your result vanishes. This is the single most common bug in beginner Streamlit apps, and it is not a bug at all; it is the framework doing exactly what its model says.

st.download_button is worth studying separately because it has a subtlety around data generation. The data argument is evaluated on every rerun, whether or not anyone clicks. If you build a large CSV or a zip of results inline, you pay that cost every time the script runs, even when the download is never used. The fix is to generate the payload lazily or cache it, and only build it when the button's condition is meaningful. Some developers wrap the generation in a cached function keyed on the inputs, so the bytes are computed once and reused across reruns.

A related pattern is the 'toggle' illusion. There is no st.toggle that returns True until you click it again; st.toggle (and st.checkbox) do return a persistent value, because they are stateful widgets whose state lives in the widget state store. The distinction is: buttons are events, checkboxes and toggles are state. Events fire once; state persists. Mixing the two up leads to code that tries to treat a button like a checkbox and wonders why the value flips back. If you genuinely need a toggle-like button, you implement it with session state: flip a boolean in session state when the button fires, and read that boolean elsewhere.

Finally, note the interaction with forms. Inside a form, widgets do not trigger reruns individually; only the submit button does. That means a text input inside a form does not return an updated value until the form is submitted, and a button inside a form (other than the submit button) behaves differently from one outside. Understanding which widgets are events and which are state — and where forms change the timing — is the mental model that makes the one-shot return values stop feeling surprising.

## 中文

大部分 Streamlit 組件會回傳一個你可以檢查嘅值：st.slider 俾你一個數字，st.text_input 俾你一個字串。有幾個組件打破呢個模式。st.button 只會喺緊接住撳掣之後嗰次重跑回傳 True，其他每次運行都係 False。st.download_button 行為類似。st.form_submit_button 只會喺提交觸發嗰次重跑回傳 True。呢個唔係怪癖——佢係腳本模型嘅直接後果。冇一個持久嘅「按鈕被撳」狀態，因為按鈕喺兩次運行之間唔存在；佢喺你腳本每次執行時都會被重新建立。

呢個一次性回傳值就係點解經典模式長成咁：`if st.button("Go"): do_work()`。條件只喺一次腳本運行入面為真。如果你想嗰個工作嘅結果留存到之後嘅運行，你必須將佢放喺某個持久嘅地方——session state、快取、檔案、資料庫。如果你唔記得，下一個組件互動（例如拉一拉 slider）就會觸發一次新運行，按鈕回傳 False，你嘅結果就消失。呢個係初學者 Streamlit 應用最常見嘅 bug，而佢根本唔係 bug；佢係框架完全按照佢嘅模型行事。

st.download_button 值得分開研究，因為佢喺資料生成方面有個微妙之處。data 參數喺每次重跑都會被求值，無論有冇人撳。如果你即場建立一個大型 CSV 或者一堆結果嘅 zip，你每次腳本運行都要付呢個成本，即使下載從來冇被用到。解決方法係延遲生成 payload 或者快取佢，只喺按鈕條件有意義嗰陣先建立。有啲開發者會將生成包喺一個以輸入為 key 嘅快取函數入面，咁 bytes 就只會計算一次，跨重跑重用。

一個相關模式係「切換」嘅錯覺。冇一個 st.toggle 要你再撳一次先回傳 True；st.toggle（同 st.checkbox）的確回傳一個持久值，因為佢哋係有狀態組件，狀態住喺 widget 狀態儲存入面。分別係：按鈕係事件，checkbox 同 toggle 係狀態。事件只會觸發一次；狀態會持續。將兩者搞亂會令你寫出啲程式碼，試圖將按鈕當 checkbox 用，然後奇怪點解個值會彈返轉頭。如果你真係需要一個似 toggle 嘅按鈕，你可以用 session state 實作：按鈕觸發時喺 session state 翻轉一個布林值，然後喺其他地方讀嗰個布林值。

最後，留意同表單嘅互動。喺表單入面，組件唔會逐個觸發重跑；只有提交按鈕會。即係話表單入面嘅文字輸入要等到表單提交先會回傳更新後嘅值，而表單入面嘅按鈕（提交按鈕以外）行為同表單外面嘅唔同。理解邊啲組件係事件、邊啲係狀態——以及表單喺邊度改變時序——就係令一次性回傳值唔再覺得意外嘅心智模型。

## Key Takeaway

Buttons return True for exactly one rerun because they are events, not state — persist anything you care about, or it disappears on the next interaction.

## Related Concepts
- Event vs state widgets
- st.form

## Diagram
```mermaid
flowchart TD
    A[User clicks button] --> B[Streamlit reruns script]
    B --> C[Button recreated]
    C --> D[Button returns True]
    D --> E[Work executed]
    E --> F[Result stored in session state]
    F --> G[Next interaction reruns script]
    G --> H[Button returns False again]
```
