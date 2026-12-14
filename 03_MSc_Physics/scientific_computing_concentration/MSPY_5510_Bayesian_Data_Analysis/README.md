# MSPY 5510 — Bayesian Data Analysis for Physics

## 課程定位與學習路線

貝葉斯數據分析把未知參數、模型選擇與未來觀測都寫成概率分佈，並用條件概率把數據帶來的資訊系統地併入先驗知識。對物理學而言，這種語言特別自然：探測器響應、背景率、系統誤差與理論參數往往同時未知，而實驗結論不應只是一個點估計，還應交代在現有證據下各參數值有多可信、模型假設有多脆弱，以及新數據預期會呈現甚麼形態。

Bayesian data analysis represents unknown parameters, model choice, and future observations as probability distributions, using conditional probability to combine information from data systematically with prior knowledge. This language is especially natural in physics: detector response, background rates, systematic uncertainties, and theoretical parameters are often unknown simultaneously, and an experimental conclusion should not be merely a point estimate. It should also state how credible different parameter values are given the evidence, how fragile the modelling assumptions are, and what form new data are expected to take.

本課的核心不是背誦軟件指令，而是建立一條可審查的推理鏈：先寫生成模型，再檢查先驗在可觀測尺度上是否合理，然後計算後驗，診斷計算是否可信，最後用後驗預測與交叉驗證質問模型本身。若任何一環含糊，例如似然忽略了選擇效應、先驗把物理上不可能的區域給予大量質量，或馬可夫鏈根本未混合，精美的後驗圖只會把錯誤包裝得更精確。

The core of this course is not memorising software commands but building an auditable chain of reasoning: first write a generative model, then check whether the prior is sensible on the observable scale, compute the posterior, diagnose whether the computation is trustworthy, and finally question the model itself with posterior predictive checks and cross-validation. If any link is vague—for example, the likelihood ignores selection effects, the prior places large mass in physically impossible regions, or the Markov chain has not mixed—an elegant posterior plot merely packages error more precisely.

物理例子會貫穿全課，包括計數實驗中的訊號率、光譜線位置與寬度、多台探測器的校準常數、粒子衰變壽命，以及宇宙學參數的聯合約束。這些例子表面不同，骨架卻相同：觀測由潛在參數經噪聲與儀器效應生成；推斷就是反過來由觀測重建參數的不確定性。把正向模擬想清楚，通常比急於選擇採樣器更重要。

Physical examples run throughout the course, including signal rates in counting experiments, spectral-line positions and widths, calibration constants for several detectors, particle-decay lifetimes, and joint constraints on cosmological parameters. These examples look different on the surface but share the same skeleton: observations are generated from latent parameters through noise and instrumental effects, while inference reverses the process and reconstructs parameter uncertainty from observations. Thinking clearly about the forward simulation is usually more important than rushing to choose a sampler.

## 雙語關鍵概念表 Bilingual Key Concepts

| 中文概念 | English concept | 符號或定義 | 物理閱讀方式 |
|---|---|---|---|
| 先驗分佈 | Prior distribution | $p(\theta)$ | 看數據前對參數的知識與約束 |
| 似然 | Likelihood | $p(D\mid\theta)$ | 固定參數時產生已見數據的概率密度 |
| 後驗分佈 | Posterior distribution | $p(\theta\mid D)$ | 結合先驗與數據後的參數可信度 |
| 邊際似然／證據 | Marginal likelihood / evidence | $p(D\mid M)$ | 模型對數據的事前預測表現 |
| 共軛先驗 | Conjugate prior | Beta–二項、Gamma–Poisson | 後驗保持同一分佈族 |
| 弱資訊先驗 | Weakly informative prior | 排除荒謬值但不主導結論 | 用物理尺度正則化 |
| Jeffreys 先驗 | Jeffreys prior | $\pi(\theta)\propto\sqrt{\det I(\theta)}$ | 對參數重參數化不變 |
| 參考先驗 | Reference prior | 由資訊準則構造 | 令數據相對先驗影響最大化 |
| 可信區間 | Credible interval | $P(a<\theta<b\mid D)=0.95$ | 後驗質量所在的區間 |
| 最高密度區間 | Highest density interval, HDI | 區間內密度不低於區間外 | 最短的可信區間形式 |
| 馬可夫鏈蒙特卡洛 | Markov chain Monte Carlo, MCMC | 以後驗為平穩分佈的鏈 | 用相關樣本近似積分 |
| Metropolis–Hastings | Metropolis–Hastings | 提議加接受—拒絕 | 通用但可能混合緩慢 |
| Gibbs 採樣 | Gibbs sampling | 逐個抽全條件分佈 | 條件分佈易抽時高效 |
| Hamilton 蒙特卡洛 | Hamiltonian Monte Carlo, HMC | 動量加梯度軌跡 | 適合連續高維後驗 |
| 無掉頭採樣器 | No-U-Turn Sampler, NUTS | 自適應 HMC 軌跡長度 | Stan 等軟件的常用引擎 |
| 有效樣本量 | Effective sample size, ESS | 考慮自相關後的等效獨立樣本數 | 衡量 Monte Carlo 誤差 |
| 分裂 $\hat R$ | Split-$\hat R$ | 鏈內與鏈間變異比較 | 檢查多鏈是否一致 |
| 層次模型 | Hierarchical model | $\theta_i\sim p(\theta_i\mid\phi)$ | 群組間部分匯聚、共享強度 |
| 超先驗 | Hyperprior | $p(\phi)$ | 對群組層參數的先驗 |
| 收縮 | Shrinkage | 估計向群組中心拉近 | 噪聲大的群組收縮較多 |
| 貝葉斯因子 | Bayes factor | $B_{10}=p(D\mid M_1)/p(D\mid M_0)$ | 兩模型預測證據之比 |
| 後驗模型概率 | Posterior model probability | $p(M_k\mid D)$ | 結合模型先驗與證據 |
| 模型平均 | Bayesian model averaging | $\sum_k w_k p(\theta\mid M_k,D)$ | 保留模型不確定性 |
| 後驗預測分佈 | Posterior predictive distribution | $p(\tilde y\mid D)$ | 對新觀測的完整預測 |
| 後驗預測檢查 | Posterior predictive check, PPC | 比較 $y^{rep}$ 與 $y^{obs}$ | 發現模型系統性失配 |
| 留一交叉驗證 | Leave-one-out cross-validation, LOO | $\sum_i\log p(y_i\mid y_{-i})$ | 評估樣本外預測 |
| 變分推斷 | Variational inference | 以 $q(\theta)$ 近似後驗 | 快但可能低估不確定性 |
| 近似貝葉斯計算 | Approximate Bayesian computation, ABC | 模擬並接受接近觀測者 | 似然不可計算時使用 |
| 選擇效應 | Selection effect | 觸發與篩選改變觀測分佈 | 似然必須包含入選概率 |
| 系統誤差 | Systematic uncertainty | 共享的潛在擾動參數 | 造成參數間相關而非獨立噪聲 |

## 五個核心心智模型

### 心智模型 1：後驗是條件化的知識狀態

貝葉斯定理不是把主觀意見硬塞進科學，而是明確區分三種資訊來源：參數在看數據前被認為可能在哪裡、每個參數值產生已見數據的相對容易程度、以及更新後還剩下多少不確定性。後驗同時保留中心位置、寬度、偏態與參數間相關，因此比「最佳擬合值加對稱誤差」包含更多可供下一步決策使用的資訊。

Bayes' theorem does not force subjective opinion into science; it distinguishes three sources of information explicitly: where a parameter was thought to lie before seeing the data, how readily each parameter value would generate the observed data, and how much uncertainty remains after updating. The posterior retains location, width, skewness, and correlations among parameters, so it contains more decision-relevant information than a best-fit value with a symmetric error bar.

$$p(\theta\mid D,M)=\frac{p(D\mid\theta,M)\,p(\theta\mid M)}{p(D\mid M)},\qquad p(D\mid M)=\int p(D\mid\theta,M)p(\theta\mid M)\,d\theta$$

分母對同一模型內的參數推斷只是歸一化常數，但在比較模型時正是關鍵，因為它要求模型在看到數據前就把預測質量分配到可能結果上。一個過度靈活的模型若把質量攤得太薄，即使能事後貼合數據，也會在證據上受罰；這就是邊際似然內建的奧卡姆剃刀，而非額外貼上的懲罰項。

The denominator is only a normalising constant for parameter inference within one model, but it is central when comparing models because it requires a model to allocate predictive mass over possible outcomes before seeing the data. An overly flexible model that spreads its mass too thinly is penalised in the evidence even if it can fit the data retrospectively; this is the Occam factor built into the marginal likelihood, not an extra penalty pasted on afterwards.

```mermaid
flowchart LR
    A["物理理論與既往實驗"] --> B["先驗 p(theta)"]
    C["儀器與噪聲模型"] --> D["似然 p(D|theta)"]
    B --> E["後驗 p(theta|D)"]
    D --> E
    E --> F["參數結論"]
    E --> G["後驗預測"]
    G --> H["與新數據或複製數據比較"]
```

### 心智模型 2：先驗是模型的一部分，不是裝飾

先驗在參數尺度上看似平坦，並不代表它在可觀測尺度上中立；對方差、相關係數或非線性變換參數使用均勻先驗，常會把大量質量放到極端預測上。負責任的做法是做先驗預測檢查：從先驗抽參數、模擬數據，問這些模擬是否涵蓋物理上合理的量級，又是否經常產生荒謬的計數、能量或壽命。

