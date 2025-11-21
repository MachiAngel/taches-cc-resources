---
name: create-slash-commands
description: 建立 Claude Code 斜線指令的專家指導。適用於處理斜線指令、建立自訂指令、了解指令結構，或學習 YAML 設定。
---

<objective>
為 Claude Code 建立有效的斜線指令，讓使用者能以 `/command-name` 語法觸發可重複使用的提示詞。斜線指令會在當前對話中展開為提示詞，讓團隊能標準化工作流程和操作。本技能教你如何使用 XML 標籤、YAML frontmatter、動態內容載入和智慧參數處理來建構指令。
</objective>

<quick_start>

<workflow>
1. 建立 `.claude/commands/` 目錄（專案）或使用 `~/.claude/commands/`（個人）
2. 建立 `command-name.md` 檔案
3. 新增 YAML frontmatter（至少需要：`description`）
4. 撰寫指令提示詞
5. 使用 `/command-name [args]` 測試
</workflow>

<example>
**檔案**: `.claude/commands/optimize.md`

```markdown
---
description: 分析此程式碼的效能問題並建議優化方案
---

分析此程式碼的效能並建議三個具體的優化方案：
```

**使用方式**: `/optimize`

Claude 會接收展開的提示詞並分析上下文中的程式碼。
</example>
</quick_start>

<xml_structure>
所有生成的斜線指令都應在本體（YAML frontmatter 之後）使用 XML 標籤，以確保清晰和一致性。

<required_tags>

**`<objective>`** - 指令的功能及其重要性
```markdown
<objective>
需要完成什麼以及為什麼重要。
關於誰使用此指令以及它能完成什麼的上下文。
</objective>
```

**`<process>` 或 `<steps>`** - 如何執行指令
```markdown
<process>
完成目標的順序步驟：
1. 第一步
2. 第二步
3. 最後一步
</process>
```

**`<success_criteria>`** - 如何判斷指令成功
```markdown
<success_criteria>
清晰、可衡量的成功完成標準。
</success_criteria>
```
</required_tags>

<conditional_tags>

**`<context>`** - 載入動態狀態或檔案時使用
```markdown
<context>
當前狀態: ! `git status`
相關檔案: @ package.json
</context>
```
（注意：實際使用時移除 @ 後的空格）

**`<verification>`** - 當產生需要檢查的成品時使用
```markdown
<verification>
完成前驗證：
- 要執行的特定測試或檢查
- 如何確認其運作
</verification>
```

**`<testing>`** - 當執行測試是工作流程的一部分時使用
```markdown
<testing>
執行測試: ! `npm test`
檢查程式碼風格: ! `npm run lint`
</testing>
```

**`<output>`** - 當建立/修改特定檔案時使用
```markdown
<output>
建立/修改的檔案：
- `./path/to/file.ext` - 描述
</output>
```
</conditional_tags>

<structure_example>

```markdown
---
name: example-command
description: 做一些有用的事
argument-hint: [input]
---

<objective>
處理 $ARGUMENTS 以完成 [目標]。

這幫助 [誰] 達成 [結果]。
</objective>

<context>
當前狀態: ! `relevant command`
檔案: @ relevant/files
</context>

<process>
1. 解析 $ARGUMENTS
2. 執行操作
3. 驗證結果
</process>

<success_criteria>
- 操作完成無錯誤
- 輸出符合預期格式
</success_criteria>
```
</structure_example>

<intelligence_rules>

**簡單指令**（單一操作，無成品）：
- 必要: `<objective>`, `<process>`, `<success_criteria>`
- 範例: `/check-todos`, `/first-principles`

**複雜指令**（多步驟，產生成品）：
- 必要: `<objective>`, `<process>`, `<success_criteria>`
- 新增: `<context>`（如載入狀態）, `<verification>`（如建立檔案）, `<output>`（建立什麼）
- 範例: `/commit`, `/create-prompt`, `/run-prompt`

**帶動態參數的指令**：
- 在 `<objective>` 或 `<process>` 標籤中使用 `$ARGUMENTS`
- 在 frontmatter 中包含 `argument-hint`
- 清楚說明參數的用途

