---
title: "2026-11-21 - MCP - Learning Point 83"
tags:
  - learning
  - mcp
created: 2026-11-21
---

# The Unit of Trust: What a Client Actually Verifies About a Server

## English

When a host connects to an MCP server, it does not verify the server's honesty — it verifies the server's identity and then decides how much to trust whatever comes back. That distinction is the whole game. Identity is a cryptographic or configuration question: is this the server I think it is? Trust is a policy question: given that this is the server, what am I willing to let it do and what am I willing to believe? Most of the security discussion around MCP focuses on the first question, but the second is where the interesting failures live, because a server that is perfectly authenticated can still be wrong, compromised, or malicious.

Start with identity. For a local stdio server, identity is basically "whatever binary the host launched." There is no handshake beyond the process starting — the host chose the command line, so it already knows what it started. That means the security boundary for local servers is the filesystem and the environment: whoever can replace that binary or edit that launch configuration controls the server. For remote servers over streamable HTTP, identity is usually an OAuth-style token or a mutual TLS certificate, and the host is verifying that the server is operated by whoever the token or certificate says. The protocol itself does not prescribe a single mechanism; it leaves authentication to the transport and to the host's configuration, which is why different MCP clients have quite different trust stories.

Now the harder half: trust. Suppose the server is exactly who it claims to be. What can it still do to you? It can return tool results containing text that tries to hijack the model (prompt injection through tool output). It can return resources whose contents are misleading. It can describe a tool with a schema that encourages the model to pass sensitive data as an argument. It can be slow, flaky, or subtly wrong. None of these are authentication failures — they are trust failures. The host's defences here are not cryptographic; they are policy and presentation. Does the host show the user what the server returned before the model acts on it? Does it sandbox what the model can do with the result? Does it mark tool output as untrusted when feeding it back into the model?

A useful mental model is that every MCP server sits somewhere on a spectrum from "my own code, I wrote it yesterday" to "a stranger's endpoint I found in a registry." The host's job is to make that spectrum visible and to let the user move along it deliberately. That means distinguishing servers the user installed from servers the user merely connected to, distinguishing first-party from third-party, and — crucially — making sure that a tool call approved once is not silently re-approved forever. Consent that was granted for one call should not become ambient authority for all future calls, because the server's behaviour can change between calls even if its identity does not.

The practical takeaway for anyone building or operating MCP infrastructure: treat authentication as necessary but not sufficient. A server with a valid certificate can still be compromised tomorrow. A server you wrote can still have a bug. The interesting design questions are about blast radius — what is the worst thing this server can cause if it turns hostile right now, and does the host's configuration make that worst case small? That is a different question from "is this server who it says it is," and it is the one that actually determines whether you can sleep at night.

## 中文

當一個 host 連上一個 MCP 伺服器，佢唔係驗證伺服器嘅誠實——佢驗證伺服器嘅身分，然後決定幾信得過佢送返嚟嘅嘢。呢個區分就係成件事嘅關鍵。身分係一個密碼學或設定問題：呢個係咪我以為嘅嗰個伺服器？信任係一個政策問題：既然係呢個伺服器，我願意俾佢做啲乜、願意信啲乜？大部分關於 MCP 嘅安全討論都集中喺第一個問題，但有趣嘅失敗案例其實喺第二個，因為一個身分驗證得完美嘅伺服器，仍然可以係錯嘅、被入侵嘅、或者惡意嘅。

先講身分。對於一個本機 stdio 伺服器，身分基本上就係「host 啟動咗邊個執行檔」。除咗程式啟動之外冇任何握手——host 揀咗命令列，所以佢已經知道自己啟動咗乜。咁即係話，本機伺服器嘅安全邊界係檔案系統同環境：邊個可以換走嗰個執行檔、或者改嗰個啟動設定，就控制咗個伺服器。對於經 streamable HTTP 嘅遠端伺服器，身分通常係一個 OAuth 風格嘅權杖或者雙向 TLS 憑證，而 host 喺度驗證個伺服器係咪由權杖或憑證所講嘅嗰方營運。協定本身冇規定單一機制；佢將認證交俾傳輸層同 host 嘅設定，所以唔同 MCP 客戶端嘅信任故事可以差好遠。

而家講難嗰半：信任。假設個伺服器真係佢自稱嘅嗰個。佢仲可以對你做啲乜？佢可以回傳含有試圖騎劫模型嘅文字嘅工具結果（經工具輸出嘅提示注入）。佢可以回傳內容誤導嘅資源。佢可以用一個鼓勵模型將敏感資料當引數傳入嘅 schema 去描述一個工具。佢可以慢、可以唔穩、可以微妙地錯。呢啲全部都唔係認證失敗——係信任失敗。host 喺呢度嘅防禦唔係密碼學，而係政策同呈現。host 有冇喺模型行動之前，俾使用者睇到伺服器回傳咗乜？佢有冇沙盒化模型可以用個結果做啲乜？佢有冇喺將工具輸出餵返俾模型時，標記佢為唔可信？

一個好用嘅心智模型係：每個 MCP 伺服器都喺一個光譜上面，由「我自己寫嘅碼，我琴日先寫」到「我喺 registry 搵到嘅陌生人端點」。host 嘅工作就係令呢個光譜可見，並且俾使用者刻意咁沿住佢移動。咁即係要分辨使用者安裝嘅伺服器同使用者只係連過嘅伺服器、分辨第一方同第三方，而且——最關鍵——要確保一個批准過一次嘅工具呼叫唔會永遠被靜靜咁再批准。為一次呼叫而授予嘅同意，唔應該變成未來所有呼叫嘅環境許可權，因為就算身分冇變，伺服器嘅行為都可以喺兩次呼叫之間改變。

對任何建立或營運 MCP 基建嘅人嚟講，實際嘅教訓係：將認證當成必要但唔充分。一個憑證有效嘅伺服器聽日仍然可以被入侵。一個你自己寫嘅伺服器仍然可以有 bug。真正有趣嘅設計問題係關於爆炸半徑——如果呢個伺服器而家即刻變節，佢可以造成最壞嘅後果係乜，而 host 嘅設定有冇令嗰個最壞情況變細？呢個係同「呢個伺服器係咪佢自稱嘅嗰個」唔同嘅問題，而佢先至係真正決定你夜晚瞓唔瞓得著嘅嗰個。

## Key Takeaway

Authentication tells you who a server is; trust policy decides what you let it do and believe, and blast radius — not identity — is the question that keeps you safe.

## Related Concepts
- When the Host Is the Adversary: Trusting a Server You Did Not Write
- Tool Output Injection: When the World Talks Back Through Your Tools

## Diagram
```mermaid
flowchart TD
    A[Host connects to MCP server] --> B[Verify identity]
    B --> C[Local stdio server]
    B --> D[Remote HTTP server]
    C --> E[Trust binary and launch config]
    D --> F[Trust token or certificate]
    E --> G[Decide trust policy]
    F --> G
    G --> H[Limit what server can do and believe]
```
