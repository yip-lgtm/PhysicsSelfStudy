# MSDM 5055 Deep Learning 深度學習

> HKUST MSDM_5055_Deep_Learning | advanced, requires full undergrad physics + math maturity
> Bilingual 深度自學檔案 · 中英對照：NN architectures 神經網絡架構、Optimization 優化、Generative 生成模型
> 物理學生視角：把網絡看成可微分的參數化函數族，把訓練看成高維非凸能量地形上的動力學。

## 核心心智模型 Core Mental Models（5）

### 1. Representation learning 表示學習：層級特徵而非手工特徵
English: A deep network learns a hierarchy of representations; early layers encode local primitives, later layers compose them into task-relevant abstractions.
中文：深度網絡學的是表示的層級——淺層編碼局部原語（邊緣、音素、短程關聯），深層把原語組合成與任務相關的抽象（物體、語義、長程依賴）。
關鍵不在「層數多」，而在複合函數 $f_L\circ\cdots\circ f_1$ 能以指數級效率表示高振盪／高交互函數：淺層寬網絡需要指數多單元才能逼近的函數，深層可用多項式單元表示（深度分離，depth separation）。
物理類比：重整化群（renormalization group）逐層粗粒化——每層丟棄微觀細節、保留宏觀相關自由度；表示學習就是數據驅動的粗粒化。
判別標準：好的表示使下游任務線性可分；線性探針（linear probe）準確率就是表示質量的操作性定義。

### 2. Inductive bias 歸納偏置：架構即先驗
English: Architecture encodes prior assumptions about structure — locality and translation equivariance in CNNs, permutation equivariance in sets/graphs, content-based routing in attention.
中文：架構編碼了對數據結構的先驗假設——CNN 的局部性與平移等變性、集合／圖的置換等變性、注意力的內容尋址路由。
沒有免費午餐：偏置正確時樣本效率數量級提升，錯誤時再多數據也補不回來（例如用 MLP 處理圖數據會丟失置換不變性）。
對稱性語言：等變性 $f(g\cdot x)=g\cdot f(x)$ 是物理中對稱性原理在機器學習的直接對應；群等變網絡把 Noether 式思維搬進架構設計。
選架構先問：數據的對稱群是什麼？生成過程的因果／空間／時間結構是什麼？

### 3. Optimization as dynamics 優化即動力學：損失地形與梯度流
English: Training is dynamics on a high-dimensional non-convex loss landscape; gradient descent with noise (SGD) implicitly regularizes toward flat minima.
中文：訓練是高維非凸損失地形上的動力學；帶噪聲的梯度下降（SGD）隱式正則化，偏好平坦極小值（flat minima），這與泛化相關。
學習率不是小參數：它決定離散動力學的穩定邊界與探索尺度，類比數值積分的步長與 CFL 條件。
動量（momentum）與 Adam 是自適應預條件子（preconditioner）：重標度各方向曲率，類比哈密頓動力學的質量矩陣。
過參數化（overparameterization）改變地形拓撲：參數遠多於樣本時，插值解形成連通流形，SGD 在其中選出的解決定泛化。

### 4. Generalization beyond classical theory 超越經典理論的泛化
English: Double descent and benign overfitting show classical bias–variance intuition fails in the interpolating regime; implicit bias of the optimizer selects among infinitely many fitting solutions.
中文：雙下降（double descent）與良性過擬合（benign overfitting）表明，經典偏差—方差直覺在插值區間失效；優化器的隱式偏置在無窮多個擬合解中作出選擇。
測試誤差隨模型規模先降、升至插值閾值峰值、再降——峰值處模型被迫用最「尖銳」的方式擬合噪聲。
神經正切核（NTK）極限：無限寬時訓練等價於核方法，函數演化線性化；有限寬的特徵學習（feature learning）才是深度學習區別於核方法的核心。
實務含義：不要用經典 VC 維直覺選模型大小；驗證集曲線與 scaling law 才是決策依據。

