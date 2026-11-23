---
title: "2026-11-21 - MCP - Learning Point 84"
tags:
  - learning
  - mcp
created: 2026-11-21
---

# Local Versus Remote Servers: The Same Protocol, Two Different Worlds

## English

An MCP server running as a local subprocess and an MCP server running as a remote HTTP endpoint speak the same protocol, expose the same primitives, and can be described by the same schemas — yet almost every practical property of the two is different. Latency, failure modes, cost, privacy, deployment, and debugging all change when you cross that line. Understanding the split is essential because most real MCP deployments end up mixing both, and the bugs you get from treating them as interchangeable are subtle.

Start with the wire. A local server speaks stdio: the host writes JSON-RPC messages to the child process's stdin and reads responses from its stdout, typically one message per line (newline-delimited JSON). There is no network, no TLS, no DNS, no port. The transport is a pipe, which means the failure mode of the connection is the failure mode of the process: if the process dies, the pipe closes, and the host sees EOF. A remote server speaks streamable HTTP: the host makes HTTP requests, the server responds with JSON or with a server-sent-events stream, and the connection can fail in every way a network can fail — timeouts, resets, TLS errors, proxies, DNS. Local failures are binary and immediate; remote failures are graded and slow.

Then there is state. A local server is one process per host, launched with a known environment, owning whatever files it owns. It can hold in-memory state across the whole session because it lives exactly as long as the session does. A remote server is shared: many hosts, many users, possibly many tenants, all hitting the same endpoint. It cannot assume it is the only server the host is talking to, and it cannot assume its memory persists between requests unless it has its own storage. The host has to think about session identity in a way it never does for a local child process — a topic that gets its own design questions about who the server is actually talking to.

Privacy flips completely. A local server keeps data on the machine: the file it reads, the database it queries, the secret it holds all stay local. A remote server sees whatever the host sends it, and the host has no way to un-send it. That means the same tool — say, "search my notes" — is a private operation locally and a data-egress operation remotely. Builders who move a server from local to remote often forget this, and users who install a remote server often do not realise they have just exported their data to a third party. The protocol does not warn you; the host has to.

Cost and latency follow the same split. A local tool call is a pipe write and a pipe read; the overhead is microseconds to milliseconds. A remote tool call is a full network round trip, possibly with TLS handshakes, auth token refresh, and load-balancer hops; the overhead is tens to hundreds of milliseconds before the server does any work. That changes which tools are worth calling in a loop, which ones should be batched, and how aggressive the host's timeouts need to be. It also changes the failure economics: a local call that fails costs nothing, a remote call that fails may have already cost money at the far end.

The practical lesson is to know which side of the line each server lives on and to design for it. Local servers should be treated as extensions of the host's own process — supervised, restarted, and trusted roughly as much as the host itself. Remote servers should be treated as third-party APIs — authenticated, rate-limited, monitored, and assumed to be able to disappear. When you build a server, decide early which world it is for, because the answer shapes the transport, the state model, the auth story, and the error handling. When you operate a host, make the distinction visible to the user, because "this tool runs on your laptop" and "this tool sends your data to a server" are not the same promise.

## 中文

一個以本機子程式形式執行嘅 MCP 伺服器，同一個以遠端 HTTP 端點形式執行嘅 MCP 伺服器，講同一套協定、暴露同一組原語、可以用同一套 schema 描述——但佢哋幾乎所有實際屬性都唔同。延遲、失敗模式、成本、私隱、部署、除錯，全部都會喺跨越嗰條界線時改變。理解呢個分野係必要的，因為大部分真實嘅 MCP 部署最終都會混合兩種，而將佢哋當成可互換所帶嚟嘅 bug 係好微妙嘅。

