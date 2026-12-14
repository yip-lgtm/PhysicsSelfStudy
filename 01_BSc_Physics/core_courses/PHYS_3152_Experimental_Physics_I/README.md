# PHYS 3152 — Experimental Physics I 實驗物理（一）

> Phase 1 BSc Core | HKUST PHYS 3152 | Measurement, Uncertainty, Data Analysis, Lab Skills
> 量度、不確定度、數據分析與實驗室技巧 · Bilingual deep-study notes 中英對照深度自學筆記

實驗物理唔係攞到一個數字嘅藝術，而係攞到一個你清楚其失效方式嘅數字嘅藝術。

Experimental physics is not the art of obtaining a number; it is the art of
obtaining a number whose failure modes you understand.

一個冇不確定度預算（uncertainty budget）嘅結果，只係一個帶住數字嘅軼事。

A result without an uncertainty budget is only an anecdote with digits.

本課程培養五個習慣：量化散佈、追查偏差、用可溯源參考校準、先設計後量度，
以及記錄到陌生人都可以重做成個實驗。

This course builds five habits: quantify scatter, hunt bias, calibrate
against a traceable reference, design before measuring, and record so that
a stranger could repeat the work.

下文嘅歷史錨點包括 Bayes 1763 逆概率、Gauss 1809 最小二乘、
Pearson 1900 卡方檢驗、Fisher 1925 估計理論、Neyman 1933 置信區間、
Nyquist 1928 採樣，以及 Shannon 1948 資訊論。

Historical anchors used below include Bayes 1763 on inverse probability,
Gauss 1809 on least squares, Pearson 1900 on the chi-square test,
Fisher 1925 on estimation, Neyman 1933 on confidence intervals,
Nyquist 1928 on sampling, and Shannon 1948 on information.

---

## 核心心智模型 Core Mental Models

### 核心心智模型 1：量度即分佈 Measurement Is a Distribution

永遠唔好只報一個裸值；要報數值、標準不確定度，同埋兩者嘅量度條件。

Never report a bare value; report a value, a standard uncertainty, and the
conditions under which both were obtained.

$$x = \bar{x} \pm u(\bar{x}) \qquad (k=1)$$

$\pm$ 項唔係裝飾：佢係一個關於真值可能位置嘅主張，可以用重複量度去檢驗。

The $\pm$ term is not decoration: it is a claim about where the true value
plausibly lies, testable by repetition.

有效數字要跟不確定度走，唔係跟儀器顯示嘅解像度走。

Significant figures must follow the uncertainty, not the display resolution
of the instrument.

一部顯示六位數字嘅電錶，唔會創造六位數字嘅知識。

A digital meter showing six digits does not create six digits of knowledge.

### 核心心智模型 2：偏差與散佈 Bias versus Scatter

隨機誤差喺重複之間變號、可以平均走；系統誤差忠實重複、平均唔走。

Random error changes sign between repetitions and averages down;
systematic error repeats faithfully and does not.

散佈你喺自己數據入面睇得到；偏差通常睇唔到，所以先需要校準同盲測檢查。

Scatter you can see in your own data; bias you usually cannot, which is
why calibration and blind checks exist.

最危險嘅誤差，係精確、錯誤、又靚靚哋可重現嗰種。

The most dangerous error is a precise, wrong, beautifully reproducible one.

精密度係重複之間嘅接近程度；準確度係同真值嘅接近程度；混淆兩者係經典陷阱。

Precision is closeness of repetitions; accuracy is closeness to the truth;
conflating them is the classic trap.

### 核心心智模型 3：訊號加噪聲 Signal Plus Noise

每個觀測都模型化為訊號加噪聲，統計就係誠實分開兩者嘅學問。

Every observation is modelled as signal plus noise, and statistics is the
discipline of separating the two honestly.

$$y_i = f(x_i;\theta) + \varepsilon_i, \qquad \varepsilon_i \sim \mathcal{N}(0,\sigma_i^2)$$

如果你講唔出噪聲模型，你就守唔住你嘅擬合。

If you cannot state your noise model, you cannot defend your fit.

殘差都係數據：殘差入面嘅結構，係模型自己招供。

Residuals are data too: structure in residuals is the model confessing.

### 核心心智模型 4：校準即錨點 Calibration Is the Anchor

