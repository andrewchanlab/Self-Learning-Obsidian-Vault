---
title: "2026-11-27 - Elasticsearch - Learning Point 102"
tags:
  - learning
  - elasticsearch
created: 2026-11-27
---

# Indexing a CSV or Log File for the First Time: The Practical On-Ramp

## English

Most Elasticsearch guides start with a cluster and a query, skipping the step that actually trips people up: getting messy real-world data in. A first index almost always comes from a CSV export, a JSON log file, or a database dump. The goal of this first pass is not correctness — it is to see your data in Kibana's Discover view and confirm the shape is roughly right. Speed and simplicity beat elegance here, because you will reindex anyway once you understand the data.

The fastest on-ramp is the `_bulk` API with newline-delimited JSON. Each action is two lines: an action line like `{"index":{"_index":"products"}}` and a document line with the actual JSON. The file must end with a trailing newline, and the whole body is sent as `Content-Type: application/x-ndjson` to `POST /_bulk`. The response is one line per action with a `status` field — 201 for created, 200 for updated, 400 for a mapping conflict. Many people miss that `_bulk` returns HTTP 200 even when individual items failed; you must scan the `items` array, not just the top-level status. That is the single most common silent-data-loss mistake on a first import.

Before bulk loading, decide two things. First, `dynamic` mapping: if you leave it at the default `true`, Elasticsearch guesses types from the first document it sees, and a numeric-looking string like a postcode `"01234"` becomes a `long` and loses its leading zero forever. Second, the `_id`: if your CSV has a stable primary key, use it as `_id` so re-imports are idempotent (re-running the same file updates rather than duplicates). If you omit `_id`, Elasticsearch generates a random one and a retried bulk request creates duplicates. This is why the `_id` decision is worth ten minutes of thought before the first load.

For CSV specifically, the file is not JSON, so you need a converter. Options in rough order of effort: Kibana's file upload wizard (fine for a one-off exploration, not for repeatable pipelines), Logstash's `csv` filter with a `columns` array, or a short script that reads rows and emits ndjson. Whatever you choose, strip the header row, quote fields containing commas, and normalise the date format up front — Elasticsearch's `date` type can parse many formats but you must tell it which ones in the mapping, and a mixed bag of `2024-01-05`, `05/01/2024`, and `Jan 5 2024` in one column will fail to index or be coerced wrongly.

Once the data is in, look at it before trusting it. Run `GET products/_mapping` to see what types Elasticsearch inferred, and `GET products/_search?size=5` to eyeball the documents. If a field you expected to be numeric is `text`, that is your signal to define an explicit mapping and reindex. The first import is a reconnaissance mission, not a final migration — treat the mapping you get as a draft, and plan to throw it away once you know what the data really looks like.

## 中文

大部分 Elasticsearch 教學都係由叢集同查詢講起，跳過咗真正令人卡住嘅一步：點樣將亂七八糟嘅真實資料放進去。第一個索引幾乎總係嚟自 CSV 匯出、JSON 日誌檔，或者資料庫 dump。呢第一轉嘅目標唔係正確——而係喺 Kibana 嘅 Discover 見到你嘅資料，確認個形狀大致啱。呢個階段速度同簡單勝過優雅，因為當你瞭解資料之後，你點都會 reindex。

最快嘅入口係用 `_bulk` API 配合 newline-delimited JSON。每個動作係兩行：一行動作，例如 `{"index":{"_index":"products"}}`，加一行放實際 JSON 嘅檔案。個檔案必須以一個結尾換行符號結束，整個 body 以 `Content-Type: application/x-ndjson` POST 去 `/_bulk`。回應係每個動作一行，有個 `status` 欄位——201 代表建立、200 代表更新、400 代表 mapping 衝突。好多人忽略咗：即使個別專案失敗，`_bulk` 都係回傳 HTTP 200；你必須掃描 `items` 陣列，唔可以只睇頂層 status。呢個係首次匯入最常見嘅靜默資料遺失錯誤。

Bulk 載入之前，決定兩件事。第一，`dynamic` mapping：如果你留喺預設 `true`，Elasticsearch 會憑佢見到嘅第一份檔案猜測型別，一個似數字嘅字串例如郵遞區號 `"01234"` 會變成 `long`，永遠失去個前導零。第二，`_id`：如果你個 CSV 有穩定嘅主鍵，就用佢做 `_id`，咁重複匯入就係冪等（idempotent，即係重跑同一個檔案會更新而唔係重複）。如果你唔提供 `_id`，Elasticsearch 會隨機生成一個，重試嘅 bulk 請求就會產生重複檔案。所以首次載入之前，`_id` 呢個決定值得花十分鐘諗清楚。

針對 CSV，個檔案唔係 JSON，所以你需要轉換器。按工作量由少到多：Kibana 嘅檔案上傳精靈（適合一次性探索，唔適合可重複嘅管道）、Logstash 嘅 `csv` filter 配合 `columns` 陣列，或者一段短指令碼讀取每行再輸出 ndjson。無論揀邊種，都要刪走標題行、為含逗號嘅欄位加引號、預先統一日期格式——Elasticsearch 嘅 `date` 型別可以解析好多格式，但你必須喺 mapping 講明邊啲，而同一欄位混合 `2024-01-05`、`05/01/2024`、`Jan 5 2024` 會索引失敗或者被錯誤強制轉換。

資料入咗去之後，信之前先睇嚇。執行 `GET products/_mapping` 睇 Elasticsearch 推斷咗咩型別，再 `GET products/_search?size=5` 望嚇啲檔案。如果你預期係數值嘅欄位變成 `text`，呢個就係訊號：要定義明確 mapping 再 reindex。首次匯入係偵察任務，唔係最終遷移——將得到嘅 mapping 當草稿，準備好一旦知道資料真正嘅樣就掉咗佢。

## Key Takeaway

Your first import is reconnaissance: use _bulk with ndjson, check the items array for per-document failures, and treat the inferred mapping as a draft you will replace.

## Related Concepts
- The Bulk API contract
- Mapping and dynamic field detection

## Diagram
```mermaid
flowchart TD
    A[CSV or Log File] --> B[Decide dynamic mapping]
    B --> C[Decide id primary key]
    C --> D[Build NDJSON bulk file]
    D --> E[POST to bulk endpoint]
    E --> F[Scan items array for status]
    F --> G{Any 400 errors}
    G -->|Yes| H[Fix mapping conflicts]
    G -->|No| I[Verify in Discover view]
    H --> D
```
