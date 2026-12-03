---
title: "2026-11-29 - StreamLit - Learning Point 104"
tags:
  - learning
  - streamlit
created: 2026-11-29
---

# The st.dataframe vs st.table vs st.data_editor Decision: Three Views of the Same Rows

## English

Streamlit gives you at least three ways to put a table on screen, and they are not cosmetic variants — they have different rendering models and different costs. st.table renders every row as static HTML. That sounds fine until your dataframe has ten thousand rows: the browser must lay out ten thousand table rows, the page becomes enormous, and scrolling stutters. st.table is meant for small, fixed summaries — a handful of rows you want to look like a printed table. st.dataframe is the workhorse: it renders a virtualised, scrollable, sortable grid that only draws the rows currently visible, so a million-row dataframe is fine as long as the data transfer is acceptable. st.data_editor is st.dataframe with the cells made editable, returning the edited dataframe as its value. Choosing wrongly is one of the most common causes of a Streamlit app that feels sluggish for no obvious reason.

The second distinction is what comes back. st.table returns nothing useful — it is pure output. st.dataframe returns a selection object when you enable selection (row or column selection), which is how you let a click on a row drive the rest of the app. st.data_editor returns a dataframe containing the user's edits, and this is where the subtlety bites: the returned dataframe is the *full* table with edits applied, not a diff. On every rerun you get a fresh copy, so if you feed it straight back into st.session_state you must decide whether the source of truth is your original data or the edited version — and you must handle the case where the user edits, then the underlying data changes, then they edit again. The st.column_config system exists precisely to constrain what edits are legal (a number column with min/max, a selectbox column with fixed options, a checkbox column), which prevents a whole class of validation bugs downstream.

The third distinction is payload and formatting. All three send the data to the browser, but st.dataframe sends it in a compact columnar form and lets the browser do sorting and scrolling client-side, whereas st.table sends rendered HTML per cell. Column formatting — number formats, progress bars, links, images — is expressed through st.column_config and only applies to st.dataframe and st.data_editor; st.table ignores it. If your table needs a formatted currency column, that alone pushes you to st.dataframe.

A practical decision procedure: if the table is small and purely for reading, st.table is fine and simplest. If it is large, or you want sorting, or you want column formatting, use st.dataframe. If the user must change values, use st.data_editor with an explicit column_config, and treat its return value as untrusted input that you validate before writing anywhere. And in all three cases, remember the table is rebuilt on every rerun — a table built from an expensive query will be rebuilt every time any widget changes unless the query is cached, which is why table-heavy apps live or die by their caching discipline.

## 中文

Streamlit 至少給你三種把表格放上螢幕的方法，它們不是外觀上的變體——它們有不同的渲染模型和不同的成本。st.table 把每一行渲染成靜態 HTML。聽起來沒問題，直到你的 dataframe 有一萬行：瀏覽器要排版一萬個表格行，頁面變得巨大，捲動會卡頓。st.table 是為小型、固定的摘要而設——幾行你想它看起來像印刷表格的資料。st.dataframe 是主力：它渲染一個虛擬化、可捲動、可排序的網格，只繪製目前可見的行，所以一百萬行的 dataframe 也沒問題，只要資料傳輸可接受。st.data_editor 就是把 st.dataframe 的儲存格變成可編輯，並把編輯後的 dataframe 作為回傳值。選錯是 Streamlit 應用無故感覺遲緩的最常見原因之一。

第二個區別是回傳什麼。st.table 不返回任何有用的東西——它是純輸出。st.dataframe 在你啟用選取（行選取或列選取）時返回一個選取物件，這就是讓點選某一行驅動應用其餘部分的方法。st.data_editor 返回一個包含使用者編輯的 dataframe，微妙之處就在這裡：回傳的 dataframe 是套用了編輯的*完整*表格，不是差異。每次 rerun 你都得到一份新副本，所以如果你直接把它塞回 st.session_state，你必須決定真相的來源是你原始資料還是編輯後的版本——而且你必須處理使用者編輯、底層資料改變、然後再編輯的情況。st.column_config 系統正是為了約束哪些編輯合法而存在（有 min/max 的數字欄、有固定選項的 selectbox 欄、checkbox 欄），這防止了下游一整類的驗證錯誤。

第三個區別是傳輸量和格式化。三者都把資料送到瀏覽器，但 st.dataframe 以緊湊的欄式形式傳送，並讓瀏覽器在客戶端做排序和捲動，而 st.table 則逐格傳送渲染好的 HTML。欄格式化——數字格式、進度條、連結、圖片——透過 st.column_config 表達，只適用於 st.dataframe 和 st.data_editor；st.table 會忽略它。如果你的表格需要格式化的貨幣欄，單是這一點就把你推向 st.dataframe。

實用的決策程式：如果表格小而且純粹用來閱讀，st.table 沒問題而且最簡單。如果它很大，或者你想要排序，或者你想要欄格式化，就用 st.dataframe。如果使用者必須改變數值，就用 st.data_editor 並附上明確的 column_config，並把它回傳的值當作未受信任的輸入，在寫到任何地方之前先驗證。而在三種情況下都要記住，表格在每次 rerun 都會重建——由昂貴查詢建立的表格，除非查詢有快取，否則任何元件改變都會重建，這就是為什麼表格密集的應用成敗取決於它們的快取紀律。

## Key Takeaway

st.table, st.dataframe, and st.data_editor differ in rendering cost and return value, so pick by table size and whether the user must edit, and always validate what st.data_editor hands back.

## Related Concepts
- st.column_config
- st.dataframe

## Diagram
```mermaid
flowchart TD
    A[Dataframe rows] --> B{Choose view}
    B --> C[st table static HTML]
    B --> D[st dataframe virtual grid]
    B --> E[st data editor editable grid]
    C --> F[All rows rendered]
    F --> G[Slow on large data]
    D --> H[Visible rows only]
    D --> I[Returns selection]
    E --> J[Returns full edited copy]
    J --> K[Constrain with column config]
```
