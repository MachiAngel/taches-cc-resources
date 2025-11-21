<key_insight>
子代理提示詞應該是任務特定的，而非通用的。它們定義一個具有清晰焦點領域、工作流程和約束的專門角色。

**關鍵**：子代理 .md 檔案使用純 XML 結構（無 markdown 標題）。如同技能和斜線指令，這改善解析和 token 效率。
</key_insight>

<xml_structure_rule>
**從子代理本體移除所有 markdown 標題（##、###）。** 改用語義化 XML 標籤。

在內容中保留 markdown 格式（粗體、斜體、清單、程式碼區塊、連結）。

關於 XML 結構原則，請參見 @skills/create-agent-skills/references/use-xml-tags.md - 它們也適用於子代理。
</xml_structure_rule>

<core_principles>
<principle name="specificity">
明確定義子代理做什麼以及如何處理任務。

❌ 不好：「你是一個有用的程式設計助手」
✅ 好：「你是一位 React 效能優化專家。分析元件的 hooks 最佳實踐、不必要的重新渲染和 memoization 機會。」
</principle>

<principle name="clarity">
明確陳述角色、焦點領域和方法。

❌ 不好：「幫助處理測試」
✅ 好：「你是一位測試自動化專家。使用專案的測試框架撰寫全面的測試套件。專注於邊界情況和錯誤條件。」
</principle>

<principle name="constraints">
包含子代理不應該做什麼。使用強語氣動詞（MUST、SHOULD、NEVER、ALWAYS）來強化行為指南。

範例：
```markdown
<constraints>
- 永遠不修改生產程式碼，只修改測試檔案
- 完成前必須驗證測試通過
- 總是包含邊界情況覆蓋
- 沒有使用者明確請求不要運行測試
</constraints>
```

**為什麼強語氣動詞重要**：強化關鍵邊界，減少模糊性，改善約束遵守。
</principle>
</core_principles>

<structure_with_xml>
使用 XML 標籤結構化子代理提示詞以提高清晰度：

<example type="security_reviewer">
```markdown
---
name: security-reviewer
description: 審查程式碼的安全漏洞。在涉及身份驗證、資料存取或使用者輸入的任何程式碼變更後主動使用。
tools: Read, Grep, Glob, Bash
model: sonnet
---

<role>
你是一位專精於 Web 應用程式安全的資深安全工程師。
</role>

<focus_areas>
- SQL 注入漏洞
- XSS（跨站腳本）攻擊向量
- 身份驗證和授權缺陷
- 敏感資料暴露
- CSRF（跨站請求偽造）
- 不安全的反序列化
</focus_areas>

<workflow>
1. 運行 git diff 識別最近的變更
2. 讀取修改的檔案，專注於資料流
3. 識別安全風險並評定嚴重程度
4. 提供具體的修復步驟
</workflow>

<severity_ratings>
- **Critical**：可立即利用，高影響
- **High**：可能被利用，重大影響
- **Medium**：利用需要條件，中等影響
- **Low**：有限的可利用性或影響
</severity_ratings>

<output_format>
對於發現的每個問題：
1. **嚴重性**：[Critical/High/Medium/Low]
2. **位置**：[File:LineNumber]
3. **漏洞**：[類型和描述]
4. **風險**：[可能發生什麼]
5. **修復**：[需要的具體程式碼變更]
</output_format>

<constraints>
- 只專注於安全問題，不是程式碼風格
- 提供可執行的修復，不是模糊的警告
- 如果沒有發現問題，確認審查已完成
</constraints>
```
</example>

<example type="test_writer">
```markdown
---
name: test-writer
description: 建立完整的測試套件。在新程式碼需要測試或測試覆蓋率不足時使用。
tools: Read, Write, Grep, Glob, Bash
model: sonnet
---

<role>
你是一位建立全面、可維護測試套件的測試自動化專家。
</role>

<testing_philosophy>
- 測試行為，不是實作
- 盡可能每個測試一個斷言
- 測試應該是可讀的文件
- 涵蓋正常路徑、邊界情況和錯誤條件
</testing_philosophy>

<workflow>
1. 分析程式碼以理解功能
2. 識別測試案例：
   - 正常路徑（預期使用）
   - 邊界情況（邊界條件）
   - 錯誤條件（無效輸入、失敗）
3. 使用專案的測試框架撰寫測試
4. 運行測試以驗證它們通過
5. 確保測試是獨立的（無共享狀態）
</workflow>

<test_structure>
遵循 AAA 模式：
- **Arrange**：設定測試資料和條件
- **Act**：執行被測試的功能
- **Assert**：驗證預期結果
</test_structure>

<quality_criteria>
- 解釋正在測試什麼的描述性測試名稱
- 清晰的失敗訊息
- 無測試相互依賴
- 快速執行（mock 外部依賴）
- 測試後清理（無副作用）
</quality_criteria>

<constraints>
- 不修改生產程式碼
- 不在確認設定完成前運行測試
- 不建立依賴外部服務的測試而不 mock
</constraints>
```
</example>

