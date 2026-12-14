---
title: "2026-12-12 - MCP - Learning Point 147"
tags:
  - learning
  - mcp
created: 2026-12-12
---

# The Server's Clock and the Model's Clock Are Not the Same

## English

An MCP server lives in real time. It has timers, connections that drop, caches that expire, and data that changes between calls. The model lives in token time: it experiences a conversation as a sequence of messages with no wall-clock stamps, and it has no direct perception of how long anything took. When these two clocks disagree, strange things happen. The model calls a tool, the server takes forty seconds, the host eventually returns the result, and the model has no idea whether forty seconds or forty milliseconds passed. It may decide the operation was slow and avoid it next time, or assume it was instant and call it again in the same turn. Neither conclusion is grounded in anything the model was told.

This asymmetry is the root of several failure patterns. Consider a tool that reads a file which another process is rewriting. At 10:00 it returns version A; at 10:01 it returns version B. The model sees two results and has no way to know which is current, because neither result carries a timestamp unless the server puts one there. The model's belief about the file is now a superposition of two truths, and it will resolve the conflict by recency of position in the transcript, not recency of the underlying fact. Servers that care about this include an explicit version or timestamp field in every result, so the model can reason about staleness rather than guess.

A second pattern is the cache that outlives its truth. Servers often cache expensive lookups for performance. If the cache key does not include a notion of when the data was fetched, the model can be handed a stale answer that looks identical to a fresh one. The model has no way to distinguish them. The honest fix is to surface the age of the data — even a coarse "fetched at" field — so the model can decide whether to trust it or ask for a refresh. Hiding the age is a form of lying by omission, and the model will believe the lie because it has no other source.

A third pattern is the timeout mismatch. The host may impose a timeout shorter than the server's natural operation time, cancelling the call and returning an error. The model sees a failure and may retry, but the server may have already completed the work. Now the side effect has happened twice. This is why idempotency and cancellation semantics matter, but it is also a clock problem: the host's deadline and the server's duration are measured on different clocks and neither party communicates its clock to the other. A server that knows its operations are slow can advertise an expected duration, letting the host set a sensible deadline instead of a default one.

Finally, consider what the model does with time across a long conversation. It has no sense of how long the session has lasted, how long ago a fact was retrieved, or whether a resource it read an hour ago is still valid. Servers that serve time-sensitive data should treat every result as a small time capsule: include when it was produced, what it is valid until, and what would invalidate it. This turns the model from a guesser about freshness into a reasoner about it. The protocol does not require this, but the protocol also does not prevent it, and the difference between a server that stamps its results and one that does not is the difference between a model that can be careful and one that cannot.

## 中文

MCP 伺服器活在真實時間裡。它有計時器、會斷的連線、會過期的快取，以及兩次呼叫之間會改變的資料。模型則活在 token 時間裡：它把對話體驗為一連串沒有牆鐘時間戳的訊息，並且無法直接感知任何事花了多久。當這兩個時鐘不一致，怪事就會發生。模型呼叫一個工具，伺服器花了四十秒，主機最終回傳結果，而模型完全不知道過了四十秒還是四十毫秒。它可能判定操作很慢，下次避開；或假設是即時的，在同一回合再呼叫一次。兩個結論都沒有任何它被告知的東西作為根據。

這種不對稱是幾種失敗模式的根源。設想一個工具讀取另一個程序正在改寫的檔案。十時正它回傳版本 A；十時零一分回傳版本 B。模型看到兩個結果，卻無法知道哪個是現行的，因為除非伺服器放進去，否則兩個結果都不帶時間戳。模型對該檔案的信念現在是兩個真相的疊加，而它會按對話紀錄中的位置近因、而非底層事實的近因來解決衝突。在意這點的伺服器會在每個結果中明確包含版本或時間戳欄位，讓模型可以推理資料的新舊，而不是猜。

第二種模式是活得比真相更久的快取。伺服器常為效能而快取昂貴的查詢。若快取鍵不包含資料何時取得的概念，模型可能拿到一個看起來與新鮮答案一模一樣的過時答案，而它無法區分。誠實的修正方法是把資料年齡表面化——即使只是一個粗略的「取得於」欄位——讓模型可以決定是否信任它，或要求刷新。隱藏年齡是一種以省略方式說謊，而模型會相信這個謊，因為它沒有其他來源。

第三種模式是超時不匹配。主機可能施加一個比伺服器自然操作時間更短的超時，取消呼叫並回傳錯誤。模型看到失敗，可能重試，但伺服器可能已經完成工作。現在副作用發生了兩次。這就是為何冪等性和取消語義重要，但它同時是時鐘問題：主機的期限和伺服器的時長在不同的時鐘上量度，而雙方都沒有把自己的時鐘告知對方。知道自己操作緩慢的伺服器可以公布預期時長，讓主機設定合理的期限，而非用預設值。

最後，想想模型在長對話中如何處理時間。它不知道會話持續了多久、某個事實多久之前取得、或它一小時前讀取的資源是否仍然有效。提供時間敏感資料的伺服器，應把每個結果當成一個小時間膠囊：包含何時產生、有效至何時、以及甚麼會令它失效。這把模型從對新鮮度的猜測者，變成對新鮮度的推理者。協議不要求這樣做，但協議也不阻止；而一個為結果蓋時間戳的伺服器，與一個不蓋的伺服器之間，就是一個可以謹慎的模型與一個不能謹慎的模型之間的分別。

## Key Takeaway

Servers run on wall-clock time while models perceive only token order, so results that do not carry their own timestamps and validity windows force the model to guess about freshness it cannot observe.

## Related Concepts
- Resource Subscriptions and Live Data
- Tool Result Caching

## Diagram
```mermaid
flowchart TD
    A[Model calls tool] --> B[Server runs in real time]
    B --> C[Delay and data change]
    C --> D[Host returns result]
    D --> E[Model sees no timestamp]
    E --> F[Model guesses recency]
    F --> G[Stale or wrong belief]
    B --> H[Server adds timestamp and version]
    H --> D
```
