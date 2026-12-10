# MSDM — Capstone Project

> **HKUST MSDM 6980 | Computational Modeling and Simulation Project | 3 credits**
> **Deep Study Format · English / 繁體中文**

MSDM 6980 is an independent computational modeling and simulation research project supervised by a faculty member. HKUST requires students to summarize results in a short thesis and give an oral presentation. Enrollment requires approval by the course coordinator and supervisor. The curriculum lists the course as 3 credits.[1][2]

本課程是受指導的獨立計算建模與模擬研究專題，不是有統一每週章節的講授課。學生須以短論文整理研究成果，並作口頭報告；選課須經課程統籌人及指導老師批准。[1][2]

## Course purpose and demonstrable learning outcomes

The program curriculum provides preparation in scientific programming, stochastic processes, numerical methods, statistical machine learning, deep learning, and optimization. The official course page does not prescribe one prerequisite chain or a single model type for all projects. Prerequisites therefore depend on the research question and supervisor’s approval.[1]

學生應能把科學或工程問題化為可檢驗的研究問題，識別資料來源與單位，建立透明基準，並以符合實際用途的驗證方法評估模型。成果要交代數值誤差、不確定性和適用範圍，並留下足以重建主要分析的程式、參數與環境紀錄。這些是完成研究的實務能力，不是額外宣稱的官方評分規則。

A viable project question names the system, target quantity, comparison, and evaluation regime. “Use deep learning for fluid flow” is a broad topic. “Can a sparse polynomial model recover the damping coefficient from noisy oscillator measurements, and how does it compare with least squares on held-out trajectories?” is testable.

專題計畫先與指導老師確認範圍、資料權限、計算資源、里程碑和報告安排。將「建立一個模型」改寫為可以被支持或推翻的主張，並在最終測試之前界定比較方式。這樣能避免把程式完成誤當成研究結論。

At completion, a student should be able to:

1. Define a falsifiable computational research question and state its assumptions.
2. Document data provenance, units, sampling, exclusions, and possible leakage.
3. Implement a transparent baseline and a method suited to the evidence.
4. Separate model selection from final evaluation.
5. Quantify numerical and statistical uncertainty that could change the conclusion.
6. Compare outputs with physical constraints, limiting cases, or independent observations.
7. Preserve code, configuration, and data identifiers for reproducible analysis.
8. Explain the method, evidence, limitations, and conclusion in a short thesis and oral presentation.[1][2]

## Five mental models for computational research

### MM1 — A model is a claim about a system

A model maps inputs and assumptions to outputs. A dynamical system can be written as

$$\frac{d\mathbf{x}}{dt}=\mathbf{f}(\mathbf{x},\mathbf{u};\boldsymbol{\theta})+\boldsymbol{\eta}(t),$$

where \(\mathbf{x}\) is the state, \(\mathbf{u}\) is an input, \(\boldsymbol{\theta}\) is a parameter vector, and \(\boldsymbol{\eta}\) represents unresolved forcing or discrepancy. A learned map may interpolate observed pairs yet fail under a new intervention or operating regime. State the tested regime with every major claim.

Breiman (2001) distinguishes stochastic data models from algorithmic models that treat the data mechanism as unknown.[3] Mechanistic models can expose interpretable parameters; flexible predictors can capture patterns omitted from a mechanism. Neither choice alone proves that a model answers the scientific question.

模型是對系統行為的主張，不只是對訓練資料的曲線擬合。若輸入超出觀測範圍，訓練誤差低並不保證外插可信。報告要明確指出模型在哪些初始條件、控制輸入和參數範圍內接受檢驗。

### MM2 — Validation must resemble intended use

For observations \((x_i,y_i)\), empirical risk is often written

$$\widehat R(f)=\frac{1}{n}\sum_{i=1}^{n}\ell\!\left(y_i,f(x_i)\right).$$

Its value depends on the loss \(\ell\) and the sampling scheme. Randomly splitting adjacent time points can put near-duplicate states in train and test sets. To predict future time, use a chronological holdout. To predict unseen specimens, hold out specimens. To generalize to new spatial regions, hold out regions.

Hastie, Tibshirani, and Friedman (2009) discuss model assessment, bias–variance trade-offs, and cross-validation as statistical learning tools.[4] A test set repeatedly used to choose features or hyperparameters becomes part of model selection. Reserve final evidence for the claim after development choices are complete.

驗證設計應仿照模型日後面對的未知情境。時間序列按時間切分；同一試件的重複測量按試件分組。若測試集已反覆用來選模型，它便不再是獨立的最終測試。

