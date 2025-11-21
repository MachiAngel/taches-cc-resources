# Claude Code 元提示系統

一種系統化的方法，透過將提示工程委託給 Claude 本身來使用 Claude Code 建構複雜軟體。

## 問題

在建構複雜功能時，大多數人要麼：

- 寫模糊的提示 → 得到平庸的結果 → 迭代 20 次以上
- 花數小時手動撰寫詳細提示
- 讓主要上下文視窗充斥著混在一起的探索、分析和實作

## 解決方案

此系統將**分析**與**執行**分開：

1. **分析階段**（主要上下文）：用自然語言告訴 Claude 你想要什麼。它會詢問澄清問題、分析你的程式碼庫，並產生嚴謹、規格等級的提示。

2. **執行階段**（全新子代理）：產生的提示在乾淨的上下文視窗中執行，第一次就產出高品質的實作。

## 為什麼這方法有效

系統始終產生具有以下特點的提示：

- **XML 結構** 提供清晰的語義組織
- **上下文「為什麼」** - 解釋目的、受眾和目標
- **成功標準** - 具體、可衡量的結果
- **驗證協議** - 如何測試它是否有效
- **「避免什麼及為什麼」** - 透過推理防止常見錯誤
- **擴展思考觸發器** - 用於需要深度分析的複雜任務
- **權衡分析** - 考慮多種方法及其影響

大多數開發者不會自然地思考所有這些面向。此系統每次都會。

## 安裝

**全域安裝** - 指令在任何目錄都能使用：

```bash
cp create-prompt.md ~/.claude/commands/
cp run-prompt.md ~/.claude/commands/
```

**為每個專案建立提示目錄**（可選 - 若缺少會自動建立）：

```bash
cd /your/project
mkdir .prompts
```

`/create-prompt` 和 `/run-prompt` 指令在任何地方都可用。每個專案在工作目錄的 `.prompts/` 中儲存其提示。

## 使用方式

### 基本工作流程

```bash
# 1. 描述你想要什麼
/create-prompt I want to build a dashboard for user analytics with real-time graphs

# 2. 回答澄清問題（如果被問到）
# Claude 會詢問具體細節：資料來源、圖表類型、框架等。

# 3. 審查並確認
# Claude 會展示它理解的內容並詢問你是否要繼續

# 4. 選擇執行策略
# 提示建立後，你會得到選項：
# 1. Run prompt now
# 2. Review/edit prompt first
# 3. Save for later
# 4. Other

# 5. 執行
# 如果你選擇 "1"，它會自動在全新的子代理中執行提示
```

### 何時使用

**使用元提示的情況：**

- 跨多個檔案的複雜重構
- 需要架構決策的新功能
- 資料庫遷移和結構變更
- 需要分析的效能最佳化
- 任何有 3 個以上不同步驟的任務

**跳過元提示的情況：**

- 簡單編輯（更改背景顏色）
- 單一檔案調整
- 明顯、直接的任務
- 快速實驗

### 進階：多個提示

對於複雜專案，Claude 可能會將你的請求拆分為多個提示：

**平行執行**（獨立任務）：

```bash
# Claude 偵測到獨立模組並提供：
# 1. Run all prompts in parallel now (launches 3 sub-agents simultaneously)
# 2. Run prompts sequentially instead
# 3. Review/edit prompts first
```

**順序執行**（依賴任務）：

```bash
# Claude 偵測到依賴關係並提供：
# 1. Run prompts sequentially now (one completes before next starts)
# 2. Run first prompt only
# 3. Review/edit prompts first
```

### 提示組織

**全域指令，按專案提示：**

```
~/.claude/commands/          # Install once
  create-prompt.md
  run-prompt.md

/your/project/              # Each project has its own prompts
  .prompts/
    ├── 001-implement-auth.md
    ├── 002-create-dashboard.md
    └── completed/
        └── 001-implement-auth.md  # Archived after execution

/another/project/           # Different project, different prompts
  .prompts/
    └── 001-setup-database.md
```

成功執行後，提示會自動移至 `.prompts/completed/` 並附帶元資料。

## 為什麼這方法有效

系統透過以下方式將模糊的想法轉換為嚴謹的規格：

1. **詢問正確的問題** - 在產生任何內容之前澄清歧義
2. **自動添加結構** - XML 標籤、成功標準、驗證步驟
3. **解釋限制條件** - 不只是「什麼」而是「為什麼」應該以某種方式完成
4. **思考失敗模式** - 「避免什麼及為什麼」防止常見錯誤
5. **定義完成** - 清晰、可衡量的成功標準讓你知道何時完成

這種系統化思考層次在手動維護時很困難，尤其是當你專注於解決問題本身時。

## 上下文優勢

使用 Claude Max 方案，token 用量不重要。重要的是**上下文品質**。

**沒有元提示：**

- 主視窗充滿：程式碼庫探索 + 需求收集 + 實作 + 除錯 + 迭代
- 上下文變得雜亂，分析工作與執行混在一起

**有元提示：**

- 主視窗：乾淨的需求收集和提示產生
- 子代理：只有純淨規格的全新上下文
- 結果：更高品質的實作，更清晰的關注點分離

## 最佳結果提示

1. **初始請求時使用對話方式** - 不要試圖自己寫完美的提示，只需自然地解釋你想要什麼

2. **徹底回答澄清問題** - 你的答案品質直接影響產生的提示

3. **審查產生的提示** - 它們以 markdown 檔案儲存；你可以在執行前編輯它們

4. **信任系統** - 它會詢問「避免什麼及為什麼」、定義成功標準，並包含你可能忘記的驗證步驟

5. **使用平行執行** - 如果 Claude 偵測到獨立任務，平行執行可以節省時間而不用擔心 token

## 底層運作原理

1. **create-prompt** 使用結構化思考分析你的請求：

   - 清晰度檢查（同事能理解這個嗎？）
   - 任務複雜度評估
   - 單一或多個提示決策
   - 平行或順序執行策略
   - 所需推理深度
   - 專案上下文需求
   - 驗證需求

2. 有條件地包含進階功能：

   - 複雜推理的擴展思考觸發器
   - 野心任務的「超越基礎」語言
   - 限制條件的「為什麼」解釋
   - 平行工具呼叫指導
   - 代理工作流程的工具使用後反思

3. **run-prompt** 委託給全新的子代理：
   - 讀取產生的提示
   - 以乾淨上下文產生子代理
   - 等待完成
   - 將提示歸檔至 `/completed/`
   - 返回整合結果

## 致謝

由 TÂCHES 開發，用於系統化、高品質的 Claude Code 工作流程。

---

**觀看完整說明：** [YouTube](https://youtu.be/8_7Sq6Vu0S4)

**有問題或改進建議？** 開啟 issue 或提交 PR。

—TÂCHES
