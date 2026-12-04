---
title: "2026-12-05 - StreamLit - Learning Point 119"
tags:
  - learning
  - streamlit
created: 2026-12-05
---

# Choosing Between st.write and Explicit Primitives: Why Less Magic Is More

## English

st.write is the friendliest function in Streamlit. Pass it a string and it renders markdown; pass it a dataframe and it renders a table; pass it a matplotlib figure and it renders a chart; pass it a dict and it pretty-prints it. This polymorphism is great for prototyping — you can dump any object and see what it looks like. But in any app that will be used by other people, st.write is a liability. The problem is that its output depends on the type of whatever you pass it, and that type can change at runtime. A function that returns a dataframe in the happy path and an error string in the sad path will render very differently through st.write, and the user will see a raw error message where a table used to be. Worse, st.write silently ignores things it does not know how to render, so a bug that produces an unexpected type may simply vanish from the page. The explicit primitives — st.markdown, st.dataframe, st.metric, st.text, st.code, st.json — each have a fixed rendering contract. st.markdown always renders markdown; if you pass it a dataframe, it will stringify it, which is wrong but at least visible. st.dataframe always renders a table; if you pass it a string, it will raise or render a one-column table, which is loud and obvious. That loudness is the point. In production code, you want the framework to complain when your data is the wrong shape, not to paper over it. A useful rule of thumb: use st.write when you are exploring in a notebook or a throwaway prototype, and switch to explicit primitives the moment the app has another user. It costs a few more lines and buys you predictable rendering, better error messages, and a page that does not change shape when an upstream function changes its return type. The same reasoning applies to st.write's handling of multiple arguments: it will happily print a tuple of unrelated objects, which is convenient in a debug session and confusing in a shipped app.

## 中文

st.write 係 Streamlit 入面最友善嘅函式。傳個字串畀佢，佢會 render markdown；傳個 dataframe，佢會 render 表格；傳個 matplotlib figure，佢會 render 圖表；傳個 dict，佢會靚靚咁印出嚟。呢種多型性喺做 prototype 嗰陣好正——你可以將任何物件倒出嚟睇下佢係咩樣。但喺任何會畀其他人用嘅 app 入面，st.write 就係一個負累。問題係佢嘅輸出取決於你傳畀佢嘅嘢嘅型別，而個型別喺 runtime 係會變嘅。一個函式喺正常路徑回傳 dataframe，喺出錯路徑回傳錯誤字串，透過 st.write 出嚟就會完全唔同樣，使用者會喺本來顯示表格嘅位見到一句原始錯誤訊息。更差嘅係，st.write 對佢唔識 render 嘅嘢會靜靜雞忽略，所以一個產生意外型別嘅 bug，可能就咁喺頁面上消失得無影無蹤。明確嘅 primitives——st.markdown、st.dataframe、st.metric、st.text、st.code、st.json——每一個都有固定嘅 render 契約。st.markdown 永遠 render markdown；你傳個 dataframe 畀佢，佢會將佢轉做字串，咁係錯，但至少你睇得到。st.dataframe 永遠 render 表格；你傳個字串畀佢，佢會拋錯或者 render 一張單欄表格，好嘈、好明顯。嗰種「嘈」正正就係重點。喺 production 程式碼入面，你想框架喺你嘅資料形狀錯嗰陣投訴，而唔係幫你遮住。一個好用嘅經驗法則：喺 notebook 或者用完即棄嘅 prototype 度探索嗰陣用 st.write，一有第二個使用者就即刻轉用明確嘅 primitives。咁做會多幾行，但換嚟可預測嘅 render、更好嘅錯誤訊息，同一個唔會因為上游函式改咗回傳型別而變形嘅頁面。同樣道理適用於 st.write 處理多個引數：佢會好樂意咁印一堆無關物件出嚟，喺 debug 環節好方便，喺出街嘅 app 就好令人困惑。

## Key Takeaway

st.write is a prototyping convenience whose output depends on runtime types; explicit primitives like st.dataframe and st.markdown have fixed contracts and fail loudly, which is what you want once anyone else uses the app.

## Related Concepts
- The st.write Polymorphism: One Function, Many Renderers, and the Surprises In Between
- The st.write Shortcut and Why Explicit Primitives Beat It in Real Code

## Diagram
```mermaid
flowchart TD
    A[Data object passed] --> B{Using stwrite}
    B --> C[Type inspected at runtime]
    C --> D[Output shape depends on type]
    D --> E[Type changes upstream]
    E --> F[Silent wrong render or vanish]
    B --> G[Use explicit primitives]
    G --> H[Fixed loud contract]
```
