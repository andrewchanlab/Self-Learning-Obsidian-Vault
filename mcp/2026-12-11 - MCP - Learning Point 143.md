---
title: "2026-12-11 - MCP - Learning Point 143"
tags:
  - learning
  - mcp
created: 2026-12-11
---

# The Tool Call as a Confession: What a Call Reveals About the Model's Reasoning

## English

Every tool call is a small window into how the model understood the request, and that window is often more informative than the tool's result. If a user asks 「how many customers signed up last week?」 and the model calls `search_customers` with `query: "last week signups"`, you have learned something alarming: the model is treating a search tool as a database query, and it is passing natural language where the server likely expects structured filters. The call itself is the diagnostic, not the empty result that follows.

This is why reading the arguments of a tool call — not just its output — is one of the most useful debugging habits in MCP work. The arguments encode the model's interpretation of the user's intent, its belief about what the tool does, and its guess about what the server can accept. When a call goes wrong, the arguments usually tell you which of those three beliefs was mistaken. A wrong `date_format`, a missing required field, a creative use of an enum value that does not exist — each is a confession about a specific misreading.

Consider a model that calls `send_email` with a `to` field containing a person's full name instead of an address. The result may be an error, but the interesting part is the argument: the model believes the server can resolve names. That belief came from somewhere — a vague description, a missing format hint, or an earlier successful call with a different tool that did accept names. The argument is telling you where the schema failed to constrain it.

This has a design implication: tool arguments are a feedback channel you can use to improve the server. If you see the same misreading repeatedly, the fix is rarely to make the tool smarter — it is to make the schema and description clearer. A `to` field described as `recipient email address, e.g. alice@example.com` will stop the name-guessing behaviour far more reliably than a server-side name resolver ever could, because it corrects the belief at the source.

There is a privacy and trust dimension too. Tool arguments can contain sensitive user data — names, addresses, fragments of conversations — and they travel to the server, into logs, and into audit trails. Reading arguments as a diagnostic is valuable, but it also means every argument is a place where user intent leaks into a system the user may not have thought about. Treat the argument stream as both a debugging resource and a data-handling responsibility.

The habit to build is simple: when a tool call surprises you, read the arguments first. They are the model's confession about what it thought was happening, and they almost always point at the fix.

## 中文

每一次工具呼叫都是一扇小窗，讓我們窺見模型如何理解請求，而這扇窗往往比工具的結果更有資訊量。如果使用者問「上週有多少客戶註冊？」，而模型呼叫 `search_customers` 並帶上 `query: "last week signups"`，你就學到了一件令人警惕的事：模型把搜尋工具當成資料庫查詢，而且把自然語言塞進伺服器很可能期待結構化篩選條件的地方。呼叫本身就是診斷，而不是後面那個空結果。

這就是為什麼讀工具呼叫的參數——不只讀它的輸出——是 MCP 工作中最實用的除錯習慣之一。參數編碼了模型對使用者意圖的解讀、它對工具功能的信念、以及它對伺服器能接受什麼的猜測。當呼叫出錯，參數通常會告訴你這三個信念中哪一個錯了。錯誤的 `date_format`、漏掉的必填欄位、對不存在的 enum 值的創意使用——每一個都是關於某個特定誤讀的自白。

試想模型呼叫 `send_email`，`to` 欄位放的是一個人的全名而不是電郵地址。結果可能是錯誤，但有趣的部分是參數：模型相信伺服器能解析名字。這個信念來自某處——含糊的描述、缺少格式提示、或先前某個確實接受名字的不同工具的成功呼叫。參數正在告訴你 schema 在哪裡沒能約束住它。

這對設計有重要含意：工具參數是一條你可以用來改進伺服器的回饋通道。如果你反覆看到同一種誤讀，解法很少是讓工具變聰明——而是讓 schema 和描述更清楚。一個描述為 `recipient email address, e.g. alice@example.com` 的 `to` 欄位，會比任何伺服器端的名字解析器更可靠地阻止猜名字的行為，因為它從源頭糾正了信念。

還有隱私與信任的維度。工具參數可能含有敏感的使用者資料——姓名、地址、對話片段——而且它們會傳到伺服器、進入日誌、進入稽核軌跡。把參數當診斷來讀很有價值，但這也意味著每個參數都是使用者意圖外洩到使用者可能沒想過的系統裡的地方。要同時把參數流當成除錯資源和資料處理責任。

要養成的習慣很簡單：當工具呼叫讓你意外時，先讀參數。它們是模型對「它以為發生了什麼」的自白，而且幾乎總是指向修正的方向。

## Key Takeaway

Read the arguments of a tool call before the result, because the arguments reveal which belief about the tool the model got wrong.

## Related Concepts
- Tool Selection Failure Modes
- Schema Fidelity

## Diagram
```mermaid
flowchart TD
    A[User Request] --> B[Model Interprets Intent]
    B --> C[Model Believes Tool Behavior]
    C --> D[Model Guesses Server Accepts]
    D --> E[Tool Call Arguments]
    E --> F[Diagnostic Confession]
    F --> G[Misreading Identified]
    G --> H[Improve Schema And Description]
```
