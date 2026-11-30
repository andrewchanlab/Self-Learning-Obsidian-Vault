---
title: "2026-12-01 - Flask - Learning Point 100"
tags:
  - learning
  - flask
created: 2026-12-01
---

# Cookies, Domains, and Paths: The Scope Rules That Break Login

## English

Flask's session object is a signed cookie, and set_cookie exposes parameters that most people copy without thinking: domain, path, secure, httponly, samesite, max_age. Each of these controls where the browser will send the cookie back, and each has a failure mode that produces the classic 'login works locally but not in production' bug. The session cookie is signed with SECRET_KEY, so if you rotate the key without a plan, every existing session becomes invalid and every logged-in user is silently logged out. That is a deliberate security property, but it is also an operational landmine.

The domain attribute is the sharpest edge. A cookie with no domain is host-only: the browser sends it only to the exact host that set it. A cookie with domain=.example.com is sent to example.com and every subdomain. If your app is served at app.example.com but a marketing site at www.example.com sets a cookie for .example.com, that cookie travels to your app too. Worse, if you set domain=example.com (without a leading dot) on some browsers, they treat it as host-only; the leading dot is legacy but the behaviour varies. The safe default is to omit domain entirely unless you genuinely need cross-subdomain sharing, and to make sure your app and any sibling services do not collide on cookie names like 'session'.

The path attribute limits which URL paths receive the cookie. Default is /, which is almost always what you want. Setting path=/admin means the cookie is only sent for /admin and below — useful for isolating admin sessions, but easy to get wrong: a cookie set at /admin/login with path=/admin/login will not be sent to /admin/orders. Browsers match path by prefix, so path=/admin matches /admin, /admin/, /admin/x, but not /administrator. If you have ever wondered why a session appears to vanish after a redirect, check whether the redirect target shares the cookie's path prefix.

Secure, HttpOnly, and SameSite are the three flags you should set by default. Secure means the cookie is only sent over HTTPS — set it in production and expect local HTTP testing to lose the session. HttpOnly hides the cookie from JavaScript, which mitigates XSS-based session theft but does not prevent it entirely. SameSite=Lax is the modern default in browsers and blocks most cross-site POSTs while allowing top-level navigations; SameSite=Strict is stronger but breaks inbound links that need the session. SameSite=None requires Secure and is what you need if a third-party site must POST to your app with credentials — a pattern that increasingly requires explicit user consent in modern browsers. The lesson: cookie scope is not a detail, it is the boundary of your authentication model.

## 中文

Flask 的 session 物件是一個簽章過的 cookie，而 set_cookie 暴露的參數大多數人是照抄而不思考：domain、path、secure、httponly、samesite、max_age。每一個都控制瀏覽器之後會把 cookie 送到哪裡，每一個都有失敗模式，會產生經典的「本機登入正常、正式環境卻不行」的 bug。session cookie 用 SECRET_KEY 簽章，所以如果你沒有計畫就輪替金鑰，所有既有 session 都會失效，每個已登入使用者都被默默登出。這是刻意的安全屬性，但也是維運上的地雷。

domain 屬性是最鋒利的一刀。沒有 domain 的 cookie 是 host-only：瀏覽器只會送回給當初設定它的那個主機。帶 domain=.example.com 的 cookie 會送到 example.com 及其所有子網域。若你的應用在 app.example.com，但行銷站 www.example.com 設了一個 .example.com 的 cookie，那個 cookie 也會跑到你的應用。更糟的是，某些瀏覽器把不帶前導點的 domain=example.com 視為 host-only；前導點是歷史遺留，行為因瀏覽器而異。安全的預設是：除非你真的需要跨子網域共享，否則完全省略 domain，並確保你的應用與兄弟服務不要在 'session' 這類名稱上撞名。

path 屬性限制哪些 URL 路徑會收到 cookie。預設是 /，幾乎總是你想要的。設成 path=/admin 表示 cookie 只會送到 /admin 及其下——用來隔離管理員 session 很好用，但很容易搞錯：在 /admin/login 設了 path=/admin/login 的 cookie，不會送到 /admin/orders。瀏覽器用前綴比對路徑，所以 path=/admin 會匹配 /admin、/admin/、/admin/x，但不會匹配 /administrator。如果你曾經疑惑為什麼重新導向後 session 好像消失了，先檢查重新導向的目標是否與 cookie 的 path 前綴相符。

Secure、HttpOnly、SameSite 是三個你應該預設開啟的旗標。Secure 表示 cookie 只透過 HTTPS 傳送——正式環境要開，並預期本機 HTTP 測試會掉 session。HttpOnly 讓 JavaScript 看不到 cookie，可減輕 XSS 造成的 session 竊取，但不能完全阻止。SameSite=Lax 是現代瀏覽器的預設，阻擋大部分跨站 POST，同時允許頂層導覽；SameSite=Strict 更強，但會破壞需要 session 的入站連結。SameSite=None 必須搭配 Secure，當第三方網站需要帶憑證 POST 到你的應用時才需要——而這種模式在現代瀏覽器裡越來越需要使用者明確同意。結論：cookie 的作用域不是細節，它就是你認證模型的邊界。

## Key Takeaway

Cookie domain, path, and SameSite flags define the true boundary of your session, so choose them deliberately rather than copying defaults.

## Related Concepts
- SameSite cookies
- SECRET_KEY rotation

## Diagram
```mermaid
flowchart TD
    A[Flask sets session cookie] --> B[Bundles domain path secure httponly samesite max age]
    B --> C[Browser stores cookie]
    C --> D{Browser decides send back}
    D --> E[Domain check host only vs subdomains]
    D --> F[Path check prefix match]
    E --> G[Cookie sent or dropped]
    F --> G
    G --> H[Login works or fails]
    H --> I[SECRET KEY rotation invalidates sessions]
```
