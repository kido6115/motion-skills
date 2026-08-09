# 動畫語彙 Skills

兩套資料動畫語彙，各自封裝成 Agent Skill：

- `motion-*` — 12 種語彙加一個選擇器，中文說明，示範檔 `assets/pattern.html`
- `anim-*` — 12 種語彙，英文說明，示範檔 `assets/demo.html`，輸出單檔 HTML 卡片

共通原則：**版面靜止，只讓一個元素動。**

## motion-* 內容

| # | 資料夾 | 語彙 |
| 01 | `motion-nested-emphasis/` | 巢狀強調 |
| 02 | `motion-sequential-fill/` | 序列填充 |
| 03 | `motion-exemplar-completion/` | 逐列生成 |
| 04 | `motion-pipeline-transit/` | 管線傳遞 |
| 05 | `motion-point-mapping/` | 落點映射 |
| 06 | `motion-scanning-select/` | 掃描選取 |
| 07 | `motion-token-emit/` | 逐格產出 |
| 08 | `motion-checklist-gauge/` | 勾選與量表 |
| 09 | `motion-sparse-pulse/` | 稀疏脈動 |
| 10 | `motion-wire-payload/` | 雙端連線與載荷 |
| 11 | `motion-orbiting-loop/` | 環形循環 |
| 12 | `motion-lane-gate/` | 多軌通關 |

另有 `motion-pattern-picker/`：在動手前先挑語彙的索引 skill，建議一起安裝。

## anim-* 內容

輸出都是單一自足的 `.html`（inline CSS/JS，不依賴 CDN 與 web font），
每個語彙都提供同樣的 `{ node, tick(t) }` 介面，可共用一個時鐘拼成整頁海報。

| # | 資料夾 | 語彙 | 表達 |
|---|---|---|---|
| 01 | `anim-sequence-chips/` | Sequence Chips | 拆成有序的離散片段 |
| 02 | `anim-flow-pipeline/` | Flow Pipeline | 封包依序經過各站 |
| 03 | `anim-capacity-cells/` | Capacity Cells | 有限空間被逐格填滿 |
| 04 | `anim-typewriter-stream/` | Typewriter Stream | 輸出逐字串流而非一次到齊 |
| 05 | `anim-ratio-meters/` | Ratio Meters | 兩個量之間的比例落差 |
| 06 | `anim-parallel-lanes/` | Parallel Lanes | 多工並行、速度不一、空位重用 |
| 07 | `anim-heat-matrix/` | Heat Matrix | 兩組事物的二維關係 |
| 08 | `anim-distribution-histogram/` | Distribution Histogram | 機率分布的重塑與截斷 |
| 09 | `anim-cycle-loop/` | Cycle Loop | 沒有終點、會回到起點的流程 |
| 10 | `anim-range-track/` | Range Track | 同一軸上容易混淆的多個數字 |
| 11 | `anim-size-morph/` | Size Morph | 同一物件在不同尺寸下的取捨 |
| 12 | `anim-draft-verify/` | Draft and Verify | 先樂觀執行，再逐項驗證 |

## 安裝

Claude Code（專案層級）：

```bash
mkdir -p .claude/skills
cp -r motion-*/ anim-*/ .claude/skills/
```

使用者層級改成 `~/.claude/skills/`。安裝後 `/skills` 應該看得到這 25 個。
只想裝其中一套的話，複製對應前綴即可。

## 每個 skill 裡有什麼

```
motion-xxx/
├── SKILL.md              語彙說明、適用與不適用、實作、參數、常見失誤、檢查清單
└── assets/pattern.html   可直接用瀏覽器打開的單卡示範

anim-xxx/
├── SKILL.md              適用時機、primitive 實作、knobs、設計約定
└── assets/demo.html      可直接用瀏覽器打開的單卡示範
```

要改寫某個語彙時，先開示範檔跑一次，確認動態符合預期再移植。
