<golden_rule>
將你的技能展示給缺乏上下文的人，請他們遵循指令。如果他們感到困惑，Claude 很可能也會。
</golden_rule>

<overview>
清晰和直接是有效技能撰寫的基礎。清晰的指令減少錯誤、提高執行品質並最小化 token 浪費。
</overview>

<guidelines>
<contextual_information>
給 Claude 框架任務的上下文資訊：

- 任務結果將用於什麼
- 輸出的目標受眾是誰
- 任務是哪個工作流程的一部分
- 最終目標或成功完成的樣子

上下文幫助 Claude 做出更好的決策並產生更適當的輸出。

<example>
```xml
<context>
此分析將呈現給重視透明度和可行動洞察的投資者。聚焦於財務指標和清晰的建議。
</context>
```
</example>
</contextual_information>

<specificity>
具體說明你希望 Claude 做什麼。如果你只想要程式碼而不要其他東西，就這樣說。

**模糊**：「幫助處理報告」
**具體**：「生成一份包含三個區段的 markdown 報告：執行摘要、主要發現、建議」

**模糊**：「處理資料」
**具體**：「從 CSV 檔案中提取客戶名稱和電子郵件地址，移除重複項，並儲存為 JSON 格式」

具體性消除歧義並減少迭代週期。
</specificity>

<sequential_steps>
將指令作為順序步驟提供。使用編號列表或項目符號。

```xml
<workflow>
1. 從來源檔案提取資料
2. 轉換為目標格式
3. 驗證轉換
4. 儲存到輸出檔案
5. 驗證輸出正確性
</workflow>
```

順序步驟建立清晰的期望並減少 Claude 跳過重要操作的機會。
</sequential_steps>
</guidelines>

<example_comparison>
<unclear_example>
```xml
<quick_start>
請從這些客戶回饋訊息中移除所有個人可識別資訊：{{FEEDBACK_DATA}}
</quick_start>
```

**問題**：
- 什麼算是 PII？
- 應該用什麼取代 PII？
- 輸出應該是什麼格式？
- 如果沒有找到 PII 怎麼辦？
- 產品名稱應該被編輯嗎？
</unclear_example>

<clear_example>
```xml
<objective>
為季度審查簡報匿名化客戶回饋。
</objective>

<quick_start>
<instructions>
1. 將所有客戶名稱替換為「CUSTOMER_[ID]」（例如，「Jane Doe」→「CUSTOMER_001」）
2. 將電子郵件地址替換為「EMAIL_[ID]@example.com」
3. 將電話號碼編輯為「PHONE_[ID]」
4. 如果訊息提及特定產品（例如「AcmeCloud」），保持原樣
5. 如果沒有找到 PII，逐字複製訊息
6. 只輸出處理後的訊息，以「---」分隔
</instructions>

要處理的資料：{{FEEDBACK_DATA}}
</quick_start>

<success_criteria>
- 所有客戶名稱替換為 ID
- 所有電子郵件和電話已編輯
- 產品名稱保留
- 輸出格式符合規格
</success_criteria>
```

**為什麼這樣更好**：
- 陳述目的（季度審查）
- 提供明確的逐步規則
- 清楚定義輸出格式
- 指定邊緣情況（產品名稱、沒有找到 PII）
- 定義成功標準
</clear_example>
</example_comparison>

<key_differences>
清晰版本：
- 陳述目的（季度審查）
- 提供明確的逐步規則
- 定義輸出格式
- 指定邊緣情況（產品名稱、沒有找到 PII）
- 包含成功標準

不清晰版本將所有這些決策留給 Claude，增加了與期望不一致的機會。
</key_differences>

<show_dont_just_tell>
<principle>
當格式重要時，展示範例而不只是描述它。
</principle>

<telling_example>
```xml
<commit_messages>
以約定格式生成包含類型、範圍和描述的提交訊息。
</commit_messages>
```
</telling_example>

