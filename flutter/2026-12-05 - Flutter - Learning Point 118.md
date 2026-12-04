---
title: "2026-12-05 - Flutter - Learning Point 118"
tags:
  - learning
  - flutter
created: 2026-12-05
---

# Code Generation and Builders: What build_runner Actually Does to Your Project

## English

A lot of Flutter code you will read is not written by hand — it is generated. Files ending in `.g.dart` or `.freezed.dart` are outputs of a code-generation step that runs before your app compiles, and understanding that step demystifies a whole category of packages. The engine behind it is `build_runner`, a Dart tool that orchestrates a pipeline of 'builders': small programs that read some input files and emit new ones. When you run `dart run build_runner build`, it walks your package, finds every builder that applies, and writes the generated files to disk.

The most common use is serialization. Packages like `json_serializable` take a class annotated with `@JsonSerializable()` and generate `fromJson` and `toJson` methods that would otherwise be tedious and error-prone to write by hand. Similarly, `freezed` generates immutable data classes with `copyWith`, equality, `toString`, and pattern-matching helpers from a single annotated class declaration. The hand-written class is the source of truth; the `.g.dart` file is derived and should never be edited, because the next build will overwrite it.

Why generate instead of reflect? Dart's reflection (`dart:mirrors`) is not available in Flutter's release builds — it is stripped out to keep binaries small and fast. So libraries that would use reflection in other languages instead generate explicit code at build time. This is a deliberate trade: you pay a build step and some generated files, and in return you get fast, tree-shakeable, statically-checked code that runs on every platform including web.

In practice, build_runner has a few sharp edges. The first run is slow because it builds a cache; subsequent runs are incremental and much faster. You will sometimes need `dart run build_runner build --delete-conflicting-outputs` when stale files confuse the tool, and `dart run build_runner watch` keeps regenerating as you edit. Generated files are usually committed to version control so that a fresh clone compiles without running the generator, though teams disagree on this.

The mental model to keep: code generation is a pre-compilation phase, not magic. It reads your annotated source, runs deterministic builders, and writes plain Dart that the compiler then treats like any other file. Once you see it that way, `.g.dart` files stop looking mysterious and start looking like a build artifact — which is exactly what they are.

## 中文

你會讀到的很多 Flutter 程式碼其實不是手寫的，而是生成的。以 `.g.dart` 或 `.freezed.dart` 結尾的檔案，是「程式碼生成」步驟的產物，這個步驟在你 App 編譯之前執行；理解這個步驟，就能揭開一整類套件的神秘面紗。背後引擎是 `build_runner`，一個 Dart 工具，負責編排一連串「builder」：每個 builder 是一支小程式，讀取某些輸入檔案並產生新檔案。當你執行 `dart run build_runner build`，它會掃描你的套件、找出所有適用的 builder，並把生成的檔案寫到磁碟。

最常見的用途是序列化。像 `json_serializable` 這類套件，會拿一個標了 `@JsonSerializable()` 的類別，生成 `fromJson` 與 `toJson` 方法——這些方法手寫起來既冗長又容易出錯。同樣地，`freezed` 會從單一標註的類別宣告，生成不可變資料類別，附帶 `copyWith`、相等性比較、`toString` 以及模式匹配輔助。手寫的那個類別才是真相來源；`.g.dart` 檔案是衍生的，絕不應該手動編輯，因為下一次 build 就會把它覆寫。

為什麼要生成而不用反射？Dart 的反射（`dart:mirrors`）在 Flutter 的 release build 中並不可用——它被移除以保持二進位檔又小又快。所以那些在其他語言會用反射的函式庫，在 Flutter 裡改為在建置時生成明確的程式碼。這是刻意的取捨：你付出一個建置步驟與一些生成檔案的代價，換來快速、可 tree-shake、靜態檢查、而且能在包括網頁在內每個平臺執行的程式碼。

實務上，build_runner 有幾個尖角。第一次執行很慢，因為它要建立快取；之後的執行是增量的，快得多。當殘留檔案讓工具混亂時，你偶爾需要用 `dart run build_runner build --delete-conflicting-outputs`；而 `dart run build_runner watch` 會在你編輯時持續重新生成。生成檔案通常會提交到版本控制，讓新 clone 的專案不必跑生成器就能編譯，不過團隊之間對這點有分歧。

要記住的心智模型是：程式碼生成是「編譯前的一個階段」，不是魔法。它讀取你標註過的原始碼、執行確定性的 builder、寫出純 Dart，然後編譯器把它當成任何其他檔案處理。一旦你這樣看，`.g.dart` 檔案就不再神秘，而開始像一個建置產物——它本來就是。

## Key Takeaway

build_runner is a pre-compilation pipeline of deterministic builders, and packages like json_serializable and freezed generate explicit code because Dart reflection is unavailable in Flutter release builds.

## Related Concepts
- The Dart Language Itself: Why Flutter Chose It
- The Build Pipeline: From dart compile to a Shipped Binary

## Diagram
```mermaid
flowchart TD
    A[Annotated Dart Source] --> B[build_runner build]
    B --> C[Builder Pipeline]
    C --> D[Generated g dart file]
    D --> E[Compile App]
    E --> F[Fast Tree Shakeable Code]
    B --> G[Cache Built]
    G --> H[Incremental Rebuilds]
```
