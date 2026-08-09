---
name: motion-scanning-select
description: Animate a selection circle that sweeps across a dot grid, lighting up whichever dots fall inside it, showing search and hit selection. Use whenever the user wants to visualise vector search / top-k nearest neighbour, database index scans, log filtering, radar or monitoring sweeps, A/B cohort selection, or asks for 搜尋、掃描、命中、篩選範圍 visuals.
---

# 掃描選取（scanning select）

12 種資料動畫語彙的第 6 種。圈到哪裡哪裡亮，讀者立刻理解「選取是有範圍的，而且範圍會移動」。

## 核心原則

**版面靜止，只讓一個元素動。**

這套語彙的說服力來自克制：所有結構、標籤、格線都固定不動，畫面上只有一個東西
在變化（一個點、一條填充、一個勾）。讀者的眼睛因此不需要選擇要看哪裡。

一張卡只用一種語彙。若一個概念需要兩種動態才講得清楚，那是兩張卡。

## 什麼時候用這個語彙

適合：
- 向量檢索的 top-k、最近鄰
- 索引掃描、log 篩選、監控輪詢
- 任何「移動的選取框 + 命中集合」

不適合（改用其他語彙）：
- 選取條件固定不動（直接畫靜態高亮就好，不需要動畫）
- 命中的元素之後還要被處理（改用 04 管線傳遞）
- 重點是通過／擋下的判定（改用 12 多軌通關）

## 視覺結構

```
 ●  ●  ·  ·  ·  ·        ·  ·  ●  ●  ·  ·
 ●  ·  ·  ·  ·  ·   →    ·  ·  ●  ·  ·  ·
 ●  ●  ·  ·  ·  ·        ·  ·  ·  ●  ·  ·
 ╰─○─╯                        ╰─○─╯
```

**唯一會動的東西：**掃描圈的 `left`，以及被圈到的那組點的顏色（用 delay 對齊圈的位置）。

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
<div class="viz v06">
    <div class="dgrid">
      <i class="h"></i><i class="h"></i><i class="h h2"></i><i class="h h2"></i><i class="h h3"></i><i class="h h3"></i>
      <i class="h"></i><i></i><i class="h h2"></i><i></i><i class="h h3"></i><i></i>
      <i class="h"></i><i class="h"></i><i></i><i class="h h2"></i><i></i><i class="h h3"></i>
    </div>
    <div class="scan"></div>
  </div>
```

### CSS

```css
.v06 .dgrid{display:grid;grid-template-columns:repeat(6,10px);gap:9px}
.v06 .dgrid i{width:5px;height:5px;border-radius:50%;background:#333A32}
.v06 .dgrid i.h{animation:hit 5s infinite}
.v06 .dgrid i.h2{animation-delay:1.7s}
.v06 .dgrid i.h3{animation-delay:3.4s}
@keyframes hit{0%,20%{background:var(--a)}30%,100%{background:#333A32}}
.scan{position:absolute;width:34px;height:34px;border:1px solid var(--a);border-radius:50%;
  top:50%;margin-top:-17px;animation:scan 5s infinite}
@keyframes scan{0%,20%{left:16%}34%,54%{left:42%}68%,100%{left:68%}}
```

## 可調參數

| 參數 | 說明 |
|---|---|
| 停靠點 | 3 個位置 × 各停 20% 週期；`scan` 與 `hit` 用同一組時間軸 |
| 命中組 | 以 class `h / h h2 / h h3` 分組，delay 各差 1.7s |
| 圈徑 | 34px，約等於 3 欄寬，太大就看不出「選取」 |

## 常見失誤

- 圈移動與點亮起不同步 → 兩個 keyframes 的週期必須完全一致（此處 5s）
- 只寫 `.h2` 卻沒有 `.h`，動畫不會啟動 → class 要寫成 `h h2`
- 未命中的點顏色太亮，對比不足 → 未命中用 `#333A32`

## 交付前檢查

- [ ] 動畫區以外的元素完全靜止
- [ ] 循環週期 4–5 秒，且回到起點時沒有跳格
- [ ] 強調色只用在「正在動的元素」與問句，其餘用 `--tx` / `--dim`
- [ ] 微說明、陳述句、問句三行齊全，且問句不是陳述句的改寫
- [ ] 有 `@media (prefers-reduced-motion: reduce){*{animation:none!important}}`
- [ ] 在 375px 寬度下不溢出、文字不重疊
