---
title: "2026-12-13 - MCP - Learning Point 148"
tags:
  - learning
  - mcp
created: 2026-12-13
---

# The Dependency Inversion Problem: When Your Tool Surface Assumes a Smarter Model

## English

Every tool description, schema, and error message you write is implicitly a bet about what the model reading it already knows. A schema that says `query: string` with the description "the query" assumes the model will infer the grammar, the dialect, and the shape of a valid answer from context. That assumption holds for a strong model and collapses for a weaker one, or for the same model on a harder day. This is dependency inversion in the ordinary software sense: your server's usability depends on an interface (the model) it does not control and cannot version against. When you write a tool, you are writing against an unspecified, moving target.

Concretely, imagine a tool called `search` that takes `{q: string, limit: number}`. A capable model will pass a natural-language query and a sensible limit. A less capable one may pass JSON-as-a-string, omit `limit`, or invent a `filter` field. The schema did not change; the model did. Your server's error messages are the only lever you have, and if they say "invalid input" the weaker model has learned nothing. If they say "limit must be an integer between 1 and 100; you sent the string 'ten'", the model can repair.

The practical discipline is to treat your tool surface as if it will be consumed by the least capable plausible reader, while still being pleasant for the most capable. That means: required fields that are actually required, examples in descriptions, enums instead of free strings where the space is small, and error payloads that quote the offending value and the acceptable range. It also means not relying on the model to chain three inferences in a row when one explicit sentence in the description would do the work.

There is a second-order effect worth noticing. When you make a tool more forgiving of weak models, you often make it more verbose for strong ones, which costs tokens on every turn. The trade-off is real and there is no universal answer: a tool used once per session can afford a long description; a tool called fifty times needs to be terse. The point is to make the choice deliberately rather than discovering it when a weaker host connects.

The healthy mental model is that your server has many clients, and the model is just one of them, and the least predictable one. Design the contract so that a reader who is diligent but not brilliant can succeed, and let the brilliant ones benefit from the speed of a tight schema. If your tool only works when the model is at its best, you have not built a tool; you have built a demo.

## 中文

你寫的每一個工具描述、schema 同錯誤訊息，其實都係一個賭注：賭讀佢嘅模型已經知道啲乜。一個 schema 寫住 `query: string`，描述就係「the query」，即係假設模型會由上下文推斷出語法、方言同合法答案嘅形狀。呢個假設對強模型成立，對弱模型就即刻散，甚至同一個模型狀態差啲嘅時候都會失手。呢個就係一般軟件工程講嘅依賴反轉：你個 server 嘅可用性，依賴一個你控制唔到、又唔可以對佢做版本管理嘅介面（即係模型）。你寫工具嘅時候，其實係對住一個無規格、會移動嘅目標寫嘢。

具體啲講，想像有個叫 `search` 嘅工具，收 `{q: string, limit: number}`。能力強嘅模型會傳一句自然語言查詢同一個合理嘅 limit。能力弱啲嘅，可能會傳一串 JSON 字串、漏咗 `limit`、或者自己發明一個 `filter` 欄位。Schema 冇變，變嘅係模型。你手上唯一嘅槓桿就係錯誤訊息：如果佢只寫「invalid input」，弱模型學唔到任何嘢；如果佢寫「limit 必須係 1 到 100 之間嘅整數；你傳咗字串 'ten'」，模型就有辦法自我修正。

實際嘅紀律，係當你個工具表面會俾「最弱但仲算合理」嘅讀者用，同時又要對最強嘅讀者保持順手。意思係：必填欄位就真係必填、描述入面放例子、欄位空間細就用 enum 而唔係自由字串、錯誤 payload 要引述出錯嘅值同可接受範圍。亦都意味住：唔好叫模型連續做三個推論，如果描述入面加一句明確嘅話就搞掂。

仲有個二階效應值得留意。當你令個工具對弱模型更寬容，通常就會令佢對強模型更囉唆，而每個回合都要俾 token。呢個取捨係真實存在，冇放諸四海皆準嘅答案：一個 session 只用一次嘅工具，可以承受長描述；一個會被叫五十次嘅工具，就要精簡。重點係你要有意識咁揀，而唔係等到有弱啲嘅 host 連上嚟先發現。

健康嘅心智模型係：你個 server 有好多 client，模型只係其中一個，而且係最難預測嗰個。把合約設計成一個勤力但唔天才嘅讀者都搞得掂，再讓天才讀者享受緊湊 schema 嘅速度。如果你個工具只有在模型狀態最好嘅時候才work，你唔係起咗個工具，你係起咗個 demo。

## Key Takeaway

Design your tool surface for the least capable plausible reader, because the model is the one dependency you cannot pin.

## Related Concepts
- Schema as contract
- Tool descriptions as prompt engineering

## Diagram
```mermaid
flowchart TD
    A[Tool surface written] --> B[Assumes model knowledge]
    B --> C[Strong model succeeds]
    B --> D[Weak model guesses]
    D --> E[Malformed input sent]
    E --> F[Vague error returned]
    F --> G[No repair possible]
    E --> H[Explicit error returned]
    H --> I[Model repairs input]
```