### 5. Generative modelling 生成建模：學分布而非只學邊界
English: Discriminative models learn $p(y\mid x)$; generative models learn $p(x)$ or $p(x\mid y)$, enabling sampling, density estimation, anomaly detection and data augmentation.
中文：判別模型學 $p(y\mid x)$（邊界）；生成模型學 $p(x)$ 或 $p(x\mid y)$（分布本身），因此能採樣、估密度、檢測異常、擴增數據。
三大家族的取捨：VAE 可算似然下界但樣本偏糊；GAN 樣本銳利但訓練不穩且無似然；擴散模型（diffusion）訓練穩定、質量高，但採樣需多步迭代。
物理類比：擴散模型就是把數據分布逐步加噪至高斯（正向 SDE），再學逆時間動力學去噪——與非平衡統計物理的時間反演、score matching 密切相關。
生成能力是表示質量的壓力測試：能生成逼真樣本的模型，必然抓住了數據流形的結構。

## 根本分歧 Fundamental Disagreements（3）

### 分歧一：Scaling 擴展 vs 架構／算法創新
擴展派最強論點：Kaplan 2020 與 Hoffmann 2022 的 scaling law 顯示損失隨參數、數據、算力呈冪律可預測下降；與其手工設計，不如把算力花在規模與數據質量上，湧現能力隨規模出現。
架構派最強論點：冪律指數很淺，純擴展的邊際成本爆炸；注意力之於 RNN、擴散之於 GAN 都是架構躍遷帶來數量級效率，規模是在正確架構上才有效。
裁決方式：看單位算力的損失下降曲線是否被新架構整體平移；歷史上兩者交替主導，爭論本質是資源配置而非真理之爭。

### 分歧二：特徵學習 vs 核／懶惰訓練解釋
核派：NTK 理論（Jacot 2018）證明無限寬網絡訓練等價核回歸，泛化可由核的譜解釋，深度只是核的構造方式。
特徵派：實際網絡在 $\mu$P 參數化下做真正的特徵學習，隱層表示隨訓練大幅改變，這正是遷移學習與少樣本能力的來源，核圖景解釋不了。
裁決方式：測量訓練前後隱層表示的變化量與對齊度；寬度、學習率參數化決定落在哪個區間，兩派各對應一個極限。

### 分歧三：理解（可解釋／因果）vs 預測（黑箱性能）
預測派：只要分布內泛化與校準達標，內部機制不可解釋不構成科學缺陷，物理學也有唯象理論。
理解派：分布漂移、對抗樣本、捷徑學習（shortcut learning）證明黑箱會在部署環境系統性失敗；沒有因果／機制理解就無法預測失效模式，醫療與安全場景不可接受。
裁決方式：看部署分布與訓練分布的距離；距離越大，機制理解的保險價值越高。

## 深度理解問題 Deep Understanding Questions（10）

1. 為什麼深度能以指數效率表示某些函數？請用鋸齒函數複合或奇偶函數說明深度分離，並指出它不保證可學習性。
2. CNN 的平移等變性在何處被打破（填充、步幅、下採樣）？打破等變性為何有時反而有益？
3. 為什麼 SGD 的噪聲偏好平坦極小值？學習率與批量大小如何共同決定隱式正則化強度？
4. 雙下降的峰值為何出現在插值閾值？過了閾值後測試誤差為何再降？
5. 殘差連接（residual connection）如何改變梯度流與有效深度？為何深層 ResNet 可視為淺層網絡的集成？
6. 自注意力為何是置換等變的？位置編碼如何注入順序信息，代價是什麼？
7. VAE 的 ELBO 中重構項與 KL 項如何對應率失真（rate–distortion）權衡？後驗坍塌（posterior collapse）何時發生？
8. 擴散模型的 score function 與 Langevin 動力學有何關係？為何去噪訓練等價於 score matching？
9. BatchNorm 的真正作用是減輕內部協變量偏移，還是平滑損失地形？如何設計實驗區分？
10. 給定固定算力預算，如何用 scaling law 在參數與數據之間分配？數據重複多輪何時開始收益遞減？

## Deep Dive 1：NN Architectures 神經網絡架構

