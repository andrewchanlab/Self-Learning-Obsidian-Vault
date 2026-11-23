---
title: "2026-11-19 - NestJS - Learning Point 76"
tags:
  - learning
  - nestjs
created: 2026-11-19
---

# The CLI's Schematic Engine: What `nest generate` Writes and How to Customise It

## English

The `nest generate` command (usually shortened to `nest g`) feels like magic: you type `nest g resource users` and a controller, service, module, DTOs and tests appear in the right folders, wired together. It is not magic, and understanding the machinery pays off the moment your project's conventions drift from NestJS defaults — a different folder layout, a different test framework, a house style for naming.

Under the hood, the CLI uses a schematic engine. A schematic is a small program that describes a transformation: a set of template files plus rules for where they go and what to substitute. The templates are TypeScript-like files with placeholders, and the rules are functions that decide the destination path and the rendered content. When you run `nest g service`, the CLI resolves the schematic named 'service', asks it for the files it would create, and then applies them to disk. `--dry-run` shows you that list without writing anything, which is the single most useful flag when you are learning what a generator actually does.

The naming logic deserves attention because it is where most surprises come from. The CLI infers the 'name' and 'path' from your argument, applies a case conversion (kebab-case file names, PascalCase class names, camelCase variables), and uses the resulting name inside the templates. `nest g service users/admin` takes the name from the **last** segment (`admin`, giving the class AdminService) and puts the preceding segments into the **directory**: the file lands at `src/users/admin/admin.service.ts`. If you have ever been puzzled by a generated class name, that rule explains it.

Customising is done through a `nest-cli.json` file at the project root, which among other things can point the CLI at a schematic collection of your own. A schematic collection is a folder with a JSON descriptor and a set of template directories. Writing one is a modest amount of work and pays back enormously on a team: every new module, controller or command follows the same shape, includes the same boilerplate (logging setup, a health check stub, your standard test scaffold), and nobody has to remember the house rules. It is the same idea as a project template, but composable and re-runnable.

One practical habit: run generators early and often, and commit the generated output before editing it. Generated code is ordinary code — the CLI does not maintain a link back to the template, so later edits to the schematic will not retroactively change files already generated. Treat the generator as a starting point, not a source of truth, and keep your own conventions documented so that a schematic and a human produce the same result.

## 中文

`nest generate` 指令（通常簡寫成 `nest g`）感覺像魔法：你打 `nest g resource users`，controller、service、module、DTO 和測試就出現在正確的資料夾裡，而且彼此接好線。這不是魔法，而理解這套機制，會在你的專案慣例偏離 NestJS 預設值的那一刻開始回本——不同的資料夾結構、不同的測試框架、自家的命名風格。

在底層，CLI 用的是一套 schematic 引擎。一個 schematic 就是一支描述「如何轉換」的小程式：一組模板檔，加上「它們要放到哪裡、要替換什麼」的規則。模板是帶佔位符的類 TypeScript 檔案，規則是決定目的路徑與渲染內容的函式。當你執行 `nest g service`，CLI 會解析名為 'service' 的 schematic，問它會建立哪些檔案，然後把它們套用到磁碟上。`--dry-run` 會在不寫入任何東西的情況下顯示那份清單，這是學習一個產生器到底做什麼時最有用的旗標。

命名邏輯值得注意，因為大部分的意外都來自這裡。CLI 從你的參數推斷「名稱」與「路徑」，套用大小寫轉換（kebab-case 檔名、PascalCase 類別名、camelCase 變數），再把結果名稱用進模板裡。`nest g service users/admin` 的名稱取自**最後**一段（`admin`，類別因此命名為 AdminService），而前面的段落則變成**目錄**：檔案會落在 `src/users/admin/admin.service.ts`。如果你曾對產生的類別名感到困惑，這條規則就是答案。

客製化是透過專案根目錄的 `nest-cli.json` 進行，它除了其他設定外，可以讓 CLI 指向你自己的一套 schematic collection。一個 schematic collection 就是一個資料夾，裡面有 JSON 描述檔和一組模板目錄。寫一套是中等份量的工作，但在團隊裡回報極大：每個新 module、controller 或指令都遵循相同形狀、包含相同的樣板（日誌設定、健康檢查雛形、你標準的測試骨架），沒有人需要記住內部規則。這和專案模板是同一個概念，但可組合、可重複執行。

一個實用習慣：及早且經常執行產生器，並在編輯之前先提交產生出來的程式碼。產生的程式碼就是普通程式碼——CLI 不會維護指回模板的連結，所以之後修改 schematic 不會回溯改變已產生的檔案。把產生器當成起點，而非真相來源，並把你的慣例記錄下來，好讓 schematic 和人類產出相同的結果。

## Key Takeaway

`nest g` is a schematic engine applying templates with case-converted names — learn `--dry-run` and `nest-cli.json`, and you can make every generated file match your team's house style.

## Related Concepts
- Nest CLI
- code generation schematics

## Diagram
```mermaid
flowchart TD
    A[Run nest generate] --> B[Resolve schematic name]
    B --> C[Read template files]
    C --> D[Infer name and path]
    D --> E[Apply case conversion]
    E --> F[Render content and destinations]
    F --> G[Dry run check]
    G --> H[Write files to disk]
```
