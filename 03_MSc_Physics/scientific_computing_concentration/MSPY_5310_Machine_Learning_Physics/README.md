# MSPY 5310 — Machine Learning for Physics（物理機器學習）

本章把機器學習視為一種受物理約束的推斷工具，而不是把數據丟進黑箱後等待答案的魔法。核心問題始終相同：我們擁有哪些觀測、希望預測甚麼量、哪些對稱性與守恆律必須成立，以及預測在未見過的條件下會錯多少。回歸、分類、神經網絡、圖網絡、生成模型與物理資訊學習只是回答這些問題的不同語言；若忽略數據生成過程、量測噪聲和驗證設計，再複雜的模型也可能只是在背誦實驗裝置的偶然痕跡。

This chapter treats machine learning as a physics-constrained inference tool, not as magic that turns data fed into a black box into answers. The core questions never change: what have we observed, what quantity do we want to predict, which symmetries and conservation laws must hold, and how wrong will predictions be under unseen conditions? Regression, classification, neural networks, graph networks, generative models, and physics-informed learning are different languages for answering those questions; if the data-generating process, measurement noise, and validation design are ignored, even a complex model may merely memorise accidental traces of the apparatus.

物理學家使用機器學習時，目標通常不是排行榜上的單一分數，而是可遷移的知識：一個模型應能在新的能量、幾何、材料、時間段或探測器狀態下仍然可信，並且能報告自己的不確定性。因此本章反覆區分訓練誤差、驗證誤差與真正部署誤差，區分內插與外推，也區分「擬合了數據」與「學到了機制」。這些區分看似哲學，實際上直接決定特徵工程、損失函數、數據切分與模型架構的選擇。

When physicists use machine learning, the goal is usually not a single leaderboard score but transferable knowledge: a model should remain trustworthy at new energies, geometries, materials, time periods, or detector states, and it should report its own uncertainty. This chapter therefore repeatedly distinguishes training error, validation error, and true deployment error; interpolation from extrapolation; and "fitting the data" from "learning the mechanism". These distinctions look philosophical, but they directly determine feature engineering, loss functions, data splits, and model architecture.

## 雙語關鍵概念表 Bilingual Key Concepts

| 中文概念 | English concept | 物理例子 / Physics example | 關鍵提醒 / Key caution |
|---|---|---|---|
| 監督學習 | Supervised learning | 由光譜預測溫度 | 標籤本身有量測誤差 |
| 回歸 | Regression | 預測能量、位置、通量 | 損失應配合噪聲分布 |
| 分類 | Classification | 訊號與背景判別 | 類別不平衡扭曲準確率 |
| 特徵 | Feature | 動量、角度、像素強度 | 洩漏特徵會製造假性能 |
| 標籤洩漏 | Label leakage | 用重建結果預測真值 | 部署時該資訊不存在 |
| 訓練集 | Training set | 擬合參數的事件 | 不能同時用來宣稱泛化 |
| 驗證集 | Validation set | 選擇超參數與早停 | 反覆使用會過擬合驗證集 |
| 測試集 | Test set | 最終一次性評估 | 看過後便不再是獨立測試 |
| 偏差 | Bias | 模型太簡單的系統誤差 | 與實驗系統誤差相關但不同 |
| 方差 | Variance | 換一批數據預測大幅改變 | 小樣本與高自由度放大方差 |
| 過擬合 | Overfitting | 背誦噪聲而非規律 | 訓練誤差低不代表可信 |
| 正則化 | Regularisation | 權重衰減、平滑先驗 | 本質是加入先驗偏好 |
| 似然 | Likelihood | 高斯、泊松、伯努利噪聲 | 損失函數多源自負對數似然 |
| 交叉熵 | Cross-entropy | 分類的負對數似然 | 機率校準需另外檢查 |
| 梯度下降 | Gradient descent | 沿損失地形下坡 | 學習率決定穩定與速度 |
| 反向傳播 | Backpropagation | 鏈式法則計算梯度 | 不是學習理論本身 |
| 神經網絡 | Neural network | 多層非線性函數合成 | 萬能逼近不等於易訓練 |
| 卷積網絡 | Convolutional network | 量能器影像、星系影像 | 卷積給等變性而非自動不變性 |
| 圖神經網絡 | Graph neural network | 粒子噴注、分子、晶體 | 節點與邊的定義是物理選擇 |
| 注意力 | Attention | 長程相關、集合型數據 | 成本隨序列長度平方增長 |
| 生成模型 | Generative model | 快速探測器模擬 | 似真不保證物理分布正確 |
| 變分自編碼器 | Variational autoencoder | 潛在空間壓縮與生成 | 後驗近似可能過度平滑 |
| 擴散模型 | Diffusion model | 逐步去噪生成簇射 | 採樣成本與校準需評估 |
| 正規化流 | Normalising flow | 可逆變換與精確似然 | 雅可比行列式必須可計算 |
| 物理資訊網絡 | Physics-informed network | 微分方程殘差作損失 | 權重平衡影響收斂品質 |
| 對稱性 | Symmetry | 旋轉、平移、置換 | 應先問輸出如何變換 |
| 等變性 | Equivariance | 輸入旋轉則向量輸出旋轉 | 與不變性不可混淆 |
| 不變性 | Invariance | 能量不隨座標旋轉改變 | 過早不變會丟失方向資訊 |
| 不確定性量化 | Uncertainty quantification | 誤差棒與覆蓋率 | 區間必須經驗校準 |
| 偶然不確定性 | Aleatoric uncertainty | 探測器固有噪聲 | 更多同類數據不能消除 |
| 認知不確定性 | Epistemic uncertainty | 模型未知區域 | 新數據與更好模型可降低 |
| 數據偏移 | Distribution shift | 探測器老化、能量改變 | 隨機切分常掩蓋偏移 |
| 消融研究 | Ablation study | 移除物理約束比較 | 用來歸因而非裝飾報告 |
| 符號回歸 | Symbolic regression | 從軌跡發現公式 | 簡潔性與準確性需權衡 |

上表不是詞彙背誦清單，而是一張診斷地圖。當模型表現異常時，應先定位問題屬於數據、目標、架構、優化、驗證還是不確定性，而不是立刻加深網絡。物理研究中許多失敗並非參數不足，而是標籤定義隨時間漂移、訓練與部署分布不同，或模型利用了模擬器特有的捷徑；這些問題用更大模型只會放大。

The table above is not a vocabulary list to memorise but a diagnostic map. When a model behaves strangely, first locate whether the problem lies in the data, target, architecture, optimisation, validation, or uncertainty, rather than immediately making the network deeper. Many failures in physics are not caused by too few parameters but by drifting label definitions, different training and deployment distributions, or shortcuts specific to a simulator; a larger model only amplifies such problems.

## 五個心智模型 Five Mental Models

### 心智模型 1：學習是受約束的函數逼近

機器學習的第一個心智模型，是在函數空間中尋找一個既符合數據又符合先驗的成員。參數化模型 $f_\theta$ 把候選函數限制在某個家族內，損失函數衡量與觀測的不一致，正則化或架構則表達我們偏好哪一類解。Hornik、Stinchcombe 與 White (1989) 的萬能逼近結果說明，足夠寬的單隱藏層網絡在緊緻域上可逼近連續函數；但它不保證有限數據能辨認正確函數，也不保證梯度下降能找到它。

The first mental model of machine learning is searching a function space for a member that fits both the data and our prior beliefs. A parametric model $f_\theta$ restricts candidate functions to a family, the loss measures disagreement with observations, and regularisation or architecture expresses which solutions we prefer. The universal approximation result of Hornik, Stinchcombe, and White (1989) says a sufficiently wide one-hidden-layer network can approximate continuous functions on compact domains; it does not guarantee that finite data identify the right function or that gradient descent finds it.

$$
\hat{\theta}=\arg\min_\theta \frac{1}{N}\sum_{i=1}^{N}\mathcal{L}\bigl(f_\theta(x_i),y_i\bigr)+\lambda R(\theta)
$$

因此「模型容量」不是越大越好，而是要與數據量、噪聲和目標函數的結構匹配。若真實關係近似平滑且低維，簡單模型可能以更少方差勝出；若關係包含多尺度交互作用，深層合成才顯示價值。物理知識的作用，是把搜尋空間從所有函數縮小到尊重單位、守恆、局域性或對稱性的函數，從而用更少數據排除更多錯誤解。

