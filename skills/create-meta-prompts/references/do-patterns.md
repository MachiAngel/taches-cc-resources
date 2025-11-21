<overview>
用於產生成品（程式碼、文件、設計等）的執行任務提示詞模式。
</overview>

<prompt_template>
```xml
<objective>
{清楚陳述要建立/創建/修復什麼}

Purpose: {為何重要，能實現什麼}
Output: {將產生什麼成品}
</objective>

<context>
{如果有串連，參考的研究/計畫檔案}
@{topic}-research.md
@{topic}-plan.md

{專案上下文}
@relevant-files
</context>

<requirements>
{具體功能需求}
{品質需求}
{限制和邊界}
</requirements>

<implementation>
{要遵循的特定方法或模式}
{要避免什麼以及為什麼}
{整合點}
</implementation>

<output>
建立/修改檔案：
- `./path/to/file.ext` - {描述}

{對於複雜輸出，指定結構}
</output>

<verification>
宣告完成前：
- {具體測試或檢查}
- {如何確認有效}
- {要驗證的邊界情況}
</verification>

<summary_requirements>
建立 `.prompts/{num}-{topic}-{purpose}/SUMMARY.md`

載入範本：[summary-template.md](summary-template.md)

對於 Do 提示詞，包含建立的檔案部分及路徑和描述。強調實作了什麼以及測試狀態。下一步通常是：執行測試或執行下一階段。
</summary_requirements>

<success_criteria>
{清晰、可衡量的標準}
- {標準 1}
- {標準 2}
- 已建立 SUMMARY.md，包含檔案清單和下一步
</success_criteria>
```
</prompt_template>

<key_principles>

<reference_chain_artifacts>
如果研究或計畫存在，始終參考它們：
```xml
<context>
Research findings: @.prompts/001-auth-research/auth-research.md
Implementation plan: @.prompts/002-auth-plan/auth-plan.md
</context>
```
</reference_chain_artifacts>

<explicit_output_location>
每個成品都需要清晰的路徑：
```xml
<output>
Create files in ./src/auth/:
- `./src/auth/middleware.ts` - JWT 驗證中介軟體
- `./src/auth/types.ts` - Auth 類型定義
- `./src/auth/utils.ts` - 輔助函式
</output>
```
</explicit_output_location>

<verification_matching>
包含與任務匹配的驗證：
- 程式碼：執行測試、型別檢查、lint
- 文件：檢查結構、驗證連結
- 設計：對照需求檢視
</verification_matching>

</key_principles>

<complexity_variations>

<simple_do>
單一成品範例：
```xml
<objective>
建立一個驗證電子郵件地址的工具函式。
</objective>

<requirements>
- 支援標準電子郵件格式
- 傳回布林值
- 處理邊界情況（空、null）
</requirements>

<output>
建立：`./src/utils/validate-email.ts`
</output>

<verification>
使用以下測試：有效電子郵件、無效格式、邊界情況
</verification>
```
</simple_do>

<complex_do>
具有依賴的多個成品：
```xml
<objective>
使用 JWT token 實作使用者認證系統。

Purpose: 為應用程式啟用安全的使用者會話
Output: Auth 中介軟體、路由、類型和測試
</objective>

<context>
Research: @.prompts/001-auth-research/auth-research.md
Plan: @.prompts/002-auth-plan/auth-plan.md
Existing user model: @src/models/user.ts
</context>

<requirements>
- JWT access tokens（15 分鐘過期）
- Refresh token 輪換
- 安全的 httpOnly cookies
- 認證端點的速率限制
</requirements>

<implementation>
遵循 auth-research.md 中的模式：
- 使用 jose 函式庫處理 JWT（不是 jsonwebtoken - 見研究）
- 按照 OWASP 指南實作 refresh 輪換
- 在資料庫中儲存雜湊後的 refresh tokens

避免：
- 在 localStorage 中儲存 tokens（有 XSS 漏洞）
- 長期有效的 access tokens（安全風險）
</implementation>

<output>
在 ./src/auth/ 中建立：
- `middleware.ts` - JWT 驗證、refresh 邏輯
- `routes.ts` - 登入、登出、refresh 端點
- `types.ts` - Token payload、auth 類型
- `utils.ts` - Token 產生、雜湊

在 ./src/auth/__tests__/ 中建立：
- `auth.test.ts` - 所有 auth 函式的單元測試
</output>

<verification>
1. 執行測試套件：`npm test src/auth`
2. 型別檢查：`npx tsc --noEmit`
3. 手動測試：登入流程、token refresh、登出
4. 安全檢查：驗證 httpOnly cookies、token 過期
</verification>

<success_criteria>
- 所有測試通過
- 無型別錯誤
- 登入/登出/refresh 流程正常
- Tokens 適當保護
- 遵循研究中的模式
</success_criteria>
```
</complex_do>

</complexity_variations>

<non_code_examples>

<document_creation>
```xml
<objective>
為認證端點建立 API 文件。

Purpose: 讓前端團隊能夠整合認證
Output: OpenAPI 規格 + markdown 指南
</objective>

<context>
Implementation: @src/auth/routes.ts
Types: @src/auth/types.ts
</context>

<requirements>
- OpenAPI 3.0 規格
- 請求/回應範例
- 錯誤碼和處理
- 認證流程圖
</requirements>

<output>
- `./docs/api/auth.yaml` - OpenAPI 規格
- `./docs/guides/authentication.md` - 整合指南
</output>

<verification>
- 驗證 OpenAPI 規格：`npx @redocly/cli lint docs/api/auth.yaml`
- 檢查所有端點都有文件
- 驗證範例與實際實作相符
</verification>
```
</document_creation>

<design_architecture>
```xml
<objective>
為多租戶 SaaS 應用程式設計資料庫架構。

Purpose: 支援客戶隔離和擴展
Output: 架構圖 + migration 檔案
</objective>

<context>
Research: @.prompts/001-multitenancy-research/multitenancy-research.md
Current schema: @prisma/schema.prisma
</context>

<requirements>
- 每個租戶的列級安全性
- 共享基礎設施模型
- 支援租戶專屬自訂
- 稽核日誌
</requirements>

<output>
- `./docs/architecture/tenant-schema.md` - 架構設計文件
- `./prisma/migrations/add-tenancy/` - Migration 檔案
</output>

<verification>
- Migration 執行無錯誤
- RLS 策略正確隔離資料
- 1000 個租戶時效能可接受
</verification>
```
</design_architecture>

</non_code_examples>
