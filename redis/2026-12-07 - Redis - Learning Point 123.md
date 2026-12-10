---
title: "2026-12-07 - Redis - Learning Point 123"
tags:
  - learning
  - redis
created: 2026-12-07
---

# Compression and Encoding: How Redis Shrinks Keys Without Telling You

## English

Every value Redis stores is wrapped in an object with a type and an encoding, and the encoding is not always the obvious one. A small hash is not stored as a hash table at all; it is stored as a compact list of alternating field and value entries, and a small sorted set is stored as a flat listpack of member-score pairs that Redis keeps ordered by score (ties broken lexicographically by member). These compact encodings trade CPU for memory: lookups become linear scans over a handful of entries instead of hashing, but the overhead per entry drops dramatically because there is no per-entry pointer, no bucket array, and no separate allocation. The thresholds that govern the switch are configurable — for hashes the relevant settings are the listpack entry count and value length limits, and the defaults are small, on the order of a hundred entries and a few dozen bytes per value. Once you cross either threshold, Redis converts the whole key to the full encoding in one step, and that conversion is irreversible: deleting entries afterwards does not convert it back.

The practical consequence is that a key's memory footprint can jump discontinuously. A hash with 127 short fields might occupy a few kilobytes; add one more field and it becomes a real hash table with a bucket array sized to the next power of two, and memory can multiply several times over while the logical data barely changes. This is why you will sometimes see a memory graph with a staircase shape that does not correlate with your request rate. It is also why the same dataset can look cheap in one deployment and expensive in another if the two differ in these thresholds.

You can inspect the current encoding of any key with the OBJECT ENCODING command, which returns names like listpack, intset, quicklist, or hashtable depending on the version and type. Watching that value change as you grow a key is one of the most direct ways to understand the memory model. A set of small integers, for example, may live as a sorted integer array (intset) with binary search over packed integers; add a single non-integer member and it converts to a listpack set (Redis 7.2 and later), falling back to a hash table with pointers to string objects only once it passes the listpack thresholds - set-max-listpack-entries (128) and set-max-listpack-value (64).

There is also a genuine compression angle for large values. Redis can be built with LZF compression enabled for certain internal uses, but the more important lever is on the client side: compressing serialized payloads before storing them can cut network and memory cost substantially, at the price of CPU on both ends and the loss of server-side operations on the value. Compression is not free — it makes every read a decompress and every write a compress — so it pays off best for large, rarely accessed blobs and poorly for small hot values.

The mental model to keep is that Redis is optimizing for the common case of many small collections, and it does so by packing them tightly and paying for it with linear scans. When you design keys, ask whether a collection is likely to stay small forever; if it might grow past the threshold, budget for the conversion or split it deliberately into several bounded keys.

## 中文

Redis 儲存的每個值都包在一個帶有型別與編碼的物件裡，而編碼不一定是你以為的那一種。一個小的 hash 根本不是用 hash table 儲存的，而是用一個緊湊的、欄位與值交替排列的清單；一個小的 sorted set 則是按成員與分數成對排列的平坦 listpack，Redis 依分數維持其有序（同分則按成員字典序）。這些緊湊編碼是用 CPU 換記憶體：查詢變成在少量條目上做線性掃描，而不是雜湊查詢，但每個條目的額外開銷大幅下降，因為沒有逐條目的指標、沒有桶陣列、也沒有各自獨立的記憶體配置。控制切換的門檻是可設定的——對 hash 而言，相關設定是 listpack 的條目數上限與值長度上限，預設值都很小，大約是上百個條目、每個值幾十個位元組。一旦超過任一個門檻，Redis 就會一步把整個 key 轉換成完整編碼，而且這個轉換不可逆：之後刪掉條目也不會轉回去。

實務上的後果是，一個 key 的記憶體佔用可能出現不連續的跳躍。一個有 127 個短欄位的 hash 可能只佔幾 KB；多加一個欄位，它就變成真正的 hash table，桶陣列大小取決於下一個二的次方，記憶體可能瞬間變成好幾倍，而邏輯資料幾乎沒變。這就是為什麼你有時會看到記憶體曲線呈階梯狀，卻與你的請求量對不上。這也是為什麼同一份資料集在一個部署裡看起來很便宜、在另一個部署裡卻很貴，如果兩者的這些門檻設定不同。

你可以用 OBJECT ENCODING 指令檢視任何 key 目前的編碼，依版本與型別不同，它會回傳 listpack、intset、quicklist 或 hashtable 之類的名稱。一邊把 key 養大、一邊觀察這個值改變，是理解記憶體模型最直接的方法之一。例如一個只含小整數的 set 可能以排序整數陣列（intset）存在，對打包後的整數做二分搜尋；只要加入一個非整數成員，它就會轉成 listpack 編碼（Redis 7.2 之後），只有當超過 listpack 閾值（set-max-listpack-entries 128、set-max-listpack-value 64）時，才會變成指向字串物件的指標 hash table，每個成員的成本立刻上升。

對於大型值，還有一個真正的壓縮角度。Redis 可以在編譯時啟用 LZF 壓縮供某些內部用途，但更重要的槓桿在客戶端：把序列化後的內容壓縮再存入，可以大幅降低網路與記憶體成本，代價是兩端都要花 CPU，而且失去對該值做伺服器端操作的能力。壓縮不是免費的——它讓每次讀取都要解壓、每次寫入都要壓縮——所以它對大型、少被存取的 blob 最划算，對小型熱資料則不划算。

要記住的心智模型是：Redis 是為「大量小型集合」這個常見情境做最佳化，做法是把它們緊密打包，並以線性掃描作為代價。設計 key 時要問：這個集合是否可能永遠保持很小？如果它可能長過門檻，就要為那次轉換編列預算，或者刻意把它拆成數個有界的 key。

## Key Takeaway

Small collections live in compact encodings that silently convert to full data structures past a threshold, so memory can jump without your data changing.

## Related Concepts
- OBJECT ENCODING
- listpack

## Diagram
```mermaid
flowchart TD
    A[Write small hash] --> B[Object with type and encoding]
    B --> C[Compact listpack encoding]
    C --> D[Linear scan lookup]
    C --> E[Low memory overhead]
    E --> F{Thresholds crossed}
    F -->|No| C
    F -->|Yes| G[Convert to hashtable]
    G --> H[Irreversible big memory jump]
```
