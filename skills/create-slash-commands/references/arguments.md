# 參數參考

斜線指令中使用參數的官方文件範例。

## $ARGUMENTS - 所有參數

**來源**: Claude Code 官方文件

擷取所有參數為單一連接字串。

### 基本範例

**指令檔案**: `.claude/commands/fix-issue.md`
```markdown
---
description: 按照程式碼標準修復 issue
---

按照我們的程式碼標準修復 issue #$ARGUMENTS
```

**使用方式**:
```
/fix-issue 123 high-priority
```

**Claude 接收**:
```
按照我們的程式碼標準修復 issue #123 high-priority
```

### 多步驟工作流程範例

**指令檔案**: `.claude/commands/fix-issue.md`
```markdown
---
description: 按照程式碼標準修復 issue
---

修復 issue #$ARGUMENTS。請遵循以下步驟：

1. 了解 ticket 中描述的問題
2. 在我們的程式碼庫中定位相關程式碼
3. 實作解決根本原因的方案
4. 新增適當測試
5. 準備簡潔的 PR 描述
```

**使用方式**:
```
/fix-issue 456
```

**Claude 接收完整提示詞**，其中 "456" 替換 $ARGUMENTS。

## 位置參數 - $1, $2, $3

**來源**: Claude Code 官方文件

個別存取特定參數。

### 範例

**指令檔案**: `.claude/commands/review-pr.md`
```markdown
---
description: 以優先級和指派人審查 PR
---

審查 PR #$1，優先級 $2，指派給 $3
```

**使用方式**:
```
/review-pr 456 high alice
```

**Claude 接收**:
```
審查 PR #456，優先級 high，指派給 alice
```

- `$1` 變成 `456`
- `$2` 變成 `high`
- `$3` 變成 `alice`

## 官方文件的參數模式

### 模式 1：帶參數的檔案參照

**指令**:
```markdown
---
description: 優化程式碼效能
---

分析此程式碼的效能並建議三個具體優化方案：

@ $ARGUMENTS
```

**使用方式**:
```
/optimize src/utils/helpers.js
```

參照參數中指定的檔案。

### 模式 2：Issue 追蹤

**指令**:
```markdown
---
description: 找到並修復 issue
---

找到並修復 issue #$ARGUMENTS。

請遵循以下步驟：
1. 了解 ticket 中描述的問題
2. 在我們的程式碼庫中定位相關程式碼
3. 實作解決根本原因的方案
4. 新增適當測試
5. 準備簡潔的 PR 描述
```

**使用方式**:
```
/fix-issue 789
```

### 模式 3：帶上下文的程式碼審查

**指令**:
```markdown
---
description: 帶上下文審查 PR
---

審查 PR #$1，優先級 $2，指派給 $3

來自 git 的上下文：
- 變更: ! `gh pr diff $1`
- 狀態: ! `gh pr view $1 --json state`
```

**使用方式**:
```
/review-pr 123 critical bob
```

結合位置參數與動態 bash 執行。

## 最佳實踐

### 對簡單指令使用 $ARGUMENTS

當你只需要傳遞一個值時：
```markdown
修復 issue #$ARGUMENTS
優化 @ $ARGUMENTS
總結 $ARGUMENTS
```

### 對結構化輸入使用位置參數

當不同參數有不同含義時：
```markdown
審查 PR #$1，優先級 $2，指派給 $3
部署 $1 到 $2 環境，標籤 $3
```

### 提供清晰描述

幫助使用者了解預期的參數：
```yaml
# 好
description: 按照程式碼標準修復 issue（使用方式：/fix-issue <issue-number>）

# 更好 - 如果使用 argument-hint 欄位
description: 按照程式碼標準修復 issue
argument-hint: <issue-number> [priority]
```

## 空參數

指令可以有或沒有參數都能運作：

**指令**:
```markdown
---
description: 分析程式碼問題
---

分析此程式碼的問題：$ARGUMENTS

如未提供特定檔案，分析當前上下文。
```

**使用方式 1**: `/analyze src/app.js`
**使用方式 2**: `/analyze`（分析當前對話上下文）

## 與其他功能結合

### 參數 + 動態上下文

```markdown
---
description: 審查 issue 的變更
---

Issue #$ARGUMENTS

最近變更：
- 狀態: ! `git status`
- Diff: ! `git diff`

審查與此 issue 相關的變更。
```

### 參數 + 檔案參照

```markdown
---
description: 比較檔案
---

比較 @ $1 與 @ $2 並突出主要差異。
```

**使用方式**: `/compare src/old.js src/new.js`

### 參數 + 工具限制

```markdown
---
description: 為 issue 提交變更
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git commit:*)
---

為 issue #$ARGUMENTS 建立提交

狀態: ! `git status`
變更: ! `git diff HEAD`
```

## 注意事項

- 參數預設以空白分隔
- 引用包含空格的參數：`/command "argument with spaces"`
- 參數原樣傳遞（無特殊解析）
- 空參數會被替換為空字串
