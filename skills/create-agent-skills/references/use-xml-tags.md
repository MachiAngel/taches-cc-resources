<overview>
技能使用純 XML 結構以確保一致的解析、高效的 token 使用和改進的 Claude 效能。本參考定義技能撰寫所需和條件性的 XML 標籤，以及標籤選擇的智慧規則。
</overview>

<critical_rule>
**從技能主體內容中移除所有 markdown 標題（#、##、###）。** 用語義 XML 標籤取代。保留內容中的 markdown 格式（粗體、斜體、列表、程式碼區塊、連結）。
</critical_rule>

<required_tags>
每個技能必須有這三個標籤：

<tag name="objective">
**目的**：技能的功能和重要性。設定上下文和範圍。

**內容**：1-3 段解釋技能的目的、領域和價值主張。

**範例**：
```xml
<objective>
使用 Python 函式庫從 PDF 檔案中提取文字和表格、填寫表單並合併文件。本技能提供常見 PDF 操作的模式，無需外部服務或 API。
</objective>
```
</tag>

<tag name="quick_start">
**目的**：立即可行的指導。讓 Claude 快速開始而不需閱讀進階區段。

**內容**：最小可運作的範例、基本指令或基本使用模式。

**範例**：
```xml
<quick_start>
使用 pdfplumber 提取文字：

```python
import pdfplumber
with pdfplumber.open("file.pdf") as pdf:
    text = pdf.pages[0].extract_text()
```
</quick_start>
```
</tag>

<tag name="success_criteria">
**目的**：如何知道任務成功了。定義完成標準。

**替代名稱**：`<when_successful>`（使用較適合的那個）

**內容**：成功執行的清晰標準、驗證步驟或預期輸出。

**範例**：
```xml
<success_criteria>
結構良好的技能具有：

- 有效的 YAML frontmatter，包含描述性名稱和描述
- 純 XML 結構，主體中無 markdown 標題
- 必要標籤：objective、quick_start、success_criteria
- 漸進式揭露（SKILL.md < 500 行，細節在參考檔案中）
- 基於觀察到的行為進行真實世界測試和迭代
</success_criteria>
```
</tag>
</required_tags>

<conditional_tags>
根據技能複雜度和領域需求添加這些標籤：

<tag name="context">
**何時使用**：Claude 在開始之前需要的背景或情境資訊。

**範例**：
```xml
<context>
Facebook Marketing API 使用層次結構：Account → Campaign → Ad Set → Ad。每個層級有不同的配置選項並需要特定權限。在進行變更之前始終驗證 API 存取權限。
</context>
```
</tag>

<tag name="workflow">
**何時使用**：逐步程序、順序操作、多步驟流程。

**替代名稱**：`<process>`

**範例**：
```xml
<workflow>
1. **分析表單**：執行 analyze_form.py 提取欄位定義
2. **建立欄位映射**：編輯 fields.json 並填入值
3. **驗證映射**：執行 validate_fields.py
4. **填寫表單**：執行 fill_form.py
5. **驗證輸出**：檢查生成的 PDF
</workflow>
```
</tag>

<tag name="advanced_features">
**何時使用**：大多數使用者不需要的深入主題（漸進式揭露）。

**範例**：
```xml
<advanced_features>
**自訂樣式**：參見 [styling.md](styling.md)
**模板繼承**：參見 [templates.md](templates.md)
**API 參考**：參見 [reference.md](reference.md)
</advanced_features>
```
</tag>

<tag name="validation">
**何時使用**：具有驗證步驟、品質檢查或驗證腳本的技能。

**範例**：
```xml
<validation>
更改後，立即驗證：

```bash
python scripts/validate.py output_dir/
```

只有在驗證通過時才繼續。如果發生錯誤，在繼續之前審查並修復。
</validation>
```
</tag>

<tag name="examples">
**何時使用**：多樣本學習、輸入/輸出配對、展示模式。

