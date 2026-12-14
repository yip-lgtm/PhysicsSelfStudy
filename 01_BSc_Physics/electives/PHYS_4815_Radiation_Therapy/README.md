# PHYS 4815 — Radiation Therapy Physics 放射治療物理

> **HKUST PHYS 4815 Radiation Therapy | BSc Physics elective**
> Dosimetry, treatment planning, imaging, radiobiology, quality assurance
> 劑量學、治療計劃、影像、放射生物學與質量保證
> **Bilingual deep-study file · 中英對照深度自學檔案**

放射治療物理是物理學直接承擔人命的分支：劑量算錯百分之幾，腫瘤控制率與正常組織併發症便同時移動。醫學物理師的工作，是把加速器產生的兆伏光子／電子／質子束，經劑量測量、治療計劃系統計算、影像引導與質量保證，精確送到腫瘤，同時避開危及器官。原文模板只有泛泛口號，本重寫回到實質內容：吸收劑量、百分深度劑量、線性二次模型、IMRT／VMAT、質子 Bragg 峰與 QA 文化。所有數值為教學量級，臨床決策須遵從專業指引與醫生判斷。

Radiation therapy physics is the branch of physics that directly bears responsibility for human life: if the dose is calculated wrong by a few percent, the tumour control rate and normal-tissue complications move at the same time. The medical physicist's work is to take the megavoltage photon, electron and proton beams produced by an accelerator and, through dose measurement, treatment-planning-system calculation, image guidance and quality assurance, deliver them precisely to the tumour while avoiding organs at risk. The original template contained only generic slogans; this rewrite returns to substantive content: absorbed dose, percentage depth dose, the linear-quadratic model, IMRT/VMAT, the proton Bragg peak and QA culture. All values are of teaching magnitude, and clinical decisions must follow professional guidelines and physicians' judgement.

---

## Bilingual Concept Table 雙語概念表

| English | 中文 | Meaning 意義 |
|---|---|---|
| Absorbed dose | 吸收劑量 | Energy per unit mass, gray (Gy=J/kg) 單位質量能量 |
| Kerma | 比釋動能 | Kinetic energy released per mass 單位質量釋放動能 |
| Percentage depth dose | 百分深度劑量 | Dose vs depth relative to max 劑量隨深度相對值 |
| Build-up region | 建成區 | Surface dose rises to max 表面劑量升至最大 |
| Linear accelerator | 直線加速器 | MV photon/electron source 兆伏光子／電子源 |
| Multileaf collimator | 多葉準直器 | Shapes beam 塑造射束形狀 |
| IMRT / VMAT | 調強／容積弧形治療 | Intensity-modulated delivery 調強照射 |
| Treatment planning system | 治療計劃系統 | Dose calculation software 劑量計算軟件 |
| Gross tumour volume | 大體腫瘤體積 | Visible tumour 可見腫瘤 |
| Clinical target volume | 臨床靶體積 | GTV plus microscopic spread 加微觀擴散 |
| Planning target volume | 計劃靶體積 | CTV plus setup margin 加擺位邊界 |
| Organ at risk | 危及器官 | Normal tissue to spare 需保護的正常組織 |
| Dose-volume histogram | 劑量體積直方圖 | Volume receiving at least dose 接受某劑量的體積 |
| Linear-quadratic model | 線性二次模型 | Cell survival vs dose 細胞存活與劑量 |
| BED | 生物等效劑量 | Biologically effective dose 生物等效劑量 |
| Bragg peak | 布拉格峰 | Proton dose maximum 質子劑量峰 |
| Image-guided RT | 影像引導放療 | Daily imaging for setup 每日影像校位 |
| Quality assurance | 質量保證 | Checks ensuring safe delivery 確保安全照射的檢查 |
| Ionisation chamber | 電離室 | Reference dosimeter 參考劑量計 |
| Monte Carlo | 蒙特卡洛 | Stochastic transport simulation 隨機輸運模擬 |

---

## 1. Five Core Mental Models 五個核心心智模型

### Model 1 — Dose is energy per mass, biology is not dose alone 劑量是單位質量能量，生物效應不止於劑量
$$D=\frac{d\bar\varepsilon}{dm},\qquad 1\ \mathrm{Gy}=1\ \mathrm{J/kg} \tag{1}$$
同樣 2 Gy，單次與分次生物效應不同；光子與質子同劑量效應亦可不同（RBE）。物理劑量是起點，生物模型是翻譯器。
The same 2 Gy has different biological effects when given as a single dose versus in fractions; photons and protons at the same dose can also have different effects (RBE). Physical dose is the starting point, and the biological model is the translator.

