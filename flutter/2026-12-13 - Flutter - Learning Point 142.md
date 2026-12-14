---
title: "2026-12-13 - Flutter - Learning Point 142"
tags:
  - learning
  - flutter
created: 2026-12-13
---

# Naming, Linting, and Code Style: The Conventions Flutter Enforces and Why

## English

Flutter has an unusually opinionated style, and much of it is enforced by the analyzer rather than by argument. Open any Flutter source file and you will see `lowerCamelCase` for variables and methods, `UpperCamelCase` for classes and widgets, `snake_case` for file names, and `SCREAMING_CAPS` only for compile-time constants. This is not arbitrary: Dart's style guide documents it, and `flutter analyze` will flag deviations. The most visible rule is that widget classes are named after what they are, not what they do — `ElevatedButton`, not `ButtonWidget` — because a widget is a noun, a description of a piece of UI, and the class name is how it appears in the tree.

Beyond naming, the `flutter_lints` package (included by default in new projects) turns on a curated set of analyzer rules. Examples include `prefer_const_constructors`, which suggests marking widget constructors `const` when possible so the element tree can skip rebuilding them; `use_key_in_widget_constructors`, which forces every widget to accept a `Key` so it can be identified in lists and animations; and `avoid_print`, which nudges you toward `debugPrint` or a logging package that respects release mode. These lints are not aesthetic preferences — each one encodes a real performance or correctness concern that Flutter's team learned the hard way.

Run `dart format .` and your code is rewritten to a canonical layout: two-space indentation, trailing commas preserved, line breaks chosen by the formatter. The formatter is deliberately non-configurable in Dart — there is no `.prettierrc` equivalent — because the team believes that arguments about formatting are a waste of human attention. This is a philosophical stance worth understanding: it means pull requests never contain whitespace churn, and code review can focus on logic. The cost is that you occasionally disagree with a line break, and you learn to live with it.

The `analysis_options.yaml` file is where you customise this. You can include a lint set, exclude generated files, silence specific rules, and — importantly — elevate certain warnings to errors so they fail CI. A common pattern is to include `package:flutter_lints/flutter.yaml` and then add stricter rules on top, such as `always_declare_return_types` or `prefer_final_locals`. Treat this file as part of your project's contract: it documents what the team has agreed to care about. When a new rule causes a hundred warnings, that is a signal to fix them rather than disable the rule — the rule was added because someone shipped a bug.

Finally, `dart fix --apply` will automatically rewrite code to satisfy many lints, which makes adopting stricter rules far less painful than it used to be. Combine this with IDE integration and you get a workflow where the editor shows the problem, `dart fix` offers the correction, and `dart format` cleans up. The result is a codebase where style is not a matter of taste but of tooling, and where the tooling is tuned to Flutter's specific performance model — const widgets, keys, and explicit types all exist for reasons you can trace back to the render pipeline.

## 中文

Flutter 的風格異常地有主見，而且大部分是靠分析器強制執行，而不是靠辯論。打開任何 Flutter 原始碼，你會看到變數與方法用 `lowerCamelCase`、類別與 widget 用 `UpperCamelCase`、檔名用 `snake_case`，只有編譯期常數才用 `SCREAMING_CAPS`。這不是任意規定：Dart 的風格指南有明文記載，而 `flutter analyze` 會標出偏離。最顯眼的規則是以「它是什麼」而非「它做什麼」來命名 widget 類別——`ElevatedButton` 而不是 `ButtonWidget`——因為 widget 是名詞，是某段 UI 的描述，類別名就是它在樹裡的名字。

除了命名，`flutter_lints` 套件（新專案預設包含）會開啟一套精選的分析器規則。例如 `prefer_const_constructors` 建議在可能時把 widget 建構子標成 `const`，讓 element 樹能跳過重建；`use_key_in_widget_constructors` 強制每個 widget 接受 `Key`，方便在清單與動畫中辨識；`avoid_print` 則把你推向 `debugPrint` 或尊重 release 模式的日誌套件。這些 lint 不是美感偏好，每一條都編碼了一個真實的效能或正確性顧慮，是 Flutter 團隊踩過坑才學到的。

執行 `dart format .`，程式碼會被重寫成標準排版：兩格縮排、保留尾逗號、換行由格式化器決定。Dart 的格式化器刻意不可設定——沒有 `.prettierrc` 這種東西——因為團隊認為爭論排版是浪費人類注意力。這個哲學立場值得理解：它意味著 pull request 永遠不會有空白字元的噪音，程式碼審查可以專注在邏輯上。代價是你偶爾會不同意某個換行，然後學會接受它。

`analysis_options.yaml` 是自訂這一切的地方。你可以 include 一組 lint、排除生成檔案、關閉特定規則，更重要的是把某些警告升級為錯誤，讓 CI 直接失敗。常見做法是 include `package:flutter_lints/flutter.yaml`，再往上加更嚴格的規則，例如 `always_declare_return_types` 或 `prefer_final_locals`。把這個檔案當成專案契約的一部分：它記錄了團隊同意在意什麼。當新規則造成上百個警告，那是要你去修，而不是關掉規則——規則之所以存在，是因為有人曾經上線了 bug。

最後，`dart fix --apply` 會自動改寫程式碼以滿足許多 lint，讓採用更嚴格規則不再那麼痛苦。配合 IDE 整合，你會得到這樣的工作流：編輯器顯示問題、`dart fix` 提供修正、`dart format` 收尾。結果是一個風格不由品味決定、而由工具決定的程式庫，而這些工具是針對 Flutter 特定的效能模型調校過的——const widget、key、明確型別，每一項都能追溯回渲染管線的理由。

## Key Takeaway

Flutter's naming conventions and lint rules are not aesthetics; each one encodes a performance or correctness lesson, and analysis_options.yaml is where a team formalises its standards.

## Related Concepts
- The Dart Analyzer as a Design Tool
- Const Constructors and Widget Caching

## Diagram
```mermaid
flowchart TD
    A[Flutter Source File] --> B[flutter analyze]
    A --> C[dart format]
    B --> D[flutter lints rules]
    D --> E[prefer const constructors]
    D --> F[use key in widget constructors]
    D --> G[avoid print]
    B --> H[Naming Conventions]
    C --> I[Canonical Layout]
```
