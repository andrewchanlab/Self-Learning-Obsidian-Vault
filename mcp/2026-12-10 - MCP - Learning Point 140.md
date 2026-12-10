---
title: "2026-12-10 - MCP - Learning Point 140"
tags:
  - learning
  - mcp
created: 2026-12-10
---

# The Tool Call as a Small Experiment: Designing Tools That Reduce Uncertainty

## English

It is tempting to think of a tool call as an action: the model decides to do something, the tool does it, the world changes. But many of the most valuable tool calls change nothing at all. They are experiments — small, cheap probes whose purpose is to reduce the model's uncertainty about the state of the world before it commits to something expensive or irreversible. A tool that answers a question is often worth more than a tool that performs a task, because the answer shapes every subsequent decision.

Think about how a careful engineer works in an unfamiliar system. Before running a migration, they check the schema. Before deleting a file, they list what depends on it. Before sending an email, they re-read the draft. Each of these is a probe: a low-cost action whose output is information. A well-designed MCP server makes these probes first-class citizens. It exposes `describe_table`, `check_references`, `preview_message` — tools whose entire job is to answer "what would happen if…?" without anything happening.

This design choice has a deep effect on model behaviour. When a model has cheap ways to check its assumptions, it checks them. When it does not, it guesses, and guesses compound: a wrong assumption about a schema leads to a wrong query, which leads to a wrong conclusion, which leads to a wrong action. The absence of probe tools does not make the model more cautious; it makes it more reckless, because the only way to learn the state of the world is to act on it.

Probes also make failures cheaper and more legible. If a `preview` tool returns "this would affect 4,000 rows," the model can stop and reconsider before the destructive call. If the only tool is `delete_rows`, the model discovers the same fact after the damage is done, and the failure is attributed to the model rather than to a missing affordance. A server that offers probes is, in a real sense, sharing responsibility for the model's judgement.

The practical principle: for every consequential tool, ask whether there is a cheap companion that answers the question the model would need to ask before calling it. `send` deserves `draft`. `deploy` deserves `diff`. `delete` deserves `count`. These companions are not just safety rails; they are how the model learns the shape of the system it is operating in, one low-stakes experiment at a time.

## 中文

我們很容易把工具呼叫想像成一個動作：模型決定做一件事，工具執行它，世界因此改變。但許多最有價值的工具呼叫，其實乜都冇改變。它們是實驗——細小、便宜、帶試探性質的探針，目的是在模型作出昂貴或不可逆的承諾之前，減少它對世界狀態的不確定性。一件回答問題的工具，往往比一件執行任務的工具更有價值，因為答案會塑造之後每一個決定。

想想一個謹慎的工程師在陌生系統中如何工作。執行遷移之前，他們會先檢查 schema。刪除檔案之前，他們會先列出有咩依賴它。發送電郵之前，他們會重讀草稿。每一個都是探針：一個低成本、輸出是資訊的動作。一個設計良好的 MCP 伺服器，會把這些探針當成一等公民。它會提供 `describe_table`、`check_references`、`preview_message`——這些工具的全部工作，就是回答「如果……會點？」而乜都唔會真的發生。

這個設計選擇對模型行為有深遠影響。當模型有便宜的方法去核對假設，它就會核對。當它冇，它就會估，而估算會複合：對 schema 的錯誤假設導致錯誤查詢，錯誤查詢導致錯誤結論，錯誤結論導致錯誤行動。缺少探針工具唔會令模型更謹慎，反而令它更魯莽，因為認識世界狀態的唯一方法，就係對它採取行動。

探針亦令失敗更便宜、更易解讀。如果 `preview` 工具回報「這會影響 4,000 行」，模型可以在破壞性呼叫之前停低再想。如果唯一的工具是 `delete_rows`，模型要在損害造成之後才發現同一件事，而失敗會被歸咎於模型，而不是歸咎於一個缺失的 affordance。一個提供探針的伺服器，實際上是在分擔模型判斷力的責任。

實用原則：對每一件有後果的工具，問一問有冇一件便宜的夥伴工具，可以回答模型在呼叫它之前需要問的問題。`send` 值得有 `draft`。`deploy` 值得有 `diff`。`delete` 值得有 `count`。這些夥伴不只是安全欄杆；它們是模型認識自己所操作系統之形狀的方式——一次一個低風險的實驗。

## Key Takeaway

The most valuable tools often answer questions rather than perform actions, because cheap probes let the model check assumptions before it commits.

## Related Concepts
- The Server as an Oracle
- The Tool Call as a Hypothesis, Not a Command

## Diagram
```mermaid
flowchart TD
    A[Model has uncertainty] --> B[Probe tools available]
    B -->|yes| C[Model checks assumptions]
    C --> D[Information returned]
    D --> E[Informed decision]
    B -->|no| F[Model guesses]
    F --> G[Guesses compound]
    G --> H[Reckless action]
```