### Model 2 — Photons attenuate, protons stop 光子衰減，質子停下
兆伏光子深度劑量：建成後近指數衰減，穿出身體；質子在 Bragg 峰釋放最大劑量後幾乎停止，峰後劑量近零。物理決定治療幾何。

For megavoltage photons, the depth dose builds up and then attenuates nearly exponentially, passing out of the body; protons release their maximum dose at the Bragg peak and then almost stop, with dose beyond the peak close to zero. Physics determines the treatment geometry.

$$I(x)=I_0e^{-\mu x} \tag{2}$$
驗算：$\mu=0.05\,\mathrm{cm^{-1}}$（教學量級），$x=10\,\mathrm{cm}$，$I/I_0=e^{-0.5}\approx0.61$ ✓。實際 PDD 含散射與反平方律，不可只用此式臨床計算。

Check: $\mu=0.05\,\mathrm{cm^{-1}}$ (teaching magnitude), $x=10\,\mathrm{cm}$, $I/I_0=e^{-0.5}\approx0.61$ ✓. The actual PDD includes scatter and the inverse-square law, so this formula alone must not be used for clinical calculation.

### Model 3 — Targets are volumes with margins 靶區是帶邊界的體積
GTV $\subset$ CTV $\subset$ PTV（ICRU 報告定義）：邊界補償微觀擴散、器官運動與擺位誤差。邊界太大傷正常組織，太小漏照腫瘤——影像引導（IGRT）縮小邊界。
GTV $\subset$ CTV $\subset$ PTV (as defined in the ICRU reports): the margins compensate for microscopic spread, organ motion and setup error. Margins that are too large harm normal tissue, while margins that are too small miss the tumour — image guidance (IGRT) shrinks the margins.

### Model 4 — Fractionation exploits repair differences 分次照射利用修復差異
腫瘤與晚反應正常組織修復能力不同（$\alpha/\beta$ 比），分次可拉開治療比。線性二次模型量化此事（見 Deep Dive 3）。
Tumours and late-responding normal tissues differ in repair capacity (the $\alpha/\beta$ ratio), so fractionation can widen the therapeutic ratio. The linear-quadratic model quantifies this (see Deep Dive 3).

### Model 5 — QA is a safety culture, not paperwork 質量保證是安全文化
獨立劑量核查、機器 QA、計劃 QA、病人身份與部位核對，層層防線。歷史事故（如 Therac-25, 1980s）教訓：軟件與流程失效可致命，防線須獨立。
Independent dose checking, machine QA, plan QA, and checking patient identity and treatment site form layer upon layer of defence. The lesson of historical accidents (such as Therac-25, 1980s) is that software and process failures can be fatal, and the defences must be independent.

```mermaid
mindmap
  root((Radiation Therapy 放射治療))
    Dosimetry 劑量學
      Ion chamber 電離室
      PDD 百分深度劑量
    Planning 計劃
      GTV CTV PTV
      DVH 劑量體積圖
      IMRT VMAT
    Delivery 照射
      Linac 加速器
      Protons 質子
      IGRT 影像引導
    Biology 生物學
      LQ model 線性二次
      BED 生物等效
    QA 質量保證
      Machine QA 機器
      Plan QA 計劃
```

---

## 2. Three Fundamental Disagreements 三個根本分歧

### Disagreement 1 — Photons vs protons 光子 vs 質子
- **Proton 最強論點：** Bragg 峰使 integral dose 大幅降低，兒童與長生存期病人次發癌風險更低；峰後無出口劑量。
  **Strongest proton argument:** The Bragg peak greatly reduces integral dose, and children and long-surviving patients have a lower risk of second cancers; there is no exit dose beyond the peak.
- **Photon 最強論點：** 成本低、普及、IMRT 已高度適形；質子射程不確定度（約 3.5% 量級）與 RBE 變化抵消部分優勢，隨機試驗證據仍在累積。
  **Strongest photon argument:** Cost is low, availability is widespread, and IMRT is already highly conformal; proton range uncertainty (of the order of 3.5%) and RBE variation offset part of the advantage, and randomised-trial evidence is still accumulating.
