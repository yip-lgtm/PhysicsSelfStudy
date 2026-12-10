# MSPY — MSc Physics Seminars

> **HKUST MSPY 6771 · MSc Physics Seminars and Tutorials · 1 credit · one year** [1] [2]
>
> **中英雙語深度自學｜Bilingual graduate seminar field guide**

## Course identity and evidence-based scope｜課程定位與證據範圍

HKUST describes MSPY 6771 as exposure to recent scientific developments and career paths through Physics Department seminars and invited industry speakers. The 2025–26 course record says it lasts one year, requires students to attend seminars and tutorials in both regular terms, and is graded PP, P or F. [1]

HKUST’s MSc Physics course offering lists it as a 1-credit required course. The published purpose is to expose students to current science and career paths through departmental seminars and invited industry speakers discussing career, jobs and research. [2]

因此，這份教材訓練學生讀懂研究演講、辨認證據、提出可回答的問題、掌握跨領域語境，並反思研究與職涯路徑。它不是任何單一物理分支的完整課本，也不取代課程公告中的出席要求或導師指示。

The official pages do not publish a fixed talk list, full seminar-by-seminar syllabus, or an assessment rubric. The guide teaches transferable seminar practices and does not invent course grading rules.

**Published course details／官方列出的課程資訊**

- Course code: **MSPY 6771**; published title: **MSc Physics Seminars and Tutorials**. [1]
- Credit: **1 credit** on the MSc Physics offering page. [2]
- Duration and participation: one year; seminars and tutorials in both regular terms. [1]
- Grading on the 2025–26 record: **PP, P or F**. [1]
- Published purpose: exposure to current science and career paths, including invited industry speakers. [1] [2]
- The 2025–26 Fall record names coordinators for that term. This is term-specific information, not a promise about later teaching rosters. [1]

## Measurable learning outcomes｜可驗證學習成果

By the end of a seminar cycle, a learner should be able to:

1. State the speaker’s research question, claimed contribution and intended audience in three sentences, separating the speaker’s claim from personal interpretation.
2. Reconstruct a result as **question → method → observation → inference**, naming one assumption at each transition.
3. Read a plot by identifying axes, units, comparison groups, uncertainty and the scale of the reported effect.
4. Formulate one clarification question and one evidence-testing question tied to a slide, equation, figure or assumption.
5. Give a two-minute bilingual summary that preserves a result’s physical meaning without overstating causality or generality.
6. Compare an academic and an industry research account by identifying objectives, constraints, success criteria and time horizons.
7. Write a 250-word reflection with a traceable source, one quantitative detail, one limitation and a follow-up action.
8. Use uncertainty propagation or a simple signal-to-noise estimate to test whether a numerical interpretation is plausible.

These are study targets inferred from the published course purpose. They are not represented as HKUST’s formal assessed learning outcomes.

## Preparation and prerequisite chain｜準備與先備能力

The official course description does not list formal prerequisites. The following preparation chain is a self-study recommendation, not an enrollment rule.

- **Mathematical literacy:** algebra, functions, logarithms, vectors, derivatives and integrals. These allow a listener to parse scales, rates and equations.
- **Core physics:** undergraduate mechanics, electromagnetism, quantum physics and thermal/statistical physics. Refresh the concepts relevant to the announced talk.
- **Evidence literacy:** graph reading, dimensional analysis, and the distinction between statistical and systematic uncertainty.
- **Research literacy:** locating an abstract, tracing its cited work, and distinguishing a preprint from a peer-reviewed article.
- **Communication literacy:** note-taking by claim and evidence, concise question design, and respectful discussion with people at different expertise levels.

Before a seminar, read the title and abstract, identify unfamiliar terms, and write what evidence could answer the central question. During the talk, record the question, method, main result, one assumption and one unresolved issue. Afterward, check one claim against its cited paper or dataset.

## Five mental models｜五個核心心智模型 (5MM)

### MM1 — A research talk is a compressed argument

