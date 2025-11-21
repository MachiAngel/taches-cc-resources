---
name: run-prompt
description: 將一個或多個提示委派給新的子任務上下文，支援平行或循序執行
argument-hint: <prompt-number(s)-or-name> [--parallel|--sequential]
---

<objective>
從 `./prompts/` 執行一個或多個提示作為委派的子任務，使用新的上下文。支援單一提示執行、多個獨立提示的平行執行，以及相依提示的循序執行。
</objective>

<input>
使用者將透過 $ARGUMENTS 指定要執行哪些提示，可以是：

**單一提示：**

- 空（無參數）：執行最近建立的提示（預設行為）
- 提示編號（例如：「001」、「5」、「42」）
- 部分檔案名稱（例如：「user-auth」、「dashboard」）

**多個提示：**

- 多個編號（例如：「005 006 007」）
- 帶執行旗標：「005 006 007 --parallel」或「005 006 007 --sequential」
- 如果多個提示沒有指定旗標，為安全起見預設為 --sequential
  </input>

<process>
<step1_parse_arguments>
解析 $ARGUMENTS 以提取：
- 提示編號/名稱（所有非旗標的參數）
- 執行策略旗標（--parallel 或 --sequential）

<examples>
- "005" → 單一提示：005
- "005 006 007" → 多個提示：[005, 006, 007]，策略：循序（預設）
- "005 006 007 --parallel" → 多個提示：[005, 006, 007]，策略：平行
- "005 006 007 --sequential" → 多個提示：[005, 006, 007]，策略：循序
</examples>
</step1_parse_arguments>

<step2_resolve_files>
對於每個提示編號/名稱：

- 如果空或「last」：使用 `!ls -t ./prompts/*.md | head -1` 尋找
- 如果是編號：尋找匹配該零填充編號的檔案（例如：「5」匹配「005-_.md」、「42」匹配「042-_.md」）
- 如果是文字：尋找檔名中包含該字串的檔案

<matching_rules>

- 如果正好找到一個匹配：使用該檔案
- 如果找到多個匹配：列出它們並要求使用者選擇
- 如果找不到匹配：報告錯誤並列出可用的提示
  </matching_rules>
  </step2_resolve_files>

<step3_execute>
<single_prompt>

1. 讀取提示檔案的完整內容
2. 使用 Task 工具以 subagent_type="general-purpose" 委派為子任務
3. 等待完成
4. 將提示封存至 `./prompts/completed/` 並附帶元資料
5. 返回結果
   </single_prompt>

<parallel_execution>

1. 讀取所有提示檔案
2. **在單一訊息中產生所有 Task 工具**（這對平行執行至關重要）：
   <example>
   為提示 005 使用 Task 工具
   為提示 006 使用 Task 工具
   為提示 007 使用 Task 工具
   （全部在一個訊息中包含多個工具呼叫）
   </example>
3. 等待全部完成
4. 封存所有提示並附帶元資料
5. 返回整合結果
   </parallel_execution>

<sequential_execution>

1. 讀取第一個提示檔案
2. 為第一個提示產生 Task 工具
3. 等待完成
4. 封存第一個提示
5. 讀取第二個提示檔案
6. 為第二個提示產生 Task 工具
7. 等待完成
8. 封存第二個提示
9. 對剩餘提示重複
10. 返回整合結果
    </sequential_execution>
    </step3_execute>
    </process>

<context_strategy>
透過委派給子任務，實際的實作工作在新的上下文中進行，而主對話保持精簡以便協調和迭代。
</context_strategy>

<output>
<single_prompt_output>
✓ 已執行：./prompts/005-implement-feature.md
✓ 已封存至：./prompts/completed/005-implement-feature.md

<results>
[子任務完成內容的摘要]
</results>
</single_prompt_output>

<parallel_output>
✓ 已平行執行：

- ./prompts/005-implement-auth.md
- ./prompts/006-implement-api.md
- ./prompts/007-implement-ui.md

✓ 全部已封存至 ./prompts/completed/

<results>
[所有子任務結果的整合摘要]
</results>
</parallel_output>

<sequential_output>
✓ 已循序執行：

1. ./prompts/005-setup-database.md → 成功
2. ./prompts/006-create-migrations.md → 成功
3. ./prompts/007-seed-data.md → 成功

✓ 全部已封存至 ./prompts/completed/

<results>
[顯示每個步驟進展的整合摘要]
</results>
</sequential_output>
</output>

<critical_notes>

- 對於平行執行：所有 Task 工具呼叫必須在單一訊息中
- 對於循序執行：等待每個 Task 完成後再開始下一個
- 只在成功完成後封存提示
- 如果任何提示失敗，停止循序執行並報告錯誤
- 為多個提示執行提供清晰、整合的結果
  </critical_notes>
