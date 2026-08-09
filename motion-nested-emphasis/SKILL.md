---
name: motion-nested-emphasis
description: Animate a set of nested boxes so the highlight cycles outward-to-inward, showing containment and hierarchy. Use this whenever the user wants to visualise 'A contains B contains C' — AI>ML>DL, monorepo>package>module, VPC>subnet>pod, scope narrowing, taxonomy levels — or asks for 巢狀、層級、包含關係、範圍收斂 diagrams, even if they only say 'make a diagram of how these layers relate'.
---

# 巢狀強調（nested emphasis）

12 種資料動畫語彙的第 1 種。用輪替的高亮，讓讀者依序看見「外層包住內層」，而不是一次看到三個框卻不知道從哪讀起。

## 核心原則

**版面靜止，只讓一個元素動。**

這套語彙的說服力來自克制：所有結構、標籤、格線都固定不動，畫面上只有一個東西
在變化（一個點、一條填充、一個勾）。讀者的眼睛因此不需要選擇要看哪裡。

一張卡只用一種語彙。若一個概念需要兩種動態才講得清楚，那是兩張卡。

## 什麼時候用這個語彙

適合：
- 層級／包含關係：AI > ML > DL、VPC > subnet > pod
- 範圍由大到小收斂：市場 > 客群 > 目標客戶
- 分類法的層級（taxonomy），且層數 2–4 層

不適合（改用其他語彙）：
- 層數超過 4 層（改用清單或樹狀圖，巢狀框會擠爆）
- 元素之間是並列而非包含（改用 02 序列填充）
- 要表達流動或先後順序（改用 04 管線傳遞）

## 視覺結構

```
┌─ AI ───────────────────┐
│  ┌─ ML ─────────────┐  │
│  │   ┌─ DL ─────┐   │  │
│  │   └──────────┘   │  │
│  └──────────────────┘  │
└────────────────────────┘
     高亮：外 → 中 → 內 → 全暗 → 重來
```

**唯一會動的東西：**每層的背景填色與外光暈，依 delay 錯開，同一時間只有一層亮著。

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
<div class="viz">
    <div class="n1"><span>AI</span>
      <div class="n2"><span>ML</span>
        <div class="n3"><span>DL</span></div>
      </div>
    </div>
  </div>
```

### CSS

```css
.n1{border:1px solid #6FA8DC;border-radius:5px;padding:13px;position:relative}
.n2{border:1px solid #6FA8DC;border-radius:4px;padding:12px;position:relative}
.n3{border:1px solid var(--a);border-radius:3px;width:64px;height:22px}
.n1,.n2,.n3{animation:hi 4.2s infinite}
.n2{animation-delay:1.4s}
.n3{animation-delay:2.8s}
.n1>span,.n2>span,.n3>span{position:absolute;top:2px;left:4px;font-size:7.5px;color:var(--dim)}
@keyframes hi{
  0%,22%{background:transparent;box-shadow:none}
  8%,16%{background:color-mix(in srgb,var(--a) 22%,transparent);
         box-shadow:0 0 12px color-mix(in srgb,var(--a) 35%,transparent)}
}
```

## 可調參數

| 參數 | 說明 |
|---|---|
| 週期 | `4.2s`；每多一層加約 1.2s，太快會讀不出順序 |
| delay | 第 n 層 = (n-1) × 週期/層數 |
| 亮度 | `color-mix(in srgb,var(--a) 22%,transparent)` 已足夠，填太滿會蓋掉標籤 |

## 常見失誤

- 三層邊框全用強調色，會分不出誰在亮 → 外兩層用中性藍灰，只有目前高亮的那層變色
- 層標籤放在框中央會被內層蓋住 → 標籤釘在各層左上角，字級 7.5px
- 用 scale 放大來強調，會讓外層跟著抖 → 只改背景與 box-shadow，不動幾何

## 交付前檢查

- [ ] 動畫區以外的元素完全靜止
- [ ] 循環週期 4–5 秒，且回到起點時沒有跳格
- [ ] 強調色只用在「正在動的元素」與問句，其餘用 `--tx` / `--dim`
- [ ] 微說明、陳述句、問句三行齊全，且問句不是陳述句的改寫
- [ ] 有 `@media (prefers-reduced-motion: reduce){*{animation:none!important}}`
- [ ] 在 375px 寬度下不溢出、文字不重疊
