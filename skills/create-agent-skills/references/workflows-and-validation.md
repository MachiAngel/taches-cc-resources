<overview>
本參考涵蓋技能撰寫中複雜工作流程、驗證循環和回饋週期的模式。所有模式使用純 XML 結構。
</overview>

<complex_workflows>
<principle>
將複雜操作分解為清晰的順序步驟。對於特別複雜的工作流程，提供檢查清單。
</principle>

<pdf_forms_example>
```xml
<objective>
用來自 JSON 欄位映射的驗證資料填寫 PDF 表單。
</objective>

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
</pdf_forms_example>

<when_to_use>
在以下情況使用檢查清單模式：
- 工作流程有 5 個以上順序步驟
- 步驟必須按順序完成
- 進度追蹤有助於防止錯誤
- 中斷後易於恢復很有價值
</when_to_use>
</complex_workflows>

<feedback_loops>
<validate_fix_repeat_pattern>
<principle>
執行驗證器 → 修復錯誤 → 重複。這個模式大大提高輸出品質。
</principle>

<document_editing_example>
```xml
<objective>
編輯 OOXML 文件，每步都進行 XML 驗證。
</objective>

<editing_process>
<step_1>
對 `word/document.xml` 進行編輯
</step_1>

<step_2>
**立即驗證**：`python ooxml/scripts/validate.py unpacked_dir/`
</step_2>

<step_3>
如果驗證失敗：
- 仔細審查錯誤訊息
- 修復 XML 中的問題
- 再次執行驗證
</step_3>

<step_4>
**只有在驗證通過時才繼續**
</step_4>

<step_5>
重建：`python ooxml/scripts/pack.py unpacked_dir/ output.docx`
</step_5>

<step_6>
測試輸出文件
</step_6>
</editing_process>

<validation>
永遠不要跳過驗證。及早捕捉錯誤可以防止損壞的輸出檔案。
</validation>
```
</document_editing_example>

<why_it_works>
- 在套用變更之前及早捕捉錯誤
- 機器可驗證，客觀驗證
- 計畫可以在不觸碰原始檔案的情況下迭代
- 減少總迭代週期
</why_it_works>
</validate_fix_repeat_pattern>

<plan_validate_execute_pattern>
<principle>
當 Claude 執行複雜、開放式任務時，以結構化格式建立計畫，驗證它，然後執行。

工作流程：分析 → **建立計畫檔案** → **驗證計畫** → 執行 → 驗證
</principle>

<batch_update_example>
```xml
<objective>
對試算表應用批次更新並進行計畫驗證。
</objective>

<workflow>
<plan_phase>
<step_1>
分析試算表和需求
</step_1>

<step_2>
建立 `changes.json` 包含所有計畫的更新
</step_2>
</plan_phase>

<validation_phase>
<step_3>
驗證計畫：`python scripts/validate_changes.py changes.json`
</step_3>

<step_4>
如果驗證失敗：
- 審查錯誤訊息
- 修復 changes.json 中的問題
- 再次驗證
</step_4>

<step_5>
只有在驗證通過時才繼續
</step_5>
</validation_phase>

<execution_phase>
<step_6>
套用變更：`python scripts/apply_changes.py changes.json`
</step_6>

<step_7>
驗證輸出
</step_7>
</execution_phase>
</workflow>

<success_criteria>
- 計畫驗證通過且零錯誤
- 所有變更成功套用
- 輸出驗證確認預期結果
</success_criteria>
```
</batch_update_example>

<implementation_tip>
使驗證腳本詳細且具有具體錯誤訊息：

**好的錯誤訊息**：
「找不到欄位 'signature_date'。可用欄位：customer_name、order_total、signature_date_signed」

**不好的錯誤訊息**：
「無效欄位」

具體錯誤幫助 Claude 不用猜測就能修復問題。
</implementation_tip>

<when_to_use>
在以下情況使用計畫-驗證-執行：
- 操作複雜且容易出錯
- 變更是不可逆的或難以撤銷
- 計畫可以獨立驗證
- 及早捕捉錯誤節省大量時間
</when_to_use>
</plan_validate_execute_pattern>
</feedback_loops>

<conditional_workflows>
<principle>
用清晰的分支邏輯引導 Claude 通過決策點。
</principle>

<document_modification_example>
```xml
<objective>
根據任務類型使用適當方法修改 DOCX 檔案。
</objective>

<workflow>
<decision_point_1>
確定修改類型：

**建立新內容？** → 遵循「建立工作流程」
**編輯現有內容？** → 遵循「編輯工作流程」
</decision_point_1>

<creation_workflow>
<objective>從頭建立文件</objective>

<steps>
1. 使用 docx-js 函式庫
2. 從頭建立文件
3. 匯出為 .docx 格式
</steps>
</creation_workflow>

<editing_workflow>
<objective>修改現有文件</objective>

<steps>
1. 解壓現有文件
2. 直接修改 XML
3. 每次更改後驗證
4. 完成時重新打包
</steps>
</editing_workflow>
</workflow>

