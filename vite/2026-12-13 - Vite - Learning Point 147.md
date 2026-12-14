---
title: "2026-12-13 - Vite - Learning Point 147"
tags:
  - learning
  - vite
created: 2026-12-13
---

# Why Vite Refuses to Guess: Static Analysis and the Imports It Cannot See

## English

Vite's whole speed story rests on a bet: it can figure out what your code imports by reading the source text, without ever running it. That bet pays off almost always, but the places where it fails are worth understanding, because they produce the strangest bugs.

Consider `import('./pages/' + name + '.js')`. A human reading this knows roughly what it means, but a static analyser sees a string concatenation whose value is unknown until runtime. Vite handles this case with a special rule: it treats the leading literal portion (`./pages/`) as a glob, finds every matching file, and turns each one into a separate dynamic import in the output. This works, but it also means every file under `./pages/` gets bundled — including ones you never actually load. Worse, if the variable could resolve to something outside that directory, Vite cannot see it at all, and you get a runtime 404 in production that never appeared in development.

A second blind spot is conditional imports hidden behind runtime checks. If you write `if (window.someFeature) { await import('./legacy.js') }`, Vite will still bundle `legacy.js` because it saw the import statement, but it cannot tree-shake it away based on the condition — the condition is a runtime value, not a build-time constant. The bundle includes the module whether or not the branch ever runs. That is not a bug, it is a consequence of static analysis being static: the analyser sees syntax, not execution.

The third and most subtle blind spot is anything that computes a specifier from configuration. A common pattern is a plugin that generates virtual module ids at build time — `virtual:my-plugin/foo` — and code that imports them dynamically based on a config file. Vite will happily resolve `virtual:my-plugin/foo` if the plugin is loaded and the id is a literal, but if the id is assembled from a variable, the plugin's `resolveId` hook is never called with the right string and the import fails. The fix is usually to give the plugin a glob-friendly prefix and rely on the same partial-literal rule.

The mental model to carry is this: Vite is a text tool, not an interpreter. It knows what you wrote, not what your code will do. Every time you write a dynamically constructed import path, ask yourself whether the analyser can recover the set of possible targets from the literal parts. If it can, you get a working build with some over-inclusion. If it cannot, you get a failure that only shows up in production, because development is forgiving in ways the build is not.

## 中文

Vite 整套速度故事都押在一個賭注上：它可以只讀原始碼文字、完全不執行程式，就搞清楚你的程式 import 了什麼。這個賭注幾乎每次都贏，但輸的地方值得理解，因為那裡會生出最詭異的 bug。

想想 `import('./pages/' + name + '.js')`。人讀這個知道大概什麼意思，但靜態分析器看到的是一個字串串接，值要到執行時才知道。Vite 對這種情況有特別規則：它把開頭的字面部分（`./pages/`）當成一個 glob，找出所有符合的檔案，並在輸出裡把每一個都變成獨立的動態 import。這能用，但也意味著 `./pages/` 底下每個檔案都會被打包——包括你根本不會載入的那些。更糟的是，如果那個變數有可能解析到該目錄以外的東西，Vite 完全看不到，於是你會在生產環境拿到一個開發時從未出現的執行時 404。

第二個盲點是藏在執行時判斷後面的條件式 import。如果你寫 `if (window.someFeature) { await import('./legacy.js') }`，Vite 還是會把 `legacy.js` 打包進去，因為它看到了那條 import 陳述；但它沒辦法根據那個條件做 tree-shaking——條件是執行時的值，不是建置期常數。不管那個分支跑不跑，模組都會進 bundle。這不是 bug，而是「靜態分析就是靜態的」這個事實的後果：分析器看到的是語法，不是執行。

第三個、也是最微妙的盲點，是任何從設定計算出來的 specifier。常見的模式是某個外掛在建置期產生虛擬模組 id——`virtual:my-plugin/foo`——然後程式根據一份設定檔動態 import 它們。如果外掛有載入、id 是字面值，Vite 會很樂意解析 `virtual:my-plugin/foo`；但如果 id 是用變數拼出來的，外掛的 `resolveId` hook 就永遠不會被用正確的字串呼叫，import 於是失敗。解法通常是給外掛一個適合 glob 的前綴，靠同一條「部分字面值」規則。

要帶著走的心智模型是這樣：Vite 是文字工具，不是直譯器。它知道你寫了什麼，不知道你的程式會做什麼。每次你寫動態組出來的 import 路徑，就問自己：分析器能不能從字面部分還原出所有可能的目標？能，你會得到一個可用、但稍微過度包含的建置；不能，你會得到一個只在生產環境才冒出來的失敗，因為開發環境在許多方面比建置寬容。

## Key Takeaway

Vite's analyser reads syntax rather than running code, so any import specifier built from runtime values is either over-included via partial-literal globbing or silently missed.

## Related Concepts
- Static Analysis
- Dynamic Import

## Diagram
```mermaid
flowchart TD
    A[Source Code] --> B[Static Analysis]
    B --> C{Import Specifier}
    C --> D[Literal Path]
    C --> E[Concatenated Path]
    C --> F[Runtime Condition]
    D --> G[Resolve Directly]
    E --> H[Glob All Matches]
    F --> I[Bundle Whole Module]
    G --> J[Output Bundle]
    H --> J
    I --> J
```
