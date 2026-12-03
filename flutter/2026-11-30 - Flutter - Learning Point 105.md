---
title: "2026-11-30 - Flutter - Learning Point 105"
tags:
  - learning
  - flutter
created: 2026-11-30
---

# Scrollable Widgets and the Viewport: How Flutter Decides What to Build

## English

A scrolling list in Flutter is not a giant widget that builds everything at once. It is a Viewport — a widget whose job is to know how tall (or wide) the visible window is — paired with a Sliver, a piece of scrollable content that can be asked for only the children that fall inside that window. When you write ListView.builder, Flutter creates a SliverList under the hood. The viewport asks the sliver: 'Given my current scroll offset and my extent, which children do you need?' The sliver answers with a range of indices, and only those children get built and laid out. This is why a ListView with 100,000 items costs roughly the same as one with twenty — the cost is proportional to what fits on screen, not to the length of the data.

The key abstraction is the SliverConstraints object: it carries scrollOffset, remainingPaintExtent, and a few other numbers that describe how much room the viewport has left. A sliver must answer with a SliverGeometry describing how far it painted, how far it scrolled, and whether it is done. If you write a custom sliver, you are responsible for that geometry, and getting it wrong produces the classic 'sliver did not paint enough' error. The framework trusts your geometry, so it will happily leave blank space or paint outside the viewport if you lie to it.

A Column inside a SingleChildScrollView is a different beast. The Column builds every child eagerly, because it has no concept of a viewport — it just stacks everything and lets the scroll view clip. That is fine for a form with ten fields and disastrous for a feed with a thousand posts. The rule of thumb: if the content is unbounded or long, use a sliver-based widget (ListView, GridView, CustomScrollView). If it is short and fixed, a Column inside a scroll view is simpler and perfectly fine.

CustomScrollView is where slivers shine. It lets you compose a SliverAppBar that collapses as you scroll, a SliverList of content, and a SliverToBoxAdapter for a single non-sliver widget, all sharing one scroll position. Each sliver is independent and only builds what it needs. This is how apps get pinned headers, parallax effects, and sticky section titles without any manual scroll math — the viewport coordinates the slivers, and each sliver handles its own slice of the work.

One subtlety: scroll position is owned by a ScrollController, and the same controller can drive multiple scrollables if you attach it carefully (though usually you want one controller per scroll view). When you hear 'keep the scroll position across navigation,' the mechanism is that the ScrollController (or a PageStorageKey) remembers the offset, and the viewport restores it when it rebuilds. Understanding the viewport-sliver split makes all of these behaviors feel like consequences of one clean design rather than a pile of special cases.

## 中文

Flutter 裡的可捲動清單並不是一個一次過建立所有內容的巨型 widget。它其實是一個 Viewport（視口）—— 負責知道可見視窗有多高（或多寬）—— 配上一塊 Sliver（可捲動內容的片段），而 Sliver 只會被要求提供落在視窗內的小孩子。當你寫 ListView.builder 時，Flutter 底層建立的是 SliverList。視口會問 Sliver：「以我目前的捲動偏移和可用高度，你需要哪些小孩子？」Sliver 會回覆一段索引範圍，只有那些小孩子會被建立和排版。這就是為何一個有十萬項的 ListView 成本同一個只有二十項的差不多 —— 成本取決於螢幕上放得下幾多，而唔係資料總長度。

核心抽象是 SliverConstraints 物件：它帶著 scrollOffset、remainingPaintExtent 等幾個數字，描述視口還剩幾多空間。Sliver 必須回覆一個 SliverGeometry，講清楚它畫了幾遠、捲了幾遠、是否已完成。如果你寫自訂 Sliver，你就要負責那個幾何資料，搞錯就會出現經典的「sliver did not paint enough」錯誤。框架係信任你報嘅數，所以你報錯佢會照單全收，結果就是留白或者畫出視口以外。

Column 放在 SingleChildScrollView 裡面就完全是另一回事。Column 會即刻建立所有小孩子，因為它根本冇視口概念 —— 它只係將所有嘢疊起，再由 scroll view 負責裁剪。十個欄位的表單冇問題，但一千篇貼文的動態就災難性。經驗法則：如果內容無上限或者好長，用 Sliver 系 widget（ListView、GridView、CustomScrollView）；如果短而固定，Column 加 scroll view 更簡單亦完全冇問題。

CustomScrollView 就係 Sliver 發光的地方。它讓你組合一個隨捲動收合的 SliverAppBar、一個 SliverList 內容，以及一個包住單一非 Sliver widget 的 SliverToBoxAdapter，全部共用同一個捲動位置。每個 Sliver 獨立運作，只建立自己需要嘅部分。App 之所以能夠有釘住嘅標題、視差效果、黏性分區標題，而唔需要手動計捲動數學，就是靠這個設計 —— 視口協調各個 Sliver，每個 Sliver 處理自己嗰份工作。

一個微妙之處：捲動位置由 ScrollController 擁有，同一個 controller 可以驅動多個 scrollable（但要小心 attach）。當你聽到「跨導航保留捲動位置」，機制就是 ScrollController（或 PageStorageKey）記住偏移，視口重建時再還原。理解視口與 Sliver 的分工，會令以上所有行為都像同一個乾淨設計的必然結果，而唔係一堆特例。

## Key Takeaway

Flutter's scrolling is a viewport-sliver contract: only the children that fit on screen get built, which is why long lists stay cheap.

## Related Concepts
- SliverConstraints and SliverGeometry
- CustomScrollView composition

## Diagram
```mermaid
flowchart TD
    A[Scrollable Widget] --> B[Viewport]
    B --> C[Sliver]
    B --> D[SliverConstraints]
    D --> E[Scroll Offset and Extent]
    C --> F[SliverGeometry]
    C --> G[Build Only Visible Children]
    F --> H[Paint and Done]
```
