---
title: "2026-11-25 - Vite - Learning Point 93"
tags:
  - learning
  - vite
created: 2026-11-25
---

# Why Vite Insists on a Project Root: The Boundary Between Served and Unserved Files

## English

Vite requires a project root, and by default that is the directory where you run the command. This is not a cosmetic detail: the root defines a security boundary. Files inside the root can be served to the browser; files outside it are generally not, unless they are explicitly allowed. Understanding this boundary explains a whole family of confusing errors, from 'file not found' when importing from a sibling folder to 'outside of Vite serving allow list' messages.

When you import something like ../shared/utils.js from a project rooted at ./app, the resolved path lands outside the root. Vite's dev server checks the resolved path against its serving rules and refuses to serve it by default — `server.fs.strict` has been enabled by default since Vite 2.7, and any request for a file outside the allowed list that was not imported from an allowed file gets a 403. This is a deliberate defence: a dev server that will happily serve any path on your disk is a dev server that can leak your SSH keys if the port is exposed. The allow list mechanism, configurable through `server.fs.allow`, is the escape hatch, and by default Vite uses the detected workspace root as that list.

In a monorepo, this becomes a daily concern. Vite looks for the root of a potential workspace and uses it as the default allow list; a folder qualifies if it has a `workspaces` field in its `package.json`, or contains `lerna.json` or `pnpm-workspace.yaml`. If none of those are found, Vite falls back to the project root. So if your app lives in packages/web and imports from packages/ui in a pnpm workspace, the workspace root is detected and things just work. But if your monorepo is arranged some other way — a symlinked package, or a workspace file in a non-standard place — detection can miss and you get the allow-list error. The fix is to add the path explicitly with `server.fs.allow`, not to disable the check.

Outside the dev server, the root also matters for how Vite resolves the index.html entry point and how it interprets relative paths in config. If you run vite from the wrong directory, the root is wrong, the HTML entry is missing, and you get a terse error that does not mention the root at all. Many 'Vite is broken' reports are simply 'Vite was run from the wrong folder'.

A useful mental model: the root is the fence around your project, and the dev server is a guard that will only fetch things inside the fence unless you write them on a list. Once you see it that way, the allow-list errors stop being mysterious and start being informative: they are telling you exactly where the fence is and what you tried to reach across it.

## 中文

Vite 要求一個專案根目錄，預設就是你執行指令的那個目錄。這不是裝飾性的細節：根目錄界定了一條安全邊界。根目錄內的檔案可以供應給瀏覽器；根目錄外的檔案一般不行，除非你明確允許。明白這條邊界，就能解釋一整個家族的困惑錯誤，由從隔壁資料夾匯入時出現的「找不到檔案」，到「outside of Vite serving allow list」的訊息。

當你從一個以 ./app 為根目錄的專案中匯入 ../shared/utils.js 這類東西，解析出來的路徑就落在根目錄之外。Vite 的開發伺服器會拿解析後的路徑對照它的供應規則，預設會拒絕供應——`server.fs.strict` 自 Vite 2.7 起預設就是開啟的，任何對允許清單之外檔案的請求，若不是從允許的檔案匯入而來，都會得到 403。這是刻意的防禦：一個會樂意供應你磁碟上任何路徑的開發伺服器，就是一個一旦埠口對外開放就會洩漏你 SSH 金鑰的開發伺服器。允許清單機制可透過 `server.fs.allow` 設定，就是那道逃生門，而 Vite 預設把偵測到的工作區根目錄當成這份清單。

在 monorepo 中，這是每天都要面對的課題。Vite 會尋找潛在工作區的根目錄，並用它作為預設的允許清單；一個資料夾要符合條件，必須在它的 `package.json` 裡有 `workspaces` 欄位，或含有 `lerna.json` 或 `pnpm-workspace.yaml`。若都找不到，Vite 就退回使用專案根目錄。所以如果你的應用位於 packages/web 並從 packages/ui 匯入，而那是 pnpm 工作區，工作區根目錄就會被偵測到，一切正常。但假如你的 monorepo 採其他佈局——例如符號連結的套件，或工作區檔案放在非標準位置——偵測就可能漏掉，於是你就會見到允許清單的錯誤。正確做法是用 `server.fs.allow` 明確加入該路徑，而不是關掉檢查。

在開發伺服器之外，根目錄也影響 Vite 如何解析 index.html 這個入口，以及它如何解讀設定檔中的相對路徑。如果你在錯誤的目錄執行 vite，根目錄就錯了，HTML 入口就不見了，而你會得到一個完全沒提及根目錄的簡短錯誤。許多「Vite 壞了」的回報，其實只是「Vite 在錯的資料夾被執行」。

一個有用的心智模型：根目錄是你專案周圍的籬笆，開發伺服器是守衛，只會拿籬笆內的東西，除非你把它們寫在清單上。一旦你用這個角度看，允許清單的錯誤就不再神秘，反而變得有資訊量：它們正是在告訴你籬笆在哪裡，以及你試圖越過籬笆去拿什麼。

## Key Takeaway

The project root is a security fence, and the server.fs.allow list is the only sanctioned way to reach across it; most 'file not found' errors are really 'outside the fence' errors.

## Related Concepts
- Project root
- server.fs.allow

## Diagram
```mermaid
flowchart TD
    A[Run vite command] --> B[Project root set]
    B --> C[Import resolved path]
    C --> D{Path inside root}
    D -->|yes| E[Serve file]
    D -->|no| F[Check allow list]
    F -->|allowed| E
    F -->|blocked| G[Refuse and error]
    G --> H[Add path to server fs allow]
```
