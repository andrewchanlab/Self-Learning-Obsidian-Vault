---
title: "2026-11-21 - Flask - Learning Point 80"
tags:
  - learning
  - flask
created: 2026-11-21
---

# Template Autoescaping: Why Jinja2 Escapes by Default in Flask and Where the Holes Are

## English

Autoescaping is the feature that turns a variable like {{ user_comment }} into HTML-safe text before it reaches the browser. In Flask, Jinja2 is configured with autoescape enabled for .html, .htm, .xml, and .xhtml templates, so any value rendered through {{ }} gets its &, <, >, ', and " characters converted into entities. That single default is the main reason a Flask app is not trivially vulnerable to reflected cross-site scripting (XSS) — the browser sees the injected markup as inert text, not as tags. The escape happens at render time, on the string form of the value, so passing a Python string containing a script tag into a template does not execute it.

The escape hatch is the |safe filter, or the Markup class from markupsafe. Marking a value safe tells Jinja2 'do not escape this, I promise it is already correct HTML.' That promise is where nearly every Flask XSS bug lives. A common pattern is building an HTML snippet in Python — say a link with a user-supplied URL — and passing it through |safe so it renders. If the URL is javascript:alert(1) or contains a quote that breaks out of an attribute, the promise is false and the page is compromised. The safe filter is not a formatting convenience; it is a security boundary you are manually crossing.

A subtler trap is the order of operations. Autoescaping only applies to values rendered through {{ }}. If you build HTML by string concatenation in Python and return it from a view as a plain string, Jinja2 never sees it, so nothing is escaped. Similarly, values inserted into a template through {% set %} are still escaped when output, but values passed into JavaScript blocks inside <script> tags are not protected in a useful way — HTML escaping does not stop a string from breaking out of a JavaScript context. Context matters: HTML escaping is right for HTML bodies and attribute values, wrong for JS, CSS, and URLs.

Attribute contexts deserve special attention. Jinja2 escapes quotes, so {{ value }} inside a double-quoted attribute is generally safe from breaking out. But an unquoted attribute or an attribute that expects a URL scheme (href, src) can still be abused: escaping does not validate that a URL is http or https. For those, you need a scheme allowlist, not an escape. Likewise, inline style attributes and event handlers are places where escaping alone cannot save you.

When you genuinely need to insert trusted HTML — a CMS body, a Markdown rendering — reach for a sanitizer such as Bleach or a dedicated Markdown library configured to strip dangerous tags, and only then mark the result safe. The mental model: autoescape is a default that protects the common case, and every |safe is a deliberate, auditable decision. Treat it like a raw SQL string — sometimes necessary, always reviewed.

## 中文

自動轉義（autoescaping）係一項功能，會喺變數好似 {{ user_comment }} 送到瀏覽器之前，將佢變成 HTML 安全嘅文字。喺 Flask 入面，Jinja2 對 .html、.htm、.xml 同 .xhtml 範本預設開啟自動轉義，所以任何經 {{ }} 渲染嘅值，佢入面嘅 &、<、>、' 同 " 都會被轉做實體（entities）。呢個預設值正正係 Flask 應用唔會輕易中反射式跨站指令碼（XSS）嘅主因——瀏覽器見到嘅係惰性文字，唔會當成標籤執行。轉義喺渲染時發生，物件係值嘅字串形式，所以將含有 script 標籤嘅 Python 字串傳入範本，都唔會執行。

逃生門係 |safe 過濾器，或者 markupsafe 嘅 Markup 類別。將一個值標記為安全，就等於同 Jinja2 講「唔好轉義呢個，我保證佢已經係正確嘅 HTML」。呢個承諾就係幾乎所有 Flask XSS 漏洞嘅溫床。常見模式係喺 Python 砌一段 HTML——例如一條帶使用者提供 URL 嘅連結——再經 |safe 渲染。如果個 URL 係 javascript:alert(1)，或者含有引號可以跳出屬性，承諾就係假嘅，頁面就淪陷。safe 過濾器唔係格式化方便工具，而係你親手跨越嘅安全邊界。

更陰險嘅陷阱係運算次序。自動轉義只適用於經 {{ }} 渲染嘅值。如果你喺 Python 用字串拼接砌 HTML，再由 view 以純字串回傳，Jinja2 根本見唔到，所以乜都唔會轉義。同樣，經 {% set %} 插入範本嘅值喺輸出時仍然會被轉義，但傳入 <script> 標籤入面 JavaScript 區塊嘅值，就唔會得到有用嘅保護——HTML 轉義阻止唔到字串跳出 JavaScript 語境。語境好重要：HTML 轉義啱用喺 HTML 主體同屬性值，唔啱用喺 JS、CSS 同 URL。

屬性語境值得特別留意。Jinja2 會轉義引號，所以喺雙引號屬性入面嘅 {{ value }} 一般唔會跳出。但冇引號嘅屬性，或者預期 URL scheme 嘅屬性（href、src）仍然可以被濫用：轉義唔會驗證 URL 係咪 http 或 https。呢啲情況你需要 scheme 白名單，唔係轉義。同樣，inline style 屬性同事件處理器，都係單靠轉義救你唔到嘅地方。

當你真係需要插入可信 HTML——例如 CMS 內文、Markdown 渲染結果——就要用 Bleach 之類嘅消毒器，或者設定好剝除危險標籤嘅 Markdown 庫，先再標記為安全。心法係：自動轉義係保護常見情況嘅預設，而每個 |safe 都係一個刻意、可審計嘅決定。當佢好似原始 SQL 字串咁看待——有時必要，但永遠要審查。

## Key Takeaway

Autoescaping protects the common case, but every |safe or Markup call is a manual security decision you must audit, and escaping is only correct for the context it was designed for.

## Related Concepts
- Cross-site scripting
- Jinja2 filters

## Diagram
```mermaid
flowchart TD
    A[User Input] --> B[Python View]
    B --> C[Rendered Through Double Braces]
    C --> D{Autoescape Enabled}
    D -->|yes| E[Escape Ampersand Less Than Greater Than Quotes]
    D -->|no| F[Safe Filter Or Markup]
    E --> G[Browser Shows Inert Text]
    F --> H[Raw HTML Reaches Browser]
```
