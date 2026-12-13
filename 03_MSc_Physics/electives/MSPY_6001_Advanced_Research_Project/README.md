# MSPY 6001 — Advanced Research Project 高級研究項目

> **HKUST MSPY_6001_Advanced_Research_Project | advanced, requires full undergrad physics + math maturity**
> **Bilingual 深度自學檔案 · 中英對照**

## 導論 Introduction

本課程係碩士階段嘅獨立研究訓練：由提出可檢驗問題、做文獻定位、設計方法、取得同分析數據，去到寫成 thesis 並接受答辯。This capstone trains independent research end to end: a testable question, literature positioning, method design, data acquisition and analysis, a written thesis, and a defence.

原文定位保留：advanced, requires full undergrad physics + math maturity——即需要完整本科物理同數學成熟度，包括力學、電磁學、量子力學、統計力學、微積分、線性代數同數值方法。It assumes undergraduate mechanics, electromagnetism, quantum and statistical physics, calculus, linear algebra and numerical methods.

關鍵詞 Independent、Original、Thesis 唔係口號：獨立指你能自己判斷證據強弱，原創指貢獻相對已有文獻有增量，論文指把推理鏈完整、可重現咁呈現。Independent means judging evidence yourself; original means a demonstrable increment over prior work; thesis means presenting the full, reproducible chain of reasoning.

守恆定律、對稱性（Noether 1918）、近似方法同誤差分析仍然係底層工具，但研究項目嘅核心產出係「可信嘅新知識」，唔係做啱一條習題。Conservation laws, symmetry, approximation and error analysis remain the toolkit, but the deliverable is trustworthy new knowledge, not a correct homework answer.

本檔案嘅讀法：先掌握五個核心心智模型，再睇三個根本分歧點樣影響判斷，然後用十條深度理解問題自測，最後逐個 Deep Dive 深入並對照詳解。How to read: master the five mental models, see how the three fundamental disagreements shape judgement, self-test with ten deep-understanding questions, then work through each Deep Dive against the detailed solutions.

學習目標要可量度：讀完之後，你應該能夠寫出關鍵方程、講明每個符號嘅物理意義、估算數量級、指出模型失效條件，同埋設計一個可以分辨 competing explanations 嘅檢驗。Measurable goals: write the key equations, explain every symbol, estimate orders of magnitude, state failure conditions, and design a test that separates competing explanations.

```mermaid
graph TD
    A[核心心智模型 Mental models] --> B[根本分歧 Disagreements]
    B --> C[深度理解問題 Questions]
    C --> D[Deep Dive 深入]
    D --> E[詳解 Solutions]
    E --> F[應用與研究 Application]
```

## 問題 1：核心心智模型 Core Mental Models

**這個領域所有專家共享的 5 個核心心智模型是什麼？What are the 5 core mental models every expert shares?**

### 模型 1：A question must be falsifiable 問題必須可證偽

把好奇心收窄成有明確變量、範圍同失敗判準嘅問題；Popper 1959 強調理論要冒被反駁嘅風險先有科學內容。

Narrow curiosity into variables, scope and a failure criterion; Popper 1959 argued a claim earns scientific content by risking refutation.

具體例子 / Worked example: 例：唔好問「呢個材料好唔好」，要問「喺 300 K、1 kHz 下，損耗角正切係咪低過 0.01」。Example: not 'is this material good?' but 'is tan δ below 0.01 at 300 K and 1 kHz?'

點用呢個模型檢查自己：先講出佢預測咩、邊個量度可以推翻佢、邊個參數範圍入面佢失效；講唔出三樣，就只係背咗名詞。Self-check: state what it predicts, which measurement could refute it, and where it fails; otherwise you have memorised a label.

### 模型 2：Literature defines the increment 文獻定義增量

Originality 係相對概念：先畫出已有結果、方法同爭議嘅地圖，先知自己填邊個空白、推翻邊個假設或改進邊個精度。

Originality is relative: map prior results, methods and disputes first, then state which gap, assumption or precision you improve.

具體例子 / Worked example: Kuhn 1962 提醒範式會決定咩問題被視為重要；讀文獻同時要讀佢嘅盲點。Kuhn 1962 warned paradigms decide which questions count; read the blind spots too.

