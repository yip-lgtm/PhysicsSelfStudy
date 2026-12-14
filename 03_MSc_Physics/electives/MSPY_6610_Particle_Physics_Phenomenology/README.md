# MSPY 6610 — Particle Physics Phenomenology 粒子物理現象學

> MSc Physics Elective｜HKUST MSPY 6610｜Standard Model phenomenology, Higgs physics, beyond Standard Model, LHC
> 標準模型現象學、希格斯物理、超越標準模型與大型強子對撞機｜中英對照深度自學檔案

Standard Model phenomenology, Higgs physics, beyond the Standard Model and the Large Hadron Collider | a bilingual, in-depth self-study file.

現象學是理論與實驗之間的翻譯層：拉格朗日量給出耦合與對稱性，截面與分支比把它變成事件數，探測器接受度與本底再決定我們實際看見甚麼。

Phenomenology is the translation layer between theory and experiment: the Lagrangian gives the couplings and symmetries, cross sections and branching ratios turn it into event counts, and detector acceptance and backgrounds then determine what we actually see. Phenomenology is therefore not curve fitting after the fact; it is the disciplined calculation of what a theory would look like inside a real detector.

本課反覆使用一條公式：事件數 $N=\mathcal L\,\sigma\,{\rm BR}\,A\,\epsilon$，其中 $\mathcal L$ 是積分亮度，$A$ 是接受度，$\epsilon$ 是效率。任何「模型被排除」或「異常達 $3\sigma$」的宣稱，都必須能拆回這五個因子，並交代理論、實驗與統計不確定度。

This course repeatedly uses one formula: the number of events is $N=\mathcal L\,\sigma\,{\rm BR}\,A\,\epsilon$, where $\mathcal L$ is the integrated luminosity, $A$ is the acceptance, and $\epsilon$ is the efficiency. Any claim that a model is excluded or that an anomaly reaches $3\sigma$ must be decomposable back into these five factors, with the theoretical, experimental and statistical uncertainties accounted for.

### Bilingual key concepts

| Chinese | English |
|---|---|
| 截面 | cross section |
| 分支比 | branching ratio |
| 積分亮度 | integrated luminosity |
| 部分子分佈函數 | parton distribution function (PDF) |
| 因子化 | factorisation |
| 接受度 | acceptance |
| 效率 | efficiency |
| 本底 | background |
| 控制區 | control region |
| 缺失橫能 | missing transverse energy |
| 噴注 | jet |
| 斜參數 | oblique parameters |
| 耦合修飾子 | coupling modifier |
| 自然性 | naturalness |
| 剖面似然 | profile likelihood |

---

## 核心心智模型

### 核心心智模型 1：截面編碼動力學 Cross sections encode dynamics

微分截面 $d\sigma/dp_T$、角分佈與不變質量譜比總截面攜帶更多資訊：共振峰位置給質量，寬度給耦合，尾部增長給接觸相互作用或新媒介子。對點相互作用，量綱分析給 $\sigma\propto\alpha^2/E^2$ 的標度；偏離標度本身就是新物理線索。

The differential cross section $d\sigma/dp_T$, angular distributions and invariant-mass spectra carry more information than the total cross section: the position of a resonance peak gives the mass, its width gives the coupling, and growth in the tail points to a contact interaction or a new mediator. For a point interaction, dimensional analysis gives the scaling $\sigma\propto\alpha^2/E^2$; departure from that scaling is itself a clue to new physics.

在強子對撞機，硬散射只是故事的一半。部分子亮度決定哪些初態真正可用，膠子在 LHC 能量下極為豐富，這解釋了希格斯膠子融合與強產生超對稱搜尋的優勢。Feynman (1969) 的部分子圖像經 QCD 演化後，仍是現象學的骨架。

At a hadron collider, the hard scattering is only half the story. The parton luminosity determines which initial states are actually available, and gluons are extremely abundant at LHC energies, which explains the advantage of Higgs production by gluon fusion and of strongly produced supersymmetry searches. The parton picture of Feynman (1969), after QCD evolution, remains the skeleton of phenomenology.

### 核心心智模型 2：PDF 是非微擾邊界條件 PDFs as non-perturbative boundary data

部分子分佈函數 $f_i(x,Q^2)$ 表示在解析尺度 $Q$ 下找到動量分數 $x$ 的夸克或膠子的機率密度。低尺度輸入不可由微擾 QCD 計算，必須由深度非彈性散射、Drell-Yan 與噴注數據全球擬合；尺度演化則由 DGLAP 方程可計算。CT18、NNPDF4.0、MSHT20 的差異，反映數據選擇、參數化與不確定度方法。

A parton distribution function $f_i(x,Q^2)$ is the probability density for finding a quark or gluon carrying momentum fraction $x$ at resolution scale $Q$. The low-scale input cannot be calculated in perturbative QCD and must be fitted globally to deep-inelastic scattering, Drell-Yan and jet data; the scale evolution, by contrast, is calculable from the DGLAP equations. The differences among CT18, NNPDF4.0 and MSHT20 reflect data selection, parametrisation and the treatment of uncertainties.

中文要點：PDF 不是質子的靜態照片。提高 $Q^2$ 等於用更短波長探針看質子，會解析出更多海夸克與膠子；同一質子在不同尺度有不同部分子內容，這正是因子化定理的核心。

Key point in Chinese: a PDF is not a static photograph of the proton. Raising $Q^2$ means looking at the proton with a shorter-wavelength probe, resolving more sea quarks and gluons; the same proton has different parton content at different scales, and this is precisely the core of the factorisation theorem.

### 核心心智模型 3：選擇定義搜尋空間 Selection defines the search

觸發器先以 $p_T$、$\eta$ 與隔離條件丟棄絕大多數事件，離線分析再以 $p_T>25$ GeV、$|\eta|<2.5$ 等切割定義信號區。切割提高純度卻可能雕刻本底形狀、引入效率系統誤差，甚至把模型依賴性藏進接受度。

The trigger first discards the vast majority of events using $p_T$, $\eta$ and isolation requirements, and the offline analysis then defines the signal region with cuts such as $p_T>25$ GeV and $|\eta|<2.5$. Cuts raise the purity but can sculpt the background shape, introduce efficiency systematics, and even hide model dependence inside the acceptance.

好的現象學研究必須報告切割前後的信號與本底、控制區外推方法，以及結果對噴注能量尺度、輕子效率與 PDF 的敏感度。沒有這些，$S/\sqrt B$ 只是樂觀上限。

A good phenomenology study must report the signal and background before and after the cuts, the method for extrapolating from control regions, and the sensitivity of the result to the jet energy scale, lepton efficiencies and PDFs. Without these, $S/\sqrt B$ is only an optimistic upper bound.

### 核心心智模型 4：本底拒斥與統計推斷 Backgrounds and inference

發現靈敏度粗略由 $S/\sqrt B$ 估計，但精確推斷使用剖面似然、系統誤差的 nuisance 參數與 look-elsewhere 效應。多變量分析如 BDT 與神經網絡能利用高維相關性提高拒斥，卻也可能學到模擬缺陷；需要數據驅動本底與盲分析保護。

Discovery sensitivity is roughly estimated by $S/\sqrt B$, but precise inference uses the profile likelihood, nuisance parameters for systematic uncertainties, and the look-elsewhere effect. Multivariate analyses such as BDTs and neural networks can exploit high-dimensional correlations to improve background rejection, but they may also learn defects of the simulation; data-driven backgrounds and blind analysis are needed for protection.

Higgs (2012) 年的發現之所以可信，不只因單一通道的顯著度，而是 $\gamma\gamma$、$ZZ^*$、$WW^*$、$\tau\tau$ 與 $bb$ 通道在同一質量附近一致出現。現象學的證據標準是跨通道、跨實驗的一致圖案。

The Higgs discovery of 2012 was credible not only because of the significance in a single channel, but because the $\gamma\gamma$, $ZZ^*$, $WW^*$, $\tau\tau$ and $bb$ channels appeared consistently near the same mass. The evidential standard of phenomenology is a consistent pattern across channels and across experiments.

### 核心心智模型 5：精度與能量互補 Precision complements energy

直接搜尋在質量尺度上推進，精度測量以虛粒子圈效應探測更高尺度。電弱斜參數 $S,T$、緲子 $g-2$、B 介子稀有衰變與希格斯耦合，都能對數十 TeV 新物理敏感，前提是標準模型預測與系統誤差受控。

Direct searches advance in mass scale, while precision measurements probe higher scales through virtual-particle loop effects. The electroweak oblique parameters $S,T$, the muon $g-2$, rare B-meson decays and Higgs couplings can all be sensitive to new physics at tens of TeV, provided the Standard Model predictions and systematic uncertainties are under control.

這解釋了為何 LHC 未發現新粒子不等于新物理不存在：它排除的是特定耦合與衰變假設下的質量區間。自然性論證預期的 TeV 粒子未出現，本身就是需要解釋的數據。

This explains why the LHC not discovering a new particle does not mean new physics does not exist: what it excludes is a mass interval under specific coupling and decay assumptions. The TeV particles expected from naturalness arguments not appearing is itself data that needs explanation.

```mermaid
flowchart LR
    A[拉格朗日量 Lagrangian] --> B[矩陣元 Matrix element]
    B --> C[部分子卷積 PDF convolution]
    C --> D[截面與分支比 Cross section and BR]
    D --> E[簇射與強子化 Shower]
    E --> F[探測器模擬 Detector]
    F --> G[選擇與本底 Selection]
    G --> H[似然推斷 Likelihood]
    H --> I[排除或發現 Exclusion or discovery]
```

---

## 根本分歧

### 根本分歧 1：能量前沿與強度前沿 Energy versus intensity frontier

能量前沿以 LHC 與未來 FCC 直接產生重粒子，優點是模型假設少、質量可重建；缺點是本底龐大、對弱耦合或壓縮譜不敏感。強度前沿以 Belle II、LHCb 與緲子實驗測量稀有過程，透過圈圖與味結構探測高尺度；缺點是解釋依賴有效場論與強子矩陣元。

