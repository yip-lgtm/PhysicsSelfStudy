# MSPY 5250 — AI in Science / 科學中的人工智能

> HKUST MSPY 5250 · Advanced · Requires full undergraduate physics and mathematical maturity / 進階課程，需要完整本科物理與數學成熟度

## 課程定位 Course Orientation

人工智能進入物理學，並不是用黑箱取代理論，而是把數據、計算與物理定律放進同一個可檢驗的工作流程。監督學習從標籤例子估計映射，無監督學習在沒有標籤時尋找結構，物理資訊神經網絡把微分方程殘差寫進損失函數，符號迴歸嘗試找回可讀的公式，代理模型則以較低成本近似昂貴模擬。每一種方法回答的問題不同，因此評價標準也不同：預測誤差、物理一致性、外推能力、不確定性校準與可解釋性不能互相替代。本課程的核心訓練，是在動手建模之前先說清楚未知量、已知定律、數據生成過程與失敗模式。

Artificial intelligence enters physics not as a black box replacing theory, but as a way of placing data, computation, and physical law inside one testable workflow. Supervised learning estimates a mapping from labelled examples, unsupervised learning searches for structure without labels, physics-informed neural networks put differential-equation residuals into the loss, symbolic regression tries to recover a readable formula, and surrogate models approximate expensive simulations at lower cost. Each method answers a different question, so their criteria differ: predictive error, physical consistency, extrapolation, uncertainty calibration, and interpretability cannot substitute for one another. The central discipline of this course is to state, before modelling, what is unknown, which laws are known, how the data were generated, and how the method could fail.

原教材正確保留了守恆定律、對稱性、數據驅動模型與實驗檢驗等主線，但模板式方程與泛泛的還原論爭論不足以支撐一門科學人工智能課程。重寫後的主線更具體：先區分插值與外推，再區分擬合與發現；先檢查數據洩漏與分布漂移，再討論模型架構；先量化不確定性，再宣稱新物理。牛頓力學、電磁學與量子力學仍是物理背景，卻不是本課的方法本身。本課真正要學的是如何讓機器學習在物理約束下工作，並知道何時應拒絕一個看似準確的模型。

The original material correctly retained conservation laws, symmetry, data-driven models, and experimental testing, but template equations and generic debates about reductionism cannot support a course on AI in science. The rewritten thread is more specific: distinguish interpolation from extrapolation, and fitting from discovery; check data leakage and distribution shift before discussing architecture; quantify uncertainty before claiming new physics. Newtonian mechanics, electromagnetism, and quantum mechanics remain the physical background, but they are not the method of this course. What must be learned is how to make machine learning work under physical constraints, and when to reject a model that merely looks accurate.

## 雙語關鍵概念表 Bilingual Key Concepts Table

| English | 中文 | Meaning in physics | 物理中的含義 |
|---|---|---|---|
| Supervised learning | 監督學習 | Learn mapping from labelled pairs | 由標籤配對學習映射 |
| Unsupervised learning | 無監督學習 | Find structure without labels | 無標籤尋找結構 |
| Regression | 迴歸 | Predict continuous quantity | 預測連續量 |
| Classification | 分類 | Predict discrete category | 預測離散類別 |
| Feature | 特徵 | Input variable or representation | 輸入變量或表徵 |
| Label | 標籤 | Target supplied for training | 訓練目標 |
| Loss function | 損失函數 | Scalar objective to minimise | 要最小化的標量目標 |
| Gradient descent | 梯度下降 | Optimise by following negative gradient | 沿負梯度優化 |
| Backpropagation | 反向傳播 | Chain-rule gradient computation | 鏈式法則求梯度 |
| Overfitting | 過擬合 | Fit noise, fail to generalise | 擬合噪聲、泛化失敗 |
| Regularisation | 正則化 | Penalise complexity | 懲罰複雜度 |
| Validation set | 驗證集 | Tune choices without touching test | 調參而不碰測試集 |
| Test set | 測試集 | Final untouched evaluation | 最終未觸碰評估 |
| Data leakage | 數據洩漏 | Future or target information leaks in | 未來或目標資訊滲入 |
| Distribution shift | 分布漂移 | Deployment data differ from training | 部署數據不同於訓練 |
| Neural network | 神經網絡 | Composed affine and nonlinear maps | 仿射與非線性映射複合 |
| Activation function | 激活函數 | Nonlinearity between layers | 層間非線性 |
| PINN | 物理資訊神經網絡 | Network trained with PDE residual | 以偏微分方程殘差訓練 |
| Collocation point | 配置點 | Point where PDE residual is enforced | 施加方程殘差的位置 |
| Symbolic regression | 符號迴歸 | Search over analytic expressions | 搜尋解析表達式 |
| SINDy | 稀疏非線性動力學辨識 | Sparse regression on derivative library | 對導數函數庫做稀疏迴歸 |
| Surrogate model | 代理模型 | Cheap approximation to simulator | 模擬器的廉價近似 |
| Gaussian process | 高斯過程 | Bayesian nonparametric regression | 貝葉斯非參數迴歸 |
| Uncertainty quantification | 不確定性量化 | Estimate predictive uncertainty | 估計預測不確定性 |
| Aleatoric uncertainty | 偶然不確定性 | Irreducible noise | 不可約噪聲 |
| Epistemic uncertainty | 認知不確定性 | Reducible model ignorance | 可約的模型無知 |
| Calibration | 校準 | Predicted probabilities match frequencies | 預測概率與頻率一致 |
| Interpretability | 可解釋性 | Human-checkable reasons | 人可檢查的理由 |
| Equivariance | 等變性 | Output transforms with input symmetry | 輸出隨輸入對稱變換 |
| Invariance | 不變性 | Output unchanged under symmetry | 對稱下輸出不變 |
| Active learning | 主動學習 | Query most informative points | 查詢最有資訊的點 |
| Bayesian inference | 貝葉斯推斷 | Posterior from prior and likelihood | 由先驗與似然得後驗 |
| Dimensional analysis | 量綱分析 | Constrain forms by units | 以單位約束形式 |
| Extrapolation | 外推 | Predict outside training support | 在訓練支持外預測 |
| Benchmark | 基準測試 | Standardised comparison task | 標準化比較任務 |

## 核心方程 Core Equations

監督學習通常最小化經驗風險，其中正則項控制複雜度，驗證誤差而非訓練誤差決定模型選擇。這個式子提醒我們，低訓練損失只證明模型記住了樣本，並不證明它學到了物理規律；若特徵包含目標的未來資訊，損失甚至可以在完全錯誤的科學結論下接近零。

Supervised learning usually minimises empirical risk, with a regulariser controlling complexity, while validation rather than training error should drive model choice. The equation is a warning: low training loss proves only that the model memorised samples, not that it learned a physical law; if features contain future information about the target, the loss can approach zero while the scientific conclusion is entirely wrong.

$$
\mathcal{L}(\theta)=\frac{1}{N}\sum_{i=1}^{N}\ell\!\left(f_\theta(x_i),y_i\right)+\lambda\,\Omega(\theta)
$$

物理資訊神經網絡把數據項、方程殘差項與邊界或初值項加權相加，權重選擇本身就是建模假設。Raissi (2019) 提出的框架之所以重要，是因為自動微分使網絡輸出對輸入座標的導數可直接計算；但殘差小並不自動保證解唯一，也不保證在未採樣區域正確。

A physics-informed neural network adds data, equation-residual, and boundary or initial-condition terms with chosen weights, and those weights are themselves modelling assumptions. The framework of Raissi (2019) matters because automatic differentiation makes derivatives of network outputs with respect to input coordinates directly computable; yet a small residual does not by itself guarantee uniqueness, nor correctness in unsampled regions.

$$
\mathcal{L}_{\mathrm{PINN}}=\mathcal{L}_{\mathrm{data}}+\lambda_r\frac{1}{N_r}\sum_{j=1}^{N_r}\left|\mathcal{N}[u_\theta](x_j,t_j)\right|^2+\lambda_b\mathcal{L}_{\mathrm{bc}}
$$

貝葉斯推斷把參數不確定性寫成後驗分布，而不是單一點估計；高斯過程與貝葉斯神經網絡都可看成在函數空間放先驗。Rasmussen (2006) 的高斯過程框架給出解析後驗均值與方差，適合小數據與需要誤差棒的代理模型，但計算成本隨數據量立方增長，核函數選擇也決定了平滑性假設。

Bayesian inference writes parameter uncertainty as a posterior distribution rather than a point estimate; Gaussian processes and Bayesian neural networks can both be viewed as priors over function space. The Gaussian-process framework of Rasmussen (2006) gives analytic posterior mean and variance, suiting small data and surrogate problems that need error bars, but cost grows cubically with data size and the kernel choice encodes smoothness assumptions.

$$
p(\theta\mid\mathcal{D})=\frac{p(\mathcal{D}\mid\theta)\,p(\theta)}{p(\mathcal{D})},\qquad
\mu_*=k_*^{\top}(K+\sigma_n^2 I)^{-1}y
$$

