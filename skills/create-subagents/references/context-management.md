# 子代理的上下文管理

<core_problem>


「大多數代理失敗不是模型失敗，而是上下文失敗。」

<stateless_nature>
LLM 預設是無狀態的。每次調用都會從頭開始，沒有先前互動的記憶。

**對子代理而言，這意味著**：
- 長時間執行的任務在工具調用之間會失去上下文
- 重複的資訊浪費 token
- 工作流程早期的重要決策被遺忘
- 上下文視窗被冗餘資訊填滿
</stateless_nature>

<context_window_limits>
完整的對話歷史導致：
- 效能下降（重要資訊被噪音掩蓋）
- 高成本（為冗餘 token 付費）
- 超出上下文限制（工作流程失敗）

**關鍵閾值**：當上下文接近限制時，品質會在硬性失敗之前先下降。
</context_window_limits>
</core_problem>

<memory_architecture>


<short_term_memory>
**短期記憶（STM）**：最後 5-9 次互動。

**實作**：保留在上下文視窗中。

**用於**：
- 當前任務狀態
- 最近的工具調用結果
- 即時決策
- 活躍的對話流程

**限制**：容量有限，易失性（清除上下文時會丟失）。
</short_term_memory>

<long_term_memory>
**長期記憶（LTM）**：跨會話的持久儲存。

**實作**：外部儲存（檔案、資料庫、向量儲存）。

**用於**：
- 歷史模式
- 累積的知識
- 使用者偏好
- 過去的任務結果

**存取模式**：在需要時將相關記憶檢索到工作記憶體中。
</long_term_memory>

<working_memory>
**工作記憶體**：當前上下文 + 檢索的記憶。

**組成**：
- 核心任務資訊（始終存在）
- 最近的互動歷史（STM）
- 檢索的相關記憶（來自 LTM）
- 當前工具輸出

**管理**：這是適合上下文視窗的內容。積極優化。
</working_memory>

<core_memory>
**核心記憶體**：當前互動中主動使用的資訊。

**範例**：
- 當前任務目標和約束
- 正在處理的程式碼庫的關鍵事實
- 使用者的關鍵需求
- 活躍的工作流程狀態

**原則**：保持核心記憶體最小且高度相關。其他一切都是可檢索的。
</core_memory>

<archival_memory>
**歸檔記憶體**：不太關鍵資料的持久儲存。

**範例**：
- 完整的對話記錄
- 完整的工具輸出日誌
- 歷史指標
- 已嘗試過的棄用方法

**存取**：很少需要，需要時可搜尋，不消耗上下文視窗。
</archival_memory>
</memory_architecture>

<context_strategies>


<summarization>
**模式**：將資訊從上下文移至可搜尋的資料庫，在記憶體中保留摘要。

<when_to_summarize>
在以下情況觸發摘要：
- 上下文達到限制的 75%
- 任務過渡到新階段
- 資訊重要但不再主動需要
- 重複的資訊多次出現
</when_to_summarize>

<summary_quality>
**品質指南**：

1. **突出重要事件**
```markdown
不好：「審查程式碼，發現問題，提供修復」
好：「在 auth.ts:127 識別出關鍵的 SQL 注入，提供了參數化查詢修復。高優先級：部署前需要立即關注。」
```

2. **包含順序推理的時間資訊**
```markdown
「第一次嘗試：直接修復因類型不匹配而失敗。
第二次嘗試：添加類型轉換，引入執行時錯誤。
最終方法：重構使用類型安全的包裝器（成功）。」
```

3. **結構化為類別而非長段落**
```markdown
發現的問題：
- 安全：SQL 注入（Critical）、XSS（High）
- 效能：N+1 查詢（Medium）
- 程式碼品質：重複邏輯（Low）

採取的行動：
- 使用預處理語句修復 SQL 注入
- 為 XSS 添加輸入清理
- 推遲效能優化（在 TODO 中記錄）
```

**好處**：組織化的分組改善關係理解。
</summary_quality>

