---
title: "2026-11-29 - Redis - Learning Point 102"
tags:
  - learning
  - redis
created: 2026-11-29
---

# Key Naming Conventions and the Colon Separator: Design That Scales to Millions of Keys

## English

Redis imposes no schema on key names — a key is just an opaque binary-safe string, and the server never parses it. That freedom is exactly why naming discipline matters: the key name is the only index you have, and every human who debugs the system later must reconstruct the data model from those strings alone. The de facto convention is colon-separated segments that encode hierarchy, for example `user:1001:profile`, `order:2024-06:shipped`, or `cache:product:88:detail`. The colon has no special meaning to Redis (it is not a delimiter the server understands), but it is used consistently by client libraries, GUI tools, and monitoring dashboards to build a visual tree, so adopting it costs nothing and buys interoperability.

The deeper reason to care is that the key name is stored in every single entry. Redis keeps the key bytes alongside the value, so a 60-byte key name on a hundred million small keys is roughly six gigabytes of pure naming overhead before any data is stored. Short but readable prefixes (`u:1001:p` rather than `application_user_record_1001_profile`) are a real memory lever. This is the tension: descriptive keys help humans, compact keys help the memory budget. The usual compromise is a short, documented prefix registry — a table in your team's wiki mapping `u` to user and `o` to order — so the abbreviation stays legible.

Cardinality is the second trap. If you embed a timestamp or a UUID inside a key that is written per request, you create unbounded key growth: `session:abc123:2024-05-01T12:00:01.123` will never be read again but will sit in memory until it expires or is evicted. The rule of thumb is that the number of distinct keys should be a function of your entities, not of your traffic. High-cardinality values belong in fields or scores inside one key (a hash field, a sorted set member), not in the key name itself.

Finally, think about what a key name must survive. Keys are case-sensitive, so `User:1` and `user:1` are different entries — a classic source of silent duplication. Keys may contain spaces, newlines, and non-UTF-8 bytes, but such keys are painful to type in a CLI and to display in logs, so avoid them. And because cluster routing hashes the entire key name, the prefix you choose determines which slot the key lands in; hash tags written as `{...}` let you force related keys onto the same slot. A naming scheme designed with those three constraints in mind — bounded cardinality, short prefixes, deliberate hash tags — will still be readable when the dataset is a thousand times larger.

In practice, document the scheme before writing code. Write down each prefix, what the remaining segments mean, whether the key has a TTL, and which data type it holds. That one page prevents the most common production incident in Redis: an engineer discovering twenty thousand keys with a prefix nobody recognises and no safe way to delete them.

## 中文

Redis 對鍵名沒有任何 schema 規定 —— 鍵只是一個不透明的二進制安全字串，伺服器永遠不會去解析它。這份自由正是命名紀律重要的原因：鍵名是你唯一的索引，日後每位除錯的人都要單憑這些字串重建整個數據模型。事實上的慣例是用冒號分隔的段落來表達層級，例如 `user:1001:profile`、`order:2024-06:shipped` 或 `cache:product:88:detail`。冒號對 Redis 本身沒有特殊意義（它不是伺服器理解的定界符），但客戶端程式庫、圖形工具和監控面板都一致用它來畫出視覺化的樹狀結構，所以採用它零成本，卻能換來互通性。

更值得關心的理由，是鍵名會存在每一個條目裡。Redis 把鍵的位元組與值一起存放，所以在一億個小鍵上使用 60 位元組的鍵名，等於在任何數據存進去之前，就先付了大約六 GB 的純命名開銷。短而可讀的前綴（`u:1001:p` 而不是 `application_user_record_1001_profile`）是實實在在的記憶體槓桿。這裡存在張力：描述性強的鍵方便人，精簡的鍵方便記憶體預算。常見的折衷是一份簡短且有記錄的前綴登記表 —— 團隊 wiki 上的一張表，把 `u` 對應到 user、`o` 對應到 order —— 讓縮寫仍然可讀。

第二個陷阱是基數。如果你把時間戳或 UUID 塞進每個請求都會寫入的鍵裡，就會造成無界的鍵增長：`session:abc123:2024-05-01T12:00:01.123` 永遠不會再被讀取，卻會一直佔用記憶體，直到過期或被淘汰。經驗法則是：不同鍵的數量應該是實體數量的函數，而不是流量數量的函數。高基數的值應該放在單一鍵內部的欄位或分數裡（hash 的欄位、sorted set 的成員），而不是放進鍵名。

最後，想想一個鍵名必須承受甚麼。鍵是區分大小寫的，所以 `User:1` 和 `user:1` 是兩個不同條目 —— 這是靜默重複的經典來源。鍵可以包含空格、換行和非 UTF-8 位元組，但這類鍵在 CLI 裡難以輸入、在日誌裡難以顯示，所以應避免。而且因為叢集路由會對整個鍵名做雜湊，你選的前綴決定了鍵落在哪個 slot；寫成 `{...}` 的 hash tag 可以強制相關的鍵落在同一個 slot。把這三個限制放在心上設計出來的命名方案 —— 有界基數、短前綴、刻意安排的 hash tag —— 在數據集大一千倍之後依然可讀。

實務上，在寫程式之前先把方案寫下來。記錄每個前綴、其餘段落代表甚麼、該鍵有沒有 TTL、存放的是哪種資料型別。這一頁紙就能避免 Redis 最常見的生產事故：工程師發現兩萬個沒人認得的前綴的鍵，卻沒有安全的方法刪除它們。

## Key Takeaway

A key name is the only schema Redis will ever have, so design it deliberately: bounded cardinality, short documented prefixes, and hash tags where co-location matters.

## Related Concepts
- Hash tags and slot co-location
- Memory overhead per key

## Diagram
```mermaid
flowchart TD
    A[Key is opaque bytes] --> B[Naming discipline needed]
    B --> C[Colon separated segments]
    C --> D[Visual tree in tools]
    B --> E[Key bytes stored per entry]
    E --> F[Short prefixes save memory]
    B --> G[Cardinality trap]
    G --> H[Keys tied to entities not traffic]
```