點用呢個模型檢查自己：先講出佢預測咩、邊個量度可以推翻佢、邊個參數範圍入面佢失效；講唔出三樣，就只係背咗名詞。Self-check: state what it predicts, which measurement could refute it, and where it fails; otherwise you have memorised a label.

### 模型 3：Model before measurement 先有模型，後有量度

每個量度背後都有模型：守恆量、對稱性、尺度估計同近似階數決定要量咩、精度要幾高、邊啲效應可忽略。

Every measurement hides a model: conserved quantities, symmetries, scale estimates and approximation order decide what to measure and how precisely.

具體例子 / Worked example: Noether 1918 將連續對稱性同守恆律綁埋，係檢查模型自洽嘅第一道閘。Noether 1918 tied continuous symmetry to conservation laws, a first self-consistency gate.

點用呢個模型檢查自己：先講出佢預測咩、邊個量度可以推翻佢、邊個參數範圍入面佢失效；講唔出三樣，就只係背咗名詞。Self-check: state what it predicts, which measurement could refute it, and where it fails; otherwise you have memorised a label.

### 模型 4：Uncertainty is part of the result 不確定度係結果一部分

隨機誤差、系統誤差同模型誤差要分開報；Fisher 1925 嘅推斷框架同現代誤差傳播都要求結果連同可信範圍一齊出現。

Report random, systematic and model error separately; Fisher 1925 and modern error propagation require a result to travel with its credible range.

具體例子 / Worked example: 冇誤差棒嘅數字唔係結果，只係讀數。A number without an uncertainty is a reading, not a result.

點用呢個模型檢查自己：先講出佢預測咩、邊個量度可以推翻佢、邊個參數範圍入面佢失效；講唔出三樣，就只係背咗名詞。Self-check: state what it predicts, which measurement could refute it, and where it fails; otherwise you have memorised a label.

### 模型 5：Reproducibility closes the loop 可重現性封閉迴路

Merton 1942 嘅科學規範（普遍性、公有性、無私利、有組織懷疑）落到實務就係原始數據、程式版本、校準紀錄同分析決策全部可追溯。

Merton 1942 norms become practice as traceable raw data, code versions, calibration records and analysis decisions.

具體例子 / Worked example: Ioannidis 2005 警告低檢定力加選擇性報告會令多數「發現」係假陽性；預先登記分析計劃係對策之一。Ioannidis 2005 warned low power plus selective reporting manufactures false positives; pre-registering analysis is one antidote.

點用呢個模型檢查自己：先講出佢預測咩、邊個量度可以推翻佢、邊個參數範圍入面佢失效；講唔出三樣，就只係背咗名詞。Self-check: state what it predicts, which measurement could refute it, and where it fails; otherwise you have memorised a label.

## 問題 2：根本分歧 Fundamental Disagreements

**專家在哪 3 個地方存在根本分歧？各方最強論點是什麼？Where do experts fundamentally disagree, and what is each side's strongest argument?**

### 分歧 1：Reductionist vs holistic 還原論 vs 整體論

- **甲方最強論點 Side A:** 還原派：由基本定律向上建構，控制變量、隔離機制先有因果解釋。Reductionists isolate mechanisms from fundamental laws upward for causal explanation.

- **乙方最強論點 Side B:** 整體派：涌現現象（相變、集體模式）唔可由單體性質直接預測，要用有效理論同尺度分離。Holists note emergent phases need effective theories and scale separation.

- **點裁決 Adjudication:** 裁決唔係哲學表態，而係睇邊個層次嘅模型喺目標精度內可預測、可證偽。The verdict is predictive: which level forecasts within target precision and can fail.

讀分歧時唔好急住站隊，要問：雙方用緊邊個定義、邊批數據、邊個精度範圍；好多爭論其實係定義同適用範圍唔同。Do not pick a side quickly; ask which definitions, data sets and precision ranges each side uses — many disputes are about scope, not facts.

### 分歧 2：Pure vs applied 純粹 vs 應用

- **甲方最強論點 Side A:** 純粹派：知識為本，問題價值在於揭示結構，例如對稱性破缺嘅分類。Pure research values revealing structure, e.g. classifying symmetry breaking.

- **乙方最強論點 Side B:** 應用派：以可交付性能為準，噪聲、成本、可靠性同製造公差同樣係物理。Applied work counts noise, cost, reliability and tolerances as physics too.

