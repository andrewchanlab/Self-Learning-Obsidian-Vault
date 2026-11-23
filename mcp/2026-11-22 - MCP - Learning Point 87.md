---
title: "2026-11-22 - MCP - Learning Point 87"
tags:
  - learning
  - mcp
created: 2026-11-22
---

# The Protocol Is the Product: Why Your Server's Behaviour Matters More Than Its Features

## English

When people build an MCP server, they tend to think in features: it can search, it can create, it can update, it can delete. But from the model's point of view, a server is not a feature list — it is a sequence of interactions it will have with an opaque box. What the model experiences is the protocol: the order in which things happen, the shape of what comes back, and how the box behaves when things go wrong. Two servers with identical feature lists can feel completely different to use, and the difference is almost entirely protocol behaviour rather than capability.

Consider a concrete example. Server A's `create_ticket` returns the full ticket object on success and throws a generic error on failure. Server B's `create_ticket` returns a small acknowledgement with the new ticket ID, includes a `dedupe_key` in the input schema so retries are safe, and on failure returns a structured error that distinguishes validation failure from rate limiting from upstream outage. Feature-wise they are identical. In practice, Server A causes the model to retry blindly on timeouts and create duplicate tickets; Server B lets the model back off, fix the input, or give up gracefully. The protocol behaviour is the product.

The same principle applies to read paths. A `get_document` tool that returns the whole document every time is feature-equivalent to one that returns a summary plus a `fetch_section` companion tool, but the second one lets the model control its own context budget. The model cannot ask for less if the server only offers more. Designing a server well means thinking about the smallest useful unit of interaction, not the largest convenient one, because the model pays for every token it receives and cannot un-receive it.

There is also a temporal dimension to protocol behaviour. Does the server behave the same on the first call as on the hundredth? Does it return results in a stable order, so the model can reason about diffs? Does it emit notifications when underlying data changes, or does it silently go stale? These are not features in any marketing sense, but they determine whether the model can build a stable mental model of the server across a long conversation. A server that shuffles its output ordering for no reason is functionally harder to use than one that does not, even though no feature was added or removed.

The practical implication is that MCP server design should be reviewed the way you would review a public API, with attention to error contracts, idempotency, output stability, and the smallest useful unit of interaction. Features are what you can do; protocol behaviour is what it feels like to work with you. For a server whose only user is a language model, the second one is what actually determines whether the tools get used correctly.

## 中文

好多人起 MCP server 嘅時候，會用「功能」嚟思考：佢識搜尋、識建立、識更新、識刪除。但喺模型角度，一個 server 唔係一張功能清單——佢係一連串同一個黑盒嘅互動。模型體驗到嘅係協議：事情發生嘅次序、返嚟嘅嘢嘅形狀、以及出錯嗰陣個盒點反應。兩個功能清單一模一樣嘅 server，用起上嚟可以完全唔同，而箇中差別幾乎全部係協議行為，唔係能力。

舉個具體例子。Server A 嘅 `create_ticket` 成功時返成張 ticket 物件，失敗時丟一個籠統錯誤。Server B 嘅 `create_ticket` 成功時返一個細細嘅確認加新 ticket ID，輸入 schema 入面有個 `dedupe_key` 令重試安全，失敗時返結構化錯誤，區分驗證失敗、限流、上游故障。功能上佢哋一模一樣。但實際上，Server A 會令模型喺逾時時盲目重試、開重複 ticket；Server B 就令模型可以退避、修正輸入、或者有尊嚴咁放棄。協議行為就係產品本身。

同一原則適用於讀取路徑。一個 `get_document` 每次都返成份檔案，同一個返摘要、再加一個 `fetch_section` 伴隨工具嘅版本，功能上等價；但第二個版本令模型可以控制自己嘅 context 預算。如果 server 只提供「更多」，模型就冇得要求「更少」。設計得好嘅 server，係去思考最細嘅有用互動單位，而唔係最大嘅方便單位，因為模型為佢收到嘅每一個 token 找數，而且收咗就收唔返。

協議行為仲有一個時間維度。Server 喺第一次呼叫同第一百次呼叫嘅行為係咪一樣？佢返結果嘅次序穩唔穩定，令模型可以推理差異？底層資料變咗，佢會唔會發通知，定係靜靜雞過時？呢啲喺任何市場學意義上都唔係功能，但佢哋決定咗模型能唔能夠喺一段長對話入面，對個 server 建立穩定嘅心智模型。一個無緣無故打亂輸出次序嘅 server，用起上嚟實質上難過一個唔會咁做嘅 server，即使冇加過或者減過任何功能。

實際含意係：MCP server 設計應該用審視公開 API 嘅方式去審視，注重錯誤契約、冪等性、輸出穩定性、以及最細嘅有用互動單位。功能係你識做啲乜；協議行為係同你合作起上嚟係咩感覺。對於一個唯一使用者係語言模型嘅 server，第二樣嘢才真正決定啲工具有冇被正確咁用。

## Key Takeaway

For a server whose only user is a language model, protocol behaviour — error contracts, idempotency, output stability, smallest useful unit — determines whether the tools get used correctly, far more than the feature list does.

## Related Concepts
- Error contracts
- Smallest useful unit of interaction

## Diagram
```mermaid
flowchart TD
    A[Builder Thinks Features] --> B[Server A Generic Behaviour]
    A --> C[Server B Protocol Behaviour]
    B --> D[Model Retries Blindly]
    D --> E[Duplicate Tickets]
    C --> F[Model Backs Off Or Fixes Input]
    F --> G[Safe Graceful Outcome]
    H[Model Experiences Protocol] --> B
    H --> C
```
