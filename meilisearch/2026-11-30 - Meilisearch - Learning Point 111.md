---
title: "2026-11-30 - Meilisearch - Learning Point 111"
tags:
  - learning
  - meilisearch
created: 2026-11-30
---

# Tenant Tokens: Handing Scoped Search Keys to Browsers Without Exposing the Master Key

## English

The moment search runs in a browser, your API key is in enemy territory. A search-only key embedded in front-end JavaScript can be read by anyone who opens developer tools, and if that key grants access to every index and every document, a competitor can enumerate your catalogue. Meilisearch's answer is the tenant token: a short-lived, derived key that is cryptographically signed by a parent key and carries a hard-coded filter expression that the server enforces on every query made with it. The client never sees the parent key; the server never trusts the client's filters.

The mechanics matter. You generate a tenant token by taking an existing API key (which must have the search action and access to the relevant indexes) and combining it with a payload: an expiry timestamp and a set of search rules, most importantly a filter. The result is a token that looks like an opaque string. When a request arrives with that token, Meilisearch verifies the signature, checks the expiry, and then forcibly ANDs the embedded filter onto whatever filter the client sent. So if the token says `tenant_id = 42`, a client that sends `filter=tenant_id = 99` gets an empty result set, not someone else's data. The client can narrow the scope but never widen it.

This design has a pleasant consequence: you can ship a single front-end build to all customers. The server-side code that mints tokens decides which tenant each user belongs to, and the browser merely holds a token that expires in, say, an hour. If the token leaks, the blast radius is one tenant's searchable data for the remaining lifetime of the token. You should still keep the expiry short and mint tokens per session, because there is no revocation list — a leaked token is valid until it expires.

There are constraints worth knowing before you design around this. The embedded filter must reference filterable attributes; if the field is not declared filterable in the index settings, the token will not work as intended. Tenant tokens are for search, not for writes — they cannot add documents. And the filter is a single expression, so multi-tenant schemes usually rely on one field (a tenant identifier) present on every document, which in turn pushes you toward a denormalised document shape where each record knows exactly who may see it. That is a data-modelling decision as much as a security one.

A common architecture combines tenant tokens with a thin backend: the browser asks your server for a token, your server authenticates the user, looks up their tenant, mints a token with the right filter and a short expiry, and returns it. The browser then talks directly to Meilisearch for every keystroke, which is exactly the low-latency path you wanted. You get the performance of direct search without handing out a key that can read the whole index. The pattern is essentially capability-based security: the token is a capability, scoped in time and in data, and the server is the only thing that can mint one.

## 中文

搜尋一旦在瀏覽器中執行，你的 API key 就身處敵境。嵌在前端 JavaScript 裡的 search-only key，任何打開開發者工具的人都能讀到；若該 key 能存取每個索引和每份文件，競爭對手就能枚舉你的整個目錄。Meilisearch 的答案是 tenant token：一種短命的衍生 key，由父 key 以密碼學方式簽署，並攜帶一段寫死的過濾表達式，伺服器會對使用它的每個查詢強制執行。客戶端從不見父 key；伺服器從不信任客戶端送來的過濾條件。

機制本身很重要。你以一個既有的 API key（必須具備 search 動作並能存取相關索引）結合一份 payload 來產生 tenant token：一個到期時間戳和一組搜尋規則，最重要的是 filter。結果是一個看起來不透明的字串。當帶有該 token 的請求抵達時，Meilisearch 驗證簽章、檢查到期，然後強制把內嵌的 filter 以 AND 疊加到客戶端送來的任何 filter 上。所以若 token 寫著 `tenant_id = 42`，而客戶端送出 `filter=tenant_id = 99`，它會得到空結果集，而不是別人的資料。客戶端可以收窄範圍，但永遠無法放寬。

這個設計有個令人愉快的後果：你可以把同一份前端建置發佈給所有客戶。在伺服器端鑄造 token 的程式碼決定每位使用者屬於哪個租戶，瀏覽器只持有一個例如一小時後到期的 token。若 token 洩漏，爆炸半徑就是單一租戶在 token 剩餘壽命內的可搜尋資料。你仍應把到期時間設短並按工作階段鑄造 token，因為並沒有撤銷清單——洩漏的 token 在到期前一直有效。

在圍繞此設計之前，有幾項限制值得知道。內嵌的 filter 必須引用可過濾屬性；若該欄位未在索引設定中宣告為 filterable，token 就不會如預期運作。Tenant token 用於搜尋而非寫入——它們不能新增文件。而且 filter 是單一表達式，所以多租戶方案通常依賴每份文件都有的單一欄位（租戶識別碼），這又把你推向去正規化的文件形狀，讓每筆記錄都清楚知道誰可以看見它。這既是安全決策，也是資料建模決策。

常見架構把 tenant token 與一層薄後端結合：瀏覽器向你的伺服器索取 token，伺服器驗證使用者、查出其租戶、鑄造帶正確 filter 與短到期的 token 並回傳。接著瀏覽器在每次按鍵時直接與 Meilisearch 通訊，那正是你想要的低延遲路徑。你得到直接搜尋的效能，又不必發出一把能讀取整個索引的 key。這個模式本質上是以能力為基礎的安全：token 就是一種能力，在時間與資料上受限，而伺服器是唯一能鑄造它的東西。

## Key Takeaway

Tenant tokens let browsers query Meilisearch directly by embedding a server-signed, time-limited filter that the engine enforces, so clients can narrow scope but never widen it.

## Related Concepts
- API key actions and index-level permissions
- Filterable attributes as a security boundary

## Diagram
```mermaid
flowchart TD
    A[Backend holds parent key] --> B[Mint tenant token]
    B --> C[Embed expiry and filter]
    C --> D[Send token to browser]
    D --> E[Client sends query with token]
    E --> F[Server verifies signature and expiry]
    F --> G[Server ANDs embedded filter]
    G --> H[Return only tenant scoped results]
```
