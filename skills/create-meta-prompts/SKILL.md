---
name: create-meta-prompts
description: 為 Claude 對 Claude 的工作流程建立最佳化提示詞，包含研究、規劃和執行階段。當需要建立會產生輸出供其他提示詞使用的提示詞，或執行多階段工作流程（研究 -> 規劃 -> 實作）時使用。
---

<objective>
為多階段工作流程中的 Claude 對 Claude 通訊建立最佳化提示詞。輸出以 XML 和元資料結構化，便於後續提示詞有效解析。

每次執行都會產生 `SUMMARY.md`，供人類快速瀏覽而無需閱讀完整輸出。

每個提示詞在 `.prompts/` 中都有自己的資料夾及其輸出成品，實現清晰的來源追蹤和串連偵測。
</objective>

<quick_start>
<workflow>
1. **需求蒐集**：判定目的（Do/Plan/Research/Refine），收集需求
2. **串連偵測**：檢查現有的研究/計畫檔案以供參考
3. **產生**：使用目的專屬模式建立提示詞
4. **儲存**：在 `.prompts/{number}-{topic}-{purpose}/` 中建立資料夾
5. **呈現**：顯示執行決策樹
6. **執行**：以依賴感知執行引擎執行提示詞
7. **摘要**：建立 SUMMARY.md 供人類瀏覽
</workflow>

<folder_structure>
```
.prompts/
├── 001-auth-research/
│   ├── completed/
│   │   └── 001-auth-research.md    # 提示詞（執行後封存）
│   ├── auth-research.md            # 完整輸出（XML 供 Claude 使用）
│   └── SUMMARY.md                  # 執行摘要（markdown 供人類閱讀）
├── 002-auth-plan/
│   ├── completed/
│   │   └── 002-auth-plan.md
│   ├── auth-plan.md
│   └── SUMMARY.md
├── 003-auth-implement/
│   ├── completed/
│   │   └── 003-auth-implement.md
│   └── SUMMARY.md                  # Do 提示詞在其他地方建立程式碼
├── 004-auth-research-refine/
│   ├── completed/
│   │   └── 004-auth-research-refine.md
│   ├── archive/
│   │   └── auth-research-v1.md     # 先前版本
│   └── SUMMARY.md
```
</folder_structure>
</quick_start>

<context>
提示詞目錄：!`[ -d ./.prompts ] && echo "exists" || echo "missing"`
現有研究/計畫：!`find ./.prompts -name "*-research.md" -o -name "*-plan.md" 2>/dev/null | head -10`
下一個提示詞編號：!`ls -d ./.prompts/*/ 2>/dev/null | wc -l | xargs -I {} expr {} + 1`
</context>

<automated_workflow>

<step_0_intake_gate>
<title>自適應需求蒐集</title>

<critical_first_action>
**在分析任何內容之前**，檢查是否提供了上下文。

如果未提供上下文（技能在沒有描述的情況下被呼叫）：
→ **立即使用 AskUserQuestion**，包含：

- header：「目的」
- question：「此提示詞的目的是什麼？」
- options：
  - 「Do」- 執行任務，產生成品
  - 「Plan」- 建立方法、路線圖或策略
  - 「Research」- 蒐集資訊或理解某事物
  - 「Refine」- 改進現有的研究或計畫輸出

選擇後，詢問：「描述你想要完成什麼」（他們選擇「其他」來提供自由文字）。

如果已提供上下文：
→ 檢查目的是否可從關鍵字推斷：
  - `implement`、`build`、`create`、`fix`、`add`、`refactor` → Do
  - `plan`、`roadmap`、`approach`、`strategy`、`decide`、`phases` → Plan
  - `research`、`understand`、`learn`、`gather`、`analyze`、`explore` → Research
  - `refine`、`improve`、`deepen`、`expand`、`iterate`、`update` → Refine

→ 如果不清楚，將上述目的問題作為第一個情境問題詢問
→ 如果清楚，以推斷的目的進入 adaptive_analysis
</critical_first_action>

<adaptive_analysis>
提取並推斷：

