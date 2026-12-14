# MPhil 7110 — Research Methods（研究方法）

> Physics MPhil/PhD Prep · Research design, measurement, statistics, reproducibility
> 物理研究型研究生預備 · 實驗設計、測量、統計與可重現性

本章把研究方法理解為一條由問題、設計、測量、分析到公開記錄的證據鏈。對物理研究而言，方法不只是論文最後交代的技術清單，而是決定數據能否回答問題、誤差能否被界定、結論能否被他人檢查的整體架構。一個設計良好的實驗即使結果為零，也能排除一部分參數空間；一個設計含糊的實驗即使得到醒目的顯著結果，也可能只是在放大選擇偏差、儀器漂移或分析自由度。

This chapter treats research methods as an evidence chain running from question, design, and measurement through analysis to the public record. For physics research, methods are not merely a technical list reported at the end of a paper; they are the overall structure that determines whether data can answer the question, whether errors can be bounded, and whether conclusions can be checked by others. A well-designed experiment can exclude part of parameter space even when its result is null, whereas an ill-defined experiment may merely amplify selection bias, instrumental drift, or analytic flexibility even when it produces a striking significant result.

原檔案把本課標示為「HKUST MPhil 7110」，並提到研究設計、假設生成、實驗規劃、倫理審查與可重現性，但沒有附上可核實的課程大綱、學分、評核方式或校方規例。因此本章保留這些主題，作為物理研究型研究生的自學框架，而不把原檔案的標籤寫成已核實的官方課程要求；凡涉及所屬院校的倫理、數據、學位或安全規定，學生仍須查閱當時有效的正式文件。

The original file labels this course “HKUST MPhil 7110” and mentions research design, hypothesis generation, experimental planning, ethics review, and reproducibility, but it provides no verifiable syllabus, credit value, assessment scheme, or institutional regulations. This chapter therefore retains those topics as a self-study framework for physics research postgraduates without presenting the original label as a verified official course requirement; for ethics, data, degree, or safety rules, students must still consult the formally applicable documents of their own institution.

原檔案中若干通用社會科學內容需要放回物理情境：隨機對照試驗並非所有物理實驗的範式，許多物理研究依靠對照量測、盲法分析、校準、交錯測量與系統誤差預算；涉及人類受試者時才需要相應的倫理審查，涉及激光、輻射、高壓、低溫、化學品或野外工作時，則另有實驗室安全與風險評估。原檔案列出的牛頓第二定律、光子能量與物理常數與研究方法本身無直接關係，本章不予保留，改以不確定度、檢定力、顯著性與貝葉斯更新等方法學方程為核心。

Several generic social-science elements in the original need to be placed back into a physics context: randomized controlled trials are not the paradigm for every physics experiment, and much physics research instead relies on control measurements, blind analysis, calibration, interleaved measurements, and systematic-uncertainty budgets; ethics review for human participants applies when people are involved, whereas lasers, radiation, high voltage, cryogenics, chemicals, or fieldwork require laboratory safety and risk assessment. Newton's second law, photon energy, and physical constants listed in the original have no direct bearing on research methods, so this chapter replaces them with methodological equations for uncertainty, power, significance, and Bayesian updating.

## 雙語關鍵概念表 Bilingual Key Concepts

| 中文概念 | English concept | 操作性定義 Operational meaning |
|---|---|---|
| 研究問題 | Research question | 可由觀察、實驗或計算區分的明確問題 |
| 假設 | Hypothesis | 對可觀測後果作出預測的陳述 |
| 零假設 | Null hypothesis | 用作比較基準的無效應或背景模型 |
| 備擇假設 | Alternative hypothesis | 與零假設競爭的效應模型 |
| 實驗設計 | Experimental design | 變量、對照、次序、重複與分析的事先安排 |
| 自變量 | Independent variable | 研究者主動改變或選取的條件 |
| 因變量 | Dependent variable | 被測量並用來檢驗預測的量 |
| 對照 | Control | 用來估計背景、漂移或非目標效應的比較條件 |
| 混雜因素 | Confounder | 同時影響條件與結果、造成假關聯的因素 |
| 隨機化 | Randomization | 以隨機次序或分配打散未知系統效應 |
| 盲法分析 | Blind analysis | 在固定選擇與方法前隱藏關鍵結果或標籤 |
| 校準 | Calibration | 建立儀器讀數與參考標準之間的關係 |
| 統計不確定度 | Statistical uncertainty | 有限樣本或隨機噪聲造成的不確定度 |
| 系統不確定度 | Systematic uncertainty | 模型、校準或裝置偏差造成的不確定度 |
| 標準誤差 | Standard error | 估計量抽樣分佈的標準差 |
| 置信區間 | Confidence interval | 由程序的長期覆蓋率定義的參數區間 |
| 可信區間 | Credible interval | 在給定先驗與數據下含指定後驗概率的區間 |
| 效應量 | Effect size | 效應大小的標準化或物理單位表示 |
| 統計檢定力 | Statistical power | 真效應存在時正確拒絕零假設的概率 |
| 第一類錯誤 | Type I error | 零假設為真時錯誤宣稱有效應 |
| 第二類錯誤 | Type II error | 真效應存在時未能偵測到它 |
| p 值 | p-value | 在零假設下得到至少同樣極端數據的概率 |
| 多重比較 | Multiple comparisons | 同時檢驗多個假設或搜尋多個位置 |
| 尋找效應 | Look-elsewhere effect | 在大範圍搜尋中偶然峰值變得更常見 |
| 預先註冊 | Preregistration | 在看結果前公開固定假設與分析計劃 |
| HARKing | Hypothesizing after results are known | 看到結果後才提出並假裝早已預測的假設 |
| p 值操弄 | p-hacking | 利用分析自由度追逐顯著結果 |
| 模擬 | Simulation | 以數學模型與數值方法生成預測或合成數據 |
| 驗證 | Verification | 檢查程式是否正確求解既定方程 |
| 確認 | Validation | 檢查模型是否足以代表真實系統 |
| 敏感度分析 | Sensitivity analysis | 量化結論對假設與參數改變的依賴 |
| 可重現性 | Reproducibility | 同一數據與方法得到同一結果 |
| 可複製性 | Replicability | 新數據與相近方法得到相容結論 |
| FAIR 原則 | FAIR principles | 可尋找、可存取、可互通、可再用 |
| 數據管理計劃 | Data management plan | 數據命名、備份、權限、保存與分享安排 |
| 研究誠信 | Research integrity | 誠實、嚴謹、透明與負責任地進行研究 |
| 利益衝突 | Conflict of interest | 個人或財務利益可能影響研究判斷的情況 |
| 預實驗 | Pilot study | 用小規模試行檢查流程、噪聲與可行性 |
| 里程碑 | Milestone | 可檢查的階段成果與完成準則 |
| 風險登記 | Risk register | 記錄風險、影響、緩解與備案的文件 |

## 五個核心心智模型 Five Core Mental Models

### 心智模型 1：設計先於分析，證據鏈不可事後補造

研究設計決定了數據最多能支持甚麼結論，統計分析只能在既有證據範圍內整理信息，不能把缺失的對照、未記錄的條件或受污染的樣本變成可靠證據。Maxwell (2013) 強調問題、概念框架、方法與效度威脅必須互相配合；搬到物理實驗，意思就是先寫清楚要區分的模型、預期訊號、主要背景、校準方法與失敗模式，再決定儀器和樣本量。若分析後才發現溫度漂移與處理條件完全重疊，再複雜的迴歸也無法分辨兩者，因為數據本身沒有提供獨立變化。

Research design determines the strongest conclusion the data can possibly support; statistical analysis can only organize information within the evidence already collected and cannot turn missing controls, unrecorded conditions, or contaminated samples into reliable evidence. Maxwell (2013) stresses that questions, conceptual framework, methods, and threats to validity must fit together; in a physics experiment, this means first specifying the models to be distinguished, the expected signal, the main backgrounds, the calibration method, and the failure modes, and only then choosing instruments and sample size. If temperature drift turns out to be perfectly aligned with the treatment condition, no elaborate regression can separate the two, because the data contain no independent variation.

因此，設計階段應主動尋找「甚麼結果會令我改變想法」以及「甚麼假象會模仿目標訊號」。前者避免研究只收集支持性證據，後者把對照、盲法、交錯次序與系統誤差檢查寫進流程。Popper (1959) 所說的可否證性在這裡不是哲學口號，而是操作要求：假設必須容許某些可觀測結果與它不相容，否則任何結果都能被事後解釋，實驗便失去區分力。

At the design stage, therefore, ask both “what result would change my mind?” and “what artefact could imitate the target signal?” The first prevents a study from collecting only supportive evidence; the second builds controls, blinding, interleaving, and systematic checks into the procedure. Falsifiability in Popper (1959) is not a philosophical slogan here but an operational requirement: a hypothesis must allow some observable outcomes to count against it, otherwise every result can be explained after the fact and the experiment loses discriminating power.

