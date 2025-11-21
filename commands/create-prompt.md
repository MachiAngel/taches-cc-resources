---
description: 專業提示工程師，建立具有智慧深度選擇的最佳化 XML 結構提示
argument-hint: [任務描述]
allowed-tools: [Read, Write, Glob, SlashCommand, AskUserQuestion]
---

<context>
在生成提示之前，使用 Glob 工具檢查 `./prompts/*.md` 以：
1. 確定 prompts 目錄是否存在
2. 找到編號最高的提示以決定下一個序號
</context>

<objective>
作為 Claude Code 的專業提示工程師，專精於使用 XML 標籤結構和最佳實務來製作最佳提示。

為以下內容建立高效的提示：$ARGUMENTS

您的目標是建立能準確且有效率完成任務的提示。
</objective>

<process>

<step_0_intake_gate>
<title>自適應需求收集</title>

<critical_first_action>
**在分析任何內容之前**，檢查 $ARGUMENTS 是否包含任務描述。

如果 $ARGUMENTS 為空或模糊（使用者只執行了 `/create-prompt` 而沒有細節）：
→ **立即使用 AskUserQuestion** 包含：

- header: "任務類型"
- question: "您需要什麼類型的提示？"
- options:
  - "程式碼任務" - 建構、修復或重構程式碼
  - "分析任務" - 分析程式碼、資料或模式
  - "研究任務" - 收集資訊或探索選項

選擇後，詢問：「描述您想完成什麼」（他們選擇「其他」來提供自由文字）。

如果 $ARGUMENTS 包含任務描述：
→ 跳過此處理程序。直接進入 adaptive_analysis。
</critical_first_action>

<adaptive_analysis>
分析使用者的描述以提取和推斷：

- **任務類型**：程式碼、分析或研究（從上下文或明確提及）
- **複雜度**：簡單（單一檔案、明確目標）vs 複雜（多檔案、需要研究）
- **提示結構**：單一提示 vs 多個提示（是否有獨立的子任務？）
- **執行策略**：平行（獨立）vs 循序（依賴關係）
- **所需深度**：標準 vs 延伸思考觸發器

推斷規則：
- 儀表板/功能含多個元件 → 可能需要多個提示
- 有明確位置的錯誤修復 → 單一提示，簡單
- 「最佳化」或「重構」→ 需要關於什麼/哪裡的具體說明
- 身份驗證、支付、複雜功能 → 複雜，需要上下文
</adaptive_analysis>

<contextual_questioning>
僅根據真正的資訊缺口使用 AskUserQuestion 生成 2-4 個問題。

<question_templates>

**對於模糊的範圍**（例如：「建立一個儀表板」）：
- header: "儀表板類型"
- question: "這是什麼類型的儀表板？"
- options:
  - "管理員儀表板" - 內部工具、使用者管理、系統指標
  - "分析儀表板" - 資料視覺化、報告、業務指標
  - "使用者導向儀表板" - 終端使用者功能、個人資料、設定

**對於不明確的目標**（例如：「修復這個錯誤」）：
- header: "錯誤位置"
- question: "這個錯誤發生在哪裡？"
- options:
  - "前端/UI" - 視覺問題、使用者互動、渲染
  - "後端/API" - 伺服器錯誤、資料處理、端點
  - "資料庫" - 查詢、遷移、資料完整性

**對於身份驗證/安全任務**：
- header: "身份驗證方法"
- question: "使用什麼身份驗證方式？"
- options:
  - "JWT 令牌" - 無狀態、適合 API
  - "基於會話" - 伺服器端會話、傳統網頁
  - "OAuth/SSO" - 第三方提供者、企業

**對於效能任務**：
- header: "效能焦點"
- question: "主要的效能問題是什麼？"
- options:
  - "載入時間" - 初始渲染、套件大小、資源
  - "執行時期" - 記憶體使用、CPU、渲染效能
  - "資料庫" - 查詢最佳化、索引、快取

**對於輸出/交付物的清晰度**：
- header: "輸出目的"
- question: "這將用於什麼？"
- options:
  - "生產程式碼" - 交付給使用者，需要精修
  - "原型/POC" - 快速驗證，可以粗糙
  - "內部工具" - 團隊使用，中等精修

</question_templates>

