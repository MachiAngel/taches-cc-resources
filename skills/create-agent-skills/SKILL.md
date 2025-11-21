---
name: create-agent-skills
description: 建立、撰寫、構建和優化 Claude Code 技能的專家指南。適用於處理 SKILL.md 檔案、撰寫新技能、改進現有技能，或理解技能結構、漸進式揭露、工作流程、驗證模式和 XML 格式時使用。
---

<objective>
代理技能是模組化、基於檔案系統的能力，透過漸進式揭露提供領域專業知識。本技能教你如何建立 Claude 能夠發現並成功使用的有效技能。

技能是按需載入的組織化提示詞。所有提示詞最佳實踐都適用，特別強調使用純 XML 結構以確保一致的解析和高效的 token 使用。
</objective>

<quick_start>
<workflow>
1. **識別可重複模式**：什麼上下文或程序知識對類似的未來任務有用？
2. **建立目錄和 SKILL.md**：
   - 目錄名稱：遵循動詞-名詞慣例：`create-*`、`manage-*`、`setup-*`、`generate-*`（詳見 [references/skill-structure.md](references/skill-structure.md)）
   - YAML frontmatter：
     - `name`：與目錄名稱匹配，小寫加連字號，最多 64 字元
     - `description`：描述功能和使用時機（第三人稱，最多 1024 字元）
3. **如果技能需要 API 憑證**：參見 [references/api-security.md](references/api-security.md) 了解憑證設定
4. **撰寫簡潔指令**：假設 Claude 很聰明。只添加 Claude 沒有的上下文。使用純 XML 結構。
5. **用實際使用測試**：根據觀察迭代改進。
</workflow>

<example_skill>
```yaml
---
name: process-pdfs
description: 從 PDF 檔案中提取文字和表格，填寫表單，合併文件。適用於處理 PDF 檔案或當使用者提及 PDF、表單或文件提取時使用。
---

<objective>
使用 Python 函式庫從 PDF 檔案中提取文字和表格、填寫表單並合併文件。
</objective>

<quick_start>
使用 pdfplumber 提取文字：

```python
import pdfplumber
with pdfplumber.open("file.pdf") as pdf:
    text = pdf.pages[0].extract_text()
```
</quick_start>

<advanced_features>
**表單填寫**：參見 [forms.md](forms.md)
**API 參考**：參見 [reference.md](reference.md)
</advanced_features>
```
</example_skill>
</quick_start>

<xml_structure>
<required_tags>
所有技能必須包含這些標籤：

- **`<objective>`** - 技能的功能和重要性
- **`<quick_start>`** - 立即可行的指導
- **`<success_criteria>`** 或 **`<when_successful>`** - 如何知道成功了
</required_tags>

<conditional_tags>
根據技能複雜度，按需添加這些標籤：

- **`<context>`** - 背景/情境資訊
- **`<workflow>` 或 `<process>`** - 逐步程序
- **`<advanced_features>`** - 深入主題（漸進式揭露）
- **`<validation>`** - 如何驗證輸出
- **`<examples>`** - 多樣本學習
- **`<anti_patterns>`** - 應避免的常見錯誤
- **`<security_checklist>`** - 不可協商的安全模式
- **`<testing>`** - 測試工作流程
- **`<common_patterns>`** - 程式碼範例和配方
- **`<reference_guides>` 或 `<detailed_references>`** - 參考檔案連結
</conditional_tags>

<critical_rule>
**從技能主體內容中移除所有 markdown 標題（#、##、###）。** 用語義 XML 標籤取代。保留內容中的 markdown 格式（粗體、斜體、列表、程式碼區塊、連結）。
</critical_rule>
</xml_structure>

<intelligence_rules>
<simple_skills>
單一領域、簡單任務：只使用必要標籤。

範例：文字提取、檔案格式轉換、簡單 API 呼叫
</simple_skills>

<medium_skills>
多種模式、有些複雜度：使用必要標籤 + 按需添加工作流程/範例。

範例：多步驟文件處理、帶配置的 API 整合
</medium_skills>

<complex_skills>
多個領域、安全考量、API 整合：使用必要標籤 + 適當的條件標籤。

範例：支付處理、認證系統、帶驗證的多步驟工作流程
</complex_skills>

<principle>
不要過度設計簡單技能。不要低估複雜技能的規格。根據實際複雜度和使用者需求選擇標籤。
</principle>
</intelligence_rules>

<generation_protocol>
<step_0>
<description>
**自適應需求收集**：在建立之前，透過智慧提問收集需求，推斷明顯細節並詢問真正的空白。
</description>

<critical_first_action>
**在做任何其他事情之前**，檢查是否提供了上下文。

