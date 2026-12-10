---
title: "2026-12-10 - Flutter - Learning Point 134"
tags:
  - learning
  - flutter
created: 2026-12-10
---

# Upgrading Flutter Safely: Channels, Breaking Changes, and the Migration Discipline

## English

Flutter ships frequently, and the gap between "my app works" and "my app works on the latest SDK" is where most upgrade pain lives. The first concept to internalise is the release channel. The stable channel gets periodic, tested releases; beta gets the next stable candidate earlier; master is the bleeding edge and is not recommended for production. Most teams should stay on stable, but pinning the exact SDK version in CI (for example, with a version file or a CI action that installs a specific Flutter version) is what makes builds reproducible. Upgrading should be a deliberate, reviewed change, not something that happens because a developer ran `flutter upgrade` on a whim.

When you do upgrade, the Dart analyzer is your first ally. `flutter analyze` surfaces deprecations and API removals, and `dart fix --apply` can mechanically rewrite many of them. Deprecation in Flutter usually follows a pattern: an API is marked `@Deprecated` with a message pointing at the replacement, it stays for a deprecation window (often a year or more), then it is removed in a later release. Reading the deprecation message rather than suppressing the warning is almost always the right move, because the removed API will eventually break the build.

Breaking changes are documented in the Flutter release notes and, for larger changes, in migration guides. Some categories recur: changes to how `ThemeData` is constructed (for example, the shift toward Material 3 defaults and `ColorScheme`-based theming), changes to widget parameters that were renamed for consistency, and changes in the default behaviour of widgets when a new platform convention is adopted. When you hit one, the pattern is usually: read the migration guide, apply the mechanical change, run the tests, and check golden tests for visual diffs.

Dependency upgrades are a separate axis. `flutter pub outdated` lists packages with newer versions available, marking which are held back by your constraints and which are held back by other packages' constraints. Upgrading one package can force a cascade of upgrades because of shared transitive dependencies, and `pub` will refuse to resolve if constraints conflict. Doing dependency upgrades in small batches, with tests run between each, keeps the blast radius small. A `pubspec.lock` committed to version control means your teammates and CI get the same resolved versions you tested with.

Finally, treat upgrades as a recurring maintenance task rather than a crisis. Teams that upgrade every few months pay a small, predictable cost; teams that wait a year pay a large, unpredictable one, often discovering that several breaking changes interact. A useful habit is to keep a branch that tracks the latest stable SDK and run CI against it, so you learn about breakage early, on your schedule, rather than the day a security fix forces you to upgrade.

## 中文

Flutter 發布得很頻繁，「我的 app 能跑」與「我的 app 在最新 SDK 上能跑」之間的落差，就是大多數升級痛苦的所在。第一個要內化的概念是發布 channel。stable channel 拿到的是經過測試的定期版本；beta 較早拿到下一個 stable 候選版；master 是最前沿，不建議用於正式環境。多數團隊應該留在 stable，但在 CI 中釘住確切的 SDK 版本（例如用版本檔，或用會安裝特定 Flutter 版本的 CI action），才能讓建置可重現。升級應該是一個刻意、經過審查的變更，而不是某位開發者一時興起跑了 `flutter upgrade` 就發生的事。

當你真的要升級時，Dart analyzer 是你的第一個盟友。`flutter analyze` 會浮出棄用與 API 移除，而 `dart fix --apply` 可以機械式地改寫其中許多專案。Flutter 的棄用通常遵循一個模式：某個 API 被標上 `@Deprecated` 並附上指向替代方案的訊息，它會在棄用視窗內保留（往往一年以上），然後在之後的版本中被移除。讀棄用訊息、而不是把警告壓掉，幾乎總是對的，因為被移除的 API 終究會讓建置失敗。

破壞性變更會記錄在 Flutter release notes，較大的變更則有遷移指南。有幾類會反覆出現：`ThemeData` 建構方式的改變（例如朝向 Material 3 預設值與以 `ColorScheme` 為基礎的主題），為了命名一致性而重新命名的 widget 引數，以及採用新平臺慣例時 widget 預設行為的改變。當你撞上一個時，套路通常是：讀遷移指南、套用機械式修改、跑測試，並檢查 golden test 的視覺差異。

依賴升級是另一條軸線。`flutter pub outdated` 會列出有更新版本的套件，並標示哪些是被你的約束卡住、哪些是被其他套件的約束卡住。升級一個套件可能因為共用的遞移依賴而強迫一連串升級，而 `pub` 在約束衝突時會拒絕解析。把依賴升級分成小批次、每批之間跑測試，可以把爆炸半徑壓小。把 `pubspec.lock` 提交進版本控制，意味著你的隊友與 CI 拿到的是你測試過的同一組解析版本。

最後，把升級當成規律的維護工作，而不是危機。每幾個月升級一次的團隊，付出的是小而可預測的成本；等一年才升的團隊，付出的是大而不可預測的成本，而且往往會發現好幾個破壞性變更互相糾纏。一個好習慣是：保留一條追蹤最新 stable SDK 的分支並對它跑 CI，這樣你會在早期、在你自己的時程上得知破壞，而不是在某個安全修補逼你升級的那天才發現。

## Key Takeaway

Safe Flutter upgrades mean pinning SDK versions in CI, reading deprecations and migration guides instead of suppressing them, and upgrading dependencies in small tested batches.

## Related Concepts
- Dev Channel vs Stable: What Actually Changes Between Flutter Release Channels
- Dependency Hygiene: How Pubspec Constraints Shape Your App's Future

## Diagram
```mermaid
flowchart TD
    A[Pin SDK version in CI] --> B[Deliberate reviewed upgrade]
    B --> C[Run flutter analyze]
    C --> D[Read deprecation messages]
    D --> E[Run dart fix apply]
    E --> F[Read migration guides]
    F --> G[Apply mechanical changes]
    G --> H[Run tests and golden tests]
```
