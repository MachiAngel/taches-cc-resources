# Hook 類型和事件

所有 Claude Code hook 事件的完整參考。

## PreToolUse

**觸發時機**：任何工具執行前

**可阻止**：是

**輸入 schema**：
```json
{
  "session_id": "abc123",
  "transcript_path": "~/.claude/projects/.../session.jsonl",
  "cwd": "/current/working/directory",
  "permission_mode": "default",
  "hook_event_name": "PreToolUse",
  "tool_name": "Bash",
  "tool_input": {
    "command": "npm install",
    "description": "Install dependencies"
  }
}
```

**輸出 schema**（用於控制執行）：
```json
{
  "decision": "approve" | "block",
  "reason": "Explanation",
  "permissionDecision": "allow" | "deny" | "ask",
  "permissionDecisionReason": "Why",
  "updatedInput": {
    "command": "npm install --save-exact"
  }
}
```

**用例**：
- 執行前驗證指令
- 阻止危險操作
- 修改工具輸入
- 記錄指令嘗試
- 詢問使用者確認

**範例**：阻止強制推送到 main
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Check if this git command is safe: $ARGUMENTS\n\nBlock if: force push to main/master\n\nReturn: {\"decision\": \"approve\" or \"block\", \"reason\": \"explanation\"}"
          }
        ]
      }
    ]
  }
}
```

---

## PostToolUse

**觸發時機**：工具完成執行後

**可阻止**：否（工具已執行）

**輸入 schema**：
```json
{
  "session_id": "abc123",
  "transcript_path": "~/.claude/projects/.../session.jsonl",
  "cwd": "/current/working/directory",
  "permission_mode": "default",
  "hook_event_name": "PostToolUse",
  "tool_name": "Write",
  "tool_input": {
    "file_path": "/path/to/file.js",
    "content": "..."
  },
  "tool_output": "File created successfully"
}
```

**輸出 schema**：
```json
{
  "systemMessage": "Optional message to display",
  "suppressOutput": false
}
```

**用例**：
- Write/Edit 後自動格式化程式碼
- 程式碼變更後執行測試
- 更新文件
- 觸發 CI 建置
- 發送通知

**範例**：編輯後自動格式化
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

---

## UserPromptSubmit

**觸發時機**：使用者向 Claude 提交提示時

**可阻止**：是

**輸入 schema**：
```json
{
  "session_id": "abc123",
  "transcript_path": "~/.claude/projects/.../session.jsonl",
  "cwd": "/current/working/directory",
  "permission_mode": "default",
  "hook_event_name": "UserPromptSubmit",
  "prompt": "Write a function to calculate factorial"
}
```

**輸出 schema**：
```json
{
  "decision": "approve" | "block",
  "reason": "Explanation",
  "systemMessage": "Message to user"
}
```

**用例**：
- 驗證提示格式
- 阻止不當請求
- 預處理使用者輸入
- 為提示新增上下文
- 強制執行提示範本

**範例**：要求提示中包含 issue 編號
```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Check if prompt mentions an issue number (e.g., #123 or PROJ-456): $ARGUMENTS\n\nIf no issue number: {\"decision\": \"block\", \"reason\": \"Please include issue number\"}\nOtherwise: {\"decision\": \"approve\", \"reason\": \"ok\"}"
          }
        ]
      }
    ]
  }
}
```

---

## Stop

**觸發時機**：Claude 嘗試停止工作時

**可阻止**：是

**輸入 schema**：
```json
{
  "session_id": "abc123",
  "transcript_path": "~/.claude/projects/.../session.jsonl",
  "cwd": "/current/working/directory",
  "permission_mode": "default",
  "hook_event_name": "Stop",
  "stop_hook_active": false
}
```

**輸出 schema**：
```json
{
  "decision": "block" | undefined,
  "reason": "Why Claude should continue",
  "continue": true,
  "systemMessage": "Additional instructions"
}
```

**用例**：
- 驗證所有任務已完成
- 檢查需要修復的錯誤
- 確保測試在停止前通過
- 驗證交付物
- 自訂完成條件

**範例**：停止前驗證測試通過
```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "npm test && echo '{\"decision\": \"approve\"}' || echo '{\"decision\": \"block\", \"reason\": \"Tests failing\"}'"
          }
        ]
      }
    ]
  }
}
```

**重要**：檢查 `stop_hook_active` 以避免無限迴圈。如果為 true，不要再次阻止。

---

## SubagentStop

**觸發時機**：子代理嘗試停止時

**可阻止**：是

**輸入 schema**：
```json
{
  "session_id": "abc123",
  "transcript_path": "~/.claude/projects/.../session.jsonl",
  "cwd": "/current/working/directory",
  "permission_mode": "default",
  "hook_event_name": "SubagentStop",
  "stop_hook_active": false
}
```

**輸出 schema**：與 Stop 相同

**用例**：
- 驗證子代理已完成其任務
- 檢查子代理輸出中的錯誤
- 驗證子代理交付物
- 確保接受結果前的品質

**範例**：檢查 code-reviewer 是否提供了回饋
```json
{
  "hooks": {
    "SubagentStop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Review the subagent transcript: $ARGUMENTS\n\nDid the code-reviewer provide:\n1. Specific issues found\n2. Severity ratings\n3. Remediation steps\n\nIf missing: {\"decision\": \"block\", \"reason\": \"Incomplete review\"}\nOtherwise: {\"decision\": \"approve\", \"reason\": \"Complete\"}"
          }
        ]
      }
    ]
  }
}
```

---

## SessionStart

**觸發時機**：Claude 會話開始時

**可阻止**：否

**輸入 schema**：
```json
{
  "session_id": "abc123",
  "transcript_path": "~/.claude/projects/.../session.jsonl",
  "cwd": "/current/working/directory",
  "permission_mode": "default",
  "hook_event_name": "SessionStart",
  "source": "startup"
}
```

**輸出 schema**：
```json
{
  "hookSpecificOutput": {
    "hookEventName": "SessionStart",
    "additionalContext": "Context to inject into session"
  }
}
```

**用例**：
- 載入專案上下文
- 注入 sprint 資訊
- 設定環境變數
- 初始化狀態
- 顯示歡迎訊息

**範例**：載入當前 sprint 上下文
```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "cat $CLAUDE_PROJECT_DIR/.sprint-context.txt | jq -Rs '{\"hookSpecificOutput\": {\"hookEventName\": \"SessionStart\", \"additionalContext\": .}}'"
          }
        ]
      }
    ]
  }
}
```

---

## SessionEnd

**觸發時機**：Claude 會話結束時

**可阻止**：否（無法阻止會話結束）

**輸入 schema**：
```json
{
  "session_id": "abc123",
  "transcript_path": "~/.claude/projects/.../session.jsonl",
  "cwd": "/current/working/directory",
  "permission_mode": "default",
  "hook_event_name": "SessionEnd",
  "reason": "exit" | "error" | "timeout"
}
```

**輸出 schema**：無（hook 輸出被忽略）

**用例**：
- 儲存會話狀態
- 清理暫存檔案
- 更新日誌
- 發送分析資料
- 封存對話紀錄

**範例**：封存會話對話紀錄
```json
{
  "hooks": {
    "SessionEnd": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "cp $transcript_path $CLAUDE_PROJECT_DIR/.claude/archives/$(date +%Y%m%d-%H%M%S).jsonl"
          }
        ]
      }
    ]
  }
}
```

---

## PreCompact

**觸發時機**：上下文視窗壓縮前

**可阻止**：是

**輸入 schema**：
```json
{
  "session_id": "abc123",
  "transcript_path": "~/.claude/projects/.../session.jsonl",
  "cwd": "/current/working/directory",
  "permission_mode": "default",
  "hook_event_name": "PreCompact",
  "trigger": "manual" | "auto",
  "custom_instructions": "User's compaction instructions"
}
```

**輸出 schema**：
```json
{
  "decision": "approve" | "block",
  "reason": "Explanation"
}
```

**用例**：
- 壓縮前驗證狀態
- 儲存重要上下文
- 自訂壓縮邏輯
- 在關鍵時刻阻止壓縮

---

## Notification

**觸發時機**：Claude 需要使用者輸入時（等待回應）

**可阻止**：否

**輸入 schema**：
```json
{
  "session_id": "abc123",
  "transcript_path": "~/.claude/projects/.../session.jsonl",
  "cwd": "/current/working/directory",
  "permission_mode": "default",
  "hook_event_name": "Notification"
}
```

**輸出 schema**：無

**用例**：
- 桌面通知
- 音效提醒
- 狀態列更新
- 外部通知（Slack 等）

**範例**：macOS 通知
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
