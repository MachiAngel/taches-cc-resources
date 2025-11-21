# Command vs Prompt Hooks

選擇 command 型或 prompt 型 hooks 的決策指南。

## 決策樹

```
需要執行 hook？
│
├─ 簡單的是/否驗證？
│  └─ 使用 COMMAND（更快、更便宜）
│
├─ 需要自然語言理解？
│  └─ 使用 PROMPT（LLM 評估）
│
├─ 外部工具互動？
│  └─ 使用 COMMAND（格式化器、linter、git）
│
├─ 複雜決策邏輯？
│  └─ 使用 PROMPT（需要推理）
│
└─ 僅記錄/通知？
   └─ 使用 COMMAND（不需要決策）
```

---

## Command Hooks

### 特性

- **執行方式**：Shell 指令
- **輸入**：透過 stdin 的 JSON
- **輸出**：透過 stdout 的 JSON（可選）
- **速度**：快（無 LLM 呼叫）
- **成本**：免費（無 API 使用）
- **複雜度**：限於 shell 腳本邏輯

### 何時使用

✅ **使用 command hooks 的情境**：
- 檔案操作（讀取、寫入、檢查存在）
- 執行工具（prettier、eslint、git）
- 簡單模式匹配（grep、正則）
- 記錄到檔案
- 桌面通知
- 快速驗證（檔案大小、權限）

❌ **不要使用 command hooks 的情境**：
- 自然語言分析
- 複雜決策邏輯
- 上下文感知驗證
- 語意理解

### 範例

**1. 記錄 bash 指令**
```json
{
  "type": "command",
  "command": "jq -r '\"\\(.tool_input.command) - \\(.tool_input.description // \\\"No description\\\")\"' >> ~/.claude/bash-log.txt"
}
```

**2. 檔案不存在時阻止**
```bash
#!/bin/bash
# check-file-exists.sh

input=$(cat)
file=$(echo "$input" | jq -r '.tool_input.file_path')

if [ ! -f "$file" ]; then
  echo '{"decision": "block", "reason": "File does not exist"}'
  exit 0
fi

echo '{"decision": "approve", "reason": "File exists"}'
```

**3. 編輯後執行 prettier**
```json
{
  "type": "command",
  "command": "prettier --write \"$(echo {} | jq -r '.tool_input.file_path')\"",
  "timeout": 10000
}
```

**4. 桌面通知**
```json
{
  "type": "command",
  "command": "osascript -e 'display notification \"Claude needs input\" with title \"Claude Code\"'"
}
```

### 在 commands 中解析輸入

Command hooks 透過 stdin 接收 JSON。使用 `jq` 解析：

```bash
#!/bin/bash
input=$(cat)  # 讀取 stdin

# 提取欄位
tool_name=$(echo "$input" | jq -r '.tool_name')
command=$(echo "$input" | jq -r '.tool_input.command')
session_id=$(echo "$input" | jq -r '.session_id')

# 你的邏輯
if [[ "$command" == *"rm -rf"* ]]; then
  echo '{"decision": "block", "reason": "Dangerous command"}'
else
  echo '{"decision": "approve", "reason": "Safe"}'
fi
```

---

## Prompt Hooks

### 特性

- **執行方式**：LLM 評估提示
- **輸入**：帶有 `$ARGUMENTS` 佔位符的提示字串
- **輸出**：LLM 生成 JSON 回應
- **速度**：較慢（每次評估約 1-3 秒）
- **成本**：使用 API 額度
- **複雜度**：可推理、理解上下文、分析語意

### 何時使用

✅ **使用 prompt hooks 的情境**：
- 自然語言驗證
- 語意分析（意圖、安全性、適當性）
- 複雜決策樹
- 上下文感知檢查
- 程式碼品質推理
- 理解使用者意圖

❌ **不要使用 prompt hooks 的情境**：
- 簡單模式匹配（使用正則/grep）
- 檔案操作（使用 command hooks）
- 高頻事件（太慢/太貴）
- 非決策任務（記錄、通知）

