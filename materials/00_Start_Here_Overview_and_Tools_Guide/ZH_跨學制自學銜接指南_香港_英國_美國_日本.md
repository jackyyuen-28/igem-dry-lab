# 跨學制自學銜接指南：香港（現制＆2029新制）・英國・美國・日本
## Cross-System Self-Study Knowledge-Gap Bridge Guide (ZH)

> **使用對象：** 本指南優先對接香港小學（P5–P6）、中學（S4–S6 現制及 2029 新制 DSE）與大學一年級學生，同時為**英國（KS2/GCSE/A-Level）**、**美國（NGSS/AP）**與**日本（MEXT 學習指導要領）**的同齡自學生提供精準的「知識斷層診斷」與「5 分鐘前置補課」，確保全球學生都能無痛通關！

---

## 一、三大學齡段「居家自學黃金順序」（免老師也能 10/10 掌握）

| 學習階段 | 建議閱讀與實作順序（依序打勾） | 搭配模擬器 v2.2 任務 | 預期學習時長 |
| :--- | :--- | :--- | :---: |
| **🧒 高小（10–12 歲）**<br>HK P5–P6 / UK Y5–6 / US G5 / JP 小5–6 | ① `P5P6_Junior_BioEngineer_Textbook`（故事建立全景）<br>② `Lesson01`–`Lesson06` 檔案頁（邊做邊畫）<br>③ `P5P6_iGEM_Math_Modeling_1_Textbook`（小學數學過橋）<br>④ `P5P6_iGEM_Math_Modeling_2_Textbook`（進階挑戰） | 切換至 **🧒 高小探究** 模式<br>優先通關 ⭐ `M1, M2, M4, M5` | 6–10 小時 |
| **🧑‍🔬 高中（15–18 歲）**<br>HK S4–S6 / UK Y10–12 / US G10–12 / JP 高1–3 | ① `00_Start_Here`（3 步 Colab 入門卡）<br>② 模擬器 **🧠 5 題迷思前測**<br>③ `Unit01`–`Unit12`（投影片 → 課本 → Colab＋手寫 `Transfer Challenge` → 工作紙）<br>④ `S5S6_iGEM_Math_Modeling_Textbook` 總整理 | 切換至 **🧑‍🔬 高中建模** 模式<br>通關全部 `M1`–`M8`（含 M6 LOD/WLS 與 M7 雙視角） | 12–18 小時 |
| **🎓 大一生醫／iGEM 隊伍**<br>Year 1 Bio/Med/BME | ① 快速通關模擬器 **🧠 迷思前測**＋M6 匯入自家 CSV 實測<br>② `Unit05, 06, 07, 09, 11`（含遷移題）<br>③ `05_Secondary_Electives`（選修 A FBA、B 微針 PK/PD、C Langmuir）<br>④ `06_Teacher_and_Advanced_Reference_Library` 三冊寶典 | 全 8 任務速通 + **M6 自訂 CSV 上傳擬合工具** | 10–15 小時 |

---

## 二、各地學制「知識斷層診斷」與 5 分鐘前置補課

### 1. 🇭🇰 香港學生（優先對接：現制 ＆ 2029/30 新制 DSE）
- **優勢：** 小五簡易代數與小六速率／平均數直接對接 P5–P6 教材；高中選修 M1/M2 與 2029 新制科學科「AI 與數碼工具專章」及「跨學科科學連結」高度契合。
- **常見斷層與補救：**
  - **S4 未學微積分／自然對數 `ln`：** 直接使用 `Unit03` 的「浴缸斜率歐拉法」($N_{\text{new}} = N_{\text{old}} + \text{slope} \cdot \Delta t$)；看到 `ln(2)/δ` 時只需記住「`ln(2) ≈ 0.693` 是計算半衰期的固定常數」。
  - **沒修 ICT 零 Python 基礎：** 務必先跑完 `Unit02_Python_and_ErrorRescue` 的 5 大報錯急救法，不要跳過！

### 2. 🇬🇧 英國學生（UK KS2 Year 5 / GCSE Year 10 / A-Level）
- **KS2 Year 5（10 歲）斷層：** 英國 KS2 在 **Year 6 才教簡易代數 `x`**，而 **速率 `Speed = Distance / Time` 要到 KS3** 才學！
  - **⚡ 5 分鐘熱身補課：** ① 把 `x` 想成「神秘數字盒 □」：如果 1 盒裝 10 粒朱古力，`x` 盒就是 `10 × x`；② 「速率」就是「每分鐘增加多少」：每分鐘做 15 個蛋白，4 分鐘就是 `15 × 4 = 60` 個！
- **GCSE Year 10（15 歲）斷層：** GCSE Mathematics 不教微積分（Differentiation）與自然對數 `ln`，GCSE Triple Biology 較偏重定性描述。
  - **⚡ 補救指引：** 學習 `Unit03`–`Unit06` 時，將 $dP/dt$ 視為 GCSE 學過的 **Gradient of a Tangent（切線斜率）**，即可無縫銜接所有 ODE 與曲線擬合！

### 3. 🇺🇸 美國學生（US NGSS Grade 5 / High School & AP Bio / Undergrad）
- **Grade 5（10 歲）斷層：** 美國小學數學（CCSSM Grade 5）重視分數與座標平面，但較少接觸工程閾值開關。建議從 `P5P6_Junior_BioEngineer_Textbook_EN`（故事化）切入，再讀 `Math_Modeling_1`。
- **High School / AP Biology（15–17 歲）優勢與斷層：** AP Biology 已要求計算標準誤（SEM）、卡方檢定（Chi-Square）與 Logistic 族群增長 $dN/dt = r_{\max} N (K-N)/K$，與本課程 `Unit03, 08, 09` **高度無縫銜接**！唯美國高中生若未修 AP Computer Science Principles，建議搭配 `Unit02` Python 急救課。

### 4. 🇯🇵 日本學生（MEXT 小5 / 高1 生物基礎・數I・情報I / 大1）
- **小5（10 歲）斷層：** 日本小5算數已學「單位量あたりの大きさ（速率基礎）」與「百分率（割合）」，非常適合直接切入 `Math_Modeling_1`；只需注意小5尚未正式學用文字 `x` 代表未知數（小6「文字と式」才學）。
- **高中（高1–高3）巨大優勢：** 日本 2022 年起全面實施高中必修 **「情報I（Jōhō I）」**，所有日本高中生都學過 Python／演算法與數據分析，且「數學I」必修「數據分析（分散・標準偏差・相關係數）」，因此在 `Unit02, 08, 09` 進度極快！
- **常見斷層：** 日本「生物基礎」較少涉及物理化學的動力學微分方程（數III才學微積分），建議高1–高2學生把 `Unit03` 歐拉法與「情報I」的 `for` 迴圈數值模擬直接連結！
