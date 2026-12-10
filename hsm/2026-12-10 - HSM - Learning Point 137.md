---
title: "2026-12-10 - HSM - Learning Point 137"
tags:
  - learning
  - hsm
created: 2026-12-10
---

# The HSM as a Nesting Doll: Key Hierarchies Inside the Vault

## English

Inside an HSM, not all keys are equal. Most real deployments use a hierarchy: a small number of root or master keys that never leave the device, a middle layer of key-encryption keys (KEKs) that exist only to wrap other keys, and a wide bottom layer of working keys that actually sign, decrypt, or derive. The root key is usually generated at manufacture or during initialisation and is protected by the physical boundary alone; everything above it is protected by the layer below. This is why a compromised working key does not automatically mean the whole vault is lost — the attacker still cannot reach the KEK, and the KEK is what lets you rotate the working key without re-doing the ceremony.

Think of it like a safe-deposit box facility. The building has one master key (the root), the vault room has a few supervisor keys (KEKs), and each customer box has its own small key (the working key). Losing a customer key is bad for that customer but the bank does not have to re-key the building. The HSM enforces this by refusing to export the upper layers at all: the root key may be marked non-extractable with no wrapping mechanism permitted, and the KEK may only be usable with a specific wrap algorithm and a specific set of destination keys, enforced by attributes the device checks on every call.

The hierarchy also decides what backup and migration look like. If you back up a working key, you are really wrapping it under a KEK (or under an export key derived from the backup ceremony), and the wrapped blob is only useful to another HSM that shares the same KEK or can unwrap with the same ceremony material. If the KEK itself is non-exportable and non-backupable, then the working keys underneath it are effectively bound to that device family — a fact that surfaces painfully during refresh or disaster recovery. Good designs make this explicit: draw the hierarchy on paper, mark which layers can leave, and make sure the answer matches your recovery plan.

Finally, the hierarchy is what makes the HSM's refusals meaningful. When the device says 'key not exportable', that is not a suggestion — it is a property of the key object that the firmware enforces regardless of caller. Layering keys so that the most sensitive material sits at the top, with the fewest mechanisms and the strictest attributes, turns the vault into a graded defence rather than a flat bag of secrets. The practical rule of thumb: put the keys you can never afford to lose at the bottom of the access pyramid, and the keys you rotate weekly at the top.

## 中文

在 HSM 內部，並非所有金鑰都平等。真實部署大多採用階層：極少數永不離開裝置的根金鑰或主金鑰、只負責包裹其他金鑰的中間層金鑰加密金鑰（KEK），以及真正做簽署、解密或衍生的底層工作金鑰。根金鑰通常在出廠或初始化時產生，僅靠實體邊界保護；其上每一層都由下一層保護。這就是為何某一把工作金鑰外洩不等於整個金庫失守——攻擊者仍碰不到 KEK，而 KEK 正是讓你毋須重做儀式就能輪換工作金鑰的關鍵。

可以想像成銀行保管箱設施：大樓只有一把總鑰匙（根），金庫房有幾把主管鑰匙（KEK），每個客戶箱各有自己的小鑰匙（工作金鑰）。丟了客戶鑰匙對該客戶是災難，但銀行不必為整棟大樓換鎖。HSM 的做法是乾脆拒絕匯出上層：根金鑰可標記為不可匯出、不準任何包裹機制；KEK 只准用特定包裹演演算法、只准包裹特定目的地金鑰，這些屬性由裝置在每次呼叫時檢查。

階層也決定備份與遷移的樣貌。備份工作金鑰時，實際上是把它包裹在 KEK（或由備份儀式衍生的匯出金鑰）之下，包裹後的 blob 只有共用同一 KEK、或能以同一儀式材料解包的 HSM 才用得上。若 KEK 本身不可匯出、不可備份，其下的工作金鑰實際上就繫結在該裝置家族——這在更新換代或災難復原時會痛得令人難忘。好的設計會把這件事畫在紙上：標明哪幾層可以離開，並確認答案與復原計畫一致。

最後，階層讓 HSM 的拒絕變得有意義。當裝置說「金鑰不可匯出」，那不是建議，而是韌體無論呼叫者是誰都會強制執行的物件屬性。把最敏感的材料放在最上層，賦予最少機制與最嚴屬性，就能把金庫從一袋扁平秘密變成有層次的防禦。實務法則：你絕對不能失去的金鑰放在存取金字塔底層，每週輪換的金鑰放在頂層。

## Key Takeaway

Design the key hierarchy explicitly — root, KEK, working — because which layer can leave the device decides your backup, rotation, and migration story.

## Related Concepts
- Key wrapping and envelope encryption
- Key lifecycle management

## Diagram
```mermaid
flowchart TD
    A[Root Key Non Extractable] --> B[Key Encryption Key]
    B --> C[Working Key Sign]
    B --> D[Working Key Decrypt]
    B --> E[Working Key Derive]
    C --> F[Wrapped Backup Blob]
    D --> F
    E --> F
    F --> G[Target HSM Same KEK]
```
