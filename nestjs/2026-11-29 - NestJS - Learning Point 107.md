---
title: "2026-11-29 - NestJS - Learning Point 107"
tags:
  - learning
  - nestjs
created: 2026-11-29
---

# NestJS Under the Hood: The Runtime Metadata Store and How Decorators Survive Compilation

## English

When you write `@Injectable()` or `@Controller('cats')`, TypeScript compiles those decorators into plain function calls that execute at class-definition time. The critical question is: where does the information go? NestJS relies on `reflect-metadata`, a polyfill that adds a global `Reflect` object with methods like `Reflect.defineMetadata(key, value, target)` and `Reflect.getMetadata(key, target)`. This global metadata store is a WeakMap keyed by the class or method, so metadata does not leak or prevent garbage collection. When the framework boots, it uses a `MetadataScanner` to walk every method on a class and a `Reflector` to read specific keys — for example, reading the `path` and `method` keys that `@Get(':id')` wrote onto a controller method. Without `emitDecoratorMetadata` and `experimentalDecorators` in your `tsconfig.json`, none of this exists and NestJS cannot resolve constructor parameter types for dependency injection.

The subtlety is that decorators are evaluated bottom-up relative to the class, but top-down relative to stacked decorators on the same target. If you write `@UseGuards(AuthGuard)` above `@Get()`, the `@Get()` decorator runs first (it is closest to the method), then `@UseGuards` runs. Both write to the same metadata store under different keys, so order rarely matters for correctness — but it does matter if two decorators write the same key, because the last writer wins. This is why custom decorators that compose (like a `@Auth(...roles)` decorator that internally calls `applyDecorators(SetMetadata('roles', roles), UseGuards(RolesGuard))`) are so common: `applyDecorators` from `@nestjs/common` lets you bundle multiple decorator calls into one, and NestJS applies them in the order you list them.

The `design:paramtypes` metadata is the other half of the magic. When `emitDecoratorMetadata` is on, TypeScript emits `Reflect.metadata('design:paramtypes', [CatsService])` on the constructor. NestJS reads this array during boot to know what to inject. This is why interfaces do not work as injection tokens — an interface is erased at compile time, so `design:paramtypes` shows `Object`, not your interface. You must use a class or a string/symbol token with `@Inject('TOKEN')`. This is also why circular imports in TypeScript can silently break DI: if the imported class is `undefined` at the moment the decorator runs, the metadata array contains `undefined`, and NestJS throws a cryptic "Nest can't resolve dependencies" error at boot rather than at compile time.

A practical consequence: you can inspect metadata yourself. `Reflect.getMetadata('path', CatsController)` returns the controller's path prefix. This is exactly what testing utilities and tools like `@nestjs/swagger` do — Swagger's `ApiProperty` decorator writes metadata, and the `SwaggerModule` reads it at boot to generate the OpenAPI document. Understanding this layer turns NestJS from a black box into a predictable system: decorators are just functions writing to a global key-value store, and the framework is just a reader of that store.

One more gotcha worth internalising: metadata is attached to the class object, not to instances. If you subclass a controller, the subclass does not automatically inherit metadata unless you explicitly copy it. This is why NestJS provides `inheritMetadata` behaviour in some places but not others, and why mixing inheritance with decorators can produce surprising results. When in doubt, prefer composition over inheritance for controllers and providers.

## 中文

當你寫 `@Injectable()` 或 `@Controller('cats')` 時，TypeScript 會把這些裝飾器編譯成純粹的函數呼叫，在類別定義時執行。關鍵問題是：這些資訊去了哪裡？NestJS 依賴 `reflect-metadata`，一個 polyfill，它在全域 `Reflect` 物件上加入 `Reflect.defineMetadata(key, value, target)` 和 `Reflect.getMetadata(key, target)` 等方法。這個全域 metadata 儲存區是一個以類別或方法為 key 的 WeakMap，所以 metadata 不會洩漏，也不會阻止垃圾回收。框架啟動時，會用 `MetadataScanner` 走訪類別上的每個方法，並用 `Reflector` 讀取特定 key — 例如讀取 `@Get(':id')` 寫在控制器方法上的 `path` 和 `method` key。如果 `tsconfig.json` 沒有開啟 `emitDecoratorMetadata` 和 `experimentalDecorators`，這一切都不存在，NestJS 也無法為依賴注入解析建構子的參數型別。

微妙之處在於：裝飾器相對於類別是「由下而上」求值，但對同一目標上堆疊的裝飾器則是「由上而下」。如果你把 `@UseGuards(AuthGuard)` 寫在 `@Get()` 上方，`@Get()` 會先執行（它最靠近方法），然後才輪到 `@UseGuards`。兩者都寫入同一個 metadata 儲存區的不同 key，所以順序對正確性通常無關緊要 — 但如果兩個裝飾器寫同一個 key，就有關係了，因為後寫的會覆蓋先寫的。這就是為什麼「組合式自訂裝飾器」如此常見：像 `@Auth(...roles)` 這種內部呼叫 `applyDecorators(SetMetadata('roles', roles), UseGuards(RolesGuard))` 的裝飾器。`@nestjs/common` 的 `applyDecorators` 讓你把多個裝飾器呼叫打包成一個，NestJS 會依你列出的順序套用。

`design:paramtypes` metadata 是另一半魔法。開啟 `emitDecoratorMetadata` 時，TypeScript 會在建構子上發出 `Reflect.metadata('design:paramtypes', [CatsService])`。NestJS 在啟動時讀取這個陣列，就知道要注入什麼。這就是為什麼介面不能當作注入 token — 介面在編譯時被抹除，所以 `design:paramtypes` 顯示的是 `Object`，不是你的介面。你必須用類別，或用 `@Inject('TOKEN')` 搭配字串／symbol token。這也是為什麼 TypeScript 的循環匯入會悄悄破壞 DI：如果被匯入的類別在裝飾器執行那一刻還是 `undefined`，metadata 陣列裡就是 `undefined`，NestJS 會在啟動時拋出令人費解的「Nest can't resolve dependencies」錯誤，而不是在編譯時。

一個實用的推論：你可以自己檢查 metadata。`Reflect.getMetadata('path', CatsController)` 會回傳控制器的路徑前綴。這正是測試工具和 `@nestjs/swagger` 這類工具在做的事 — Swagger 的 `ApiProperty` 裝飾器寫入 metadata，而 `SwaggerModule` 在啟動時讀取它來產生 OpenAPI 文件。理解這一層，NestJS 就從黑箱變成可預測的系統：裝飾器只是寫入全域 key-value 儲存區的函數，框架只是那個儲存區的讀取者。

還有一個值得內化的陷阱：metadata 掛在類別物件上，不是實例上。如果你繼承一個控制器，子類別不會自動繼承 metadata，除非你明確複製。這就是為什麼 NestJS 在某些地方提供 `inheritMetadata` 行為、某些地方沒有，也是為什麼把繼承和裝飾器混在一起會產生意外結果。有疑問時，控制器和 provider 寧可組合，不要繼承。

## Key Takeaway

NestJS is fundamentally a reader of a global WeakMap written by decorators at class-definition time — understand that store and the framework stops being magic.

## Related Concepts
- reflect-metadata
- emitDecoratorMetadata

## Diagram
```mermaid
flowchart TD
    A[Source Decorators] --> B[TypeScript Compile]
    B --> C[Reflect Metadata Store]
    C --> D[Metadata Scanner]
    C --> E[Reflector]
    D --> F[Method Keys]
    E --> G[Path and Method]
    E --> H[Paramtypes for DI]
    F --> I[Nest Boot]
```