A scientific claim becomes persuasive through a chain: question → method → data → inference → scope. Toulmin’s argument model distinguishes a claim, supporting data and warrant. That distinction helps when a speaker moves quickly from a plot to a broad conclusion (Toulmin 1958). [5]

**聽講操作。** 對每個主要結果，分開寫「觀察到甚麼」和「講者推論甚麼」。如果推論比數據的適用範圍更廣，記下需要補上的證據。

**Example.** A material’s resistance falls by 40% below a reported transition temperature. The observation is a measured resistance change. A superconductivity interpretation also invites checks such as zero resistance, magnetic response and measurement geometry. One curve alone does not establish every part of that interpretation.

### MM2 — A plotted quantity has units, scale and a measurement model

A graph is a quantitative claim, not decoration. Identify the independent and dependent variables, their units, the linear or logarithmic scale, baseline and error bars. Then ask which instrument or analysis produced each quantity.

若縱軸是 counts/s，不能直接把它當成粒子數。若橫軸是 temperature (K)，掃描速率和熱滯後可能影響比較。Dimensional analysis can reveal impossible substitutions before one debates physical interpretation.

For independent uncertainties, first-order propagation is

$$\sigma_f^2 \simeq \sum_i \left(\frac{\partial f}{\partial x_i}\right)^2\sigma_{x_i}^2.$$

For a product $f=xy$ with independent small errors,

$$\left(\frac{\sigma_f}{f}\right)^2 \simeq \left(\frac{\sigma_x}{x}\right)^2+\left(\frac{\sigma_y}{y}\right)^2.$$

This assumes small uncertainties and negligible covariance. If variables are correlated, include covariance terms.

### MM3 — An uncertainty bar has a defined statistical meaning

An error bar may represent a standard deviation, standard error, confidence interval, credible interval, instrument resolution or fit uncertainty. Those meanings differ. Ask what is plotted, how it was estimated and whether systematic effects are included.

兩組數值的 error bars 重疊，不能單憑視覺判定「無差異」；不重疊也不等於完成假設檢定。要先釐清樣本、誤差定義、相關性和比較模型。Cox (1958) connected experimental design with statistical inference; the practical lesson is to interpret uncertainty in the context of the design. [6]

For $n$ independent observations with sample standard deviation $s$, the standard error of the mean is

$$\mathrm{SE}(\bar{x})=\frac{s}{\sqrt{n}}.$$

This describes sampling variation under its assumptions. It does not automatically include calibration drift or other systematic uncertainty.

### MM4 — A seminar samples a larger research programme

One talk presents a selected slice of work. It might emphasize an instrument, a null result, a model or one material. Place the result in context: what question came before it, what independent check could follow, and what evidence would change the conclusion?

Kuhn’s historical account describes scientific work within shared paradigms and episodes of change (Kuhn 1962). [7] Use this as a lens for identifying background assumptions a result retains, tests or revises. It is not a shortcut for calling every disagreement a paradigm shift.

### MM5 — A good question reduces a specific uncertainty

A useful question is answerable from the talk, targets one scientific point and is short enough for a response. Information theory defines entropy as

$$H(X)=-\sum_x p(x)\log_2 p(x).$$

If an answer distinguishes two equally plausible interpretations, it can reduce uncertainty by up to one bit. Seminar exchanges are not literal binary channels; the analogy simply favours a focused question with a clear target.

**Question pattern／提問句式：** “On slide N, the fit assumes ___; would the conclusion change if ___?” It identifies evidence and a counterfactual instead of requesting a general restatement.

## Three live tensions in interpreting research｜三個常見學術分歧 (3DG)

These are methodological tensions, not labels for every speaker. The best choice depends on the question and evidence.

### DG1 — Mechanistic explanation versus predictive performance

