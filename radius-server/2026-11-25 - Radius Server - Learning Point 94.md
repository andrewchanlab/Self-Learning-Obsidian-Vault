---
title: "2026-11-25 - Radius Server - Learning Point 94"
tags:
  - learning
  - radius-server
created: 2026-11-25
---

# The Reply Is Not the End: What the NAS Does With an Access-Accept and Why It Sometimes Does Nothing

## English

There is a persistent misconception that an Access-Accept means the user is on the network. It does not. An Access-Accept is a message from the RADIUS server to the NAS saying 'I have authenticated this request and here are some attributes you may use.' What the NAS actually does with those attributes — and whether it does anything at all — is a separate decision made by a piece of software on the switch or access point that nobody in the RADIUS team controls. This gap between advice and enforcement is where a large share of real-world login failures live.

The most common version is silent attribute rejection. The server sends back a Tunnel-Private-Group-Id of 42, but the NAS has no VLAN 42 configured, or its vendor dictionary expects the attribute in a different format, or the port profile does not permit dynamic VLAN changes. The NAS is under no obligation to tell the server this. It may simply accept the authentication, place the user in a default VLAN, and never log a warning. The user is 'logged in' and 'on the wrong network', and both the RADIUS logs and the user's screen look fine.

A second version is attribute precedence. A NAS may have a locally configured VLAN on the port that overrides whatever RADIUS says, or a policy that ignores RADIUS-assigned ACLs when the port is in a particular mode. This is often deliberate — network teams use it to prevent RADIUS from accidentally moving a critical port — but it means the RADIUS server is not the source of truth for the final state. The only reliable way to know what happened is to look at the NAS's own session table, not the RADIUS log.

A third version is partial application. A NAS might apply the VLAN but fail to apply the ACL, or apply the ACL but not the session timeout, because one of the attributes was malformed or unsupported. The user gets in, but with a different security posture than the server intended. Because RADIUS has no acknowledgement for reply attributes — the Access-Accept is fire-and-forget from the server's perspective — there is no protocol-level way for the server to detect that its instructions were only half followed. What the server can do is push: FreeRADIUS ships a `coa` virtual host and an `originate-coa` site, so it can originate CoA-Request or Disconnect-Request messages toward the NAS, and the NAS can send a CoA-Request back to ask the server to re-evaluate a live session. Note also that the rlm_coa module was removed in FreeRADIUS 3 — CoA handling in 3.x lives in the server core and the `coa` virtual host.

The practical response is to instrument the enforcement side. Read the NAS's session table for a sample of users and compare it to what the RADIUS server intended to send. Check the NAS vendor's documentation for which attributes it honours and in what format. Where possible, use a CoA-Request or a Disconnect-Request to force a re-evaluation when you change policy, rather than assuming the next login will pick it up. The terminology matters: CoA and Disconnect are request types in RFC 5176 (CoA-Request, Disconnect-Request); Disconnect-Message is an attribute that can appear inside a Disconnect-Request, not an operation in its own right. And when a user reports 'I can't get on the network' but RADIUS shows an Access-Accept, resist the urge to blame the credentials — the answer is almost always on the NAS side, in the half of the conversation that RADIUS never sees.

## 中文

有一個揮之不去的誤解：Access-Accept 代表使用者已經在網路上了。其實不然。Access-Accept 只是 RADIUS 伺服器對 NAS 說的一句訊息：「我已經認證了這個請求，這裡有一些屬性你可以使用。」NAS 實際上怎麼用這些屬性——以及它到底有沒有用——是交換器或無線基地臺上某個軟體所做的獨立決定，而那個軟體不歸 RADIUS 團隊管。這個「建議」與「執行」之間的落差，正是現實世界中大量登入失敗的所在。

最常見的版本是屬性被默默拒絕。伺服器回傳 Tunnel-Private-Group-Id 為 42，但 NAS 上根本沒設定 VLAN 42，或者它的廠商字典期待不同格式的屬性，或者該 port profile 不允許動態 VLAN 變更。NAS 沒有義務告訴伺服器這件事。它可能就這樣接受認證、把使用者丟進預設 VLAN、完全不記任何警告。使用者「登入了」，卻「在錯誤的網路上」，而 RADIUS 日誌與使用者螢幕看起來都一切正常。

第二個版本是屬性優先順序。NAS 可能在該 port 上有本機設定的 VLAN，會覆蓋 RADIUS 所說的內容；或者有一條政策，當 port 處於某種模式時就忽略 RADIUS 指派的 ACL。這通常是刻意的——網路團隊用它來防止 RADIUS 不小心搬動關鍵 port——但這意味著 RADIUS 伺服器並不是最終狀態的真實來源。唯一可靠知道發生甚麼事的方法，是去看 NAS 自己的 session table，而不是 RADIUS 日誌。

第三個版本是部分套用。NAS 可能套用了 VLAN 卻沒套用 ACL，或套用了 ACL 卻沒套用 session timeout，因為其中一個屬性格式錯誤或不受支援。使用者進得去，但安全狀態與伺服器原本的意圖不同。由於 RADIUS 對回覆屬性冇任何確認機制——從伺服器嘅角度睇，Access-Accept 係射後不理——伺服器根本無法喺協定層面偵測到佢嘅指示只被執行咗一半。但伺服器可以主動出手：FreeRADIUS 出廠附有 `coa` virtual host 同 `originate-coa` site，可以主動向 NAS 發出 CoA-Request 或 Disconnect-Request，而 NAS 亦可以發 CoA-Request 返嚟，要求伺服器對一個進行中嘅 session 重新評估。另外要留意 rlm_coa 模組喺 FreeRADIUS 3 已經移除——3.x 嘅 CoA 處理住喺伺服器核心同 `coa` virtual host。

實務上的回應，是在執行端加裝可觀測性。抽樣讀取 NAS 的 session table，與 RADIUS 伺服器原本打算送出的內容比對。查閱 NAS 廠商檔案，確認它支援哪些屬性、以甚麼格式。情況允許時，變更政策後用 CoA-Request 或 Disconnect-Request 強制重新評估，而唔係假設下次登入就會套用。用詞好重要：CoA 同 Disconnect 係 RFC 5176 定義嘅請求型別（CoA-Request、Disconnect-Request）；Disconnect-Message 係可以出現喺 Disconnect-Request 入面嘅一個屬性，本身唔係一個操作。而當使用者回報「我連不上網路」、但 RADIUS 顯示 Access-Accept 時，別急著怪帳密——答案幾乎總是在 NAS 那一側，在 RADIUS 永遠看不到的那半段對話裡。

## Key Takeaway

Access-Accept is advice, not enforcement: the NAS decides whether to honour reply attributes, and the only way to know what really happened is to inspect the NAS session table, not the RADIUS log.

## Related Concepts
- VLAN assignment via Tunnel-Private-Group-Id
- CoA to force re-evaluation

## Diagram
```mermaid
flowchart TD
    A[Client Sends Request] --> B[RADIUS Server]
    B --> C[Access Accept With Attributes]
    C --> D[NAS Software Policy]
    D --> E[Silent Attribute Rejection]
    D --> F[Attribute Precedence Override]
    D --> G[Partial Application]
    E --> H[User On Wrong Network]
    F --> H
    G --> H
```
