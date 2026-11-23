---
title: "2026-11-20 - Flutter - Learning Point 74"
tags:
  - learning
  - flutter
created: 2026-11-20
---

# Adaptive Design in Practice: Breakpoints, Input Modes, and Platform Conventions

## English

Responsive design in Flutter starts with a simple question: what is the space available to this widget right now, and what input devices are present? MediaQuery answers the first part for the whole screen, but LayoutBuilder is usually the better tool because it reports the constraints the parent passes down — which might be a narrow side panel inside a wide window. Mixing the two up is a common bug: a widget that reads MediaQuery.of(context).size.width thinks it is on a phone even when it is inside a 300-pixel sidebar on a desktop.

Breakpoints are the thresholds at which layout changes: a single column below some width, two columns above, a navigation rail instead of a bottom bar, and so on. Material's guidance suggests rough ranges (compact, medium, expanded) but the exact numbers should come from your content — where does the text start to feel cramped? Where does a grid of cards look sparse? Treat breakpoints as design decisions, not magic constants, and centralise them so they can be tuned.

Adaptivity is not only about width. Input mode matters: a touch screen wants large hit targets and bottom-anchored controls, while a mouse and keyboard want hover states, right-click context menus, and keyboard shortcuts. Flutter exposes this through things like MediaQuery's navigation mode and platform hints, but often the cleanest signal is what your app already knows — does it have a hardware keyboard attached, is it running on a desktop target, does the user have a trackpad? Hover effects via MouseRegion and widgets like FocusableActionDetector let you add these affordances without branching the whole UI.

Platform conventions are the third axis. A user on iOS expects a swipe-back gesture and Cupertino-style dialogs; a user on Android expects a back button and Material dialogs. The Material and Cupertino libraries give you both, and adaptive widgets (like a switch or a date picker that changes style per platform) exist for common cases. But be careful: 'adaptive' does not mean 'different for the sake of it.' Users who use your app across devices benefit from consistent structure, even if surface details differ. Decide deliberately which conventions to honour and which to unify.

Finally, test adaptivity the way you test logic. Widget tests can pump a widget at different sizes by wrapping it in a SizedBox or a MediaQuery override, and golden tests can capture the layout at each breakpoint. This catches the classic failure where a desktop window is resized narrow and a row of buttons overflows. Adaptive design is a set of decisions encoded in code — make them explicit, centralised, and tested.

## 中文

Flutter 的響應式設計由一個簡單問題開始：這個 widget 現在可用的空間有多大，又有哪些輸入裝置？MediaQuery 能回答整個畫面的第一部分，但 LayoutBuilder 通常是更好的工具，因為它報告的是父層傳下來的 constraints——那可能是一個寬視窗內的窄側欄。混淆兩者是常見 bug：一個讀 MediaQuery.of(context).size.width 的 widget，即使身處桌面機上 300 畫素寬的側欄，仍會以為自己在手機上。

Breakpoint 是佈局改變的門檻：某個寬度以下單欄、以上雙欄；用 navigation rail 取代底部欄等等。Material 的指引提供粗略範圍（compact、medium、expanded），但具體數字應來自你的內容——文字從哪裡開始覺得擠？卡片網格從哪裡開始顯得疏落？把 breakpoint 當作設計決定而非魔法常數，並集中管理以便調整。

Adaptivity 不只關於寬度。輸入模式同樣重要：觸控螢幕想要大的點選目標和底部錨定的控制項，而滑鼠加鍵盤想要 hover 狀態、右鍵選單和鍵盤快捷鍵。Flutter 透過 MediaQuery 的 navigation mode 和平臺提示等暴露這些資訊，但最清晰的訊號往往是你 app 本來就知道的事——有沒有接上硬體鍵盤、是否在桌面目標上執行、使用者有沒有觸控板？用 MouseRegion 做 hover 效果、用 FocusableActionDetector 之類 widget，就能加入這些 affordance，而不用把整個 UI 分岔。

平臺慣例是第三條軸。iOS 使用者期望 swipe-back 手勢和 Cupertino 風格對話方塊；Android 使用者期望返回鍵和 Material 對話方塊。Material 與 Cupertino 兩個庫都提供，而 adaptive widget（例如會按平臺改變風格的 switch 或日期選擇器）覆蓋常見情況。但要小心：「adaptive」不等於「為不同而不同」。跨裝置使用你 app 的人，會因一致的結構而受益，即使表面細節不同。刻意決定哪些慣例要遵循，哪些要統一。

最後，像測試邏輯一樣測試 adaptivity。Widget test 可以把 widget 包在 SizedBox 或 MediaQuery override 裡，以不同尺寸 pump 它；golden test 則可捕捉每個 breakpoint 的佈局。這能抓到經典的失敗：桌面視窗被縮窄，一排按鈕就 overflow。Adaptive design 是一組寫程序式碼的決定——讓它們明確、集中、可測試。

## Key Takeaway

Adaptive design means reading the space a widget actually gets with LayoutBuilder, choosing breakpoints from content, and honouring input mode and platform conventions deliberately.

## Related Concepts
- LayoutBuilder vs MediaQuery
- Material and Cupertino widget libraries

## Diagram
```mermaid
flowchart TD
    A[Widget needs to adapt] --> B[Measure available space]
    B --> C[Use LayoutBuilder constraints]
    B --> D[Use MediaQuery screen size]
    C --> E[Apply breakpoints]
    D --> E
    E --> F[Choose layout structure]
    A --> G[Detect input mode]
    G --> H[Add hover keyboard and touch affordances]
    F --> I[Respect platform conventions]
    H --> I
```
