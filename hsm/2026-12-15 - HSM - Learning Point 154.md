---
title: "2026-12-15 - HSM - Learning Point 154"
tags:
  - learning
  - hsm
created: 2026-12-15
---

# Designing the Application Around the Vault: Caching, Batching, and the Cost of Trust

## English

The most common architectural mistake with HSMs is not choosing the wrong device but using it in the wrong place. A vault is a scarce, serialised, high-latency resource, so the application's job is to minimise how often it needs to call into it while never weakening the guarantee that only the vault ever touches the key. The core tension is that every optimisation which reduces HSM calls also moves trust outward — into memory, into caches, into other processes — and the design question is always whether that outward movement preserves the security property you actually need.

Batching is the safest optimisation. If you must sign 10,000 records, you do not need 10,000 separate HSM calls; you can hash each record, build a Merkle tree over the hashes, and sign only the root. One vault operation now authenticates the whole batch, and any verifier can check an individual record against the root with a short proof. Similarly, a TLS terminator can use session tickets signed by a single long-lived HSM key so that resumptions never touch the vault, while the ticket key itself is protected. The pattern generalises: put the expensive, key-touching operation at the root of a structure and let cheap, key-free work fan out.

Caching is riskier and must be analysed per key. Caching a public-key verification result is harmless — no secret involved. Caching a derived symmetric key in application memory means the key now exists outside the boundary, which may be acceptable for a short-lived session key with a narrow blast radius, and unacceptable for a signing key. The disciplined approach is to classify every key by extractability and lifetime, then decide which may be cached, for how long, in which process, and under what memory hygiene. Anything non-extractable has no cache option at all; the only lever is batching.

Asynchronous systems meet synchronous vaults badly. If a request handler blocks on an HSM call, a queue forms, and under load the vault becomes the latency floor for the entire service. The usual remedies are a dedicated worker pool sized to the vault's concurrency, a bounded queue with explicit backpressure so that overload fails fast rather than timing out everywhere, and a clear separation between operations that must be synchronous (a signature the user is waiting on) and those that can be deferred (audit records, batch attestations). Circuit breakers that shed non-essential vault work under pressure protect the essential work.

Finally, design for the vault's absence. Every HSM-backed path needs a defined behaviour when the vault is unreachable: fail closed for signing and authentication, fail open only where a documented business decision permits it, and never silently fall back to a software key. The cleanest systems make the vault a hard dependency on a small number of critical paths and keep everything else independent of it — because a trust boundary you can route around is not a trust boundary at all.

## 中文

使用 HSM 最常見的架構錯誤，不是選錯裝置，而是把它放在錯誤的位置。金庫是一種稀缺、序列化、高延遲的資源，因此應用程式的職責是盡量減少呼叫它的次數，同時絕不削弱「只有金庫能觸碰金鑰」這項保證。核心張力在於：每一項減少 HSM 呼叫的最佳化，同時也把信任往外推——推進記憶體、推進快取、推進其他行程——而設計問題永遠是：這種外推是否保住了你真正需要的安全性質。

批次處理是最安全的最佳化。若你要簽 10,000 筆記錄，不需要 10,000 次獨立的 HSM 呼叫；你可以先雜湊每筆記錄，對雜湊建立 Merkle 樹，只簽根雜湊。一次金庫操作就認證了整批資料，而任何驗證者都能用一段簡短證明，把個別記錄對照到根。類似地，TLS 終結器可用由單一長壽命 HSM 金鑰簽章的會話票證，使會話恢復永遠不觸碰金庫，而票證金鑰本身仍受保護。這個模式可以推廣：把昂貴、觸碰金鑰的操作放在結構的根部，讓便宜、不觸碰金鑰的工作向外擴散。

快取風險較高，必須逐把金鑰分析。快取公鑰驗證結果無害——不涉及秘密。把衍生出的對稱金鑰快取在應用程式記憶體中，意味著該金鑰現在存在於邊界之外；對生命週期短、影響半徑窄的會話金鑰或許可接受，對簽章金鑰則不可接受。有紀律的做法是依可匯出性與生命週期為每把金鑰分類，再決定哪些可以快取、快取多久、在哪個行程中、以及需要什麼記憶體衛生。任何不可匯出的金鑰根本沒有快取選項，唯一的槓桿就是批次處理。

非同步系統與同步金庫相遇時往往很糟。若請求處理常式阻塞在 HSM 呼叫上，就會形成佇列，而在高負載下金庫成為整個服務的延遲下限。常見的解方是：依金庫的並行度配置專用工作池；使用有界佇列並明確施加背壓，使過載時快速失敗而非到處逾時；以及清楚區分必須同步的操作（使用者正在等待的簽章）與可延後的操作（稽核紀錄、批次證明）。在壓力下卸除非必要金庫工作的斷路器，可以保護必要的工作。

最後，要為金庫缺席而設計。每條依賴 HSM 的路徑都需要在金庫不可達時有明確行為：簽章與認證預設失敗關閉（fail closed），只有在有書面業務決策允許的地方才失敗開放，且絕不默默退回軟體金鑰。最乾淨的系統會讓金庫只成為少數關鍵路徑的硬性依賴，其餘一切與它無關——因為一條你可以繞過的信任邊界，根本不是信任邊界。

## Key Takeaway

Because an HSM is a scarce synchronous resource, the right architecture batches key-touching work at the root of a structure, caches only what is safely extractable, applies explicit backpressure, and defines fail-closed behaviour for the vault's absence.

## Related Concepts
- Merkle trees and batch signing
- Backpressure and circuit breaking for scarce dependencies

## Diagram
```mermaid
flowchart TD
    A[Application Needs Many Operations] --> B[Batch At Root]
    B --> C[Hash Records And Merkle Root]
    C --> D[Single Vault Sign Of Root]
    D --> E[Fan Out Key Free Proofs]
    A --> F[Classify Keys By Extractability]
    F --> G[Cache Only Safe Keys]
    F --> H[Never Cache Non Extractable Keys]
```
