---
title: "2026-11-19 - Vite - Learning Point 75"
tags:
  - learning
  - vite
created: 2026-11-19
---

# The Module Graph Is a Graph of Files, Not of Values: Why Vite Cannot See Through Your Variables

## English

Vite builds a module graph by reading your source files and parsing their import statements. Every node is a file path; every edge is an import specifier. This graph is what lets Vite know that editing Button.vue should invalidate Button.vue and the HMR boundary that accepts it, and nothing else. But a graph of files is a very different thing from a graph of runtime values, and confusing the two is the source of a whole family of surprises. Vite is a static analyser: it reads syntax, not execution. It can see import './a.js' and import x from './b.js' because those strings are literals sitting in the source. It cannot see which module a variable will point to at runtime, because that would require running your program.

Consider import(somePath) where somePath is a variable computed from user input or an API response. Vite cannot resolve it at build time, so during production bundling the bundler has to make a choice (since Vite 8 that bundler is Rolldown, which replaced Rollup): either warn that the dynamic import cannot be analysed and leave it as a runtime import, or, in some configurations, fail the build. In development the browser resolves the URL at runtime, so it may appear to work — another dev-versus-prod divergence. The pattern import(`./locales/${lang}.json`) is a partial exception: many bundlers, including Vite's bundling pipeline, can handle a template literal with a static prefix by globbing all files under that prefix and generating a map. But that only works because the prefix is a literal; the moment the prefix itself is a variable, the analysis collapses.

The same limitation explains why conditional requires and dynamic property access defeat tree shaking. If you write const mod = await import('./' + name), the bundler must include every candidate file it can find, because it cannot prove which one is needed. If you write export * from './icons' and then access icons[name], the bundler cannot know which named exports are live, so it conservatively keeps them all. Developers often blame the bundler for "failing to tree shake," when in fact the code expressed a runtime dependency that no static tool could resolve without executing it. The fix is to make the dependency static: write an explicit map of names to dynamic imports, or use a glob import API that generates the map for you at build time.

There is a related consequence for circular imports. Because the graph is built from file edges, a cycle A → B → A is visible to Vite and to the bundler, and it will be preserved. At runtime, ES module semantics mean that the binding exists but may be uninitialised when one module's top-level code runs before the other finishes evaluating — the infamous "Cannot access before initialization" error. Vite does not break the cycle for you; it faithfully reproduces the module semantics the language specifies. Understanding that the graph is about files, and that execution order is a separate concern, makes these errors far less mysterious.

Practically, this means you should treat every import specifier as something a machine will read without running your code. Literal paths, static template prefixes, and explicit maps are analysable; computed strings, object property lookups on namespace objects, and indirect re-exports are not. When something behaves differently after a build, ask first whether the import was ever statically knowable. If it was not, no amount of configuration will make the bundler see it — you have to reshape the code so the dependency is expressed in syntax rather than in runtime values.

## 中文

Vite 透過讀取你的原始檔並解析其中的 import 語句來建立模組圖。每個節點是一條檔案路徑；每條邊是一個 import 指定子（specifier）。這張圖讓 Vite 知道：編輯 Button.vue 應該使 Button.vue 以及接受它的 HMR 邊界失效，其他一概不動。但「檔案的圖」與「執行期值的圖」是兩件非常不同的事，把兩者混淆就會產生一整族令人意外的行為。Vite 是靜態分析器：它讀語法，不讀執行。它看得到 import './a.js' 與 import x from './b.js'，因為那些字串是躺在原始碼裡的文字常量。它看不到某個變數在執行期會指向哪個模組，因為那需要真的把你的程式跑起來。

想想 import(somePath)，而 somePath 是由使用者輸入或 API 回應計算出來的變數。Vite 在建置時無法解析它，所以在生產打包時打包器必須做選擇（自 Vite 8 起，打包器是取代 Rollup 的 Rolldown）：要麼警告這個動態 import 無法分析、把它留作執行期 import，要麼在某些設定下讓建置失敗。在開發時，瀏覽器會在執行期解析該網址，所以它看起來能運作——又一次開發與生產的落差。import(`./locales/${lang}.json`) 這種寫法是部分例外：包括 Vite 的打包管線在內的許多打包器，可以處理「有靜態字首的模板字串」，方法是把該字首下所有檔案 glob 起來並生成一張對應表。但那只是因為字首是字面量；一旦字首本身是變數，分析就崩解。

同樣的限制解釋了為何條件式 require 與動態屬性存取會打敗 tree shaking。若你寫 const mod = await import('./' + name)，打包器必須納入它找得到的每一個候選檔案，因為它無法證明哪一個會被用到。若你寫 export * from './icons' 然後存取 icons[name]，打包器無法知道哪些具名匯出是活的，於是保守地全部保留。開發者常怪打包器「沒有做 tree shaking」，但其實程式碼表達了一個執行期依賴，任何靜態工具不執行它都無法解析。解法是把依賴靜態化：寫一張名稱到動態 import 的明確對照表，或使用能在建置時替你生成對照表的 glob import API。

這對迴圈 import 有相關後果。因為圖是由檔案邊構成，A → B → A 的迴圈對 Vite 與打包器都是可見的，並且會被保留。在執行期，ES 模組語意意味著繫結存在，但當某個模組的頂層程式碼在另一模組尚未求值完成前就執行時，該繫結可能尚未初始化——這就是惡名昭彰的「Cannot access before initialization」錯誤。Vite 不會替你打破迴圈；它忠實重現語言規定的模組語意。理解這張圖談的是檔案、而執行順序是另一回事，就能讓這些錯誤不再那麼神秘。

實務上，這意味著你應該把每個 import 指定子都當成「機器會在未執行你程式碼的情況下讀取」的東西。字面路徑、靜態模板字首、明確對照表都是可分析的；計算字串、對名稱空間物件做屬性查詢、間接再匯出則不是。當某個東西在建置後行為不同，先問：這個 import 從頭到尾是否可靜態得知？若否，任何設定都無法讓打包器看見它——你必須重塑程式碼，讓依賴以語法表達，而不是以執行期值表達。

## Key Takeaway

Vite's module graph is built from literal import syntax, so any dependency expressed as a runtime value is invisible to it — make imports static if you want bundling, HMR, and tree shaking to work.

## Related Concepts
- Static analysis
- Dynamic import

## Diagram
```mermaid
flowchart TD
    A[Source Files] --> B[Parse Import Statements]
    B --> C[Module Graph of Files]
    C --> D[Literal Specifier Resolved]
    C --> E[Variable Specifier Unresolved]
    E --> F[Dev Browser Resolves Runtime]
    E --> G[Prod Bundler Cannot Analyse]
    G --> H[Warn or Fail Build]
```
