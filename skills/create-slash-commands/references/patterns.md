# 指令模式參考

經過驗證的 Claude Code 官方文件模式。

## Git 工作流程模式

### 模式：帶完整上下文的提交

**來源**: Claude Code 官方文件

```markdown
---
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git commit:*)
description: 建立 git commit
---

<objective>
按照儲存庫慣例為當前變更建立 git commit。
</objective>

<context>
- 當前 git 狀態: ! `git status`
- 當前 git diff（已暫存和未暫存的變更）: ! `git diff HEAD`
- 當前分支: ! `git branch --show-current`
- 最近提交: ! `git log --oneline -10`
</context>

<process>
1. 審查已暫存和未暫存的變更
2. 使用 git add 暫存相關檔案
3. 按照最近提交風格撰寫提交訊息
4. 建立提交
</process>

<success_criteria>
- 所有相關變更已暫存
- 提交訊息遵循儲存庫慣例
- 提交建立成功
</success_criteria>
```

**主要特點**：
- 工具限制防止執行任意 bash 指令
- 動態上下文透過反引號前的驚嘆號前綴載入
- 在提示詞執行前注入 Git 狀態

### 模式：簡單 Git 提交

```markdown
---
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git commit:*)
description: 建立 git commit
---

<objective>
為當前變更建立提交。
</objective>

<context>
當前變更: ! `git status`
</context>

<process>
1. 審查變更
2. 暫存檔案
3. 建立提交
</process>

<success_criteria>
- 變更提交成功
</success_criteria>
```

## 程式碼分析模式

### 模式：效能優化

**來源**: Claude Code 官方文件

**檔案**: `.claude/commands/optimize.md`
```markdown
---
description: 分析此程式碼的效能並建議三個具體優化方案
---

<objective>
分析程式碼效能並建議三個具體優化方案。

這透過針對性改進幫助提升應用程式效能。
</objective>

<process>
1. 審查當前對話上下文中的程式碼
2. 識別瓶頸和低效率之處
3. 建議三個具體優化方案及其理由
4. 估計每個優化的效能影響
</process>

<success_criteria>
- 效能問題已清楚識別
- 已建議三個具體優化方案
- 已提供實作指導
- 已估計效能影響
</success_criteria>
```

**使用方式**: `/optimize`

Claude 分析當前對話上下文中的程式碼。

### 模式：安全審查

**檔案**: `.claude/commands/security-review.md`
```markdown
---
description: 審查此程式碼的安全漏洞
---

<objective>
審查程式碼的安全漏洞並建議修復方案。
</objective>

<process>
1. 掃描程式碼的常見漏洞（XSS、SQL 注入、CSRF 等）
2. 識別特定問題及行號
3. 評估每個漏洞的嚴重程度
4. 為每個問題建議補救措施
</process>

<success_criteria>
- 已檢查所有主要漏洞類型
- 已識別特定問題及位置
- 已指定嚴重程度等級
- 已提供可行的修復方案
</success_criteria>
```

**使用方式**: `/security-review`

### 模式：檔案特定分析

```markdown
---
description: 優化特定檔案
argument-hint: [file-path]
---

<objective>
分析 @ $ARGUMENTS 的效能並建議三個具體優化方案。

這透過針對性檔案改進幫助提升應用程式效能。
</objective>

<process>
1. 審查 @ $ARGUMENTS 中的程式碼效能問題
2. 識別瓶頸和低效率之處
3. 建議三個具體優化方案及其理由
4. 估計每個優化的效能影響
</process>

<success_criteria>
- 檔案已徹底分析
- 效能問題已識別
- 已建議三個具體優化方案
- 已提供實作指導
</success_criteria>
```

**使用方式**: `/optimize src/utils/helpers.js`

參照指定的檔案。

## Issue 追蹤模式

### 模式：帶工作流程修復 Issue

**來源**: Claude Code 官方文件

