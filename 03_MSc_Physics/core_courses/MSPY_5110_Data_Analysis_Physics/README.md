# MSPY 5110 — Data Analysis for Physics

> **HKUST MSc Physics · 3 credits · Statistical analysis of physics experiments**
> **中英雙語自學指南 | Bilingual study guide**

HKUST describes MSPY 5110 as an introduction to statistical data analysis applied to physics experiments. Its published topics include probability distributions, Monte Carlo simulation, parameter estimation and hypothesis testing. The stated learning outcomes are to analyse experimental data, estimate statistical uncertainty, predict experimental results with Monte Carlo techniques, test hypotheses and estimate parameters. The course listing specifies undergraduate mathematics, linear algebra and calculus as background; particle physics or quantum mechanics is advantageous. This guide develops those stated themes without claiming to reproduce an instructor's weekly syllabus. [1] [2]

## Learning outcomes and study route

After working through this guide, a learner should be able to define an observation model, select a likelihood for measured data, estimate parameters with uncertainty, check goodness of fit, simulate a predicted distribution, and explain what a reported interval means. These outcomes unpack the official course description into verifiable skills. [1]

Begin with the measurement process. Define what is observed and what remains latent, state the probability model, estimate or infer its parameters, check residuals and assumptions, and report the result with units and uncertainty. Apply the same sequence to a detector count, a calibration curve and repeated measurements. The modelling choice changes with the data-generating mechanism.

The course background is undergraduate mathematics, linear algebra and calculus. Particle physics and quantum mechanics are advantageous backgrounds, not requirements for every calculation. [1]

## 問題 1：5 個核心心智模型 | Five mental models

1. **先描述生成機制，再選統計量。** A detector count in a fixed exposure may be modelled as $N\sim\operatorname{Poisson}(\lambda)$, with $P(N=n)=e^{-\lambda}\lambda^n/n!$. Its mean and variance are both $\lambda$. At $\lambda=25$, the standard deviation is 5 counts; this does not make a count of 25 exactly Gaussian. The Poisson model assumes events occur independently at a stable rate over the exposure. This distinction between the measurement mechanism and a convenient approximation underlies likelihood analysis (Cowan 1998). [3]

2. **Likelihood turns a physical model into parameter estimates.** For independent observations $x_i$ from density $p(x_i\mid\theta)$, $L(\theta)=\prod_i p(x_i\mid\theta)$ and $\ell=\log L=\sum_i\log p(x_i\mid\theta)$. Maximising $L$ is equivalent to minimising $-2\ell$. For Gaussian observations with known standard deviations $\sigma_i$, $-2\ell$ differs from $\chi^2=\sum_i[(y_i-f(x_i;\theta))/\sigma_i]^2$ only by a constant. Weighted least squares is therefore maximum likelihood under these assumptions, not a universal rule (Fisher 1922; Cowan 1998). [3]

3. **Uncertainty follows sensitivity and covariance.** For an output $g(\mathbf{x})$ near measured inputs $\mathbf{x}_0$, linearisation gives $\operatorname{Var}(g)\simeq\nabla g^T\Sigma\nabla g$. If $g=ab$ and $a,b$ are independent, then $\operatorname{Var}(g)\simeq b^2\sigma_a^2+a^2\sigma_b^2$. Correlation adds $2ab\operatorname{Cov}(a,b)$. For $a=2.00\pm0.02$ and $b=3.0\pm0.1$, the first-order product uncertainty is about $0.20$. Taylor's treatment remains a useful experimental reference (Taylor 1997). [4]

4. **A confidence procedure and a posterior answer different questions.** A frequentist 95% confidence procedure has 95% long-run coverage under its model. A Bayesian 95% credible set contains 95% posterior probability conditional on data and prior. Neither label alone specifies all assumptions. With a Gaussian likelihood and a locally flat prior far from boundaries, the numerical intervals can be close; near a physical boundary or with sparse counts, they can differ materially (Neyman 1937; Jeffreys 1939; Cowan 1998). [3]

5. **Simulation propagates a complete model, not just a formula.** If $X$ has a specified distribution and an instrument reports $Y=h(X,\epsilon)$, sampling both $X$ and noise $\epsilon$ produces a predictive distribution for $Y$. For $10^5$ Monte Carlo draws, a predicted tail probability near 0.01 has binomial simulation standard error about $\sqrt{0.01(0.99)/10^5}=0.000315$. Accuracy depends on the model and algorithm; a large simulation cannot repair a misspecified physical model (Metropolis et al. 1953; Hastings 1970). [5]

