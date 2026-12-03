---
title: "2026-11-30 - MCP - Learning Point 113"
tags:
  - learning
  - mcp
created: 2026-11-30
---

# Partial Results and Incremental Delivery: What to Do When a Tool Cannot Answer All at Once

## English

A tool call in MCP is request-response shaped: the model sends arguments, the server eventually returns a result. But many real operations do not finish cleanly in one shot. A search across ten sources might find results from seven and time out on three. A database migration might succeed on four tables and fail on the fifth. A code analysis might parse half a repository before hitting a syntax error. The naive server returns a single error, throwing away the seven good results, and the model has no way to recover them without re-running the whole call. The better pattern is to return a successful result that itself describes partial completion — a structured payload with a results array and a separate failures array, plus a human-readable summary the model can reason about. This is not the same as streaming progress; progress notifications tell the model 'still working', whereas partial results tell it 'here is what I have, and here is what I could not get'. The distinction matters because the model can act on partial data — it can summarise what it found, flag the gaps to the user, and decide whether to retry only the failed portion. Servers that hide partiality behind a binary success/failure force the model into an all-or-nothing choice it did not ask for. The design principle is that the tool result is a report, not just a value: it should say what was attempted, what succeeded, what failed, and what the caller might do next. That report is what the model actually reads, and it shapes every subsequent decision in the conversation.

## 中文

MCP 裡面嘅工具呼叫係請求-回應形狀：模型送出參數，伺服器最終回傳一個結果。但好多真實操作都唔會一次過乾淨利落地完成。跨十個來源嘅搜尋可能喺七個度搵到結果，另外三個就逾時。資料庫遷移可能喺四張表成功，第五張就失敗。程式碼分析可能剖析咗半個儲存庫之後先撞到語法錯誤。天真嘅伺服器會回傳單一錯誤，丟棄嗰七個好結果，而模型冇辦法唔重跑整個呼叫就攞返佢哋。更好嘅模式係回傳一個成功嘅結果，而個結果本身就描述咗部分完成——一個結構化嘅負載，入面有個 results 陣列同一個獨立嘅 failures 陣列，再加一段模型可以推理嘅人讀摘要。呢個同串流進度唔一樣；進度通知係話俾模型知「仲做緊」，而部分結果係話俾佢知「呢啲係我攞到嘅，呢啲係我攞唔到嘅」。呢個區別好重要，因為模型可以對部分數據採取行動——佢可以摘要搵到嘅嘢、向用戶標示缺口，並且決定要唔要只重試失敗嘅部分。將部分性隱藏喺二元成功/失敗背後嘅伺服器，會逼模型做一個佢冇要求過嘅全有或全無選擇。設計原則係：工具結果係一份報告，唔止係一個值——佢應該講明嘗試咗啲乜、邊啲成功、邊啲失敗，以及呼叫者下一步可能可以做啲乜。嗰份報告就係模型真正讀嘅嘢，而佢塑造咗對話裡面之後每一個決定。

## Key Takeaway

Return partial results as a structured report with successes and failures side by side, so the model can act on what it got instead of losing everything to a single error.

## Related Concepts
- Structured tool output
- Failure as a first-class result

## Diagram
```mermaid
flowchart TD
    A[Model sends tool call] --> B[Server runs operation]
    B --> C{All parts succeed}
    C -->|Yes| D[Return full result]
    C -->|No| E[Return partial result report]
    E --> F[Results array with successes]
    E --> G[Failures array with gaps]
    F --> H[Model acts on partial data]
    G --> H
    H --> I[Model summarises flags gaps and retries failed part]
```
