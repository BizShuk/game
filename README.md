# 遊戲專案集 (Game Projects)

遊戲設計知識庫與遊戲實作專案的分類層。實作專案是獨立 repo，以 git submodule 納入；設計知識庫以 `game-design` skill 的形式放在本 repo。分類層不放遊戲程式碼。

## 專案索引 (Project Index)

| 專案 | 類型 | 內容 |
| --- | --- | --- |
| [game-design](.agents/skills/game-design/SKILL.md) | 文件 (skill) | 遊戲選型與取材、系統大綱、機制指南、反推案例、天堂 Clone 正向規格、故事線方法、美術生產契約 |
| [3D-game-prototype](3D-game-prototype/README.md) | 實作 | Three.js 的 3D RPG 引擎 prototype 與 Blender 資產管線 |
| [3DSimulator-Singapore](3DSimulator-Singapore/README.md) | 實作 | 新加坡 MRT 路網與 mock 列車動態的 3D 視覺化 |
| [gameboy-rpg](gameboy-rpg/README.md) | 實作 | Game Boy 風格的多人連線動作 RPG (Go + WebSocket) |
| [history_map](history_map/README.md) | 實作 | 歷史事件地圖與時間線 (WebGL) |
| [lineage](lineage/README.md) | 實作 | 說話之島單機致敬版，可離線遊玩 (Phaser) |
| [map_generator](map_generator/README.md) | 實作 | 2.5D 等角地圖編輯器、場景生成器與生成 API |
| [maze](maze/README.md) | 實作 | 第一人稱格狀地城迷宮 (three.js)，另含 Mega Drive 模擬器 |

## 領域關聯 (Domain Relationships)

- `game-design` 的 `game-direction` 決定要做哪種遊戲，`game-architect` 提供後續的系統設計與調參。
- `map_generator` 產生 `gameboy-rpg` 使用的地圖資料。

## 使用方式 (Usage)

```bash
git submodule update --init <name>
```

各專案的安裝與啟動指令見其 `README.md`。