## 問題 2：3 個根本分歧 | Three methodological tensions

1. **Frequentist coverage vs Bayesian probability statements.** In the frequentist view, the parameter is fixed and data vary across repetitions; Neyman's construction targets calibrated coverage. In the Bayesian view, a prior and likelihood yield a posterior distribution for the parameter; Jeffreys developed invariant-prior methods. The tension matters when data are sparse, a parameter lies near a boundary or prior information is informative. State whether a reported interval is a confidence interval or credible interval and identify its construction (Neyman 1937; Jeffreys 1939). [3]

2. **Binned goodness-of-fit vs unbinned likelihood.** Pearson's $\chi^2$ statistic compares observed and expected bin counts and can be intuitive for a histogram. Its calibration depends on adequate expected counts and accounting for fitted parameters. An unbinned likelihood retains individual observations and avoids arbitrary bin edges, but requires a correctly normalised density. The choice follows the observation model rather than a universal ranking (Cowan 1998). [3]

3. **Analytic uncertainty vs resampling or Monte Carlo.** Analytic propagation is fast and interpretable when a linear approximation and covariance matrix are adequate. Parametric Monte Carlo propagates nonlinear transformations by drawing from a specified input model. The nonparametric bootstrap resamples observed units and estimates sampling variability under an empirical approximation (Efron 1979). These methods answer related but non-identical questions. Bootstrap does not remove dependence, selection effects or model bias; first-order propagation can fail for skewness or hard boundaries. [6]

## 問題 3：10 個深度問題與解答 | Ten probing questions with solutions

### 1. Why does weighted least squares equal Gaussian maximum likelihood?

Suppose independent measurements $y_i$ have known Gaussian errors $\sigma_i$ and model means $f_i(\theta)$. Their joint likelihood is the product of normal densities. Taking the negative twice-log likelihood gives $-2\ell=\sum_i (y_i-f_i)^2/\sigma_i^2+\sum_i\log(2\pi\sigma_i^2)$. The second sum is constant in $\theta$. Thus maximising likelihood minimises the weighted residual sum $\chi^2(\theta)$. With correlated errors, replace diagonal weights with the inverse covariance matrix. With Poisson counts, use the Poisson likelihood. The derivation identifies the assumptions behind the equivalence (Cowan 1998). [3]

### 2. How does covariance affect uncertainty in a derived quantity?

For small input fluctuations $\delta\mathbf{x}$, expand $g(\mathbf{x})\simeq g(\boldsymbol\mu)+\nabla g^T\delta\mathbf{x}$. The variance of a linear combination $\mathbf{a}^T\delta\mathbf{x}$ is $\mathbf{a}^T\Sigma\mathbf{a}$. Setting $\mathbf{a}=\nabla g$ gives $\sigma_g^2\simeq\nabla g^T\Sigma\nabla g$. For two inputs this is $g_x^2\sigma_x^2+g_y^2\sigma_y^2+2g_xg_y\operatorname{Cov}(x,y)$. Positive correlation can increase uncertainty when derivatives share a sign. This is a local approximation; strongly nonlinear transformations call for simulation (Taylor 1997). [4]

### 3. When does a Gaussian approximation to a count become useful?

A Poisson variable has mean and variance $\lambda$. As $\lambda$ grows, its standardised distribution approaches a standard normal; finite-count skewness is $1/\sqrt{\lambda}$. At $\lambda=4$, skewness is 0.5, so symmetric Gaussian intervals can be poor, especially near zero. At $\lambda=100$, skewness is 0.1, and a normal approximation is often more useful, subject to the required tail accuracy. For low counts, use the Poisson likelihood and a stated interval construction. The central limit theorem does not assert that every small count is normal (Cowan 1998). [3]

### 4. What does a p-value say, and what does it not say?

A p-value is the probability, under a specified null model, of obtaining a statistic at least as incompatible with that model as the observed statistic. It is not the probability that the null hypothesis is true. For a two-sided standard-normal test statistic $z=2$, the p-value is about 0.0455. This does not measure effect size, practical importance or replication probability. Its interpretation requires a prespecified statistic, sampling model and attention to multiple analyses. Report an estimate and uncertainty alongside the p-value (Cowan 1998). [3]

### 5. How should a goodness-of-fit statistic be interpreted?

