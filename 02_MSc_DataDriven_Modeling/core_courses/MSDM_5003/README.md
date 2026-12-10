# MSDM 5003 — Stochastic Modeling

> MSc Data-Driven Modeling core | HKUST catalog title: **Stochastic Processes and Applications** | 3 credits [1]
>
> 中英雙語自學：概率推斷、隨機過程、資料分布、Monte Carlo 與應用模型。

## 課程範圍與學習成果

HKUST lists programming, calculus and linear algebra as background. Its course description covers probability theory, maximum likelihood, Bayesian methods, PCA, data transformation and filtering, Brownian motion, stochastic processes, cross-correlations, power laws, log-normal and extreme-value distributions, Maxwell–Boltzmann statistics, Monte Carlo, agent-based models, evolutionary games and Black–Scholes. The stated outcomes include estimating statistical parameters, extracting salient data features, formulating stochastic equations, selecting statistical laws, relating microscopic behavior to macroscopic properties, and making predictions. [1]

香港科技大學的課程資料界定本筆記的範圍。以下不推測特定學期教師或未公開的週次安排。學完後，讀者應能從資料建立概率模型、估計其參數、檢查模型假設，並以計算或模擬量化預測的不確定性。

## 五個核心心智模型

1. **Probability describes uncertainty conditional on a model.** For independent Bernoulli observations, the sample proportion $\hat p$ has standard error $\sqrt{p(1-p)/n}$. At $p=0.5$ and $n=100$, this is $0.05$. The law of large numbers formalized convergence of sample averages; Jacob Bernoulli published *Ars Conjectandi* in 1713. [2]

   **概率依賴模型與抽樣條件。** 100 次獨立、成功率為 0.5 的 Bernoulli 試驗，樣本比例標準誤為 0.05。標準誤不是單一樣本的誤差，而是重複抽樣的波動尺度。

2. **A Markov state is a sufficient summary of the modeled past.** A transition matrix $P$ satisfies $P_{ij}=\Pr(X_{t+1}=j\mid X_t=i)$ and each row sums to 1. A stationary distribution solves $\pi P=\pi$. Markov studied dependent sequences in 1906. [3]

   **Markov 狀態代表模型認為足夠的歷史摘要。** 若遺漏的持續時間、個體年齡仍影響下一步，就須擴充狀態。有限鏈的穩態結論還要求不可約與非週期等條件。

3. **Diffusion separates drift from spreading.** In $dX=a\,dt+b\,dW$, short-time conditional mean increment is $a\,dt$ and variance is $b^2dt$. Constant coefficients give $E[X_t]=X_0+at$ and $\operatorname{Var}(X_t)=b^2t$. Einstein's 1905 Brownian-motion paper connected molecular motion to measurable diffusion. [4]

   **擴散模型把平均移動與隨機展寬分開。** Brownian 位移標準差按 $\sqrt t$ 增長，均方位移則按 $t$ 增長。此差別是檢查單位和長時間趨勢的基本工具。

4. **Distribution choice follows the data-generating mechanism.** If $Y=\log X\sim N(\mu,\sigma^2)$, then $X$ is log-normal; its median is $e^\mu$ and its mean is $e^{\mu+\sigma^2/2}$. Mean and median differ when $\sigma>0$. Pearson's 1895 work systematized distribution shape measures. [5]

   **分布選擇要連結資料生成機制。** 乘法增長可能令對數值近似常態；右偏資料的均值不能自動代表典型值。看見 log-log 直線也不足以證明冪律。

5. **Monte Carlo precision is not model accuracy.** For independent draws, $\hat\theta=M^{-1}\sum_i g(X_i)$ has standard error approximately $s_g/\sqrt M$. Quadrupling $M$ halves that error. Gillespie's 1977 stochastic simulation algorithm samples exact events for a well-mixed continuous-time chemical jump model. [6]

   **模擬精度和模型準確度是兩回事。** 增加重複次數可縮小抽樣誤差，卻不能修復錯誤的分布、參數或因果假設。Gillespie 算法的「精確」只適用其設定的跳躍過程。[6]

