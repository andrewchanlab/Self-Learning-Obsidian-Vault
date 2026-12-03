---
title: "2026-11-29 - StreamLit - Learning Point 102"
tags:
  - learning
  - streamlit
created: 2026-11-29
---

# st.metric and the Dashboard Aesthetic: When Numbers Deserve a Card

## English

A Streamlit app that shows a number with st.write('42') is technically correct and visually useless. st.metric exists because a single number usually carries more meaning than its digits: it has a label, a value, and often a delta — the change from a previous period. The signature is roughly st.metric(label, value, delta=None, delta_color='normal'), where delta is a string like '+12%' or '-3.4' and delta_color can be 'normal' (green up, red down), 'inverse' (red up, green down, for metrics where rising is bad, like error rates), or 'off' (grey, no judgement). Streamlit renders this as a compact card with the label in small caps above, the value large, and the delta as a coloured arrow beside it. The important subtlety is that the colour is driven by the *sign of the number you pass*, not by any semantics Streamlit understands. If you pass delta='3' the arrow points up and is green; if your metric is 'latency' that is exactly the wrong signal, which is why delta_color='inverse' exists.

Metrics are the atom of the dashboard layout. The idiomatic arrangement is a row of st.columns, each column holding one st.metric, so a reader's eye sweeps left to right across a KPI strip. Because columns in Streamlit are proportional, three or four metrics per row is the comfortable maximum on a normal screen; beyond that the labels start wrapping and the cards lose their visual rhythm. If you have many metrics, consider grouping them into st.container blocks with a heading, or using st.tabs so the reader chooses which family of numbers to look at rather than scrolling a wall of cards.

A design trap: people compute the delta inline from two dataframes inside the metric call, which means the arithmetic runs on every rerun and is invisible to a reader of the code. Pull the computation into a small named function or a cached helper so the metric call reads as presentation, not as logic. The other trap is passing a float with many decimals — st.metric will happily render 0.30000000000000004. Format the value yourself with an f-string, for example f'{value:.1%}', and let st.metric do layout, not formatting.

Finally, remember that st.metric is a display primitive, not an input. It has no return value worth using, and it participates in the rerun like any other element: every script run redraws the card from scratch with whatever numbers that run computed. That is fine for a live dashboard but means you cannot 'animate' a metric by mutating it — you change the number, the script reruns, the card is rebuilt. If you want a number that ticks, you need a fragment or a periodic rerun, and the metric is just the surface that shows the result.

## 中文

一個 Streamlit 應用如果只用 st.write('42') 顯示一個數字，技術上正確，但視覺上毫無用處。st.metric 之所以存在，是因為單一數字通常承載的意義不止於它的位數：它有標籤、有數值，往往還有一個 delta——與上一期相比的變化。函數簽名大致是 st.metric(label, value, delta=None, delta_color='normal')，其中 delta 是像 '+12%' 或 '-3.4' 這樣的字串，delta_color 可以是 'normal'（升為綠、跌為紅）、'inverse'（升為紅、跌為綠，用於「上升是壞事」的指標，例如錯誤率），或者 'off'（灰色，不作判斷）。Streamlit 會把它渲染成一張緊湊的卡片：標籤以小字放在上方，數值放大，delta 以帶顏色的箭頭顯示在旁邊。關鍵的微妙之處在於：顏色是由你傳入的數字的正負號決定的，而不是 Streamlit 理解任何語義。如果你傳 delta='3'，箭頭向上而且是綠色；如果你的指標是「延遲」，這正好是錯的訊號——這就是 delta_color='inverse' 存在的理由。

Metric 是儀表板佈局的原子。慣用的排列方式是一行 st.columns，每個 column 放一個 st.metric，讓讀者的視線由左至右掃過一排 KPI。由於 Streamlit 的欄是按比例分配的，在正常螢幕上每行三至四個 metric 是舒適的上限；再多標籤就會換行，卡片失去視覺節奏。如果你有很多指標，可以考慮用 st.container 加上標題把它們分組，或者用 st.tabs 讓讀者自己選擇要看哪一組數字，而不是捲過一整牆卡片。

一個設計陷阱：有人在 metric 呼叫裡即場由兩個 dataframe 計算 delta，結果這段算術在每次 rerun 都執行，而且對讀程式碼的人來說隱形。把計算抽到一個有名字的小函數或快取的 helper 裡，讓 metric 呼叫讀起來是「呈現」而不是「邏輯」。另一個陷阱是傳入很多位小數的 float——st.metric 會樂意顯示 0.30000000000000004。自己用 f-string 格式化數值，例如 f'{value:.1%}'，讓 st.metric 負責佈局而不是格式化。

最後要記住，st.metric 是顯示原語，不是輸入。它沒有值得使用的回傳值，而且它和其他元素一樣參與 rerun：每次腳本運行都會用該次運行算出的數字從頭重繪卡片。對即時儀表板來說這沒問題，但這也意味著你不能透過「修改」metric 來做動畫——你改變數字、腳本重跑、卡片重建。如果你想要一個會跳動的數字，你需要 fragment 或週期性 rerun，而 metric 只是顯示結果的表面。

## Key Takeaway

st.metric is a presentation primitive whose colour is driven by the sign of your delta, so pick delta_color deliberately and do the arithmetic elsewhere.

## Related Concepts
- st.columns
- Dashboard design

## Diagram
```mermaid
flowchart TD
    A[Single Number] --> B[st.metric Call]
    B --> C[Label and Value]
    B --> D[Delta Sign]
    D --> E[Delta Color Mode]
    E --> F[Normal Green Up Red Down]
    E --> G[Inverse Red Up Green Down]
    E --> H[Off Grey]
    C --> I[Compact KPI Card]
    F --> I
    G --> I
    H --> I
```
