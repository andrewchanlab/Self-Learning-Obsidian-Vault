---
title: "2026-12-03 - Redis - Learning Point 112"
tags:
  - learning
  - redis
created: 2026-12-03
---

# Where the Time Goes: Latency Budgets from Client to Redis and Back

## English

People often say Redis is fast because it is in memory, but the memory is only one line item in a budget. When your application issues a command, the wall-clock time it waits is roughly the sum of: time queued in the client library, TCP send, network transit to the server, time waiting in the server's socket queue behind other clients, actual command execution, network transit back, and time queued in the client's event loop before your callback runs. Redis's execution step is often the smallest of these. A GET on a small key might take a couple of microseconds of CPU; the round trip across a datacenter might take half a millisecond. The ratio is roughly a hundred to one.

This is why pipelining and batching change the shape of a workload far more than micro-optimising command choice. If you send one command and wait for the reply before sending the next, your throughput is bounded by round-trip time divided by the number of commands in flight — usually one. If you send a hundred commands before reading any replies, you amortise the round trip across all of them. The server does not get faster; you simply stop paying the network tax a hundred times.

The server side has its own queue. Redis's event loop reads from many client sockets and executes commands one at a time. If one client sends a slow command — a KEYS over a million keys, a big SINTERSTORE, a Lua script that loops — every other client waits behind it. This is the head-of-line blocking that makes slow commands a shared problem rather than a private one. The slowlog, configured with slowlog-log-slower-than in microseconds, records commands that exceed a threshold so you can find the offenders rather than guess.

Client-side buffering is the third invisible cost. A client library that parses replies lazily, or that copies every reply into a new object, adds time after the bytes arrive. A client that blocks a thread per connection (rather than using an event loop) pays context-switch costs under load. Connection pools help here: reusing a warm TCP connection avoids the handshake and TLS negotiation that would otherwise dominate a short-lived request.

A practical budgeting exercise: measure the round trip from your application host to Redis with a simple PING in a loop, and compare it to the time INFO reports for commandstats. If the round trip dwarfs the execution time, your optimisation effort belongs in batching, connection reuse, and physical proximity — not in rewriting the command. If execution time is comparable to the round trip, you have a genuinely expensive command and should look at its Big-O cost and the shape of the data it touches.

## 中文

人們常說 Redis 快是因為它在記憶體中，但記憶體只是整個預算中的一個項目。當你的應用程式發出一個命令，它實際等待的牆鐘時間大致是以下各項之和：在客戶端程式庫中排隊的時間、TCP 發送、網絡傳輸到伺服器、在伺服器 socket 佇列中排在其他客戶端之後等待的時間、實際命令執行、回程網絡傳輸，以及在客戶端事件迴圈中排隊直到你的回呼執行為止。Redis 的執行步驟往往是其中最小的一項。對一個小鍵執行 GET 可能只花幾微秒 CPU；橫跨一個資料中心的來回通訊則可能花半毫秒。比例大約是一百比一。

這就是為何管線化（pipelining）與批次處理對工作負載形態的改變，遠大於微觀優化命令選擇。若你送出一條命令、等回覆後才送下一條，你的吞吐量就受制於來回時間除以在途命令數——通常是一。若你在讀取任何回覆前先送出上百條命令，你就把一次來回分攤到全部命令上。伺服器並沒有變快；你只是不再付上百次網絡稅。

伺服器端有自己的佇列。Redis 的事件迴圈從眾多客戶端 socket 讀取，並一次執行一條命令。若某個客戶端送出一條慢命令——對百萬個鍵執行 KEYS、大型 SINTERSTORE、或一個會迴圈的 Lua 腳本——其他所有客戶端都要排在它後面等待。這就是隊頭阻塞（head-of-line blocking），令慢命令成為共享問題而非私人問題。以微秒為單位設定 slowlog-log-slower-than 的慢查詢日誌（slowlog），會記錄超過門檻的命令，讓你找出元兇而非靠猜。

客戶端緩衝是第三項隱形成本。一個延遲解析回覆、或把每個回覆複製成新物件的客戶端程式庫，會在位元組到達之後增加時間。一個每連線阻塞一條執行緒（而非使用事件迴圈）的客戶端，在高負載下要付上下文切換的代價。連線池在此有幫助：重用已預熱的 TCP 連線，可避免握手與 TLS 協商主導一個短暫請求的時間。

一個實用的預算練習：從你的應用主機用簡單的 PING 迴圈量度到 Redis 的來回時間，再與 INFO 的 commandstats 所報告的執行時間比較。若來回時間遠大於執行時間，你的優化工夫應放在批次、連線重用與物理鄰近性上——而不是重寫命令。若執行時間與來回時間相若，你就有真正昂貴的命令，應檢視其 Big-O 成本與它所觸及的數據形態。

## Key Takeaway

Redis's in-memory speed only matters if the round trip is not the bottleneck, so measure the network leg before optimising the command.

## Related Concepts
- Pipelining
- Head-of-Line Blocking

## Diagram
```mermaid
flowchart TD
    A[Client library queue] --> B[TCP send]
    B --> C[Network transit to server]
    C --> D[Server socket queue]
    D --> E[Command execution]
    E --> F[Network transit back]
    F --> G[Client event loop queue]
    G --> H[Callback runs]
```
