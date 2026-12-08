# 遊戲發展方向研究 (Game Direction Research)

遊戲`立項選型 (project direction)`與`世界觀設定 (worldbuilding)`階段的分類座標庫。三份總覽回答「要做哪種遊戲」「現實活動如何變成玩法」「NPC 與角色設定怎麼取材」，由 `game-design` skill 提供給 agent 取用。本目錄只到方向層，不含數值、參數與實作。

## 業務領域 (Business Domains)

### 類型選型 (Genre Selection)

在還沒決定做什麼遊戲之前，先建立可比較的座標。`game_genres.md` 依「核心玩法」列出十大類型與其子類型，並在末節補上`分類維度 (Classification Dimensions)`——平台、人數、視角、付費模式。刻意把維度放在類型之後，是為了避免「類型先決」：同一個類型在不同視角與節奏下是完全不同的產品。

`領域流程 (Domain Flow):`

1. 從`分類維度`出發，先定平台、人數、視角與節奏
2. 在十大類型（動作／射擊／RPG／策略／模擬／冒險／解謎／沙盒／恐怖／其他）中挑選核心玩法
3. 取得子類型的英文正名，作為後續系統設計的骨架起點

`核心實體 (Key Entities):` 類型 (Genre)、子類型 (Sub-genre)、分類維度 (Classification Dimension)

`相關檔案 (Related Files):` `game_genres.md`

---

### 活動映射 (Activity Mapping)

把現實世界的日常活動轉換成遊戲機制。`activity_types.md` 列出十大活動類（生理／工作／學習／運動／休閒／社交／家務／移動／文化／團體遊戲），團體遊戲再細分追逐躲藏、解謎推理、探索任務、對抗競技、互動社交五型。末節`設計映射 (Design Mapping)`是這個領域的實際入口——它把「睡眠／飲食」對到角色狀態與日夜循環、「躲貓貓」對到潛行與偵測系統、「密室逃脫」對到謎題機關。

`領域流程 (Domain Flow):`

1. 在十大活動類中找到想改編的現實活動
2. 進入末節`設計映射`表，取得對應的遊戲機制與章節編號
3. 帶著機制名稱轉往 `game-architect` 的 `mechanisms/` 做參數與公式設計

`核心實體 (Key Entities):` 活動類 (Activity Category)、團體遊戲五型 (Group Game Types)、設計映射 (Design Mapping)

`相關檔案 (Related Files):` `activity_types.md`

---

### 角色取材 (Occupation and Role Sourcing)

填充遊戲世界的「人」。`occupations_roles.md` 分兩部：第一部是八大職業域（醫療／教育／科技／商金／公共／服務／勞技／文創），描述「以什麼維生」；第二部是社會角色（家庭／社群／情境），描述「在關係與場合中的身分」。兩者是配對使用的——職業給 NPC 功能定位，社會角色給關係網與劇情鉤子；同一個 NPC 依「時間 + 地點 + 對象」切換身分。

`領域流程 (Domain Flow):`

1. 從八大職業域挑出 NPC 的維生方式，取得功能定位
2. 從家庭／社群／情境三類社會角色補上關係網
3. 依末節`設計映射`轉為 NPC 設定、好感度系統、對話分支或任務發派者

`核心實體 (Key Entities):` 職業 (Occupation)、社會角色 (Social Role)、情境角色 (Situational Role)

`相關檔案 (Related Files):` `occupations_roles.md`

---

## 領域關聯 (Domain Relationships)

三個領域的輸出會匯流成同一份立項描述：`類型選型`決定產品骨架，`活動映射`決定核心玩法迴圈，`角色取材`決定世界的人口組成。後兩者共用同一種輸出格式——末節的`設計映射`表，因此可以並行取材再合併。

映射表引用 `game-architect` 的 `guideline.md` 章節編號（如 `經濟系統` 八、`角色成長` 3.2）作為下游入口，但不重複其內容；數值與參數設計一律轉往 `game-architect` 的 `mechanisms/`。`game-architect` 的機制檔只引用本目錄的分類作為取材來源。

## 使用方式 (Usage)

直接閱讀三份總覽；每份的`設計映射`或`分類維度`末節是實際入口，不必從頭讀。