The energy frontier directly produces heavy particles with the LHC and a future FCC; its advantages are few model assumptions and reconstructable masses, and its disadvantages are enormous backgrounds and insensitivity to weak couplings or compressed spectra. The intensity frontier measures rare processes with Belle II, LHCb and muon experiments, probing high scales through loop diagrams and flavour structure; its disadvantage is that interpretation depends on effective field theory and hadronic matrix elements.

兩者不是競爭關係。B 異常若由 TeV 級 $Z'$ 或輕夸克引起，能量前沿應在相應通道看到共振或缺失能量；若直接搜尋排除，味模型必須調整耦合結構。互補性是現象學設計實驗組合的原則。

The two are not in competition. If the B anomalies are caused by a TeV-scale $Z'$ or a leptoquark, the energy frontier should see a resonance or missing energy in the corresponding channels; if direct searches exclude it, the flavour model must adjust its coupling structure. Complementarity is the principle by which phenomenology designs a portfolio of experiments.

### 根本分歧 2：超對稱與其他自然性方案 SUSY versus alternatives

超對稱由 Wess (1974) 與 Zumino (1974) 系統發展，曾同時提供等級問題解、規範耦合統一與暗物質候選者。LHC 對膠微子與輕味夸克微子的限制已達約 $2.2$ TeV 與 $1.8$ TeV（依衰變假設），電弱產生粒子限制約 $1.2$ TeV，自然性張力上升。

Supersymmetry, developed systematically by Wess (1974) and Zumino (1974), once simultaneously offered a solution to the hierarchy problem, gauge coupling unification and a dark-matter candidate. LHC limits on gluinos and light-flavour squarks have reached about $2.2$ TeV and $1.8$ TeV respectively (depending on decay assumptions), and limits on electroweakly produced particles are about $1.2$ TeV, so the naturalness tension has risen.

複合希格斯把希格斯視為束縛態，以集體對稱性保護質量；額外維度降低引力尺度；小希格斯以集體破缺抵消二次發散。每種方案都在精度數據、味限制與直接搜尋之間付出不同代價。分歧的裁決不是美學，而是哪種方案先給出可重複的信號。

A composite Higgs treats the Higgs as a bound state, protecting its mass with collective symmetry; extra dimensions lower the gravity scale; the little Higgs cancels quadratic divergences through collective breaking. Each scheme pays a different price among precision data, flavour constraints and direct searches. The adjudication of the disagreement is not aesthetics, but which scheme first gives a reproducible signal.

### 根本分歧 3：標準模型足夠，還是自然性要求新物理 Simplicity versus naturalness

一派認為標準模型加暗物質與中微子質量已能描述數據，異常可能來自強子不確定度或統計漲落。另一派指出希格斯質量對普朗克尺度修正極敏感，$m_H^2$ 的自然大小應接近截斷尺度，除非有保護機制；真空穩定性與暗物質亦指向新部門。

One side holds that the Standard Model plus dark matter and neutrino masses already describes the data, and that anomalies may come from hadronic uncertainties or statistical fluctuations. The other side points out that the Higgs mass is extremely sensitive to Planck-scale corrections, that the natural size of $m_H^2$ should be close to the cutoff scale unless there is a protection mechanism, and that vacuum stability and dark matter also point to a new sector.

現象學的成熟立場是把自然性當作先驗而非定理：它指導搜尋優先級，但不能代替證據。$g-2$ 與 B 異常的歷史提醒我們，強子真空極化與味系統誤差足以移動顯著度。

The mature phenomenological stance is to treat naturalness as a prior rather than a theorem: it guides search priorities but cannot replace evidence. The history of $g-2$ and the B anomalies reminds us that hadronic vacuum polarisation and flavour systematics are enough to move a significance.

| 立場 Position | 核心論據 Argument | 可證偽預測 Test |
|---|---|---|
| 能量前沿 Energy | 直接產生、少假設 | 共振、缺失橫能 |
| 強度前沿 Intensity | 圈圖探高尺度 | 稀有衰變偏離 |
| 自然性 Naturalness | 希格斯質量保護 | TeV 伙伴粒子 |
| 最小模型 Minimal | 無確鑿偏離 | 異常隨精度消退 |

```mermaid
graph TD
    A[根本分歧 Disagreements] --> B[能量對強度 Frontier]
    A --> C[SUSY 對替代方案 Models]
    A --> D[簡單對自然 Simplicity]
    B --> B1[LHC 與 FCC]
    B --> B2[Belle II 與 LHCb]
    C --> C1[複合希格斯]
    C --> C2[額外維度]
    D --> D1[g-2]
    D --> D2[B 異常]
```

---

## 深度理解：10 問

1. 如何由部分子亮度計算強子對撞截面？膠子亮度為何在 LHC 主導？
2. PDF 不確定度為何在大 $x$ 與低 $Q^2$ 增長？Hessian 與蒙特卡洛方法有何不同？
3. 希格斯產生為何以膠子融合為主？頂夸克圈與 K 因子如何進入？
4. Drell-Yan 的 NLO K 因子約 $1.2$–$1.3$ 從何而來？尺度不確定度如何估計？
5. anti-$k_T$、$k_T$ 與 Cambridge-Aachen 噴注算法的紅外與共線安全性有何差別？
6. $H\to ZZ^*\to4\ell$ 為何稱黃金通道？低分支比如何被純度補償？
7. 如何由 $\sigma\cdot{\rm BR}$ 抽取 $\kappa$ 耦合？總寬度簡併如何處理？
8. 斜參數 $S,T$ 為何能限制 $\Lambda>10$ TeV 的新物理？
9. 緲子 $g-2$ 偏差應如何解讀？強子貢獻的不確定度扮演甚麼角色？
10. $R_K$、$R_{D^*}$ 與 $P_5'$ 異常指向哪類 Wilson 係數？如何與直接搜尋對照？

1. How is a hadron-collider cross section calculated from the parton luminosity? Why does the gluon luminosity dominate at the LHC?
2. Why do PDF uncertainties grow at large $x$ and low $Q^2$? How do the Hessian and Monte Carlo methods differ?
3. Why is Higgs production dominated by gluon fusion? How do the top-quark loop and the K-factor enter?
4. Where does the NLO K-factor of about $1.2$--$1.3$ for Drell-Yan come from? How is the scale uncertainty estimated?
5. How do the anti-$k_T$, $k_T$ and Cambridge-Aachen jet algorithms differ in infrared and collinear safety?
6. Why is $H\to ZZ^*\to4\ell$ called the golden channel? How is its low branching ratio compensated by purity?
7. How are the $\kappa$ couplings extracted from $\sigma\cdot{\rm BR}$? How is the total-width degeneracy handled?
8. Why can the oblique parameters $S,T$ constrain new physics with $\Lambda>10$ TeV?
9. How should the muon $g-2$ deviation be interpreted? What role does the uncertainty in the hadronic contribution play?
10. Which Wilson coefficients do the $R_K$, $R_{D^*}$ and $P_5'$ anomalies point to? How are they compared with direct searches?

---

## Deep Dive 1：部分子模型與 PDF Parton model and PDFs

深度非彈性散射運動學以 $x=Q^2/(2p\cdot q)$、$y=(p\cdot q)/(p\cdot k)$ 描述。Bjorken 標度近似成立說明核子內有點狀成分；QCD 預測標度破壞由膠子輻射造成，並由 DGLAP 方程定量：

Deep-inelastic scattering kinematics are described by $x=Q^2/(2p\cdot q)$ and $y=(p\cdot q)/(p\cdot k)$. The approximate validity of Bjorken scaling shows that the nucleon contains pointlike constituents; QCD predicts that scaling violations are caused by gluon radiation and quantifies them with the DGLAP equation:

$$\frac{d}{d\ln Q^2}f_i(x,Q^2)=\frac{\alpha_s}{2\pi}\sum_j P_{ij}(x)\otimes f_j(x,Q^2)$$

分裂函數 $P_{qq}$ 與 $P_{qg}$ 描述夸克輻射膠子、膠子分裂為夸克對的機率。因子化把短距離係數函數與長距離 PDF 分開，因子化尺度 $\mu_F$ 的依賴在固定階計算中殘留，成為理論不確定度的一部分。

The splitting functions $P_{qq}$ and $P_{qg}$ describe the probabilities for a quark to radiate a gluon and for a gluon to split into a quark pair. Factorisation separates the short-distance coefficient function from the long-distance PDF, and the dependence on the factorisation scale $\mu_F$ remains in a fixed-order calculation, becoming part of the theoretical uncertainty.

強子截面寫成：

The hadron cross section is written as:

$$\sigma=\int dx_1dx_2\sum_{a,b}f_a(x_1,\mu_F^2)f_b(x_2,\mu_F^2)\,\hat\sigma_{ab}(\hat s=x_1x_2s)$$

在 $Q=100$ GeV，原文表格顯示小 $x$ 膠子 $xg$ 大於價夸克，大 $x$ 則價夸克主導。搜尋 TeV 共振需要大 $x$ PDF，那裏數據稀少、不確定度大；搜尋希格斯需要中 $x$ 膠子，精度較佳。理解 $x$ 區間，是判斷任何 LHC 預測可信度的第一步。

At $Q=100$ GeV, the table in the original text shows that the small-$x$ gluon $xg$ exceeds the valence quarks, while at large $x$ the valence quarks dominate. Searching for a TeV resonance requires large-$x$ PDFs, where data are sparse and uncertainties large; searching for the Higgs requires medium-$x$ gluons, where the precision is better. Understanding the $x$ interval is the first step in judging the credibility of any LHC prediction.

```mermaid
flowchart TD
    A[質子 Proton] --> B[價夸克 Valence]
    A --> C[海夸克 Sea]
    A --> D[膠子 Gluon]
    B --> E[大 x 區間]
    C --> F[小 x 區間]
    D --> F
    E --> G[重共振搜尋]
    F --> H[希格斯與低質量產生]
```

## Deep Dive 2：希格斯現象學 Higgs phenomenology

