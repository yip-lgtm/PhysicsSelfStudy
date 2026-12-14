# MSDM 5055 Deep Learning 深度學習

> HKUST MSDM_5055_Deep_Learning | advanced, requires full undergrad physics + math maturity
> Bilingual 深度自學檔案 · 中英對照：NN architectures 神經網絡架構、Optimization 優化、Generative 生成模型
> Bilingual in-depth self-study file · Chinese-English parallel text: NN architectures (neural network architectures), Optimization, Generative models.
> 物理學生視角：把網絡看成可微分的參數化函數族，把訓練看成高維非凸能量地形上的動力學。
> From a physics student's perspective: view a network as a differentiable parametrized family of functions, and view training as dynamics on a high-dimensional non-convex energy landscape.

## 核心心智模型 Core Mental Models（5）

### 1. Representation learning 表示學習：層級特徵而非手工特徵

中文：深度網絡學的是表示的層級——淺層編碼局部原語（邊緣、音素、短程關聯），深層把原語組合成與任務相關的抽象（物體、語義、長程依賴）。

In Chinese: A deep network learns a hierarchy of representations — shallow layers encode local primitives (edges, phonemes, short-range correlations), and deep layers compose the primitives into task-relevant abstractions (objects, semantics, long-range dependencies).

關鍵不在「層數多」，而在複合函數 $f_L\circ\cdots\circ f_1$ 能以指數級效率表示高振盪／高交互函數：淺層寬網絡需要指數多單元才能逼近的函數，深層可用多項式單元表示（深度分離，depth separation）。

The key is not “having many layers”, but that a composite function $f_L\circ\cdots\circ f_1$ can represent highly oscillatory / highly interacting functions with exponential efficiency: a function that a shallow wide network needs exponentially many units to approximate can be represented by a deep network with polynomially many units (depth separation).

物理類比：重整化群（renormalization group）逐層粗粒化——每層丟棄微觀細節、保留宏觀相關自由度；表示學習就是數據驅動的粗粒化。

Physics analogy: the renormalization group coarse-grains layer by layer — each layer discards microscopic detail and retains the macroscopically relevant degrees of freedom; representation learning is data-driven coarse-graining.

判別標準：好的表示使下游任務線性可分；線性探針（linear probe）準確率就是表示質量的操作性定義。

Criterion: a good representation makes the downstream task linearly separable; linear probe accuracy is the operational definition of representation quality.

### 2. Inductive bias 歸納偏置：架構即先驗

中文：架構編碼了對數據結構的先驗假設——CNN 的局部性與平移等變性、集合／圖的置換等變性、注意力的內容尋址路由。

In Chinese: Architecture encodes prior assumptions about the structure of the data — the locality and translation equivariance of CNNs, the permutation equivariance of sets/graphs, and the content-addressed routing of attention.

沒有免費午餐：偏置正確時樣本效率數量級提升，錯誤時再多數據也補不回來（例如用 MLP 處理圖數據會丟失置換不變性）。

There is no free lunch: when the bias is correct, sample efficiency improves by orders of magnitude; when it is wrong, no amount of additional data can make up for it (for example, using an MLP on graph data loses permutation invariance).

對稱性語言：等變性 $f(g\cdot x)=g\cdot f(x)$ 是物理中對稱性原理在機器學習的直接對應；群等變網絡把 Noether 式思維搬進架構設計。

Language of symmetry: equivariance, $f(g\cdot x)=g\cdot f(x)$, is the direct counterpart in machine learning of the symmetry principle in physics; group-equivariant networks bring Noether-style thinking into architecture design.

選架構先問：數據的對稱群是什麼？生成過程的因果／空間／時間結構是什麼？

When choosing an architecture, first ask: What is the symmetry group of the data? What is the causal / spatial / temporal structure of the generative process?

### 3. Optimization as dynamics 優化即動力學：損失地形與梯度流

中文：訓練是高維非凸損失地形上的動力學；帶噪聲的梯度下降（SGD）隱式正則化，偏好平坦極小值（flat minima），這與泛化相關。

In Chinese: Training is dynamics on a high-dimensional non-convex loss landscape; gradient descent with noise (SGD) implicitly regularizes and prefers flat minima, which is related to generalization.

學習率不是小參數：它決定離散動力學的穩定邊界與探索尺度，類比數值積分的步長與 CFL 條件。

The learning rate is not a minor parameter: it determines the stability boundary and exploration scale of the discrete dynamics, analogous to the step size and the CFL condition in numerical integration.

動量（momentum）與 Adam 是自適應預條件子（preconditioner）：重標度各方向曲率，類比哈密頓動力學的質量矩陣。

Momentum and Adam are adaptive preconditioners: they rescale the curvature in each direction, analogous to the mass matrix in Hamiltonian dynamics.

過參數化（overparameterization）改變地形拓撲：參數遠多於樣本時，插值解形成連通流形，SGD 在其中選出的解決定泛化。

Overparameterization changes the topology of the landscape: when there are far more parameters than samples, the interpolating solutions form a connected manifold, and the solution SGD selects within it determines generalization.

### 4. Generalization beyond classical theory 超越經典理論的泛化

中文：雙下降（double descent）與良性過擬合（benign overfitting）表明，經典偏差—方差直覺在插值區間失效；優化器的隱式偏置在無窮多個擬合解中作出選擇。

In Chinese: Double descent and benign overfitting show that classical bias–variance intuition fails in the interpolating regime; the implicit bias of the optimizer makes a selection among infinitely many fitting solutions.

測試誤差隨模型規模先降、升至插值閾值峰值、再降——峰值處模型被迫用最「尖銳」的方式擬合噪聲。

Test error first falls as model scale grows, rises to a peak at the interpolation threshold, and then falls again — at the peak, the model is forced to fit the noise in the most “sharp” way.

神經正切核（NTK）極限：無限寬時訓練等價於核方法，函數演化線性化；有限寬的特徵學習（feature learning）才是深度學習區別於核方法的核心。

Neural tangent kernel (NTK) limit: at infinite width, training is equivalent to a kernel method and the evolution of the function linearizes; feature learning at finite width is the core of what distinguishes deep learning from kernel methods.

實務含義：不要用經典 VC 維直覺選模型大小；驗證集曲線與 scaling law 才是決策依據。

Practical implication: do not use classical VC-dimension intuition to choose model size; the validation-set curve and the scaling law are the basis for decisions.

