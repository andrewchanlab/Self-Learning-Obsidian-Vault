---
title: "2026-11-27 - HSM - Learning Point 103"
tags:
  - learning
  - hsm
created: 2026-11-27
---

# The HSM as a Quorum Machine: Threshold Signatures Without Ever Reassembling the Key

## English

Classic M-of-N key custody splits a key into shares and requires M custodians to bring their shares together at signing time. The weakness is obvious: at the moment of signing, the full key exists in one place — inside the HSM's memory — and every custodian has to trust that the HSM will forget it afterwards. Threshold cryptography removes that moment entirely. Instead of splitting a key and reassembling it, the key is generated in shares that never combine; each share lives in its own HSM or its own partition, and signing requires M of them to each produce a partial signature that is then combined into a valid full signature. The full key never exists, not even transiently.

The mathematics is the interesting part. For RSA, threshold schemes use techniques that let each party compute a piece of the modular exponentiation without learning the private exponent; the pieces combine into the same signature a single-key signer would have produced. For elliptic curves, schemes like FROST and its relatives let each participant compute a partial signature over the same message, and the combination yields a standard ECDSA or Schnorr signature that any ordinary verifier accepts. The verifier does not need to know the signature was threshold-generated — it looks exactly like a normal one, which is a large part of the appeal.

The HSM's role in this is to be the share-holder that cannot be corrupted by reading memory. A share stored in software on a server can be exfiltrated; a share stored in an HSM cannot, and the HSM can be configured to refuse to produce its partial signature unless the right authorisation is presented. This gives you a quorum whose members are geographically and administratively separated, where compromising one member yields nothing useful, and where the signing ceremony does not require anyone to be in the same room. The trade-off is complexity: threshold protocols have more moving parts than a single signer, the participants must agree on a session and message, and a failed participant can stall the whole operation.

A practical caution: threshold signing is not the same as 'M-of-N approval.' Approval means M people say yes and then one key signs; threshold means M key-shares each contribute a piece and no single party ever holds enough to sign alone. The first protects against unauthorised people; the second protects against a compromised machine. Good designs use both — a quorum of human authorisers, each of whom can only release a share held in an HSM, so that neither a stolen laptop nor a stolen HSM is sufficient on its own.

## 中文

傳統的 M-of-N 金鑰保管，是把金鑰拆成多份，簽名時要求 M 位保管人把份額湊在一起。弱點顯而易見：在簽名那一刻，完整金鑰會存在於一個地方——HSM 的記憶體內——而每位保管人都要信任 HSM 之後會忘記它。閾值密碼學徹底消除了這一刻。它不是先拆分再重組，而是以永不結合的份額形式生成金鑰；每份份額居於各自的 HSM 或各自的分割區，簽名需要其中 M 份各自產生一個部分簽名，再結合成有效的完整簽名。完整金鑰從不存在，連瞬間存在都沒有。

數學部分才是有趣之處。以 RSA 而言，閾值方案使用的技術讓各方計算模冪運算的一部分，而無需得知私有指數；這些部分結合成與單一金鑰簽署者所產生的相同簽名。以橢圓曲線而言，FROST 及其同類方案讓每位參與者對同一訊息計算部分簽名，結合後得出標準的 ECDSA 或 Schnorr 簽名，任何普通驗證者都會接受。驗證者無需知道簽名是閾值產生的——它看起來與普通簽名一模一樣，這正是其吸引力的重要部分。

HSM 在此的角色，是成為無法透過讀取記憶體而被腐化的份額持有者。存放在伺服器軟體中的份額可以被外洩；存放在 HSM 中的份額則不能，而且 HSM 可以設定為除非出示正確授權，否則拒絕產生其部分簽名。這給你一個成員在地理上與行政上分離的法定人數，攻破其中一員毫無用處，而簽署儀式亦無需任何人同處一室。代價是複雜性：閾值協定的活動部件比單一簽署者多，參與者必須就工作階段與訊息達成一致，而一個失敗的參與者可以拖垮整個操作。

實務上的告誡：閾值簽名不等同於「M-of-N 批准」。批准是指 M 個人說同意，然後由一把金鑰簽名；閾值是指 M 份金鑰份額各自貢獻一部分，任何單一方從不持有足以獨自簽名的材料。前者防的是未獲授權的人；後者防的是被攻破的機器。良好設計兩者並用——由一群人組成的授權法定人數，每人只能釋放存放於 HSM 中的份額，令被盜的膝上型電腦或被盜的 HSM 單獨都不足以成事。

## Key Takeaway

Threshold signing keeps the full key from ever existing, so compromising one share-holder — even one HSM — yields nothing an attacker can use alone.

## Related Concepts
- Threshold Cryptography
- Shamir Secret Sharing

## Diagram
```mermaid
flowchart TD
    A[Message to sign] --> B[Quorum coordinator]
    B --> C[HSM share 1 partial signature]
    B --> D[HSM share 2 partial signature]
    B --> E[HSM share 3 partial signature]
    C --> F[Combine partial signatures]
    D --> F
    E --> F
    F --> G[Standard valid signature]
    G --> H[Ordinary verifier accepts]
```
