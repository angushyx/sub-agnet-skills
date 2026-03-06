# 系統架構

## 整體架構圖

```
                        ┌─────────────────────────────────┐
                        │         Web Frontend             │
                        │    (Next.js / React + TailwindCSS)│
                        └──────────────┬──────────────────┘
                                       │
                                       ▼
                        ┌─────────────────────────────────┐
                        │          API Gateway             │
                        │       (Next.js API Routes)       │
                        └──────────────┬──────────────────┘
                                       │
                 ┌─────────────────────┼─────────────────────┐
                 ▼                     ▼                     ▼
    ┌────────────────────┐ ┌──────────────────┐ ┌────────────────────┐
    │  Incident Service  │ │ Analysis Service │ │ Knowledge Service  │
    │                    │ │                  │ │                    │
    │ - 解析 incident    │ │ - Log 解析       │ │ - 向量 DB 查詢     │
    │ - 管理 incident    │ │ - Source code    │ │ - 結案寫入         │
    │ - 狀態追蹤         │ │   比對分析       │ │ - 相似案例搜尋     │
    │                    │ │ - AI 根因分析    │ │ - 業務規則管理     │
    └────────┬───────────┘ └────────┬─────────┘ └────────┬───────────┘
             │                      │                     │
             ▼                      ▼                     ▼
    ┌──────────────┐    ┌──────────────────┐    ┌──────────────────┐
    │  PostgreSQL   │    │  Claude API      │    │  向量 DB          │
    │              │    │  (Opus/Sonnet)   │    │  (Qdrant/Chroma) │
    │ - incidents  │    │                  │    │                  │
    │ - modules    │    │  分析用 LLM      │    │ - 結案 embedding  │
    │ - versions   │    │                  │    │ - 規則 embedding  │
    │ - logs_meta  │    │                  │    │ - code embedding  │
    └──────────────┘    └──────────────────┘    └──────────────────┘
                                │
                                ▼
                    ┌──────────────────────┐
                    │   Git Repos (只讀)    │
                    │                      │
                    │  根據版本 checkout    │
                    │  對應 tag 的 code     │
                    └──────────────────────┘
```

---

## 核心流程：分析 Pipeline

```
使用者輸入
    │
    ▼
┌─────────────────────────────────────────────────────────────┐
│  Phase 0: 相似案例搜尋 (Knowledge Service)                   │
│                                                              │
│  1. 將 incident 描述 → embedding                             │
│  2. 查詢向量 DB，找 top-5 相似已結案 incident                 │
│  3. 如果相似度 > 0.85，直接顯示：                             │
│     「發現 3 筆類似歷史案例，是否參考？」                      │
│     ┌──────────────────────────────────────────┐            │
│     │ 📋 INC-20251105-003 (相似度 92%)          │            │
│     │    同為 carduut 觸發時機問題                │            │
│     │    根因: OnCardOut 缺少 threshold check    │            │
│     │    修復: v2502 已修復                       │            │
│     │    [查看完整報告]                           │            │
│     ├──────────────────────────────────────────┤            │
│     │ 📋 INC-20260110-007 (相似度 87%)          │            │
│     │    promo 跨日重算客訴                      │            │
│     │    結論: 正常行為，非 bug                   │            │
│     │    [查看完整報告]                           │            │
│     └──────────────────────────────────────────┘            │
│  4. 使用者可選「參考歷史案例繼續分析」或「略過直接分析」       │
└─────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────┐
│  Phase 1: 資料準備                                           │
│                                                              │
│  1. 解析 incident 報告 → 結構化 JSON                         │
│  2. 解析上傳的 log 檔案 → 提取事件 timeline                   │
│  3. 解析 DB 狀態 → 結構化資料                                │
│  4. 根據版本對照表 → git checkout 對應 tag                    │
│  5. 依時間區間篩選 log 事件                                   │
└─────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────┐
│  Phase 2: 縮小 Debug 範圍                                    │
│                                                              │
│  Input: 模組名稱 + log 事件 + 異常描述                       │
│                                                              │
│  1. 從 log 提取關鍵字（class name, method, error msg）       │
│  2. 在對應版本 source code 中搜尋：                          │
│     - grep 關鍵字 → 找到相關檔案                             │
│     - 分析 call chain → 找到執行路徑                         │
│  3. 如果有 normal vs abnormal 比對條件：                     │
│     - 用「預期行為」的關鍵字去找應該存在的邏輯                │
│     - 用「實際行為」去驗證那段邏輯是否被正確觸發              │
│  4. 如果有歷史案例參考：                                     │
│     - 優先檢查歷史案例中提到的相同檔案/方法                   │
│     - 確認是否為相同問題的復發                                │
│                                                              │
│  Output: 可疑檔案 + 方法 + 行號列表                          │
└─────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────┐
│  Phase 3: 潛在 Bug 分析                                      │
│                                                              │
│  Input: Phase 2 的可疑程式碼位置                              │
│                                                              │
│  1. 讀取每個可疑位置的完整 function/method                    │
│  2. 結合 log timeline + DB 狀態，分析：                      │
│     - 邏輯是否覆蓋了出問題的場景？                           │
│     - 有無遺漏的條件判斷？                                   │
│     - 有無 race condition？                                  │
│     - 有無邊界值問題？                                       │
│  3. 對每個潛在 bug 給出信心指數                               │
│                                                              │
│  Output: Bug 列表 + 信心指數 + code snippet                  │
└─────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────┐
│  Phase 4: 根因分析報告產出                                    │
│                                                              │
│  綜合 Phase 0-3 所有資訊，產出完整報告：                      │
│  - 問題摘要                                                  │
│  - 根因判定 + 信心指數                                       │
│  - 具體 code 位置                                            │
│  - 修改建議                                                  │
│  - 驗證方式                                                  │
│  - 相似歷史案例參考                                          │
└─────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────┐
│  Phase 5: 結案 → 寫入知識庫（見下方詳細設計）                  │
└─────────────────────────────────────────────────────────────┘
```

