---
title: "2026-12-10 - StreamLit - Learning Point 133"
tags:
  - learning
  - streamlit
created: 2026-12-10
---

# The st.cache_data vs st.cache_resource Split: Choosing the Right Cache

## English

Streamlit ships two cache decorators, and the difference between them is not cosmetic. `@st.cache_data` is for functions that return data: DataFrames, lists, dicts, strings, numbers. `@st.cache_resource` is for functions that return shared, un-copyable resources: database connections, ML models, thread pools, file handles. The split exists because the two use cases have opposite requirements around copying and mutation, and picking the wrong one produces bugs that look like data corruption or connection leaks.

The key behaviour of `st.cache_data` is that it serialises the return value and hands each caller a fresh copy. That sounds wasteful, but it is a safety feature: if two users both call a cached function that returns a DataFrame and one of them mutates a column, the other user's copy is untouched. The cost is that every call pays a deserialisation price, and some objects — open sockets, model weights, locks — simply cannot be serialised or should not be duplicated. If you try to cache a database connection with `cache_data`, you will either get an error or, worse, get a copy that is not actually connected to anything useful.

`st.cache_resource` does the opposite: it stores the object once and returns the same instance to every caller. That is exactly what you want for a model or a connection pool, because loading a model is expensive and a connection pool is meant to be shared. But it is also dangerous, because there is no copy between users. If one user's code mutates the shared object — closes the connection, changes a model's state, appends to a shared list — every other user sees the damage. The rule of thumb is: `cache_resource` returns things that are safe to share and that you promise not to mutate, and `cache_data` returns things that callers might reasonably modify.

Hashing works the same way for both decorators: arguments must be hashable, and the cache key is derived from the function's arguments plus its code. That is why passing an unhashable object like a live connection or a `st.session_state` proxy as an argument to a cached function fails. The workaround is to pass a stable identifier — a connection name, a model version string, a file path — and resolve the actual object inside the function. This keeps the cache key stable across reruns and lets the cache hit reliably.

A common real-world pattern combines both: use `cache_resource` to load a sentence-transformer model once, then use `cache_data` to cache the embeddings for a given list of strings. The model is shared and never mutated; the embeddings are pure data and safe to hand out as copies. If you find yourself reaching for `cache_data` on a connection or `cache_resource` on a DataFrame, stop and ask which contract you actually need. The decorator is a contract about copying, not just a performance hint.

## 中文

Streamlit 有兩個 cache 裝飾器，佢哋嘅分別唔係裝飾性咁簡單。`@st.cache_data` 係俾回傳資料嘅函式用：DataFrame、list、dict、字串、數字。`@st.cache_resource` 係俾回傳共享、唔可以複製嘅資源嘅函式用：資料庫連線、ML 模型、thread pool、檔案 handle。呢個分工存在，係因為兩種用途對複製同變更嘅要求啱啱相反，揀錯就會出啲睇落似資料損壞或者連線洩漏嘅 bug。

`st.cache_data` 嘅關鍵行為係：佢會序列化回傳值，然後俾每個呼叫者一份全新副本。聽落好似好浪費，但其實係安全功能：如果兩個使用者都呼叫一個回傳 DataFrame 嘅 cached 函式，其中一個改咗某一欄，另一個使用者嗰份副本唔會受影響。代價係每次呼叫都要付反序列化嘅價，而且有啲物件——開住嘅 socket、模型權重、lock——根本序列化唔到，或者唔應該被複製。如果你試圖用 `cache_data` 去 cache 一條資料庫連線，你要麼會出錯，要麼更慘：攞到一份其實冇真正連到任何有用嘢嘅副本。

`st.cache_resource` 就相反：佢將物件存一次，然後每個呼叫者都攞到同一個 instance。呢個正正就係模型或者連線池想要嘅效果，因為載入模型好貴，而連線池本身就係設計嚟共享。但佢同時危險，因為使用者之間冇副本。如果某個使用者嘅程式碼改咗個共享物件——關咗條連線、改咗模型狀態、append 落一個共享 list——其他所有使用者都會見到個破壞。經驗法則係：`cache_resource` 回傳啲可以安全共享、而且你承諾唔會改嘅嘢；`cache_data` 回傳啲呼叫者有可能合理咁修改嘅嘢。

兩個裝飾器嘅 hashing 機制一樣：引數必須可 hash，而 cache key 係由函式引數加埋函式程式碼推匯出嚟。呢個就係點解將一個唔可 hash 嘅物件（例如活生生嘅連線或者 `st.session_state` proxy）傳做 cached 函式嘅引數會失敗。變通方法係傳一個穩定嘅識別碼——連線名、模型版本字串、檔案路徑——然後喺函式內部解析返個實際物件。咁樣 cache key 喺 rerun 之間保持穩定，cache 就可以可靠咁命中。

一個常見嘅真真實模式會同時用兩者：用 `cache_resource` 載入 sentence-transformer 模型一次，然後用 `cache_data` 去 cache 某個字串清單嘅 embeddings。模型係共享而且永遠唔會被改；embeddings 係純資料，安全咁以副本形式派出去。如果你發現自己想喺連線上用 `cache_data`，或者喺 DataFrame 上用 `cache_resource`，停一停，問嚇自己究竟需要邊份合約。個裝飾器係一份關於複製嘅合約，唔止係效能提示。

## Key Takeaway

cache_data copies and cache_resource shares: pick based on whether callers may mutate the object, not just on whether it is expensive to compute.

## Related Concepts
- The st.cache_data Return-Value Contract: Why Mutating What You Get Back Breaks Everything
- Three Kinds of State: session_state, cache_data, cache_resource

## Diagram
```mermaid
flowchart TD
    A[Function to cache] --> B{Return type}
    B -->|Data| C[cache_data]
    B -->|Resource| D[cache_resource]
    C --> E[Serialize result]
    E --> F[Fresh copy per caller]
    F --> G[Safe mutation per user]
    D --> H[Store single instance]
    H --> I[Shared across callers]
```
