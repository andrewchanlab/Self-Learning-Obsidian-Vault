---
title: "2026-12-08 - Radius Server - Learning Point 131"
tags:
  - learning
  - radius-server
created: 2026-12-08
---

# The NAS Is the Client, Not the User: Who RADIUS Is Actually Talking To

## English

One of the most persistent mental slips when learning RADIUS is to imagine the server is talking to the person logging in. It is not. RADIUS is a client-server protocol in which the client is the Network Access Server (NAS) — the switch, wireless controller, VPN concentrator, or access point that physically owns the port the user is trying to use. The human (or device) is the supplicant, and the supplicant never speaks RADIUS at all. When you connect to Wi-Fi, your laptop speaks 802.1X and EAP to the access point; the access point then wraps those EAP payloads inside RADIUS attributes and forwards them to the server. The server's entire conversation is with the access point, and the access point is the one that ultimately decides whether to open the port.

This distinction matters because every trust relationship in RADIUS is anchored on the NAS, not the user. The shared secret authenticates the NAS. The source IP address identifies the NAS. The NAS-Identifier, NAS-IP-Address, and NAS-Port attributes describe the NAS. If an attacker can impersonate a NAS — by stealing its shared secret, spoofing its IP, or compromising the device itself — they can ask the RADIUS server anything they want, and the server will answer as if the question came from a trusted source. This is why the shared secret is often described as protecting the channel, not the user: it authenticates the box, not the person behind the box.

Consider a concrete example. A wireless controller with IP 10.0.0.5 and shared secret 'hunter2' sends an Access-Request for user 'alice'. The server checks: does the request come from 10.0.0.5? Does the Request Authenticator validate against 'hunter2'? If yes, the server proceeds to look up 'alice'. If an attacker on the network knows 'hunter2' and can spoof 10.0.0.5, they can send their own Access-Requests, potentially harvesting Access-Accepts or probing which usernames exist. The user 'alice' has nothing to do with this attack surface — she is not even involved.

A useful analogy: RADIUS is like a nightclub where the bouncer (NAS) phones the manager (RADIUS server) to ask about each guest. The manager only takes calls from bouncers he recognises by voice (shared secret) and caller ID (source IP). If someone can fake the bouncer's voice and number, the manager will happily answer their questions about any guest. The guest standing at the door has no idea any of this is happening.

Practically, this shapes how you design a deployment. You harden the NAS as a security device in its own right — patching, restricting management access, rotating shared secrets, monitoring for unexpected source IPs. You treat the NAS-to-server link as a trust boundary, which is why RadSec exists for cases where the network between them is not trusted. And you remember that when a login fails, the first question is not 'what is wrong with the user?' but 'is the NAS sending what we think it is sending?' — because the NAS is the only party the server is actually listening to.

## 中文

學 RADIUS 時最常見嘅一個思維陷阱，就係以為伺服器係同登入緊嘅人傾偈。其實唔係。RADIUS 係一個客戶端—伺服器協定，而「客戶端」係網絡存取伺服器（Network Access Server，NAS）——即係實際擁有嗰個 port 嘅交換機、無線控制器、VPN 集中器或者接入點。人類（或者裝置）係 supplicant，而 supplicant 從來都唔會講 RADIUS。當你連 Wi-Fi 嘅時候，你部手提電腦同接入點講嘅係 802.1X 同 EAP；接入點之後就將呢啲 EAP payload 包入 RADIUS 屬性入面，轉發去伺服器。伺服器成個對話對象都係接入點，而最終決定開唔開 port 嘅，都係接入點。

呢個區分好重要，因為 RADIUS 入面每一個信任關係都係錨定喺 NAS 度，唔係喺用戶度。Shared secret 認證嘅係 NAS。來源 IP 位址辨識嘅係 NAS。NAS-Identifier、NAS-IP-Address、NAS-Port 呢啲屬性描述嘅都係 NAS。如果攻擊者可以冒充一部 NAS——偷佢個 shared secret、偽造佢個 IP、或者攻陷部機本身——佢就可以向 RADIUS 伺服器問任何嘢，而伺服器會當係嚟自信任來源咁答。呢個就係點解 shared secret 通常被形容為保護條 channel，而唔係保護個用戶：佢認證嘅係部機，唔係部機後面嗰個人。

舉個具體例子。一部 IP 係 10.0.0.5、shared secret 係「hunter2」嘅無線控制器，為用戶「alice」發一個 Access-Request。伺服器會檢查：呢個請求係咪嚟自 10.0.0.5？Request Authenticator 用「hunter2」計出嚟啱唔啱？如果啱，伺服器就繼續去搵「alice」。如果網絡上有攻擊者知道「hunter2」又可以偽造 10.0.0.5，佢就可以發自己嘅 Access-Request，可能藉此收割 Access-Accept 或者探測邊啲用戶名存在。用戶「alice」同呢個攻擊面完全無關——佢根本冇參與。

一個好用嘅比喻：RADIUS 就好似一間夜店，門口嘅保安（NAS）打電話問經理（RADIUS 伺服器）每個客人嘅來歷。經理只會接佢認得把聲（shared secret）同來電顯示（來源 IP）嘅保安嘅電話。如果有人可以扮到保安把聲同個電話號碼，經理就會好樂意咁答佢關於任何客人嘅問題。企喺門口嗰個客人，完全唔知呢啲嘢發生緊。

實際上，呢個睇法會影響你點設計部署。你要將 NAS 當成一部獨立嘅安全裝置去加固——打 patch、限制管理存取、輪換 shared secret、監控異常來源 IP。你要將 NAS 去伺服器嗰段 link 當成信任邊界，呢個就係點解當兩者之間嘅網絡唔可信時要用 RadSec。同埋你要記住：當登入失敗嗰陣，第一條問題唔係「用戶有咩問題？」，而係「NAS 係咪送咗我哋以為佢送嘅嘢？」——因為 NAS 先至係伺服器真正聽緊嘅嗰一方。

## Key Takeaway

RADIUS authenticates the NAS, not the user, so the shared secret protects the channel between two boxes and never proves anything about the person logging in.

## Related Concepts
- Network Access Server (NAS)
- Shared secret trust boundary

## Diagram
```mermaid
flowchart TD
    A[Supplicant Laptop] -->|EAP over 8021X| B[Access Point NAS]
    B -->|EAP wrapped in RADIUS| C[RADIUS Server]
    C -->|Access Accept or Reject| B
    B -->|Opens or Blocks Port| A
    D[Shared Secret] -->|Authenticates NAS| C
    E[Source IP] -->|Identifies NAS| C
    F[Attacker Spoofs NAS] -->|Steals Secret or IP| C
```
