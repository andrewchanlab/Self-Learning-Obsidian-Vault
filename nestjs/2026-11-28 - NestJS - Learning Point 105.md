---
title: "2026-11-28 - NestJS - Learning Point 105"
tags:
  - learning
  - nestjs
created: 2026-11-28
---

# Decorators Are Just Metadata: Reading Your Own Code at Runtime

## English

In TypeScript, a decorator is a function that runs when the class is defined, not when it is instantiated. When you write `@Injectable()` above a service class, TypeScript calls that function with the class itself and attaches information to it. NestJS uses this to build a picture of your application before any request arrives. The decorator does not magically make the class injectable; it records a flag in a metadata store keyed by the class. Later, when the container scans for providers, it reads that flag and decides whether to instantiate the class. This is why you can remove `@Injectable()` from a service with no constructor dependencies and the app still works: the container falls back to treating it as a plain class. The decorator is documentation for the framework, not a language feature that changes behaviour.

The real power is that you can read this metadata yourself. The `Reflect` API, combined with `reflect-metadata` (which NestJS loads at startup), lets you attach and retrieve arbitrary key-value pairs on classes and methods. NestJS's own decorators like `@SetMetadata('roles', ['admin'])` are thin wrappers around `Reflect.defineMetadata`. A guard can then call `this.reflector.get('roles', context.getHandler())` to read the roles attached to the current route. Once you see this, custom decorators stop being mysterious: they are just functions that write to a metadata store, and guards, interceptors, and pipes are functions that read from it.

A concrete example makes this click. Suppose you want to mark certain routes as public so an authentication guard skips them. You write a `@Public()` decorator that calls `SetMetadata('isPublic', true)`. Your guard, before checking the token, asks the reflector whether the handler has `isPublic` set to true, and if so, returns true immediately. There is no magic in between: the decorator wrote a value, the guard read it. You could replace the whole mechanism with a map keyed by method name and it would work the same way, just less elegantly. The decorator syntax is sugar; the metadata store is the machinery.

This understanding also explains a common gotcha: decorators attached to a class are visible to the container, but decorators attached to a method are only visible if you ask for the right target. `context.getHandler()` returns the method, `context.getClass()` returns the controller. If you accidentally read metadata from the class when it was set on the method, you get `undefined` and your guard silently allows everything. Knowing that metadata lives on specific targets, and that the `Reflector` helper merges class-level and method-level values in a defined order, prevents a whole class of security bugs.

Finally, this is why NestJS apps are hard to minify or obfuscate without care. The framework relies on class names and metadata keys surviving the build. Tools that rename classes can break dependency injection because the container uses constructor parameter types (emitted as metadata by TypeScript) to resolve dependencies. If you ever wonder why `emitDecoratorMetadata` and `experimentalDecorators` appear in every NestJS `tsconfig.json`, this is the answer: without them, TypeScript does not emit the type information that the container reads at runtime. Decorators plus emitted metadata are the two halves of the same trick.

## 中文

喺 TypeScript 入面，裝飾器（decorator）係一個喺 class 定義嗰陣就執行嘅函式，唔係等到例項化先執行。當你喺一個 service class 上面寫 `@Injectable()`，TypeScript 會用個 class 本身去呼叫嗰個函式，並喺佢上面附加資訊。NestJS 就係用呢個方法，喺任何請求到達之前建立你個應用程式嘅圖畫。個裝飾器唔會神奇地令個 class 變得可注入；佢只係喺一個以 class 為 key 嘅 metadata store 度記錄一個旗標。之後，當容器掃描 providers，佢會讀嗰個旗標，決定要唔要例項化個 class。呢個就解釋咗點解你可以喺一個冇 constructor 依賴嘅 service 度剷走 `@Injectable()` 而個 app 仍然行到：容器會 fallback 當佢係一個普通 class。個裝飾器係俾框架睇嘅檔案，唔係一個改變行為嘅語言特性。

真正嘅威力係你可以自己讀呢啲 metadata。`Reflect` API 配合 `reflect-metadata`（NestJS 喺啟動時會載入），令你可以喺 class 同 method 上面附加同取回任意 key-value pair。NestJS 自己嘅裝飾器好似 `@SetMetadata('roles', ['admin'])` 都只係 `Reflect.defineMetadata` 嘅薄薄一層包裝。一個 guard 之後可以叫 `this.reflector.get('roles', context.getHandler())` 去讀當前路由附加嘅 roles。你一睇通呢點，自訂裝飾器就唔再神秘：佢哋只係寫入 metadata store 嘅函式，而 guards、interceptors、pipes 就係由嗰度讀嘢嘅函式。

一個具體例子會令你茅塞頓開。假設你想將某啲路由標記為 public，等認證 guard 跳過佢哋。你寫一個 `@Public()` 裝飾器，入面叫 `SetMetadata('isPublic', true)`。你個 guard 喺檢查 token 之前，問 reflector 個 handler 有冇將 `isPublic` 設做 true，有嘅話就即刻回傳 true。中間冇任何魔法：裝飾器寫咗個值，guard 讀返佢。你完全可以將成個機制換成一個以 method 名做 key 嘅 map，效果一樣，只係冇咁優雅。裝飾器語法係糖；metadata store 先係機械本身。

呢個理解亦解釋咗一個常見陷阱：附加喺 class 上面嘅裝飾器，容器睇得到；但附加喺 method 上面嘅裝飾器，你要問啱目標先睇得到。`context.getHandler()` 回傳個 method，`context.getClass()` 回傳個 controller。如果你唔小心喺 metadata 設喺 method 嗰陣去 class 度讀，你會攞到 `undefined`，而你個 guard 會靜靜雞放行所有嘢。知道 metadata 住喺特定目標上面，而 `Reflector` 幫手會以一個定義好嘅次序合併 class 層同 method 層嘅值，可以避免一整類安全漏洞。

最後，呢個就係點解 NestJS app 要小心處理先可以 minify 或者混淆。框架依賴 class 名同 metadata key 喺 build 之後仍然存在。會改 class 名嘅工具可以整爛依賴注入，因為容器用 constructor 引數型別（由 TypeScript 發射成 metadata）去解析依賴。如果你曾經奇怪點解每個 NestJS `tsconfig.json` 都有 `emitDecoratorMetadata` 同 `experimentalDecorators`，答案就係：冇咗佢哋，TypeScript 唔會發射容器喺 runtime 讀嘅型別資訊。裝飾器加發射嘅 metadata，就係同一個戲法嘅兩半。

## Key Takeaway

Decorators are ordinary functions that write to a runtime metadata store, and NestJS's guards, pipes, and interceptors are ordinary functions that read from it.

## Related Concepts
- reflect-metadata
- TypeScript emitDecoratorMetadata

## Diagram
```mermaid
flowchart TD
    A[Decorator function runs at class definition] --> B[Writes flag into metadata store keyed by class]
    B --> C[Container scans providers before any request]
    C --> D[Reads metadata flag for each class]
    D --> E{Flag present}
    E --> F[Instantiate as provider]
    E --> G[Fall back to plain class]
    B --> H[Custom decorator writes isPublic true]
    H --> I[Guard reads metadata on handler and skips auth]
```
