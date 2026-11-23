---
title: "2026-11-22 - Flutter - Learning Point 80"
tags:
  - learning
  - flutter
created: 2026-11-22
---

# The Hot Restart Boundary: What Survives, What Resets, and Why

## English

Hot reload is famous for keeping state across code edits, but there is a line it cannot cross, and understanding that line explains a whole class of confusing bugs. Hot reload swaps the changed code into the running Dart isolate and rebuilds the widget tree, so a counter's value, a scroll position, and a form's filled-in text all survive. But when you change something the runtime cannot patch in place, you need hot restart, which tears down the Dart isolate and starts the app's `main()` again. Everything held in Dart memory is gone: variables, singletons, caches, in-flight futures, and the navigation stack.

What forces a hot restart? Changes to global or static initialisers, because those run once at isolate start and there is no live object to patch. Changes to the shape of a class, such as adding or removing a field, because existing instances in memory have the old layout and cannot be retrofitted. Changes to generic type parameters in some positions, and changes to the signature of a function that is already on the call stack. Changes to `main()` itself. Also changes inside a top-level `const` expression. The tooling will usually tell you a restart is required, but it can also silently do one, which is why state that 'mysteriously' vanishes after an edit is usually this.

The deeper lesson is that hot reload does not re-run your initialisation code. If you add a line to `initState` that loads data from disk, hot reload will not execute it for a widget that is already mounted, because that widget's `initState` already ran. You will edit the code, see no change, and conclude the code is wrong, when actually the lifecycle callback simply did not fire again. The fix is to hot restart, or to trigger a rebuild that re-runs the path you changed. This asymmetry between 'code updated' and 'lifecycle re-executed' is the single most common source of wasted debugging time.

There is a second boundary that is easy to forget: native code. Hot reload and hot restart only affect Dart. If you edit a plugin's Kotlin, Swift, or C++ source, neither will pick it up; you must do a full rebuild and reinstall, because the native binary on the device is a separate artifact. Similarly, changes to assets declared in `pubspec.yaml`, to Android manifest entries, or to iOS Info.plist require a rebuild. The Dart VM's ability to patch running code is impressive precisely because it is limited to Dart.

A practical mental model: hot reload is like editing a document that is open in a viewer, where the viewer re-reads the text but does not re-run the macros. Hot restart is closing and reopening the document, macros and all. When something does not behave as expected after an edit, ask two questions in order: did the code I changed actually get re-executed, and is this code even Dart? If either answer is no, you are on the wrong side of the boundary and a restart or rebuild is the honest fix.

## 中文

Hot reload 出名可以喺改程式碼時保留狀態，但有一條佢跨唔過嘅界線，而理解呢條界線就解釋咗一整類令人困惑嘅 bug。Hot reload 會將改動咗嘅程式碼換入執行緊嘅 Dart isolate 並重建 widget tree，所以一個計數器嘅值、一個捲動位置、一個表單已填嘅文字都會保留。但當你改嘅嘢係 runtime 無法就地修補嘅，你就需要 hot restart，佢會拆掉 Dart isolate 再重新執行 App 嘅 `main()`。所有喺 Dart 記憶體入面嘅嘢都會消失：變數、singleton、快取、進行中嘅 future，同埋導覽堆疊。

乜嘢會逼你用 hot restart？改動全域或靜態初始化器，因為佢哋喺 isolate 啟動時只會執行一次，冇一個活生生嘅物件可以修補。改動一個類別嘅形狀，例如加減一個欄位，因為記憶體入面現有嘅例項係舊佈局，無法事後改造。喺某些位置改動泛型型別引數，以及改動一個已經喺呼叫堆疊上嘅函式嘅簽名。改動 `main()` 本身。仲有改動頂層 `const` 運算式入面嘅嘢。工具通常會話你知需要 restart，但有時佢會靜靜雞自己做，所以啲狀態喺改動後「神秘地」消失，通常就係呢個原因。

更深層嘅教訓係：hot reload 唔會重新執行你嘅初始化程式碼。如果你喺 `initState` 加一行由磁碟載入資料嘅程式碼，hot reload 唔會為一個已經掛載嘅 widget 執行佢，因為嗰個 widget 嘅 `initState` 一早跑咗。你會改完程式碼、見唔到變化、然後結論係程式碼錯，但實際上只係嗰個 lifecycle callback 冇再觸發。解決方法係 hot restart，或者觸發一個會重跑你改動嗰條路徑嘅重建。「程式碼已更新」同「lifecycle 已重新執行」之間嘅呢個不對稱，係浪費除錯時間最常見嘅單一來源。

仲有第二條容易忘記嘅界線：原生程式碼。Hot reload 同 hot restart 隻影響 Dart。如果你改咗一個 plugin 嘅 Kotlin、Swift 或 C++ 原始碼，兩者都唔會接收到；你必須完整重新建置並重新安裝，因為裝置上嘅原生二進位檔係另一個獨立產物。同樣，改動 `pubspec.yaml` 宣告嘅資產、Android manifest 條目、或 iOS Info.plist，都需要重新建置。Dart VM 修補執行中程式碼嘅能力之所以令人印象深刻，正正因為佢只限於 Dart。

一個實用嘅心智模型：hot reload 好似喺一個開住嘅檢視器入面編輯檔案，檢視器會重讀文字但唔會重跑巨集。Hot restart 就係閂咗再開個檔案，巨集都重跑。當改動後行為唔似預期，依次問兩個問題：我改嘅程式碼有冇真正被重新執行？呢段程式碼係咪 Dart？如果任何一個答案係「否」，你就喺界線嘅錯誤一邊，restart 或 rebuild 先係誠實嘅解決方法。

## Key Takeaway

Hot reload only patches Dart code in place and never re-runs initialisation, so anything touching static state, class shape, native code, or assets lives on the far side of a hot restart or full rebuild.

## Related Concepts
- Dart VM service protocol
- Widget lifecycle callbacks

## Diagram
```mermaid
flowchart TD
    A[Edit Code] --> B{Can Runtime Patch}
    B -->|Yes| C[Hot Reload]
    B -->|No| D[Hot Restart]
    C --> E[Swap Code In Isolate]
    E --> F[Rebuild Widget Tree]
    F --> G[Dart Memory State Survives]
    D --> H[Isolate Torn Down Main Reruns]
    H --> I[All Dart Memory Lost]
```