A prior that looks flat on a parameter scale is not necessarily neutral on the observable scale; uniform priors on variances, correlations, or nonlinearly transformed parameters often place substantial mass on extreme predictions. Responsible practice uses prior predictive checking: draw parameters from the prior, simulate data, and ask whether those simulations cover physically reasonable magnitudes without frequently producing absurd counts, energies, or lifetimes.

弱資訊先驗的目標不是偷偷決定答案，而是排除與量綱、能量守恆或儀器範圍不相容的區域，並在數據稀少時穩定計算。當數據量增加，似然通常主導後驗；若結論對合理先驗仍高度敏感，正確反應不是挑一個令結果好看的先驗，而是報告敏感度，並承認現有數據尚未分辨該問題。

The aim of a weakly informative prior is not secretly to decide the answer, but to exclude regions incompatible with dimensions, energy conservation, or instrument range and to stabilise computation when data are sparse. As data accumulate, the likelihood usually dominates the posterior; if conclusions remain highly sensitive to reasonable priors, the correct response is not to choose the prior that makes the result attractive, but to report the sensitivity and admit that the present data do not yet resolve the question.

### 心智模型 3：MCMC 是用相關樣本做積分

多數物理後驗沒有解析形式，因為參數維度高、似然含積分或模擬器、且參數間有強相關。MCMC 不直接求出後驗密度曲面，而是構造一條以該後驗為平穩分佈的馬可夫鏈；鏈上樣本的平均、分位數與事件比例，便近似後驗期望、區間與概率。樣本不是新的實驗數據，而是數值積分的節點。

Most physical posteriors have no closed form because dimensionality is high, the likelihood contains integrals or a simulator, and parameters are strongly correlated. MCMC does not directly recover the whole posterior density surface; it constructs a Markov chain whose stationary distribution is that posterior. Averages, quantiles, and event proportions along the chain then approximate posterior expectations, intervals, and probabilities. The samples are not new experimental data but nodes for numerical integration.

$$\mathbb{E}[g(\theta)\mid D]=\int g(\theta)p(\theta\mid D)d\theta\approx\frac{1}{S}\sum_{s=1}^{S}g(\theta^{(s)})$$

因此診斷問題有兩層：鏈是否已到達目標分佈，以及有限相關樣本帶來的 Monte Carlo 誤差有多大。前者靠多鏈、分散起始點與 $\hat R$ 等工具檢查；後者靠有效樣本量估計。把迭代次數寫得很大並不自動證明任何一層合格，尤其當後驗有漏斗形幾何或多個分離模態時。

Diagnostics therefore have two layers: whether the chain has reached the target distribution, and how large the Monte Carlo error from finitely many correlated samples is. The first is checked with multiple chains, dispersed starting points, and tools such as $\hat R$; the second is estimated through effective sample size. Reporting a huge iteration count automatically proves neither layer, especially when the posterior has funnel geometry or several separated modes.

### 心智模型 4：層次模型在完全匯聚與不匯聚之間學習折衷

多台探測器、多個能量箱或多間實驗室各有自己的參數時，完全分開估計會讓數據少的群組被噪聲支配，完全合併又假裝群組間毫無差異。層次模型把群組參數視為來自共同分佈，群組層的均值與散布也由數據學習；每個群組的後驗因此是自身數據與群體資訊之間的精確權衡，這稱為部分匯聚。

When several detectors, energy bins, or laboratories each have their own parameter, estimating them completely separately lets noise dominate groups with little data, while complete pooling pretends that groups do not differ at all. A hierarchical model treats group parameters as drawn from a common distribution whose mean and spread are also learned from data; each group's posterior is then a precise compromise between its own data and population information, known as partial pooling.

$$y_{ij}\mid\theta_i\sim p(y_{ij}\mid\theta_i),\qquad \theta_i\mid\mu,\tau\sim\mathcal{N}(\mu,\tau^2),\qquad p(\mu,\tau)\ \text{為超先驗}$$

收縮不是把所有結果強行拉向平均，而是按相對精度加權：測量精確的群組主要由自身數據決定，測量粗糙的群組借用更多群體資訊。若群組確實來自不同物理機制，單一正態群體分佈可能過度收縮異常者，此時應考慮重尾群體分佈、混合模型或把已知差異寫成共變量。

Shrinkage does not forcibly drag every result toward the mean; it weights by relative precision. Precisely measured groups are governed mainly by their own data, whereas imprecisely measured groups borrow more population information. If groups truly arise from different physical mechanisms, a single normal population distribution may over-shrink genuine outliers, and a heavy-tailed population distribution, mixture model, or covariates representing known differences should be considered.

```mermaid
flowchart TD
    A["超先驗 p(mu, tau)"] --> B["群體分佈 theta_i ~ Normal(mu, tau)"]
    B --> C1["探測器 1 參數"]
    B --> C2["探測器 2 參數"]
    B --> C3["探測器 i 參數"]
    C1 --> D1["觀測 y1j"]
    C2 --> D2["觀測 y2j"]
    C3 --> D3["觀測 yij"]
    D1 --> E["聯合後驗：部分匯聚"]
    D2 --> E
    D3 --> E
```

### 心智模型 5：模型檢查問的是預測，而不只是擬合

參數後驗永遠以模型為條件；若似然寫錯，後驗可以在錯誤模型內非常精確。後驗預測檢查把後驗參數重新放回生成過程，模擬複製數據集，再比較尾部、最大值、零計數比例、相關結構等特徵。模型若系統性地產生不了已見數據的某個面向，問題便暴露在可理解的觀測尺度上。

A parameter posterior is always conditional on the model; if the likelihood is wrong, the posterior can be very precise inside the wrong model. Posterior predictive checking puts posterior parameters back into the generative process, simulates replicated datasets, and compares features such as tails, maxima, proportions of zeros, and correlation structure. If the model systematically cannot produce some aspect of the observed data, the problem is exposed on an interpretable observational scale.

$$p(\tilde y\mid D)=\int p(\tilde y\mid\theta)p(\theta\mid D)\,d\theta,\qquad p_B=P\bigl(T(y^{rep},\theta)\ge T(y^{obs},\theta)\mid y^{obs}\bigr)$$

預測檢查與模型比較回答不同問題：前者問單一模型是否足以描述數據的相關面向，後者問哪個候選模型事前預測得更好或樣本外表現更佳。兩者不能互相替代；貝葉斯因子勝出的模型仍可能絕對意義上不合格，而通過某個檢查統計量的模型也未必是預測最佳者。

Predictive checking and model comparison answer different questions: the former asks whether one model adequately describes relevant aspects of the data, whereas the latter asks which candidate predicted better in advance or performs better out of sample. Neither replaces the other; a model winning a Bayes factor may still be inadequate in absolute terms, and a model passing one test statistic need not be the best predictor.

## 三個根本分歧

### 根本分歧 1：先驗應表達真實信念，還是提供客觀預設？

主觀貝葉斯一方的最強論證是：概率本來就是在給定資訊下對不確定性的量化，假裝沒有先驗知識並不會令分析更客觀，只會把假設藏進參數化與模型選擇裡。既往實驗、理論約束與儀器規格都是真資訊；若一位物理學家明知耦合常數不可能大到某個量級，卻使用容許該區域的先驗，後驗便浪費數據去排除早已知道不可能的情形，模型證據也會被不必要的先驗體積稀釋。

The strongest argument from subjective Bayesians is that probability is inherently a quantification of uncertainty given information; pretending to have no prior knowledge does not make an analysis more objective, it merely hides assumptions inside parameterisation and model choice. Previous experiments, theoretical constraints, and instrument specifications are real information. If a physicist knows a coupling cannot plausibly reach a certain magnitude yet uses a prior allowing that region, the posterior wastes data excluding what was already known to be impossible, and model evidence is diluted by unnecessary prior volume.

客觀貝葉斯一方的最強論證是：公共科學需要可重現的預設程序，不能讓結論取決於分析者個人品味，尤其當不同團隊要比較同一數據時。Jeffreys 先驗與參考先驗嘗試由似然幾何構造預設，讓數據盡量主導後驗，並在重參數化下保持一致；它們不是宣稱「完全無知」，而是提供一個可公開辯論、可審計的慣例，正如頻率學派的顯著性門檻也是慣例。

The strongest argument from objective Bayesians is that public science needs reproducible default procedures and cannot let conclusions depend on an analyst's personal taste, especially when different teams compare the same data. Jeffreys and reference priors attempt to construct defaults from likelihood geometry, letting data dominate the posterior as much as possible while remaining consistent under reparameterisation. They do not claim complete ignorance; they provide a publicly debatable, auditable convention, just as frequentist significance thresholds are conventions.

實務上的裁決通常是分工而非勝負：參數估計可用弱資訊或參考先驗並報告敏感度，模型證據則必須特別小心，因為不當先驗會直接改變貝葉斯因子。無論採哪種立場，先驗都應寫明尺度、理由與替代選擇下的結果；不能審查的先驗，無論自稱主觀還是客觀，都不是好的科學輸入。

The practical resolution is usually a division of labour rather than a winner: parameter estimation may use weakly informative or reference priors with sensitivity reported, while model evidence requires special care because improper priors directly alter Bayes factors. Whichever position is adopted, the prior's scale, rationale, and results under alternatives should be stated; an unauditable prior is poor scientific input whether it calls itself subjective or objective.