- **點裁決 Adjudication:** 好嘅項目要講明自己喺光譜邊度，同埋用咩判準算成功，唔好兩邊都 claim。State where the project sits and what counts as success; do not claim both ends.

讀分歧時唔好急住站隊，要問：雙方用緊邊個定義、邊批數據、邊個精度範圍；好多爭論其實係定義同適用範圍唔同。Do not pick a side quickly; ask which definitions, data sets and precision ranges each side uses — many disputes are about scope, not facts.

### 分歧 3：Confirmatory vs exploratory 確認性 vs 探索性

- **甲方最強論點 Side A:** 確認派：先寫低假設同分析計劃，先至睇數據，避免 p-hacking 同事後編故事。Confirmatory work pre-specifies hypotheses and analysis to avoid p-hacking.

- **乙方最強論點 Side B:** 探索派：新現象往往先以異常出現，Tukey 1977 嘅探索性數據分析主張先睇圖、先搵結構。Exploratory analysis, Tukey 1977, plots first and hunts structure before testing.

- **點裁決 Adjudication:** 成熟做法係分段：探索階段產生假設，確認階段用新數據或留出集檢驗，兩者唔好混用同一批數據。Explore to generate, then confirm on fresh or held-out data — never both on the same set.

讀分歧時唔好急住站隊，要問：雙方用緊邊個定義、邊批數據、邊個精度範圍；好多爭論其實係定義同適用範圍唔同。Do not pick a side quickly; ask which definitions, data sets and precision ranges each side uses — many disputes are about scope, not facts.

## 問題 3：深度理解問題 Deep-Understanding Questions

**生成 10 個能區分深度理解與死背知識的問題。Ten questions that distinguish deep understanding from memorisation.**

1. 點樣把一個寬泛興趣收窄成可證偽、有量度判準嘅研究問題？How do you narrow a broad interest into a falsifiable question with a measurable criterion?

2. 點證明你嘅工作係 Original，而唔係重做已有結果？How do you prove originality rather than repetition?

3. 設計實驗或模擬時，點決定精度要求同取樣數目？How do you set precision targets and sample size before collecting data?

4. 隨機誤差、系統誤差、模型誤差點樣分開估計同報告？How are random, systematic and model errors separated and reported?

5. 咩情況下近似（微擾、變分、數值離散）會由工具變成誤差來源？When does an approximation become the dominant error source?

6. 點用守恆律同對稱性做數據嘅自洽檢查？How do conservation laws and symmetry audit your data?

7. 結果同預期相反時，點分辨係新物理、儀器問題定分析錯誤？When results contradict expectations, how do you separate new physics, instrument faults and analysis bugs?

8. 點避免選擇性報告同 p-hacking，同時保留探索新現象嘅空間？How do you avoid selective reporting while keeping room for discovery?

9. Thesis 嘅論證結構應該點安排，先令審閱者信你嘅結論？How should a thesis argument be structured to earn a reviewer's trust?

10. 如果只有一半時間同預算，你會砍邊部分而唔傷結論可信度？With half the time and budget, what do you cut without damaging credibility?

答題要求：每題先畀結論，再畀推導或數量級估計，最後講失效條件同一個可檢驗後果；淨係寫定義唔合格。Answer format: conclusion first, then derivation or estimate, then failure conditions and one testable consequence; definitions alone do not pass.

## Deep Dive 1 — Framing the question and the literature gap 問題定位與文獻空白

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Research question | 研究問題 | Variables, scope, criterion | 變量、範圍、判準 |
| Literature map | 文獻地圖 | Who showed what, how well | 邊個用咩方法證明咗咩 |
| Gap statement | 空白陳述 | The specific unknown | 具體未知點 |
| Feasibility | 可行性 | Time, instruments, skills | 時間、儀器、技能 |

### 關鍵方程 Key equation

$$\text{Increment} = \text{Claim} - \text{Best prior result} \pm \text{Uncertainty}$$

讀方程嘅方法：逐個符號講單位同物理角色，再睇極限情況（參數去零、去無窮、溫度高低）方程點變，最後問邊一項喺實際系統入面最大。Read equations symbol by symbol with units, check limits, then ask which term dominates in a real system.

先寫一句問題，再寫一句「咩結果會令我放棄原假設」；寫唔出第二句，問題未成熟。Write the question, then the result that would make you abandon the hypothesis; if you cannot, it is not ready.

