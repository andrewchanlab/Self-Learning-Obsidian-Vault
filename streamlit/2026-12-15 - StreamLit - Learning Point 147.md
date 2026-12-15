---
title: "2026-12-15 - StreamLit - Learning Point 147"
tags:
  - learning
  - streamlit
created: 2026-12-15
---

# The Streamlit App as a Python Package: Entry Points, Relative Imports, and the Root Path Trap

## English

When you run `streamlit run app.py` from a directory, Streamlit adds the script's folder to `sys.path` so that `import mymodule` works. That single behaviour explains most of the mysterious `ModuleNotFoundError` failures people hit after moving a working script into a package. The plain script model is forgiving: every file sits next to every other file, and imports resolve by accident. The moment you restructure into `app/`, `app/pages/`, and `app/services/`, the same import lines break because the working directory and the script directory are no longer the same place.

The rule of thumb is to treat the entry script as a thin launcher. Keep `app.py` at the project root, and put real logic in an importable package beside it, for example `core/` with `__init__.py`. Inside that package, use absolute imports rooted at the package name (`from core.data import load`) rather than relative imports (`from .data import load`). Relative imports depend on how a module was loaded, and the script runner may load your entry file as a top-level module rather than as part of a package, which makes `from .x import y` fail with an import error that looks unrelated to the real cause.

A second trap is module-level side effects. Because the entry script is re-executed on every rerun, anything at module scope runs again: reading a config file, opening a database connection, or calling `st.set_page_config`. Imported modules, by contrast, are cached in `sys.modules` and execute only once per process. That asymmetry is useful — put expensive setup in an imported module and cheap, per-run logic in the script — but it also means a global variable mutated in your script does not persist the way you might expect, while one mutated in an imported module does persist and is shared across sessions.

Finally, understand what the file watcher does and does not watch. During development Streamlit watches the source files it has loaded and triggers a rerun when they change, changes to local modules that live in the app's own directory (or on `PYTHONPATH`) are watched and do trigger a rerun, with the module evicted from `sys.modules` so it is re-imported, while modules living outside that directory and pure data files such as JSON or CSV are generally not watched at all. If you edit a data file and nothing happens, that is expected behaviour, not a bug: rerun manually or touch the script. In production the watcher is off, so the practical discipline is to develop with the same package layout you deploy, so the import graph you test is the import graph that runs.

A useful sanity check before deploying: run the app from a different working directory (`cd /tmp && streamlit run /path/to/app.py`) and confirm it still starts. If it does not, your imports depend on the current directory, and that dependency will eventually bite you behind a reverse proxy, inside a container, or when a colleague clones the repository into a differently named folder.

## 中文

當你喺某個目錄執行 `streamlit run app.py`，Streamlit 會將腳本所在嘅資料夾加入 `sys.path`，所以 `import mymodule` 可以成功。呢個單一行為解釋咗大部分人將一個行得通嘅腳本搬入套件結構之後，遇到神祕 `ModuleNotFoundError` 嘅原因。單純腳本模型係好寬容嘅：每個檔案都同其他檔案擺埋一齊，import 靠巧合就解析得到。但當你重整成 `app/`、`app/pages/`、`app/services/` 之後，同一堆 import 就會失敗，因為工作目錄同腳本目錄已經唔再係同一個地方。

實務上嘅原則是將入口腳本當成一個薄薄嘅啟動器。把 `app.py` 放喺專案根目錄，真正嘅邏輯放喺旁邊一個可 import 嘅套件，例如 `core/` 並加 `__init__.py`。套件內部要用以套件名為根嘅絕對 import（`from core.data import load`），而唔係相對 import（`from .data import load`）。相對 import 依賴模組係點樣被載入；而腳本執行器可能將你嘅入口檔案當成頂層模組載入，而唔係套件嘅一部分，於是 `from .x import y` 會報一個睇落同真正原因無關嘅 import 錯誤。

第二個陷阱係模組層級嘅副作用。因為入口腳本每次 rerun 都會重新執行，模組範圍內嘅任何東西都會再跑一次：讀設定檔、開資料庫連線、呼叫 `st.set_page_config`。相反，被 import 嘅模組會快取喺 `sys.modules`，每個行程只執行一次。呢個不對稱其實好用——把昂貴嘅初始化放喺被 import 嘅模組，把每次執行嘅輕量邏輯放喺腳本——但同時意味住：喺腳本內被改動嘅全域變數唔會如你想像咁持久，而被 import 模組內被改動嘅全域變數就會持久，而且跨 session 共用。

最後，要理解檔案監察器睇咩、唔睇咩。開發期間 Streamlit 會監察已載入嘅原始碼檔案，改動時觸發 rerun；但住喺 app 自己目錄（或 `PYTHONPATH` 上）嘅本地模組，其改動係會被監察、亦會觸發 rerun，並且該模組會被逐出 `sys.modules` 令佢重新被 import；而住喺該目錄以外嘅模組，以及純資料檔（例如 JSON 或 CSV），通常完全唔會被監察。如果你改咗資料檔而無反應，呢個係預期行為，唔係 bug：手動 rerun 或者 touch 一下腳本。生產環境監察器係關閉嘅，所以實際紀律係：開發時就用同部署一樣嘅套件佈局，令你測試嘅 import 圖就係實際運行嘅 import 圖。

部署前一個好實用嘅檢查：由另一個工作目錄執行應用（`cd /tmp && streamlit run /path/to/app.py`），確認仍然啟動得到。如果唔得，即係你嘅 import 依賴當前目錄，而呢個依賴最終會喺反向代理後面、喺容器內、或者同事將 repo clone 到另一個名嘅資料夾時反咬你一口。

## Key Takeaway

Treat the entry script as a thin launcher and put real logic in an importable package with absolute imports, because Streamlit's sys.path behaviour and module caching make script-scope code rerun while imported modules run once.

## Related Concepts
- Python import system
- Streamlit script rerun model

## Diagram
```mermaid
flowchart TD
    A[streamlit run app.py] --> B[script folder added to sys.path]
    B --> C[import mymodule resolves]
    C --> D[restructure into package]
    D --> E[working dir differs from script dir]
    E --> F[imports break ModuleNotFoundError]
    F --> G[thin launcher at root]
    G --> H[absolute imports inside core package]
```
