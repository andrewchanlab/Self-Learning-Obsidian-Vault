---
title: "2026-12-01 - MCP - Learning Point 101"
tags:
  - learning
  - mcp
created: 2026-12-01
---

# The Tool Call as a Transaction: Atomicity, Partial Failure, and Rollback

## English

When a model calls an MCP tool, it gets back one result. From the model's point of view, that result is the whole truth about what happened — the tool either worked or it didn't. But real tools often do several things in sequence: create a file, then write to it, then update an index. If the write fails halfway through, the file exists but is empty, the index still points at the old version, and the model receives a single error message that says nothing about which of those three steps succeeded. This is the partial failure problem, and MCP does not solve it for you — it only gives you a place to report it.

Compare this to a database transaction. A transaction is atomic: either every step commits, or none of them do. MCP tools have no built-in transaction machinery. There is no rollback, no two-phase commit, no automatic cleanup. The server is just a process that does what its code says. If you want atomicity, you have to build it yourself — for example, by staging changes in a temporary location and only moving them into place once all steps succeed, or by writing a compensating action that undoes each completed step when a later one fails.

Why does this matter so much in the MCP context specifically? Because the model has no way to inspect the world after a partial failure. A human programmer who sees 'error: write failed' can check whether the file exists, whether the index is stale, and decide what to do. The model can only call another tool to check — and it has to know to do that. If your error message just says 'failed', the model will often retry the whole operation, which can duplicate the steps that already succeeded. A tool that creates records is now creating duplicates.

The practical answer is to design tools so that each call is as close to atomic as possible, and to make partial failure visible when it is not. That means: prefer many small single-purpose tools over one giant multi-step tool, because the model can sequence them and see each result individually. When you must do multiple steps, return a structured result that names which steps completed and which did not — not just an error string. And use idempotency keys or natural identifiers so that a retry after partial failure does not double-apply the parts that already worked.

A useful mental model is the difference between a vending machine and a restaurant. A vending machine either gives you the snack or returns your coin — atomic. A restaurant can take your order, cook half of it, then discover the fish has run out. The waiter has to come back and tell you what happened, and you have to decide whether to accept the half-meal or cancel. Most MCP tools are restaurants, not vending machines. Treat them that way: design the conversation for the half-meal case, not just the happy path.

## 中文

當模型呼叫一個 MCP 工具，佢只會收到一個結果。喺模型嘅角度睇，嗰個結果就係成件事嘅全部真相 —— 個工具一係成功，一係失敗。但真實嘅工具好多時會順序做好幾樣嘢：建立檔案、寫入內容、更新索引。如果寫入喺中途失敗，個檔案存在但係空白，索引仍然指住舊版本，而模型收到嘅只係一句錯誤訊息，完全冇講清楚三步之中邊步成功咗。呢個就係 partial failure 問題，而 MCP 唔會幫你解決 —— 佢只係提供一個地方俾你報告。

可以同資料庫交易（transaction）比較。一個交易係 atomic 嘅：一係每一步都 commit，一係全部都唔 commit。MCP 工具冇內建嘅交易機制。冇 rollback、冇 two-phase commit、冇自動清理。伺服器只係一個程式，佢做佢程式碼所講嘅嘢。如果你想有 atomicity，就要自己建 —— 例如先將改動暫存喺臨時位置，等所有步驟都成功先至搬去正式位置；或者寫一個補償動作，喺後面某步失敗嗰陣撤銷之前已完成嘅每一步。

點解呢樣嘢喺 MCP 嘅情境下特別重要？因為模型喺 partial failure 之後根本冇辦法視察個世界。一個人類程式設計師見到「error: write failed」，可以檢查個檔案存唔存在、個索引係咪過時、再決定點做。模型只能夠呼叫另一個工具去查 —— 而佢要識得咁做先得。如果你嘅錯誤訊息只係寫「failed」，模型好多時會重試成個操作，結果就會重複咗之前已經成功咗嘅步驟。一個本來用嚟建立記錄嘅工具，而家變成喺度製造重複記錄。

實際嘅答案係：設計工具嗰陣，令每個呼叫盡量接近 atomic；做唔到嘅時候，就要令 partial failure 變得可見。意思係：寧願用好多個細嘅單一用途工具，都唔好用一個巨型多步驟工具，因為模型可以自己排序，並且逐個睇到每個結果。當你真係要做多個步驟，就要回傳一個結構化結果，講明邊啲步驟完成咗、邊啲未 —— 唔好淨係回一句錯誤字串。並且用 idempotency key 或者自然識別碼，令 partial failure 之後嘅重試唔會將已經成功嘅部分再做一次。

一個好用嘅心智模型係自動販賣機同餐廳嘅分別。自動販賣機一係俾你個零食，一係退返你個硬幣 —— atomic。餐廳可以接你張單、煮咗一半、然後先發現條魚賣曬。侍應要返嚟同你講發生咩事，而你要決定接受半份餐定係取消。大部分 MCP 工具都係餐廳，唔係自動販賣機。要用呢個心態去對待佢哋：為半份餐嘅情況設計對話，而唔係淨係諗 happy path。

## Key Takeaway

MCP gives you no transaction machinery, so a tool that does several steps must make partial failure visible and safe to retry, or the model will silently duplicate or corrupt work.

## Related Concepts
- Idempotency and Side Effects: Designing Tools the Model Can Safely Retry
- Failure Is a First-Class Result: Designing Tools That Fail Usefully

## Diagram
```mermaid
flowchart TD
    A[Model Calls Tool] --> B[Step 1 Create File]
    B --> C[Step 2 Write Data]
    C --> D[Step 3 Update Index]
    D --> E{All Steps Succeed}
    E -->|yes| F[Single Success Result]
    E -->|no| G[Partial Failure]
    G --> H[Model Gets One Error]
    H --> I[Model May Retry Whole Call]
```
