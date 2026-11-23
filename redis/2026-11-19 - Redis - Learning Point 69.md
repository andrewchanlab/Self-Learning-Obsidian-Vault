---
title: "2026-11-19 - Redis - Learning Point 69"
tags:
  - learning
  - redis
created: 2026-11-19
---

# Debugging with CLIENT LIST and CLIENT NO-EVICT: Seeing Who Is Connected

## English

When a Redis server starts behaving strangely — latency spikes, memory climbing, connections refused — the first question is often 'who is actually connected right now?' The CLIENT LIST command answers this by returning one line per connected client, with fields such as id, addr (the peer IP and port), name, age (seconds since connection), idle (seconds since last command), db (selected database number), and cmd (the last command that client ran). Because each line includes the last command, CLIENT LIST is often the fastest way to spot a client stuck in a loop issuing KEYS * or a runaway SCAN. You can filter the output: CLIENT LIST TYPE normal, CLIENT LIST TYPE pubsub, or CLIENT LIST ID <id> narrows the report, which matters on servers with thousands of connections.

The 'name' field is empty unless the client sets it. Well-behaved applications call CLIENT SETNAME my-service-worker-3 at startup, so that CLIENT LIST and CLIENT INFO become readable — you can see at a glance which service owns which connection. Note that CLIENT KILL has no name filter: its filters are ID, TYPE, USER, ADDR, LADDR, SKIPME and MAXAGE, so to kill a named connection you look up its ID in CLIENT LIST first and then kill by ID. A common operational pattern is to name connections by role and instance, then use CLIENT KILL TYPE pubsub or CLIENT KILL ID <id> to disconnect a misbehaving client without restarting the server. Note that CLIENT KILL closes the TCP connection; the client library will typically reconnect, so this is a blunt but effective instrument for breaking a pathological loop.

A subtler tool is CLIENT NO-EVICT. Normally, when maxmemory is reached and an eviction policy is set, Redis may evict keys to free memory. Some connections are special — for example a client that must never be disconnected under memory pressure, such as a lock-holding worker. CLIENT NO-EVICT ON sets the client eviction mode for the current connection, exempting that connection from client eviction, the mechanism governed by maxmemory-clients that can disconnect clients under memory pressure. It does not exempt the connection's keys from key eviction under maxmemory-policy, and it does not turn writes into OOM errors; replicas are already excluded from client eviction. It is a useful safety belt for the connection itself, but it protects the connection, not the data in it.

Another pair worth knowing: CLIENT PAUSE and CLIENT UNPAUSE. CLIENT PAUSE <milliseconds> [WRITE|ALL] tells the server to stop processing commands from clients for a window. This is used during failover or during a controlled topology change, to let replicas catch up before writes resume. It is not a general-purpose throttle; it is a surgical pause. Similarly, CLIENT KILL is often paired with CLIENT LIST to identify and remove a single bad actor.

Finally, remember that CLIENT LIST itself has a cost: it walks the client list and formats strings. On a server with tens of thousands of connections, running it in a tight loop is itself a source of latency. Use it deliberately, filter aggressively, and prefer CLIENT LIST TYPE or CLIENT LIST ID over the full dump when you can. The mental model is that Redis exposes its own connection table as a queryable data structure — a rare and useful property among data stores.

## 中文

當 Redis 伺服器開始出現異常——延遲飆升、記憶體攀升、連線被拒——第一個問題往往是「現在究竟是誰連著？」CLIENT LIST 指令正是答案：它為每個已連線的客戶端回傳一行，欄位包括 id、addr（對端 IP 與埠）、name、age（連線至今秒數）、idle（距上次指令的秒數）、db（已選的資料庫編號）以及 cmd（該客戶端最後執行的指令）。因為每行都附帶最後指令，CLIENT LIST 往往是最快發現某個客戶端卡在迴圈裡狂發 KEYS * 或失控 SCAN 的方法。你可以過濾輸出：CLIENT LIST TYPE normal、CLIENT LIST TYPE pubsub 或 CLIENT LIST ID <id> 都能收窄報告範圍，這在連線數以千計的伺服器上格外重要。

name 欄位預設是空的，除非客戶端主動設定。良好的應用會在啟動時呼叫 CLIENT SETNAME my-service-worker-3，讓 CLIENT LIST 與 CLIENT INFO 變得可讀，一眼就能看出哪個服務擁有哪條連線。要注意 CLIENT KILL 沒有依名稱過濾的功能：它的條件是 ID、TYPE、USER、ADDR、LADDR、SKIPME 與 MAXAGE，所以要中斷某條具名連線，得先在 CLIENT LIST 查到它的 ID，再以 ID 中斷。常見的維運模式是依角色與實例為連線命名，再用 CLIENT KILL TYPE pubsub 或 CLIENT KILL ID <id> 中斷行為異常的客戶端，而不必重啟伺服器。要注意 CLIENT KILL 是關閉 TCP 連線；客戶端函式庫通常會自動重連，所以這是粗暴但有效的止血工具，用來打斷病態迴圈。

更細緻的工具是 CLIENT NO-EVICT。一般情況下，當達到 maxmemory 且設定了淘汰策略時，Redis 可能淘汰鍵以釋放記憶體。有些連線則特別——例如絕不能被中斷的客戶端，例如持有鎖的 worker。CLIENT NO-EVICT ON 會設定當前連線的「客戶端淘汰模式」，讓它免於在 maxmemory-clients 機制下被淘汰。它並不會讓該連線的鍵免於 maxmemory-policy 的鍵淘汰，也不會把寫入變成 OOM 錯誤——複本本來就已排除在客戶端淘汰之外。它是給連線本身的安全帶，保的是連線，不是裡面的資料。

另一組值得認識的是 CLIENT PAUSE 與 CLIENT UNPAUSE。CLIENT PAUSE <毫秒> [WRITE|ALL] 告訴伺服器在指定時間內停止處理客戶端指令。這用於故障轉移或受控的拓撲變更期間，讓複本追上進度後再恢復寫入。它不是通用節流器，而是精準暫停。同樣地，CLIENT KILL 常搭配 CLIENT LIST 使用，以辨識並移除單一壞份子。

最後要記得，CLIENT LIST 本身有成本：它會走訪客戶端清單並格式化字串。在連線數以萬計的伺服器上密集呼叫它，本身就是延遲來源。請刻意使用、積極過濾，情況允許時優先採用 CLIENT LIST TYPE 或 CLIENT LIST ID，而非全量傾印。心智模型是：Redis 把自身的連線表當成可查詢的資料結構暴露出來——這在資料儲存系統中相當罕見且實用。

## Key Takeaway

CLIENT LIST, CLIENT SETNAME, CLIENT KILL, and CLIENT NO-EVICT turn the server's connection table into a queryable, controllable resource — but use them deliberately, because they are not free.

## Related Concepts
- ACLs: Fine-Grained Permissions for Commands and Keys
- Client-Side Connection Pools: Why One Connection Is Never Enough

## Diagram
```mermaid
flowchart TD
    A[Redis server behaves strangely] --> B[Run CLIENT LIST]
    B --> C[Read fields id addr name age idle db cmd]
    C --> D[Spot stuck client loop]
    D --> E{Filter output}
    E --> F[CLIENT LIST TYPE or ID]
    F --> G[CLIENT KILL by id]
    G --> H[Client reconnects]
    C --> I[CLIENT NO EVICT ON shields connection]
```
