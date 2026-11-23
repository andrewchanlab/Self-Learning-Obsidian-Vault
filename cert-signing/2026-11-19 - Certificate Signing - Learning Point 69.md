---
title: "2026-11-19 - Certificate Signing - Learning Point 69"
tags:
  - learning
  - cert-signing
created: 2026-11-19
---

# Certificate Signing in Practice: Watching a Local CA Sign and Then Verifying It End to End

## English

The most educational way to understand signing is to do it once by hand, slowly, and then break it on purpose. Start a small local CA: generate a CA key, make a self-signed CA certificate, then sign a leaf CSR with it. The single command that does the signing is roughly `openssl x509 -req -in leaf.csr -CA ca.crt -CAkey ca.key -CAcreateserial -days 365 -out leaf.crt`. Each flag maps directly onto a concept: `-CA` supplies the CA certificate (whose subject becomes the issued certificate's issuer and whose public key verifies it); `-CAkey` supplies the CA private key that actually performs the signature; `-CAcreateserial` creates a small serial-number file so each issued certificate gets a unique serial; `-days` sets the validity window. Nothing magical happens — OpenSSL hashes the leaf's TBS (to-be-signed) bytes and signs that hash with the CA key.

Once the leaf exists, verify it in two independent ways. First, check that the leaf's issuer name equals the CA's subject name and that the leaf's signature verifies under the CA's public key: `openssl verify -CAfile ca.crt leaf.crt` should print `leaf.crt: OK`. Second, prove to yourself that the signature is really doing work by tampering with the certificate: flip one byte in the subject field (or re-encode with a typo in the CN) and run the same verify command. It must fail with a signature-verification error, not a name error. That failure is the whole point — the signature covers the data, so any change to the data invalidates it.

Next, exercise the parts that usually confuse people. Add an intermediate: sign a second CA certificate with the root, then sign the leaf with the intermediate. Now `openssl verify -CAfile root.crt -untrusted intermediate.crt leaf.crt` should succeed, while omitting `-untrusted` should fail with `unable to get local issuer certificate`. This is exactly the error you see in the real world when a server forgets to send the intermediate — nothing is wrong with the signature, the verifier simply cannot find the path to a trusted anchor.

Finally, inspect what was actually signed. `openssl x509 -in leaf.crt -noout -text` shows the serial, issuer, subject, validity, extensions, and the signature algorithm OID. Compare the `Signature Algorithm` at the top of the certificate with the `Signature Algorithm` inside the TBS — the outer one should agree with the inner one, with the exception of RSASSA-PSS, where the outer identifier names the PSS scheme and the TBS field carries the hash and signature parameters. Also run `openssl asn1parse -in leaf.crt` to see the raw structure and locate the BIT STRING that holds the signature bytes. Seeing the signature as a concrete blob of bytes, not an abstraction, removes most of the mystery.

Keep the whole exercise in a scratch directory and script it, because you will want to repeat it. The value is not in the commands themselves but in the sequence: sign, verify cleanly, tamper and watch it fail, remove the intermediate and watch path-building fail, then decode the bytes. After one pass of that loop, every error message you meet in production has a place to land.

## 中文

要真正理解簽署，最有效的做法是親手做一次、慢慢做，然後故意把它弄壞。先建立一個小型本機 CA：產生 CA 私鑰、做一張自簽名的 CA 憑證，然後用它簽一張 leaf CSR。真正執行簽署的指令大致是 `openssl x509 -req -in leaf.csr -CA ca.crt -CAkey ca.key -CAcreateserial -days 365 -out leaf.crt`。每個旗標都直接對應一個概念：`-CA` 提供 CA 憑證（其主體成為簽出憑證的簽發者，其公鑰用來驗證）；`-CAkey` 提供真正執行簽章的 CA 私鑰；`-CAcreateserial` 會建立一個小小的序號檔，讓每張簽出的憑證都有唯一序號；`-days` 設定有效期間。整個過程沒有魔法——OpenSSL 把 leaf 的 TBS（to-be-signed，待簽署位元組）做雜湊，再用 CA 金鑰對該雜湊簽章。

leaf 產生之後，用兩種彼此獨立的方式驗證。第一，檢查 leaf 的簽發者名稱是否等於 CA 的主體名稱，以及 leaf 的簽章能否用 CA 公鑰驗證透過：`openssl verify -CAfile ca.crt leaf.crt` 應該印出 `leaf.crt: OK`。第二，向自己證明簽章真的在發揮作用：去竄改憑證——把 subject 欄位改掉一個位元組（或在 CN 裡打個錯字後重新編碼），再跑同一個驗證指令。它必須以簽章驗證錯誤失敗，而不是名稱錯誤。這個失敗正是重點——簽章涵蓋了資料，所以資料一改，簽章就失效。

接著，演練最容易令人困惑的部分。加入一層中繼：用 root 簽一張中繼 CA 憑證，再用中繼簽 leaf。此時 `openssl verify -CAfile root.crt -untrusted intermediate.crt leaf.crt` 應該成功，而省略 `-untrusted` 就應該以 `unable to get local issuer certificate` 失敗。這正是現實中伺服器忘記送中繼憑證時看到的錯誤——簽章本身沒問題，只是驗證方找不到通往受信任錨點的路徑。

最後，檢視到底簽了什麼。`openssl x509 -in leaf.crt -noout -text` 會顯示序號、簽發者、主體、有效期間、擴充欄位與簽章演算法 OID。把憑證最上方的 `Signature Algorithm` 與 TBS 內部的 `Signature Algorithm` 相比——外層的應該與內層的一致，唯一的例外是 RSASSA-PSS：外層的識別碼標示 PSS 方案，TBS 欄位則載明雜湊與簽章參數。也可以跑 `openssl asn1parse -in leaf.crt` 看原始結構，找出存放簽章位元組的那個 BIT STRING。把簽章看成具體的一團位元組、而不是抽象概念，大部分神秘感就消失了。

把整個練習放在暫存目錄裡並寫成指令碼，因為你日後一定會重複做。價值不在指令本身，而在順序：簽署、乾淨驗證、竄改後看它失敗、拿掉中繼後看路徑建立失敗、最後解碼位元組。跑過一輪之後，你在生產環境遇到的每個錯誤訊息都有位置可以安放。

## Key Takeaway

Signing is best learned by doing it once with a local CA, then deliberately breaking the chain and the bytes to see exactly which check fails.

## Related Concepts
- openssl x509 -req
- openssl verify

## Diagram
```mermaid
flowchart TD
    A[Generate CA key and self signed CA cert] --> B[Generate leaf key and CSR]
    B --> C[Sign leaf CSR with CA cert and CA key]
    C --> D[Leaf cert issued with unique serial and validity]
    D --> E[Verify leaf against CA file]
    E --> F[Result OK]
    D --> G[Tamper leaf subject byte]
    G --> H[Verify fails signature error]
```
