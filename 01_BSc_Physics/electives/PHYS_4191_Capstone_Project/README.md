# PHYS 4191 — Capstone Project 畢業專題

> **HKUST PHYS 4191 Capstone Project | BSc Physics elective**
> Independent research: question, design, evidence, communication
> 獨立研究：提問、設計、證據與溝通
> **Bilingual deep-study file · 中英對照深度自學檔案**

Capstone 不是「做一份大功課」，而是第一次完整走完研究循環：提出可檢驗的問題、設計方法、取得證據、量化不確定度、面對反例、向同行溝通並接受質詢。原文模板把本課寫成泛泛物理口號（守恆律、對稱性），甚至混入無關的 $I=R\times T\times C$ 廣告公式——本重寫刪除該錯誤，回到專題本身：研究方法論、誤差分析、項目管理與學術誠信。物理內容由你的題目決定；方法紀律是共通的。

A capstone is not "doing one large assignment"; it is the first complete traversal of the research cycle: posing a testable question, designing a method, obtaining evidence, quantifying uncertainty, facing counterexamples, communicating with peers and accepting their questioning. The original template wrote this course as generic physics slogans (conservation laws, symmetry) and even mixed in the unrelated $I=R\times T\times C$ advertising formula — this rewrite removes that error and returns to the project itself: research methodology, error analysis, project management and academic integrity. The physics content is determined by your topic; the methodological discipline is common to all.

---

## Bilingual Concept Table 雙語概念表

| English | 中文 | Meaning 意義 |
|---|---|---|
| Research question | 研究問題 | Testable, bounded question 可檢驗、有邊界的問題 |
| Hypothesis | 假設 | Falsifiable prediction 可證偽的預測 |
| Literature review | 文獻回顧 | Map of prior work 前人工作地圖 |
| Experimental design | 實驗設計 | Controls, variables, replication 對照、變量、重複 |
| Systematic error | 系統誤差 | Bias shifting all results 使所有結果偏移的偏差 |
| Random error | 隨機誤差 | Scatter reduced by averaging 可由平均減小的散佈 |
| Uncertainty budget | 不確定度預算 | Itemised error sources 逐項誤差來源 |
| Calibration | 校準 | Compare against standard 與標準比對 |
| Reproducibility | 可重現性 | Others can repeat the result 他人可重複結果 |
| Data provenance | 數據溯源 | Origin and processing record 來源與處理記錄 |
| Statistical significance | 統計顯著性 | p-value under null hypothesis 虛無假設下的 p 值 |
| Effect size | 效應量 | Magnitude, not just significance 大小，非僅顯著性 |
| Peer review | 同行評審 | Expert scrutiny 專家審查 |
| Research ethics | 研究倫理 | Honesty, attribution, safety 誠實、歸屬、安全 |
| Milestone | 里程碑 | Dated deliverable 有日期的交付物 |
| Risk register | 風險登記 | Risks, likelihood, mitigation 風險、可能性、緩解 |
| Thesis / report | 論文／報告 | Structured argument 結構化論證 |
| Defence / viva | 答辯 | Oral examination 口頭答辯 |
| Negative result | 陰性結果 | Well-measured null is knowledge 量得好的零結果也是知識 |

---

## 1. Five Core Mental Models 五個核心心智模型

### Model 1 — A good question is half the project 好問題是專題的一半

問題須可檢驗、有邊界、在時間與設備內可答。「研究超導」不是問題；「在 X 樣品中，臨界溫度隨摻雜如何變，誤差多少」才是。Feynman（1974）警告自欺：首要原則是不欺騙自己，因為自己最容易被騙。

A question must be testable, bounded, and answerable within the available time and equipment. "Researching superconductivity" is not a question; "In sample X, how does the critical temperature change with doping, and with what error?" is. Feynman (1974) warned against self-deception: the first principle is not to fool yourself, because you are the easiest person to fool.

### Model 2 — Design before data 先設計，後數據

對照、盲法、隨機化、重複次數、停止規則，應在取數據前寫下。事後挑數據（p-hacking）使顯著性失效。預註冊（preregistration）是強力解藥。

