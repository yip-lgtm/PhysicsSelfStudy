# MSDM 5054 — Statistical Machine Learning 統計機器學習
> **HKUST MSDM_5054 | intermediate, requires prior physics + calculus 中級，需物理與微積分基礎**
> **Bilingual 深度自學檔案 · 中英對照**

統計機器學習研究如何從有限、帶噪的樣本中學出能推廣到未見數據的規律。
原文點名的三大支柱是 **Regression（迴歸）、Classification（分類）、
Regularization（正則化）**，且特別提到 data-driven models complement
theory（數據驅動模型補充理論，如 PINN、surrogate 代理模型）——
這正是物理背景學生學 SML 的定位：理論給結構，數據定參數與修正。

Statistical machine learning studies how to learn, from finite, noisy samples, regularities that generalize to unseen data. The three pillars named in the original text are **Regression, Classification, and Regularization**, and it specifically mentions that data-driven models complement theory (for example, PINNs and surrogate models) -- this is precisely the positioning of SML for students with a physics background: theory provides the structure, and data determine the parameters and corrections. Statistical learning is estimation under uncertainty: every fitted model is a random object, and its quality is judged out of sample.

---

## 一、核心心智模型 Core Mental Models（5 個）

### 模型 1：泛化才是目標 Generalization Is the Goal
訓練誤差（training error）可以靠背誦降到零，毫無價值；
要的是期望測試誤差（expected test error）——對新數據的表現。
一切方法論（交叉驗證、留出集、學習曲線）都是為估計這個看不見的量。
Vapnik 1995 的統計學習理論把問題說清：經驗風險最小化（ERM）
只在假設空間複雜度受控時才逼近期望風險。

Training error can be driven to zero by memorization, which is worthless; what matters is the expected test error -- performance on new data. All of the methodology (cross-validation, hold-out sets, learning curves) exists to estimate this unobservable quantity. Vapnik's 1995 statistical learning theory states the problem clearly: empirical risk minimization (ERM) approaches the expected risk only when the complexity of the hypothesis space is controlled. Memorization is not learning; the gap between train and test error is the central quantity of the whole field.

### 模型 2：偏差—方差權衡 Bias–Variance Tradeoff
測試誤差 = 偏差²（模型太簡單、系統性錯）+ 方差（對訓練樣本太敏感）
+ 不可約噪聲。加複雜度降偏差、升方差；加數據主要降方差；
正則化是在兩者間找最優點的旋鈕。這是 Hastie 2009《Elements of
Statistical Learning》的組織原則，也是調參的羅盤。
物理類比：偏差如系統誤差，方差如隨機誤差，噪聲如儀器極限。

Test error = bias-squared (the model is too simple and systematically wrong) + variance (too sensitive to the training sample) + irreducible noise. Adding complexity lowers bias and raises variance; adding data mainly lowers variance; regularization is the knob for finding the optimum between the two. This is the organizing principle of Hastie's 2009 Elements of Statistical Learning and also the compass for tuning parameters. The physics analogy is that bias is like systematic error, variance is like random error, and noise is like the instrument limit.

### 模型 3：損失函數即問題定義 Loss Defines the Problem
選平方損失，學的是條件均值；選絕對損失，學條件中位數；
選交叉熵，學條件機率；選 hinge，學分類邊界。
損失不是技術細節，而是把業務代價（誤報 vs 漏報、過估 vs 低估）
翻譯成數學的地方。改損失就是改問題，指標（metric）須與部署代價一致。

Choose squared loss and you learn the conditional mean; choose absolute loss and you learn the conditional median; choose cross-entropy and you learn conditional probabilities; choose hinge loss and you learn a classification boundary. The loss is not a technical detail, but the place where business costs (false alarms versus missed detections, overestimation versus underestimation) are translated into mathematics. Changing the loss changes the problem, and the metric must agree with the deployment cost. The loss function is where domain costs enter the mathematics; accuracy is rarely the right loss under class imbalance.

### 模型 4：正則化即先驗 Regularization Is a Prior
Ridge（L2）等價於高斯先驗下的 MAP 估計，Lasso（L1）等價於
Laplace 先驗並產生稀疏解；權重衰減、早停、數據增強、dropout
都是在限制有效自由度。貝葉斯觀點統一了它們：先驗說「參數大概多大」，
似然說「數據說什麼」，後驗是兩者的加權平均，數據越多先驗越退場。
Hoerl 1970 的 ridge 與 Tibshirani 1996 的 lasso 是兩座里程碑。

Ridge (L2) is equivalent to MAP estimation under a Gaussian prior, and Lasso (L1) is equivalent to a Laplace prior and produces sparse solutions; weight decay, early stopping, data augmentation, and dropout all restrict the effective degrees of freedom. The Bayesian viewpoint unifies them: the prior says roughly how large the parameters are, the likelihood says what the data say, and the posterior is a weighted average of the two, with the prior retreating as data increase. Hoerl's 1970 ridge and Tibshirani's 1996 lasso are the two milestones.

### 模型 5：驗證設計決定結論可信度 Validation Design Is Everything
數據洩漏（leakage：用未來資訊、預處理在全數據上 fit、
重複樣本跨 train/test）會讓離線分數虛高、上線崩盤。
正確做法：先切分、pipeline 內做預處理、時間數據用時間切分、
用嵌套交叉驗證（nested CV）分開選模與評估。
再強的模型也救不了錯誤的驗證設計；評估先於建模。

Data leakage (using future information, fitting preprocessing on all the data, or having duplicate samples span train and test) makes offline scores inflated and causes collapse in production. The correct practice is to split first, do preprocessing inside a pipeline, use time-based splits for time data, and use nested cross-validation (nested CV) to separate model selection from evaluation. No model, however strong, can rescue a wrong validation design; evaluation comes before modelling. Most production ML failures are evaluation failures discovered late.

