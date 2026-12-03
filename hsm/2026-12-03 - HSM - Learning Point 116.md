---
title: "2026-12-03 - HSM - Learning Point 116"
tags:
  - learning
  - hsm
created: 2026-12-03
---

# The HSM as a Cryptographic Co-Processor: Offloading Work Without Offloading Trust

## English

One of the least discussed ways to use an HSM is not as a key vault but as a compute engine. Some HSMs expose bulk symmetric operations — AES-CBC, AES-GCM, HMAC — as mechanisms you can call at high rate, and a few even support asymmetric acceleration for RSA or ECDSA signing at thousands of operations per second. When you use the HSM this way, you are treating it as a cryptographic co-processor: a specialised chip that sits alongside your CPU and does the expensive maths. The appeal is obvious. A general-purpose CPU running AES-GCM in software can manage a few hundred megabytes per second per core; a dedicated cryptographic engine inside an HSM can often do more, and it does so with the key never leaving the tamper boundary. The trade-off is that every operation must cross a boundary — a PCIe bus, a network socket, or a shared memory region — and that crossing has a cost measured in microseconds. For bulk encryption of a large file, the per-call overhead dominates and the HSM loses to software. For high-value, low-volume operations like signing a certificate or unwrapping a data key, the HSM wins on every axis that matters.

The key architectural insight is that offloading computation and offloading trust are different decisions. If you offload a bulk encryption job to an HSM, you are still trusting the HSM with the key — but you are also trusting it with the plaintext, because the plaintext must enter the boundary to be encrypted. That is a much stronger trust requirement than simply asking the HSM to sign a hash you computed yourself. A signing request sends only a digest across the boundary; a bulk encryption request sends the data. The HSM becomes a place where plaintext lives, however briefly, and that changes your threat model. Some deployments therefore use the HSM only for key wrapping — it holds the master key, unwraps a data key, hands the data key back to the application, and the application does the bulk work in software. This is the envelope pattern, and it exists precisely because offloading trust is expensive while offloading computation is cheap.

A second consideration is batching. HSMs are optimised for throughput when operations are queued, not when they are issued one at a time. A single sign call might cost 200 microseconds of latency; a batch of 100 sign calls might cost 2 milliseconds total, because the HSM can pipeline them internally. Applications that talk to an HSM synchronously, one call at a time, leave most of the hardware idle. Applications that batch — accumulating requests, submitting them together, and collecting results — can achieve an order of magnitude more throughput from the same device. This is why many HSM client libraries expose asynchronous or multi-part APIs, and why a naive wrapper that hides them behind a simple blocking function is often a performance trap.

Finally, there is the question of what happens when the co-processor is busy. Unlike a CPU, an HSM has a fixed number of cryptographic engines, and once they are saturated, requests queue. That queue is finite. When it fills, the HSM starts rejecting requests, and the application sees errors that look like failures but are really backpressure. A well-designed system treats the HSM as a shared resource with a known capacity, applies rate limiting upstream, and has a fallback path for when the queue is full. Treating the HSM as an infinitely fast black box is the most common way to discover, in production, that it is not.

The mental model to keep is this: the HSM is a co-processor with a narrow pipe and a small number of engines, sitting behind a trust boundary. Use it for the operations where trust matters most and volume is modest. Push bulk work elsewhere, and use wrapping to keep the master key inside the boundary while the data key does the heavy lifting outside. That division of labour is what makes HSM-backed systems both secure and fast enough to be practical.

## 中文

其中一個最少人討論的 HSM 用法，並非把它當作金鑰保險庫，而是當作運算引擎。部分 HSM 會以 mechanism 形式提供大量對稱運算——AES-CBC、AES-GCM、HMAC——讓你以高速率呼叫，少數甚至支援 RSA 或 ECDSA 簽名的非對稱加速，每秒可達數千次操作。以這種方式使用時，你是把 HSM 當成密碼學協處理器：一顆專門的晶片，緊貼你的 CPU，負責做昂貴的數學運算。吸引力很明顯。通用 CPU 用軟體跑 AES-GCM，每個核心每秒只能處理幾百 MB；HSM 內部的專用密碼引擎往往更快，而且金鑰永遠不離開防篡改邊界。代價是每一次操作都必須跨越邊界——PCIe 匯流排、網路 socket，或共享記憶體區域——而這次跨越的成本以微秒計。對於大型檔案的批次加密，每次呼叫的開銷會主導一切，HSM 反而輸給軟體。對於高價值、低數量的操作，例如簽發憑證或解封資料金鑰，HSM 在每一個重要維度上都勝出。

關鍵的架構洞見是：解除安裝運算與解除安裝信任是兩個不同的決定。如果你把批次加密工作解除安裝給 HSM，你仍然把金鑰託付給 HSM——但你同時也把明文託付給它，因為明文必須進入邊界才能被加密。這比僅僅要求 HSM 簽署你自己計算好的雜湊，是一個強得多的信任要求。簽名請求只把摘要送過邊界；批次加密請求則把資料送過去。HSM 於是成為明文曾經存在的地方，哪怕只是一瞬，而這改變了你的威脅模型。因此有些部署只用 HSM 做金鑰包裝——它持有主金鑰，解封資料金鑰，把資料金鑰交回應用程式，應用程式則在軟體中做批次工作。這就是信封模式，它存在的理由正是：解除安裝信任很昂貴，解除安裝運算則很便宜。

第二個考慮是批次處理。HSM 在操作被排隊時才達到吞吐量最佳化，而不是逐個發出時。單次簽名呼叫可能花 200 微秒延遲；一批 100 次簽名呼叫可能總共只花 2 毫秒，因為 HSM 可以在內部把它們流水線化。同步地、一次一個呼叫地與 HSM 溝通的應用程式，會讓大部分硬體閒置。會批次處理的應用程式——累積請求、一起提交、再收集結果——可以從同一部裝置獲得高一個數量級的吞吐量。這就是為何許多 HSM 客戶端程式庫會提供非同步或多段式 API，也是為何一個把這些 API 藏在簡單阻塞函式後面的封裝，往往是效能陷阱。

最後是協處理器忙碌時怎麼辦的問題。與 CPU 不同，HSM 有固定數量的密碼引擎，一旦飽和，請求就會排隊。那個佇列是有限的。當它填滿，HSM 開始拒絕請求，應用程式看到的錯誤看似故障，其實是背壓。設計良好的系統會把 HSM 視為容量已知的共享資源，在上游施加速率限制，並在佇列滿時有後備路徑。把 HSM 當成無限快的黑盒，是發現在生產環境中它並非如此的最常見方式。

要記住的心智模型是：HSM 是一部協處理器，管道狹窄、引擎數量有限，位於信任邊界之後。把它用於信任最重要而數量適中的操作。把批次工作推到別處，並用包裝讓主金鑰留在邊界內，由資料金鑰在外面做粗重工作。這種分工，正是令 HSM 支撐的系統既安全又夠快、可以實際落地的原因。

## Key Takeaway

Treat the HSM as a narrow-pipe co-processor: offload trust (key custody, wrapping, signing) but not bulk plaintext, and batch calls to use its engines efficiently.

## Related Concepts
- Key Wrapping and the Envelope Pattern
- The Performance Cost of the Tamper Boundary

## Diagram
```mermaid
flowchart TD
    A[Application CPU] --> B[Decision Which Operation]
    B --> C[Bulk Encryption Request]
    B --> D[Signing Request]
    C --> E[Plaintext Crosses Boundary]
    D --> F[Only Digest Crosses Boundary]
    E --> G[HSM Holds Key and Plaintext]
    F --> H[HSM Holds Key Only]
```
