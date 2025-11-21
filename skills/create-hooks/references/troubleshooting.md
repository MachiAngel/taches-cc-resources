# 疑難排解

使用 hooks 時的常見問題和解決方案。

## Hook 未觸發

### 症狀
即使預期事件發生，hook 也從未執行。

### 診斷步驟

**1. 啟用 debug 模式**
```bash
claude --debug
```

尋找：
```
[DEBUG] Getting matching hook commands for PreToolUse with query: Bash
[DEBUG] Found 0 hooks
```

**2. 檢查 hook 檔案位置**

Hooks 必須在：
- 專案：`.claude/hooks.json`
- 使用者：`~/.claude/hooks.json`
- 插件：`{plugin}/hooks.json`

驗證：
```bash
cat .claude/hooks.json
# 或
cat ~/.claude/hooks.json
```

**3. 驗證 JSON 語法**

無效的 JSON 會被靜默忽略：
```bash
jq . .claude/hooks.json
```

如果錯誤：修復 JSON 語法。

**4. 檢查匹配器模式**

常見錯誤：

❌ 大小寫敏感
```json
{
  "matcher": "bash"  // 不會匹配 "Bash"
}
```

✅ 修正
```json
{
  "matcher": "Bash"
}
```

---

❌ 缺少正則跳脫
```json
{
  "matcher": "mcp__memory__*"  // 字面 *，不是萬用字元
}
```

✅ 修正
```json
{
  "matcher": "mcp__memory__.*"  // 正則萬用字元
}
```

**5. 單獨測試匹配器**

```bash
node -e "console.log(/Bash/.test('Bash'))"  # true
node -e "console.log(/bash/.test('Bash'))"  # false
```

### 解決方案

**缺少 hook 檔案**：建立 `.claude/hooks.json` 或 `~/.claude/hooks.json`

**無效的 JSON**：使用 `jq` 驗證和格式化：
```bash
jq . .claude/hooks.json > temp.json && mv temp.json .claude/hooks.json
```

**錯誤的匹配器**：使用 `--debug` 檢查工具名稱並更新匹配器

**未指定匹配器**：如果你想匹配所有工具，完全省略 matcher 欄位：
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "hooks": [...]  // 無匹配器 = 所有工具
      }
    ]
  }
}
```

---

## Command Hook 失敗

### 症狀
Hook 執行但出錯失敗。

### 診斷步驟

**1. 檢查 debug 輸出**
```
[DEBUG] Hook command completed with status 1: <error message>
```

Status 1 = 指令失敗。

**2. 直接測試指令**

複製指令並在終端機執行：
```bash
echo '{"session_id":"test","tool_name":"Bash"}' | /path/to/your/hook.sh
```

**3. 檢查權限**
```bash
ls -l /path/to/hook.sh
chmod +x /path/to/hook.sh  # 如果不可執行
```

**4. 驗證相依性**

指令是否需要工具？
```bash
which jq  # 檢查 jq 是否安裝
which osascript  # 僅限 macOS
```

### 常見問題

**缺少可執行權限**
```bash
chmod +x /path/to/hook.sh
```

**缺少相依性**

安裝所需工具：
```bash
# macOS
brew install jq

