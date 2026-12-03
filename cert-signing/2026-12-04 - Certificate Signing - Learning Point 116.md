---
title: "2026-12-04 - Certificate Signing - Learning Point 116"
tags:
  - learning
  - cert-signing
created: 2026-12-04
---

# Reproducing a CA's Signature Check Locally With openssl

## English

One of the most useful habits in certificate work is to reproduce the verifier's core check yourself, without a browser or a server. The check is: take the certificate, extract the TBS bytes, extract the signature and the signature algorithm, take the issuer's public key, and verify. openssl gives you the pieces to do this in a few commands, and doing it once makes the whole abstraction concrete.

The simplest path is openssl verify, which takes a chain file and a trusted CA file and reports whether the leaf chains to a trusted root. This bundles path building, signature verification, and policy checks into one answer, which is convenient but opaque when it fails. To isolate the signature check, use openssl x509 -in leaf.pem -noout -pubkey to see the leaf's public key, and openssl x509 -in issuer.pem -noout -pubkey to see the issuer's public key; those are different keys, and confusing them is a common beginner error.

To verify the signature specifically, openssl dgst -verify issuer_pubkey.pem -signature sig.bin tbs.bin lets you check a detached signature over a TBS file. Extracting the TBS bytes from a certificate is the fiddly part, and no openssl x509 release offers a dedicated flag for it; the practical route is openssl asn1parse -in cert.pem -strparse 4 -out tbs.bin, which parses the outer SEQUENCE and writes out the first inner element, the tbsCertificate, as raw DER bytes. (Offset 4 works because the tbsCertificate is always the first element inside the certificate's top-level SEQUENCE.) The point is not to memorise the incantation but to understand that the signature is a function of (TBS bytes, issuer private key) and is checked with (TBS bytes, signature, issuer public key).

A second useful command is openssl x509 -in cert.pem -noout -fingerprint -sha256, which prints a hash of the whole certificate. This is not the same as the signature, but it is a quick way to confirm you are looking at the same object as someone else. If two people's fingerprints match, they are looking at the same DER bytes; if not, they are looking at different certificates, and no amount of signature debugging will reconcile them.

Finally, openssl s_client -connect host:443 -showcerts lets you see the chain a server actually sends. Comparing that to what you expect to be signed is where most real-world debugging happens: the signature is fine, but the served chain is incomplete or in the wrong order. Building the habit of checking the served chain separately from the signed leaf turns a vague 'certificate error' into a specific, fixable problem.

## 中文

憑證工作中最有用的習慣之一，就是自己重現驗證者的核心檢查，不靠瀏覽器或伺服器。這個檢查是：取得憑證、抽出 TBS 位元組、抽出簽章與簽章演算法、取得簽發者的公開金鑰，然後驗證。openssl 提供幾個指令就能完成這件事，做過一次，整個抽象概念就會變得具體。

最簡單的路徑是 openssl verify，它接受一個鏈檔案與一個受信任 CA 檔案，回報葉憑證是否鏈到受信任的根。這把路徑建立、簽章驗證與政策檢查綁成一個答案，方便但失敗時不透明。要單獨隔離簽章檢查，可用 openssl x509 -in leaf.pem -noout -pubkey 看葉憑證的公開金鑰，用 openssl x509 -in issuer.pem -noout -pubkey 看簽發者的公開金鑰；這是兩把不同的金鑰，把它們搞混是常見的初學者錯誤。

要專門驗證簽章，openssl dgst -verify issuer_pubkey.pem -signature sig.bin tbs.bin 讓你檢查對 TBS 檔案的分離式簽章。從憑證中抽出 TBS 位元組是最麻煩的部分，而且沒有任何一版 openssl x509 為此提供專用旗標；實際做法是 openssl asn1parse -in cert.pem -strparse 4 -out tbs.bin —— 它解析最外層的 SEQUENCE，並把第一個內部元素（即 tbsCertificate）以原始 DER 位元組寫出。（偏移量 4 之所以成立，是因為 tbsCertificate 永遠是憑證最外層 SEQUENCE 內的第一個元素。）重點不是背誦咒語，而是理解簽章是（TBS 位元組、簽發者私鑰）的函數，並用（TBS 位元組、簽章、簽發者公開金鑰）來檢查。

第二個有用的指令是 openssl x509 -in cert.pem -noout -fingerprint -sha256，它印出整張憑證的雜湊。這與簽章不同，但可以快速確認你和別人看的是同一個物件。若兩人的指紋相同，他們看的是同一批 DER 位元組；若不同，他們看的是不同的憑證，再怎麼除錯簽章也無法調和。

最後，openssl s_client -connect host:443 -showcerts 讓你看到伺服器實際送出的鏈。把它與你預期被簽署的內容相比，就是大多數真實世界除錯的所在：簽章沒問題，但送出的鏈不完整或順序錯誤。養成把送出的鏈與已簽署的葉憑證分開檢查的習慣，就能把模糊的「憑證錯誤」變成具體、可修正的問題。

## Key Takeaway

Reproducing the signature check locally with openssl separates 'signature is wrong' from 'chain is incomplete' from 'wrong object entirely'.

## Related Concepts
- openssl verify
- openssl s_client

## Diagram
```mermaid
flowchart TD
    A[Certificate PEM] --> B[Extract TBS bytes]
    A --> C[Extract signature]
    A --> D[Extract signature algorithm]
    E[Issuer certificate PEM] --> F[Extract issuer public key]
    B --> G[openssl dgst verify]
    C --> G
    D --> G
    F --> G
    G --> H[Signature valid or invalid]
```