### 核心方程速覽 Key Equations

$$ \hat{f} = \arg\min_{f \in \mathcal{F}} \frac{1}{n}\sum_{i=1}^{n} L(y_i, f(x_i)) + \lambda \Omega(f) \qquad \text{(ERM + regularization 經驗風險 + 正則項)} $$

$$ \mathbb{E}[(y-\hat{f}(x))^2] = \underbrace{(\mathbb{E}\hat{f}-f)^2}_{\text{bias}^2} + \underbrace{\mathrm{Var}(\hat{f})}_{\text{variance}} + \sigma^2 \qquad \text{(bias–variance decomposition)} $$

$$ \hat{\beta}^{\text{ridge}} = (X^\top X + \lambda I)^{-1} X^\top y \qquad \text{(Hoerl 1970 ridge closed form)} $$

$$ P(y=1\mid x) = \sigma(w^\top x) = \frac{1}{1+e^{-w^\top x}} \qquad \text{(logistic regression 邏輯迴歸)} $$

$$ \min_w \; \tfrac{1}{2}\|w\|^2 + C\sum_i \max(0,\, 1 - y_i w^\top x_i) \qquad \text{(SVM hinge loss, Cortes 1995)} $$

$$ K(x,x') = \exp\!\left(-\frac{\|x-x'\|^2}{2\ell^2}\right) \qquad \text{(RBF kernel 徑向基核)} $$

---

## 二、根本分歧 Fundamental Disagreements（3 個）

### 分歧 1：生成 vs 判別 Generative vs Discriminative
- 生成派（Naive Bayes、LDA、GMM）：建模 P(x,y)=P(y)P(x|y)，
  數據少時靠結構假設取勝，還能處理缺失值、生成新樣本、
  偵測異常（低似然即異常）。Fisher 1936 的 LDA 至今仍是強基線。
  The generative school (Naive Bayes, LDA, GMM) models P(x,y) = P(y)P(x|y); with little data it wins through structural assumptions, and it can also handle missing values, generate new samples, and detect anomalies (low likelihood means anomaly). Fisher's 1936 LDA is still a strong baseline today.
- 判別派（logistic、SVM、神經網）：直接建模 P(y|x) 或決策邊界，
  不浪費容量描述與分類無關的 x 分布，數據充足時通常更準；
  Ng 2002 與 Jordan 2002 的經典比較顯示判別法漸近更優、
  生成法在小樣本更快達到其漸近表現。
  The discriminative school (logistic regression, SVMs, neural networks) directly models P(y|x) or the decision boundary, wasting no capacity on describing the distribution of x, which is irrelevant to classification, and is usually more accurate when data are plentiful; the classic comparison by Ng in 2002 and Jordan in 2002 shows that discriminative methods are asymptotically better, while generative methods reach their asymptotic performance faster on small samples.
- 綜合：小數據、需不確定性與異常偵測選生成；大數據、純預測選判別；
  現代擴散模型讓生成派在圖像領域全面反攻，界線日益模糊。
  Synthesis: choose generative methods for small data and when uncertainty and anomaly detection are needed; choose discriminative methods for big data and pure prediction; modern diffusion models have let the generative school counterattack across the board in imaging, and the boundary is increasingly blurred.

### 分歧 2：可解釋模型 vs 黑箱準確率 Interpretable vs Black-Box
- 可解釋派：線性模型、淺決策樹、GAM 的係數可審計、可向監管與
  客戶解釋；在醫療、信貸、工程安全，錯誤代價要求知道「為什麼」。
  Rudin 2019 主張高風險決策應直接用可解釋模型，而非事後解釋黑箱。
  The interpretable school holds that the coefficients of linear models, shallow decision trees, and GAMs can be audited and explained to regulators and clients; in medicine, credit, and engineering safety, the cost of errors demands knowing why. Rudin in 2019 argued that high-risk decisions should use interpretable models directly rather than explaining black boxes after the fact.
- 黑箱派：梯度提升與深度網在表格與感知任務上準確率領先，
  SHAP、特徵重要性等事後解釋足夠除錯；犧牲準確率換可解釋
  在多數商業場景不划算。Breiman 2001 隨機森林與 Friedman 2001
  梯度提升證明集成黑箱的實力。
  The black-box school holds that gradient boosting and deep networks lead in accuracy on tabular and perception tasks, and that post-hoc explanations such as SHAP and feature importance are enough for debugging; sacrificing accuracy for interpretability is not worthwhile in most commercial settings. Breiman's 2001 random forests and Friedman's 2001 gradient boosting prove the power of ensemble black boxes.
- 綜合：先以可解釋模型建基線，黑箱須以顯著、可重現的增益
  才值得其審計成本；增益常來自特徵工程而非模型本身。
  Synthesis: first build a baseline with an interpretable model, and a black box is worth its auditing cost only if it brings a significant, reproducible gain; the gain often comes from feature engineering rather than from the model itself.

### 分歧 3：頻率派 vs 貝葉斯派 Frequentist vs Bayesian
- 頻率派：參數是固定未知量，估計量有抽樣分布；交叉驗證選 λ、
  信賴區間、p 值，計算便宜、工具成熟，是工程實務主流。
  The frequentist school treats parameters as fixed unknowns and estimators as having sampling distributions; choosing lambda by cross-validation, confidence intervals, and p-values are computationally cheap with mature tooling, and this is the mainstream of engineering practice.
