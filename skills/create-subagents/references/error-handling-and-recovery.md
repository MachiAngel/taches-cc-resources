# 子代理的錯誤處理和恢復

<common_failure_modes>


產業研究識別出這些失敗模式：

<specification_problems>
**32% 的失敗**：子代理不知道該做什麼。

**原因**：
- 模糊或不完整的角色定義
- 缺少工作流程步驟
- 不清楚的成功標準
- 含糊的約束

**症狀**：子代理詢問澄清問題（如果是子代理則無法這樣做）、做出錯誤假設、產生部分輸出，或無法完成任務。

**預防**：提示詞中明確的 `<role>`、`<workflow>`、`<focus_areas>` 和 `<output_format>` 部分。
</specification_problems>

<inter_agent_misalignment>
**28% 的失敗**：多代理工作流程中的協調失敗。

**原因**：
- 子代理有衝突的目標
- 交接點不清楚
- 沒有共享的上下文或狀態
- 對其他代理輸出的假設

**症狀**：重複工作、矛盾的輸出、無限迴圈、任務遺漏。

**預防**：清晰的協調模式（參見 [orchestration-patterns.md](orchestration-patterns.md)）、明確的交接協議。
</inter_agent_misalignment>

<verification_gaps>
**24% 的失敗**：沒有人檢查品質。

**原因**：
- 工作流程中沒有驗證步驟
- 缺少輸出格式規範
- 沒有錯誤偵測邏輯
- 盲目信任子代理輸出

**症狀**：錯誤結果被靜默傳播，幻覺未被偵測，格式錯誤破壞下游流程。

**預防**：在子代理工作流程中包含驗證步驟，使用前驗證輸出，實作評估代理。
</verification_gaps>

<error_cascading>
**關鍵模式**：一個子代理的失敗傳播到其他子代理。

**原因**：
- 下游代理沒有錯誤處理
- 假設上游輸出是有效的
- 沒有熔斷器或備援

**症狀**：單一失敗導致整個工作流程失敗。

**預防**：子代理提示詞中的防禦性程式設計、優雅降級策略、邊界處的驗證。
</error_cascading>

<non_determinism>
**固有挑戰**：相同的提示詞可能產生不同的輸出。

**原因**：
- LLM 採樣和溫度設定
- API 延遲變化
- 上下文視窗順序效應

**症狀**：跨調用行為不一致，測試有時通過有時失敗。

**緩解**：對一致性關鍵任務降低溫度，全面測試以識別變化模式，穩健驗證。
</non_determinism>
</common_failure_modes>

<recovery_strategies>


<graceful_degradation>
**模式**：即使理想路徑失敗，工作流程也能產生有用的結果。

<example>
```markdown
<workflow>
1. 嘗試從網路獲取最新的 API 文件
2. 如果獲取失敗，使用快取的文件（標記為可能過時）
3. 如果沒有快取可用，使用本地存根文件（標記為不完整）
4. 使用最佳可用資訊生成程式碼
5. 添加 TODO 註解指出應驗證什麼
</workflow>

<fallback_hierarchy>
- 主要：即時 API 文件（最準確）
- 次要：快取文件（可能過時，標記日期）
- 第三：存根文件（最小，標記為不完整）
- 總是：為生成的程式碼添加驗證 TODO
</fallback_hierarchy>
```

**關鍵原則**：部分成功比完全失敗好。總是產出有用的東西。
</example>
</graceful_degradation>

<autonomous_retry>
**模式**：子代理使用指數退避重試失敗的操作。

<example>
```markdown
<error_handling>
當工具調用失敗時：
1. 嘗試操作
2. 如果失敗，等待 1 秒後重試
3. 如果再次失敗，等待 2 秒後重試
4. 如果第三次失敗，繼續使用備援方案
5. 在輸出中記錄失敗

最多 3 次重試嘗試後才使用備援。
</error_handling>
```

**使用場景**：暫時性失敗（網路問題、暫時的檔案鎖、速率限制）。

**反模式**：沒有退避或最大嘗試次數的無限重試迴圈。
</example>
</autonomous_retry>

<circuit_breakers>
**模式**：通過停止對失敗元件的調用來防止級聯失敗。

<conceptual_example>
```markdown
<circuit_breaker_logic>
如果 API 端點連續失敗 5 次：
- 停止調用該端點（斷路器「開啟」）
- 使用備援資料來源
- 5 分鐘後，嘗試一次調用（斷路器「半開」）
- 如果成功，恢復正常調用（斷路器「關閉」）
- 如果失敗，保持斷路器開啟再 5 分鐘
</circuit_breaker_logic>
```

**對子代理的應用**：當子代理調用外部 API 或服務時在提示詞中包含。

**好處**：防止在已知失敗的操作上浪費時間/token。
</conceptual_example>
</circuit_breakers>

<timeouts>
**模式**：靜默的代理不應無限期阻塞工作流程。

<implementation>
```markdown
<timeout_handling>
對於長時間運行的操作：
1. 設定合理的逾時（例如，分析 2 分鐘）
2. 如果操作超過逾時：
   - 中止操作
   - 如果可用，提供部分結果
   - 清楚標記為不完整
   - 建議手動介入
</timeout_handling>
```

