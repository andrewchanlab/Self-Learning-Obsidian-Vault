---
title: "2026-12-12 - Flutter - Learning Point 138"
tags:
  - learning
  - flutter
created: 2026-12-12
---

# The pubspec.lock File and Reproducible Builds

## English

When you add a dependency to pubspec.yaml, you usually specify a version range like `http: ^1.2.0`. That caret means "any version from 1.2.0 up to but not including 2.0.0." This range is deliberate: it lets you receive bug fixes and minor features without breaking changes. But it also means two developers running `flutter pub get` on different days might resolve different versions if new releases appeared in between. That is exactly the problem pubspec.lock solves. When pub resolves your dependency graph, it writes the exact version of every package — direct and transitive — into pubspec.lock. Commit this file to version control. Then every machine, every CI job, and every teammate gets precisely the same versions, reproducing the build bit-for-bit (modulo compiler and SDK differences).

The lock file also records a content hash for each package so pub can detect tampering or a mismatched cache. If you delete the lock file, pub re-resolves the whole graph from scratch, which can silently upgrade transitive dependencies you never named. A common CI failure is a build that works locally but fails in CI because the lock file was gitignored — or the inverse, a lock file pinned to a version that no longer exists on the package server. Treat pubspec.lock as a first-class artifact: review changes to it in code review, because a bump in a transitive package is a real change to your runtime behavior.

There is one important exception. For published packages (libraries meant to be depended on by others), the convention is to NOT commit pubspec.lock. A library should declare ranges and let the consumer's app resolve them, so the library does not force a stale transitive dependency onto downstream projects. Apps commit the lock; libraries do not. This distinction trips people up when they convert a project from app to package, or vice versa.

A related subtlety is dependency overrides. If two packages require incompatible versions of a shared dependency, pub will refuse to resolve and print a conflict. The `dependency_overrides` section lets you force a single version for the whole graph, bypassing the normal constraint solving. It is a sharp tool: useful for unblocking a fork or a local path dependency during development, dangerous if left in production because it can violate the version constraints a package declared and was tested against.

Finally, `flutter pub outdated` is your friend. It shows, for each dependency, the currently resolved version, the latest version allowed by your constraint, and the latest version overall. That three-column view tells you whether you are behind because of your own constraint (safe to bump) or because a package has not published anything newer (nothing to do). Combined with the lock file, it turns "why did this break?" into a concrete diff.

## 中文

當你在 pubspec.yaml 加入依賴時，通常會寫一個版本範圍，例如 `http: ^1.2.0`。這個 caret 符號的意思是「由 1.2.0 起，直到但不包括 2.0.0 的任何版本」。這個範圍是刻意的：它讓你收到錯誤修正和小功能，而不會有破壞性變更。但這也意味著兩位開發者在不同日子執行 `flutter pub get`，如果期間有新版釋出，就可能解析出不同版本。pubspec.lock 正是為瞭解決這個問題。當 pub 解析你的依賴圖時，它會把每個套件——直接與間接——的確切版本寫入 pubspec.lock。請把這個檔案提交到版本控制。這樣每部機器、每個 CI 工作、每位隊友都會拿到完全相同的版本，重現出（除了編譯器和 SDK 差異之外）一致的建置。

鎖定檔亦會為每個套件記錄內容雜湊，讓 pub 能偵測竄改或快取不符。如果你刪除鎖定檔，pub 會由零重新解析整個依賴圖，可能悄悄升級你從未點名的間接依賴。常見的 CI 失敗是：本機建置成功但 CI 失敗，原因是鎖定檔被 gitignore 了——或者相反，鎖定檔釘住了一個已在套件伺服器上不存在的版本。請把 pubspec.lock 當作一等公民的產物：在程式碼審查時檢視它的變更，因為間接套件的版本跳升，實實在在改變了你的執行時行為。

有一個重要例外。對於釋出的套件（供他人依賴的程式庫），慣例是不要提交 pubspec.lock。程式庫應宣告版本範圍，讓使用者的應用程式去解析，以免程式庫把過時的間接依賴強加給下游專案。應用程式提交鎖定檔；程式庫不提交。當專案由應用程式改為套件（或相反）時，這個分別最容易令人混淆。

另一個相關的微妙之處是依賴覆寫。如果兩個套件要求同一依賴的不相容版本，pub 會拒絕解析並印出衝突。`dependency_overrides` 區段讓你為整個依賴圖強制單一版本，繞過正常的約束求解。這是把利器：在開發時用來解鎖 fork 或本機路徑依賴很有用，但若留在生產環境則很危險，因為它可能違反套件所宣告、並據以測試的版本約束。

最後，`flutter pub outdated` 是你的好幫手。它會為每個依賴顯示目前已解析的版本、你的約束所允許的最新版本，以及整體最新版本。這個三欄檢視告訴你：你是因為自己的約束而落後（可安全升級），還是因為套件根本沒釋出更新的版本（無事可做）。配合鎖定檔，「為何壞了？」就變成一份具體的差異。

## Key Takeaway

Commit pubspec.lock for apps to pin the exact dependency graph, but leave it out for published libraries so consumers can resolve versions freely.

## Related Concepts
- Semantic versioning and caret constraints
- Transitive dependency resolution

## Diagram
```mermaid
flowchart TD
    A[pubspec yaml range] --> B[pub get resolves graph]
    B --> C[pubspec lock exact versions]
    C --> D[commit lock for apps]
    D --> E[teammates get same versions]
    D --> F[CI gets same versions]
    C --> G[content hash detects tampering]
    H[published library] --> I[do not commit lock]
```