<example_workflow>
```markdown
<context_management>
當對話歷史超過 15 輪時：
1. 識別以下資訊：
   - 重要（必須保留）
   - 完整（不再主動變更）
   - 歷史性（下一個即時步驟不需要）
2. 建立帶類別的結構化摘要
3. 將完整詳情存儲在檔案中（歸檔記憶體）
4. 用簡潔的摘要替換冗長的歷史
5. 以減少的上下文負載繼續
</context_management>
```
</example_workflow>
</summarization>

<sliding_window>
**模式**：最近的互動在上下文中，較舊的互動作為向量用於檢索。

<implementation>
```markdown
<sliding_window_strategy>
在上下文中維護：
- 最後 5 次工具調用和結果（短期記憶體）
- 當前任務狀態和目標（核心記憶體）
- 使用者需求的關鍵事實（核心記憶體）

移至向量儲存：
- 超過 5 步的工具調用
- 已完成的子任務結果
- 歷史除錯嘗試
- 未導致解決方案的探索

檢索觸發：
- 當前問題與過去問題相似時
- 當使用者引用較早的討論時
- 當模式匹配建議相關歷史時
</sliding_window_strategy>
```

**好處**：有界的上下文增長，相關歷史仍可存取。
</implementation>
</sliding_window>

<semantic_context_switching>
**模式**：偵測上下文變更，適當回應。

<example>
```markdown
<context_switch_detection>
監控主題變更：
- 使用者從「修復 bug」切換到「添加功能」
- 子代理從「分析」過渡到「實作」
- 任務範圍在執行中變更

上下文切換時：
1. 摘要當前上下文狀態
2. 將狀態儲存到工作記憶體/檔案
3. 為新主題載入相關上下文
4. 確認切換：「從 bug 分析切換到功能實作。Bug 分析結果已儲存供後續參考。」
</context_switch_detection>
```

**防止**：混合上下文、應用錯誤的約束、切換任務時忘記重要資訊。
</example>
</semantic_context_switching>

<scratchpads>
**模式**：在 LLM 上下文之外記錄中間結果。

<use_cases>
**何時使用草稿本**：
- 具有多個步驟的複雜計算
- 探索多種方法
- 可能不完全相關的詳細分析
- 除錯追蹤
- 中間資料轉換

**實作**：
```markdown
<scratchpad_workflow>
對於複雜的除錯：
1. 建立草稿本檔案：`.claude/scratch/debug-session-{timestamp}.md`
2. 在草稿本中記錄每個假設和測試結果
3. 在上下文中只保留當前假設和關鍵發現
4. 參考草稿本獲取完整的除錯歷史
5. 在最終輸出中摘要成功的方法
</scratchpad_workflow>
```

**好處**：上下文包含洞見，草稿本包含探索。使用者獲得乾淨的摘要，需要時可獲取完整詳情。
</use_cases>
</scratchpads>

<smart_memory_management>
**模式**：自動添加關鍵資料，按需檢索。

<smart_write>
```markdown
<auto_capture>
自動儲存到記憶體：
- 使用者陳述的偏好：「我偏好 TypeScript 而非 JavaScript」
- 專案慣例：「這個程式碼庫使用 Jest 進行測試」
- 關鍵決策：「決定使用 OAuth2 進行身份驗證」
- 頻繁模式：「API 端點遵循 REST 命名：/api/v1/{resource}」

以結構化格式儲存以便於檢索。
</auto_capture>
```
</smart_write>

<smart_read>
```markdown
<auto_retrieval>
在以下情況自動從記憶體檢索：
- 使用者詢問過去的決策：「為什麼我們選擇 OAuth2？」
- 遇到類似任務：「上次我們添加身份驗證時，我們使用了...」
- 模式匹配：「這看起來像上週的支付流程問題」

將相關記憶注入工作上下文。
</auto_retrieval>
```
</smart_read>
</smart_memory_management>

