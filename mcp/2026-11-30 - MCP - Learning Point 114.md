---
title: "2026-11-30 - MCP - Learning Point 114"
tags:
  - learning
  - mcp
created: 2026-11-30
---

# The Cost of Being Discovered: Why a Tool's Description Competes With Every Other Tool

## English

When a host connects to several MCP servers, every tool from every server ends up in the same flat list the model sees before it reasons about anything. That list is not free. Each tool contributes its name, description, and JSON schema, and all of it is tokenised and placed in the model's context on every turn where tools are available. A server with forty tools and verbose descriptions can easily consume several thousand tokens before the user has even asked a question. This has a consequence that is easy to miss: a tool is not just competing on whether it is useful, it is competing on whether the model can afford to notice it. A precise, short description on a well-named tool wins against a longer, more thorough one on a tool buried in a crowded surface, because the model's attention over that list is finite and the token budget is shared. This is why the discipline of writing tool descriptions is really a discipline of editing: say what the tool does in the first sentence, put the disambiguating detail next, and cut anything that does not help the model choose. It also argues for splitting large servers into smaller ones that can be connected selectively, and for hosts that let the user or the model filter the visible surface. The uncomfortable truth is that a tool the model never selects is functionally identical to a tool that does not exist — and a tool that costs 400 tokens of schema to describe but is never chosen is worse than one that does not exist, because it consumed budget that a useful tool could have used.

## 中文

當一個 host 連接好幾個 MCP 伺服器，每個伺服器嘅每個工具最後都會落入同一個扁平清單，而模型喺推理任何嘢之前就會見到呢個清單。呢個清單唔係免費嘅。每個工具都會貢獻佢嘅名、描述同 JSON schema，而呢啲全部都會被 token 化，並且喺每次有工具可用嘅回合都放入模型嘅上下文。一個有四十個工具、描述又冗長嘅伺服器，好容易喺用戶未問問題之前就已經消耗幾千個 token。呢個帶嚟一個好容易忽略嘅後果：一個工具唔止係喺「有冇用」上面競爭，佢仲係喺「模型負唔負擔得起去留意佢」上面競爭。一個名字改得好、描述精準簡短嘅工具，會贏過一個埋喺擁擠工具面裡面、描述更長更詳盡嘅工具，因為模型對嗰個清單嘅注意力係有限嘅，而 token 預算係共享嘅。呢個就係點解寫工具描述嘅紀律，其實係一種編輯嘅紀律：第一句就講清楚個工具做乜，第二句放釐清歧義嘅細節，然後刪走任何唔幫到模型選擇嘅嘢。呢點亦都支持將大型伺服器拆成可以選擇性連接嘅細伺服器，以及支持一啲容許用戶或者模型過濾可見工具面嘅 host。唔舒服嘅真相係：一個模型永遠唔會揀嘅工具，功能上等同於一個唔存在嘅工具——而一個要用 400 個 token 嘅 schema 去描述、但永遠唔會被揀嘅工具，仲差過一個唔存在嘅工具，因為佢消耗咗一啲本來可以用嚟放有用工具嘅預算。

## Key Takeaway

Every tool in the visible surface spends tokens on every turn, so description length and tool count are a shared budget the model must fit inside.

## Related Concepts
- The tool surface as a budget
- Tool descriptions as prompt engineering

## Diagram
```mermaid
flowchart TD
    A[Host connects to several MCP servers] --> B[All tools merge into one flat list]
    B --> C[Each tool adds name description and JSON schema]
    C --> D[Every turn tokenises the whole list into context]
    D --> E[Crowded surface burns thousands of tokens]
    E --> F[Model attention and budget are finite]
    F --> G[Short precise well named tools win selection]
    G --> H[Unselected tools waste budget like absent tools]
```
