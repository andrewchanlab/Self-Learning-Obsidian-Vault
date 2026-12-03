---
title: "2026-11-28 - Certificate Signing - Learning Point 101"
tags:
  - learning
  - cert-signing
created: 2026-11-28
---

# Reading a Signing Error in the Wild: A Field Guide to the Messages You Will Actually See

## English

When certificate signing goes wrong, the error message you see is rarely the error you need to fix. A browser says 'Your connection is not private' and offers a code like NET::ERR_CERT_AUTHORITY_INVALID; a command-line tool says 'unable to get local issuer certificate'; a server log says 'x509: certificate signed by unknown authority'. These messages are the verifier's summary of a failure that happened somewhere in a chain of checks, and the summary often points at the wrong layer. Learning to read these messages as a diagnostic starting point rather than a verdict is one of the most useful skills in certificate work.

Start with the distinction between 'cannot build a chain' and 'chain built but rejected'. 'Unable to get local issuer certificate' and 'certificate signed by unknown authority' both mean the verifier could not find a path from the leaf certificate to a trust anchor it recognises. The most common cause is a missing intermediate certificate on the server, which the verifier cannot fetch on its own. The second most common cause is a trust store that does not contain the root the chain terminates at — common on minimal container images, older Java runtimes, and systems where the trust store was updated but the application was not restarted. A quick way to tell these apart is to run openssl s_client against the server and look at the chain it prints: if only one certificate appears, the intermediate is missing; if the full chain appears but verification still fails, the problem is on the verifier's side.

A different family of errors means the chain was built but a check failed. 'Certificate has expired' or 'certificate is not yet valid' means the validity window check failed; the fix is almost always a clock problem on one side or the other, not a signing problem. 'Hostname mismatch' or 'certificate is not valid for the requested name' means the subject alternative names do not cover the name the client used; this is a signing-time decision, not a runtime one, and the fix is to re-issue with the correct SANs. 'Self-signed certificate in certificate chain' means the server sent its own self-signed certificate as if it were an intermediate; this usually happens when a test certificate was deployed to production by mistake, or when a server is configured to send the full chain including the root. Each of these messages points at a specific field or a specific link in the chain, and the diagnostic work is to map the message back to the field.

The hardest errors are the ones that look like signing errors but are not. 'SSL_ERROR_BAD_CERT_DOMAIN' can appear when the certificate is fine but the client is connecting through a proxy that rewrote the hostname. 'ERR_CERT_COMMON_NAME_INVALID' can appear on very old clients that still check the Common Name field instead of the SAN extension, even though modern CAs no longer put the hostname in CN. 'ERR_CERT_REVOKED' means the verifier successfully checked revocation and found the certificate on a CRL or an OCSP response — but it can also appear when the verifier could not reach the revocation service and the client is configured to fail closed. In each case, the message is true but incomplete, and the real cause lives one layer away from where the message points.

The practical discipline is to reproduce the failure with a tool that shows you the chain and the checks separately. openssl s_client -connect host:443 -showcerts prints the chain the server sends; openssl verify -CAfile root.pem -untrusted intermediate.pem leaf.pem runs the verification step independently; and openssl x509 -text -noout -in cert.pem shows every field the verifier will read. Running these three commands in sequence turns a vague browser error into a specific, reproducible fact: which certificate is missing, which field is wrong, or which check is failing. That habit — reproduce, isolate, then fix — is worth more than memorising any particular error string, because the strings change between browsers and libraries while the underlying checks do not.

## 中文

當憑證簽署出錯時，你看到的錯誤訊息很少是你需要修的那個錯誤。瀏覽器說「你的連線並非私人連線」，並給出像 NET::ERR_CERT_AUTHORITY_INVALID 的代碼；命令列工具說「unable to get local issuer certificate」；伺服器日誌說「x509: certificate signed by unknown authority」。這些訊息是驗證者對一連串檢查中某處失敗的摘要，而摘要往往指向錯誤的層。學會把這些訊息當作診斷起點而非判決，是憑證工作中最有用的技能之一。

先從「無法建立鏈」與「鏈建立了但被拒絕」的區別入手。「Unable to get local issuer certificate」與「certificate signed by unknown authority」都表示驗證者無法從葉憑證找到一條通往它認可的信任錨的路徑。最常見的原因是伺服器缺少中繼憑證，驗證者無法自行抓取。第二常見的原因是信任儲存庫不含鏈所終止的根——在精簡容器映像、較舊的 Java 執行環境，以及信任儲存庫已更新但應用程式未重啟的系統上很常見。區分兩者的快速方法是對伺服器執行 openssl s_client，看它印出的鏈：如果只出現一張憑證，就是缺中繼；如果完整鏈出現但驗證仍失敗，問題就在驗證者那一邊。

另一類錯誤表示鏈建立了但某項檢查失敗。「Certificate has expired」或「certificate is not yet valid」表示有效期窗口檢查失敗；修正幾乎總是某一邊的時鐘問題，而不是簽署問題。「Hostname mismatch」或「certificate is not valid for the requested name」表示主體別名（SAN）不涵蓋客戶端使用的主機名稱；這是簽署時的決定而非執行時的，修法是帶正確 SAN 重新簽發。「Self-signed certificate in certificate chain」表示伺服器把自己的自簽憑證當成中繼送出；這通常發生在測試憑證誤部署到生產，或伺服器被設定成送出包含根的完整鏈。這些訊息各自指向某個特定欄位或鏈上的某個特定環節，診斷工作就是把訊息映射回欄位。

最難的錯誤是那些看起來像簽署錯誤但其實不是的。「SSL_ERROR_BAD_CERT_DOMAIN」可能出現在憑證沒問題、但客戶端經由改寫了主機名稱的代理連線時。「ERR_CERT_COMMON_NAME_INVALID」可能出現在仍檢查 Common Name 欄位而非 SAN 擴展的極舊客戶端上，即使現代 CA 已不再把主機名稱放進 CN。「ERR_CERT_REVOKED」表示驗證者成功檢查了吊銷並在 CRL 或 OCSP 回應中找到該憑證——但當驗證者無法連上吊銷服務而客戶端被設定為失敗即關閉時，它也可能出現。每個案例中，訊息都是真的但不完整，真正的原因住在訊息所指之處的隔壁一層。

實務上的紀律，是用能把鏈與檢查分開顯示的工具重現故障。openssl s_client -connect host:443 -showcerts 印出伺服器送出的鏈；openssl verify -CAfile root.pem -untrusted intermediate.pem leaf.pem 獨立執行驗證步驟；openssl x509 -text -noout -in cert.pem 顯示驗證者會讀取的每一個欄位。依序執行這三條指令，能把模糊的瀏覽器錯誤變成具體、可重現的事實：缺哪張憑證、哪個欄位錯了、哪項檢查失敗。這個習慣——先重現、再隔離、然後修正——比記住任何特定錯誤字串更有價值，因為字串會隨瀏覽器與函式庫改變，而底層的檢查不會。

## Key Takeaway

Certificate error messages are summaries, not diagnoses; the real skill is reproducing the failure with tools that show the chain and each check separately.

## Related Concepts
- openssl s_client
- Chain building versus chain validation

## Diagram
```mermaid
flowchart TD
    A[Signing Error Message] --> B[Read As Diagnostic Start]
    B --> C{Cannot Build Chain}
    B --> D{Chain Built But Rejected}
    C --> E[Missing Intermediate On Server]
    C --> F[Missing Root In Trust Store]
    D --> G[Validity Window Check Failed]
    D --> H[Clock Problem On A Side]
    E --> I[Run openssl s client To Inspect Chain]
    F --> I
    G --> H
```
