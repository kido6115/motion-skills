---
name: motion-pipeline-transit
description: Animate a single dot travelling along a wire and pausing at each labelled node, showing data flowing through a multi-stage pipeline. Use whenever the user wants to visualise ETL, RAG retrieval, CI/CD stages, request routing through hops, middleware chains, message queues, or asks for 管線、流程、資料流、經過哪些節點 diagrams — including 'show how the request gets processed'.
---

# 管線傳遞（pipeline transit）

12 種資料動畫語彙的第 4 種。停頓是重點：點在每個節點停一下，讀者才會意識到「這裡發生了處理」，而不是一條直線滑過去。

## 核心原則

**版面靜止，只讓一個元素動。**

這套語彙的說服力來自克制：所有結構、標籤、格線都固定不動，畫面上只有一個東西
在變化（一個點、一條填充、一個勾）。讀者的眼睛因此不需要選擇要看哪裡。

一張卡只用一種語彙。若一個概念需要兩種動態才講得清楚，那是兩張卡。

## 什麼時候用這個語彙

適合：
- 多階段處理：ETL、RAG（query → docs → answer）、CI 各 stage
- 請求經過多個中介：gateway → service → db
- 任何「經過 N 站」且各站有名字的流程

不適合（改用其他語彙）：
- 只有兩端、中間沒有處理站（改用 10 雙端連線）
- 流程會回頭或循環（改用 11 環形循環）
- 多條路徑同時進行（改用 12 多軌通關）

## 視覺結構

```
[query] ────●──── [docs] ───────── [answer]
            ↑
   在節點停 10% 週期，再走下一段
```

**唯一會動的東西：**一顆帶光暈的點，沿 `left` 百分比在節點之間移動並停留。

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
<div class="viz v04">
    <div class="wire"></div>
    <span class="pill node" style="left:15%">query</span>
    <span class="pill node" style="left:50%">docs</span>
    <span class="pill node" style="left:85%">answer</span>
    <i class="trav t04"></i>
  </div>
```

### CSS

```css
.v04{width:100%}
.node{position:absolute;transform:translate(-50%,-50%);top:50%}
.t04{top:50%;animation:pipe 4.6s infinite}
@keyframes pipe{0%,10%{left:15%}26%,36%{left:50%}52%,100%{left:85%}}
```

## 可調參數

| 參數 | 說明 |
|---|---|
| 節點位置 | `left:15% / 50% / 85%`，用 `translateX(-50%)` 對齊中心 |
| 停留比例 | 每站停約 10% 週期；站數多時降到 6% |
| 週期 | `4.6s` / 3 站；每多一站加 1.2s |

## 常見失誤

- 點等速滑過不停留，就退化成裝飾動畫 → keyframes 一定要有平台段
- 節點 pill 沒有底色，線會穿過文字 → pill 的 background 設 `var(--card)`
- 點的直徑大於線的節點間距，看起來會黏在一起 → 點 7px、節點間距至少 30%

## 交付前檢查

- [ ] 動畫區以外的元素完全靜止
- [ ] 循環週期 4–5 秒，且回到起點時沒有跳格
- [ ] 強調色只用在「正在動的元素」與問句，其餘用 `--tx` / `--dim`
- [ ] 微說明、陳述句、問句三行齊全，且問句不是陳述句的改寫
- [ ] 有 `@media (prefers-reduced-motion: reduce){*{animation:none!important}}`
- [ ] 在 375px 寬度下不溢出、文字不重疊