Controls, blinding, randomisation, the number of repetitions and stopping rules should be written down before data are taken. Selecting data after the fact (p-hacking) invalidates significance. Preregistration is a powerful antidote.

### Model 3 — Uncertainty is a result, not an embarrassment 不確定度是結果，不是尷尬

每個數字連同不確定度與來源。誤差傳播：

Every number comes together with its uncertainty and its sources. Error propagation:

$$\sigma_f^2=\sum_i\left(\frac{\partial f}{\partial x_i}\right)^2\sigma_{x_i}^2 \tag{1}$$

（獨立誤差假設）驗算：$f=xy$，$x=10.0\pm0.1$，$y=2.00\pm0.02$，相對誤差各 $1\%$，$\sigma_f/f=\sqrt{1\%^2+1\%^2}=1.41\%$，$f=20.0\pm0.28$ ✓。

(Assuming independent errors) Check: $f=xy$, $x=10.0\pm0.1$, $y=2.00\pm0.02$, relative errors of $1\%$ each, $\sigma_f/f=\sqrt{1\%^2+1\%^2}=1.41\%$, $f=20.0\pm0.28$ ✓.

### Model 4 — Models are approximations with domains 模型是有適用域的近似

守恆律與對稱性（Noether, 1918：連續對稱 $\leftrightarrow$ 守恆量）是骨架，但專題成敗在近似是否適用：微擾、變分、數值離散各有誤差階。寫明適用域與失效模式。

Conservation laws and symmetry (Noether, 1918: continuous symmetry $\leftrightarrow$ conserved quantity) are the skeleton, but a project's success or failure lies in whether its approximations apply: perturbation theory, variational methods and numerical discretisation each have their own order of error. State the domain of applicability and the failure modes.

### Model 5 — Communication is part of the science 溝通是科學的一部分

圖、表、摘要、答辯不是包裝，而是讓他人檢驗你的證據鏈。無法清楚說明的結果，通常自己也未真正理解。

Figures, tables, the abstract and the defence are not packaging; they are how others check your chain of evidence. A result that cannot be explained clearly is usually one you do not yet truly understand yourself.

```mermaid
mindmap
  root((Capstone 畢業專題))
    Question 問題
      Testable 可檢驗
      Bounded 有邊界
    Design 設計
      Controls 對照
      Calibration 校準
    Evidence 證據
      Uncertainty 不確定度
      Replication 重複
    Communication 溝通
      Report 報告
      Defence 答辯
    Ethics 倫理
      Honesty 誠實
      Attribution 歸屬
```

---

## 2. Three Fundamental Disagreements 三個根本分歧

### Disagreement 1 — Reductionist vs holistic projects 還原論 vs 整體論題目

- **Reductionist 最強論點：** 分解為可控變量，因果清晰，本科時間內可完成，誤差可量化。

  **Reductionist, strongest argument:** decompose the problem into controllable variables, so causality is clear, it can be completed within undergraduate time, and the errors can be quantified.

- **Holistic 最強論點：** 涌現現象（相變、集體行為）不可由部分線性預測；過度簡化答非所問。

  **Holistic, strongest argument:** emergent phenomena (phase transitions, collective behaviour) cannot be linearly predicted from their parts; oversimplification answers the wrong question.

- **Synthesis：** 題目尺度匹配資源：還原方法研究整體問題的一個可測側面，並明言外推限制。

  **Synthesis:** match the scale of the topic to the resources: use reductionist methods to study one measurable aspect of a holistic problem, and state the extrapolation limits explicitly.

### Disagreement 2 — Pure vs applied topic 純粹 vs 應用題目

- **Pure：** 訓練理論深度，問題本身有趣，成果不依賴市場。

  **Pure:** it trains theoretical depth, the question itself is interesting, and the outcome does not depend on the market.

- **Applied：** 有外部判準（器件性能、劑量準確度），動機強，就業相關。

  **Applied:** it has external criteria (device performance, dose accuracy), strong motivation, and career relevance.