- 貝葉斯派：參數是隨機變量，後驗分布直接給不確定性，
  小數據時先驗注入領域知識（物理參數的合理範圍），
  決策可用後驗期望損失。Bishop 2006《Pattern Recognition and
  Machine Learning》以貝葉斯為主線。代價是計算（MCMC、變分推斷）。
  The Bayesian school treats parameters as random variables, with the posterior distribution directly giving uncertainty; with small data, priors inject domain knowledge (reasonable ranges for physical parameters), and decisions can use posterior expected loss. Bishop's 2006 Pattern Recognition and Machine Learning takes the Bayesian line as its main thread. The cost is computation (MCMC and variational inference).
- 綜合：點預測兩派常殊途同歸（ridge=高斯先驗 MAP）；
  需要校準的不確定性、主動學習、序貫決策時，貝葉斯框架不可替代。
  Synthesis: for point prediction the two schools often arrive at the same place by different routes (ridge equals Gaussian-prior MAP); when calibrated uncertainty, active learning, or sequential decisions are needed, the Bayesian framework is irreplaceable.

---

## 三、深度理解 10 問 Ten Questions for Deep Understanding

1. 為何訓練誤差降到零通常是壞消息？什麼情況下插值（interpolation）反而泛化良好（雙下降）？
   Why is driving the training error to zero usually bad news? Under what circumstances does interpolation instead generalize well (double descent)?
2. Ridge 為何不產生稀疏解而 Lasso 會？從約束域幾何（圓 vs 菱形）解釋。
   Why does Ridge not produce sparse solutions while Lasso does? Explain using the geometry of the constraint regions (a circle versus a diamond).
3. 交叉驗證選出的 λ 再用同一 CV 分數報告性能，為何樂觀偏差？嵌套 CV 如何修正？
   If the lambda chosen by cross-validation is then reported using the same CV score, why is there optimistic bias? How does nested CV correct it?
4. 類別極不平衡（1:1000）時 accuracy 為何無用？應看哪些指標、如何調整閾值？
   When classes are extremely imbalanced (1:1000), why is accuracy useless? Which metrics should be examined, and how should the threshold be adjusted?
5. SVM 的支持向量為何只佔少數？邊界（margin）最大化與泛化界的關係是什麼？
   Why do an SVM's support vectors make up only a minority? What is the relationship between margin maximization and the generalization bound?
6. 決策樹為何高方差？Bagging 與 boosting 分別用什麼機制降方差／降偏差？
   Why do decision trees have high variance? By what mechanisms do bagging and boosting respectively reduce variance and reduce bias?
7. 特徵標準化對哪些模型必需（kNN、SVM、ridge）、對哪些無關（樹模型）？為什麼？
   For which models is feature standardization essential (kNN, SVM, ridge) and for which is it irrelevant (tree models)? Why?
8. 數據洩漏有哪些隱蔽形式？為何 target encoding 與全數據 imputation 是重災區？
   What hidden forms does data leakage take? Why are target encoding and imputation on all the data disaster areas?
9. 校準（calibration）與區分度（discrimination, AUC）有何不同？機率輸出何時必須校準？
   How do calibration and discrimination (AUC) differ? When must probability outputs be calibrated?
10. PINN／surrogate 如何把物理方程寫進損失？數據少時物理先驗如何改變偏差—方差平衡？
   How do PINNs and surrogates write physical equations into the loss? When data are scarce, how does a physics prior change the bias-variance balance?

---

## 四、Deep Dive 1：迴歸 Regression

線性迴歸是地基：最小二乘有閉式解、幾何是投影、統計性質完整
（Gauss–Markov 定理：線性無偏估計中方差最小）。其後每一步都在
放寬假設：多項式與樣條（splines）放寬線性、ridge/lasso 放寬
無偏性換方差、穩健迴歸（Huber 損失）放寬高斯噪聲、
分位數迴歸估計條件分位數而非均值、核迴歸與 kNN 放寬參數形式。
診斷習慣：看殘差圖（residual plot）而非只看 R²，異方差與
非線性都在殘差結構中現形。

Linear regression is the foundation: least squares has a closed-form solution, its geometry is projection, and its statistical properties are complete (the Gauss-Markov theorem: minimum variance among linear unbiased estimators). Every subsequent step relaxes an assumption: polynomials and splines relax linearity, ridge and lasso relax unbiasedness in exchange for variance, robust regression (Huber loss) relaxes Gaussian noise, quantile regression estimates conditional quantiles rather than the mean, and kernel regression and kNN relax the parametric form. The diagnostic habit is to look at the residual plot rather than only at R-squared; heteroscedasticity and nonlinearity both show up in the residual structure.

| English | 中英對照 | Meaning | 意義 |
|---|---|---|---|
| Least squares | 最小二乘 | Minimize squared residuals | 最小化殘差平方和 |
| Multicollinearity | 多重共線性 | Correlated predictors inflate variance | 預測變量相關使方差膨脹 |
| Heteroscedasticity | 異方差 | Noise variance depends on x | 噪聲方差隨 x 變 |
| Quantile regression | 分位數迴歸 | Model conditional quantiles | 建模條件分位數 |
| R² | 決定係數 | Variance explained in-sample | 樣本內解釋方差比例 |

$$ \hat{\beta} = (X^\top X)^{-1} X^\top y, \qquad \mathrm{Var}(\hat{\beta}) = \sigma^2 (X^\top X)^{-1} \qquad \text{(OLS estimate and its variance)} $$

```mermaid
graph TD
    A[迴歸問題 Regression] --> B{關係形狀 Shape}
    B -->|線性 Linear| C[OLS / Ridge / Lasso]
    B -->|非線性 Nonlinear| D[樣條 / 核 / 樹集成]
    C --> E[殘差診斷 Residual checks]
    D --> E
    E --> F[交叉驗證選複雜度 CV tuning]
    F --> G[測試集最終評估 Hold-out test]
```

## 五、Deep Dive 2：分類 Classification

