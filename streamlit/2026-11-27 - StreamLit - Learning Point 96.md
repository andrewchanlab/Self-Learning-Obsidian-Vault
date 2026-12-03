---
title: "2026-11-27 - StreamLit - Learning Point 96"
tags:
  - learning
  - streamlit
created: 2026-11-27
---

# Streamlit's File Watcher and Hot Reload: What Actually Triggers a Rerun During Development

## English

When you run `streamlit run app.py`, the server starts a file-watching subsystem alongside the web server. Its job is to notice when files on disk change and decide whether to push a rerun to connected browser sessions. The default watcher is powered by watchdog on most platforms, with a polling fallback when the native file-system events are unavailable (for example, on some network mounts or in containers where inotify limits are exhausted). The watcher does not just watch `app.py`; it watches the module dependency graph that Streamlit has loaded, so editing a helper module your app imports also triggers a reload.

The decision to rerun is not purely 'file changed'. Streamlit compares file modification times and, in some versions, content hashes to avoid spurious reruns from editors that touch files on save without changing content. There is also a debounce window: rapid saves within a short interval collapse into a single reload rather than firing a rerun per keystroke. This is why a flurry of saves from an auto-formatter does not spam your browser with reloads.

What happens on a triggered reload depends on the mode. In the default mode, Streamlit re-executes the script in existing sessions, so your widget state (session_state) survives and the page re-renders with new code. In some configurations you can enable a full browser reload, which resets client-side state. The distinction matters when debugging: a script rerun preserves session_state, while a hard browser refresh discards it.

The watcher has real costs and real limits. Watching large directory trees (for example, a virtualenv or a data folder with thousands of files) can burn CPU and cause missed events. Excluding heavy directories via configuration is a common fix. Conversely, in Docker containers or on network file systems, native events may not propagate, so the watcher falls back to polling, which is slower and can lag behind your saves. If your edits 'sometimes' trigger a reload and sometimes do not, the watcher's transport is usually the culprit, not your code.

Understanding this subsystem reframes the development loop: the reload you see is the result of a file-event pipeline (watcher → dependency graph → debounce → rerun dispatch → script execution → delta stream to browser). Each stage can fail independently. When hot reload misbehaves, the productive question is which stage is dropping the event, not whether Streamlit is 'broken'.

## 中文

當你執行 `streamlit run app.py` 時，伺服器會喺 web server 旁邊啟動一個檔案監察子系統。佢嘅工作係留意磁碟上嘅檔案有冇改動，再決定要唔要向已連線嘅瀏覽器 session 推送一次重跑。喺大部分平臺上，預設嘅 watcher 由 watchdog 驅動；如果原生檔案系統事件唔可用（例如某些網路掛載，或者容器內 inotify 上限耗盡），就會退回輪詢模式。Watcher 唔止監察 `app.py`，佢會監察 Streamlit 已載入嘅模組依賴圖，所以改動你 app import 嘅輔助模組都會觸發 reload。

觸發重跑嘅判斷唔係單純「檔案有變」。Streamlit 會比較檔案修改時間，某些版本亦會比對內容雜湊，以避免編輯器儲存時只 touch 檔案但內容無變而造成無謂重跑。另外仲有一個 debounce 視窗：短時間內嘅密集儲存會合併成一次 reload，而唔係每按一次就重跑一次。所以自動格式化工具連環儲存都唔會令你嘅瀏覽器被 reload 洗版。

觸發 reload 之後發生咩事，取決於模式。喺預設模式下，Streamlit 會喺現有 session 重新執行指令碼，所以 widget 狀態（session_state）會保留，頁面用新程式碼重新渲染。某些設定可以啟用完整瀏覽器 reload，會重置客戶端狀態。呢個分別喺除錯時好重要：指令碼重跑會保留 session_state，而硬性瀏覽器重新整理就會丟棄佢。

Watcher 有實際成本同實際限制。監察大型目錄樹（例如 virtualenv，或者有幾千個檔案嘅資料夾）會消耗 CPU，亦可能漏掉事件。透過設定排除重型目錄係常見做法。反過來講，喺 Docker 容器或者網路檔案系統上，原生事件可能傳唔到，watcher 就要退回輪詢，速度較慢，亦可能落後於你嘅儲存。如果你嘅改動「有時」觸發 reload、有時唔觸發，問題通常出喺 watcher 嘅傳輸層，而唔係你嘅程式碼。

理解呢個子系統會改變你對開發迴圈嘅睇法：你見到嘅 reload 係一條檔案事件管道嘅結果（watcher → 依賴圖 → debounce → 重跑派發 → 指令碼執行 → delta stream 去瀏覽器）。每個階段都可以獨立失敗。當熱過載表現異常，有效嘅問題係邊個階段漏咗事件，而唔係 Streamlit「壞咗」。

## Key Takeaway

Hot reload is a multi-stage file-event pipeline, and knowing its stages tells you where to look when a save does not trigger a rerun.

## Related Concepts
- watchdog file-system events
- debounce and dependency graph

## Diagram
```mermaid
flowchart TD
    A[streamlit run app py] --> B[Start file watcher]
    B --> C[Watch module dependency graph]
    C --> D[Detect file change]
    D --> E[Compare mtime and hash]
    E --> F[Debounce rapid saves]
    F --> G[Trigger rerun]
    G --> H[Reexecute script keep session state]
```
