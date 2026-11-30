---
title: "2026-11-25 - Flask - Learning Point 93"
tags:
  - learning
  - flask
created: 2026-11-25
---

# URL Prefixes and Mounting: When Your App Does Not Live at the Root

## English

In development you run `flask run` and your app answers at `/`, so every route you write starts with a slash and assumes it owns the whole URL space. In production this assumption quietly breaks. A common deployment mounts the app under a path like `/api/` behind a reverse proxy that strips the prefix before forwarding, or a WSGI container that passes a `SCRIPT_NAME` environment value telling Flask where the app actually lives. If you ignore this, `url_for` will generate `/login` when the browser needs `/api/login`, and every redirect and form action will point at the wrong place.

Flask handles this through the WSGI `SCRIPT_NAME` convention. Under PEP 3333 it is the **WSGI server**, not Werkzeug, that puts the mount point in `SCRIPT_NAME` and leaves the remainder of the path in `PATH_INFO`; Werkzeug's routing then matches against `PATH_INFO`, and `url_for` prepends `SCRIPT_NAME` to every generated URL. Werkzeug offers `werkzeug.wsgi.get_path_info(environ)` as a helper for servers that need to compute `PATH_INFO` themselves. In practice this means you rarely hardcode the prefix in your routes; instead you configure the proxy or the WSGI server to set it. Behind nginx, a `location /api/ { proxy_pass http://127.0.0.1:8000/; }` block with the trailing slashes arranged correctly will strip `/api` before the request reaches Flask — but that block alone does not tell Flask the prefix, so `url_for` will still generate `/login`. You additionally need the prefix to reach the app, either by mounting the WSGI app under a `SCRIPT_NAME`, or by forwarding it as `X-Forwarded-Prefix` and enabling `ProxyFix(app, x_prefix=1)`.

A second, more explicit tool is the **blueprint URL prefix**: `Blueprint('api', __name__, url_prefix='/api')`. Every route inside that blueprint gets `/api` prepended automatically, and `url_for('api.login')` produces the full path. This is the right approach when the prefix is a property of *your application's structure* rather than of the deployment environment. The distinction matters: if the prefix is decided by whoever deploys the app, use `SCRIPT_NAME`; if it is decided by how you organized your code, use `url_prefix`.

Mixing the two is where confusion lives. A blueprint with `url_prefix='/api'` deployed behind a proxy that also sets `SCRIPT_NAME=/api` will produce `/api/api/login`. When debugging a doubled prefix, check both layers before touching any code: print `request.script_root` inside a view, and compare it with what you expected from the blueprint configuration.

Finally, remember that `url_for(..., _external=True)` combines the scheme, host, and `SCRIPT_NAME` to build absolute URLs. If your proxy terminates TLS, Flask may think the scheme is `http` and generate `http://` links for an `https://` site, causing mixed-content warnings or broken OAuth redirects. `ProxyFix` with the right `x_proto` setting tells Flask to trust the `X-Forwarded-Proto` header, which fixes this — but only if the proxy is actually setting that header and you actually trust it.

## 中文

在開發時你執行 `flask run`，應用程式就在 `/` 回應，所以你寫的每條路由都以斜線開頭，並假設自己擁有整個 URL 空間。在正式環境裡，這個假設會悄悄破裂。常見的部署會把應用掛在像 `/api/` 這樣的路徑下，由反向代理在轉發前剝掉前綴，或由 WSGI 容器傳入 `SCRIPT_NAME` 環境值，告訴 Flask 應用實際住在哪裡。如果你忽略這件事，`url_for` 會在瀏覽器需要 `/api/login` 時產生 `/login`，而每個重導向與表單 action 都會指向錯誤的位置。

Flask 透過 WSGI 的 `SCRIPT_NAME` 慣例來處理這件事。依照 PEP 3333，負責把掛載點放進 `SCRIPT_NAME`、把路徑其餘部分放進 `PATH_INFO` 的是 **WSGI 伺服器**，而不是 Werkzeug；Werkzeug 的路由是拿 `PATH_INFO` 來配對，而 `url_for` 會在每個產生的 URL 前面加上 `SCRIPT_NAME`。Werkzeug 提供 `werkzeug.wsgi.get_path_info(environ)` 作為給伺服器用的輔助函式，用來自行算出 `PATH_INFO`。實務上這表示你很少在路由裡硬編前綴；你改為設定代理或 WSGI 伺服器去設定它。在 nginx 後面，一個 `location /api/ { proxy_pass http://127.0.0.1:8000/; }` 區塊只要結尾斜線安排正確，就會在請求到達 Flask 前剝掉 `/api`——但光有這個區塊並不會告訴 Flask 前綴在哪裡，所以 `url_for` 仍會產生 `/login`。你還需要把前綴送進應用：例如把 WSGI 應用掛在 `SCRIPT_NAME` 之下，或是用 `X-Forwarded-Prefix` 傳遞並啟用 `ProxyFix(app, x_prefix=1)`。

第二個更明確的工具是**藍圖 URL 前綴**：`Blueprint('api', __name__, url_prefix='/api')`。該藍圖內的每條路由都會自動被加上 `/api`，而 `url_for('api.login')` 會產生完整路徑。當前綴屬於*應用程式結構*而非部署環境的屬性時，這就是正確做法。這個區別很重要：如果前綴是由部署者決定，用 `SCRIPT_NAME`；如果是由你如何組織程式碼決定，用 `url_prefix`。

把兩者混在一起就是混亂的來源。一個帶 `url_prefix='/api'` 的藍圖，部署在同時設定 `SCRIPT_NAME=/api` 的代理後面，會產生 `/api/api/login`。除錯前綴重複時，先檢查兩層再動任何程式碼：在檢視裡印出 `request.script_root`，並與你從藍圖設定預期的值相比。

最後，記得 `url_for(..., _external=True)` 會結合 scheme、host 與 `SCRIPT_NAME` 來建立絕對 URL。如果你的代理終結 TLS，Flask 可能以為 scheme 是 `http`，而為一個 `https://` 網站產生 `http://` 連結，導致混合內容警告或 OAuth 重導向壞掉。搭配正確 `x_proto` 設定的 `ProxyFix` 會告訴 Flask 信任 `X-Forwarded-Proto` 標頭，這能修正問題——但前提是代理真的有設定該標頭，而你也真的信任它。

## Key Takeaway

Whether a URL prefix comes from deployment (SCRIPT_NAME) or from your code (blueprint url_prefix) determines where you configure it, and doubling them is a classic bug.

## Related Concepts
- SCRIPT_NAME and WSGI environ
- ProxyFix and forwarded headers

## Diagram
```mermaid
flowchart TD
    A[Incoming Request] --> B{Prefix Source}
    B -->|Deployment| C[SCRIPT_NAME set by proxy]
    B -->|App structure| D[Blueprint url_prefix]
    C --> E[WSGI server strips prefix into PATH_INFO]
    D --> F[Routes get prefix added]
    E --> G[Route matching]
    F --> G
    G --> H[url_for builds full URL]
```