Model capacity is therefore not simply better when larger; it must match the amount of data, the noise, and the structure of the target function. If the true relation is smooth and low-dimensional, a simple model may win through lower variance; if it contains multiscale interactions, deep composition earns its keep. Physics knowledge shrinks the search space from all functions to those respecting units, conservation, locality, or symmetry, excluding more wrong solutions with less data.

### 心智模型 2：損失函數是噪聲模型

第二個心智模型把損失看成統計假設的編碼。高斯噪聲且方差固定時，最大似然等價於最小均方誤差；二元結果服從伯努利分布時，最大似然等價於最小交叉熵；計數數據服從泊松分布時，應使用泊松負對數似然而非硬套均方誤差。選錯損失，等於默默宣稱所有誤差同等重要且噪聲結構已知，這在異方差量測中尤其危險。

The second mental model treats the loss as an encoding of a statistical assumption. With Gaussian noise of fixed variance, maximum likelihood is equivalent to minimising mean squared error; with binary outcomes following a Bernoulli distribution, it is equivalent to minimising cross-entropy; with Poisson counts, the Poisson negative log-likelihood should be used rather than forcing squared error. Choosing the wrong loss silently declares that all errors matter equally and the noise structure is known, which is especially dangerous for heteroscedastic measurements.

物理數據常同時包含統計噪聲、系統偏移與截斷效應，所以損失設計應從量測過程出發。例如低計數區間的相對波動大，絕對平方誤差卻由高計數區間主導；若科學目標是形狀而非總率，歸一化與加權方式就會改變結論。報告模型時應說明損失對應的概率模型，否則「誤差下降」可能只是優化了錯誤的量。

Physics data often combine statistical noise, systematic offsets, and truncation effects, so loss design should start from the measurement process. Low-count bins fluctuate relatively strongly, yet absolute squared error is dominated by high-count bins; if the scientific target is shape rather than total rate, normalisation and weighting change the conclusion. Reports should state which probabilistic model a loss corresponds to, otherwise "lower error" may only mean optimising the wrong quantity.

### 心智模型 3：泛化是對未來分布的承諾

第三個心智模型強調，泛化不是模型孤立的屬性，而是模型、訓練分布與未來分布三者之間的關係。隨機切分只檢驗同一分布內的內插；若部署時能量更高、材料不同或探測器增益漂移，就需要按能量、時間、裝置或實驗批次切分。Belkin et al. (2019) 討論的雙重下降提醒我們，經典偏差—方差 U 形曲線不是全部故事，但它也不授權我們忽略分布偏移。

The third mental model stresses that generalisation is not a property of a model alone but a relation among the model, the training distribution, and the future distribution. Random splits only test interpolation within one distribution; if deployment involves higher energy, a different material, or drifting detector gain, splits should be made by energy, time, device, or experimental batch. The double descent discussed by Belkin et al. (2019) warns that the classical bias-variance U-curve is not the whole story, but it does not license ignoring distribution shift.

驗證設計因此是科學主張的一部分。若宣稱模型能發現新物理，就不能讓同一事件的近重複版本同時出現在訓練與測試中；若宣稱能外推到未見參數區，就必須整段留出該參數區。誠實的切分常使分數變差，卻使結論變強，因為它真正模擬了模型將面對的未知。

Validation design is thus part of the scientific claim. If a model is claimed to discover new physics, near-duplicates of the same event must not appear in both training and test sets; if it is claimed to extrapolate to an unseen parameter region, that whole region must be held out. Honest splits often worsen scores but strengthen conclusions, because they genuinely simulate the unknown the model will face.

### 心智模型 4：架構是把對稱性寫進計算

第四個心智模型把架構理解為歸納偏置的硬體化。卷積假設局域圖案可在不同位置重用，圖網絡假設交互作用沿邊傳播，注意力允許任意位置按內容互相查詢，置換不變集合網絡則宣稱粒子排序無物理意義。這些都不是中性的工程選擇，而是關於世界結構的假設；假設正確時樣本效率大增，錯誤時模型被迫用大量參數繞過自己的先驗。

The fourth mental model understands architecture as inductive bias made concrete. Convolution assumes local patterns can be reused at different positions, graph networks assume interactions propagate along edges, attention lets any positions query each other by content, and permutation-invariant set networks declare particle ordering physically meaningless. None of these is a neutral engineering choice; each is a hypothesis about the structure of the world. When correct, sample efficiency rises sharply; when wrong, the model must spend many parameters circumventing its own prior.

對稱性尤其需要精確語言。不變性表示輸入變換後輸出不變，例如標量能量在旋轉下不變；等變性表示輸出按相應方式變換，例如力向量隨座標系一同旋轉。把向量問題做成不變模型會丟掉方向，把標量問題只做等變又可能保留不必要的座標依賴，兩者都是物理錯誤而非僅僅是精度問題。

Symmetry especially needs precise language. Invariance means the output is unchanged when the input transforms, as scalar energy is unchanged under rotation; equivariance means the output transforms correspondingly, as a force vector rotates with the coordinate frame. Making a vector problem invariant discards direction, while making a scalar problem merely equivariant may retain unnecessary coordinate dependence; both are physics errors, not merely accuracy issues.

### 心智模型 5：預測必須附帶可校準的不確定性

第五個心智模型要求每個預測同時回答「值是多少」與「我有多確定」。偶然不確定性來自量測噪聲本身，即使模型完美也存在；認知不確定性來自知識不足，集中在數據稀疏或分布外區域。Kendall 與 Gal (2017) 區分這兩類不確定性，正是因為它們的處置方式不同：前者需要更好的儀器或更多重複量測，後者需要新數據、主動學習或更合適的模型。

The fifth mental model requires every prediction to answer both "what is the value?" and "how sure am I?" Aleatoric uncertainty comes from measurement noise itself and remains even with a perfect model; epistemic uncertainty comes from lack of knowledge and concentrates where data are sparse or out of distribution. Kendall and Gal (2017) separated these two kinds precisely because their remedies differ: the former needs better instruments or repeated measurements, the latter needs new data, active learning, or a more suitable model.

不確定性若未校準，只是裝飾性的誤差棒。聲稱的 68% 區間應在獨立數據上約有 68% 覆蓋率，分類機率為 0.8 的事件應約有八成真的屬於該類。物理決策常依賴尾部風險，例如誤報新粒子或漏掉危險狀態，因此校準曲線、覆蓋率與分布外表現應與準確率並列報告。

Uncalibrated uncertainty is merely decorative error bars. A claimed 68% interval should cover about 68% of independent data, and events assigned probability 0.8 should belong to that class about eight times in ten. Physics decisions often depend on tail risk, such as falsely claiming a new particle or missing a dangerous state, so calibration curves, coverage, and out-of-distribution behaviour should be reported alongside accuracy.

```mermaid
flowchart TD
    A[Physics question] --> B[Measurement process]
    B --> C[Data and labels]
    C --> D{Target type}
    D -->|Continuous| E[Regression]
    D -->|Discrete| F[Classification]
    D -->|Distribution| G[Generative model]
    E --> H[Validation by shift]
    F --> H
    G --> H
    H --> I[Uncertainty and calibration]
    I --> J[Scientific decision]
    J -->|New data needed| B
```

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧 1：黑箱準確性對物理可解釋性

支持黑箱深度學習的最強論證是：許多物理系統的有效規律太複雜，無法事先寫成簡潔方程，而大規模數據與靈活函數逼近能發現人類未編碼的結構。蛋白質結構預測等成功顯示，當數據覆蓋充分、評估指標明確時，模型即使內部不可讀，也能產生可實驗檢驗的輸出；科學最終檢驗的是預測，而非每個權重是否有一句人話解釋。要求所有模型可解釋，可能把研究限制在已知理論的舒適區。

The strongest argument for black-box deep learning is that effective regularities in many physical systems are too complex to write down in advance as neat equations, while large-scale data and flexible function approximation can discover structure humans have not encoded. Successes such as protein structure prediction show that, with sufficient data coverage and clear evaluation metrics, a model can produce experimentally testable outputs even if its internals are unreadable; science ultimately tests predictions, not whether every weight has a plain-language explanation. Demanding that every model be interpretable may confine research to the comfort zone of known theory.