```mermaid
flowchart TD
    A[物理問題 Physical question] --> B{已知定律強弱?}
    B -->|方程已知| C[PINN 或求解器加速]
    B -->|方程未知| D[符號迴歸或 SINDy]
    B -->|模擬昂貴| E[代理模型 Surrogate]
    B -->|標籤充足| F[監督學習]
    B -->|無標籤| G[無監督結構發現]
    C --> H[不確定性與外推檢查]
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I{通過獨立驗證?}
    I -->|否| A
    I -->|是| J[可報告的科學結論]
```

## 五個核心心智模型 Five Core Mental Models

### 心智模型 1：先問泛化，再問擬合 Mental Model 1: Generalisation Before Fit

第一個心智模型是把泛化放在擬合之前。物理數據常來自有限溫度、有限能量、有限幾何或單一儀器，模型在訓練分布內的高精度可能只是插值技巧。專家會先劃定部署域：新材料、新雷諾數、新粒子能量或新觀測條件是否落在訓練支持之內；若不在，架構再大也不能把外推變成可靠知識。交叉驗證的切分方式必須模擬真實部署，例如按材料家族、時間段或實驗批次切分，而不是隨機打散高度相關的樣本。

The first mental model puts generalisation before fit. Physics data often come from limited temperatures, energies, geometries, or a single instrument, so high accuracy inside the training distribution may be only interpolation skill. Experts first delimit the deployment domain: do new materials, Reynolds numbers, particle energies, or observing conditions lie inside the training support? If not, a larger architecture cannot turn extrapolation into reliable knowledge. Cross-validation splits must mimic real deployment, for example by material family, time period, or experimental batch, rather than randomly shuffling highly correlated samples.

### 心智模型 2：物理約束是資訊，不是裝飾 Mental Model 2: Constraints Are Information

第二個心智模型把守恆律、對稱性、量綱與邊界條件看成資訊來源，而不是事後檢查清單。等變網絡把旋轉或置換對稱寫進架構，減少需要由數據學到的自由度；量綱分析排除單位不一致的符號表達式；PINN 殘差把微分方程變成訓練信號。Karniadakis (2021) 強調物理資訊學習的價值正在於融合機制模型與數據，但約束若寫錯，例如忽略黏性項或用錯邊界條件，模型會被迫以更隱蔽的方式補償錯誤。

The second mental model treats conservation laws, symmetries, dimensions, and boundary conditions as sources of information, not after-the-fact checklists. Equivariant networks build rotational or permutation symmetry into the architecture, reducing degrees of freedom that data must teach; dimensional analysis excludes dimensionally inconsistent symbolic expressions; PINN residuals turn differential equations into training signals. Karniadakis (2021) stresses that physics-informed learning gains value by fusing mechanistic models with data, but a wrong constraint, such as a missing viscous term or wrong boundary condition, forces the model to compensate in more hidden ways.

### 心智模型 3：數據生成過程決定證據強度 Mental Model 3: The Data-Generating Process Sets Evidential Strength

第三個心智模型要求追蹤數據如何產生。模擬數據帶有離散化誤差與閉合模型假設，實驗數據帶有選擇效應、校準漂移與觸發偏差，文獻數據還帶有發表偏差。若訓練標籤來自同一個近似求解器，代理模型學到的是該求解器的行為，而非自然本身；若測試集與訓練集共享同一批次的校準錯誤，誤差會被系統性低估。科學人工智能的證據強度，上限由數據譜系決定。

The third mental model requires tracing how data were generated. Simulation data carry discretisation error and closure-model assumptions, experimental data carry selection effects, calibration drift, and trigger bias, and literature data add publication bias. If training labels come from one approximate solver, a surrogate learns that solver's behaviour rather than nature itself; if test and training sets share the same batch calibration error, error is systematically underestimated. The evidential strength of scientific AI is capped by data provenance.

### 心智模型 4：不確定性是結果的一部分 Mental Model 4: Uncertainty Is Part of the Result

第四個心智模型把不確定性視為結果本身，而非附註。偶然不確定性來自測量噪聲與內稟隨機性，增加同類數據也無法消除；認知不確定性來自模型與參數無知，可由更多或更具資訊的數據減少。Kendall (2017) 區分這兩類不確定性，對主動學習與安全決策至關重要：前者告訴你何時應接受噪聲下限，後者告訴你下一個實驗應測哪裡。沒有校準檢查的誤差棒只是裝飾。

The fourth mental model treats uncertainty as part of the result, not a footnote. Aleatoric uncertainty comes from measurement noise and intrinsic randomness and cannot be removed by more data of the same kind; epistemic uncertainty comes from model and parameter ignorance and can be reduced by more, or more informative, data. The distinction drawn by Kendall (2017) is crucial for active learning and safe decisions: the former tells you when to accept a noise floor, the latter tells you where the next experiment should measure. Error bars without calibration checks are decoration.

### 心智模型 5：可解釋性服務於可證偽性 Mental Model 5: Interpretability Serves Falsifiability

第五個心智模型把可解釋性理解為可證偽性的工具，而不是公關需求。符號公式可以被量綱檢查、極限檢查與新實驗直接反駁；特徵重要性圖只能提示相關性，不能證明機制。Udrescu (2020) 的 AI Feynman 思路利用對稱與可分離性縮小公式搜尋空間，Brunton (2016) 的 SINDy 以稀疏性偏好簡潔動力學，兩者共同點是把科學先驗寫成可檢查的結構。解釋若不能產生可失敗的預測，就還不是科學解釋。

The fifth mental model understands interpretability as a tool for falsifiability, not public relations. A symbolic formula can be checked dimensionally, in limits, and directly refuted by new experiments; a feature-importance plot only suggests correlation and cannot prove mechanism. The AI Feynman approach of Udrescu (2020) uses symmetry and separability to shrink formula search, while SINDy of Brunton (2016) uses sparsity to prefer parsimonious dynamics; both write scientific priors as checkable structure. An explanation that cannot produce a prediction capable of failing is not yet a scientific explanation.

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧 1：黑箱精度與可解釋定律 Fundamental Disagreement 1: Black-Box Accuracy versus Interpretable Law

支持黑箱模型的一方最強論證是：許多物理系統的真實機制本來就無法寫成簡潔公式，例如湍流閉合、多體相互作用與複雜材料響應，強求可讀公式等於強加錯誤的簡潔性。若目標是預測、控制或加速模擬，且部署域被嚴格監控，深度網絡或圖神經網絡的高精度與速度就是實際科學價值。LeCun (2015) 所代表的深度學習觀點認為，表徵應由數據學出，人類設計的特徵常成為瓶頸；在此立場下，可解釋性是加分項，不是準入門檻。

The strongest argument for black-box models is that many physical systems have no compact true formula, such as turbulence closure, many-body interactions, and complex material response, so demanding a readable equation imposes false simplicity. If the goal is prediction, control, or accelerating simulation, and the deployment domain is strictly monitored, the accuracy and speed of deep or graph networks are real scientific value. The deep-learning view represented by LeCun (2015) holds that representations should be learned from data and hand-designed features often become the bottleneck; on this view, interpretability is a bonus, not an admission requirement.

支持可解釋定律的一方最強論證是：科學不只要求預測，還要求知道預測為何成立、何時失效、如何與其他定律銜接。黑箱在分布漂移下常以不可預測方式失敗，且無法區分真機制與數據捷徑；符號公式則可做量綱、對稱、極限與守恆檢查，並能指導下一個實驗。Cranmer (2020) 指出符號迴歸的價值在於產生可被物理學家審查的候選定律，而非只降低測試誤差。分歧的實務裁決取決於用途：工程部署可容忍受監控黑箱，宣稱發現新定律則不能。

The strongest argument for interpretable law is that science requires not only prediction, but knowing why a prediction holds, when it fails, and how it connects to other laws. Black boxes often fail unpredictably under distribution shift and cannot distinguish true mechanism from data shortcuts; symbolic formulae can be checked for dimensions, symmetry, limits, and conservation, and can guide the next experiment. Cranmer (2020) argues that symbolic regression matters because it produces candidate laws physicists can scrutinise, not merely lower test error. The practical verdict depends on use: monitored black boxes may serve engineering deployment, but claims of discovering a new law may not rest on them.

### 根本分歧 2：物理約束應寫死還是學出來 Fundamental Disagreement 2: Hard-Code Constraints or Learn Them

支持寫死約束的一方認為，對稱性與守恆律是人類最可靠的知識，把它們寫進架構等於免費獲得無限數據增廣。等變網絡保證旋轉輸入產生對應旋轉輸出，哈密頓神經網絡保證能量守恆結構，PINN 保證方程殘差被懲罰；這些保證在小數據與外推時尤其珍貴。Behler (2007) 以對稱函數把原子環境編碼成不變描述符，正是把物理知識寫進表徵的早期成功例子，後來的等變架構延續了同一邏輯。