---

## 知識庫 & 向量 DB 結案學習機制

### 結案流程

```
分析完成
    │
    ▼
┌─────────────────────────────────────────────────────────────┐
│  結案畫面                                                    │
│                                                              │
│  ┌─ 結案資訊 ─────────────────────────────────────────┐     │
│  │                                                     │     │
│  │  結案類型: (必選)                                    │     │
│  │  ○ Bug confirmed - 確認是 bug，需修復               │     │
│  │  ○ Not a bug - 正常行為，非 bug                     │     │
│  │  ○ Known issue - 已知問題，等待排程修復              │     │
│  │  ○ Cannot reproduce - 無法重現                      │     │
│  │  ○ Duplicate - 與其他 incident 重複                  │     │
│  │                                                     │     │
│  │  根因描述: (必填，會存入向量 DB)                     │     │
│  │  ┌─────────────────────────────────────────┐       │     │
│  │  │ carduut 事件處理中缺少開招門檻檢查，      │       │     │
│  │  │ OnCardOut() 只做 SavePromoState 和       │       │     │
│  │  │ CleanupSession，沒有呼叫                  │       │     │
│  │  │ CheckDrawThreshold()                     │       │     │
│  │  └─────────────────────────────────────────┘       │     │
│  │                                                     │     │
│  │  修復方式: (選填)                                    │     │
│  │  ┌─────────────────────────────────────────┐       │     │
│  │  │ 在 OnCardOut() L72 加入                   │       │     │
│  │  │ CheckDrawThreshold(session) 呼叫          │       │     │
│  │  └─────────────────────────────────────────┘       │     │
│  │                                                     │     │
│  │  影響模組: [BD] [Bingo Server]                      │     │
│  │  影響版本: T2503_SP1_H5                             │     │
│  │  修復版本: T2503_SP2 (選填)                         │     │
│  │                                                     │     │
│  │  關鍵字 tags: (自動建議 + 可手動新增)               │     │
│  │  [carduut] [開招] [threshold] [OnCardOut] [promo]  │     │
│  │                                                     │     │
│  │  AI 分析報告是否正確？                               │     │
│  │  ○ 完全正確                                         │     │
│  │  ○ 部分正確 (請說明哪裡不對)                        │     │
│  │  ○ 完全錯誤 (請說明實際根因)                        │     │
│  │                                                     │     │
│  │                          [結案並寫入知識庫 ✓]        │     │
│  └─────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

### 寫入向量 DB 的資料結構

結案後，系統會產生一份「知識文件」寫入向量 DB：

```json
{
  "id": "INC-20260221-001",
  "type": "closed_incident",

  "embedding_text": "carduut 離機事件處理中缺少開招門檻檢查。玩家在 carduut 時 promo 已達到開招門檻但系統未觸發開招。原因是 OnCardOut 方法只執行 SavePromoState 和 CleanupSession，沒有呼叫 CheckDrawThreshold。影響模組 BD Bingo Server。店家 K1 機台 430218 ECR版本 T2503_SP1_H5。每日押分條件導致隔天 promo 重算下降屬正常行為。",

  "metadata": {
    "incident_id": "INC-20260221-001",
    "resolution_type": "bug_confirmed",
    "store_code": "K1",
    "modules": ["BD", "Bingo Server"],
    "ecr_version": "T2503_SP1_H5",
    "urgency": "med",
    "occurred_at": "2026-02-21",
    "closed_at": "2026-02-22",

    "root_cause_summary": "OnCardOut() 缺少 CheckDrawThreshold() 呼叫",
    "fix_description": "在 OnCardOut() 中加入 CheckDrawThreshold(session)",
    "fix_version": "T2503_SP2",

    "affected_files": [
      "BD/src/promo/ThresholdChecker.cs:L72",
      "BD/src/promo/PromoCalculator.cs:L156"
    ],

    "tags": ["carduut", "開招", "threshold", "OnCardOut", "promo", "門檻檢查"],

    "ai_accuracy": "correct",

    "original_report": {
      "player": "K1000223",
      "machine": "430218",
      "description": "客人反應 00:57登入遊戲看開招差450..."
    }
  }
}
```

### 相似案例搜尋邏輯

```
新 Incident 進來
      │
      ▼
  產生 embedding_text:
  「玩家 cardin 後 promo 值達到開招門檻但未觸發開招，
    使用模組 BD Bingo Server，版本 T2504_SP1」
      │
      ▼
  向量 DB 搜尋 (cosine similarity)
      │
      ├── similarity > 0.90 → 「高度相似」紅色標記
      │   顯示: 過去解決方案 + 修復版本 + 是否已修復
      │
      ├── similarity > 0.75 → 「可能相關」黃色標記
      │   顯示: 可參考但需確認
      │
      └── similarity < 0.75 → 不顯示