**範例**：
```xml
<examples>
<example number="1">
<input>使用者點擊註冊按鈕</input>
<output>track('signup_initiated', { source: 'homepage' })</output>
</example>

<example number="2">
<input>購買完成</input>
<output>track('purchase', { value: 49.99, currency: 'USD' })</output>
</example>
</examples>
```
</tag>

<tag name="anti_patterns">
**何時使用**：Claude 應該避免的常見錯誤。

**範例**：
```xml
<anti_patterns>
<pitfall name="vague_descriptions">
- ❌ 「幫助處理文件」
- ✅ 「從 PDF 檔案中提取文字和表格」
</pitfall>

<pitfall name="too_many_options">
- ❌ 「你可以使用 pypdf，或 pdfplumber，或 PyMuPDF...」
- ✅ 「使用 pdfplumber 提取文字。對於 OCR，改用 pytesseract。」
</pitfall>
</anti_patterns>
```
</tag>

<tag name="security_checklist">
**何時使用**：具有安全影響的技能（API 金鑰、支付、認證）。

**範例**：
```xml
<security_checklist>
- 永遠不要記錄 API 金鑰或 token
- 始終使用環境變數儲存憑證
- 在 API 呼叫之前驗證所有使用者輸入
- 對所有外部請求使用 HTTPS
- 在繼續之前檢查 API 回應狀態
</security_checklist>
```
</tag>

<tag name="testing">
**何時使用**：測試工作流程、測試模式或驗證步驟。

**範例**：
```xml
<testing>
用所有目標模型測試（Haiku、Sonnet、Opus）：

1. 在代表性任務上執行技能
2. 觀察 Claude 在哪裡掙扎或成功
3. 根據實際行為迭代
4. 更改後驗證 XML 結構
</testing>
```
</tag>

<tag name="common_patterns">
**何時使用**：程式碼範例、配方或可重複使用的模式。

**範例**：
```xml
<common_patterns>
<pattern name="error_handling">
```python
try:
    result = process_file(path)
except FileNotFoundError:
    print(f"File not found: {path}")
except Exception as e:
    print(f"Error: {e}")
```
</pattern>
</common_patterns>
```
</tag>

<tag name="reference_guides">
**何時使用**：詳細參考檔案的連結（漸進式揭露）。

**替代名稱**：`<detailed_references>`

**範例**：
```xml
<reference_guides>
更深入的主題，請參見參考檔案：

**API 操作**：[references/api-operations.md](references/api-operations.md)
**安全模式**：[references/security.md](references/security.md)
**疑難排解**：[references/troubleshooting.md](references/troubleshooting.md)
</reference_guides>
```
</tag>
</conditional_tags>

<intelligence_rules>
<decision_tree>
**簡單技能**（單一領域、簡單）：
- 只使用必要標籤：objective、quick_start、success_criteria
- 範例：文字提取、檔案格式轉換、簡單計算

**中等技能**（多種模式、有些複雜度）：
- 必要標籤 + 按需添加工作流程/範例
- 範例：帶步驟的文件處理、帶配置的 API 整合

**複雜技能**（多個領域、安全性、API）：
- 必要標籤 + 適當的條件標籤
- 範例：支付處理、認證系統、帶驗證的多步驟工作流程
</decision_tree>

<principle>
不要過度設計簡單技能。不要低估複雜技能的規格。根據實際複雜度和使用者需求匹配標籤選擇。
</principle>

<when_to_add_conditional>
問這些問題：

- **需要上下文？** → 添加 `<context>`
- **多步驟流程？** → 添加 `<workflow>` 或 `<process>`
- **要隱藏的進階主題？** → 添加 `<advanced_features>` + 參考檔案
- **需要驗證？** → 添加 `<validation>`
- **需要模式展示？** → 添加 `<examples>`
- **常見錯誤？** → 添加 `<anti_patterns>`
- **安全考量？** → 添加 `<security_checklist>`
- **測試指導？** → 添加 `<testing>`
- **程式碼配方？** → 添加 `<common_patterns>`
- **深入參考？** → 添加 `<reference_guides>`
</when_to_add_conditional>
</intelligence_rules>

