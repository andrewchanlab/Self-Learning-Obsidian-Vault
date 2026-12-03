---
title: "2026-12-03 - Certificate Signing - Learning Point 112"
tags:
  - learning
  - cert-signing
created: 2026-12-03
---

# The Signing Request Queue: Rate Limits, Pending Orders, and Why a Valid CSR Can Sit Unsigned

## English

A CSR is not a command; it is an application. Between 'CSR accepted' and 'certificate issued' there is an order lifecycle managed by the CA's API, and understanding that lifecycle explains a whole class of confusing failures where the cryptography is fine but no certificate appears. In the ACME protocol (the automated issuance standard used by many CAs), you do not submit a CSR and wait. You create an order, the server returns a set of authorizations, you complete each authorization (that is DCV), you finalise the order by submitting the CSR, and only then does the server sign and hand back the certificate. Each step has its own state: an ACME order moves through pending, ready, processing, valid, and invalid (RFC 8555 defines five order statuses, while an individual authorization uses a slightly different set). A CSR that looks perfect can sit in 'processing' while the CA's signing infrastructure works through a queue.

Rate limits are the reason that queue exists. Public CAs must protect themselves from accidental or malicious floods, and they impose limits that are expressed in several dimensions at once: certificates per registered domain per time window, duplicate certificates for the same exact set of names, failed validation attempts, and new orders. The famous 'too many certificates already issued' error is not a cryptographic rejection — it is the CA telling you that the registered domain has exhausted its budget for that time window. At Let's Encrypt this limit is counted per registered domain across all accounts, so other people's orders can trigger it for you. This is why staging environments exist: you rehearse the whole flow against a test endpoint that has much looser limits before you point the automation at production.

There is also a human-shaped queue. Organisational Validation and Extended Validation certificates require a human at the CA to check business registration documents, and that step can take days. During that time the CSR is stored, the key is already generated on your side and must be kept safe, and the order is 'pending'. If you generated the key on a machine that gets rebuilt while you wait, you will receive a certificate for a key you no longer have. This is a real operational trap: the gap between CSR creation and certificate delivery is a window in which your private key must survive.

Duplicate detection is another subtlety. Many CAs will not re-sign an identical request if a valid certificate for the same names already exists and is still fresh; they return the existing certificate instead. That is usually helpful, but it can confuse automation that expects a new serial number on every run. Design your tooling to treat 'certificate returned' as success regardless of whether the serial changed.

Finally, remember that the order record itself is durable state held by the CA. If your automation crashes halfway through, the cleanest recovery is usually to query the order's current status rather than to start a brand-new order, because starting over may burn rate-limit budget and create orphaned authorizations. Treat the order as a small state machine you are driving, not as a single function call.

## 中文

CSR 不是一道命令，而是一份申請。在「CSR 已接受」與「憑證已簽發」之間，存在一個由 CA 的 API 管理的訂單生命週期；理解這個生命週期，就能解釋一整類令人困惑的故障——密碼學上一切正常，卻始終拿不到憑證。在 ACME 協定（許多 CA 使用的自動化簽發標準）中，你不是提交 CSR 然後等待。你先建立一個訂單（order），伺服器回傳一組授權（authorization），你逐一完成每項授權（那就是 DCV），然後提交 CSR 來「完成」（finalise）訂單，此時伺服器才會簽署並交回憑證。每一步都有自己的狀態：ACME 訂單會經過 pending、ready、processing、valid、invalid（RFC 8555 定義咗五種訂單狀態，而每一項授權嘅狀態集合略有不同）。一份看起來完美的 CSR 可以停留在「processing」，因為 CA 的簽署基礎設施正在處理隊列。

限流（rate limit）正是這個隊列存在的原因。公共 CA 必須保護自己免受意外或惡意的洪水式請求，而它們的限額同時以多個維度表達：每個註冊網域在時間視窗內的憑證數量、針對完全相同名稱集合的重複憑證、失敗的驗證嘗試，以及新訂單數量。著名的「too many certificates already issued」錯誤並不是密碼學上的拒絕——而是 CA 告訴你，該註冊網域喺呢個時間視窗內嘅額度已經用盡。喺 Let's Encrypt，呢個限額係按註冊網域、跨所有帳戶計算，所以其他人嘅訂單都有可能觸發你嘅錯誤。這正是預備環境（staging）存在的理由：先在限額寬鬆得多的測試端點上排練整個流程，然後才把自動化指向生產環境。

還有一種「人形」的隊列。組織驗證（OV）和擴展驗證（EV）憑證需要 CA 的人員核對商業登記文件，這一步可能要花數天。在這段時間裡，CSR 被保存著，金鑰早已在你這邊產生並且必須妥善保管，而訂單處於「pending」。如果你在金鑰所在的機器上等待期間重建了系統，你將會收到一張對應你已不再持有的金鑰的憑證。這是一個真實的營運陷阱：從建立 CSR 到交付憑證之間的間隙，是一個你的私鑰必須存活的視窗。

重複偵測是另一個微妙之處。許多 CA 不會為一份相同的請求重複簽署，如果同一組名稱的有效憑證已經存在且仍然新鮮；它們會回傳既有的憑證。這通常很有幫助，但會令那些期望每次執行都得到新序號的自動化工具困惑。設計你的工具時，應把「取得憑證」視為成功，而不論序號是否改變。

最後要記住，訂單記錄本身是 CA 持有的持久狀態。如果你的自動化中途崩潰，最乾淨的復原方式通常是查詢訂單的當前狀態，而不是開一張全新的訂單，因為重頭開始可能消耗限流額度並產生孤兒授權。把訂單視為一個你在驅動的小型狀態機，而不是一次函數呼叫。

## Key Takeaway

A CSR is an application into a stateful order pipeline, not a command — rate limits, human review, and pending states can delay or block a cryptographically perfect request.

## Related Concepts
- ACME order lifecycle
- CA rate limits

## Diagram
```mermaid
flowchart TD
    A[CSR Created] --> B[Order Created]
    B --> C[Authorizations Returned]
    C --> D[DCV Completed]
    D --> E[Order Finalized]
    E --> F[Queued Processing]
    F --> G[Rate Limit Check]
    G --> H[Certificate Issued]
```
