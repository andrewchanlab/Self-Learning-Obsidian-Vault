---
title: "2026-12-03 - MCP - Learning Point 119"
tags:
  - learning
  - mcp
created: 2026-12-03
---

# The Model's Tool Call Is a Hypothesis, Not a Command

## English

It is tempting to read an MCP tool call as an instruction: the model decided to do X, so the server does X. But from the server's side, the call is better understood as a hypothesis — the model's best guess, given its context, about what would answer the user's question. The model does not know the schema of the actual data, the current state of the system, or whether the arguments it produced are semantically sensible. It knows the tool's description, the shape of its arguments, and the conversation so far. Everything else is inference. A well-designed server treats each incoming call as a claim to be checked, not an order to be executed.

This framing changes what good server behaviour looks like. If a tool is named `search_orders` and takes a `customer_id`, the model may pass an email address because the user mentioned one and the schema was loose enough to allow a string. A server that treats the argument as an order will query the database with the email in the customer_id column, get zero rows, and return "no orders found" — which the model will faithfully report to the user as "you have no orders." A server that treats the argument as a hypothesis will notice the value looks like an email, resolve it to a customer_id through a secondary lookup, and return the orders the user actually has. The difference between the two responses is not correctness of the protocol; it is the server's willingness to interpret rather than obey.

The same logic applies to sequencing. A model may call `delete_file` before `list_files`, or `get_user` before `authenticate`, because it has inferred an order from the conversation that does not match the server's actual preconditions. A server that simply executes will fail with a confusing error; a server that recognises the missing precondition can return a structured failure that tells the model what to do next — "call authenticate first" — turning a dead end into a recoverable step. This is why error taxonomies matter so much in MCP: the model can only correct its hypothesis if the server's rejection is informative enough to update on.

The hypothesis framing also explains a common frustration: the model calls the right tool with the wrong arguments, gets a valid empty result, and concludes the answer is "nothing." From the server's side, an empty result from a query that was almost right is very different from an empty result from a query that was exactly right. If the server can tell the difference — the argument was syntactically valid but suspiciously shaped, the filter matched zero rows but a looser filter would have matched many — it should say so. A result that includes "no matches for this exact query; 47 records match if you drop the date filter" gives the model something to work with. A bare empty array gives it nothing.

None of this means the server should silently correct the model. Interpretation has limits: if the server rewrites the arguments without telling anyone, the model's mental model of what happened diverges from reality, and the next call will be built on a false premise. The right pattern is to interpret transparently — resolve the email to a customer_id, and say so in the result: "interpreted 'alice@example.com' as customer 4711." The model can then either accept the interpretation or push back. The server's job is not to be smarter than the model; it is to be honest about the gap between what the model asked and what the server actually did, so the model's next hypothesis is better informed than its last.

## 中文

很容易把 MCP 工具呼叫讀成一條指令：模型決定做 X，所以伺服器做 X。但從伺服器這一側看，這個呼叫更應該被理解為一個假設——模型根據它的上下文，對「什麼能回答使用者的問題」所做的最佳猜測。模型不知道實際資料的 schema、不知道系統當前狀態、也不知道它產生的參數在語意上是否合理。它只知道工具的描述、參數的形狀，以及到目前為止的對話。其餘全是推論。設計良好的伺服器會把每個進來的呼叫當成待驗證的主張，而不是待執行的命令。

這個框架改變了「好的伺服器行為」長什麼樣。假設有個工具叫 `search_orders`，接受 `customer_id`。模型可能因為使用者提到了一個 email，而 schema 又寬鬆到允許字串，就把 email 當成 customer_id 傳進來。把參數當命令的伺服器會拿 email 去查 customer_id 欄位，得到零筆，回傳「找不到訂單」——模型便忠實地轉告使用者「你沒有訂單」。把參數當假設的伺服器則會注意到這個值看起來像 email，透過次級查詢解析成 customer_id，回傳使用者真正擁有的訂單。兩個回應的差別不是協議正確性，而是伺服器願不願意「解讀」而非「服從」。

同樣的邏輯適用於順序。模型可能在 `list_files` 之前呼叫 `delete_file`，或在 `authenticate` 之前呼叫 `get_user`，因為它從對話中推斷出一個與伺服器實際前置條件不符的順序。單純執行的伺服器會以令人困惑的錯誤失敗；能辨識出缺少前置條件的伺服器，可以回傳結構化失敗，告訴模型下一步該做什麼——「請先呼叫 authenticate」——把死路變成可恢復的一步。這就是為什麼錯誤分類在 MCP 中如此重要：模型只有在伺服器的拒絕足夠有資訊量、能讓它更新時，才修正得了自己的假設。

假設框架也解釋了一個常見的挫折：模型用正確的工具、錯誤的參數，得到合法的空結果，然後結論是「什麼都沒有」。從伺服器角度看，「差一點就對的查詢」回傳空，與「完全正確的查詢」回傳空，是兩件非常不同的事。如果伺服器分得出差別——參數語法合法但形狀可疑、篩選條件匹配零列但放寬後會匹配很多——它就該說出來。包含「此精確查詢無匹配；若移除日期篩選則有 47 筆符合」的結果，給了模型可操作的東西；光禿禿的空陣列什麼都沒給。

這一切都不代表伺服器應該默默修正模型。解讀有其限度：如果伺服器改寫參數卻不告訴任何人，模型對「發生了什麼」的心智模型就與現實脫節，下一次呼叫會建立在錯誤前提上。正確的模式是透明地解讀——把 email 解析成 customer_id，並在結果裡說明：「已將 'alice@example.com' 解讀為客戶 4711」。模型便能接受這個解讀或提出異議。伺服器的工作不是比模型更聰明，而是誠實說明「模型要求的」與「伺服器實際做的」之間的落差，讓模型的下一個假設比上一個更有根據。

## Key Takeaway

Treat every incoming tool call as the model's hypothesis about what would help, and answer it with transparent interpretation rather than silent obedience or silent failure.

## Related Concepts
- Error Taxonomies
- Schema Fidelity

## Diagram
```mermaid
flowchart TD
    A[Model Context] --> B[Tool Call Hypothesis]
    B --> C[Server Receives Call]
    C --> D{Arguments Sensible}
    D -->|No| E[Interpret And Resolve]
    D -->|Yes| F[Check Preconditions]
    E --> F
    F -->|Missing| G[Request Or Fix]
    F -->|Ready| H[Execute And Return]
```
