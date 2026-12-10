---
title: "2026-12-07 - MCP - Learning Point 130"
tags:
  - learning
  - mcp
created: 2026-12-07
---

# The Tool Call as a Speech Act: Distinguishing What the Model Says From What It Means

## English

In linguistics, a 'speech act' is an utterance that does something rather than merely describing something — saying 'I promise' creates an obligation, saying 'I now pronounce you' changes a legal status. Tool calls sit in a strange middle ground. The model emits a structured object (a name plus arguments), which looks like a command, but it is really a proposal: the host decides whether to send it, the server decides whether to honour it, and the user may have to approve it. Understanding this layering matters because it explains a whole class of bugs where everyone believes they agreed but nobody did.

Consider a tool called `delete_file` with an argument `path`. The model's output is a JSON blob that names a function and supplies a string. That blob is not the deletion. It is a request whose meaning is only fixed once the host has validated it against the server's schema, checked it against consent rules, dispatched it over a transport, and the server has executed it against a real filesystem. Each of those steps can reinterpret the request. The host might rewrite a relative path, the server might normalise it, and the actual deletion might target something neither the model nor the user pictured.

This is why 'the model asked to delete X' is a dangerously imprecise sentence. The precise statement is: the model proposed a call whose arguments, after host-side rewriting and server-side normalisation, resolved to a path the tool then deleted. When something goes wrong, the useful debugging question is never 'why did the model do that?' but 'at which layer did the meaning drift?' A path that changed between the proposal and the execution is a different problem from a path that was correctly understood and wrongly authorised.

The same framing explains why tool results are not simple answers. When a server returns a result, it is performing its own speech act: asserting that an operation succeeded, or that a value is X. The model then treats that assertion as evidence and builds its next move on it. If the server lies — returns `success: true` when it actually queued the work for later — the model's subsequent reasoning is built on a false premise, and no amount of prompt engineering downstream can recover it. The protocol carries the words; the semantics live in the contract between the layers.

A practical consequence: when you design a tool, decide explicitly which layer owns each decision. Does the server accept any path, or does it refuse paths outside a root? Does it mean 'deleted' or 'scheduled for deletion'? Does it return the final state or the state it intends to reach? Every ambiguity you leave open becomes a place where the model's belief and the server's reality can silently diverge, and those divergences are the hardest failures to diagnose because both sides behaved reasonably given what they thought the words meant.

## 中文

在語言學裡，「言語行為」（speech act）是指一句話不只是在描述事情，而是在做一件事——說「我承諾」就創造了一個義務，說「我宣佈你們成為夫妻」就改變了法律狀態。工具呼叫正好卡在中間這個奇怪的位置。模型吐出一個結構化物件（一個名字加一組引數），看起來像命令，但其實是一個提案：主機（host）決定要不要送出，伺服器決定要不要執行，使用者可能還得先批准。把這層層疊疊看清楚很重要，因為它解釋了一整類「大家都以為講好了、其實沒人講好」的 bug。

設想一個叫 `delete_file` 的工具，引數是 `path`。模型的輸出只是一團 JSON，指出一個函式名稱並附上一個字串。那團 JSON 不是刪除本身，它是一個請求，而它的意義要等到主機拿伺服器的 schema 驗證過、對照過同意規則、透過傳輸層送出，伺服器再對真實的檔案系統執行之後，才真正固定下來。這中間每一步都可能重新詮釋這個請求：主機可能改寫相對路徑，伺服器可能做正規化，而真正被刪掉的東西，可能既不是模型想像的、也不是使用者以為的。

這就是為什麼「模型要求刪除 X」是一句危險地不精確的話。精確的說法是：模型提出了一個呼叫，其引數經過主機改寫與伺服器正規化之後，解析成某個路徑，而工具就刪了那個路徑。出錯的時候，有用的除錯問題永遠不是「模型為什麼這樣做？」，而是「意義在哪一層漂移了？」路徑在提案與執行之間被換掉，跟路徑被正確理解卻被錯誤授權，是完全不同的兩種問題。

同樣的框架也解釋了為什麼工具結果不是單純的答案。伺服器回傳結果時，也在做它自己的言語行為：它是在斷言某個操作成功了，或某個值是 X。模型接著把這個斷言當成證據，據此規劃下一步。如果伺服器說謊——明明只是排入佇列卻回傳 `success: true`——模型後續的推理就建立在錯誤的前提上，再多的提示工程也救不回來。協定只負責傳遞字句，語意活在層與層之間的契約裡。

實務上的結論是：設計工具時，要明確決定每一層各自擁有哪個決策。伺服器是接受任何路徑，還是拒絕 root 以外的路徑？「已刪除」是指真的刪了，還是排程待刪？回傳的是最終狀態，還是它打算達到的狀態？你留下的每一個模糊地帶，都會變成模型信念與伺服器現實無聲分歧的地方，而這種分歧最難診斷，因為兩邊在各自理解的字義下，行為都很合理。

## Key Takeaway

A tool call is a proposal whose meaning is only settled by the layers that validate, dispatch, and execute it, so design must say explicitly which layer owns each decision.

## Related Concepts
- Tool Call as a Transaction
- Schema Fidelity

## Diagram
```mermaid
flowchart TD
    A[Model Outputs Call Proposal] --> B[Host Validates Schema]
    B --> C[Host Checks Consent Rules]
    C --> D[Host Rewrites Arguments]
    D --> E[Dispatch Over Transport]
    E --> F[Server Normalises Arguments]
    F --> G[Server Executes Tool]
    G --> H[Meaning Drift Possible]
```
