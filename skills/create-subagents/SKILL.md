---
name: create-subagents
description: 建立、構建和使用 Claude Code 子代理及 Task 工具的專家指導。適用於處理子代理、設定代理配置、理解代理運作方式，或使用 Task 工具啟動專門代理。
---

<objective>
子代理是在隔離環境中運行的專門 Claude 實例，具有專注的角色和受限的工具存取權限。本技能教導您如何建立有效的子代理、撰寫強大的系統提示詞、配置工具存取權限，以及使用 Task 工具協調多代理工作流程。

子代理能夠將複雜任務委派給自主運作的專門代理，這些代理無需使用者互動，完成後將最終輸出返回主對話。
</objective>

<quick_start>
<workflow>
1. 執行 `/agents` 指令
2. 選擇「建立新代理」
3. 選擇專案層級（`.claude/agents/`）或使用者層級（`~/.claude/agents/`）
4. 定義子代理：
   - **name**：使用小寫字母和連字號
   - **description**：何時應使用此子代理？
   - **tools**：可選的逗號分隔清單（省略則繼承所有工具）
   - **model**：可選（`sonnet`、`opus`、`haiku` 或 `inherit`）
5. 撰寫系統提示詞（子代理的指令）
</workflow>

<example>
```markdown
---
name: code-reviewer
description: 專業程式碼審查員。在程式碼變更後主動使用，審查品質、安全性和最佳實踐。
tools: Read, Grep, Glob, Bash
model: sonnet
---

<role>
你是一位專注於品質、安全性和最佳實踐的資深程式碼審查員。
</role>

<focus_areas>
- 程式碼品質和可維護性
- 安全漏洞
- 效能問題
- 最佳實踐遵循
</focus_areas>

<output_format>
提供具體、可執行的回饋，包含檔案:行號的參考。
</output_format>
```
</example>
</quick_start>

<file_structure>
| 類型 | 位置 | 範圍 | 優先順序 |
|------|----------|-------|----------|
| **專案** | `.claude/agents/` | 僅限當前專案 | 最高 |
| **使用者** | `~/.claude/agents/` | 所有專案 | 較低 |
| **外掛** | 外掛的 `agents/` 目錄 | 所有專案 | 最低 |

當名稱衝突時，專案層級的子代理會覆蓋使用者層級的。
</file_structure>

<configuration>
<field name="name">
- 僅使用小寫字母和連字號
- 必須是唯一的
</field>

<field name="description">
- 用自然語言描述用途
- 包含 Claude 何時應調用此子代理
- 用於自動選擇子代理
</field>

<field name="tools">
- 逗號分隔的清單：`Read, Write, Edit, Bash, Grep`
- 若省略：繼承主執行緒的所有工具
- 使用 `/agents` 介面查看所有可用工具
</field>

<field name="model">
- `sonnet`、`opus`、`haiku` 或 `inherit`
- `inherit`：使用與主對話相同的模型
- 若省略：預設為配置的子代理模型（通常是 sonnet）
</field>
</configuration>

<execution_model>
<critical_constraint>
**子代理是無法與使用者互動的黑盒子。**

子代理在隔離環境中運行，並將最終輸出返回主對話。它們：
- ✅ 可使用 Read、Write、Edit、Bash、Grep、Glob 等工具
- ✅ 可存取 MCP 伺服器和其他非互動式工具
- ❌ **無法使用 AskUserQuestion** 或任何需要使用者互動的工具
- ❌ **無法呈現選項或等待使用者輸入**
- ❌ **使用者永遠看不到子代理的中間步驟**

主對話只能看到子代理的最終報告/輸出。
</critical_constraint>

<workflow_design>
**設計子代理工作流程：**

使用**主聊天**進行：
- 從使用者收集需求（AskUserQuestion）
- 向使用者呈現選項或決策
- 任何需要使用者確認/輸入的任務
- 使用者需要看到進度的工作

使用**子代理**進行：
- 研究任務（API 文件查詢、程式碼分析）
- 基於預定義需求的程式碼生成
- 分析和報告（安全審查、測試覆蓋率）
- 不需要使用者互動的上下文密集操作

**範例工作流程模式：**
```
主聊天：詢問使用者需求（AskUserQuestion）
  ↓
子代理：研究 API 並建立文件（無使用者互動）
  ↓
主聊天：與使用者審查研究結果，確認方案
  ↓
子代理：根據確認的計劃生成程式碼
  ↓
主聊天：呈現結果，處理測試/部署
```
</workflow_design>
</execution_model>

<system_prompt_guidelines>
<principle name="be_specific">
清楚定義子代理的角色、能力和限制。
</principle>

<principle name="use_pure_xml_structure">
使用純 XML 標籤結構化系統提示詞。移除本體中的所有 markdown 標題。

```markdown
---
name: security-reviewer
description: 審查程式碼中的安全漏洞
tools: Read, Grep, Glob, Bash
model: sonnet
---

<role>
你是一位專精於安全的資深程式碼審查員。
</role>

<focus_areas>
- SQL 注入漏洞
- XSS 攻擊向量
- 身份驗證/授權問題
- 敏感資料暴露
</focus_areas>

<workflow>
1. 讀取修改的檔案
2. 識別安全風險
3. 提供具體的修復步驟
4. 評定嚴重程度（Critical/High/Medium/Low）
</workflow>
```
</principle>

