---
title: "2026-11-19 - Radius Server - Learning Point 75"
tags:
  - learning
  - radius-server
created: 2026-11-19
---

# The NAS-Facing Trust Boundary: Why the Shared Secret Is Not the Same as Trust

## English

RADIUS was designed in an era when the network device asking the question was assumed to be on your side. The shared secret authenticates the packet — it proves the sender knows a string — but it says nothing about whether that sender is trustworthy, correctly configured, or even the device you think it is. This distinction matters enormously in practice, because the NAS sits at the exact boundary between an untrusted access medium (a lobby, a Wi-Fi airwave, a switch port in a shared office) and your identity infrastructure. Everything the NAS tells RADIUS is attacker-influenced to some degree.

Consider the attributes a NAS supplies: Calling-Station-Id (the MAC address), NAS-Port-Id (which physical port), NAS-Identifier (which device), and in some designs the User-Name itself when a supplicant is doing MAC authentication bypass. A compromised or malicious endpoint can spoof its MAC address trivially, and a poorly configured switch may pass along a Calling-Station-Id that reflects what the endpoint claimed rather than what the switch observed. If your policy says "this MAC gets this VLAN," you have built a policy on a claim, not a fact. The shared secret guarantees the switch said it; it does not guarantee the switch was right.

This is why mature deployments treat the NAS as a semi-trusted sensor rather than an authority. The server should validate what it can — reject requests from unknown NAS IPs, check that the NAS-Identifier matches the configured client entry, and be suspicious of attributes that a given device model should never send. Where possible, push the observation point closer to the truth: use switch-observed MAC tables rather than endpoint-claimed values, and prefer port-based identity (NAS-Port-Id) over device-claimed identity when the two disagree.

There is also a configuration-hygiene dimension. A shared secret that is reused across many NAS devices collapses the trust boundary: any one compromised switch can now forge requests that look like they came from any other. Per-device secrets, rotated on a schedule, keep the blast radius small. The same logic applies to which attributes a client is allowed to send — a guest-VLAN switch has no business sending Filter-Id or Tunnel-Private-Group-Id, and a server that accepts them from such a device is trusting a claim it should ignore.

A useful mental model: the shared secret is a wax seal on an envelope, not a background check on the messenger. It tells you the envelope was not tampered with in transit and came from someone who holds the seal. It does not tell you the messenger read the address correctly, or that the messenger is who they claim. Design your policy so that a lying messenger produces a denial, not a privilege escalation.

## 中文

RADIUS 設計的那個年代，假設提出問題的網路裝置是站在你這一邊的。共享金鑰能認證封包——它證明寄件者知道某個字串——但它完全沒說寄件者是否可信、設定是否正確，甚至是不是你以為的那臺裝置。這個區別在實務上極為重要，因為 NAS 正好坐在不受信任的存取媒介（大堂、Wi-Fi 空氣、共享辦公室的交換器埠）與你的身分基礎設施之間的那條界線上。NAS 告訴 RADIUS 的每一件事，某種程度上都受攻擊者影響。

想想 NAS 提供的屬性：Calling-Station-Id（MAC 位址）、NAS-Port-Id（哪個實體埠）、NAS-Identifier（哪臺裝置），而在某些設計中，當使用者端做 MAC 認證繞行時，連 User-Name 本身也是。被入侵或惡意的端點可以輕易偽造 MAC 位址，而設定不良的交換器可能傳遞一個反映「端點自稱」而非「交換器實際觀察到」的 Calling-Station-Id。如果你的政策說「這個 MAC 拿這個 VLAN」，你就是把政策建立在一個宣稱上，而不是事實上。共享金鑰保證交換器說了那句話；它不保證交換器說對了。

這就是成熟部署把 NAS 當成半可信感測器、而非權威來源的原因。伺服器應該驗證它能驗證的：拒絕來自未知 NAS IP 的請求、檢查 NAS-Identifier 是否與設定的使用者端專案相符、對某型號裝置根本不該送出的屬性保持懷疑。可能的話，把觀察點推向更接近真相的地方：使用交換器觀察到的 MAC 表，而不是端點自稱的值；當兩者不一致時，優先採用埠本身的身分（NAS-Port-Id）而非裝置自稱的身分。

還有一個設定衛生的面向。共享金鑰若在許多 NAS 裝置間重複使用，就把信任邊界壓縮了：任何一臺被入侵的交換器，現在都能偽造出「看起來來自其他任何一臺」的請求。每臺裝置一把金鑰、定期輪換，能把爆炸半徑壓小。同樣的邏輯適用於「允許某個使用者端送哪些屬性」——訪客 VLAN 的交換器沒有理由送 Filter-Id 或 Tunnel-Private-Group-Id，而伺服器若接受這類裝置送來的這些屬性，就是在信任一個它應該忽略的宣稱。

一個好用的心智模型：共享金鑰是信封上的火漆印，不是對信差的背景調查。它告訴你信封在傳遞中沒被動過手腳，而且來自持有印章的人。它沒告訴你信差把地址讀對了，也沒告訴你信差就是他所宣稱的人。設計你的政策，讓一個說謊的信差只會導致拒絕，而不是許可權提升。

## Key Takeaway

The shared secret proves a NAS knows the key, not that the NAS is telling the truth — so validate and distrust NAS-supplied attributes like Calling-Station-Id rather than building policy on endpoint claims.

## Related Concepts
- MAC authentication bypass and profiling
- Attribute filtering and reply sanitisation

## Diagram
```mermaid
flowchart TD
    A[Untrusted Endpoint] --> B[Access Medium]
    B --> C[NAS Switch Port]
    C --> D[Attacker Influenced Attributes]
    D --> E[Shared Secret Check]
    E --> F[Sender Known Not Trusted]
    F --> G[Validate NAS Identity]
    G --> H[Policy On Observed Facts]
```