13 TeV LHC 希格斯產生以膠子融合約 $48.7$ pb 佔 $77\%$，向量玻色子融合約 $3.76$ pb，$WH$ 約 $2.51$ pb，$ZH$ 約 $0.87$ pb，$t\bar tH$ 約 $0.51$ pb。膠子融合經頂夸克圈，QCD 修正大，K 因子可達 $2$–$3$；精確預測需要高階計算與頂質量方案的仔細處理。

Higgs production at the 13 TeV LHC is dominated by gluon fusion at about $48.7$ pb, accounting for $77\%$, with vector-boson fusion about $3.76$ pb, $WH$ about $2.51$ pb, $ZH$ about $0.87$ pb and $t\bar tH$ about $0.51$ pb. Gluon fusion proceeds through a top-quark loop, its QCD corrections are large, and the K-factor can reach $2$--$3$; a precise prediction requires higher-order calculations and careful treatment of the top-mass scheme.

衰變方面 $H\to b\bar b$ 分支比約 $58\%$ 卻被 QCD 本底淹沒；$H\to WW^*$ 約 $21\%$，$H\to\tau\tau$ 約 $6\%$，$H\to\gamma\gamma$ 僅 $0.23\%$ 卻因質量峰窄而靈敏，$H\to ZZ^*\to4\ell$ 分支比約 $0.012\%$ 卻最乾淨。現象學的教訓是分支比不等於發現能力，質量解析度與本底形狀同等重要。

In decay, the $H\to b\bar b$ branching ratio is about $58\%$ yet it is drowned by QCD background; $H\to WW^*$ is about $21\%$, $H\to\tau\tau$ about $6\%$, $H\to\gamma\gamma$ only $0.23\%$ yet sensitive because of its narrow mass peak, and $H\to ZZ^*\to4\ell$ has a branching ratio of about $0.012\%$ yet is the cleanest. The lesson of phenomenology is that branching ratio does not equal discovery power; mass resolution and background shape are equally important.

$\kappa$ 框架以 $\kappa_i$ 縮放標準模型耦合，$\sigma\cdot{\rm BR}\propto\kappa_{\rm prod}^2\kappa_{\rm dec}^2/\kappa_H^2$。目前 $\kappa_W,\kappa_Z$ 精度約 $5\%$，$\kappa_t$ 約 $10\%$，$\kappa_\tau$ 約 $6\%$，均與 1 一致。未來希格斯工廠的目標是把耦合精度推進到百分之一以下，探測複合性尺度。

The $\kappa$ framework scales the Standard Model couplings by $\kappa_i$, with $\sigma\cdot{\rm BR}\propto\kappa_{\rm prod}^2\kappa_{\rm dec}^2/\kappa_H^2$. At present the precision on $\kappa_W,\kappa_Z$ is about $5\%$, on $\kappa_t$ about $10\%$ and on $\kappa_\tau$ about $6\%$, all consistent with 1. The goal of a future Higgs factory is to push coupling precision below one percent and probe the compositeness scale.

希格斯自耦合由雙希格斯產生測量，截面小且干涉敏感；它直接檢驗勢的形狀與電弱相變。單希格斯耦合像檢查勢的曲率，自耦合像檢查勢的三次項，兩者合起來才描繪真空結構。

The Higgs self-coupling is measured through double-Higgs production, whose cross section is small and sensitive to interference; it directly tests the shape of the potential and the electroweak phase transition. Single-Higgs couplings are like checking the curvature of the potential and the self-coupling like checking its cubic term; together they depict the structure of the vacuum.

## Deep Dive 3：新物理搜尋 Searches for new physics

超對稱搜尋依產生方式分強與電弱兩類。膠微子、夸克微子強產生截面大，衰變鏈末端常有最輕超對稱粒子帶走缺失橫能 $E_T^{\rm miss}$；電弱微子截面小，卻是自然性最關心的希格斯微子所在。壓縮譜中可見產物太軟，標準切割失效，需要 ISR 噴注或軟輕子策略。

Supersymmetry searches divide by production mode into strong and electroweak types. Gluinos and squarks have large strong-production cross sections, and the end of the decay chain often has the lightest supersymmetric particle carrying away missing transverse energy $E_T^{\rm miss}$; electroweakinos have small cross sections, yet the higgsino that naturalness cares about most resides there. In a compressed spectrum the visible products are too soft and standard cuts fail, so an ISR-jet or soft-lepton strategy is needed.

暗物質對撞機搜尋以單噴注加缺失能、單光子加缺失能限制媒介子模型；直接探測 XENONnT、PandaX-4T、LZ 把自旋無關截面壓至約 $10^{-48}\ {\rm cm^2}$（$m_\chi\sim30$ GeV 附近）；間接探測以 Fermi-LAT、IceCube、AMS-02 尋找湮滅產物。三條路線測量不同耦合組合，合併解釋必須聲明模型。

Collider dark-matter searches constrain mediator models with monojet plus missing energy and monophoton plus missing energy; direct detection with XENONnT, PandaX-4T and LZ has pushed the spin-independent cross section down to about $10^{-48}\ {\rm cm^2}$ (near $m_\chi\sim30$ GeV); indirect detection with Fermi-LAT, IceCube and AMS-02 looks for annihilation products. The three routes measure different combinations of couplings, and a combined interpretation must state the model.

重共振搜尋覆蓋 $Z'$、$W_R$ 與引力子，雙噴注道給出 $M_{Z'}>4.5$ TeV 量級限制（依耦合）。寬共振、非共振尾部與有效場論算符搜尋互補：新物理未必以窄峰出現，也可能只扭曲高 $p_T$ 尾部。Peskin (1990) 與 Wells (1991) 的斜參數語言，正是把這種尾部效應系統化。

Heavy-resonance searches cover the $Z'$, $W_R$ and the graviton, with the dijet channel giving limits of order $M_{Z'}>4.5$ TeV (depending on the coupling). Wide resonances, non-resonant tails and effective-field-theory operator searches are complementary: new physics need not appear as a narrow peak, but may only distort the high-$p_T$ tail. The oblique-parameter language of Peskin (1990) and Wells (1991) is precisely a systematisation of such tail effects.

```mermaid
graph LR
    A[新物理搜尋 Searches] --> B[直接產生 Direct]
    A --> C[缺失能 Missing energy]
    A --> D[共振 Resonance]
    A --> E[精度偏離 Precision]
    B --> F[SUSY 伙伴]
    C --> G[暗物質]
    D --> H[Z prime]
    E --> I[有效場論 SMEFT]
```

## Deep Dive 4：重味物理 Heavy flavour physics

味物理的威力來自標準模型壓制：圈圖、CKM 小元與 GIM 機制使稀有衰變對新粒子虛效應敏感。$b\to c\tau\nu$ 的 $R_{D^*}$ 標準模型預測約 $0.298\pm0.004$，實驗約 $0.339$，原文記錄約 $3.1\sigma$ 張力；$b\to s\mu^+\mu^-$ 的角觀測量 $P_5'$ 與輕子普適性比 $R_K$ 曾指向 Wilson 係數 $C_9$ 的新物理。

The power of flavour physics comes from Standard Model suppression: loop diagrams, small CKM elements and the GIM mechanism make rare decays sensitive to virtual effects of new particles. For $b\to c\tau\nu$, the Standard Model prediction for $R_{D^*}$ is about $0.298\pm0.004$ and the experimental value about $0.339$, a tension of about $3.1\sigma$ recorded in the original text; the angular observable $P_5'$ in $b\to s\mu^+\mu^-$ and the lepton-universality ratio $R_K$ once pointed to new physics in the Wilson coefficient $C_9$.

有效哈密頓量把短距離物理壓縮為 Wilson 係數，長距離強子矩陣元由格點 QCD 與光錐求和規則計算：

The effective Hamiltonian compresses short-distance physics into Wilson coefficients, while long-distance hadronic matrix elements are calculated with lattice QCD and light-cone sum rules:

$$\mathcal H_{\rm eff}\supset\frac{G_F\alpha}{2\sqrt2\pi}V_{ts}^*V_{tb}C_9\,\bar s\gamma^\mu P_Lb\,\bar\mu\gamma_\mu\mu$$

異常解釋必須同時通過 $B_s$ 混合、$b\to s\gamma$、輕子味破壞與對撞機限制。Cabibbo (1963)、Kobayashi (1973) 與 Maskawa (1973) 的 CKM 圖像至今仍通過單位三角檢驗，說明味新物理若存在，結構必須相當精巧。

An explanation of the anomalies must simultaneously pass $B_s$ mixing, $b\to s\gamma$, lepton-flavour violation and collider constraints. The CKM picture of Cabibbo (1963), Kobayashi (1973) and Maskawa (1973) still passes the unitarity-triangle test today, showing that if flavour new physics exists, its structure must be quite ingenious.

中文提醒：味異常的顯著度常隨強子不確定度處理而變。把 $C_9$ 擬合當作發現證據前，要檢查粲夸克圈的非局域貢獻是否被低估。

Reminder in Chinese: the significance of a flavour anomaly often changes with the treatment of hadronic uncertainties. Before treating a $C_9$ fit as evidence of discovery, check whether the non-local contribution of the charm-quark loop has been underestimated.

## Deep Dive 5：精度檢驗 Precision tests

電弱精度擬合以 $M_Z=91.1876\pm0.0021$ GeV、$\sin^2\theta_W=0.23122\pm0.00003$ 等 LEP 與 SLD 數據為錨。斜參數現值約 $S=0.05\pm0.09$、$T=0.09\pm0.13$，與標準模型一致，限制許多新部門的質量分裂與耦合。$W$ 質量測量的近期爭議說明系統誤差與 PDF 建模可主導結論。

Electroweak precision fits are anchored by LEP and SLD data such as $M_Z=91.1876\pm0.0021$ GeV and $\sin^2\theta_W=0.23122\pm0.00003$. The current oblique parameters are about $S=0.05\pm0.09$ and $T=0.09\pm0.13$, consistent with the Standard Model, constraining the mass splittings and couplings of many new sectors. The recent controversy over the $W$-mass measurement shows that systematics and PDF modelling can dominate the conclusion.

