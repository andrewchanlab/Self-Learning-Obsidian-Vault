---
title: "2026-11-25 - MinIO - Learning Point 87"
tags:
  - learning
  - minio
created: 2026-11-25
---

# The Storage Class Field: What MinIO Actually Does With a Class Name It Does Not Have

## English

S3 lets a client attach a storage class to a PUT — STANDARD, STANDARD_IA, GLACIER, ONEZONE_IA and so on — and in real AWS that string changes where your bytes physically live and what you pay. MinIO is stricter about the vocabulary: it validates x-amz-storage-class on every PUT and accepts only two values, STANDARD and REDUCED_REDUNDANCY. Anything else — STANDARD_IA, GLACIER, ONEZONE_IA — is rejected outright with an InvalidStorageClass (400) error, rather than being recorded and quietly ignored. And the two classes it does accept are not mere labels either: they select the erasure-code parity used for the object (MINIO_STORAGE_CLASS_STANDARD=EC:N and MINIO_STORAGE_CLASS_RRS=EC:M), so an object written as REDUCED_REDUNDANCY is stored with less parity than one written as STANDARD. What the class never does is route your bytes to a cheaper tier — there is no Glacier inside a MinIO node. This is worth understanding because it explains a whole family of confusing behaviours: a bucket lifecycle rule that names a class MinIO does not have is not silently ignored — the lifecycle API rejects it with InvalidStorageClass, and a rule that names a configured remote tier really does move bytes. If you want real tiering you have to build it yourself, typically by running a second MinIO cluster on cheaper hardware and using bucket replication or a tiering layer to move data between them.

The lifecycle API does have one transition that is meaningful in MinIO: transitioning to a remote tier, configured through the admin tiering commands, which points at another S3-compatible endpoint such as a second MinIO cluster or a cloud bucket. In that case the transition is real — the object body is copied to the remote tier and the local copy becomes a small stub that MinIO resolves on read. This is why the same lifecycle rule means different things in different deployments: if a remote tier of that name has been defined, the transition moves real bytes; if it has not, the lifecycle API rejects the rule with InvalidStorageClass instead of accepting it and doing nothing useful. Reading the rule alone tells you nothing; you have to check the tier configuration.

The practical lesson is to treat storage class as a durability control, not as a cost control: it decides parity, not placement. If your application writes x-amz-storage-class: STANDARD_IA expecting cheaper storage, on MinIO that PUT fails with InvalidStorageClass (400) and nothing is stored at all. If a compliance process inspects the class to decide retention, that is fine for the two classes MinIO accepts, because the value is preserved faithfully as object metadata. But if a capacity-planning spreadsheet assumes that 80 percent of data sits in a cold class, the assumption is wrong and your disks will fill faster than the model predicts.

There is a subtler trap with lifecycle rules copied from AWS documentation. A rule that says 'transition to GLACIER after 30 days' is rejected by the lifecycle API with InvalidStorageClass unless a remote tier named GLACIER has actually been configured with a matching setup — and since tier names must be all-caps, GLACIER is a poor choice of tier name anyway. The safest habit is to write lifecycle rules against explicit, named tiers that you have actually configured and verified, and to test them on a scratch bucket by writing an object, backdating it if your tooling allows, and watching whether the object's size on the local cluster actually drops.

Finally, remember that the class string is not echoed back on every response. MinIO returns x-amz-storage-class on HEAD and GET only for objects that live in a remote tier, and the value it reports comes from the tier configuration rather than from what you sent at PUT time; for ordinary local objects the header is simply absent. So a tool that filters on STANDARD_IA will not see a silent disappearance of your STANDARD objects, but it also has no class value to filter on for local objects at all — the header is missing, not wrong. Consistency of labelling across a team is still a social problem, but it is caused by the fact that the class header means different things depending on whether the object is tiered.

## 中文

S3 容許客戶端在 PUT 請求上附加一個儲存類別（storage class）——STANDARD、STANDARD_IA、GLACIER、ONEZONE_IA 等等——在真正的 AWS 上，這個字串會改變你的位元組實際存放在哪裡，以及你要付多少錢。MinIO 對這套詞彙比較嚴格：它會在每次 PUT 驗證 x-amz-storage-class，而且只接受兩個值，STANDARD 同 REDUCED_REDUNDANCY。其他任何值——STANDARD_IA、GLACIER、ONEZONE_IA——都會被直接拒絕，回一個 InvalidStorageClass（400）錯誤，而唔係被記錄落嚟當中繼資料然後悄悄忽略。而 MinIO 接受嘅呢兩個類別亦都唔單純係標籤：佢哋決定該物件使用嘅糾刪碼校驗位數（MINIO_STORAGE_CLASS_STANDARD=EC:N、MINIO_STORAGE_CLASS_RRS=EC:M），所以以 REDUCED_REDUNDANCY 寫入嘅物件，校驗位元比以 STANDARD 寫入嘅少。呢個類別從來唔會做嘅一件事，就係把你嘅位元組路由到更便宜嘅層——MinIO 節點內部並冇 Glacier。這一點值得理解，因為它解釋了一整類令人困惑嘅行為：一條寫住 MinIO 冇嘅類別嘅 bucket 生命週期規則，唔會被靜靜哋忽略——生命週期 API 會用 InvalidStorageClass 拒絕佢；而一條指向已設定遠端層嘅規則，就真係會搬位元組。如果你想要真正的分層，你必須自己搭建，典型做法是在較便宜的硬體上跑第二個 MinIO 叢集，再用 bucket 複製或分層層在兩者之間搬資料。