## 三個根本分歧

1. **Frequentist and Bayesian inference answer different questions.** Fisher's likelihood framework (1922) evaluates estimators through repeated sampling. Bayes' theorem updates prior beliefs using a likelihood. With a Beta(1,1) prior and 7 successes in 10 trials, the posterior is Beta(8,4) with mean $2/3$. Frequentist confidence coverage and Bayesian posterior probability are not interchangeable. [7]

   頻率學派看重重複抽樣下的程序性質；Bayes 方法則明確條件於先驗與資料。兩者可給出相近或不同區間，但其概率陳述含義不同。

2. **Master equations versus diffusion equations trade state-space fidelity for tractability.** A master equation retains discrete jumps and transition rates. A Fokker–Planck equation retains leading drift and diffusion terms in a continuous approximation. Small jumps and many events support that approximation; low counts, absorbing boundaries and rare large jumps can invalidate it. [6] [8]

   主方程保留離散狀態；Fokker–Planck 方程把局部變化近似為漂移和擴散。選擇取決於粒子數、跳躍大小和邊界，而不是哪個方程比較熟悉。

3. **Itô and Stratonovich encode different limiting conventions.** Itô sums use left endpoints and yield Itô's second-order chain rule. Stratonovich often represents a limit of smooth, short-correlated noise and obeys the ordinary chain rule. For $dX=a(X)dt+b(X)\circ dW$, the equivalent Itô drift is $a+\tfrac12bb'$. Itô introduced his stochastic integral in 1944. [9]

   Itô 與 Stratonovich 不是可隨意互換的符號。選擇須對應噪聲的物理生成方式，並在轉換時同步修正漂移項。

## 十個深度問題與解答

### 1. 相同均值是否代表相同波動？

不代表。變數取 $-1$ 或 $1$，各以概率 $1/2$ 出現，均值為 0、變異數為 1。恆等於 0 的變數均值亦為 0，但變異數為 0。平均數只描述一階矩，不能單獨說明分散度或尾部風險。估計平均值的不確定性亦受樣本依賴影響；相關觀測的有效樣本數小於資料列數。Equal means therefore do not imply equal predictive distributions.

### 2. 如何求有限 Markov 鏈的穩態？

令 $P=[[0.9,0.1],[0.2,0.8]]$，設 $\pi=(q,1-q)$。方程 $\pi P=\pi$ 的第一分量為 $q=0.9q+0.2(1-q)$，故 $q=2/3$。因此 $\pi=(2/3,1/3)$，且分量總和為 1。矩陣元素均為正，鏈不可約並非週期，故此穩態唯一且分布收斂至它。Markov 性質本身是條件獨立假設，需由科學問題和資料診斷支持。

### 3. Brownian 位移的平方根時間尺度從何而來？

將時間分成 $n$ 個獨立增量，每段變異數為 $\Delta t$。總變異數是 $n\Delta t=t$，所以標準差是 $\sqrt t$。若擴散係數為 $D$，一維均方位移為 $2Dt$。這裡均方位移線性增加，位移的典型尺度按平方根增加。Einstein 1905 年將微觀熱運動與此宏觀擴散關係連接。[4]

### 4. Bernoulli 成功率的最大似然估計如何導出？

觀察 $x$ 次成功、$n-x$ 次失敗的 likelihood 與 $p^x(1-p)^{n-x}$ 成比例。對數後微分並令導數為零，得到 $\hat p=x/n$。若 $x=7,n=10$，則 $\hat p=0.7$。近似標準誤為 $\sqrt{0.7(0.3)/10}=0.145$。樣本小時常態近似區間不穩，Wilson 區間或精確二項方法較合宜。估計值需要配合不確定性報告。

### 5. 何時選 log-normal，何時檢驗 power law？