- **Synthesis：** 評分看研究紀律，不看題目標籤；選你能持續投入一學期、且導師能指導的題目。

  **Synthesis:** grading looks at research discipline, not the topic label; choose a topic you can sustain commitment to for a whole term and that your supervisor can supervise.

### Disagreement 3 — Novelty vs replication as capstone goal 創新 vs 重現

- **Novelty：** 專題應推進知識邊界，哪怕一小步；重做已知結果學不到提問。

  **Novelty:** a project should push the boundary of knowledge, even by one small step; redoing a known result teaches you nothing about formulating questions.

- **Replication：** 重現危機（Open Science Collaboration, 2015）顯示重現本身是科學貢獻；本科生重現經典實驗，誤差分析訓練紮實，風險低。

  **Replication:** the reproducibility crisis (Open Science Collaboration, 2015) shows that replication is itself a scientific contribution; an undergraduate replicating a classic experiment gets solid error-analysis training at low risk.

- **Synthesis：** 「重現加延伸」最佳：先重現已知結果校準方法，再推一步未知。

  **Synthesis:** "replication plus extension" is best: first replicate a known result to calibrate the method, then push one step into the unknown.

```mermaid
flowchart TD
    A[Topic idea 題目想法] --> B{Testable in one term? 一學期可檢驗}
    B -->|No 否| C[Narrow scope 收窄範圍]
    C --> B
    B -->|Yes 是| D{Equipment available? 設備齊全}
    D -->|No 否| E[Simulate or redesign 模擬或改設計]
    D -->|Yes 是| F[Write proposal 寫計劃書]
    F --> G[Milestones 里程碑]
```

---

## 3. Ten Deep Questions 十條深度問題

1. 你的研究問題如何證偽？什麼結果會令你放棄假設？

   How can your research question be falsified? What result would make you abandon the hypothesis?

2. 系統誤差與隨機誤差如何分別估計與減小？

   How are systematic error and random error each estimated and reduced?

3. 對照組設計排除了哪些替代解釋？

   Which alternative explanations does the control-group design exclude?

4. 樣本量／重複次數如何由功效分析決定？

   How is the sample size / number of repetitions determined by power analysis?

5. 校準鏈如何溯源到 SI 標準？

   How does the calibration chain trace back to SI standards?

6. 數據處理管線如何保證可重現（版本、種子、原始數據）？

   How does the data-processing pipeline guarantee reproducibility (versions, seeds, raw data)?

7. 陰性結果如何報告才有科學價值？

   How should a negative result be reported so that it has scientific value?

8. 模型近似的誤差階如何估計？

   How is the order of error of a model approximation estimated?

9. 圖表如何誠實呈現不確定度（誤差棒、殘差圖）？

   How do figures and tables honestly present uncertainty (error bars, residual plots)?

10. 答辯中被問倒時，如何區分「不知道」與「證據不足」？

    When stumped in the defence, how do you distinguish "I don't know" from "the evidence is insufficient"?

---

## 4. Five Deep Dives 五個深入探討

### Deep Dive 1 — Formulating the question and literature review 提問與文獻回顧

用 FINER 判準（Feasible, Interesting, Novel, Ethical, Relevant）篩題。文獻回顧不是摘要堆砌，而是地圖：誰測了什麼、用什麼方法、誤差多少、爭議在哪。引用須可查證，不捏造；二手引用要標明。Popper（1959）證偽主義提醒：問題的價值在它排除什麼。

Use the FINER criteria (Feasible, Interesting, Novel, Ethical, Relevant) to screen topics. A literature review is not a pile of abstracts but a map: who measured what, with what method, with what error, and where the disputes lie. Citations must be verifiable and never fabricated; secondary citations must be flagged as such. Popper's (1959) falsificationism is a reminder: the value of a question lies in what it excludes.

### Deep Dive 2 — Measurement, calibration and uncertainty budget 測量、校準與不確定度預算