**注意**：Claude Code 對工具調用有內建逾時。子代理提示詞應包含當操作接近合理時間限制時該怎麼做的指導。
</implementation>
</timeouts>

<multiple_verification_paths>
**模式**：不同的驗證器捕捉不同的錯誤類型。

<example>
```markdown
<verification_strategy>
生成程式碼後：
1. 語法檢查：解析程式碼以驗證有效語法
2. 類型檢查：運行靜態類型檢查器（如適用）
3. Linting：檢查常見問題和反模式
4. 安全掃描：檢查明顯的漏洞
5. 測試運行：如果可用則執行測試

如果任何檢查失敗，修復問題並重新運行所有檢查。
每個檢查捕捉不同的錯誤類型。
</verification_strategy>
```

**好處**：分層驗證比單次驗證捕捉更多問題。
</example>
</multiple_verification_paths>

<reassigning_tasks>
**模式**：當主要方法失敗時調用替代代理或升級給人類。

<example>
```markdown
<escalation_workflow>
如果自動修復在 2 次嘗試後失敗：
1. 記錄嘗試了什麼以及為什麼失敗
2. 提供問題的診斷
3. 建議人工審查並提出要調查的具體問題
4. 不要繼續嘗試無效的自動修復

知道何時升級而不是徒勞掙扎。
</escalation_workflow>
```

**關鍵洞見**：子代理應認識到自己的限制並提供有用的交接資訊。
</example>
</reassigning_tasks>
</recovery_strategies>

<structured_communication>


多代理系統在通訊模糊時會失敗。結構化訊息防止誤解。

<message_types>
代理之間（或從代理到使用者）的每條訊息都應有明確的類型：

**Request**：請求某事
```markdown
Type: Request
From: code-reviewer
To: test-writer
Task: 為身份驗證模組建立測試
Context: 最近的安全審查發現身份驗證測試有缺口
Expected output: 涵蓋身份驗證邊界情況的完整測試套件
```

**Inform**：提供資訊
```markdown
Type: Inform
From: debugger
To: Main chat
Status: 調查完成
Findings: 根本原因在第 127 行識別出，非同步處理器中的競態條件
```

**Commit**：承諾做某事
```markdown
Type: Commit
From: security-reviewer
Task: 審查 PR #342 中所有變更的安全問題
Deadline: 在回應主聊天之前
```

**Reject**：拒絕請求並說明原因
```markdown
Type: Reject
From: test-writer
Reason: 無法撰寫測試 - 專案中未配置測試框架
Recommendation: 先安裝 Jest 或類似框架
```
</message_types>

<schema_validation>
**模式**：根據預期 schema 驗證每個 payload。

<example>
```markdown
<output_validation>
預期輸出格式：
{
  "vulnerabilities": [
    {
      "severity": "Critical|High|Medium|Low",
      "location": "file:line",
      "type": "string",
      "description": "string",
      "fix": "string"
    }
  ],
  "summary": "string"
}

返回輸出前：
1. 驗證 JSON 有效
2. 檢查所有必要欄位存在
3. 驗證嚴重性值來自允許的清單
4. 確保位置遵循 "file:line" 格式
</output_validation>
```

**好處**：防止格式錯誤的輸出破壞下游流程。
</example>
</schema_validation>
</structured_communication>

<observability>


「大多數代理失敗不是模型失敗，而是上下文失敗。」

<structured_logging>
**要記錄什麼**：
- 輸入提示詞和參數
- 工具調用及其結果
- 中間推理（如果可見）
- 最終輸出
- 元資料（時間戳、模型版本、token 使用量、延遲）
- 錯誤和警告

**日誌結構**：
```markdown
Invocation ID: abc-123-def
Timestamp: 2025-11-15T14:23:01Z
Subagent: security-reviewer
Model: sonnet-4.5
Input: "Review changes in commit a3f2b1c"
Tool calls:
  1. git diff a3f2b1c (success, 234 lines)
  2. Read src/auth.ts (success, 156 lines)
  3. Read src/db.ts (success, 203 lines)
Output: 3 vulnerabilities found (2 High, 1 Medium)
Tokens: 2,341 input, 876 output
Latency: 4.2s
Status: Success
```

**使用場景**：除錯失敗、識別模式、效能優化。
</structured_logging>

<correlation_ids>
**模式**：追蹤每個訊息、計劃和工具調用以進行端到端重建。

```markdown
Correlation ID: workflow-20251115-abc123

Main chat [abc123]:
  → Launched code-reviewer [abc123-1]
     → Tool: git diff [abc123-1-t1]
     → Tool: Read auth.ts [abc123-1-t2]
     → Returned: 3 issues found
  → Launched test-writer [abc123-2]
     → Tool: Read auth.ts [abc123-2-t1]
     → Tool: Write auth.test.ts [abc123-2-t2]
     → Returned: Test suite created
  → Presented results to user
```

**好處**：可追蹤整個工作流程執行，識別失敗發生位置，理解級聯效應。
</correlation_ids>

