---
title: "2026-12-13 - StreamLit - Learning Point 143"
tags:
  - learning
  - streamlit
created: 2026-12-13
---

# The Rerun Cost Model: Why a Twenty-Line Script Can Still Feel Slow

## English

Every interaction in a Streamlit app triggers a full rerun of the script from the first line to the last. That means the cost of one click is not the cost of the handler for that click; it is the cost of your entire script. A twenty-line script that imports pandas, reads a CSV, fits a small model, and draws three charts runs all of that on every slider nudge. The line count is irrelevant; what matters is the total work between the top of the file and the last element call.

This is why caching exists, but caching is not a magic wand. A cached function still has to hash its arguments on every call to decide whether to reuse the stored result. If the argument is a large dataframe, hashing it can itself be expensive. If the argument is a fresh object created inside the script each run, the hash will differ and the cache will miss every time. The effective rule is: cache functions whose inputs are small and stable, and keep expensive objects in a resource cache keyed by something cheap.

The other lever is placement. Work that does not depend on any widget can often be moved into a cached function or into a module-level initialisation that runs once per process. Work that depends only on a single widget can be wrapped in a fragment so that only that part reruns. Work that depends on nothing the user changes should not be inside the script body at all if you can avoid it. Thinking about which lines need to rerun on which events is the core performance skill in Streamlit, more than micro-optimising any single function.

There is also a rendering cost that people forget. Every element call sends data to the browser, and large dataframes or images can dominate the round trip. A script that is fast in Python can still feel sluggish because it is shipping megabytes over the WebSocket on every run. Trimming what you display, paginating tables, and avoiding re-sending unchanged images are often bigger wins than making the Python faster.

A useful exercise is to add timing around the top and bottom of your script and print the elapsed time to the terminal. Run it once with no interaction and once after moving a slider. If the two numbers are close, your cost is in the script body; if the interactive one is much larger, look for work that depends on widget values. Either way, the number tells you where to look, and it turns a vague feeling of slowness into a concrete budget you can reason about.

## 中文

Streamlit 應用裡的每一次互動，都會從腳本第一行跑到最後一行，觸發一次完整重跑。意思是：一次點擊的成本不是那個點擊處理器的成本，而是你整個腳本的成本。一個二十行的腳本，如果匯入 pandas、讀一個 CSV、訓練一個小模型、畫三張圖，那麼每次拖動滑桿都會把這些全部跑一遍。行數無關緊要；真正重要的是從檔案開頭到最後一個元素呼叫之間的總工作量。

這就是快取存在的原因，但快取不是萬靈丹。被快取的函數在每次呼叫時仍然要對參數做雜湊，才能決定是否重用已存的結果。如果參數是一個大型 dataframe，雜湊它本身就可能很貴。如果參數是每次運行都在腳本裡新建的物件，雜湊值會不同，快取就每次都落空。有效率的原則是：快取那些輸入小而穩定的函數，並用便宜的東西當 key，把昂貴物件放進資源快取。

另一個槓桿是擺放位置。不依賴任何組件的工作，通常可以搬進被快取的函數，或搬進每個行程只跑一次的模組層級初始化。只依賴單一組件的工作，可以包進 fragment，讓只有那部分重跑。不依賴用戶任何變更的工作，若可以避免，就根本不該放在腳本主體裡。思考「哪些行需要在哪些事件上重跑」，是 Streamlit 裡的核心效能技巧，比微觀優化任何單一函數更重要。

還有一個常被遺忘的渲染成本。每次元素呼叫都會把資料送到瀏覽器，大型 dataframe 或圖片可能主導整個往返時間。一個在 Python 裡很快的腳本，仍然可能感覺遲鈍，因為它每次運行都在 WebSocket 上搬運數 MB。精簡顯示內容、把表格分頁、避免重送未變的圖片，往往比讓 Python 更快更能解決問題。

一個實用的練習：在腳本開頭和結尾加上計時，把經過時間印到終端機。先在不互動的情況下跑一次，再在拖動滑桿後跑一次。如果兩個數字接近，成本在腳本主體；如果互動那次大很多，就去找依賴組件值的工作。無論哪種，這個數字都告訴你該往哪裡看，也把模糊的「很慢」感覺變成一個可以推理的具體預算。

## Key Takeaway

In Streamlit the unit of cost is the whole script run, so performance work means deciding which lines must rerun for which events, not optimising one handler.

## Related Concepts
- Caching
- Fragments and Partial Reruns

## Diagram
```mermaid
flowchart TD
    A[User interaction] --> B[Full script rerun]
    B --> C[Imports and file reads]
    C --> D[Model fit and charts]
    D --> E[Element calls to browser]
    E --> F[Rendering cost]
    B --> G[Caching hashes inputs]
    G --> H[Cache hit or miss]
    B --> I[Fragments and placement]
```
