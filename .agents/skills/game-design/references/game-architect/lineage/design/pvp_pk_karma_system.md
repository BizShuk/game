# PVP 與正義值 (PVP, PK & Karma)

## 一、定位與範圍 (Purpose & Scope)

- 本檔涵蓋：開放世界 PK 規則、正義值/紅名機制、制裁系統、與攻城 PVP 的規則差異。
- 明確排除：死亡損失數值（見 `design/death_penalty_and_risk.md`）、攻城時段規則（見 `design/castle_siege_and_taxation.md`）、排位段位（決策：不採用，見 `design/quests_and_endgame_gaps.md`）。
- 角色：制裁式開放 PK 是 `風險` 支柱的人際面——PK 自由存在，但有明確的社會成本。

## 二、原版行為對照 (Reference Behavior)

| 原版行為摘要 | 引用位置 |
| --- | --- |
| 村莊安全、野外開放 PK，殺人染紅名 | `mechanisms/case_study_lineage.md` 六、地圖與死亡懲罰對照 |
| PVP 聲望靠口碑與世仇，非數值段位 | `mechanisms/case_study_lineage.md` 八（無排位系統） |
| 分區 PVP 規則框架 | `mechanisms/map_scene_design.md` 安全區/戰鬥區參數 |

## 三、Clone 設計規則 (Our Design Rules)

正義值狀態機：

```mermaid
stateDiagram-v2
    白名 --> 紫名: "主動攻擊白名玩家"
    紫名 --> 白名: "脫戰 30 秒"
    紫名 --> 紅名: "擊殺白名玩家"
    紅名 --> 白名: "正義值回復至 0"
    白名 --> 白名: "反擊紫名/紅名（不染色）"
```

規則：

1. 三色狀態：`白名`（清白）/`紫名`（出手未殺，脫戰即回）/`紅名`（有擊殺記錄，正義值為負）。反擊紫/紅名不染色——防禦權永遠免費。
2. 紅名代價：城鎮衛兵主動攻擊、NPC 拒絕服務（商店/傳送/倉庫）、死亡掉裝率大幅上升（數值見 `design/death_penalty_and_risk.md`）、名字全圖顯示為紅色。
3. 正義值回復：隨時間緩慢回復 + 擊殺怪物加速回復——想洗白就得離開人群去練級，社會性放逐自然發生。
4. 血盟宣戰對象間互殺不染色（宣戰見 `design/clan_and_blood_pledge.md`）；攻城區在攻城時段內全體參戰方互殺不染色。
5. `[偏離原版]` 加入 `復仇權`：被紅名擊殺者 24 小時內擊殺該紅名不染色且無懲罰——給受害者制度化的反制路徑，抑制職業 PK 團的無成本壓制。
6. 不做懸賞系統：懸賞金可被親友帳號自領套利，防濫用成本高於價值（`mechanisms/pvp_siege.md` 反作弊節的已知陷阱）。

## 四、數值與參數表 (Values & Parameters)

| 參數 | 取值 | 公式/依據 | 備註 |
| --- | --- | --- | --- |
| 染紅門檻 | 擊殺 1 名白名玩家即紅名 | 重懲罰基調 | 正義值 -10/殺 |
| 正義值回復 | +1/小時在線；擊殺同級怪 +0.2/隻 | 規則 3 | -10 → 約 10 小時或 50 隻怪 |
| 紫名脫戰 | 30 秒無敵對行為 | 規則 1 | |
| 紅名掉裝 | 見 `design/death_penalty_and_risk.md` | 跨檔引用 | 該檔為數值主權 |
| 復仇權時效 | 24 小時 | 規則 5 | 僅對擊殺者本人 |
| 衛兵 | 城鎮入口與街道巡邏，見紅名即攻 | 規則 2 | 強度設為紅名單人不可清場 |

## 五、系統邊界與交叉引用 (Boundaries & Cross-References)

- 依賴的 `mechanisms/*.md`：`map_scene_design.md`（分區規則）、`pvp_siege.md`（反作弊/濫用防範框架）。
- 依賴的其他 `lineage/*.md`：`design/world_and_maps.md`（分區地理）、`design/death_penalty_and_risk.md`（掉裝數值）、`design/castle_siege_and_taxation.md`（攻城時段豁免）、`design/clan_and_blood_pledge.md`（宣戰豁免）。
- sink 登記：本檔不新增 sink（紅名死亡掉裝由死亡懲罰檔登記）。
- IP 自我檢查：無原版文案轉貼；狀態機與數值為原創設計。

## 六、開放問題 (Open Questions)

- 紅名是否禁止進入擺攤區交易（防銷贓）——傾向禁止，待 `design/economy_and_trading.md` 交易通道定案。
