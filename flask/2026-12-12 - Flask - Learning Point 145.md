---
title: "2026-12-12 - Flask - Learning Point 145"
tags:
  - learning
  - flask
created: 2026-12-12
---

# Feature Flags and Gradual Rollouts Inside a Flask App

## English

A feature flag is a runtime switch that decides which code path a given request takes, without redeploying. The simplest form is a config value: `if app.config['NEW_CHECKOUT']: ...`. That works for one developer flipping a switch locally, but it fails the moment you want to roll out to 5% of users, or to only the internal team, or to everyone in one region. The flag needs to be evaluated per request against some context — user id, account tier, request headers — and the decision needs to be consistent for the same user across requests, otherwise they see the new checkout on one page load and the old one on the next.

Consistency comes from deterministic hashing. Take a stable identifier (the user id, not the session cookie, which rotates), hash it together with the flag name, and map the hash into a bucket from 0 to 99. If the bucket is below the rollout percentage, the flag is on. The same user always lands in the same bucket for the same flag, so a 5% rollout really means the same 5% of users, and you can dial the percentage up without shuffling people in and out. This is the same idea behind consistent hashing in caches and sharding, applied to product decisions.

The hard part is not the flag; it is the code around it. Every flag doubles the number of code paths you must reason about, and stale flags accumulate like barnacles. A flag that has been fully rolled out for six months is now dead code with a misleading name. The discipline that keeps this manageable is: every flag has an owner, an expiry date, and a cleanup ticket filed the day it is created. When a flag is at 100%, the next commit should delete the flag and the old branch, not leave it as a permanent conditional.

Flags also interact badly with caching and with database migrations. If you cache a rendered page, the flag decision is baked into the cache key or it is wrong. If you add a column for the new feature, both old and new code paths must tolerate the column existing — which is why the safe sequence is: deploy the schema change, deploy the code behind a flag that is off, then enable the flag, then remove the old path, then remove the column. Each step is independently deployable and reversible, and that is the real value of flags: not the toggle itself, but the ability to decouple deploy from release.

## 中文

Feature flag 係一個執行期開關，決定某個請求行邊條程式碼路徑，唔使重新部署。最簡單嘅形式係一個 config 值：`if app.config['NEW_CHECKOUT']: ...`。呢個對一個開發者喺本機開關開關就得，但一旦你想向 5% 用戶推出，或者只向內部團隊，或者只向某個地區嘅所有人，就唔夠用。個 flag 要按每個請求、根據某啲上下文（用戶 id、帳戶等級、請求標頭）去評估，而且同一個用戶喺唔同請求之間嘅決定要一致，否則佢一次載入見到新結帳流程，下一次又見到舊嘅。

一致性嚟自確定性雜湊。攞一個穩定嘅識別碼（用戶 id，唔係會輪替嘅 session cookie），同 flag 名一齊雜湊，再將個雜湊值映射到 0 到 99 嘅一個桶。如果個桶細過推出百分比，個 flag 就係開。同一個用戶喺同一個 flag 之下永遠落同一個桶，所以 5% 推出真係指同一批 5% 用戶，你可以慢慢調高百分比而唔會將人哋篩出篩入。呢個同 cache 同分片入面嘅一致性雜湊係同一個諗法，只係應用喺產品決策上。

難嘅部分唔係個 flag，而係佢周圍嘅程式碼。每個 flag 都令你要推理嘅程式碼路徑數量倍增，而過時嘅 flag 會好似藤壺咁越積越多。一個全面推出咗半年嘅 flag，而家已經係帶住誤導性名字嘅死碼。令呢件事可控嘅紀律係：每個 flag 都有負責人、到期日，同埋喺建立嗰日就開好嘅清理 ticket。當 flag 去到 100%，下一個 commit 就應該刪走個 flag 同舊分支，而唔係留佢做永久條件判斷。

Flag 同 cache 以及資料庫遷移亦會互相衝突。如果你 cache 咗渲染好嘅頁面，flag 決定就要烘入 cache key，否則就係錯。如果你為新功能加咗一欄，新舊兩條程式碼路徑都要容忍嗰欄存在——所以安全嘅次序係：部署 schema 變更、部署喺關閉 flag 後面嘅程式碼、開啟 flag、刪走舊路徑、再刪走嗰欄。每一步都可以獨立部署同回滾，呢個先係 flag 嘅真正價值：唔係個開關本身，而係將部署同發佈解耦嘅能力。

## Key Takeaway

Feature flags pay off only when evaluated deterministically per user and cleaned up on a schedule; their real gift is decoupling deploy from release.

## Related Concepts
- Consistent hashing
- Expand-contract migrations

## Diagram
```mermaid
flowchart TD
    A[Request arrives] --> B[Read stable user id]
    B --> C[Hash user id with flag name]
    C --> D[Map hash to bucket 0 to 99]
    D --> E{Bucket below rollout percent}
    E -->|yes| F[Run new code path]
    E -->|no| G[Run old code path]
    F --> H[Same user same bucket next time]
    G --> H
```
