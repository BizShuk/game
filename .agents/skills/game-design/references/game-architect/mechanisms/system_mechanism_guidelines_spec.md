# 規格：系統機制設計指南 (Spec: System Mechanism Design Guidelines)

> 本文件由 `plans/create-comprehensive-game-guidelines-not-cozy-quasar.md` 於實作完成後轉換而來（2026-07-03），記錄 `mechanisms/` 的既定結構、慣例與維護規則。內容索引以 `mechanisms/README.md` 為準，本 spec 不重複機制內容。

## 目的 (Purpose)

提供「可被不同類型遊戲設計遵循」的通用系統機制設計指南（非遊戲實作）。深度定位為 `框架 + 數值模板`：每份機制文件提供設計框架與可調參數表（含建議範圍與公式模板），可直接套用於任何遊戲類型的機制設計。

## 既定結構 (Established Structure)

```tree
mechanisms/
├── README.md                  # 機制索引 + 關聯圖 + backlog（單一索引來源）
├── design_template.md         # 通用機制設計模板（11 節骨架）
├── clan_system.md             # 血盟/公會系統 (含血盟小屋)
├── gambling_racing.md         # 賭博競賽系統 (賭狗競賽/賠率/RTP)
├── pvp_siege.md               # PVP/攻城戰系統
├── item_planning.md           # 道具規劃
├── monster_stats_spawning.md  # 怪物數值設定與生怪規則
├── map_scene_design.md        # 場景地圖設計
├── quest_activity.md          # 任務與活動系統
├── economy_trading.md         # 經濟與交易系統 (含 Sink Registry)
├── weather_season.md          # 天氣/季節系統
├── pet_mount.md               # 寵物/坐騎系統
├── ranked_ladder.md           # 排位賽系統
├── social_friends.md          # 社交/好友系統
├── achievement_system.md      # 成就系統
├── crafting_life_skills.md    # 製造/生活技能系統
└── case_study_lineage.md      # 案例反推：經典天堂逐機制參數對照
```

## 模板骨架 (Template Skeleton)

所有機制檔遵循 `design_template.md` 的 11 節骨架：

1. 機制定位與設計目的 `[必備]`
2. 玩家動機（Bartle 四型映射）`[必備]`
3. 核心循環（Mermaid flowchart + 頻率標註）`[必備]`
4. 系統規則與狀態（狀態機；涉權限時附 ✅/❌ 矩陣）`[必備]`
5. 可調參數表（`參數 | 說明 | 建議範圍 | 公式模板 | 影響層面`，3-6 項起）`[必備]`
6. 經濟影響（Source/Sink 分列 + 淨效果宣告：淨產出/淨消耗/轉移）`[必備]`
7. 反作弊與濫用防範（多帳號/共謀/機器人/漏洞四角度）`[必備]`
8. 跨類型適配（MMORPG/手遊放置/大逃殺/沙盒生存四型起）`[必備]`
9. 設計檢查清單（6-10 項）`[必備]`
10. 常見陷阱 `[選配]`
11. 設計映射（連回 `guideline.md` 章節與深度文件）`[必備]`

例外：`README.md`（索引）與 `case_study_lineage.md`（案例對照，結構為逐機制對照表 + 設計啟示）不套用骨架。

## 核心慣例 (Core Conventions)

- `薄腰式 (thin-waisted) 交叉引用`：深度推導（演算法、案例數學）一律引用 `guideline.md`、`monster_spawning.md`、反推案例，機制檔不重複內容。
- `Sink 登記`：任何機制定義的金幣/資源 sink 必須登記至 `economy_trading.md` 的消耗登記表 (Sink Registry)，該表是全機制經濟影響的唯一總覽。
- `轉移 ≠ 消耗`：玩家間流動的金流（如城主稅）宣告為 `轉移 (Transfer)`，不得計入 sink。
- `公式記法`：參數公式用 `base * growth^level` 風格通用記法，不綁定特定遊戲實際數字。
- `章節編號引用`：`guideline.md` 的 H3 編號前綴必須與所屬 H2 章號一致（§八 = 8.x …），跨文件引用以此為準（歷史錯位已於 2026-07 修正，規則見 `README.md` 新增內容規則）。
- 全域格式：繁中為主 + 英文圓括號、不使用粗體（`backtick` 強調）、Mermaid edge text 雙引號、檔名小寫底線。

## 維護驗證 (Maintenance Verification)

新增或修改 `mechanisms/` 文件後執行：

1. 無粗體：`grep -rn '\*\*' mechanisms/` 應為零。
2. Mermaid 邊線引號：`grep -rnE -- '\.->\|[^"]|-->\|[^"]' mechanisms/*.md` 應為零。
3. 設計映射表：`grep -L '## 十一、設計映射' mechanisms/*.md` 僅允許 `README.md`、`case_study_lineage.md`。
4. 檔名：`ls mechanisms/` 全符合 `^[a-z_]+\.md$`（README.md 除外）。
5. 新 sink 已登記至 `economy_trading.md` Sink Registry。
6. `mechanisms/README.md` 索引表與關聯圖已同步。
7. 結構樹：`README.md`、`AGENTS.md` 與磁碟一致。

## 待補方向 (Backlog)

以 `mechanisms/README.md` 的 Backlog 節為單一來源，此處不重複列舉。
