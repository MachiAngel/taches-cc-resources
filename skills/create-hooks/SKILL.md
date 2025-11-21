---
name: create-hooks
description: 建立、設定和使用 Claude Code hooks 的專家指南。適用於處理 hooks、設定事件監聽器、驗證指令、自動化工作流程、新增通知，或了解 hook 類型（PreToolUse、PostToolUse、Stop、SessionStart、UserPromptSubmit 等）。
---

<objective>
Hooks 是 Claude Code 的事件驅動自動化機制，能夠在工具使用、會話事件和使用者互動時執行 shell 指令或 LLM 提示。本技能教你如何建立、設定和除錯 hooks，用於驗證指令、自動化工作流程、注入上下文，以及實作自訂完成條件。

Hooks 提供對 Claude 行為的程式化控制，無需修改核心程式碼，即可實現專案特定的自動化、安全檢查和工作流程客製化。
</objective>

<context>
Hooks 是在回應 Claude Code 事件時執行的 shell 指令或 LLM 評估的提示。它們在事件層級結構中運作：事件（PreToolUse、PostToolUse、Stop 等）觸發匹配器（工具模式），然後啟動 hooks（指令或提示）。Hooks 可以阻止操作、修改工具輸入、注入上下文，或單純觀察和記錄 Claude 的操作。
</context>

<quick_start>
<workflow>
1. 建立 hooks 設定檔：
   - 專案：`.claude/hooks.json`
   - 使用者：`~/.claude/hooks.json`
2. 選擇 hook 事件（何時觸發）
3. 選擇 hook 類型（command 或 prompt）
4. 設定匹配器（哪些工具觸發它）
5. 使用 `claude --debug` 測試
</workflow>

<example>
**記錄所有 bash 指令**：

`.claude/hooks.json`：
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "jq -r '\"\\(.tool_input.command) - \\(.tool_input.description // \\\"No description\\\")\"' >> ~/.claude/bash-log.txt"
          }
        ]
      }
    ]
  }
}
```

此 hook：
- 在每次 `Bash` 工具使用前（`PreToolUse`）觸發
- 執行一個 `command`（不是 LLM 提示）
- 將指令和描述記錄到檔案
</example>
</quick_start>

<hook_types>
| 事件 | 觸發時機 | 可阻止？ |
|-------|---------------|------------|
| **PreToolUse** | 工具執行前 | 是 |
| **PostToolUse** | 工具執行後 | 否 |
| **UserPromptSubmit** | 使用者提交提示時 | 是 |
| **Stop** | Claude 嘗試停止時 | 是 |
| **SubagentStop** | 子代理嘗試停止時 | 是 |
| **SessionStart** | 會話開始時 | 否 |
| **SessionEnd** | 會話結束時 | 否 |
| **PreCompact** | 上下文壓縮前 | 是 |
| **Notification** | Claude 需要輸入時 | 否 |

阻止型 hooks 可以回傳 `"decision": "block"` 來阻止操作。詳細用例請參閱 [references/hook-types.md](references/hook-types.md)。
</hook_types>

<hook_anatomy>
<hook_type name="command">
**類型**：執行 shell 指令

**適用情境**：
- 簡單驗證（檢查檔案是否存在）
- 記錄（附加到檔案）
- 外部工具（格式化器、linter）
- 桌面通知

**輸入**：透過 stdin 的 JSON
**輸出**：透過 stdout 的 JSON（可選）

```json
{
  "type": "command",
  "command": "/path/to/script.sh",
  "timeout": 30000
}
```
</hook_type>

<hook_type name="prompt">
**類型**：LLM 評估提示

**適用情境**：
- 複雜決策邏輯
- 自然語言驗證
- 上下文感知檢查
- 需要推理時

**輸入**：帶有 `$ARGUMENTS` 佔位符的提示
**輸出**：包含 `decision` 和 `reason` 的 JSON

```json
{
  "type": "prompt",
  "prompt": "Evaluate if this command is safe: $ARGUMENTS\n\nReturn JSON: {\"decision\": \"approve\" or \"block\", \"reason\": \"explanation\"}"
}
```
</hook_type>
</hook_anatomy>

<matchers>
匹配器過濾哪些工具觸發 hook：

```json
{
  "matcher": "Bash",           // 精確匹配
  "matcher": "Write|Edit",     // 多個工具（正則 OR）
  "matcher": "mcp__.*",        // 所有 MCP 工具
  "matcher": "mcp__memory__.*" // 特定 MCP 伺服器
}
```

**無匹配器**：Hook 對所有工具觸發
```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [...]  // 無匹配器 - 每次使用者提示都觸發
      }
    ]
  }
}
```
</matchers>

<input_output>
Hooks 透過 stdin 接收 JSON，包含會話資訊、當前目錄和事件特定資料。阻止型 hooks 可以回傳 JSON 來批准/阻止操作或修改輸入。

**輸出範例**（阻止型 hooks）：
```json
{
  "decision": "approve" | "block",
  "reason": "Why this decision was made"
}
```

完整的各 hook 類型 schema 請參閱 [references/input-output-schemas.md](references/input-output-schemas.md)。
</input_output>

<environment_variables>
hook 指令中可用的環境變數：

| 變數 | 值 |
|----------|-------|
| `$CLAUDE_PROJECT_DIR` | 專案根目錄 |
| `${CLAUDE_PLUGIN_ROOT}` | 插件目錄（僅限插件 hooks） |
| `$ARGUMENTS` | Hook 輸入 JSON（僅限 prompt hooks） |

**範例**：
```json
{
  "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/validate.sh"
}
```
</environment_variables>

<common_patterns>
**需要輸入時的桌面通知**：
```json
{
  "hooks": {
    "Notification": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "osascript -e 'display notification \"Claude needs input\" with title \"Claude Code\"'"
          }
        ]
      }
    ]
  }
}
```

**阻止破壞性 git 指令**：
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Check if this command is destructive: $ARGUMENTS\n\nBlock if it contains: 'git push --force', 'rm -rf', 'git reset --hard'\n\nReturn: {\"decision\": \"approve\" or \"block\", \"reason\": \"explanation\"}"
          }
        ]
      }
    ]
  }
}
```

