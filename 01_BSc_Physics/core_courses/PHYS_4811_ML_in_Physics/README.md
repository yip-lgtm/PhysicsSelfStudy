# PHYS 4811 — Machine Learning in Physics 物理中的機器學習

> **Phase 1 BSc Core｜HKUST PHYS 4811｜ML, neural networks, physics-informed models, generative models**
> **機器學習、神經網絡、物理資訊模型與生成模型。Bilingual 深度自學檔案 · 中英對照。**

Machine learning, neural networks, physics-informed models and generative models. A bilingual file for deep self-study, with Chinese and English side by side.

物理學家用機器學習，通常不是為了「取代方程」，而是為了三件事：
一是加速昂貴的模擬（以代理模型 surrogate 代替 DFT 或流體求解器）；
二是從高維數據中提取人眼看不出的結構（粒子對撞事件、材料譜圖）；
三是把已知物理定律當作約束，讓學習在數據稀少時仍不違反守恆律。
本課由神經網絡基礎出發，經優化、物理資訊網絡、生成模型，
最後落到材料、粒子、量子與氣候等物理應用。

When physicists use machine learning, it is usually not in order to "replace equations", but for three things: first, to accelerate expensive simulations (using a surrogate model in place of DFT or a fluid solver); second, to extract from high-dimensional data structure that the human eye cannot see (particle-collision events, materials spectra); and third, to treat known physical laws as constraints, so that learning still does not violate conservation laws when data are scarce. This course starts from the foundations of neural networks, passes through optimization, physics-informed networks and generative models, and finally lands on physical applications in materials, particles, quantum physics and climate.

先修假設 Prerequisites：線性代數（矩陣乘法、特徵值）、微積分與鏈式法則、
概率（條件概率、期望、KL 散度）、Python 與 NumPy 基礎。
若對「梯度」只有一維直覺，應先補多元微積分的梯度與 Jacobian，
否則反向傳播只會停留在口號層面。

Prerequisites assumed: linear algebra (matrix multiplication, eigenvalues), calculus and the chain rule, probability (conditional probability, expectation, KL divergence), and the basics of Python and NumPy. If your intuition for "gradient" is only one-dimensional, you should first fill in the gradient and the Jacobian from multivariable calculus; otherwise backpropagation will remain at the level of a slogan.

| 主線 Theme | 核心問題 Core question | 代表工具 Representative tool |
|---|---|---|
| 神經網絡 | 如何表示複雜函數？ | MLP、CNN、Transformer |
| 優化 | 如何在高維損失地形中下降？ | SGD、Adam、學習率排程 |
| 物理資訊 | 如何把 PDE 寫進損失？ | PINN、Neural ODE |
| 生成模型 | 如何學習整個分布 $P(x)$？ | VAE、GAN、擴散模型 |
| 物理應用 | 模型如何服務真實科學？ | GNN、代理模型、異常檢測 |

## 核心心智模型

### 核心心智模型 1：監督學習是函數逼近 Supervised learning is function approximation

給定樣本 $(x_i,y_i)$，學習就是在函數族 $f_\theta$ 中找參數 $\theta$，
令預測 $f_\theta(x)$ 在未見數據上也接近真值。訓練誤差低只是入場券，
泛化誤差（generalization error）才是科學問題：模型學到的是規律還是噪聲？
物理場景的特殊之處在於真值函數往往由方程定義，數據只是方程的採樣，
所以「函數族是否包含物理上合理的函數」比參數數量更重要。

Given samples $(x_i,y_i)$, learning is finding parameters $\theta$ within a family of functions $f_\theta$, so that the prediction $f_\theta(x)$ is also close to the true value on unseen data. A low training error is only the admission ticket; the generalization error is the scientific question: has the model learned a pattern or noise? What is special about physical settings is that the true function is often defined by an equation, and the data are merely samples of that equation, so "whether the function family contains physically reasonable functions" matters more than the number of parameters.

### 核心心智模型 2：損失地形與優化 Loss landscape and optimization

訓練是把損失 $L(\theta)$ 視為高維地形，用梯度資訊尋找低谷。
地形非凸、有鞍點與平坦區，梯度下降的軌跡本身帶有隱式正則化：
它偏好範數較小、較平坦的解，這是理解過參數化網絡泛化能力的一條線索。
物理類比很有用：學習率 $\eta$ 像時間步長，動量像慣性，權重衰減像阻尼；
但類比有邊界——損失地形隨小批量抽樣而抖動，並非固定勢能面。

Training treats the loss $L(\theta)$ as a high-dimensional landscape and uses gradient information to find a valley. The landscape is non-convex, with saddle points and flat regions, and the trajectory of gradient descent itself carries implicit regularization: it prefers solutions with smaller norm and flatter geometry, which is one clue to understanding the generalization ability of overparameterized networks. The physical analogy is useful: the learning rate $\eta$ is like a time step, momentum is like inertia, and weight decay is like damping; but the analogy has boundaries — the loss landscape jitters with mini-batch sampling and is not a fixed potential-energy surface.

### 核心心智模型 3：萬能逼近與表示學習 Universal approximation and representation

Cybenko 1989 與 Hornik 1991 證明：單隱層網絡配適當非線性激活，
可逼近緊緻集上的任意連續函數。但定理只保證「存在」，不保證寬度合理、訓練可達或泛化良好。
深度網絡的真正優勢是表示效率：層級組合能以指數級較少參數表示振盪、多尺度或組合結構函數。
對物理問題，這對應於多尺度現象——湍流的級聯、材料的層級結構——
淺而寬的網絡要用天文數字寬度才能匹敵深網絡的組合表示。

Cybenko 1989 and Hornik 1991 proved that a single-hidden-layer network with a suitable nonlinear activation can approximate any continuous function on a compact set. But the theorem only guarantees "existence"; it does not guarantee that the width is reasonable, that training can reach it, or that generalization is good. The real advantage of deep networks is representational efficiency: hierarchical composition can represent oscillatory, multiscale or compositional-structure functions with exponentially fewer parameters. For physical problems, this corresponds to multiscale phenomena — the cascade in turbulence, the hierarchical structure of materials — where a shallow, wide network would need an astronomical width to match the compositional representation of a deep network.

### 核心心智模型 4：物理資訊是軟約束 Physics-informed means constrained learning