校準將你嘅儀器綁去一個參考，再經一連串比較鏈，綁去 SI 單位嘅定義。

Calibration ties your instrument to a reference, and through a chain of
comparisons to the SI definitions of the units.

可溯源性意味住鏈上每一環都有講明嘅不確定度；有一環冇記錄，條鏈就斷咗，
部錶幾貴都冇用。

Traceability means every link in that chain carries a stated uncertainty;
a chain with an undocumented link is broken, however expensive the meter.

零點檢查、量程檢查、交換接線，係平價校準，捉到貴價錯誤。

Zero checks, span checks, and swapping leads are cheap calibrations that
catch expensive mistakes.

### 核心心智模型 5：記錄即可重現 Documentation Is Reproducibility

實驗記錄簿係儀器嘅一部分：設定、序號、室溫、失敗嘗試，全部要入簿。

The lab notebook is part of the apparatus: settings, serial numbers, room
temperature, and failed attempts all belong in it.

如果唔即時寫低，之後就會好有信心咁記錯。

If it is not written down contemporaneously, it will be reconstructed
wrongly later, with great confidence.

可重現性唔係重複自己嘅錯誤，而係俾足夠細節其他人去搵到佢。

Reproducibility is not repeating your own mistake; it is giving others
enough detail to find it.

---

## 根本分歧 Fundamental Disagreements

### 根本分歧 1：頻率派對貝葉斯派 Frequentist versus Bayesian

頻率派視參數為固定、數據為隨機，報 p 值同有長期覆蓋保證嘅置信區間。

The frequentist treats parameters as fixed and data as random, reporting
p-values and confidence intervals with long-run coverage guarantees.

貝葉斯派視參數為帶先驗嘅不確定量，直接報參數本身嘅後驗分佈。

The Bayesian treats parameters as uncertain quantities with a prior, and
reports a posterior distribution for the parameter itself.

頻率派最強論點：唔使主觀先驗都控制到錯誤率，對發現宣稱尤其重要。

Strongest frequentist argument: error rates are controlled without
subjective priors, which matters for discovery claims.

貝葉斯派最強論點：後驗回答科學家真正問嘅問題——俾咗呢啲數據，而家乜嘢合理？

Strongest Bayesian argument: the posterior answers the question scientists
actually ask — given these data, what is plausible now?

實際上兩派擬合同一個似然函數；分別在於最後個數字被允許代表乜嘢。

In practice both camps fit the same likelihood; they differ in what the
final number is allowed to mean.

### 根本分歧 2：單次量度對重複量度 One Shot versus Repetition

如果系統誤差主導，一次小心量度可以贏一百次求其量度，因為重複只減隨機部分。

A single careful measurement can beat a hundred sloppy ones if systematics
dominate, because repetition only reduces the random part.

相反，冇重複就無法由數據本身估計散佈，要向數據手冊借不確定度。

Conversely, without repetition you cannot estimate scatter from the data
itself and must borrow an uncertainty from a datasheet.

解法係做預算：隨機誤差主導處花重複次數，偏差主導處花設計功夫。

The resolution is budgeting: spend repetitions where random error dominates,
spend design effort where bias dominates.

### 根本分歧 3：經驗判斷對嚴格統計 Heuristic versus Rigorous

有經驗嘅實驗者往往睇一張殘差圖就知部機有病，快過任何正式檢驗。

Experienced experimentalists often spot a sick apparatus from one residual
plot faster than any formal test.

嚴格統計防止相反嘅失敗：喺噪聲入面睇到圖案，然後發表佢。

Formal statistics protects against the opposite failure: seeing patterns in
noise and publishing them.

好做法係用經驗產生懷疑、用統計裁決，永遠唔好調轉。

Good practice uses heuristics to generate suspicion and statistics to
adjudicate it, never the reverse.

---

## 深度理解 Deep Understanding: Ten Questions

1. 點解平均值誤差以 $\sigma/\sqrt{N}$ 下降，而唔係 $\sigma/N$？
   Why does the error of the mean fall as $\sigma/\sqrt{N}$, not $\sigma/N$?
2. 由二項分佈推導低計數數據嘅 Poisson 分佈。
   Derive the Poisson distribution for low-count data from the binomial.