| English | 中文 | Role 角色 | Limitation 限制 |
|---|---|---|---|
| MLP 多層感知機 | 全連接網絡 | 通用逼近基線 | 無結構先驗，樣本效率低 |
| CNN 卷積網絡 | 卷積神經網絡 | 局部性＋平移等變 | 長程依賴需深層堆疊 |
| RNN/LSTM | 循環網絡 | 序列狀態傳遞 | 串行訓練、梯度消失 |
| Transformer | 注意力架構 | 內容尋址、並行 | 注意力 $O(n^2)$ 成本 |
| GNN 圖網絡 | 圖神經網絡 | 置換等變消息傳遞 | 過平滑（oversmoothing） |

核心方程——一層網絡與注意力：

$$h^{(l+1)}=\sigma\!\left(W^{(l)}h^{(l)}+b^{(l)}\right),\qquad \mathrm{Attn}(Q,K,V)=\mathrm{softmax}\!\left(\frac{QK^{\top}}{\sqrt{d_k}}\right)V$$

中文解讀：$\sqrt{d_k}$ 縮放防止點積過大使 softmax 飽和、梯度消失；多頭注意力讓不同子空間並行做不同關係的尋址。
Vaswani 2017 的 Transformer 以純注意力取代循環，訓練並行化是其規模化的前提；He 2016 的 ResNet 用恆等捷徑使百層以上訓練成為可能。
架構演化主線：手工先驗（CNN）→ 弱先驗＋大數據（ViT，Dosovitskiy 2021）→ 先驗由預訓練數據學得（基礎模型）。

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

$$\theta_{t+1}=\theta_t-\eta\,\nabla_\theta \mathcal{L}(\theta_t),\qquad \mathcal{L}=-\frac{1}{N}\sum_{i=1}^{N}\log p_\theta(y_i\mid x_i)+\lambda\lVert\theta\rVert^2$$

中文解讀：交叉熵是負對數似然，最小化它等價最大似然；$\lambda$ 控制先驗強度（高斯先驗的 MAP 估計）。
Kingma 2015 的 Adam 結合一階矩與二階矩估計；Loshchilov 2019 指出 AdamW 解耦權重衰減才與 L2 等價。
梯度消失／爆炸是雅可比矩陣連乘的譜問題：初始化（He 初始化按 fan-in 縮放方差）與歸一化層共同把譜半徑維持在 1 附近。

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

$$\log p_\theta(x)\ge \mathbb{E}_{q_\phi(z\mid x)}[\log p_\theta(x\mid z)]-D_{\mathrm{KL}}\!\left(q_\phi(z\mid x)\,\Vert\,p(z)\right)$$

$$\mathcal{L}_{\mathrm{diff}}=\mathbb{E}_{t,x_0,\epsilon}\left\lVert\epsilon-\epsilon_\theta\!\left(\sqrt{\bar\alpha_t}x_0+\sqrt{1-\bar\alpha_t}\,\epsilon,\,t\right)\right\rVert^2$$

中文解讀：ELBO 第一項重構、第二項把後驗拉向先驗；擴散目標只需網絡預測所加噪聲 $\epsilon$，等價於估計 score $\nabla_x\log p_t(x)$。
Goodfellow 2014 的 GAN 把生成寫成極小極大博弈；Ho 2020 的 DDPM 使擴散在圖像質量上反超 GAN；Song 2021 用 SDE 統一了擴散與 score matching。
條件生成（classifier-free guidance）以放大條件與無條件 score 之差換取保真度，代價是多樣性下降——與溫度採樣同一權衡軸。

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

$$L(N,D)=E+\frac{A}{N^{\alpha}}+\frac{B}{D^{\beta}}$$

中文解讀：$N$ 參數、$D$ 數據 token、$E$ 不可約熵；最優配置下 $N$ 與 $D$ 應同比例增長，早期大模型普遍訓練不足。
Belkin 2019 提出雙下降統一圖景；Nakkiran 2020 顯示它隨訓練步數與數據量同樣出現（epoch-wise 雙下降）。
自監督預訓練把標註瓶頸轉化為算力瓶頸：掩碼建模（BERT/MAE）與對比學習（SimCLR）是兩條主線，前者重構、後者拉近正例推遠負例。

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

