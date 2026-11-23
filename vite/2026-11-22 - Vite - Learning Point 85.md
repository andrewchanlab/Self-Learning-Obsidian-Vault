---
title: "2026-11-22 - Vite - Learning Point 85"
tags:
  - learning
  - vite
created: 2026-11-22
---

# The Two Kinds of Failures: Resolution Errors vs Transform Errors, and How to Tell Them Apart

## English

When Vite throws an error in dev, the most useful first question is: did it fail to find a file, or did it fail to process one it found? These are the two halves of the pipeline, and they produce very different symptoms.

A resolution error happens before any code is transformed. Vite's resolver tries to turn an import specifier into a real file path: it consults your resolve.alias map, tries the extensions in resolve.extensions, checks the conditions in resolve.conditions (like 'import' vs 'require', 'browser' vs 'node'), and finally looks for index files in directories. If all of that fails, you get an error like 'Failed to resolve import "..." from "src/App.tsx". Does the file exist?'. Notice the shape: it names the importer and the specifier, but not a line number, because there is no transformed code yet. Common causes: a typo in the import path, a missing file extension when the file is not in resolve.extensions, a package that is ESM-only but imported from a CommonJS context, or a case mismatch on a case-insensitive filesystem that only breaks on Linux CI.

A transform error happens after resolution succeeds. Vite has the file open, has chosen a plugin to handle it (by file extension or by a plugin's transform hook), and that plugin threw. Examples: a TypeScript syntax error, a JSX expression that does not parse, a CSS file with an invalid @import, a plugin that rejects your config. These errors usually name a file and a line/column, and the stack trace points into the plugin, not into Vite's resolver. They are also the ones you can reproduce by running the same file through the underlying tool (tsc, esbuild, postcss) directly.

Why the distinction matters practically. Resolution errors are almost always about configuration or file layout — they survive a page reload, they do not depend on what code you wrote inside the file, and they often affect every import of the same specifier. Transform errors are about content — they appear only when the bad file is actually reached, they change when you edit the file, and they often come with a precise location. If you are debugging, resolution errors send you to vite.config, tsconfig paths, and package.json exports; transform errors send you to the file's contents and the plugin that owns it.

A third, sneakier category sits between them: a file resolves, transforms fine, but its emitted code fails at runtime in the browser (a missing export, a circular import that produced undefined). Those show up as browser console errors, not Vite terminal errors, and the fix is usually to check the module graph for a cycle or to verify the export actually exists. Knowing which of the three layers you are in — resolve, transform, or runtime — cuts debugging time dramatically, because each layer has its own tools and its own usual suspects.

## 中文

當 Vite 在開發模式拋出錯誤，最有用的第一個問題是：它是找不到檔案，還是找到了但處理失敗？這是管線的兩半，會產生非常不同的症狀。

解析錯誤（resolution error）發生在任何程式碼被轉換之前。Vite 的解析器試著把 import 識別符變成真實的檔案路徑：它查你的 resolve.alias 對照表、試 resolve.extensions 裡的副檔名、檢查 resolve.conditions 裡的條件（像 'import' 對 'require'、'browser' 對 'node'），最後在目錄裡找 index 檔案。如果全部失敗，你會得到像「Failed to resolve import "..." from "src/App.tsx". Does the file exist?」的錯誤。注意它的形狀：它指名 importer 與識別符，但沒有行號，因為還沒有被轉換的程式碼。常見原因：import 路徑打錯字、檔案不在 resolve.extensions 裡而你又沒寫副檔名、某個套件是 ESM-only 卻從 CommonJS 情境 import、或在大小寫不敏感檔案系統上的大小寫不符，只在 Linux CI 上才爆。

轉換錯誤（transform error）發生在解析成功之後。Vite 已經打開檔案、選了一個 plugin 來處理它（依副檔名或依 plugin 的 transform hook），而那個 plugin 拋錯。例子：TypeScript 語法錯誤、解析不了的 JSX 表達式、有無效 @import 的 CSS 檔案、拒絕你設定的 plugin。這些錯誤通常指名檔案與行/列，堆疊追蹤指向 plugin 內部，而不是 Vite 的解析器。它們也是你可以用底層工具（tsc、esbuild、postcss）直接跑同一個檔案來重現的那些。

為什麼這個區分在實務上重要。解析錯誤幾乎總是關於設定或檔案佈局——它們在頁面重新載入後依然存在、不依賴你在檔案裡寫了什麼、而且常常影響同一個識別符的每個 import。轉換錯誤是關於內容——只在壞檔案真正被觸及時出現、你編輯檔案時會改變、而且常常帶精確位置。除錯時，解析錯誤把你送去 vite.config、tsconfig paths 與 package.json exports；轉換錯誤把你送去檔案內容與擁有它的 plugin。

還有第三個更狡猾的類別夾在中間：檔案解析成功、轉換也成功，但吐出的程式碼在瀏覽器執行時失敗（缺少 export、循環 import 產生了 undefined）。那些顯示為瀏覽器 console 錯誤，不是 Vite 終端錯誤，修法通常是檢查模組圖找循環，或驗證 export 真的存在。知道自己身處三層中的哪一層——解析、轉換、或執行時——會大幅縮短除錯時間，因為每一層都有自己的工具與自己的慣性嫌疑犯。

## Key Takeaway

Resolution errors point at configuration and file layout, transform errors point at file contents and plugins, and runtime errors point at the browser — knowing which layer you're in halves the debugging.

## Related Concepts
- Module resolution conditions
- Plugin transform hooks

## Diagram
```mermaid
flowchart TD
    A[Import specifier found] --> B[Resolver tries alias extensions conditions index]
    B --> C{File resolved}
    C -->|No| D[Resolution error names importer and specifier no line]
    C -->|Yes| E[Plugin transform hook runs]
    E --> F{Transform succeeds}
    F -->|No| G[Transform error names file and line points into plugin]
    F -->|Yes| H[Module served to browser]
    D --> I[Fix config or file layout]
    G --> I
```