For independent Gaussian residuals with known variances, $\chi^2=\sum_i r_i^2/\sigma_i^2$ has approximately $\nu=N-p$ degrees of freedom when $p$ parameters are identifiable and regularity assumptions hold. The tail probability $P(\chi^2_\nu\geq\chi^2_{obs})$ assesses unusually large disagreement under that model. A reduced value near one is not proof of a correct model. A small value can arise from overestimated errors, correlations or chance. A large value can indicate model inadequacy, underestimated errors, outliers or dependence. Inspect residual structure and degrees of freedom (Cowan 1998). [3]

### 6. How would you estimate an event rate from a count?

For a count $n$ accumulated over exposure $T$, let $n\sim\operatorname{Poisson}(rT)$, where $r$ is a rate. The maximum-likelihood estimate is $\hat r=n/T$. With $n=36$ and $T=12\,\mathrm{s}$, $\hat r=3.0\,\mathrm{s}^{-1}$. In the large-count approximation its standard error is $\sqrt n/T=0.5\,\mathrm{s}^{-1}$. At small $n$, that symmetric approximation can mislead; use an exact or likelihood-based interval and state its confidence level. If background contributes expected count $b$, use $n\sim\operatorname{Poisson}(rT+b)$ and include background uncertainty (Cowan 1998). [3]

### 7. What is the acceptance step in Metropolis-Hastings?