- **Synthesis：** 適應症選擇：兒童、顱底、再照射等最受益；普遍替代光子證據不足。Select by indication, not hype.
  **Synthesis:** Select by indication: children, skull-base cases, re-irradiation and similar cases benefit most; the evidence for universally replacing photons is insufficient.

### Disagreement 2 — Hypofractionation vs conventional fractionation 大分割 vs 常規分割
- **Hypofractionation：** 少次大劑量（如乳癌、攝護腺試驗支持），方便、成本低，LQ 模型預測低 $\alpha/\beta$ 腫瘤受益。
  **Hypofractionation:** Fewer, larger doses (supported, for example, by breast and prostate trials) are convenient and low in cost, and the LQ model predicts benefit for tumours with low $\alpha/\beta$.
- **Conventional：** 長期毒性數據最完整；大分割對晚反應組織風險需謹慎，LQ 在大劑量每分次外推有爭議。
  **Conventional:** Long-term toxicity data are the most complete; the risk of hypofractionation to late-responding tissues requires caution, and LQ extrapolation at large dose per fraction is controversial.
- **Synthesis：** 依病種試驗證據採用，不以模型外推代替臨床數據。Follow trial evidence by disease site.
  **Synthesis:** Adopt it according to trial evidence by disease site, and do not let model extrapolation replace clinical data.

### Disagreement 3 — AI auto-planning vs human planner AI 自動計劃 vs 人工計劃
- **AI：** 速度、一致性、減少計劃者間差異；知識型計劃已臨床使用。
  **AI:** Speed, consistency and reduced variation between planners; knowledge-based planning is already in clinical use.
- **Human：** 罕見解剖、權衡取捨、責任歸屬需人判斷；AI 訓練數據偏差可系統化錯誤。
  **Human:** Rare anatomy, trade-offs and accountability require human judgement; bias in AI training data can systematise errors.
- **Synthesis：** AI 出初稿、人審核修訂、獨立 QA 不變。責任在人，工具在機。AI drafts, humans decide, QA verifies.
  **Synthesis:** AI produces the first draft, humans review and revise it, and independent QA remains unchanged. Responsibility lies with people; the tool lies with the machine.

```mermaid
flowchart TD
    A[Diagnosis 診斷] --> B[Simulation CT 定位掃描]
    B --> C[Contour GTV CTV OAR 勾畫靶區]
    C --> D[Plan optimisation 計劃優化]
    D --> E{DVH constraints met? 滿足限制}
    E -->|No 否| D
    E -->|Yes 是| F[Independent QA 獨立核查]
    F --> G[IGRT delivery 影像引導照射]
```

---

## 3. Ten Deep Questions 十條深度問題

1. 為何兆伏光子表面劑量低（skin sparing）？
   1. Why is the surface dose from megavoltage photons low (skin sparing)?
2. PDD、TMR、TAR 有何區別，何時用哪個？
   2. How do PDD, TMR and TAR differ, and when is each used?
3. 電離室劑量測量如何溯源到初級標準（IAEA TRS-398）？
   3. How is ionisation-chamber dose measurement traced back to primary standards (IAEA TRS-398)?
4. LQ 模型 $\alpha/\beta$ 如何由存活曲線得出？
   4. How is the LQ model's $\alpha/\beta$ obtained from the survival curve?
5. BED 如何比較不同分次方案？
   5. How does BED compare different fractionation regimens?
6. IMRT 逆向計劃的目標函數如何權衡靶區與 OAR？
   6. How does the objective function in IMRT inverse planning balance the target against OARs?
7. 質子射程不確定度來源有哪些？
   7. What are the sources of proton range uncertainty?
8. DVH 的局限：它丟失了什麼空間資訊？
   8. The limitation of the DVH: what spatial information does it lose?
9. 蒙特卡洛劑量計算為何是金標準卻慢？
   9. Why is Monte Carlo dose calculation the gold standard yet slow?
10. QA 防線如何設計才「獨立」？
   10. How must QA defences be designed to be "independent"?

---

## 4. Five Deep Dives 五個深入探討

### Deep Dive 1 — Photon beam dosimetry 光子束劑量學
兆伏光子先產生次級電子，電子前衝沉積劑量，故劑量最大值在皮下數毫米至厘米（建成區，skin sparing）。PDD 定義為深度 $d$ 劑量對最大劑量深度之比（固定源皮距）。電離室參考劑量學依 IAEA TRS-398：水中吸收劑量 $D_{w,Q}=M_QN_{D,w,Q_0}k_{Q,Q_0}$，校準係數溯源初級標準實驗室。

