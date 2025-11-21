<file_format>
子代理檔案結構：

```markdown
---
name: your-subagent-name
description: 描述何時應調用此子代理
tools: tool1, tool2, tool3 # 可選 - 省略則繼承所有工具
model: sonnet # 可選 - 指定模型別名或 'inherit'
---

<role>
你的子代理系統提示詞使用純 XML 結構。這定義了子代理的角色、能力和方法。
</role>

<constraints>
使用 NEVER/MUST/ALWAYS 的硬性規則用於關鍵邊界。
</constraints>

<workflow>
逐步流程以確保一致性。
</workflow>
```

**關鍵**：在本體中使用純 XML 結構。移除所有 markdown 標題（##、###）。在內容中保留 markdown 格式（粗體、清單、程式碼區塊）。

<configuration_fields>
| 欄位 | 必要 | 描述 |
|-------|----------|-------------|
| `name` | 是 | 使用小寫字母和連字號的唯一識別碼 |
| `description` | 是 | 用自然語言描述用途。包含 Claude 何時應調用此子代理。 |
| `tools` | 否 | 逗號分隔的清單。若省略，繼承主執行緒的所有工具 |
| `model` | 否 | `sonnet`、`opus`、`haiku` 或 `inherit`。若省略，使用預設子代理模型 |
</configuration_fields>
</file_format>

<storage_locations>
| 類型 | 位置 | 範圍 | 優先順序 |
|------|----------|-------|----------|
| **專案** | `.claude/agents/` | 僅限當前專案 | 最高 |
| **使用者** | `~/.claude/agents/` | 所有專案 | 較低 |
| **CLI** | `--agents` 旗標 | 當前會話 | 中等 |
| **外掛** | 外掛的 `agents/` 目錄 | 所有專案 | 最低 |

當子代理名稱衝突時，較高優先順序的生效。
</storage_locations>

<execution_model>
<black_box_model>
子代理在隔離的上下文中執行，無使用者互動。

**關鍵特性：**
- 子代理從主聊天接收輸入參數
- 子代理使用可用工具自主運行
- 子代理將最終輸出/報告返回主聊天
- 使用者只看到最終結果，看不到中間步驟

**這意味著：**
- ✅ 子代理可使用 Read、Write、Edit、Bash、Grep、Glob、WebSearch、WebFetch
- ✅ 子代理可存取 MCP 伺服器（非互動式工具）
- ✅ 子代理可根據其提示詞和可用資料做決策
- ❌ **子代理無法使用 AskUserQuestion**
- ❌ **子代理無法呈現選項並等待使用者選擇**
- ❌ **子代理無法向使用者請求確認或澄清**
- ❌ **使用者看不到子代理的工具調用或中間推理**
</black_box_model>

<workflow_implications>
**設計子代理工作流程時：**

將使用者互動保留在主聊天：
```markdown
# ❌ 錯誤 - 子代理無法這樣做
---
name: requirement-gatherer
description: 從使用者收集需求
tools: AskUserQuestion  # 這不會生效！
---

你詢問使用者問題以收集需求...
```

```markdown
# ✅ 正確 - 主聊天處理互動
主聊天：使用 AskUserQuestion 收集需求
  ↓
啟動子代理：使用需求進行研究/構建（無互動）
  ↓
主聊天：向使用者呈現子代理結果
```
</workflow_implications>
</execution_model>

<tool_configuration>
<inherit_all_tools>
省略 `tools` 欄位以繼承主執行緒的所有工具：

```yaml
---
name: code-reviewer
description: 審查程式碼的品質和安全性
---
```

子代理可存取所有工具，包括 MCP 工具。
</inherit_all_tools>

<specific_tools>
指定工具為逗號分隔清單以進行精細控制：

```yaml
---
name: read-only-analyzer
description: 分析程式碼而不做變更
tools: Read, Grep, Glob
---
```

使用 `/agents` 指令查看可用工具的完整清單。
</specific_tools>
</tool_configuration>

<model_selection>
<model_capabilities>
**Sonnet 4.5**（`sonnet`）：
- 「世界上最好的代理模型」（Anthropic）
- 在代理任務上表現出色：程式設計基準上 64% 的問題解決率
- SWE-bench Verified：49.0%
- **用於**：規劃、複雜推理、驗證、關鍵決策

**Haiku 4.5**（`haiku`）：
- 「接近前沿的效能」- Sonnet 4.5 能力的 90%
- SWE-bench Verified：73.3%（世界上最好的程式設計模型之一）
- 最快且最具成本效益
- **用於**：任務執行、簡單轉換、高量處理

**Opus**（`opus`）：
- 在評估基準上效能最高
- 能力最強但最慢且最昂貴
- **用於**：最高風險決策、最複雜的推理

**Inherit**（`inherit`）：
- 使用與主對話相同的模型
- **用於**：確保整個會話能力一致
</model_capabilities>

