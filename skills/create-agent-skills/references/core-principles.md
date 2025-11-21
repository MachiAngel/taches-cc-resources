<overview>
核心原則指導技能撰寫決策。這些原則確保技能在不同模型和使用情境下高效、有效且易於維護。
</overview>

<xml_structure_principle>
<description>
技能使用純 XML 結構以確保一致的解析、高效的 token 使用和改進的 Claude 效能。
</description>

<why_xml>
<consistency>
XML 在所有技能中強制執行一致的結構。所有技能對相同目的使用相同的標籤名稱：
- `<objective>` 始終定義技能的功能
- `<quick_start>` 始終提供即時指導
- `<success_criteria>` 始終定義完成標準

這種一致性使技能可預測且易於維護。
</consistency>

<parseability>
XML 提供明確的邊界和語義意義。Claude 可以可靠地：
- 識別區段邊界（內容開始和結束的位置）
- 理解內容目的（每個區段扮演什麼角色）
- 跳過無關區段（漸進式揭露）
- 程式化解析（驗證工具可以檢查結構）

Markdown 標題只是視覺格式。Claude 必須從標題文字推斷意義，這不太可靠。
</parseability>

<token_efficiency>
XML 標籤比 markdown 標題更高效：

**Markdown 標題**：
```markdown
## Quick start
## Workflow
## Advanced features
## Success criteria
```
總計：約 20 個 token，對 Claude 沒有語義意義

**XML 標籤**：
```xml
<quick_start>
<workflow>
<advanced_features>
<success_criteria>
```
總計：約 15 個 token，內建語義意義

節省在整個生態系統的所有技能中累積。
</token_efficiency>

<claude_performance>
Claude 使用純 XML 表現更好，因為：
- 明確的區段邊界減少解析錯誤
- 語義標籤直接傳達意圖（無需推斷）
- 巢狀標籤建立清晰的層次結構
- 技能間一致的結構減少認知負擔
- 漸進式揭露更可靠地運作

純 XML 結構不僅是風格偏好——它是效能優化。
</claude_performance>
</why_xml>

<critical_rule>
**從技能主體內容中移除所有 markdown 標題（#、##、###）。** 用語義 XML 標籤取代。保留內容中的 markdown 格式（粗體、斜體、列表、程式碼區塊、連結）。
</critical_rule>

<required_tags>
每個技能必須有：
- `<objective>` - 技能的功能和重要性
- `<quick_start>` - 立即可行的指導
- `<success_criteria>` 或 `<when_successful>` - 如何知道成功了

參見 [use-xml-tags.md](use-xml-tags.md) 了解條件標籤和智慧規則。
</required_tags>
</xml_structure_principle>

<conciseness_principle>
<description>
上下文視窗是共享的。你的技能與系統提示詞、對話歷史、其他技能的元資料和實際請求共享它。
</description>

<guidance>
只添加 Claude 沒有的上下文。質疑每條資訊：
- 「Claude 真的需要這個解釋嗎？」
- 「我可以假設 Claude 知道這個嗎？」
- 「這段文字值得它的 token 成本嗎？」

假設 Claude 很聰明。不要解釋顯而易見的概念。
</guidance>

<concise_example>
**簡潔**（約 50 個 token）：
```xml
<quick_start>
使用 pdfplumber 提取 PDF 文字：

```python
import pdfplumber

with pdfplumber.open("file.pdf") as pdf:
    text = pdf.pages[0].extract_text()
```
</quick_start>
```

**冗長**（約 150 個 token）：
```xml
<quick_start>
PDF 檔案是用於文件的常見檔案格式。要從中提取文字，我們將使用一個名為 pdfplumber 的 Python 函式庫。首先，你需要導入函式庫，然後使用 open 方法開啟 PDF 檔案，最後從每頁提取文字。以下是如何做：

```python
import pdfplumber

with pdfplumber.open("file.pdf") as pdf:
    text = pdf.pages[0].extract_text()
