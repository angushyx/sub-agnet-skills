# Incident Analysis Platform - PRD

## 產品定位

一個 AI 驅動的「現場問題根因分析平台」，讓維運團隊上傳 Log + DB 狀態後，
系統自動比對對應版本的 source code，縮小 debug 範圍，定位可能的 bug 位置。

---

## 核心使用流程

```
使用者操作                              系統處理
─────────                              ─────────
1. 貼上 Incident 報告              →   解析結構化資料
2. 上傳 Log 檔案（可多選模組）      →   依模組分類儲存
3. 上傳/貼上 DB 狀態               →   解析 DB snapshot
4. 選擇時間區間                    →   篩選 log 時間範圍
5. 選擇問題模組（可多選）           →   定位對應 source code 版本
6. (可選) 輸入比對條件              →   建立 normal vs abnormal 比對
   「正常應該是 X，但 log 顯示 Y」
7. 按下「分析」                    →   AI 分析 Pipeline 啟動
8. 收到分析報告                    ←   產出根因分析報告
```

---

## 功能規格

### F1: Incident 報告解析

**輸入格式（支援以下結構）：**
```
1. 店家代碼：K1
2. 發生時間：2026/02/21 11:30
3. 回報時間：2026/02/21
4. ECR版本：T2503_SP1_H5
5. 玩家資訊：K1000223
6. 機台資訊：430218 (K11905)
7. 機台種類：無
8. 遊戲種類：無
9. 發生問題模組：BD、Bingo Server
10.彩金模式：無
11.問題描述與觸發行為：（自由文字）
12.現場已處理動作：log 收集
13.緊急程度：med
14.資訊收集：問題模組Log / 圖片
```

**解析輸出：**
```json
{
  "incident_id": "INC-20260221-001",
  "store_code": "K1",
  "occurred_at": "2026-02-21T11:30:00",
  "reported_at": "2026-02-21",
  "ecr_version": "T2503_SP1_H5",
  "player": {
    "member_serial": "K1000223",
    "card_id": "58073002",
    "name": "李先生"
  },
  "machine": {
    "id": "430218",
    "alias": "K11905"
  },
  "modules": ["BD", "Bingo Server"],
  "urgency": "med",
  "description": "...",
  "timeline": [
    {
      "time": "2026-02-21T00:57:05.351",
      "event": "cardin",
      "data": { "promo": 13955000 }
    }
  ],
  "question": "是否因每日押分條件導致隔天需重新押碼才能開招"
}
```

### F2: Log 檔案上傳與管理

**支援功能：**
- 拖拉上傳多個 log 檔案
- 自動辨識 log 所屬模組（by 檔名 or 內容格式）
- 支援時間區間篩選 UI（日期時間 range picker）
- 上傳後即時預覽 log 內容（syntax highlight）
- 可多選模組同時上傳分析

**Log 解析能力：**
- 自動解析 timestamp 格式
- 提取關鍵事件（cardin, carduut, promo 變化, error 等）
- 建立事件 timeline

### F3: DB 狀態上傳

**支援格式：**
- SQL query result (CSV/JSON)
- 直接貼上 table 格式文字
- 截圖（AI 辨識 table 內容）

**系統處理：**
- 解析為結構化資料
- 與 log timeline 交叉比對
- 標記異常欄位值

### F4: 模組版本對應 Source Code

**核心機制：**
- 維護一份「版本 → Git Tag/Branch」對照表
- 使用者選擇 ECR 版本（如 T2503_SP1_H5）後，系統自動定位對應 source code
- 每個模組可能有獨立版本號

**版本對照表設定：**
```yaml
versions:
  T2503_SP1_H5:
    BD:
      repo: "git@bitbucket.org:company/bd-module.git"
      tag: "v2503-sp1-h5"
      main_paths:
        - "src/promo/"
        - "src/game/bingo/"
    BingoServer:
      repo: "git@bitbucket.org:company/bingo-server.git"
      tag: "v2503-sp1-h5"
      main_paths:
        - "src/server/"
        - "src/logic/"
```

### F5: 正常 vs 異常比對（Normal vs Abnormal）

**使用者可輸入：**
```
正常情況：carduut 時如果 promo >= 門檻，應觸發開招
異常情況：02/21 01:49 carduut promo=14090000 已超過門檻但沒有觸發開招
```

或是：
```
正常資料：MemberTotalRewardPoolState.TotalRemainingBalls = 19 (抽完一次後)
異常資料：MemberTotalRewardPoolState.TotalRemainingBalls 仍然 = 20
```

**系統處理：**
- 提取「預期行為」和「實際行為」
- 用這個差異去 source code 裡找相關邏輯
- 重點分析「為什麼預期行為沒有發生」

### F6: AI 分析 Pipeline

**三階段分析：**