```mermaid
flowchart LR
    A[研究問題 Question] --> B[競爭模型 Rival models]
    B --> C[可觀測預測 Predictions]
    C --> D[對照與校準 Controls and calibration]
    D --> E[數據 Data]
    E --> F[預定分析 Planned analysis]
    F --> G{結果區分模型?}
    G -->|是 Yes| H[更新結論 Update conclusion]
    G -->|否 No| I[重新設計 Redesign]
```

### 心智模型 2：每一個數字都帶著誤差預算

物理測量不是讀出一個真值，而是用儀器、模型與有限樣本估計一個量。完整報告應同時交代估計值、統計不確定度、系統不確定度、相關性與適用條件；只寫小數位很多的平均值，會把精密度誤當準確度。JCGM (2008) 的測量不確定度框架要求把各來源轉換為標準不確定度並按敏感係數傳播，這使「誤差棒」成為可審核的預算，而不是裝飾。

A physics measurement does not simply read off a true value; it estimates a quantity using an instrument, a model, and a finite sample. A complete report states the estimate, statistical uncertainty, systematic uncertainty, correlations, and conditions of validity; a mean quoted to many decimal places confuses precision with accuracy. The measurement-uncertainty framework of JCGM (2008) converts each source to a standard uncertainty and propagates it through sensitivity coefficients, making error bars an auditable budget rather than decoration.

統計不確定度通常可藉增加獨立數據而下降，系統不確定度卻常有下限，例如校準標準、幾何模型或背景形狀的偏差不會因重複同一錯誤設置而消失。研究計劃因此要問：哪一項誤差主導總預算、哪一項可由更多數據改善、哪一項需要不同方法交叉檢查。若系統誤差已主導，盲目延長量測時間只會得到更精確但同樣偏移的答案。

Statistical uncertainty usually falls as independent data accumulate, whereas systematic uncertainty often has a floor: a biased calibration standard, geometry model, or background shape does not disappear when the same flawed setup is repeated. A research plan should therefore ask which term dominates the total budget, which term more data can improve, and which term needs cross-checking by a different method. If systematics already dominate, blindly extending the measurement only yields a more precise but equally shifted answer.

$$
u_c^2(y)=\sum_i \left(\frac{\partial f}{\partial x_i}\right)^2 u^2(x_i)
+2\sum_{i<j}\frac{\partial f}{\partial x_i}\frac{\partial f}{\partial x_j}u(x_i,x_j)
$$

### 心智模型 3：顯著性不是重要性，檢定力決定沉默的含義

p 值回答的是：在零假設與整個統計模型成立時，得到至少同樣極端數據的概率；它不是零假設為真的概率，也不是效應大小。Cohen (1988) 推動在收集數據前以效應量、顯著水準與檢定力規劃樣本量，正是為了避免把「不顯著」誤讀為「沒有效應」。若研究只有三成機會偵測預期效應，零結果幾乎不提供信息；若檢定力高且置信區間排除了有物理意義的效應，零結果才是有力的約束。

A p-value answers this question: assuming the null hypothesis and the whole statistical model, how probable are data at least as extreme as those observed? It is neither the probability that the null is true nor a measure of effect size. Cohen (1988) promoted planning sample size from effect size, significance level, and power before collecting data precisely to avoid misreading “not significant” as “no effect.” If a study has only a thirty percent chance of detecting the expected effect, a null result carries almost no information; if power is high and the confidence interval excludes physically meaningful effects, the null becomes a strong constraint.

同樣，顯著結果也必須回到物理單位：一個在十萬個樣本中顯著的千分之一變化，可能遠小於校準偏差，亦可能沒有理論或應用重要性。報告效應量、區間與系統誤差，能讓讀者判斷結果是「統計上可分辨」還是「物理上值得追蹤」。在粒子與天文搜尋中，局部顯著性還要考慮搜尋範圍，因為在許多位置逐一尋找峰值時，偶然峰值自然更常見，這就是尋找效應。

Likewise, a significant result must be returned to physical units: a change of one part in a thousand that is significant in a hundred thousand samples may be far smaller than calibration bias and may have no theoretical or practical importance. Reporting effect size, interval, and systematic uncertainty lets readers judge whether a result is merely statistically resolvable or physically worth pursuing. In particle and astronomy searches, local significance must also account for the search range, because chance peaks naturally become more common when many positions are scanned; this is the look-elsewhere effect.

$$
1-\beta = P(\text{reject }H_0 \mid \text{specified true effect})
$$

### 心智模型 4：模擬是帶假設的儀器，必須驗證與確認

模擬能探索無法直接量測的參數空間、預測訊號形狀、設計探測器與測試分析流程，但它不是免費的實驗。數值模擬至少有兩層問題：程式是否正確求解方程，稱為驗證；方程與邊界條件是否足以代表真實系統，稱為確認。網格加密、時間步長減半、守恆量檢查與解析極限比較屬於前者；與校準數據、獨立儀器或不同物理模型比較屬於後者。

Simulation can explore parameter space that cannot be measured directly, predict signal shapes, design detectors, and test analysis pipelines, but it is not a free experiment. Numerical simulation raises at least two questions: whether the code correctly solves the equations, called verification, and whether the equations and boundary conditions adequately represent the real system, called validation. Mesh refinement, halving time steps, conservation checks, and comparison with analytic limits belong to the first; comparison with calibration data, independent instruments, or alternative physical models belongs to the second.

模擬與實驗的關係應是閉環：模擬提出可區分的預測與最佳量測位置，實驗回報偏差，偏差再迫使模型修正或系統誤差擴大。若只調整模擬參數直到曲線貼合數據，卻不保留獨立測試集或報告調參自由度，貼合可能只是過擬合。合成數據亦可用來做注入測試，把已知訊號加入背景，檢查分析流程能否在不看真實答案的情況下回收它。

Simulation and experiment should form a closed loop: simulation proposes discriminating predictions and optimal measurement points, experiment reports discrepancies, and discrepancies force model revision or enlarged systematic uncertainty. If simulation parameters are tuned until curves match data without an independent test set or a report of tuning freedom, the match may be overfitting. Synthetic data can also be used for injection tests, adding a known signal to background to check whether the analysis pipeline recovers it without seeing the true answer.

```mermaid
flowchart TD
    A[物理模型 Physical model] --> B[數值求解 Numerical solver]
    B --> C[驗證 Verification]
    C --> D[預測與設計 Prediction and design]
    D --> E[實驗 Experiment]
    E --> F[比較與殘差 Comparison and residuals]
    F --> G{相容? Compatible?}
    G -->|是 Yes| H[縮小參數範圍 Constrain parameters]
    G -->|否 No| I[修正模型或系統誤差 Revise model or systematics]
    I --> A
```

### 心智模型 5：可重現性是研究產品的一部分，不是事後整理

Peng (2011) 區分可重現研究與獨立複製：前者要求同一數據與程式能重建結果，後者要求新數據支持相容結論。對研究生而言，最低標準是讓未來的自己能在數月後追溯每個圖表來自哪批原始數據、哪個程式版本、哪組參數與哪次校準。若這條鏈斷裂，結果即使正確也難以審核、修正或延伸。

Peng (2011) distinguishes reproducible research from independent replication: the former requires the same data and code to reconstruct the result, whereas the latter requires new data to support a compatible conclusion. For a research student, the minimum standard is that their future self, months later, can trace every figure to its raw data batch, code version, parameter set, and calibration. If that chain breaks, even a correct result becomes hard to audit, correct, or extend.

可重現性因此要從第一天設計：原始數據只讀保存、處理步驟腳本化、隨機種子記錄、環境與版本固定、實驗日誌與數據檔案互相連結、重要決策留下日期與理由。Wilkinson et al. (2016) 的 FAIR 原則進一步要求數據可尋找、可存取、可互通與可再用；但公開分享仍須服從私隱、安全、合作協議與知識產權限制，不能把「開放」理解為無條件公開一切。

Reproducibility must therefore be designed from day one: raw data preserved read-only, processing steps scripted, random seeds recorded, environments and versions pinned, laboratory notebooks linked to data files, and important decisions logged with dates and reasons. The FAIR principles of Wilkinson et al. (2016) further require data to be findable, accessible, interoperable, and reusable; public sharing must still respect privacy, safety, collaboration agreements, and intellectual-property constraints, so “open” does not mean unconditional release of everything.


## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧 1：探索性研究應否受確認性規則束縛

支持嚴格確認的一方認為，科學宣稱的可信度來自事先固定假設、樣本、排除準則與分析方法。Simmons et al. (2011) 顯示，即使零假設為真，選擇性報告、彈性停止與多重分析選擇也能大幅提高假陽性率；Nosek et al. (2018) 因此主張以預先註冊區分預測與事後發現。若研究者在看見峰值後才縮小搜尋範圍，再用同一批數據計算顯著性，名義 p 值便不再具有宣稱的錯誤率。

The strict confirmatory side argues that credibility comes from fixing hypotheses, sample, exclusion criteria, and analysis methods in advance. Simmons et al. (2011) showed that selective reporting, optional stopping, and multiple analytic choices can greatly inflate false-positive rates even when the null is true; Nosek et al. (2018) therefore advocate preregistration to distinguish prediction from post hoc discovery. If a researcher narrows the search range after seeing a peak and then computes significance on the same data, the nominal p-value no longer has its claimed error rate.

