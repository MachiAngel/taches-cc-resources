<overview>
本參考記錄技能撰寫的常見模式，包括模板、範例、術語一致性和反模式。所有模式使用純 XML 結構。
</overview>

<template_pattern>
<description>
為輸出格式提供模板。根據你的需求匹配嚴格程度。
</description>

<strict_requirements>
當輸出格式必須精確一致時使用：

```xml
<report_structure>
始終使用這個精確的模板結構：

```markdown
# [分析標題]

## 執行摘要
[關鍵發現的單段概述]

## 主要發現
- 發現 1 及支持資料
- 發現 2 及支持資料
- 發現 3 及支持資料

## 建議
1. 具體可行動的建議
2. 具體可行動的建議
```
</report_structure>
```

**何時使用**：合規報告、標準化格式、自動化處理
</strict_requirements>

<flexible_guidance>
當 Claude 應該根據上下文調整格式時使用：

```xml
<report_structure>
這是一個合理的預設格式，但請使用你的最佳判斷：

```markdown
# [分析標題]

## 執行摘要
[概述]

## 主要發現
[根據你發現的內容調整區段]

## 建議
[根據具體上下文調整]
```

根據具體分析類型按需調整區段。
</report_structure>
```

**何時使用**：探索性分析、依上下文而定的格式、創意任務
</flexible_guidance>
</template_pattern>

<examples_pattern>
<description>
對於輸出品質取決於看到範例的技能，提供輸入/輸出配對。
</description>

<commit_messages_example>
```xml
<objective>
生成遵循約定式提交格式的提交訊息。
</objective>

<commit_message_format>
生成遵循這些範例的提交訊息：

<example number="1">
<input>添加了使用 JWT token 的使用者認證</input>
<output>
```
feat(auth): implement JWT-based authentication

Add login endpoint and token validation middleware
```
</output>
</example>

<example number="2">
<input>修復了報告中日期顯示不正確的錯誤</input>
<output>
```
fix(reports): correct date formatting in timezone conversion

Use UTC timestamps consistently across report generation
```
</output>
</example>

遵循此風格：type(scope): 簡短描述，然後詳細說明。
</commit_message_format>
```
</commit_messages_example>

<when_to_use>
- 輸出格式有文字說明無法捕捉的細微差別
- 模式識別比規則遵循更容易
- 範例展示邊緣情況
- 多樣本學習提高品質
</when_to_use>
</examples_pattern>

<consistent_terminology>
<principle>
選擇一個術語並在整個技能中使用它。不一致的術語會混淆 Claude 並降低執行品質。
</principle>

<good_example>
一致的使用：
- 始終使用「API 端點」（不混用「URL」、「API 路由」、「路徑」）
- 始終使用「欄位」（不混用「框」、「元素」、「控制項」）
- 始終使用「提取」（不混用「拉取」、「取得」、「檢索」）

```xml
<objective>
使用欄位映射從 API 端點提取資料。
</objective>

<quick_start>
1. 識別 API 端點
2. 將回應欄位映射到你的 schema
3. 提取欄位值
</quick_start>
```
</good_example>

<bad_example>
不一致的使用造成混淆：

```xml
<objective>
使用元素映射從 API 路由拉取資料。
</objective>

<quick_start>
1. 識別 URL
2. 將回應框映射到你的 schema
3. 檢索控制項值
</quick_start>
```

Claude 現在必須解讀：「API 路由」和「URL」是同一個東西嗎？「欄位」、「框」、「元素」和「控制項」是同一個東西嗎？
</bad_example>

<implementation>
1. 在技能開發早期選擇術語
2. 在 `<objective>` 或 `<context>` 中記錄關鍵術語
3. 使用尋找/取代確保一致性
4. 審查參考檔案以確保使用一致
</implementation>
</consistent_terminology>

<provide_default_with_escape_hatch>
<principle>
提供帶有逃生艙口的預設方法用於特殊情況，而不是一系列替代方案。太多選項會癱瘓決策。
</principle>

<good_example>
清晰的預設值帶逃生艙口：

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
</good_example>

<bad_example>
太多選項造成決策癱瘓：

```xml
<quick_start>
你可以使用這些函式庫中的任何一個：

- **pypdf**：適合基本提取
- **pdfplumber**：更適合表格
- **PyMuPDF**：更快但更複雜
- **pdf2image**：用於掃描文件
- **pdfminer**：低階控制
- **tabula-py**：專注於表格

根據你的需求選擇。
</quick_start>
```

Claude 現在必須在開始之前研究和比較所有選項。這浪費 token 和時間。
</bad_example>

<implementation>
1. 推薦一種預設方法
2. 解釋何時使用預設值（暗示：大多數時候）
3. 為邊緣情況添加一個逃生艙口
4. 如果真的需要多個替代方案，連結到進階參考
</implementation>
</provide_default_with_escape_hatch>

<anti_patterns>
<description>
撰寫技能時應避免的常見錯誤。
</description>