分類的輸出應是機率，閾值是決策層的事。Logistic 迴歸給校準良好的
線性邊界；LDA/QDA 來自高斯生成假設；kNN（Cover 1967）是
非參數基線但受維度詛咒；SVM 以最大邊界與核技巧（kernel trick）
處理非線性，Cortes 1995 與 Vapnik 1995 奠基；隨機森林
（Breiman 2001）與梯度提升（Friedman 2001，XGBoost/LightGBM）
是表格數據的王者。Rosenblatt 1958 感知機是神經網的祖先，
其線性不可分局限（Minsky 1969 XOR 批判）催生多層網路。

The output of classification should be a probability; the threshold belongs to the decision layer. Logistic regression gives a well-calibrated linear boundary; LDA and QDA come from Gaussian generative assumptions; kNN (Cover 1967) is a nonparametric baseline but suffers from the curse of dimensionality; SVMs handle nonlinearity through maximum margin and the kernel trick, founded by Cortes in 1995 and Vapnik in 1995; random forests (Breiman 2001) and gradient boosting (Friedman 2001, XGBoost and LightGBM) are the kings of tabular data. Rosenblatt's 1958 perceptron is the ancestor of neural networks, and its limitation of linear inseparability (Minsky's 1969 XOR critique) gave rise to multilayer networks.

| English | 中英對照 | Meaning | 意義 |
|---|---|---|---|
| Decision boundary | 決策邊界 | Where P(y=1)=0.5 | 機率為一半的等高面 |
| Margin | 邊界間隔 | Distance to nearest points | 到最近樣本的距離 |
| ROC / AUC | 受試者曲線 | Ranking quality over thresholds | 跨閾值的排序品質 |
| Precision / Recall | 精確率/召回率 | Of predicted / of actual positives | 預測中對的 / 實際中抓到的 |
| Calibration | 校準 | Predicted prob. matches frequency | 預測機率與實際頻率一致 |

$$ \mathcal{L} = -\sum_i \left[ y_i \log p_i + (1-y_i)\log(1-p_i) \right] \qquad \text{(cross-entropy loss 交叉熵損失)} $$

```mermaid
graph TD
    A[分類問題 Classification] --> B{數據類型 Data type}
    B -->|表格 Tabular| C[梯度提升 / 隨機森林 GBDT or RF]
    B -->|圖像文本 Image/Text| D[深度網路 Deep nets]
    B -->|小樣本 Small n| E[Logistic / LDA / SVM]
    C --> F[機率校準 Calibration]
    D --> F
    E --> F
    F --> G[依代價選閾值 Cost-based threshold]
```

## 六、Deep Dive 3：正則化與模型選擇 Regularization and Model Selection

λ 的選擇本身是估計問題：交叉驗證（k-fold CV）以重抽樣估計
泛化誤差，偏差—方差上 k=5 或 10 是慣例折衷；AIC/BIC 以
似然加複雜度罰則近似，BIC 罰則更重、傾向真模型，AIC 傾向預測。
Elastic net 結合 L1+L2 處理相關特徵群；早停（early stopping）
在梯度下降路徑上截斷，等價於某種譜正則化。特徵選擇的
穩定性（stability selection）提醒：Lasso 選出的變量集
對抽樣擾動敏感，不可直接當因果結論。

Choosing lambda is itself an estimation problem: cross-validation (k-fold CV) estimates the generalization error by resampling, and in bias-variance terms k = 5 or 10 is the conventional compromise; AIC and BIC approximate this with likelihood plus a complexity penalty, with BIC penalizing more heavily and favouring the true model, while AIC favours prediction. The elastic net combines L1 and L2 to handle groups of correlated features; early stopping truncates the gradient-descent path and is equivalent to a form of spectral regularization. The stability of feature selection (stability selection) is a reminder that the set of variables chosen by the lasso is sensitive to sampling perturbations and cannot be taken directly as a causal conclusion.

| English | 中英對照 | Meaning | 意義 |
|---|---|---|---|
| Cross-validation | 交叉驗證 | Resampling estimate of test error | 重抽樣估計測試誤差 |
| Lasso / Ridge | L1 / L2 罰則 | Sparse vs shrinkage | 稀疏 vs 收縮 |
| Elastic net | 彈性網 | L1+L2 combined | 兩者結合，處理相關群 |
| Early stopping | 早停 | Stop before overfitting | 過擬合前停止訓練 |
| Nested CV | 嵌套交叉驗證 | Separate tuning and evaluation | 分開調參與評估 |

$$ \min_\beta \; \|y - X\beta\|^2 + \lambda \sum_j |\beta_j| \qquad \text{(Tibshirani 1996 lasso)} $$

$$ \mathrm{CV}_{(k)} = \frac{1}{k}\sum_{j=1}^{k} \frac{1}{n_j}\sum_{i \in \text{fold } j} L(y_i, \hat{f}^{-j}(x_i)) \qquad \text{(k-fold CV)} $$

```mermaid
graph TD
    A[候選模型與 λ 範圍] --> B[k-fold 交叉驗證]
    B --> C[選最佳 λ 一個標準誤規則]
    C --> D[全訓練數據重訓 Refit]
    D --> E[獨立測試集評估一次]
    E --> F[報告指標與不確定性]
```

## 七、Deep Dive 4：集成、核方法與不確定性 Ensembles, Kernels, Uncertainty

Bagging 對 bootstrap 樣本平均，降方差不降偏差，隨機森林再加
特徵隨機化去相關；Boosting 序貫擬合殘差（梯度下降於函數空間），
降偏差但對噪聲與標籤錯誤敏感，Freund 1997 AdaBoost 是其先驅。
核方法把內積換成核函數，隱式映射到高維特徵空間，
SVM 與高斯過程（Gaussian process）共享此思想，後者還給
預測不確定性，是 surrogate 建模與貝葉斯最佳化的引擎。
不確定性分兩種：偶然性（aleatoric，數據噪聲）與認知性
（epistemic，模型無知），後者隨數據增加而減小，指導主動學習。