**產生檔案的指令**：
- 始終包含 `<output>` 標籤指定建立什麼
- 始終包含 `<verification>` 標籤說明要執行的檢查

**執行測試/建置的指令**：
- 包含 `<testing>` 標籤說明特定指令
- 在 `<success_criteria>` 中包含通過/失敗標準
</intelligence_rules>
</xml_structure>

<arguments_intelligence>
此技能應智慧判斷斜線指令是否需要參數。

<commands_that_need_arguments>

**使用者提供特定輸入：**
- `/fix-issue [issue-number]` - 需要 issue 編號
- `/review-pr [pr-number]` - 需要 PR 編號
- `/optimize [file-path]` - 需要優化的檔案
- `/commit [type]` - 需要提交類型（選用）

**模式:** 任務操作使用者指定的資料

在 frontmatter 中包含 `argument-hint: [description]` 並在本體中參照 `$ARGUMENTS`。
</commands_that_need_arguments>

<commands_without_arguments>

**自包含程序：**
- `/check-todos` - 操作已知檔案（TO-DOS.md）
- `/first-principles` - 操作當前對話
- `/whats-next` - 分析當前上下文

**模式:** 任務操作隱含上下文（當前對話、已知檔案、專案狀態）

省略 `argument-hint` 且不參照 `$ARGUMENTS`。
</commands_without_arguments>

<incorporating_arguments>

**在 `<objective>` 標籤中：**
```markdown
<objective>
按照專案慣例修復 issue #$ARGUMENTS。

這確保錯誤能系統性地修復並進行適當測試。
</objective>
```

**在 `<process>` 標籤中：**
```markdown
<process>
1. 從 issue 追蹤器了解 issue #$ARGUMENTS
2. 定位相關程式碼
3. 實作修復
4. 新增測試
</process>
```

**在 `<context>` 標籤中：**
```markdown
<context>
Issue 詳情: @ issues/$ARGUMENTS.md
相關檔案: ! `grep -r "TODO.*$ARGUMENTS" src/`
</context>
```
（注意：實際使用時移除驚嘆號後的空格）
</incorporating_arguments>

<positional_arguments>

對於結構化輸入，使用 `$1`, `$2`, `$3`：

```markdown
---
argument-hint: <pr-number> <priority> <assignee>
---

<objective>
審查 PR #$1，優先級 $2，指派給 $3。
</objective>
```

**使用方式:** `/review-pr 456 high alice`
</positional_arguments>
</arguments_intelligence>

<file_structure>

**專案指令**: `.claude/commands/`
- 透過版本控制與團隊分享
- 在 `/help` 列表中顯示 `(project)`

**個人指令**: `~/.claude/commands/`
- 在你的所有專案中可用
- 在 `/help` 列表中顯示 `(user)`

**檔案命名**: `command-name.md` → 以 `/command-name` 呼叫
</file_structure>

<yaml_frontmatter>

<field name="description">
**必要** - 描述指令的功能

```yaml
description: 分析此程式碼的效能問題並建議優化方案
```

顯示在 `/help` 指令列表中。
</field>

<field name="allowed-tools">
**選用** - 限制 Claude 可使用的工具

```yaml
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git commit:*)
```

**格式**：
- 陣列: `allowed-tools: [Read, Edit, Write]`
- 單一工具: `allowed-tools: SequentialThinking`
- Bash 限制: `allowed-tools: Bash(git add:*)`

若省略：所有工具皆可用
</field>
</yaml_frontmatter>

<arguments>
<all_arguments_string>

**指令檔案**: `.claude/commands/fix-issue.md`
```markdown
---
description: 按照程式碼標準修復 issue
---

按照我們的程式碼標準修復 issue #$ARGUMENTS
```

**使用方式**: `/fix-issue 123 high-priority`

**Claude 接收**: "按照我們的程式碼標準修復 issue #123 high-priority"
</all_arguments_string>

<positional_arguments_syntax>

**指令檔案**: `.claude/commands/review-pr.md`
```markdown
---
description: 以優先級和指派人審查 PR
---

審查 PR #$1，優先級 $2，指派給 $3
```

