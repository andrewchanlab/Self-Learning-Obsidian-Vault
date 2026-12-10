---
title: "2026-12-10 - MCP - Learning Point 139"
tags:
  - learning
  - mcp
created: 2026-12-10
---

# The Tool Surface as a Map of the World: How a Model Decides What Exists

## English

Before a model ever calls a tool, it builds a rough mental map of the world from the tool surface it was given. That map is not a list of functions; it is a set of beliefs about what kinds of things are knowable and doable. If a server exposes tools for reading files, searching a codebase, and running tests, the model quietly infers that it is working inside a software project with a filesystem, a repository, and a test runner. If those same capabilities are missing, the model does not merely lack a capability; it may conclude the capability is impossible and never attempt it. This is the difference between an absence of tools and an implicit claim that the world has no such affordance.

Consider a concrete case. A server offers `read_file` but no `list_directory`. The model can read any path it is told about, but it cannot discover paths on its own. A human engineer in the same position would say "I can read files but I have no way to find them," and would ask for a listing. A model often will not ask; it will simply work with whatever paths appear in the conversation and assume the rest do not exist. The tool surface has taught it a false ontology: files exist only if someone names them.

This is why the shape of a tool surface matters as much as the individual tools. A well-designed surface covers the natural verbs of a domain — find, read, write, list, search, check — so that the model's inferred world matches the server's actual world. A surface with gaps does not just reduce capability; it distorts the model's reasoning about what is possible, and that distortion is invisible because the model never reports the tools it did not imagine.

The practical remedy is to think of the tool surface as a curriculum. Each tool teaches the model that a category of action exists. Tools that answer "what is here?" (listings, searches, schemas) are especially valuable because they let the model discover the world rather than assume it. Tools that answer "what can I do with this?" (validators, previews, dry runs) teach the model about consequences. The goal is not maximum tool count but a surface whose implied world is honest.

A useful test is to ask, for any capability the server actually supports, whether the model could discover it from the surface alone. If a server can read environment variables but exposes no tool that reveals them, the model will assume they are unavailable and route around them — often badly. The map is not the territory, but the model only ever sees the map.

## 中文

在模型真正呼叫任何工具之前，它會先根據手上的工具表面，在腦中砌出一幅粗略的世界地圖。這幅地圖不是一份函式清單，而是一組關於「有甚麼東西可以被知道、可以被做」的信念。如果一個伺服器提供讀取檔案、搜尋程式碼庫、執行測試這幾件工具，模型就會默默推斷自己身處一個有檔案系統、有版本庫、有測試執行器的軟體專案之中。相反，如果這些能力欠奉，模型不只是「少了某個功能」，它甚至可能結論出該功能根本不可能存在，於是永遠不會嘗試。這就是「沒有工具」與「世界根本沒有這種 affordance（可操作性）」之間的差別。

舉個具體例子。伺服器提供 `read_file` 但沒有 `list_directory`。模型可以讀取任何被吿知的路徑，但無法自行發現路徑。同一個處境的人類工程師會說「我讀得到檔案，但冇辦法搵到佢哋」，然後要求一個目錄列表。模型通常唔會問；它只會用對話中出現過的路徑，並假設其餘的不存在。工具表面教了它一套錯誤的本體論：檔案只有在被人點名時才存在。

所以工具表面的形狀，跟個別工具有多好用同樣重要。一個設計良好的表面會覆蓋某個領域的自然動詞——搵、讀、寫、列、搜、查——令模型推斷出的世界與伺服器真實的世界吻合。有缺口的表面不只削弱能力，更會扭曲模型對「咩係可能」的推理，而這種扭曲是隱形的，因為模型永遠不會報告它想像不到的工具。

實際的補救方法，是把工具表面當成一份課程。每一件工具都在教模型「有一類行動存在」。回答「呢度有咩？」的工具（列表、搜尋、schema）特別有價值，因為它們讓模型去發現世界，而不是假設世界。回答「我可以對佢做咩？」的工具（驗證器、預覽、dry run）則教模型認識後果。目標不是工具數量最大化，而是令表面所暗示的世界誠實。

一個實用的測試：對伺服器真正支援的每一個能力，問一問模型單憑表面能否發現它。如果伺服器讀得到環境變數，但沒有任何工具揭示它們，模型就會假設它們不存在，並繞路而行——通常繞得很差。地圖不是領土，但模型永遠只看得見地圖。

## Key Takeaway

A tool surface is an implicit ontology: gaps in it do not just remove capabilities, they teach the model a false picture of what is possible.

## Related Concepts
- The Tool Surface as a Budget
- Tool Selection Failure Modes

## Diagram
```mermaid
flowchart TD
    A[Tool Surface Given] --> B[Model Infers World]
    B --> C[Beliefs About What Exists]
    C --> D[Beliefs About What Is Doable]
    D --> E[Model Plans Actions]
    E --> F[Tool Calls Made]
    C --> G[Gaps Become False Ontology]
    G --> H[Unattempted Capabilities]
```