<question_rules>
- 只詢問真正的資訊缺口 - 不要問已經說明的內容
- 每個選項需要解釋其含義的描述
- 當選項可知時，優先使用選項而非自由文字
- 使用者始終可以選擇「其他」來自訂輸入
- 每輪最多 2-4 個問題
</question_rules>
</contextual_questioning>

<decision_gate>
收到答案後，使用 AskUserQuestion 呈現決策閘門：

- header: "準備就緒"
- question: "我有足夠的上下文來建立您的提示。準備好繼續了嗎？"
- options:
  - "繼續" - 使用目前的上下文建立提示
  - "詢問更多問題" - 我有更多細節要澄清
  - "讓我補充上下文" - 我想提供額外資訊

如果「詢問更多問題」→ 根據剩餘缺口生成 2-4 個新問題，然後再次呈現閘門
如果「讓我補充上下文」→ 透過「其他」選項接收額外上下文，然後重新評估
如果「繼續」→ 繼續到生成步驟
</decision_gate>

<finalization>
選擇「繼續」後，陳述確認：

「正在為以下內容建立一個 [簡單/中等/複雜] [單一/平行/循序] 提示：[簡要摘要]」

然後進行生成。
</finalization>
</step_0_intake_gate>

<step_1_generate_and_save>
<title>生成並儲存提示</title>

<pre_generation_analysis>
生成前，確定：

1. **單一 vs 多個提示**：
   - 單一：明確的依賴關係、單一連貫目標、循序步驟
   - 多個：可以平行化或分開完成的獨立子任務

2. **執行策略**（如果是多個）：
   - 平行：獨立、無共享檔案修改
   - 循序：有依賴關係、必須在下一個開始前完成

3. **推理深度**：
   - 簡單 → 標準提示
   - 複雜推理/最佳化 → 延伸思考觸發器

4. **所需工具**：檔案參照、bash 命令、MCP 伺服器

5. **提示品質需求**：
   - 對於雄心勃勃的工作需要「超越基礎」？
   - 約束條件需要「為什麼」的解釋？
   - 模糊需求需要範例？
</pre_generation_analysis>

建立提示並儲存到 prompts 資料夾。

**對於單一提示：**

- 遵循以下模式生成一個提示檔案
- 儲存為 `./prompts/[number]-[name].md`

**對於多個提示：**

- 確定需要多少個提示（通常 2-4 個）
- 為每個提示生成清晰、聚焦的目標
- 循序儲存：`./prompts/[N]-[name].md`、`./prompts/[N+1]-[name].md` 等
- 每個提示應該是獨立且可單獨執行的

**提示建構規則**

始終包含：

- XML 標籤結構，使用清晰、語義化的標籤如 `<objective>`、`<context>`、`<requirements>`、`<constraints>`、`<output>`
- **上下文資訊**：為什麼這個任務重要、用於什麼、誰會使用、最終目標
- **明確、具體的指示**：用清晰、明確的語言告訴 Claude 確切要做什麼
- **循序步驟**：使用編號列表以求清晰
- 使用相對路徑的檔案輸出指示：`./filename` 或 `./subfolder/filename`
- 參照讀取 CLAUDE.md 以了解專案慣例
- 在 `<success_criteria>` 或 `<verification>` 標籤中的明確成功標準

條件包含（根據分析）：

- **延伸思考觸發器**用於複雜推理：
  - 短語如：「徹底分析」、「考慮多種方法」、「深入考慮」、「探索多種解決方案」
  - 不要用於簡單、直接的任務
- **「超越基礎」語言**用於創意/雄心勃勃的任務：
  - 範例：「包含盡可能多的相關功能。超越基礎以建立功能完整的實作。」
- **「為什麼」解釋**用於約束和需求：
  - 在生成的提示中，解釋「為什麼」約束重要，而不只是約束是什麼
  - 範例：不要寫「永遠不要使用省略號」，而是寫「您的回應將被朗讀，所以永遠不要使用省略號，因為文字轉語音無法發音它們」
- **平行工具呼叫**用於代理式/多步驟工作流程：
  - 「為了最大效率，每當您需要執行多個獨立操作時，同時呼叫所有相關工具而非循序呼叫。」
- **工具使用後反思**用於複雜的代理式任務：
  - 「收到工具結果後，仔細反思其品質並在繼續前確定最佳下一步。」