### 5. Generative modelling 生成建模：學分布而非只學邊界

中文：判別模型學 $p(y\mid x)$（邊界）；生成模型學 $p(x)$ 或 $p(x\mid y)$（分布本身），因此能採樣、估密度、檢測異常、擴增數據。

In Chinese: Discriminative models learn $p(y\mid x)$ (the boundary); generative models learn $p(x)$ or $p(x\mid y)$ (the distribution itself), and can therefore sample, estimate density, detect anomalies, and augment data.

三大家族的取捨：VAE 可算似然下界但樣本偏糊；GAN 樣本銳利但訓練不穩且無似然；擴散模型（diffusion）訓練穩定、質量高，但採樣需多步迭代。

Trade-offs among the three major families: VAEs can compute a lower bound on the likelihood but their samples tend to be blurry; GAN samples are sharp but training is unstable and there is no likelihood; diffusion models train stably and are high in quality, but sampling requires many iterative steps.

物理類比：擴散模型就是把數據分布逐步加噪至高斯（正向 SDE），再學逆時間動力學去噪——與非平衡統計物理的時間反演、score matching 密切相關。

Physics analogy: a diffusion model gradually adds noise to the data distribution until it becomes Gaussian (the forward SDE), and then learns reverse-time dynamics to denoise — closely related to time reversal in non-equilibrium statistical physics and to score matching.

生成能力是表示質量的壓力測試：能生成逼真樣本的模型，必然抓住了數據流形的結構。

Generative ability is a stress test of representation quality: a model that can generate realistic samples must have grasped the structure of the data manifold.

## 根本分歧 Fundamental Disagreements（3）

### 分歧一：Scaling 擴展 vs 架構／算法創新

擴展派最強論點：Kaplan 2020 與 Hoffmann 2022 的 scaling law 顯示損失隨參數、數據、算力呈冪律可預測下降；與其手工設計，不如把算力花在規模與數據質量上，湧現能力隨規模出現。

Strongest argument of the scaling camp: the scaling laws of Kaplan 2020 and Hoffmann 2022 show that loss decreases predictably as a power law in parameters, data, and compute; rather than hand-designing, spend compute on scale and data quality, and emergent abilities appear with scale.

架構派最強論點：冪律指數很淺，純擴展的邊際成本爆炸；注意力之於 RNN、擴散之於 GAN 都是架構躍遷帶來數量級效率，規模是在正確架構上才有效。

Strongest argument of the architecture camp: the power-law exponents are very shallow, so the marginal cost of pure scaling explodes; attention relative to RNNs and diffusion relative to GANs are both architectural leaps that brought order-of-magnitude efficiency, and scale is effective only on top of the right architecture.

裁決方式：看單位算力的損失下降曲線是否被新架構整體平移；歷史上兩者交替主導，爭論本質是資源配置而非真理之爭。

How to adjudicate: look at whether a new architecture shifts the whole curve of loss decrease per unit of compute; historically the two have alternated in dominance, and the debate is in essence about resource allocation, not about truth.

### 分歧二：特徵學習 vs 核／懶惰訓練解釋

核派：NTK 理論（Jacot 2018）證明無限寬網絡訓練等價核回歸，泛化可由核的譜解釋，深度只是核的構造方式。

Kernel camp: NTK theory (Jacot 2018) proves that training an infinitely wide network is equivalent to kernel regression, generalization can be explained by the spectrum of the kernel, and depth is merely a way of constructing the kernel.

特徵派：實際網絡在 $\mu$P 參數化下做真正的特徵學習，隱層表示隨訓練大幅改變，這正是遷移學習與少樣本能力的來源，核圖景解釋不了。

Feature camp: real networks under the $\mu$P parametrization perform genuine feature learning, and hidden-layer representations change substantially during training; this is precisely the source of transfer learning and few-shot ability, which the kernel picture cannot explain.

裁決方式：測量訓練前後隱層表示的變化量與對齊度；寬度、學習率參數化決定落在哪個區間，兩派各對應一個極限。

How to adjudicate: measure how much hidden-layer representations change and how they align before and after training; width and the learning-rate parametrization determine which regime one is in, and each camp corresponds to one limit.

### 分歧三：理解（可解釋／因果）vs 預測（黑箱性能）

預測派：只要分布內泛化與校準達標，內部機制不可解釋不構成科學缺陷，物理學也有唯象理論。

Prediction camp: as long as in-distribution generalization and calibration meet the standard, an uninterpretable internal mechanism is not a scientific defect; physics also has phenomenological theories.

理解派：分布漂移、對抗樣本、捷徑學習（shortcut learning）證明黑箱會在部署環境系統性失敗；沒有因果／機制理解就無法預測失效模式，醫療與安全場景不可接受。

Understanding camp: distribution shift, adversarial examples, and shortcut learning prove that black boxes fail systematically in deployment environments; without causal/mechanistic understanding one cannot predict failure modes, which is unacceptable in medical and safety settings.

裁決方式：看部署分布與訓練分布的距離；距離越大，機制理解的保險價值越高。

How to adjudicate: look at the distance between the deployment distribution and the training distribution; the greater the distance, the higher the insurance value of mechanistic understanding.

## 深度理解問題 Deep Understanding Questions（10）

1. 為什麼深度能以指數效率表示某些函數？請用鋸齒函數複合或奇偶函數說明深度分離，並指出它不保證可學習性。
   Why can depth represent certain functions with exponential efficiency? Use composition of the sawtooth function or the parity function to explain depth separation, and point out that it does not guarantee learnability.

2. CNN 的平移等變性在何處被打破（填充、步幅、下採樣）？打破等變性為何有時反而有益？
   Where is the translation equivariance of a CNN broken (padding, stride, downsampling)? Why can breaking equivariance sometimes be beneficial instead?

3. 為什麼 SGD 的噪聲偏好平坦極小值？學習率與批量大小如何共同決定隱式正則化強度？
   Why does the noise in SGD prefer flat minima? How do the learning rate and batch size jointly determine the strength of implicit regularization?

4. 雙下降的峰值為何出現在插值閾值？過了閾值後測試誤差為何再降？
   Why does the peak of double descent occur at the interpolation threshold? Why does test error fall again after passing the threshold?

5. 殘差連接（residual connection）如何改變梯度流與有效深度？為何深層 ResNet 可視為淺層網絡的集成？
   How do residual connections change gradient flow and effective depth? Why can a deep ResNet be viewed as an ensemble of shallow networks?

