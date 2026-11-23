---
title: "2026-11-20 - Elasticsearch - Learning Point 79"
tags:
  - learning
  - elasticsearch
created: 2026-11-20
---

# The Plugin and Module Boundary: What Runs Inside the JVM and What It Costs

## English

Elasticsearch is a Java process, and everything it does — indexing, searching, analysis, aggregation — runs inside a single JVM per node. This has a profound consequence: any code that runs inside that JVM shares the same heap, the same garbage collector, and the same fate. Plugins and modules are the mechanism by which functionality is added, and understanding the boundary between them explains a lot about stability and extensibility.

Modules are features bundled with Elasticsearch itself and enabled or disabled through configuration — things like the snapshot repository backends, the analysis plugins, or the security layer. Plugins are separately installed artifacts, dropped into a directory and loaded at startup, that can add analyzers, ingest processors, custom query types, or even replace core behaviour. Both run in-process. That means a badly written plugin can leak memory, throw exceptions that destabilise the node, or block the network thread and degrade the whole cluster. There is no sandbox.

The upside is performance: in-process code avoids the serialisation and network hops of an external service. A custom analyzer implemented as a plugin can tokenise text at native speed, and a custom script can execute inside the query engine without a round trip. The downside is coupling: you cannot upgrade Elasticsearch without checking plugin compatibility, and a plugin compiled against one version may simply refuse to load against another. Version compatibility here is strict, not advisory.

For most learners, the practical takeaway is not to write plugins but to recognise when one is already in play. If a cluster behaves oddly — unusual query types accepted, custom analyzers available, or heap growing without obvious cause — check which plugins are installed. Many real-world incidents trace back to a plugin that was installed for a good reason and forgotten. The `_nodes/plugins` endpoint lists what is loaded on each node, and it is worth knowing it exists.

Beyond plugins, there is the question of scripting. Painless scripts run inside the JVM too, in a sandboxed context with limits, but they are still in-process code with real cost. A script that runs per document in an aggregation over millions of documents is doing millions of JVM operations. The boundary between "configuration," "plugin," and "script" is really a spectrum of how much foreign code you are willing to run inside the node's memory space — and each step up that spectrum buys flexibility at the price of predictability.

## 中文

Elasticsearch 是一個 Java 程序，它所做的一切——索引、搜尋、分析、聚合——都在每個節點上的單一 JVM 內執行。這帶來深遠後果：任何在那個 JVM 內執行的程式碼，都共享同一個堆積（heap）、同一個垃圾回收器（garbage collector），以及同一個命運。外掛（plugin）與模組（module）就是加入功能的方法，而理解兩者之間的界線，能解釋很多關於穩定性與可擴充性的事。

模組是 Elasticsearch 本身內建的功能，透過設定啟用或停用——例如快照儲存庫後端、分析外掛，或安全層。外掛則是另外安裝的產物，放進某個目錄並在啟動時載入，可以加入分析器、擷取處理器、自訂查詢型別，甚至替換核心行為。兩者都在同一程序內執行。這意味著寫得差的外掛可以洩漏記憶體、拋出令節點不穩的例外，或阻塞網路執行緒而拖累整個叢集。這裡沒有沙箱。

好處是效能：程序內程式碼避開了外部服務的序列化與網路往返。以外部掛實作的自訂分析器能以原生速度分詞，自訂腳本可以在查詢引擎內執行而無需往返。壞處是耦合：你不能在未檢查外掛相容性的情況下升級 Elasticsearch，而針對某個版本編譯的外掛，可能乾脆拒絕在另一版本載入。這裡的版本相容性是嚴格的，不是建議性的。

對大多數學習者而言，實用的重點不是去寫外掛，而是辨認出外掛已在運作。若叢集行為異常——接受不尋常的查詢型別、有自訂分析器可用，或堆積在無明顯原因下增長——就檢查安裝了哪些外掛。很多真實事故都可追溯到一個當初有正當理由安裝、後來被遺忘的外掛。`_nodes/plugins` 端點會列出每個節點載入了什麼，值得知道它存在。

除了外掛，還有腳本的問題。Painless 腳本同樣在 JVM 內執行，處於有諸多限制的沙箱環境，但它仍然是程序內程式碼，有真實成本。一個在數百萬份文件的聚合中逐文件執行的腳本，就是在做數百萬次 JVM 操作。「設定」、「外掛」與「腳本」之間的界線，其實是一條光譜：你願意在節點的記憶體空間內執行多少外來程式碼。光譜每上一級，就換來彈性，代價是可預測性。

## Key Takeaway

Plugins and scripts run inside the node's JVM and share its heap, so extensibility always trades predictability for flexibility — know what is loaded before blaming the cluster.

## Related Concepts
- Scripting and runtime fields
- Circuit breakers and indexing pressure

## Diagram
```mermaid
flowchart TD
    A[Elasticsearch Node JVM] --> B[Modules Bundled]
    A --> C[Plugins Installed]
    B --> D[Shared Heap and GC]
    C --> D
    D --> E[In Process No Sandbox]
    E --> F[Fast No Network Hop]
    E --> G[Risk Leak or Crash]
    G --> H[Strict Version Compatibility]
```
