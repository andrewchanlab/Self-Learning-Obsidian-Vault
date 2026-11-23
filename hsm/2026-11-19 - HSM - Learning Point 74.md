---
title: "2026-11-19 - HSM - Learning Point 74"
tags:
  - learning
  - hsm
created: 2026-11-19
---

# The HSM as a Key Escrow Agent: Why Some Keys Are Designed to Be Recoverable

## English

Most HSM doctrine says a key that leaves the boundary is a compromised key. But some regulated systems — encrypted backups, law-enforcement access regimes, corporate succession for signing keys — deliberately require that a key be recoverable by a party other than its day-to-day holder. This is key escrow, and an HSM is often the escrow agent because it can hold a key that is unwrapped only under a policy the HSM itself enforces.

The mechanics matter. A typical design wraps the escrowed key under a public key whose private half lives inside the HSM and is marked non-extractable with a specific usage attribute (for example, only usable for unwrap, never for sign). The custodian who needs the key presents a wrapped blob plus credentials; the HSM checks the policy, unwraps, and hands back a re-wrapped copy for the requester. The plaintext key never appears in host memory, which is the whole point: the escrow agent can release the key without ever seeing it.

This is genuinely different from backup. A backup exists so the key survives a failure; escrow exists so a key survives the disappearance of its owner. The threat models diverge: backup assumes the operator is trustworthy and the hardware is not, while escrow assumes the operator may be unavailable, hostile, or dead, and that some third party must be able to act. That is why escrow policies usually require a quorum of custodians and a logged justification, and why the audit trail matters more than the cryptographic strength of the wrapping.

It is also politically fraught. Key escrow is the technical shape of lawful interception, of recovery from a departed employee, and of government-mandated access. The same mechanism that lets a company recover a signing key after a disaster lets a state decrypt a citizen's data. Engineering teams should treat escrow as a governance decision first and a cryptographic one second, and document who can invoke the release path, under what evidence, and how it is reviewed.

Practically, if you build escrow on an HSM, separate the release policy from the key itself. Put the key in a partition whose only role is 'unwrap for escrow release', require an explicit mechanism and a logged quorum, and never let the same partition also sign production traffic. The vault should be able to say, unambiguously, that this key was released once, at this time, to this principal, and never otherwise.

## 中文

大多數 HSM 的教條都說：一把離開邊界的密鑰就是一把已被攻破的密鑰。但某些受監管的系統——加密備份、執法存取機制、企業簽署密鑰的繼任安排——刻意要求密鑰能被日常持有人以外的某一方取回。這就是密鑰託管（key escrow），而 HSM 常常就是託管代理，因為它能持有一把密鑰，而該密鑰只有在 HSM 自己強制執行的政策下才會被解封。

機制本身很關鍵。典型設計是把被託管的密鑰，用一把公鑰包裝起來，而該公鑰的私鑰半邊住在 HSM 內，被標記為不可匯出，並帶有特定的用途屬性（例如只可用於解包，永不可用於簽署）。需要該密鑰的保管人，呈上一個已包裝的 blob 加上憑證；HSM 檢查政策、解包，然後交回一份重新包裝的副本給請求者。明文密鑰從不出現在主機記憶體中——這正是重點：託管代理可以釋放密鑰，而自己從未見過它。

這與備份截然不同。備份的存在是為了讓密鑰在故障中存活；託管的存在是為了讓密鑰在其擁有者消失後仍能存活。威脅模型分道揚鑣：備份假設操作者是可信的而硬件不是，託管則假設操作者可能缺席、敵對或已死，而必須有某個第三方能夠行動。這就是為何託管政策通常要求一批保管人的法定人數加上有記錄的理由，也是為何審計軌跡比包裝本身的密碼學強度更重要。

它在政治上也很敏感。密鑰託管是合法攔截、離職員工後的復原、政府強制存取在技術上的形狀。同一個讓公司在災難後復原簽署密鑰的機制，也讓國家能解密公民的資料。工程團隊應把託管先當作治理決策、其次才是密碼學決策，並記錄誰可以啟動釋放路徑、憑什麼證據、如何覆核。

實務上，若你在 HSM 上建立託管，請把釋放政策與密鑰本身分開。把密鑰放進一個分區，其唯一角色是「為託管釋放而解包」，要求明確的機制與有記錄的法定人數，永不讓同一分區同時簽署生產流量。保險庫應能毫不含糊地說：這把密鑰曾在此時、對這個主體釋放過一次，除此之外別無其他。

## Key Takeaway

Key escrow is a governance decision expressed as a cryptographic policy, and an HSM is the natural agent because it can release a key without ever exposing it.

## Related Concepts
- Key wrapping
- Quorum authorisation

## Diagram
```mermaid
flowchart TD
    A[Escrowed Key Wrapped] --> B[HSM Holds Private Half]
    B --> C[Non Extractable Attribute]
    C --> D[Custodian Presents Credentials]
    D --> E[HSM Checks Policy]
    E --> F[HSM Unwraps Key]
    F --> G[Rewrapped Copy Returned]
    G --> H[Plaintext Never In Host]
```
