---
title: "2026-12-11 - Certificate Signing - Learning Point 137"
tags:
  - learning
  - cert-signing
created: 2026-12-11
---

# Verifying a Signature Is a Local Computation: Why Trust Decisions Need No Network Call

## English

When a browser shows a padlock, it is tempting to imagine it phoned home to the CA and asked 'is this real?' It did not. Signature verification is pure local arithmetic: hash the TBS bytes with the algorithm named in the certificate, then use the issuer's public key to check the signature value against that hash. Both inputs are already on your machine, because the issuer's certificate is either in the chain you received or in your trust store. No network request is required, and none normally happens. This is why HTTPS works on an aeroplane, in a data centre with no egress, or during a CA outage.

The trust decision has a different shape. The math tells you 'these bytes were signed by the holder of this key.' It does not tell you whether that key belongs to anyone you should believe. That judgement comes from your trust store, a local list of root certificates your operating system or browser vendor chose to ship. Verification walks from the leaf up through intermediates, checking each signature, until it reaches a certificate whose public key matches an entry in that store. The chain of arithmetic is local; the question of which roots to believe was answered months or years earlier, when the software was installed.

This split explains several things that otherwise look strange. It explains why an expired root can break sites even though nobody changed the server. It explains why a corporate proxy can make every site show a warning until its root is installed in the trust store, and why installing it makes the warnings vanish without any change to the remote servers. It also explains why self-signed certificates 'work' in a browser once you click through: you have manually overridden the local trust decision, not repaired any signature.

Revocation is the exception that proves the rule. A signature check alone cannot tell you a certificate was revoked after issuance, because the signature is a snapshot. That is why revocation needs either a network fetch (CRL, OCSP) or a stapled proof carried in the handshake. In practice many clients soft-fail or skip these checks, which is exactly the gap that makes revocation unreliable. The signature is local and cheap; freshness is remote and awkward.

A useful experiment is to disconnect a machine from the network, then use openssl verify against a saved chain and root. It will succeed offline, because nothing about the check needs the internet. Then remove the root from the CAfile and run it again: it fails with 'unable to get local issuer certificate,' even though the signature over the leaf is untouched. The math did not change; the trust anchor did.

The takeaway is that verifying a certificate is arithmetic you can do alone, while deciding to trust it is a policy you inherited from your software's vendor.

## 中文

當瀏覽器顯示鎖頭，很容易想像它打電話回 CA 問「這張是真的嗎？」它並沒有。簽名驗證是純本地的算術：用憑證裡指定的演算法對 TBS 位元組做雜湊，再用簽發者的公鑰核對簽名值與該雜湊是否相符。兩個輸入都已經在你機器上，因為簽發者的憑證不是在你收到的鏈裡，就是在你的信任儲存裡。整個過程不需要網路請求，正常情況下也不會發生。這就是為何 HTTPS 在飛機上、在沒有對外連線的機房、或 CA 故障時仍能運作。

信任判斷則是另一回事。數學告訴你「這些位元組是由持有這把金鑰的人簽的」，卻沒說這把金鑰是否屬於你該相信的人。那個判斷來自信任儲存，也就是你的作業系統或瀏覽器廠商選擇隨附的本地根憑證清單。驗證會從葉憑證往上經過中繼，逐一檢查簽名，直到抵達一張公鑰符合儲存中某個項目的憑證。算術鏈是本地；「該相信哪些根」這個問題早在軟體安裝時、幾個月或幾年前就已回答。

這個分離解釋了幾件原本看來奇怪的事。它解釋了為何根憑證過期會讓網站掛掉，即使伺服器什麼都沒改。它解釋了為何企業代理會讓所有網站跳出警告，直到它的根憑證被裝進信任儲存；也解釋了為何裝進去後警告就消失，而遠端伺服器毫無變動。它還解釋了自簽憑證為何在你點「繼續」後就「能用」：你是手動覆寫了本地信任判斷，而不是修好了任何簽名。

弔銷是證明這條規則的例外。單靠簽名檢查無法告訴你憑證在簽發後被弔銷，因為簽名是快照。這就是為何弔銷需要網路抓取（CRL、OCSP），或在交握中夾帶已釘章的證明。實務上許多客戶端採取 soft-fail 或乾脆跳過，這正是讓弔銷不可靠的缺口。簽名是本地且便宜；新鮮度是遠端且麻煩。

一個有用的實驗是把機器斷網，然後用 openssl verify 對已存下的鏈與根做檢查。它會離線成功，因為檢查本身不需要網際網路。接著把根從 CAfile 移除再跑一次：它會失敗，訊息是 unable to get local issuer certificate，即使葉憑證上的簽名絲毫未動。數學沒變，變的是信任錨。

重點是：驗證憑證是你可以獨自完成的算術，而決定信任它，則是你從軟體廠商繼承來的政策。

## Key Takeaway

Signature checking is offline arithmetic against keys you already hold, while the choice of which roots to believe was baked into your software long before the connection.

## Related Concepts
- Trust store
- Revocation checking

## Diagram
```mermaid
flowchart TD
    A[Receive Certificate Chain] --> B[Hash TBS Bytes]
    B --> C[Check Signature With Issuer Public Key]
    C --> D{Signature Valid}
    D -->|No| E[Reject Connection]
    D -->|Yes| F{Issuer Is Trusted Root}
    F -->|No| G[Walk Up To Next Issuer]
    G --> C
    F -->|Yes| H[Accept And Show Padlock]
```