Supporters of hard-coded constraints argue that symmetries and conservation laws are our most reliable knowledge, and building them into architecture is free infinite data augmentation. Equivariant networks guarantee that rotated inputs give correspondingly rotated outputs, Hamiltonian networks guarantee an energy-conserving structure, and PINNs guarantee equation residuals are penalised; these guarantees are especially valuable with small data and extrapolation. Behler (2007), encoding atomic environments with symmetry functions into invariant descriptors, was an early success of writing physics into representation, and later equivariant architectures continue the same logic.

支持學出約束的一方反駁：寫死的假設可能正是錯誤所在，例如系統存在未知對稱破缺、耗散或多尺度耦合，硬約束會把真實現象排除在模型空間之外。大規模數據與靈活架構有時能發現人類未預設的結構，無監督表徵學習在相變與序參量發現上的嘗試即屬此類。更深層的反駁是，約束寫死後，模型成功無法告訴我們約束是否真成立，因為它從未有機會違反。裁決方法是做消融：比較有無約束在域外測試的表現，並檢查約束被放鬆時模型是否自發回到近似守恆。

Supporters of learning constraints reply that hard-coded assumptions may be exactly what is wrong: unknown symmetry breaking, dissipation, or multiscale coupling can be excluded from the model space by a hard constraint. Large data and flexible architectures sometimes discover structure humans did not preset, as in unsupervised representation attempts for phase transitions and order parameters. The deeper objection is that once a constraint is hard-coded, model success cannot tell us whether the constraint truly holds, because it never had a chance to violate it. The adjudication is ablation: compare with and without the constraint on out-of-domain tests, and check whether a relaxed model spontaneously returns to approximate conservation.

### 根本分歧 3：模擬數據與實驗數據誰更可信 Fundamental Disagreement 3: Simulation Data versus Experimental Data

信任模擬數據的一方指出，模擬可任意採樣、標籤無噪聲、參數可控，且能產生實驗無法到達的極端條件；代理模型與 PINN 的多數成功都建立在高保真模擬之上。Sanchez-Gonzalez (2020) 以圖網絡學習粒子模擬，顯示學到的模擬器可泛化到比訓練更大的系統，這類結果在純實驗數據下難以取得。若模擬方程本身可信，數據量與覆蓋度就是決定性優勢，實驗只作最終驗證。

Those trusting simulation data note that simulations can be sampled arbitrarily, labels are noise-free, parameters are controllable, and extreme conditions unreachable in experiments can be generated; most surrogate and PINN successes rest on high-fidelity simulation. Sanchez-Gonzalez (2020) learned particle simulation with graph networks and showed generalisation to larger systems than trained on, a result hard to obtain from experimental data alone. If the simulation equations are trustworthy, data volume and coverage are decisive advantages, with experiment as final validation.

信任實驗數據的一方反駁：模擬再精細也只是方程的解，若閉合模型、邊界條件或材料參數錯了，模型學到的是精確的錯誤。真實發現往往來自模擬與實驗的偏差本身，把偏差用代理模型抹平可能丟掉新物理。Jumper (2021) 的 AlphaFold2 成功固然依賴大量結構數據，但其科學地位最終由實驗結構驗證確立；同理，任何以模擬訓練的物理模型，都需要留出真實實驗作不可觸碰的最終測試，並報告模擬到實驗的遷移落差。

Those trusting experimental data reply that however refined, a simulation is only the solution of its equations; if closure models, boundary conditions, or material parameters are wrong, the model learns precise error. Real discovery often lives in the deviation between simulation and experiment, and smoothing that deviation away with a surrogate may discard new physics. The AlphaFold2 success of Jumper (2021) relied on large structural data, but its scientific standing was settled by experimental structure validation; likewise, any physics model trained on simulation needs held-out real experiments as an untouched final test, with the simulation-to-experiment transfer gap reported.

```mermaid
sequenceDiagram
    participant E as 實驗 Experiment
    participant S as 模擬 Simulation
    participant M as 模型 Model
    participant V as 驗證 Validation
    S->>M: 大量標籤訓練資料
    E->>M: 少量真實校準資料
    M->>V: 域內與域外預測
    V->>E: 建議下一個測量點
    E-->>V: 獨立實驗結果
    V-->>M: 更新不確定性與偏差
```

## 十個深度問題 Ten Deep Questions

### 深度問題 1 Deep Question 1

為什麼隨機切分訓練與測試集，在物理時間序列或材料數據上常給出過分樂觀的誤差？請指出相關性結構如何造成洩漏，並設計按時間、批次或家族切分的替代方案，同時說明這種切分會如何改變你對模型複雜度的選擇。

Why does random train-test splitting often give over-optimistic error on physics time-series or materials data? Identify how correlation structure causes leakage, design a split by time, batch, or family instead, and explain how that split changes your choice of model complexity.

### 深度問題 2 Deep Question 2

PINN 的方程殘差很小，為什麼仍可能得到錯誤解？請從解的唯一性、配置點覆蓋、損失權重失衡與譜偏差四個角度分析，並提出至少兩個不依賴真解的診斷方法。

Why can a PINN with small equation residual still give the wrong solution? Analyse from uniqueness, collocation coverage, loss-weight imbalance, and spectral bias, and propose at least two diagnostics that do not rely on the true solution.

### 深度問題 3 Deep Question 3

符號迴歸找到的公式在訓練數據上誤差最低，為什麼不必然是真定律？請用複雜度懲罰、量綱一致性、極限行為與等價公式多重性說明，並設計一個能區分候選公式的新實驗。

Why is the lowest-error symbolic-regression formula on training data not necessarily the true law? Use complexity penalty, dimensional consistency, limiting behaviour, and multiplicity of equivalent formulae, and design a new experiment that distinguishes candidate formulae.

### 深度問題 4 Deep Question 4

偶然與認知不確定性在主動學習中扮演什麼不同角色？若模型在某區域預測方差很大，你如何判斷應在該處做新實驗，還是接受噪聲下限並改測其他區域？

What different roles do aleatoric and epistemic uncertainty play in active learning? If predictive variance is large in some region, how do you decide whether to run a new experiment there or accept a noise floor and measure elsewhere?

### 深度問題 5 Deep Question 5

等變架構保證對稱性，為什麼仍可能學錯物理？請舉出對稱寫對但動力學寫錯的例子，並說明如何用守恆量漂移、長時間穩定性與域外測試揭露錯誤。

Why can an equivariant architecture that guarantees symmetry still learn wrong physics? Give an example where symmetry is right but dynamics are wrong, and explain how conserved-quantity drift, long-time stability, and out-of-domain tests expose the error.

### 深度問題 6 Deep Question 6

代理模型在參數空間內插值誤差很小，為什麼用於優化時可能產生災難性建議？請分析優化器如何主動尋找代理模型誤差最大的方向，以及信任域、集成不一致與真模擬複核如何緩解。

Why can a surrogate with small interpolation error give disastrous advice when used for optimisation? Analyse how an optimiser actively seeks directions where surrogate error is largest, and how trust regions, ensemble disagreement, and true-simulation rechecking mitigate this.

### 深度問題 7 Deep Question 7

無監督學習在相變數據中找到的低維表徵，憑什麼被稱為序參量？請區分壓縮、聚類與物理序參量所需的額外證據，包括有限尺寸標度與對稱破缺方向的對應。

On what grounds can a low-dimensional representation found by unsupervised learning in phase-transition data be called an order parameter? Distinguish compression and clustering from the extra evidence a physical order parameter requires, including finite-size scaling and correspondence to symmetry-breaking direction.

### 深度問題 8 Deep Question 8

數據洩漏有哪些物理場景特有的形式？請至少列舉未來資訊、歸一化統計量、全數據特徵選擇與模擬標籤共享近似四種，並逐一給出檢測或預防方法。

What forms of data leakage are specific to physics settings? List at least future information, normalisation statistics, feature selection on all data, and shared approximation in simulation labels, giving a detection or prevention method for each.

### 深度問題 9 Deep Question 9

模型校準與模型準確度有何不同？一個分類器準確率很高但概率校準很差，在粒子物理或天文巡天中會造成什麼科學後果，又如何用可靠性圖與溫度縮放修正？

How does calibration differ from accuracy? If a classifier is highly accurate but badly calibrated in probability, what scientific consequences follow in particle physics or astronomical surveys, and how do reliability diagrams and temperature scaling correct it?

### 深度問題 10 Deep Question 10

若要宣稱機器學習發現了新物理而非擬合了舊數據，最低證據標準應包括什麼？請從預註冊預測、獨立數據、系統誤差預算、替代解釋排除與可重現性五方面制定清單。

If one claims machine learning discovered new physics rather than fitted old data, what should the minimum evidential standard include? Build a checklist from preregistered prediction, independent data, systematic-error budget, exclusion of alternative explanations, and reproducibility.

