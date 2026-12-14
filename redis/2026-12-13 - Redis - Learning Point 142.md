---
title: "2026-12-13 - Redis - Learning Point 142"
tags:
  - learning
  - redis
created: 2026-12-13
---

# Expiring the Whole Key vs Expiring One Field: Choosing the Right Granularity

## English

A key-level TTL is the default tool for cache expiry, and it is the right tool most of the time. You SET a key, then call EXPIRE or pass an expiry option, and Redis deletes the whole key once the deadline passes. This is simple and predictable: the unit of lifetime is the unit of storage, and there is no partial state to reason about. If a cached user profile changes, you delete the key and refetch the whole thing. The mental model is a single self-contained object with a single deadline.

Sometimes that granularity is too coarse. Suppose you store a hash of many fields per user — name, avatar URL, email, preferences — and each field is refreshed from a different upstream service at a different rate. A single key TTL means the slowest field dictates when everything is thrown away, or that you must rewrite the whole hash to refresh one field. Newer Redis versions support per-field expiry on hashes, letting individual fields carry their own deadline while the hash as a whole persists. This is useful when fields genuinely have independent lifetimes. But it comes with a cost: the server must track and expire each field, and the semantics of reading a hash with mixed live and expired fields take some care.

For most data, the simpler pattern is to split. Rather than one giant hash with per-field TTLs, use several keys with a shared prefix, each with its own expiry. A key per field is more keys, which costs memory overhead per key, but it makes the lifetime model obvious and lets you delete or refresh independently with ordinary commands. The trade-off is cardinality: a million users times ten fields is ten million keys, and each key pays the object header tax. The right answer depends on how many fields you have and how often each changes.

There is also the question of what a TTL actually means under load. An expired key is not necessarily gone the instant the clock passes the deadline; Redis uses a mix of lazy checking on access and periodic active expiry, so a key can linger briefly. Reads treat an expired key as missing, so correctness is preserved, but memory is reclaimed slightly later. If your design depends on the key being physically deleted at an exact moment — for example, to bound memory precisely — you should not rely on TTL alone.

A useful rule of thumb: use key-level TTL for whole objects that are read and written together, and reach for finer granularity only when you can name a specific field whose lifetime genuinely differs and whose staleness would cause a real problem. Splitting into multiple keys is usually clearer than mixing lifetimes inside one structure, because it keeps every key a single, simple contract: one value, one deadline, one reason to exist.

## 中文

鍵層級的 TTL 是快取過期的預設工具，而且大多數時候就是正確工具。你先 SET 一個鍵，再呼叫 EXPIRE 或直接帶上過期選項，Redis 就會在期限過後刪掉整個鍵。這既簡單又可預測：壽命的單位就是儲存的單位，沒有部分狀態要推理。若某個快取的使用者資料變了，你刪掉鍵、重新抓整份即可。心智模型就是一個自成一體、只有一個期限的物件。

有時這種粒度太粗。假設你用一個 hash 存每位使用者的許多欄位——名字、頭像網址、電郵、偏好設定——而每個欄位由不同上游服務、以不同頻率更新。單一鍵 TTL 意味著最慢的欄位決定全部何時被丟棄，或者你必須重寫整個 hash 才能重新整理一個欄位。較新的 Redis 版本支援 hash 的逐欄位過期，讓個別欄位擁有自己的期限，而整個 hash 繼續存在。當欄位確實有各自獨立的壽命時，這很有用。但它有代價：伺服器必須追蹤並讓每個欄位過期，而讀取混合了存活與已過期欄位的 hash 時，語義要小心處理。

對大多數資料而言，更簡單的模式是「拆開」。與其用一個巨大 hash 搭配逐欄位 TTL，不如用數個共享字首的鍵，各自擁有自己的過期時間。每個欄位一個鍵會增加鍵數，也就增加每個鍵的記憶體開銷，但它讓壽命模型一目瞭然，並讓你用普通命令獨立刪除或重新整理。取捨在於基數：一百萬使用者乘以十個欄位就是一千萬個鍵，而每個鍵都要付物件標頭的稅。正確答案取決於你有多少欄位、每個欄位多常變動。

還有一個問題：TTL 在高負載下究竟代表什麼。一個過期的鍵不一定在期限一過的瞬間就消失；Redis 混合使用存取時的惰性檢查與週期性的主動過期，所以鍵可能短暫殘留。讀取會把過期鍵視為不存在，所以正確性得以保留，但記憶體會稍晚才回收。如果你的設計依賴鍵在精確時刻被實體刪除——例如要精準框住記憶體用量——就不該只依賴 TTL。

一個實用的經驗法則：對一起讀寫的完整物件使用鍵層級 TTL，只有當你能指名某個欄位、其壽命確實不同、且它的過時會造成真實問題時，才動用更細的粒度。拆成多個鍵通常比在單一結構內混合壽命更清楚，因為它讓每個鍵維持單一而簡單的契約：一個值、一個期限、一個存在的理由。

## Key Takeaway

Prefer whole-key TTL for objects read and written together, and split into separate keys rather than mixing lifetimes inside one structure unless a field's staleness truly matters.

## Related Concepts
- Lazy vs active expiration
- Memory overhead per key

## Diagram
```mermaid
flowchart TD
    A[Cache data to store] --> B{Fields change independently}
    B -->|No| C[Single key with TTL]
    B -->|Yes| D{Many fields per object}
    D -->|Few| E[Per field expiry on hash]
    D -->|Many| F[Separate keys with shared prefix]
    C --> G[Delete whole key on expiry]
    E --> H[Track expiry per field]
    F --> I[Each key expires alone]
```
