---
title: "2026-11-23 - MCP - Learning Point 90"
tags:
  - learning
  - mcp
created: 2026-11-23
---

# Versioning the Protocol Itself: What Changes When MCP Evolves Underneath You

## English

Most discussions of versioning in MCP focus on your server's own API: how to add a tool without breaking a prompt that already knows the old one. But there is a second, quieter kind of versioning that matters just as much: the version of the protocol itself. MCP is a living specification, and it has changed over time in ways that affect what a server can assume about its client. A server written against an early version of the spec may rely on behaviours that later versions treat differently, or may miss features that later versions added. Understanding protocol versioning as a distinct concern from schema versioning is what keeps a server from silently drifting out of compatibility.

The mechanism is the initialize handshake. When a client connects, it sends an initialize request that includes the protocol version it speaks, and the server responds with the version it will use. If the two do not match, the client decides whether to proceed, downgrade, or abort. This is a negotiation, not a dictation: the protocol deliberately leaves room for clients to support multiple versions and choose the highest mutually understood one. A server that ignores the client's proposed version and always answers with its own is technically within the letter of some spec revisions but practically hostile, because it forces every client to either match exactly or fail.

What actually changes between versions? Three categories tend to dominate. First, new primitives or fields: a later version may add a capability, a new content block type, or an optional field on an existing message. A server that does not know about them can usually ignore unknown fields safely, which is why forward compatibility is feasible. Second, changed semantics: a field that used to be optional may become required, or a default may shift. These are the dangerous changes because they can break a server that was behaving correctly under the old rules. Third, deprecations: a feature may be marked for removal, giving implementers a window to migrate.

The practical discipline is to treat the protocol version as a first-class dependency, like a library version. Pin it in your documentation, test against the versions you claim to support, and log the negotiated version at runtime so that when something goes wrong you can tell whether the two sides were even speaking the same dialect. A server that supports one version and a client that supports another is not necessarily broken, but it is operating in a narrow band of shared assumptions that should be made explicit rather than assumed.

There is also a strategic angle. Servers that support multiple protocol versions are more valuable to the ecosystem because they can serve older clients without forcing upgrades. Servers that support only the newest version are simpler to maintain but brittle in mixed environments. Neither is wrong; the choice depends on whether you are shipping to a controlled fleet of hosts or to an open ecosystem where you cannot control what connects. Making that choice consciously, rather than by accident, is the mark of a server author who has thought about versioning as a design decision rather than an afterthought.

## 中文

關於 MCP 版本控制的討論，大多聚焦在你自己伺服器的 API：如何新增一個工具，而不破壞已經認識舊工具的那段提示。但還有第二種更安靜、卻同樣重要的版本控制：協定本身的版本。MCP 是一份活的規格，它隨時間演變，而這些演變會影響伺服器能對客戶端做什麼假設。針對早期版本規格撰寫的伺服器，可能依賴後來版本處理方式不同的行為，或錯過後來版本才加入的功能。把協定版本控制視為與結構描述版本控制不同的獨立課題，才能讓伺服器不至於悄悄漂離相容性。

機制就是 initialize 握手。客戶端連線時，送出一個 initialize 請求，裡面包含它所說的協定版本，伺服器則回應它將使用的版本。如果兩者不符，客戶端決定要繼續、降級、還是中止。這是一場協商，而非命令：協定刻意留出空間，讓客戶端支援多個版本並選擇雙方都能理解的最高版本。一個忽略客戶端提議版本、永遠用自己的版本回應的伺服器，在某些規格修訂的字面上或許站得住腳，實務上卻充滿敵意，因為它逼得每個客戶端要嘛完全相符、要嘛失敗。

版本之間到底改變了什麼？通常有三類。第一，新的基本元件或欄位：較晚的版本可能新增某種能力、新的內容區塊型別，或既有訊息上的選填欄位。不認識它們的伺服器通常可以安全地忽略未知欄位，這也是向前相容可行的原因。第二，語意改變：某個原本選填的欄位可能變成必填，或某個預設值可能改變。這些是危險的變動，因為它們會破壞在舊規則下行為正確的伺服器。第三，棄用：某項功能可能被標記為將移除，給實作者一段遷移的窗口。

實務上的紀律，是把協定版本當成第一級的依賴，就像函式庫版本。在你的文件中釘住它、針對你聲稱支援的版本測試、並在執行時記錄協商出來的版本，這樣出問題時你就能判斷雙方到底有沒有在說同一種方言。支援某個版本的伺服器與支援另一個版本的客戶端，未必就是壞了，但它正運作在一條狹窄的共同假設帶上，而這些假設應該被明說，而非被假設。

還有一個策略角度。支援多個協定版本的伺服器對生態更有價值，因為它們能服務較舊的客戶端而不強迫升級。只支援最新版本的伺服器維護起來較簡單，但在混合環境中較脆弱。兩者都沒有錯；選擇取決於你是要出貨給一批受控的主機，還是要面向一個你無法控制誰會連上來的開放生態。有意識地做這個選擇，而非出於偶然，正是把版本控制當成設計決策、而非事後補丁的伺服器作者的表徵。

## Key Takeaway

Protocol version is a first-class dependency negotiated during initialize, and treating it as deliberately as your own tool schemas is what keeps a server compatible across a shifting ecosystem.

## Related Concepts
- Lifecycle and Version Negotiation
- Versioning and Backward Compatibility in MCP Servers

## Diagram
```mermaid
flowchart TD
    A[Client connects] --> B[Client sends initialize with protocol version]
    B --> C[Server receives proposed version]
    C --> D[Server responds with version it will use]
    D --> E{Versions match}
    E -->|No| F[Client chooses proceed downgrade or abort]
    E -->|Yes| G[Session proceeds]
    F --> G
    D --> H[Server ignores client version and forces own]
```