### MM3 — Physical structure is information, but can be misspecified

For an equation-constrained model, define a residual

$$r(\mathbf{x},t;\boldsymbol{\theta})=\partial_t u+\mathcal{N}[u;\boldsymbol{\theta}].$$

A physics-informed objective may combine data, equation, and boundary losses:

$$\mathcal{L}(\boldsymbol{\theta})=\lambda_d\mathcal{L}_{data}+\lambda_r\mathcal{L}_{residual}+\lambda_b\mathcal{L}_{boundary}.$$

Raissi, Perdikaris, and Karniadakis (2019) describe neural networks trained with differential-equation residuals for forward and inverse problems.[5] Such structure can help with sparse data, but its usefulness depends on correct equations, boundary conditions, scales, and optimization. A small residual at sampled points is not proof of a physically accurate solution.

物理先驗可縮小可行解，例如質量守恆或邊界條件；錯誤先驗也可能把模型帶向錯誤答案。PINN 殘差只量度所寫方程在抽樣點的符合程度。應另以數值解、觀測資料或已知極限情況檢驗。[5]

### MM4 — Every numerical result has an error budget

Results may be affected by measurement noise, finite samples, parameter uncertainty, discretization, solver tolerance, and model discrepancy. Halve a mesh spacing \(h\) or a time step and check the change in a quantity of interest. For a method of order \(p\), leading discretization error often scales as \(O(h^p)\) in the asymptotic regime.

A Richardson-style estimate is

$$Q_0\approx Q_{h/2}+\frac{Q_{h/2}-Q_h}{2^p-1}.$$

It is meaningful only when the expected order applies and other error sources do not dominate. Report tolerances and resolution studies when they affect the conclusion.

數值輸出並非精確真值。量測噪音、有限樣本、離散化誤差和模型偏差可以同時存在。若結論隨網格或時間步長改變，應把這種不穩定性納入結果，而非只挑一個解析度呈現。

### MM5 — Reproducibility is part of the evidence

A result can be reconstructed when inputs, code, parameter settings, and environment are identified. A random seed alone does not ensure reproducibility across libraries or hardware. Record software versions, stable data identifiers or checksums, preprocessing, split indices, solver settings, and commands used to create figures.

Brunton, Proctor, and Kutz (2016) use sparse regression to identify parsimonious governing equations from dynamical data.[6] Their method also illustrates that a result depends on the candidate function library, derivative estimation, and sparsity threshold. Those choices belong in the research record.

可重現性讓讀者能沿著輸入、程式、參數到結果逐步核對。版本控制保存程式和設定；受限制資料則記錄來源、版本識別碼和存取方式。固定隨機種子有幫助，但不能取代環境與資料紀錄。

## Three defensible disagreements

### DG1 — Mechanistic equations or flexible prediction?

**Mechanistic position.** Encode conservation laws, constitutive relations, and interpretable parameters. Extrapolation can be useful when the mechanism is correct and identifiable.

**Algorithmic position.** Use flexible predictors when the observation mechanism is complex or incompletely known. Breiman (2001) argued for algorithmic models alongside traditional stochastic data models.[3]

**Tension.** A mechanistic model may be misspecified; a flexible predictor may work only inside the observed distribution. Compare both on the same target and split, then separate predictive accuracy from explanatory claims.

**機理模型立場：** 方程結構可表達守恆關係，參數有時對應物理量；錯誤機理假設會造成偏差。

**演算法模型立場：** 彈性模型可擷取複雜模式，但可能在觀測範圍以外失效。Breiman（2001）主張統計建模不應只依賴單一建模文化。[3]

**分歧焦點：** 在同一測試設計下比較預測表現，並分開陳述預測能力和機理解釋能力。

### DG2 — One holdout or cross-validation?

**Holdout position.** An untouched final set estimates performance for a defined use case and is easy to audit, but one split can have high sampling variability.

**Cross-validation position.** Repeated folds use limited data efficiently and expose split sensitivity. Fold construction must respect time ordering, groups, or dependence.[4]

**Tension.** Cross-validation leaks information if preprocessing or tuning occurs outside each training fold. Select the design from the data-generating structure and disclose how final evaluation was separated.

**留出集立場：** 獨立測試集清楚對應預定用途，但單次切分可能受樣本選擇影響。

**交叉驗證立場：** 多折能檢查切分敏感度並利用小樣本。標準化、特徵選擇和調參均須在各訓練折內完成，否則資訊會洩漏。

