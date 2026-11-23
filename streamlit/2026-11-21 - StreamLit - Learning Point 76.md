---
title: "2026-11-21 - StreamLit - Learning Point 76"
tags:
  - learning
  - streamlit
created: 2026-11-21
---

# Streamlit's Extension Points: Components, Connections, and When to Leave the Framework

## English

Streamlit is deliberately narrow: it gives you a fixed vocabulary of elements and a script-shaped execution model. When your need falls outside that vocabulary, the framework offers three escalating escape hatches, and knowing which to reach for is the difference between a clean app and a Frankenstein one. The first is custom components — a bidirectional bridge where a small frontend (typically React) is packaged and served, and Python exchanges values with it through a declared interface. The second is st.connection, which wraps an external client (a database handle, an API session) in a cached, lifecycle-managed object. The third is simply not using Streamlit for that part: put the heavy or highly interactive piece behind a normal HTTP API and let Streamlit call it.

Custom components are powerful but they are a real commitment. You are now maintaining a JavaScript build, a Python wrapper, and the packaging that ties them together, and you are responsible for the component's behaviour across Streamlit versions. They are worth it when the missing element is genuinely central to your app — say, a specialised annotation canvas or a domain-specific visualisation that no built-in primitive approximates. They are a bad trade when a built-in plus a bit of layout creativity gets you 80% of the way. The common failure is building a component for something that st.data_editor or a small combination of columns and buttons already handles.

The st.connection abstraction solves a different problem: resource lifetime. A raw database client created at module import time is shared across every session and never closed; one created inside the script is recreated on every rerun, which is death by a thousand connections. st.connection gives you a cached, named connection object whose creation is controlled by the framework, so you get reuse without hand-rolling a global. The caveat is that the connection is shared, so thread-safety and transaction boundaries become your responsibility — you cannot assume one user has exclusive use of a cursor.

The third escape hatch is the one people resist: admitting that a piece of your app wants to be a different kind of program. If you need fine-grained client-side interaction at 60 frames per second, complex multi-step wizards with client-side validation, or a rich text editor with collaborative cursors, Streamlit's rerun model will fight you at every step. The mature move is to split: keep Streamlit as the dashboard, the parameter panel, the results viewer, and put the interactive heart in a small separate service or a component that talks to it. This is not a defeat; it is matching the tool to the job.

A useful decision rule: ask whether the missing capability is about data flow (Streamlit can probably do it with layout and state) or about interaction latency and richness (Streamlit probably cannot). Data flow problems yield to better structuring. Interaction problems yield to components or to a separate frontend. Getting this classification right early saves months of fighting the framework's grain.

## 中文

Streamlit 刻意做得狹窄：它給你一套固定的元素詞彙，加上一個指令碼形狀的執行模型。當你的需求落在這套詞彙之外，框架提供三個逐級升級的逃生門，而知道該用哪一個，就是乾淨應用與科學怪人應用之間的分別。第一道是自訂元件——一個雙向橋樑，前端（通常是 React）被包裝並提供服務，Python 透過宣告式介面與它交換數值。第二道是 st.connection，把外部客戶端（資料庫連線、API session）包成一個受快取、受生命週期管理的物件。第三道就是乾脆在那部分不用 Streamlit：把沉重或高度互動的那塊放到普通 HTTP API 後面，讓 Streamlit 去呼叫它。

自訂元件很強大，但它是實打實的承諾。你從此要維護一套 JavaScript 建置、一個 Python 包裝層，以及把兩者綁在一起的打包流程，還要為元件在 Streamlit 各版本下的行為負責。當缺失的元素對你的應用真正核心時——例如一個專門的標註畫布，或某種內建原語無法近似的領域視覺化——它就值得。當內建元素加一點佈局創意已能達到八成效果時，它就是壞交易。最常見的失敗，是為了一件 st.data_editor 或幾個 columns 加按鈕就已經處理好的事，去建一個元件。

st.connection 這個抽象解決的是另一個問題：資源壽命。在模組匯入時建立的原始資料庫客戶端，會被每個 session 共用而且永不關閉；在指令碼內建立的，則每次重跑都重建一次，形成千刀萬剮式的連線氾濫。st.connection 給你一個受快取、有名字的連線物件，其建立由框架控制，於是你不必自己手造全域變數就得到重用。要注意的是連線是共用的，所以執行緒安全與交易邊界變成你的責任——你不能假設某個使用者獨佔一個 cursor。

第三道逃生門是人們最抗拒承認的：承認你應用中的某一部分想成為另一種程式。如果你需要每秒六十格的細緻客戶端互動、需要帶客戶端驗證的複雜多步精靈，或者需要具備協作遊標的富文字編輯器，Streamlit 的重跑模型會處處與你作對。成熟的做法是拆分：保留 Streamlit 做儀錶板、引數面板、結果檢視器，把互動的核心放進一個獨立小服務，或一個與之通訊的元件。這不是認輸，而是把工具配對到工作。

一條實用的判斷規則：問一問缺失的能力是關於資料流，還是關於互動延遲與豐富度。資料流問題通常靠更好的結構化就能解決，Streamlit 大概做得到。互動問題則要靠元件或獨立前端。早早把這個分類做對，可以省下幾個月與框架對著幹的時間。

## Key Takeaway

Streamlit offers three escalating escape hatches — custom components, st.connection, and splitting work into a separate service — and the skill is classifying whether your gap is about data flow or interaction richness.

## Related Concepts
- Custom component packaging
- st.connection resource lifetime

## Diagram
```mermaid
flowchart TD
    A[Need outside builtin vocabulary] --> B{What is missing}
    B --> C[Custom component]
    B --> D[Connection object]
    B --> E[External HTTP API]
    C --> F[Maintain JS build and wrapper]
    D --> G[Cached managed lifecycle]
    E --> H[Keep heavy logic outside]
    F --> I[Commit only if central]
    G --> I
    H --> I
```
