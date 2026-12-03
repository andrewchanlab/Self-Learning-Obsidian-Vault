---
title: "2026-12-04 - MCP - Learning Point 121"
tags:
  - learning
  - mcp
created: 2026-12-04
---

# Tool Call Budgets: Planning Under a Per-Turn Ceiling

## English

A host rarely lets the model call tools forever. Most orchestration loops impose a ceiling — a maximum number of tool calls per turn, a wall-clock timeout, or a token budget for the whole exchange — and when that ceiling is hit, the loop stops and the model must answer with whatever it has. This turns every tool call into an economic decision: each call consumes a slice of a finite budget, and a model that spends its budget on cheap, low-information calls may run out before it reaches the expensive call that actually matters.

Concretely, imagine a task that needs three facts: a customer's order ID, the shipping status, and the refund policy. A naive loop might call a search tool five times to find the order ID, then discover it has hit the per-turn limit and cannot call the status or policy tools at all. A well-designed surface helps here: a single tool that returns order ID, status, and policy summary in one structured response costs one call instead of three, and a tool whose description tells the model 'this returns everything you need to answer order questions' steers it away from exploratory searches.

The ceiling is not always explicit. Some hosts count tool calls; others measure elapsed time or cumulative tokens. Servers cannot usually see the budget directly, but they can infer pressure from context: repeated similar calls, narrowing arguments, or a model that starts asking for summaries suggest the budget is nearly spent. A thoughtful server can respond by returning more complete answers on later calls, or by including a 'you probably do not need to call again' hint in its output.

For the engineer, the practical lesson is to design for the worst case: assume the model has fewer calls than you would like. Collapse related lookups into one tool, return enough context in a single result that follow-up calls become unnecessary, and make the highest-value tool the cheapest to reach. The budget is a design constraint, not just a runtime limit.

Finally, remember that budget exhaustion is a legitimate outcome, not a bug. A server that fails gracefully when the loop stops — with partial, clearly labelled results — is far more useful than one that assumes it will always get another chance.

## 中文

宿主（host）很少會讓模型無止境地呼叫工具。大多數編排迴圈（orchestration loop）都設有上限——每回合最多幾次工具呼叫、實際時間逾時，或整個交流的 token 預算——一旦觸及上限，迴圈便會停止，模型只能用手上已有的東西作答。這令每次工具呼叫都變成經濟決策：每次呼叫都消耗有限預算的一部分，若模型把預算花在便宜而資訊量低的呼叫上，可能未到真正重要的那次貴價呼叫就已耗盡。

具體想像一個需要三項資料的任務：客戶的訂單編號、運送狀態、退款政策。天真的迴圈可能為了找訂單編號而呼叫搜尋工具五次，然後發現已達每回合上限，完全無法呼叫狀態或政策工具。設計良好的工具面（tool surface）在此幫得上忙：一個工具以單一結構化回應同時回傳訂單編號、狀態與政策摘要，成本是一次呼叫而非三次；而工具描述若寫明「此工具回傳回答訂單問題所需的一切」，就能引導模型遠離探索式搜尋。

上限不一定明示。有些宿主計算工具呼叫次數，有些量度經過時間或累積 token。伺服器通常看不到預算本身，但可從上下文推斷壓力：重複的相似呼叫、逐漸收窄的參數，或模型開始要求摘要，都暗示預算快用完。體貼的伺服器可在後段呼叫回傳更完整的答案，或在輸出中加入「你大概不需要再呼叫」的提示。

對工程師而言，實用教訓是為最壞情況設計：假設模型的呼叫次數比你想的少。把相關查詢合併成一個工具、在單一結果中回傳足夠上下文令後續呼叫變得多餘，並令最高價值的工具最易觸及。預算不只是執行期限制，更是設計約束。

最後，預算耗盡是合理結果，而非錯誤。當迴圈停止時能優雅失敗、提供標示清楚的部分結果的伺服器，遠比假設自己總有下一次機會的伺服器有用。

## Key Takeaway

Design every tool surface as if the model has fewer calls than you would like, because the loop's ceiling is a real design constraint.

## Related Concepts
- Orchestration loop
- Token budget

## Diagram
```mermaid
flowchart TD
    A[Task Needs Three Facts] --> B[Model Plans Tool Calls]
    B --> C[Per Turn Ceiling]
    C --> D[Cheap Exploratory Calls]
    D --> E[Budget Nearly Spent]
    E --> F[Loop Stops]
    F --> G[Answer With Partial Info]
    C --> H[Collapsed Tool Returns All]
    H --> G
```