列不確定度預算表：儀器分辨率、校準、環境漂移、讀數、模型。合成標準不確定度 $u_c=\sqrt{\sum u_i^2}$（獨立時）。擴展不確定度 $U=ku_c$，$k=2$ 約 95% 覆蓋（正態假設）。GUM（JCGM 100:2008）是國際指引。

List an uncertainty budget table: instrument resolution, calibration, environmental drift, readings and model. The combined standard uncertainty is $u_c=\sqrt{\sum u_i^2}$ (when the sources are independent). The expanded uncertainty is $U=ku_c$, with $k=2$ giving about 95% coverage (under a normal assumption). The GUM (JCGM 100:2008) is the international guide.

$$U=k\,u_c,\qquad u_c=\sqrt{\sum_i u_i^2} \tag{2}$$

驗算：$u_1=0.3,u_2=0.4\Rightarrow u_c=0.5$，$U(k=2)=1.0$ ✓（3-4-5 三角）。

Check: $u_1=0.3, u_2=0.4 \Rightarrow u_c=0.5$, and $U(k=2)=1.0$ ✓ (the 3-4-5 triangle).

```mermaid
sequenceDiagram
    participant S as Student 學生
    participant Sup as Supervisor 導師
    participant Lab as Laboratory 實驗室
    S->>Sup: Proposal 計劃書
    Sup->>S: Feedback 反饋
    S->>Lab: Calibration 校準
    Lab->>S: Data + uncertainty 數據與不確定度
    S->>Sup: Draft report 報告草稿
    Sup->>S: Defence questions 答辯問題
```

### Deep Dive 3 — Statistics without self-deception 不自欺的統計

$p<0.05$ 不是真理印章：多重比較、選擇性報告、HARKing（事後假設）都會膨脹假陽性。報告效應量與信賴區間；$\chi^2$ 擬合要看殘差結構，不只看數值。

$p<0.05$ is not a stamp of truth: multiple comparisons, selective reporting and HARKing (hypothesising after the results are known) all inflate false positives. Report effect sizes and confidence intervals; in a $\chi^2$ fit, examine the residual structure, not only the numerical value.

$$\chi^2=\sum_i\frac{(y_i-f(x_i))^2}{\sigma_i^2},\qquad \chi^2_{\mathrm{red}}=\frac{\chi^2}{N-p} \tag{3}$$

$\chi^2_{\mathrm{red}}\approx1$ 表示誤差估計與模型相容；$\gg1$ 模型不足或誤差低估；$\ll1$ 誤差高估。

$\chi^2_{\mathrm{red}}\approx1$ indicates that the error estimates and the model are compatible; $\gg1$ means the model is inadequate or the errors are underestimated; $\ll1$ means the errors are overestimated.

```mermaid
gantt
    title Capstone timeline 專題時間線（示意）
    dateFormat YYYY-MM-DD
    section Phase 階段
    Literature review 文獻 :2026-09-01, 28d
    Design and calibration 設計校準 :2026-09-29, 21d
    Data collection 取數據 :2026-10-20, 35d
    Analysis 分析 :2026-11-24, 21d
    Writing and defence 寫作答辯 :2026-12-15, 21d
```

### Deep Dive 4 — Computation and simulation projects 計算與模擬專題

數值專題同樣要驗證：收斂測試（步長減半）、守恆量監測、與解析極限比對、隨機種子記錄。蒙特卡洛誤差 $\sim1/\sqrt N$：精度提高十倍需百倍樣本——驗算：$N\to100N$，$\sigma\to\sigma/10$ ✓。代碼版本控制（git）與原始數據只讀保存。

Numerical projects need validation too: convergence tests (halving the step size), monitoring conserved quantities, comparison against analytic limits, and recording random seeds. Monte Carlo error scales as $\sim1/\sqrt N$: a tenfold gain in precision needs a hundredfold sample — check: $N\to100N$ gives $\sigma\to\sigma/10$ ✓. Keep code under version control (git) and preserve raw data read-only.

$$\sigma_{\bar x}=\frac{\sigma}{\sqrt N} \tag{4}$$