```markdown
---
description: 按照工作流程找到並修復 issue
argument-hint: [issue-number]
---

<objective>
按照專案工作流程找到並修復 issue #$ARGUMENTS。

這確保錯誤能系統性地修復，並進行適當測試和文件記錄。
</objective>

<process>
1. 了解 ticket #$ARGUMENTS 中描述的問題
2. 在程式碼庫中定位相關程式碼
3. 實作解決根本原因的方案
4. 新增適當測試
5. 準備簡潔的 PR 描述
</process>

<success_criteria>
- 問題已完全理解和解決
- 方案解決根本原因
- 測試已新增且通過
- PR 描述清楚說明修復
</success_criteria>
```

**使用方式**: `/fix-issue 123`

### 模式：帶上下文的 PR 審查

```markdown
---
description: 以優先級和指派審查 PR
argument-hint: <pr-number> <priority> <assignee>
---

<objective>
審查 PR #$1，優先級 $2，指派給 $3。

這確保 PR 能系統性地審查，並進行適當的優先級排序和指派。
</objective>

<process>
1. 取得 PR #$1 詳情
2. 審查程式碼變更
3. 根據優先級 $2 評估
4. 提供回饋
5. 指派給 $3
</process>

<success_criteria>
- PR 已徹底審查
- 審查深度考慮了優先級
- 已提供建設性回饋
- 已指派給正確的人
</success_criteria>
```

**使用方式**: `/review-pr 456 high alice`

使用位置參數處理結構化輸入。

## 檔案操作模式

### 模式：檔案參照

**來源**: Claude Code 官方文件

```markdown
---
description: 審查實作
---

<objective>
審查 @ src/utils/helpers.js 中的實作。

這確保程式碼品質並識別潛在改進。
</objective>

<process>
1. 讀取 @ src/utils/helpers.js
2. 分析程式碼結構和模式
3. 檢查最佳實踐
4. 識別潛在改進
5. 建議具體變更
</process>

<success_criteria>
- 檔案已徹底審查
- 程式碼品質已評估
- 具體改進已識別
- 已提供可行建議
</success_criteria>
```

使用 `@` 前綴參照特定檔案。

### 模式：動態檔案參照

```markdown
---
description: 審查特定檔案
argument-hint: [file-path]
---

<objective>
審查 @ $ARGUMENTS 中的實作。

這允許根據使用者指定靈活地審查檔案。
</objective>

<process>
1. 讀取 @ $ARGUMENTS
2. 分析程式碼結構和模式
3. 檢查最佳實踐
4. 識別潛在改進
5. 建議具體變更
</process>

<success_criteria>
- 檔案已徹底審查
- 程式碼品質已評估
- 具體改進已識別
- 已提供可行建議
</success_criteria>
```

**使用方式**: `/review src/app.js`

檔案路徑來自參數。

### 模式：多檔案分析

```markdown
---
description: 比較兩個檔案
argument-hint: <file1> <file2>
---

<objective>
比較 @ $1 與 @ $2 並突出主要差異。

這幫助了解變更並識別檔案之間的重要差異。
</objective>

<process>
1. 讀取 @ $1 和 @ $2
2. 識別結構差異
3. 比較功能和邏輯
4. 突出主要變更
5. 評估差異的影響
</process>

<success_criteria>
- 兩個檔案都已分析
- 主要差異已識別
- 變更影響已評估
- 已提供清晰比較
</success_criteria>
```

**使用方式**: `/compare src/old.js src/new.js`

## 僅思考模式

### 模式：深度分析

```markdown
---
description: 從第一原理分析問題
allowed-tools: SequentialThinking
---

<objective>
從第一原理分析當前問題。

這透過剝離假設並從基本事實重建，幫助發現最佳解決方案。
</objective>

<process>
1. 識別核心問題
2. 剝離所有假設
3. 識別基本事實和限制
4. 從第一原理重建解決方案
5. 與當前方法比較
</process>

<success_criteria>
- 問題已從頭分析
- 假設已識別和質疑
- 解決方案已從基礎重建
- 已發現新見解
</success_criteria>
```

工具限制確保 Claude 只使用 SequentialThinking。

### 模式：策略規劃