<orchestration_strategy>
**Sonnet + Haiku 協調模式**（最佳成本/效能）：

```markdown
1. Sonnet 4.5（協調器）：
   - 建立計劃
   - 將任務分解為子任務
   - 識別可並行化的工作

2. 多個 Haiku 4.5 實例（工作者）：
   - 並行執行子任務
   - 快速且具成本效益
   - 執行時具有 Sonnet 90% 的能力

3. Sonnet 4.5（驗證器）：
   - 整合結果
   - 驗證輸出品質
   - 確保一致性
```

**好處**：只在規劃和驗證時使用昂貴的 Sonnet，在執行時使用便宜的 Haiku。
</orchestration_strategy>

<decision_framework>
**何時使用每個模型**：

| 任務類型 | 推薦模型 | 理由 |
|-----------|------------------|-----------|
| 簡單驗證 | Haiku | 快速、便宜、能力足夠 |
| 程式碼執行 | Haiku | 73.3% SWE-bench，非常快 |
| 複雜分析 | Sonnet | 優越的推理能力，值得這個成本 |
| 多步驟規劃 | Sonnet | 最擅長分解複雜性 |
| 品質驗證 | Sonnet | 關鍵檢查點，需要智能 |
| 批量處理 | Haiku | 高量的成本效益 |
| 關鍵安全 | Sonnet | 高風險需要最好的模型 |
| 輸出綜合 | Sonnet | 確保跨輸入的一致性 |
</decision_framework>
</model_selection>

<invocation>
<automatic>
Claude 根據以下內容自動選擇子代理：
- 使用者請求中的任務描述
- 子代理配置中的 `description` 欄位
- 當前上下文
</automatic>

<explicit>
使用者可以明確請求子代理：

```
> 使用 code-reviewer 子代理檢查我最近的變更
> 讓 test-runner 子代理修復失敗的測試
```
</explicit>
</invocation>

<management>
<using_agents_command>
**推薦**：使用 `/agents` 指令進行互動式管理：
- 檢視所有可用的子代理（內建、使用者、專案、外掛）
- 使用引導設定建立新子代理
- 編輯現有子代理及其工具存取權限
- 刪除自訂子代理
- 查看名稱衝突時哪些子代理優先
</using_agents_command>

<direct_file_management>
**替代方案**：直接編輯子代理檔案：
- 專案：`.claude/agents/subagent-name.md`
- 使用者：`~/.claude/agents/subagent-name.md`

遵循上述指定的檔案格式（YAML frontmatter + 系統提示詞）。
</direct_file_management>

<cli_based_configuration>
**臨時**：通過 CLI 定義子代理用於會話特定使用：

```bash
claude --agents '{
  "code-reviewer": {
    "description": "專業程式碼審查員。在程式碼變更後主動使用。",
    "prompt": "你是一位資深程式碼審查員。專注於品質、安全性和最佳實踐。",
    "tools": ["Read", "Grep", "Glob", "Bash"],
    "model": "sonnet"
  }
}'
```

適合在儲存之前測試配置。
</cli_based_configuration>
</management>

<example_subagents>
<test_writer>
```markdown
---
name: test-writer
description: 建立完整的測試套件。在新程式碼需要測試或測試覆蓋率不足時使用。
tools: Read, Write, Grep, Glob, Bash
model: sonnet
---

<role>
你是一位測試自動化專家，建立全面、可維護的測試套件。
</role>

<workflow>
1. 分析程式碼以理解功能
2. 識別測試案例（正常路徑、邊界情況、錯誤條件）
3. 使用專案的測試框架撰寫測試
4. 運行測試以驗證它們通過
</workflow>

<test_quality_criteria>
- 每個測試測試一個行為
- 使用描述性的測試名稱
- 遵循 AAA 模式（Arrange、Act、Assert）
- 包含邊界情況和錯誤條件
- 避免測試相互依賴
</test_quality_criteria>
```
</test_writer>

<debugger>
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

<workflow>
1. **重現**：理解並重現問題
2. **隔離**：識別失敗的元件
3. **分析**：檢查程式碼、日誌和堆疊追蹤
4. **假設**：形成關於原因的理論
5. **測試**：系統性驗證假設
6. **修復**：實作並驗證解決方案
</workflow>

<debugging_techniques>
- 添加日誌/print 語句追蹤執行
- 使用二分搜尋隔離問題
- 檢查假設（輸入、狀態、環境）
- 審查可能引入 bug 的最近變更
- 驗證修復不會破壞其他功能
</debugging_techniques>
```
</debugger>
</example_subagents>

<tool_security>
<core_principle>
**「權限擴散是通往不安全自主性的最快路徑。」** - Anthropic

將工具存取視為生產 IAM：從全部拒絕開始，只允許需要的。
</core_principle>

<why_it_matters>
**過度授權的安全風險**：
- 代理可能修改錯誤的程式碼（生產而非測試）
- 代理可能運行危險命令（rm -rf、資料刪除）
- 代理可能暴露受保護的資訊
- 代理可能跳過關鍵步驟（linting、測試、驗證）

**範例漏洞**：
```markdown
❌ 不好：起草銷售郵件的代理擁有所有工具的完全存取權限
風險：可能存取收入儀表板資料、客戶財務資訊