$$\mathcal{L}=\mathcal{L}_{\mathrm{data}}+\lambda\,\frac{1}{M}\sum_{j=1}^{M}\left\lVert\mathcal{N}[u_\theta](x_j)-f(x_j)\right\rVert^2$$

中文解讀：$\mathcal{N}$ 是微分算子；自動微分提供解析導數，網絡在配點上同時擬合數據與物理律——這是物理先驗與數據驅動的混合。
邊界清單：分布外泛化無保證、對抗擾動脆弱、校準隨規模改善但不自動、訓練碳成本、數據版權與偏見繼承。
開放問題：推理時計算（test-time compute）的擴展律、世界模型與規劃、神經符號混合、以及小數據下超越預訓練範式的方法。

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
但表示存在不保證梯度下降找得到：高頻函數的梯度信號弱（譜偏差，spectral bias），網絡先學低頻成分。
結論：架構給出假設空間，優化與數據決定實際到達的子集；三者缺一不可。

## 詳解 2：等變性在哪裡被打破
卷積本身平移等變；零填充在邊界注入絕對位置信息，步幅下採樣使等變性只剩子群（步幅倍數的平移）。
打破有時有益：分類需要位置敏感性時，填充提供的邊界線索被網絡利用——這解釋了 CNN 能學到絕對位置。
設計原則：先決定任務需要等變還是 不變（invariance），再決定在哪一層用池化把等變轉成不變。

## 詳解 3：SGD 噪聲與平坦極小
小批量梯度噪聲近似各向異性擴散，擴散強度正比 $\eta/B$（學習率／批量）；尖銳極小盆地窄，噪聲把參數踢出，平坦盆地容得下擴散。
因此增大批量而不調學習率等於減弱隱式正則化，常需線性縮放學習率補償（Goyal 2017）。
平坦與泛化的相關性有反例（重參數化可任意改變銳度），故它是啟發式而非定理。

## 詳解 4：雙下降峰值的來源
插值閾值處參數剛好夠擬合含噪標籤，解被迫以大範數、高頻方式穿過每個噪聲點，方差爆炸。
參數再增，插值解集合變大，隱式偏置（最小範數傾向）選出更平滑的解，測試誤差再降。
數據增強、標籤平滑、早停都能壓低峰值——它們都在削弱「被迫擬合噪聲」的程度。

## 詳解 5：殘差連接與梯度流
殘差塊 $y=x+F(x)$ 的雅可比是 $I+\partial F/\partial x$，連乘時恆等項保證梯度至少有一條不衰減的通路。
展開深層 ResNet 得到指數多條不同長度的路徑，有效深度（梯度主要流經的路徑長度）遠小於名義深度。
這也解釋了隨機深度（stochastic depth）丟棄整塊仍可訓練：網絡本就是路徑集成。

## 詳解 6：注意力與位置編碼
自注意力對輸入置換等變：打亂 token 順序只打亂輸出順序，內容尋址本身不含順序。
位置編碼（正弦、學習式、RoPE 旋轉）注入順序；RoPE 把相對位置編進 QK 旋轉，外推長度優於絕對編碼。
代價：位置先驗越強，長度外推與置換結構任務越受限——按數據的順序語義選擇。

## 詳解 7：ELBO 與後驗坍塌
ELBO = 重構似然 − KL；KL 項是潛變量攜帶信息的比特成本，正是率失真權衡中的率。
當解碼器強到能忽略 $z$（如自回歸解碼器）時，最優解令 $q(z\mid x)=p(z)$，KL=0，潛變量無信息——後驗坍塌。
對策：KL 退火、free bits、弱化解碼器；本質是強迫信息經瓶頸流動。

