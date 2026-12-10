---
title: "2026-12-06 - NestJS - Learning Point 127"
tags:
  - learning
  - nestjs
created: 2026-12-06
---

# Reading the Container's Failure Modes: Five Errors and What They Actually Mean

## English

NestJS fails at boot more often than at runtime, and its boot errors are unusually specific once you know how to read them. Learning the handful of common messages turns a twenty-minute panic into a thirty-second fix, because each one points at a different part of the dependency graph.

`Nest can't resolve dependencies of the X (?, Y)`. The question marks are the parameters whose tokens the container could not find. The fix is almost never in X — it is in the module that is supposed to provide the missing thing. Either the provider is not in the module's `providers` array, or it lives in another module that is not imported, or it is exported by that module but the exporting module forgot to add it to `exports`. The question-mark position tells you which parameter index failed, which is handy when a constructor has five arguments and only one is missing.

`Nest could not find Y element (this provider does not exist in the current context)`. This one usually means an injection token mismatch. If you inject with `@Inject('CONFIG')` but the module provides `{ provide: 'CONFIG', useValue: ... }` under a different string, or provides the class itself, the container has no idea they are related. Tokens are exact strings or class references; there is no fuzzy matching. The same message appears when a provider is scoped to a module that is not an ancestor of the consumer — the graph is directional, and a sibling module cannot see your provider just because you both import a third module.

`A circular dependency has been detected`. Two providers or two modules reference each other, and the container cannot decide who to construct first. `forwardRef(() => Other)` on both sides breaks the deadlock by deferring resolution, but it is a bandage, not a cure: circular dependencies usually signal that a responsibility is split across the wrong boundary. Ask whether the shared piece should be a third module both import, or whether one side should receive the other as a method argument rather than a constructor dependency.

`Cannot find module 'X' or its corresponding type declarations` at boot, despite the code compiling. This is the classic barrel-file trap: an `index.ts` that re-exports a provider also re-exports something that imports the barrel, and the runtime import graph has a cycle that TypeScript's type-only view does not. The symptom is `undefined` where a class should be — decorators receive `undefined` as their target and throw a confusing metadata error. The fix is to import the concrete file, not the barrel, at the point of the cycle.

Finally, `Nest application successfully started` followed by an immediate crash is not a container problem — it is a lifecycle problem. A `onModuleInit` hook that throws, an unhandled rejection in a background job, or a `process.exit` inside a provider will all look like a boot failure in logs but happen after the graph is built. Reading the stack trace's top frame tells you which phase you are in: if it mentions `injector` or `instance-loader`, it is the graph; if it mentions your own class name, it is your code.

## 中文

NestJS 在啟動時失敗的次數遠多於執行時，而它的啟動錯誤一旦你會讀，其實異常精確。學會這幾條常見訊息，可以把二十分鐘的恐慌變成三十秒的修正，因為每一條都指向依賴圖的不同部位。

`Nest can't resolve dependencies of the X (?, Y)`。那些問號就是容器找不到 token 的參數。修正點幾乎從來不在 X 本身——而在那個「應該提供缺失東西」的 module。要嘛該 provider 不在 module 的 `providers` 陣列裡，要嘛它住在另一個沒被 import 的 module，要嘛那個 module 有 export 它但忘了加進 `exports`。問號的位置告訴你是第幾個參數失敗，當建構子有五個參數而只缺一個時特別好用。

`Nest could not find Y element (this provider does not exist in the current context)`。這條通常意味著 injection token 對不上。如果你用 `@Inject('CONFIG')` 注入，但 module 提供的是 `{ provide: 'CONFIG', useValue: ... }` 且字串不同，或者提供的是類別本身，容器根本不知道兩者有關。Token 是精確的字串或類別參考，沒有模糊比對。同樣的訊息也會出現在 provider 被限定在某個不是消費者祖先的 module 時——這張圖是有方向的，兄弟 module 不會因為你們都 import 了第三個 module 就看得見你的 provider。

`A circular dependency has been detected`。兩個 provider 或兩個 module 互相引用，容器無法決定誰先建構。兩邊都加 `forwardRef(() => Other)` 可以靠延後解析打破僵局，但那是繃帶不是解藥：循環依賴通常代表某個職責被切在錯誤的邊界上。問問自己：共用那塊是不是該變成第三個 module 讓兩邊都 import，或者某一邊是不是該把對方當方法參數收，而不是建構子依賴。

`Cannot find module 'X' or its corresponding type declarations`，明明程式碼編譯得過，卻在啟動時炸。這是經典的 barrel file 陷阱：一個 re-export provider 的 `index.ts`，同時也 re-export 了某個會 import 這個 barrel 的東西，於是執行期的 import 圖出現循環，而 TypeScript 只看型別看不到。症狀是該是類別的地方變成 `undefined`——decorator 收到 `undefined` 當 target，然後拋出令人費解的 metadata 錯誤。解法是在循環點直接 import 具體檔案，不要走 barrel。

最後，`Nest application successfully started` 之後立刻崩潰，不是容器的問題——是生命週期的問題。`onModuleInit` hook 拋錯、背景任務裡的 unhandled rejection、或某個 provider 裡呼叫 `process.exit`，在 log 裡都長得像啟動失敗，但其實發生在圖建好之後。看 stack trace 的最頂層 frame 就知道你在哪個階段：如果提到 `injector` 或 `instance-loader`，那是圖的問題；如果提到你自己的類別名，那是你的程式碼。

## Key Takeaway

NestJS boot errors are diagnostic: the message names the phase and the missing token, so read the question marks and the top stack frame before changing any code.

## Related Concepts
- Dependency graph resolution
- forwardRef and circular dependencies

## Diagram
```mermaid
flowchart TD
    A[Boot fails] --> B[Read error message]
    B --> C[Question marks in X]
    B --> D[Could not find Y]
    B --> E[Circular dependency]
    C --> F[Missing provider or export or import]
    D --> G[Token mismatch or wrong scope]
    E --> H[forwardRef bandage]
    F --> I[Fix providing module]
    G --> I
    H --> I
```
