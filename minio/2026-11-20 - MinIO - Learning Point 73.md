---
title: "2026-11-20 - MinIO - Learning Point 73"
tags:
  - learning
  - minio
created: 2026-11-20
---

# The mc Command Family: Aliases, Mirrors, and the Mental Model of a Remote

## English

The MinIO Client, mc, looks superficially like a Unix shell — ls, cp, rm, cat — and that resemblance is deliberate, because it lets you reason about object storage using habits you already have. But the crucial concept that makes mc different from a plain shell is the alias: a named pointer to an S3-compatible endpoint, together with credentials, stored in mc's own configuration. When you run mc alias set myminio https://minio.example.com ACCESSKEY SECRETKEY, you are registering a remote. After that, myminio/bucket/key is a fully qualified address you can use anywhere. This is the same idea as an SSH host entry in ~/.ssh/config: you give a long, awkward thing a short name once, and then use the short name forever.

The alias model has a subtle consequence that trips people up: mc commands operate on paths that may span two different remotes. mc mirror sourcealias/bucket destalias/bucket copies objects between two entirely separate clusters, and it does so by reading from one and writing to the other — it is not a server-side operation unless you use a server-side copy within a single cluster. That distinction matters enormously for cost and speed. Copying a terabyte within one cluster can be done server-side, where the data never crosses the network to your laptop; copying it between two clusters means the bytes really do travel. Knowing which commands are client-driven and which are server-driven is the difference between a five-minute job and a five-hour one.

Another thing to internalise is that mc is a thin, opinionated wrapper over the S3 API, not a magic layer. mc ls is a ListObjects call; mc cp of a large file becomes a multipart upload; mc stat is a HEAD request. This is why understanding the underlying API pays off: when mc behaves oddly, you can reason about what request it must have sent. A good example is listing: object stores return keys in lexicographic order, not in the order you created them, so mc ls will not show you 'the newest file first' unless you sort explicitly. Similarly, mc rm on a versioned bucket deletes a specific version or creates a delete marker depending on flags, and getting that wrong is how people accidentally 'undelete' data or fail to actually free space.

mc also has an admin side — the mc admin subcommands — which talk to MinIO's administrative API rather than the S3 API. This is where you inspect cluster state, manage users and policies, trigger healing, and read configuration. The mental split is worth keeping crisp: mc (without admin) is a client of the data plane, and mc admin is a client of the control plane. A user with an S3 access key can do the former but not the latter unless their policy grants admin actions. Mixing these up in automation is a common source of 'permission denied' surprises, because the credentials that happily list buckets may be completely unable to run mc admin info.

Practically, treat your mc alias configuration as a developer-environment artifact. It lives in a config directory, it contains credentials, and it is easy to accidentally commit or share. Use dedicated, least-privilege keys per purpose (one for CI, one for your laptop, one for a backup job), and prefer environment variables or short-lived credentials where your tooling supports them. The alias is convenient precisely because it hides the endpoint and the secret behind a short name — which is also exactly why a leaked alias file is dangerous.

## 中文

MinIO Client（mc）表面上很像 Unix shell —— ls、cp、rm、cat —— 這種相似是刻意的，讓你用已有的習慣去推理物件儲存。但讓 mc 不同於普通 shell 的關鍵概念是 alias（別名）：一個指向 S3 相容端點的具名指標，連同憑證一起存在 mc 自己的設定裡。當你執行 mc alias set myminio https://minio.example.com ACCESSKEY SECRETKEY，你是在註冊一個遠端。之後 myminio/bucket/key 就是一個完整位址，到處都能用。這跟 ~/.ssh/config 裡的主機條目是同一個點子：把又長又難記的東西取個短名一次，之後永遠用短名。

alias 模型有個容易讓人踩雷的微妙後果：mc 指令操作的路徑可能橫跨兩個不同的遠端。mc mirror sourcealias/bucket destalias/bucket 會在兩個完全獨立的叢集之間複製物件，做法是從一邊讀、往另一邊寫 —— 除非你在同一個叢集內使用伺服器端複製，否則它不是伺服器端操作。這個差別對成本與速度影響巨大。在同一個叢集內複製 1TB 可以走伺服器端，資料根本不會經過你的筆電；在兩個叢集之間複製，位元組就真的在網路上跑。搞清楚哪些指令是客戶端驅動、哪些是伺服器驅動，就是五分鐘工作和五小時工作的差別。

另一個要內化的事實是：mc 只是 S3 API 之上的一層薄而有主見的包裝，不是魔法。mc ls 就是 ListObjects 呼叫；mc cp 一個大檔就變成 multipart upload；mc stat 就是 HEAD 請求。這正是為什麼懂底層 API 有回報：當 mc 行為怪異時，你可以推理它到底送了什麼請求。好例子是列舉：物件儲存回傳的鍵是字典序，不是你建立的順序，所以 mc ls 不會「最新的排最前」，除非你明確排序。同樣地，在啟用版本的 bucket 上執行 mc rm，會依旗標刪除某個特定版本或產生刪除標記，搞錯就是人們不小心「復活」資料、或以為刪了卻沒真正釋放空間的原因。

mc 還有 admin 的一面 —— mc admin 這組子指令 —— 它們談的是 MinIO 的管理 API，而不是 S3 API。你在這裡檢視叢集狀態、管理使用者與策略、觸發修復、讀寫設定。這個切分值得保持清晰：不帶 admin 的 mc 是資料面的客戶端，mc admin 是控制面的客戶端。持有 S3 access key 的使用者能做前者，但除非其策略授予 admin 動作，否則做不了後者。在自動化裡把兩者混為一談，正是「permission denied」驚嚇的常見來源 —— 能順利列出 bucket 的憑證，可能完全無法執行 mc admin info。

實務上，把 mc 的 alias 設定當成開發環境產物來看待。它住在一個設定目錄裡、含有憑證、很容易被誤提交或誤分享。為每個用途使用專屬、最小許可權的金鑰（一個給 CI、一個給筆電、一個給備份工作），並在工具支援時優先用環境變數或短期憑證。alias 之所以方便，正是因為它把端點和秘密藏在短名後面 —— 而這也正是一份外洩的 alias 檔之所以危險的原因。

## Key Takeaway

mc is a thin client over two distinct APIs — the S3 data plane and the MinIO admin control plane — and the alias is a credential-bearing shortcut that must be treated as a secret.

## Related Concepts
- S3 ListObjects semantics
- Least-privilege access keys

## Diagram
```mermaid
flowchart TD
    A[mc alias set] --> B[Alias Config]
    B --> C[Short Remote Name]
    C --> D[mc Commands]
    D --> E[Same Cluster Copy]
    D --> F[Cross Cluster Mirror]
    E --> G[Server Side Fast]
    F --> H[Client Side Bytes Travel]
```
