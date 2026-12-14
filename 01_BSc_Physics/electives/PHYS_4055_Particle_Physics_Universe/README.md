# PHYS 4055 — Particle Physics and the Universe 粒子物理與宇宙

> HKUST PHYS 4055：標準模型、宇宙學與兩者的深層連結。The Standard Model, cosmology, and their deep connections.

本課程的主線問題是：最小尺度的對稱性如何決定最大尺度的宇宙歷史？從約 \(10^{-18}\) 米尺度的夸克與弱作用，到約 \(10^{26}\) 米的可觀測宇宙，同一套量子場論與廣義相對論貫穿始終。粒子物理提供早期宇宙中各種粒子的質量、耦合與衰變率；宇宙學則提供一個隨時間冷卻的天然實驗室，讓我們檢驗在地面加速器無法直接到達的能量尺度。理解這門課，就是學會在兩個方向同時推理：由微觀參數推出宏觀歷史，再由宏觀觀測反推微觀理論的缺口。

The central question of this course is: how do symmetries at the smallest scales determine the history of the universe at the largest scales? From quarks and the weak interaction near \(10^{-18}\) metres to the observable universe near \(10^{26}\) metres, the same quantum field theory and general relativity run throughout. Particle physics supplies the masses, couplings, and decay rates of particles in the early universe, while cosmology supplies a naturally cooling laboratory that tests energy scales no terrestrial accelerator can reach directly. To understand this course is to learn to reason in both directions at once: from microscopic parameters to macroscopic history, and back from macroscopic observations to the gaps in microscopic theory.

學習方法上，本檔案先建立五個核心心智模型，再呈現三個根本分歧，然後用十條深度問題、五個 Deep Dive 與十條編號詳解把計算做實。每一節都要求讀者能親手驗算量級：例如由希格斯真空期望值推出 W 玻色子質量、由哈伯常數估算宇宙年齡、由截面公式估算對撞機事件率。凡原文以通用公式充數或寫錯等式之處，本版均已更正並在文末說明；所有數字均可追溯到文末參考文獻或標準教科書。

As a study method, this file first builds five core mental models, then presents three fundamental disagreements, and then makes the calculations concrete through ten deep questions, five Deep Dives, and ten numbered detailed solutions. Every section expects the reader to check orders of magnitude by hand: deriving the W boson mass from the Higgs vacuum expectation value, estimating the age of the universe from the Hubble constant, and estimating collider event rates from cross-section formulae. Where the original padded the text with generic formulae or wrote incorrect equalities, this version corrects them and notes the corrections at the end; every number can be traced to the references or to standard textbooks.

---

## 0. 雙語關鍵概念表 Bilingual Key Concepts Table

| English | 中文 | Meaning 意義 |
|---|---|---|
| Standard Model | 標準模型 | 描述電磁、弱、強作用與基本粒子的量子場論 |
| Gauge symmetry | 規範對稱性 | 局域對稱性決定作用力的形式與媒介粒子 |
| Gauge group | 規範群 | \(SU(3)_C\times SU(2)_L\times U(1)_Y\) |
| Quark | 夸克 | 參與強作用的費米子，被禁閉於強子內 |
| Lepton | 輕子 | 不參與強作用的費米子，如電子與中微子 |
| Generation | 代 | 質量遞增、量子數相同的費米子組，共三代 |
| Fermion | 費米子 | 自旋 1/2、服從泡利不相容原理的粒子 |
| Gauge boson | 規範玻色子 | 傳遞作用力的粒子：光子、膠子、W、Z |
| Higgs mechanism | 希格斯機制 | 自發對稱破缺使 W、Z 與費米子獲得質量 |
| Vacuum expectation value | 真空期望值 | 希格斯場在真空的非零值 \(v\approx246\) GeV |
| Yukawa coupling | 湯川耦合 | 費米子與希格斯場耦合強度，決定費米子質量 |
| Asymptotic freedom | 漸近自由 | 強作用在高能／短距時變弱 |
| Confinement | 禁閉 | 夸克不能單獨存在，拉開即產生新夸克對 |
| Parity violation | 宇稱不守恆 | 弱作用區分左右，吳健雄實驗證實 |
| CP violation | CP 破壞 | 物質與反物質行為不完全鏡像對稱 |
| CKM matrix | CKM 矩陣 | 夸克味混合與 CP 破壞相位的來源 |
| Neutrino oscillation | 中微子振盪 | 味態混合證明中微子有質量 |
| Baryogenesis | 重子生成 | 早期宇宙產生物質多於反物質的過程 |
| Sakharov conditions | 薩哈羅夫條件 | 重子生成所需的三個條件 |
| Big Bang nucleosynthesis | 大爆炸核合成 | 宇宙首數分鐘形成輕元素豐度 |
| Cosmic microwave background | 宇宙微波背景 | 複合時期釋放、現已紅移至微波的輻射 |
| Recombination | 複合 | 電子與質子結合為氫、宇宙變透明 |
| Inflation | 暴脹 | 極早期宇宙的加速膨脹階段假說 |
| Dark matter | 暗物質 | 提供引力但不發光的未知物質成分 |
| Dark energy | 暗能量 | 驅動宇宙加速膨脹的成分，近似宇宙學常數 |
| Seesaw mechanism | 翹翹板機制 | 以重中微子解釋輕中微子小質量的模型 |
| Anomaly cancellation | 反常抵消 | 量子反常須相消，約束費米子內容 |
| Cross section | 截面 | 碰撞反應概率的等效面積量度 |
| Luminosity | 亮度 | 對撞機單位時間單位面積的碰撞通量 |
| Running coupling | 跑動耦合 | 耦合常數隨能量尺度變化 |
| Hierarchy problem | 層級問題 | 希格斯質量為何遠低於普朗克尺度 |
| Beyond the Standard Model | 超越標準模型 | 解釋暗物質、中微子質量等的擴展理論 |

---

## 1. 五個核心心智模型 Five Core Mental Models

### 心智模型 1：對稱性先於粒子 Symmetry First

標準模型的骨架是規範群 \(SU(3)_C\times SU(2)_L\times U(1)_Y\)，分別對應強作用、弱同位旋與超荷。要求物理定律在局域規範變換下不變，作用力的形式與媒介粒子的存在便隨之被決定：這是二十世紀物理最深刻的洞見之一，力不是外加的裝飾，而是對稱性的必然產物。Yang and Mills (1954) 把局域對稱性推廣到非阿貝爾群，Weinberg (1967) 則把電弱統一寫成可重整化的量子場論，預言了中性流與 Z 玻色子。

The skeleton of the Standard Model is the gauge group \(SU(3)_C\times SU(2)_L\times U(1)_Y\), corresponding to the strong interaction, weak isospin, and hypercharge. Requiring the laws of physics to be invariant under local gauge transformations determines the form of the forces and the existence of their mediator particles: this is one of the deepest insights of twentieth-century physics, because forces are not added decorations but necessary consequences of symmetry. Yang and Mills (1954) generalised local symmetry to non-Abelian groups, and Weinberg (1967) wrote electroweak unification as a renormalisable quantum field theory that predicted neutral currents and the Z boson.

這個模型的用法是「先問對稱性，再問粒子」。看到一個新現象，先問它尊重或破壞哪些對稱性：電荷守恆對應 \(U(1)\) 規範對稱性，味改變只經弱作用發生，強作用不改變夸克味。反常抵消更進一步約束粒子內容：每一代費米子的電荷總和必須使量子反常相消，否則理論在量子層面自相矛盾。對稱性因此既是分類工具，也是發現工具。

The way to use this model is to ask about symmetry before asking about particles. Faced with a new phenomenon, first ask which symmetries it respects or breaks: charge conservation corresponds to \(U(1)\) gauge symmetry, flavour change happens only through the weak interaction, and the strong interaction does not change quark flavour. Anomaly cancellation constrains the particle content even further: the charges within each generation must make quantum anomalies cancel, otherwise the theory is inconsistent at the quantum level. Symmetry is therefore both a classification tool and a discovery tool.

