<overview>
技能有三個結構組件：YAML frontmatter（元資料）、純 XML 主體結構（內容組織）和漸進式揭露（檔案組織）。本參考定義每個組件的要求和最佳實踐。
</overview>

<xml_structure_requirements>
<critical_rule>
**從技能主體內容中移除所有 markdown 標題（#、##、###）。** 用語義 XML 標籤取代。保留內容中的 markdown 格式（粗體、斜體、列表、程式碼區塊、連結）。
</critical_rule>

<required_tags>
每個技能必須有這三個標籤：

- **`<objective>`** - 技能的功能和重要性（1-3 段）
- **`<quick_start>`** - 立即可行的指導（最小可運作範例）
- **`<success_criteria>`** 或 **`<when_successful>`** - 如何知道成功了
</required_tags>

<conditional_tags>
根據技能複雜度和領域需求添加：

- **`<context>`** - 背景/情境資訊
- **`<workflow>` 或 `<process>`** - 逐步程序
- **`<advanced_features>`** - 深入主題（漸進式揭露）
- **`<validation>`** - 如何驗證輸出
- **`<examples>`** - 多樣本學習
- **`<anti_patterns>`** - 應避免的常見錯誤
- **`<security_checklist>`** - 不可協商的安全模式
- **`<testing>`** - 測試工作流程
- **`<common_patterns>`** - 程式碼範例和配方
- **`<reference_guides>` 或 `<detailed_references>`** - 參考檔案連結

參見 [use-xml-tags.md](use-xml-tags.md) 了解每個標籤的詳細指導。
</conditional_tags>

<tag_selection_intelligence>
**簡單技能**（單一領域、簡單）：
- 只使用必要標籤
- 範例：文字提取、檔案格式轉換

**中等技能**（多種模式、有些複雜度）：
- 必要標籤 + 按需添加工作流程/範例
- 範例：帶步驟的文件處理、API 整合

**複雜技能**（多個領域、安全性、API）：
- 必要標籤 + 適當的條件標籤
- 範例：支付處理、認證系統、多步驟工作流程
</tag_selection_intelligence>

<xml_nesting>
對層次結構內容正確巢狀 XML 標籤：

```xml
<examples>
<example number="1">
<input>使用者輸入</input>
<output>預期輸出</output>
</example>
</examples>
```

始終關閉標籤：
```xml
<objective>
內容在這裡
</objective>
```
</xml_nesting>

<tag_naming_conventions>
使用描述性、語義化的名稱：
- `<workflow>` 而不是 `<steps>`
- `<success_criteria>` 而不是 `<done>`
- `<anti_patterns>` 而不是 `<dont_do>`

在你的技能中保持一致。如果你使用 `<workflow>`，不要也對相同目的使用 `<process>`（除非它們服務不同角色）。
</tag_naming_conventions>
</xml_structure_requirements>

<yaml_requirements>
<required_fields>
```yaml
---
name: skill-name-here
description: 功能和使用時機（第三人稱，具體觸發條件）
---
```
</required_fields>

<name_field>
**驗證規則**：
- 最多 64 字元
- 只有小寫字母、數字、連字號
- 無 XML 標籤
- 無保留字：「anthropic」、「claude」
- 必須與目錄名稱完全匹配

**範例**：
- ✅ `process-pdfs`
- ✅ `manage-facebook-ads`
- ✅ `setup-stripe-payments`
- ❌ `PDF_Processor`（大寫）
- ❌ `helper`（模糊）
- ❌ `claude-helper`（保留字）
</name_field>

<description_field>
**驗證規則**：
- 非空，最多 1024 字元
- 無 XML 標籤
- 第三人稱（永遠不要第一或第二人稱）
- 包含功能和使用時機

**重要規則**：始終用第三人稱撰寫。
- ✅ 「處理 Excel 檔案並生成報告」
- ❌ 「我可以幫你處理 Excel 檔案」
- ❌ 「你可以用這個來處理 Excel 檔案」

**結構**：包含能力和觸發條件。

