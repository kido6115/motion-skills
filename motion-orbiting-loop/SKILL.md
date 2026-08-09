---
name: motion-orbiting-loop
description: Animate dots orbiting a ring past fixed phase labels, showing a process with no endpoint. Use whenever the user wants to visualise agent loops (plan/act/observe), event loops, polling, retry with backoff, OODA or PDCA cycles, reconciliation loops in Kubernetes, or asks for 循環、迴圈、輪詢、重試、agent loop visuals — including 'show how the agent keeps going'.
---

# 環形循環（orbiting loop）

12 種資料動畫語彙的第 11 種。沒有終點的形狀本身就是論述：這個流程不會結束，只會再轉一圈。

## 核心原則

**版面靜止，只讓一個元素動。**

這套語彙的說服力來自克制：所有結構、標籤、格線都固定不動，畫面上只有一個東西
在變化（一個點、一條填充、一個勾）。讀者的眼睛因此不需要選擇要看哪裡。

一張卡只用一種語彙。若一個概念需要兩種動態才講得清楚，那是兩張卡。

## 什麼時候用這個語彙

適合：
- agent loop：plan → act → observe
- 控制迴圈：Kubernetes reconcile、PID、PDCA
- 輪詢、重試、事件迴圈

不適合（改用其他語彙）：
- 流程有明確終點（改用 04 管線傳遞）
- 每圈的內容不同、需要標示第幾圈（改用 07 逐格產出）
- 階段超過 5 個（環上標籤會擠成一團）

## 視覺結構

```
          PLAN
           ●
      ╭─────────╮
      │         │      ← 環與標籤固定，只有點在轉
   ●  │         │  ●
      ╰─────────╯
  OBSERVE     ACT
```

**唯一會動的東西：**整個環容器 `rotate(360deg)` 線性旋轉；點固定在環上、標籤留在外面不轉。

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
<div class="viz v11">
    <div class="ring"><i></i><i></i><i></i></div>
    <span class="lb" style="top:8px;left:50%;transform:translateX(-50%)">PLAN</span>
    <span class="lb" style="bottom:10px;left:12%">OBSERVE</span>
    <span class="lb" style="bottom:10px;right:12%">ACT</span>
  </div>
```

### CSS

```css
.ring{width:76px;height:76px;border:1px solid rgba(255,255,255,.16);border-radius:50%;
  position:relative;animation:spin 6s linear infinite}
@keyframes spin{to{transform:rotate(360deg)}}
.ring i{position:absolute;width:7px;height:7px;border-radius:50%;background:var(--a);box-shadow:0 0 8px var(--a);
  top:-4px;left:50%;margin-left:-3.5px;transform-origin:3.5px 42px}
.ring i:nth-child(2){transform:rotate(120deg);opacity:.5}
.ring i:nth-child(3){transform:rotate(240deg);opacity:.5}
.v11 .lb{position:absolute;font-size:8.5px;color:var(--dim)}
```

## 可調參數

| 參數 | 說明 |
|---|---|
| 速度 | `6s linear`；越慢越像「持續運轉」，越快越像「忙碌」 |
| 點數 | 3 顆對應 3 階段；主點滿透明度，其餘 opacity .5 |
| `transform-origin` | `3.5px 42px` = 點半徑 + 環半徑，改環尺寸時要一起改 |

## 常見失誤

- 標籤跟著環一起轉，會轉到看不懂 → 標籤放在環外的絕對定位，不進旋轉容器
- 用 ease 曲線會讓迴圈有起停感 → 一定要 `linear`
- 沒有畫箭頭時方向不明 → 讓主點亮、尾隨點漸暗，自然形成方向

## 交付前檢查

- [ ] 動畫區以外的元素完全靜止
- [ ] 循環週期 4–5 秒，且回到起點時沒有跳格
- [ ] 強調色只用在「正在動的元素」與問句，其餘用 `--tx` / `--dim`
- [ ] 微說明、陳述句、問句三行齊全，且問句不是陳述句的改寫
- [ ] 有 `@media (prefers-reduced-motion: reduce){*{animation:none!important}}`
- [ ] 在 375px 寬度下不溢出、文字不重疊
