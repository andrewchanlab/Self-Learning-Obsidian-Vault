---
title: "2026-12-12 - Flask - Learning Point 143"
tags:
  - learning
  - flask
created: 2026-12-12
---

# Background Jobs Without a Broker: Threads, Processes, and the Illusion of Async

## English

A Flask request is supposed to be short. The moment a view calls a slow third-party API or renders a 40-page PDF, the client waits, the worker is pinned, and your latency budget evaporates. The naive fix is to spawn a thread with `threading.Thread(target=do_work).start()` and return 202 Accepted immediately. This sometimes works for tiny fire-and-forget tasks, but it is a trap disguised as a solution: the thread lives inside the worker process, so if Gunicorn recycles that worker (its default `--max-requests` behaviour or a timeout), your job dies silently mid-flight with no record that it ever existed. Threads also share the interpreter's GIL, so CPU-heavy work does not actually run in parallel — it just steals time slices from request handling.

The next step up is `multiprocessing` or `concurrent.futures.ProcessPoolExecutor`. Now CPU-bound work uses real cores, but you inherit a new class of problems: processes cannot share your SQLAlchemy session or your in-memory cache, arguments must be picklable, and on some platforms the worker re-imports your module, which can accidentally re-run application factory code. Forked children also inherit open database connections, and if both parent and child use the same socket you get protocol corruption that looks like a random `OperationalError` under load.

The honest answer for anything that must survive a deploy is an external queue — Celery, RQ, Dramatiq, arq — where the web process only enqueues a message and a separate pool of workers consumes it. This decouples failure domains: your web workers can be killed and restarted freely while jobs continue. The cost is operational: you now need a broker (Redis or RabbitMQ), a worker supervisor, and a way to observe job state. That is real complexity, and it is why small projects legitimately start with threads and graduate later.

A useful mental model: a Flask worker is a short-lived, stateless, disposable unit. Anything you start inside it is also disposable unless it is written down somewhere durable. If the job matters, the enqueue must be durable too — ideally in the same database transaction as the state change that triggered it, so you never enqueue a job for a row that rolled back, and never commit a row whose job was never enqueued. That pattern is called the transactional outbox, and it is the difference between 'usually works' and 'correct'.

## 中文

一個 Flask 請求本應是短的。當 view 一呼叫慢速第三方 API，或者要渲染四十頁 PDF，客戶端就在等，worker 就被佔死，你嘅延遲預算即刻蒸發。最天真嘅做法係開一條 thread：`threading.Thread(target=do_work).start()`，然後即刻回 202 Accepted。對於極細嘅 fire-and-forget 任務，呢招有時得，但佢係一個扮成解決方案嘅陷阱：條 thread 住喺 worker process 入面，一旦 Gunicorn 回收嗰個 worker（預設嘅 `--max-requests` 行為或者 timeout），你嘅工作就會無聲無息咁死喺半路，完全冇紀錄話佢存在過。而且 thread 共享解譯器嘅 GIL，所以 CPU 密集嘅工作根本冇真正並行，只係喺請求處理嗰度搶時間片。

再上一級係 `multiprocessing` 或者 `concurrent.futures.ProcessPoolExecutor`。咁樣 CPU 密集嘅工作就用到真核心，但你會繼承一堆新問題：process 之間唔可以共享你嘅 SQLAlchemy session 或者記憶體 cache，引數必須可以 pickle，而且喺某啲平臺上 worker 會重新 import 你嘅模組，可能唔覺意再跑一次 application factory 嘅程式碼。fork 出嚟嘅子 process 亦會繼承開啟咗嘅資料庫連線，如果父與子都用同一個 socket，就會出現協議損壞，喺高負載下睇落好似隨機嘅 `OperationalError`。

對於任何要捱得過一次 deploy 嘅工作，老實嘅答案係外部 queue——Celery、RQ、Dramatiq、arq——web process 只負責入一條訊息，另一班獨立 worker 去消費。咁樣就將故障域分開：你嘅 web worker 可以隨便殺、隨便重啟，工作照樣繼續。代價係運維：你而家需要一個 broker（Redis 或 RabbitMQ）、一個 worker supervisor，仲要有辦法觀察工作狀態。呢個係真實嘅複雜度，亦係點解細專案用 thread 起步係合理，之後先升級。

一個好用嘅心智模型：Flask worker 係一個短命、無狀態、用完即棄嘅單位。你喺佢入面開嘅任何嘢，除非寫咗喺某個持久嘅地方，否則都係用完即棄。如果件工作要緊，入隊本身都要持久——最好同觸發佢嘅狀態變更擺喺同一個資料庫交易入面，咁你就唔會為一行 rollback 咗嘅紀錄入隊，亦唔會 commit 咗一行但佢嘅工作從來冇入過隊。呢個模式叫 transactional outbox，就係「通常得」同「正確」之間嘅分別。

## Key Takeaway

In-process threads and processes are convenient but disposable; anything that must survive a deploy belongs in an external queue, ideally enqueued in the same transaction as the state change.

## Related Concepts
- Transactional outbox pattern
- GIL and worker recycling

## Diagram
```mermaid
flowchart TD
    A[Flask Request] --> B[Slow Work in View]
    B --> C{Offload Strategy}
    C --> D[Spawn Thread]
    C --> E[Process Pool]
    C --> F[External Queue]
    D --> G[Worker Recycle Kills Job]
    E --> H[Pickling and Connection Issues]
    F --> I[Broker and Worker Pool]
```
