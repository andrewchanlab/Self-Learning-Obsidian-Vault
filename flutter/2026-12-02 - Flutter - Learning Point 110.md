---
title: "2026-12-02 - Flutter - Learning Point 110"
tags:
  - learning
  - flutter
created: 2026-12-02
---

# Routing Without a Widget Tree: How the Router API Decouples URLs From Screens

## English

Flutter's original Navigator was a widget-tree-first API: you pushed a MaterialPageRoute onto a stack, and the stack lived inside the widget tree. That worked fine for mobile apps with linear flows, but it fell apart for deep links, browser URLs on Flutter Web, and any app where 'where am I' needed to be a first-class, addressable thing. The Router API (introduced alongside Navigator 2.0) flipped the model: instead of the widget tree owning the navigation stack, a RouterDelegate owns it, and the widget tree is a projection of that state. This is a genuinely different mental model and worth understanding even if you use a package like go_router that hides most of it.

In the Router API, a RouteInformationParser turns an incoming URL-like route into a typed configuration object. A RouterDelegate holds the current navigation state and builds a Navigator with the appropriate pages. A RouteInformationProvider feeds route changes in (from the address bar, a deep link, or programmatic navigation). The key insight is that navigation state is data, not widget tree structure. When the URL changes, the parser produces a new configuration, the delegate updates its state, and the widget tree rebuilds to match. Going 'back' is just producing the previous configuration.

This decoupling solves a real problem: with the old Navigator, a browser back button or a deep link arriving while the app is running had no clean way to mutate the stack, because the stack was buried inside widgets. With the Router API, the deep link is just another input that produces a configuration. The app reconciles to it the same way it reconciles to any state change. This is why go_router is built on top of the Router API — it gives you a declarative route table (path patterns, sub-routes, redirects, error builders) and generates the parser and delegate for you.

A concrete example: you define routes like /users/:id and /users/:id/settings. When a link /users/42/settings arrives, go_router parses it, matches the pattern, and builds a stack of pages: the users list, the user detail, and the settings screen — all at once. This is different from imperative push/pop, where you would have to reconstruct the stack manually. The declarative model means the stack is always a pure function of the current location, which makes deep linking, browser history, and restoration consistent by construction.

There are sharp edges. Because the stack is derived from state, you must be careful with side effects (like showing a dialog) that are not naturally part of the route. And imperative navigation (push a screen that is not in the route table) still exists via Navigator.of(context) but bypasses the declarative model, which can cause the URL and the visible screen to disagree. The rule of thumb: if a screen should be addressable or restorable, put it in the route table; if it is a transient modal, imperative is fine.

## 中文

Flutter 原本嘅 Navigator 係一個 widget-tree-first 嘅 API：你將一個 MaterialPageRoute push 上一個 stack，而個 stack 就住喺 widget tree 裡面。對於有線性流程嘅手機 app，呢個運作得好好，但一遇到 deep link、Flutter Web 上面嘅瀏覽器 URL，或者任何『我而家喺邊』需要係一個一等公民、可以定址嘅嘢嘅 app，就會散曬。Router API（同 Navigator 2.0 一齊推出）將個模型反轉：唔係 widget tree 擁有導航 stack，而係一個 RouterDelegate 擁有佢，widget tree 就係嗰個 state 嘅投影。呢個係一個真正唔同嘅心智模型，就算你用 go_router 呢類套件幫你收埋大部分嘢，都值得理解。

喺 Router API 裡面，一個 RouteInformationParser 會將傳入嘅類 URL route 轉成一個有型別嘅設定物件。一個 RouterDelegate 持有當前嘅導航 state，並且建立一個帶住合適 pages 嘅 Navigator。一個 RouteInformationProvider 就將 route 嘅變更餵入嚟（由網址列、deep link，或者程式化導航）。關鍵洞察係：導航 state 係資料，唔係 widget tree 結構。當 URL 改變，parser 會產生一個新設定，delegate 會更新佢嘅 state，而 widget tree 就會重建去配合。『返回』只不過係產生上一個設定。

呢個解耦解決咗一個真實問題：用舊嘅 Navigator，一個瀏覽器返回掣，或者 app 執行期間到達嘅 deep link，都冇一個乾淨嘅方法去改動個 stack，因為個 stack 埋咗喺 widget 裡面。用 Router API，deep link 只不過係另一個產生設定嘅輸入。個 app 會調和到佢，就好似調和任何 state 變更一樣。呢個就係點解 go_router 係建基於 Router API 之上 —— 佢俾你一個宣告式嘅 route 表（path pattern、sub-route、redirect、error builder），並且幫你生成 parser 同 delegate。

舉個具體例子：你定義咗 /users/:id 同 /users/:id/settings 呢啲 route。當一個 /users/42/settings 嘅連結到達，go_router 會解析佢、配對個 pattern，然後一次過建立一個 pages stack：使用者列表、使用者詳情、同埋設定畫面。呢個同命令式 push/pop 唔同，喺命令式之下你要自己手動重建個 stack。宣告式模型意味住個 stack 永遠係當前位置嘅純函式，令 deep linking、瀏覽器歷史同狀態還原由構造上就保持一致。

都有啲尖銳嘅邊緣位。因為個 stack 係由 state 衍生出嚟，你要小心處理一啲本質上唔屬於 route 嘅副作用（例如顯示一個對話方塊）。而命令式導航（push 一個唔喺 route 表裡面嘅畫面）仍然存在，透過 Navigator.of(context)，但佢會繞過宣告式模型，可能導致 URL 同可見畫面唔一致。經驗法則：如果一個畫面應該可以定址或者還原，就放佢入 route 表；如果佢係一個短暫嘅 modal，命令式就冇問題。

## Key Takeaway

The Router API treats navigation state as data owned outside the widget tree, so URLs, deep links, and browser history all reconcile to the same declarative route configuration.

## Related Concepts
- Navigation and Routing in Flutter: Navigator, go_router, and Deep Links
- Routes, RouteSettings, and the Data You Pass Between Screens

## Diagram
```mermaid
flowchart TD
    A[RouteInformationProvider] --> B[RouteInformation]
    B --> C[RouteInformationParser]
    C --> D[Typed Configuration]
    D --> E[RouterDelegate]
    E --> F[Navigation State]
    F --> G[Navigator Pages]
    G --> H[Widget Tree]
    F --> E
```
