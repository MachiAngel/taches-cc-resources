<overview>
按目的組織的需求蒐集情境問題。使用 AskUserQuestion 工具搭配這些範本。
</overview>

<universal_questions>

<topic_identifier>
當主題從描述中不明顯時：
```yaml
header: "主題"
question: "這是針對什麼主題/功能？（用於檔案命名）"
# 讓使用者透過「其他」選項提供
# 強制 kebab-case（將空格轉換為連字號）
```
</topic_identifier>

<chain_reference>
當找到現有的研究/計畫檔案時：
```yaml
header: "參考"
question: "此提示詞是否應參考任何現有的研究或計畫？"
options:
  - "{file1}" - 在 .prompts/{folder1}/ 中找到
  - "{file2}" - 在 .prompts/{folder2}/ 中找到
  - "無" - 從頭開始，不參考現有檔案
multiSelect: true
```
</chain_reference>

</universal_questions>

<do_questions>

<artifact_type>
當不清楚要建立什麼時：
```yaml
header: "輸出類型"
question: "你要建立什麼？"
options:
  - "程式碼/功能" - 軟體實作
  - "文件/內容" - 書面材料、文件
  - "設計/規格" - 架構、線框圖、規格說明
  - "設定" - 設定檔、基礎設施設定
```
</artifact_type>

<scope_completeness>
當完成度不清楚時：
```yaml
header: "範圍"
question: "需要什麼完成度？"
options:
  - "正式環境就緒" - 交付給使用者，需要打磨和測試
  - "可運作的原型" - 功能性但可接受粗糙邊緣
  - "概念驗證" - 最小可行展示
```
</scope_completeness>

<approach_patterns>
當實作方法不清楚時：
```yaml
header: "方法"
question: "有任何特定的模式或限制嗎？"
options:
  - "遵循現有模式" - 配合當前程式碼庫風格
  - "最佳實踐" - 現代、推薦的方法
  - "特定需求" - 我有要指定的限制
```
</approach_patterns>

<testing_requirements>
當驗證需求不清楚時：
```yaml
header: "測試"
question: "需要什麼測試？"
options:
  - "完整測試覆蓋" - 單元、整合、端對端測試
  - "核心功能" - 測試關鍵路徑
  - "手動驗證" - 不需要自動化測試
```
</testing_requirements>

<integration_points>
對於連接到現有程式碼的功能：
```yaml
header: "整合"
question: "這如何與現有程式碼整合？"
options:
  - "新模組" - 獨立，最小整合
  - "擴展現有" - 添加到當前實作
  - "取代現有" - 取代當前實作
```
</integration_points>

</do_questions>

<plan_questions>

<plan_purpose>
計畫導向什麼：
```yaml
header: "計畫用途"
question: "此計畫導向什麼？"
options:
  - "實作" - 分解如何建構某物
  - "決策" - 權衡選項，選擇方法
  - "流程" - 定義工作流程或方法論
```
</plan_purpose>

<plan_format>
如何結構化輸出：
```yaml
header: "格式"
question: "什麼格式最適合？"
options:
  - "分階段路線圖" - 帶里程碑的順序階段
  - "檢查清單/任務" - 可執行的項目
  - "決策框架" - 標準、權衡、建議
```
</plan_format>

<constraints>
什麼限制計畫：
```yaml
header: "限制"
question: "計畫應考慮什麼限制？"
options:
  - "技術" - 技術棧限制、依賴、相容性
  - "資源" - 團隊能力、可用專業知識
  - "需求" - 必要條件、合規性、標準
multiSelect: true
```
</constraints>

<granularity>
需要的詳細程度：
```yaml
header: "粒度"
question: "計畫應該多詳細？"
options:
  - "高層級階段" - 主要里程碑，靈活執行
  - "詳細任務" - 具體可執行項目
  - "提示詞就緒" - 每個階段是一個要執行的提示詞
```
</granularity>

<dependencies>
什麼存在 vs 什麼需要建立：
```yaml
header: "依賴"
question: "什麼已經存在？"
options:
  - "全新" - 從頭開始
  - "現有程式碼庫" - 建立在當前程式碼之上
  - "研究完成" - 發現已準備好用於規劃
```
</dependencies>

</plan_questions>

<research_questions>

<research_depth>
多全面：
```yaml
header: "深度"
question: "研究應該多深入？"
options:
  - "概覽" - 高層級理解、關鍵概念
  - "全面" - 詳細探索、多角度
  - "詳盡" - 所有可用資訊、包含邊界情況
```
</research_depth>

<source_priorities>
在哪裡查找：
```yaml
header: "來源"
question: "應優先什麼來源？"
options:
  - "官方文件" - 主要來源、權威參考
  - "社群" - 部落格文章、教學、真實世界範例
  - "最新" - 2024-2025 來源、最前沿
multiSelect: true
```
</source_priorities>

<output_format>
如何呈現發現：
```yaml
header: "輸出"
question: "發現應如何結構化？"
options:
  - "摘要加關鍵點" - 簡潔、可執行的要點
  - "詳細分析" - 深入，包含範例和比較
  - "參考文件" - 組織以便未來查找
```
</output_format>

<research_focus>
當主題廣泛時：
```yaml
header: "焦點"
question: "什麼方面最重要？"
options:
  - "如何運作" - 概念、架構、內部原理
  - "如何使用" - 模式、範例、最佳實踐
  - "權衡" - 優缺點、替代方案、比較
```
</research_focus>

<evaluation_criteria>
用於比較研究：
```yaml
header: "標準"
question: "什麼標準對評估最重要？"
options:
  - "效能" - 速度、可擴展性、效率
  - "開發者體驗" - 易用性、文件、社群
  - "安全性" - 漏洞、合規性、最佳實踐
  - "成本" - 定價、資源使用、維護
multiSelect: true
```
</evaluation_criteria>

</research_questions>

<refine_questions>

<target_selection>
當存在多個輸出時：
```yaml
header: "目標"
question: "應該精煉哪個輸出？"
options:
  - "{file1}" - 在 .prompts/{folder1}/ 中
  - "{file2}" - 在 .prompts/{folder2}/ 中
  # 列出現有的研究/計畫輸出
```
</target_selection>

<feedback_type>
什麼類型的改進：
```yaml
header: "改進"
question: "需要改進什麼？"
options:
  - "深化分析" - 添加更多細節、範例或嚴謹性
  - "擴展範圍" - 涵蓋額外領域或主題
  - "更正錯誤" - 修復事實錯誤或過時資訊
  - "重新結構" - 重新組織以提高清晰度或可用性
```
</feedback_type>

<specific_feedback>
選擇類型後，蒐集詳情：
```yaml
header: "詳情"
question: "具體應該改進什麼？"
# 讓使用者透過「其他」選項提供
# 這是驅動精煉提示詞的核心回饋
```
</specific_feedback>

<preservation>
要保留什麼：
```yaml
header: "保留"
question: "什麼運作良好應該保留？"
options:
  - "結構" - 保持整體組織
  - "建議" - 保持結論
  - "程式碼範例" - 保持實作模式
  - "除回饋領域外的一切" - 只更改指定的內容
```
</preservation>

</refine_questions>

<question_rules>
- 只詢問真正的缺口 - 不要詢問已經陳述的內容
- 每輪最多 2-4 個問題 - 避免壓倒性
- 每個選項需要描述 - 解釋含義
- 偏好選項而非自由文字 - 當選擇是可知的時候
- 使用者始終可以選擇「其他」- 用於自訂輸入
- 按目的路由 - 主要關卡後使用目的專屬問題
</question_rules>
