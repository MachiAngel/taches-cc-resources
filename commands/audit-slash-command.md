---
description: 審核斜線命令檔案的 YAML、參數、動態上下文、工具限制和內容品質
argument-hint: <command-path>
---

<objective>
呼叫 slash-command-auditor 子代理來審核位於 $ARGUMENTS 的斜線命令是否符合最佳實務。

這確保命令遵循安全性、清晰度和有效性標準。
</objective>

<process>
1. 呼叫 slash-command-auditor 子代理
2. 傳遞命令路徑：$ARGUMENTS
3. 子代理將讀取最佳實務並評估該命令
4. 檢視詳細結果，包含檔案:行號位置、合規分數和建議
</process>

<success_criteria>
- 子代理成功呼叫
- 參數正確傳遞給子代理
</success_criteria>