Bagging averages over bootstrap samples, reducing variance without reducing bias, and random forests add feature randomization to decorrelate the trees; boosting fits residuals sequentially (gradient descent in function space), reducing bias but remaining sensitive to noise and label errors, with Freund's 1997 AdaBoost as its pioneer. Kernel methods replace inner products with kernel functions, implicitly mapping into a high-dimensional feature space; SVMs and Gaussian processes share this idea, and the latter also give predictive uncertainty, making them the engine of surrogate modelling and Bayesian optimization. Uncertainty comes in two kinds: aleatoric (data noise) and epistemic (model ignorance); the latter decreases as data increase and guides active learning.

| English | 中英對照 | Meaning | 意義 |
|---|---|---|---|
| Bagging | 裝袋法 | Bootstrap aggregating | 自助抽樣後平均 |
| Boosting | 提升法 | Sequential residual fitting | 序貫擬合殘差 |
| Kernel trick | 核技巧 | Inner product in feature space | 特徵空間內積的捷徑 |
| Gaussian process | 高斯過程 | Distribution over functions | 函數上的分布 |
| Epistemic uncertainty | 認知不確定性 | Reducible with more data | 可由更多數據減少 |

$$ f(x) = \sum_{m=1}^{M} \nu \, h_m(x), \qquad h_m \approx -\frac{\partial \mathcal{L}}{\partial f} \qquad \text{(gradient boosting as functional gradient descent)} $$

```mermaid
graph TD
    A[弱學習器 Weak learners] --> B{組合方式 Combine}
    B -->|並行平均 Parallel| C[Bagging / 隨機森林]
    B -->|序貫修正 Sequential| D[Boosting / GBDT]
    C --> E[降方差 Variance down]
    D --> F[降偏差 Bias down]
    E --> G[集成預測 Ensemble]
    F --> G
```

## 八、Deep Dive 5：物理啟發學習與前沿 Physics-Informed and Frontiers

原文強調 data-driven models complement theory：PINN 把 PDE 殘差
加入損失（Raissi 2019），小數據下物理約束大幅降方差；
surrogate 以高斯過程或神經網代理昂貴模擬（CFD、有限元），
供最佳化與不確定性量化快速呼叫；符號迴歸尋找解析式，
延續「方程即理解」的物理傳統。前沿課題：分布漂移下的穩健性、
因果推斷（預測 ≠ 干預）、基礎模型的遷移與微調、
以及評估科學本身——基準洩漏與過擬合排行榜的問題。
Cover 1967 以來的教訓不變：方法會過時，驗證紀律不會。

The original text emphasizes that data-driven models complement theory: PINNs add the PDE residual to the loss (Raissi 2019), and with small data the physical constraints greatly reduce variance; surrogates use Gaussian processes or neural networks to stand in for expensive simulations (CFD and finite elements), for rapid calls in optimization and uncertainty quantification; symbolic regression searches for analytic expressions, continuing the physics tradition that equations are understanding. Frontier topics include robustness under distribution shift, causal inference (prediction is not intervention), transfer and fine-tuning of foundation models, and the science of evaluation itself -- the problems of benchmark leakage and overfitting to leaderboards. The lesson since Cover in 1967 is unchanged: methods become obsolete, but validation discipline does not.

| English | 中英對照 | Meaning | 意義 |
|---|---|---|---|
| PINN | 物理啟發神經網 | PDE residual in loss | 損失含 PDE 殘差 |
| Surrogate model | 代理模型 | Fast stand-in for simulation | 昂貴模擬的快速替身 |
| Distribution shift | 分布漂移 | Test distribution differs | 測試分布與訓練不同 |
| Causal inference | 因果推斷 | Effect of interventions | 干預的效應，非相關 |
| Transfer learning | 遷移學習 | Reuse pretrained representations | 重用預訓練表徵 |

$$ \mathcal{L} = \mathcal{L}_{\text{data}} + \lambda_{\text{phys}} \,\big\| \mathcal{N}[u_\theta] - f \big\|^2 \qquad \text{(PINN loss, Raissi 2019)} $$

```mermaid
graph TD
    A[物理系統 Physical system] --> B[理論方程 Theory PDE]
    A --> C[量測數據 Data]
    B --> D[PINN / 混合模型 Hybrid]
    C --> D
    D --> E[預測與參數反演 Prediction]
    E --> F[實驗驗證 Validation]
    F -->|修正理論/補數據| A
```

---

## 九、詳解 1：零訓練誤差與雙下降
經典區間：模型複雜度逼近樣本數時方差爆炸，測試誤差先降後升（U 形）。
但過參數化神經網與最小範數插值解顯示第二段下降（double descent）：
插值解中隱含正則化（梯度下降偏好小範數）選出平滑者，泛化反而好。
教訓不是「背誦無害」，而是有效複雜度由演算法的隱含偏置決定，
參數個數不是複雜度的可靠度量。

In the classical regime, as model complexity approaches the sample size the variance explodes and the test error first falls and then rises (a U shape). But overparameterized neural networks and minimum-norm interpolating solutions show a second descent (double descent): implicit regularization among interpolating solutions (gradient descent prefers small norms) selects smooth ones, and generalization is actually good. The lesson is not that memorization is harmless, but that effective complexity is determined by the algorithm's implicit bias, and the number of parameters is not a reliable measure of complexity. Double descent shows that parameter count is not effective complexity; the implicit bias of the optimizer acts as a regularizer.

