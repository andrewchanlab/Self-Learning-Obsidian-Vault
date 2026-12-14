---
title: "2026-12-14 - Flutter - Learning Point 144"
tags:
  - learning
  - flutter
created: 2026-12-14
---

# Writing a Flutter Plugin's Dart Side: The MethodChannel Contract and Error Handling

## English

Most discussions of platform channels stop at the native side, but the Dart half of a plugin has its own discipline. A plugin's Dart class is a thin facade over a MethodChannel, and the quality of that facade determines whether the plugin feels native to Dart developers or like a leaky wrapper around Java. The first rule is to keep the channel name and method names in a single private constant, because the string must match exactly on both sides; a typo produces a MissingPluginException at runtime, not a compile error. The second rule is to translate platform-specific exceptions into Dart-idiomatic ones: a PlatformException with code 'PERMISSION_DENIED' should become a typed Dart exception the caller can catch and handle, not a raw map the caller has to inspect.

Serialization is the next concern. MethodChannel uses the StandardMessageCodec, which supports null, bool, num, String, Uint8List, List, and Map with those types as keys and values. Anything else, such as a custom class or a DateTime, must be converted before crossing the boundary. A common pattern is to define a plain Dart model class with a fromMap factory and a toMap method, and to keep those conversions in one place so the wire format is documented. Sending a DateTime as millisecondsSinceEpoch is more portable than sending it as a string, because time zones and formatting differ across platforms.

Error handling deserves explicit design. On the native side, you respond with result.error(code, message, details); on the Dart side, that arrives as a PlatformException. If the native side throws an unhandled exception, the Dart side receives an error with the code 'error' and a stack trace that is often unhelpful. A robust plugin wraps every invocation in a try/catch, maps known codes to typed exceptions, and rethrows unknown ones with context. For long-running operations, use an EventChannel for streams rather than polling with repeated MethodChannel calls.

Finally, think about testability. A well-structured plugin separates the channel from the logic: the public class takes a MethodChannel in its constructor (or exposes a visible-for-testing setter) so that unit tests can inject a mock handler via TestDefaultBinaryMessengerBinding. This lets you test error mapping, serialization, and argument validation on the Dart side without a device. The native side then only needs integration tests for the actual platform behaviour. This separation is what distinguishes a plugin that other developers trust from one that only works in the author's demo app.

## 中文

講到平臺通道，大部分人只討論原生那邊，但外掛嘅 Dart 半邊都有自己一套紀律。外掛嘅 Dart 類別只係 MethodChannel 上面一層薄薄嘅門面，而呢層門面嘅質素，決定咗個外掛用起上嚟係咪似原生 Dart 風格，定係只係一層漏風嘅 Java 包裝。第一條規矩係：channel 名同 method 名要放喺單一私有常數度，因為兩邊嘅字串必須完全一致；打錯字唔會編譯出錯，而係執行時拋 MissingPluginException。第二條規矩係：將平臺相關嘅例外翻譯成 Dart 慣用嘅例外——原生丟擲 code 係 'PERMISSION_DENIED' 嘅 PlatformException，就應該變成一個有型別嘅 Dart 例外，等呼叫方可以 catch 同處理，而唔係丟個原始 map 出嚟叫對方自己睇。

跟住要諗序列化。MethodChannel 用 StandardMessageCodec，支援 null、bool、num、String、Uint8List、List，以及以呢啲型別做 key 同 value 嘅 Map。其他嘢，例如自訂類別或者 DateTime，過界之前一定要轉換。常見做法係定義一個普通 Dart model 類別，有 fromMap 工廠方法同 toMap 方法，並且將轉換集中喺一個地方，咁 wire format 就有文可查。DateTime 用 millisecondsSinceEpoch 傳，比用字串傳更可攜，因為時區同格式喺唔同平臺都唔同。

錯誤處理要刻意設計。原生那邊用 result.error(code, message, details) 回應；Dart 那邊就會收到 PlatformException。如果原生那邊拋咗未處理嘅例外，Dart 收到嘅 error code 會係 'error'，而個 stack trace 通常冇乜用。穩陣嘅外掛會喺每次呼叫外面包 try/catch，將已知嘅 code 對映成有型別嘅例外，未知嘅就加上上下文再拋。長時間執行嘅操作應該用 EventChannel 做 stream，而唔係用重複嘅 MethodChannel 呼叫去 poll。

最後要諗可測試性。結構良好嘅外掛會將 channel 同邏輯分開：公開類別喺 constructor 度收一個 MethodChannel（或者提供一個 visible-for-testing setter），咁單元測試就可以透過 TestDefaultBinaryMessengerBinding 注入 mock handler。咁你就可以喺 Dart 那邊測試錯誤對映、序列化同引數驗證，唔使真機。原生那邊就只需要為真正嘅平臺行為做整合測試。呢種分離，就係一個值得信任嘅外掛同一個只喺作者 demo app 度行得通嘅外掛嘅分別。

## Key Takeaway

A good plugin's Dart facade hides the channel behind typed APIs, converts wire data explicitly, maps platform errors to catchable Dart exceptions, and stays unit-testable by injecting the channel.

## Related Concepts
- StandardMessageCodec
- PlatformException

## Diagram
```mermaid
flowchart TD
    A[Dart Caller] --> B[Plugin Facade]
    B --> C[MethodChannel]
    C --> D[Native Side]
    D --> E[result error]
    E --> F[PlatformException]
    F --> G[Map Known Codes]
    G --> H[Typed Dart Exception]
```
