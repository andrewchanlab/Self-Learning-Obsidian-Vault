---
title: "2026-12-13 - MinIO - Learning Point 143"
tags:
  - learning
  - minio
created: 2026-12-13
---

# The Bucket as a Unit of Naming: Why the Name Is a DNS Label and What That Constrains Forever

## English

A bucket name is not just a label you pick for convenience; in the S3 model it is designed to be usable as a DNS hostname component, and MinIO enforces the same rules. Names must be between 3 and 63 characters, contain only lowercase letters, digits, and hyphens, start and end with a letter or digit, and must not look like an IP address. That last rule exists because a bucket name can appear in a virtual-hosted-style URL like `https://my-bucket.example.com/key`, and a name that parses as an IP address would confuse the resolver.

The practical consequence is that the naming decision is a long-lived one. Renaming a bucket is not an operation object stores offer — the closest equivalent is creating a new bucket and copying every object, which for a large namespace can take hours and double your storage temporarily. Because the name is baked into every URL, every policy ARN, every replication rule, and every line of application code, a poorly chosen name becomes a permanent tax. Teams that start with a bucket called `test` or `data` usually end up with three buckets called `data-new`, `data-v2`, and `data-final-final`.

A good naming scheme encodes the things you will want to filter on later: the environment, the owning team or service, the data classification, and the purpose. Something like `prod-billing-invoices-archive` tells an operator at 3 a.m. what they are looking at, and it sorts predictably in a bucket listing. Avoid encoding mutable facts — a date, a version number, a customer count — in the name, because those change while the name cannot.

There is also a subtle interaction with TLS and virtual-hosted-style addressing. If you serve buckets under your own domain, every bucket name becomes a subdomain, and wildcard certificates only cover one label deep. A bucket named `logs.raw.prod` (which is illegal anyway, since dots in bucket names are discouraged and often rejected for TLS reasons) would break a `*.example.com` certificate. Keep names flat, hyphenated, and free of dots unless you have a specific reason.

Finally, treat bucket creation as a reviewable change. A bucket name is cheap to create and expensive to change; putting it behind a pull request with a naming convention check is far cheaper than a migration six months later. The rule of thumb: name the bucket for the human who will debug it, not for the script that creates it.

## 中文

bucket 名稱不只是你為了方便而取的標籤；在 S3 模型裡，它的設計目標是能作為 DNS 主機名的一部分使用，而 MinIO 也強制同樣的規則。名稱必須介於 3 到 63 個字元，只能包含小寫字母、數字和連字號，以字母或數字開頭和結尾，而且不能看起來像一個 IP 位址。最後那條規則之所以存在，是因為 bucket 名稱可能出現在像 `https://my-bucket.example.com/key` 這樣的虛擬主機式 URL 中，而一個會被解析成 IP 位址的名稱會讓解析器困惑。

實際的後果是，命名決定是一個長壽的決定。重新命名 bucket 不是對象存儲提供的操作——最接近的等價物是建立一個新 bucket 並複製每一個對象，對於大型命名空間這可能耗費數小時，並暫時讓你的儲存翻倍。因為名稱被烙進每一個 URL、每一條策略 ARN、每一條複製規則、以及應用程式的每一行程式碼，一個選得不好的名稱會變成永久的稅。從一個叫 `test` 或 `data` 的 bucket 開始的團隊，通常最後會有三個分別叫 `data-new`、`data-v2` 和 `data-final-final` 的 bucket。

好的命名方案會編碼你日後想要用來篩選的東西：環境、所屬團隊或服務、資料分級，以及用途。像 `prod-billing-invoices-archive` 這樣的名稱能在凌晨三點告訴操作者他們在看什麼，而且在 bucket 列表中排序可預測。避免把可變的事實——日期、版本號、客戶數量——編碼進名稱裡，因為那些會變，而名稱不會。

還有一個與 TLS 和虛擬主機式定址的微妙互動。如果你在自己的網域下提供 bucket，每個 bucket 名稱就變成一個子網域，而萬用憑證只覆蓋一層標籤。一個叫 `logs.raw.prod` 的 bucket（反正也不合法，因為 bucket 名稱中的點不被鼓勵，且常因 TLS 原因被拒絕）會破壞 `*.example.com` 憑證。除非你有特定理由，否則讓名稱保持扁平、用連字號、不含點。

最後，把建立 bucket 當成一個可審查的變更。建立 bucket 名稱很便宜，改變它卻很昂貴；把它放在一個帶有命名慣例檢查的 pull request 之後，遠比六個月後做一次遷移便宜。經驗法則：為將來要除錯的人命名 bucket，而不是為建立它的腳本命名。

## Key Takeaway

A bucket name is a DNS label you cannot rename, so encode stable, human-meaningful facts and treat creation as a reviewed change.

## Related Concepts
- DNS label rules
- Virtual-hosted-style addressing

## Diagram
```mermaid
flowchart TD
    A[Bucket name chosen] --> B[DNS label rules apply]
    B --> C[Lowercase digits hyphens only]
    B --> D[Length 3 to 63]
    B --> E[Not an IP address]
    E --> F[Virtual host URL works]
    F --> G[Name baked into URLs policies code]
    G --> H[Renaming means copy all objects]
    H --> I[Name is permanent so encode purpose]
```
