---
title: "2026-12-12 - MCP - Learning Point 145"
tags:
  - learning
  - mcp
created: 2026-12-12
---

# Tool Result Ordering and the Model's Reading Order

## English

When a single model turn fans out into several tool calls, the results come back as separate messages in the conversation. The host decides in what order to append them, and that order is not neutral: the model reads the transcript top to bottom, and later text tends to dominate earlier text in what it attends to. Imagine a turn where the model asks a database tool for a user's account status and a policy tool for the rules governing that account. If the policy text lands first and the account status lands second, the model is more likely to reason from the concrete fact toward the rule. If the order is reversed, it may anchor on the rule and misread the fact as an exception. Nothing in the protocol mandates a particular ordering; the JSON-RPC responses carry IDs, and the host is free to interleave or batch them however it likes. That freedom is a design responsibility.

A useful mental model is that the tool results form a short document the model reads once, cold, with no memory of writing it. Documents have structure: headings before detail, definitions before use, the general before the specific. Hosts that care about this often sort results by a dependency graph — results that other results refer to go first. A search result that names an identifier should precede the lookup that resolves that identifier, otherwise the model sees a resolved value with no visible reason for it. This is not about correctness in the protocol sense; both orders are valid JSON-RPC. It is about how a reader with limited attention will interpret a sequence of facts.

There is also a size dimension. If one tool returns a large blob and another returns a short status flag, putting the blob first pushes the flag deep into the context where it competes with everything else for attention. Putting the short, decision-relevant result last gives it recency. Some hosts exploit this deliberately: cheap summary results are placed at the end so the model's next token is conditioned on the conclusion rather than on the raw data. Others do the opposite, front-loading the evidence so the model can reason forward. Neither is universally right; the point is that someone is choosing, and if no one chooses consciously, the choice is made by whatever order the async calls happened to complete in.

Ordering also interacts with truncation. If the host has a per-turn budget for tool output and must drop or shorten something, the position in the sequence determines what survives. A result placed early may be kept in full while a later one is summarized, which means the model's picture of the world is shaped by an accident of scheduling. Making the ordering rule explicit — for example, "resolve dependencies first, then place the smallest decision-critical result last, then truncate from the middle" — turns an emergent property into a policy you can test and defend.

Finally, consider what happens across turns. The model's working memory is rebuilt each turn from the transcript, so ordering choices compound. A result placed at the end of turn three is still in the transcript at turn five, but it is now far from the end and has lost its recency advantage. Hosts that reorder or re-summarize tool results between turns are effectively editing the model's memory, and the model has no way to know this happened. The honest framing is that result ordering is a form of prompt construction, and prompt construction deserves the same scrutiny as the tool descriptions themselves.

## 中文

當同一個模型回合展開成多個工具呼叫時，結果會以獨立的訊息回到對話中。由主機（host）決定用甚麼次序附加這些訊息，而這個次序並不是中立的：模型由頭到尾閱讀對話紀錄，而後面的文字往往在注意力上壓過前面的文字。設想一個回合，模型向資料庫工具查詢某個使用者的帳戶狀態，又向政策工具查詢管轄該帳戶的規則。若政策文字先到、帳戶狀態後到，模型較可能由具體事實推理到規則；若次序顛倒，它可能先錨定在規則上，把事實誤讀成例外。協議本身沒有規定任何特定次序；JSON-RPC 的回應帶有 ID，主機可以自由交錯或批次處理。這份自由其實是一份設計責任。

一個有用的心智模型是：工具結果構成一份模型只讀一次、冷讀、且不記得自己寫過的文件。文件有結構：標題先於細節、定義先於使用、一般先於具體。在意這點的主機會按依賴圖排序結果——被其他結果引用的結果排在前面。一個提到某個識別碼的搜尋結果，應該先於解析該識別碼的查詢，否則模型會看到一個已解析的值，卻看不到它從何而來。這不是協議意義上的正確性問題；兩種次序都是合法的 JSON-RPC。問題在於一個注意力有限的讀者會如何理解一連串事實。

還有大小的維度。若某個工具回傳一大塊資料，另一個只回傳一個簡短的狀態旗標，把大塊資料放前面會把旗標推到上下文的深處，讓它與其他一切爭奪注意力。把簡短、對決策關鍵的結果放最後，就給它近因優勢（recency）。有些主機會刻意利用這點：廉價的摘要結果放在最後，令模型的下一個 token 以結論而非原始資料為條件。另一些則相反，把證據前置，讓模型可以向前推理。兩者都不是絕對正確；重點是有人在選擇，而若無人刻意選擇，選擇就由非同步呼叫剛好完成的次序決定。

排序也與截斷互動。若主機對每回合的工具輸出有預算，必須丟棄或縮短某些東西，序列中的位置就決定了甚麼能存活。放在前面的結果可能完整保留，較後的則被摘要，於是模型對世界的圖像被排程的偶然所塑造。把排序規則明確化——例如「先解析依賴，再把最小的決策關鍵結果放最後，然後從中間截斷」——就把湧現出來的行為變成可以測試和辯護的政策。

最後，想想跨回合會發生甚麼。模型的工作記憶每個回合都從對話紀錄重建，所以排序選擇會累積。第三回合末尾的結果在第五回合仍在紀錄中，但已遠離末尾，失去近因優勢。在回合之間重排或重新摘要工具結果的主機，其實是在編輯模型的記憶，而模型無從得知。誠實的說法是：結果排序是一種提示建構（prompt construction），而提示建構值得與工具描述本身同等的審視。

## Key Takeaway

The order in which a host appends tool results is an unlegislated but consequential act of prompt construction, because the model reads the transcript as a document and position shapes interpretation.

## Related Concepts
- Batching and Fan-Out
- The Tool Result Contract

## Diagram
```mermaid
flowchart TD
    A[Model Turn] --> B[Multiple Tool Calls]
    B --> C[Tool Results Return]
    C --> D[Host Chooses Order]
    D --> E[Policy First Status Second]
    D --> F[Status First Policy Second]
    E --> G[Model Anchors On Rule]
    F --> H[Model Reasons From Fact]
```
