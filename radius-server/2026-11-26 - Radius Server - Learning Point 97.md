---
title: "2026-11-26 - Radius Server - Learning Point 97"
tags:
  - learning
  - radius-server
created: 2026-11-26
---

# Radiusd as a Service: Supervision, Config Reloads, and Zero-Downtime Change

## English

A RADIUS server is a long-running daemon that sits on the critical path of every login, so how it is supervised matters as much as how it is configured. radiusd daemonizes by default; it runs in the foreground only when given -f — which Debian's systemd unit does (ExecStart=/usr/sbin/freeradius -f), so under systemd it looks like a foreground process. Either way it is meant to be supervised: systemd restarts it on crash, captures its logs, and applies resource limits (or another init system), which restarts it on crash, captures its logs, and applies resource limits. Running it under a supervisor rather than launching it by hand means a segfault at 3 a.m. becomes a restart rather than an outage that lasts until someone notices. The same supervisor can enforce a private /tmp, a memory cap, and a dedicated service account, which limits the blast radius if a parsing bug is ever exploited.

Configuration changes are the harder problem. Editing files and running a full restart drops every in-flight authentication and briefly empties the server's internal caches, which can trigger a thundering herd of retries from every NAS at once. FreeRADIUS supports a graceful reload, typically triggered by sending the daemon a HUP signal or via the init system's reload verb, which re-reads some of the configuration without dropping the listening sockets — but only partially: in the 3.x line a SIGHUP reloads radiusd.conf, module configuration and the virtual server's authorize/authenticate sections, while clients.conf, listen sections and proxy/home-server definitions still need a restart, and in the 4.x code line the SIGHUP handler currently only reopens the log file (HUP - NYI in version 4), so a full restart is the only way to apply configuration changes there. Even a graceful reload has limits: some changes, such as altering a listening socket or a module's compiled-in behaviour, still require a full restart. The safe pattern is to make changes on one node of a load-balanced pair at a time, watch the logs and error counters, and only then move to the next node.

Logging deserves its own discipline. Debug mode is invaluable for diagnosis but produces enormous volume and can slow the server under load, so it should be enabled briefly and deliberately, not left on. Production logging should go to a structured sink (a file with rotation, or syslog piped to a central collector) so that a burst of rejects can be correlated with a switch change or a directory outage. The server's own health signals, such as the rate of Access-Rejects, timeouts, and slow queries to the identity backend, are often the earliest warning that something upstream has broken.

Finally, the daemon must be treated as part of a fleet, not a pet. Configuration should live in version control, be deployed by automation, and be validated by a syntax check before reload. A pre-flight test that starts the new configuration in a separate process or container, runs a handful of synthetic authentications, and only then promotes it, catches the class of typo that would otherwise take down Wi-Fi for an entire building.

## 中文

RADIUS 伺服器是一個長時間執行的守護程式（daemon），它站在每一次登入的關鍵路徑上，所以「怎樣監管它」和「怎樣設定它」同樣重要。radiusd 預設會自行背景化（daemonize），只有加上 -f 才留在前臺——Debian 的 systemd unit 正是以 -f 啟動（ExecStart=/usr/sbin/freeradius -f），所以在 systemd 之下看起來像前臺程序。無論如何，它都應該受監督：systemd 會在它崩潰時重啟、收集日誌，並套用資源限制，通常由 systemd（或其他 init 系統）監管：崩潰時重啟、收集日誌、套用資源限制。用監管程式來跑，而不是人手啟動，意味著凌晨三點的一個 segmentation fault 只會變成一次重啟，而不是一個直到有人發現才結束的故障。同一個監管程式還可以強制私人 /tmp、記憶體上限、專用服務帳戶，一旦有解析漏洞被利用，也能限制爆炸半徑。

設定變更才是更難的問題。改完檔案再整個重啟，會中斷所有進行中的認證，並短暫清空伺服器內部快取，可能引發每一臺 NAS 同時重試的「驚群效應」（thundering herd）。FreeRADIUS 支援優雅重新載入（graceful reload），通常是向守護程式送出 HUP 訊號，或經由 init 系統的 reload 動作，重新讀取部分設定而不會丟棄監聽中的 socket——而且只是部分：3.x 分支下 SIGHUP 會重讀 radiusd.conf、模組設定與虛擬伺服器的 authorize/authenticate 區段，但 clients.conf、listen 區段與 proxy/home server 定義仍需重啟；4.x 分支的 SIGHUP handler 目前只會重開日誌檔（HUP - NYI in version 4），因此要套用設定變更只能完整重啟。即使優雅重新載入也有極限：某些變更，例如改動監聽 socket 或模組的編譯期行為，仍然需要完整重啟。安全做法是在一對負載平衡節點上一次只改一臺，觀察日誌和錯誤計數，然後才動下一臺。

日誌記錄值得獨立一套紀律。除錯模式（debug）對診斷極有價值，但產生的資料量驚人，在高負載下還會拖慢伺服器，所以應該短暫而刻意地開啟，不應長期開著。生產日誌應該送到結構化的去處（有輪替的檔案，或經 syslog 送到中央收集器），這樣一批拒絕（reject）就可以與某次交換器變更或目錄故障對上時間。伺服器自身的健康訊號，例如 Access-Reject 比率、逾時、以及對身份後端的慢查詢，往往是最早的預警，提示上游有東西壞了。

最後，守護程式必須被當成機群的一員，而不是寵物。設定應該放在版本控制裡、由自動化部署、並在重新載入之前透過語法檢查。一個預檢測試：在獨立程式或容器中啟動新設定、跑幾個合成認證、然後才正式切換，就能攔住那一類本來會令整棟大樓 Wi-Fi 掛掉的錯字。

## Key Takeaway

Treat the RADIUS daemon as a supervised, version-controlled fleet member: graceful reloads, deliberate debug logging, and pre-flight validation are what keep change from becoming outage.

## Related Concepts
- Graceful reload vs full restart
- Synthetic authentication pre-flight checks

## Diagram
```mermaid
flowchart TD
    A[Radius Daemon] --> B[Supervisor]
    B --> C[Restart on Crash]
    B --> D[Log Capture]
    B --> E[Resource Limits]
    A --> F[Config Change]
    F --> G[Graceful Reload]
    G --> H[Node by Node Rollout]
```