## Deep Dive 1：監督與無監督學習的物理用法 Supervised and Unsupervised Learning in Physics

監督學習把物理問題寫成由輸入到標籤的映射，迴歸預測能量、力或傳輸係數，分類判斷粒子種類、相態或異常事件。Bishop (2006) 的機率觀點提醒我們，分類輸出應是後驗概率而非硬標籤，迴歸輸出應附噪聲模型，否則決策閾值與誤差傳播無從談起。特徵工程在物理中常比架構更重要：把座標換成相對距離、把場換成無量綱數、把光譜換成峰位與寬度，都是把已知物理寫進輸入。梯度提升樹在表格數據上常勝深度網絡，卷積網絡適合圖像型探測器數據，圖網絡適合粒子與原子系統，選擇應由數據結構而非流行程度決定。

Supervised learning writes a physics problem as a mapping from inputs to labels: regression predicts energy, force, or transport coefficients, classification decides particle type, phase, or anomalous events. The probabilistic view of Bishop (2006) reminds us that classification output should be posterior probability rather than a hard label, and regression output should carry a noise model, otherwise decision thresholds and error propagation cannot be discussed. Feature engineering often matters more than architecture in physics: converting coordinates to relative distances, fields to dimensionless numbers, and spectra to peak positions and widths all write known physics into inputs. Gradient-boosted trees often beat deep networks on tabular data, convolutional networks suit image-like detector data, and graph networks suit particle and atomic systems; choice should follow data structure, not fashion.

無監督學習在沒有標籤時尋找壓縮、聚類或生成結構，主成分分析找最大方差方向，自編碼器學非線性低維流形，聚類把觀測分組。物理價值在於提示未知結構，例如從組態中分辨相、從巡天數據找異常天體、從波形找未建模瞬變。但低維表徵不等於物理量：主成分方向由方差定義而非對稱定義，聚類邊界由距離度量定義而非自由能定義。Carleo (2019) 回顧機器學習與物理的交叉時強調，表徵發現必須回到物理判據驗證，否則只是數據壓縮的重新命名。

Unsupervised learning seeks compression, clustering, or generative structure without labels: principal component analysis finds maximum-variance directions, autoencoders learn nonlinear low-dimensional manifolds, and clustering groups observations. Its physics value is suggesting unknown structure, such as distinguishing phases from configurations, finding anomalous objects in survey data, or unmodelled transients in waveforms. But a low-dimensional representation is not automatically a physical quantity: principal directions are defined by variance, not symmetry, and cluster boundaries by distance metric, not free energy. Carleo (2019), reviewing machine learning and physics, stresses that representation discovery must be validated against physical criteria, otherwise it is data compression renamed.

神經網絡的訓練本質是非凸優化，反向傳播以鏈式法則有效計算梯度，隨機梯度下降以小批量噪聲換取速度與正則效應。學習率過大導致發散，過小導致停滯；批量歸一化、殘差連接與適當初始化緩解深層梯度消失或爆炸。Bengio (2009) 指出深層架構的優勢在於層次表徵複用，物理上對應多尺度結構：邊緣到形狀、局部環境到材料性質、短程相互作用到集體行為。理解這一點，就不會把加深網絡當成無條件進步，而會問層次是否對應真實尺度分離。

Neural-network training is nonconvex optimisation: backpropagation computes gradients efficiently by the chain rule, and stochastic gradient descent trades minibatch noise for speed and regularisation. Too large a learning rate diverges, too small stalls; batch normalisation, residual connections, and proper initialisation ease vanishing or exploding gradients in deep networks. Bengio (2009) noted that deep architectures gain from hierarchical representation reuse, which in physics corresponds to multiscale structure: edges to shapes, local environments to material properties, short-range interactions to collective behaviour. Understanding this prevents treating deeper networks as unconditional progress and prompts asking whether the hierarchy matches real scale separation.

$$
a^{(l)}=\sigma\!\left(W^{(l)}a^{(l-1)}+b^{(l)}\right),\qquad
\theta_{t+1}=\theta_t-\eta\,\nabla_\theta\mathcal{L}_{\mathcal{B}_t}(\theta_t)
$$

```mermaid
flowchart LR
    X[原始數據 Raw data] --> F[物理特徵 Features]
    F --> M{任務類型}
    M -->|連續標籤| R[迴歸 Regression]
    M -->|離散標籤| C[分類 Classification]
    M -->|無標籤| U[無監督 Unsupervised]
    R --> E[校準與誤差分析]
    C --> E
    U --> E
    E --> D[部署域檢查 Domain check]
```

## Deep Dive 2：PINN 與微分方程求解 PINNs and Differential Equations

PINN 把神經網絡當作微分方程解的參數化近似，輸入座標與時間，輸出場量，自動微分給出所需導數，損失同時懲罰數據不符、方程殘差與邊界違反。Raissi (2019) 展示其可用於正問題求解與反問題參數辨識，例如由稀疏觀測推斷未知黏度或反應速率。優勢是無網格、易融合異質數據、可微分以便反演；劣勢是訓練是非凸優化，精度常不如成熟數值求解器，尖銳梯度與多尺度問題尤其困難。把 PINN 當求解器替代品前，必須與有限元或譜方法在同一問題上比較誤差與成本。

A PINN treats a neural network as a parametrised approximation to a differential-equation solution: inputs are coordinates and time, outputs are field quantities, automatic differentiation supplies derivatives, and the loss penalises data mismatch, equation residual, and boundary violation together. Raissi (2019) showed use for forward solution and inverse parameter identification, such as inferring unknown viscosity or reaction rates from sparse observations. Advantages are mesh-free formulation, easy fusion of heterogeneous data, and differentiability for inversion; disadvantages are nonconvex training, accuracy often below mature numerical solvers, and particular difficulty with sharp gradients and multiscale problems. Before treating a PINN as a solver replacement, compare error and cost against finite-element or spectral methods on the same problem.

PINN 失敗模式有清晰的數學原因。損失多項權重失衡時，優化器會犧牲較難的一項，常見結果是邊界條件被忽略或殘差被平滑掉；譜偏差使網絡先學低頻成分，激波與邊界層等高頻結構收斂極慢；配置點分布不均會在未覆蓋區域留下任意解。改進方法包括自適應權重、傅里葉特徵、區域分解與殘差自適應採樣，但每種改進都引入新超參數。誠實報告應包含殘差分布圖、邊界誤差與獨立網格上的解誤差，而非只報訓練損失曲線。

PINN failure modes have clear mathematical causes. When loss-term weights are imbalanced, the optimiser sacrifices the harder term, commonly ignoring boundary conditions or smoothing away residuals; spectral bias makes networks learn low frequencies first, so shocks and boundary layers converge very slowly; uneven collocation leaves arbitrary solutions in uncovered regions. Remedies include adaptive weighting, Fourier features, domain decomposition, and residual-based adaptive sampling, but each adds hyperparameters. Honest reporting includes residual distribution maps, boundary error, and solution error on an independent grid, not only a training-loss curve.

$$
\mathcal{N}[u]=u_t+\mathcal{F}(u,u_x,u_{xx},\ldots)=0,\qquad
r_\theta(x,t)=\partial_t u_\theta+\mathcal{F}(u_\theta,\partial_x u_\theta,\partial_{xx}u_\theta,\ldots)
$$

## Deep Dive 3：符號迴歸、SINDy 與定律發現 Symbolic Regression, SINDy, and Law Discovery

符號迴歸在表達式空間搜尋，以遺傳編程、蒙特卡洛樹搜尋或神經引導生成候選公式，再以誤差與複雜度的帕累托前沿篩選。搜尋空間隨運算符與變量數爆炸式增長，因此物理先驗不可或缺：量綱一致性剪除大量候選，對稱性要求公式在變換下不變或等變，可分離性把多變量問題拆開。Udrescu (2020) 的 AI Feynman 正是把這些物理啟發寫進搜尋，Cranmer (2020) 則把符號迴歸與圖網絡結合，先學表徵再蒸餾成公式。兩條路線都承認：純數據搜尋在物理上通常不夠。

Symbolic regression searches expression space, generating candidate formulae by genetic programming, Monte Carlo tree search, or neural guidance, then filtering by the Pareto front of error versus complexity. Search space explodes with operators and variables, so physical priors are indispensable: dimensional consistency prunes many candidates, symmetry requires invariance or equivariance under transformations, and separability splits multivariable problems. AI Feynman of Udrescu (2020) writes these physics heuristics into search, while Cranmer (2020) combines symbolic regression with graph networks, learning representations then distilling formulae. Both routes concede that pure data search is usually insufficient in physics.

SINDy 採取不同策略：先假設動力學可由候選函數庫的稀疏線性組合表示，再以稀疏迴歸選出少數非零項。Brunton (2016) 展示其可從數據辨識非線性動力系統方程，前提是導數估計可靠且函數庫包含真項。若真項不在庫中，稀疏解會用錯誤項拼湊近似且看似簡潔；若噪聲大，數值微分放大誤差，需要弱形式或積分形式改進。稀疏性是奧卡姆偏好而非真理保證，選出的方程仍需在新初值與新參數區間驗證。