緲子反常磁矩 $a_\mu=(g-2)/2$。原文記錄偏差 $\Delta a_\mu=(2.51\pm0.59)\times10^{-9}$，約 $4.2\sigma$；注意單位是 $10^{-9}$ 而非深度問題中誤寫的 $10^{-3}$。超對稱緲微子約 $500$ GeV、大 $\tan\beta$ 可解釋此量級，但強子真空極化的色散與格點計算若收斂到不同中心值，異常大小會改變。Fermilab 與 J-PARC 實驗把實驗誤差壓低後，理論誤差成為瓶頸。

The muon anomalous magnetic moment is $a_\mu=(g-2)/2$. The original text records a deviation $\Delta a_\mu=(2.51\pm0.59)\times10^{-9}$, about $4.2\sigma$; note that the unit is $10^{-9}$, not the $10^{-3}$ mistakenly written in the deep question. A supersymmetric smuon of about $500$ GeV with large $\tan\beta$ could explain this magnitude, but if the dispersive and lattice calculations of hadronic vacuum polarisation converge to different central values, the size of the anomaly will change. After the Fermilab and J-PARC experiments reduce the experimental error, the theoretical error becomes the bottleneck.

精度現象學的未來是 SMEFT 全球擬合：把希格斯、電弱、味與噴注數據寫成同一組維度六算符係數，檢查偏離圖案是否指向特定紫外模型。Georgi (1984) 的有效場論思想在此成為組織數據的語言。

The future of precision phenomenology is the SMEFT global fit: writing Higgs, electroweak, flavour and jet data in terms of one set of dimension-six operator coefficients, and checking whether the pattern of deviations points to a specific ultraviolet model. The effective-field-theory idea of Georgi (1984) here becomes the language for organising the data.

```mermaid
flowchart TD
    A[精度數據 Precision data] --> B[電弱擬合 EW fit]
    A --> C[g-2]
    A --> D[味觀測量 Flavour]
    A --> E[希格斯耦合 Higgs]
    B --> F[SMEFT 係數]
    C --> F
    D --> F
    E --> F
    F --> G[紫外模型判別 UV discrimination]
```

---

## 詳解 1：部分子亮度

部分子亮度 $d\mathcal L/d\tau=(1/s)\int_\tau^1(dx/x)f_a(x)f_b(\tau/x)$，其中 $\tau=\hat s/s$。截面是亮度與子過程截面的卷積。LHC 質子能量高，希格斯產生所需 $x\sim m_H/\sqrt s\sim0.01$，膠子 PDF 在此區間大，故膠子融合主導；TeV 共振需大 $x$，亮度陡降。

The parton luminosity is $d\mathcal L/d\tau=(1/s)\int_\tau^1(dx/x)f_a(x)f_b(\tau/x)$, where $\tau=\hat s/s$. The cross section is the convolution of the luminosity with the subprocess cross section. The LHC proton energy is high, Higgs production requires $x\sim m_H/\sqrt s\sim0.01$, and the gluon PDF is large in this interval, so gluon fusion dominates; a TeV resonance requires large $x$, where the luminosity falls steeply.

## 詳解 2：PDF 不確定度

大 $x$ 數據點少且受核修正與高扭度效應污染；低 $Q^2$ 非微擾效應與 $\alpha_s$ 不確定度耦合。Hessian 方法以本徵向量傳播 $\chi^2$ 容忍度，蒙特卡洛方法以副本系綜表示機率分佈。兩者給出的不確定帶應互相校驗，而非只挑較小者。

At large $x$ there are few data points and they are contaminated by nuclear corrections and higher-twist effects; at low $Q^2$, non-perturbative effects couple to the $\alpha_s$ uncertainty. The Hessian method propagates a $\chi^2$ tolerance through eigenvectors, while the Monte Carlo method represents the probability distribution with an ensemble of replicas. The uncertainty bands from the two should be cross-checked against each other, rather than picking only the smaller one.

## 詳解 3：希格斯膠子融合

希格斯不直接耦合膠子，經頂夸克三角圈產生；頂 Yukawa 大使圈效應可觀。低能定理把振幅與 $\beta$ 函數聯繫。膠子 PDF 大、$\alpha_s$ 修正大，故 ggH 約 $48$ pb，遠超 VBF 的 $3.8$ pb。有限頂質量效應在高 $p_T$ 區不可忽略。

The Higgs does not couple directly to gluons and is produced through a top-quark triangle loop; the large top Yukawa coupling makes the loop effect appreciable. The low-energy theorem relates the amplitude to the $\beta$ function. The gluon PDF is large and the $\alpha_s$ corrections are large, so ggH is about $48$ pb, far exceeding the $3.8$ pb of VBF. Finite top-mass effects cannot be neglected in the high-$p_T$ region.

## 詳解 4：Drell-Yan K 因子

$K=\sigma_{\rm NLO}/\sigma_{\rm LO}\approx1.2$–$1.3$，來自實膠子輻射與虛修正的部分抵消。K 因子依賴切割、尺度與 PDF 階數，不是普適常數；正確做法是在一致階數下計算，並以重整化與因子化尺度變化估計缺失高階項。

$K=\sigma_{\rm NLO}/\sigma_{\rm LO}\approx1.2$--$1.3$, arising from the partial cancellation of real gluon radiation and virtual corrections. The K-factor depends on the cuts, the scales and the order of the PDF, and is not a universal constant; the correct procedure is to calculate at a consistent order and to estimate the missing higher-order terms by varying the renormalisation and factorisation scales.

## 詳解 5：噴注算法

anti-$k_T$ 以硬粒子為種子形成近圓錐噴注，紅外與共線安全，是 LHC 標準。$k_T$ 先合併軟粒子，對底層事件敏感，適合子結構研究。Cambridge-Aachen 依角度合併，保留輻射歷史。算法選擇影響噴注質量、味標記與本底估計，必須在分析中固定並報告。

Anti-$k_T$ uses hard particles as seeds to form nearly conical jets, is infrared and collinear safe, and is the LHC standard. $k_T$ merges soft particles first, is sensitive to the underlying event, and suits substructure studies. Cambridge-Aachen merges by angle, preserving the radiation history. The choice of algorithm affects the jet mass, flavour tagging and background estimation, and must be fixed and reported in the analysis.

## 詳解 6：黃金通道

$H\to ZZ^*\to4\ell$ 末態全可見，$m_{4\ell}$ 可完全重建，質量峰窄、本底平滑且可由邊帶測量。分支比雖只有約 $0.012\%$，純度與解析度補償統計量，故稱黃金通道。它同時測量質量、自旋宇稱與耦合。

The $H\to ZZ^*\to4\ell$ final state is fully visible, $m_{4\ell}$ can be completely reconstructed, the mass peak is narrow, and the background is smooth and measurable from the sidebands. Although the branching ratio is only about $0.012\%$, the purity and resolution compensate for the statistics, hence the name golden channel. It simultaneously measures the mass, the spin-parity and the couplings.

## 詳解 7：耦合抽取

每個產生—衰變組合測量 $\sigma\cdot{\rm BR}\propto\kappa_i^2\kappa_f^2/\kappa_H^2$。多通道聯合擬合可分開各 $\kappa$，但總寬度 $\kappa_H$ 與不可見衰變簡併；需假設無未測衰變或以離殼希格斯測量寬度。結果精度約 $5$–$10\%$，與標準模型一致。

Each production--decay combination measures $\sigma\cdot{\rm BR}\propto\kappa_i^2\kappa_f^2/\kappa_H^2$. A joint multi-channel fit can separate the individual $\kappa$ values, but the total width $\kappa_H$ is degenerate with invisible decays; one must assume no unmeasured decays or measure the width with off-shell Higgs production. The resulting precision is about $5$--$10\%$, consistent with the Standard Model.

## 詳解 8：電弱精度

$S,T$ 參數化新物理對 $W,Z$ 自能的斜修正。現值與零一致，意味新部門或重、或近簡併、或耦合弱，典型限制 $\Lambda>10$ TeV。精度限制與直接搜尋互補：直接搜尋看產生截面，斜參數看真空極化。

$S,T$ parametrise the oblique corrections of new physics to the $W,Z$ self-energies. Their current values being consistent with zero means the new sector is either heavy, nearly degenerate, or weakly coupled, with a typical constraint $\Lambda>10$ TeV. Precision constraints and direct searches are complementary: direct searches look at production cross sections, while the oblique parameters look at vacuum polarisation.

## 詳解 9：緲子 $g-2$

偏差 $\Delta a_\mu\approx2.5\times10^{-9}$ 若屬實，尺度估計 $\Delta a_\mu\sim(m_\mu/\Lambda)^2$ 指向百 GeV 至 TeV 新物理，超對稱為候選解釋。但強子真空極化是標準模型預測最大不確定來源；格點與色散方法的收斂程度決定異常是否成立。結論應寫成條件式。

If the deviation $\Delta a_\mu\approx2.5\times10^{-9}$ is real, the scale estimate $\Delta a_\mu\sim(m_\mu/\Lambda)^2$ points to new physics from hundreds of GeV to the TeV scale, with supersymmetry as a candidate explanation. But hadronic vacuum polarisation is the largest source of uncertainty in the Standard Model prediction; the degree of convergence between the lattice and dispersive methods decides whether the anomaly stands. The conclusion should be written conditionally.

## 詳解 10：B 異常

$R_K$ 檢驗輕子普適性，$P_5'$ 檢驗角分佈，$R_{D^*}$ 檢驗帶電流 $\tau$ 增強。三者若同源，需要同時影響 $b\to s\ell\ell$ 與 $b\to c\tau\nu$ 的模型，如輕夸克或 $Z'$；此類模型又受 $B_s$ 混合與 LHC 直接搜尋約束。全球擬合的價值在於暴露這種張力。

$R_K$ tests lepton universality, $P_5'$ tests the angular distribution, and $R_{D^*}$ tests the charged-current $\tau$ enhancement. If the three have a common origin, a model is needed that simultaneously affects $b\to s\ell\ell$ and $b\to c\tau\nu$, such as a leptoquark or a $Z'$; such models are in turn constrained by $B_s$ mixing and LHC direct searches. The value of a global fit lies in exposing this tension.

---

