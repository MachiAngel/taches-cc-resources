# 建立代理技能

用自然語言描述你想要的功能來建立技能。

## 問題

你有一個可重複的工作流程——PDF 處理、API 整合、星象圖表——而你希望 Claude 能夠一致地處理它。建立有效的技能需要了解 YAML frontmatter、XML 結構、漸進式揭露、參考檔案，以及其他十幾種模式。

## 解決方案

`/create-agent-skill` 會詢問釐清問題、在需要時研究 API，並自動生成結構正確的技能檔案。當第一次無法完美運作時，`/heal-skill` 會分析出了什麼問題，並根據實際有效的方式更新技能。

## 指令

### `/create-agent-skill [描述]`

描述你想要什麼。Claude 會建立技能。

**功能：**

1. 詢問釐清問題（範圍、輸出格式、所需 API）
2. 如果涉及外部服務，研究當前 API 文件
3. 生成具有正確結構和參考檔案的技能
4. 建立斜線指令包裝器以便於呼叫

**使用方式：**

```bash
# 描述你想要的功能
/create-agent-skill 我想從出生資料生成本命盤

# 或從選單開始
/create-agent-skill
# 選擇「建立新技能」或「更新現有技能」
```

### `/heal-skill [問題]`

Claude 從失敗中學習並改進技能。

**功能：**

1. 從對話上下文中偵測正在執行的技能
2. 分析技能說要做的事情與實際有效的方式
3. 提出具體修正建議並顯示修改前後的差異
4. 獲得批准後，套用變更，可選擇性地提交

**使用方式：**

```bash
# 在遇到問題後
/heal-skill

# 或指定問題
/heal-skill API 端點已被棄用
```

## 安裝

**安裝指令**（全域）：

```bash
cp commands/*.md ~/.claude/commands/
```

**安裝技能**：

```bash
cp -r skills/* ~/.claude/skills/
```

## 範例工作流程

**建立技能：**

```
你：/create-agent-skill 我想從出生資料生成占星本命盤

Claude：[詢問關於計算、輸出格式、視覺化風格的問題]

你：[回答問題]

Claude：[研究 Python 占星函式庫]
Claude：[建立技能和斜線指令包裝器]

✓ 已建立技能：generate-natal-chart
✓ 已建立指令：/generate-natal-chart
```

**使用技能：**

```
你：/generate-natal-chart Lex, 1994年1月24日, 凌晨12:12, 英國倫敦

Claude：[執行技能，遇到 API 問題，找出修正方法]

✓ 已生成本命盤
```

**從失敗中修復：**

```
你：/heal-skill

Claude：[分析對話]
「技能參考了已棄用的 V5 API 屬性。
以下是需要更改的內容...」

[顯示修改前後的差異]

是否要套用這些變更？
1. 是，套用並提交
2. 套用但不提交
3. 修改變更內容
4. 取消

你：1

Claude：[套用修正，提交]

✓ 技能已修復
```

**下次執行正確運作：**

```
你：/generate-natal-chart Lex, 1994年1月24日, 凌晨12:12, 英國倫敦

Claude：[第一次嘗試就正確生成圖表]
```

## 檔案結構

```
create-agent-skills/
├── README.md
├── commands/
│   ├── create-agent-skill.md
│   └── heal-skill.md
└── skills/
    └── create-agent-skills/
        ├── SKILL.md
        └── references/
            ├── api-security.md
            ├── be-clear-and-direct.md
            ├── common-patterns.md
            ├── core-principles.md
            ├── executable-code.md
            ├── iteration-and-testing.md
            ├── skill-structure.md
            ├── use-xml-tags.md
            └── workflows-and-validation.md
```

## 為什麼這有效

**自我改進循環：**

- 使用真實 API 遇到真實問題
- `/heal-skill` 捕捉實際有效的方式
- 未來執行能正確運作

**自動研究：**

- 偵測何時涉及外部 API
- 在建立前取得當前文件
- 避免使用已棄用的模式

**正確結構：**

- 純 XML 確保可靠的解析
- 漸進式揭露保持技能精簡
- 參考檔案提供深入文件

---

**觀看完整說明：** [YouTube](https://youtu.be/LJI7FafIDg4)

**問題或改進建議？** 開啟 issue 或提交 PR。

—TÂCHES
