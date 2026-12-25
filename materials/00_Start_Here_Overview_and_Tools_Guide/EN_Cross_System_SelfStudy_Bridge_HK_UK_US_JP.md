# Cross-System Self-Study Knowledge-Gap Bridge Guide: Hong Kong (Current & 2029+ DSE) · UK · US · Japan

> **Purpose:** Prioritized for Hong Kong Primary (P5–P6), Secondary (S4–S6 Current & 2029+ New DSE), and Year 1 University learners, while diagnosing exact curriculum knowledge gaps and providing **5-minute warm-up primers** for peers in the **UK (KS2/GCSE/A-Level)**, **US (NGSS/AP)**, and **Japan (MEXT Courses of Study)**.

---

## 1. Golden Self-Study Sequence by Age Tier (Zero-Teacher Home Study)

| Learner Tier | Recommended Sequential Order | Matching Simulator v2.2 Missions | Est. Study Time |
| :--- | :--- | :--- | :---: |
| **🧒 Upper Primary (Ages 10–12)**<br>HK P5–P6 / UK Y5–6 / US G5 / JP G5–6 | ① `P5P6_Junior_BioEngineer_Textbook_EN` (Story & Big Picture)<br>② `Lesson01`–`Lesson06` Portfolio Pages<br>③ `P5P6_iGEM_Math_Modeling_1_Textbook_EN` (Math Bridge)<br>④ `P5P6_iGEM_Math_Modeling_2_Textbook_EN` (Full Modeling) | Switch to **🧒 P5–P6 Mode**<br>Complete ⭐ `M1, M2, M4, M5` | 6–10 hrs |
| **🧑‍🔬 Secondary (Ages 15–18)**<br>HK S4–S6 / UK Y10–12 / US G10–12 / JP HS | ① `00_Start_Here` (3-Step Colab Card)<br>② Simulator **🧠 5-Question Misconception Pre-Test**<br>③ `Unit01`–`Unit12` (Slides → Textbook → Colab + `# YOUR CODE HERE` Challenge → Worksheet)<br>④ `S5S6_iGEM_Math_Modeling_Textbook_EN` | Switch to **🧑‍🔬 S4–S6 Mode**<br>Clear all `M1`–`M8` (incl. M6 LOD/WLS & M7 Feasible Tornado) | 12–18 hrs |
| **🎓 Year 1 Bio/Med & iGEM Teams**<br>Ages 18–20 | ① Simulator **🧠 Pre-Test** + Upload your own CSV in M6<br>② `Unit05, 06, 07, 09, 11` (with Transfer Challenges)<br>③ `05_Secondary_Electives` (FBA, Microneedle PK/PD, Langmuir)<br>④ `06_Teacher_and_Advanced_Reference_Library` (3 Volumes) | Speed-run M1–M8 + **M6 Custom CSV Analyzer** | 10–15 hrs |

---

## 2. System-by-System Knowledge-Gap Diagnosis & 5-Minute Primers

### 1. 🇭🇰 Hong Kong (Priority Track: Current HKDSE & 2029+ New DSE)
- **Strengths:** HK P5 Simple Algebra & P6 Rates/Averages align 1:1 with the Primary books; HKDSE M1/M2 and the **2029+ New Senior Secondary Science AI & Cross-Disciplinary chapters** align directly with our Colab + AI 3D + Modeling workflow.
- **Bridge Tips:**
  - **S4 learners without Calculus / `ln`:** Treat ODEs via Unit 03's Euler slope rule ($N_{\text{new}} = N_{\text{old}} + \text{slope} \cdot \Delta t$), and treat $\ln(2) \approx 0.693$ simply as the universal half-life constant.
  - **Non-ICT students:** Complete `Unit02_Python_and_ErrorRescue_EN.ipynb` first so Python tracebacks never intimidate you.

### 2. 🇬🇧 United Kingdom (UK KS2 Year 5 / KS4 GCSE Year 10 / A-Level)
- **KS2 Year 5 (Age 10) Gap:** England's KS2 introduces simple algebra (`x`) in **Year 6** and `Speed = Distance / Time` in **KS3**!
  - **⚡ 5-Minute UK Year 5 Primer:** (1) Think of `x` as a mystery box `□`: if 1 box holds 10 sweets, `x` boxes hold `10 × x`. (2) "Rate" just means "amount added per minute": `+15 proteins/min` for `4 min` = `15 × 4 = 60` proteins!
- **KS4 GCSE Year 10 (Age 15) Gap:** GCSE Mathematics does not cover calculus or natural logs (`ln`), and GCSE Triple Biology is primarily qualitative.
  - **⚡ Bridge Tip:** Connect $dP/dt$ directly to the **Gradient of a Tangent** already taught in Higher-Tier GCSE Maths—every ODE in Units 03–06 immediately clicks!

### 3. 🇺🇸 United States (NGSS Grade 5 / High School & AP Biology)
- **Grade 5 (Age 10):** CCSSM Grade 5 covers coordinate planes and fractions strongly; start with `P5P6_Junior_BioEngineer_Textbook_EN` before `Math_Modeling_1`.
- **High School / AP Biology (Ages 15–17):** AP Biology already teaches Logistic growth $dN/dt = r_{\max} N (K-N)/K$, standard error of the mean (SEM), and experimental controls—making Units 03, 08, and 09 seamless! Pair with `Unit02` if new to Python.

### 4. 🇯🇵 Japan (MEXT Elementary G5 / High School 情報I・生物基礎・数I / Univ Y1)
- **Grade 5 (小5):** Japanese G5 math already covers *per-unit quantities (単位量あたりの大きさ)* and *percentages (割合)*—only letter variables `x` wait until G6 (*文字と式*).
- **High School Advantage:** Japan's compulsory **Information I (情報I)** teaches every high school student Python/algorithms and data literacy, while **Math I** teaches variance/SD/correlation—making Units 02, 08, and 09 effortless! Connect Unit 03 Euler ODEs directly to 情報I `for`-loop numerical simulations before taking Math III calculus.
