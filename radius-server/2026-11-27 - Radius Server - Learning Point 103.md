---
title: "2026-11-27 - Radius Server - Learning Point 103"
tags:
  - learning
  - radius-server
created: 2026-11-27
---

# The RADIUS Server as a Test Subject: Building a Conformance Harness for Vendor Quirks

## English

RADIUS is an old protocol with a loose specification and decades of vendor extensions, which means two implementations can both claim conformance and still disagree about what a valid reply looks like. A switch might reject an Access-Accept that carries an attribute it does not recognise, or it might silently ignore a VLAN assignment because the tunnel attributes arrived in an order it did not expect. These are not bugs in the RFC sense; they are the long tail of real-world behaviour. The only defence is a test harness that exercises the exact NAS models you deploy against the exact replies your server produces.

The core tool for this is `radclient`, which ships with FreeRADIUS. It lets you send a crafted Access-Request from a text file, specify the shared secret and the target server, and print the decoded reply. A test case therefore becomes a small text file plus an expected outcome, which can live in version control alongside the server configuration. When someone changes a policy that alters which attributes are returned, the harness runs and shows the diff in behaviour before it reaches production. The same harness can send Accounting-Request packets and CoA-Request packets, so it covers the whole conversation, not just authentication.

The hard part is the negative cases. Most test suites check that a valid user gets an Access-Accept, which is the easy half. The interesting half is: does an unknown user get a Reject rather than silence? Does a request with a missing Message-Authenticator get dropped? Does a malformed attribute cause a clean error rather than a crash? Does a CoA-Request for a session that does not exist return a NAK rather than being ignored? Each of these is a behaviour you want to pin down, because a change in any of them is a change in your security posture, and you want to notice it deliberately rather than during an incident.

A second layer is interoperability testing against the actual NAS firmware. Many vendors publish a list of attributes they honour and the exact encoding they expect, but the documentation is often incomplete or out of date. The reliable approach is to stand up a lab switch, point it at a test RADIUS server, and capture what it sends and what it accepts. This is slow, but it produces a vendor profile: a document that says, for this model and firmware, these attributes work, these are ignored, and these cause a reject. That profile is worth more than any spec, because it reflects what the hardware actually does.

Finally, treat the harness as a regression suite that runs on every configuration change. A policy edit that looks harmless can change the order or the set of returned attributes, and that is exactly the kind of change that breaks one NAS model while leaving the others fine. Running the suite before deployment turns a 3 a.m. outage into a failed test in a pipeline. The RADIUS server is not just the thing being tested; it is also the thing that makes the test meaningful, because the reply it produces is the contract the network enforces.

## 中文

RADIUS 是一套老協定，規格寬鬆，加上幾十年來的廠商擴充，這意味著兩個實作可以都聲稱符合規範，卻對「什麼才算合法回覆」意見不一。交換器可能拒收一個夾帶它不認識屬性的 Access-Accept，或者因為 tunnel 屬性的次序不如它所預期，而默默忽略 VLAN 指派。這些在 RFC 意義上不算 bug，而是真實世界行為的長尾。唯一防禦方法，就是一套測試框架，用你實際部署的 NAS 型號，去對你伺服器實際產生的回覆做測試。

核心工具是 FreeRADIUS 附帶的 `radclient`。它讓你從文字檔送出精心構造的 Access-Request，指定共享金鑰與目標伺服器，並印出解碼後的回覆。於是每個測試案例就變成一個小文字檔加一個預期結果，可以與伺服器設定一起放進版本控制。當有人改動政策、改變了回傳哪些屬性時，框架會執行並在進入生產前顯示行為差異。同一套框架也可以送 Accounting-Request 與 CoA-Request 封包，所以它覆蓋整個對話，而不只是認證。

難的部分是負面案例。大多數測試套件只檢查合法使用者會拿到 Access-Accept，那是容易的一半。有趣的一半是：未知使用者會拿到 Reject 而不是石沉大海嗎？缺少 Message-Authenticator 的請求會被丟棄嗎？格式錯誤的屬性會造成乾淨的錯誤而不是崩潰嗎？對一個不存在的 session 發 CoA-Request，會回 NAK 而不是被忽略嗎？每一項都是你想釘死的行為，因為其中任何一項改變，都等於你的安全態勢改變了，而你希望是刻意發現，而不是在事故中發現。

第二層是針對實際 NAS 韌體的互通性測試。許多廠商會公佈它們支援的屬性清單與期望的編碼方式，但檔案往往不完整或過時。可靠的做法是架起一臺實驗室交換器，指向測試用 RADIUS 伺服器，擷取它送出什麼、接受什麼。這很慢，但會產出一份廠商設定檔：對這個型號與韌體而言，哪些屬性有效、哪些被忽略、哪些會導致拒絕。這份設定檔比任何規格都值錢，因為它反映硬體的實際行為。

最後，把這套框架當成每次設定變更都要跑的迴歸測試。一個看似無害的政策修改，可能改變回傳屬性的次序或集合，而這正是會弄壞某一款 NAS、其他款卻安然無恙的典型變更。在部署前跑一遍，就把凌晨三點的故障，變成管線裡一個失敗的測試。RADIUS 伺服器不只是被測試的物件，它也是讓測試有意義的那一方，因為它產生的回覆，就是網路實際執行的合約。

## Key Takeaway

A radclient-based conformance harness with negative cases and vendor profiles turns unpredictable NAS quirks into a regression suite that runs before every deployment.

## Related Concepts
- radclient synthetic probes
- Vendor attribute conformance

## Diagram
```mermaid
flowchart TD
    A[Test case file] --> B[radclient sends Access Request]
    B --> C[RADIUS server replies]
    C --> D[Decode reply attributes]
    D --> E[Compare to expected outcome]
    E --> F[Pass or show behaviour diff]
    B --> G[Accounting and CoA Requests]
    G --> C
    E --> H[Pin down negative cases]
```
