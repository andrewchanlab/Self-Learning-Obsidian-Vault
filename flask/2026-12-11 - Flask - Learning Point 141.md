---
title: "2026-12-11 - Flask - Learning Point 141"
tags:
  - learning
  - flask
created: 2026-12-11
---

# Trailing-Slash Rules and the Redirect You Did Not Ask For

## English

Flask's URL rules treat a trailing slash as a meaningful character, not decoration. A rule written as `/users/` matches `/users/` and also redirects `/users` to `/users/` with a 308 Permanent Redirect. A rule written as `/users` matches only `/users` and returns 404 for `/users/`. This asymmetry is deliberate and is inherited from Werkzeug's routing, but it surprises almost everyone the first time it appears in a log.

The reasoning is about hierarchy. A trailing slash conventionally signals a directory or a collection, while no slash signals a leaf resource. So `/articles/` says "this is the collection of articles," and `/articles/42` says "this is one article." Flask encodes that convention: if you declare the collection with a slash, a client that forgets the slash gets redirected to the canonical form rather than a 404. If you declare a leaf without a slash and a client adds one, Flask does not redirect — it treats the extra slash as a different, nonexistent URL.

The redirect is not a 301 (Moved Permanently) but a 308 (Permanent Redirect). The difference matters: a 301 historically allowed clients to change the request method, so a POST to a 301 target might arrive as a GET. A 308 explicitly preserves the method and body, so a POST to `/users` redirected to `/users/` still arrives as a POST with its body intact. This is why Flask chose 308 — it makes the redirect safe for non-idempotent requests. Older versions used 308 as well once the behavior was standardized; if you see 301 in old tutorials, it is stale.

There are practical consequences. First, if you build URLs with `url_for`, you never hit the redirect, because `url_for` always produces the canonical form. The redirect only bites clients that hardcode URLs or that construct them from user input. Second, behind a reverse proxy that strips or adds slashes, the redirect can produce a loop: the proxy rewrites `/users/` to `/users`, Flask redirects back to `/users/`, and the client spins. The fix is to make the proxy and Flask agree on the canonical form. Third, the redirect is a full round trip — the client makes two requests — so on high-traffic endpoints the cost is real.

A good default is to declare collections with a trailing slash and leaf resources without one, and to be consistent across the whole app. If you find yourself fighting the redirect, check whether the rule and the client agree on the canonical URL. And if you are debugging a mysterious 404 on a URL that looks correct, check the slash first — it is the most common cause.

## 中文

Flask 的 URL 規則把結尾斜線當成有意義的字元，而不是裝飾。寫成 `/users/` 的規則會匹配 `/users/`，也會把 `/users` 以 308 Permanent Redirect 重新導向到 `/users/`。寫成 `/users` 的規則只匹配 `/users`，對 `/users/` 回傳 404。這個不對稱是刻意的，繼承自 Werkzeug 的路由，但它第一次出現在 log 裡時幾乎讓所有人都嚇一跳。

背後的理由跟階層有關。結尾斜線慣例上代表目錄或集合，沒有斜線則代表葉節點資源。所以 `/articles/` 說「這是文章的集合」，而 `/articles/42` 說「這是一篇文章」。Flask 把這個慣例編碼進去：如果你用斜線宣告集合，忘記加斜線的使用者端會被重新導向到標準形式，而不是得到 404。如果你不用斜線宣告葉節點，而使用者端多加了斜線，Flask 不會重新導向——它把多出來的斜線當成另一個不存在的 URL。

這個重新導向不是 301（Moved Permanently）而是 308（Permanent Redirect）。差別很重要：301 在歷史上允許使用者端改變請求方法，所以對 301 目標發 POST 可能變成 GET 抵達。308 明確保留方法和 body，所以對 `/users` 發的 POST 被導向 `/users/` 後仍然是帶著完整 body 的 POST。這就是 Flask 選擇 308 的原因——它讓重新導向對非冪等請求也安全。較舊的版本在行為標準化後也用 308；如果你在舊教學裡看到 301，那是過時的。

實務上有幾個後果。第一，如果你用 `url_for` 建 URL，你永遠不會碰到這個重新導向，因為 `url_for` 總是產生標準形式。重新導向只會咬那些硬編碼 URL 或從使用者輸入拼 URL 的使用者端。第二，在會剝除或加上斜線的反向代理後面，重新導向可能造成迴圈：代理把 `/users/` 改寫成 `/users`，Flask 又導回 `/users/`，使用者端就轉不停。解法是讓代理和 Flask 對標準形式達成一致。第三，重新導向是完整的來回——使用者端要發兩次請求——所以在高流量端點上成本是真實的。

好的預設是用結尾斜線宣告集合、不用斜線宣告葉節點資源，並在整個 app 保持一致。如果你發現自己在跟這個重新導向搏鬥，檢查規則和使用者端是否對標準 URL 有共識。如果你在一個看起來正確的 URL 上除錯神秘的 404，先檢查斜線——它是最常見的原因。

## Key Takeaway

A trailing slash in a Flask rule is a routing decision: collections get one and redirect their slashless form with a 308, leaves do not and 404 on the extra slash.

## Related Concepts
- Werkzeug routing rules and matching
- HTTP redirect status codes

## Diagram
```mermaid
flowchart TD
    A[Client requests URL] --> B{Rule declared with slash}
    B -->|yes| C[Matches canonical URL]
    B -->|no| D{Rule declared without slash}
    D -->|yes| E[Matches leaf URL only]
    C --> F[Request without slash]
    F --> G[308 Permanent Redirect]
    G --> H[Method and body preserved]
    E --> I[Request with slash returns 404]
```
