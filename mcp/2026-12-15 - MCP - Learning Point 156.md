---
title: "2026-12-15 - MCP - Learning Point 156"
tags:
  - learning
  - mcp
created: 2026-12-15
---

# The Tool That Explains Itself: Returning Diagnostics Alongside Data

## English

When a tool returns data, it usually returns only the data. But the server often knows things the model would benefit from hearing: that the result was truncated, that one of the three upstream sources timed out, that the numbers are from a cache that is six hours old, that the query matched zero rows but the table exists and is empty. None of this is an error, so none of it triggers an error path, and yet it changes how the model should interpret what it just received. The question is where that information goes.

There are three plausible channels, and they differ in who reads them. The first is the payload itself: add fields like `truncated: true` or `sources_failed: ["inventory"]` alongside the data. This is the most reliable channel, because it travels with the result and the model cannot miss it — but it pollutes the shape, and a model that expects a list of records may be confused by a wrapper object. The second is a text content block: a short human-readable note appended to the structured result. Models read text naturally, so this works well, but it costs tokens and can be ignored if it is long. The third is the host-only metadata channel — the reserved `_meta` field on results and the server's logging notifications, which the host may consume without ever showing them to the model. That is appropriate for operational telemetry, not for anything the model must act on. (`annotations` are not that channel: in the 2025-06-18 schema an annotation carries `audience`, `priority` and `lastModified`, and `audience: ["assistant"]` explicitly aims it at the model.)

The rule of thumb: if a fact should change the model's next decision, it must travel in the result the model reads. If a fact should change an operator's dashboard, it belongs in logs. The common mistake is putting decision-relevant facts into logs, where they are invisible to the only agent that could act on them. A model told "0 results" will conclude the thing does not exist; a model told "0 results, but the search index was rebuilt four minutes ago and may be incomplete" will conclude something quite different and will know to retry or to ask.

Diagnostics also make the difference between an empty result and a failure legible. Many servers collapse these: no rows found and the database connection failed both return an empty list. To the model they look identical, and it will treat a broken system as an empty one — the worst possible outcome, because it will confidently report that there is nothing there. Distinguish them explicitly: an empty result is a successful call that returned zero items; a failure is an error with a message. If a partial failure occurred, say so in the result and say which part failed.

Finally, consider the confidence and provenance of what you return. If a number came from a live query, say so; if it came from a nightly aggregate, say that instead. A model cannot infer freshness from a bare integer, and it will happily present a six-hour-old figure as current. A single field like `as_of` costs almost nothing and prevents a whole class of confident wrong answers. The general principle: a tool that returns data plus a short honest account of how it got that data is far more useful than a tool that returns data alone, because the model's next move depends as much on the reliability of the answer as on the answer itself.

## 中文

當一個工具回傳資料時，它通常只回傳資料。但伺服器往往知道一些模型會受益於聽到的東西：結果被截斷了、三個上游來源中有一個逾時了、這些數字來自六小時前的快取、查詢比對到零列但表格確實存在而且目前是空的。這些都不是錯誤，所以都不會觸發錯誤路徑，然而它們會改變模型應該如何解讀剛剛收到的內容。問題在於：這些資訊該放在哪裡。

有三個看似合理的通道，差別在於誰會讀到它。第一種是放在回傳負載本身：在資料旁邊加上 `truncated: true` 或 `sources_failed: ["inventory"]` 這類欄位。這是最可靠的通道，因為它與結果同行，模型不可能漏看 —— 但它會汙染資料的形狀，而一個預期收到記錄清單的模型可能會被外層包裝物件搞混。第二種是一個文字內容區塊：在結構化結果之後附加一段簡短的、人類可讀的註記。模型閱讀文字很自然，所以這效果不錯，但它消耗 token，而且如果太長就可能被忽略。第三種是隻給 host 看的 metadata 通道 —— 結果上的保留欄位 `_meta`，以及伺服器的日誌通知；host 可以自行消化，而不必展示給模型。這適合用來傳送營運遙測，不適合傳送任何模型必須據以行動的資訊。（`annotations` 並不是這個通道：在 2025-06-18 版 schema 裡，annotation 帶有 `audience`、`priority` 與 `lastModified`，而 `audience: ["assistant"]` 正是明確指向模型的。）

經驗法則：如果某個事實應該改變模型的下一個決策，它就必須隨著模型會讀到的結果一起送出。如果某個事實應該改變操作人員的儀錶板，它就屬於日誌。常見的錯誤是把與決策相關的事實放進日誌，在那裡它對唯一能據以行動的代理而言是隱形的。被告知「0 筆結果」的模型會推論那個東西不存在；被告知「0 筆結果，但搜尋索引四分鐘前才重建、可能不完整」的模型會得出相當不同的結論，並且知道要重試或要提問。

診斷資訊也讓「空結果」與「失敗」之間的差異變得可辨識。許多伺服器把兩者混為一談：找不到任何列，以及資料庫連線失敗，都回傳空清單。對模型而言它們看起來一模一樣，於是它會把壞掉的系統當成空的系統 —— 這是最糟的結果，因為它會很有自信地回報那裡什麼都沒有。要明確區分兩者：空結果是一次成功但回傳零筆專案的呼叫；失敗是一個帶有訊息的錯誤。如果發生了部分失敗，就在結果中說明，並指出是哪一部分失敗。

最後，考慮你所回傳內容的信心與來源。如果某個數字來自即時查詢，就說出來；如果它來自每晚的彙總，就改說那個。模型無法從一個赤裸的整數推斷資料的新鮮度，它會爽快地把六小時前的數字當成目前的數字呈現。一個像 `as_of` 這樣的欄位幾乎不花成本，卻能防止一整類自信的錯誤答案。一般原則是：一個回傳資料、同時附上一段簡短誠實說明「這資料怎麼來的」的工具，遠比只回傳資料的工具更有用，因為模型的下一個動作，取決於答案本身的程度，與取決於答案可靠性的程度是一樣多的。

## Key Takeaway

Facts that should change the model's next decision must travel inside the result it reads, and distinguishing empty results from failures — with freshness and partial-failure notes — prevents confident wrong answers.

## Related Concepts
- The Empty Result Is Still a Result
- The Problem of Provenance

## Diagram
```mermaid
flowchart TD
    A[Tool produces result] --> B[Facts the server knows]
    B --> C{Who must read it}
    C -->|Model decides| D[Payload fields]
    C -->|Model reads text| E[Text content block]
    C -->|Operator only| F[Logs and annotations]
    D --> G[Result travels with data]
    E --> G
    G --> H[Model acts correctly]
    F --> I[Host may filter out]
```
