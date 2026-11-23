---
title: "2026-11-20 - MCP - Learning Point 79"
tags:
  - learning
  - mcp
created: 2026-11-20
---

# The Tool Surface Is a Public Interface: Treating MCP Servers Like APIs You Do Not Own

## English

Most engineers instinctively treat an MCP server the way they treat a private script: rename a tool, tweak a parameter, and nobody notices. That instinct is wrong, because an MCP server's tool surface is consumed by an entity that cannot read your changelog. The model sees a tool name, a description, and a JSON Schema, and it forms a behavioural expectation from those three things alone. When you rename `search_docs` to `query_knowledge_base`, every host that has cached the old surface, every prompt that says "use search_docs first", and every golden conversation in a regression suite silently breaks. The model does not raise a compile error; it simply picks a different tool, or hallucinates a call to one that no longer exists, and the failure surfaces as a vague quality regression rather than a stack trace.

The practical consequence is that you should apply the same discipline to a tool surface that you would apply to a published REST API: additive changes are cheap, subtractive or renaming changes are expensive. Adding an optional parameter with a sensible default is nearly free, because the model's existing call pattern still validates. Adding a new tool is free, though it does consume context budget and may dilute selection accuracy. Removing a tool, renaming it, or making a previously optional parameter required are all breaking changes from the model's point of view, even though no code imports them.

There is a second audience problem: unlike a REST client, the model has no type system enforcing the contract. A JSON Schema with `additionalProperties: false` will be respected most of the time, but the model can and does emit arguments that violate the schema, especially for deeply nested objects. Your server must therefore treat schema validation as a first line of defence rather than a guarantee, and return a structured error that tells the model what it did wrong in language it can act on. A server that crashes on a malformed argument is a server that takes down the whole conversation.

A useful mental model is versioning by addition. Keep old tool names alive as thin aliases that forward to the new implementation, and mark them deprecated in the description text rather than deleting them. Descriptions are read by the model, so a sentence like "prefer `query_knowledge_base`; this alias exists for compatibility" actually influences selection. Ship the alias for a release cycle, watch whether the model still calls it, and only then remove it. This mirrors how human-facing APIs deprecate endpoints, but with the twist that your "client" learns from prose.

Finally, document the surface as a contract with a stability promise. A short changelog entry that says "tool X renamed, alias retained until version N" costs almost nothing and saves hours of debugging when a host's behaviour shifts after an upgrade. The deepest lesson is that in MCP, the interface is not the code — it is the text and schema the model reads, and that text deserves the same care as a public API specification.

## 中文

大部分工程師會憑直覺把 MCP 伺服器當成私人腳本看待：改個工具名、調一下參數，覺得沒有人會發現。這種直覺是錯的，因為 MCP 伺服器的工具表面，是由一個根本讀不到你 changelog 的實體所消費。模型只看到工具名稱、描述和一份 JSON Schema，就憑這三樣東西建立行為預期。當你把 `search_docs` 改名為 `query_knowledge_base`，所有快取了舊表面的 host、所有寫著「先用 search_docs」的提示詞、以及回歸測試裡每一段 golden conversation 都會靜靜地壞掉。模型不會拋出編譯錯誤，它只會改揀另一個工具，或者幻想呼叫一個已經不存在的工具，於是故障以一種模糊的質素下降形式出現，而不是一份 stack trace。

實際的後果是：你應該用對待已發佈 REST API 的同樣紀律，去對待工具表面——新增式改動便宜，刪除或改名則非常昂貴。加一個有合理預設值的可選參數幾乎免費，因為模型原有的呼叫模式仍然能通過驗證。加一個新工具也是免費的，雖然它會消耗 context 預算，也可能稀釋選擇準確度。刪除工具、改名、或者把原本可選的參數變成必填，從模型的角度看全部都是破壞性變更，即使根本沒有任何程式碼 import 過它們。

還有第二個受眾問題：與 REST 客戶端不同，模型背後沒有型別系統去強制執行合約。一份寫了 `additionalProperties: false` 的 JSON Schema 大多數時候會被遵守，但模型確實會、也經常會送出違反 schema 的參數，尤其是面對深層嵌套的物件。所以你的伺服器必須把 schema 驗證當成第一道防線，而不是保證，並且回傳一個結構化錯誤，用模型能夠據以行動的語言告訴它錯在哪裡。一個遇到格式錯誤參數就崩潰的伺服器，就是一個會拖垮整段對話的伺服器。

一個有用的心智模型是「以新增來做版本控制」。把舊工具名保留為薄薄的別名，轉發到新實作，並在描述文字裡標記為已棄用，而不是直接刪除。描述是模型會讀的，所以一句「優先用 `query_knowledge_base`；此別名僅為相容而存在」真的會影響選擇。讓別名存活一個發佈週期，觀察模型是否仍然呼叫它，然後才移除。這跟人類面向的 API 如何棄用端點如出一轍，只是多了個轉折：你的「客戶端」是從散文裡學習的。

最後，把工具表面記錄成一份帶穩定性承諾的合約。一句簡短的 changelog——「工具 X 已改名，別名保留至版本 N」——幾乎零成本，卻能在升級後 host 行為改變時省下幾小時的除錯。最深刻的教訓是：在 MCP 裡，介面不是程式碼，而是模型所讀到的文字和 schema，而那些文字值得你用對待公開 API 規格一樣的用心。

## Key Takeaway

An MCP tool surface is a public interface read by a client that cannot read your changelog, so version it by addition and treat renames and removals as breaking changes.

## Related Concepts
- Schema Evolution Without Breaking the Model
- Tool Descriptions as Prompt Engineering

## Diagram
```mermaid
flowchart TD
    A[Engineer edits tool surface] --> B[Model sees name description schema]
    B --> C[Model forms behavioural expectation]
    C --> D{Change type}
    D -->|Additive| E[Model call pattern still validates]
    D -->|Breaking| F[Model picks wrong tool or hallucinates]
    F --> G[Vague quality regression]
    E --> H[Safe cheap change]
    G --> I[Server validates schema as guard]
```
