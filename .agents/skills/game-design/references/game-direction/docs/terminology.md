# 遊戲發展方向研究 — 術語表 (Terminology)

本檔是本目錄`術語的單一定義來源 (single source of truth)`。README.md、AGENTS.md、
三份總覽與 commit message 一律引用此處用詞；同一概念不得有第二種說法。

## 類型選型 (Genre Selection)

| 術語 (Term) | 英文 (English) | 定義 (Definition) | 出處 (Source) |
| ----------- | -------------- | ----------------- | ------------- |
| 類型 | Genre | 依「核心玩法」對遊戲的一級分類；決定後續系統骨架 | `game_genres.md` 前言 |
| 子類型 | Sub-genre | 類型底下的具體玩法變體，如 `Platformer`、`Battle Royale` | `game_genres.md` 各章表格 |
| 分類維度 | Classification Dimension | 與類型正交的描述軸：平台、人數、視角、付費模式 | `game_genres.md` §補充：分類維度 |
| 類型先決 | Genre-First Fallacy | 先選類型才想視角與節奏的錯誤順序；本目錄明確反對 | `game-design` skill §常見錯誤 |

## 活動映射 (Activity Mapping)

| 術語 (Term) | 英文 (English) | 定義 (Definition) | 出處 (Source) |
| ----------- | -------------- | ----------------- | ------------- |
| 活動類 | Activity Category | 現實日常活動的一級分類，共十類 | `activity_types.md` 各章 |
| 團體遊戲 | Group Games | 第十類活動，再分五型的特殊分類 | `activity_types.md` §十、團體遊戲類 |
| 設計映射 | Design Mapping | 現實分類轉遊戲機制的對照表；每份總覽的實際入口 | `activity_types.md` §設計映射, `occupations_roles.md` §設計映射 |
| 生活模擬 | Life Sim | 把現實日常活動數值化的遊戲型態；本目錄映射表的主要適用對象 | `activity_types.md` §設計映射 |
| 日常比喻 | Everyday Analogy | 每個設計映射表後以 🍳 起頭的生活化說明段 | `activity_types.md`, `occupations_roles.md` 末段 |

## 角色取材 (Occupation and Role Sourcing)

| 術語 (Term) | 英文 (English) | 定義 (Definition) | 出處 (Source) |
| ----------- | -------------- | ----------------- | ------------- |
| 職業 | Occupation | 描述「以什麼維生」的身分；給 NPC 功能定位 | `occupations_roles.md` §第一部 職業 |
| 社會角色 | Social Role | 描述「在關係與場合中的身分」；給關係網與劇情鉤子 | `occupations_roles.md` §第二部 社會角色 |
| 家庭角色 | Family Roles | 社會角色的第一類，以親屬關係定義 | `occupations_roles.md` §九、家庭角色 |
| 社群角色 | Community & Social Roles | 社會角色的第二類，以社群位置定義 | `occupations_roles.md` §十、社群與人際角色 |
| 情境角色 | Situational Roles | 社會角色的第三類，依場合臨時成立（顧客、乘客） | `occupations_roles.md` §十一、情境角色 |
| 一人多角色 | Multi-Role Person | 同一 NPC 依「時間 + 地點 + 對象」切換身分的設計 | `occupations_roles.md` §設計映射 |

## 分類清單 (Category Enumerations)

| 分類軸 | 成員 | 出處 |
| ------ | ---- | ---- |
| 十大類型 | 動作 / 射擊 / RPG / 策略 / 模擬 / 冒險 / 解謎 / 沙盒與開放世界 / 恐怖 / 其他玩法導向 | `game_genres.md` §一 ~ §十 |
| 十大活動類 | 生理基本 / 工作生產 / 學習成長 / 運動健身 / 休閒娛樂 / 社交人際 / 家務生活 / 移動旅行 / 文化藝文 / 團體遊戲 | `activity_types.md` §一 ~ §十 |
| 團體遊戲五型 | 追逐躲藏 / 解謎推理 / 探索任務 / 對抗競技 / 互動社交 | `activity_types.md` §10.1 ~ §10.5 |
| 八大職業域 | 醫療健康 / 教育研究 / 科技工程 / 商業金融 / 公共服務 / 服務餐飲 / 勞動技術 / 文化創意 | `occupations_roles.md` §一 ~ §八 |
| 分類維度 | 平台 (Platform) / 人數 (Players) / 視角 (Perspective) / 付費 (Business Model) | `game_genres.md` §補充：分類維度 |

## 外部引用 (External References)

| 術語 (Term) | 指向 | 說明 | 出處 |
| ----------- | ---- | ---- | ---- |
| `game-architect/guideline.md` | 通用基礎大綱 | 三份總覽引用其章節編號作為下游入口 | `activity_types.md` §設計映射 |
| `mechanisms/` | `game-architect` 的機制指南目錄 | 數值與參數設計的去處；本目錄不做 | `README.md` §領域關聯 |

## 縮寫 (Abbreviations)

| 縮寫 | 全稱 | 說明 |
| ---- | ---- | ---- |
| RPG | Role-Playing Game | 角色扮演類，`game_genres.md` §三 |
| FPS / TPS | First / Third Person Shooter | 射擊類的視角子類型 |
| NPC | Non-Player Character | 職業與社會角色的套用對象 |
| POI | Point of Interest | 興趣點；設計映射表中對應密室逃脫與大地遊戲 |

> 待補 (To be extended)：各章子類型的英文正名數量眾多（十大類型合計逾六十項），
> 本表只收領域層級名詞；個別子類型以總覽表格為準，不在此重複。
