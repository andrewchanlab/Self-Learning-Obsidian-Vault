---
title: "2026-12-02 - Flask - Learning Point 114"
tags:
  - learning
  - flask
created: 2026-12-02
---

# Flask Behind a Load Balancer: Sticky Sessions, Shared State, and the Multi-Worker Trap

## English

A single Flask process is easy to reason about: one Python interpreter, one memory space, one set of module-level variables. The moment you run Gunicorn with four workers behind a load balancer, that mental model breaks. Each worker is a separate operating-system process with its own memory. A module-level dict you use as a cache is now four dicts that disagree. A global counter is four counters. A background thread started at import time runs four times. The code did not change; the deployment topology did.

The first casualty is in-process state. In-memory caches, rate-limit counters, and session stores all become per-worker. A user hitting the same endpoint twice may land on different workers and see different answers. The classic fix is to move that state out of the process: Redis or Memcached for caches and counters, a real session backend, or a database. Flask's default session is a signed cookie stored client-side, so it survives across workers precisely because it does not live in process memory — a design choice that pays off at scale, at the cost of size limits and the fact that revocation requires rotating the secret key.

The second casualty is anything that assumes one process. APScheduler started with a background scheduler will fire every job once per worker unless you configure a shared job store and a lock. File-based locks, temp files, and local SQLite databases become contention points or corruption risks. Logging to a local file gives you four interleaved files; logging to stdout and letting the container runtime collect it is usually the right answer. The general rule: if it lives in memory or on the local disk, it does not exist once you have more than one worker.

The third casualty is connection pools. Each worker opens its own pool to the database. If your pool size is ten and you run eight workers, you have up to eighty connections, which may exceed the database's max_connections. Size the pool per worker, not per app: pool_size times worker count should fit comfortably under the database limit. SQLAlchemy pools also need care with forked workers — a connection inherited across fork can be corrupted, so engines are usually created after the fork, which is exactly what an application factory pattern gives you.

Sticky sessions are the tempting shortcut and usually the wrong one. If your load balancer pins each user to one worker, in-memory state appears to work — until a worker restarts, a deploy rolls, or the balancer rebalances, and half your users lose their sessions. Sticky sessions are a bandage that hides the underlying assumption; the durable fix is to make the app stateless and push state to a shared store. Design as if any request can hit any worker, because eventually it will.

## 中文

單一 Flask 程序很容易理解：一個 Python 直譯器、一塊記憶體空間、一組模組層級變數。當你在負載平衡器後面用 Gunicorn 跑四個 worker，這個心智模型就崩了。每個 worker 都是獨立的作業系統程序，有自己的記憶體。你拿來當快取的模組層級 dict 現在是四個彼此不一致的 dict。全域計數器是四個計數器。在 import 時啟動的背景執行緒會跑四次。程式碼沒變，變的是部署拓樸。

第一個犧牲者是行程內狀態。記憶體快取、限流計數器、工作階段儲存全都變成每個 worker 各一份。同一個使用者兩次打到同一個端點，可能落到不同 worker，看到不同答案。經典解法是把狀態移出行程：用 Redis 或 Memcached 存快取與計數器、用真正的工作階段後端，或直接用資料庫。Flask 預設的工作階段是存在用戶端的簽章 Cookie，它能跨 worker 存活，正是因為它不存在行程記憶體裡——這個設計在規模化時得到回報，代價是大小限制，以及要撤銷就得輪替密鑰。

第二個犧牲者是任何假設只有一個程序的東西。用背景排程器啟動的 APScheduler，除非你設定共享的工作儲存與鎖，否則每個 worker 都會各觸發一次每個工作。檔案鎖、暫存檔、本機 SQLite 資料庫會變成競爭點或損壞風險。記錄到本機檔案會得到四份交錯的檔案；記錄到 stdout 讓容器執行環境去收集，通常是正確答案。通則：只要它住在記憶體或本機磁碟，一旦超過一個 worker，它就等於不存在。

第三個犧牲者是連線池。每個 worker 各自開自己的資料庫連線池。若你的池大小是十、跑八個 worker，你就可能有八十條連線，可能超過資料庫的 max_connections。要按 worker 而非按應用來計算池大小：pool_size 乘上 worker 數應該穩穩落在資料庫上限之下。SQLAlchemy 的連線池在 fork 出來的 worker 上也要小心——跨 fork 繼承的連線可能損壞，所以引擎通常要在 fork 之後才建立，而這正是應用工廠模式給你的東西。

黏性工作階段（sticky session）是誘人的捷徑，而且通常是錯的。若負載平衡器把每個使用者釘在同一個 worker 上，記憶體狀態看起來能用——直到某個 worker 重啟、部署滾動更新、或平衡器重新分配，然後一半使用者的工作階段就消失了。黏性工作階段是遮住底層假設的繃帶；耐久的解法是讓應用無狀態，把狀態推到共享儲存。就當作任何請求都可能打到任何 worker 來設計，因為終究會如此。

## Key Takeaway

Once you run more than one worker, any state kept in memory or on local disk is per-worker and therefore unreliable — move caches, counters, sessions, and scheduled jobs to shared infrastructure.

## Related Concepts
- Threads, Processes, and the GIL: Concurrency Reality for Flask Apps
- Configuration, Secrets, and Production Deployment with Gunicorn and Nginx

## Diagram
```mermaid
flowchart TD
    A[Client Request] --> B[Load Balancer]
    B --> C[Worker One]
    B --> D[Worker Two]
    C --> E[Local Memory State]
    D --> F[Local Memory State]
    E --> G[State Disagrees]
    F --> G
    G --> H[Move State To Shared Store]
```
