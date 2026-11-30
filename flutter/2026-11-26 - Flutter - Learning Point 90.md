---
title: "2026-11-26 - Flutter - Learning Point 90"
tags:
  - learning
  - flutter
created: 2026-11-26
---

# Text Editing Under the Hood: TextEditingController, Selection, and the ValueNotifier Pattern

## English

A TextField looks like a simple box, but behind it sits one of the most stateful objects in Flutter: the TextEditingController. It is a ChangeNotifier that holds a TextEditingValue — a single immutable object bundling the current string, a TextSelection (base offset, extent offset, and an affinity flag), and the composing range used by input methods (IME). Because it is a Listenable, the EditableText widget subscribes to it and rebuilds only the pieces that need to change, which is why typing stays smooth even in long forms. Understanding this matters because most text-field bugs are really controller-lifecycle bugs.

The controller is also a two-way pipe. When the user types, the platform's text input plugin sends an update through a channel and the controller's value is replaced; when your code calls controller.text = 'x' or sets selection, the controller notifies and Flutter pushes the new editing state back down to the platform so the native keyboard and cursor agree. That is why mutating controller.text from inside a listener can cause the cursor to jump to the end: assigning .text resets the selection to a collapsed offset at the end by default. If you want to preserve the cursor, build a new TextEditingValue with the old selection and assign controller.value instead.

A subtle but important detail is the composing region. When you type with a predictive keyboard or an East Asian IME, the platform reports text that is not yet committed — underlined in most keyboards. The composing range marks those characters so Flutter can render the underline and so your listeners can decide to ignore intermediate states. If you transform input (say, uppercasing or filtering digits) and you clobber the composing range on every keystroke, IME users get broken behaviour. The safe pattern is to check value.composing and only transform text when composing.isValid is false.

Disposal is the other classic trap. A TextEditingController holds listeners and must be disposed in State.dispose, otherwise it leaks for the lifetime of the app. The same is true of FocusNode and any AnimationController you own. A common symptom of forgetting disposal is a controller still firing listeners after a screen is popped, or 'setState called after dispose' errors when an async callback touches a widget that is gone. Pairing each controller with a matching dispose call is the single highest-value habit when building forms.

Finally, remember that the controller is not the only source of truth. FocusNode decides whether the field is active and drives the keyboard; the selection and the composing region live in the value; and the widget's own build reads the value. If you find yourself fighting cursor position, autofocus, or keyboard dismissal, the fix is usually to reason about which of these three objects is out of sync rather than to add more setState calls.

## 中文

一個 TextField 看起來只是個簡單的方框，但它背後藏著 Flutter 裡其中一個最有狀態的物件：TextEditingController。它是一個 ChangeNotifier，持有一個 TextEditingValue —— 一個不可變物件，把當前字串、一個 TextSelection（base offset、extent offset，以及 affinity 標記），還有輸入法（IME）使用的 composing range 綁在一起。因為它是 Listenable，EditableText 會訂閱它，只重建需要改變的部分，所以即使在長表單裡打字依然順暢。理解這一點很重要，因為大部分文字輸入框的 bug，其實都是 controller 生命週期的 bug。

Controller 同時是一條雙向管道。當使用者打字時，平臺的文字輸入 plugin 透過 channel 送來更新，controller 的 value 被替換；當你的程式碼設定 controller.text = 'x' 或設定 selection，controller 發出通知，Flutter 再把新的編輯狀態推回平臺，令原生鍵盤和遊標保持一致。這就是為何在 listener 裡改 controller.text 會令遊標跳到最尾：指派 .text 預設會把 selection 重設成結尾的 collapsed offset。想保留遊標，就應該用舊的 selection 建立一個新的 TextEditingValue，然後指派 controller.value。

一個微妙但重要的細節是 composing region。當你用預測式鍵盤或東亞輸入法打字，平臺會回報尚未確認的文字 —— 大多數鍵盤會加底線顯示。Composing range 標記這些字元，讓 Flutter 可以畫底線，也讓你的 listener 可以決定忽略中間狀態。如果你轉換輸入（例如轉大寫或過濾數字），而每次按鍵都清掉 composing range，輸入法使用者就會遇到壞掉的行為。安全的做法是檢查 value.composing，只在 composing.isValid 為 false 時才轉換文字。

銷毀是另一個經典陷阱。TextEditingController 持有 listener，必須在 State.dispose 裡銷毀，否則它會在整個 app 生命週期內洩漏。FocusNode 和你擁有的任何 AnimationController 也一樣。忘記銷毀的常見症狀，是畫面被 pop 之後 controller 仍然觸發 listener，或者非同步 callback 接觸到已消失的 widget 而出現「setState called after dispose」錯誤。為每個 controller 配一個對應的 dispose 呼叫，是建立表單時最高價值的習慣。

最後，記住 controller 不是唯一的真相來源。FocusNode 決定欄位是否活躍並驅動鍵盤；selection 和 composing region 存在 value 裡；widget 自己的 build 讀取 value。如果你發現自己在和遊標位置、autofocus 或鍵盤收起搏鬥，解法通常是搞清楚這三個物件哪一個不同步，而不是加更多 setState。

## Key Takeaway

A TextField is really three cooperating objects — controller, focus node, and the platform's text input — and most text bugs come from letting them fall out of sync or from never disposing them.

## Related Concepts
- TextEditingValue and composing region
- FocusNode and keyboard lifecycle

## Diagram
```mermaid
flowchart TD
    A[User types] --> B[Platform input plugin]
    B --> C[Controller value replaced]
    C --> D[TextEditingValue string selection composing]
    D --> E[ChangeNotifier notifies]
    E --> F[EditableText rebuilds]
    G[Code sets controller value] --> E
    E --> H[State pushed to platform]
```
