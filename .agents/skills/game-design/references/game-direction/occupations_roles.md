# 👥 職業與社會角色總覽 (Occupations & Social Roles Overview)

涵蓋現實日常生活的`職業 (Occupation)` 與`社會角色 (Social Role)`。職業描述「以什麼維生」，社會角色描述「在關係與場合中的身分」。可作為遊戲 NPC 設定、生活模擬玩法 (Life Sim)、劇情人物設計的參考。

```mermaid
flowchart TD
    P["人 Person"] -->|"以何維生"| O["職業 Occupation"]
    P -->|"在關係中的身分"| R["社會角色 Social Role"]
    O -->|"行業別"| IND["產業分類"]
    R -->|"家庭"| FAM["家庭角色"]
    R -->|"社群"| COM["社群角色"]
    R -->|"場合"| SIT["情境角色"]
```

---

## 第一部 職業 (Occupations)

### 一、醫療健康 (Healthcare)

| 職業 | 英文 |
| --- | --- |
| 醫師 | `Doctor` |
| 護理師 | `Nurse` |
| 藥師 | `Pharmacist` |
| 牙醫 | `Dentist` |
| 物理治療師 | `Physical Therapist` |
| 心理諮商師 | `Counselor` |
| 獸醫 | `Veterinarian` |

### 二、教育研究 (Education & Research)

| 職業 | 英文 |
| --- | --- |
| 教師 | `Teacher` |
| 教授 | `Professor` |
| 研究員 | `Researcher` |
| 補習班老師 | `Tutor` |
| 圖書館員 | `Librarian` |
| 翻譯 | `Translator` |

### 三、科技工程 (Tech & Engineering)

| 職業 | 英文 |
| --- | --- |
| 軟體工程師 | `Software Engineer` |
| 資料科學家 | `Data Scientist` |
| 產品經理 | `Product Manager` |
| 系統管理員 | `System Administrator` |
| 土木工程師 | `Civil Engineer` |
| 電機技師 | `Electrician` |
| 建築師 | `Architect` |

### 四、商業金融 (Business & Finance)

| 職業 | 英文 |
| --- | --- |
| 會計師 | `Accountant` |
| 銀行員 | `Banker` |
| 業務 | `Sales Representative` |
| 行銷 | `Marketer` |
| 創業者 | `Entrepreneur` |
| 投資人 | `Investor` |
| 人資 | `HR Specialist` |

### 五、公共服務 (Public Service)

| 職業 | 英文 |
| --- | --- |
| 警察 | `Police Officer` |
| 消防員 | `Firefighter` |
| 軍人 | `Soldier` |
| 公務員 | `Civil Servant` |
| 法官 | `Judge` |
| 律師 | `Lawyer` |
| 郵差 | `Mail Carrier` |

### 六、服務餐飲 (Service & Hospitality)

| 職業 | 英文 |
| --- | --- |
| 廚師 | `Chef` |
| 服務生 | `Waiter / Waitress` |
| 咖啡師 | `Barista` |
| 店員 | `Shop Clerk` |
| 美髮師 | `Hairdresser` |
| 飯店櫃檯 | `Hotel Receptionist` |
| 導遊 | `Tour Guide` |

### 七、勞動技術 (Labor & Trades)

| 職業 | 英文 |
| --- | --- |
| 農夫 | `Farmer` |
| 漁夫 | `Fisherman` |
| 木工 | `Carpenter` |
| 水電工 | `Plumber` |
| 司機 | `Driver` |
| 物流員 | `Delivery Worker` |
| 清潔員 | `Janitor` |

### 八、文化創意 (Culture & Creative)

| 職業 | 英文 |
| --- | --- |
| 設計師 | `Designer` |
| 作家 | `Writer` |
| 記者 | `Journalist` |
| 攝影師 | `Photographer` |
| 音樂家 | `Musician` |
| 演員 | `Actor` |
| 網紅/實況主 | `Influencer / Streamer` |

---

## 第二部 社會角色 (Social Roles)

社會角色不靠職業定義，而是依「關係」與「場合」決定。同一個人可同時扮演多種角色。

### 九、家庭角色 (Family Roles)

| 角色 | 英文 |
| --- | --- |
| 父親 / 母親 | `Father / Mother` |
| 兒子 / 女兒 | `Son / Daughter` |
| 丈夫 / 妻子 | `Husband / Wife` |
| 祖父母 | `Grandparent` |
| 兄弟姊妹 | `Sibling` |
| 監護人 | `Guardian` |

### 十、社群與人際角色 (Community & Social Roles)

| 角色 | 英文 |
| --- | --- |
| 朋友 | `Friend` |
| 鄰居 | `Neighbor` |
| 同事 | `Colleague` |
| 同學 | `Classmate` |
| 導師 / 前輩 | `Mentor` |
| 志工 | `Volunteer` |
| 社團幹部 | `Club Officer` |

### 十一、情境角色 (Situational Roles)

依當下場合臨時擔任的身分：

| 角色 | 英文 |
| --- | --- |
| 顧客 | `Customer` |
| 乘客 | `Passenger` |
| 病患 | `Patient` |
| 學生 | `Student` |
| 觀眾 | `Audience` |
| 房客 / 房東 | `Tenant / Landlord` |
| 主辦人 | `Host` |
| 公民 / 選民 | `Citizen / Voter` |

---

## 設計映射 (Design Mapping)

職業與社會角色是遊戲世界「人物可信度」的基礎，對應到下列機制（見 `game-architect/guideline.md`）：

| 現實概念 | 對應遊戲機制 |
| --- | --- |
| 職業 (Occupation) | `NPC 設定` (2.5)、`NPC 日程系統` (作息與工作) |
| 家庭/社群角色 | `好感度系統` (Affinity 2.5)、`對話分支` |
| 情境角色 (顧客/乘客) | `交易系統` (8.3)、`任務發派者 (Quest Giver)` |
| 一人多角色 | NPC 行為依「時間 + 地點 + 對象」切換身分 |

> 🍳 日常比喻：職業像一個人的「名片頭銜」，社會角色像他「在不同群組裡的稱呼」——同一個人，在公司是「工程師」，回家是「爸爸」，去餐廳是「顧客」，投票時是「公民」。一個會自動切換身分的 NPC，會讓遊戲世界感覺活了起來。
