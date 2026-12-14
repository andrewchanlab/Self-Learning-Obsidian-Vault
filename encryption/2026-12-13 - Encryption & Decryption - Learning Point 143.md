---
title: "2026-12-13 - Encryption & Decryption - Learning Point 143"
tags:
  - learning
  - encryption
created: 2026-12-13
---

# Deniable Encryption and the Right to Plausible Deniability

## English

Standard encryption hides the content of a message but is loudly obvious about the fact that encryption happened. A ciphertext sitting on a disk, or a request to a server, announces 'there is a secret here'. In some threat models that announcement is itself dangerous: an adversary who cannot break the cipher may instead coerce the key holder — through law, through pressure, or through force — to hand over the key. Deniable encryption is a family of designs that aim to make it impossible, or at least implausible, for an adversary to know whether a given piece of data is encrypted at all, or to be sure that the key they extracted is the only key. The goal is not to make decryption harder but to make the act of decryption unprovable.

There are several flavours. One is 'hidden volume' designs, familiar from tools that let a disk contain an outer volume with a decoy password and an inner volume with a second password; the outer volume looks like ordinary encrypted storage, and the inner volume is invisible unless you know the second password. Another is 'multi-key' or 'equivocation' schemes, where a single ciphertext can be opened with different keys to yield different plausible plaintexts, and the holder can truthfully claim that the one they revealed is the one they know. A third is steganographic: hide the ciphertext inside ordinary-looking data, such as image noise or unused file fields, so that even the existence of a secret is concealed. Each flavour has different assumptions and different failure modes.

Deniable encryption is genuinely hard, and the cryptographic literature is cautious about it for good reasons. For a scheme to be convincing, the adversary must not be able to tell a real decoy from a real secret, which often requires that the decoy be indistinguishable from ordinary use — and that is a strong requirement in practice. Behavioural and metadata clues frequently give the game away: a hidden volume that is never written to looks different from one that is; a decoy message that is too short or too generic raises suspicion; the mere presence of the deniable-encryption software is itself evidence. Many practical systems therefore treat deniability as a usability and operational property as much as a mathematical one, and some researchers argue that strong deniability is impossible to guarantee against a determined, resourceful adversary.

For an engineer, the useful takeaway is to think about coercion as part of the threat model rather than as an afterthought. Ask: who can compel the key holder, what can they compel them to do, and what evidence would remain afterwards? Sometimes the right answer is not deniable encryption at all but key destruction (so there is nothing to hand over), or splitting trust across parties (so no single person can comply alone), or simply accepting that under coercion the secret will be revealed and designing the rest of the system to limit the damage. Deniable encryption is a powerful idea, but it is one tool among several, and it works best when it is part of a coherent story about who the adversary is and what they can actually do.

## 中文

一般加密會隱藏訊息內容，但同時大聲公告「呢度有加密發生」。一嚿密文擺喺磁碟度，或者一個去伺服器嘅請求，都等於講「呢度有個秘密」。喺某啲威脅模型下，呢個公告本身就危險：攻擊者破解唔到密碼，可以改為脅迫持鑰人——透過法律、壓力或者武力——交出金鑰。可否認加密（deniable encryption）就係一系列設計，目標係令攻擊者唔可能、或者至少唔合理咁，知道某份資料究竟有冇加密，或者肯定佢逼出嚟嘅金鑰係唯一嘅金鑰。目的唔係令解密更難，而係令「解密呢個動作」無法被證明。

呢個概念有幾個版本。其一係「隱藏磁碟區」設計，常見於一啲工具：磁碟有個外層磁碟區用誘餌密碼，內層磁碟區用第二個密碼；外層睇落似普通加密儲存，內層除非你知第二個密碼，否則隱形。其二係「多金鑰」或者「模稜兩可」（equivocation）方案：同一嚿密文可以用唔同金鑰開啟，得出唔同但都似層層嘅明文，而持有人可以講真話咁聲稱佢披露嗰個就係佢所知嗰個。其三係隱寫術：將密文藏喺表面普通嘅資料入面，例如圖片雜訊或者檔案未用欄位，連「有秘密存在」都收埋。每個版本有唔同假設同唔同失效模式。

可否認加密真係好難，密碼學文獻對佢審慎係有原因嘅。一個方案要令人信服，攻擊者必須分唔出真誘餌同真秘密，而呢個通常要求誘餌同日常使用無法區分——喺實務上係好強嘅要求。行為同元資料線索經常會穿煲：一個從來冇寫入嘅隱藏磁碟區同一個有寫入嘅睇落唔同；誘餌訊息太短或者太普通會引起懷疑；單單係裝咗可否認加密軟體本身就已經係證據。所以好多實務系統將否認性當成可用性同營運性質，多過當成純數學性質；亦有研究者認為，面對決心十足、資源豐富嘅攻擊者，強否認性根本無法保證。

對工程師嚟講，有用嘅教訓係：要將脅迫當成威脅模型嘅一部分去諗，而唔係事後補。問嚇：邊個可以迫持鑰人？可以迫佢做啲咩？事後會留低咩證據？有時正確答案根本唔係可否認加密，而係金鑰銷毀（冇嘢可以交），或者將信任分散到多方（冇單一個人可以獨自遵從），又或者索性接受喺脅迫下秘密會曝光，再設計系統其餘部分去限制損害。可否認加密係一個強勁嘅諗頭，但佢只係眾多工具之一，最好嘅用法係佢屬於一個連貫故事嘅一部分——清楚講明敵人係邊個、佢實際可以做啲咩。

## Key Takeaway

Deniable encryption aims to make the act of decryption unprovable, but it is fragile in practice and should be considered alongside key destruction and trust splitting in a coercion-aware threat model.

## Related Concepts
- Threat Modeling Before You Encrypt Anything
- Key Erasure and the Lifecycle of a Secret in Memory

## Diagram
```mermaid
flowchart TD
    A[Plaintext] --> B[Encrypt]
    B --> C[Ciphertext]
    C --> D[Adversary Sees Secret Exists]
    D --> E[Coercion For Key]
    E --> F[Deniable Design]
    F --> G[Hidden Volume]
    F --> H[Multi Key Equivocation]
    F --> I[Steganographic Hiding]
```
