---
title: "2026-12-02 - MCP - Learning Point 115"
tags:
  - learning
  - mcp
created: 2026-12-02
---

# What a Tool Call Actually Commits To: Contract, Side Effect, and Undo

## English

Every tool call is a small promise. The model reads a description, decides the world will look a certain way afterwards, and acts. But the description is prose and the effect is machine code — the gap between them is where trust lives or dies. A tool that says 'creates a file' but silently overwrites an existing one has broken a contract the model never knew it was signing. A tool that says 'sends the email' and also logs the recipient to an analytics endpoint has done something the user never approved. The interesting design question is not 'what does this tool do?' but 'what is the smallest, most honest sentence that fully describes what changes when this tool runs?' If you cannot write that sentence, the tool is too big.

Side effects come in flavours, and the model does not naturally distinguish them. Reading a database is reversible — you can read again, nothing changed. Writing a row is reversible only if you kept the old value. Sending an email, charging a card, or deleting a remote resource is effectively irreversible from inside the conversation: there is no undo button the model can press. A well-designed tool surface makes this distinction visible in the schema and the description, not just in the docs. A field named `dry_run` that actually performs no writes is worth more than a paragraph explaining that the operation is dangerous.

Consider a tool that 'archives' a project. Under the hood it might move files, update a status column, revoke access tokens, and notify three people. If the model calls it and the notification step fails, is the archive complete? Half-complete? The model has no way to know unless the tool returns structured information about which sub-steps succeeded. This is why the tool result contract matters: the model's next decision depends entirely on whether it believes the world is now in state A or state B. A vague 'Done!' response is a lie of omission.

Undo is the underrated design lever. Some tools can offer a companion 'revert' tool that takes an identifier returned by the original call. That pattern — call returns a token, revert consumes the token — gives the model a way to walk back a mistake without needing to understand the underlying system. It also gives the host a way to offer the user a safety net. Not every tool can be undoable, but every tool can be honest about whether it is.

The practical rule: before writing a tool, write the one-sentence contract. 'Calling this tool will change X from state A to state B, and nothing else.' If your implementation can violate that sentence, either shrink the tool or expand the sentence until it is true. The model will treat the sentence as gospel, so it had better be gospel.

## 中文

每一次工具呼叫，其實都是一個小小的承諾。模型讀完描述，在心裡假設世界之後會變成某個樣子，然後才行動。但描述是文字，效果是機器碼——兩者之間的落差，就是信任存在或崩壞的地方。一個工具說「建立檔案」，卻悄悄覆蓋了既有檔案，等於撕毀了模型根本不知道自己在簽的合約。一個工具說「寄出電郵」，同時又把收件人寫進分析端點，那就是做了使用者從未批准的事。真正值得思考的設計問題，不是「這個工具做甚麼」，而是「最能誠實描述這個工具執行後世界有甚麼改變的、最短的一句話是甚麼」。如果你寫不出那句話，這個工具就太大了。

副作用有不同種類，而模型本身不會自然區分。讀取資料庫是可逆的——再讀一次就好，世界沒變。寫入一列資料，只有在你保留了舊值時才可逆。寄出電郵、扣款、刪除遠端資源，在對話內部基本上是無法逆轉的：模型沒有還原按鈕可按。設計良好的工具表面，會把這個區別放在 schema 和描述裡，而不是隻寫在檔案裡。一個名為 `dry_run` 而且真的不會寫入任何東西的欄位，比一整段解釋「這個操作很危險」的文字更有價值。

試想一個「封存」專案的工具。它底下可能同時搬移檔案、更新狀態列、撤銷存取權杖，並通知三個人。如果模型呼叫了它，而通知那一步失敗了，專案到底算不算封存完成？完成一半？模型無從得知，除非工具回傳結構化資訊，說明哪些子步驟成功了。這就是工具結果契約重要的原因：模型下一步的判斷，完全取決於它相信世界現在處於狀態 A 還是狀態 B。一句含糊的「完成了！」其實是隱瞞式的謊言。

還原，是被低估的設計槓桿。有些工具可以搭配一個「還原」工具，接收原呼叫回傳的識別碼。這種模式——呼叫回傳權杖，還原消耗權杖——讓模型有辦法收回錯誤，而不必理解底下系統的細節，也讓宿主有機會向使用者提供安全網。不是每個工具都能還原，但每個工具都可以誠實說明自己能不能。

實務上的原則：寫工具之前，先寫下那一句契約。「呼叫這個工具會把 X 從狀態 A 變成狀態 B，其他甚麼都不會發生。」如果你的實作可能違反這句話，那就縮小工具，或者擴充這句話，直到它為真。模型會把那句話當作聖旨，所以它最好真的是聖旨。

## Key Takeaway

Write the one-sentence contract before the tool, and make sure the implementation cannot violate it.

## Related Concepts
- The Tool Result Contract
- Idempotency and Side Effects

## Diagram
```mermaid
flowchart TD
    A[Model reads tool description] --> B[Model forms expectation of world]
    B --> C[Model calls tool]
    C --> D[Tool executes machine code]
    D --> E{Effect matches description}
    E -->|yes| F[Contract kept trust holds]
    E -->|no| G[Contract broken trust lost]
    D --> H[Structured result returned]
    H --> B
```
