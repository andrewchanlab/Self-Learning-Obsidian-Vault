---
title: "2026-12-15 - Prisma - Learning Point 152"
tags:
  - learning
  - prisma
created: 2026-12-15
---

# Prisma and the Partial-Failure Problem: What Happens When Half a Write Succeeds

## English

A single Prisma call can touch many rows. A nested write that creates a user, their profile and three orders is one `create` from your point of view, but several statements from the database's. The guarantee you get is atomicity within that call: Prisma wraps the whole thing in a transaction, so either all of it lands or none of it does. The gap that catches people is everything *outside* that call. If your request handler does a `create` for the order, then an `update` to decrement inventory, then an `await` to a payment provider, then another `update` to mark the order paid, you have four separate units of work. Any one of them can succeed while the next fails, and Prisma will not roll back the earlier ones for you.

This is not a flaw in the ORM; it is a statement about where the transaction boundary lives. Prisma's transaction boundary is the call, or an explicit `$transaction` block if you open one. Anything you do between two awaits is outside it, and anything you do over the network — calling a payment API, sending an email, publishing to a queue — cannot be inside a database transaction in any meaningful sense, because the database cannot roll back the outside world. Recognising this boundary is the single most useful mental model for writing correct write paths.

There are three practical responses. The first is to widen the transaction: put all the database writes that must agree into one interactive `$transaction`, accepting that you are now holding locks for longer and that the transaction has a timeout you should think about. The second is to make each step idempotent, so that a retry after a partial failure is safe — a unique constraint on an idempotency key, or an update that is a no-op when the row is already in the target state. The third is the outbox pattern: write the intent to a database table inside the same transaction as the business change, and let a separate worker read that table and perform the external side effect, marking it done afterwards. The external call is then at-least-once, which is a property you can actually design for.

A useful exercise is to take one endpoint and draw a vertical line after every `await`. Each line is a place where the process can die and leave the world in a state you did not intend. Then ask, for each line, whether the system is safe to retry from the beginning. If the answer is no, you have found the exact spot where an idempotency key, a transaction boundary or an outbox belongs. This kind of reasoning is what separates code that works in development from code that survives a deploy mid-request.

## 中文

一次 Prisma 呼叫可以牽涉很多行。一次嵌套寫入去建立一個用戶、他的個人檔案和三張訂單，從你的角度看是一個 `create`，從數據庫的角度看卻是幾條語句。你得到的保證是那次呼叫之內的原子性：Prisma 把整件事包在一個交易裡，所以要麼全部落地，要麼全部不落地。真正坑人的缺口，是那次呼叫之外的一切。如果你的請求處理器先 `create` 一張訂單，然後 `update` 扣減庫存，然後 `await` 一個支付服務供應商，然後再 `update` 把訂單標記為已付款，你就有四個各自獨立的工作單元。任何一個都可以成功而緊接的下一個失敗，而 Prisma 不會替你回滾前面那些。

這不是 ORM 的缺陷，而是關於交易邊界落在哪裡的一項陳述。Prisma 的交易邊界就是那次呼叫，或者是你自己打開的一個明確 `$transaction` 區塊。你在兩個 await 之間做的任何事都在它之外，而你在網絡上做的任何事——呼叫支付 API、發電郵、發佈到隊列——在任何有意義的層面上都不可能放進數據庫交易裡，因為數據庫無法回滾外面的世界。認清這條邊界，是寫出正確寫入路徑最有用的心智模型。

實務上有三種應對。第一是擴大交易：把所有必須一致的數據庫寫入放進同一個互動式 `$transaction`，並接受你現在持有鎖的時間更長、而這個交易有一個你應該想清楚的超時設定。第二是讓每一步都冪等，令部分失敗之後的重試是安全的——例如對冪等鍵加唯一約束，或者用一個在該行已經處於目標狀態時變成無操作（no-op）的 update。第三是 outbox 模式：把意圖寫進一張數據庫表，與業務變更放在同一個交易裡，然後讓另一個獨立工作者讀那張表、執行外部副作用、之後再標記為已完成。如此一來外部呼叫就是至少一次（at-least-once）的語義，而這是你可以真正針對它設計的性質。

一個很有用的練習：拿一個端點，在每一個 `await` 之後畫一條垂直線。每一條線都是一個行程可能死掉、並把世界留在你並不想要的狀態的位置。然後對每一條線問：系統從頭重試是否安全？如果答案是不，你就找到了冪等鍵、交易邊界或 outbox 應該放的位置。這種推理方式，正是把「在開發環境跑得通」的程式碼，與「能在部署途中活下來」的程式碼區分開來的東西。

## Key Takeaway

Prisma guarantees atomicity only within a single call or an explicit transaction, so every await outside that boundary is a place where you must design for idempotency or use an outbox.

## Related Concepts
- Interactive transactions
- Idempotency keys and outbox pattern

## Diagram
```mermaid
flowchart TD
    A[Request Handler] --> B[Prisma create order]
    B --> C[Prisma update inventory]
    C --> D[Await payment provider]
    D --> E[Prisma update order paid]
    B --> F[Call boundary atomic]
    C --> G[Separate unit of work]
    D --> G
    E --> G
    G --> H[No rollback of earlier steps]
```
