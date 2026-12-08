# 🎮 遊戲類型總覽 (Game Genres Overview)

依「核心玩法」分類，列出主要遊戲類型與其子類型。每個類型決定後續系統的骨架（呼應 `game-architect/guideline.md` 的 `1.1 遊戲類型`）。

```mermaid
flowchart TD
    G["遊戲類型 Genre"] -->|"反應與操作"| A["動作/射擊"]
    G -->|"角色養成"| R["角色扮演 RPG"]
    G -->|"決策運籌"| S["策略"]
    G -->|"系統經營"| SIM["模擬"]
    G -->|"敘事探索"| ADV["冒險"]
    G -->|"思考解題"| P["解謎"]
    G -->|"自由創造"| SB["沙盒/開放世界"]
    G -->|"氛圍驚嚇"| H["恐怖"]
    G -->|"社交競技"| M["多人/休閒"]
```

---

## 一、動作類 (Action)

| 子類型 | 英文 | 說明 |
| --- | --- | --- |
| 平台跳躍 | `Platformer` | 跳躍與閃避為核心 (如 Mario) |
| 格鬥 | `Fighting` | 一對一連招對戰 (如 Street Fighter) |
| 清版動作 | `Beat 'em up` | 橫向推進大量雜兵 |
| 砍殺 | `Hack and Slash` | 華麗連段、爽快割草 |
| 彈幕射擊 | `Shoot 'em up / Bullet Hell` | 躲避密集彈幕 |
| 動作冒險 | `Action-Adventure` | 動作 + 探索解謎 (如 Zelda) |

---

## 二、射擊類 (Shooter)

| 子類型 | 英文 | 說明 |
| --- | --- | --- |
| 第一人稱射擊 | `FPS` | 第一人稱視角 |
| 第三人稱射擊 | `TPS` | 越肩視角，含掩體系統 |
| 戰術射擊 | `Tactical Shooter` | 高擬真、低容錯 (如 CS) |
| 大逃殺 | `Battle Royale` | 縮圈、最後存活 (如 PUBG) |
| 英雄射擊 | `Hero Shooter` | 角色技能差異化 (如 Overwatch) |
| 抽卡射擊 | `Extraction Shooter` | 帶物資撤離 (如 Tarkov) |

---

## 三、角色扮演類 (RPG)

| 子類型 | 英文 | 說明 |
| --- | --- | --- |
| 日式 RPG | `JRPG` | 線性敘事、回合戰鬥 |
| 歐美 RPG | `WRPG` | 高自由度、選擇分支 |
| 動作 RPG | `ARPG` | 即時戰鬥 (如 Diablo) |
| 大型多人 | `MMORPG` | 線上共享世界 (如 WoW、天堂) |
| Roguelike / Roguelite | `Roguelike` | 隨機生成、死亡重置 |
| 戰略 RPG | `SRPG / Tactical RPG` | 棋盤格戰術 (如 Fire Emblem) |
| 沙盒 RPG | `Sandbox RPG` | 開放世界自由探索 |

---

## 四、策略類 (Strategy)

| 子類型 | 英文 | 說明 |
| --- | --- | --- |
| 即時戰略 | `RTS` | 即時操作 (如 StarCraft) |
| 回合制策略 | `TBS` | 輪流下決策 (如 Civilization) |
| 4X | `eXplore/eXpand/eXploit/eXterminate` | 探索擴張剝削殲滅 |
| 塔防 | `Tower Defense` | 佈防攔截波次 |
| 多人線上競技 | `MOBA` | 推塔對戰 (如 LoL) |
| 自走棋 | `Auto Battler` | 佈陣自動戰鬥 |
| 大戰略 | `Grand Strategy` | 國家層級長線經營 |

---

## 五、模擬類 (Simulation)

| 子類型 | 英文 | 說明 |
| --- | --- | --- |
| 經營模擬 | `Tycoon / Management` | 經營企業或設施 |
| 城市建造 | `City Builder` | 規劃都市 (如 SimCity) |
| 生活模擬 | `Life Sim` | 模擬日常 (如 The Sims) |
| 養成 | `Raising Sim` | 培育角色成長 |
| 載具模擬 | `Vehicle Sim` | 飛行、駕駛擬真 |
| 農場模擬 | `Farming Sim` | 耕作經營 (如 Stardew Valley) |

---

## 六、冒險類 (Adventure)

| 子類型 | 英文 | 說明 |
| --- | --- | --- |
| 文字冒險 | `Text Adventure / Interactive Fiction` | 純文字敘事 |
| 視覺小說 | `Visual Novel` | 圖文敘事 + 選擇 |
| 指向點擊解謎 | `Point-and-Click` | 場景互動解謎 |
| 步行模擬 | `Walking Simulator` | 探索式敘事 |

---

## 七、解謎類 (Puzzle)

| 子類型 | 英文 | 說明 |
| --- | --- | --- |
| 邏輯解謎 | `Logic Puzzle` | 推理規則 |
| 消除 | `Match-3` | 三消連線 (如 Candy Crush) |
| 物理解謎 | `Physics Puzzle` | 利用物理機制 |
| 牌組構築解謎 | `Roguelike Deckbuilder` | 卡牌 + 隨機 (如 Slay the Spire) |

---

## 八、沙盒與開放世界 (Sandbox & Open World)

| 子類型 | 英文 | 說明 |
| --- | --- | --- |
| 生存 | `Survival` | 採集、製作、求生 |
| 生存建造 | `Survival Crafting` | 建造庇護所 (如 Minecraft) |
| 創造模式 | `Creative` | 無限制自由建造 |

---

## 九、恐怖類 (Horror)

| 子類型 | 英文 | 說明 |
| --- | --- | --- |
| 生存恐怖 | `Survival Horror` | 資源稀缺、求生 (如 Resident Evil) |
| 心理恐怖 | `Psychological Horror` | 氛圍與精神壓迫 |
| 潛行恐怖 | `Stealth Horror` | 躲藏逃離追擊者 |

---

## 十、其他玩法導向 (Others)

| 類型 | 英文 | 說明 |
| --- | --- | --- |
| 競速 | `Racing` | 擬真 / 街機 / 卡丁車 |
| 運動 | `Sports` | 球類、極限、運動管理 |
| 音樂節奏 | `Rhythm` | 按節拍操作 |
| 卡牌 | `TCG / CCG` | 集換式卡牌對戰 |
| 派對 | `Party` | 多人同樂小遊戲 |
| 休閒 | `Casual / Hyper-casual` | 輕量上手 |
| 教育 | `Serious Games` | 學習導向 |

---

## 補充：分類維度 (Classification Dimensions)

遊戲常以多維度交叉描述，類型 (Genre) 只是其中之一：

- `平台 (Platform)`：主機、PC、手機、街機、VR/AR
- `人數 (Players)`：單人、本地多人、線上多人、大型多人
- `視角 (Perspective)`：第一人稱、第三人稱、俯視、橫向卷軸、等距
- `付費 (Business Model)`：買斷、免費遊玩、訂閱（詳見 `game-architect/guideline.md` 第十五章）
