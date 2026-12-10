---
title: "2026-12-10 - Flask - Learning Point 138"
tags:
  - learning
  - flask
created: 2026-12-10
---

# Making Flask Apps Play Nicely With Multiple Workers: Shared State and the Single-Process Assumption

## English

When you run flask run, you get a single process with a single Python interpreter, and any module-level dict, list, or set you create is effectively global to the entire application. That is the mental model most tutorials teach, and it works fine on your laptop. In production you typically run something like Gunicorn with several worker processes (the common rule of thumb is 2×CPU cores + 1, though the right number depends on whether your work is I/O-bound or CPU-bound). Each worker is a separate OS process with its own memory, so a dict defined at import time is copied into each worker and then diverges. Writing to it in one worker is invisible to the others.

This breaks a surprising number of patterns. A counter like request_counts = {} that you increment in a before_request hook will show wildly different numbers depending on which worker answers the request — and those numbers reset whenever a worker is recycled. A cache stored in a module-level dict is not shared, so a user who hits worker A caches a value that worker B knows nothing about. A 'currently logged-in users' set is similarly per-worker. These are not Flask bugs; they are the natural consequence of process isolation, and they bite hardest in code that was written and tested with a single process.

In-process alternatives exist but have limits. A threading.Lock protects a data structure within one process but does nothing across processes. A file-based lock or an OS-level semaphore can coordinate across processes on the same host, but breaks across machines. For anything that must be consistent across workers and hosts, you need external state: Redis, Memcached, a database, or a message queue. Flask's own session is a signed cookie precisely so that no server-side shared store is required — the state lives in the client, and every worker can verify it independently.

Background work has the same problem. A thread spawned inside a request lives in one worker, dies with it, and is invisible to the others. If you need durable background jobs, use a real queue (Celery, RQ, Dramatiq) backed by a broker, not a threading.Thread. Similarly, scheduled tasks belong in a separate scheduler process, not in an after_request hook that runs once per request on an arbitrary worker.

Two practical habits help. First, treat module-level mutable state as a code smell in anything that will run with more than one worker — if you see a global dict that accumulates data, ask where the shared version lives. Second, test under the same topology as production: run Gunicorn with two or three workers locally and watch whether your app still behaves correctly. Many of these bugs are invisible under flask run and obvious under a multi-worker setup.

## 中文

當你執行 flask run，你得到的是單一進程、單一 Python 直譯器，任何你建立的模組層級 dict、list 或 set 實際上都是整個應用程式的全域物件。這是多數教學所傳授的心智模型，在你的筆記型電腦上運作良好。在生產環境，你通常會用 Gunicorn 之類的工具跑好幾個 worker 進程（常見的經驗法則是 CPU 核心數 × 2 + 1，但正確數字取決於你的工作是 I/O 密集還是 CPU 密集）。每個 worker 都是獨立的作業系統進程，擁有自己的記憶體，所以一個在 import 時定義的 dict 會被複製到每個 worker 中，然後各自分歧。在其中一個 worker 寫入，其他 worker 完全看不到。

這會破壞多得令人意外的模式。像 request_counts = {} 這種在 before_request 鉤子中遞增的計數器，會因為哪個 worker 回應請求而顯示截然不同的數字——而且每當 worker 被回收，這些數字就會歸零。存在模組層級 dict 的快取並不共享，所以命中 worker A 的使用者快取了一個 worker B 完全不知道的值。「目前登入使用者」的集合同樣是每個 worker 各自一份。這些不是 Flask 的 bug；它們是進程隔離的自然結果，而且在以單一進程撰寫與測試的程式碼中傷害最大。

進程內的替代方案存在但有極限。threading.Lock 保護單一進程內的資料結構，但跨進程毫無作用。以檔案為基礎的鎖或作業系統層級的號誌可以在同一主機上跨進程協調，但跨機器就失效了。對於任何必須跨 worker、跨主機一致的東西，你需要外部狀態：Redis、Memcached、資料庫或訊息佇列。Flask 自己的 session 正是以簽章 cookie 的形式存在，就是為了不需要伺服器端的共享儲存——狀態存在用戶端，每個 worker 都能獨立驗證。

背景工作有同樣的問題。在請求內啟動的執行緒活在單一 worker 中，隨它而死，其他 worker 看不到。若你需要耐久的背景任務，請用由 broker 支撐的真正佇列（Celery、RQ、Dramatiq），而不是 threading.Thread。同樣地，排程任務應該放在獨立的排程器進程中，而不是放在 after_request 鉤子裡——那個鉤子會在任意 worker 上每個請求執行一次。

兩個實用習慣有幫助。第一，把模組層級的可變狀態視為程式碼異味，只要它將以多個 worker 執行——如果你看到會累積資料的全域 dict，請問共享版本在哪裡。第二，在與生產相同的拓撲下測試：在本機用兩、三個 worker 跑 Gunicorn，觀察應用程式是否仍行為正確。許多這類 bug 在 flask run 下隱形，在多 worker 設定下卻顯而易見。

## Key Takeaway

Module-level mutable state only works because flask run is one process — under multiple workers, anything shared must live in Redis, a database, or another external store.

## Related Concepts
- Process isolation
- External shared state

## Diagram
```mermaid
flowchart TD
    A[Flask app code] --> B[Module level dict]
    A --> C[Module level set]
    A --> D[Module level list]
    B --> E[Gunicorn worker 1 memory]
    B --> F[Gunicorn worker 2 memory]
    C --> F
    D --> E
    E --> G[State diverges]
    F --> G
```