### 根本分歧 2：模型比較應看邊際似然，還是樣本外預測？

支持貝葉斯因子的一方指出，邊際似然完整平均了參數不確定性，並自動懲罰把預測質量浪費在未出現結果上的靈活模型；它還能比較非嵌套模型，並透過後驗模型概率直接進入模型平均。對「是否存在新粒子」這類離散假設問題，證據比值正是問題本身要求的量，而非僅僅預測下一筆數據的工具。

Supporters of Bayes factors point out that the marginal likelihood fully averages over parameter uncertainty and automatically penalises flexible models that waste predictive mass on outcomes that did not occur. It can also compare non-nested models and feed directly into model averaging through posterior model probabilities. For discrete hypothesis questions such as whether a new particle exists, the evidence ratio is precisely the quantity the question asks for, not merely a tool for predicting the next datum.

支持交叉驗證與 LOO 的一方反駁：邊際似然對先驗尾部極為敏感，兩個分析者用同樣「合理」但寬度不同的先驗可得到相反結論，這就是 Lindley 悖論的教訓。預測準則直接量度模型對未見數據的對數預測密度，與科學上常用的「模型能否推廣」問題貼合，而且可用 Pareto 平滑重要性採樣從後驗抽樣近似計算，附帶標準誤。

Supporters of cross-validation and LOO reply that the marginal likelihood is extremely sensitive to prior tails: two analysts using equally reasonable priors of different widths can reach opposite conclusions, the lesson of Lindley's paradox. Predictive criteria directly measure a model's log predictive density for unseen data, matching the common scientific question of whether a model generalises, and can be approximated from posterior draws by Pareto-smoothed importance sampling with a standard error.

裁決取決於問題類型：檢驗離散存在性、計算模型後驗概率時用證據，但必須做先驗敏感度分析；選擇預測模型、比較連續近似的靈活度時用 LOO 或交叉驗證。把貝葉斯因子套上「強證據」標籤卻不報告先驗寬度，或把 LOO 差異小於其標準誤仍宣稱勝負，都是把不確定性藏起來。

The resolution depends on the question type: use evidence for discrete existence claims and posterior model probabilities, but always with prior sensitivity analysis; use LOO or cross-validation when choosing predictive models or comparing flexibility among continuous approximations. Attaching a strong-evidence label to a Bayes factor without reporting prior width, or declaring a winner when an LOO difference is smaller than its standard error, both hide uncertainty.

```mermaid
flowchart TD
    A["模型比較問題"] --> B{"問題類型"}
    B -->|"離散假設是否存在"| C["邊際似然與貝葉斯因子"]
    B -->|"哪個模型預測較好"| D["LOO / 交叉驗證"]
    B -->|"模型本身是否合格"| E["後驗預測檢查"]
    C --> F["必須報告先驗敏感度"]
    D --> G["必須報告差異的標準誤"]
    E --> H["選有科學意義的檢查統計量"]
```

### 根本分歧 3：可信區間的直接概率解讀，是否足以取代頻率覆蓋？

貝葉斯一方的最強論證是：實驗完成後，科學家真正想問的是「在已見數據與模型下，參數落在這個範圍的概率是多少」，可信區間直接回答這一點，還能自然處理邊界、偏態與參數相關。對壽命、質量下限這類有物理邊界的量，後驗不會把質量分到負值區間，解讀也毋須訴諸假想的重複實驗。

The strongest Bayesian argument is that after an experiment, scientists really want to ask: given the observed data and model, what is the probability that the parameter lies in this range? Credible intervals answer that directly and handle boundaries, skewness, and parameter correlations naturally. For quantities with physical boundaries such as lifetimes or mass limits, the posterior assigns no mass to negative values, and interpretation needs no appeal to hypothetical repeated experiments.

頻率學派一方的最強論證是：程序的長期錯誤率同樣重要，尤其在監管、發現宣稱與多重檢驗場景。若先驗選得差或模型錯誤，名義上 95% 的可信區間在重複使用時可能只覆蓋真值 70% 的時間；覆蓋率校準、模擬研究與盲分析因此不是過時儀式，而是防止自我欺騙的制度設計。

The strongest frequentist argument is that long-run error rates of procedures also matter, especially in regulation, discovery claims, and multiple-testing settings. If the prior is poorly chosen or the model is wrong, a nominal 95% credible interval may cover the truth only 70% of the time under repeated use. Coverage calibration, simulation studies, and blind analysis are therefore not obsolete rituals but institutional safeguards against self-deception.

成熟的物理分析會同時使用兩種語言：報告後驗與可信區間作科學解讀，同時用模擬檢查該程序在相關真值範圍內的覆蓋與偏差。貝葉斯方法並不免除校準責任；先驗預測檢查、模擬式校準與後驗預測檢查，正是把頻率學派的紀律帶回貝葉斯工作流程的工具。

A mature physics analysis uses both languages: report the posterior and credible interval for scientific interpretation, while using simulation to check the procedure's coverage and bias over relevant true values. Bayesian methods do not remove the duty of calibration; prior predictive checks, simulation-based calibration, and posterior predictive checks are precisely tools that bring frequentist discipline back into the Bayesian workflow.

## 十個深度問題

1. 深度問題：為何平坦先驗不是「無資訊」？請比較對標準差 $\sigma$、方差 $\sigma^2$ 與 $\log\sigma$ 使用均勻先驗時，隱含的密度如何互相變換。
   Deep question: Why is a flat prior not uninformative? Compare the implied densities when uniformity is placed on the standard deviation $\sigma$, the variance $\sigma^2$, and $\log\sigma$.

2. 深度問題：似然與後驗在形狀上何時相同、何時差異巨大？請用先驗寬度與數據精度之比解釋，並舉一個物理邊界的例子。
   Deep question: When do likelihood and posterior have the same shape, and when do they differ greatly? Explain using the ratio of prior width to data precision, with a physical-boundary example.

3. 深度問題：Metropolis–Hastings 的接受概率為何能保證正確的平穩分佈？請從細緻平衡條件推導，並說明提議分佈的角色。
   Deep question: Why does the Metropolis–Hastings acceptance probability guarantee the correct stationary distribution? Derive it from detailed balance and explain the proposal distribution's role.

4. 深度問題：Gibbs 採樣為何不需要接受步驟，卻仍可能混合極慢？請用強相關二元正態後驗說明。
   Deep question: Why does Gibbs sampling need no acceptance step yet can still mix extremely slowly? Illustrate with a strongly correlated bivariate normal posterior.

5. 深度問題：HMC 利用梯度後，維度擴展性為何優於隨機漫步 Metropolis？步長與軌跡長度各控制甚麼誤差？
   Deep question: Why does HMC scale better with dimension than random-walk Metropolis once gradients are used? What errors do step size and trajectory length each control?

6. 深度問題：層次模型中的 $\tau$ 後驗若集中在零附近，代表甚麼？為何 $\tau$ 的超先驗在群組數少時特別重要？
   Deep question: What does it mean if the posterior for $\tau$ in a hierarchical model concentrates near zero? Why is the hyperprior for $\tau$ especially important when there are few groups?

7. 深度問題：貝葉斯因子為何會隨先驗變寬而越來越支持零假設，即使點估計不變？這與奧卡姆因子有何關係？
   Deep question: Why does a Bayes factor increasingly favour the null as the prior widens, even when the point estimate is unchanged? How is this related to the Occam factor?

8. 深度問題：後驗預測 $p$ 值為何傾向保守、很少接近 0 或 1？它與頻率學派 $p$ 值在條件對象上有何不同？
   Deep question: Why do posterior predictive $p$-values tend to be conservative and rarely near 0 or 1? How do they differ from frequentist $p$-values in what they condition on?

9. 深度問題：模型平均的預測方差為何包含組間項？在甚麼意義下模型平均比選出單一最佳模型更誠實，又在甚麼情況下反而誤導？
   Deep question: Why does model-averaged predictive variance contain a between-model term? In what sense is model averaging more honest than selecting one best model, and when can it mislead instead?

10. 深度問題：選擇效應與觸發閾值如何改變似然？若忽略入選概率，訊號率後驗會往哪個方向偏，為甚麼？
    Deep question: How do selection effects and trigger thresholds change the likelihood? If the inclusion probability is ignored, in which direction is the signal-rate posterior biased, and why?

## Deep Dive 1：先驗、似然與共軛結構

共軛先驗的價值不只在計算方便，更在於它把「先驗等效於多少虛擬數據」說得一清二楚。Beta 先驗的兩個參數可讀作先驗的成功與失敗次數，Gamma 先驗可讀作先驗事件數與曝光時間，正態先驗的精度則與數據精度直接相加。當後驗解析可得時，我們能逐項檢查數據如何移動中心、收窄寬度，而不是把一切交給黑箱採樣器。

The value of conjugate priors is not only computational convenience; they make explicit how much pseudo-data a prior is worth. The two parameters of a Beta prior read as prior successes and failures, a Gamma prior as prior events and exposure time, and normal prior precision adds directly to data precision. When the posterior is available analytically, we can inspect term by term how data move the centre and narrow the width instead of handing everything to a black-box sampler.

