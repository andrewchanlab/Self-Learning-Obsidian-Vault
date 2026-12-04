---
title: "2026-12-05 - MCP - Learning Point 126"
tags:
  - learning
  - mcp
created: 2026-12-05
---

# The Protocol as a Contract With No Enforcer: Why Conformance Is Voluntary

## English

MCP defines a set of message shapes and rules: what an initialize request looks like, what a tool descriptor contains, how a result is structured, how errors are reported. But there is no central authority checking that your server actually obeys any of it. The client reads your messages and trusts that they mean what the spec says they mean. This is the same bargain every open protocol makes, and it has a specific consequence: conformance is not enforced, it is negotiated socially and discovered empirically. A server can declare a capability it does not really implement, return a result that does not match its own schema, or emit an error code that means something slightly different from what the spec intends. The protocol will not stop it. The client will only find out when something downstream breaks.

Consider a tool whose schema says it returns `{ count: integer, items: array }`. If the server returns `{ count: "3", items: "..." }`, the wire is still valid JSON-RPC. Nothing in the transport layer rejects it. The failure surfaces later, when the model or the host code tries to use `count` as a number and gets a string. By then the error is far from its cause, and the person debugging it may be looking at the model's output rather than the server's. This is why schema fidelity matters so much: the schema is the contract, and the server is both the author and the only enforcer of that contract. There is no referee.

The same is true of the softer parts of the protocol. If a tool description says "returns the user's full profile" but the implementation returns only the name and email, the schema may still validate, because the description is prose, not a type. The model will believe the description, plan accordingly, and get less than it expected. This is a silent contract violation, and it is arguably worse than a crash, because a crash is visible. The protocol has no way to check prose against behaviour. Only testing and careful review can catch it.

This is not a flaw unique to MCP. HTTP has the same property: a server can return a 200 with a body that lies about what it contains, and the protocol will not care. REST APIs are full of endpoints that drift from their documentation. The reason MCP feels different is that the consumer is a model, which is more credulous than a human developer. A human reading a misleading API doc will eventually notice; a model will keep trusting the description until a result contradicts it, and may not notice even then. The protocol's lack of enforcement is therefore more consequential here than in a human-facing API.

The practical response is to treat conformance as a discipline rather than a guarantee. Validate your own outputs against your own schemas before sending them. Write tests that assert not just that the tool succeeds but that its result matches what its description promised. Treat the description as part of the contract, not as decoration. And when you consume someone else's server, do not assume the schema is accurate just because it parsed; assume it is a claim, and verify it the first time you rely on it. The protocol gives you a shared language, not a referee, and the difference is something every implementer has to hold in mind.

## 中文

MCP 定義了一套訊息形狀與規則：initialize 請求長什麼樣、工具描述子包含什麼、結果如何結構化、錯誤如何回報。但沒有中央權威去檢查你的伺服器是否真的遵守任何一條。客戶端讀你的訊息，並相信它們的意思就是規格所說的意思。這是每個開放協議都做的同一筆交易，而它有個具體後果：一致性不是被強制的，而是在社會上協商、在經驗中被發現的。伺服器可以宣告一個它其實沒真正實作的能力、回傳不符合自己 schema 的結果、或發出一個意思與規格意圖略有出入的錯誤碼。協議不會阻止它。客戶端只會在下游某處壞掉時才發現。

設想一個 schema 說會回傳 `{ count: integer, items: array }` 的工具。如果伺服器回傳 `{ count: "3", items: "..." }`，線上仍然是合法的 JSON-RPC。傳輸層不會拒絕它。失敗會在之後浮現：當模型或宿主程式碼試圖把 `count` 當數字用卻拿到字串時。到那時，錯誤已經離它的成因很遠，除錯的人可能在看模型的輸出而不是伺服器的。這就是為什麼 schema 保真度如此重要：schema 是合約，而伺服器既是作者、又是那份合約唯一的執行者。沒有裁判。

協議中比較軟性的部分也一樣。如果工具描述說「回傳使用者的完整個人檔案」，但實作只回傳姓名與電子郵件，schema 仍然可能透過驗證，因為描述是散文，不是型別。模型會相信描述、照著規劃，然後拿到比預期少的東西。這是無聲的合約違反，而且可以說比當機更糟，因為當機是可見的。協議無法拿散文去對照行為。只有測試與仔細審查能抓到。

這不是 MCP 獨有的缺陷。HTTP 有同樣的性質：伺服器可以回傳 200 與一個對內容撒謊的 body，協議不會在意。REST API 充滿了與檔案漸行漸遠的端點。MCP 感覺不同的原因，是消費者是一個模型，比人類開發者更容易輕信。人類讀到誤導性的 API 檔案終究會察覺；模型則會一直相信描述，直到某個結果與之矛盾，甚至到那時也未必察覺。因此，協議缺乏強制力在這裡比在面向人類的 API 中更有後果。

實際的回應是把一致性當成一種紀律，而不是保證。送出前先用你自己的 schema 驗證你自己的輸出。寫測試，不只斷言工具成功，還要斷言結果符合描述所承諾的東西。把描述當成合約的一部分，而不是裝飾。而當你消費別人的伺服器時，不要因為 schema 解析成功就假設它準確；把它當成一個主張，第一次依賴它時就驗證它。協議給你的是共通的語言，不是裁判，而這個差別是每個實作者都必須放在心上的。

## Key Takeaway

MCP has no referee, so schema fidelity and honest descriptions are disciplines the server author must enforce on themselves.

## Related Concepts
- Schema Fidelity
- The Tool Result Contract

## Diagram
```mermaid
flowchart TD
    A[Spec Defines Message Shapes] --> B[Server Implements Tool]
    B --> C[Server Declares Capability]
    C --> D[Client Trusts Declaration]
    D --> E[Server Returns Result]
    E --> F{Result Matches Schema}
    F -->|Yes| G[Downstream Works]
    F -->|No| H[Failure Surfaces Later]
```