PINN 把偏微分方程殘差寫進損失，令網絡輸出在數據點之外也近似滿足方程。
這相當於把物理先驗由「硬編碼的求解器」改為「可微分的懲罰項」：
數據少時約束主導，數據多時兩者互相校正。Raissi、Perdikaris 與 Karniadakis 2019
系統化了這一框架。必須清醒：軟約束不保證守恆律精確成立，
質量或能量漂移要靠架構設計（如守恆形式、辛積分結構）或後處理檢查，不能只看損失數值。

A PINN writes the residual of a partial differential equation into the loss, so that the network output approximately satisfies the equation even away from the data points. This amounts to turning the physics prior from a "hard-coded solver" into a "differentiable penalty term": when data are few the constraint dominates, and when data are many the two correct each other. Raissi, Perdikaris and Karniadakis 2019 systematized this framework. One must be clear-headed: a soft constraint does not guarantee that conservation laws hold exactly; mass or energy drift must be handled by architecture design (such as conservation form or symplectic integration structure) or by post-processing checks, and cannot be judged by the loss value alone.

### 核心心智模型 5：生成模型學習分布 Generative models learn distributions

判別模型學 $P(y|x)$，生成模型學 $P(x)$ 本身：給定分布即可採樣新構型、
估計似然、做異常檢測。VAE 以變分下界訓練（Kingma 與 Welling 2014），
GAN 以對抗博弈訓練（Goodfellow 2014），擴散模型學習逆轉逐步加噪（Ho、Jain 與 Abbeel 2020）。
在物理中，生成模型對應統計力學的核心對象——玻爾茲曼分布 $P(x)\propto e^{-E(x)/k_BT}$，
所以「學分布」與「學能量函數」是同一問題的兩面，採樣效率直接決定自由能估計的成敗。

A discriminative model learns $P(y|x)$, while a generative model learns $P(x)$ itself: given the distribution one can sample new configurations, estimate likelihoods, and perform anomaly detection. A VAE is trained with a variational lower bound (Kingma and Welling 2014), a GAN is trained by an adversarial game (Goodfellow 2014), and a diffusion model learns to reverse gradual noising (Ho, Jain and Abbeel 2020). In physics, generative models correspond to the central object of statistical mechanics — the Boltzmann distribution $P(x)\propto e^{-E(x)/k_BT}$ — so "learning the distribution" and "learning the energy function" are two sides of the same problem, and sampling efficiency directly decides the success or failure of free-energy estimation.

## 根本分歧

### 根本分歧 1：連接主義 vs 符號主義 Connectionist vs symbolic

連接主義主張知識存在於大量權重的分布式表示中，由數據學出；
符號主義主張知識應寫成可讀的規則、方程與邏輯。物理學天然偏向符號一方：
牛頓定律、麥克斯韋方程都是符號知識。現代共識是混合：用符號方程提供結構與約束，
用網絡補方程中未知或昂貴的部分（如湍流閉合項、交換關聯泛函）。
爭論的焦點已由「哪個正確」轉為「介面劃在哪裏」——劃得太靠數據，模型不可外推；
劃得太靠方程，未知物理無處安放。

Connectionism holds that knowledge resides in the distributed representation of a large number of weights and is learned from data; symbolism holds that knowledge should be written as readable rules, equations and logic. Physics naturally leans toward the symbolic side: Newton's laws and Maxwell's equations are symbolic knowledge. The modern consensus is a hybrid: use symbolic equations to provide structure and constraints, and use networks to fill in the unknown or expensive parts of the equations (such as turbulence closure terms or the exchange-correlation functional). The focus of the debate has shifted from "which one is correct" to "where the interface is drawn" — drawn too far toward the data, the model cannot extrapolate; drawn too far toward the equations, unknown physics has nowhere to live.

### 根本分歧 2：判別式 vs 生成式 Discriminative vs generative

| 面向 Aspect | 判別式 Discriminative | 生成式 Generative |
|---|---|---|
| 學習對象 | $P(y\mid x)$ 或決策邊界 | $P(x)$ 或 $P(x,y)$ |
| 典型任務 | 分類、迴歸、噴注標記 | 採樣、密度估計、異常檢測 |
| 數據效率 | 標籤充足時高 | 可用無標籤數據 |
| 失敗模式 | 分布外輸入自信地答錯 | 採樣逼真但似然失真 |

粒子物理的異常檢測是典型例子：新物理信號未知，無法訓練分類器，
只能學背景分布 $P(x)$，把低似然事件挑出來再檢查。反之，噴注標記有模擬標籤，
判別式模型直接優化分類精度更划算。

Anomaly detection in particle physics is a typical example: the new-physics signal is unknown, so no classifier can be trained; one can only learn the background distribution $P(x)$ and pick out low-likelihood events for further inspection. Conversely, jet tagging has simulated labels, so a discriminative model that directly optimizes classification accuracy is more worthwhile.

### 根本分歧 3：純數據驅動 vs 物理資訊 Data-driven vs physics-informed

純數據模型在訓練分布內可極準，但外推到新參數區間（如更高雷諾數、更低溫度）常災難性失效，
因為它沒學過守恆律。物理資訊模型以方程殘差約束外推行為，代價是訓練更難：
損失多項權重 $\lambda$ 的平衡、譜偏差導致高頻解學得慢、剛性方程令優化病態。
務實判準：數據覆蓋部署範圍且只需插值，用純數據；需外推、數據稀少或結果要作科學證據，
用物理資訊並報告殘差與守恆誤差，而非只報告測試集分數。

A purely data-driven model can be extremely accurate within the training distribution, but often fails catastrophically when extrapolating to a new parameter regime (such as a higher Reynolds number or a lower temperature), because it has never learned the conservation laws. A physics-informed model constrains extrapolative behaviour with the equation residual, at the cost of harder training: balancing the weights $\lambda$ of the multiple loss terms, spectral bias making high-frequency solutions slow to learn, and stiff equations making the optimization ill-conditioned. The pragmatic criterion is: if the data cover the deployment range and only interpolation is needed, use a purely data-driven model; if extrapolation is needed, data are scarce, or the result is to serve as scientific evidence, use a physics-informed model and report the residual and the conservation error, rather than reporting only the test-set score.

## 深度理解：10 問

