---
title: "2026-12-14 - MCP - Learning Point 153"
tags:
  - learning
  - mcp
created: 2026-12-14
---

# The Protocol Is Silent on Semantics: Where MCP Stops and Your Contract Begins

## English

It is tempting to think that because MCP defines a protocol, conforming to it guarantees that two servers behave the same way. It does not. The protocol specifies the envelope: how messages are framed, how a tool is declared, how results and errors are returned, how capabilities are negotiated. It says almost nothing about what a particular tool means. Two servers can both be perfectly conformant and still disagree about whether a 'delete' tool is idempotent, whether a 'search' tool ranks by relevance or by date, or whether an empty result means 'nothing found' or 'the query was malformed'. Conformance is a floor, not a ceiling.

This gap is where most interoperability pain lives. The protocol can tell a client that a tool exists and what arguments it takes; it cannot tell the client that calling it twice will send two emails. It can tell the client that an error was returned; it cannot tell the client whether the operation partially succeeded before failing. Those are semantic properties, and they have to be carried by the tool's description, its schema, and its documented behaviour — the parts of the contract that the protocol merely transports.

A useful mental model is to separate three layers. The transport layer (stdio or HTTP) moves bytes. The protocol layer (JSON-RPC messages, initialize handshake, tool listing and calling) defines the shape of the conversation. The semantic layer — what each tool does, what its arguments mean, what its results imply, what side effects it has — is entirely yours to define and document. Most bugs that look like protocol bugs are actually semantic-layer disagreements: the server did what it was built to do, the model expected something else, and nothing in the protocol caught the mismatch.

Because the semantic layer is unenforced, it deserves the most care. Write down, for each tool, whether it is safe to retry, whether it is read-only, what it returns on empty results, and what its errors mean. Where the protocol offers annotations — hints like read-only or destructive — use them, but do not rely on them as guarantees, because they are advisory and a host may ignore them. The authoritative statement of behaviour is your documentation and the actual implementation, and the two must agree.

There is a practical corollary for anyone building or consuming servers: test the semantics, not just the handshake. A server that passes a protocol conformance check has proven it can speak; it has not proven it says anything useful or true. The interesting questions — is this call safe, will it cost money, does it return stale data, can I undo it — are all answered outside the protocol, in the contract you wrote around it. Treat the protocol as the grammar and your tool surface as the meaning, and invest accordingly.

## 中文

人很容易以為：既然 MCP 定義了一套協議，那麼只要符合協議，兩個伺服器的行為就會一致。事實並非如此。協議規定的是信封：訊息如何封裝、工具如何宣告、結果與錯誤如何回傳、能力如何協商。它對某個特定工具「代表什麼」幾乎隻字不提。兩個伺服器可以都完全符合協議，卻對以下事情各執一詞：一個「刪除」工具是否冪等、一個「搜尋」工具是按相關度還是按日期排序、空結果代表「找不到」還是「查詢格式有誤」。符合協議只是下限，不是上限。

互通性的痛苦，大多就住在這道縫隙裡。協議可以告訴客戶端某個工具存在、接受什麼引數；它不能告訴客戶端呼叫兩次會寄出兩封電郵。它可以告訴客戶端回傳了錯誤；它不能告訴客戶端該操作在失敗前是否已部分成功。這些都是語意屬性，必須由工具的描述、結構描述和成文行為來承載——也就是協議只負責運送的那部分合約。

一個有用的心智模型，是把事情分成三層。傳輸層（stdio 或 HTTP）搬運位元組。協議層（JSON-RPC 訊息、initialize 握手、工具列舉與呼叫）定義對話的形狀。語意層——每個工具做什麼、引數是什麼意思、結果暗示什麼、有什麼副作用——則完全由你定義和記錄。許多看起來像協議錯誤的 bug，其實是語意層的分歧：伺服器做了它被造出來要做的事，模型期望的是另一回事，而協議裡沒有任何東西攔得住這個落差。

正因為語意層不受強制執行，它最值得用心。為每個工具寫清楚：是否可安全重試、是否唯讀、空結果時回傳什麼、錯誤代表什麼意思。協議提供註解（annotations）——例如唯讀、具破壞性等提示——就用它們，但不要把它們當成保證，因為它們只是建議性質，主機可以選擇忽略。行為的權威陳述是你的文件與實際實作，而兩者必須一致。

對任何建造或使用伺服器的人，有一個實際的推論：要測試語意，而不只是握手。一個通過協議符合性檢查的伺服器，只證明它會說話；它沒有證明它說的話有用或真實。真正有趣的問題——這次呼叫安全嗎、會否花錢、會否回傳過時資料、可以撤銷嗎——全都在協議之外得到答案，就在你圍繞它寫下的合約裡。把協議當作文法，把你的工具表面當作意義，並據此投放資源。

## Key Takeaway

MCP standardises the envelope, not the meaning; every guarantee about behaviour lives in the contract you write around the protocol.

## Related Concepts
- Interoperability Debt
- The Protocol as a Contract With No Enforcer

## Diagram
```mermaid
flowchart TD
    A[Client Request] --> B[Transport Layer]
    B --> C[Protocol Layer]
    C --> D[Semantic Layer]
    D --> E[Tool Behavior]
    E --> F[Side Effects]
    E --> G[Result Meaning]
    F --> H[Contract Documented By You]
    G --> H
```
