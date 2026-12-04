---
title: "2026-12-05 - Elasticsearch - Learning Point 123"
tags:
  - learning
  - elasticsearch
created: 2026-12-05
---

# The Alias Is the Contract: Blue-Green Reindexing Done Properly

## English

A beginner indexes into an index whose name matches the feature: products, orders, articles. Then one day the mapping is wrong — a field that should be keyword is text, or a new field needs a different analyzer — and they discover that Elasticsearch cannot change most mapping types on an existing field. The only way forward is to build a new index and copy the data. At that moment, every piece of application code that hardcoded the index name becomes a problem, because you now have to deploy code at exactly the same time as you flip the data. That is the coupling an alias exists to break.

An index alias is a named pointer that resolves to one or more concrete indices. Your application should only ever talk to the alias — reads go to products_search, writes go to products_write — and the alias is what you change during a migration. The concrete index behind it, products_v1, products_v2, is an implementation detail the application never needs to know. This sounds like a small naming convention, but it converts a code deployment problem into a single cluster API call, which is a completely different risk profile.

Blue-green reindexing is the pattern that uses this. You create products_v2 with the corrected mapping. You run _reindex from products_v1 into products_v2. While that runs, applications keep reading and writing products_v1 through the alias. When the copy is complete, you do a final catch-up (either a second _reindex for the documents that changed, or a short pause in writes), then you atomically swap the alias: remove products_v1 from the alias and add products_v2 in the same _aliases request. The swap is atomic because alias updates are applied as a single cluster-state change, so no reader ever sees a half-switched state. If something is wrong, you swap back the same way.

The subtlety that bites people is writes during the copy. If the application keeps writing to products_v1 while _reindex copies it, documents that change mid-copy may be copied in their old form. The clean solutions are: use a write alias that points to v2 from the moment you start the catch-up and accept a brief dual-read period; or use a version_type of external on the reindex so that a document is only overwritten if the source version is newer, which makes the copy safe to rerun; or simply accept a short read-only window if the dataset is small enough. Each is a real trade, and picking one deliberately is the whole skill.

A related trick is the filtered alias. An alias can carry a filter, so products_search could resolve only to documents where status is published, while products_all sees everything. This gives you a logical view of a subset without duplicating data, and it is useful for multi-tenant setups where each tenant gets an alias with a tenant_id filter. The caution is that a filter on an alias is applied to every query that uses it, so it must be cheap — a term filter on a keyword field, not a script. Used well, aliases stop being a naming detail and become the stable interface between your code and a cluster that is constantly changing underneath it.

## 中文

新手通常會 index 入一個同功能同名嘅 index：products、orders、articles。然後有一日 mapping 錯咗——一個本應係 keyword 嘅欄位變咗 text，或者有個新欄位要用唔同嘅 analyzer——佢哋就發現 Elasticsearch 唔可以喺現有欄位上改大部分 mapping 類型。唯一嘅出路就係起一個新 index 再複製啲資料。喺嗰一刻，所有寫死咗 index 名嘅應用程式碼就變成問題，因為你而家要喺啱啱好同一個時間部署程式碼同切換資料。Alias 存在嘅目的，就係拆開呢種耦合。

Index alias 係一個具名嘅指標，解析去一個或者多個具體嘅 index。你嘅應用程式應該永遠只同 alias 講嘢——讀去 products_search，寫去 products_write——而 alias 就係你喺遷移期間改嘅嘢。佢背後嘅具體 index，products_v1、products_v2，係應用程式永遠唔需要知嘅實作細節。聽落好似只係一個細細嘅命名慣例，但佢將一個程式碼部署問題變成一個 cluster API call，風險性質完全唔同。

藍綠重建索引（blue-green reindexing）就係用呢個嘅模式。你用修正咗嘅 mapping 起 products_v2。你由 products_v1 跑 _reindex 去 products_v2。喺佢跑緊嘅時候，應用程式繼續透過 alias 讀寫 products_v1。複製完成之後，你做最後一次追趕（either 再 _reindex 一次啲變咗嘅 document，或者短暫暫停寫入），然後你原子咁切換 alias：喺同一個 _aliases request 入面，由 alias 移除 products_v1 並加入 products_v2。呢個切換係原子嘅，因為 alias 更新係當作單一 cluster-state 變更嚟應用，所以冇任何讀者會見到切換到一半嘅狀態。如果發現有問題，你用同一個方法切返轉頭。

最易中招嘅微妙位係複製期間嘅寫入。如果應用程式喺 _reindex 複製緊嘅時候繼續寫 products_v1，中途變咗嘅 document 可能會以舊版本被複製。乾淨嘅解法有幾個：用一個由追趕開始就指向 v2 嘅寫入 alias，並接受一段短暫嘅雙讀期；或者喺 reindex 用 external 嘅 version_type，令一份 document 只有喺來源版本較新嗰陣先會被覆寫，咁個複製就安全到可以重跑；又或者如果資料集細到可以接受，就索性接受一段短暫嘅唯讀窗口。每個都係真實嘅取捨，而刻意去揀一個就係全部功夫所在。

一個相關嘅技巧係過濾 alias（filtered alias）。一個 alias 可以帶一個 filter，所以 products_search 可以只解析去 status 係 published 嘅 document，而 products_all 就見到所有嘢。咁你就有一個子集嘅邏輯視圖而唔使複製資料，對於多租戶設定好有用，每個租戶攞到一個帶 tenant_id filter 嘅 alias。要小心嘅係，alias 上面嘅 filter 會應用喺每一個用到佢嘅查詢，所以佢一定要便宜——一個喺 keyword 欄位上嘅 term filter，唔係 script。用得好，alias 就唔再係命名細節，而係你程式碼同一個喺下面不斷變化嘅 cluster 之間嘅穩定介面。

## Key Takeaway

Point your application at an alias, never at a concrete index, so that a mapping change becomes one atomic alias swap instead of a synchronized code-and-data deployment.

## Related Concepts
- Index Alias
- Zero-Downtime Reindexing

## Diagram
```mermaid
flowchart TD
    A[App talks to alias products_search and products_write] --> B[Alias points to products_v1]
    B --> C[Create products_v2 with corrected mapping]
    C --> D[Run reindex from products_v1 into products_v2]
    D --> E[App keeps reading and writing products_v1]
    E --> F[Final catch up of changed documents]
    F --> G[Atomic alias swap to products_v2]
    G --> H[Rollback swap if something wrong]
```
