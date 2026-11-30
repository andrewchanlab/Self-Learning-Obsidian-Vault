---
title: "2026-11-26 - Redis - Learning Point 91"
tags:
  - learning
  - redis
created: 2026-11-26
---

# The Command Table: How Redis Dispatches a Command and What That Costs

## English

When a command arrives, Redis does not interpret it as free-form text. It looks the command name up in a static command table that was compiled into the server. Each entry records the command's arity (how many arguments it accepts, with negative numbers meaning a minimum), the flags that describe its behaviour (write, readonly, denyoom, admin, pubsub, noscript, loading, stale), the first key, last key, and key step used for cluster routing and ACL checks, and a function pointer to the C implementation. This table is the single source of truth for `COMMAND`, `COMMAND INFO`, `COMMAND DOCS`, and for the cluster's ability to tell whether a command touches keys in more than one slot.

Dispatch is fast because it is a hash lookup on the command name, followed by an arity check, a flag check, and a direct call through the function pointer. There is no parser for a mini-language, no dynamic dispatch through a virtual machine, and no reflection. This is a large part of why Redis can serve hundreds of thousands of simple operations per second on a single core: the per-command overhead outside the actual data work is tiny and predictable. The arity check happens before any key is touched, which is why a malformed `SET` with the wrong number of arguments fails immediately without allocating or locking anything.

The flags in the table drive behaviour you observe at runtime. `write` commands are refused on a read-only replica. `denyoom` commands are refused when `maxmemory` is reached and the eviction policy cannot free enough space, which is why `GET` still works but `SET` returns an out-of-memory error. `admin` commands are hidden from `COMMAND` output for unprivileged users and are not blanket-disabled by configuration; the related knobs are `enable-debug-command` and `enable-module-command`, and you restrict admin commands from users via ACL categories. `noscript` commands cannot be called from inside a Lua script or a Redis Function. `loading` commands are allowed while the dataset is being loaded from disk. These flags are why the server can enforce policy without hard-coding special cases in the event loop.

The key-specification fields (first key, last key, key step) are what make cluster redirection and ACL key patterns work. When a client sends `MGET a b c`, the cluster checks whether all three keys hash to the same slot; if not, it replies with a `CROSSSLOT` error before executing anything. When an ACL rule restricts a user to keys matching a pattern, the server uses the same fields to decide which arguments are keys and which are not. A command that manipulates keys without declaring them correctly would break both features, which is why the table is treated as part of the server's contract and not just documentation.

One practical consequence: `COMMAND INFO <name>` and `COMMAND DOCS <name>` are your fastest way to check a command's arity, flags, and key positions without leaving the shell. Another: because the table is compiled in, a command either exists in your build or it does not, and the error for an unknown command comes back before any state is touched. Understanding the table also explains why `COMMAND COUNT` can differ between versions and why a client library that caches command metadata at startup can behave differently against a server that has modules loaded.

## 中文

當一條命令到達嗰陣，Redis 唔會當佢係自由格式文字咁去解析。佢會喺一個靜態命令表度搵個命令名，呢個表係喺編譯伺服器嗰陣就已經內建咗。每一項會記錄條命令嘅 arity（即係佢接受幾多個參數，負數代表最少要幾多個）、描述佢行為嘅 flags（write、readonly、denyoom、admin、pubsub、noscript、loading、stale）、用嚟做 cluster 路由同 ACL 檢查嘅 first key、last key 同 key step，仲有一個指向 C 實作嘅 function pointer。呢個表就係 `COMMAND`、`COMMAND INFO`、`COMMAND DOCS` 嘅唯一真相來源，亦都係 cluster 判斷一條命令有冇掂到多過一個 slot 嘅依據。

Dispatch 之所以快，係因為佢只係對命令名做一次 hash lookup，跟住做 arity 檢查、flag 檢查，然後直接經 function pointer 呼叫。冇一個迷你語言嘅 parser，冇經虛擬機做動態 dispatch，亦都冇 reflection。呢個就係點解 Redis 喺單一核心上面可以每秒處理幾十萬個簡單操作嘅一大原因：喺真正嘅資料工作以外，每條命令嘅 overhead 都係好細而且可預測。Arity 檢查喺掂到任何 key 之前就已經做咗，所以一條參數數量錯咗嘅 `SET` 會即刻失敗，唔會配置或者鎖住任何嘢。

表入面嘅 flags 驅動你喺執行時見到嘅行為。`write` 命令喺唯讀 replica 上面會被拒絕。`denyoom` 命令喺 `maxmemory` 到頂、而 eviction policy 又清唔夠位嗰陣會被拒絕，所以 `GET` 仍然有效，但 `SET` 會回一個 out-of-memory 錯誤。`admin` 命令對冇權限嘅用戶會喺 `COMMAND` 輸出入面隱藏；佢唔可以喺配置度一刀切停用，相關嘅旋鈕只有 `enable-debug-command` 同 `enable-module-command`，要限住用戶唔可以用 admin 命令，就靠 ACL category。`noscript` 命令唔可以喺 Lua script 或者 Redis Function 入面呼叫。`loading` 命令喺資料集由磁碟載入緊嗰陣係允許嘅。呢啲 flags 就係點解伺服器可以執行政策，而唔使喺 event loop 入面硬編碼啲特殊情況。

Key specification 嗰幾個欄位（first key、last key、key step）就係令 cluster 重定向同 ACL key pattern 行得通嘅原因。當客戶端發 `MGET a b c`，cluster 會檢查呢三個 key 係咪全部 hash 去同一個 slot；如果唔係，佢會喺執行任何嘢之前回一個 `CROSSSLOT` 錯誤。當一條 ACL 規則限制一個用戶只可以用符合某個模式嘅 key，伺服器就用同一啲欄位去判斷邊啲參數係 key、邊啲唔係。一條會操作 key 但冇正確申報嘅命令，會同時整壞呢兩個功能，所以個表被視為伺服器契約嘅一部分，唔止係文件。

一個實際後果：`COMMAND INFO <name>` 同 `COMMAND DOCS <name>` 係你唔使離開 shell 就查到一條命令嘅 arity、flags 同 key 位置嘅最快方法。另一個：因為個表係編譯入去嘅，一條命令一係喺你個 build 度存在，一係唔存在，而未知命令嘅錯誤會喺掂到任何狀態之前就返嚟。明白個表亦都解釋咗點解 `COMMAND COUNT` 喺唔同版本之間可以唔同，同埋點解一個喺啟動時快取命令 metadata 嘅客戶端程式庫，對住一個載入咗 modules 嘅伺服器，行為可以唔一樣。

## Key Takeaway

Redis dispatches commands through a compiled command table that records arity, flags, and key positions, which is why policy checks, cluster routing, and ACL enforcement are cheap and consistent.

## Related Concepts
- Command Complexity: Reading the Big-O Notes Before You Deploy
- Cluster-Aware Clients and MOVED/ASK Redirections

## Diagram
```mermaid
flowchart TD
    A[Incoming Command] --> B[Lookup Name In Command Table]
    B --> C[Arity Check]
    C --> D[Flag Check]
    D --> E[Key Position Info]
    E --> F[Function Pointer Call]
    F --> G[Implementation Runs]
    C --> H[Reject Malformed]
```