文獻回顧唔係逐篇摘要，而係按方法同結論分組，標出邊度互相矛盾、邊度只有一組人做過。Group literature by method and conclusion; flag contradictions and single-group claims.

Feynman 1974 嘅「貨物崇拜科學」警告：形式齊全但冇誠實面對反證，唔算科學。Feynman 1974 warned that form without honesty about contrary evidence is cargo-cult science.

可行性要量化：訊號大小、噪聲底、可用機時、樣本製備良率，全部估到數量級。Quantify feasibility: signal size, noise floor, instrument time, sample yield, all to order of magnitude.

常見誤解要主動排除：把近似當定律、把相關當因果、把單一樣本結果當普遍結論，都係呢個領域最常見嘅跌倒位。Actively exclude common traps: treating approximations as laws, correlation as causation, and single-sample results as universal.

實務檢查清單：參數有冇單位、數量級合唔合理、對照組係咩、誤差邊項最大、結論對假設敏唔敏感。Practical checklist: units, order of magnitude, controls, largest error term, sensitivity to assumptions.

```mermaid
graph TD
    A[興趣 Interest]-->B[收窄問題 Narrow question]
    B-->C[文獻地圖 Literature map]
    C-->D{有真空白? Real gap?}
    D-->|有 Yes|E[寫增量陳述 Increment]
    D-->|冇 No|B
```

## Deep Dive 2 — Model, scales and approximations 模型、尺度與近似

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Order of magnitude | 數量級估計 | Signal vs noise first | 先比訊號同噪聲 |
| Dimensionless groups | 無量綱群 | What actually controls it | 真正控制參數 |
| Perturbation | 微擾 | Small parameter named | 講明小參數 |
| Variational bound | 變分界 | One-sided guarantee | 單邊保證 |

### 關鍵方程 Key equation

$$\Pi_1 = f(\Pi_2,\Pi_3,\dots),\qquad \frac{\delta E}{E}\sim \epsilon^{n+1}$$

讀方程嘅方法：逐個符號講單位同物理角色，再睇極限情況（參數去零、去無窮、溫度高低）方程點變，最後問邊一項喺實際系統入面最大。Read equations symbol by symbol with units, check limits, then ask which term dominates in a real system.

量綱分析先行：把問題壓成少數無量綱群，參數掃描嘅維度即刻跌落嚟。Dimensional analysis compresses the problem into few dimensionless groups before any scan.

每個近似都要講明小參數係咩、下一階修正幾大；講唔出就唔係近似，係希望。Name the small parameter and next-order correction, or it is hope, not approximation.

守恆律（能量、動量、電荷）同對稱性係免費嘅檢查：模擬唔守恆，先修數值格式。Conservation and symmetry are free audits; a non-conserving simulation needs fixing first.

古典定量子、連續定離散，取決於作用量同 ħ 嘅比、波長同結構尺度嘅比，唔係口味。Classical vs quantum is decided by action versus ħ and wavelength versus structure size.

常見誤解要主動排除：把近似當定律、把相關當因果、把單一樣本結果當普遍結論，都係呢個領域最常見嘅跌倒位。Actively exclude common traps: treating approximations as laws, correlation as causation, and single-sample results as universal.

實務檢查清單：參數有冇單位、數量級合唔合理、對照組係咩、誤差邊項最大、結論對假設敏唔敏感。Practical checklist: units, order of magnitude, controls, largest error term, sensitivity to assumptions.

```mermaid
graph TD
    A[物理系統 System]-->B[尺度估計 Scales]
    B-->C[無量綱化 Nondimensionalise]
    C-->D{小參數? Small parameter?}
    D-->|有 Yes|E[微擾或變分 Perturbation]
    D-->|冇 No|F[全數值 Full numerics]
```

## Deep Dive 3 — Experimental and computational design 實驗與計算設計

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Control | 對照 | One variable at a time | 一次改一個變量 |
| Calibration | 校準 | Traceable reference | 可追溯標準 |
| Blind analysis | 盲分析 | Hide answer until frozen | 凍結前唔睇答案 |
| Convergence | 收斂 | Mesh and step tests | 網格與步長測試 |

### 關鍵方程 Key equation

