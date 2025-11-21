---
description: 審核子代理配置的角色定義、提示品質、工具選擇、XML 結構合規性和有效性
argument-hint: <subagent-path>
---

<objective>
呼叫 subagent-auditor 子代理來審核位於 $ARGUMENTS 的子代理是否符合最佳實務，包括純 XML 結構標準。

這確保子代理遵循正確的結構、配置、純 XML 格式和實作模式。
</objective>

<process>
1. 呼叫 subagent-auditor 子代理
2. 傳遞子代理路徑：$ARGUMENTS
3. 子代理將讀取最佳實務並評估配置
4. 檢視詳細結果，包含檔案:行號位置、合規分數和建議
</process>

<success_criteria>
- 子代理成功呼叫
- 參數正確傳遞給子代理
</success_criteria>
