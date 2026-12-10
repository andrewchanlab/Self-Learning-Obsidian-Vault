---
title: "2026-12-06 - StreamLit - Learning Point 120"
tags:
  - learning
  - streamlit
created: 2026-12-06
---

# Logging and Observability in a Rerun-Driven App

## English

A Streamlit app is a long-lived Python process that reruns its script many times, and that changes what logging means. When you call print() or logging.info() inside your script, the output goes to the terminal where `streamlit run` was started, not to the browser. Because the script reruns on nearly every widget interaction, a single user clicking a slider ten times can produce ten copies of the same log line, and ten users can produce a flood. The practical fix is to log at the right layer: log inside cached functions and connection helpers (which run rarely), not inside the top-level script body (which runs constantly). If you must log from the script body, guard it behind an explicit trigger such as a button press, or include a session identifier so you can tell whose rerun produced which line.

A second subtlety is that Streamlit's own runtime emits its own logs — startup messages, WebSocket connection events, and uncaught exceptions with tracebacks — into the same terminal. That is useful during development but noisy in production. When you deploy behind a process manager or container orchestrator, redirect stdout and stderr to a log collector, and consider setting the log level through Streamlit's configuration rather than relying on defaults. Uncaught exceptions in the script are surfaced both in the browser (as a red traceback element) and in the terminal log, which means the same error can appear twice in different places.

For real observability you usually want more than text logs. Because each rerun is a discrete unit of work, it is natural to wrap the expensive parts of your script — database queries, model inference, API calls — in timing instrumentation and emit structured records (JSON lines with a run id, user session id, duration, and outcome). That gives you latency percentiles per operation instead of a wall of interleaved print statements. Keep in mind that anything you log about a user's inputs may be sensitive; the same care you apply to secrets should apply to logged widget values.

A common trap is expecting print() to appear in the browser. It never does. If you want to show diagnostic information to the person using the app, use st.write, st.code, st.json, or st.exception deliberately, and remember that those elements are part of the rendered page and will be visible to anyone with the URL unless you gate them. Conversely, if you want something in the terminal only, print() and logging are correct — just be aware of the rerun multiplier.

Finally, treat log volume as a design constraint. A dashboard that reruns every few seconds per user, each rerun logging three lines, will generate a surprising amount of noise at even modest concurrency. Sampling, log levels, and moving verbose logging behind a debug flag are cheap habits that keep your terminal and your log bill readable.

## 中文

Streamlit 應用是一個長期運行的 Python 進程，會多次重跑同一個腳本，所以「記錄日誌」的意義跟一般程式不同。當你在腳本裡呼叫 print() 或 logging.info()，輸出會送到啟動 `streamlit run` 的那個終端機，而不是瀏覽器。由於幾乎每次組件互動都會觸發重跑，一個使用者拉十次滑桿就可能產生十份相同的日誌，十個使用者就變成洪水。實務上的解法是「在對的層級記錄」：把日誌放在有快取的函數和連線輔助函數裡（它們很少執行），而不是放在腳本最外層（它幾乎每次都在跑）。如果一定要在腳本主體記錄，就用明確的觸發條件（例如按下按鈕）包住它，或加上 session 識別碼，讓你知道哪一行日誌來自哪一次重跑。

第二個微妙之處是：Streamlit 執行環境本身也會輸出日誌——啟動訊息、WebSocket 連線事件、未捕捉的例外與 traceback——全部混在同一個終端機。開發時很有用，正式環境就很吵。部署在進程管理器或容器編排之下時，把 stdout 和 stderr 導向日誌收集器，並考慮透過 Streamlit 的設定調整日誌等級，而不是依賴預設值。腳本裡未捕捉的例外會同時出現在瀏覽器（紅色 traceback 元素）和終端機日誌中，也就是同一個錯誤可能在兩個地方各出現一次。

若要做真正的可觀測性，通常不只靠文字日誌。因為每次重跑都是一個離散的工作單位，很自然就會把腳本裡昂貴的部分——資料庫查詢、模型推論、API 呼叫——包上計時，輸出結構化紀錄（JSON lines，含 run id、使用者 session id、耗時、結果）。這樣你得到的是每個操作的延遲百分位，而不是一堆交錯的 print。要記住：任何關於使用者輸入的日誌都可能是敏感資料；你對 secrets 的謹慎，也該套用到被記錄的組件值上。

常見的誤解是以為 print() 會出現在瀏覽器。它永遠不會。若想把診斷資訊給使用應用的人看，要刻意使用 st.write、st.code、st.json 或 st.exception，並記得這些元素是渲染頁面的一部分，任何拿到網址的人都看得到，除非你把它們藏起來。反過來說，若只想留在終端機，print() 和 logging 就是正確做法——只要留意重跑帶來的放大效應。

最後，把日誌量當成設計限制。一個每個使用者每隔幾秒就重跑、每次重跑記三行的儀表板，在中等併發下就會產生驚人的噪音。抽樣、日誌等級、把冗長日誌藏在 debug 旗標後面，都是讓終端機和帳單保持可讀的便宜習慣。

## Key Takeaway

Log where the code runs rarely (cached functions), not where it runs constantly (the script body), and never expect print() to reach the browser.

## Related Concepts
- Caching: Avoiding Expensive Recomputation
- Streamlit's Log Surface: What Appears in the Terminal, What Does Not, and Why

## Diagram
```mermaid
flowchart TD
    A[User interacts with widget] --> B[Streamlit reruns script]
    B --> C[Top level script body runs]
    C --> D[Logging inside body floods terminal]
    B --> E[Cached functions run rarely]
    E --> F[Logging inside cache is safe]
    C --> G[Uncaught exception appears in browser and terminal]
    F --> H[Structured records with run id and duration]
    G --> H
```
