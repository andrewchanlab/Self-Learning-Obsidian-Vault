---
title: "2026-11-29 - Certificate Signing - Learning Point 104"
tags:
  - learning
  - cert-signing
created: 2026-11-29
---

# What a Browser Actually Checks Before It Says 'Secure': A Verification Checklist You Can Reproduce

## English

When a browser shows a padlock, it has run a sequence of checks that you can reproduce yourself with openssl and a bit of patience. Understanding the checklist turns certificate problems from mysterious into mechanical. The checks are roughly: build a chain from the leaf to a trusted root; verify each signature in that chain; check that every certificate in the chain is within its validity window at the current time; check that the leaf's subject (or, in practice, its Subject Alternative Name extension) matches the hostname you typed; and check that the leaf is not revoked, either via a CRL, an OCSP response, or a stapled OCSP response. If any of these fails, the padlock does not appear.

Chain building is the subtlest step. The client has a set of trust anchors (the roots in its store) and a set of untrusted certificates (what the server sent). It must find a path from the leaf up to some anchor, using the Authority Key Identifier and Issuer fields as hints. If the server omitted an intermediate, the path cannot be completed and the client reports an unknown issuer. If two intermediates share a subject name (for example, after a cross-signing), the client may pick the wrong one and fail even though a valid path exists; this is why chain order and completeness matter.

Signature verification is the part people assume is the hard bit, but it is the most deterministic: for each link, take the child's TBS bytes, hash them with the algorithm named in the child's signatureAlgorithm field, and verify the result against the parent's public key. Validity is a clock comparison, and it is where clock skew bites: a certificate that is valid for the next ninety days is still invalid if the client's clock is five minutes behind and the NotBefore is in the future. Hostname matching is a string comparison against the SAN entries, with wildcard rules that only match a single leftmost label.

Revocation is the weakest link in practice because it depends on the client actually fetching or receiving fresh revocation information. Browsers use a mix of CRLs, OCSP, and vendor-specific mechanisms, and many fail open (treat as not revoked) when the check cannot be completed, which is why revocation is often described as best-effort. OCSP stapling moves the fetch to the server, which fetches a signed, time-stamped revocation response and staples it to the handshake, removing the client's dependency on reaching the CA directly.

You can walk the whole checklist yourself. openssl s_client -connect host:443 -servername host -showcerts gives you the chain the server sends. openssl verify -CAfile root.pem -untrusted intermediates.pem leaf.pem runs the chain and signature checks. openssl x509 -noout -dates -subject -ext subjectAltName shows the validity window and names. Comparing what your tools report against what the browser reports is the fastest way to learn why a certificate that 'looks fine' is being rejected.

## 中文

當瀏覽器顯示鎖頭圖示時，它已經跑完一連串檢查，而這些檢查你自己用 openssl 加點耐性也能重現。理解這份清單，會讓憑證問題從神秘莫測變成機械式可推。檢查大致是：從 leaf 建立一條通往受信任根憑證的鏈；驗證鏈上每一個簽章；檢查鏈上每張憑證在當前時間都落在有效期內；檢查 leaf 的主體（實際上通常是它的 Subject Alternative Name 擴充欄位）符合你輸入的主機名；以及檢查 leaf 未被撤銷，無論是透過 CRL、OCSP 回應，還是 stapled OCSP 回應。任何一項失敗，鎖頭就不會出現。

建立鏈是最微妙的一步。客戶端有一組信任錨（它儲存庫裡的根憑證）與一組不受信任的憑證（伺服器送來的那些）。它必須用 Authority Key Identifier 與 Issuer 欄位作為提示，從 leaf 往上找到通往某個錨的路徑。如果伺服器漏送某張中繼憑證，路徑就無法完成，客戶端會回報未知簽發者。如果兩張中繼憑證共用同一個主體名稱（例如交叉簽署之後），客戶端可能選錯一張而失敗，即使其實存在有效路徑；這就是為什麼鏈的順序與完整性如此重要。

簽章驗證是人們以為最難的部分，但其實它最確定：對每一條連結，取出子憑證的 TBS 位元組，用子憑證 signatureAlgorithm 欄位指定的演演算法雜湊，再拿結果對父憑證的公鑰驗證。有效期是時鐘比較，也是時鐘偏差咬人的地方：一張未來九十天內有效的憑證，如果客戶端時鐘慢五分鐘而 NotBefore 在未來，仍然無效。主機名比對是對 SAN 條目做字串比對，萬用字元規則只匹配最左邊一個標籤。

撤銷在實務上是最弱的一環，因為它依賴客戶端真的去抓取或收到新鮮的撤銷資訊。瀏覽器混用 CRL、OCSP 與廠商特定機制，而許多在檢查無法完成時會 fail open（當作未撤銷），這就是為什麼撤銷常被形容為盡力而為。OCSP stapling 把抓取動作移到伺服器端：伺服器去抓一份已簽署、帶時間戳的撤銷回應，釘在手握手上，消除客戶端必須直接連到 CA 的依賴。

你可以自己走完整份清單。openssl s_client -connect host:443 -servername host -showcerts 給你伺服器送出的鏈。openssl verify -CAfile root.pem -untrusted intermediates.pem leaf.pem 跑鏈與簽章檢查。openssl x509 -noout -dates -subject -ext subjectAltName 顯示有效期與名稱。把你工具回報的內容與瀏覽器回報的內容一比，就是學會「看起來沒問題」的憑證為何被拒的最快方法。

## Key Takeaway

A padlock is the output of a specific checklist — chain building, signature verification, validity window, hostname match, and revocation — and each item can be reproduced and debugged with openssl.

## Related Concepts
- openssl verify
- OCSP stapling

## Diagram
```mermaid
flowchart TD
    A[Browser connects] --> B[Build chain to trusted root]
    B --> C[Verify each signature]
    C --> D[Check validity window]
    D --> E[Match hostname to SAN]
    E --> F[Check revocation CRL OCSP]
    F --> G{All checks pass}
    G --> H[Show padlock]
    G --> I[Warn insecure]
```
