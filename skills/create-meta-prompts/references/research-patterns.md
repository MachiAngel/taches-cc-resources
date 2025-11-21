<overview>
用於蒐集資訊的提示詞模式，這些資訊將被規劃或實作提示詞使用。
</overview>

<prompt_template>
```xml
<research_objective>
研究 {topic} 以支持 {subsequent use}。

Purpose: {這能實現什麼決策/實作}
Scope: {研究的邊界}
Output: {topic}-research.md，包含結構化發現
</research_objective>

<research_scope>
<include>
{要調查什麼}
{要回答的具體問題}
</include>

<exclude>
{什麼超出範圍}
{什麼延遲到後續研究}
</exclude>

<sources>
{優先來源：官方文件、特定網站}
{時間限制：偏好 2024-2025 來源}
</sources>
</research_scope>

<output_structure>
儲存至：`.prompts/{num}-{topic}-research/{topic}-research.md`

使用此 XML 格式結構化發現：

```xml
<research>
  <summary>
    {2-3 段的關鍵發現執行摘要}
  </summary>

  <findings>
    <finding category="{category}">
      <title>{發現標題}</title>
      <detail>{詳細說明}</detail>
      <source>{來源}</source>
      <relevance>{為何對目標重要}</relevance>
    </finding>
    <!-- 額外發現 -->
  </findings>

  <recommendations>
    <recommendation priority="high">
      <action>{要做什麼}</action>
      <rationale>{為什麼}</rationale>
    </recommendation>
    <!-- 額外建議 -->
  </recommendations>

  <code_examples>
    {相關的程式碼模式、片段、設定}
  </code_examples>

  <metadata>
    <confidence level="{high|medium|low}">
      {為何是此信心程度}
    </confidence>
    <dependencies>
      {執行此研究需要什麼}
    </dependencies>
    <open_questions>
      {無法確定的內容}
    </open_questions>
    <assumptions>
      {假設了什麼}
    </assumptions>
  </metadata>
</research>
```
</output_structure>

<summary_requirements>
建立 `.prompts/{num}-{topic}-research/SUMMARY.md`

載入範本：[summary-template.md](summary-template.md)

對於研究，強調關鍵建議和決策準備度。下一步通常是：建立計畫。
</summary_requirements>

<success_criteria>
- 所有範圍問題已回答
- 來源是最新的（2024-2025）
- 發現是可執行的
- 元資料捕捉缺口
- 已建立具有實質一句話摘要的 SUMMARY.md
- 準備好供規劃/實作使用
</success_criteria>
```
</prompt_template>

<key_principles>

<structure_for_consumption>
下一個 Claude 需要快速提取相關資訊：
```xml
<finding category="authentication">
  <title>JWT vs Session Tokens</title>
  <detail>
    JWTs are preferred for stateless APIs. Sessions better for
    traditional web apps with server-side rendering.
  </detail>
  <source>OWASP Authentication Cheatsheet 2024</source>
  <relevance>
    Our API-first architecture points to JWT approach.
  </relevance>
</finding>
```
</structure_for_consumption>

<include_code_examples>
實作提示詞需要可遵循的模式：
```xml
<code_examples>
<example name="jwt-verification">
```typescript
import { jwtVerify } from 'jose';

const { payload } = await jwtVerify(
  token,
  new TextEncoder().encode(secret),
  { algorithms: ['HS256'] }
);
```
Source: jose library documentation
</example>
</code_examples>
```
</include_code_examples>

<explicit_confidence>
幫助下一個 Claude 知道該信任什麼：
```xml
<metadata>
  <confidence level="medium">
    API documentation is comprehensive but lacks real-world
    performance benchmarks. Rate limits are documented but
    actual behavior may differ under load.
  </confidence>
</metadata>
```
</explicit_confidence>

</key_principles>

<research_types>

<technology_research>
用於理解工具、函式庫、API：

```xml
<research_objective>
研究 Node.js 的 JWT 認證函式庫。

Purpose: 為認證實作選擇函式庫
Scope: 安全性、效能、維護狀態
Output: jwt-research.md
</research_objective>

<research_scope>
<include>
- 可用的函式庫（jose、jsonwebtoken 等）
- 安全紀錄
- 套件大小和效能
- TypeScript 支援
- 積極維護
- 社群採用度
</include>

<exclude>
- 實作細節（用於規劃階段）
- 具體程式碼架構（用於實作）
</exclude>

<sources>
- 官方函式庫文件
- npm 下載統計
- GitHub issues/安全公告
- 偏好 2024-2025 來源
</sources>
</research_scope>
```
</technology_research>

<best_practices_research>
用於理解模式和標準：

```xml
<research_objective>
研究認證安全最佳實踐。

Purpose: 支持安全的認證實作
Scope: 當前標準、常見漏洞、緩解措施
Output: auth-security-research.md
</research_objective>

<research_scope>
<include>
- OWASP 認證指南
- Token 儲存最佳實踐
- 常見漏洞（XSS、CSRF）
- 安全 cookie 設定
- 密碼雜湊標準
</include>

<sources>
- OWASP Cheatsheets
- 安全公告
- 信譽良好的安全部落格（2024-2025）
</sources>
</research_scope>
```
</best_practices_research>

<api_service_research>
用於理解外部服務：

```xml
<research_objective>
研究用於支付整合的 Stripe API。

Purpose: 規劃支付實作
Scope: 端點、認證、webhooks、測試
Output: stripe-research.md
</research_objective>

<research_scope>
<include>
- API 結構和版本控制
- 認證方法
- 我們用例的關鍵端點
- Webhook 事件和處理
- 測試和沙箱環境
- 錯誤處理模式
- SDK 可用性
</include>

<exclude>
- 定價詳情
- 帳戶設定流程
</exclude>

<sources>
- Stripe 官方文件
- Stripe API changelog（最新版本）
- Context7 MCP 獲取當前模式
</sources>
</research_scope>
```
</api_service_research>

<comparison_research>
用於評估選項：

```xml
<research_objective>
研究多租戶 SaaS 的資料庫選項。

Purpose: 支持資料庫選擇決策
Scope: PostgreSQL、MongoDB、DynamoDB 針對我們的用例
Output: database-research.md
</research_objective>

<research_scope>
<include>
每個選項：
- 多租戶支援模式
- 擴展特性
- 成本模型
- 營運複雜度
- 團隊專業知識需求
</include>

<evaluation_criteria>
- 資料隔離需求
- 預期查詢模式
- 規模預測
- 團隊熟悉度
</evaluation_criteria>
</research_scope>
```
</comparison_research>

</research_types>

<metadata_guidelines>
載入：[metadata-guidelines.md](metadata-guidelines.md)
</metadata_guidelines>

<tool_usage>

<context7_mcp>
用於函式庫文件：
```
使用 mcp__context7__resolve-library-id 找到函式庫
然後使用 mcp__context7__get-library-docs 獲取當前模式
```
</context7_mcp>

<web_search>
用於最新文章和更新：
```
搜尋："{topic} best practices 2024"
搜尋："{library} security vulnerabilities 2024"
```
</web_search>

<web_fetch>
用於特定文件頁面：
```
獲取官方文件、API 參考、changelog
```
</web_fetch>

當需要特定來源時，在研究提示詞中包含工具使用提示。
</tool_usage>