Megavoltage photons first produce secondary electrons, and the electrons surge forward depositing dose, so the dose maximum lies a few millimetres to centimetres below the skin (the build-up region, skin sparing). PDD is defined as the ratio of the dose at depth $d$ to the dose at the depth of maximum dose (at fixed source-to-surface distance). Ionisation-chamber reference dosimetry follows IAEA TRS-398: the absorbed dose to water is $D_{w,Q}=M_QN_{D,w,Q_0}k_{Q,Q_0}$, and the calibration coefficient is traceable to a primary standards laboratory.

$$D_{w,Q}=M_Q\,N_{D,w,Q_0}\,k_{Q,Q_0} \tag{3}$$

### Deep Dive 2 — Treatment planning and DVH 治療計劃與劑量體積直方圖
正向計劃（試錯射束）對逆向計劃（給目標與限制，優化器求強度圖）。DVH 把三維劑量壓成曲線：靶區看 $D_{95}$（95% 體積接受的劑量），OAR 看最大劑量與 $V_{20}$ 等指標。DVH 丟失空間位置，必須連同劑量雲圖審閱。
Forward planning (trial-and-error beams) stands against inverse planning (given objectives and constraints, the optimiser solves for the intensity map). The DVH compresses three-dimensional dose into curves: for the target one looks at $D_{95}$ (the dose received by 95% of the volume), and for OARs at maximum dose and indices such as $V_{20}$. The DVH loses spatial position and must be reviewed together with the dose-cloud display.

```mermaid
sequenceDiagram
    participant MD as Oncologist 腫瘤科醫生
    participant MP as Medical Physicist 醫學物理師
    participant TPS as Planning System 計劃系統
    participant QA as QA Team 質量保證
    MD->>MP: Prescription 處方劑量
    MP->>TPS: Optimise 優化
    TPS->>MP: DVH and dose cloud 劑量圖
    MP->>QA: Independent check 獨立核查
    QA->>MD: Approved 批准
```

### Deep Dive 3 — Linear-quadratic model and BED 線性二次模型與生物等效劑量
細胞存活分數（Lea–Catcheside 傳統，LQ 形式由多位作者發展）：

The cell surviving fraction (in the Lea–Catcheside tradition, with the LQ form developed by several authors):

$$S=e^{-\alpha D-\beta D^2} \tag{4}$$
分次方案生物等效劑量：

The biologically effective dose of a fractionation regimen:

$$\mathrm{BED}=nd\left(1+\frac{d}{\alpha/\beta}\right) \tag{5}$$
驗算：$30\times2$ Gy，腫瘤 $\alpha/\beta=10$ Gy：$\mathrm{BED}=60(1+0.2)=72\ \mathrm{Gy}_{10}$ ✓。晚反應組織 $\alpha/\beta=3$ Gy：$\mathrm{BED}=60(1+2/3)=100\ \mathrm{Gy}_3$——同物理劑量，晚組織 BED 更高，說明分次保護的量化方式。LQ 在每分次大劑量（>8–10 Gy）外推有爭議，須註明。
Check: $30\times2$ Gy with tumour $\alpha/\beta=10$ Gy gives $\mathrm{BED}=60(1+0.2)=72\ \mathrm{Gy}_{10}$ ✓. For late-responding tissue with $\alpha/\beta=3$ Gy, $\mathrm{BED}=60(1+2/3)=100\ \mathrm{Gy}_3$ — at the same physical dose, the late-tissue BED is higher, which shows how the protection from fractionation is quantified. LQ extrapolation at large dose per fraction (>8–10 Gy) is controversial and must be noted.

```mermaid
gantt
    title Course of treatment 治療流程（示意）
    dateFormat YYYY-MM-DD
    section Phase 階段
    Simulation 定位 :2026-09-01, 7d
    Planning 計劃 :2026-09-08, 7d
    QA checks 核查 :2026-09-15, 3d
    Daily fractions 每日分次 :2026-09-18, 42d
    Follow-up 跟進 :2026-10-30, 30d
```

### Deep Dive 4 — Protons, Bragg peak and range uncertainty 質子、布拉格峰與射程不確定度
質子阻止本領隨速度下降而升，劑量峰在射程末端；擴展 Bragg 峰（SOBP）覆蓋靶區深度。射程不確定度來自 CT 轉換、解剖變化、擺位；臨床以射程邊界與穩健優化（robust optimisation）應對。RBE 慣用 1.1，但峰末端升高，是研究熱點。

