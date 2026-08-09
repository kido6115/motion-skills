# 動畫語彙 Skills

12 種資料動畫語彙，各自封裝成一個 Agent Skill，外加一個選擇器 skill。

共通原則：**版面靜止，只讓一個元素動。**

## 內容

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

## 安裝

Claude Code（專案層級）：

```bash
mkdir -p .claude/skills
cp -r motion-*/ .claude/skills/
```

使用者層級改成 `~/.claude/skills/`。安裝後 `/skills` 應該看得到這 13 個。

## 每個 skill 裡有什麼

```
motion-xxx/
├── SKILL.md              語彙說明、適用與不適用、實作、參數、常見失誤、檢查清單
└── assets/pattern.html   可直接用瀏覽器打開的單卡示範
```

要改寫某個語彙時，先開 `assets/pattern.html` 跑一次，確認動態符合預期再移植。
