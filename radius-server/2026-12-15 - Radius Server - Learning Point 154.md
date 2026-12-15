---
title: "2026-12-15 - Radius Server - Learning Point 154"
tags:
  - learning
  - radius-server
created: 2026-12-15
---

# Naming and Identity Hygiene: How RADIUS Turns Messy Human Input into a Stable Key

## English

Every RADIUS decision ultimately hangs on a lookup key, and that key is almost always derived from the User-Name attribute. The awkward truth is that User-Name arrives as whatever the user typed, or whatever the supplicant was configured to send, and that string is not clean. It may be an email address, a bare username, a domain-qualified name in down-level form, a certificate subject, a MAC address in one of several dash or colon conventions, or a machine account with a trailing dollar sign. Two devices connecting to the same account can present three different spellings, and a single misspelt character turns a valid login into an Access-Reject.

This is why serious deployments treat identity normalisation as a first-class step rather than an afterthought. Normalisation means deciding, before any lookup happens, exactly what canonical form the identity should take: lowercasing, trimming whitespace, splitting the realm from the local part at the last at-sign, converting between domain styles, stripping or adding a machine-account suffix, and deciding whether a MAC address should be stored as colon-separated lowercase. The goal is that all the many ways of saying 「the same person」 collapse into one key that the identity backend can actually match. Without this, the same human being appears as several distinct accounts, and policies keyed on group membership or session counts start behaving erratically.

Normalisation also interacts with the realm, and the realm is doing double duty. In a routing sense it tells the server which organisation or policy domain a request belongs to, and in a privacy sense it is often the only part of the identity that is visible in the clear when the inner identity is hidden inside a TLS tunnel. If normalisation rewrites the realm, it can change routing; if it rewrites the local part, it can change which account is matched. The order matters: routing decisions should generally be made on the realm as received, and only afterwards should the identity be canonicalised for the lookup. Reversing that order creates a class of bug where a user is routed to the wrong backend because their username happened to contain an at-sign.

A related discipline is deciding what the server is allowed to *add* to an identity. Some deployments append a realm to unqualified names, some strip a realm to force local authentication, and some reject anything that does not already carry a known realm. Each of these is a policy statement about ambiguity, and each has a security consequence: appending a realm to a bare username means an attacker who knows only 「alice」 can reach the same account as someone who knows 「alice@example.org」. Being explicit about the fallback path — and about whether an unknown realm is rejected or treated as local — closes a surprisingly common hole.

Finally, remember that the identity the server authenticates and the identity it records are not always the same string. A common pattern is to authenticate against one canonical form and to write the accounting and audit records under another, more readable form. That is fine, but it must be deliberate and documented, because the moment someone tries to correlate a login event with an accounting session or an asset inventory entry, they will be joining on that key. Good identity hygiene is therefore less about elegance and more about making sure that every system in the chain agrees on what the key is, and that the agreement is written down.

## 中文

每一個 RADIUS 決策最終都掛在一個查詢鍵上，而這個鍵幾乎總是從 User-Name 屬性衍生出來。尷尬的事實是：User-Name 送來的就是使用者打進去的字，或者申請端被設定成送出的字，而這個字串並不乾淨。它可能是電子郵件地址、單純的使用者名稱、以舊式域名格式書寫的完整名稱、憑證主體名稱、用不同連字號或冒號慣例書寫的 MAC 位址，或者是一個帶結尾美元符號的機器帳戶。同一組帳號從兩部裝置連線，可能呈現出三種不同拼法；而一個拼錯的字母，就會讓一次合法登入變成 Access-Reject。

這就是為何認真的部署會把身分正規化（identity normalisation）當成第一等步驟，而非事後補救。正規化意味著在任何查詢發生之前，就先決定身分該長成什麼標準形態：轉成小寫、去掉空白、在最後一個 @ 符號處把領域（realm）與本地部分切開、在域名格式之間轉換、剝除或補上機器帳戶字尾，以及決定 MAC 位址應否統一存成冒號分隔的小寫形式。目標是讓「同一個人」的許多種說法收斂成同一個鍵，使身分後端真的能比對成功。做不到這一點，同一個人就會以多個不同帳戶出現，而以群組成員資格或工作階段數量為依據的政策也會開始行為異常。

正規化也會與領域互相牽動，而領域其實身兼兩職。在路由意義上，它告訴伺服器這個請求屬於哪個組織或哪個政策域；在隱私意義上，當內層身分被藏在 TLS 隧道裡時，領域往往是唯一以明文可見的部分。如果正規化改寫了領域，就可能改變路由；如果改寫了本地部分，就可能改變比對到的帳戶。順序很重要：路由決策一般應根據「收到的」領域來做，之後才把身分正規化以供查詢。把順序倒過來，就會產生一整類錯誤——某位使用者只因為名稱裡剛好含有 @ 符號，就被路由到錯誤的後端。

另一項相關紀律，是決定伺服器被允許對身分「加上」什麼。有些部署會替沒有領域的名稱補上領域，有些會剝掉領域以強制本地認證，有些則直接拒絕任何未帶已知領域的名稱。每一種都是關於「模糊情況如何處理」的政策宣告，也各有安全後果：替裸名補上領域，意味著只知道「alice」的攻擊者，就能到達與知道「alice@example.org」的人相同的帳戶。把回退路徑講清楚——以及講清楚未知領域是要拒絕還是視為本地——可以堵住一個出奇常見的漏洞。

最後要記住：伺服器「用來認證」的身分，與它「記錄下來」的身分，不一定是同一個字串。常見做法是拿某一種正規形態去認證，卻以另一種更易讀的形態寫入計費與稽核紀錄。這樣做沒有問題，但必須是刻意且寫成檔案的，因為一旦有人想把登入事件與計費工作階段或資產清冊的條目對應起來，他們就是在用那個鍵做關聯。因此，良好的身分衛生與其說是追求優雅，不如說是確保鏈上每個系統都同意「鍵是什麼」，並且把這個共識白紙黑字寫下來。

## Key Takeaway

Identity normalisation is a policy decision made before any lookup, not a cosmetic cleanup — it determines which account is matched, how routing behaves, and whether the audit trail can later be joined back together.

## Related Concepts
- Realm splitting and routing order
- Canonical key design for audit correlation

## Diagram
```mermaid
flowchart TD
    A[Raw User Name] --> B[Normalise Identity]
    B --> C[Canonical Key]
    C --> D[Realm Split]
    D --> E[Backend Lookup]
    E --> F[Policy Decision]
    F --> G[Access Accept]
    F --> H[Access Reject]
```