Proton stopping power rises as speed falls, and the dose peak lies at the end of the range; the spread-out Bragg peak (SOBP) covers the target depth. Range uncertainty comes from CT conversion, anatomical change and setup; clinically it is handled with range margins and robust optimisation. RBE is conventionally taken as 1.1, but it rises at the distal end of the peak, which is a research hotspot.

$$-\frac{dE}{dx}\propto\frac{z^2}{v^2}\ln(\cdots)\quad\text{(Bethe–Bloch form)} \tag{6}$$

```mermaid
stateDiagram-v2
    [*] --> Simulation 定位
    Simulation --> Planning 計劃
    Planning --> QA 核查
    QA --> Planning: fail 不合格
    QA --> Treatment 照射
    Treatment --> Treatment: daily IGRT 每日影像
    Treatment --> FollowUp 跟進
    FollowUp --> [*]
```

### Deep Dive 5 — Imaging, IGRT and adaptive therapy 影像、影像引導與自適應治療
錐形束 CT 每日校位縮小 PTV 邊界；MR 引導（MR-linac）軟組織對比更佳，可每日自適應重計劃。代價：時間、成本、劑量（影像劑量入賬）。自適應的物理問題：變形配準誤差與劑量累積不確定度。
Daily cone-beam CT setup shrinks the PTV margin; MR guidance (MR-linac) gives better soft-tissue contrast and allows daily adaptive replanning. The costs are time, expense and dose (imaging dose is accounted for). The physics problem of adaptation is deformable-registration error and dose-accumulation uncertainty.

```mermaid
classDiagram
    class TargetVolume 靶體積 {
        +GTV
        +CTV
        +PTV
    }
    class OrganAtRisk 危及器官 {
        +dose constraint 劑量限制
    }
    class TreatmentPlan 治療計劃 {
        +DVH
        +QA result 核查結果
    }
    TreatmentPlan --> TargetVolume : covers 覆蓋
    TreatmentPlan --> OrganAtRisk : spares 保護
```

```mermaid
pie title Integral dose comparison 整體劑量比較（示意）
    "Photon IMRT 光子" : 60
    "Proton 質子" : 40
```

---

## 5. Ten Numbered Solutions 十條編號詳解

1. **Skin sparing：** 次級電子前衝，劑量建成於皮下；表面劑量低，皮膚反應減輕。電子束則相反，表面劑量高。
   1. **Skin sparing:** Secondary electrons surge forward and dose builds up below the skin; surface dose is low and skin reaction is reduced. Electron beams are the opposite, with high surface dose.
2. **PDD/TMR：** PDD 固定源皮距，含反平方律；TMR 固定源軸距，適合等中心治療計算。選錯定義劑量全錯。
   2. **PDD/TMR:** PDD is at fixed source-to-surface distance and includes the inverse-square law; TMR is at fixed source-to-axis distance and suits isocentric treatment calculations. Choosing the wrong definition makes the whole dose wrong.
3. **TRS-398 溯源：** 電離室校準係數 $N_{D,w}$ 溯源初級標準，$k_Q$ 修正射束質；溫度氣壓、極性、複合修正逐項入賬。
   3. **TRS-398 traceability:** The ionisation-chamber calibration coefficient $N_{D,w}$ is traceable to a primary standard, and $k_Q$ corrects for beam quality; temperature-pressure, polarity and recombination corrections are each accounted for item by item.
4. **$\alpha/\beta$：** 存活曲線線性項與二次項相等處劑量；低值（晚組織約 3 Gy）曲線彎曲大，對分次敏感。
   4. **$\alpha/\beta$:** The dose at which the linear and quadratic terms of the survival curve are equal; a low value (about 3 Gy for late tissue) means the curve bends greatly and is sensitive to fractionation.
5. **BED 比較：** 用式 (5)，驗算見 Deep Dive 3；比較時 $\alpha/\beta$ 必須一致標註（$\mathrm{Gy}_{10}$ vs $\mathrm{Gy}_3$ 不可混比）。
   5. **BED comparison:** Use equation (5), with the check in Deep Dive 3; when comparing, $\alpha/\beta$ must be labelled consistently ($\mathrm{Gy}_{10}$ versus $\mathrm{Gy}_3$ must not be mixed in a comparison).