```mermaid
stateDiagram-v2
    [*] --> Proposal 計劃
    Proposal --> Design 設計
    Design --> Data 數據
    Data --> Analysis 分析
    Analysis --> Writing 寫作
    Analysis --> Design: flaw found 發現缺陷
    Writing --> Defence 答辯
    Defence --> [*]
```

### Deep Dive 5 — Writing, figures and defence 寫作、圖表與答辯

報告結構：摘要（問題、方法、結果、不確定度一句話）、引言、方法（可重現程度）、結果（圖先行）、討論（替代解釋、限制）、結論、參考文獻、附錄（原始數據位置）。圖：軸標籤連單位、誤差棒定義、圖注自足。答辯：先答問題本身，再補證據；不知道就說不知道並提出查證方法。

Report structure: abstract (question, method, result and uncertainty in one sentence), introduction, methods (to a reproducible standard), results (figures first), discussion (alternative explanations, limitations), conclusion, references, and an appendix (where the raw data are). Figures: axis labels with units, a definition of the error bars, and self-contained captions. Defence: answer the question itself first, then add the evidence; if you do not know, say so and propose how it could be checked.

```mermaid
classDiagram
    class CapstoneProject 專題 {
        +question 問題
        +method 方法
        +uncertainty 不確定度
        +defence 答辯
    }
    class Supervisor 導師
    class Examiner 考官
    CapstoneProject --> Supervisor : guided by 指導
    CapstoneProject --> Examiner : assessed by 評核
```

```mermaid
pie title Time allocation 時間分配（建議）
    "Literature 文獻" : 20
    "Design and data 設計與數據" : 40
    "Analysis 分析" : 20
    "Writing 寫作" : 20
```

---

## 5. Ten Numbered Solutions 十條編號詳解

1. **證偽條件：** 寫下「若測得 X 在誤差外偏離 Y，則假設被拒」；無證偽條件的題目是展示，不是研究。

   **Falsification condition:** write down "if X is measured to deviate from Y beyond the errors, the hypothesis is rejected"; a topic with no falsification condition is a display, not research.

2. **系統 vs 隨機：** 隨機誤差隨 $\sqrt N$ 減小；系統誤差不隨重複減小，靠校準、換方法、盲法控制。兩者分開報告。

   **Systematic vs random:** random error decreases as $\sqrt N$; systematic error does not decrease with repetition and is controlled by calibration, changing method, and blinding. Report the two separately.

3. **對照設計：** 每個對照排除一類替代解釋（環境、儀器漂移、選擇偏差）；列替代解釋清單逐一對應。

   **Control design:** each control excludes one class of alternative explanation (environment, instrument drift, selection bias); list the alternative explanations and match a control to each in turn.

