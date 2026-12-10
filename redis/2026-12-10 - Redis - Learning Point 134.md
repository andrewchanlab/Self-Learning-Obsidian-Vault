---
title: "2026-12-10 - Redis - Learning Point 134"
tags:
  - learning
  - redis
created: 2026-12-10
---

# Redis Modules: Extending the Server Without Forking It

## English

For most of its history Redis was deliberately small: a fixed set of data types and commands, chosen to be fast and predictable. The Modules API, introduced in Redis 4.0, opened a controlled door for adding new commands and data types written in C, compiled into a shared library, and loaded at startup or at runtime with MODULE LOAD. A module can register new commands, define its own data structures stored under keys, hook into events, and even add new configuration directives. This is how capabilities like full-text search, JSON documents, probabilistic structures, and time-series storage arrived in the Redis ecosystem without the core having to grow every feature itself.

What makes modules interesting is that they run inside the server process, on the same single-threaded event loop as ordinary commands. That means a module command is atomic with respect to everything else, can use the same key space, and can be called from Lua scripts and MULTI/EXEC blocks just like a built-in command. It also means a badly written module can block the entire server — a slow module command is indistinguishable from a slow built-in one from the client's point of view. Modules are trusted code, not a sandbox; loading one is a decision comparable to patching the server binary. That trade-off is exactly why they are powerful and exactly why you should read the source or trust the vendor before deploying one.

In practice, modules change how you model data. Without modules, storing a JSON document means serializing it to a string and rewriting the whole thing on every change, or decomposing it into a hash and losing nested structure. A JSON module lets you address paths inside the document and update a single field atomically. Similarly, a search module can maintain secondary indexes over hashes so you can query by field value instead of scanning with SCAN and filtering in the client. These are the kinds of operations that plain Redis deliberately does not do, and the module boundary is how the project keeps the core simple while letting specialized workloads exist.

Operationally, modules introduce their own compatibility and upgrade story. A module built against one Redis version may or may not load against another, so upgrades require checking the module's release notes alongside Redis's. Module data types persist through RDB and AOF, but the module must implement the callbacks that let it serialize and reload its own data — if it does not, or if it changes its on-disk format between versions, an upgrade can render existing keys unreadable. Managed Redis services often restrict which modules you can load, or only offer a curated set, so the portability of your design depends on where you plan to run it.

A useful way to think about it: the core is the language, modules are libraries. You would not rewrite the standard library every time you need a new algorithm, and you would not load an untrusted library into a process that holds your most latency-sensitive data without scrutiny. If a feature you need is available as a well-maintained module and your deployment target supports it, it can save you an entire secondary system; if not, the plain data structures plus careful key design usually get you surprisingly far. Knowing which side of that line you are on is the real skill.

## 中文

在大部分歷史裡，Redis 刻意保持精簡：一組固定的資料型別與命令，為了快與可預測而挑選。Redis 4.0 引入的 Modules API 開了一扇受控的門，讓你能用 C 撰寫新命令與新資料型別、編譯成共享函式庫，並在啟動時或執行時用 MODULE LOAD 載入。模組可以註冊新命令、定義自己存放在鍵底下的資料結構、掛進事件、甚至新增設定指令。全文搜尋、JSON 文件、機率型結構、時序儲存這些能力，就是這樣進入 Redis 生態系，而不必讓核心自己長出每一個功能。

模組有趣的地方在於，它們跑在伺服器行程內部，跟普通命令在同一個單執行緒事件迴圈上。這意味著模組命令相對於其他一切是原子的、可以使用同一個鍵空間，而且能像內建命令一樣被 Lua 腳本與 MULTI/EXEC 區塊呼叫。這也意味著寫得不好的模組可以卡住整部伺服器——從客戶端的角度來看，慢的模組命令與慢的內建命令無法區分。模組是被信任的程式碼，不是沙箱；載入一個模組，等同於決定要修補伺服器執行檔。這個取捨正是它們強大的原因，也正是你在部署前應該讀原始碼或信任供應商的原因。

在實務上，模組改變了你建模資料的方式。沒有模組時，儲存一份 JSON 文件意味著序列化成字串、每次變更都重寫整份，或者拆成雜湊而失去巢狀結構。JSON 模組讓你直接定址文件內的路徑、原子地更新單一欄位。同樣地，搜尋模組可以在雜湊上維護二級索引，讓你依欄位值查詢，而不是用 SCAN 掃描再在客戶端過濾。這些正是純 Redis 刻意不做的操作，而模組邊界就是這個專案保持核心簡單、同時讓特殊工作負載存在的方式。

在維運上，模組帶來自己的相容性與升級故事。針對某個 Redis 版本編譯的模組，未必能載入另一個版本，所以升級時必須同時查看模組的版本說明與 Redis 的。模組的資料型別會透過 RDB 與 AOF 持久化，但模組必須實作讓它序列化與重新載入自己資料的回呼函式——如果沒有實作，或者它在版本之間改變了磁碟格式，升級就可能讓既有的鍵變得無法讀取。託管的 Redis 服務常常限制你能載入哪些模組，或只提供精選的一組，所以你設計的可攜性取決於你打算在哪裡執行它。

一個有用的思考方式：核心是語言，模組是函式庫。你不會每次需要新演算法就重寫標準函式庫，也不會未經審視就把不受信任的函式庫載入一個握有你最延遲敏感資料的行程。如果你需要的功能有維護良好的模組、而且你的部署目標支援它，它可以替你省掉一整套次要系統；如果沒有，普通的資料結構加上仔細的鍵設計，通常能帶你走得比想像中遠。知道自己站在這條線的哪一側，才是真正的本事。

## Key Takeaway

Modules extend Redis with new commands and data types inside the server process, which makes them atomic and fast but also trusted code that can block the event loop.

## Related Concepts
- Modules API
- Server-side extensions

## Diagram
```mermaid
flowchart TD
    A[Redis Core Server] --> B[Modules API]
    B --> C[Shared Library in C]
    C --> D[MODULE LOAD]
    D --> E[New Commands and Data Types]
    E --> F[Same Single Threaded Event Loop]
    F --> G[Atomic with Keyspace Lua and MULTI]
    F --> H[Trusted Code Can Block Server]
```
