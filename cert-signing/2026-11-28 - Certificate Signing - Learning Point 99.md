---
title: "2026-11-28 - Certificate Signing - Learning Point 99"
tags:
  - learning
  - cert-signing
created: 2026-11-28
---

# Certificate Signing in Constrained and Offline Environments: Signing Without a Network

## English

Most certificate signing happens on a machine with internet access, but a significant amount of signing happens where no network exists at all: air-gapped certificate authorities, embedded devices in factories, point-of-sale terminals in shops with no reliable connectivity, and IoT fleets deployed in the field. In these settings the signing workflow is inverted. Instead of a CSR travelling to a CA over the network and a certificate travelling back, the CSR is carried physically on a USB stick or transferred through a data diode, signed on an offline machine, and the resulting certificate is carried back. The signing machine itself may have no clock discipline beyond a battery-backed RTC, no ability to run OCSP lookups, and no way to receive revocation updates. This changes the design constraints: validity windows must be long enough to survive the offline period, the trust anchor must be pre-installed on every device in the fleet, and the signing ceremony must be documented well enough that a future auditor can reconstruct what was signed and when.

The most common mistake in offline signing is forgetting that the verifier's clock is the ultimate authority. If an air-gapped CA signs a certificate with NotBefore set to the moment of signing on the CA's clock, and the device that receives the certificate has a clock that drifted ten minutes fast, the certificate is rejected as 'not yet valid' even though the signature is perfectly correct. The fix is to backdate NotBefore by a safety margin (often hours or days) and to keep the validity window wide enough that a clock-skewed verifier still falls inside it. This is why offline-issued certificates often have unusually long validity periods compared to web-facing certificates — not because the CA is sloppy, but because the cost of an early renewal in a factory with no network is far higher than the risk of a slightly stale certificate.

A second constraint is that offline signing must be reproducible. Because you cannot easily re-issue a certificate when something goes wrong, the signing process must be scripted, versioned, and tested against a staging CA before the real ceremony. The private key of the offline CA typically lives in an HSM or a smart card, and the signing operation is performed by a human inserting a token and typing a PIN — meaning the signing step is not a shell command but a physical action with its own audit log. The output of that action (the signed certificate) is then verified on a separate machine before being released to the fleet. This separation of 'sign' and 'verify' across two machines is a deliberate control: it catches encoding errors, wrong extensions, and wrong subject names before a bad certificate reaches a device that cannot easily be updated.

Outside of industrial and embedded contexts, the same pattern appears in code signing and document signing for regulated industries. A build server signs a firmware image with a key held in an HSM, the signed image is verified on a separate machine against a known-good certificate, and only then is it released. The signing key never touches the build server; the build server only produces the digest that the HSM signs. This is the same principle as offline certificate signing, applied to a different payload. The lesson is that signing is a ceremony with roles: the party who prepares the bytes, the party who holds the key, the party who verifies the result, and the party who distributes it. When those roles collapse into one machine with a network connection, the blast radius of a compromise is much larger than when they are separated by air gaps and physical tokens.

Finally, offline signing forces you to think about trust bootstrap. A device in the field cannot fetch a new root CA over the network when the old one expires. The trust anchor must be baked into firmware, and the firmware must be updatable through a channel that is itself signed. This creates a chicken-and-egg problem: to update the trust anchor you need a trusted update channel, and to trust the update channel you need a trust anchor. The standard answer is a root key that is used only for signing new trust anchors, kept offline in a vault, and used only during a documented key ceremony. That root key is the most valuable secret in the entire system, and its compromise is not recoverable by any cryptographic means — only by physically recalling and re-flashing every device in the fleet.

## 中文

