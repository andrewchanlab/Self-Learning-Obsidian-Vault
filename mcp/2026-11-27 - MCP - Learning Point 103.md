---
title: "2026-11-27 - MCP - Learning Point 103"
tags:
  - learning
  - mcp
created: 2026-11-27
---

# Batching and Fan-Out: When One Model Turn Wants Many Tool Calls

## English

A single model turn can produce several tool calls at once, and the host must decide how to execute them. This is the fan-out problem: the model says 'read these three files and check the weather', and the client now holds four pending JSON-RPC requests. The protocol itself does not force a policy here. JSON-RPC 2.0 gives every request an id, so responses can arrive in any order and still be matched back to their calls. That design choice means the host is free to run the calls in parallel, in sequence, or in a mixed pattern, and the model will still see each result attached to the right call.

The interesting part is that parallel is not always safe. If two tools both write to the same file, or one tool's output feeds another tool's input, running them concurrently produces a race that the model never asked for. Hosts therefore tend to classify calls: read-only tools can fan out aggressively, while tools with side effects get serialised or gated behind confirmation. This is not something the server can enforce on its own, because the server only sees its own requests, not the sibling calls going to other servers.

Batching also changes the shape of what comes back. If the model issued five calls and four succeed, the host has to decide whether to hand the model a partial result set immediately or wait for the straggler. Waiting improves coherence but adds latency equal to the slowest call. Returning early keeps the conversation moving but means the model reasons over an incomplete picture. Some hosts let the model see results as they land, which is closer to how a human works through a checklist.

There is a subtle correctness issue too. When calls run in parallel, the model's mental model of the world can go stale between issuing the call and seeing the result. A tool that reads a counter may return 5 while a sibling tool incremented it to 6 in the same batch. The model then holds two contradictory facts with no ordering information. Designing tools that are commutative, or that return version stamps the model can compare, softens this problem considerably.

For server authors, the practical takeaway is to assume your tool may be called alongside others you cannot see. Do not rely on being the only writer. Do not assume the state you read at the start of a call is still true at the end. And keep your responses small enough that a batch of five does not blow the context budget before the model has had a chance to think.

## 中文

同一個模型回合可以一次過產生好幾個工具呼叫，而 host 就要決定點樣執行佢哋。呢個就係 fan-out 問題：模型話「讀呢三個檔案，順便查下天氣」，client 手上就即刻有多個未完成嘅 JSON-RPC 請求。協議本身喺呢度唔會強制任何政策。JSON-RPC 2.0 為每個請求畀一個 id，所以回應可以以任何次序返嚟，都仍然可以對應返原本嘅呼叫。呢個設計令 host 可以自由選擇並行、順序、或者混合模式執行，而模型仍然會見到每個結果掛喺正確嘅呼叫度。

有趣嘅地方係，並行唔一定安全。如果兩個工具同時寫同一個檔案，或者一個工具嘅輸出係另一個工具嘅輸入，並行執行就會產生模型根本冇要求過嘅 race condition。所以 host 通常會為呼叫分類：唯讀工具可以放心並行，有副作用嘅工具就要串行化，或者要等人確認先放行。呢樣嘢 server 自己冇辦法強制，因為 server 只見到自己收到嘅請求，見唔到去其他 server 嘅兄弟呼叫。

Batching 亦會改變回傳結果嘅形狀。如果模型發咗五個呼叫，四個成功，host 就要決定係咪即刻將部分結果交畀模型，抑或等埋最慢嗰個。等埋會令答案更連貫，但延遲就等於最慢嗰個呼叫。提早回傳就令對話繼續流動，但模型就要喺資料唔齊嘅情況下推理。有啲 host 會畀模型隨住結果陸續返嚟就即刻睇到，呢種做法更接近人類逐項核對清單嘅方式。

仲有一個微妙嘅正確性問題。當呼叫並行執行，模型對世界嘅認知可能會喺發出呼叫同見到結果之間過時。一個讀計數器嘅工具可能返 5，而同批次另一個工具已經將佢加到 6。模型手上就有兩個互相矛盾嘅事實，而且冇任何次序資訊。設計可交換（commutative）嘅工具，或者回傳版本戳畀模型自己比較，可以大大舒緩呢個問題。

對 server 作者嚟講，實際嘅啟示係：假設你嘅工具可能會同其他你見唔到嘅工具一齊被呼叫。唔好依賴自己係唯一嘅寫入者。唔好假設你喺呼叫開始時讀到嘅狀態喺結束時仍然成立。而且回應要夠細，令五個呼叫嘅批次唔會喺模型有機會思考之前就耗盡 context budget。

## Key Takeaway

A single model turn can trigger many tool calls, and the host, not the server, decides whether they run in parallel or in sequence, so tools must be designed to tolerate unseen siblings.

## Related Concepts
- JSON-RPC 2.0 request IDs
- Concurrency and race conditions in tool execution

## Diagram
```mermaid
flowchart TD
    A[Model Turn] --> B[Many Tool Calls]
    B --> C[Host Classifies Calls]
    C --> D[Read Only Fan Out]
    C --> E[Side Effects Serialise]
    D --> F[Parallel JSON RPC]
    E --> G[Sequential or Gated]
    F --> H[Results Matched By Id]
    G --> H
    H --> I[Partial or Full Return]
```
