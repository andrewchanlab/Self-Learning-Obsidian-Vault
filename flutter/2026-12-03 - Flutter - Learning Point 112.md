---
title: "2026-12-03 - Flutter - Learning Point 112"
tags:
  - learning
  - flutter
created: 2026-12-03
---

# Const Constructors and Widget Caching: The Cheapest Optimisation You Can Make

## English

Flutter widgets are immutable descriptions, and the framework leans hard on that immutability to skip work. When a parent rebuilds, Flutter compares the newly built widget with the old one. What Flutter actually compares is object identity: `child.widget == newWidget`, and `Widget` overrides `operator ==` to plain identity — Flutter never compares widget fields. Separately, `canUpdate(oldWidget, newWidget)` only checks that the runtime type and key match, which decides whether an existing Element can be updated in place; when it succeeds the child is still rebuilt. The `const` keyword is the most reliable way to guarantee identity holds, because a const widget is canonicalised at compile time: every occurrence of `const Text('hi')` in your program refers to the same instance, so the identity check trivially succeeds.

Without const, every rebuild allocates a new widget object. For a small tree that cost is negligible, but for a long list, a deep settings screen, or a frequently rebuilt parent, the allocation and comparison churn adds up. More importantly, a non-const widget with a new instance forces the framework to walk into the subtree and compare children, because two different instances are not automatically equal. Adding const to leaf widgets — icons, labels, padding wrappers, dividers — tells Flutter 'this subtree never changes', and the entire subtree below it is short-circuited.

The mechanism is worth understanding precisely. When an Element updates, it calls `canUpdate(oldWidget, newWidget)`, which returns true if runtimeType and key match. If true, the element updates its widget reference and then decides whether to rebuild children. For a StatelessWidget, if the new widget is identical to the old (`identical(old, new)`), the framework skips calling build() entirely. Const widgets make that identity check pass because the compiler deduplicates them. That is why the linter rule `prefer_const_constructors` exists — it is not stylistic, it is a real performance and correctness hint.

There are cases where const is impossible or unwise. If a widget depends on a value only known at runtime — a user's name, a theme colour, a MediaQuery size — it cannot be const. If a widget holds a callback that captures local state, it cannot be const. And if you are using a key to force identity changes, const is irrelevant because the key differs anyway. The practical rule: push const as far down the tree as possible, especially on leaves and on widgets that wrap static content, and let the dynamic parts stay non-const.

A related idea is hoisting widgets into fields. If a StatefulWidget's build method returns a subtree that never changes, you can build it once in initState and store it in a field, then return that field from build(). This is a manual form of the same optimisation const gives you for free, and it is useful when the subtree depends on constructor arguments but not on mutable state. The trade-off is memory: you hold the widget alive for the lifetime of the State. For most screens that is fine; for very large subtrees it may not be. The general principle stands: the cheapest widget to rebuild is the one Flutter never rebuilds at all.

## 中文

Flutter 的 widget 是不可變的描述，而框架高度依賴這份不可變性來跳過工作。當父層重建時，Flutter 會把新建立的 widget 與舊的比較。框架實際上比較的是「物件身分」：`child.widget == newWidget`，而 `Widget` 覆寫咗 `operator ==` 令佢等同身分比較——Flutter 從來唔會比較 widget 嘅欄位。另外，`canUpdate(oldWidget, newWidget)` 只檢查 runtime type 同 key 是否相符，用嚟決定現有嘅 Element 可唔可以就地更新；就算佢回傳 true，子節點仍然會重建。`const` 關鍵字係保證身分相同最可靠嘅方法，因為 const widget 會喺編譯期被正規化（canonicalised）：程式中每一處 `const Text('hi')` 都指向同一個實例，所以身分檢查必然通過。

沒有 const 的話，每次重建都會配置一個新的 widget 物件。對小樹而言成本微不足道，但對長清單、很深的設定頁，或頻繁重建的父層來說，配置與比較的開銷會累積。更重要的是，一個非 const、每次都是新實例的 widget 會逼框架走進子樹比較子節點，因為兩個不同實例不會自動相等。在葉節點 widget 加上 const——圖示、標籤、padding 包裝、分隔線——等於告訴 Flutter「這棵子樹永遠不變」，整個子樹以下都會被短路。

這個機制值得精確理解。當 Element 更新時，它會呼叫 `canUpdate(oldWidget, newWidget)`，若 runtimeType 與 key 相符就回傳 true。若為 true，element 會更新它的 widget 參照，然後決定是否重建子節點。對 StatelessWidget 而言，若新 widget 與舊的完全相同（`identical(old, new)`），框架就完全跳過呼叫 build()。Const widget 讓這個身份檢查通過，因為編譯器會去重。這就是 `prefer_const_constructors` 這條 lint 規則存在的原因——它不是風格問題，而是真正的效能與正確性提示。

有些情況 const 不可能或不適合。若 widget 依賴只有執行期才知道的值——使用者名稱、主題顏色、MediaQuery 尺寸——它就不能是 const。若 widget 持有捕捉了區域狀態的回呼（callback），它也不能是 const。而如果你用 key 來強制身份改變，const 就無關緊要，因為 key 本來就不同。實務原則是：把 const 盡量往樹的下層推，尤其是葉節點與包裝靜態內容的 widget，讓動態部分保持非 const。

一個相關概念是把 widget 提升為欄位。若 StatefulWidget 的 build 方法回傳的子樹永遠不變，你可以在 initState 建一次、存進欄位，然後 build() 直接回傳該欄位。這是 const 免費給你的同一種優化的手動版本，當子樹依賴建構子參數但不依賴可變狀態時很有用。代價是記憶體：你會在 State 的整個生命週期內持有該 widget。對多數畫面沒問題；對非常大的子樹則未必。普遍原則仍然成立：最便宜的重建，就是 Flutter 根本不重建的那個。

## Key Takeaway

Const widgets let Flutter skip entire subtrees via identity checks, so pushing const down to leaves is a real performance optimisation, not a style preference.

## Related Concepts
- Widget immutability and value equality
- Element tree and rebuild boundaries

## Diagram
```mermaid
flowchart TD
    A[Parent rebuilds] --> B[New widget built]
    B --> C{Const widget}
    C -->|Yes| D[Same canonical instance]
    C -->|No| E[New allocation]
    D --> F[Identity check passes]
    E --> G[Compare children]
    F --> H[Skip subtree rebuild]
    G --> H
```