### 心智模型 2：物質是三代費米子的重複 Three Generations

夸克（u, d）、（c, s）、（t, b）與輕子（e, \(\nu_e\)）、（\(\mu, \nu_\mu\)）、（\(\tau, \nu_\tau\)）構成三代。代與代之間量子數相同、質量懸殊：電子質量 0.511 MeV，頂夸克約 173 GeV，相差約三十四萬倍；最輕的中微子質量更在 eV 以下。日常物質只用第一代，第二、三代粒子不穩定、會衰變回第一代，卻在早期宇宙與 CP 破壞中不可或缺。為何恰好三代、質量譜為何如此，標準模型只登記不解釋，是所謂味問題。

The quarks (u, d), (c, s), (t, b) and the leptons (e, \(\nu_e\)), (\(\mu, \nu_\mu\)), (\(\tau, \nu_\tau\)) form three generations. The generations share quantum numbers but differ enormously in mass: the electron weighs 0.511 MeV while the top quark weighs about 173 GeV, a factor of roughly 340,000, and the lightest neutrino lies below an eV. Ordinary matter uses only the first generation; second- and third-generation particles are unstable and decay back to the first, yet they are indispensable in the early universe and in CP violation. Why there are exactly three generations, and why the mass spectrum looks as it does, is something the Standard Model records but does not explain: the flavour problem.

三代結構還帶來味混合。弱作用的本徵態與質量本徵態不一致，夸克的混合由 CKM 矩陣描述，中微子的混合由 PMNS 矩陣描述；混合矩陣中的複相位是 CP 破壞的來源，而 CP 破壞正是物質—反物質不對稱的必要條件之一。換句話說，第二、三代的存在不是多餘的複製品，而是宇宙中物質能夠剩下來的一部分原因，至少在定性層面上如此。

The three-generation structure also brings flavour mixing. The eigenstates of the weak interaction do not coincide with mass eigenstates: quark mixing is described by the CKM matrix and neutrino mixing by the PMNS matrix, and the complex phases in these matrices are the source of CP violation, itself one of the necessary conditions for the matter–antimatter asymmetry. In other words, the second and third generations are not redundant copies; at least qualitatively, they are part of the reason matter survived in the universe at all.

### 心智模型 3：力是場的激發 Forces as Field Excitations

光子傳遞電磁力，八種膠子傳遞強力，\(W^\pm\) 與 \(Z\) 傳遞弱力。膠子自身帶色荷、彼此相互作用，故強作用在短距變弱（漸近自由，Gross and Wilczek (1973) 與 Politzer (1973) 的工作）、長距禁閉；光子不帶電荷，電磁力長程且服從平方反比。媒介粒子質量決定力程：W 質量約 80 GeV，弱力程只有約 \(10^{-18}\) 米，這解釋了為何弱作用在日常尺度如此微弱而緩慢，例如太陽中的質子—質子反應極其緩慢。

The photon mediates electromagnetism, eight gluons mediate the strong force, and the \(W^\pm\) and \(Z\) mediate the weak force. Gluons themselves carry colour charge and interact with each other, so the strong force weakens at short distance (asymptotic freedom, the work of Gross and Wilczek (1973) and Politzer (1973)) and confines at long distance; the photon carries no charge, so electromagnetism is long-ranged and obeys an inverse-square law. The mediator mass sets the range: the W weighs about 80 GeV, so the weak range is only about \(10^{-18}\) metres, which explains why weak processes are so feeble and slow at everyday scales, as in the proton–proton reaction inside the Sun.

把力看成場的激發，還統一了「粒子」與「波」的語言：電子是電子場的激發，光子是電磁場的激發，希格斯玻色子是希格斯場的激發。對撞機所做的事，就是把足夠能量集中到一點，激發出平時不存在的重粒子，再由其衰變產物反推性質。截面與亮度決定事件率，這是把理論預言變成實驗設計的核心換算。

Viewing forces as field excitations also unifies the language of particles and waves: the electron is an excitation of the electron field, the photon of the electromagnetic field, and the Higgs boson of the Higgs field. A collider concentrates enough energy at one point to excite heavy particles that do not normally exist, then infers their properties from their decay products. Cross section and luminosity set the event rate, and that conversion is the core step from theoretical prediction to experimental design.

### 心智模型 4：真空不是空的 The Vacuum Has Structure

希格斯場在真空取非零值 \(v\approx246\) GeV，自發破缺電弱對稱性：W 與 Z 得質量、光子保持無質量，費米子質量正比於各自的湯川耦合。2012 年 ATLAS 與 CMS 在 LHC 發現約 125 GeV 的希格斯玻色子，補上標準模型最後一塊拼圖（ATLAS Collaboration (2012)；CMS Collaboration (2012)）。真空因此像一種介質：粒子穿行其中與希格斯場耦合的強弱，決定了它們的有效質量。

The Higgs field takes a non-zero value \(v\approx246\) GeV in the vacuum and spontaneously breaks electroweak symmetry: the W and Z gain mass, the photon stays massless, and fermion masses are proportional to their individual Yukawa couplings. In 2012, ATLAS and CMS discovered the roughly 125 GeV Higgs boson at the LHC, completing the last piece of the Standard Model (ATLAS Collaboration (2012); CMS Collaboration (2012)). The vacuum is therefore like a medium: how strongly a particle couples to the Higgs field as it moves through the vacuum determines its effective mass.

$$V(\phi)=-\mu^2|\phi|^2+\lambda|\phi|^4,\qquad v=\sqrt{\frac{\mu^2}{\lambda}}\approx246\ \mathrm{GeV}$$

這個模型也提醒我們區分「定律對稱」與「真空對稱」。拉格朗日量保持電弱對稱性，但最低能量狀態不保持，於是低能世界看起來不對稱：弱力短程、電磁力長程。早期宇宙溫度高於電弱尺度時，希格斯場期望值趨近於零，對稱性恢復，W 與 Z 曾經無質量；宇宙冷卻穿過電弱相變，質量才「開啟」。這是粒子物理與宇宙歷史最直接的接點之一。

This model also teaches us to distinguish symmetric laws from a symmetric vacuum. The Lagrangian keeps electroweak symmetry, but the lowest-energy state does not, so the low-energy world looks asymmetric: the weak force is short-ranged while electromagnetism is long-ranged. When the early universe was hotter than the electroweak scale, the Higgs expectation value approached zero, symmetry was restored, and the W and Z were once massless; only as the universe cooled through the electroweak transition did mass switch on. This is one of the most direct junctions between particle physics and cosmic history.

### 心智模型 5：早期宇宙是最高能加速器 The Early Universe as Accelerator

宇宙膨脹冷卻，溫度與時間一一對應：宇宙年齡約一秒時溫度約 \(10^{10}\) K，粒子能量約 MeV；約 \(10^{-12}\) 秒時達電弱尺度；更早則是暴脹與可能的統一尺度。宇宙學觀測——輕元素豐度、微波背景、物質—反物質不對稱、暗物質豐度——因此是粒子物理實驗的延伸，任何新粒子理論都必須通過宇宙學檢驗，否則即使在對撞機上成立也會被宇宙歷史排除。

As the universe expands and cools, temperature maps one-to-one onto time: at an age of about one second the temperature was about \(10^{10}\) K and particle energies were around an MeV; at about \(10^{-12}\) seconds the electroweak scale was reached; earlier still lie inflation and possibly unification scales. Cosmological observations — light-element abundances, the microwave background, the matter–antimatter asymmetry, the dark matter abundance — are therefore extensions of particle physics experiments, and any theory of new particles must pass cosmological tests or be excluded by cosmic history even if it survives at colliders.

反過來說，宇宙學也依賴粒子物理輸入：核合成豐度取決於中子壽命與弱作用率，微波背景聲學峰取決於中微子種類與暗物質性質，結構形成取決於暗物質是否「冷」。這門課的訓練目標，正是能在兩個領域之間搬運數字並檢查一致性，而不是把粒子表與宇宙年表分開背誦。

