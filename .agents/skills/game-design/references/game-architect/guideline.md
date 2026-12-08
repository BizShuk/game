# 🎮 遊戲開發完整大綱 Game Development Master Outline

---

## 一、遊戲核心設計 (Core Game Design)

### 1.1 遊戲類型 (Game Genre)

RPG、動作、策略、模擬、沙盒、Roguelike、塔防、卡牌……
每種類型決定了後續所有系統的「骨架」。

> 🍳 日常比喻：就像開餐廳，先決定你要做日式料理還是義式料理，才知道要買什麼食材和設備。

### 1.2 核心迴圈 (Core Loop)

玩家反覆執行的基本行為循環，例如：
探索 → 戰鬥 → 獲得獎勵 → 升級 → 探索更深的區域

> 🍳 日常比喻：像健身房的訓練循環——熱身 → 重訓 → 收操 → 記錄進步 → 下次加重量。這個循環如果不好玩，玩家就不會回來。

### 1.3 遊戲節奏 (Pacing)

控制玩家在「緊張」與「放鬆」之間的節奏切換。高潮太密集會疲勞，太稀疏會無聊。

> 🍳 日常比喻：就像看電影，動作場面之間需要穿插對話喘息，才能讓下一場爆破更有衝擊力。

---

## 二、世界觀與敘事 (World Building & Narrative)

### 2.1 世界觀設定 (Lore / World Setting)

歷史、文化、種族、神話體系、科技水準、政治勢力

### 2.2 主線劇情 (Main Storyline / Main Quest)