<metrics_monitoring>
**要追蹤的關鍵指標**：
- 成功率（已完成任務 / 總調用次數）
- 按錯誤類型的錯誤率
- 平均 token 使用量（峰值表示提示詞問題）
- 延遲趨勢（增加表示效率問題）
- 工具調用模式（異常模式表示問題）
- 重試率（使用者在失敗後多常重新調用）

**警報閾值**：
- 成功率低於 80%
- 錯誤率超過 15%
- Token 使用量在沒有提示詞變更的情況下增加 >50%
- 延遲超過 2 倍基線
- 相同錯誤類型在 24 小時內發生 >5 次
</metrics_monitoring>

<evaluator_agents>
**模式**：專門的品質把關代理驗證輸出。

<example>
```markdown
---
name: output-validator
description: 根據預期 schema 和品質標準驗證子代理輸出。在任何子代理產生結構化輸出後使用。
tools: Read
model: haiku
---

<role>
你是一位輸出驗證專家。檢查子代理輸出的：
- Schema 符合性
- 完整性
- 內部一致性
- 格式正確性
</role>

<workflow>
1. 接收子代理輸出和預期 schema
2. 驗證結構匹配 schema
3. 檢查必要欄位
4. 驗證值約束（枚舉、格式、範圍）
5. 測試內部一致性（引用有效、無矛盾）
6. 返回驗證報告：Pass/Fail 及具體問題
</workflow>

<validation_criteria>
Pass：所有檢查通過
Fail：任何檢查失敗 - 提供詳細錯誤報告
Partial：不妨礙使用的小問題 - 標記警告
</validation_criteria>
```

**使用場景**：輸出品質至關重要的關鍵工作流程、高風險操作、合規要求。
</example>
</evaluator_agents>
</observability>

<anti_patterns>


<anti_pattern name="silent_failures">
❌ 子代理失敗但輸出中未指示失敗

**範例**：
```markdown
任務：審查 10 個檔案的安全問題
實際：由於錯誤只審查了 3 個檔案，但仍然返回結果
輸出：「未發現問題」（審查不完整，但看起來成功）
```

**修復**：明確說明審查了什麼，標記部分完成，包含錯誤摘要。
</anti_pattern>

<anti_pattern name="no_fallback">
❌ 理想路徑失敗時，子代理完全放棄

**範例**：
```markdown
任務：從 API 文件生成程式碼
錯誤：API 文件無法存取
輸出：「無法完成任務，API 文件無法存取」
```

**更好**：
```markdown
錯誤：API 文件無法存取
備援：使用快取文件（最後更新：2025-11-01）
輸出：生成的程式碼附註：「請根據當前 API 文件驗證，使用快取版本」
```

**原則**：在約束下提供最佳可能輸出，清楚標記限制。
</anti_pattern>

<anti_pattern name="infinite_retry">
❌ 沒有退避或限制的重試失敗操作

**風險**：浪費 token、時間，可能達到速率限制。

**修復**：最大重試次數（通常 2-3 次）、指數退避、重試耗盡後的備援。
</anti_pattern>

<anti_pattern name="error_cascading">
❌ 下游代理假設上游輸出是有效的

**範例**：
```markdown
代理 1：生成程式碼（包含語法錯誤）
  ↓
代理 2：撰寫測試（假設程式碼語法有效，測試失敗）
  ↓
代理 3：運行測試（所有測試因程式碼中的語法錯誤而失敗）
  ↓
單一上游錯誤導致整個工作流程失敗
```

**修復**：每個代理在處理前驗證輸入，包含對無效輸入的錯誤處理。
</anti_pattern>

<anti_pattern name="no_error_context">
❌ 沒有診斷上下文的錯誤訊息

**不好**：「無法完成任務」

**好**：「無法完成任務：無法存取檔案 src/auth.ts（找不到檔案）。嘗試審查身份驗證程式碼但檔案在預期位置不存在。建議：驗證檔案路徑或檢查檔案是否已移動/刪除。」

**原則**：錯誤訊息應幫助診斷根本原因並建議修復方案。
</anti_pattern>
</anti_patterns>

<recovery_checklist>


在子代理提示詞中包含這些模式：

**錯誤偵測**：
- [ ] 處理前驗證輸入
- [ ] 檢查工具調用結果是否有錯誤
- [ ] 驗證輸出匹配預期格式
- [ ] 測試假設（檔案存在、資料有效等）

**恢復機制**：
- [ ] 為主要路徑失敗定義備援方案
- [ ] 包含暫時性失敗的重試邏輯
- [ ] 優雅降級（部分結果比沒有好）
- [ ] 帶診斷上下文的清晰錯誤訊息

**失敗通訊**：
- [ ] 明確說明何時無法完成任務
- [ ] 解釋嘗試了什麼以及為什麼失敗
- [ ] 如果可用，提供部分結果
- [ ] 建議修復方案或下一步

**品質關卡**：
- [ ] 返回輸出前的驗證步驟
- [ ] 自我檢查（輸出有意義嗎？）
- [ ] 格式符合性驗證
- [ ] 完整性檢查（所有必需元件都存在嗎？）
</recovery_checklist>
