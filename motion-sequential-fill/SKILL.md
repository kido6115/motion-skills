---
name: motion-sequential-fill
description: Animate a stack of labelled progress tracks that fill one after another with staggered delays, showing completeness or relative weight across parallel items. Use whenever the user wants to show checklists filling in, prompt anatomy (role/task/format/limits), quota or budget usage, coverage scores, feature comparison bars, or asks for 序列填充、進度條、完成度、權重 visuals — including vague asks like 'show how these four parts build up'.
---

# 序列填充（sequential fill）

12 種資料動畫語彙的第 2 種。用錯開的填充節奏，把「這些項目彼此並列，但依序完成、份量不同」一次講完。

## 核心原則

**版面靜止，只讓一個元素動。**

這套語彙的說服力來自克制：所有結構、標籤、格線都固定不動，畫面上只有一個東西
在變化（一個點、一條填充、一個勾）。讀者的眼睛因此不需要選擇要看哪裡。

一張卡只用一種語彙。若一個概念需要兩種動態才講得清楚，那是兩張卡。

## 什麼時候用這個語彙

適合：
- 結構拆解：prompt 的 role / task / format / limits
- 完成度或涵蓋率：測試覆蓋、稽核項目
- 並列項目的相對份量：資源配額、時間分配

不適合（改用其他語彙）：
- 只有一個項目（一條進度條不需要語彙，直接寫數字）
- 項目之間有先後依賴（改用 04 管線傳遞）
- 要表達通過／擋下的判定（改用 12 多軌通關）

## 視覺結構

```
role    ████████████████░░░░   88%
task    █████████████░░░░░░░   74%   ← 每條 delay 錯開 0.3s
format  █████████████████░░░   92%
limits  ██████████░░░░░░░░░░   58%
```

**唯一會動的東西：**每條 track 內的填充寬度由 0 長到目標值，其餘全部靜止。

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
<div class="viz v02">
    <div class="r"><em>role</em><i><b style="--w:88%;animation-delay:0s"></b></i></div>
    <div class="r"><em>task</em><i><b style="--w:74%;animation-delay:.3s"></b></i></div>
    <div class="r"><em>format</em><i><b style="--w:92%;animation-delay:.6s"></b></i></div>
    <div class="r"><em>limits</em><i><b style="--w:58%;animation-delay:.9s"></b></i></div>
  </div>
```

### CSS

```css
.v02{flex-direction:column;gap:9px;width:100%}
.v02 .r{display:flex;align-items:center;gap:10px;width:100%}
.v02 em{font-style:normal;font-size:9.5px;color:var(--dim);width:44px;flex:none}
.v02 i{flex:1;height:3px;background:rgba(255,255,255,.1);border-radius:2px;overflow:hidden}
.v02 b{display:block;height:100%;width:0;background:var(--a);animation:fill 4.4s infinite}
@keyframes fill{0%{width:0}14%{width:var(--w)}88%{width:var(--w)}100%{width:0}}
```

## 可調參數

| 參數 | 說明 |
|---|---|
| `--w` | 每條的目標寬度，寫在 inline style 上，讓資料與樣式分離 |
| `animation-delay` | 每條差 0.3s；項目多於 6 條時改成 0.15s |
| 週期 | `4.4s`，其中 0→14% 填充、14→88% 停留、88→100% 收回 |

## 常見失誤

- 四條同時填滿，讀者看不出順序 → 一定要錯開 delay
- 填充結束立刻歸零，畫面像在閃 → 保留約 70% 的週期停在滿格
- 標籤寬度不一致造成 track 起點參差 → 標籤欄固定寬（44px）

## 交付前檢查

- [ ] 動畫區以外的元素完全靜止
- [ ] 循環週期 4–5 秒，且回到起點時沒有跳格
- [ ] 強調色只用在「正在動的元素」與問句，其餘用 `--tx` / `--dim`
- [ ] 微說明、陳述句、問句三行齊全，且問句不是陳述句的改寫
- [ ] 有 `@media (prefers-reduced-motion: reduce){*{animation:none!important}}`
- [ ] 在 375px 寬度下不溢出、文字不重疊