**分歧焦點：** 方法取決於資料依賴結構及研究問題，而非哪種分數較高。[4]

### DG3 — Flexible fit or sparse interpretable model?

**Flexible-fit position.** Rich basis functions and neural networks represent nonlinear structure that compact models miss, given representative evidence.

**Sparse-model position.** Compact equations are easier to inspect and may be more stable with limited measurements. SINDy selects a small set of candidate terms using sparse regression.[6]

**Tension.** Sparsity does not guarantee truth. Omitted terms, correlated features, noisy derivatives, or a poor function library can produce a concise but wrong equation. Compare held-out prediction, perturbation stability, and physical plausibility.

**彈性擬合立場：** 豐富函數族可表達複雜非線性，但亦可能追隨噪音。

**稀疏模型立場：** 少數項目提高可讀性，卻受候選函數庫、導數估計和資料品質影響。Brunton、Proctor 與 Kutz（2016）的 SINDy 展示以稀疏回歸識別動力學項。[6]

**分歧焦點：** 不能只按項目數判斷可信度；還要看留出表現、穩定性和物理合理性。

## Ten probing questions with worked answers

### Q1. What makes a capstone question testable?

A testable question specifies the system, observable, comparison, and evaluation regime. “Does an energy-conserving integrator reduce long-run Hamiltonian drift against explicit Euler at equal time-step cost?” identifies a system, metric, baseline, and cost condition.

Define the decision rule before the final comparison. “Reduces drift” could mean lower absolute energy error at a final time, smaller maximum drift, or better error-cost trade-off. A precise target prevents results from being selected after inspection.

可檢驗問題指出系統、測量量、比較對象和評估條件。若只寫「研究數值方法」，便無法判斷何種結果支持主張。先訂判定指標，可減少事後挑選有利結果。

### Q2. How should a student choose a baseline?

A baseline should be simple, relevant, and reproducible. For prediction it may be a mean, persistence forecast, linear regression, or empirical law. For a differential equation, use an analytic solution, trusted solver, or converged reference when available.

Use the same information and evaluation split for both methods. A sophisticated model beating a deliberately weak baseline does not establish value. Report baseline assumptions and compute cost with its error.

基準模型要簡單且有代表性。時間序列可用持續值預測；有解析解的微分方程可直接比較解析值。若方法只勝過明顯較弱的基準，便不足以證明研究價值。

### Q3. Why can data leakage invalidate a low test error?

Leakage occurs when information unavailable at prediction time affects training or selection. Examples include normalizing with all observations, using future values as features, or splitting repeated measurements from one specimen across train and test.

Leakage reduces independence between test data and fitting decisions. The reported error can then underestimate deployment error even if the code runs correctly. Fit transformations on training data only and split by the independent unit relevant to the claim.

資料洩漏是訓練或選模時使用預測當時不應知道的資訊。全資料標準化、使用未來值、或將同一試件的重複量測分到不同資料集，都可能令測試誤差過度樂觀。切分單位須配合研究主張。

### Q4. How can uncertainty change a model comparison?

A point estimate hides variation from observations, data splits, noise, and parameters. For paired predictions on the same cases, compare per-case differences \(d_i=\ell_i^{(A)}-\ell_i^{(B)}\), not only aggregate scores.

If uncertainty intervals include practically important gains and losses, the evidence does not support a stable ranking. Repeat stochastic simulations with justified seeds. For small experimental datasets, respect grouping and dependence in uncertainty calculations.

單一分數隱藏資料切分、量測噪音和參數估計的變異。比較模型時，在相同測試案例上計算配對損失差。若不確定區間同時涵蓋實質改善與惡化，便不應宣稱排序穩定。

### Q5. When is a physics-informed loss useful, and when can it mislead?

A residual penalty can encode known equations when observations are sparse or solutions must obey boundary conditions. A typical objective is \(\mathcal{L}=\mathcal{L}_{data}+\lambda_r\mathcal{L}_{PDE}\).[5]

It can mislead when the equation omits a process, units or scales are inconsistent, or one loss term dominates optimization. Compare with independent observations and conventional numerical methods. Tune weights using development data and report sensitivity.

物理殘差可在資料稀疏時加入可信方程。若方程漏掉機理、尺度不一致或損失權重失衡，模型仍會錯。應用獨立資料或傳統數值方法驗證，而非只看訓練殘差。[5]

### Q6. How can model error be separated from numerical error?

Verify the implementation on a known solution or invariant. Refine mesh, time step, solver tolerance, or quadrature order while holding model and data fixed. Material change in the target quantity indicates unresolved numerical effects.

