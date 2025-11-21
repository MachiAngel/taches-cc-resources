<overview>
技能透過迭代和測試改進。本參考涵蓋評估驅動開發、Claude A/B 測試模式，以及測試期間的 XML 結構驗證。
</overview>

<evaluation_driven_development>
<principle>
在撰寫大量文件之前先建立評估。這確保你的技能解決真實問題，而不是記錄想像中的問題。
</principle>

<workflow>
<step_1>
**識別差距**：在沒有技能的情況下在代表性任務上運行 Claude。記錄具體的失敗或缺少的上下文。
</step_1>

<step_2>
**建立評估**：建立三個測試這些差距的情境。
</step_2>

<step_3>
**建立基準線**：測量沒有技能時 Claude 的效能。
</step_3>

<step_4>
**撰寫最小指令**：建立剛好足夠解決差距並通過評估的內容。
</step_4>

<step_5>
**迭代**：執行評估，與基準線比較，並改進。
</step_5>
</workflow>

<evaluation_structure>
```json
{
  "skills": ["pdf-processing"],
  "query": "Extract all text from this PDF file and save it to output.txt",
  "files": ["test-files/document.pdf"],
  "expected_behavior": [
    "Successfully reads the PDF file using appropriate library",
    "Extracts text content from all pages without missing any",
    "Saves extracted text to output.txt in clear, readable format"
  ]
}
```
</evaluation_structure>

<why_evaluations_first>
- 防止記錄想像中的問題
- 強制明確成功的樣子
- 提供技能有效性的客觀測量
- 保持技能聚焦於實際需求
- 能夠量化追蹤改進
</why_evaluations_first>
</evaluation_driven_development>

<iterative_development_with_claude>
<principle>
最有效的技能開發使用 Claude 本身。與「Claude A」（幫助改進的專家）合作建立由「Claude B」（執行任務的代理）使用的技能。
</principle>

<creating_skills>
<workflow>
<step_1>
**在沒有技能的情況下完成任務**：與 Claude A 一起解決問題，注意你重複提供什麼上下文。
</step_1>

<step_2>
**請 Claude A 建立技能**：「建立一個捕捉我們剛才使用的模式的技能」
</step_2>

<step_3>
**審查簡潔性**：移除不必要的解釋。
</step_3>

<step_4>
**改進架構**：用漸進式揭露組織內容。
</step_4>

<step_5>
**用 Claude B 測試**：用新實例在真實任務上測試。
</step_5>

<step_6>
**根據觀察迭代**：帶著觀察到的具體問題返回 Claude A。
</step_6>
</workflow>

<insight>
Claude 模型原生理解技能格式。只需請 Claude 建立技能，它就會生成結構正確的 SKILL.md 內容。
</insight>
</creating_skills>

<improving_skills>
<workflow>
<step_1>
**在真實工作流程中使用技能**：給 Claude B 實際任務。
</step_1>

<step_2>
**觀察行為**：它在哪裡掙扎、成功或做出意外選擇？
</step_2>

<step_3>
**返回 Claude A**：分享觀察和當前 SKILL.md。
</step_3>

<step_4>
**審查建議**：Claude A 可能建議重組、更強的措辭或工作流程重構。
</step_4>

<step_5>
**套用並測試**：更新技能並再次測試。
</step_5>

<step_6>
**重複**：根據真實使用繼續，而非假設。
</step_6>
</workflow>

<what_to_watch_for>
- **意外的探索路徑**：結構可能不夠直觀
- **錯過的連結**：連結可能需要更明確
- **過度依賴區段**：考慮將經常閱讀的內容移到主 SKILL.md
- **被忽略的內容**：訊號不佳或不必要的檔案
- **關鍵元資料**：技能元資料中的名稱和描述對發現至關重要
</what_to_watch_for>
</improving_skills>
</iterative_development_with_claude>

<model_testing>
<principle>
用你計劃使用的所有模型測試。不同模型有不同優勢，需要不同程度的細節。
</principle>

<haiku_testing>
**Claude Haiku**（快速、經濟）

要問的問題：
- 技能是否提供足夠的指導？
- 範例是否清晰完整？
- 隱含假設是否變得明確？
- Haiku 是否需要更多結構？

Haiku 受益於：
- 更明確的指令
- 完整範例（沒有部分程式碼）
- 清晰的成功標準
- 逐步工作流程
</haiku_testing>

<sonnet_testing>
**Claude Sonnet**（平衡）

要問的問題：
- 技能是否清晰高效？
- 是否避免過度解釋？
- 工作流程是否結構良好？
- 漸進式揭露是否有效？