6. 自注意力為何是置換等變的？位置編碼如何注入順序信息，代價是什麼？
   Why is self-attention permutation-equivariant? How does positional encoding inject order information, and what is the cost?

7. VAE 的 ELBO 中重構項與 KL 項如何對應率失真（rate–distortion）權衡？後驗坍塌（posterior collapse）何時發生？
   How do the reconstruction term and the KL term in a VAE's ELBO correspond to the rate–distortion trade-off? When does posterior collapse occur?

8. 擴散模型的 score function 與 Langevin 動力學有何關係？為何去噪訓練等價於 score matching？
   What is the relationship between a diffusion model's score function and Langevin dynamics? Why is denoising training equivalent to score matching?

9. BatchNorm 的真正作用是減輕內部協變量偏移，還是平滑損失地形？如何設計實驗區分？
   Is the true role of BatchNorm to reduce internal covariate shift, or to smooth the loss landscape? How would you design an experiment to distinguish these?

10. 給定固定算力預算，如何用 scaling law 在參數與數據之間分配？數據重複多輪何時開始收益遞減？
   Given a fixed compute budget, how do you use a scaling law to allocate between parameters and data? When do multiple epochs over the data begin to yield diminishing returns?

## Deep Dive 1：NN Architectures 神經網絡架構

| English | 中文 | Role 角色 | Limitation 限制 |
|---|---|---|---|
| MLP 多層感知機 | 全連接網絡 | 通用逼近基線 | 無結構先驗，樣本效率低 |
| CNN 卷積網絡 | 卷積神經網絡 | 局部性＋平移等變 | 長程依賴需深層堆疊 |
| RNN/LSTM | 循環網絡 | 序列狀態傳遞 | 串行訓練、梯度消失 |
| Transformer | 注意力架構 | 內容尋址、並行 | 注意力 $O(n^2)$ 成本 |
| GNN 圖網絡 | 圖神經網絡 | 置換等變消息傳遞 | 過平滑（oversmoothing） |

核心方程——一層網絡與注意力：

Core equations — one network layer and attention:

$$h^{(l+1)}=\sigma\!\left(W^{(l)}h^{(l)}+b^{(l)}\right),\qquad \mathrm{Attn}(Q,K,V)=\mathrm{softmax}\!\left(\frac{QK^{\top}}{\sqrt{d_k}}\right)V$$

中文解讀：$\sqrt{d_k}$ 縮放防止點積過大使 softmax 飽和、梯度消失；多頭注意力讓不同子空間並行做不同關係的尋址。

Reading in Chinese: the $\sqrt{d_k}$ scaling prevents dot products from becoming so large that softmax saturates and gradients vanish; multi-head attention lets different subspaces perform addressing for different relations in parallel.

Vaswani 2017 的 Transformer 以純注意力取代循環，訓練並行化是其規模化的前提；He 2016 的 ResNet 用恆等捷徑使百層以上訓練成為可能。

The Transformer of Vaswani 2017 replaces recurrence with pure attention, and parallelized training is the precondition for scaling it up; the ResNet of He 2016 uses identity shortcuts to make training beyond a hundred layers possible.

架構演化主線：手工先驗（CNN）→ 弱先驗＋大數據（ViT，Dosovitskiy 2021）→ 先驗由預訓練數據學得（基礎模型）。

Main line of architectural evolution: hand-crafted priors (CNN) → weak priors plus big data (ViT, Dosovitskiy 2021) → priors learned from pretraining data (foundation models).

```mermaid
graph TD
    A[數據結構 Data structure] --> B{對稱性 Symmetry?}
    B -->|平移 Translation| C[CNN 卷積]
    B -->|置換 Permutation| D[GNN / DeepSets]
    B -->|序列順序 Order| E[Transformer + 位置編碼]
    B -->|無結構 None| F[MLP 基線]
    C --> G[驗證樣本效率]
    D --> G
    E --> G
    F --> G
```

## Deep Dive 2：Optimization 優化與訓練動力學

| English | 中文 | Role 角色 | Limitation 限制 |
|---|---|---|---|
| SGD 隨機梯度下降 | 小批量梯度 | 噪聲隱式正則化 | 學習率敏感 |
| Momentum 動量 | 重球法 | 加速狹谷方向 | 過衝需調參 |
| Adam 自適應矩估計 | 逐參數步長 | 稀疏梯度友好 | 泛化有時遜於 SGD |
| LR schedule 學習率調度 | 退火／預熱 | 穩定＋收斂兼得 | 需預知總步數 |
| Weight decay 權重衰減 | L2 正則 | 控制範數增長 | 與 Adam 需解耦 |

更新方程與損失：

Update equation and loss:

$$\theta_{t+1}=\theta_t-\eta\,\nabla_\theta \mathcal{L}(\theta_t),\qquad \mathcal{L}=-\frac{1}{N}\sum_{i=1}^{N}\log p_\theta(y_i\mid x_i)+\lambda\lVert\theta\rVert^2$$

中文解讀：交叉熵是負對數似然，最小化它等價最大似然；$\lambda$ 控制先驗強度（高斯先驗的 MAP 估計）。

Reading in Chinese: cross-entropy is the negative log-likelihood, and minimizing it is equivalent to maximum likelihood; $\lambda$ controls the strength of the prior (MAP estimation under a Gaussian prior).

Kingma 2015 的 Adam 結合一階矩與二階矩估計；Loshchilov 2019 指出 AdamW 解耦權重衰減才與 L2 等價。

The Adam of Kingma 2015 combines first-moment and second-moment estimates; Loshchilov 2019 pointed out that AdamW's decoupled weight decay is what makes it equivalent to L2.

梯度消失／爆炸是雅可比矩陣連乘的譜問題：初始化（He 初始化按 fan-in 縮放方差）與歸一化層共同把譜半徑維持在 1 附近。

Vanishing/exploding gradients are a spectral problem of the product of Jacobian matrices: initialization (He initialization scales variance by fan-in) and normalization layers jointly keep the spectral radius near 1.

```mermaid
graph TD
    A[前向傳播 Forward] --> B[計算損失 Loss]
    B --> C[反向傳播 Backprop]
    C --> D{梯度範數健康?}
    D -->|消失/爆炸| E[查初始化與歸一化]
    D -->|正常| F[優化器更新 Update]
    F --> G{驗證損失下降?}
    G -->|否| H[調學習率/正則]
    G -->|是| A
```

