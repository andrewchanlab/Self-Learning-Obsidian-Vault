---
title: "2026-11-27 - NestJS - Learning Point 102"
tags:
  - learning
  - nestjs
created: 2026-11-27
---

# Task Queues vs In-Process Cron: When Work Must Survive a Restart

## English

NestJS offers two superficially similar tools that solve very different problems. The @nestjs/schedule package runs code on a timer inside your application process: a cron expression fires, a method runs, and you get the convenience of decorators like @Cron, @Interval and @Timeout. BullMQ, wrapped by @nestjs/bullmq, puts jobs onto a queue that lives in Redis, and workers pull jobs off that queue. The difference is not about syntax; it is about durability, scaling and failure semantics. A cron job that fires at 3am while your single Node process is restarting simply does not run. A job pushed onto a Redis-backed queue survives the restart because Redis holds it until a worker acknowledges completion.

Think of @nestjs/schedule as an alarm clock in your bedroom and BullMQ as a to-do list pinned to a shared noticeboard. The alarm clock rings only if you are home. The noticeboard keeps the task until someone with the right skills picks it up, and if that person falls ill, the task goes back on the board. This is why scheduled work that must not be missed — sending invoices, reconciling payments, generating nightly reports — belongs on a queue, not on a timer. Conversely, lightweight housekeeping like clearing an in-memory cache every minute or emitting a heartbeat can live happily on @Cron, because missing one tick is harmless.

BullMQ gives you retries with backoff, delayed jobs, priorities, rate limiting and repeatable jobs. Retries are the biggest win: a job that fails because a downstream API is temporarily down can be retried with exponential backoff instead of being lost. You also get visibility — you can inspect waiting, active, completed and failed queues separately. This is the difference between 'the nightly job probably ran' and 'I can prove the nightly job ran and here is the record'. For anything that touches money, customer communication or regulatory reporting, that visibility is not optional.

Scaling is the other axis. A cron job inside a Node process runs once per process. If you scale to four replicas behind a load balancer, your @Cron method now fires four times per schedule, which is almost never what you want. Workarounds exist — a distributed lock via Redis, a leader-election pattern, or gating on an environment variable — but they are all reinventing what a queue gives you for free. BullMQ workers are naturally distributed: you can run many worker processes, each pulling jobs, and BullMQ guarantees each job is delivered to exactly one worker. The queue is the coordination point, not the application process.

The trade-off is operational complexity. A queue needs Redis, monitoring, a dashboard, and a story for poison messages (jobs that always fail). A cron job needs nothing beyond the framework. The honest decision rule is: if the work is idempotent, unimportant if occasionally missed, and cheap, use @nestjs/schedule. If the work must happen exactly once per trigger, must survive restarts, or must scale horizontally, use BullMQ. Mixing both is fine — many production apps use @Cron to enqueue a BullMQ job, getting the scheduling convenience of one and the durability of the other.

## 中文

NestJS 提供兩件表面相似、但解決非常不同問題嘅工具。@nestjs/schedule 套件喺你嘅應用程式 process 內部按計時器執行程式碼：cron 表示式一到，方法就執行，你用 @Cron、@Interval 同 @Timeout 呢類裝飾器就得，好方便。BullMQ 就由 @nestjs/bullmq 包裝，將 job 放上一條住喺 Redis 嘅佇列，再由 worker 由佇列度攞 job 出嚟做。分別唔係語法，而係永續性、擴充套件性同失敗語意。一個凌晨三點觸發嘅 cron job，如果你嗰個單一 Node process 啱啱重啟緊，就根本唔會執行。放上 Redis 佇列嘅 job 就捱得過重啟，因為 Redis 會一直揸住佢，直到有 worker 確認完成為止。

可以咁樣諗：@nestjs/schedule 好似你睡房入面嘅鬧鐘，BullMQ 就好似釘喺共用告示板上面嘅待辦清單。鬧鐘只會喺你屋企嘅時候響。告示板就會一直保留嗰項任務，直到有啱技能嘅人接手；如果嗰個人病咗，任務就會返番告示板。呢個就係點解唔可以漏嘅定時工作——寄發票、對賬、出夜間報告——應該放上佇列，而唔係靠計時器。反過來講，好似每分鐘清一次記憶體快取、或者發心跳呢類輕量家務，放喺 @Cron 度完全無問題，因為漏咗一次都無傷大雅。

BullMQ 俾你重試同退避（backoff）、延遲 job、優先順序、速率限制同可重複 job。重試係最大嘅好處：一個 job 因為下游 API 暫時死咗而失敗，可以用指數退避重試，而唔係就咁唔見咗。你亦都有可視性——可以分別檢查 waiting、active、completed 同 failed 佇列。呢個就係「夜間工作應該跑咗」同「我可以證明夜間工作跑咗，而且有紀錄」之間嘅分別。凡係涉及金錢、客戶通訊或者監管報告嘅工作，呢種可視性都唔係可有可無。

擴充套件性係另一條軸。Node process 內部嘅 cron job 每個 process 只會跑一次。如果你喺負載平衡器後面擴充套件到四個 replica，你嘅 @Cron 方法就會每個排程觸發四次，而咁樣幾乎永遠都唔係你想要嘅。有變通方法——用 Redis 做分散式鎖、leader election 模式，或者用環境變數做開關——但呢啲全部都係重新發明佇列已經免費俾你嘅嘢。BullMQ worker 天生就係分散式：你可以跑好多個 worker process，每個都去攞 job，而 BullMQ 保證每個 job 只會派去一個 worker。協調點係佇列，唔係應用程式 process。

代價係營運複雜度。佇列需要 Redis、監控、dashboard，同埋一套處理毒訊息（永遠失敗嘅 job）嘅方案。cron job 就除咗框架之外乜都唔需要。誠實嘅決策規則係：如果工作係冪等、偶爾漏咗都無所謂、而且成本低，就用 @nestjs/schedule。如果工作必須每次觸發都只做一次、必須捱得過重啟、或者必須水平擴充套件，就用 BullMQ。兩者混合用完全無問題——好多生產環境應用都用 @Cron 去將一個 BullMQ job 放入佇列，攞到前者嘅排程方便同後者嘅永續性。

## Key Takeaway

Use @nestjs/schedule for idempotent, missable housekeeping inside one process, and BullMQ for work that must survive restarts, run exactly once per trigger, or scale across many workers — or combine them by having @Cron enqueue a BullMQ job.

## Related Concepts
- BullMQ and @nestjs/bullmq
- @nestjs/schedule

## Diagram
```mermaid
flowchart TD
    A[Task arrives] --> B{Work must survive restart}
    B -->|Yes| C[Push job to Redis queue]
    C --> D[Worker pulls job]
    D --> E{Job succeeds}
    E -->|No| F[Retry with backoff]
    F --> D
    E -->|Yes| G[Acknowledge and complete]
    B -->|No| H[Run on in process cron]
```