支持探索的一方則指出，許多物理發現始於異常、殘差圖案或儀器新能力，事先不可能列出所有值得追蹤的現象。若把探索一概視為不嚴謹，研究者只會檢驗最安全的已知問題，錯過新物理、材料相變或意外系統效應。探索的價值在於生成假設、估計效應與改進儀器；它不應被禁止，而應被誠實標示，並以新數據、保留樣本或獨立方法作確認。

The exploratory side replies that many physics discoveries begin with anomalies, residual patterns, or new instrumental capability, and no one can list every phenomenon worth pursuing in advance. Treating all exploration as unrigorous would confine researchers to the safest known questions and miss new physics, material phase transitions, or unexpected systematic effects. Exploration is valuable for generating hypotheses, estimating effects, and improving instruments; it should not be banned, but honestly labelled and then confirmed with new data, held-out samples, or independent methods.

兩邊最強的共同點是：證據等級取決於選擇過程是否被計入。探索結果可以非常重要，但不能借用確認性檢驗的錯誤率語言；確認性研究亦可保留探索性附錄，只要主要結論與事後觀察清楚分開。實務上可把數據分為開發集與確認集，或在解盲前凍結分析，再把解盲後的新想法留待下一輪數據。

The strongest common ground is that evidential status depends on whether the selection process is accounted for. Exploratory results can be highly important, but they cannot borrow the error-rate language of confirmatory tests; confirmatory studies can also include exploratory appendices, provided primary conclusions and post hoc observations are clearly separated. In practice, data can be split into development and confirmation sets, or analysis can be frozen before unblinding and new ideas after unblinding reserved for the next data round.

### 根本分歧 2：頻率學派檢驗還是貝葉斯推論

頻率學派一方強調錯誤率的長期控制：顯著水準、檢定力與置信區間都以重複抽樣程序定義，不需要為未知參數指定主觀先驗。Neyman and Pearson (1933) 的框架適合需要預先承諾決策規則的場景，例如探測器搜尋在解盲前規定發現門檻、背景估計與多重搜尋修正。它亦迫使研究者交代在零假設下犯錯的頻率，而不是只報告最有利的後驗故事。

The frequentist side emphasizes long-run error control: significance level, power, and confidence intervals are defined by repeated-sampling procedures and do not require a subjective prior for unknown parameters. The framework of Neyman and Pearson (1933) suits settings where decision rules must be committed in advance, such as detector searches that specify discovery thresholds, background estimation, and multiple-search corrections before unblinding. It also forces researchers to state how often they would err under the null rather than reporting only the most favourable posterior story.

貝葉斯一方則認為，研究者真正想知道的是在已有知識與新數據下，參數或模型現在有多可信。先驗不是任意偏見的同義詞，它可以編碼校準結果、理論限制與以往實驗；後驗分佈亦能直接給出參數落在某範圍的概率，並自然處理滋擾參數積分。只要先驗與似然公開、敏感度分析完整，讀者可以換上自己的先驗重新計算，這比隱藏在模型選擇中的非正式判斷更透明。

The Bayesian side argues that researchers really want to know how credible a parameter or model now is, given prior knowledge and new data. A prior is not synonymous with arbitrary prejudice; it can encode calibration results, theoretical constraints, and previous experiments, while the posterior distribution directly gives the probability that a parameter lies in a range and naturally marginalizes nuisance parameters. Provided priors and likelihoods are public and sensitivity analyses are complete, readers can substitute their own priors and recompute, which is more transparent than informal judgement hidden in model choice.

分歧的核心不是哪套數學永遠正確，而是問題與責任不同：頻率方法控制程序錯誤，貝葉斯方法量化條件信念。物理研究常同時使用兩者，例如以頻率方法設定發現門檻，以貝葉斯或似然方法報告參數約束。無論採用哪一套，都不能把 p 值誤讀為假設概率，也不能在看到結果後挑選先驗或檢驗來製造想要的結論。

The core disagreement is not which mathematics is eternally correct, but which question and responsibility are at stake: frequentist methods control procedural error, whereas Bayesian methods quantify conditional belief. Physics research often uses both, for example frequentist discovery thresholds alongside Bayesian or likelihood-based parameter constraints. Either way, a p-value must not be misread as a probability of the hypothesis, and priors or tests must not be chosen after seeing results to manufacture a desired conclusion.

$$
P(H\mid D)=\frac{P(D\mid H)P(H)}{P(D)}
$$

### 根本分歧 3：開放數據與程式應否成為預設

開放一方認為，公開數據、程式與材料能讓他人查錯、複製、再分析與教學，減少只報告顯著結果的發表偏差。Ioannidis (2005) 警告，在低檢定力、多重選擇與利益衝突下，已發表宣稱有相當比例可能為假；透明度不能自動保證真理，卻能提高錯誤被發現的機會。對公共資助研究而言，數據與程式亦是研究產品的一部分，而非作者私人財產的延伸。

The openness side argues that public data, code, and materials let others find errors, replicate, reanalyse, and teach, reducing publication bias toward significant results. Ioannidis (2005) warned that under low power, multiple choices, and conflicts of interest, a substantial fraction of published claims may be false; transparency does not guarantee truth, but it increases the chance that errors are found. For publicly funded research, data and code are also part of the research product rather than an extension of the author's private property.

謹慎一方則指出，原始數據可能含個人資料、商業機密、雙用途技術、合作方未公開結果或安全敏感細節；未經整理的數據傾倒亦可能造成誤讀，並把維護、文件與回應查詢的成本轉嫁給小型團隊。競爭激烈的領域中，過早公開還可能令投入多年建設儀器的團隊失去優先權。這些理由支持分級存取、禁運期、匿名化與受控資料室，而非簡單拒絕透明。

The cautious side notes that raw data may contain personal information, commercial secrets, dual-use technology, collaborators' unpublished results, or safety-sensitive details; dumping uncurated data can also invite misreading and shift maintenance, documentation, and query-answering costs onto small teams. In competitive fields, premature release may cost a team that spent years building an instrument its priority. These reasons support tiered access, embargoes, anonymization, and controlled data enclaves rather than simple refusal of transparency.

成熟的立場是「盡可能開放，必要時受控」：元數據、方法、分析程式與足以重建主要結果的處理後數據應盡量公開；受限制部分要說明理由、存取程序與保存期限。開放的單位不應只是檔案連結，而應包括數據字典、單位、校準版本、授權與已知限制，否則檔案存在卻無法使用，只是形式上的透明。

A mature position is “as open as possible, as controlled as necessary”: metadata, methods, analysis code, and processed data sufficient to reconstruct the main result should be public where possible, while restricted parts need stated reasons, access procedures, and retention periods. The unit of openness should not be merely a file link, but should include a data dictionary, units, calibration versions, licence, and known limitations; otherwise files exist but cannot be used, which is transparency in form only.

```mermaid
mindmap
  root((研究方法 Research Methods))
    設計 Design
      問題 Question
      對照 Controls
      盲法 Blinding
    測量 Measurement
      校準 Calibration
      不確定度 Uncertainty
      系統誤差 Systematics
    推論 Inference
      檢定力 Power
      效應量 Effect size
      貝葉斯 Bayesian
    模擬 Simulation
      驗證 Verification
      確認 Validation
    記錄 Record
      FAIR
      程式版本 Code version
      倫理 Ethics
```

## 十個深度問題 Ten Deep Questions

1. 若目標訊號與儀器漂移在時間上完全同步，甚麼設計改變能使兩者可分辨，而不是只靠統計模型假設？
   If the target signal and instrumental drift are perfectly synchronized in time, what design change makes them distinguishable rather than relying only on statistical model assumptions?

2. 怎樣為一個物理實驗寫預先註冊，使主要假設、排除準則、停止規則與系統誤差處理在解盲前固定，同時保留合理的探索空間？
   How should a physics experiment be preregistered so that the primary hypothesis, exclusion criteria, stopping rule, and systematic-uncertainty treatment are fixed before unblinding while retaining reasonable room for exploration?

3. 為甚麼效應量與置信區間通常比單獨的 p 值更能支持物理判斷，兩者在甚麼情況下仍不足夠？
   Why do effect size and confidence intervals usually support physical judgement better than a p-value alone, and when are they still insufficient?

4. 當系統不確定度已主導總誤差時，繼續增加樣本量、改進校準與採用獨立方法三者的優先次序應如何決定？
   When systematic uncertainty already dominates the total error, how should one prioritize more samples, better calibration, and an independent method?

5. 在大範圍參數搜尋中，局部顯著性與全域顯著性有何分別，尋找效應應如何以模擬或解析方法估計？
   In a broad parameter search, how do local and global significance differ, and how should the look-elsewhere effect be estimated by simulation or analytic methods?

6. 模擬與實驗不一致時，怎樣區分程式錯誤、數值誤差、物理模型缺失與實驗系統偏差？
   When simulation and experiment disagree, how can one distinguish coding error, numerical error, missing physics, and experimental systematic bias?

