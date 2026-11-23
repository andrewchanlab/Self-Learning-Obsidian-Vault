---
title: "2026-11-23 - Flask - Learning Point 86"
tags:
  - learning
  - flask
created: 2026-11-23
---

# Static and Template Folder Discovery: How Flask Finds Your Files

## English

When you write `Flask(__name__)`, you are doing more than naming the app object. Flask uses that import name to locate the module on disk, then derives default paths for the `static` and `templates` folders relative to the module's root path. This is why a single-file app that lives in `myapp.py` looks for `./templates` and `./static` next to it, while a package layout like `myapp/__init__.py` looks inside the package directory. The constructor exposes `static_folder`, `static_url_path`, and `template_folder` arguments so you can override these defaults, but the underlying rule is simple: Flask resolves paths relative to the root_path it derives from the import name.

That derivation matters because it is easy to break silently. If you launch `flask run` from a different working directory, or if you install your app as a package and the module is imported from site-packages, the root_path shifts and Flask may not find your templates. The symptom is a TemplateNotFound error that looks mysterious because the file clearly exists — just not where Flask is looking. A common fix is to pass `template_folder` explicitly using `os.path.join(os.path.dirname(__file__), 'templates')`, or to use an application factory that knows its own package path.

Static files follow the same discovery logic but have an extra knobs: `static_url_path` controls the URL prefix (default `/static`), and `static_folder` can be set to `None` to disable static serving entirely — useful when a CDN or Nginx serves assets. The `url_for('static', filename='css/site.css')` helper then produces the right URL. Note that in Flask 2.0+ the `static_folder` can be an absolute path, which sidesteps the root_path problem when assets live outside the package.

One detail trips people up: `template_folder` is a single path, not a list. Flask's own constructor takes one directory, and it builds a Jinja `FileSystemLoader` for that one directory; the multi-folder search path that Jinja2 supports comes from registering additional blueprints or loaders, not from passing a list to `template_folder`. This is how extensions like Flask-Admin inject their own templates without clobbering yours — they add a folder to the search path through the blueprint mechanism. Understanding this lets you override an extension's template by creating a file with the same relative name in your own templates directory.

A practical habit: print `app.root_path`, `app.template_folder`, and `app.static_folder` at startup during development. When a deployment suddenly can't find a template, those three values usually explain why in seconds. Treat folder discovery as configuration, not magic — it is derived, predictable, and overridable, and knowing the derivation saves hours of confusion.

## 中文

當你寫 `Flask(__name__)` 時，你不只是在為 app 物件命名。Flask 會用那個 import 名稱在磁碟上定位模組，然後根據模組的 root path 推匯出 `static` 與 `templates` 資料夾的預設路徑。這就是為什麼單檔應用 `myapp.py` 會在它旁邊找 `./templates` 和 `./static`，而像 `myapp/__init__.py` 這種套件佈局則會在套件目錄內尋找。建構子提供 `static_folder`、`static_url_path` 與 `template_folder` 引數讓你覆寫預設值，但底層規則很簡單：Flask 根據 import 名稱推匯出的 root_path 來解析路徑。

這個推導之所以重要，是因為它很容易在無聲無息中壞掉。如果你從不同的工作目錄啟動 `flask run`，或者你的 app 被安裝成套件、模組從 site-packages 被 import，root_path 就會改變，Flask 可能找不到你的模板。症狀是一個看起來很神秘的 TemplateNotFound 錯誤，因為檔案明明存在——只是不在 Flask 找的地方。常見的修法是明確傳入 `template_folder`，用 `os.path.join(os.path.dirname(__file__), 'templates')`，或者使用一個知道自己套件路徑的 application factory。

靜態檔案遵循同樣的探索邏輯，但多了幾個旋鈕：`static_url_path` 控制 URL 字首（預設 `/static`），而 `static_folder` 可以設成 `None` 來完全關閉靜態服務——當你改用 CDN 或 Nginx 提供資源時很有用。`url_for('static', filename='css/site.css')` 輔助函式會產生正確的 URL。注意在 Flask 2.0+ 中，`static_folder` 可以是絕對路徑，這在資源放在套件外時能繞過 root_path 的問題。

有一個細節好多人會中招：`template_folder` 係單一路徑，唔係列表。Flask 自己的建構子只接受一個目錄，並且只為嗰一個目錄建立 Jinja `FileSystemLoader`；Jinja2 本身支援嘅多資料夾搜尋路徑，要靠註冊額外的 blueprint 或 loader 嚟做到，而唔係向 `template_folder` 傳一個列表。Flask-Admin 呢類擴充套件能注入自己嘅模板而唔會覆蓋你嘅模板，正係因為佢哋係透過 blueprint 機制將資料夾加入搜尋路徑。理解呢一點，你就可以喺自己嘅 templates 目錄中建立同名嘅相對檔案嚟覆寫擴充套件嘅模板。

一個實用習慣：在開發時於啟動階段印出 `app.root_path`、`app.template_folder` 與 `app.static_folder`。當部署突然找不到模板時，這三個值通常幾秒內就能解釋原因。把資料夾探索當成設定，而不是魔法——它是可推導、可預測、可覆寫的，而瞭解推導過程能省下好幾小時的困惑。

## Key Takeaway

Flask derives its default template and static paths from the import name passed to the constructor, so knowing how root_path is computed and how to override it prevents silent TemplateNotFound failures in packaged or relocated apps.

## Related Concepts
- Application factories
- Jinja2 template loading

## Diagram
```mermaid
flowchart TD
    A[Flask name argument] --> B[Resolve import name to module on disk]
    B --> C[Derive root path]
    C --> D[Default static folder]
    C --> E[Default templates folder]
    D --> F[Override static folder or url path]
    E --> G[Override template folder]
    F --> H[url_for static builds URL]
    G --> I[Template loader searches folder]
```
