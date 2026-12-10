---
title: "2026-12-07 - Certificate Signing - Learning Point 124"
tags:
  - learning
  - cert-signing
created: 2026-12-07
---

# Why Two Verifiers Can Disagree About the Same Signed Certificate

## English

A common assumption is that certificate verification is a pure function: give the same certificate to two clients and they should reach the same verdict. In practice, verifiers disagree constantly, and understanding why is essential to debugging real-world failures. The reason is that verification is not one algorithm but a pipeline of independent checks, each governed by local policy. The signature math is identical everywhere, but the surrounding decisions — which roots are trusted, which algorithms are still allowed, how strictly hostnames are matched, whether revocation is checked and how — are configured per client, per version, per platform.

Start with the trust store. A certificate chain that terminates at a root in one machine's trust store may terminate at a root that another machine has never heard of. Corporate laptops often have internal roots pushed by IT; a stock browser on a phone does not. A certificate issued by a private CA can be perfectly valid on the developer's machine and produce a hard error on a colleague's. Even within the same platform, trust stores differ by version and by region: some roots are distrusted after incidents, and the timing of that distrust varies across operating systems and browser vendors.

Algorithm policy is another source of divergence. Verifiers maintain lists of acceptable signature algorithms and key sizes, and those lists change over time. A certificate signed with an older hash or a shorter key may verify on one client and be rejected on another that has deprecated the algorithm. The signature itself has not changed; only the verifier's willingness to accept it has. This is why 'it worked yesterday' is a real phenomenon: a browser update can silently tighten policy, and certificates that were fine last week fail this week without any change on the server.

Hostname checking is a third axis. The rules for wildcard matching, for whether the CN field is still consulted when SAN is present, and for how IDNs (internationalised domain names) are compared have evolved and are not identical across all clients. Libraries differ in how they treat trailing dots, case, and punycode versus Unicode forms. A certificate can therefore be 'correct' under one matcher and 'wrong' under another, and the resulting error messages may not make that distinction clear.

Revocation checking is the fourth and messiest axis. Some clients check OCSP by default, some soft-fail silently on network errors, some only check CRLs, and some do not check at all unless stapling is present. Two clients with identical trust stores and identical algorithm policy can still disagree about whether a revoked certificate is acceptable, purely because one had network access to the OCSP responder and the other did not. The lesson is not that verification is broken, but that the verifier is part of the system: when debugging a certificate problem, always ask which client, which version, which trust store, and which policy, because the answer to 'is this certificate valid' is always 'valid for whom, on what, today'.

## 中文

一個常見的假設是：憑證驗證是純函式——把同一張憑證交給兩個使用者端，它們應該得到相同結論。實務上，驗證方經常意見不一，而理解原因對除錯真實世界的故障至關重要。原因是驗證不是單一演演算法，而是一條由獨立檢查串成的流程，每一項檢查都由本機政策管轄。簽章的數學在各處都一樣，但周邊的判斷——信任哪些根、還允許哪些演演算法、主機名稱比對要多嚴格、是否檢查撤銷以及怎麼檢查——則是依使用者端、依版本、依平臺設定的。

先從信任儲存庫談起。一條終止於某臺機器信任儲存庫中某個根的憑證鏈，可能在另一臺機器上終止於它從沒聽過的根。公司筆電常被 IT 推送內部根憑證；手機上的原廠瀏覽器則沒有。由私有 CA 簽發的憑證，在開發者機器上可能完全有效，在同事的機器上卻產生嚴重錯誤。即使在同一平臺上，信任儲存庫也會因版本與地區而異：某些根在事故後被撤銷信任，而撤銷信任的時機在不同作業系統與瀏覽器廠商之間並不一致。

演演算法政策是另一個分歧來源。驗證方維護可接受的簽章演演算法與金鑰長度清單，而這些清單會隨時間改變。用較舊雜湊或較短金鑰簽出的憑證，可能在一臺使用者端上驗證透過，卻在另一臺已棄用該演演算法的使用者端上被拒絕。簽章本身沒有變，變的只是驗證方願不願意接受它。這就是「昨天還好好的」這種現象的由來：瀏覽器更新可能悄悄收緊政策，上週沒問題的憑證這週就失敗，而伺服器完全沒動過。

主機名稱檢查是第三個軸線。萬用字元比對的規則、SAN 存在時是否仍參考 CN 欄位、以及 IDN（國際化域名）如何比較，都經過演進，且在各使用者端之間並不完全相同。各函式庫對結尾句點、大小寫、punycode 與 Unicode 形式的處理也各有差異。因此一張憑證可能在某個比對器下「正確」，在另一個下「錯誤」，而產生的錯誤訊息未必能清楚區分這點。

撤銷檢查是第四個、也是最混亂的軸線。有些使用者端預設檢查 OCSP，有些在網路錯誤時默默放行（soft-fail），有些只查 CRL，有些除非有 stapling 否則根本不查。兩個信任儲存庫相同、演演算法政策也相同的使用者端，仍可能對一張已撤銷的憑證是否可接受產生分歧，純粹因為一個能連上 OCSP 回應器、另一個連不上。教訓不是驗證壞了，而是驗證方本身就是系統的一部分：除錯憑證問題時，永遠要問是哪個使用者端、哪個版本、哪個信任儲存庫、哪套政策，因為「這張憑證有效嗎」的答案永遠是「對誰、在什麼上面、今天有效」。

## Key Takeaway

Verification is a local policy pipeline, not a universal function, so the same signed certificate can be valid on one client and rejected on another.

## Related Concepts
- Trust store configuration
- Algorithm deprecation policy

## Diagram
```mermaid
flowchart TD
    A[Signed Certificate] --> B[Verification Pipeline]
    B --> C[Trust Store Check]
    B --> D[Algorithm Policy Check]
    B --> E[Hostname Match Check]
    B --> F[Revocation Check]
    C --> G[Verdict]
    D --> G
    E --> G
    F --> G
```
