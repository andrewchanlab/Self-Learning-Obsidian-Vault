---
title: "2026-11-22 - MCP - Learning Point 85"
tags:
  - learning
  - mcp
created: 2026-11-22
---

# The Server as an Oracle: Designing Tools That Answer Questions Rather Than Take Orders

## English

Most MCP tool discussions assume a verb-shaped tool: something that does a thing, like creating a ticket or sending an email. But a large share of genuinely useful servers are closer to oracles: they answer questions. A search index, a metrics store, a documentation lookup, a database query endpoint. The design pressure on an oracle tool is completely different from the design pressure on an action tool. An action tool is judged by whether it did the right thing exactly once. An oracle tool is judged by whether the answer it returned was the answer the model needed, in a shape the model could actually reason over.

The first consequence is that the input schema of an oracle is a query language, and query languages are dangerous to expose raw. If you hand the model a tool that accepts arbitrary SQL, you have handed it a tool that can be slow, expensive, or destructive depending on the string it generates. The usual mitigation is to narrow the surface: instead of `run_sql(sql)`, expose `search_orders(customer_id, status, since)` and let the server translate that into whatever it needs internally. This is the same instinct behind prepared statements: the caller supplies values, the server controls the shape of the operation.

The second consequence is that the output contract of an oracle matters more than its input contract. A search tool that returns a single giant blob forces the model to parse it in its head, which is exactly the kind of work models are worst at. A search tool that returns a small array of typed records with stable field names lets the model reason about each field separately. If the underlying system returns more than fits, the server should be the one deciding what to trim, summarise, or paginate, because the server knows the domain and the model does not.

A third design lever specific to oracles is precision versus recall. An action tool either succeeds or fails. An oracle tool can succeed while being useless, because it returned a technically correct answer to a slightly wrong question. Good oracle tools often expose a `strict` or `exact` flag, or return a confidence signal, or return the query they actually executed alongside the results. That last one is quietly powerful: if the server echoes back the interpreted query, the model can notice it was misunderstood and retry with a different phrasing rather than concluding the data does not exist.

Finally, oracles are where caching earns its keep. Because oracle calls are usually read-only and often repeated across a conversation, a server can memoise within a session and return identical results for identical queries. That is safe in a way that caching actions never is. The design lesson is simple: decide early whether your server is an oracle or an actor, because almost every other choice — schema shape, output size, caching, retry semantics — falls out of that one decision.

## 中文

大部分關於 MCP 工具的討論，都假設工具是「動詞形」的：它做一件事，例如開張單、寄封電郵。但其實有大量真正有用的伺服器，更接近「神諭」（oracle）——它們回答問題。搜尋索引、指標資料庫、文件查詢、資料庫查詢端點，全都屬於這一類。神諭型工具的設計壓力，同動作型工具完全唔同。動作型工具係用「有冇啱啱好做啱一次」嚟衡量；神諭型工具就係用「佢返嘅答案係唔係模型真正需要嘅答案、而且係模型可以真正推理得到嘅形狀」嚟衡量。

第一個後果係：神諭嘅輸入 schema 本質上就係一種查詢語言，而查詢語言直接裸露係危險嘅。如果你畀個工具接受任意 SQL，你就等於畀咗個工具佢，佢生成咩字串就決定咗個操作有幾慢、幾貴、甚至幾破壞性。慣常嘅紓緩方法係收窄表面：唔好出 `run_sql(sql)`，而係出 `search_orders(customer_id, status, since)`，再由伺服器內部翻譯成佢需要嘅嘢。呢個同 prepared statement 係同一個直覺：呼叫方提供數值，伺服器控制操作嘅形狀。

第二個後果係：神諭嘅輸出契約比輸入契約更重要。一個搜尋工具如果返一大嚿 blob，就等於逼模型喺腦入面自己解析，而呢種工作正正係模型最弱嘅一環。相反，如果佢返一個細細嘅、有型別嘅記錄陣列，欄位名穩定，模型就可以逐個欄位分開推理。如果底層系統返嘅嘢多到放唔落，應該由伺服器決定點樣裁剪、摘要、或者分頁，因為伺服器識個領域，模型唔識。

第三個神諭獨有嘅設計槓桿，係精確度同召回率之間嘅取捨。動作型工具一係成功一係失敗；神諭型工具可以「成功」但完全冇用，因為佢對一個稍微錯咗嘅問題，返咗個技術上正確嘅答案。好嘅神諭工具通常會提供 `strict` 或 `exact` 旗標、或者返一個信心訊號、或者連同結果一齊返佢實際執行咗嘅查詢。最後呢一招威力好隱晦：如果伺服器回報佢點理解條查詢，模型就可以發現自己畀人誤解，然後換個講法再試，而唔係一口咬定啲資料唔存在。

最後，神諭正正係快取最抵用嘅地方。因為神諭呼叫通常係唯讀，而且喺同一個對話入面經常重複，伺服器可以喺 session 內做 memoisation，同一個查詢返同一個結果。呢種做法安全過快取動作好多。設計教訓好簡單：早啲決定你嘅伺服器係神諭定係演員，因為之後幾乎所有選擇——schema 形狀、輸出大小、快取、重試語意——都係由呢一個決定推導出嚟。

## Key Takeaway

Decide early whether your server is an oracle or an actor; schema shape, output size, caching, and retry semantics all follow from that choice.

## Related Concepts
- Query surface narrowing
- Read-only caching semantics

## Diagram
```mermaid
flowchart TD
    A[Oracle Tool Request] --> B[Input Schema]
    B --> C[Narrow Query Surface]
    C --> D[Server Translates Internally]
    D --> E[Backend System]
    E --> F[Output Contract]
    F --> G[Typed Records]
    F --> H[Server Trims Summarises Paginates]
    G --> I[Model Reasons Per Field]
    H --> I
```
