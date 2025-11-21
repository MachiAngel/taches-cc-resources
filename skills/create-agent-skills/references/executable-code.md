<when_to_use_scripts>
即使 Claude 可以撰寫腳本，預製腳本也有優勢：
- 比生成的程式碼更可靠
- 節省 token（不需要在上下文中包含程式碼）
- 節省時間（不需要程式碼生成）
- 確保跨使用的一致性

<execution_vs_reference>
明確說明 Claude 應該：
- **執行腳本**（最常見）：「執行 `analyze_form.py` 來提取欄位」
- **作為參考閱讀**（用於複雜邏輯）：「參見 `analyze_form.py` 了解提取演算法」

對於大多數工具腳本，執行是首選。
</execution_vs_reference>

<how_scripts_work>
當 Claude 透過 bash 執行腳本時：
1. 腳本程式碼永遠不會進入上下文視窗
2. 只有腳本輸出消耗 token
3. 比讓 Claude 生成等效程式碼高效得多
</how_scripts_work>
</when_to_use_scripts>

<file_organization>
<scripts_directory>
**最佳實踐**：將所有可執行腳本放在技能資料夾內的 `scripts/` 子目錄中。

```
skill-name/
├── SKILL.md
├── scripts/
│   ├── main_utility.py
│   ├── helper_script.py
│   └── validator.py
└── references/
    └── api-docs.md
```

**好處**：
- 保持技能根目錄乾淨有組織
- 文件和可執行程式碼之間有清晰的分離
- 跨所有技能的一致模式
- 易於參考：`python scripts/script_name.py`

**參考模式**：在 SKILL.md 中，使用 `scripts/` 路徑參考腳本：

```bash
python ~/.claude/skills/skill-name/scripts/analyze.py input.har
```
</scripts_directory>
</file_organization>

<utility_scripts_pattern>
<example>
## 工具腳本

**analyze_form.py**：從 PDF 提取所有表單欄位

```bash
python scripts/analyze_form.py input.pdf > fields.json
```

輸出格式：
```json
{
  "field_name": { "type": "text", "x": 100, "y": 200 },
  "signature": { "type": "sig", "x": 150, "y": 500 }
}
```

**validate_boxes.py**：檢查重疊的邊界框

```bash
python scripts/validate_boxes.py fields.json
# 返回：「OK」或列出衝突
```

**fill_form.py**：將欄位值應用到 PDF

```bash
python scripts/fill_form.py input.pdf fields.json output.pdf
```
</example>
</utility_scripts_pattern>

<solve_dont_punt>
處理錯誤條件而不是推給 Claude。

<example type="good">
```python
def process_file(path):
    """處理檔案，如果不存在則建立。"""
    try:
        with open(path) as f:
            return f.read()
    except FileNotFoundError:
        print(f"File {path} not found, creating default")
        with open(path, 'w') as f:
            f.write('')
        return ''
    except PermissionError:
        print(f"Cannot access {path}, using default")
        return ''
```
</example>

<example type="bad">
```python
def process_file(path):
    # 只是失敗讓 Claude 自己弄清楚
    return open(path).read()
```
</example>

<configuration_values>
記錄配置參數以避免「巫毒常數」：

<example type="good">
```python
# HTTP 請求通常在 30 秒內完成
REQUEST_TIMEOUT = 30

# 三次重試平衡可靠性和速度
MAX_RETRIES = 3
```
</example>

<example type="bad">
```python
TIMEOUT = 47  # 為什麼是 47？
RETRIES = 5   # 為什麼是 5？
```
</example>
</configuration_values>
</solve_dont_punt>

<package_dependencies>
<runtime_constraints>
技能在具有平台特定限制的程式碼執行環境中運行：
- **claude.ai**：可以從 npm 和 PyPI 安裝套件
- **Anthropic API**：無網路存取且無執行時套件安裝
</runtime_constraints>

<guidance>
在你的 SKILL.md 中列出必要的套件並驗證它們可用。

<example type="good">
安裝必要的套件：`pip install pypdf`

然後使用它：

```python
from pypdf import PdfReader
reader = PdfReader("file.pdf")
```
</example>

<example type="bad">
「使用 pdf 函式庫來處理檔案。」
</example>
</guidance>
</package_dependencies>

<mcp_tool_references>
如果你的技能使用 MCP（Model Context Protocol）工具，始終使用完全限定的工具名稱。

<format>ServerName:tool_name</format>

<examples>
- 使用 BigQuery:bigquery_schema 工具來檢索表格 schema。
- 使用 GitHub:create_issue 工具來建立 issue。
</examples>

沒有伺服器前綴，Claude 可能無法定位工具，特別是當有多個 MCP 伺服器可用時。
</mcp_tool_references>
