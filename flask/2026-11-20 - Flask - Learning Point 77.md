---
title: "2026-11-20 - Flask - Learning Point 77"
tags:
  - learning
  - flask
created: 2026-11-20
---

# Host Matching, Subdomains, and the SERVER_NAME Trap

## English

Flask's router can match on more than the path. Every URL rule also carries a host component, and Werkzeug's Map compares the request's Host header against it. By default the host part is empty, meaning any host matches — which is why a single app happily answers to localhost, 127.0.0.1, and whatever domain your reverse proxy forwards. You can tighten this by passing subdomain= to a route and enabling subdomain matching with `app.subdomain_matching = True`; the app's SERVER_NAME config value then becomes the base domain those subdomains hang off. A rule with subdomain='api' on an app configured with SERVER_NAME='example.com' and subdomain matching enabled will only match requests whose Host header is api.example.com. Subdomain matching is off by default, and setting SERVER_NAME does not turn it on by itself.

This is powerful for multi-tenant layouts where admin.example.com and www.example.com should hit different code, but it is also a classic source of confusion. The Host header is client-controlled. Anyone can send a request with Host: anything-you-like, and if your app trusts that value to build redirects or absolute URLs, you get host header injection — a vulnerability class that lets attackers poison password-reset links or cache entries. Flask's url_for(..., _external=True) builds absolute URLs from the request's host unless SERVER_NAME pins it, so an attacker-supplied Host can leak into emails and redirects.

Setting SERVER_NAME has side effects that surprise people. In older Flask versions it constrained which hosts the development server would answer on and influenced subdomain matching; in modern Flask it is used mainly for external URL generation. Since Flask 2.3, `SESSION_COOKIE_DOMAIN` no longer falls back to SERVER_NAME — you have to set it explicitly — and since Flask 3.1, setting SERVER_NAME no longer restricts requests to that domain, so host allow-listing now belongs in `TRUSTED_HOSTS` / `Request.trusted_hosts`. If you set SERVER_NAME to the wrong value, url_for(_external=True) produces links to a domain that does not exist in your environment. This is why many teams leave SERVER_NAME unset in development and set it explicitly only in production behind a known proxy.

The practical rule: treat the Host header as untrusted input. Behind a reverse proxy, configure the proxy to overwrite Host with the canonical value rather than forwarding the client's, or use ProxyFix carefully so that Flask sees the host you intended. Validate redirect targets against an allowlist instead of echoing request.host or request.url into a Location header. And if you use subdomains for routing, write an integration test that sends a request with a spoofed Host header and asserts you get a 404 or 400, not a redirect to the attacker's domain.

Subdomain routing is genuinely useful, but it is a routing decision made on data the client controls. Treat it the way you would treat a query parameter: convenient, expressive, and never trusted for anything security-relevant without a check.

## 中文

Flask 的路由器不只在路徑上做匹配。每一條 URL 規則其實都帶有一個 host 部分，Werkzeug 的 Map 會拿請求的 Host 標頭去比對。預設情況下 host 部分是空的，代表任何 host 都匹配——這就是為什麼同一個應用程式可以同時回應 localhost、127.0.0.1，以及你的反向代理轉發過來的任何網域。你可以透過在路由上傳入 subdomain= 並設定 `app.subdomain_matching = True` 來收緊這個行為，應用程式的 SERVER_NAME 設定值就成為這些子網域所依附的基礎網域。在 SERVER_NAME='example.com' 且開啟子網域匹配的應用程式上，帶有 subdomain='api' 的規則只會匹配 Host 標頭為 api.example.com 的請求。子網域匹配預設是關閉的，單靠設定 SERVER_NAME 並不會自動開啟。

這對多租戶佈局很有用，例如 admin.example.com 和 www.example.com 應該打到不同的程式碼；但它也是經典的困惑來源。Host 標頭是由客戶端控制的。任何人都可以送出帶有 Host: 你想要的任何值 的請求，而如果你的應用程式信任這個值來組出重導向或絕對 URL，就會產生 host header injection——這是一類漏洞，讓攻擊者可以汙染密碼重設連結或快取項目。Flask 的 url_for(..., _external=True) 會用請求的 host 來組絕對 URL，除非 SERVER_NAME 把它釘死，所以攻擊者提供的 Host 可能滲進電郵和重導向之中。

設定 SERVER_NAME 有一些令人意外的副作用。在較舊的 Flask 版本中，它會限制開發伺服器回應哪些 host，並影響子網域匹配；在現代 Flask 中，它主要用於產生外部 URL。自 Flask 2.3 起，`SESSION_COOKIE_DOMAIN` 不再回退到 SERVER_NAME，你必須明確設定；而自 Flask 3.1 起，設定 SERVER_NAME 亦不再限制請求只能來自該網域，主機白名單改由 `TRUSTED_HOSTS` / `Request.trusted_hosts` 負責。如果你把 SERVER_NAME 設成錯誤的值，url_for(_external=True) 會產生指向你環境中不存在的網域的連結。這就是為什麼許多團隊在開發時不設 SERVER_NAME，只在生產環境、位於已知代理之後時才明確設定。

實務上的原則：把 Host 標頭當成不可信的輸入。在反向代理後面，設定代理以標準值覆寫 Host，而不是轉發客戶端的值；或者小心使用 ProxyFix，讓 Flask 看到你想要的 host。驗證重導向目標時要用允許清單，而不是把 request.host 或 request.url 原封不動塞進 Location 標頭。如果你用子網域來路由，寫一個整合測試，送出帶有偽造 Host 標頭的請求，並斷言你會拿到 404 或 400，而不是重導向到攻擊者的網域。

子網域路由確實有用，但它是根據客戶端控制的資料所做的路由決策。把它當成查詢參數來對待：方便、有表達力，而且在任何與安全相關的地方，沒有經過檢查就絕不信任。

## Key Takeaway

Subdomain routing is decided by the client-supplied Host header, so pin SERVER_NAME in production, overwrite Host at the proxy, and never echo request.host into redirects.

## Related Concepts
- Host header injection
- ProxyFix and trusted proxies

## Diagram
```mermaid
flowchart TD
    A[Request arrives] --> B[Read Host header]
    B --> C[Router matches rule host]
    C --> D{Host matches rule}
    D -->|yes| E[Route handler runs]
    D -->|no| F[No match 404]
    B --> G[SERVER_NAME set]
    G --> H[External URLs pinned]
    B --> I[Untrusted Host injection]
```