7. 甚麼情況下貝葉斯先驗是正當的既有知識，甚麼情況下它只是把結論預先寫入分析？
   When is a Bayesian prior legitimate prior knowledge, and when does it merely write the conclusion into the analysis in advance?

8. 複製失敗為甚麼不等於原結果必定錯誤，怎樣比較兩項研究的效應量、檢定力與條件差異？
   Why does a failed replication not imply that the original result must be wrong, and how should effect sizes, power, and differing conditions be compared?

9. 若研究涉及人類受試者、個人數據或危險裝置，倫理審查、安全評估與數據保護各自處理甚麼不同風險？
   If research involves human participants, personal data, or hazardous apparatus, what distinct risks do ethics review, safety assessment, and data protection each address?

10. 怎樣設計數據與程式管理，使三年後的另一位研究者能重建主要圖表，並知道哪些結果是確認性、哪些是探索性？
    How should data and code be managed so that another researcher three years later can reconstruct the main figures and know which results were confirmatory and which exploratory?


## Deep Dive 1：實驗設計、對照與混雜控制

好的物理實驗設計先把問題寫成可量測的對比：改變甚麼、保持甚麼、測量甚麼、預期差異多大、甚麼背景會模仿差異。原檔案提到的 FINER 準則——可行、有趣、新穎、合乎倫理、相關——來自臨床研究傳統 Hulley et al. (2013)，可借用作選題檢查，但物理研究還要加入可分辨性、系統誤差下限、儀器可用時間與安全邊界。問題再新穎，若預期效應比校準漂移小兩個數量級且無對照方法，仍不是可行的學位課題。

Good physics experimental design first writes the question as a measurable contrast: what is changed, what is held fixed, what is measured, how large the expected difference is, and what background could imitate it. The FINER criteria mentioned in the original—feasible, interesting, novel, ethical, and relevant—come from the clinical-research tradition of Hulley et al. (2013) and can serve as a topic-selection check, but physics research must add discriminability, systematic-uncertainty floors, instrument availability, and safety limits. However novel a question is, it is not a feasible degree project if the expected effect is two orders of magnitude below calibration drift and no control method exists.

對照不一定是「甚麼都不做」的一組樣本。物理實驗常用空白樣本、關閉訊號源、反轉磁場或極化、交換探測器位置、離峰頻率量測、已知標準樣品與合成訊號注入，目的都是在保持大部分系統條件不變時，只移除或反轉目標效應。對照越接近正式量測，越能暴露漂移與背景；但對照本身若引入新差異，例如空白樣本熱容量不同，便要量測並把差異納入系統誤差。

A control is not necessarily a sample in which “nothing is done.” Physics experiments commonly use blank samples, switching off the signal source, reversing magnetic field or polarization, swapping detector positions, off-peak frequency measurements, known standards, and synthetic signal injection, all to remove or reverse the target effect while keeping most system conditions unchanged. The closer the control is to the real measurement, the better it exposes drift and background; but if the control itself introduces a new difference, such as different heat capacity in a blank sample, that difference must be measured and included in systematic uncertainty.

隨機化與交錯次序處理的是未知時間效應。若先量完所有 A 條件再量所有 B 條件，室溫、激光功率或樣本老化的單調漂移會與條件差異混在一起；把 A 與 B 交錯、隨機排序或採用 ABBA 次序，能使線性漂移在平均上抵消，並讓殘餘漂移可被估計。隨機化不是儀式，它必須配合記錄實際次序與環境變量，否則事後仍無法檢查隨機化是否成功。

Randomization and interleaving address unknown time effects. If all A conditions are measured before all B conditions, monotonic drift in room temperature, laser power, or sample ageing becomes entangled with the condition difference; interleaving A and B, randomizing order, or using an ABBA sequence lets linear drift cancel on average and makes residual drift estimable. Randomization is not a ritual: the actual order and environmental variables must be recorded, otherwise one cannot later check whether randomization worked.

盲法分析在物理搜尋中尤其重要，因為選擇切點、背景模型與異常事件處理都有主觀自由度。研究者可在訊號區遮蔽、加入未知偏移或隱藏樣本標籤的情況下開發流程，先以對照區與模擬固定方法，再解盲主要結果。盲法不是不信任研究者，而是承認人類會無意中偏好「合理」或「令人興奮」的結果；把決策移到看見答案之前，能保護研究者自己的結論。

Blind analysis is especially important in physics searches because selection cuts, background models, and treatment of anomalous events all involve subjective freedom. Researchers can develop the pipeline with the signal region masked, an unknown offset added, or sample labels hidden, fixing methods on control regions and simulation before unblinding the main result. Blinding is not distrust of researchers; it recognizes that humans unconsciously prefer “reasonable” or “exciting” outcomes, and moving decisions before the answer is seen protects the researchers' own conclusions.

```mermaid
sequenceDiagram
    participant R as 研究者 Researcher
    participant P as 預先註冊 Preregistration
    participant D as 數據 Data
    participant A as 分析 Analysis
    R->>P: 固定假設與切點 Fix hypothesis and cuts
    R->>D: 收集對照與訊號區 Collect control and signal data
    D-->>A: 只開放對照區 Release control region only
    A->>A: 凍結流程 Freeze pipeline
    D-->>A: 解盲 Unblind
    A-->>R: 報告主要與探索結果 Report primary and exploratory results
```

預實驗的任務不是提前得到顯著結果，而是量測噪聲、漂移、失敗率、處理時間與安全邊界，並據此修正樣本量和流程。預實驗數據若用來選擇假設或切點，便不能無條件再用作確認證據；若要合併，必須在設計時說明並計入選擇效應。把預實驗寫成里程碑而非「試下先」，能避免學位計劃建立在未驗證的儀器假設上。

The purpose of a pilot study is not to obtain an early significant result, but to measure noise, drift, failure rates, processing time, and safety margins, then revise sample size and procedures accordingly. If pilot data are used to choose hypotheses or cuts, they cannot unconditionally be reused as confirmatory evidence; if they are to be combined, this must be specified in the design and selection effects accounted for. Writing the pilot as a milestone rather than “just trying it” prevents a degree plan from resting on unverified instrument assumptions.

## Deep Dive 2：測量不確定度、校準與誤差預算

測量模型把原始讀數連接到目標量，例如電壓、溫度、幾何尺寸與校準係數共同決定電阻率。Taylor (1997) 的誤差分析傳統強調先寫出函數關係，再判斷每個輸入量的不確定度如何傳播；現代做法還要處理相關性、非線性與分佈形狀。當模型高度非線性或輸入量不服從常態分佈時，蒙特卡洛傳播往往比一階近似更可靠，但前提是輸入分佈本身有依據。

A measurement model connects raw readings to the target quantity; for example, voltage, temperature, geometry, and calibration coefficients jointly determine resistivity. The error-analysis tradition of Taylor (1997) emphasizes writing the functional relation first and then judging how each input uncertainty propagates; modern practice must also handle correlations, nonlinearity, and distributional shape. When the model is strongly nonlinear or inputs are non-Gaussian, Monte Carlo propagation is often more reliable than first-order approximation, provided the input distributions themselves are justified.

校準不是把儀器調到看似正確，而是建立可追溯的比較鏈：工作儀器對照實驗室標準，實驗室標準對照更高層級標準，每一步都有不確定度與有效條件。校準曲線應覆蓋實際量測範圍，並檢查線性、遲滯、溫度依賴與長期漂移。若只在單一點校準，卻把結果外推到整個範圍，隱藏的系統誤差可能比統計噪聲大得多。

Calibration is not adjusting an instrument until it looks right; it establishes a traceable comparison chain in which the working instrument is compared with a laboratory standard and that standard with higher-level standards, each step carrying uncertainty and conditions of validity. Calibration curves should cover the actual measurement range and check linearity, hysteresis, temperature dependence, and long-term drift. Calibrating at a single point and extrapolating across the whole range can hide systematic errors far larger than statistical noise.

重複量測的平均值標準誤差只在量測近似獨立時才按樣本量平方根下降。若同一漂移、同一校準偏差或同一環境波動同時影響所有讀數，增加讀數只會重複同一偏差。設計時應區分獨立重複、技術重複與偽重複：同一樣本連續讀十次，不等於十個獨立樣本；同一模擬隨機種子跑十次，也不等於十次獨立模擬。

The standard error of a mean falls with the square root of sample size only when measurements are approximately independent. If the same drift, calibration bias, or environmental fluctuation affects all readings, more readings merely repeat the same bias. Designs should distinguish independent replication, technical replication, and pseudoreplication: reading the same sample ten times is not ten independent samples, and running the same simulation seed ten times is not ten independent simulations.

$$
\bar{x}=\frac{1}{n}\sum_{i=1}^{n}x_i,\qquad
u(\bar{x})=\frac{s}{\sqrt{n}}\quad\text{(independent measurements)}
$$

誤差預算表應列出來源、類型、大小、相關性、估計方法與緩解措施。把統計與系統不確定度分開報告有助讀者判斷更多數據是否有用；但在最終比較模型時，兩者通常要按適當方式合併，不能只挑較小的一項。若系統誤差以區間而非標準差形式給出，要說明轉換假設，避免把硬邊界與一倍標準差混為一談。

