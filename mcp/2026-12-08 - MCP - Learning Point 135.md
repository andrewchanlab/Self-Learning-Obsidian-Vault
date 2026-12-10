---
title: "2026-12-08 - MCP - Learning Point 135"
tags:
  - learning
  - mcp
created: 2026-12-08
---

# The Empty Result Is Still a Result: Teaching the Model the Difference Between Absence and Failure

## English

One of the most common sources of confused agent behaviour is the tool that returns nothing. A search that finds no matches, a query that selects zero rows, a file that is empty — these all produce a result, but many servers return them in a way that looks indistinguishable from an error. The model then has to guess: did the tool fail, or did it succeed with nothing to report? The guess is often wrong, and the consequences compound.

Consider a tool that looks up a customer by email. If the customer does not exist, what should the server return? Returning an error with the message 'not found' teaches the model that absence is a failure, which encourages it to retry, to try a different tool, or to apologise to the user for something that is not broken. Returning an empty list teaches the model that the lookup succeeded and the answer is 'no such customer', which is the truth. The second is almost always the better design, because it lets the model distinguish between 'I asked and the answer is no' and 'I asked and something went wrong'.

This distinction matters because the two situations call for opposite responses. When a tool fails, the model should consider retrying, trying an alternative, or escalating. When a tool succeeds with an empty result, the model should accept the answer and move on. If the server conflates the two, the model cannot tell which response is appropriate, and it will often do the wrong one — retrying a lookup that will never succeed, or accepting a failure as if it were a definitive answer.

A useful rule of thumb is that absence of data is a fact about the world, while absence of a response is a fact about the transport. The first belongs in the result; the second belongs in the error. A server that respects this boundary gives the model a much cleaner picture. Concretely, this means returning an empty array rather than null, returning a structured 'no matches' result rather than a 404, and reserving error responses for situations where the tool genuinely could not do its job.

There is a second-order benefit that is easy to miss. When empty results are clearly distinguished from errors, the model can reason about them. It can say 'the search returned nothing, so perhaps the item has a different name' and try a different query. It can notice that a customer lookup returned empty and infer that the customer may not be registered. An empty result is not the end of a thought; it is often the beginning of a better one. A server that hides it behind an error throws away that opportunity.

Finally, consider the human reading the conversation afterwards. A clean separation between 'no data' and 'something broke' makes the transcript far easier to audit. When a tool call failed, it should look like a failure; when it succeeded with nothing, it should look like a success. The model, the user, and any downstream reviewer all benefit from the same clarity.

## 中文

代理行為混亂最常見的來源之一，就是什麼都沒回傳的工具。搜尋找不到相符項、查詢選出零列、檔案是空的——這些都產生了結果，但許多伺服器回傳它們的方式，看起來與錯誤無法區分。模型於是必須猜：工具是失敗了，還是成功但沒東西可報告？這個猜測往往錯，而後果會累積。

設想一個依電郵查詢客戶的工具。若客戶不存在，伺服器該回傳什麼？回傳訊息為「找不到」的錯誤，會教會模型「不存在即失敗」，促使它重試、改用其他工具，或為一件根本沒壞的事向使用者道歉。回傳空清單則教會模型「查詢成功，答案是沒有這位客戶」，而這是事實。後者幾乎總是更好的設計，因為它讓模型能區分「我問了，答案是不」與「我問了，但出了問題」。

這個區別很重要，因為兩種情況需要相反的回應。工具失敗時，模型應考慮重試、改用替代方案或上報。工具成功但結果為空時，模型應接受答案並繼續。若伺服器把兩者混為一談，模型無法判斷哪種回應恰當，往往會做錯——重試一個永遠不會成功的查詢，或把失敗當成確定答案接受。

一個有用的經驗法則是：資料的缺席是世界的事實，而回應的缺席是傳輸的事實。前者屬於結果，後者屬於錯誤。尊重這條界線的伺服器，能給模型清楚得多的影象。具體而言，這意味著回傳空陣列而非 null、回傳結構化的「無相符項」結果而非 404，並把錯誤回應保留給工具確實無法完成工作的情況。

還有一個容易忽略的二階好處。當空結果與錯誤清楚區分時，模型可以對它推理。它可以說「搜尋沒回傳東西，也許這專案有別的名稱」，然後嘗試不同查詢。它可以注意到客戶查詢回傳空，並推斷該客戶可能尚未註冊。空結果不是思考的終點，往往是更好思考的起點。把它藏在錯誤背後的伺服器，丟掉了這個機會。

最後，想想事後閱讀對話的人類。把「沒有資料」與「東西壞了」乾淨分開，讓對話紀錄更容易稽核。工具呼叫失敗時，就該看起來像失敗；成功但沒東西時，就該看起來像成功。模型、使用者與任何下游審閱者，都從同樣的清晰中受益。

## Key Takeaway

An empty result is a fact about the world and should be returned as a success, while an error should mean the tool genuinely could not do its job.

## Related Concepts
- Error taxonomies
- Failure as a first-class result

## Diagram
```mermaid
flowchart TD
    A[Tool call arrives] --> B{Data found}
    B -->|yes| C[Return result with data]
    B -->|no| D[Return empty result]
    C --> E[Model accepts answer]
    D --> E
    A --> F{Transport or system fault}
    F -->|yes| G[Return error]
    G --> H[Model retries or escalates]
    E --> I[Model moves on]
```
