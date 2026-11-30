---
title: "2026-11-24 - MCP - Learning Point 93"
tags:
  - learning
  - mcp
created: 2026-11-24
---

# What the Host Owes the User: Consent, Transparency, and the Unseen Contract

## English

Most discussions of MCP focus on what the server does and what the model sees. But there is a third party in every conversation: the human whose data, credentials, and intentions are being acted upon. The host application is the only component that can talk to that human, and so the host carries a set of obligations that the protocol itself cannot enforce. Understanding these obligations helps you reason about why certain MCP behaviours feel wrong even when they are technically valid.

The first obligation is informed consent at the right granularity. A user who installs an MCP server has agreed to something, but the question is what. Agreeing to "let this server access my calendar" is different from agreeing to "let this server read and delete any event at any time." A well-designed host surfaces the actual tool list, the scopes each tool implies, and the difference between read and write operations. It also distinguishes between a tool being available and a tool being used: the model seeing a delete tool is not the same as the user approving a delete.

The second obligation is transparency about what happened. When a tool call succeeds, the user should be able to see what was called, with what arguments, and what came back, at least in a log they can inspect. This is not just for debugging; it is how a user builds an accurate mental model of what the assistant can do. A host that hides tool calls entirely makes the assistant feel magical in a way that is dangerous, because the user cannot tell the difference between "the model answered from memory" and "the model changed something in an external system."

The third obligation is the ability to say no, and to have that no respected. If a user declines a confirmation prompt, the host must not silently retry with a different tool or a rephrased request. The model may try again, and that is fine, but the host should not treat user refusal as an obstacle to route around. This is where the consent boundary becomes concrete: the host is the enforcement point, and if it enforces weakly, no amount of careful server design will save the user.

The fourth obligation is honesty about uncertainty. MCP servers can fail, return stale data, or produce results the model misinterprets. A host that presents every tool result with equal confidence teaches the user to trust outputs that may be wrong. Surfacing errors, showing when a result was truncated, and marking when a tool call was retried all help the user calibrate. None of these are protocol features; they are host design choices, and they are where the real user experience of MCP lives.

## 中文

大部分關於 MCP 嘅討論都集中喺 server 做啲乜、模型見到啲乜。但每個對話入面都有第三方：嗰個資料、憑證同意圖被操作嘅人。Host 應用程式係唯一可以同嗰個人對話嘅元件，所以 host 孭住一啲協定本身無法強制執行嘅義務。理解呢啲義務，有助你推理點解某些 MCP 行為即使技術上合法，都令人覺得唔妥。

第一個義務係喺適當嘅粒度上取得知情同意。一個使用者裝咗一個 MCP server，佢同意咗啲嘢，但問題係同意咗啲乜。「俾呢個 server 存取我嘅日曆」同「俾呢個 server 隨時讀取同刪除任何事件」係兩回事。設計良好嘅 host 會展示實際嘅工具清單、每個工具隱含嘅許可權範圍，以及讀取同寫入操作之間嘅分別。佢亦都會區分「工具可用」同「工具被使用」：模型見到一個刪除工具，唔等於使用者批准咗一次刪除。

第二個義務係對「發生咗乜事」保持透明。當一個工具呼叫成功，使用者應該至少喺一個可以檢視嘅日誌入面，睇到呼叫咗乜、用咗乜嘢引數、回傳咗啲乜。呢個唔單止係為咗除錯；而係使用者建立準確心智模型嘅方式，去理解助手可以做啲乜。一個完全隱藏工具呼叫嘅 host，會令助手感覺神奇得好危險，因為使用者分唔清「模型憑記憶答」同「模型喺外部系統改咗嘢」。

第三個義務係有能力講「唔好」，而且嗰個「唔好」要被尊重。如果使用者喺確認提示度拒絕，host 唔可以靜靜雞用另一個工具或者改寫過嘅請求再試。模型可能再試，呢個冇問題，但 host 唔應該將使用者嘅拒絕當成要繞過嘅障礙。呢度就係同意邊界變得具體嘅地方：host 係執行點，如果佢執行得弱，幾小心設計嘅 server 都救唔到使用者。

第四個義務係對不確定性保持誠實。MCP server 可以失敗、回傳過時資料，或者產生模型誤解嘅結果。一個將所有工具結果都用同等信心呈現嘅 host，會教使用者去信任可能係錯嘅輸出。突顯錯誤、顯示結果被截斷、標記工具呼叫被重試過，全部都有助使用者校準。呢啲全部都唔係協定功能；佢哋係 host 嘅設計選擇，而真正嘅 MCP 使用者體驗就活喺呢度。

## Key Takeaway

The host is the only component that can talk to the human, so consent granularity, transparency, refusal handling, and honest uncertainty are host obligations the protocol cannot enforce.

## Related Concepts
- Human-in-the-Loop: Confirmation Gates and Approval Workflows
- The Consent Boundary: What the Model Can Do vs. What the User Allowed

## Diagram
```mermaid
flowchart TD
    A[User installs MCP server] --> B[Host shows tool list and scopes]
    B --> C[User grants consent at right granularity]
    C --> D[Model sees available tools]
    D --> E[Model requests tool call]
    E --> F[Host asks user to confirm]
    F --> G[User declines]
    F --> H[User approves]
    G --> I[Host respects no and stops]
    H --> J[Host logs call args and results]
```
