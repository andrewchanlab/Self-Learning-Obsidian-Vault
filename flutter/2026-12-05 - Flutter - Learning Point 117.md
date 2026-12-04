---
title: "2026-12-05 - Flutter - Learning Point 117"
tags:
  - learning
  - flutter
created: 2026-12-05
---

# Mouse, Trackpad, and Stylus: How Flutter Handles Pointers Beyond the Touchscreen

## English

Most Flutter tutorials assume a finger, but a Flutter app on desktop, web, or a Chromebook receives events from mice, trackpads, and styluses too — and those devices behave nothing like a fingertip. Flutter models every input as a PointerEvent delivered through the gesture system, and the same tap you write for mobile can arrive from a left mouse button, a pen tip, or a trackpad click. The framework distinguishes them through the `kind` field on pointer events (touch, mouse, stylus, invertedStylus, trackpad), which propagates through the gesture recognisers so you can branch on it.

The practical consequence is hover. A touchscreen has no concept of a cursor resting over a widget, so widgets like InkWell expose `onHover` and `mouseCursor`, and Flutter synthesises hover events only for devices that report a mouse-like pointer. If you build a custom widget with a GestureDetector and never add MouseRegion, users on desktop get no visual feedback that the thing is clickable — a subtle but real accessibility and usability gap. MouseRegion also lets you swap the cursor (SystemMouseCursors.click, .text, .basic) so the pointer itself communicates affordance.

Trackpads are their own beast. Modern Flutter receives trackpad gestures as pan and zoom events with a distinct kind, which matters because a two-finger scroll on a trackpad should feel like scrolling, not like dragging content with a finger. Flutter's ScrollBehavior decides which devices are allowed to drag a scrollable: by default, touch drags scroll, but mouse drags do not — you have to opt in by overriding `dragDevices` on a custom ScrollBehavior if you want click-and-drag scrolling on desktop. This is why a ListView that scrolls fine on a phone seems 'stuck' when you try to drag it with a mouse in a desktop build.

Stylus input adds pressure and tilt. Flutter's pointer events carry `pressure`, `tilt`, and `kind`, so a drawing app can read how hard the pen is pressed and respond with thinner or thicker strokes. On platforms that support it, the stylus is reported separately from touch, letting you reject palm touches while accepting the pen — the same problem a real drawing tablet solves in hardware.

Finally, there is the question of what counts as a 'primary' button. Flutter's `kPrimaryButton`, `kSecondaryButton`, and `kMiddleMouseButton` constants let you distinguish left, right, and middle clicks in a gesture callback, which is how context menus on desktop get wired. Getting this right is the difference between an app that merely runs on desktop and one that feels native there.

## 中文

大部分 Flutter 教學都假設使用者用手指操作，但一個跑在桌面、網頁或 Chromebook 上的 Flutter 應用，其實同時會收到滑鼠、觸控板與觸控筆的事件——而這些裝置的行為跟指尖完全不同。Flutter 把每一種輸入都建模成 PointerEvent，經手勢系統派發；你為手機寫的那個 tap，可能來自滑鼠左鍵、筆尖或觸控板點選。框架透過指標事件的 `kind` 欄位（touch、mouse、stylus、invertedStylus、trackpad）區分它們，這個欄位會一路傳到各手勢辨識器，讓你可以按型別分支處理。

最實際的後果是 hover（懸停）。觸控螢幕根本沒有「遊標停在某個 widget 上方」的概念，所以像 InkWell 這類 widget 會提供 `onHover` 與 `mouseCursor`，而 Flutter 只會為回報為滑鼠類的指標合成 hover 事件。如果你自製一個用 GestureDetector 的 widget 卻沒加 MouseRegion，桌面使用者就完全沒有視覺回饋顯示「這個東西可以按」——這是個細微但真實的可用性與無障礙缺口。MouseRegion 還讓你替換遊標（SystemMouseCursors.click、.text、.basic），讓指標本身就傳達可互動的暗示。

觸控板是另一回事。現代 Flutter 會把觸控板手勢當成帶有獨立 kind 的平移與縮放事件來接收，這很重要，因為觸控板上的兩指捲動應該感覺像「捲動」，而不是像用手指拖動內容。Flutter 的 ScrollBehavior 決定哪些裝置可以拖動可捲動元件：預設情況下，觸控拖曳會捲動，但滑鼠拖曳不會——如果你想在桌面版支援按住滑鼠拖曳捲動，就要覆寫自訂 ScrollBehavior 的 `dragDevices`。這就是為什麼一個在手機上順暢捲動的 ListView，到了桌面版你用滑鼠去拖卻像「卡住」了。

觸控筆輸入還多了壓力與傾斜。Flutter 的指標事件帶有 `pressure`、`tilt` 與 `kind`，所以繪圖 App 可以讀取筆壓，並用更細或更粗的筆畫回應。在支援的平臺上，觸控筆會與觸控分開回報，讓你可以拒絕手掌觸碰而只接受筆尖——這正是真實繪圖板在硬體層解決的同一個問題。

最後是「哪個鍵才算主要按鈕」的問題。Flutter 的 `kPrimaryButton`、`kSecondaryButton`、`kMiddleMouseButton` 常數讓你可以在手勢回呼中區分左、右、中鍵，桌面版的右鍵選單就是這樣接起來的。把這件事做對，就是「應用只是能在桌面跑」與「應用在桌面上感覺原生」之間的差別。

## Key Takeaway

Flutter's pointer system distinguishes touch, mouse, stylus, and trackpad through PointerEvent.kind, and desktop usability depends on explicitly adding hover, cursor, and drag-device support that touchscreens never needed.

## Related Concepts
- Gesture Arena and Hit Testing
- Scroll Physics and Ballistic Simulation

## Diagram
```mermaid
flowchart TD
    A[Pointer Input Device] --> B{PointerEvent kind}
    B -->|touch| C[Touch Path]
    B -->|mouse| D[Mouse Path]
    B -->|stylus| E[Stylus Path]
    B -->|trackpad| F[Trackpad Path]
    C --> G[GestureDetector Tap]
    D --> H[MouseRegion Hover and Cursor]
    F --> I[ScrollBehavior dragDevices]
    H --> J[Desktop Feedback]
    I --> J
```
