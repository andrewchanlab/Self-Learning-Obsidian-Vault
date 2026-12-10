---
title: "2026-12-11 - HSM - Learning Point 142"
tags:
  - learning
  - hsm
created: 2026-12-11
---

# The Vault as a Slow Neighbour: Co-Tenancy, Noisy Neighbours, and the Physics of Sharing a Cryptographic Engine

## English

Every HSM has a finite amount of cryptographic hardware. A typical appliance contains one or more cryptographic co-processors — dedicated chips that do modular exponentiation, elliptic-curve point multiplication, symmetric encryption, and hashing much faster than the main CPU could. Those co-processors are the expensive part of the device, and they are shared by every session, every partition, and every application that talks to the appliance. When you size an HSM, you are really sizing the co-processor, and when you saturate it, every caller on the device feels it. This is the noisy-neighbour problem, and it is more subtle inside an HSM than on a general-purpose server because you cannot add more co-processors, you cannot migrate your work to a less-loaded appliance without a key ceremony, and the scheduling policy is set by firmware you cannot inspect.

The first thing to understand is that different operations cost wildly different amounts of co-processor time. A symmetric AES-GCM encryption of a short message is measured in microseconds. An RSA-2048 signature is measured in fractions of a millisecond on a hardware accelerator, and an RSA-4096 signature is several times slower because the modular exponentiation scales roughly with the cube of the key size. An elliptic-curve signature on P-256 is faster than RSA-2048, but an ECDH key agreement is a different operation with a different cost. When you mix workloads on one appliance — say, TLS handshakes from a web tier alongside batch code signing — the RSA operations from the batch job will starve the handshakes, because the co-processor processes them in whatever order the firmware's scheduler chooses.

The scheduler is the part you cannot see. Most HSMs do not offer fair queuing across sessions or partitions; they process requests as they arrive, with some internal prioritisation that the vendor chooses and rarely documents. Some devices allow you to configure per-partition throughput limits, but many do not, and even those that do usually limit request rate rather than co-processor time. The practical effect is that a single misbehaving client — a batch job with a retry loop, a misconfigured service that re-signs on every request, a runaway script — can degrade latency for every other tenant on the device. This is why operators are told to monitor the HSM's own counters, not just application-side latency, because the device knows how busy it is and your application only knows how long it waited.

The mitigation strategies are architectural rather than operational. The first is to separate workloads by criticality: put latency-sensitive operations (TLS handshakes, authentication tokens) on one appliance or partition and batch operations (code signing, certificate renewal, log signing) on another, even if both are the same model. The second is to reduce the number of co-processor operations per unit of business value: cache signatures where the protocol allows, use session resumption so TLS does not re-handshake on every connection, prefer symmetric operations where the security model permits, and avoid re-signing the same payload repeatedly. The third is to measure before you promise: run a benchmark that mimics your real mix of operations, not a synthetic RSA-signatures-per-second figure from the datasheet, because the datasheet number is usually a single-operation best case with no contention.

The deeper lesson is that an HSM is a shared physical resource in a way that most software services are not. A software service can be horizontally scaled by adding replicas, and a slow replica can be replaced. An HSM cannot be scaled that way without replicating the keys, which requires a ceremony, and it cannot be replaced without a migration plan. This makes capacity planning for an HSM a first-class architectural concern, not an afterthought. The teams that get this right treat the HSM like a database with a fixed connection pool: they budget operations per second, they monitor saturation, they isolate workloads, and they design their systems so that a slow vault degrades gracefully rather than failing hard. The teams that get it wrong discover the noisy-neighbour problem during an incident, when the batch job and the login flow are competing for the same co-processor and nobody can explain why authentication is slow.

## 中文