Log-normal 可由正值變數的乘法效應形成；若 $\log X$ 近似高斯，$X$ 便近似 log-normal。Power law 尾部則滿足 $p(x)\propto x^{-\alpha}$，大值概率衰減較慢。有限範圍的 log-log 圖看似直線不足以區分兩者。應指定尾部起點，使用似然估計，並檢驗適配度或樣本外預測。Clauset、Shalizi 與 Newman (2009) 討論冪律估計與檢定方法。[10]

### 6. Monte Carlo 標準誤如何隨模擬量改變？

若 $g(X)$ 變異數為 $\sigma_g^2$ 且樣本獨立，樣本均值變異數為 $\sigma_g^2/M$，標準誤按 $M^{-1/2}$ 下降。樣本數增加四倍只令標準誤減半。Markov chain 樣本具有自相關時，鏈長不能直接當作獨立樣本數。需估有效樣本數或自相關時間。模擬誤差條不涵蓋模型錯置或參數估計不確定性。

### 7. 主方程如何守恆總概率？

每個轉移 $j\to i$ 以相同率增加 $P_i$、減少 $P_j$。對所有狀態的方程加總後，所有流入和流出逐項抵消，所以 $d\sum_iP_i/dt=0$。若數值解的總概率漂移，應檢查截斷、邊界和積分器。吸收狀態不會消滅概率；概率質量留在吸收狀態。這個守恆檢查可直接用於程式測試。

### 8. Itô 引理為何含二階導數？

Brownian 增量大小為 $O(\sqrt{dt})$，其平方為 $O(dt)$，在極限求和後仍有貢獻。對 $dX=\mu dt+\sigma dW$ 和 $f(X)=X^2$，得 $d(X^2)=(2\mu X+\sigma^2)dt+2\sigma XdW$。額外的 $\sigma^2dt$ 來自二次變差。若套用普通鏈式法則便會漏項，錯估平方過程的期望。Itô 的 1944 年工作建立了這套積分工具。[9]

### 9. Black–Scholes 是否預測真實股票平均報酬？

不是。標準模型假設幾何 Brownian 股票、連續交易、無套利和常波動率。避險組合消去隨機項後得到定價 PDE：$V_t+\tfrac12\sigma^2S^2V_{SS}+rSV_S-rV=0$。它採風險中性定價漂移 $r$，並非聲稱真實世界預期報酬等於 $r$。Black 與 Scholes (1973) 提出的框架連結隨機過程與無套利估值。[11]

### 10. 交叉相關能否證明因果？

不能。共同趨勢、季節性或共同原因可造成延遲相關。先檢查平穩性、去趨勢，再估計延遲相關及不確定範圍。時間先後有助排除部分方向，卻不等於因果識別。因果結論需要介入、自然實驗或明確的結構假設。某變數可改善預測，但不一定是可干預的因果因素。

## 深入一：抽樣分布與參數估計

**English.** A model specifies a sample space and a probability measure. For a discrete random variable, its mass function sums to one; for a continuous variable, its density integrates to one. The cumulative distribution $F(x)=\Pr(X\le x)$ applies to both. A statistic such as $\bar X$ is random before sampling, so the sampling distribution governs standard errors and interval procedures.

**中文。** 機率模型指定樣本空間與概率測度。離散變數的質量函數總和為一，連續變數的密度積分為一。累積分布 $F(x)=\Pr(X\le x)$ 適用兩者。樣本均值在抽樣前亦是隨機量，因此抽樣分布決定標準誤與區間程序。

For independent observations with finite variance, $\operatorname{Var}(\bar X)=\sigma^2/n$. For dependent data, covariance terms change that formula. One thousand time-series rows are not necessarily one thousand independent observations. Inspect design, missingness and serial correlation before selecting an uncertainty estimate.

獨立觀測的均值變異數為 $\sigma^2/n$；依賴資料還要計入不同時間點的共變異數。千筆時間記錄不等於千個獨立樣本。選擇標準誤前，先檢查抽樣設計、缺失資料和序列相關。

