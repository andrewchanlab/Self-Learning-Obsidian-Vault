---
title: "2026-11-27 - Radius Server - Learning Point 102"
tags:
  - learning
  - radius-server
created: 2026-11-27
---

# RADIUS as an Evidence Source: Turning AAA Records into Detection Signals

## English

A RADIUS server is usually discussed as a gatekeeper, but it is equally valuable as a witness. Every Access-Request, Access-Accept, Access-Reject, and Accounting-Request is a timestamped statement about who tried to get on the network, from which door, and whether they succeeded. Security teams call this the 'authentication telemetry' layer, and when it is shipped to a SIEM (Security Information and Event Management system) or a data lake, it becomes one of the few sources that ties identity to physical or logical network location. That combination is what makes certain detections possible at all.

A classic example is the 'impossible traveller' pattern applied to wired ports. If the same user authenticates on a switch port in one building and then on a port in another building three minutes later, and the two locations are physically far apart, that is a signal worth investigating. RADIUS accounting records carry the NAS-Identifier and NAS-Port-Id, which name the switch and port, and the timestamps let an analyst reconstruct a movement path. No packet capture is needed; the AAA log already tells the story.

Another pattern is the spray or brute-force detection. A burst of Access-Rejects for the same User-Name from many different NAS devices, followed by a single Access-Accept, is the signature of credential stuffing that eventually succeeded. The reverse is also useful: a single NAS suddenly producing a high rate of rejects across many user names suggests a misconfigured supplicant or a device that is looping through a stale credential. Distinguishing the two requires context that only the accounting and authentication streams together can provide.

There is also the device-behaviour angle. MAC Authentication Bypass means a device is identified only by its MAC address, which is trivially spoofable, so a MAC that authenticates from two different switch ports within a short window is suspicious. Similarly, a device that authenticates successfully but never sends an Accounting-Start, or sends a Start without ever sending a Stop, may be a sign of a rogue endpoint or a session that is being kept alive artificially. These are not proof of compromise, but they are cheap, high-signal heuristics that cost nothing extra once the logs are centralised.

The engineering caveat is that RADIUS logs are verbose and contain sensitive identifiers. User names, calling station IDs (MAC addresses), and sometimes inner identities from tunneled EAP all end up in the record. Shipping them to a SIEM means the SIEM now holds personal data, with all the retention and access-control obligations that implies. A common compromise is to hash or pseudonymise the User-Name at the collector, keep the raw record in a short-retention store, and expose only aggregates to the detection layer. The witness is valuable, but it must be handled like evidence, not like exhaust.

## 中文

大家談 RADIUS 伺服器，通常把它當成守門人，但它同樣有價值的身分是「證人」。每一個 Access-Request、Access-Accept、Access-Reject 和 Accounting-Request，都是一句帶時間戳的陳述：誰嘗試上網、從哪一道門進來、成功與否。安全團隊稱這層為「認證遙測」（authentication telemetry）；當這些資料被送到 SIEM（安全資訊與事件管理系統）或資料湖之後，它就成為少數能把「身分」與「實體或邏輯網絡位置」扣連起來的來源之一。正因為有這個組合，某些偵測才可能做得成。

經典例子是把「不可能旅行者」模式套用到有線埠上。如果同一個使用者在三分鐘內先在甲大廈的交換器埠認證，然後又在乙大廈的埠認證，而兩地實際上相距很遠，這就是值得調查的訊號。RADIUS 計費記錄帶有 NAS-Identifier 與 NAS-Port-Id，即交換器與埠的名稱，加上時間戳，分析員就能重建移動路徑。完全不需要抓封包；AAA 日誌本身已經說明了故事。

另一種模式是撞庫或暴力破解偵測。同一個 User-Name 從許多不同 NAS 裝置湧出大量 Access-Reject，隨後出現一次 Access-Accept，就是憑證填充（credential stuffing）最終成功的典型特徵。反過來也很有用：某部 NAS 突然對大量不同使用者名稱產生高比例拒絕，可能代表 supplicant 設定錯誤，或裝置在拿舊憑證不斷重試。要分辨這兩種情況，需要只有認證流與計費流合起來才能提供的上下文。

還有裝置行為的角度。MAC Authentication Bypass 意味著裝置只靠 MAC 位址辨識，而 MAC 位址極易偽造，所以同一個 MAC 在短時間內從兩個不同交換器埠認證成功就很可疑。同樣地，一部裝置認證成功卻從未送出 Accounting-Start，或者送出 Start 卻從未送出 Stop，可能是流氓端點或被人為維持的連線。這些都不是入侵的鐵證，但一旦日誌集中起來，它們就是成本極低、訊號極強的啟發式規則。

工程上的告誡是：RADIUS 日誌既冗長又含敏感識別資料。使用者名稱、Calling-Station-Id（MAC 位址），有時還有隧道式 EAP 的內層身分，全都會寫進記錄。把它們送到 SIEM，就等於 SIEM 也持有個人資料，隨之而來的是保留期限與存取控制的責任。常見的折衷做法是在收集器上把 User-Name 雜湊或假名化，原始記錄只作短期保存，偵測層只看到彙總結果。證人很有價值，但必須像證據一樣處理，而不是當成廢氣。

## Key Takeaway

Once RADIUS authentication and accounting streams are centralised, they become a high-signal detection source that links identity to network location, provided personal data is pseudonymised at the collector.

## Related Concepts
- SIEM correlation
- Accounting session lifecycle

## Diagram
```mermaid
flowchart TD
    A[Access Request] --> B[RADIUS Server]
    B --> C[Access Accept]
    B --> D[Access Reject]
    B --> E[Accounting Request]
    C --> F[SIEM Data Lake]
    D --> F
    E --> F
    F --> G[Detection Signals]
```