1. 為甚麼深度網絡參數多於樣本數，仍能泛化而非必然過擬合？
   Why can a deep network still generalize, rather than necessarily overfitting, when it has more parameters than samples?
2. XOR 問題為何令邏輯迴歸失敗、單隱層 MLP 成功？這與線性可分性有何關係？
   Why does the XOR problem make logistic regression fail but a single-hidden-layer MLP succeed? How is this related to linear separability?
3. 反向傳播如何由鏈式法則得到 $\nabla_w L$？其計算量為何是參數量的線性級？
   How does backpropagation obtain $\nabla_w L$ from the chain rule? Why is its computational cost linear in the number of parameters?
4. ReLU 為何比 sigmoid 更適合深層網絡？它帶來甚麼新問題？
   Why is ReLU better suited to deep networks than sigmoid? What new problems does it bring?
5. PINN 的損失 $L=L_{\rm data}+\lambda L_{\rm PDE}$ 各項如何由自動微分計算？
   How are the terms of the PINN loss $L=L_{\rm data}+\lambda L_{\rm PDE}$ each computed by automatic differentiation?
6. Batch normalization 為何能穩定訓練？它在推理時與訓練時有何不同？
   Why can batch normalization stabilize training? How does it differ between inference and training?
7. VAE 的 ELBO 如何由 Jensen 不等式導出？KL 項的物理意義是甚麼？
   How is the ELBO of a VAE derived from Jensen's inequality? What is the physical meaning of the KL term?
8. Transformer 的注意力為何比 RNN 更擅長長程依賴？代價是甚麼？
   Why is Transformer attention better than an RNN at long-range dependence? What is the cost?
9. 擴散模型為何比 GAN 訓練更穩定？兩者的採樣速度差異從何而來？
   Why is a diffusion model more stable to train than a GAN? Where does the difference in their sampling speeds come from?
10. 譜偏差（spectral bias）是甚麼？它如何影響 PINN 求解高頻或激波問題？
   What is spectral bias? How does it affect a PINN solving high-frequency or shock problems?

## Deep Dive 1：神經網絡基礎 Neural Network Foundations

全連接層做仿射變換加逐元非線性：$\mathbf h=\sigma(W\mathbf x+\mathbf b)$。
沒有 $\sigma$，多層仿射變換塌縮為單層線性映射，深度毫無意義；
非線性使網絡能摺疊輸入空間，把線性不可分的問題變得可分。
Rumelhart、Hinton 與 Williams 1986 把反向傳播推廣至多層網絡，
其本質是反向模式自動微分：先前向保存中間激活，再由輸出端逐層乘 Jacobian 的轉置。

A fully connected layer performs an affine transformation plus an elementwise nonlinearity: $\mathbf h=\sigma(W\mathbf x+\mathbf b)$. Without $\sigma$, multiple layers of affine transformations collapse into a single linear map and depth is meaningless; the nonlinearity lets the network fold the input space, making a linearly inseparable problem separable. Rumelhart, Hinton and Williams 1986 generalized backpropagation to multilayer networks; its essence is reverse-mode automatic differentiation: first the forward pass saves the intermediate activations, then, starting from the output end, the transposes of the Jacobians are multiplied layer by layer.

$$\frac{\partial L}{\partial W^{(l)}}=\boldsymbol\delta^{(l)}\left(\mathbf h^{(l-1)}\right)^{\!\top},\qquad \boldsymbol\delta^{(l)}=\left(W^{(l+1)\top}\boldsymbol\delta^{(l+1)}\right)\odot\sigma'(\mathbf z^{(l)})$$

卷積網絡（CNN）以權重共享編碼平移等變性，循環網絡（RNN）以遞迴編碼序列，
圖神經網絡（GNN）以訊息傳遞編碼置換等變性——架構即先驗：
選架構就是宣告「輸入的哪種對稱性應被尊重」。物理數據的對稱性（旋轉、置換、洛倫茲變換）
若寫進架構，樣本效率可提升數量級；等變網絡正是這一思想的系統化。

Convolutional networks (CNNs) encode translation equivariance through weight sharing, recurrent networks (RNNs) encode sequences through recurrence, and graph neural networks (GNNs) encode permutation equivariance through message passing — architecture is prior: choosing an architecture is declaring "which symmetry of the input should be respected". If the symmetries of physical data (rotation, permutation, Lorentz transformation) are written into the architecture, sample efficiency can improve by orders of magnitude; equivariant networks are precisely the systematization of this idea.

```mermaid
graph TD
    A[Input x] -->|W x + b, sigma| B[Hidden layer 1]
    B -->|W x + b, sigma| C[Hidden layer 2]
    C -->|W x + b| D[Output y hat]
    D --> E[Loss L vs target y]
    E -->|Backprop: chain rule| C
    C -->|Gradients| B
    B -->|Update weights| A
```

## Deep Dive 2：優化 Optimization

隨機梯度下降（SGD）以小批量梯度近似全梯度：
$\theta\leftarrow\theta-\eta\nabla_\theta L_{\rm batch}$，噪聲反而有助逃離尖銳極小。
Adam（Kingma 與 Ba 2015）維護梯度一階矩與二階矩的指數平均，逐參數自適應步長：

Stochastic gradient descent (SGD) approximates the full gradient with a mini-batch gradient: $\theta\leftarrow\theta-\eta\nabla_\theta L_{\rm batch}$, and the noise actually helps escape sharp minima. Adam (Kingma and Ba 2015) maintains exponential averages of the first and second moments of the gradient, adapting the step size per parameter:

$$\theta_{t+1}=\theta_t-\eta\,\frac{\hat m_t}{\sqrt{\hat v_t}+\epsilon}$$

實務要點：學習率排程（warmup、cosine decay）往往比優化器選擇影響更大；
梯度裁剪防止爆炸；權重衰減與早停控制有效容量。物理類比：SGD 像朗之萬動力學，
批量噪聲對應溫度，學習率衰減對應退火——這不只是比喻，
隨機梯度朗之萬動力學（Welling 與 Teh 2011）確實把優化改造成後驗採樣。

Practical points: the learning-rate schedule (warmup, cosine decay) often matters more than the choice of optimizer; gradient clipping prevents explosion; weight decay and early stopping control the effective capacity. The physical analogy: SGD is like Langevin dynamics, the batch noise corresponds to temperature, and learning-rate decay corresponds to annealing — this is not merely a metaphor, since stochastic gradient Langevin dynamics (Welling and Teh 2011) really does turn optimization into posterior sampling.

