# 工具限制參考

斜線指令中限制工具存取的官方文件。

## 為什麼要限制工具

工具限制提供：
- **安全性**: 防止意外的破壞性操作
- **專注**: 限制專門指令的範圍
- **安全**: 確保指令只執行預期的操作

## allowed-tools 欄位

**位置**: YAML frontmatter

**格式**: 工具名稱或模式的陣列

**預設**: 如省略，所有工具皆可用

## 基本模式

### 陣列格式

```yaml
---
description: 我的指令
allowed-tools: [Read, Edit, Write]
---
```

### 單一工具

```yaml
---
description: 思考指令
allowed-tools: SequentialThinking
---
```

## Bash 指令限制

**來源**: Claude Code 官方文件

使用萬用字元限制 bash 指令為特定模式。

### 僅 Git 指令

```yaml
---
description: 建立 git commit
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git commit:*)
---
```

**允許**:
- `git add <anything>`
- `git status <anything>`
- `git commit <anything>`

**防止**:
- `rm -rf`
- `curl <url>`
- 任何非 git bash 指令

### NPM 腳本限制

```yaml
---
description: 執行測試和 lint
allowed-tools: Bash(npm test:*), Bash(npm run lint:*)
---
```

**允許**:
- `npm test`
- `npm test -- --watch`
- `npm run lint`
- `npm run lint:fix`

**防止**:
- `npm install malicious-package`
- `npm run deploy`
- 其他 npm 指令

### 多個 Bash 模式

```yaml
---
description: 開發工作流程
allowed-tools: Bash(git status:*), Bash(npm test:*), Bash(npm run build:*)
---
```

結合多個 bash 指令模式。

## 常見工具限制模式

### 模式 1：Git 工作流程

**使用案例**: 建立提交、檢查狀態等的指令。

```yaml
---
description: 建立 git commit
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git diff:*), Bash(git commit:*)
---

當前狀態: ! `git status`
變更: ! `git diff HEAD`

為這些變更建立提交。
```

**安全效益**: 無法意外執行 `rm -rf` 或 `curl malicious-site.com` 等破壞性指令

### 模式 2：唯讀分析

**使用案例**: 分析程式碼而不修改的指令

```yaml
---
description: 分析程式碼庫的模式
allowed-tools: [Read, Grep, Glob]
---

在程式碼庫中搜尋: $ARGUMENTS
```

**安全效益**: 無法寫入檔案或執行程式碼

### 模式 3：僅思考指令

**使用案例**: 無檔案操作的深度分析或規劃

```yaml
---
description: 從第一原理分析問題
allowed-tools: SequentialThinking
---

從第一原理分析當前問題。
```

**專注效益**: Claude 純粹專注於推理，無檔案操作

### 模式 4：受控檔案操作

**使用案例**: 應只讀取/編輯特定類型的指令

```yaml
---
description: 更新文件
allowed-tools: [Read, Edit(*.md)]
---

更新 @ $ARGUMENTS 中的文件
```

**注意**: 檔案模式限制可能不是所有版本都支援。

## 官方文件的真實範例

### 範例 1：Git 提交指令

**來源**: Claude Code 官方文件

```markdown
---
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git commit:*)
description: 建立 git commit
---

## 上下文

- 當前 git 狀態: ! `git status`
- 當前 git diff（已暫存和未暫存的變更）: ! `git diff HEAD`
- 當前分支: ! `git branch --show-current`
- 最近提交: ! `git log --oneline -10`

## 你的任務

根據上述變更，建立單一 git commit。
```

**允許的 bash 指令**:
- `git add .`
- `git add file.js`
- `git status`
- `git status --short`
- `git commit -m "message"`
- `git commit --amend`

**封鎖的指令**:
- `rm file.js`
- `curl https://malicious.com`
- `npm install`
- 任何非 git 指令

### 範例 2：程式碼審查（無限制）

```markdown
---
description: 審查此程式碼的安全漏洞
---

審查此程式碼的安全漏洞:
```

**無 allowed-tools 欄位** = 所有工具皆可用

Claude 可以：
- 讀取檔案
- 寫入檔案
- 執行 bash 指令
- 使用任何工具

**適用於**: 指令需要完全彈性時

## 何時限制工具

### ✅ 限制於：

1. **安全敏感操作**
   ```yaml
   # 僅 Git 操作
   allowed-tools: Bash(git add:*), Bash(git status:*)
   ```

2. **專注任務**
   ```yaml
   # 僅深度思考
   allowed-tools: SequentialThinking
   ```

3. **唯讀分析**
   ```yaml
   # 無修改
   allowed-tools: [Read, Grep, Glob]
   ```

4. **特定 bash 指令**
   ```yaml
   # 僅 npm 腳本
   allowed-tools: Bash(npm run test:*), Bash(npm run build:*)
   ```

### ❌ 不限制於：

1. **指令需要彈性時**
   - 複雜工作流程
   - 探索性任務
   - 多步驟操作

2. **工具需求不可預測時**
   - 一般問題解決
   - 除錯未知問題

3. **已在安全環境中**
   - 沙盒執行
   - 非生產系統

## 最佳實踐

### 1. 對指令族使用萬用字元

```yaml
# 好 - 允許所有 git 指令
allowed-tools: Bash(git *)

# 更好 - 特定 git 操作
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git commit:*)

# 最佳 - 最小必要權限
allowed-tools: Bash(git status:*), Bash(git diff:*)
```

### 2. 適當結合工具類型

```yaml
# 分析加選用 git 上下文
allowed-tools: [Read, Grep, Bash(git status:*)]
```

### 3. 測試限制

建立指令並驗證：
- 允許的操作可運作
- 封鎖的操作被阻止
- 錯誤訊息清晰

### 4. 文件說明原因

```yaml
---
description: 建立 git commit（為安全起見限制為僅 git 指令）
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git commit:*)
---
```

## 工具類型

### 檔案操作
- `Read` - 讀取檔案
- `Write` - 寫入新檔案
- `Edit` - 修改現有檔案
- `Grep` - 搜尋檔案內容
- `Glob` - 按模式尋找檔案

### 執行
- `Bash(pattern:*)` - 執行符合模式的 bash 指令
- `SequentialThinking` - 推理工具

### 其他
- `Task` - 呼叫子代理
- `WebSearch` - 搜尋網路
- `WebFetch` - 取得網頁

## 安全模式

### 模式：防止資料外洩

```yaml
---
description: 本地分析程式碼
allowed-tools: [Read, Grep, Glob, SequentialThinking]
# 無 Bash、WebFetch - 無法向外發送資料
---
```

### 模式：防止破壞性操作

```yaml
---
description: 審查變更
allowed-tools: [Read, Bash(git diff:*), Bash(git log:*)]
# 無 Write、Edit、git reset、git push --force
---
```

### 模式：受控部署

```yaml
---
description: 部署到 staging
allowed-tools: Bash(npm run deploy:staging), Bash(git push origin:staging)
# 無法意外部署到生產環境
---
```

## 限制

1. **萬用字元模式**可能因版本而異
2. **檔案特定限制**（如 `Edit(*.md)`）可能不被支援
3. **無法黑名單** - 只能白名單
4. **工具類型全有或全無** - 無法部分限制

## 測試工具限制

### 驗證限制有效

1. 建立帶限制的指令
2. 嘗試使用受限工具
3. 確認操作被封鎖
4. 檢查錯誤訊息

測試範例：
```markdown
---
description: 測試限制
allowed-tools: [Read]
---

嘗試寫入檔案 - 這應該會失敗。
```

預期：寫入操作被封鎖並顯示錯誤訊息。
