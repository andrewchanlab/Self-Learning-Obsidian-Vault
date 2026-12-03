---
title: "2026-11-29 - Flutter - Learning Point 103"
tags:
  - learning
  - flutter
created: 2026-11-29
---

# CI/CD for Flutter: Codemagic, GitHub Actions, and the Signing Problem

## English

Shipping a Flutter app means producing binaries for at least two very different ecosystems: an Android App Bundle (`.aab`) for the Play Store and an iOS archive (`.ipa`) for the App Store. Each has its own signing ceremony, and both are the part of continuous integration that trips people up most often. Android uses a keystore file plus an alias and two passwords; iOS uses certificates, provisioning profiles, and increasingly App Store Connect API keys. Getting these into a CI runner without committing secrets to Git is the central problem of Flutter CI/CD.

The mechanics on Android are relatively forgiving. You create a keystore once with `keytool`, store it as a base64-encoded secret in your CI provider, and have your Gradle build read the passwords from environment variables. Flutter's docs recommend a `key.properties` file that Gradle loads and that your `.gitignore` excludes. On iOS, the situation is stricter: an `.ipa` must be signed against a provisioning profile that lists your bundle identifier and either specific device UDIDs (for ad-hoc distribution) or the App Store (for release). Tools like `fastlane` automate the dance, and Flutter's own `flutter build ipa` can produce an unsigned archive that you then sign in a separate step.

For the CI service itself, there are two broad camps. General-purpose runners like GitHub Actions, GitLab CI, or CircleCI give you a Linux or macOS machine and you install Flutter yourself via a setup action or a shell script. This is flexible and cheap for Android, but iOS builds require a macOS runner, which is expensive and often slower to provision. Flutter-specialised services like Codemagic or Bitrise provide pre-installed Flutter SDKs, pre-configured macOS images with Xcode, and UI-driven signing setup — you upload your keystore or connect your App Store Connect account once and the service handles the rest. The trade-off is less control and vendor lock-in versus dramatically less setup.

A typical pipeline for either camp looks like this: check out, install the pinned Flutter version (matching your `pubspec.yaml`'s SDK constraint), run `flutter pub get`, run `flutter analyze`, run `flutter test`, then `flutter build appbundle` and `flutter build ipa`, then upload the artifacts. Caching matters enormously here — `~/.pub-cache` and the Flutter SDK itself are both large, and re-downloading them on every run turns a two-minute build into a fifteen-minute one. Most CI providers offer a cache step keyed on the Flutter version string.

Two practical tips from people who've been burned. First, pin the Flutter version explicitly in CI rather than relying on `stable` — a new stable release can change analyzer rules or deprecate APIs and turn a green pipeline red overnight with no code change. Second, treat the build artifacts as disposable and reproducible: if your CI cannot rebuild the exact binary from a given commit, you have lost the ability to debug a production crash against a known source. Store the commit hash alongside the artifact, always.

## 中文

要發布一個 Flutter app，代表你得為至少兩個截然不同的生態系產出二進位檔：給 Play Store 的 Android App Bundle（`.aab`），以及給 App Store 的 iOS 封存檔（`.ipa`）。兩者各有自己的簽章儀式，而這正是持續整合中最常讓人卡住的部分。Android 使用一個 keystore 檔案，加上一個別名和兩組密碼；iOS 使用憑證、描述檔（provisioning profile），近年還加上 App Store Connect API 金鑰。如何把這些東西弄進 CI 執行環境、又不把機密簽進 Git，就是 Flutter CI/CD 的核心難題。

Android 這邊的機制相對寬容。你用 `keytool` 建立一次 keystore，把它以 base64 編碼後存成 CI 供應商的機密，然後讓 Gradle 建置從環境變數讀取密碼。Flutter 官方檔案建議用一個 `key.properties` 檔案讓 Gradle 載入，並在 `.gitignore` 裡排除它。iOS 這邊就嚴格得多：一個 `.ipa` 必須對照一份描述檔來簽章，而該描述檔會列出你的 bundle identifier，以及特定裝置的 UDID（用於 ad-hoc 散佈）或 App Store（用於正式發布）。`fastlane` 這類工具會自動化這一整套流程，而 Flutter 自己的 `flutter build ipa` 可以產出未簽章的封存檔，你再另外進行簽章步驟。

至於 CI 服務本身，大致分成兩派。像 GitHub Actions、GitLab CI 或 CircleCI 這類通用執行器，會給你一臺 Linux 或 macOS 機器，你要自己透過 setup action 或 shell 指令碼安裝 Flutter。這對 Android 來說既彈性又便宜，但 iOS 建置需要 macOS 執行器，既貴又常常要等很久才配置得到。像 Codemagic 或 Bitrise 這類 Flutter 專門服務，則提供預先安裝好的 Flutter SDK、預先配置好 Xcode 的 macOS 映像，以及用 UI 驅動的簽章設定——你只要上傳一次 keystore 或連結一次 App Store Connect 帳號，剩下的服務會處理。取捨在於：控制權較少、有供應商鎖定，但設定工作大幅減少。

不論哪一派，一條典型的流水線長這樣：check out、安裝釘住版本的 Flutter（要跟 `pubspec.yaml` 的 SDK 約束相符）、執行 `flutter pub get`、執行 `flutter analyze`、執行 `flutter test`，然後 `flutter build appbundle` 與 `flutter build ipa`，最後上傳產物。快取在這裡極其重要——`~/.pub-cache` 和 Flutter SDK 本身都很大，每次執行都重新下載會把兩分鐘的建置變成十五分鐘。大多數 CI 供應商都提供以 Flutter 版本字串為 key 的快取步驟。

兩個來自踩過坑的人的實用建議。第一，在 CI 裡明確釘住 Flutter 版本，不要依賴 `stable`——新的 stable 版本可能改變分析器規則或棄用 API，在完全沒改程式碼的情況下讓綠燈流水線一夜變紅。第二，把建置產物視為可拋棄且可重現的：如果你的 CI 無法從某個 commit 重建出完全相同的二進位檔，你就失去了拿已知原始碼去對照除錯生產環境崩潰的能力。永遠把 commit hash 跟產物存在一起。

## Key Takeaway

Flutter CI/CD is mostly a signing-and-secrets problem, and the choice between general-purpose runners and Flutter-specialised services is a trade-off between control and setup effort.

## Related Concepts
- Build Modes: Debug, Profile, and Release
- The Build Pipeline: From dart compile to a Shipped Binary

## Diagram
```mermaid
flowchart TD
    A[Flutter Source Code] --> B[CI Runner]
    B --> C[Android Build]
    B --> D[iOS Build]
    C --> E[Keystore and Passwords]
    E --> F[Android App Bundle]
    D --> G[Certificates and Profiles]
    G --> H[iOS Archive]
```