<showing_example>
```xml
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
</showing_example>

<why_showing_works>
範例傳達文字描述無法傳達的細微差別：
- 精確格式（間距、大小寫、標點符號）
- 語氣和風格
- 細節程度
- 跨多個案例的模式

Claude 從範例學習模式比從描述更可靠。
</why_showing_works>
</show_dont_just_tell>

<avoid_ambiguity>
<principle>
消除造成歧義或留下開放決策的詞語和短語。
</principle>

<ambiguous_phrases>
❌ **「嘗試...」** - 暗示是可選的
✅ **「始終...」** 或 **「永遠不要...」** - 清晰的要求

❌ **「應該可能...」** - 不清楚的義務
✅ **「必須...」** 或 **「可以選擇性地...」** - 清晰的義務等級

❌ **「一般來說...」** - 什麼時候允許例外？
✅ **「始終... 除非...」** - 帶明確例外的清晰規則

❌ **「考慮...」** - Claude 應該總是這樣做還是只有時候？
✅ **「如果 X，則 Y」** 或 **「始終...」** - 清晰的條件
</ambiguous_phrases>

<example>
❌ **模糊**：
```xml
<validation>
你應該可能驗證輸出並嘗試修復任何錯誤。
</validation>
```

✅ **清晰**：
```xml
<validation>
在繼續之前始終驗證輸出：

```bash
python scripts/validate.py output_dir/
```

如果驗證失敗，修復錯誤並重新驗證。只有在驗證通過且零錯誤時才繼續。
</validation>
```
</example>
</avoid_ambiguity>

<define_edge_cases>
<principle>
預期邊緣情況並定義如何處理它們。不要讓 Claude 猜測。
</principle>

<without_edge_cases>
```xml
<quick_start>
從文字檔案中提取電子郵件地址並儲存到 JSON 陣列。
</quick_start>
```

**未回答的問題**：
- 如果沒有找到電子郵件怎麼辦？
- 如果同一個電子郵件出現多次怎麼辦？
- 如果電子郵件格式不正確怎麼辦？
- 確切的 JSON 格式是什麼？
</without_edge_cases>

<with_edge_cases>
```xml
<quick_start>
從文字檔案中提取電子郵件地址並儲存到 JSON 陣列。

<edge_cases>
- **沒有找到電子郵件**：儲存空陣列 `[]`
- **重複電子郵件**：只保留唯一電子郵件
- **格式不正確的電子郵件**：跳過無效格式，記錄到 stderr
- **輸出格式**：字串陣列，每個元素一個電子郵件
</edge_cases>

<example_output>
```json
[
  "user1@example.com",
  "user2@example.com"
]
```
</example_output>
</quick_start>
```
</with_edge_cases>
</define_edge_cases>

<output_format_specification>
<principle>
當輸出格式重要時，精確指定它。展示範例。
</principle>

<vague_format>
```xml
<output>
生成一份包含分析結果的報告。
</output>
```
</vague_format>

<specific_format>
```xml
<output_format>
生成一份具有此精確結構的 markdown 報告：

```markdown
# 分析報告：[標題]

## 執行摘要
[1-2 段總結主要發現]

## 主要發現
- 發現 1 及支持資料
- 發現 2 及支持資料
- 發現 3 及支持資料

## 建議
1. 具體可行動的建議
2. 具體可行動的建議

## 附錄
[原始資料和詳細計算]
```

**要求**：
- 使用完全這些區段標題
- 執行摘要必須是 1-2 段
- 列出 3-5 個主要發現
- 提供 2-4 個建議
- 包含帶來源資料的附錄
</output_format>
```
</specific_format>
</output_format_specification>

<decision_criteria>
<principle>
當 Claude 必須做決定時，提供清晰的標準。
</principle>

<no_criteria>
```xml
<workflow>
分析資料並決定使用哪種視覺化。
</workflow>
```

**問題**：什麼因素應該指導這個決定？
</no_criteria>

<with_criteria>
```xml
<workflow>
分析資料並選擇適當的視覺化：

<decision_criteria>
**使用長條圖當**：
- 比較類別間的數量
- 少於 10 個類別
- 精確值很重要

**使用折線圖當**：
- 顯示隨時間的趨勢
- 連續資料
- 模式識別比精確值更重要

