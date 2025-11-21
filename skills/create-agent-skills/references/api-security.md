<overview>
當建立需要進行 API 呼叫且需要憑證（API 金鑰、token、密鑰）的技能時，請遵循此協議以防止憑證出現在聊天中。
</overview>

<the_problem>
帶有環境變數的原始 curl 指令會暴露憑證：

```bash
# ❌ 不好 - API 金鑰在聊天中可見
curl -H "Authorization: Bearer $API_KEY" https://api.example.com/data
```

當 Claude 執行此指令時，展開 `$API_KEY` 的完整指令會出現在對話中。
</the_problem>

<the_solution>
使用 `~/.claude/scripts/secure-api.sh` - 一個在內部載入憑證的包裝器。

<for_supported_services>
```bash
# ✅ 好 - 無憑證可見
~/.claude/scripts/secure-api.sh <service> <operation> [args]

# 範例：
~/.claude/scripts/secure-api.sh facebook list-campaigns
~/.claude/scripts/secure-api.sh ghl search-contact "email@example.com"
```
</for_supported_services>

<adding_new_services>
當建立需要 API 呼叫的新技能時：

1. **將操作添加到包裝器**（`~/.claude/scripts/secure-api.sh`）：

```bash
case "$SERVICE" in
    yourservice)
        case "$OPERATION" in
            list-items)
                curl -s -G \
                    -H "Authorization: Bearer $YOUR_API_KEY" \
                    "https://api.yourservice.com/items"
                ;;
            get-item)
                ITEM_ID=$1
                curl -s -G \
                    -H "Authorization: Bearer $YOUR_API_KEY" \
                    "https://api.yourservice.com/items/$ITEM_ID"
                ;;
            *)
                echo "Unknown operation: $OPERATION" >&2
                exit 1
                ;;
        esac
        ;;
esac
```

2. **將設定檔支援添加到包裝器**（如果服務需要多個帳戶）：

```bash
# 在 secure-api.sh 中，添加到設定檔重新映射區段：
yourservice)
    SERVICE_UPPER="YOURSERVICE"
    YOURSERVICE_API_KEY=$(eval echo \$${SERVICE_UPPER}_${PROFILE_UPPER}_API_KEY)
    YOURSERVICE_ACCOUNT_ID=$(eval echo \$${SERVICE_UPPER}_${PROFILE_UPPER}_ACCOUNT_ID)
    ;;
```

3. **將憑證佔位符添加到 `~/.claude/.env`**，使用設定檔命名：

```bash
# 檢查條目是否已存在
grep -q "YOURSERVICE_MAIN_API_KEY=" ~/.claude/.env 2>/dev/null || \
  echo -e "\n# Your Service - Main profile\nYOURSERVICE_MAIN_API_KEY=\nYOURSERVICE_MAIN_ACCOUNT_ID=" >> ~/.claude/.env

echo "已將憑證佔位符添加到 ~/.claude/.env - 使用者需要填寫它們"
```

4. **在你的 SKILL.md 中記錄設定檔工作流程**：

```markdown
## 設定檔選擇工作流程

**重要：** 始終使用設定檔選擇以防止使用錯誤的帳戶憑證。

### 當使用者請求 YourService 操作時：

1. **檢查已儲存的設定檔：**
   ```bash
   ~/.claude/scripts/profile-state get yourservice
   ```

2. **如果沒有儲存設定檔，發現可用設定檔：**
   ```bash
   ~/.claude/scripts/list-profiles yourservice
   ```

3. **如果只有一個設定檔：** 自動使用它並宣布：
   ```
   「使用 YourService 設定檔 'main' 來列出項目...」
   ```

4. **如果有多個設定檔：** 詢問使用者選擇哪個：
   ```
   「要使用哪個 YourService 設定檔：main、clienta 還是 clientb？」
   ```

5. **儲存使用者的選擇：**
   ```bash
   ~/.claude/scripts/profile-state set yourservice <selected_profile>
   ```

6. **呼叫 API 前始終宣布使用哪個設定檔：**
   ```
   「使用 YourService 設定檔 'main' 來列出項目...」
   ```

7. **使用設定檔進行 API 呼叫：**
   ```bash
   ~/.claude/scripts/secure-api.sh yourservice:<profile> list-items
   ```

## 安全 API 呼叫

所有 API 呼叫使用設定檔語法：

```bash
~/.claude/scripts/secure-api.sh yourservice:<profile> <operation> [args]

# 範例：
~/.claude/scripts/secure-api.sh yourservice:main list-items
~/.claude/scripts/secure-api.sh yourservice:main get-item <ITEM_ID>
```

**設定檔在會話中持續有效：** 一旦選擇，除非使用者明確更改，否則後續操作使用相同的設定檔。
```
</adding_new_services>
</the_solution>

<pattern_guidelines>
<simple_get_requests>
```bash
curl -s -G \
    -H "Authorization: Bearer $API_KEY" \
    "https://api.example.com/endpoint"
```
</simple_get_requests>

<post_with_json_body>
```bash
ITEM_ID=$1
curl -s -X POST \
    -H "Authorization: Bearer $API_KEY" \
    -H "Content-Type: application/json" \
    -d @- \
    "https://api.example.com/items/$ITEM_ID"
```

使用方式：
```bash
echo '{"name":"value"}' | ~/.claude/scripts/secure-api.sh service create-item
```
</post_with_json_body>

<post_with_form_data>
```bash
curl -s -X POST \
    -F "field1=value1" \
    -F "field2=value2" \
    -F "access_token=$API_TOKEN" \
    "https://api.example.com/endpoint"
```
</post_with_form_data>
</pattern_guidelines>

<credential_storage>
**位置：** `~/.claude/.env`（對所有技能全域可用，可從任何目錄存取）

**格式：**
```bash
# 服務憑證
SERVICE_API_KEY=your-key-here
SERVICE_ACCOUNT_ID=account-id-here

# 另一個服務
OTHER_API_TOKEN=token-here
OTHER_BASE_URL=https://api.other.com
```

**在腳本中載入：**
```bash
set -a
source ~/.claude/.env 2>/dev/null || { echo "Error: ~/.claude/.env not found" >&2; exit 1; }
set +a
```
</credential_storage>

<best_practices>
1. **永遠不要在技能範例中使用帶 `$VARIABLE` 的原始 curl** - 始終使用包裝器
2. **將所有操作添加到包裝器** - 不要讓使用者自己弄清楚 curl 語法
3. **自動建立憑證佔位符** - 建立技能時立即將空欄位添加到 `~/.claude/.env`
4. **將憑證保存在 `~/.claude/.env`** - 一個中心位置，處處可用
5. **記錄每個操作** - 在 SKILL.md 中顯示範例
6. **優雅地處理錯誤** - 檢查缺少的環境變數，顯示有用的錯誤訊息
</best_practices>

<testing>
測試包裝器而不暴露憑證：

```bash
# 此指令出現在聊天中
~/.claude/scripts/secure-api.sh facebook list-campaigns

# 但 API 金鑰永遠不會出現 - 它們在腳本內部載入
```

驗證憑證已載入：
```bash
# 檢查 .env 是否存在
ls -la ~/.claude/.env

# 檢查特定變數（不顯示值）
grep -q "YOUR_API_KEY=" ~/.claude/.env && echo "API key configured" || echo "API key missing"
```
</testing>
