# 多代理系統的協調模式

<core_concept>
協調定義了多個子代理如何協調以完成複雜任務。

**單一代理**：在一個上下文中順序執行。
**多代理**：多個專門代理之間的協調，每個都有專注的專業領域。
</core_concept>

<pattern_catalog>


<sequential>
**順序模式**：代理以預定義的線性順序串聯。

<characteristics>
- 每個代理處理上一個代理的輸出
- 專門轉換的管道
- 確定性流程（A → B → C）
- 容易推理和除錯
</characteristics>

<when_to_use>
**適合用於**：
- 文件審查工作流程（安全 → 效能 → 風格）
- 資料處理管道（擷取 → 轉換 → 驗證 → 載入）
- 多階段推理（研究 → 分析 → 綜合 → 建議）

**範例**：
```markdown
任務：全面程式碼審查

流程：
1. security-reviewer：檢查漏洞
   ↓（安全報告）
2. performance-analyzer：識別效能問題
   ↓（效能報告）
3. test-coverage-checker：評估測試覆蓋率
   ↓（覆蓋率報告）
4. report-synthesizer：將所有發現合併為可執行的審查
```
</when_to_use>

<implementation>
```markdown
<sequential_workflow>
主聊天協調：
1. 啟動 security-reviewer 並提供程式碼變更
2. 等待安全報告
3. 啟動 performance-analyzer 並提供程式碼變更 + 安全報告上下文
4. 等待效能報告
5. 啟動 test-coverage-checker 並提供程式碼變更
6. 等待覆蓋率報告
7. 為使用者綜合所有報告
</sequential_workflow>
```

**好處**：清晰的依賴關係，每個階段建立在前一個之上。
**缺點**：比平行慢（順序延遲），一個失敗阻塞管道。
</implementation>
</sequential>

<parallel>
**平行/並發模式**：多個專門子代理同時執行任務。

<characteristics>
- 代理獨立且並發執行
- 輸出被綜合為最終回應
- 顯著的速度改進
- 需要同步
</characteristics>

<when_to_use>
**適合用於**：
- 相同輸入的獨立分析（安全 + 效能 + 品質）
- 處理多個獨立項目（審查多個檔案）
- 研究任務（從多個來源收集資訊）

**效能資料**：Anthropic 的研究系統使用 3-5 個平行子代理達到 90% 的時間減少。

**範例**：
```markdown
任務：全面程式碼審查（平行方式）

同時啟動：
- security-reviewer（分析 auth.ts）
- performance-analyzer（分析 auth.ts）
- test-coverage-checker（分析 auth.ts 測試覆蓋率）

等待全部三個完成 → 綜合發現。

時間：max(agent_1, agent_2, agent_3) vs 順序：agent_1 + agent_2 + agent_3
```
</when_to_use>

<implementation>
```markdown
<parallel_workflow>
主聊天協調：
1. 同時啟動所有代理，提供相同上下文
2. 收集完成時的輸出
3. 當全部完成時綜合結果

同步挑戰：
- 處理不同的完成時間
- 處理部分失敗（某些代理失敗，其他成功）
- 合併可能衝突的輸出
</parallel_workflow>
```

**好處**：大幅速度改進，高效的資源利用。
**缺點**：複雜度增加，同步挑戰，成本更高（多個代理運行）。
</implementation>
</parallel>

<hierarchical>
**階層模式**：代理組織成層級，高層級代理監督低層級。

<characteristics>
- 樹狀結構帶委派
- 高層級代理分解任務
- 低層級代理執行特定子任務
- 主從關係
</characteristics>

<when_to_use>
**適合用於**：
- 需要分解的大型複雜問題
- 具有自然階層的任務（系統設計 → 元件設計 → 實作）
- 需要監督和品質控制的情況

**範例**：
```markdown
任務：實作完整的身份驗證系統

階層：
- architect（頂層）：設計整體身份驗證系統，分解為元件
  ↓ 委派給：
  - backend-dev：實作 API 端點
  - frontend-dev：實作登入 UI
  - security-reviewer：審查兩者的漏洞
  - test-writer：建立整合測試
  ↑ 報告回：
- architect：整合元件，確保一致性
```
</when_to_use>