<pitfall name="markdown_headings_in_body">
❌ **不好**：在技能主體中使用 markdown 標題：

```markdown
# PDF 處理

## 快速開始
使用 pdfplumber 提取文字...

## 進階功能
表單填寫需要額外設定...
```

✅ **好**：使用純 XML 結構：

```xml
<objective>
PDF 處理，包含文字提取、表單填寫和合併功能。
</objective>

<quick_start>
使用 pdfplumber 提取文字...
</quick_start>

<advanced_features>
表單填寫需要額外設定...
</advanced_features>
```

**為什麼重要**：XML 提供語義意義、可靠解析和 token 效率。
</pitfall>

<pitfall name="vague_descriptions">
❌ **不好**：
```yaml
description: 幫助處理文件
```

✅ **好**：
```yaml
description: 從 PDF 檔案中提取文字和表格，填寫表單，合併文件。適用於處理 PDF 檔案或當使用者提及 PDF、表單或文件提取時使用。
```

**為什麼重要**：模糊的描述阻止 Claude 適當地發現和使用技能。
</pitfall>

<pitfall name="inconsistent_pov">
❌ **不好**：
```yaml
description: 我可以幫你處理 Excel 檔案並生成報告
```

✅ **好**：
```yaml
description: 處理 Excel 檔案並生成報告。適用於分析試算表或 .xlsx 檔案時使用。
```

**為什麼重要**：技能必須使用第三人稱。第一/第二人稱破壞技能元資料模式。
</pitfall>

<pitfall name="wrong_naming_convention">
❌ **不好**：目錄名稱與技能名稱或動詞-名詞慣例不匹配：
- 目錄：`facebook-ads`，名稱：`facebook-ads-manager`
- 目錄：`stripe-integration`，名稱：`stripe`
- 目錄：`helper-scripts`，名稱：`helper`

✅ **好**：一致的動詞-名詞慣例：
- 目錄：`manage-facebook-ads`，名稱：`manage-facebook-ads`
- 目錄：`setup-stripe-payments`，名稱：`setup-stripe-payments`
- 目錄：`process-pdfs`，名稱：`process-pdfs`

**為什麼重要**：命名一致性使技能易於發現和可預測。
</pitfall>

<pitfall name="too_many_options">
❌ **不好**：
```xml
<quick_start>
你可以使用 pypdf，或 pdfplumber，或 PyMuPDF，或 pdf2image，或 pdfminer，或 tabula-py...
</quick_start>
```

✅ **好**：
```xml
<quick_start>
使用 pdfplumber 提取文字：

```python
import pdfplumber
```

對於需要 OCR 的掃描 PDF，改用 pdf2image 配合 pytesseract。
</quick_start>
```

**為什麼重要**：決策癱瘓。提供一個帶逃生艙口的預設方法用於特殊情況。
</pitfall>

<pitfall name="deeply_nested_references">
❌ **不好**：參考檔案巢狀多層：
```
SKILL.md → advanced.md → details.md → examples.md
```

✅ **好**：參考檔案從 SKILL.md 只有一層深：
```
SKILL.md → advanced.md
SKILL.md → details.md
SKILL.md → examples.md
```

**為什麼重要**：Claude 可能只部分讀取深層巢狀檔案。從 SKILL.md 保持參考檔案只有一層深。
</pitfall>

<pitfall name="windows_paths">
❌ **不好**：
```xml
<reference_guides>
參見 scripts\validate.py 進行驗證
</reference_guides>
```

✅ **好**：
```xml
<reference_guides>
參見 scripts/validate.py 進行驗證
</reference_guides>
```

**為什麼重要**：始終使用正斜線以確保跨平台相容性。
</pitfall>

<pitfall name="dynamic_context_and_file_reference_execution">
**問題**：當展示動態上下文語法（驚嘆號 + 反引號）或檔案參考（@ 前綴）的範例時，技能載入器會在技能載入期間執行這些。

❌ **不好** - 這些會在技能載入時執行：
```xml
<examples>
使用以下載入當前狀態：!`git status`
在以下審查相依性：@package.json
</examples>
```

✅ **好** - 添加空格以防止執行：
```xml
<examples>
使用以下載入當前狀態：! `git status`（在實際使用中移除反引號前的空格）
在以下審查相依性：@ package.json（在實際使用中移除 @ 後的空格）
</examples>
```

**適用情況**：
- 教導使用者關於動態上下文（斜線指令、提示詞）的技能
- 任何展示驚嘆號前綴語法或 @ 檔案參考的文件
- 具有不應在載入期間執行的範例指令或檔案路徑的技能

**為什麼重要**：沒有空格，這些會在技能載入期間執行，導致錯誤或不想要的檔案讀取。
</pitfall>

<pitfall name="missing_required_tags">
❌ **不好**：缺少必要標籤：
```xml
<quick_start>
使用此工具進行處理...
</quick_start>
```