## 總結與自學路線 Summary and study route

現象學的核心技能是量級估計加不確定度記帳：先以 $N=\mathcal L\sigma{\rm BR}A\epsilon$ 判斷通道是否可行，再以 PDF、尺度、本底與系統誤差判斷結論是否穩健。

The core skill of phenomenology is order-of-magnitude estimation plus uncertainty bookkeeping: first use $N=\mathcal L\sigma{\rm BR}A\epsilon$ to judge whether a channel is feasible, then use PDFs, scales, backgrounds and systematics to judge whether the conclusion is robust. Order-of-magnitude first, precision second, claim last.

建議閱讀 Halzen and Martin (1984)《Quarks and Leptons》、Peskin (1990) 的斜參數文獻、Particle Data Group (2024) 評論；工具練習包括以 MadGraph5 產生 $pp\to ZH$、以 Pythia 做簇射、以 Rivet 重現公開分析、以 CheckMATE 重鑄超對稱限制。產出目標：獨立計算 NLO 希格斯截面量級、把一組味異常擬合到 $C_9$、並寫清每個假設如何影響結論。

Recommended reading: Halzen and Martin (1984), *Quarks and Leptons*; the oblique-parameter literature of Peskin (1990); and the Particle Data Group (2024) review. Tool exercises include generating $pp\to ZH$ with MadGraph5, showering with Pythia, reproducing a published analysis with Rivet, and recasting supersymmetry limits with CheckMATE. The output goals are: independently calculate the order of magnitude of the NLO Higgs cross section, fit a set of flavour anomalies to $C_9$, and write clearly how each assumption affects the conclusion.

保留原文事實時要注意年份：截面、限制與異常顯著度都隨數據更新。現象學教材的價值不在記住某年的 $3\sigma$，而在學會當數字改變時，推理鏈哪一環需要重算。

When retaining the facts of the original text, note the years: cross sections, limits and anomaly significances all update with the data. The value of a phenomenology textbook is not in remembering some year's $3\sigma$, but in learning which link of the reasoning chain must be recalculated when the numbers change.

---

## 附錄 A：量級推算工作坊 Order-of-magnitude workshop

以下練習把截面、亮度與靈敏度連成可檢查的數字鏈。

The following exercises connect cross sections, luminosity and sensitivity into a checkable chain of numbers.

### A1 希格斯事例數

LHC 積分亮度取 $140\ {\rm fb^{-1}}$，ggH 截面約 $48.7$ pb，
產生事例約 $48.7\times140\times1000\approx6.8\times10^6$ 個希格斯。
$H\to\gamma\gamma$ 分支比 $0.23\%$，衰變事例約 $1.6\times10^4$，
再乘接受度與效率後仍有數千事例，足以在連續本底上擬合窄峰。
中文檢查：pb 與 fb$^{-1}$ 相乘時注意 $1\ {\rm pb}=1000\ {\rm fb}$。

Taking the LHC integrated luminosity as $140\ {\rm fb^{-1}}$ and the ggH cross section as about $48.7$ pb, the number of Higgs bosons produced is about $48.7\times140\times1000\approx6.8\times10^6$. The $H\to\gamma\gamma$ branching ratio is $0.23\%$, giving about $1.6\times10^4$ decay events, and after multiplying by acceptance and efficiency there are still several thousand events, enough to fit a narrow peak on a continuum background. Check in Chinese: when multiplying pb by fb$^{-1}$, note that $1\ {\rm pb}=1000\ {\rm fb}$.

### A2 黃金通道統計

$H\to ZZ^*\to4\ell$ 分支比約 $0.012\%$，
同樣亮度下產生衰變事例約 $8\times10^2$，
接受度後約數百事例。統計雖少，本底極低且質量可完全重建，
故每事例資訊量遠高於 $H\to b\bar b$ 通道。
現象學比較通道時應比較 $S/\sqrt B$ 與質量解析度，而非只比分支比。

The $H\to ZZ^*\to4\ell$ branching ratio is about $0.012\%$, so at the same luminosity the number of produced decay events is about $8\times10^2$, and after acceptance about several hundred events. Although the statistics are small, the background is extremely low and the mass can be completely reconstructed, so the information per event is far higher than in the $H\to b\bar b$ channel. When comparing channels, phenomenology should compare $S/\sqrt B$ and mass resolution, not branching ratio alone.

### A3 共振寬度與耦合

窄共振峰高約 $\sigma_{\rm peak}\propto\Gamma_i\Gamma_f/(M^2\Gamma_{\rm tot}^2)$。
若總寬度由不可見衰變主導，可見峰高被壓低，
直接搜尋限制隨之放寬。報告 $Z'$ 質量限制時必須同時報告耦合與寬度假設，
否則數字不可移植到其他模型。

The peak height of a narrow resonance is about $\sigma_{\rm peak}\propto\Gamma_i\Gamma_f/(M^2\Gamma_{\rm tot}^2)$. If the total width is dominated by invisible decays, the visible peak height is suppressed and direct-search limits relax accordingly. When reporting a $Z'$ mass limit, the coupling and width assumptions must be reported at the same time, otherwise the number cannot be transferred to other models.

### A4 自然性量級

頂夸克圈對希格斯質量平方的修正量級
$\delta m_H^2\sim-(3y_t^2/8\pi^2)\Lambda^2$。
若截斷 $\Lambda=10$ TeV，修正遠大於 $(125\ {\rm GeV})^2$，
需要抵消或新對稱性。此估算說明自然性論證的來源，
也說明它依賴截斷與紫外完成假設，不是實驗定理。

The top-quark loop correction to the Higgs mass squared is of order $\delta m_H^2\sim-(3y_t^2/8\pi^2)\Lambda^2$. If the cutoff is $\Lambda=10$ TeV, the correction is far larger than $(125\ {\rm GeV})^2$, requiring cancellation or a new symmetry. This estimate explains the origin of the naturalness argument, and also shows that it depends on assumptions about the cutoff and the ultraviolet completion, and is not an experimental theorem.

### A5 精度探測尺度

維度六算符效應約 $(E/\Lambda)^2$ 或 $(v/\Lambda)^2$。
若希格斯耦合測量精度達 $1\%$，對應 $\Lambda$ 可達數 TeV 至十 TeV 量級，
依算符係數而定。精度前沿的價值正在於以低能量高統計探測高尺度，
但解釋時必須處理算符混合與強子不確定度。

The effect of a dimension-six operator is about $(E/\Lambda)^2$ or $(v/\Lambda)^2$. If Higgs coupling measurements reach $1\%$ precision, the corresponding $\Lambda$ can reach the range from several TeV to ten TeV, depending on the operator coefficient. The value of the precision frontier lies precisely in probing a high scale with low-energy, high-statistics measurements, but interpretation must handle operator mixing and hadronic uncertainties.

## 附錄 B：常見誤解與修正 Common pitfalls

- 誤解：未發現等於不存在。修正：排除只覆蓋聲明的質量、耦合與衰變假設。
- 誤解：$3\sigma$ 等於發現。修正：需計入 look-elsewhere 效應、
  系統誤差與跨通道一致性，發現標準通常為 $5\sigma$。
- 誤解：PDF 是質子內粒子數的固定清單。修正：PDF 依解析尺度 $Q^2$ 演化。
- 誤解：K 因子可隨意乘到任何切割。修正：K 因子依賴切割、尺度與階數一致性。
- 誤解：多變量分析自動更可信。修正：它可能學習模擬缺陷，
  需要控制區與數據驅動本底驗證。
- 誤解：異常顯著度是模型證據的全部。修正：全球擬合須同時通過
  味、電弱、對撞機與暗物質限制。

- Misconception: not discovered equals does not exist. Correction: an exclusion covers only the stated mass, coupling and decay assumptions.
- Misconception: $3\sigma$ equals discovery. Correction: the look-elsewhere effect, systematic uncertainties and cross-channel consistency must be included; the discovery standard is usually $5\sigma$.
- Misconception: a PDF is a fixed list of the particles inside the proton. Correction: PDFs evolve with the resolution scale $Q^2$.
- Misconception: a K-factor can be multiplied onto any cuts at will. Correction: the K-factor depends on the cuts, the scales and consistency of order.
- Misconception: a multivariate analysis is automatically more credible. Correction: it may learn defects of the simulation and needs validation with control regions and data-driven backgrounds.
- Misconception: an anomaly significance is the whole of the evidence for a model. Correction: a global fit must simultaneously pass flavour, electroweak, collider and dark-matter constraints.

## 附錄 C：自學檢查表 Study checklist

1. 能否由 $N=\mathcal L\sigma{\rm BR}A\epsilon$ 估計任一通道事例數？
2. 能否判斷給定過程所需的 PDF $x$ 區間與主導初態？
3. 能否解釋 DGLAP 演化與因子化尺度的物理意義？
4. 能否比較 ggH、VBF、VH、ttH 的標籤與本底？
5. 能否由 $\kappa$ 擬合結果推斷複合性或混合模型限制？
6. 能否為超對稱壓縮譜設計不同於標準缺失能搜尋的策略？
7. 能否把 B 異常寫成 Wilson 係數並列出伴隨限制？
8. 能否說明 $g-2$ 結論對強子真空極化輸入的依賴？

1. Can you estimate the number of events in any channel from $N=\mathcal L\sigma{\rm BR}A\epsilon$?
2. Can you judge the PDF $x$ interval and the dominant initial state required for a given process?
3. Can you explain the physical meaning of DGLAP evolution and the factorisation scale?
4. Can you compare the tags and backgrounds of ggH, VBF, VH and ttH?
5. Can you infer constraints on compositeness or mixing models from $\kappa$ fit results?
6. Can you design, for a compressed supersymmetry spectrum, a strategy different from the standard missing-energy search?
7. Can you write the B anomalies in terms of Wilson coefficients and list the accompanying constraints?
8. Can you explain the dependence of the $g-2$ conclusion on the hadronic vacuum polarisation input?

完成以上八項後，再練習以 MadGraph5、Pythia 與 Rivet 重現一個公開分析，
把理論預測一路追蹤到探測器層級的選擇效率。