支持物理資訊學習的最強論證是：科學數據往往昂貴、稀疏且分布會偏移，純數據模型在訓練域外沒有理由服從守恆律或邊界條件。Raissi、Perdikaris 與 Karniadakis (2019) 把微分方程殘差加入損失，使模型在少量觀測下也能受已知定律約束；可解釋性在這裏不是美學偏好，而是故障診斷與外推可信度的來源。當預測將指導昂貴實驗時，「在測試集上準」不足以替代「為何可信」。

The strongest argument for physics-informed learning is that scientific data are often expensive, sparse, and subject to distribution shift, so a purely data-driven model has no reason to obey conservation laws or boundary conditions outside the training domain. Raissi, Perdikaris, and Karniadakis (2019) added differential-equation residuals to the loss so that models remain constrained by known laws even with few observations; interpretability here is not an aesthetic preference but a source of fault diagnosis and extrapolation credibility. When predictions guide costly experiments, "accurate on the test set" cannot replace "why should this be trusted?"

這場分歧的成熟立場不是二選一，而是按風險分配約束。數據豐富且部署分布穩定時，黑箱模型可作為強基準；需要外推、逆問題或安全決策時，物理約束、對稱性與不確定性應成為硬性要求。最有說服力的研究會同時報告兩者，並用消融實驗顯示約束究竟改善了外推、數據效率還是僅僅降低了訓練域內的分數。

The mature position in this disagreement is not either-or but allocating constraints according to risk. When data are abundant and the deployment distribution is stable, black-box models make strong baselines; when extrapolation, inverse problems, or safety decisions are involved, physical constraints, symmetry, and uncertainty should be hard requirements. The most persuasive studies report both and use ablations to show whether constraints improved extrapolation, data efficiency, or merely lowered in-domain scores.

### 根本分歧 2：符號公式對神經表示

支持符號回歸的最強論證是：物理定律的價值在於可遷移、可微分、可與其他理論組合的公式，而不僅是插值器。Schmidt 與 Lipson (2009) 從實驗數據中蒸餾出守恆律，Udrescu 與 Tegmark (2020) 則展示結合對稱性與可分離性的符號搜尋能重新發現已知方程。一個簡潔公式能被證偽、能指出變量關係，也能在訓練範圍外給出有意義的外推，這些都是權重矩陣難以提供的。

The strongest argument for symbolic regression is that the value of a physical law lies in a transferable, differentiable formula that composes with other theory, not merely in an interpolator. Schmidt and Lipson (2009) distilled conservation laws from experimental data, and Udrescu and Tegmark (2020) showed that symbolic search combined with symmetry and separability can rediscover known equations. A compact formula can be falsified, reveals relations among variables, and extrapolates meaningfully beyond the training range, none of which a weight matrix readily provides.

支持神經表示的最強論證是：真實系統常含多體交互、湍流、無序與量測鏈效應，其有效映射未必有短公式；強行符號化會把噪聲擬合成看似優美的假定律。神經網絡能表示高維、非光滑與條件依賴的映射，並可作為模擬器的快速代理。符號搜尋的組合空間隨變量與運算符迅速爆炸，在高維問題中，神經模型的計算可擴展性往往更現實。

The strongest argument for neural representations is that real systems often contain many-body interactions, turbulence, disorder, and measurement-chain effects whose effective maps may have no short formula; forcing symbolisation can fit noise into a deceptively elegant false law. Neural networks represent high-dimensional, non-smooth, conditionally dependent maps and serve as fast surrogates for simulators. The combinatorial space of symbolic search explodes with variables and operators, so for high-dimensional problems the computational scalability of neural models is often more realistic.

兩者可互相餵養：神經模型先壓縮高維數據、指出重要變量與潛在座標，符號方法再在低維空間搜尋公式；反之，符號候選可作為神經模型的特徵或殘差基底。判斷標準不應是形式偏好，而是公式在獨立條件、參數變化與噪聲擾動下是否仍成立。簡潔但錯誤的公式比誠實的黑箱更危險，因為它借用了定律的權威。

The two can feed each other: neural models first compress high-dimensional data and identify important variables and latent coordinates, then symbolic methods search for formulas in the low-dimensional space; conversely, symbolic candidates can serve as features or residual bases for neural models. The criterion should not be formal preference but whether a formula survives independent conditions, parameter changes, and noise perturbations. A compact but wrong formula is more dangerous than an honest black box because it borrows the authority of a law.

### 根本分歧 3：貝葉斯不確定性對點估計效率

支持貝葉斯深度學習的最強論證是：物理推斷本質上是概率性的，單一權重向量把多種同樣符合數據的解釋壓成一個答案，系統性低估未知。後驗分布能傳播參數不確定性到預測，支持主動學習選擇最有資訊的下一個實驗，也能在分布外提高不確定性。MacKay (1992) 早已指出，貝葉斯框架自然處理模型複雜度與正則化，而非靠任意早停。

The strongest argument for Bayesian deep learning is that physical inference is inherently probabilistic, and a single weight vector compresses many explanations that fit the data equally well into one answer, systematically understating the unknown. A posterior distribution propagates parameter uncertainty into predictions, supports active learning that chooses the most informative next experiment, and raises uncertainty out of distribution. MacKay (1992) pointed out early that the Bayesian framework handles model complexity and regularisation naturally rather than through arbitrary early stopping.

支持點估計的最強論證是：精確貝葉斯推斷在大型網絡中不可行，近似後驗可能給出虛假的安全感，且計算成本會擠壓數據收集與模型迭代。實務上，良好驗證的點估計配合深度集成、校準與分布外檢測，常以低得多的成本取得接近的決策品質。若不確定性不改變任何行動，為它付出十倍計算並非科學嚴謹，而是資源錯配。

The strongest argument for point estimates is that exact Bayesian inference is infeasible in large networks, approximate posteriors can give false reassurance, and computational cost crowds out data collection and model iteration. In practice, a well-validated point estimate combined with deep ensembles, calibration, and out-of-distribution detection often achieves similar decision quality at far lower cost. If uncertainty changes no action, paying ten times the compute for it is not scientific rigour but misallocation of resources.

因此問題不是「貝葉斯是否正確」，而是「哪種不確定性近似在目標決策上校準得最好」。研究應比較後驗近似、集成與共形方法在覆蓋率、區間寬度與偏移下的表現，並把計算成本列入結果。物理學不缺誤差棒的圖形，缺的是能被獨立數據驗證的誤差棒。

The question is therefore not "is Bayes correct?" but "which uncertainty approximation is best calibrated for the target decision?" Studies should compare posterior approximations, ensembles, and conformal methods on coverage, interval width, and behaviour under shift, with computational cost included in the results. Physics does not lack pictures of error bars; it lacks error bars validated on independent data.

```mermaid
graph LR
    A[Scientific goal] --> B{Data regime}
    B -->|Abundant and stable| C[Flexible black box]
    B -->|Sparse or shifting| D[Physics constraints]
    B -->|Law discovery| E[Symbolic search]
    B -->|Decision under risk| F[Calibrated uncertainty]
    C --> G[Independent validation]
    D --> G
    E --> G
    F --> G
```

## 十個深度問題 Ten Deep Questions

1. 萬能逼近定理保證了甚麼，又沒有保證甚麼？為何「存在網絡」與「能從有限噪聲數據學到」是兩回事？ / What does the universal approximation theorem guarantee and not guarantee, and why are "a network exists" and "it can be learned from finite noisy data" different claims?
2. 如何從量測噪聲推導回歸與分類損失？高斯、伯努利與泊松假設分別在何時失效？ / How are regression and classification losses derived from measurement noise, and when do Gaussian, Bernoulli, and Poisson assumptions each fail?
3. 隨機切分在哪些物理場景中系統性高估泛化？應改用何種分組或時間切分？ / In which physics settings do random splits systematically overestimate generalisation, and what grouped or temporal splits should replace them?
4. 卷積的等變性與不變性有何差別？池化在何時幫助物理判別，又在何時毀掉位置資訊？ / How do convolutional equivariance and invariance differ, and when does pooling help physical discrimination versus destroy positional information?
5. 圖的節點、邊與邊特徵應如何由物理交互定義？全連接圖與稀疏圖各引入甚麼偏差？ / How should graph nodes, edges, and edge features be defined from physical interactions, and what biases do fully connected versus sparse graphs introduce?
6. 何時應要求旋轉等變，何時只需旋轉不變？請以能量、力與應力張量為例說明。 / When should rotation equivariance be required and when is invariance enough, using energy, force, and stress tensors as examples?
7. 物理資訊損失中各項權重如何選擇？殘差小是否保證解正確，邊界與初值條件扮演甚麼角色？ / How should weights in a physics-informed loss be chosen, does a small residual guarantee a correct solution, and what roles do boundary and initial conditions play?
8. 生成模型如何驗證才不只是「看起來像」？似然、矩、相關函數與下游任務各檢驗甚麼？ / How should generative models be validated beyond "looking right", and what do likelihoods, moments, correlation functions, and downstream tasks each test?
9. 偶然與認知不確定性如何分離與校準？分布偏移下哪一類先失效？ / How are aleatoric and epistemic uncertainty separated and calibrated, and which fails first under distribution shift?
10. 若模型在模擬數據上表現優異卻在真實數據上失敗，如何診斷是模擬差距、標籤偏移還是捷徑學習？ / If a model excels on simulated data but fails on real data, how do we diagnose simulation gap, label shift, or shortcut learning?