```markdown
---
description: 規劃實作策略
allowed-tools: SequentialThinking
argument-hint: [task description]
---

<objective>
為以下任務建立詳細實作策略：$ARGUMENTS

這確保複雜任務能透過適當規劃系統性地處理。
</objective>

<process>
1. 將任務分解為階段
2. 識別階段之間的依賴關係
3. 估計每個階段的複雜度
4. 建議最佳方法
5. 識別潛在風險
</process>

<success_criteria>
- 任務已分解為清晰階段
- 依賴關係已映射
- 複雜度已估計
- 最佳方法已識別
- 風險和緩解措施已概述
</success_criteria>
```

## Bash 執行模式

### 模式：動態環境載入

```markdown
---
description: 檢查專案狀態
---

<objective>
提供全面的專案健康摘要。

這幫助了解 git、依賴和測試的當前專案狀態。
</objective>

<context>
- Git: ! `git status --short`
- Node: ! `npm list --depth=0 2>/dev/null | head -20`
- Tests: ! `npm test -- --listTests 2>/dev/null | wc -l`
</context>

<process>
1. 分析 git 狀態的未提交變更
2. 審查 npm 依賴問題
3. 檢查測試覆蓋率
4. 識別潛在問題
5. 提供可行建議
</process>

<success_criteria>
- 所有指標已檢查
- 當前狀態已清楚描述
- 問題已識別
- 已提供建議
</success_criteria>
```

多個 bash 指令載入環境狀態。

### 模式：條件執行

```markdown
---
description: 測試通過後部署
allowed-tools: Bash(npm test:*), Bash(npm run deploy:*)
---

<objective>
僅在所有測試通過後部署到生產環境。

這透過自動化測試關卡確保部署安全。
</objective>

<context>
測試結果: ! `npm test`
</context>

<process>
1. 審查測試結果
2. 如所有測試通過，進行部署
3. 如任何測試失敗，報告失敗並中止
4. 監控部署過程
5. 確認部署成功
</process>

<success_criteria>
- 所有測試驗證通過
- 僅在測試成功時執行部署
- 部署確認成功
- 或部署中止並有清晰的失敗原因
</success_criteria>
```

## 多步驟工作流程模式

### 模式：結構化工作流程

```markdown
---
description: 完成功能開發工作流程
argument-hint: [feature description]
---

<objective>
為以下功能完成完整開發工作流程：$ARGUMENTS

這確保功能能系統性地開發，並進行適當規劃、實作、測試和文件記錄。
</objective>

<process>
1. **規劃**
   - 審查需求
   - 設計方法
   - 識別要修改的檔案

2. **實作**
   - 撰寫程式碼
   - 新增測試
   - 更新文件

3. **審查**
   - 執行測試: ! `npm test`
   - 檢查 lint: ! `npm run lint`
   - 驗證變更: ! `git diff`

4. **完成**
   - 建立提交
   - 撰寫 PR 描述
</process>

<testing>
- 執行測試: ! `npm test`
- 檢查 lint: ! `npm run lint`
</testing>

<verification>
完成前：
- 所有測試通過
- 無 lint 錯誤
- 文件已更新
- 變更已用 git diff 驗證
</verification>

<success_criteria>
- 功能已完全實作
- 測試已新增且通過
- 程式碼通過 linting
- 文件已更新
- 提交已建立
- PR 描述已撰寫
</success_criteria>
```

## 指令鏈接模式

### 模式：分析 → 行動

```markdown
---
description: 分析並修復效能問題
argument-hint: [file-path]
---

<objective>
分析並修復 @ $ARGUMENTS 中的效能問題。

這提供從分析到驗證的端到端效能改進。
</objective>

<process>
1. 分析 @ $ARGUMENTS 的效能問題
2. 識別影響最大的前 3 個優化
3. 實作優化
4. 用基準測試驗證改進
</process>

<verification>
完成前：
- 基準測試顯示效能改進
- 無功能回歸
- 程式碼品質維持
</verification>

<success_criteria>
- 效能問題已識別和修復
- 可衡量的效能改進
- 基準測試確認增益
- 未引入回歸
</success_criteria>
```

