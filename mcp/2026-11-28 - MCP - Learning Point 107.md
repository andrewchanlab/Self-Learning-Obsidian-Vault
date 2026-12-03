---
title: "2026-11-28 - MCP - Learning Point 107"
tags:
  - learning
  - mcp
created: 2026-11-28
---

# The Problem of Provenance: Who Produced This Fact, and Does the Model Know?

## English

When a model answers a question using a tool, the answer is a blend of things from very different sources: the model's own weights, the user's message, the tool's output, and whatever the host injected along the way. From the outside, it all looks like one fluent paragraph. Provenance is the question of where each claim actually came from — and in MCP, it is surprisingly easy to lose. A tool returns a string; the host stuffs it into a tool result content block; the model reads it and paraphrases it back. At no point does the protocol force anyone to record "this sentence came from the inventory database at 14:02, and this sentence came from the model's prior." The result is confabulation that looks like citation.

Why does this matter? Because users act on answers. If a tool said the item is in stock and the model says "yes, we have three left," that is a claim with a source. If the model instead says "yes, we probably have some left," the source is the model's guess. Both sentences are grammatically identical and, to a casual reader, semantically similar. The difference is whether anyone can check. In regulated domains — finance, healthcare, legal — provenance is not a nicety; it is the audit trail. Even outside those domains, provenance is what lets a user decide whether to trust a confident-sounding answer.

MCP gives you a few levers. Tool results can be structured, not just free text: return a JSON object with a `value` field and a `source` field, or include a `retrieved_at` timestamp and a `record_id`. The model may or may not echo those fields faithfully, so the better pattern is to have the host render provenance alongside the answer — a small badge, a footnote, a link to the underlying resource. Resources are especially good for this because a URI is itself a provenance claim: it says "this came from here, and you can go look." A tool that returns a resource reference is implicitly telling the truth about where the data lives.

There is a second, subtler provenance problem: staleness. A tool result is a snapshot. If the model reasons about it for several turns, the underlying world may have moved on. The model has no clock and no memory of when the tool ran unless you tell it. Returning `as_of` timestamps in tool results, and encouraging the host to surface them, turns a silent staleness bug into a visible one. The same applies to version: which schema version produced this record, which server build, which upstream API. A result that cannot be dated cannot be trusted at a distance.

The practical discipline is to treat every tool result as a citation, not a fact. The tool's job is to report what it saw, when, from where, and with what confidence — not to assert truth. The model's job is to reason over citations and be honest about which claims are grounded and which are inferred. The host's job is to render that distinction so the user can see it. Servers that internalize this — that return structured, dated, sourced results even when a plain string would be easier — produce answers that survive scrutiny. Servers that do not produce answers that merely sound right.

## 中文

當模型用工具去答一條問題，個答案其實係混合咗來自極之不同來源嘅嘢：模型自己嘅權重、使用者嘅訊息、工具嘅輸出，仲有主機沿途注入嘅嘢。喺外面睇，全部都似係一段流暢嘅文字。出處（provenance）就係問：每一個講法實際上嚟自邊度——而喺 MCP 入面，呢樣嘢好容易就會唔見咗。工具回傳一個字串；主機將佢塞入工具結果嘅內容區塊；模型讀完再用自己嘅話講返出嚟。喺任何一點，協議都冇強迫任何人記錄「呢句嚟自 14:02 嘅庫存資料庫，嗰句嚟自模型嘅先驗知識」。結果就係一啲睇落好似有引用、實際上係憑空捏造嘅嘢。

點解呢樣嘢重要？因為使用者會根據答案行事。如果工具話件貨有庫存，而模型話「係，我哋仲有三件」，呢個係一個有來源嘅講法。如果模型改為話「係，我哋應該仲有啲」，咁來源就係模型嘅猜測。兩句文法一樣，喺隨便嘅讀者眼中語義亦相近。差別在於有冇人查得到。喺受監管嘅領域——金融、醫療、法律——出處唔係奢侈品，而係審計軌跡。即使喺呢啲領域以外，出處都係俾使用者判斷一個聽落好有信心嘅答案應唔應該信嘅依據。

MCP 提供咗幾個槓桿。工具結果可以係結構化嘅，唔一定係自由文字：回傳一個 JSON 物件，入面有 `value` 欄位同 `source` 欄位，或者加個 `retrieved_at` 時間戳同 `record_id`。模型未必會忠實咁覆述呢啲欄位，所以更好嘅模式係由主機喺答案旁邊渲染出處——一個小標籤、一個腳註、一條指向底層資源嘅連結。資源特別適合做呢件事，因為一個 URI 本身就係一個出處宣告：佢講「呢樣嘢嚟自呢度，你可以去睇」。一個回傳資源引用嘅工具，等於間接講咗資料住喺邊度嘅真話。

仲有第二個更微妙嘅出處問題：過時。一個工具結果係一個快照。如果模型喺之後幾輪都仲喺度推理佢，底下嘅世界可能已經變咗。模型冇時鐘，亦冇記住工具幾時跑過，除非你話俾佢知。喺工具結果入面回傳 `as_of` 時間戳，並鼓勵主機顯示出嚟，就可以將一個無聲嘅過時 bug 變成一個睇得見嘅 bug。版本都一樣：邊個 schema 版本產生呢條記錄、邊個伺服器組建、邊個上游 API。一條冇辦法標明日期嘅結果，喺有距離嘅情況下就冇辦法信。

實際嘅紀律係：將每一個工具結果當成一個引用，而唔係一個事實。工具嘅責任係報告佢幾時、喺邊、用幾大信心見到啲乜——而唔係斷言真理。模型嘅責任係喺引用上面推理，並且誠實咁講明邊啲講法有根據、邊啲係推論出嚟。主機嘅責任係將呢個區別渲染出嚟，等使用者睇得到。將呢樣嘢內化嘅伺服器——即使一個純字串會容易啲，都回傳結構化、有日期、有來源嘅結果——會產生經得起審視嘅答案。唔咁做嘅伺服器，只會產生聽落啱嘅答案。

## Key Takeaway

Treat every tool result as a dated, sourced citation rather than an assertion of fact, and let the host render that provenance so users can tell grounded claims from guesses.

## Related Concepts
- Structured tool output
- Audit trails and observability

## Diagram
```mermaid
flowchart TD
    A[Model Weights] --> E[Blended Answer]
    B[User Message] --> E
    C[Tool Output String] --> E
    D[Host Injected Content] --> E
    C --> F[Structured Fields]
    F --> G[Host Renders Provenance]
    G --> E
    E --> H[User Acts]
```