**有效範例**：
```yaml
description: 從 PDF 檔案中提取文字和表格，填寫表單，合併文件。適用於處理 PDF 檔案或當使用者提及 PDF、表單或文件提取時使用。
```

```yaml
description: 分析 Excel 試算表，建立樞紐分析表，生成圖表。適用於分析 Excel 檔案、試算表、表格資料或 .xlsx 檔案時使用。
```

```yaml
description: 透過分析 git diff 生成描述性提交訊息。適用於使用者請求幫助撰寫提交訊息或審查暫存變更時使用。
```

**避免**：
```yaml
description: 幫助處理文件
```

```yaml
description: 處理資料
```
</description_field>
</yaml_requirements>

<naming_conventions>
使用**動詞-名詞慣例**作為技能名稱：

<pattern name="create">
建立/撰寫工具

範例：`create-agent-skills`、`create-hooks`、`create-landing-pages`
</pattern>

<pattern name="manage">
管理外部服務或資源

範例：`manage-facebook-ads`、`manage-zoom`、`manage-stripe`、`manage-supabase`
</pattern>

<pattern name="setup">
配置/整合任務

範例：`setup-stripe-payments`、`setup-meta-tracking`
</pattern>

<pattern name="generate">
生成任務

範例：`generate-ai-images`
</pattern>

<avoid_patterns>
- 模糊：`helper`、`utils`、`tools`
- 通用：`documents`、`data`、`files`
- 保留字：`anthropic-helper`、`claude-tools`
- 不一致：目錄 `facebook-ads` 但名稱 `facebook-ads-manager`
</avoid_patterns>
</naming_conventions>

<progressive_disclosure>
<principle>
SKILL.md 作為概覽，按需指向詳細資料。這保持上下文視窗使用高效。
</principle>

<practical_guidance>
- 保持 SKILL.md 主體在 500 行以下
- 當接近此限制時將內容分割到單獨檔案
- 從 SKILL.md 保持參考檔案只有一層深
- 對超過 100 行的參考檔案添加目錄
</practical_guidance>

<pattern name="high_level_guide">
快速開始在 SKILL.md，細節在參考檔案：

```markdown
---
name: pdf-processing
description: 從 PDF 檔案中提取文字和表格，填寫表單並合併文件。適用於處理 PDF 檔案或當使用者提及 PDF、表單或文件提取時使用。
---

<objective>
使用 Python 函式庫從 PDF 檔案中提取文字和表格、填寫表單並合併文件。
</objective>

<quick_start>
使用 pdfplumber 提取文字：

```python
import pdfplumber
with pdfplumber.open("file.pdf") as pdf:
    text = pdf.pages[0].extract_text()
```
</quick_start>

<advanced_features>
**表單填寫**：參見 [forms.md](forms.md)
**API 參考**：參見 [reference.md](reference.md)
</advanced_features>
```

Claude 只在需要時載入 forms.md 或 reference.md。
</pattern>

<pattern name="domain_organization">
對於具有多個領域的技能，按領域組織以避免載入無關上下文：

```
bigquery-skill/
├── SKILL.md （概覽和導覽）
└── reference/
    ├── finance.md （收入、帳單指標）
    ├── sales.md （機會、管道）
    ├── product.md （API 使用、功能）
    └── marketing.md （活動、歸因）
```

當使用者詢問收入時，Claude 只讀取 finance.md。其他檔案留在檔案系統中消耗零 token。
</pattern>

<pattern name="conditional_details">
在 SKILL.md 中顯示基本內容，連結到參考檔案中的進階內容：

```xml
<objective>
處理 DOCX 檔案，具有建立和編輯功能。
</objective>

<quick_start>
<creating_documents>
對新文件使用 docx-js。參見 [docx-js.md](docx-js.md)。
</creating_documents>

<editing_documents>
對於簡單編輯，直接修改 XML。

**對於追蹤修訂**：參見 [redlining.md](redlining.md)
**對於 OOXML 細節**：參見 [ooxml.md](ooxml.md)
</editing_documents>
</quick_start>
```

