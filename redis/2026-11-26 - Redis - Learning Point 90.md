---
title: "2026-11-26 - Redis - Learning Point 90"
tags:
  - learning
  - redis
created: 2026-11-26
---

# The Redis Object Header: Why Every Key Pays a Tax Before It Stores Anything

## English

Before Redis can store your value, it must wrap it in a bookkeeping structure. Every value in the database is represented internally as a `robj` (Redis object), a small C struct that holds a type tag, an encoding tag, a reference count, and a pointer to the actual data. The type tag says what it is (string, list, hash, set, sorted set, stream); the encoding tag says how it is laid out in memory (for example an int, an embstr, a raw SDS string, a listpack, or a skiplist). The pointer then either points at a shared integer, an inline string, or a heap-allocated structure. This design is what lets the same logical type be stored in several physical forms, and why `OBJECT ENCODING` can tell you so much about a key's real cost.

The header is not free. On a 64-bit build, the `robj` struct itself is on the order of 16 bytes, and it sits on top of whatever the value needs. A tiny string like `"ok"` stored as an `embstr` costs about 22 bytes of payload — a 16-byte `robj`, a 3-byte SDS header, the 2 bytes of text and a null terminator — which the allocator rounds up to a 32-byte bin. It is the *key's* SDS plus the roughly 24-byte dictionary entry that pushes a tiny key/value pair to the 50-70 bytes `MEMORY USAGE` reports. The key itself is also an SDS string with its own header. Multiply that by millions of small keys and the overhead dwarfs the payload. This is the concrete reason a 100 MB logical dataset can consume 200 MB or more of RAM, and why designers often pack many small values into a single hash to amortise the per-key cost.

Reference counting is the second job of the header. The `refcount` field lets Redis share the same object across multiple keys or internal structures. Small integers from 0 to 9999, and the common reply strings like `OK`, `PONG`, and status messages, are preallocated as shared objects at startup, so `SET counter 1` does not allocate a new integer object each time. When a key is overwritten or deleted, the refcount drops and the object is freed only when it reaches zero. This is why `OBJECT REFCOUNT key` is a useful diagnostic: a value of 2147483647 (the sentinel for shared) tells you the object is one of the preallocated ones, not a private allocation.

Encodings mutate as data grows, and each mutation allocates a new structure. A hash starts as a compact listpack and converts to a hashtable once it crosses a field count or field size threshold. A sorted set starts as a listpack and becomes a skiplist plus a dictionary. A string that holds an integer can be stored as a raw `long` and incremented in place, but as soon as you append a character it becomes an `embstr` or `raw`. Every conversion is a one-way trip in most cases, so a key that briefly held a large value and then shrank will often keep the heavier encoding until it is deleted and recreated.

Practical takeaways follow directly. If you are storing many small objects, batch them into hashes or use a naming scheme that lets you delete and rebuild keys when their shape changes. Watch `OBJECT ENCODING` in production; a hash that flipped from listpack to hashtable may have tripled its memory. And when you estimate capacity, remember that the header, the key SDS, the value SDS, and the dictionary entry that links the key to the object are all part of the bill before a single byte of your data is counted.

## 中文

Redis 要儲存你嘅值之前，必須先用一個簿記結構包住佢。資料庫入面每一個值，內部都係用一個 `robj`（Redis object，Redis 物件）表示，呢個細細嘅 C struct 會裝住 type tag、encoding tag、reference count，同埋一個指向真正資料嘅 pointer。Type tag 講明佢係咩（string、list、hash、set、sorted set、stream）；encoding tag 講明佢喺記憶體入面點樣排布（例如 int、embstr、raw SDS string、listpack，或者 skiplist）。個 pointer 就跟住指向一個共享整數、一個內嵌字串，或者一個喺 heap 上面配置嘅結構。呢個設計就係同一個邏輯類型可以用幾種物理形態儲存嘅原因，亦都係點解 `OBJECT ENCODING` 可以話你知咁多關於一個 key 真實成本嘅嘢。

個 header 唔係免費嘅。喺 64-bit 版本上面，`robj` 結構本身大約 16 bytes，而且佢係疊喺個值需要嘅空間上面。一個好似 `"ok"` 咁細嘅字串，用 `embstr` 儲存，payload 大約佔 22 bytes——16 bytes 嘅 `robj`、3 bytes 嘅 SDS header、2 bytes 嘅文字同一個 null terminator——allocator 會向上取整到 32-byte bin。係 *key* 嘅 SDS 加上約 24 bytes 嘅 dictionary entry，先會令一個極細嘅 key/value pair 去到 `MEMORY USAGE` 報告嘅 50 至 70 bytes。將呢啲乘幾百萬個細 key，個 overhead 就會大過個 payload 好多。呢個就係點解一個 100 MB 嘅邏輯資料集可以食你 200 MB 甚至更多 RAM 嘅具體原因，亦都係點解設計者經常會將好多細值塞入同一個 hash 度，去攤分每個 key 嘅成本。

Reference counting 係個 header 嘅第二個任務。`refcount` 欄位令 Redis 可以喺多個 key 或者內部結構之間共享同一個物件。0 到 9999 嘅細整數，同埋好似 `OK`、`PONG` 同各種狀態訊息呢啲常用回覆字串，喺啟動嗰陣就已經預先配置做共享物件，所以 `SET counter 1` 唔會每次都配置一個新嘅整數物件。當一個 key 被覆寫或者刪除，refcount 就會跌，個物件要跌到零先會釋放。呢個就係點解 `OBJECT REFCOUNT key` 係一個好用嘅診斷工具：一個值係 2147483647（共享嘅哨兵值）就話你知個物件係其中一個預先配置嘅，唔係私人配置。

隨住資料增長，encoding 會變，而每次變都會配置一個新結構。一個 hash 起初係一個精簡嘅 listpack，一旦超過欄位數量或者欄位大細嘅門檻，就會轉做 hashtable。一個 sorted set 起初係 listpack，之後會變成 skiplist 加一個 dictionary。一個裝住整數嘅字串可以用原始 `long` 儲存，並且就地遞增，但係你一 append 一個字元，佢就會變成 `embstr` 或者 `raw`。大部分情況下每次轉換都係單程路，所以一個 key 如果曾經裝過大值然後縮細，通常都會保留個較重嘅 encoding，直到佢被刪除再重新建立為止。

實際嘅重點直接跟住嚟。如果你要儲存好多細物件，就將佢哋分批塞入 hash，或者用一套命名方案，令你喺佢哋形態改變嗰陣可以刪除再重建啲 key。喺生產環境要留意 `OBJECT ENCODING`；一個由 listpack 轉咗做 hashtable 嘅 hash，記憶體可能已經變咗三倍。仲有，當你估算容量嗰陣，記住 header、key 嘅 SDS、值嘅 SDS，同埋將個 key 連去個物件嘅 dictionary entry，全部都係你嘅資料未計之前就已經要埋單嘅嘢。

## Key Takeaway

Every Redis value carries a small object header plus key and value string headers, so millions of tiny keys can cost more in overhead than in payload — pack small values into hashes when possible.

## Related Concepts
- OBJECT ENCODING and the Hidden Conversions That Change Memory and Speed
- Memory Overhead: Why a 100 MB Dataset Can Eat 200 MB of RAM

## Diagram
```mermaid
flowchart TD
    A[Key Name SDS] --> B[robj Header]
    B --> C[Type Tag]
    B --> D[Encoding Tag]
    B --> E[Refcount]
    B --> F[Data Pointer]
    F --> G[Shared Integer or Inline String or Heap Structure]
    E --> H[Shared Objects and Freeing]
```
