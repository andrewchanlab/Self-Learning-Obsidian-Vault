---
title: "2026-12-14 - StreamLit - Learning Point 144"
tags:
  - learning
  - streamlit
created: 2026-12-14
---

# Dataframes, Arrow, and the Serialization Toll You Pay on Every Rerun

## English

Every time Streamlit sends a dataframe to the browser, it has to turn a Python object into bytes the frontend can read. Streamlit does this with Apache Arrow, a columnar in-memory format designed for zero-copy reads and compact transfer. When you call st.dataframe(df), the frame is serialized to Arrow IPC and streamed over the WebSocket, then rendered by a JavaScript grid. This is why st.dataframe feels much snappier than st.table on large data: st.table renders every row as HTML, so a 10,000-row table becomes 10,000 table rows in the DOM, while st.dataframe ships a binary blob and lets the grid virtualize scrolling. The lesson is that the primitive you pick changes the wire cost, not just the look.

The subtler trap is that serialization happens on every rerun, not once. If your script builds the same 500,000-row dataframe on each interaction and passes it to st.dataframe, Streamlit will happily re-serialize it each time, even if nothing changed. This is where st.cache_data earns its keep: caching the dataframe means the expensive construction runs once, though the Arrow serialization still happens on each render because the browser needs fresh bytes. Caching saves the Python work, not the transfer work. Understanding this split — compute cost versus transfer cost — is what separates a snappy app from a sluggish one.

Object dtype columns are a special tax. Arrow prefers fixed-width types: int64, float64, timestamps, booleans. A column of Python objects, mixed types, or nested dicts forces Arrow to fall back to a less efficient representation or fail outright, and Streamlit may convert it to strings for display. If your dataframe has a column of lists or dicts, expect it to render as opaque text or trigger a warning. The fix is to flatten or pre-serialize those columns before display, or use st.json for structured blobs rather than cramming them into a table cell.

There is also a memory story. Arrow's columnar layout is compact and cache-friendly, but it still lives in memory on the server while being prepared for transfer. A 2 GB dataframe cached with st.cache_resource stays resident for the life of the process, and each render allocates a fresh Arrow buffer on top. On a small container this is how apps quietly hit their memory ceiling. The practical habit is to project only the columns you need, downsample rows before display, and let the grid handle pagination rather than shipping the entire dataset.

Finally, remember that the browser is not Python. Once your dataframe crosses the wire, the user is looking at a JavaScript grid with its own quirks: number formatting follows the browser's locale, very long strings get truncated visually, and cell selection is a frontend concept that only comes back to Python if you use st.dataframe's selection events or st.data_editor. The mental model is a one-way pipe with a small return channel — treat the dataframe as a rendering instruction, not a shared object.

## 中文

每次 Streamlit 將 dataframe 送去瀏覽器，都要將 Python 物件變成前端讀得到的位元組。Streamlit 用 Apache Arrow 做呢件事——Arrow 係一種列式（columnar）記憶體格式，專為零複製讀取同緊湊傳輸而設計。你呼叫 st.dataframe(df) 時，個 frame 會被序列化成 Arrow IPC，經 WebSocket 串流過去，再由 JavaScript 表格元件渲染。呢個就係點解喺大數據上 st.dataframe 感覺比 st.table 爽好多：st.table 將每一行變成 HTML，一萬行就係 DOM 入面一萬個 table row；而 st.dataframe 只係送一個二進制 blob，畀表格元件自己虛擬化捲動。教訓係：你揀邊個 primitive，改變嘅係「上網成本」，唔止係外觀。

更陰險嘅陷阱係：序列化係每次重跑都做，唔係做一次。如果你個 script 每次互動都重新砌同一個五十萬行 dataframe 再交畀 st.dataframe，Streamlit 會乖乖每次重新序列化，即使內容完全冇變。呢度就係 st.cache_data 發揮作用嘅地方：cache 住個 dataframe，昂貴嘅建構只做一次；但 Arrow 序列化喺每次渲染仍然會發生，因為瀏覽器需要新鮮嘅位元組。Cache 慳嘅係 Python 運算，唔係傳輸。明白「運算成本」同「傳輸成本」呢個分野，就係爽 app 同鈍 app 嘅分水嶺。

object dtype 嘅欄位係額外稅項。Arrow 鍾意固定寬度類型：int64、float64、時間戳、布林值。一欄 Python object、混合類型、或者嵌套 dict，會逼 Arrow 退回到效率較低嘅表示，甚至直接失敗，Streamlit 可能索性轉做字串顯示。如果你個 dataframe 有一欄係 list 或者 dict，預期佢會以不透明文字呈現，或者觸發警告。解法係喺顯示前攤平或者預先序列化呢啲欄位，或者用 st.json 顯示結構化 blob，而唔係硬塞入表格一格。

仲有個記憶體故事。Arrow 嘅列式佈局緊湊、對 cache 友善，但佢喺準備傳輸期間仍然住喺伺服器記憶體。一個用 st.cache_resource cache 住嘅 2 GB dataframe 會喺 process 生命週期內一直駐留，而每次渲染仲會喺上面再分配一個新 Arrow buffer。喺細容器上，呢個就係 app 靜靜雞撞到記憶體上限嘅原因。實際習慣係：只投影你需要嘅欄、顯示前先抽樣減行、畀表格元件處理分頁，而唔係成個數據集送過去。

最後，記住瀏覽器唔係 Python。你個 dataframe 一過咗條線，用戶睇到嘅係一個有自己脾性嘅 JavaScript 表格：數字格式跟瀏覽器 locale、超長字串視覺上被截斷、儲存格選取係前端概念，只有你用 st.dataframe 嘅選取事件或者 st.data_editor 先會返到 Python。心智模型係一條單向管道加一條細細嘅回程通道——將 dataframe 當成渲染指令，唔係共享物件。

## Key Takeaway

A dataframe crossing the wire costs serialization on every rerun, so cache the construction but budget for the transfer.

## Related Concepts
- Apache Arrow
- st.cache_data

## Diagram
```mermaid
flowchart TD
    A[Python dataframe] --> B[Dataframe built on rerun]
    B --> C[Cache data skips compute]
    B --> D[Arrow serialization every render]
    C --> D
    D --> E[Arrow IPC bytes]
    E --> F[WebSocket transfer]
    F --> G[JavaScript grid virtual scroll]
    B --> H[Object dtype fallback to text]
    H --> D
```