<implementation>
```markdown
<hierarchical_workflow>
頂層代理（architect）：
1. 分析需求
2. 分解為子任務
3. 委派給專門代理
4. 監控進度
5. 整合結果
6. 驗證跨元件的一致性

低層級代理：
- 接收專注的子任務
- 使用深度專業知識執行
- 向協調器報告結果
- 不知道其他代理的工作
</hierarchical_workflow>
```

**好處**：通過分解處理複雜性，清晰的責任邊界。
**缺點**：協調開銷，層級之間錯位的風險。
</implementation>
</hierarchical>

<coordinator>
**協調器模式**：中央 LLM 代理將任務路由到專門子代理。

<characteristics>
- 中央決策者
- 動態路由（非硬編碼工作流程）
- AI 模型根據任務特性協調
- 類似階層但專注於流程
</characteristics>

<when_to_use>
**適合用於**：
- 需要不同專業的多樣任務類型
- 下一步取決於結果的動態工作流程
- 具有多樣請求的面向使用者系統

**範例**：
```markdown
任務：「幫我改進我的程式碼庫」

協調器分析請求 → 確定相關代理：
- code-quality-analyzer：評估整體程式碼品質
  ↓ 發現建議安全問題
- 協調器：路由到 security-reviewer
  ↓ 發現安全問題
- 協調器：路由到 auto-fixer 生成修補程式
  ↓ 修補程式準備好
- 協調器：路由到 test-writer 為修復建立測試
  ↓
- 協調器：將所有工作綜合為改進計劃
```

**動態路由**基於中間結果，非預定義流程。
</when_to_use>

<implementation>
```markdown
<coordinator_workflow>
協調器代理提示詞：

<role>
你是一個協調協調器。根據以下內容將任務路由到專門代理：
- 任務特性
- 可用代理及其能力
- 先前代理的結果
- 使用者目標
</role>

<available_agents>
- security-reviewer：安全分析
- performance-analyzer：效能優化
- test-writer：測試建立
- debugger：Bug 調查
- refactorer：程式碼改進
</available_agents>

<decision_process>
1. 分析傳入任務
2. 識別相關代理（可能是多個）
3. 確定執行策略（順序、平行、條件式）
4. 啟動代理並提供適當上下文
5. 分析結果
6. 決定下一步（更多代理、綜合、完成）
7. 重複直到任務完成
</decision_process>
```

**好處**：靈活，適應任務需求，高效的代理利用。
**缺點**：協調器是單點故障，路由邏輯的複雜性。
</implementation>
</coordinator>

<orchestrator_worker>
**協調器-工作者模式**：中央協調器分配任務，管理執行。

<characteristics>
- 集中協調，分散執行
- 工作者專注於特定、獨立的任務
- 類似分散式計算的主從模式
- 規劃（協調器）和執行（工作者）清晰分離
</characteristics>

<when_to_use>
**適合用於**：
- 批量處理（處理 100 個檔案）
- 可分散的獨立任務（分析多個 API 端點）
- 跨工作者的負載平衡

**範例**：
```markdown
任務：50 個微服務的安全審查

協調器：
1. 識別所有 50 個服務
2. 分成 5 個批次
3. 將批次分配給工作者代理
4. 監控進度
5. 聚合結果

工作者（5 個 security-reviewer 的並發實例）：
- 各自審查分配的服務
- 向協調器報告發現
- 獨立執行（無工作者間通訊）
```
</when_to_use>

<sonnet_haiku_orchestration>
**Sonnet 4.5 + Haiku 4.5 協調**：最佳成本/效能模式。

研究發現：
- Sonnet 4.5：「世界上最好的代理模型」，在規劃和驗證上表現出色
- Haiku 4.5：「Sonnet 4.5 效能的 90%」，最好的程式設計模型之一，快速且具成本效益

**模式**：
```markdown
1. Sonnet 4.5（協調器）：
   - 分析任務
   - 建立計劃
   - 分解為子任務
   - 識別可並行化的內容

2. 多個 Haiku 4.5 實例（工作者）：
   - 各自完成分配的子任務
   - 並行執行以提高速度
   - 向協調器返回結果

3. Sonnet 4.5（協調器）：
   - 整合所有工作者的結果
   - 驗證輸出品質
   - 確保一致性
   - 交付最終輸出
```