```

這段程式碼開啟 PDF 並從第一頁提取文字。
</quick_start>
```

簡潔版本假設 Claude 知道什麼是 PDF、理解 Python 導入，並能閱讀程式碼。所有這些假設都是正確的。
</concise_example>

<when_to_elaborate>
在以下情況添加解釋：
- 概念是領域特定的（不是一般程式設計知識）
- 模式是非顯而易見或違反直覺的
- 上下文以微妙的方式影響行為
- 權衡需要判斷

不要為以下內容添加解釋：
- 常見程式設計概念（迴圈、函式、導入）
- 標準函式庫使用（讀取檔案、發出 HTTP 請求）
- 眾所周知的工具（git、npm、pip）
- 顯而易見的下一步
</when_to_elaborate>
</conciseness_principle>

<degrees_of_freedom_principle>
<description>
將特定性等級匹配到任務的脆弱性和可變性。對創意任務給予 Claude 更多自由，對脆弱操作給予較少自由。
</description>

<high_freedom>
<when>
- 多種方法都有效
- 決策取決於上下文
- 啟發式方法指導方法
- 歡迎創意解決方案
</when>

<example>
```xml
<objective>
審查程式碼的品質、錯誤和可維護性。
</objective>

<workflow>
1. 分析程式碼結構和組織
2. 檢查潛在錯誤或邊緣情況
3. 建議改進可讀性和可維護性
4. 驗證是否符合專案慣例
</workflow>

<success_criteria>
- 識別所有主要問題
- 建議是可行動和具體的
- 審查平衡讚揚和批評
</success_criteria>
```

Claude 可以自由根據程式碼需要調整審查。
</example>
</high_freedom>

<medium_freedom>
<when>
- 存在首選模式
- 某些變化是可接受的
- 配置影響行為
- 模板可以調整
</when>

<example>
```xml
<objective>
生成具有可自訂格式和區段的報告。
</objective>

<report_template>
使用此模板並根據需要自訂：

```python
def generate_report(data, format="markdown", include_charts=True):
    # 處理資料
    # 以指定格式生成輸出
    # 可選擇性地包含視覺化
```
</report_template>

<success_criteria>
- 報告包含所有必要區段
- 格式符合使用者偏好
- 資料準確呈現
</success_criteria>
```

Claude 可以根據需求自訂模板。
</example>
</medium_freedom>

<low_freedom>
<when>
- 操作脆弱且容易出錯
- 一致性至關重要
- 必須遵循特定順序
- 偏離會導致失敗
</when>

<example>
```xml
<objective>
使用精確順序執行資料庫遷移以防止資料遺失。
</objective>

<workflow>
精確執行此腳本：

```bash
python scripts/migrate.py --verify --backup
```

**不要修改指令或添加額外標誌。**
</workflow>

<success_criteria>
- 遷移無錯誤完成
- 遷移前已建立備份
- 驗證確認資料完整性
</success_criteria>
```

Claude 必須遵循精確指令，不做變動。
</example>
</low_freedom>

<matching_specificity>
關鍵是將特定性匹配到脆弱性：

- **脆弱操作**（資料庫遷移、支付處理、安全性）：低自由度，精確指令
- **標準操作**（API 呼叫、檔案處理、資料轉換）：中等自由度，首選模式但有彈性
- **創意操作**（程式碼審查、內容生成、分析）：高自由度，啟發式和原則

不匹配的特定性會導致問題：
- 脆弱任務上太多自由 → 錯誤和失敗
- 創意任務上太少自由 → 僵化、次優輸出
</matching_specificity>
</degrees_of_freedom_principle>

<model_testing_principle>
<description>
技能作為模型的增強，因此有效性取決於底層模型。對 Opus 有效的可能需要為 Haiku 提供更多細節。
</description>

<testing_across_models>
用你計劃使用的所有模型測試你的技能：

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
</testing_across_models>

<balancing_across_models>
目標是讓指令在所有目標模型上都能良好運作：

