---
title: "2026-12-05 - Flutter - Learning Point 119"
tags:
  - learning
  - flutter
created: 2026-12-05
---

# Desktop and Web Input, Output, and the Missing Platform: What 'Running Everywhere' Actually Costs

## English

Flutter's promise of one codebase for many platforms hides a real question: which platform features simply do not exist on some targets? A phone has a vibration motor, a camera, a GPS, and a battery; a desktop browser has none of those in the same form, and a headless embedded board may have no screen at all. When you call a plugin method, the answer on an unsupported platform is not always 'it works' — sometimes it is a thrown exception, sometimes a silent no-op, and sometimes a different behaviour entirely. Knowing which is which is part of shipping a cross-platform app responsibly.

Take vibration. The standard way to trigger haptic feedback is `HapticFeedback` from `package:flutter/services.dart`, which forwards to the platform. On Android and iOS it does something; on desktop and web it typically does nothing at all — no error, just silence. That is usually the right behaviour for a UI affordance, but if your app's core loop depends on haptics, you need a fallback. The same pattern applies to sensors, ambient light, and device orientation: available on mobile, absent or emulated elsewhere.

File system access is another gap. Mobile apps live in sandboxed directories; desktop apps can read the user's whole home directory; web apps have no real file system at all, only the browser's file-picker and download APIs. A package like `path_provider` gives you a directory on mobile and desktop, but on web it either throws or returns a virtual path depending on the implementation. Code that assumes `getApplicationDocumentsDirectory()` always works will compile fine and fail at runtime on the web target.

Screen real estate and input modality compound the problem. A desktop window can be resized to any shape, so layouts that assume a phone's portrait aspect ratio break; a web page can be zoomed, and text scaling behaves differently. A TV or embedded target may have no touch at all, only a remote control sending key events. Flutter gives you the tools to detect these — `defaultTargetPlatform`, `kIsWeb`, `MediaQuery` — but the decision of what to show when a feature is missing is a product decision, not a framework one.

The healthy habit is to treat every platform-specific capability as potentially absent and design a graceful degradation path. Ask, for each feature: what does the user see if this is unavailable? If the answer is a crash or a blank screen, you have found the boundary of your 'single codebase' claim. Flutter makes the code portable; making the experience portable is still your job.

## 中文

Flutter 承諾「一套程式碼跑遍多平臺」，但這掩蓋了一個真實問題：哪些平臺功能在某些目標上根本不存在？手機有震動馬達、相機、GPS、電池；桌面瀏覽器完全沒有這些東西的同一形態，而一臺無螢幕的嵌入式板子可能連顯示器都沒有。當你呼叫某個外掛方法，在不支援的平臺上，答案不一定是「它會運作」——有時是丟擲例外，有時是靜默地什麼都不做，有時是完全不同的行為。分清哪種是哪種，是負責任地釋出跨平臺 App 的一部分。

以震動為例。觸發觸覺回饋的標準做法是用 `package:flutter/services.dart` 裡的 `HapticFeedback`，它會轉發到平臺。在 Android 與 iOS 上它會做事；在桌面與網頁上，它通常什麼都不做——沒有錯誤，只有沉默。對 UI 暗示來說這通常是正確行為，但如果你的 App 核心迴圈依賴觸覺，你就需要備援方案。同樣的模式適用於感測器、環境光、裝置方向：手機上有，其他地方沒有或被模擬。

檔案系統存取是另一個缺口。手機 App 活在沙箱目錄裡；桌面 App 可以讀取使用者整個家目錄；網頁 App 根本沒有真正的檔案系統，只有瀏覽器的檔案選擇與下載 API。像 `path_provider` 這類套件在手機與桌面上會給你一個目錄，但在網頁上，視實作而定，它要麼拋例外，要麼回傳一個虛擬路徑。假設 `getApplicationDocumentsDirectory()` 永遠可用的程式碼，編譯完全沒問題，卻會在網頁目標的執行期失敗。

螢幕空間與輸入方式會讓問題更複雜。桌面視窗可以被拉成任何形狀，所以假設手機直向長寬比的佈局會壞掉；網頁可以被縮放，文字縮放行為也不同。電視或嵌入式目標可能完全沒有觸控，只有遙控器送來的按鍵事件。Flutter 給你偵測這些的工具——`defaultTargetPlatform`、`kIsWeb`、`MediaQuery`——但「功能缺失時該顯示什麼」是產品決策，不是框架決策。

健康的習慣，是把每一項平臺專屬能力都當成「可能不存在」，並設計優雅的降級路徑。對每個功能問一句：如果這東西不可用，使用者會看到什麼？如果答案是崩潰或白畫面，你就找到了「單一程式碼庫」這句口號的邊界。Flutter 讓程式碼可攜；讓體驗可攜，仍然是你的工作。

## Key Takeaway

Cross-platform Flutter code must treat every platform capability as potentially absent, because plugins on unsupported targets may no-op, throw, or behave differently — graceful degradation is a product decision.

## Related Concepts
- Desktop and Embedded Targets: Window Management, Menus, and the Gaps
- Adaptive Versus Adaptive-Looking: Choosing Widgets at Runtime

## Diagram
```mermaid
flowchart TD
    A[App calls plugin method] --> B{Platform supports feature}
    B -->|Yes| C[Works as expected]
    B -->|No| D{How unsupported}
    D -->|Throws| E[Exception at runtime]
    D -->|Silent| F[No op silence]
    D -->|Different| G[Different behaviour]
    E --> H[Need fallback]
    F --> H
    G --> H
```
