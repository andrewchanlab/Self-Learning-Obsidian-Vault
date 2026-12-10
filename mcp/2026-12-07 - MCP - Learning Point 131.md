---
title: "2026-12-07 - MCP - Learning Point 131"
tags:
  - learning
  - mcp
created: 2026-12-07
---

# Epistemic Hygiene: Helping the Model Distinguish What It Knows From What It Was Told

## English

Epistemology is the study of knowledge — what it means to know something, and how belief differs from justified belief. An AI model driving MCP tools faces an epistemological problem every turn: it holds knowledge from its training, facts from the conversation, claims from tool results, and inferences it made itself, all mixed in one context window with no labels. When a tool result contradicts the model's prior belief, the model has to decide which to trust. When two tools disagree, it has to decide which is authoritative. These are not philosophical curiosities — they are the source of a large fraction of real-world tool-use errors.

A concrete example: a `get_user` tool returns a record saying a user's plan is 'pro'. Earlier in the conversation, the user said 'I'm on the free tier'. The model now has two conflicting claims with no built-in way to rank them. In practice, models tend to weight whichever arrived most recently or was stated most confidently, which is not a principled rule. A well-designed server can help by making its outputs carry provenance: including a `source` field, a timestamp, or an explicit note like 'authoritative — read from the billing database at 14:02 UTC'. That metadata costs a few tokens and dramatically reduces the chance the model treats a stale cache as ground truth.

Another pattern is the 'unknown' problem. A tool that returns an empty list is ambiguous: does it mean 'there are no results' or 'I could not find any' or 'the query was malformed but I did not want to error'? These are three different epistemic states and the model will conflate them. A tool that returns `{results: [], reason: 'no_match'}` versus `{results: [], reason: 'index_unavailable'}` lets the model react correctly — the first is a fact about the world, the second is a fact about the tool. Designing tools so that the epistemic status of the answer is explicit, rather than implied, is one of the highest-leverage things a server author can do.

There is also the softer problem of confidence. A search tool that returns ten results with no relevance scores forces the model to guess which is best; a tool that returns scores lets it reason about strength of evidence. A database tool that returns a single row versus ten thousand rows tells the model very different things about whether it asked a good question. None of this requires the model to be smarter — it requires the server to hand over not just the answer but the shape of the answer's reliability, so the model's next step is grounded in what it actually knows.

The host also plays a role, though an invisible one. Some hosts inject system-level guidance telling the model how to treat tool results — as authoritative, as advisory, as untrusted user content. The model never sees this framing as a separate message; it just arrives as part of the context. This means the same server, returning the same result, can be treated as gospel under one host and as a suggestion under another. If your tool's correctness depends on the model trusting it absolutely, you cannot rely on that trust arriving by default — you have to build the case into the result itself.

## 中文

知識論（epistemology）研究的是知識本身——什麼叫做「知道」，以及信念與有依據的信念之間有何差別。一個驅動 MCP 工具的 AI 模型，每一輪都面對一個知識論難題：它同時握有訓練得來的知識、對話裡的事實、工具結果的宣稱，以及自己推論出來的結論，全部混在同一個上下文視窗裡，沒有任何標籤。當工具結果與模型原本的信念衝突，模型得決定信哪一個；當兩個工具互相矛盾，它得決定誰有權威。這些不是哲學上的好奇，而是真實世界工具使用錯誤的一大部分來源。

舉個具體例子：`get_user` 工具回傳一筆紀錄，說使用者的方案是「pro」。但對話稍早，使用者說過「我是免費方案」。模型現在有兩個互相衝突的宣稱，卻沒有內建的方法替它們排序。實務上，模型傾向於相信比較晚出現的、或講得比較肯定的那一個，而這不是什麼有原則的規則。設計良好的伺服器可以幫忙，讓輸出帶有出處（provenance）：加一個 `source` 欄位、一個時間戳，或一句明確的註記，例如「權威來源——於 14:02 UTC 從帳務資料庫讀取」。這些中介資料只花幾個 token，卻能大幅降低模型把過期快取當成事實的機率。

另一種模式是「未知」問題。一個回傳空清單的工具是曖昧的：它是指「沒有結果」、還是「我找不到」、還是「查詢格式錯誤但我不想報錯」？這是三種不同的知識狀態，而模型會把它們混為一談。若工具回傳 `{results: [], reason: 'no_match'}` 與 `{results: [], reason: 'index_unavailable'}`，模型就能正確反應——前者是關於世界的事實，後者是關於工具的事實。把答案的知識地位明確表達出來、而不是留給暗示，是伺服器作者能做的最高槓桿設計之一。

還有比較軟性的信心問題。一個搜尋工具回傳十筆結果卻沒有相關度分數，等於逼模型去猜哪一筆最好；有分數的話，模型就能推理證據的強弱。一個資料庫工具回傳一列、還是回傳一萬列，對模型傳達的訊息截然不同——它到底問了一個好問題沒有。這些都不需要模型變聰明，只需要伺服器在交出答案的同時，也交出這個答案可靠程度的形狀，讓模型的下一步真正建立在它「知道」的事情上。

主機也扮演一個角色，雖然是看不見的角色。有些主機會注入系統層級的指示，告訴模型該如何看待工具結果——當成權威、當成參考、還是當成不可信的使用者內容。模型不會看到這段框架是一個獨立訊息，它就這樣混進上下文裡。這意味著同一個伺服器、回傳同樣的結果，在某個主機下被當成聖旨，在另一個主機下卻只被當成建議。如果你的工具的正確性依賴模型無條件信任它，你不能指望這份信任會預設出現——你得把理由直接蓋進結果本身。

## Key Takeaway

Servers should make the epistemic status of every answer explicit — its source, its freshness, and whether 'empty' means 'nothing exists' or 'I could not tell' — because the model has no other way to rank competing claims.

## Related Concepts
- The Problem of Provenance
- Error Taxonomies

## Diagram
```mermaid
flowchart TD
    A[Model Context Window] --> B[Training Knowledge]
    A --> C[Conversation Facts]
    A --> D[Tool Results]
    A --> E[Own Inferences]
    D --> F[Provenance Metadata]
    D --> G[Explicit Reason Codes]
    F --> H[Correct Trust Decision]
    G --> H
```