Conversely, cosmology depends on particle physics inputs: nucleosynthesis abundances depend on the neutron lifetime and weak interaction rates, microwave background acoustic peaks depend on the number of neutrino species and the nature of dark matter, and structure formation depends on whether dark matter is cold. The training goal of this course is precisely to carry numbers between the two fields and check consistency, rather than memorising the particle table and the cosmic timeline separately.


---

## 2. 三個根本分歧 Three Fundamental Disagreements

### 根本分歧 1：標準模型已完備，還是明顯未完？

完備論的最強論點是經驗上的：標準模型通過半個世紀的精密檢驗，預言與測量在多個數量級上吻合，希格斯玻色子發現後再無缺失粒子，LHC 至今未發現任何確證的新粒子。支持者強調，理論的成功不是偶然，一個能預言 Z 質量、頂夸克質量範圍與希格斯耦合圖案的框架，理應被視為接近真理的描述，新物理即使存在也可能在遠高於現有實驗的尺度。

The strongest argument for completeness is empirical: the Standard Model has passed half a century of precision tests, its predictions agree with measurement over many orders of magnitude, no particles were missing after the Higgs discovery, and the LHC has so far found no confirmed new particles. Supporters stress that this success is no accident: a framework that predicted the Z mass, the range of the top quark mass, and the pattern of Higgs couplings deserves to be treated as close to the truth, and new physics, if it exists, may lie far above current experimental reach.

未完論的最強論點是結構上的：它不含引力、不解釋暗物質與暗能量、中微子質量需外加、物質—反物質不對稱為何存在、希格斯質量為何遠低於普朗克尺度（層級問題）、湯川耦合圖案為何如此——至少六個獨立缺口指向更深理論。現況共識是標準模型為有效場論，在已探能量正確，但必有更高能標的新物理；分歧只在於新物理的尺度與形態，而非其存在與否。

The strongest argument for incompleteness is structural: the model excludes gravity, explains neither dark matter nor dark energy, needs neutrino mass added by hand, says nothing about why the matter–antimatter asymmetry exists, why the Higgs mass lies so far below the Planck scale (the hierarchy problem), or why the Yukawa couplings form their pattern — at least six independent gaps pointing to a deeper theory. The current consensus is that the Standard Model is an effective field theory, correct at probed energies but necessarily superseded at higher scales; the disagreement concerns the scale and form of the new physics, not its existence.

### 根本分歧 2：弦理論 vs 圈量子引力

弦理論的最強論點是統一性：以一維弦取代點粒子，自然包含自旋 2 的引力子、統一四種力，黑洞熵的微觀態計數曾在其框架內成功，規範—引力對偶更把強耦合問題轉化為幾何問題。支持者認為，一個同時容納量子力學與廣義相對論且數學自洽的框架，即使預言遙遠，也值得作為量子引力的主要候選綱領長期投入。

The strongest argument for string theory is unification: replacing point particles with one-dimensional strings naturally includes a spin-2 graviton, unifies all four forces, has succeeded in counting black hole microstates to reproduce black hole entropy, and through gauge–gravity duality turns strong-coupling problems into geometry. Supporters argue that a mathematically consistent framework housing both quantum mechanics and general relativity deserves long-term investment as the leading candidate programme for quantum gravity, even if its predictions are remote.

圈量子引力的最強論點是背景獨立性：直接量子化廣義相對論的幾何，不預設背景時空，面積與體積譜離散，奇點可能被量子反彈取代。批評者則指出兩者共同的弱點：都缺乏可檢驗的低能預言，弦理論的真空數目龐大、圈量子引力的動力學與經典極限仍未完全建立。現況屬研究綱領之爭，本科層面應掌握各自出發點與未決問題，而非站隊；能陳述雙方最強論點，本身就是學習成果。

The strongest argument for loop quantum gravity is background independence: it quantises the geometry of general relativity directly, presupposes no background spacetime, yields discrete area and volume spectra, and may replace singularities with a quantum bounce. Critics note the shared weakness of both programmes: neither offers testable low-energy predictions, the string vacuum landscape is enormous, and the dynamics and classical limit of loop quantum gravity remain incompletely established. The present situation is a contest of research programmes; at undergraduate level one should master each starting point and its open problems rather than take sides, and being able to state both strongest arguments is itself the learning outcome.

### 根本分歧 3：暴脹是定論還是範式？

支持方的最強論點是解釋力與預言力：暴脹解釋視界問題與平坦性問題，並預言近標度不變、近高斯的原初漲落譜與特定的譜指數偏離，與微波背景觀測高度吻合（Planck Collaboration (2020)）。在暴脹提出之前，這些觀測事實需要精細調節的初始條件；暴脹把它們變成動力學的自然結果，這正是好理論的標誌。

The strongest argument for inflation is explanatory and predictive power: it explains the horizon and flatness problems and predicts a nearly scale-invariant, nearly Gaussian spectrum of primordial fluctuations with a specific tilt, in close agreement with microwave background observations (Planck Collaboration (2020)). Before inflation, these observed facts required finely tuned initial conditions; inflation turned them into natural outcomes of dynamics, which is exactly the hallmark of a good theory.

質疑方的最強論點是可證偽性：暴脹場（inflaton）身份不明，勢能形狀多為事後擬合，初始條件與永恆暴脹的多重宇宙含義引發「是否還算科學預言」的爭議；替代方案如反彈宇宙學亦在發展。現況是暴脹為主流工作假說，原初引力波造成的 B 模偏振探測是關鍵判別實驗：若測得張量—標量比，將強力支持高能暴脹並定出暴脹能量尺度；若長期測不到，則約束模型空間。

The strongest argument from sceptics concerns falsifiability: the inflaton's identity is unknown, its potential is often fitted after the fact, and initial conditions plus the multiverse implications of eternal inflation raise the question of whether the predictions still count as scientific; alternatives such as bouncing cosmologies are also under development. The current status is that inflation is the mainstream working hypothesis, and detection of B-mode polarisation from primordial gravitational waves is the key discriminating experiment: measuring the tensor-to-scalar ratio would strongly support high-energy inflation and fix its energy scale, while continued non-detection constrains the model space.

---

## 3. 十條深度問題 Ten Deep Questions

以下十條深度問題構成全課的自測主軸，每條都對應第五節一條編號詳解；建議先獨立嘗試推導與量級估算，再對照詳解檢查假設與單位。問題的次序由微觀到宏觀：先粒子內容與截面，再對稱破缺與重子生成，最後宇宙年齡、微波背景與暗物質。

The following ten deep questions form the self-test spine of the course, each matched by a numbered solution in Section 5; try the derivation and order-of-magnitude estimate independently first, then compare assumptions and units against the solution. The order runs from microscopic to macroscopic: particle content and cross sections first, then symmetry breaking and baryogenesis, and finally the age of the universe, the microwave background, and dark matter.

1. 深度問題 1：為何恰好三代費米子？反常抵消與觀測各給出甚麼約束？ Deep question 1: Why exactly three generations of fermions, and what constraints do anomaly cancellation and observation each impose?
2. 深度問題 2：給定 QED 頂點，推導 Bhabha 散射與 \(e^+e^-\to\mu^+\mu^-\) 的截面量級。 Deep question 2: Given the QED vertex, derive the cross-section scale for Bhabha scattering and \(e^+e^-\to\mu^+\mu^-\).
3. 深度問題 3：為何弱作用破壞宇稱？吳健雄 1957 年實驗如何證明？ Deep question 3: Why does the weak interaction violate parity, and how did Wu's 1957 experiment prove it?
4. 深度問題 4：給定 \(v=246\) GeV 與規範耦合，推導 W、Z 質量。 Deep question 4: Given \(v=246\) GeV and the gauge couplings, derive the W and Z masses.
5. 深度問題 5：物質為何多於反物質？薩哈羅夫三條件如何應用？ Deep question 5: Why is there more matter than antimatter, and how do Sakharov's three conditions apply?
6. 深度問題 6：解釋 QCD 漸近自由與夸克禁閉如何並存。 Deep question 6: Explain how asymptotic freedom and quark confinement coexist in QCD.
7. 深度問題 7：給定哈伯常數與物質—暗能量比例，估算宇宙年齡。 Deep question 7: Given the Hubble constant and the matter–dark-energy fractions, estimate the age of the universe.
8. 深度問題 8：為何微波背景是宇宙約 38 萬歲的快照？ Deep question 8: Why is the microwave background a snapshot of the universe at about 380,000 years?
9. 深度問題 9：給定中微子質量尺度，推導翹翹板機制的重中微子尺度。 Deep question 9: Given the neutrino mass scale, derive the heavy-neutrino scale in the seesaw mechanism.
10. 深度問題 10：為何暗物質不能由標準模型粒子組成？證據鏈是甚麼？ Deep question 10: Why can dark matter not consist of Standard Model particles, and what is the chain of evidence?


