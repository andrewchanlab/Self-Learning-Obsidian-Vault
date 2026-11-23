---
title: "2026-11-21 - Prisma - Learning Point 81"
tags:
  - learning
  - prisma
created: 2026-11-21
---

# Optimistic Concurrency and Conditional Writes: Making Prisma Refuse to Clobber Data

## English

Two users open the same record, both edit it, both save. Whoever saves last wins and the other's change vanishes — the classic lost update. Prisma does not offer a magic 'lock this row' method, but it gives you the primitive to build optimistic concurrency control cleanly: the conditional write. The idea is that you read the row along with a version number or `updatedAt` timestamp, and when you write, you include that value in the `where` clause. If someone else changed the row in between, the filter matches nothing and Prisma throws a 'record not found' error (code `P2025`), which your code interprets as 'someone beat me to it, reload and retry'.

The shape is `prisma.document.update({ where: { id, version: 3 }, data: { body, version: { increment: 1 } } })`. The `where` is a plain filter, so you can match on any combination of fields you like — a version integer, a `lastModifiedAt` timestamp, or even a content hash. The `increment` operation happens atomically in the database, so the new version is always one past the old one without a read-modify-write race. This is the same pattern SQL databases have used for decades, expressed in Prisma's fluent style.

It is worth contrasting this with pessimistic locking, where you would `SELECT ... FOR UPDATE` inside a transaction and hold the row until commit. Prisma's `$transaction` with the interactive callback gives you a transaction, and you can express row locks through `$queryRaw` when you truly need them, but locks are held for the duration of the transaction and can pile up under load. Optimistic control assumes conflicts are rare and pays only when they happen; pessimistic assumes conflicts are common and pays up front. Most web applications are in the first camp.

A subtlety: `update` with a `where` that matches nothing is an error, but `updateMany` with the same filter simply returns `{ count: 0 }`. That distinction is useful. If you want to treat 'no rows matched' as a normal outcome rather than an exception, `updateMany` is the quieter tool; if you want a loud failure your error handler can catch, `update` is right. Either way, the check-and-write is a single statement, so there is no window between the check and the write for another transaction to slip in.

Finally, remember that optimistic concurrency is a UI contract as much as a database one. The version number must travel to the client and back, and the client must handle the conflict gracefully — show the other person's change, offer a merge, or ask the user to reapply. Prisma makes the database side correct and cheap; the design work of what to do when a conflict is detected is still yours.

## 中文

兩個使用者開啟同一筆記錄，兩人都編輯，兩人都儲存。後儲存者勝出，另一人的變更消失——這就是經典的遺失更新。Prisma 沒有提供神奇的「鎖住這一列」方法，但它給你乾淨地建立樂觀並發控制的原語：條件式寫入。想法是：你讀取該列時一併取得版本號或 `updatedAt` 時間戳，寫入時把該值放進 `where` 子句。如果期間有別人改過該列，篩選條件就匹配不到任何東西，Prisma 會拋出「找不到記錄」錯誤（代碼 `P2025`），你的程式碼把它解讀為「有人搶先了，重新載入再試」。

形狀是 `prisma.document.update({ where: { id, version: 3 }, data: { body, version: { increment: 1 } } })`。`where` 是普通篩選，所以你可以按任何想要的欄位組合匹配——版本整數、`lastModifiedAt` 時間戳，甚至內容雜湊。`increment` 操作在資料庫裡原子地發生，所以新版本永遠比舊版本大於一，沒有讀-改-寫的競爭。這是 SQL 資料庫用了幾十年的同一模式，以 Prisma 的流暢風格表達。

把它與悲觀鎖定對照很值得。悲觀鎖定是在交易裡 `SELECT ... FOR UPDATE` 並持有該列直到提交。Prisma 的 `$transaction` 互動式回呼給你一個交易，而當你真正需要時可以透過 `$queryRaw` 表達列鎖，但鎖會在交易期間一直持有，在高負載下會堆積。樂觀控制假設衝突罕見，只在發生時付費；悲觀假設衝突常見，預先付費。大多數網頁應用屬於前者。

一個微妙之處：`update` 的 `where` 匹配不到任何東西是錯誤，但同樣篩選條件的 `updateMany` 只回傳 `{ count: 0 }`。這個區別很有用。如果你想把「沒有資料列匹配」當作正常結果而非例外，`updateMany` 是較安靜的工具；如果你想要錯誤處理器能捕捉的響亮失敗，`update` 才對。無論哪種，檢查與寫入都是單一陳述式，所以檢查與寫入之間沒有窗口讓另一個交易溜進來。

最後，記住樂觀並發既是資料庫契約，也是 UI 契約。版本號必須傳到客戶端再傳回來，而客戶端必須優雅地處理衝突——顯示對方的變更、提供合併，或請使用者重新套用。Prisma 令資料庫那一側正確又便宜；偵測到衝突後該怎麼做的設計工作，仍然是你的事。

## Key Takeaway

Optimistic concurrency in Prisma is a conditional update whose where clause carries the version you read, turning a lost update into a catchable P2025 error.

## Related Concepts
- Lost update problem
- Optimistic vs pessimistic locking

## Diagram
```mermaid
flowchart TD
    A[User A reads row version 3] --> B[User B reads row version 3]
    B --> C[User B saves where version 3]
    C --> D[DB increments to version 4]
    D --> E[User A saves where version 3]
    E --> F[Filter matches no row]
    F --> G[Prisma throws P2025]
    G --> H[Reload and retry]
```