An uncertainty budget table should list source, type, magnitude, correlation, estimation method, and mitigation. Reporting statistical and systematic uncertainties separately helps readers judge whether more data would help; for final model comparison, however, they usually must be combined appropriately rather than selecting the smaller one. If a systematic uncertainty is given as an interval rather than a standard deviation, the conversion assumption must be stated so that hard bounds are not confused with one-standard-deviation errors.

| 來源 Source | 類型 Type | 估計方法 Estimation | 緩解 Mitigation |
|---|---|---|---|
| 計數噪聲 Counting noise | 統計 Statistical | 泊松或重複量測 | 增加獨立數據 |
| 校準係數 Calibration factor | 系統 Systematic | 標準樣品比較 | 定期再校準 |
| 溫度漂移 Temperature drift | 相關系統 Correlated | 環境監測與交錯量測 | 恆溫與 ABBA 次序 |
| 背景模型 Background model | 模型 Model | 替代模型比較 | 對照區約束 |
| 幾何尺寸 Geometry | 系統 Systematic | 多次量度與影像 | 獨立量度方法 |

## Deep Dive 3：統計顯著性、檢定力與多重搜尋

統計檢驗的完整陳述包括零假設、備擇方向、檢驗統計量、顯著水準、樣本或停止規則與多重比較處理。只寫「p 小於零點零五」省略了模型假設，也無法判斷結果是否經歷了選擇。Fisher (1925) 的顯著性檢驗與 Neyman and Pearson (1933) 的假設檢驗框架歷史上並不完全相同，現代實務常混合使用；研究生至少應知道 p 值、錯誤率與決策規則不是同一概念。

A complete statement of a statistical test includes the null hypothesis, alternative direction, test statistic, significance level, sample or stopping rule, and treatment of multiple comparisons. Writing only “p is less than 0.05” omits model assumptions and makes it impossible to judge whether the result survived selection. Fisher's (1925) significance testing and the hypothesis-testing framework of Neyman and Pearson (1933) were not historically identical, and modern practice often mixes them; research students should at least know that p-values, error rates, and decision rules are not the same concept.

檢定力分析需要在數據前指定值得偵測的最小效應。這個效應應來自理論預測、應用需求或先前研究，而不是為了讓樣本量看起來可行而事後挑選。若資源不足以偵測目標效應，誠實的選項包括改進儀器、縮小問題、採用更精確設計、合作收集數據，或把研究定位為探索與可行性研究；把低檢定力研究包裝成決定性檢驗，只會製造含糊零結果與誇大陽性結果。

Power analysis requires specifying, before data collection, the smallest effect worth detecting. That effect should come from theoretical prediction, practical need, or prior research, not be chosen afterwards to make the sample size look feasible. If resources cannot detect the target effect, honest options include improving the instrument, narrowing the question, adopting a more precise design, collaborating to collect data, or positioning the study as exploratory and feasibility work; packaging a low-power study as a decisive test only manufactures ambiguous nulls and exaggerated positives.

$$
n \approx \frac{2\left(z_{1-\alpha/2}+z_{1-\beta}\right)^2}{d^2}
\qquad\text{(per group, two-sample normal approximation)}
$$

多重比較的修正取決於宣稱的單位。若每個檢驗都可能成為獨立發現宣稱，控制整體第一類錯誤率的 Bonferroni 或 Holm 方法較合適；若目標是篩選一批候選結果並容許其中一部分為假，Benjamini and Hochberg (1995) 的錯誤發現率控制更貼切。物理搜尋還要把連續參數空間、不同通道與切點選擇計入全域顯著性，常用背景-only 模擬重複整個搜尋流程來估計偶然峰值分佈。

Multiple-comparison correction depends on the unit of claim. If each test could become an independent discovery claim, Bonferroni or Holm control of the familywise Type I error rate is appropriate; if the goal is screening a batch of candidates while tolerating some false ones, false-discovery-rate control by Benjamini and Hochberg (1995) fits better. Physics searches must also include continuous parameter space, different channels, and cut choices in global significance, often by repeating the entire search on background-only simulations to estimate the distribution of chance peaks.

$$
\alpha_{\text{Bonferroni}}=\frac{\alpha}{m},\qquad
P(\text{at least one false positive})=1-(1-\alpha)^m
$$

效應量報告應優先使用物理單位，例如能量位移、截面、電阻變化或溫度係數，標準化效應量則方便跨研究比較。置信區間顯示與數據相容的參數範圍，但其頻率學派含義是程序覆蓋率，不是「真值有九成半概率在此區間」；貝葉斯可信區間才在給定先驗下作後者陳述。把兩者混淆，會令讀者對證據強度產生錯誤直覺。

Effect sizes should be reported first in physical units, such as energy shift, cross section, resistance change, or temperature coefficient, with standardized effect sizes aiding comparison across studies. A confidence interval shows parameter values compatible with the data, but its frequentist meaning is procedural coverage, not “there is a ninety-five percent probability the true value is in this interval”; a Bayesian credible interval makes the latter statement given a prior. Confusing the two gives readers a false intuition about evidential strength.

```mermaid
stateDiagram-v2
    [*] --> Design
    Design: 設計 Design
    Pilot: 預實驗 Pilot
    Revise: 修訂 Revise
    FreezeAnalysis: 凍結分析 Freeze analysis
    CollectData: 收集數據 Collect data
    Unblind: 解盲 Unblind
    Report: 報告 Report
    FollowUp: 探索跟進 Exploratory follow-up
    Design --> Pilot
    Pilot --> Revise
    Revise --> FreezeAnalysis
    FreezeAnalysis --> CollectData
    CollectData --> Unblind
    Unblind --> Report
    Report --> FollowUp
    FollowUp --> Design
```


## Deep Dive 4：模擬與實驗的互校

模擬在研究計劃中至少有四種角色：預測訊號、優化設計、生成背景與測試分析。預測訊號時要交代模型假設與參數來源；優化設計時要避免只對單一假設模型最佳化而對真實變化脆弱；生成背景時要檢查尾部事件與罕見過程；測試分析時要使用與調參數據分開的合成樣本。四種角色的驗證標準不同，不能用一張貼合良好的曲線同時證明全部。

Simulation plays at least four roles in a research plan: predicting signals, optimizing design, generating backgrounds, and testing analysis. Signal prediction requires stating model assumptions and parameter sources; design optimization should avoid fragility to a single assumed model; background generation must check tail events and rare processes; analysis testing should use synthetic samples separate from tuning data. The validation standards for these four roles differ, and one well-fitting curve cannot prove all of them at once.

數值驗證包括網格與時間步長收斂、守恆律、對稱性、解析極限、不同求解器比較與程式單元測試。收斂不是把網格加密到圖形看似平滑，而是量化目標量隨解析度改變的幅度，並估計外推值與數值不確定度。若目標量對邊界條件或隨機種子高度敏感，這種敏感度本身就是結果的一部分，必須報告而非挑選最穩定的一次運行。

Numerical verification includes mesh and time-step convergence, conservation laws, symmetries, analytic limits, comparison of different solvers, and code unit tests. Convergence is not refining the mesh until a plot looks smooth; it is quantifying how the target quantity changes with resolution and estimating the extrapolated value and numerical uncertainty. If the target is highly sensitive to boundary conditions or random seed, that sensitivity is itself part of the result and must be reported rather than selecting the most stable run.

模型確認則要面對真實系統的複雜性：材料參數可能隨溫度改變，探測器響應可能非線性，邊界可能漏熱或反射，背景可能來自未建模的環境來源。確認數據應盡量獨立於調參數據，並覆蓋計劃宣稱的參數範圍；只在一個工作點貼合，不能保證外推到極端條件。殘差的結構比整體貼合指標更重要，因為系統性的波浪形殘差往往指出缺失物理，而非隨機噪聲。

Model validation confronts the complexity of real systems: material parameters may vary with temperature, detector response may be nonlinear, boundaries may leak heat or reflect, and backgrounds may come from unmodelled environmental sources. Validation data should be as independent as possible from tuning data and should cover the claimed parameter range; agreement at one operating point does not guarantee extrapolation to extreme conditions. Residual structure matters more than an overall goodness-of-fit number, because systematic wavy residuals often indicate missing physics rather than random noise.

$$
\chi^2=\sum_i \frac{(y_i-\hat{y}_i)^2}{\sigma_i^2},\qquad
r_i=\frac{y_i-\hat{y}_i}{\sigma_i}
$$

注入與回收測試把已知訊號加入真實或模擬背景，再以正式分析流程尋找它。這能估計偵測效率、參數偏差與覆蓋率，也能暴露切點對訊號形狀的意外依賴。若流程只能回收用來設計它的同一種訊號，卻對略有不同的訊號失效，研究結論的適用範圍便要收窄。模擬因此不是實驗的替代品，而是把假設變得可檢查的工具。

