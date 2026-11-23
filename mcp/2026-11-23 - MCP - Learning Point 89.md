---
title: "2026-11-23 - MCP - Learning Point 89"
tags:
  - learning
  - mcp
created: 2026-11-23
---

# The Host as Interpreter: How the Same MCP Server Behaves Differently Under Different Hosts

## English

An MCP server is a specification-follower, not a self-contained product. It advertises tools, accepts calls, and returns results according to the protocol, but the meaning of those exchanges is partly decided by the host that drives it. Two hosts can connect to the identical server binary and produce noticeably different user experiences, because each host makes its own choices about when to expose tools to the model, how to phrase tool descriptions in the prompt, whether to auto-approve calls, and how to render results back to the human. Understanding this is essential to reasoning about why a server that works beautifully in one client seems broken in another.

Start with tool exposure. Some hosts send every advertised tool to the model on every turn. Others filter by capability, by user permission, or by a relevance heuristic, and only surface a subset. A server with forty tools may look rich in one host and nearly empty in another, purely because the second host decided the model only needs the five most relevant. This is not a protocol violation; it is the host exercising its role as the gatekeeper of the model's context.

Then consider approval policy. A host may require explicit human confirmation before any tool call that writes data, or it may run calls silently. The same server, same tool, same arguments, produces two very different risk profiles depending on the host's consent model. A server author who assumes every call will be confirmed by a human is in for a surprise when a host auto-executes. Conversely, a server that assumes auto-execution and does something destructive is dangerous in the wrong host. The protocol gives the server no direct way to know which regime it is in, so defensive design usually means making tools self-describing about their side effects.

Rendering is the third axis. A tool result comes back as content blocks, and the host decides how to present them. One host shows raw JSON in a collapsible panel; another renders a table; a third summarizes with a second model call. The server's output is identical, but the human's perception of quality is not. This is why server authors should not over-optimize for a single client's display quirks, and why host authors should treat content block rendering as a first-class design surface rather than an afterthought.

Finally, error handling. When a tool fails, the host chooses whether to retry, whether to show the error to the model, and how to phrase it. A server that returns a terse error code may be perfectly correct and still produce a poor experience if the host surfaces it verbatim to the model with no context. The lesson is that MCP servers are not standalone products; they are components whose behaviour is co-authored with the host. If you ship a server, test it against at least two hosts, and document the assumptions you make about how it will be driven.

## 中文

MCP 伺服器是協定的遵循者，而不是自成一體的產品。它宣告工具、接受呼叫、依協定回傳結果，但這些交流的意義有一部分是由驅動它的主機所決定的。兩個主機可以連上完全相同的伺服器執行檔，卻產生明顯不同的使用者體驗，因為每個主機對於何時把工具暴露給模型、如何在提示中描述工具、是否自動核准呼叫、以及如何把結果呈現給人，都各有選擇。理解這一點，對於推理「為什麼一個伺服器在某個客戶端裡運作良好，在另一個裡卻像壞掉」至關重要。

先從工具暴露談起。有些主機在每一輪都把每個已宣告的工具送給模型。有些則依能力、依使用者許可權、或依相關性啟發式來過濾，只呈現一部分。一個有四十個工具的伺服器，在某個主機裡可能顯得琳瑯滿目，在另一個主機裡卻幾乎空空如也，純粹是因為第二個主機判定模型只需要最相關的五個。這不是違反協定，而是主機在行使它作為模型上下文守門人的角色。

再考慮核准政策。主機可能要求任何會寫入資料的工具呼叫都必須有人類明確確認，也可能默默執行。同一個伺服器、同一個工具、同一組引數，會因為主機的同意模型不同，而產生兩種截然不同的風險輪廓。假設每次呼叫都會被人確認的伺服器作者，遇到會自動執行的主機時會大吃一驚。反過來說，假設會自動執行而做出破壞性行為的伺服器，在錯誤的主機裡就是危險的。協定沒有給伺服器直接得知自己身處哪種制度的方法，所以防禦性設計通常意味著讓工具自我描述其副作用。

呈現是第三個軸線。工具結果以內容區塊回傳，由主機決定如何呈現。某個主機在可折疊面板裡顯示原始 JSON；另一個渲染成表格；第三個用第二次模型呼叫來摘要。伺服器的輸出完全相同，但人類感知到的品質並不相同。這就是為什麼伺服器作者不該過度針對單一客戶端的顯示怪癖做最佳化，也是為什麼主機作者該把內容區塊的呈現當成第一級的設計面，而非事後補丁。

最後是錯誤處理。當工具失敗時，主機決定要不要重試、要不要把錯誤顯示給模型、以及如何措辭。一個回傳簡潔錯誤碼的伺服器可能完全正確，卻因為主機原封不動地把它丟給模型而產生糟糕體驗。教訓是：MCP 伺服器不是獨立產品，而是與主機共同創作行為的元件。如果你要發布伺服器，至少對兩個主機測試，並記錄你對它將如何被驅動所做的假設。

## Key Takeaway

The same MCP server can behave very differently under different hosts because tool exposure, approval policy, rendering, and error handling are host decisions, not protocol ones.

## Related Concepts
- Composition at the Host Level
- The Consent Boundary

## Diagram
```mermaid
flowchart TD
    A[MCP Server] --> B[Advertises Tools]
    B --> C[Host Receives Tools]
    C --> D[Host Filters Exposure]
    D --> E[Host Approval Policy]
    E --> F[Host Calls Server]
    F --> G[Server Returns Results]
    G --> H[Host Renders To Human]
```