SINDy takes a different strategy: assume dynamics are a sparse linear combination of a candidate function library, then select few nonzero terms by sparse regression. Brunton (2016) showed identification of nonlinear dynamical-system equations from data, provided derivative estimates are reliable and the library contains the true terms. If true terms are absent, the sparse solution patches an approximation from wrong terms while looking parsimonious; with large noise, numerical differentiation amplifies error, requiring weak or integral formulations. Sparsity is an Occam preference, not a truth guarantee, and selected equations still need validation at new initial conditions and parameter ranges.

$$
\dot{\mathbf{x}}=\Theta(\mathbf{x})\,\Xi,\qquad
\min_{\Xi}\ \|\dot{X}-\Theta(X)\Xi\|_F^2+\alpha\|\Xi\|_1
$$

```mermaid
stateDiagram-v2
    [*] --> 候選生成
    候選生成 --> 量綱檢查: 表達式
    量綱檢查 --> 擬合評估: 單位一致
    量綱檢查 --> 候選生成: 單位不一致
    擬合評估 --> 帕累托前沿: 誤差與複雜度
    帕累托前沿 --> 新實驗設計: 候選分歧最大處
    新實驗設計 --> [*]: 獨立驗證
```

## Deep Dive 4：代理模型與不確定性量化 Surrogate Models and Uncertainty Quantification

代理模型以廉價近似替代昂貴模擬，常見形式包括高斯過程、徑向基函數、多項式混沌與神經網絡。高斯過程在小數據時給出解析不確定性，神經網絡在大數據與高維輸入時擴展性較好，多項式混沌適合光滑響應與敏感度分析。Butler (2018) 回顧機器學習在分子與材料科學的應用時指出，描述符選擇與數據覆蓋決定上限，模型本身往往不是瓶頸。代理模型的正確用法是加速探索並標記不可信區域，而不是在未驗證區域替代真模擬做最終決策。

Surrogate models replace expensive simulation with cheap approximation, in forms including Gaussian processes, radial basis functions, polynomial chaos, and neural networks. Gaussian processes give analytic uncertainty with small data, neural networks scale better with large data and high-dimensional inputs, and polynomial chaos suits smooth responses and sensitivity analysis. Butler (2018), reviewing machine learning in molecular and materials science, noted that descriptor choice and data coverage set the ceiling, with the model itself often not the bottleneck. Correct surrogate use accelerates exploration and flags untrustworthy regions, rather than replacing true simulation for final decisions in unvalidated regions.

不確定性量化的方法包括貝葉斯推斷、深度集成、蒙特卡洛 dropout 與分位數迴歸。Gal (2016) 把 dropout 解釋為近似貝葉斯推斷，使既有網絡能給出認知不確定性估計；深度集成以多個不同初始化模型的分歧估計不確定性，實務上常更可靠但成本倍增。無論方法如何，都必須做校準檢查：名義百分之九十的預測區間應在獨立測試集上覆蓋約百分之九十的真值，系統性過窄表示過度自信，過寬表示資訊浪費。校準還應按子群檢查，整體校準可能掩蓋某材料家族或能量區間的嚴重失準。

Uncertainty-quantification methods include Bayesian inference, deep ensembles, Monte Carlo dropout, and quantile regression. Gal (2016) interpreted dropout as approximate Bayesian inference, letting existing networks estimate epistemic uncertainty; deep ensembles estimate uncertainty from disagreement among differently initialised models, often more reliable in practice but at multiplied cost. Whatever the method, calibration checks are mandatory: a nominal ninety-percent prediction interval should cover about ninety percent of true values on an independent test set, systematic narrowness means overconfidence, and excessive width wastes information. Calibration should also be checked by subgroup, since overall calibration can hide severe miscalibration for one material family or energy range.

$$
\sigma_{\mathrm{total}}^2=\sigma_{\mathrm{aleatoric}}^2+\sigma_{\mathrm{epistemic}}^2,\qquad
\mathrm{coverage}=\frac{1}{M}\sum_{m=1}^{M}\mathbf{1}\{y_m\in I_m\}
$$

```mermaid
mindmap
  root((不確定性 Uncertainty))
    偶然 Aleatoric
      測量噪聲
      內稟隨機性
    認知 Epistemic
      參數無知
      模型形式無知
    處理方法
      貝葉斯推斷
      深度集成
      校準檢查
    決策用途
      主動學習
      安全邊界
```

## Deep Dive 5：洩漏、解釋與科學工作流程 Leakage, Interpretability, and Scientific Workflow

數據洩漏是科學人工智能最常見也最致命的錯誤，因為它讓錯誤結論看起來證據確鑿。典型形式包括用全數據計算歸一化均值再切分、用測試集反覆調參、特徵中包含目標的代理量、時間序列用未來窗口平滑、以及模擬訓練與測試共享同一離散化偏差。預防原則只有一條：任何利用標籤或未來資訊的步驟都必須在交叉驗證折內完成，測試集在最終評估前保持未觸碰。管線式封裝前處理與模型，是把這條原則變成代碼結構而非靠記憶。

Data leakage is the most common and most lethal error in scientific AI, because it makes wrong conclusions look well evidenced. Typical forms include computing normalisation means on all data before splitting, repeatedly tuning on the test set, features containing proxies of the target, smoothing time series with future windows, and simulation training and test sets sharing the same discretisation bias. The prevention principle is single: any step using labels or future information must occur inside cross-validation folds, and the test set stays untouched until final evaluation. Encapsulating preprocessing and model in a pipeline turns this principle into code structure rather than memory.

可解釋性方法包括特徵重要性、部分依賴、顯著圖與反事實解釋，它們回答模型依賴什麼，卻不直接回答自然如何運作。相關特徵會分攤重要性，分布外反事實可能物理上不可能，顯著圖對噪聲敏感。Vaswani (2017) 的注意力機制常被誤讀為解釋，注意力權重高只表示資訊路由，不保證因果重要性。科學上更強的解釋是機制模型本身：方程、對稱與守恆結構能被獨立檢驗。解釋工具的正確定位是除錯與假設生成，而非證據本身。

Interpretability methods include feature importance, partial dependence, saliency maps, and counterfactual explanations; they answer what the model relies on, not directly how nature works. Correlated features split importance, out-of-distribution counterfactuals may be physically impossible, and saliency maps are noise-sensitive. The attention mechanism of Vaswani (2017) is often misread as explanation: high attention weight indicates information routing, not guaranteed causal importance. Scientifically stronger explanation is the mechanistic model itself, whose equations, symmetries, and conservation structure can be independently tested. Explanation tools are correctly positioned for debugging and hypothesis generation, not as evidence themselves.

完整工作流程應包括問題定義、數據譜系記錄、基線模型、嚴格切分、超參數搜尋、校準檢查、域外測試、消融實驗與可重現封裝。基線尤其重要：若複雜網絡只比線性迴歸或持久性預測好一點，複雜度就不值得；若基線本身很強，改進幅度才有意義。隨機種子、數據版本與環境版本必須記錄，因為深度學習結果對種子敏感，單次運行的小幅領先常是噪聲。科學人工智能的可信度來自流程紀律，而非單一排行榜數字。

A complete workflow includes problem definition, data-provenance records, baseline models, strict splitting, hyperparameter search, calibration checks, out-of-domain tests, ablation experiments, and reproducible packaging. Baselines matter especially: if a complex network beats linear regression or persistence prediction only slightly, the complexity is not worthwhile; if the baseline is itself strong, the improvement margin becomes meaningful. Random seeds, data versions, and environment versions must be recorded, because deep-learning results are seed-sensitive and small leads from single runs are often noise. Credibility in scientific AI comes from process discipline, not a single leaderboard number.

```mermaid
flowchart TD
    A[定義問題與部署域] --> B[記錄數據譜系]
    B --> C[建立簡單基線]
    C --> D[按部署方式切分]
    D --> E[折內前處理與調參]
    E --> F[校準與域外測試]
    F --> G{勝過基線且校準合格?}
    G -->|否| H[檢查洩漏與假設]
    H --> A
    G -->|是| I[消融與種子穩健性]
    I --> J[封裝可重現結果]
```

## 詳解 1：線性迴歸與外推風險 Solution 1: Linear Regression and Extrapolation Risk

給定三個測量點，橫軸為無量綱控制參數，縱軸為響應量，數值依次為一對二、二對三、三對五。樣本均值分別為二與三分之十，協方差分子為三，橫軸離差平方和為二，因此最小二乘斜率為一點五，截距為三分之一。這個計算本身沒有困難，困難在於解釋：三個點的擬合殘差小，只說明直線能穿過近鄰數據，不說明響應在更大參數下仍線性。

