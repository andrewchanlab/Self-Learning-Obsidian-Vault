---
title: "2026-11-26 - Flutter - Learning Point 91"
tags:
  - learning
  - flutter
created: 2026-11-26
---

# Reading and Writing the Clipboard, Sharing, and the Platform Services You Rarely Think About

## English

Flutter ships a small set of 'services' that sit between your widgets and the operating system: the clipboard, haptic feedback, URL launching, and system sounds. They are easy to overlook because they are one-liners, but they are instructive because they show how Flutter handles things that are inherently platform-owned. The clipboard is a good example. Clipboard.setData(ClipboardData(text: '...')) and Clipboard.getData('text/plain') are async because they cross a platform channel — the actual clipboard is owned by the OS, not by Dart. On desktop and mobile the clipboard is a shared, system-wide resource, so reading it can return data from another app, and writing it can be observed by other apps on some platforms.

Because these calls are asynchronous and platform-mediated, they have failure modes a synchronous API would not. Clipboard.getData can return null when the clipboard is empty or when the format is not text. On web, the browser's clipboard API requires a user gesture and permission, so a programmatic read triggered by a timer may silently fail. HapticFeedback.lightImpact() is another example: it is a no-op on platforms without haptics, so you should never rely on it for logic, only for polish. Treating these services as best-effort, rather than guaranteed, keeps your UI robust.

The same pattern explains why sharing and URL launching are not built into the framework. Opening a URL is a plugin (url_launcher) because it needs platform-specific intent handling, and sharing is a plugin because each OS has a different share sheet. The framework deliberately keeps a thin core and pushes platform-specific behaviour into packages. That is why you can write Clipboard.setData without an import from dart:io — it lives in package:flutter/services.dart, which is the Flutter-side wrapper around these channels.

There is a nice design lesson here about where to put platform code. If a capability exists on every platform with roughly the same semantics, Flutter can expose it as a first-class service (clipboard, haptics, system chrome). If it differs meaningfully between platforms, it belongs in a plugin where each platform can implement it natively. This is the same federation principle that governs the plugin ecosystem, applied at the smallest scale: the framework only promises what it can actually deliver everywhere.

Practically, a few habits pay off. Always await clipboard calls and handle null; never assume haptics work; and wrap share/launch calls in try/catch because a missing app or a denied permission throws a PlatformException. When testing, remember that these services are channels, so widget tests need a mock handler (for example, via TestDefaultBinaryMessengerBinding) if you want to assert on them. Treating platform services as I/O — async, fallible, and mockable — is the right mental model.

## 中文

Flutter 內建一小組「服務」，位於你的 widget 和作業系統之間：剪貼簿、觸覺回饋、開啟 URL，以及系統音效。它們很容易被忽略，因為都只是一行呼叫，但很有教育意義，因為它們展示了 Flutter 如何處理本質上屬於平臺的東西。剪貼簿就是好例子。Clipboard.setData(ClipboardData(text: '...')) 和 Clipboard.getData('text/plain') 都是非同步的，因為它們要跨越 platform channel —— 真正的剪貼簿由 OS 擁有，不是 Dart。在桌面和手機上，剪貼簿是系統層級共享的資源，所以讀取可能拿到另一個 app 的資料，而在某些平臺上寫入也可能被其他 app 觀察到。

因為這些呼叫是非同步且經平臺中介，它們有同步 API 沒有的失敗模式。剪貼簿為空或格式不是文字時，Clipboard.getData 可能回傳 null。在 web 上，瀏覽器的剪貼簿 API 需要使用者手勢和許可權，所以由計時器觸發的程式化讀取可能靜靜失敗。HapticFeedback.lightImpact() 是另一個例子：在沒有觸覺回饋的平臺上它是 no-op，所以永遠不應該依賴它做邏輯，只用於潤飾。把這些服務當成盡力而為、而非保證成功，可以令 UI 更穩健。

同樣的模式解釋了為何分享和開啟 URL 不內建在框架裡。開啟 URL 是一個 plugin（url_launcher），因為它需要平臺特定的 intent 處理；分享也是 plugin，因為每個 OS 的分享面板都不同。框架刻意保持精簡核心，把平臺特定行為推到套件裡。這就是為何你可以寫 Clipboard.setData 而不用從 dart:io 匯入 —— 它住在 package:flutter/services.dart，是這些 channel 在 Flutter 端的包裝。

這裡有個關於「平臺程式碼該放哪裡」的好設計課。如果某個能力在每個平臺上語意大致相同，Flutter 可以把它當成一級服務公開（剪貼簿、觸覺、系統 UI）。如果各平臺差異明顯，它就屬於 plugin，讓每個平臺原生實作。這跟管治 plugin 生態的聯邦原則一樣，只是縮到最小規模：框架只承諾它真的能在所有地方交付的東西。

實務上有幾個習慣值得養成。永遠 await 剪貼簿呼叫並處理 null；永遠不要假設觸覺回饋有效；把分享和開啟呼叫包在 try/catch 裡，因為缺少 app 或許可權被拒會丟擲 PlatformException。測試時要記住這些服務都是 channel，所以 widget test 需要 mock handler（例如透過 TestDefaultBinaryMessengerBinding）才能對它們做斷言。把平臺服務當成 I/O —— 非同步、會失敗、可 mock —— 就是正確的心智模型。

## Key Takeaway

Clipboard, haptics, and URL launching are thin async wrappers over platform channels, so treat them as fallible I/O rather than guaranteed framework calls.

## Related Concepts
- Platform channel failure modes
- Mocking platform services in widget tests

## Diagram
```mermaid
flowchart TD
    Widget[Widget Code] --> Services[Flutter Services]
    Services --> Channel[Platform Channel]
    Channel --> OS[Operating System]
    OS --> Clipboard[Clipboard]
    OS --> Haptics[Haptics]
    OS --> Sounds[System Sounds]
    Services --> Plugins[Plugins]
    Plugins --> Launch[URL Launch or Share]
```
