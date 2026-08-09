---
name: motion-lane-gate
description: Animate several parallel lanes where most dots pass through and one is stopped dead at a barrier, showing filtering and blocking. Use whenever the user wants to visualise guardrails, content moderation, firewall or WAF rules, rate limiting, validation layers, feature flags, canary rejection, or asks for 過濾、攔截、放行、阻擋、多軌 visuals — including 'show what happens to bad requests'.
---

# 多軌通關（lane gate）

12 種資料動畫語彙的第 12 種。放行與攔阻放在同一畫面同時發生，讀者不必想像「如果失敗會怎樣」。

## 核心原則

**版面靜止，只讓一個元素動。**

這套語彙的說服力來自克制：所有結構、標籤、格線都固定不動，畫面上只有一個東西
在變化（一個點、一條填充、一個勾）。讀者的眼睛因此不需要選擇要看哪裡。

一張卡只用一種語彙。若一個概念需要兩種動態才講得清楚，那是兩張卡。

## 什麼時候用這個語彙

適合：
- guardrails、內容審查、輸入輸出過濾
- 防火牆／WAF 規則、限流、驗證層
- 任何「多數通過、少數被擋」的判定

不適合（改用其他語彙）：
- 全部都會通過（沒有對比就不需要這個語彙）
- 判定只有一層而且是全有全無（改用 08 勾選與量表）
- 重點在被擋之後的處理（改用 04 管線傳遞）

## 視覺結構

```
 ─────────────────────────●──▶     通過
 ──────────────●│                  被擋（紅點停在閘門）
 ────────────●─────────────▶       通過（delay 錯開）
```

**唯一會動的東西：**每一軌的點沿 `left` 前進；被擋的那顆停在閘門處後淡出。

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
<div class="viz v12">
    <div class="ln"><i style="animation-delay:0s"></i></div>
    <div class="ln blocked"><span class="bar"></span><i style="animation-delay:.5s"></i></div>
    <div class="ln"><i style="animation-delay:1s"></i></div>
  </div>
```

### CSS

```css
.v12{flex-direction:column;gap:15px;width:100%}
.v12 .ln{position:relative;height:1px;background:rgba(255,255,255,.12);width:100%}
.v12 .ln i{position:absolute;top:-3px;width:7px;height:7px;border-radius:50%;background:var(--a);
  box-shadow:0 0 8px var(--a);animation:pass 4s infinite}
.v12 .ln.blocked i{background:#D46A5A;box-shadow:0 0 8px #D46A5A;animation:block 4s infinite}
.v12 .bar{position:absolute;left:52%;top:-6px;width:1px;height:13px;background:#D46A5A}
@keyframes pass{0%{left:0;opacity:0}8%{opacity:1}80%,100%{left:97%;opacity:1}}
@keyframes block{0%{left:0;opacity:1}40%,62%{left:50%;opacity:1}75%,100%{left:50%;opacity:0}}
```

## 可調參數

| 參數 | 說明 |
|---|---|
| 閘門位置 | `left:52%`，被擋的點停在 50%，視覺上剛好貼住 |
| `animation-delay` | 0 / .5 / 1s，避免三軌整齊劃一 |
| 被擋的顏色 | `#D46A5A`；這是整套語彙唯一允許出現的紅色 |

## 常見失誤

- 被擋的點直接消失，看不出是被擋 → 先停住 20% 週期再淡出
- 三軌都用強調色，紅色的警示性被稀釋 → 通過用強調色、攔阻用紅色，不要第三種顏色
- 閘門畫成整條垂直線橫跨三軌，會讀成「全部都被擋」 → 閘門只畫在被擋的那一軌

## 交付前檢查

- [ ] 動畫區以外的元素完全靜止
- [ ] 循環週期 4–5 秒，且回到起點時沒有跳格
- [ ] 強調色只用在「正在動的元素」與問句，其餘用 `--tx` / `--dim`
- [ ] 微說明、陳述句、問句三行齊全，且問句不是陳述句的改寫
- [ ] 有 `@media (prefers-reduced-motion: reduce){*{animation:none!important}}`
- [ ] 在 375px 寬度下不溢出、文字不重疊
