---
title: "2026-12-06 - Flutter - Learning Point 120"
tags:
  - learning
  - flutter
created: 2026-12-06
---

# Symbolic Links, Case Sensitivity, and Why Flutter Builds Break on Different Machines

## English

A Flutter project looks like a folder of text files, but its behaviour depends on the host filesystem in ways that surprise people. The clearest example is case sensitivity. Linux filesystems (ext4) treat `MyWidget.dart` and `mywidget.dart` as two different files; macOS's default APFS is case-insensitive but case-preserving; Windows NTFS is case-insensitive. If a Dart import says `import 'widgets/MyButton.dart';` but the actual file is `mybutton.dart`, the build succeeds on your Mac and fails on a Linux CI runner with a confusing 'file not found' error. This is one of the most common 'works on my machine' bugs in Flutter, and the fix is boring: always match the exact case you wrote, and run builds on the same OS as CI at least occasionally.

Symbolic links are the second trap. Flutter's tool creates symlinks in `.dart_tool/` (for example, `package_config.json` points at package sources via file URIs, and plugin registration files are generated per-platform). On Windows, creating symlinks requires either Developer Mode or administrator privileges. If neither is enabled, `flutter pub get` or `flutter run` may fail with cryptic 'cannot create symbolic link' errors. The Flutter tool usually detects this and falls back, but older versions and some plugins do not.

Line endings are a third source of friction. Git on Windows defaults to `core.autocrlf=true`, converting LF to CRLF on checkout. Dart source files with CRLF work fine, but generated files, golden test fixtures, and shell scripts in `ios/` or `android/` directories can break. A `.gitattributes` file with `* text=auto eol=lf` and explicit rules for `*.sh`, `*.bat`, and binary assets prevents this class of bug entirely.

Finally, file paths with spaces, non-ASCII characters, or very long names cause trouble. Android's Gradle build historically choked on paths with spaces, Windows has a 260-character path limit unless long paths are enabled, and some toolchains mishandle Unicode in paths. Keeping your project in a simple path like `~/code/my_app` avoids all three. None of this is glamorous, but understanding that 'the filesystem is part of your build' explains a large fraction of the bugs that only appear on someone else's machine.

## 中文

一個 Flutter 專案表面上看只是一個裝滿文字檔的資料夾，但它的行為其實深深依賴宿主檔案系統，往往令人大吃一驚。最明顯的例子是大小寫敏感度。Linux 的檔案系統（ext4）把 `MyWidget.dart` 和 `mywidget.dart` 視為兩個不同的檔案；macOS 預設的 APFS 是不區分大小寫但保留大小寫；Windows 的 NTFS 則不區分大小寫。如果 Dart 的 import 寫著 `import 'widgets/MyButton.dart';`，但實際檔案叫 `mybutton.dart`，在你的 Mac 上會編譯成功，到了 Linux CI runner 卻會以令人困惑的「找不到檔案」錯誤失敗。這是 Flutter 最常見的「在我機器上明明可以」bug 之一，而修正方法很無聊：永遠對齊你當初寫的大小寫，並且偶爾在與 CI 相同的作業系統上建置一次。

第二個陷阱是符號連結（symlink）。Flutter 工具會在 `.dart_tool/` 裡建立符號連結（例如 `package_config.json` 用 file URI 指向套件原始碼，外掛註冊檔也是按平臺產生）。在 Windows 上，建立符號連結需要開啟開發人員模式或管理員許可權。兩者都沒開時，`flutter pub get` 或 `flutter run` 可能以晦澀的「無法建立符號連結」錯誤失敗。Flutter 工具通常會偵測並回退，但舊版本與某些外掛不會。

第三個摩擦點是換行符號。Windows 上的 Git 預設 `core.autocrlf=true`，checkout 時把 LF 轉成 CRLF。Dart 原始碼用 CRLF 沒問題，但產生出來的檔案、golden test 的 fixture，以及 `ios/` 或 `android/` 目錄裡的 shell script 就可能壞掉。一份 `.gitattributes` 寫上 `* text=auto eol=lf`，再為 `*.sh`、`*.bat` 和 binary 資產加明確規則，就能整類消滅這種 bug。

最後，含空格、非 ASCII 字元或過長的路徑也會出問題。Android 的 Gradle 建置歷史上對含空格路徑很感冒，Windows 在未啟用長路徑支援時有 260 字元上限，某些工具鏈對路徑中的 Unicode 也處理不良。把專案放在像 `~/code/my_app` 這種簡單路徑，三個問題一次避開。這些都不光鮮亮麗，但理解「檔案系統是你建置的一部分」，能解釋很大一部分只在別人機器上出現的 bug。

## Key Takeaway

Your filesystem is part of the build: case sensitivity, symlink permissions, and line endings explain most 'works on my machine' Flutter failures.

## Related Concepts
- Pub, Version Solving, and the Reproducibility of Flutter Builds
- The Build Pipeline: From dart compile to a Shipped Binary

## Diagram
```mermaid
flowchart TD
    A[Flutter Project Files] --> B[Host Filesystem]
    B --> C[Case Sensitivity]
    B --> D[Symbolic Links]
    B --> E[Line Endings]
    B --> F[Path Names]
    C --> G[Import Case Mismatch]
    G --> H[Mac Build Passes]
    G --> I[Linux CI Fails]
    D --> J[Symlink Creation Needs Privileges]
    E --> K[CRLF Conversion Breaks Generated Files]
    F --> L[Spaces NonASCII Long Paths Break Tools]
```
