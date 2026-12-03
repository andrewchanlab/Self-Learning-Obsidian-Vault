---
title: "2026-11-29 - MinIO - Learning Point 100"
tags:
  - learning
  - minio
created: 2026-11-29
---

# The Site Replication Topology: Many Clusters, One Namespace

## English

Bucket replication copies objects from one bucket to another, and it can be one-way or two-way. Site replication is a different beast: it links entire MinIO deployments — each with its own drives, its own erasure sets, its own endpoints — into a single logical namespace, so that a bucket created on any site appears on all of them, users and policies are shared, and objects written anywhere become visible everywhere. The intuition is closer to a multi-master database than to a file sync tool. You are not copying data between two independent systems; you are telling several systems that they are the same system.

The mechanism has two halves that are easy to conflate. The first is metadata propagation: when an admin creates a user, attaches a policy, or makes a bucket on one site, that change is broadcast to the others so that the control plane stays identical. The second is data replication: object writes are streamed to peer sites, and the write is considered complete locally before the remote copy finishes — replication is asynchronous. That asynchrony is what makes site replication usable across a WAN, and it is also what makes it dangerous to reason about casually. A read at a remote site immediately after a write at the origin may return 'not found'; the object exists, but the copy has not landed yet.

The topology matters. Site replication is designed for a small number of sites — think two or three data centres, not fifty edge locations — because every site must be able to talk to every other site, and the metadata broadcast is a mesh, not a tree. Adding a fourth site roughly doubles the number of peer links each existing site must maintain. If your real requirement is 'ship backups to a distant vault', a one-way bucket replication rule is simpler and cheaper than a full site mesh. If your requirement is 'users in Singapore and Frankfurt should see the same buckets and the same IAM', site replication is the tool that gives you that.

Failure handling is where the design shows its colours. If a site goes offline, the surviving sites continue to serve reads and accept writes; when the lost site returns, it must resynchronise, and the resync is a distinct phase during which the returning site catches up on both metadata and data. During resync, some operations may be rejected or delayed on the recovering site. This is not a bug — it is the cost of letting the cluster keep working while one member is absent. The practical consequence is that a site returning from a long outage is not instantly trustworthy; it needs a window to catch up, and your runbooks should account for that window rather than assuming 'the site is back' means 'the site is current'.

Conflict resolution is the question everyone asks and few plan for. Because writes can happen at any site, two sites can write the same object key at nearly the same time, and the system must pick a winner. MinIO resolves this with a deterministic rule (the later write, by its internal timestamp, wins), which means the loser's version is overwritten, not preserved. If you need both versions, you need bucket versioning on top, so that each write becomes a distinct version and nothing is silently lost. The lesson is general: multi-master systems do not eliminate conflicts, they decide who loses. Your job is to decide whether losing is acceptable, and if not, to turn on the feature that keeps the loser.

## 中文

Bucket 複製把對象從一個 bucket 複製到另一個，可以是單向或雙向。Site replication（站點複製）是另一種東西：它把整個 MinIO 部署——每個都有自己的硬碟、自己的糾刪集、自己的端點——連結成單一邏輯命名空間，於是在任何站點建立的 bucket 會出現在所有站點，使用者和策略共享，寫在任何地方的對象處處可見。直覺上更接近多主資料庫（multi-master database）而非檔案同步工具。你不是在兩個獨立系統之間複製資料；你是在告訴幾個系統它們是同一個系統。

機制有兩半，容易混為一談。第一是元資料傳播：當管理員在一個站點建立使用者、綁定策略或建立 bucket，該變更會廣播到其他站點，令控制平面保持一致。第二是資料複製：對象寫入被串流到對等站點，而寫入在遠端副本完成之前就在本地被視為完成——複製是非同步的。這種非同步性正是站點複製能跨 WAN 使用的原因，也正是隨意推理它會危險的原因。在來源站點寫入後立即在遠端站點讀取，可能返回「找不到」；對象存在，但副本尚未落地。

拓撲很重要。站點複製是為少量站點設計的——想想兩三個資料中心，而不是五十個邊緣位置——因為每個站點必須能與其他每個站點通訊，而元資料廣播是網狀（mesh）而非樹狀。加入第四個站點大致會令每個現有站點必須維護的對等連結數量翻倍。如果你真正的需求是「把備份送到遠方金庫」，單向 bucket 複製規則比完整站點網狀更簡單也更便宜。如果你的需求是「新加坡和法蘭克福的使用者應該看到相同的 bucket 和相同的 IAM」，站點複製就是給你這個的工具。

失敗處理是設計顯露本色的地方。如果一個站點離線，存活的站點繼續提供讀取並接受寫入；當失去的站點回來，它必須重新同步，而重同步是一個獨立階段，期間回歸站點在追趕元資料和資料。重同步期間，恢復中的站點上某些操作可能被拒絕或延遲。這不是 bug——這是讓叢集在某個成員缺席時繼續工作的代價。實際後果是，從長時間中斷回歸的站點不是即時可信的；它需要一個窗口來追趕，你的運行手冊應該考慮這個窗口，而不是假設「站點回來了」就等於「站點是最新的」。

衝突解決是每個人都問、卻很少人規劃的問題。因為寫入可以發生在任何站點，兩個站點可以幾乎同時寫同一個對象鍵，系統必須選出贏家。MinIO 用一條確定性規則解決（按內部時間戳，較晚的寫入勝出），這意味著輸家的版本被覆蓋，而非保留。如果你需要兩個版本，你需要在上面開啟 bucket 版本控制，令每次寫入成為不同版本，沒有東西被悄悄丟失。教訓是普遍的：多主系統不消除衝突，它們決定誰輸。你的工作是決定輸是否可以接受，如果不可以，就開啟保留輸家的那個功能。

## Key Takeaway

Site replication makes several MinIO deployments act as one namespace by asynchronously propagating both metadata and data — plan for resync windows and turn on versioning if losing a conflicting write is unacceptable.

## Related Concepts
- Multi-master replication
- Conflict resolution

## Diagram
```mermaid
flowchart TD
    A[Admin Action On Site A] --> B[Metadata Broadcast Mesh]
    B --> C[Site B Control Plane]
    B --> D[Site C Control Plane]
    A --> E[Object Write Site A]
    E --> F[Async Replication]
    F --> G[Site B Data]
    F --> H[Site C Data]
```