Then compare the model with independent evidence. A converged simulation can still fail because its equations, boundary conditions, or constitutive law are incomplete. Report numerical verification separately from validation against observation.

先用已知解或守恆量檢查實作，再固定模型和資料，逐步細化網格或收緊容差。若結果仍明顯改變，數值誤差尚未受控。數值驗證和觀測驗證回答不同問題，應分開報告。

### Q7. What does a parameter estimate mean if several sets fit equally well?

This is an identifiability issue. Structural non-identifiability means ideal noiseless data cannot distinguish parameters. Practical non-identifiability means available data are too sparse or noisy.

Inspect profile loss, parameter correlations, or predictions under designed perturbations. A tight optimizer tolerance does not imply a known parameter. Report an uncertainty region when justified and distinguish parameter uncertainty from prediction uncertainty.

多組參數均能解釋資料，表示參數可能不可識別。最佳化器收斂精確不等於真實參數已知。要檢查損失剖面、參數相關性或能區分參數的新量測條件，並分開參數與預測不確定度。

### Q8. How should a student claim that a learned equation captures dynamics?

Go beyond a visually close trajectory. Report candidate terms, coefficients with units, derivative estimation, validation horizon, and performance on initial conditions not used for fitting. Test expected symmetries or invariants.

For SINDy, the library and sparsity threshold affect selected terms.[6] Perturb thresholds and data samples to assess stability. If only short trajectories agree, restrict the claim to that horizon rather than asserting a general law.

聲稱找回動力學方程不能只靠曲線相似。要列出候選項、係數及單位、導數估計方法和未參與擬合的初始條件。若方程對門檻或樣本敏感，結構便不穩定。[6]

### Q9. What belongs in a short thesis when the result is negative?

A negative result is informative if the question and protocol were defined, the method was checked, and the failure mechanism was analyzed. Report the evaluation rather than only the desired outcome. Distinguish “no improvement on this benchmark” from “the method cannot work.”

A concise thesis explains the question, context, data or model, methods, results, limitations, and conclusion. State what new evidence could change the conclusion, such as more independent observations or a corrected boundary condition.

只要研究問題明確、方法經檢查、失敗原因有分析，負面結果仍有資訊。應區分「此基準未見改善」和「方法在任何情況都無效」。論文須說明限制及可能改變結論的證據。

### Q10. How can an oral presentation make a technical result clear?

Begin with the scientific question. Introduce only equations needed to explain the method, then show evidence that directly tests the claim. Label axes with quantities and units, compare with a baseline, and explain uncertainty.

A useful sequence is question, model and assumptions, computational experiment, evidence, limitations, and conclusion. End by answering the research question. Keep supplementary derivations ready for questions.

報告先提出科學問題，再介紹理解方法所需的方程，最後展示直接檢驗主張的證據。圖表標明物理量和單位，展示基準和不確定性。結尾回答研究問題，不要加入新分析。

## Five deep dives

### Deep dive 1 — From phenomenon to falsifiable model

Choose the target of inference: a trajectory, constitutive parameter, forecast, or classification. Define the unit of analysis and observation conditions. Write a question whose answer may support, reject, or fail to distinguish alternatives. This ties the scientific issue to an observable.

A dynamical model \(\dot x=f(x,u;\theta)\) distinguishes state, input, and parameters. Changing the system boundary changes the meaning of its terms. Record which quantities are measured and which are latent so an inferred parameter is not presented as a direct measurement.

先決定推論目標是軌跡、材料參數、預測還是分類，再定義分析單位和觀測條件。動態模型 \(\dot x=f(x,u;\theta)\) 要分清狀態、輸入和參數；被推論的參數不一定是直接量得的物理量。

Write a one-page protocol: question, source, target, baseline, split, primary metric, numerical checks, and stopping rule. Agree on it with the supervisor before expensive runs. Exploration remains useful, but label exploratory results separately from the final comparison.

一頁研究規程記錄問題、資料來源、目標、基準、切分、主要指標、數值檢查和停止準則。大量計算前先與導師討論。探索性發現仍有價值，但要和最終比較分開標示。

### Deep dive 2 — Provenance, preprocessing, and leakage

For each dataset, record producer, collection method, units, sampling interval, known calibration, exclusions, and license. For simulated data, record equations, boundary and initial conditions, solver, resolution, and parameters. A bare CSV is not a sufficient scientific record.