```mermaid
graph TD
    A[Initialize weights] --> B[Sample mini-batch]
    B --> C[Forward pass, compute loss]
    C --> D[Backward pass, gradients]
    D --> E{Optimizer}
    E -->|SGD + momentum| F[Update step]
    E -->|Adam| G[Adaptive per-parameter step]
    F --> H{Converged or schedule end}
    G --> H
    H -->|No| B
    H -->|Yes| I[Validate on held-out data]
```

## Deep Dive 3：物理資訊神經網絡 Physics-Informed Neural Networks

設 PDE 為 $\mathcal N[u]=0$，邊界與初值條件給定。網絡 $u_\theta(x,t)$ 以座標為輸入、
場值為輸出，自動微分給出 $\partial u_\theta/\partial x$、$\partial^2 u_\theta/\partial t^2$ 等導數，
殘差在大量配點（collocation points）上懲罰：

Suppose the PDE is $\mathcal N[u]=0$, with boundary and initial conditions given. The network $u_\theta(x,t)$ takes coordinates as input and field values as output, and automatic differentiation gives derivatives such as $\partial u_\theta/\partial x$ and $\partial^2 u_\theta/\partial t^2$, with the residual penalized at a large number of collocation points:

$$L(\theta)=\frac{1}{N_d}\sum_i\left|u_\theta(x_i,t_i)-u_i\right|^2+\lambda\frac{1}{N_c}\sum_j\left|\mathcal N[u_\theta](x_j,t_j)\right|^2$$

PINN 的優勢是無網格、易處理逆問題（把未知參數一併訓練，如由溫度場反推熱導率）、
易融合稀疏量測。弱點同樣明確：譜偏差令高頻與激波解收斂慢；
多尺度或長時間問題損失地形病態；$\lambda$ 平衡需要自適應策略。
改進方向包括傅里葉特徵嵌入、區域分解、以及把守恆律寫成架構而非懲罰。

The advantages of a PINN are that it is mesh-free, that it easily handles inverse problems (training unknown parameters jointly, for example inferring thermal conductivity from a temperature field), and that it easily fuses sparse measurements. The weaknesses are equally clear: spectral bias makes high-frequency and shock solutions converge slowly; for multiscale or long-time problems the loss landscape is ill-conditioned; and balancing $\lambda$ requires an adaptive strategy. Directions for improvement include Fourier-feature embedding, domain decomposition, and writing conservation laws into the architecture rather than as a penalty.

```mermaid
graph TD
    A[Input coordinates x, t] --> B[Neural network u theta]
    B --> C[Predicted field u]
    C --> D[Data loss vs measurements]
    B --> E[Auto-diff derivatives]
    E --> F[PDE residual loss]
    D --> G[Total loss = data + lambda PDE]
    F --> G
    G -->|Backprop| B
    F --> H[Inverse problems: train unknown parameters too]
```

## Deep Dive 4：生成模型 Generative Models

VAE 引入潛變量 $z$，以編碼器 $q_\phi(z|x)$ 近似後驗、解碼器 $p_\theta(x|z)$ 重構，
訓練目標是證據下界 ELBO（詳解 7）。GAN 則令生成器與判別器博弈：

A VAE introduces a latent variable $z$, using an encoder $q_\phi(z|x)$ to approximate the posterior and a decoder $p_\theta(x|z)$ to reconstruct, with the evidence lower bound, the ELBO, as the training objective (Solution 7). A GAN, by contrast, sets the generator and the discriminator against each other in a game:

$$\min_G\max_D\;\mathbb E_{x\sim p_{\rm data}}[\log D(x)]+\mathbb E_{z}[\log(1-D(G(z)))]$$

擴散模型定義前向加噪過程 $x_t=\sqrt{\bar\alpha_t}x_0+\sqrt{1-\bar\alpha_t}\,\epsilon$，
網絡學習預測噪聲 $\epsilon_\theta(x_t,t)$，生成即由純噪聲逐步去噪。
三者取捨：VAE 似然可估、樣本偏糊；GAN 樣本銳利、訓練不穩且模式崩塌；
擴散訓練穩定、質量高，但採樣需多步迭代。物理應用中，
生成模型可用於快速模擬探測器響應、採樣分子構型、以及增強稀有事件統計。

A diffusion model defines a forward noising process $x_t=\sqrt{\bar\alpha_t}x_0+\sqrt{1-\bar\alpha_t}\,\epsilon$, and the network learns to predict the noise $\epsilon_\theta(x_t,t)$, so that generation is gradual denoising starting from pure noise. The trade-offs among the three are: for a VAE the likelihood can be estimated but the samples tend to be blurry; GAN samples are sharp but training is unstable and mode collapse occurs; diffusion training is stable and the quality is high, but sampling requires many iterative steps. In physical applications, generative models can be used to simulate detector response quickly, to sample molecular configurations, and to augment the statistics of rare events.

```mermaid
graph TD
    A[Generative models: learn P of x] --> B[VAE: encoder-decoder, ELBO]
    A --> C[GAN: generator vs discriminator]
    A --> D[Diffusion: learn denoising]
    A --> E[Normalizing flow: invertible map]
    B --> F[Latent space, likelihood bound]
    C --> G[Sharp samples, mode collapse risk]
    D --> H[Stable training, slow sampling]
    E --> I[Exact likelihood, constrained architecture]
```

## Deep Dive 5：機器學習的物理應用 ML for Physics Applications

材料科學：圖神經網絡把晶體寫成原子節點與鍵邊，預測形成能、帶隙等性質，
或以機器學習勢（machine-learned potential）代替 DFT 做分子動力學，速度提升數個數量級。
粒子物理：噴注標記、徑跡重建、異常檢測，以及以生成模型加速探測器模擬。
量子物理：變分量子本徵求解（VQE）把參數化量子電路當作「網絡」，
經典優化器調參數求基態；神經網絡量子態則以網絡表示多體波函數振幅。
氣候與流體：代理模型做快速預報與降尺度，物理約束防止能量漂移。
共同的科學紀律是：報告分布外表現、不確定度與守恆誤差，並與傳統求解器對照，
否則高分只是對測試集的過擬合。

