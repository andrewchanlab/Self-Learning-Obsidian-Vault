---
title: "2026-12-01 - Flutter - Learning Point 93"
tags:
  - learning
  - flutter
created: 2026-12-01
---

# Screen Readers and TalkBack: Testing What a Blind User Hears

## English

Every widget you build emits semantics nodes, but you rarely hear what those nodes sound like. The practical skill is turning semantics on and listening. On Android, enable TalkBack in Accessibility settings; on iOS, VoiceOver. Then enable Flutter's own semantics debug overlay by calling `SemanticsBinding.instance.ensureSemantics()` early in your app (or set `showSemanticsDebugger: true` on `MaterialApp` / `WidgetsApp` during development) so you can see the same tree the screen reader consumes, drawn as coloured rectangles with labels and flags. Comparing what the overlay shows against what the reader actually says is where most accessibility bugs appear: a button that reads as 'button' but never says what it does, a group of three icons that each announce separately instead of one coherent row, or a decorative image that wastes a swipe.

The most common failure is a missing or generic label. An `IconButton` with only an icon has no text, so it announces the icon's semantic label if one exists or nothing useful if it does not. Wrapping it in a `Semantics(label: 'Delete note', button: true, child: ...)` or setting `tooltip` on the icon button fixes the announcement. Similarly, `Image.asset(...)` with no `semanticLabel` is silent, which is correct for decoration but wrong for content; use `excludeFromSemantics: true` on purely decorative images to actively remove them from the tree rather than leaving an empty node.

Ordering matters as much as labelling. The semantics tree is built in traversal order, which usually follows widget order, but `Stack`, `Row` with `Directionality` overrides, and absolutely positioned children can produce an order that makes no sense when spoken aloud. `Semantics(sortKey: OrdinalSortKey(1.0))` lets you force an order without rearranging your layout. For composite widgets like a list tile with a title and subtitle, `MergeSemantics` collapses the children into one node so a single swipe reads the whole row instead of three separate stops.

Actions are the other half. A custom gesture detector that responds to a tap does not automatically become an activatable button for assistive technology. Wrap it in `Semantics(button: true, onTap: () => ...)` so that double-tap (the screen reader activation gesture) works. Similarly, custom scroll views and sliders need `SemanticsAction.scrollUp`, `increase`, `decrease`, and so on, or a blind user cannot operate them at all. Flutter's built-in widgets already wire these up; the risk is entirely in your custom ones.

Finally, test with a real screen reader, not just the overlay. The overlay is a debugging aid, not a substitute. Record a short session where you navigate your main flow with the screen reader on, and listen for confusing announcements: 'unlabelled', 'button button', numbers read as digits instead of quantities, or focus that jumps unexpectedly. These are cheap to fix and impossible to detect from a screenshot. Treat the semantics tree as a public API of your widget, because for a meaningful fraction of users it is the only API they have.

## 中文

你寫的每個 widget 都會產生語意（semantics）節點，但你很少真正聽過那些節點讀出來是什麼樣子。實用的技能是把語意開啟然後親耳聽。在 Android 上於「無障礙」設定啟用 TalkBack；在 iOS 上啟用 VoiceOver。然後在 app 啟動早期呼叫 `SemanticsBinding.instance.ensureSemantics()`（或在開發時於 `MaterialApp`／`WidgetsApp` 設定 `showSemanticsDebugger: true`），開啟 Flutter 自己的語意除錯疊層，讓你可以看到螢幕閱讀器所消費的同一棵樹，以彩色方框連同標籤與旗標畫出來。把疊層顯示的內容與閱讀器實際唸出來的內容對照，就是大部分無障礙 bug 現形的地方：一個按鈕只唸「按鈕」卻從不說它做什麼；三個圖示各自分開宣讀而不是一行整體；或者一張裝飾性圖片白白浪費一次滑動。

最常見的失敗是標籤缺失或過於籠統。只有圖示的 `IconButton` 沒有文字，所以它會唸出圖示的語意標籤（若有），否則就什麼有用的都不唸。把它包在 `Semantics(label: '刪除筆記', button: true, child: ...)` 裡，或在圖示按鈕上設定 `tooltip`，就能修正宣讀內容。同樣地，沒有 `semanticLabel` 的 `Image.asset(...)` 是靜默的，這對裝飾性圖片是正確的，但對內容圖片就是錯的；對於純裝飾圖片，用 `excludeFromSemantics: true` 主動把它從樹中移除，而不是留下一個空節點。

順序與標籤一樣重要。語意樹按遍歷順序建立，通常跟隨 widget 順序，但 `Stack`、帶 `Directionality` 覆寫的 `Row`，以及絕對定位的子項，可能產生唸出來毫無意義的順序。`Semantics(sortKey: OrdinalSortKey(1.0))` 讓你不用重排版面就能強制指定順序。對於像清單項目這種有標題與副標題的複合 widget，`MergeSemantics` 會把子項合併成一個節點，讓一次滑動就讀完整行，而不是三個獨立停靠點。

動作是另一半。一個回應點擊的自訂手勢偵測器，不會自動變成輔助技術可啟用的按鈕。把它包進 `Semantics(button: true, onTap: () => ...)`，這樣雙擊（螢幕閱讀器的啟動手勢）才會有效。同樣地，自訂的捲動檢視與滑桿需要 `SemanticsAction.scrollUp`、`increase`、`decrease` 等等，否則視障使用者根本無法操作。Flutter 內建 widget 已經接好這些；風險完全落在你自訂的那些上。

最後，要用真正的螢幕閱讀器測試，而不只是疊層。疊層是除錯輔助，不是替代品。錄一段短工作階段：開啟螢幕閱讀器走一遍主要流程，聽聽有沒有令人困惑的宣讀：「未標示」、「按鈕 按鈕」、數字被逐位唸而不是當作數量、或焦點意外跳動。這些修起來便宜，卻無法從截圖中察覺。請把語意樹當作你 widget 的公開 API，因為對相當一部分使用者而言，那是他們唯一能用的 API。

## Key Takeaway

Accessibility is not a checkbox: turn on the semantics debugger and a real screen reader, then listen to your app the way a blind user would, fixing labels, order, and actions as you go.

## Related Concepts
- Semantics tree and SemanticsAction
- MergeSemantics and OrdinalSortKey

## Diagram
```mermaid
flowchart TD
    A[Build widgets] --> B[Semantics nodes emitted]
    B --> C[Enable TalkBack or VoiceOver]
    B --> D[Enable semantics debug overlay]
    D --> E[Coloured rectangles with labels and flags]
    C --> F[Listener hears spoken output]
    E --> G[Compare overlay against speech]
    F --> G
    G --> H[Fix labels ordering and decoration]
```