- **Position A:** A mechanistic model can reveal causal structure and support extrapolation when its assumptions hold. Cartwright discusses limits on applying models beyond their domains (Cartwright 1983). [8]
- **Position B:** A model can be useful for prediction without its internal representation being a faithful mechanism. Breiman contrasts algorithmic modelling with data modelling and emphasizes predictive evaluation (Breiman 2001). [9]
- **Tension:** Explanation, intervention and prediction are different goals. Ask which one the speaker optimizes and how performance is tested.
- **提問：** “Does the model identify a mechanism, or is the claim limited to predictive accuracy on this test distribution?”

### DG2 — Frequentist intervals versus Bayesian uncertainty

- **Position A:** A confidence procedure is evaluated by long-run coverage under repeated sampling. It is not ordinarily a probability statement about a fixed parameter after one dataset (Neyman 1937). [10]
- **Position B:** A Bayesian posterior combines a likelihood and an explicit prior to give a distribution over parameters conditional on the model and data (Jaynes 2003). [11]
- **Tension:** Both quantify uncertainty, but their conditioning and interpretations differ. The prior and likelihood matter when a posterior supports the claim.
- **提問：** “What does this interval mean under the stated procedure, and how sensitive is it to prior or sampling assumptions?”

### DG3 — Open dissemination versus staged validation

- **Position A:** Preprint sharing can make results available and invite scrutiny before journal publication. Ginsparg founded arXiv in 1991; a posted manuscript has not thereby passed journal review. [12]
- **Position B:** Peer review provides structured criticism and selection, but cannot guarantee correctness or reproducibility. Merton’s account of scientific norms gives a historical framework for communal exchange (Merton 1973). [13]
- **Tension:** Speed, access, review and reliability are separate properties. Cite the actual version and disclose its review status.
- **提問：** “Which manuscript version supports this result, and has the analysis been independently reproduced?”

## Ten probing questions with worked answers｜十個深度問題與解答 (10Q)

### Q1. How do you identify the central claim beneath broad motivation?

Listen for the narrowest testable statement, not the broadest application promised in the opening. Write the system, measured quantity and comparison in one sentence. “At 2 K, sample A has a different Hall coefficient from sample B over the stated field range” is more precise than “this work advances future electronics.”

Find the slide that directly supports the statement. Decide whether it shows a measurement, calculation or interpretation. Keep a second sentence for the proposed mechanism. If the mechanism is inferred, say so. This preserves the difference between an observation and its explanation.

### Q2. A speaker reports a 5% change with small error bars. What should you check?

First identify the meaning of the bars. Standard error does not automatically include calibration drift or sample-to-sample variation. Ask how many independent samples or runs contributed. Many repeated readings from one specimen are not equivalent to many independent specimens.

Then ask which comparison and statistical test were specified. If many conditions were examined, a selected result may need multiplicity control or an independent confirmation. Finally distinguish statistical evidence from physical importance by comparing the effect with instrument resolution and a meaningful system scale. Report effect size, uncertainty model and scope, not only a threshold label.

### Q3. When does a plotted relationship support a causal claim?

A trend establishes association under the observed conditions. A causal interpretation needs a design or model that addresses plausible alternatives. Ask whether the independent variable was controlled, randomized or naturally varied, and whether likely confounders were measured.

Controls might include a blank sample, reference device, reversed field, repeated thermal cycle or independent probe. The suitable control depends on the mechanism. If changing temperature also alters contact resistance, the measured trend has more than one possible explanation.

Use language matching the evidence: “correlates with,” “is consistent with,” or “causes under this intervention.” Ask what measurement would discriminate between the leading mechanisms.

### Q4. How should you interpret overlapping error bars?

Overlap is not a stand-alone test of a difference. The bars may be standard deviations, standard errors or confidence intervals. Their widths may or may not account for covariance.

For two independent means, an approximate uncertainty of their difference is

$$\sigma_{\Delta}=\sqrt{\sigma_1^2+\sigma_2^2}.$$

Pairing or shared calibration changes the covariance structure. Ask which interval is plotted and whether the authors directly estimate the difference between conditions. Do not infer equality from overlap or a significant difference from non-overlap alone.