以上問題的共同點，是它們都不能靠增加層數自動回答。每題都要求把數學對象連回量測過程與科學主張：逼近定理談存在性，損失談噪聲，切分談未來分布，對稱性談變換律，生成驗證談分布的哪些側面被檢驗。能逐題寫出假設與反例，才算真正掌握本章，而非只會呼叫函式庫。

The common thread in these questions is that none is answered automatically by adding layers. Each requires connecting a mathematical object back to the measurement process and the scientific claim: approximation theorems concern existence, losses concern noise, splits concern the future distribution, symmetry concerns transformation laws, and generative validation concerns which aspects of a distribution are tested. Being able to state assumptions and counterexamples question by question is what mastery of this chapter means, rather than merely calling a library.

## Deep Dive 1：回歸、分類與似然

回歸與分類表面上是兩種任務，統計上卻是同一件事：估計條件分布 $p(y\mid x)$，再依決策需要取其均值、中位數或類別機率。只預測點值會丟掉分布形狀，例如雙峰後驗的均值可能落在兩個物理上都不可能的狀態之間。成熟的建模先問需要哪個分布摘要，再選擇損失，而不是先選演算法再找理由。

Regression and classification look like two tasks but statistically are the same thing: estimating the conditional distribution $p(y\mid x)$, then taking its mean, median, or class probabilities as the decision requires. Predicting only a point value discards distributional shape; for example, the mean of a bimodal posterior may fall between two physically impossible states. Mature modelling first asks which distributional summary is needed, then chooses the loss, rather than choosing an algorithm first and inventing reasons afterwards.

$$
-\log p(y\mid x)=\frac{(y-\mu(x))^2}{2\sigma^2}+\log\sigma+\text{const}\quad\text{(Gaussian)},\qquad
-\log p(y\mid x)=-\bigl[y\log p(x)+(1-y)\log(1-p(x))\bigr]\quad\text{(Bernoulli)}
$$

分類指標必須與決策成本對齊。尋找稀有訊號時，準確率可被大量背景灌水，精確率、召回率與假陽性率才反映取捨；Neyman 與 Pearson (1933) 的似然比思想提醒我們，在固定假陽性率下，最優判別量與似然比單調相關。實務上應報告工作點而非只報告曲線下面積，因為實驗真正運行在某個閾值上，誤報與漏檢的代價並不對稱。

Classification metrics must align with decision costs. When searching for a rare signal, accuracy can be inflated by abundant background, while precision, recall, and false-positive rate reflect the trade-off; the likelihood-ratio idea of Neyman and Pearson (1933) reminds us that at fixed false-positive rate the optimal discriminant is monotone in the likelihood ratio. In practice the operating point should be reported, not only the area under a curve, because an experiment truly runs at one threshold and the costs of false alarms and misses are asymmetric.

特徵縮放與單位處理也是物理判斷。把能量、角度與計數直接混入距離型模型，等於宣稱一單位能量等於一單位角度；標準化用數據尺度取代單位，卻可能掩蓋已知量級。更穩健的做法是使用無量綱組合、對數變換處理跨數量級變量，並記錄每個特徵的物理來源與可用時點，防止未來資訊洩漏進訓練。

Feature scaling and units are also physical judgements. Mixing energy, angle, and counts directly into a distance-based model declares one unit of energy equal to one unit of angle; standardisation replaces units with data scales but may hide known magnitudes. A more robust approach uses dimensionless combinations, logarithmic transforms for variables spanning orders of magnitude, and records each feature's physical origin and the time at which it becomes available, preventing future information from leaking into training.

```mermaid
sequenceDiagram
    participant D as Data
    participant M as Model
    participant V as Validation
    participant P as Physicist
    D->>M: Train split only
    M->>V: Predictions on held-out groups
    V->>P: Metrics, calibration, failures
    P->>D: Revise features or collect data
    Note over V,P: Test set stays locked
```

## Deep Dive 2：神經網絡、卷積與注意力

多層感知機把仿射變換與非線性激活交替合成，深度的價值在於重用中間表示：早期層形成局域對比，中層組合成形狀或軌跡，後層再映射到物理量。He et al. (2016) 的殘差連接讓每層學習修正量而非完整映射，並提供恆等梯度路徑，使很深的網絡可訓練；這與數值積分中逐步修正近似解的精神相通，但不能因此把網絡誤認為微分方程求解器。

A multilayer perceptron alternates affine transformations with nonlinear activations, and depth is valuable because intermediate representations are reused: early layers form local contrasts, middle layers compose shapes or tracks, and later layers map to physical quantities. The residual connections of He et al. (2016) let each layer learn a correction rather than a full mapping and provide an identity gradient path, making very deep networks trainable; this resonates with stepwise correction in numerical integration, but does not make a network a differential-equation solver.

$$
h^{(l+1)}=h^{(l)}+F_l\bigl(h^{(l)}\bigr),\qquad
\frac{\partial \mathcal{L}}{\partial h^{(l)}}=\frac{\partial \mathcal{L}}{\partial h^{(L)}}\prod_{k=l}^{L-1}\Bigl(I+\frac{\partial F_k}{\partial h^{(k)}}\Bigr)
$$

卷積把局域性與平移等變寫入架構，適合量能器影像、顯微圖像與場分布；但物理場常有方向性、非均勻解析度或全局守恆，普通卷積未必足夠。Vaswani et al. (2017) 的注意力機制以查詢—鍵相似度動態加權值向量，擅長長程與集合型關係，代價是序列長度的平方成本。架構選擇應由相關結構決定：局域重複圖案用卷積，任意成對關係用注意力，固定交互拓撲用圖網絡。

Convolution writes locality and translation equivariance into the architecture, suiting calorimeter images, microscopy, and field distributions; but physical fields often have directionality, non-uniform resolution, or global conservation that plain convolution may not capture. The attention mechanism of Vaswani et al. (2017) dynamically weights value vectors by query-key similarity, excelling at long-range and set-like relations at quadratic cost in sequence length. Architecture should follow correlation structure: convolution for local repeated patterns, attention for arbitrary pairwise relations, and graph networks for fixed interaction topology.

優化不是免費的。學習率過大造成發散，過小使模型停在差的盆地；批次大小改變梯度噪聲，權重衰減與早停共同定義有效先驗。報告結果時應給出種子變異與超參數搜尋範圍，否則單次幸運運行會被誤認為架構優勢。物理學對隨機誤差的敏感，應同樣應用於機器學習實驗本身。

Optimisation is not free. Too large a learning rate diverges, too small leaves the model in a poor basin; batch size changes gradient noise, and weight decay with early stopping jointly define the effective prior. Results should report seed variation and hyperparameter search ranges, otherwise one lucky run is mistaken for an architectural advantage. The sensitivity physics shows toward random error should apply equally to machine-learning experiments themselves.

## Deep Dive 3：圖神經網絡與等變性

許多物理數據天然是圖：分子中原子由鍵連接，晶體中格點有鄰居關係，粒子事件中徑跡與簇射彼此關聯，探測器通道構成幾何鄰接。圖神經網絡以訊息傳遞更新節點表示，每輪讓節點聚合鄰居資訊；Gilmer et al. (2017) 的訊息傳遞框架統一了多種分子模型。關鍵物理選擇在建圖本身：邊代表鍵、距離鄰近、因果關聯還是量測相關，會完全改變模型能學到的關係。

