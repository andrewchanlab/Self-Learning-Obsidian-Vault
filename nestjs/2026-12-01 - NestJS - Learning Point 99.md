---
title: "2026-12-01 - NestJS - Learning Point 99"
tags:
  - learning
  - nestjs
created: 2026-12-01
---

# Multi-Step Writes Without Distributed Transactions: Sagas and Compensating Actions

## English

Once a business operation spans more than one service, or more than one datastore you cannot enlist in a single transaction, the database's all-or-nothing promise no longer applies. You cannot open a transaction that covers an HTTP call to a payment provider and an insert into your own orders table. Distributed transaction protocols exist, but they are operationally heavy and rarely a good fit for microservices, so most systems adopt a saga instead: a sequence of local transactions, each in one service, paired with compensating actions that undo the earlier steps if a later one fails.

The mental model is a relay race where each runner can be asked to run backwards. Booking a trip might reserve a flight, then a hotel, then charge the card. If the charge fails, you do not roll back in the database sense; you call the hotel's cancel endpoint and the airline's cancel endpoint in reverse order. Those compensations are ordinary business operations, not magic, which means they must be idempotent and must be able to fail themselves. A compensation that fails leaves the system in a state that needs human or automated reconciliation, and good designs plan for that.

In NestJS, sagas are usually implemented with an orchestrator: a service that owns the state machine of the process, records each step's outcome, and decides what to do next. The orchestrator persists its progress so that a crash mid-saga can resume rather than lose track. You can model the state as a row in a table with a status column, or use a workflow engine, but either way the orchestrator becomes a first-class part of the domain rather than an afterthought inside a controller.

The choreography alternative has each service react to events from the others, with no central coordinator. It is looser and easier to extend, but much harder to reason about when something goes wrong, because the overall flow exists only implicitly in the sum of subscriptions. For anything with more than a couple of steps, an explicit orchestrator usually pays for itself in debuggability.

A crucial detail is that the messages that drive a saga must be delivered reliably. Publishing to a broker inside the same transaction as the database write is not possible without the outbox pattern, where you write the outgoing message to a table in the same transaction and a separate relay publishes it afterwards. Without that, you get the classic failure: the database commit succeeds, the publish fails, and the next service never hears about the step that already happened.

## 中文

一旦某個業務操作橫跨多個服務，或橫跨多個你無法納入同一筆交易的資料儲存，資料庫「全有或全無」的承諾就不再適用。你無法開一筆交易同時涵蓋對支付供應商的 HTTP 呼叫和自己 orders 表的插入。分散式交易協定確實存在，但運維負擔沉重，通常不適合微服務，所以多數系統改用 saga：一連串的本地交易，每個都在單一服務內，並搭配補償動作，在後續步驟失敗時撤銷先前的步驟。

心智模型是一場接力賽，而每個跑者都可以被要求倒著跑。訂機票的流程可能是：先訂航班、再訂飯店、最後刷卡。如果刷卡失敗，你不是在資料庫意義上回滾，而是依相反順序呼叫飯店的取消端點和航空公司的取消端點。這些補償是普通的業務操作，不是魔法，這代表它們必須冪等（idempotent），而且它們自己也可能失敗。補償失敗會讓系統停在需要人工或自動對帳的狀態，好的設計會為此預留方案。

在 NestJS 裡，saga 通常用編排者（orchestrator）實作：一個擁有流程狀態機的 service，記錄每一步的結果並決定下一步。編排者會持久化自己的進度，讓中途崩潰的 saga 能續跑而不是失去線索。你可以把狀態建模成資料表裡帶狀態欄位的一列，也可以使用工作流引擎，但不論哪種，編排者都會成為領域的一等公民，而不是塞在 controller 裡的附屬品。

另一種選擇是編舞（choreography）：每個服務對其他服務發出的事件做出反應，沒有中央協調者。它更鬆散、更易擴充，但出錯時非常難推理，因為整體流程只隱含存在於所有訂閱關係的總和之中。只要步驟超過兩三個，明確的編排者通常在可除錯性上就已回本。

一個關鍵細節是：驅動 saga 的訊息必須可靠送達。若沒有 outbox 模式，你無法在資料庫寫入的同一筆交易裡發佈到訊息代理。outbox 模式是把要送出的訊息寫進同一筆交易中的一張表，再由獨立的 relay 之後發佈。少了它，就會出現經典的失敗：資料庫 commit 成功、發佈失敗，下一個服務永遠不知道那一步已經發生。

## Key Takeaway

When a business step crosses service boundaries, replace the transaction you cannot have with a saga of local transactions plus idempotent compensations, and make message publishing reliable with an outbox.

## Related Concepts
- Idempotency keys
- Event-driven architecture

## Diagram
```mermaid
flowchart TD
    A[Start Trip Saga] --> B[Reserve Flight]
    B --> C[Reserve Hotel]
    C --> D[Charge Card]
    D -->|success| E[Complete Saga]
    D -->|failure| F[Cancel Hotel]
    F --> G[Cancel Flight]
    G --> H[Mark Failed]
```