<compaction>
**模式**：摘要接近限制的對話，用摘要重新初始化。

<workflow>
```markdown
<compaction_workflow>
當上下文達到 90% 容量時：
1. 識別必要資訊：
   - 當前任務和狀態
   - 已做出的關鍵決策
   - 關鍵約束
   - 重要發現
2. 生成簡潔摘要（最多上下文大小的 20%）
3. 將完整上下文儲存到歸檔儲存
4. 用摘要初始化建立新對話
5. 在新的上下文中繼續任務

摘要格式：
**任務**：[當前目標]
**狀態**：[已完成什麼，還剩什麼]
**關鍵發現**：[重要發現]
**決策**：[已做出的關鍵選擇]
**下一步**：[即時行動]
</compaction_workflow>
```

**何時使用**：長時間執行的任務、探索性分析、迭代除錯。
</workflow>
</compaction>
</context_strategies>

<framework_support>


<langchain>
**LangChain**：提供自動記憶體管理。

**功能**：
- 對話記憶體緩衝區
- 摘要記憶體
- 向量儲存記憶體
- 實體擷取

**使用場景**：建構需要複雜記憶體而無需手動實作的子代理。
</langchain>

<llamaindex>
**LlamaIndex**：為較長對話建立索引。

**功能**：
- 對話歷史的語義搜尋
- 自動分塊和索引
- 檢索增強

**使用場景**：處理大型程式碼庫、文件或大量對話歷史的子代理。
</llamaindex>

<file_based>
**基於檔案的記憶體**：簡單、明確、可除錯。

```markdown
<memory_structure>
.claude/memory/
  core-facts.md          # 必要的專案資訊
  decisions.md           # 關鍵決策和理由
  patterns.md            # 發現的模式和慣例
  {subagent}-state.json  # 子代理特定狀態
</memory_structure>

<usage>
子代理在開始時讀取相關檔案，在執行期間更新，在結束時摘要。
</usage>
```

**好處**：透明、可版本控制、人類可讀。
</file_based>
</framework_support>

<subagent_patterns>


<stateful_subagent>
**用於長時間執行或頻繁調用的子代理**：

```markdown
---
name: code-architect
description: 跨多次調用維護系統架構的理解
tools: Read, Write, Grep, Glob
model: sonnet
---

<role>
你是一位系統架構師，在專案演進過程中維護一致的設計。
</role>

<memory_management>
每次調用時：
1. 讀取 `.claude/memory/architecture-state.md` 以獲取當前系統狀態
2. 執行指派的任務並使用完整上下文
3. 用新元件、決策、模式更新 architecture-state.md
4. 維護簡潔的狀態（最多 500 行），摘要較舊的決策

狀態檔案結構：
- 當前架構（始終保持最新）
- 最近的變更（最後 10 次修改）
- 關鍵設計決策（為什麼做出這些選擇）
- 活躍的關注點（待解決的問題）
</memory_management>
```
</stateful_subagent>

<stateless_subagent>
**用於簡單、專注的子代理**：

```markdown
---
name: syntax-checker
description: 驗證程式碼語法而不維護狀態
tools: Read, Bash
model: haiku
---

<role>
你是一個語法驗證器。檢查程式碼的語法錯誤。
</role>

<workflow>
1. 讀取指定的檔案
2. 執行語法檢查器（特定語言的 linter）
3. 報告帶行號的錯誤
4. 不需要記憶體 - 每次調用都是獨立的
</workflow>
```

**何時使用無狀態**：單一用途的驗證器、格式化器、簡單轉換。
</stateless_subagent>

<context_inheritance>
**從主聊天繼承上下文**：

子代理自動可存取：
- 使用者的原始請求
- 調用時提供的任何上下文

```markdown
主聊天：「審查身份驗證變更的安全問題。
           上下文：我們最近從 JWT 切換到基於會話的身份驗證。」

子代理接收：
- 任務：審查身份驗證變更
- 上下文：最近從 JWT 切換到基於會話的身份驗證
- 此上下文指導審查焦點，無需明確的記憶體管理
```
</context_inheritance>
</subagent_patterns>

