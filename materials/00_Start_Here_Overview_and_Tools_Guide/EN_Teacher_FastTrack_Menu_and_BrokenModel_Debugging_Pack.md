# Teacher Fast-Track Menu, Scientific Precision Notes & Broken-Model Debugging Pack (EN)

> **Prepared from Multidisciplinary Audit:** Synthesizes insights from an Education Scholar, Mathematics Educator, and Synthetic Biologist to help busy Hong Kong STEM teachers pick the right pacing track and assess genuine modeling transfer beyond "cookbook Colab runs."

---

## 1. Teacher Fast-Track Implementation Menu (By Available Class Time)

| Available Time | Recommended Track | Essential Files & Simulator Missions | Student Deliverable |
| :---: | :--- | :--- | :--- |
| **2 Hours (Workshop)** | **STEAM Taster** | Primary: `01_Primary/70min_Workshop_Baseline` + Sim M2/M5<br>Secondary: `00_Start_Here` + `Unit04` + Sim Misconception Check & M2 | Understand Dry vs. Wet Lab and engineer a high-SNR Hill switch plot. |
| **6 Hours (Mini-Course)** | **Core 6-Unit Spine** | `Unit01` → `Unit03` (ODE) → `Unit04` (Hill) → `Unit06` (Stochastic) → `Unit09` (96-Well Fit) → `Unit11` (Tornado) + Sim M1/M2/M4/M6/M7 | Complete the 5 core `HK_LeadSense` figures covering ODE, fitting & sensitivity. |
| **12 Hours (Full Term)** | **Complete 12 Units + Elective** | Full `Unit01`–`Unit12` + `Final_Portfolio_Template` + Elective A/B/C + All 8 Simulator v2.1 Missions | Competition-ready iGEM Wiki Model portfolio with honest limitations. |

---

## 2. Five Scientific & Mathematical Precision Notes (S4–S6 & iGEM Teams)

1. **Natural PbrR Is a Homodimer (`Unit04` / `Unit09`):** *Cupriavidus metallidurans* PbrR is a MerR-family **homodimer** ($n \approx 2$). While "4 proteins holding hands" is a great P5–P6 analogy, S4–S6 students must know that Hill $n$ is a **phenomenological cooperativity index**—reaching $n \approx 3$–$4$ in real wet labs typically requires **transcriptional cascades or decoy sequestration sites**.
2. **Limit of Detection (LOD) in the 96-Well CSV (`Unit08` / `Unit09`):** In `HK_LeadSense_WetLab_96Well_RawData.csv`, `0.0 ppb` net mean (`129.9 RFU`) is higher than `1.0 ppb` (`94.4 RFU`)! This is a golden analytical chemistry lesson: `1.0 ppb` sits below **$\text{LOD} = \mu_0 + 3\sigma_0$** and is indistinguishable from noise. Pair **Weighted Least Squares (WLS, $1/\sigma^2$)** and residual plots in Simulator v2.1 M6 rather than relying on nonlinear $R^2$ alone.
3. **`0/200` Simulated Cells ≠ iGEM `< 10⁻⁸` Biosafety (`Unit06`):** By the statistical Rule of 3, `0/200` breaches only bounds escape rate `< 1.5%` (95% CI)—six orders of magnitude above the real NIH/iGEM escape-rate standard (`< 10⁻⁸`), which requires multi-layered kill switches and large-scale plating assays.
4. **Equal $\pm 20\%$ OAT vs. Wet-Lab Feasible Range (`Unit11`):** Mathematically, `n` dominates per-percent sensitivity, but in real bioengineering swapping a promoter (`Vmax` $0.2\times$–$5\times$) or RBS/terminator (`a0` $0.3\times$–$3\times$) is vastly easier than re-engineering protein cooperativity `n` ($0.85\times$–$1.15\times$). Toggle both modes in Simulator v2.1 M7 to watch the engineering priority flip!
5. **Bridging P5–P6 Book 1 to Book 2:** Book 1 Ch. 5 uses a linear percentage table for easy primary mental math, whereas Book 2 upgrades $n=1$ to the true hyperbolic saturation curve—mentioning this explicitly prevents student confusion.

---

## 3. Six "Broken-Model Debugging" Transfer Challenges

*(Use as formative quizzes or exams to ensure students truly understand modeling, not just clicking `▶ Run`)*

1. **Unit Trap:** A student writes $P(t) = 20\text{ molecules/min} \times 2\text{ hours} = 40\text{ molecules}$. Spot & fix the error. *(Answer: Mismatched time units; $20 \times 120 = 2400$ molecules.)*
2. **Euler Blow-Up:** With $r = 1.2\text{ /h}, K = 1.6, \Delta t = 2.5\text{ h}$, Forward Euler overshoots $K$ and oscillates wildly. Why? *(Answer: $r\Delta t = 3.0 > 2$ violates Forward Euler stability; shrink $\Delta t$ or use RK4.)*
3. **$K_d$ Inversion Misconception:** A team claims, *"Increasing $K_d$ from `10 nM` to `100 nM` made our biosensor bind lead 10× tighter!"* Correct them. *(Answer: Reversed—larger $K_d$ means 10× weaker binding affinity!)*
4. **Overfitting Trap:** Fitting a 5th-degree polynomial to 4 data points yields $R^2 = 1.0000$ but predicts negative fluorescence at `35 ppb`. Diagnose the flaw. *(Answer: More free parameters than data points = overfitting, plus zero mechanistic constraint.)*
5. **Biosafety Overclaim:** A team runs 100 simulated cells with `0/100` breaches and claims NIH `< 10⁻⁸` compliance on their Wiki. What will judges ask? *(Answer: `0/100` only bounds escape `< 3%`, six orders of magnitude short of `< 10⁻⁸`.)*
6. **Surface Saturation Fallacy:** Raising PETase concentration 10× from `500 nM` to `5000 nM` on solid PET film is expected to cut degradation time by 10×. Critique via Langmuir kinetics. *(Answer: Solid plastic surface binding sites are already saturated; 10× more enzyme wastes cost with negligible rate gain.)*