## Deep Dive 3：Generative Models 生成模型

| English | 中文 | Role 角色 | Limitation 限制 |
|---|---|---|---|
| VAE 變分自編碼器 | 潛變量模型 | 似然下界可算 | 樣本偏糊 |
| GAN 生成對抗網絡 | 博弈訓練 | 樣本銳利 | 模式坍塌、不穩定 |
| Diffusion 擴散模型 | 逐步去噪 | 質量＋穩定 | 採樣多步、慢 |
| Autoregressive 自回歸 | 逐 token 預測 | 精確似然 | 串行生成 |
| Flow matching 流匹配 | 向量場回歸 | 訓練簡單 | 仍需 ODE 積分 |

VAE 的 ELBO 與擴散的去噪目標：

The VAE's ELBO and the diffusion denoising objective:

$$\log p_\theta(x)\ge \mathbb{E}_{q_\phi(z\mid x)}[\log p_\theta(x\mid z)]-D_{\mathrm{KL}}\!\left(q_\phi(z\mid x)\,\Vert\,p(z)\right)$$

$$\mathcal{L}_{\mathrm{diff}}=\mathbb{E}_{t,x_0,\epsilon}\left\lVert\epsilon-\epsilon_\theta\!\left(\sqrt{\bar\alpha_t}x_0+\sqrt{1-\bar\alpha_t}\,\epsilon,\,t\right)\right\rVert^2$$

中文解讀：ELBO 第一項重構、第二項把後驗拉向先驗；擴散目標只需網絡預測所加噪聲 $\epsilon$，等價於估計 score $\nabla_x\log p_t(x)$。

Reading in Chinese: the first term of the ELBO is reconstruction, and the second term pulls the posterior toward the prior; the diffusion objective only requires the network to predict the added noise $\epsilon$, which is equivalent to estimating the score $\nabla_x\log p_t(x)$.

Goodfellow 2014 的 GAN 把生成寫成極小極大博弈；Ho 2020 的 DDPM 使擴散在圖像質量上反超 GAN；Song 2021 用 SDE 統一了擴散與 score matching。

The GAN of Goodfellow 2014 writes generation as a minimax game; the DDPM of Ho 2020 made diffusion surpass GANs in image quality; Song 2021 used SDEs to unify diffusion and score matching.

條件生成（classifier-free guidance）以放大條件與無條件 score 之差換取保真度，代價是多樣性下降——與溫度採樣同一權衡軸。

Conditional generation (classifier-free guidance) trades diversity for fidelity by amplifying the difference between the conditional and unconditional scores — the same trade-off axis as temperature sampling.

```mermaid
graph LR
    A[數據 x0] -->|加噪 正向SDE| B[噪聲 xT 高斯]
    B -->|學逆動力學 去噪| C[生成樣本]
    D[條件 文本/類別] -->|guidance 引導| C
    C --> E{評估 FID/似然}
    E -->|模式坍塌| F[查多樣性指標]
```

## Deep Dive 4：Generalization, Scaling 泛化與擴展律

| English | 中文 | Role 角色 | Limitation 限制 |
|---|---|---|---|
| Double descent 雙下降 | 插值峰值 | 修正經典直覺 | 機制仍有爭論 |
| NTK 神經正切核 | 無限寬極限 | 可解析訓練 | 不含特徵學習 |
| Scaling law 擴展律 | 冪律預測 | 算力配置決策 | 外推風險 |
| Pretraining 預訓練 | 自監督表示 | 遷移與少樣本 | 數據偏見繼承 |
| RLHF 人類反饋 | 偏好對齊 | 行為塑形 | 獎勵駭客 |

擴展律形式（Kaplan 2020；Hoffmann 2022 的 Chinchilla 修正）：

Form of the scaling law (Kaplan 2020; the Chinchilla correction of Hoffmann 2022):

$$L(N,D)=E+\frac{A}{N^{\alpha}}+\frac{B}{D^{\beta}}$$

中文解讀：$N$ 參數、$D$ 數據 token、$E$ 不可約熵；最優配置下 $N$ 與 $D$ 應同比例增長，早期大模型普遍訓練不足。

Reading in Chinese: $N$ is parameters, $D$ is data tokens, and $E$ is irreducible entropy; under the optimal configuration $N$ and $D$ should grow in proportion, and early large models were generally undertrained.

Belkin 2019 提出雙下降統一圖景；Nakkiran 2020 顯示它隨訓練步數與數據量同樣出現（epoch-wise 雙下降）。

Belkin 2019 proposed a unified picture of double descent; Nakkiran 2020 showed that it likewise appears with the number of training steps and the amount of data (epoch-wise double descent).

自監督預訓練把標註瓶頸轉化為算力瓶頸：掩碼建模（BERT/MAE）與對比學習（SimCLR）是兩條主線，前者重構、後者拉近正例推遠負例。

Self-supervised pretraining turns the labelling bottleneck into a compute bottleneck: masked modelling (BERT/MAE) and contrastive learning (SimCLR) are the two main lines; the former reconstructs, while the latter pulls positive examples together and pushes negative examples apart.

```mermaid
graph TD
    A[算力預算 Compute] --> B[估 scaling law 參數]
    B --> C[最優 N 與 D 分配]
    C --> D[訓練 + 驗證曲線監控]
    D --> E{偏離冪律預測?}
    E -->|是| F[查數據質量/重複]
    E -->|否| G[擴大規模或交付]
```

## Deep Dive 5：Applications, Limits 應用與邊界

| English | 中文 | Role 角色 | Limitation 限制 |
|---|---|---|---|
| Foundation model 基礎模型 | 大規模預訓練 | 通用遷移 | 幻覺、成本 |
| Scientific ML 科學機器學習 | 物理代理模型 | 加速模擬 | 外推不可靠 |
| PINN 物理信息網絡 | 方程作損失 | 少數據求解 PDE | 訓練剛性 |
| Interpretability 可解釋性 | 探針/歸因 | 失效診斷 | 解釋≠機制 |
| Robustness 魯棒性 | 對抗訓練 | 安全部署 | 準確率代價 |

物理信息損失把方程殘差寫進目標：

The physics-informed loss writes the equation residual into the objective:

$$\mathcal{L}=\mathcal{L}_{\mathrm{data}}+\lambda\,\frac{1}{M}\sum_{j=1}^{M}\left\lVert\mathcal{N}[u_\theta](x_j)-f(x_j)\right\rVert^2$$

