---
title: "2026-12-14 - Flutter - Learning Point 145"
tags:
  - learning
  - flutter
created: 2026-12-14
---

# Pub Workspaces and Monorepos: Managing Several Flutter Packages Together

## English

A real Flutter project often outgrows a single package. You might have an app, a shared design-system package, a feature package, and a plugin or two, all versioned together. The naive approach is to publish each package to a private pub repository and depend on version numbers, but during active development that means bumping versions and running pub get after every change. The classic workaround is a path dependency in pubspec.yaml, which points at a local directory instead of a version. Path dependencies work but they do not scale: each package still has its own lockfile, and running flutter pub get in the app does not necessarily resolve the same versions the individual packages would.

Dart 3.6 introduced pub workspaces, which formalise the monorepo pattern. You add a workspace list to the root pubspec.yaml naming the member packages, and each member adds resolution: workspace to its own pubspec. Pub then resolves all members together against a single shared lockfile at the root. This guarantees that the app and every package agree on transitive dependency versions, which eliminates the classic 'works on my machine' problem where two packages quietly pull different versions of the same transitive dependency.

Workspaces change how you run commands. Instead of cd-ing into each package and running dart pub get, you run it once at the root, and pub resolves everything. Tooling such as the analyzer and the Dart DevTools understand the workspace, so cross-package navigation and refactoring work as if it were one project. You also get a single .dart_tool directory, which keeps build artefacts consistent and speeds up repeated builds.

There are trade-offs. Workspaces are a relatively new feature, so older tooling and some CI templates may not understand them. The root package must be a valid package in its own right, usually a private, publish_to: none package that exists only to host the workspace. And the shared lockfile is a single point of truth: if one member needs an incompatible version, the whole workspace fails to resolve, which is exactly the point but can be frustrating when you are trying to isolate an upgrade. For small projects, a single package is still simpler; workspaces pay off once you have three or more tightly coupled packages that change together.

## 中文

真實嘅 Flutter 專案好容易會超出單一 package 嘅範圍。你可能有一個 app、一個共用 design-system package、一個 feature package，仲有一兩個外掛，全部要一齊版本控制。最天真嘅做法係將每個 package 釋出去私人 pub repository，然後靠版本號相依，但開發期間咁做即係每次改動都要升版本再跑 pub get。經典變通方法係喺 pubspec.yaml 用 path dependency，指向本機目錄而唔係版本號。Path dependency 行得通，但唔 scale：每個 package 仍然有自己嘅 lockfile，喺 app 度跑 flutter pub get 亦唔保證會解析到同個別 package 一樣嘅版本。

Dart 3.6 引入咗 pub workspaces，將 monorepo 模式正式化。你喺根目錄 pubspec.yaml 加一個 workspace 清單，列出成員 package，而每個成員喺自己嘅 pubspec 加 resolution: workspace。Pub 就會將所有成員一齊解析，用根目錄單一個共用 lockfile。咁就保證 app 同每個 package 對傳遞相依嘅版本一致，消除咗經典嘅「我部機行到」問題——兩個 package 靜靜雞拉咗同一個傳遞相依嘅唔同版本。

Workspaces 會改變你跑指令嘅方式。唔使再逐個 package cd 入去跑 dart pub get，喺根目錄跑一次，pub 就會解析曬所有嘢。analyzer 同 Dart DevTools 等工具都識得 workspace，所以跨 package 導航同重構就好似一個專案咁。你亦只有一個 .dart_tool 目錄，令 build 產物保持一致，重複 build 亦快啲。

當然有取捨。Workspaces 係相對新嘅功能，舊工具同部分 CI 範本未必識。根 package 本身必須係一個有效 package，通常係一個私有、publish_to: none 嘅 package，純粹用嚟承載 workspace。而共用 lockfile 係單一真相來源：如果其中一個成員需要唔相容嘅版本，成個 workspace 就解析失敗——呢個正正係重點，但當你想隔離某個升級時就會覺得麻煩。細專案用單一 package 仍然簡單啲；一旦你有三個或以上緊密耦合、一齊改動嘅 package，workspaces 就開始值回票價。

## Key Takeaway

Pub workspaces resolve every member package against one shared lockfile, trading the simplicity of isolated packages for guaranteed version agreement across a monorepo.

## Related Concepts
- pubspec.lock
- path dependency

## Diagram
```mermaid
flowchart TD
    A[Root pubspec workspace list] --> B[Member pubspec resolution workspace]
    B --> C[Pub resolves all members together]
    C --> D[Single shared lockfile at root]
    D --> E[Consistent transitive versions]
    E --> F[Analyzer and DevTools see one project]
    F --> G[Single dart_tool directory]
    G --> H[Faster consistent builds]
```
