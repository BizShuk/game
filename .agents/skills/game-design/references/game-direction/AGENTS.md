# 遊戲發展方向研究 — 技術脈絡 (Technical Context)

## 專案定位 (Project Scope)

`game-direction` 是`純文件研究目錄`，不是遊戲 runtime，也不是設計規格庫。本目錄只保存分類總覽與現實概念到遊戲機制的映射表；不放數值、參數表、公式、程式碼與資產。

深化設計的去處固定為 `game-architect`：系統機制與調參在其 `mechanisms/`，全景章節錨點在其 `guideline.md`。本目錄只提供進入那些檔案的座標，不重複其內容。

## 專案結構 (Project Structure)

```tree
.
├── README.md                       # 業務定義：三個領域與其流程
├── AGENTS.md                       # 本技術脈絡文件
├── README.todo                     # 待辦
├── game_genres.md                  # 類型選型：十大類型 + 分類維度
├── activity_types.md               # 活動映射：十大活動類 + 團體遊戲五型 + 設計映射
├── occupations_roles.md            # 角色取材：八大職業域 + 三類社會角色 + 設計映射
└── docs/
    ├── terminology.md              # 術語單一定義來源
    └── memory/                     # 歷史決策與 retrospective
```

## 關鍵決策 (Key Decisions)

- 三份總覽皆採`表格為主`的寫法：中文名詞 + backtick 包住的英文正名 + 一句說明。英文正名是跨文件對齊的鍵，翻譯不得取代它。
- 每份檔案開頭放一張 mermaid `flowchart TD` 作為分類骨架，edge label 一律雙引號。
- 不使用粗體語法；需要強調的術語一律用 backtick 標示。這與 `game-architect` 的文件慣例一致。
- 末節固定是入口節：`activity_types.md` 與 `occupations_roles.md` 是`設計映射 (Design Mapping)`，`game_genres.md` 是`分類維度 (Classification Dimensions)`。取材者從末節進入，不從頭讀。
- 每個`設計映射`表都附一段以 🍳 起頭的`日常比喻`，用生活情境解釋該領域的抽象概念。這是本目錄面向非設計背景讀者的刻意設計。
- 對 `game-architect` 的引用只寫章節編號與中文機制名（如 `日夜循環` (7.5)），不複製其內容；`game-architect` 只引用本目錄的分類作為取材來源。

## 模組對應 (Module Mapping)

| 業務領域 (Domain) | 檔案 (File) | 進入點 (Entry Point) |
| ----------------- | ----------- | -------------------- |
| 類型選型 | `game_genres.md` | §補充：分類維度 (Classification Dimensions) |
| 活動映射 | `activity_types.md` | §設計映射 (Design Mapping) |
| 角色取材 | `occupations_roles.md` | §設計映射 (Design Mapping) |
| 對外取用 | `game-design` skill 的 `SKILL.md` | §選擇入口 (Pick an Entry) |

## 慣例 (Conventions)

- Naming: 檔名小寫英文加底線（`game_genres.md`）；章節標題採「中文 (English)」形式並以中文數字編號
- Emphasis: 禁用粗體，術語一律 backtick
- Diagram: mermaid `flowchart TD`，edge label 必須雙引號
- Cross-reference: 對 `game-architect` 只引用章節編號與機制名，不複製內容
- Testing: 無自動化測試；唯一檢查是 markdownlint