中文解讀：$\mathcal{N}$ 是微分算子；自動微分提供解析導數，網絡在配點上同時擬合數據與物理律——這是物理先驗與數據驅動的混合。

Reading in Chinese: $\mathcal{N}$ is a differential operator; automatic differentiation provides analytic derivatives, and the network fits both the data and the physical law at collocation points — this is a hybrid of physical priors and data-driven methods.

邊界清單：分布外泛化無保證、對抗擾動脆弱、校準隨規模改善但不自動、訓練碳成本、數據版權與偏見繼承。

List of boundaries: no guarantee of out-of-distribution generalization, vulnerability to adversarial perturbations, calibration that improves with scale but not automatically, the carbon cost of training, and inherited data copyright and bias.

開放問題：推理時計算（test-time compute）的擴展律、世界模型與規劃、神經符號混合、以及小數據下超越預訓練範式的方法。

Open questions: scaling laws for test-time compute, world models and planning, neuro-symbolic hybrids, and methods that surpass the pretraining paradigm with small data.

```mermaid
graph TD
    A[部署需求] --> B{分布漂移風險}
    B -->|高| C[機制約束 PINN/因果]
    B -->|低| D[純數據模型]
    C --> E[監控 校準與失效]
    D --> E
    E --> F{漂移檢測觸發?}
    F -->|是| G[再訓練/回退]
    F -->|否| H[持續服務]
```

## 詳解 1：深度分離與可學習性

鋸齒函數 $g(x)=2x\bmod 1$ 自複合 $k$ 次產生 $2^k$ 個振盪，深度 $k$ 的小網絡可表示，淺層需 $\Omega(2^k)$ 單元——深度以複合換指數效率。

Composing the sawtooth function $g(x)=2x\bmod 1$ with itself $k$ times produces $2^k$ oscillations, which a small network of depth $k$ can represent, whereas a shallow network needs $\Omega(2^k)$ units — depth trades composition for exponential efficiency.

但表示存在不保證梯度下降找得到：高頻函數的梯度信號弱（譜偏差，spectral bias），網絡先學低頻成分。

But the existence of a representation does not guarantee that gradient descent can find it: the gradient signal of high-frequency functions is weak (spectral bias), and the network learns the low-frequency components first.

結論：架構給出假設空間，優化與數據決定實際到達的子集；三者缺一不可。

Conclusion: architecture gives the hypothesis space, while optimization and data determine the subset actually reached; all three are indispensable.

## 詳解 2：等變性在哪裡被打破

卷積本身平移等變；零填充在邊界注入絕對位置信息，步幅下採樣使等變性只剩子群（步幅倍數的平移）。

Convolution itself is translation-equivariant; zero padding injects absolute position information at the boundary, and strided downsampling leaves equivariance only for a subgroup (translations by multiples of the stride).

打破有時有益：分類需要位置敏感性時，填充提供的邊界線索被網絡利用——這解釋了 CNN 能學到絕對位置。

Breaking it is sometimes beneficial: when classification needs position sensitivity, the boundary cues provided by padding are exploited by the network — this explains how CNNs can learn absolute position.

設計原則：先決定任務需要等變還是 不變（invariance），再決定在哪一層用池化把等變轉成不變。

Design principle: first decide whether the task needs equivariance or invariance, then decide at which layer to use pooling to turn equivariance into invariance.

## 詳解 3：SGD 噪聲與平坦極小

小批量梯度噪聲近似各向異性擴散，擴散強度正比 $\eta/B$（學習率／批量）；尖銳極小盆地窄，噪聲把參數踢出，平坦盆地容得下擴散。

Minibatch gradient noise approximates anisotropic diffusion, with diffusion strength proportional to $\eta/B$ (learning rate / batch size); the basin of a sharp minimum is narrow and noise kicks the parameters out, whereas a flat basin can accommodate the diffusion.

因此增大批量而不調學習率等於減弱隱式正則化，常需線性縮放學習率補償（Goyal 2017）。

Therefore increasing the batch size without adjusting the learning rate amounts to weakening implicit regularization, and linearly scaling the learning rate is often needed to compensate (Goyal 2017).

平坦與泛化的相關性有反例（重參數化可任意改變銳度），故它是啟發式而非定理。

The correlation between flatness and generalization has counterexamples (reparametrization can arbitrarily change sharpness), so it is a heuristic rather than a theorem.

## 詳解 4：雙下降峰值的來源

插值閾值處參數剛好夠擬合含噪標籤，解被迫以大範數、高頻方式穿過每個噪聲點，方差爆炸。

At the interpolation threshold the parameters are just enough to fit the noisy labels, and the solution is forced to pass through every noise point in a large-norm, high-frequency way, so the variance explodes.

參數再增，插值解集合變大，隱式偏置（最小範數傾向）選出更平滑的解，測試誤差再降。

With still more parameters, the set of interpolating solutions grows, and implicit bias (a tendency toward minimum norm) selects a smoother solution, so test error falls again.

數據增強、標籤平滑、早停都能壓低峰值——它們都在削弱「被迫擬合噪聲」的程度。

Data augmentation, label smoothing, and early stopping can all lower the peak — they all weaken the degree to which the model is “forced to fit the noise”.

## 詳解 5：殘差連接與梯度流

殘差塊 $y=x+F(x)$ 的雅可比是 $I+\partial F/\partial x$，連乘時恆等項保證梯度至少有一條不衰減的通路。

The Jacobian of a residual block $y=x+F(x)$ is $I+\partial F/\partial x$; when these are multiplied together, the identity term guarantees that the gradient has at least one non-decaying path.

展開深層 ResNet 得到指數多條不同長度的路徑，有效深度（梯度主要流經的路徑長度）遠小於名義深度。

Unrolling a deep ResNet yields exponentially many paths of different lengths, and the effective depth (the length of the paths through which gradients mainly flow) is far smaller than the nominal depth.

這也解釋了隨機深度（stochastic depth）丟棄整塊仍可訓練：網絡本就是路徑集成。

This also explains why stochastic depth, which drops whole blocks, can still train: the network is inherently an ensemble of paths.

## 詳解 6：注意力與位置編碼

自注意力對輸入置換等變：打亂 token 順序只打亂輸出順序，內容尋址本身不含順序。

Self-attention is equivariant to permutations of the input: shuffling the token order only shuffles the output order, and content addressing itself contains no order.