單一指令中的順序步驟。

## 工具限制模式

### 模式：僅 Git 指令

```markdown
---
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git diff:*), Bash(git commit:*)
description: Git 工作流程指令
---

<objective>
使用工具限制安全地執行 git 操作。

這在允許必要 git 操作的同時防止執行任意 bash 指令。
</objective>

<context>
當前 git 狀態: ! `git status`
</context>

<process>
1. 審查 git 狀態
2. 執行 git 操作
3. 驗證變更
</process>

<success_criteria>
- Git 操作成功完成
- 未執行任意指令
- 儲存庫狀態如預期
</success_criteria>
```

防止執行非 git bash 指令。

### 模式：唯讀分析

```markdown
---
allowed-tools: [Read, Grep, Glob]
description: 分析程式碼庫
argument-hint: [search pattern]
---

<objective>
在程式碼庫中搜尋模式：$ARGUMENTS

這在無修改或執行權限的情況下提供安全的程式碼庫分析。
</objective>

<process>
1. 使用 Grep 在程式碼庫中搜尋模式
2. 分析發現
3. 識別相關檔案和程式碼區段
4. 提供結果摘要
</process>

<success_criteria>
- 模式搜尋完成
- 所有匹配已識別
- 已提供相關上下文
- 未修改檔案
</success_criteria>
```

無寫入或執行權限。

### 模式：特定 Bash 指令

```markdown
---
allowed-tools: Bash(npm test:*), Bash(npm run lint:*)
description: 執行專案檢查
---

<objective>
執行專案品質檢查（測試和 linting）。

這在限制特定 npm 腳本的同時確保程式碼品質。
</objective>

<testing>
Tests: ! `npm test`
Lint: ! `npm run lint`
</testing>

<process>
1. 執行測試並擷取結果
2. 執行 linting 並擷取結果
3. 分析兩個輸出
4. 報告通過/失敗狀態
5. 如有失敗提供具體詳情
</process>

<success_criteria>
- 所有測試通過
- 無 lint 錯誤
- 結果報告清晰
- 或具體失敗已識別並有詳情
</success_criteria>
```

僅允許特定 npm 腳本。

## 最佳實踐

### 1. 使用工具限制確保安全

```yaml
# Git 指令
allowed-tools: Bash(git add:*), Bash(git status:*)

# 僅分析
allowed-tools: [Read, Grep, Glob]

# 僅思考
allowed-tools: SequentialThinking
```

### 2. 需要時載入動態上下文

```markdown
當前狀態: ! `git status`
最近活動: ! `git log --oneline -5`
```

### 3. 明確參照檔案

```markdown
審查 @ package.json 的依賴
檢查 @ src/config/* 的設定
```

### 4. 結構化複雜指令

```markdown
## 步驟 1：分析
[分析提示]

## 步驟 2：實作
[實作提示]

## 步驟 3：驗證
[驗證提示]
```

### 5. 使用參數增加彈性

```markdown
# 簡單
修復 issue #$ARGUMENTS

# 位置
審查 PR #$1，優先級 $2

# 檔案參照
分析 @ $ARGUMENTS
```

## 要避免的反模式

### ❌ 無描述

```yaml
---
# 缺少 description 欄位
---
```

### ❌ 過於寬泛的工具存取

```yaml
# 無限制的 Git 指令
---
description: 建立提交
---
```

更好：
```yaml
---
description: 建立提交
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git commit:*)
---
```

### ❌ 模糊指示

```markdown
為 $ARGUMENTS 做那件事
```

更好：
```markdown
透過以下步驟修復 issue #$ARGUMENTS：
1. 了解問題
2. 定位相關程式碼
3. 實作解決方案
4. 新增測試
```

### ❌ 依賴狀態的任務缺少上下文

```markdown
建立 git commit
```

更好：
```markdown
當前變更: ! `git status`
Diff: ! `git diff`

為這些變更建立 git commit
```