$$\mathrm{SNR}=\frac{\text{signal}}{\sigma/\sqrt{N}},\qquad N \gtrsim \left(\frac{z\,\sigma}{\Delta}\right)^2$$

讀方程嘅方法：逐個符號講單位同物理角色，再睇極限情況（參數去零、去無窮、溫度高低）方程點變，最後問邊一項喺實際系統入面最大。Read equations symbol by symbol with units, check limits, then ask which term dominates in a real system.

取樣數目由效應大小 Δ、同噪聲 σ 決定，唔係由「做十次好似好多」決定。Sample size follows effect size and noise, not the feeling that ten runs is plenty.

對照組、隨機化順序、校準曲線要喺設計階段寫入，事後補唔返。Controls, randomised order and calibration belong in the design, not as afterthoughts.

計算項目同樣要做收斂測試：網格加密一倍、時間步減半，結論唔變先算數。Computational work needs mesh and timestep convergence before any conclusion counts.

盲分析（先凍結 cuts 先睇訊號區）係粒子物理畀成個學界嘅禮物。Blind analysis — freeze cuts before opening the signal region — is particle physics' gift to everyone.

常見誤解要主動排除：把近似當定律、把相關當因果、把單一樣本結果當普遍結論，都係呢個領域最常見嘅跌倒位。Actively exclude common traps: treating approximations as laws, correlation as causation, and single-sample results as universal.

實務檢查清單：參數有冇單位、數量級合唔合理、對照組係咩、誤差邊項最大、結論對假設敏唔敏感。Practical checklist: units, order of magnitude, controls, largest error term, sensitivity to assumptions.

```mermaid
graph TD
    A[假設 Hypothesis]-->B[設計對照 Controls]
    B-->C[校準 Calibrate]
    C-->D[取數 Acquire]
    D-->E{收斂或穩定? Stable?}
    E-->|否 No|B
    E-->|係 Yes|F[凍結分析 Freeze]
```

## Deep Dive 4 — Data analysis, statistics and systematics 數據分析與系統誤差

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Chi-square | 卡方 | Goodness of fit | 擬合優度 |
| Error propagation | 誤差傳播 | Correlations included | 計入相關性 |
| Systematics budget | 系統誤差預算 | Ranked contributions | 按大小排序 |
| Outliers | 離群值 | Pre-set rule only | 只跟預設規則 |

### 關鍵方程 Key equation

$$\chi^2=\sum_i\frac{(y_i-f(x_i))^2}{\sigma_i^2},\qquad \sigma_f^2=\sum_{jk}\frac{\partial f}{\partial x_j}\frac{\partial f}{\partial x_k}\mathrm{Cov}_{jk}$$

讀方程嘅方法：逐個符號講單位同物理角色，再睇極限情況（參數去零、去無窮、溫度高低）方程點變，最後問邊一項喺實際系統入面最大。Read equations symbol by symbol with units, check limits, then ask which term dominates in a real system.

χ²/自由度遠大過 1，代表模型錯或誤差低估，唔係「數據唔乖」。Reduced chi-square far above one means a wrong model or underestimated errors.

系統誤差要列預算表：邊項最大、點量度、點壓低；最大嗰項決定成個項目嘅上限。Rank systematics in a budget; the largest term caps the whole project.

相關性唔可以扮唔存在：共用校準嘅數據點誤差係綁埋一齊嘅。Shared calibration correlates errors; pretending independence shrinks error bars dishonestly.

Bayes 定頻率派唔係信仰問題，係要講明先驗同覆蓋率，畀讀者自己判斷。Bayesian or frequentist, state priors and coverage so readers can judge.

常見誤解要主動排除：把近似當定律、把相關當因果、把單一樣本結果當普遍結論，都係呢個領域最常見嘅跌倒位。Actively exclude common traps: treating approximations as laws, correlation as causation, and single-sample results as universal.

實務檢查清單：參數有冇單位、數量級合唔合理、對照組係咩、誤差邊項最大、結論對假設敏唔敏感。Practical checklist: units, order of magnitude, controls, largest error term, sensitivity to assumptions.

```mermaid
graph TD
    A[原始數據 Raw data]-->B[清洗規則 Cleaning rules]
    B-->C[擬合 Fit]
    C-->D{chi2 合理? Acceptable?}
    D-->|否 No|E[查系統誤差 Systematics]
    E-->C
    D-->|係 Yes|F[報結果加誤差 Report]
```