---

## 4. 五個 Deep Dive Five Deep Dives

### Deep Dive 1：夸克與輕子 Quarks and Leptons

夸克帶分數電荷（u 型 +2/3、d 型 −1/3）與色荷，輕子電荷 −1 或 0。強子由夸克組成：質子 uud、中子 udd，質子質量絕大部分來自膠子場能量與夸克動能，而非夸克靜質量本身——這是 \(E=mc^2\) 在強作用中的具體呈現。頂夸克質量約 173 GeV，壽命短至來不及形成強子，其衰變產物直接暴露裸夸克性質；底夸克與粲夸克的衰變則是測量 CKM 矩陣元與 CP 破壞的主要場所。

Quarks carry fractional charge (+2/3 for up-type, −1/3 for down-type) and colour charge, while leptons carry charge −1 or 0. Hadrons are built from quarks: the proton is uud and the neutron udd, and most of the proton's mass comes from gluon field energy and quark kinetic energy rather than the quark rest masses themselves — a concrete realisation of \(E=mc^2\) inside the strong interaction. The top quark, at about 173 GeV, decays too quickly to form hadrons, so its decay products expose bare-quark properties directly; bottom and charm decays are the main venues for measuring CKM matrix elements and CP violation.

中微子振盪證明中微子有質量且味本徵態混合，這是首個確證的超越標準模型現象（Super-Kamiokande Collaboration (1998)；SNO Collaboration (2002)）。振盪概率取決於質量平方差與基線除以能量，太陽中微子與大氣中微子實驗給出兩個獨立的質量平方差，說明至少兩個中微子質量非零。絕對質量尺度、質量排序與中微子是否為自身反粒子（馬約拉納性質）仍是開放問題，直接連到翹翹板機制與輕子生成。

Neutrino oscillation proves that neutrinos have mass and that flavour eigenstates mix, the first confirmed phenomenon beyond the Standard Model (Super-Kamiokande Collaboration (1998); SNO Collaboration (2002)). The oscillation probability depends on mass-squared differences and on baseline divided by energy; solar and atmospheric experiments give two independent mass-squared differences, showing that at least two neutrino masses are non-zero. The absolute mass scale, the mass ordering, and whether the neutrino is its own antiparticle (Majorana nature) remain open, connecting directly to the seesaw mechanism and leptogenesis.

| 代 Generation | 夸克 Quarks | 電荷 Charge | 輕子 Leptons | 電荷 Charge |
|---|---|---|---|---|
| 一 First | u, d | +2/3, −1/3 | e, \(\nu_e\) | −1, 0 |
| 二 Second | c, s | +2/3, −1/3 | \(\mu\), \(\nu_\mu\) | −1, 0 |
| 三 Third | t, b | +2/3, −1/3 | \(\tau\), \(\nu_\tau\) | −1, 0 |

```mermaid
mindmap
  root((標準模型 Standard Model))
    費米子 Fermions
      夸克三代 Quarks x3
      輕子三代 Leptons x3
    規範玻色子 Gauge bosons
      光子 Photon
      膠子 Gluon
      W與Z W and Z
    希格斯 Higgs
      質量起源 Mass origin
```

### Deep Dive 2：規範力與跑動耦合 Gauge Forces and Running Couplings

耦合常數隨能量跑動：QED 中真空極化屏蔽電荷，\(\alpha\) 隨能量緩升，由低能的約 1/137 升至 Z 質量處的約 1/128；QCD 中膠子自相互作用反屏蔽，\(\alpha_s\) 隨能量下降，在 Z 質量處約 0.118。QCD \(\beta\) 函數首項係數 \(b_0=11-\tfrac{2}{3}n_f\)，\(n_f=5\) 時 \(b_0=23/3>0\)，保證漸近自由。跑動不是修正項的技術細節，而是量子場論的核心預言，已被不同能量下的截面測量逐點驗證。

Coupling constants run with energy: in QED, vacuum polarisation screens charge so \(\alpha\) rises slowly from about 1/137 at low energy to about 1/128 at the Z mass; in QCD, gluon self-interaction anti-screens, so \(\alpha_s\) falls with energy to about 0.118 at the Z mass. The leading QCD beta-function coefficient is \(b_0=11-\tfrac{2}{3}n_f\), and for \(n_f=5\), \(b_0=23/3>0\), guaranteeing asymptotic freedom. Running is not a technical detail of corrections but a core prediction of quantum field theory, verified point by point by cross-section measurements at different energies.

$$\alpha_s(Q^2)=\frac{4\pi}{b_0\ln(Q^2/\Lambda_{\mathrm{QCD}}^2)},\qquad \Lambda_{\mathrm{QCD}}\approx200\ \mathrm{MeV}$$

三種耦合外推到約 \(10^{16}\) GeV 近乎相交，暗示大統一的可能，但標準模型內並不精確相交，超對稱等擴展可改善之。大統一同時預言質子衰變，現時下限已超過 \(10^{34}\) 年量級，排除了最簡單的模型。這組例子示範了粒子物理的典型推理：低能精密測量加跑動方程，約束高出十個數量級的物理。

Extrapolating the three couplings, they nearly meet near \(10^{16}\) GeV, hinting at grand unification, although they do not meet exactly within the Standard Model and extensions such as supersymmetry can improve the meeting. Grand unification also predicts proton decay, whose lifetime limit now exceeds the \(10^{34}\)-year scale, excluding the simplest models. This example shows the typical reasoning of particle physics: precision low-energy measurement plus running equations constrains physics ten orders of magnitude higher.

```mermaid
flowchart TD
    A["局域規範對稱性 Local gauge symmetry"] --> B["SU3 強作用 Strong"]
    A --> C["SU2 弱作用 Weak"]
    A --> D["U1 超荷 Hypercharge"]
    B --> E["膠子與禁閉 Gluons, confinement"]
    C --> F["W Z 與宇稱破壞 Parity violation"]
    D --> G["與SU2混合成光子與Z Photon and Z"]
```

### Deep Dive 3：希格斯機制 Higgs Mechanism

