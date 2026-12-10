---
title: "2026-12-09 - MCP - Learning Point 137"
tags:
  - learning
  - mcp
created: 2026-12-09
---

# Backwards Compatibility From the Model's Side: When the Tool Surface Changes Under a Conversation

## English

Most discussions of versioning focus on clients and servers agreeing on a protocol revision. But there is a third party in every MCP conversation: the model, and its belief about the tool surface is formed at the start of a turn and does not update mid-thought. If the server changes between two calls in the same conversation, the model may act on a stale picture of what a tool does.

Consider a search tool whose schema once accepted a `query` string and now requires a structured object with `terms` and `filters`. A model that saw the old schema will send the old shape, and a server that strictly validates will reject it with an error the model may not understand. A server that silently coerces will do something the model did not intend. Neither is good. The safer pattern is additive change: keep the old field working, add the new one, and only remove the old one when a fresh session has had a chance to see the new schema.

This has a corollary for tool descriptions. Descriptions are read by the model at the same moment as schemas, and they are cached in the model's working context for the duration of the turn. A description that says "returns up to 10 results" but a server that now returns 50 is a lie the model will believe. When behaviour changes, the description must change in the same release, and ideally the server should still honour the old contract until the old description has aged out of every live conversation.

There is also a discovery dimension. If the host re-fetches the tool list between turns, the model may see a different surface than it saw before. This is fine when the change is additive and the model can re-read; it is dangerous when a tool disappears or changes meaning. Servers that support dynamic tool surfaces should treat removal as a deprecation: keep the tool listed, mark it as deprecated in its description, and return a clear error if called, so the model learns rather than guesses.

The practical rule is that the model is a slow, forgetful client that never re-reads the manual. Compatibility is not just about what the protocol allows; it is about what a conversation in progress can survive. Design changes so that any single conversation sees a coherent surface from start to finish, even if the server underneath is evolving.

## 中文

大部分關於版本管理的討論，都集中在用戶端與伺服器對協定修訂版達成一致。但每個 MCP 對話裡還有第三個角色：模型，而它對工具介面的認知是在回合開始時形成的，不會在思考中途更新。如果伺服器在同一個對話的兩次呼叫之間改變，模型可能依據一份過時的工具行為描述行動。

設想一個搜尋工具，它的結構描述原本接受 `query` 字串，現在要求一個含 `terms` 與 `filters` 的結構化物件。看過舊結構描述的模型會送出舊形狀，嚴格驗證的伺服器會以模型可能看不懂的錯誤拒絕它。默默強制轉型的伺服器則會做出模型並未意圖的事。兩者都不好。較安全的模式是加法式變更：保留舊欄位可用，新增欄位，等到新工作階段有機會看到新結構描述之後，才移除舊欄位。

這對工具描述也有一個推論。描述與結構描述在同一時刻被模型讀取，並在回合期間快取於模型的工作上下文。一個寫著「最多回傳 10 筆結果」但伺服器現在回傳 50 筆的描述，是模型會相信的謊言。行為改變時，描述必須在同一個版本中改變，而且理想上伺服器仍應遵守舊契約，直到舊描述從所有進行中的對話中淘汰為止。

還有一個探索層面。如果主機在回合之間重新取得工具清單，模型可能看到與之前不同的介面。當變更是加法式且模型能重新讀取時，這沒問題；當某個工具消失或改變意義時，這就危險。支援動態工具介面的伺服器應把移除視為棄用：繼續列出該工具，在描述中標示為已棄用，被呼叫時回傳清楚的錯誤，讓模型學習而不是猜測。

實務上的規則是：模型是一個緩慢、健忘、從不重讀手冊的用戶端。相容性不只是協定允許什麼，而是進行中的對話能承受什麼。設計變更時，要讓任何單一對話從頭到尾都看到一致的介面，即使底下的伺服器正在演進。

## Key Takeaway

The model is a third party in versioning: it caches the tool surface at the start of a turn, so changes must be additive and descriptions must change in lockstep with behaviour.

## Related Concepts
- Schema Evolution Without Breaking the Model
- The Model's Belief About a Tool Is a Cache That Never Invalidates

## Diagram
```mermaid
flowchart TD
    A[Model reads tool schema] --> B[Model caches tool picture]
    B --> C[Server changes tool surface]
    C --> D[Model sends old shape]
    D --> E{Server response}
    E --> F[Strict reject breaks model]
    E --> G[Silent coerce misleads model]
    C --> H[Additive change keeps old field]
    H --> I[New session sees new schema]
    I --> J[Old field removed safely]
```
