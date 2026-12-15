---
title: "2026-12-15 - Flask - Learning Point 152"
tags:
  - learning
  - flask
created: 2026-12-15
---

# HTTP Caching Validators on Your Own Endpoints: Writing ETags That Actually Match

## English

Most developers think caching only matters for static files, but any GET route that computes an expensive response can advertise a validator — an ETag (a short opaque token representing a specific version of the representation) or a Last-Modified timestamp — and let the client skip the work next time. The contract is simple: the client sends `If-None-Match: "abc123"`, your view recomputes or looks up the current version token, and if it matches you return an empty body with status 304 Not Modified instead of the full payload. The subtle part is that the comparison must be against the *current* state, so you still have to do the cheap check (a version column, a hash of the row, a max(updated_at)) even when you avoid the expensive serialisation.

A practical pattern in Flask is to separate the validator computation from the rendering. Compute a token from the data that determines the body — for example `hashlib.sha1` over a canonical JSON dump, or simply a database `version` integer — then check `request.if_none_match`. Werkzeug exposes the parsed header as `request.if_none_match`, which behaves like a set of entity tags, so `if etag in request.if_none_match` handles the comma-separated list a browser may send — but the `in` operator matches strong entity tags only. If you also need to honour weak validators (`W/"..."`), use `request.if_none_match.contains_weak(etag)` or `contains_raw(etag)`. Only after the check fails do you build the full response and set `response.set_etag(etag)`.

There are two failure modes worth memorising. First, an ETag that is not derived from the actual bytes of the body is a lie: if the token stays the same while the content changes, clients will serve stale data for as long as the cache lives. Second, strong versus weak validators matter. A weak ETag is prefixed with `W/` and promises only semantic equivalence, not byte equality, which is what you want if your serialiser is not deterministic (dictionary ordering, floating-point formatting, timestamps). Being honest about weakness prevents a cache from being used for byte-range requests it cannot satisfy.

You should also pair validators with `Cache-Control` directives, because a validator without a lifetime still forces a round trip. `Cache-Control: private, max-age=60, must-revalidate` tells intermediaries not to store the response but lets the browser reuse it for a minute, then revalidate. `no-cache` does not mean "do not cache" — it means "cache, but always revalidate before reuse", which is exactly the behaviour an ETag enables. `no-store` is the one that genuinely forbids storing anything, and belongs on responses containing secrets.

Finally, remember that 304 responses must not carry a body, but they should carry the same `ETag`, `Cache-Control`, and `Vary` headers as the 200 would, because caches update their stored metadata from the 304. In Flask, the easiest way to keep them consistent is to build the full response object first, then short-circuit: if the validator matches, delete the body and set `status_code = 304`. That way headers are automatically identical and you cannot forget one.

## 中文

很多開發者以為快取只跟靜態檔案有關，但其實任何需要昂貴計算的 GET 路由都可以提供驗證器（validator）——即 ETag（一個代表該回應版本的不透明短字串）或 Last-Modified 時間戳——讓用戶端下次可以省下工作。契約很簡單：用戶端送出 `If-None-Match: "abc123"`，你的檢視函式重新計算或查詢目前的版本代號，若相符就回傳空 body 與 304 Not Modified，而不是完整內容。微妙之處在於比對必須針對「目前狀態」，所以即使省下了昂貴的序列化，你仍然要做那個便宜的檢查（版本欄位、該列資料的雜湊、max(updated_at)）。

在 Flask 裡一個實用的模式，是把驗證器的計算與渲染分開。先從決定 body 的資料算出代號——例如對正規化的 JSON 做 `hashlib.sha1`，或直接用資料庫的 `version` 整數——然後檢查 `request.if_none_match`。Werkzeug 會把該標頭解析成類似集合的物件，所以 `if etag in request.if_none_match` 可以直接用，並處理瀏覽器可能送出的逗號分隔清單——不過 `in` 運算子只比對強實體標籤。若你也要理會弱驗證器（`W/"..."`），要用 `request.if_none_match.contains_weak(etag)` 或 `contains_raw(etag)`。只有在檢查失敗之後，才建構完整回應並呼叫 `response.set_etag(etag)`。

有兩個失敗模式值得記住。第一，若 ETag 不是由 body 的實際位元組推導而來，那就是說謊：代號不變而內容已變，用戶端就會在快取存活期間一直拿到過期資料。第二，強驗證器與弱驗證器的分別很重要。弱 ETag 以 `W/` 開頭，只承諾語意等價而非位元組相同，當你的序列化不是決定性的（字典順序、浮點格式、時間戳）時就該用弱 ETag。誠實標示「弱」可以避免快取把它拿去滿足它無法滿足的位元組範圍請求。

你還應該把驗證器與 `Cache-Control` 指令配對，因為沒有壽命的驗證器仍然會強迫一次往返。`Cache-Control: private, max-age=60, must-revalidate` 告訴中介快取不要儲存，但允許瀏覽器重複使用一分鐘，之後再驗證。`no-cache` 不是「不要快取」，而是「可以快取，但每次重用前必須驗證」，這正是 ETag 提供的行為。真正禁止儲存任何東西的是 `no-store`，它應該用在含有機密的回應上。

最後，記得 304 回應不得帶 body，但它應該帶著與 200 相同的 `ETag`、`Cache-Control` 與 `Vary` 標頭，因為快取會用 304 更新自己儲存的中介資料。在 Flask 裡保持一致的簡單做法是先建好完整回應物件，再短路：若驗證器相符，就清空 body 並設 `status_code = 304`。這樣標頭自動完全相同，你也不可能漏掉任何一個。

## Key Takeaway

An ETag is only trustworthy when it is derived from the actual body you would have sent, and 304 responses must echo the same metadata headers as the 200 they replace.

## Related Concepts
- Conditional GET semantics
- Cache-Control directives

## Diagram
```mermaid
flowchart TD
    A[Client GET request] --> B[Check If None Match header]
    B --> C[Compute current version token]
    C --> D{Token matches}
    D -->|yes| E[Return 304 empty body]
    D -->|no| F[Build full response]
    F --> G[Set ETag on response]
    G --> H[Send payload to client]
```
