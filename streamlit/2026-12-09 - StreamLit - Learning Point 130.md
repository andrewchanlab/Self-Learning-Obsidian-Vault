---
title: "2026-12-09 - StreamLit - Learning Point 130"
tags:
  - learning
  - streamlit
created: 2026-12-09
---

# st.tabs and st.expander: Lazy Rendering, Hidden Cost, and the Element Tree

## English

Streamlit's layout containers look like they let you hide work behind a tab or a collapsed expander, but they do not. `st.tabs(["Overview", "Details", "Logs"])` returns a list of tab objects, and the `with tab:` blocks that follow all execute on every rerun, no matter which tab the user is currently looking at. The same is true of `st.expander`: the body of the expander runs whether it is open or closed. This is because Streamlit builds the full element tree on the server and then sends deltas describing the whole tree to the browser; the browser decides what to paint. The framework has no way to skip Python code based on which tab is visible, because the Python code has already run by the time the browser knows anything.

This has real consequences. If your "Logs" tab runs a slow query or reads a large file, that cost is paid every rerun even when the user is staring at "Overview". A common pattern is to put each tab's expensive work behind its own cached function, so the first render pays the cost but subsequent reruns hit the cache. Another pattern is to guard the body with a checkbox: `if st.checkbox("Load logs"):` inside the tab, so the user opts in to the cost. Neither is free — the checkbox itself is a widget that triggers reruns — but both are honest about what they are doing.

The expander has a subtler trap. Because it renders collapsed by default, users sometimes assume its contents are not evaluated, and they hide error-prone code inside it thinking it will only run on demand. It will not. Exceptions raised inside an expander body are raised on every rerun, and Streamlit's error surface will show them in the app. If you want an expander that genuinely defers work, you need to combine it with a widget whose value gates the computation, or with a fragment that reruns independently.

Tabs also interact with widget identity in ways worth knowing. Each tab is a container in the element tree, and widgets inside a tab get their identity from their position and key just like widgets anywhere else. If you conditionally render tabs — say, adding a fourth tab only when the user is an admin — the widgets in the remaining tabs keep their identity because identity is keyed by the widget's own key or label, not by the tab's index. But if you reuse the same label in two different tabs without distinct keys, you will get the classic duplicate-widget error. The fix is to give each widget an explicit `key` that encodes which tab it belongs to.

Finally, think about the user experience of tabs versus the sidebar or columns. Tabs are a good fit when the user is exploring different views of the same data and does not need to see them side by side. They are a poor fit when the user needs to compare two views at once, or when the content of one tab informs the other. Expanders are good for optional detail — a data dictionary, a long explanation, a raw JSON dump — and bad for content the user must read to use the app correctly. Both are layout tools, not performance tools, and treating them as performance tools is the most common mistake.

## 中文

Streamlit 嘅佈局容器睇落好似可以俾你將工作收埋喺 tab 或者收埋咗嘅 expander 後面，但實際上唔係。`st.tabs(["概覽", "詳情", "日誌"])` 回傳一個 tab 物件嘅 list，跟住嘅 `with tab:` 區塊喺每次重跑都會執行，無論用戶而家睇緊邊個 tab。`st.expander` 都一樣：expander 嘅內容無論開定關都會運行。原因係 Streamlit 喺伺服器端建立完整嘅元素樹，然後將描述成棵樹嘅 delta 送去瀏覽器；由瀏覽器決定畫咩。框架冇辦法根據邊個 tab 可見嚟跳過 Python 程式碼，因為瀏覽器知道任何嘢之前，Python 程式碼已經運行完。

呢點有實際後果。如果你嘅「日誌」tab 運行一個慢查詢或者讀一個大檔案，嗰個成本每次重跑都要付，即使用戶正望住「概覽」。一個常見做法係將每個 tab 嘅昂貴工作收埋喺自己嘅快取函數後面，咁第一次渲染要付成本，但之後嘅重跑會命中快取。另一個做法係喺 tab 入面用 checkbox 守衛內容：`if st.checkbox("載入日誌"):`，等用戶自己選擇承擔成本。兩者都唔係免費——checkbox 本身就係一個會觸發重跑嘅組件——但兩者都對自己做緊咩誠實。

Expander 有個更微妙嘅陷阱。因為佢預設收埋，用戶有時會以為佢嘅內容唔會被評估，然後將容易出錯嘅程式碼收埋喺入面，以為只會按需運行。唔會。喺 expander 內容入面拋出嘅異常每次重跑都會拋出，Streamlit 嘅錯誤表面會喺 app 度顯示佢。如果你想一個 expander 真係延遲工作，你要配合一個組件嘅值嚟閘住計算，或者配合一個獨立重跑嘅 fragment。

Tabs 同組件身份嘅互動都值得知。每個 tab 都係元素樹入面嘅一個容器，tab 入面嘅組件同其他任何地方嘅組件一樣，靠位置同 key 攞身份。如果你有條件咁渲染 tabs——例如用戶係 admin 先加第四個 tab——其餘 tab 入面嘅組件會保持身份，因為身份係用組件自己嘅 key 或者標籤做鍵，唔係用 tab 嘅索引。但如果你喺兩個唔同 tab 重用同一個標籤而冇唔同嘅 key，你就會撞到經典嘅重複組件錯誤。解決方法係俾每個組件一個明確嘅 `key`，編碼佢屬於邊個 tab。

最後，諗下 tabs 對比 sidebar 或者 columns 嘅用戶體驗。當用戶喺探索同一份數據嘅唔同視圖、唔需要並排睇嘅時候，tabs 係好選擇。當用戶需要一次過比較兩個視圖，或者一個 tab 嘅內容影響另一個嘅時候，tabs 就係差選擇。Expanders 適合可選細節——數據字典、長解釋、原始 JSON dump——唔適合用戶必須讀先可以正確使用 app 嘅內容。兩者都係佈局工具，唔係性能工具，而將佢哋當性能工具用係最常見嘅錯誤。

## Key Takeaway

Tabs and expanders control visibility in the browser, not execution on the server, so putting slow code inside them does not save a single rerun.

## Related Concepts
- The element tree: how Streamlit decides what to draw, move, and erase
- Progressive disclosure with st.empty and st.container

## Diagram
```mermaid
flowchart TD
    A[User clicks tab] --> B[Browser sends rerun]
    B --> C[Python script runs top to bottom]
    C --> D[All tab blocks execute]
    D --> E[All expander bodies execute]
    E --> F[Element tree built on server]
    F --> G[Deltas sent to browser]
    G --> H[Browser paints visible tab]
```
