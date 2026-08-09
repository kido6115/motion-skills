---
name: motion-pattern-picker
description: Pick the right motion pattern for a concept before building any animated diagram or infographic. Use this FIRST whenever the user asks for an animated diagram, a data visualisation with movement, an explainer card, an infographic grid, or says things like 做一個動畫圖、視覺化這個流程、把這個概念畫成圖 — it routes to one of twelve dedicated motion skills instead of inventing an ad-hoc animation.
---

# 動畫語彙選擇器

一套 12 種動畫語彙的索引。每種語彙都有專屬 skill，裡面有可直接複製的實作與參數。
這個 skill 的工作只有一件事：**在動手之前，先挑對語彙。**

## 核心原則

版面靜止，只讓一個元素動。一張卡只用一種語彙；需要兩種動態，就是兩張卡。

## 怎麼挑

先問這個概念的骨架是什麼，再對照下表：

| 概念的骨架 | 用哪一種 |
|---|---|
| A 包住 B 包住 C | 01 巢狀強調 |
| 幾個並列項目，各有完成度 | 02 序列填充 |
| 看過範例後推出下一筆 | 03 逐列生成 |
| 資料經過好幾站處理 | 04 管線傳遞 |
| 一個東西被轉換成另一種表示 | 05 落點映射 |
| 在一堆候選中選出一批 | 06 掃描選取 |
| 產出是一個一個吐出來的 | 07 逐格產出 |
| 條件通過之後分數才成立 | 08 勾選與量表 |
| 絕大多數不動，只改一小部分 | 09 稀疏脈動 |
| 兩端之間一來一回 | 10 雙端連線與載荷 |
| 沒有終點，會一直轉 | 11 環形循環 |
| 多數通過、少數被擋 | 12 多軌通關 |

## 完整清單

| # | skill | 名稱 | 表達 |
|---|---|---|---|
| 01 | `motion-nested-emphasis` | 巢狀強調 | 「包含」與層級關係 |
| 02 | `motion-sequential-fill` | 序列填充 | 步驟完成度與權重 |
| 03 | `motion-exemplar-completion` | 逐列生成 | 「由範例推出結果」 |
| 04 | `motion-pipeline-transit` | 管線傳遞 | 資料流經多個處理站 |
| 05 | `motion-point-mapping` | 落點映射 | 「轉換成另一種表示」 |
| 06 | `motion-scanning-select` | 掃描選取 | 搜尋、命中與範圍 |
| 07 | `motion-token-emit` | 逐格產出 | 串流式輸出與節奏 |
| 08 | `motion-checklist-gauge` | 勾選與量表 | 驗證通過與量化結果 |
| 09 | `motion-sparse-pulse` | 稀疏脈動 | 「只改一小部分」 |
| 10 | `motion-wire-payload` | 雙端連線與載荷 | 兩端之間的請求與回應 |
| 11 | `motion-orbiting-loop` | 環形循環 | 沒有終點的迴圈 |
| 12 | `motion-lane-gate` | 多軌通關 | 過濾、放行與攔阻 |

挑定之後，讀對應 skill 的 SKILL.md，照裡面的實作與檢查清單做。
若同一頁要放多張卡，依列分配強調色：綠 `#7FBF6A` → 藍 `#6FA8DC` → 琥珀 `#D9A05B` → 紫 `#9E8FD0`。

## 挑不到的時候

如果概念的骨架不在上表，不要硬套。可能的情況：
- 這個概念根本不需要動畫，靜態圖更清楚
- 它其實是兩個概念，拆成兩張卡
- 它需要互動而不是循環播放（做成可播放／單步的元件，仍沿用其中一種語彙的視覺）
