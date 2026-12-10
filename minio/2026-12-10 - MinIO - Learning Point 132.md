---
title: "2026-12-10 - MinIO - Learning Point 132"
tags:
  - learning
  - minio
created: 2026-12-10
---

# The Bucket as a Namespace for Lifecycle Rules: How a Rule Finds Its Objects

## English

A lifecycle rule is not a global policy; it is a small predicate that lives inside one bucket and gets evaluated against every object in that bucket. The predicate has three parts: a prefix or tag filter, a status (Enabled or Disabled), and one or more actions such as expiration or transition. When MinIO's background scanner walks the namespace, it asks for each object 'does any rule in this bucket match you?' and if so, applies the action. This means the shape of your object keys is not cosmetic; it is the index the lifecycle engine uses to find candidates. If you store logs as logs/2024/01/15/12/app.log, a rule with prefix logs/2024/01/ matches January 2024 and nothing else, which is exactly what you want when you are expiring old data on a rolling basis.

The subtlety is that lifecycle rules do not run instantly. They are evaluated by the scanner, which processes objects on a schedule and in batches. An object that became eligible for expiration at midnight may not be deleted until the next scan cycle, and the delay is a property of the cluster, not a bug. This is why lifecycle is described as eventual, not scheduled. If you need precise timing for compliance, lifecycle is the wrong tool; object lock and retention are. Lifecycle is for hygiene, not for guarantees.

Prefix matching is a plain string comparison, not a directory walk. A rule with prefix a/b/ will match the key a/b/c.txt but also a/b/d/e/f.bin, because the key is just a string and the slash is just a character. This is the same reason a bucket with a million keys under one prefix can be slow to list; the engine is scanning a string namespace, not descending a tree. Design keys so that the prefixes you want to expire are also the prefixes you want to list cheaply, and the two goals reinforce each other.

Tags give you a second axis of selection. An object can carry a small set of key-value tags set at PUT time or added later, and a lifecycle rule can filter on a tag such as tier=temporary. This is useful when the same prefix holds objects with different retention needs, for example a bucket of uploads where some are scratch files and some are customer records. The tag is the label; the rule is the policy; the scanner is the enforcer. Keep the tag vocabulary small and documented, because tags are not free: each one is stored in metadata and adds a little to every HEAD and LIST response.

Finally, remember that a lifecycle rule and a bucket policy are different things that happen to sound similar. A bucket policy answers 'may this request proceed?'; a lifecycle rule answers 'should this object be deleted or moved later?'. They are enforced by different subsystems at different times, and one does not imply the other. A bucket can be perfectly locked down by policy and still have a lifecycle rule quietly deleting objects, which is exactly the scenario you want to test in a staging environment before turning it on in production.

## 中文

生命週期規則（lifecycle rule）並非全域政策，而是住在單一 bucket 裡的一小段判斷條件，會被拿來對該 bucket 內的每個對象逐一評估。這個判斷條件有三個部分：前綴（prefix）或標籤（tag）過濾器、狀態（Enabled 或 Disabled），以及一個或多個動作，例如到期（expiration）或轉換（transition）。當 MinIO 的背景掃描器走過命名空間時，它會對每個對象問「這個 bucket 裡有哪條規則符合你？」，若符合就套用動作。這代表你的對象鍵（object key）的形狀不是裝飾用的，而是生命週期引擎用來找候選對象的索引。如果你把日誌存成 logs/2024/01/15/12/app.log，那麼前綴為 logs/2024/01/ 的規則就只會符合 2024 年 1 月，其他一概不碰，這正是你以滾動方式讓舊資料到期時想要的結果。

微妙之處在於生命週期規則不會即時執行。它們是由掃描器評估的，掃描器會按排程、分批處理對象。一個在午夜剛符合到期條件的對象，可能要到下一個掃描週期才會被刪除，而這個延遲是叢集的屬性，不是 bug。這就是為什麼生命週期被形容為「最終」（eventual），而不是「排程」（scheduled）。如果你需要精確的時間點來符合法規要求，生命週期就是錯的工具；物件鎖定（object lock）與保留期（retention）才是。生命週期是拿來做衛生的，不是拿來做保證的。

前綴比對是單純的字串比較，不是目錄走訪。前綴為 a/b/ 的規則會符合鍵 a/b/c.txt，也會符合 a/b/d/e/f.bin，因為鍵就只是一串字元，斜線也只是一個字元。這也是為什麼同一個前綴底下有一百萬個鍵的 bucket 在列舉時會很慢：引擎是在掃描一個字串命名空間，而不是在樹狀結構裡往下走。設計鍵的時候，讓你想讓它到期的前綴，同時也是你想便宜列舉的前綴，這兩個目標會互相強化。

標籤提供了第二條選取軸線。一個對象可以帶著一小組鍵值標籤，在 PUT 時設定，或之後再補上，而生命週期規則可以依 tier=temporary 這類標籤來過濾。當同一個前綴下混著不同保留需求的對象時，這就很有用，例如一個上傳 bucket 裡有些是暫存檔、有些是客戶紀錄。標籤是標籤，規則是政策，掃描器是執行者。把標籤詞彙維持得又小又有文件，因為標籤不是免費的：每一個都存在元數據裡，並且會讓每次 HEAD 與 LIST 回應都多一點點負擔。

最後，請記住生命週期規則與 bucket 政策是兩件不同的事，只是名字聽起來很像。bucket 政策回答的是「這個請求可以放行嗎？」；生命週期規則回答的是「這個對象之後該不該被刪除或搬走？」。它們由不同的子系統、在不同的時間點執行，其中一個成立並不代表另一個也成立。一個 bucket 可以被政策鎖得滴水不漏，卻同時有生命週期規則在悄悄刪除對象——這正是你在正式環境開啟之前，應該先在預備環境測試的情境。

## Key Takeaway

A lifecycle rule is a per-bucket predicate evaluated by a background scanner, so its prefix filters and eventual timing are design decisions, not implementation details.

## Related Concepts
- Lifecycle Rules and Storage Classes
- The Object Key Is Just a String

## Diagram
```mermaid
flowchart TD
    A[Bucket Namespace] --> B[Lifecycle Rules]
    B --> C[Prefix or Tag Filter]
    B --> D[Status Enabled or Disabled]
    B --> E[Actions Expire or Transition]
    A --> F[Scanner Walks Objects]
    F --> G[Match Any Rule]
    G --> H[Apply Action]
    C --> G
    D --> G
    E --> H
```