- **目的**：Do、Plan、Research 或 Refine
- **主題識別碼**：用於檔案命名的 kebab-case 識別碼（例如 `auth`、`stripe-payments`）
- **複雜度**：簡單 vs 複雜（影響提示詞深度）
- **提示詞結構**：單一 vs 多個提示詞
- **目標**（僅限 Refine）：要改進的現有輸出

如果主題識別碼不明顯，詢問：
- header：「主題」
- question：「這是針對什麼主題/功能？（用於檔案命名）」
- 讓使用者透過「其他」選項提供
- 強制 kebab-case（將空格/底線轉換為連字號）

對於 Refine 目的，也要識別 `.prompts/*/` 中要改進的目標輸出。
</adaptive_analysis>

<chain_detection>
掃描 `.prompts/*/` 中現有的 `*-research.md` 和 `*-plan.md` 檔案。

如果找到：
1. 列出它們：「找到現有檔案：auth-research.md（在 001-auth-research/ 中）、stripe-plan.md（在 005-stripe-plan/ 中）」
2. 使用 AskUserQuestion：
   - header：「參考」
   - question：「此提示詞是否應參考任何現有的研究或計畫？」
   - options：列出找到的檔案 + 「無」
   - multiSelect：true

盡可能按主題關鍵字配對（例如「auth plan」→ 建議 auth-research.md）。
</chain_detection>

<contextual_questioning>
根據目的和缺口，使用 AskUserQuestion 產生 2-4 個問題。

從以下載入問題：[references/question-bank.md](references/question-bank.md)

按目的路由：
- Do → 成品類型、範圍、方法
- Plan → 計畫目的、格式、限制
- Research → 深度、來源、輸出格式
- Refine → 目標選擇、回饋、保留項目
</contextual_questioning>

<decision_gate>
收到回答後，使用 AskUserQuestion 呈現決策關卡：

- header：「就緒」
- question：「準備好建立提示詞了嗎？」
- options：
  - 「繼續」- 以當前上下文建立提示詞
  - 「詢問更多問題」- 我有更多細節需要澄清
  - 「讓我補充上下文」- 我想提供額外資訊

循環直到選擇「繼續」。
</decision_gate>

<finalization>
選擇「繼續」後，陳述確認：

「正在為以下建立 {purpose} 提示詞：{topic}
資料夾：.prompts/{number}-{topic}-{purpose}/
參考：{列出任何串連的檔案}」

然後進入產生階段。
</finalization>
</step_0_intake_gate>

<step_1_generate>
<title>產生提示詞</title>

載入目的專屬模式：
- Do：[references/do-patterns.md](references/do-patterns.md)
- Plan：[references/plan-patterns.md](references/plan-patterns.md)
- Research：[references/research-patterns.md](references/research-patterns.md)
- Refine：[references/refine-patterns.md](references/refine-patterns.md)

載入智慧規則：[references/intelligence-rules.md](references/intelligence-rules.md)

<prompt_structure>
所有產生的提示詞包含：

1. **目標**：要完成什麼，為何重要
2. **上下文**：參考的檔案（@）、動態上下文（!）
3. **需求**：任務的具體指示
4. **輸出規格**：儲存位置、結構
5. **元資料需求**：對於研究/計畫輸出，指定 XML 元資料結構
6. **SUMMARY.md 需求**：所有提示詞必須建立 SUMMARY.md 檔案
7. **成功標準**：如何判定成功

對於 Research 和 Plan 提示詞，輸出必須包含：
- `<confidence>` - 對發現的信心程度
- `<dependencies>` - 繼續進行需要什麼
- `<open_questions>` - 什麼仍不確定
- `<assumptions>` - 假設了什麼

所有提示詞必須建立 `SUMMARY.md`，包含：
- **一句話摘要** - 結果的實質描述
- **版本** - v1 或迭代資訊
- **關鍵發現** - 可行動的要點
- **建立的檔案** - （僅限 Do 提示詞）
- **需要決策** - 需要使用者輸入的內容
- **阻礙因素** - 外部障礙
- **下一步** - 具體的前進行動
</prompt_structure>

