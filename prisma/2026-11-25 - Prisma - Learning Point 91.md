---
title: "2026-11-25 - Prisma - Learning Point 91"
tags:
  - learning
  - prisma
created: 2026-11-25
---

# Prisma and the Shape of Time: Timezones, DateTime and the Illusion of a Simple Column

## English

A DateTime column looks like the simplest thing in a schema, but it hides at least three separate decisions: what the database stores, what the driver transmits, and what JavaScript hands back to you. PostgreSQL's `timestamptz` stores an absolute instant (internally, microseconds since the PostgreSQL epoch of 2000-01-01, rendered in the session's timezone), while `timestamp` without a timezone stores a wall-clock reading with no anchor to any place on Earth. Prisma's `DateTime` type maps on PostgreSQL to `timestamp(3)` by default — a `timestamp` without time zone — and you get `timestamptz` only if you annotate the field explicitly with `@db.Timestamptz(...)`. Prisma Client gives you back a JavaScript `Date`, which is itself an instant — a number of milliseconds since the epoch, with no timezone attached. So with the default mapping the round trip is: a UTC-normalised wall-clock reading goes in and comes out, and any notion of 'Tuesday morning in Hong Kong' has to be reconstructed by you from a timezone rule that lives somewhere outside the database.

The classic trap is storing a local wall-clock time in a `timestamp` column and then reading it back through a `Date`. If the server's timezone differs from the user's, the number you get back is correct as an instant but wrong as a wall-clock reading — a 9am appointment silently becomes 5pm. Prisma does not add a timezone to `Date`; it cannot, because `Date` has none. The safe pattern is to store instants (UTC) for events that happened, and to store a separate IANA timezone string (for example `Asia/Hong_Kong`) alongside any column that means 'a recurring local time', such as a daily reminder or a business opening hour. Then convert at the edge, in the layer that knows who is asking.

There is a second, subtler issue: precision. JavaScript `Date` holds milliseconds, but PostgreSQL's `timestamp` and `timestamptz` hold up to microseconds. With Prisma's default `timestamp(3)` mapping, the column itself only stores three fractional digits, so if you write a value with microsecond precision through raw SQL the last three digits are already gone by the time the database has stored it — and reading it through Prisma Client hands you a JavaScript object with millisecond precision on top of that. This rarely matters for application logic, but it matters enormously for cursor-based pagination on a timestamp column: if two rows share the same millisecond after truncation, a stable cursor becomes ambiguous. The usual fix is to paginate on a monotonic integer or a UUID plus a tiebreaker, not on a truncated timestamp.

Prisma also lets you express time defaults at the schema level: `@default(now())` asks the database to fill the column at insert time (on relational databases Prisma emits the database-side default; the client-side variant applies to connectors such as MongoDB), and `@updatedAt` asks Prisma Client to write a fresh timestamp on every update it performs. That last detail is worth pausing on — `@updatedAt` is a client-side behaviour, not a database trigger, so rows changed by raw SQL, by another service, or by a bulk load will not have it refreshed. If you need a guarantee that holds regardless of who writes, use a database trigger and treat the Prisma attribute as a convenience for the paths Prisma controls.

Finally, think about comparisons and indexes. Filtering with `gte` and `lte` on a `DateTime` is a range scan, and a B-tree index on that column makes it fast; but filtering with a function on the column — say, 'all rows whose local date is the 1st of the month' — defeats the index unless you have a matching expression index. The practical habit is to convert local-day questions into UTC ranges in application code before they reach the query, so the database sees a plain range on an indexed column rather than a computation it must evaluate per row.

## 中文

一個 DateTime 欄位看起來是 schema 裡最簡單的東西，但它其實藏了至少三個獨立決定：資料庫存什麼、驅動程式傳什麼、JavaScript 又交回什麼給你。PostgreSQL 的 `timestamptz` 儲存一個絕對時刻（內部是自 PostgreSQL 紀元 2000-01-01 起的微秒數，再按 session 的時區顯示），而不帶時區的 `timestamp` 則儲存一個牆上時鐘讀數，完全沒有 anchored 到地球上任何位置。Prisma 的 `DateTime` 型別喺 PostgreSQL 預設對應到 `timestamp(3)`——一個不帶時區的 `timestamp`；只有你用 `@db.Timestamptz(...)` 明確註明，佢先會用 `timestamptz`。Prisma Client 交回給你的是 JavaScript 的 `Date`，它本身也是一個時刻——自紀元起的毫秒數，不附帶任何時區。所以喺預設映射之下，整個來回是：一個正規化為 UTC 的牆上時鐘讀數進去，同一個讀數出來，而任何「香港星期二早上」的概念，都得由你根據一套存在於資料庫之外的時區規則自行重建。

