---
title: "2026-11-23 - HSM - Learning Point 87"
tags:
  - learning
  - hsm
created: 2026-11-23
---

# The HSM as a Clock-Bound Machine: Expiry, Monotonicity, and Why Time Is a Security Control

## English

Many HSM policies are written in terms of time: this key may only sign between 09:00 and 17:00; this certificate must not be issued with a validity longer than one year; this session must be terminated after fifteen minutes of idle. To enforce any of these, the HSM needs a trustworthy notion of time. That is harder than it sounds, because a device whose whole purpose is to be sealed and unattended cannot simply trust the host's clock. If the host could set the time, an attacker who compromises the host could roll the clock back and use an expired key forever. So HSMs typically maintain their own real-time clock with a battery, and treat the host's time as an unverified hint that can be used for logging but not for policy decisions.

Even with an internal clock, time inside a vault is not the same as time outside it. The HSM may be powered off for weeks; when it comes back, its clock may have drifted. Some modules refuse to perform time-sensitive operations until an administrator with the right role explicitly sets the time after a power-on, and that time-setting is itself an audited event. Others use a monotonic counter — a value that only ever increases and is stored durably — so that even if the wall-clock time is uncertain, the module can still guarantee that 'this key has been used at most N times' or 'this token was issued after that one'. This is why rate-limited signing keys work at all: the limit is enforced against a counter that survives reboots, not against a clock that can be nudged.

The practical consequence is that time becomes a security control, and controls fail in interesting ways. Consider a code-signing key with a policy that it may only be used during a maintenance window. If the HSM's clock drifts by an hour because the battery is dying, the window silently shifts, and signatures that should have been refused are accepted. If the clock jumps forward after a power event, keys that should still be valid may be marked expired, breaking a release pipeline at the worst moment. Good operators treat clock health as a monitored signal: they check drift against a trusted time source, they alert on unexpected jumps, and they log every time-setting operation with the identity of the administrator who performed it.

There is also an interaction with certificate lifetimes and revocation. A signature's validity is judged by verifiers against the time embedded in the signature and the certificate's validity period, not against the HSM's clock at verification time. So an HSM that signs with a key whose certificate has expired produces a signature that some verifiers will reject even though the HSM happily produced it. This is why HSMs are often paired with a timestamping authority: the HSM signs the payload, a trusted timestamp service signs the hash and time, and the pair together proves 'this was signed while the certificate was valid'. The HSM's clock is a policy input; the timestamp is the evidence.

Finally, time inside an HSM is a reminder that the vault is a physical object with a battery, a crystal, and a firmware state machine, not an abstract service. When you design around an HSM, ask: what happens if its clock is wrong? What happens if it cannot reach a time source? What happens if the battery dies during a long holiday weekend? The answers should be written into the runbook, because in a sealed device you cannot simply log in and run `date` to fix it — every correction is a ceremony, and every ceremony leaves a mark in the audit log.

## 中文

許多 HSM 政策以時間表述：這把金鑰只可在 09:00 至 17:00 之間簽署；這張憑證的有效期不得超過一年；這個工作階段閒置十五分鐘後必須終止。要執行其中任何一項，HSM 需要一個可信的時間概念。這比聽起來困難，因為一個以密封、無人值守為目的的裝置，不能簡單信任主機的時鐘。若主機能設定時間，攻陷主機的攻擊者便可把時鐘回撥，永久使用已過期的金鑰。因此 HSM 通常自帶由電池供電的即時時鐘，並把主機時間視為未經驗證的提示——可用於記錄，但不可用於政策決策。

即使有內部時鐘，保險庫內的時間也與外部不同。HSM 可能斷電數週，重新通電時時鐘可能已漂移。有些模組在開機後，要求具備適當角色的管理員明確設定時間之前，拒絕執行對時間敏感的操作，而設定時間本身也是受稽核的事件。另一些模組使用單調計數器——一個只會增加並持久儲存的值——因此即使牆鐘時間不確定，模組仍能保證「此金鑰最多被使用 N 次」或「此權杖在那個權杖之後簽發」。這正是限速簽署金鑰得以運作的原因：限制是針對能跨越重啟的計數器執行，而非針對可被推動的時鐘。

實際後果是時間成為一種安全控制，而控制會以有趣的方式失效。設想一把程式碼簽署金鑰，政策規定只可在維護窗口內使用。若 HSM 時鐘因電池老化而漂移一小時，窗口便悄然移動，本應被拒絕的簽章被接受。若電源事件後時鐘向前跳躍，本應仍有效的金鑰可能被標記為過期，在最糟的時刻破壞發佈流程。優秀的營運者把時鐘健康視為受監控的訊號：對照可信時間源檢查漂移、對異常跳躍發出警報，並記錄每一次設定時間的操作及執行者身分。

時間亦與憑證有效期及撤銷互動。簽章的有效性由驗證者依據簽章內嵌的時間與憑證有效期判斷，而非依據驗證時 HSM 的時鐘。因此，若 HSM 以憑證已過期的金鑰簽署，會產生一個部分驗證者會拒絕的簽章，儘管 HSM 樂意產生它。這就是 HSM 常與時間戳機構配對的原因：HSM 簽署載荷，受信任的時間戳服務簽署雜湊與時間，兩者合起來證明「此物在憑證仍有效時被簽署」。HSM 的時鐘是政策輸入；時間戳才是證據。

最後，HSM 內的時間提醒我們：保險庫是有電池、晶體與韌體狀態機的物理物件，而非抽象服務。圍繞 HSM 設計時要問：若它的時鐘錯了會怎樣？若它無法連上時間源會怎樣？若電池在長假期間耗盡會怎樣？答案應寫進操作手冊，因為在密封裝置中你不能簡單登入執行 `date` 來修正——每次校正都是一場儀式，而每場儀式都會在稽核日誌留下痕跡。

## Key Takeaway

Time inside an HSM is enforced by a battery-backed clock and monotonic counters, so clock drift and time-setting ceremonies are security events, not housekeeping.

## Related Concepts
- Monotonic counters
- Audit logging

## Diagram
```mermaid
flowchart TD
    A[Policy Needs Time] --> B[Internal Battery Clock]
    A --> C[Monotonic Counter]
    B --> D[Host Clock Untrusted]
    D --> E[Time Set Audited]
    C --> F[Count Survives Reboot]
    B --> G[Drift Risk]
    E --> H[Time Sensitive Ops]
    F --> H
    G --> H
```
