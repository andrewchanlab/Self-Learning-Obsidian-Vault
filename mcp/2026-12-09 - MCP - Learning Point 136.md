---
title: "2026-12-09 - MCP - Learning Point 136"
tags:
  - learning
  - mcp
created: 2026-12-09
---

# Concurrency Inside a Server: What Happens When the Model Calls Twice at Once

## English

A single MCP server rarely serves one request at a time. The host may issue several tool calls in the same model turn, multiple sessions may share one server process, and a server that exposes many tools may find itself handling overlapping work. The protocol itself does not mandate a concurrency model; it defines messages, not threads. This is a design decision left to the implementer, and it has real consequences.

The simplest model is serialization: one request at a time, a queue in front of the handler. This is easy to reason about and safe for tools that touch shared state, but it means a slow tool blocks every other call behind it. A filesystem server that serializes all reads will make a batch of unrelated file reads feel like a single slow read. The opposite model, full concurrency, is fast but forces the server to think about race conditions, shared caches, and interleaved writes to the same resource.

A practical middle ground is per-resource locking. Reads of different files proceed in parallel; writes to the same file are serialized; a global index or cache is guarded by a mutex. The key insight is that the correct granularity follows the resource, not the protocol. Two tool calls that touch disjoint resources should not block each other, and two that touch the same resource must. The server author knows this topology; the protocol does not.

There is a subtler issue: cancellation. If the host abandons a long-running call, the server must decide whether to stop the underlying work or let it finish. A cancelled search that keeps running wastes resources; a cancelled write that is half-done leaves state inconsistent. Good servers treat cancellation as a request, not a command, and design each tool so that the point of no return is explicit. Before that point, cancel freely; after it, run to completion and report the result.

Finally, concurrency interacts with the transport. A stdio server reading from a single pipe must demultiplex messages by request ID; a Streamable HTTP server may see genuinely parallel connections. The same handler code can behave very differently under each transport unless the author is deliberate. Testing with concurrent requests, not just sequential ones, is the only way to catch this class of bug before users do.

## 中文

一個 MCP 伺服器很少一次只處理一個請求。主機可能在同一個模型回合中發出多個工具呼叫，多個工作階段可能共用同一個伺服器行程，而一個暴露多個工具的伺服器也可能同時處理重疊的工作。協定本身並不規定並行模型；它定義的是訊息，不是執行緒。這是留給實作者的設計決定，而且有實際後果。

最簡單的模型是序列化：一次一個請求，處理器前面排一條佇列。這很容易推理，對會碰觸共享狀態的工具也安全，但代價是一個慢工具會擋住後面所有呼叫。一個把全部讀取都序列化的檔案系統伺服器，會讓一批互不相關的檔案讀取感覺像一次緩慢的讀取。相反的模型是完全並行，速度快，但迫使伺服器必須思考競爭條件、共享快取，以及對同一資源交錯的寫入。

實用的折衷是按資源加鎖。讀取不同檔案可以並行；對同一檔案的寫入則序列化；全域索引或快取由互斥鎖保護。關鍵洞見是：正確的粒度取決於資源，而不是協定。兩個碰觸不相交資源的工具呼叫不應互相阻塞，兩個碰觸同一資源的則必須。伺服器作者知道這個拓撲；協定並不知道。

還有一個更細微的問題：取消。如果主機放棄一個長時間執行的呼叫，伺服器必須決定要停止底層工作，還是讓它跑完。被取消卻繼續執行的搜尋會浪費資源；被取消卻只做了一半的寫入則留下不一致的狀態。好的伺服器把取消當成一項請求，而不是命令，並把每個工具設計成「不可回頭點」明確可見。在那之前可以自由取消；在那之後就跑到完成並回報結果。

最後，並行與傳輸方式互相影響。從單一管線讀取的 stdio 伺服器必須依請求 ID 分用訊息；Streamable HTTP 伺服器則可能看到真正平行的連線。同一份處理器程式碼在兩種傳輸下行為可能大不相同，除非作者刻意處理。只用循序請求測試是不夠的，必須用並行請求測試，才能在使用者之前抓到這類錯誤。

## Key Takeaway

The protocol does not define concurrency, so the server author must choose a locking granularity that matches its resources and treat cancellation as a request with an explicit point of no return.

## Related Concepts
- Cancellation and Abandonment
- The Server Is a Process: Crashes, Restarts, and What Survives

## Diagram
```mermaid
flowchart TD
    A[Model issues overlapping tool calls] --> B[Server chooses concurrency model]
    B --> C[Serialization queue]
    B --> D[Full concurrency]
    B --> E[Per resource locking]
    C --> F[Safe but slow blocks all]
    D --> G[Fast but race conditions]
    E --> H[Disjoint resources parallel]
    H --> I[Cancellation as request]
```