Given target density $\pi(\theta)$ and proposal $q(\theta'\mid\theta)$, propose $\theta'$ from the current state. Accept it with probability $\alpha=\min\{1,\pi(\theta')q(\theta\mid\theta')/[\pi(\theta)q(\theta'\mid\theta)]\}$. For a symmetric random-walk proposal, proposal terms cancel. In log space compare $\log u$ with $\min(0,\log\pi(\theta')-\log\pi(\theta))$, where $u\sim U(0,1)$. Rejected proposals repeat the current state. After warm-up, diagnose mixing and effective sample size; a long chain alone does not establish convergence (Metropolis et al. 1953; Hastings 1970). [5]

### 8. How do Monte Carlo draws propagate a calibration uncertainty?

Suppose a measured voltage $V$ maps to temperature $T=aV+b$, and calibration parameters $(a,b)$ have a joint covariance matrix. Draw $(a,b)$ jointly from their fitted distribution, draw voltage according to its measurement uncertainty, and calculate $T$ for every draw. The sample captures parameter correlation and nonlinearity in an extended calibration function. Drawing $a$ and $b$ independently is wrong when covariance is nonzero. Compare simulated means and quantiles with first-order covariance propagation. Record a random seed, draw count and sampling model. [5]

### 9. When is bootstrap resampling appropriate?

The ordinary nonparametric bootstrap treats observed units as an empirical approximation to the population. For each replicate, draw $n$ units with replacement and recalculate the estimator. The spread approximates sampling uncertainty when observations are exchangeable and the statistic is sufficiently regular. For time series, naive resampling destroys dependence; block bootstrap methods can preserve short-range structure. For rare events absent from the sample, empirical resampling cannot invent the tail. Efron's 1979 paper established the bootstrap framework; the resampling unit must match the experiment. [6]

### 10. How would you report a fitted physical parameter?

State the model, observable, fitted parameter and units. Give the estimate and a defined interval, specifying whether it is a standard error, confidence interval or posterior credible interval. Include relevant correlations or covariance when parameters trade off. Report the goodness-of-fit statistic and degrees of freedom when its reference distribution is valid. Show residuals against the independent variable and describe data selection or calibration. For example, $r=(3.00\pm0.50)\,\mathrm{s}^{-1}$ is incomplete unless the meaning and construction of $\pm0.50$ are stated. Reproducibility requires enough detail to reconstruct the likelihood or simulation. [3] [4]

## 深入 1：機率模型與物理觀測 | Probability models and observables

**中文。** 統計分析從「實驗究竟記錄了甚麼」開始。光子計數是非負整數，可用 Poisson 模型描述固定曝光下的獨立事件；讀出電壓是連續量，常以含儀器噪聲的 Gaussian 模型近似。模型參數必須對應實驗量，例如平均事件數、衰減率或峰位。Poisson 例子為 $P(N=n\mid\lambda)=e^{-\lambda}\lambda^n/n!$，且 $E[N]=\operatorname{Var}(N)=\lambda$。背景、死時間或效率變化若重要，須納入觀測模型，而不能只調整誤差棒。

**English.** Begin with what the apparatus records. Photon counts are non-negative integers and may follow a Poisson model for independent events in a fixed exposure. A readout voltage is continuous and may be approximated by a Gaussian model with instrumental noise. Parameters should correspond to physical quantities such as event expectation, decay rate or line position. For a Poisson count, $P(N=n\mid\lambda)=e^{-\lambda}\lambda^n/n!$, with $E[N]=\operatorname{Var}(N)=\lambda$. Include background, dead time or changing efficiency in the observation model when they matter.

A probability density has units reciprocal to its variable, whereas a probability mass function is dimensionless at each discrete outcome. Normalisation requires summing or integrating to one. For a continuous variable, $P(a<X<b)=\int_a^b p(x)\,dx$. Confusing density height with probability can produce invalid comparisons across units. Keep the data type and units visible when choosing a distribution (Cowan 1998). [3]

## 深入 2：似然、估計與 Fisher information | Likelihood and estimation

**中文。** 似然函數把觀測資料視為已知，將未知參數作為變數。它不是參數本身的機率分佈。最大似然估計 $\hat\theta$ 令 $L(\theta)$ 最大；對數似然通常較易計算，因為獨立資料的乘積變成加總。對 $n$ 次 Bernoulli 試驗中的 $k$ 次成功，$L(p)=p^k(1-p)^{n-k}$，最大值在 $\hat p=k/n$。近似標準誤為 $\sqrt{\hat p(1-\hat p)/n}$，但當 $k$ 接近 0 或 $n$ 時，對稱近似並不理想。

**English.** A likelihood treats observed data as fixed and varies the unknown parameter; it is not a probability distribution over that parameter. Maximum likelihood maximises $L(\theta)$. Log likelihood is convenient because products over independent observations become sums. For $n$ Bernoulli trials with $k$ successes, $L(p)=p^k(1-p)^{n-k}$ and $\hat p=k/n$. Its approximate standard error is $\sqrt{\hat p(1-\hat p)/n}$, but this symmetric approximation can fail near boundaries.

Near a regular, well-identified maximum, the log likelihood is approximately quadratic. Its curvature gives local parameter precision; in multiple dimensions the inverse curvature is related to the covariance matrix. Flat directions indicate parameter degeneracy. A profile likelihood varies one parameter while re-optimising nuisance parameters. These tools show why a fitted value without uncertainty and correlation is incomplete (Fisher 1922; Cowan 1998). [3]

## 深入 3：誤差傳播與線性迴歸 | Propagation and regression

**中文。** 若輸入向量 $\mathbf{x}$ 的協方差為 $\Sigma$，對可微函數 $g$ 作一階 Taylor 展開，得到 $\sigma_g^2\simeq\nabla g^T\Sigma\nabla g$。這是局部近似，並非所有非線性轉換的精確答案。線性迴歸 $\mathbf y=X\boldsymbol\beta+\boldsymbol\epsilon$ 且 $\operatorname{Cov}(\boldsymbol\epsilon)=V$ 時，加權最小平方法為 $\hat\beta=(X^TV^{-1}X)^{-1}X^TV^{-1}\mathbf y$。模型正確且誤差協方差已知時，估計量協方差是 $(X^TV^{-1}X)^{-1}$。

**English.** For inputs with covariance $\Sigma$, a first-order Taylor expansion gives $\sigma_g^2\simeq\nabla g^T\Sigma\nabla g$. This is local, not exact for every nonlinear transformation. In linear regression $\mathbf y=X\boldsymbol\beta+\boldsymbol\epsilon$ with $\operatorname{Cov}(\boldsymbol\epsilon)=V$, the weighted least-squares estimate is $\hat\beta=(X^TV^{-1}X)^{-1}X^TV^{-1}\mathbf y$. If the model is correct and error covariance is known, estimator covariance is $(X^TV^{-1}X)^{-1}$.

Residual plots reveal structure that a single fit statistic can hide. Curvature suggests a missing nonlinear component; a funnel-shaped spread suggests heteroscedasticity; runs of same-sign residuals suggest dependence. If covariance is not diagonal, use the full $V^{-1}$ quadratic form. A visually attractive line does not establish that noise assumptions hold (Taylor 1997; Cowan 1998). [3] [4]

## 深入 4：假設檢定與區間 | Hypothesis tests and intervals

**中文。** 檢定先指定虛無假設、替代假設、統計量與取樣模型，再觀察資料在虛無假設下有多極端。第一類錯誤率 $\alpha$ 是長期重複抽樣中錯誤拒絕虛無假設的機率。p 值是觀察到同樣或更極端統計量的虛無假設尾機率，不是虛無假設為真的機率。信賴區間由涵蓋程序構造；其長期覆蓋率須在模型條件下理解。檢定功效取決於效果大小、噪聲、樣本量與檢定規則。

**English.** A test specifies a null, alternative, statistic and sampling model before asking how extreme the data are under the null. Type I error rate $\alpha$ is the long-run probability of rejecting a true null. A p-value is a null-tail probability for a statistic at least as extreme as observed; it is not the probability that the null is true. A confidence interval comes from a coverage procedure. Power depends on effect size, noise, sample size and decision rule.

For low-count experiments, boundaries such as a non-negative signal rate affect interval construction. Feldman and Cousins proposed a likelihood-ratio ordering construction that unifies interval and upper-limit behaviour for Poisson problems. It is a frequentist confidence procedure, not a Bayesian posterior interval (Feldman and Cousins 1998). Identify the model, confidence level or posterior probability, treatment of nuisance parameters and physical constraints. [7]

## 深入 5：Monte Carlo 預測與診斷 | Simulation and diagnostics

**中文。** Monte Carlo 模擬是從已定義的機率模型抽樣，經過與資料相同的分析流程，再比較預測和觀測。它可估計複雜積分、傳播非線性誤差或建立檢定統計量的參考分佈。偽隨機數不是物理隨機性本身；重現結果需記錄種子、產生器、模型參數和抽樣次數。模擬精度、模型正確性與實驗校準是不同問題。

**English.** Monte Carlo simulation samples from a specified probability model, applies the same analysis as used on data and compares prediction with observation. It can estimate difficult integrals, propagate nonlinear uncertainties or calibrate a test statistic. Pseudorandom draws are not physical randomness. Reproducibility requires recording the seed, generator, model parameters and number of draws. Simulation precision, model validity and experimental calibration are separate issues.

Posterior sampling needs additional diagnostics. Inspect multiple chains, trace plots, effective sample size and autocorrelation; use a modern convergence statistic such as rank-normalised $\hat R$ where available. Removing warm-up does not guarantee that separated modes were explored. Posterior predictive checks compare replicated data with features that matter physically, such as count tails or peak widths. Metropolis introduced an acceptance-rejection sampling method; Hastings generalised its transition rule (Metropolis et al. 1953; Hastings 1970). [5]

## 問題 4：10 個自學 worked solutions | Ten worked solutions

### Solution 1 — Weighted mean of two measurements

Let $x_1=10.0\pm1.0$ and $x_2=12.0\pm2.0$, with independent Gaussian errors. The inverse-variance weights are $w_1=1$ and $w_2=1/4$. The weighted mean is $(w_1x_1+w_2x_2)/(w_1+w_2)=10.4$. Its variance is $1/(w_1+w_2)=0.8$, so its standard error is $0.894$. Report $10.40\pm0.89$ in the same units. This assumes independent, unbiased measurements of one common value; shared calibration uncertainty violates independence. [3]

### Solution 2 — Count-rate estimate

A detector records $n=25$ events in $T=5.0\,\mathrm{s}$. Under a constant-rate Poisson model, $\hat r=n/T=5.0\,\mathrm{s}^{-1}$. The large-count standard error is $\sqrt n/T=1.0\,\mathrm{s}^{-1}$. The likelihood is $L(r)\propto e^{-rT}(rT)^n$. For small counts, construct an interval from this likelihood rather than assuming a symmetric Gaussian error. If exposure varies, use integrated exposure in the model. [3]

### Solution 3 — Propagate a sum and product

Take independent lengths $a=2.00\pm0.02\,\mathrm{m}$ and $b=3.00\pm0.10\,\mathrm{m}$. For $s=a+b$, variances add: $\sigma_s=\sqrt{0.02^2+0.10^2}=0.102\,\mathrm{m}$. For product $A=ab=6.00\,\mathrm{m}^2$, first-order variance is $b^2\sigma_a^2+a^2\sigma_b^2$. Hence $\sigma_A=\sqrt{9(0.0004)+4(0.01)}=0.208\,\mathrm{m}^2$. A correlated calibration adds $2ab\operatorname{Cov}(a,b)$ to the product variance. [4]

### Solution 4 — Fit a straight line with uncertainties

For points $(x_i,y_i,\sigma_i)$ and model $y_i=mx_i+c$, minimise $\chi^2=\sum_i[(y_i-mx_i-c)/\sigma_i]^2$. Build a design matrix with rows $(x_i,1)$ and weight matrix $W=\operatorname{diag}(1/\sigma_i^2)$. The solution is $\hat\beta=(X^TWX)^{-1}X^TWy$, where $\beta=(m,c)^T$. Its covariance is $(X^TWX)^{-1}$ if the variances are known and errors independent. Plot residuals against $x$ and inspect curvature before interpreting covariance. [3] [4]

### Solution 5 — Reduced chi-square and degrees of freedom

Suppose $N=12$ independent points are fitted with $p=2$ parameters and minimum chi-square 10. Then $\nu=N-p=10$ and $\chi^2_\nu=10/10=1.0$. This is compatible with the expected scale under assumptions, but it does not prove the model. Compute a tail probability from the $\chi^2_{10}$ distribution if needed. Inspect residuals because trends can cancel in a scalar sum. If variances were estimated from the same data or observations are correlated, the reference distribution may differ. [3]

### Solution 6 — Poisson probability of a specified count

For detector expectation $\lambda=3$, the probability of exactly $n=2$ is $P(2)=e^{-3}3^2/2!=0.2240$. The probability of zero events is $e^{-3}=0.0498$. These are point probabilities for a discrete count, not density heights. If $\lambda$ is estimated from the same data, its uncertainty must be included when predicting future counts. A background contribution changes the mean to signal plus background. [3]

### Solution 7 — Monte Carlo uncertainty propagation

Suppose $x=1.0\pm0.1$ is Gaussian and the target is $q=x^2$. Linear propagation gives approximately $q=1.00\pm0.20$. Generate draws $x_j\sim N(1.0,0.1^2)$ and calculate $q_j=x_j^2$. The output is slightly skewed and its mean exceeds 1 because $E[x^2]=\mu^2+\sigma^2=1.01$. Quantiles of $q_j$ retain nonlinearity that a symmetric linear error hides. State the input distribution and draw count. [5]

### Solution 8 — A binomial proportion

A detector registers 42 successes in 100 independent trials, giving $\hat p=0.42$. The plug-in standard error is $\sqrt{0.42(0.58)/100}=0.0494$. A normal approximation gives roughly $0.42\pm0.097$ for a 95% interval, but coverage varies with the true probability and can degrade near boundaries. Wilson or exact binomial intervals often perform better for finite samples. State the procedure and retain integer counts during calculation. [3]

### Solution 9 — Interpret a p-value

A prespecified test produces $z=2.0$ under a standard-normal null. For a two-sided test, $p=2[1-\Phi(2)]\simeq0.0455$. Under the null and model, statistics at least this extreme occur about 4.55% of the time. This does not say there is a 95.45% chance that the alternative is true. Report the effect estimate, uncertainty, hypothesis and analysis plan. [3]

### Solution 10 — Bootstrap a sample mean

Given observations $x_1,\ldots,x_n$, calculate their mean. For each of $B$ replicates, sample $n$ observations with replacement and recalculate the mean. The standard deviation of replicate means estimates bootstrap standard error. Use a fixed random seed and check that increasing $B$ stabilises the Monte Carlo estimate. If observations form a time series, resample blocks rather than individual points. Bootstrap reflects its resampling design, not systematic calibration bias. [6]

## 問題 5：5 個課程專屬 Mermaid 圖 | Course-specific diagrams

### 1. From detector events to a probability model

```mermaid
graph TD
    A[Physics process and exposure] --> B[Detector response and efficiency]
    B --> C{Recorded observable}
    C -->|Integer event count| D[Poisson likelihood: signal plus background]
    C -->|Continuous readout| E[Gaussian or calibrated noise model]
    D --> F[Estimate rate or signal strength]
    E --> G[Fit calibration or response parameters]
    F --> H[Uncertainty and predictive check]
    G --> H
```

### 2. Parameter inference state path

```mermaid
stateDiagram-v2
    [*] --> DefineModel
    DefineModel --> InitialiseParameters
    InitialiseParameters --> ProposeParameter
    ProposeParameter --> EvaluateLogPosterior
    EvaluateLogPosterior --> Accept: log(u) < min(0, log ratio)
    EvaluateLogPosterior --> RetainCurrent: proposal rejected
    Accept --> RecordDraw
    RetainCurrent --> RecordDraw
    RecordDraw --> ProposeParameter: next iteration
    RecordDraw --> Diagnose: chain complete
    Diagnose --> [*]: assess mixing and convergence
```

### 3. Choose and validate a fit

```mermaid
flowchart LR
    A[Inspect observable and units] --> B{Data model}
    B -->|Gaussian with covariance| C[Generalised least squares]
    B -->|Counts| D[Poisson or binomial likelihood]
    C --> E[Optimise parameters]
    D --> E
    E --> F[Compute covariance or interval]
    F --> G[Inspect residuals and model checks]
    G --> H{Adequate for purpose?}
    H -->|Yes| I[Report estimate uncertainty assumptions]
    H -->|No| J[Revise response or noise model]
    J --> B
```

### 4. Statistical objects and their roles

```mermaid
classDiagram
    class Observation {
      +value
      +unit
      +exposure
      +quality_flags
    }
    class SamplingModel {
      +probability(observation, parameters)
      +simulate(parameters, seed)
    }
    class Likelihood {
      +log_likelihood(data, parameters)
      +profile(parameter)
    }
    class ParameterEstimate {
      +value
      +covariance
      +interval_definition
    }
    class Diagnostic {
      +residuals
      +test_statistic
      +reference_distribution
    }
    Observation --> SamplingModel : generated under
    SamplingModel --> Likelihood : defines
    Likelihood --> ParameterEstimate : optimised or sampled
    ParameterEstimate --> Diagnostic : checked against data
    SamplingModel --> Diagnostic : supplies reference
```

### 5. Reproducible Monte Carlo experiment sequence

```mermaid
sequenceDiagram
    participant Physicist
    participant Model
    participant RNG as Random generator
    participant Analysis
    participant Report
    Physicist->>Model: Specify signal background and response
    Physicist->>RNG: Record generator and seed
    loop Each pseudo-experiment
        RNG->>Model: Draw event and noise variables
        Model->>Analysis: Return simulated observable
        Analysis->>Analysis: Apply data selection and fit
    end
    Analysis->>Report: Summarise bias spread and coverage
    Report->>Physicist: State assumptions draws and diagnostics
```

## Practical reporting checklist

A physics result identifies the measured quantity, unit, exposure or sample definition, and probability model. State which parameters were fitted and whether nuisance parameters were profiled, marginalised or fixed. Define every uncertainty interval and distinguish statistical variation from calibration or model systematics. Include residual or posterior predictive checks that address the scientific claim. Save analysis code, software versions, random seed and input-data provenance when computation or simulation affects the result.

For independent Gaussian errors, a compact report might give $\hat\theta=\theta_0\pm\sigma$ and identify $\sigma$ as a one-standard-deviation standard error. A 95% interval requires its construction to be named. For correlated fit parameters, provide covariance or correlation rather than only marginal errors. For counts, retain the integer observation and Poisson likelihood when reporting low-count results.

## Sources and further reading

[1] https://prog-crs.hkust.edu.hk/pgcourse/2026-27/MSPY "HKUST Postgraduate Course Catalog 2026–27, MSPY 5110"
[2] https://msphy.hkust.edu.hk/courses-offering "HKUST MSc Physics, Courses Offering"
[3] https://sherrytowers.com/cowan_statistical_data_analysis.pdf "Glen Cowan, Statistical Data Analysis, Oxford University Press, 1998"
[4] https://global.oup.com/academic/product/an-introduction-to-error-analysis-9780935702750 "John R. Taylor, An Introduction to Error Analysis, 2nd edition, 1997"
[5] https://doi.org/10.1090/S0002-9939-1953-0050456-7 "Nicholas Metropolis et al., Equation of State Calculations by Fast Computing Machines, 1953"
[6] https://doi.org/10.1214/aos/1176344552 "Bradley Efron, Bootstrap Methods: Another Look at the Jackknife, 1979"
[7] https://doi.org/10.1103/PhysRevD.57.3873 "Gary J. Feldman and Robert D. Cousins, A Unified Approach to the Classical Statistical Analysis of Small Signals, 1998"
[8] https://doi.org/10.1098/rsta.1937.0005 "Jerzy Neyman, Outline of a Theory of Statistical Estimation Based on the Classical Theory of Probability, 1937"
[9] https://doi.org/10.1098/rsta.1922.0009 "Ronald A. Fisher, On the Mathematical Foundations of Theoretical Statistics, 1922"
[10] https://doi.org/10.1098/rsta.1970.0014 "W. K. Hastings, Monte Carlo Sampling Methods Using Markov Chains and Their Applications, 1970"
[11] https://books.google.com/books?id=6MHvAAAAMAAJ "Harold Jeffreys, Theory of Probability, 3rd edition, 1961"
[12] https://doi.org/10.1007/978-1-4757-4071-6 "Reuven Y. Rubinstein and Dirk P. Kroese, Simulation and the Monte Carlo Method, 3rd edition, 2017"

## Reproducible Python exercise: Poisson rate and confidence simulation

The following standalone example estimates a detector event rate and checks the sampling distribution with pseudo-experiments. It uses only NumPy and makes the assumed rate, exposure and random seed explicit. The histogram is an educational check of repeated-sampling behaviour; it is not a substitute for a count likelihood interval in a real low-count measurement.

```python
import numpy as np

rng = np.random.default_rng(5110)
true_rate = 3.0       # events per second
exposure = 4.0        # seconds
experiments = 50_000

counts = rng.poisson(true_rate * exposure, size=experiments)
rate_estimates = counts / exposure
print(f"mean rate estimate: {rate_estimates.mean():.3f} s^-1")
print(f"empirical standard deviation: {rate_estimates.std(ddof=1):.3f} s^-1")
print(f"Poisson prediction: {np.sqrt(true_rate / exposure):.3f} s^-1")
```

The expected estimate is $n/T$. Since $\operatorname{Var}(n)=rT$, dividing the count by exposure gives $\operatorname{Var}(\hat r)=r/T$. The predicted standard deviation is therefore $\sqrt{r/T}=0.866\,\mathrm{s}^{-1}$ for $r=3.0\,\mathrm{s}^{-1}$ and $T=4.0\,\mathrm{s}$. At this exposure the expected count is 12, so the sampling distribution remains discrete and asymmetric. Compare empirical quantiles with an interval computed from the Poisson likelihood rather than forcing a symmetric interval.

A seed reproduces a pseudo-random sequence for a given generator implementation. It does not make the generated samples independent evidence, nor does it remove Monte Carlo error. Repeating the code with a larger number of experiments should stabilise the empirical standard deviation around the theoretical value. The difference between two independently estimated means scales approximately as the standard error of their Monte Carlo estimates.

## Experimental design and uncertainty budget

A measurement model can be written as $y=f(\theta,\eta)+\epsilon$, where $\theta$ denotes parameters of scientific interest, $\eta$ denotes nuisance quantities such as efficiency or calibration, and $\epsilon$ denotes random measurement noise. This notation makes a common source of false precision visible: treating a calibrated nuisance quantity as exact when it has uncertainty. A joint fit or simulation can propagate that uncertainty into $\theta$.

For independent uncertainty components, a first-order budget adds variances. If a measured frequency has statistical uncertainty $0.20\,\mathrm{Hz}$ and independent calibration uncertainty $0.15\,\mathrm{Hz}$, the combined standard uncertainty is $\sqrt{0.20^2+0.15^2}=0.25\,\mathrm{Hz}$. If both terms share a calibration source, their covariance matters and the independent quadrature formula is not valid.

Replicate measurements estimate repeatability only to the extent that they sample the relevant variation. Repeating a reading without changing alignment will not measure alignment drift. Randomisation, interleaved calibration and control measurements can reveal drift or batch effects. The design must expose sources of uncertainty that the final analysis claims to quantify.

## Distinguishing prediction from parameter estimation

Parameter estimation asks which parameter values are supported by observed data. Prediction asks what new observations may occur, including both uncertainty in parameters and future measurement noise. For a posterior predictive distribution, $p(y_{new}\mid D)=\int p(y_{new}\mid\theta)p(\theta\mid D)\,d\theta$. Plugging in only a best-fit parameter omits uncertainty in that parameter and usually makes predictive intervals too narrow.

A useful diagnostic is to simulate replicated datasets from the fitted model and compare features chosen before inspecting the replicas. For count data, compare zero counts, upper-tail counts or totals. For a calibration curve, compare residual curvature and spread across the instrument range. A diagnostic selected after repeated searching can exaggerate apparent conflict, so explain why each feature is relevant to the physical question.

## Numerical and reporting checks

Before fitting, verify that the input arrays have matching lengths, finite values and consistent units. Check whether reported uncertainties are standard deviations, standard errors or expanded uncertainties. Sort or label observations consistently so that residuals can be mapped back to experimental conditions. For a weighted fit, inspect the condition number of the design matrix; near-collinear columns can make parameter estimates unstable even when the optimiser returns a result.

After fitting, evaluate the model at the observed points and reproduce the objective function independently. Compare analytic covariance estimates with a simulation or profile likelihood when the likelihood is asymmetric. Confirm that the fitted parameter lies inside the physically allowed region. Save diagnostic plots with axis labels and units, and retain enough precision in the numerical output to avoid rounding a result before subsequent calculations.

A compact machine-readable record can include the model name, parameter names, estimate vector, covariance matrix, interval definition, input-data checksum, software versions and random seed. Such metadata help another researcher distinguish a new analysis from a rerun with different selections. They also expose whether a quoted uncertainty includes statistical fluctuations alone or an uncertainty budget with calibration and background terms.
