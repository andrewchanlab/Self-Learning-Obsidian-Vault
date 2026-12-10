---
title: "2026-12-10 - StreamLit - Learning Point 132"
tags:
  - learning
  - streamlit
created: 2026-12-10
---

# Streamlit's Community Cloud Quotas: Resource Limits You Inherit

## English

When you deploy to Streamlit Community Cloud, you are not getting a generic virtual machine. You are getting a container with a fixed CPU share, a memory ceiling, and an idle policy, all of which are documented but easy to forget. The free tier historically gives you roughly one CPU core and around 1 GB of RAM per app, and apps that sit idle get put to sleep so that the next visitor triggers a cold start. That cold start re-runs your module imports and any code at the top of your script, which is why a heavy `import pandas` plus a large model load can turn a ten-second wake-up into a thirty-second one. Understanding this shapes how you design your app: you cannot assume you own the machine.

The practical consequence is that anything you load at import time is paid for on every cold start, and anything you keep in memory is charged against that 1 GB ceiling for as long as the app is awake. A `@st.cache_data` function that returns a 300 MB DataFrame is not free — it lives in the process and counts against the limit. If two users hit your app simultaneously, they share that process and that memory budget, so a cache sized for one user can quietly push you over the ceiling when a second session arrives. This is why the docs push you toward loading only the columns you need and filtering before caching, rather than caching the entire raw dataset.

There is also a subtlety about what counts as 'idle'. A browser tab left open with a WebSocket connected is not idle — the session stays alive, the process stays warm, and memory stays allocated. A tab that was closed cleanly releases the session after a timeout, but a tab whose network dropped may linger until the heartbeat detects the dead connection. In practice, a handful of forgotten tabs can keep an app pinned in memory far longer than you expect, and that is exactly the resource the free tier is trying to reclaim. If your app seems to be sleeping 'too aggressively', check whether some client is holding a connection open.

Resource limits also interact with how you handle secrets and configuration. Community Cloud stores secrets in its own dashboard, injected as environment-backed TOML at runtime, so you never ship a `secrets.toml` file in the repo. But because the container is ephemeral, anything you write to disk — a downloaded model, a SQLite file, a temp CSV — disappears on the next restart. Treat the filesystem as scratch space, not storage. If you need persistence, you need an external service: object storage, a managed database, or a hosted cache.

Finally, quotas are not just a deployment detail; they are a design constraint you can feel during development. If your app only works when it has 4 GB of RAM, it will not work on the free tier, and discovering this after you have built it is painful. A useful habit is to keep a 'minimal mode' flag in your config that loads a small sample of the data, so you can verify the app's logic on a constrained environment before you commit to the full data path. The quota becomes a forcing function for thinking about data size from day one.

## 中文

當你部署到 Streamlit Community Cloud，你拿到嘅唔係一部通用虛擬機器，而係一個有固定 CPU 配額、記憶體上限同閒置政策嘅容器。呢啲限制有文件講明，但好易忘記。免費層歷來每個 app 大概得一個 CPU 核心同約 1 GB RAM，而閒置嘅 app 會被休眠，下一個訪客入嚟就會觸發冷啟動。冷啟動會重新執行你嘅模組 import 同 script 頂部嘅程式碼，所以一個沉重嘅 `import pandas` 加大型模型載入，可以令十秒嘅喚醒變成三十秒。明白呢點會直接影響你點設計 app：你唔可以假設自己擁有成部機器。

實際後果係：任何喺 import 時載入嘅嘢，每次冷啟動都要再付一次代價；任何你留喺記憶體嘅嘢，喺 app 清醒期間都計入嗰 1 GB 上限。一個 `@st.cache_data` 函式回傳 300 MB 嘅 DataFrame 並唔係免費——佢住喺 process 入面，計落個上限度。如果兩個使用者同時打你個 app，佢哋共用同一個 process 同同一份記憶體預算，所以為一個使用者設計嘅 cache，喺第二個 session 嚟到時可以靜靜雞令你爆錶。呢個就係點解文件一直叫你只載入需要嘅欄、喺 cache 之前先 filter，而唔係成個原始 dataset 照 cache。

仲有一個微妙位：乜嘢算「閒置」。一個開住、WebSocket 連住嘅瀏覽器 tab 唔算閒置——session 仍然生存、process 仍然暖、記憶體仍然佔住。乾淨關閉嘅 tab 會喺 timeout 之後釋放 session，但網路斷咗嘅 tab 可能要等到 heartbeat 偵測到死連線先會走。實際上，幾個被遺忘嘅 tab 就可以令個 app 喺記憶體度釘住，遠比你預期耐，而嗰樣正正就係免費層想回收嘅資源。如果你覺得個 app「瞓得太積極」，檢查嚇係咪有啲 client 一直揸住條連線。

資源限制亦同你點處理 secrets 同設定有關。Community Cloud 將 secrets 放喺佢自己嘅 dashboard，執行時以環境變數支撐嘅 TOML 注入，所以你永遠唔會將 `secrets.toml` 檔案 ship 入 repo。但因為容器係短暫嘅，你寫落磁碟嘅任何嘢——下載咗嘅模型、SQLite 檔、臨時 CSV——下次重啟就消失。請將檔案系統當成暫存空間，唔係儲存。要持久化就要外部服務：物件儲存、託管資料庫，或者託管 cache。

最後，配額唔止係部署細節，佢係你開發時都感受到嘅設計約束。如果你個 app 要 4 GB RAM 先跑到，佢喺免費層就係跑唔到，而等到你起完先發現就痛苦。一個好習慣係喺 config 度保留一個「最小模式」開關，載入細細份樣本資料，令你可以喺受限環境驗證 app 邏輯，先至決定行完整資料路徑。配額就變成一個由第一日起就逼你思考資料大小嘅力量。

## Key Takeaway

Community Cloud quotas are a design constraint, not just a deployment detail: memory, CPU, and idle policy shape how you load data and what you can cache.

## Related Concepts
- Streamlit's Dependency Footprint: Why Imports Shape Startup and Memory
- The App as a Long-Lived Process: Memory, Leaks, and the Cost of Never Restarting

## Diagram
```mermaid
flowchart TD
    A[Deploy to Community Cloud] --> B[Fixed CPU and 1 GB memory]
    B --> C[App stays warm while sessions live]
    C --> D[Idle app goes to sleep]
    D --> E[Next visitor triggers cold start]
    E --> F[Module imports and top level code rerun]
    F --> G[Heavy imports and model loads slow wake up]
    C --> H[Cached data counts against memory]
    H --> G
```
