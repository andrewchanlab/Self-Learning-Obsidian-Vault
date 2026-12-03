---
title: "2026-11-27 - StreamLit - Learning Point 98"
tags:
  - learning
  - streamlit
created: 2026-11-27
---

# Streamlit's Log Surface: What Appears in the Terminal, What Does Not, and Why

## English

When you run a Streamlit app, the terminal you launched it from becomes a log stream, but it is not a conventional one. `print()` calls in your script do appear in that terminal, because the script executes in the server process and stdout is attached to it. However, those prints are not tied to a specific user's session in any visible way, so in a multi-user deployment the terminal interleaves output from every concurrent session with no attribution. `print` is fine for local debugging, poor for production.

Streamlit has its own logging channel. Setting the environment variable `STREAMLIT_LOG_LEVEL` (or the equivalent config option) controls verbosity of the framework's own logs — startup, WebSocket connections, file-watcher events, and exceptions. These logs go to stderr by default. Your application-level logging via Python's `logging` module also works, but note that Streamlit configures the root logger, so your handlers may interact with its configuration in ways worth checking explicitly rather than assuming.

A critical distinction: exceptions raised in your script are shown in the browser as a traceback by default, and also logged server-side. But exceptions swallowed by a bare `except:` block, or errors inside a background thread you spawned, will not appear in the browser at all. They may only surface in the terminal if your code logs them. This is a common reason a Streamlit app 'silently does nothing' — an exception was caught somewhere and never reported.

In production behind a reverse proxy, the terminal is usually a container log aggregator (journald, Docker logs, a cloud logging service). Because script runs are per-session and concurrent, log lines from different users interleave. To make logs useful, include a session identifier or request context in your log messages — Streamlit exposes session-related objects you can reference — so you can correlate a burst of errors with one user's interaction rather than guessing.

The practical rule: use `st.write` or `st.exception` for anything the user should see, use Python `logging` with structured context for anything an operator should see, and treat `print` as a local-only convenience. The browser and the terminal are two different audiences, and conflating them is how debugging in a rerun-based framework becomes guesswork.

## 中文

當你執行 Streamlit app，你啟動佢嘅嗰個終端機會變成一個日誌流，但佢唔係傳統嗰種。你腳本入面嘅 `print()` 呼叫確實會出現喺終端機，因為腳本喺伺服器 process 入面執行，stdout 就繫喺嗰度。不過，呢啲 print 喺任何可見層面上都冇同特定使用者嘅 session 綁定，所以喺多使用者部署入面，終端機會將每個並行 session 嘅輸出交錯埋一齊，冇歸屬標示。`print` 用嚟本地除錯冇問題，用喺生產就麻麻。

Streamlit 有自己嘅日誌通道。設定環境變數 `STREAMLIT_LOG_LEVEL`（或者等效嘅 config 選項）可以控制框架自身日誌嘅詳細程度——啟動、WebSocket 連線、檔案 watcher 事件同例外。呢啲日誌預設去 stderr。你應用層面透過 Python `logging` 模組寫嘅日誌亦都有效，但要注意 Streamlit 會配置 root logger，所以你嘅 handler 可能會同佢嘅配置互動，值得明確檢查而唔係假設冇事。

一個關鍵分別：你腳本拋出嘅例外預設會喺瀏覽器以 traceback 形式顯示，同時亦會喺伺服器端記錄。但被裸 `except:` 區塊吞掉嘅例外，或者你開嘅背景執行緒入面嘅錯誤，就完全唔會喺瀏覽器出現。佢哋可能只會喺你程式碼有記錄嘅情況下先喺終端機浮現。呢個係 Streamlit app「靜靜地乜都唔做」嘅常見原因——某處有例外被捕捉咗，但從未報告。

喺反向代理後面嘅生產環境，終端機通常係容器日誌聚合器（journald、Docker logs、雲端日誌服務）。因為腳本執行係逐 session 而且並行，唔同使用者嘅日誌行會交錯。要令日誌有用，就要喺日誌訊息入面加入 session 標識或者請求上下文——Streamlit 有提供可以引用嘅 session 相關物件——咁你就可以將一連串錯誤同某個使用者嘅互動對應起來，而唔係靠估。

實用規則：任何使用者應該見到嘅嘢，用 `st.write` 或 `st.exception`；任何營運人員應該見到嘅嘢，用帶結構化上下文嘅 Python `logging`；`print` 就當係本地專用嘅方便工具。瀏覽器同終端機係兩個唔同嘅受眾，將佢哋混為一談，就係喺重跑式框架入面除錯變成靠估嘅原因。

## Key Takeaway

The browser and the terminal serve different audiences — route user-facing output through Streamlit elements and operator-facing output through structured Python logging.

## Related Concepts
- STREAMLIT_LOG_LEVEL
- st.exception and traceback display

## Diagram
```mermaid
flowchart TD
    A[Streamlit App Runs] --> B[print Calls]
    A --> C[Framework Logs]
    A --> D[Script Exceptions]
    B --> E[Terminal Stdout]
    C --> F[Terminal Stderr]
    D --> G[Browser Traceback]
    D --> F
    E --> H[Interleaved Session Logs]
    F --> H
```
