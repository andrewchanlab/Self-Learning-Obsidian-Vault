---
title: "2026-12-11 - Redis - Learning Point 135"
tags:
  - learning
  - redis
created: 2026-12-11
---

# The Empty Redis Server: What Actually Happens on Startup

## English

When you launch a fresh redis-server with no configuration file, it does not start empty in the sense of having no state. It builds an internal world before it ever accepts a connection: it allocates the event loop, opens a listening socket (port 6379 by default), creates the shared objects it will reuse, and initialises sixteen logical databases numbered 0 through 15. Each of those databases is a dictionary (a hash table) mapping string keys to values, plus a second dictionary mapping keys to expiry timestamps. Understanding this layout explains a lot of behaviour you will meet later, such as why DBSIZE is per-database and why FLUSHALL and FLUSHDB are different commands.

The server also creates a set of shared integer objects at startup — small integers from 0 to 9999 are pre-built and reused as values whenever a command would produce one. That is why storing the value 42 in a thousand keys does not cost a thousand separate integer allocations; the keys still cost memory, but the value objects are shared. This is a small example of a broader theme: Redis is not just a hash map, it is a hash map with a carefully tuned memory allocator and object model layered on top.

Startup also decides the persistence posture. If no RDB file exists and no append-only file is configured, the server starts with an empty dataset and logs that it is ready to accept connections. If an RDB file does exist, the server loads it synchronously before it starts serving; while loading, clients that connect will be refused or queued depending on how the socket is set up, and the log will show the number of keys loaded and the time taken. A large RDB file can therefore turn a restart into a multi-second outage, which is why startup time is a real operational variable, not just a curiosity.

Configuration itself comes from three layers: a compiled-in default, an optional redis.conf file passed on the command line, and CONFIG SET commands issued at runtime. Some parameters can be changed live (maxmemory, most timeout settings), and some cannot (the port, the number of databases, the append-only file's base configuration), because they are baked into structures created at startup. Knowing which is which prevents the classic mistake of trying to CONFIG SET a parameter that silently has no effect until the next restart.

Finally, the server enters its main loop and begins polling the listening socket and any connected clients. From that moment on, every command runs on a single thread, in arrival order, and the illusion of an empty, waiting server is complete. The mental model to carry forward is that a Redis instance is a small operating system: it has a boot sequence, a fixed set of resources it allocates once, a configuration it reads before it can serve, and a main loop it never leaves until shutdown.

## 中文

當你啟動一個全新、沒有任何配置檔的 redis-server 時，它並不是「空無一物」地開始。它在接受任何連線之前就已經建立了一個內部世界：配置事件迴圈、開啟監聽 socket（預設 port 6379）、建立日後會重複使用的共享物件，並初始化十六個編號由 0 到 15 的邏輯資料庫。每個資料庫本質上是一個字典（雜湊表），把字串鍵對應到值；另外還有一個字典，把鍵對應到到期時間戳。理解這個佈局，就能解釋你日後遇到的許多行為，例如為何 DBSIZE 是針對單一資料庫，以及為何 FLUSHALL 與 FLUSHDB 是兩個不同的指令。

伺服器在啟動時亦會建立一組共享整數物件——由 0 到 9999 的小整數會預先建立，並在指令產生這類值時重複使用。這就是為何把數值 42 存入一千個鍵，並不會造成一千個獨立的整數配置；鍵本身仍然佔用記憶體，但值物件是共享的。這是個小例子，說明一個更大的主題：Redis 不只是一張雜湊表，它是在雜湊表之上，疊加了一套精心調校的記憶體配置器與物件模型。

啟動過程亦決定了持久化的姿態。如果沒有 RDB 檔存在，也沒有配置 append-only file，伺服器會以空資料集啟動，並在日誌中表示已準備好接受連線。如果有 RDB 檔存在，伺服器會在開始服務之前同步載入它；載入期間連線的客戶端會視 socket 設定而被拒絕或排隊，日誌會顯示載入了多少鍵以及花了多少時間。因此，一個大型 RDB 檔可以把一次重啟變成數秒的中斷——這就是為何啟動時間是真正的營運變數，而非單純的趣聞。

配置本身來自三層：編譯進去的預設值、可選的命令列 redis.conf 檔，以及執行時發出的 CONFIG SET 指令。有些參數可以即時更改（maxmemory、大部分逾時設定），有些則不可以（port、資料庫數量、append-only file 的基礎配置），因為它們已寫入啟動時建立的結構之中。知道哪些可以、哪些不可以，就能避免一個典型錯誤：嘗試 CONFIG SET 一個其實要等到下次重啟才生效的參數。

最後，伺服器進入主迴圈，開始輪詢監聽 socket 與任何已連線的客戶端。由那一刻起，每條指令都在單一執行緒上、按到達順序執行，而「空閒等待的伺服器」這個錯覺就完成了。要帶走的思維模型是：一個 Redis 實例就像一個小型作業系統——它有開機程序、一組只配置一次的固定資源、一份在服務之前必須讀取的配置，以及一個直到關機才離開的主迴圈。

## Key Takeaway

A fresh Redis instance is not an empty box but a small operating system with a boot sequence, preallocated resources, and a configuration read before the first client ever connects.

## Related Concepts
- Logical databases and the keyspace dictionary
- Startup, RDB loading, and restart downtime

## Diagram
```mermaid
flowchart TD
    A[redis server launch] --> B[allocate event loop]
    B --> C[open listening socket 6379]
    C --> D[create shared integer objects]
    D --> E[create sixteen databases]
    E --> F{database layout}
    F --> G[key dictionary]
    F --> H[expiry dictionary]
    F --> I[persistence check]
    I --> J[load RDB before serving]
```
