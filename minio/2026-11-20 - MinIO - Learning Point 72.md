---
title: "2026-11-20 - MinIO - Learning Point 72"
tags:
  - learning
  - minio
created: 2026-11-20
---

# The MinIO Configuration File: How a Single YAML Document Defines a Cluster

## English

A MinIO server can be started with nothing more than a binary and a list of directories, but in any real deployment the behaviour of the cluster is shaped by a configuration file — historically the server read a file conventionally named config.json, and modern MinIO releases have moved to a YAML-based configuration that you manage through the mc admin config family of commands rather than by hand-editing files on disk. The important mental model is that this configuration is not a pile of command-line flags; it is a structured document with sections, and each section controls one subsystem: the object storage backend, the notification targets, the audit and logging destinations, the identity providers, the encryption key management (KMS) settings, and so on. When you run mc admin config get, you are reading that document back out of the running server; when you run mc admin config set, you are writing a new value into it and the server applies it, often without a restart.

The reason this matters is that configuration in MinIO is dynamic and centralised. In a distributed cluster, you do not edit a file on each of the many drives and hope they agree — you set a value once through the admin API and the change propagates. This is the same pattern as a database's system catalogue: the server owns the truth, and clients read it. A concrete example: if you want object notifications to go to a Kafka topic, you define a Kafka target with its broker addresses and credentials, then attach a bucket notification rule that references that target by name. The target definition lives in the config; the rule lives on the bucket. Two separate places, two separate lifetimes, and confusing them is a classic source of 'why is nothing arriving?' debugging sessions.

Configuration also has a security dimension that is easy to underestimate. The config document can contain credentials for external systems — SMTP passwords for email notifications, KMS endpoints, identity provider secrets. MinIO treats these as sensitive and will not echo secrets back in plaintext when you read the config; you will typically see them redacted. That means the config file on disk, and any backup of it, is itself a secret-bearing artifact. If you are automating deployments, the safe pattern is to inject secrets at runtime from your orchestrator's secret store rather than baking them into a checked-in YAML file. A leaked config is a leaked set of downstream credentials, not just a description of your cluster.

Finally, understand the difference between configuration that is applied live and configuration that requires a restart or a rolling restart. Most target and policy settings can be changed while the server runs. But some settings — particularly those that affect how the server binds to the network, or the storage layout of a pool — are effectively deployment-time decisions. The practical habit is to treat the configuration as code: keep it in version control (with secrets externalised), review changes, and apply them through your automation rather than by typing mc admin config set on a production box at 2 a.m. The cluster's behaviour should be reproducible from the repository, not from the accumulated history of who typed what.

## 中文

一部 MinIO 伺服器可以只靠一個執行檔加一串目錄就啟動，但在任何真實部署裡，整個叢集的行為其實是由一份設定檔塑造的 —— 舊版本慣用名為 config.json 的檔案，而較新的 MinIO 已轉向以 YAML 為基礎的設定，並且建議你透過 mc admin config 這一組指令來管理，而不是親手在磁碟上改檔。最重要的心智模型是：這份設定不是一堆命令列旗標，而是一份有章節的結構化檔案，每個章節控制一個子系統：物件儲存後端、通知目標、稽核與日誌的去處、身分提供者、加密金鑰管理（KMS）設定等等。當你執行 mc admin config get，你其實是從執行中的伺服器把這份檔案讀回來；當你執行 mc admin config set，你是把新值寫進去，伺服器通常不必重啟就會套用。

這件事之所以重要，是因為 MinIO 的設定是動態且集中式的。在分散式叢集裡，你不會到幾十顆磁碟上逐一改檔、然後祈禱它們一致 —— 你透過 admin API 設定一次，變更就會傳播出去。這和資料庫的系統目錄是同一個模式：伺服器擁有真相，客戶端來讀。具體例子：如果你想讓物件通知送到某個 Kafka topic，你要先定義一個 Kafka 目標（含 broker 位址與憑證），然後在 bucket 上加一條通知規則，用名字去引用那個目標。目標定義住在設定裡，規則住在 bucket 上。兩個不同的地方、兩種不同的生命週期，把它們搞混正是「為什麼什麼都沒收到？」這類除錯的經典來源。

設定還有一個很容易被低估的安全面向。設定檔案可能含有外部系統的憑證 —— 寄信用 SMTP 密碼、KMS 端點、身分提供者金鑰。MinIO 會把它們視為敏感資料，你讀回設定時通常不會以明文回顯，而是遮蔽處理。這意味著磁碟上的設定檔、以及任何設定備份，本身就是一個夾帶秘密的產物。如果你在做自動化部署，安全的做法是從編排器的秘密儲存注入，而不是把秘密寫死在納入版控的 YAML 裡。一份外洩的設定，等於一整組下游憑證外洩，而不只是「別人知道了你的叢集長怎樣」。

最後，要分清楚哪些設定可以即時套用、哪些需要重啟或滾動重啟。多數目標與策略設定可以在伺服器執行中修改；但有些設定 —— 特別是影響伺服器如何繫結網路、或某個 pool 的儲存佈局 —— 本質上是部署期的決定。實務上的習慣是把設定當成程式碼：納入版控（秘密外部化）、變更要審核、透過自動化套用，而不是凌晨兩點在生產機上打 mc admin config set。叢集的行為應該能從儲存庫重現，而不是靠「誰在什麼時候打了什麼」的歷史累積。

## Key Takeaway

MinIO's configuration is a centralised, dynamically applied document read and written through mc admin config, and it should be treated as secret-bearing code under version control.

## Related Concepts
- mc admin config
- Bucket notification targets

## Diagram
```mermaid
flowchart TD
    A[MinIO Server] --> B[Config Document]
    B --> C[Storage Backend Section]
    B --> D[Notification Targets Section]
    B --> E[Audit and Logging Section]
    B --> F[Identity Providers Section]
    B --> G[Encryption KMS Section]
    D --> H[Kafka Target Definition]
    H --> I[Bucket Notification Rule]
```