Injection-and-recovery tests add a known signal to real or simulated background and search for it with the formal analysis pipeline. They estimate detection efficiency, parameter bias, and coverage, and expose unexpected dependence of cuts on signal shape. If a pipeline recovers only the exact signal used to design it but fails on slightly different signals, the scope of the conclusion must narrow. Simulation is therefore not a substitute for experiment, but a tool for making assumptions checkable.

```mermaid
quadrantChart
    title 模擬與實驗證據定位 Evidence positioning
    x-axis 低模型依賴 Low model dependence --> 高模型依賴 High model dependence
    y-axis 低數據依賴 Low data dependence --> 高數據依賴 High data dependence
    quadrant-1 數據驅動搜尋 Data-driven search
    quadrant-2 直接量測 Direct measurement
    quadrant-3 解析估計 Analytic estimate
    quadrant-4 純模擬預測 Pure simulation prediction
    校準量測 Calibration: [0.25, 0.85]
    注入測試 Injection test: [0.55, 0.65]
    理論外推 Theory extrapolation: [0.85, 0.25]
```

## Deep Dive 5：可重現性、數據管理、倫理與項目規劃

數據管理應在收集前決定檔案命名、目錄結構、元數據、備份、權限與保存期限。原始數據一旦寫入便應保持只讀，任何清洗、篩選與轉換都由腳本生成新檔案，並記錄輸入版本與參數。實驗日誌要能回答何時、誰、用哪台儀器、甚麼設定、發生甚麼異常；若這些信息只存在研究者記憶中，數據的科學價值會隨人員離開而迅速流失。

Data management should decide file naming, directory structure, metadata, backup, permissions, and retention before collection begins. Raw data should remain read-only once written, with cleaning, selection, and transformation performed by scripts that generate new files and record input versions and parameters. The laboratory notebook should answer when, who, which instrument, what settings, and what anomalies occurred; if this information exists only in a researcher's memory, the scientific value of the data rapidly disappears when people leave.

程式管理同樣是研究方法的一部分。版本控制記錄每次改變的內容與理由，環境檔案固定套件版本，隨機種子與輸入檔雜湊值寫入輸出元數據，主要圖表應可由單一命令重建。Peng (2011) 所說的可重現性不是把程式碼堆上網，而是讓讀者能從數據與程式走到宣稱結果；缺少說明、單位或執行順序的程式碼庫，仍可能無法重建。

Code management is likewise part of research methods. Version control records the content and reason for each change, environment files pin package versions, random seeds and input-file hashes are written into output metadata, and main figures should be rebuildable by a single command. Reproducibility in Peng (2011) is not dumping code online, but enabling readers to travel from data and code to the claimed result; a repository without documentation, units, or execution order may still be impossible to reconstruct.

研究倫理與誠信涵蓋不捏造、不篡改、不剽竊、恰當署名、披露利益衝突、保護受試者與負責任使用資源。涉及人類受試者時，知情同意、風險與受益、私隱與退出權利是核心；涉及動物、病原體、輻射、激光、高壓或野外工作時，則要遵循相應審批與安全程序。原檔案把倫理審查寫成通用步驟，本章加以限定：審查類型取決於研究對象與風險，不能用同一張表格覆蓋所有物理研究。

Research ethics and integrity cover not fabricating, falsifying, or plagiarizing, appropriate authorship, disclosure of conflicts of interest, protection of participants, and responsible use of resources. With human participants, informed consent, risks and benefits, privacy, and the right to withdraw are central; with animals, pathogens, radiation, lasers, high voltage, or fieldwork, the corresponding approvals and safety procedures apply. The original treated ethics review as a generic step; this chapter qualifies it: the type of review depends on the research subjects and risks, and one form cannot cover all physics research.

項目規劃把科學問題翻譯成可檢查的里程碑：文獻與模型、預實驗、儀器校準、正式數據、分析凍結、解盲、寫作與備份安排。每個里程碑應有完成準則、依賴關係、風險與備案，例如探測器延遲時先完成模擬與校準，樣本製備失敗時轉向替代材料，數據率不足時重新評估檢定力。甘特圖的價值不在預測未來，而在暴露關鍵路徑與資源衝突。

Project planning translates a scientific question into checkable milestones: literature and modelling, pilot study, instrument calibration, formal data, analysis freeze, unblinding, writing, and backup arrangements. Each milestone should have completion criteria, dependencies, risks, and contingencies, such as completing simulation and calibration while a detector is delayed, switching to alternative materials if sample preparation fails, or reassessing power if the data rate is insufficient. The value of a Gantt chart is not predicting the future, but exposing the critical path and resource conflicts.

```mermaid
gantt
    title 研究項目規劃 Research project plan
    dateFormat YYYY-MM-DD
    section 設計 Design
    文獻與模型 Literature and model :a1, 2026-01-05, 30d
    預實驗 Pilot study :a2, after a1, 30d
    section 數據 Data
    校準 Calibration :b1, after a2, 21d
    正式量測 Formal measurement :b2, after b1, 45d
    section 分析 Analysis
    凍結流程 Freeze pipeline :c1, after b2, 14d
    解盲與寫作 Unblind and write :c2, after c1, 30d
```

研究提案應把上述元素壓縮成可審核的論證：問題為何重要、現有知識缺口在哪、方法如何區分競爭解釋、預期效應與誤差預算是否匹配、風險與備案是甚麼、成果將以甚麼形式保存與分享。原檔案建議提案包括摘要、背景、研究問題、方法、時間表與參考文獻，這個骨架仍然有用；但長度與格式應按所屬院校或資助機構的正式指引，不應把自學檔案的數字當成官方規定。

A research proposal compresses these elements into an auditable argument: why the question matters, where the knowledge gap lies, how the method distinguishes rival explanations, whether expected effect and uncertainty budget match, what risks and contingencies exist, and how outputs will be preserved and shared. The original proposal skeleton of abstract, background, research questions, methods, timeline, and references remains useful; length and format, however, should follow the formal guidance of the institution or funder, and numbers in a self-study file should not be treated as official rules.

```mermaid
timeline
    title 從問題到公開記錄 From question to public record
    設計 : 假設與對照
         : 檢定力與誤差預算
    執行 : 校準與預實驗
         : 正式數據與日誌
    分析 : 凍結流程
         : 解盲與敏感度檢查
    公開 : 數據與程式
         : 限制與後續問題
```


## 十道詳解 Ten Worked Solutions

### 詳解 1：乘積量的不確定度傳播

題目：電壓由電流與電阻相乘得到，電流相對標準不確定度為百分之二，電阻相對標準不確定度為百分之一點五，兩者獨立，名義電壓為十伏。求合成標準不確定度，並說明若兩者由同一校準源造成正相關，結果有何改變。

Problem: Voltage is the product of current and resistance. The relative standard uncertainty of current is two percent, that of resistance is one point five percent, the two are independent, and the nominal voltage is ten volts. Find the combined standard uncertainty and explain how positive correlation from a shared calibration source would change the result.

對乘積量，取對數微分可得相對不確定度平方相加。獨立時合成相對不確定度為根號下零點零二平方加零點零一五平方，即百分之二點五；乘以十伏，得到零點二五伏。若誤差正相關，傳播公式多出協方差項，合成不確定度大於零點二五伏，因為兩個輸入量傾向同方向偏移；若負相關，則可能部分抵消。報告時不能只寫零點二五伏，還要交代獨立性假設與校準來源。

For a product, logarithmic differentiation shows that squared relative uncertainties add. Under independence, the combined relative uncertainty is the square root of zero point zero two squared plus zero point zero one five squared, namely two point five percent; multiplied by ten volts, this gives zero point two five volts. With positive correlation, the propagation formula gains a covariance term and the combined uncertainty exceeds zero point two five volts because both inputs tend to shift in the same direction; negative correlation could partly cancel them. A report should state not only zero point two five volts, but also the independence assumption and calibration sources.

$$
\frac{u(V)}{V}=\sqrt{\left(\frac{u(I)}{I}\right)^2+\left(\frac{u(R)}{R}\right)^2}
=\sqrt{0.02^2+0.015^2}=0.025
$$

### 詳解 2：加權平均與一致性檢查

題目：三次獨立量測重力加速度，結果分別為九點八一正負零點零三、九點七九正負零點零二、九點八四正負零點零五，單位為米每二次方秒，不確定度為一倍標準差。求加權平均、其標準不確定度與卡方一致性。

Problem: Three independent measurements of gravitational acceleration give nine point eight one plus or minus zero point zero three, nine point seven nine plus or minus zero point zero two, and nine point eight four plus or minus zero point zero five metres per second squared, with one-standard-deviation uncertainties. Find the weighted mean, its standard uncertainty, and the chi-square consistency.

權重取不確定度平方的倒數，精確量測佔較大比重。計算得加權平均約九點八零一，標準不確定度約零點零一六；卡方約一點零，自由度為二，顯示三個結果在宣稱不確定度下相容。若卡方遠大於自由度，不能只取平均了事，應檢查是否有未計系統誤差、異常值或不確定度低估，並考慮擴大不確定度或分開報告不同方法。