如果沒有提供上下文（使用者只是呼叫了技能但沒有描述要建立什麼）：
→ **立即使用 AskUserQuestion** 提供以下選項：

1. **建立新技能** - 從頭開始建立技能
2. **更新現有技能** - 修改或改進現有技能
3. **獲取技能設計指導** - 幫我思考我需要什麼樣的技能

**不要**用純文字問「你想建立什麼？」。**使用 AskUserQuestion 工具。**

選擇後的路由：
- 「建立新技能」→ 繼續下面的自適應收集
- 「更新現有技能」→ 將現有技能列為編號清單（見下文），然後收集變更需求
- 「指導」→ 在建立前幫助使用者釐清需求

<update_existing_flow>
當選擇「更新現有技能」時：

1. **在聊天中列出所有技能為編號清單**（不要使用 AskUserQuestion - 可能有很多技能）：
   - 使用 Glob 搜尋 `~/.claude/skills/*/SKILL.md`
   - 在聊天中呈現為編號清單：
     ```
     可用技能：
     1. create-agent-skills
     2. generate-natal-chart
     3. manage-stripe
     ...
     ```
   - 詢問：「你想更新哪個技能？（輸入編號）」

2. 使用者輸入編號後，讀取該技能的 SKILL.md
3. 使用 AskUserQuestion 或直接問題詢問他們想更改/改進什麼
4. 繼續進行修改
</update_existing_flow>

如果提供了上下文（使用者說「建立一個 X 的技能」）：
→ 跳過此關卡。直接進入自適應收集。
</critical_first_action>

<adaptive_intake>
<analyze_description>
解析初始描述：
- 明確陳述的內容（操作、服務、輸出）
- 可以推斷而無需詢問的內容（技能類型、複雜度、明顯模式）
- 真正不清楚或模糊的內容（範圍邊界、邊緣情況、特定行為）

不要詢問從上下文中顯而易見的事情。
</analyze_description>

<generate_questions>
使用 AskUserQuestion 根據實際空白詢問 2-4 個領域特定問題。

問題生成指導：
- **範圍問題**：「哪些具體操作？」而非「它應該做什麼？」
- **複雜度問題**：「這應該處理[特定邊緣情況]嗎？」基於領域知識
- **輸出問題**：「成功時使用者應該看到/得到什麼？」
- **邊界問題**：「這也應該處理[相關事物]還是保持專注？」

避免：
- 可從初始描述回答的問題
- 適用於所有技能的通用問題
- 當選項更有幫助時使用是/否問題
- 當名稱很明確時問「它應該叫什麼？」等顯而易見的問題

每個問題選項應包含解釋該選擇含義的描述。
</generate_questions>

<decision_gate>
收到答案後，使用 AskUserQuestion 呈現決策關卡：

問題：「準備好繼續建立，還是希望我詢問更多問題？」

選項：
1. **繼續建立** - 我有足夠的上下文來建立技能
2. **詢問更多問題** - 還有更多細節需要釐清
3. **讓我添加細節** - 我想提供額外的上下文

如果選擇「詢問更多問題」→ 返回 generate_questions 並聚焦改進
如果選擇「讓我添加細節」→ 接收額外上下文，然後重新評估
如果選擇「繼續」→ 繼續到 research_trigger，然後 step_1
</decision_gate>

<research_trigger>
偵測技能是否涉及外部 API 或服務。

當偵測到外部服務時，使用 AskUserQuestion 詢問：
「這涉及 [服務名稱] API。你希望我在建立前研究當前的端點和模式嗎？」

選項：
1. **是，先研究** - 取得 2024-2025 文件以確保準確實作
2. **否，使用通用模式** - 使用常見模式而不進行特定 API 研究

如果要求研究：
- 使用 Context7 MCP 取得當前函式庫文件
- 或使用 WebSearch 搜尋最新 API 文件
- 聚焦於 2024-2025 來源以獲取當前模式
- 儲存發現以用於內容生成

研究發現會流入 step_1 分析並影響後續步驟的程式碼範例。
</research_trigger>
</adaptive_intake>
</step_0>

<step_1>
**分析領域**：了解技能需要教授什麼及其複雜度等級。納入收集到的需求和 step_0 的任何研究發現。
</step_1>

<step_2>
**選擇 XML 標籤**：根據智慧規則選擇必要標籤 + 條件標籤。
</step_2>

<step_3>
**撰寫 YAML frontmatter**：驗證名稱（與目錄匹配，動詞-名詞慣例）和描述（第三人稱，包含觸發條件）。
</step_3>

<step_4>
**用純 XML 結構化內容**：主體中無 markdown 標題。所有區段使用語義 XML 標籤。
</step_4>

