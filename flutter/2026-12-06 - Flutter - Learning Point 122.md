---
title: "2026-12-06 - Flutter - Learning Point 122"
tags:
  - learning
  - flutter
created: 2026-12-06
---

# The Dart Analyzer as a Design Tool: Lints, Fixes, and the Rules That Shape Codebases

## English

Most people treat the analyzer as a syntax checker that turns red squiggles on when you typo a variable name. In reality it is a static analysis engine that understands Dart's type system, control flow, and nullability deeply enough to catch bugs before the app runs—and its rules can be configured to encode a team's design taste. The `analysis_options.yaml` file at the root of your project is where this happens. `include: package:flutter_lints/flutter.yaml` pulls in a curated set of rules maintained by the Flutter team; you can then add, remove, or downgrade rules to match your team's preferences.

Lints fall into three broad categories. Style lints (like `prefer_const_constructors`, `use_key_in_widget_constructors`, `sort_child_properties_last`) enforce consistency and often catch real performance issues—`const` constructors let Flutter skip rebuilding, and putting `child:` last is a readability convention that most Flutter code follows. Correctness lints (like `avoid_print`, `unawaited_futures`, `use_build_context_synchronously`) catch actual bugs: calling `print` in production, forgetting to await a `Future`, or using a `BuildContext` after an `await` when the widget may have been disposed. Design lints (like `prefer_final_fields`, `avoid_unnecessary_containers`) push toward idioms that scale.

The most underused feature is `dart fix`. Most lints have machine-applicable fixes attached, and `dart fix --apply` rewrites your code automatically. This turns a codebase-wide cleanup—say, migrating to a new API or fixing a hundred `use_build_context_synchronously` warnings—from a weekend project into a single command followed by a code review. Combined with `dart format` (which is not a lint but a formatter with no configuration options, deliberately), the analyzer becomes a tool that writes code for you.

The subtle risk is lint fatigue. Turning on every rule in every package produces hundreds of warnings that no one reads, and developers learn to ignore yellow squiggles entirely. The better strategy is to start with the Flutter default set, add rules that have caught real bugs in your codebase, and treat the analyzer as a ratchet: once a rule is clean, keep it clean. CI can run `flutter analyze --fatal-infos` to make warnings fail the build, which is the only way to keep a large codebase from drifting. The analyzer is not a nag; it is a design document that runs on every save.

## 中文

大部分人把分析器（analyzer）當成語法檢查器，只在變數名稱打錯時冒出紅色波浪線。實際上它是一個靜態分析引擎，深入理解 Dart 的型別系統、控制流程與可空性，能在 app 執行前抓到 bug——而它的規則可以設定成編碼一個團隊的設計品味。專案根目錄的 `analysis_options.yaml` 就是發生這件事的地方。`include: package:flutter_lints/flutter.yaml` 會引入 Flutter 團隊維護的一套精選規則；你可以再新增、移除或降級規則，以符合團隊偏好。

Lint 大致分三類。風格類（如 `prefer_const_constructors`、`use_key_in_widget_constructors`、`sort_child_properties_last`）強制一致性，而且常常抓到真正的效能問題——`const` 建構子讓 Flutter 跳過重建，把 `child:` 放最後則是大多數 Flutter 程式碼遵循的可讀性慣例。正確性類（如 `avoid_print`、`unawaited_futures`、`use_build_context_synchronously`）抓真正的 bug：在正式環境呼叫 `print`、忘記 await 一個 `Future`，或在 `await` 之後使用 `BuildContext` 而 widget 可能已被銷毀。設計類（如 `prefer_final_fields`、`avoid_unnecessary_containers`）則推向能規模化的慣用法。

最少人用的功能是 `dart fix`。大多數 lint 都附有機器可套用的修正，`dart fix --apply` 會自動改寫你的程式碼。這把全專案的清理——比如遷移到新 API，或修掉一百個 `use_build_context_synchronously` 警告——從週末專案變成一個指令加一次 code review。再配上 `dart format`（它不是 lint，而是一個刻意不提供設定選項的格式化器），分析器就成了替你寫程式的工具。

微妙的風險是 lint 疲勞。在每個套件裡開啟所有規則會產生幾百個沒人看的警告，開發者於是學會完全忽略黃色波浪線。更好的策略是從 Flutter 預設集開始，只加入真正在你程式庫裡抓到過 bug 的規則，並把分析器當成棘輪：一個規則清乾淨後就維持乾淨。CI 可以跑 `flutter analyze --fatal-infos`，讓警告直接讓建置失敗，這是唯一能防止大型程式庫漂移的方法。分析器不是碎碎念；它是一份每次存檔都會執行的設計文件。

## Key Takeaway

The analyzer is a design tool, not a nag: analysis_options.yaml encodes team taste, dart fix rewrites code automatically, and --fatal-infos keeps large codebases from drifting.

## Related Concepts
- The Dart Tooling Ecosystem: analyzer, dart format, dart fix, and Lint Rules
- The Build Method Contract: What Flutter Expects From build() and What It Forbids

## Diagram
```mermaid
flowchart TD
    A[analysis_options.yaml] --> B[include flutter_lints]
    A --> C[add remove downgrade rules]
    C --> D[style lints]
    C --> E[correctness lints]
    C --> F[design lints]
    D --> G[analyzer reports warnings]
    E --> G
    F --> G
    G --> H[dart fix apply rewrites code]
```
