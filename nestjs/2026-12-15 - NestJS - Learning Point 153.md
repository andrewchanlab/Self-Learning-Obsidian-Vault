---
title: "2026-12-15 - NestJS - Learning Point 153"
tags:
  - learning
  - nestjs
created: 2026-12-15
---

# Decorators as Compile-Time Sugar and Runtime Metadata: What Actually Survives to the Server

## English

It is easy to think of a NestJS decorator like `@Injectable()` or `@Get()` as a function that runs when the class is defined. In TypeScript, decorators do run at class-definition time — but only after being compiled. The compiler turns `@Injectable() class UserService {}` into a call to `__decorate([Injectable()], UserService)` in the emitted JavaScript. The decorator function itself is ordinary code that executes when the module file is first loaded, and its job is to attach metadata to the class or method.

That metadata lives in a global registry that `reflect-metadata` provides. When the TypeScript compiler emits `design:paramtypes` — the list of constructor parameter types — it does so only if `emitDecoratorMetadata` is enabled in `tsconfig.json`, and only for types that TypeScript can determine statically. This is why interfaces and type aliases cannot be injected: they are erased at compile time, so there is no runtime value to record. A class is a runtime value, so it can be recorded; an interface is not.

The practical consequence is that dependency injection is not magic — it is a lookup. The container reads the `design:paramtypes` metadata off the class, gets an array of constructor references, and for each one asks: is there a provider in my graph whose token matches this class? That is the entire mechanism. When you use `@Inject('MY_TOKEN')` with a string token, you are overriding the default behaviour, because the metadata array holds the class reference but you want to match a string instead.

This also explains a subtle failure mode. If you import a type from a package that is not marked as a value import — for example, if TypeScript elides the import because it thinks the symbol is only used as a type — the runtime slot holds `Object` (TypeScript emits `Object` for a type-only import), and the container reports an unresolved dependency with a question mark — NestJS treats `Object` and `undefined` identically as "no usable type here". The fix is usually to ensure the class is actually referenced as a value somewhere, or to use an explicit `@Inject()` token.

Understanding this layer changes how you debug. When a provider «cannot be resolved» even though the class clearly exists, the question is not whether the class exists in your source, but whether a runtime reference to it survived compilation and made it into the metadata array. Decorators are the bridge between the two languages of a NestJS app: TypeScript's type system at build time, and plain JavaScript objects with metadata at runtime. Most mysterious container errors live exactly at that bridge.

## 中文

人們很容易把 NestJS 的裝飾器（例如 `@Injectable()` 或 `@Get()`）想成「在類別定義時執行的函式」。在 TypeScript 中，裝飾器確實會在類別定義時執行——但前提是它已經被編譯過。編譯器會把 `@Injectable() class UserService {}` 變成輸出的 JavaScript 中對 `__decorate([Injectable()], UserService)` 的呼叫。裝飾器函式本身只是普通程式碼，在模組檔案首次載入時執行，它的工作是把 metadata 附加到類別或方法上。

那些 metadata 存放在 `reflect-metadata` 提供的全域登錄檔中。當 TypeScript 編譯器輸出 `design:paramtypes`（建構子引數型別的清單）時，只有在 `tsconfig.json` 啟用了 `emitDecoratorMetadata` 才會輸出，而且只針對 TypeScript 能靜態判定的型別。這就是為什麼 interface 與型別別名不能被注入：它們在編譯期就被抹除，執行期沒有可記錄的值。類別是執行期的值，所以可以被記錄；interface 不是。

實務上的後果是：依賴注入不是魔法，而是一次查表。容器從類別上讀取 `design:paramtypes` metadata，得到一個建構子參考的陣列，然後對每一個參考問：我的圖譜中有沒有哪個 provider 的 token 符合這個類別？整個機制就是這樣。當你使用 `@Inject('MY_TOKEN')` 搭配字串 token 時，你是在覆寫預設行為，因為 metadata 陣列裡放的是類別參考，而你想要比對的是字串。

這也解釋了一個微妙的失敗模式。如果你從某個套件 import 一個型別，而它沒有被標記為值 import——例如 TypeScript 認為該符號只被當作型別使用，於是省略了這個 import——執行期那個槽位就會是 `Object`（TypeScript 對只作型別用的 import 會輸出 `Object`），容器便回報一個帶問號的無法解析依賴——NestJS 把 `Object` 與 `undefined` 同樣視為「這裡沒有可用的型別」。解法通常是確保該類別在某處真的被當作值參考，或改用明確的 `@Inject()` token。

理解這一層會改變你除錯的方式。當某個 provider「明明類別存在卻無法解析」時，問題不是類別是否存在於你的原始碼中，而是它的執行期參考是否存活過編譯並進入了 metadata 陣列。裝飾器是 NestJS 應用程式兩種語言的橋樑：建置期的 TypeScript 型別系統，以及執行期帶有 metadata 的純 JavaScript 物件。大多數神秘的容器錯誤，正好就住在這座橋上。

## Key Takeaway

NestJS decorators are ordinary functions that attach runtime metadata, and dependency injection is a lookup against that metadata — so any type that is erased at compile time cannot be injected.

## Related Concepts
- emitDecoratorMetadata
- reflect-metadata registry

## Diagram
```mermaid
flowchart TD
A[TypeScript Source] --> B[Compiler Emits Decorator Calls]
B --> C[Decorator Runs At Module Load]
C --> D[Metadata Registry]
B --> E[Emit Paramtypes If Enabled]
E --> D
D --> F[Container Reads Paramtypes]
F --> G[Match Provider Token]
G --> H[Inject Instance]
```