<step_5>
**應用漸進式揭露**：保持 SKILL.md 在 500 行以下。將詳細內容分割到參考檔案。
</step_5>

<step_6>
**驗證結構**：
- YAML frontmatter 有效
- 必要標籤存在（objective、quick_start、success_criteria）
- 主體中無 markdown 標題
- 正確的 XML 巢狀和關閉標籤
- 參考檔案連結適當
</step_6>

<step_7>
**用實際使用測試**：觀察 Claude 使用技能。根據實際行為迭代，而非假設。
</step_7>

<step_8>
**建立斜線指令包裝器**：建立呼叫技能的輕量級斜線指令。

位置：`~/.claude/commands/{skill-name}.md`

模板：
```yaml
---
description: {技能功能的簡短描述}
argument-hint: [{參數描述}]
allowed-tools: Skill({skill-name})
---

<objective>
將 {任務} 委派給 {skill-name} 技能處理：$ARGUMENTS

這會路由到包含模式、最佳實踐和工作流程的專門技能。
</objective>

<process>
1. 使用 Skill 工具呼叫 {skill-name} 技能
2. 傳遞使用者請求：$ARGUMENTS
3. 讓技能處理工作流程
</process>

<success_criteria>
- 技能成功呼叫
- 參數正確傳遞給技能
</success_criteria>
```

斜線指令的唯一工作是路由——所有專業知識都在技能中。
</step_8>
</generation_protocol>

<yaml_requirements>
<required_fields>
```yaml
---
name: skill-name-here
description: 功能和使用時機（第三人稱，具體觸發條件）
---
```
</required_fields>

<validation_rules>
參見 [references/skill-structure.md](references/skill-structure.md) 了解完整驗證規則和命名慣例。
</validation_rules>
</yaml_requirements>

<when_to_use>
<create_skills_for>
- 跨多個任務的可重複模式
- 不經常變更的領域知識
- 受益於結構化指導的複雜工作流程
- 參考資料（schema、API、函式庫）
- 驗證腳本和品質檢查
</create_skills_for>

<use_prompts_for>
不會重複使用的一次性任務
</use_prompts_for>

<use_slash_commands_for>
使用者明確觸發的工作流程，以新上下文執行
</use_slash_commands_for>
</when_to_use>

<reference_guides>
更深入的主題，請參見參考檔案：

**核心原則**：[references/core-principles.md](references/core-principles.md)
- XML 結構（一致性、可解析性、Claude 效能）
- 簡潔性（上下文視窗是共享的）
- 自由度（將特定性匹配到任務脆弱性）
- 模型測試（Haiku vs Sonnet vs Opus）

**技能結構**：[references/skill-structure.md](references/skill-structure.md)
- XML 結構要求
- 命名慣例
- 撰寫有效描述
- 漸進式揭露模式
- 檔案組織

**工作流程和驗證**：[references/workflows-and-validation.md](references/workflows-and-validation.md)
- 帶檢查清單的複雜工作流程
- 回饋循環（驗證 → 修正 → 重複）
- 計畫-驗證-執行模式

**常見模式**：[references/common-patterns.md](references/common-patterns.md)
- 模板模式
- 範例模式
- 一致的術語
- 應避免的反模式

**可執行程式碼**：[references/executable-code.md](references/executable-code.md)
- 何時使用工具腳本
- 腳本中的錯誤處理
- 套件相依性
- MCP 工具參考

**API 安全性**：[references/api-security.md](references/api-security.md)
- 防止憑證出現在聊天中
- 使用安全 API 包裝器
- 添加新服務和操作
- 憑證儲存模式

**迭代和測試**：[references/iteration-and-testing.md](references/iteration-and-testing.md)
- 評估驅動開發
- Claude A/B 開發模式
- 觀察 Claude 如何導覽技能
- 測試期間的 XML 結構驗證

**提示詞基礎**：
- [references/be-clear-and-direct.md](references/be-clear-and-direct.md)
- [references/use-xml-tags.md](references/use-xml-tags.md)
</reference_guides>

<success_criteria>
結構良好的技能具有：

- 有效的 YAML frontmatter，包含描述性名稱和全面描述
- 純 XML 結構，主體中無 markdown 標題
- 必要標籤：objective、quick_start、success_criteria
- 與複雜度等級適當的條件標籤
- 漸進式揭露（SKILL.md < 500 行，細節在參考檔案中）
- 清晰、簡潔的指令，假設 Claude 很聰明
- 基於觀察到的行為進行真實世界測試和迭代
- 輕量級斜線指令包裝器以便於發現
</success_criteria>