### Q5. What makes a high-accuracy machine-learning result scientifically useful?

Ask how the test data were separated from training and whether related samples, times or simulations leaked across the split. Random splitting can overstate performance when observations share structure. A stronger test holds out a physical regime or uses external data.

Compare with a simple baseline and report variation across independent splits or datasets. Ask which features carry the prediction and whether performance survives controlled perturbations. Accuracy supports prediction within the tested distribution. It does not alone establish a mechanism or justify extrapolation to new materials.

### Q6. How can you check an order-of-magnitude claim in real time?

Write down a governing scale. For thermal energy, use $k_BT$. At 300 K, $k_BT\approx4.14\times10^{-21}$ J, or 0.0259 eV. Compare this scale with a stated activation energy or level spacing.

For diffusion across a length $L$, use $t\sim L^2/D$. At $L=1\ \mu$m and $D=10^{-12}$ m²/s, $t\sim1$ s. This is an estimate, not an exact solution; geometry and boundary conditions change numerical factors. It can still flag a claimed millisecond process that needs another mechanism or scale.

Keep units attached. A prefix error can put a claim in the wrong physical regime.

### Q7. What can a null result contribute?

It can constrain a parameter, reject a proposed mechanism or establish a detection limit. Its value depends on sensitivity and on which alternatives the experiment could distinguish.

Ask for the measured quantity, uncertainty, background estimate and signal threshold. A null observation does not prove an effect absent at every scale. It may yield an upper bound such as $|g|<g_{95}$ under a stated procedure.

Check whether the analysis was specified before viewing the data and whether the result is stable under reasonable choices. A null outcome is informative when the experiment could have detected the effect being tested.

### Q8. How do you ask a technical question without derailing the talk?

Anchor one question to one specific statement. “The fit uses a single relaxation time on slide 12. Did you test a distribution of times, and would that change the extracted scale?” is focused and answerable.

Avoid several unrelated questions or a long personal preface. If a point needs a derivation, ask briefly and follow up after the session. Separate clarification (“what does this axis represent?”) from a challenge (“what control excludes heating?”). Specificity helps the speaker and audience.

### Q9. How do you compare industry and academic research accounts fairly?

Industry speakers may focus on reliability, cost, deployment, intellectual property or customer needs. Academic talks may focus on mechanism, open questions or publication context. Neither format describes every organization or career.

Use a shared frame: problem, evidence, time horizon, success metric and constraints. A deployed-device claim differs from a laboratory prototype claim. Ask how performance was measured and under what conditions. Do not assume industry has no fundamental research or academia no application constraints.

The comparison is valuable when it shows how research choices respond to objectives, not when it ranks career paths universally.

### Q10. What belongs in a rigorous post-seminar reflection?

Record date, speaker, title and a source link or citation. State the research question and main result. Include a numerical detail with its unit and the figure or slide where it appeared. Identify one assumption or uncertainty that affects interpretation.

End with a question that could change your view and a concrete follow-up, such as checking the methods section or reproducing a plot. Separate reported facts from your assessment. Another student should be able to trace the claim to the talk or paper and understand why you found its evidence strong or incomplete.

## Five bilingual deep dives｜五個雙語深度研讀 (5DD)

### DD1 — From abstract to argument map｜由摘要重建論證

**English.** An abstract compresses motivation, method, result and implication; the order varies by field. Mark each sentence as background, gap, method, result or implication. Rewrite the central claim in your own words and compare it with the conclusion. If the conclusion adds a causal or application claim not directly measured, identify the inferential step between result and claim.

**中文。** 摘要把動機、方法、結果和意義壓縮在短篇幅，學科不同，鋪排也不同。逐句標註背景、知識缺口、方法、結果或推論，再用自己的句子重寫中心主張，並與結論對照。如果結論增加了未直接測量的因果機制或應用主張，就找出結果和該主張之間的推理橋樑。這能避免只記住演講標語。