Much physics data is naturally a graph: atoms in molecules are joined by bonds, lattice sites have neighbour relations, tracks and showers in particle events are interrelated, and detector channels form geometric adjacency. Graph neural networks update node representations by message passing, each round aggregating neighbour information; the message-passing framework of Gilmer et al. (2017) unified many molecular models. The key physical choice is graph construction itself: whether edges represent bonds, spatial proximity, causal relations, or measurement correlations completely changes what relations the model can learn.

$$
h_i^{(l+1)}=\phi\Bigl(h_i^{(l)},\;\bigoplus_{j\in\mathcal{N}(i)}\psi\bigl(h_i^{(l)},h_j^{(l)},e_{ij}\bigr)\Bigr)
$$

聚合運算子 $\bigoplus$ 必須與物理量性質匹配。求和保留多重性，適合總能量或總電荷；取平均對節點數穩健，卻可能抹掉強度資訊；取最大值突出最顯著鄰居，卻對異常值敏感。層數決定資訊傳播半徑，太少看不到長程效應，太多則節點表示趨同而過度平滑，這與擴散過程的長時間行為頗為相似。

The aggregation operator $\bigoplus$ must match the nature of the physical quantity. Summation preserves multiplicity, suiting total energy or charge; averaging is robust to node count but may erase intensity information; maximisation highlights the most salient neighbour but is sensitive to outliers. The number of layers sets the information-propagation radius: too few misses long-range effects, too many makes node representations converge through over-smoothing, much like the long-time behaviour of diffusion.

等變圖網絡進一步把幾何變換寫入訊息：標量特徵只依賴距離等不變量，向量特徵則按相對方向更新，從而保證旋轉輸入時力等向量輸出同步旋轉。這種硬約束比數據增強更節省樣本，因為模型不必從例子中猜測對稱性；但若系統本身有外場打破對稱性，強行等變反而錯誤。先寫下系統的對稱群與外場，再選架構，是本節最重要的習慣。

Equivariant graph networks go further by writing geometric transformation into messages: scalar features depend only on invariants such as distances, while vector features update along relative directions, guaranteeing that vector outputs such as forces rotate with rotated inputs. Such hard constraints save more samples than data augmentation because the model need not guess the symmetry from examples; but if an external field breaks the symmetry, forcing equivariance is wrong. Writing down the system's symmetry group and external fields before choosing an architecture is this section's most important habit.

```mermaid
graph TD
    A[Atoms or particles] --> B[Nodes with features]
    B --> C[Edges from physics]
    C --> D[Message passing rounds]
    D --> E{Readout}
    E -->|Sum| F[Total energy or charge]
    E -->|Per node| G[Forces or labels]
    E -->|Attention pool| H[Event classification]
    F --> I[Check symmetry and units]
    G --> I
    H --> I
```

## Deep Dive 4：生成模型與快速模擬

生成模型學習分布 $p(x)$ 或條件分布 $p(x\mid c)$，因此能採樣新事件、補全缺失量測、估計異常程度，並作為昂貴模擬的快速代理。變分自編碼器以潛在變量壓縮數據，Kingma 與 Welling (2014) 用重參數化使隨機採樣可微；正規化流以可逆變換給出精確似然；擴散模型則學習逐步去噪，Ho、Jain 與 Abbeel (2020) 展示其生成品質。不同家族的取捨在於似然可得性、採樣速度與潛在空間可解釋性。

Generative models learn a distribution $p(x)$ or conditional distribution $p(x\mid c)$, so they can sample new events, complete missing measurements, score anomalies, and act as fast surrogates for expensive simulation. Variational autoencoders compress data through latent variables, with Kingma and Welling (2014) using reparameterisation to make sampling differentiable; normalising flows give exact likelihoods through invertible transforms; diffusion models learn stepwise denoising, with Ho, Jain, and Abbeel (2020) demonstrating their generation quality. The trade-offs among families concern likelihood availability, sampling speed, and latent-space interpretability.

$$
\mathcal{L}_{\text{ELBO}}=\mathbb{E}_{q_\phi(z\mid x)}\bigl[\log p_\theta(x\mid z)\bigr]-D_{\mathrm{KL}}\bigl(q_\phi(z\mid x)\,\|\,p(z)\bigr),\qquad
\log p(x)=\log p\bigl(f(x)\bigr)+\log\Bigl|\det\frac{\partial f}{\partial x}\Bigr|
$$

快速模擬的驗證必須超越視覺相似。探測器簇射生成器應比較能量響應、簇射形狀矩、通道相關性、稀有尾部與下游重建效率，並在未見入射能量與角度下測試。生成模型會繼承訓練模擬器的偏差，若模擬與真實探測器本來就有差距，生成速度再快也只是更快地複製錯誤；因此需要真實數據的校準集與不確定性傳播。

Validation of fast simulation must go beyond visual similarity. A detector-shower generator should compare energy response, shower-shape moments, channel correlations, rare tails, and downstream reconstruction efficiency, tested at unseen incident energies and angles. Generative models inherit the biases of their training simulator; if simulation already differs from the real detector, faster generation only replicates the error faster, so a real-data calibration set and uncertainty propagation are required.

生成模型也可用於似然不可得的推斷：模擬器給出參數到數據的正向過程，神經網絡學習其逆映射或似然比。這類模擬型推斷把物理模擬與統計學習結合，強項是能處理複雜量測鏈，弱項是結論依賴模擬器保真度。報告時應做參數恢復測試與覆蓋率檢查，證明在已知真值的合成實驗中，推斷區間頻率正確。

Generative models also serve inference when likelihoods are unavailable: a simulator provides the forward process from parameters to data, and a neural network learns its inverse map or likelihood ratio. Such simulation-based inference combines physical simulation with statistical learning; its strength is handling complex measurement chains, its weakness is dependence on simulator fidelity. Reports should include parameter-recovery tests and coverage checks showing that, in synthetic experiments with known truth, inference intervals have correct frequency properties.

```mermaid
flowchart LR
    A[Condition: energy and angle] --> B[Latent noise]
    B --> C{Generative family}
    C -->|VAE| D[Decode latent code]
    C -->|Flow| E[Invertible transform]
    C -->|Diffusion| F[Iterative denoising]
    D --> G[Synthetic event]
    E --> G
    F --> G
    G --> H[Moments and correlations]
    H --> I[Downstream reconstruction]
    I --> J[Compare with real calibration]
```

## Deep Dive 5：物理資訊學習、驗證與部署

物理資訊神經網絡把微分方程殘差、邊界條件與觀測數據同時放入損失，自動微分提供解析導數而無需有限差分網格。它的優勢在逆問題與稀疏數據：未知參數與場分布一起被推斷，定律本身充當正則化。困難在於多目標損失的尺度平衡、剛性方程的優化地形，以及殘差小但解仍錯誤的可能；因此需要獨立的守恆量檢查與網格型求解器對照。

Physics-informed neural networks place differential-equation residuals, boundary conditions, and observations in one loss, with automatic differentiation supplying analytic derivatives without a finite-difference grid. Their strength lies in inverse problems and sparse data: unknown parameters and field distributions are inferred together, with the law itself acting as regularisation. Difficulties include balancing multi-objective loss scales, optimisation landscapes for stiff equations, and the possibility of small residuals with a still-wrong solution; independent conservation checks and comparison with grid-based solvers are therefore needed.

$$
\mathcal{L}=\mathcal{L}_{\text{data}}+\lambda_{\text{pde}}\,\frac{1}{N_c}\sum_{j=1}^{N_c}\bigl|\mathcal{N}[u_\theta](x_j,t_j)\bigr|^2+\lambda_{\text{bc}}\mathcal{L}_{\text{bc}}+\lambda_{\text{ic}}\mathcal{L}_{\text{ic}}
$$

驗證應模擬部署而非方便。時間序列用未來時段測試，材料模型留出整個成分家族，探測器模型按運行期切分，並主動加入增益漂移、缺失通道與噪聲放大等壓力測試。交叉驗證估計的是同一分布內的變異，不能替代分布偏移測試；兩者回答不同問題，報告中應分開呈現。

Validation should simulate deployment, not convenience. Time series are tested on future periods, materials models hold out whole composition families, detector models split by running period, and stress tests deliberately add gain drift, missing channels, and amplified noise. Cross-validation estimates variation within one distribution and cannot replace distribution-shift tests; the two answer different questions and should be presented separately in reports.

部署後的工作包括監控輸入分布、預測校準與失敗案例，並預先定義何時回退到保守模型或人工審查。模型版本、訓練數據快照、隨機種子與超參數應可追溯，否則結果無法重現。把機器學習當作實驗儀器管理——校準、維護、記錄與退役標準——是物理學家最能貢獻給這個領域的習慣。

