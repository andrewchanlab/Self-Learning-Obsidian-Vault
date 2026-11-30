---
title: "2026-11-25 - Flutter - Learning Point 88"
tags:
  - learning
  - flutter
created: 2026-11-25
---

# Hot Reload's Limits: Why Some Changes Need a Restart or a Rebuild

## English

Hot reload is often described as magic, but its boundaries are precise and worth understanding because they explain most of the frustrating 'why didn't my change take effect' moments. When you save a file in debug mode, the tool sends the new source to the running Dart VM, which compiles only the changed libraries and patches the running program in place. Existing objects are not recreated; their class definitions are updated underneath them. That is why state survives — your counter still shows five, your scroll position is intact — and it is also why some changes cannot be applied.

Changes to the structure of a class are the clearest limit. The Dart VM refuses to patch a change that changes the *kind* of a type — turning a regular class into an enum (or the reverse), changing the number of type arguments, or changing the number of native fields. Adding or removing instance fields, by contrast, is supported: the VM simply sees the addition or removal of unrelated fields and cannot migrate values for a *renamed* field. Changing a class's superclass or its implemented interfaces is likewise not in the VM's rejected-change list. Global variables and static fields are a different story: they are treated as state and are **not** re-initialized by hot reload, though because Dart static fields are lazily initialized, a static field that has never been read will run its *new* initializer on first access after the reload. Adding a new enum value or a new top-level function is usually fine; changing an enum's declaration shape — swapping an enum for a regular class — is not.

A subtler category is anything captured at startup. If you change code that only executes during initialisation — the body of main, the arguments to runApp, a value read once and stored in a global — hot reload will not re-run it. The app will happily keep the old value while your source says otherwise. This is the source of the classic confusion where a change to a constant appears to do nothing. Hot restart, which tears down the Dart isolate and starts fresh, does re-run everything.

The widget side has its own rule. Hot reload triggers a rebuild of the widget tree, so changes to build methods appear immediately. But if you changed the type of a widget at a position in the tree, Flutter compares the old and new widget's runtimeType and key; if either differs, it throws away the old element and creates a fresh one. That is why changing a widget's runtime type while both the old and new widgets are stateful discards the old `State`, and why adding a key to an existing widget can unexpectedly reset it. Note the direction of that rule: a StatelessWidget has no `State` of its own to lose, so swapping a StatelessWidget for a StatefulWidget is not a case of "wiping" a previous state.

Knowing all this turns a guessing game into a decision. Change a build method or a string: reload. Change a global or static initialiser, or `main`: restart, because statics are treated as state and are not re-initialized by a reload. Change native code: perform a full restart (stop and restart the app), and after changing `pubspec.yaml` run `flutter pub get` and restart. The habit of asking 'is this code that already ran, or data whose shape already exists?' answers the question almost every time.

## 中文

熱重載常被形容為魔法，但它的邊界其實很精確，值得理解，因為它能解釋大部分令人沮喪的「為什麼我的修改沒生效」時刻。在 debug 模式下儲存檔案時，工具會把新原始碼送到執行中的 Dart VM，VM 只編譯有變動的程式庫，並就地修補執行中的程式。既有的物件不會被重建，只是它們底下的類別定義被更新了。這就是為什麼狀態能保留——你的計數器仍顯示五、捲動位置原封不動——也是為什麼有些修改無法套用。

類別結構的變動是最明顯的限制。Dart VM 會拒絕修補那些改變了型別「種類」的變更——把一般類別改成 enum（或反過來）、改變型別引數的數量，或改變原生欄位的數量。反過來說，**新增或移除實例欄位是可以的**：VM 只是看到無關欄位的增減，而對於被*改名*的欄位則無法搬移其值。改變類別的父類或實作的介面同樣不在 VM 的拒絕清單裡。全域變數與 static 欄位是另一回事：它們被視為狀態，熱重載**不會**重新初始化它們；不過因為 Dart 的 static 欄位是延遲初始化的，一個從未被讀取過的 static 欄位，會在重載後的第一次存取時執行它*新的*初始化式。新增一個 enum 值或新的頂層函式通常沒問題；改變 enum 的宣告形狀——例如把 enum 換成一般類別——則不行。

更隱微的一類是「在啟動時就被捕獲」的東西。如果你改的是只在初始化階段執行的程式碼——main 的內容、runApp 的參數、只讀一次就存進全域的值——熱重載不會重跑它。應用會開心地保留舊值，而你的原始碼卻寫著別的。這正是「改了常數卻好像沒反應」這種經典困惑的來源。熱重啟會拆掉 Dart isolate 重新開始，所以什麼都會重跑。

Widget 這一側有自己的規則。熱重載會觸發 widget 樹重建，所以 build 方法的修改會立刻出現。但如果你改變了樹中某個位置的 widget 型別，Flutter 會比較新舊 widget 的 runtimeType 與 key；只要其中之一不同，它就會丟棄舊 element、建立全新的。這就是為什麼在舊、新 widget 都是 stateful 的情況下改變 runtime type 會丟掉原本的 `State`，也是為什麼給既有 widget 加上 key 可能意外讓它重置。注意這個規則的方向：StatelessWidget 本身沒有屬於它的 `State` 可以遺失，所以「把 StatelessWidget 就地換成 StatefulWidget」並不是「清掉既有狀態」的情況。

知道這些，猜謎就變成決策。改 build 方法或字串：重載。改全域變數或 static 初始化式、或改 `main`：重啟，因為 statics 被視為狀態，熱重載不會重新初始化它們。改原生程式碼：必須完整重啟（停止並重新啟動應用）；改了 `pubspec.yaml` 則要執行 `flutter pub get` 後再重啟。養成問「這是已經跑過的程式碼，還是形狀已經存在的資料？」的習慣，幾乎每次都能回答這個問題。

## Key Takeaway

Hot reload patches running code in place, so it works for build methods but fails for type-kind changes and for global or static state that has already been initialised — those need a restart or a full rebuild.

## Related Concepts
- hot restart vs hot reload
- Dart VM service protocol

## Diagram
```mermaid
flowchart TD
    A[Save file in debug mode] --> B[New source sent to Dart VM]
    B --> C[Only changed libraries compiled]
    C --> D[Running program patched in place]
    D --> E[Existing objects not recreated]
    E --> F[State survives]
    D --> G[Type kind change detected]
    G --> H[Patch refused so hot restart needed]
```
