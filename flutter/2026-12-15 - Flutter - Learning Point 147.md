---
title: "2026-12-15 - Flutter - Learning Point 147"
tags:
  - learning
  - flutter
created: 2026-12-15
---

# Hero Transitions and Shared Element Animations

## English

A Hero widget pairs two widgets on different routes so that, when you navigate, Flutter draws a flying copy of the child that appears to travel from the old screen's position to the new one's. The mechanism is clever: the Hero on the source route measures its child's global position and size, the destination Hero supplies the target rect, and the Navigator's overlay hosts the in-between shuttle while both real widgets are hidden. Because the animation runs in the overlay, it survives the route transition itself — the two screens can slide, fade, or be replaced entirely, and the hero still lands exactly where the destination widget will be.

That overlay shuttle has consequences. The flying widget is built from the destination Hero's child, so any stateful widget inside it will be a fresh instance with fresh state — a Hero containing a text field that the user typed into will not carry the typed text across. If you need continuity, pass the data through the route arguments and let the destination rebuild it. Hero also requires that the two widgets share a tag (a plain Object, often a string ID from your model); if two Heroes on the same route share a tag, Flutter throws, because it cannot decide which one should fly.

The flight path comes from `createRectTween`, whose own default is a straight-line `RectTween` — the familiar curved arc is supplied by `MaterialApp`, which installs a `MaterialRectArcTween` through its hero controller. You can override flightShuttleBuilder to control the intermediate widget, createRectTween to control the path, and placeholderBuilder to decide what sits in the source route while the hero is airborne — leaving a gap looks jarring, so most apps render an empty SizedBox of the same size or a muted copy.

Heroes work best for images and cards, where the visual continuity sells the navigation. For text-heavy content the effect can feel gimmicky, and for widgets whose size differs drastically between screens the stretch looks odd unless you supply a custom rect tween. Also note how reduced motion interacts with Hero. Flutter exposes two separate flags: `MediaQueryData.disableAnimations` (Android's "Remove animations") and `MediaQueryData.reduceMotion` (iOS Reduce Motion), and the latter does not by itself alter framework animations. When animations are disabled the framework scales durations down to about 5%, but `Hero` itself is not switched off — `HeroMode` is the mechanism that actually disables a hero flight. Never rely on a Hero transition to convey information the user needs.

Finally, Hero is not the only shared-element tool: HeroMode can disable heroes in a subtree (useful when a route is pushed inside a nested Navigator), and for more elaborate choreography you can build your own overlay-based transition with an AnimationController and a manual OverlayEntry. Understanding the overlay trick explains why heroes feel weightless and why their state resets.

## 中文

Hero 元件會把兩個不同路由上的元件配對起來，讓你在導航時，Flutter 畫出一個「飛行中」的子元件副本，看起來像是從舊畫面的位置移動到新畫面的位置。機制相當巧妙：來源路由上的 Hero 量度其子元件的全域位置與尺寸，目的地 Hero 提供目標矩形，而 Navigator 的 overlay 則承載中間的 shuttle，同時把兩個真實元件隱藏起來。由於動畫是在 overlay 上執行，它能跨越路由轉場本身 — 兩個畫面可以滑動、淡入淡出，甚至整個被替換，hero 仍然會準確降落在目的地元件最終所在的位置。

這個 overlay shuttle 帶來一些後果。飛行中的元件是由目的地 Hero 的子元件建構出來的，所以裡面任何有狀態的元件都會是一個全新的例項、帶著全新的狀態 — 一個包含文字輸入框的 Hero，使用者打進去的文字不會跟著飛過去。若需要延續性，就要透過路由引數傳遞資料，讓目的地重新建構。Hero 也要求兩個元件共用同一個 tag（一個普通的 Object，通常是模型裡的 ID 字串）；如果同一路由上有兩個 Hero 共用同一個 tag，Flutter 會丟擲錯誤，因為它無法決定該讓哪一個飛行。

飛行路徑由 `createRectTween` 決定，它本身的預設值是直線的 `RectTween`——我們熟悉的弧線其實是由 `MaterialApp` 透過它的 hero controller 提供 `MaterialRectArcTween`。你可以用 flightShuttleBuilder 覆寫中間的元件、用 createRectTween 控制飛行路徑，並用 placeholderBuilder 決定來源路由在 hero 飛行期間放什麼 — 留一個空洞看起來很突兀，所以多數應用會放一個同尺寸的空 SizedBox 或一個淡化的副本。

Hero 最適合用在圖片與卡片上，視覺上的連續性會讓導航更有說服力。對於大量文字的內容，效果可能顯得做作；而對於在兩個畫面之間尺寸差異極大的元件，除非你提供自訂的 rect tween，否則拉伸看起來會很怪。另外要注意「減少動態效果」與 Hero 的關係。Flutter 其實暴露兩個不同的旗標：`MediaQueryData.disableAnimations`（Android 的「移除動畫」）與 `MediaQueryData.reduceMotion`（iOS 的減少動態效果），而後者本身並不會改變框架動畫。當動畫被停用時，框架會把時長縮短到大約 5%，但 `Hero` 本身並不會被關掉——真正停用 hero 飛行的是 `HeroMode`。絕不要用 Hero 轉場來傳達使用者必須知道的資訊。

最後，Hero 並非唯一的共享元素工具：HeroMode 可以在某個子樹中停用 hero（當路由是在巢狀 Navigator 內推入時很有用），而更複雜的編排則可以用 AnimationController 加上手動的 OverlayEntry 自行建立以 overlay 為基礎的轉場。理解這個 overlay 手法，就能明白為什麼 hero 感覺輕盈，以及為什麼它的狀態會被重設。

## Key Takeaway

A Hero transition works by flying an overlay copy of the destination widget between two measured rectangles, which explains both its weightless feel and why its internal state always resets.

## Related Concepts
- Overlay and Navigator stack
- Route transitions and animation controllers

## Diagram
```mermaid
flowchart TD
A[Source Hero] --> B[Measure Global Rect]
C[Destination Hero] --> D[Supply Target Rect]
B --> E[Navigator Overlay]
D --> E
E --> F[Flying Shuttle]
F --> G[Land At Target]
E --> H[Hide Real Widgets]
```