Post-deployment work includes monitoring input distributions, prediction calibration, and failure cases, with predefined rules for falling back to a conservative model or human review. Model versions, training-data snapshots, random seeds, and hyperparameters should be traceable, or results cannot be reproduced. Managing machine learning like an experimental instrument — with calibration, maintenance, records, and retirement criteria — is the habit physicists can most distinctively contribute to this field.

```mermaid
stateDiagram-v2
    [*] --> Training
    Training --> Validation: grouped split
    Validation --> StressTest: shift and noise
    StressTest --> Deployment: passes criteria
    StressTest --> Training: fails, revise
    Deployment --> Monitoring: live inputs
    Monitoring --> Deployment: calibrated
    Monitoring --> Fallback: drift detected
    Fallback --> Training: new data collected
```

## 詳解 1：線性回歸的最小二乘計算

給定三個量測點 $(x,y)=(1,2),(2,4),(3,5)$，先計算均值 $\bar{x}=2$ 與 $\bar{y}=11/3\approx3.667$。斜率分子為 $(-1)(-1.667)+0(0.333)+(1)(1.333)=3.000$，分母為 $(-1)^2+0^2+1^2=2$，故斜率 $a=1.5$，截距 $b=3.667-1.5\times2=0.667$。三個預測依次為 $2.167$、$3.667$、$5.167$，殘差為 $-0.167$、$0.333$、$-0.167$，均方誤差為 $(0.0278+0.1111+0.0278)/3\approx0.0556$，均方根誤差約 $0.236$。

Given three measurements $(x,y)=(1,2),(2,4),(3,5)$, first compute the means $\bar{x}=2$ and $\bar{y}=11/3\approx3.667$. The slope numerator is $(-1)(-1.667)+0(0.333)+(1)(1.333)=3.000$ and the denominator is $(-1)^2+0^2+1^2=2$, so the slope is $a=1.5$ and the intercept is $b=3.667-1.5\times2=0.667$. The three predictions are $2.167$, $3.667$, and $5.167$, the residuals are $-0.167$, $0.333$, and $-0.167$, the mean squared error is $(0.0278+0.1111+0.0278)/3\approx0.0556$, and the root mean squared error is about $0.236$.

這個小計算揭示回歸的物理含義：斜率是靈敏度，截距是零點偏移，殘差則應與已知量測噪聲比較。若儀器噪聲標準差本來就是 $0.25$，上述殘差完全合理，追求更低訓練誤差只會擬合噪聲；若噪聲只有 $0.05$，殘差模式提示模型缺少曲率項。誤差數字必須放在噪聲預算中解讀，這是物理回歸與純曲線擬合的差別。

This small calculation reveals the physical meaning of regression: the slope is sensitivity, the intercept is zero offset, and residuals should be compared with known measurement noise. If instrument noise already has standard deviation $0.25$, these residuals are entirely reasonable and chasing lower training error only fits noise; if noise is only $0.05$, the residual pattern suggests a missing curvature term. Error numbers must be interpreted within a noise budget, which is what distinguishes physical regression from pure curve fitting.

## 詳解 2：邏輯回歸與交叉熵計算

設分類器輸出對數勝率 $z=1.2$，則訊號機率 $p=1/(1+e^{-1.2})\approx0.7686$。若真實標籤 $y=1$，交叉熵損失為 $-\ln0.7686\approx0.263$；若 $y=0$，損失為 $-\ln(1-0.7686)=-\ln0.2314\approx1.464$。同一個自信預測在答對時只受輕罰，答錯時受重罰，這正是對數損失鼓勵誠實機率的機制：把機率推向極端必須付出被證偽時的代價。

Suppose a classifier outputs log-odds $z=1.2$, so the signal probability is $p=1/(1+e^{-1.2})\approx0.7686$. If the true label is $y=1$, the cross-entropy loss is $-\ln0.7686\approx0.263$; if $y=0$, the loss is $-\ln(1-0.7686)=-\ln0.2314\approx1.464$. The same confident prediction is penalised lightly when right and heavily when wrong, which is exactly how log loss encourages honest probabilities: pushing probabilities to extremes must carry a cost when falsified.

再看混淆矩陣：真陽性 $80$、假陽性 $20$、假陰性 $10$、真陰性 $90$。精確率為 $80/(80+20)=0.800$，召回率為 $80/(80+10)\approx0.889$，$F_1$ 為 $2(0.800)(0.889)/(0.800+0.889)\approx0.842$，準確率為 $(80+90)/200=0.850$。四個數字描述同一模型的不同側面；若假陽性會觸發昂貴跟進觀測，工作點應向高精確率移動，即使準確率下降。

Now consider a confusion matrix with true positives $80$, false positives $20$, false negatives $10$, and true negatives $90$. Precision is $80/(80+20)=0.800$, recall is $80/(80+10)\approx0.889$, the $F_1$ score is $2(0.800)(0.889)/(0.800+0.889)\approx0.842$, and accuracy is $(80+90)/200=0.850$. Four numbers describe different facets of one model; if false positives trigger costly follow-up observations, the operating point should move toward higher precision even if accuracy falls.

## 詳解 3：偏差—方差分解的數值例子

設某點的真值函數值為 $f(x)$，模型在不同訓練集上的平均預測偏離真值 $0.3$，即偏差平方為 $0.09$；預測圍繞其均值的方差為 $0.04$；量測噪聲方差為 $0.09$。期望均方誤差為三者之和 $0.09+0.04+0.09=0.22$，均方根誤差約 $0.469$。即使把模型方差完全消除，誤差下限仍由偏差與噪聲決定，約 $\sqrt{0.18}\approx0.424$。

Suppose the true function value at some point is $f(x)$, the model's average prediction over training sets deviates from truth by $0.3$ so squared bias is $0.09$, prediction variance around its mean is $0.04$, and measurement-noise variance is $0.09$. Expected mean squared error is the sum $0.09+0.04+0.09=0.22$, with root mean squared error about $0.469$. Even eliminating model variance entirely leaves an error floor set by bias and noise, about $\sqrt{0.18}\approx0.424$.

這個分解指導資源分配：偏差主導時需要更靈活的模型或更好特徵，方差主導時需要更多數據、正則化或集成，噪聲主導時需要改進儀器而非演算法。把三者混為一談會導致錯誤投資，例如用更深網絡對抗量測噪聲。雙重下降現象修正了曲線形狀，但「先診斷誤差來源」的原則不變。

This decomposition guides resource allocation: bias dominance calls for a more flexible model or better features, variance dominance calls for more data, regularisation, or ensembling, and noise dominance calls for better instruments rather than algorithms. Confusing the three leads to wrong investments, such as fighting measurement noise with a deeper network. Double descent revises the curve's shape, but the principle of diagnosing the error source first remains.

$$
\mathbb{E}\bigl[(y-\hat{f}(x))^2\bigr]=\bigl(\mathbb{E}\hat{f}(x)-f(x)\bigr)^2+\mathrm{Var}\bigl(\hat{f}(x)\bigr)+\sigma^2
$$

## 詳解 4：多層感知機參數與卷積輸出尺寸

一個輸入維度 $10$、隱藏層 $64$ 與 $32$、輸出 $3$ 的多層感知機，參數數為 $(10\times64+64)+(64\times32+32)+(32\times3+3)=704+2080+99=2883$。參數數本身不決定泛化，但它提醒我們：若訓練樣本只有數百個，模型自由度已遠超數據約束，必須靠正則化、早停或物理特徵壓縮來控制有效複雜度。

A multilayer perceptron with input dimension $10$, hidden layers $64$ and $32$, and output $3$ has $(10\times64+64)+(64\times32+32)+(32\times3+3)=704+2080+99=2883$ parameters. Parameter count alone does not determine generalisation, but it is a warning: with only a few hundred training samples, model freedom far exceeds data constraints, so regularisation, early stopping, or physics-based feature compression must control effective complexity.

卷積層方面，輸入邊長 $64$、核大小 $5$、填充 $2$、步幅 $2$ 時，輸出邊長為 $\lfloor(64+4-5)/2\rfloor+1=32$。若輸入通道 $3$、輸出通道 $16$，參數數為 $3\times5\times5\times16+16=1216$。權重共享使參數不隨影像尺寸增長，這正是卷積樣本效率的來源；但感受野隨層數與步幅增長，設計時應核對它是否覆蓋物理上相關的尺度。