**Practice／練習。** Choose one abstract claim. Underline its verb: measured, observed, predicts, demonstrates or proves. Replace any overstrong verb with one matching the evidence and explain the choice.

### DD2 — Reading figures as measurement records｜把圖表讀成測量紀錄

**English.** Treat every figure as the end of a measurement pipeline. Identify sample preparation, instrument response, calibration, data selection and transformation. A smooth curve may be averaged, normalized or fitted. These operations can clarify a signal but may conceal variation or shift the baseline.

Write units and scale before interpreting shape. On a logarithmic axis equal distances represent equal ratios, not equal differences. In a normalized spectrum, peak height no longer gives absolute intensity. Identify whether points are raw data, bin averages or model output. Captions and methods often hold details omitted from slides.

**中文。** 把每張圖視作測量流程的最後產物。找出樣品處理、儀器響應、校準、資料篩選和轉換。平滑曲線可能經過平均、正規化或擬合；處理能凸顯訊號，也可能掩蓋分散或改變基準。

先抄單位和刻度，再解讀形狀。對數軸上等距代表等比例，不代表等差值。正規化光譜的峰高不再直接表示絕對強度。辨認點位是原始資料、分箱平均還是模型輸出。投影片省略的細節常在圖說和方法段落。

### DD3 — Uncertainty, reproducibility and claim strength｜不確定度、再現性與主張強度

**English.** Random variation and systematic bias answer different questions. Repeated measurements estimate repeatability but cannot reveal a calibration error shared by all runs. Repeating with another instrument or laboratory probes more assumptions.

A standard deviation describes spread among observations; standard error estimates the precision of a mean under a sampling model. Neither automatically includes every uncertainty in a physical inference. Trace uncertainty from measured values to the reported parameter, and ask whether model choice adds uncertainty.

**中文。** 隨機起伏和系統偏差回答不同問題。重複測量能估計重複性，卻不能揭露所有測次共用的校準錯誤。換儀器或實驗室重做，可檢驗更多假設。

標準差描述觀測值分散；標準誤在抽樣模型下估計平均值精度。兩者都不自動涵蓋物理推論的全部不確定度。追蹤原始量如何傳到報告參數，也要問模型選擇是否帶來額外不確定度。

### DD4 — Explain across disciplinary boundaries｜跨學科解釋研究結果

**English.** A mixed audience needs a stable physical picture before specialized notation. Begin with the system, changed quantity and observable. Introduce an equation when its terms clarify the result. State its assumptions and numerical scale. Connect to adjacent fields without implying that a laboratory demonstration is already a technology.

Gopen and Swan (1990) explain how reader expectations and sentence structure affect scientific communication. [14] In a talk, the parallel is to put known context before new information and make the evidence-to-claim relation explicit.

**中文。** 跨領域聽眾先要掌握物理圖像，再進入專門符號。說明系統、改變的量和可觀測量；只有在方程式有助解釋結果時才引入。交代假設和數量級，再說明與鄰近領域的關聯。實驗室展示不等於已成為可部署技術。

Gopen 和 Swan（1990）分析讀者預期及句子結構如何影響科學溝通。[14] 套用在演講，就是先交代已知脈絡，再提出新資訊，並講清證據如何支撐主張。

### DD5 — Career paths as research environments｜把職涯路徑看成研究環境

**English.** A career talk describes one person’s route, not a statistical account of all graduates. Extract the training, transitions, daily work, collaboration and constraints actually mentioned. Separate personal preference from structural features of the role.

Compare settings by asking who defines the question, what resources exist, how success is assessed, how results can be shared and what time horizon guides decisions. Universities, national laboratories, start-ups and established companies can each mix research and non-research tasks in different proportions. Use the account to develop interview questions and learning goals, not to predict your future from one anecdote.

