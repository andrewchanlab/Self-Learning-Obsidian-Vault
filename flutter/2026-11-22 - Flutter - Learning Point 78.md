---
title: "2026-11-22 - Flutter - Learning Point 78"
tags:
  - learning
  - flutter
created: 2026-11-22
---

# Deferred Components: Shipping Dart Code as Downloadable Modules

## English

A normal Flutter build compiles all of your Dart into the app binary at build time, which means every feature you ever wrote ships to every user on day one. Deferred components change that: you mark a library as deferred with a Dart deferred import, and the compiler splits that code into a separate shared library that is not present in the initial install. On Android, Flutter packages those split pieces as dynamic feature modules, the same Play Store mechanism used to deliver optional parts of an app after install. When your code first touches a deferred library, the engine asks the platform to install the missing module, then the deferred code becomes loadable and your `loadLibrary()` future completes.

The key word is import. In Dart you write `import 'package:myapp/heavy_chart.dart' deferred as chart;` and then at the moment you actually need it you call `await chart.loadLibrary();`. Until that call resolves, the symbols from that library do not exist in memory. This is not lazy evaluation of a function; it is a genuine absence of code. The compiler must therefore be conservative: anything reachable from a deferred library is pulled into that deferred unit, and a deferred library cannot be imported normally elsewhere without defeating the split.

This is not the same as code push. Flutter cannot ship arbitrary new Dart logic to an already-installed app, because the engine executes ahead-of-time compiled machine code, and Apple's App Store rules forbid downloading executable code that changes app behaviour. Deferred components work within the store's rules because the split modules are signed, reviewed artifacts delivered through the platform's own installer, and the set of possible modules is fixed at build time. You are choosing which pre-built chunk loads when, not writing new code after release.

The practical cost is real. Each deferred unit adds build complexity, and the Play Store delivery path means this is Android-centric; other platforms do not have an equivalent story today. You also pay a latency cost: the first time a user opens the heavy screen, they wait for a download and install, so you need loading UI and a fallback. And you must keep the split boundary clean, because a stray normal import from your main code into the deferred library silently merges it back into the base binary and you lose the benefit without any error.

When is it worth it? Think of a rarely used but heavy feature: an AR try-on, a PDF editor, an offline map renderer, a language pack. The rule of thumb is that the feature must be both large in code or asset terms and rare in usage, otherwise you are trading install size for a worse first-run experience for most users. Measure with build output and DevTools before committing; if the deferred library is small, the complexity is not repaid.

## 中文

一般 Flutter 建置會把你所有 Dart 程式碼喺建置時編譯入 App 二進位檔，即係你寫過嘅每一個功能，第一日就會送到每一個使用者手上。Deferred components 就改變咗呢件事：你用 Dart 嘅 deferred import 將某個 library 標記為延遲載入，編譯器就會將嗰部分程式碼拆成一個獨立嘅共享函式庫，唔會出現喺初次安裝嘅檔案入面。喺 Android 上，Flutter 會將呢啲拆分出嚟嘅部分包成 dynamic feature module，即係 Play Store 本身用嚟喺安裝後先交付 App 可選部分嘅同一套機制。當你嘅程式碼第一次接觸到延遲 library 時，引擎會要求平臺安裝缺少嘅模組，之後延遲程式碼就變得可以載入，你嘅 `loadLibrary()` future 亦會完成。

關鍵詞係 import。喺 Dart 你寫 `import 'package:myapp/heavy_chart.dart' deferred as chart;`，然後喺真正需要嘅時候先呼叫 `await chart.loadLibrary();`。喺嗰個呼叫完成之前，嗰個 library 嘅符號根本唔存在喺記憶體入面。呢個唔係函式嘅惰性求值，而係程式碼真正唔存在。所以編譯器一定要保守：任何由延遲 library 可達嘅嘢都會被拉入嗰個延遲單元，而一個延遲 library 亦唔可以喺其他地方用普通方式 import，否則拆分就失效。

呢個同 code push 唔一樣。Flutter 唔可以喺已安裝嘅 App 上任意推送新嘅 Dart 邏輯，因為引擎執行嘅係 ahead-of-time 編譯出嚟嘅機器碼，而 Apple App Store 嘅規則禁止下載會改變 App 行為嘅可執行程式碼。Deferred components 之所以喺商店規則下行得通，係因為拆分模組係已簽署、已審核嘅產物，經平臺自己嘅安裝器交付，而可能出現嘅模組集合喺建置時已經固定。你係喺揀邊個預先建好嘅 chunk 幾時載入，而唔係喺釋出之後先寫新程式碼。

實際代價係真實嘅。每個延遲單元都會增加建置複雜度，而 Play Store 交付路徑意味住呢件事以 Android 為主；其他平臺今日未有對等嘅做法。你亦要付延遲成本：使用者第一次開嗰個重型畫面時，要等下載同安裝，所以你需要載入中嘅 UI 同後備方案。而且你一定要保持拆分邊界乾淨，因為主程式碼只要有一個唔小心嘅普通 import 指去延遲 library，就會靜靜雞將佢合併返入基礎二進位檔，你失去好處但唔會有任何錯誤提示。

幾時值得做？想像一個好少用但好重型嘅功能：AR 試戴、PDF 編輯器、離線地圖渲染、語言包。經驗法則是：功能要同時喺程式碼或資產上夠大，而且使用頻率夠低，否則你只係用安裝大小換取大多數使用者更差嘅首次體驗。落決定之前用建置輸出同 DevTools 量度；如果延遲 library 本身細，呢啲複雜度係唔會回本嘅。

## Key Takeaway

Deferred components split pre-built Dart code into store-delivered modules so heavy, rarely used features load on demand, but they are not code push and only pay off for genuinely large, genuinely rare features.

## Related Concepts
- Ahead-of-time compilation in Flutter
- Android dynamic feature modules

## Diagram
```mermaid
flowchart TD
    A[Build Time] --> B[Mark Library Deferred]
    B --> C[Compiler Splits Code]
    C --> D[Separate Shared Library]
    D --> E[Initial Install Without Module]
    E --> F[Code Calls loadLibrary]
    F --> G[Platform Installs Module]
    G --> H[Deferred Code Loadable]
```