For a convolutional layer with input size $64$, kernel size $5$, padding $2$, and stride $2$, the output size is $\lfloor(64+4-5)/2\rfloor+1=32$. With $3$ input channels and $16$ output channels, the parameter count is $3\times5\times5\times16+16=1216$. Weight sharing keeps parameters from growing with image size, which is the source of convolutional sample efficiency; but the receptive field grows with depth and stride, so design should check whether it covers the physically relevant scale.

## 詳解 5：圖網絡訊息傳遞的手算例子

考慮三個節點的一維特徵 $h_1=1$、$h_2=2$、$h_3=4$，邊為 $1\!-\!2$ 與 $2\!-\!3$。用鄰居平均更新且保留自身一半權重，即 $h_i' = 0.5h_i + 0.5\,\mathrm{mean}_{j\in\mathcal{N}(i)} h_j$。則 $h_1'=0.5(1)+0.5(2)=1.5$，$h_2'=0.5(2)+0.5\times(1+4)/2=2.25$，$h_3'=0.5(4)+0.5(2)=3.0$。一輪後極端值被鄰居拉近，資訊沿邊傳播一步。

Consider three nodes with one-dimensional features $h_1=1$, $h_2=2$, and $h_3=4$, with edges $1\!-\!2$ and $2\!-\!3$. Update by neighbour averaging while retaining half of each node's own value: $h_i' = 0.5h_i + 0.5\,\mathrm{mean}_{j\in\mathcal{N}(i)} h_j$. Then $h_1'=0.5(1)+0.5(2)=1.5$, $h_2'=0.5(2)+0.5\times(1+4)/2=2.25$, and $h_3'=0.5(4)+0.5(2)=3.0$. After one round, extreme values are pulled toward neighbours and information propagates one step along edges.

若重複許多輪，三個值將趨向共同平均，這就是過度平滑的直觀圖像。真實圖網絡用可學習訊息函數、邊特徵與殘差連接對抗它，但手算例子說明了基本張力：傳播太少則看不到遠處交互，傳播太多則節點失去身份。層數選擇因此應與物理交互程距對照，而非盲目加深。

Repeating many rounds drives the three values toward a common average, which is the intuitive picture of over-smoothing. Real graph networks counter it with learnable message functions, edge features, and residual connections, but the hand calculation shows the basic tension: too little propagation misses distant interactions, too much makes nodes lose their identity. Depth should therefore be matched to the physical interaction range rather than increased blindly.

```mermaid
graph LR
    N1[Node 1: h=1] --- N2[Node 2: h=2]
    N2 --- N3[Node 3: h=4]
    N1 --> U1[Updated 1.5]
    N2 --> U2[Updated 2.25]
    N3 --> U3[Updated 3.0]
```

## 詳解 6：注意力權重的縮放計算

自注意力先算查詢與鍵的內積，再除以 $\sqrt{d_k}$ 以控制方差。若 $d_k=64$，縮放因子為 $8$；兩個原始分數 $16$ 與 $8$ 縮放後成為 $2$ 與 $1$。Softmax 權重為 $e^2/(e^2+e^1)\approx0.731$ 與 $e^1/(e^2+e^1)\approx0.269$。若對應值向量為 $v_1=(1,0)$ 與 $v_2=(0,1)$，輸出為 $0.731v_1+0.269v_2=(0.731,0.269)$，即模型把約七成注意力放在第一個位置。

Self-attention first computes query-key inner products, then divides by $\sqrt{d_k}$ to control variance. If $d_k=64$, the scaling factor is $8$; two raw scores $16$ and $8$ become $2$ and $1$ after scaling. The softmax weights are $e^2/(e^2+e^1)\approx0.731$ and $e^1/(e^2+e^1)\approx0.269$. If the corresponding value vectors are $v_1=(1,0)$ and $v_2=(0,1)$, the output is $0.731v_1+0.269v_2=(0.731,0.269)$, meaning the model places about seventy percent of its attention on the first position.

不縮放的後果是分數隨維度增大而過度尖銳，softmax 飽和、梯度消失，模型過早鎖定單一位置。注意力權重看似可解釋，但權重高不必然表示因果重要，因為值向量大小與後續層也會調制影響。物理詮釋應以遮蔽或反事實測試驗證，而非只展示熱力圖。

Without scaling, scores grow overly sharp with dimension, the softmax saturates, gradients vanish, and the model locks prematurely onto a single position. Attention weights look interpretable, but a high weight does not necessarily mean causal importance, because value-vector magnitudes and later layers also modulate influence. Physical interpretation should be verified by masking or counterfactual tests rather than by displaying heat maps alone.

$$
\mathrm{Attention}(Q,K,V)=\mathrm{softmax}\Bigl(\frac{QK^{\top}}{\sqrt{d_k}}\Bigr)V
$$

## 詳解 7：物理資訊殘差的數值檢查

考慮熱方程 $u_t = D u_{xx}$，取 $D=0.1$，候選解 $u(x,t)=\sin(\pi x)e^{-t}$。在 $x=0.5$、$t=0$ 處 $u=1$，$u_t=-1$，$u_{xx}=-\pi^2\approx-9.870$。殘差 $u_t-Du_{xx}=-1-0.1(-9.870)=-1+0.987=-0.013$，平方約 $0.00017$。殘差不為零，因為正確衰減率應為 $D\pi^2\approx0.987$ 而非 $1$；候選解接近但不精確，物理損失正確地指出這一點。

Consider the heat equation $u_t = D u_{xx}$ with $D=0.1$ and candidate solution $u(x,t)=\sin(\pi x)e^{-t}$. At $x=0.5$ and $t=0$, $u=1$, $u_t=-1$, and $u_{xx}=-\pi^2\approx-9.870$. The residual is $u_t-Du_{xx}=-1-0.1(-9.870)=-1+0.987=-0.013$, whose square is about $0.00017$. The residual is nonzero because the correct decay rate is $D\pi^2\approx0.987$, not $1$; the candidate is close but inexact, and the physics loss correctly identifies this.

這個例子也顯示權重平衡的重要性。若數據損失尺度約為 $1$ 而物理殘差平方只有 $10^{-4}$，未加權的總損失幾乎忽略物理項，模型可能擬合數據卻違反方程。實務上應把各損失項按物理尺度無量綱化，並監控每項的梯度大小；只報告總損失下降，無法證明方程被滿足。

This example also shows why weight balancing matters. If the data loss is of order $1$ while squared physics residuals are only $10^{-4}$, an unweighted total loss almost ignores the physics term, and the model may fit data while violating the equation. In practice each loss term should be nondimensionalised by physical scales and each term's gradient magnitude monitored; reporting only that total loss decreased cannot prove the equation is satisfied.

## 詳解 8：高斯過程後驗的手算例子

用一個訓練點做高斯過程回歸：核函數取單位方差的徑向基核，測試點與訓練點距離使 $k_*=e^{-0.5}\approx0.6065$，噪聲方差 $\sigma_n^2=0.01$，訓練輸出 $y=2$。後驗均值為 $k_*(K+\sigma_n^2)^{-1}y = 0.6065\times2/1.01\approx1.201$。後驗潛在方差為 $1-k_*^2/1.01 = 1-0.3679/1.01\approx0.6357$，標準差約 $0.797$。

Do Gaussian-process regression with one training point: the kernel is a unit-variance radial basis kernel, the test point's distance gives $k_*=e^{-0.5}\approx0.6065$, noise variance is $\sigma_n^2=0.01$, and the training output is $y=2$. The posterior mean is $k_*(K+\sigma_n^2)^{-1}y = 0.6065\times2/1.01\approx1.201$. The posterior latent variance is $1-k_*^2/1.01 = 1-0.3679/1.01\approx0.6357$, a standard deviation of about $0.797$.

解讀是：預測被拉向訓練值但因距離而衰減，同時不確定性仍然很大，反映只有一個數據點的事實。若測試點與訓練點重合，$k_*=1$，均值約 $1.980$，方差約 $0.0099$；若距離很遠，$k_*\to0$，均值回到先驗零、方差回到一。高斯過程的價值正在這種誠實的距離感知不確定性，代價是精確推斷隨數據量立方增長。

