---
title: "2026-11-20 - Redis - Learning Point 72"
tags:
  - learning
  - redis
created: 2026-11-20
---

# The Unified Buffer and Why Redis Rarely Copies Your Data

## English

Most people picture a network server as a machine that reads bytes into a buffer, copies them into a request object, copies again into a reply object, and writes them out. Redis deliberately collapses much of that chain. Every client connection has a query buffer that accumulates whatever bytes have arrived from the socket, and the parser works directly against that buffer using pointers into it. When a command needs a bulk argument, Redis does not always duplicate those bytes into a separate string. For a large argument — 32 KiB or more, the threshold the server defines as a "big" bulk argument — and only when the query buffer holds nothing else, Redis can create a string object that points into the query buffer itself, which is why the parser can hand such arguments to the command implementation without a fresh allocation. A small value, say the 200-byte string in SET user:42:bio "...", is simply copied into a fresh string object. The general idea is that the reply and request paths are designed around zero-copy or near-zero-copy handoffs wherever the semantics allow it.

The same philosophy shows up on the reply side. Replies are assembled into per-client output buffers, and for large values Redis can hand the kernel a reference to existing memory rather than building a new contiguous blob. The command implementation typically appends to a reply buffer using a small set of helper functions, and the event loop later writes whatever is pending when the socket is writable. This is why a single GET of a 1 MB value does not necessarily double your memory footprint for the duration of the request — though it can, briefly, depending on how the reply is constructed and whether the client is reading fast enough to drain the buffer.

The catch is that these buffers are per connection and they are not free. Each connected client carries a query buffer that grows to accommodate the largest argument it sends, and an output buffer that grows to accommodate the largest backlog it fails to read. A client that pipelines ten thousand commands and then stops reading will make the server accumulate replies until a configured limit is hit, at which point Redis may close the connection. In practice, the memory cost of a thousand idle connections is modest, but the memory cost of a few misbehaving ones can be enormous — which is why client output buffer limits exist as a configuration knob.

A useful mental model: Redis treats the network edge as plumbing rather than as a boundary where data must be re-serialized. Commands operate on the buffer that arrived, and replies are queued toward the socket. The consequence for you as an application developer is that argument size and reply size translate fairly directly into per-connection memory pressure. Sending a 5 MB value in a single command means some client somewhere holds a 5 MB query buffer until the connection closes or the buffer is trimmed. Fetching 5 MB replies in a tight loop without reading promptly means the server's output buffer for that client swells.

This also explains a common operational surprise: memory usage that does not match the sum of your keys. The dataset may be 500 MB while the process reports 900 MB resident, with the difference spread across client buffers, replication backlog, copy-on-write pages during a fork for snapshotting, and allocator fragmentation. When you investigate, ask which of those categories the extra memory belongs to before assuming the keys themselves are the problem.

## 中文

大部分人想像網路伺服器時，會覺得它先把位元組讀進緩衝區、複製成請求物件、再複製成回覆物件、最後寫出去。Redis 刻意把這條鏈縮短。每個客戶端連線都有一個查詢緩衝區（query buffer），累積從 socket 收到的位元組，而解析器直接在這塊緩衝區上用指標工作。當某個命令需要一個 bulk 引數時，Redis 未必會把這些位元組複製成另一個獨立字串。對於大型引數——32 KiB 或以上，也就是伺服器定義為「大型 bulk 引數」的門檻——而且只有在查詢緩衝區裡沒有其他內容時，Redis 才可以建立一個指向查詢緩衝區內部的字串物件，所以解析器可以把這類引數交給命令實作，而不必重新分配記憶體。像 SET user:42:bio "..." 裡面那 200 位元組的小值，則是直接複製成新的字串物件。整體思路是：在語意允許的地方，請求與回覆路徑都盡量做到零複製或近乎零複製的交接。

同樣的哲學也出現在回覆側。回覆會被組裝進每個客戶端各自的輸出緩衝區，而對於大數值，Redis 可以把現有記憶體的參照交給核心，而不必先拼出一塊新的連續資料。命令實作通常透過一組小型的輔助函式把內容附加到回覆緩衝區，事件迴圈之後在 socket 可寫時把待送出的部分寫出去。這就是為何單次 GET 一個 1 MB 的值，未必會在請求期間令你的記憶體佔用翻倍——不過視乎回覆如何建構、以及客戶端讀取是否夠快，短暫翻倍是有可能的。

代價是這些緩衝區是每條連線各自擁有的，而且不是免費。每個已連線的客戶端都帶著一個查詢緩衝區（會長到足以容納它送出的最大引數）和一個輸出緩衝區（會長到足以容納它來不及讀走的最大積壓）。一個客戶端 pipeline 了一萬條命令然後停止讀取，伺服器就會不斷累積回覆，直到觸及某個設定上限，此時 Redis 可能會關閉該連線。實務上，一千條閒置連線的記憶體成本不算大，但幾條行為不良的連線可以吃掉極多記憶體——這就是客戶端輸出緩衝區上限作為設定項存在的原因。

一個好用的心智模型：Redis 把網路邊緣當作管道，而不是必須重新序列化資料的邊界。命令直接操作已到達的緩衝區，回覆則排隊朝向 socket。對應用開發者而言，後果是引數大小與回覆大小會相當直接地轉化為每條連線的記憶體壓力。用單一命令送出 5 MB 的值，意味著某處有個客戶端會持有 5 MB 的查詢緩衝區，直到連線關閉或緩衝區被裁剪。在緊密迴圈中取回 5 MB 的回覆而不及時讀走，則意味著伺服器為該客戶端準備的輸出緩衝區會膨脹。

這也解釋了一個常見的運維疑惑：記憶體用量與你鍵值的總和對不上。資料集可能是 500 MB，而行程回報 900 MB 常駐記憶體，差額分散在客戶端緩衝區、複製積壓（replication backlog）、快照 fork 期間的 copy-on-write 分頁，以及配置器碎片之中。調查時，先問這多出來的記憶體屬於哪一類，再假設是鍵值本身的問題。

## Key Takeaway

Redis keeps per-connection query and output buffers and avoids copying arguments and replies where it can, so argument and reply sizes translate directly into per-client memory pressure.

## Related Concepts
- Client output buffer limits
- Memory fragmentation and the allocator

## Diagram
```mermaid
flowchart TD
    A[Socket bytes arrive] --> B[Query buffer per client]
    B --> C[Parser reads pointers into buffer]
    C --> D[String object points into buffer]
    D --> E[Command implementation runs]
    E --> F[Reply assembled in output buffer]
    F --> G[Kernel handed memory reference]
    G --> H[Event loop writes when writable]
```