4. **功效分析：** 由預期效應量與噪聲定 $N$；功效不足的研究即使「顯著」也多半誇大效應（winner's curse）。

   **Power analysis:** set $N$ from the expected effect size and the noise; an underpowered study, even when "significant", mostly exaggerates the effect (winner's curse).

5. **溯源鏈：** 儀器校準證書 $\to$ 國家標準 $\to$ SI 定義；斷鏈處的不確定度要入預算表。

   **Traceability chain:** instrument calibration certificate $\to$ national standard $\to$ SI definition; the uncertainty at any break in the chain must enter the budget table.

6. **可重現管線：** 原始數據只讀、處理腳本版本化、隨機種子固定、環境記錄；他人一鍵重跑得同一圖表。

   **Reproducible pipeline:** raw data read-only, processing scripts versioned, random seeds fixed, environment recorded; others can rerun it in one step and obtain the same figures and tables.

7. **陰性結果：** 報告上限（upper limit）與靈敏度；「未見效應，$|effect|<X$（95% CL）」是知識，「失敗」不是結論。

   **Negative result:** report an upper limit and the sensitivity; "no effect seen, $|effect|<X$ (95% CL)" is knowledge, whereas "failure" is not a conclusion.

8. **近似誤差：** 微擾估下一階大小、數值估離散階、變分給能量上界；誤差階寫進討論。

   **Approximation error:** in perturbation theory estimate the size of the next order, in numerics estimate the discretisation order, and variational methods give an upper bound on the energy; write the order of error into the discussion.

9. **誠實圖表：** 誤差棒定義（$1\sigma$ 或 95%）、殘差圖、不用截斷軸誤導、數據點不隱藏。

   **Honest figures and tables:** define the error bars ($1\sigma$ or 95%), show residual plots, do not mislead with truncated axes, and do not hide data points.

10. **答辯應對：** 區分事實錯誤（承認改正）、證據不足（提出補測）、範圍外問題（說明邊界）。Feynman 原則：不自欺。

    **Handling the defence:** distinguish a factual error (acknowledge and correct it), insufficient evidence (propose a supplementary measurement), and an out-of-scope question (state the boundary). The Feynman principle: do not fool yourself.

---

## 6. Scholars and References 學者與參考文獻

- Noether, E. (1918). Invariante Variationsprobleme. *Nachr. Ges. Wiss. Göttingen*, 235.
- Popper, K. (1959). *The Logic of Scientific Discovery*. Hutchinson.
- Feynman, R. P. (1974). Cargo cult science. Caltech commencement address.
- JCGM 100:2008. *Evaluation of measurement data — Guide to the expression of uncertainty in measurement (GUM)*.
- Open Science Collaboration (2015). Estimating the reproducibility of psychological science. *Science* 349, aac4716.
- Taylor, J. R. (1997). *An Introduction to Error Analysis*, 2nd ed. University Science Books.
- Bevington, P. R. & Robinson, D. K. (2003). *Data Reduction and Error Analysis*, 3rd ed. McGraw-Hill.
- Nosek, B. A. et al. (2018). The preregistration revolution. *PNAS* 115, 2600.

## 7. Study Checklist 學習清單

問題可證偽；設計先於數據；不確定度預算齊全；原始數據與腳本可重現；圖表誠實；答辯不自欺。六項做到，專題即達研究標準。

The question is falsifiable; design comes before data; the uncertainty budget is complete; raw data and scripts are reproducible; figures and tables are honest; the defence involves no self-deception. Achieve these six and the project meets research standards.

---

## 8. Worked Examples 例題詳解（中英對照）

例題一是不確定度預算的完整示範。假設測量重力加速度，單擺週期 $T=2\pi\sqrt{L/g}$，故 $g=4\pi^2L/T^2$。若 $L=1.000\pm0.001$ 米，$T=2.006\pm0.002$ 秒，計算得 $g\approx9.81$ 米每二次方秒。相對不確定度：長度貢獻百分之零點一，週期貢獻因平方而加倍，約百分之零點二，合成約百分之零點二二，即 $g=9.81\pm0.02$。關鍵不在數字，而在逐項列出來源並指出主導項是週期測量，改進應先改進計時而非量尺。

Example one is a complete uncertainty-budget demonstration. Measuring gravity with a pendulum, $T=2\pi\sqrt{L/g}$ so $g=4\pi^2L/T^2$. With $L=1.000\pm0.001$ m and $T=2.006\pm0.002$ s, $g\approx9.81\ \mathrm{m/s^2}$. Relative uncertainty: length contributes 0.1 percent, period contributes doubled through the square, about 0.2 percent, combined about 0.22 percent, so $g=9.81\pm0.02$. The point is not the number but itemising sources and identifying period timing as dominant, so improvement should target timing before the ruler.

例題二是功效與樣本量。假設預期效應為一個標準差，雙側檢驗顯著水平百分之五，功效百分之八十，每組約需十七個樣本（近似公式）。若只取五個樣本，即使測得顯著，效應估計也多半誇大。專題計劃書應寫出這類估算，證明設計有能力回答問題，而不是做完才發現靈敏度不足。

Example two concerns power and sample size. For an expected effect of one standard deviation, two-sided significance at five percent and eighty percent power, roughly seventeen samples per group are needed by approximate formulae. With only five samples, even a significant result likely exaggerates the effect. A capstone proposal should show such estimates, proving the design can answer the question rather than discovering afterwards that sensitivity was insufficient.

例題三是陰性結果的正確報告。搜尋某共振峰未見信號，不應寫實驗失敗，而應寫在給定靈敏度下峰強上限為某值，置信水平百分之九十五，並說明此上限排除哪類模型。陰性結果加靈敏度等於知識；陰性結果無靈敏度等於無資訊。評審看重前者。

Example three is correct reporting of a negative result. Failing to see a resonance peak should not be written as experimental failure, but as an upper limit on peak strength at stated sensitivity and ninety-five percent confidence, explaining which models this excludes. A negative result with sensitivity is knowledge; without sensitivity it is no information. Examiners value the former.

## 9. Common Pitfalls 常見誤區（中英對照）

第一個誤區是題目過大。一個學期只能回答一個窄問題；計劃書中出現三個以上獨立目標，通常意味每個都做不深。收窄不是退縮，而是把證據做到可信。導師最常給的建議就是收窄，學生最常抗拒的也是收窄，事後證明導師通常正確。

The first pitfall is an oversized topic. One term can answer one narrow question; three or more independent goals in a proposal usually means none will be done deeply. Narrowing is not retreat but making evidence credible. It is the advice supervisors give most and students resist most, and afterwards supervisors are usually right.

第二個誤區是先取數據後想分析。分析方法、排除準則與停止規則若在看過數據後才定，顯著性便失去意義。正確次序是設計、預註冊分析計劃、取數據、按計劃分析、探索性分析另行標明。探索可以啟發新假設，但不能冒充檢驗。

The second pitfall is collecting data before planning analysis. If methods, exclusion criteria and stopping rules are set after seeing data, significance loses meaning. The correct order is design, preregister the analysis plan, collect data, analyse as planned, and label exploratory analysis separately. Exploration can inspire new hypotheses but cannot masquerade as testing.

第三個誤區是把相關當因果、把顯著當重要。統計顯著只說效應不像零，效應量才說效應有多大、是否值得在意。報告必須同時給效應量、信賴區間與實際意義，缺一不可。

The third pitfall is treating correlation as causation and significance as importance. Statistical significance only says an effect is unlike zero; effect size says how large it is and whether it matters. Reports must give effect size, confidence interval and practical meaning together, none optional.

## 10. Project Management 項目管理（中英對照）

專題管理用風險登記表：列風險、可能性、影響與緩解措施。例如設備借用衝突、樣品製備失敗、代碼性能不足、導師出差。每一風險預先寫後備方案，學期中段不至於手足無措。里程碑設在可檢驗產出上，如校準完成、首組數據、分析管線跑通，而非讀完文獻這類不可檢驗狀態。

Manage the project with a risk register: risk, likelihood, impact and mitigation. Examples include equipment clashes, sample-preparation failure, code performance shortfalls and supervisor travel. Write fallbacks in advance so mid-term surprises do not paralyse. Set milestones on verifiable outputs such as calibration complete, first dataset, analysis pipeline running, not unverifiable states like literature finished.

時間分配的經驗法則是寫作預留至少五分之一學期，且從第一週開始寫方法與文獻部分，不要等數據齊全才動筆。圖表先行：每完成一組分析立即作圖，圖的缺陷會暴露分析缺陷。最後兩週只應修訂，不應產生新數據，否則答辯準備被擠壓。

A rule of thumb reserves at least one fifth of the term for writing, starting methods and literature in week one rather than waiting for complete data. Figures first: plot each analysis as soon as it is done, since figure defects expose analysis defects. The final two weeks should revise only, not generate new data, or defence preparation is squeezed.

## 11. Exam-Style Practice 練習（中英對照）

練習一：$f=x/y$，$x$ 與 $y$ 相對不確定度各百分之二，合成多少？答案：$\sqrt{2^2+2^2}\approx2.8$ 百分比。練習二：卡方簡化值為三，說明什麼？答案：模型不足或不確定度低估，須看殘差結構。練習三：為何預註冊能防假陽性？答案：固定假設與分析，消除事後選擇自由度。練習四：對照組的作用是什麼？答案：排除替代解釋，使因果推論成立。

Exercise one: for $f=x/y$ with two percent relative uncertainty in each, what is the combined value? Answer: $\sqrt{2^2+2^2}\approx2.8$ percent. Exercise two: what does reduced chi-squared of three indicate? Answer: model inadequacy or underestimated uncertainties; inspect residual structure. Exercise three: why does preregistration prevent false positives? Answer: it fixes hypotheses and analysis, removing post-hoc selection freedom. Exercise four: what do controls do? Answer: exclude alternative explanations so causal inference holds.

## 12. Further Reading 延伸閱讀（中英對照）

延伸閱讀：Taylor 的誤差分析入門最適合本科；GUM 指引是專業標準；Feynman 一九七四年演講談科學誠信，短而深刻；Open Science Collaboration 二零一五年重現研究顯示方法紀律的集體重要性。讀完四者，專題的方法骨架便完整，剩下的是在自己題目上實踐。

Further reading: Taylor on error analysis suits undergraduates best; the GUM guide is the professional standard; Feynman's 1974 address on scientific integrity is short and profound; the Open Science Collaboration 2015 reproducibility study shows the collective importance of methodological discipline. After these four, the methodological skeleton is complete; what remains is practising it on your own topic.

## 13. Presentation and Poster 匯報與海報（中英對照）

口頭匯報的結構應與報告一致但更精簡：問題一句、方法一圖、結果一圖連不確定度、限制一句、結論一句。聽眾記住的通常只有三點，設計時便選定三點，其餘放備份投影片應付提問。海報則要求自足：路人三分鐘能讀懂問題、方法與結論，圖大字少，聯絡與數據位置清楚。兩者共同原則是先講結論再給證據，不讓聽眾猜重點。

Oral presentation structure mirrors the report but leaner: one sentence for the question, one figure for method, one figure with uncertainty for results, one sentence each for limitations and conclusion. Audiences remember about three points, so choose three by design and keep the rest as backup slides for questions. A poster must be self-contained: a passer-by grasps question, method and conclusion in three minutes, with large figures, few words, and clear contact and data locations. Both share one principle: conclusion first, evidence after, never make the audience guess the point.

答辯準備的方法是預演反方：列出考官最可能質疑的五點，如樣本量、系統誤差、替代解釋、模型假設與外推範圍，逐點準備證據與誠實邊界。被問倒時先確認問題、再分清事實與推測、最後提出查證方法。鎮定與誠實比即興辯護更能贏得考官信任，因為答辯考的是研究判斷，不是口才表演。

Prepare for defence by rehearsing the opposition: list the five likeliest challenges, such as sample size, systematic error, alternative explanations, model assumptions and extrapolation scope, and prepare evidence and honest boundaries for each. When stumped, clarify the question, separate fact from speculation, and propose how to check. Calm honesty wins examiner trust more than improvised advocacy, because the viva tests research judgement, not rhetorical performance.

專題結束後應歸檔原始數據、分析腳本、實驗記錄與最終報告，註明版本與日期，使未來學生可接續工作。科學是接力，歸檔質量決定你的工作能否被引用與延伸。離開實驗室前清理樣品與設備狀態並交代未完成事項，是專業素養的一部分。

After the project, archive raw data, analysis scripts, lab records and the final report with versions and dates so future students can continue the work. Science is a relay; archive quality decides whether your work can be cited and extended. Clearing samples and equipment and handing over unfinished items before leaving the laboratory is part of professional conduct.

最後一句給畢業專題學生：把不確定度寫清楚、把原始數據保存好、把結論邊界說明白，你的專題便已達到科學標準，題目大小反而其次。研究品味由此養成，並陪伴整個學術生涯。

A final word for capstone students: state uncertainty clearly, preserve raw data well, and mark conclusion boundaries honestly, and your project meets scientific standards whatever its size. Research taste forms this way and accompanies a whole academic career.
