---
title: "2026-11-24 - StreamLit - Learning Point 84"
tags:
  - learning
  - streamlit
created: 2026-11-24
---

# Secrets Management Beyond the TOML File

## English

A `.streamlit/secrets.toml` file is convenient, but it is only one of several ways Streamlit can receive secrets, and understanding the precedence order matters once you leave your laptop. Streamlit resolves secrets from, in rough order of specificity: the local `secrets.toml` file, environment variables, and values passed programmatically (for example via `st.secrets` updates or a mounted file). On a hosted platform you often cannot ship a file at all, so the platform injects secrets as environment variables or through a mounted volume, and your code must not assume the TOML file exists. The accessor `st.secrets["section"]["key"]` behaves like a read-only mapping, and attempting to write to it at runtime is not the supported pattern — treat it as configuration, not mutable state.

A subtle trap is that `st.secrets` is loaded lazily and cached. If a key is missing, indexing raises `KeyError` (or `StreamlitSecretNotFoundError` in recent versions) at the moment of access, not at import time, so a missing secret can crash a page halfway through rendering rather than failing fast at boot. Guarding with `st.secrets.get(...)` or an explicit startup check that fails loudly is safer than hoping the first `[section]` lookup succeeds. Another trap: secrets are strings (and nested tables), so a value like `DEBUG = true` in TOML arrives as a Python `bool`, but `PORT = "8501"` arrives as a string you must cast yourself.

Rotation and leakage deserve thought. Because secrets live in process memory for the lifetime of the app, rotating a secret usually means restarting the process (or at least re-reading), and any logging that dumps `st.secrets` — including an exception traceback that prints a config object — can leak credentials into logs. Avoid `st.write(st.secrets)` in debugging, and scrub secrets from error surfaces. If you use a reverse proxy or a health-check endpoint, make sure those routes do not accidentally expose environment dumps.

For teams, the practical pattern is: keep `secrets.toml` in `.gitignore`, commit a `secrets.toml.example` with placeholder keys, and have CI assert that required keys exist before deploy. In containerised deployments, prefer mounting the file read-only or injecting environment variables, and document which source wins so a developer's local file does not silently override production values during a debugging session.

The mental model: secrets are configuration delivered through a channel you do not control at runtime, read once, cached, and never to be printed. Treat the accessor as a read-only view and design your app to fail clearly when a key is absent rather than limping along with a `None`.

## 中文

`.streamlit/secrets.toml` 好方便，但佢只係 Streamlit 接收 secrets 嘅其中一個渠道；一旦離開你自己部電腦，就要搞清楚優先次序。Streamlit 大致會按「越具體越優先」嘅次序解析 secrets：本機 `secrets.toml` 檔、環境變數，以及程式化傳入嘅值（例如更新 `st.secrets` 或者掛載檔案）。喺託管平臺上你通常根本冇得放檔案，平臺會用環境變數或者掛載磁碟區注入 secrets，所以程式碼唔可以假設 TOML 檔一定存在。存取器 `st.secrets["section"]["key"]` 行為似唯讀 mapping，執行期寫入佢唔係官方支援嘅做法——當佢係設定，唔係可變狀態。

一個隱蔽陷阱係 `st.secrets` 係延遲載入同快取嘅。如果某個 key 唔存在，索引會喺存取嗰一刻拋 `KeyError`（新版可能係 `StreamlitSecretNotFoundError`），而唔係 import 時就爆，所以缺少 secret 可能令頁面渲染到一半先崩，而唔係開機即 fail fast。用 `st.secrets.get(...)` 包住，或者喺啟動時做明確檢查大聲失敗，會比賭第一個 `[section]` 查詢成功安全。另一個陷阱：secrets 係字串（同巢狀表），TOML 入面 `DEBUG = true` 會變成 Python `bool`，但 `PORT = "8501"` 會變字串，要你自己轉型。

輪換同洩漏都值得諗。因為 secrets 會喺 app 生命週期內留在 process 記憶體，輪換通常要重啟 process（或者至少重新讀取），而任何會 dump `st.secrets` 嘅 logging——包括印出 config 物件嘅 exception traceback——都可能將憑證漏到 log。偵錯時唔好 `st.write(st.secrets)`，並且要喺錯誤介面抹走 secrets。如果用反向代理或者健康檢查 endpoint，要確保嗰啲路由唔會意外暴露環境變數 dump。

對團隊嚟講，實務模式係：`secrets.toml` 放入 `.gitignore`，commit 一個有佔位 key 嘅 `secrets.toml.example`，CI 喺部署前斷言必要 key 存在。喺容器化部署，寧願唯讀掛載檔案或者注入環境變數，並且寫明邊個來源勝出，咁開發者本機檔案就唔會喺偵錯時靜靜雞蓋過 production 值。

心智模型：secrets 係透過一個你執行期控制唔到嘅渠道送達嘅設定，讀一次、快取、永遠唔好印出。當存取器係唯讀檢視，並且設計 app 喺 key 缺失時清晰失敗，而唔係帶住 `None` 勉強行落去。

## Key Takeaway

Treat st.secrets as a read-only, lazily loaded config view with a defined precedence order, and design for missing keys loudly rather than silently.

## Related Concepts
- Environment variable precedence
- Fail-fast startup validation

## Diagram
```mermaid
flowchart TD
    A[App Starts] --> B[Secrets Loaded Lazily]
    B --> C[Read secrets toml File]
    B --> D[Read Environment Variables]
    B --> E[Read Mounted Volume]
    C --> F[st.secrets Mapping Cached]
    D --> F
    E --> F
    F --> G[Access Key or Get]
    G --> H[Guard Missing Secret]
```
