---
title: "2026-11-23 - Flutter - Learning Point 82"
tags:
  - learning
  - flutter
created: 2026-11-23
---

# Scrolling Deep: ScrollController, ScrollNotification, and Keeping Position Across Navigation

## English

A ScrollController is a listenable object that you attach to a scrollable widget (ListView, CustomScrollView, SingleChildScrollView) via its controller parameter. Once attached, it exposes position (a ScrollPosition with pixels, minScrollExtent, maxScrollExtent, viewportDimension) and methods like animateTo, jumpTo, and a ScrollController.offset getter. This is how you build a "scroll to top" floating button, or auto-scroll a chat to the newest message after sending. The catch: a controller can only be attached to one scroll view at a time in the typical case, and reading offset before the first layout throws, because there is no position yet. Guard with hasClients before touching position.

Notifications are the read-only counterpart. A ScrollNotification bubbles up the widget tree whenever scrolling happens, and NotificationListener<ScrollNotification> lets an ancestor react without owning the controller. You get ScrollStartNotification, ScrollUpdateNotification (with scrollDelta and metrics), ScrollEndNotification, and OverscrollNotification. This is the idiomatic way to detect "user scrolled to the bottom" for infinite lists: listen for ScrollUpdateNotification, compare metrics.pixels against metrics.maxScrollExtent minus a threshold, and trigger a fetch. Return false from the builder so the notification keeps bubbling.

For pagination, a common mistake is fetching inside itemBuilder when the last index is built. Lazy lists build a few items ahead of the viewport, so this fires early and repeatedly. Listening to notifications, or checking position in a post-frame callback, is more reliable. Also debounce: a fast fling generates many update notifications, and you do not want ten parallel network requests.

Keeping scroll position across navigation is its own problem. By default, when you push a new route and pop back, Flutter preserves the state of the previous route because it stays in the tree (just offstage). But if you use a PageStorageKey on the scroll view, Flutter stores the offset in a PageStorage bucket keyed by that widget, which survives even when the widget is rebuilt or a tab is switched inside a TabBarView. Without a PageStorageKey, switching tabs in a TabBarView may reset scroll position, because each tab's subtree is disposed when it leaves the viewport unless you use AutomaticKeepAliveClientMixin.

Finally, scroll physics interact with controllers. On iOS, BouncingScrollPhysics allows overscroll past the edge; on Android, ClampingScrollPhysics stops hard. If you programmatically animateTo a value beyond maxScrollExtent, the physics decides whether it clamps or bounces. And when you nest scrollables (a horizontal list inside a vertical one), the gesture arena decides which wins based on drag direction; setting physics: NeverScrollableScrollPhysics on the inner one and driving it with a controller is a common pattern for synchronized scroll views.

## 中文

ScrollController 是一個可監聽的物件，你透過 controller 參數把它掛到可滾動 widget（ListView、CustomScrollView、SingleChildScrollView）上。掛上之後，它會提供 position（一個 ScrollPosition，內含 pixels、minScrollExtent、maxScrollExtent、viewportDimension）以及 animateTo、jumpTo 等方法，還有 ScrollController.offset 這個 getter。這就是你實作「回到頂端」浮動按鈕，或在送出訊息後自動捲到最新訊息的聊天室的方法。要注意：一般情況下一個 controller 一次只能掛在一個滾動視圖上，而且在第一次版面配置之前讀 offset 會拋錯，因為還沒有 position。碰 position 之前先用 hasClients 檢查。

Notification 是唯讀的對應機制。每當發生滾動，ScrollNotification 就會沿 widget 樹往上冒泡，NotificationListener<ScrollNotification> 讓祖先 widget 不必持有 controller 也能反應。你會收到 ScrollStartNotification、ScrollUpdateNotification（帶 scrollDelta 與 metrics）、ScrollEndNotification 與 OverscrollNotification。這是偵測「使用者滾到底部」以實現無限列表的慣用做法：監聽 ScrollUpdateNotification，把 metrics.pixels 與 metrics.maxScrollExtent 減去一個門檻相比，再觸發抓取。builder 要回傳 false，讓 notification 繼續往上冒泡。

做分頁時，常見錯誤是在 itemBuilder 建到最後一個索引時就抓資料。惰性列表會提前建好視窗外幾個項目，所以這會提早且反覆觸發。監聽 notification，或在 post-frame callback 裡檢查 position，比較可靠。另外要防抖：快速一甩會產生大量 update notification，你總不會想要十個並行的網路請求。

跨頁面保留滾動位置是另一個問題。預設情況下，你 push 新路由再 pop 回來時，Flutter 會保留前一頁的狀態，因為它仍留在樹中（只是移到幕後）。但如果你在滾動視圖上放 PageStorageKey，Flutter 會以該 widget 為 key 把 offset 存進 PageStorage bucket，即使 widget 重建或在 TabBarView 裡切換分頁也能存活。沒有 PageStorageKey 時，在 TabBarView 切換分頁可能會重置滾動位置，因為每個分頁的子樹離開視窗後就會被銷毀——除非你用 AutomaticKeepAliveClientMixin。

最後，滾動物理解析會與 controller 互動。在 iOS 上 BouncingScrollPhysics 允許滾過邊界；在 Android 上 ClampingScrollPhysics 會硬停。如果你用程式 animateTo 到超過 maxScrollExtent 的值，物理效果決定是夾住還是彈回。而當你嵌套滾動視圖（垂直列表裡放水平列表），手勢競技場會依拖曳方向決定誰勝出；在內層設 physics: NeverScrollableScrollPhysics 並用 controller 驅動，是同步滾動視圖的常見做法。

## Key Takeaway

Use a ScrollController to command scrolling, ScrollNotification to observe it, and PageStorageKey plus keep-alive to survive navigation and tab switches — each solves a different half of the scrolling problem.

## Related Concepts
- ScrollNotification
- PageStorageKey

## Diagram
```mermaid
flowchart TD
    A[Scrollable Widget] --> B[ScrollController Attached]
    A --> C[ScrollNotification Bubbles]
    B --> D[Check hasClients]
    D --> E[Read offset or position]
    E --> F[AnimateTo or JumpTo]
    C --> G[NotificationListener Reacts]
    G --> H[Compare pixels to maxScrollExtent]
```