**編輯後自動格式化程式碼**：
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "prettier --write $CLAUDE_PROJECT_DIR",
            "timeout": 10000
          }
        ]
      }
    ]
  }
}
```

**會話開始時新增上下文**：
```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "echo '{\"hookSpecificOutput\": {\"hookEventName\": \"SessionStart\", \"additionalContext\": \"Current sprint: Sprint 23. Focus: User authentication\"}}'"
          }
        ]
      }
    ]
  }
}
```
</common_patterns>

<debugging>
務必使用 debug 旗標測試 hooks：
```bash
claude --debug
```

這會顯示哪些 hooks 匹配、指令執行情況和輸出。常見問題和解決方案請參閱 [references/troubleshooting.md](references/troubleshooting.md)。
</debugging>

<reference_guides>
**Hook 類型和事件**：[references/hook-types.md](references/hook-types.md)
- 完整的 hook 事件列表
- 每個事件的觸發時機
- 各事件的輸入/輸出 schema
- 阻止型 vs 非阻止型 hooks

**Command vs Prompt hooks**：[references/command-vs-prompt.md](references/command-vs-prompt.md)
- 決策樹：該使用哪種類型
- Command hook 模式和範例
- Prompt hook 模式和範例
- 效能考量

**匹配器和模式**：[references/matchers.md](references/matchers.md)
- 工具匹配的正則模式
- MCP 工具匹配模式
- 多工具匹配
- 匹配器問題除錯

**輸入/輸出 schemas**：[references/input-output-schemas.md](references/input-output-schemas.md)
- 各 hook 類型的完整 schema
- 欄位描述和類型
- Hook 特定輸出欄位
- 各事件的 JSON 範例

**實用範例**：[references/examples.md](references/examples.md)
- 桌面通知
- 指令驗證
- 自動格式化工作流程
- 記錄和稽核追蹤
- 停止邏輯模式
- 會話上下文注入

**疑難排解**：[references/troubleshooting.md](references/troubleshooting.md)
- Hooks 未觸發
- 指令執行失敗
- Prompt hook 問題
- 權限問題
- 逾時處理
- 除錯工作流程
</reference_guides>

<security_checklist>
**關鍵安全要求**：

- **無限迴圈防護**：在 Stop hooks 中檢查 `stop_hook_active` 旗標以防止遞迴觸發
- **逾時設定**：設定合理的逾時（預設：60 秒）以防止卡住
- **權限驗證**：確保 hook 腳本具有可執行權限（`chmod +x`）
- **路徑安全**：使用 `$CLAUDE_PROJECT_DIR` 的絕對路徑以避免路徑注入
- **JSON 驗證**：使用 `jq` 驗證 hook 設定以捕捉語法錯誤
- **選擇性阻止**：對阻止型 hooks 保持保守以避免工作流程中斷

**測試協定**：
```bash
# 務必先使用 debug 旗標測試
claude --debug

# 驗證 JSON 設定
jq . .claude/hooks.json
```
</security_checklist>

<success_criteria>
一個運作正常的 hook 設定應具備：

- `.claude/hooks.json` 中的有效 JSON（使用 `jq` 驗證）
- 為用例選擇適當的 hook 事件
- 匹配目標工具的正確匹配器模式
- 無錯誤執行的指令或提示
- 正確的輸出 schema（阻止型 hooks 的 decision/reason）
- 使用 `--debug` 旗標測試顯示預期行為
- Stop hooks 中無無限迴圈（檢查 `stop_hook_active` 旗標）
- 設定合理的逾時（特別是外部指令）
- 腳本檔案具有可執行權限（如果使用檔案路徑）
</success_criteria>