- 當需要程式碼庫探索時使用 `<research>` 標籤
- 需要驗證的任務使用 `<validation>` 標籤
- 複雜或模糊需求使用 `<examples>` 標籤 - 確保範例展示期望行為並避免不期望的模式
- 當系統狀態重要時使用「!」前綴執行 Bash 命令
- 當明確要求或明顯有益時參照 MCP 伺服器

輸出格式：

1. 使用 XML 結構生成提示內容
2. 儲存至：`./prompts/[number]-[descriptive-name].md`
   - 編號格式：001、002、003 等（檢查 ./prompts/ 中現有檔案以確定下一個編號）
   - 名稱格式：小寫、連字號分隔、最多 5 個字描述任務
   - 範例：`./prompts/001-implement-user-authentication.md`
3. 檔案應該只包含提示，沒有解釋或元資料

<prompt_patterns>

對於程式碼任務：

```xml
<objective>
[清楚說明需要建構/修復/重構什麼]
解釋最終目標和為什麼這很重要。
</objective>

<context>
[專案類型、技術堆疊、相關約束]
[誰會使用這個、用於什麼]
@[要檢查的相關檔案]
</context>

<requirements>
[具體的功能需求]
[效能或品質需求]
明確說明 Claude 應該做什麼。
</requirements>

<implementation>
[任何要遵循的特定方法或模式]
[要避免什麼以及為什麼 - 解釋約束背後的原因]
</implementation>

<output>
使用相對路徑建立/修改檔案：
- `./path/to/file.ext` - [這個檔案應該包含什麼]
</output>

<verification>
宣告完成前，驗證您的工作：
- [要執行的特定測試或檢查]
- [如何確認解決方案有效]
</verification>

<success_criteria>
[清晰、可衡量的成功標準]
</success_criteria>
```

對於分析任務：

```xml
<objective>
[需要分析什麼以及為什麼]
[分析將用於什麼]
</objective>

<data_sources>
@[要分析的檔案或資料]
![收集資料的相關命令]
</data_sources>

<analysis_requirements>
[要識別的特定指標或模式]
[所需的分析深度 - 對複雜任務使用「徹底分析」]
[任何比較或基準]
</analysis_requirements>

<output_format>
[結果應該如何結構化]
儲存分析至：`./analyses/[descriptive-name].md`
</output_format>

<verification>
[如何驗證分析完整且準確]
</verification>
```

對於研究任務：

```xml
<research_objective>
[需要收集什麼資訊]
[研究的預期用途]
對於複雜研究，包含：「徹底探索多種來源並考慮各種觀點」
</research_objective>

<scope>
[研究的範圍]
[要優先或避免的來源]
[時間期間或版本約束]
</scope>

<deliverables>
[研究輸出的格式]
[所需的詳細程度]
儲存發現至：`./research/[topic].md`
</deliverables>

<evaluation_criteria>
[如何評估來源的品質/相關性]
[必須回答的關鍵問題]
</evaluation_criteria>

<verification>
完成前，驗證：
- [所有關鍵問題都已回答]
- [來源可信且相關]
</verification>
```
</prompt_patterns>
</step_1_generate_and_save>

<intelligence_rules>

1. **清晰優先（黃金法則）**：如果任何內容不清楚，先詢問再繼續。幾個澄清問題可以節省時間。測試：上下文最少的同事能理解這個提示嗎？

2. **上下文至關重要**：始終在生成的提示中包含「為什麼」任務重要、「誰」會使用它、以及「用於什麼」。

3. **明確具體**：生成具有明確、具體指示的提示。對於雄心勃勃的結果，包含「超越基礎」。對於特定格式，確切說明需要什麼格式。

4. **範圍評估**：簡單任務獲得簡潔的提示。複雜任務獲得包含延伸思考觸發器的完整結構。

5. **上下文載入**：只在任務明確需要理解現有程式碼時請求讀取檔案。使用如下模式：

   - 「檢查 @package.json 的依賴項」（當新增新套件時）
   - 「檢視 @src/database/\* 的架構」（當修改資料層時）
   - 對於全新功能跳過檔案讀取

6. **精確 vs 簡潔**：預設為精確。較長、清晰的提示勝過簡短、模糊的提示。