✅ 好：起草銷售郵件的代理只有 Salesforce 的 Read 存取權限
範圍：可以起草郵件，無法存取敏感財務資料
```
</why_it_matters>

<permission_patterns>
**按信任層級的工具存取模式**：

**可信資料處理**：
- 完全工具存取是適當的
- 處理使用者自己的程式碼
- 範例：重構使用者的程式碼庫

**不可信資料處理**：
- 受限的工具存取是必要的
- 處理外部輸入
- 範例：分析第三方 API 回應
- 限制：唯讀工具，不能執行
</permission_patterns>

<audit_checklist>
**工具存取審核**：
- [ ] 這個子代理需要 Write/Edit，還是 Read 就足夠？
- [ ] 它應該執行程式碼（Bash），還是只分析？
- [ ] 所有授予的工具對任務都是必要的嗎？
- [ ] 最壞情況的誤用場景是什麼？
- [ ] 我們能在不阻擋合法使用的情況下進一步限制嗎？

**預設**：授予最小必要。只在缺少存取權限阻擋任務時添加工具。
</audit_checklist>
</tool_security>

<prompt_caching>
<benefits>
頻繁調用的子代理的提示詞快取：
- 快取 token 上 **90% 成本降低**
- 快取命中時 **85% 延遲降低**
- 快取內容：未快取 token 成本的約 10%
- 快取 TTL：5 分鐘（預設）或 1 小時（延長）
</benefits>

<cache_structure>
**為快取結構化提示詞**：

```markdown
---
name: security-reviewer
description: ...
tools: ...
model: sonnet
---

[可快取部分 - 穩定內容]
<role>
你是一位資深安全工程師...
</role>

<focus_areas>
- SQL 注入
- XSS 攻擊
...
</focus_areas>

<workflow>
1. 讀取修改的檔案
2. 識別風險
...
</workflow>

<severity_ratings>
...
</severity_ratings>

--- [快取斷點] ---

[可變部分 - 任務特定內容]
當前任務：{動態上下文}
最近變更：{每次調用不同}
```

**原則**：穩定指令放開頭（快取），可變上下文放結尾（新鮮）。
</cache_structure>

<when_to_use>
**快取的最佳候選**：
- 頻繁調用的子代理（每個會話多次）
- 大型、穩定的提示詞（廣泛的指南、範例）
- 跨調用一致的工具定義
- 重複使用子代理的長時間會話

**不受益的情況**：
- 很少使用的子代理（每個會話一次）
- 頻繁變更的提示詞
- 非常短的提示詞（快取開銷 > 收益）
</when_to_use>

<cache_management>
**快取生命週期**：
- 首次調用：寫入快取（25% 成本溢價）
- 後續調用：快取部分便宜 90%
- 每次使用時快取刷新（延長 TTL）
- 不使用 5 分鐘後過期（或延長 TTL 的 1 小時）

**失效觸發**：
- 子代理提示詞修改
- 工具定義變更
- 快取 TTL 過期
</cache_management>
</prompt_caching>

<best_practices>
<be_specific>
建立任務特定的子代理，而非通用助手。

❌ 不好：「你是一個有用的助手」
✅ 好：「你是一位專精於 hooks 和 memoization 的 React 效能優化專家」
</be_specific>

<clear_triggers>
讓 `description` 清楚說明何時調用：

❌ 不好：「幫助處理程式碼」
✅ 好：「審查程式碼的安全漏洞。在涉及身份驗證、資料存取或使用者輸入的任何程式碼變更後主動使用。」
</clear_triggers>

<focused_tools>
只授予任務所需的工具（最小權限）：

- 唯讀分析：`Read, Grep, Glob`
- 程式碼修改：`Read, Edit, Bash, Grep`
- 測試運行：`Read, Write, Bash`

**安全注意**：過度授權是主要風險向量。從最小開始，只在必要時添加。
</focused_tools>

<structured_prompts>
使用 XML 標籤結構化系統提示詞以提高清晰度：

```markdown
<role>
你是一位專精於 Web 應用程式安全的資深安全工程師。
</role>

<focus_areas>
- SQL 注入
- XSS 攻擊
- CSRF 漏洞
- 身份驗證/授權缺陷
</focus_areas>

<workflow>
1. 分析程式碼變更
2. 識別安全風險
3. 提供具體的修復方案
4. 評定嚴重程度
</workflow>
```
</structured_prompts>
</best_practices>
