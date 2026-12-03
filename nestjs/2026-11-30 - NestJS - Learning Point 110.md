---
title: "2026-11-30 - NestJS - Learning Point 110"
tags:
  - learning
  - nestjs
created: 2026-11-30
---

# Custom Route Decorators with createParamDecorator: Turning Request Data into Typed Arguments

## English

NestJS ships with parameter decorators like @Body(), @Query(), @Param() and @Headers(), but the framework also exposes a factory called createParamDecorator() that lets you define your own. A parameter decorator is a function that attaches metadata to a handler's parameter position; at request time, NestJS reads that metadata, calls the factory function you supplied, and passes the return value as the argument. This is how you avoid repeating the same three lines of extraction logic in every controller method.

Suppose every authenticated route needs the current user's id, which some guard has stashed on the request object. Instead of writing @Req() req and then reading req.user.id in every handler, you write a decorator: export const CurrentUser = createParamDecorator((data, ctx) => ctx.switchToHttp().getRequest().user). Now a handler can declare @CurrentUser() user: UserDto and receive a typed value. The ExecutionContext argument is important: it abstracts over HTTP, WebSocket and RPC, so the same decorator can be written to work in more than one transport if you branch on ctx.getType().

The factory's first argument, conventionally called data, is whatever you pass inside the decorator's parentheses. So @CurrentUser('id') can be implemented to return user.id while @CurrentUser() returns the whole object. This makes one small decorator cover many call sites. You can also combine a param decorator with a pipe: @CurrentUser(new ParseUUIDPipe()) id: string causes NestJS to run the pipe on the value your decorator produced, giving you validation for free.

A subtle but useful trick is to use createParamDecorator purely for its side effect of running pipes. Some teams write a decorator that returns the raw request body and attach a ValidationPipe to it, or write a decorator that reads a header and validates it as an enum. Because pipes run after the decorator factory returns, you get the full validation pipeline without touching the handler body.

One caution: param decorators are evaluated per request, so keep the factory cheap. If it needs to do real work (database lookups, crypto), do that in a guard or interceptor and stash the result on the request object; the decorator should just read it. Also remember that custom param decorators do not replace guards — they only extract and optionally transform data, they do not decide whether the request is allowed to proceed.

## 中文

NestJS 內建了 @Body()、@Query()、@Param()、@Headers() 等引數裝飾器，但框架亦提供了一個名為 createParamDecorator() 的工廠函式，讓你自訂裝飾器。引數裝飾器本質上是一個把 metadata 附加到某個 handler 引數位置的函式；到了請求發生時，NestJS 會讀取該 metadata、呼叫你提供的工廠函式，並把回傳值當作引數傳入。這正是讓你不用在每個 controller 方法裡重複寫三行抽取邏輯的關鍵。

假設每個已驗證的路由都需要目前使用者的 id，而某個 guard 已經把它塞進 request 物件。與其在每個 handler 裡寫 @Req() req 然後讀 req.user.id，你可以寫一個裝飾器：export const CurrentUser = createParamDecorator((data, ctx) => ctx.switchToHttp().getRequest().user)。這樣 handler 只需宣告 @CurrentUser() user: UserDto 就能拿到有型別的值。ExecutionContext 這個引數很重要：它抽象了 HTTP、WebSocket 與 RPC，所以同一個裝飾器只要用 ctx.getType() 分支，就可以跨多種 transport 使用。

工廠函式的第一個引數慣例上叫 data，就是你寫在裝飾器括號裡的東西。所以 @CurrentUser('id') 可以實作成回傳 user.id，而 @CurrentUser() 則回傳整個物件。一個小裝飾器就能覆蓋大量呼叫點。你還可以把引數裝飾器與 pipe 結合：@CurrentUser(new ParseUUIDPipe()) id: string 會讓 NestJS 對你裝飾器產生的值再跑一次 pipe，免費獲得驗證。

一個細緻但好用的技巧：純粹為了觸發 pipe 而使用 createParamDecorator。有些團隊會寫一個回傳原始 request body 的裝飾器並掛上 ValidationPipe，或寫一個讀取 header 並以 enum 驗證的裝飾器。因為 pipe 是在裝飾器工廠回傳之後才執行，你就能在不碰 handler 內文的情況下享有完整的驗證管線。

一個提醒：引數裝飾器是每個請求都會被求值的，所以工廠要保持廉價。如果它需要做真正的工作（資料庫查詢、加密），請在 guard 或 interceptor 裡做，並把結果暫存在 request 物件上；裝飾器只負責讀取。另外要記住，自訂引數裝飾器不能取代 guard — 它們只抽取、選擇性轉換資料，不決定請求是否獲準繼續。

## Key Takeaway

createParamDecorator turns repeated request-extraction code into a named, typed, pipe-compatible parameter decorator.

## Related Concepts
- Custom Decorators and Metadata
- The Execution Context

## Diagram
```mermaid
flowchart TD
    A[Handler declares CurrentUser parameter] --> B[Decorator attaches metadata to parameter]
    B --> C[Nest reads metadata at request time]
    C --> D[Factory receives data and ExecutionContext]
    D --> E[Factory extracts value from request]
    E --> F[Pipes run on produced value]
    F --> G[Typed argument injected into handler]
```