## Deep Dive 5 — Thesis, defence and reproducibility 論文、答辯與可重現性

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Argument arc | 論證弧線 | Question to answer | 由問題到答案 |
| Figure discipline | 圖表紀律 | One message per figure | 一圖一訊息 |
| Limitations | 限制 | Stated before asked | 被問前先講 |
| Archive | 存檔 | Data code versions | 數據程式版本 |

### 關鍵方程 Key equation

$$\text{Credibility} \propto \frac{\text{evidence} \times \text{transparency}}{\text{claims}}$$

讀方程嘅方法：逐個符號講單位同物理角色，再睇極限情況（參數去零、去無窮、溫度高低）方程點變，最後問邊一項喺實際系統入面最大。Read equations symbol by symbol with units, check limits, then ask which term dominates in a real system.

Thesis 結構跟論證走：問題、文獻、方法、結果、討論、限制，每章回答上一章留低嘅問題。Structure follows argument: question, literature, method, results, discussion, limitations.

每幅圖要有一句結論式標題；審閱者掃圖就應該讀到故事。Give each figure a conclusion-style caption; the story should read from figures alone.

限制同失敗嘗試要主動寫，答辯時被問出嚟同自己講出嚟，信任度差好遠。State limitations and failed attempts yourself; volunteered honesty earns trust.

存檔包括原始數據、分析程式版本、儀器設定同隨機種子，令第三者可以重跑。Archive raw data, code versions, settings and seeds so a third party can rerun everything.

常見誤解要主動排除：把近似當定律、把相關當因果、把單一樣本結果當普遍結論，都係呢個領域最常見嘅跌倒位。Actively exclude common traps: treating approximations as laws, correlation as causation, and single-sample results as universal.

實務檢查清單：參數有冇單位、數量級合唔合理、對照組係咩、誤差邊項最大、結論對假設敏唔敏感。Practical checklist: units, order of magnitude, controls, largest error term, sensitivity to assumptions.

```mermaid
graph TD
    A[結果 Results]-->B[論證弧線 Argument]
    B-->C[寫作 Writing]
    C-->D[內部審閱 Internal review]
    D-->E[答辯 Defence]
    E-->F[存檔 Archive]
```

## 詳解 Detailed Solutions

### 詳解 1：收窄問題

**題目 Question:** 點樣把一個寬泛興趣收窄成可證偽、有量度判準嘅研究問題？How do you narrow a broad interest into a falsifiable question with a measurable criterion?

先定系統、變量、範圍、判準四樣：例如「喺 77–300 K，呢個薄膜嘅電阻溫度係數係咪變號」。Fix system, variables, scope and criterion, e.g. whether the temperature coefficient changes sign between 77 and 300 K.

再寫失敗條件：咩量度結果會推翻假設。Then write the failure condition that would refute the hypothesis.

數量級估計要顯示效應大過噪聲，唔係問題要改細或儀器要升級。A scale estimate must show effect above noise, else shrink the question or upgrade the instrument.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 2：證明原創

**題目 Question:** 點證明你嘅工作係 Original，而唔係重做已有結果？How do you prove originality rather than repetition?

做一張對照表：已有工作嘅系統、方法、精度、結論，逐行對比你嘅增量。Build a comparison table of prior systems, methods, precision and conclusions against your increment.

增量可以係新系統、新方法、更高精度、或推翻舊假設，唔需要全新理論。The increment may be a new system, method, precision, or a refuted assumption.

引用要準確到頁同圖，唔好用稻草人版本嘅前人工作嚟襯托自己。Cite precisely; never inflate novelty against a straw-man version of prior work.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 3：精度與取樣

**題目 Question:** 設計實驗或模擬時，點決定精度要求同取樣數目？How do you set precision targets and sample size before collecting data?

由想分辨嘅效應 Δ 出發：需要 σ/√N ≪ Δ，倒推 N 同單次精度。Start from the effect Δ to resolve: require σ/√N well below Δ and solve for N and single-shot precision.

系統誤差唔會隨 N 下跌，所以精度預算要先分隨機同系統。Systematics do not fall with N, so budget random and systematic parts separately.

預留重做同壞數據嘅冗餘，計劃用 70% 時間完成核心量度。Plan core measurements in 70% of the time, leaving slack for repeats and failures.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 4：三種誤差