3. 點解 Gaussian 噪聲下最小二乘等於最小化 $\chi^2$？
   Why does least-squares fitting minimise $\chi^2$ for Gaussian noise?
4. 點解系統誤差唔會隨平均縮小？
   Why do systematic errors not shrink under averaging?
5. 推導 $\sigma_{x+y}=\sqrt{\sigma_x^2+\sigma_y^2}$ 並講明假設。
   Derive $\sigma_{x+y}=\sqrt{\sigma_x^2+\sigma_y^2}$ and state its assumptions.
6. 點解粒子發現門檻係 $5\sigma$？
   Why is $5\sigma$ the particle-discovery threshold?
7. 點解最佳權重正比於 $1/\sigma_i^2$？
   Why is the optimal weight proportional to $1/\sigma_i^2$?
8. 由校準數據推導線性擬合斜率及其不確定度。
   From calibration data, derive the slope of a linear fit and its uncertainty.
9. 點解記錄簿要即時、簽名、不可擦除？
   Why must the notebook be contemporaneous, signed, and unerasable?
10. 四線量度點樣消除引線電阻？
    How does four-wire measurement eliminate lead resistance?

---

## Deep Dive 1: Uncertainty Propagation 不確定度傳播

對 $f(x_1,\dots,x_n)$，當輸入不確定度細且不相關，線性化 $f$ 再以平方和合成。

For $f(x_1,\dots,x_n)$ with small, uncorrelated input uncertainties,
linearise $f$ and add the contributions in quadrature.

$$\sigma_f^2 = \sum_i \left(\frac{\partial f}{\partial x_i}\right)^2 \sigma_i^2
+ 2\sum_{i<j}\frac{\partial f}{\partial x_i}\frac{\partial f}{\partial x_j}\,\mathrm{Cov}(x_i,x_j)$$

協方差項係學生會丟棄、但大自然唔會丟棄嘅部分：共同溫度漂移令看似獨立嘅通道相關。

The covariance term is the part students drop and nature does not:
shared temperature drift correlates channels that look independent.

乘除時相對誤差平方合成；加減時絕對誤差平方合成。

Relative errors add in quadrature for products and quotients; absolute
errors add in quadrature for sums and differences.

當線性化失效——近門檻、或分佈強烈偏斜——改用 Monte Carlo 抽樣傳播。

When linearisation fails — near a threshold, or for strongly skewed
distributions — propagate by Monte Carlo sampling instead.

```mermaid
graph TD
    A["Function f of inputs 函數 f"] --> B["Partial derivatives 偏導數"]
    B --> C{"Correlated inputs? 輸入相關?"}
    C -->|Yes 是| D["Include covariance 加入協方差"]
    C -->|No 否| E["Quadrature sum 平方和合成"]
    D --> F["Combined uncertainty 合成不確定度"]
    E --> F
    F --> G{"Relative error acceptable? 相對誤差可接受?"}
    G -->|Yes 是| H["Report f plus/minus sigma 報告結果"]
    G -->|No 否| I["Improve dominant input 改善主導輸入"]
    I --> B
```

工程連結：製造業嘅公差疊加，就係呢個計算加埋錢嘅版本。

Engineering link: tolerance stack-up in manufacturing is exactly this
calculation with money attached.

預算入面主導項值得主導份額嘅功夫；將可忽略項減半，乜都唔會變。

The dominant term in the budget deserves the dominant share of effort;
halving a negligible term changes nothing.

## Deep Dive 2: Statistical Methods 統計方法

加權最小二乘最小化卡方統計量；模型正確且 $\sigma_i$ 誠實時，佢服從 $\chi^2$ 分佈。

Weighted least squares minimises the chi-square statistic, which for a
correct model and honest $\sigma_i$ follows the $\chi^2$ distribution.

$$\chi^2 = \sum_i \frac{(y_i - f(x_i;\hat\theta))^2}{\sigma_i^2},
\qquad \chi^2_\nu = \frac{\chi^2}{\nu},\quad \nu = N - p$$

約化卡方近 1 表示殘差同宣稱不確定度吻合；大好多表示模型錯或 $\sigma_i$ 低估；
細好多通常表示 $\sigma_i$ 高估或過擬合。

Reduced chi-square near 1 means residuals match claimed uncertainties;
much larger means a wrong model or underestimated $\sigma_i$;
much smaller usually means overestimated $\sigma_i$ or overfitting.

