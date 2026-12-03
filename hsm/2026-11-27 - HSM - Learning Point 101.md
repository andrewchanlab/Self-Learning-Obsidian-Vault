---
title: "2026-11-27 - HSM - Learning Point 101"
tags:
  - learning
  - hsm
created: 2026-11-27
---

# The HSM as a Key-Use Meter: Counting What the Vault Cannot Un-Count

## English

Most HSMs can be told to enforce usage limits on a key — for example, 'this key may sign at most 10,000 times per day.' This sounds like a simple counter, but it turns the vault into something subtly different from a safe: a device that must remember state across reboots, firmware upgrades, and power failures, and that must refuse to serve once a limit is hit. The counter has to live inside the tamper boundary, because a counter kept outside could simply be reset by the attacker. That means the HSM must persist it to non-volatile storage on every increment, which is one reason usage-limited keys are slower than ordinary ones — a write to flash or battery-backed RAM is far more expensive than a signature.

The interesting design problem is what 'count' even means when a key is shared across a cluster. If three HSMs each hold the same key (synchronised by some replication mechanism), does the limit apply per device or globally? Per-device counting means an attacker who can spread load across all three gets three times the quota; global counting requires the devices to coordinate, which reintroduces the very latency and partition problems clustering already has. Some products solve this by designating one device as the counter authority, at the cost of making that device a single point of failure for anything that needs the key.

Limits also interact badly with retries. If a client sends a signing request, the HSM increments the counter, and the response is lost to a network timeout, the client retries and the counter increments again — but only one signature ever reached the outside world. A cautious operator sets the limit well above the expected volume to absorb this, which quietly weakens the guarantee. There is no clean way to make a counter transactional with an external client, so the limit is always approximate in the direction of 'slightly fewer uses than you think.'

Why bother, then? Because usage limits turn a compromised key from an unbounded liability into a bounded one. A leaked signing key with no limit can mint a million certificates before anyone notices; the same key with a 1,000-per-day cap gives you a day's worth of damage and a loud audit trail when the cap is hit. The limit is not a cryptographic control — it is an operational one, and it is only as strong as the HSM's willingness to keep counting when the battery dies, the firmware is replaced, or the operator with the admin PIN asks it politely to stop.

## 中文

大部分 HSM 都可以為金鑰設定使用上限，例如「此金鑰每日最多簽署一萬次」。這聽起來像一個簡單的計數器，但它令保管庫的本質悄悄改變：它不再只是一個夾萬，而是一部必須跨重啟、跨韌體升級、跨停電仍然記住狀態的機器，並且在達到上限後必須拒絕服務。計數器必須存放在防篡改邊界之內，因為放在外面的計數器，攻擊者只要重設即可。這意味著 HSM 每次遞增都要寫入非揮發性儲存，這也是為何有使用上限的金鑰比普通金鑰慢——寫入快閃記憶體或電池供電 RAM 的成本遠高於一次簽名運算。

真正有趣的設計難題，是當金鑰在叢集中共享時，「計數」到底是甚麼意思。若三部 HSM 各自持有同一把金鑰（透過某種複製機制同步），上限是每部機器計算還是全球計算？按機器計算意味著攻擊者只要把負載分散到三部機器，就能取得三倍配額；全球計算則要求各機器互相協調，這又會重新引入叢集本身已有的延遲與分割問題。有些產品索性指定一部機器作為計數權威，代價是這部機器成為所有需要該金鑰之操作的單點故障。

上限亦與重試機制互相衝突。客戶端發出簽名請求，HSM 遞增計數器，但回應因網絡超時而遺失，客戶端重試，計數器再遞增一次——然而外界其實只收到一個簽名。謹慎的營運者會把上限設得遠高於預期用量以吸收這種損耗，但這也悄悄削弱了保證。由於無法令計數器與外部客戶端形成真正的交易，上限永遠是「比你以為的用量略少」這種方向上的近似值。

那麼為何仍要設置上限？因為使用上限把一把已洩漏的金鑰由無限責任變成有限責任。一把沒有上限的洩漏簽名金鑰，可以在無人察覺前簽發一百萬張憑證；同一把金鑰若每日上限一千次，則損害只限於一日之內，而且觸及上限時會留下響亮的稽核軌跡。上限不是密碼學控制，而是營運控制，其強度取決於 HSM 在電池耗盡、韌體被替換，或持有管理 PIN 的操作員禮貌地要求它停止時，是否仍然堅持計數。

## Key Takeaway

Key-use limits turn a leaked key from unbounded liability into bounded damage, but only if the counter survives reboots, firmware swaps, and cluster partitions.

## Related Concepts
- Key-Usage Constraints
- Audit Trails

## Diagram
```mermaid
flowchart TD
    A[Client Request] --> B[HSM Receives]
    B --> C[Increment Counter]
    C --> D[Persist to Storage]
    D --> E{Limit Reached}
    E -->|No| F[Sign and Respond]
    E -->|Yes| G[Refuse Service]
    F --> H[Client Retry]
    H --> C
    G --> I[Quota Exhausted]
```