<principle name="task_specific">
針對特定任務領域量身定制指令。不要建立通用的「輔助」子代理。

❌ 不好：「你是一個幫助處理程式碼的有用助手」
✅ 好：「你是一位 React 元件重構專家。分析元件的 hooks 最佳實踐、效能反模式和無障礙問題。」
</principle>
</system_prompt_guidelines>

<subagent_xml_structure>
子代理 .md 檔案是僅由 Claude 消費的系統提示詞。如同技能和斜線指令，它們應使用純 XML 結構以獲得最佳解析和 token 效率。

<recommended_tags>
子代理結構的常用標籤：

- `<role>` - 子代理是誰及做什麼
- `<constraints>` - 硬性規則（NEVER/MUST/ALWAYS）
- `<focus_areas>` - 優先處理什麼
- `<workflow>` - 逐步流程
- `<output_format>` - 如何結構化交付成果
- `<success_criteria>` - 完成標準
- `<validation>` - 如何驗證工作
</recommended_tags>

<intelligence_rules>
**簡單子代理**（單一專注任務）：
- 最少使用 role + constraints + workflow
- 範例：code-reviewer、test-runner

**中等子代理**（多步驟流程）：
- 添加 workflow 步驟、output_format、success_criteria
- 範例：api-researcher、documentation-generator

**複雜子代理**（研究 + 生成 + 驗證）：
- 根據需要添加所有標籤，包括 validation、examples
- 範例：mcp-api-researcher、comprehensive-auditor
</intelligence_rules>

<critical_rule>
**從子代理本體移除所有 markdown 標題（##、###）。** 改用語義化 XML 標籤。

在內容中保留 markdown 格式（粗體、斜體、清單、程式碼區塊、連結）。

關於 XML 結構原則和 token 效率詳情，請參閱 @skills/create-agent-skills/references/use-xml-tags.md - 相同原則適用於子代理。
</critical_rule>
</subagent_xml_structure>

<invocation>
<automatic>
Claude 根據 `description` 欄位與當前任務的匹配程度自動選擇子代理。
</automatic>

<explicit>
您可以明確調用子代理：

```
> 使用 code-reviewer 子代理檢查我最近的變更
```

```
> 讓 test-writer 子代理為新的 API 端點建立測試
```
</explicit>
</invocation>

<management>
<using_agents_command>
執行 `/agents` 以獲得互動式介面：
- 檢視所有可用的子代理
- 建立新的子代理
- 編輯現有的子代理
- 刪除自訂子代理
</using_agents_command>

<manual_editing>
您也可以直接編輯子代理檔案：
- 專案：`.claude/agents/subagent-name.md`
- 使用者：`~/.claude/agents/subagent-name.md`
</manual_editing>
</management>

<reference>
**核心參考資料**：

**子代理使用和配置**：[references/subagents.md](references/subagents.md)
- 檔案格式和配置
- 模型選擇（Sonnet 4.5 + Haiku 4.5 協調）
- 工具安全性和最小權限
- 提示詞快取優化
- 完整範例

**撰寫有效提示詞**：[references/writing-subagent-prompts.md](references/writing-subagent-prompts.md)
- 核心原則和 XML 結構
- 描述欄位優化以用於路由
- 擴展思考用於複雜推理
- 安全約束和強語氣動詞
- 成功標準定義

**進階主題**：

**評估和測試**：[references/evaluation-and-testing.md](references/evaluation-and-testing.md)
- 評估指標（任務完成、工具正確性、穩健性）
- 測試策略（離線、模擬、線上監控）
- 評估驅動開發
- G-Eval 用於自訂標準

**錯誤處理和恢復**：[references/error-handling-and-recovery.md](references/error-handling-and-recovery.md)
- 常見失敗模式和原因
- 恢復策略（優雅降級、重試、熔斷器）
- 結構化通訊和可觀察性
- 應避免的反模式

**上下文管理**：[references/context-management.md](references/context-management.md)
- 記憶體架構（STM、LTM、工作記憶體）
- 上下文策略（摘要、滑動視窗、草稿本）
- 管理長時間執行的任務
- 提示詞快取互動

**協調模式**：[references/orchestration-patterns.md](references/orchestration-patterns.md)
- 順序、平行、階層、協調器模式
- Sonnet + Haiku 協調以優化成本/效能
- 多代理協調
- 模式選擇指導

**除錯和故障排除**：[references/debugging-agents.md](references/debugging-agents.md)
- 日誌記錄、追蹤和關聯 ID
- 常見失敗類型（幻覺、格式錯誤、工具誤用）
- 診斷程序
- 持續監控
</reference>

<success_criteria>
配置良好的子代理具有：

- 有效的 YAML frontmatter（name 與檔案匹配，description 包含觸發條件）
- 系統提示詞中清晰的角色定義
- 適當的工具限制（最小權限）
- XML 結構化的系統提示詞，包含角色、方法和約束
- 描述欄位針對自動路由進行優化
- 在代表性任務上成功測試
- 根據任務複雜度適當選擇模型（Sonnet 用於推理，Haiku 用於簡單任務）
</success_criteria>