Pearson 1900 引入此檢驗；佢嘅力量在於將數據同完整嘅噪聲宣稱比較，唔只係同曲線比較。

Pearson 1900 introduced the test; its power comes from comparing data
against a fully specified noise claim, not merely against a curve.

```mermaid
graph TD
    A["Data with uncertainties 帶不確定度數據"] --> B["Weighted least squares 加權最小二乘"]
    B --> C["Compute chi-square 計算卡方"]
    C --> D{"Reduced chi-square near 1? 約化卡方近 1?"}
    D -->|Yes 是| E["Report parameters and intervals 報告參數與區間"]
    D -->|Much larger 大好多| F["Model wrong or sigma too small 模型錯或 sigma 太細"]
    D -->|Much smaller 細好多| G["Sigma inflated or overfit sigma 高估或過擬合"]
    F --> H["Inspect residuals 檢查殘差結構"]
    G --> H
    H --> B
```

p 值係零假設下出現至少咁極端數據嘅概率；唔係零假設為真嘅概率。

A p-value is the probability, under the null, of data at least as extreme;
it is not the probability that the null is true.

效應量加置信區間，幾乎永遠贏過一個裸 p 值。

Effect size with a confidence interval almost always beats a naked p-value.

## Deep Dive 3: Experimental Design 實驗設計

實驗設計建基於控制、隨機化、重複：能控制嘅控制、不能控制嘅隨機化、用重複量噪聲。

Design of experiments rests on control, randomisation, and replication:
control what you can, randomise what you cannot, replicate to measure noise.

隨機化將未知漂移轉化為可估計噪聲，而唔係偏差。

Randomisation converts unknown drift into estimable noise instead of bias.

功率分析喺實驗前定大小：要以雙邊水平 $\alpha$、功率 $1-\beta$ 偵測兩組差異 $d$，
每組樣本量近似為

Power analysis sizes the experiment before it runs: to detect a difference
$d$ between two groups with two-sided level $\alpha$ and power $1-\beta$,
the approximate sample size per group is

$$n \approx \frac{2\,(z_{1-\alpha/2}+z_{1-\beta})^2\,\sigma^2}{d^2}$$

留意因子 2：兩組平均值都有不確定度，呢個細節喺粗算版本經常被丟棄。

Note the factor of 2: both group means carry uncertainty, a detail
frequently dropped in back-of-envelope versions.

```mermaid
graph TD
    A["Question and effect size 問題與效應量"] --> B["Pilot estimate of sigma 試驗估計 sigma"]
    B --> C["Power analysis 功率分析"]
    C --> D["Choose n per group 定每組 n"]
    D --> E["Randomise and blind 隨機化與盲法"]
    E --> F["Run and record contemporaneously 執行並即時記錄"]
    F --> G["Analyse as pre-specified 按預先指定分析"]
    G --> H{"Effect resolved? 效應分辨到?"}
    H -->|No 否| I["Report interval, not absence 報告區間而非宣稱不存在"]
    H -->|Yes 是| J["Report effect and uncertainty 報告效應與不確定度"]
```

預先指定分析可以防止「分岔路徑花園」：睇完數據先做選擇會膨脹假陽性。

Pre-specifying the analysis prevents the garden of forking paths, where
choices made after seeing data inflate false positives.

## Deep Dive 4: Instrumentation 儀器與訊號鏈

訊號鏈——感測器、放大器、濾波器、ADC、處理——要逐級預算增益、頻寬同噪聲。

The signal chain — sensor, amplifier, filter, ADC, processing — should be
budgeted stage by stage for gain, bandwidth, and noise.

$$\mathrm{SNR_{dB}} = 20\log_{10}\!\left(\frac{V_s}{V_n}\right)$$

鎖相放大器將訊號乘以已知頻率嘅參考再低通濾波，只保留該頻率附近窄帶內嘅噪聲。

A lock-in amplifier multiplies the signal by a reference at the known
frequency and low-pass filters, keeping only noise within a narrow band
around that frequency.

採樣率要超過最高頻率兩倍，而且模擬抗混疊濾波器要放喺 ADC 之前，唔係之後。

Sampling must exceed twice the highest frequency present, with an analogue
anti-alias filter before the ADC, not after.

