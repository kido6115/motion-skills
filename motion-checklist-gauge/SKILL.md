---
name: motion-checklist-gauge
description: Animate a set of checkboxes ticking in sequence followed by a gauge climbing, showing that a score only moves once the criteria pass. Use whenever the user wants to visualise eval results, quality gates, test suites, compliance audits, release readiness, scoring rubrics, or asks for 勾選、檢查表、評分、量表、驗收門檻 visuals — including 'show how we know it's good enough'.
---

# 勾選與量表（checklist gauge）

12 種資料動畫語彙的第 8 種。先勾選、後升分的順序，把「分數是條件通過的結果」講清楚，而不是憑空跳出一個數字。

## 核心原則

**版面靜止，只讓一個元素動。**

這套語彙的說服力來自克制：所有結構、標籤、格線都固定不動，畫面上只有一個東西
在變化（一個點、一條填充、一個勾）。讀者的眼睛因此不需要選擇要看哪裡。

一張卡只用一種語彙。若一個概念需要兩種動態才講得清楚，那是兩張卡。

## 什麼時候用這個語彙

適合：
- 評測結果：correctness / groundedness / safety
- 品質門檻、release gate、稽核項目
- 任何「條件通過 → 指標上升」的因果

不適合（改用其他語彙）：
- 只有分數沒有條件（改用 02 序列填充）
- 條件之間是選擇而非全部滿足（改用 12 多軌通關）
- 要表達持續監控而非一次驗收（改用 09 稀疏脈動）

## 視覺結構

```
☑ correctness      ← delay 0s
☑ groundedness     ← delay .4s
☑ safety           ← delay .8s
────────────────────────────
████████████████████░  0.90   ← 勾完才開始爬
```

**唯一會動的東西：**三個勾（邊框顏色 + ✓ 的 opacity）依序出現，接著量表寬度 38% → 94%。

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
<div class="viz v08">
    <div class="ck"><span class="box" style="animation-delay:0s"></span>correctness</div>
    <div class="ck"><span class="box" style="animation-delay:.4s"></span>groundedness</div>
    <div class="ck"><span class="box" style="animation-delay:.8s"></span>safety</div>
    <div class="gauge"><b></b></div>
  </div>
```

### CSS

```css
.v08{flex-direction:column;gap:8px;width:100%;align-items:flex-start}
.v08 .ck{display:flex;align-items:center;gap:9px;font-size:10px;color:#A8B0A4}
.v08 .box{width:13px;height:13px;border:1px solid rgba(255,255,255,.28);border-radius:2px;
  position:relative;animation:tick 4.6s infinite}
.v08 .box::after{content:"✓";position:absolute;inset:0;display:grid;place-items:center;font-size:9px;
  color:var(--a);opacity:0;animation:tickm 4.6s infinite;animation-delay:inherit}
@keyframes tick{0%,10%{border-color:rgba(255,255,255,.28)}16%,88%{border-color:var(--a)}100%{border-color:rgba(255,255,255,.28)}}
@keyframes tickm{0%,10%{opacity:0}16%,88%{opacity:1}100%{opacity:0}}
.gauge{width:100%;height:3px;background:rgba(255,255,255,.1);margin-top:6px;border-radius:2px;overflow:hidden}
.gauge b{display:block;height:100%;width:38%;background:var(--a);animation:score 4.6s infinite}
@keyframes score{0%,12%{width:38%}56%,90%{width:94%}100%{width:38%}}
```

## 可調參數

| 參數 | 說明 |
|---|---|
| `animation-delay` | 0 / .4 / .8s，靠 inline style 指定，`::after` 用 `animation-delay:inherit` |
| 量表起訖 | 38% → 94%；不要從 0 開始，暗示原本就有基準分 |
| 升分時點 | 週期 12%→56%，晚於最後一個勾 |

## 常見失誤

- 在 keyframe 選擇器裡寫 `var()` 或 `calc()` 當百分比——CSS 不支援 → 用 `animation-delay` 錯開
- 分數數字用文字動畫逐格跳，等寬字體下會抖 → 用量表寬度表達，數字寫靜態的最終值
- 勾和分數同時動，因果就消失了 → 量表起跑時點必須晚於最後一個勾

## 交付前檢查

- [ ] 動畫區以外的元素完全靜止
- [ ] 循環週期 4–5 秒，且回到起點時沒有跳格
- [ ] 強調色只用在「正在動的元素」與問句，其餘用 `--tx` / `--dim`
- [ ] 微說明、陳述句、問句三行齊全，且問句不是陳述句的改寫
- [ ] 有 `@media (prefers-reduced-motion: reduce){*{animation:none!important}}`
- [ ] 在 375px 寬度下不溢出、文字不重疊
