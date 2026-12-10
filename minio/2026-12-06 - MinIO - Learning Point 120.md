---
title: "2026-12-06 - MinIO - Learning Point 120"
tags:
  - learning
  - minio
created: 2026-12-06
---

# Object Metadata: When It Is Stored, When It Is Mutable, and Why That Order Matters

## English

Every object in MinIO carries two kinds of metadata: system metadata that the server itself owns (content type, ETag, size, timestamps, checksums) and user metadata, the free-form key-value pairs you send as HTTP headers prefixed with x-amz-meta-. A subtle but important fact is that user metadata is written once, at PUT time, and is immutable thereafter. There is no API call that says 'change this object's metadata'. If you want different metadata, you must copy the object onto itself with a metadata directive, which is exactly why the CopyObject API has a MetadataDirective parameter with values COPY and REPLACE. With COPY, the new object keeps the old metadata; with REPLACE, the headers you send in the copy request become the new metadata. This is the only supported way to mutate metadata, and it explains a common operational surprise: someone changes a Content-Type header in a script and wonders why the object still downloads as application/octet-stream. The answer is that they updated their local variable, not the stored object.

The practical implication is that metadata should be designed up front, not retrofitted. If you plan to tag objects with things like tenant, environment, or data-classification, decide that convention before you write a million objects. Otherwise, retrofitting means a full copy pass over the bucket, which is expensive because each copy is a real write of the object body (even though MinIO can do server-side copies that avoid pulling bytes through the client, the storage layer still constructs a new object). This is the same reason object stores discourage treating metadata as a database column you can ALTER at will.

There is a second, less obvious metadata channel: object tags. Tags are a separate small key-value set, addressed via the tagging subresource rather than the x-amz-meta- headers, and they are mutable in place without a copy. This gives you a way to attach mutable labels (for example, reviewed=true, retention-tier=hot) to objects while leaving the immutable x-amz-meta- fields for things that describe the object's identity. A useful mental model is that user metadata describes what the object IS, and tags describe what has happened to it or what should happen to it. Lifecycle rules and bucket policies can match on tags, which reinforces the idea that tags are the operational, mutable layer.

A third wrinkle is size. User metadata is stored alongside the object's entry in the metadata catalogue, and it counts toward the per-object metadata budget. Some object stores cap user metadata at a small number of kilobytes (commonly 2 KB for the whole set of x-amz-meta- headers in S3-compatible systems); exceeding it fails the PUT with an error, not a silent truncation. This is why stuffing a JSON blob into a metadata header is a bad pattern. If you need rich structured attributes, store them in a separate small object keyed by the object's name, or in an external index, and keep the metadata headers to short, stable, high-value fields.

Finally, remember that metadata is what makes cheap operations cheap. A HEAD request returns the metadata without touching the object body, which is why HEAD is used for existence checks, size probes, and content-type negotiation. If your application relies on HEAD to make decisions, then the metadata you chose at PUT time is effectively part of your API contract. Treat it that way: document the headers you set, keep them stable, and avoid the temptation to treat them as scratch space.

## 中文

MinIO 中每個對象都帶有兩類元數據：伺服器自己擁有的系統元數據（內容類型、ETag、大小、時間戳、校驗和），以及使用者元數據，也就是你以 x-amz-meta- 前綴的 HTTP 標頭送出的自由格式鍵值對。一個微妙但重要的事實是：使用者元數據在 PUT 時寫入一次，之後就不可變。沒有任何 API 呼叫可以「修改這個對象的元數據」。如果你想換掉元數據，必須把對象複製到自己身上並指定元數據指令，這正是 CopyObject API 有 MetadataDirective 參數（值為 COPY 和 REPLACE）的原因。用 COPY 時新對象保留舊元數據；用 REPLACE 時，你在複製請求中送的標頭會成為新的元數據。這是唯一受支援的元數據變更方式，也解釋了一個常見的運維意外：有人在腳本裡改了 Content-Type 標頭，卻發現對象下載時仍然是 application/octet-stream。答案是：他改的是本機變數，不是已儲存的對象。

實務上的含義是：元數據應該在設計階段就決定，而不是事後補救。如果你打算用 tenant、environment、data-classification 這類標籤標記對象，請在寫入第一批一百萬個對象之前就定好慣例。否則，事後補救意味著對整個 bucket 做一次完整複製，代價很高，因為每次複製都是對象本體的真正寫入（即使 MinIO 可以做伺服器端複製、不必把位元組拉過客戶端，儲存層仍然要構造一個新對象）。這也是對象存儲不鼓勵把元數據當成可以隨意 ALTER 的資料庫欄位的原因。

還有第二條不那麼明顯的元數據通道：對象標籤（object tags）。標籤是一組獨立的小型鍵值對，透過 tagging 子資源而非 x-amz-meta- 標頭來尋址，而且可以就地變更、不需複製。這給你一個方法，把可變標籤（例如 reviewed=true、retention-tier=hot）附加到對象上，同時把不可變的 x-amz-meta- 欄位留給描述對象身分的東西。一個有用的心智模型是：使用者元數據描述對象「是什麼」，標籤描述「它經歷了什麼」或「它應該被怎麼處理」。生命週期規則和 bucket 策略可以依標籤匹配，這強化了「標籤是運維的、可變的那一層」這個想法。

第三個細節是大小。使用者元數據與對象在元數據目錄中的條目一起儲存，並計入每個對象的元數據預算。有些對象存儲把使用者元數據上限設在幾 KB（S3 相容系統中常見的是全部 x-amz-meta- 標頭合計 2 KB）；超過上限會讓 PUT 失敗並回傳錯誤，而不是默默截斷。這就是為什麼把 JSON blob 塞進元數據標頭是壞模式。如果你需要豐富的結構化屬性，把它們存成一個以對象名為鍵的獨立小對象，或存在外部索引中，並讓元數據標頭只保留簡短、穩定、高價值的欄位。

最後，記住元數據正是讓便宜操作變便宜的原因。HEAD 請求會回傳元數據而不碰對象本體，這就是為什麼 HEAD 被用於存在性檢查、大小探測和內容類型協商。如果你的應用依賴 HEAD 做決策，那麼你在 PUT 時選的元數據實際上就是你 API 契約的一部分。請這樣對待它：記錄你設定的標頭、保持穩定，並避免把它當成草稿紙的誘惑。

## Key Takeaway

User metadata is written once at PUT time and can only be changed by copying the object with MetadataDirective=REPLACE, so design your metadata headers before the first write, and use mutable object tags for anything that changes.

## Related Concepts
- Object Tags and Metadata
- Server-Side Copy and the Metadata Rewrite

## Diagram
```mermaid
flowchart TD
    A[PUT Object] --> B[System Metadata Stored]
    A --> C[User Metadata Stored]
    B --> D[Immutable After Write]
    C --> D
    D --> E[Need Metadata Change]
    E --> F[CopyObject With MetadataDirective]
    F --> G[COPY Keeps Old Metadata]
    F --> H[REPLACE Uses New Headers]
```
