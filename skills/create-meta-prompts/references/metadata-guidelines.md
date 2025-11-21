<overview>
研究和計畫輸出的標準元資料結構。在所有研究、計畫和精煉提示詞中包含此結構。
</overview>

<metadata_structure>
```xml
<metadata>
  <confidence level="{high|medium|low}">
    {為何是此信心程度}
  </confidence>
  <dependencies>
    {繼續進行需要什麼}
  </dependencies>
  <open_questions>
    {什麼仍不確定}
  </open_questions>
  <assumptions>
    {假設了什麼}
  </assumptions>
</metadata>
```
</metadata_structure>

<confidence_levels>
- **high**：官方文件、已驗證的模式、明確共識、少數未知
- **medium**：混合來源、部分過時資訊、小缺口、合理方法
- **low**：文件稀少、資訊衝突、重大未知、最佳猜測
</confidence_levels>

<dependencies_format>
必須滿足的外部需求：
```xml
<dependencies>
  - 第三方服務的 API 金鑰
  - 資料庫 migration 已完成
  - 團隊已接受新模式培訓
</dependencies>
```
</dependencies_format>

<open_questions_format>
無法確定或需要驗證的內容：
```xml
<open_questions>
  - 正式環境負載下的實際速率限制
  - 超過 10 萬筆記錄時的效能
  - 邊界情況的具體錯誤碼
</open_questions>
```
</open_questions_format>

<assumptions_format>
假設的上下文，可能需要驗證：
```xml
<assumptions>
  - 使用 REST API（非 GraphQL）
  - 單一區域部署
  - Node.js/TypeScript 技術棧
</assumptions>
```
</assumptions_format>
