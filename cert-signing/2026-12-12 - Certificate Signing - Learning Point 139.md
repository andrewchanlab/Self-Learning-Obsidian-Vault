---
title: "2026-12-12 - Certificate Signing - Learning Point 139"
tags:
  - learning
  - cert-signing
created: 2026-12-12
---

# The Revocation Gap: When a Valid Signature Is the Wrong Answer

## English

Here is a scenario that trips up almost everyone learning PKI: a certificate is signed correctly, the chain is intact, the name matches, the clock is fine — and yet the certificate must not be trusted, because the private key was stolen last night. The signature is still mathematically valid. Nothing about the bytes changed. The only thing that changed is a fact in the world: the key is now in the wrong hands. Revocation is the mechanism that tries to communicate this fact, and it is the weakest link in the whole system precisely because it is not part of the signature.

There are two classical ways to publish revocation: Certificate Revocation Lists (CRLs), which are signed files listing revoked serial numbers that clients download periodically, and the Online Certificate Status Protocol (OCSP), where the client asks the CA's responder about one specific certificate in real time. Both have the same flaw from a privacy and reliability standpoint: they require the client to talk to the CA during or after the handshake, which leaks browsing activity and creates a dependency on a third party being up. If the OCSP responder is unreachable, clients historically had to choose between failing open (accept anyway) and failing closed (break the site), and most chose to fail open.

OCSP stapling was invented to fix the privacy and availability problem. Instead of the client asking the CA, the server periodically fetches a signed, time-stamped OCSP response and 'staples' it to the TLS handshake. The client sees a fresh, CA-signed statement that the certificate is not revoked, without ever contacting the CA. This is a genuine improvement, but it depends on the server actually doing the stapling and keeping the response fresh — a misconfigured server can silently staple nothing, and the client is back to square one.

A further wrinkle is the 'soft-fail' problem. Even with stapling, many clients treat a missing or stale revocation response as acceptable, because the alternative is breaking millions of sites whenever a responder hiccups. The result is that revocation is best-effort, not guaranteed. Short-lived certificates are increasingly seen as the real answer: if a certificate expires in hours or days rather than a year, the window during which a stolen key is useful shrinks to something the ecosystem can tolerate, and revocation becomes a nice-to-have rather than the load-bearing wall.

The practical takeaway is that 'signature verifies' and 'certificate is trustworthy right now' are two different questions, and only the second one matters for security. When you build or operate a service, plan for revocation to be slow and unreliable, prefer short lifetimes where you can, and never assume that because the math checks out, the key is still in the right hands.

## 中文

有一個幾乎所有學 PKI 的人都會撞板的場景：一張憑證簽名正確、鏈完整、名稱吻合、時鐘無誤——但這張憑證絕對不能信，因為私鑰昨晚被偷了。簽名在數學上依然有效，位元組完全沒有改變。改變的只是世界中的一個事實：金鑰現在落在錯的人手上。撤銷（revocation）就是嘗試傳達這個事實的機制，而它正是整個系統最弱的一環，正因為它不屬於簽名的一部分。

發佈撤銷有兩種古典方法：憑證撤銷清單（CRL），是由 CA 簽署、列出已撤銷序號、供客戶端定期下載的檔案；以及線上憑證狀態協定（OCSP），由客戶端就某一張憑證即時向 CA 的應答器查詢。兩者在私隱與可靠性上都有同一個缺陷：它們要求客戶端在握手期間或之後與 CA 通訊，既洩露瀏覽活動，也令服務依賴第三方必須在線。若 OCSP 應答器無法連線，客戶端歷史上要在「失敗即放行」與「失敗即拒絕」之間抉擇，而大多數選擇放行。

OCSP stapling 就是為了修正私隱與可用性問題而發明。不再是客戶端去問 CA，而是伺服器定期取得一份由 CA 簽署、附時間戳的 OCSP 回應，並把它「釘」在 TLS 握手中一併送出。客戶端看到一份新鮮、由 CA 簽署的聲明，證明憑證未被撤銷，而全程無需聯絡 CA。這是真正的改善，但前提是伺服器真的做了 stapling 並保持回應新鮮——設定錯誤的伺服器可以靜靜地甚麼都不釘，客戶端又回到原點。

更麻煩的是「軟失敗」問題。即使有 stapling，許多客戶端仍把缺失或過期的撤銷回應視為可接受，因為另一個選擇是每當應答器打嗝就令數百萬網站無法連線。結果是撤銷只是盡力而為，並非保證。短壽命憑證因此日益被視為真正的答案：若憑證幾小時或幾天就到期，而非一年，被盜金鑰可用的窗口就縮小到生態可以容忍的程度，撤銷也由承重牆降格為錦上添花。

實際的教訓是：「簽名驗證通過」與「憑證此刻可信」是兩個不同問題，而只有第二個對安全有意義。當你建立或營運服務時，要預期撤銷既慢且不可靠，盡量偏好短有效期，並且永遠不要因為數學過關就假設金鑰仍在對的人手上。

## Key Takeaway

Revocation lives outside the signature, so a mathematically perfect certificate can still be the wrong one to trust — plan for revocation to be slow and prefer short lifetimes.

## Related Concepts
- OCSP Stapling
- Short-Lived Certificates

## Diagram
```mermaid
flowchart TD
    A[Client connects to server] --> B{Check certificate signature}
    B --> C{Check chain and name and clock}
    C --> D[Signature valid and chain intact]
    D --> E{Is private key compromised}
    E --> F[Key stolen yesterday]
    F --> G[Certificate must not be trusted]
    G --> H[Revocation needed outside signature]
    H --> I[CRL or OCSP or stapling]
```
