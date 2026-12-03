---
title: "2026-11-30 - HSM - Learning Point 106"
tags:
  - learning
  - hsm
created: 2026-11-30
---

# The HSM as a Constrained Resource: Session Limits, Mechanism Concurrency, and the Art of Not Starving the Vault

## English

An HSM is a finite machine with hard limits that do not appear in any cloud console. Every appliance has a maximum number of concurrent sessions, a maximum number of open objects, and a set of cryptographic mechanisms that may or may not be able to run in parallel. When you exceed these, the device does not slow down gracefully — it returns errors like CKR_SESSION_COUNT, CKR_DEVICE_MEMORY, or CKR_MECHANISM_INVALID. Understanding these limits is the difference between a system that degrades and one that falls over during a traffic spike.

Start with sessions. A mid-range appliance might allow a few hundred concurrent sessions across all clients. If your service opens a new session per request and never closes it, you will exhaust that budget under load and every subsequent C_OpenSession will fail. The standard remedy is a bounded pool: a fixed number of long-lived sessions, checked out per operation, returned promptly, and monitored. The pool size should be tuned to the device's documented limit with headroom for administrative sessions and for other applications sharing the partition.

Mechanisms have their own concurrency story. Some HSMs have dedicated cryptographic processors that can run several operations in parallel; others serialise everything through one engine. Symmetric operations (AES-GCM) are usually fast and highly parallel; asymmetric operations (RSA-2048 signing, ECDSA) are slower and often the bottleneck. If your workload is dominated by RSA signing, adding more client threads will not help once the device's signing engines are saturated — you will just queue inside the HSM. The right move is to measure the device's throughput per mechanism, then size your application's concurrency to match rather than exceed it.

Object limits are the quiet one. Each key, certificate, and data object consumes a slot, and partitions have a maximum. A service that generates ephemeral keys per request and never destroys them will slowly fill the partition until C_CreateObject starts failing. The fix is to call C_DestroyObject when a key is no longer needed, or to use a session object (which is destroyed automatically when the session closes) for genuinely ephemeral keys. Session objects are a useful tool: they live only as long as the session, so they cost nothing in persistent storage, but they also disappear on reconnect, which you must plan for.

Finally, remember that the HSM is shared. Even in a dedicated appliance, the management plane, audit logging, and backup operations consume device resources. A backup running at the same time as a traffic peak can starve the crypto plane. Good operators schedule maintenance windows, keep administrative sessions short, and alert on session-count and object-count metrics before they hit the ceiling. The vault is a constrained resource, and treating it like an infinite one is how outages happen.

## 中文

HSM 係一部有限嘅機器，有啲硬性上限係喺任何雲端主控臺都睇唔到嘅。每一部裝置都有並行 session 上限、開啟物件上限，同一組加密機制（mechanisms），而呢啲機制未必可以並行執行。你一超出呢啲上限，部機唔會好優雅咁慢落嚟——佢會回錯誤，例如 CKR_SESSION_COUNT、CKR_DEVICE_MEMORY 或者 CKR_MECHANISM_INVALID。明唔明白呢啲上限，就係「系統會降級」同「系統喺流量高峰時冧低」之間嘅分別。

先講 session。一部中階裝置可能容許所有客戶端加埋幾百個並行 session。如果你個服務每個請求都開一個新 session 又唔閂，喺負載之下就會耗盡個額度，之後每一次 C_OpenSession 都會失敗。標準補救方法係用有界嘅 session 池：固定數量嘅長壽 session，每次操作借出、即刻還返、並且持續監察。池嘅大小應該按部機檔案寫嘅上限去調，並且留返 headroom 畀管理 session 同埋其他共用同一個 partition 嘅應用。

機制有佢自己嘅並行故事。有啲 HSM 有專用嘅加密處理器，可以並行跑幾個操作；有啲就將所有嘢經單一引擎序列化。對稱操作（AES-GCM）通常快而且高度並行；非對稱操作（RSA-2048 簽名、ECDSA）就慢啲，通常係瓶頸。如果你嘅工作負載以 RSA 簽名為主，一旦部機嘅簽名引擎飽和，加幾多客戶端執行緒都冇用——你只會喺 HSM 內部排隊。正確做法係量度部機每種機制嘅吞吐量，然後將應用嘅並行度調到啱啱好配合，而唔係超出佢。

物件上限係最靜嗰個。每一條 key、每一張憑證、每一個資料物件都佔一個位，而 partition 有上限。一個服務如果每個請求都生成臨時 key 又唔銷毀，就會慢慢填滿個 partition，直到 C_CreateObject 開始失敗。解決方法係喺 key 唔再需要時叫 C_DestroyObject，或者對真正臨時嘅 key 用 session 物件（session 一閂就自動銷毀）。Session 物件係好用嘅工具：佢只喺 session 壽命記憶體在，所以唔佔持久儲存，但佢亦會喺重連時消失，呢點你要預先計劃好。

最後，記住 HSM 係共用嘅。就算係專用裝置，管理平面、審計日誌同備份操作都會消耗部機資源。喺流量高峰同時跑備份，可以餓死加密平面。好嘅操作員會安排維護時段、保持管理 session 簡短，並且喺 session 數同物件數撞到天花板之前就發出警報。個夾萬係一個受約束嘅資源，當佢係無限咁用，就係事故嘅開始。

## Key Takeaway

The HSM has hard limits on sessions, objects, and mechanism concurrency, so bounded pools, timely cleanup, and measured throughput — not unbounded concurrency — keep it healthy.

## Related Concepts
- Session pooling and backpressure
- Throughput benchmarking per mechanism

## Diagram
```mermaid
flowchart TD
    A[Client Requests] --> B[Session Pool]
    B --> C{Session Available}
    C -->|no| D[CKR_SESSION_COUNT Error]
    C -->|yes| E[Checkout Long Lived Session]
    E --> F[Run Mechanism Operation]
    F --> G{Mechanism Saturated}
    G -->|yes| H[Queue Inside HSM]
    G -->|no| I[Return Session To Pool]
    H --> I
```
