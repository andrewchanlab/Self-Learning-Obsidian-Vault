---
title: "2026-11-26 - Vite - Learning Point 97"
tags:
  - learning
  - vite
created: 2026-11-26
---

# Build-Time Constants Versus Runtime Values: The Line Vite Cannot Cross

## English

A bundler is a program that reasons about your code before it runs. Everything it can do — tree shaking, constant folding, dead-branch elimination — depends on it being able to evaluate an expression at build time. The most important mental model in Vite is knowing exactly where that ability stops, because the boundary is where surprising behaviour lives.

Consider `import.meta.env.MODE`. Vite replaces this with a string literal during the build, so `if (import.meta.env.MODE === 'production') { ... }` becomes `if ('production' === 'production') { ... }`, which a minifier collapses to `if (true)`, which lets the other branch be dropped entirely. The same mechanism powers `define`, where you declare custom constants that get textually substituted. The substitution is textual and happens before minification, which is why the value must be a valid expression: replacing an identifier with a bare string without quotes produces broken code, so Vite serialises values for you.

Now consider `const env = import.meta.env; if (env.MODE === 'production')`. This looks equivalent but is not. Vite can replace the literal token `import.meta.env.MODE`, but it cannot follow the value through a variable and prove what `env.MODE` will be — that requires whole-program analysis the bundler does not attempt. The result is that the branch survives into the output and the dead code is shipped. This is the single most common way developers accidentally defeat tree shaking: by aliasing a build-time constant into a runtime variable.

The same boundary appears with dynamic imports. `import('./pages/' + name + '.js')` cannot be statically resolved, so Vite cannot know which files to include; it either warns or, with `import.meta.glob`, requires you to enumerate the candidates explicitly so it can generate the mapping at build time. A function call that returns a module specifier is equally opaque. The bundler is not being lazy — it is doing exactly what a static analyser can do, and no more.

The practical rule is: keep build-time decisions in syntactic positions the bundler can see. Use `import.meta.env.X` directly in the condition, not through an intermediate binding. Use `import.meta.glob` instead of string concatenation when the set of files is known. Use `define` for constants that must be inlined. When you find yourself wondering why dead code shipped, the question to ask is not 'did tree shaking fail?' but 'could a static analyser have known this value at build time?' If the answer is no, the code was never dead as far as the bundler could tell.

## 中文

打包器是一個在程式碼執行之前就對它進行推理的程式。它能做的一切——搖樹、常數折疊、死分支消除——都取決於它能否在建置時求出某個運算式的值。Vite 中最重要的心智模型，就是清楚知道這種能力在哪裡停止，因為那條界線正是意外行為的所在。

想想 `import.meta.env.MODE`。Vite 在建置時把它替換成一個字串字面量，於是 `if (import.meta.env.MODE === 'production') { ... }` 變成 `if ('production' === 'production') { ... }`，壓縮器再把它收成 `if (true)`，另一條分支就整個被丟掉。同樣的機制支撐 `define`：你宣告自訂常數，它們會被文字替換。替換是文字性的、發生在壓縮之前，所以值必須是合法的運算式：把識別字換成沒有引號的裸字串會產生壞掉的程式碼，因此 Vite 會替你序列化值。

現在想想 `const env = import.meta.env; if (env.MODE === 'production')`。這看起來等價，其實不然。Vite 能替換字面上的 `import.meta.env.MODE` 這個 token，但它無法讓值穿過一個變數、再去證明 `env.MODE` 會是什麼——那需要整程式分析，打包器並不會嘗試。結果就是那條分支存活到輸出裡，死碼被一起送出。這是開發者意外破壞搖樹最常見的方式：把建置期常數別名進一個執行期變數。

同樣的界線也出現在動態匯入上。`import('./pages/' + name + '.js')` 無法被靜態解析，所以 Vite 無法知道該納入哪些檔案；它要不是發出警告，就是要求你用 `import.meta.glob` 明確列舉候選檔案，好讓它在建置時產生對照表。一個回傳模組識別字的函式呼叫同樣不透明。打包器不是偷懶——它只是做到靜態分析器所能做的，不會更多。

實務上的原則是：把建置期的判斷放在打包器看得見的語法位置上。直接在條件裡用 `import.meta.env.X`，不要經過中間綁定。當檔案集合已知時，用 `import.meta.glob` 而不是字串串接。對於必須被內聯的常數，用 `define`。當你納悶死碼為何被送出時，該問的不是「搖樹是不是失效了？」，而是「靜態分析器在建置時有可能知道這個值嗎？」如果答案是否定的，那麼對打包器而言，那些程式碼從來就不是死的。

## Key Takeaway

Tree shaking only works on values a static analyser can prove at build time, so aliasing import.meta.env into a variable silently ships dead code.

## Related Concepts
- Tree Shaking in Vite
- Glob Imports and import.meta.glob

## Diagram
```mermaid
flowchart TD
    A[Source code] --> B{Build time evaluable}
    B -->|Yes| C[Replace with literal]
    C --> D[Constant folding]
    D --> E[Dead branch removed]
    B -->|No| F[Value stays runtime]
    F --> G[Branch survives]
    G --> H[Dead code shipped]
```
