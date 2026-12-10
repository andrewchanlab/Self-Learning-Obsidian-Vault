---
title: "2026-12-10 - StreamLit - Learning Point 134"
tags:
  - learning
  - streamlit
created: 2026-12-10
---

# Streamlit's Custom Theme and Config Precedence: Where Settings Actually Come From

## English

A Streamlit app's appearance and behaviour are not decided in one place. They come from a layered stack of sources, and when two sources disagree, the winner is determined by a precedence order that is worth knowing because it explains why your `config.toml` change 'did nothing'. The layers, roughly from lowest to highest priority, are: built-in defaults, the global config file in your home directory, the project-level `.streamlit/config.toml` next to your script, environment variables prefixed with `STREAMLIT_`, and finally command-line flags passed to `streamlit run`. Each layer overrides the one below it, so a flag on the command line always wins.

This matters most in deployment. On a hosting platform you often cannot edit the project's `config.toml` after the build, but you can set environment variables in the platform's dashboard. That is why the `STREAMLIT_` prefix exists: `STREAMLIT_SERVER_PORT`, `STREAMLIT_THEME_PRIMARY_COLOR`, `STREAMLIT_BROWSER_GATHER_USAGE_STATS`, and so on. The naming convention converts the dotted config path into an underscore-separated environment variable, so `server.port` becomes `STREAMLIT_SERVER_PORT`. If you set both the TOML file and the environment variable, the environment variable wins — which is exactly what you want when the platform needs to override a repo default.

The `[theme]` section deserves special attention because it is partly static and partly dynamic. Settings like `primaryColor`, `backgroundColor`, `secondaryBackgroundColor`, `textColor`, and `font` are read when the app starts and turned into CSS variables that the frontend consumes. That means changing them needs only a rerun of the script: Streamlit reloads `config.toml` and applies theme changes on the next rerun, so editing the file while the app is running does repaint the page. Only options in the `[server]` table, which are read once at startup, require a full server restart. It also means you cannot switch themes per-user at runtime through `config.toml` alone; that requires the newer theme APIs or custom CSS injected via `st.markdown` with `unsafe_allow_html`.

There is a second, subtler layer: the built-in theme editor in the browser. It lets you tweak colours live and then copy out a `[theme]` block to paste into your config. It is a convenience, not a runtime API — the values it produces are still subject to the same precedence rules, and they still take effect on the next rerun for other users. Treat it as a design tool that generates config, not as a live theming system.

Finally, `set_page_config` is a separate concern from `config.toml`. The former controls page-level metadata — title, icon, layout mode, initial sidebar state — and must be the first Streamlit call in your script. The latter controls server and theme behaviour at the process level. Confusing the two is common: people try to set the page title in `config.toml` and the layout in `set_page_config`, or vice versa. Knowing which layer owns which setting saves a lot of guessing, and it explains why some changes need a redeploy while others just need a rerun.

## 中文

一個 Streamlit app 嘅外觀同行為唔係喺一個地方決定。佢哋嚟自一層層嘅來源，而當兩個來源有衝突，邊個贏係由優先次序決定——呢個次序值得知，因為佢解釋咗點解你改咗 `config.toml` 之後「好似冇反應」。由低到高嘅層次大致係：內建預設值、你 home 目錄嘅全域 config 檔、同 script 並排嘅專案級 `.streamlit/config.toml`、以 `STREAMLIT_` 做字首嘅環境變數，最後係傳俾 `streamlit run` 嘅命令列旗標。每一層都會覆蓋下面嗰層，所以命令列旗標永遠贏。

呢點喺部署時最重要。喺託管平臺上，你通常喺 build 之後改唔到專案嘅 `config.toml`，但你可以喺平臺 dashboard 設環境變數。呢個就係 `STREAMLIT_` 字首存在嘅原因：`STREAMLIT_SERVER_PORT`、`STREAMLIT_THEME_PRIMARY_COLOR`、`STREAMLIT_BROWSER_GATHER_USAGE_STATS` 等等。命名慣例係將點分嘅 config 路徑轉成底線分隔嘅環境變數，所以 `server.port` 變成 `STREAMLIT_SERVER_PORT`。如果你同時設咗 TOML 檔同環境變數，環境變數贏——呢個正正就係平臺需要覆蓋 repo 預設值時想要嘅效果。

`[theme]` 呢一節值得特別留意，因為佢部分係靜態、部分係動態。好似 `primaryColor`、`backgroundColor`、`secondaryBackgroundColor`、`textColor` 同 `font` 呢啲設定，係喺 app 啟動時讀取，然後變成前端用嘅 CSS 變數。即係話改佢哋只需 rerun script 就夠——Streamlit 會重新載入 `config.toml`，喺下一次 rerun 套用主題變更，所以 app 跑緊嘅時候改 config 都會重新繪製頁面。只有 `[server]` 表入面嘅選項（喺啟動時讀一次）先需要完全重啟 server。亦都即係話你單靠 `config.toml` 唔可以喺執行時逐個使用者切換主題；要做到就要用較新嘅主題 API，或者用 `st.markdown` 加 `unsafe_allow_html` 注入自訂 CSS。

仲有第二層、更微妙嘅：瀏覽器入面嘅內建主題編輯器。佢俾你即時調色，然後複製一段 `[theme]` block 出嚟貼落 config。佢係方便工具，唔係執行時 API——佢產生嘅值一樣受同一套優先次序約束，而且對其他使用者都會喺下一次 rerun 生效。請當佢係一個產生 config 嘅設計工具，唔係一個即時主題系統。

最後，`set_page_config` 同 `config.toml` 係兩件唔同嘅事。前者控制頁面級 metadata——標題、圖示、layout 模式、初始 sidebar 狀態——而且必須係 script 入面第一個 Streamlit 呼叫。後者控制 process 層級嘅 server 同主題行為。混淆兩者好常見：有人想喺 `config.toml` 設頁面標題、喺 `set_page_config` 設 layout，或者反過嚟。知道邊一層擁有邊個設定，可以慳好多猜測，亦解釋咗點解有啲改動要重新部署，有啲只要 rerun。

## Key Takeaway

Streamlit settings resolve through a precedence stack (defaults, global config, project config, STREAMLIT_ env vars, CLI flags), and theme values are re-read on each rerun, while only `[server]` options need a restart.

## Related Concepts
- Theming, Config, and the Browser Contract: Where Your App's Look Actually Comes From
- Customising the Page: set_page_config, Titles, and the Document Head

## Diagram
```mermaid
flowchart TD
    A[Built in defaults] --> B[Global config file]
    B --> C[Project config toml]
    C --> D[Environment variables]
    D --> E[Command line flags]
    E --> F[Effective config]
    F --> G[Theme read at startup]
    G --> H[CSS variables and render]
```