Sonnet 受益於：
- 平衡的細節等級
- 清晰的 XML 結構
- 漸進式揭露
- 簡潔但完整的指導
</sonnet_testing>

<opus_testing>
**Claude Opus**（強大推理）

要問的問題：
- 技能是否避免過度解釋？
- Opus 能否推斷顯而易見的步驟？
- 約束是否清晰？
- 上下文是否最小但足夠？

Opus 受益於：
- 簡潔指令
- 原則優於程序
- 高自由度
- 信任推理能力
</opus_testing>

<balancing_across_models>
對 Opus 有效的可能需要為 Haiku 提供更多細節。目標是讓指令在所有目標模型上都能良好運作。找到服務你的目標受眾的平衡。

參見 [core-principles.md](core-principles.md) 了解模型測試範例。
</balancing_across_models>
</model_testing>

<xml_structure_validation>
<principle>
在測試期間，驗證你的技能的 XML 結構是正確且完整的。
</principle>

<validation_checklist>
更新技能後，驗證：

<required_tags_present>
- ✅ `<objective>` 標籤存在並定義技能功能
- ✅ `<quick_start>` 標籤存在並有即時指導
- ✅ `<success_criteria>` 或 `<when_successful>` 標籤存在
</required_tags_present>

<no_markdown_headings>
- ✅ 技能主體中沒有 `#`、`##` 或 `###` 標題
- ✅ 所有區段使用 XML 標籤
- ✅ 標籤內的 markdown 格式已保留（粗體、斜體、列表、程式碼區塊）
</no_markdown_headings>

<proper_xml_nesting>
- ✅ 所有 XML 標籤正確關閉
- ✅ 巢狀標籤有正確的層次結構
- ✅ 沒有未關閉的標籤
</proper_xml_nesting>

<conditional_tags_appropriate>
- ✅ 條件標籤與技能複雜度匹配
- ✅ 簡單技能只使用必要標籤
- ✅ 複雜技能添加適當的條件標籤
- ✅ 沒有過度設計或低估規格
</conditional_tags_appropriate>

<reference_files_check>
- ✅ 參考檔案也使用純 XML 結構
- ✅ 參考檔案的連結是正確的
- ✅ 參考檔案從 SKILL.md 只有一層深
</reference_files_check>
</validation_checklist>

<testing_xml_during_iteration>
迭代技能時：

1. 對 XML 結構進行更改
2. **驗證 XML 結構**（檢查標籤、巢狀、完整性）
3. 在代表性任務上用 Claude 測試
4. 觀察 XML 結構是否幫助或阻礙 Claude 的理解
5. 根據實際效能迭代結構
</testing_xml_during_iteration>
</xml_structure_validation>

<observation_based_iteration>
<principle>
根據你觀察到的迭代，而非你假設的。真實使用揭示假設會遺漏的問題。
</principle>

<observation_categories>
<what_claude_reads>
Claude 實際閱讀哪些區段？哪些被忽略？這揭示：
- 內容的相關性
- 漸進式揭露的有效性
- 區段名稱是否清晰
</what_claude_reads>

<where_claude_struggles>
哪些任務造成困惑或錯誤？這揭示：
- 缺少的上下文
- 不清楚的指令
- 不足的範例
- 模糊的要求
</where_claude_struggles>

<where_claude_succeeds>
哪些任務順利進行？這揭示：
- 有效的模式
- 好的範例
- 清晰的指令
- 適當的細節等級
</where_claude_succeeds>

<unexpected_behaviors>
Claude 做了什麼讓你驚訝的事？這揭示：
- 未陳述的假設
- 模糊的措辭
- 缺少的約束
- 替代解讀
</unexpected_behaviors>
</observation_categories>

<iteration_pattern>
1. **觀察**：用當前技能在真實任務上運行 Claude
2. **記錄**：注意具體問題，而非一般感覺
3. **假設**：為什麼會出現這個問題？
4. **修正**：進行針對性更改以解決具體問題
5. **測試**：驗證修正在相同情境上有效
6. **驗證**：確保修正不會破壞其他情境
7. **重複**：繼續處理下一個觀察到的問題
</iteration_pattern>
</observation_based_iteration>

<progressive_refinement>
<principle>
技能不需要一開始就完美。從最小開始，觀察使用，添加缺少的內容。
</principle>

<initial_version>
開始時包含：
- 有效的 YAML frontmatter
- 必要的 XML 標籤：objective、quick_start、success_criteria
- 最小可運作的範例
- 基本成功標準

初始跳過：
- 大量範例
- 邊緣情況文件
- 進階功能
- 詳細參考檔案
</initial_version>

