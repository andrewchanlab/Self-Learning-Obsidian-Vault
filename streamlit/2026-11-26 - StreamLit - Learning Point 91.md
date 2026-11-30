---
title: "2026-11-26 - StreamLit - Learning Point 91"
tags:
  - learning
  - streamlit
created: 2026-11-26
---

# st.container as a Named Region: Scoping Layout and Reusing Slots

## English

st.container() looks like a trivial wrapper — a box you put things in — but it is actually the mechanism Streamlit uses to create named regions in the element tree that can be filled at different points in the script, and even across reruns via the key argument. Without a key, a container is anonymous: it exists for the duration of the run, holds whatever you put in it, and disappears on the next rerun. With key='my_box', the container is registered in session state under a stable identity, and on the next rerun Streamlit reuses the same slot rather than allocating a fresh one. That distinction is the difference between a decorative grouping and a persistent region.

Why does this matter? Because the script model re-executes your whole file top to bottom on every interaction. A keyed container does not keep its contents across reruns. If you need state that survives a click, use `st.session_state`; the key only gives you a stable hook (a CSS class and a DOM identity) for styling and targeting. The most common pattern is a sidebar or main-area container declared near the top of the script, then filled later by helper functions that receive the container as an argument. This is how you avoid the 'everything must be written inline in one giant script' trap: you can pass a container into a function and let that function decide what to draw inside it, without the function needing to know whether it is rendering to the main area or the sidebar.

Containers also scope layout. A st.columns() call returns column containers; a st.expander() returns a container that can be collapsed; a st.sidebar is itself a container. Nesting containers is how you build a card with a title, a chart, and a footer that stay visually grouped. Importantly, the container does not change the semantics of what you put inside — a st.dataframe inside a container is still a dataframe element, just positioned within that region. The element tree records the parent-child relationship, and the frontend uses that to lay out the page.

The key argument has a subtle contract: the key must be unique per container, and if you reuse it in a different part of the script, you are asking Streamlit to treat two code paths as the same region. That is powerful for conditional rendering — branch A draws a table into the container, branch B draws a chart into the same container — but it is a footgun if you accidentally reuse a key for two unrelated regions, because the second use will collide with the first. Treat keys like variable names: they are identifiers, and the same identifier should mean the same thing everywhere.

One practical habit: declare your containers once at the top of the script, with meaningful keys, and pass them down. This makes the layout stable across reruns, keeps the code modular, and makes it easy to reason about where any given element will appear. It is the closest thing Streamlit has to a component tree, and using it deliberately turns a linear script into something that reads more like a structured UI.

## 中文

st.container() 睇落好似一個無關痛癢嘅包裝——一個俾你放嘢入去嘅盒——但佢其實係 Streamlit 用嚟喺 element tree 入面建立「有名區域」嘅機制，呢啲區域可以喺腳本唔同位置填充，甚至可以透過 key 參數跨 rerun 重用。冇 key 嘅話，container 係匿名嘅：佢只喺呢次執行期間存在，裝住你放咗入去嘅嘢，下一次 rerun 就消失。有 key='my_box' 嘅話，container 會得到一個穩定身份——Streamlit 同時會把個 key 用作 `st-key-my_box` CSS class——所以樣式同 targeting 可以跨 rerun 存活。但 container 本身**唔會**被註冊入 `st.session_state`（只有 widget 會），而且佢嘅內容亦唔會保留：每一次 rerun 都會由頭重畫個 container，同無 key 嘅一樣。呢個差別，就係「裝飾性分組」同「持久區域」之間嘅分別。

點解重要？因為腳本模型會喺每次互動時由頭到尾重新執行你成個檔案。如果你想頁面某個區域喺周圍嘅程式碼走咗唔同分支時仍然保持位置同內容，一個有 key 嘅 container 就俾你一個可以伸手返去嘅把手。最常見嘅模式係：喺腳本頂部宣告一個 sidebar 或者主區域 container，然後由接收該 container 作為參數嘅輔助函數喺較後位置填充佢。呢個就係避免「所有嘢都要喺一個巨型腳本入面 inline 寫」陷阱嘅方法：你可以將 container 傳入函數，俾嗰個函數決定喺入面畫咩，而個函數唔需要知道佢係渲染去主區域定係 sidebar。

Container 亦都會界定佈局範圍。st.columns() 呼叫會回傳 column container；st.expander() 回傳一個可以摺疊嘅 container；st.sidebar 本身就係一個 container。將 container 巢狀嵌套，就係你建立一張「卡片」嘅方法——有標題、有圖表、有頁腳，全部視覺上保持成組。重要嘅係，container 唔會改變你放喺入面嘅嘢嘅語意——container 入面嘅 st.dataframe 仍然係一個 dataframe 元素，只係定位喺嗰個區域之內。Element tree 會記錄父-child 關係，前端就用呢個嚟排版頁面。

key 參數有一個微妙嘅合約：key 必須每個 container 都獨一無二，如果你喺腳本唔同位置重用同一個 key，你就係要求 Streamlit 將兩條程式碼路徑當成同一個區域。呢個對條件式渲染好有用——分支 A 將表格畫入 container，分支 B 將圖表畫入同一個 container——但如果你唔小心將同一個 key 用喺兩個唔相關嘅區域，就會變咗陷阱，因為第二次使用會同第一次衝突。將 key 當成變數名咁看待：佢哋係識別碼，同一個識別碼喺任何地方都應該代表同一樣嘢。

一個實用習慣：喺腳本頂部用有意義嘅 key 宣告你嘅 container 一次，然後向下傳。呢個令佈局跨 rerun 穩定、令程式碼模組化，亦令你容易推理任何元素會喺邊度出現。呢個係 Streamlit 最接近「組件樹」嘅嘢，有意識咁用佢，可以將一個線性腳本變成讀起上嚟似結構化 UI 嘅嘢。

## Key Takeaway

A keyed st.container is a stable, named region in the element tree that you can fill from anywhere in the script and reuse across reruns, which is how you keep layout modular instead of one giant inline script.

## Related Concepts
- Layout Options: st.sidebar, st.columns, and st.expander Control Visual Structure
- The Element Tree: How Streamlit Decides What to Draw, Move, and Erase

## Diagram
```mermaid
flowchart TD
    A[Script Rerun Top Down] --> B{Container Has Key}
    B -->|No| C[Anonymous Container]
    C --> D[Filled This Run]
    D --> E[Disappears Next Rerun]
    B -->|Yes| F[Keyed Container Registered]
    F --> G[Stable Slot Reused]
    G --> H[Helper Functions Fill Later]
```
