---
title: "2026-11-25 - MCP - Learning Point 95"
tags:
  - learning
  - mcp
created: 2026-11-25
---

# The Debugging Asymmetry: Why MCP Failures Look Different From Each Side of the Wire

## English

When an MCP tool call goes wrong, the person debugging it usually has access to only one side of the conversation, and the story that side tells is systematically incomplete. This is not a bug in anyone's logging — it is structural. The client sees a request it sent and a response it received, plus the model's reasoning around them. The server sees a request that arrived and the work it did, plus whatever it decided to report. Neither side sees the other's internal state, and the gap between them is exactly where most confusing failures live. Learning to reason about that gap is a distinct skill from learning the protocol.

Consider a common symptom: the model calls a tool, gets a result, and then behaves as if the call failed. From the server's logs, everything succeeded — a well-formed result, no exception. Note that HTTP status codes are an artefact of the HTTP transport, not of the protocol: the Streamable HTTP transport of the current revision returns **202 Accepted** with no body for a JSON-RPC *notification*, while for a *request* the server must answer with either a single JSON object or an SSE stream — and it uses 400 (bad request, unsupported protocol version, header mismatch), 403 (invalid Origin), 404 (unknown method) and 405 (HTTP GET or DELETE to the MCP endpoint) for various rejection cases — there is no universal "status 200" success path, and over stdio there is no HTTP status at all. From the client's logs, the response arrived and was parsed. So where did the failure happen? Very often in the translation layer the host applies between the raw MCP response and what the model actually sees. The host may truncate a long payload, strip fields it does not recognise, or convert a structured result into a flattened string. Any of these transformations can turn a correct server response into a confusing model input. The lesson is that 'the server returned the right thing' and 'the model saw the right thing' are two different claims, and only the second one matters for behaviour.

The mirror-image problem occurs on the server side. A server may log 'received tools/call, returned result' and consider the interaction healthy, while the client is timing out because the response took longer than the host's patience allowed. From the server's perspective nothing failed; from the client's, everything did. Similarly, a server that returns a perfectly valid error object may find the model retrying the same call three times, because the error message was technically correct but semantically useless — 'operation failed' tells the model nothing about whether to retry, change arguments, or give up. The server thinks it reported an error; the client thinks the tool is broken.

A useful discipline is to reconstruct the conversation from both ends before forming a hypothesis. Take the request ID, find the client's send timestamp, find the server's receive timestamp, and compare. The delta tells you whether the problem is transport (the message took a long time to arrive), server-side work (it arrived quickly but the response was slow), or client-side handling (the response arrived quickly but the model behaved oddly). Each of these points at a completely different class of fix, and guessing without the timestamps usually sends you to the wrong one.

A second discipline is to log what the model actually saw, not what the protocol carried. Many hosts expose a debug view of the exact text injected into the context after all filtering and formatting. If you only ever look at the wire traffic, you will keep debugging the wrong layer. The wire is the contract; the context is the reality.

Finally, accept that some failures are genuinely unattributable from a single trace. A model that picks the wrong tool, a host that silently drops a field, and a server that returns an ambiguous schema can all produce the same visible symptom. When that happens, the productive move is not to find the guilty party but to make the next occurrence distinguishable — add a distinctive phrase to the tool description, tighten the schema, or log the post-filter context. Debugging a stochastic system is less about solving the mystery and more about making the next mystery easier.

## 中文

當一個 MCP 工具呼叫出錯，負責除錯的人通常只能看到對話的其中一邊，而那一邊所講的故事，系統性地不完整。這不是任何人的日誌有問題——這是結構性的。客戶端看到的是它送出的請求、它收到的回應，以及模型圍繞它們的推理。伺服器看到的是抵達的請求、它做過的工作，以及它決定報告的內容。兩邊都看不到對方的內部狀態，而它們之間的縫隙，正正是大多數令人困惑的故障所在。學會思考這道縫隙，是一項與學習協議本身截然不同的技能。

