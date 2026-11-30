---
title: "2026-11-24 - MinIO - Learning Point 84"
tags:
  - learning
  - minio
created: 2026-11-24
---

# The Object Key Is Just a String: Why Prefixes Are Not Directories

## English

In a file system, a directory is a real thing: it occupies an inode, has its own permissions, and can be renamed or moved as a unit. In MinIO (and S3 generally), there is no such thing. A bucket is a flat namespace, and an object key like `logs/2024/05/17/app-01.gz` is a single opaque string. The slashes inside it are just characters — the same as the hyphens. Nothing in the storage layer knows or cares that `logs/` "exists". This has real consequences. There is no `mkdir` that creates an empty directory you can later list; if you upload an object with a trailing slash and zero bytes, some clients will show it as a folder, but it is really just an object whose key ends in `/`. There is no atomic rename of a folder, because there is no folder to rename — moving 10,000 objects under a prefix means issuing 10,000 copy-and-delete operations, each of which can fail independently.

The good news is that the flat namespace makes prefix listing extremely cheap. Because keys are stored in sorted order (MinIO keeps them in an internal ordered index, not a tree of directories), a `ListObjectsV2` call with `prefix=logs/2024/05/` and `delimiter=/` is a range scan over that sorted keyspace. The `delimiter` parameter is the trick: it tells the server to stop descending at the next occurrence of `/` and return the intermediate strings as `CommonPrefixes`. That is how every S3 tool simulates a directory tree — it is a client-side illusion built on top of a sorted string index, not a physical hierarchy. This is also why listing is fast at the start of a prefix and slower as you page deeper, and why a bucket with millions of keys under one prefix is still fine as long as your listing uses a narrow prefix.

A concrete example: suppose you store user uploads as `users/<uuid>/<filename>`. Listing `users/` with `delimiter=/` gives you one `CommonPrefix` per user — cheap. Listing `users/` with no delimiter gives you every file for every user — expensive and usually a mistake. If you instead stored them as `<uuid>-<filename>` (no slashes), you would lose the ability to ask "what files does this user have?" without scanning the entire bucket. The slash is not decoration; it is the only structure the listing API can exploit. Treat the key layout as a schema you design up front, because rewriting it later means copying every object.

There are also subtler traps. Keys are case-sensitive and byte-exact: `Logs/` and `logs/` are unrelated prefixes. Keys can contain almost any UTF-8 character, but some characters (control characters, certain Unicode normalisation forms) round-trip badly through different clients, so stick to ASCII, digits, hyphens, dots, and slashes. Empty prefixes like `a//b` are legal but confusing. And because the key is the primary identifier, renaming an object is a copy plus a delete — never an in-place edit. Design your key scheme as if it were a database primary key, because functionally, it is one.

## 中文

在檔案系統裡，目錄是一個真實存在的東西：它佔用 inode、有自己的許可權，可以整個改名或搬移。在 MinIO（以及廣義的 S3）裡，這種東西並不存在。Bucket 是一個平坦的名稱空間，而像 `logs/2024/05/17/app-01.gz` 這樣的 object key 只是一條不透明的字串。裡面的斜線就只是字元，跟連字號沒有分別。儲存層完全不知道、也不在乎 `logs/` 這個「目錄」「存在」。這帶來實際後果。沒有 `mkdir` 可以建立一個空目錄讓你之後列出；如果你上傳一個以斜線結尾、零位元組的 object，某些客戶端會把它顯示成資料夾，但它其實只是一個 key 以 `/` 結尾的 object。也沒有「整個資料夾原子性改名」這回事，因為根本沒有資料夾可改——搬移某個字首下的 10,000 個 object，就是發出 10,000 次複製加刪除，每一次都可以獨立失敗。

好訊息是，平坦名稱空間讓字首列舉非常便宜。因為 key 是以排序順序儲存的（MinIO 在內部維護一個有序索引，而不是目錄樹），一個帶 `prefix=logs/2024/05/` 和 `delimiter=/` 的 `ListObjectsV2` 呼叫，就是對這段有序 key 空間做範圍掃描。`delimiter` 引數就是關鍵：它叫伺服器在遇到下一個 `/` 時停止往下，並把中間那串字串當成 `CommonPrefixes` 回傳。每個 S3 工具就是用這招模擬目錄樹——那是建立在排序字串索引上的客戶端幻覺，不是實體階層。這也是為什麼列舉在字首開頭很快、越往後翻頁越慢，以及為什麼一個字首下有幾百萬個 key 的 bucket 只要你用狹窄的字首去列舉，依然沒問題。

具體例子：假設你把使用者上傳存成 `users/<uuid>/<filename>`。用 `delimiter=/` 列舉 `users/`，你會得到每個使用者一個 `CommonPrefix`——便宜。不用 delimiter 列舉 `users/`，你會得到每個使用者的每個檔案——昂貴，而且通常是錯誤。如果你改存成 `<uuid>-<filename>`（沒有斜線），你就失去了「這個使用者有哪些檔案？」這個問題的能力，除非掃描整個 bucket。斜線不是裝飾；它是列舉 API 唯一能利用的結構。把 key 佈局當成你一開始就要設計好的 schema，因為日後重寫它意味著要複製每一個 object。

還有更細的陷阱。Key 區分大小寫而且逐位元組精確：`Logs/` 和 `logs/` 是毫不相干的字首。Key 幾乎可以包含任何 UTF-8 字元，但某些字元（控制字元、某些 Unicode 正規化形式）在不同客戶端之間往返會壞掉，所以乖乖用 ASCII、數字、連字號、點和斜線。像 `a//b` 這種空字首合法但令人困惑。而且因為 key 就是主要識別碼，重新命名 object 就是複製加刪除——永遠不是就地編輯。把你的 key 方案當成資料庫主鍵來設計，因為功能上，它就是主鍵。

## Key Takeaway

Object keys are flat, sorted strings; slashes are just characters that the listing API exploits as a delimiter, so your key layout is a schema you must design up front.

## Related Concepts
- Listing and pagination semantics
- Bucket as a top-level namespace

## Diagram
```mermaid
flowchart TD
    A[Client sends ListObjectsV2] --> B[Prefix logs 2024 05]
    B --> C[Server scans sorted key index]
    C --> D[Range scan over flat keyspace]
    D --> E[Delimiter slash stops descent]
    E --> F[Return CommonPrefixes]
    F --> G[Client renders fake folders]
    G --> H[No real directories exist]
```
