---
title: "2026-12-09 - Flask - Learning Point 135"
tags:
  - learning
  - flask
created: 2026-12-09
---

# How Flask Picks a Template and a Static File (And Why It Sometimes Fails)

## English

Flask's template and static file lookup looks magical until you understand the search order, and then it becomes a source of bugs you can predict. When you create Flask(__name__), Flask derives root_path from the import name of the module or package. From that root, it looks for a templates/ folder and a static/ folder by default. You can override either with the template_folder and static_folder arguments, and you can change the URL prefix static files are served under via static_url_path. This is why a Flask app started from the wrong working directory can suddenly render a 500 with TemplateNotFound: Flask resolves paths relative to the module's location, not the shell's cwd, but if you use an application factory in a package, the root_path is the package directory, not the project root.

Blueprints complicate this. Each blueprint can have its own template_folder and static_folder, and Flask adds them to the Jinja loader search path. When two blueprints provide a template with the same name, the first one registered wins — which is a classic source of "why is the wrong template rendering?" bugs. The fix is namespacing: put each blueprint's templates in a subfolder like admin/index.html rather than index.html, so names never collide. Jinja's loader will still find them, but the path is unique.

For static files, Flask registers a route at /static/<path:filename> that serves from the static folder via send_from_directory. In development that is fine; in production most teams let Nginx serve the static folder directly and skip the Flask route entirely, which is faster and avoids tying up a worker. If you do serve static files through Flask, be aware that the default cache headers are minimal, so you will want to add Cache-Control or use a fingerprint in filenames.

Finally, note that app.jinja_loader and app.static_folder are both inspectable attributes. When something is not being found, print them — it is the fastest way to answer "where is Flask actually looking?" This one-line diagnostic saves a lot of head-scratching.

## 中文

Flask 的 template 同 static 檔案搜尋看起來很神奇，但一旦你明白搜尋次序，它就會變成可預測的 bug 來源。當你建立 Flask(__name__)，Flask 會由模組或套件的 import 名稱推導出 root_path。由那個根目錄開始，它預設會找 templates/ 同 static/ 資料夾。你可以用 template_folder 同 static_folder 參數覆寫任何一個，亦可以用 static_url_path 改變靜態檔案被服務時所用的 URL 前綴。這就是為甚麼從錯誤工作目錄啟動的 Flask app 會突然以 TemplateNotFound 拋 500：Flask 是按模組位置解析路徑，不是按 shell 的 cwd，但如果你在套件內用 application factory，root_path 就是那個套件目錄，而不是專案根目錄。

Blueprint 會令情況更複雜。每個 blueprint 都可以有自己的 template_folder 同 static_folder，而 Flask 會將它們加入 Jinja loader 的搜尋路徑。當兩個 blueprint 提供同名 template，先註冊的會勝出——這正是「為甚麼渲染了錯的 template？」這類 bug 的經典來源。解法是加命名空間：將每個 blueprint 的 template 放入子資料夾，例如 admin/index.html 而不是 index.html，這樣名稱就永遠不會撞。Jinja 的 loader 一樣找得到，但路徑是唯一的。

至於靜態檔案，Flask 會在 /static/<path:filename> 註冊一條路由，經 send_from_directory 從 static 資料夾提供檔案。在開發階段這沒問題；在生產環境，大部分團隊會讓 Nginx 直接服務 static 資料夾，完全跳過 Flask 路由，這樣更快，亦不會佔用一個 worker。如果你真的經 Flask 提供靜態檔案，要知道預設的 cache header 很基本，所以你會想加 Cache-Control，或者在檔名中加 fingerprint。

最後，留意 app.jinja_loader 同 app.static_folder 都是可以檢視的屬性。當有東西找不到時，將它們印出來——這是回答「Flask 究竟在邊度搵？」最快的方法。這一行診斷可以省下好多抓頭的時間。

## Key Takeaway

Flask resolves templates and static files relative to the app or blueprint's root_path, so namespacing template filenames inside blueprints and inspecting jinja_loader/static_folder are the two habits that prevent silent lookup bugs.

## Related Concepts
- Blueprint template_folder collisions
- Serving static assets via Nginx vs Flask

## Diagram
```mermaid
flowchart TD
    A[Flask app created] --> B[root path from import name]
    B --> C[templates folder]
    B --> D[static folder]
    C --> E[Jinja loader search path]
    D --> F[static route send from directory]
    E --> G[blueprint templates added]
    G --> H[first registered wins on name clash]
```
