---
title: "2026-12-04 - StreamLit - Learning Point 115"
tags:
  - learning
  - streamlit
created: 2026-12-04
---

# The st.write Shortcut and Why Explicit Primitives Beat It in Real Code

## English

`st.write` is the first function most people learn, and it is genuinely magical: pass it a string and it renders markdown, pass it a DataFrame and it renders a table, pass it a matplotlib figure and it renders a chart, pass it a dict and it renders key-value pairs. It looks at the type of its argument and dispatches to the appropriate renderer. That polymorphism is wonderful for prototyping and terrible for maintenance, because the behaviour of a line of code depends on the runtime type of a variable that might be different tomorrow.

Consider a function that returns either a list of rows or a pandas DataFrame depending on how a query resolves. `st.write(result)` will render one as a bulleted list and the other as a table, with no warning. Six months later someone changes the query and the display silently changes shape. Worse, some types fall through to a generic string representation, so a custom object shows up as `<MyClass object at 0x7f...>` and nobody notices until a user asks why the page looks broken. Explicit primitives — `st.dataframe`, `st.markdown`, `st.json`, `st.text` — force you to state your intent, and they fail loudly when the type is wrong.

There is also a performance angle. `st.write` on a large DataFrame will render a table, but it does not let you configure column widths, number formats, or selection behaviour. `st.dataframe` accepts a `column_config` argument that does. `st.write` on a figure will embed it as an image, which means the browser receives a static raster rather than the interactive chart you might have wanted from `st.plotly_chart`. The shortcut hides a decision that you probably want to make deliberately.

A practical rule that many teams adopt: use `st.write` freely while exploring, then replace every call with an explicit primitive before merging. The replacement is usually a one-word change and it documents the type contract at the call site. Reading a file top to bottom, `st.dataframe(df)` tells you more than `st.write(df)` ever will, because it tells you the author knew what was coming.

One more trap: `st.write` accepts multiple arguments and will render them in sequence, which makes it tempting to use as a cheap layout tool. It is not a layout tool. It does not respect columns, containers, or alignment in the way the dedicated layout primitives do. When you find yourself chaining three `st.write` calls to build a header, reach for `st.markdown` with a heading, or `st.container` with a `st.columns` inside. The shortcut got you started; the explicit primitive gets you to production.

## 中文

`st.write` 係大部分人學 Streamlit 嘅第一個函數，而且真係幾神奇：你俾個字串佢，佢會渲染 markdown；俾個 DataFrame 佢，佢會渲染表格；俾個 matplotlib figure 佢，佢會渲染圖表；俾個 dict 佢，佢會渲染 key-value 對。佢會睇你傳入參數嘅類型，再分派去相應嘅渲染器。呢種多態性（polymorphism）用嚟做原型好正，但用嚟維護就好差，因為一行 code 嘅行為取決於一個變數嘅執行時類型，而個類型聽日可能已經唔同。

試想像一個函數，視乎 query 點樣解析，有時返一串 row，有時返一個 pandas DataFrame。`st.write(result)` 會將前者渲染成項目符號清單、後者渲染成表格，完全冇警告。半年後有人改咗個 query，顯示形狀就無聲無息咁變咗。更差嘅係，有啲類型會跌落通用字串表示，於是自訂物件就顯示成 `<MyClass object at 0x7f...>`，一直冇人發現，直到用戶問為什麼個頁面爛咗。明確嘅 primitive——`st.dataframe`、`st.markdown`、`st.json`、`st.text`——逼你講清楚意圖，而且類型唔啱嘅時候會大大聲咁失敗。

仲有性能角度。`st.write` 遇著大 DataFrame 會渲染成表格，但你唔可以配置欄寬、數字格式或者選取行為。`st.dataframe` 收一個 `column_config` 參數，可以做到。`st.write` 遇著 figure 會當圖片嵌入，即係瀏覽器收到嘅係一張靜態 raster，而唔係你原本可能想要嘅互動圖表（用 `st.plotly_chart` 才有）。呢個捷徑隱藏咗一個你其實想自己揀嘅決定。

好多團隊採用嘅實用規則係：探索階段隨便用 `st.write`，但合併之前將每個呼叫換成明確嘅 primitive。換嘅過程通常只係改一個字，但佢喺呼叫點記錄咗類型契約。由頭到尾讀一個檔案，`st.dataframe(df)` 講嘅嘢比 `st.write(df)` 多，因為佢話俾你聽作者知道會收到咩。

仲有一個陷阱：`st.write` 收多個參數，會順序渲染，令人忍唔住當佢係平價佈局工具。但佢唔係佈局工具。佢唔會好似專用佈局 primitive 咁尊重 columns、containers 或者對齊。當你發現自己要串三個 `st.write` 去砌個 header，就應該改用 `st.markdown` 加 heading，或者 `st.container` 裡面放 `st.columns`。捷徑幫你起步，明確嘅 primitive 幫你上生產。

## Key Takeaway

st.write is a type-dispatching convenience that hides decisions; replace it with explicit primitives like st.dataframe or st.markdown once the code leaves the prototype stage.

## Related Concepts
- The st.write Polymorphism
- Choosing the Right Display Primitive

## Diagram
```mermaid
flowchart TD
    A[Call st write with a value] --> B[Inspect runtime type]
    B --> C{Which type}
    C --> D[String renders markdown]
    C --> E[DataFrame renders table]
    C --> F[Figure renders image]
    C --> G[Unknown type renders string repr]
    D --> H[Display shape depends on runtime type]
    E --> H
    F --> H
    G --> H
    H --> I[Replace with explicit primitives]
```
