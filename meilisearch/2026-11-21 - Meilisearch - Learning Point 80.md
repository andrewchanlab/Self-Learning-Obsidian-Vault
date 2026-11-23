---
title: "2026-11-21 - Meilisearch - Learning Point 80"
tags:
  - learning
  - meilisearch
created: 2026-11-21
---

# The CLI, the Environment, and the Config File: How a Meilisearch Instance Gets Its Settings

## English

A Meilisearch server is configured in three overlapping ways, and understanding which one wins is the difference between a deployment that behaves as documented and one that quietly ignores your settings. The first layer is command-line flags such as `--db-path`, `--http-addr`, `--master-key`, and `--env`. The second is environment variables, which mirror the flags with a `MEILI_` prefix and uppercase snake case, for example `MEILI_DB_PATH`, `MEILI_HTTP_ADDR`, `MEILI_MASTER_KEY`, and `MEILI_ENV`. The third is a configuration file, typically `config.toml`, which can be passed explicitly with `--config-file-path`; the file uses TOML keys that correspond to the same option names.

The precedence order is the part people get wrong. Command-line flags beat environment variables, and environment variables beat the config file. So if a container image sets `MEILI_MASTER_KEY` in its Dockerfile but your `docker run` command passes `--master-key`, the flag wins. This matters enormously in orchestration systems, where a stale environment variable baked into an image can silently override the config file you thought you were editing. When debugging 'why is my instance behaving differently in staging', the first move is to enumerate all three sources and see which one is actually in effect.

Two settings deserve special attention because they change the security posture rather than mere behaviour. `--env` accepts values like `development` and `production`. In development mode, Meilisearch is permissive: it does not require a master key, and it may expose more permissive defaults. In production mode, it refuses to start without a master key, because an unauthenticated search engine on a public network is an open door. The master key itself is not a per-request key; it is the root credential from which the API key system derives and manages the other keys. Treat it like a database root password: inject it from a secret manager, never commit it, and rotate it deliberately.

A subtle but practical point is that some options are read only at startup. The database path, the HTTP address, the master key, and the environment are boot-time decisions; changing them requires a restart, and changing the database path points the process at a completely different set of data. Contrast this with index settings such as searchable attributes or ranking rules, which are applied at runtime through the API and persisted in the database. Mixing up 'restart-level configuration' and 'runtime index settings' is a common source of confusion, because both feel like 'settings' to a developer.

Finally, container deployments add a fourth layer: the image's entrypoint may supply defaults, and your orchestrator's secret injection may supply others. A reliable pattern is to make the config file the single human-editable source of truth for non-secret options, pass secrets only through environment variables injected at runtime, and reserve command-line flags for one-off debugging overrides that you never bake into a manifest. That way the precedence chain works with you rather than against you, and the effective configuration of any running instance can be reconstructed from three well-understood inputs.

## 中文

一個 Meilisearch 伺服器的設定來自三個互相重疊的來源，而搞清楚哪一層最終生效，正是「部署行為符合文件所述」與「設定被悄悄忽略」之間的差別。第一層是命令列旗標，例如 `--db-path`、`--http-addr`、`--master-key`、`--env`。第二層是環境變數，它們以 `MEILI_` 前綴加上大寫蛇形命名對應同一批選項，例如 `MEILI_DB_PATH`、`MEILI_HTTP_ADDR`、`MEILI_MASTER_KEY`、`MEILI_ENV`。第三層是設定檔，通常是 `config.toml`，可用 `--config-file-path` 明確指定；檔案內的 TOML 鍵對應相同的選項名稱。

最容易出錯的是優先順序。命令列旗標優先於環境變數，環境變數又優先於設定檔。所以如果容器映像在 Dockerfile 裡設了 `MEILI_MASTER_KEY`，但你的 `docker run` 指令又傳了 `--master-key`，那麼旗標勝出。這在編排系統中影響極大：一個烘焙進映像的過期環境變數，可以無聲無息地蓋過你以為正在編輯的設定檔。當你要查「為何預備環境的行為和正式環境不同」時，第一步就是把三個來源全部列出來，看看實際生效的是哪一個。

有兩個設定值得特別注意，因為它們改變的是安全姿態，而不只是行為。`--env` 接受 `development` 與 `production` 之類的值。在開發模式下，Meilisearch 較為寬鬆：不強制要求 master key，也可能採用較寬鬆的預設值。在正式模式下，沒有 master key 就拒絕啟動，因為一個暴露在公開網絡上、毫無認證的搜尋引擎等同於敞開的大門。master key 本身不是每次請求用的金鑰，而是根憑證，API 金鑰系統由它衍生並管理其他金鑰。請把它當成資料庫的 root 密碼：從密鑰管理服務注入、永不提交進版本庫、並有意識地輪換。

一個微妙但實用的重點是：有些選項只在啟動時讀取。資料庫路徑、HTTP 位址、master key、環境，都是開機時的決定；要改就得重啟，而改資料庫路徑等於讓程序指向一整套完全不同的資料。相對地，索引設定如可搜尋屬性、排名規則，是透過 API 在執行期套用並持久化在資料庫裡的。把「重啟層級的設定」和「執行期的索引設定」混為一談，是常見的困惑來源，因為對開發者而言兩者感覺都像「設定」。

最後，容器部署還多出第四層：映像的 entrypoint 可能提供預設值，編排器的密鑰注入又提供另一些。可靠的模式是：讓設定檔成為非機密選項唯一由人編輯的真相來源；機密只透過執行期注入的環境變數傳遞；命令列旗標則保留給一次性的除錯覆寫，永不寫進 manifest。如此一來，優先順序鏈就會站在你這邊，而不是與你作對，任何執行中實例的有效設定，都能由三個清楚理解的輸入重建出來。

## Key Takeaway

Meilisearch resolves configuration with a strict precedence of command-line flags over environment variables over the config file, and the boot-time options are a different category from runtime index settings.

## Related Concepts
- Environment variable precedence
- Master key and API key hierarchy

## Diagram
```mermaid
flowchart TD
    A[CLI Flags] --> B[Highest Precedence]
    C[Environment Variables] --> D[Middle Precedence]
    E[Config File] --> F[Lowest Precedence]
    B --> G[Effective Setting]
    D --> G
    F --> G
    G --> H[Env Mode Security Check]
```
