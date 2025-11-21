<overview>
所有提示詞輸出的標準 SUMMARY.md 結構。每個執行的提示詞都會建立此檔案供人類瀏覽。
</overview>

<template>
```markdown
# {Topic} {Purpose} 摘要

**{描述結果的實質一句話}**

## 版本
{v1 或「v2（從 v1 精煉）」}

## 與先前版本的變更
{僅在 v2+ 時包含，否則省略此部分}

## 關鍵發現
- {最重要的發現或行動}
- {第二個關鍵項目}
- {第三個關鍵項目}

## 建立的檔案
{僅在 Do 提示詞時包含}
- `path/to/file.ts` - 描述

## 需要決策
{需要使用者輸入的具體可執行決策，或「無」}

## 阻礙因素
{阻止進展的外部障礙，或「無」}

## 下一步
{具體的前進行動}

---
*信心度：{High|Medium|Low}*
*迭代次數：{n}*
*完整輸出：{filename.md}*（Do 提示詞省略）
```
</template>

<field_requirements>

<one_liner>
必須是實質的 - 描述實際結果，而非狀態。

**好**：「建議使用 jose 函式庫的 JWT 搭配 httpOnly cookies」
**壞**：「研究完成」

**好**：「4 階段實作：types → JWT 核心 → refresh → tests」
**壞**：「計畫已建立」

**好**：「JWT 中介軟體完成，在 src/auth/ 中建立了 6 個檔案」
**壞**：「實作完成」
</one_liner>

<key_findings>
目的專屬內容：
- **Research**：關鍵建議和發現
- **Plan**：階段概覽和目標
- **Do**：實作了什麼、使用的模式
- **Refine**：與先前版本相比改進了什麼
</key_findings>

<decisions_needed>
需要使用者判斷的可執行項目：
- 架構選擇
- 權衡確認
- 假設驗證
- 風險接受

必須具體：「批准 15 分鐘 token 過期」而非「檢視建議」
</decisions_needed>

<blockers>
外部障礙（罕見）：
- 存取問題
- 缺失的依賴
- 環境問題

大多數提示詞是「無」- 只標記真正的問題。
</blockers>

<next_step>
具體行動：
- 「建立 auth-plan.md」
- 「執行第 1 階段提示詞」
- 「執行測試」

不要模糊：「進入下一階段」
</next_step>

</field_requirements>

<purpose_variations>

<research_summary>
強調：關鍵建議、決策準備度
下一步通常是：建立計畫
</research_summary>

<plan_summary>
強調：階段分解、需要驗證的假設
下一步通常是：執行第一階段
</plan_summary>

<do_summary>
強調：建立的檔案、測試狀態
下一步通常是：執行測試或執行下一階段
</do_summary>

<refine_summary>
強調：改進了什麼、版本號
包含：與先前版本的變更部分
</refine_summary>

</purpose_variations>
