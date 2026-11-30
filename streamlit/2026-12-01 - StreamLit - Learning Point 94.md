---
title: "2026-12-01 - StreamLit - Learning Point 94"
tags:
  - learning
  - streamlit
created: 2026-12-01
---

# st.page_link, st.navigation, and the Multipage Router You Probably Did Not Know You Had

## English

Older Streamlit multipage apps worked by convention: you dropped Python files into a pages/ directory next to your entry script, and Streamlit auto-discovered them, sorted them by filename, and built a sidebar nav for you. That model is still supported, but newer versions expose an explicit router through st.navigation and st.Page. Instead of relying on the filesystem, you construct a list of page objects in your entry script and hand it to st.navigation, which returns the currently selected page. You then call that page's .run() method to execute it. This inverts the old model: the entry script becomes a dispatcher that decides what runs, rather than a page that happens to be first alphabetically.

The practical win is conditional navigation. Because pages are just Python objects you build at runtime, you can filter the list based on the logged-in user's role, feature flags, or environment. An admin sees an admin page; a regular user does not, and — crucially — the page is not merely hidden in the sidebar, it is absent from the router, so a direct URL to it will not resolve. You can also define sections, set icons and titles per page, and mark a page as the default. The old pages/ convention could not do any of this without hacks, because the file listing was the source of truth.

st.page_link is the complementary primitive for in-page navigation. It renders a link to a registered page, and because it is a link rather than a button, it participates in the browser's normal navigation model — middle-click opens a new tab, right-click copies the URL, back button works. This matters more than it sounds. A button that calls a Python function to switch pages cannot be bookmarked, cannot be opened in a new tab, and confuses users who expect links to behave like links. If you have ever built a custom sidebar of st.button calls to fake navigation, st.page_link is the fix. It takes a page reference and optional label, icon, and query params, and it produces an anchor tag under the hood.

The router also interacts with query params, which is how deep links actually work. Each page has a URL path derived from its name (or an explicit url_path you supply), and any st.query_params you set are appended. That means a link to a specific record — /detail?record_id=42 — can land on the detail page with the right parameter already parsed when the page's script runs. The page script reads st.query_params at the top, fetches the record, and renders. The catch is that query params are read at the start of a rerun, so if you set them mid-script you will not see the new value until the next rerun; treat them as inputs, not as a live variable.

One gotcha worth internalising: st.navigation must be called once, early, and the page it returns should be run exactly once. If you call st.navigation inside a function that runs conditionally, or call .run() twice, you will get duplicated elements or confusing errors. Think of the entry script as main() in a CLI program: parse the route, dispatch, and get out of the way. Everything else — layout, widgets, data loading — belongs in the page modules, which should be importable and testable in isolation. That separation is also what makes AppTest practical for multipage apps: you can point it at a specific page script and exercise it without booting the whole router.

## 中文

舊式嘅 Streamlit 多頁應用係靠慣例運作：你將 Python 檔案放入入口腳本旁邊嘅 pages/ 目錄，Streamlit 就會自動發現佢哋、按檔名排序、幫你建立側邊欄導覽。呢個模型仍然支援，但較新版本透過 st.navigation 同 st.Page 提供一個明確嘅路由器。你唔再靠檔案系統，而係喺入口腳本度建立一串 page 物件，交俾 st.navigation，佢會回傳當前選中嘅頁面。然後你呼叫嗰個 page 嘅 .run() 方法去執行佢。呢個做法將舊模型反轉：入口腳本變成一個分派器，決定咩要跑，而唔係一個啱啱排第一嘅頁面。

實際好處係條件式導覽。因為頁面只係你喺執行期建立嘅 Python 物件，你可以根據登入用戶嘅角色、功能旗標或者環境去過濾個清單。管理員見到管理頁；普通用戶見唔到，而且關鍵係——嗰個頁面唔止喺側邊欄隱藏，佢根本唔存在於路由器入面，所以直接打 URL 都解析唔到。你可以定義分區、為每頁設定圖示同標題、標記預設頁。舊嘅 pages/ 慣例冇乜辦法做到呢啲，因為檔案清單就係真相來源。

st.page_link 係頁內導覽嘅互補原語。佢渲染一條指向已註冊頁面嘅連結，而因為佢係連結唔係按鈕，佢會參與瀏覽器正常嘅導覽模型——中鍵開新分頁、右鍵複製 URL、返回鍵有效。呢點比聽落重要。一個呼叫 Python 函數去切換頁面嘅按鈕冇得加書籤、冇得喺新分頁開，仲會混淆啲以為連結應該似連結嘅用戶。如果你曾經建立過自訂側邊欄，用一堆 st.button 去假裝導覽，st.page_link 就係解決方案。佢接受一個 page 參考，加上可選嘅標籤、圖示同 query params，底層會產生一個 anchor 標籤。

路由器亦同 query params 互動，而呢個就係深層連結真正運作嘅方式。每個頁面有一條由佢名衍生嘅 URL 路徑（或者你明確提供嘅 url_path），而你設定嘅任何 st.query_params 都會被附加。即係話一條指向特定記錄嘅連結——/detail?record_id=42——可以落到 detail 頁，而當頁面腳本執行嗰陣，正確嘅參數已經解析好。頁面腳本喺頂部讀 st.query_params、攞記錄、渲染。陷阱係 query params 喺 rerun 開始時讀取，所以如果你喺腳本中途設定佢哋，你要等到下一次 rerun 先見到新值；將佢哋當作輸入，唔好當作即時變數。

有個陷阱值得記住：st.navigation 必須喺早期呼叫一次，而佢回傳嘅 page 應該只執行一次。如果你喺一個條件執行嘅函數入面呼叫 st.navigation，或者呼叫 .run() 兩次，你就會得到重複元素或者令人困惑嘅錯誤。將入口腳本當作 CLI 程式嘅 main()：解析路由、分派、然後讓開。其他所有嘢——佈局、組件、資料載入——都屬於頁面模組，佢哋應該可以獨立 import 同獨立測試。呢個分離亦正正係令 AppTest 對多頁應用變得實用嘅原因：你可以指向特定頁面腳本並測試佢，而唔需要啟動成個路由器。

## Key Takeaway

st.navigation and st.Page replace filesystem convention with an explicit router you build at runtime, which is what makes role-based pages, deep links, and testable page modules possible.

## Related Concepts
- st.navigation
- st.page_link

## Diagram
```mermaid
flowchart TD
    A[Entry Script Runs] --> B[Build Page Objects]
    B --> C[Filter by User Role or Flags]
    C --> D[Call st.navigation with List]
    D --> E[Router Returns Selected Page]
    E --> F[Call page.run Method]
    F --> G[Page Renders]
    D --> H[st.page_link Renders Real Links]
    H --> E
```
