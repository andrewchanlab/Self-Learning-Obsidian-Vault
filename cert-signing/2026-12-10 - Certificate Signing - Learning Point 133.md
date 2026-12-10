---
title: "2026-12-10 - Certificate Signing - Learning Point 133"
tags:
  - learning
  - cert-signing
created: 2026-12-10
---

# Why a Signed Certificate Is Not Yet a Served Certificate: The Server-Side Assembly Job

## English

There is a step between 'the CA signed my certificate' and 'the browser trusts my server' that catches almost everyone the first time: the certificate the CA gives you is a single leaf certificate, but the browser needs a chain. The CA does its job perfectly — it signs a leaf — and then hands you back a file that is, on its own, unusable for a TLS handshake. The server must send the leaf plus the intermediate certificate(s) that link it to a root the client already trusts. The root itself is usually omitted because the client already has it in its trust store.

The reason this trips people up is that the signature is mathematically correct but the chain is incomplete. When a browser receives only the leaf, it tries to build a path from the leaf to a trusted root. It knows the root (it is in the trust store), but it has no idea which intermediate signed the leaf — the leaf's issuer field names the intermediate, but the intermediate's public key is not present. The browser cannot fetch it (well, it might try AIA — Authority Information Access — fetching, but that is unreliable and increasingly disabled), so it gives up and reports an error like 'unable to get local issuer certificate' or a generic chain-building failure.

This is why the file you install on the server is almost always a concatenation: leaf first, then intermediates, in order from the leaf up toward the root. The order matters because some servers and clients expect to read the chain top-down from the leaf. If you reverse the order, some clients will still cope, but others will pick the wrong certificate as the leaf and fail. The safe convention is: your certificate first, then the intermediate(s) that signed it, then nothing else.

A common second mistake is to include the root certificate. This is usually harmless but wastes bytes, and in some strict configurations it can confuse clients that already trust the root (they may treat the redundant root as a hint that something is off). The general rule: send everything between the leaf and the root — the intermediates — and let the client supply the root itself from its own trust store.

Why does the CA not just give you the full chain automatically? Some do, in the form of a bundle or a PKCS#7 file. But many CAs hand back only the leaf and expect you to download the intermediate separately from their repository. The CA's reasoning is that the intermediate is a long-lived, stable artefact that rarely changes, while the leaf changes on every renewal. Either way, the operational takeaway is the same: after receiving a signed certificate, you must assemble the chain yourself, verify it locally (for example with `openssl verify -untrusted intermediate.pem leaf.pem`), and only then deploy it. Signing is the CA's job; chain assembly is yours.

## 中文

在「CA 簽好了我的憑證」與「瀏覽器信任我的伺服器」之間，有一步幾乎每個人在第一次都會踩到：CA 交給你的是一張單一的終端憑證（leaf），但瀏覽器需要的是一條鏈。CA 完美地完成了它的工作——簽了一張終端憑證——然後交回一個單獨拿來做 TLS 握手根本用不了的檔案。伺服器必須送出終端憑證，加上把它連到客戶端已信任之根憑證的中繼憑證。根憑證本身通常省略，因為客戶端的信任儲存庫裡已經有了。

這件事之所以容易出錯，是因為簽章在數學上完全正確，但鏈是不完整的。當瀏覽器只收到終端憑證，它會嘗試從終端憑證建立一條通往已信任根憑證的路徑。它認識那個根（就在信任儲存庫裡），但它完全不知道是哪個中繼憑證簽了終端憑證——終端憑證的 issuer 欄位雖然寫著中繼憑證的名字，但中繼憑證的公鑰並不在場。瀏覽器無法自行取得它（它或者會嘗試 AIA——Authority Information Access——去抓取，但這並不可靠，而且越來越常被關閉），於是它放棄，並回報類似「unable to get local issuer certificate」或一般性的鏈建立失敗。

這就是為何你安裝到伺服器上的檔案幾乎總是一個拼接檔：終端憑證在前，然後是中繼憑證，由終端憑證往上朝根憑證的方向排列。順序很重要，因為有些伺服器和客戶端期望從終端憑證開始由上而下讀取這條鏈。如果你把順序倒過來，有些客戶端仍能應付，但另一些會把錯的憑證當成終端憑證而失敗。安全的慣例是：你的憑證在前，然後是簽它的中繼憑證，之後就沒有了。

第二個常見錯誤是把根憑證也放進去。這通常無害，但浪費位元組，而且在某些嚴格設定下會令已經信任該根憑證的客戶端困惑（它們可能把多餘的根憑證視為某種不對勁的提示）。一般規則：送出終端憑證與根憑證之間的一切——也就是中繼憑證——讓客戶端自己從信任儲存庫補上根憑證。

為何 CA 不乾脆自動給你整條鏈？有些會，以 bundle 或 PKCS#7 檔案的形式。但很多 CA 只交回終端憑證，期望你自己去它們的儲存庫下載中繼憑證。CA 的理由是中繼憑證是長壽命、穩定、很少變動的產物，而終端憑證每次續期都會變。無論如何，操作上的重點都一樣：收到已簽署的憑證後，你必須自行組裝鏈、在本機驗證（例如用 `openssl verify -untrusted intermediate.pem leaf.pem`），然後才部署。簽署是 CA 的工作；鏈的組裝是你的工作。

## Key Takeaway

The CA signs a leaf certificate; assembling it into a servable chain with the correct intermediates is a separate, server-side responsibility you must do yourself.

## Related Concepts
- Certificate chain assembly
- Authority Information Access (AIA)

## Diagram
```mermaid
flowchart TD
    A[CA signs leaf certificate] --> B[Server receives leaf only]
    B --> C[Server must assemble chain]
    C --> D[Concatenate leaf first]
    D --> E[Append intermediate certificates]
    E --> F[Omit root certificate]
    F --> G[Client receives full chain]
    G --> H[Client builds path to trusted root]
```
