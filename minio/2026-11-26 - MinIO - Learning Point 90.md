---
title: "2026-11-26 - MinIO - Learning Point 90"
tags:
  - learning
  - minio
created: 2026-11-26
---

# The MinIO Admin API: What the Console and mc admin Actually Talk To

## English

When you run `mc admin info` or click around the MinIO Console, something has to answer those questions. That something is the MinIO Admin API, a separate HTTP surface that lives alongside the S3 API on the same server process but speaks a different protocol and is gated by a different authorization model. The S3 API is for data: PUT, GET, LIST, DELETE on buckets and objects. The Admin API is for the cluster itself: listing drives and their health (`mc admin info`), triggering a heal (`mc admin heal`), reading and setting the config (`mc admin config get/set`), restarting the service (`mc admin service restart`), decommissioning nodes, and fetching the aggregated metrics that feed dashboards. Understanding that these are two distinct APIs, not one, clears up a lot of confusion about what is possible from where.

The Admin API is not part of the S3 specification. AWS has no equivalent public endpoint for it, so anything you build against MinIO's Admin API is MinIO-specific and will not port to real S3. That is a deliberate trade: MinIO needs a way to expose cluster operations that S3 simply does not model. The endpoints are versioned under a path prefix and authenticated with the same SigV4 signature machinery as S3 requests, but the credentials must belong to an identity with administrative privileges. A normal user with a read-only bucket policy cannot call the Admin API at all; the request is rejected before it reaches any handler logic.

The practical consequence is that `mc` is really two clients in a trench coat. When you run `mc cp` or `mc ls`, it is speaking S3. When you run `mc admin heal` or `mc admin config get`, it is speaking the Admin API. The Console is the same: it is a browser application that holds your credentials and makes both kinds of calls on your behalf. This is why the Console can show you drive-level health and pool topology that no S3 SDK could ever reveal, and why a plain S3 SDK like boto3 or the AWS SDK for Go cannot manage a MinIO cluster no matter how you configure it.

Because the Admin API is privileged and powerful, it deserves the same care as root credentials. A leaked admin key is not just read access to your data; it is the ability to change config, remove pools, and potentially disrupt the cluster. In practice you want to keep admin credentials out of application code entirely, use service accounts or STS credentials for data-plane access, and treat the Admin API as an operator-only surface reachable only from your management network. If you are automating cluster operations, wrap the Admin API calls in a small internal tool rather than handing admin keys to every service that needs to check a health metric.

One more useful mental model: the Admin API is what makes MinIO observable and operable without SSH. Everything you would otherwise do by logging into a box and poking at files is exposed as an authenticated HTTP call. That is why `mc admin` exists as a distinct subcommand family, why the Console has a separate 'Administration' section, and why the health and metrics endpoints you read about elsewhere live under this umbrella. Once you see the two-API split, the whole toolchain stops feeling arbitrary.

## 中文

當你執行 `mc admin info` 或者在 MinIO Console 上點來點去的時候，總得有個東西去回答這些問題。那個東西就是 MinIO Admin API，它是一個獨立的 HTTP 介面，跟 S3 API 跑在同一個伺服器進程上，但講的是另一套協定，也受另一套授權模型管制。S3 API 是處理資料的：對 bucket 和 object 做 PUT、GET、LIST、DELETE。Admin API 則是處理叢集本身的：列出硬碟同埋佢哋嘅健康狀態（`mc admin info`）、觸發 heal（`mc admin heal`）、讀取同設定設定值（`mc admin config get/set`）、重啟服務（`mc admin service restart`）、decommission 節點，以及抓取餵給儀表板的彙總 metrics。搞清楚呢兩個係唔同嘅 API 而唔係同一個，好多關於「邊個介面可以做啲乜」嘅混亂就會即刻消失。

Admin API 唔屬於 S3 規範。AWS 冇一個對應嘅公開端點，所以任何你基於 MinIO Admin API 建立嘅嘢都係 MinIO 專屬，唔會直接移植到真正的 S3。呢個係刻意嘅取捨：MinIO 需要一個方法去暴露 S3 根本冇建模嘅叢集操作。端點有版本號，掛喺一個路徑前綴之下，認證用嘅係同 S3 請求一樣嘅 SigV4 簽名機制，但憑證必須屬於一個有管理權限的身分。一個只有唯讀 bucket 策略的普通使用者根本叫唔到 Admin API；請求喺未接觸到任何處理邏輯之前就已經被拒絕。

實際後果係，`mc` 其實係兩個客戶端著住同一件大褸。當你跑 `mc cp` 或者 `mc ls`，佢講緊 S3。當你跑 `mc admin heal` 或者 `mc admin config get`，佢講緊 Admin API。Console 都一樣：佢係一個瀏覽器應用，揸住你嘅憑證，代你發出兩種呼叫。呢個就解釋咗為何 Console 可以顯示硬碟層級嘅健康狀態同 pool 拓撲，而任何 S3 SDK 都永遠揭露唔到；亦解釋咗為何 boto3 或者 AWS SDK for Go 呢類純 S3 SDK，無論你點設定都管理唔到 MinIO 叢集。

因為 Admin API 權限高又強大，佢值得同 root 憑證同等嘅小心處理。洩漏一把 admin key 唔止係讀到你嘅資料，而係可以改設定、移除 pool，甚至搞亂成個叢集。實務上你應該完全唔好將 admin 憑證放入應用程式碼，資料層存取用 service account 或者 STS 臨時憑證，並且將 Admin API 當成只限維運人員、只喺管理網絡先reachable嘅介面。如果你要自動化叢集操作，寫個細細嘅內部工具包住啲 Admin API 呼叫，好過將 admin key 派俾每個需要睇健康指標嘅服務。

再一個有用嘅心智模型：Admin API 就係令 MinIO 唔使 SSH 都做到可觀測同可維運嘅原因。所有你本來要登入部機、戳下檔案先做到嘅嘢，都變成一個已認證嘅 HTTP 呼叫。呢個就係為何 `mc admin` 會存在成一個獨立嘅子命令家族，為何 Console 有個獨立嘅「Administration」區塊，以及為何你喺其他地方讀到嘅健康同 metrics 端點都歸喺呢把傘之下。一旦你睇到呢個雙 API 嘅分界，成套工具鏈就唔會再覺得係任意拼湊出嚟。

## Key Takeaway

MinIO exposes two separate APIs on the same server: S3 for data and a privileged Admin API for cluster operations, and knowing which tool speaks which explains most of what the Console and mc admin can and cannot do.

## Related Concepts
- The MinIO Console and the Browser UI
- The mc admin Toolchain

## Diagram
```mermaid
flowchart TD
    Client[mc and Console] --> Split{Which surface}
    Split --> S3[S3 API data operations]
    Split --> Admin[Admin API cluster operations]
    S3 --> AuthS3[SigV4 auth normal user]
    Admin --> AuthAdmin[SigV4 auth admin identity]
    AuthS3 --> Data[Buckets and Objects]
    AuthAdmin --> Cluster[Pools Drives Heal Config Metrics]
    AuthAdmin --> Reject[Reject non admin]
```