設想一個常見症狀：模型呼叫了一個工具、收到結果，然後表現得像那個呼叫失敗了。從伺服器的日誌看，一切成功——結果格式正確、沒有異常。注意 HTTP 狀態碼是 HTTP 傳輸層的產物，而不是協議本身的東西：現行版本的 Streamable HTTP 傳輸對 JSON-RPC *通知* 回傳 **202 Accepted** 且沒有內容體；對 *請求* 則必須以單一 JSON 物件或 SSE 串流回應，並以 400（請求錯誤、不支援的協定版本、標頭不符）、403（Origin 驗證失敗）、404（未知方法）與 405（對 MCP endpoint 發出 HTTP GET 或 DELETE）處理各種拒絕情況——不存在通用的「狀態 200」成功路徑，而在 stdio 上根本沒有 HTTP 狀態碼。從客戶端的日誌看，回應到達了、也解析了。那麼故障發生在哪裡？很多時候就在宿主套用於「原始 MCP 回應」與「模型實際看到的東西」之間的那層轉譯。宿主可能會截斷過長的內容、剝掉它不認識的欄位，或者把結構化結果壓平成字串。任何一種轉換，都可以把一個正確的伺服器回應，變成令人困惑的模型輸入。教訓是：「伺服器回傳了正確的東西」和「模型看到了正確的東西」是兩個不同的主張，而只有第二個才對行為有影響。

鏡像的問題出現在伺服器那邊。伺服器可能記錄「收到 tools/call，已回傳結果」並認為互動健康，但客戶端正在逾時，因為回應花的時間超過了宿主的耐性。從伺服器的角度看，沒有東西失敗；從客戶端的角度，全部都失敗了。同樣地，一個回傳完全合法錯誤物件的伺服器，可能發現模型把同一個呼叫重試三次，因為錯誤訊息技術上正確、語意上卻毫無用處——「操作失敗」沒有告訴模型應該重試、改參數，還是放棄。伺服器以為自己報告了錯誤；客戶端以為工具壞了。

一個有用的紀律，是在形成假設之前，先從兩端重建整段對話。拿住請求 ID，找出客戶端的送出時間戳、找出伺服器的接收時間戳，然後比較。這個差值會告訴你問題屬於哪一類：傳輸（訊息花了很久才到達）、伺服器端工作（很快到達但回應很慢），還是客戶端處理（回應很快到達但模型行為古怪）。每一類都指向完全不同的修法，而沒有時間戳就靠猜，通常會把你帶到錯的那一類。

第二個紀律，是記錄模型實際看到的東西，而不是協議搬運了什麼。很多宿主會提供一個除錯檢視，顯示經過所有過濾與格式化之後、真正注入上下文的文字。如果你永遠只看線路上的流量，你會一直除錯錯的那一層。線路是合約；上下文才是現實。

最後，要接受有些故障，從單一痕跡來看是真的無法歸因的。模型選錯工具、宿主靜靜丟掉一個欄位、伺服器回傳含糊的 schema，三者都可以產生同一個可見症狀。遇到這種情況，有生產力的做法不是找出罪魁禍首，而是令下一次發生時可以分辨——在工具描述裡加一句獨特的措辭、收緊 schema，或者記錄過濾後的上下文。除錯一個隨機性系統，與其說是解開謎團，不如說是令下一個謎團更容易解。

## Key Takeaway

MCP failures are structurally ambiguous because each side sees only half the conversation, so debugging means reconstructing both ends with timestamps and inspecting what the model actually saw rather than what the wire carried.

## Related Concepts
- The host's invisible filter
- Error taxonomies

## Diagram
```mermaid
flowchart TD
    A[Model calls tool] --> B[Client sends request]
    B --> C[Server receives request]
    C --> D[Server runs work]
    D --> E[Server returns result]
    E --> F[Host translation layer]
    F --> G[Model sees input]
    G --> H[Model behaves]
    C --> I[Server logs success]
    G --> J[Client logs success]
    F --> K[Truncation or stripping]
    K --> G
```