Materials science: graph neural networks write a crystal as atomic nodes and bond edges and predict properties such as formation energy and band gap, or a machine-learned potential replaces DFT in molecular dynamics, with a speed-up of several orders of magnitude. Particle physics: jet tagging, track reconstruction, anomaly detection, and accelerating detector simulation with generative models. Quantum physics: the variational quantum eigensolver (VQE) treats a parameterized quantum circuit as a "network", with a classical optimizer adjusting the parameters to find the ground state; neural-network quantum states instead use a network to represent the amplitudes of a many-body wavefunction. Climate and fluids: surrogate models perform fast forecasting and downscaling, with physical constraints preventing energy drift. The common scientific discipline is: report out-of-distribution performance, uncertainty and conservation error, and compare against traditional solvers; otherwise a high score is merely overfitting to the test set.

```mermaid
graph TD
    A[ML in Physics] --> B[Materials]
    A --> C[Particle physics]
    A --> D[Quantum]
    A --> E[Climate and fluids]
    B --> F[GNN for crystals, ML potentials]
    C --> G[Jet tagging, anomaly detection]
    D --> H[VQE, neural quantum states]
    E --> I[Emulators, downscaling]
    F --> J[Check: out-of-distribution, uncertainty, conservation]
    G --> J
    H --> J
    I --> J
```

## 詳解 1：深度與泛化

參數多於樣本時，經典偏差—方差圖像預言過擬合，但實測呈現雙重下降（double descent）：
測試誤差在插值閾值附近先升後降。解釋有多條：梯度下降的隱式正則化偏好小範數／平坦解；
過參數化令優化更容易找到這類解；真實數據的有效維度遠低於名義維度。
這不是「參數越多越好」的許可證：標籤噪聲大或分布偏移時，大模型照樣記住噪聲。
物理數據的啟示是，用對稱性與守恆律削減有效自由度，比單純堆參數更可靠。

When there are more parameters than samples, the classical bias-variance picture predicts overfitting, but measurements show double descent: the test error first rises and then falls near the interpolation threshold. There are several explanations: the implicit regularization of gradient descent prefers small-norm or flat solutions; overparameterization makes it easier for optimization to find such solutions; and the effective dimensionality of real data is far lower than its nominal dimensionality. This is not a licence for "the more parameters the better": when label noise is large or the distribution shifts, a large model will still memorize the noise. The lesson for physical data is that using symmetries and conservation laws to reduce the effective degrees of freedom is more reliable than simply stacking up parameters.

## 詳解 2：XOR 與線性可分

XOR 的四個點 $(0,0)\to0,(0,1)\to1,(1,0)\to1,(1,1)\to0$ 無法被一條直線分開，
邏輯迴歸的決策邊界是線性的，故必然失敗——這正是 Minsky 與 Papert 1969 指出感知機局限的例子。
單隱層 MLP 先把輸入摺疊：兩個隱單元分別偵測「恰有一個輸入為 1」的兩種情形，
輸出層再做 OR 組合，問題在隱表示空間變得線性可分。
教訓是表示學習：深度學習的力量在於自動學出令問題變簡單的座標變換，
這與物理中選對座標（質心系、簡正模）令方程解耦是同一智慧。

The four XOR points $(0,0)\to0,(0,1)\to1,(1,0)\to1,(1,1)\to0$ cannot be separated by a single straight line, and the decision boundary of logistic regression is linear, so it necessarily fails — this is exactly the example with which Minsky and Papert 1969 pointed out the limitations of the perceptron. A single-hidden-layer MLP first folds the input: two hidden units each detect one of the two cases of "exactly one input is 1", and the output layer then combines them with OR, so the problem becomes linearly separable in the hidden representation space. The lesson is representation learning: the power of deep learning lies in automatically learning a coordinate transformation that makes the problem simple, which is the same wisdom as choosing the right coordinates in physics (centre-of-mass frame, normal modes) to decouple the equations.

## 詳解 3：反向傳播的計算量

反向傳播是鏈式法則在計算圖上的系統應用。對每條邊，前向保存激活值，
反向傳遞伴隨變量 $\bar v=\partial L/\partial v$；每個參數的梯度是
「上游伴隨 × 局部導數」，全圖只需一次反向掃描，成本與前向同階，
即 $O(\text{參數數})$，而非逐參數擾動的 $O(\text{參數數}^2)$。
這正是反向模式自動微分適合「多輸入、單輸出」（損失是標量）的原因；
若輸出維度大而輸入少，則應改用前向模式。數值上要注意梯度消失／爆炸：
深層連乘 Jacobian，譜半徑偏離 1 即指數放大或衰減，殘差連接與歸一化正是為此而生。

Backpropagation is the systematic application of the chain rule on a computation graph. For each edge, the forward pass saves the activation value and the backward pass propagates the adjoint variable $\bar v=\partial L/\partial v$; the gradient of each parameter is "the upstream adjoint times the local derivative", and the whole graph needs only one backward sweep, at a cost of the same order as the forward pass, that is, $O(\text{number of parameters})$, rather than the $O(\text{number of parameters}^2)$ of perturbing parameters one by one. This is precisely why reverse-mode automatic differentiation suits "many inputs, one output" (the loss is a scalar); if the output dimensionality is large and there are few inputs, forward mode should be used instead. Numerically, one must watch for vanishing or exploding gradients: multiplying Jacobians through many layers, any departure of the spectral radius from 1 is amplified or attenuated exponentially, and residual connections and normalization exist exactly for this reason.

## 詳解 4：ReLU 對 sigmoid

sigmoid 導數最大 0.25，飽和區近乎零，深層連乘令梯度指數消失，早期層幾乎不學。
ReLU $f(x)=\max(0,x)$ 在正半軸導數恆為 1，梯度暢通，計算便宜，
且輸出稀疏（約半數單元關閉）帶來表示上的分工。代價是「死亡 ReLU」：
單元若長期落在負半軸，梯度恆零、永不復活；Leaky ReLU、ELU、GELU 以小斜率或平滑化緩解。
Glorot、Bordis 與 Bengio 2011 系統論證了整流非線性的優勢。
物理建模時若輸出需光滑導數（如 PINN 的二階殘差），ReLU 的分段線性會令二階導數幾乎處處為零，
應改用 tanh、sin 等光滑激活——激活函數選擇要配合任務的微分階數。