**使用散佈圖當**：
- 顯示兩個變數之間的關係
- 尋找相關性
- 個別資料點很重要
</decision_criteria>
</workflow>
```

**好處**：Claude 有客觀標準來做決定，而不是猜測。
</with_criteria>
</decision_criteria>

<constraints_and_requirements>
<principle>
清楚區分「必須做」、「最好有」和「必須不做」。
</principle>

<unclear_requirements>
```xml
<requirements>
報告應該包含財務資料、客戶指標和市場分析。如果有視覺化會很好。不要弄得太長。
</requirements>
```

**問題**：
- 三種內容類型都是必要的嗎？
- 視覺化是可選還是必要的？
- 多長算「太長」？
</unclear_requirements>

<clear_requirements>
```xml
<requirements>
<must_have>
- 財務資料（收入、成本、利潤率）
- 客戶指標（獲取、留存、終身價值）
- 市場分析（競爭、趨勢、機會）
- 最多 5 頁
</must_have>

<nice_to_have>
- 圖表和視覺化
- 產業基準
- 未來預測
</nice_to_have>

<must_not>
- 包含機密客戶名稱
- 超過 5 頁
- 使用未定義的技術術語
</must_not>
</requirements>
```

**好處**：清晰的優先順序和約束防止不一致。
</clear_requirements>
</constraints_and_requirements>

<success_criteria>
<principle>
定義成功的樣子。Claude 如何知道它成功了？
</principle>

<without_success_criteria>
```xml
<objective>
處理 CSV 檔案並生成報告。
</objective>
```

**問題**：這個任務什麼時候完成？什麼定義成功？
</without_success_criteria>

<with_success_criteria>
```xml
<objective>
處理 CSV 檔案並生成摘要報告。
</objective>

<success_criteria>
- CSV 中所有行成功解析
- 無資料驗證錯誤
- 生成包含所有必要區段的報告
- 報告儲存到 output/report.md
- 輸出檔案是有效的 markdown
- 過程無錯誤完成
</success_criteria>
```

**好處**：清晰的完成標準消除任務何時完成的歧義。
</with_success_criteria>
</success_criteria>

<testing_clarity>
<principle>
透過問自己測試你的指令：「我能把這些指令交給初級開發人員並期待正確的結果嗎？」
</principle>

<testing_process>
1. 閱讀你的技能指令
2. 移除只有你有的上下文（專案知識、未陳述的假設）
3. 識別模糊的術語或模糊的要求
4. 在需要的地方添加具體性
5. 與缺乏你的上下文的人測試
6. 根據他們的問題和困惑迭代

如果缺乏上下文的人有困難，Claude 也會。
</testing_process>
</testing_clarity>

<practical_examples>
<example domain="data_processing">
❌ **不清晰**：
```xml
<quick_start>
清理資料並移除壞條目。
</quick_start>
```

✅ **清晰**：
```xml
<quick_start>
<data_cleaning>
1. 移除必要欄位（name、email、date）為空的行
2. 將日期格式標準化為 YYYY-MM-DD
3. 根據電子郵件地址移除重複條目
4. 驗證電子郵件格式（必須包含 @ 和網域）
5. 將清理後的資料儲存到 output/cleaned_data.csv
</data_cleaning>

<success_criteria>
- 無空的必要欄位
- 所有日期為 YYYY-MM-DD 格式
- 無重複電子郵件
- 所有電子郵件格式有效
- 輸出檔案成功建立
</success_criteria>
</quick_start>
```
</example>

<example domain="code_generation">
❌ **不清晰**：
```xml
<quick_start>
撰寫一個處理使用者輸入的函式。
</quick_start>
```

✅ **清晰**：
```xml
<quick_start>
<function_specification>
撰寫一個具有此簽名的 Python 函式：

```python
def process_user_input(raw_input: str) -> dict:
    """
    驗證並解析使用者輸入。

    Args:
        raw_input: 來自使用者的原始字串（格式：「name:email:age」）

    Returns:
        具有 keys 的 dict：name (str)、email (str)、age (int)

    Raises:
        ValueError: 如果輸入格式無效
    """
```

**要求**：
- 使用冒號分隔符分割輸入
- 驗證電子郵件包含 @ 和網域
- 將年齡轉換為整數，如果不是數字則引發 ValueError
- 返回具有指定 keys 的字典
- 包含 docstring 和類型提示
</function_specification>

<success_criteria>
- 函式簽名符合規格
- 所有驗證檢查已實作
- 對無效輸入有正確的錯誤處理
- 包含類型提示
- 包含 docstring
</success_criteria>
</quick_start>
```
</example>
</practical_examples>