## 詳解 8：Score matching 與 Langevin
Score 是 $\nabla_x\log p(x)$，指向密度上升方向；Langevin 動力學 $x\leftarrow x+\frac{\epsilon}{2}\nabla\log p(x)+\sqrt{\epsilon}\,\xi$ 以它為漂移採樣。
去噪自編碼器學到的正是加噪分布的 score（Vincent 2011）；擴散模型在多個噪聲水平上學 score，再逆向積分。
物理對應：正向加噪是熵增的不可逆過程，學到的逆動力學需要外加信息（網絡參數）支付熱力學代價的隱喻成立但不可字面化。

## 詳解 9：BatchNorm 的真實作用
原始假說「減輕內部協變量偏移」被 Santurkar 2018 反駁：加噪聲人為增大偏移不損害性能；BN 的收益來自平滑損失地形、使梯度更可預測。
實驗設計：比較有／無 BN 時梯度方向變化與有效學習率；控制偏移量獨立變量。
教訓：廣泛使用的技術其流行解釋可以是錯的——機制理解需要干預實驗而非相關觀察。

## 詳解 10：算力分配與數據重複
由 $L(N,D)$ 對算力 $C\approx 6ND$ 做約束優化，得最優 $N,D$ 隨 $C$ 同比例增長（Chinchilla 結論：約 20 token/參數）。
數據重複：Muennighoff 2023 顯示重複至約 4 輪幾乎無損，之後邊際價值快速衰減；數據受限時應加大模型並接受重複。
決策流程：先小規模擬合 scaling 參數，再外推配置，最後以驗證曲線校正——不要直接照搬他人比例。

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
2. 優化即動力學：學習率、批量、噪聲共同決定隱式偏置與泛化，不只是收斂速度。
3. 生成模型三家族（VAE／GAN／擴散）是似然、樣本質量、採樣成本的三角取捨；score 視角統一擴散與 Langevin。
4. Scaling law 把算力配置變成可計算的決策，但外推需小規模實驗校準。
5. 自學產出建議：用 PyTorch 從零實現小型 Transformer 與 DDPM 各一，記錄驗證曲線、梯度範數與失敗模式；工具 NumPy、PyTorch、Matplotlib。
6. 與物理的橋：重整化群↔表示層級、SDE↔擴散、對稱性↔等變網絡、能量地形↔損失地形——四座橋是本課對物理學生的獨特價值。

## 工作範例 Worked Examples（手算與量級估算）

### 範例一：參數量與計算量估算
一個 Transformer 層、隱維 $d=1024$：注意力 QKV 與輸出投影約 $4d^2$，前饋網絡（擴展 4 倍）約 $8d^2$，合計約 $12d^2\approx1.26\times10^7$ 參數／層。
32 層即約 $4\times10^8$ 參數；訓練每 token 約 $6N$ FLOPs（前向 $2N$、反向 $4N$），$N=4\times10^8$ 時每 token 約 $2.4\times10^9$ FLOPs。
若訓練 $10^{10}$ token，總算力約 $2.4\times10^{19}$ FLOPs；以單卡有效 $10^{14}$ FLOPs/s 計需 $2.4\times10^5$ 秒，約 2.8 天——這就是 scaling 決策的第一性原理算術。
中文要點：先算參數、再算 FLOPs、最後換算時間與成本；任何「加大模型」的提議都必須過這三關。
記憶體同理：Adam 訓練每參數需權重、梯度、一階矩、二階矩共約 16 bytes（混合精度），$4\times10^8$ 參數即約 6.4 GB，尚未計激活值。

### 範例二：學習率與穩定邊界
二次損失 $\mathcal{L}=\frac{1}{2}\lambda\theta^2$ 上梯度下降：$\theta_{t+1}=(1-\eta\lambda)\theta_t$，收斂條件 $|1-\eta\lambda|<1$，即 $\eta<2/\lambda$。
曲率 $\lambda$ 最大方向決定學習率上限；病態條件數（$\lambda_{\max}/\lambda_{\min}$ 大）使單一學習率兩難——這正是預條件子與 Adam 逐參數縮放的存在理由。
學習率預熱（warmup）的機制：訓練初期梯度統計劇變，先小步讓二階矩估計穩定，再升至目標學習率。
餘弦退火把學習率降至近零，等價於逐步減小 SGD 噪聲溫度，讓參數沉降到盆地底部——與模擬退火同構。
實務診斷：損失出現尖峰先查學習率是否越過穩定邊界，再查數據異常批次。