Preprocessing belongs to the fitted model. Standardization uses \(z=(x-\mu_{train})/s_{train}\); estimate both quantities on training data only. Apply the fixed transform to validation and test data. Imputation, feature selection, and dimensionality reduction follow the same rule.

資料紀錄包括產生者、量測方式、單位、取樣間隔、校正、排除規則和授權。模擬資料還要記錄方程、初邊界條件、求解器、解析度和參數。標準化參數只由訓練資料估計，再套用於測試資料。

Respect temporal, spatial, and repeated-measurement structure. Forecasting calls for earlier-to-later splits. New-subject prediction calls for subject-level splits. Spatial extrapolation calls for contiguous held-out regions rather than scattered grid cells.

切分要保留時間、空間和重複測量結構。預測未來按時間切分；推廣至新受試者按受試者分組；空間外插則留出連續區域。隨機切分未必模擬真實用途。

### Deep dive 3 — Selection, metrics, and uncertainty

Choose a loss that reflects the cost of error. Mean squared error emphasizes large residuals; mean absolute error is less sensitive to outliers. If reporting normalized errors, justify the scale and also report errors in physical units.

For regression inspect residuals; for imbalanced classification report class-specific performance. For dynamics show error versus time and check phase or invariants when relevant. A single scalar rarely answers every scientific question.

誤差指標須配合錯誤成本。均方誤差放大大殘差；平均絕對誤差較不受極端值影響。無量綱化要交代尺度，並另報物理單位誤差。動態預測還需檢查誤差隨時間變化。

Use validation data or nested cross-validation for hyperparameter choices. After selecting a model, evaluate it on a locked final set or prespecified outer fold. Confidence intervals must respect independent sampling units; resampling correlated time points as if independent gives false precision.

調參只用驗證資料或巢狀交叉驗證。模型鎖定後才評估最終留出集。信賴區間須符合獨立抽樣單位；把相關時間點當作獨立樣本重抽會造成虛假的精確度。

### Deep dive 4 — Numerical verification and physical validation

Verification asks whether equations were solved correctly. Validation asks whether equations and assumptions represent the system for intended use. Code tests, manufactured solutions, conservation checks, and grid refinement support verification. Independent observations support validation.

For a numerical solution \(u_h\), check how a quantity changes under refinement. For an integrator, test stability and order on a known case. For an optimizer, use varied initial values and inspect residuals. These checks detect different failures and cannot be replaced by one score.

數值驗證問方程是否正確求解；物理驗證問方程和假設是否代表目標系統。程式測試、解析解、守恆檢查和網格收斂支援前者；獨立觀測支援後者。兩者不可互換。

A validation hierarchy starts with unit tests, then a canonical benchmark, project data, and finally a stress test. Stressors may include noise, parameter shift, altered boundaries, or missing inputs. Mark which tests represent intended use and which explore beyond it.

驗證可由單元測試、標準基準、專題資料逐步延伸至壓力測試。噪音、參數偏移、邊界變化和缺失輸入都可揭示脆弱性。要說明哪些測試符合預定用途，哪些屬外推探索。

### Deep dive 5 — Thesis, presentation, and reproducible handoff

A short thesis lets readers identify the question, assumptions, computation checks, evidence, and limits of the conclusion. Its methods identify software and data versions, parameter settings, and evaluation protocol.

Separate raw inputs, derived data, code, configuration, and outputs. Never overwrite raw measurements. Include a clean setup command and commands that regenerate key figures or tables. Keep credentials and personal data outside the repository.

短論文要交代問題、假設、計算檢查、證據和結論限制。專案目錄區分原始輸入、衍生資料、程式、設定和輸出；不覆寫原始量測，並提供重建圖表的命令。

Use one main figure per claim where possible. Explain axes and units before interpretation. Show baseline and uncertainty, and distinguish simulation from observation. Reserve enough presentation time for limitations and questions.

每張主圖盡量對應一項主張。先解釋座標和單位，再解讀結果；展示基準和不確定性，並分清模擬與觀測。報告要預留時間說明限制和回答問題。

## Ten worked solutions with executable Python

These Python 3 snippets are demonstrations, not completed capstone findings. NumPy is required where imported. Adapt methods to the actual project data and record the computational environment.

### Solution 1 — Least-squares baseline

For \(y_i=a+bt_i+\epsilon_i\), estimate intercept and slope and inspect residual scale.

```python
import numpy as np
t = np.arange(5.0)
y = np.array([1.1, 2.9, 5.2, 6.8, 9.1])
A = np.column_stack([np.ones_like(t), t])
beta, *_ = np.linalg.lstsq(A, y, rcond=None)
r = y - A @ beta
print(beta, np.sqrt(np.mean(r**2)))
```

