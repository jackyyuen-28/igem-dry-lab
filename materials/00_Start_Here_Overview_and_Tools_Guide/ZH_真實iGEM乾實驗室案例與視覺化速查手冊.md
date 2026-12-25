# 真實 iGEM 乾實驗室金獎案例與視覺化模型決策手冊（中文版）
## Real-World iGEM Dry Lab Case Studies & Visual Model-Selection Atlas (ZH)

> **核心目標：** 透過 5 個真實世界與 iGEM 國際賽道經典案例＋視覺化模型決策圖，讓學生看懂「課本裡的公式在真實科研與比賽中如何改變濕實驗設計」。

---

## 一、乾實驗室「6 大核心模型」一秒選型決策圖

![圖 9：iGEM 乾實驗室公式與模型選型視覺決策樹](../08_Educational_Research_Report/figures/fig9_drylab_equation_visual_cheatsheet.svg)

---

## 二、五大真實世界／iGEM 經典案例拆解

| 案例編號 | 真實專案／科學里程碑 | 使用的 Dry Lab 數學模型 | 如何指導濕實驗（關鍵工程決策） | 對應本課程單元 |
| :---: | :--- | :--- | :--- | :---: |
| **案例 1** | **HK-LeadSense（香港食水重金屬鉛偵探菌）**<br>參考 *C. metallidurans* PbrR 感測系統 | Hill 協同開關 + 96 孔板 LOD/WLS 擬合 + 可行域龍捲風 | 發現 `1 ppb` 低於 LOD；確認 `Vmax`（換啟動子）與 `a0`（降漏光）為實戰最快優化槓桿 | `Unit04, 08, 09, 11` & M2, M6, M7 |
| **案例 2** | **Gardner 等人 (2000) *Nature* 基因雙穩態切換開關**<br>（合成生物學開山經典，*E. coli*） | 雙變量互相抑制耦合 ODE（$\alpha_1, \alpha_2, n \ge 2$） | 數學證明必須協同數 $n \ge 2$ 且啟動子強度平衡才出現雙穩態記憶，避免盲目拼裝質粒 | `Unit05` & M3 |
| **案例 3** | **CUHK-HongKong-SBS PSOKRATES（中大生醫學院 iGEM 金獎案例）**<br>可溶性微針經皮給藥治療銀屑病 | 兩室藥物動力學 ODE（微針釋放 $k_{\text{rel}}$ → 真皮 $C_d$ → 血漿 $C_p$） | 預測緩釋 PLGA（$0.12\text{ /h}$）比快釋 HA（$0.80\text{ /h}$）維持有效治療窗時間更長且全身毒性更低 | `Elective B` & `Ref_Vol3` & M8 |
| **案例 4** | **iGEM 海洋微塑膠生物修復賽道（PETase / Fast-PETase）**<br>（參考 Austin et al., 2018 *PNAS*） | 非均相 Langmuir 表面飽和動力學 $v = V_{\max}\frac{K_L[E]}{1+K_L[E]}$ | 證明固體塑膠表面位點飽和後，盲目增加 10 倍酵素濃度幾乎無效，應改為提高比表面積或改良 $k_{\text{cat}}$ | `Elective C` |
| **案例 5** | **iGEM 生物安全自殺開關（Deadman / Passcode Kill-Switch）**<br>（參考 Chan et al., 2016 *Nat. Chem. Biol.*） | Gillespie 隨機模擬（SSA）＋統計逃逸率檢定 | 揭示低拷貝數阻遏蛋白的隨機歸零風險，並指出單一鎖不足以達到 NIH `< 10⁻⁸` 標準，需多層正交鎖 | `Unit06` & M4 |

---

## 三、三階段學習路線視覺總覽

![圖 8：三大學齡段（高小 P5／高中 S4／大一）自學與課堂路線圖](../08_Educational_Research_Report/figures/fig8_age_tier_learning_pathway_infographic.svg)