Given three measurement points with dimensionless control parameter as abscissa and response as ordinate, with values one to two, two to three, and three to five, the sample means are two and ten-thirds, the covariance numerator is three, and the sum of squared abscissa deviations is two, so the least-squares slope is one point five and the intercept is one-third. The arithmetic is easy; interpretation is the difficulty: small residuals for three points show only that a line passes near the data, not that the response remains linear at larger parameter values.

$$
\bar{x}=2,\quad \bar{y}=\frac{10}{3},\quad
\hat{\beta}=\frac{\sum (x_i-\bar{x})(y_i-\bar{y})}{\sum (x_i-\bar{x})^2}=\frac{3}{2},\quad
\hat{y}(4)=\frac{1}{3}+\frac{3}{2}\cdot4=\frac{19}{3}\approx6.33
$$

若把模型外推到橫軸等於四，預測約六點三三，但這個數字必須附帶外推警告，因為訓練支持只到三。物理上若響應存在飽和、相變或共振，外推誤差可任意大，且訓練殘差無法預警。正確報告方式是標明部署域、給出預測區間，並優先在四附近補測一個點，而不是用更複雜模型在原三點上把殘差壓到零。複雜模型在小樣本上只會把噪聲當結構。

Extrapolating to abscissa four predicts about six point three three, but that number must carry an extrapolation warning because training support ends at three. Physically, if the response saturates, undergoes a phase transition, or resonates, extrapolation error can be arbitrarily large with no warning from training residuals. Correct reporting states the deployment domain, gives a prediction interval, and prioritises measuring one point near four, rather than using a more complex model to drive residuals on the original three points to zero. On small samples, complex models only treat noise as structure.

## 詳解 2：梯度下降步長與收斂 Solution 2: Gradient-Descent Step Size and Convergence

考慮一維二次損失，目標是把參數推向三，損失為參數減三的平方，梯度為二倍參數減三。從零出發、學習率取零點一，第一步梯度為負六，參數更新到零點六；第二步梯度為負四點八，參數更新到一點零八。每一步誤差乘以零點八，因為收斂因子等於一減二倍學習率。這個例子顯示學習率不是越大越好：學習率等於一會在兩側振盪不收斂，大於一則發散。

Consider a one-dimensional quadratic loss pushing a parameter toward three, with loss equal to the square of parameter minus three and gradient twice parameter minus three. Starting from zero with learning rate zero point one, the first gradient is minus six and the parameter moves to zero point six; the second gradient is minus four point eight and the parameter moves to one point zero eight. Each step multiplies error by zero point eight, since the convergence factor is one minus twice the learning rate. The example shows larger is not better: learning rate one oscillates without converging, and above one it diverges.

$$
\mathcal{L}(w)=(w-3)^2,\quad w_{t+1}=w_t-2\eta(w_t-3),\quad
w_t-3=(1-2\eta)^t(w_0-3)
$$

在神經網絡中曲率各方向差異巨大，單一學習率必須遷就最陡方向，導致平坦方向進展緩慢，這正是動量、自適應優化器與歸一化存在的理由。診斷訓練時應同時看損失曲線與梯度範數：損失震盪而梯度不減小提示步長過大，損失平台而梯度很小可能是鞍點或學習率過小。把優化問題與模型表達能力分開診斷，能避免用加深網絡去治療本質上是步長的問題。

In neural networks curvature differs enormously by direction, so a single learning rate must accommodate the steepest direction, making progress slow along flat directions; this is why momentum, adaptive optimisers, and normalisation exist. Training diagnosis should inspect loss curves and gradient norms together: oscillating loss with non-decreasing gradient suggests excessive step size, while a loss plateau with tiny gradient may indicate a saddle point or too small a learning rate. Diagnosing optimisation separately from model expressiveness avoids treating a step-size problem by deepening the network.

## 詳解 3：PINN 殘差的數值含義 Solution 3: Numerical Meaning of a PINN Residual

設真方程要求函數導數加函數本身等於零，網絡近似給出指數衰減但衰減率為零點九而非一。在時間零點，近似函數值為一，導數為負零點九，殘差等於零點一，殘差平方為零點零一。若殘差權重取十，該點對總損失貢獻零點一。這個計算說明殘差損失的量級依賴權重與方程尺度，跨問題比較訓練損失沒有意義，必須同時報告解本身的相對誤差或守恆量偏差。

Suppose the true equation requires the derivative plus the function itself to vanish, while the network approximation decays exponentially with rate zero point nine instead of one. At time zero the approximation equals one, its derivative is minus zero point nine, the residual is zero point one, and squared residual is zero point zero one. With residual weight ten, that point contributes zero point one to total loss. The calculation shows residual-loss magnitude depends on weight and equation scaling, so comparing training losses across problems is meaningless; relative solution error or conserved-quantity deviation must also be reported.

$$
u_\theta(t)=e^{-0.9t},\quad r_\theta(0)=u_\theta'(0)+u_\theta(0)=-0.9+1=0.1,\quad
\lambda_r r_\theta(0)^2=10\times0.01=0.1
$$

更重要的是，殘差在配置點小不保證兩點之間小，也不保證初值正確。若初值項權重太低，網絡可能找到滿足方程但初值錯誤的另一條解曲線，因為微分方程的解族由初值挑選。驗證時應在更密的獨立網格上評估殘差，並檢查初邊界誤差與長時間行為。Raissi (2019) 的框架威力與風險同源：方程被寫進損失，但優化是否找到正確解仍是經驗問題。

More importantly, small residual at collocation points does not guarantee small residual between them, nor correct initial values. If the initial-condition weight is too low, the network may find another solution curve satisfying the equation with wrong initial value, because initial conditions select among the solution family. Validation should evaluate residuals on a denser independent grid and check initial and boundary error plus long-time behaviour. The power and risk of the Raissi (2019) framework share one source: the equation enters the loss, but whether optimisation finds the correct solution remains empirical.

## 詳解 4：不確定性合成與預測區間 Solution 4: Combining Uncertainties and Prediction Intervals

某代理模型預測材料性質，偶然標準差為零點二，認知標準差為零點三，兩者假設獨立。總方差為零點零四加零點零九等於零點一三，總標準差約零點三六。若近似高斯分布，百分之九十預測區間半寬為一點六四五倍標準差，約零點五九。這個區間的科學含義是：在相同條件重複預測，約九成真值應落入區間；若獨立測試覆蓋率只有七成，模型過度自信，區間必須放寬或模型必須改進。

A surrogate predicts a material property with aleatoric standard deviation zero point two and epistemic standard deviation zero point three, assumed independent. Total variance is zero point zero four plus zero point zero nine, equalling zero point one three, so total standard deviation is about zero point three six. Under a Gaussian approximation, the ninety-percent prediction-interval half-width is one point six four five standard deviations, about zero point five nine. Scientifically, about ninety percent of true values should fall inside under repeated prediction in similar conditions; if independent-test coverage is only seventy percent, the model is overconfident and intervals must widen or the model improve.

$$
\sigma_{\mathrm{total}}=\sqrt{0.2^2+0.3^2}=\sqrt{0.13}\approx0.361,\qquad
1.645\,\sigma_{\mathrm{total}}\approx0.594
$$

分解的用途在決策：認知部分佔方差多數，表示補測數據能顯著收窄區間，主動學習應優先選認知不確定性高且與目標相關的位置；若偶然部分主導，補測同類數據收益有限，應改進測量方法或接受下限。Kendall (2017) 的分解因此不只是理論分類，而是實驗預算分配工具。報告時應同時給出兩部分，否則讀者無法判斷誤差棒能否靠更多數據縮小。

The decomposition serves decisions: epistemic variance dominating means additional data can markedly narrow intervals, so active learning should prioritise locations with high epistemic uncertainty relevant to the target; if aleatoric variance dominates, more data of the same kind yield little, and measurement methods should improve or the floor be accepted. The Kendall (2017) decomposition is thus not only theory but an experimental-budget allocation tool. Reports should give both parts, otherwise readers cannot judge whether error bars can shrink with more data.

## 詳解 5：校準誤差的計算 Solution 5: Computing Calibration Error

分類器在兩個概率箱上的表現如下：第一箱一百個樣本，平均預測概率零點八，實際正例頻率零點六；第二箱一百個樣本，平均預測概率零點三，實際頻率零點三五。期望校準誤差為兩箱絕對差的加權平均，即零點五乘零點二加零點五乘零點零五，等於零點一二五。第一箱明顯過度自信，即使整體準確率可能不低。這個計算把校準從抽象概念變成可報告數字，但箱數選擇會影響結果，應同時展示可靠性圖。

A classifier performs as follows in two probability bins: the first bin has one hundred samples, mean predicted probability zero point eight, and actual positive frequency zero point six; the second has one hundred samples, mean predicted probability zero point three, and actual frequency zero point three five. Expected calibration error is the weighted mean absolute difference, namely zero point five times zero point two plus zero point five times zero point zero five, equalling zero point one two five. The first bin is clearly overconfident even if overall accuracy may be decent. The calculation turns calibration into a reportable number, but bin choice affects the result, so a reliability diagram should accompany it.