## 深入二：Markov 鏈與平穩分布

**English.** A Markov chain compresses history into a state that predicts the next step. It is an assumption, not a universal property. If duration or hidden age affects transitions, expand the state or use a semi-Markov model. For a finite chain, irreducibility and aperiodicity ensure a unique stationary distribution and convergence.

**中文。** Markov 鏈把歷史壓縮為預測下一步的狀態。它是建模假設而非普遍定律。若持續時間或未觀測年齡影響轉移，便要擴充狀態或使用 semi-Markov 模型。有限鏈需不可約及非週期，才有唯一穩態與收斂保證。

The stationary vector solves $\pi P=\pi$ and $\sum_i\pi_i=1$. It describes long-run occupancy under the model, not a constant trajectory. Compare simulated frequencies from independent runs to the solution. Disagreement may indicate insufficient burn-in, poor mixing, nonstationarity or a misspecified transition matrix.

穩態向量滿足上述方程，描述模型下的長期佔據比例，不表示單條軌跡固定不變。把獨立模擬頻率與解析解比較；差異可能源自暖機期不足、混合緩慢、非平穩或轉移矩陣錯置。

## 深入三：Brownian motion 與 Fokker–Planck 方程

**English.** The Itô diffusion $dX_t=a(X_t,t)dt+b(X_t,t)dW_t$ has local drift $a$ and variance rate $b^2$. For constant coefficients, the density obeys $\partial_t p=-a\partial_xp+\frac12b^2\partial_x^2p$. This forward equation requires boundary conditions. Reflecting boundaries retain probability; absorbing boundaries record exit events.

**中文。** Itô 擴散的局部漂移為 $a$，變異速率為 $b^2$。常係數時，概率密度滿足 Fokker–Planck 方程。方程亦須指定邊界條件：反射邊界保留概率，吸收邊界則記錄離開事件。

Brownian paths are continuous but almost surely nowhere differentiable. Their increments over nonoverlapping intervals are independent and Gaussian. For standard motion, variance after $t$ seconds is $t$ in time-scaled units; for physical diffusion in one dimension it is $2Dt$. Dimensional analysis confirms that $D$ has units of length squared per time.

Brownian 軌跡連續但幾乎處處不可微。不重疊時間區間的增量獨立且高斯。標準過程的變異數按時間增加；物理一維擴散使用 $2Dt$。量綱分析亦要求 $D$ 的單位為長度平方除以時間。

## 深入四：Monte Carlo 與 Gillespie 模擬

**English.** Independent Monte Carlo draws estimate expectations. The central limit theorem motivates standard errors when the sample size is adequate and the variance is finite. A fixed random seed gives reproducibility, not correctness. Test against a known expectation, repeat with several seeds, and inspect convergence as $M$ increases.

**中文。** 獨立 Monte Carlo 抽樣可估計期望。樣本夠大且變異數有限時，可用中央極限定理估計標準誤。固定種子只提供可重現性，不代表程式正確。應與已知期望比較、多個種子重跑，並檢查樣本數增加時的收斂。

For a well-mixed reaction network, Gillespie's direct method computes propensities $a_j(x)$ and their sum $a_0$. It draws $\tau\sim\operatorname{Exp}(a_0)$ and selects reaction $j$ with probability $a_j/a_0$. It is exact for the specified continuous-time Markov jump process, not automatically for spatial diffusion or delayed reactions. [6]

充分混合反應網絡中，Gillespie 直接法依 propensity 總和抽等待時間，再按各 propensity 比例選反應。此法對指定的連續時間 Markov 跳躍模型精確；空間擴散或延遲反應需另作擴充。[6]

## 深入五：分布尾部、極值與金融

**English.** A distribution expresses plausible values and tail behavior, rather than merely tracing a histogram. Maxwell–Boltzmann speeds arise from Gaussian velocity components at thermal equilibrium. Extreme-value theory studies normalized maxima as sample size grows; its tail predictions depend on assumptions about dependence and sampling. [12]