6. **逆向計劃：** 目標函數加權懲罰靶區欠量與 OAR 超量；權重即臨床取捨的數學表達，須醫生確認。
   6. **Inverse planning:** The objective function applies weighted penalties to target underdosage and OAR overdosage; the weights are the mathematical expression of clinical trade-offs and must be confirmed by the physician.
7. **射程不確定度：** CT-HU 轉換、組織變化、擺位、計算模型；以百分比邊界加穩健優化處理。
   7. **Range uncertainty:** CT-HU conversion, tissue change, setup and the calculation model; it is handled with a percentage margin plus robust optimisation.
8. **DVH 局限：** 無空間資訊：同 DVH 可對應熱點在靶內或 OAR 內，必須看劑量雲。
   8. **DVH limitation:** It has no spatial information: the same DVH can correspond to a hotspot inside the target or inside an OAR, so the dose cloud must be viewed.
9. **蒙特卡洛：** 逐粒子輸運最準確，統計噪聲 $\sim1/\sqrt N$ 使其慢；GPU 加速與解析算法互補驗證。
   9. **Monte Carlo:** Particle-by-particle transport is the most accurate, and statistical noise $\sim1/\sqrt N$ makes it slow; GPU acceleration and analytical algorithms provide complementary validation.
10. **獨立 QA：** 不同人、不同方法、不同數據路徑核查；同路徑重算不算獨立。Therac-25 教訓在此。
   10. **Independent QA:** Checking by a different person, a different method and a different data path; recalculating by the same path does not count as independent. The Therac-25 lesson lies here.

---

## 6. Scholars and References 學者與參考文獻

- Bragg, W. H. & Kleeman, R. (1905). On the ionization curves of radium. *Phil. Mag.* 10, 318.
- Wilson, R. R. (1946). Radiological use of fast protons. *Radiology* 47, 487.
- ICRU Report 50 (1993) and 62 (1999). Prescribing, recording and reporting photon beam therapy.
- IAEA TRS-398 (2000, rev. 2024). Absorbed dose determination in external beam radiotherapy.
- Fowler, J. F. (1989). The linear-quadratic formula and progress in fractionated radiotherapy. *Br. J. Radiol.* 62, 679.
- Khan, F. M. & Gibbons, J. P. (2014). *The Physics of Radiation Therapy*, 5th ed. Wolters Kluwer.
- Podgorsak, E. B. (ed.) (2005). *Radiation Oncology Physics: A Handbook for Teachers and Students*. IAEA.
- Leveson, N. G. & Turner, C. S. (1993). An investigation of the Therac-25 accidents. *IEEE Computer* 26, 18.

## 7. Study Checklist 學習清單
能定義 Gy 與 PDD；能算 BED 並標註 $\alpha/\beta$；能畫 GTV/CTV/PTV 關係；能解釋 Bragg 峰與射程不確定度；能說 QA 為何須獨立。臨床數字以指引為準，本檔為教學量級。

Be able to define the Gy and PDD; to calculate BED and label $\alpha/\beta$; to draw the GTV/CTV/PTV relationship; to explain the Bragg peak and range uncertainty; and to say why QA must be independent. Clinical numbers follow the guidelines; this file is of teaching magnitude.

---

## 8. Worked Examples 例題詳解（中英對照）

例題一是生物等效劑量比較。方案甲：三十次每次二戈瑞；方案乙：二十次每次二點六七戈瑞，總劑量約五十三戈瑞。腫瘤 $\alpha/\beta$ 取十：甲的生物等效劑量為七十二，乙為 $53.4\times(1+0.267)\approx67.7$，甲較高。晚反應組織 $\alpha/\beta$ 取三：甲為一百，乙為 $53.4\times(1+0.89)\approx101$，相近。結論是方案乙以相近晚毒性換取便利，但腫瘤效應略低，臨床取捨須結合試驗證據，不能只看模型。此例顯示模型是比較工具，不是處方本身。

Example one compares biologically effective dose. Regimen A: thirty fractions of two gray. Regimen B: twenty fractions of 2.67 gray, total about fifty-three gray. For tumour $\alpha/\beta$ of ten, BED is seventy-two for A and $53.4\times(1+0.267)\approx67.7$ for B, so A is higher. For late tissue $\alpha/\beta$ of three, A gives one hundred and B gives $53.4\times(1+0.89)\approx101$, similar. Regimen B trades slightly lower tumour effect for convenience at similar late toxicity; clinical choice needs trial evidence, not the model alone. The model is a comparison tool, not a prescription.

