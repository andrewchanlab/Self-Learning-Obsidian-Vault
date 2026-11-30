---
title: "2026-12-01 - MCP - Learning Point 102"
tags:
  - learning
  - mcp
created: 2026-12-01
---

# The Tool Surface as a Shared Resource: Fairness When Many Tools Compete for One Model

## English

A host that connects to many MCP servers is not just juggling namespaces — it is allocating a scarce resource. The model has one context window, one attention budget, and one decision to make per turn. Every tool from every server competes for a slice of that budget. This is easy to miss because each server is developed in isolation, by people who only see their own tools. From inside a single server, 'add my twelve tools to the surface' feels reasonable. From the host's point of view, those twelve tools are twelve more entries in a list that might already contain eighty, and the model has to distinguish them all before it can pick one.

The analogy is a shared whiteboard in an open-plan office. Each team wants to pin their own notices to it. Individually, each notice is important. Collectively, the board becomes unreadable and people stop looking at it. Tool surfaces behave the same way. When the list grows, the model's tool-selection accuracy degrades — not because any single tool is bad, but because the distinctions between them blur. Two tools that both 'search documents' become genuinely hard to tell apart when eighty other tools are also vying for attention.

Fairness, in this context, is not about round-robin scheduling. It is about each server being honest about how much of the surface it really needs. A server that exposes twenty fine-grained tools when five coarse ones would do is taking twenty slots from a shared budget. A server that returns huge resource listings on every session is consuming tokens that other servers' tools need in order to be described. There is no central referee; the host may impose limits, but the protocol itself does not allocate fairly. The discipline has to come from server authors.

A practical pattern is to think in terms of the marginal tool. If your server already has a tool that lists items and a tool that fetches one item, do you really need a third that lists items filtered by tag? The model can call the list tool and filter the results itself, at the cost of a few tokens. The third tool costs a permanent slot on every turn, forever, whether or not it is used. The question is not 'is this tool useful?' but 'is this tool more useful than the space it occupies?' Most tools fail that test when you count the cost honestly.

Hosts can mitigate this — by lazy-loading tool definitions, by grouping tools behind meta-tools, by letting users disable servers — but none of these fixes the underlying issue. The tool surface is a commons, and commons degrade when each participant optimises only for their own convenience. The servers that will age best are the ones designed with an awareness that they are not the only server in the room, and that every tool they add is a small tax on every other tool the model might have chosen.

## 中文

一個連線好多個 MCP 伺服器嘅 host，唔止係喺度處理 namespace 咁簡單 —— 佢係喺度分配一種稀缺資源。模型只有一個 context window、一份注意力預算、每一輪只有一個決定要做。每一個伺服器嘅每一個工具，都喺度爭奪嗰份預算嘅一小塊。呢樣嘢好容易俾人忽略，因為每個伺服器都係獨立開發，開發者只見到自己嗰啲工具。喺單一伺服器嘅角度睇，「加我十二個工具落 surface」聽落好合理。但喺 host 嘅角度睇，嗰十二個工具就係一個可能已經有八十項嘅清單上面再加十二項，而模型要喺揀之前分辨曬佢哋全部。

類比就係開放式辦公室入面嘅共用白板。每個團隊都想將自己嘅通告釘上去。逐張計，每張通告都好重要。但加埋一齊，塊白板就變得冇人睇得明，大家索性唔望。Tool surface 嘅行為一模一樣。當個清單越長，模型揀工具嘅準確度就越差 —— 唔係因為任何單一工具唔好，而係因為佢哋之間嘅分別變得模糊。兩個都係「搜尋檔案」嘅工具，喺另外八十個工具都喺度爭注意力嘅時候，就真係好難分得清。

喺呢個情境下，公平唔係指輪流排隊。而係每個伺服器都要誠實面對自己實際需要幾多 surface。一個明明五個粗粒度工具就搞得掂、但偏偏要暴露二十個細粒度工具嘅伺服器，就係喺共用預算度霸咗二十個位。一個每次 session 都回傳大量 resource 清單嘅伺服器，就係喺度消耗其他伺服器嘅工具用嚟描述自己嘅 token。呢度冇中央裁判；host 或者會設上限，但協議本身唔會公平分配。紀律要由伺服器作者自己帶出嚟。

一個實用嘅思考模式係諗「邊際工具」。如果你個伺服器已經有一個列出專案嘅工具，同一個攞單一專案嘅工具，你真係需要第三個「按 tag 過濾列出專案」嘅工具咩？模型可以自己呼叫 list 工具再過濾結果，代價只係幾個 token。第三個工具就係每一輪、永遠、無論用唔用都用緊一個位。問題唔係「呢個工具有冇用？」，而係「呢個工具係咪比佢佔用嘅空間更有用？」。當你老實咁計埋成本，大部分工具都過唔到呢個測試。

Host 可以緩解呢個問題 —— 例如延遲載入工具定義、將工具收埋喺 meta-tool 後面、俾使用者停用某啲伺服器 —— 但冇一個方法可以解決根本問題。Tool surface 係一個公地（commons），而當每個參與者都只係為自己方便而optimise，公地就會退化。能夠經得起時間考驗嘅伺服器，係嗰啲設計時已經意識到自己唔係房間入面唯一一個伺服器，並且明白佢每加一個工具，都係對模型本來可能揀嘅其他每個工具抽一小筆稅。

## Key Takeaway

Every tool a server exposes is a permanent tax on the shared attention budget of every other server in the host, so the discipline of exposing fewer, coarser tools is a form of good citizenship.

## Related Concepts
- The Tool Surface as a Budget: Curating What the Model Can See
- Composition at the Host Level: How a Model Decides Which Tool to Use When Many Look Similar

## Diagram
```mermaid
flowchart TD
    A[Many MCP Servers] --> B[Each Defines Own Tools]
    B --> C[All Tools Enter One Model]
    C --> D[Shared Context Window]
    C --> E[Shared Attention Budget]
    D --> F[Tool List Grows]
    E --> F
    F --> G[Distinctions Blur]
    G --> H[Selection Accuracy Degrades]
```