The derivative of the sigmoid has a maximum of 0.25 and is nearly zero in the saturated regions, so multiplying through many layers makes the gradient vanish exponentially and the early layers hardly learn. ReLU, $f(x)=\max(0,x)$, has derivative identically 1 on the positive half-axis, so gradients flow freely, computation is cheap, and the output is sparse (about half the units are switched off), bringing a division of labour in representation. The cost is the "dead ReLU": if a unit stays on the negative half-axis for a long time, its gradient is identically zero and it never revives; Leaky ReLU, ELU and GELU alleviate this with a small slope or with smoothing. Glorot, Bordis and Bengio 2011 systematically argued for the advantages of rectified nonlinearities. When modelling physics, if the output needs smooth derivatives (such as the second-order residual of a PINN), the piecewise linearity of ReLU makes the second derivative zero almost everywhere, so a smooth activation such as tanh or sin should be used instead — the choice of activation function must match the order of differentiation the task requires.

## 詳解 5：PINN 損失的構造

數據項懲罰網絡在量測點與真值的偏差；PDE 項在配點上懲罰方程殘差，
導數由自動微分精確求得（對網絡函數而言），無需有限差分網格。
邊界與初值條件可作額外懲罰項，或以架構硬編碼（如輸出乘距離函數）。
$\lambda$ 決定信任數據還是信任方程：$\lambda$ 太小退化為純迴歸，
太大則訓練被殘差主導、數據被忽略；實務用自適應權重按梯度量級平衡各項。
驗證時必須在獨立網格上報告殘差與守恆誤差，只看訓練損失會高估質量，
因為配點之間殘差可以很大而未被懲罰。

The data term penalizes the deviation of the network from the true values at the measurement points; the PDE term penalizes the equation residual at the collocation points, with derivatives obtained exactly by automatic differentiation (as far as the network function is concerned), with no need for a finite-difference grid. Boundary and initial conditions can be added as extra penalty terms, or hard-coded into the architecture (for example by multiplying the output by a distance function). $\lambda$ decides whether to trust the data or to trust the equation: if $\lambda$ is too small the model degenerates into pure regression, and if it is too large training is dominated by the residual and the data are ignored; in practice adaptive weights balance the terms according to gradient magnitudes. During validation the residual and the conservation error must be reported on an independent grid; looking only at the training loss overestimates the quality, because between collocation points the residual can be large without being penalized.

## 詳解 6：Batch normalization

Ioffe 與 Szegedy 2015 提出的批次歸一化，在每層把激活按小批量均值方差標準化，
再以可學參數 $\gamma,\beta$ 縮放平移：
$\hat x=(x-\mu_B)/\sqrt{\sigma_B^2+\epsilon}$，$y=\gamma\hat x+\beta$。
它令各層輸入分布穩定，容許較大學習率，減輕對初始化的敏感，
並因批量統計噪聲帶來輕微正則化。訓練時用批量統計、推理時用累積的滑動平均，
這一差異在小批量或分布偏移時會造成訓練／推理不一致；
LayerNorm 改為沿特徵維歸一化，不依賴批量大小，成為 Transformer 的標準選擇。

Batch normalization, proposed by Ioffe and Szegedy 2015, standardizes the activations in each layer by the mini-batch mean and variance, then scales and shifts them with learnable parameters $\gamma,\beta$: $\hat x=(x-\mu_B)/\sqrt{\sigma_B^2+\epsilon}$, $y=\gamma\hat x+\beta$. It keeps the input distribution of each layer stable, allows a larger learning rate, reduces sensitivity to initialization, and brings mild regularization through the noise in the batch statistics. During training it uses batch statistics, while during inference it uses accumulated moving averages; this difference causes train/inference inconsistency when batches are small or the distribution shifts; LayerNorm instead normalizes along the feature dimension, does not depend on batch size, and has become the standard choice for the Transformer.

## 詳解 7：ELBO 推導

目標是最大化 $\log p_\theta(x)$，但後驗 $p_\theta(z|x)$ 不可解。
引入近似後驗 $q_\phi(z|x)$，由 Jensen 不等式：

The goal is to maximize $\log p_\theta(x)$, but the posterior $p_\theta(z|x)$ is intractable. Introducing an approximate posterior $q_\phi(z|x)$, by Jensen's inequality:

$$\log p_\theta(x)\ge \mathbb E_{q_\phi(z|x)}[\log p_\theta(x|z)]-D_{\rm KL}\big(q_\phi(z|x)\,\|\,p(z)\big)\equiv\mathrm{ELBO}$$

第一項獎勵重構，第二項懲罰潛分布偏離先驗，相當於資訊瓶頸：
潛變量只能保留重構所需的最少資訊。與統計物理對照，ELBO 正是變分自由能的負值，
KL 項對應相對熵，變分推斷與平均場近似在數學上同源——
這是物理背景學生理解 VAE 最快的橋。重參數化技巧令梯度可穿過採樣，
是訓練可行的關鍵工程細節。

The first term rewards reconstruction and the second penalizes deviation of the latent distribution from the prior, amounting to an information bottleneck: the latent variable may retain only the minimum information needed for reconstruction. Compared with statistical physics, the ELBO is exactly the negative of the variational free energy, the KL term corresponds to relative entropy, and variational inference and the mean-field approximation share the same mathematical origin — this is the fastest bridge for a student with a physics background to understand the VAE. The reparameterization trick lets gradients pass through sampling, and is the key engineering detail that makes training feasible.

## 詳解 8：注意力對 RNN

注意力機制 $\mathrm{Attn}(Q,K,V)=\mathrm{softmax}(QK^\top/\sqrt d)V$
（Vaswani 2017）令每個位置直接與所有位置交互，長程依賴的路徑長度為 $O(1)$；
RNN 須逐步傳遞隱狀態，路徑 $O(n)$，梯度隨距離衰減且無法並行。
代價是注意力計算量 $O(n^2 d)$，長序列昂貴，催生稀疏與線性注意力等改進。
對物理序列（時間序列、事件序列），注意力權重還可作可解釋性線索，
但權重高不等于因果重要，解讀時須以消融實驗驗證。