After completing the eight items above, practise reproducing a published analysis with MadGraph5, Pythia and Rivet, tracking the theoretical prediction all the way to the detector-level selection efficiency.

## 附錄 D：分析設計一頁紙 One-page analysis design

設計任何現象學分析前，先在一頁內寫清五件事：
目標模型與參數、信號拓撲與切割、本底來源與控制區、
主導系統誤差與約束方法、統計推斷與盲分析規則。
若五項中有任何一項只能以「模擬會處理」回答，
分析尚未準備好進入數據。現象學的專業性，
正體現在把假設寫在結果之前，而非在結果之後補寫理由。

Before designing any phenomenology analysis, first write five things clearly on one page: the target model and its parameters, the signal topology and cuts, the background sources and control regions, the dominant systematic uncertainties and the method for constraining them, and the statistical inference and blind-analysis rules. If any of the five can only be answered with "the simulation will handle it", the analysis is not yet ready to enter the data. The professionalism of phenomenology shows precisely in writing the assumptions before the result, rather than supplying reasons after it.

## 附錄 E：原文重要內容恢復 — 數字表與公式 Restored reference tables

以下把原文（509 行）中被壓縮刪去的數字表、公式與工具清單恢復回來，並修正原文三處錯誤：耦合修飾子的定義、CKM 么正關係的寫法、以及「所有 B 異常都屬 $b\to s\mu^+\mu^-$」的歸類。現象學的數字有保質期，引用時應標明年份與數據集。

The following restores the numerical tables, formulae and tool list that were compressed out of the original text (509 lines), and corrects three errors in the original: the definition of the coupling modifiers, the writing of the CKM unitarity relation, and the classification of "all B anomalies belong to $b\to s\mu^+\mu^-$". Phenomenology numbers have a shelf life; when citing them, the year and the data set should be stated.

### E1 分裂函數與 PDF 數值 Splitting functions and PDF values

DGLAP 演化的領頭階分裂函數為：

The leading-order splitting functions of DGLAP evolution are:

$$P_{qq}(x)=\frac{4}{3}\left[\frac{1+x^2}{(1-x)_+}+\frac{3}{2}\delta(1-x)\right],\qquad P_{qg}(x)=\frac{1}{2}\left[x^2+(1-x)^2\right]$$

其中 $(1-x)_+$ 是 plus 處方，保證夸克數守恆；$P_{gq}$ 與 $P_{gg}$ 描述夸克輻射膠子與膠子自耦合，後者含三膠子頂點，是小 $x$ 膠子快速增長的來源。原文在 $Q=100$ GeV 的 PDF 量級表恢復如下（示意值，精確值依擬合組而異）：

Here $(1-x)_+$ is the plus prescription, ensuring quark-number conservation; $P_{gq}$ and $P_{gg}$ describe a quark radiating a gluon and the gluon self-coupling, the latter containing the triple-gluon vertex and being the source of the rapid growth of the small-$x$ gluon. The original table of PDF magnitudes at $Q=100$ GeV is restored below (illustrative values; precise values vary by fitting group):

| 部分子 Parton | $x=0.01$ | $x=0.1$ | $x=0.5$ |
|---|---|---|---|
| $xu_v$ | $0.3$ | $0.1$ | $0.01$ |
| $xd_v$ | $0.1$ | $0.03$ | $0.003$ |
| $xg$ | $0.5$ | $0.1$ | $0.005$ |

讀表要點：小 $x$ 膠子主導、大 $x$ 價夸克主導，交叉點約在 $x\sim0.1$。希格斯產生所需 $x\sim m_H/\sqrt s\approx0.01$，正落在膠子最豐富處；搜尋 $3$ TeV 共振需 $x\sim0.23$，部分子亮度已陡降一至兩個數量級，且大 $x$ PDF 不確定度可達百分之十以上。CT18、NNPDF4.0、MSHT20 三組全球擬合的差異，來自數據選擇（是否納入 LHC 噴注與頂夸克數據）、參數化靈活性與不確定度方法（Hessian 本徵向量對蒙特卡洛副本系綜）；嚴肅的預測應至少比較兩組 PDF，把組間差異計入理論誤差，而不是只報一組的誤差帶。

Key points for reading the table: the gluon dominates at small $x$ and the valence quarks at large $x$, with the crossover at about $x\sim0.1$. Higgs production requires $x\sim m_H/\sqrt s\approx0.01$, falling exactly where the gluon is most abundant; searching for a $3$ TeV resonance requires $x\sim0.23$, where the parton luminosity has already fallen steeply by one to two orders of magnitude and the large-$x$ PDF uncertainty can exceed ten percent. The differences among the three global fits CT18, NNPDF4.0 and MSHT20 come from data selection (whether LHC jet and top-quark data are included), parametrisation flexibility, and the uncertainty method (Hessian eigenvectors versus Monte Carlo replica ensembles); a serious prediction should compare at least two PDF sets and count the inter-group difference in the theoretical error, rather than reporting only one set's error band.

### E2 希格斯產生與衰變數字表 Higgs production and decay

$13$ TeV 質子—質子對撞的希格斯產生截面（原文表恢復）：膠子融合 ggH 約 $48{,}700$ fb（佔約 $77\%$），向量玻色子融合 VBF 約 $3{,}760$ fb，$WH$ 約 $2{,}510$ fb，$ZH$ 約 $870$ fb，$t\bar tH$ 約 $510$ fb。衰變分支比與發現顯著度的對照更能說明現象學：$H\to b\bar b$ 分支比約 $58\%$ 卻因 QCD 本底只能在 VH 伴隨產生中測量；$H\to WW^*$ 約 $21\%$；$H\to\tau\tau$ 約 $6\%$；$H\to ZZ^*$ 約 $2.6\%$，其中四輕子末態僅約 $0.012\%$ 卻是最乾淨的黃金通道；$H\to\gamma\gamma$ 約 $0.23\%$，靠窄質量峰在連續本底上被擬合出來。分支比排序與靈敏度排序幾乎相反，這是本課最值得內化的一課：可見度等於信號乘接受度除以本底波動，而非分支比本身。

The Higgs production cross sections in $13$ TeV proton--proton collisions (restored from the original table) are: gluon fusion ggH about $48{,}700$ fb (about $77\%$), vector-boson fusion VBF about $3{,}760$ fb, $WH$ about $2{,}510$ fb, $ZH$ about $870$ fb, and $t\bar tH$ about $510$ fb. The contrast between decay branching ratios and discovery significance explains phenomenology even better: $H\to b\bar b$ has a branching ratio of about $58\%$ yet, because of QCD background, can only be measured in VH associated production; $H\to WW^*$ is about $21\%$; $H\to\tau\tau$ about $6\%$; $H\to ZZ^*$ about $2.6\%$, of which the four-lepton final state is only about $0.012\%$ yet is the cleanest golden channel; $H\to\gamma\gamma$ is about $0.23\%$, fitted out on a continuum background by virtue of its narrow mass peak. The ranking by branching ratio and the ranking by sensitivity are almost opposite, and this is the lesson of this course most worth internalising: visibility equals signal times acceptance divided by background fluctuation, not the branching ratio itself.

耦合修飾子的正確定義是無量綱比值 $\kappa_i=g_i/g_i^{\rm SM}$，例如 $\kappa_F=y_F/y_F^{\rm SM}$、$\kappa_V=g_{HVV}/g_{HVV}^{\rm SM}$；原文寫成 $\kappa_F=m_F/v$、$\kappa_V=2m_V^2/v$ 是把標準模型耦合本身誤寫成修飾子，量綱亦不對，特此修正。現行測量精度約 $\kappa_W$ 與 $\kappa_Z$ 百分之五、$\kappa_t$ 百分之十、$\kappa_\tau$ 百分之六，中心值均與一一致。詮釋上，複合希格斯預言 $\kappa_V=\sqrt{1-v^2/f^2}$ 的普適壓低，雙希格斯二重態模型預言費米子耦合的味依賴偏離；$\kappa$ 圖案而非單一 $\kappa$ 值，才是判別模型的指紋。

The correct definition of a coupling modifier is the dimensionless ratio $\kappa_i=g_i/g_i^{\rm SM}$, for example $\kappa_F=y_F/y_F^{\rm SM}$ and $\kappa_V=g_{HVV}/g_{HVV}^{\rm SM}$; the original text wrote $\kappa_F=m_F/v$ and $\kappa_V=2m_V^2/v$, mistakenly writing the Standard Model coupling itself as the modifier, with the dimensions also wrong, and this is corrected here. The current measurement precision is about five percent for $\kappa_W$ and $\kappa_Z$, ten percent for $\kappa_t$ and six percent for $\kappa_\tau$, with central values all consistent with one. In interpretation, a composite Higgs predicts the universal suppression $\kappa_V=\sqrt{1-v^2/f^2}$, while a two-Higgs-doublet model predicts flavour-dependent deviations of the fermion couplings; the $\kappa$ pattern, rather than a single $\kappa$ value, is the fingerprint for discriminating models.

### E3 超對稱與暗物質限制表 SUSY and dark matter limits

原文的 LHC 限制表（2024 年量級，依衰變假設而變）恢復如下：膠微子質量下限約 $2.2$ TeV，輕味夸克微子約 $1.8$ TeV，電弱產生帶電微子與中性微子約 $1.2$ TeV。必須強調這些數字的前提：最輕超對稱粒子穩定、衰變鏈分支比取簡化模型假設、譜不壓縮。壓縮譜、長壽命粒子或 $R$ 宇稱破壞都會大幅放寬限制，所以「超對稱被排除到 $2.2$ TeV」是不合格的表述，合格表述要連同簡化模型一起交代。暗物質直接探測方面，XENONnT、PandaX-4T、LZ 把自旋無關核子截面壓至約 $10^{-48}\ {\rm cm^2}$（暗物質質量約 $30$ GeV 附近），已逼近中微子霧（neutrino fog）邊界；間接探測以 Fermi-LAT、IceCube、AMS-02 尋找湮滅產物，未見確認信號；對撞機單噴注加缺失能搜尋限制媒介子模型。三條路線測量耦合的不同組合，任何「暗物質已被排除」的宣稱都必須指明模型空間。

