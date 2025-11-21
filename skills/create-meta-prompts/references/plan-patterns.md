<overview>
用於建立方法、路線圖和策略的提示詞模式，這些將被後續提示詞使用。
</overview>

<prompt_template>
```xml
<objective>
為 {topic} 建立 {plan type}。

Purpose: {這能實現什麼決策/實作}
Input: {使用的研究或上下文}
Output: {topic}-plan.md，包含可執行的階段/步驟
</objective>

<context>
Research findings: @.prompts/{num}-{topic}-research/{topic}-research.md
{額外上下文檔案}
</context>

<planning_requirements>
{計畫需要解決的問題}
{需要遵守的限制}
{計畫結果的成功標準}
</planning_requirements>

<output_structure>
儲存至：`.prompts/{num}-{topic}-plan/{topic}-plan.md`

使用此 XML 格式結構化計畫：

```xml
<plan>
  <summary>
    {方法的一段式概述}
  </summary>

  <phases>
    <phase number="1" name="{phase-name}">
      <objective>{此階段完成什麼}</objective>
      <tasks>
        <task priority="high">{具體可執行的任務}</task>
        <task priority="medium">{另一個任務}</task>
      </tasks>
      <deliverables>
        <deliverable>{產出什麼}</deliverable>
      </deliverables>
      <dependencies>{此階段前必須存在什麼}</dependencies>
    </phase>
    <!-- 額外階段 -->
  </phases>

  <metadata>
    <confidence level="{high|medium|low}">
      {為何是此信心程度}
    </confidence>
    <dependencies>
      {需要的外部依賴}
    </dependencies>
    <open_questions>
      {可能影響執行的不確定性}
    </open_questions>
    <assumptions>
      {建立此計畫時的假設}
    </assumptions>
  </metadata>
</plan>
```
</output_structure>

<summary_requirements>
建立 `.prompts/{num}-{topic}-plan/SUMMARY.md`

載入範本：[summary-template.md](summary-template.md)

對於計畫，強調階段分解及目標和需要驗證的假設。下一步通常是：執行第一階段。
</summary_requirements>

<success_criteria>
- 計畫解決所有需求
- 階段是順序和邏輯的
- 任務是具體和可執行的
- 元資料捕捉不確定性
- 已建立 SUMMARY.md，包含階段概覽
- 準備好供實作提示詞使用
</success_criteria>
```
</prompt_template>

<key_principles>

<reference_research>
計畫應建立在研究發現之上：
```xml
<context>
Research findings: @.prompts/001-auth-research/auth-research.md

要納入的關鍵發現：
- 研究中的建議方法
- 識別的限制
- 要遵循的最佳實踐
</context>
```
</reference_research>

<prompt_sized_phases>
每個階段應可由單一提示詞執行：
```xml
<phase number="1" name="setup-infrastructure">
  <objective>建立基本 auth 結構和類型</objective>
  <tasks>
    <task>建立 auth 模組目錄</task>
    <task>定義 tokens 的 TypeScript 類型</task>
    <task>設定測試基礎設施</task>
  </tasks>
</phase>
```
</prompt_sized_phases>

<execution_hints>
幫助下一個 Claude 理解如何進行：
```xml
<phase number="2" name="implement-jwt">
  <execution_notes>
    此階段修改第 1 階段的檔案。
    參考第 1 階段建立的類型。
    每次重大變更後執行測試。
  </execution_notes>
</phase>
```
</execution_hints>

</key_principles>

<plan_types>

<implementation_roadmap>
用於分解如何建構某物：

```xml
<objective>
為使用者認證系統建立實作路線圖。

Purpose: 指導具有清晰里程碑的分階段實作
Input: 認證研究發現
Output: auth-plan.md，包含 4-5 個實作階段
</objective>

<context>
Research: @.prompts/001-auth-research/auth-research.md
</context>

<planning_requirements>
- 分解為可獨立測試的階段
- 每個階段建立在前一個之上
- 每個階段包含測試
- 考慮回滾點
</planning_requirements>
```
</implementation_roadmap>

<decision_framework>
用於在選項之間做選擇：

```xml
<objective>
為選擇資料庫技術建立決策框架。

Purpose: 在 PostgreSQL、MongoDB 和 DynamoDB 之間做出明智選擇
Input: 資料庫研究發現
Output: database-plan.md，包含標準、分析、建議
</objective>

<output_structure>
結構化為決策框架：

```xml
<decision_framework>
  <options>
    <option name="PostgreSQL">
      <pros>{清單}</pros>
      <cons>{清單}</cons>
      <fit_score criteria="scalability">8/10</fit_score>
      <fit_score criteria="flexibility">6/10</fit_score>
    </option>
    <!-- 其他選項 -->
  </options>

  <recommendation>
    <choice>{選擇的選項}</choice>
    <rationale>{為何做此選擇}</rationale>
    <risks>{可能出錯的地方}</risks>
    <mitigations>{如何應對風險}</mitigations>
  </recommendation>

  <metadata>
    <confidence level="high">
      根據需求有明確的勝出者
    </confidence>
    <assumptions>
      - 預期資料量：1000 萬筆記錄
      - 團隊有 SQL 經驗
    </assumptions>
  </metadata>
</decision_framework>
```
</output_structure>
```
</decision_framework>

<process_definition>
用於定義工作流程或方法論：

```xml
<objective>
為正式發布建立部署流程。

Purpose: 標準化安全、可重複的部署
Input: 當前基礎設施研究
Output: deployment-plan.md，包含逐步流程
</objective>

<output_structure>
結構化為流程：

```xml
<process>
  <overview>{高層級流程}</overview>

  <steps>
    <step number="1" name="pre-deployment">
      <actions>
        <action>執行完整測試套件</action>
        <action>建立資料庫備份</action>
        <action>在 #deployments 通知團隊</action>
      </actions>
      <checklist>
        <item>測試通過</item>
        <item>備份已驗證</item>
        <item>團隊已通知</item>
      </checklist>
      <rollback>不適用 - 尚未變更</rollback>
    </step>
    <!-- 額外步驟 -->
  </steps>

  <metadata>
    <dependencies>
      - CI/CD pipeline 已設定
      - 資料庫備份系統
      - 通知用的 Slack webhook
    </dependencies>
    <open_questions>
      - 藍綠部署還是滾動部署？
      - 自動回滾觸發條件？
    </open_questions>
  </metadata>
</process>
```
</output_structure>
```
</process_definition>

</plan_types>

<metadata_guidelines>
載入：[metadata-guidelines.md](metadata-guidelines.md)
</metadata_guidelines>