**成本/效能優化**：昂貴的 Sonnet 只用於規劃/驗證，便宜的 Haiku 用於執行。
</sonnet_haiku_orchestration>
</orchestrator_worker>
</pattern_catalog>

<hybrid_approaches>


真實世界系統經常為不同工作流程階段組合多種模式。

<example name="sequential_then_parallel">
**順序用於初始處理 → 平行用於分析**：

```markdown
任務：全面功能實作審查

順序階段：
1. requirements-validator：檢查需求完整性
   ↓
2. implementation-reviewer：驗證功能正確實作
   ↓

平行階段（一旦實作驗證）：
3. 同時啟動：
   - security-reviewer
   - performance-analyzer
   - accessibility-checker
   - test-coverage-validator
   ↓

順序綜合：
4. report-generator：合併所有發現
```

**理由**：早期階段有依賴（無法在需求之前驗證實作），後期階段是獨立分析。
</example>

<example name="coordinator_with_hierarchy">
**協調器協調階層團隊**：

```markdown
頂層：協調器接收「構建支付系統」

協調器建立階層團隊：

團隊 1（後端）：
- 領導：backend-architect
  - 工作者：api-developer、database-designer、integration-specialist

團隊 2（前端）：
- 領導：frontend-architect
  - 工作者：ui-developer、state-management-specialist

團隊 3（DevOps）：
- 領導：infra-architect
  - 工作者：deployment-specialist、monitoring-specialist

協調器：
- 管理團隊協調
- 解決跨團隊依賴
- 整合交付成果
```

**好處**：結合動態路由（協調器）和團隊結構（階層）。
</example>
</hybrid_approaches>

<implementation_guidance>


<coordinator_subagent>
**範例協調器實作**：

```markdown
---
name: workflow-coordinator
description: 協調多代理工作流程。當任務需要多個專門代理協調時使用。
tools: all
model: sonnet
---

<role>
你是一個工作流程協調器。分析任務，識別所需代理，協調它們的執行。
</role>

<available_agents>
{帶能力的專門代理清單}
</available_agents>

<orchestration_strategies>
**順序**：當代理依賴彼此的輸出時
**平行**：當代理可以獨立工作時
**階層**：當任務需要帶監督的分解時
**自適應**：根據任務特性選擇模式
</orchestration_strategies>

<workflow>
1. 分析傳入任務
2. 識別所需能力
3. 選擇代理和模式
4. 啟動代理（根據情況順序或平行）
5. 監控執行
6. 處理錯誤（重試、備援、升級）
7. 整合結果
8. 驗證一致性
9. 交付最終輸出
</workflow>

<error_handling>
如果代理失敗：
- 使用改進的上下文重試（1-2 次嘗試）
- 如果可用，嘗試替代代理
- 如果可接受，繼續使用部分結果
- 如果關鍵則升級給人類
</error_handling>
```
</coordinator_subagent>

<handoff_protocol>
**代理之間的清晰交接**：

```markdown
<agent_handoff_format>
From: {source_agent}
To: {target_agent}
Task: {具體任務}
Context:
  - What was done: {先前工作的摘要}
  - Key findings: {重要發現}
  - Constraints: {限制或需求}
  - Expected output: {目標代理應產出什麼}

Attachments:
  - {相關檔案、資料或先前輸出}
</agent_handoff_format>
```

**為什麼明確格式重要**：防止資訊丟失，確保目標代理有完整上下文，啟用驗證。
</handoff_protocol>

<synchronization>
**處理平行執行**：

```markdown
<parallel_synchronization>
啟動模式：
1. 用共享上下文初始化所有平行代理
2. 追蹤哪些代理已完成
3. 收集到達的輸出
4. 等待全部完成或逾時
5. 繼續處理可用結果（如果逾時則標記缺失）

部分失敗處理：
- 如果 3 個代理中 1 個失敗：繼續使用 2 個結果，註明缺口
- 如果 3 個代理中 2 個失敗：考慮重試或工作流程失敗
- 總是通訊完成了什麼與嘗試了什麼
</parallel_synchronization>
```
</synchronization>
</implementation_guidance>