✅ **好**：所有必要標籤都存在：
```xml
<objective>
處理具有驗證和轉換功能的資料檔案。
</objective>

<quick_start>
使用此工具進行處理...
</quick_start>

<success_criteria>
- 輸入檔案成功處理
- 輸出檔案無錯誤驗證
- 轉換正確應用
</success_criteria>
```

**為什麼重要**：每個技能必須有 `<objective>`、`<quick_start>` 和 `<success_criteria>`（或 `<when_successful>`）。
</pitfall>

<pitfall name="hybrid_xml_markdown">
❌ **不好**：混合 XML 標籤和 markdown 標題：
```markdown
<objective>
PDF 處理功能
</objective>

## 快速開始

使用 pdfplumber 提取文字...

## 進階功能

表單填寫...
```

✅ **好**：全程純 XML：
```xml
<objective>
PDF 處理功能
</objective>

<quick_start>
使用 pdfplumber 提取文字...
</quick_start>

<advanced_features>
表單填寫...
</advanced_features>
```

**為什麼重要**：結構一致性。要麼使用純 XML 要麼純 markdown（偏好 XML）。
</pitfall>

<pitfall name="unclosed_xml_tags">
❌ **不好**：忘記關閉 XML 標籤：
```xml
<objective>
處理 PDF 檔案

<quick_start>
使用 pdfplumber...
</quick_start>
```

✅ **好**：正確關閉標籤：
```xml
<objective>
處理 PDF 檔案
</objective>

<quick_start>
使用 pdfplumber...
</quick_start>
```

**為什麼重要**：未關閉的標籤破壞 XML 解析並建立模糊邊界。
</pitfall>
</anti_patterns>

<progressive_disclosure_pattern>
<description>
透過連結到詳細參考檔案保持 SKILL.md 簡潔。Claude 只在需要時載入參考檔案。
</description>

<implementation>
```xml
<objective>
透過 Marketing API 管理 Facebook Ads 廣告活動、廣告組和廣告。
</objective>

<quick_start>
<basic_operations>
參見 [basic-operations.md](basic-operations.md) 了解廣告活動建立和管理。
</basic_operations>
</quick_start>

<advanced_features>
**自訂受眾**：參見 [audiences.md](audiences.md)
**轉換追蹤**：參見 [conversions.md](conversions.md)
**預算優化**：參見 [budgets.md](budgets.md)
**API 參考**：參見 [api-reference.md](api-reference.md)
</advanced_features>
```

**好處**：
- SKILL.md 保持在 500 行以下
- Claude 只讀取相關參考檔案
- Token 使用與任務複雜度成比例
- 更易於維護和更新
</implementation>
</progressive_disclosure_pattern>

<validation_pattern>
<description>
對於具有驗證步驟的技能，使驗證腳本詳細且具體。
</description>

<implementation>
```xml
<validation>
更改後，立即驗證：

```bash
python scripts/validate.py output_dir/
```

如果驗證失敗，在繼續之前修復錯誤。驗證錯誤包括：

- **找不到欄位**：「找不到欄位 'signature_date'。可用欄位：customer_name、order_total、signature_date_signed」
- **類型不匹配**：「欄位 'order_total' 預期數字，得到字串」
- **缺少必要欄位**：「缺少必要欄位 'customer_name'」

只有在驗證通過且零錯誤時才繼續。
</validation>
```

**為什麼詳細錯誤有幫助**：
- Claude 可以不用猜測就修復問題
- 具體錯誤訊息減少迭代週期
- 錯誤訊息中顯示可用選項
</implementation>
</validation_pattern>

<checklist_pattern>
<description>
對於複雜的多步驟工作流程，提供 Claude 可以複製並追蹤進度的檢查清單。
</description>

<implementation>
```xml
<workflow>
複製此檢查清單並在完成時勾選項目：

```
任務進度：
- [ ] 步驟 1：分析表單（執行 analyze_form.py）
- [ ] 步驟 2：建立欄位映射（編輯 fields.json）
- [ ] 步驟 3：驗證映射（執行 validate_fields.py）
- [ ] 步驟 4：填寫表單（執行 fill_form.py）
- [ ] 步驟 5：驗證輸出（執行 verify_output.py）
```

<step_1>
**分析表單**

執行：`python scripts/analyze_form.py input.pdf`

這會提取表單欄位及其位置，儲存到 `fields.json`。
</step_1>

<step_2>
**建立欄位映射**

編輯 `fields.json` 為每個欄位添加值。
</step_2>

<step_3>
**驗證映射**

執行：`python scripts/validate_fields.py fields.json`

在繼續之前修復任何驗證錯誤。
</step_3>

<step_4>
**填寫表單**

執行：`python scripts/fill_form.py input.pdf fields.json output.pdf`
</step_4>

<step_5>
**驗證輸出**

執行：`python scripts/verify_output.py output.pdf`

如果驗證失敗，返回步驟 2。
</step_5>
</workflow>
```

**好處**：
- 清晰的進度追蹤
- 防止跳過步驟
- 中斷後易於恢復
</implementation>
</checklist_pattern>