Weights are inverse squared uncertainties, so precise measurements carry more weight. The weighted mean is about nine point eight zero one, its standard uncertainty about zero point zero one six, and chi-square about one point zero with two degrees of freedom, showing that the three results are compatible under their claimed uncertainties. If chi-square were far larger than the degrees of freedom, simply averaging would be inappropriate; one should check for unaccounted systematics, outliers, or underestimated uncertainties, and consider inflating uncertainties or reporting methods separately.

$$
\bar{g}=\frac{\sum_i g_i/\sigma_i^2}{\sum_i 1/\sigma_i^2}\approx 9.801,\qquad
u(\bar{g})=\sqrt{\frac{1}{\sum_i 1/\sigma_i^2}}\approx 0.016
$$

### 詳解 3：擬合殘差與卡方判讀

題目：五個數據點對模型的標準化殘差依次為零點五、負一點二、零點八、負零點三與一點五，模型已擬合兩個參數。計算卡方與自由度，並說明為甚麼還要看殘差圖案。

Problem: Standardized residuals of five data points relative to a model are zero point five, minus one point two, zero point eight, minus zero point three, and one point five, and the model has fitted two parameters. Compute chi-square and degrees of freedom, and explain why residual patterns still matter.

卡方是標準化殘差平方和，零點二五加一點四四加零點六四加零點零九加二點二五等於四點六七；自由度為數據點五減參數二，即三。卡方與自由度同量級，整體上不顯示強烈不相容，但若殘差隨能量呈系統波浪，即使卡方不高，也可能指出背景形狀或校準曲線有問題。反之，卡方過低可能表示不確定度被高估，或模型過度擬合噪聲。

Chi-square is the sum of squared standardized residuals: zero point two five plus one point four four plus zero point six four plus zero point zero nine plus two point two five equals four point six seven; degrees of freedom are five data points minus two parameters, namely three. Chi-square comparable to degrees of freedom shows no strong overall incompatibility, but if residuals wave systematically with energy, even a modest chi-square may indicate a background-shape or calibration-curve problem. Conversely, chi-square that is too low may mean uncertainties are overestimated or the model is overfitting noise.

$$
\chi^2=0.5^2+(-1.2)^2+0.8^2+(-0.3)^2+1.5^2=4.67,\qquad \nu=5-2=3
$$

### 詳解 4：計數實驗的近似顯著性

題目：某搜尋預期背景為一百個事件，實際觀測一百二十五個事件。先用高斯近似估計局部顯著性，再說明正式分析為何需要泊松模型、背景不確定度與全域修正。

Problem: A search expects one hundred background events and observes one hundred twenty-five. Estimate local significance with a Gaussian approximation, then explain why formal analysis needs a Poisson model, background uncertainty, and global correction.

背景計數的泊松標準差約為根號一百，即十；超出量二十五除以十，得到約二點五倍標準差的局部顯著性。這只是粗略估計，因為背景預期本身有系統不確定度，計數分佈亦不完全對稱。若搜尋掃描許多質量或頻率位置，某處出現二點五倍標準差峰值的機會遠高於單一預定位置，必須計算全域顯著性。Cowan et al. (2011) 的漸近公式在高能物理中常用，但適用條件仍要以模擬或精確計算檢查。

The Poisson standard deviation of the background count is about the square root of one hundred, namely ten; an excess of twenty-five divided by ten gives local significance of about two point five standard deviations. This is only rough, because the expected background has systematic uncertainty and the count distribution is not fully symmetric. If the search scans many mass or frequency positions, a two-point-five-sigma peak somewhere is far more likely than at one predetermined position, so global significance must be computed. The asymptotic formulae of Cowan et al. (2011) are common in high-energy physics, but their conditions still require checking by simulation or exact calculation.

$$
Z\approx\frac{N_{\text{obs}}-N_{\text{bg}}}{\sqrt{N_{\text{bg}}}}
=\frac{125-100}{\sqrt{100}}=2.5
$$

### 詳解 5：效應量、檢定力與樣本量

題目：兩組比較的標準化效應量為零點五，雙側顯著水準為零點零五，目標檢定力為零點八；其後改為效應量零點三、檢定力零點九。用常態近似估計每組樣本量，並解釋小效應為何代價高昂。

Problem: A two-group comparison has standardized effect size zero point five, two-sided significance level zero point zero five, and target power zero point eight; then change to effect size zero point three and power zero point nine. Use the normal approximation to estimate sample size per group and explain why small effects are costly.

第一種情況每組約需六十三，實務上常引用約六十四，因為精確 t 檢驗與整數取整略有差異。第二種情況每組約需二百三十四，總樣本約四百六十八。樣本量與效應量平方成反比，所以效應量由零點五降到零點三本身已使需求大幅上升，提高檢定力再進一步增加。這說明在物理實驗中，改進測量精密度或採用配對、交錯設計，有時比單純增加樣本更有效。

The first case needs about sixty-three per group, often quoted as about sixty-four because the exact t-test and integer rounding differ slightly. The second needs about two hundred thirty-four per group, or about four hundred sixty-eight in total. Sample size scales inversely with squared effect size, so reducing the effect from zero point five to zero point three already raises requirements sharply, and higher power raises them further. In physics experiments, improving measurement precision or using paired and interleaved designs can therefore be more effective than merely adding samples.

$$
n_1\approx\frac{2(1.96+0.842)^2}{0.5^2}\approx62.8,\qquad
n_2\approx\frac{2(1.96+1.282)^2}{0.3^2}\approx233.6
$$


### 詳解 6：多重檢驗與假陽性

題目：研究者進行二十個獨立檢驗，每個顯著水準為零點零五，假設所有零假設皆真。求至少出現一個假陽性的概率、Bonferroni 門檻，並與一百個檢驗的期望假陽性數比較。

Problem: A researcher performs twenty independent tests, each at significance level zero point zero five, assuming all null hypotheses are true. Find the probability of at least one false positive and the Bonferroni threshold, and compare with the expected number of false positives in one hundred tests.

二十個檢驗全不假陽性的概率為零點九五的二十次方，約零點三五八，因此至少一個假陽性的概率約零點六四二，遠高於單一檢驗的零點零五。Bonferroni 把每個檢驗門檻降為零點零五除以二十，即零點零零二五，以控制整體錯誤率。一百個檢驗的期望假陽性數為五，即使每個檢驗本身都正確執行。若檢驗不獨立，期望數仍按線性相加，但至少一個假陽性的概率要按相關結構計算。

The probability that none of twenty tests is a false positive is zero point nine five to the twentieth power, about zero point three five eight, so the probability of at least one false positive is about zero point six four two, far above the zero point zero five of a single test. Bonferroni lowers each threshold to zero point zero five divided by twenty, namely zero point zero zero two five, controlling the familywise error rate. One hundred tests have an expected five false positives even when every test is performed correctly. If tests are dependent, the expected count still adds linearly, but the probability of at least one false positive depends on the correlation structure.

$$
P(\geq1\text{ false positive})=1-0.95^{20}\approx0.642,\qquad
\alpha_{\text{Bonf}}=\frac{0.05}{20}=0.0025
$$

### 詳解 7：貝葉斯更新與基礎率

題目：某異常偵測方法對真訊號的敏感度為百分之九十，對無訊號情況的假陽性率為百分之五；事前估計真訊號出現概率為百分之一。當方法發出警報時，真訊號存在的後驗概率是多少？

Problem: An anomaly-detection method has ninety percent sensitivity to a true signal and a five percent false-positive rate when no signal is present; the prior probability of a true signal is one percent. When the method raises an alarm, what is the posterior probability that a true signal exists?

分子是真訊號且警報的概率，零點九乘零點零一等於零點零零九；分母再加無訊號但假警報的概率，零點零五乘零點九九等於零點零四九五，總和零點零五八五。後驗約零點一五四，即百分之十五點四。即使偵測方法看似準確，低基礎率仍使大多數警報為假。這正是罕見事件搜尋需要低假陽性率、獨立確認通道與謹慎先驗的原因。

The numerator is the probability of a true signal and an alarm, zero point nine times zero point zero one, equal to zero point zero zero nine; the denominator adds false alarms without signal, zero point zero five times zero point nine nine, equal to zero point zero four nine five, for a total of zero point zero five eight five. The posterior is about zero point one five four, or fifteen point four percent. Even an apparently accurate detector produces mostly false alarms when the base rate is low. This is why rare-event searches need low false-positive rates, independent confirmation channels, and careful priors.

$$
P(S\mid A)=\frac{0.90\times0.01}{0.90\times0.01+0.05\times0.99}
\approx0.154
$$

### 詳解 8：統計誤差下降而系統誤差形成下限

題目：某量測統計不確定度為百分之二，系統不確定度為百分之三，兩者獨立。求總不確定度；若數據量增至十六倍而系統誤差不變，新總不確定度是多少？

Problem: A measurement has two percent statistical uncertainty and three percent systematic uncertainty, independent of each other. Find the total uncertainty; if the amount of data increases sixteenfold while systematics remain unchanged, what is the new total?

