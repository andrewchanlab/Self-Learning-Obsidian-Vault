---
title: "2026-11-24 - Vite - Learning Point 89"
tags:
  - learning
  - vite
created: 2026-11-24
---

# The Optimize Deps Hash: Why Your Lockfile Change Silently Rebuilds node_modules/.vite

## English

Vite's dependency pre-bundling is not just a one-time startup cost — it is keyed by a hash, and understanding what goes into that hash explains why some edits trigger a slow re-bundle and others do not. When Vite starts, it computes a fingerprint of your dependency set: the resolved versions of your direct dependencies, the relevant parts of your lockfile, and the config options that affect pre-bundling (such as `optimizeDeps.include`, `optimizeDeps.exclude`, and the esbuild/rolldown target). That fingerprint names a folder inside `node_modules/.vite/deps`, and if the folder already exists and matches, Vite skips the crawl-and-bundle work entirely. If it does not match, the whole dependency tree is rebuilt from scratch.

This is why the classic advice "delete node_modules/.vite and restart" works: you are forcing the fingerprint to miss. But it also means that adding a single `optimizeDeps.include` entry, bumping one package version, or changing the build target will invalidate the entire cache, not just the affected package. The cache is all-or-nothing at the folder level, which is a deliberate simplification — partial invalidation of a pre-bundled dependency graph is surprisingly hard to get right, because a single package can pull in transitive dependencies whose own pre-bundled output depends on the shape of the whole graph.

There is a second layer to this: the lockfile hash is not the lockfile's literal bytes. Vite hashes the resolved dependency information it actually cares about, so reformatting your `package-lock.json` or re-running `npm install` without changing versions usually does not invalidate the cache. That is good news for reproducibility, but it also means a corrupted cache can survive an innocent lockfile touch. If you suspect a stale dep cache, the fingerprint is not going to save you — you need to remove the folder.

A practical consequence: in CI, you should cache `node_modules/.vite` alongside `node_modules`, keyed on the lockfile. That way the first build on a fresh runner is not paying the pre-bundle cost. In a monorepo, each package that runs its own Vite instance gets its own `.vite` folder, so a shared cache strategy needs to account for that. And in Docker, the cache lives inside the image layer, so a `COPY . .` that changes a lockfile will invalidate the layer even if the actual dependency set is unchanged.

The mental model is a content-addressed cache: the folder name *is* the key, computed from inputs that Vite controls. When you see a slow cold start that you did not expect, the first question is not "what is slow" but "what changed in the fingerprint" — a version bump, a config edit, a target change, or a different Node version that affects resolution. Once you can answer that, the fix is usually obvious.

## 中文

Vite 的依賴預打包（dependency pre-bundling）並非只是一次性的啟動成本——它由一個雜湊值（hash）作為鍵，而理解這個雜湊值包含什麼，就解釋了為何有些改動會觸發緩慢的重新打包，有些則不會。當 Vite 啟動時，它會為你的依賴集合計算一個指紋：直接依賴解析後的版本、lockfile 中相關的部分，以及會影響預打包的設定選項（例如 `optimizeDeps.include`、`optimizeDeps.exclude` 與 esbuild/rolldown 的 target）。這個指紋會命名 `node_modules/.vite/deps` 內的一個資料夾，若該資料夾已存在且相符，Vite 就完全跳過爬取與打包的工作；若不相符，整棵依賴樹就會從頭重建。

這就是為何「刪掉 node_modules/.vite 然後重啟」這個經典建議有效：你是在強迫指紋失效。但這也意味著，新增一個 `optimizeDeps.include` 項目、升級一個套件版本，或更改建置 target，都會讓整個快取失效，而不只是受影響的那個套件。快取在資料夾層級是全有或全無，這是刻意的簡化——對預打包後的依賴圖做部分失效其實相當困難，因為單一套件可能牽連到傳遞依賴，而那些依賴自身的預打包輸出又取決於整張圖的形狀。

這裡還有第二層：lockfile 的雜湊並非 lockfile 的原始位元組。Vite 只雜湊它真正關心的已解析依賴資訊，所以重新格式化 `package-lock.json`，或在不改版本的情況下重跑 `npm install`，通常不會讓快取失效。這對可重現性是好事，但也意味著一個損壞的快取可能撐過一次無害的 lockfile 觸碰。如果你懷疑依賴快取已過期，指紋救不了你——你必須刪掉那個資料夾。

一個實務上的結果：在 CI 中，你應該把 `node_modules/.vite` 與 `node_modules` 一起快取，並以 lockfile 作為鍵。這樣在全新的 runner 上第一次建置就不必再付預打包的成本。在 monorepo 中，每個跑自己 Vite 實例的套件都會有各自的 `.vite` 資料夾，因此共用的快取策略必須把這點算進去。而在 Docker 中，快取存在於映像層內，所以一個改到 lockfile 的 `COPY . .` 會讓該層失效，即使實際的依賴集合根本沒變。

心智模型就是一個內容可定址的快取（content-addressed cache）：資料夾名稱本身就是鍵，由 Vite 控制的輸入計算而來。當你遇到預期之外的緩慢冷啟動時，第一個問題不是「什麼慢」，而是「指紋裡什麼變了」——版本升級、設定改動、target 變更，或影響解析的不同 Node 版本。一旦你能回答這個問題，修正方式通常就顯而易見。

## Key Takeaway

Vite's dep cache is a content-addressed folder keyed by a fingerprint of your dependency set and pre-bundle config, so a single version bump or config edit rebuilds everything — cache it in CI, and delete it when the fingerprint lies.

## Related Concepts
- Dependency Pre-Bundling
- Content-Addressed Caching

## Diagram
```mermaid
flowchart TD
    A[Vite starts] --> B[Read resolved deps]
    B --> C[Read lockfile info]
    C --> D[Read optimizeDeps config]
    D --> E[Compute fingerprint hash]
    E --> F[Check cache folder]
    F -->|match| G[Skip prebundle]
    F -->|miss| H[Rebuild all deps]
```