# Linux
apt-get install jq
```

**錯誤的路徑**

使用絕對路徑：
```json
{
  "command": "/Users/username/.claude/hooks/script.sh"
}
```

或使用環境變數：
```json
{
  "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/script.sh"
}
```

**逾時**

如果指令花費太長時間：
```json
{
  "command": "/path/to/slow-script.sh",
  "timeout": 120000  // 2 分鐘
}
```

---

## Prompt Hook 不工作

### 症狀
Prompt hook 阻止所有操作或未在預期時阻止。

### 診斷步驟

**1. 檢查 LLM 回應格式**

Debug 輸出顯示：
```
[DEBUG] Hook command completed with status 0: {"decision": "approve", "reason": "ok"}
```

驗證 JSON 是否有效。

**2. 檢查提示結構**

確保提示清晰：
```json
{
  "prompt": "Evaluate: $ARGUMENTS\n\nReturn JSON: {\"decision\": \"approve\" or \"block\", \"reason\": \"why\"}"
}
```

**3. 手動測試提示**

直接向 Claude 提交類似提示以查看回應格式。

### 常見問題

**模糊的指示**

❌ 模糊
```json
{
  "prompt": "Is this ok? $ARGUMENTS"
}
```

✅ 清晰
```json
{
  "prompt": "Check if this command is safe: $ARGUMENTS\n\nBlock if: contains 'rm -rf', 'mkfs', or force push to main\n\nReturn: {\"decision\": \"approve\" or \"block\", \"reason\": \"explanation\"}"
}
```

**缺少 $ARGUMENTS**

❌ 無佔位符
```json
{
  "prompt": "Validate this command"
}
```

✅ 有佔位符
```json
{
  "prompt": "Validate this command: $ARGUMENTS"
}
```

**無效的 JSON 回應**

LLM 必須回傳有效的 JSON。如果回傳純文字，hook 會失敗。

新增明確的格式化指示：
```
IMPORTANT: Return ONLY valid JSON, no other text:
{
  "decision": "approve" or "block",
  "reason": "your explanation"
}
```

---

## Hook 阻止所有操作

### 症狀
Hook 阻止所有操作，即使是安全的。

### 診斷步驟

**1. 檢查 hook 邏輯**

檢視腳本/提示邏輯。條件是否太寬泛？

**2. 使用已知安全的輸入測試**

```bash
echo '{"tool_name":"Read","tool_input":{"file_path":"test.txt"}}' | /path/to/hook.sh
```

預期：`{"decision": "approve"}`

**3. 檢查腳本中的錯誤**

新增錯誤輸出：
```bash
#!/bin/bash
set -e  # 錯誤時退出
input=$(cat)
# ... 腳本其餘部分
```

### 解決方案

**邏輯錯誤**

檢視條件：
```bash
# 之前（阻止所有）
if [[ "$command" != "safe_command" ]]; then
  block
fi

# 之後（阻止危險指令）
if [[ "$command" == *"dangerous"* ]]; then
  block
fi
```

**預設為批准**

如果邏輯複雜，不確定時預設為批准：
```bash
# 預設
decision="approve"
reason="ok"

# 只在危險時變更
if [[ "$command" == *"rm -rf"* ]]; then
  decision="block"
  reason="Dangerous command"
fi

echo "{\"decision\": \"$decision\", \"reason\": \"$reason\"}"
```

---

## Stop Hook 中的無限迴圈

### 症狀
Stop hook 重複執行，Claude 永遠不會停止。

### 原因
Hook 在未檢查 `stop_hook_active` 旗標的情況下阻止停止。

### 解決方案

**務必檢查旗標**：
```bash
#!/bin/bash
input=$(cat)
stop_hook_active=$(echo "$input" | jq -r '.stop_hook_active')

# 如果 hook 已經活躍，不要再次阻止
if [[ "$stop_hook_active" == "true" ]]; then
  echo '{"decision": undefined}'
  exit 0
fi

# 你的邏輯
if [ tests_passing ]; then
  echo '{"decision": "approve", "reason": "Tests pass"}'
else
  echo '{"decision": "block", "reason": "Tests failing"}'