電弱理論中 \(M_W=gv/2\)，取 \(g\approx0.653\)、\(v=246\) GeV 得 \(M_W\approx80.3\) GeV，與測量約 80.4 GeV 吻合；\(M_Z=\sqrt{g^2+g'^2}\,v/2\)，取 \(g'\approx0.357\) 得約 91.5 GeV，測量約 91.2 GeV，差異來自輻射修正與耦合取值。費米子質量 \(m_f=y_f v/\sqrt{2}\)：頂夸克 \(y_t\approx0.99\) 給 \(m_t\approx172\) GeV，電子 \(y_e\approx2.9\times10^{-6}\)。湯川耦合跨越六個數量級，標準模型不解釋其圖案，這就是味問題的定量表述。

In electroweak theory \(M_W=gv/2\); with \(g\approx0.653\) and \(v=246\) GeV one gets \(M_W\approx80.3\) GeV, matching the measured value near 80.4 GeV, while \(M_Z=\sqrt{g^2+g'^2}\,v/2\) with \(g'\approx0.357\) gives about 91.5 GeV against a measured 91.2 GeV, the difference coming from radiative corrections and coupling values. Fermion masses obey \(m_f=y_f v/\sqrt{2}\): the top Yukawa \(y_t\approx0.99\) gives \(m_t\approx172\) GeV, while the electron Yukawa is \(y_e\approx2.9\times10^{-6}\). Yukawa couplings span six orders of magnitude with no explanation in the Standard Model — the quantitative statement of the flavour problem.

$$M_W=\frac{gv}{2},\qquad M_Z=\frac{\sqrt{g^2+g'^2}\,v}{2},\qquad m_f=\frac{y_f v}{\sqrt{2}},\qquad \frac{M_W}{M_Z}=\cos\theta_W$$

希格斯玻色子的耦合正比於所耦合粒子的質量，這是機制的可檢驗核心：LHC 測量希格斯產生率與各衰變分支比，至今與標準模型預言在約一成精度內一致。任何偏離都指向擴展希格斯部門或新粒子。層級問題則追問：希格斯質量受量子修正推向普朗克尺度，為何停留在 125 GeV？超對稱、複合希格斯與額外維度都是回應，但均未獲實驗支持。

Higgs couplings are proportional to the masses of the particles they couple to, and that proportionality is the testable core of the mechanism: LHC measurements of Higgs production rates and decay branching ratios agree with Standard Model predictions to roughly ten percent so far, and any deviation would point to an extended Higgs sector or new particles. The hierarchy problem asks why the Higgs mass stays at 125 GeV when quantum corrections push it toward the Planck scale; supersymmetry, composite Higgs models, and extra dimensions are all responses, none yet experimentally supported.

```mermaid
sequenceDiagram
    participant T as 理論 Theory
    participant L as LHC
    participant D as 探測器 Detector
    T->>L: 預言125 GeV級玻色子 Predict scalar
    L->>D: 質子對撞產生希格斯 Produce Higgs
    D->>T: 雙光子與四輕子信號 Diphoton, four-lepton
    T->>T: 耦合測量驗證質量起源 Test couplings
```

### Deep Dive 4：宇宙學連結 Cosmological Connections

弗里德曼方程把膨脹率與能量密度相連，是宇宙學的骨幹方程。哈伯常數 \(H_0\approx67.4\) km s\(^{-1}\) Mpc\(^{-1}\)（Planck Collaboration (2020)）給哈伯時間 \(1/H_0\approx145\) 億年；計入物質減速與暗能量加速的完整積分得宇宙年齡約 138 億年。注意原文把 \(1/H_0\) 直接寫成 138 億年是錯誤等式：哈伯時間只是量級估計，精確年齡必須積分膨脹歷史，且結果巧合地接近哈伯時間。

The Friedmann equation links the expansion rate to the energy density and is the backbone equation of cosmology. The Hubble constant \(H_0\approx67.4\) km s\(^{-1}\) Mpc\(^{-1}\) (Planck Collaboration (2020)) gives a Hubble time \(1/H_0\approx14.5\) billion years; the full integral including matter deceleration and dark-energy acceleration gives an age of about 13.8 billion years. Note that the original text wrote \(1/H_0\) as directly equal to 13.8 billion years, which is a false equality: the Hubble time is only an order-of-magnitude estimate, the precise age requires integrating the expansion history, and the result happens to lie close to the Hubble time.

$$H^2=\left(\frac{\dot a}{a}\right)^2=\frac{8\pi G}{3}\rho-\frac{kc^2}{a^2}+\frac{\Lambda c^2}{3},\qquad T(z)=T_0(1+z)$$

大爆炸核合成預言氦質量分數約 25%、氘豐度與觀測吻合，是熱大爆炸的定量證據，且對中微子種類與重子密度敏感。複合時期紅移 \(z\approx1100\)，溫度 \(T=2.725\times1101\approx3000\) K，微波背景即該時期光子紅移至今；其溫度漲落約 \(10^{-5}\) 量級，聲學峰結構同時量出物質、暗物質與暗能量比例。宇宙學因此既是粒子物理的檢驗場，也是其參數來源。

Big Bang nucleosynthesis predicts a helium mass fraction near 25 percent and a deuterium abundance matching observation, quantitative evidence for the hot Big Bang that is also sensitive to the number of neutrino species and the baryon density. At recombination the redshift was \(z\approx1100\) and the temperature \(T=2.725\times1101\approx3000\) K; the microwave background is those photons redshifted to today, its temperature fluctuations are of order \(10^{-5}\), and its acoustic peak structure simultaneously measures the matter, dark matter, and dark energy fractions. Cosmology is thus both a testing ground for particle physics and a source of its parameters.

```mermaid
timeline
    title 宇宙簡史 Cosmic timeline
    暴脹時期 Inflation : 約10的負36次方秒
    電弱相變 Electroweak : 約10的負12次方秒
    核合成 Nucleosynthesis : 首數分鐘
    複合 Recombination : 約38萬年 微波背景釋放
    首批恆星 First stars : 約2億年
    今日 Today : 138億年 加速膨脹
```

### Deep Dive 5：超越標準模型 Beyond the Standard Model

候選方向包括：超對稱（每粒子有自旋差 1/2 的夥伴，穩定最輕超對稱粒子可作暗物質，並緩解層級問題）、大統一（夸克輕子統一、預言質子衰變）、額外維度、軸子（解強 CP 問題並可作暗物質）。暗物質證據來自星系旋轉曲線、引力透鏡、星系團碰撞與微波背景聲學峰，成分約佔宇宙能量 27%，暗能量約 68%，普通物質僅約 5%（Planck Collaboration (2020)）。LHC 至今未發現超對稱粒子，把許多模型推向更高質量，屬科學的正常約束過程，而非理論的失敗宣告。

Candidate directions include supersymmetry (a spin-differing partner for every particle, with a stable lightest supersymmetric particle as dark matter and relief for the hierarchy problem), grand unification (quarks and leptons unified, proton decay predicted), extra dimensions, and axions (solving the strong CP problem and possibly forming dark matter). Evidence for dark matter comes from galaxy rotation curves, gravitational lensing, colliding galaxy clusters, and microwave background acoustic peaks; it makes up about 27 percent of the cosmic energy budget, dark energy about 68 percent, and ordinary matter only about 5 percent (Planck Collaboration (2020)). The LHC has found no supersymmetric particles so far, pushing many models to higher masses — a normal process of scientific constraint, not a declaration of theoretical failure.

選模型時應同時檢查三本帳：對撞機帳（是否已被排除）、宇宙學帳（豐度、結構形成、核合成是否相容）、精密帳（電偶極矩、味改變過程是否超限）。一個只在單一實驗上「解釋」異常、卻違反另外兩本帳的模型，通常不值得投入。這種三帳檢查，正是把本課心智模型轉化為研究判斷的實作方法。

When choosing models, check three ledgers at once: the collider ledger (is it already excluded?), the cosmology ledger (are abundance, structure formation, and nucleosynthesis compatible?), and the precision ledger (do electric dipole moments and flavour-changing processes stay within limits?). A model that explains an anomaly in one experiment while violating the other two ledgers is usually not worth pursuing. This three-ledger check is the practical method for turning this course's mental models into research judgement.

```mermaid
pie title 宇宙能量成分 Cosmic energy budget
    "暗能量 Dark energy" : 68.5
    "暗物質 Dark matter" : 26.5
    "普通物質 Ordinary matter" : 5.0
```


---

## 5. 十條編號詳解 Numbered Detailed Solutions

### 詳解 1：為何三代？

理論上，每代費米子使規範反常相消，但代數本身不被固定：反常抵消約束的是每一代的電荷組合，而非代的總數。至少三代才有足夠參數在 CKM 矩陣中產生不可約的 CP 破壞相位，兩代時混合矩陣可被重新定義為實矩陣。觀測上，Z 玻色子不可見衰變寬度精確計數輕中微子種類為 \(2.984\pm0.008\)，即恰好三代輕中微子；第四代重費米子受希格斯產生率與電弱精密測量強烈約束。結論：三代是觀測事實加 CP 破壞的最低要求，深層原因未明。

In theory, each generation cancels gauge anomalies, but the number of generations itself is not fixed: anomaly cancellation constrains the charge combination within each generation, not the total count. At least three generations are needed for the CKM matrix to contain an irreducible CP-violating phase, since with two generations the mixing matrix can be redefined to be real. Observationally, the invisible decay width of the Z boson counts light neutrino species as \(2.984\pm0.008\), exactly three, and a fourth generation of heavy fermions is strongly constrained by Higgs production rates and electroweak precision measurements. Conclusion: three generations is an observed fact and the minimum for CP violation, with its deeper reason unknown.

### 詳解 2：截面計算

\(e^+e^-\to\mu^+\mu^-\) 經虛光子（s 通道），在 \(\sqrt{s}\) 遠大於緲子質量時總截面 \(\sigma=4\pi\alpha^2/(3s)\)，其中 \(s\) 為質心能量平方、採用自然單位。取 \(\sqrt{s}=10\) GeV：\(\sigma=4\pi/(3\times137^2\times100)\approx2.23\times10^{-6}\) GeV\(^{-2}\)；用換算 \(1\ \mathrm{GeV}^{-2}=0.389\) mb，得約 0.87 nb。若對撞機亮度為 \(10^{34}\) cm\(^{-2}\)s\(^{-1}\)，事件率約每秒數千個量級，說明截面、亮度與事件率的換算如何決定實驗設計。

The process \(e^+e^-\to\mu^+\mu^-\) proceeds through a virtual photon (the s-channel), and when \(\sqrt{s}\) far exceeds the muon mass the total cross section is \(\sigma=4\pi\alpha^2/(3s)\), with \(s\) the squared centre-of-mass energy in natural units. At \(\sqrt{s}=10\) GeV, \(\sigma=4\pi/(3\times137^2\times100)\approx2.23\times10^{-6}\) GeV\(^{-2}\); using the conversion \(1\ \mathrm{GeV}^{-2}=0.389\) mb gives about 0.87 nb. With a collider luminosity of \(10^{34}\) cm\(^{-2}\)s\(^{-1}\), the event rate is of order thousands per second, showing how the conversion among cross section, luminosity, and event rate determines experimental design.

$$\sigma(e^+e^-\to\mu^+\mu^-)=\frac{4\pi\alpha^2}{3s},\qquad N=\mathcal{L}\,\sigma\,t$$

Bhabha 散射 \(e^+e^-\to e^+e^-\) 另有 t 通道光子交換貢獻，與 s 通道干涉，前向散射峰顯著增強，因此常用作亮度監測的標準燭光。兩者的對比示範了費曼圖的讀法：同一 QED 頂點、不同圖拓撲，給出截然不同的角分布；學會由圖寫振幅、由振幅平方得截面，是本課計算訓練的核心技能。

Bhabha scattering, \(e^+e^-\to e^+e^-\), has an additional t-channel photon-exchange contribution that interferes with the s-channel and strongly enhances the forward peak, so it serves as a standard candle for luminosity monitoring. The contrast demonstrates how to read Feynman diagrams: the same QED vertex with different diagram topologies gives entirely different angular distributions, and learning to write amplitudes from diagrams and square them into cross sections is the core calculational skill of this course.

### 詳解 3：宇稱破壞

弱作用只耦合左手費米子與右手反費米子，即 V−A 結構，鏡像反射把左手變右手，故宇稱必然不守恆。Lee and Yang (1956) 指出宇稱守恆在弱作用中從未被檢驗並提出實驗方案；Wu et al. (1957) 以極化鈷-60 的 \(\beta\) 衰變證明電子發射方向相對核自旋不對稱，宇稱不守恆。此發現推翻宇稱守恆的普適假設，是物理學史的里程碑，也直接塑造了電弱理論的手徵結構。

The weak interaction couples only to left-handed fermions and right-handed antifermions, the V−A structure; mirror reflection turns left into right, so parity must be violated. Lee and Yang (1956) pointed out that parity conservation had never been tested in weak interactions and proposed experiments; Wu et al. (1957) used polarised cobalt-60 beta decay to show that electron emission is asymmetric relative to the nuclear spin, so parity is not conserved. The discovery overturned the assumed universality of parity conservation, stands as a milestone in physics, and directly shaped the chiral structure of electroweak theory.

### 詳解 4：W、Z 質量

代入 Deep Dive 3 的公式驗算：\(M_W=gv/2=0.653\times246/2\approx80.3\) GeV；\(M_Z=\sqrt{g^2+g'^2}\,v/2=\sqrt{0.653^2+0.357^2}\times246/2\approx91.5\) GeV。比值 \(M_W/M_Z=\cos\theta_W\) 定義 Weinberg 角，\(\sin^2\theta_W\approx0.231\)。與測量值（約 80.4 與 91.2 GeV）的微小差異來自輻射修正，這正是電弱精密物理利用圈圖約束頂夸克與希格斯質量的原理：樹圖給量級，圈圖給精度。

Substituting into the formulae of Deep Dive 3: \(M_W=gv/2=0.653\times246/2\approx80.3\) GeV and \(M_Z=\sqrt{g^2+g'^2}\,v/2=\sqrt{0.653^2+0.357^2}\times246/2\approx91.5\) GeV. The ratio \(M_W/M_Z=\cos\theta_W\) defines the Weinberg angle, with \(\sin^2\theta_W\approx0.231\). The small differences from the measured values (about 80.4 and 91.2 GeV) come from radiative corrections, which is exactly how electroweak precision physics used loop diagrams to constrain the top quark and Higgs masses: tree level gives the scale, loops give the precision.

### 詳解 5：重子生成

Sakharov (1967) 三條件是：重子數破壞、C 與 CP 破壞、偏離熱平衡，缺一不可——平衡態下任何不對稱都會被逆反應洗掉。觀測重子—光子比 \(\eta\approx6.1\times10^{-10}\)，即每十億個光子約對應一個多餘重子。標準模型雖有 sphaleron 提供的重子數破壞與 CKM 的 CP 破壞，但電弱相變為平滑過渡、CP 破壞量不足約十個數量級，無法產生觀測不對稱，故重子生成是新物理的證據之一。候選機制包括輕子生成：重中微子衰變先產生輕子不對稱，再經 sphaleron 轉化為重子不對稱。

The three conditions of Sakharov (1967) are baryon-number violation, C and CP violation, and departure from thermal equilibrium, all indispensable — in equilibrium any asymmetry is washed out by inverse reactions. The observed baryon-to-photon ratio is \(\eta\approx6.1\times10^{-10}\), roughly one excess baryon per billion photons. The Standard Model has baryon-number violation from sphalerons and CP violation from the CKM matrix, but its electroweak transition is a smooth crossover and its CP violation falls short by about ten orders of magnitude, so baryogenesis is evidence for new physics. Candidate mechanisms include leptogenesis, where heavy-neutrino decay first creates a lepton asymmetry that sphalerons convert into a baryon asymmetry.

### 詳解 6：漸近自由與禁閉

短距時 \(\alpha_s\) 小，夸克近自由，深非彈性散射中電子看到的是近乎自由的點狀部分子；拉開夸克對，色場被壓縮成場管，能量隨距離近似線性增長，達阈值時產生新夸克—反夸克對，結果是兩個強子而非裸夸克，這就是禁閉與噴注的來源。同一 \(\beta\) 函數的符號同時解釋兩端行為：高能弱耦合可用微擾論，低能強耦合需格點 QCD 等非微擾方法，是 QCD 的標誌性結構。

At short distance \(\alpha_s\) is small and quarks are nearly free; in deep inelastic scattering the electron sees almost free point-like partons. Pulling a quark pair apart squeezes the colour field into a flux tube whose energy grows roughly linearly with distance, until creating a new quark–antiquark pair becomes favourable, yielding two hadrons rather than bare quarks — the origin of confinement and jets. The sign of the same beta function explains both ends: weak coupling at high energy admits perturbation theory, while strong coupling at low energy needs non-perturbative methods such as lattice QCD, the signature structure of QCD.

### 詳解 7：宇宙年齡

哈伯時間 \(1/H_0\) 只是量級估計：\(H_0=67.4\) km s\(^{-1}\) Mpc\(^{-1}\) 換算得約 145 億年。完整年齡須積分膨脹歷史，物質使膨脹減速、暗能量使近期加速，淨結果約 138 億年，與球狀星團年齡下限相容。本地距離階梯測得的 \(H_0\) 較高（約 73 km s\(^{-1}\) Mpc\(^{-1}\) 量級），與微波背景推得值之間的張力是現時宇宙學的活躍問題，本科層面應知道兩種測量方法與其系統誤差來源，而非只記一個數字。

The Hubble time \(1/H_0\) is only an order-of-magnitude estimate: \(H_0=67.4\) km s\(^{-1}\) Mpc\(^{-1}\) converts to about 14.5 billion years. The full age requires integrating the expansion history, with matter decelerating the expansion and dark energy accelerating it recently, giving a net result near 13.8 billion years, compatible with lower limits from globular cluster ages. The local distance ladder measures a higher \(H_0\), around 73 km s\(^{-1}\) Mpc\(^{-1}\), and the tension with the microwave-background value is an active problem in cosmology; at undergraduate level one should know both measurement methods and their systematic uncertainties rather than memorise a single number.

$$t_0=\int_0^{\infty}\frac{dz}{(1+z)H(z)},\qquad H(z)=H_0\sqrt{\Omega_m(1+z)^3+\Omega_\Lambda}$$

### 詳解 8：微波背景快照

宇宙早期是電子—光子湯，光子頻繁散射、平均自由程極短，宇宙不透明。溫度降至約 3000 K（宇宙年齡約 38 萬年、紅移約 1100）時，電子與質子複合成中性氫，光子平均自由程驟增至宇宙尺度，開始自由傳播至今，波長被膨脹拉長約 1100 倍，成為 2.725 K 的微波。溫度漲落約 \(10^{-5}\) 量級，記錄原初密度擾動與聲學振盪；說它是「快照」，是因為光子自複合後幾乎不再散射，攜帶了那一刻的圖像。

The early universe was an electron–photon plasma in which photons scattered constantly with a tiny mean free path, so the universe was opaque. When the temperature fell to about 3000 K — at an age near 380,000 years and redshift near 1100 — electrons combined with protons into neutral hydrogen, the photon mean free path jumped to cosmic scales, and photons began free-streaming to today, their wavelengths stretched about 1100-fold into 2.725 K microwaves. Temperature fluctuations of order \(10^{-5}\) record the primordial density perturbations and acoustic oscillations; it is a snapshot because photons have barely scattered since recombination and carry the image of that moment.

### 詳解 9：翹翹板機制

輕中微子質量 \(m_\nu\sim m_D^2/M_R\)，其中 \(m_D\) 是狄拉克質量、\(M_R\) 是重馬約拉納中微子質量。取 \(m_D\sim100\) GeV（電弱尺度量級）、觀測 \(m_\nu\sim0.1\) eV \(=10^{-10}\) GeV，得 \(M_R\sim10^4/10^{-10}=10^{14}\) GeV，接近大統一尺度。小質量因此被解釋為重尺度的壓抑，而非精細調節：\(M_R\) 越重，\(m_\nu\) 越輕，如翹翹板兩端。此機制同時為輕子生成提供重中微子衰變的舞台，把中微子質量與物質—反物質不對稱連成同一故事。

The light neutrino mass obeys \(m_\nu\sim m_D^2/M_R\), where \(m_D\) is a Dirac mass and \(M_R\) the heavy Majorana neutrino mass. Taking \(m_D\sim100\) GeV, of electroweak scale, and the observed \(m_\nu\sim0.1\) eV \(=10^{-10}\) GeV gives \(M_R\sim10^4/10^{-10}=10^{14}\) GeV, near the grand unification scale. The small mass is thus explained as suppression by a heavy scale rather than fine tuning: the heavier \(M_R\), the lighter \(m_\nu\), like the two ends of a seesaw. The mechanism also provides heavy-neutrino decays as the stage for leptogenesis, tying neutrino mass and the matter–antimatter asymmetry into one story.

### 詳解 10：暗物質非標準模型粒子

逐一排除：中微子太輕且熱運動太快，屬熱暗物質，無法形成觀測到的結構，且豐度不足；質子、中子與電子帶電或參與電磁作用，會發光並受核合成豐度嚴格限制；其餘標準模型粒子不穩定，早已衰變。暗物質須同時滿足電中性、穩定或極長壽、冷（非相對論性退耦）、豐度正確四個條件，標準模型無一候選滿足全部。證據鏈則由星系旋轉曲線、引力透鏡、星系團碰撞中質量與氣體分離、微波背景聲學峰四條獨立線索組成，互相印證。

Eliminate candidates one by one: neutrinos are too light and move too fast, constituting hot dark matter that cannot form the observed structure and has insufficient abundance; protons, neutrons, and electrons are charged or electromagnetically active, would shine, and are tightly limited by nucleosynthesis abundances; every other Standard Model particle is unstable and long decayed. Dark matter must simultaneously be electrically neutral, stable or extremely long-lived, cold (non-relativistic at decoupling), and correctly abundant, and no Standard Model candidate meets all four conditions. The evidence chain comprises four independent strands — galaxy rotation curves, gravitational lensing, the separation of mass from gas in colliding galaxy clusters, and microwave background acoustic peaks — corroborating one another.


---

## 6. 綜合圖與檢查清單 Synthesis and Checklist

把全課壓縮成一條時間線：宇宙由高溫對稱相冷卻，依序穿過電弱破缺、強子化、核合成與複合，最後進入結構形成與暗能量主導的加速膨脹。每一步的溫度與時間都由粒子物理參數決定，每一步的遺跡——重子不對稱、輕元素豐度、微波背景、星系分布——都是可觀測的檢驗。讀者若能沿這條線逐步說出「發生甚麼、為何、證據何在」，便掌握了本課的骨架。

Compress the whole course into one timeline: cooling from a hot symmetric phase, the universe passes in sequence through electroweak breaking, hadronisation, nucleosynthesis, and recombination, and finally enters structure formation and dark-energy-dominated accelerated expansion. The temperature and time of each step are set by particle physics parameters, and each step leaves an observable relic — the baryon asymmetry, light-element abundances, the microwave background, the galaxy distribution — as its test. A reader who can walk along this line stating what happened, why, and what the evidence is, has mastered the skeleton of the course.

```mermaid
stateDiagram-v2
    [*] --> 高溫對稱相
    高溫對稱相 --> 電弱破缺: 冷卻至246 GeV
    電弱破缺 --> 強子化: QCD相變
    強子化 --> 核合成: 約1 MeV
    核合成 --> 複合: 約0.3 eV
    複合 --> 結構形成: 引力凝聚
    結構形成 --> 加速膨脹: 暗能量主導
```

- [ ] 能寫出規範群並對應媒介粒子 Write the gauge group and match mediators
- [ ] 能驗算 W 質量、截面與宇宙年齡量級 Check W mass, cross section, cosmic age
- [ ] 能陳述薩哈羅夫三條件 State Sakharov's three conditions
- [ ] 能區分暗物質與暗能量的證據 Distinguish dark matter and dark energy evidence
- [ ] 能說明中微子振盪為何超越標準模型 Explain why neutrino oscillation exceeds the Standard Model
- [ ] 能用三本帳評估新模型 Assess new models with the three ledgers

自學建議是配合 Griffiths 的粒子物理入門教材做截面與衰變計算，再以 Schwartz 的量子場論教材補足規範理論與跑動耦合的推導；宇宙學部分則對照 Planck Collaboration (2020) 的參數表練習量級估算。每讀完一章，回到本檔案的十條深度問題自測一次，能不看詳解完整推導，才算真正內化。粒子物理與宇宙學的共同美感，在於同一組數字在相差四十個數量級的尺度上互相鎖定。

For self-study, pair Griffiths' introductory particle physics text for cross-section and decay calculations with Schwartz's quantum field theory text for gauge theory and running couplings, and practise order-of-magnitude estimates against the parameter table of Planck Collaboration (2020) for cosmology. After each chapter, return to the ten deep questions here and test yourself; only when you can derive the answers without looking at the solutions is the material truly internalised. The shared beauty of particle physics and cosmology is that the same set of numbers locks together across forty orders of magnitude of scale.

---

## 7. 量級估算練習 Order-of-Magnitude Practice

第一個練習是力程估算：媒介粒子質量 \(M\) 給出力程約 \(\hbar c/(Mc^2)\)，取 \(\hbar c\approx197\) MeV·fm，W 質量 80 GeV 給力程約 \(197/80000\) fm，約 \(2.5\times10^{-18}\) 米；光子無質量故電磁力長程，π 介子質量約 140 MeV 給核力程約 1.4 fm。這個估算把「質量—力程」對應關係變成可心算的工具，適用於任何新媒介粒子的搜尋策略評估。

The first exercise estimates force range: a mediator of mass \(M\) gives a range near \(\hbar c/(Mc^2)\); with \(\hbar c\approx197\) MeV·fm, the 80 GeV W gives about \(197/80000\) fm, roughly \(2.5\times10^{-18}\) metres, while the massless photon makes electromagnetism long-ranged and the roughly 140 MeV pion gives a nuclear range near 1.4 fm. This estimate turns the mass–range correspondence into a mental-arithmetic tool applicable to search strategies for any new mediator particle.

第二個練習是溫度—時間關係：輻射主導時期 \(T\approx1\ \mathrm{MeV}\times(1\ \mathrm{s}/t)^{1/2}\)，故宇宙年齡一秒時溫度約 MeV 量級，正是中微子退耦與核合成開始的時刻；年齡 \(10^{-12}\) 秒時溫度約 \(10^{6}\) MeV，即 TeV 量級，涵蓋電弱尺度。用這條關係，讀者可把任何粒子質量換算成它在宇宙中「退耦或凍結」的時刻。

The second exercise is the temperature–time relation: in the radiation-dominated era \(T\approx1\ \mathrm{MeV}\times(1\ \mathrm{s}/t)^{1/2}\), so at an age of one second the temperature is of order an MeV, exactly when neutrinos decouple and nucleosynthesis begins; at \(10^{-12}\) seconds it is about \(10^{6}\) MeV, the TeV scale covering the electroweak transition. With this relation, any particle mass can be converted into the cosmic moment when it decoupled or froze out.

第三個練習是豐度估算：熱殘留暗物質的豐度反比於其湮滅截面，弱作用量級的截面恰好給出觀測到的暗物質豐度，這就是所謂 WIMP 奇蹟。它不是證明，卻是定量巧合的範例：若暗物質質量在百 GeV 量級且耦合為弱作用強度，熱退耦自動留下正確豐度。直接探測與對撞機搜尋至今未果，使這個圖像受壓，但估算本身仍是評估任何暗物質候選者的第一道檢查。

The third exercise estimates abundance: the relic abundance of thermal dark matter is inversely proportional to its annihilation cross section, and a weak-scale cross section happens to give the observed abundance — the so-called WIMP miracle. It is not a proof, but a quantitative coincidence worth noting: if dark matter weighs around a hundred GeV and couples with weak strength, thermal freeze-out automatically leaves the correct abundance. Null results from direct detection and collider searches now pressure this picture, yet the estimate remains the first check for any dark matter candidate.

| 量 Quantity | 估算 Estimate | 用途 Use |
|---|---|---|
| 弱力程 Weak range | 約 \(10^{-18}\) 米 | 解釋弱作用緩慢 |
| 核力程 Nuclear range | 約 1.4 fm | 核子間作用尺度 |
| 核合成溫度 BBN temperature | 約 1 MeV | 輕元素豐度 |
| 複合溫度 Recombination | 約 3000 K | 微波背景釋放 |
| 翹翹板尺度 Seesaw scale | 約 \(10^{14}\) GeV | 中微子小質量 |
| 統一尺度 Unification scale | 約 \(10^{16}\) GeV | 耦合相交 |

```mermaid
graph LR
    A["粒子質量 Mass"] --> B["力程 Range"]
    A --> C["退耦時刻 Freeze-out"]
    C --> D["遺跡豐度 Relic abundance"]
    B --> E["搜尋策略 Search strategy"]
    D --> F["宇宙學檢驗 Cosmology test"]
```

完成三個練習後，讀者應能不查表說出：為何弱作用緩慢、核合成發生在宇宙首分鐘、暗物質候選者為何常被放在弱作用尺度。這三個答案分別對應力程、溫度—時間與豐度三條估算鏈，是本課把微觀參數連到宏觀歷史的三條主幹道。任何新理論若在這三條鏈上給出與觀測矛盾的量級，無需精密計算即可初步排除。

After these three exercises, the reader should be able to state without tables why the weak interaction is slow, why nucleosynthesis happened in the first minutes, and why dark matter candidates are so often placed at the weak scale. The three answers correspond to the range, temperature–time, and abundance estimation chains — the three trunk roads connecting microscopic parameters to macroscopic history in this course. Any new theory whose orders of magnitude contradict observation along these chains can be provisionally excluded without precision calculation.

---

## References 參考文獻

- ATLAS Collaboration (2012). Observation of a new particle in the search for the Standard Model Higgs boson with the ATLAS detector at the LHC. *Physics Letters B*, 716, 1–29.
- CMS Collaboration (2012). Observation of a new boson at a mass of 125 GeV with the CMS experiment at the LHC. *Physics Letters B*, 716, 30–61.
- Griffiths, D. (2008). *Introduction to Elementary Particles* (2nd ed.). Wiley-VCH.
- Gross, D. J., and Wilczek, F. (1973). Ultraviolet behavior of non-Abelian gauge theories. *Physical Review Letters*, 30, 1343–1346.
- Lee, T. D., and Yang, C. N. (1956). Question of parity conservation in weak interactions. *Physical Review*, 104, 254–258.
- Particle Data Group (2024). Review of particle physics. *Physical Review D*, 110, 030001.
- Planck Collaboration (2020). Planck 2018 results. VI. Cosmological parameters. *Astronomy & Astrophysics*, 641, A6.
- Politzer, H. D. (1973). Reliable perturbative results for strong interactions? *Physical Review Letters*, 30, 1346–1349.
- Sakharov, A. D. (1967). Violation of CP invariance, C asymmetry, and baryon asymmetry of the universe. *JETP Letters*, 5, 24–27.
- Schwartz, M. D. (2014). *Quantum Field Theory and the Standard Model*. Cambridge University Press.
- SNO Collaboration (2002). Direct evidence for neutrino flavor transformation from neutral-current interactions in the Sudbury Neutrino Observatory. *Physical Review Letters*, 89, 011301.
- Super-Kamiokande Collaboration (1998). Evidence for oscillation of atmospheric neutrinos. *Physical Review Letters*, 81, 1562–1567.
- Weinberg, S. (1967). A model of leptons. *Physical Review Letters*, 19, 1264–1266.
- Wu, C. S., Ambler, E., Hayward, R. W., Hoppes, D. D., and Hudson, R. P. (1957). Experimental test of parity conservation in beta decay. *Physical Review*, 105, 1413–1415.
- Yang, C. N., and Mills, R. L. (1954). Conservation of isotopic spin and isotopic gauge invariance. *Physical Review*, 96, 191–195.

修正紀錄：原文以牛頓第二定律、光子能量等通用公式充數，並把哈伯時間直接寫成宇宙年齡，本版改為本課真正的場論與宇宙學方程，並更正為哈伯時間約 145 億年、完整積分約 138 億年；原文參考文獻中的佔位條目已刪除，改為可查證的真實文獻。

Correction note: the original padded the text with generic formulae such as Newton's second law and photon energy, and wrote the Hubble time as directly equal to the age of the universe; this version uses the actual field-theory and cosmology equations of the course and corrects the numbers to a Hubble time near 14.5 billion years with a full integral near 13.8 billion years. Placeholder entries in the original reference list have been removed and replaced with verifiable real literature.