最經典的陷阱，是把本地牆上時鐘時間存進 `timestamp` 欄位，然後透過 `Date` 讀回來。如果伺服器時區與使用者時區不同，你拿回的數字作為「時刻」是對的，但作為「牆上讀數」就錯了——早上九點的預約會悄悄變成下午五點。Prisma 不會替 `Date` 加上時區；它做不到，因為 `Date` 本身就沒有時區。安全的做法是：對「已經發生的事件」儲存時刻（UTC），而對任何代表「重複出現的本地時間」的欄位（例如每日提醒、商店營業時間），另外存一個 IANA 時區字串（例如 `Asia/Hong_Kong`），然後在邊緣層——也就是知道「是誰在問」的那一層——才做轉換。

還有第二個更細微的問題：精度。JavaScript 的 `Date` 只保留毫秒，但 PostgreSQL 的 `timestamp` 同 `timestamptz` 最多保留微秒。用 Prisma 預設嘅 `timestamp(3)` 映射，欄位本身就只儲存三個小數位，所以如果你透過 raw SQL 寫入一個帶微秒精度的值，最後三位喺資料庫存落去嗰陣已經冇咗——再透過 Prisma Client 讀出嚟，JavaScript 物件仲要再跌一級，只剩毫秒精度。這對應用邏輯通常無關痛癢，但對「以時間戳欄位做 cursor 分頁」影響極大：如果兩行在截斷後共用同一個毫秒，穩定的 cursor 就變得有歧義。常見的解法是用單調遞增的整數或 UUID 再加一個 tiebreaker 來分頁，而不是用被截斷的時間戳。

Prisma 也讓你在 schema 層面表達時間預設值：`@default(now())` 要求資料庫在插入時填入欄位（喺關聯式資料庫上 Prisma 會發出資料庫端嘅預設值；由 client 填嘅變體則適用於 MongoDB 之類嘅 connector），而 `@updatedAt` 則要求 Prisma Client 在它執行的每次更新時寫入新的時間戳。最後這點值得停下來想一想——`@updatedAt` 是 client 端的行為，不是資料庫 trigger，所以由 raw SQL、由另一個服務、或由大量載入所改動的列，都不會自動刷新。如果你需要一個無論誰寫入都成立的保證，就用資料庫 trigger，並把 Prisma 屬性視為「Prisma 控制的路徑」上的便利設施。

最後，想想比較與索引。在 `DateTime` 上用 `gte`、`lte` 過濾是範圍掃描，在該欄位上有 B-tree 索引就會快；但若用函數過濾欄位——例如「本地日期是每月一號的所有列」——就會讓索引失效，除非你有對應的 expression index。實用的習慣是：在應用程式碼裡先把「本地日」的問題轉成 UTC 範圍，才送到查詢，這樣資料庫看到的是索引欄位上的單純範圍，而不是它必須逐列計算的運算式。

## Key Takeaway

Store instants in UTC and keep the IANA timezone as a separate column; and remember that Prisma's DateTime maps to timestamp(3) by default, so what you get back is a UTC-normalised wall-clock reading at millisecond precision, not a true absolute instant.

## Related Concepts
- PostgreSQL timestamptz vs timestamp
- Cursor-based pagination stability

## Diagram
```mermaid
flowchart TD
    A[App Code Date Value] --> B[Prisma Client DateTime]
    B --> C[Driver Transmits UTC Normalised Value]
    C --> D[Postgres timestamp 3 By Default Timestamptz If Annotated]
    D --> E[Read Back Through Prisma]
    E --> F[JS Date Millisecond Precision Returned]
    D --> G[Separate IANA Timezone Column]
    G --> H[Convert At Edge For Local Wall Clock]
```
