# 建立元提示詞

[meta-prompting](../../prompts/meta-prompting/) 系統的技能化演進版本。為 Claude 對 Claude 的工作流程建立最佳化提示詞，具備改進的依賴偵測和結構化輸出功能。

## 問題

複雜任務受益於分階段工作流程：先研究、再規劃、然後實作。但手動製作能產生結構化輸出供後續提示詞使用的提示詞相當繁瑣。每個階段都需要元資料（信心度、依賴項、待解問題），以便下一階段能夠解析。

## 解決方案

`/create-meta-prompt` 建立專為多階段工作流程設計的提示詞。輸出（research.md、plan.md）以 XML 元資料結構化，便於後續提示詞有效解析。每個提示詞都有自己的資料夾，具備清晰的來源追蹤和自動依賴偵測。

## 命令

### `/create-meta-prompt [描述]`

描述你的任務。Claude 會建立針對其目的最佳化的提示詞。

**功能：**
1. 判定目的：Do（執行）、Plan（策略）或 Research（蒐集資訊）
2. 偵測現有的研究/計畫檔案以進行串連
3. 使用目的專屬結構建立提示詞
4. 儲存至 `.prompts/{number}-{topic}-{purpose}/`
5. 以依賴感知方式執行

**使用方式：**
```bash
# 研究任務
/create-meta-prompt research authentication options for the app

# 規劃任務
/create-meta-prompt plan the auth implementation approach

# 實作任務
/create-meta-prompt implement JWT authentication
```

## 安裝

**安裝命令**（全域）：
```bash
cp commands/*.md ~/.claude/commands/
```

**安裝技能**：
```bash
cp -r skills/* ~/.claude/skills/
```

## 範例工作流程

**完整的研究 → 規劃 → 實作串連：**

```
你：/create-meta-prompt research authentication libraries for Node.js

Claude：[詢問關於深度、來源、輸出格式的問題]

你：[回答問題]

Claude：[建立研究提示詞]
✓ 已建立：.prompts/001-auth-research/001-auth-research.md

接下來？
1. 立即執行提示詞
2. 先檢視/編輯提示詞

你：1

Claude：[執行研究]
✓ 輸出：.prompts/001-auth-research/auth-research.md
```

```
你：/create-meta-prompt plan the auth implementation

Claude：找到現有檔案：auth-research.md
此提示詞是否應參考任何現有研究？

你：[選擇 auth-research.md]

Claude：[建立參考該研究的規劃提示詞]
✓ 已建立：.prompts/002-auth-plan/002-auth-plan.md

你：1

Claude：[執行規劃，讀取研究輸出]
✓ 輸出：.prompts/002-auth-plan/auth-plan.md
```

```
你：/create-meta-prompt implement the auth system

Claude：找到現有檔案：auth-research.md、auth-plan.md
[偵測到應該參考該計畫]

Claude：[建立實作提示詞]
✓ 已建立：.prompts/003-auth-implement/003-auth-implement.md

你：1

Claude：[按照計畫執行實作]
✓ 實作完成
```

## 檔案結構

```
create-meta-prompts/
├── README.md
├── commands/
│   └── create-meta-prompt.md
└── skills/
    └── create-meta-prompts/
        ├── SKILL.md
        └── references/
            ├── do-patterns.md
            ├── plan-patterns.md
            ├── research-patterns.md
            ├── question-bank.md
            └── intelligence-rules.md
```

**產生的提示詞結構：**
```
.prompts/
├── 001-auth-research/
│   ├── completed/
│   │   └── 001-auth-research.md    # 提示詞（執行後封存）
│   └── auth-research.md            # 輸出
├── 002-auth-plan/
│   ├── completed/
│   │   └── 002-auth-plan.md
│   └── auth-plan.md
└── 003-auth-implement/
    └── 003-auth-implement.md       # 提示詞
```

## 為何有效

**用於串連的結構化輸出：**
- 研究和計畫輸出包含 XML 元資料
- `<confidence>`、`<dependencies>`、`<open_questions>`、`<assumptions>`
- 後續提示詞可解析並據此行動

**自動依賴偵測：**
- 掃描現有的研究/計畫檔案
- 建議相關檔案進行串連
- 以正確順序執行（順序/並行/混合）

**清晰的來源追蹤：**
- 每個提示詞都有自己的資料夾
- 輸出與其提示詞保存在一起
- 已完成的提示詞單獨封存

---

**有問題或改進建議？** 開啟 issue 或提交 PR。

—TÂCHES
