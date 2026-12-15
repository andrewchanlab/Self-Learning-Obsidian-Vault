---
title: "2026-12-15 - MinIO - Learning Point 147"
tags:
  - learning
  - minio
created: 2026-12-15
---

# The Bucket as a Namespace for Access: Prefix-Level Policies and the Limits of the String Key

## English

Because an object key is just a string, any notion of hierarchy is a convention, and MinIO's policy engine treats those conventions as string prefixes. A bucket policy or IAM policy statement can match a resource like `arn:aws:s3:::logs/2024/*` and thereby grant access to everything whose key begins with `logs/2024/`. This is genuinely useful — you can give an analytics team read access to one prefix and a service account write access to another without splitting into many buckets — but it is prefix matching, not path matching. The pattern `logs/2024/*` also matches a key literally named `logs/2024/`, because the trailing `*` matches the empty string. It does *not* match `logs/2024-archive/foo`: the literal `logs/2024/` portion has to match exactly, and only what follows the final `/` is covered by the wildcard.

The practical consequence is that your naming scheme becomes a security boundary, and a sloppy one is a leak. If two tenants share a bucket and their keys are `tenant-a/report.csv` and `tenant-a-backup/report.csv`, a policy written as `arn:aws:s3:::shared/tenant-a/*` is safe, but a policy written as `arn:aws:s3:::shared/tenant-a*` is not — it silently grants access to the backup prefix as well. The same trap appears with date-based layouts: `2024/*` will not match `2024-01-01/` if you use dashes instead of slashes. Always terminate a prefix with a `/` in the pattern, and never rely on a wildcard to stand in for a directory separator.

There is a second asymmetry worth internalising: policy evaluation happens against the request's key string before any storage work begins, which means a policy that grants or denies on a prefix is cheap and deterministic. But listing is different. A `ListObjectsV2` call with a `prefix` parameter and a `delimiter` is a request the policy must also allow, and the `s3:ListBucket` permission is checked against the bucket ARN, not the object ARN. Teams frequently grant object-level access and then wonder why a client cannot enumerate anything. Conversely, a client with `s3:ListBucket` on the whole bucket can discover key names across every prefix, even ones it cannot read — metadata leakage that surprises people.

Finally, remember that prefix policies do not compose the way filesystem ACLs do. There is no inheritance down a tree, no group ownership of a directory, and no traversal check on intermediate components. Each request is evaluated as a single string against a set of patterns, with an explicit deny winning over any allow. If you need real multi-tenant isolation with per-tenant quotas, lifecycle rules, and independent retention, the bucket — not the prefix — is the unit that gives you those levers. Prefix policies are a scalpel for fine-grained sharing inside one bucket, not a substitute for designing the namespace.

## 中文

由於物件鍵（object key）只是一串字元，任何「階層」都只是慣例；而 MinIO 的策略引擎把這些慣例當作字串字首來處理。bucket 策略或 IAM 策略中的 statement 可以匹配像 `arn:aws:s3:::logs/2024/*` 這樣的資源，從而授予對所有以 `logs/2024/` 開頭的鍵的存取權。這確實很有用——你可以讓分析團隊讀取某個字首、讓服務帳戶寫入另一個字首，而不必拆成許多 bucket——但這是字首匹配，不是路徑匹配。模式 `logs/2024/*` 也會匹配一個字面上就叫 `logs/2024/` 的鍵，因為結尾的 `*` 可以匹配空字串。它*不會*匹配 `logs/2024-archive/foo`：字面上的 `logs/2024/` 必須完全對上，只有最後那個 `/` 之後的內容才由萬用字元涵蓋。

實際後果是：你的命名方案本身就成了安全邊界，而草率的命名方案就是漏洞。假設兩個租戶共用一個 bucket，鍵分別是 `tenant-a/report.csv` 和 `tenant-a-backup/report.csv`：寫成 `arn:aws:s3:::shared/tenant-a/*` 的策略是安全的，但寫成 `arn:aws:s3:::shared/tenant-a*` 的策略則不然——它會默默把備份字首也一併授權出去。同樣的陷阱也出現在按日期分層的佈局中：若你用連字號而非斜線，`2024/*` 就不會匹配 `2024-01-01/`。請務必在模式的字首結尾加上 `/`，並且永遠不要用萬用字元代替目錄分隔符。

第二個值得內化的不對稱性：策略評估發生在請求的鍵字串上、在任何儲存工作開始之前，所以按字首授權或拒絕是廉價且確定的。但列出（listing）不同。帶有 `prefix` 與 `delimiter` 引數的 `ListObjectsV2` 呼叫本身也是需要被允許的請求，而 `s3:ListBucket` 許可權是針對 bucket ARN 檢查，而非物件 ARN。團隊經常授予物件層級存取權，然後困惑於使用者端為何無法列舉任何東西。反過來，對整個 bucket 擁有 `s3:ListBucket` 的使用者端，即使讀不到某些字首，也能發現那些字首下的鍵名——這種中繼資料洩漏常令人意外。

最後要記住，字首策略不會像檔案系統 ACL 那樣組合。它沒有沿樹狀結構的繼承、沒有目錄的群組擁有權，也不對中間路徑元件做穿越檢查。每個請求都只是拿單一字串去對一組模式求值，且明確拒絕（explicit deny）永遠勝過任何允許。如果你需要真正的多租戶隔離，外加每租戶的配額、生命週期規則與獨立保留期，那麼 bucket——而非字首——才是提供這些槓桿的單位。字首策略是在單一 bucket 內做細粒度分享的手術刀，而不是設計名稱空間的替代品。

## Key Takeaway

Prefix policies turn your key naming convention into a security boundary, so always terminate prefixes with a slash and remember that listing is a bucket-level permission.

## Related Concepts
- Bucket Policies vs. IAM Policies
- The Object Key Is Just a String

## Diagram
```mermaid
flowchart TD
    A[Request Key String] --> B[Policy Engine Evaluates ARN Pattern]
    B --> C[Prefix Match Any Characters Including Slashes]
    C --> D[Safe Pattern Terminated With Slash]
    C --> E[Unsafe Pattern Loose Wildcard]
    D --> F[Access Scoped To Intended Prefix]
    E --> G[Access Leaks To Sibling Prefix]
    B --> H[List Request Must Also Be Allowed]
```
