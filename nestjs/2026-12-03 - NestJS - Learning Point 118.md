---
title: "2026-12-03 - NestJS - Learning Point 118"
tags:
  - learning
  - nestjs
created: 2026-12-03
---

# The NestJS Testing Pyramid in Practice: What to Mock, What to Boot, and What to Leave Alone

## English

Testing a NestJS application is easy to get wrong in a specific way: people either mock everything and end up testing their mocks, or boot the whole application for every test and end up with a slow, flaky suite. The framework gives you three distinct testing tools, and each one corresponds to a layer of the pyramid. At the bottom is `Test.createTestingModule()`, which builds a miniature container containing only the providers you explicitly list. In the middle is the same tool with the real module imported, which tests integration between providers without the HTTP layer. At the top is `supertest` against a booted `INestApplication`, which exercises routing, pipes, guards and serialisation together. Knowing which layer a given behaviour belongs to is what keeps the suite fast and meaningful.

`Test.createTestingModule()` is powerful precisely because it is a container, not a mock factory. You declare providers, override some with `overrideProvider(...).useValue(...)`, and let the container wire the rest. This means you can test a service with its real collaborators and only stub the boundary — typically the database repository or an external HTTP client. The common mistake is to override too much: if you stub every dependency, the test no longer verifies that the service works with the real ones, only that it works with your stubs. A good rule of thumb is to stub only things that touch the outside world (network, disk, clock) and let pure logic run for real.

Integration tests, where you import the real feature module into the testing module, are the sweet spot for most business logic. They catch the class of bugs that unit tests miss: a provider that is not exported, a circular dependency that only manifests when both modules load, a `forwardRef()` that was needed but omitted. These tests are slower than pure unit tests but dramatically faster than booting HTTP, and they exercise the module graph — which, as every NestJS developer eventually learns, is where a surprising number of bugs live.

End-to-end tests with `supertest` are for the contract, not the implementation. They should assert on status codes, response shapes, headers and error bodies — the things a client can actually observe. They are the right place to verify that `ValidationPipe` rejects a bad DTO with a 400, that a guard returns 403, that an interceptor adds the right header. They are the wrong place to verify internal branching logic, because those tests are slow to write, slow to run, and brittle when refactoring. Reserve them for the handful of flows that matter most: authentication, the main write path, and any endpoint with non-obvious serialisation.

A final discipline: keep the testing module definitions close to the code they test, and treat them as first-class artefacts. A test that is hard to set up is usually a signal that the production code has too many dependencies or too much hidden coupling — the test is telling you something about the design. When a test setup needs five overrides to run, that is not a testing problem; it is an architecture problem wearing a testing costume. Listening to that signal is one of the quiet benefits of a well-structured NestJS codebase.

## 中文

測試 NestJS 應用很容易以一種特定的方式出錯：人們要不是把所有東西都 mock 掉，最後變成在測自己的 mock；就是把整個應用啟動來跑每一個測試，最後得到一套又慢又容易不穩的測試。框架給你三種截然不同的測試工具，各自對應測試金字塔的一層。最底層是 `Test.createTestingModule()`，它建立一個迷你容器，只包含你明確列出的 provider。中間層是匯入真實模組的同一套工具，用來測 provider 之間的整合，但不經過 HTTP 層。最上層是對已啟動的 `INestApplication` 跑 `supertest`，把路由、pipe、guard 和序列化一起測。知道某個行為屬於哪一層，正是讓測試套件既快又有意義的關鍵。

`Test.createTestingModule()` 之所以強大，正因為它是一個容器，而不是 mock 工廠。你宣告 provider，用 `overrideProvider(...).useValue(...)` 覆寫其中一些，其餘交給容器接線。這表示你可以用真實的協作者來測一個 service，只把邊界——通常是資料庫 repository 或外部 HTTP 客戶端——換成 stub。常見的錯誤是覆寫太多：如果你把每個依賴都 stub 掉，這個測試就不再驗證 service 與真實依賴能否合作，只驗證它與你的 stub 能否合作。一個好用的經驗法則是：只 stub 會碰觸外部世界的東西（網路、磁碟、時鐘），讓純邏輯真的跑起來。

整合測試——把真實的功能模組匯入 testing module——是多數商業邏輯的最佳落點。它們能抓到單元測試漏掉的那一類 bug：某個 provider 忘了匯出、某個循環依賴只有在兩個模組都載入時才顯現、某個該用卻沒用的 `forwardRef()`。這些測試比純單元測試慢，但比啟動 HTTP 快得多，而且它們會走過模組圖——而每個 NestJS 開發者終究會學到，為數不少的 bug 就住在模組圖裡。

用 `supertest` 跑的端對端測試，是為了測契約，不是測實作。它們應該斷言狀態碼、回應形狀、標頭和錯誤內容——也就是客戶端真正能觀察到的東西。它們是驗證 `ValidationPipe` 會用 400 拒絕壞掉的 DTO、guard 回傳 403、interceptor 加上正確標頭的正確地方。它們不是驗證內部分支邏輯的地方，因為那類測試寫起來慢、跑起來慢、重構時又脆弱。把它們留給最重要的幾條流程：認證、主要的寫入路徑，以及任何序列化行為不直覺的端點。

最後一個紀律：把 testing module 的定義放在它所測程式碼的附近，並把它們當作一等公民。一個難以設置的測試，通常是在暗示正式程式碼的依賴太多、或藏了太多耦合——測試正在告訴你設計上的問題。當一個測試設置需要五個 override 才能跑，那不是測試的問題，而是架構問題穿著測試的外衣。聽懂這個訊號，是結構良好的 NestJS 程式庫帶來的安靜好處之一。

## Key Takeaway

Use the testing module as a container rather than a mock factory, stub only the boundary with the outside world, and reserve end-to-end tests for the contracts clients actually observe.

## Related Concepts
- Testing NestJS Applications
- Testing Strategy: Mocking the Container

## Diagram
```mermaid
flowchart TD
    A[Test createTestingModule] --> B[Unit Layer]
    A --> C[Integration Layer]
    D[supertest with INestApplication] --> E[End to End Layer]
    B --> F[Stub external boundaries only]
    C --> G[Import real feature module]
    G --> H[Catch wiring bugs]
    F --> I[Fast meaningful suite]
    H --> I
    E --> I
```