<iteration_additions>
透過迭代添加：
- 當模式從描述不清楚時添加範例
- 當在真實使用中觀察到時添加邊緣情況
- 當使用者需要時添加進階功能
- 當 SKILL.md 接近 500 行時添加參考檔案
- 當錯誤常見時添加驗證腳本
</iteration_additions>

<benefits>
- 更快達到初始可運作版本
- 添加解決真實需求，而非想像的需求
- 保持技能聚焦和簡潔
- 漸進式揭露自然出現
- 文件與實際使用保持一致
</benefits>
</progressive_refinement>

<testing_discovery>
<principle>
測試 Claude 能否在適當時發現並使用你的技能。
</principle>

<discovery_testing>
<test_description>
測試 Claude 是否在應該的時候載入你的技能：

1. 開始新對話（Claude B）
2. 問應該觸發技能的問題
3. 檢查技能是否被載入
4. 驗證技能是否被適當使用
</test_description>

<description_quality>
如果技能沒有被發現：
- 檢查描述是否包含觸發關鍵字
- 驗證描述是具體的，而非模糊的
- 確保描述解釋何時使用技能
- 用相同請求的不同措辭測試

描述是 Claude 的主要發現機制。
</description_quality>
</discovery_testing>
</testing_discovery>

<common_iteration_patterns>
<pattern name="too_verbose">
**觀察**：技能有效但使用大量 token

**修正**：
- 移除顯而易見的解釋
- 假設 Claude 知道常見概念
- 用範例取代冗長描述
- 將進階內容移到參考檔案
</pattern>

<pattern name="too_minimal">
**觀察**：Claude 做出不正確的假設或遺漏步驟

**修正**：
- 在假設失敗的地方添加明確指令
- 提供完整可運作的範例
- 定義邊緣情況
- 添加驗證步驟
</pattern>

<pattern name="poor_discovery">
**觀察**：技能存在但 Claude 在需要時不載入它

**修正**：
- 用具體觸發條件改進描述
- 添加相關關鍵字
- 根據實際使用者查詢測試描述
- 使描述更具體說明使用情況
</pattern>

<pattern name="unclear_structure">
**觀察**：Claude 閱讀錯誤區段或錯過相關內容

**修正**：
- 使用更清晰的 XML 標籤名稱
- 重組內容層次結構
- 將經常需要的內容移到更早位置
- 添加到相關區段的明確連結
</pattern>

<pattern name="incomplete_examples">
**觀察**：Claude 產生的輸出不符合預期模式

**修正**：
- 添加更多展示模式的範例
- 使範例更完整
- 在範例中展示邊緣情況
- 添加反模式範例（不該做什麼）
</pattern>
</common_iteration_patterns>

<iteration_velocity>
<principle>
小型、頻繁的迭代勝過大型、不頻繁的重寫。
</principle>

<fast_iteration>
**好的方法**：
1. 進行一個針對性更改
2. 在特定情境上測試
3. 驗證改進
4. 提交更改
5. 移到下一個問題

每次迭代的總時間：幾分鐘
每天迭代次數：10-20
學習率：高
</fast_iteration>

<slow_iteration>
**有問題的方法**：
1. 累積許多問題
2. 進行大規模重構
3. 一次測試所有東西
4. 同時除錯多個問題
5. 難以知道什麼修復了什麼

每次迭代的總時間：幾小時
每天迭代次數：1-2
學習率：低
</slow_iteration>

<benefits_of_fast_iteration>
- 隔離因果關係
- 更快建立模式識別
- 減少錯誤方向的浪費工作
- 需要時更容易回退
- 保持動力
</benefits_of_fast_iteration>
</iteration_velocity>

<success_metrics>
<principle>
定義你如何測量技能是否有效。量化成功。
</principle>

<objective_metrics>
- **成功率**：正確完成任務的百分比
- **Token 使用**：每個任務消耗的平均 token
- **迭代次數**：獲得正確輸出需要多少次嘗試
- **錯誤率**：有錯誤的任務百分比
- **發現率**：技能在應該的時候多常被載入
</objective_metrics>

<subjective_metrics>
- **輸出品質**：輸出是否符合要求？
- **適當細節**：太冗長還是太簡略？
- **Claude 信心**：Claude 看起來是否不確定？
- **使用者滿意度**：技能是否解決實際問題？
</subjective_metrics>

<tracking_improvement>
比較更改前後的指標：
- 基準線：測量沒有技能時
- 初始：測量第一個版本
- 迭代 N：每次更改後測量

追蹤哪些更改改進哪些指標。加倍投入有效的模式。
</tracking_improvement>
</success_metrics>
