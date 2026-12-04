---
title: "2026-12-05 - Certificate Signing - Learning Point 119"
tags:
  - learning
  - cert-signing
created: 2026-12-05
---

# The Signature Is Checked Locally: Why No Network Call Is Required to Trust a Certificate

## English

One of the most counterintuitive facts about TLS is that verifying a certificate's signature requires no network access at all. The client already has the issuer's public key — either because the issuer's certificate was sent in the chain, or because the issuer is a root already present in the local trust store. With that public key in hand, the client can verify the signature over the TBS bytes entirely offline, using nothing but the certificate file and a hash function. There is no call to the CA, no 'is this real?' query, no callback to a signing service. The trust decision is a local computation.

This is why certificate pinning works, why offline environments can still validate certificates, and why a compromised CA does not automatically compromise every client immediately. The signature is a self-contained proof: given the issuer's public key and the certificate bytes, the math either checks out or it does not. The client does not need to trust the network path it received the certificate over, because the signature is what authenticates the content, not the transport. An attacker who intercepts the certificate in transit cannot forge a new one without the issuer's private key, so the signature is a defence that survives a hostile network.

The network does enter the picture in two places, but neither is signature verification itself. First, revocation checking — CRL downloads or OCSP queries — may require network access, though OCSP stapling lets the server supply a signed revocation response so the client does not have to fetch it. Second, the initial distribution of root CA certificates happens out-of-band: operating systems and browsers ship with a curated set of roots, updated through their normal software update channels. Once those roots are in place, every subsequent verification is local. This is why trust stores are such a critical piece of infrastructure — they are the seed from which all offline verification grows.

A practical consequence is that you can test certificate verification in an air-gapped lab. Copy the certificate chain and the trust store to an isolated machine, and openssl verify will produce the same answer it would on a networked host. This is enormously useful for debugging: you can reproduce a customer's 'certificate invalid' error without needing access to their network, as long as you have the same chain and trust store. It also means that a certificate that verifies on one machine and fails on another is almost always a trust store difference, not a network problem — a missing root, an outdated bundle, or a platform-specific policy.

The deeper lesson is that trust in PKI is not established by asking the CA at verification time. It is established by a chain of local computations, each anchored in a root that was installed by some earlier, out-of-band process. The signature is the mechanism that makes this possible: it turns a remote authority's endorsement into a fact that any client can check without contacting that authority. Understanding this changes how you debug — you stop looking for network failures and start looking at which root or intermediate is missing from the verifier's store.

## 中文

關於 TLS，最反直覺的事實之一，是驗證憑證簽名完全不需要網路。客戶端手上已經有簽發者的公鑰——可能是因為簽發者的憑證隨著鏈一起送來，也可能是因為簽發者本身就是本機信任儲存裡已有的根憑證。有了這把公鑰，客戶端就能完全離線地驗證 TBS 位元組上的簽名，只需要憑證檔案與一個雜湊函式。不會打電話給 CA，不會問「這是不是真的？」，也不會回呼某個簽名服務。信任的決定是一次本機運算。

這就是為什麼憑證釘選（certificate pinning）行得通、為什麼離線環境依然能驗證憑證，以及為什麼一個被攻破的 CA 不會立刻連累每一個客戶端。簽名是一份自足的證明：給定簽發者的公鑰與憑證位元組，數學要嘛透過、要嘛不透過。客戶端不需要信任它收到憑證的那條網路路徑，因為認證內容的是簽名，而不是傳輸通道。中途攔截憑證的攻擊者，沒有簽發者的私鑰就無法偽造一張新的，所以簽名是一種能在敵意網路中存活的防禦。

網路只在兩個地方登場，但兩者都不是簽名驗證本身。第一，吊銷檢查——下載 CRL 或查詢 OCSP——可能需要網路，不過 OCSP stapling 讓伺服器附上一份已簽名的吊銷回應，客戶端就不必自己去抓。第二，根 CA 憑證的初次散佈是走外帶通道（out-of-band）的：作業系統與瀏覽器內建一組精選的根憑證，透過正常的軟體更新管道維護。一旦這些根憑證就位，之後每一次驗證都是本機的。這就是為什麼信任儲存是那麼關鍵的基礎設施——它是所有離線驗證賴以生長的種子。

實務上的後果是：你可以在氣隙（air-gapped）實驗室裡測試憑證驗證。把憑證鏈與信任儲存複製到一臺隔離的機器，openssl verify 會給出與連網主機相同的答案。這對除錯極為有用：只要你有相同的鏈與信任儲存，就能重現客戶的「憑證無效」錯誤，而不需要進入他們的網路。這也意味著，一張憑證在某臺機器上驗得過、在另一臺上驗不過，幾乎總是信任儲存的差異，而不是網路問題——少了某個根、套件包太舊，或平臺特定的政策。

更深的教訓是：PKI 的信任並不是在驗證時向 CA 詢問才建立起來的。它是由一連串本機運算建立起來的，每一環都錨定在某個更早、走外帶流程安裝的根憑證上。簽名正是讓這件事成為可能的機制：它把遠端權威的背書，轉換成任何客戶端都能查證、且無需聯絡該權威的事實。理解這一點會改變你的除錯方式——你不再找網路故障，而是開始檢查驗證器的儲存裡少了哪個根或中繼憑證。

## Key Takeaway

Certificate signature verification is a purely local computation against a pre-installed trust anchor, so a verification failure almost always points to a trust store or chain problem, not a network one.

## Related Concepts
- Local trust store
- Offline certificate verification

## Diagram
```mermaid
flowchart TD
    A[Client receives certificate chain] --> B[Extract issuer public key]
    B --> C[Root in local trust store]
    B --> D[Issuer cert in chain]
    C --> E[Verify signature over TBS bytes offline]
    D --> E
    E --> F{Signature valid}
    F -->|yes| G[Trust certificate locally]
    F -->|no| H[Reject certificate]
    G --> I[Optional revocation check online separate]
```
