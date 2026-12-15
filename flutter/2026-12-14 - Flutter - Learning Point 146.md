---
title: "2026-12-14 - Flutter - Learning Point 146"
tags:
  - learning
  - flutter
created: 2026-12-14
---

# Custom Lint Rules and Analyzer Plugins: Teaching the Compiler Your Team's Conventions

## English

Flutter ships with the flutter_lints package, which bundles a curated set of analyzer rules such as prefer_const_constructors and avoid_print. Those cover the common cases, but every mature team accumulates conventions that no built-in lint expresses: 'never call Navigator directly outside the router package', 'every public widget must have a key parameter', 'our API client must be constructed through the service locator'. The analyzer supports custom lint rules through the plugin system, and writing one is a surprisingly approachable way to enforce architectural decisions automatically.

A custom lint is a Dart package that depends on analyzer and custom_lint (the community-maintained plugin host that makes custom lints work with the standard tooling). You write a class extending DartLintRule or a similar base, implement a visitor that walks the resolved AST, and report a diagnostic when the pattern matches. The analyzer gives you type information, not just syntax, so you can detect calls to a specific class's method rather than any method with the same name. That is the key advantage over regex-based checks in CI: you get semantic matching without false positives from similarly named symbols.

Setting it up involves a few moving parts. The lint package is published or path-referenced, the app's analysis_options.yaml enables the plugin under the analyzer's plugins section, and each lint rule is enabled by name under a dedicated custom_lint: rules: section rather than in the standard linter: rules: list. Note that running dart analyze does not pick up custom lint rules at all — you run dart run custom_lint for that — while the IDE does surface them, with the same squiggles as built-in lints and quick fixes if you implement the Fix interface. One caveat worth knowing: the custom_lint package is no longer under active development — its upstream repository has been archived and the last published release is 0.8.x — so for new work the analyzer-plugin ecosystem (packages built on analysis_server_plugin) is the direction the Dart team documents. That last part matters: a lint that tells you what is wrong but not how to fix it gets ignored, while one that offers a one-click fix becomes part of the workflow.

The cost is maintenance. The analyzer's API is explicitly unstable; each major Dart SDK release can break custom lint implementations, so a team that adopts custom lints is signing up to update them on every SDK bump. The pragmatic stance is to write lints only for rules that are genuinely load-bearing, document why each exists, and treat them as code that needs tests. A small, well-tested set of three or four lints that catch real architectural drift is worth more than twenty aspirational rules that everyone suppresses.

## 中文

Flutter 內建 flutter_lints package，入麵包咗一套精選嘅 analyzer 規則，例如 prefer_const_constructors 同 avoid_print。呢啲規則覆蓋常見情況，但每個成熟團隊都會累積一啲內建 lint 表達唔到嘅慣例：「唔準喺 router package 以外直接呼叫 Navigator」、「每個公開 widget 都要有 key 引數」、「我哋嘅 API client 一定要經 service locator 建構」。Analyzer 透過外掛系統支援自訂 lint 規則，而寫一個自訂 lint 其實出奇地平易近人，係自動執行架構決策嘅好方法。

自訂 lint 係一個 Dart package，相依 analyzer 同 custom_lint（社群維護嘅外掛宿主，令自訂 lint 可以同標準工具鏈一齊用；留意此 package 已停止活躍開發，上游倉庫已被封存，最後發佈版本為 0.8.x，新項目宜考慮以 analyzer-plugin 生態（即建基於 analysis_server_plugin 嘅 package）為方向）。你寫一個類別繼承 DartLintRule 或類似基底，實作一個 visitor 去行已解析嘅 AST，當模式吻合就報告一個 diagnostic。Analyzer 畀你嘅係型別資訊，唔止語法，所以你可以偵測對某個特定類別方法嘅呼叫，而唔係任何同名方法。呢個就係佢勝過 CI 入面 regex 檢查嘅關鍵：語意匹配，唔會因為同名符號而誤報。

設定涉及幾個環節。Lint package 要釋出或者用 path 引用，app 嘅 analysis_options.yaml 要喺 analyzer 嘅 plugins 區段啟用外掛，而每條 lint 規則就要喺獨立嘅 custom_lint: rules: 區段用名啟用，而唔係放喺標準嘅 linter: rules: 清單。留意 dart analyze 其實完全唔會載入自訂 lint 規則——要行 dart run custom_lint 先得——但 IDE 會顯示佢哋，同內建 lint 一樣有波浪線，如果你實作咗 Fix 介面仲會有快速修復。最後呢點好重要：一條只話你知錯乜但唔教你點改嘅 lint 會被人無視，而一條提供一鍵修復嘅 lint 就會融入工作流程。

代價係維護。Analyzer 嘅 API 明確標明唔穩定；每個 Dart SDK 大版本都可能整爛自訂 lint 實作，所以採用自訂 lint 嘅團隊等於承諾每次 SDK 升級都要更新佢哋。務實嘅立場係：只為真正關鍵嘅規則寫 lint，記錄每條存在嘅原因，並且當佢哋係需要測試嘅程式碼。三、四條測試良好、捉到真正架構漂移嘅 lint，比二十條個個都 suppress 嘅理想主義規則更有價值。

## Key Takeaway

Custom analyzer lints let you encode architectural rules as semantic checks with quick fixes, but they are SDK-unstable code that must be maintained and tested like any other.

## Related Concepts
- analysis_options.yaml
- custom_lint

## Diagram
```mermaid
flowchart TD
    A[Lint Package] --> B[analysis_options.yaml]
    B --> C[Enable Plugin]
    C --> D[Enable Rules By Name]
    D --> E[Run dart analyze or IDE]
    E --> F[Resolved AST Visitor]
    F --> G[Type Aware Match]
    G --> H[Diagnostic and Quick Fix]
```
