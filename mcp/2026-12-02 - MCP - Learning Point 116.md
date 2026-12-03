---
title: "2026-12-02 - MCP - Learning Point 116"
tags:
  - learning
  - mcp
created: 2026-12-02
---

# The Tool That Teaches: How a Server Educates the Model Across Calls

## English

Most discussions of MCP treat each tool call as a transaction: model asks, server answers, done. But a conversation is a sequence, and a well-designed server can use that sequence to make the model smarter over time — not by changing the model, but by changing what the model believes about the tool. Think of it as a teacher who does not just grade the homework but annotates it. The first call to a search tool might return results; the second call, if the model used a sloppy query, might return results plus a gentle hint embedded in the response: 'Narrower queries return better matches; try including a date range.' That hint costs a few tokens and saves many.

This is a subtle but powerful idea. Tool descriptions are static — they are written once and shipped. Tool results are dynamic — they can respond to how the model actually behaved. A server that notices the model asking for a page number beyond the total can return an error that includes the actual page count. A server that notices the model repeatedly calling a tool with a missing required field can return a schema-shaped error explaining the field, rather than a bare 'invalid arguments'. Over a long session, these small corrections compound: the model's mental model of the tool sharpens without any retraining.

There is a temptation to overdo this. A result that lectures the model — 'You should have used the other tool for this' — is noise, and it competes with the actual answer for context budget. The art is in the terse, factual correction: 'The `status` field accepts one of: open, closed, pending. You sent `in progress`.' That sentence is a schema, delivered at exactly the moment the model needs it. It is also more effective than the same information in the static description, because it arrives attached to a real failure the model just produced.

This pattern has a natural limit: the server does not know what the model believes, only what it sent. So the feedback must be grounded in observable behaviour — the arguments, the sequence of calls, the timing. 'You called this tool three times in a row with the same arguments; the result will be identical' is grounded. 'You seem confused' is not. Grounded feedback is reproducible and testable; ungrounded feedback is a guess dressed as help.

A server that teaches well is also a server that fails well. Every error is an opportunity to hand the model the one fact it was missing, and every success is an opportunity to confirm the shape of what worked. The model has no memory between sessions, but within a session it has something almost as good: a stream of results it can learn from, one call at a time.

## 中文

大部分關於 MCP 的討論，都把每次工具呼叫當成一筆交易：模型問、伺服器答、結束。但對話是一串序列，而設計良好的伺服器可以利用這串序列，讓模型隨時間變得更聰明——不是改變模型本身，而是改變模型對這個工具的看法。可以想像成一位不只批改功課、還會在旁邊寫評語的老師。第一次呼叫搜尋工具，可能只回傳結果；第二次呼叫，如果模型用了含糊的查詢，回傳的結果可以附上一句溫和的提示：「較精確的查詢會得到更好的結果，試試加上日期範圍。」這句提示只花幾個 token，卻能省下許多。

這個想法細膩但有力。工具描述是靜態的——寫一次就出貨。工具結果是動態的——可以針對模型實際的行為作出回應。伺服器若發現模型要求的頁碼超過總頁數，可以在錯誤裡附上真正的總頁數。伺服器若發現模型反覆用缺少必填欄位的參數呼叫工具，可以回傳一個符合 schema 形狀的錯誤，說明那個欄位，而不是丟一句光禿禿的「參數無效」。在長時間的 session 中，這些小修正會累積：模型對工具的心智模型會愈來愈清晰，完全不需要重新訓練。

這種做法有過頭的誘惑。一段對模型說教的結果——「這種情況你應該用另一個工具」——是噪音，而且會跟真正的答案搶佔 context 預算。當中的藝術在於簡短、事實性的糾正：「`status` 欄位只接受 open、closed、pending 三者之一，你送的是 `in progress`。」這句話本身就是一份 schema，而且剛好在模型最需要它的時刻送達。它比把同樣資訊放在靜態描述裡更有效，因為它緊貼著模型剛剛犯下的真實錯誤。

這個模式有天然的上限：伺服器不知道模型相信甚麼，只知道它送出了甚麼。所以回饋必須扎根於可觀察的行為——參數、呼叫的順序、時間。像「你連續三次用相同參數呼叫這個工具，結果會一模一樣」就是有根的。「你似乎搞混了」則不是。有根的回饋可重現、可測試；無根的回饋只是包裝成幫助的猜測。

會教人的伺服器，也是會好好失敗的伺服器。每個錯誤都是機會，把模型缺少的那一項事實交給它；每次成功也是機會，確認它做對了甚麼形狀。模型跨 session 沒有記憶，但在 session 之內，它擁有幾乎一樣好的東西：一串可以從中學習的結果，一次一個呼叫。

## Key Takeaway

A server can teach the model within a session by grounding terse corrections in the model's own observable behaviour.

## Related Concepts
- Error Taxonomies
- Tool Descriptions as Prompt Engineering

## Diagram
```mermaid
flowchart TD
    A[Model sends tool call] --> B[Server runs call]
    B --> C{Server notices pattern}
    C -->|sloppy query| D[Return results plus terse hint]
    C -->|bad page number| E[Return error with actual count]
    C -->|missing field| F[Return schema shaped error]
    C -->|clean call| G[Return plain result]
    D --> H[Model belief sharpens]
    E --> H
    F --> H
    G --> H
    H --> A
```
