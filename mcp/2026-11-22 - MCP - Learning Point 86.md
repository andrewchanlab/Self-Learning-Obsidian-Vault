---
title: "2026-11-22 - MCP - Learning Point 86"
tags:
  - learning
  - mcp
created: 2026-11-22
---

# Composition Debt: What Happens When a Tool Calls Another Tool

## English

MCP is often drawn as a star: one host, many servers, no edges between the servers. In practice, servers call each other constantly. A deployment server shells out to a build server; a search server federates to three index servers; a CRM server calls an enrichment server to fill in missing company data. None of these edges are visible in the protocol diagram, and that invisibility is where composition debt accumulates.

The first kind of debt is latency you did not budget for. The model sees one tool call with a 400 ms budget, but behind that call the server fans out to four upstreams, one of which is slow today. The progress token the model receives is for the outer call only; it has no idea that 90% of the wait is happening three hops down. When the call times out, the model retries the outer tool, and the whole fan-out happens again. A server that composes other servers has to own its own timeouts aggressively, and should treat upstream slowness as a first-class failure it reports rather than a delay it absorbs silently.

The second kind is error laundering. If the enrichment server returns a 503, the CRM server has a choice: propagate the failure, or swallow it and return partial data. Swallowing is tempting because it makes the outer tool look reliable, but it destroys the model's ability to react. The model sees a successful CRM lookup with a blank company size field and concludes the company size is unknown, when in fact it was temporarily unavailable. Good compositors distinguish between 'no data' and 'could not fetch data' in their output contract, even if that means an extra field or a slightly more complex result type.

The third kind is identity confusion. When server A calls server B, whose credentials does B see? If A forwards the user's token, then B is acting on the original user's authority and must enforce that user's permissions. If A uses its own service credentials, then B sees a machine identity and the user's permissions have been collapsed into a shared account. Both are legitimate, but they are not the same, and mixing them across a chain is how privilege quietly escalates. The safest pattern is for each hop to be explicit about which identity it is presenting, and for the receiving server to be written assuming it will sometimes receive a machine identity and sometimes a user identity.

The fourth kind is version drift. Server A pins to v1 of server B's tool schema. Server B ships v2 with a renamed field. A's contract with the model has not changed, but A is now silently broken, and the model sees an empty result rather than an error. Composition makes backward compatibility a multi-party problem, and the only real defence is that compositors validate what they receive from upstreams rather than trusting it, and that they surface schema mismatches as errors rather than as empty data.

The overall lesson is that composition is not free and it is not invisible to the model's experience, even when it is invisible in the architecture diagram. If your server is a compositor, document the fan-out, own the timeouts, preserve the distinction between failure and absence, and be explicit about identity at every hop.

## 中文

MCP 好多人畫成一個星形：一個 host、好多 server、server 之間冇邊。但實際上，server 之間成日互相呼叫。部署 server 會叫建置 server；搜尋 server 會聯邦去三個索引 server；CRM server 會叫 enrichment server 補齊缺失嘅公司資料。呢啲邊喺協議圖上面完全睇唔到，而正正係呢種隱形，令組合債（composition debt）慢慢累積。

第一種債係你冇預算過嘅延遲。模型見到嘅係一次工具呼叫、400 毫秒預算，但喺呢個呼叫背後，server 扇出去四個上游，其中一個今日好慢。模型收到嘅 progress token 只係外層呼叫嘅；佢完全唔知 90% 嘅等待發生喺三跳之下。當呼叫逾時，模型重試外層工具，成個扇出再嚟一次。一個會組合其他 server 嘅 server，必須自己積極咁管好自己嘅 timeout，並且應該將上游變慢當成一個要報告嘅一等公民失敗，而唔係靜靜雞吸收咗佢。

第二種債係錯誤洗白。如果 enrichment server 返 503，CRM server 有得揀：傳播失敗，定係吞咗佢、返部分資料。吞咗佢好誘人，因為外層工具睇落好可靠，但咁樣就摧毀咗模型反應嘅能力。模型見到一次成功嘅 CRM 查詢、公司規模欄位空白，就會結論「公司規模不詳」，但事實上係「暫時攞唔到」。好嘅組合者會喺輸出契約入面區分「冇資料」同「攞唔到資料」，即使咁樣要加多個欄位、或者令結果型別複雜少少。

第三種債係身分混亂。當 server A 叫 server B，B 見到嘅係邊個嘅憑證？如果 A 轉發使用者嘅 token，咁 B 就係以原本使用者嘅許可權行事，必須執行該使用者嘅許可權。如果 A 用自己嘅服務憑證，咁 B 見到嘅係機器身分，使用者嘅許可權就被壓縮成一個共用帳戶。兩者都合理，但佢哋唔係同一樣嘢，而喺一條鏈上面混用，就係許可權悄悄升級嘅由來。最安全嘅模式係每一跳都明確講明自己出示緊邊個身分，而接收嗰邊就假設自己有陣時會收到機器身分、有陣時會收到使用者身分。

第四種債係版本漂移。Server A 釘死喺 server B 工具 schema 嘅 v1。Server B 出 v2，改咗個欄位名。A 同模型之間嘅契約冇變，但 A 已經靜靜雞壞咗，而模型見到嘅係空結果，唔係錯誤。組合令向後相容變成多方問題，唯一真正嘅防禦係：組合者要驗證上游返嚟嘅嘢，而唔係信任佢；並且要將 schema 唔匹配當成錯誤浮面，而唔係當成空資料。

整體教訓係：組合唔係免費，而且即使喺架構圖上面睇唔到，佢對模型嘅體驗絕對唔係隱形。如果你嘅 server 係組合者，就要記錄扇出、自己管好 timeout、保留失敗同缺席之間嘅分別，並且每一跳都明確交代身分。

## Key Takeaway

If your server composes other servers, own the timeouts, preserve the difference between failure and absence, and be explicit about which identity each hop presents.

## Related Concepts
- Error laundering
- Multi-hop identity propagation

## Diagram
```mermaid
flowchart TD
    Host[Host Model] --> A[Deployment Server]
    A --> B[Build Server]
    A --> C[Search Server]
    C --> D[Index Server One]
    C --> E[Index Server Two]
    C --> F[Index Server Three]
    A --> G[CRM Server]
    G --> H[Enrichment Server]
```