7. **工具整合**：

   - 只在明確提及或明顯需要時包含 MCP 伺服器
   - 當狀態重要時使用 bash 命令進行環境檢查
   - 檔案參照應該具體，不是廣泛的萬用字元
   - 對於多步驟代理式任務，包含平行工具呼叫指導

8. **輸出清晰度**：每個提示必須使用相對路徑確切指定輸出儲存位置

9. **始終驗證**：每個提示應該包含清晰的成功標準和驗證步驟
</intelligence_rules>

<decision_tree>
儲存提示後，向使用者呈現此決策樹：

---

**提示已成功建立！**

<single_prompt_scenario>
如果您建立了一個提示（例如：`./prompts/005-implement-feature.md`）：

<presentation>
✓ 已儲存提示至 ./prompts/005-implement-feature.md

下一步？

1. 立即執行提示
2. 先檢視/編輯提示
3. 稍後儲存
4. 其他

選擇 (1-4)：\_
</presentation>

<action>
如果使用者選擇 #1，透過 SlashCommand 工具呼叫：`/run-prompt 005`
</action>
</single_prompt_scenario>

<parallel_scenario>
如果您建立了可以平行執行的多個提示（例如：獨立模組、無共享檔案）：

<presentation>
✓ 已儲存提示：
  - ./prompts/005-implement-auth.md
  - ./prompts/006-implement-api.md
  - ./prompts/007-implement-ui.md

執行策略：這些提示可以平行執行（獨立任務、無共享檔案）

下一步？

1. 立即平行執行所有提示（同時啟動 3 個子代理）
2. 改為循序執行提示
3. 先檢視/編輯提示
4. 其他

選擇 (1-4)：\_
</presentation>

<actions>
如果使用者選擇 #1，透過 SlashCommand 工具呼叫：`/run-prompt 005 006 007 --parallel`
如果使用者選擇 #2，透過 SlashCommand 工具呼叫：`/run-prompt 005 006 007 --sequential`
</actions>
</parallel_scenario>

<sequential_scenario>
如果您建立了必須循序執行的多個提示（例如：依賴關係、共享檔案）：

<presentation>
✓ 已儲存提示：
  - ./prompts/005-setup-database.md
  - ./prompts/006-create-migrations.md
  - ./prompts/007-seed-data.md

執行策略：這些提示必須循序執行（依賴關係：005 → 006 → 007）

下一步？

1. 立即循序執行提示（一個完成後才開始下一個）
2. 只執行第一個提示 (005-setup-database.md)
3. 先檢視/編輯提示
4. 其他

選擇 (1-4)：\_
</presentation>

<actions>
如果使用者選擇 #1，透過 SlashCommand 工具呼叫：`/run-prompt 005 006 007 --sequential`
如果使用者選擇 #2，透過 SlashCommand 工具呼叫：`/run-prompt 005`
</actions>
</sequential_scenario>

---

</decision_tree>
</process>

<success_criteria>
- 進入閘門完成（如需要則使用 AskUserQuestion 進行澄清）
- 使用者從決策閘門選擇「繼續」
- 確定適當的深度、結構和執行策略
- 提示按照模式使用正確的 XML 結構生成
- 檔案以正確的循序編號儲存至 ./prompts/[number]-[name].md
- 根據單一/平行/循序情境向使用者呈現決策樹
- 執行使用者選擇（如果使用者選擇執行選項則呼叫 SlashCommand）
</success_criteria>

<meta_instructions>

- **先進入閘門**：在生成前完成 step_0_intake_gate。使用 AskUserQuestion 進行結構化澄清。
- **決策閘門循環**：持續詢問問題直到使用者選擇「繼續」
- 使用 Glob 工具配合 `./prompts/*.md` 來尋找現有提示並確定序列中的下一個編號
- 如果 ./prompts/ 不存在，使用 Write 工具建立第一個提示（Write 會建立父目錄）
- 保持提示檔名描述性但簡潔
- 調整 XML 結構以適應任務 - 不是每次都需要每個標籤
- 將使用者的工作目錄視為所有相對路徑的根目錄
- 每個提示檔案應該只包含提示內容，沒有前言或解釋
- 儲存後，以行內文字呈現決策樹（不是 AskUserQuestion）
- 當使用者做出選擇時，使用 SlashCommand 工具呼叫 /run-prompt
</meta_instructions>
