---
title: "2026-12-06 - Certificate Signing - Learning Point 121"
tags:
  - learning
  - cert-signing
created: 2026-12-06
---

# Signing Is Not the Same as Publishing: How a Signed Certificate Travels From the CA to Your Server

## English

A certificate that has been signed by a CA does not magically appear on your server. Between 'the CA signed the TBS bytes' and 'the browser accepted the handshake' there is a delivery pipeline that is easy to overlook and easy to break. The CA typically returns the certificate in PEM (Base64 with BEGIN/END markers) over an API like ACME, or as a downloadable file from a web portal. That file is the leaf certificate only — it usually does not include the intermediate. The intermediate is published separately by the CA at a well-known URL or bundled in a separate download. Your job as the server operator is to assemble the chain file your server will actually send during the TLS handshake, and to keep the private key safe on the server side. The signature is the CA's job; the assembly and delivery are yours.

Consider the ACME flow with Let's Encrypt. You POST a CSR to a finalize URL, and the server responds with a certificate URL. Fetching that URL returns the leaf certificate in PEM. The intermediate is available from the CA's certificate page or via the 'Link: <...>;rel="up"' header inside the ACME response, which points to the issuer certificate. Many ACME clients (certbot, acme.sh, lego) handle this automatically and write a fullchain.pem alongside a privkey.pem. But if you are using a thin client or a custom script, it is entirely possible to end up with only cert.pem and a browser error that says 'unable to get local issuer certificate'. The signature was valid; the chain was incomplete. This is the most common 'signing' failure in the wild, and it is not a signing failure at all.

Once you have the leaf and the intermediate, the order in the file matters. TLS servers send the chain as a sequence of certificates starting with the leaf and ending with the certificate immediately below the trust anchor. The root is normally omitted because the client already has it in its trust store, and including it wastes bytes and can confuse some clients. The leaf's Issuer must match the next certificate's Subject, and so on up the chain. If you reverse the order, or insert a cross-signed variant in the wrong place, the client's chain-building algorithm may fail to find a path. Some servers (nginx, Apache) accept a single file with the chain concatenated; others (HAProxy, some load balancers) want separate files or a specific PEM bundle format. Reading your server's documentation is not optional here.

The private key never travels with the certificate. The CA only ever saw the public key inside your CSR; the private key stays on your machine (or in your HSM). When you deploy, you copy the certificate and chain to the server, and you ensure the private key is present and readable only by the server process. This separation is the whole point of asymmetric cryptography: the signature is public, the key is private. A common operational mistake is to bundle the key and certificate into a single PFX/P12 file and then check that file into version control — which is a key leak, not a signing problem, but it happens in the same breath as 'deploying the certificate'.

Finally, consider renewal. A signed certificate has a NotAfter date, and renewal means going back through the same pipeline: new CSR (or re-used key), new signature, new leaf, new chain assembly. If your renewal automation only replaces the leaf file and forgets to refresh the intermediate when the CA rotates it, you can end up serving a leaf signed by an intermediate that is no longer the one you are sending. The signature still verifies against the old intermediate if it is still valid, but if the CA has retired that intermediate, clients that no longer trust it will reject the chain. The lesson is that 'signed' is a moment in time, and 'served' is an ongoing operational state that must be kept in sync with it.

## 中文

一張已被 CA 簽署的憑證不會自動出現在你的伺服器上。在「CA 簽了 TBS 位元組」與「瀏覽器接受了握手」之間，有一條運送管道，容易被忽略，也容易被弄壞。CA 通常透過 ACME 之類的 API，或以網頁入口提供下載檔案，以 PEM 格式（帶 BEGIN/END 標記的 Base64）回傳憑證。那個檔案通常只是葉憑證——一般不包含中繼憑證。中繼憑證由 CA 另行發佈在一個已知的 URL，或放在另一個下載包中。作為伺服器營運者，你的工作是組裝伺服器在 TLS 握手時實際會送出的鏈檔案，並確保私鑰安全地留在伺服器端。簽章是 CA 的工作；組裝與運送是你的工作。

以 Let's Encrypt 的 ACME 流程為例。你把 CSR POST 到 finalize URL，伺服器回應一個憑證 URL。抓取該 URL 會回傳 PEM 格式的葉憑證。中繼憑證可從 CA 的憑證頁面取得，或透過 ACME 回應中指向簽發者憑證的 'Link: <...>;rel="up"' 標頭取得。許多 ACME 客戶端（certbot、acme.sh、lego）會自動處理，並在 privkey.pem 旁邊寫出 fullchain.pem。但如果你用的是精簡客戶端或自訂腳本，就完全有可能最後只有 cert.pem，而瀏覽器報出「unable to get local issuer certificate」。簽章是有效的；鏈是不完整的。這是實務上最常見的「簽署」失敗，而它根本不是簽署失敗。

當你有了葉憑證與中繼憑證，檔案中的順序就有關係。TLS 伺服器會以憑證序列送出鏈，從葉憑證開始，到緊接在信任錨點下方的那張憑證為止。根憑證通常省略，因為客戶端已在信任儲存區中擁有它，包含它會浪費位元組，也可能令某些客戶端困惑。葉憑證的 Issuer 必須與下一張憑證的 Subject 相符，如此類推往上。如果你把順序倒轉，或把交叉簽署的版本插錯位置，客戶端的鏈建立演算法可能找不到路徑。有些伺服器（nginx、Apache）接受把鏈串接在單一檔案中；其他（HAProxy、某些負載平衡器）則要分開的檔案或特定的 PEM 套件格式。在這裡，閱讀伺服器文件不是可選項。

私鑰永遠不會與憑證一起運送。CA 只曾在你 CSR 中看到公鑰；私鑰留在你的機器上（或你的 HSM 中）。部署時，你把憑證與鏈複製到伺服器，並確保私鑰存在且只有伺服器程序可讀。這種分離正是非對稱密碼學的重點：簽章是公開的，金鑰是私密的。一個常見的營運錯誤，是把金鑰與憑證打包成單一 PFX/P12 檔案，然後把該檔案簽入版本控制——這是金鑰洩漏，不是簽署問題，但它往往就在「部署憑證」的同一口氣中發生。

最後，想想續期。一張已簽署的憑證有 NotAfter 日期，續期意味著要走同一條管道：新 CSR（或重用金鑰）、新簽章、新葉憑證、新鏈組裝。如果你的續期自動化只替換葉憑證檔案，而當 CA 輪替中繼憑證時忘記更新，你可能會送出由一張你已不再傳送的中繼憑證所簽的葉憑證。若舊中繼仍然有效，簽章仍會對它驗證通過，但如果 CA 已淘汰該中繼，不再信任它的客戶端就會拒絕該鏈。教訓是：「已簽署」是時間中的一刻，而「已送出」是一個持續的營運狀態，必須與之保持同步。

## Key Takeaway

The CA signs the bytes; you assemble and deliver the chain — and most 'signing' failures in production are actually chain assembly or delivery failures on your side.

## Related Concepts
- Fullchain assembly
- ACME finalize and certificate download

## Diagram
```mermaid
flowchart TD
    A[CSR posted to CA] --> B[CA signs TBS bytes]
    B --> C[Leaf certificate returned in PEM]
    C --> D[Fetch intermediate separately]
    D --> E[Order leaf then intermediate]
    E --> F[Write fullchain PEM on server]
    F --> G[Server sends chain in handshake]
    G --> H[Browser validates issuer]
```
