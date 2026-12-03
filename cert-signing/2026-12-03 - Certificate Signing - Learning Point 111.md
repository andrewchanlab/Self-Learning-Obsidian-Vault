---
title: "2026-12-03 - Certificate Signing - Learning Point 111"
tags:
  - learning
  - cert-signing
created: 2026-12-03
---

# Who Owns the Name You Sign: Domain Control Validation and the Registrar as a Trust Link

## English

Before a CA signs anything, it has to answer one question: does the person holding this CSR actually control the name they are asking to be bound to a key? For a Domain Validated certificate this is called Domain Control Validation (DCV), and it is the least glamorous but most consequential step in the whole signing pipeline. The CA does not trust your word; it demands a proof that only someone with control of the DNS zone or the web server could produce. The three classic methods are: publishing a random token as a DNS TXT record, serving a token at a well-known HTTP path on the domain, or sending an email to a role address published in WHOIS or the DNS SOA record. Each is a different way of saying 'prove you can write to something the domain owner controls.'

The subtle part is that none of these methods prove ownership in a legal sense. They prove operational control at a single moment in time. If you control DNS for a subdomain through a CNAME delegation, you can obtain a certificate for that subdomain even if you do not own the parent domain. If a hosting provider lets you set a TXT record through their control panel, then the hosting provider is, in effect, part of your trust chain. This is why the CA/Browser Forum Baseline Requirements spend so much text on 'Authorization Domain Names' and on how long a successful DCV result may be reused before it must be re-performed — the reuse window is a deliberate trade-off between security and the operational cost of re-proving control every time you renew.

The registrar adds another link. DNS records live in a zone that is delegated by a registry, and the registry delegates based on what the registrar tells it. If an attacker can social-engineer a registrar into moving your domain to their account — a 'domain hijack' — they can then pass DCV legitimately and obtain a certificate that binds your name to their key. The CA did nothing wrong; the signature is valid; the chain is intact. This is the clearest illustration that a certificate signature certifies a name-to-key binding, not the identity or intent of the human behind it.

A practical consequence: when you see a certificate for a domain you own that you did not request, the first thing to check is not the signature but the DNS zone and the registrar account. Certificate Transparency logs will show you what was issued; the registrar audit log will show you how. Treat your registrar credentials with the same seriousness as your private keys, because in the DCV model they are a path to a valid signature over your name.

Finally, note that wildcard certificates and multi-domain SANs multiply the scope of a single DCV check. One successful proof of control over a base domain can authorize a wildcard certificate, which covers subdomains you have not yet created — though a wildcard matches exactly one label level, so `*.example.com` covers `a.example.com` but not `a.b.example.com`. That is convenient, and it is also why wildcard issuance is watched closely and why some organisations forbid it for externally facing services.

## 中文

憑證授權機構（CA）在簽署任何東西之前，必須先回答一個問題：拿著這份 CSR 的人，是否真的控制著他要求綁定到金鑰上的那個名字？對於網域驗證（DV）憑證，這個步驟叫做網域控制驗證（Domain Control Validation，DCV），它是整個簽署流程中最不起眼、卻最有後果的一步。CA 不會單憑你的口頭保證，它要求你拿出只有控制該 DNS 區域或該網頁伺服器的人才能產生的證明。三種經典方法分別是：把隨機權杖發佈為 DNS TXT 記錄；在網域的某個 well-known HTTP 路徑上提供權杖；或者向 WHOIS 或 DNS SOA 記錄中公佈的角色電郵地址發送郵件。每一種方法都是在說同一句話：「證明你能寫入該網域擁有者所控制的某樣東西。」

微妙之處在於，這些方法沒有一種在法律意義上證明「擁有權」。它們只證明某一個時刻的「操作控制權」。如果你透過 CNAME 委派控制了某個子網域的 DNS，你就能為該子網域取得憑證，即使你並不擁有父網域。如果某個主機代管商讓你能透過他們的控制面板設定 TXT 記錄，那麼該主機代管商實際上就成了你信任鏈的一部分。這正是為何 CA/Browser Forum 的基線要求花大量篇幅討論「授權網域名稱」，以及一次成功的 DCV 結果可以重複使用多久才必須重新驗證——那個重用視窗是安全與「每次續期都重新證明控制權」的營運成本之間刻意做出的取捨。

註冊商是另一個環節。DNS 記錄存在於一個由註冊局委派的區域中，而註冊局是根據註冊商告訴它的內容來委派。如果攻擊者能透過社交工程令註冊商把你的網域轉移到他們的帳戶——即「網域劫持」——他們就能合法地通過 DCV，並取得一張把你的名字綁定到他們金鑰上的憑證。CA 沒有做錯任何事；簽章有效；憑證鏈完整。這最清楚地說明了：憑證簽章所認證的是「名字對金鑰」的綁定，而不是背後那個人的身份或意圖。

一個實際後果：當你看到一張屬於自己網域、但你從未申請過的憑證時，第一件要檢查的不是簽章，而是 DNS 區域和註冊商帳戶。憑證透明度（Certificate Transparency）日誌會告訴你簽發了什麼；註冊商的審計日誌會告訴你它是怎樣發生的。請以對待私鑰同等的嚴肅態度對待你的註冊商憑證，因為在 DCV 模型下，它們是通往「對你的名字的有效簽章」的一條路徑。

最後要注意，萬用字元憑證和多網域 SAN 會放大單次 DCV 檢查的覆蓋範圍。一次對基礎網域的成功控制證明，可以授權一張萬用字元憑證，覆蓋你尚未建立的子網域——不過萬用字元只匹配一個標籤層級，所以 `*.example.com` 覆蓋 `a.example.com`，但唔覆蓋 `a.b.example.com`。這很方便，也正是為何萬用字元簽發受到密切關注，以及為何有些機構禁止對外服務使用萬用字元憑證。

## Key Takeaway

A certificate signature certifies that a name was bound to a key after some proof of control — not that the requester owns the name or is who they claim to be.

## Related Concepts
- Domain Control Validation (DCV)
- Certificate Transparency logs

## Diagram
```mermaid
flowchart TD
    A[CSR arrives at CA] --> B[Domain Control Validation]
    B --> C[DNS TXT token]
    B --> D[HTTP well known token]
    B --> E[Email to role address]
    C --> F[Operational control proven]
    D --> F
    E --> F
    F --> G[CA signs certificate]
    G --> H[Registrar delegation trust link]
```