The attention mechanism $\mathrm{Attn}(Q,K,V)=\mathrm{softmax}(QK^\top/\sqrt d)V$ (Vaswani 2017) lets every position interact directly with all positions, so the path length for long-range dependence is $O(1)$; an RNN must pass the hidden state step by step, with path length $O(n)$, gradients decaying with distance and no parallelism possible. The cost is that attention computation is $O(n^2 d)$, expensive for long sequences, which has given rise to improvements such as sparse and linear attention. For physical sequences (time series, event sequences), attention weights can also serve as a clue to interpretability, but a high weight does not equal causal importance, and interpretation must be verified with ablation experiments.

## 詳解 9：擴散對 GAN 的穩定性

GAN 是鞍點博弈，生成器與判別器的更新互相追逐，梯度信號在判別器過強時消失，
且目標不直接對應似然，模式崩塌（只生成少數模式）難以偵測。
擴散模型的訓練是普通迴歸：給定噪聲級別，預測所加噪聲，均方誤差目標平滑、
梯度穩定，且覆蓋全部模式。代價在採樣：生成需迭代數十至上千步去噪，
GAN 一次前向即得樣本。蒸餾與一致性模型正是為縮短擴散採樣鏈而發展。
物理模擬的快速生成若要求似然與覆蓋，選擴散或流模型；只要求逼真且速度，
GAN 仍有位置，但必須檢查模式覆蓋。

A GAN is a saddle-point game in which the updates of the generator and the discriminator chase each other, the gradient signal disappears when the discriminator is too strong, and the objective does not correspond directly to likelihood, so mode collapse (generating only a few modes) is hard to detect. Training a diffusion model is ordinary regression: given the noise level, predict the noise that was added; the mean-squared-error objective is smooth, the gradients are stable, and all modes are covered. The cost is in sampling: generation requires iterating denoising for tens to over a thousand steps, whereas a GAN produces a sample in a single forward pass. Distillation and consistency models were developed precisely to shorten the diffusion sampling chain. If fast generation for physical simulation requires likelihood and coverage, choose diffusion or flow models; if only realism and speed are required, a GAN still has its place, but mode coverage must be checked.

## 詳解 10：譜偏差

Rahaman 2019 等人證明，神經網絡在梯度下降下先學低頻成分、後學高頻，
收斂速度隨頻率升高而變慢，源於神經正切核（NTK）的特徵值隨頻率衰減。
對 PINN，這意味激波、邊界層、湍流細結構等高頻特徵最難學，
且 PDE 殘差中的高階導數會放大高頻誤差。緩解方法：傅里葉特徵映射
（Tancik 2020）把座標先映射到多頻正弦基，令網絡「看見」高頻；
多尺度架構與區域分解亦有效。反過來，譜偏差也有好處：
它是一種平滑先驗，令網絡對噪聲不敏感，圖像去噪與逆問題正則化正利用這一點。

Rahaman 2019 and others proved that under gradient descent a neural network learns low-frequency components first and high-frequency components later, with the convergence speed slowing as frequency rises, originating in the decay with frequency of the eigenvalues of the neural tangent kernel (NTK). For a PINN, this means that high-frequency features such as shocks, boundary layers and the fine structure of turbulence are the hardest to learn, and the higher-order derivatives in the PDE residual amplify high-frequency errors. Remedies include Fourier feature mapping (Tancik 2020), which first maps the coordinates onto a multi-frequency sinusoidal basis so that the network can "see" high frequencies; multiscale architectures and domain decomposition are also effective. Conversely, spectral bias also has benefits: it is a smoothness prior that makes the network insensitive to noise, which image denoising and regularization of inverse problems exploit precisely.

## 學者與文獻 Scholars and references

| 學者 Scholar | 年份 Year | 貢獻 Contribution |
|---|---|---|
| Minsky & Papert | 1969 | 感知機局限與 XOR |
| Rumelhart, Hinton & Williams | 1986 | 反向傳播 backpropagation |
| Cybenko | 1989 | 萬能逼近定理 |
| Hornik | 1991 | 萬能逼近的一般化 |
| Glorot, Bordis & Bengio | 2011 | 整流非線性 ReLU |
| Kingma & Welling | 2014 | VAE 與 ELBO |
| Goodfellow | 2014 | GAN 生成對抗網絡 |
| Kingma & Ba | 2015 | Adam 優化器 |
| Ioffe & Szegedy | 2015 | Batch normalization |
| Vaswani | 2017 | Transformer 注意力 |
| Raissi, Perdikaris & Karniadakis | 2019 | PINN 物理資訊網絡 |
| Rahaman | 2019 | 譜偏差 spectral bias |
| Ho, Jain & Abbeel | 2020 | 擴散模型 DDPM |
| Tancik | 2020 | 傅里葉特徵映射 |

教材建議 Textbooks：Goodfellow、Bengio 與 Courville《Deep Learning》作主線；
Bishop《Pattern Recognition and Machine Learning》補概率視角；
Karpathy 的課程與 fast.ai 作動手練習。物理應用可追蹤《Reviews of Modern Physics》
的機器學習專題綜述，並以 arXiv 上與自己子領域相關的論文作案例研讀。

Textbook recommendations: Goodfellow, Bengio and Courville, *Deep Learning*, as the main line; Bishop, *Pattern Recognition and Machine Learning*, to supplement the probabilistic viewpoint; Karpathy's course and fast.ai for hands-on practice. For physical applications one can follow the machine-learning review articles in *Reviews of Modern Physics*, and use papers on arXiv related to one's own subfield as case studies.

## 深度總結 Deep insights

1. **網絡是萬能逼近器，泛化才是謎題** — 表示能力從不缺，缺的是選對解的歸納偏置。
   **The network is a universal approximator; generalization is the puzzle** — representational capacity is never lacking; what is lacking is the inductive bias that selects the right solution.
2. **反向傳播只是鏈式法則** — 威力在於反向模式令梯度成本與參數數成線性。
   **Backpropagation is just the chain rule** — its power lies in reverse mode making the gradient cost linear in the number of parameters.
3. **物理資訊是受約束的學習** — 方程由求解器變成可微懲罰，外推行為因此可控。
   **Physics-informed means constrained learning** — the equation changes from a solver into a differentiable penalty, so extrapolative behaviour is controllable.
4. **生成即密度估計** — VAE、GAN、擴散是學 $P(x)$ 的三種取捨，與玻爾茲曼分布同源。
   **Generation is density estimation** — the VAE, the GAN and diffusion are three trade-offs for learning $P(x)$, sharing the same origin as the Boltzmann distribution.