fi
```

或在 prompt hooks 中：
```json
{
  "prompt": "Evaluate stopping: $ARGUMENTS\n\nIMPORTANT: If stop_hook_active is true, return {\"decision\": undefined}\n\nOtherwise check if tasks complete..."
}
```

---

## Hook 輸出不可見

### 症狀
Hook 執行但輸出未顯示給使用者。

### 原因
`suppressOutput: true` 或輸出到 stderr。

### 解決方案

**不要抑制輸出**：
```json
{
  "decision": "approve",
  "reason": "ok",
  "suppressOutput": false
}
```

**使用 systemMessage**：
```json
{
  "decision": "approve",
  "reason": "ok",
  "systemMessage": "This message will be shown to user"
}
```

**輸出到 stdout，不是 stderr**：
```bash
echo "This is shown" >&1
echo "This is hidden" >&2
```

---

## 權限錯誤

### 症狀
Hook 腳本無法讀取檔案或執行指令。

### 解決方案

**讓腳本可執行**：
```bash
chmod +x /path/to/hook.sh
```

**檢查檔案所有權**：
```bash
ls -l /path/to/hook.sh
chown $USER /path/to/hook.sh
```

**使用絕對路徑**：
```bash
# 不要
command="./script.sh"

# 使用
command="$CLAUDE_PROJECT_DIR/.claude/hooks/script.sh"
```

---

## Hook 逾時

### 症狀
```
[DEBUG] Hook command timed out after 60000ms
```

### 解決方案

**增加逾時**：
```json
{
  "type": "command",
  "command": "/path/to/slow-script.sh",
  "timeout": 300000  // 5 分鐘
}
```

**優化腳本**：
- 減少不必要的操作
- 盡可能快取結果
- 在背景執行昂貴的操作

**在背景執行**：
```bash
#!/bin/bash
# 在背景啟動長時間操作
/path/to/long-operation.sh &

# 立即回傳
echo '{"decision": "approve", "reason": "ok"}'
```

---

## 匹配器衝突

### 症狀
多個 hooks 在只預期一個時觸發。

### 原因
工具名稱匹配多個匹配器。

### 診斷
```
[DEBUG] Matched 3 hooks for query "Bash"
```

### 解決方案

**更具體**：
```json
// 不要
{"matcher": ".*"}  // 匹配所有

// 使用
{"matcher": "Bash"}  // 精確匹配
```

**檢查重疊的模式**：
```json
{
  "hooks": {
    "PreToolUse": [
      {"matcher": "Bash", ...},        // 匹配 Bash
      {"matcher": "Bash.*", ...},      // 也匹配 Bash！
      {"matcher": ".*", ...}           // 也匹配所有！
    ]
  }
}
```

移除重疊或使它們互斥。

---

## 環境變數不工作

### 症狀
`$CLAUDE_PROJECT_DIR` 或其他變數是空的。

### 解決方案

**檢查變數拼寫**：
- `$CLAUDE_PROJECT_DIR`（正確）
- `$CLAUDE_PROJECT_ROOT`（錯誤）

**使用雙引號**：
```json
{
  "command": "$CLAUDE_PROJECT_DIR/hooks/script.sh"
}
```

**在 shell 腳本中，從輸入使用**：
```bash
#!/bin/bash
input=$(cat)
cwd=$(echo "$input" | jq -r '.cwd')
cd "$cwd" || exit 1
```

---

## 除錯工作流程

**步驟 1**：啟用 debug 模式
```bash
claude --debug
```

**步驟 2**：尋找 hook 執行日誌
```
[DEBUG] Executing hooks for PreToolUse:Bash
[DEBUG] Found 1 hook matchers
[DEBUG] Executing hook command: /path/to/script.sh
[DEBUG] Hook command completed with status 0
```

**步驟 3**：單獨測試 hook
```bash
echo '{"test":"data"}' | /path/to/hook.sh
```

**步驟 4**：使用 `set -x` 檢查腳本
```bash
#!/bin/bash
set -x  # 執行前列印每個指令
# ... 你的腳本
```

**步驟 5**：新增記錄
```bash
#!/bin/bash
echo "Hook started" >> /tmp/hook-debug.log
input=$(cat)
echo "Input: $input" >> /tmp/hook-debug.log
# ... 你的邏輯
echo "Decision: $decision" >> /tmp/hook-debug.log
```

**步驟 6**：驗證 JSON 輸出
```bash
echo '{"decision":"approve","reason":"test"}' | jq .
```

如果 `jq` 失敗，JSON 無效。
