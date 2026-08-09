---
name: motion-point-mapping
description: Animate a labelled chip that flies into a scatter field and settles as a point, showing a value being transformed into another representation. Use whenever the user wants to explain embeddings, vectorisation, hashing, dimensionality reduction, clustering, feature extraction, or asks for 向量、嵌入、投影、分群、落點 visuals — including 'show how text becomes a vector'.
---

# 落點映射（point mapping）

12 種資料動畫語彙的第 5 種。左邊是人看得懂的東西，右邊是機器的座標空間；那一段飛行就是「轉換」本身。

## 核心原則

**版面靜止，只讓一個元素動。**

這套語彙的說服力來自克制：所有結構、標籤、格線都固定不動，畫面上只有一個東西
在變化（一個點、一條填充、一個勾）。讀者的眼睛因此不需要選擇要看哪裡。

一張卡只用一種語彙。若一個概念需要兩種動態才講得清楚，那是兩張卡。

## 什麼時候用這個語彙

適合：
- embedding：詞或句子變成向量
- 投影與降維：高維資料落到 2D
- 分群：新樣本落到哪一群旁邊

不適合（改用其他語彙）：
- 轉換有多個中間步驟（改用 04 管線傳遞）
- 重點在「找出鄰居」而非「落點」（改用 06 掃描選取）
- 沒有空間概念的轉換，例如格式轉檔（改用 10 雙端連線）

## 視覺結構

```
                    ┌──────────────┐
  ["refund"] ●─────▶│  ·   ·    ●  │  ← 飛進去後停在某個座標
                    │     ·   ·    │
                    │  ·        ·  │
                    └──────────────┘
```

**唯一會動的東西：**一顆點從 chip 旁飛入右側空間並停住；背景散點固定不動。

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
<div class="viz v05">
    <span class="pill chip">"refund"</span>
    <div class="space">
      <i style="left:22%;top:30%"></i><i style="left:58%;top:22%"></i><i style="left:70%;top:52%"></i>
      <i style="left:36%;top:66%"></i><i style="left:80%;top:70%"></i><i style="left:16%;top:78%"></i>
    </div>
    <i class="trav t05"></i>
  </div>
```

### CSS

```css
.v05{width:100%}
.v05 .chip{position:absolute;left:4%;top:50%;transform:translateY(-50%)}
.space{position:absolute;right:3%;top:6%;bottom:6%;width:52%;border:1px solid rgba(255,255,255,.1);border-radius:4px}
.space i{position:absolute;width:4px;height:4px;border-radius:50%;background:#4E7FA8}
.t05{animation:embed 4.6s infinite}
@keyframes embed{0%,16%{left:17%;top:50%}44%,100%{left:72%;top:38%}}
```

## 可調參數

| 參數 | 說明 |
|---|---|
| 落點座標 | `left:72%;top:38%`，刻意落在既有散點的鄰近處，暗示語意相近 |
| 飛行占比 | 週期的 16%→44%，後半段停留讓讀者確認落點 |
| 散點數量 | 5–8 顆，多了會看不出新來的那顆 |

## 常見失誤

- 落點與既有散點重疊，看不出是新的 → 落在群集邊緣，並保留光暈
- 散點也在動，就分不清誰是主角 → 背景散點一律靜態、低彩度
- chip 的文字太長擠掉空間框 → chip 內容控制在 10 字元內

## 交付前檢查

- [ ] 動畫區以外的元素完全靜止
- [ ] 循環週期 4–5 秒，且回到起點時沒有跳格
- [ ] 強調色只用在「正在動的元素」與問句，其餘用 `--tx` / `--dim`
- [ ] 微說明、陳述句、問句三行齊全，且問句不是陳述句的改寫
- [ ] 有 `@media (prefers-reduced-motion: reduce){*{animation:none!important}}`
- [ ] 在 375px 寬度下不溢出、文字不重疊