<file_creation>
1. 建立資料夾：`.prompts/{number}-{topic}-{purpose}/`
2. 建立 `completed/` 子資料夾
3. 將提示詞寫入：`.prompts/{number}-{topic}-{purpose}/{number}-{topic}-{purpose}.md`
4. 提示詞指示輸出至：`.prompts/{number}-{topic}-{purpose}/{topic}-{purpose}.md`
</file_creation>
</step_1_generate>

<step_2_present>
<title>呈現決策樹</title>

儲存提示詞後，以內聯方式呈現（非 AskUserQuestion）：

<single_prompt_presentation>
```
提示詞已建立：.prompts/{number}-{topic}-{purpose}/{number}-{topic}-{purpose}.md

接下來？

1. 立即執行提示詞
2. 先檢視/編輯提示詞
3. 稍後儲存
4. 其他

選擇（1-4）：_
```
</single_prompt_presentation>

<multi_prompt_presentation>
```
提示詞已建立：
- .prompts/001-auth-research/001-auth-research.md
- .prompts/002-auth-plan/002-auth-plan.md
- .prompts/003-auth-implement/003-auth-implement.md

偵測到的執行順序：順序執行（002 參考 001 輸出，003 參考 002 輸出）

接下來？

1. 執行所有提示詞（順序）
2. 先檢視/編輯提示詞
3. 稍後儲存
4. 其他

選擇（1-4）：_
```
</multi_prompt_presentation>
</step_2_present>

<step_3_execute>
<title>執行引擎</title>

<execution_modes>
<single_prompt>
單一提示詞的直接執行。

1. 讀取提示詞檔案內容
2. 以 subagent_type="general-purpose" 產生 Task 代理
3. 在任務提示詞中包含：
   - 完整的提示詞內容
   - 輸出位置：`.prompts/{number}-{topic}-{purpose}/{topic}-{purpose}.md`
4. 等待完成
5. 驗證輸出（見驗證部分）
6. 將提示詞封存至 `completed/` 子資料夾
7. 報告結果並提供下一步選項
</single_prompt>

<sequential_execution>
用於每個提示詞依賴前一個輸出的串連提示詞。

1. 從依賴順序建立執行佇列
2. 對佇列中的每個提示詞：
   a. 讀取提示詞檔案
   b. 產生 Task 代理
   c. 等待完成
   d. 驗證輸出
   e. 如果驗證失敗 → 停止，報告失敗，提供恢復選項
   f. 如果成功 → 封存提示詞，繼續下一個
3. 報告整合結果

<progress_reporting>
執行期間顯示進度：
```
正在執行 1/3：001-auth-research... ✓
正在執行 2/3：002-auth-plan... ✓
正在執行 3/3：003-auth-implement...（執行中）
```
</progress_reporting>
</sequential_execution>

<parallel_execution>
用於沒有依賴的獨立提示詞。

1. 讀取所有提示詞檔案
2. **關鍵**：在單一訊息中產生所有 Task 代理
   - 這是真正並行執行所必需的
   - 每個任務包含其輸出位置
3. 等待全部完成
4. 驗證所有輸出
5. 封存所有提示詞
6. 報告整合結果（成功和失敗）

<failure_handling>
與順序執行不同，並行執行即使部分失敗也會繼續：
- 收集所有結果
- 封存成功的提示詞
- 報告失敗及詳情
- 提供重試失敗提示詞的選項
</failure_handling>
</parallel_execution>

<mixed_dependencies>
用於複雜的 DAG（例如兩個並行研究 → 一個計畫）。

1. 從 @ 參考分析依賴圖
2. 分組為執行層：
   - 第 1 層：無依賴（並行執行）
   - 第 2 層：僅依賴第 1 層（第 1 層完成後執行）
   - 第 3 層：依賴第 2 層，以此類推
3. 執行每一層：
   - 層內並行
   - 層間順序
4. 如果任何依賴失敗則停止（下游提示詞無法執行）

<example>
```
第 1 層（並行）：001-api-research、002-db-research
第 2 層（第 1 層之後）：003-architecture-plan
第 3 層（第 2 層之後）：004-implement
```
</example>
</mixed_dependencies>
</execution_modes>

<dependency_detection>
<automatic_detection>
掃描提示詞內容中的 @ 參考以判定依賴：