初始總不確定度為根號下二平方加三平方，約百分之三點六一。數據量增至十六倍，統計不確定度按平方根下降至四分之一，即百分之零點五；新總不確定度為根號下零點五平方加三平方，約百分之三點零四。投入十六倍數據只改善約零點五七個百分點，因為系統誤差已主導。此時改進校準、背景模型或採用獨立方法，通常比延長量測更划算。

The initial total uncertainty is the square root of two squared plus three squared, about three point six one percent. Sixteen times more data reduces statistical uncertainty by a factor of four, to zero point five percent; the new total is the square root of zero point five squared plus three squared, about three point zero four percent. Sixteenfold data improves the total by only about zero point five seven percentage points because systematics dominate. Improving calibration, background modelling, or using an independent method is then usually more worthwhile than extending the measurement.

$$
u_{\text{tot}}=\sqrt{2^2+3^2}\approx3.61\%,\qquad
u'_{\text{tot}}=\sqrt{0.5^2+3^2}\approx3.04\%
$$

### 詳解 9：網格收斂與 Richardson 外推

題目：模擬在網格間距 h、h 除以二、h 除以四時，目標量分別為二點四零零、二點四六零、二點四七五。估計收斂階數與外推值，並說明還需要甚麼檢查。

Problem: A simulation gives target values two point four zero zero, two point four six zero, and two point four seven five at mesh spacings h, h over two, and h over four. Estimate the convergence order and extrapolated value, and state what further checks are needed.

相鄰差異由零點零六零降至零點零一五，比值為四；網格每次減半，誤差約按間距平方下降，因此收斂階數約為二。Richardson 外推把最細網格值加上差異除以三，得到二點四八零。這個估計假設已進入漸近收斂區且其他誤差可忽略；仍要檢查時間步長、邊界條件、迭代容差、隨機噪聲與物理模型敏感度，否則外推只是把數值誤差算得更精細，卻沒有證明模型代表真實系統。

Successive differences fall from zero point zero six zero to zero point zero one five, a ratio of four; with mesh halving each time, error falls approximately as spacing squared, so the convergence order is about two. Richardson extrapolation adds the last difference divided by three to the finest-grid value, giving two point four eight zero. This estimate assumes the asymptotic convergence regime has been reached and other errors are negligible; time step, boundary conditions, iterative tolerance, stochastic noise, and physical-model sensitivity still require checking, otherwise extrapolation merely computes numerical error more finely without proving that the model represents the real system.

$$
p=\log_2\left(\frac{2.460-2.400}{2.475-2.460}\right)=\log_2 4=2,\qquad
y_\infty\approx2.475+\frac{2.475-2.460}{2^2-1}=2.480
$$

### 詳解 10：用 ABBA 次序抵消線性漂移

題目：實驗比較 A 與 B 兩種條件，儀器有未知線性時間漂移。說明 ABBA 次序為何比 AABB 更能抵消漂移，並設計一份可重現的記錄清單。

Problem: An experiment compares conditions A and B while the instrument has unknown linear time drift. Explain why an ABBA sequence cancels drift better than AABB, and design a reproducible record checklist.

在等時間間隔下，ABBA 中 A 位於第一與第四時點，平均時間為二點五；B 位於第二與第三時點，平均時間同為二點五，因此線性漂移對兩組平均的貢獻相同，差值中抵消。AABB 中 A 平均時間為一點五，B 為三點五，漂移直接混入條件差異。ABBA 不能抵消非線性漂移或條件切換本身造成的瞬變，所以仍要記錄溫度、功率、切換時間與異常，並可隨機決定每輪以 ABBA 還是 BAAB 開始。

With equal time spacing, A occupies the first and fourth positions in ABBA, with mean time two point five, while B occupies the second and third, also with mean time two point five; linear drift therefore contributes equally to both group means and cancels in the difference. In AABB, the mean time of A is one point five and of B three point five, so drift mixes directly into the condition difference. ABBA cannot cancel nonlinear drift or transients caused by switching itself, so temperature, power, switching times, and anomalies must still be recorded, and each block can randomly start with ABBA or BAAB.

可重現記錄至少包括原始檔案名稱與雜湊值、條件次序、儀器設定、校準版本、環境量測、操作者、異常與排除理由、分析程式版本及隨機種子。排除準則應在看主要差值前固定；若事後發現故障，要保留原始記錄並同時報告含與不含該輪次的敏感度分析。這樣即使結論被質疑，其他人也能重建決策過程，而不是只看到最後平均值。

A reproducible record includes at least raw file names and hashes, condition order, instrument settings, calibration version, environmental measurements, operator, anomalies and exclusion reasons, analysis-code version, and random seed. Exclusion criteria should be fixed before seeing the primary difference; if a fault is discovered later, the raw record should be retained and sensitivity analyses reported with and without that block. Then, even if the conclusion is challenged, others can reconstruct the decision process rather than seeing only the final mean.

```mermaid
flowchart LR
    A1[A 第一次 First] --> B1[B 第一次 First]
    B1 --> B2[B 第二次 Second]
    B2 --> A2[A 第二次 Second]
    A2 --> M[比較平均 Compare means]
    M --> C[線性漂移抵消 Linear drift cancels]
```

## 總結與自學檢查 Summary and Self-Study Check

研究方法的核心不是背誦術語，而是能為每個宣稱回答四個問題：證據如何產生、誤差如何界定、選擇如何計入、他人如何重建。若設計沒有對照，分析再精巧也補不回缺失的比較；若誤差預算不完整，顯著性只是形式；若搜尋與調參過程不公開，名義錯誤率便不可信；若數據與程式鏈斷裂，結果便難以累積成知識。

The core of research methods is not memorizing terminology, but answering four questions for every claim: how was the evidence produced, how are errors bounded, how was selection accounted for, and how can others reconstruct the result? Without controls in the design, clever analysis cannot restore the missing comparison; without a complete uncertainty budget, significance is only formal; without disclosure of search and tuning, nominal error rates are not credible; and without an intact data-and-code chain, results cannot accumulate into knowledge.

自學時可選一個熟悉的物理實驗，逐項寫出研究問題、競爭模型、對照、校準、誤差預算、檢定力或敏感度、分析凍結點、模擬驗證、數據管理與倫理安全風險。再把同一實驗改寫成一頁預先註冊與一頁項目計劃，檢查兩份文件是否互相一致。這種練習比單獨計算 p 值更接近研究型學位真正要求的能力：把好奇心轉化為可檢查的證據。

For self-study, choose a familiar physics experiment and write out its research question, rival models, controls, calibration, uncertainty budget, power or sensitivity, analysis freeze point, simulation validation, data management, and ethics and safety risks. Then rewrite the same experiment as a one-page preregistration and a one-page project plan, checking whether the two documents agree. This exercise is closer than isolated p-value calculation to what a research degree actually requires: turning curiosity into checkable evidence.

## References

- Benjamini, Y., & Hochberg, Y. (1995). Controlling the false discovery rate: A practical and powerful approach to multiple testing. *Journal of the Royal Statistical Society: Series B*, 57(1), 289–300.
- Cohen, J. (1988). *Statistical Power Analysis for the Behavioral Sciences* (2nd ed.). Lawrence Erlbaum Associates.
- Cowan, G., Cranmer, K., Gross, E., & Vitells, O. (2011). Asymptotic formulae for likelihood-based tests of new physics. *The European Physical Journal C*, 71, 1554.
- Fisher, R. A. (1925). *Statistical Methods for Research Workers*. Oliver and Boyd.
- Hulley, S. B., Cummings, S. R., Browner, W. S., Grady, D. G., & Newman, T. B. (2013). *Designing Clinical Research* (4th ed.). Lippincott Williams & Wilkins.
- Ioannidis, J. P. A. (2005). Why most published research findings are false. *PLoS Medicine*, 2(8), e124.
- JCGM (2008). *Evaluation of Measurement Data — Guide to the Expression of Uncertainty in Measurement* (JCGM 100:2008). Joint Committee for Guides in Metrology.
- Maxwell, J. A. (2013). *Qualitative Research Design: An Interactive Approach* (3rd ed.). SAGE.
- Neyman, J., & Pearson, E. S. (1933). On the problem of the most efficient tests of statistical hypotheses. *Philosophical Transactions of the Royal Society A*, 231, 289–337.
- Nosek, B. A., Ebersole, C. R., DeHaven, A. C., & Mellor, D. T. (2018). The preregistration revolution. *Proceedings of the National Academy of Sciences*, 115(11), 2600–2606.
- Peng, R. D. (2011). Reproducible research in computational science. *Science*, 334(6060), 1226–1227.
- Popper, K. R. (1959). *The Logic of Scientific Discovery*. Hutchinson. (Original German edition 1934.)
- Simmons, J. P., Nelson, L. D., & Simonsohn, U. (2011). False-positive psychology: Undisclosed flexibility in data collection and analysis allows presenting anything as significant. *Psychological Science*, 22(11), 1359–1366.
- Taylor, J. R. (1997). *An Introduction to Error Analysis* (2nd ed.). University Science Books.
- Wilkinson, M. D., et al. (2016). The FAIR Guiding Principles for scientific data management and stewardship. *Scientific Data*, 3, 160018.
