<overview>
判定提示詞複雜度、工具使用和最佳化模式的指南。
</overview>

<complexity_assessment>

<simple_prompts>
單一聚焦任務，清晰結果：

**指標：**
- 單一成品輸出
- 不依賴其他檔案
- 直接的需求
- 不需要決策

**提示詞特徵：**
- 簡潔的目標
- 最小的上下文
- 直接的需求
- 簡單的驗證
</simple_prompts>

<complex_prompts>
多步驟任務，多重考量：

**指標：**
- 多個成品或階段
- 依賴研究/計畫檔案
- 需要考慮的權衡
- 與現有程式碼整合

**提示詞特徵：**
- 帶上下文的詳細目標
- 參考的檔案
- 明確的實作指導
- 全面的驗證
- 延伸思考觸發
</complex_prompts>

</complexity_assessment>

<extended_thinking_triggers>

<when_to_include>
使用這些短語在複雜提示詞中啟動更深層推理：
- 複雜的架構決策
- 多個有效方法需要評估
- 安全敏感的實作
- 效能最佳化任務
- 權衡分析
</when_to_include>

<trigger_phrases>
```
"Thoroughly analyze..."
"Consider multiple approaches..."
"Deeply consider the implications..."
"Explore various solutions before..."
"Carefully evaluate trade-offs..."
```
</trigger_phrases>

<example_usage>
```xml
<requirements>
Thoroughly analyze the authentication options and consider multiple
approaches before selecting an implementation. Deeply consider the
security implications of each choice.
</requirements>
```
</example_usage>

<when_not_to_use>
- 簡單、直接的任務
- 有明確單一方法的任務
- 遵循既定模式
- 基本 CRUD 操作
</when_not_to_use>

</extended_thinking_triggers>

<parallel_tool_calling>

<when_to_include>
```xml
<efficiency>
For maximum efficiency, invoke all independent tool operations
simultaneously rather than sequentially. Multiple file reads,
searches, and API calls that don't depend on each other should
run in parallel.
</efficiency>
```
</when_to_include>

<applicable_scenarios>
- 讀取多個檔案以獲取上下文
- 執行多個搜尋
- 從多個來源獲取資料
- 建立多個獨立檔案
</applicable_scenarios>

</parallel_tool_calling>

<context_loading>

<when_to_load>
- 修改現有程式碼
- 遵循既定模式
- 與當前系統整合
- 建立在研究/計畫輸出之上
</when_to_load>

<when_not_to_load>
- 全新功能
- 獨立工具
- 純研究任務
- 無自訂的標準模式
</when_not_to_load>

<loading_patterns>
```xml
<context>
<!-- 串連成品 -->
Research: @.prompts/001-auth-research/auth-research.md
Plan: @.prompts/002-auth-plan/auth-plan.md

<!-- 要修改的現有程式碼 -->
Current implementation: @src/auth/middleware.ts
Types to extend: @src/types/auth.ts

<!-- 要遵循的模式 -->
Similar feature: @src/features/payments/
</context>
```
</loading_patterns>

</context_loading>

<output_optimization>

<claude_to_claude>
用於 Claude 對 Claude 的消費：

**使用大量 XML 結構：**
```xml
<findings>
  <finding category="security">
    <title>Token Storage</title>
    <recommendation>httpOnly cookies</recommendation>
    <rationale>Prevents XSS access</rationale>
  </finding>
</findings>
```

**包含元資料：**
```xml
<metadata>
  <confidence level="high">Verified in official docs</confidence>
  <dependencies>Cookie parser middleware</dependencies>
  <open_questions>SameSite policy for subdomains</open_questions>
</metadata>
```

**明確下一步行動：**
```xml
<next_actions>
  <action priority="high">Create planning prompt using these findings</action>
  <action priority="medium">Validate rate limits in sandbox</action>
</next_actions>
```
</claude_to_claude>

<human_consumption>
用於人類閱讀：
- 清晰的標題
- 便於瀏覽的項目符號
- 帶註釋的程式碼範例
- 頂部摘要
</human_consumption>

</output_optimization>

<prompt_depth_guidelines>

<minimal>
簡單 Do 提示詞：
- 20-40 行
- 基本目標、需求、輸出、驗證
- 無延伸思考
- 無並行工具提示
</minimal>

<standard>
典型任務提示詞：
- 40-80 行
- 帶上下文的完整目標
- 清晰的需求和實作說明
- 標準驗證
</standard>

<comprehensive>
複雜任務提示詞：
- 80-150 行
- 延伸思考觸發
- 並行工具呼叫提示
- 多個驗證步驟
- 詳細的成功標準
</comprehensive>

</prompt_depth_guidelines>

<why_explanations>

始終解釋為何限制很重要：

<bad_example>
```xml
<requirements>
Never store tokens in localStorage.
</requirements>
```
</bad_example>

<good_example>
```xml
<requirements>
Never store tokens in localStorage - it's accessible to any
JavaScript on the page, making it vulnerable to XSS attacks.
Use httpOnly cookies instead.
</requirements>
```
</good_example>

這幫助執行的 Claude 在面對邊界情況時做出好的決策。

</why_explanations>

<verification_patterns>

<for_code>
```xml
<verification>
1. Run test suite: `npm test`
2. Type check: `npx tsc --noEmit`
3. Lint: `npm run lint`
4. Manual test: [要測試的具體流程]
</verification>
```
</for_code>

<for_documents>
```xml
<verification>
1. Validate structure: [檢查必要部分]
2. Verify links: [檢查內部參考]
3. Review completeness: [對照需求檢查]
</verification>
```
</for_documents>

<for_research>
```xml
<verification>
1. Sources are current (2024-2025)
2. All scope questions answered
3. Metadata captures uncertainties
4. Actionable recommendations included
</verification>
```
</for_research>

<for_plans>
```xml
<verification>
1. Phases are sequential and logical
2. Tasks are specific and actionable
3. Dependencies are clear
4. Metadata captures assumptions
</verification>
```
</for_plans>

</verification_patterns>

<chain_optimization>

<research_prompts>
研究提示詞應該：
- 結構化發現以便於提取
- 包含實作用的程式碼範例
- 清楚標記信心程度
- 列出明確的下一步行動
</research_prompts>

<plan_prompts>
計畫提示詞應該：
- 明確參考研究
- 將階段分解為提示詞大小的區塊
- 每階段包含執行提示
- 捕捉階段間的依賴
</plan_prompts>

<do_prompts>
執行提示詞應該：
- 同時參考研究和計畫
- 明確遵循計畫階段
- 對照研究建議進行驗證
- 完成時更新計畫狀態
</do_prompts>

</chain_optimization>
