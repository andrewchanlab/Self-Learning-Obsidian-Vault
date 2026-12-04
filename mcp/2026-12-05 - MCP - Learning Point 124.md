---
title: "2026-12-05 - MCP - Learning Point 124"
tags:
  - learning
  - mcp
created: 2026-12-05
---

# The Two-Phase Tool Call: Planning and Execution Are Not the Same Problem

## English

When a model calls a tool, it looks like one action: the model emits a call, the server runs it, a result comes back. Underneath, that is two distinct cognitive problems chained together, and the protocol only helps with one of them. Phase one is planning: deciding which tool to use, in what order, and with what arguments, given a fuzzy goal. Phase two is execution: actually running the code and returning data. MCP is a protocol for phase two. It standardizes how a call is described, transported, and answered. It says almost nothing about phase one, because planning happens inside the model's weights and the host's orchestration loop, not on the wire. This asymmetry explains a lot of confusion. When a model picks the wrong tool, people blame MCP, but the protocol faithfully delivered the call it was handed. The mistake was upstream, in the model's reading of the tool descriptions and its reasoning about the goal.

Think of a restaurant. The menu (tool descriptions) and the kitchen (the server) are both real things, but they belong to different stages. A customer who orders the wrong dish has not exposed a flaw in the kitchen's plumbing. MCP is closer to the plumbing: it guarantees the order reaches the kitchen in a well-formed envelope, that the kitchen can ask clarifying questions, and that the response comes back tagged with the right order number. It cannot guarantee the customer read the menu correctly. That is why tool descriptions matter so much, and why a server that writes vague descriptions is effectively sabotaging phase one even though its phase two is flawless.

A concrete example: a server exposes `search_docs(query, limit)` and `fetch_doc(id)`. The plan phase must decide whether to search first, then fetch, or fetch directly if the model already knows an ID. Nothing in MCP tells the model that `fetch_doc` needs an ID that only `search_docs` can produce. The model infers this from the descriptions and from the schema types. If the schema says `id: string` with no further explanation, the model may hallucinate an ID. If the description says "the id returned by search_docs," the model has a chance. The protocol carried the call correctly in both cases; the difference lived in phase one.

This split has practical consequences for server authors. You cannot make planning easier by adding more tools; you make it harder, because each tool is another option the model must weigh. You can, however, make planning easier by shaping the surface: fewer, sharper tools, descriptions that name the preconditions, and results that hint at the next step. A tool that returns "found 3 documents, call fetch_doc with one of these IDs" is doing phase-one work through phase-two output. That is the protocol being used to coach the planner, which is a legitimate and underused design move.

The lesson is that MCP is a narrow, honest protocol. It does not promise to think for the model, only to carry the model's thinking across the wire without distorting it. When something goes wrong, the first question should be: was this a planning failure or an execution failure? If the call that arrived at the server was well-formed and reasonable, the server did its job. If it was nonsense, the server's job is to fail usefully, in a way the model can read and recover from, because the planner is still listening.

## 中文

當模型呼叫工具時，表面上看起來是一個動作：模型發出呼叫、伺服器執行、結果回傳。但底層其實是兩個截然不同的認知問題串在一起，而協議只幫忙解決其中一個。第一階段是規劃：在模糊的目標之下，決定用哪個工具、以什麼順序、帶什麼引數。第二階段是執行：真正執行程式碼並回傳資料。MCP 是為第二階段而生的協議，它標準化了呼叫如何被描述、傳輸與回應。它對第一階段幾乎隻字未提，因為規劃發生在模型的權重裡與宿主端的編排迴圈中，而不是線上上。這個不對稱解釋了很多混淆。當模型選錯工具，人們會怪 MCP，但協議只是忠實地送出它收到的那個呼叫。錯誤發生在上游，在模型如何解讀工具描述、如何推理目標的那一端。

想像一間餐廳。選單（工具描述）與廚房（伺服器）都是真實存在的東西，但屬於不同階段。客人點錯菜，並沒有暴露廚房水管的缺陷。MCP 更接近水管：它保證訂單以格式正確的信封送達廚房、廚房可以反問澄清問題、回應會帶著正確的訂單編號回來。它無法保證客人讀對了選單。這就是為什麼工具描述如此重要，也是一個第二階段完美無瑕、但描述寫得含糊的伺服器，其實在暗中破壞第一階段。

舉個具體例子：伺服器提供 `search_docs(query, limit)` 與 `fetch_doc(id)`。規劃階段必須決定要先搜尋再抓取，還是模型已經知道 ID 就直接抓取。MCP 裡沒有任何東西告訴模型 `fetch_doc` 需要一個只有 `search_docs` 才產生的 ID。模型是從描述與 schema 型別推斷出來的。如果 schema 只寫 `id: string` 而沒有進一步說明，模型可能會幻覺出一個 ID。如果描述寫「search_docs 回傳的 id」，模型才有機會。兩種情況下協議都正確地傳遞了呼叫，差別發生在第一階段。

這個切分對伺服器作者有實際後果。你無法靠增加工具來讓規劃變簡單，反而會更難，因為每個工具都是模型必須權衡的另一個選項。但你可以靠塑造工具面來讓規劃變簡單：更少、更銳利的工具；描述中寫明前置條件；結果中暗示下一步。一個回傳「找到 3 份檔案，請用這些 ID 之一呼叫 fetch_doc」的工具，其實是透過第二階段的輸出在做第一階段的工作。這是把協議用來教導規劃者，是一種合理且被低估的設計手法。

教訓是：MCP 是一個狹窄而誠實的協議。它不承諾替模型思考，只承諾把模型的思考原樣送過線，不加以扭曲。出錯時，第一個問題應該是：這是規劃失敗還是執行失敗？如果抵達伺服器的呼叫格式正確且合理，伺服器就盡了本分。如果是胡言亂語，伺服器的責任是有用地失敗，讓模型能讀懂並復原，因為規劃者還在那頭聽著。

## Key Takeaway

MCP standardizes execution, not planning, so diagnosing a bad tool call means asking which phase actually failed.

## Related Concepts
- Tool Selection Failure Modes
- The Orchestration Loop

## Diagram
```mermaid
flowchart TD
    A[Fuzzy Goal] --> B[Phase One Planning]
    B --> C[Choose Tool]
    B --> D[Choose Order]
    B --> E[Choose Arguments]
    C --> F[MCP Transport]
    D --> F
    E --> F
    F --> G[Phase Two Execution]
    G --> H[Result Returned]
```