The design matrix has an intercept and time column. Least squares minimizes squared residuals. The slope has response-per-time units. Use this baseline only if linearity is defensible over the interval.

設計矩陣包含截距和時間。最小平方使殘差平方和最低；斜率單位為反應量除以時間。只有當研究區間可合理近似線性時，這個基準才適用。

1. Check that the intercept is included in the design matrix.
2. Verify that the slope unit is response per time unit.

### Solution 2 — Chronological holdout

Reserve the last fifth of ordered observations to estimate future prediction performance.

```python
import numpy as np
t = np.arange(100)
y = np.sin(2*np.pi*t/20)
k = int(0.8*len(t))
t_train, y_train = t[:k], y[:k]
t_test, y_test = t[k:], y[k:]
assert t_train.max() < t_test.min()
print(len(t_train), len(t_test))
```

The assertion confirms temporal order. If features use rolling windows, leave a gap to prevent overlap. The test estimates later-time performance, not transfer to a new system.

此檢查確認訓練資料早於測試資料。若特徵使用移動視窗，應留間隔避免重疊。此測試估計較晚時段表現，不代表可推廣至新系統。

1. Keep observations in original chronological order.
2. Insert a gap if rolling features overlap the split.

### Solution 3 — Leakage-safe standardization

Estimate a feature’s mean and scale on training data only.

```python
import numpy as np
x_train = np.array([2., 4., 6.])
x_test = np.array([8., 10.])
mu, sd = x_train.mean(), x_train.std()
z_train = (x_train-mu)/sd
z_test = (x_test-mu)/sd
print(mu, sd, z_train, z_test)
```

The test set does not affect preprocessing. Save the fitted mean and scale for later use. Define a policy for zero-variance features.

測試資料不參與預處理參數估計。保存訓練所得均值和尺度以供後用。若訓練特徵零變異，須明確處理而非除以零。

1. Fit preprocessing parameters on training data only.
2. Reuse the saved transform for later observations.

### Solution 4 — Paired model comparison

Compare squared errors on the same test observations.

```python
import numpy as np
y = np.array([1., 2., 3., 4.])
a = np.array([1.1, 1.8, 3.2, 4.1])
b = np.array([0.9, 2.1, 2.8, 4.4])
la, lb = (y-a)**2, (y-b)**2
print(la.mean(), lb.mean(), la-lb)
```

A negative case-wise difference favors model A. Aggregate scores hide cases that dominate the result. Estimate uncertainty according to the independent sampling unit.

逐案例差值為負表示 A 誤差較低。平均分數可能掩蓋少數主導結果的案例。不確定性估計須符合資料的獨立抽樣單位。

1. Evaluate both predictors on identical test cases.
2. Inspect paired differences before interpreting the mean.

### Solution 5 — Euler error for a harmonic oscillator

Compare explicit Euler with the analytic solution while reducing the step size.

```python
import numpy as np
w, dt = 1.0, 0.05
x, v = 1.0, 0.0
T = np.arange(0, 10+dt, dt)
xs = [x]
for _ in T[1:]:
    x, v = x+dt*v, v-dt*w*w*x
    xs.append(x)
exact = np.cos(w*T)
print(np.max(np.abs(np.array(xs)-exact)))
```

Euler is not energy-preserving, so long-run drift can grow. A plausible short trajectory is insufficient verification. Match the solver to stability and the target quantity.

顯式 Euler 不守恆振子能量，長時間漂移可能增加。短時間曲線看似合理不足以完成驗證。求解器選擇應配合穩定性及目標量。

1. Compare against the analytic trajectory at matching times.
2. Repeat with a smaller step to test convergence.

### Solution 6 — Measure conservation drift

Calculate energy for a unit-mass oscillator along an explicit Euler trajectory.

```python
import numpy as np
w, dt, n = 1.0, 0.01, 1000
x, v = 1.0, 0.0
E = []
for _ in range(n):
    E.append(0.5*(v*v+w*w*x*x))
    x, v = x+dt*v, v-dt*w*w*x
E = np.asarray(E)
print(E[0], np.max(np.abs(E-E[0])))
```

Here \(E=(v^2+\omega^2x^2)/2\). Energy drift is a diagnostic, not a universal accuracy score. Phase error may be substantial even if energy looks acceptable.

此處能量為 \(E=(v^2+\omega^2x^2)/2\)。能量漂移只是診斷量，不代表所有誤差。即使能量尚可，相位仍可能明顯偏移。

