# Elective C Student Lab Worksheet: PETase Enzyme Docking & Heterogeneous Langmuir Kinetics
## 選修 C 學生實驗工作紙：PETase 塑膠分解酶對接與非均相 Langmuir 表面動力學

**Target Audience / 適用對象：** Senior Secondary (S4–S6) & iGEM Teams · **Duration / 建議課時：** 80 min  
**Matching Notebooks / 對應 Colab：** `ElectiveC_Langmuir_Kinetics_ZH.ipynb` / `ElectiveC_Langmuir_Kinetics_EN.ipynb`

---

## Part 1: PRIMM Pre-Lab Prediction (實驗前預測)
1. **Why doesn't standard Michaelis–Menten work directly on solid PET microplastics?**  
   為什麼傳統均相 Michaelis–Menten 酵素動力學不能直接套用在「固體 PET 微塑膠」表面？  
   *(Hint / 提示：比較「水溶液中自由擴散的受質」與「固體表面有限的結合位點」)*
2. If you double the PETase enzyme concentration `[E]` from `400 nM` to `800 nM` on a fixed plastic film area, predict whether the degradation rate will double, or saturate. Explain why.

---

## Part 2: Colab Modeling & Parameter Extraction (Colab 實作與參數反推)
Open `ElectiveC_Langmuir_Kinetics_EN.ipynb` (or `_ZH.ipynb`) in Google Colab, run the nonlinear Langmuir surface saturation fit:
$$v([E]) = V_{\max} \cdot \frac{K_L [E]}{1 + K_L [E]}$$

Record your fitted parameters from the HPLC TPA release dataset:
| Parameter / 參數 | Fitted Value / 擬合數值 | Physical Meaning / 物理意義 | Unit / 單位 |
| :--- | :---: | :--- | :---: |
| Maximum Surface Rate $V_{\max}$ | | Saturation rate when PET surface is 100% occupied | $\mu\text{M TPA / h}$ |
| Langmuir Affinity Constant $K_L$ | | Enzyme-to-plastic adsorption affinity | $\text{nM}^{-1}$ |
| Half-Saturation Conc. $1/K_L$ | | `[E]` required to reach $50\%$ of $V_{\max}$ | $\text{nM}$ |

---

## Part 3: Broken-Model Debugging Challenge (模型抓錯遷移挑戰)
A junior iGEM team writes the following report for their PETase project. **Spot 2 scientific/mathematical errors and fix them:**
> *"We measured PET degradation at `[E] = 1000 nM` and got `18.6 µM/h`. Since enzymes are catalysts, adding `10,000 nM` PETase will speed up plastic degradation by 10× to `186 µM/h`. Also, our docking score was `-9.2 kcal/mol` and our nonlinear $R^2 = 0.992$, which proves our enzyme works in real seawater."*

1. **Error #1 (Surface Saturation Physics):** ________________________________________________
2. **Error #2 (Docking & Nonlinear $R^2$ / Seawater Gap):** ________________________________________________
