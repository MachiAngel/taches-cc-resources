# 匹配器和模式匹配

使用 hook 匹配器匹配工具的完整指南。

## 什麼是匹配器？

匹配器是過濾哪些工具觸發 hook 的正則模式。它們允許你：
- 針對特定工具（例如僅 `Bash`）
- 匹配多個工具（例如 `Write|Edit`）
- 匹配工具類別（例如所有 MCP 工具）
- 匹配所有（省略匹配器）

---

## 語法

匹配器使用 JavaScript 正則語法：

```json
{
  "matcher": "pattern"
}
```

模式使用 `new RegExp(pattern).test(toolName)` 針對工具名稱進行測試。

---

## 常見模式

### 精確匹配
```json
{
  "matcher": "Bash"
}
```
匹配：`Bash`
不匹配：`bash`、`BashOutput`

### 多個工具（OR）
```json
{
  "matcher": "Write|Edit"
}
```
匹配：`Write`、`Edit`
不匹配：`Read`、`Bash`

### 以...開頭
```json
{
  "matcher": "^Bash"
}
```
匹配：`Bash`、`BashOutput`
不匹配：`Read`

### 以...結尾
```json
{
  "matcher": "Output$"
}
```
匹配：`BashOutput`
不匹配：`Bash`、`Read`

### 包含
```json
{
  "matcher": ".*write.*"
}
```
匹配：`Write`、`NotebookWrite`、`TodoWrite`
不匹配：`Read`、`Edit`

區分大小寫！`write` 不會匹配 `Write`。

### 任何工具（無匹配器）
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "hooks": [...]  // 無匹配器 = 匹配所有工具
      }
    ]
  }
}
```

---

## 工具類別

### 所有檔案操作
```json
{
  "matcher": "Read|Write|Edit|Glob|Grep"
}
```

### 所有 bash 工具
```json
{
  "matcher": "Bash.*"
}
```
匹配：`Bash`、`BashOutput`、`BashKill`

### 所有 MCP 工具
```json
{
  "matcher": "mcp__.*"
}
```
匹配：`mcp__memory__store`、`mcp__filesystem__read` 等

### 特定 MCP 伺服器
```json
{
  "matcher": "mcp__memory__.*"
}
```
匹配：`mcp__memory__store`、`mcp__memory__retrieve`
不匹配：`mcp__filesystem__read`

### 特定 MCP 工具
```json
{
  "matcher": "mcp__.*__write.*"
}
```
匹配：`mcp__filesystem__write`、`mcp__memory__write`
不匹配：`mcp__filesystem__read`

---

## MCP 工具命名

MCP 工具遵循模式：`mcp__{server}__{tool}`

範例：
- `mcp__memory__store`
- `mcp__filesystem__read`
- `mcp__github__create_issue`

**匹配伺服器的所有工具**：
```json
{
  "matcher": "mcp__github__.*"
}
```

**跨所有伺服器匹配特定工具**：
```json
{
  "matcher": "mcp__.*__read.*"
}
```

---

## 真實世界範例

### 記錄所有 bash 指令
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "jq -r '.tool_input.command' >> ~/bash-log.txt"
          }
        ]
      }
    ]
  }
}
```

### 任何檔案寫入後格式化程式碼
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit|NotebookEdit",
        "hooks": [
          {
            "type": "command",
            "command": "prettier --write $CLAUDE_PROJECT_DIR"
          }
        ]
      }
    ]
  }
}
```

### 驗證所有 MCP 記憶體寫入
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "mcp__memory__.*",
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Validate this memory operation: $ARGUMENTS\n\nCheck if data is appropriate to store.\n\nReturn: {\"decision\": \"approve\" or \"block\", \"reason\": \"why\"}"
          }
        ]
      }
    ]
  }
}
```

### 阻止破壞性 git 指令
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "/path/to/check-git-safety.sh"
          }
        ]
      }
    ]
  }
}
```

`check-git-safety.sh`：
```bash
#!/bin/bash
input=$(cat)
command=$(echo "$input" | jq -r '.tool_input.command')

