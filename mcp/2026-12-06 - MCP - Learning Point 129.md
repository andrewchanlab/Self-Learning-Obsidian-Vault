---
title: "2026-12-06 - MCP - Learning Point 129"
tags:
  - learning
  - mcp
created: 2026-12-06
---

# The Environment Is Part of the Contract: Reproducibility Across Machines

## English

Two people run the same MCP server, same version, same tool definitions, and get different behaviour. The tool that lists files works on one laptop and returns empty on another. The database tool connects locally but times out in CI. Nothing in the protocol is broken; the difference is the environment the server process was launched into — its working directory, its environment variables, the binaries on its PATH, the locale, the timezone, the credentials it inherited. MCP says almost nothing about this, because MCP only standardises what happens on the wire, not what happens inside the process before the first byte is written.

This matters more than it sounds, because the model has no visibility into any of it. When a tool returns an empty list, the model receives a perfectly valid result and reasons onward from it. It cannot know that the server was looking in `/tmp` instead of the project directory, or that `TZ` was unset so all its timestamps are UTC while the user thinks in local time. The failure is invisible at the protocol layer and surfaces only as a subtly wrong answer several turns later. This is the same class of bug as a program that works on your machine and fails in production, but with an extra twist: the consumer of the output is a language model that will confidently build on a wrong premise.

The practical discipline is to treat the launch environment as part of the server's documented interface. Pin the working directory explicitly rather than inheriting whatever the host happened to use. Declare every environment variable the server reads, with a sensible default or a clear startup error if it is missing — failing loudly at startup is far better than failing quietly on the tenth tool call. Avoid depending on ambient state like the user's shell profile, globally installed binaries, or the system clock's timezone. If the server needs a config file, resolve it relative to a known root, not relative to wherever the process was spawned.

The same principle applies to tests and fixtures. A test suite that passes only on the machine of the person who wrote it is not testing the server, it is testing the machine. Containerising the server for tests, or at minimum pinning the environment in a launch script, turns 'works for me' into 'works for everyone'. And when you ship a server to others, document the environment it expects as carefully as you document its tools — because from the model's point of view, the environment is invisible, and invisible preconditions are exactly the ones that produce confident, wrong answers.

## 中文

兩個人跑同一個 MCP 伺服器、同一版本、同樣的工具定義，卻得到不同行為。列出檔案的工具在一部手提電腦上正常，在另一部卻回傳空清單；資料庫工具在本機連得上，在 CI 卻逾時。協定本身沒有任何東西壞掉；差別在於伺服器行程啟動時所處的環境——它的工作目錄、環境變數、PATH 上的執行檔、地區設定、時區、它繼承到的憑證。MCP 對此幾乎隻字不提，因為 MCP 只標準化線上傳輸發生的事，而不理會行程在寫出第一個位元組之前內部發生什麼。

這件事比聽起來更重要，因為模型對這一切完全沒有可見性。當工具回傳空清單，模型收到一個完全合法的結果，然後據此繼續推理。它不可能知道伺服器其實在看 `/tmp` 而不是專案目錄，也不知道 `TZ` 沒有設定、所有時間戳都是 UTC，而使用者卻以本地時間思考。這個錯誤在協定層完全隱形，往往要在幾輪之後才以一個微妙錯誤的答案浮現。這與「在你機器上跑得通、在生產環境卻失敗」是同一類 bug，但多了一層轉折：輸出的消費者是一個會自信地建立在錯誤前提上的語言模型。

實際的紀律，是把啟動環境視為伺服器對外文件化介面的一部分。明確固定工作目錄，而不是繼承 host 碰巧使用的那個。把伺服器會讀取的每一個環境變數都寫明，並給予合理預設值，或在缺少時給出清楚的啟動錯誤——在啟動時大聲失敗，遠勝於在第十次工具呼叫時悄悄失敗。避免依賴周遭狀態，例如使用者的 shell 設定檔、全域安裝的執行檔、系統時鐘的時區。若伺服器需要設定檔，應相對於一個已知根目錄解析，而不是相對於行程被啟動的位置。

同樣原則適用於測試與 fixture。一套只在作者機器上通過的測試，並不是在測試伺服器，而是在測試那部機器。把伺服器放進容器做測試，或至少用啟動腳本固定環境，就能把「在我這裡行得通」變成「在所有人那裡都行得通」。而當你把伺服器交付給別人時，請像記錄工具一樣仔細地記錄它預期的環境——因為從模型的角度看，環境是隱形的，而隱形的前置條件，正是最容易產生自信而錯誤答案的那一類。

## Key Takeaway

The launch environment — working directory, variables, PATH, locale — is an invisible part of the server's contract, so pin and document it as deliberately as you document tools.

## Related Concepts
- Environment and secret injection
- Deterministic tool surfaces

## Diagram
```mermaid
flowchart TD
    A[Same MCP Server Version] --> B[Different Launch Environment]
    B --> C[Working Directory Varies]
    B --> D[Env Vars Vary]
    B --> E[PATH Binaries Vary]
    B --> F[Locale and Timezone Vary]
    C --> G[Tool Returns Wrong or Empty Result]
    D --> G
    E --> G
    F --> G
    G --> H[Model Builds Confidently on Wrong Premise]
```
