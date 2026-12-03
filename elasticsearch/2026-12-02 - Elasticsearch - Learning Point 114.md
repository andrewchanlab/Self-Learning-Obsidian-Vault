---
title: "2026-12-02 - Elasticsearch - Learning Point 114"
tags:
  - learning
  - elasticsearch
created: 2026-12-02
---

# The `refresh` Parameter and the `wait_for` Contract: Making Writes Visible on Purpose

## English

Elasticsearch is near-real-time, not real-time. When you index a document, it lands in an in-memory buffer and is not searchable until a refresh happens — by default once per second. This is the single most common source of the classic bug where a test writes a document and immediately searches for it, only to find nothing. The fix is not to set `refresh: true` on every write, which forces a new Lucene segment to be created and opened on every single document and destroys indexing throughput. Instead, you use the `refresh` parameter deliberately, and you understand what each value actually does.

The `refresh` parameter on index, update, and bulk requests accepts three values. `false` (the default) means "do not refresh; the document will become visible on the next scheduled refresh." `true` means "refresh immediately after this operation, before returning." `wait_for` is the interesting one: it means "do not refresh right now, but block the response until the next scheduled refresh has happened." The difference between `true` and `wait_for` is a matter of who pays the cost. With `true`, your write triggers an extra segment flush; with `wait_for`, your write joins the next natural refresh cycle, so the refresh cost is amortised across whatever else was happening. For a single document that must be visible before the response returns, `wait_for` is almost always the right choice.

On the Bulk API, `refresh` is a request-level parameter, not a per-document one. A bulk request with `refresh: true` refreshes once after the entire batch, not once per document — which is why bulk indexing with `refresh: true` is far less catastrophic than naïve single-document indexing with it. Still, refreshing on every bulk request means every batch forces a new segment, and if your batches are small and frequent you will end up with many tiny segments and heavy merge pressure. The healthy pattern is to leave `refresh: false` during bulk loads and only refresh explicitly at the end of a load, or to rely on `wait_for` when a downstream step genuinely needs the data visible.

There is a counterpart on the read side worth knowing. The `_refresh` API (a POST to `/<index>/_refresh`) forces a refresh on demand across the shards of an index, which is useful in tests and in operational scripts that need to guarantee visibility without changing the write path. And the index-level setting `index.refresh_interval` controls the default cadence — commonly raised from `1s` to `30s` or `-1` (disabled) during a large reindex or initial load, then restored afterwards. Setting it to `-1` means no automatic refresh at all, and you must call `_refresh` yourself to make anything visible; this is a powerful but sharp tool, because it is easy to forget to restore it.

Putting it together: the mental model is that visible-to-search and written-to-disk are two different states, and `refresh` is the lever that moves a document from the first to the second. Index-time settings decide the default cadence, per-request parameters let you override for a single write, and the `_refresh` API lets you force it from outside. Knowing which lever to pull — and resisting the urge to pull the most expensive one by default — is what separates a cluster that indexes thousands of documents per second from one that stalls under the weight of its own segments.

## 中文

Elasticsearch 是準即時，不是即時。當你索引一份檔案，它會落在記憶體緩衝區，直到發生一次 refresh 才可被搜尋——預設每秒一次。這是那個經典 bug 最常見的來源：測試寫入一份檔案後立刻搜尋它，卻什麼都找不到。解法不是對每次寫入都設 `refresh: true`，那會強迫每份檔案都建立並開啟一個新的 Lucene segment，徹底摧毀索引吞吐量。相反地，你要刻意地使用 `refresh` 引數，並理解每個值實際上做了什麼。

index、update 和 bulk 請求上的 `refresh` 引數接受三個值。`false`（預設）表示「不要 refresh；檔案會在下次排定的 refresh 時變為可見」。`true` 表示「在此操作後立刻 refresh，然後才回傳」。`wait_for` 才是有趣的那個：它表示「現在不要 refresh，但讓回應阻塞到下次排定的 refresh 發生為止」。`true` 與 `wait_for` 的差別，在於由誰付出成本。用 `true`，你的寫入觸發一次額外的 segment 沖刷；用 `wait_for`，你的寫入搭上下一班自然的 refresh 迴圈，於是 refresh 成本分攤到當時正在發生的其他事情上。對於一份必須在回應回傳前就可見的單一檔案，`wait_for` 幾乎總是正確選擇。

在 Bulk API 上，`refresh` 是請求層級的引數，不是每份檔案一個。一個帶 `refresh: true` 的 bulk 請求，會在整批之後 refresh 一次，而不是每份檔案一次——這就是為什麼用 `refresh: true` 做 bulk 索引，遠不如天真的單檔案索引那樣災難性。儘管如此，每個 bulk 請求都 refresh，意味著每一批都強迫產生新 segment；如果你的批次又小又頻繁，最終會累積許多極小的 segment 和沉重的合併壓力。健康的模式是在 bulk 載入期間保持 `refresh: false`，只在載入結束時明確 refresh，或者在下游步驟真的需要資料可見時依賴 `wait_for`。

讀取端有一個值得知道的對應機制。`_refresh` API（對 `/<index>/_refresh` 發 POST）會按需強制對某個索引的分片執行 refresh，這在測試和需要保證可見性、又不想改動寫入路徑的維運指令碼中很有用。而索引層級的設定 `index.refresh_interval` 控制預設節奏——在大型 reindex 或初始載入期間，常把它從 `1s` 調高到 `30s` 或 `-1`（停用），之後再還原。設成 `-1` 意味著完全沒有自動 refresh，你必須自己呼叫 `_refresh` 才能讓任何東西可見；這是個強大但鋒利的工具，因為很容易忘記還原。

綜合起來：心智模型是「可被搜尋」和「已寫入磁碟」是兩種不同狀態，而 `refresh` 就是把檔案從前者移到後者的槓桿。索引層級設定決定預設節奏，請求層級引數讓你能為單次寫入覆寫，而 `_refresh` API 讓你從外部強制執行。知道該拉哪根槓桿——並剋制住預設就拉最貴那根的衝動——正是每秒能索引數千份檔案的叢集，與一個被自身 segment 重量壓垮的叢集之間的差別。

## Key Takeaway

`refresh: wait_for` gives you visibility guarantees without paying the segment-creation cost on every write, and `index.refresh_interval` is the knob you tune during bulk loads.

## Related Concepts
- The Write Path: Refresh, Translog, Bulk and Snapshots
- Tuning the Merge and Refresh Knobs for Write-Heavy Workloads

## Diagram
```mermaid
flowchart TD
    A[Index Request] --> B{Refresh Parameter}
    B -->|false| C[Buffer Only]
    B -->|true| D[Refresh Now]
    B -->|wait_for| E[Wait For Next Refresh]
    C --> F[Visible Next Cycle]
    D --> G[New Segment]
    E --> H[Amortised Refresh]
    G --> I[Searchable]
    F --> I
    H --> I
```