大部分憑證簽署發生在有網際網路連線的機器上，但相當數量的簽署發生在完全沒有網路的地方：氣隙憑證授權機構、工廠裡的嵌入式裝置、連線不穩的商店收銀終端，以及部署在現場的物聯網裝置群。在這些場景中，簽署流程是反過來的。憑證簽署請求（CSR）不是經網路送往 CA 再由網路送回憑證，而是以 USB 隨身碟實體攜帶、或經單向資料二極體傳輸，在離線機器上簽署，再把產生的憑證帶回來。簽署機器本身可能除了電池供電的實時時鐘（RTC）之外沒有任何時鐘紀律，無法執行 OCSP 查詢，也無法接收吊銷更新。這改變了設計約束：有效期限必須長到足以撐過離線期，信任錨必須預先安裝在群組中每一部裝置上，而簽署儀式必須記錄得足夠詳盡，讓未來的稽核人員能重建簽了什麼、何時簽的。

離線簽署最常見的錯誤，是忘記驗證者的時鐘才是最終權威。如果氣隙 CA 以簽署當刻 CA 時鐘設定 NotBefore，而收到憑證的裝置時鐘快了十分鐘，憑證就會被以「尚未生效」為由拒絕，即使簽章完全正確。解法是把 NotBefore 往前推一個安全邊際（通常是數小時或數天），並讓有效期視窗寬到時鐘偏移的驗證者仍落在裡面。這就是為何離線簽發的憑證，有效期往往比面向網際網路的憑證長得多——不是因為 CA 馬虎，而是因為在沒有網路的工廠裡提早續期的代價，遠高於憑證稍微過時的風險。

第二個約束是離線簽署必須可重現。因為出錯時不容易重新簽發，簽署流程必須指令碼化、版本化，並在正式儀式前對預備 CA 測試過。離線 CA 的私鑰通常存放在硬體安全模組（HSM）或智慧卡中，簽署操作由真人插入權杖並輸入 PIN 完成——意味著簽署步驟不是一條 shell 指令，而是一個帶有自身稽核記錄的實體動作。該動作的輸出（簽好的憑證）隨後在另一部機器上驗證，才釋出到群組。這種把「簽署」與「驗證」分置兩部機器的做法是刻意的控制：它能在壞憑證到達難以更新的裝置之前，攔住編碼錯誤、錯誤擴充套件與錯誤主體名稱。

在工業與嵌入式場景之外，同樣的模式也出現在受監管行業的程式碼簽署與檔案簽署中。建置伺服器用存放在 HSM 的金鑰簽署韌體映像，簽好的映像在另一部機器上對照已知良好的憑證驗證，才釋出。簽署金鑰從不接觸建置伺服器；建置伺服器只產生 HSM 要簽的摘要。這與離線憑證簽署是同一原則，只是套用到不同載荷上。教訓是：簽署是一場有角色的儀式——準備位元組的一方、持有金鑰的一方、驗證結果的一方、分發結果的一方。當這些角色塌縮成一部有網路連線的機器，被入侵時的爆炸半徑就遠大於它們被氣隙與實體權杖分隔之時。

最後，離線簽署迫使你思考信任引導。現場裝置在舊根 CA 到期時，無法經網路抓取新根 CA。信任錨必須烘焙進韌體，而韌體必須經由本身已被簽署的通道更新。這造成雞生、蛋生雞的問題：要更新信任錨就需要可信的更新通道，要信任更新通道就需要信任錨。標準答案是：一把只用來簽署新信任錨的根金鑰，離線存放在保險庫中，只在有記錄的金鑰儀式中使用。那把根金鑰是整個系統中最有價值的秘密，它被入侵無法用任何密碼學手段補救——只能靠實體召回並重新刷寫群組中的每一部裝置。

## Key Takeaway

Offline and air-gapped signing inverts the usual workflow and forces you to treat the clock, the trust anchor, and the separation of signing roles as first-class design constraints.

## Related Concepts
- Air-gapped certificate authority
- Trust anchor bootstrap

## Diagram
```mermaid
flowchart TD
    A[Offline CA] --> B[Receive CSR on USB]
    B --> C[Sign on air gapped machine]
    C --> D[Backdate NotBefore by safety margin]
    D --> E[Wide validity window]
    E --> F[Carry certificate back on USB]
    F --> G[Device verifies with local clock]
    G --> H[Trust anchor preinstalled]
    H --> I[Certificate accepted]
    G --> J[Clock skew causes rejection]
    J --> D
```