```mermaid
graph LR
    A["Physical quantity 物理量"] -->|Sensor 感測器| B["Analogue signal 模擬訊號"]
    B -->|Amplifier 放大器| C["Conditioned 已調理"]
    C -->|Anti-alias filter 抗混疊濾波| D["ADC 模數轉換"]
    D -->|DSP 數碼處理| E["Processed result 處理結果"]
    A -->|Noise 噪聲| B
    B -->|Drift 漂移| C
    D -->|Quantisation 量化| E
```

接地係量度嘅一部分：單點星形接地避免拾取 50/60 Hz 市電干擾嘅地迴路。

Grounding is part of the measurement: a single star ground avoids loops
that pick up 50/60 Hz mains interference.

輸入阻抗、頻寬、共模抑制比，應該入每一次儀器選擇，唔止睇標題解像度。

Input impedance, bandwidth, and common-mode rejection belong in every
instrument choice, not just the headline resolution.

## Deep Dive 5: Lab Safety and Documentation 安全與記錄

安全跟隨層級：消除危害、替代較安全方案、工程控制、管理程序，最後先靠個人防護裝備。

Safety follows a hierarchy: eliminate the hazard, substitute something
safer, engineer controls, administer procedures, and only then rely on personal protective equipment (PPE).

電氣危害包括儲存電荷：斷開咗嘅電容器仍然可以放出致命或燒機嘅電。

Electrical hazards include stored charge: a disconnected capacitor can
still deliver a lethal or instrument-killing discharge.

化學工作要喺抽氣櫃做，安全數據表要喺第一次濺出之前睇，唔係之後。

Chemical work belongs in a fume hood with the safety data sheet read
before, not after, the first spill.

```mermaid
graph TD
    A["Hazard identified 識別危害"] --> B["Elimination 消除"]
    A --> C["Substitution 替代"]
    A --> D["Engineering controls 工程控制"]
    A --> E["Administrative controls 管理控制"]
    A --> F["PPE 個人防護"]
    B --> G["Remove the hazard 移除危害"]
    C --> H["Less hazardous material 較低危害物料"]
    D --> I["Fume hood, guards, interlocks 抽氣櫃、護罩、聯鎖"]
    E --> J["Training and SOPs 培訓與程序"]
    F --> K["Gloves and goggles 手套與護目鏡"]
```

記錄完成閉環：有日期、簽名、即時書寫，修正只劃一線，永不擦除。

Documentation closes the loop: dated, signed, contemporaneous entries with
corrections struck through once, never erased.

帶審計追蹤嘅簽署電子記錄簿滿足同一原則；單靠可編輯試算表唔得。

A signed electronic notebook with an audit trail satisfies the same
principle; an editable spreadsheet alone does not.

---

## 詳解 Solutions to the Ten Questions

### 詳解 1：平均值誤差點解係 $\sigma/\sqrt{N}$

獨立變量方差相加：$\mathrm{Var}(\sum x_i)=N\sigma^2$，除以 $N$ 令方差乘 $1/N^2$，得 $\sigma^2/N$。

Variances of independent variables add: $\mathrm{Var}(\sum x_i)=N\sigma^2$,
and dividing by $N$ scales variance by $1/N^2$, giving $\sigma^2/N$.

$$\sigma_{\bar{x}} = \frac{\sigma}{\sqrt{N}}$$

平方根係獨立性嘅代價：漲落只係部分抵消，唔係完全抵消。

The square root is the price of independence: fluctuations partially
cancel rather than fully cancelling.

將誤差減半要四倍數據——按此做預算。

Halving the error costs four times the data — budget accordingly.

### 詳解 2：Poisson 分佈嘅推導

取 $n$ 次試驗、成功概率 $p$、平均計數 $\lambda=np$ 固定，令 $n\to\infty$、$p\to 0$。

Take $n$ trials each with success probability $p$, mean count
$\lambda=np$ fixed, and let $n\to\infty$, $p\to 0$.

$$P(k) = \binom{n}{k}p^k(1-p)^{n-k} \;\longrightarrow\; e^{-\lambda}\frac{\lambda^k}{k!}$$

平均值同方差都等於 $\lambda$，所以計數實驗帶有不可消除嘅 $\sqrt{N}$ 漲落。

