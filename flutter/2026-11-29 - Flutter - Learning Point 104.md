---
title: "2026-11-29 - Flutter - Learning Point 104"
tags:
  - learning
  - flutter
created: 2026-11-29
---

# The Dart Tooling Ecosystem: analyzer, dart format, dart fix, and Lint Rules

## English

Flutter apps are Dart apps, and Dart ships with a surprisingly complete toolchain that many Flutter developers never fully explore. The `dart` command itself has subcommands — `dart analyze`, `dart format`, `dart fix`, `dart run`, `dart compile` — each doing one job well. Learning which tool does what turns the vague feeling of "my code feels messy" into a concrete set of fixes you can run in seconds.

The analyzer is the static analysis engine behind every red squiggle in your editor. It parses your code, resolves types, and reports issues graded by severity: errors (won't compile), warnings (will compile but probably wrong), and lints (style and best-practice hints). `dart analyze` runs it from the command line, which is what CI does. The rules it applies come from an `analysis_options.yaml` file at your project root. Flutter's `flutter create` puts a minimal one there by default, but the community-standard starting point is `package:flutter_lints`, which bundles a curated set of rules — prefer const constructors, avoid print in production, use key parameters, and so on. You include it with an `include:` line and then override individual rules under a `linter: rules:` section.

`dart format` is the formatter — the same one your editor runs on save if you've enabled it. It is opinionated and non-configurable by design (the only knob is line length), which is the point: it ends formatting debates. The `--set-exit-if-changed` flag makes it useful in CI, where you can fail the build if anyone committed unformatted code. `dart fix` is the newcomer and the most underused: it reads the analyzer's diagnostics and applies automated fixes. Run `dart fix --dry-run` first to see what it would change, then `dart fix --apply` to do it. This is enormously useful after a Flutter upgrade, when the analyzer starts flagging deprecated APIs — `dart fix` will often rewrite them to the new form automatically.

Lint rules are worth understanding because they encode opinions. Some are strict correctness rules (using a `BuildContext` across an `await` is flagged because the widget may be gone by the time the await returns). Others are stylistic (prefer single quotes, sort constructors first). The Flutter team's `flutter_lints` package is deliberately conservative — it will not flag things that are merely a matter of taste. Teams with strong conventions often add `package:very_good_analysis` or write custom rules via the `custom_lint` package, which lets you write your own lints in Dart and run them in the same pipeline.

The upshot is that Flutter's developer experience is not just hot reload — it is a full static-analysis stack that catches bugs before they run. If you're not running `dart analyze` and `dart format --set-exit-if-changed` in CI, you're leaving a lot of free correctness on the table. And if you've never run `dart fix`, try it on any older project — you'll be surprised how much it cleans up.

## 中文

Flutter app 就是 Dart app，而 Dart 內建的工具鏈完整得令人意外，很多 Flutter 開發者從未完整探索過。`dart` 指令本身就有子指令——`dart analyze`、`dart format`、`dart fix`、`dart run`、`dart compile`——每個都專心做好一件事。搞清楚哪個工具負責什麼，就能把「我的程式碼感覺很亂」這種模糊感受，變成幾秒鐘就能跑完的具體修正清單。

分析器（analyzer）就是編輯器裡每一條紅色波浪線背後的靜態分析引擎。它解析你的程式碼、解析型別，並依嚴重程度回報問題：錯誤（編譯不過）、警告（編譯得過但很可能有錯）、以及 lint（風格與最佳實務提示）。`dart analyze` 就是從命令列執行它，CI 跑的就是這個。它套用的規則來自專案根目錄的 `analysis_options.yaml`。`flutter create` 預設會放一個極簡版本，但社群標準的起點是 `package:flutter_lints`，它打包了一套精選規則——偏好 const 建構子、避免在正式環境用 print、使用 key 引數等等。你用一行 `include:` 引入它，然後在 `linter: rules:` 區段底下覆寫個別規則。

`dart format` 是格式化工具——如果你有開啟，編輯器存檔時跑的就是同一個。它刻意設計成有意見、不可設定（唯一的旋鈕是行長度），這正是重點：它終結了格式之爭。`--set-exit-if-changed` 旗標讓它在 CI 裡很有用，只要有人簽入未格式化的程式碼就能讓建置失敗。`dart fix` 是較新的成員，也是最被低估的：它讀取分析器的診斷，並套用自動修正。先跑 `dart fix --dry-run` 看它會改什麼，再跑 `dart fix --apply` 實際執行。這在 Flutter 升級後特別有用，因為分析器開始標記棄用 API 時，`dart fix` 常常能自動改寫成新形式。

Lint 規則值得理解，因為它們編碼了各種意見。有些是嚴格的正確性規則（跨 `await` 使用 `BuildContext` 會被標記，因為 await 回來時 widget 可能已經不存在了）。有些則是風格性的（偏好單引號、建構子排最前）。Flutter 團隊的 `flutter_lints` 套件刻意保守——不會標記純粹是口味問題的東西。有強烈慣例的團隊常會加上 `package:very_good_analysis`，或透過 `custom_lint` 套件寫自訂規則，讓你能用 Dart 寫自己的 lint，並在同一條流水線裡執行。

結論是：Flutter 的開發者體驗不只是 hot reload——它是一整套靜態分析堆疊，能在程式碼執行前就抓到 bug。如果你沒在 CI 裡跑 `dart analyze` 和 `dart format --set-exit-if-changed`，你就白白浪費了很多免費的正確性。而如果你從沒跑過 `dart fix`，拿任何一個舊專案試試看——你會驚訝它清掉多少東西。

## Key Takeaway

Flutter's quality story rests on a full Dart tooling stack — analyzer, formatter, and automated fixes — that catches bugs and enforces conventions long before the app runs.

## Related Concepts
- The Dart Language Itself: Why Flutter Chose It
- Pub, Version Solving, and the Reproducibility of Flutter Builds

## Diagram
```mermaid
flowchart TD
    A[Dart source code] --> B[dart analyze]
    B --> C[Analyzer diagnostics]
    C --> D[Errors warnings lints]
    D --> E[dart fix dry run]
    E --> F[dart fix apply]
    F --> G[Auto fixed code]
    A --> H[dart format]
    H --> G
```
