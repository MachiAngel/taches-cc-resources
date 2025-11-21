
<overview>
這些是縮小錯誤範圍的系統性方法。每種技術都是你除錯工具箱中的工具。技巧在於知道何時使用哪個工具。
</overview>


<technique name="binary_search">
**何時使用**：大型程式碼庫、長執行路徑，或許多可能的失敗點。

**運作原理**：重複將問題空間切成兩半，直到你隔離出問題。

**實際操作**：

1. **識別邊界**：哪裡有效？哪裡失敗？
2. **找到中點**：在執行路徑的中間加入日誌/測試
3. **判斷是哪一半**：錯誤發生在中點之前還是之後？
4. **重複**：把那一半再切成兩半，再測試
5. **收斂**：持續對半切，直到找到確切的那一行

<example>
問題：API 請求回傳錯誤的資料

1. 測試：資料離開資料庫時是正確的嗎？是
2. 測試：資料到達前端時是正確的嗎？否
3. 測試：資料離開 API 路由時是正確的嗎？是
4. 測試：資料通過序列化後還正確嗎？否
5. **找到了**：錯誤在序列化層

你只用 4 次測試就排除了 90% 的程式碼。
</example>
</technique>

<technique name="comment_out_bisection">
**變體**：註解掉程式碼來找到破壞的變更。

1. 註解掉函式的後半部分
2. 現在有效嗎？錯誤在被註解的部分
3. 取消註解那部分的一半，重複
4. 收斂到有問題的那幾行

**警告**：只適用於可以安全註解掉的程式碼。不要用於初始化程式碼。
</technique>


<technique name="rubber_duck">
**何時使用**：你卡住了、困惑了，或你的心智模型與現實不符。

**運作原理**：大聲解釋問題（對一隻橡皮鴨、同事或書面）的完整細節。

**為什麼有效**：表達會強迫你：
- 讓假設變得明確
- 注意到你理解上的空白
- 聽到你的解釋聽起來多麼複雜
- 意識到你還沒實際驗證什麼

**實際操作**：

寫下或大聲說出：
1. 「系統應該做 X」
2. 「但它做了 Y」
3. 「我認為這是因為 Z」
4. 「程式碼路徑是：A → B → C → D」
5. 「我已經驗證了...」（列出你實際測試過的）
6. 「我假設...」（列出假設）

通常你會在解釋中途發現錯誤：「等等，我從來沒有實際驗證 B 回傳我認為的東西。」

<example>
「所以當使用者點擊按鈕時，它呼叫 handleClick，它發送一個 action，它... 等等，reducer 實際上有處理這個 action 類型嗎？讓我檢查... 哦。Reducer 在找 'UPDATE_USER' 但我發送的是 'USER_UPDATE'。」
</example>
</technique>


<technique name="minimal_reproduction">
**何時使用**：複雜系統、許多移動部件、不清楚哪個部分失敗。

**運作原理**：剝離一切，直到你有能重現錯誤的最小可能程式碼。

**為什麼有效**：
- 移除干擾
- 隔離實際問題
- 經常在剝離過程中揭示錯誤
- 讓推理變得更容易

**流程**：

1. **把失敗的程式碼複製到新檔案**
2. **移除一個部分**（一個相依性、一個函式、一個功能）
3. **測試**：它還能重現嗎？
   - 是：保持移除，繼續
   - 否：放回來，它是需要的
4. **重複**直到你有最小限度
5. **錯誤現在在精簡的程式碼中很明顯**

<example>
開始時：500 行的 React 元件，有 15 個 props、8 個 hooks、3 個 contexts

結束時：
```jsx
function MinimalRepro() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    setCount(count + 1); // 錯誤：無限迴圈，缺少 dependency array
  });

  return <div>{count}</div>;
}
```

錯誤隱藏在複雜性中。最小重現讓它變得明顯。
</example>
</technique>


<technique name="working_backwards">
**何時使用**：你知道正確的輸出應該是什麼，但不知道為什麼得不到它。

**運作原理**：從期望的最終狀態開始，通過執行路徑反向追蹤。

**流程**：

1. **精確定義期望的輸出**
2. **問**：什麼函式產生這個輸出？
3. **測試那個函式**：給它應該收到的輸入。它產生正確的輸出嗎？
   - 是：錯誤在更早的地方（給這個函式的輸入錯了）
   - 否：錯誤在這裡
4. **沿著呼叫堆疊反向重複**
5. **找到分歧點**：期望 vs 實際首先在哪裡不同？

<example>
問題：使用者存在時 UI 顯示「使用者未找到」

反向追蹤：
1. UI 顯示：`user.error` → 這是要顯示的正確值嗎？是
2. 元件收到：`user.error = "User not found"` → 這正確嗎？否，應該是 null
3. API 回傳：`{ error: "User not found" }` → 為什麼？
4. 資料庫查詢：`SELECT * FROM users WHERE id = 'undefined'` → 啊！
5. **找到了**：使用者 ID 是 'undefined'（字串）而非數字

反向追蹤揭示了錯誤在於 ID 如何被傳遞給查詢。
</example>
</technique>