**中文。** 分布描述可能觀測值和尾部行為，不只是直方圖曲線。熱平衡下 Maxwell–Boltzmann 速率來自高斯速度分量。極值理論研究樣本數增加時標準化最大值的極限；尾部預測依賴抽樣和依賴性假設。[12]

Black–Scholes combines geometric Brownian dynamics with a no-arbitrage replication argument. It prices derivatives under assumptions; it is not a universal empirical law for assets. Before fitting a tail model, define the observational unit, truncation rule and time window. Compare likelihood and held-out tail predictions instead of relying on a log-log plot. Black and Scholes published their pricing paper in 1973. [11]

Black–Scholes 把幾何 Brownian 動態與無套利複製結合，用於衍生品定價，不是資產的普遍經驗定律。擬合尾部分布前要界定觀測單位、截尾規則和時間範圍，再比較似然與樣本外尾部預測。Black 與 Scholes 的定價論文發表於 1973 年。[11]

## 十個完整解題示範

### 解題 1：Bernoulli 比例與標準誤

**題目。** 100 次獨立測量有 56 次事件。求比例、標準誤和近似 95% 區間。

估計值為 $\hat p=56/100=0.56$。標準誤 $\sqrt{0.56(0.44)/100}=0.0496$。常態近似區間為 $0.56\pm1.96(0.0496)$，即 $[0.463,0.657]$。此近似適用於比例不太接近邊界且樣本量足夠的情況。小樣本可採 Wilson 區間。標準誤描述重複抽樣波動，不是實現值的物理誤差。

**Runnable Python / 可執行程式：**
```python
import math
x, n = 56, 100
p = x / n
se = math.sqrt(p * (1 - p) / n)
print(p, se, (p - 1.96 * se, p + 1.96 * se))
```

### 解題 2：Beta-Binomial Bayes 更新

均勻先驗為 Beta(1,1)。7/10 成功後，後驗是 Beta(8,4)，因為成功和失敗數分別加到兩個形狀參數。後驗均值為 $8/12=0.667$。它與 MLE 0.7 不同，反映先驗在小樣本中的影響。Beta 後驗的 95% 等尾可信區間可由分位數計算。此區間是模型條件下參數的後驗概率區間。

```python
from scipy.stats import beta
post = beta(8, 4)
print(post.mean(), post.ppf([0.025, 0.975]))
```

### 解題 3：二狀態 Markov 穩態

矩陣 $P=[[0.9,0.1],[0.2,0.8]]$。設穩態第一分量為 $q$，則 $q=0.9q+0.2(1-q)$。解得 $q=2/3$，第二分量為 $1/3$。代入驗證 $\pi P=\pi$。因所有轉移概率為正，鏈不可約且非週期，穩態唯一。長期佔據比例不表示每個時間點都會按此比例交替。

```python
import numpy as np
P = np.array([[.9, .1], [.2, .8]])
pi = np.array([2/3, 1/3])
print(pi @ P)
```

### 解題 4：Brownian 均方位移

令 $D=0.20\,\mathrm{m^2/s}$，$t=3\,s$。一維均方位移為 $2Dt=1.20\,\mathrm{m^2}$，均方根位移為 $\sqrt{1.20}=1.095\,\mathrm m$。單位相符，因為擴散係數乘時間形成平方長度。均方根位移隨 $\sqrt t$ 增長，均方位移則正比 $t$。這兩個量不可混淆。

```python
import math
D, t = .20, 3.0
print(2*D*t, math.sqrt(2*D*t))
```

### 解題 5：Ornstein–Uhlenbeck 矩

方程 $dX=-\theta Xdt+\sigma dW$ 的均值為 $X_0e^{-\theta t}$，變異數為 $\sigma^2(1-e^{-2\theta t})/(2\theta)$。取 $X_0=1,\theta=2\,s^{-1},\sigma=0.6,t=1s$，均值約 0.1353，變異數約 0.0884。穩態變異數為 $0.09$。均值回復令初值影響衰減，噪聲使分散度保留。

