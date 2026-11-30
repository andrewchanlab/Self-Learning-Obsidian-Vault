---
title: "2026-11-25 - Vite - Learning Point 94"
tags:
  - learning
  - vite
created: 2026-11-25
---

# Environment Variables at Build Time: Why import.meta.env Is Frozen Into the Bundle

## English

The single most common source of confusion about Vite and environment variables is the belief that they behave like server-side environment variables. They do not. In Vite, variables from .env files that are prefixed with VITE_ are exposed to client code through `import.meta.env`. During dev they are defined as global variables on that object; at build time they are statically replaced in your source code so the bundler can tree-shake them. Either way, by the time the bundle reaches the browser there is no environment variable left; there is only a string literal that was pasted in.

This has a profound consequence: changing an environment variable after the build does nothing. If you build with VITE_API_URL=https://staging.example.com and deploy the same bundle to production, the bundle will still call staging. The environment is not a runtime lookup; it is a compile-time constant. This is why the same static bundle cannot be reconfigured by flipping an environment variable on your server, and why you must rebuild for each environment.

The prefix rule exists for a reason. Vite only exposes variables that start with VITE_ (or whatever you configure in envPrefix) because otherwise every variable in your .env file, including secrets like database passwords, would be inlined into JavaScript shipped to the browser. The prefix is a speed bump that forces you to be deliberate about what becomes public. It is not a security guarantee, but it does prevent the common accident of leaking everything.

The substitution carries no type information, which is why values arrive as strings. If you need a boolean or a number, you must parse it yourself, for example with Number(import.meta.env.VITE_PORT). Vite does not try to infer types, because doing so would require evaluating expressions and would break the simple, predictable substitution model.

Finally, remember that `import.meta.env.MODE` and `import.meta.env.PROD` / `import.meta.env.DEV` are also constants baked in at build time, but they follow different rules: `MODE` is the mode you passed (via `--mode` or the command you ran), while `PROD` and `DEV` are driven by `NODE_ENV` — `PROD` is true only when `NODE_ENV` is `production`, and `DEV` is always the opposite of `PROD`. They let you write conditional code that is dead-code-eliminated in production, which is often better than a runtime check. The mental model is: environment variables in Vite are macros, not lookups.

## 中文

關於 Vite 與環境變數，最常見的混淆來源，就是以為它們的行為像伺服器端的環境變數。事實並非如此。在 Vite 中，來自 .env 檔案、以 VITE_ 為前綴的變數，會透過 `import.meta.env` 曝露給客戶端程式碼。在開發模式下，它們是掛在該物件上的全域變數；在建置時，它們會被靜態替換進你的原始碼，好讓打包器得以做樹shake。無論哪一種情況，當打包結果送到瀏覽器時，已經沒有環境變數了；只剩下一個被貼上去的字串字面量。

這帶來一個深遠的後果：建置之後再改環境變數，完全沒有作用。如果你以 VITE_API_URL=https://staging.example.com 建置，然後把同一個打包結果部署到正式環境，那個打包結果仍然會呼叫 staging。環境不是執行時期的查詢，而是編譯時期的常數。這就是為何同一個靜態打包結果無法透過在伺服器上切換環境變數來重新配置，也是為何你必須為每個環境重新建置。

前綴規則的存在是有原因的。Vite 只會曝露以 VITE_ 開頭（或你在 envPrefix 中設定的前綴）的變數，否則 .env 檔案中的每個變數，包括資料庫密碼這類機密，都會被內嵌到送往瀏覽器的 JavaScript 中。前綴是一道減速帶，強迫你對什麼會變成公開的這件事保持審慎。它不是安全保證，但確實能防止「把所有東西都洩漏出去」這個常見意外。

替換不帶任何型別資訊，所以值到手的時候就是字串。如果你需要布林值或數字，就必須自己解析，例如用 Number(import.meta.env.VITE_PORT)。Vite 不會嘗試推斷型別，因為那需要求值運算式，會破壞簡單、可預測的替換模型。

最後，請記住 `import.meta.env.MODE` 以及 `import.meta.env.PROD`／`import.meta.env.DEV` 同樣是建置時期就固定下來的常數，但兩者遵循不同規則：`MODE` 是你傳入的 mode（透過 `--mode` 或你執行的指令），而 `PROD` 與 `DEV` 由 `NODE_ENV` 決定——只有當 `NODE_ENV` 為 `production` 時 `PROD` 才為 true，而 `DEV` 永遠是 `PROD` 的相反值。它們讓你寫出在正式建置時會被死碼消除的條件式程式碼，這往往比執行時期的檢查更好。心智模型是：Vite 中的環境變數是巨集，不是查詢。

## Key Takeaway

VITE_-prefixed variables reach client code as strings — globals on `import.meta.env` in dev, inlined string literals in a build — so the same bundle cannot be reconfigured after deployment; rebuild for each environment.

## Related Concepts
- import.meta.env
- Compile-time substitution

## Diagram
```mermaid
flowchart TD
    A[env file with VITE prefix] --> B[exposed via import meta env]
    B --> C[dev global or static replacement at build]
    C --> D[string literal in bundle]
    D --> E[browser runtime]
    E --> F[no env lookup]
    B --> G[non prefixed vars excluded]
    B --> H[values must be strings]
```