1. Compute energy using the stated unit-mass convention.
2. Check whether phase error requires a separate metric.

### Solution 7 — Estimate exponential decay

Fit \(y=Ae^{-kt}\) after taking logarithms of positive observations.

```python
import numpy as np
t = np.arange(5.0)
y = np.array([5.0, 3.1, 1.9, 1.2, 0.75])
slope, intercept = np.polyfit(t, np.log(y), 1)
print("A=", np.exp(intercept), "k=", -slope)
```

Log transformation changes the error model and relative weighting. The estimate assumes exponential decay. Inspect residuals on transformed and original scales before interpreting \(k\).

對數轉換會改變誤差模型和相對權重。估計假設指數衰減。解讀 \(k\) 前要在對數尺度和原始尺度檢查殘差。

1. Confirm every observation is positive before taking logs.
2. Inspect residuals in both transformed and original units.

### Solution 8 — Illustrate sparse equation selection

Fit candidate terms \(x,x^2,1\) to idealized data generated by \(\dot{x}=-2x\).

```python
import numpy as np
x = np.linspace(-1, 1, 101)
xdot = -2*x
Theta = np.column_stack([x, x*x, np.ones_like(x)])
c, *_ = np.linalg.lstsq(Theta, xdot, rcond=None)
c[np.abs(c) < 0.1] = 0
print(c)
```

This toy case recovers a known linear term. Real sparse identification needs derivative handling, scaling, a justified library, and stability checks. Brunton et al. (2016) develop SINDy for nonlinear dynamics.[6]

此例由已知線性規律產生，所以能找回線性項。真實稀疏識別還要處理導數、尺度、候選函數庫和穩定性。

1. Confirm candidate features span the hypothesized mechanism.
2. Perturb the threshold and data before claiming stability.Brunton 等人（2016）提出 SINDy 動力學識別方法。[6]

### Solution 9 — Evaluate a diffusion-equation residual

For \(u=e^{-\alpha\pi^2t}\sin(\pi x)\), evaluate \(u_t-\alpha u_{xx}\) on a grid.

```python
import numpy as np
t = np.linspace(0, 1, 101)
x = np.linspace(-1, 1, 201)
T, X = np.meshgrid(t, x, indexing="ij")
a = 0.2
u = np.exp(-a*np.pi**2*T)*np.sin(np.pi*X)
ut, uxx = -a*np.pi**2*u, -np.pi**2*u
print(np.max(np.abs(ut-a*uxx)))
```

The analytic field has zero residual for the stated differential expression. This check does not test a solver’s boundary implementation or the model’s fit to a real system.

該解析場對所寫微分式的殘差為零。這只檢查方程表達式，不能驗證求解器邊界實作或模型是否符合真實系統。

1. Check the analytic derivatives against the PDE signs.
2. Separate residual checks from boundary-condition checks.

### Solution 10 — Record a reproducible synthetic run

Generate observations with a stated seed, noise scale, and output format.

```python
import numpy as np
rng = np.random.default_rng(2026)
x = np.linspace(0, 1, 50)
y = np.sin(2*np.pi*x)+rng.normal(0, 0.05, x.size)
np.savetxt("synthetic.csv", np.c_[x, y], delimiter=",")
print("n=", x.size, "seed=2026, noise_sd=0.05")
```

Also record Python and NumPy versions, the command, and a checksum. Label synthetic data so they cannot be mistaken for experimental measurements.

另記錄 Python、NumPy 版本、執行命令和校驗碼。合成資料要清楚標記，不能冒充實驗量測。

1. Record the seed and dependency versions in the run log.
2. Label this file as synthetic rather than measured data.

## Five course-specific Mermaid diagrams

### Diagram 1 — Approval to evidence

```mermaid
flowchart TD
    A[Coordinator and supervisor approval] --> B[Define question and target]
    B --> C[Record assumptions and provenance]
    C --> D[Build baseline]
    D --> E[Split to match intended use]
    E --> F[Fit candidate model]
    F --> G[Verify and evaluate held-out evidence]
    G --> H{Claim supported?}
    H -->|Yes within tested regime| I[Write thesis and present]
    H -->|No or uncertain| J[Revise scope or conclusion]
    J --> F
```

課程批准和研究證據相連。證據不支持主張時，應修訂問題或結論，不能只挑較有利的圖表。

### Diagram 2 — Dynamical model and observation

