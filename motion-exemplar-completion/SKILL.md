---
name: motion-exemplar-completion
description: Animate a column of example pairs where the first few are already filled and the last one fills itself in, showing inference from examples. Use whenever the user wants to explain few-shot prompting, pattern induction, autocomplete, template matching, lookup tables that predict the next row, or asks for 範例推導、逐列生成、few-shot 的圖 — including 'show how it learns from examples'.
---

# 逐列生成（exemplar completion）

12 種資料動畫語彙的第 3 種。前幾列是既成事實，最後一列自己補上——這個對比就是「從範例歸納出規則」的視覺說法。

## 核心原則

**版面靜止，只讓一個元素動。**

這套語彙的說服力來自克制：所有結構、標籤、格線都固定不動，畫面上只有一個東西
在變化（一個點、一條填充、一個勾）。讀者的眼睛因此不需要選擇要看哪裡。

一張卡只用一種語彙。若一個概念需要兩種動態才講得清楚，那是兩張卡。

## 什麼時候用這個語彙

適合：
- few-shot prompting、in-context learning
- 由既有樣本推出下一筆：自動補完、規則歸納
- 對照表：左邊給輸入，右邊產生輸出

不適合（改用其他語彙）：
- 每列彼此獨立、沒有推導關係（改用 02 序列填充）
- 要強調產出的過程而非結果（改用 07 逐格產出）
- 列數超過 6（畫面會太密，改用表格）

## 視覺結構

```
Q  ····  [A]      ← 既有範例，靜止
Q  ····  [A]
Q  ····  [A]
Q  ····  [?]  →  [A]   ← 只有這格會變
```

**唯一會動的東西：**最後一列的答案格：從 `?`（暗）變成填色的 `A`，其餘三列完全不動。

## 卡片外框

這個語彙預設放在標準卡片裡。外框結構固定：

```
┌────────────────────────────────┐
│ (01)  標題                      │  ← 編號圈用強調色描邊，標題白色大寫字距
├────────────────────────────────┤  ← 1px 分隔線
│                                │
│         [ 動畫區 104px ]        │  ← 只有這裡會動
│                                │
│   微說明（9.5px，#5E665C，置中）  │  ← 描述「正在發生什麼」
│   陳述句（11.5px，白）           │  ← 這個圖想講的重點
│   ? 問句（11.5px，強調色）        │  ← 留給讀者的追問
└────────────────────────────────┘
```

微說明、陳述句、問句三行都要寫，缺一行卡片就會顯得只是裝飾。
問句用來把讀者推向下一個問題，不要寫成答案的重複。

## 共用設計 token

```css
--bg:#080A09        /* 頁面底色，接近純黑但不是 #000 */
--card:#0D100E      /* 卡片底，比頁面亮一階 */
--line:rgba(255,255,255,.075)  /* 分隔線／未啟用邊框 */
--tx:#E4EAE0        /* 主文字 */
--dim:#7C857A       /* 次文字 */
--a:<強調色>        /* 每張卡一色 */
```

強調色四選一（同一頁多張卡時，每列共用一色）：
綠 `#7FBF6A`、藍 `#6FA8DC`、琥珀 `#D9A05B`、紫 `#9E8FD0`。

其餘固定值：全站等寬字體、卡片圓角 7px、卡片 padding 13–14px、
動畫區高度 104px、動畫週期 4–5 秒無限循環、標題字距 .11em。

## 實作

核心程式碼如下。完整可直接開啟的示範放在 `assets/pattern.html`，
要改寫時先開那個檔案跑一次，確認動態符合預期再移植。

### HTML

```html
<div class="viz v03">
    <div class="qa"><span class="pill">Q</span><span class="dots">····</span><span class="pill a">A</span></div>
    <div class="qa"><span class="pill">Q</span><span class="dots">····</span><span class="pill a">A</span></div>
    <div class="qa"><span class="pill">Q</span><span class="dots">····</span><span class="pill a">A</span></div>
    <div class="qa"><span class="pill">Q</span><span class="dots">····</span><span class="pill a">?</span></div>
  </div>
```

### CSS

```css
.v03{flex-direction:column;gap:7px;width:100%}
.v03 .qa{display:flex;align-items:center;gap:8px}
.v03 .qa .dots{flex:1;color:#4C5449;font-size:11px;letter-spacing:3px;text-align:center}
.v03 .a{transition:.3s}
.v03 .qa:nth-child(4) .a{animation:gen 4.4s infinite}
@keyframes gen{
  0%,55%{background:var(--card);color:#4C5449}
  66%,92%{background:color-mix(in srgb,var(--a) 30%,transparent);color:var(--tx);border-color:var(--a)}
}
```

## 可調參數

| 參數 | 說明 |
|---|---|
| 變化時點 | 週期的 55%→66%，前面留足夠時間讓讀者讀完既有範例 |
| 範例列數 | 3 列示範 + 1 列生成是最好讀的比例 |
| `?` 的顏色 | `#4C5449`，要暗到一眼看出「還沒有答案」 |

## 常見失誤

- 四列都在動，範例與生成的分界就消失了 → 只讓最後一列動
- 生成瞬間太快（<0.3s）會像閃爍 → 用 transition 讓顏色過渡
- 把 Q 與 A 用箭頭連起來，會變成 04 管線傳遞的語彙 → 用點狀留白就好

## 交付前檢查

- [ ] 動畫區以外的元素完全靜止
- [ ] 循環週期 4–5 秒，且回到起點時沒有跳格
- [ ] 強調色只用在「正在動的元素」與問句，其餘用 `--tx` / `--dim`
- [ ] 微說明、陳述句、問句三行齊全，且問句不是陳述句的改寫
- [ ] 有 `@media (prefers-reduced-motion: reduce){*{animation:none!important}}`
- [ ] 在 375px 寬度下不溢出、文字不重疊
