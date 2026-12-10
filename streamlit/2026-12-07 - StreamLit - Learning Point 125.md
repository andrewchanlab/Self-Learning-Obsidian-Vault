---
title: "2026-12-07 - StreamLit - Learning Point 125"
tags:
  - learning
  - streamlit
created: 2026-12-07
---

# The Dependency Graph of a Rerun: Why Import Order and Side Effects Bite

## English

Because a Streamlit script re-executes top to bottom on every interaction, everything at module level runs again and again. That includes imports. Python caches imported modules in sys.modules, so a second import of pandas is cheap — it returns the already-loaded module object. But the side effects that happen at import time, and the module-level code in your own files, are a different story. If your helpers.py has a top-level statement that opens a file, queries an API, or builds a large lookup table, that statement runs every single rerun, because Streamlit re-executes the main script and the main script re-imports nothing (the module is cached) — but any top-level code in the main script itself absolutely reruns.

This creates a subtle asymmetry that trips people up. Code inside an imported module runs once per process (on first import). Code at the top level of the Streamlit entry script runs once per rerun. So moving an expensive initialisation into a separate module 'fixes' the performance problem — and quietly introduces a different one: that initialisation now happens once, at whatever moment the first session imports the module, and every subsequent session shares the result. If the initialisation depends on per-user data, you have just created a cross-user leak.

The right pattern is to be explicit about which is which. Per-process, expensive, shared state belongs in st.cache_resource, because the decorator makes the sharing visible and controllable. Per-run, cheap setup belongs inline. Anything that depends on user input must be computed inside the run, after the widget that supplies the input. If you find yourself relying on import-time side effects for correctness, that is a signal the dependency is implicit and will eventually break.

Import order also matters more than in a normal script. If module A imports module B and B reads a config file at import time, the config is read exactly once, at the first import, and never again — even if the file changes. In a long-running Streamlit process, that means editing a config file in production has no effect until restart. The fix is to read config inside a cached function with an explicit TTL or an explicit invalidation, so that the read is a deliberate event rather than an import accident.

Finally, watch for circular imports. In a plain script they fail loudly at startup; in a Streamlit app they can fail at the worst possible moment, mid-rerun, producing a traceback in the browser for one user while the process stays alive for others. Keep your module graph shallow and acyclic, and keep the entry script thin — mostly widget calls and orchestration, with the real logic in importable, testable modules.

## 中文

因為 Streamlit 腳本喺每次互動都會由頭到尾重新執行，所以所有 module 層級嘅嘢都會一次又一次咁跑，包括 import。Python 會將已 import 嘅 module 快取喺 sys.modules，所以第二次 import pandas 好便宜——佢交返已載入嘅 module 物件。但 import 時發生嘅副作用，同你自己檔案入面嘅 module 層級程式碼，就係另一回事。如果你嘅 helpers.py 有一句頂層陳述式開檔案、查 API 或者建立大型查詢表，嗰句會每次 rerun 都跑，因為 Streamlit 會重新執行主腳本，而主腳本唔會重新 import 任何嘢（module 已快取）——但主腳本自己嘅頂層程式碼就絕對會重跑。

呢個造成一個微妙嘅不對稱，好多人中招。已 import module 入面嘅程式碼每個進程只跑一次（首次 import 時）。Streamlit 入口腳本頂層嘅程式碼就每次 rerun 跑一次。所以將昂貴初始化搬去另一個 module 會「修好」效能問題——同時靜靜雞引入另一個問題：嗰個初始化而家只發生一次，喺第一個 session import 嗰個 module 嘅嗰一刻，之後每個 session 都共享結果。如果初始化依賴每個使用者唔同嘅數據，你剛剛就製造咗一個跨使用者洩漏。

正確模式係明確區分邊個係邊個。每個進程、昂貴、共享嘅狀態應該放喺 st.cache_resource，因為裝飾器令共享變得可見同可控。每次執行、便宜嘅設定就放喺 inline。任何依賴使用者輸入嘅嘢，必須喺執行內部、喺提供輸入嘅組件之後計算。如果你發現自己靠 import 時副作用嚟保證正確性，咁就係訊號：依賴係隱含嘅，終有一日會爆。

Import 次序亦比普通腳本更重要。如果 module A import module B，而 B 喺 import 時讀 config 檔，config 只會喺首次 import 時讀一次，之後永遠唔會再讀——即使檔案改咗。喺長壽命 Streamlit 進程入面，即係生產環境改 config 檔要等到重啟才生效。修正方法係喺有明確 TTL 或者明確失效機制嘅快取函數入面讀 config，令讀取成為一個刻意事件，而唔係 import 意外。

最後，小心循環 import。喺普通腳本佢哋會喺啟動時大聲失敗；喺 Streamlit app 佢哋可以喺最差嘅時刻失敗，即係 rerun 中途，令一個使用者喺瀏覽器見到 traceback，而進程對其他使用者仍然存活。保持 module 圖淺同無環，保持入口腳本精簡——主要係組件呼叫同編排，真正邏輯放喺可 import、可測試嘅 module。

## Key Takeaway

Module-level code runs once per process while entry-script code runs once per rerun; make that distinction explicit with cache_resource rather than relying on import side effects.

## Related Concepts
- The Script as a Contract: How Streamlit Handles Imports, Module State, and Repeated Execution
- Structuring a Streamlit Codebase: Modules, Imports, and the Cost of a Monolith Script

## Diagram
```mermaid
flowchart TD
    A[User Interaction] --> B[Main Script Reruns Top to Bottom]
    B --> C[Module Level Code Executes Again]
    C --> D[Imports Check sys.modules Cache]
    D --> E[Cached Modules Return Fast]
    D --> F[Top Level Side Effects Rerun]
    F --> G[Expensive Work Repeated]
    G --> H[Move To cache_resource Or Inline]
```
