---
title: "2026-11-30 - Flutter - Learning Point 107"
tags:
  - learning
  - flutter
created: 2026-11-30
---

# Widgets, Elements, and Keys: Why the Same Widget Can Mean Different Things

## English

The word 'widget' in Flutter is misleadingly casual. A widget is an immutable description — a blueprint — not a living object. Every time you call setState, the framework throws away the old widgets and builds new ones. If widgets were the real objects, the whole UI would be destroyed and recreated on every keystroke. It survives because of the element tree: elements are the persistent, mutable objects that hold a widget, a parent, and a slot in the tree. When a new widget arrives, Flutter asks: can this element reuse it? That matching process is called reconciliation, and it is where keys earn their keep.

By default, Flutter matches children by position and by runtime type. If you have a Column with two Text widgets and you reorder them, Flutter sees two Text widgets in the same two slots and simply updates their text — it does not know you swapped them. That is fine for stateless text, but disastrous for stateful widgets: a TextField's cursor position, a checkbox's checked state, and an AnimationController's progress all live in the element, not the widget. Swap two stateful children without keys and their state stays put while their content moves — the classic 'my checkbox state jumped to the wrong row' bug.

A Key is a hint to the reconciler: 'this element is this specific thing, not just whatever is in this slot.' When you reorder a list of stateful rows, give each row a ValueKey built from its stable identifier (a database id, not the index). Now Flutter can match old elements to new widgets by key rather than by position, and state follows the row it belongs to. GlobalKey goes further: it is globally unique, lets you reach an element's state from outside the tree, and forces the element to move rather than be recreated — which is why GlobalKeys are powerful and easy to misuse.

There are subtleties. A key only needs to be unique among siblings, not globally, and that is why ValueKey is cheap. Two widgets with the same key in the same list is an error the framework will catch. Using the index as a key is almost always a bug when the list can reorder or insert — it defeats the whole point, because the index is exactly the thing that changes. And keys do not help across different parents: if a widget moves to a different part of the tree, it will be recreated unless you use a GlobalKey to explicitly reparent it.

The mental model: widgets are cheap, throwaway descriptions; elements are the durable identity; keys are the labels that let the reconciler keep identity stable across rebuilds. Once you internalize this, a whole class of 'why did my state reset?' and 'why did my animation restart?' bugs becomes obvious. It also explains why Flutter can rebuild aggressively without paying a huge cost — most rebuilds only touch the widget layer, and elements are reused whenever the shape of the tree allows.

## 中文

Flutter 裡面「widget」這個詞其實幾誤導。Widget 係一個不可變的描述 —— 一張藍圖 —— 而唔係一個活生生的物件。每次你叫 setState，框架就丟棄舊 widget 並建立新的。如果 widget 就係真正嘅物件，咁每次打字整個 UI 都會被銷毀再重建。它之所以撐得住，全靠 element tree：element 係持久、可變的物件，持有 widget、parent、以及樹上的位置。當新 widget 來到，Flutter 會問：這個 element 可否重用？這個配對過程叫 reconciliation（協調），而 key 就係喺呢度發揮作用。

默認情況下，Flutter 靠位置和 runtime type 配對小孩子。如果你有個 Column 裝住兩個 Text，然後調換次序，Flutter 見到兩個 Text 喺同兩個位置，就單純更新文字 —— 它唔知你調換咗。對無狀態文字冇問題，但對有狀態 widget 就災難：TextField 的光標位置、checkbox 的勾選狀態、AnimationController 的進度，全部住喺 element 而唔係 widget。調換兩個有狀態小孩子而唔用 key，佢哋嘅狀態會留在原位而內容就移咗 —— 典型嘅「我個 checkbox 狀態跳咗去錯嘅一行」bug。

Key 係向 reconciler 發出的提示：「這個 element 係呢個特定嘅嘢，唔係單單佔住呢個位置嘅任何嘢。」當你重排一串有狀態的列，就畀每一列一個由穩定識別碼（例如資料庫 id，而唔係 index）建立的 ValueKey。咁 Flutter 就可以靠 key 而唔係位置去配對舊 element 同新 widget，狀態就會跟住佢所屬嘅列。GlobalKey 就更進一步：它全局唯一，讓你從樹外接觸 element 的 state，並強制 element 移動而唔係重建 —— 所以 GlobalKey 好強大，但亦好易用錯。

有幾個微妙位。Key 只需在兄弟之間唯一，唔需要全局唯一，所以 ValueKey 成本低。同一個 list 入面兩個 widget 用同一個 key 係錯誤，框架會捉到。用 index 做 key 幾乎永遠係 bug（當 list 會重排或插入時）—— 因為 index 正正就係會變嘅嘢，等於冇用。而且 key 喺唔同 parent 之間幫唔到手：如果 widget 搬去樹的另一部分，除非你用 GlobalKey 明確重新掛載，否則它會被重建。

心智模型係：widget 係便宜、用完即棄的描述；element 係持久身份；key 係讓 reconciler 在重建之間保持身份穩定的標籤。一旦內化這點，一大堆「為何我狀態被重置？」「為何我動畫重新開始？」的 bug 就一目了然。這亦解釋咗為何 Flutter 可以積極重建而唔使付出巨大成本 —— 大部分重建只觸及 widget 層，而只要樹的形狀允許，element 就會被重用。

## Key Takeaway

Widgets are throwaway blueprints, elements are durable identity, and keys are the labels that tell the reconciler which element is which across rebuilds.

## Related Concepts
- Element reconciliation
- ValueKey and GlobalKey semantics

## Diagram
```mermaid
flowchart TD
    A[setState called] --> B[New widgets built]
    B --> C[Reconciliation starts]
    C --> D[Match by position and type]
    D --> E[No keys state stays in slot]
    D --> F[Keys given match by key]
    E --> G[Stateful state jumps wrong row]
    F --> H[State follows correct row]
```
