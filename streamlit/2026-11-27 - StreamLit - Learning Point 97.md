---
title: "2026-11-27 - StreamLit - Learning Point 97"
tags:
  - learning
  - streamlit
created: 2026-11-27
---

# The Script as a Contract: How Streamlit Handles Imports, Module State, and Repeated Execution

## English

Every rerun re-executes your script top to bottom. That sentence is familiar, but its consequences for imports and module-level state are less obvious. Python caches imported modules in `sys.modules`, so `import pandas as pd` at the top of your script does not re-import pandas on each rerun; the import statement runs, but it resolves to the already-loaded module object. This is why reruns are usually fast even when your script imports heavy libraries.

However, module-level code in your own helper modules runs only once, on first import, not on every rerun. If you put `DATA = load_csv()` at the top of `helpers.py`, it executes once when the module is first imported and never again during the session, even as the script reruns hundreds of times. That can be exactly what you want (load once, reuse) or a silent bug (stale data that never refreshes). The fix is to move such work into functions called from the script, or into a cached function whose arguments control invalidation.

The script itself is different: it is not imported as a module, it is executed fresh in a new namespace each rerun. Module-level variables in `app.py` are recreated every time, so `counter = 0` at the top of your script resets on every interaction. This asymmetry — helper modules persist, the main script does not — is a frequent source of confusion. The mental model is: the main script is a function called repeatedly; imported modules are long-lived singletons.

Mutating imported module state is therefore dangerous. If `helpers.py` defines a global list and your script appends to it, that list grows across reruns and across users in the same process, because the module object is shared. Session-scoped data belongs in `st.session_state`; process-wide immutable data belongs in a cached function or a module-level constant that is never mutated. Treat module globals as read-only configuration unless you have a specific, documented reason otherwise.

A practical consequence: restructuring code into modules changes its execution semantics. Moving a data load from `app.py` into a helper module silently converts 'runs every rerun' into 'runs once per process'. That is often a performance win, but it changes freshness guarantees. When behaviour shifts after a refactor, check whether you moved code across the script/module boundary without noticing.

## 中文

每次重跑都會由頭到尾重新執行你嘅腳本。呢句話好熟悉，但佢對 import 同模組層級狀態嘅後果就冇咁明顯。Python 會將已 import 嘅模組快取喺 `sys.modules`，所以腳本頂部嘅 `import pandas as pd` 唔會每次重跑都重新 import pandas；import 語句會執行，但佢解析到嘅係已經載入嘅模組物件。所以即使你嘅腳本 import 重型函式庫，重跑通常都仲係快。

不過，你自己輔助模組入面嘅模組層級程式碼只會喺首次 import 時執行一次，唔會每次重跑都執行。如果你喺 `helpers.py` 頂部寫 `DATA = load_csv()`，佢會喺模組首次 import 時執行一次，之後喺整個 session 都唔會再執行，即使腳本重跑幾百次都一樣。呢個可能正正係你想要嘅效果（載入一次、重複使用），亦可能係一個無聲 bug（資料過時、永遠唔會刷新）。解決方法係將呢類工作搬入由腳本呼叫嘅函數，或者搬入一個由參數控制失效嘅快取函數。

腳本本身唔同：佢唔係以模組形式 import，而係每次重跑喺一個新命名空間入面重新執行。`app.py` 入面嘅模組層級變數每次都會重新建立，所以腳本頂部嘅 `counter = 0` 每次互動都會重置。呢個不對稱——輔助模組會持久、主腳本唔會——係常見嘅混淆來源。心智模型係：主腳本係一個被反覆呼叫嘅函數；已 import 嘅模組係長壽嘅單例。

所以改動已 import 模組嘅狀態係危險嘅。如果 `helpers.py` 定義一個全域 list，而你嘅腳本向佢 append，呢個 list 會喺同一 process 內跨重跑、跨使用者不斷增長，因為模組物件係共用嘅。Session 範圍嘅資料應該放喺 `st.session_state`；process 範圍嘅不變資料應該放喺快取函數或者一個永不改動嘅模組層級常數。除非你有具體而又有文件記錄嘅理由，否則應該將模組全域變數當成唯讀設定。

一個實際後果係：將程式碼重組成模組會改變佢嘅執行語義。將資料載入由 `app.py` 搬入輔助模組，會無聲地將「每次重跑都執行」變成「每個 process 執行一次」。呢個通常係效能提升，但會改變資料新鮮度嘅保證。如果重構之後行為有變，就要檢查你係咪不知不覺間將程式碼搬過腳本／模組嘅界線。

## Key Takeaway

The main script re-executes on every rerun, but imported modules do not — moving code across that boundary silently changes how often it runs.

## Related Concepts
- sys.modules caching
- module-level state

## Diagram
```mermaid
flowchart TD
    A[Script Rerun Starts] --> B[Import Statements Run]
    B --> C[sys.modules Cache Hit]
    C --> D[Helper Module Singleton]
    D --> E[Module Level Code Once]
    A --> F[Fresh Script Namespace]
    F --> G[Script Variables Reset]
    D --> H[Shared State Risk]
    G --> H
```
