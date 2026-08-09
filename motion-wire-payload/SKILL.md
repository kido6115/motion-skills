---
name: motion-wire-payload
description: Animate a dot travelling along a wire between two labelled endpoints while a payload pill below reveals the message contents, showing one request or response at a time. Use whenever the user wants to visualise protocol handshakes (TCP/TLS/HTTP), API calls, RPC, webhooks, tool calls, client-server round trips, message passing between two services, or asks for 握手、請求回應、呼叫、封包往返 visuals — including 'animate how the browser talks to the server'.
---

# 雙端連線與載荷（wire payload）

12 種資料動畫語彙的第 10 種。一次只送一件，送到才算數。載荷 pill 讓抽象的「一個請求」有具體內容可讀。

## 核心原則

**版面靜止，只讓一個元素動。**

這套語彙的說服力來自克制：所有結構、標籤、格線都固定不動，畫面上只有一個東西
在變化（一個點、一條填充、一個勾）。讀者的眼睛因此不需要選擇要看哪裡。

一張卡只用一種語彙。若一個概念需要兩種動態才講得清楚，那是兩張卡。

## 什麼時候用這個語彙

適合：
- 協定握手：TCP 三向、TLS、HTTP 請求回應
- API / RPC / webhook 呼叫與回傳
- 兩個服務之間的訊息往返，且內容值得展示

不適合（改用其他語彙）：
- 中間有處理站（改用 04 管線傳遞）
- 多筆同時往返（改用 12 多軌通關）
- 要表達重試迴圈（改用 11 環形循環）

## 視覺結構

```
  [client] ────────●──────▶ [server:443]
                   
        ┌─────────────────────────┐
        │ SYN seq=0 win=64240     │  ← 載荷隨傳輸逐字顯示
        └─────────────────────────┘
```

**唯一會動的東西：**線上的一顆點（含方向小箭頭），以及載荷 pill 內逐字揭露的文字。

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
<div class="viz v10">
    <div class="wire" style="top:38%"></div>
    <span class="pill ep" style="left:17%">client</span>
    <span class="pill ep" style="left:83%">server</span>
    <i class="trav t10"></i>
    <div class="payload">SYN seq=0</div>
  </div>
```

### CSS

```css
.v10{width:100%}
.v10 .ep{position:absolute;top:38%;transform:translate(-50%,-50%)}
.t10{top:38%;animation:call 4.2s infinite}
@keyframes call{
  0%,6%{left:17%;opacity:0}
  12%{opacity:1}
  52%,64%{left:83%;opacity:1}
  74%,100%{left:83%;opacity:0}
}
.payload{position:absolute;bottom:14px;left:50%;transform:translateX(-50%);
  border:1px solid color-mix(in srgb,var(--a) 45%,transparent);border-radius:4px;padding:4px 9px;
  font-size:9.5px;color:var(--a);background:color-mix(in srgb,var(--a) 8%,transparent);
  animation:glow 4.2s infinite}
@keyframes glow{0%,50%{opacity:.4}60%,86%{opacity:1}100%{opacity:.4}}
```

## 可調參數

| 參數 | 說明 |
|---|---|
| 方向 | 回程把起訖對調，並讓箭頭反向；端點 pill 只有「正在送出的那端」用強調色 |
| 逐字揭露 | 顯示字數 = `全長 × min(1, 進度×1.25)`，讓文字比點早一步到齊 |
| 多步串接 | 把訊息做成陣列，一則送達後停 0.5s 再進下一則；換階段時整卡強調色跟著換 |

## 常見失誤

- 兩端 pill 同時高亮，看不出誰在送 → 只有來源端用強調色描邊
- 載荷 pill 寬度隨字數變動會抖 → 寬度依完整字串預先量好並固定
- 來回方向只靠點的位置判斷太弱 → 加一個 1.2px 的方向箭頭跟著點走

## 交付前檢查

- [ ] 動畫區以外的元素完全靜止
- [ ] 循環週期 4–5 秒，且回到起點時沒有跳格
- [ ] 強調色只用在「正在動的元素」與問句，其餘用 `--tx` / `--dim`
- [ ] 微說明、陳述句、問句三行齊全，且問句不是陳述句的改寫
- [ ] 有 `@media (prefers-reduced-motion: reduce){*{animation:none!important}}`
- [ ] 在 375px 寬度下不溢出、文字不重疊