**中文。** 職涯分享呈現一個人的路徑，不是所有畢業生去向的統計。記錄講者實際提到的訓練、轉職、日常工作、協作和限制，並區分個人偏好與職位制度特性。

比較不同環境時，問誰決定問題、有哪些資源、如何評估成果、如何分享結果，以及決策採用甚麼時間尺度。大學、國家實驗室、新創和成熟企業都可能混合研究與其他任務，只是比例不同。把分享轉成面試問題和學習目標，不要用單一故事預測自己的前途。

## Ten worked seminar tasks｜十個自學解題 (10SL)

### SL1 — Summarize a result without expanding its scope

**Task／題目.** A device response rises from 2.0 to 2.6 mA under illumination at fixed bias. Write a precise one-sentence result.

**Worked solution／解答.** The absolute change is 0.6 mA. Its relative change is $0.6/2.0=0.30$, or 30%. A precise summary is: “At the stated fixed bias, illumination increased the measured response from 2.0 to 2.6 mA, a 30% rise.”

**Reason／理由.** This records the measured contrast and condition. It does not infer efficiency, stability or microscopic mechanism, which these values alone cannot establish.

### SL2 — Propagate uncertainty in a product

**Task／題目.** Given $x=4.00\pm0.10$ and $y=3.00\pm0.12$ in compatible units with independent errors, find $z=xy$ and its approximate uncertainty.

**Worked solution／解答.** The central value is $z=12.00$. The relative uncertainty is

$$\frac{\sigma_z}{z}=\sqrt{(0.10/4.00)^2+(0.12/3.00)^2}=0.0471.$$

Thus $\sigma_z\approx0.57$ and the result is $z=12.0\pm0.57$ in product units. This assumes small, independent uncertainties. Shared calibration may create covariance.

### SL3 — Distinguish standard deviation from standard error

**Task／題目.** There are $n=25$ independent measurements with sample standard deviation $s=2.0$ units. Calculate the standard error and explain it.

**Worked solution／解答.**

$$\mathrm{SE}=\frac{s}{\sqrt{n}}=\frac{2.0}{5}=0.40\ \text{units}.$$

Standard deviation describes the spread of individual observations. Under the sampling assumptions, standard error estimates the variation of the sample mean across repeated samples. It is not the spread of individual values and does not include unmodelled systematic error.

### SL4 — Compare a gap with thermal energy

**Task／題目.** A talk reports a 25 meV gap at 300 K. Estimate $k_BT$ and interpret the scale.

**Worked solution／解答.** Using $k_B=8.617\times10^{-5}$ eV/K,

$$k_BT=(8.617\times10^{-5})(300)\ \mathrm{eV}=0.0259\ \mathrm{eV}=25.9\ \mathrm{meV}.$$

The gap is about one thermal energy at room temperature, so thermal population may matter. This estimate does not determine occupation or device performance; degeneracy, chemical potential and density of states matter too.

### SL5 — Interpret a simple signal-to-noise ratio

**Task／題目.** A spectral peak is 120 counts above a background with estimated noise 15 counts. Calculate the ratio and state limitations.

**Worked solution／解答.** The simple ratio is $120/15=8$. The peak is eight times the stated noise scale. Ask how background and noise were estimated, whether counts cover the same bandwidth and whether detector saturation or correlated noise is present. The ratio alone is not a detection significance without a statistical model and search procedure.

### SL6 — Separate prediction from mechanism

**Task／題目.** A model predicts material class with 94% accuracy on a held-out set. What does this support?

**Worked solution／解答.** It supports prediction on that set if the split is independent and the metric is correct. It does not show that the 12 input features cause class membership. Check class balance, leakage, baseline performance, per-class metrics and an external test. A mechanism claim needs physical controls or interventions that discriminate causal explanations.

### SL7 — Ask about assumptions behind an exponential fit

**Task／題目.** A decay is fit as $I(t)=I_0e^{-t/\tau}$ and gives $\tau=8.0\pm0.5$ ns. Draft a useful question.