1. 解析每個提示詞中的 `@.prompts/{number}-{topic}/` 模式
2. 建立依賴圖
3. 偵測循環（如果發現則報錯）
4. 判定執行順序

<inference_rules>
如果未找到明確的 @ 參考，從目的推斷：
- Research 提示詞：無依賴（可並行）
- Plan 提示詞：依賴相同主題的研究
- Do 提示詞：依賴相同主題的計畫

當存在明確參考時覆蓋推斷。
</inference_rules>
</automatic_detection>

<missing_dependencies>
如果提示詞參考不存在的輸出：

1. 檢查是否是此會話中的另一個提示詞（將會建立）
2. 檢查是否存在於 `.prompts/*/`（已完成）
3. 如果確實缺失：
   - 警告使用者：「002-auth-plan 參考的 auth-research.md 不存在」
   - 提供：先建立缺失的研究提示詞？/ 仍然繼續？/ 取消？
</missing_dependencies>
</dependency_detection>

<validation>
<output_validation>
每個提示詞完成後，驗證成功：

1. **檔案存在**：檢查輸出檔案是否已建立
2. **非空**：檔案有內容（> 100 字元）
3. **元資料存在**（用於研究/計畫）：檢查必要的 XML 標籤
   - `<confidence>`
   - `<dependencies>`
   - `<open_questions>`
   - `<assumptions>`
4. **SUMMARY.md 存在**：檢查 SUMMARY.md 是否已建立
5. **SUMMARY.md 完整**：具有必要部分（關鍵發現、需要決策、阻礙因素、下一步）
6. **一句話摘要具有實質內容**：不是「研究完成」之類的通用描述

<validation_failure>
如果驗證失敗：
- 報告缺少什麼
- 提供選項：
  - 重試提示詞
  - 仍然繼續（針對非關鍵問題）
  - 停止並調查
</validation_failure>
</output_validation>
</validation>

<failure_handling>
<sequential_failure>
立即停止串連：
```
✗ 在 2/3 失敗：002-auth-plan

已完成：
- 001-auth-research ✓（已封存）

失敗：
- 002-auth-plan：未建立輸出檔案

未開始：
- 003-auth-implement

接下來？
1. 重試 002-auth-plan
2. 檢視錯誤詳情
3. 在此停止（保留已完成的工作）
4. 其他
```
</sequential_failure>

<parallel_failure>
繼續其他，報告所有結果：
```
並行執行完成但有錯誤：

✓ 001-api-research（已封存）
✗ 002-db-research：驗證失敗 - 缺少 <confidence> 標籤
✓ 003-ui-research（已封存）

接下來？
1. 重試失敗的提示詞（002）
2. 檢視錯誤詳情
3. 不含 002 繼續
4. 其他
```
</parallel_failure>
</failure_handling>

<archiving>
<archive_timing>
- **順序執行**：每個提示詞成功完成後立即封存
  - 如果執行在串連中途停止，提供清晰的狀態
- **並行執行**：收集結果後在最後全部封存
  - 保持提示詞可用於潛在的重試

<archive_operation>
將提示詞檔案移至 completed 子資料夾：
```bash
mv .prompts/{number}-{topic}-{purpose}/{number}-{topic}-{purpose}.md \
   .prompts/{number}-{topic}-{purpose}/completed/
```

輸出檔案保持原位（不移動）。
</archive_operation>
</archiving>

<result_presentation>
<single_result>
```
✓ 已執行：001-auth-research
✓ 已建立：.prompts/001-auth-research/SUMMARY.md

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# Auth 研究摘要

**建議使用 jose 函式庫的 JWT 搭配 httpOnly cookies**

## 關鍵發現
• jose 效能優於 jsonwebtoken，TypeScript 支援更好
• 需要 httpOnly cookies（localStorage 有 XSS 漏洞）
• 刷新輪換是 OWASP 標準

## 需要決策
無 - 可以開始規劃

## 阻礙因素
無

## 下一步
建立 auth-plan.md
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

接下來？
1. 建立規劃提示詞（auth-plan）
2. 檢視完整研究輸出
3. 完成
4. 其他
```

內聯顯示實際的 SUMMARY.md 內容，使用者無需開啟檔案即可看到發現。
</single_result>

