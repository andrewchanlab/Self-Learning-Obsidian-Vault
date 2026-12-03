---
title: "2026-11-29 - MCP - Learning Point 111"
tags:
  - learning
  - mcp
created: 2026-11-29
---

# The Same Server, Two Hosts: Why Behaviour Diverges Without Any Code Changing

## English

An MCP server is a process that answers JSON-RPC messages. It has no idea which host is on the other end, and by design it should not need to. Yet the same server, unchanged, can feel like a different product under two different hosts. One host may call your tool eagerly; another may never call it at all. One may pass your result block through verbatim; another may summarise it before the model sees it. Understanding why this happens is the difference between blaming your server for a host behaviour and fixing the real problem.

The divergence starts at the handshake. Hosts advertise different client capabilities, and they may request different subsets of your server's capabilities. A host that does not support resource subscriptions will never receive your change notifications, so a server that relies on push updates will appear stale there. A host that does not implement sampling will never call back into your server's sampling requests, so any tool that depends on server-initiated model calls will simply fail or time out on that host. None of this is a protocol violation — it is the capability negotiation working as intended, and it is why servers should degrade gracefully when a capability is absent.

Beyond capabilities, hosts differ in policy. Some hosts aggressively filter which tools are exposed to the model at any moment, showing only a curated subset to save context. Others expose everything and let the model choose. Some hosts inject their own system prompt around tool descriptions; others pass your description through untouched. A tool whose description depends on subtle wording may be selected reliably under one host and ignored under another, and the server has no visibility into that decision at all. From the server's side, it either receives a call or it does not.

Result handling is another divergence point. A host may truncate large tool results, reformat content blocks, or drop fields it does not recognise. If your tool returns a rich structured payload expecting the model to reason over every field, a host that trims it will produce subtly wrong answers that look like model errors. The defensive pattern is to keep the essential information in the text content block and treat structured data as supplementary, rather than assuming every host will preserve it faithfully.

The practical lesson: test your server against at least two hosts before declaring it done, and log what you actually receive rather than what you expect. When behaviour differs, check the negotiated capabilities and the host's documented policies before changing server code. Most 'it works on my machine' MCP bugs are not bugs in the server at all — they are the protocol doing exactly what it was designed to do, which is to let the host decide.

## 中文

一個 MCP 伺服器係一個回答 JSON-RPC 訊息嘅程序。佢完全唔知對面係邊個宿主，而按設計佢亦都唔需要知。但同一個伺服器，程式碼完全冇改，喺兩個唔同宿主之下可以感覺似兩個唔同產品。一個宿主可能好積極噉叫你嘅工具；另一個可能完全唔叫。一個可能將你嘅結果區塊原封不動噉傳過去；另一個可能喺模型見到之前就摘要咗佢。明白點解會噉，就係「怪責自己伺服器」同「搵出真正問題」之間嘅分別。

分歧由握手開始。宿主會宣告唔同嘅客戶端能力，亦可能會要求你伺服器能力嘅唔同子集。一個唔支援資源訂閱嘅宿主，永遠唔會收到你嘅變更通知，所以一個依賴推送更新嘅伺服器喺嗰度會睇落過時。一個唔實作 sampling 嘅宿主，永遠唔會回應你伺服器發出嘅 sampling 請求，所以任何依賴伺服器主動叫模型嘅工具，喺嗰個宿主上面會直接失敗或者逾時。以上全部都唔係違反協議——而係能力協商按設計運作，亦正正係點解伺服器喺某項能力缺席時應該優雅降級。

除咗能力，宿主嘅政策亦都唔同。有啲宿主會積極過濾邊啲工具喺任何一刻暴露畀模型，只顯示一個精選子集以節省上下文。有啲就全部暴露，等模型自己揀。有啲宿主會喺工具描述周圍注入自己嘅系統提示；有啲就原封不動噉傳你嘅描述。一個依賴微妙措辭嘅工具描述，喺一個宿主之下可能穩定被揀中，喺另一個之下就被完全忽略，而伺服器對嗰個決定完全冇可見性。由伺服器嘅角度睇，佢一係收到呼叫，一係收唔到。

結果處理係另一個分歧點。宿主可能會截斷大型工具結果、重新格式化內容區塊，或者丟棄佢唔認識嘅欄位。如果你嘅工具回傳一份豐富嘅結構化 payload，期望模型對每個欄位都推理，一個會修剪佢嘅宿主就會產生微妙錯誤嘅答案，睇落似模型出錯。防守性嘅做法係將必要資訊放喺文字內容區塊，將結構化資料當作補充，而唔係假設每個宿主都會忠實保留佢。

實際嘅教訓：喺宣佈完成之前，至少用兩個宿主測試你嘅伺服器，並且記錄你實際收到啲乜，而唔係你期望收到啲乜。當行為有差異，先檢查協商咗嘅能力同宿主嘅公開政策，然後先改伺服器程式碼。大部分「喺我部機行得通」嘅 MCP bug，根本唔係伺服器嘅 bug——而係協議正正做緊佢設計上要做嘅嘢，就係畀宿主話事。

## Key Takeaway

A correct MCP server can behave differently under different hosts because capability negotiation and host-side policy — not server code — decide what the model ever sees and calls.

## Related Concepts
- Client capabilities
- Host-side policy

## Diagram
```mermaid
flowchart TD
    A[Same MCP Server] --> B[Handshake]
    B --> C[Client Capabilities]
    B --> D[Requested Subsets]
    C --> E[No Subscriptions Stale]
    C --> F[No Sampling Timeout]
    D --> G[Host Policy Filtering]
    G --> H[Tool Called Or Ignored]
```
