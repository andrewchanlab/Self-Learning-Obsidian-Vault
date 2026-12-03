---
title: "2026-12-02 - Flutter - Learning Point 109"
tags:
  - learning
  - flutter
created: 2026-12-02
---

# Widgets Are Immutable Descriptions: Understanding Value Equality and Why It Matters

## English

A subtle but powerful idea in Flutter is that widgets are immutable configuration objects, not living UI elements. When you write Text('hello'), you are not creating a text view — you are creating a small, frozen description that says 'there should be a text here with these properties'. The actual living thing is the Element, which holds the widget as its current configuration and gets reused across rebuilds. This distinction explains a lot of behaviour that otherwise seems mysterious, especially around why some rebuilds are cheap and others are not.

Because widgets are immutable, Flutter can compare old and new widget instances cheaply to decide whether a subtree needs to be rebuilt. The framework calls canUpdate(oldWidget, newWidget) which checks runtimeType and key. If both match, the element is reused and simply updates its widget reference. This is why passing a new Text('hello') every build is fine — the element is not thrown away, it just gets a new configuration. But if you change the runtimeType (e.g. from Text to RichText) or the Key, the element is destroyed and rebuilt from scratch, losing its state.

This is where const constructors earn their keep. A const Text('hello') is canonicalized at compile time — every occurrence of the exact same const expression in your code refers to the same instance. When the parent rebuilds and passes the identical const widget, Flutter can short-circuit: if identical(oldWidget, newWidget) is true, it skips the rebuild of that subtree entirely. This is not a micro-optimization; for large trees it can be the difference between a smooth scroll and a janky one. Marking a widget const tells the compiler 'this never changes', and Flutter exploits that.

Value equality matters too. If you build a custom widget that holds a data model, and that model has proper == and hashCode, Flutter (and any didUpdateWidget logic you write) can detect when the data is genuinely unchanged and skip work. If your model lacks equality, every rebuild creates a 'different' object even when the data is the same, defeating these optimizations. This is why data classes in Dart often override == and hashCode, or use packages that generate them.

The mental model to hold: widgets are like blueprints, elements are the buildings, and render objects are the plumbing inside. Blueprints are cheap to redraw; buildings are expensive to construct. Every time you write build(), you are handing Flutter a new blueprint. The framework's job is to figure out the minimum set of changes needed to make the existing buildings match the new blueprint. Understanding this turns 'why is my app slow' from a mystery into a checklist.

## 中文

Flutter 裡面一個微妙但好有力嘅概念，就係 widget 係不可變嘅設定物件，唔係活生生嘅 UI 元素。當你寫 Text('hello')，你唔係喺度建立一個文字檢視 —— 你係喺度建立一個細細嘅、凍結咗嘅描述，講『呢度應該有個文字，帶住呢啲屬性』。真正活生生嘅嘢係 Element，佢將 widget 當做自己當前嘅設定，並且喺多次 rebuild 之間被重用。呢個區別解釋咗好多本來好似好神秘嘅行為，尤其係點解有啲 rebuild 好便宜，有啲就好貴。

因為 widget 係不可變，Flutter 可以好便宜咁比較新舊 widget 例項，去決定一個子樹使唔使重建。框架會呼叫 canUpdate(oldWidget, newWidget)，檢查 runtimeType 同 key。如果兩樣都夾，element 就會被重用，淨係更新佢個 widget 參考。呢個就係點解每次 build 都傳一個新嘅 Text('hello') 冇問題 —— element 唔會被丟棄，只係換咗個新設定。但如果你改咗 runtimeType（例如由 Text 變 RichText）或者改咗 Key，element 就會被銷毀再從頭重建，佢嘅 state 亦會失去。

呢度就係 const constructor 發揮作用嘅地方。一個 const Text('hello') 會喺編譯期被 canonicalize —— 你程式碼裡面每一處完全相同嘅 const 表示式，都會指向同一個例項。當父層 rebuild 並傳入同一個 const widget，Flutter 可以短路：如果 identical(oldWidget, newWidget) 係 true，佢就會完全跳過嗰個子樹嘅 rebuild。呢個唔係微最佳化；對於大樹嚟講，佢可以係順滑滾動同卡頓滾動之間嘅分別。將一個 widget 標記為 const，就等於話俾編譯器聽『呢個永遠唔會變』，而 Flutter 會利用呢點。

Value equality 都好重要。如果你建立一個自訂 widget，入面裝住一個資料模型，而嗰個模型有正確嘅 == 同 hashCode，Flutter（同埋你自己寫嘅 didUpdateWidget 邏輯）就可以偵測到資料真係冇變，從而跳過工作。如果你嘅模型冇 equality，每次 rebuild 都會產生一個『唔同』嘅物件，就算資料一樣，都會令呢啲最佳化失效。呢個就係點解 Dart 嘅 data class 經常會 override == 同 hashCode，或者用會自動生成佢哋嘅套件。

要記住嘅心智模型：widget 好似藍圖，element 係建築物，render object 係建築物入面嘅水電管道。藍圖重畫好便宜；建築物重建就好貴。每次你寫 build()，你係喺度交一張新藍圖俾 Flutter。框架嘅工作，就係搵出令現有建築物符合新藍圖所需嘅最小改動。明白呢點，就可以將『點解我個 app 咁慢』由一個謎變成一份檢查清單。

## Key Takeaway

Widgets are immutable blueprints compared cheaply by type and key; const constructors and proper value equality let Flutter skip rebuilding subtrees that haven't actually changed.

## Related Concepts
- The Element Tree: The Hidden Middle Layer Between Widgets and RenderObjects
- Widget Keys, Element Identity, and the Rebuild Trap

## Diagram
```mermaid
flowchart TD
    A[Parent Rebuilds] --> B[New Widget Instance]
    B --> C{identical old new}
    C -->|yes| D[Skip Subtree Rebuild]
    C -->|no| E{canUpdate type and key}
    E -->|no| F[Destroy Element and State]
    E -->|yes| G[Reuse Element]
    G --> H[Update Widget Reference]
    F --> I[Build Fresh Subtree]
```
