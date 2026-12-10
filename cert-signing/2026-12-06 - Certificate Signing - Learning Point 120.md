---
title: "2026-12-06 - Certificate Signing - Learning Point 120"
tags:
  - learning
  - cert-signing
created: 2026-12-06
---

# The Signature Is Verified Against a Key, Not Against a Name: Decoupling Trust Anchor Selection From Certificate Content

## English

When a client verifies a certificate signature, it does not look at the Subject field to decide which key to use. It walks the chain: for each certificate, it takes the issuer's name (the Issuer field) and searches the trust store or the presented chain for a certificate whose Subject matches, then uses that candidate's public key to verify the signature over the TBS bytes. This means the signature verification step is purely mechanical — it answers 'did the holder of this private key sign these bytes?' — and says nothing about whether that key was entitled to sign for that name. The entitlement question is answered separately by the chain-building and policy steps. This separation is why a certificate can have a perfectly valid signature and still be rejected: the verifier found a key that verifies the math, but that key was not reachable from a trust anchor, or the name constraints on an intermediate did not permit the Subject being claimed.

A concrete example makes the decoupling vivid. Imagine two CAs both named 'Example Intermediate CA' with different keys — one legitimate, one an attacker who tricked a root into cross-signing. A client holding both intermediates in its chain file may verify the leaf's signature against the wrong one and fail, even though the leaf was legitimately issued. Conversely, an attacker who can insert a fake intermediate with the same Subject name as a real one can cause verification to succeed against the wrong key if the client picks the attacker's certificate first. Real implementations mitigate this by trying all candidates, but the point stands: the name match is a lookup hint, not a proof of authority.

This is also why 'signature verifies' and 'certificate is trusted' are different questions with different failure modes. A signature failure means the bytes were altered or the wrong key was used — a cryptographic problem. A trust failure means the chain did not reach a trust anchor, a name constraint was violated, or a policy OID was not permitted — a policy problem. Diagnostic tools like openssl verify report these separately, and reading the error message carefully tells you which layer failed. If you see 'unable to get local issuer certificate', the math may be fine; the verifier simply could not find the key.

The practical lesson is that when you build a chain, you are not just concatenating files — you are constructing a lookup path. The Issuer of each certificate must exactly match the Subject of the next one (byte-for-byte, including encoding), or the verifier will not find the parent. Trailing spaces, different string encodings (PrintableString vs UTF8String), or a missing intermediate all break the lookup before any signature math runs. This is why 'the signature is fine but the browser still complains' is such a common experience: the failure is in the lookup, not the cryptography.

Finally, this decoupling is what makes the trust store meaningful. The trust store is a list of keys (via their certificates) that the verifier has decided to trust a priori. The signature check only tells you that some key signed the bytes; the trust store tells you which keys are allowed to matter. Changing the trust store changes which signatures count, without changing a single byte of the certificate. That is the whole design: signatures are portable, trust is local.

## 中文

當客戶端驗證憑證簽章時，它不會看 Subject 欄位來決定要用哪把金鑰。它會走訪憑證鏈：對每張憑證，取出簽發者名稱（Issuer 欄位），在信任儲存區或對方送來的鏈中尋找 Subject 相符的憑證，然後用該候選憑證的公鑰去驗證 TBS 位元組上的簽章。這意味著簽章驗證這一步純粹是機械性的——它只回答「持有這把私鑰的人是否簽了這些位元組？」——而完全沒有說明那把金鑰是否有權為該名稱簽署。授權問題是由鏈建立與政策步驟另外回答的。這種分離正是為何一張憑證可以有完全正確的簽章卻仍被拒絕：驗證者找到了能通過數學驗證的金鑰，但該金鑰無法從信任錨點到達，或者中繼憑證上的名稱限制不允許被聲稱的 Subject。

一個具體例子可以令這種分離更鮮明。想像兩間都叫「Example Intermediate CA」但金鑰不同的 CA——一間合法，一間是騙取了根 CA 交叉簽署的攻擊者。持有兩個中繼憑證的客戶端可能會用錯誤的那一個去驗證葉憑證的簽章而失敗，即使該葉憑證是合法簽發的。反過來說，如果攻擊者能把一張 Subject 名稱與真中繼相同的假中繼插入，而客戶端先挑中攻擊者的憑證，驗證就可能對錯誤的金鑰成功。真實實作會嘗試所有候選來緩解，但重點仍然成立：名稱相符只是查詢提示，不是授權證明。

這也是為何「簽章驗證通過」與「憑證受信任」是兩個不同問題、有不同失敗模式。簽章失敗代表位元組被改動或用錯了金鑰——這是密碼學問題。信任失敗代表鏈沒有到達信任錨點、名稱限制被違反，或政策 OID 不被允許——這是政策問題。像 openssl verify 這類診斷工具會分開報告這些錯誤，仔細閱讀錯誤訊息就能知道是哪一層失敗。如果你看到「unable to get local issuer certificate」，數學可能沒問題；只是驗證者找不到那把金鑰。

實際的教訓是：當你建立憑證鏈時，你不是單純把檔案串接起來——你是在建構一條查詢路徑。每張憑證的 Issuer 必須與下一張的 Subject 完全相符（逐位元組，包括編碼），否則驗證者找不到父憑證。尾隨空格、不同的字串編碼（PrintableString 對 UTF8String），或缺了一張中繼憑證，都會在任何簽章數學執行之前破壞查詢。這就是為何「簽章沒問題但瀏覽器仍然抱怨」是如此常見的經驗：失敗發生在查詢，不在密碼學。

最後，這種分離正是信任儲存區之所以有意義的原因。信任儲存區是一份金鑰清單（透過其憑證），驗證者事先決定信任它們。簽章檢查只告訴你有某把金鑰簽了這些位元組；信任儲存區則告訴你哪些金鑰才允許被理會。改變信任儲存區就改變了哪些簽章算數，而憑證本身一個位元組都沒變。這就是整個設計：簽章可攜，信任本地。

## Key Takeaway

Signature verification answers 'who signed these bytes', while trust store lookup and policy answer 'were they allowed to' — keep these two questions separate when debugging.

## Related Concepts
- Trust anchor selection
- Chain building by Issuer/Subject matching

## Diagram
```mermaid
flowchart TD
    A[Client verifies leaf certificate] --> B[Read Issuer name from certificate]
    B --> C[Search trust store and chain for matching Subject]
    C --> D[Candidate certificates found]
    D --> E[Use candidate public key to verify signature over TBS bytes]
    E --> F{Signature math valid}
    F -->|Yes| G[Chain building and policy check]
    F -->|No| H[Reject certificate]
    G --> I[Trust decision separate from signature]
```
