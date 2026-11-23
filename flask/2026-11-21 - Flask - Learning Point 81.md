---
title: "2026-11-21 - Flask - Learning Point 81"
tags:
  - learning
  - flask
created: 2026-11-21
---

# The Dev Server, the Reloader, and Why Hot Reload Can Bite You

## English

When you run flask run in development, Flask hands your app to Werkzeug's built-in development server. That server is deliberately simple: it is single-threaded by default (unless you pass --with-threads), it is not hardened for hostile traffic, and it prints a warning telling you not to use it in production. The warning is not boilerplate — the dev server has no protection against slowloris-style connections, no worker pool, and its error pages leak source code and stack traces. It exists so you can iterate quickly, not so it can face the internet.

The reloader is the second half of the development experience. When you start with debug mode on (FLASK_DEBUG=1 or app.run(debug=True)), Flask spawns a watcher process that monitors your source files. When a file changes, the watcher kills the child process running your app and starts a fresh one, so your edits take effect without a manual restart. This is why you sometimes see the 'Detected change in ..., reloading' message and why your process ID changes. The reloader watches Python modules by default, plus any extra files you configure with extra_files.

Hot reload has real consequences that surprise people. Because the process restarts, any in-memory state is lost: caches, counters, open connections, and background threads all vanish. If your app opens a database connection pool at import time, every reload tears it down and rebuilds it, which can exhaust connection limits on a shared database during a long editing session. If you started a background thread to poll a queue, it dies with the process — and if your code does not guard against double-start, the new process may start a second thread while the old one lingers briefly. State that lives in module-level globals is especially fragile under the reloader.

Another subtlety: the reloader uses file modification times and, on some platforms, inotify or kqueue. On network filesystems, in containers with mounted volumes, or on virtual machines with clock skew, change detection can misfire — either missing edits or reloading in a loop. If you see the app reloading endlessly, suspect a file being written by the app itself (a log file, a SQLite database, a .pyc) inside a watched directory. Excluding those paths, or setting use_reloader=False, resolves it.

The interactive debugger is the third piece, and the most dangerous. In debug mode, an unhandled exception renders a browser page with a traceback and a console that lets you execute arbitrary Python in the context of the failed frame. That is enormously useful locally and catastrophic if exposed: anyone who can trigger an exception can run code as your process. Treat debug mode as a laptop-only setting, never enable it on a shared host, and remember that some deployment configurations (a stray FLASK_DEBUG in an environment file) can turn it on silently. The dev server and reloader are tools for your machine; production belongs to a real WSGI server behind a real proxy.

## 中文

當你喺開發環境執行 flask run，Flask 會將你嘅應用交畀 Werkzeug 內建嘅開發伺服器。呢個伺服器刻意保持簡單：預設係單執行緒（除非你加 --with-threads），冇針對惡意流量加固，而且會印出警告叫你唔好喺生產環境用。個警告唔係樣板文章——開發伺服器冇防禦 slowloris 式連線、冇 worker pool，佢嘅錯誤頁會洩露原始碼同堆疊追蹤。佢存在係為咗你快速迭代，唔係為咗面對網際網路。

過載器（reloader）係開發體驗嘅另一半。當你以除錯模式啟動（FLASK_DEBUG=1 或 app.run(debug=True)），Flask 會開一個監視程式去監控你嘅原始碼檔案。檔案一變，監視器就殺死執行應用嘅子程式，再開一個新嘅，所以你嘅修改唔使手動重啟就生效。呢個就係點解你有時見到「Detected change in ..., reloading」訊息，同埋點解你嘅 process ID 會變。過載器預設監視 Python 模組，加上你用 extra_files 設定嘅額外檔案。

熱過載有啲真實後果會令人措手不及。因為程式會重啟，任何記憶體狀態都會消失：快取、計數器、開啟咗嘅連線、背景執行緒全部冇曬。如果你嘅應用喺 import 時開資料庫連線池，每次過載都會拆掉再重建，長時間編輯期間可能耗盡共用資料庫嘅連線上限。如果你開咗背景執行緒去輪詢佇列，佢會跟程式一齊死——而如果你嘅程式碼冇防止重複啟動，新程式可能開第二條執行緒，舊嗰條就短暫殘留。放喺模組層級全域變數嘅狀態，喺過載器下尤其脆弱。

另一個微妙之處：過載器用檔案修改時間，喺某啲平臺就用 inotify 或 kqueue。喺網路檔案系統、掛載磁碟區嘅容器，或者時鐘有偏差嘅虛擬機器上面，變更偵測可能出錯——要麼漏咗修改，要麼陷入過載迴圈。如果你見到應用不停過載，就要懷疑有檔案係由應用自己寫入（日誌檔、SQLite 資料庫、.pyc）而又喺被監視嘅目錄入面。排除呢啲路徑，或者設定 use_reloader=False，就可以解決。

互動式除錯器係第三部分，亦係最危險嘅。喺除錯模式下，未處理嘅例外會渲染一個瀏覽器頁面，有堆疊追蹤同一個控制檯，畀你喺失敗幀嘅語境入面執行任意 Python。本地用極之方便，一旦暴露就係災難：任何能夠觸發例外嘅人，都可以用你嘅程式身分執行程式碼。將除錯模式當成只限手提電腦嘅設定，永遠唔好喺共用主機開啟，亦要記住某啲部署設定（環境檔案入面一個唔小心嘅 FLASK_DEBUG）可以靜靜雞開咗佢。開發伺服器同過載器係你部機嘅工具；生產環境屬於真正嘅 WSGI 伺服器，擺喺真正嘅代理後面。

## Key Takeaway

The dev server and reloader are laptop-only tools; debug mode exposes an interactive Python console, and hot reload silently destroys in-memory state on every restart.

## Related Concepts
- Werkzeug development server
- Debug mode

## Diagram
```mermaid
flowchart TD
    A[flask run with debug on] --> B[Werkzeug dev server starts]
    B --> C[Watcher process monitors source files]
    C --> D[File change detected]
    D --> E[Kill child app process]
    E --> F[Start fresh child process]
    F --> G[In memory state lost]
    G --> H[Connections and threads rebuilt]
```
