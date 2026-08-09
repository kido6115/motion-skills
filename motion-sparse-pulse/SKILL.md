---
name: motion-sparse-pulse
description: Animate a grid where the vast majority of cells stay frozen and only a handful pulse, showing that just a small subset changes. Use whenever the user wants to visualise LoRA / parameter-efficient fine-tuning, sparse updates, diffs against a large baseline, cache hits, hotspots in a codebase, partial rollouts, or asks for 稀疏、局部更新、只改一小部分、熱點 visuals.
---

# 稀疏脈動（sparse pulse）

12 種資料動畫語彙的第 9 種。靜止的比例本身就是訊息：99% 不動，才顯得那 1% 珍貴。

## 核心原則

**版面靜止，只讓一個元素動。**

這套語彙的說服力來自克制：所有結構、標籤、格線都固定不動，畫面上只有一個東西
在變化（一個點、一條填充、一個勾）。讀者的眼睛因此不需要選擇要看哪裡。

一張卡只用一種語彙。若一個概念需要兩種動態才講得清楚，那是兩張卡。

## 什麼時候用這個語彙

適合：
- LoRA / PEFT：凍結權重 vs 可訓練權重
- 差異更新：只有少數欄位／檔案改變
- 熱點分布：少數節點承載大部分流量

不適合（改用其他語彙）：
- 變動的比例超過三成（稀疏感消失，改用 02 序列填充）
- 變動有先後順序（改用 07 逐格產出）
- 要指出「哪一區」被選中（改用 06 掃描選取）

## 視覺結構

```
●  ·  ·  ·  ·  ●     ← 只有標示 .on 的點在呼吸
·  ·  ·  ·  ●  ·
·  ·  ·  ●  ·  ·
       frozen
```

**唯一會動的東西：**少數點的 opacity 與 box-shadow 來回脈動；其餘點永遠是 `#2E332C`。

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
<div class="viz v09">
    <div class="dgrid">
      <i class="on" style="animation-delay:0s"></i><i></i><i></i><i></i><i></i><i class="on" style="animation-delay:.4s"></i>
      <i></i><i></i><i></i><i></i><i class="on" style="animation-delay:.8s"></i><i></i>
      <i></i><i></i><i></i><i class="on" style="animation-delay:1.2s"></i><i></i><i></i>
    </div>
  </div>
```

### CSS

```css
.v09 .dgrid{display:grid;grid-template-columns:repeat(6,10px);gap:11px}
.v09 .dgrid i{width:5px;height:5px;border-radius:50%;background:#2E332C}
.v09 .dgrid i.on{background:var(--a);animation:pulse 2.6s infinite}
@keyframes pulse{0%,100%{opacity:.35;box-shadow:none}50%{opacity:1;box-shadow:0 0 8px var(--a)}}
```

## 可調參數

| 參數 | 說明 |
|---|---|
| 比例 | 18 格中亮 4 格（約 20%）；要更戲劇化就降到 5% |
| `animation-delay` | 0 / .4 / .8 / 1.2s，避免同步呼吸變成整齊閃爍 |
| 週期 | `2.6s`，比其他語彙短，因為它是背景狀態不是流程 |

## 常見失誤

- 亮點同步脈動會像故障燈 → delay 一定要錯開
- 凍結的點太亮，稀疏對比就沒了 → 凍結色壓到接近底色
- 在旁邊加百分比文字反而削弱視覺 → 讓比例自己說話，文字只寫 frozen

## 交付前檢查

- [ ] 動畫區以外的元素完全靜止
- [ ] 循環週期 4–5 秒，且回到起點時沒有跳格
- [ ] 強調色只用在「正在動的元素」與問句，其餘用 `--tx` / `--dim`
- [ ] 微說明、陳述句、問句三行齊全，且問句不是陳述句的改寫
- [ ] 有 `@media (prefers-reduced-motion: reduce){*{animation:none!important}}`
- [ ] 在 375px 寬度下不溢出、文字不重疊