Claude 只在使用者需要這些功能時才讀取 redlining.md 或 ooxml.md。
</pattern>

<critical_rules>
**從 SKILL.md 保持參考檔案只有一層深**：所有參考檔案應該直接從 SKILL.md 連結。避免巢狀參考（SKILL.md → advanced.md → details.md），因為 Claude 可能只部分讀取深層巢狀檔案。

**對長檔案添加目錄**：對於超過 100 行的參考檔案，在頂部包含目錄。

**在參考檔案中使用純 XML**：參考檔案也應該使用純 XML 結構（主體中無 markdown 標題）。
</critical_rules>
</progressive_disclosure>

<file_organization>
<filesystem_navigation>
Claude 使用 bash 指令導覽你的技能目錄：

- 使用正斜線：`reference/guide.md`（而非 `reference\guide.md`）
- 使用描述性檔案名稱：`form_validation_rules.md`（而非 `doc2.md`）
- 按領域組織：`reference/finance.md`、`reference/sales.md`
</filesystem_navigation>

<directory_structure>
典型技能結構：

```
skill-name/
├── SKILL.md （主入口點，純 XML 結構）
├── references/ （可選，用於漸進式揭露）
│   ├── guide-1.md （純 XML 結構）
│   ├── guide-2.md （純 XML 結構）
│   └── examples.md （純 XML 結構）
└── scripts/ （可選，用於工具腳本）
    ├── validate.py
    └── process.py
```
</directory_structure>
</file_organization>

<anti_patterns>
<pitfall name="markdown_headings_in_body">
❌ 不要在技能主體中使用 markdown 標題：

```markdown
# PDF 處理

## 快速開始
提取文字...

## 進階功能
表單填寫...
```

✅ 使用純 XML 結構：

```xml
<objective>
PDF 處理，包含文字提取、表單填寫和合併。
</objective>

<quick_start>
提取文字...
</quick_start>

<advanced_features>
表單填寫...
</advanced_features>
```
</pitfall>

<pitfall name="vague_descriptions">
- ❌ 「幫助處理文件」
- ✅ 「從 PDF 檔案中提取文字和表格，填寫表單，合併文件。適用於處理 PDF 檔案或當使用者提及 PDF、表單或文件提取時使用。」
</pitfall>

<pitfall name="inconsistent_pov">
- ❌ 「我可以幫你處理 Excel 檔案」
- ✅ 「處理 Excel 檔案並生成報告」
</pitfall>

<pitfall name="wrong_naming_convention">
- ❌ 目錄：`facebook-ads`，名稱：`facebook-ads-manager`
- ✅ 目錄：`manage-facebook-ads`，名稱：`manage-facebook-ads`
- ❌ 目錄：`stripe-integration`，名稱：`stripe`
- ✅ 目錄：`setup-stripe-payments`，名稱：`setup-stripe-payments`
</pitfall>

<pitfall name="deeply_nested_references">
從 SKILL.md 保持參考檔案只有一層深。Claude 可能只部分讀取巢狀檔案（SKILL.md → advanced.md → details.md）。
</pitfall>

<pitfall name="windows_paths">
始終使用正斜線：`scripts/helper.py`（而非 `scripts\helper.py`）
</pitfall>

<pitfall name="missing_required_tags">
每個技能必須有：`<objective>`、`<quick_start>` 和 `<success_criteria>`（或 `<when_successful>`）。
</pitfall>
</anti_patterns>

<validation_checklist>
在最終化技能之前，驗證：

- ✅ YAML frontmatter 有效（名稱與目錄匹配，描述為第三人稱）
- ✅ 主體中無 markdown 標題（純 XML 結構）
- ✅ 必要標籤存在：objective、quick_start、success_criteria
- ✅ 條件標籤與複雜度等級適當
- ✅ 所有 XML 標籤正確關閉
- ✅ 漸進式揭露已應用（SKILL.md < 500 行）
- ✅ 參考檔案使用純 XML 結構
- ✅ 檔案路徑使用正斜線
- ✅ 描述性檔案名稱
</validation_checklist>