## 十、詳解 2：L1 稀疏的幾何
約束形式：ridge 的可行域是球面，損失等高橢圓與之相切處
一般不在座標軸上，係數全非零但收縮；lasso 的菱形域有尖角
落在座標軸上，相切點常在尖角，於是部分係數恰為零。
次梯度觀點：L1 在零點的次梯度是區間 [−λ, λ]，
只要數據梯度落入區間，係數就停在零——稀疏是「死區」效應。

In constrained form, ridge's feasible region is a sphere, and the point where a loss contour ellipse is tangent to it generally does not lie on a coordinate axis, so all coefficients are nonzero but shrunk; the lasso's diamond-shaped region has sharp corners on the coordinate axes, and the tangency point often lies at a corner, so some coefficients are exactly zero. From the subgradient viewpoint, the subgradient of L1 at zero is the interval [-lambda, lambda]; as long as the data gradient falls inside that interval, the coefficient stays at zero -- sparsity is a dead-zone effect. The lasso diamond has corners on the axes; its subgradient dead-zone at zero pins coefficients exactly to zero.

## 十一、詳解 3：選擇偏差與嵌套 CV
用同一 CV 分數既選 λ 又報性能，等於在多個噪聲估計中挑最小者，
期望值系統性偏低（winner's curse）。嵌套 CV：外層折只評估、
內層折選參，評估的是「整套建模流程」而非某個模型。
若只需最終分數，留出測試集用一次是最誠實也最簡單的設計。

