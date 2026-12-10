---
title: "2026-12-07 - Flutter - Learning Point 125"
tags:
  - learning
  - flutter
created: 2026-12-07
---

# Composition Over Configuration: How Small Widgets Beat Big Parameter Lists

## English

Flutter's design philosophy is that widgets should be small, single-purpose, and combined rather than configured. The framework itself demonstrates this: a Row does not have a 'centre the middle child' flag, you wrap the child in Expanded or Center. A Container is not a single opaque primitive; it is documented as a convenience that composes Padding, Align, ConstrainedBox, DecoratedBox, Transform, and ClipPath depending on which arguments you pass. This is not just aesthetic — it has real consequences for rebuild scope, const-ness, testability, and how easily the code can be read by the next person.

Consider a 'card' widget with fifteen optional parameters: leading icon, trailing icon, subtitle, badge, onTap, onLongPress, selected state, and so on. Every new requirement adds a boolean or a nullable field, and eventually the widget has a combinatorial explosion of states, most of which are never tested. The compositional alternative is to make the card a thin shell that accepts a child, and let callers compose the internals: a ListTile inside a Card, or a custom Row. When a new requirement appears, the caller writes a new composition rather than the library author adding a sixteenth flag. This is the same principle as the Unix philosophy of small tools, and it is why Flutter's own widgets tend to have narrow, obvious parameter lists.

There is a performance angle too. A widget with many parameters that are computed inline (for example, building a TextSpan tree in the constructor) will rebuild that work every time the parent rebuilds, even if the values are identical. Splitting into smaller widgets lets you mark the leaves const, so the framework can skip rebuilding them entirely. It also lets you insert a Builder or a stateful boundary at exactly the right place, so a setState only rebuilds the small subtree that actually changed. Big configurable widgets tend to have setState at the top, which rebuilds everything below.

Composition also improves testability. A small widget that takes a child can be tested with a trivial placeholder child, isolating the shell's behaviour (tap handling, semantics, padding) from its content. A monolithic widget forces you to construct a full realistic dataset just to test that the tap handler fires. And it improves readability: a build method that reads like a nested outline of Padding > Column > [Text, SizedBox, Row] is self-documenting in a way that a call to Card(everything: ...) is not.

The counterpoint is that composition can be overdone. Extracting a widget for every two lines creates a maze of files and makes the tree harder to follow in the inspector. The heuristic most experienced Flutter developers use is: extract when the subtree is reused, when it has its own state or lifecycle, when it needs its own const-ness or RepaintBoundary, or when the parent build method has become too long to read in one screen. Otherwise, inline composition is fine. The goal is not maximal decomposition but a tree whose shape communicates intent.

## 中文

Flutter 嘅設計哲學係 widget 應該細、單一用途、靠組合而唔係靠配置。框架本身就示範咗呢一點：Row 冇一個「將中間個仔置中」嘅 flag，你係將個仔包喺 Expanded 或者 Center 入面。Container 唔係一個單一嘅不透明原語；佢被明文記載為一個便利工具，會根據你傳入邊啲參數而組合 Padding、Align、ConstrainedBox、DecoratedBox、Transform 同 ClipPath。呢個唔單止係美學問題——佢對重建範圍、const 化、可測試性，以及下一個人容唔容易讀得明，都有真實後果。

試想像一個有十五個可選參數嘅「卡片」widget：前置圖示、後置圖示、副標題、徽章、onTap、onLongPress、選中狀態等等。每有新需求就加一個 boolean 或者一個可為 null 嘅欄位，最後個 widget 有爆炸性嘅狀態組合，當中大部分從來冇被測試過。組合式嘅替代方案係將卡片變成一個接受 child 嘅薄殼，由呼叫者組合內部：Card 入面一個 ListTile，或者自訂嘅 Row。有新需求出現嘅時候，呼叫者寫一個新組合，而唔係由函式庫作者加第十六個 flag。呢個同 Unix 細工具哲學係同一個原則，亦係點解 Flutter 自己嘅 widget 傾向有窄而明顯嘅參數列表。

仲有效能角度。一個有好多參數、而參數喺 inline 計算（例如喺 constructor 入面建立 TextSpan 樹）嘅 widget，每次父層重建都會重做嗰啲工作，即使數值完全一樣。拆成更細嘅 widget 就可以將葉節點標記為 const，令框架可以完全跳過重建佢哋。佢亦令你可以喺啱嘅位置插入 Builder 或者 stateful 邊界，令 setState 只重建真正改變咗嘅細子樹。大而可配置嘅 widget 通常會將 setState 放喺頂層，結果下面所有嘢都重建。

組合亦改善可測試性。一個接受 child 嘅細 widget 可以用一個簡單嘅佔位 child 嚟測試，將外殼嘅行為（點擊處理、semantics、padding）同佢嘅內容隔離。一個 monolithic widget 就逼你要砌一整套真實數據，先測試到點擊處理器有冇觸發。佢亦改善可讀性：一個 build 方法讀落去好似 Padding > Column > [Text, SizedBox, Row] 咁嘅嵌套大綱，本身就係自我說明；而一句 Card(everything: ...) 就唔係。

反過來講，組合都可以過度。每兩行就抽一個 widget 會造成檔案迷宮，令個樹喺 inspector 度更難跟。有經驗嘅 Flutter 開發者多數用呢個判斷準則：當子樹被重用、當佢有自己嘅狀態或 lifecycle、當佢需要自己嘅 const 化或者 RepaintBoundary、或者當父層 build 方法長到一屏讀唔完，就抽。否則 inline 組合冇問題。目標唔係最大程度分解，而係一個形狀本身傳達到意圖嘅樹。

## Key Takeaway

Small composable widgets beat parameter-heavy configurable ones because they localise rebuilds, enable const, and make tests and reading easier.

## Related Concepts
- Const constructors and widget caching
- The build method contract

## Diagram
```mermaid
flowchart TD
    A[Big Configurable Widget] --> B[Many Optional Parameters]
    B --> C[Combinatorial State Explosion]
    B --> D[Inline Computed Values]
    D --> E[Rebuilds On Every Parent Rebuild]
    C --> F[Untested States]
    A --> G[Small Composed Widgets]
    G --> H[Const Leaves Skip Rebuild]
    G --> I[Precise Rebuild Boundaries]
```
