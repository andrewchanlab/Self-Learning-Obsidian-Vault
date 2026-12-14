---
title: "2026-12-12 - Redis - Learning Point 140"
tags:
  - learning
  - redis
created: 2026-12-12
---

# Reading a Command's Documentation Like an Engineer: Return Types, Errors, and Edge Cases

## English

Redis command documentation is unusually compact, and most of its value is in the parts people skip. Every command page lists its syntax, its time complexity, its return value, and its history of changes across versions. Reading the return value carefully prevents a whole class of bugs. For example, SET returns a simple string reply of OK on success, but with the NX option it returns a nil reply when the key already exists. A client that treats that nil as an error, or that coerces it to the string 'OK', will behave incorrectly under contention. Similarly, INCR returns an integer, but the underlying value is bounded by 64-bit signed arithmetic, and incrementing past that range produces an error rather than wrapping around silently.

Errors are part of the interface, not an afterthought. Redis replies with an error when a command is malformed, when the wrong type is stored at a key (WRONGTYPE), when a value exceeds the allowed size, or when the server is in a read-only state because it is a replica and the command is a write. These are distinct conditions with distinct remedies, and a robust client distinguishes them: retrying a WRONGTYPE error forever is pointless, whereas retrying a READONLY error after a failover may be exactly right. The error prefix in the reply is a machine-readable category, and libraries expose it precisely so that application code can branch on it.

Conditional options are where most of the subtlety lives. ZADD accepts NX, XX, GT, and LT flags that change whether the command inserts, updates, or refuses; the flags interact, and some combinations are rejected as errors. SET accepts NX, XX, EX, PX, EXAT, PXAT, and KEEPTTL, and the expiry options are mutually exclusive. GETDEL and GETEX exist because reading and then acting on a key is not atomic; using them removes a race that a GET-then-DEL sequence would leave open. Knowing that these variants exist is often more valuable than knowing the base command, because the variant is what makes the operation safe.

Version history is the other section worth reading. Redis evolves, and commands gain options over time. A client that assumes a newer option exists will fail against an older server, sometimes with a confusing error. The HELLO command and the RESP3 protocol negotiation exist partly to let clients discover what the server supports. Before relying on a flag, check the version in which it was introduced and confirm the server you will run against is at least that version. This is especially relevant in managed services, which may lag the open-source release by months.

Finally, treat the complexity note as a design constraint rather than trivia. A command documented as O(1) is safe in a hot loop; one documented as O(N) over the number of elements in a collection is safe only if N is bounded by your data model. The documentation usually tells you which N it means. Reading that sentence before writing the code is far cheaper than discovering it during an incident, when a single command on a large key freezes the single-threaded event loop for everyone.

## 中文

Redis 的命令文件異常精簡，而它大部分的價值都在人們略過的部分。每個命令頁面都列出語法、時間複雜度、回傳值，以及跨版本的變更歷史。仔細閱讀回傳值可以避免一整類 bug。例如 SET 成功時回傳簡單字串 OK，但加上 NX 選項時，若鍵已存在則回傳 nil。把那個 nil 當成錯誤、或把它強制成字串 'OK' 的客戶端，在競爭情況下就會行為錯誤。同樣地，INCR 回傳整數，但底層數值受 64 位元有號運算限制，超過範圍時會產生錯誤，而不是無聲地環繞。

錯誤是介面的一部分，不是事後補丁。命令格式錯誤、鍵上存了錯誤型別（WRONGTYPE）、數值超過允許大小，或伺服器因身為副本而處於唯讀狀態且命令是寫入時，Redis 都會回傳錯誤。這些是不同的狀況，有不同的補救方式，穩健的客戶端會加以區分：永遠重試 WRONGTYPE 毫無意義，而在故障轉移後重試 READONLY 錯誤可能完全正確。回覆中的錯誤前綴是可機讀的類別，程式庫之所以精確地暴露它，正是為了讓應用程式碼能據此分支。

條件式選項是微妙之處最集中的地方。ZADD 接受 NX、XX、GT、LT 旗標，改變命令是插入、更新還是拒絕；這些旗標會互相作用，某些組合會被當成錯誤拒絕。SET 接受 NX、XX、EX、PX、EXAT、PXAT、KEEPTTL，而各種到期選項彼此互斥。GETDEL 與 GETEX 之所以存在，是因為「先讀取、再據以行動」並非原子；使用它們可消除 GET 後 DEL 序列留下的競爭。知道這些變體存在，往往比知道基礎命令更有價值，因為讓操作變安全的正是那個變體。

版本歷史是另一個值得讀的段落。Redis 持續演進，命令會隨時間增加選項。假設較新選項存在的客戶端，對上較舊的伺服器就會失敗，有時還伴隨令人困惑的錯誤。HELLO 命令與 RESP3 協定協商之所以存在，部分就是讓客戶端能探知伺服器支援什麼。在依賴某個旗標之前，先查它是在哪個版本引入，並確認你將對上的伺服器至少是那個版本。這在託管服務上尤其相關，因為它們可能落後開源版本好幾個月。

最後，把複雜度註記當成設計約束，而不是冷知識。標為 O(1) 的命令在熱迴圈裡是安全的；標為對集合元素數量 O(N) 的命令，只有在 N 被你的資料模型限制住時才安全。文件通常會說明那個 N 指的是什麼。在寫程式碼之前先讀那句話，遠比在事故中發現它便宜得多——那時一個大鍵上的單一命令，會替所有人凍結單執行緒的事件迴圈。

## Key Takeaway

The return value, error categories, conditional flags, version history, and complexity note on a command page are the parts that keep you out of production incidents.

## Related Concepts
- Command complexity and Big-O notes
- RESP wire protocol

## Diagram
```mermaid
flowchart TD
    A[Read Command Docs] --> B[Check Return Type]
    A --> C[Check Error Categories]
    A --> D[Check Conditional Options]
    B --> E[Handle Nil vs OK]
    B --> F[Handle Integer Bounds]
    C --> G[Branch On Error Prefix]
    D --> H[Validate Flag Combinations]
```