$$ \theta\mid D\sim\mathrm{Beta}(\alpha+s,\ \beta+n-s),\qquad \lambda\mid D\sim\mathrm{Gamma}\!\left(\alpha+\sum_i y_i,\ \beta+\sum_i t_i\right) $$

上式第二個 Gamma 分佈採用率參數化，即第二個參數是率而非尺度；混淆兩種參數化是實作中最常見的錯誤之一，寫報告時必須註明。物理計數實驗中，訊號率 $\lambda$ 的後驗均值是先驗虛擬計數加實際計數、除以先驗虛擬曝光加實際曝光，這個加權平均的直覺在非共軛模型中依然成立，只是權重由似然曲率決定。

The second Gamma distribution above uses the rate parameterisation, meaning its second parameter is a rate rather than a scale; confusing the two parameterisations is among the most common implementation errors and must be flagged in reports. In a physics counting experiment, the posterior mean of a signal rate $\lambda$ is prior pseudo-counts plus actual counts divided by prior pseudo-exposure plus actual exposure. That weighted-average intuition survives in non-conjugate models, except that the weights are then set by likelihood curvature.

Jeffreys 先驗由 Fisher 資訊的平方根行列式定義，目的是讓先驗在參數變換下自動帶上正確的 Jacobian，從而使「平坦」這個概念不依賴座標選擇。對 Bernoulli 概率，Fisher 資訊為 $1/[\theta(1-\theta)]$，所以 Jeffreys 先驗正比於 $\theta^{-1/2}(1-\theta)^{-1/2}$，即 Beta$(1/2,1/2)$；注意它在邊界附近上升而非下降，因為靠近 0 或 1 時少量數據就能提供相對多的資訊。

The Jeffreys prior is defined through the square root of the determinant of Fisher information so that it automatically carries the correct Jacobian under parameter transformations, making flatness independent of coordinate choice. For a Bernoulli probability, Fisher information is $1/[\theta(1-\theta)]$, so the Jeffreys prior is proportional to $\theta^{-1/2}(1-\theta)^{-1/2}$, namely Beta$(1/2,1/2)$. Note that it rises near the boundaries rather than falling, because near 0 or 1 a small amount of data carries relatively much information.

$$\pi_J(\theta)\propto\sqrt{\det I(\theta)},\qquad I(\theta)=-\mathbb{E}\left[\frac{\partial^2}{\partial\theta^2}\log p(D\mid\theta)\right]$$

不當先驗（積分無窮）並非一律禁用：對位置參數的平坦先驗常給出正常後驗。但它使邊際似然只定義到任意常數，因此不能直接用於貝葉斯因子；這是初學者最容易踩中的陷阱。凡是要比較模型，先驗必須是正常分佈，而且其寬度就是結論的一部分，必須一併報告。

Improper priors, whose integral diverges, are not universally forbidden: a flat prior on a location parameter often yields a proper posterior. But it leaves the marginal likelihood defined only up to an arbitrary constant, so it cannot be used directly in Bayes factors; this is the trap beginners most often fall into. Whenever models are compared, priors must be proper distributions, and their widths are part of the conclusion and must be reported with it.

```mermaid
flowchart LR
    A["先驗預測檢查"] --> B{"模擬數據合理嗎"}
    B -->|"否：量級荒謬"| C["收窄或改用重尾先驗"]
    C --> A
    B -->|"是"| D["結合似然得後驗"]
    D --> E["敏感度分析：換合理先驗"]
    E --> F{"結論穩定嗎"}
    F -->|"是"| G["報告後驗"]
    F -->|"否"| H["報告不穩定並承認數據不足"]
```

## Deep Dive 2：MCMC 家族與診斷

Metropolis–Hastings 的核心是提議—接受機制：從提議分佈抽候選點，按後驗密度比與提議不對稱性的修正決定接受與否。這個規則保證鏈滿足細緻平衡，因此以目標後驗為平穩分佈；提議分佈不影響正確性，只影響效率。隨機漫步提議太窄時接受率高但移動慢，太寬時多數提議被拒、鏈原地踏步，最優接受率在高維約為 0.234、一維約為 0.44。

The core of Metropolis–Hastings is a propose-and-accept mechanism: draw a candidate from a proposal distribution and accept or reject it according to the posterior density ratio corrected for proposal asymmetry. This rule ensures detailed balance, so the chain's stationary distribution is the target posterior; the proposal affects efficiency, not correctness. A random-walk proposal that is too narrow accepts often but moves slowly, while one that is too wide is mostly rejected and the chain stays put. Optimal acceptance is about 0.234 in high dimensions and about 0.44 in one dimension.

$$\alpha(\theta\to\theta')=\min\left\{1,\ \frac{p(\theta'\mid D)\,q(\theta\mid\theta')}{p(\theta\mid D)\,q(\theta'\mid\theta)}\right\}$$

Gibbs 採樣是 Metropolis–Hastings 的特例：每次用全條件分佈本身作提議，接受概率恆為 1。它在條件分佈易抽時極方便，但當參數強相關時，鏈只能沿座標軸小步挪動，混合可以慢得驚人。層次模型的漏斗幾何正是典型災難：群組散布 $\tau$ 小時群組參數被壓縮在窄縫中，大時又散開，座標式更新難以穿越。

Gibbs sampling is a special case of Metropolis–Hastings in which each proposal is the full conditional distribution itself, so the acceptance probability is identically 1. It is extremely convenient when conditionals are easy to draw from, but when parameters are strongly correlated the chain can only shuffle along coordinate axes and mixing can be astonishingly slow. The funnel geometry of hierarchical models is the classic disaster: when group spread $\tau$ is small, group parameters are compressed into a narrow neck, and when it is large they spread out, so coordinate-wise updates struggle to traverse the geometry.

HMC 把參數想像成在勢能面 $U(\theta)=-\log p(\theta\mid D)$ 上滑動的粒子，引入動量後沿 Hamilton 方程的軌跡移動，再用 Metropolis 步驟修正數值積分誤差。梯度讓提議能沿後驗的等高線長距離滑行而非盲目擴散，維度擴展性因此大幅改善；NUTS 進一步自動選擇軌跡長度，避免回到起點附近的掉頭浪費。代價是需要可微的對數後驗與仔細的步長調適。

HMC imagines the parameters as a particle sliding on the potential-energy surface $U(\theta)=-\log p(\theta\mid D)$; after introducing momentum, it follows Hamiltonian trajectories and then corrects numerical integration error with a Metropolis step. Gradients let proposals glide long distances along posterior contours instead of diffusing blindly, greatly improving dimensional scaling. NUTS further chooses trajectory length automatically, avoiding wasteful U-turns back toward the starting point. The price is a differentiable log posterior and careful step-size adaptation.

$$H(\theta,r)=U(\theta)+\tfrac{1}{2}r^{\mathsf T}M^{-1}r,\qquad \dot\theta=M^{-1}r,\qquad \dot r=-\nabla U(\theta)$$

診斷方面，現代實務使用秩歸一化分裂 $\hat R$ 並要求其接近 1（常用門檻約 1.01 而非舊文獻的 1.1 或 1.2），同時檢查 bulk 與 tail 有效樣本量、發散轉移與樹深度飽和。發散轉移表示數值積分在高曲率區域失敗，該區域的後驗質量可能被系統性漏掉；增加目標接受率或重參數化通常比單純跑更久更有效。

For diagnostics, modern practice uses rank-normalised split-$\hat R$ and requires it close to 1, with a common threshold around 1.01 rather than the 1.1 or 1.2 of older literature, while also checking bulk and tail effective sample sizes, divergent transitions, and tree-depth saturation. Divergent transitions mean numerical integration failed in a high-curvature region, whose posterior mass may be systematically missed; raising the target acceptance rate or reparameterising is usually more effective than merely running longer.

```mermaid
stateDiagram-v2
    [*] --> 提議候選點
    提議候選點 --> 計算接受概率
    計算接受概率 --> 接受移動: 以概率 alpha
    計算接受概率 --> 拒絕停留: 以概率 1-alpha
    接受移動 --> 記錄樣本
    拒絕停留 --> 記錄樣本
    記錄樣本 --> 提議候選點: 下一迭代
```

```python
import numpy as np

def metropolis_hastings(log_post, theta0, n_steps, step, rng):
    theta = theta0
    draws = np.empty(n_steps)
    logp = log_post(theta)
    accepted = 0
    for i in range(n_steps):
        proposal = theta + rng.normal(0.0, step)
        logp_prop = log_post(proposal)
        if np.log(rng.uniform()) < logp_prop - logp:
            theta, logp = proposal, logp_prop
            accepted += 1
        draws[i] = theta
    return draws, accepted / n_steps
```

## Deep Dive 3：層次模型與物理校準

八所學校問題是層次模型的經典教材案例：八個效應估計各自帶有大標準誤，單獨看幾乎全不顯著，層次分析卻能估計整體平均效應並把各校估計按精度收縮。它的教訓可直接搬到物理：多台探測器的校準常數、多個運行期的背景率、多個能量箱的效率，都既有共同來源又有個別差異，正是部分匯聚的用武之地。

The eight-schools problem is the classic textbook case for hierarchical models: eight effect estimates each carry a large standard error and look almost entirely non-significant individually, yet hierarchical analysis estimates the overall mean effect and shrinks each school's estimate according to its precision. The lesson transfers directly to physics: calibration constants of several detectors, background rates across running periods, and efficiencies across energy bins all have both common origins and individual differences, exactly where partial pooling earns its keep.

