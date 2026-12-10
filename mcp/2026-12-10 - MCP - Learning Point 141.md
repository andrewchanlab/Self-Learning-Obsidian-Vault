---
title: "2026-12-10 - MCP - Learning Point 141"
tags:
  - learning
  - mcp
created: 2026-12-10
---

# Teaching a Model to Read Your Errors: The Grammar of Failure Messages

## English

When a tool fails, the model does not see an exception. It sees text — a string of characters in a result block — and it must decide what to do next based entirely on that text. This makes error messages a kind of interface, and like any interface, they can be designed well or badly. A stack trace is a message written for a developer with a debugger. A model has no debugger. It has the conversation, and it will read your error string as instructions about what to try next.

Consider two ways a database tool might report a constraint violation. The first returns `psycopg2.errors.UniqueViolation: duplicate key value violates unique constraint "users_email_key"`. A human engineer recognises this instantly. A model may or may not: it has to parse a library-specific class name, infer that the constraint is on email, and guess that the fix is to use a different email or to update the existing row. The second returns `Cannot create user: an account with this email already exists. Use update_user to modify the existing account, or choose a different email.` The second is longer, but it tells the model what happened, why, and what the plausible next moves are. The model can act on it.

Good error messages for models share a few properties. They name the failure in domain terms rather than implementation terms. They say what was attempted and what the world looked like when it failed. They distinguish recoverable from unrecoverable errors, because a model that treats a permanent failure as transient will retry forever, and a model that treats a transient failure as permanent will give up too early. And they suggest, without demanding, a next step — not because the model must follow it, but because a suggested next step anchors the model's reasoning in a productive direction.

There is a subtle trap here. An error message that is too prescriptive becomes a kind of prompt injection from the server into the model. If every error says "call `retry_with_admin`," the model may call it even when it should not, especially if the situation is ambiguous. The right balance is to describe the situation richly and offer options rather than commands. The model should leave the error message understanding the problem, not following a script.

A useful discipline is to write error messages as if for a competent colleague who has just joined the team and has no access to your source code. What would they need to know to make a good decision? What would confuse them? What would make them do something dangerous? The model is, in a sense, exactly that colleague: capable, well-intentioned, and missing the context you have. The error message is your only chance to give it that context.

## 中文

當一件工具失敗，模型看到的不是一個 exception（例外）。它看到的是一段文字——結果區塊裡的一串字元——而它必須完全根據這段文字去決定下一步點做。這令錯誤訊息成為一種介面，而好像任何介面一樣，它可以設計得好，也可以設計得差。Stack trace 是寫給一個有 debugger 的開發者看的訊息。模型冇 debugger。它只有對話，而它會把你那段錯誤字串當成關於「下一步試咩」的指示來讀。

想想一個資料庫工具可以用兩種方式報告約束違反。第一種回傳 `psycopg2.errors.UniqueViolation: duplicate key value violates unique constraint "users_email_key"`。人類工程師一眼就認得。模型就未必：它要解析一個函式庫專屬的類別名，推斷約束係關於 email，再猜修法是換一個 email 或者更新現有那一行。第二種回傳 `Cannot create user: an account with this email already exists. Use update_user to modify the existing account, or choose a different email.` 第二種長啲，但它吿訴模型發生了咩事、為何、以及有咩合理的下一步。模型可以據此行動。

寫給模型看的良好錯誤訊息有幾個共通性質。它們用領域詞彙而非實作詞彙去命名失敗。它們講清楚嘗試了咩，以及失敗時世界係咩樣。它們區分可復原與不可復原的錯誤，因為一個把永久失敗當成暫時性的模型會無限重試，而一個把暫時性失敗當成永久性的模型會太早放棄。它們會建議（而非命令）一個下一步——不是因為模型必須跟隨，而是因為一個建議的下一步會把模型的推理錨定在一個有建設性的方向。

這裡有個微妙的陷阱。一段過度指令化的錯誤訊息，會變成伺服器對模型的一種 prompt injection（提示注入）。如果每個錯誤都寫「呼叫 `retry_with_admin`」，模型可能在唔應該的時候都照叫，尤其當情況含糊時。正確的平衡是豐富地描述處境、提供選項而非命令。模型離開錯誤訊息時應該係「明白咗個問題」，而唔係「跟住個劇本做」。

一個實用的紀律：把錯誤訊息當成寫給一位剛加入團隊、冇你原始碼權限、但好有能力的同事。他們需要知道咩才做得出好決定？咩會令他們困惑？咩會令他們做出危險的事？模型某程度上正正就係那位同事：有能力、出於好意、但缺少你手上的上下文。錯誤訊息就是你唯一一次把上下文交給它的機會。

## Key Takeaway

A model reads your error string as instructions for what to try next, so error messages are an interface that must be designed, not just emitted.

## Related Concepts
- Error Taxonomies
- Failure Is a First-Class Result

## Diagram
```mermaid
flowchart TD
    A[Tool fails] --> B[Model sees error text]
    B --> C[Model parses message]
    C --> D[Model infers cause]
    D --> E[Model decides next action]
    E --> F[Recoverable retry]
    E --> G[Unrecoverable give up]
    E --> H[Suggested next step]
    F --> E
    G --> E
```