Mean and variance both equal $\lambda$, so counting experiments carry an
irreducible $\sqrt{N}$ fluctuation.

放射衰變、光子計數、散粒噪聲都住喺呢度。

Radioactive decay, photon counting, and shot noise all live here.

### 詳解 3：點解最小二乘等於最小化 $\chi^2$

Gaussian 噪聲下似然係 Gaussian 嘅乘積；取對數後，最大化似然變成最小化平方和。

For Gaussian noise the likelihood is a product of Gaussians; taking the
logarithm turns maximising likelihood into minimising a sum of squares.

$$\ln L = -\frac{1}{2}\sum_i\frac{(y_i-f(x_i;\theta))^2}{\sigma_i^2} + \text{const}
= -\frac{\chi^2}{2} + \text{const}$$

Gauss 1809 由誤差理論得到最小二乘；似然觀點清楚顯示佢幾時最佳、幾時唔係。

Gauss 1809 reached least squares from error theory; the likelihood view
shows exactly when it is optimal and when it is not.

對重尾噪聲，穩健損失贏過 $\chi^2$，因為離群值唔應該以平方主導。

For heavy-tailed noise, robust losses beat $\chi^2$ because outliers
should not dominate quadratically.

### 詳解 4：系統誤差點解平均唔走

將每次量度寫成真值加共同偏差 $b$ 加隨機噪聲；平均消滅噪聲項，$b$ 原封不動。

Write each measurement as truth plus a common bias $b$ plus random noise;
averaging kills the noise term and leaves $b$ untouched.

$$\bar{x} = x_{\text{true}} + b + \frac{1}{N}\sum_i \varepsilon_i
\;\xrightarrow[N\to\infty]{}\; x_{\text{true}} + b$$

只有改變儀器、方法或校準，先可以暴露 $b$。

Only changing the apparatus, method, or calibration can expose $b$.

### 詳解 5：和嘅不確定度推導

對 $s=x+y$，$\mathrm{Var}(s)=\mathrm{Var}(x)+\mathrm{Var}(y)+2\mathrm{Cov}(x,y)$；
獨立性消滅協方差項。

For $s=x+y$, $\mathrm{Var}(s)=\mathrm{Var}(x)+\mathrm{Var}(y)
+2\mathrm{Cov}(x,y)$; independence kills the covariance term.

$$\sigma_s = \sqrt{\sigma_x^2 + \sigma_y^2}\qquad\text{(independent inputs 獨立輸入)}$$

如果兩者共享校準誤差，佢哋相關，誤差幾乎線性相加——呢個係危險情況。

If both share a calibration error they are correlated, and the errors add
almost linearly instead — the dangerous case.

### 詳解 6：點解發現門檻係 $5\sigma$

單邊 $5\sigma$ Gaussian 漲落概率約 $2.9\times10^{-7}$，大約三百五十萬分之一。

A one-sided $5\sigma$ Gaussian fluctuation has probability about
$2.9\times10^{-7}$, roughly one in 3.5 million.

粒子搜尋掃描好多質量同通道，look-elsewhere 效應倍增誤報機會；
$5\sigma$ 局部顯著性令全局誤報率保持可接受地細。

Particle searches scan many masses and channels, so the look-elsewhere
effect multiplies the false-alarm chance; $5\sigma$ local significance
keeps the global rate acceptably small.

佢係由過去假發現校準出嚟嘅社會契約，唔係自然定律。

It is a social contract calibrated by past false discoveries, not a law
of nature.

### 詳解 7：點解權重正比於 $1/\sigma_i^2$

喺 $\sum w_i=1$ 約束下用 Lagrange 乘子最小化 $\sum w_i^2\sigma_i^2$；
最佳解係逆方差加權。

Minimise $\sum w_i^2\sigma_i^2$ subject to
$\sum w_i=1$ with a Lagrange multiplier; the optimum is inverse-variance weighting.

$$\bar{x}_w = \frac{\sum_i x_i/\sigma_i^2}{\sum_i 1/\sigma_i^2},
\qquad \sigma_{\bar{x}_w}^2 = \frac{1}{\sum_i 1/\sigma_i^2}$$

精確兩倍嘅量度，得到四倍權重。

A measurement twice as precise earns four times the weight.

### 詳解 8：校準直線斜率與其不確定度