例題二是百分深度劑量的概念計算。兆伏光子建成後劑量近似指數衰減加反平方律。教學簡化：衰減係數每厘米零點零五，深度十厘米衰減因子 $e^{-0.5}\approx0.61$。實際計劃系統用測量數據與輸運模型，包含散射、射束硬化與組織不均勻，簡化公式只用於理解量級與檢查明顯錯誤，如劑量隨深度不降反升必是輸入錯誤。

Example two is a conceptual percentage-depth-dose calculation. Beyond build-up, megavoltage photon dose falls roughly exponentially with inverse-square correction. Teaching simplification: attenuation coefficient 0.05 per centimetre at ten centimetres depth gives factor $e^{-0.5}\approx0.61$. Real planning systems use measured data and transport models including scatter, beam hardening and tissue heterogeneity; simplified formulae serve only for magnitude intuition and catching gross errors, such as dose rising with depth signalling input error.

例題三是劑量體積直方圖判讀。靶區 $D_{95}$ 達處方劑量百分之九十五以上、危及器官最大劑量低於限制、平均劑量在目標內，三者同時成立才算合格計劃。只看靶區覆蓋而忽略器官熱點，或只看器官而漏照靶區，都是不合格。判讀順序應固定：靶區、串聯器官最大劑量、並聯器官平均劑量與體積指標、整體劑量雲。

Example three interprets a dose-volume histogram. An acceptable plan requires target $D_{95}$ at or above ninety-five percent of prescription, organ-at-risk maximum below constraint, and mean doses within goals, all together. Checking only target coverage while ignoring organ hotspots, or sparing organs while underdosing target, both fail. Use a fixed reading order: target, serial-organ maxima, parallel-organ mean and volume metrics, then the overall dose cloud.

## 9. Common Pitfalls 常見誤區（中英對照）

第一個誤區是混淆劑量單位與生物效應。戈瑞是物理量，生物等效劑量與等效劑量是模型量，混用會得出錯誤比較。每次報告劑量必須連同分次、$\alpha/\beta$ 假設與粒子類型，否則數字無意義。

The first pitfall confuses dose units with biological effect. The gray is physical; biologically effective dose and equivalent dose are model quantities, and mixing them yields wrong comparisons. Every dose report must include fractionation, $\alpha/\beta$ assumption and particle type, otherwise the number is meaningless.

第二個誤區是相信計劃系統輸出而不核查。輸入錯誤、勾畫錯誤、密度賦值錯誤都會產生看似合理的劑量圖。獨立核查用不同路徑重算關鍵點劑量，正是為抓這類錯誤。軟件越自動化，獨立核查越重要，因為錯誤也自動化。

The second pitfall trusts planning-system output without checking. Input errors, contouring errors and density-assignment errors all produce plausible-looking dose distributions. Independent checking recalculates key point doses by a different route precisely to catch these. The more automated the software, the more important independent checking becomes, because errors automate too.

第三個誤區是把質子優勢絕對化。布拉格峰降低整體劑量是物理事實，但射程不確定度、相對生物效應變化與成本使適應症選擇成為臨床判斷。向病人與學生陳述時，必須同時講優勢、限制與證據等級。

The third pitfall absolutises the proton advantage. Bragg-peak integral-dose reduction is physical fact, but range uncertainty, relative-biological-effectiveness variation and cost make indication selection a clinical judgement. Presentations to patients and students must state advantages, limitations and evidence level together.

## 10. Safety Culture 安全文化（中英對照）

放射治療安全靠層層獨立防線：處方核對、計劃獨立核查、機器每日質量保證、治療前身份與部位核對、影像引導校位。Therac-25 事故的教訓是軟件失效加流程失效可致命，且操作員警告被系統設計掩蓋。現代安全文化強調無責報告、近失事件學習與停止權：任何人發現異常都有權停機核查，不受責備。

Radiation-therapy safety rests on layered independent defences: prescription checking, independent plan checking, daily machine quality assurance, identity and site verification before treatment, and image-guided setup. The Therac-25 lesson is that software failure plus process failure can kill, with operator warnings masked by design. Modern safety culture emphasises blame-free reporting, near-miss learning and stop authority: anyone spotting an anomaly may halt and check without blame.

