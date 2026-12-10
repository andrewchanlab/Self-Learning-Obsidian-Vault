---
title: "2026-12-07 - Flask - Learning Point 129"
tags:
  - learning
  - flask
created: 2026-12-07
---

# Instance Folders, Resource Paths, and Where Flask Decides Your Files Live

## English

Every Flask app has a notion of where it lives on disk, and Flask exposes this through `app.root_path` (the directory containing the module that created the app) and `app.instance_path` (a per-deployment directory intended for files that should not be committed to source control — uploaded files, generated caches, a local SQLite database). The instance folder is created lazily by `app.instance_path`'s machinery, and you can override it with the `instance_relative_config=True` flag when constructing the app, which makes `app.config.from_pyfile('config.py')` look inside the instance folder instead of the package root.

The reason this matters is that 'where is my file' is a surprisingly common source of bugs. If you write `open('data.json')` in a view, the path is resolved relative to the process's current working directory — which is wherever you happened to type `flask run`, not where your package lives. The same code can work in development (you run from the project root) and break in production (the WSGI server runs from `/`). The fix is to anchor paths to `app.root_path`: `os.path.join(app.root_path, 'data', 'seed.json')`, or better, use `importlib.resources` for packaged data.

`app.open_resource()` and `app.open_instance_resource()` are the sanctioned helpers. `open_resource('templates/base.html')` opens a file relative to `root_path` and is the mechanism `send_file` uses under the hood when you pass a relative path. `open_instance_resource('uploads/foo.png')` does the same relative to the instance folder. These helpers also handle the case where your package is installed as a zip or wheel, where there is no real filesystem path — an edge case that bites people who deploy with `pip install` from a wheel.

The static and template folders are discovered at app construction time. By default, `static_folder='static'` and `template_folder='templates'`, both relative to `root_path`. You can override them: `Flask(__name__, static_folder='assets', static_url_path='/static')`. The `static_url_path` is what appears in URLs; the `static_folder` is where on disk the files actually live. Changing one without the other is a classic mistake — your HTML references `/static/app.css`, but the files moved, so you get 404s on every asset.

In production, the instance folder is often the only writable location. Container images are read-only; the source tree may be owned by root. Putting the SQLite database, uploaded files, and cache in `instance_path` means your app works whether it runs from a developer's laptop, a Docker container with a read-only root filesystem, or a systemd service with a dedicated user. This is the operational reason the instance folder exists, and it is worth honoring even in prototypes.

## 中文

每個 Flask app 都有一個「它在磁碟上住哪裡」的概念，Flask 透過 `app.root_path`（建立 app 的那個模組所在目錄）與 `app.instance_path`（一個每次部署專屬的目錄，用來放不應進版控的檔案 —— 上傳檔、產生的快取、本機 SQLite 資料庫）來暴露這件事。Instance 資料夾由 `app.instance_path` 的機制延遲建立，你可以在建構 app 時用 `instance_relative_config=True` 覆寫它，這會讓 `app.config.from_pyfile('config.py')` 改為在 instance 資料夾裡找，而不是在套件根目錄。

這件事重要的原因，是「我的檔案在哪」是出乎意料常見的 bug 來源。如果你在 view 裡寫 `open('data.json')`，路徑是相對於行程的當前工作目錄解析 —— 也就是你剛好輸入 `flask run` 的地方，而不是套件所在的地方。同一段程式碼可能在開發時可行（你從專案根目錄執行），在生產環境卻壞掉（WSGI 伺服器從 `/` 執行）。解法是把路徑錨定在 `app.root_path`：`os.path.join(app.root_path, 'data', 'seed.json')`，或者更好，用 `importlib.resources` 處理被打包的資料。

`app.open_resource()` 與 `app.open_instance_resource()` 是官方認可的輔助函式。`open_resource('templates/base.html')` 會相對於 `root_path` 開啟檔案，也是 `send_file` 在你傳入相對路徑時底層使用的機制。`open_instance_resource('uploads/foo.png')` 則相對於 instance 資料夾做同樣的事。這些輔助函式也處理了套件被安裝成 zip 或 wheel、根本沒有真實檔案系統路徑的情況 —— 這個邊角案例會咬到用 `pip install` 從 wheel 部署的人。

Static 與 template 資料夾在 app 建構時被發現。預設是 `static_folder='static'` 與 `template_folder='templates'`，兩者都相對於 `root_path`。你可以覆寫：`Flask(__name__, static_folder='assets', static_url_path='/static')`。`static_url_path` 是出現在 URL 裡的部分；`static_folder` 是檔案在磁碟上實際所在。只改其中一個是經典錯誤 —— 你的 HTML 引用 `/static/app.css`，但檔案搬了，於是每個 asset 都 404。

在生產環境，instance 資料夾常常是唯一可寫的位置。容器映像檔是唯讀的；原始碼樹可能屬於 root。把 SQLite 資料庫、上傳檔、快取放進 `instance_path`，意味著你的 app 不管是在開發者的筆電、根檔案系統唯讀的 Docker 容器、還是由專屬使用者執行的 systemd 服務上跑，都能運作。這就是 instance 資料夾存在的維運理由，即使在原型階段也值得遵守。

## Key Takeaway

Anchor every file path to app.root_path or app.instance_path — relative paths resolve against the process's working directory, which differs between your laptop and production.

## Related Concepts
- importlib.resources for packaged data
- Static and template folder configuration

## Diagram
```mermaid
flowchart TD
    A[App creation] --> B[root path]
    A --> C[instance path]
    C --> D[instance relative config]
    D --> E[config from pyfile]
    B --> F[open resource]
    C --> G[open instance resource]
    F --> H[file opened safely]
    G --> H
```
