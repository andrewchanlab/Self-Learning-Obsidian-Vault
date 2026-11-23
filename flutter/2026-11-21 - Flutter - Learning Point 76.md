---
title: "2026-11-21 - Flutter - Learning Point 76"
tags:
  - learning
  - flutter
created: 2026-11-21
---

# Code Push and Dynamic Delivery: What Flutter Can and Cannot Ship at Runtime

## English

One of the most common questions from teams coming from React Native or web is: can we push a JavaScript-style update to fix a bug without going through the app store? The honest answer for Flutter is mostly no, and understanding why teaches you a lot about how Flutter actually runs. A released Flutter app contains your Dart code compiled ahead-of-time (AOT) into a native library — on Android an ELF shared object, on iOS a dylib inside the app bundle. That machine code is executed directly by the CPU; there is no interpreter or JavaScript engine reading your source at runtime. To change behaviour you must replace that compiled artifact, which means shipping a new binary, which means an app store submission.

The reason Flutter made this trade is performance and predictability: AOT code starts fast, has no warm-up jank, and cannot be monkey-patched by a third party. In debug and profile builds, by contrast, Dart runs in the Dart VM with just-in-time compilation, which is exactly why hot reload works — the VM can swap in new code. That JIT path does not exist in release mode, so the hot-reload mechanism is not a backdoor for updates. There have been community experiments and discussions around loading kernel snapshots or dynamic libraries at runtime, but they run into platform rules: Apple's guidelines restrict downloading and executing code that changes app functionality, and Android's Play policies have similar constraints. Even where technically possible, you would be fighting the platform's security model.

What you can do is design for remote configuration instead of remote code. Feature flags, remote config values, and server-driven content let you change behaviour without new binaries: turn a feature off, adjust a threshold, swap a paywall layout defined as data. Flutter's declarative UI makes this natural — if your widget tree is a function of state, and that state comes from a remote source, then changing the source changes the screen. Some teams go further with server-driven UI, where the backend sends a description of a screen (a list of component types with props) and a Flutter renderer maps those descriptions to widgets. This is powerful but shifts complexity to the server and makes the app's behaviour harder to test locally.

A related technique is deferred components (Android only): parts of your app, including Dart code and assets, can be downloaded on demand as dynamic feature modules. This reduces initial install size, but it is still code you built and uploaded to the store, not code you wrote after release. For iOS there is no equivalent general mechanism. The practical takeaway is to plan your release cadence around this constraint: keep a fast, low-risk release process, use staged rollouts, and put anything you expect to change frequently behind a remote-config layer rather than in compiled Dart. Treat the binary as the unit of deployment and design your architecture so that the parts most likely to change are data, not code.

## 中文

從 React Native 或網頁背景來的團隊最常問的問題之一是：我們可否像推送 JavaScript 更新那樣，不經應用商店就修好一個 bug？對 Flutter 而言，誠實的答案基本上是「不可以」，而理解原因會讓你更明白 Flutter 實際怎樣執行。已釋出的 Flutter 應用包含你的 Dart 程式，經提前編譯（AOT，ahead-of-time）成原生程式庫——Android 上是 ELF 共享物件，iOS 上是應用包內的 dylib。那段機器碼由 CPU 直接執行；執行時沒有解譯器或 JavaScript 引擎去讀你的原始碼。要改變行為，就必須替換那份已編譯的產物，也就是要出新的二進位檔，也就是要經應用商店提交。

Flutter 作此取捨是為了效能和可預測性：AOT 程式碼啟動快、沒有暖機卡頓，也不能被第三方 monkey-patch。相反，在 debug 和 profile 建置中，Dart 在 Dart VM 內以即時編譯（JIT）執行，這正是 hot reload 可行的原因——VM 可以換入新程式碼。這條 JIT 路徑在 release 模式並不存在，所以 hot reload 機制不是更新的後門。社群曾有實驗和討論，關於在執行時載入 kernel 快照或動態程式庫，但都會撞上平臺規則：Apple 的指引限制下載並執行會改變應用功能的程式碼，Android Play 政策亦有類似限制。即使技術上可行，你也是在對抗平臺的安全模型。

你可以做的是為「遠端設定」而設計，而不是「遠端程式碼」。功能旗標、遠端設定值和伺服器驅動內容讓你不用新二進位檔就能改變行為：關掉一個功能、調整一個門檻、換掉以資料定義的付費牆版面。Flutter 的宣告式 UI 令這很自然——如果你的 widget 樹是狀態的函式，而該狀態來自遠端來源，那麼改變來源就改變畫面。有些團隊更進一步做伺服器驅動 UI：後端送來一個畫面的描述（一列帶屬性的元件型別），Flutter 渲染器把這些描述對映成 widget。這很強大，但把複雜度推去伺服器，亦令應用行為更難在本機測試。

相關技術是 deferred components（僅限 Android）：應用的一部分，包括 Dart 程式碼和資源，可以作為動態功能模組按需下載。這減少初始安裝大小，但那仍然是你建置並上傳到商店的程式碼，不是釋出後才寫的程式碼。iOS 沒有對應的通用機制。實用的結論是圍繞這個限制規劃你的釋出節奏：保持快速、低風險的釋出流程，使用分階段推出，並把任何你預期經常改變的東西放在遠端設定層之後，而不是編譯進 Dart。把二進位檔當成部署單位，並設計架構令最可能改變的部分是資料，而不是程式碼。

## Key Takeaway

Flutter release builds are AOT-compiled native code with no runtime interpreter, so live code push is effectively off the table — design for remote configuration and data-driven UI instead.

## Related Concepts
- Ahead-of-time compilation
- Server-driven UI

## Diagram
```mermaid
flowchart TD
    A[Dart Source Code] --> B[Release Build AOT Compile]
    B --> C[Native Library on Device]
    C --> D[CPU Executes Machine Code]
    D --> E[Bug Found in Production]
    E --> F[Replace Compiled Artifact]
    F --> G[New Binary App Store Submission]
    A --> H[Debug Build JIT VM]
    H --> I[Hot Reload Only]
```
