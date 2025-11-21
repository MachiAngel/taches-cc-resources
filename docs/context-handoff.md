# Claude Code 上下文交接

建立結構化的交接文件，在全新上下文中繼續工作而不遺失進度。

## 問題

你深入對話中，取得了重大進展，但需要開啟全新對話（上下文快滿了、切換任務，或只是想要乾淨的開始）。你會遺失所有關於完成了什麼、還剩什麼、以及為什麼做出這些決定的上下文。

## 解決方案

`/whats-next` 分析當前對話並在你的工作目錄中建立結構化的交接文件（`whats-next.md`）。在你的下一個對話中，用 `@whats-next.md` 引用它以無縫繼續。

## 指令

### `/whats-next`

分析對話並建立包含以下內容的完整交接文件：

1. **原始任務** - 最初被請求的內容
2. **已完成工作** - 詳細列出所有已完成的內容
3. **剩餘工作** - 仍需完成的具體任務
4. **嘗試過的方法** - 嘗試過什麼（包括失敗的）
5. **關鍵上下文** - 決策、限制條件、發現
6. **當前狀態** - 交付物的確切狀態

**輸出格式：**
```xml
<original_task>
Implement user authentication with JWT tokens
</original_task>

<work_completed>
- Created auth middleware in middleware/auth.ts:1-45
- Added JWT signing/verification in utils/jwt.ts:1-67
- Updated User model with password hashing in models/User.ts:23-34
- Created login endpoint in routes/auth.ts:12-56
</work_completed>

<work_remaining>
- Add token refresh endpoint in routes/auth.ts
- Implement logout (token blacklist) using Redis
- Add password reset flow (email + token verification)
- Write tests for auth middleware in tests/middleware/auth.test.ts
</work_remaining>

<attempted_approaches>
- Tried using session-based auth first but switched to JWT for statelessness
- Attempted to use Passport.js but found it overkill for this use case
</attempted_approaches>

<critical_context>
- Using jsonwebtoken library (already in dependencies)
- Tokens expire in 24h (configurable via JWT_EXPIRY env var)
- Password hashing uses bcrypt with 10 rounds
- Discovered: User.findByEmail returns null for missing users (handle this in routes)
- Redis connection required for token blacklist (not yet configured)
</critical_context>

<current_state>
- Auth middleware: Complete and tested
- JWT utils: Complete
- Login endpoint: Complete
- Token refresh: Not started
- Logout: Not started
- Password reset: Not started
- Tests: Not started
</current_state>
```

## 為什麼這方法有效

**保留進度：**
- 所有工作的精確檔案路徑和行號
- 包含推理的完整已完成工作
- 帶有精確位置的清晰剩餘任務
- 所有交付物的當前狀態追蹤

**防止浪費努力：**
- 記錄嘗試過的方法和失敗
- 捕捉死路以避免重複
- 記錄什麼沒有用以及為什麼

**防止範圍蔓延：**
- 只專注於完成原始請求
- 不添加新功能或「有也不錯」的內容
- 在上下文切換間維持任務邊界

**轉移關鍵知識：**
- 做出的關鍵決策和權衡
- 發現的技術限制和陷阱
- 環境細節和假設
- 參考過的文件

## 安裝

**全域安裝** - 在任何目錄都能使用：

```bash
cp whats-next.md ~/.claude/commands/
```

指令在任何地方都可用。每個專案在工作目錄中獲得自己的 `whats-next.md`。

## 使用方式

**當前對話結束時：**
```
You: /whats-next
Claude: [Analyzes conversation, writes whats-next.md]
✓ Created whats-next.md - reference with @whats-next.md in a new chat to continue
```

**新對話開始時：**
```
You: @whats-next.md continue this work
Claude: [Reads handoff document, understands context, resumes work]
```

## 工作流程範例

**對話 1（快滿了）：**
```
You: "Build a user dashboard with real-time analytics"
Claude: [Works on task, creates components, sets up data fetching...]
You: /whats-next

✓ Created whats-next.md
```

**對話 2（全新上下文）：**
```
You: @whats-next.md finish this
Claude: [Reads whats-next.md]
"I see we've completed the dashboard layout and real-time data
connection. Still need to add the chart components and error handling.
Continuing from src/components/Dashboard.tsx:67..."
```

## 檔案結構

**全域（安裝一次）：**
```
~/.claude/commands/
  whats-next.md         # Command
```

**按專案（需要時建立）：**
```
/your/project/
  whats-next.md         # Handoff document for this project

/another/project/
  whats-next.md         # Different project's handoff
```

## 提示

- 當上下文感覺滿了或雜亂時使用 `/whats-next`
- 在新對話中用 `@whats-next.md` 引用以無縫繼續
- 檔案每次都會被覆寫 - 它是快照，不是日誌
- 工作完成後刪除 `whats-next.md`
- 與 `/add-to-todos` 配合使用效果很好，用於長期任務追蹤

## 整合

**與待辦事項管理結合：**
- `/whats-next` 用於即時繼續（同一工作階段/當天）
- `/add-to-todos` 用於較長期的待辦清單（數週/數月）

使用 whats-next.md 處理「我午餐後會完成這個」，使用 TO-DOS.md 處理「我最終會處理這個」。

---

**有問題或改進建議？** 開啟 issue 或提交 PR。

—TÂCHES
