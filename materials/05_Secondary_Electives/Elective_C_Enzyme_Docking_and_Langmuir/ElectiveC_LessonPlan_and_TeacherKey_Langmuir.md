# Elective C Teacher Lesson Plan, Answer Key & Rubric
## 選修 C 教師總教案、標準答案與評核準則（PETase 與 Langmuir 表面動力學）

**Duration / 建議課時：** 80 min (Double Period) · **Curriculum Alignment / 課程對接：** HKDSE Chemistry (Reaction Kinetics & Catalysis) + Biology (Enzymes) + iGEM Bioremediation Track

---

## 1. Pacing Guide (80-Minute Classroom Plan)
| Time | Phase | Teacher Facilitation |
| :---: | :--- | :--- |
| 0–15 min | **Hook & PRIMM Predict** | Contrast soluble substrate (Michaelis–Menten, enzyme limiting) vs. insoluble PET plastic (Langmuir, **surface area limiting**). |
| 15–40 min | **Colab Run & Modify** | Students run `ElectiveC_Langmuir_Kinetics` in Colab, fit `Vmax` & `KL`, and test what happens if plastic is ground into smaller microplastics (higher surface area → higher $V_{\max}$). |
| 40–65 min | **Broken-Model Debugging** | Pairs critique the flawed junior team report in Part 3 (surface saturation ceiling + docking vs. in-vivo/seawater reality). |
| 65–80 min | **Debrief & Wet-Lab Handoff** | Discuss how Dry Lab recommends *pre-shredding/increasing surface area* or *improving $k_{\text{cat}}$* rather than wasting money over-expressing `[E]` above $5 \times (1/K_L)$. |

---

## 2. Official Answer Key (標準答案)
- **Part 1 (Prediction):**
  1. Solid PET is insoluble; PETase must physically adsorb onto a finite number of surface ester bonds. Once the plastic surface is crowded with enzyme molecules, excess enzyme in solution cannot bind—this is **inverse/heterogeneous Langmuir kinetics** (substrate surface is limiting, not enzyme!).
  2. Rate will **saturate** (approaching $V_{\max}$), NOT double.
- **Part 2 (Expected Colab Fit Benchmarks):**
  - $V_{\max} \approx 20.5\text{ }\mu\text{M TPA / h}$
  - $K_L \approx 0.0124\text{ nM}^{-1}$ → Half-saturation concentration $1/K_L \approx 80.5\text{ nM}$
- **Part 3 (Broken-Model Debugging):**
  1. **Saturation fallacy:** At `1000 nM` ($\gg 80.5\text{ nM}$), surface coverage $\theta = \frac{K_L[E]}{1+K_L[E]} > 92\%$. Increasing `[E]` 10× only raises rate from ~18.6 to ~20.3 $\mu$M/h (<10% gain, NOT 10×!).
  2. **Overclaiming from docking & $R^2$:** Static docking (`-9.2 kcal/mol`) ignores enzyme conformational dynamics, salinity, pH, biofilm fouling, and temperature in real seawater; nonlinear $R^2$ alone does not validate out-of-sample seawater performance.

---

## 3. Assessment Rubric (10 Points)
- **Physical Mechanism Distinction (3 pts):** Accurately distinguishes homogeneous Michaelis–Menten vs. heterogeneous Langmuir surface saturation.
- **Quantitative Colab Fit & Units (4 pts):** Correct `Vmax`, `KL`, and `1/KL` with units.
- **Critical Debugging & Honest Limitations (3 pts):** Identifies both the saturation ceiling and seawater/docking generalization gap.