**題目 Question:** 隨機誤差、系統誤差、模型誤差點樣分開估計同報告？How are random, systematic and model errors separated and reported?

隨機誤差由重複量度嘅散布估計，跟 1/√N 下跌。Random error comes from repeat scatter and falls as 1/√N.

系統誤差由校準、漂移、環境耦合估計，要用對照實驗量度，唔係估。Systematics from calibration and drift must be measured with controls, not guessed.

模型誤差由換模型、加高階項睇結論郁幾多嚟估計。Model error is estimated by swapping models and adding higher-order terms.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 5：近似失效

**題目 Question:** 咩情況下近似（微擾、變分、數值離散）會由工具變成誤差來源？When does an approximation become the dominant error source?

當小參數唔再細，例如耦合常數近 1、或波長同結構同尺度，微擾級數開始發散。Perturbation fails when the small parameter approaches one or wavelength matches structure size.

徵兆包括下一階修正同主項同量級、結果對截斷階數敏感。Warning signs: next-order terms rival the leading term and results swing with truncation.

對策係換方法：變分、重整化、或全數值，並喺重疊區交叉驗證。Switch to variational, renormalisation or full numerics, cross-checking in overlap regimes.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 6：守恆與對稱檢查

**題目 Question:** 點用守恆律同對稱性做數據嘅自洽檢查？How do conservation laws and symmetry audit your data?

能量、動量、電荷、粒子數喺模擬入面要守恆到數值精度，唔守恆即係格式或邊界條件錯。Energy, momentum, charge and particle number must conserve to numerical precision.

實驗上，守恆律畀出免費嘅交叉檢查，例如入射同出射功率平衡。In experiments, power balance gives a free cross-check.

對稱性預測簡併同選擇定則；量到違反，先查儀器同樣本對稱性破缺。Symmetry predicts degeneracies and selection rules; violations point first to apparatus or sample asymmetry.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 7：結果相反

**題目 Question:** 結果同預期相反時，點分辨係新物理、儀器問題定分析錯誤？When results contradict expectations, how do you separate new physics, instrument faults and analysis bugs?

先重跑校準同對照，排除儀器漂移同樣本問題。First rerun calibration and controls to exclude drift and sample faults.

再用獨立方法或獨立分析程式重做，排除 bug。Then reproduce with an independent method or codebase to exclude bugs.

兩樣都過關，先至認真考慮新物理，而且要預測一個新嘅可檢驗後果。Only then entertain new physics, and demand a new testable consequence.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 8：避免選擇性報告

**題目 Question:** 點避免選擇性報告同 p-hacking，同時保留探索新現象嘅空間？How do you avoid selective reporting while keeping room for discovery?

分析前寫低假設、cuts 同統計方法，探索同確認分開數據集。Pre-specify hypotheses, cuts and statistics; separate exploration and confirmation data.

所有嘗試過嘅分析都要記錄，唔係只報顯著嗰個。Log every analysis tried, not only the significant one.

異常可以報告，但要標明係探索性發現，等待獨立確認。Anomalies may be reported if labelled exploratory pending independent confirmation.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 9：Thesis 結構

**題目 Question:** Thesis 嘅論證結構應該點安排，先令審閱者信你嘅結論？How should a thesis argument be structured to earn a reviewer's trust?

開頭一頁講清問題、增量、主要結果同限制，審閱者先有地圖。Open with question, increment, headline result and limitations on one page.

方法章要畀人重做得到，結果章只報事實，討論章先解釋。Methods must enable replication; results report facts; discussion interprets.

圖表按論證次序排，每幅圖一句結論，附誤差同樣本數。Order figures by argument, one conclusion each, with errors and sample sizes.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 10：砍半計劃

**題目 Question:** 如果只有一半時間同預算，你會砍邊部分而唔傷結論可信度？With half the time and budget, what do you cut without damaging credibility?

保核心量度同對照，砍參數掃描嘅密度同次要系統。Protect core measurements and controls; cut scan density and secondary systems.

精度目標可以放寬，但誤差分析唔可以砍，砍咗結論就冇可信度。Precision targets may relax; error analysis may not be cut.

早啲寫低縮減版嘅成功判準，避免中途無限延期。Define the reduced success criterion early to avoid endless drift.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

