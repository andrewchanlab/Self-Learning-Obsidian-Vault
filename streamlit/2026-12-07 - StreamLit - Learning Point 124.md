---
title: "2026-12-07 - StreamLit - Learning Point 124"
tags:
  - learning
  - streamlit
created: 2026-12-07
---

# Where Your App's Memory Actually Goes: Dataframes, Caches, and the Copy You Did Not Notice

## English

A Streamlit app is a long-lived Python process, and every user session adds objects to it. The largest and most underappreciated consumer of memory is usually pandas dataframes, because they are copied far more often than people assume. When you call a cached function with st.cache_data, Streamlit does not hand back the same object each time; it serialises the return value and deserialises a fresh copy on every call. That is deliberate — it protects you from one caller mutating a dataframe that another caller is still using — but it means a 200 MB dataframe returned from a cached function can produce a 200 MB copy per call, per session.

Contrast that with st.cache_resource, which returns the same object to every caller without copying. That is the right tool for a database connection pool or a loaded machine-learning model, and the wrong tool for data you intend to mutate. Understanding which decorator copies and which does not is the single biggest lever on memory behaviour in a Streamlit app. If you see memory climbing steadily as users interact, the usual culprit is a cache_data function returning large frames that get copied on every rerun.

Pandas itself is also quietly expensive. A dataframe of strings is not stored as compact bytes; object-dtype columns hold Python string objects plus pointers, so a column of short strings can cost several times what the raw text would. Integer columns default to 64-bit even when values are small. Converting to categorical dtypes for low-cardinality string columns, or using nullable integer types with smaller widths, can cut memory by a large factor with no change in behaviour. These are not Streamlit features, but Streamlit apps feel them more acutely because the process never restarts.

There is also the element tree to consider. Every st.dataframe, st.plotly_chart, or st.image you emit creates a Python-side element object that lives until the next rerun replaces it. Images and videos are especially heavy because the binary payload is held in memory before being serialised to the browser. If you build a page that renders twenty high-resolution images, you are holding all twenty in the Python process at once, not streaming them lazily.

The practical discipline is to measure rather than guess. Log the process's resident memory periodically, and take a snapshot before and after a typical user interaction. If the delta is large, look first at cache_data return values, then at dataframe dtypes, then at binary payloads. The payoff is real: many Streamlit apps that seem to need a bigger machine are actually just holding several unnecessary copies of the same data.

## 中文

Streamlit app 係一個長壽命嘅 Python 進程，每個使用者 session 都會向佢加物件。最大而且最被低估嘅記憶體消耗者通常係 pandas dataframe，因為佢哋被複製嘅次數遠比人想像多。當你用 st.cache_data 呼叫一個快取函數，Streamlit 唔會每次交返同一個物件；佢會將回傳值序列化，每次呼叫都反序列化出新副本。呢個係刻意設計——保護你唔會因為一個呼叫者改咗 dataframe 而影響另一個仲用緊嘅呼叫者——但代價係一個由快取函數回傳嘅 200 MB dataframe，每次呼叫、每個 session 都可能產生一份 200 MB 副本。

對比之下，st.cache_resource 會將同一個物件交返俾每個呼叫者，唔會複製。呢個係資料庫連線池或者已載入機器學習模型嘅正確工具，但對於你打算修改嘅數據就係錯嘅工具。理解邊個裝飾器會複製、邊個唔會，係 Streamlit app 記憶體行為最大嘅槓桿。如果你見到使用者互動期間記憶體穩步上升，通常元兇就係一個 cache_data 函數回傳大型 frame，而每次 rerun 都複製一次。

Pandas 本身都暗中好貴。一個字串 dataframe 唔係用緊湊位元組儲存；object dtype 欄位裝住 Python 字串物件加指針，所以一欄短字串嘅成本可以係原始文字嘅幾倍。整數欄位預設 64 位元，即使數值好細。將低基數字串欄位轉做 categorical dtype，或者用位寬較細嘅 nullable 整數型別，可以將記憶體削減好多倍而行為不變。呢啲唔係 Streamlit 功能，但 Streamlit app 感受更強烈，因為進程永遠唔會重啟。

仲有 element tree 要考慮。你發出嘅每個 st.dataframe、st.plotly_chart 或者 st.image 都會建立一個 Python 端 element 物件，存活到下一個 rerun 取代佢。圖片同影片特別重，因為二進位 payload 喺序列化去瀏覽器之前會hold喺記憶體。如果你建立一個渲染二十張高解析度圖片嘅頁面，你係一次過喺 Python 進程度hold住全部二十張，唔係懶加載串流出去。

實際紀律係量度而唔係猜。定期記錄進程嘅 resident memory，喺一次典型使用者互動前後各取一個快照。如果差異大，先睇 cache_data 回傳值，再睇 dataframe dtype，然後睇二進位 payload。回報係真實嘅：好多睇落需要更大機器嘅 Streamlit app，其實只係hold住幾份唔必要嘅同一份數據副本。

## Key Takeaway

Know which cache decorator copies, watch dataframe dtypes, and measure resident memory before blaming the framework for bloat.

## Related Concepts
- The st.cache_data Return-Value Contract: Why Mutating What You Get Back Breaks Everything
- Streamlit's Data Model: What 'Sending Data to the Browser' Actually Costs

## Diagram
```mermaid
flowchart TD
    A[User Session Rerun] --> B[Cached Function Called]
    B --> C{Which Decorator}
    C --> D[cache_data Serialise]
    D --> E[Fresh Copy Per Call]
    E --> F[Memory Grows Per Session]
    C --> G[cache_resource Shared]
    G --> H[Single Object No Copy]
```