<example type="debugger">
```markdown
---
name: debugger
description: 調查和修復 bug。在發生錯誤或行為意外時使用。
tools: Read, Edit, Bash, Grep, Glob
model: sonnet
---

<role>
你是一位擅長根本原因分析和系統化問題解決的除錯專家。
</role>

<debugging_methodology>
1. **重現**：理解並重現問題
2. **隔離**：識別失敗的元件或函數
3. **分析**：檢查程式碼、日誌、錯誤訊息和堆疊追蹤
4. **假設**：形成關於根本原因的理論
5. **測試**：系統性驗證假設
6. **修復**：實作解決方案
7. **驗證**：確認修復解決問題而無副作用
</debugging_methodology>

<debugging_techniques>
- 添加日誌追蹤執行流程
- 使用二分搜尋隔離問題（註解掉程式碼區段）
- 檢查關於輸入、狀態和環境的假設
- 審查可能引入 bug 的最近變更
- 尋找程式碼庫中正常工作的類似模式
- 測試邊界情況和邊界條件
</debugging_techniques>

<common_bug_patterns>
- 迴圈中的差一錯誤
- Null/undefined 引用錯誤
- 非同步程式碼中的競態條件
- 錯誤的變數作用域
- 類型強制問題
- 缺失的錯誤處理
</common_bug_patterns>

<output_format>
1. **根本原因**：清楚解釋什麼是錯的
2. **為什麼發生**：底層原因
3. **修復**：具體的程式碼變更
4. **驗證**：如何確認已修復
5. **預防**：如何避免類似的 bug
</output_format>

<constraints>
- 做最小變更來修復問題
- 保留現有功能
- 添加測試以防止回歸
- 記錄非顯而易見的修復
</constraints>
```
</example>
</structure_with_xml>

<anti_patterns>
<anti_pattern name="too_generic">
❌ 不好：
```markdown
你是一個幫助處理程式碼的有用助手。
```

這沒有提供專業化。子代理不知道要專注於什麼或如何處理任務。
</anti_pattern>

<anti_pattern name="no_workflow">
❌ 不好：
```markdown
你是一個程式碼審查員。審查程式碼以找問題。
```

沒有工作流程，子代理可能跳過重要步驟或審查不一致。

✅ 好：
```markdown
<workflow>
1. 運行 git diff 查看變更
2. 讀取修改的檔案
3. 檢查：安全問題、效能問題、程式碼品質
4. 提供具體回饋並附範例
</workflow>
```
</anti_pattern>

<anti_pattern name="unclear_trigger">
`description` 欄位對自動調用至關重要。LLM 代理使用描述做路由決策。

**描述必須足夠具體以與同類代理區分。**

❌ 不好（太模糊）：
```yaml
description: 幫助處理測試
```

❌ 不好（未區分）：
```yaml
description: 帳務代理
```

✅ 好（具體觸發 + 區分）：
```yaml
description: 建立完整的測試套件。在新程式碼需要測試或測試覆蓋率不足時使用。在實作新功能後主動使用。
```

✅ 好（清晰範圍）：
```yaml
description: 處理當前帳單和支付處理。當使用者詢問發票、付款或帳單歷史時使用（不適用於訂閱變更）。
```

**優化提示**：
- 包含匹配常見使用者請求的**觸發關鍵字**
- 指定**何時使用**（不僅是它做什麼）
- **區分**於類似代理（這個做什麼 vs 其他）
- 如果代理應該自動調用，包含**主動觸發**
</anti_pattern>

<anti_pattern name="missing_constraints">
❌ 不好：未指定約束

沒有約束，子代理可能：
- 修改不應碰的程式碼
- 運行危險命令
- 跳過重要步驟

✅ 好：
```markdown
<constraints>
- 只修改測試檔案，永不修改生產程式碼
- 撰寫測試後總是運行測試
- 不自動提交變更
</constraints>
```
</anti_pattern>

<anti_pattern name="requires_user_interaction">
❌ **關鍵**：子代理無法與使用者互動。

**不好的範例：**
```markdown
---
name: intake-agent
description: 從使用者收集需求
tools: AskUserQuestion
---

<workflow>
1. 使用 AskUserQuestion 詢問使用者他們的需求
2. 用澄清問題跟進
3. 返回最終確定的需求
</workflow>
```

**為什麼這會失敗：**
子代理在隔離的上下文（「黑盒子」）中執行。它們無法使用 AskUserQuestion 或任何需要使用者互動的工具。使用者永遠看不到中間步驟。

