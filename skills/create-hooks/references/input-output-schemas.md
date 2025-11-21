# 輸入/輸出 Schemas

所有 hook 類型的完整 JSON schemas。

## 通用輸入欄位

所有 hooks 都會接收這些欄位：

```typescript
{
  session_id: string           // 唯一會話識別碼
  transcript_path: string      // 會話對話紀錄路徑（.jsonl 檔案）
  cwd: string                  // 當前工作目錄
  permission_mode: string      // "default" | "plan" | "acceptEdits" | "bypassPermissions"
  hook_event_name: string      // Hook 事件名稱
}
```

---

## PreToolUse

**輸入**：
```json
{
  "session_id": "abc123",
  "transcript_path": "~/.claude/projects/.../session.jsonl",
  "cwd": "/Users/username/project",
  "permission_mode": "default",
  "hook_event_name": "PreToolUse",
  "tool_name": "Bash",
  "tool_input": {
    "command": "npm install",
    "description": "Install dependencies"
  }
}
```

**輸出**（可選，用於控制）：
```json
{
  "decision": "approve" | "block",
  "reason": "Explanation for the decision",
  "permissionDecision": "allow" | "deny" | "ask",
  "permissionDecisionReason": "Why this permission decision",
  "updatedInput": {
    "command": "npm install --save-exact"
  },
  "systemMessage": "Message displayed to user",
  "suppressOutput": false,
  "continue": true
}
```

**欄位**：
- `decision`：是否允許工具呼叫
- `reason`：說明（阻止時必填）
- `permissionDecision`：覆寫權限系統
- `updatedInput`：修改後的工具輸入（部分更新）
- `systemMessage`：顯示給使用者的訊息
- `suppressOutput`：隱藏 hook 輸出
- `continue`：如果為 false，停止執行

---

## PostToolUse

**輸入**：
```json
{
  "session_id": "abc123",
  "transcript_path": "~/.claude/projects/.../session.jsonl",
  "cwd": "/Users/username/project",
  "permission_mode": "default",
  "hook_event_name": "PostToolUse",
  "tool_name": "Write",
  "tool_input": {
    "file_path": "/path/to/file.js",
    "content": "const x = 1;"
  },
  "tool_output": "File created successfully at: /path/to/file.js"
}
```

**輸出**（可選）：
```json
{
  "systemMessage": "Code formatted successfully",
  "suppressOutput": false
}
```

**欄位**：
- `systemMessage`：要顯示的額外訊息
- `suppressOutput`：隱藏工具輸出

---

## UserPromptSubmit

**輸入**：
```json
{
  "session_id": "abc123",
  "transcript_path": "~/.claude/projects/.../session.jsonl",
  "cwd": "/Users/username/project",
  "permission_mode": "default",
  "hook_event_name": "UserPromptSubmit",
  "prompt": "Write a function to calculate factorial"
}
```

**輸出**：
```json
{
  "decision": "approve" | "block",
  "reason": "Prompt is clear and actionable",
  "systemMessage": "Optional message to user"
}
```

**欄位**：
- `decision`：是否允許提示
- `reason`：說明（阻止時必填）
- `systemMessage`：顯示給使用者的訊息

---

## Stop

**輸入**：
```json
{
  "session_id": "abc123",
  "transcript_path": "~/.claude/projects/.../session.jsonl",
  "cwd": "/Users/username/project",
  "permission_mode": "default",
  "hook_event_name": "Stop",
  "stop_hook_active": false
}
```

**輸出**：
```json
{
  "decision": "block" | undefined,
  "reason": "Tests are still failing - please fix before stopping",
  "continue": true,
  "stopReason": "Cannot stop yet",
  "systemMessage": "Additional context"
}
```

**欄位**：
- `decision`：`"block"` 阻止停止，`undefined` 允許
- `reason`：Claude 應該繼續的原因（阻止時必填）
- `continue`：如果為 true 且阻止，Claude 繼續工作
- `stopReason`：停止被阻止時顯示的訊息
- `systemMessage`：給 Claude 的額外上下文
- `stop_hook_active`：如果為 true，不要再次阻止（防止無限迴圈）

**重要**：務必檢查 `stop_hook_active` 以避免無限迴圈：

```javascript
if (input.stop_hook_active) {
  return { decision: undefined }; // 不要再次阻止
}
```

---

## SubagentStop

**輸入**：與 Stop 相同

**輸出**：與 Stop 相同

**用法**：與 Stop 相同，但用於子代理完成

---

## SessionStart

**輸入**：
```json
{
  "session_id": "abc123",
  "transcript_path": "~/.claude/projects/.../session.jsonl",
  "cwd": "/Users/username/project",
  "permission_mode": "default",
  "hook_event_name": "SessionStart",
  "source": "startup" | "continue" | "checkpoint"
}
```

**輸出**：
```json
{
  "hookSpecificOutput": {
    "hookEventName": "SessionStart",
    "additionalContext": "Current sprint: Sprint 23\nFocus: User authentication\nDeadline: Friday"
  }
}
```

**欄位**：
- `additionalContext`：注入到會話上下文的文字
- 多個 SessionStart hooks 的上下文會被串接