位置編碼（正弦、學習式、RoPE 旋轉）注入順序；RoPE 把相對位置編進 QK 旋轉，外推長度優於絕對編碼。

Positional encoding (sinusoidal, learned, RoPE rotation) injects order; RoPE encodes relative position into the QK rotation, and its length extrapolation is better than that of absolute encoding.

代價：位置先驗越強，長度外推與置換結構任務越受限——按數據的順序語義選擇。

Cost: the stronger the positional prior, the more limited length extrapolation and permutation-structured tasks become — choose according to the order semantics of the data.

## 詳解 7：ELBO 與後驗坍塌

ELBO = 重構似然 − KL；KL 項是潛變量攜帶信息的比特成本，正是率失真權衡中的率。

ELBO = reconstruction likelihood − KL; the KL term is the bit cost of the information carried by the latent variable, which is exactly the rate in the rate–distortion trade-off.

當解碼器強到能忽略 $z$（如自回歸解碼器）時，最優解令 $q(z\mid x)=p(z)$，KL=0，潛變量無信息——後驗坍塌。

When the decoder is strong enough to ignore $z$ (as with an autoregressive decoder), the optimal solution sets $q(z\mid x)=p(z)$, KL=0, and the latent variable carries no information — posterior collapse.

對策：KL 退火、free bits、弱化解碼器；本質是強迫信息經瓶頸流動。

Countermeasures: KL annealing, free bits, and weakening the decoder; the essence is to force information to flow through the bottleneck.

## 詳解 8：Score matching 與 Langevin

Score 是 $\nabla_x\log p(x)$，指向密度上升方向；Langevin 動力學 $x\leftarrow x+\frac{\epsilon}{2}\nabla\log p(x)+\sqrt{\epsilon}\,\xi$ 以它為漂移採樣。

The score is $\nabla_x\log p(x)$, pointing in the direction of increasing density; Langevin dynamics, $x\leftarrow x+\frac{\epsilon}{2}\nabla\log p(x)+\sqrt{\epsilon}\,\xi$, samples using it as the drift.

去噪自編碼器學到的正是加噪分布的 score（Vincent 2011）；擴散模型在多個噪聲水平上學 score，再逆向積分。

What a denoising autoencoder learns is precisely the score of the noised distribution (Vincent 2011); a diffusion model learns the score at multiple noise levels and then integrates in reverse.

物理對應：正向加噪是熵增的不可逆過程，學到的逆動力學需要外加信息（網絡參數）支付熱力學代價的隱喻成立但不可字面化。

Physics correspondence: forward noising is an irreversible process of entropy increase, and the metaphor that the learned reverse dynamics needs extra information (the network parameters) to pay a thermodynamic cost holds, but cannot be taken literally.

## 詳解 9：BatchNorm 的真實作用

原始假說「減輕內部協變量偏移」被 Santurkar 2018 反駁：加噪聲人為增大偏移不損害性能；BN 的收益來自平滑損失地形、使梯度更可預測。

The original hypothesis of “reducing internal covariate shift” was refuted by Santurkar 2018: adding noise to artificially increase the shift does not harm performance; the benefit of BN comes from smoothing the loss landscape and making gradients more predictable.

實驗設計：比較有／無 BN 時梯度方向變化與有效學習率；控制偏移量獨立變量。

Experimental design: compare the change in gradient direction and the effective learning rate with and without BN; control the amount of shift as an independent variable.

教訓：廣泛使用的技術其流行解釋可以是錯的——機制理解需要干預實驗而非相關觀察。

Lesson: the popular explanation of a widely used technique can be wrong — mechanistic understanding requires intervention experiments rather than correlational observation.

## 詳解 10：算力分配與數據重複

由 $L(N,D)$ 對算力 $C\approx 6ND$ 做約束優化，得最優 $N,D$ 隨 $C$ 同比例增長（Chinchilla 結論：約 20 token/參數）。

Constrained optimization of $L(N,D)$ subject to compute $C\approx 6ND$ gives optimal $N,D$ growing in proportion to $C$ (the Chinchilla conclusion: about 20 tokens per parameter).

數據重複：Muennighoff 2023 顯示重複至約 4 輪幾乎無損，之後邊際價值快速衰減；數據受限時應加大模型並接受重複。

Data repetition: Muennighoff 2023 showed that repeating up to about 4 epochs is almost lossless, after which the marginal value decays rapidly; when data is limited, one should enlarge the model and accept repetition.

決策流程：先小規模擬合 scaling 參數，再外推配置，最後以驗證曲線校正——不要直接照搬他人比例。

Decision process: first fit the scaling parameters at small scale, then extrapolate the configuration, and finally correct it with the validation curve — do not directly copy other people's ratios.

## 學者與里程碑 Scholars and Milestones

| Scholar 學者 | Year 年份 | Contribution 貢獻 |
|---|---|---|
| Goodfellow 2014 | 2014 | GAN 生成對抗網絡 |
| Kingma 2015 | 2015 | Adam 優化器；VAE（Kingma 2014） |
| He 2016 | 2016 | ResNet 殘差網絡 |
| Vaswani 2017 | 2017 | Transformer 注意力架構 |
| Jacot 2018 | 2018 | 神經正切核 NTK |
| Belkin 2019 | 2019 | 雙下降圖景 |
| Ho 2020 | 2020 | DDPM 擴散模型 |
| Kaplan 2020 | 2020 | 神經語言模型 scaling law |
| Hoffmann 2022 | 2022 | Chinchilla 最優算力分配 |

## 總結與自學路線 Summary and Study Route

1. 架構即先驗：先分析數據對稱性，再選 CNN／GNN／Transformer；表示學習是逐層粗粒化。
   Architecture is a prior: first analyse the symmetries of the data, then choose CNN / GNN / Transformer; representation learning is layer-by-layer coarse-graining.

2. 優化即動力學：學習率、批量、噪聲共同決定隱式偏置與泛化，不只是收斂速度。
   Optimization is dynamics: learning rate, batch size, and noise jointly determine implicit bias and generalization, not only convergence speed.

3. 生成模型三家族（VAE／GAN／擴散）是似然、樣本質量、採樣成本的三角取捨；score 視角統一擴散與 Langevin。
   The three families of generative models (VAE / GAN / diffusion) are a triangular trade-off among likelihood, sample quality, and sampling cost; the score viewpoint unifies diffusion and Langevin dynamics.