#### Stage 1: 縮小 Debug 範圍
```
輸入：模組名稱 + log 關鍵事件 + 異常描述
處理：
  1. 從 log 中提取執行路徑（哪些 function 被呼叫）
  2. 在對應版本 source code 中搜尋相關程式碼
  3. 根據 log 的 class/method/line 資訊定位
輸出：
  - 可疑檔案列表（含路徑）
  - 可疑函式/方法列表
  - 相關程式碼片段（含行號）
```

範例輸出：
```markdown
## Debug 範圍縮小

### 高度相關 (High)
1. `BD/src/promo/PromoCalculator.cs:L142-L198`
   - `CalculateDailyPromo()` 方法
   - 負責每日 promo 重算邏輯
   - Log 顯示此方法在 02/21 00:00 被觸發

2. `BD/src/promo/ThresholdChecker.cs:L67-L89`
   - `CheckDrawThreshold()` 方法
   - 負責判斷是否達到開招門檻

### 中度相關 (Medium)
3. `BingoServer/src/logic/DrawTrigger.cs:L34-L56`
   - `OnCardOut()` 事件處理
   - carduut 時的開招觸發邏輯
```

#### Stage 2: 潛在 Bug 列出
```
輸入：Stage 1 的可疑程式碼 + normal vs abnormal 比對
處理：
  1. 逐行分析可疑程式碼
  2. 比對預期行為 vs 程式邏輯
  3. 找出邏輯漏洞、邊界條件、race condition
輸出：
  - 每個可疑位置的 bug 可能性分析
  - 信心指數 (High/Medium/Low)
  - 具體的問題程式碼片段
```

範例輸出：
```markdown
## 潛在 Bug 分析

### Bug #1 [信心: High]
**位置：** `ThresholdChecker.cs:L72`
**問題：** carduut 事件觸發時，開招檢查只在 `OnGameEnd` 而非 `OnCardOut`
```csharp
// L70-L75
public void OnCardOut(PlayerSession session) {
    SavePromoState(session);    // 只儲存 promo
    // 缺少: CheckDrawThreshold(session)  <-- 這裡沒有檢查開招
    CleanupSession(session);
}
```
**根因推測：** carduut 時程式只保存 promo 狀態但沒有觸發開招檢查，
開招檢查只在遊戲結束（OnGameEnd）時執行，不在離機（OnCardOut）時執行

### Bug #2 [信心: Medium]
**位置：** `PromoCalculator.cs:L156`
**問題：** 每日重算時使用 `DateTime.Now` 而非玩家的 timezone
```csharp
// L154-L160
public void RecalculateDailyPromo(string memberId) {
    var today = DateTime.Now.Date;  // 用 server time 而非玩家 timezone
    var dailyBets = GetBetsAfter(memberId, today);
    // ...
}
```
**根因推測：** 如果 server timezone 與店家不同，每日重算時間點會不一致
```

#### Stage 3: 根因分析報告
```markdown
## 根因分析報告

**Incident:** INC-20260221-001
**模組：** BD, Bingo Server
**版本：** T2503_SP1_H5
**分析時間：** 2026-02-21 14:30

---

### 問題摘要
玩家 K1000223 於 02/21 01:49 carduut 時 promo=14,090,000 已達開招門檻，
但系統未觸發開招。隔天 11:40 登入時 promo 降至 12,545,000。

### 根因判定
**主因 [信心 High]：** carduut 事件未包含開招門檻檢查
- 位置：`ThresholdChecker.cs:L72`
- 開招檢查只在 `OnGameEnd` 事件中，`OnCardOut` 事件漏掉此檢查

**次因 [信心 Medium]：** 隔天 promo 下降屬正常行為
- 每日押分條件 10,000 的重算邏輯在 `PromoCalculator.cs:L156`
- 跨日後需重新累計當日押分才能再次達標

### 修改建議
1. **必要修改：** 在 `OnCardOut()` 中加入 `CheckDrawThreshold()` 呼叫
   - 檔案：`ThresholdChecker.cs:L72`
   - 預估影響範圍：BD 模組
   - 風險等級：Low（新增檢查不影響現有邏輯）

2. **建議修改：** 向玩家顯示每日押分進度
   - 減少客訴頻率

### 驗證方式
- 測試 carduut 時 promo >= 門檻的場景
- 確認 OnCardOut 正確觸發開招
- 回歸測試 OnGameEnd 的開招邏輯不受影響

### 相似歷史案例
- INC-20251105-003：同為 carduut 觸發時機問題（已修復於 v2502）
- INC-20260110-007：promo 跨日重算客訴（確認為正常行為）
```

---

## 非功能需求

### 安全性
- Source code 不離開內部環境（本地部署 or 私有雲）
- Log 上傳後加密儲存
- 角色權限控制（誰可以看哪些模組的 code）

### 效能
- Log 解析：< 30 秒（100MB log 檔）
- AI 分析：< 3 分鐘（含 source code 搜尋）
- 報告產出：< 1 分鐘

### 可擴充性
- 新模組上線時只需更新版本對照表
- 支援自訂 log 格式 parser
- 支援自訂 incident 報告格式
