---
title: "2026-12-07 - MCP - Learning Point 132"
tags:
  - learning
  - mcp
created: 2026-12-07
---

# The Idempotent Read: Why Some Tools Should Never Change the World

## English

In distributed systems, an operation is 'idempotent' if performing it twice has the same effect as performing it once — reading a value is idempotent, incrementing a counter is not. This distinction is usually discussed in the context of retries, but in MCP it has a second, subtler meaning: it determines how freely the model can explore. A model that cannot safely re-read something will hesitate, ask the user, or guess. A model that knows a tool is a pure read will call it liberally, gather evidence, and revise its plan. The read/write distinction is therefore not just a safety property — it shapes the model's whole reasoning style.

Consider a tool that returns the current contents of a configuration file. If the model is unsure whether it already read this file, calling it again costs nothing and clears the uncertainty. But consider a tool that appends a line to a log — calling it twice creates two lines. If the model loses track of whether it already called it, it faces a genuine dilemma: re-call and risk duplication, or skip and risk omission. In practice, models often resolve this by re-calling, because omission feels worse than duplication. That means non-idempotent tools get accidentally double-executed far more often than their authors expect.

The fix is partly design and partly documentation. On the design side, split read and write into separate tools even when they touch the same resource: `read_config` and `write_config`, not a single `config` tool with a `mode` argument. This lets the model reason about them differently and lets the host apply different consent rules — reads can flow freely, writes can require confirmation. On the documentation side, say explicitly in the tool description whether the call is safe to repeat. The model reads that description and adjusts its behaviour; a one-line 'safe to call multiple times' is worth more than a paragraph of prose about the tool's capabilities.

There is also a middle category worth naming: operations that are idempotent in effect but not in cost. Fetching a large document twice produces the same bytes but burns tokens and latency twice. A search query is idempotent in the sense that it does not change the world, but re-running it at a different moment may return different results because the underlying data moved. These 'eventually consistent reads' are the trickiest to reason about, because the model's mental model of 'the same call' does not match reality. Servers can help by including a timestamp or version marker in the result, so the model can tell whether two reads really saw the same state.

Finally, idempotency interacts with the model's memory in a way that is easy to miss. The model does not have a reliable ledger of which tools it has already called — that history lives in the conversation, which may be truncated or summarised. A tool that is safe to re-call is therefore not just a convenience; it is a form of resilience against the model's own imperfect memory. Designing for a caller that forgets is a different discipline from designing for a caller that remembers, and in MCP the caller always, eventually, forgets.

## 中文

在分散式系統裡，一個操作若是「冪等」（idempotent），意思是執行兩次與執行一次的效果相同——讀取一個值是冪等的，把計數器加一則不是。這個區別通常在討論重試時被提起，但在 MCP 裡它還有第二層更細緻的意義：它決定了模型能多自由地探索。一個無法安全重讀某物的模型會猶豫、會去問使用者、會瞎猜。一個知道某工具是純讀取的模型則會大方地呼叫、蒐集證據、修正計畫。所以讀與寫的區分不只是安全屬性，它還塑造了模型整個推理風格。

設想一個回傳設定檔目前內容的工具。如果模型不確定自己是否已經讀過這個檔案，再呼叫一次毫無成本，疑慮立刻消除。但設想一個把一行文字附加到日誌的工具——呼叫兩次就產生兩行。如果模型搞不清楚自己是否已經呼叫過，它就面臨真正的兩難：重呼叫可能重複，跳過可能遺漏。實務上，模型通常選擇重呼叫，因為「漏掉」感覺比「重複」更糟。這意味著非冪等的工具被意外重複執行的頻率，遠高於作者們的預期。

解法一半在設計、一半在檔案。設計上，即使讀和寫碰的是同一個資源，也該拆成兩個工具：`read_config` 與 `write_config`，而不是一個帶 `mode` 引數的 `config` 工具。這讓模型能用不同方式推理它們，也讓主機能套用不同的同意規則——讀可以自由流動，寫則可要求確認。檔案上，要在工具描述裡明確寫出這個呼叫是否可安全重複。模型會讀那段描述並調整行為；一句「可安全多次呼叫」的價值，勝過一整段關於工具能力的散文。

還有一類值得命名的中間地帶：效果上冪等、成本上不冪等的操作。抓取一份大檔案兩次產生相同的位元組，但 token 與延遲都付了兩次。搜尋查詢在「不改變世界」的意義上是冪等的，但在不同時刻重跑可能回傳不同結果，因為底層資料動了。這些「最終一致的讀取」最難推理，因為模型心中「同一個呼叫」的模型與現實不符。伺服器可以在結果裡附上時間戳或版本標記，讓模型判斷兩次讀取是否真的看到同一個狀態。

最後，冪等性與模型記憶的互動很容易被忽略。模型沒有可靠的工具呼叫帳本——那段歷史活在對話裡，而對話可能被截斷或摘要。因此，一個可安全重呼叫的工具不只是方便，它是對模型自身不完美記憶的一種韌性設計。為一個會遺忘的呼叫者設計，與為一個記得住的呼叫者設計，是兩套不同的功夫；而在 MCP 裡，呼叫者終究、總會遺忘。

## Key Takeaway

Separating reads from writes and declaring repeatability in the tool description lets the model explore freely, because a caller that forgets needs tools that forgive.

## Related Concepts
- Idempotency and Side Effects
- The Model's Working Memory Is Not the Server's Memory

## Diagram
```mermaid
flowchart TD
    A[Model uncertain about state] --> B{Tool is pure read}
    B -->|yes| C[Call again freely]
    C --> D[Uncertainty cleared]
    D --> E[Explore and revise plan]
    B -->|no| F[Write risks duplication]
    F --> G[Model re-calls anyway]
    G --> H[Accidental double execution]
    E --> I[Split read and write tools]
    H --> I
```