<success_criteria>
- 根據任務類型選擇正確的工作流程
- 所選工作流程中的所有步驟完成
- 輸出檔案已驗證和確認
</success_criteria>
```
</document_modification_example>

<when_to_use>
在以下情況使用條件工作流程：
- 不同任務類型需要不同方法
- 決策點是清晰且定義明確的
- 工作流程是互斥的
- 引導 Claude 到正確路徑改善結果
</when_to_use>
</conditional_workflows>

<validation_scripts>
<principles>
驗證腳本是力量倍增器。它們捕捉 Claude 可能遺漏的錯誤並提供可行動的回饋來修復問題。
</principles>

<characteristics_of_good_validation>
<verbose_errors>
**好**：「找不到欄位 'signature_date'。可用欄位：customer_name、order_total、signature_date_signed」

**不好**：「無效欄位」

詳細錯誤幫助 Claude 在一次迭代中修復問題，而不是多輪猜測。
</verbose_errors>

<specific_feedback>
**好**：「第 47 行：預期關閉標籤 `</paragraph>` 但找到 `</section>`」

**不好**：「XML 語法錯誤」

具體回饋精確定位問題的確切位置和性質。
</specific_feedback>

<actionable_suggestions>
**好**：「缺少必要欄位 'customer_name'。添加：{\"customer_name\": \"value\"}」

**不好**：「缺少必要欄位」

可行動的建議向 Claude 展示確切要修復什麼。
</actionable_suggestions>

<available_options>
當驗證失敗時，顯示可用的有效選項：

**好**：「無效狀態 'pending_review'。有效狀態：active、paused、archived」

**不好**：「無效狀態」

顯示有效選項消除猜測。
</available_options>
</characteristics_of_good_validation>

<implementation_pattern>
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
- **無效值**：「無效狀態 'pending_review'。有效狀態：active、paused、archived」

只有在驗證通過且零錯誤時才繼續。
</validation>
```
</implementation_pattern>

<benefits>
- 在錯誤傳播之前捕捉
- 減少迭代週期
- 提供學習回饋
- 使除錯變得確定性
- 能夠自信地執行
</benefits>
</validation_scripts>

<iterative_refinement>
<principle>
許多工作流程受益於迭代：生成 → 驗證 → 改進 → 驗證 → 最終化。
</principle>

<implementation_example>
```xml
<objective>
生成具有迭代品質改進的報告。
</objective>

<workflow>
<iteration_1>
**生成初始草稿**

根據資料和需求建立報告。
</iteration_1>

<iteration_2>
**驗證草稿**

執行：`python scripts/validate_report.py draft.md`

修復任何結構問題、缺少區段或資料錯誤。
</iteration_2>

<iteration_3>
**改進內容**

提高清晰度、添加支持資料、增強視覺化。
</iteration_3>

<iteration_4>
**最終驗證**

執行：`python scripts/validate_report.py final.md`

確保所有品質標準都達到。
</iteration_4>

<iteration_5>
**最終化**

匯出為最終格式並交付。
</iteration_5>
</workflow>

<success_criteria>
- 最終驗證通過且零錯誤
- 所有品質標準達到
- 報告準備好交付
</success_criteria>
```
</implementation_example>

<when_to_use>
在以下情況使用迭代改進：
- 品質透過多次通過改進
- 驗證提供可行動的回饋
- 時間允許迭代
- 完美輸出比速度更重要
</when_to_use>
</iterative_refinement>

<checkpoint_pattern>
<principle>
對於長工作流程，添加檢查點讓 Claude 可以暫停並在繼續之前驗證進度。
</principle>

<implementation_example>
```xml
<workflow>
<phase_1>
**資料收集**（步驟 1-3）

1. 從來源提取資料
2. 轉換為目標格式
3. **檢查點**：驗證資料完整性

只有在檢查點通過時才繼續。
</phase_1>

<phase_2>
**資料處理**（步驟 4-6）

4. 應用業務規則
5. 驗證轉換
6. **檢查點**：驗證處理準確性

只有在檢查點通過時才繼續。
</phase_2>

<phase_3>
**輸出生成**（步驟 7-9）

7. 生成輸出檔案
8. 驗證輸出格式
9. **檢查點**：驗證最終輸出

只有在檢查點通過時才繼續交付。
</phase_3>
</workflow>

<checkpoint_validation>
在每個檢查點：
1. 執行驗證腳本
2. 審查輸出的正確性
3. 驗證沒有錯誤或警告
4. 只有在驗證通過時才繼續
</checkpoint_validation>
```
</implementation_example>

<benefits>
- 防止級聯錯誤
- 更容易診斷問題
- 清晰的進度指標
- 自然的審查暫停點
- 減少因早期錯誤而浪費的工作
</benefits>
</checkpoint_pattern>

<error_recovery>
<principle>
設計具有清晰錯誤恢復路徑的工作流程。Claude 應該知道出錯時該做什麼。
</principle>

<implementation_example>
```xml
<workflow>
<normal_path>
1. 處理輸入檔案
2. 驗證輸出
3. 儲存結果
</normal_path>

<error_recovery>
**如果步驟 2 驗證失敗：**
- 審查驗證錯誤
- 檢查輸入檔案是否損壞 → 用不同輸入返回步驟 1
- 檢查處理邏輯是否失敗 → 修復邏輯，返回步驟 1
- 檢查輸出格式是否錯誤 → 修復格式，返回步驟 2

**如果步驟 3 儲存失敗：**
- 檢查磁碟空間
- 檢查檔案權限
- 檢查檔案路徑有效性
- 用修正的條件重試儲存
</error_recovery>

<escalation>
**如果錯誤在 3 次嘗試後持續存在：**
- 記錄錯誤及完整上下文
- 如果可用則儲存部分結果
- 向使用者報告問題及診斷資訊
</escalation>
</workflow>
```
</implementation_example>

<when_to_use>
在以下情況包含錯誤恢復：
- 工作流程與外部系統互動
- 檔案操作可能失敗
- 網路呼叫可能逾時
- 使用者輸入可能無效
- 錯誤是可恢復的
</when_to_use>
</error_recovery>