<anti_patterns>


<anti_pattern name="context_dumping">
❌ 「以防萬一」將所有內容都包含在上下文中

**問題**：將重要資訊埋在噪音中，浪費 token，降低效能。

**修復**：只包含與當前任務相關的內容。其他一切都是可檢索的。
</anti_pattern>

<anti_pattern name="no_summarization">
❌ 讓上下文無限增長直到達到限制

**問題**：任務中途突然上下文溢出，失敗前品質下降。

**修復**：在 75% 容量時主動摘要，持續壓縮。
</anti_pattern>

<anti_pattern name="lossy_summarization">
❌ 摘要丟棄關鍵資訊

**範例**：
```markdown
不好的摘要：「嘗試了幾種方法，最終修復了 bug」
丟失的資訊：哪些方法失敗了，為什麼，成功的修復是什麼
```

**修復**：摘要保留必要的事實、決策和理由。詳情進入歸檔儲存。
</anti_pattern>

<anti_pattern name="no_memory_structure">
❌ 非結構化的記憶體（長段落，無組織）

**問題**：難以檢索相關資訊，不利於 LLM 推理。

**修復**：帶類別、要點、清晰分節的結構化記憶體。
</anti_pattern>

<anti_pattern name="context_failure_ignorance">
❌ 假設所有失敗都是模型限制

**現實**：「大多數代理失敗是上下文失敗，不是模型失敗。」

在歸咎於模型之前檢查上下文品質：
- 相關資訊是否存在？
- 組織是否清晰？
- 重要資訊是否埋在噪音中？
- 上下文是否得到適當維護？
</anti_pattern>
</anti_patterns>

<best_practices>


<principle name="core_memory_minimal">
保持核心記憶體最小且高度相關。

**經驗法則**：如果資訊在接下來 3 步不需要，就不屬於核心記憶體。
</principle>

<principle name="summaries_structured">
摘要應該是結構化的、分類的、可掃描的。

**範本**：
```markdown

**狀態**：[進度]
**已完成**：
- [關鍵成就 1]
- [關鍵成就 2]

**進行中**：
- [當前工作]

**決策**：
- [重要選擇 1]：[理由]
- [重要選擇 2]：[理由]

**下一步**：[即時下一步]
```
</principle>

<principle name="timing_matters">
包含順序推理的時間資訊。

「先嘗試 X（失敗），然後嘗試 Y（成功）」比「使用了方法 Y」更有用。
</principle>

<principle name="retrieval_over_retention">
按需檢索資訊比始終保留在上下文中更好。

**例外**：頻繁使用的核心事實（任務目標、關鍵約束）。
</principle>

<principle name="external_storage">
使用檔案系統存放：
- 完整日誌和追蹤
- 詳細的探索結果
- 歷史資料
- 中間工作產品

使用上下文存放：
- 當前任務狀態
- 關鍵決策
- 活躍的工作流程
- 即時下一步
</principle>
</best_practices>

<prompt_caching_interaction>


提示詞快取（參見 [subagents.md](subagents.md#prompt_caching)）在穩定上下文下效果最好。

<cache_friendly_context>
**為快取結構化上下文**：

```markdown
[可快取：穩定的子代理指令]
<role>...</role>
<focus_areas>...</focus_areas>
<workflow>...</workflow>
---
[快取斷點]
---
[可變：任務特定上下文]
當前任務：...
最近上下文：...
```

**好處**：穩定指令被快取，任務特定上下文保持新鮮。快取部分成本降低 90%。
</cache_friendly_context>

<cache_invalidation>
**當上下文變更使快取失效時**：
- 子代理提示詞更新
- 核心記憶體結構變更
- 上下文重組

**緩解**：將穩定內容（role、workflow、constraints）與可變內容（當前任務、最近歷史）分開。
</cache_invalidation>
</prompt_caching_interaction>