if [[ "$command" == *"git push --force"* ]] || \
   [[ "$command" == *"rm -rf /"* ]] || \
   [[ "$command" == *"git reset --hard"* ]]; then
  echo '{"decision": "block", "reason": "Destructive command detected"}'
else
  echo '{"decision": "approve", "reason": "Safe"}'
fi
```

---

## 多個匹配器

你可以為同一事件設定多個匹配器區塊：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "/path/to/bash-validator.sh"
          }
        ]
      },
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "/path/to/file-validator.sh"
          }
        ]
      },
      {
        "matcher": "mcp__.*",
        "hooks": [
          {
            "type": "command",
            "command": "/path/to/mcp-logger.sh"
          }
        ]
      }
    ]
  }
}
```

每個匹配器獨立評估。一個工具可以匹配多個匹配器。

---

## 除錯匹配器

### 啟用 debug 模式
```bash
claude --debug
```

Debug 輸出顯示：
```
[DEBUG] Getting matching hook commands for PreToolUse with query: Bash
[DEBUG] Found 3 hook matchers in settings
[DEBUG] Matched 1 hooks for query "Bash"
```

### 測試你的匹配器

使用 JavaScript 正則測試模式：

```javascript
const toolName = "mcp__memory__store";
const pattern = "mcp__memory__.*";
const regex = new RegExp(pattern);
console.log(regex.test(toolName)); // true
```

或在 Node.js 中：
```bash
node -e "console.log(/mcp__memory__.*/.test('mcp__memory__store'))"
```

### 常見錯誤

❌ **大小寫敏感**
```json
{
  "matcher": "bash"  // 不會匹配 "Bash"
}
```

✅ **正確**
```json
{
  "matcher": "Bash"
}
```

---

❌ **缺少跳脫**
```json
{
  "matcher": "mcp__memory__*"  // * 是字面值，不是萬用字元
}
```

✅ **正確**
```json
{
  "matcher": "mcp__memory__.*"  // .* 是正則的「任意字元」
}
```

---

❌ **意外的部分匹配**
```json
{
  "matcher": "Write"  // 匹配 "Write"、"TodoWrite"、"NotebookWrite"
}
```

✅ **僅精確匹配**
```json
{
  "matcher": "^Write$"
}
```

---

## 進階模式

### 負向前瞻（排除工具）
```json
{
  "matcher": "^(?!Read).*"
}
```
匹配：除 `Read` 外的所有工具

### 匹配任何檔案操作（除了 Grep）
```json
{
  "matcher": "^(Read|Write|Edit|Glob)$"
}
```

### 不區分大小寫匹配
```json
{
  "matcher": "(?i)bash"
}
```
匹配：`Bash`、`bash`、`BASH`

（注意：Claude Code 工具慣例使用 PascalCase，所以這很少需要）

---

## 效能考量

**寬泛的匹配器**（例如 `.*`）在每次工具使用時都會執行：
- 簡單的 command hooks：影響可忽略
- Prompt hooks：可能顯著減慢

**建議**：盡可能具體地設定匹配器，以減少不必要的 hook 執行。

**範例**：不要匹配所有工具然後在 hook 內部檢查：
```json
{
  "matcher": ".*",  // 在每個工具上執行
  "hooks": [
    {
      "type": "command",
      "command": "if [[ $(jq -r '.tool_name') == 'Bash' ]]; then ...; fi"
    }
  ]
}
```

這樣做：
```json
{
  "matcher": "Bash",  // 只在 Bash 上執行
  "hooks": [
    {
      "type": "command",
      "command": "..."
    }
  ]
}
```

---

## 工具名稱參考

常見的 Claude Code 工具名稱：
- `Bash`
- `BashOutput`
- `KillShell`
- `Read`
- `Write`
- `Edit`
- `Glob`
- `Grep`
- `TodoWrite`
- `NotebookEdit`
- `WebFetch`
- `WebSearch`
- `Task`
- `Skill`
- `SlashCommand`
- `AskUserQuestion`
- `ExitPlanMode`

MCP 工具：`mcp__{server}__{tool}`（依安裝的伺服器而異）

執行 `claude --debug` 並觀察工具呼叫以發現可用的工具名稱。