4. Scaling law 把算力配置變成可計算的決策，但外推需小規模實驗校準。
   Scaling laws turn compute allocation into a computable decision, but extrapolation needs calibration by small-scale experiments.

5. 自學產出建議：用 PyTorch 從零實現小型 Transformer 與 DDPM 各一，記錄驗證曲線、梯度範數與失敗模式；工具 NumPy、PyTorch、Matplotlib。
   Suggested self-study output: implement one small Transformer and one DDPM from scratch in PyTorch, and record the validation curves, gradient norms, and failure modes; tools: NumPy, PyTorch, Matplotlib.

6. 與物理的橋：重整化群↔表示層級、SDE↔擴散、對稱性↔等變網絡、能量地形↔損失地形——四座橋是本課對物理學生的獨特價值。
   Bridges to physics: renormalization group ↔ representation hierarchy, SDE ↔ diffusion, symmetry ↔ equivariant networks, energy landscape ↔ loss landscape — these four bridges are this course's distinctive value for physics students.

## 工作範例 Worked Examples（手算與量級估算）

### 範例一：參數量與計算量估算

一個 Transformer 層、隱維 $d=1024$：注意力 QKV 與輸出投影約 $4d^2$，前饋網絡（擴展 4 倍）約 $8d^2$，合計約 $12d^2\approx1.26\times10^7$ 參數／層。

One Transformer layer with hidden dimension $d=1024$: attention QKV and the output projection are about $4d^2$, the feed-forward network (expanded 4-fold) is about $8d^2$, for a total of about $12d^2\approx1.26\times10^7$ parameters per layer.

32 層即約 $4\times10^8$ 參數；訓練每 token 約 $6N$ FLOPs（前向 $2N$、反向 $4N$），$N=4\times10^8$ 時每 token 約 $2.4\times10^9$ FLOPs。

32 layers are thus about $4\times10^8$ parameters; training costs about $6N$ FLOPs per token (forward $2N$, backward $4N$), so at $N=4\times10^8$ each token costs about $2.4\times10^9$ FLOPs.

若訓練 $10^{10}$ token，總算力約 $2.4\times10^{19}$ FLOPs；以單卡有效 $10^{14}$ FLOPs/s 計需 $2.4\times10^5$ 秒，約 2.8 天——這就是 scaling 決策的第一性原理算術。

If training on $10^{10}$ tokens, the total compute is about $2.4\times10^{19}$ FLOPs; at an effective $10^{14}$ FLOPs/s on a single GPU this needs $2.4\times10^5$ seconds, about 2.8 days — this is the first-principles arithmetic of scaling decisions.

中文要點：先算參數、再算 FLOPs、最後換算時間與成本；任何「加大模型」的提議都必須過這三關。

Key point in Chinese: first compute the parameters, then the FLOPs, and finally convert to time and cost; any proposal to “enlarge the model” must pass these three gates.

記憶體同理：Adam 訓練每參數需權重、梯度、一階矩、二階矩共約 16 bytes（混合精度），$4\times10^8$ 參數即約 6.4 GB，尚未計激活值。

Memory likewise: Adam training needs weights, gradients, first moment, and second moment per parameter, about 16 bytes in total (mixed precision), so $4\times10^8$ parameters are about 6.4 GB, not yet counting activations.

### 範例二：學習率與穩定邊界

二次損失 $\mathcal{L}=\frac{1}{2}\lambda\theta^2$ 上梯度下降：$\theta_{t+1}=(1-\eta\lambda)\theta_t$，收斂條件 $|1-\eta\lambda|<1$，即 $\eta<2/\lambda$。

Gradient descent on the quadratic loss $\mathcal{L}=\frac{1}{2}\lambda\theta^2$: $\theta_{t+1}=(1-\eta\lambda)\theta_t$, with convergence condition $|1-\eta\lambda|<1$, that is, $\eta<2/\lambda$.

曲率 $\lambda$ 最大方向決定學習率上限；病態條件數（$\lambda_{\max}/\lambda_{\min}$ 大）使單一學習率兩難——這正是預條件子與 Adam 逐參數縮放的存在理由。

The direction of maximum curvature $\lambda$ determines the upper limit on the learning rate; an ill-conditioned condition number ($\lambda_{\max}/\lambda_{\min}$ large) puts a single learning rate in a dilemma — this is precisely the reason for preconditioners and Adam's per-parameter scaling.

學習率預熱（warmup）的機制：訓練初期梯度統計劇變，先小步讓二階矩估計穩定，再升至目標學習率。

Mechanism of learning-rate warmup: early in training the gradient statistics change drastically, so take small steps first to let the second-moment estimate stabilize, then rise to the target learning rate.

餘弦退火把學習率降至近零，等價於逐步減小 SGD 噪聲溫度，讓參數沉降到盆地底部——與模擬退火同構。

Cosine annealing lowers the learning rate to near zero, equivalent to gradually reducing the SGD noise temperature and letting the parameters settle to the bottom of the basin — isomorphic to simulated annealing.

實務診斷：損失出現尖峰先查學習率是否越過穩定邊界，再查數據異常批次。

Practical diagnosis: when the loss spikes, first check whether the learning rate has crossed the stability boundary, then check for anomalous data batches.

### 範例三：注意力成本與長上下文

序列長 $n=8192$、$d=1024$：注意力分數矩陣 $n^2=6.7\times10^7$ 元素／頭，計算量約 $2n^2d\approx1.4\times10^{11}$ FLOPs／層，遠超參數項。

Sequence length $n=8192$, $d=1024$: the attention score matrix has $n^2=6.7\times10^7$ elements per head, and the computation is about $2n^2d\approx1.4\times10^{11}$ FLOPs per layer, far exceeding the parameter term.

這解釋了 FlashAttention（分塊計算、避免物化 $n^2$ 矩陣）與滑動窗口、稀疏注意力的價值：瓶頸在記憶體搬運而非算術。

This explains the value of FlashAttention (tiled computation, avoiding materializing the $n^2$ matrix), sliding windows, and sparse attention: the bottleneck is memory movement, not arithmetic.

長上下文的代價是二次的；檢索增強把長文檔壓成短上下文，是以系統架構繞開二次成本。

The cost of long context is quadratic; retrieval augmentation compresses a long document into a short context, circumventing the quadratic cost through system architecture.

中文要點：架構選擇常由成本結構而非表達力決定；先畫成本隨 $n$、$d$、層數的標度圖，再談精度。

