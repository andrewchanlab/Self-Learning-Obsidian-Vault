---
title: "2026-12-04 - Flutter - Learning Point 114"
tags:
  - learning
  - flutter
created: 2026-12-04
---

# How Flutter Talks to the Platform: Platform Channel Message Serialization

## English

When Dart code calls a native API — say, reading the battery level or opening a camera — the message crosses the platform boundary through a channel. The first thing to understand is that this is not a shared-memory or direct-function-call boundary. Dart runs in its own isolate, native code runs on the platform thread, and the two communicate by passing byte buffers through the Flutter engine's C++ layer, which then hands them to the platform's message loop (the Android main looper or the iOS main run loop). Every message is asynchronous: you send, you get a Future, and the reply arrives later on the Dart event loop. This is why method channel calls always return Futures and never block synchronously.

The encoding format is called StandardMessageCodec. It is a compact binary format that knows how to encode a small set of types: null, booleans, integers (as 32-bit or 64-bit), doubles, strings (UTF-8), byte arrays (Uint8List), and lists and maps whose values are themselves encodable. If you try to send a custom Dart object, it will throw — the codec has no idea what your class is. The workaround is to convert to a map or a list of primitives first, or to define a custom codec (like JSONMessageCodec or a hand-written binary one). This is why plugin APIs almost always hand you plain maps or typed wrapper classes that serialise to maps under the hood.

On the native side, the message arrives as a byte array and is decoded by the platform's equivalent codec. On Android, this is the StandardMessageCodec in the Java/Kotlin engine; on iOS, it is the FlutterStandardMessageCodec in Objective-C/Swift. The native handler receives a method name and arguments, does its work, and calls reply with a result or an error. Errors propagate back as PlatformException with a code, message, and optional details map. If the native side never calls reply, the Dart Future hangs forever — a classic plugin bug.

There is a subtle threading rule: the platform channel handler runs on the platform's main thread by default. If your native work is slow (disk I/O, big JSON parsing), you must move it to a background thread and reply from there, or you will jank the UI. On Android this means using a HandlerThread or a coroutine; on iOS, a DispatchQueue. The engine serialises replies back to the Dart isolate correctly regardless of which thread you reply from, as long as you only call reply once.

Finally, channel names are just strings, and there is no registry — two plugins can pick the same name and collide silently. That is why convention is to namespace them like 'com.example.app/battery'. Understanding this boundary demystifies why platform channels feel 'slow' compared to pure Dart: every call is a round trip through C++, a thread hop, and a codec encode/decode on both ends. Batch your calls when you can, and avoid chatty per-frame channel traffic.

## 中文

當 Dart 程式碼呼叫原生 API——例如讀取電量或開啟相機——訊息會經由 channel 跨越平臺邊界。首先要理解的是：這不是共享記憶體或直接函式呼叫的邊界。Dart 在自己的 isolate 裡執行，原生程式碼在平臺執行緒上執行，兩者透過 Flutter engine 的 C++ 層傳遞位元組緩衝區來通訊，再由 engine 交給平臺的訊息迴圈（Android 的 main looper 或 iOS 的 main run loop）。每個訊息都是非同步的：你送出、拿到一個 Future，回覆稍後在 Dart event loop 上送達。這就是為什麼 method channel 呼叫永遠回傳 Future，而且從不同步阻塞。

編碼格式叫做 StandardMessageCodec。它是一種緊湊的二進位格式，只認得一小組型別：null、布林、整數（32 位元或 64 位元）、倍精度浮點、字串（UTF-8）、位元組陣列（Uint8List），以及值本身可編碼的 list 和 map。如果你想送自訂的 Dart 物件，它會丟擲例外——codec 根本不知道你的類別是什麼。變通做法是先轉成 map 或基本型別的 list，或定義自訂 codec（例如 JSONMessageCodec 或手寫的二進位 codec）。這就是為什麼外掛 API 幾乎總是給你純 map，或給你一層在底層序列化成 map 的型別包裝類別。

在原生端，訊息以位元組陣列抵達，由平臺對應的 codec 解碼。Android 上是 engine 裡 Java/Kotlin 的 StandardMessageCodec；iOS 上是 Objective-C/Swift 的 FlutterStandardMessageCodec。原生處理器收到方法名稱和引數，做完事後呼叫 reply 回傳結果或錯誤。錯誤會以 PlatformException 傳回，帶著 code、message 和可選的 details map。如果原生端從不呼叫 reply，Dart 的 Future 就會永遠懸著——這是典型的外掛 bug。

有一個微妙的執行緒規則：平臺 channel 處理器預設在平臺主執行緒上執行。如果你的原生工作很慢（磁碟 I/O、大型 JSON 解析），你必須把它移到背景執行緒並從那裡 reply，否則會卡住 UI。Android 上意味著用 HandlerThread 或 coroutine；iOS 上用 DispatchQueue。無論你從哪個執行緒 reply，engine 都會正確地把回覆序列化回 Dart isolate，只要 reply 只呼叫一次就好。

最後，channel 名稱只是字串，沒有登錄檔——兩個外掛可以選到同一個名稱而無聲地衝突。這就是為什麼慣例是用名稱空間，例如 'com.example.app/battery'。理解這個邊界，就能明白為什麼平臺 channel 相較於純 Dart 感覺「慢」：每次呼叫都是穿過 C++ 的來回、一次執行緒跳躍，以及兩端的 codec 編解碼。可以批次處理時就批次，避免每一幀都做零碎的 channel 通訊。

## Key Takeaway

Platform channels are asynchronous byte-buffer round trips through the engine, encoded by StandardMessageCodec, so send primitives and batch your calls.

## Related Concepts
- StandardMessageCodec
- PlatformException

## Diagram
```mermaid
flowchart TD
    A[Dart Isolate Calls Native API] --> B[Arguments Encoded with StandardMessageCodec]
    B --> C[Byte Buffer Passes Through Flutter Engine]
    C --> D[Platform Message Loop Delivers Bytes]
    D --> E[Native Codec Decodes Method Name and Args]
    E --> F[Native Handler Executes and Replies]
    F --> G[Result or Error Encoded Back]
    G --> H[Future Completes on Dart Event Loop]
```