先講線路。本機伺服器講 stdio：host 將 JSON-RPC 訊息寫入子程式嘅 stdin，再從佢嘅 stdout 讀回應，通常每行一個訊息（換行分隔嘅 JSON）。冇網路、冇 TLS、冇 DNS、冇埠。傳輸係一條管道，即係話連線嘅失敗模式就係程式嘅失敗模式：程式一死，管道就閂，host 就見到 EOF。遠端伺服器講 streamable HTTP：host 發 HTTP 請求，伺服器用 JSON 或者 server-sent-events 串流回應，而連線可以用任何網路方式失敗——逾時、重置、TLS 錯誤、代理、DNS。本機失敗係二元同即時嘅；遠端失敗係分級同緩慢嘅。

然後係狀態。本機伺服器係每個 host 一個程式，用已知嘅環境啟動，擁有佢擁有嘅檔案。佢可以喺整個工作階段期間儲存記憶體狀態，因為佢嘅壽命正好同工作階段一樣。遠端伺服器係共享嘅：好多 host、好多使用者、可能好多租戶，全部打同一個端點。佢唔可以假設自己係 host 唯一對話緊嘅伺服器，亦唔可以假設佢嘅記憶喺請求之間會保留，除非佢自己有儲存。host 要用一種佢對本機子程式從來唔需要嘅方式去思考工作階段身分——呢個題目本身就有關於「伺服器其實同邊個對話緊」嘅設計問題。

私隱完全反轉。本機伺服器將資料留喺機器上面：佢讀嘅檔案、佢查嘅資料庫、佢揸嘅秘密，全部留喺本機。遠端伺服器見到 host 送俾佢嘅一切，而 host 冇辦法收回。咁即係話同一個工具——例如「搜尋我嘅筆記」——喺本機係一個私人操作，喺遠端就係一個資料外洩操作。將伺服器由本機搬去遠端嘅開發者經常忘記呢點，而安裝遠端伺服器嘅使用者亦經常唔為意自己啱啱將資料輸出咗俾第三方。協定唔會警告你；host 要。

成本同延遲都跟同一個分野。本機工具呼叫係一次管道寫入加一次管道讀取；開銷係微秒到毫秒。遠端工具呼叫係一個完整網路來回，可能仲有 TLS 握手、認證權杖更新、負載平衡器跳轉；開銷係幾十到幾百毫秒，而且係喺伺服器做任何工作之前。咁會改變邊啲工具值得喺迴圈裡面呼叫、邊啲應該批次處理、host 嘅逾時要幾進取。佢亦改變失敗嘅經濟學：一個失敗嘅本機呼叫唔使錢，一個失敗嘅遠端呼叫可能已經喺對面使咗錢。

實際嘅教訓係：要知道每個伺服器喺界線嘅邊一邊，並且為佢設計。本機伺服器應該當成 host 自己程式嘅延伸——受監督、會重啟、信任程度大約同 host 本身一樣。遠端伺服器應該當成第三方 API——要認證、要限流、要監控、要假設佢會消失。當你建立一個伺服器，要早啲決定佢係為邊個世界而設，因為答案會塑造傳輸、狀態模型、認證故事同錯誤處理。當你營運一個 host，要令呢個區分對使用者可見，因為「呢個工具喺你部電腦度跑」同「呢個工具將你嘅資料送去一個伺服器」唔係同一個承諾。

## Key Takeaway

Local and remote MCP servers share a protocol but differ in latency, state, privacy, and failure modes, so design each for the world it actually lives in.

## Related Concepts
- Transport Deep Dive: stdio Pipes vs Streamable HTTP
- Offline and Local-First MCP: Tools When the Network Is Not There

## Diagram
```mermaid
flowchart TD
    A[MCP Host] --> B{Transport Choice}
    B --> C[Local Server]
    B --> D[Remote Server]
    C --> E[stdio Pipe]
    D --> F[Streamable HTTP]
    E --> G[Process Bound State]
    F --> H[Shared Network State]
    G --> I[Binary Immediate Failures]
    H --> J[Graded Slow Failures]
```
