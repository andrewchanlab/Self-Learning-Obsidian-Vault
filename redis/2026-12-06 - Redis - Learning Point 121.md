---
title: "2026-12-06 - Redis - Learning Point 121"
tags:
  - learning
  - redis
created: 2026-12-06
---

# The Empty String and the Missing Key: Why EXISTS, TYPE, and DEL Have Sharp Edges

## English

Redis draws a hard line between a key that does not exist and a key that exists but holds an empty value, and that line trips up a lot of code. EXISTS returns 0 for a missing key and 1 for a key that exists regardless of its contents, so a string set to "" still counts as present. GET on a missing key returns a nil bulk reply (which most clients surface as null or None), while GET on an empty string returns an empty bulk reply (which most clients surface as "") — these are different wire responses in RESP and different values in your language. That distinction matters in caching: if you cache a miss by writing an empty string, a later GET will return "" and your code must not confuse that with a real cached value. Similarly, TYPE returns "none" for a missing key, but returns the actual type for an existing empty structure: an empty list, set, hash, or sorted set is automatically removed by Redis when its last element is deleted, so you will never see a list type on a key with zero elements. This auto-deletion is a feature — it keeps the keyspace tidy — but it means you cannot use "key exists and is an empty list" as a marker. If you need to represent "known empty" versus "unknown", use a sentinel value, a separate marker key, or a hash field, and be explicit about which operations treat nil and empty as equivalent. Finally, DEL returns the number of keys actually removed, so DEL on a missing key returns 0 and is a no-op, which is safe to retry.

## 中文

Redis 對「不存在的鍵」和「存在但值為空」的鍵劃了一條硬線，而這條線經常讓代碼出錯。EXISTS 對缺失的鍵返回 0，對存在的鍵返回 1，不論內容是什麼，所以設為 "" 的字符串仍然算存在。對缺失鍵執行 GET 返回 nil 批量回覆（多數客戶端會顯示為 null 或 None），而對空字符串執行 GET 返回空批量回覆（多數客戶端顯示為 ""）——在 RESP 協議中這是兩種不同的線路響應，在你的語言中也是兩個不同的值。這個區別在緩存中很重要：如果你用寫入空字符串來緩存一次未命中，之後的 GET 會返回 ""，你的代碼不能把它誤認為真實的緩存值。同樣，TYPE 對缺失的鍵返回 "none"，但對存在的空結構返回實際類型：空列表、集合、哈希或有序集合在最後一個元素被刪除時會被 Redis 自動移除，所以你永遠不會在零元素的鍵上看到 list 類型。這種自動刪除是特性——它讓鍵空間保持整潔——但意味著你不能用「鍵存在且是空列表」作為標記。如果你需要區分「已知為空」和「未知」，請使用哨兵值、單獨的標記鍵或哈希字段，並明確哪些操作把 nil 和空視為等價。最後，DEL 返回實際刪除的鍵數，所以對缺失鍵執行 DEL 返回 0 且是空操作，可以安全重試。

## Key Takeaway

Redis distinguishes a missing key from an empty value at the protocol level, and empty collections vanish automatically, so never rely on an empty structure as a marker.

## Related Concepts
- RESP nil vs empty bulk reply
- Auto-removal of empty collections

## Diagram
```mermaid
flowchart TD
    A[Client asks about key] --> B{Key exists}
    B -->|No| C[EXISTS returns 0]
    B -->|Yes| D[EXISTS returns 1]
    C --> E[GET returns nil]
    D --> F{Value empty}
    F -->|Yes| G[GET returns empty string]
    F -->|No| H[GET returns value]
    E --> I[Cache miss handling]
    G --> I
    H --> J[Cache hit handling]
```
