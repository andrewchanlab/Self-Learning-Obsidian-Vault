---
title: "2026-12-15 - Flask - Learning Point 154"
tags:
  - learning
  - flask
created: 2026-12-15
---

# Content Security Policy as an Application Concern: Nonces, Template Escaping, and the Third-Party Script Problem

## English

Content Security Policy (CSP) is an HTTP response header that tells the browser which sources of script, style, image, and connection are allowed, and it is the strongest practical defence against cross-site scripting (XSS) — the class of bug where attacker-controlled text ends up executing as code in your page. Flask's Jinja2 autoescaping already stops the most common form (injected HTML markup from unescaped variables), but autoescaping cannot help with inline `<script>` blocks, inline `onclick` attributes, or a script you deliberately load from a CDN that later gets compromised. CSP is the second layer that covers those.

The header is a semicolon-separated list of directives, for example `default-src 'self'; script-src 'self' 'nonce-abc123'; object-src 'none'; base-uri 'self'`. `default-src` is the fallback only for the fetch directives you do not specify (`script-src`, `style-src`, `worker-src`, `connect-src`, `manifest-src`, `object-src`, `frame-src`, `media-src`, `font-src`, `img-src`); navigation directives such as `base-uri`, `form-action`, `frame-ancestors` and `sandbox` have no fallback and must be set explicitly; `script-src` governs JavaScript; `object-src 'none'` blocks legacy plugin content; `base-uri` stops an injected `<base>` tag from redirecting your relative URLs. The `'self'` keyword means the same origin as the document. Anything not listed is blocked, which is why a strict policy initially breaks half your page and you discover, painfully, every third-party resource you actually depend on.

The interesting part in Flask is the nonce. A nonce is a random value generated per response, embedded both in the header (`'nonce-<value>'`) and in the `nonce` attribute of each inline script tag you legitimately want to run. Because the value changes every response, an attacker who injects markup cannot guess it. Generating it is a few lines: `secrets.token_urlsafe(16)` in a `before_request` hook, stored on `g`, then injected into the header in an `after_request` hook and passed into the template as a context variable. The context processor is the natural place to expose it so every template can write `<script nonce="{{ csp_nonce }}">`.

Two design pressures make this harder than it looks. First, many template engines and third-party widgets emit inline styles and scripts you did not write; `'unsafe-inline'` is the escape hatch, but it defeats most of the protection for that directive, so prefer nonces or hashes (a `'sha256-...'` entry matching the exact script content) and reserve `'unsafe-inline'` for style-src only if you must. Second, report-only mode is your friend: `Content-Security-Policy-Report-Only` sends the header but only reports violations to a `report-uri` endpoint instead of blocking, so you can roll out a strict policy, watch the reports, and fix the resources you forgot before enforcing.

Finally, CSP is not a substitute for output encoding. It limits the blast radius of an injection but does not prevent injection; a policy that allows `'self'` scripts still lets an attacker load your own vulnerable script. Treat it as defence in depth alongside autoescaping, careful use of `|safe`, and validating any URL you put into an `href` or `src`. And remember that CSP headers must be present on every HTML response, including error pages — a 404 page rendered from a template is just as much an attack surface as your home page.

## 中文

內容安全政策（CSP）是一個 HTTP 回應標頭，告訴瀏覽器哪些來源的指令碼、樣式、圖片與連線是允許的，它是對抗跨站指令碼（XSS）最強的實務防線——XSS 指的是攻擊者控制的文字最後在你的頁面中當成程式碼執行的那類漏洞。Flask 的 Jinja2 自動跳脫已經擋下最常見的形式（未跳脫變數注入的 HTML 標記），但自動跳脫幫不上內嵌的 `<script>` 區塊、內嵌的 `onclick` 屬性，或你刻意從 CDN 載入、日後卻被入侵的指令碼。CSP 就是涵蓋這些的第二層。

這個標頭是以分號分隔的指令清單，例如 `default-src 'self'; script-src 'self' 'nonce-abc123'; object-src 'none'; base-uri 'self'`。`default-src` 只是你未指定的 fetch 類指令（`script-src`、`style-src`、`worker-src`、`connect-src`、`manifest-src`、`object-src`、`frame-src`、`media-src`、`font-src`、`img-src`）的後備；導覽類指令如 `base-uri`、`form-action`、`frame-ancestors` 與 `sandbox` 並沒有後備，必須明確設定；`script-src` 管 JavaScript；`object-src 'none'` 阻擋舊式外掛內容；`base-uri` 防止被注入的 `<base>` 標籤把你所有相對 URL 轉向。關鍵字 `'self'` 表示與文件同源。沒列出的都會被封鎖，這就是為什麼嚴格政策一開始會弄壞你半個頁面，讓你痛苦地逐一發現自己真正依賴的第三方資源。

在 Flask 裡有趣的部分是 nonce。nonce 是每次回應隨機產生的值，同時嵌入標頭（`'nonce-<value>'`）與每個你想讓它執行的內嵌 script 標籤的 `nonce` 屬性中。因為這個值每次回應都不同，注入標記的攻擊者無法猜到它。產生它只需幾行：在 `before_request` 勾子裡用 `secrets.token_urlsafe(16)` 並存到 `g`，再於 `after_request` 勾子注入標頭，並以 context 變數傳進模板。context processor 是暴露它的自然位置，讓每個模板都能寫 `<script nonce="{{ csp_nonce }}">`。

有兩股設計壓力讓這件事比看起來更難。第一，許多模板引擎與第三方小工具會發出你沒寫的內嵌樣式與指令碼；`'unsafe-inline'` 是逃生門，但對該指令而言它廢掉了大部分保護，所以優先使用 nonce 或雜湊（`'sha256-...'` 項目，與指令碼內容完全相符），只有在不得已時才對 style-src 保留 `'unsafe-inline'`。第二，只報告模式是你的朋友：`Content-Security-Policy-Report-Only` 會送出標頭但只把違規回報到 `report-uri` 端點而不阻擋，讓你可以先推出嚴格政策、觀察報告、修好忘記的資源，再正式強制執行。

最後，CSP 不能取代輸出編碼。它縮小注入的爆炸半徑，但不會阻止注入；一個允許 `'self'` 指令碼的政策，仍然允許攻擊者載入你自己有漏洞的指令碼。把它當成縱深防禦的一層，與自動跳脫、謹慎使用 `|safe`，以及驗證你放進 `href` 或 `src` 的任何 URL 並用。也要記得 CSP 標頭必須出現在每個 HTML 回應上，包括錯誤頁面——由模板渲染的 404 頁面，與你的首頁一樣是攻擊面。

## Key Takeaway

CSP is defence in depth layered on top of output escaping: per-response nonces protect legitimate inline scripts, and report-only mode is how you adopt a strict policy without breaking production.

## Related Concepts
- Jinja2 autoescaping
- Browser same-origin policy

## Diagram
```mermaid
flowchart TD
    A[Request arrives] --> B[before request hook generates nonce]
    B --> C[Store nonce on g]
    C --> D[Render template with nonce variable]
    D --> E[after request hook builds CSP header]
    E --> F[Header allows script with nonce]
    F --> G[Browser runs inline script matching nonce]
    F --> H[Browser blocks injected script without nonce]
```
