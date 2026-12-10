---
title: "2026-12-06 - Vite - Learning Point 127"
tags:
  - learning
  - vite
created: 2026-12-06
---

# When Vite Meets a Monorepo: Linked Packages and the Optimize-Deps Blind Spot

## English

In a monorepo, your app often imports a sibling package by its bare name, for example `import { Button } from '@acme/ui'`. That package lives in the same repository and is linked via the package manager's workspace mechanism. Vite has to decide whether `@acme/ui` is a dependency to pre-bundle or source code to transform on demand. The default behaviour is to treat anything inside `node_modules` as a dependency and everything else as source. Linked workspace packages usually resolve to a real path outside `node_modules`, so Vite treats them as source: they are transformed per request and participate in HMR. That is often exactly what you want, because editing a component in the UI package should hot-update the app.

But there is a catch. If `@acme/ui` ships as pre-compiled JavaScript (for example, built to ESM with its own bundler), Vite still treats it as source and will run it through the transform pipeline. That can be slower and can produce duplicate copies of shared dependencies if the package has its own `node_modules`. Conversely, if the linked package is published in CommonJS, Vite may need to pre-bundle it to convert it to ESM, and the linked path can confuse the dependency scanner's crawl. The `optimizeDeps.include` and `optimizeDeps.exclude` options exist for exactly this: force a linked package into the pre-bundle, or keep it out.

Another monorepo wrinkle is duplicated framework instances. If your app and a linked package each depend on a different copy of Vue or React, you get two runtimes, and things like context or hooks break in confusing ways. The fix is usually to configure the package manager to hoist or dedupe the shared dependency, and to tell Vite's resolver to prefer a single copy via `resolve.dedupe`. This is not a Vite bug; it is a consequence of how Node's resolution algorithm walks up directories.

File watching also needs attention. By default, Vite watches the project root, but files outside it (like a sibling package) need to be included in `server.watch` configuration, and some file systems (Docker volumes, network mounts) need polling mode. If HMR does not fire when you edit the linked package, this is the first place to look.

The mental model: Vite sees a monorepo as a flat set of files reachable from the app, not as a hierarchy of packages. Whether a linked package behaves like a dependency or like source depends on where it resolves to and how it is authored. When something feels wrong, check the resolved path, the module format, and whether the shared framework is duplicated.

## 中文

在 monorepo 中，你的應用程式經常以裸名稱 import 同一個倉庫內的兄弟套件，例如 `import { Button } from '@acme/ui'`。該套件位於同一個倉庫，透過套件管理器的 workspace 機制連結。Vite 要判斷 `@acme/ui` 是應該預先打包的依賴，還是應該按需轉換的原始碼。預設行為是把 `node_modules` 內的一切當成依賴，其餘當成原始碼。連結的 workspace 套件通常解析到 `node_modules` 以外的真實路徑，所以 Vite 會把它當成原始碼：按請求轉換，並參與 HMR。這通常正是你想要的，因為修改 UI 套件中的元件應該會熱更新應用程式。

但有個陷阱。如果 `@acme/ui` 是以預先編譯好的 JavaScript 釋出（例如用自己的打包器輸出 ESM），Vite 仍然會把它當成原始碼，送進轉換管線。這可能較慢，而且如果該套件有自己的 `node_modules`，可能產生共用依賴的重複副本。反過來說，如果連結的套件以 CommonJS 釋出，Vite 可能需要預先打包它才能轉成 ESM，而連結路徑又可能幹擾依賴掃描器的爬取。`optimizeDeps.include` 與 `optimizeDeps.exclude` 正是為此而設：強制把連結套件納入預先打包，或把它排除在外。

另一個 monorepo 的麻煩是框架例項重複。如果應用程式與連結套件各自依賴不同副本的 Vue 或 React，就會有兩個 runtime，context 或 hooks 會以令人困惑的方式失效。解決方法通常是設定套件管理器提升或去重共用依賴，並透過 `resolve.dedupe` 告訴 Vite 的解析器偏好單一副本。這不是 Vite 的 bug，而是 Node 解析演演算法逐層向上查詢目錄的後果。

檔案監看也需要留意。Vite 預設只監看專案根目錄，但根目錄以外的檔案（例如兄弟套件）需要加入 `server.watch` 設定，而某些檔案系統（Docker volume、網路掛載）需要輪詢模式。如果修改連結套件時 HMR 沒有觸發，這裡就是第一個要檢查的地方。

心智模型是：Vite 把 monorepo 看成由應用程式可達的一組平面檔案，而不是套件階層。連結套件表現得像依賴還是原始碼，取決於它解析到哪裡以及如何撰寫。當感覺不對勁時，檢查解析路徑、模組格式，以及共用框架是否重複。

## Key Takeaway

In a monorepo, Vite classifies a linked package by its resolved path and module format, so use optimizeDeps and resolve.dedupe to control whether it is pre-bundled or treated as source.

## Related Concepts
- Dependency Pre-Bundling
- Aliases and Resolve Conditions

## Diagram
```mermaid
flowchart TD
    A[App imports acme ui bare name] --> B{Where does it resolve}
    B -->|node modules| C[Pre bundle as dependency]
    B -->|linked workspace path| D[Transform as source]
    D --> E[Per request transform and HMR]
    D --> F[Risk slow and duplicate deps]
    F --> G[Use optimizeDeps include or exclude]
    G --> H[Also resolve dedupe shared runtime]
```