The interpretation is that the prediction is pulled toward the training value but attenuated by distance, while uncertainty remains large, reflecting that there is only one data point. If the test point coincides with the training point, $k_*=1$, the mean is about $1.980$ and variance about $0.0099$; if it is far away, $k_*\to0$, the mean returns to the prior zero and variance to one. The value of Gaussian processes lies in this honest distance-aware uncertainty, at the cost of exact inference growing cubically with data size.

$$
\bar{f}_*=k_*^{\top}(K+\sigma_n^2 I)^{-1}y,\qquad
\sigma_*^2=k(x_*,x_*)-k_*^{\top}(K+\sigma_n^2 I)^{-1}k_*
$$

## 詳解 9：擴散前向一步與流的雅可比

擴散模型前向一步為 $x_t=\sqrt{1-\beta_t}\,x_{t-1}+\sqrt{\beta_t}\,\epsilon$。取 $\beta_t=0.02$、$x_{t-1}=2$，則均值為 $\sqrt{0.98}\times2\approx0.9899\times2=1.9799$，噪聲標準差為 $\sqrt{0.02}\approx0.141$。單步只輕微模糊訊號，許多步累積後分布趨向標準高斯；逆過程學習逐步去除噪聲，每步預測都相對容易，但採樣需要多次網絡評估。

One forward diffusion step is $x_t=\sqrt{1-\beta_t}\,x_{t-1}+\sqrt{\beta_t}\,\epsilon$. With $\beta_t=0.02$ and $x_{t-1}=2$, the mean is $\sqrt{0.98}\times2\approx0.9899\times2=1.9799$ and the noise standard deviation is $\sqrt{0.02}\approx0.141$. A single step only slightly blurs the signal, while many accumulated steps drive the distribution toward a standard Gaussian; the reverse process learns to remove noise gradually, each step being relatively easy but sampling requiring many network evaluations.

正規化流方面，若變換為對角縮放 $z=(2x_1,0.5x_2)$，雅可比行列式為 $2\times0.5=1$，對數絕對值為零，故 $\log p(x)=\log p(z)$。若改為 $z=(2x_1,2x_2)$，行列式為 $4$，對數項為 $\ln4\approx1.386$，密度必須相應調整以保持總概率為一。忘記雅可比項是流模型最常見的推導錯誤，它等於偷偷改變概率守恆。

For a normalising flow, if the transform is diagonal scaling $z=(2x_1,0.5x_2)$, the Jacobian determinant is $2\times0.5=1$, its log absolute value is zero, and $\log p(x)=\log p(z)$. If instead $z=(2x_1,2x_2)$, the determinant is $4$ and the log term is $\ln4\approx1.386$, so the density must adjust accordingly to keep total probability one. Forgetting the Jacobian term is the most common derivation error in flow models; it amounts to secretly breaking probability conservation.

## 詳解 10：等變性檢查與驗證切分設計

設模型預測力向量，輸入座標旋轉 $90^\circ$ 後，正確輸出應同步旋轉：若原力為 $(1,0)$，旋轉後應為 $(0,1)$。檢查方法是把同一構型以多個旋轉與平移送入模型，量測輸出變換誤差；若誤差遠大於預測本身的不確定性，模型學到的是座標捷徑而非物理。這個測試不需要新標籤，卻能揭露隨機測試集完全看不到的失敗。

Suppose a model predicts a force vector; after rotating input coordinates by $90^\circ$, the correct output should rotate likewise: an original force $(1,0)$ should become $(0,1)$. The check is to feed the same configuration under multiple rotations and translations and measure output transformation error; if that error far exceeds the prediction's own uncertainty, the model learned a coordinate shortcut rather than physics. This test needs no new labels yet exposes failures a random test set cannot see.

驗證切分應配合部署主張設計。主張「能預測新材料」就按成分家族留出，主張「能跨運行期工作」就按時間留出，主張「能外推高能量」就整段留出高能量區。還應報告簡單基準——線性模型、物理公式或平均值預測——因為複雜模型若只微勝基準，其額外風險未必值得。基準不是陪襯，而是科學主張的零假設。

Validation splits should be designed around the deployment claim. Claiming prediction for new materials means holding out composition families, claiming operation across running periods means holding out time, and claiming extrapolation to high energy means holding out the whole high-energy region. Simple baselines — linear models, physics formulas, or mean prediction — should also be reported, because if a complex model only narrowly beats a baseline, its extra risk may not be worthwhile. Baselines are not decoration; they are the null hypothesis of the scientific claim.

```mermaid
pie title Error budget illustration
    "Squared bias" : 41
    "Variance" : 18
    "Noise" : 41
```

## 總結與自學路線 Summary and Study Route

本章的主線可以濃縮為一句話：先寫下量測過程、對稱性與部署分布，再選擇模型。回歸與分類由似然決定損失，神經架構編碼局域性、關係與長程依賴，圖網絡與等變性把交互拓撲和幾何變換寫進計算，生成模型學習分布以加速模擬，物理資訊方法把定律放入損失，而驗證與校準決定所有主張的可信邊界。離開這些物理錨點，機器學習只是曲線擬合；有了它們，它才成為實驗與理論之間的橋樑。

The chapter's main line compresses to one sentence: write down the measurement process, symmetries, and deployment distribution before choosing a model. Regression and classification derive losses from likelihoods, neural architectures encode locality, relations, and long-range dependence, graph networks and equivariance write interaction topology and geometric transformation into computation, generative models learn distributions to accelerate simulation, physics-informed methods put laws into the loss, and validation with calibration sets the credibility boundary of every claim. Without these physical anchors, machine learning is curve fitting; with them, it becomes a bridge between experiment and theory.

自學時建議按「手算—實作—壓力測試」循環推進：先手算本章十個詳解，確認每個數字來源；再用小型公開數據實作回歸、分類、卷積與圖模型；最後主動製造分布偏移、標籤噪聲與對稱性破壞，觀察模型如何失敗。能預測失敗模式的人，才真正理解模型；只看過成功案例的人，只理解了展示。

For self-study, proceed in a "hand calculation, implementation, stress test" cycle: first work through this chapter's ten solutions by hand and confirm where every number comes from; then implement regression, classification, convolution, and graph models on small public datasets; finally, deliberately create distribution shift, label noise, and symmetry breaking to watch how models fail. Someone who can predict failure modes truly understands a model; someone who has only seen successes understands only the demonstration.

## References

- Belkin, M., Hsu, D., Ma, S. & Mandal, S. (2019). Reconciling modern machine-learning practice and the classical bias–variance trade-off. *Proceedings of the National Academy of Sciences*, 116(32), 15849–15854.
- Gilmer, J., Schoenholz, S. S., Riley, P. F., Vinyals, O. & Dahl, G. E. (2017). Neural message passing for quantum chemistry. *Proceedings of the 34th International Conference on Machine Learning*, 1263–1272.
- He, K., Zhang, X., Ren, S. & Sun, J. (2016). Deep residual learning for image recognition. *Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition*, 770–778.
- Ho, J., Jain, A. & Abbeel, P. (2020). Denoising diffusion probabilistic models. *Advances in Neural Information Processing Systems*, 33, 6840–6851.
- Hornik, K., Stinchcombe, M. & White, H. (1989). Multilayer feedforward networks are universal approximators. *Neural Networks*, 2(5), 359–366.
- Kendall, A. & Gal, Y. (2017). What uncertainties do we need in Bayesian deep learning for computer vision? *Advances in Neural Information Processing Systems*, 30, 5574–5584.
- Kingma, D. P. & Welling, M. (2014). Auto-encoding variational Bayes. *International Conference on Learning Representations*.
- MacKay, D. J. C. (1992). A practical Bayesian framework for backpropagation networks. *Neural Computation*, 4(3), 448–472.
- Neyman, J. & Pearson, E. S. (1933). On the problem of the most efficient tests of statistical hypotheses. *Philosophical Transactions of the Royal Society A*, 231, 289–337.
- Raissi, M., Perdikaris, P. & Karniadakis, G. E. (2019). Physics-informed neural networks. *Journal of Computational Physics*, 378, 686–707.
- Schmidt, M. & Lipson, H. (2009). Distilling free-form natural laws from experimental data. *Science*, 324(5923), 81–85.
- Udrescu, S.-M. & Tegmark, M. (2020). AI Feynman 2.0: Pareto-optimal symbolic regression exploiting graph modularity. *arXiv:2006.10782*.
- Vaswani, A. et al. (2017). Attention is all you need. *Advances in Neural Information Processing Systems*, 30, 5998–6008.
