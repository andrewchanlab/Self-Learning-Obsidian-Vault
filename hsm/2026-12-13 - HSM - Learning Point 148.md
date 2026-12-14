---
title: "2026-12-13 - HSM - Learning Point 148"
tags:
  - learning
  - hsm
created: 2026-12-13
---

# The Vault as a Shared Dependency: Designing Applications That Survive an HSM Outage

## English

An HSM is a single logical service that many parts of a system may depend on: TLS termination, token signing, database column encryption, code-signing pipelines, and authentication flows can all route through the same vault. That makes it a shared dependency, and shared dependencies fail in correlated ways. If the appliance goes down, loses its network path, or has its firmware upgraded, every consumer degrades at the same moment. Redundancy in the application tier does not help if all replicas call the same unavailable vault.

The design question is therefore not 'how do I make the HSM highly available?' but 'what should each consumer do when the vault is not?' The answers differ by workload. A TLS handshake that needs a private key can fail closed and refuse the connection; a session that already holds a negotiated key may continue until renegotiation. A batch job that signs documents can pause and retry; a real-time payment authorisation may need a pre-authorised fallback or a hard stop. Deciding these behaviours in advance is an architectural act, not an operational one.

A useful pattern is to separate the 'hot path' from the 'cold path'. Keys that must be used on every request — for example, a symmetric key encrypting a high-volume data stream — can be wrapped by the HSM and cached in memory in wrapped form, so the vault is only needed at startup and rotation. Keys that are used rarely but must never leave the boundary — a root CA signing key — can tolerate the vault being unavailable, because nothing depends on them at millisecond latency. Matching each key's usage pattern to its availability requirement is the core of the design.

Finally, treat HSM unavailability as a rehearsed scenario, not a hypothetical. Test what your system does when the vault is unreachable, when it returns errors, and when it comes back with a different firmware version. The vault is a dependency like any other; the systems that survive its absence are the ones that were designed to expect it.

## 中文

HSM 是一個單一的邏輯服務，系統中許多部分都可能依賴它：TLS 終結、token 簽署、資料庫欄位加密、程式碼簽署流程、身分驗證流程，全都可能經由同一個保險庫。這使它成為共享依賴，而共享依賴會以相關聯的方式失效。如果設備停機、失去網絡路徑，或進行韌體升級，所有消費者在同一刻一起降級。應用層的冗餘幫不上忙，因為所有副本呼叫的都是同一個不可用的保險庫。

所以設計問題不是「我如何令 HSM 高可用？」，而是「當保險庫不可用時，每個消費者應該做甚麼？」答案因工作負載而異。需要私鑰的 TLS 握手可以選擇失敗關閉、拒絕連線；已經持有協商金鑰的 session 則可繼續運作，直到重新協商。批次簽署文件的任務可以暫停並重試；即時付款授權則可能需要預先授權的備援，或直接硬性停止。事先決定這些行為，是架構行為，不是運維行為。

一個有用的模式，是把「熱路徑」與「冷路徑」分開。每個請求都必須使用的金鑰——例如加密大量資料流的對稱金鑰——可以由 HSM 封裝後，以封裝形態快取在記憶體中，於是保險庫只在啟動與輪換時才需要。使用頻率低但絕不能離開邊界的金鑰——例如根 CA 簽署金鑰——則可以容忍保險庫暫時不可用，因為沒有東西以毫秒級延遲依賴它。把每把金鑰的使用模式與其可用性需求配對，就是設計的核心。

最後，請把 HSM 不可用視為需要演練的情境，而非假設。測試當保險庫無法連線、回傳錯誤，以及以不同韌體版本回來時，你的系統會怎樣。保險庫跟其他依賴一樣；能在它缺席時存活的系統，都是那些被設計成預期它會缺席的系統。

## Key Takeaway

Because an HSM is a shared dependency whose failures are correlated, each consumer must have an explicit, rehearsed policy for what it does when the vault is unavailable.

## Related Concepts
- What Happens When the HSM Is Down: Designing for Cryptographic Unavailability
- The HSM as a Shared Failure Surface: Correlated Outages and the Illusion of Redundancy

## Diagram
```mermaid
flowchart TD
    A[Shared HSM Vault] --> B[TLS Termination]
    A --> C[Token Signing]
    A --> D[Column Encryption]
    A --> E[Code Signing]
    B --> F[Fail Closed]
    C --> G[Pause and Retry]
    D --> H[Cache Wrapped Key]
    E --> I[Hard Stop]
```
