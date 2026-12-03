---
title: "2026-11-28 - MCP - Learning Point 108"
tags:
  - learning
  - mcp
created: 2026-11-28
---

# The Economics of a Tool Call: What a Server Owes the Conversation It Joins

## English

Every tool call has a price, and the price is paid in three currencies: tokens, latency, and attention. Tokens are the obvious one — the schema costs tokens before any call happens, the arguments cost tokens, the result costs tokens, and every subsequent turn re-reads all of it. Latency is the second — a tool that takes eight seconds is eight seconds the user is staring at a spinner, and if the model batches three such calls the wait compounds. Attention is the third and least discussed: every tool in the surface competes for the model's limited capacity to choose well, and a bloated surface makes good choices harder. A well-designed server is one that has thought about all three, not just the first.

Start with the schema. A tool definition is not free; it is paid for on every single turn of the conversation, whether or not the tool is ever called. A server that exposes forty tools with verbose descriptions has effectively taxed every conversation it participates in. The discipline is to expose fewer, sharper tools, with descriptions that earn their tokens — the parameter names and one-line summaries that let the model choose correctly, and nothing more. If a tool has ten optional parameters that are rarely used, consider a second, narrower tool rather than one Swiss-army knife whose schema everyone pays for.

Then the result. A tool that returns a 50 KB JSON blob every time it is called is not just slow; it is expensive in a way that persists, because the model re-reads that blob on every subsequent turn until it falls out of context. The right shape is usually a compact result — the fields the model needs to reason, plus a handle to the rest (see the artifact pattern). If the host supports truncation, use it deliberately: return a summary and a `truncated: true` flag rather than letting the host silently cut the payload at an arbitrary byte.

Latency deserves its own accounting. A tool that does real work — a database query, a network call, a model inference of its own — will take time, and that is fine. What is not fine is a tool that hides its cost: a call that looks instant but internally fans out to twenty upstream requests, or one that blocks on a resource the user cannot see. The remedy is honesty plus streaming: emit progress notifications so the host can show what is happening, and set realistic timeouts so a stuck call fails visibly rather than hanging forever. Latency you can see is latency you can budget for.

Finally, attention. A tool surface is a menu, and menus shape choices. If five tools all plausibly answer "find the customer," the model will sometimes pick the wrong one, and the cost of that mistake is a wasted call, a confused user, and a context full of noise. Curating the surface — removing redundant tools, sharpening descriptions so each has a clear job, grouping related operations behind one well-named entry point — is not cosmetic. It is the difference between a menu a person can order from confidently and one that makes them guess. The server author's real deliverable is not the tool; it is the decision the model makes about which tool to call, and every design choice should be judged by whether it makes that decision easier.

## 中文

每一個工具呼叫都有代價，而呢個代價要用三種貨幣支付：token、延遲、同注意力。Token 最明顯——schema 喺任何呼叫發生之前就已經花咗 token，引數要花 token，結果要花 token，而之後每一輪都會重新讀返曬呢啲嘢。延遲係第二種——一個要八秒嘅工具，就係使用者盯住個轉圈等八秒，而如果模型一次過批次三個咁嘅呼叫，等待就會疊加。注意力係第三種、亦係最少人討論嘅：工具表面上面每一個工具都喺度爭奪模型有限嘅選擇能力，一個臃腫嘅表面會令好嘅選擇更難做。一個設計得好嘅伺服器，係一個諗過曬三種貨幣嘅伺服器，而唔係淨係諗第一種。

由 schema 講起。一個工具定義唔係免費嘅；佢喺對話嘅每一輪都要找數，無論個工具最後有冇被呼叫。一個暴露四十個工具、每個都有長篇描述嘅伺服器，實際上係向每一個佢參與嘅對話徵稅。紀律係：暴露更少、更銳利嘅工具，用啲賺得返自己 token 嘅描述——足以令模型正確選擇嘅引數名同一行摘要，其他唔好加。如果一個工具有十個好少用嘅可選引數，考慮開多一個更窄嘅工具，而唔係一個人人都要為佢個 schema 找數嘅萬能刀。

然後係結果。一個每次被呼叫都回傳 50 KB JSON blob 嘅工具，唔止慢；佢貴嘅方式係會持續嘅，因為模型喺之後每一輪都會重新讀嗰個 blob，直到佢跌出上下文為止。啱嘅形狀通常係一個精簡結果——模型推理需要嘅欄位，加一個指向其餘部分嘅把手（見工件模式）。如果主機支援截斷，要有意識咁用：回傳一段摘要同一個 `truncated: true` 標記，而唔係俾主機喺任意位元組位置靜靜雞切斷個負載。

延遲值得獨立計一筆。一個做真實工作嘅工具——一個資料庫查詢、一個網路呼叫、一次自己嘅模型推理——會花時間，呢個冇問題。有問題嘅係一個隱藏自己成本嘅工具：一個睇落即時、但內部扇出到二十個上游請求嘅呼叫，或者一個卡喺使用者睇唔到嘅資源上面嘅呼叫。補救方法係誠實加串流：發出進度通知，等主機能顯示發生緊乜事，並設定現實嘅逾時，等一個卡住嘅呼叫會明顯咁失敗，而唔係永遠掛住。睇得到嘅延遲，就係可以預算嘅延遲。

最後係注意力。一個工具表面就係一個餐牌，而餐牌會塑造選擇。如果五個工具都似係答「搵個客」，模型有時就會揀錯，而呢個錯誤嘅代價係一次白費嘅呼叫、一個困惑嘅使用者、同一個塞滿噪音嘅上下文。策展個表面——移除重複嘅工具、磨利描述令每個都有清晰嘅職責、將相關操作收埋喺一個命名得好嘅入口後面——唔係門面工夫。呢個就係一個人可以好有信心咁落單嘅餐牌，同一個要佢估嘅餐牌之間嘅分別。伺服器作者真正交付嘅唔係個工具；而係模型對「應該呼叫邊個工具」所做嘅決定，而每一個設計選擇都應該用「佢有冇令呢個決定更容易」嚟判斷。

## Key Takeaway

A tool call is paid for in tokens, latency, and the model's attention — design the schema, the result, and the surface so each one earns its cost on every turn, not just the first.

## Related Concepts
- The tool surface as a budget
- Cost, latency, and context budget

## Diagram
```mermaid
flowchart TD
    A[Tool Call] --> B[Tokens]
    A --> C[Latency]
    A --> D[Attention]
    B --> E[Schema Cost Every Turn]
    B --> F[Args And Result Cost]
    C --> G[User Wait Compounds]
    D --> H[Bloated Surface Hardens Choice]
    E --> I[Fewer Sharper Tools]
    F --> I
    G --> I
    H --> I
```
