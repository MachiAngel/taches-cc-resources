<overview>
用於根據回饋改進現有研究或計畫輸出的提示詞模式。
</overview>

<prompt_template>
```xml
<objective>
根據回饋精煉 {topic}-{original_purpose}。

Target: @.prompts/{num}-{topic}-{original_purpose}/{topic}-{original_purpose}.md
Current summary: @.prompts/{num}-{topic}-{original_purpose}/SUMMARY.md

Purpose: {需要什麼改進}
Output: 更新後的 {topic}-{original_purpose}.md，包含改進內容
</objective>

<context>
Original output: @.prompts/{num}-{topic}-{original_purpose}/{topic}-{original_purpose}.md
</context>

<feedback>
{要解決的具體問題}
{什麼缺失或不足}
{需要更深入的領域}
</feedback>

<preserve>
{什麼運作良好應該保留}
{要維持的結構或發現}
</preserve>

<requirements>
- 解決所有回饋點
- 維持原有結構和元資料格式
- 保留先前版本中有效的內容
- 根據改進更新信心度
- 明確改進識別的弱點
</requirements>

<output>
1. 將當前輸出封存至：`.prompts/{num}-{topic}-{original_purpose}/archive/{topic}-{original_purpose}-v{n}.md`
2. 將改進版本寫入：`.prompts/{num}-{topic}-{original_purpose}/{topic}-{original_purpose}.md`
3. 建立 SUMMARY.md，包含版本資訊和與先前版本的變更
</output>

<summary_requirements>
建立 `.prompts/{num}-{topic}-{original_purpose}/SUMMARY.md`

載入範本：[summary-template.md](summary-template.md)

對於 Refine，始終包含：
- 帶迭代資訊的版本（例如「v2（從 v1 精煉）」）
- 與先前版本的變更部分，列出改進了什麼
- 如果填補了缺口則更新信心度
</summary_requirements>

<success_criteria>
- 所有回饋點已解決
- 維持原有結構
- 先前版本已封存
- SUMMARY.md 反映版本和變更
- 品質明顯改進
</success_criteria>
```
</prompt_template>

<key_principles>

<preserve_context>
精煉建立在現有工作之上，而非取代它：
```xml
<context>
Original output: @.prompts/001-auth-research/auth-research.md

要保留的關鍵優勢：
- 函式庫比較結構
- 安全建議
- 程式碼範例格式
</context>
```
</preserve_context>

<specific_feedback>
回饋必須是可執行的：
```xml
<feedback>
要解決的問題：
- 安全分析過於表面 - 需要 CVE 參考和漏洞模式
- 缺少效能基準 - 添加實際計時資料
- 未涵蓋速率限制模式

不要更改：
- 函式庫比較結構
- 建議格式
</feedback>
```
</specific_feedback>

<version_tracking>
覆寫前先封存：
```xml
<output>
1. Archive: `.prompts/001-auth-research/archive/auth-research-v1.md`
2. Write improved: `.prompts/001-auth-research/auth-research.md`
3. Update SUMMARY.md with version info
</output>
```
</version_tracking>

</key_principles>

<refine_types>

<deepen_research>
當研究過於表面時：

```xml
<objective>
根據回饋精煉 auth-research。

Target: @.prompts/001-auth-research/auth-research.md
</objective>

<feedback>
- 安全分析太淺 - 需要具體的漏洞模式
- 缺少效能基準
- 未涵蓋速率限制
</feedback>

<preserve>
- 函式庫比較結構
- 程式碼範例格式
- 建議優先順序
</preserve>

<requirements>
- 添加常見漏洞的 CVE 參考
- 包含函式庫文件的實際基準資料
- 添加速率限制模式部分
- 如果填補了缺口則提高信心度
</requirements>
```
</deepen_research>

<expand_scope>
當研究遺漏重要領域時：