**使用方式**: `/review-pr 456 high alice`

**Claude 接收**: "審查 PR #456，優先級 high，指派給 alice"

參見 [references/arguments.md](references/arguments.md) 了解進階模式。
</positional_arguments_syntax>
</arguments>

<dynamic_context>

使用驚嘆號前綴直接放在反引號前（中間無空格）在提示詞之前執行 bash 指令。

**注意:** 以下範例在驚嘆號後顯示空格以防止在技能載入時執行。在實際斜線指令中，請移除空格。

範例：

```markdown
---
description: 建立 git commit
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git commit:*)
---

## 上下文

- 當前 git 狀態: ! `git status`
- 當前 git diff: ! `git diff HEAD`
- 當前分支: ! `git branch --show-current`
- 最近提交: ! `git log --oneline -10`

## 你的任務

根據上述變更，建立單一 git commit。
```

bash 指令會執行且其輸出會包含在展開的提示詞中。
</dynamic_context>

<file_references>

使用 `@` 前綴參照特定檔案：

```markdown
---
description: 審查實作
---

審查 @ src/utils/helpers.js 中的實作
```
（注意：實際使用時移除 @ 後的空格）

Claude 可以存取被參照檔案的內容。
</file_references>

<best_practices>

**1. 始終使用 XML 結構**
```yaml
# 所有斜線指令都應有 XML 結構的本體
```

在 frontmatter 之後，使用 XML 標籤：
- `<objective>` - 做什麼和為什麼（始終）
- `<process>` - 如何做（始終）
- `<success_criteria>` - 完成的定義（始終）
- 根據需要的額外標籤（參見 xml_structure 章節）

**2. 清晰的描述**
```yaml
# 好
description: 分析此程式碼的效能問題並建議優化方案

# 不好
description: 優化東西
```

**3. 對依賴狀態的任務使用動態上下文**
```markdown
當前 git 狀態: ! `git status`
變更的檔案: ! `git diff --name-only`
```

**4. 適當時限制工具**
```yaml
# 對於 git 指令 - 防止執行任意 bash
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git commit:*)

# 對於分析 - 僅思考
allowed-tools: SequentialThinking
```

**5. 使用 $ARGUMENTS 增加彈性**
```markdown
找到並修復 issue #$ARGUMENTS
```

**6. 參照相關檔案**
```markdown
審查 @ package.json 的依賴
分析 @ src/database/* 的 schema
```
（注意：實際使用時移除 @ 後的空格）
</best_practices>

<common_patterns>

**簡單分析指令**：
```markdown
---
description: 審查此程式碼的安全漏洞
---

<objective>
審查程式碼的安全漏洞並建議修復方案。
</objective>

<process>
1. 掃描程式碼的常見漏洞（XSS、SQL 注入等）
2. 識別特定問題及行號
3. 為每個問題建議補救措施
</process>

<success_criteria>
- 已檢查所有主要漏洞類型
- 已識別特定問題及位置
- 已提供可行的修復方案
</success_criteria>
```

**帶上下文的 Git 工作流程**：
```markdown
---
description: 建立 git commit
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git commit:*)
---

<objective>
按照儲存庫慣例為當前變更建立 git commit。
</objective>

<context>
- 當前狀態: ! `git status`
- 變更: ! `git diff HEAD`
- 最近提交: ! `git log --oneline -5`
</context>

<process>
1. 審查已暫存和未暫存的變更
2. 暫存相關檔案
3. 按照最近提交風格撰寫提交訊息
4. 建立提交
</process>

<success_criteria>
- 所有相關變更已暫存
- 提交訊息遵循儲存庫慣例
- 提交建立成功
</success_criteria>
```

**參數化指令**：
```markdown
---
description: 按照程式碼標準修復 issue
argument-hint: [issue-number]
---

<objective>
按照專案程式碼標準修復 issue #$ARGUMENTS。

這確保錯誤能系統性地修復並進行適當測試。
</objective>

<process>
1. 了解 ticket #$ARGUMENTS 中描述的問題
2. 在程式碼庫中定位相關程式碼
3. 實作解決根本原因的方案
4. 新增適當測試
5. 驗證修復解決了問題
</process>

<success_criteria>
- 問題已完全理解和解決
- 方案遵循程式碼標準
- 測試已新增且通過
- 未引入回歸
</success_criteria>
```