$$
\mathrm{ECE}=\sum_{b}\frac{n_b}{N}\left|\mathrm{freq}_b-\mathrm{conf}_b\right|
=0.5|0.6-0.8|+0.5|0.35-0.3|=0.125
$$

修正方法包括溫度縮放、等滲迴歸與普拉特縮放，全部必須在驗證集上擬合，不能用測試集校準再用同一測試集報告。粒子物理中概率校準影響顯著性估計與背景扣除，天文巡天中影響候選天體優先排序，過度自信會把系統誤差偽裝成發現。校準還應按能量、亮度或材料子群分開檢查，因為整體平均可能抵消方向相反的失準。

Corrections include temperature scaling, isotonic regression, and Platt scaling, all fitted on validation data, never calibrating on the test set and reporting on the same test set. In particle physics, probability calibration affects significance estimates and background subtraction; in astronomical surveys it affects candidate prioritisation; overconfidence disguises systematic error as discovery. Calibration should also be checked separately by energy, brightness, or material subgroup, because overall averages can cancel miscalibration in opposite directions.

## 詳解 6：符號公式的複雜度懲罰 Solution 6: Complexity Penalty for Symbolic Formulae

兩個候選公式在同一百個數據點上競爭：簡潔公式參數兩個，殘差平方和為一百一十；複雜公式參數六個，殘差平方和為一百。以赤池資訊準則比較，簡潔公式得分約為一百乘以一點一的自然對數加四，約十三點五；複雜公式約為零加十二，等於十二，複雜公式略勝。若改用貝葉斯資訊準則，參數懲罰乘以樣本數對數約四點六，簡潔公式約十八點七，複雜公式約二十七點六，結論反轉。這個例子說明模型選擇準則本身編碼了對簡潔性的偏好強度。

Two candidate formulae compete on one hundred data points: a simple formula has two parameters and residual sum of squares one hundred ten; a complex formula has six parameters and residual sum of squares one hundred. By Akaike information criterion, the simple formula scores about one hundred times the natural logarithm of one point one plus four, about thirteen point five; the complex formula scores about zero plus twelve, equalling twelve, so complexity narrowly wins. By Bayesian information criterion, the per-parameter penalty multiplies by log sample size, about four point six, giving about eighteen point seven versus twenty-seven point six, reversing the verdict. Model-selection criteria themselves encode how strongly parsimony is preferred.

$$
\mathrm{AIC}=n\ln(\mathrm{RSS}/n)+2k,\qquad
\mathrm{BIC}=n\ln(\mathrm{RSS}/n)+k\ln n
$$

因此符號迴歸應報告帕累托前沿而非單一贏家，讓讀者看到誤差隨複雜度下降的曲線與拐點。物理判斷再介入：量綱是否一致、極限是否合理、參數是否有物理含義、新數據預測是否分歧。Cranmer (2020) 強調候選公式的價值在於可審查性，資訊準則只是審查工具之一。若兩個公式在現有數據上不可區分，正確結論是設計能區分它們的實驗，而不是宣布其中之一為定律。

Symbolic regression should therefore report a Pareto front rather than a single winner, showing error versus complexity and its elbow. Physical judgement then enters: dimensional consistency, sensible limits, physically meaningful parameters, and divergent predictions on new data. Cranmer (2020) stresses that candidate formulae gain value from scrutability, and information criteria are only one scrutiny tool. If two formulae are indistinguishable on current data, the correct conclusion is to design an experiment distinguishing them, not to declare one a law.

## 詳解 7：SINDy 稀疏閾值化 Solution 7: SINDy Sparse Thresholding

假設動力學迴歸給出四個候選項係數，依次為負零點一零、一點零二、零點零三與負零點九八，真方程只含第二與第四項，係數應為一與負一。設定閾值零點零五，第一與第三項被刪除，保留項重新擬合後接近真值。若閾值設為零點零一，噪聲項被保留，方程看似更精確卻含虛假機制；若閾值設為零點二，真項仍保留但係數估計可能因刪除弱真項而偏差。閾值選擇因此是偏差與虛假發現之間的權衡。

Suppose dynamics regression gives four candidate-term coefficients: minus zero point one zero, one point zero two, zero point zero three, and minus zero point nine eight, while the true equation contains only the second and fourth terms with coefficients one and minus one. With threshold zero point zero five, the first and third terms are removed and retained terms refit near truth. With threshold zero point zero one, noise terms survive and the equation looks precise while containing false mechanism; with threshold zero point two, true terms survive but estimates may bias if weak true terms are deleted. Threshold choice is a trade-off between bias and false discovery.

$$
\Xi=(-0.10,\ 1.02,\ 0.03,\ -0.98)^{\top},\quad
|\Xi_i|<0.05\Rightarrow \Xi_i\leftarrow0,\quad
\dot{x}\approx1.02\,\theta_2(x)-0.98\,\theta_4(x)
$$

Brunton (2016) 的稀疏辨識成功依賴導數質量與函數庫完備性，實務上應以交叉驗證選閾值，並檢查選出項在不同數據子集與噪聲實現下是否穩定。若某項時有時無，它更可能是噪聲或庫不完備的補償，而非可靠機制。弱形式 SINDy 以積分代替逐點微分降低噪聲放大，是數據噪聲大時的首選改進。最終方程必須在新初值軌跡上預測驗證，單步擬合好不保證長時間軌跡穩定。

Successful sparse identification in Brunton (2016) depends on derivative quality and library completeness; in practice, choose thresholds by cross-validation and check whether selected terms are stable across data subsets and noise realisations. A term appearing intermittently is more likely noise or compensation for an incomplete library than reliable mechanism. Weak-form SINDy replaces pointwise differentiation with integrals to reduce noise amplification and is the first improvement when data are noisy. The final equation must predict trajectories from new initial conditions, since good one-step fit does not guarantee long-time stability.

## 詳解 8：集成不一致與代理優化 Solution 8: Ensemble Disagreement and Surrogate Optimisation

五個代理模型對同一候選設計的預測依次為十、十一、九、十點五與十四點五，均值為十一，樣本方差計算得離差平方和為十八點五，除以四得四點六二五，標準差約二點一五。最後一個模型明顯偏高，集成不一致警告該設計位於訓練覆蓋邊緣或模型外推分歧區。若優化器只看均值，可能選中這個被單一模型高估的設計；若懲罰標準差，例如以均值減一倍標準差作保守目標，該設計得分降至約八點八五，排名大幅下降。

Five surrogate models predict the same candidate design as ten, eleven, nine, ten point five, and fourteen point five. The mean is eleven, squared deviations sum to eighteen point five, dividing by four gives variance four point six two five, and standard deviation is about two point one five. The last model is clearly high, and ensemble disagreement warns that this design lies at the edge of training coverage or in an extrapolation-disagreement region. An optimiser seeing only the mean may select this design overestimated by one model; penalising standard deviation, for example mean minus one standard deviation as a conservative objective, drops its score to about eight point eight five and sharply lowers its rank.

$$
\bar{y}=11,\quad s^2=\frac{1}{4}\sum_{m=1}^{5}(y_m-\bar{y})^2=4.625,\quad
s\approx2.15,\quad \bar{y}-s\approx8.85
$$

這正是代理優化災難的機制：優化器不是隨機採樣誤差，而是主動搜尋誤差為正的方向，統計上稱為優化者詛咒。緩解方法包括信任域限制步長、不確定性懲罰目標、候選設計以真模擬複核、以及把複核結果回填訓練集迭代。Gal (2016) 的近似貝葉斯不確定性與深度集成都可提供懲罰所需的分歧估計，但估計本身也要校準，否則懲罰強度任意。

This is exactly the surrogate-optimisation disaster mechanism: the optimiser does not sample error randomly but actively searches directions where error is positive, known statistically as the optimiser's curse. Mitigations include trust-region step limits, uncertainty-penalised objectives, rechecking candidate designs with true simulation, and feeding rechecked results back into training iteratively. Approximate Bayesian uncertainty from Gal (2016) and deep ensembles can both supply the disagreement estimate needed for penalisation, but the estimate itself needs calibration, otherwise penalty strength is arbitrary.

## 詳解 9：守恆漂移診斷學習動力學 Solution 9: Conservation Drift Diagnosing Learned Dynamics

學習到的哈密頓或神經動力學模型在長時間積分後，能量由初始一百單位漂移到一百零三單位，相對漂移百分之三；若每步漂移近似線性，一千步後平均每步漂移零點零零三單位。單步預測誤差可能很小，但系統性漂移會在長時間累積，改變軌道類型甚至穩定性。診斷方法是同時畫能量、動量或角動量隨時間曲線，並與真積分器在相同步長下比較；隨機漲落與單調漂移含義不同，前者可能是數值噪聲，後者是模型結構錯誤。

