---
title: "2026-11-25 - Flutter - Learning Point 89"
tags:
  - learning
  - flutter
created: 2026-11-25
---

# The Semantics of Failure: Reading Flutter's Error Messages as a Debugging Skill

## English

Flutter's error output is unusually verbose, and beginners often scroll past it to the red screen. That is a mistake, because the framework's error messages are structured documents that usually name the exact problem, the widget responsible, and the fix. Learning to read them is one of the highest-leverage skills in Flutter, and it costs nothing but attention.

The most famous is the RenderFlex overflow. When a Row or Column's children demand more space than the parent gives, the framework paints a yellow-and-black striped bar and prints a message that includes the overflowing pixel count, the direction, and — crucially — the constraint it was given. The message tells you the incoming constraints, the size the child wanted, and often the specific child that exceeded the budget. The fix is almost never 'make the font smaller'; it is usually wrapping the offending child in Expanded or Flexible, or recognising that an unbounded constraint (like a Column inside a scrollable) means the parent never gave a maximum height at all.

A second family concerns layout with no size. 'RenderBox was not laid out' or 'hasSize' assertions appear when code reads a `RenderBox`'s size before layout has run — for example, reading `.size` between build and layout, such as in a mis-timed `addPostFrameCallback`. The message points at the assertion in the framework, which looks intimidating, but the real cause is your code asking a question too early. A related trap is a `GlobalKey`'s `currentContext` in `initState`: there the context is typically still `null`, so you get a null dereference rather than the 'hasSize' message. Similarly, 'setState() called after dispose()' tells you an async callback completed after the widget left the tree; the fix is a mounted check, not a change to setState itself.

The BuildContext errors deserve their own note. 'Looking up a deactivated widget's ancestor is unsafe' means you held onto a context and used it after the widget was removed — common when an async gap sits between an await and a Navigator.pop. The error text even suggests the remedy: check mounted first. Flutter's messages frequently include a 'The relevant error-causing widget was' section with a file and line, which is the single most useful part and the part most often skipped.

Finally, treat the full console output as the source of truth and the red screen as merely a summary. In debug mode, FlutterError.onError prints the exception, the stack, the widget that threw, and often a link to a documentation page explaining the exact assertion. Reading that block top to bottom, rather than jumping to the last line, converts error messages from obstacles into a conversation with the framework about what it expected and what you gave it.

## 中文

Flutter 的錯誤輸出異常冗長，初學者常常直接略過，只看紅畫面。這是錯的，因為框架的錯誤訊息其實是結構化的文件，通常會指名確切的問題、負責的 widget，以及修法。學會讀它們是 Flutter 裡槓桿最高的技能之一，成本只是注意力。

最有名的是 RenderFlex 溢出。當 Row 或 Column 的子項要求超過父層給的空間，框架會畫出黃黑條紋並印出訊息，內容包含溢出的像素數、方向，以及關鍵的——它收到的約束。訊息會告訴你傳入的約束、子項想要的尺寸，通常還會指出是哪個子項超出預算。修法幾乎不是「把字縮小」，通常是將出問題的子項包進 Expanded 或 Flexible，或者認清無界約束（例如可捲動區域裡的 Column）代表父層根本沒給最大高度。

第二類是「沒有尺寸的佈局」。「RenderBox was not laid out」或 hasSize 斷言，會在你於佈局執行前讀取某個 `RenderBox` 的尺寸時出現——例如在 build 與 layout 之間讀取 `.size`，像是時機抓錯的 `addPostFrameCallback`。訊息指向框架內的斷言，看起來很嚇人，但真正的原因是你的程式碼問得太早。一個相關的陷阱是在 `initState` 裡取用 `GlobalKey` 的 `currentContext`：此時 context 通常還是 `null`，所以你會拿到 null 解參照的錯誤，而不是 'hasSize' 那句訊息。同樣地，「setState() called after dispose()」告訴你某個非同步回呼在 widget 離開樹之後才完成；修法是加 mounted 檢查，而不是改 setState 本身。

BuildContext 的錯誤值得獨立一提。「Looking up a deactivated widget's ancestor is unsafe」意思是你在 widget 被移除後仍持有 context 並使用它——在 await 與 Navigator.pop 之間隔著非同步間隙時很常見。錯誤文字甚至會建議補救方法：先檢查 mounted。Flutter 的訊息經常附上「The relevant error-causing widget was」段落，含檔名與行號，這是最有用、也最常被跳過的部分。

最後，把完整的終端機輸出當作真相來源，紅畫面只是摘要。在 debug 模式下，FlutterError.onError 會印出例外、堆疊、拋出錯誤的 widget，通常還附上解釋該斷言的官方文件連結。從頭到尾讀那個區塊，而不是直接跳到最後一行，就能把錯誤訊息從障礙，變成與框架之間關於「它期待什麼、你給了什麼」的對話。

## Key Takeaway

Flutter's error text is a structured report naming the widget, the constraint, and the fix — reading the whole block instead of the last line solves most layout bugs on the spot.

## Related Concepts
- RenderFlex overflow debugging
- FlutterError.onError and error reporting

## Diagram
```mermaid
flowchart TD
    A[Red screen appears] --> B[Read full error message]
    B --> C{Which error family}
    C --> D[RenderFlex overflow]
    C --> E[RenderBox not laid out]
    C --> F[SetState after dispose]
    C --> G[Deactivated context ancestor]
    D --> H[Check constraints and wrap in Expanded or Flexible]
    E --> I[Defer size read until after layout]
    F --> J[Add mounted check]
    G --> K[Do not reuse context after async gap]
```
