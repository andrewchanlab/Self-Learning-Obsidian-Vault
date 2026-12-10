---
title: "2026-12-07 - HSM - Learning Point 130"
tags:
  - learning
  - hsm
created: 2026-12-07
---

# The HSM as a Shared Failure Surface: Correlated Outages and the Illusion of Redundancy

## English

High availability for an HSM cluster is usually designed around the assumption that failures are independent: one appliance dies, another takes over, the service continues. That assumption is often wrong, and the reason is that HSMs in a cluster are not independent in the way that, say, two unrelated servers are. They share firmware versions, configuration templates, client libraries, network paths, power feeds, and often the same operational team. A firmware bug that crashes one member on a particular input will crash every member on the same input. A misconfigured client that sends a malformed request to one node will send it to all of them. A network partition that isolates the cluster from its clients will isolate all members simultaneously. This is the correlated failure problem, and it is the reason that 'we have three HSMs' is not the same statement as 'we are resilient'. The classic mitigation is diversity: run members on different firmware minor versions during rollout, put them behind independent network paths, and stagger upgrades so that at least one member is always on the previous known-good version. The second mitigation is a circuit breaker at the client: if a request fails in a way that suggests the HSM itself is misbehaving (as opposed to a transient network error), stop sending that request shape to all members rather than retrying across the cluster. The third is to model the failure domain explicitly: ask what a client sees when the entire cluster is unreachable, and make sure the answer is 'a clear, fast error' rather than 'a hung thread that eventually times out after thirty seconds and cascades into a thread-pool exhaustion'. The most common HSM outage pattern is not a hardware failure; it is a software or configuration change that propagates to every member at once. Redundancy protects against independent failures. Against correlated failures you need diversity, staged rollout, and a client that knows when to stop trying.

## 中文

HSM 叢集的高可用性設計，通常建立在「故障彼此獨立」的假設上：一臺裝置壞了，另一臺接手，服務繼續。這個假設往往錯誤，原因是叢集中的 HSM 並不像兩臺無關伺服器那樣彼此獨立。它們共享韌體版本、設定範本、使用者端程式庫、網路路徑、電源饋線，還常常共享同一支維運團隊。一個在特定輸入下會讓某臺成員崩潰的韌體錯誤，會在同樣輸入下讓每臺成員崩潰。一個送出畸形請求的設定錯誤使用者端，會把同樣請求送給所有節點。一次把叢集與使用者端隔開的網路分割，會同時隔離所有成員。這就是相關性故障（correlated failure）問題，也是為何「我們有三臺 HSM」不等於「我們有韌性」。經典的緩解方式是多樣性：在滾動部署期間讓成員跑不同的小版本韌體、把它們放在獨立網路路徑之後、錯開升級時間，確保至少有一臺成員始終停留在上一個已知良好的版本。第二種緩解是使用者端層的斷路器：若某個請求以「疑似 HSM 本身行為異常」的方式失敗（而非暫時性網路錯誤），就停止把該形狀的請求送往所有成員，而不是在叢集間重試。第三種是明確地為故障域建模：問問自己，當整個叢集不可達時，使用者端看到什麼，並確保答案是「清楚、快速的錯誤」，而不是「一個掛住的執行緒，三十秒後才逾時，並連鎖導致執行緒池耗盡」。最常見的 HSM 中斷模式不是硬體故障，而是一次軟體或設定變更同時傳播到每臺成員。冗餘防的是獨立故障；面對相關性故障，你需要多樣性、分階段部署，以及一個知道何時該停止嘗試的使用者端。

## Key Takeaway

HSM clusters fail together more often than they fail apart, so design for correlated outages with firmware diversity, staged rollout, and a client-side circuit breaker that stops hammering every member at once.

## Related Concepts
- Correlated failure
- Circuit breaker pattern

## Diagram
```mermaid
flowchart TD
    A[Shared Firmware Config Network] --> B[Single Fault Reaches All Members]
    B --> C[Correlated Outage]
    C --> D[Illusion of Redundancy]
    D --> E[Mitigation Diversity]
    D --> F[Mitigation Circuit Breaker]
    D --> G[Mitigation Failure Domain Model]
    E --> H[Resilience]
    F --> H
    G --> H
```
