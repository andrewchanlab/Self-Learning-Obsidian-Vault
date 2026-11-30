---
title: "2026-12-01 - MCP - Learning Point 100"
tags:
  - learning
  - mcp
created: 2026-12-01
---

# Schema Fidelity: When the Server's Description and Its Behaviour Disagree

## English

Every MCP tool declares an input schema, usually JSON Schema, and the host turns that schema into text the model reads before deciding whether to call the tool. The schema is a promise: if the model supplies arguments matching it, the call should succeed. The interesting failures happen when the promise is a lie — the schema says a field is a string, but the server only accepts lowercase; the schema marks a parameter optional, but the server errors out when it is missing; the schema says nothing about a maximum length, but the server truncates silently at 200 characters. From the model's point of view, this is indistinguishable from randomness. It followed the contract and got punished.

Think of it like a form at a government office. The form says 'Name (optional)'. You leave it blank. The clerk rejects your application because the name is required. You had no way to know. The form was the only information you had, and it was wrong. In MCP, the model has even less recourse than a human — it cannot ask the clerk what they meant, it can only try again with different arguments and hope.

Schema fidelity means the schema is not just a type declaration but an honest description of what the server will actually do. If a field must match a regex, encode the regex in the schema. If a value must come from an enum, list the enum. If a number must be positive, set a minimum. If a field is genuinely optional but behaves differently when absent, say so in the description string, because the model reads those too. The schema is the only documentation the model is guaranteed to see.

There is a subtle trade-off. Richer schemas cost tokens — every constraint, description, and example is text the model must read before it can act. A schema with twenty fields and detailed descriptions might cost hundreds of tokens on every turn. The temptation is to strip it down. But a stripped schema pushes the model toward guessing, and guessing produces failed calls, and failed calls cost more tokens than the schema ever would. The right balance is usually to be precise about constraints that matter and terse about everything else.

The deeper lesson is that schema drift is a form of protocol violation even when nothing throws an error. A server can be technically compliant — it speaks JSON-RPC, it returns well-formed results — while quietly breaking the contract its schema declares. Hosts cannot detect this automatically; only the model's repeated failures reveal it. Treat schema and behaviour as a single artefact that must be tested together, the same way you would test an API's documentation against its responses.

## 中文

每一個 MCP 工具都會宣告一份輸入 schema，通常係 JSON Schema，而 host 會將呢份 schema 轉成文字，等模型喺決定要唔要呼叫個工具之前先讀一次。Schema 係一個承諾：只要模型提供符合 schema 嘅參數，個呼叫就應該成功。真正有趣嘅失敗，係當呢個承諾係大話嘅時候 —— schema 話個欄位係字串，但伺服器只接受細楷；schema 標明某個參數係可選，但冇填嘅時候伺服器就報錯；schema 冇提過長度上限，但伺服器喺 200 個字之後靜靜雞截斷。喺模型嘅角度睇，呢啲同隨機冇分別。佢明明跟足合約，結果都係被罰。

你可以想像成去政府部門填表。張表寫住「姓名（可選）」。你留空。職員就話你知姓名係必填，所以唔收你份申請。你根本冇辦法知道。張表係你唯一有嘅資訊，而佢係錯嘅。喺 MCP 入面，模型比人類更加冇辦法 —— 佢唔可以問職員到底想點，佢只可以換個參數再試一次，然後望天打卦。

Schema fidelity 嘅意思係：schema 唔止係一個型別宣告，而係一份誠實描述伺服器實際會做咩嘅文件。如果某個欄位一定要符合某個 regex，就將個 regex 寫入 schema。如果某個值一定要嚟自一個 enum，就列出個 enum。如果某個數字一定要係正數，就設 minimum。如果某個欄位真係可選、但缺席嗰陣行為會唔同，就要喺 description 字串入面講清楚，因為模型連嗰啲字都會讀。Schema 係模型保證會睇到嘅唯一文件。

呢度有個微妙嘅取捨。Schema 越豐富，用嘅 token 就越多 —— 每個限制、每個描述、每個例子，都係模型喺行動之前要讀嘅文字。一個有二十個欄位、描述又詳細嘅 schema，可能每一輪都要花幾百個 token。好自然就會想精簡佢。但精簡咗嘅 schema 會推模型去估，估就會產生失敗嘅呼叫，而失敗嘅呼叫所花嘅 token 比原本嗰份 schema 多好多。正確嘅平衡通常係：對真正重要嘅限制要精確，對其他嘢就要簡潔。

更深一層嘅教訓係：schema drift 其實係一種協議違規，即使冇任何錯誤被拋出。一個伺服器可以技術上完全合規 —— 佢講 JSON-RPC、佢回傳格式正確嘅結果 —— 但同時靜靜雞違反佢 schema 所宣告嘅合約。Host 冇辦法自動偵測到呢樣嘢；只有模型反覆失敗先會揭示出嚟。所以要將 schema 同行為當成同一件 artefact 一齊測試，就好似你測試一個 API 嘅文件同佢實際回應有冇對上一樣。

## Key Takeaway

A tool's schema is a contract the model trusts; if behaviour and schema disagree, the model has no way to tell and will fail in ways that look like bad luck.

## Related Concepts
- How MCP Servers Describe Themselves: Schemas as the Contract
- The Two Audiences of Every Tool Schema

## Diagram
```mermaid
flowchart TD
    A[Tool declares input schema] --> B[Host renders schema as text]
    B --> C[Model reads schema promise]
    C --> D[Model supplies matching arguments]
    D --> E[Server validates actual behaviour]
    E --> F[Schema and behaviour agree call succeeds]
    E --> G[Schema and behaviour disagree call fails]
    G --> H[Model retries blindly without recourse]
```