A learned Hamiltonian or neural-dynamics model integrated over long time drifts in energy from an initial one hundred units to one hundred three units, a relative drift of three percent; if drift is roughly linear per step over one thousand steps, average drift is zero point zero zero three units per step. One-step prediction error may be small, but systematic drift accumulates over long time, changing orbit type or even stability. Diagnosis plots energy, momentum, or angular momentum versus time and compares against a true integrator at the same step size; random fluctuation and monotone drift mean different things, the former possibly numerical noise, the latter model-structure error.

$$
\frac{\Delta E}{E_0}=\frac{103-100}{100}=3\%,\qquad
\frac{\Delta E}{N_{\mathrm{steps}}}=\frac{3}{1000}=0.003\ \text{units/step}
$$

把守恆寫進架構可消除漂移，但如根本分歧所述，硬約束也可能掩蓋真耗散。正確做法是報告無約束模型的漂移量級，判斷它與物理耗散尺度相比是否可忽略，再決定是否施加約束。Sanchez-Gonzalez (2020) 的圖網絡模擬器評估強調長時間 rollout 穩定性而非單步誤差，正是因為物理模擬的價值在於軌跡而非下一步。任何學習動力學的論文若只報單步誤差，都應被視為證據不足。

Building conservation into architecture removes drift, but as the fundamental disagreements noted, hard constraints can also mask true dissipation. Correct practice reports unconstrained-model drift magnitude, judges whether it is negligible against physical dissipation scales, then decides on constraints. Evaluation of graph-network simulators by Sanchez-Gonzalez (2020) emphasises long-rollout stability rather than one-step error, because physical simulation value lies in trajectories, not the next step. Any learned-dynamics paper reporting only one-step error should be treated as insufficient evidence.

## 詳解 10：覆蓋率驗證的樣本量 Solution 10: Sample Size for Coverage Validation

要驗證名義百分之九十預測區間的真實覆蓋率，覆蓋指示量是伯努利變量，標準誤為覆蓋率乘一減覆蓋率除以樣本數再開方。樣本數一百時標準誤為零點零三，即覆蓋率估計本身有約三個百分點噪聲；樣本數九百時標準誤降至零點零一。若一百個測試點中八十五個被覆蓋，觀測覆蓋率百分之八十五，與名義值差五個百分點，約一點六七倍標準誤，證據提示可能過度自信但尚不決定性；九百點同樣比例則證據強得多。

Validating true coverage of a nominal ninety-percent prediction interval treats coverage indicators as Bernoulli variables, with standard error equal to the square root of coverage times one minus coverage divided by sample size. With one hundred samples the standard error is zero point zero three, so the coverage estimate itself has about three percentage points of noise; with nine hundred samples it falls to zero point zero one. If eighty-five of one hundred test points are covered, observed coverage is eighty-five percent, five points below nominal, about one point six seven standard errors, suggesting possible overconfidence without being decisive; the same proportion in nine hundred points is far stronger evidence.

$$
\mathrm{SE}=\sqrt{\frac{p(1-p)}{M}}=\sqrt{\frac{0.9\times0.1}{100}}=0.03,\qquad
M=900\Rightarrow\mathrm{SE}=0.01
$$

這個計算提醒我們，不確定性量化本身也有統計不確定性，小測試集上的校準結論必須附置信區間。分組校準進一步切分樣本，每組樣本更少，噪聲更大，需要在分辨率與可靠性之間權衡，或用平滑方法借力。Bishop (2006) 的機率框架與 Rasmussen (2006) 的貝葉斯回歸都要求把推斷不確定性貫徹到底，包括對評估指標本身的不確定性。科學報告的誤差棒若沒有自己的誤差棒，至少應說明樣本量。

The calculation reminds us that uncertainty quantification itself has statistical uncertainty, and calibration conclusions on small test sets need confidence intervals. Subgroup calibration splits samples further, making each group noisier, requiring trade-offs between resolution and reliability or smoothing methods that borrow strength. The probabilistic framework of Bishop (2006) and Bayesian regression of Rasmussen (2006) both demand carrying inference uncertainty through consistently, including uncertainty of evaluation metrics themselves. Error bars in scientific reports should at least state sample size if they lack error bars of their own.

## 總結與自學路線 Summary and Self-Study Route

本課的最終能力不是熟練某個框架，而是能為物理問題選擇合適的學習範式，並以物理判據審查結果。建議路線是先以線性模型與高斯過程建立基線與不確定性直覺，再學神經網絡與自動微分，接著做一個 PINN 反問題與一個符號迴歸或 SINDy 辨識，最後完成一個含洩漏檢查、校準與域外測試的完整專案。每一步都保留簡單基線作對照，並記錄失敗案例，因為失敗模式的分類正是專家知識的主要內容。

The final competence of this course is not fluency in one framework, but choosing the right learning paradigm for a physics problem and auditing results by physical criteria. A suggested route starts with linear models and Gaussian processes for baselines and uncertainty intuition, then neural networks and automatic differentiation, then one PINN inverse problem and one symbolic-regression or SINDy identification, and finally a complete project with leakage checks, calibration, and out-of-domain tests. Keep simple baselines at every step and record failure cases, because classification of failure modes is the main content of expert knowledge.

評估自己是否真正理解，可以用三個問題自測：能否在看數據前預言模型會在哪裡失敗，能否用物理語言解釋模型依賴的結構，能否設計一個實驗推翻自己的結論。若三者皆能，機器學習在你手中是科學工具；若只能報告測試分數，它仍只是擬合工具。原教材強調守恆、對稱與實驗檢驗，這三者在人工智能時代不但沒有過時，反而成為區分發現與擬合的最後防線。

Self-assessment uses three questions: can you predict where the model will fail before seeing data, explain in physical language what structure the model relies on, and design an experiment that would overturn your conclusion? If all three are possible, machine learning in your hands is a scientific tool; if only test scores can be reported, it remains a fitting tool. The original material emphasised conservation, symmetry, and experimental testing; in the age of AI these are not obsolete, but the last line distinguishing discovery from fitting.

## References

- Behler, J., & Parrinello, M. (2007). Generalized neural-network representation of high-dimensional potential-energy surfaces. *Physical Review Letters*, 98, 146401.
- Bengio, Y. (2009). Learning deep architectures for AI. *Foundations and Trends in Machine Learning*, 2(1), 1–127.
- Bishop, C. M. (2006). *Pattern Recognition and Machine Learning*. Springer.
- Brunton, S. L., Proctor, J. L., & Kutz, J. N. (2016). Discovering governing equations from data by sparse identification of nonlinear dynamical systems. *Proceedings of the National Academy of Sciences*, 113(15), 3932–3937.
- Butler, K. T., Davies, D. W., Cartwright, H., Isayev, O., & Walsh, A. (2018). Machine learning for molecular and materials science. *Nature*, 559, 547–555.
- Carleo, G., Cirac, I., Cranmer, K., et al. (2019). Machine learning and the physical sciences. *Reviews of Modern Physics*, 91, 045002.
- Cranmer, M., Sanchez-Gonzalez, A., Battaglia, P., et al. (2020). Discovering symbolic models from deep learning with inductive biases. *Advances in Neural Information Processing Systems*, 33.
- Gal, Y., & Ghahramani, Z. (2016). Dropout as a Bayesian approximation: Representing model uncertainty in deep learning. *Proceedings of the 33rd International Conference on Machine Learning*, 1050–1059.
- Jumper, J., Evans, R., Pritzel, A., et al. (2021). Highly accurate protein structure prediction with AlphaFold. *Nature*, 596, 583–589.
- Karniadakis, G. E., Kevrekidis, I. G., Lu, L., et al. (2021). Physics-informed machine learning. *Nature Reviews Physics*, 3, 422–440.
- Kendall, A., & Gal, Y. (2017). What uncertainties do we need in Bayesian deep learning for computer vision? *Advances in Neural Information Processing Systems*, 30.
- LeCun, Y., Bengio, Y., & Hinton, G. (2015). Deep learning. *Nature*, 521, 436–444.
- Raissi, M., Perdikaris, P., & Karniadakis, G. E. (2019). Physics-informed neural networks: A deep learning framework for solving forward and inverse problems involving nonlinear partial differential equations. *Journal of Computational Physics*, 378, 686–707.
- Rasmussen, C. E., & Williams, C. K. I. (2006). *Gaussian Processes for Machine Learning*. MIT Press.
- Sanchez-Gonzalez, A., Godwin, J., Pfaff, T., et al. (2020). Learning to simulate complex physics with graph networks. *Proceedings of the 37th International Conference on Machine Learning*, 8459–8468.
- Udrescu, S.-M., & Tegmark, M. (2020). AI Feynman: A physics-inspired method for symbolic regression. *Science Advances*, 6(16), eaay2631.
- Vaswani, A., Shazeer, N., Parmar, N., et al. (2017). Attention is all you need. *Advances in Neural Information Processing Systems*, 30.
