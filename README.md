# VLA Expert Skill

[English](README_EN.md) · **繁體中文**　／　[安裝](#安裝) · [來源索引](skill/references/HANDBOOK_INDEX.md) · [VLA Handbook](https://github.com/sou350121/VLA-Handbook)

**模型看準了杯子，換到真機卻總是抓偏。先查資料、控制，還是模型？**

VLA Expert 會從手冊找相關實驗，再沿引文核對論文與實作。問一個定義，可以得到附來源的短答。要選模型或排查故障，可以要求它列出支持證據、可能的反例，以及下一次實驗怎樣區分它們。

<a id="如何使用"></a>

## 從一個可驗證的問題開始

在已安裝技能的 Codex 中，試試這句。

> `$vla-expert` 同一批桌面抓取示範，離線重播看起來正常，真機卻總是落在杯子後方。請把相機與動作時間差、座標轉換、動作分塊分開檢查。每項給一個能推翻假設的觀察，列出還缺哪些紀錄。

**怎樣看回答的品質？** 如果有人說系統「跑到 30 Hz」，先問這個數字指的是相機取樣、策略推論，還是控制器執行。再查每次推論產生多少步動作、實際執行幾步，以及觀測從取樣到執行隔了多久。只知道頻率，還不能判斷抓偏的原因。

### 換個問題試試

- **驗收數採**　同一任務多收一倍成功示範，能補足哪些狀態？請設計能看出失敗恢復能力的留出測試。
- **比較策略**　比較 Diffusion Policy 和 Flow Matching。先對齊機器人、任務、控制頻率和推論預算，再指出還不能直接比較的結果。
- **讀論文**　作者談到泛化，測的是新物件、新場景，還是新機器人？請附原文位置和測試條件。
- **看產業消息**　把展示、訂單、實際交付和第三方驗證分開，各自附上日期與原始來源。

## 安裝

在目標專案開啟終端機。以下為 Bash 範例，會把完整的 `skill/` 複製到專案內，遇到同名技能就停止。

```bash
git clone https://github.com/sou350121/VLA-expert-skill.git &&
mkdir -p .agents/skills &&
test ! -e .agents/skills/vla-expert && test ! -L .agents/skills/vla-expert &&
cp -R VLA-expert-skill/skill .agents/skills/vla-expert
```

<details>
<summary>Windows 安裝 · PowerShell</summary>

```powershell
$dest = Join-Path "." ".agents/skills/vla-expert"
if (Test-Path -LiteralPath $dest) { throw "Skill already installed" }
git clone https://github.com/sou350121/VLA-expert-skill.git
if ($LASTEXITCODE -ne 0) { throw "Clone failed" }
New-Item -ItemType Directory -Force -Path (Split-Path -Parent $dest) | Out-Null
Copy-Item -LiteralPath "./VLA-expert-skill/skill" -Destination $dest -Recurse
```

</details>

已經安裝過？先保留本機修改，再更新整個技能目錄。只對下載的儲存庫執行 `git pull`，不會更新先前複製的檔案。

[其他安裝方式與 Claude Code、Cursor 設定](INSTALL.md) · [技能行為](skill/SKILL.md)

<a id="現行知識與歷史快照"></a>
<a id="自動更新"></a>

## 追到原始證據

1. [當前閱讀導覽](skill/references/HANDBOOK_CURRENT.md)列出來源版本、涵蓋範圍和選讀建議。
2. [完整來源索引](skill/references/HANDBOOK_INDEX.md)可依方法、公司或任務找理論、部署、產業和雙周報。每個連結都指向一個固定版本。
3. [逐檔清單](skill/references/handbook-manifest.json)可核對版本與檔案雜湊。要引用數字，仍須回到原論文或公告核對條件。

來源每日同步。同步日期只代表收錄進度，文件數也不能直接當成論文數。舊版[專家記憶](skill/references/VLA_EXPERT_MEMORY.md)保留當時的推論，機率、估值和預測沒有隨索引重算。遇到來源缺頁、僅有自報或事後補錄，回答應說明限制。

<a id="開發驗證"></a>

<details>
<summary><strong>維護者</strong> · 驗證已發布的來源版本</summary>

在技能儲存庫根目錄執行。手冊副本須包含清單指定的提交。

```bash
python -m unittest discover -s scripts -p 'test_*.py'
python scripts/build-expert-memory.py --handbook /path/to/VLA-Handbook --check
```

日更只維護導覽、索引及逐檔清單。程式、路由或發布規則的修改須由維護者審核。詳見[維護範圍](AGENTS.md)與[平台轉接說明](platforms/codex/SYSTEM_PROMPT.md)。

</details>

[MIT 授權](LICENSE) · [更新記錄](CHANGELOG.md) · [回報問題](https://github.com/sou350121/VLA-expert-skill/issues)
