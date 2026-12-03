---
title: "2026-11-30 - Meilisearch - Learning Point 112"
tags:
  - learning
  - meilisearch
created: 2026-11-30
---

# Index-Level Embedders: Vector Search That Lives Inside the Same Engine

## English

Meilisearch can hold vector embeddings alongside ordinary documents, which lets you combine keyword relevance with semantic similarity in one request. The key architectural point is where the embedding is computed. You configure an embedder on the index — either a 'userProvided' embedder, where your application supplies the vectors when it writes documents and when it searches, or a 'rest' embedder, where Meilisearch calls out to an external embedding service (such as a hosted model endpoint or a local server like Ollama) to turn text into vectors on your behalf. In the rest case the engine handles the conversion; in the userProvided case you own the model and its consistency.

Consistency is the subtle hazard. A vector is only meaningful relative to the model that produced it. If you index documents with model version A and later query with model version B, the vectors live in different spaces and cosine similarity between them is meaningless — results degrade in ways that look like relevance bugs but are actually a silent mismatch. This is why the rest embedder configuration pins a specific model and dimensions, and why changing the model means re-embedding every document, which is a full reindex. Treat the embedder configuration with the same gravity as a schema change.

At query time you choose the mode. A pure keyword search uses the inverted index and ranking rules you already know. A pure semantic search embeds the query and finds nearest neighbours in the vector store. A hybrid search runs both and fuses the rankings, which is usually what you want: keyword matching catches exact product codes and names, while semantic matching catches paraphrases and synonyms the dictionary does not know. The `hybrid` parameter lets you weight the two, and the response can expose the details of how each contributed, which is invaluable when a result looks wrong.

The cost profile differs from keyword search in ways that matter operationally. Embedding calls to an external service add latency and a network dependency to indexing, so bulk imports become slower and can fail if the embedding endpoint is unavailable. Vector search itself uses more memory, because each document carries a fixed-size array of floats — a 768-dimension embedding is roughly three kilobytes per document before overhead, which adds up quickly at scale. And unlike keyword search, semantic results are harder to explain to a user, so hybrid mode with visible keyword matches is often the more trustworthy default.

A sensible adoption path is to start with keyword search and add vectors only where you can name the failure it fixes — for example, users searching 'laptop bag' when the catalogue says 'notebook sleeve'. Keep the embedder configuration under version control, re-embed and reindex when the model changes, and evaluate hybrid versus pure keyword on a set of real queries before flipping the default. Vectors are a tool for a specific class of recall problem, not a universal upgrade.

## 中文

Meilisearch 可以在一般文件之外同時存放向量嵌入，讓你在同一個請求中結合關鍵字相關性與語意相似度。關鍵的架構重點是嵌入在哪裡計算。你在索引上設定一個 embedder——可以是 `userProvided` embedder，由你的應用程式在寫入文件與搜尋時提供向量；或是 `rest` embedder，由 Meilisearch 呼叫外部嵌入服務（例如託管的模型端點或像 Ollama 的本機伺服器）代你把文字轉成向量。在 rest 的情況下引擎負責轉換；在 userProvided 的情況下，模型及其一致性由你負責。

一致性是微妙的危險。向量只有相對於產生它的模型才有意義。若你用模型版本 A 索引文件，之後用模型版本 B 查詢，向量就活在不同的空間，它們之間的餘弦相似度毫無意義——結果會以看似相關性錯誤、實則為無聲不匹配的方式劣化。這就是為什麼 rest embedder 的設定會釘住特定模型與維度，也是為什麼更換模型意味著要重新嵌入每份文件，也就是完整重建索引。請以對待 schema 變更的同等嚴肅態度對待 embedder 設定。

查詢時你選擇模式。純關鍵字搜尋使用你已熟悉的倒排索引與排序規則。純語意搜尋會嵌入查詢並在向量儲存中找最近鄰。混合搜尋兩者都跑並融合排名，這通常是你想要的：關鍵字比對抓得到確切的產品編號與名稱，語意比對則抓得到字典不認識的改述與同義詞。`hybrid` 參數讓你調整兩者的權重，而回應可以揭露各自貢獻的細節，這在結果看起來不對時極有價值。

成本結構與關鍵字搜尋不同，且在營運上有影響。對外部服務的嵌入呼叫會為索引增加延遲與網路依賴，所以大量匯入會變慢，且嵌入端點不可用時可能失敗。向量搜尋本身使用更多記憶體，因為每份文件都攜帶固定大小的浮點數陣列——768 維的嵌入在開銷之前每份文件約三 KB，規模一大就迅速累積。而且與關鍵字搜尋不同，語意結果較難向使用者解釋，所以帶有可見關鍵字匹配的混合模式，往往是更值得信任的預設。

合理的採用路徑是先從關鍵字搜尋開始，只在你能說出它修復了什麼失敗時才加入向量——例如使用者搜「laptop bag」而目錄寫的是「notebook sleeve」。把 embedder 設定納入版本控制，模型變更時重新嵌入並重建索引，並在一組真實查詢上評估混合模式與純關鍵字，然後才切換預設。向量是針對特定一類召回問題的工具，不是通用的升級。

## Key Takeaway

Vectors in Meilisearch are bound to the embedder that produced them, so changing the model is a full reindex, and hybrid mode is usually the safest way to gain semantic recall without losing explainability.

## Related Concepts
- Hybrid ranking fusion between keyword and vector results
- Reindexing cost when a model changes

## Diagram
```mermaid
flowchart TD
    A[Documents and Query Text] --> B{Embedder Type}
    B -->|userProvided| C[App Supplies Vectors]
    B -->|rest| D[Meilisearch Calls Model]
    C --> E[Vectors Stored In Index]
    D --> E
    E --> F{Search Mode}
    F -->|keyword| G[Inverted Index Ranking]
    F -->|semantic| H[Nearest Neighbour Search]
    F -->|hybrid| I[Fused Rankings]
    G --> I
    H --> I
```
