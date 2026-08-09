---
name: motion-token-emit
description: Animate a row of cells filling one at a time with a stepped clip reveal, showing streaming output produced piece by piece. Use whenever the user wants to visualise LLM token streaming, incremental rendering, chunked transfer, batch progress, frame-by-frame generation, or asks for 逐格、串流、一個一個吐出來、token 產出 visuals — including 'show what happens when the model responds'.
---

# 逐格產出（token emit）

12 種資料動畫語彙的第 7 種。離散的一格一格，而不是連續長條——這個差別就是「串流」與「進度條」的分野。

## 核心原則

**版面靜止，只讓一個元素動。**

這套語彙的說服力來自克制：所有結構、標籤、格線都固定不動，畫面上只有一個東西
在變化（一個點、一條填充、一個勾）。讀者的眼睛因此不需要選擇要看哪裡。

一張卡只用一種語彙。若一個概念需要兩種動態才講得清楚，那是兩張卡。

## 什麼時候用這個語彙

適合：
- LLM token 串流、SSE 分段回應
- 分塊傳輸、批次逐筆完成
- 任何「數量可數、逐一產出」的過程

不適合（改用其他語彙）：
- 產出是連續量而非可數個體（改用 02 序列填充）
- 重點在誰產出給誰（改用 10 雙端連線）
- 格數超過 12（改用百分比進度）

## 視覺結構

```
[prompt] ──●──→ [LLM]

  ■ ■ ■ ■ □ □ □ □      ← 用 steps() 一格一格跳，不是平滑長大
```

**唯一會動的東西：**覆蓋層的寬度，以 `steps(8,end)` 離散推進；上方的點同時從 prompt 走向 LLM。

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
<div class="viz v07">
    <div class="wire" style="top:32%"></div>
    <span class="pill node" style="left:20%;top:32%">prompt</span>
    <span class="pill node" style="left:80%;top:32%">LLM</span>
    <i class="trav t07"></i>
    <div class="toks">
      <div class="row"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div>
      <div class="clip"><div class="row"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div></div>
    </div>
  </div>
```

### CSS

```css
.v07{width:100%}
.node{position:absolute;transform:translate(-50%,-50%)}
.t07{top:32%;animation:tok 4.4s infinite}
@keyframes tok{0%{left:20%}46%,100%{left:80%}}
.toks{position:absolute;bottom:12px;left:50%;transform:translateX(-50%);width:max-content}
.toks .row{display:flex;gap:5px;width:max-content}
.toks .row i{width:16px;height:16px;border:1px solid rgba(217,160,91,.38);border-radius:2px}
.toks .clip{position:absolute;top:0;left:0;height:100%;overflow:hidden;width:0;animation:tfill 4.4s infinite}
.toks .clip i{background:rgba(217,160,91,.34);border-color:rgba(217,160,91,.7)}
@keyframes tfill{
  0%{width:0;animation-timing-function:steps(8,end)}
  56%{width:100%}
  92%{width:100%}
  100%{width:0}
}
```

## 可調參數

| 參數 | 說明 |
|---|---|
| `steps(n,end)` | n 等於格數，寫在 keyframe 的 `animation-timing-function` |
| 開始時點 | 點抵達 LLM（約 46%）之後才開始吐格子，因果順序才對 |
| 格子尺寸 | 16px 見方、間距 5px |

## 常見失誤

- 用 `--s/--e` 這類變數當 keyframe 的百分比選擇器——CSS 不支援，動畫會整個失效 → 改用「兩層 + clip 寬度 + steps()」
- 平滑成長會讀成進度條 → 一定要 steps()
- clip 層沒有固定寬度的內層 row，格子會被壓扁 → 內層 `width:max-content`

## 交付前檢查

- [ ] 動畫區以外的元素完全靜止
- [ ] 循環週期 4–5 秒，且回到起點時沒有跳格
- [ ] 強調色只用在「正在動的元素」與問句，其餘用 `--tx` / `--dim`
- [ ] 微說明、陳述句、問句三行齊全，且問句不是陳述句的改寫
- [ ] 有 `@media (prefers-reduced-motion: reduce){*{animation:none!important}}`
- [ ] 在 375px 寬度下不溢出、文字不重疊
