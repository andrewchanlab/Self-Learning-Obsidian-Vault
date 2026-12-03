---
title: "2026-11-27 - Flutter - Learning Point 97"
tags:
  - learning
  - flutter
created: 2026-11-27
---

# Dev Channel vs Stable: What Actually Changes Between Flutter Release Channels

## English

Flutter publishes several release channels, and the names hide a useful mental model. `stable` is the branch most apps ship from: it receives bug fixes and occasionally new features, but only after they have soaked in other channels. `beta` is the branch where the next stable release is being hardened; it is feature-frozen relative to `master` and mostly gets cherry-picked fixes. `master` is the bleeding edge where new engine work and framework changes land daily. There is also a `dev` channel that historically existed but has been effectively retired, and older documentation may still mention it.

The important thing is what a channel does not mean. It does not mean 'beta is buggy' in a blanket sense. Many teams run beta for months because it lets them test upcoming breaking changes early and report regressions before stable users see them. What beta does mean is that the API surface can still change, and that the engine may be newer than the one in stable, so a plugin that depends on a specific dart:ui behavior could break. Stable is not frozen either: patch releases (for example 3.x.1, 3.x.2) do land on stable, usually with targeted fixes.

Switching channels is a single command, `flutter channel <name>`, followed by `flutter upgrade`. Because channels are git branches of the Flutter SDK repository, switching is really a checkout plus a re-download of the matching engine artifacts. Your pub cache is not wiped, but you may need to run `flutter pub get` again because the framework's own constraints on packages can differ between channels. If you switch back, `flutter downgrade` returns you to the version you were on before the last upgrade, which is useful for reproducing a regression.

In a team, channel choice is a policy decision, not a personal one. A common pattern is: developers on stable, a CI job that runs the test suite against beta nightly to catch upcoming breakage, and a dedicated branch or worktree for anyone who needs to reproduce a bug reported against master. Mixing channels on the same machine without a version manager like FVM is a recipe for confusing 'works on my machine' bugs, because the SDK is shared by all projects in your shell.

One more subtlety: the version string that `flutter --version` prints includes the channel name. That string is what ends up in crash reports and analytics, so it is worth standardizing on a single channel for release builds and documenting it. If you ever see a crash report from a build whose channel you do not recognize, that is a useful signal that someone shipped from an unusual SDK.

## 中文

Flutter 釋出幾個 release channel，啲名藏住一個有用嘅心智模型。`stable` 係大部分 app 出貨用嘅分支：佢會收到 bug fix，偶爾有新功能，但只會喺其他 channel 浸泡過之後先至嚟。`beta` 係下一個 stable 版本被硬化嘅分支；相對 `master` 佢已經 feature-freeze，主要收 cherry-pick 嘅修正。`master` 係最前線，新引擎工作同框架改動每日都落。仲有一個歷史上有過但實際上已退役嘅 `dev` channel，舊檔案可能仲會提到。

重點係 channel 唔代表咩。佢唔代表「beta 一定多 bug」呢種一刀切講法。好多團隊行 beta 行幾個月，因為咁可以早啲測試即將嚟嘅 breaking change，喺 stable 使用者見到之前回報 regression。Beta 真正代表嘅係 API 表面仍然可能變，而且引擎可能比 stable 新，所以依賴特定 dart:ui 行為嘅 plugin 可能壞。Stable 都唔係凍結嘅：patch release（例如 3.x.1、3.x.2）會落 stable，通常係針對性修正。

切換 channel 係一條指令：`flutter channel <name>`，跟住 `flutter upgrade`。因為 channel 係 Flutter SDK repo 嘅 git 分支，切換其實係 checkout 再加重新下載對應引擎 artifact。你嘅 pub cache 唔會被清空，但你可能要再行 `flutter pub get`，因為框架自己對 package 嘅約束喺唔同 channel 之間可能唔同。如果你切返去，`flutter downgrade` 會帶你返去上次升級前嘅版本，用嚟重現 regression 好有用。

喺團隊入面，揀 channel 係政策決定，唔係個人喜好。常見模式係：開發者用 stable，一個 CI job 每晚用 beta 行測試套件去捉即將嚟嘅破壞，再加一個專用分支或 worktree 俾需要重現 master bug 嘅人。喺同一部機冇用 FVM 呢類版本管理器而混用 channel，就係「我部機得」呢類混亂 bug 嘅溫床，因為 shell 入面所有 project 共用同一個 SDK。

仲有一個細節：`flutter --version` 印出嚟嘅版本字串包含 channel 名。嗰個字串會出現在 crash report 同 analytics，所以值得為 release build 統一用一個 channel 並且記錄落嚟。如果你見到一份 crash report 嚟自你唔認得嘅 channel，咁就係一個有用嘅訊號：有人用咗非尋常嘅 SDK 出貨。

## Key Takeaway

Channels are git branches of the SDK with different stability promises, so treat channel choice as a team-wide release policy rather than a personal preference.

## Related Concepts
- Flutter SDK and Engine Versioning
- Continuous Integration for Flutter

## Diagram
```mermaid
flowchart TD
    A[master bleeding edge] --> B[beta feature frozen]
    B --> C[stable shipping branch]
    C --> D[patch releases]
    E[flutter channel name] --> F[git checkout]
    F --> G[engine artifacts download]
    G --> H[flutter pub get]
    C --> E
    D --> E
```