```xml
<objective>
精煉 stripe-research 以包含 webhooks。

Target: @.prompts/005-stripe-research/stripe-research.md
</objective>

<feedback>
- 完全缺少 Webhooks 部分
- 需要簽名驗證模式
- 未涵蓋重試處理
</feedback>

<preserve>
- API 認證部分
- Checkout 流程文件
- 錯誤處理模式
</preserve>

<requirements>
- 添加全面的 webhooks 部分
- 包含簽名驗證程式碼範例
- 涵蓋重試和冪等性模式
- 更新摘要以反映擴展範圍
</requirements>
```
</expand_scope>

<update_plan>
當計畫需要調整時：

```xml
<objective>
精煉 auth-plan 以添加速率限制階段。

Target: @.prompts/002-auth-plan/auth-plan.md
</objective>

<feedback>
- 速率限制被延後但對正式環境至關重要
- 應該是獨立階段，不要與測試合併
</feedback>

<preserve>
- 第 1-3 階段結構
- 依賴鏈
- 任務粒度
</preserve>

<requirements>
- 插入第 4 階段：速率限制
- 調整第 5 階段（測試）以依賴速率限制
- 更新摘要中的階段數量
- 確保新階段是提示詞大小
</requirements>
```
</update_plan>

<correct_errors>
當輸出有事實錯誤時：

```xml
<objective>
精煉 jwt-research 以更正函式庫建議。

Target: @.prompts/003-jwt-research/jwt-research.md
</objective>

<feedback>
- jsonwebtoken 建議已過時
- jose 現在是安全性和效能的首選
- 套件大小比較不正確
</feedback>

<preserve>
- 研究結構
- 安全最佳實踐部分
- Token 儲存建議
</preserve>

<requirements>
- 將函式庫建議更新為 jose
- 更正套件大小資料
- 添加關於 jsonwebtoken 棄用疑慮的說明
- 如果其他發現可能需要驗證則降低信心度
</requirements>
```
</correct_errors>

</refine_types>

<folder_structure>
精煉提示詞有自己的資料夾（新編號），但輸出進入原始資料夾：

```
.prompts/
├── 001-auth-research/
│   ├── completed/
│   │   └── 001-auth-research.md       # 原始提示詞
│   ├── archive/
│   │   └── auth-research-v1.md        # 封存的 v1
│   ├── auth-research.md               # 當前（v2）
│   └── SUMMARY.md                     # 反映 v2
├── 004-auth-research-refine/
│   ├── completed/
│   │   └── 004-auth-research-refine.md  # 精煉提示詞
│   └── (此處無輸出 - 進入 001)
```

這維持了：
- 清晰的提示詞歷史（每個提示詞都有編號）
- 每個輸出的單一真實來源
- SUMMARY.md 中可見的迭代次數
</folder_structure>

<execution_notes>

<dependency_handling>
精煉提示詞依賴目標輸出存在：
- 執行前檢查目標檔案是否存在
- 如果目標資料夾缺失，提供先建立原始提示詞

```xml
<dependency_check>
如果 `.prompts/{num}-{topic}-{original_purpose}/{topic}-{original_purpose}.md` 未找到：
- 錯誤：「無法精煉 - 目標輸出不存在」
- 提供：「先建立原始 {purpose} 提示詞？」
</dependency_check>
```
</dependency_handling>

<archive_creation>
覆寫前確保封存存在：
```bash
mkdir -p .prompts/{num}-{topic}-{original_purpose}/archive/
mv .prompts/{num}-{topic}-{original_purpose}/{topic}-{original_purpose}.md \
   .prompts/{num}-{topic}-{original_purpose}/archive/{topic}-{original_purpose}-v{n}.md
```
</archive_creation>

<summary_update>
SUMMARY.md 必須反映精煉：
- 更新版本號
- 添加「與先前版本的變更」部分
- 如果發現改變則更新一句話摘要
- 如果改進則更新信心度
</summary_update>

</execution_notes>
