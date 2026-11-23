---
title: "2026-11-23 - Flask - Learning Point 88"
tags:
  - learning
  - flask
created: 2026-11-23
---

# Reading Flask's Changelog: Version Differences That Break Assumptions

## English

Flask's API surface looks stable, but several behaviors changed between major versions in ways that quietly break code copied from older tutorials. The biggest was the removal of the `flask.ext` namespace: in Flask 0.11 through 0.12, extensions were imported as `from flask.ext.sqlalchemy import SQLAlchemy`, and Flask 1.0 removed that shim in favor of direct imports like `from flask_sqlalchemy import SQLAlchemy`. Code that still uses `flask.ext` fails at import time on modern Flask. If you are reading a tutorial older than about 2016, check every import.

The `flask` command-line interface changed substantially in Flask 0.11 and again in 1.0. Before 0.11, you ran `app.run()` and there was no `flask run`. The `FLASK_APP` environment variable was the way to point the CLI at your app, and in Flask 2.2 it was supplemented by the `--app` option and auto-detection of `app.py` or `wsgi.py`. `FLASK_ENV` was deprecated in Flask 2.2 and removed outright in Flask 2.3, together with the `ENV` config key and the `app.env` property; debug mode is now controlled directly by the `--debug` option or `app.run(debug=True)`. Tutorials that say `export FLASK_ENV=development` are now outdated — on modern Flask the variable is simply ignored, with no warning at all.

JSON handling changed across Flask 2.0, 2.2 and 2.3. Flask 2.0 dropped simplejson and moved to the standard library's `json` module, with `app.json_encoder` and `app.json_decoder` as the extension points. Flask 2.2 replaced those with a `JSONProvider` instance exposed as `app.json`, deprecating the old attributes. Flask 2.3 then removed `json_encoder`, `json_decoder` and the `flask.json.JSONEncoder` / `JSONDecoder` classes entirely — so code that subclasses `flask.json.JSONEncoder` no longer merely being deprecated, it is gone. If your custom serialization silently stops applying after an upgrade, this is why.

Async support is another area of version drift. Flask 2.0 added `async def` view functions, but they require an async-capable server and the `flask[async]` extra. Before 2.0, async views simply did not work. Similarly, `send_file` gained `download_name` in Flask 2.0, replacing the older `attachment_filename`; code using the old keyword raises a TypeError. The `Request.get_json()` method gained `silent` and then `force` arguments over time, and the default behaviour for a non-JSON content type changed in the opposite direction to what tutorials often claim: older Werkzeug returned `None`, Werkzeug 2.1 started raising a `400 BadRequest`, and Werkzeug 2.3 raised a `415 Unsupported Media Type` instead. Passing `force=True` is what suppresses the check entirely.

The practical lesson is to pin your Flask version in `pyproject.toml` or `requirements.txt` and read the changelog before upgrading. Flask follows semantic versioning loosely but has made breaking changes in minor releases, especially around JSON and the CLI. When something works in a tutorial but fails in your environment, the first question should be: which Flask version was that tutorial written for? The changelog on the Flask documentation site is the authoritative answer, and it is short enough to skim before any upgrade.

## 中文

Flask 的 API 表面看起來穩定，但好幾個行為在主要版本之間改變，悄悄地讓從舊教學複製來的程式碼失效。最大的一個是 `flask.ext` 命名空間的移除：在 Flask 0.11 到 0.12 中，擴充套件以 `from flask.ext.sqlalchemy import SQLAlchemy` 匯入，而 Flask 1.0 移除了那個 shim，改為直接匯入如 `from flask_sqlalchemy import SQLAlchemy`。仍使用 `flask.ext` 的程式碼在現代 Flask 上會在 import 時失敗。如果你在讀大約 2016 年以前的教學，檢查每一個 import。

`flask` 命令列介面在 Flask 0.11 大幅改變，在 1.0 又改了一次。0.11 之前，你執行 `app.run()`，根本沒有 `flask run`。`FLASK_APP` 環境變數是讓 CLI 指向你的 app 的方式，而在 Flask 2.2 中它被 `--app` 選項以及對 `app.py` 或 `wsgi.py` 的自動偵測所補充。`FLASK_ENV` 喺 Flask 2.2 被棄用，並喺 Flask 2.3 連同 `ENV` 設定鍵與 `app.env` 屬性一併移除；debug 模式而家直接由 `--debug` 選項或 `app.run(debug=True)` 控制。說 `export FLASK_ENV=development` 的教學現在已經過時——喺現代 Flask 上，呢個變數只會被當作無關變數忽略，連警告都冇。

JSON 處理喺 Flask 2.0、2.2 同 2.3 接連改變。Flask 2.0 捨棄 simplejson，改用標準庫的 `json` 模組，並以 `app.json_encoder` 同 `app.json_decoder` 作為擴充點。Flask 2.2 用一個 `JSONProvider` 實例取代呢兩個屬性，並以 `app.json` 暴露，同時將舊屬性標為棄用。到 Flask 2.3，`json_encoder`、`json_decoder` 以及 `flask.json.JSONEncoder`／`JSONDecoder` 類別被完全移除——所以繼承 `flask.json.JSONEncoder` 嘅程式碼唔止係被棄用，而係已經冇咗。如果你的自訂序列化在升級後悄悄停止生效，原因就在這裡。

非同步支援是另一個版本漂移的領域。Flask 2.0 加入 `async def` view 函式，但它們需要支援 async 的伺服器以及 `flask[async]` extra。2.0 之前，async view 根本不能用。同樣地，`send_file` 在 Flask 2.0 新增 `download_name`，取代較舊的 `attachment_filename`；使用舊關鍵字的程式碼會拋出 TypeError。`Request.get_json()` 方法隨著時間新增了 `silent` 然後 `force` 參數，而 content type 唔係 JSON 時嘅預設行為，改變方向同好多教學講嘅相反：舊版 Werkzeug 會回傳 `None`，Werkzeug 2.1 開始拋 `400 BadRequest`，Werkzeug 2.3 則改為拋 `415 Unsupported Media Type`。傳入 `force=True` 先可以完全略過呢個檢查。

實務上的教訓是在 `pyproject.toml` 或 `requirements.txt` 中鎖定 Flask 版本，並在升級前讀 changelog。Flask 鬆散地遵循語意化版本，但在次要版本中做過破壞性變更，尤其是 JSON 與 CLI 周邊。當某東西在教學中可行但在你的環境中失敗，第一個問題應該是：那個教學是針對哪個 Flask 版本寫的？Flask 文件網站上的 changelog 是權威答案，而且短到在升級前掃一遍就夠。

## Key Takeaway

Flask has made breaking changes in minor releases around extension imports, the CLI, JSON handling, and async views, so pinning a version and skimming the changelog before upgrading prevents hours of debugging code that was correct for an older Flask.

## Related Concepts
- FLASK_APP and FLASK_DEBUG
- flask.json JSONProvider

## Diagram
```mermaid
flowchart TD
    A[Old Tutorial Code] --> B[flask.ext Imports]
    B --> C[Import Fails on Flask 1.0]
    A --> D[app.run Only No flask run]
    D --> E[FLASK APP and FLASK ENV Assumptions]
    E --> F[FLASK ENV Removed Flask 2.3]
    A --> G[flask.json JSONEncoder Subclass]
    G --> H[app.json JSONProvider Flask 2.2]
```
