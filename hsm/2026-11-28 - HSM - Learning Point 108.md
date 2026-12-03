---
title: "2026-11-28 - HSM - Learning Point 108"
tags:
  - learning
  - hsm
created: 2026-11-28
---

# Key Ceremony Rehearsal: Why You Practise the Ritual Before You Perform It

## English

A key ceremony is the scripted, witnessed procedure by which an HSM is initialised, its administrative quorum is established, and its first keys are generated or imported. Because a ceremony typically happens once per device or once per root of trust, the people performing it have almost no practice at it. This is the opposite of normal operational work, where repetition builds competence. A ceremony is closer to a surgical operation or a launch sequence: high stakes, low frequency, many steps, and irreversible consequences if a step is skipped.

That is why serious organisations rehearse. Rehearsal means running the entire ceremony, end to end, on a non-production HSM (or a second unit of the same model and firmware), with the same scripts, the same quorum of custodians, the same physical room layout, and the same audit recording. The point is not to test the HSM; the point is to test the humans and the paperwork. Do the smart cards actually unlock the console? Does the printed script match the firmware's actual prompts? Does the person reading step 14 know what to do when the device asks a question the script did not anticipate?

Rehearsal surfaces the class of failures that no amount of reading can catch: a custodian who cannot attend on the day, a PIN that was written down in a format the operator misreads, a network port that is blocked in the secure room, a backup token that was never initialised, a step whose ordering matters but whose script lists it ambiguously. These are mundane problems, but in a ceremony they become showstoppers, and the pressure to improvise in the moment is exactly the pressure that produces mistakes.

A good rehearsal also produces artefacts: a corrected script, a checklist of pre-conditions, a list of roles with named backups, and a dry-run audit record that can be compared against the real one. The rehearsal record itself is valuable evidence that the organisation took the procedure seriously. It also gives the auditors something concrete to review before the real ceremony, which is far cheaper than discovering a procedural gap afterwards.

One important discipline is to rehearse on hardware that will never hold production keys, and to zeroise it afterwards. A rehearsal device that lingers with test keys and a known quorum is a liability. The rehearsal should end the same way the real ceremony does: with a documented teardown, a zeroisation step, and a signed record of what happened. The ceremony is a cryptographic protocol, but it is also a piece of theatre, and theatre is improved by dress rehearsals.

## 中文

金鑰儀式（key ceremony）是一套有指令碼、有見證人的程式，用來初始化 HSM、建立其行政法定人數，並產生或匯入第一批金鑰。由於一個裝置或一個信任根通常只做一次儀式，執行的人幾乎沒有練習機會。這與日常運維工作剛好相反：日常靠重複建立熟練度，而儀式更像外科手術或發射序列——高風險、低頻率、步驟繁多，漏做一步就可能造成不可逆的後果。

這就是嚴肅組織會進行綵排的原因。綵排是指在非生產的 HSM（或同型號、同韌體版本的第二臺裝置）上，用相同的指令碼、相同的保管人法定人數、相同的實體房間佈局、相同的稽核錄影，把整個儀式從頭到尾跑一次。重點不是測試 HSM，而是測試人與檔案。智慧卡真的能解鎖主控臺嗎？印出來的指令碼與韌體實際的提示一致嗎？讀到第 14 步的人，知道裝置問了一個指令碼沒預期的問題時該怎麼辦嗎？

綵排會揭露出一整類光靠閱讀無法發現的失敗：某位保管人當天無法出席、PIN 以某種格式寫下但操作員讀錯、安全房間裡某個網路埠被封鎖、備份令牌從未初始化、某個步驟的次序很重要但指令碼寫得含糊。這些都是平凡問題，但在儀式中會變成攔路虎，而當場隨機應變的壓力，正是最容易出錯的壓力。

好的綵排也會產出 artefacts：修正後的指令碼、前置條件清單、附有具名替補的角色名單，以及一份可與真實紀錄比對的演練稽核紀錄。綵排紀錄本身就是組織認真對待程式的證據，也讓稽核人員在真實儀式之前有具體材料可審，遠比事後才發現程式缺口便宜。

一個重要紀律是：綵排必須在永遠不會持有生產金鑰的硬體上進行，並在之後清零。若綵排裝置殘留著測試金鑰與已知的法定人數，那就是一個負債。綵排應以與真實儀式相同的方式結束：有紀錄的拆解、清零步驟，以及一份簽署的紀錄。儀式是一個密碼學協議，但它同時也是一場戲，而戲是靠綵排打磨出來的。

## Key Takeaway

Rehearse the full key ceremony end to end on throwaway hardware with the real people, scripts, and quorum, then zeroise it, because the ceremony tests human procedure far more than it tests the device.

## Related Concepts
- Key Ceremony Mechanics: Scripts, Quorum Tokens, and the Audit Record
- The Key Ceremony as a Cryptographic Protocol, Not a Ritual

## Diagram
```mermaid
flowchart TD
    A[Plan Ceremony] --> B[Run Full Rehearsal]
    B --> C[Same Scripts Quorum Room]
    C --> D[Surface Human Failures]
    D --> E[Fix Scripts And Roles]
    E --> F[Produce Corrected Artefacts]
    F --> G[Perform Real Ceremony]
    G --> H[Audit And Record]
```
