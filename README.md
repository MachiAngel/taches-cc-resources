# TÂCHES Claude Code 資源集

一個持續成長的自訂 Claude Code 資源集合，專為實際工作流程打造。

## 理念

當你使用像 Claude Code 這樣的工具時，你有責任假設一切皆有可能。

我用這種心態打造了這些工具。

大膽構想。快樂建造。

— TÂCHES

## 內容概覽

**[指令](#指令)** (共 27 個) - 展開為結構化工作流程的斜線指令
- **元提示**: 將規劃與執行分離，使用分階段提示
- **待辦管理**: 工作中途捕捉上下文，稍後以完整狀態恢復
- **思維模型**: 心智框架（第一性原理、反向思考、80/20 等）
- **深度分析**: 系統化除錯方法論，包含證據收集與假設測試

**[技能](#技能)** (共 6 個) - 能夠研究、生成與自我修復的自主工作流程
- **建立代理技能**: 透過描述你想要的功能來建立新技能
- **建立元提示**: 生成具有依賴偵測的分階段工作流程提示
- **建立斜線指令**: 建立具有正確結構的自訂指令
- **建立子代理**: 為隔離的上下文建立專門的 Claude 實例
- **建立鉤子**: 建立事件驅動的自動化
- **專家級除錯**: 系統化除錯，包含證據收集與假設測試

**[代理](#代理)** (共 3 個) - 用於驗證與品質保證的專門子代理
- **skill-auditor**: 審查技能是否符合最佳實踐
- **slash-command-auditor**: 審查指令是否具有正確結構
- **subagent-auditor**: 審查代理配置的有效性

## 安裝

### 選項 1：外掛安裝（推薦）

```bash
# 新增市集
claude plugin marketplace add glittercowboy/taches-cc-resources

# 安裝外掛
claude plugin install taches-cc-resources
```

開啟新的 Claude Code 工作階段即可使用指令和技能。

### 選項 2：手動安裝

```bash
# 複製儲存庫
git clone https://github.com/glittercowboy/taches-cc-resources.git
cd taches-cc-resources

# 安裝指令
cp -r commands/* ~/.claude/commands/

# 安裝技能
cp -r skills/* ~/.claude/skills/
```

指令會全域安裝到 `~/.claude/commands/`。技能安裝到 `~/.claude/skills/`。專案特定資料（提示、待辦事項）存放在每個專案的工作目錄中。

## 指令

### 元提示

將分析與執行分離。用自然語言描述你想要的，Claude 生成嚴謹的提示，然後在全新的子代理上下文中執行。

- [`/create-prompt`](./commands/create-prompt.md) - 生成具有 XML 結構的最佳化提示
- [`/run-prompt`](./commands/run-prompt.md) - 在子代理上下文中執行已儲存的提示

### 待辦管理

在對話中途捕捉想法，不打斷當前工作。稍後以完整上下文恢復。

- [`/add-to-todos`](./commands/add-to-todos.md) - 捕捉帶有完整上下文的任務
- [`/check-todos`](./commands/check-todos.md) - 恢復已捕捉任務的工作

### 上下文交接

建立結構化的交接文件，以便在全新上下文中繼續工作。使用 `@whats-next.md` 參考以無縫恢復。

- [`/whats-next`](./commands/whats-next.md) - 為全新上下文建立交接文件

### 建立擴充功能

呼叫下方技能的包裝指令。

- [`/create-agent-skill`](./commands/create-agent-skill.md) - 建立新技能
- [`/create-meta-prompt`](./commands/create-meta-prompt.md) - 建立分階段工作流程提示
- [`/create-slash-command`](./commands/create-slash-command.md) - 建立新的斜線指令
- [`/create-subagent`](./commands/create-subagent.md) - 建立新的子代理
- [`/create-hook`](./commands/create-hook.md) - 建立新的鉤子

### 審計擴充功能

呼叫審計子代理。

- [`/audit-skill`](./commands/audit-skill.md) - 審計技能的最佳實踐
- [`/audit-slash-command`](./commands/audit-slash-command.md) - 審計指令的最佳實踐
- [`/audit-subagent`](./commands/audit-subagent.md) - 審計子代理的最佳實踐

### 自我改進

- [`/heal-skill`](./commands/heal-skill.md) - 根據執行問題修復技能

### 思維模型

將心智框架應用於決策與問題。

- [`/consider:pareto`](./commands/consider/pareto.md) - 應用 80/20 法則專注於重要事項
- [`/consider:first-principles`](./commands/consider/first-principles.md) - 分解到基本原理並重建
- [`/consider:inversion`](./commands/consider/inversion.md) - 反向解決（什麼會保證失敗？）
- [`/consider:second-order`](./commands/consider/second-order.md) - 思考結果的結果
- [`/consider:5-whys`](./commands/consider/5-whys.md) - 鑽探到根本原因
- [`/consider:occams-razor`](./commands/consider/occams-razor.md) - 找出最簡單的解釋
- [`/consider:one-thing`](./commands/consider/one-thing.md) - 識別最高槓桿的行動
- [`/consider:swot`](./commands/consider/swot.md) - 繪製優勢、劣勢、機會、威脅
- [`/consider:eisenhower-matrix`](./commands/consider/eisenhower-matrix.md) - 按緊急/重要排列優先順序
- [`/consider:10-10-10`](./commands/consider/10-10-10.md) - 跨時間維度評估
- [`/consider:opportunity-cost`](./commands/consider/opportunity-cost.md) - 分析你放棄了什麼
- [`/consider:via-negativa`](./commands/consider/via-negativa.md) - 透過移除來改進

### 深度分析

系統化除錯與有條理的調查。

- [`/debug`](./commands/debug.md) - 應用專家除錯方法論來調查問題

## 代理

審計指令使用的專門子代理。

- [`skill-auditor`](./agents/skill-auditor.md) - 技能最佳實踐合規的專家審計員
- [`slash-command-auditor`](./agents/slash-command-auditor.md) - 斜線指令專家審計員
- [`subagent-auditor`](./agents/subagent-auditor.md) - 子代理配置專家審計員

## 技能

### [建立代理技能](./skills/create-agent-skills/)

透過描述你想要的功能來建立技能。詢問澄清問題，必要時研究 API，並生成正確結構的技能檔案。當事情運作不完美時，`/heal-skill` 會分析哪裡出錯，並根據實際有效的內容更新技能。

指令：`/create-agent-skill`, `/heal-skill`, `/audit-skill`

### [建立元提示](./skills/create-meta-prompts/)

元提示系統的技能化演進。建立具有結構化輸出（research.md、plan.md）的提示，後續提示可以解析這些輸出。新增自動依賴偵測以串連 研究 → 規劃 → 實作 工作流程。

指令：`/create-meta-prompt`

### [建立斜線指令](./skills/create-slash-commands/)

建立被呼叫時會展開為完整提示的指令。描述你想要的指令，獲得具有參數、工具限制和動態上下文載入的正確 YAML 配置。

指令：`/create-slash-command`, `/audit-slash-command`

### [建立子代理](./skills/create-subagents/)

建立在隔離上下文中運行的專門 Claude 實例。描述代理的用途，獲得具有正確工具存取權限和協調模式的最佳化系統提示。

指令：`/create-subagent`, `/audit-subagent`

### [建立鉤子](./skills/create-hooks/)

建立在工具呼叫、工作階段事件或提示提交時觸發的事件驅動自動化。描述你想要自動化的內容，獲得可運作的鉤子配置。

指令：`/create-hook`

### [專家級除錯](./skills/debug-like-expert/)

針對複雜問題的深度分析除錯模式。啟動具有證據收集、假設測試和嚴格驗證的有條理調查協定。當標準故障排除失敗或問題需要系統化根本原因分析時使用。

指令：`/debug`

---

更多資源即將推出。

---

**社群移植版：** [OpenCode](https://github.com/stephenschoettler/taches-oc-prompts)

—TÂCHES
