---
name: game-design
description: >
    Use when choosing a game genre or direction, turning real-world activities into gameplay, sourcing NPC
    occupations and social roles, designing or tuning a mechanic (economy sink, spawning, PVP, siege, clan, quest,
    crafting), looking up Lineage or Light and Dark research, writing a Lineage-style MMORPG spec, planning or
    auditing a storyline (chapters, side quests, endings, soft-locks), or following the game art pipeline contract.
    Not for running or coding the game projects. Triggers on: "game-direction", "game-architect", "遊戲選型",
    "做哪種遊戲", "玩法取材", "NPC 設定", "機制設計", "數值調參", "經濟系統", "生怪", "遊戲劇情", "結局設計",
    "美術生產線".
---

# 遊戲設計知識庫 (Game Design Knowledge Base)

`game-direction` 決定做什麼, `game-architect` 決定怎麼設計。兩者都是純文件, 收在本 skill 的 `references/`, 以下路徑以該目錄為基準。

`game-architect` 文件內的路徑以 `game-architect/` 為基準, 例如 `mechanisms/economy_trading.md`; 帶 `game-direction/` 或 `game-architect/` 開頭的路徑以 `references/` 為基準。

## 選擇入口 (Pick an Entry)

只讀符合問題的那一列, 再依該檔索引往下找。

| 問題 | 先讀 |
| --- | --- |
| 要做哪種遊戲 | `game-direction/game_genres.md`, 從末節`分類維度`開始 |
| 現實活動怎麼變成玩法 | `game-direction/activity_types.md`, 從末節`設計映射`開始 |
| NPC 職業與社會角色 | `game-direction/occupations_roles.md`, 從末節`設計映射`開始 |
| 一款遊戲有哪些系統 | `game-architect/guideline.md`, 二十一章大綱 |
| 某個機制的規則, 參數與公式 | `game-architect/mechanisms/README.md` |
| 生怪演算法與覆蓋率 | `game-architect/monster_spawning.md` |
| 既有遊戲的反推數值 | `game-architect/lineage_calculation.md`, `game-architect/light_and_dark.md` |
| 天堂 Clone 的正向規格 | `game-architect/lineage/README.md` |
| 劇情, 章節, 支線與結局 | `game-architect/game_story.md`, 產出必須符合其八節契約 |
| 美術生產與引擎接入 | `game-architect/art_pipeline/README.md` |
| 名詞定義 | `game-direction/docs/terminology.md`, `game-architect/docs/terminology.md` |

## 從方向到設計 (Direction to Design)

新遊戲構想依序走完兩個目錄:

1. 在 `game_genres.md` 定平台, 人數, 視角, 再選類型。
2. 用兩張`設計映射`表把活動與角色換成機制名稱和章節編號。
3. 用編號查 `game-architect/guideline.md`, 例如 `8.3` 是第八章的交易系統。
4. 到 `game-architect/mechanisms/` 找對應機制檔, 取得參數表與公式。沒有對應檔時, 說明缺口, 並以 `design_template.md` 為骨架設計。

回答時附上引用的檔案與章節, 並區分文件內容與自己的推論。

## 不變量 (Invariants)

- `薄腰式`: 機制檔只放參數表與公式, 深度推導引用 `guideline.md` 與 `monster_spawning.md`。
- `Sink 登記`: 新增的金幣或資源消耗都登記到 `mechanisms/economy_trading.md`; 天堂個案先彙總到 `lineage/design/economy_and_trading.md`。
- `依賴方向`: `lineage/` 可引用通用知識; 通用知識不引用個案的名稱或數值, 反推觀察也不升格為通用規則。
- `人工 gate`: 美術生產線的 G1-G6 只能由人核准, AI 不建立 `GateDecision`。
- `成熟度`: 美術生產線目前只有文件, 不宣稱資產已生成或已接入引擎。

## 常見錯誤 (Common Mistakes)

- 先選類型才想視角與節奏: 同類型在不同維度下是完全不同的產品。
- 在 `game-direction` 寫數值: 參數與公式只放在 `game-architect`。
- 改動 `guideline.md` 章節編號: 會斷開其他文件的引用。
- 把原版專有名詞寫進天堂 Clone 的設計節: 先讀 `game-architect/lineage/ops/legal_ip_risk.md`。

修改文件前先讀該目錄的 `AGENTS.md`。
