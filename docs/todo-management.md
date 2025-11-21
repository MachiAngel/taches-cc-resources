# Claude Code 待辦事項管理系統

在對話中途捕捉想法，而不打斷目前的工作。

當你深入對話時發現一個 bug、想到一個新功能，或注意到需要重構的地方——但不想失去對當前工作的專注——使用 `/add-to-todos` 來捕捉完整上下文。稍後，`/check-todos` 讓你能夠從當時的思緒準確地繼續。

**問題：** 你正在除錯認證功能時注意到日誌記錄很糟糕。你想修復它，但不是現在。你繼續工作，忘記了細節，幾週後已經記不得你想做什麼或為什麼。

**解決方案：** `/add-to-todos` 在當下捕捉想法、檔案路徑和推理過程。`/check-todos` 讓一切回來，完全不會遺失上下文。

## 指令

### `/add-to-todos [可選描述]`

將當前對話上下文捕捉為結構化的待辦項目，存入 `TO-DOS.md`。

**捕捉內容：**
- 對話中的具體問題或任務
- 包含行號的檔案路徑
- 技術細節（錯誤訊息、根本原因、限制條件）
- 時間戳記和上下文標題
- 解決方案提示（可選）

**格式：**
```markdown
## Brief Context Title - 2025-11-15 14:23

- **[Action] [Component]** - Brief description. **Problem:** What's wrong/why needed. **Files:** path/to/file.ts:123-145. **Solution:** Approach hints.
```

**使用方式：**
- `/add-to-todos` - 從當前對話推斷待辦事項
- `/add-to-todos fix authentication bug` - 使用提供的描述作為焦點

### `/check-todos`

列出待辦事項，讓你選擇一項，載入完整上下文，並從列表中移除。

**功能：**
1. 顯示帶日期的緊湊編號待辦列表
2. 等待選擇
3. 載入完整待辦上下文（問題/檔案/解決方案）
4. 檢查專案工作流程（CLAUDE.md、技能）
5. 如找到相關工作流程則建議
6. 從列表移除待辦項目
7. 準備開始工作

**工作流程偵測：**
- 讀取 `CLAUDE.md` 以取得專案特定模式
- 檢查 `.claude/skills/` 以尋找匹配的工作流程
- 將檔案路徑與領域配對（plugins/、mcp-servers/ 等）
- 提供選擇：調用技能或直接工作

## 為什麼這方法有效

**保持專注：**
- 不要為了追逐每個想法而打斷當前工作
- 在靈感閃現的瞬間捕捉
- 在不打斷流程的情況下建立改進待辦清單

**永不遺失想法：**
- 「應該重構這個...」→ 連同上下文一起捕捉
- 「這可以成為一個功能...」→ 連同理由一起保存
- 「需要調查...」→ 連同檔案路徑一起記錄

**帶著完整上下文恢復：**
- Claude 在幾週後也能獲得完整資訊
- 不會有「我當時在想什麼？」的時刻
- 精確的檔案、行號和推理完整保留

## 安裝

**全域安裝** - 這些指令在任何目錄都能使用：

```bash
cp add-to-todos.md ~/.claude/commands/
cp check-todos.md ~/.claude/commands/
```

安裝後，指令在任何地方都可用。每個專案在其工作目錄中都有自己的 `TO-DOS.md` - 待辦事項會自動按專案捕捉。

## 工作流程範例

**對話中途捕捉：**
```
You: "Fix the login redirect bug"
Claude: [investigating auth.ts, finds the issue]
You: "Actually, I notice the error handling here is messy too.
      Let's just fix the redirect for now."
You: /add-to-todos refactor error handling

[stays focused on login redirect, doesn't derail]
```

**那週稍後：**
```
You: /check-todos

Outstanding Todos:

1. Refactor error handling in auth flow (2025-11-15 14:23)
2. Add user preference caching (2025-11-14 09:30)
3. Research Redis vs Memcached (2025-11-12 16:45)

Reply with number: 1

Claude loads:
- **Refactor error handling in auth flow** - Error handling in
  authentication is inconsistent and hard to debug. **Problem:**
  Try-catch blocks scattered across auth.ts, no centralized error
  logging, generic error messages. **Files:** auth.ts:145-230,
  middleware/error.ts:12-45. **Solution:** Centralize error
  handling, add structured logging, improve error messages.

[Removes from list, starts work with full context]
```

## 檔案結構

**全域（安裝一次，到處使用）：**
```
~/.claude/commands/
  add-to-todos.md        # Add todo command
  check-todos.md         # Check/select todo command
```

**按專案（在工作目錄中自動建立）：**
```
/your/project/
  TO-DOS.md              # Project-specific todos

/another/project/
  TO-DOS.md              # Different project's todos
```

每個專案維護自己的待辦列表。指令是全域的，待辦事項是本地的。

## 提示

- 大量使用 `/add-to-todos` - 捕捉任何你可能會重新訪問的內容
- 發現時包含具體的行號
- 結構化格式確保 Claude 之後有足夠的上下文
- 開始工作時待辦事項會被移除 - 如果未完成，帶著新上下文重新添加
- 空白區塊會自動清理

## 與工作流程整合

系統在開始工作前會檢查已建立的工作流程：
- 外掛開發 → 檢查外掛技能
- MCP 伺服器 → 檢查 MCP 工作流程
- 通用任務 → 直接工作

這確保你自動遵循專案特定模式並使用正確的工具。

---

**觀看完整說明：** [YouTube](https://youtu.be/SAhOHNpdDa8)

**有問題或改進建議？** 開啟 issue 或提交 PR。

—TÂCHES
