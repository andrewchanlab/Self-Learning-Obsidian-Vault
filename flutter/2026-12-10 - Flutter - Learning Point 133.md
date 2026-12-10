---
title: "2026-12-10 - Flutter - Learning Point 133"
tags:
  - learning
  - flutter
created: 2026-12-10
---

# Debugging a Flutter App on a Real Device: Logs, Attach, and the VM Service

## English

Debugging on a physical device is a different discipline from debugging on a simulator or emulator. The simulator shares your machine's CPU, memory, and network stack, so it hides a whole class of bugs: thermal throttling, real GPU drivers, actual sensor behaviour, carrier network latency, and OS-level battery optimisations that kill background work. A phone is also where you discover that your app's frame rate collapses when the device heats up, or that a permission dialog looks subtly different on a real OEM skin.

Start with the basics of connectivity. `flutter devices` should list your phone once USB debugging (Android) or a trusted developer certificate (iOS) is in place. If it does not, `adb devices` on Android tells you whether the OS sees the device at all — a common failure is an authorisation prompt that was never accepted on the phone. On iOS, `flutter devices` failing usually points to a missing provisioning profile or an untrusted developer certificate in Settings. `flutter doctor -v` reports many of these problems before you have to guess.

Once connected, `flutter run -d <device-id>` builds, installs, and attaches. If the app is already running (for example, launched from the home screen), `flutter attach` connects to the running Dart VM Service without reinstalling — invaluable when you want to debug a crash-on-launch scenario or attach to an app started by another process. `flutter logs` streams device logs without a full attach, useful when you just want to watch `print` output or native log lines.

The Dart VM Service is the real engine of debugging. It exposes an HTTP/WebSocket protocol that DevTools and the `flutter` tool speak. Through it you can set breakpoints, inspect the widget tree, take heap snapshots, record CPU profiles, and evaluate expressions in the running isolate. Because the service runs inside the app's Dart isolate, it is only available in debug and profile builds — release builds strip it out for security and size. That is why you cannot attach DevTools to a production app from the store.

Finally, treat logs as a first-class tool. `debugPrint` is throttled so it does not flood the console, unlike raw `print`. On Android, `adb logcat` shows both Dart and native output; on iOS, the Xcode console or `flutter logs` is the equivalent. When a bug only reproduces on device, the fastest path is usually: reproduce, capture the log around the failure, then attach the debugger and set a breakpoint at the point the log suggests.

## 中文

在實體裝置上除錯，跟在模擬器上除錯是兩種不同的功夫。模擬器共用你機器的 CPU、記憶體與網路堆疊，因此會隱藏一整類 bug：散熱降頻、真實 GPU 驅動、實際感測器行為、電信網路延遲，以及會殺掉背景工作的作業系統省電最佳化。手機也是你發現「裝置一發熱畫面就掉幀」，或「許可權對話方塊在某家 OEM 介面下長得不太一樣」的地方。

先從連線的基本功開始。只要 USB 除錯（Android）或受信任的開發者憑證（iOS）就緒，`flutter devices` 就應該列出你的手機。若沒有，Android 上可用 `adb devices` 確認作業系統到底有沒有看到裝置——常見的失敗原因是手機上那個授權提示從來沒被按下同意。在 iOS 上，`flutter devices` 失敗通常指向缺少 provisioning profile，或 Settings 裡的開發者憑證未被信任。`flutter doctor -v` 會在你開始猜之前就先回報許多這類問題。

連上之後，`flutter run -d <device-id>` 會建置、安裝並 attach。如果 app 已經在跑（例如從主畫面啟動），`flutter attach` 會連上正在執行的 Dart VM Service 而不重新安裝——當你想除錯「一啟動就崩潰」的情境，或想 attach 到由其他程式啟動的 app 時，這非常寶貴。`flutter logs` 則串流裝置日誌而不做完整 attach，適合你只想看 `print` 輸出或原生日誌的時候。

Dart VM Service 才是除錯的真正引擎。它暴露一組 HTTP/WebSocket 協定，DevTools 與 `flutter` 工具都說這個語言。透過它，你可以設中斷點、檢視 widget 樹、拍 heap snapshot、錄 CPU profile，並在執行中的 isolate 裡求值運算式。因為這個服務跑在 app 的 Dart isolate 裡，所以只在 debug 與 profile 建置中可用——release 建置出於安全與體積考量會把它剝除。這就是為什麼你不能從商店下載正式版 app 然後 attach DevTools。

最後，把日誌當作一等公民工具。`debugPrint` 有節流機制，不會像原始 `print` 那樣灌爆主控臺。Android 上 `adb logcat` 同時顯示 Dart 與原生輸出；iOS 上則以 Xcode 主控臺或 `flutter logs` 對應。當某個 bug 只在實機重現時，最快的路徑通常是：重現、抓下失敗前後的日誌，然後 attach 除錯器，並在日誌暗示的位置設中斷點。

## Key Takeaway

Real-device debugging means separating connectivity problems from runtime problems, and using flutter attach plus the VM Service to inspect a running app that release builds deliberately cannot expose.

## Related Concepts
- The Widget Inspector and the Dart VM Service: How Flutter Lets You Poke a Running App
- DevTools, the Observatory, and Profiling a Real Flutter App

## Diagram
```mermaid
flowchart TD
    A[Physical Device] --> B[flutter devices]
    B --> C{Device Listed}
    C -->|No| D[adb devices and flutter doctor]
    C -->|Yes| E[flutter run]
    E --> F[Attached App]
    F --> G[flutter attach]
    G --> H[Dart VM Service]
    H --> I[DevTools Debug]
```
