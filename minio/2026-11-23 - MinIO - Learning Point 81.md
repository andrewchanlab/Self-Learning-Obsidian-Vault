---
title: "2026-11-23 - MinIO - Learning Point 81"
tags:
  - learning
  - minio
created: 2026-11-23
---

# Object Lock Retention vs. Bucket Versioning: The Two Switches That Must Both Be On

## English

Object Lock is often described as 'WORM storage', but the mechanism only works because of a second, quieter feature: bucket versioning. When you create a bucket with object lock enabled, MinIO also turns on versioning for that bucket, and it cannot be turned off again. This is not a convenience — it is a structural requirement. A retention rule or legal hold attaches to a specific object version, not to the key. If versioning were off, a PUT to the same key would overwrite the bytes and the lock would have nothing to protect. With versioning on, every PUT creates a new version with its own version ID, and the old version keeps its lock until the retention date passes.

The practical consequence is that 'deleting' a locked object does not free space. A DELETE without a version ID simply adds a delete marker, which hides the object from normal GET and LIST but leaves the underlying version — and its bytes — exactly where they are. Only a DELETE that names the specific version ID can remove it, and that request will be rejected with an access-denied error if the version is still under retention or a legal hold. This is the whole point of WORM: a compromised application, or a compromised administrator, cannot shorten the clock.

Retention comes in two modes. Governance mode can be bypassed by a principal holding the special s3:BypassGovernanceRetention permission — useful for a break-glass admin role, dangerous if that permission is granted casually. Compliance mode cannot be bypassed by anyone, including the root account, until the retention date arrives. The difference is not cosmetic: choosing compliance mode means you have genuinely given up the ability to delete that data early, and you should treat it as an irreversible decision made at write time.

Legal holds are a separate mechanism from retention. A retention date expires on its own; a legal hold (ON or OFF) has no date and stays until someone explicitly clears it. In practice, retention handles routine compliance windows ('keep audit logs for seven years') while legal holds handle investigations ('freeze everything related to this case until counsel says otherwise'). Both are per-version, both are checked on every DELETE, and both show up in the object's metadata when you HEAD it.

A common operational trap: teams enable object lock on a bucket, run a test workload, and then discover they cannot clean up their own test objects because the retention period has not expired. The fix is to plan test buckets with a short retention (minutes or hours) and to use governance mode during development, reserving compliance mode for production buckets whose retention policy has been reviewed. Also note that object lock must be enabled at bucket creation — you cannot retroactively lock an existing bucket — so the decision has to be made before the first PUT.

## 中文

Object Lock 經常被描述為「WORM 儲存」，但這個機制之所以成立，其實要靠第二個較低調的功能：bucket 版本控制（versioning）。當你建立一個啟用了 object lock 的 bucket 時，MinIO 同時會為該 bucket 開啟版本控制，而且之後不能再關掉。這不是方便與否的問題，而是結構上的必要條件。保留規則（retention rule）或法律保留（legal hold）是綁定在某一個特定物件版本上，而不是綁定在 key 上。如果版本控制關掉，對同一個 key 的 PUT 就會覆寫位元組，鎖就沒有東西可保護。版本控制開啟後，每次 PUT 都會產生一個帶有自己 version ID 的新版本，舊版本則繼續持有它的鎖，直到保留期限屆滿。

實際後果是：「刪除」一個被鎖定的物件並不會釋放空間。不帶 version ID 的 DELETE 只會加一個刪除標記（delete marker），令物件從正常的 GET 和 LIST 中消失，但底層版本——以及它的位元組——原封不動。只有明確指名 version ID 的 DELETE 才能移除它，而如果該版本仍在保留期或法律保留之下，這個請求會被拒絕，回傳 access-denied 錯誤。這正是 WORM 的全部意義：被入侵的應用程式，或被入侵的管理員，都無法縮短這個時鐘。

保留模式有兩種。Governance 模式可以被持有特殊權限 s3:BypassGovernanceRetention 的主體繞過——對緊急管理角色很有用，但若隨便授予這個權限就很危險。Compliance 模式則任何人都不能繞過，包括 root 帳戶，直到保留日期到來為止。兩者差別不是裝飾性的：選擇 compliance 模式，等於你真的放棄了提早刪除該資料的能力，應該把它視為在寫入時作出的不可逆決定。

法律保留與保留期是兩套不同機制。保留期會自己到期；法律保留（ON 或 OFF）沒有日期，會一直存在，直到有人明確清除它。實務上，保留期處理例行合規窗口（例如「審計日誌保留七年」），法律保留處理調查（例如「與本案相關的一切先凍結，直到法務說可以為止」）。兩者都是按版本計算，兩者都會在每次 DELETE 時被檢查，兩者都會在對物件做 HEAD 時出現在 metadata 裡。

一個常見的營運陷阱：團隊在 bucket 上啟用了 object lock，跑了測試工作負載，然後發現無法清理自己的測試物件，因為保留期還沒過。解法是：測試 bucket 規劃短保留期（幾分鐘或幾小時），開發期間使用 governance 模式，把 compliance 模式留給保留策略已經過審查的生產 bucket。另外要注意，object lock 必須在建立 bucket 時啟用——你無法事後鎖定一個既有的 bucket——所以這個決定必須在第一次 PUT 之前作出。

## Key Takeaway

Object Lock only works because versioning is force-enabled on the bucket, so 'deleting' a locked object adds a delete marker and leaves the bytes and the lock untouched.

## Related Concepts
- Bucket versioning
- Legal hold vs. retention period

## Diagram
```mermaid
flowchart TD
    A[Create bucket with object lock enabled] --> B[Versioning turns on and stays on]
    B --> C[Each PUT creates a new version with version ID]
    C --> D[Retention or legal hold attaches to a specific version]
    D --> E[DELETE without version ID adds a delete marker]
    E --> F[Old version and its bytes remain locked]
    D --> G[DELETE with version ID]
    G --> H[Rejected while retention or legal hold applies]
```
