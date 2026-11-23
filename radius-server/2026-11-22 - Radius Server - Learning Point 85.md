---
title: "2026-11-22 - Radius Server - Learning Point 85"
tags:
  - learning
  - radius-server
created: 2026-11-22
---

# The Long Tail of Vendor Behaviour: Conformance Testing a RADIUS Reply

## English

The RADIUS specification defines a small set of packet codes and a dictionary of standard attributes, but it deliberately leaves much of the behaviour to the implementer. What a NAS does with an Access-Accept that carries an unrecognised attribute, how it reacts to a reply with a missing Message-Authenticator, whether it honours a Session-Timeout of zero, and what it does when two VLAN-related attributes conflict are all questions the RFCs answer only partially or not at all. The result is a long tail of vendor-specific behaviour that a RADIUS deployment must discover empirically rather than assume.

Consider a simple case: a server sends an Access-Accept with a Session-Timeout attribute set to 3600. RFC 2865 describes this as a suggested maximum session duration, after which the NAS should terminate the session. Some NASes count the timer from the moment the reply is received; others count from the moment the port came up. Some treat a value of zero as 'no timeout'; others treat it as 'terminate immediately'. A policy that works perfectly on one vendor's switch can produce sessions that never expire, or expire instantly, on another. The attribute is standard; the interpretation is not.

Unrecognised attributes are another fault line. The protocol says a NAS should ignore attributes it does not understand, and most do — but 'ignore' can mean 'skip silently' or 'skip and log a warning' or, in a few unfortunate cases, 'reject the whole reply'. When you introduce a new vendor-specific attribute into your replies, you are implicitly testing every NAS in your estate against its handling of the unknown. A staged rollout — sending the new attribute to a small pilot group first — is the only reliable way to find the ones that misbehave.

Authentication-related edge cases are even sharper. The Message-Authenticator attribute protects against certain forgery attacks, and modern servers include it on replies, but older NASes may not verify it, and a few may reject replies that contain attributes they consider unexpected in a given context. Similarly, the Response Authenticator is computed over the entire reply including the Request Authenticator, so any middlebox that rewrites a reply must recompute it correctly; a proxy that gets this wrong produces replies that some NASes accept and others silently discard.

The practical discipline is conformance testing: build a small lab or a synthetic test harness that exercises your reply policies against each NAS model you deploy, and record the observed behaviour. Test negative cases — a reply missing an expected attribute, a reply with a duplicate attribute, a reply with a deliberately malformed length — because those are the cases that reveal how a device fails. The protocol gives you a vocabulary; the devices give you a dialect, and you have to learn each one.

## 中文

RADIUS 規範定義了一小組封包碼與一個標準屬性字典，但它刻意把許多行為留給實作者決定。一部 NAS 收到帶有無法辨識屬性的 Access-Accept 會怎麼做、收到缺少 Message-Authenticator 的回覆會如何反應、會不會理會 Session-Timeout 為零、當兩個與 VLAN 相關的屬性互相衝突時又會怎樣——這些問題，RFC 只部分回答，或完全沒有回答。結果就是一條廠商特定行為的長尾，RADIUS 部署必須以實證方式去發現，而不能假設。

考慮一個簡單情況：伺服器送出一個 Access-Accept，其中 Session-Timeout 設為 3600。RFC 2865 把它描述為建議的最長工作階段時長，之後 NAS 應終止該工作階段。有些 NAS 從收到回覆的一刻開始計時；有些從埠口啟動的一刻開始計時。有些把零值視為「不設逾時」；有些視為「立即終止」。一個在某廠商交換器上運作完美的政策，在另一部上可能產生永不過期、或立即過期的工作階段。屬性是標準的；解讀卻不是。

無法辨識的屬性是另一條斷層線。協議說 NAS 應忽略它不理解的屬性，而大多數也確實如此——但「忽略」可以是指「靜靜跳過」，也可以是指「跳過並記錄警告」，或在少數不幸情況下指「拒絕整個回覆」。當你在回覆中引入一個新的廠商特定屬性時，你其實是在對你環境中每一部 NAS 隱含地測試它對未知項目的處理。分階段推出——先把新屬性送給一小組先導使用者——是找出那些行為異常者的唯一可靠方法。

與認證相關的邊緣情況更為尖銳。Message-Authenticator 屬性可防範某些偽造攻擊，現代伺服器會在回覆中包含它，但較舊的 NAS 可能不驗證它，少數甚至可能拒絕在特定情境下含有它認為意外之屬性的回覆。同樣地，Response Authenticator 是對整個回覆（包括 Request Authenticator）計算的，所以任何改寫回覆的中間盒都必須正確地重新計算；一個做錯的代理會產生某些 NAS 接受、另一些卻靜靜丟棄的回覆。

實際的紀律是符合性測試：建立一個小型實驗室或合成測試框架，讓你針對所部署的每一款 NAS 模型去演練你的回覆政策，並記錄觀察到的行為。測試反面個案——缺少預期屬性的回覆、含有重複屬性的回覆、故意含有畸形長度的回覆——因為正是這些個案揭示一部設備如何失敗。協議給你一套詞彙；設備給你一種方言，而每一種你都得學會。

## Key Takeaway

RADIUS standardises the vocabulary but not the interpretation, so conformance-test every NAS model against your reply policies, including negative and malformed cases, before trusting a rollout.

## Related Concepts
- The NAS Is the Judge, RADIUS Only Advises
- Testing a RADIUS Deployment

## Diagram
```mermaid
flowchart TD
    A[Radius Server Sends Access Accept] --> B[NAS Receives Reply]
    B --> C[Interprets Standard Attributes]
    B --> D[Handles Unrecognized Attributes]
    C --> E[Session Timeout Behavior Varies]
    D --> F[Ignore Skip Log Or Reject]
    E --> G[Vendor Specific Outcomes]
    F --> G
    G --> H[Staged Pilot Rollout Discovers Behavior]
```
