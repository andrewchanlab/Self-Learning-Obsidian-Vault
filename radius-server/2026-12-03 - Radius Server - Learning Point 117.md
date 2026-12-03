---
title: "2026-12-03 - Radius Server - Learning Point 117"
tags:
  - learning
  - radius-server
created: 2026-12-03
---

# The Reply-Message Is a Whisper, Not a Shout: What the User Actually Sees After a Reject

## English

When a RADIUS server sends Access-Reject, it often includes a Reply-Message attribute — a short string like 「Password expired」 or 「Account locked」. That string is the entire visible output of a failed login for most users, and yet its journey from server to eyeball is one of the least examined parts of the protocol. The server writes it; the NAS receives it; the NAS decides whether to display it, log it, translate it, or discard it entirely. There is no standard mechanism that forces the NAS to show anything, and many enterprise switches and wireless controllers simply do not.

This matters because operators frequently put sensitive text in Reply-Message during debugging — 「User bob not found in LDAP」, 「MFA token invalid」, 「Wrong realm suffix」 — and then forget to remove it. If the NAS does surface it (some captive portals and VPN concentrators do), the message becomes an oracle: an attacker can enumerate valid usernames by watching which rejections mention 「not found」 versus 「wrong password」. The safe pattern is to keep Reply-Message generic in production (「Authentication failed」) and put the diagnostic detail in the server's own logs, keyed by the same Session-Id or a request identifier.

A related trap is internationalisation and encoding. Reply-Message is defined as a string attribute with no mandated character set; in practice most deployments assume UTF-8, but some NASes assume Latin-1 or truncate at 253 bytes. A message containing a Chinese character or an emoji can arrive as mojibake, or be silently dropped by a NAS that only handles ASCII. If the message is user-facing, it should be plain ASCII with no formatting, or the operator should verify the NAS's handling explicitly rather than assume.

There is also a security nuance: Reply-Message is sent in the clear inside the RADIUS packet. It is not encrypted by the shared secret (only the User-Password and a few other attributes are). Anyone who can observe RADIUS traffic — a mirrored port, a compromised switch, a misconfigured proxy — can read every Reply-Message. This is fine for 「Authentication failed」 and terrible for 「Your temporary password is XYZ123」, which some legacy systems still do. Treat the field as public.

## 中文

當 RADIUS 伺服器送出 Access-Reject，通常會附帶一個 Reply-Message 屬性——一段短字串，例如「Password expired」或「Account locked」。對大多數使用者而言，這段字串就是登入失敗時唯一看得到的輸出，但它從伺服器走到眼睛的這段旅程，卻是整個協定中最少被檢視的部分之一。伺服器寫下它；NAS 收到它；然後 NAS 決定要顯示、記錄、翻譯，還是完全丟棄。沒有任何標準機制強制 NAS 一定要顯示任何東西，而許多企業交換器和無線控制器根本就不顯示。

這件事之所以重要，是因為維運人員在除錯時經常在 Reply-Message 裡塞入敏感文字——「User bob not found in LDAP」、「MFA token invalid」、「Wrong realm suffix」——然後忘了拿掉。如果 NAS 真的把它顯示出來（有些 captive portal 和 VPN 集中器會），這段訊息就變成一個 oracle：攻擊者可以藉由觀察哪些拒絕訊息寫「not found」、哪些寫「wrong password」，來列舉出有效使用者名稱。安全的做法是在生產環境把 Reply-Message 保持籠統（「Authentication failed」），並把診斷細節放進伺服器自己的日誌，用同一個 Session-Id 或請求識別碼串起來。

另一個相關的陷阱是國際化與編碼。Reply-Message 被定義為字串屬性，並沒有強制規定字元集；實務上大多數部署假設是 UTF-8，但有些 NAS 假設是 Latin-1，或在 253 位元組處截斷。一段含有中文字或表情符號的訊息，可能變成亂碼送達，或被只處理 ASCII 的 NAS 靜默丟棄。如果這段訊息是給使用者看的，就應該用純 ASCII、不含任何格式，否則維運者應明確驗證 NAS 的處理方式，而不是憑假設。

還有一層安全細節：Reply-Message 在 RADIUS 封包裡是明文傳送的，它並沒有被共享密鑰加密（只有 User-Password 和少數幾個屬性有加密）。任何能觀察 RADIUS 流量的人——鏡像埠、被入侵的交換器、設定錯誤的代理——都能讀到每一個 Reply-Message。對「Authentication failed」來說這沒問題，但對「Your temporary password is XYZ123」這種舊系統還在用的做法就非常糟糕。請把這個欄位當成公開資訊來對待。

## Key Takeaway

Reply-Message is unencrypted, optional, and NAS-dependent — treat it as a public, generic sentence, and keep all diagnostic detail in server-side logs.

## Related Concepts
- Access-Reject handling on the NAS
- Username enumeration risk

## Diagram
```mermaid
flowchart TD
    A[Radius Server Builds Access Reject] --> B[Adds Reply Message Text]
    B --> C[Text Sent To NAS]
    C --> D[NAS Decides Display Log Translate Or Drop]
    D --> E[User Sees Message Or Generic Failure]
    E --> F[Verbose Text Leaks Username Oracle]
    F --> G[Fix Use Generic ASCII Message]
    G --> H[Keep Details In Server Logs]
```
