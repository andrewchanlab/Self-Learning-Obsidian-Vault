---
title: "2026-11-23 - Flutter - Learning Point 83"
tags:
  - learning
  - flutter
created: 2026-11-23
---

# Zero-Copy Thinking: How Flutter Shares Immutable Data and When It Copies

## English

Dart's widget system leans heavily on immutability. A StatelessWidget's fields are final, and when you rebuild, you construct a new widget object rather than mutating the old one. This sounds wasteful — thousands of allocations per frame — but the cost is tiny because Dart objects are small and the garbage collector is generational. More importantly, immutability enables a crucial optimization: when Flutter compares the new widget to the old one in canUpdate (same runtimeType and same key), it reuses the Element and only diffs the fields. If you pass an identical const widget instance, Flutter can short-circuit the rebuild entirely, because const constructors are canonicalized — two identical const expressions evaluate to the same object in memory. This is why marking widgets const is not just style advice; it is a real performance lever.

Where sharing turns into copying is at boundaries. When you pass data across an isolate, Dart cannot share mutable objects; it either copies (for most objects) or transfers ownership (for TransferableTypedData and, in newer Dart, some typed data). Sending a large Uint8List to an isolate via Isolate.run copies it by default, doubling peak memory; wrapping it in TransferableTypedData moves the bytes without a copy. Similarly, when you send data across a platform channel, the standard message codec copies values into a binary format and back — a 10 MB image crossing MethodChannel is serialized and deserialized, which is why large binary payloads should go through a file path or a shared texture rather than the channel itself.

Strings are immutable in Dart and are interned in some cases (const strings, literals), so passing a string around does not copy its bytes. Lists and maps are mutable, so passing them into a widget does not copy either — the widget just holds a reference. The danger is aliasing: if the parent mutates the same list later, the child sees the change without a rebuild, which is a subtle bug. The fix is to treat collections as immutable (List.unmodifiable, or copying on write) or to use packages that enforce it.

Images deserve special mention. Flutter's ImageCache stores decoded images keyed by their provider (network URL, asset path, memory bytes). Two Image widgets pointing at the same URL share one decoded bitmap, so you are not decoding twice. But if you load the same bytes through two different providers (one via NetworkImage, one via MemoryImage of the same bytes), you get two entries and two bitmaps. Understanding this is how you diagnose "why is my app using 400 MB of RAM" — usually duplicate decoded images or images at full resolution when a thumbnail would do, not a leak in the usual sense.

Finally, records and patterns (added in Dart 3) give you lightweight immutable value types without writing a class. A record like (int x, int y) compares by value with ==, which makes it safe to use as a key in a Map or as a widget field without worrying about identity. This is a quiet but significant improvement for code that previously needed a full data class with equality overrides just to pass two numbers around.

## 中文

Dart 的 widget 系統高度依賴不可變性。StatelessWidget 的欄位是 final，重建時你是建一個新的 widget 物件，而不是改舊的。聽起來很浪費——每幀數千次配置——但成本很小，因為 Dart 物件很小，而且垃圾回收是分代的。更重要的是，不可變性帶來一個關鍵最佳化：當 Flutter 在 canUpdate 裡比較新舊 widget（相同 runtimeType 與相同 key）時，它會重用 Element，只 diff 欄位。如果你傳入同一個 const widget 例項，Flutter 可以完全跳過重建，因為 const 建構子會被正規化（canonicalize）——兩個相同的 const 表示式在記憶體中是同一個物件。這就是為什麼標記 const 不只是風格建議，而是實實在在的效能槓桿。

共享變成複製的地方在邊界上。當你把資料傳過 isolate，Dart 無法共享可變物件；它要嘛複製（大部分物件），要嘛轉移所有權（TransferableTypedData，以及較新 Dart 中部分 typed data）。用 Isolate.run 把一個大的 Uint8List 送到 isolate 預設會複製，峰值記憶體翻倍；包成 TransferableTypedData 就能搬移位元組而不複製。同樣地，把資料送過 platform channel 時，標準訊息編碼器會把值序列化成二進位再反序列化回來——一張 10 MB 的圖片過 MethodChannel 會被序列化再反序列化，這就是為什麼大型二進位負載應該走檔案路徑或共享紋理，而不是走 channel 本身。

Dart 的字串是不可變的，某些情況下會被駐留（intern，例如 const 字串與字面量），所以傳字串不會複製其位元組。List 與 Map 是可變的，傳進 widget 也不會複製——widget 只是持有參考。危險在於別名（aliasing）：如果父層之後改了同一個 list，子層會在沒有重建的情況下看到變化，這是個微妙的 bug。解法是把集合視為不可變（List.unmodifiable，或寫入時複製），或使用強制不可變的套件。

圖片值得特別一提。Flutter 的 ImageCache 以 provider（網路 URL、asset 路徑、記憶體位元組）為 key 儲存已解碼的圖片。兩個指向同一 URL 的 Image widget 共享一張已解碼點陣圖，所以不會解碼兩次。但如果你用兩個不同的 provider 載入同樣的位元組（一個用 NetworkImage，一個用同一位元組的 MemoryImage），你會得到兩個條目與兩張點陣圖。理解這點，你就能診斷「為什麼我的 App 用了 400 MB 記憶體」——通常是重複解碼的圖片，或本該用縮圖卻載入全解析度，而不是一般意義上的洩漏。

最後，Dart 3 加入的 record 與 pattern 讓你不用寫類別就能得到輕量的不可變值型別。像 (int x, int y) 這樣的 record 用 == 依值比較，讓它能安全地當作 Map 的 key 或 widget 欄位，不必擔心身分問題。對於以前只為了傳兩個數字就得寫一個帶 equality 覆寫的完整資料類別的程式碼來說，這是安靜但重要的改進。

## Key Takeaway

Immutability enables cheap rebuilds and const canonicalization, but data is copied at isolate and platform-channel boundaries — knowing where sharing stops is the key to diagnosing memory and performance surprises.

## Related Concepts
- TransferableTypedData
- ImageCache

## Diagram
```mermaid
flowchart TD
    A[Immutable Widget Fields] --> B[Rebuild Creates New Widget]
    B --> C[canUpdate Checks Type and Key]
    C --> D[Reuse Element and Diff Fields]
    A --> E[Const Canonicalization]
    E --> F[Identical Instance Short Circuit]
    B --> G[Isolate Boundary]
    G --> H[Copy or Transfer Data]
```