Using the same CV score both to choose lambda and to report performance amounts to picking the smallest among many noisy estimates, whose expected value is systematically too low (the winner's curse). In nested CV, the outer folds are used only for evaluation and the inner folds for parameter selection, so what is evaluated is the entire modelling procedure rather than any one model. If only a final score is needed, using a held-out test set once is the most honest and simplest design. Tuning and reporting on the same CV score is optimistically biased; nested CV evaluates the whole modelling procedure.

## 十二、詳解 4：不平衡分類的指標
1:1000 時全猜負類 accuracy=99.9%，毫無用處。應看 PR 曲線／
average precision、固定誤報率下的召回率，並以代價矩陣選閾值：
漏報代價 C_FN、誤報 C_FP 時，最優閾值約 C_FP/(C_FP+C_FN)。
重抽樣與 class_weight 改變的是有效先驗，事後須重新校準機率。

At 1:1000, guessing the negative class for everything gives accuracy = 99.9%, which is useless. One should look at the PR curve and average precision, and at recall at a fixed false-alarm rate, and choose the threshold using a cost matrix: with a missed-detection cost C_FN and a false-alarm cost C_FP, the optimal threshold is approximately C_FP/(C_FP+C_FN). Resampling and class_weight change the effective prior, so the probabilities must be recalibrated afterwards. Under imbalance, use PR curves and cost-based thresholds; accuracy rewards predicting the majority class.

## 十三、詳解 5：支持向量與邊界
SVM 解只依賴邊界上的支持向量，其餘樣本刪掉不改變解，
這是 KKT 互補鬆弛的結果。邊界越大，假設空間有效複雜度越低，
泛化界以 R²/margin² 而非維度計量——高維核空間因此可行。
C 控制違反邊界的罰則：C 大近硬邊界（低偏差高方差），
C 小容忍錯誤換更寬邊界。

The SVM solution depends only on the support vectors on the boundary; deleting the other samples does not change the solution, which is a result of KKT complementary slackness. The larger the margin, the lower the effective complexity of the hypothesis space, and the generalization bound is measured by R-squared/margin-squared rather than by dimension -- which is why high-dimensional kernel spaces are feasible. C controls the penalty for violating the margin: a large C is close to a hard margin (low bias, high variance), while a small C tolerates errors in exchange for a wider margin. Only support vectors matter; margin size, not dimension, controls the generalization bound.

## 十四、詳解 6：樹的方差與集成機制
深樹對訓練樣本極敏感（切分點隨抽樣跳動），高方差低偏差。
Bagging 平均多棵去相關的樹：方差按相關係數 ρ 打折，
隨機森林以特徵子抽樣壓低 ρ。Boosting 用淺樹序貫修正殘差，
每步降偏差，步數與學習率即正則化；標籤噪聲下 boosting
會追逐錯誤樣本，需早停與穩健損失。

Deep trees are extremely sensitive to the training sample (split points jump around with resampling), with high variance and low bias. Bagging averages many decorrelated trees: the variance is discounted according to the correlation coefficient rho, and random forests use feature subsampling to push rho down. Boosting uses shallow trees to correct residuals sequentially, reducing bias at each step, with the number of steps and the learning rate acting as regularization; under label noise, boosting chases erroneous samples and needs early stopping and a robust loss. Bagging cuts variance by averaging decorrelated trees; boosting cuts bias by sequential residual fitting.

## 十五、詳解 7：標準化對誰必需
距離型（kNN）、邊界型（SVM）、罰則型（ridge/lasso）模型
對特徵尺度敏感：量級大的特徵主導距離與罰則，必須標準化。
樹模型只看排序與切分點，單調變換不改變結果，無需標準化。
標準化的均值方差只能在訓練折上估計，否則洩漏。

Distance-based (kNN), margin-based (SVM), and penalty-based (ridge/lasso) models are sensitive to feature scale: large-magnitude features dominate distances and penalties, so standardization is essential. Tree models look only at orderings and split points, so monotone transformations do not change the result and standardization is unnecessary. The mean and variance used for standardization may be estimated only on the training fold, otherwise there is leakage. Scale matters for distance, margin, and penalty methods; trees are invariant to monotone transforms.

## 十六、詳解 8：隱蔽的數據洩漏
典型形式：全數據 fit imputer/scaler、target encoding 用到
自身標籤、時間序列隨機切分使未來洩入過去、同一病患多筆
紀錄跨 train/test、特徵含事後才知道的資訊（如出院診斷預測住院）。
防線：pipeline 封裝預處理、group/time 切分、特徵上線時點審查。
離線分數好得不合理時，先懷疑洩漏而非慶祝。

Typical forms include fitting an imputer or scaler on all the data, target encoding that uses a sample's own label, randomly splitting a time series so the future leaks into the past, having multiple records from the same patient span train and test, and features containing information known only afterwards (such as predicting hospitalization from a discharge diagnosis). The defences are encapsulating preprocessing in a pipeline, group and time splits, and auditing when each feature becomes available. When an offline score is unreasonably good, suspect leakage before celebrating. Leakage hides in preprocessing, encodings, and split design; suspiciously good offline scores are a leakage alarm.

## 十七、詳解 9：校準 vs 區分度
AUC 量排序：隨機正例分數高於負例的機率，對單調變換不變。
校準量數值：預測 0.8 的事件是否約 80% 發生。
決策若只用排序（如取前 K 名），區分度足夠；
若用期望值算錢（風險定價、醫療決策），必須校準，
可用 Platt scaling 或 isotonic regression 在驗證集上修正。

AUC measures ranking: the probability that a random positive example scores higher than a negative one, and it is invariant to monotone transformations. Calibration measures the values: whether events predicted at 0.8 happen about 80% of the time. If a decision uses only ranking (such as taking the top K), discrimination is enough; if expected values are used to compute money (risk pricing, medical decisions), calibration is essential, and Platt scaling or isotonic regression on a validation set can correct it. AUC measures ranking; calibration measures whether probabilities mean what they say. Pricing needs calibration.

## 十八、詳解 10：PINN 如何改變偏差—方差
純數據模型在數據稀疏區方差大；PINN 的 PDE 殘差罰則把
解限制在近似滿足物理的函數族，等效於強先驗：偏差略升
（若方程有模型誤差）而方差大降，淨泛化改善，尤其在
外推與反問題（由稀疏量測反演參數）場景。λ_phys 的權衡
本質是「信方程還是信數據」，應以驗證集或不確定性加權決定。

A purely data-driven model has large variance in data-sparse regions; the PINN's PDE-residual penalty restricts the solution to a family of functions that approximately satisfy the physics, which is equivalent to a strong prior: bias rises slightly (if the equation has model error) while variance falls greatly, so net generalization improves, especially in extrapolation and inverse problems (inferring parameters from sparse measurements). The trade-off in lambda_phys is essentially whether to trust the equation or the data, and it should be decided using a validation set or uncertainty weighting. Physics residuals act as a strong prior, trading a little bias for much lower variance in data-sparse regimes.

---

## 參考文獻 References

| Scholar 學者 | Year 年份 | Contribution 貢獻 |
|---|---|---|
| Fisher 1936 | 1936 | Linear discriminant analysis 線性判別分析 |
| Rosenblatt 1958 | 1958 | Perceptron 感知機 |
| Cover 1967 | 1967 | Nearest-neighbour analysis 最近鄰分析 |
| Hoerl 1970 | 1970 | Ridge regression 嶺迴歸 |
| Vapnik 1995 | 1995 | Statistical learning theory 統計學習理論 |
| Cortes 1995 | 1995 | Support vector networks 支持向量機 |
| Tibshirani 1996 | 1996 | Lasso 套索迴歸 |
| Freund 1997 | 1997 | AdaBoost 提升演算法 |
| Breiman 2001 | 2001 | Random forests 隨機森林 |
| Friedman 2001 | 2001 | Gradient boosting 梯度提升 |
| Bishop 2006 | 2006 | PRML 貝葉斯機器學習教科書 |
| Hastie 2009 | 2009 | Elements of Statistical Learning 統計學習要素 |

## 深度總結 Deep Insights Summary

1. **泛化為王** — Generalization is the goal: 訓練分數不是成績，
   未見數據的表現才是。
   **Generalization above all** -- Generalization is the goal: the training score is not the grade; performance on unseen data is.
2. **偏差—方差是羅盤** — Bias–variance compass:
   每個建模選擇都在此權衡上移動。
   **Bias-variance is the compass** -- Bias-variance compass: every modelling choice moves along this trade-off.
3. **損失即代價** — Loss encodes costs:
   指標與部署代價不一致，模型越準越錯。
   **Loss is cost** -- Loss encodes costs: if the metric disagrees with the deployment cost, the more accurate the model, the more wrong it is.
4. **正則化即先驗** — Regularization is a prior:
   限制自由度就是注入知識。
   **Regularization is a prior** -- Regularization is a prior: restricting degrees of freedom is injecting knowledge.
5. **驗證先於建模** — Validation first:
   洩漏與選擇偏差是離線幻覺的主因。
   **Validation before modelling** -- Validation first: leakage and selection bias are the main causes of offline illusions.

**自學建議 Study plan**
- 必讀：Hastie 2009《ESL》第 2、3、7 章；Bishop 2006 第 1、3 章。
  Essential reading: chapters 2, 3, and 7 of Hastie's 2009 ESL; chapters 1 and 3 of Bishop 2006.
- 工具：Python（scikit-learn、NumPy、Matplotlib，原文建議）。
  Tools: Python (scikit-learn, NumPy, and Matplotlib, as recommended in the original text).
- 練習：同一數據集比較 OLS、ridge、lasso、隨機森林、GBDT，
  用嵌套 CV 報告，並畫學習曲線判讀偏差或方差主導。
  Exercise: on the same dataset, compare OLS, ridge, lasso, random forests, and GBDT, report with nested CV, and draw learning curves to judge whether bias or variance dominates.
- 產出：一個含 pipeline、防洩漏切分、校準與代價閾值的完整分類專案。
  Deliverable: a complete classification project containing a pipeline, leakage-proof splitting, calibration, and a cost-based threshold.

---

## 附錄 A：數值算例 Worked Example——Ridge 收縮與有效自由度

設設計矩陣經 SVD 分解 X=UDVᵀ，奇異值 d₁≥…≥d_p。
OLS 在主成分方向上的係數為 (u_jᵀy)/d_j，小奇異值方向
（共線方向）把噪聲放大 1/d_j 倍，方差爆炸。
Ridge 把每方向乘上收縮因子 d_j²/(d_j²+λ)：
大奇異值方向幾乎不動，小奇異值方向強力壓向零，
恰好壓制方差爆炸的來源。有效自由度
df(λ)=Σ d_j²/(d_j²+λ) 介於 0 與 p 之間，隨 λ 連續變化，
這解釋了正則化為何是「軟性」的複雜度旋鈕，
也給出以 GCV（廣義交叉驗證）選 λ 的解析捷徑。
貝葉斯讀法：λ=σ²/τ²，噪聲越大或先驗越緊，收縮越強。

Suppose the design matrix is decomposed by SVD as X = UDV-transpose, with singular values d1 >= ... >= dp. The OLS coefficient in a principal-component direction is (u_j-transpose y)/d_j, and small-singular-value directions (collinear directions) amplify noise by a factor of 1/d_j, so the variance explodes. Ridge multiplies each direction by the shrinkage factor d_j-squared/(d_j-squared + lambda): large-singular-value directions are almost untouched, while small-singular-value directions are strongly pushed toward zero, suppressing exactly the source of the variance explosion. The effective degrees of freedom, df(lambda) = sum of d_j-squared/(d_j-squared + lambda), lie between 0 and p and vary continuously with lambda, which explains why regularization is a soft complexity knob and also gives an analytic shortcut for choosing lambda by GCV (generalized cross-validation). In the Bayesian reading, lambda = sigma-squared/tau-squared: the larger the noise or the tighter the prior, the stronger the shrinkage. Ridge shrinks low-singular-value directions most, exactly where OLS variance explodes; df(lambda) counts effective freedom.

## 附錄 B：實務陷阱清單 Practical Pitfalls

- **先預處理後切分**：scaler/imputer 在全數據 fit 是最常見洩漏；
  一律用 pipeline 在訓練折內 fit。
  **Preprocessing before splitting**: fitting a scaler or imputer on all the data is the most common leakage; always fit inside the training fold using a pipeline.
- **只看單一指標**：不平衡數據看 accuracy、迴歸只看 R²，
  都會掩蓋關鍵失敗模式；指標要對齊部署代價。
  **Looking at a single metric**: looking at accuracy on imbalanced data, or only at R-squared for regression, masks key failure modes; metrics must align with the deployment cost.
- **調參過度**：在驗證集上試上千組超參數，等於對驗證集過擬合；
  搜尋空間要克制，最終分數用未碰過的測試集。
  **Overtuning**: trying thousands of hyperparameter combinations on the validation set amounts to overfitting the validation set; keep the search space restrained and use an untouched test set for the final score.
- **忽略基線**：不與「猜均值/多數類/簡單線性模型」比較，
  複雜模型的增益無從判斷，M 競賽的教訓反覆如此。
  **Ignoring baselines**: without comparing against guessing the mean, the majority class, or a simple linear model, there is no way to judge a complex model's gain, a lesson from M competitions that recurs again and again.
- **特徵時點錯誤**：用部署時拿不到的未來資訊做特徵，
  離線滿分、上線崩盤；每個特徵要標註可用時點。
  **Wrong feature timing**: using future information that will not be available at deployment as a feature gives a perfect offline score and collapse in production; every feature must be labelled with when it becomes available.
- **機率未校準就定價**：排序好不等於機率準，
  涉及期望值決策前先畫校準曲線。
  **Pricing with uncalibrated probabilities**: good ranking does not mean accurate probabilities; draw a calibration curve before any decision involving expected values.
- **不監測漂移**：上線後輸入分布與標籤關係會變，
  需監測特徵分布與延遲標籤的實際表現，定期重訓。
  **Not monitoring drift**: after deployment, the input distribution and the label relationship will change; monitor the feature distribution and actual performance on delayed labels, and retrain periodically.

## 附錄 C：術語對照 Glossary

| English | 中文 | 一句話定義 |
|---|---|---|
| Overfitting | 過擬合 | 記住噪聲、泛化變差 |
| Underfitting | 欠擬合 | 模型太簡單、偏差主導 |
| Hyperparameter | 超參數 | 訓練前設定、由驗證選的參數 |
| Leakage | 數據洩漏 | 訓練時用到不該有的資訊 |
| Calibration | 校準 | 預測機率與實際頻率一致 |
| Baseline | 基線 | 最簡單的對照模型 |
| Distribution shift | 分布漂移 | 部署分布不同於訓練分布 |
| Feature engineering | 特徵工程 | 構造更具資訊量的輸入 |

## 附錄 D：與物理的連結 Links to Physics

正則化即物理的先驗約束，偏差—方差即系統與隨機誤差，
surrogate 模型代理昂貴模擬、PINN 把守恆律寫進損失——
統計學習對物理學生不是替代理論，而是理論與數據的介面：
方程給結構，數據定參數，驗證紀律保證結論可信。

Regularization is a prior constraint from physics, bias-variance is systematic versus random error, surrogate models stand in for expensive simulations, and PINNs write conservation laws into the loss -- for physics students, statistical learning is not a replacement for theory but the interface between theory and data: equations provide the structure, data determine the parameters, and validation discipline guarantees that the conclusions are trustworthy. For physicists, statistical learning is the interface between equations and data, not a replacement for theory.
