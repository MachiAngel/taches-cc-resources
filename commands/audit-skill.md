---
description: 審核技能的 YAML 合規性、純 XML 結構、漸進式揭露和最佳實務
argument-hint: <skill-path>
---

<objective>
呼叫 skill-auditor 子代理來審核位於 $ARGUMENTS 的技能是否符合 Agent Skills 最佳實務。

這確保技能遵循正確的結構（純 XML、必要標籤、漸進式揭露）和有效性模式。
</objective>

<process>
1. 呼叫 skill-auditor 子代理
2. 傳遞技能路徑：$ARGUMENTS
3. 子代理將讀取更新後的最佳實務（包括純 XML 結構要求）
4. 子代理評估 XML 結構品質、必要/條件標籤、反模式
5. 檢視詳細結果，包含檔案:行號位置、合規分數和建議
</process>

<success_criteria>
- 子代理成功呼叫
- 參數正確傳遞給子代理
- 審核包含 XML 結構評估
</success_criteria>