```python
import math
theta, sigma, x0, t = 2., .6, 1., 1.
print(x0*math.exp(-theta*t), sigma**2*(1-math.exp(-2*theta*t))/(2*theta))
```

### 解題 6：Monte Carlo 平方期望

對 $X\sim U(0,1)$，$E[X^2]=1/3$，且 $E[X^4]=1/5$，所以 $\operatorname{Var}(X^2)=1/5-1/9=4/45$。$M=10{,}000$ 時，估計標準誤為 $\sqrt{4/(45M)}\approx0.00298$。模擬值應在數個標準誤內接近理論值。不同亂數種子產生不同估計，這是抽樣變動而非錯誤。

```python
import numpy as np
rng = np.random.default_rng(2026)
y = rng.random(10_000)**2
print(y.mean(), y.std(ddof=1)/np.sqrt(len(y)), 1/3)
```

### 解題 7：單分子降解等待時間

5 個分子各以 $k=0.4\,s^{-1}$ 降解，總 propensity $a=kn=2\,s^{-1}$。下一事件等待時間服從均值 $1/a=0.5s$ 的指數分布。若降解發生，狀態變為 4，下一 propensity 是 $1.6\,s^{-1}$。事件率會隨狀態改變，所以固定步長並非 Gillespie 的直接法。算法精確描述該跳躍模型。[6]

```python
import numpy as np
rng = np.random.default_rng(12)
n, k = 5, .4
print(k*n, rng.exponential(1/(k*n)))
```

### 解題 8：平方函數的 Itô 引理

對 $f(X)=X^2$，$f'=2X$、$f''=2$。利用 $(dW)^2=dt$，有 $d(X^2)=2X(\mu dt+\sigma dW)+\sigma^2dt$。整理為 $(2\mu X+\sigma^2)dt+2\sigma XdW$。額外項由二次變差而來。漏掉它會錯算平方過程的漂移，並影響期望值。

```python
mu, sigma, x = .3, .5, 2.
print("drift:", 2*mu*x+sigma**2, "diffusion:", 2*sigma*x)
```

### 解題 9：幾何 Brownian 的對數變換

若 $dS=\mu Sdt+\sigma SdW$，對 $f(S)=\log S$ 用 Itô 引理，得到 $d\log S=(\mu-\sigma^2/2)dt+\sigma dW$。負的半方差修正來自 $f''=-1/S^2$。因此 $S_t$ 為 log-normal。Black–Scholes 風險中性估價使用漂移 $r$，而不是直接使用真實世界的 $\mu$。[11]

```python
mu, sigma = .08, .25
print("log-price drift:", mu - sigma**2/2)
```

### 解題 10：二維 PCA

協方差矩陣 $\Sigma=[[4,2],[2,3]]$ 的特徵值為 $(7\pm\sqrt{17})/2$，約為 5.562 和 1.438。第一主成分是最大特徵值對應單位特徵向量。解釋變異比例為 $5.562/7=79.5\%$。PCA 依投影變異排序，不識別因果方向；變量單位差異大時可先標準化再分析。

```python
import numpy as np
cov = np.array([[4., 2.], [2., 3.]])
values, vectors = np.linalg.eigh(cov)
i = np.argmax(values)
print(values[i], vectors[:, i], values[i]/values.sum())
```

## 五幅課程專屬 Mermaid 圖

### 圖一：隨機資料建模閉環

```mermaid
graph TD
    A[資料與抽樣設計] --> B[探索分布 缺失與依賴]
    B --> C[指定概率模型]
    C --> D[估計參數]
    D --> E[診斷與校準]
    E -->|失配| C
    E -->|通過| F[預測與決策]
    F --> G[新觀測]
    G --> A
```

### 圖二：兩狀態鏈及轉移率