<technique name="differential_debugging">
**何時使用**：某些東西曾經有效但現在不行。一個功能在一個環境有效但在另一個不行。

**運作原理**：比較有效 vs 壞掉的狀態來找出有什麼不同。

**要問的問題**：

**基於時間**（它有效過，現在不行）：
- 自從它有效以來，程式碼有什麼變化？
- 環境有什麼變化？（Node 版本、OS、相依性）
- 資料有什麼變化？（資料庫 schema、API 回應）
- 設定有什麼變化？

**基於環境**（在開發有效，在生產失敗）：
- 環境之間有什麼不同？
- 設定值
- 環境變數
- 網路條件
- 資料量
- 第三方服務行為

**流程**：

1. **列出有效和壞掉之間的差異**
2. **單獨測試每個差異**
3. **找到導致失敗的差異**
4. **那個差異揭示根本原因**

<example>
本地有效，在 CI 失敗：

差異：
- Node 版本：相同 ✓
- 環境變數：相同 ✓
- 時區：不同！✗

測試：設定本地時區為 UTC（像 CI 一樣）
結果：現在本地也失敗了

**找到了**：日期比較邏輯假設本地時區
</example>
</technique>


<technique name="observability_first">
**何時使用**：總是。在做任何修復之前。

**為什麼重要**：你看不到的就修不了。在改變行為之前先加入可見性。

**方法**：

**1. 策略性日誌**
```javascript
// 不是這樣（沒用）：
console.log('in function');

// 這樣（有用）：
console.log('[handleSubmit] Input:', { email, password: '***' });
console.log('[handleSubmit] Validation result:', validationResult);
console.log('[handleSubmit] API response:', response);
```

**2. 斷言檢查**
```javascript
function processUser(user) {
  console.assert(user !== null, 'User is null!');
  console.assert(user.id !== undefined, 'User ID is undefined!');
  // ... 函式其餘部分
}
```

**3. 時間測量**
```javascript
console.time('Database query');
const result = await db.query(sql);
console.timeEnd('Database query');
```

**4. 關鍵點的堆疊追蹤**
```javascript
console.log('[updateUser] Called from:', new Error().stack);
```

**工作流程**：
1. **在可疑點加入日誌/檢測**
2. **執行程式碼**
3. **觀察輸出**
4. **根據你看到的形成假設**
5. **只有那時候**才做變更

不要在黑暗中編碼。先照亮執行路徑。
</technique>


<technique name="comment_out_everything">
**何時使用**：許多可能的交互作用，不清楚哪個程式碼導致問題。

**運作原理**：

1. **註解掉函式/檔案中的所有東西**
2. **驗證錯誤消失了**
3. **一次取消註解一個部分**
4. **每次取消註解後，測試**
5. **當錯誤回來時**，你找到了罪魁禍首

**變體**：對於設定檔，重設為預設值，然後一次加回一個設定。

<example>
問題：某個中介軟體破壞了請求，但你有 8 個中介軟體函式。

```javascript
app.use(helmet()); // 取消註解，測試 → 有效
app.use(cors()); // 取消註解，測試 → 有效
app.use(compression()); // 取消註解，測試 → 有效
app.use(bodyParser.json({ limit: '50mb' })); // 取消註解，測試 → 壞了

// 找到了：Body 大小限制太高導致記憶體問題
```
</example>
</technique>


<technique name="git_bisect">
**何時使用**：功能過去有效，在某個未知的 commit 壞了。

**運作原理**：二分搜尋 git 歷史來找到破壞的 commit。

**流程**：

```bash
git bisect start

git bisect bad

git bisect good abc123

git bisect bad

git bisect good

```

**為什麼強大**：把「它在過去 100 個 commits 中的某處壞了」變成「它在 commit abc123 壞了」，只需約 7 次測試（log₂ 100 ≈ 7）。

<example>
有效和壞掉之間有 100 個 commits
手動測試：要檢查 100 個 commits
Git bisect：要檢查 7 個 commits

節省的時間：巨大
</example>
</technique>


<decision_tree>
**大型程式碼庫，許多檔案**：
→ 二分搜尋 / 分而治之

**對發生的事情感到困惑**：
→ 橡皮鴨除錯法
→ 先增加可觀測性（加入日誌）

**有許多交互作用的複雜系統**：
→ 最小重現

**知道期望的輸出**：
→ 反向推導

**曾經有效，現在不行**：
→ 差異除錯
→ Git bisect

**許多可能的原因**：
→ 註解掉所有東西
→ 二分搜尋

**總是**：
→ 在做變更之前先增加可觀測性
</decision_tree>

<combining_techniques>
通常你會同時使用多種技術：

1. **差異除錯**來識別什麼改變了
2. **二分搜尋**來縮小程式碼中的位置
3. **先增加可觀測性**在那個點加入日誌
4. **橡皮鴨法**來表達你看到的
5. **最小重現**來隔離那個行為
6. **反向推導**來找到根本原因

技術可以組合。按需要使用多種。
</combining_techniques>