**檔案特定指令**：
```markdown
---
description: 優化程式碼效能
argument-hint: [file-path]
---

<objective>
分析 @ $ARGUMENTS 的效能並建議具體優化方案。

這透過針對性改進幫助提升應用程式效能。
</objective>

<process>
1. 審查 @ $ARGUMENTS 中的程式碼效能問題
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

**使用方式**: `/optimize src/utils/helpers.js`

參見 [references/patterns.md](references/patterns.md) 了解更多範例。
</common_patterns>

<reference_guides>

**參數參考**: [references/arguments.md](references/arguments.md)
- $ARGUMENTS 變數
- 位置參數 ($1, $2, $3)
- 解析策略
- 官方文件範例

**模式參考**: [references/patterns.md](references/patterns.md)
- Git 工作流程
- 程式碼分析
- 檔案操作
- 安全審查
- 官方文件範例

**工具限制**: [references/tool-restrictions.md](references/tool-restrictions.md)
- Bash 指令模式
- 安全最佳實踐
- 何時限制工具
- 官方文件範例
</reference_guides>

<generation_protocol>

1. **分析使用者的請求**：
   - 指令的目的是什麼？
   - 是否需要使用者輸入（$ARGUMENTS）？
   - 是否產生檔案或成品？
   - 是否需要驗證或測試？
   - 是簡單（單步驟）還是複雜（多步驟）？

2. **建立 frontmatter**：
   ```yaml
   ---
   name: command-name
   description: 清楚描述功能
   argument-hint: [input] # 僅在需要參數時
   allowed-tools: [...] # 僅在需要工具限制時
   ---
   ```

3. **建立 XML 結構本體**：

   **始終包含：**
   - `<objective>` - 做什麼和為什麼
   - `<process>` - 如何做（編號步驟）
   - `<success_criteria>` - 完成的定義

   **相關時包含：**
   - `<context>` - 動態狀態（! `commands`）或檔案參照（@ files）
   - `<verification>` - 建立成品時要執行的檢查
   - `<testing>` - 測試是工作流程一部分時的測試指令
   - `<output>` - 建立/修改的檔案

4. **正確整合 $ARGUMENTS**：
   - 如需使用者輸入：新增 `argument-hint` 並在標籤中使用 `$ARGUMENTS`
   - 如自包含：省略 `argument-hint` 和 `$ARGUMENTS`

5. **應用智慧判斷**：
   - 簡單指令：保持簡潔（objective + process + success criteria）
   - 複雜指令：根據需要新增 context、verification、testing
   - 不要過度設計簡單指令
   - 不要對複雜指令規格不足

6. **儲存檔案**：
   - 專案: `.claude/commands/command-name.md`
   - 個人: `~/.claude/commands/command-name.md`
</generation_protocol>

<success_criteria>
良好結構的斜線指令符合這些標準：

**YAML Frontmatter**：
- `description` 欄位清晰簡潔
- 如指令接受參數則有 `argument-hint`
- 如需工具限制則指定 `allowed-tools`

**XML 結構**：
- 三個必要標籤都存在：`<objective>`, `<process>`, `<success_criteria>`
- 條件標籤根據複雜度適當使用
- 本體中無原始 markdown 標題
- 所有 XML 標籤正確關閉

**參數處理**：
- 當指令操作使用者指定資料時使用 `$ARGUMENTS`
- 需要結構化輸入時使用位置參數（`$1`, `$2` 等）
- 自包含指令不參照 `$ARGUMENTS`

**功能**：
- 呼叫時指令正確展開
- 動態上下文正確載入（bash 指令、檔案參照）
- 工具限制防止未授權操作
- 指令可靠地完成預期目的

**品質**：
- `<process>` 標籤中有清晰、可行的指示
- `<success_criteria>` 中有可衡量的完成標準
- 適當的細節程度（簡單任務不過度設計）
- 有益時提供範例
</success_criteria>
