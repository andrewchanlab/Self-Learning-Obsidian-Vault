---
title: "2026-11-19 - MCP - Learning Point 77"
tags:
  - learning
  - mcp
created: 2026-11-19
---

# When the Host Is the Adversary: Trusting a Server You Did Not Write

## English

Most MCP discussions frame the server as the untrusted party and the host as the guardian. That is the common case: you install a third-party server, and you want to be sure it cannot exfiltrate your files or run arbitrary commands. But the trust relationship is symmetric in a way that is easy to miss. From the server's point of view, the host is also an untrusted peer. The host decides what arguments to pass, what context to include, and what to do with the results. A server that blindly trusts its inputs — because 'the host is the user's own client' — is leaving a wide door open.

Consider a server that runs SQL. If it trusts the host to send only well-formed queries, it will happily execute `DROP TABLE users` when the model, prompted by a malicious document it just read, decides that is the right call. The server's job is not to assume the model is well-behaved; it is to enforce its own policy at its own boundary. This means validating every argument against the declared schema (not just checking types, but checking ranges, allowed values, and authorisation), and applying least privilege at the database level: use a read-only role for read tools, a narrowly scoped write role for write tools, and never a superuser connection.

A subtler problem is that the server cannot tell whether a request really came from the user or from a prompt injection that hijacked the model. From the server's side, both look identical: a JSON-RPC `tools/call` with certain arguments. This means any decision that requires knowing the user's true intent must be made by the host, before the call is dispatched — for example, a confirmation dialog for destructive tools. The server's complementary responsibility is to make that decision easy: mark destructive tools clearly in their descriptions, keep dangerous operations in separate tools rather than overloading a generic one, and return errors that explain what policy was violated rather than silently succeeding.

There is also a supply-chain dimension. A server is code you run, often with access to credentials and local resources. If you install one from a registry, you are trusting the publisher, the build pipeline, and every dependency. The official MCP Registry (currently in preview) is meant to make this trust explicit: it hosts `server.json` metadata and authenticates publishers via reverse-DNS namespaces proven by GitHub auth, DNS TXT proof records (ECDSA P-384), or an HTTP `/.well-known/mcp-registry-auth` proof record (Ed25519). Note that the registry publishes metadata and authenticates namespace ownership; it does not sign the server manifest itself, and it does not scan server code — that is delegated to package registries and downstream aggregators. The underlying principle is nevertheless older than MCP: treat every server as a separate security principal with its own identity, its own credentials, and its own blast radius. Running two unrelated servers in the same process, sharing the same environment variables, defeats that separation.

In short, the right mental model is not 'trusted host, untrusted server' but 'two mutually suspicious parties with an explicit contract'. The host validates what the server claims it can do; the server validates what the host asks it to do. Both sides should assume the other might be compromised, buggy, or simply confused by a cleverly crafted input. Designing for that assumption is what turns a demo into something you can actually deploy.

## 中文

大部分關於 MCP 的討論，都把伺服器當成不可信的一方，把主機當成守護者。這是最常見的情況：你安裝了一個第三方伺服器，想確保它不會偷你的檔案或執行任意指令。但這種信任關係其實是對稱的，只是很容易被忽略。從伺服器的角度來看，主機同樣是不可信的對端。主機決定要傳什麼參數、要包含什麼上下文、要怎麼處理結果。如果伺服器因為「主機是使用者自己的客戶端」就盲目信任輸入，那就等於把大門敞開。

想像一個執行 SQL 的伺服器。如果它信任主機會只送格式正確的查詢，那麼當模型讀到一份惡意文件、被裡面的指示影響，決定執行 `DROP TABLE users` 時，它也會照做。伺服器的職責不是假設模型會乖乖聽話，而是在自己的邊界上執行自己的政策。這代表要對每一個參數做符合宣告結構定義的驗證（不只是檢查型別，還要檢查範圍、允許值、授權），並且在資料庫層面套用最小權限：讀取工具用唯讀角色，寫入工具用範圍很窄的寫入角色，永遠不要用超級使用者連線。

更微妙的問題是，伺服器無法分辨一個請求究竟真的來自使用者，還是來自劫持了模型的提示注入（prompt injection）。從伺服器這邊看，兩者長得一模一樣：一個帶有某些參數的 JSON-RPC `tools/call`。這代表任何需要知道使用者真正意圖的決定，都必須由主機在派送呼叫之前做出——例如對具破壞性的工具跳出確認對話框。伺服器相對應的責任，是讓這個決定變得容易：在工具描述裡清楚標示具破壞性的工具、把危險操作放在獨立工具裡而不是塞進一個萬用工具、回傳能說明違反了哪條政策的錯誤，而不是默默成功。

還有一個供應鏈的面向。伺服器是你執行的程式碼，而且往往能存取憑證和本機資源。如果你從註冊表安裝一個伺服器，你信任的是發佈者、建置流程，以及每一個相依套件。MCP 生態系朝註冊表和簽章清單發展，就是想讓這份信任變得明確，但背後的原則比 MCP 更古老：把每一個伺服器都當成獨立的安全主體，有自己的身分、自己的憑證、自己的影響範圍。把兩個不相關的伺服器跑在同一個行程裡、共用同一組環境變數，就破壞了這層隔離。

總之，正確的心智模型不是「可信主機、不可信伺服器」，而是「兩個互相懷疑的對端，靠一份明確的契約合作」。主機驗證伺服器宣稱自己能做什麼；伺服器驗證主機要求它做什麼。雙方都應該假設對方可能被入侵、可能有 bug，或者只是被精心設計的輸入搞糊塗了。為這個假設而設計，才是把示範變成真正可以上線的東西的關鍵。

## Key Takeaway

Trust in MCP is mutual, not one-directional: a server must validate its inputs and enforce its own least-privilege policy just as carefully as the host vets the server.

## Related Concepts
- Prompt injection via tool output
- Least privilege at the tool boundary

## Diagram
```mermaid
flowchart TD
    A[Host sends tools call] --> B[Server validates arguments]
    B --> C{Schema and policy pass}
    C -->|No| D[Reject request]
    C -->|Yes| E[Apply least privilege role]
    E --> F[Execute tool]
    F --> G[Return result]
    A --> H[Host confirms destructive tools]
```