```mermaid
stateDiagram-v2
    [*] --> Calm
    Calm --> Calm: 0.90
    Calm --> Active: 0.10
    Active --> Calm: 0.20
    Active --> Active: 0.80
    note right of Calm: 穩態概率 2/3
    note right of Active: 穩態概率 1/3
```

### 圖三：Gillespie 事件演算法

```mermaid
flowchart TD
    A[目前狀態 x] --> B[計算 propensity a_j x]
    B --> C[總率 a0 等於 sum a_j]
    C --> D{a0 是否大於零}
    D -->|否| E[吸收狀態 停止]
    D -->|是| F[抽 tau ~ Exp a0]
    F --> G[按 a_j/a0 選反應 j]
    G --> H[更新 x 為 x 加 nu_j]
    H --> A
```

### 圖四：隨機模型類型

```mermaid
classDiagram
    class ProbabilityModel {
      +sample()
      +log_likelihood(data)
      +predict()
    }
    class IIDDistribution {
      +mean
      +variance
    }
    class MarkovChain {
      +transition_matrix
      +stationary_distribution()
    }
    class ItoDiffusion {
      +drift a(x,t)
      +diffusion b(x,t)
      +simulate_path()
    }
    class JumpProcess {
      +propensities a_j(x)
      +stoichiometry nu_j
    }
    ProbabilityModel <|-- IIDDistribution
    ProbabilityModel <|-- MarkovChain
    ProbabilityModel <|-- ItoDiffusion
    ProbabilityModel <|-- JumpProcess
```

### 圖五：Beta-Binomial 後驗更新

```mermaid
sequenceDiagram
    participant Prior as 先驗 Beta(1,1)
    participant Data as 觀測 x 成功 n 次
    participant Like as Likelihood p^x(1-p)^(n-x)
    participant Post as 後驗 Beta(1+x,1+n-x)
    Prior->>Data: 設定觀測前分布
    Data->>Like: 提供成功與失敗數
    Prior->>Post: 與 likelihood 相乘
    Like->>Post: 正規化成後驗
    Post-->>Prior: 下輪分析可作更新先驗
```

## References

[1]: https://prog-crs.hkust.edu.hk/pgcourse/2026-27/MSDM "HKUST Postgraduate Course Catalog 2026-27: MSDM"
[2]: https://www.e-rara.ch/zut/content/titleinfo/371417 "Jacob Bernoulli, Ars Conjectandi, 1713"
[3]: https://doi.org/10.1137/1118101 "A. A. Markov, Extension of the Law of Large Numbers to Dependent Quantities, 1906"
[4]: https://www.damtp.cam.ac.uk/user/gold/pdfs/teaching/old_literature/Einstein1905.pdf "A. Einstein, On the Movement of Small Particles Suspended in Stationary Liquids, 1905"
[5]: https://doi.org/10.1098/rspl.1894.0079 "K. Pearson, Contributions to the Mathematical Theory of Evolution, 1895"
[6]: https://doi.org/10.1016/0021-9991(77)90053-2 "D. T. Gillespie, Exact Stochastic Simulation of Coupled Chemical Reactions, 1977"
[7]: https://doi.org/10.1098/rsta.1922.0009 "R. A. Fisher, On the Mathematical Foundations of Theoretical Statistics, 1922"
[8]: https://doi.org/10.1007/978-3-540-28574-8 "C. W. Gardiner, Stochastic Methods, 4th edition, 2009"
[9]: https://doi.org/10.1214/aoms/1177730105 "K. Itô, Stochastic Integral, 1944"
[10]: https://doi.org/10.1137/070710111 "A. Clauset, C. R. Shalizi and M. E. J. Newman, Power-Law Distributions in Empirical Data, 2009"
[11]: https://doi.org/10.1086/260062 "F. Black and M. Scholes, The Pricing of Options and Corporate Liabilities, 1973"
[12]: https://doi.org/10.1214/aoms/1177730386 "B. V. Gnedenko, Sur la distribution limite du terme maximum d'une série aléatoire, 1943"
