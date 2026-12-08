# 遊戲專案集 — 技術脈絡 (Technical Context)

## 專案性質 (Project Nature)

本 repo 是分類層：以 git submodule 匯集遊戲實作專案，並以 `game-design` skill 收納遊戲設計文件，自身不放遊戲程式碼。專案清單與用途由 `README.md` 單一擁有；各專案的結構與決策由其自身的 `AGENTS.md` 擁有。

## 專案結構 (Project Structure)

```tree
game/
├── README.md                        # 專案索引
├── AGENTS.md                        # 本技術脈絡文件
├── .gitmodules                      # submodule 登記
├── .claude-plugin/marketplace.json  # plugin marketplace metadata
├── skills/codex-gamestudio-skill/   # 分類層自有的 skill
├── .agents/skills/game-design/      # 遊戲設計知識庫 skill；文件在 references/
└── <project>/                       # 各 submodule，見 README.md
```

## 關鍵決策 (Key Decisions)

以下 `game-architect/` 與 `game-direction/` 路徑皆以 `.agents/skills/game-design/references/` 為基準。

- `決策 1 — 扁平化與小寫英文底線命名`：為利於自動化工具識別與 Git 跨平台管理，所有研究檔案均從中文目錄移出，並改為小寫英文加底線命名。
- `決策 2 — 使用 Markdown 提供互動性與圖表`：採用 GFM 表格與 Mermaid 圖表來呈現複雜的數值期望值與工作流程（例如怪物生成核心流程）。
- `決策 3 — mechanisms/ 採薄腰式交叉引用`：`game-architect/mechanisms/` 機制檔聚焦「可調參數表 + 公式模板」，深度推導（演算法、案例數學）一律交叉引用 `game-architect/guideline.md`、`game-architect/monster_spawning.md` 與同目錄反推案例，不重複內容；所有機制定義的 sink 須登記於 `game-architect/mechanisms/economy_trading.md` 消耗登記表。所有機制檔遵循 `game-architect/mechanisms/design_template.md` 統一骨架。
- `決策 4 — game-architect/guideline.md 章節編號慣例`：H3 小節編號前綴必須與所屬 H2 章號一致（§八 = 8.x、§九 = 9.x …）；跨文件引用一律以此編號為準。
- `決策 5 — game-architect/lineage/ 採前瞻設計骨架`：`game-architect/lineage/` 為單一遊戲的正向設計規格集，不套用 `game-architect/mechanisms/design_template.md` 的 11 節骨架（跨類型適配、Bartle 動機映射對重建單一遊戲屬空洞填充），改用 `game-architect/lineage/design_template.md` 的 5-7 節骨架，重點防呆為「原版行為對照節僅摘要 + 引用（薄腰式），設計節一律原創取值與原創命名」；IP 約束集中於 `game-architect/lineage/ops/legal_ip_risk.md`。sink 經 `game-architect/lineage/design/economy_and_trading.md` 總帳彙總後登記至 `game-architect/mechanisms/economy_trading.md` 消耗登記表。
- `決策 6 — art_pipeline/ 採契約驅動生產圖`：`game-architect/art_pipeline/art_pipeline_spec.md` 是七階段、G1-G6、五個跨階段介面與共用狀態的 canonical owner；所有 gate 只能由人員核准，AI 不得建立 `GateDecision`。核心契約維持引擎中立，`integration/godot_pipeline.md` 是第一個 adapter。Phase 1 僅交付本 repo 的 verified documentation，Phase 2 才在外部引擎 repo 建立工具工作流、資產與實機畫面。依賴方向固定為通用 `game-architect/art_pipeline/` 不依賴 `game-architect/lineage/`，個案可單向引用通用契約。
- `決策 7 — 設計文件收進 game-design skill`：`game-architect/` 與 `game-direction/` 只供 agent 與人閱讀，沒有獨立的執行或發布需求，因此併入同一個 skill，不再是 submodule。`guideline.md` 與 `monster_spawning.md` 必須留在 `game-architect/`，因為該目錄內的 backtick 路徑皆以它為基準。

## 慣例 (Conventions)

### 命名 (Naming)

- `檔案命名`：小寫英文 + 底線 (如 `light_and_dark.md`、`lineage_calculation.md` 風格)。
- `雙語標題`：繁中為主、英文以括號註解。

### 限制與格式 (Constraints & Format)

- `不使用粗體`：在任何 Markdown 文件中，皆不使用雙星號粗體語法，一律改以 `backtick` 進行強調。
- `Mermaid 圖表`：所有 Mermaid 邊線文字 (edge text) 必須用雙引號包覆 (例如: `A -->|"文字"| B`)。