5. **架構即先驗** — 對稱性寫進架構，樣本效率數量級提升；這是物理學家最該貢獻的一課。
   **Architecture is prior** — writing symmetry into the architecture improves sample efficiency by orders of magnitude; this is the lesson physicists should contribute most.

## 自學檢查清單 Self-study checklist

- 能手算兩層網絡的反向傳播，並指出每步的矩陣形狀。
  Can compute backpropagation for a two-layer network by hand, and point out the matrix shape at each step.
- 能解釋學習率過大、過小與批量過小各自的訓練曲線徵兆。
  Can explain the training-curve symptoms of a learning rate that is too large, a learning rate that is too small, and a batch size that is too small, respectively.
- 能為一條簡單 PDE（如熱方程）寫出 PINN 損失並討論 $\lambda$ 的選擇。
  Can write out the PINN loss for a simple PDE (such as the heat equation) and discuss the choice of $\lambda$.
- 能默寫 ELBO 並說明 KL 項與變分自由能的對應。
  Can write the ELBO from memory and explain the correspondence between the KL term and the variational free energy.
- 能比較 VAE、GAN、擴散的似然、覆蓋與採樣速度。
  Can compare the VAE, the GAN and diffusion in terms of likelihood, coverage and sampling speed.
- 做任何物理 ML 項目時，同時報告分布外表現與守恆誤差。
  When doing any physics ML project, reports out-of-distribution performance and conservation error at the same time.

## 附錄：一個完整的物理 ML 工作流 Worked workflow

以「用代理模型加速材料性質預測」為例，走完科學紀律的每一步。
第一步定義問題與基線：目標是由晶體結構預測形成能，基線可以是簡單的組成加權平均，
或已有的經驗公式；沒有基線，就無法判斷網絡的改進是否值得其複雜度。
第二步劃分數據：隨機劃分會高估表現，因為相似結構同時出現在訓練與測試集；
應按化學體系或結構原型分組劃分，模擬真正的新材料外推。
第三步選架構先驗：晶體對平移、旋轉與原子置換不變，圖神經網絡的訊息傳遞
天然編碼置換等變性，距離特徵編碼旋轉不變性，這比把座標攤平成向量餵給 MLP
節省大量樣本。第四步訓練與監控：同時看訓練與驗證曲線、梯度範數與學習率，
驗證誤差上升而訓練誤差下降即過擬合訊號，應早停或加強正則化。
第五步不確定度：用集成模型或蒙特卡洛 dropout 估計預測方差，
把高不確定度的候選送回 DFT 驗證，形成主動學習閉環——
這正是機器學習在科學發現中最有價值的用法：不是取代昂貴計算，
而是指導昂貴計算花在最有資訊量的樣本上。
第六步報告：除了平均絕對誤差，還要報告分組外推誤差、最差分位誤差、
與基線的對照，以及失敗案例的化學特徵。做到這六步，模型才從演示變成工具。

Take "using a surrogate model to accelerate the prediction of materials properties" as an example, and walk through every step of scientific discipline. Step one is to define the problem and the baseline: the goal is to predict the formation energy from the crystal structure, and the baseline can be a simple composition-weighted average or an existing empirical formula; without a baseline, there is no way to judge whether the network's improvement is worth its complexity. Step two is to split the data: a random split overestimates performance, because similar structures appear in both the training and the test sets; the split should instead be grouped by chemical system or structural prototype, simulating extrapolation to genuinely new materials. Step three is to choose the architectural prior: a crystal is invariant under translation, rotation and permutation of atoms, and the message passing of a graph neural network naturally encodes permutation equivariance while distance features encode rotational invariance, which saves a large number of samples compared with flattening the coordinates into a vector and feeding them to an MLP. Step four is training and monitoring: watch the training and validation curves, the gradient norm and the learning rate together; a rising validation error while the training error falls is the signal of overfitting, and one should stop early or strengthen regularization. Step five is uncertainty: use an ensemble of models or Monte Carlo dropout to estimate the prediction variance, and send the candidates with high uncertainty back to DFT for verification, forming an active-learning loop — this is precisely the most valuable use of machine learning in scientific discovery: not replacing expensive computation, but guiding expensive computation to be spent on the most informative samples. Step six is reporting: besides the mean absolute error, also report the grouped extrapolation error, the worst-quantile error, the comparison with the baseline, and the chemical characteristics of the failure cases. Only after these six steps does a model change from a demonstration into a tool.

常見陷阱清單 Pitfalls：數據泄漏（用測試集統計量做標準化）、
標籤定義漂移（不同來源數據的計算設定不一致）、只報最佳種子結果、
把注意力權重當因果解釋、在分布外輸入上不設拒答機制。
物理場景另加兩條：違反守恆律的預測要顯式檢查；
單位與量綱要寫進數據管線，網絡不會自動知道焦耳與電子伏特的差別，
特徵無量綱化（以物理尺度除）往往比標準化更能幫助外推。

A checklist of common pitfalls: data leakage (using test-set statistics for standardization), label-definition drift (inconsistent computational settings for data from different sources), reporting only the best-seed result, treating attention weights as causal explanations, and having no refusal mechanism for out-of-distribution inputs. For physical settings add two more: predictions that violate conservation laws must be checked explicitly; and units and dimensions must be written into the data pipeline, because the network will not automatically know the difference between joules and electronvolts, and nondimensionalizing features (dividing by a physical scale) often helps extrapolation more than standardization does.

## 附錄：術語中英對照 Glossary

| 中文 | English | 一句話定義 |
|---|---|---|
| 泛化 | generalization | 在未見數據上的表現 |
| 過擬合 | overfitting | 記住噪聲而非規律 |
| 正則化 | regularization | 限制有效容量的手段 |
| 歸納偏置 | inductive bias | 架構與算法的先驗偏好 |
| 代理模型 | surrogate model | 代替昂貴模擬的快速近似 |
| 配點 | collocation points | 懲罰 PDE 殘差的座標點 |
| 譜偏差 | spectral bias | 先學低頻、後學高頻的傾向 |
| 模式崩塌 | mode collapse | 生成器只覆蓋少數模式 |
| 主動學習 | active learning | 挑最有資訊量的樣本標註 |
| 分布外 | out-of-distribution | 超出訓練分布的輸入 |