**良好平衡**：
```xml
<quick_start>
使用 pdfplumber 提取文字：

```python
import pdfplumber
with pdfplumber.open("file.pdf") as pdf:
    text = pdf.pages[0].extract_text()
```

對於需要 OCR 的掃描 PDF，改用 pdf2image 配合 pytesseract。
</quick_start>
```

這對所有模型都有效：
- Haiku 得到完整可運作的範例
- Sonnet 得到清晰的預設值和逃生艙口
- Opus 得到足夠的上下文而不過度解釋

**對 Haiku 太簡略**：
```xml
<quick_start>
使用 pdfplumber 提取文字。
</quick_start>
```

**對 Opus 太冗長**：
```xml
<quick_start>
PDF 檔案是包含文字的文件。要提取該文字，我們使用一個名為 pdfplumber 的函式庫。首先，在你的 Python 檔案頂部導入函式庫。然後，使用 pdfplumber.open() 方法開啟 PDF 檔案。這會返回一個 PDF 物件。存取 pages 屬性以獲取頁面列表。每個頁面都有一個 extract_text() 方法，返回文字內容...
</quick_start>
```
</balancing_across_models>

<iterative_improvement>
1. 從中等細節等級開始
2. 用目標模型測試
3. 觀察模型在哪裡掙扎或成功
4. 根據實際效能調整
5. 重新測試並迭代

不要為單一模型優化。找到在你的目標模型間都有效的平衡。
</iterative_improvement>
</model_testing_principle>

<progressive_disclosure_principle>
<description>
SKILL.md 作為概覽。參考檔案包含細節。Claude 只在需要時載入參考檔案。
</description>

<token_efficiency>
漸進式揭露保持 token 使用與任務複雜度成比例：

- 簡單任務：只載入 SKILL.md（約 500 個 token）
- 中等任務：載入 SKILL.md + 一個參考檔案（約 1000 個 token）
- 複雜任務：載入 SKILL.md + 多個參考檔案（約 2000 個 token）

沒有漸進式揭露，每個任務都會載入所有內容，不管是否需要。
</token_efficiency>

<implementation>
- 保持 SKILL.md 在 500 行以下
- 將詳細內容分割到參考檔案
- 從 SKILL.md 保持參考檔案只有一層深
- 從相關區段連結到參考檔案
- 使用描述性的參考檔案名稱

參見 [skill-structure.md](skill-structure.md) 了解漸進式揭露模式。
</implementation>
</progressive_disclosure_principle>

<validation_principle>
<description>
驗證腳本是力量倍增器。它們捕捉 Claude 可能遺漏的錯誤並提供可行動的回饋。
</description>

<characteristics>
好的驗證腳本：
- 提供詳細、具體的錯誤訊息
- 當某些東西無效時顯示可用的有效選項
- 精確定位問題的確切位置
- 建議可行動的修正
- 是確定性且可靠的

參見 [workflows-and-validation.md](workflows-and-validation.md) 了解驗證模式。
</characteristics>
</validation_principle>

<principle_summary>
<xml_structure>
使用純 XML 結構以確保一致性、可解析性和 Claude 效能。必要標籤：objective、quick_start、success_criteria。
</xml_structure>

<conciseness>
只添加 Claude 沒有的上下文。假設 Claude 很聰明。質疑每條內容。
</conciseness>

<degrees_of_freedom>
將特定性匹配到脆弱性。創意任務高自由度，脆弱操作低自由度，標準工作中等自由度。
</degrees_of_freedom>

<model_testing>
用所有目標模型測試。平衡細節等級以在 Haiku、Sonnet 和 Opus 間都有效。
</model_testing>

<progressive_disclosure>
保持 SKILL.md 簡潔。將細節分割到參考檔案。只在需要時載入參考檔案。
</progressive_disclosure>

<validation>
使驗證腳本詳細且具體。用可行動的回饋及早捕捉錯誤。
</validation>
</principle_summary>