**Worked solution／解答.** “The extracted lifetime is 8 ns under a single-exponential fit. Did you compare a multi-component decay or check that the instrument response is short relative to that lifetime?” This probes one decay channel and temporal resolution without presuming the fit is wrong.

### SL8 — State a null result accurately

**Task／題目.** No signal is observed above a stated detection threshold of 3 units. Give a defensible conclusion.

**Worked solution／解答.** “Under the reported conditions and analysis, the signal was below the experiment’s 3-unit detection threshold.” Do not report the physical effect as exactly zero. Ask whether the threshold applies to amplitude, integrated signal or fitted parameter, which confidence procedure was used and whether background uncertainty is included. The constraint applies within tested conditions and model.

### SL9 — Compare two research talks by their evidence

**Task／題目.** One academic talk reports a mechanism in a small sample set; one industry talk reports a production-device specification. How should you compare them?

**Worked solution／解答.** State that their targets differ. One may test a mechanism under controlled conditions; the other may describe performance under operating and quality constraints. Ask each speaker about the measured quantity, sample or unit count, operating envelope, uncertainty and baseline.

Do not rank by venue. Evaluate whether each measurement supports its claim. Record where the result generalizes and where its limits lie.

### SL10 — Write a traceable post-talk note

**Task／題目.** Construct a reflection record another student can use to locate and evaluate the result.

**Worked solution／解答.** Record date, speaker, talk title, seminar series and a link or citation. Summarize question and result in at most three sentences. Include one numerical result with unit and the figure or slide where it appeared.

Name one assumption or uncertainty affecting interpretation. End with a question and a next action, such as reading the methods or reproducing an order-of-magnitude estimate. Separate direct observations from evaluation so the note can be audited.

## Five course-specific Mermaid diagrams｜五個課程專屬圖 (5MR)

### 1. Seminar evidence chain｜研討會證據鏈

```mermaid
flowchart LR
    Q[Research question] --> M[Method and assumptions]
    M --> D[Data with units and uncertainty]
    D --> I[Inference]
    I --> S[Scope of claim]
    S --> X{Does evidence support scope?}
    X -->|Yes| C[Qualified conclusion]
    X -->|More evidence needed| N[Next experiment or analysis]
    N --> M
```

### 2. Research result lifecycle｜研究成果的發表狀態

```mermaid
stateDiagram-v2
    [*] --> Analysis
    Analysis --> Preprint: author posts manuscript
    Preprint --> Review: journal submission
    Preprint --> Revision: community feedback
    Review --> Revision: referee reports
    Revision --> Accepted: editorial decision
    Accepted --> Published: version of record
    Review --> Rejected: journal decision
    Rejected --> Revision: revise or resubmit
    Published --> [*]
```

A preprint may appear before journal review. These are possible routes, not a mandatory sequence or guarantee of acceptance.

### 3. Select a seminar question｜選擇研討會提問

```mermaid
flowchart TD
    A[Unclear claim or figure] --> B{What is missing?}
    B -->|Term or axis| C[Ask for clarification]
    B -->|Uncertainty meaning| D[Ask how errors were estimated]
    B -->|Alternative mechanism| E[Ask which control tests it]
    B -->|Applicability| F[Ask tested regime and limits]
    C --> G[One concise question]
    D --> G
    E --> G
    F --> G
    G --> H[Record answer and remaining uncertainty]
```

### 4. Evidence types in a physics talk｜物理演講中的證據類型

```mermaid
classDiagram
    class Evidence {
      +quantity
      +unit
      +uncertainty
      +provenance
    }
    class Measurement {
      +instrument
      +calibration
      +sample
    }
    class Simulation {
      +algorithm
      +boundary_conditions
      +convergence_test
    }
    class Theory {
      +assumptions
      +validity_regime
      +derived_prediction
    }
    class Inference {
      +model_comparison
      +parameter_estimate
      +scope
    }
    Evidence <|-- Measurement
    Evidence <|-- Simulation
    Evidence <|-- Theory
    Measurement --> Inference : constrains
    Simulation --> Inference : tests consequences
    Theory --> Inference : predicts observables
```

