---
title: "2026-11-25 - Certificate Signing - Learning Point 89"
tags:
  - learning
  - cert-signing
created: 2026-11-25
---

# The Signing Key as the Real Asset: Key Ceremonies, HSMs, and the Blast Radius of a Signature

## English

Everything about certificate signing ultimately reduces to one asset: the CA's private signing key. The certificate, the CSR, the chain, the extensions, the validity window — all of it is scaffolding around the fact that whoever holds that key can mint certificates that the world will trust. Understanding signing means understanding how that key is generated, stored, used, and (hopefully never) lost. This is why public CAs run what are called key ceremonies: scripted, witnessed, audited procedures in which the root key is generated inside a hardware security module (HSM) and is never exported from it. What modern CAB Forum Baseline Requirements enforce is not a split of the key material but a split of *authority* — separate HSMs, separate custodians, and split authorization over the operations the key performs.

An HSM is a tamper-resistant device that performs cryptographic operations internally. The key is generated inside it and, by design, cannot be exported in usable form. When the CA needs to sign a certificate, it sends the TBS bytes to the HSM; the HSM applies the key and returns the signature. The key never leaves the box. This matters because a leaked signing key is not like a leaked password — you cannot simply change it. Every certificate the attacker signs with that key is indistinguishable from a legitimate one until someone notices and the key is revoked, and revocation itself depends on clients checking.

The blast radius depends on which key leaks. A leaked leaf private key affects one hostname. A leaked intermediate CA key affects every certificate that intermediate has signed or will sign. A leaked root key affects everything beneath it, and recovery requires distributing a new root to every trust store on earth — a process measured in years, not hours. This asymmetry is why root keys are kept offline, why intermediates exist at all, and why the hierarchy is shaped the way it is.

For anyone running their own CA — even a test CA — the same discipline applies at smaller scale. The signing key should not sit in the same directory as the web server's configuration. It should not be readable by the process that serves traffic. It should be backed up in a way that does not put a copy on a laptop. The point is not paranoia; it is that the key's value is exactly the sum of everything it can sign, and that sum is usually larger than people intuitively estimate.

The practical takeaway is that certificate signing is a key-management discipline first and a cryptography exercise second. The maths is standardised and well understood. What separates a well-run CA from a disaster waiting to happen is how the key is generated, where it lives, who can invoke it, and what happens when someone tries. Those are operational questions, and no amount of correct signature verification compensates for getting them wrong.

## 中文

關於憑證簽章的一切，最終都歸結到一項資產：CA 的私有簽署金鑰。憑證、CSR、憑證鏈、擴充欄位、有效期限——全都是圍繞著一個事實的支架：持有那把金鑰的人，可以鑄造全世界都會信任的憑證。理解簽章，就等於理解那把金鑰如何生成、儲存、使用，以及（希望永遠不會）遺失。這就是為何公開 CA 會舉行所謂的金鑰儀式：一套有指令碼、有見證、可稽核的程式，在硬體安全模組（HSM）內生成根金鑰，且該金鑰從未被匯出。現代 CA/Browser Forum Baseline Requirements 所要求的，不是把金鑰材料切成份額，而是把*許可權*切開——不同的 HSM、不同的保管人，以及對金鑰所能執行之操作的分割授權。

HSM 是一種防篡改裝置，在內部執行密碼學運算。金鑰在它內部生成，且依設計無法以可用形式匯出。當 CA 需要簽署憑證時，它把 TBS 位元組送進 HSM；HSM 套用金鑰並回傳簽章。金鑰從不離開那個盒子。這很重要，因為洩漏的簽署金鑰不像洩漏的密碼——你不能簡單地換掉它。攻擊者用那把金鑰簽的每一張憑證，在被發現並撤銷之前，都與合法憑證無法區分，而撤銷本身又取決於客戶端是否去查詢。

影響範圍取決於洩漏的是哪一把金鑰。洩漏的終端憑證私鑰影響一個主機名。洩漏的中繼 CA 金鑰影響該中繼所簽過或將要簽的每一張憑證。洩漏的根金鑰影響其下的一切，而復原需要向地球上每一個信任儲存庫散佈新的根憑證——這是以年、而非以小時計的過程。這種不對稱，正是根金鑰要離線儲存、中繼之所以存在、階層之所以長成這樣的原因。

對於任何營運自己 CA 的人——即使是測試 CA——同樣的紀律以較小規模適用。簽署金鑰不應與網頁伺服器的設定放在同一個目錄。它不應被處理流量的那個程式讀取。它的備份方式不應在筆記型電腦上留下一份副本。重點不是偏執，而是：這把金鑰的價值，正好等於它能簽署的一切之總和，而那個總和通常比人們直覺估計的更大。

實際的結論是：憑證簽章首先是一門金鑰管理紀律，其次才是密碼學練習。數學是標準化且被充分理解的。區分一個運作良好的 CA 與一個等待發生的災難的，是金鑰如何生成、住在哪裡、誰能叫用它，以及有人試圖亂來時會發生什麼。這些是營運問題，而再多正確的簽章驗證，也補償不了把它們做錯。

## Key Takeaway

The CA's private signing key is the real asset — its storage, access, and blast radius matter far more than the signing maths itself.

## Related Concepts
- Hardware Security Module (HSM)
- Key ceremonies and split authorization

## Diagram
```mermaid
flowchart TD
    A[CA Private Signing Key] --> B[HSM Tamper Resistant Device]
    B --> C[Key Generated Inside]
    C --> D[Key Never Exported]
    D --> E[Sign TBS Bytes]
    E --> F[Trusted Certificate]
    A --> G[Blast Radius]
    G --> H[Leaf Intermediate Root]
```