The original table of LHC limits (2024 magnitudes, varying with decay assumptions) is restored as follows: a lower limit on the gluino mass of about $2.2$ TeV, light-flavour squarks about $1.8$ TeV, and electroweakly produced charginos and neutralinos about $1.2$ TeV. The premises of these numbers must be emphasised: the lightest supersymmetric particle is stable, the decay-chain branching ratios take simplified-model assumptions, and the spectrum is not compressed. A compressed spectrum, long-lived particles or $R$-parity violation would all greatly relax the limits, so "supersymmetry is excluded up to $2.2$ TeV" is an unqualified statement; a qualified statement must be given together with the simplified model. In dark-matter direct detection, XENONnT, PandaX-4T and LZ have pushed the spin-independent nucleon cross section down to about $10^{-48}\ {\rm cm^2}$ (for a dark-matter mass near $30$ GeV), already approaching the boundary of the neutrino fog; indirect detection searches for annihilation products with Fermi-LAT, IceCube and AMS-02, with no confirmed signal seen; collider monojet plus missing-energy searches constrain mediator models. The three routes measure different combinations of couplings, and any claim that "dark matter has been excluded" must specify the model space.

### E4 味物理與 CKM 么正性 Flavour and CKM unitarity

CKM 么正三角的正確關係來自么正條件 $\sum_k V_{ki}^*V_{kj}=\delta_{ij}$，最常用的一條是 $V_{ud}V_{ub}^*+V_{cd}V_{cb}^*+V_{td}V_{tb}^*=0$，三項在複平面構成三角形，面積正比於 CP 破壞的 Jarlskog 不變量；原文的求和寫法指標錯誤，特此修正。B 異常的正確歸類亦須分清：$R_{D^*}$ 屬帶電流 $b\to c\tau\nu$，檢驗 $\tau$ 增強；$R_K$ 與 $P_5'$ 屬中性流 $b\to s\ell^+\ell^-$，指向 Wilson 係數 $C_9$ 或 $C_{10}$；原文稱三者皆屬 $b\to s\mu^+\mu^-$ 並不正確。能同時解釋帶電流與中性流異常的模型（如 $R_2$ 型輕夸克）通常預言可觀的 $B_s$ 混合與輕子味破壞效應，全球擬合的張力正源於此。Cabibbo (1963)、Kobayashi (1973) 與 Maskawa (1973) 的三代 CKM 圖像至今通過么正三角的過約束檢驗，味新物理若存在，其耦合結構必須避開已精密測量的通道，只在標準模型壓制的稀有過程中露面。

The correct relation for the CKM unitarity triangle comes from the unitarity condition $\sum_k V_{ki}^*V_{kj}=\delta_{ij}$, the most commonly used one being $V_{ud}V_{ub}^*+V_{cd}V_{cb}^*+V_{td}V_{tb}^*=0$, whose three terms form a triangle in the complex plane with area proportional to the Jarlskog invariant of CP violation; the summation writing in the original text had wrong indices, and this is corrected here. The correct classification of the B anomalies must also be kept clear: $R_{D^*}$ belongs to the charged current $b\to c\tau\nu$ and tests the $\tau$ enhancement; $R_K$ and $P_5'$ belong to the neutral current $b\to s\ell^+\ell^-$ and point to the Wilson coefficient $C_9$ or $C_{10}$; the original claim that all three belong to $b\to s\mu^+\mu^-$ is not correct. Models that can simultaneously explain the charged-current and neutral-current anomalies (such as an $R_2$-type leptoquark) usually predict appreciable $B_s$ mixing and lepton-flavour-violation effects, and the tension in global fits originates from this. The three-generation CKM picture of Cabibbo (1963), Kobayashi (1973) and Maskawa (1973) still passes the overconstrained test of the unitarity triangle today; if flavour new physics exists, its coupling structure must avoid the already precisely measured channels and show itself only in the rare processes suppressed in the Standard Model.

### E5 精度數字與 $g-2$ Precision numbers

電弱擬合的錨點數字恢復如下：$M_Z=91.1876\pm0.0021$ GeV、$\sin^2\theta_W^{\rm eff}=0.23122\pm0.00003$、斜參數 $S=0.05\pm0.09$、$T=0.09\pm0.13$（Peskin (1990) 與 Wells (1991) 的參數化）。緲子反常磁矩的原文數字為標準模型預測 $a_\mu^{\rm SM}=0.00116591810\pm0.00000000053$、實驗值 $a_\mu^{\rm exp}=0.00116592061\pm0.00000000041$，差值 $\Delta a_\mu=(2.51\pm0.59)\times10^{-9}$，約 $4.2\sigma$；注意指數是 $10^{-9}$，原文深度問題中誤寫為 $10^{-3}$，差六個數量級，已在正文標明。此偏差若屬實，超對稱緲微子約 $500$ GeV、大 $\tan\beta$ 可給出相應量級；但強子真空極化的色散方法與格點 QCD 計算中心值尚未完全收斂，異常大小隨理論輸入而變，結論必須寫成條件式。Fermilab 緲子 $g-2$ 實驗與 J-PARC 計劃把實驗誤差壓低後，瓶頸已轉移到理論一側，這是精度現象學的典型局面：實驗先行、理論追趕、顯著度在兩者之間浮動。

The anchor numbers of the electroweak fit are restored as follows: $M_Z=91.1876\pm0.0021$ GeV, $\sin^2\theta_W^{\rm eff}=0.23122\pm0.00003$, and oblique parameters $S=0.05\pm0.09$, $T=0.09\pm0.13$ (the parametrisation of Peskin (1990) and Wells (1991)). The original numbers for the muon anomalous magnetic moment are a Standard Model prediction $a_\mu^{\rm SM}=0.00116591810\pm0.00000000053$ and an experimental value $a_\mu^{\rm exp}=0.00116592061\pm0.00000000041$, with difference $\Delta a_\mu=(2.51\pm0.59)\times10^{-9}$, about $4.2\sigma$; note that the exponent is $10^{-9}$, mistakenly written as $10^{-3}$ in the deep question of the original text, a difference of six orders of magnitude, already marked in the main text. If this deviation is real, a supersymmetric smuon of about $500$ GeV with large $\tan\beta$ can give the corresponding magnitude; but the central values of the dispersive method and the lattice QCD calculation of hadronic vacuum polarisation have not yet fully converged, the size of the anomaly changes with the theoretical input, and the conclusion must be written conditionally. After the Fermilab muon $g-2$ experiment and the J-PARC programme reduce the experimental error, the bottleneck has shifted to the theory side; this is the typical situation in precision phenomenology: experiment goes first, theory catches up, and the significance floats between the two.

## 附錄 F：統計推斷與分析方法 Statistics and analysis methods

### F1 從 $S/\sqrt B$ 到剖面似然 From counting to likelihood

$S/\sqrt B$ 只是高斯近似下的樂觀估計。正式的發現與排除使用剖面似然比檢定統計量，系統誤差以 nuisance 參數進入似然並被剖面化；排除上限常用 $CL_s$ 方法以避免在靈敏度不足時排除真模型。Look-elsewhere 效應把局域顯著度換算為全域顯著度：掃描質量譜找峰時，試驗次數越多，偶然漲落冒充信號的機會越大，$5\sigma$ 發現標準正是在此背景下訂立。盲分析（blinding）在信號區揭盲前凍結選擇與本底模型，防止分析者無意中調參迎合漲落；控制區與驗證區則以本底主導的樣本校準外推因子。把這套程序寫進分析設計，是現象學預測能被實驗採用的前提。

$S/\sqrt B$ is only an optimistic estimate under the Gaussian approximation. Formal discovery and exclusion use the profile-likelihood-ratio test statistic, with systematic uncertainties entering the likelihood as nuisance parameters and being profiled; exclusion limits commonly use the $CL_s$ method to avoid excluding the true model when the sensitivity is insufficient. The look-elsewhere effect converts a local significance into a global significance: when scanning a mass spectrum for a peak, the more trials there are, the greater the chance that a random fluctuation impersonates a signal, and the $5\sigma$ discovery standard was established against this background. Blinding freezes the selection and the background model before unblinding the signal region, preventing the analyst from unknowingly tuning parameters to accommodate a fluctuation; control and validation regions calibrate the extrapolation factors with background-dominated samples. Writing this procedure into the analysis design is the prerequisite for a phenomenology prediction to be adopted by an experiment.

### F2 多變量分析的收益與風險 Multivariate methods

提升決策樹與神經網絡能利用高維相關性，把 $S/\sqrt B$ 提高數成，在 $H\to\tau\tau$、$t\bar tH$ 等本底複雜的通道已成標準工具。風險在於分類器可能學習蒙特卡洛模擬的缺陷而非真物理，導致數據與模擬的輸出分佈不一致；對策包括以數據驅動本底訓練、在控制區驗證分類器輸出形狀、以及保留一條切割型分析作交叉檢查。參數化神經網絡把質量等假設參數作為輸入，實現一次訓練掃描整個參數空間；異常探測則以無監督方法尋找未預期的末態，代價是解釋與顯著度校準更困難。工具選擇本身就是現象學判斷的一部分，沒有免費的靈敏度。

Boosted decision trees and neural networks can exploit high-dimensional correlations to raise $S/\sqrt B$ by several tens of percent, and have become standard tools in channels with complex backgrounds such as $H\to\tau\tau$ and $t\bar tH$. The risk is that the classifier may learn defects of the Monte Carlo simulation rather than true physics, leading to inconsistent output distributions between data and simulation; countermeasures include training with data-driven backgrounds, validating the classifier output shape in control regions, and retaining a cut-based analysis as a cross-check. A parametrised neural network takes hypothesis parameters such as the mass as inputs, achieving a scan of the whole parameter space with one training; anomaly detection instead searches for unanticipated final states with unsupervised methods, at the cost of harder interpretation and significance calibration. The choice of tool is itself part of phenomenological judgement; there is no free sensitivity.

### F3 SMEFT 全球擬合 SMEFT global fits

