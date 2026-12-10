---
title: "2026-12-10 - Radius Server - Learning Point 137"
tags:
  - learning
  - radius-server
created: 2026-12-10
---

# The Access-Reject Is Not a Dead End: Rejection Codes and What They Teach the User

## English

Most people think of Access-Reject as a flat no. In reality the protocol gives the server several ways to be more specific, and the NAS has several ways to be more helpful, and the gap between them is where most help-desk tickets are born. The first thing to understand is that RADIUS itself has no field for a machine-readable error code. The server can only attach a Reply-Message attribute, which is a free-text string intended for human display, and the NAS decides whether and how to show it. Many switches and wireless controllers simply discard it, which is why a user who typed the wrong password and a user whose account expired often see the identical message.

The second layer is EAP. When the outer method is PEAP or TTLS, the actual rejection happens inside the TLS tunnel, and the EAP-Failure packet carries no arbitrary text at all. The supplicant (the client software on the device) may render a generic message, and the server's carefully worded Reply-Message never reaches the user because it was never inside the tunnel in the first place. This is a structural limitation, not a configuration mistake.

Some vendors work around this with a Vendor-Specific Attribute that carries a numeric reason code the NAS understands, and some NAS platforms map that code to a localised splash page. Others use the Redirect or URL attributes in a WebAuth scenario so the user is bounced to a captive portal that can explain the problem properly. The practical lesson is that the rejection reason is a design decision that spans the server, the NAS, and the supplicant, and if any one of the three drops the information, the user gets a shrug.

From an operations standpoint, the useful move is to log the reason server-side with a correlation identifier, and to make sure the identifier appears somewhere the user can quote. A short code printed on a captive portal page, or a timestamp precise enough to find the session in the log, turns an unhelpful reject into a diagnosable event. Rejection is not the end of the conversation; it is the beginning of the support conversation, and the protocol gives you just enough room to make that conversation possible if you plan for it.

## 中文

大部分人以為 Access-Reject 就係一句「唔得」。實際上，協議俾伺服器幾種方法講得更具體，而 NAS 又有幾種方法表達得更友善，兩者之間嘅落差就係大部分 help-desk 工單嘅源頭。首先要明白，RADIUS 本身冇一個欄位放機器可讀嘅錯誤碼。伺服器只可以附上 Reply-Message 屬性，呢個係一段自由文字，原意係俾人睇，而 NAS 決定要唔要顯示、點樣顯示。好多交換機同無線控制器索性丟棄佢，所以打錯密碼嘅使用者同帳戶過期嘅使用者，往往見到一模一樣嘅訊息。

第二層係 EAP。當外層方法係 PEAP 或 TTLS，真正嘅拒絕係喺 TLS 隧道入面發生，而 EAP-Failure 封包完全冇任意文字。supplicant（裝置上嘅客戶端軟體）可能只顯示一句通用訊息，而伺服器精心撰寫嘅 Reply-Message 根本冇入過隧道，所以永遠去唔到使用者眼前。呢個係結構性限制，唔係設定錯誤。

有啲廠商會用 Vendor-Specific Attribute 帶一個數字原因碼，等 NAS 識得解讀，再對映到本地化嘅提示頁。亦有啲喺 WebAuth 場景用 Redirect 或 URL 屬性，將使用者彈去 captive portal 好好解釋。實際嘅教訓係：拒絕原因係一個橫跨伺服器、NAS 同 supplicant 嘅設計決定，三者任何一個漏咗資訊，使用者就只會見到一頭霧水。

從運維角度，有用嘅做法係喺伺服器端記錄原因，同時附一個關聯識別碼，並且確保呢個識別碼出現喺使用者可以引用嘅地方。例如 captive portal 頁面印一個短碼，或者一個夠精確嘅時間戳，令你可以在日誌中搵返嗰個 session，就可以將一個無用嘅 reject 變成可診斷嘅事件。拒絕唔係對話嘅終點，而係支援對話嘅起點；只要你預先規劃，協議其實留咗剛剛夠嘅空間俾你做到呢件事。

## Key Takeaway

An Access-Reject carries almost no machine-readable detail, so making rejection messages useful is a design problem spanning server, NAS, and supplicant, not a protocol feature you can just switch on.

## Related Concepts
- Reply-Message attribute
- EAP-Failure semantics

## Diagram
```mermaid
flowchart TD
    A[User Attempts Login] --> B[Radius Server Decides]
    B --> C[Access Reject]
    C --> D[Reply Message Text]
    C --> E[EAP Failure Inside Tunnel]
    D --> F[Nas Shows Or Drops Message]
    E --> G[Supplicant Shows Generic Error]
    F --> H[User Sees Result]
    G --> H
    H --> I[Help Desk Ticket]
```
