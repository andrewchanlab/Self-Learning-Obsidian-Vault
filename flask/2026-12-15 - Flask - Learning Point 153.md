---
title: "2026-12-15 - Flask - Learning Point 153"
tags:
  - learning
  - flask
created: 2026-12-15
---

# Retry-Safe Side Effects: Designing Flask Endpoints That Survive Duplicate Delivery

## English

Any POST endpoint that changes state will eventually be called twice with the same intent — a user double-clicks, a mobile client retries after a timeout, a proxy resends because it never saw your response. The network does not guarantee that a request is delivered once, only that it is delivered at least once or not at all, so your application has to decide what a duplicate means. The standard answer is an idempotency key: the client generates a unique token per logical operation, sends it in a header, and the server records the token together with the result so a repeat returns the same answer instead of performing the work again.

The implementation is mostly bookkeeping, and the bookkeeping is where it goes wrong. A naive approach — check a table for the key, then do the work, then insert the key — has a race: two concurrent requests both see "not present" and both proceed. You need the insert to happen first inside the same transaction as the side effect, with a unique constraint on the key so the database rejects the loser. In Flask with raw SQL that looks like an `INSERT ... ON CONFLICT DO NOTHING` (or catching an integrity error), then checking whether your row was the one inserted; if not, you read the stored result and return it. Getting this right means the side effect and the key record commit or roll back together, which is why the key must live in the same database as the effect, not in a separate cache.

You also have to decide what to store. Storing just the key lets you detect duplicates but not answer them; the retry will get a 409 or a 200 with no body and the client will not know whether the payment went through. Store the response status, a serialised body, and ideally a hash of the request payload so you can detect a client reusing a key for a genuinely different request — that is a bug on the client side, and returning 422 Unprocessable Entity is the honest signal. Keep a TTL: keys do not need to live forever, but they must outlive the client's retry window, which is often longer than people assume (mobile SDKs retry for minutes).

A subtlety specific to Flask is that the idempotency check must run before any irreversible external call, and the external call itself is not transactional. If you charge a card and then crash before committing the key, the retry charges again. The usual mitigation is to pass the idempotency key downstream to the payment provider, which applies the same deduplication on its side, and to record an "attempted" row before the call so you can reconcile later. This is the same pattern used for sending email: record intent, send, then mark sent, and let a reconciliation job find rows stuck in "attempted".

Finally, idempotency is not the same as safety. Making POST idempotent does not make it a GET, and you should not cache POST responses in shared caches. What you are buying is a guarantee about your own state machine: for a given key, the effect happens at most once and the response is stable. That property is what lets a client retry aggressively without fear, and it is worth the extra table and the extra constraint.

## 中文

任何會改變狀態的 POST 端點，最終都會被以相同意圖呼叫兩次——使用者連點兩下、行動使用者端在逾時後重試、代理因為從未看到你的回應而重送。網路不保證請求只送達一次，只保證至少送達一次或完全沒有，所以你的應用程式必須自己定義「重複」是什麼意思。標準答案是冪等鍵（idempotency key）：使用者端為每個邏輯操作產生一個唯一代號，放在標頭送出，伺服器記錄該代號與結果，於是重複送達時回傳相同答案，而不是再做一次工作。

實作上主要是記帳，而錯誤通常就出在記帳。天真做法——先查表看鍵是否存在，再做工作，最後插入鍵——存在競態：兩個並行請求都看到「不存在」，於是都往下做。你需要讓插入動作先發生，並與副作用在同一個交易中完成，同時在鍵上設唯一約束，讓資料庫拒絕後到的那個。在 Flask 搭配原生 SQL 時，這長得像 `INSERT ... ON CONFLICT DO NOTHING`（或捕捉完整性錯誤），然後檢查被插入的那一列是不是你；若不是，就讀取已儲存的結果並回傳。做對這件事意味著副作用與鍵記錄必須一起提交或一起回滾，這就是為什麼鍵必須與副作用存在同一個資料庫，而不是另一個快取。

你還得決定要存什麼。只存鍵可以偵測重複，卻無法回答重複；重試會拿到 409 或沒有 body 的 200，使用者端根本不知道付款有沒有成功。應該儲存回應狀態、序列化後的 body，最好再加上請求內容的雜湊，讓你能偵測使用者端把同一個鍵用於真正不同的請求——那是使用者端的 bug，回傳 422 Unprocessable Entity 才是誠實的訊號。也要設 TTL：鍵不必永久儲存，但必須活得比使用者端的重試視窗更久，而那個視窗往往比人們以為的更長（行動 SDK 會重試好幾分鐘）。

Flask 特有的一個微妙之處：冪等檢查必須在任何不可逆的外部呼叫之前執行，而外部呼叫本身不是交易性的。如果你刷了卡，然後在提交鍵之前當機，重試就會再刷一次。常見的緩解方式是把冪等鍵往下游傳給支付服務商，讓對方在自己那一側做同樣的去重，並在呼叫前先寫一列「已嘗試」，以便日後對帳。寄送電郵也是同一套模式：記錄意圖、送出、標記已送，再讓對帳工作找出卡在「已嘗試」的列。

最後，冪等不等於安全。把 POST 做成冪等，並不會讓它變成 GET，你也不該把 POST 回應放進共用快取。你買到的是關於自己狀態機的保證：對某個鍵而言，副作用至多發生一次，且回應穩定。正是這個性質讓使用者端可以放心地積極重試，而為此多開一張表、多加一個約束是值得的。

## Key Takeaway

Idempotency keys only work when the key insert and the side effect share one transaction, and the key must be propagated downstream to anything that cannot roll back.

## Related Concepts
- Database unique constraints
- Distributed retry semantics

## Diagram
```mermaid
flowchart TD
    A[Request with Idempotency Key] --> B[Begin Transaction]
    B --> C[Insert Key ON CONFLICT DO NOTHING]
    C --> D{Row Inserted}
    D -->|Yes| E[Perform Side Effect]
    E --> F[Store Response and Commit]
    D -->|No| G[Read Stored Response]
    G --> H[Return Same Answer]
```
