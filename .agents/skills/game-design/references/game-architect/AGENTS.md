# 遊戲架構知識庫 — 技術脈絡 (Technical Context)

## 專案定位 (Project Scope)

`game-architect` 是遊戲設計與架構知識庫，不是遊戲 runtime；入口是 `game-design` skill 的 `SKILL.md`。

本目錄只保存可審閱的 Markdown 規格、設計推導、案例研究、架構契約與決策記錄；不做任何程式實作。不得在本目錄建立或維護遊戲程式碼、伺服器、客戶端、資料庫 schema、圖片、模型、AI workflow、Godot project、遊戲 runtime plugin 或可執行資產。

若要進行 runtime、引擎或資產實作，應放在使用者指定的外部 repository；本目錄只保留與實作邊界、輸入輸出契約及驗收證據相關的文件。

## 實際結構 (Project Structure)

```text
.
├── README.md                         # 知識庫入口、子域導覽與依賴方向
├── AGENTS.md                         # 本技術脈絡文件
├── guideline.md                      # 通用遊戲開發全景大綱
├── monster_spawning.md               # 生怪演算法與覆蓋率深潛
├── lineage_calculation.md            # 天堂數值與平衡反推研究
├── light_and_dark.md                 # 光明與黑暗反推案例
├── mechanisms/                       # 跨遊戲可重用的機制框架與參數模板
│   ├── README.md
│   ├── design_template.md
│   └── *.md
├── lineage/                          # 單一 Lineage clone 的正向設計規格
│   ├── README.md
│   ├── design/*.md                   # 玩法與數值設計
│   ├── tech/*.md                     # server/client/data 架構邊界
│   └── ops/*.md                      # roadmap、營運與 IP 約束
├── art_pipeline/                     # 通用、引擎中立的美術生產契約
│   ├── README.md
│   ├── art_pipeline_spec.md          # 七階段與五介面 SSOT
│   ├── concept/
│   ├── production/
│   ├── integration/
│   ├── examples/
│   └── evolution/
├── game_story.md                     # 故事線產出契約與依賴稽核
├── README.todo                       # 文件與外部實作 repo 的待辦
└── docs/
    ├── terminology.md                # 術語單一定義來源
    └── memory/                       # 歷史決策、驗證 evidence 與反例
```

## 文件分層與依賴方向 (Documentation Layers & Dependencies)

```mermaid
flowchart LR
    G["guideline.md 通用全景"] -->|"章節錨點"| M["mechanisms/ 通用機制"]
    S["monster_spawning.md 專題深潛"] -->|"演算法與數學"| M
    C["反推案例文件"] -.->|"案例取值"| M
    M -->|"參數框架"| L["lineage/ 正向個案"]
    A["art_pipeline/ 通用契約"] -->|"單向引用"| L
    A -->|"生產語彙"| C
```

- `guideline.md` 定義遊戲系統的全景分類與章節錨點。
- `monster_spawning.md` 保存生怪演算法、物件池、AI 導演與覆蓋率數學的深度推導。
- `mechanisms/` 採 `thin-waist` 原則，只提供可重用機制、參數表與公式模板；深度內容以引用為主，不重複整段推導。
- `lineage/` 是單一遊戲的正向規格，可引用通用機制與 `art_pipeline/`，不得把個案規則回寫成通用規則。
- `art_pipeline/` 不依賴 `lineage/` 的專有名稱、數值或玩法規則；其核心契約保持引擎中立。
- `docs/memory/` 是決策與驗證記錄，不是新的規格 owner。

## Canonical Owners (唯一事實來源)

| 知識範圍 | Canonical owner |
| --- | --- |
| 子域導覽與依賴方向 | `README.md` |
| 遊戲系統全景分類 | `guideline.md` |
| 通用機制骨架與參數模板 | `mechanisms/README.md`、`mechanisms/design_template.md` |
| Lineage 正向設計入口與閱讀順序 | `lineage/README.md` |
| 美術 pipeline 七階段、五介面、狀態、gate、失效與回滾 | `art_pipeline/art_pipeline_spec.md` |
| 美術程序與引擎 adapter 邊界 | `art_pipeline/production/`、`art_pipeline/integration/` |
| 歷史決策與驗證 evidence | `docs/memory/` |

不得在其他 Markdown 檔案建立平行的 lifecycle、interface、state machine 或 contract owner；發生衝突時，以對應 canonical owner 為準。

## 設計中的 Runtime 邊界 (Documented Runtime Boundary)

以下是文件描述的目標架構，不代表本目錄已有任何實作：

- `Client` 是 2D 等角 `thin client`，負責渲染、HUD 與有限的移動表現預測；不持有權威狀態。
- `Gateway` 以 TLS/TCP 接收客戶端意圖並路由至 `Login server` 或按地圖分片的 `World server`。
- `World server` 是伺服器權威，負責戰鬥、掉落、強化、交易、生怪、同步與反作弊。
- `Database` 是裝備實例、經濟結果、城堡持有權與審計資料的 `single source of truth`。
- `Message bus` 只作跨地圖事件與分片交接的設計邊界；具體產品與語言尚未選定。
- `art_pipeline/` 產生版本固定的 bundle 與 evidence 契約；實際 ComfyUI、Blender、Godot 與 runtime 專案必須在外部 repo 執行。

## 美術 Pipeline 狀態 (Art Pipeline Status)

- 目前成熟度：`Phase 1 — verified documentation`。
- `Phase 2 — engine implementation` 尚未實作。
- 核心媒介順序為 2D 優先、預渲染 2.5D；核心契約不綁定模型供應商或遊戲引擎，Godot 只是第一個 adapter。
- 參考 vertical slice 的 `asset_id` 為 `hero_vanguard_001`；範例取值不得當成所有遊戲的預設值。
- G1–G6 只能由真人建立 `GateDecision`；AI 只能整理候選與 evidence。

## 開發與驗證指南 (Development & Verification Guide)

### 實作限制 (Implementation Restriction)

本目錄不做任何實作。任何新增檔案都必須是設計、契約、案例、驗收方法或決策記錄，且不得偷偷引入可執行程式或正式資產。

### 安裝、建置與部署 (Install, Build & Deploy)

- 純文件，沒有編譯入口、服務啟動入口或部署設定。
- 不執行 `npm install`、`go build`、Godot import 或其他 runtime 建置流程。
- 不在此目錄管理常駐程序、資料庫、資產儲存或 production deployment。

### 文件檢查 (Documentation Checks)

- 修改文件時維持以 `game-architect/` 為基準的相對路徑、檔名小寫英文加底線，以及既有章節引用慣例。
- Mermaid edge label 必須使用雙引號；不要使用粗體語法，使用 `backtick` 標示術語。
- 任何規格變更都要同步檢查 canonical owner、交叉引用、依賴方向與 README 導覽。
- 若未來新增正式驗證腳本，應只驗證 Markdown 結構、連結與格式；不得把文件通過誤稱為 runtime 或視覺完成。

## 待辦 (Todo)

文件待辦見 `README.todo`；該檔只記錄文件或外部實作 repo 的待辦，不得把 runtime implementation 放進本目錄。
