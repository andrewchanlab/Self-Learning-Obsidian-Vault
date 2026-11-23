---
title: "2026-11-20 - StreamLit - Learning Point 72"
tags:
  - learning
  - streamlit
created: 2026-11-20
---

# The st.cache_data Return-Value Contract: Why Mutating What You Get Back Breaks Everything

## English

When you decorate a function with st.cache_data, Streamlit does not hand you the original object you returned. It serialises the return value (by default with pickle) and, on every subsequent hit, unpickles a fresh copy. That design choice is deliberate: if two users or two reruns shared the same mutable object, one user's in-place edit would silently corrupt the other's data. The practical consequence is that identity is not preserved. `cached_fn() is cached_fn()` is False, `id()` differs, and any object that cannot be pickled — an open database connection, a thread lock, a generator — will raise a caching error rather than a silent bug. This is also why st.cache_resource exists as the sibling decorator: it stores the object itself, by reference, with no copying, which is exactly what you want for connection pools and loaded ML models but exactly what you do not want for a DataFrame you intend to mutate.

The most common failure pattern is subtle. Suppose your cached function returns a DataFrame and later code does `df['new_col'] = ...` or `df.drop(columns=..., inplace=True)`. On a cache hit you get a fresh copy, so the mutation is harmless — but on a cache miss you get the original object, and the mutation sticks. That asymmetry means a bug can appear only on the first run and vanish on every rerun, which is one of the hardest kinds of bug to reproduce. The safe habit is to treat cached_data return values as read-only and to call `.copy()` explicitly when you need to modify. If you find yourself copying a large object on every rerun, that is a signal the expensive part should move into the cached function and the cheap mutation should happen outside it.

Hashing is the other half of the contract. Streamlit decides whether to call your function by hashing its arguments, and the hash must be stable across reruns. A pandas DataFrame hashes by content, which is convenient but costs time proportional to size — caching a function that takes a 500 MB DataFrame as an argument can be slower than just recomputing. Unhashable arguments (a list is fine, a dict is fine, but a custom class without __hash__ or a lambda is not) cause Streamlit to skip the cache and warn. Passing `_` as a leading underscore on a parameter name tells Streamlit to ignore that argument entirely during hashing, which is the standard escape hatch for passing a connection or a client object into a cached function.

There is also a time dimension. `st.cache_data(ttl=...)` expires entries after a wall-clock duration, and `max_entries` caps how many distinct argument combinations are retained, evicting least-recently-used ones. Without a cap, a function called with a user-supplied search string will accumulate one cache entry per string ever typed, and memory grows without bound — a slow leak that only shows up under real traffic. For functions that must reflect fresh data (a live price feed, a database count), set a short ttl rather than calling `st.cache_data.clear()` from inside the script, because clearing on every run defeats caching entirely.

Finally, remember that cache is process-wide, not session-scoped. Two browser tabs, two users, and the developer's own preview all share the same cache entries. That is what makes it powerful — the first user pays the cost, everyone else gets the result — but it also means cached data must be safe to share. Anything user-specific, permission-filtered, or derived from session state should not be cached under a key that omits the user identity, or one user will see another's rows. The rule of thumb: cache pure functions of their arguments, and make every input that affects the output an explicit argument.

## 中文

當你用 st.cache_data 裝飾一個函數，Streamlit 唔會直接畀返你原本嘅物件。佢會先序列化回傳值（預設用 pickle），之後每次命中緩存都反序列化出一份全新副本。呢個設計係刻意嘅：如果兩個用戶或者兩次重跑共用同一個可變物件，其中一個用戶嘅原地修改就會靜靜雞汙染另一個用戶嘅數據。實際後果係物件身分唔會保留：`cached_fn() is cached_fn()` 係 False，`id()` 唔同，而任何無法 pickle 嘅物件——開住嘅資料庫連線、線程鎖、生成器——會直接拋出緩存錯誤，而唔會變成隱形 bug。呢個亦係 st.cache_resource 存在嘅原因：佢按引用儲存物件本身，唔複製，正正係連線池同已載入 ML 模型想要嘅效果，但就唔係你想改嘅 DataFrame 想要嘅效果。

最常見嘅出錯模式好隱蔽。假設你嘅緩存函數回傳一個 DataFrame，之後嘅程式碼做 `df['new_col'] = ...` 或者 `df.drop(columns=..., inplace=True)`。命中緩存時你攞到新副本，所以修改無害；但未命中時你攞到原本物件，修改就會留低。呢種不對稱令 bug 可能只在第一次運行出現，之後每次重跑都消失，係最難重現嘅一類 bug。安全習慣係將 cache_data 嘅回傳值當成唯讀，需要修改時明確呼叫 `.copy()`。如果你發現每次重跑都要複製一個大物件，咁就係訊號：昂貴嘅部分應該搬入緩存函數，便宜嘅修改應該留喺外面。

雜湊係合約嘅另一半。Streamlit 靠雜湊函數參數去決定要唔要真正呼叫你嘅函數，而雜湊必須跨重跑穩定。pandas DataFrame 按內容雜湊，方便但成本同大小成正比——用一個 500 MB DataFrame 做參數嘅緩存函數，可能慢過直接重算。無法雜湊嘅參數（list 同 dict 都得，但冇 __hash__ 嘅自訂類或者 lambda 就唔得）會令 Streamlit 跳過緩存並發出警告。喺參數名前加底線（例如 `_conn`）就係話畀 Streamlit 聽雜湊時完全忽略呢個參數，係傳連線或者 client 物件入緩存函數嘅標準做法。

仲有時間維度。`st.cache_data(ttl=...)` 會喺指定秒數後令條目過期，`max_entries` 就限制保留幾多個唔同參數組合，超出時按最近最少使用淘汰。冇上限嘅話，一個用用戶輸入搜尋字串做參數嘅函數，會為每個打過嘅字串留一個條目，記憶體無上限增長——呢種慢速洩漏通常要真實流量先浮現。對於必須反映最新數據嘅函數（即時報價、資料庫計數），應該設短 ttl，而唔係喺腳本入面每次呼叫 `st.cache_data.clear()`，因為每次清空等於完全冇緩存。

最後要記住：緩存係整個進程共用，唔係每個 session 獨立。兩個瀏覽器分頁、兩個用戶、開發者自己嘅預覽，全部共用同一批緩存條目。呢點正正係佢強大嘅原因——第一個用戶付代價，其他人直接攞結果——但亦意味住緩存數據必須可以安全共用。任何同用戶相關、經權限過濾、或者由 session state 衍生嘅嘢，都唔應該喺雜湊鍵漏咗用戶身分嘅情況下緩存，否則一個用戶會見到另一個用戶嘅資料。經驗法則：只緩存參數嘅純函數，並且令每個影響輸出嘅輸入都成為明確參數。

## Key Takeaway

Treat st.cache_data return values as immutable copies keyed by hashed arguments, and use st.cache_resource only for objects that must stay shared by reference.

## Related Concepts
- Pickle serialisation boundary
- Cache key hashing

## Diagram
```mermaid
flowchart TD
    A[Call cached function] --> B{Cache hit}
    B -->|Yes| C[Unpickle fresh copy]
    B -->|No| D[Run function return object]
    C --> E[Caller gets copy]
    D --> E
    E --> F{Mutate in place}
    F -->|Hit| G[Harmless copy edited]
    F -->|Miss| H[Original object corrupted]
```
