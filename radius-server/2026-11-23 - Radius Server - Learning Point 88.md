---
title: "2026-11-23 - Radius Server - Learning Point 88"
tags:
  - learning
  - radius-server
created: 2026-11-23
---

# The Policy Decision Point Split: Where the Real Authorization Logic Lives

## English

It is tempting to think of the RADIUS server as the thing that decides who gets in. In practice, most mature deployments split the decision into two halves: a policy decision point (PDP) that evaluates rules and produces an answer, and a policy enforcement point (PEP) — usually the NAS — that actually applies it. The RADIUS server often sits in the middle, translating between them. Understanding this split explains a whole class of confusing behaviour, especially when a user is accepted but still cannot reach anything.

The PDP can live in several places. It can be the RADIUS server itself, using its policy language to evaluate attributes and return a decision. It can be an external service that the RADIUS server queries — an API that returns group memberships or a risk score. Or it can be partly in the NAS: many switches make local decisions about which VLAN to put a port in, or whether to apply a downloaded ACL, based on attributes the RADIUS server returned. When people say 'RADIUS said yes but the user still can't get in', they are usually describing a PDP that answered correctly and a PEP that applied a different or incomplete decision.

The most common example is VLAN assignment. The RADIUS server returns Tunnel-Type, Tunnel-Medium-Type, and Tunnel-Private-Group-Id to tell the switch which VLAN the port should join. If the switch does not support that combination, or the VLAN does not exist on that switch, or the port is configured in a mode that ignores the attribute, the user is authenticated but lands in the wrong place. The RADIUS answer was correct; the enforcement was not. Similarly, Filter-Id may reference an ACL that exists on some switches but not others, so the same policy produces different results across the fleet.

A second example is dynamic authorization. CoA (Change of Authorization) lets the PDP push a new decision to the NAS mid-session — for instance, moving a user to a quarantine VLAN after a posture check fails. But CoA only works if the NAS supports the relevant CoA messages and the RADIUS server knows how to reach it. If either side is missing, the PDP's decision is made but never enforced. This is why CoA rollouts often stall: the decision logic is easy, but the enforcement path is uneven across vendors and firmware versions.

Designing well means being explicit about which side owns which decision. Put identity and group logic in the PDP, where it is centralised and auditable. Put link-level details — which VLAN exists here, which ACL is present on this platform — in the PEP, because only the NAS knows its own capabilities. Document the contract between them: which attributes the PDP promises to send, and which the NAS promises to honour. When something goes wrong, this contract tells you where to look first: at the PDP's answer or at the PEP's application of it.

## 中文

好容易會以為 RADIUS 伺服器就係決定邊個入得嚟嘅嗰樣嘢。但實際上，大多數成熟部署會將決定拆成兩半：一個政策決定點（PDP），負責評估規則並產生答案；同一個政策執行點（PEP）——通常係 NAS——負責真正執行。RADIUS 伺服器好多時就坐喺中間，喺兩者之間做翻譯。明白呢個分工，就解釋得到一整類令人困惑嘅行為，尤其係當使用者被接受、但仍然乜都去唔到嘅時候。

PDP 可以喺幾個地方。佢可以就係 RADIUS 伺服器本身，用佢嘅政策語言評估屬性再回傳決定。佢可以係一個 RADIUS 伺服器查詢嘅外部服務——一個回傳群組成員資格或者風險分數嘅 API。又或者部分喺 NAS 度：好多交換機會根據 RADIUS 伺服器回傳嘅屬性，本地決定個埠要放入邊個 VLAN，或者要唔要套用一個下載返嚟嘅 ACL。當人講『RADIUS 話得，但使用者仍然入唔到』，佢哋通常係描述緊一個答得啱嘅 PDP，同一個套用咗唔同或者唔完整決定嘅 PEP。

最常見嘅例子係 VLAN 指派。RADIUS 伺服器回傳 Tunnel-Type、Tunnel-Medium-Type 同 Tunnel-Private-Group-Id，去話畀交換機知個埠應該加入邊個 VLAN。如果交換機唔支援嗰個組合、或者嗰個 VLAN 喺嗰部交換機度唔存在、或者個埠設定喺一個會忽略嗰個屬性嘅模式，使用者就會認證成功但降落喺錯嘅地方。RADIUS 嘅答案係啱嘅；執行就唔係。同樣道理，Filter-Id 可能引用一個喺某啲交換機存在、喺另一些唔存在嘅 ACL，所以同一個政策喺成個機隊會產生唔同結果。

第二個例子係動態授權。CoA（Change of Authorization）容許 PDP 喺會話中途推送一個新決定去 NAS——例如喺 posture 檢查失敗之後，將使用者移去隔離 VLAN。但 CoA 只喺 NAS 支援相關 CoA 訊息、而 RADIUS 伺服器又知道點樣接觸到佢嘅時候先至有效。任何一邊缺失，PDP 嘅決定就會被作出但永遠冇被執行。呢個就係點解 CoA 嘅 rollout 成日卡住：決定邏輯好易，但執行路徑喺唔同廠商同韌體版本之間參差不齊。

設計得好，就代表要清楚講明邊一邊擁有邊個決定。將身分同群組邏輯放喺 PDP，因為佢集中同可審計。將鏈路層面嘅細節——呢度邊個 VLAN 存在、呢個平臺有邊個 ACL——放喺 PEP，因為只有 NAS 知道自己嘅能力。記錄低兩者之間嘅合約：PDP 承諾送邊啲屬性、NAS 承諾遵守邊啲。出問題嘅時候，呢份合約就話你知應該先睇邊度：睇 PDP 嘅答案，定係睇 PEP 對佢嘅套用。

## Key Takeaway

Separating the policy decision point from the enforcement point explains why a correct Access-Accept can still leave a user unable to reach anything, and makes troubleshooting far more tractable.

## Related Concepts
- VLAN assignment via Tunnel attributes
- Change of Authorization enforcement gaps

## Diagram
```mermaid
flowchart TD
    A[User Connects] --> B[NAS as PEP]
    B --> C[RADIUS Server]
    C --> D[PDP Evaluates Policy]
    D --> E[PDP Returns Decision]
    E --> C
    C --> F[Attributes to NAS]
    F --> G[NAS Applies Decision]
    G --> H[Access Granted or Denied]
```
