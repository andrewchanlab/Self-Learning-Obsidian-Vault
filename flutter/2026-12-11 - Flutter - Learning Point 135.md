---
title: "2026-12-11 - Flutter - Learning Point 135"
tags:
  - learning
  - flutter
created: 2026-12-11
---

# The Text Input Connection: How a Flutter TextField Talks to the Native Keyboard

## English

When you tap a TextField, Flutter does not draw a keyboard. It asks the operating system to show its own, and then holds a live conversation with it through a TextInputConnection. The TextInputClient interface is what your editable widget implements: the engine calls back into it with editing updates such as new text, selection changes, and composing regions, and your widget responds by updating its TextEditingValue. The TextEditingValue is the single source of truth — a string, a TextSelection with base and extent offsets, and a composing range that marks text the IME is still assembling. Understanding this contract explains a whole class of bugs: cursor jumps, duplicate characters in East Asian input, and selection resets after a rebuild.

The interesting part is the composing region. With a Latin keyboard, most characters are committed immediately, but with a pinyin or Japanese IME the user types romaji, sees a candidate list, then commits. During that window the platform reports text as 'composing', and Flutter renders it with an underline. If your code overwrites the controller's value mid-composition — say, a formatter that trims whitespace on every change — you can destroy the composing range and the IME loses its place, producing garbled input. This is why TextInputFormatter runs on committed edits and why blindly calling controller.text = something inside a listener is a common source of pain.

There is also a lifecycle to the connection. FocusNode gains focus, the engine opens a connection with configuration (keyboard type, capitalization, autocorrect, input action), and the OS keyboard appears. When focus moves or the widget is disposed, the connection must be closed, otherwise the keyboard can linger or the engine can complain about a leaked client. Flutter's EditableText handles this for you, but if you build a custom text-editing widget you must call TextInput.finishAutofillContext and close the connection yourself in dispose.

On desktop and web the picture changes again. On web the browser's own input element is used invisibly and synced, which is why some IME behaviours differ from mobile. On desktop, physical keyboards feed key events through the hardware keyboard system while the text input plugin still handles IME composition for languages that need it. Knowing that 'text input' is a channel-mediated negotiation, not a widget drawing letters, makes you much better at diagnosing the weird cases.

## 中文

當你點選一個 TextField，Flutter 並不會自己畫一個鍵盤。它會要求作業系統顯示原生的鍵盤，然後透過 TextInputConnection 與它保持即時對話。TextInputClient 介面就是你的可編輯元件所實作的：引擎會回呼它，帶來編輯更新，例如新文字、選取範圍變動、組字區域，而你的元件則以更新 TextEditingValue 來回應。TextEditingValue 是唯一的真實來源——一個字串、一個帶有 base 與 extent 偏移的 TextSelection，以及一個標記 IME 仍在組字中的 composing range。理解這份契約，就能解釋一整類的錯誤：遊標跳動、東亞輸入法下的重複字元，以及重建後選取範圍被重設。

有趣的部分是組字區域（composing region）。用拉丁鍵盤時，大部分字元會立即提交，但用拼音或日文 IME 時，使用者先打羅馬拼音、看到候選清單，然後才提交。在那段期間，平臺會把文字回報為「組字中」，而 Flutter 會以底線渲染它。如果你在組字途中覆寫 controller 的值——比如一個每次變更都修剪空白的 formatter——你可能會破壞組字範圍，IME 就失去位置，產生亂碼。這就是為何 TextInputFormatter 是作用在已提交的編輯上，也是為何在 listener 裡盲目呼叫 controller.text = 某值，是常見的痛點來源。

這個連線也有生命週期。FocusNode 取得焦點，引擎以組態（鍵盤型別、自動大寫、自動校正、輸入動作）開啟連線，然後作業系統鍵盤出現。當焦點移走或元件被銷毀時，連線必須關閉，否則鍵盤可能殘留，或引擎會抱怨有外洩的 client。Flutter 的 EditableText 已幫你處理，但如果你自建文字編輯元件，你必須在 dispose 裡自行呼叫 TextInput.finishAutofillContext 並關閉連線。

在桌面與網頁上，情況又不同。在網頁上，瀏覽器自己的 input 元素會被隱形地使用並同步，這就是為何某些 IME 行為與行動端不同。在桌面上，實體鍵盤透過硬體鍵盤系統送出按鍵事件，而文字輸入外掛仍會處理需要它的語言的 IME 組字。知道「文字輸入」是一場經由 channel 中介的協商，而不是元件在畫字母，會讓你更擅長診斷那些詭異的個案。

## Key Takeaway

Text input in Flutter is a live negotiation with the OS keyboard through TextInputConnection, and respecting the composing region is what keeps IME input from breaking.

## Related Concepts
- TextEditingController
- Input Method Editor (IME)

## Diagram
```mermaid
flowchart TD
    A[User taps TextField] --> B[FocusNode gains focus]
    B --> C[Engine opens TextInputConnection]
    C --> D[OS keyboard appears with config]
    D --> E[IME sends editing updates]
    E --> F[TextInputClient callback]
    F --> G[Widget updates TextEditingValue]
    G --> H[Composing region marked or committed]
    H --> E
    B --> I[Focus moves or widget disposed]
    I --> J[Connection closed]
```