生命週期 API 確實有一種在 MinIO 裡有意義的轉換：轉換到遠端層（remote tier），透過 admin 的 tiering 指令設定，指向另一個 S3 相容端點，例如第二個 MinIO 叢集或雲端 bucket。在那種情況下，轉換是真實的——物件本體被複製到遠端層，本地的副本變成一個小型的 stub，MinIO 在讀取時會解析它。這就是為什麼同一條生命週期規則喺唔同部署裡有意義上嘅分別：如果該名稱嘅遠端層已經定義，轉換會真係搬位元組；如果冇，生命週期 API 會用 InvalidStorageClass 拒絕呢條規則，而唔係接受之後乜都唔做。單看規則本身什麼都告訴不了你；你必須檢查 tier 設定。

實際的教訓係把儲存類別當成一個耐久度控制，而唔係成本控制：佢決定嘅係校驗位元，而唔係存放位置。如果你的應用程式寫入 x-amz-storage-class: STANDARD_IA 期望更便宜嘅儲存，在 MinIO 上嗰次 PUT 會以 InvalidStorageClass（400）失敗，乜都冇存落去。如果某個合規流程檢查類別嚟決定保留期，對 MinIO 接受嘅嗰兩個類別嚟講冇問題，因為該值會被忠實地保留為物件中繼資料。但如果一份容量規劃表假設 80% 的資料坐在冷類別裡，這個假設就是錯的，你的磁碟會比模型預測的更快填滿。

還有一個更微妙的陷阱，來自從 AWS 檔案抄來的生命週期規則。一條寫住「30 天後轉換到 GLACIER」嘅規則會被生命週期 API 以 InvalidStorageClass 拒絕，除非真係有一個名為 GLACIER 嘅遠端層存在而且設定相符——而因為 tier 名稱必須全大寫，GLACIER 其實唔係一個好嘅 tier 名。最安全的習慣是針對你實際設定並驗證過的、有明確名稱的層來寫生命週期規則，並在一個臨時 bucket 上測試：寫一個物件，如果你的工具允許就把它回溯日期，然後觀察本地叢集上該物件的大小是否真的下降。

最後，記住呢個類別字串唔係每個回應都會回傳。MinIO 只會對存在遠端層嘅物件，喺 HEAD 同 GET 回應裡回傳 x-amz-storage-class，而且回傳嘅值來自 tier 設定，而唔係你 PUT 時送上去嘅值；一般本機物件根本冇呢個標頭。所以話一個按 STANDARD_IA 過濾嘅工具，唔會令你啲 STANDARD 物件喺佢視野裡「無聲消失」，但對本機物件嚟講，佢根本冇類別值可以過濾——標頭係唔存在，而唔係錯。跨團隊嘅標籤一致性仍然係一個社會問題，但成因係：呢個類別標頭嘅含義，會隨物件係咪分層而唔同。

## Key Takeaway

On MinIO the storage class header accepts only STANDARD and REDUCED_REDUNDANCY — anything else fails the PUT with InvalidStorageClass — and those two classes change erasure-code parity rather than moving data to a different tier, so tiering only becomes real when you configure a named remote tier and point lifecycle rules at it.

## Related Concepts
- Lifecycle rules and remote tiering
- Object metadata versus object bytes

## Diagram
```mermaid
flowchart TD
    A[Client PUT with x-amz-storage-class] --> B[MinIO receives header]
    B --> C{Only STANDARD or REDUCED_REDUNDANCY accepted}
    C -->|No| D[PUT rejected with InvalidStorageClass 400]
    C -->|Yes| E[Class stored as metadata and selects EC parity]
    E --> F[No tier routing only parity differs]
    F --> G[Lifecycle rule naming unknown class rejected]
    E --> H[Real tiering requires remote tier config or second cluster]
    H --> I[Transition copies body to remote tier and leaves stub]
```
