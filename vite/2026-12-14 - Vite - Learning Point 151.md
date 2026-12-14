---
title: "2026-12-14 - Vite - Learning Point 151"
tags:
  - learning
  - vite
created: 2026-12-14
---

# Vite's Config File Is Executed, Not Parsed: The Consequences of a JavaScript Config

## English

Unlike tools that read a JSON or YAML file, Vite loads `vite.config.ts` by actually running it as a module. It bundles the config with esbuild first (so TypeScript and ESM syntax work without a build step), then imports the result in a Node context. This single design decision has cascading consequences that explain a lot of otherwise puzzling behaviour. Because the config is code, you can compute values, read environment variables, conditionally include plugins based on `process.env.CI`, and import helper functions from your own source tree. You can also write a config that throws, loops forever, or imports a package that does not exist — and Vite will report the error as a config load failure rather than a syntax error in a data file.

The most important consequence is that the config runs before your application code is ever touched. Anything you do at the top level of `vite.config.ts` — connecting to a database, reading a file, calling an API — happens on every `vite dev` and every `vite build`, including inside CI. This is why side effects in config files are a smell: they slow startup, they make builds non-deterministic, and they can fail for reasons unrelated to your code. The escape hatch is `defineConfig`'s function form, which receives `{ command, mode }` and returns the config object; but note that the function is still called eagerly, not lazily per request.

A second consequence is that the config has its own module resolution. If you `import { someHelper } from './scripts/helper'`, Vite resolves that path relative to the config file, using Node's rules, not Vite's browser rules. Aliases defined in the very config you are writing do not apply to imports inside the config itself — a chicken-and-egg situation that trips up people who try to alias their way out of a config import. Similarly, `import.meta.env` is not available in the config file; use `process.env` or the `loadEnv` helper, which reads `.env` files explicitly and returns a plain object.

A third consequence is caching. Vite writes a temporary bundled config file to disk (in `node_modules/.vite-temp` or similar) so that repeated runs can reuse it, but any change to the config or to files it imports invalidates that cache. If you see stale behaviour after editing a config helper, deleting the temp file or the whole `node_modules/.vite` directory forces a rebuild. This is the same caching pattern as the dependency pre-bundle, and the same fix applies.

Finally, because the config is real code, it can be tested. You can import your config from a test file, call it with different `mode` values, and assert on the resulting object. You can extract plugin lists into separate modules and unit-test them. Treating the config as a first-class module rather than a magic file makes the whole build setup more legible, which is exactly what a build tool should be.

## 中文

同嗰啲讀 JSON 或 YAML 檔案嘅工具唔同，Vite 載入 `vite.config.ts` 嘅方式係真真正正將佢當模組執行。佢會先用 esbuild 打包 config（所以 TypeScript 同 ESM 語法唔使建置步驟都用得），然後喺 Node 環境 import 結果。呢個單一設計決定有連鎖後果，解釋咗好多原本令人費解嘅行為。因為 config 係程式碼，你可以計算值、讀環境變數、根據 `process.env.CI` 條件性加入 plugins、由自己嘅原始碼樹 import 輔助函式。你亦可以寫一個會 throw、會無限迴圈、或者 import 一個唔存在嘅 package 嘅 config——而 Vite 會將錯誤報告為 config 載入失敗，而唔係資料檔案嘅語法錯誤。

最重要嘅後果係：config 喺你嘅應用程式碼被掂到之前就已經執行。你喺 `vite.config.ts` 頂層做嘅任何事——連接資料庫、讀檔案、呼叫 API——都會喺每次 `vite dev` 同每次 `vite build` 發生，包括喺 CI 入面。呢個就係點解 config 檔案入面嘅副作用係一種異味：佢哋拖慢啟動、令建置唔確定，而且可能因為同你程式碼無關嘅原因而失敗。逃生門係 `defineConfig` 嘅函式形式，佢收到 `{ command, mode }` 並回傳 config 物件；但要注意，嗰個函式仍然係急切呼叫，唔係每個請求先惰性呼叫。

第二個後果係 config 有自己嘅模組解析。如果你 `import { someHelper } from './scripts/helper'`，Vite 會相對於 config 檔案解析嗰個路徑，用 Node 嘅規則，而唔係 Vite 嘅瀏覽器規則。你正在寫嘅 config 入面定義嘅 alias 唔會套用到 config 自己嘅 import——一個雞先定蛋先嘅情況，考起好多試圖用 alias 解決 config import 問題嘅人。同樣地，`import.meta.env` 喺 config 檔案入面唔可用；要用 `process.env`，或者 `loadEnv` 輔助函式，佢會明確讀 `.env` 檔並回傳一個普通物件。

第三個後果係快取。Vite 會將打包好嘅臨時 config 檔寫落磁碟（喺 `node_modules/.vite-temp` 或類似位置），令重複執行可以重用；但 config 或佢 import 嘅檔案一改，快取就失效。如果你改咗 config 輔助函式之後見到舊行為，刪除臨時檔或者成個 `node_modules/.vite` 目錄就會強制重建。呢個同依賴預打包係同一種快取模式，同一個修正方法都適用。

最後，因為 config 係真程式碼，所以佢可以被測試。你可以由測試檔 import 你嘅 config，用唔同 `mode` 值呼叫佢，再對結果物件做斷言。你可以將 plugin 清單抽去獨立模組並做單元測試。將 config 當成第一級模組而唔係魔法檔案，會令成個建置設定更易讀——而呢個正正就係一個建置工具應該做嘅事。

## Key Takeaway

vite.config.ts is bundled and executed as real code before your app exists, so keep it side-effect-free and remember it has its own module resolution rules.

## Related Concepts
- loadEnv helper
- Config caching

## Diagram
```mermaid
flowchart TD
    A[vite.config.ts] --> B[Bundle with esbuild]
    B --> C[Import as Node module]
    C --> D[Config executed at startup]
    D --> E[Values computed and env read]
    D --> F[Plugins conditionally included]
    D --> G[Side effects run every dev and build]
    D --> H[Config imports use Node resolution]
    H --> I[Aliases do not apply to config]
```