```

**搜尋增強：除了 embedding 相似度，也用 metadata filter**
```
filters:
  - modules: 至少一個相同模組
  - resolution_type: 優先顯示 bug_confirmed
  - ecr_version: 同版本優先排序
```

### 知識庫持續成長

```
             結案寫入                    查詢
Incident ──────────▶ 向量 DB ◀──────────── 新 Incident
                       │
                       │ 累積越多資料
                       ▼
              ┌──────────────────┐
              │ 系統越來越聰明：   │
              │                  │
              │ 第 1 次: 全新分析  │
              │ 第 5 次: 秒找根因  │
              │ 第 10次: 自動標記  │
              │   「此為已知問題   │
              │    v2503 已修復」  │
              └──────────────────┘
```

---

## 技術選型建議

| 元件 | 選擇 | 原因 |
|------|------|------|
| **Frontend** | Next.js 15 + React + Tailwind + shadcn/ui | 全端框架，API route 方便 |
| **Backend API** | Next.js API Routes or Fastify | 輕量快速 |
| **主資料庫** | PostgreSQL | 結構化資料，incident/module/version |
| **向量資料庫** | Qdrant (self-hosted) 或 Chroma | Qdrant 效能好且支援 metadata filter |
| **AI / LLM** | Claude API (Opus for 分析, Sonnet for 解析) | 你已在用 Claude，一致性高 |
| **Embedding** | Voyage AI 或 OpenAI text-embedding-3-large | Voyage 對 code 理解更好 |
| **檔案儲存** | 本地 filesystem or MinIO | Log 檔、source code cache |
| **Git 操作** | simple-git (Node.js) | checkout tag, 讀 source code |
| **Code 搜尋** | ripgrep (rg) via child_process | 快速搜尋 source code |
| **部署** | Docker Compose (本地) | 安全性考量，source code 不外傳 |

---

## Source Code 版本管理機制

```
平台啟動時 / 新版本上線時
    │
    ▼
┌─────────────────────────────────────────┐
│  Version Registry (PostgreSQL)           │
│                                          │
│  version: T2503_SP1_H5                   │
│  modules:                                │
│    BD:                                   │
│      repo_url: git@bb.org:co/bd.git      │
│      tag: v2503-sp1-h5                   │
│      cached: true                        │
│      cache_path: /data/repos/bd/v2503... │
│    BingoServer:                          │
│      repo_url: git@bb.org:co/bs.git      │
│      tag: v2503-sp1-h5                   │
│      cached: true                        │
│      cache_path: /data/repos/bs/v2503... │
└─────────────────────────────────────────┘
         │
         ▼
    使用者選版本 + 模組後
         │
         ▼
    系統檢查 cache:
    ├── 有 cache → 直接使用
    └── 沒 cache → git clone + checkout tag → 存入 cache
```

**cache 結構：**
```
/data/repos/
├── BD/
│   ├── v2503-sp1-h5/     ← git checkout 後的完整 source code
│   │   ├── src/
│   │   ├── tests/
│   │   └── ...
│   └── v2503-sp2/
├── BingoServer/
│   ├── v2503-sp1-h5/
│   └── v2503-sp2/
└── ECR/
    └── v2503-sp1-h5/
```