在正態—正態情形下，群組後驗均值是群組觀測均值與群體均值的精度加權平均，收縮比例由 $\sigma_i^2/(\sigma_i^2+\tau^2)$ 給出。群組測量越粗糙（$\sigma_i$ 大）或群體越同質（$\tau$ 小），收縮越強；反之群組數據精確或群體異質性大時，各群組基本自立。這個公式值得背下來，因為它把「借用強度」從口號變成可計算的量。

In the normal–normal case, a group's posterior mean is the precision-weighted average of its observed mean and the population mean, with shrinkage fraction $\sigma_i^2/(\sigma_i^2+\tau^2)$. The cruder a group's measurement (large $\sigma_i$) or the more homogeneous the population (small $\tau$), the stronger the shrinkage; conversely, precise group data or large population heterogeneity lets each group stand on its own. This formula is worth memorising because it turns borrowing strength from a slogan into a computable quantity.

$$\hat\theta_i=\frac{\bar y_i/\sigma_i^2+\mu/\tau^2}{1/\sigma_i^2+1/\tau^2},\qquad \mathrm{Var}(\theta_i\mid y_i,\mu,\tau)=\left(\frac{1}{\sigma_i^2}+\frac{1}{\tau^2}\right)^{-1}$$

非中心參數化是層次模型計算的關鍵技巧：把 $\theta_i=\mu+\tau z_i$、$z_i\sim\mathcal{N}(0,1)$ 寫進模型，使採樣器在單位尺度上移動，避免漏斗頸部的極端曲率。當每組數據稀少時非中心化通常大勝；當每組數據豐富、$\theta_i$ 被自身似然牢牢固定時，中心參數化反而較好。選哪種應由診斷與有效樣本量決定，而非習慣。

Non-centred parameterisation is the key computational trick for hierarchical models: write $\theta_i=\mu+\tau z_i$ with $z_i\sim\mathcal{N}(0,1)$ into the model so the sampler moves on a unit scale and avoids the extreme curvature of the funnel neck. When data per group are sparse, non-centring usually wins decisively; when each group has abundant data pinning $\theta_i$ through its own likelihood, the centred form can be better. The choice should be made by diagnostics and effective sample size, not by habit.

層次結構還能承載系統誤差：共享的能量刻度誤差、光度不確定性或理論修正可寫成共同潛在參數，使各通道的後驗自動帶有正確相關。忽略這種相關會把多通道合併的精度高估數倍；把它寫進生成模型，相關結構便由後驗抽樣自然傳播到任何衍生量，例如截面比值或聯合置信區域。

Hierarchical structure can also carry systematic uncertainties: a shared energy-scale error, luminosity uncertainty, or theoretical correction can be written as a common latent parameter, so posteriors across channels automatically acquire the correct correlations. Ignoring such correlations can overstate the precision of a multi-channel combination severalfold; writing them into the generative model lets posterior draws propagate the correlation structure naturally into any derived quantity, such as cross-section ratios or joint credible regions.

```mermaid
flowchart TD
    A["共享系統誤差 phi"] --> B1["通道 1 似然"]
    A --> B2["通道 2 似然"]
    A --> B3["通道 3 似然"]
    C["訊號參數 theta"] --> B1
    C --> B2
    C --> B3
    B1 --> D["聯合後驗抽樣"]
    B2 --> D
    B3 --> D
    D --> E["衍生量：比值、總截面、聯合區間"]
```

## Deep Dive 4：證據、貝葉斯因子與預測比較

邊際似然可直覺理解為模型在參數先驗下對數據的平均預測密度：模型先承諾一組預測，再按數據實際落點計分。拉普拉斯近似把這件事拆成最佳擬合似然乘以奧卡姆因子，後者約等於後驗寬度與先驗寬度之比；參數被數據約束得越緊、而先驗越寬，浪費的預測體積越大，證據受罰越重。

The marginal likelihood can be understood intuitively as a model's average predictive density for the data under its parameter prior: the model first commits to a set of predictions and is then scored by where the data actually fell. The Laplace approximation splits this into the best-fit likelihood times an Occam factor, roughly the ratio of posterior width to prior width. The more tightly data constrain a parameter relative to a wide prior, the more predictive volume was wasted and the heavier the evidence penalty.

$$\log p(D\mid M)\approx\log p(D\mid\hat\theta,M)+\log\frac{(2\pi)^{k/2}|\Sigma_{post}|^{1/2}}{V_{prior}}$$

貝葉斯因子的解讀尺度（如 Kass 與 Raftery 的分級）只是溝通慣例，不是自然定律；$B_{10}=10$ 表示數據在 $M_1$ 下的事前預測密度是 $M_0$ 的十倍，至於這是否足以宣稱發現，還取決於模型先驗概率、替代假設是否完整、以及系統誤差是否被誠實建模。把因子換算成後驗模型概率時，模型先驗必須同時交代。

Interpretation scales for Bayes factors, such as the Kass and Raftery grades, are communication conventions rather than laws of nature. $B_{10}=10$ means the data's prior predictive density under $M_1$ is ten times that under $M_0$; whether that suffices to claim a discovery further depends on prior model probabilities, whether the alternative hypotheses are complete, and whether systematic uncertainties were modelled honestly. When converting a factor into posterior model probabilities, the model priors must be stated alongside.

預測路線以期望對數逐點預測密度（elpd）為核心，LOO 交叉驗證估計每個觀測在被留出時的預測表現，WAIC 則用後驗內近似。兩者都應報告差異的標準誤：elpd 差 4 而標準誤 6，意味數據尚未分辨模型，正確結論是保留兩者或做模型疊加（stacking），而非硬選贏家。Pareto $k$ 診斷則警告哪些觀測對 LOO 近似不可靠、需要真正重跑留一擬合。

The predictive route centres on the expected log pointwise predictive density (elpd): LOO cross-validation estimates each observation's predictive performance when held out, while WAIC approximates it from within the posterior. Both should report the standard error of differences: an elpd difference of 4 with standard error 6 means the data have not yet separated the models, and the correct conclusion is to retain both or use stacking rather than force a winner. Pareto $k$ diagnostics warn which observations make the LOO approximation unreliable and need genuine leave-one-out refits.

模型平均把模型不確定性傳播進預測：權重可來自後驗模型概率，也可來自以預測表現為目標的疊加權重。要注意平均後的預測方差包含模型間分歧項，因此通常比單一最佳模型的方差更大而非更小；這正是誠實之處——它承認我們不知道哪個模型是對的。早期教材若宣稱模型平均必然降低方差，是把「降低預測誤差的期望」與「縮小報告的不確定性」混為一談。

Model averaging propagates model uncertainty into prediction: weights may come from posterior model probabilities or from stacking weights aimed at predictive performance. Note that averaged predictive variance includes a between-model disagreement term, so it is usually larger, not smaller, than a single best model's variance; that is precisely its honesty, acknowledging that we do not know which model is right. Claims that model averaging necessarily reduces variance confuse reducing expected prediction error with shrinking reported uncertainty.

## Deep Dive 5：後驗預測檢查與進階近似

後驗預測檢查的藝術在於選檢查統計量：它應瞄準模型可能出錯且科學上重要的面向，例如光譜殘差的最大偏差、零計數比例、尾部事件數、時間自相關或不同探測器間的相關。對每個後驗抽樣模擬一份複製數據並計算同一統計量，便得到該統計量在模型下的參考分佈；觀測值若落在極端尾部，模型在該面向失配。

The art of posterior predictive checking lies in choosing the test statistic: it should target aspects where the model might fail and that matter scientifically, such as the maximum spectral residual, the proportion of zero counts, the number of tail events, temporal autocorrelation, or correlations between detectors. Simulating a replicated dataset from each posterior draw and computing the same statistic gives its reference distribution under the model; if the observed value falls in an extreme tail, the model is misspecified in that aspect.

因為複製數據與觀測數據共享同一批後驗抽樣，後驗預測 $p$ 值天生保守，傾向避開 0 與 1；因此它適合作診斷警報而非正式檢驗，更不能用「$p_B=0.4$ 故模型正確」作結。圖形化檢查往往比單一數字更有力：把複製數據的包絡疊在觀測光譜上，系統性波紋或尾部缺失一眼可見。

Because replicated and observed data share the same posterior draws, posterior predictive $p$-values are inherently conservative and tend to avoid 0 and 1. They are therefore suited as diagnostic alarms rather than formal tests, and one must not conclude that a model is correct merely because $p_B=0.4$. Graphical checks are often more powerful than a single number: overlaying the envelope of replicated datasets on an observed spectrum makes systematic wiggles or missing tails visible at a glance.

當似然不可計算（例如只有模擬器）時，近似貝葉斯計算從先驗抽參數、模擬數據、保留摘要統計量接近觀測者；其準確性受摘要選擇與容忍閾值限制。變分推斷則把後驗近似問題變成最佳化，速度快但近似族太窄時會低估方差與相關。高斯過程回歸提供另一種非參數貝葉斯視角：把未知函數本身視為隨機過程，以核函數編碼平滑性，常用於內插探測器響應或模擬器仿真。

When the likelihood is intractable, for example with only a simulator available, approximate Bayesian computation draws parameters from the prior, simulates data, and keeps those whose summary statistics are close to the observed ones; its accuracy is limited by summary choice and tolerance threshold. Variational inference turns posterior approximation into optimisation, which is fast but underestimates variance and correlation when the approximating family is too narrow. Gaussian process regression offers a nonparametric Bayesian view: the unknown function itself is a random process with smoothness encoded by a kernel, often used to interpolate detector response or emulate simulators.