起承轉合的故事弧線 (Story Arc)。通常有「英雄旅程」(Hero's Journey) 等經典結構。

### 2.3 支線任務 (Side Quests)

獨立於主線的小故事，用來豐富世界、提供額外獎勵。

### 2.4 敘事手法 (Narrative Design)

過場動畫 (Cutscene)、環境敘事 (Environmental Storytelling)、對話樹 (Dialogue Tree)、收集品文本 (Collectible Lore)

### 2.5 NPC 與對話系統 (NPC & Dialogue System)

對話分支、好感度系統 (Affinity System)、語音配音 (Voice Acting)

---

## 三、角色系統 (Character System)

### 3.1 玩家角色 (Player Character / PC)

職業 (Class)、屬性 (Attributes/Stats)、技能樹 (Skill Tree)、天賦 (Talents/Perks)

### 3.2 角色成長 (Character Progression)

經驗值 (Experience Points / XP)、等級 (Level)、成長曲線 (Growth Curve)

> 🍳 日常比喻：像學吉他——初期每天都有明顯進步（快速升級），到後面要練很久才能突破瓶頸（經驗值需求指數成長）。好的成長曲線讓玩家一直覺得「再一下下就能升級」。

### 3.3 裝備系統 (Equipment / Gear System)

武器 (Weapons)、防具 (Armor)、飾品 (Accessories)、稀有度 (Rarity Tiers)、套裝效果 (Set Bonuses)、附魔 (Enchantments)

### 3.4 外觀系統 (Cosmetics / Skin System)

角色自訂 (Character Customization)、時裝 (Costumes)、染色 (Dye System)

---

## 四、怪物系統 (Monster / Enemy System) ⭐

### 4.1 怪物設計 (Monster Design)

#### 分類

- 普通怪 (Normal / Trash Mobs)：大量出現，單隻弱
- 精英怪 (Elite / Champion)：比普通怪強，有特殊技能
- 小頭目 (Mini-Boss)：區域性挑戰
- 頭目 (Boss)：重大關卡，需要策略
- 世界首領 (World Boss / Raid Boss)：需要多人合作

#### 屬性設計

血量 (HP)、攻擊力 (ATK)、防禦力 (DEF)、速度 (SPD)、屬性弱點 (Elemental Weakness)、抗性 (Resistance)

#### 行為模式 (Behavior Patterns)

巡邏 (Patrol)、追擊 (Chase)、逃跑 (Flee)、呼叫同伴 (Call for Help)、憤怒模式 (Enrage)

> 🍳 日常比喻：像保全巡邏——平時固定路線走，發現可疑人物就追，追不到就回去繼續巡邏，被逼急了就按警鈴叫支援。

### 4.2 怪物生成演算法 (Monster Spawning Algorithm)

#### 生成方式

- 固定點生成 (Fixed Spawn Points)：特定位置固定刷新
- 區域隨機生成 (Area Random Spawn)：在指定區域內隨機位置出現
- 波次生成 (Wave Spawning)：一波一波出現，常見於塔防或生存模式
- 觸發生成 (Trigger Spawn)：玩家進入特定區域或觸發事件才出現
- 程序化生成 (Procedural Spawn)：根據演算法動態計算何時何地生成

#### 生成參數

- 重生時間 (Respawn Timer)：怪物被擊殺後多久重新出現
- 最大同時數量 (Max Concurrent Count)：同一區域最多幾隻
- 密度控制 (Density Control)：根據區域大小控制怪物密度
- 動態難度調整 (Dynamic Difficulty Adjustment / DDA)：根據玩家表現即時調整數量或強度

> 🍳 日常比喻：像自助餐補菜——廚房（伺服器）根據「菜快被夾完了」（怪物數量低於閾值）來決定要不要補新菜（生成新怪物），尖峰時段（玩家多）補快一點，離峰就慢慢補。

### 4.3 怪物分佈 (Monster Distribution)

#### 地理分佈原則

- 區域主題化 (Zone Theming)：森林區有狼和精靈、火山區有火焰怪
- 難度梯度 (Difficulty Gradient)：離新手村越遠怪越強
- 生態合理性 (Ecological Logic)：掠食者少、獵物多，形成生態鏈

#### 分佈演算法

- 雜訊函數 (Noise Function / Perlin Noise)：用噪點圖決定怪物密度分佈
- 熱力圖 (Heat Map)：根據地形、資源、通道設計怪物濃度
- 群落系統 (Pack / Herd System)：怪物成群出現，不是單獨散佈

> 🍳 日常比喻：像夜市攤位分佈——小吃攤集中在主走道（玩家必經之路），越往巷子裡走越可能遇到「隱藏名店」（稀有怪），而每條巷子有自己的風格（區域主題）。

### 4.4 怪物 AI (Monster AI / Enemy AI)

#### 狀態機 (Finite State Machine / FSM)

最基本的 AI 結構：閒置 → 偵測到玩家 → 追擊 → 攻擊 → 玩家脫離 → 回到閒置

#### 行為樹 (Behavior Tree / BT)

更複雜的 AI，用樹狀結構決定行為優先序。適合頭目級怪物。

#### 群體 AI (Swarm / Group AI)

多隻怪物協調行動：包圍 (Surround)、側翼攻擊 (Flank)、分散躲避 (Scatter)

#### 仇恨值系統 (Aggro / Threat System)

決定怪物優先攻擊誰。坦克要拉住仇恨，治療者仇恨值會因補血而上升。

> 🍳 日常比喻：想像一群野狗——牠們不會一隻隻排隊來咬你，而是會分散包圍，最大的那隻正面衝，小的從側面偷襲。這就是群體 AI 在做的事。

### 4.5 怪物掉落系統 (Loot / Drop System)

#### 掉落表 (Loot Table)

每隻怪物有一張表，列出可能掉落的物品和機率

#### 掉落機率模型

- 純隨機 (Pure Random)：每次獨立計算
- 保底機制 (Pity System)：累積次數達標後保證掉落
- 權重隨機 (Weighted Random)：不同物品不同機率
- 條件掉落 (Conditional Drop)：特定條件下才會出現（如：只在夜間、只在下雨時）

> 🍳 日常比喻：像抽獎機——普通獎（藥水）很容易中，大獎（傳說武器）機率極低。保底機制就像「集滿 10 張抽獎券可換一個保底獎」。

---

## 五、戰鬥系統 (Combat System)

### 5.1 戰鬥類型

- 即時制 (Real-Time / Action Combat)
- 回合制 (Turn-Based)
- 即時暫停制 (Real-Time with Pause / RTwP)
- 半即時制 (Active Time Battle / ATB)

### 5.2 傷害計算公式 (Damage Formula)

攻擊力 × 技能倍率 − 防禦減免 × 屬性加成 × 暴擊倍率 × 隨機浮動

> 🍳 日常比喻：像計算餐廳帳單——菜價（基礎攻擊）× 份量（技能倍率）− 折扣（防禦）× 加價（屬性克制）× 是否有壽星優惠（暴擊）。

### 5.3 命中與迴避 (Hit / Miss / Evasion)

命中率 (Accuracy)、閃避率 (Evasion Rate)、格擋 (Block/Parry)

### 5.4 屬性相剋 (Elemental System)

火剋冰、冰剋風、風剋地……形成策略深度

### 5.5 技能系統 (Skill / Ability System)

主動技能 (Active Skills)、被動技能 (Passive Skills)、冷卻時間 (Cooldown / CD)、魔力消耗 (Mana / MP Cost)、連續技 (Combo System)

### 5.6 狀態效果 (Status Effects / Buffs & Debuffs)

中毒 (Poison)、灼燒 (Burn)、冰凍 (Freeze)、暈眩 (Stun)、加速 (Haste)、護盾 (Shield)

---

## 六、地圖與關卡設計 (Level Design & Map System)

### 6.1 世界地圖架構 (World Map Structure)

- 開放世界 (Open World)
- 線性關卡 (Linear Levels)
- 半開放 (Semi-Open / Hub-and-Spoke)
- 程序化地牢 (Procedurally Generated Dungeons)

### 6.2 地形系統 (Terrain System)

高度圖 (Heightmap)、地形材質混合 (Terrain Splatmap)、植被散佈 (Vegetation Scattering)

### 6.3 程序化地圖生成 (Procedural Map Generation)

- 噪點演算法 (Perlin Noise / Simplex Noise)：生成自然地形
- 房間走廊演算法 (BSP / Binary Space Partition)：生成地牢房間
- 波函數坍縮 (Wave Function Collapse / WFC)：根據規則拼接地圖塊
- 元胞自動機 (Cellular Automata)：生成洞穴地形

> 🍳 日常比喻：
>
> - Perlin Noise 就像把一團黏土隨機捏出山丘和谷地
> - BSP 就像用刀把一塊豆腐反覆切割成小房間
> - WFC 就像拼拼圖，每一塊都要跟鄰居吻合
> - Cellular Automata 就像讓細胞自己生長——活的細胞旁邊太擠就死、太空曠也死，最後形成自然的洞穴形狀

### 6.4 導航與路徑搜尋 (Navigation & Pathfinding)

導航網格 (NavMesh)、A*演算法 (A* Algorithm)、路徑平滑 (Path Smoothing)

### 6.5 興趣點 (Points of Interest / POI)

寶箱、隱藏區域、NPC 營地、觀景點、謎題機關

---

## 七、視野與可見度系統 (Vision & Visibility System) ⭐

### 7.1 視野基礎概念 (Vision Fundamentals)

#### 視野範圍 (Field of View / FOV)

玩家角色能「看到」的角度範圍。第一人稱通常 60°–110°，第三人稱可達 360° 俯視。

#### 視距 (View Distance / Draw Distance)

玩家能看到多遠的東西。超過視距的物件不渲染（也不顯示在小地圖上）。

#### 視線 (Line of Sight / LOS)

從角色到目標之間有沒有被牆壁、地形、物件擋住。用射線偵測 (Raycast) 實作。

> 🍳 日常比喻：站在辦公室裡——你的 FOV 是你眼睛能掃到的範圍（大約 180°），視距是你能看清楚多遠（走廊盡頭就模糊了），LOS 是「隔壁同事被隔板擋住就看不到」。

---

### 7.2 螢幕尺寸與可見範圍 (Screen Size & Visible Area)

#### 攝影機可視範圍 (Camera Viewport)

螢幕上一次能顯示的遊戲世界面積。這直接影響遊戲感受：

- `2D 遊戲`：用正交攝影機 (Orthographic Camera)，可見範圍 = 攝影機的寬 × 高（單位：遊戲世界單位 / World Units）
- `3D 遊戲`：用透視攝影機 (Perspective Camera)，FOV 角度 + 攝影機距離決定可見範圍

#### 螢幕比例適配 (Aspect Ratio Adaptation)

不同裝置比例不同（16:9 電腦、4:3 iPad、21:9 超寬螢幕）。需要決定：

- 固定寬度 (Fixed Width)：寬度不變，高度隨螢幕比例增減（上下多看 / 少看）
- 固定高度 (Fixed Height)：高度不變，寬度隨螢幕比例增減（左右多看 / 少看）
- 信箱模式 (Letterboxing)：強制固定比例，多餘空間填黑邊
- 安全區域 (Safe Zone)：核心內容放在所有比例都看得到的區域，邊緣允許裁切

> 🍳 日常比喻：就像用手機拍照 vs 用電影院螢幕看同一段影片——手機上你只看到主角的臉（小視野），電影院你還能看到旁邊有殺手正靠近（大視野）。如果不處理好，寬螢幕玩家比窄螢幕玩家先看到敵人，造成不公平。

#### 視野與公平性 (FOV & Competitive Fairness)

PVP 遊戲中，視野大小 = 情報量。常見做法：

- 鎖定固定 FOV（所有玩家公平）
- 允許自訂 FOV 但設上下限（60°–120°）
- 根據角色能力動態調整（狙擊手看更遠，坦克看更近但更廣）

---

### 7.3 迷霧與戰爭迷霧 (Fog & Fog of War)

#### 距離霧 (Distance Fog / Atmospheric Fog)

越遠的物體越模糊、顏色越淡，用來：

- 隱藏遠處低精度模型的「彈出感」(Pop-in)
- 營造氛圍（恐怖遊戲的濃霧、仙境的薄霧）
- 限制玩家視距，增加探索緊張感

#### 戰爭迷霧 (Fog of War / FOW)

即時戰略遊戲 (RTS) 的經典系統：

- `未探索 (Unexplored)`：完全黑色，從沒去過
- `已探索但無視野 (Explored but unseen)`：灰色，能看到地形但看不到敵方單位動態
- `當前視野 (Currently visible)`：全亮，即時更新

實作方式：

- 頂點著色 (Vertex-based)：在地圖網格頂點上計算亮度
- 紋理遮罩 (Texture Mask)：用一張灰階圖覆蓋地圖，黑 = 不可見，白 = 可見
- GPU Shader：在 Shader 中即時計算每個像素是否在任何單位的視野圓內

> 🍳 日常比喻：像翻棋——蓋住的棋子你不知道是什麼（未探索），翻開過但又蓋回去的你記得大概位置（已探索），目前翻開的你看得一清二楚（當前視野）。

---

### 7.4 洞穴 / 地下城的可見度 (Cave & Dungeon Visibility)

#### 光源驅動的視野 (Light-based Visibility)

在洞穴中，你看到的範圍 = 你光源照到的範圍。沒有光源 = 什麼都看不到。

##### 光源類型

- 玩家攜帶光源 (Carried Light)：火把 (Torch)、提燈 (Lantern)、魔法光球 (Magic Orb)
- 環境光源 (Environmental Light)：牆上火把、發光蘑菇、岩漿
- 臨時光源 (Temporary Light)：閃光彈 (Flash)、火焰法術、螢火蟲

##### 光照範圍參數

- 半徑 (Radius)：光能照多遠（例如火把 8 格、提燈 12 格）
- 衰減曲線 (Falloff Curve)：光從亮到暗的過渡方式
    - 線性衰減 (Linear)：均勻變暗
    - 平方反比 (Inverse Square)：真實物理，靠近很亮、稍遠就暗很多
    - 分段式 (Step)：明確的亮區 / 半暗區 / 全暗區（適合像素風格）
- 閃爍 (Flicker)：火把光源的隨機亮度波動，增加氛圍感
- 燃料系統 (Fuel System)：火把會燒完、提燈需要加油，增加資源管理壓力

> 🍳 日常比喻：想像你在停電的地下停車場，只有手機手電筒——你只能看到手電筒照到的錐形範圍（光照範圍），轉身就看到不同的東西（FOV 旋轉），遠處的柱子只能看到輪廓（衰減曲線），而且手機快沒電了（燃料系統），你得決定要一直開著還是省著用。

##### 黑暗等級 (Darkness Levels)

不是只有「亮 / 暗」兩種，而是分多個等級：

| 等級 | 名稱               | 效果                               |
| ---- | ------------------ | ---------------------------------- |
| 0    | 全亮 (Bright)      | 正常視野，所有細節可見             |
| 1    | 微暗 (Dim)         | 可見但顏色飽和度降低，遠處細節模糊 |
| 2    | 昏暗 (Dark)        | 只能看到輪廓，無法辨識物品細節     |
| 3    | 極暗 (Very Dark)   | 只能看到移動的東西（動態偵測）     |
| 4    | 全黑 (Pitch Black) | 完全看不到，只能靠聽覺             |

#### 洞穴專屬視覺效果

- 眼睛適應 (Eye Adaptation / Auto Exposure)：從亮處走進洞穴時，畫面先很暗，幾秒後「眼睛適應」慢慢變亮
- 潮濕反光 (Wet Surface Reflection)：洞穴牆壁的水痕會反射光源
- 霧氣 / 粉塵 (Fog / Dust Particles)：光束穿過時可以看到空氣中的粒子（丁達爾效應 / Tyndall Effect）
- 回聲視覺化 (Echo Visualization)：某些遊戲讓盲人角色用「聲音」看到世界輪廓

---

### 7.5 夜晚可見度系統 (Night Visibility System)

#### 日夜循環 (Day-Night Cycle)

##### 時間階段

黎明 (Dawn) → 早晨 (Morning) → 正午 (Noon) → 下午 (Afternoon) → 黃昏 (Dusk) → 夜晚 (Night) → 深夜 (Midnight) → 凌晨 (Pre-Dawn)

##### 每個階段的視覺變化

- 天空顏色 (Sky Color)：用天空盒 (Skybox) 或漸層插值
- 環境光強度 (Ambient Light Intensity)：正午最強，深夜最弱
- 太陽 / 月亮角度 (Sun/Moon Angle)：影響陰影方向和長度
- 色溫 (Color Temperature)：白天偏暖黃，夜晚偏冷藍

##### 遊戲時間 vs 現實時間

常見比例：1 分鐘現實 = 1 小時遊戲（一天 = 24 分鐘現實）

#### 夜間可見度機制

##### 月光系統 (Moonlight System)

- 月相 (Moon Phase)：滿月比新月亮很多
- 雲層遮蔽 (Cloud Coverage)：烏雲密佈時月光被擋
- 月光強度影響基礎視距：滿月 = 日間的 40-60%，新月 = 10-20%

##### 夜視能力 (Night Vision)

- 種族特性 (Racial Trait)：精靈 / 獸人天生夜視
- 藥水 / 法術 (Potion / Spell)：暫時獲得夜視，畫面加上綠色濾鏡
- 裝備 (Equipment)：夜視護目鏡 (Night Vision Goggles)

##### 夜間專屬遊戲機制

- 夜行怪物 (Nocturnal Monsters)：只在夜間出現或變強
- 偷襲加成 (Stealth Bonus)：夜間潛行成功率提高
- 營火機制 (Campfire)：在夜間紮營點燃營火，創造安全光圈
- 恐懼值 (Fear / Sanity)：長時間待在黑暗中會累積恐懼，影響角色表現

> 🍳 日常比喻：就像夜間騎腳踏車——滿月的晚上不開燈也勉強能看到路（月光系統），但新月又沒路燈的鄉間小路你一定需要車燈（攜帶光源）。如果你有配戴夜視鏡（夜視能力），世界變成綠色但一目了然。

---

### 7.6 潛行與偵測系統 (Stealth & Detection System)

#### 可見度計量 (Visibility Meter)

玩家角色有一個「被偵測程度」的數值，受以下因素影響：

| 因素 | 降低可見度（更隱蔽） | 提高可見度（更容易被發現） |
| ---- | -------------------- | -------------------------- |
| 光線 | 站在陰影中           | 站在光源下                 |
| 動作 | 蹲下 / 靜止不動      | 奔跑 / 跳躍                |
| 距離 | 離敵人遠             | 離敵人近                   |
| 裝備 | 深色衣物 / 隱身斗篷  | 閃亮盔甲 / 發光武器        |
| 環境 | 草叢 / 霧氣 / 夜晚   | 空曠地帶 / 白天            |
| 聲音 | 安靜                 | 攻擊 / 踩到碎玻璃          |

#### 敵人偵測錐 (Enemy Detection Cone)

敵人有一個扇形視野錐 (Vision Cone)，通常在潛行遊戲中會視覺化顯示：

- 錐形角度 (Cone Angle)：通常 60°–120°
- 偵測距離 (Detection Range)：在光亮處更遠，黑暗中更近
- 偵測速度 (Detection Speed)：看到可疑物後，警戒值 (Alert Meter) 逐漸填滿
    - 無警覺 (Unaware) → 起疑 (Suspicious) → 搜索 (Searching) → 戰鬥 (Combat)

> 🍳 日常比喻：像貓抓老鼠——貓有牠盯著的方向（視野錐），你在牠視線外牠不會理你，踏進牠視線邊緣牠耳朵會動一下（起疑），走到正前方牠就直接撲上來（戰鬥）。

---

### 7.7 視野技術實作 (Visibility Technical Implementation)

#### 2D 遊戲的視野計算

##### 射線投射法 (Raycasting Visibility)

從玩家位置向四周發射大量射線，碰到牆壁就停止。射線沒碰到的區域 = 可見，被牆擋住的 = 不可見。

##### 陰影投射法 (Shadowcasting)

比射線更高效的演算法，以八分法 (Octant) 將 360° 分成 8 塊，用遞迴掃描每一行/列，計算哪些格子被遮擋。Roguelike 遊戲最常用。

##### 可見度多邊形 (Visibility Polygon)

計算出一個多邊形區域，代表「從這個點能看到的所有空間」。用於即時渲染亮區。

> 🍳 日常比喻：
>
> - Raycasting 就像拿手電筒一根一根光束去試——每個方向都照一下看有沒有被擋住。精確但慢。
> - Shadowcasting 就像站在房間中央轉一圈，用「掃描」的方式一次算出一整片看得到的區域。快很多。
> - Visibility Polygon 就像「你能看到的區域」畫出一個精確的形狀，形狀外面就是被遮擋的。

#### 3D 遊戲的視野計算

##### 視錐剔除 (Frustum Culling)

攝影機有一個金字塔形的「視錐」，只渲染在視錐內的物件。

##### 遮擋剔除 (Occlusion Culling)

就算在視錐內，如果被其他大型物件完全擋住（如牆後面的房間），也不渲染。

##### 門窗系統 (Portal System)

室內場景用「門」連接「房間」，只渲染從當前位置透過門窗能看到的房間。洞穴 / 地城特別適用。

---

### 7.8 視覺效果與後處理 (Visual Effects & Post-Processing)

#### 與可見度相關的後處理效果

- 暈影 (Vignette)：畫面邊緣變暗，模擬隧道視野，常用於受傷或恐懼狀態
- 動態模糊 (Motion Blur)：高速移動時邊緣模糊
- 景深 (Depth of Field / DOF)：對焦主體清晰，前後景模糊
- 色彩校正 (Color Grading)：夜晚偏藍、毒氣區偏綠、受傷畫面去飽和
- 畫面扭曲 (Screen Distortion)：中毒、醉酒、傳送門的視覺扭曲
- 雨滴 / 水霧 (Rain / Water Droplets on Screen)：下雨時鏡頭沾水珠

> 🍳 日常比喻：就像 Instagram 濾鏡——不同情境自動套用不同濾鏡：受傷就像套了「褪色」濾鏡，夜晚像套了「冷色調」，中毒像套了「魚眼扭曲 + 綠色」。這些效果不改變遊戲邏輯，但大幅改變玩家的感受。

---

## 八、經濟系統 (Economy System)

### 8.1 貨幣設計 (Currency Design)

金幣 (Gold)、綁定貨幣 (Bound Currency)、高級貨幣 (Premium Currency)

### 8.2 物品經濟循環 (Item Economy Loop)

產出 (Source) → 消耗 (Sink) 的平衡。如果只產出不消耗，就會通貨膨脹。

> 🍳 日常比喻：像浴缸的水——水龍頭（打怪掉錢）一直開，排水孔（商店買東西、修裝備）也要夠大，不然水會滿出來（通膨，錢變得不值錢）。

### 8.3 交易系統 (Trading System)

玩家間交易 (Player Trading)、拍賣行 (Auction House)、商店 (NPC Shops)

### 8.4 製造 / 合成系統 (Crafting System)

配方 (Recipe)、材料 (Materials)、成功率 (Success Rate)、品質等級 (Quality Tiers)

---

## 九、多人連線 (Multiplayer & Networking)

### 9.1 網路架構 (Network Architecture)

- 主從式 (Client-Server)：伺服器為權威
- 點對點 (Peer-to-Peer / P2P)：玩家直連
- 混合式 (Hybrid)

### 9.2 同步技術 (Synchronization)

- 狀態同步 (State Sync)：伺服器廣播完整狀態
- 幀同步 (Lockstep / Frame Sync)：同步輸入，各自計算
- 延遲補償 (Lag Compensation)：用預測和回溯處理延遲
- 插值 (Interpolation) & 外推 (Extrapolation)

> 🍳 日常比喻：像遠距視訊會議——狀態同步是「每秒傳一張完整截圖」，幀同步是「大家約好同時按下按鍵，各自畫面自己算」，延遲補償是「你覺得你開槍的瞬間回推看對方那時是否在準心上」。

### 9.3 配對系統 (Matchmaking)

ELO / MMR 評分 (Rating System)、匹配池 (Matching Pool)、等待時間平衡

### 9.4 反作弊 (Anti-Cheat)

伺服器端驗證 (Server-side Validation)、行為偵測 (Behavioral Detection)、加密封包 (Encrypted Packets)

---

## 十、使用者介面 (UI / UX)

### 10.1 HUD 設計 (Heads-Up Display)

血條 (Health Bar)、魔力條 (Mana Bar)、小地圖 (Mini-Map)、快捷鍵 (Hotbar)、目標資訊 (Target Info)

### 10.2 選單系統 (Menu System)

主選單 (Main Menu)、暫停選單 (Pause Menu)、設定 (Settings)、背包 (Inventory)

### 10.3 引導與教學 (Onboarding / Tutorial)

新手教學 (Tutorial Level)、提示系統 (Tooltip / Hint System)、漸進式解鎖 (Progressive Unlock)

### 10.4 無障礙設計 (Accessibility)

色盲模式 (Colorblind Mode)、字幕 (Subtitles)、按鍵重映射 (Key Remapping)、難度調整

---

## 十一、音效與音樂 (Audio)

### 11.1 音效設計 (Sound Effects / SFX)

環境音 (Ambient Sound)、UI 音效 (UI SFX)、戰鬥音效 (Combat SFX)、腳步聲 (Footsteps)

### 11.2 音樂系統 (Music System)

背景音樂 (BGM)、動態音樂 (Adaptive / Dynamic Music)：戰鬥時自動切換緊張配樂

### 11.3 空間音效 (Spatial Audio / 3D Audio)

聲音會根據距離和方向改變，讓玩家「聽聲辨位」

---

## 十二、視覺與美術 (Graphics & Art)

### 12.1 美術風格 (Art Style)

寫實 (Realistic)、卡通 (Cartoon/Cel-Shaded)、像素 (Pixel Art)、低多邊形 (Low Poly)

### 12.2 動畫系統 (Animation System)

骨骼動畫 (Skeletal Animation)、混合樹 (Blend Tree)、反向運動學 (Inverse Kinematics / IK)、布偶物理 (Ragdoll Physics)

### 12.3 粒子效果 (Particle Effects / VFX)

火焰、煙霧、魔法光效、血液、天氣效果

### 12.4 光影系統 (Lighting System)

即時光照 (Real-time Lighting)、全局照明 (Global Illumination / GI)、光線追蹤 (Ray Tracing)、日夜循環 (Day-Night Cycle)

### 12.5 攝影機系統 (Camera System)

第一人稱 (First Person)、第三人稱 (Third Person)、自動鏡頭 (Auto Camera)、鏡頭搖晃 (Camera Shake)、動態 FOV (Field of View)

---

## 十三、物理與碰撞 (Physics & Collision)

### 13.1 碰撞偵測 (Collision Detection)

碰撞箱 (Hitbox / Bounding Box)、射線偵測 (Raycast)、觸發區 (Trigger Zone)

### 13.2 物理模擬 (Physics Simulation)

剛體物理 (Rigid Body)、重力 (Gravity)、彈跳 (Bounce)、摩擦力 (Friction)

### 13.3 受傷判定 (Damage Hitbox vs Hurtbox)

攻擊方有 Hitbox，被攻擊方有 Hurtbox，兩者重疊才算命中

> 🍳 日常比喻：Hitbox 像拳頭的打擊範圍，Hurtbox 像你身體可以被打到的區域。格鬥遊戲裡，出拳時手臂的 Hitbox 會往前伸，如果碰到對手身體的 Hurtbox，就判定命中。

---

## 十四、存檔與資料持久化 (Save System & Data Persistence)

### 14.1 存檔方式

- 手動存檔 (Manual Save)
- 自動存檔 (Auto Save)
- 檢查點 (Checkpoint)
- 雲端存檔 (Cloud Save)

### 14.2 資料格式

JSON、SQLite、二進位序列化 (Binary Serialization)、加密存檔 (Encrypted Save)

### 14.3 防作弊存檔 (Tamper-proof Saves)

校驗碼 (Checksum)、伺服器端存檔驗證

---

## 十五、商業化與營運 (Monetization & Live Operations)

### 15.1 商業模式 (Business Model)

買斷制 (Premium / Buy-to-Play)、免費遊玩 (Free-to-Play / F2P)、訂閱制 (Subscription)

### 15.2 內購系統 (In-App Purchase / IAP)

裝飾品 (Cosmetics)、戰鬥通行證 (Battle Pass)、能量 / 體力 (Stamina/Energy)、抽卡 (Gacha)

### 15.3 每日 / 每週任務 (Daily / Weekly Missions)

維持玩家活躍度的機制

### 15.4 賽季系統 (Season System)

定期更新內容、排名重置、限定獎勵

### 15.5 數據分析 (Analytics)

留存率 (Retention Rate)、每日活躍用戶 (DAU)、每付費用戶平均收入 (ARPU)、漏斗分析 (Funnel Analysis)

---

## 十六、效能優化 (Performance Optimization)

### 16.1 渲染優化 (Rendering Optimization)

LOD (Level of Detail)、遮擋剔除 (Occlusion Culling)、批次渲染 (Batching)、實例化 (Instancing)

### 16.2 記憶體管理 (Memory Management)

物件池 (Object Pooling)、資源串流 (Asset Streaming)、垃圾回收 (Garbage Collection)

> 🍳 日常比喻：Object Pooling 就像圖書館的書——看完不丟掉，放回書架等下一個人借。比起每次都買新書（建立新物件）再碎紙（銷毀），效率高非常多。

### 16.3 載入策略 (Loading Strategy)

載入畫面 (Loading Screen)、無縫載入 (Seamless Loading)、背景預載 (Background Preloading)

---

## 十七、開發工具與流程 (Dev Tools & Pipeline)

### 17.1 遊戲引擎 (Game Engine)

Unity、Unreal Engine、Godot、自研引擎 (Custom Engine)

### 17.2 版本控制 (Version Control)

Git、Git LFS（大型檔案）、Perforce（業界常用於大型專案）

### 17.3 CI / CD 流程 (Continuous Integration / Continuous Deployment)

自動建構 (Auto Build)、自動測試 (Auto Test)、自動部署 (Auto Deploy)

### 17.4 關卡編輯器 (Level Editor)

讓設計師不需寫程式就能建構關卡的視覺化工具

### 17.5 除錯工具 (Debug Tools)

即時數值監控 (Real-time Stats Overlay)、碰撞箱視覺化 (Hitbox Visualization)、效能分析器 (Profiler)、作弊碼 (Cheat Console)

---

## 十八、品質保證 (Quality Assurance / QA)

### 18.1 測試類型

- 功能測試 (Functional Testing)：功能正不正常
- 平衡測試 (Balance Testing)：數值有沒有太強太弱
- 壓力測試 (Stress Testing)：大量玩家同時上線會不會當
- 相容性測試 (Compatibility Testing)：不同裝置能不能跑
- 本地化測試 (Localization Testing / L10n)：翻譯後有沒有文字溢出

### 18.2 玩家回饋機制

封測 (Closed Beta / CBT)、公測 (Open Beta / OBT)、A/B 測試 (A/B Testing)

---

## 十九、本地化與國際化 (Localization & Internationalization / L10n & I18n)

### 19.1 文字翻譯系統

字串外部化 (String Externalization)、翻譯記憶體 (Translation Memory / TM)

### 19.2 文化適配 (Cultural Adaptation)

不同地區的審查標準、顏色象徵意義、手勢含義

---

## 二十、法律與合規 (Legal & Compliance)

### 20.1 年齡分級 (Age Rating)

ESRB、PEGI、CERO、台灣遊戲分級

### 20.2 隱私法規 (Privacy Laws)

GDPR（歐盟）、CCPA（加州）、兒童保護 (COPPA)

### 20.3 智慧財產權 (Intellectual Property / IP)

素材授權 (Asset Licensing)、音樂版權、開源授權 (Open Source License)

---

## 二十一、上線與社群 (Launch & Community)

### 21.1 發行管道 (Distribution Channels)

Steam、App Store、Google Play、Epic Games Store、主機平台

### 21.2 社群經營 (Community Management)

Discord 伺服器、Reddit、社群活動、玩家意見收集

### 21.3 行銷與推廣 (Marketing)

預告片 (Trailer)、Demo 試玩版、媒體評測 (Press Review)、KOL / 實況主合作

---

## 📋 學習路線建議 (Learning Roadmap)

### 🟢 第一階段：基礎（1-3 個月）

1. 選一個引擎（推薦 Godot 或 Unity 入門）
2. 完成官方教學，做出一個簡單的「打磚塊」或「小行星」
3. 學習基本程式邏輯：變數、迴圈、條件、函式
4. 理解 Core Loop：用最簡單的形式實作「攻擊怪物 → 掉東西 → 變強」

### 🟡 第二階段：系統整合（3-6 個月）

1. 實作怪物 AI（先用 FSM，再嘗試 Behavior Tree）
2. 建立簡單的掉落表和背包系統
3. 設計 3-5 種不同怪物，練習屬性數值平衡
4. 加入存檔 / 讀檔功能
5. 學習版本控制（Git）

### 🔴 第三階段：完整原型（6-12 個月）

1. 設計一個有 3 個區域的小地圖，實作怪物分佈和難度梯度
2. 加入基本 UI（血條、背包、小地圖）
3. 實作簡單的程序化地圖生成
4. 經濟系統：商店、貨幣、製造
5. 找人測試，收集回饋，迭代改進

### 🟣 進階方向（持續精進）

- 多人連線架構
- 效能優化與記憶體管理
- 商業化設計與數據分析
- 發行上架流程
