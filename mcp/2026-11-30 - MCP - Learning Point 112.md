---
title: "2026-11-30 - MCP - Learning Point 112"
tags:
  - learning
  - mcp
created: 2026-11-30
---

# Tool Call Ordering and Dependency: When the Model Must Sequence Its Own Actions

## English

Most discussions of MCP treat tool calls as independent events: the model picks a tool, gets a result, picks another. In reality, many workflows have a dependency graph — you cannot summarise a document before fetching it, and you cannot fetch it before you know its identifier. The protocol itself does not encode dependencies. Each tools/call is a separate JSON-RPC request with its own id, and the server has no built-in notion that call B depends on call A. The model is the only component that holds the plan, and it holds that plan in a context window that may be truncated or re-summarised between turns. This is why ordering failures are so common: the model calls a tool with a guessed identifier, or calls two independent-looking tools in the wrong sequence because it forgot an earlier result. A well-designed server does not fix this by magic — it fixes it by making the dependency legible. If a tool needs a document id, its schema should say where that id comes from, and a companion tool like list_documents should exist so the model has a legal path to discover it. The model is not a workflow engine; it is a planner that improvises. Servers that expose explicit discovery steps, stable identifiers, and errors that name the missing prerequisite turn an unreliable improvisation into a reliable one. Servers that assume the model will 'just know' the right order produce the classic failure where the model retries the same wrong call three times before giving up.

## 中文

大部分關於 MCP 的討論都假設工具呼叫是獨立事件：模型揀一個工具、拿到結果、再揀另一個。但現實中，好多工作流程都有依賴關係圖——你未拿到文件之前唔可以摘要，而未知道文件識別碼之前又唔可以拿文件。協議本身並無編碼依賴關係。每一次 tools/call 都係一個獨立嘅 JSON-RPC 請求，各自有自己嘅 id，而伺服器內置嘅概念裡面根本無「呼叫 B 依賴呼叫 A」呢回事。模型係唯一持有計劃嘅組件，而嗰個計劃係放喺一個可能會被截斷或者被重新摘要嘅上下文窗口裡面。呢個就係點解次序錯誤咁常見：模型用一個估出嚟嘅識別碼去呼叫工具，或者因為唔記得之前嘅結果，而將兩個看似獨立嘅工具用錯次序呼叫。一個設計良好嘅伺服器唔會靠魔法去修正呢個問題——佢會令依賴關係變得可讀。如果一個工具需要文件 id，佢嘅 schema 就應該講明嗰個 id 從何而來，並且應該有一個好似 list_documents 嘅配套工具，令模型有一條合法嘅路徑去發現佢。模型唔係工作流程引擎；佢係一個即興發揮嘅規劃者。願意公開明確嘅探索步驟、穩定嘅識別碼，以及會指出缺少咗邊個前置條件嘅錯誤訊息嘅伺服器，會將唔可靠嘅即興變成可靠嘅即興。相反，假設模型「自然會知」正確次序嘅伺服器，就會產生經典嘅失敗：模型用同一個錯誤呼叫重試三次之後先至放棄。

## Key Takeaway

MCP does not encode tool dependencies, so a server must make prerequisites discoverable through schemas, companion discovery tools, and errors that name what is missing.

## Related Concepts
- Tool schema as contract
- Error taxonomies

## Diagram
```mermaid
flowchart TD
    A[Model holds plan in context] --> B[Model picks tool call]
    B --> C[Server runs single tools call]
    C --> D[Result returned to context]
    D --> E{Context truncated or resummarised}
    E -->|yes| F[Model forgets dependency]
    E -->|no| G[Model sequences next call]
    F --> H[Guessed id or wrong order failure]
    G --> B
```