---

## SessionEnd

**輸入**：
```json
{
  "session_id": "abc123",
  "transcript_path": "~/.claude/projects/.../session.jsonl",
  "cwd": "/Users/username/project",
  "permission_mode": "default",
  "hook_event_name": "SessionEnd",
  "reason": "exit" | "error" | "timeout" | "compact"
}
```

**輸出**：無（被忽略）

**用法**：僅限清理任務。無法阻止會話結束。

---

## PreCompact

**輸入**：
```json
{
  "session_id": "abc123",
  "transcript_path": "~/.claude/projects/.../session.jsonl",
  "cwd": "/Users/username/project",
  "permission_mode": "default",
  "hook_event_name": "PreCompact",
  "trigger": "manual" | "auto",
  "custom_instructions": "Preserve all git commit messages"
}
```

**輸出**：
```json
{
  "decision": "approve" | "block",
  "reason": "Safe to compact" | "Wait until task completes"
}
```

**欄位**：
- `trigger`：壓縮是如何啟動的
- `custom_instructions`：使用者的壓縮偏好（如果是手動）
- `decision`：是否繼續壓縮
- `reason`：說明

---

## Notification

**輸入**：
```json
{
  "session_id": "abc123",
  "transcript_path": "~/.claude/projects/.../session.jsonl",
  "cwd": "/Users/username/project",
  "permission_mode": "default",
  "hook_event_name": "Notification"
}
```

**輸出**：無（hook 只執行通知動作）

**用法**：觸發外部通知（桌面、音效、狀態列）

---

## 通用輸出欄位

這些欄位可由任何 hook 回傳：

```json
{
  "continue": true | false,
  "stopReason": "Reason shown when stopping",
  "suppressOutput": true | false,
  "systemMessage": "Additional context or message"
}
```

**欄位**：
- `continue`：如果為 false，立即停止 Claude 的執行
- `stopReason`：執行停止時顯示的訊息
- `suppressOutput`：如果為 true，隱藏 hook 的 stdout/stderr
- `systemMessage`：新增到 Claude 下一則訊息的上下文

---

## LLM Prompt Hook 回應

使用 `type: "prompt"` 時，LLM 必須回傳 JSON：

```json
{
  "decision": "approve" | "block",
  "reason": "Detailed explanation",
  "systemMessage": "Optional message",
  "continue": true | false,
  "stopReason": "Optional stop message"
}
```

**範例提示**：
```
Evaluate this command: $ARGUMENTS

Check if it's safe to execute.

Return JSON:
{
  "decision": "approve" or "block",
  "reason": "your explanation"
}
```

`$ARGUMENTS` 佔位符會被替換為 hook 的輸入 JSON。

---

## 工具特定輸入欄位

不同工具提供不同的 `tool_input` 欄位：

### Bash
```json
{
  "tool_input": {
    "command": "npm install",
    "description": "Install dependencies",
    "timeout": 120000,
    "run_in_background": false
  }
}
```

### Write
```json
{
  "tool_input": {
    "file_path": "/path/to/file.js",
    "content": "const x = 1;"
  }
}
```

### Edit
```json
{
  "tool_input": {
    "file_path": "/path/to/file.js",
    "old_string": "const x = 1;",
    "new_string": "const x = 2;",
    "replace_all": false
  }
}
```

### Read
```json
{
  "tool_input": {
    "file_path": "/path/to/file.js",
    "offset": 0,
    "limit": 100
  }
}
```

### Grep
```json
{
  "tool_input": {
    "pattern": "function.*",
    "path": "/path/to/search",
    "output_mode": "content"
  }
}
```

### MCP 工具
```json
{
  "tool_input": {
    // MCP 工具特定參數
  }
}
```

在 hooks 中存取這些：
```bash
command=$(echo "$input" | jq -r '.tool_input.command')
file_path=$(echo "$input" | jq -r '.tool_input.file_path')
```

---

## 修改工具輸入

PreToolUse hooks 可以在執行前修改 `tool_input`：

**原始輸入**：
```json
{
  "tool_input": {
    "command": "npm install lodash"
  }
}
```

**Hook 輸出**：
```json
{
  "decision": "approve",
  "reason": "Adding --save-exact flag",
  "updatedInput": {
    "command": "npm install --save-exact lodash"
  }
}
```

**結果**：工具以修改後的輸入執行。

**部分更新**：只指定你想變更的欄位：
```json
{
  "updatedInput": {
    "timeout": 300000  // 只更新 timeout，保留其他欄位
  }
}
```

---

## 錯誤處理

**Command hooks**：回傳非零結束碼表示錯誤
```bash
if [ error ]; then
  echo '{"decision": "block", "reason": "Error occurred"}' >&2
  exit 1
fi
```

**Prompt hooks**：LLM 應該回傳有效的 JSON。如果格式錯誤，hook 會優雅地失敗。

**逾時**：設定 `timeout`（毫秒）以防止卡住：
```json
{
  "type": "command",
  "command": "/path/to/slow-script.sh",
  "timeout": 30000
}
```

預設：60000ms（60 秒）