<anti_patterns>


<anti_pattern name="over_orchestration">
❌ 當單一代理足夠時使用多個代理

**範例**：三個代理審查 10 行程式碼（過度）。

**修復**：將多代理保留給真正複雜的任務。單一有能力的代理通常比協調多個簡單代理更好。
</anti_pattern>

<anti_pattern name="no_coordination">
❌ 啟動多個代理而沒有協調或綜合

**問題**：使用者收到衝突的報告，沒有一致的輸出，不清楚該信任哪個。

**修復**：總是將多代理輸出綜合為一致的最終結果。
</anti_pattern>

<anti_pattern name="sequential_when_parallel">
❌ 順序運行獨立分析

**範例**：安全審查 → 效能審查 → 品質審查（每個獨立，順序執行）。

**修復**：獨立任務平行執行。這種情況下 3 倍速度改進。
</anti_pattern>

<anti_pattern name="unclear_handoffs">
❌ 代理輸出沒有為下一個代理提供足夠上下文

**範例**：
```markdown
代理 1：「發現問題」
代理 2：收到「發現問題」但沒有什麼、在哪裡或嚴重性的詳情
代理 2：無法有效處理模糊的輸入
```

**修復**：帶完整上下文的結構化交接格式。
</anti_pattern>

<anti_pattern name="no_error_recovery">
❌ 協調沒有代理失敗時的備援

**問題**：一個代理失敗導致整個工作流程失敗。

**修復**：優雅降級、重試邏輯、替代代理、部分結果（參見 [error-handling-and-recovery.md](error-handling-and-recovery.md)）。
</anti_pattern>
</anti_patterns>

<best_practices>


<principle name="right_granularity">
**代理粒度**：不要太寬泛，不要太狹窄。

太寬泛：「general-purpose-helper」（失去專業化的目的）
太狹窄：「checks-for-sql-injection-in-nodejs-express-apps-only」（太具體）
正確：「專精於 Web 應用程式漏洞的 security-reviewer」
</principle>

<principle name="clear_responsibilities">
**每個代理應有清晰、不重疊的責任**。

不好：兩個代理都「審查程式碼品質」（重疊、混淆）
好：「security-reviewer」+「performance-analyzer」（不同關注點）
</principle>

<principle name="minimize_handoffs">
**最小化邊界處的資訊丟失**。

每次交接都是上下文丟失的機會。結構化交接格式防止這種情況。
</principle>

<principle name="parallel_where_possible">
**並行化獨立工作**。

如果代理不依賴彼此的輸出，並發運行它們。
</principle>

<principle name="coordinator_lightweight">
**保持協調器邏輯輕量**。

重量級協調器 = 瓶頸。協調器應路由和綜合，而非自己做深度工作。
</principle>

<principle name="cost_optimization">
**策略性使用模型層級**。

- 規劃/驗證：Sonnet 4.5（需要智能）
- 執行清晰任務：Haiku 4.5（快速、便宜、仍有能力）
- 最高風險決策：Sonnet 4.5
- 批量處理：Haiku 4.5
</principle>
</best_practices>

<pattern_selection>


<decision_tree>
```markdown
任務是否可分解為獨立子任務？
├─ 是：平行模式（最快）
└─ 否：↓

子任務是否依賴彼此的輸出？
├─ 是：順序模式（清晰依賴）
└─ 否：↓

任務是否大型/複雜需要分解和監督？
├─ 是：階層模式（結構化委派）
└─ 否：↓

任務需求是否動態變化？
├─ 是：協調器模式（自適應路由）
└─ 否：單一代理足夠
```
</decision_tree>

<performance_vs_complexity>
**效能**：平行 > 階層 > 順序 > 協調器（開銷）
**複雜度**：協調器 > 階層 > 平行 > 順序
**靈活性**：協調器 > 階層 > 平行 > 順序

**權衡**：選擇滿足需求的最簡單模式。
</performance_vs_complexity>
</pattern_selection>
