---
title: "2026-12-07 - Certificate Signing - Learning Point 125"
tags:
  - learning
  - cert-signing
created: 2026-12-07
---

# Short-Lived Certificates: When Signing Becomes a Runtime Habit Instead of an Annual Event

## English

Traditional certificate signing treats the certificate as a durable asset: you obtain one, install it, and forget about it until a calendar reminder fires months later. Modern infrastructure increasingly rejects that model. Short-lived certificates — valid for hours, minutes, or even seconds — are becoming common in service mesh, workload identity, and cloud platforms, and they fundamentally change what 'signing' means in your system. When certificates expire faster than a human can react, signing must be automated, and the CA becomes a runtime dependency rather than a yearly errand.

The motivation is blast radius. A certificate valid for 90 days gives an attacker who steals the private key up to 90 days of impersonation, minus whatever revocation machinery catches them. Revocation is unreliable in practice: some clients soft-fail on OCSP, some never check, and CRL propagation is slow. A certificate valid for 15 minutes gives the attacker 15 minutes, and revocation becomes almost unnecessary because the certificate expires before most revocation lists would even be fetched. Short lifetimes trade the revocation problem for a signing-availability problem, which is usually the better trade.

The architecture that makes this work is a local issuer. Instead of talking to a public CA on every request, workloads obtain certificates from an internal signing service that sits close to them — often a sidecar, an agent, or a platform API. That issuer is itself authenticated by a trusted chain, so the trust path is: public root → internal CA → workload certificate. The workload never sees the public CA; it sees a local endpoint that signs a CSR and returns a certificate within milliseconds. The security of the whole scheme rests on how that local issuer decides who deserves a certificate, which is typically based on platform identity: Kubernetes service accounts, cloud instance identity documents, SPIFFE IDs, or mTLS from a bootstrap certificate.

This shift has consequences that catch teams off guard. First, clock skew becomes fatal: a certificate valid for five minutes cannot tolerate a two-minute clock drift, so NTP discipline moves from nice-to-have to load-bearing. Second, the signing service becomes a single point of failure — if it is down, every workload fails to renew and the whole fleet degrades within one lifetime window. Third, observability changes: you cannot wait for a monthly expiry report; you need metrics on issuance latency, renewal success rates, and time-to-expiry distributions. Fourth, debugging changes: a certificate captured from a log may already be expired by the time you read it, so you must capture the full chain and the timestamp at which it was served.

Short-lived certificates are not a universal replacement for long-lived ones. Public-facing web certificates still benefit from the auditability and third-party validation of a public CA, and the CA/Browser Forum baseline requirements impose maximum lifetimes that keep public certificates in the days-to-months range. But for internal service-to-service traffic, workload identity, and machine-to-machine authentication, the short-lived model is increasingly the default. The mental shift is to stop thinking of a certificate as a thing you own and start thinking of it as a token you obtain, use, and drop — with signing as a continuously running background process rather than a milestone on a project plan.

## 中文

傳統的憑證簽發把憑證當成長期資產：取得一張、安裝上去，然後等到幾個月後的行事曆提醒才想起來。現代基礎設施越來越不接受這個模型。短命憑證——有效期只有數小時、數分鐘，甚至數秒——在服務網格、工作負載身分與雲端平臺中日漸普遍，而它從根本上改變了「簽發」在系統中的意義。當憑證過期的速度比人反應還快，簽發就必須自動化，CA 也從一年一次的差事變成執行期的依賴。

背後的動機是爆炸半徑。一張有效期 90 天的憑證，讓偷到私鑰的攻擊者最多可冒用 90 天，扣掉撤銷機制抓到他的時間。實務上撤銷並不可靠：有些使用者端在 OCSP 失敗時默默放行、有些根本不查、CRL 傳播又慢。一張有效期 15 分鐘的憑證只給攻擊者 15 分鐘，撤銷幾乎變得不必需，因為憑證在大多數撤銷清單被下載之前就已經過期。短命把撤銷問題換成簽發可用性問題，而這通常是比較好的取捨。

讓這套做法可行的架構是本地簽發者。工作負載不是每個請求都去問公開 CA，而是向靠近自己的內部簽發服務取得憑證——通常是 sidecar、代理程式或平臺 API。那個簽發者本身由受信任的鏈認證，所以信任路徑是：公開根 → 內部 CA → 工作負載憑證。工作負載從不接觸公開 CA；它接觸的是本地端點，該端點簽署 CSR 並在數毫秒內回傳憑證。整個機制的安全性取決於本地簽發者如何判斷誰值得拿到憑證，通常依據平臺身分：Kubernetes service account、雲端執行個體身分檔案、SPIFFE ID，或由啟動憑證建立的 mTLS。

這個轉變有一些讓團隊措手不及的後果。第一，時鐘偏移變得致命：有效期五分鐘的憑證承受不了兩分鐘的時鐘漂移，所以 NTP 紀律從「有最好」變成「不可或缺」。第二，簽發服務成為單點故障——它一掛，所有工作負載都無法續期，整個機群在一個生命週期內就開始退化。第三，可觀測性改變：你不能等每月過期報告，而需要簽發延遲、續期成功率與剩餘壽命分佈等指標。第四，除錯方式改變：從日誌抓到的憑證，可能在你讀它的時候就已經過期，所以必須連同完整鏈與被送出當下的時間戳一起捕捉。

短命憑證並非長命憑證的萬用替代品。對外網站憑證仍然受益於公開 CA 的可稽核性與第三方驗證，而 CA/Browser Forum 的基線要求也規定了最長效期，讓公開憑證維持在數天到數個月的範圍。但對內部服務對服務流量、工作負載身分與機器對機器認證而言，短命模型正逐漸成為預設。心態上的轉變是：不要再把憑證當成你擁有的東西，而是當成你取得、使用、丟棄的權杖——簽發是持續執行的背景程式，而不是專案計畫上的一個里程碑。

## Key Takeaway

Short-lived certificates turn signing from an annual chore into a runtime dependency, trading revocation unreliability for a new set of availability and clock-discipline requirements.

## Related Concepts
- Workload identity and SPIFFE
- Automated renewal and clock discipline

## Diagram
```mermaid
flowchart TD
    A[Workload] --> B[Local Issuer]
    B --> C[Authenticate Caller]
    C --> D[Sign CSR]
    D --> E[Short Lived Cert]
    E --> A
    B --> F[Internal CA]
    F --> G[Public Root]
    E --> H[Expires Fast]
```
