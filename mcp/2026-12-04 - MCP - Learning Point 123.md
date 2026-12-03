---
title: "2026-12-04 - MCP - Learning Point 123"
tags:
  - learning
  - mcp
created: 2026-12-04
---

# Teaching by Example: How Tool Results Shape the Model's Next Move

## English

Most discussion of MCP focuses on what the model sends — the tool call — and treats the result as a simple answer. But a tool result is also a demonstration. It shows the model what a good outcome looks like, what format the server prefers, and implicitly, what kinds of follow-up questions are worth asking. A server that returns clean, well-structured, self-describing results is quietly teaching the model how to use it better on the next turn.

Consider a search tool. Version A returns a bare list of strings. Version B returns objects with a title, a short snippet, a relevance score, and an explicit 'total matches' field. On the first call both look similar. On the second call the difference appears: faced with Version B's output, the model can see that there are more matches than shown, can quote snippets accurately, and can decide whether to narrow the query. Version A's output gives it nothing to reason with, so it tends to re-query blindly. The result format has become part of the instruction.

The same principle applies to errors. A tool that fails with 'ERROR 500' teaches the model nothing; a tool that fails with 'no records found for date range 2024-01-01 to 2024-01-31; the dataset begins 2024-02-01' teaches it exactly how to correct the call. Errors are results too, and a well-worded error is a lesson the model will apply immediately. This is why error messages should describe the world, not just the failure.

There is a subtlety: the model's learning is per-conversation and evaporates when the session ends. A server cannot rely on teaching across sessions unless the lesson is encoded in the tool description or schema, which are re-sent every time. So the design principle is twofold: make results self-explanatory in the moment, and promote any lesson that matters permanently into the description, schema, or instructions where it will be seen again.

Finally, beware of teaching the wrong thing. A tool that occasionally returns malformed output, or that silently truncates without saying so, teaches the model that its results are unreliable and encourages defensive re-calling. Consistency in result shape is itself a form of instruction, and inconsistency is a lesson no server wants to give.

## 中文

關於 MCP 的討論大多集中在模型送出的東西——工具呼叫——並把結果視為簡單答案。但工具結果同時是一個示範。它向模型展示良好結果長甚麼樣、伺服器偏好甚麼格式，並隱含地示範甚麼類型的後續問題值得問。回傳乾淨、結構良好、自我描述結果的伺服器，正悄悄教導模型在下一回合如何更好地使用它。

以搜尋工具為例。甲版本回傳一串純字串；乙版本回傳含標題、簡短摘要、相關度分數，以及明確「總匹配數」欄位的物件。第一次呼叫時兩者看似相似。第二次呼叫時差異浮現：面對乙版本的輸出，模型看得出匹配數多於所示、能準確引用摘要，並可決定是否收窄查詢。甲版本的輸出無從推理，於是模型傾向盲目重複查詢。結果格式本身已成為指令的一部分。

同樣原則適用於錯誤。以「ERROR 500」失敗的工具甚麼也教不到；以「在 2024-01-01 至 2024-01-31 的日期範圍內找不到記錄；資料集由 2024-02-01 開始」失敗的工具，則準確教會模型如何修正呼叫。錯誤也是結果，措辭良好的錯誤是模型會即時應用的教材。這就是為何錯誤訊息應描述世界，而不只是描述失敗。

有個微妙之處：模型的學習是逐次對話的，工作階段結束便消失。伺服器不能倚賴跨工作階段的教學，除非教訓已編碼在每次都會重送的工具描述或結構定義（schema）中。因此設計原則是雙重的：令結果在當下自我解釋，並把任何重要的教訓永久提升到描述、結構定義或指示中，讓它再次被看見。

最後，小心教錯東西。偶爾回傳畸形輸出、或悄悄截斷而不作聲的工具，會教會模型其結果不可靠，並鼓勵防禦式重複呼叫。結果形狀的一致性本身就是一種教導，而不一致是沒有伺服器想給的教訓。

## Key Takeaway

Every tool result is a demonstration the model will imitate, so make results self-explanatory and promote durable lessons into the schema.

## Related Concepts
- Tool result contract
- Error messages

## Diagram
```mermaid
flowchart TD
    A[Model sends tool call] --> B[Server returns tool result]
    B --> C[Result format acts as demonstration]
    C --> D[Model sees structure and total matches]
    D --> E[Model reasons and refines next call]
    B --> F[Error result describes the world]
    F --> G[Model corrects call immediately]
    E --> H[Lesson encoded in tool schema for next session]
    G --> H
```