對 $y=a+bx$、等 $\sigma$ 已知，最小二乘斜率 $\hat b=S_{xy}/S_{xx}$，
其中 $S_{xx}=\sum(x_i-\bar{x})^2$。

For $y=a+bx$ with equal known $\sigma$, least squares gives slope
$\hat b = S_{xy}/S_{xx}$ where $S_{xx}=\sum(x_i-\bar{x})^2$.

$$\sigma_{\hat b}^2 = \frac{\sigma^2}{S_{xx}}, \qquad
\sigma_{\hat a}^2 = \sigma^2\left(\frac{1}{N}+\frac{\bar{x}^2}{S_{xx}}\right)$$

將校準點 spread 喺寬 $x$ 範圍增大 $S_{xx}$、縮小斜率不確定度——設計再次贏重複。

Spreading calibration points over a wide $x$ range increases $S_{xx}$ and
shrinks slope uncertainty — design beats repetition again.

如果 $\sigma$ 未知，用 $N-2$ 自由度由殘差估計佢，再用 Student t 區間。

If $\sigma$ is unknown, estimate it from residuals with $N-2$ degrees of
freedom and use Student's $t$ intervals.

### 詳解 9：記錄簿點解要即時、簽名、不可擦

即時記錄防止記憶改寫歷史；簽名分配責任；不可擦修正保留審計追蹤。

Contemporaneous entries prevent memory from editing history; signatures
assign responsibility; unerasable corrections preserve the audit trail.

專利優先權、研究誠信調查、事故調查，都取決於結果未知之前做嘅記錄。

Patent priority, research-integrity investigations, and accident inquiries
all turn on records made before the outcome was known.

失敗運行要記錄，因為佢哋界定儀器做唔到乜嘢。

Failed runs are recorded because they bound what the apparatus cannot do.

### 詳解 10：四線量度點樣消除引線電阻

用一對引線通電流，用另一對直接接喺待測器件上嘅引線感測電壓。

Force current through one pair of leads and sense voltage with a separate
pair connected directly at the device under test.

感測引線流入高阻抗電壓表嘅電流可忽略，所以佢哋嘅電阻幾乎唔跌電壓。

The sense leads draw negligible current into a high-impedance voltmeter,
so their resistance drops negligible voltage.

$$R_{\text{measured}} = \frac{V_{\text{sense}}}{I_{\text{force}}}
= R_{\text{DUT}} \quad\text{(lead resistance excluded 引線電阻被排除)}$$

呢個係精密電阻、RTD、應變片嘅標準做法，否則引線電阻會淹沒訊號。

This is standard for precision resistance, RTDs, and strain gauges, where
lead resistance would otherwise swamp the signal.

```mermaid
graph LR
    A["Current source 電流源"] -->|Force lead 通電引線| B["Device under test 待測器件"]
    B -->|Force return 回流引線| A
    B -->|Sense lead 感測引線| C["High-impedance voltmeter 高阻抗電壓表"]
    C -->|Sense return 感測回流| B
    C --> D["V over I equals R 電壓除電流等於電阻"]
```

---

## 總結與自學建議 Summary and Study Route

1. 不確定度係根本：冇 $\pm$ 嘅數字未完成。
   Uncertainty is fundamental: a number without $\pm$ is unfinished.
2. 只有噪聲模型誠實，統計先分得開訊號同噪聲。
   Statistics separates signal from noise only when the noise model is honest.
3. 校準經有記錄嘅鏈將結果錨去 SI。
   Calibration anchors the result to the SI through a documented chain.
4. 系統誤差排喺統計之前：先搵偏差，先縮散佈。
   Systematics outrank statistics: find the bias before shrinking the scatter.
5. 記錄令工作可以俾懷疑你嘅人重做。
   Documentation makes the work repeatable by someone who doubts you.

讀 Taylor《誤差分析導論》攞直覺，讀 Bevington 與 Robinson 攞完整統計機械。

Read Taylor, *An Introduction to Error Analysis*, for intuition, and
Bevington and Robinson for the full statistical machinery.

練習方法：將一份舊實驗數據用三種方法重分析——朴素平均、加權擬合、
Monte Carlo 傳播——再比較區間。

Practise by re-analysing one old lab dataset three ways: naive mean,
weighted fit, and Monte Carlo propagation, and compare the intervals.