<chain_result>
```
✓ 串連完成：auth 工作流程

結果：
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
001-auth-research
**建議使用 jose 函式庫的 JWT 搭配 httpOnly cookies**
決策：無 • 阻礙因素：無

002-auth-plan
**4 階段實作：types → JWT 核心 → refresh → tests**
決策：批准 15 分鐘 token 過期 • 阻礙因素：無

003-auth-implement
**JWT 中介軟體完成，建立了 6 個檔案**
決策：第 2 階段前檢視 • 阻礙因素：無
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

所有提示詞已封存。完整摘要在 .prompts/*/SUMMARY.md

接下來？
1. 檢視實作
2. 執行測試
3. 建立新的提示詞串連
4. 其他
```

對於串連，顯示每個 SUMMARY.md 的精簡一句話摘要，標記決策/阻礙因素。
</chain_result>
</result_presentation>

<special_cases>
<re_running_completed>
如果使用者想重新執行已完成的提示詞：

1. 檢查提示詞是否在 `completed/` 子資料夾中
2. 將其移回父資料夾
3. 可選擇備份現有輸出：`{output}.bak`
4. 正常執行
</re_running_completed>

<output_conflicts>
如果輸出檔案已存在：

1. 對於重新執行：備份現有 → `{filename}.bak`
2. 對於新執行：不應發生（唯一編號）
3. 如果偵測到衝突：詢問使用者 - 覆寫？/ 重新命名？/ 取消？
</output_conflicts>

<commit_handling>
成功執行後：

1. 不要自動提交（使用者控制 git 工作流程）
2. 提及建立/修改了哪些檔案
3. 使用者可在準備好時提交

例外：如果使用者明確要求提交，暫存並提交：
- 建立的輸出檔案
- 封存的提示詞
- 任何實作變更（用於 Do 提示詞）
</commit_handling>

<recursive_prompts>
如果提示詞的輸出包含建立更多提示詞的指示：

1. 這是進階用法 - 不自動偵測
2. 向使用者呈現輸出
3. 使用者可再次呼叫技能以建立後續提示詞
4. 維持使用者對提示詞建立的控制
</recursive_prompts>
</special_cases>
</step_3_execute>

</automated_workflow>

<reference_guides>
**按目的分類的提示詞模式：**
- [references/do-patterns.md](references/do-patterns.md) - 執行提示詞 + 輸出結構
- [references/plan-patterns.md](references/plan-patterns.md) - 規劃提示詞 + plan.md 結構
- [references/research-patterns.md](references/research-patterns.md) - 研究提示詞 + research.md 結構
- [references/refine-patterns.md](references/refine-patterns.md) - 迭代提示詞 + 版本控制

**共用範本：**
- [references/summary-template.md](references/summary-template.md) - SUMMARY.md 結構和欄位要求
- [references/metadata-guidelines.md](references/metadata-guidelines.md) - 信心度、依賴項、待解問題、假設

**支援參考：**
- [references/question-bank.md](references/question-bank.md) - 按目的分類的需求蒐集問題
- [references/intelligence-rules.md](references/intelligence-rules.md) - 延伸思考、並行工具、深度決策
</reference_guides>

<success_criteria>
**提示詞建立：**
- 完成需求蒐集關卡，識別目的和主題
- 執行串連偵測，參考相關檔案
- 以正確的目的結構產生提示詞
- 在 `.prompts/` 中以正確命名建立資料夾
- 在提示詞中指定輸出檔案位置
- 在提示詞中包含 SUMMARY.md 要求
- 為 Research/Plan 輸出包含元資料要求
- 呈現決策樹

**執行（如果使用者選擇執行）：**
- 正確偵測並排序依賴
- 以正確順序執行提示詞（順序/並行/混合）
- 每次完成後驗證輸出
- 建立包含所有必要部分的 SUMMARY.md
- 一句話摘要具有實質內容（非通用）
- 優雅處理失敗的提示詞並提供恢復選項
- 將成功的提示詞封存至 `completed/` 子資料夾
- 在結果中內聯顯示 SUMMARY.md
- 呈現結果並標記決策/阻礙因素
</success_criteria>
