---
title: "2026-12-07 - Redis - Learning Point 124"
tags:
  - learning
  - redis
created: 2026-12-07
---

# Client-Side Data Modeling: Serialization Choices Decide Your Compatibility

## English

Redis stores bytes, not objects. Everything you put in a key is a string of bytes that Redis never interprets beyond the type-level operations you invoke, which means the decision about how to turn your application's data into bytes is entirely yours — and it is one of the least reversible decisions you will make. The two broad camps are human-readable formats such as JSON and binary formats such as MessagePack, Protobuf, or a custom packed layout. JSON is debuggable with redis-cli and portable across languages, but it is verbose: field names repeat in every record, numbers become text, and parsing costs CPU on every read. Binary formats are compact and fast but opaque, so a stray GET in a terminal shows you gibberish, and any schema change needs a migration story.

The sharper problem is schema evolution. Suppose you store user profiles as JSON and later add a field. Old records lack it, so every reader must tolerate missing fields — usually fine. But if you change a field's type, or rename it, you have a mixed population of records in the same keyspace with no version marker to tell them apart. The standard remedy is to embed a version number in the payload or in the key name, and to write readers that handle every version they might encounter. Without this, a rollout becomes a data migration emergency.

Hashes deserve special mention because they let you avoid serialization for simple records. Instead of storing one JSON blob under user:42, you can store a hash with fields like name, email, and created_at. Then you can read or update a single field without deserializing the whole record, and HSET of one field does not clobber the others. The trade-off is that hash fields are flat strings — no nesting — and every field carries per-entry overhead, so very wide hashes are less memory-efficient than one packed blob. For records that are always read whole, a single serialized value is often cheaper; for records where you frequently touch one attribute, a hash wins.

Watch out for numeric fidelity. JSON numbers are doubles in many parsers, so a 64-bit integer identifier can silently lose precision when it round-trips. Storing IDs as strings avoids this. Similarly, timestamps stored as floats can accumulate rounding error; store integer milliseconds instead. These sound like trivia until an order ID collides with another because two large integers mapped to the same double.

Finally, consider whether compression and serialization should be separate layers. Compressing a JSON blob and storing it as one value is simple and often effective, but it rules out partial reads. The general principle is to model for your access pattern first: if you always read the whole thing, one blob is fine; if you read pieces, use a hash or split into multiple keys; and either way, put a version marker in the data so the next schema change is a code change, not an outage.

## 中文

Redis 儲存的是位元組，不是物件。你放進 key 的一切都是一串位元組，除了你呼叫的型別層級操作之外，Redis 從不詮釋它，這意味著「如何把應用程式的資料變成位元組」完全由你決定——而這是你所做過最難回頭的決定之一。兩大陣營分別是人類可讀的格式（如 JSON）與二進位格式（如 MessagePack、Protobuf 或自訂的打包佈局）。JSON 可以用 redis-cli 直接看懂、跨語言可攜，但它很囉唆：欄位名稱在每筆記錄裡重複、數字變成文字、每次讀取都要花 CPU 解析。二進位格式緊湊又快速，但不可讀，在終端機裡隨手 GET 只會看到亂碼，而且任何 schema 變更都需要一套遷移方案。

更棘手的問題是 schema 演進。假設你把使用者資料存成 JSON，後來新增一個欄位。舊記錄沒有它，所以每個讀取端都必須容忍缺欄位——這通常沒問題。但如果你改變某個欄位的型別、或替它改名，同一個 keyspace 裡就會混雜著不同版本的記錄，而且沒有任何版本標記可以區分。標準補救方式是在內容裡或 key 名稱裡嵌入版本號，並讓讀取端能處理它可能遇到的所有版本。少了這一層，一次上線就會變成資料遷移的緊急事故。

Hash 值得特別一提，因為它讓簡單記錄免於序列化。與其在 user:42 底下存一整塊 JSON，你可以存一個帶有 name、email、created_at 等欄位的 hash。這樣你就能讀取或更新單一欄位，而不必反序列化整筆記錄，而且對某個欄位做 HSET 不會蓋掉其他欄位。代價是 hash 的欄位都是平坦的字串——不能嵌套——而且每個欄位都有逐條目的額外開銷，所以非常寬的 hash 比一整塊打包內容更不省記憶體。對於總是整筆讀取的記錄，單一序列化值通常更便宜；對於經常只碰某個屬性的記錄，hash 勝出。

要注意數值精確度。許多解析器把 JSON 數字當成 double，所以一個 64 位元的整數識別碼在來回轉換時可能悄悄失去精度。把 ID 存成字串就能避免。同樣地，用浮點數存時間戳可能累積捨入誤差；改存整數毫秒。這些聽起來像冷知識，直到某天兩個大整數因為都被映射到同一個 double 而導致訂單 ID 撞號。

最後，想想壓縮與序列化是否該分成兩層。把 JSON 內容壓縮後存成單一值很簡單、通常也有效，但它排除了部分讀取的可能。通則是先依存取模式建模：如果你總是整筆讀，一整塊就好；如果你只讀片段，就用 hash 或拆成多個 key；而不論哪種，都要在資料裡放版本標記，讓下一次 schema 變更是改程式碼，而不是停機事故。

## Key Takeaway

Redis stores raw bytes, so your serialization format and versioning strategy are application-level contracts that are expensive to change later.

## Related Concepts
- Hashes
- schema evolution

## Diagram
```mermaid
flowchart TD
    A[App Data Object] --> B[Choose Serialization]
    B --> C[JSON Text]
    B --> D[Binary Format]
    B --> E[Redis Hash]
    C --> F[Readable Debuggable Verbose]
    D --> G[Compact Fast Opaque]
    E --> H[Field Level Access Flat]
    F --> I[Schema Evolution Risk]
    G --> I
    H --> I
    I --> J[Version Marker Needed]
```