每一部 HSM 都有有限的密碼學硬件。典型設備包含一個或多個密碼學協處理器——專用晶片，做模冪、橢圓曲線點乘、對稱加密和雜湊，比主 CPU 快得多。這些協處理器是裝置昂貴的部分，而且被每個工作階段、每個分割區、每個與設備通訊的應用程式共用。當你為 HSM 做容量規劃，你其實是在為協處理器做容量規劃；而當你把它飽和，裝置上每個呼叫者都會感受到。這就是「吵鬧鄰居」問題，而且在 HSM 內部比在通用伺服器上更微妙，因為你不能加協處理器，你不能在沒有金鑰儀式的情況下把工作遷移到負載較低的設備，而且排程政策由你無法檢視的韌體決定。

首先要理解的是，不同操作的協處理器成本差異極大。短訊息的對稱 AES-GCM 加密以微秒計。RSA-2048 簽章在硬件加速器上以零點幾毫秒計，而 RSA-4096 簽章慢好幾倍，因為模冪的規模大致隨金鑰大小的三次方增長。P-256 上的橢圓曲線簽章比 RSA-2048 快，但 ECDH 金鑰協商是另一種操作，成本也不同。當你在同一部設備上混合工作負載——比如說，來自網站層的 TLS 握手，加上批次程式碼簽章——批次工作的 RSA 操作會令握手捱餓，因為協處理器按韌體排程器選擇的順序處理它們。

排程器是你看不到的部分。大部分 HSM 不提供跨工作階段或分割區的公平排隊；它們按請求到達的順序處理，加上一些廠商自選、鮮有記錄的內部優先順序。有些裝置容許你設定每個分割區的吞吐量上限，但很多不容許，而那些容許的通常限制的是請求速率而不是協處理器時間。實際效果是：一個行為不當的客戶端——帶重試迴圈的批次工作、每個請求都重新簽章的錯誤配置服務、失控的腳本——可以拖慢裝置上每個其他租戶的延遲。這就是為何營運人員被教導要監控 HSM 自己的計數器，而不只是應用程式端的延遲，因為裝置知道自己有多忙，而你的應用程式只知道它等了多久。

緩解策略是架構性的，不是營運性的。第一是按重要性分離工作負載：把延遲敏感的操作（TLS 握手、認證權杖）放在一部設備或分割區，把批次操作（程式碼簽章、憑證更新、日誌簽章）放在另一部，即使兩部是同一型號。第二是減少每單位商業價值的協處理器操作數量：在協議容許的地方快取簽章、使用工作階段恢復令 TLS 不必每個連線都重新握手、在安全模型容許的地方偏好對稱操作、避免重複簽署同一份內容。第三是先量度再承諾：跑一個模仿你真實操作組合的基準測試，而不是數據表上合成的「每秒 RSA 簽章數」，因為數據表數字通常是單一操作、無競爭下的最佳情況。

更深的教訓是：HSM 是一種共用的實體資源，而大部分軟件服務不是。軟件服務可以透過加副本橫向擴展，慢的副本可以被替換。HSM 不能那樣擴展，除非複製金鑰，而那需要儀式；也不能在沒有遷移計劃的情況下被替換。這令 HSM 的容量規劃成為首要的架構關注點，而不是事後補救。做對的團隊把 HSM 當作有固定連線池的資料庫：他們預算每秒操作數、監控飽和度、隔離工作負載，並設計系統令緩慢的保管庫優雅降級而不是硬性失敗。做錯的團隊會在事故期間發現吵鬧鄰居問題，那時批次工作和登入流程正在爭奪同一個協處理器，而沒有人能解釋為何認證很慢。

## Key Takeaway

An HSM's co-processor is a shared, non-scalable resource, so capacity planning and workload isolation are architectural obligations rather than operational tuning.

## Related Concepts
- The HSM as a Shared Bottleneck: Queues, Sessions, and Backpressure
- HSM Throughput in Practice: Benchmarking and Sizing the Vault

## Diagram
```mermaid
flowchart TD
    A[Callers Send Requests] --> B[Firmware Scheduler]
    B --> C[Shared Crypto CoProcessor]
    C --> D[Costly RSA Operations]
    C --> E[Fast AES Operations]
    D --> F[CoProcessor Saturated]
    E --> F
    F --> G[All Callers Slow Down]
    G --> H[Noisy Neighbour Effect]
```
