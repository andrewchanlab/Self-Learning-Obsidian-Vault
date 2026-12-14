---
title: "2026-12-14 - StreamLit - Learning Point 146"
tags:
  - learning
  - streamlit
created: 2026-12-14
---

# Streamlit's Built-In Dataframe Toolbar: Search, Download, and the Features You Get Without Code

## English

When you call st.dataframe, you are not just rendering a grid — you are activating a small toolbar that ships with every dataframe: search, column sorting, column visibility toggles, and a download-as-CSV button. These are frontend features that require zero Python code from you. The search box highlights matching cells in the client-side grid (it does not remove rows from the table), the sort arrows reorder without a rerun, and the download button serializes the frame to CSV in the browser. For a quick internal tool, this is often the entire feature set you needed, and it costs you one function call.

The download button deserves a closer look because it bypasses Python entirely. When the user clicks it, the browser serializes the dataframe it already holds into CSV text and saves it as a file. No rerun fires, no server round trip happens, and no Python code runs. This is why the file reflects what the user is currently viewing — including the column sort order they applied in the toolbar — rather than what your script originally passed. It is a genuinely useful behaviour, but it surprises people who expect the download to match the source dataframe exactly.

The toolbar also exposes a subtle limitation: what you can do in the browser is not the same as what you can do in pandas. The search box does substring matching on visible cell text, not the query language you might want. Sorting is lexicographic on the rendered string, so a column of numbers formatted as currency may sort as text. Column visibility is toggled per session and resets on rerun in some versions. These are reasonable defaults for a dashboard, but they are not a substitute for an explicit filter UI when correctness matters.

For anything beyond the toolbar, you reach for st.column_config, which lets you control formatting, width, and even attach small controls like progress bars or link buttons to specific columns. This is where the dataframe stops being a passive table and becomes a lightweight interface. But every column_config you add is a rendering instruction that has to be serialized and sent, so a wide table with twenty configured columns is meaningfully heavier than a plain one. The toolbar is free; the configuration is not.

The practical takeaway is to treat st.dataframe as a spectrum. At one end, a plain call gives you a sortable, searchable, downloadable table for free. In the middle, column_config lets you shape the display without writing HTML. At the far end, st.data_editor turns the table into an input surface where user edits flow back to Python. Knowing which end you actually need prevents the common mistake of rebuilding toolbar features in Python when the browser already does them, and equally prevents relying on the toolbar when you need server-side filtering for correctness.

## 中文

你呼叫 st.dataframe 嗰陣，唔止係渲染一個表格——你仲啟動咗一個隨每個 dataframe 附帶嘅小工具列：搜尋、欄位排序、欄位顯示切換，同埋一個「下載為 CSV」按鈕。呢啲全部係前端功能，你一行 Python 都唔使寫。搜尋框喺瀏覽器端嘅格仔上標示相符嘅儲存格（並唔會將行從表中移除），排序箭嘴唔使重跑就重新排列，下載按鈕喺瀏覽器將 frame 序列化成 CSV。對一個快速內部工具嚟講，呢個往往就係你需要嘅全部功能，成本只係一個函數呼叫。

下載按鈕值得仔細睇，因為佢完全繞過 Python。用戶一撳，瀏覽器就將佢手上已經有嘅 dataframe 序列化成 CSV 文字再存做檔案。冇重跑、冇伺服器往返、冇 Python 執行。所以個檔案反映嘅係用戶當前睇到嘅嘢——包括佢喺工具列套用嘅欄位排序——而唔係你 script 原本傳入嘅嘢。呢個行為真係好用，但會令啲人驚訝：佢哋以為下載嘅一定同源 dataframe 完全一致。

工具列亦揭示一個微妙限制：喺瀏覽器做到嘅嘢，唔等於喺 pandas 做到嘅嘢。搜尋框對可見儲存格文字做子字串比對並標示相符位置，唔係你想要嘅查詢語言。排序係對渲染出嚟嘅字串做字典序，所以一欄格式化做貨幣嘅數字可能會當文字咁排。欄位顯示切換係逐個 session 計，某啲版本重跑後會重設。對儀表板嚟講呢啲係合理預設，但當正確性要緊嗰陣，佢哋唔能夠代替一個顯式嘅過濾介面。

想超出工具列，就要用 st.column_config，佢畀你控制格式、寬度，甚至可以喺特定欄位掛上進度條或者連結按鈕之類嘅小控制項。呢度就係 dataframe 由被動表格變成輕量介面嘅地方。但你加嘅每個 column_config 都係一個要序列化同傳送嘅渲染指令，所以一個設定咗二十欄嘅闊表，明顯比一個普通表重。工具列係免費嘅；設定唔係。

實用結論係：將 st.dataframe 當成一個光譜。一端係普通呼叫，免費畀你一個可排序、可搜尋、可下載嘅表。中間係 column_config，畀你塑造顯示而唔使寫 HTML。最遠一端係 st.data_editor，將表格變成輸入面，用戶編輯會流返 Python。知道自己實際需要邊一端，就可以避免兩個常見錯誤：喺 Python 重新砌瀏覽器已經做到嘅工具列功能；以及喺需要伺服器端過濾以保正確性嗰陣，仍然依賴工具列。

## Key Takeaway

st.dataframe ships a free client-side toolbar, so know where the browser stops and Python must take over.

## Related Concepts
- st.column_config
- st.data_editor

## Diagram
```mermaid
flowchart TD
    A[st dataframe call] --> B[Toolbar appears]
    B --> C[Search box]
    B --> D[Sort arrows]
    B --> E[Column visibility toggles]
    B --> F[Download CSV button]
    C --> G[Filters rows client side]
    D --> G
    E --> G
    F --> H[Browser serializes visible frame]
    H --> I[No rerun no Python]
    G --> H
```
