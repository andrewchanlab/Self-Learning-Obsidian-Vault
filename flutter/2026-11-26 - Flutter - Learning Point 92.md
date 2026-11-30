---
title: "2026-11-26 - Flutter - Learning Point 92"
tags:
  - learning
  - flutter
created: 2026-11-26
---

# Semantics of Scrolling and Refresh: Pull-to-Refresh, Overscroll, and the Contract With the User

## English

Pull-to-refresh is one of those interactions users never think about until it breaks. In Flutter it is built from three cooperating pieces: a scrollable, a RefreshIndicator, and a Future. The RefreshIndicator wraps the scrollable and listens for an overscroll notification — the user dragging past the top edge — then shows a spinner and awaits the Future returned by your onRefresh callback. When that Future completes, the indicator animates away. The key insight is that the indicator does not know when your data is loaded; it only knows when your Future resolves. If you forget to return the Future, or you fire-and-forget an async call, the spinner will disappear immediately while data is still loading.

Overscroll behaviour itself is platform-flavoured. On Android, the default ClampingScrollPhysics stops the content at the edge and shows a glow; on iOS, BouncingScrollPhysics lets the content stretch past the edge and spring back. Both physics produce an overscroll notification, so RefreshIndicator triggers the same way on a clamping list and on a bouncing one; the difference is only in the visual feedback — an edge glow on Android (a stretch overscroll on Android 12 and later) versus the rubber-band effect on iOS. Flutter's scroll physics classes encode these conventions, and you can override them per-scrollable if you want a consistent feel across platforms — a real design decision, not a technical detail.

There is a subtle correctness issue with refresh and state. A common bug is starting a refresh, then navigating away before it completes, so the Future resolves into a disposed widget and throws. The fix is to guard with a mounted check, or to move the loading logic into a state holder that outlives the widget (a notifier or a cubit). This is the same lesson as any async UI: the widget is not a safe place to own long-lived work. The RefreshIndicator is a UI affordance; the actual data fetch should live somewhere with a clear lifetime.

Accessibility matters here too. A spinner alone tells a screen-reader user nothing about what is happening. Wrapping the refresh state in a Semantics widget with a liveRegion label, or announcing completion, makes the interaction usable for people who cannot see the spinner. The same applies to infinite scroll: when new items load, a semantic announcement that more content arrived is far better than a silent append. Flutter gives you the tools — Semantics, SemanticsService.announce — but you have to use them deliberately.

Finally, pull-to-refresh is a good case study in the difference between a gesture and a command. The gesture is a drag; the command is 'reload my data'. Keeping them separate — gesture in the widget, command in a controller or notifier — makes the interaction testable, cancellable, and reusable across screens. If your refresh logic is buried inside onRefresh as an inline async closure, you cannot test it without pumping the whole widget tree. Extracting it is a small refactor with a large payoff.

## 中文

下拉重新整理是那種使用者從不留意、直到它壞掉才發現的互動。在 Flutter 裡它由三個協作部分組成：一個可滾動元件、一個 RefreshIndicator，和一個 Future。RefreshIndicator 包住可滾動元件，監聽 overscroll 通知 —— 即使用者拖過頂部邊緣 —— 然後顯示 spinner 並 await 你的 onRefresh callback 回傳的 Future。當那個 Future 完成，指示器就動畫消失。關鍵洞見是：指示器不知道你的資料何時載入完成，它只知道你的 Future 何時 resolve。如果你忘記回傳 Future，或者 fire-and-forget 一個非同步呼叫，spinner 會在資料仍在載入時立即消失。

Overscroll 行為本身帶有平臺色彩。在 Android，預設的 ClampingScrollPhysics 會在邊緣停住內容並顯示光暈；在 iOS，BouncingScrollPhysics 讓內容越過邊緣再彈回。這個差異就是為何 RefreshIndicator 在彈性列表上運作自然，但在 clamping 列表上要靠 overscroll 通知才會觸發。Flutter 的 scroll physics 類別把這些慣例編碼進去，你可以逐個可滾動元件覆寫，以換取跨平臺一致的手感 —— 這是真正的設計決定，不是技術細節。

重新整理和狀態之間有個微妙的正確性問題。常見 bug 是開始重新整理後、在完成前離開畫面，於是 Future resolve 到已銷毀的 widget 並拋錯。解法是用 mounted 檢查守衛，或把載入邏輯移到生命週期比 widget 長的狀態持有者（notifier 或 cubit）。這跟任何非同步 UI 的教訓一樣：widget 不是擁有長期工作的安全地方。RefreshIndicator 只是 UI 提示；真正的資料抓取應該住在有明確生命週期的地方。

無障礙在這裡也很重要。單單一個 spinner 對螢幕閱讀器使用者來說甚麼都沒說。把重新整理狀態包在帶 liveRegion 標籤的 Semantics widget 裡，或者宣佈完成，可以令這個互動對看不到 spinner 的人可用。無限滾動也一樣：新專案載入時，語意宣佈「有更多內容」遠比靜靜附加好得多。Flutter 給你工具 —— Semantics、SemanticsService.announce —— 但你要刻意使用。

最後，下拉重新整理是「手勢」與「指令」分別的好案例。手勢是拖曳；指令是「重新載入我的資料」。把兩者分開 —— 手勢留在 widget，指令放進 controller 或 notifier —— 令互動可測試、可取消、可跨畫面重用。如果你的重新整理邏輯埋在 onRefresh 裡作為內聯非同步閉包，你就無法不 pump 整個 widget tree 去測試它。把它抽出來是小重構、大回報。

## Key Takeaway

Pull-to-refresh works because RefreshIndicator listens to overscroll notifications and awaits your Future, so the real design decision is where that Future lives and how its lifetime is managed.

## Related Concepts
- Scroll physics and overscroll notifications
- Async UI lifetime and mounted checks

## Diagram
```mermaid
flowchart TD
    A[User drags past top edge] --> B[Overscroll notification fires]
    B --> C[RefreshIndicator shows spinner]
    C --> D[onRefresh callback invoked]
    D --> E[Future returned]
    E --> F[Future resolves]
    F --> G[Spinner animates away]
    E --> H[Mounted check guards state]
```