## 術語表 Glossary

| English | 中文 | Meaning | 意義 |
|---|---|---|---|
| Research question | 研究問題 | Variables, scope, criterion | 變量、範圍、判準 |
| Literature map | 文獻地圖 | Who showed what, how well | 邊個用咩方法證明咗咩 |
| Gap statement | 空白陳述 | The specific unknown | 具體未知點 |
| Feasibility | 可行性 | Time, instruments, skills | 時間、儀器、技能 |
| Order of magnitude | 數量級估計 | Signal vs noise first | 先比訊號同噪聲 |
| Dimensionless groups | 無量綱群 | What actually controls it | 真正控制參數 |
| Perturbation | 微擾 | Small parameter named | 講明小參數 |
| Variational bound | 變分界 | One-sided guarantee | 單邊保證 |
| Control | 對照 | One variable at a time | 一次改一個變量 |
| Calibration | 校準 | Traceable reference | 可追溯標準 |
| Blind analysis | 盲分析 | Hide answer until frozen | 凍結前唔睇答案 |
| Convergence | 收斂 | Mesh and step tests | 網格與步長測試 |
| Chi-square | 卡方 | Goodness of fit | 擬合優度 |
| Error propagation | 誤差傳播 | Correlations included | 計入相關性 |
| Systematics budget | 系統誤差預算 | Ranked contributions | 按大小排序 |
| Outliers | 離群值 | Pre-set rule only | 只跟預設規則 |
| Argument arc | 論證弧線 | Question to answer | 由問題到答案 |
| Figure discipline | 圖表紀律 | One message per figure | 一圖一訊息 |
| Limitations | 限制 | Stated before asked | 被問前先講 |
| Archive | 存檔 | Data code versions | 數據程式版本 |

術語表嘅用法唔係背誦，而係寫作同答辯時統一用詞；同一個概念喺成份文件入面只用一個中文譯名。Use the glossary for consistent terminology in writing and defence, one Chinese term per concept throughout.

## 關鍵文獻 Key References

| Citation | Contribution 貢獻 |
|---|---|
| Noether 1918 | 對稱性與守恆律 Symmetry and conservation laws |
| Fisher 1925 | 統計推斷基礎 Statistical inference |
| Merton 1942 | 科學規範 Norms of science |
| Popper 1959 | 可證偽性 Falsifiability |
| Kuhn 1962 | 範式 Paradigms |
| Tukey 1977 | 探索性數據分析 Exploratory data analysis |
| Feynman 1974 | 貨物崇拜科學 Cargo cult science |
| Ioannidis 2005 | 假陽性警告 False-positive warning |

讀文獻嘅次序建議：先讀回顧建立地圖，再讀原始論文睇證據點建立，最後讀批評同重現研究睇結論有幾穩。Read reviews for the map, originals for evidence construction, critiques and replications for robustness.

## 深度總結 Deep Insights Summary

1. 研究項目嘅產出係可信增量，唔係工作量。The deliverable is a credible increment, not effort.

2. 問題、模型、誤差、可重現性四樣缺一不可。Question, model, uncertainty and reproducibility are all mandatory.

3. 探索同確認要分開，誠實報告限制反而加分。Separate exploration from confirmation; honest limitations add credibility.

## 自學計劃 Study Plan

- 第一週：讀核心心智模型同導論，寫低每個模型嘅預測同失效條件。Week 1: mental models, with predictions and failure conditions written out.
- 第二週：逐個 Deep Dive 做方程推導同數量級估計，唔好跳步。Week 2: derivations and estimates for each Deep Dive, no skipped steps.
- 第三週：閉卷答十條深度理解問題，再對照詳解改錯。Week 3: answer the ten questions closed-book, then correct against solutions.
- 第四週：揀一篇關鍵文獻精讀，寫一頁批評：證據強弱、對照、限制。Week 4: critique one key paper on evidence, controls and limitations.
- 工具：Python（NumPy, SciPy, Matplotlib）做數值驗證同繪圖，結果要連同誤差一齊報告。Tools: Python with NumPy, SciPy, Matplotlib for numerical checks, reported with uncertainties.
- 產出：一份可以畀同行重現嘅小報告，包括問題、方法、結果、誤差同限制。Output: a reproducible mini-report with question, method, results, errors and limitations.