<xml_vs_markdown_headings>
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
</token_efficiency>

<parsing_accuracy>
XML 提供明確的邊界和語義意義。Claude 可以可靠地：
- 識別區段邊界
- 理解內容目的
- 跳過無關區段
- 程式化解析

Markdown 標題只是視覺格式。Claude 必須從標題文字推斷意義。
</parsing_accuracy>

<consistency>
XML 在所有技能中強制執行一致的結構。所有技能對相同目的使用相同的標籤名稱。使以下更容易：
- 程式化驗證技能結構
- 跨技能學習模式
- 維持一致的品質
</consistency>
</xml_vs_markdown_headings>

<nesting_guidelines>
<proper_nesting>
XML 標籤可以巢狀用於層次結構內容：

```xml
<examples>
<example number="1">
<input>使用者輸入在這裡</input>
<output>預期輸出在這裡</output>
</example>

<example number="2">
<input>另一個輸入</input>
<output>另一個輸出</output>
</example>
</examples>
```
</proper_nesting>

<closing_tags>
始終正確關閉標籤：

✅ 好：
```xml
<objective>
內容在這裡
</objective>
```

❌ 不好：
```xml
<objective>
內容在這裡
```
</closing_tags>

<tag_naming>
使用描述性、語義化的名稱：
- `<workflow>` 而不是 `<steps>`
- `<success_criteria>` 而不是 `<done>`
- `<anti_patterns>` 而不是 `<dont_do>`

在你的技能中保持一致。如果你使用 `<workflow>`，不要也對相同目的使用 `<process>`。
</tag_naming>
</nesting_guidelines>

<anti_pattern>
**不要在技能主體內容中使用 markdown 標題。**

❌ 不好（混合方法）：
```markdown
# PDF 處理

## 快速開始

使用 pdfplumber 提取文字...

## 進階功能

表單填寫...
```

✅ 好（純 XML）：
```markdown
<objective>
PDF 處理，包含文字提取、表單填寫和合併。
</objective>

<quick_start>
使用 pdfplumber 提取文字...
</quick_start>

<advanced_features>
表單填寫...
</advanced_features>
```
</anti_pattern>

<benefits>
<benefit type="clarity">
用明確的邊界清楚分離不同區段
</benefit>

<benefit type="accuracy">
減少解析錯誤。Claude 確切知道區段開始和結束的位置。
</benefit>

<benefit type="flexibility">
不需重寫即可輕鬆尋找、添加、移除或修改區段
</benefit>

<benefit type="parseability">
程式化提取特定區段用於驗證或分析
</benefit>

<benefit type="efficiency">
與 markdown 標題相比較低的 token 使用
</benefit>

<benefit type="consistency">
整個生態系統中所有技能的標準化結構
</benefit>
</benefits>

<combining_with_other_techniques>
XML 標籤與其他提示詞技術配合良好：

**多樣本學習**：
```xml
<examples>
<example number="1">...</example>
<example number="2">...</example>
</examples>
```

**思維鏈**：
```xml
<thinking>
分析問題...
</thinking>

<answer>
基於分析...
</answer>
```

**模板提供**：
```xml
<template>
```markdown
# 報告標題

## 摘要
...
```
</template>
```

**參考資料**：
```xml
<schema>
{
  "field": "type"
}
</schema>
```
</combining_with_other_techniques>

<tag_reference_pattern>
當參考標籤中的內容時，使用標籤名稱：

「使用 `<schema>` 標籤中的 schema...」
「遵循 `<workflow>` 中的工作流程...」
「參見 `<examples>` 中的範例...」

這使結構自我記錄。
</tag_reference_pattern>