$$f\sim\mathcal{GP}\bigl(m(x),k(x,x')\bigr),\qquad \bar f_*=k_*^{\mathsf T}(K+\sigma_n^2 I)^{-1}y$$

尖峰—平板（spike-and-slab）先驗把變量選擇寫成模型平均：每個係數以某概率恰為零（尖峰），或來自寬分佈（平板），後驗包含概率便量化每個變量被數據支持的程度。現代實務也常用正則化收縮先驗（如 horseshoe）達到類似稀疏效果且計算更穩。無論哪種，選擇結果都依賴先驗包含概率與平板寬度，報告時不可省略。

Spike-and-slab priors express variable selection as model averaging: each coefficient is exactly zero with some probability (the spike) or drawn from a broad distribution (the slab), and posterior inclusion probabilities quantify how strongly data support each variable. Modern practice also uses regularised shrinkage priors such as the horseshoe for similar sparsity with stabler computation. Either way, selection results depend on the prior inclusion probability and slab width, which must not be omitted when reporting.

```mermaid
flowchart LR
    A["後驗抽樣 theta(s)"] --> B["模擬複製數據 y-rep"]
    B --> C["計算 T(y-rep)"]
    D["觀測數據 y-obs"] --> E["計算 T(y-obs)"]
    C --> F{"觀測值在參考分佈何處"}
    E --> F
    F -->|"中央區域"| G["該面向未見失配"]
    F -->|"極端尾部"| H["修訂似然或加入系統誤差"]
    H --> A
```

## 十個編號詳解

### 詳解 1：Beta–二項後驗與先驗的等效樣本量

擲幣十次得八次正面，均勻先驗即 Beta$(1,1)$，後驗為 Beta$(1+8,1+2)=$ Beta$(9,3)$，均值 $9/12=0.75$，眾數 $(9-1)/(12-2)=0.80$，方差 $9\cdot3/(12^2\cdot13)\approx0.0144$，標準差約 $0.120$。注意均值公式是 $\alpha/(\alpha+\beta)$；把分母誤寫成 $\alpha+\beta-2$ 得到的是眾數而非均值，這是常見筆誤。

Tossing a coin ten times yields eight heads. A uniform prior is Beta$(1,1)$, so the posterior is Beta$(1+8,1+2)=$ Beta$(9,3)$, with mean $9/12=0.75$, mode $(9-1)/(12-2)=0.80$, variance $9\cdot3/(12^2\cdot13)\approx0.0144$, and standard deviation about $0.120$. Note that the mean formula is $\alpha/(\alpha+\beta)$; writing the denominator as $\alpha+\beta-2$ gives the mode, not the mean, a common slip.

改用 Jeffreys 先驗 Beta$(1/2,1/2)$，後驗為 Beta$(8.5,2.5)$，均值 $8.5/11\approx0.773$，眾數 $7.5/9\approx0.833$，標準差約 $0.121$。Jeffreys 先驗只相當於一次虛擬觀測（半正半反），比均勻先驗的兩次更弱，因此後驗更靠近樣本比例 $0.8$；說它「更強地向 $1/2$ 正則化」恰好說反了。兩種先驗下結論相近，正說明十次觀測已開始主導，但區間仍寬。

With the Jeffreys prior Beta$(1/2,1/2)$, the posterior is Beta$(8.5,2.5)$, with mean $8.5/11\approx0.773$, mode $7.5/9\approx0.833$, and standard deviation about $0.121$. The Jeffreys prior is worth only one pseudo-observation, half a head and half a tail, weaker than the uniform prior's two, so the posterior sits closer to the sample proportion $0.8$; claiming it regularises more strongly toward $1/2$ gets the direction exactly backwards. The two priors give similar conclusions, showing that ten observations are beginning to dominate, though the interval remains wide.

### 詳解 2：正態—正態更新與可信區間

設某物理量真值 $\mu$ 的先驗為 $\mathcal{N}(0,2^2)$，以已知測量標準差 $\sigma=5$ 重複測量 $n=25$ 次，均值 $\bar y=1.2$。先驗精度 $1/4=0.25$，數據精度 $n/\sigma^2=25/25=1$，後驗精度 $1.25$，後驗方差 $0.8$、標準差約 $0.894$；後驗均值 $(0.25\cdot0+1\cdot1.2)/1.25=0.96$。

Suppose the prior for a physical quantity $\mu$ is $\mathcal{N}(0,2^2)$, measured $n=25$ times with known measurement standard deviation $\sigma=5$, giving mean $\bar y=1.2$. Prior precision is $1/4=0.25$ and data precision is $n/\sigma^2=25/25=1$, so posterior precision is $1.25$, posterior variance $0.8$, and posterior standard deviation about $0.894$. The posterior mean is $(0.25\cdot0+1\cdot1.2)/1.25=0.96$.

95% 可信區間為 $0.96\pm1.96(0.894)\approx[-0.79,\,2.71]$，解讀是：在此模型與先驗下，$\mu$ 落在該區間的後驗概率為 95%。數據權重佔 $1/1.25=80\%$，所以後驗均值只被先驗從 $1.2$ 拉到 $0.96$；若先驗標準差改為 $0.5$（精度 $4$），後驗均值會變成 $1.2/5=0.24$，顯示強先驗在數據精度不足時如何主導結論，必須有物理理由支持。

The 95% credible interval is $0.96\pm1.96(0.894)\approx[-0.79,\,2.71]$, interpreted as: under this model and prior, the posterior probability that $\mu$ lies in this interval is 95%. Data carry weight $1/1.25=80\%$, so the prior pulls the mean only from $1.2$ to $0.96$. If the prior standard deviation were $0.5$ instead, with precision $4$, the posterior mean would become $1.2/5=0.24$, showing how a strong prior dominates when data precision is insufficient and therefore needs physical justification.

### 詳解 3：Poisson 計數率與 Gamma 後驗

某探測器在 $10$ 小時曝光中記錄 $37$ 個事件，先驗取 Gamma$(\alpha=2,\ \text{率 }\beta=1)$，即先驗均值每小時 $2$ 個、等效於 $2$ 個事件與 $1$ 小時曝光。後驗為 Gamma$(2+37,\ 1+10)=$ Gamma$(39,11)$，均值 $39/11\approx3.55$ 每小時，方差 $39/11^2\approx0.322$，標準差約 $0.57$。

A detector records $37$ events in $10$ hours of exposure, with prior Gamma$(\alpha=2,\ \text{rate }\beta=1)$, a prior mean of $2$ per hour equivalent to $2$ events in $1$ hour of exposure. The posterior is Gamma$(2+37,\ 1+10)=$ Gamma$(39,11)$, with mean $39/11\approx3.55$ per hour, variance $39/11^2\approx0.322$, and standard deviation about $0.57$.

若背景率已知為每小時 $1.0$，訊號率後驗便是上述分佈平移 $-1$ 並在零處截斷的版本，均值約 $2.55$；但背景通常也未知，應給背景自己的先驗並聯合推斷，兩者後驗會呈負相關。把背景當已知常數會低估訊號率不確定性，這在低計數搜尋中足以製造假發現。

If the background rate were known to be $1.0$ per hour, the signal-rate posterior would be the above distribution shifted by $-1$ and truncated at zero, with mean about $2.55$. But background is usually unknown too and should receive its own prior with joint inference, producing negatively correlated posteriors. Treating background as a known constant underestimates signal-rate uncertainty, which in low-count searches is enough to manufacture false discoveries.

### 詳解 4：貝葉斯因子與 Lindley 悖論的數值演示

比較 $M_0:\mu=0$ 與 $M_1:\mu\sim\mathcal{N}(0,\tau^2)$，觀測 $n=10$ 個已知 $\sigma=1$ 的正態數據，均值 $\bar y=0.8$。解析貝葉斯因子為 $B_{10}=\sqrt{\sigma^2/(\sigma^2+n\tau^2)}\exp\!\bigl[n^2\bar y^2\tau^2/(2\sigma^2(\sigma^2+n\tau^2))\bigr]$。取 $\tau=1$：根號項 $\sqrt{1/11}\approx0.302$，指數項 $\exp(100\cdot0.64/22)=\exp(2.909)\approx18.3$，故 $B_{10}\approx5.5$，屬中等證據支持 $M_1$。

Compare $M_0:\mu=0$ with $M_1:\mu\sim\mathcal{N}(0,\tau^2)$, observing $n=10$ normal data points with known $\sigma=1$ and mean $\bar y=0.8$. The analytic Bayes factor is $B_{10}=\sqrt{\sigma^2/(\sigma^2+n\tau^2)}\exp\!\bigl[n^2\bar y^2\tau^2/(2\sigma^2(\sigma^2+n\tau^2))\bigr]$. With $\tau=1$, the root term is $\sqrt{1/11}\approx0.302$ and the exponential term is $\exp(100\cdot0.64/22)=\exp(2.909)\approx18.3$, giving $B_{10}\approx5.5$, moderate evidence for $M_1$.

若把先驗放寬到 $\tau=10$，根號項變成 $\sqrt{1/1001}\approx0.0316$，指數項趨近 $\exp(3.2)\approx24.5$，$B_{10}\approx0.78$，反而輕微支持 $M_0$，儘管數據與點估計完全不變。這就是 Lindley 悖論的核心：過寬先驗把預測質量浪費在數據從未支持的巨大 $\mu$ 上。結論是先驗寬度必須由物理尺度決定並做敏感度分析，不能用「越寬越客觀」搪塞。

If the prior is widened to $\tau=10$, the root term becomes $\sqrt{1/1001}\approx0.0316$ and the exponential term approaches $\exp(3.2)\approx24.5$, so $B_{10}\approx0.78$, mildly favouring $M_0$ even though the data and point estimate are unchanged. This is the heart of Lindley's paradox: an overly wide prior wastes predictive mass on huge values of $\mu$ that the data never supported. Prior width must therefore be set by physical scale with sensitivity analysis, not excused by claiming wider is more objective.

### 詳解 5：層次收縮的數值計算

設群體均值 $\mu=8$、群組散布 $\tau=10$。學校 A 觀測效應 $28$、標準誤 $15$，收縮比例 $\eta_A=15^2/(15^2+10^2)=225/325\approx0.69$，後驗均值約 $(1-0.69)\cdot28+0.69\cdot8\approx14.2$。學校 B 效應 $8$、標準誤 $10$，收縮比例 $100/200=0.5$，後驗均值 $8$，因其觀測本就等於群體均值。

Suppose the population mean is $\mu=8$ and group spread is $\tau=10$. School A has observed effect $28$ with standard error $15$, giving shrinkage fraction $\eta_A=15^2/(15^2+10^2)=225/325\approx0.69$ and posterior mean about $(1-0.69)\cdot28+0.69\cdot8\approx14.2$. School B has effect $8$ with standard error $10$, shrinkage fraction $100/200=0.5$, and posterior mean $8$, since its observation already equals the population mean.

若誤把 $\tau$ 設為 $5$，A 的收縮比例升至 $225/250=0.90$，後驗均值被拉到約 $10$，過度抹平真實異質性；但在完整層次模型中 $\tau$ 由八校數據共同學習，其後驗不確定性會傳播到每個 $\theta_i$，這正是層次模型比固定收縮公式更誠實之處。群組數越少，$\tau$ 後驗越寬、越依賴超先驗，報告時應展示其後驗而非只給點估計。

If $\tau$ were mistakenly fixed at $5$, school A's shrinkage fraction would rise to $225/250=0.90$ and its posterior mean would be pulled to about $10$, over-smoothing genuine heterogeneity. In a full hierarchical model, however, $\tau$ is learned jointly from all eight schools and its posterior uncertainty propagates into every $\theta_i$, which is exactly where the hierarchical model is more honest than a fixed shrinkage formula. The fewer the groups, the wider the posterior for $\tau$ and the more it depends on the hyperprior, so its posterior should be shown rather than only a point estimate.

### 詳解 6：Metropolis 接受概率的手算

設一維後驗未歸一化密度在目前點 $\theta=1.0$ 為 $0.20$，提議對稱隨機漫步跳到 $\theta'=1.6$，該處密度為 $0.05$。接受概率 $\alpha=\min(1,0.05/0.20)=0.25$；抽均勻隨機數 $u=0.61>0.25$ 則拒絕，鏈停留在 $1.0$ 並把 $1.0$ 再記錄一次。重複記錄不是浪費，正是它讓樣本頻率正比於後驗密度。

Suppose the unnormalised one-dimensional posterior density at the current point $\theta=1.0$ is $0.20$, and a symmetric random-walk proposal jumps to $\theta'=1.6$, where the density is $0.05$. The acceptance probability is $\alpha=\min(1,0.05/0.20)=0.25$; drawing a uniform $u=0.61>0.25$ rejects the move, so the chain stays at $1.0$ and records $1.0$ again. Repeated recording is not waste; it is exactly what makes sample frequencies proportional to posterior density.

若提議不對稱，例如用對數正態提議更新正參數，接受概率必須乘上提議密度比 $q(\theta\mid\theta')/q(\theta'\mid\theta)$ 作修正，否則平穩分佈會被提議的偏向扭曲。實務上常改在 $\log\theta$ 空間採樣使提議對稱，但此時目標密度要加上 Jacobian 項 $\log\theta$，兩種做法等價，漏掉任何一處修正都會使後驗系統性偏移。

If the proposal is asymmetric, for example a lognormal proposal updating a positive parameter, the acceptance probability must include the proposal density ratio $q(\theta\mid\theta')/q(\theta'\mid\theta)$ as a correction, or the stationary distribution is distorted by the proposal's bias. In practice one often samples in $\log\theta$ space to make proposals symmetric, but then the target density needs the Jacobian term $\log\theta$ added. The two approaches are equivalent, and omitting either correction shifts the posterior systematically.

### 詳解 7：有效樣本量與 Monte Carlo 誤差

某參數後驗標準差為 $2.0$，跑出 $S=4000$ 個抽樣，自相關總和 $\sum_{t\ge1}\rho_t=4$，則有效樣本量 $\mathrm{ESS}=S/(1+2\sum\rho_t)=4000/9\approx444$。後驗均值的 Monte Carlo 標準誤約 $2.0/\sqrt{444}\approx0.095$；若報告均值到小數點後兩位，這個誤差已足以讓第二位小數不可靠，應加長鏈或改善參數化。

A parameter has posterior standard deviation $2.0$ with $S=4000$ draws and autocorrelation sum $\sum_{t\ge1}\rho_t=4$, giving effective sample size $\mathrm{ESS}=S/(1+2\sum\rho_t)=4000/9\approx444$. The Monte Carlo standard error of the posterior mean is about $2.0/\sqrt{444}\approx0.095$; if the mean is reported to two decimal places, this error already makes the second decimal unreliable, so the chain should be lengthened or the parameterisation improved.

尾部量如 95% 區間端點需要 tail-ESS 而非只看 bulk-ESS，因為端點由少數極端抽樣決定。四條鏈的秩歸一化分裂 $\hat R$ 若為 $1.003$ 且 ESS 充足，計算層面大致可信；若 $\hat R=1.08$，即使總抽樣數很大，也表示鏈間仍不一致，合併樣本的區間不可信。診斷數字要連同鏈數與每鏈長度一併報告。

Tail quantities such as 95% interval endpoints need tail-ESS rather than bulk-ESS alone, because endpoints are determined by a few extreme draws. If four chains give rank-normalised split-$\hat R$ of $1.003$ with adequate ESS, the computation is broadly trustworthy; if $\hat R=1.08$, the chains still disagree despite a large total draw count, and intervals from pooled samples are not credible. Diagnostic numbers should be reported together with the number of chains and draws per chain.

### 詳解 8：後驗預測檢查的設計與判讀

光譜擬合後，取檢查統計量為最大標準化殘差 $T=\max_i|y_i-\hat y_i|/\sigma_i$，觀測值 $T_{obs}=4.1$。從後驗抽 $1000$ 組參數各模擬一份複製光譜，其中 $37$ 份的 $T_{rep}\ge4.1$，故 $p_B=0.037$。這表示模型下如此大的最大殘差不常見，可能漏了窄發射線、尾部背景或個別通道的系統誤差，應查看殘差位置而非只盯著數字。

After fitting a spectrum, take the test statistic as the maximum standardised residual $T=\max_i|y_i-\hat y_i|/\sigma_i$, with observed value $T_{obs}=4.1$. Drawing $1000$ posterior parameter sets and simulating a replicated spectrum from each, $37$ replicates have $T_{rep}\ge4.1$, so $p_B=0.037$. Such a large maximum residual is uncommon under the model, suggesting a missing narrow emission line, tail background, or per-channel systematic error; the residual locations should be inspected rather than staring only at the number.

同一模型還應檢查總計數、零通道比例與殘差自相關，因為不同統計量瞄準不同失配模式；但檢查越多，偶然極端的機會越大，判讀應重圖形模式與物理可解釋性。若把缺失的窄線加入模型後 $p_B$ 回到 $0.45$ 且 LOO 亦改善，證據鏈便互相印證；若只有 $p_B$ 改善而預測變差，則可能是過度擬合該統計量。

The same model should also be checked on total counts, proportion of zero channels, and residual autocorrelation, because different statistics target different misspecification patterns. But the more checks performed, the greater the chance of an accidental extreme, so interpretation should emphasise graphical patterns and physical interpretability. If adding the missing narrow line returns $p_B$ to $0.45$ and also improves LOO, the evidence chain corroborates itself; if only $p_B$ improves while prediction worsens, the statistic itself may have been overfitted.

### 詳解 9：模型平均的權重與方差分解

沿用詳解 4，$B_{10}\approx5.5$，若兩模型先驗概率相等，後驗權重 $w_1=5.5/6.5\approx0.846$、$w_0\approx0.154$。設 $M_0$ 預測新觀測均值 $0$、方差 $1$，$M_1$ 預測均值 $0.72$、方差 $1.09$（含參數不確定性），模型平均預測均值 $0.846\cdot0.72\approx0.61$。

Continuing from Solution 4, $B_{10}\approx5.5$, and with equal prior model probabilities the posterior weights are $w_1=5.5/6.5\approx0.846$ and $w_0\approx0.154$. Suppose $M_0$ predicts a new observation with mean $0$ and variance $1$, while $M_1$ predicts mean $0.72$ and variance $1.09$ including parameter uncertainty; the model-averaged predictive mean is $0.846\cdot0.72\approx0.61$.

平均預測方差由全方差公式給出：組內項 $0.154\cdot1+0.846\cdot1.09\approx1.076$，組間項 $0.154(0-0.61)^2+0.846(0.72-0.61)^2\approx0.068$，合計約 $1.144$，大於任一單一模型的方差。這多出的部分正是模型分歧的價格；宣稱模型平均「降低方差」是錯誤的，它降低的是在模型不確定下作點預測的期望損失，同時誠實地擴大不確定性。

The averaged predictive variance follows from the law of total variance: the within-model term is $0.154\cdot1+0.846\cdot1.09\approx1.076$ and the between-model term is $0.154(0-0.61)^2+0.846(0.72-0.61)^2\approx0.068$, totalling about $1.144$, larger than either single model's variance. The excess is exactly the price of model disagreement. Claiming model averaging reduces variance is wrong; it reduces expected point-prediction loss under model uncertainty while honestly widening the uncertainty.

### 詳解 10：Stan 層次回歸與工作流程

以下 Stan 程式把群組截距寫成非中心參數化，斜率用弱資訊先驗，殘差尺度用半正態先驗；生成量區塊輸出複製數據供後驗預測檢查。先驗尺度假設 $y$ 已標準化到單位量級，套用到真實物理量前必須按量綱重新設定，不能原封不動複製數字。

The Stan program below writes group intercepts in non-centred parameterisation, uses weakly informative priors for slopes, and a half-normal prior for the residual scale; the generated quantities block outputs replicated data for posterior predictive checking. Prior scales assume $y$ has been standardised to unit magnitude and must be reset according to physical dimensions before use on real quantities, rather than copying the numbers unchanged.

```stan
data {
  int<lower=1> N;
  int<lower=1> J;
  array[N] int<lower=1, upper=J> group;
  vector[N] x;
  vector[N] y;
}
parameters {
  real alpha;
  real beta;
  real<lower=0> tau;
  real<lower=0> sigma;
  vector[J] z;
}
transformed parameters {
  vector[J] alpha_j = alpha + tau * z;
}
model {
  alpha ~ normal(0, 2);
  beta ~ normal(0, 1);
  tau ~ normal(0, 1);
  sigma ~ normal(0, 1);
  z ~ std_normal();
  y ~ normal(alpha_j[group] + beta * x, sigma);
}
generated quantities {
  vector[N] y_rep;
  for (n in 1:N)
    y_rep[n] = normal_rng(alpha_j[group[n]] + beta * x[n], sigma);
}
```

完整工作流程是：先驗預測檢查確認模擬量級合理；四鏈採樣後檢查 $\hat R$、ESS、發散轉移；用 $y^{rep}$ 做圖形後驗預測檢查；以 LOO 與替代模型比較並報告標準誤；最後做先驗敏感度分析。任何一步失敗都應回到模型修訂，而不是調整診斷門檻遷就結果；這條紀律比選用哪個軟件更能決定分析質素。

The complete workflow is: confirm simulated magnitudes are sensible with prior predictive checks; after sampling with four chains, inspect $\hat R$, ESS, and divergent transitions; perform graphical posterior predictive checks with $y^{rep}$; compare against alternative models using LOO with standard errors reported; and finally run prior sensitivity analysis. Failure at any step should send the analysis back to model revision rather than adjusting diagnostic thresholds to accommodate the result; this discipline determines analysis quality more than the choice of software.

```mermaid
flowchart TD
    A["寫生成模型與先驗"] --> B["先驗預測檢查"]
    B --> C["MCMC 採樣四鏈"]
    C --> D{"R-hat、ESS、發散合格"}
    D -->|"否"| E["重參數化或修訂模型"]
    E --> A
    D -->|"是"| F["後驗預測檢查"]
    F --> G{"發現系統性失配"}
    G -->|"是"| E
    G -->|"否"| H["LOO 比較與敏感度分析"]
    H --> I["報告後驗、區間與限制"]
```

## 總結與自學建議

貝葉斯分析的統一視角是把一切未知量放進同一個概率模型，再用條件化回答問題：參數後驗回答「值在哪裡」，證據回答「哪個模型事前預測得好」，後驗預測回答「模型能否重現數據的面貌」，LOO 回答「模型對新數據表現如何」。四個問題不可混淆；許多爭論其實源於拿一個工具的答案去回應另一個問題。

The unifying Bayesian viewpoint places every unknown quantity in one probability model and answers questions by conditioning: the parameter posterior answers where values lie, the evidence answers which model predicted well in advance, posterior prediction answers whether a model can reproduce the appearance of the data, and LOO answers how a model performs on new data. These four questions must not be confused; many disputes arise from using one tool's answer to address another question.

自學時應親手完成三件事：用共軛模型手算後驗並核對軟件輸出；為一個層次模型比較中心與非中心參數化的診斷；對同一數據同時計算貝葉斯因子與 LOO 並解釋兩者為何可能給出不同排序。能把這三件事講清楚，代表已掌握本課骨架；其餘進階主題如高斯過程、變分推斷與 ABC，都是在似然或計算受限時的延伸。

For self-study, complete three things by hand: compute a conjugate posterior analytically and verify it against software output; compare centred and non-centred parameterisations of a hierarchical model through their diagnostics; and compute both a Bayes factor and LOO for the same data, explaining why they may rank models differently. Being able to explain these three clearly means the course skeleton is mastered; advanced topics such as Gaussian processes, variational inference, and ABC are extensions for when likelihoods or computation are constrained.

延伸閱讀可按問題選取：整體工作流程與層次模型以 Gelman et al. (2013) 為主軸，貝葉斯因子的解讀與陷阱見 Kass & Raftery (1995)，HMC 的原理與實作見 Neal (2011) 與 Hoffman & Gelman (2014)，LOO 與 WAIC 的實務見 Vehtari et al. (2017)，收斂診斷的現代標準見 Vehtari et al. (2021)。閱讀時應對照本課的數值例子，檢查每個結論依賴哪些先驗與模型假設。

Further reading can be chosen by question: Gelman et al. (2013) anchors the overall workflow and hierarchical models, Kass & Raftery (1995) covers interpretation and pitfalls of Bayes factors, Neal (2011) and Hoffman & Gelman (2014) treat HMC theory and practice, Vehtari et al. (2017) covers LOO and WAIC in practice, and Vehtari et al. (2021) sets the modern standard for convergence diagnostics. While reading, compare against this course's numerical examples and check which prior and modelling assumptions each conclusion depends on.

## References

- Bayes, T. (1763). An essay towards solving a problem in the doctrine of chances. *Philosophical Transactions of the Royal Society of London*, 53, 370–418.
- Jeffreys, H. (1961). *Theory of Probability* (3rd ed.). Oxford University Press.
- Metropolis, N., Rosenbluth, A. W., Rosenbluth, M. N., Teller, A. H., & Teller, E. (1953). Equation of state calculations by fast computing machines. *Journal of Chemical Physics*, 21(6), 1087–1092.
- Hastings, W. K. (1970). Monte Carlo sampling methods using Markov chains and their applications. *Biometrika*, 57(1), 97–109.
- Geman, S., & Geman, D. (1984). Stochastic relaxation, Gibbs distributions, and the Bayesian restoration of images. *IEEE Transactions on Pattern Analysis and Machine Intelligence*, 6(6), 721–741.
- Duane, S., Kennedy, A. D., Pendleton, B. J., & Roweth, D. (1987). Hybrid Monte Carlo. *Physics Letters B*, 195(2), 216–222.
- Bernardo, J. M., & Smith, A. F. M. (1994). *Bayesian Theory*. Wiley.
- Kass, R. E., & Raftery, A. E. (1995). Bayes factors. *Journal of the American Statistical Association*, 90(430), 773–795.
- Jaynes, E. T. (2003). *Probability Theory: The Logic of Science*. Cambridge University Press.
- Robert, C. P., & Casella, G. (2004). *Monte Carlo Statistical Methods* (2nd ed.). Springer.
- Neal, R. M. (2011). MCMC using Hamiltonian dynamics. In S. Brooks et al. (Eds.), *Handbook of Markov Chain Monte Carlo*. Chapman and Hall/CRC.
- Gelman, A., Carlin, J. B., Stern, H. S., Dunson, D. B., Vehtari, A., & Rubin, D. B. (2013). *Bayesian Data Analysis* (3rd ed.). Chapman and Hall/CRC.
- Hoffman, M. D., & Gelman, A. (2014). The No-U-Turn Sampler: Adaptively setting path lengths in Hamiltonian Monte Carlo. *Journal of Machine Learning Research*, 15, 1593–1623.
- Kruschke, J. K. (2015). *Doing Bayesian Data Analysis* (2nd ed.). Academic Press.
- Vehtari, A., Gelman, A., & Gabry, J. (2017). Practical Bayesian model evaluation using leave-one-out cross-validation and WAIC. *Statistics and Computing*, 27, 1413–1432.
- McElreath, R. (2020). *Statistical Rethinking* (2nd ed.). Chapman and Hall/CRC.
- Vehtari, A., Gelman, A., Simpson, D., Carpenter, B., & Bürkner, P.-C. (2021). Rank-normalization, folding, and localization: An improved R-hat for assessing convergence of MCMC. *Bayesian Analysis*, 16(2), 667–718.
