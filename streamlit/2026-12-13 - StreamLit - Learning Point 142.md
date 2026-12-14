---
title: "2026-12-13 - StreamLit - Learning Point 142"
tags:
  - learning
  - streamlit
created: 2026-12-13
---

# Element Tree Ordering: Why Where You Call a Widget Determines Where It Appears

## English

Streamlit does not have a template that says 'put the chart here and the slider there.' Instead, the order in which your script calls element functions determines the order in which elements appear on the page. If you call st.title, then st.slider, then st.line_chart, the browser shows a title, a slider, and a chart, top to bottom. This sounds obvious, but it has consequences that trip people up: you cannot easily place an element above one you have already emitted unless you planned a container for it in advance.

The mechanism behind this is a tree of elements that the server maintains per session. Each call to an element function appends a node to the current position in that tree. Containers like st.container, st.columns, and st.sidebar change the 'current position' so that subsequent calls append inside them rather than at the top level. This is why you can write a sidebar block in the middle of your script and still have it appear in the sidebar: the context manager temporarily redirects where elements go.

A practical implication is that layout is imperative, not declarative. If you want a two-column layout where the left column shows a chart and the right column shows a table, you call st.columns(2), capture the two column objects, and use each as a context manager. Any element you create inside the first with-block goes to the left column; anything in the second goes to the right. You cannot create the left column, fill it, create the right column, and then go back and add something to the left unless you saved the column object and re-entered it later.

Ordering also interacts with conditional code. If a widget only appears when a checkbox is checked, the widget's position in the tree depends on whether that branch ran. When the checkbox is unchecked, the widget simply is not in the tree, so everything below it shifts up. That is usually what you want, but it means the visual identity of elements is positional: a chart that was third yesterday might be second today. If you need stable references, use containers or placeholders created unconditionally at the top of the script.

Finally, remember that the tree is rebuilt on every run. There is no persistent DOM that you mutate; the server sends a diff of what changed, and the browser applies it. This is why a placeholder created with st.empty can be filled later in the same run, and why calling st.empty twice creates two independent slots rather than reusing one. Thinking in terms of 'where in the tree am I right now' is the mental model that makes layout code predictable.

## 中文

Streamlit 並沒有一個寫著「圖表放這裡、滑桿放那裡」的模板。取而代之的是，你的腳本呼叫元素函數的順序，決定了元素在頁面上出現的順序。如果你先呼叫 st.title、再呼叫 st.slider、然後 st.line_chart，瀏覽器就會從上到下顯示標題、滑桿、圖表。這聽起來理所當然，但它有幾個會讓人踩坑的後果：你很難把元素放到已經發出的元素之上，除非你事先為它規劃了容器。

背後的機制是伺服器為每個工作階段維護的一棵元素樹。每次呼叫元素函數，都會在樹中目前位置附加一個節點。像 st.container、st.columns、st.sidebar 這類容器會改變「目前位置」，讓後續呼叫附加到它們裡面，而不是最上層。這就是為什麼你可以在腳本中段寫一段側邊欄區塊，它仍然出現在側邊欄：context manager 暫時改變了元素的目的地。

一個實務上的含意是：佈局是指令式的，不是宣告式的。如果你想要左欄放圖表、右欄放表格的兩欄佈局，你會呼叫 st.columns(2)、取得兩個欄位物件，然後把每個當成 context manager 使用。你在第一個 with 區塊裡建立的任何元素都會進左欄；第二個裡的進右欄。你不能先建立左欄、填滿它、再建立右欄，然後回頭往左欄加東西——除非你把欄位物件存起來，稍後再重新進入它。

順序也和條件式程式碼互動。如果某個組件只在勾選核取方塊時才出現，它在樹中的位置就取決於那個分支有沒有執行。核取方塊未勾選時，該組件根本不在樹裡，於是它下面的一切都往上移。這通常是你要的效果，但也意味著元素的視覺身份是位置性的：昨天排第三的圖表，今天可能排第二。如果你需要穩定的參照，就在腳本開頭無條件建立容器或 placeholder。

最後要記得，這棵樹在每次運行時都會重建。沒有什麼持久的 DOM 讓你去改；伺服器送出的是變更的差異，瀏覽器再套用。這就是為什麼用 st.empty 建立的 placeholder 可以在同一次運行稍後才填充，也為什麼呼叫兩次 st.empty 會建立兩個獨立的槽位而不是重用一個。用「我現在在樹的哪個位置」來思考，是讓佈局程式碼可預測的心智模型。

## Key Takeaway

Element order in your script becomes element order on the page, because each call appends to a per-session tree at the current container position.

## Related Concepts
- Layout Containers
- The Element Tree

## Diagram
```mermaid
flowchart TD
    A[Script runs top to bottom] --> B[Call element function]
    B --> C[Append node to element tree]
    C --> D[Node appears in browser]
    D --> E{Container call}
    E -->|yes| F[Redirect current position]
    F --> B
    E -->|no| B
    B --> G[Conditional branch skipped]
    G --> H[Node absent from tree]
```