標準模型有效場論（SMEFT）把新物理壓縮為維度六算符係數 $c_i/\Lambda^2$，Georgi (1984) 的有效場論思想在此成為組織數據的共同語言。希格斯耦合、電弱精度、味觀測量與高 $p_T$ 噴注尾部可寫成同一組係數的線性組合，全球擬合由此檢查偏離圖案是否指向特定紫外模型。實務困難包括算符基底選擇、維度八項的截斷誤差、以及強子不確定度在味部門的傳播。詮釋原則是：單一係數偏離可能只是擬合吸收了系統誤差，多個相關係數呈現模型預言的圖案，才構成新物理證據的雛形。

Standard Model effective field theory (SMEFT) compresses new physics into dimension-six operator coefficients $c_i/\Lambda^2$, and the effective-field-theory idea of Georgi (1984) here becomes the common language for organising the data. Higgs couplings, electroweak precision, flavour observables and high-$p_T$ jet tails can be written as linear combinations of the same set of coefficients, and a global fit thereby checks whether the pattern of deviations points to a specific ultraviolet model. Practical difficulties include the choice of operator basis, the truncation error from dimension-eight terms, and the propagation of hadronic uncertainties in the flavour sector. The principle of interpretation is: a deviation in a single coefficient may merely be the fit absorbing a systematic uncertainty, whereas several correlated coefficients showing the pattern predicted by a model constitute the embryo of evidence for new physics.

## 附錄 G：工具鏈與自學產出 Tools and deliverables

原文的工具清單恢復如下，並補上每項工具在推理鏈中的位置。MadGraph5_aMC@NLO 負責矩陣元與部分子級事件產生，輸入是拉格朗日量與 PDF，輸出是加權事件；Pythia 負責部分子簇射、強子化與底層事件，把部分子變成探測器可見的粒子；Delphes 做快速探測器參數化模擬，適合現象學掃描而非最終分析；Rivet 以標準化例程重現已發表分析的選擇與直方圖，是把新模型對照舊數據的橋樑；CheckMATE 與 SModelS 把超對稱等模型的模擬結果對照 LHC 搜尋限制，實現限制重鑄（recasting）。建議產出三件作品作為本課結業標準：第一，獨立估算一個希格斯通道的事例數與 $S/\sqrt B$，並列明 PDF、尺度與效率假設；第二，把一組味異常數據擬合到 $C_9$ 並檢查伴隨限制；第三，選一個簡化模型做限制重鑄，寫清限制對衰變假設的依賴。能完成這三件，便具備把理論預言一路追蹤到探測器層級的完整能力。

The original tool list is restored below, with each tool's position in the reasoning chain added. MadGraph5_aMC@NLO is responsible for matrix elements and parton-level event generation, taking the Lagrangian and PDFs as input and weighted events as output; Pythia is responsible for the parton shower, hadronisation and the underlying event, turning partons into particles visible to the detector; Delphes performs fast parametric detector simulation, suitable for phenomenology scans rather than a final analysis; Rivet reproduces the selections and histograms of published analyses with standardised routines, and is the bridge for confronting a new model with old data; CheckMATE and SModelS confront the simulation results of models such as supersymmetry with LHC search limits, achieving recasting of limits. Three pieces of work are recommended as the graduation standard for this course: first, independently estimate the event count and $S/\sqrt B$ of a Higgs channel, listing the PDF, scale and efficiency assumptions; second, fit a set of flavour-anomaly data to $C_9$ and check the accompanying constraints; third, choose a simplified model and perform a recasting of its limits, writing clearly the dependence of the limits on the decay assumptions. Whoever can complete these three has the full ability to track a theoretical prediction all the way to the detector level.

## 附錄 H：術語中英對照 Glossary

- 截面 cross section；分支比 branching ratio；積分亮度 integrated luminosity
- 部分子分佈函數 parton distribution function (PDF)；因子化 factorisation
- 接受度 acceptance；效率 efficiency；觸發器 trigger；離線選擇 offline selection
- 本底 background；控制區 control region；盲分析 blind analysis
- 缺失橫能 missing transverse energy ($E_T^{\rm miss}$)；噴注 jet；味標記 flavour tagging
- 斜參數 oblique parameters；有效場論 effective field theory (EFT)
- 耦合修飾子 coupling modifier ($\kappa$)；自然性 naturalness；等級問題 hierarchy problem
- 限制重鑄 recasting；簡化模型 simplified model；剖面似然 profile likelihood

- Cross section; branching ratio; integrated luminosity
- Parton distribution function (PDF); factorisation
- Acceptance; efficiency; trigger; offline selection
- Background; control region; blind analysis
- Missing transverse energy ($E_T^{\rm miss}$); jet; flavour tagging
- Oblique parameters; effective field theory (EFT)
- Coupling modifier ($\kappa$); naturalness; hierarchy problem
- Recasting; simplified model; profile likelihood

現象學文獻以英文為主，ATLAS 與 CMS 的分析論文、PDG 評論、PDF 擬合組的發布均如此。本檔案的中英對照旨在讓讀者在建立中文圖像後，能無縫轉入英文原文；建議每讀完一節，便以英文術語複述該節的推理鏈，確認概念不依賴語言而成立。數字會過期，推理鏈不會：截面、限制與異常顯著度每年更新，但從拉格朗日量到似然推斷的整條鏈，正是本課要帶走的東西。

The phenomenology literature is mainly in English, as are the analysis papers of ATLAS and CMS, the PDG review, and the releases of the PDF fitting groups. The bilingual presentation of this file aims to let the reader, after building the picture in Chinese, move seamlessly into the English originals; it is recommended that after finishing each section, the reader restate that section's reasoning chain using the English terminology, confirming that the concepts stand independent of language. Numbers expire, but the reasoning chain does not: cross sections, limits and anomaly significances are updated every year, but the whole chain from the Lagrangian to likelihood inference is what this course is meant to take away.

## 附錄 I：綜合演練 — 從模型到結論的完整走查 Worked walkthrough

以下以一個假想的 $Z'$ 模型走完現象學全鏈，示範每一步要交代甚麼。
假設 $Z'$ 質量 $3$ TeV、耦合 $g'=0.3$、主要衰變為雙輕子與雙噴注。
第一步算部分子亮度：$\tau=M^2/s=(3/13)^2\approx0.053$，
所需 $x$ 約 $0.23$，價夸克亮度主導，膠子貢獻小。
第二步算子過程截面與總寬度：寬度約 $\Gamma/M\sim g'^2/(12\pi)$ 量級，
屬窄共振，可用窄寬度近似，峰高由初末態分支比乘積決定。
第三步乘接受度與效率：雙輕子道 $p_T$ 與 $\eta$ 切割後接受度約六成，
本底為 Drell-Yan 連續譜，由邊帶擬合外推。
第四步估顯著度：先以 $S/\sqrt B$ 快速判斷通道排序，
雙輕子道雖分支比較小，純度遠勝雙噴注道，通常先給出限制。
第五步列系統誤差：大 $x$ PDF、輕子效率、亮度與本底形狀，
逐項估計對上限的移動幅度，確認結論不被單一誤差主導。
第六步對照既有限制：以 Rivet 或公開似然把模型對照 ATLAS 與 CMS 搜尋，
報告排除的是哪個耦合—質量組合，而非籠統宣稱模型被排除。
第七步檢查伴隨約束：同一 $Z'$ 若耦合味非普適，
須同時通過 $B_s$ 混合、稀有衰變與電弱精度檢驗。
走完七步，結論才從「截面夠大」升級為「在所列假設下可發現或可排除」。
這正是現象學與單純量級估計的分野：
數字鏈的每一環都可被追問、被重算、被推翻，
而結論的強度等於最弱一環的強度。
自學者應以同樣格式重做正文任一通道，
把每一步的輸入來源與不確定度寫在結果之前。

The following walks through the full phenomenology chain with a hypothetical $Z'$ model, demonstrating what must be accounted for at each step. Assume the $Z'$ has mass $3$ TeV and coupling $g'=0.3$, decaying mainly to dileptons and dijets. Step one, calculate the parton luminosity: $\tau=M^2/s=(3/13)^2\approx0.053$, the required $x$ is about $0.23$, the valence-quark luminosity dominates, and the gluon contribution is small. Step two, calculate the subprocess cross section and the total width: the width is of order $\Gamma/M\sim g'^2/(12\pi)$, a narrow resonance for which the narrow-width approximation can be used, with the peak height determined by the product of the initial-state and final-state branching ratios. Step three, multiply by acceptance and efficiency: after $p_T$ and $\eta$ cuts in the dilepton channel the acceptance is about sixty percent, and the background is the Drell-Yan continuum, extrapolated by a sideband fit. Step four, estimate the significance: first judge the ordering of the channels quickly with $S/\sqrt B$; although the dilepton channel has a smaller branching ratio, its purity far exceeds that of the dijet channel, so it usually gives the limit first. Step five, list the systematic uncertainties: the large-$x$ PDF, lepton efficiency, luminosity and background shape, estimating item by item how far each moves the limit and confirming that the conclusion is not dominated by a single error. Step six, confront existing limits: use Rivet or public likelihoods to confront the model with ATLAS and CMS searches, reporting which coupling--mass combination is excluded rather than generically claiming that the model is excluded. Step seven, check the accompanying constraints: if the same $Z'$ has flavour-non-universal couplings, it must simultaneously pass $B_s$ mixing, rare decays and electroweak precision tests. After walking through the seven steps, the conclusion is upgraded from "the cross section is large enough" to "discoverable or excludable under the listed assumptions". This is precisely the divide between phenomenology and a mere order-of-magnitude estimate: every link of the numerical chain can be questioned, recalculated and overturned, and the strength of the conclusion equals the strength of its weakest link. The self-learner should redo any channel of the main text in the same format, writing the input sources and uncertainties of each step before the result.

## References

- Feynman (1969)
- Cabibbo (1963)
- Kobayashi (1973)
- Maskawa (1973)
- Wess (1974)
- Zumino (1974)
- Georgi (1984)
- Halzen and Martin (1984), *Quarks and Leptons*
- Peskin (1990)
- Wells (1991)
- Particle Data Group (2024)