### 範例三：注意力成本與長上下文
序列長 $n=8192$、$d=1024$：注意力分數矩陣 $n^2=6.7\times10^7$ 元素／頭，計算量約 $2n^2d\approx1.4\times10^{11}$ FLOPs／層，遠超參數項。
這解釋了 FlashAttention（分塊計算、避免物化 $n^2$ 矩陣）與滑動窗口、稀疏注意力的價值：瓶頸在記憶體搬運而非算術。
長上下文的代價是二次的；檢索增強把長文檔壓成短上下文，是以系統架構繞開二次成本。
中文要點：架構選擇常由成本結構而非表達力決定；先畫成本隨 $n$、$d$、層數的標度圖，再談精度。

### 範例四：擴散採樣步數與質量權衡
DDPM 原始採樣需約 1000 步去噪；DDIM 以非馬爾可夫跳步降至約 50 步質量近似不變；蒸餾（consistency models）進一步壓至個位數步。
每步是一次完整網絡前向，採樣成本 = 步數 × 單步成本；生成服務的延遲預算直接限定可用步數。
引導強度（guidance scale）加大提高條件保真度但壓縮多樣性並引入偽影——與溫度是同一權衡軸的兩個旋鈕。
評估生成質量不能只看 FID：還要查多樣性（召回）、條件對齊與失敗模式樣本。
物理對照：逆 SDE 積分的步數對應數值積分精度；高階求解器（DPM-Solver）以更少步數達同等精度，與 ODE 求解器理論直接相通。

### 範例五：過擬合診斷的決策樹
訓練損失降、驗證損失升：經典過擬合，對策是數據擴增、正則、早停或減小模型。
訓練與驗證損失都高：欠擬合或優化失敗，先查學習率與訓練步數，再談模型容量。
訓練損失不降反震盪：學習率過高或梯度爆炸，查梯度範數曲線與歸一化層。
驗證指標好但部署失敗：分布漂移，查訓練／部署數據的來源差異與捷徑特徵。
中文要點：診斷順序是優化→容量→數據→分布；跳過前兩步直接怪數據，是最常見的浪費。

## 常見誤解與澄清 Common Misconceptions

1. 「參數越多越好」——只在數據與算力同步擴展時成立；固定數據加大模型會進入雙下降峰值區，驗證曲線說了算。
2. 「注意力就是解釋」——注意力權重是路由係數而非因果歸因；高注意力 token 未必是決策依據，需干預實驗驗證。
3. 「生成樣本逼真等於理解世界」——分布擬合不等於因果模型；生成模型對干預問題（do 運算子）無保證。
4. 「調參是玄學」——學習率、批量、權重衰減之間有可推導的等價關係（如噪聲溫度 $\eta/B$）；系統化掃描加 scaling 預測可取代隨機試錯。
5. 「預訓練模型拿來即用」——域差距、標籤定義差異、校準漂移都需在目標域驗證；零樣本能力是起點不是終點。
6. 「損失低等於指標好」——交叉熵優化的是似然，業務指標（排序、召回、成本加權錯誤）可能與之背離，必要時直接優化代理指標。

## 實驗設計清單 Experiment Checklist

- 固定隨機種子並報告多種子方差；單次運行的小幅提升多半是噪聲。
- 訓練／驗證／測試嚴格分離，測試集只在最終評估開啟；反覆看測試集等於把它變成驗證集。
- 記錄數據版本、超參數、算力與失敗運行；不可重現的結果在科學上不存在。
- 消融實驗逐一移除組件，證明每個設計的邊際貢獻；整體提升不能歸因於單一改動。
- 報告成本（FLOPs、延遲、記憶體）與精度同等重要；帕累托前沿才是完整結論。
- 檢查數據洩漏：預訓練語料是否含測試集、特徵是否偷用未來信息——洩漏是深度學習論文最常見的致命傷。
