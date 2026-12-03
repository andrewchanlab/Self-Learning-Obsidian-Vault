---
title: "2026-11-29 - StreamLit - Learning Point 103"
tags:
  - learning
  - streamlit
created: 2026-11-29
---

# st.plotly_chart, st.altair_chart, st.pyplot: Picking a Chart Backend and Paying Its Bill

## English

Streamlit ships a small family of chart functions that look interchangeable and are not. The built-in st.line_chart, st.bar_chart, and st.area_chart take a dataframe and draw something reasonable with almost no code — they are wrappers around a bundled charting library and accept only a narrow slice of options. The moment you need a log axis, a custom tooltip, or a stacked-and-grouped bar, you graduate to a library-specific function: st.plotly_chart(fig), st.altair_chart(chart), st.pyplot(fig), st.bokeh_chart, st.pydeck_chart, and so on. Each of these accepts a figure object built by that library and hands it to the browser. Choosing between them is a real engineering decision, not a matter of taste.

The first axis is interactivity and payload. Plotly and Altair (Vega-Lite) produce charts that are interactive in the browser — hover tooltips, zoom, legend toggling — because the figure specification itself is sent to the client and rendered there. That is powerful but has a cost: a Plotly figure with a hundred thousand points serialises to megabytes of JSON, and every rerun re-sends it. Matplotlib's st.pyplot is the opposite: the figure is rendered to a static PNG on the server and only the image bytes travel. That is cheap to send but not interactive at all, and it also means the chart is rasterised at a fixed size — resizing the browser does not re-render it crisply. If your chart is a static diagnostic you glance at once, st.pyplot is honest and cheap; if the reader needs to explore, you need a client-side library.

The second axis is dependency weight. st.pyplot requires matplotlib, which is a heavy import and a slow first import — it can add a noticeable chunk to your app's cold start. Altair is comparatively light and is bundled with Streamlit, so st.altair_chart often works with no extra install. Plotly sits in between. On a memory-constrained deployment this matters: importing matplotlib in a container with a small memory limit is a real source of out-of-memory kills, and the fix is often to switch chart libraries rather than to add RAM.

The third axis is the width and key parameters, which are easy to forget. Most chart functions accept use_container_width=True so the chart fills its column instead of a fixed pixel width — without it, a chart inside st.columns will look oddly narrow. They also accept a key, which matters if the chart is interactive and you want its selection state to be stable across reruns, the same widget-identity logic that applies to inputs. For Altair specifically, passing the selection through on_select and reading the returned value is how you make a chart drive the rest of the app — click a bar, filter a table.

A practical rule of thumb: start with the built-in st.line_chart while prototyping because it is one line; move to Altair when you need declarative, interactive charts that compose well with dataframes; move to Plotly when you need 3D, maps, or heavy hover customisation; and reach for st.pyplot only when you already have matplotlib code or need a static image. Whatever you pick, remember the chart is redrawn on every rerun — a slow chart library turns every widget click into a visible pause, which is exactly the situation where a fragment around the chart earns its keep.

## 中文

Streamlit 附帶一小家族圖表函數，看起來可以互換，實際上不然。內建的 st.line_chart、st.bar_chart、st.area_chart 接受一個 dataframe，用幾乎零程式碼畫出合理的圖——它們是內附圖表庫的包裝，只接受很窄的選項。當你需要對數軸、自訂 tooltip，或者堆疊兼分組的柱狀圖，你就要升級到特定庫的函數：st.plotly_chart(fig)、st.altair_chart(chart)、st.pyplot(fig)、st.bokeh_chart、st.pydeck_chart 等等。每一個都接受由該庫建立的 figure 物件，然後交給瀏覽器。在它們之間選擇是真正的工程決定，不是口味問題。

第一個維度是互動性與傳輸量。Plotly 和 Altair（Vega-Lite）產生在瀏覽器中可互動的圖表——懸停 tooltip、縮放、切換圖例——因為 figure 規格本身被送到客戶端並在該處渲染。這很強大但有代價：一個有十萬點的 Plotly figure 會序列化成幾 MB 的 JSON，而且每次 rerun 都重新傳送。Matplotlib 的 st.pyplot 剛好相反：figure 在伺服器渲染成靜態 PNG，只有圖片位元組傳出去。傳送便宜但完全不可互動，而且意味著圖表以固定尺寸點陣化——調整瀏覽器大小不會重新渲染得更清晰。如果你的圖表只是瞥一眼的靜態診斷，st.pyplot 誠實又便宜；如果讀者需要探索，你就需要客戶端庫。

第二個維度是依賴重量。st.pyplot 需要 matplotlib，這是一個沉重的 import，而且首次 import 很慢——它可以為你的應用冷啟動增加明顯的一段時間。Altair 相對輕，而且隨 Streamlit 一併附上，所以 st.altair_chart 往往無需額外安裝就能用。Plotly 介於兩者之間。在記憶體受限的部署上這很重要：在記憶體上限很小的容器裡 import matplotlib，是 out-of-memory 被殺的常見原因，而解法往往是換圖表庫而不是加 RAM。

第三個維度是 width 和 key 參數，很容易忘記。大部分圖表函數接受 use_container_width=True，讓圖表填滿它的欄而不是固定像素寬度——沒有它，st.columns 裡的圖表會顯得奇怪地窄。它們也接受 key，如果你的圖表可互動、而你想讓它的選取狀態在 rerun 之間穩定，這就很重要，跟輸入組件用的是同一套 widget 身份邏輯。對 Altair 尤其如此：透過 on_select 傳遞選取、讀取回傳值，就是讓圖表驅動應用其餘部分的方法——點一根柱，過濾一張表。

實用的經驗法則：原型階段先用內建 st.line_chart，因為它只有一行；需要宣告式、可互動、與 dataframe 組合良好的圖表時轉用 Altair；需要 3D、地圖或大量懸停自訂時轉用 Plotly；只有在已經有 matplotlib 程式碼或需要靜態圖片時才用 st.pyplot。無論選哪個，記住圖表在每次 rerun 都會重繪——慢的圖表庫會把每次組件點擊變成可見的停頓，這正是把 fragment 包住圖表能派上用場的情況。

## Key Takeaway

Chart functions differ in interactivity, payload size, and import cost, so choose the backend by what the reader must do with the chart, not by familiarity.

## Related Concepts
- st.altair_chart
- st.pyplot

## Diagram
```mermaid
flowchart TD
    A[Need a chart] --> B{Need interactivity}
    B -->|No| C[st.pyplot static PNG]
    B -->|Yes| D{Choose library}
    D --> E[st.plotly_chart]
    D --> F[st.altair_chart]
    C --> G[Server renders image]
    E --> H[Browser renders JSON]
    F --> H
    G --> I[Cheap payload no zoom]
    H --> J[Heavy payload interactive]
```