### 5. From seminar to verified reflection｜從聽講到可追溯反思

```mermaid
sequenceDiagram
    participant L as Learner
    participant S as Speaker
    participant P as Primary source
    participant N as Seminar notes
    L->>N: Record question, method, figure and units
    S-->>L: Present result and limitations
    L->>S: Ask focused evidence question
    S-->>L: Clarify assumption or scope
    L->>P: Locate cited paper or preprint
    P-->>L: Provide methods and data context
    L->>N: Revise summary and log open question
```

## Short computational checks｜簡短計算核對

These Python snippets use the standard library. They check arithmetic in worked tasks; they do not reproduce an experiment or statistical analysis.

```python
from math import sqrt

# SL2: independent relative uncertainties in a product
x, sx = 4.00, 0.10
y, sy = 3.00, 0.12
z = x * y
sz = z * sqrt((sx / x) ** 2 + (sy / y) ** 2)
print(f"z = {z:.2f} +/- {sz:.2f}")

# SL3: standard error of the mean
s, n = 2.0, 25
print(f"SE = {s / sqrt(n):.2f}")

# SL5: simple signal-to-noise ratio
signal, noise = 120.0, 15.0
print(f"SNR = {signal / noise:.1f}")
```

Expected output:

```text
z = 12.00 +/- 0.57
SE = 0.40
SNR = 8.0
```

## Suggested one-year learning loop｜建議的一年學習循環

HKUST specifies a one-year span and attendance at seminars and tutorials in both regular terms. [1] This is a personal learning aid, not an official schedule or substitute for attendance.

1. **Before each seminar:** read the announcement and abstract; select a term and physical scale to check.
2. **During the seminar:** record the question, method choice, quantitative result, uncertainty and one open question.
3. **During the tutorial:** compare interpretations; identify whether disagreement concerns facts, method or claim scope.
4. **Within 48 hours:** write a reflection and verify one claim against the cited primary source.
5. **At term end:** review recurring methods, research themes and career constraints; select one topic for deeper reading.
6. **Across the year:** retain summaries, questions and reflections. Do not share confidential or unpublished material outside the authorized course context.

## References

[1]: https://researchportal.hkust.edu.hk/en/courses/2025-26-fall-mspy6771-msc-physics-seminars-and-tutorials/ "HKUST Research Portal MSPY 6771 2025-26 Fall"
[2]: https://msphy.hkust.edu.hk/courses-offering "HKUST MSc Physics Courses Offering"
[5]: https://www.cambridge.org/core/books/uses-of-argument/ "Stephen Toulmin, The Uses of Argument"
[6]: https://www.jstor.org/stable/2333254 "Cox, Planning of Experiments"
[7]: https://press.uchicago.edu/ucp/books/book/chicago/S/bo13179781.html "Thomas S. Kuhn, The Structure of Scientific Revolutions"
[8]: https://global.oup.com/academic/product/how-the-laws-of-physics-lie-9780198247043 "Nancy Cartwright, How the Laws of Physics Lie"
[9]: https://doi.org/10.1214/ss/1009213726 "Breiman, Statistical Modeling: The Two Cultures"
[10]: https://doi.org/10.1093/biomet/29.3-4.291 "Neyman, Outline of a Theory of Statistical Estimation Based on the Classical Theory of Probability"
[11]: https://books.google.com/books?id=1wA2_2Wg6j0C "E. T. Jaynes, Probability Theory: The Logic of Science"
[12]: https://arxiv.org/ "arXiv scholarly preprint archive"
[13]: https://press.uchicago.edu/ucp/books/book/chicago/S/bo28451565.html "Robert K. Merton, The Sociology of Science"
[14]: https://doi.org/10.2307/1312134 "Gopen and Swan, The Science of Scientific Writing"