```mermaid
stateDiagram-v2
    [*] --> Initial: specify x(0) and units
    Initial --> Evolve: integrate dx/dt = f(x,u;theta)
    Evolve --> Observe: y = h(x) + measurement noise
    Observe --> Compare: assess error and invariants
    Compare --> Evolve: change input or initial state
    Compare --> [*]: report tested regime
```

此狀態圖連結初值、動態演化、觀測和比較。改變初值或輸入可檢查模型是否只擬合單一軌跡。

### Diagram 3 — Leakage-safe selection

```mermaid
flowchart LR
    A[Raw observations] --> B[Split by time, group, or region]
    B --> C[Training fold]
    C --> D[Fit scaler and feature processing]
    D --> E[Fit model and tune on validation folds]
    E --> F[Lock settings]
    F --> G[Evaluate final holdout once]
    G --> H[Report metric, uncertainty, and split]
```

切分先於預處理。轉換器只從訓練折學習；模型鎖定後才評估最終留出集。

### Diagram 4 — Capstone evidence package

```mermaid
classDiagram
    class Question {
      +target_quantity
      +tested_regime
      +comparison_rule
    }
    class DataRecord {
      +source_version
      +units_sampling
      +split_indices
    }
    class Model {
      +equations_or_architecture
      +parameters_and_units
      +assumptions
    }
    class Computation {
      +code_version
      +solver_settings
      +environment
    }
    class Evidence {
      +baseline_comparison
      +uncertainty
      +verification
    }
    class ThesisTalk {
      +methods_and_results
      +limitations
      +conclusion
    }
    Question --> DataRecord
    Question --> Model
    DataRecord --> Computation
    Model --> Computation
    Computation --> Evidence
    Evidence --> ThesisTalk
```

資料類圖展示研究問題、資料、模型、計算與課程成果的依賴關係。欠缺任何關鍵輸入都會削弱結果追溯性。

### Diagram 5 — Supervisor feedback sequence

```mermaid
sequenceDiagram
    actor Student
    participant Supervisor
    participant Coordinator
    participant Analysis
    Student->>Supervisor: Propose question and baseline
    Supervisor->>Student: Check scope and assumptions
    Student->>Coordinator: Request enrollment approval
    Coordinator-->>Student: Confirm enrollment decision
    Student->>Analysis: Run verified evaluation
    Analysis-->>Student: Return result and uncertainty
    Student->>Supervisor: Discuss thesis draft and evidence
    Supervisor-->>Student: Feedback on interpretation
    Student->>Student: Submit short thesis and oral presentation
```

此圖呈現課程所述指導、批准、獨立研究、短論文和口頭報告；當屆實際安排依課程指示執行。[1][2]

## Project execution checklist

Before analysis, record the question, system boundary, target, units, assumptions, source, and approval status. Agree with the supervisor on scope, milestones, data access, and deliverable arrangements.

During analysis, preserve raw inputs, version code and settings, establish a baseline, protect final evaluation data, and test convergence where relevant. Log the command, software version, seed, and output for each material result.

Before writing and presenting, check that every result addresses the question. Report unsuccessful tests and limitations that affect interpretation. Label units and distinguish simulation from observation. Do not disclose restricted data without permission.

1. Archive the exact configuration used for the final result.
2. Re-run the thesis figures from the archived analysis before submission.

開始分析前記下問題、系統邊界、目標、單位、假設、資料來源和批准狀態。與導師確認範圍、時程、資料權限和成果安排。分析期間保留原始資料、版本化程式、基準和最終測試集。報告前確認每項結果均回應研究問題，並清楚區分模擬與觀測。

## References

[1]: https://msdm.hkust.edu.hk/curriculum "HKUST MSc Data-Driven Modeling curriculum"
[2]: https://researchportal.hkust.edu.hk/en/courses/2025-26-spring-msdm6980-computational-modeling-and-simulation-pro "HKUST Research Portal 2025-26 Spring MSDM6980 course record"
[3]: https://projecteuclid.org/journals/statistical-science/volume-16/issue-3/Statistical-Modeling--The-Two-Cultures-with-comments-and-a/10.1214/ss/1009213726.full "Leo Breiman 2001 Statistical Modeling The Two Cultures"
[4]: https://hastie.su.domains/ElemStatLearn/ "Hastie Tibshirani and Friedman The Elements of Statistical Learning second edition"
[5]: https://arxiv.org/abs/1711.10561 "Raissi Perdikaris and Karniadakis Physics Informed Deep Learning Part I"
[6]: https://www.pnas.org/doi/10.1073/pnas.1517384113 "Brunton Proctor and Kutz 2016 Discovering governing equations from data"
