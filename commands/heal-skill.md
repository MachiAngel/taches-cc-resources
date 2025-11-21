---
description: 應用執行期間發現的修正來修復技能文件，並包含核准工作流程
argument-hint: [選用：要修復的具體問題]
allowed-tools: [Read, Edit, Bash(ls:*), Bash(git:*)]
---

<objective>
根據執行期間發現的修正來更新技能的 SKILL.md 和相關檔案。

分析對話以偵測正在執行的技能、反思出了什麼問題、提出具體修復、獲得使用者核准，然後應用變更並可選擇提交。
</objective>

<context>
技能偵測：!`ls -1 ./skills/*/SKILL.md | head -5`
</context>

<quick_start>
<workflow>
1. **偵測技能**：從對話上下文（呼叫訊息、最近的 SKILL.md 參照）
2. **反思**出了什麼問題以及您如何發現修復方法
3. **呈現**提議的變更，包含前後對照差異
4. **獲得核准**後才進行任何編輯
5. **應用**變更並可選擇提交
</workflow>
</quick_start>

<process>
<step_1 name="detect_skill">
從對話上下文識別技能：

- 尋找技能呼叫訊息
- 檢查最近參照的 SKILL.md
- 檢查目前任務上下文

設定：`SKILL_NAME=[skill-name]` 和 `SKILL_DIR=./skills/$SKILL_NAME`

如果不清楚，詢問使用者。
</step_1>

<step_2 name="reflection_and_analysis">
如果提供了 $ARGUMENTS 則聚焦於此，否則分析更廣泛的上下文。

確定：
- **什麼是錯的**：引用 SKILL.md 中不正確的具體區段
- **發現方法**：Context7、錯誤訊息、試驗和錯誤、文件查閱
- **根本原因**：過時的 API、不正確的參數、錯誤的端點、缺少上下文
- **影響範圍**：單一區段還是多個？相關檔案受影響？
- **提議的修復**：哪些檔案、哪些區段、每個的前後對照
</step_2>

<step_3 name="scan_affected_files">
```bash
ls -la $SKILL_DIR/
ls -la $SKILL_DIR/references/ 2>/dev/null
ls -la $SKILL_DIR/scripts/ 2>/dev/null
```
</step_3>

<step_4 name="present_proposed_changes">
以此格式呈現變更：

```
**正在修復的技能：**[skill-name]
**發現的問題：**[1-2 句摘要]
**根本原因：**[簡短解釋]

**要修改的檔案：**
- [ ] SKILL.md
- [ ] references/[file].md
- [ ] scripts/[file].py

**提議的變更：**

### 變更 1：SKILL.md - [區段名稱]
**位置：**SKILL.md 第 [X] 行

**目前（不正確）：**
```
[目前檔案的確切文字]
```

**修正後：**
```
[新文字]
```

**原因：**[為什麼這能修復問題]

[對所有檔案的每個變更重複]

**影響評估：**
- 影響：[身份驗證/API 端點/參數/範例/等]

**驗證：**
這些變更將防止：[觸發此修復的具體錯誤]
```
</step_4>

<step_5 name="request_approval">
```
我應該應用這些變更嗎？

1. 是，應用並提交所有變更
2. 應用但不提交（讓我先檢視）
3. 修改變更（我會提供回饋）
4. 取消（不做變更）

選擇 (1-4)：
```

**等待使用者回應。未經核准不要繼續。**
</step_5>

<step_6 name="apply_changes">
只在核准後（選項 1 或 2）：

1. 對所有檔案的每個修正使用 Edit 工具
2. 讀回修改的區段以驗證
3. 如果是選項 1，以結構化訊息提交，顯示修復了什麼
4. 確認完成並附帶檔案列表
</step_6>
</process>

<success_criteria>
- 從對話上下文正確偵測技能
- 所有不正確的區段都已識別並有前後對照
- 使用者在應用前核准變更
- 所有編輯已應用於 SKILL.md 和相關檔案
- 變更已透過讀回驗證
- 如果使用者選擇選項 1 則建立 Git 提交
- 完成確認附帶檔案列表
</success_criteria>

<verification>
完成前：

- 讀回每個修改的區段以確認變更已應用
- 確保跨檔案一致性（SKILL.md 範例與 references/ 匹配）
- 驗證如果選擇選項 1 則 git 提交已建立
- 檢查沒有意外修改的檔案
</verification>