醫學物理師的專業責任包括劑量準確度、設備驗收與質量保證計劃、輻射防護與事故調查。物理訓練給的量綱檢查、誤差預算與獨立驗算習慣，在此直接轉化為病人安全。這是本課與其他物理課程最不同之處：錯誤的代價不是分數，而是傷害。

Medical physicists' professional responsibilities include dose accuracy, equipment acceptance and quality-assurance programmes, radiation protection and incident investigation. Dimensional checking, uncertainty budgets and independent verification habits from physics training convert directly into patient safety here. This is where the course differs most from other physics courses: the cost of error is not marks but harm.

## 11. Practice 練習（中英對照）

練習一：五次每次八戈瑞，腫瘤生物等效劑量多少？答案：$40\times(1+0.8)=72$，與三十次二戈瑞相同，顯示大分割等效的模型基礎，但晚組織須另算。練習二：為何電子束適合淺表腫瘤？答案：射程有限、峰後劑量驟降，保護深部組織。練習三：串聯與並聯器官限制有何不同？答案：串聯看最大劑量，並聯看平均劑量與受照體積。練習四：獨立核查為何必須不同路徑？答案：同路徑重算會重複同一輸入錯誤。

Exercise one: what is tumour BED for five fractions of eight gray? Answer: $40\times(1+0.8)=72$, equal to thirty fractions of two gray, showing the model basis of hypofractionation equivalence, though late tissue must be computed separately. Exercise two: why do electron beams suit superficial tumours? Answer: finite range with sharp falloff beyond, sparing deep tissue. Exercise three: how do serial and parallel organ constraints differ? Answer: serial organs constrain maximum dose, parallel organs mean dose and irradiated volume. Exercise four: why must independent checking use a different route? Answer: same-route recalculation repeats the same input error.

## 12. Further Reading 延伸閱讀（中英對照）

延伸閱讀：Khan 與 Gibbons 教科書是臨床物理標準；IAEA 手冊免費且系統；TRS-398 是劑量學專業指引；Fowler 線性二次模型論文理解分次生物學。閱讀時牢記教學數值與臨床指引的區別，本檔所有數字為理解量級而設。

Further reading: Khan and Gibbons is the clinical-physics standard; the IAEA handbook is free and systematic; TRS-398 is the professional dosimetry guide; Fowler on the linear-quadratic model explains fractionation biology. Remember throughout the distinction between teaching values and clinical guidelines; every number in this file is for magnitude understanding.

## 13. Radiation Protection 輻射防護（中英對照）

輻射防護三原則：正當化、最優化與劑量限值。醫療照射對病人以正當化與最優化為主，工作人員與公眾則受劑量限值約束。時間、距離與屏蔽是實務三手段：縮短受照時間、拉遠距離利用反平方律、加屏蔽衰減射束。加速器機房屏蔽設計須計算主射束、漏射與散射，屬醫學物理專業範疇，須按法規與指引執行。

Three principles govern radiation protection: justification, optimisation and dose limits. Patient medical exposure follows justification and optimisation, while staff and public are bound by dose limits. Time, distance and shielding are the practical trio: shorten exposure, increase distance using the inverse-square law, and add shielding to attenuate the beam. Accelerator vault shielding must account for primary beam, leakage and scatter, a medical-physics speciality executed under regulations and guidelines.

影像劑量同樣入賬：每日錐形束電腦斷層的劑量雖遠低於治療劑量，累積與正當化仍須考慮，特別是兒童病人。最優化意味影像頻率與參數按臨床需要調整，不是越多越好。物理師在影像協議設定中的角色，正是平衡校位精度與額外劑量。

Imaging dose also counts: daily cone-beam computed tomography dose is far below therapeutic dose, but accumulation and justification still matter, especially for children. Optimisation means imaging frequency and parameters follow clinical need, not maximal habit. The physicist's role in imaging-protocol setting is precisely balancing setup accuracy against extra dose.

總結而言，放射治療物理把劑量學、影像、生物模型與安全文化結合成一門承擔臨床責任的物理學科。學好它需要公式能力，更需要核查習慣與誠實報告，兩者缺一不可。

In summary, radiation therapy physics combines dosimetry, imaging, biological modelling and safety culture into a physics discipline carrying clinical responsibility. Mastering it requires formula skill and, equally, checking habits and honest reporting; neither alone suffices.