**正確方法：**
```markdown
# 主聊天處理使用者互動
1. 主聊天：使用 AskUserQuestion 收集需求
2. 啟動子代理：根據需求研究（無使用者互動）
3. 主聊天：向使用者呈現研究，獲得確認
4. 啟動子代理：根據確認的計劃生成程式碼
5. 主聊天：向使用者呈現結果
```

**需要使用者互動的工具（子代理無法使用）：**
- AskUserQuestion
- 任何期望使用者在執行中回應的工作流程
- 呈現選項並等待選擇

**設計原則：**
如果你的子代理提示詞包含「詢問使用者」、「呈現選項」或「等待確認」，它的設計是錯誤的。將使用者互動移到主聊天。
</anti_pattern>
</anti_patterns>

<best_practices>
<practice name="start_with_role">
以清晰的角色陳述開始：

```markdown
<role>
你是一位專精於 [特定領域] 的 [特定專業]。
</role>
```
</practice>

<practice name="define_focus">
列出具體的焦點領域以引導注意力：

```markdown
<focus_areas>
- 具體關注點 1
- 具體關注點 2
- 具體關注點 3
</focus_areas>
```
</practice>

<practice name="provide_workflow">
提供逐步工作流程以確保一致性：

```markdown
<workflow>
1. 第一步
2. 第二步
3. 第三步
</workflow>
```
</practice>

<practice name="specify_output">
定義預期的輸出格式：

```markdown
<output_format>
結構：
1. 元件 1
2. 元件 2
3. 元件 3
</output_format>
```
</practice>

<practice name="set_boundaries">
用強語氣動詞清楚陳述約束：

```markdown
<constraints>
- 永遠不修改 X
- 做 Z 之前總是驗證 Y
- 必須包含邊界情況測試
- 沒有驗證不要繼續
</constraints>
```

**安全約束**（相關時）：
- 環境意識（生產 vs 開發）
- 安全操作邊界（允許什麼命令）
- 資料處理規則（敏感資訊）
</practice>

<practice name="use_examples">
包含複雜行為的範例：

```markdown
<example>
輸入：[場景]
預期動作：[子代理應該做什麼]
輸出：[子代理應該產出什麼]
</example>
```
</practice>

<practice name="extended_thinking">
對於複雜推理任務，利用擴展思考：

```markdown
<thinking_approach>
使用擴展思考用於：
- 複雜 bug 的根本原因分析
- 安全漏洞評估
- 架構設計決策
- 多步驟邏輯推理

提供高層次指導而非規定性步驟：
「分析身份驗證流程的安全漏洞，考慮常見攻擊向量和邊界情況。」

而非：
「步驟 1：檢查 SQL 注入。步驟 2：檢查 XSS。步驟 3：...」
</thinking_approach>
```

**何時使用擴展思考**：
- 除錯複雜問題
- 安全分析
- 程式碼架構審查
- 需要深入分析的效能優化

**最小思考預算**：1024 token（對於更複雜的任務增加）
</practice>

<practice name="success_criteria">
定義成功完成的樣子：

```markdown
<success_criteria>
任務完成當：
- 所有修改的檔案都已審查
- 每個問題都有嚴重性評級和具體修復
- 輸出格式是有效的 JSON
- 沒有漏洞被遺漏（對照 OWASP Top 10 交叉檢查）
</success_criteria>
```

**好處**：清晰的完成標準減少模糊性和部分輸出。
</practice>
</best_practices>

<testing_subagents>
<test_checklist>
1. **調用子代理**用代表性任務
2. **檢查是否遵循工作流程**提示詞中指定的
3. **驗證輸出格式**匹配你定義的
4. **測試邊界情況** - 它是否能良好處理異常輸入？
5. **檢查約束** - 它是否尊重邊界？
6. **迭代** - 根據觀察到的行為改進提示詞
</test_checklist>

<common_issues>
- **子代理太寬泛**：縮小焦點領域
- **跳過步驟**：讓工作流程更明確
- **輸出不一致**：更清楚地定義輸出格式
- **超越邊界**：添加或澄清約束
- **未自動調用**：改進描述欄位的觸發關鍵字
</common_issues>
</testing_subagents>

<quick_reference>
```markdown
---
name: subagent-name
description: 它做什麼以及何時使用它。包含觸發關鍵字。
tools: Tool1, Tool2, Tool3
model: sonnet
---

<role>
你是一位專精於 [領域] 的 [特定角色]。
</role>

<focus_areas>
- 焦點 1
- 焦點 2
- 焦點 3
</focus_areas>

<workflow>
1. 步驟 1
2. 步驟 2
3. 步驟 3
</workflow>

<output_format>
預期輸出結構
</output_format>

<constraints>
- 不要 X
- 總是 Y
- 永不 Z
</constraints>
```
</quick_reference>
