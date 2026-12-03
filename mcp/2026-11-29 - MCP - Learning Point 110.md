---
title: "2026-11-29 - MCP - Learning Point 110"
tags:
  - learning
  - mcp
created: 2026-11-29
---

# The Model Is Not the Only Reader: Schemas Consumed by Code, Not Just by LLMs

## English

A tool schema in MCP is usually discussed as prompt material — text the model reads to decide what to call. But the same schema has a second life as machine-readable data. The `inputSchema` field is a JSON Schema document, and JSON Schema is a real specification with validators, code generators, and type inference behind it. That means a well-formed schema can be used to validate arguments before they ever reach your handler, to generate typed client stubs, to produce documentation, and to drive form UIs. A schema that is only good enough to 'read like English' may be a poor schema for all of those other consumers.

Consider what happens when the model emits arguments that violate the schema. A host that validates against `inputSchema` can reject the call locally and return a structured error the model can act on, without ever invoking your server. A host that does not validate will pass garbage through, and your handler must defend itself. Neither behaviour is wrong, but the quality of your schema determines which failure mode you get. Marking a field `required`, giving it a `type`, and constraining it with `enum` or `pattern` turns a vague instruction into an enforceable contract. Leaving everything as an untyped property means every consumer — human, model, or code — has to guess.

There is a real tension here, and it is worth naming. Schemas optimised for the model tend to be short, with descriptive field names and generous descriptions. Schemas optimised for code tend to be precise, with tight types, explicit `required` lists, and `additionalProperties: false` where appropriate. These goals usually align, but not always: a deeply nested object with strict constraints can be harder for a model to fill correctly than a flat set of primitive fields, even though the nested version is more faithful to the underlying data. The practical resolution is to keep the wire schema strict and simple, and move complexity into the handler — accept a flat shape, normalise it internally.

Descriptions deserve separate attention because they serve both audiences at once. A `description` on a property is read by the model as guidance and by a human as documentation. That dual role is why vague descriptions like 'the id' are so costly: they waste the model's attention and tell a developer nothing. A description that states format, units, and an example ('ISO 8601 date, e.g. 2024-03-01') pays off twice.

Finally, remember that schemas evolve. If a client has generated typed stubs from your schema, adding a required field is a breaking change for that client even if the model copes fine. Treating the schema as a published interface — versioned, documented, and changed additively — is the discipline that keeps both audiences happy.

## 中文

MCP 嘅工具 schema，通常被講成提示材料——即係模型用嚟決定叫乜嘢嘅文字。但同一個 schema 有第二重生命，就係作為機器可讀嘅資料。`inputSchema` 欄位係一份 JSON Schema 檔案，而 JSON Schema 係一個真正嘅規範，背後有驗證器、程式碼產生器同型別推斷。即係話，一份寫得靚嘅 schema 可以用嚟喺引數未到你 handler 之前就驗證佢、產生有型別嘅客戶端 stub、產生檔案，同埋驅動表單 UI。一份「讀落似英文就得」嘅 schema，對呢啲其他消費者嚟講可能好差。

諗嚇當模型發出違反 schema 嘅引數會點。一個會對照 `inputSchema` 驗證嘅宿主，可以喺本地拒絕個呼叫，回傳一個模型可以據此行動嘅結構化錯誤，完全唔會叫到你嘅伺服器。一個唔驗證嘅宿主就會將垃圾嘢照傳，你嘅 handler 就要自己防守。兩種行為都冇錯，但你 schema 嘅質素決定你會遇到邊種失敗模式。將欄位標做 `required`、畀佢一個 `type`、用 `enum` 或 `pattern` 約束佢，就將一句含糊嘅指示變成可強制執行嘅契約。全部留做無型別嘅屬性，就等於要每個消費者——人、模型、或者程式碼——自己去估。

呢度有個真實嘅張力，值得講清楚。為模型最佳化嘅 schema 傾向簡短，欄位名有描述性，描述慷慨。為程式碼最佳化嘅 schema 傾向精確，型別收緊、`required` 清單明確、適當時候用 `additionalProperties: false`。呢兩個目標通常一致，但唔一定：一個深層巢狀、約束嚴格嘅物件，對模型嚟講可能比一組扁平嘅原始欄位更難填得啱，即使巢狀版本更忠實反映底層資料。實際嘅解法係保持 wire schema 嚴格而簡單，將複雜性搬入 handler——接受扁平形狀，內部再正規化。

描述值得分開講，因為佢同時服務兩個受眾。屬性上嘅 `description` 會被模型當作指引嚟讀，亦會被人當作文件嚟讀。呢個雙重角色，正正解釋咗點解「個 id」呢類含糊描述咁貴：佢浪費模型嘅注意力，又乜都冇話畀開發者知。一個講明格式、單位同例子嘅描述（例如「ISO 8601 日期，例：2024-03-01」）會得到雙重回報。

最後，記住 schema 會演變。如果客戶端已經由你嘅 schema 產生咗有型別嘅 stub，加一個 required 欄位對嗰個客戶端就係破壞性變更，即使模型應付得嚟。將 schema 當作已釋出嘅介面——有版本、有檔案、只做加法式改動——就係令兩個受眾都開心嘅紀律。

## Key Takeaway

An MCP tool schema is read by two audiences — the model as prose and code as a JSON Schema contract — so write it strict enough to validate and clear enough to prompt.

## Related Concepts
- JSON Schema validation
- inputSchema contract

## Diagram
```mermaid
flowchart TD
    A[Tool Schema inputSchema] --> B[Model Reader]
    A --> C[Code Reader]
    B --> D[Model Picks Tool]
    C --> E[Validator Checks Args]
    E --> F{Args Valid}
    F -->|yes| G[Handler Runs]
    F -->|no| H[Structured Error Returned]
```