Key point in Chinese: architecture choice is often determined by cost structure rather than expressiveness; first draw how cost scales with $n$, $d$, and the number of layers, then talk about accuracy.

### 範例四：擴散採樣步數與質量權衡

DDPM 原始採樣需約 1000 步去噪；DDIM 以非馬爾可夫跳步降至約 50 步質量近似不變；蒸餾（consistency models）進一步壓至個位數步。

Original DDPM sampling needs about 1000 denoising steps; DDIM uses non-Markovian skipping to reduce this to about 50 steps with quality approximately unchanged; distillation (consistency models) further compresses it to a single-digit number of steps.

每步是一次完整網絡前向，採樣成本 = 步數 × 單步成本；生成服務的延遲預算直接限定可用步數。

Each step is one full network forward pass, so sampling cost = number of steps × cost per step; the latency budget of a generation service directly limits the usable number of steps.

引導強度（guidance scale）加大提高條件保真度但壓縮多樣性並引入偽影——與溫度是同一權衡軸的兩個旋鈕。

Increasing the guidance scale improves conditional fidelity but compresses diversity and introduces artefacts — two knobs on the same trade-off axis as temperature.

評估生成質量不能只看 FID：還要查多樣性（召回）、條件對齊與失敗模式樣本。

Evaluating generation quality cannot look only at FID: one must also check diversity (recall), conditional alignment, and samples of failure modes.

物理對照：逆 SDE 積分的步數對應數值積分精度；高階求解器（DPM-Solver）以更少步數達同等精度，與 ODE 求解器理論直接相通。

Physics counterpart: the number of steps in integrating the reverse SDE corresponds to numerical integration accuracy; higher-order solvers (DPM-Solver) achieve the same accuracy in fewer steps, directly connected to ODE solver theory.

### 範例五：過擬合診斷的決策樹

訓練損失降、驗證損失升：經典過擬合，對策是數據擴增、正則、早停或減小模型。

Training loss falls and validation loss rises: classic overfitting; the countermeasures are data augmentation, regularization, early stopping, or a smaller model.

訓練與驗證損失都高：欠擬合或優化失敗，先查學習率與訓練步數，再談模型容量。

Both training and validation loss are high: underfitting or optimization failure; first check the learning rate and number of training steps, then talk about model capacity.

訓練損失不降反震盪：學習率過高或梯度爆炸，查梯度範數曲線與歸一化層。

Training loss does not fall but oscillates instead: the learning rate is too high or gradients are exploding; check the gradient-norm curve and the normalization layers.

驗證指標好但部署失敗：分布漂移，查訓練／部署數據的來源差異與捷徑特徵。

Validation metrics are good but deployment fails: distribution shift; check differences in the sources of training/deployment data and shortcut features.

中文要點：診斷順序是優化→容量→數據→分布；跳過前兩步直接怪數據，是最常見的浪費。

Key point in Chinese: the diagnostic order is optimization → capacity → data → distribution; skipping the first two steps and directly blaming the data is the most common waste.

## 常見誤解與澄清 Common Misconceptions

1. 「參數越多越好」——只在數據與算力同步擴展時成立；固定數據加大模型會進入雙下降峰值區，驗證曲線說了算。
   “More parameters are always better” — this holds only when data and compute scale in sync; enlarging the model with fixed data enters the double-descent peak region, and the validation curve has the final say.

2. 「注意力就是解釋」——注意力權重是路由係數而非因果歸因；高注意力 token 未必是決策依據，需干預實驗驗證。
   “Attention is explanation” — attention weights are routing coefficients, not causal attribution; a high-attention token is not necessarily the basis for the decision, and intervention experiments are needed to verify it.

3. 「生成樣本逼真等於理解世界」——分布擬合不等於因果模型；生成模型對干預問題（do 運算子）無保證。
   “Realistic generated samples equal understanding the world” — fitting a distribution is not a causal model; generative models offer no guarantee for intervention questions (the do operator).

4. 「調參是玄學」——學習率、批量、權重衰減之間有可推導的等價關係（如噪聲溫度 $\eta/B$）；系統化掃描加 scaling 預測可取代隨機試錯。
   “Hyperparameter tuning is mysticism” — there are derivable equivalence relations among learning rate, batch size, and weight decay (such as the noise temperature $\eta/B$); systematic sweeps plus scaling predictions can replace random trial and error.

5. 「預訓練模型拿來即用」——域差距、標籤定義差異、校準漂移都需在目標域驗證；零樣本能力是起點不是終點。
   “A pretrained model can be used as-is” — domain gap, differences in label definitions, and calibration drift all need validation in the target domain; zero-shot ability is a starting point, not an endpoint.

6. 「損失低等於指標好」——交叉熵優化的是似然，業務指標（排序、召回、成本加權錯誤）可能與之背離，必要時直接優化代理指標。
   “Low loss equals good metrics” — cross-entropy optimizes likelihood, and business metrics (ranking, recall, cost-weighted errors) may diverge from it; when necessary, optimize a surrogate metric directly.

## 實驗設計清單 Experiment Checklist

- 固定隨機種子並報告多種子方差；單次運行的小幅提升多半是噪聲。
  Fix the random seed and report variance over multiple seeds; a small improvement in a single run is mostly noise.

- 訓練／驗證／測試嚴格分離，測試集只在最終評估開啟；反覆看測試集等於把它變成驗證集。
  Strictly separate training / validation / test, opening the test set only for the final evaluation; repeatedly looking at the test set turns it into a validation set.

- 記錄數據版本、超參數、算力與失敗運行；不可重現的結果在科學上不存在。
  Record the data version, hyperparameters, compute, and failed runs; an irreproducible result does not exist scientifically.

- 消融實驗逐一移除組件，證明每個設計的邊際貢獻；整體提升不能歸因於單一改動。
  In ablation experiments, remove components one at a time to prove each design's marginal contribution; an overall improvement cannot be attributed to a single change.

- 報告成本（FLOPs、延遲、記憶體）與精度同等重要；帕累托前沿才是完整結論。
  Reporting cost (FLOPs, latency, memory) is as important as accuracy; the Pareto frontier is the complete conclusion.

- 檢查數據洩漏：預訓練語料是否含測試集、特徵是否偷用未來信息——洩漏是深度學習論文最常見的致命傷。
  Check for data leakage: whether the pretraining corpus contains the test set, and whether features secretly use future information — leakage is the most common fatal flaw in deep learning papers.
