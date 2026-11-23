---
title: "2026-11-19 - HSM - Learning Point 75"
tags:
  - learning
  - hsm
created: 2026-11-19
---

# The HSM's Tamper Battery: What Happens Before, During, and After a Physical Attack

## English

Tamper response is often described as 'the HSM zeroises itself when opened'. In reality it is a small state machine with a battery, a sensor mesh, and a volatile-vs-nonvolatile memory split that determines whether the response actually works. Understanding the timing is what separates a real tamper boundary from a marketing claim.

The first thing to know is that the response must be faster than the attacker. Cryptographic keys live in SRAM or in battery-backed RAM precisely because clearing them is fast and irreversible — a few microseconds of overwriting is enough. Keys stored in flash cannot be erased quickly enough to beat an attacker who has already drilled the enclosure, so a well-designed HSM either keeps key material only in volatile memory or maintains an active erase path that fires on the first sensor trip. This is why the internal battery is a security component, not a convenience: if it dies, the volatile keys are gone by design, and the device is bricked until re-provisioned.

Second, there is a distinction between the detection layer and the response layer. The sensor mesh — a fine grid of conductive traces on the enclosure, often with randomised routing and a tamper-evident coating — detects penetration, temperature excursions, voltage glitches, and sometimes light or X-rays. Detection alone does nothing; it must be wired to a circuit that cuts power to the key memory and, ideally, triggers an irreversible hardware lockout. Some designs also use a chemical or mechanical fuse so that the response cannot be disabled by a firmware update.

Third, the response has phases. Before the attack, the device is in normal operation and the sensors are armed. During the attack, the response is immediate zeroisation and a transition to a 'tampered' state that refuses all further cryptographic operations. After the attack, the device is either recoverable (if the design allows re-initialisation under strict conditions) or permanently dead. The choice between recoverable and dead is a trade-off: recoverable devices are cheaper to operate but a stolen device might be re-provisioned by an attacker who has physical control; dead devices are safer but turn a false alarm into an outage.

Finally, the design must consider false positives. A faulty sensor or a firmware bug that trips the mesh can zeroise a production HSM and take down every service that depends on it; a mains power event normally rides out on the internal battery or UPS and only zeroes keys if the battery is depleted or the device is configured to treat power loss as a tamper event. Mature deployments therefore treat the tamper response as a high-availability concern as well as a security one, with redundant HSMs, alerting on sensor state, and a documented recovery procedure that assumes the worst. The tamper boundary is not just a wall; it is a fuse, and fuses are designed to blow.

## 中文

防篡改回應常被描述為「HSM 被開啟時會自我清零」。實際上它是一個小型狀態機，配備電池、感測器網格，以及揮發性與非揮發性記憶體的分割，而這個分割決定了回應是否真的有效。理解其時序，正是區分真正防篡改邊界與市場宣稱的關鍵。

首先要知的是，回應必須比攻擊者更快。密碼學金鑰住在 SRAM 或電池供電的 RAM 中，正因為清除它們既快且不可逆——幾微秒的覆寫就足夠。存在快閃記憶體中的金鑰無法被快速抹除，以至於贏不過一個已經鑽穿外殼的攻擊者，所以設計良好的 HSM 要麼只把金鑰材料放在揮發性記憶體，要麼維持一條在感測器首次觸發時就啟動的主動抹除路徑。這就是為何內部電池是安全元件而非便利品：若它耗盡，揮發性金鑰依設計消失，裝置在重新配置前即告報廢。

其次，偵測層與回應層有區別。感測器網格——外殼上一層細密的導電線路網，通常帶隨機化走線與防篡改塗層——偵測穿透、溫度異常、電壓毛刺，有時還包括光或 X 射線。單有偵測毫無作用；它必須接上一個電路，切斷金鑰記憶體的電源，最好還觸發不可逆的硬體鎖定。有些設計還使用化學或機械保險絲，使回應無法被韌體更新所停用。

第三，回應有階段。攻擊之前，裝置處於正常運作，感測器已武裝。攻擊期間，回應是即時清零並轉入「已篡改」狀態，拒絕一切後續密碼學操作。攻擊之後，裝置要麼可復原（若設計允許在嚴格條件下重新初始化），要麼永久死亡。可復原與死亡的選擇是取捨：可復原的裝置營運成本較低，但被竊的裝置可能被取得物理控制權的攻擊者重新配置；死亡的裝置較安全，但會把一次誤報變成一次停機。

最後，設計必須考慮誤報。一次資料中心電力事件、一個故障感測器，或一個觸發網格的韌體缺陷，都可能清零一臺生產 HSM，並拖垮所有依賴它的服務。成熟的部署因此把防篡改回應同時視為高可用性議題與安全議題，配以冗餘 HSM、感測器狀態告警，以及一套假設最壞情況的復原程式。防篡改邊界不只是一道牆；它是一條保險絲，而保險絲的設計就是要燒斷。

## Key Takeaway

Tamper response only works if the erase path is faster than the attacker, which is why key material lives in volatile memory and why the internal battery is a security component.

## Related Concepts
- Tamper response
- Volatile key storage

## Diagram
```mermaid
flowchart TD
    A[Normal Operation Sensors Armed] --> B[Attack Detected Mesh Trip]
    B --> C[Immediate Zeroisation of Volatile Keys]
    C --> D[Tampered State Lockout]
    D --> E[Device Bricked Until Reprovisioned]
    F[Internal Battery Dead] --> G[Key Material Lost BRAM Contents Gone]
    G[Nonvolatile Flash Keys] --> H[Slow Erase Cannot Beat Attacker]
    H --> C
```
