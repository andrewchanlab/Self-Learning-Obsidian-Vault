---
title: "2026-11-29 - MCP - Learning Point 109"
tags:
  - learning
  - mcp
created: 2026-11-29
---

# What the Model Does Between Two Tool Calls: The Orchestration Loop

## English

Most discussions of MCP focus on a single tool call: the model asks, the server answers. But real conversations are loops, and the interesting engineering lives in the gap between one result and the next request. After a tool result block comes back, the host does not simply hand it to the model and wait. It appends the result to the conversation transcript, re-runs the model with the enlarged context, and parses whatever comes out — which may be prose, another tool call, or several tool calls batched together. That outer loop is owned by the host, not by the protocol. MCP defines the shape of a single request and response; it says nothing about how many rounds you get, when to stop, or what to do when the model keeps asking for the same thing.

A concrete example makes the loop visible. Suppose a user asks an agent to fix a failing test. Turn one: the model calls a filesystem tool to read the test file. The host executes it, appends the file contents, and calls the model again. Turn two: the model calls a shell tool to run the test suite. Turn three: the model reads the stack trace and calls an edit tool. Each of those is a separate model inference with a growing transcript, and each one costs tokens and latency. The loop terminates when the model emits a message with no tool calls, or when the host decides to stop — a step budget, a wall-clock deadline, or a user pressing cancel.

The host's stop conditions matter more than they look. Without a maximum-iteration cap, a model that misreads a result can loop indefinitely, re-calling the same tool with the same arguments and burning budget. Mature hosts therefore track a per-conversation step counter, detect repeated identical calls, and surface a clear message to the user when the cap is hit rather than silently truncating. Some hosts also allow parallel tool calls in a single turn: the model emits several call blocks at once, the host fans them out concurrently, and all results are appended before the next inference. That is a host-side optimisation — the protocol permits it because each call has its own JSON-RPC id, but nothing in MCP requires the host to parallelise.

The loop also explains a common confusion: why a tool that 'works' in isolation can fail in a chain. If tool A returns a 40,000-token document and tool B needs a specific line from it, the model must hold that document in context across the intervening inference. When the transcript grows past the window, the host may summarise or truncate earlier turns, and the detail tool B needed can vanish before B ever runs. The failure looks like a bad tool, but it is really a loop-level context management problem.

So when debugging an agent, ask three questions in order: what did the model see when it chose this call, what did the host append after the previous call, and what stopped the loop. The protocol is usually innocent. The orchestration around it is where the bugs live.

## 中文

大部分人講 MCP，都係聚焦喺單一次工具呼叫：模型問，伺服器答。但真實對話係一個循環，而最有趣嘅工程問題，正正藏喺「上一個結果」同「下一個請求」之間嗰段空隙。當一個工具結果區塊返嚟之後，宿主並唔係簡單噉交畀模型然後等。佢會將結果附加到對話紀錄，用變大咗嘅上下文重新執行模型，再解析出嚟嘅嘢——可能係一段文字、可能係另一個工具呼叫、亦可能係幾個綁埋一齊嘅工具呼叫。呢個外層循環係由宿主擁有，唔係由協議擁有。MCP 只定義單一請求同回應嘅形狀；佢完全冇講你可以有幾多輪、幾時要停、或者模型不斷問同一樣嘢嗰陣應該點做。

用個具體例子就睇得出個循環。假設用戶叫一個 agent 去修一個失敗嘅測試。第一輪：模型呼叫檔案系統工具去讀測試檔。宿主執行佢，附加檔案內容，再叫模型。第二輪：模型呼叫 shell 工具去跑測試套件。第三輪：模型讀 stack trace，然後呼叫編輯工具。以上每一個都係獨立嘅模型推論，對話紀錄越滾越大，每一個都要花 token 同延遲。循環會喺模型輸出一則冇工具呼叫嘅訊息時結束，或者喺宿主決定要停嗰陣結束——例如步數上限、實際時間死線，或者用戶撳取消。

宿主嘅停止條件比表面睇落重要得多。冇最大迭代上限嘅話，一個睇錯結果嘅模型可以無限迴圈，用同樣嘅參數重複呼叫同一個工具，不斷燒預算。成熟嘅宿主 therefore 會為每個對話記住步數計數器、偵測重複嘅相同呼叫，並喺撞到上限嗰陣清楚噉話畀用戶知，而唔係靜靜雞截斷。有啲宿主亦容許喺同一輪入面並行工具呼叫：模型一次過發出幾個呼叫區塊，宿主並發分派，所有結果喺下一次推論之前一齊附加。呢個係宿主層面嘅優化——協議容許咁做，係因為每個呼叫都有自己嘅 JSON-RPC id，但 MCP 冇要求宿主一定要並行。

呢個循環亦解釋咗一個常見嘅困惑：點解一個獨立用「行得通」嘅工具，喺鏈條入面會失敗。如果工具 A 返一份四萬 token 嘅文件，而工具 B 需要入面某一特定行，模型就要喺中間嗰次推論入面一路揸住份文件。當對話紀錄超出視窗，宿主可能會摘要或者截斷較早嘅輪次，而工具 B 需要嘅細節可能喺 B 未跑之前就已經消失。個失敗睇落似係工具唔得，但實際上係循環層面嘅上下文管理問題。

所以，debug 一個 agent 嘅時候，順序問三條問題：模型揀呢個呼叫嗰陣，佢睇到啲乜；上一個呼叫之後，宿主附加咗啲乜；同埋係乜嘢令個循環停低。協議通常係無辜嘅。Bug 住喺佢周圍嘅編排度。

## Key Takeaway

MCP defines one request and one response; the loop that chains them together — its step budget, its context growth, and its stop conditions — belongs to the host, and that is where most agent failures actually originate.

## Related Concepts
- Host orchestration loop
- Context growth across turns

## Diagram
```mermaid
flowchart TD
    A[User Request] --> B[Host Calls Model]
    B --> C{Model Output}
    C -->|Prose| D[Return To User]
    C -->|Tool Call| E[Host Executes Tool]
    E --> F[Append Result To Transcript]
    F --> G{Stop Condition}
    G -->|Continue| B
    G -->|Cap Or Cancel| D
```