### 範例

**1. 驗證 commit 訊息**
```json
{
  "type": "prompt",
  "prompt": "Evaluate this git commit message: $ARGUMENTS\n\nCheck if it:\n1. Starts with conventional commit type (feat|fix|docs|refactor|test|chore)\n2. Is descriptive and clear\n3. Under 72 characters\n\nReturn: {\"decision\": \"approve\" or \"block\", \"reason\": \"specific feedback\"}"
}
```

**2. 檢查 Stop 是否適當**
```json
{
  "type": "prompt",
  "prompt": "Review the conversation transcript: $ARGUMENTS\n\nDetermine if Claude should stop:\n1. All user tasks completed?\n2. Any errors that need fixing?\n3. Tests passing?\n4. Documentation updated?\n\nIf incomplete: {\"decision\": \"block\", \"reason\": \"what's missing\"}\nIf complete: {\"decision\": \"approve\", \"reason\": \"all done\"}"
}
```

**3. 驗證程式碼變更的安全性**
```json
{
  "type": "prompt",
  "prompt": "Analyze this code change for security issues: $ARGUMENTS\n\nCheck for:\n- SQL injection vulnerabilities\n- XSS attack vectors\n- Authentication bypasses\n- Sensitive data exposure\n\nIf issues found: {\"decision\": \"block\", \"reason\": \"specific vulnerabilities\"}\nIf safe: {\"decision\": \"approve\", \"reason\": \"no issues found\"}"
}
```

**4. 語意提示驗證**
```json
{
  "type": "prompt",
  "prompt": "Evaluate user prompt: $ARGUMENTS\n\nIs this:\n1. Related to coding/development?\n2. Appropriate and professional?\n3. Clear and actionable?\n\nIf inappropriate: {\"decision\": \"block\", \"reason\": \"why\"}\nIf good: {\"decision\": \"approve\", \"reason\": \"ok\"}"
}
```

### 撰寫有效的提示

**明確指定輸出格式**：
```
Return JSON: {"decision": "approve" or "block", "reason": "explanation"}
```

**提供清晰的條件**：
```
Block if:
1. Command contains 'rm -rf /'
2. Force push to main branch
3. Credentials in plain text

Otherwise approve.
```

**使用 $ARGUMENTS 佔位符**：
```
Analyze this input: $ARGUMENTS

Check for...
```

`$ARGUMENTS` 佔位符會被替換為實際的 hook 輸入 JSON。

---

## 效能比較

| 面向 | Command Hook | Prompt Hook |
|--------|--------------|-------------|
| **速度** | <100ms | 1-3 秒 |
| **成本** | 免費 | 每次呼叫約 $0.001-0.01 |
| **複雜度** | Shell 腳本 | 自然語言 |
| **上下文感知** | 有限 | 高 |
| **推理能力** | 無 | 有 |
| **最適合** | 操作、記錄 | 驗證、分析 |

---

## 結合兩者

你可以為同一事件使用多個 hooks：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "echo \"$input\" >> ~/bash-log.txt",
            "comment": "Log every command (fast)"
          },
          {
            "type": "prompt",
            "prompt": "Analyze this bash command for safety: $ARGUMENTS",
            "comment": "Validate with LLM (slower, smarter)"
          }
        ]
      }
    ]
  }
}
```

Hooks 按順序執行。如果任何 hook 阻止，執行就會停止。

---

## 建議

**高頻事件**（PreToolUse、PostToolUse）：
- 優先使用 command hooks
- 謹慎使用 prompt hooks
- 盡可能快取 LLM 決策

**低頻事件**（Stop、UserPromptSubmit）：
- 可以使用 prompt hooks
- 成本/延遲較不關鍵

**平衡**：
- Command hooks 用於簡單檢查
- Prompt hooks 用於複雜驗證
- 適當時結合使用
