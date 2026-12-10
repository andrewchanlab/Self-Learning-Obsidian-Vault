---
title: "2026-12-11 - StreamLit - Learning Point 136"
tags:
  - learning
  - streamlit
created: 2026-12-11
---

# The Cost of Being a Long-Lived Process: Memory You Cannot See

## English

A Streamlit app is not a request-scoped web handler; it is a long-running Python process that serves many users over hours or days. That architectural choice is what makes the framework feel so natural — you keep your model in memory, your database connection stays open, your cache stays warm — but it also means memory accumulates in ways that a traditional request-response app never experiences. Understanding where that memory goes is the difference between an app that runs for a week and one that needs a restart every few hours.

The obvious culprits are caches. `st.cache_data` stores return values keyed by hashed arguments, and every distinct argument set adds a new entry. If your arguments include something with high cardinality — a user id, a timestamp, a free-text query — the cache grows without bound. `st.cache_resource` is worse in a sense, because it holds a single object per function and that object may itself hold large state (a loaded model, a connection pool, a DataFrame). Neither cache has a default size limit you can rely on; you have to think about eviction yourself, either by bounding the argument space or by using `max_entries` where the API supports it.

The subtler leak is per-session state. Each browser session gets its own `st.session_state` dictionary, and if you stash large objects in it — a DataFrame, a model, a PIL image — they live until the session ends. Sessions end on disconnect, but disconnects are not always prompt, and a user who leaves a tab open keeps their session alive. Multiply that by the number of concurrent users and the memory adds up quietly.

Then there is the copy problem. Streamlit frequently copies data on its way to the browser: a DataFrame you pass to `st.dataframe` may be serialised, sliced, or converted to Arrow, and the original stays in Python memory. If you build a new DataFrame on every rerun from a cached one, you are paying for both. The fix is usually to cache the expensive construction and to pass references rather than rebuild, and to be honest about which columns the user actually needs.

A practical approach is to instrument, not guess. Log `len(st.session_state)` and the size of your caches periodically, watch the process RSS in your deployment, and treat a monotonic rise as a bug rather than a fact of life. Restarting the process is a band-aid; understanding which of the four sources above is growing is the actual fix.

## 中文

Streamlit 應用唔係一個 request-scoped 嘅 web handler，而係一個長時間運行嘅 Python 進程，幾個鐘甚至幾日咁服務好多使用者。呢個架構選擇正正係框架咁自然嘅原因——你個模型留喺記憶體、資料庫連線唔使開開關關、快取保持溫暖——但同時代表記憶體會以傳統 request-response 應用從來唔會遇到嘅方式累積。明白啲記憶體去咗邊，就係一個應用可以行一個禮拜、定係每隔幾個鐘就要重啟嘅分別。

最明顯嘅元兇係快取。`st.cache_data` 用 hash 咗嘅參數做 key 儲存回傳值，每一組唔同嘅參數就加一個新 entry。如果你嘅參數包含高基數嘅嘢——使用者 id、時間戳、自由文字查詢——快取就會無上限咁長大。`st.cache_resource` 某程度上更麻煩，因為每個函數只會揸住一個物件，而嗰個物件本身可能揸住大量狀態（載入咗嘅模型、連線池、DataFrame）。兩個快取都冇一個你可以倚賴嘅預設大小上限；你要自己諗淘汰策略，一係限制參數空間，一係喺 API 支援嘅地方用 `max_entries`。

更隱蔽嘅洩漏係每個 session 嘅狀態。每個瀏覽器 session 有自己嘅 `st.session_state` 字典，如果你喺入面塞大物件——DataFrame、模型、PIL 圖片——佢哋會生存到 session 結束為止。Session 喺斷線時結束，但斷線唔一定即時，而且一個開住 tab 唔理嘅使用者會令佢個 session 一直生存。乘以同時使用者數目，記憶體就靜靜雞累積。

然後係複製問題。Streamlit 喺送資料去瀏覽器途中經常會複製：你傳俾 `st.dataframe` 嘅 DataFrame 可能會被序列化、切片、或者轉做 Arrow，而原本嗰個仍然留喺 Python 記憶體。如果你每次 rerun 都由快取嗰個建一個新 DataFrame，你就兩邊都俾錢。解決方法通常係快取昂貴嘅建構、傳 reference 而唔係重建，並且老實咁面對使用者其實需要邊幾欄。

實用做法係量度，唔係靠估。定期 log `len(st.session_state)` 同你啲快取嘅大小，喺部署環境睇住進程嘅 RSS，將單調上升當成 bug 而唔係理所當然。重啟進程只係膠布；搞清楚上面四個來源邊個喺度長大，先係真正嘅修法。

## Key Takeaway

A Streamlit app is a long-lived process, so memory grows through caches, per-session state, and hidden copies — measure it, bound it, and treat monotonic growth as a bug.

## Related Concepts
- st.cache_data vs st.cache_resource
- Session identity and reconnects

## Diagram
```mermaid
flowchart TD
    A[Long Lived Streamlit Process] --> B[Cache Data Entries]
    A --> C[Cache Resource Objects]
    A --> D[Session State Per User]
    A --> E[Data Copies To Browser]
    B --> F[Unbounded Growth]
    C --> F
    D --> G[Delayed Session End]
    G --> F
    E --> H[Transient Memory Overhead]
    F --> I[Memory Accumulates]
```
