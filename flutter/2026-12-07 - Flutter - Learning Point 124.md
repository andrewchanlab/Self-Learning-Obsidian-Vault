---
title: "2026-12-07 - Flutter - Learning Point 124"
tags:
  - learning
  - flutter
created: 2026-12-07
---

# The Widget Lifecycle Beyond initState: Deactivate, Reassemble, and the Order of Teardown

## English

Most Flutter tutorials teach three lifecycle methods: initState, didUpdateWidget, and dispose. In practice a State object passes through a longer, more subtle sequence, and knowing the full order prevents a whole class of bugs. The full sequence for a typical State is roughly: createState, then mounted becomes true, then initState, then didChangeDependencies (which can fire more than once, whenever an InheritedWidget dependency changes), then build, then on updates didUpdateWidget followed by build, and finally deactivate, dispose, and — if the element is ever reinserted into the tree — activate. Two of these, didChangeDependencies and deactivate, are where the interesting mistakes live.

didChangeDependencies is the correct place to react to inherited data such as Theme.of(context), MediaQuery.of(context), or a provider lookup. It runs after initState and again whenever a dependency registered during build changes. If you call Theme.of(context) inside initState, it may throw or return stale data because dependencies are not yet registered. The safe pattern is: initialise with defaults in initState, do dependency-dependent setup in didChangeDependencies, and guard against doing it twice with a flag if the work is expensive. This is also why so many 'why is my theme not applying' bugs trace back to reading inherited data too early.

deactivate is the moment the element is removed from the tree but not yet disposed. Crucially, an element can be deactivated and later reactivated — for example when a widget is moved with a GlobalKey to a different part of the tree. In deactivate you should detach from external listeners or animation controllers that assume a stable tree position, but you should not assume the State is dying. dispose is the only method where you can be sure the object is going away forever, and it is where you must cancel timers, close streams, remove listener callbacks, and dispose controllers. Doing teardown work in deactivate rather than dispose is a classic source of double-subscription bugs.

There is also reassemble, which fires when hot reload happens. The framework calls reassemble on every element after a hot reload so widgets can rebuild with new code. This is why hot reload preserves State objects but not the values inside them that your new code no longer understands — the State instance survives, reassemble runs, and build executes again. If you cache something in a field that the new code expects to be initialised differently, hot reload can leave you in a half-migrated state; a hot restart is the honest fix.

The practical takeaway is to think of the lifecycle as a state machine with a clear ownership contract. Anything you acquire — a StreamSubscription, a TextEditingController, an AnimationController, a FocusNode, a listener on a ChangeNotifier — must be released in dispose. Anything that depends on inherited widgets belongs in didChangeDependencies. Anything that assumes a fixed position in the tree belongs in activate/deactivate. And anything that must survive hot reload should be designed to be reconstructible from its inputs, not from mutable field state. Getting this contract right is one of the quiet skills that separates Flutter code that behaves predictably from code that works until it does not.

## 中文

大部分 Flutter 教學都只教三個 lifecycle 方法：initState、didUpdateWidget 同 dispose。但實際上一個 State 物件會經過一條更長、更微妙嘅序列，知道完整次序可以避免一整類 bug。一個典型 State 嘅完整序列大約係：createState，然後 mounted 變 true，然後 initState，然後 didChangeDependencies（呢個可以觸發多過一次，每當有 InheritedWidget 依賴改變就會再跑），然後 build，更新時就係 didUpdateWidget 再 build，最後係 deactivate、dispose，而如果個 element 之後再被插返入樹，就會行 activate。當中 didChangeDependencies 同 deactivate 就係最容易出錯嘅兩個位。

didChangeDependencies 係對 inherited 資料（例如 Theme.of(context)、MediaQuery.of(context)，或者 provider 查詢）作出反應嘅正確地方。佢喺 initState 之後執行，之後每當 build 期間註冊咗嘅依賴改變都會再跑。如果你喺 initState 入面呼叫 Theme.of(context)，可能會拋錯或者攞到舊資料，因為依賴嗰陣仲未註冊。安全嘅做法係：喺 initState 用預設值初始化，喺 didChangeDependencies 做依賴相關嘅設定，如果嗰項工作好貴就用個 flag 防止做兩次。好多「點解我個主題唔生效」嘅 bug，其實都係追溯到太早讀 inherited 資料。

deactivate 就係 element 被移出樹但未 dispose 嘅一刻。關鍵係，一個 element 可以 deactivate 之後再 activate——例如一個 widget 用 GlobalKey 被搬去樹嘅另一個位置。喺 deactivate 你應該解除同外部 listener 或者 animation controller 嘅連結（如果佢哋假設咗固定嘅樹位置），但唔應該假設個 State 就快死。dispose 係唯一你可以肯定個物件永遠消失嘅方法，亦係你必須取消 timer、關閉 stream、移除 listener callback、dispose controller 嘅地方。喺 deactivate 而唔係 dispose 做清理工作，係經典嘅重複訂閱 bug 來源。

仲有 reassemble，佢喺 hot reload 發生時觸發。框架喺每次 hot reload 之後會對每個 element 呼叫 reassemble，令 widget 可以用新程式碼重建。呢個就係點解 hot reload 保留 State 物件，但保留唔到你新程式碼已經唔再理解嘅欄位值——State 實例生存落嚟，reassemble 跑，build 再執行。如果你喺欄位快取咗啲嘢，而新程式碼預期佢用唔同方式初始化，hot reload 就會令你卡喺一個半遷移狀態；老實嘅解決方法就係 hot restart。

實用嘅重點係將 lifecycle 睇成一個有清晰擁有權契約嘅狀態機。任何你取得嘅嘢——StreamSubscription、TextEditingController、AnimationController、FocusNode、ChangeNotifier 上面嘅 listener——都必須喺 dispose 釋放。任何依賴 inherited widget 嘅嘢都屬於 didChangeDependencies。任何假設固定樹位置嘅嘢就屬於 activate／deactivate。而任何要捱過 hot reload 嘅嘢，就應該設計成可以由輸入重建，而唔係靠可變嘅欄位狀態。搞啱呢個契約，就係令 Flutter 程式碼行為可預測、唔會「行到某一日突然唔行」嘅其中一項隱藏技能。

## Key Takeaway

The State lifecycle is a longer state machine than initState/dispose; didChangeDependencies owns inherited data, deactivate is not death, and dispose is the only safe teardown point.

## Related Concepts
- InheritedWidget dependency registration
- Hot reload and reassemble

## Diagram
```mermaid
flowchart TD
    A[createState] --> B[mounted true]
    B --> C[initState]
    C --> D[didChangeDependencies]
    D --> E[build]
    E --> F[didUpdateWidget]
    F --> E
    E --> G[deactivate]
    G --> H[dispose]
    G --> I[activate]
    I --> E
```
