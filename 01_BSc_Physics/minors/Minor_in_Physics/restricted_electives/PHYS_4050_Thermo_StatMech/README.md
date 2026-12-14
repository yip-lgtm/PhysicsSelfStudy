# PHYS — Thermodynamics and Statistical Mechanics 熱力學與統計力學

> HKUST PHYS 4050 Thermo StatMech（cross-listed，minor restricted elective）· advanced undergraduate
> Bilingual 深度自學檔案 · 中英對照

熱力學研究嘅唔係單一粒子嘅軌跡，而係由極大量自由度組成嘅系統喺宏觀尺度上呈現嘅規律：溫度、壓力、熵、化學勢呢啲量點樣互相約束，能量點樣喺熱、功同物質交換之間流動，同埋點解某啲過程可以自發發生、某啲過程永遠唔會逆轉。統計力學就係要由微觀狀態嘅計數同概率出發，解釋呢啲宏觀規律點解成立，以及佢哋喺邊啲條件下失效。兩者合埋，先至係完整嘅圖像：熱力學俾出唔依賴微觀模型嘅普適約束，統計力學俾出可以計算嘅微觀機制。

Thermodynamics does not study the trajectory of a single particle. It studies the regularities shown at macroscopic scales by systems with an enormous number of degrees of freedom: how temperature, pressure, entropy and chemical potential constrain one another, how energy flows among heat, work and matter exchange, and why some processes occur spontaneously while others never run in reverse. Statistical mechanics starts from counting microscopic states and their probabilities, and explains why those macroscopic regularities hold and under what conditions they fail. Together they form the complete picture: thermodynamics gives universal constraints independent of microscopic models, while statistical mechanics gives computable microscopic mechanisms.

呢一科嘅先修要求係完整嘅本科物理同數學成熟度：多變量微積分、偏微分同全微分、概率分佈、簡單嘅量子態計數，以及對理想氣體、諧振子同電磁輻射嘅基本認識。學習時最重要嘅習慣係時刻分清楚三件事：系統同環境嘅邊界喺邊、邊啲變量被固定、過程係可逆定係不可逆。好多看似矛盾嘅結論——例如熵增加定律同微觀可逆性、負溫度同絕對零度——其實都係因為呢三件事未講清楚而產生嘅假矛盾。

The prerequisites are a full undergraduate physics background and mathematical maturity: multivariable calculus, partial and total differentials, probability distributions, elementary counting of quantum states, and basic familiarity with ideal gases, harmonic oscillators and electromagnetic radiation. The most important study habit is to keep three things clear at all times: where the boundary between system and surroundings lies, which variables are held fixed, and whether a process is reversible or irreversible. Many apparently contradictory conclusions, such as the entropy increase law versus microscopic reversibility, or negative temperature versus absolute zero, are false contradictions arising because these three things were not stated clearly.

## 雙語關鍵概念表 Bilingual Key Concepts Table

| English | 中文 | Meaning / 意義 |
|---|---|---|
| thermodynamic system | 熱力學系統 | 被劃定研究嘅物質或輻射範圍 / the delimited matter or radiation under study |
| surroundings | 環境 | 系統以外、可以交換能量或物質嘅部分 / everything outside that may exchange energy or matter |
| state variable | 狀態變量 | 只依賴現時狀態、唔依賴路徑嘅量 / a quantity depending only on the present state, not the path |
| internal energy $U$ | 內能 | 系統微觀動能同勢能嘅總和 / total microscopic kinetic and potential energy |
| heat $Q$ | 熱 | 因溫度差而傳遞嘅能量，屬過程量 / energy transferred due to temperature difference; a process quantity |
| work $W$ | 功 | 宏觀力乘位移傳遞嘅能量，屬過程量 / energy transferred by macroscopic force through displacement |
| entropy $S$ | 熵 | 微觀狀態數嘅對數度量，$S=k_B\ln\Omega$ / logarithmic measure of the number of microstates |
| temperature $T$ | 溫度 | $1/T=(\partial S/\partial U)_{V,N}$ 嘅定義量 / defined by the derivative of entropy with respect to energy |
| pressure $P$ | 壓力 | $P/T=(\partial S/\partial V)_{U,N}$ / conjugate to volume in the fundamental relation |
| chemical potential $\mu$ | 化學勢 | 加一個粒子所需嘅自由能代價 / free-energy cost of adding one particle |
| enthalpy $H=U+PV$ | 焓 | 定壓過程入面方便嘅能量函數 / convenient energy function at constant pressure |
| Helmholtz free energy $F=U-TS$ | 亥姆霍茲自由能 | 定溫定容下可提取嘅最大功 / maximum extractable work at constant $T,V$ |
| Gibbs free energy $G=U-TS+PV$ | 吉布斯自由能 | 定溫定壓下自發性嘅判據 / criterion of spontaneity at constant $T,P$ |
| grand potential $\Phi_G=U-TS-\mu N$ | 巨勢 | 定溫定化學勢下嘅勢函數 / potential at constant $T,\mu$ |
| Legendre transform | 勒讓德變換 | 交換自然變量而唔損失資訊嘅變換 / exchanging natural variables without losing information |
| Maxwell relations | 麥克斯韋關係 | 混合偏微分相等俾出嘅可測量關係 / measurable relations from equality of mixed partials |
| microstate | 微觀狀態 | 系統全部自由度嘅一個完整指定 / one complete specification of all degrees of freedom |
| macrostate | 宏觀狀態 | 由少數宏觀變量指定嘅狀態集合 / a set of states specified by few macroscopic variables |
| multiplicity $\Omega$ | 多重度 | 與某宏觀狀態相容嘅微觀狀態數 / number of microstates compatible with a macrostate |
| partition function $Z$ | 配分函數 | 玻爾茲曼因子嘅總和，生成全部熱力學量 / sum of Boltzmann factors generating all thermodynamics |
| microcanonical ensemble | 微正則系綜 | 固定 $U,V,N$ 嘅系綜 / ensemble at fixed $U,V,N$ |
| canonical ensemble | 正則系綜 | 固定 $T,V,N$、與熱庫接觸嘅系綜 / ensemble at fixed $T,V,N$ in contact with a heat bath |
| grand canonical ensemble | 巨正則系綜 | 固定 $T,V,\mu$、可交換粒子嘅系綜 / ensemble at fixed $T,V,\mu$ exchanging particles |
| Boltzmann factor | 玻爾茲曼因子 | $e^{-E/k_BT}$，能量越高概率越低 / $e^{-E/k_BT}$; higher energy means lower probability |
| equipartition | 能均分 | 每個二次自由度平均 $\tfrac12 k_BT$ / each quadratic degree carries mean $\tfrac12 k_BT$ |
| heat capacity | 熱容量 | 升溫一度所需嘅熱，依賴約束條件 / heat needed per degree, depending on constraints |
| adiabatic process | 絕熱過程 | 無熱交換、$Q=0$ 嘅過程 / a process with no heat exchange |
| reversible process | 可逆過程 | 準靜態且無耗散、熵產生為零 / quasi-static, dissipation-free, zero entropy production |
| Carnot cycle | 卡諾循環 | 兩條等溫線加兩條絕熱線嘅理想循環 / ideal cycle of two isotherms and two adiabats |
| phase transition | 相變 | 序參量或其導數出現非解析行為 / non-analytic behaviour of an order parameter or derivatives |
| order parameter | 序參量 | 區分有序相與無序相嘅量 / quantity distinguishing ordered and disordered phases |
| critical point | 臨界點 | 液氣共存線嘅終點、漲落發散處 / end of liquid–gas coexistence, where fluctuations diverge |
| Fermi–Dirac distribution | 費米–狄拉克分佈 | 費米子嘅平均佔據數 / mean occupation number for fermions |
| Bose–Einstein distribution | 玻色–愛因斯坦分佈 | 玻色子嘅平均佔據數 / mean occupation number for bosons |
| fluctuation | 漲落 | 宏觀量圍繞平均值嘅隨機偏離 / random deviation of a macroscopic quantity from its mean |
| ergodicity | 遍歷性 | 時間平均等於系綜平均嘅假設 / assumption that time averages equal ensemble averages |

## 核心心智模型 Core Mental Models

### 心智模型一：熵係計數，唔係「混亂」嘅比喻

熵最可靠嘅理解唔係「混亂程度」呢個比喻，而係計數：一個宏觀狀態對應幾多個微觀狀態，熵就係呢個數目嘅對數乘玻爾茲曼常數。系統自發演化嘅方向，係由微觀狀態少嘅宏觀狀態走向微觀狀態多嘅宏觀狀態，純粹因為後者佔據壓倒性比例，唔需要任何「自然偏愛混亂」嘅目的論。將熵理解為計數，可以即刻解釋點解熵係廣延量（兩個獨立系統嘅狀態數相乘，對數變相加）、點解混合熵存在、以及點解小系統可以短暫違反熵增（漲落概率唔係零，只係極細）。

The most reliable understanding of entropy is not the metaphor of "disorder" but counting: entropy is the logarithm of how many microstates correspond to a macrostate, multiplied by Boltzmann's constant. A system evolves spontaneously from macrostates with few microstates towards macrostates with many, purely because the latter occupy an overwhelming proportion, with no teleology about nature preferring messiness. Seeing entropy as counting immediately explains why it is extensive (state counts of independent systems multiply, so logarithms add), why entropy of mixing exists, and why small systems can briefly violate entropy increase (the fluctuation probability is not zero, only extremely small).

$$S = k_B \ln \Omega(U,V,N), \qquad \frac{1}{T} = \left(\frac{\partial S}{\partial U}\right)_{V,N}$$

### 心智模型二：熱力學勢係「喺邊啲約束下邊個量最小」

內能、焓、亥姆霍茲自由能、吉布斯自由能唔係四個互不相干嘅公式，而係同一個基本關係經勒讓德變換之後、對應唔同實驗約束嘅四種表達。孤立系統趨向熵最大；定溫定容系統趨向亥姆霍茲自由能最小；定溫定壓系統趨向吉布斯自由能最小。揀啱勢函數，平衡條件就由「邊個量取極值」一句講完；揀錯勢函數，計算就會處處彆扭。專家做題第一步唔係套公式，而係先問：邊界容許交換啲乜，邊啲變量被環境固定。

Internal energy, enthalpy, Helmholtz free energy and Gibbs free energy are not four unrelated formulas. They are four expressions of one fundamental relation, obtained by Legendre transforms, corresponding to different experimental constraints. An isolated system tends to maximum entropy; a system at constant temperature and volume tends to minimum Helmholtz free energy; at constant temperature and pressure, to minimum Gibbs free energy. Choose the right potential and the equilibrium condition is one sentence about which quantity is extremised; choose the wrong one and every step of the calculation fights back. The expert's first step is never substituting into a formula, but asking what the boundary allows to be exchanged and which variables the surroundings hold fixed.

$$dU = T\,dS - P\,dV + \mu\,dN, \qquad F = U-TS, \qquad G = U-TS+PV$$

```mermaid
flowchart TD
    A[基本關係 S of U V N] --> B{邊界容許交換乜?}
    B -->|乜都唔交換| C[孤立: 熵最大]
    B -->|交換熱 定容| D[亥姆霍茲 F 最小]
    B -->|交換熱 定壓| E[吉布斯 G 最小]
    B -->|交換熱同粒子| F[巨勢最小]
    C --> G[平衡條件]
    D --> G
    E --> G
    F --> G
```

### 心智模型三：系綜係「同邊個庫接觸」嘅概率分配

系綜唔係抽象嘅哲學裝置，而係一條操作規則：系統同邊種庫接觸，概率分配就跟邊種。完全孤立就用微正則系綜，每個可達微觀狀態等概率；同熱庫接觸就用正則系綜，概率正比於玻爾茲曼因子；同時同粒子庫接觸就用巨正則系綜，概率再乘化學勢因子。配分函數係呢個分配嘅歸一化總和，而全部熱力學量——平均能量、熱容量、熵、壓力——都係佢嘅對數嘅導數。識得由配分函數出發推導，係統計力學嘅核心手藝。

An ensemble is not an abstract philosophical device but an operational rule: the probability assignment follows whatever reservoir the system touches. Fully isolated means the microcanonical ensemble, with equal probability for every accessible microstate; contact with a heat bath means the canonical ensemble, with probability proportional to the Boltzmann factor; contact with a particle reservoir as well means the grand canonical ensemble, with an extra chemical-potential factor. The partition function is the normalising sum of this assignment, and every thermodynamic quantity — mean energy, heat capacity, entropy, pressure — is a derivative of its logarithm. Deriving results from the partition function is the core craft of statistical mechanics.

$$Z = \sum_i e^{-\beta E_i}, \qquad \beta = \frac{1}{k_B T}, \qquad \langle E \rangle = -\frac{\partial \ln Z}{\partial \beta}, \qquad F = -k_B T \ln Z$$

### 心智模型四：漲落嘅尺度決定宏觀定律嘅「硬度」

宏觀定律之所以近乎絕對，唔係因為微觀層面有禁令，而係因為相對漲落隨粒子數以 $1/\sqrt{N}$ 衰減。當 $N\sim10^{23}$，相對漲落約 $10^{-12}$，熵減少嘅概率細到永遠唔會觀察到；當 $N\sim100$，相對漲落接近一成，熱力學量本身就變成隨機變量，必須用漲落定理同隨機熱力學嚟描述。呢個心智模型劃出咗經典熱力學嘅適用邊界：佢係大數定律嘅物理版本，硬度來自統計，唔係來自邏輯必然。

Macroscopic laws are nearly absolute not because the microscopic level forbids violations, but because relative fluctuations decay as $1/\sqrt{N}$ with particle number. When $N\sim10^{23}$, relative fluctuations are about $10^{-12}$ and entropy decrease is too improbable ever to observe; when $N\sim100$, relative fluctuations approach ten percent, thermodynamic quantities themselves become random variables, and fluctuation theorems and stochastic thermodynamics are needed. This mental model draws the boundary of classical thermodynamics: it is the physical version of the law of large numbers, and its hardness comes from statistics, not logical necessity.

### 心智模型五：對稱破缺同序參量組織相變

相變嘅統一語言係對稱性同序參量：液體同氣體嘅對稱性相同，所以液氣相變線可以有終點；固體破缺平移對稱性，磁體破缺自旋旋轉對稱性，超導體破缺規範對稱性，呢啲相之間嘅邊界就冇咁容易消失。序參量喺無序相為零、喺有序相非零，佢嘅行為——連續定跳躍、臨界指數係幾多——就係相變分類嘅核心。朗道理論用自由能對序參量嘅展開捕捉呢個圖像，重整化群就解釋點解唔同物質喺臨界點附近會有相同嘅普適指數。

The unified language of phase transitions is symmetry and the order parameter. Liquid and gas share the same symmetry, so the liquid–gas coexistence line can end; a solid breaks translational symmetry, a magnet breaks spin-rotation symmetry, and a superconductor breaks gauge symmetry, so boundaries between such phases do not disappear so easily. The order parameter vanishes in the disordered phase and is nonzero in the ordered phase, and its behaviour — continuous or jumping, and with which critical exponents — is the core of transition classification. Landau theory captures this picture by expanding the free energy in the order parameter, and the renormalisation group explains why different materials share universal exponents near critical points.

```mermaid
stateDiagram-v2
    [*] --> 無序相: 高溫
    無序相 --> 有序相: 降溫穿過 Tc 序參量非零
    有序相 --> 無序相: 升溫 序參量歸零
    無序相 --> 共存: 一級相變 潛熱釋放
    共存 --> 有序相: 界面移動完成
    有序相 --> [*]
```

## 根本分歧 Fundamental Disagreements

### 根本分歧一：熵增係客觀定律，定係依賴粗粒化嘅描述？

主張客觀嘅一方最強論證係：熵增嘅預測唔依賴觀察者嘅心理狀態。無論邊個嚟量度，熱永遠由熱處流向冷處，氣體永遠由高壓擴散到低壓，呢啲方向性可以俾出定量、可以證偽嘅預測，例如卡諾效率上限同化學平衡常數。如果熵只係主觀無知嘅度量，點解無知可以推動活塞、驅動引擎？吉布斯同玻爾茲曼嘅統計詮釋最終都要落返去可測量嘅宏觀量，而呢啲量嘅演化方向係實驗事實，唔係詮釋選擇。

The strongest argument for objectivity is that entropy increase makes predictions independent of the observer's mental state. Whoever measures, heat flows from hot to cold and gas diffuses from high to low pressure, and this directionality yields quantitative, falsifiable predictions such as the Carnot efficiency bound and chemical equilibrium constants. If entropy were merely a measure of subjective ignorance, how could ignorance push a piston or drive an engine? The statistical interpretations of Gibbs and Boltzmann must ultimately land on measurable macroscopic quantities, and the direction of their evolution is experimental fact, not interpretive choice.

主張粗粒化嘅一方最強論證係：微觀動力學（無論古典定量子）喺時間反演下係對稱嘅，精細熵（fine-grained entropy）喺劉維爾定理下嚴格守恆。熵之所以增加，係因為我哋將微觀狀態分組成為宏觀狀態，捨棄咗關聯資訊；換一組粗粒化方式，熵嘅數值同增減都可以唔同。麥克斯韋妖同信息熱力學嘅研究顯示，資訊本身有熱力學代價，量度同記憶嘅物理實現會改變熵平衡嘅寫法。呢一派唔否認預測嘅成功，而係指出熵嘅定義必然牽涉描述層次嘅選擇。

The strongest argument for coarse-graining is that microscopic dynamics, classical or quantum, is symmetric under time reversal, and fine-grained entropy is strictly conserved under Liouville's theorem. Entropy increases because we group microstates into macrostates and discard correlation information; choose a different coarse-graining and the value, even the direction of change, of entropy can differ. Maxwell's demon and information thermodynamics show that information itself carries thermodynamic cost, and the physical implementation of measurement and memory changes how the entropy balance is written. This side does not deny the predictive success; it points out that defining entropy inevitably involves a choice of descriptive level.

### 根本分歧二：溫度嘅定義——熱力學導數定係動能平均？

熱力學定義派嘅最強論證係普適性：$1/T=(\partial S/\partial U)_{V,N}$ 適用於任何系統，包括輻射場、自旋系統同黑洞（霍金溫度），唔需要預設粒子、動量或者理想氣體。呢個定義自動俾出負溫度嘅可能性——當熵隨能量增加而減少（有上限能譜嘅自旋系統），溫度為負，而且負溫度比任何正溫度更「熱」，呢個預測已經喺核自旋同冷原子實驗中實現。動能定義喺呢啲系統入面根本無從談起。

The strongest argument for the thermodynamic definition is universality: $1/T=(\partial S/\partial U)_{V,N}$ applies to any system, including radiation fields, spin systems and black holes (Hawking temperature), without presupposing particles, momenta or ideal gases. This definition automatically allows negative temperature: when entropy decreases as energy increases, as in spin systems with a bounded spectrum, temperature is negative, and negative temperatures are hotter than any positive temperature, a prediction realised in nuclear-spin and cold-atom experiments. A kinetic definition cannot even be stated for such systems.

動能直觀派嘅最強論證係操作性同教學清晰度：對絕大多數日常物質，溫度計量度嘅就係分子平均動能嘅單調函數，能均分定理俾出 $\tfrac12 k_BT$ 每個二次自由度，呢個圖像令熱傳導、擴散同黏滯都有微觀機制。佢哋認為熱力學定義雖然形式普適，但要先有熵嘅微觀計數先至計得到，實際操作上仍然依賴統計模型；負溫度之類嘅邊界案例，應該視為形式延伸，唔應該反過來主導溫度概念嘅核心理解。

The strongest argument for the kinetic picture is operational clarity: for almost all everyday matter, a thermometer measures a monotone function of mean molecular kinetic energy, and equipartition gives $\tfrac12 k_BT$ per quadratic degree of freedom, supplying microscopic mechanisms for conduction, diffusion and viscosity. This side notes that the thermodynamic definition, though formally universal, still needs microscopic counting of entropy before it can be computed, so in practice it rests on statistical models; boundary cases such as negative temperature should be treated as formal extensions, not allowed to dominate the core understanding of temperature.

### 根本分歧三：系綜等價定係系綜選擇有物理後果？

等價派嘅最強論證係熱力學極限：當 $N\to\infty$，唔同系綜俾出嘅平均值一致，漲落相對消失，揀邊個系綜只係計算方便問題。微正則、正則、巨正則之間嘅勒讓德變換關係正係呢種等價性嘅數學表達，教科書嘅標準推導全部建基於此。對宏觀系統，堅持系綜差異係學究式嘅吹毛求疵，唔會改變任何可測預測。

The strongest argument for equivalence is the thermodynamic limit: as $N\to\infty$, different ensembles give identical mean values, relative fluctuations vanish, and the choice of ensemble is mere computational convenience. The Legendre-transform relations among microcanonical, canonical and grand canonical descriptions are exactly the mathematical expression of this equivalence, and standard textbook derivations rest on it. For macroscopic systems, insisting on ensemble differences is pedantry that changes no measurable prediction.

非等價派嘅最強論證嚟自有限系統同長程相互作用：奈米系統、原子核、星團同自引力系統入面，系綜唔等價會俾出定性唔同嘅結果，例如微正則下出現嘅負熱容量，喺正則系綜入面被證明不可能。實驗上系統同邊個庫接觸係物理事實，唔係計算選擇；當漲落本身就係研究對象（單分子實驗、隨機熱力學），系綜選擇直接決定預測嘅分佈形狀。呢一派認為等價性係極限下嘅定理，唔係普適真理，誤用會掩蓋真實現象。

The strongest argument for non-equivalence comes from finite systems and long-range interactions. In nanoscale systems, atomic nuclei, star clusters and self-gravitating systems, ensemble inequivalence gives qualitatively different results, such as negative heat capacity in the microcanonical description, which is provably impossible in the canonical ensemble. Experimentally, which reservoir a system touches is a physical fact, not a computational choice; when fluctuations themselves are the object of study, as in single-molecule experiments and stochastic thermodynamics, the ensemble choice directly determines the predicted distribution. Equivalence is a theorem in a limit, not a universal truth, and misusing it hides real phenomena.

```mermaid
graph LR
    A[孤立系統] -->|微正則 U V N| B[熵最大]
    C[熱庫接觸] -->|正則 T V N| D[亥姆霍茲自由能最小]
    E[熱庫加粒子庫] -->|巨正則 T V mu| F[巨勢最小]
    B -.->|熱力學極限等價| D
    D -.->|熱力學極限等價| F
    B -.->|有限系統可不等價| F
```

## 深度問題 Deep Questions

以下十條問題用嚟區分真正理解同死背公式。每條問題都要求講清楚約束條件、推導起點同適用邊界，淨係背出結論係唔夠嘅。

The following ten questions distinguish genuine understanding from memorised formulas. Each demands clarity about constraints, starting points of derivations, and limits of validity; reciting conclusions is not enough.

1. 點解熵嘅定義要用對數？如果改用狀態數本身做「熵」，邊啲熱力學關係會即刻崩壞？
   Why must entropy be defined through a logarithm? If the state count itself were used as "entropy", which thermodynamic relations would immediately break?
2. 一個系統嘅熵減少咗，係咪必然違反第二定律？要補充邊啲關於邊界同環境嘅資訊先可以判斷？
   If a system's entropy decreases, is the second law necessarily violated? What information about boundary and surroundings is needed before judging?
3. 點解定壓熱容量永遠大過定容熱容量？用膨脹功同穩定性條件各俾一個論證。
   Why is heat capacity at constant pressure always greater than at constant volume? Give one argument from expansion work and one from stability conditions.
4. 配分函數點解可以生成全部熱力學量？由 $\ln Z$ 出發，點樣得到平均能量、熵同壓力？
   Why can the partition function generate all thermodynamic quantities? Starting from $\ln Z$, how are mean energy, entropy and pressure obtained?
5. 負溫度系統同正溫度系統接觸，熱會向邊邊流？點解話負溫度比正無窮溫度更熱？
   When a negative-temperature system touches a positive-temperature one, which way does heat flow? Why is negative temperature hotter than positive infinity?
6. 能均分定理喺邊啲情況下失效？量子凍結點樣解釋雙原子氣體熱容量隨溫度嘅階梯式變化？
   When does equipartition fail? How does quantum freeze-out explain the stepwise temperature dependence of diatomic gas heat capacity?
7. 一級相變同連續相變喺自由能導數上點樣區分？臨界點點解係兩者之間嘅橋樑？
   How are first-order and continuous transitions distinguished by derivatives of the free energy? Why is the critical point a bridge between them?
8. 費米子同玻色子嘅佔據數公式只差一個正負號，點解物理後果天差地別——一個形成費米海，一個可以凝聚？
   The fermion and boson occupation formulas differ only by a sign. Why are the physical consequences so different — one forming a Fermi sea, the other able to condense?
9. 麥克斯韋關係有乜實際用途？點樣用量度到嘅膨脹係數推斷量度唔到嘅熵變？
   What are Maxwell relations good for in practice? How can a measurable expansion coefficient be used to infer an unmeasurable entropy change?
10. 微觀定律時間可逆，宏觀熵增有方向，呢個張力嘅標準化解係乜？低熵過去假設喺入面扮演乜角色？
    Microscopic laws are time-reversible yet macroscopic entropy increase has a direction. What is the standard resolution of this tension, and what role does the past hypothesis of low entropy play?

## Deep Dive 1：熱力學定律同熵嘅建立

第零定律講嘅係熱平衡嘅傳遞性：若 A 同 B 熱平衡、B 同 C 熱平衡，則 A 同 C 熱平衡。呢句看似廢話，其實係溫度概念存在嘅前提——佢保證「溫度」係一個可以賦予每個平衡態嘅狀態函數，而唔係一對系統之間嘅關係。冇第零定律，溫度計就冇理論基礎：溫度計量度嘅永遠只係自己嘅狀態，我哋靠傳遞性先可以將讀數歸俾被測系統。

The zeroth law states the transitivity of thermal equilibrium: if A is in equilibrium with B and B with C, then A is in equilibrium with C. This sounds trivial but is the precondition for temperature to exist as a state function assignable to each equilibrium state, rather than a relation between pairs of systems. Without the zeroth law, thermometers have no theoretical basis: a thermometer only ever measures its own state, and transitivity is what lets us attribute its reading to the system measured.

第一定律係能量守恆，$\Delta U = Q - W$（本檔案採用系統對外做功為正嘅約定）。佢嘅深層內容唔係「能量守恆」呢句口號，而係內能作為狀態函數嘅存在性：熱同功各自依賴路徑，但佢哋嘅差只依賴始末狀態。焦耳嘅實驗證明咗唔同方式（機械攪拌、電流加熱）令水升同一溫度所需嘅功係固定嘅，呢個就係內能存在嘅實驗根基。符號約定必須講明，唔同教科書嘅 $W$ 正負相反，係初學者最常見嘅錯誤來源。

The first law is energy conservation, $\Delta U = Q - W$ (this file takes work done by the system as positive). Its deep content is not the slogan but the existence of internal energy as a state function: heat and work each depend on path, yet their difference depends only on endpoints. Joule's experiments showed that the work needed to raise water by a given temperature is fixed regardless of method — mechanical stirring or electric heating — which is the experimental basis for internal energy. Sign conventions must be stated explicitly, since textbooks differ on the sign of $W$, the commonest source of beginner errors.

第二定律有多種等價表述：克勞修斯表述話熱唔會自發由冷處流向熱處；開爾文表述話唔可能由單一熱庫吸熱全部變成功而冇其他變化；熵表述話孤立系統嘅熵永不減少。三種表述嘅等價性本身需要證明，而熵表述最強，因為佢俾出定量嘅方向判據同最大效率。卡諾定理話所有可逆熱機喺相同兩熱庫之間效率相同、不可逆熱機效率更低，呢個結論唔依賴工作物質，係第二定律最驚人嘅普適性示範。

The second law has several equivalent statements: Clausius says heat never flows spontaneously from cold to hot; Kelvin says no process can convert heat from a single reservoir entirely into work with no other change; the entropy statement says the entropy of an isolated system never decreases. Their equivalence itself requires proof, and the entropy statement is strongest because it gives a quantitative direction criterion and maximum efficiency. Carnot's theorem — all reversible engines between the same two reservoirs share one efficiency, and irreversible ones do worse — is independent of the working substance, the most striking demonstration of the second law's universality.

$$\eta_{\text{Carnot}} = 1 - \frac{T_C}{T_H}, \qquad \oint \frac{\delta Q_{\text{rev}}}{T} = 0, \qquad \Delta S \ge \int \frac{\delta Q}{T}$$

第三定律話當溫度趨向絕對零度，完美晶體嘅熵趨向一個常數（可取為零）。佢嘅實際後果係：絕對零度唔可以喺有限步驟內達到，而且低溫下熱容量必須趨向零，否則熵嘅積分會發散。能斯特熱定理同普朗克嘅表述之間嘅細微差別，喺玻璃態等有殘餘熵嘅系統入面變得重要——殘餘熵記錄嘅係系統凍結時未及探索嘅構型數目。

The third law states that as temperature approaches absolute zero, the entropy of a perfect crystal approaches a constant, taken as zero. Its practical consequences are that absolute zero cannot be reached in finitely many steps, and heat capacities must vanish at low temperature, otherwise the entropy integral diverges. The subtle difference between Nernst's heat theorem and Planck's statement matters in systems with residual entropy such as glasses, where the residual entropy records configurations the system froze before exploring.

```mermaid
sequenceDiagram
    participant H as 高溫熱庫 TH
    participant E as 可逆熱機
    participant C as 低溫熱庫 TC
    H->>E: 吸熱 QH 等溫膨脹
    E->>E: 絕熱膨脹 降溫至 TC
    E->>C: 放熱 QC 等溫壓縮
    E->>E: 絕熱壓縮 升溫至 TH
    Note over E: 淨功 W 等於 QH 減 QC 效率只依賴溫度比
```

## Deep Dive 2：熱力學勢、勒讓德變換同麥克斯韋關係

基本關係 $S(U,V,N)$ 包含系統嘅全部熱力學資訊，但實驗上我哋通常控制嘅唔係能量而係溫度，唔係熵而係壓力。勒讓德變換嘅作用係喺唔損失資訊嘅前提下，將自然變量由廣延量換成其共軛嘅強度量：由 $U(S,V,N)$ 換到 $F(T,V,N)$、$H(S,P,N)$、$G(T,P,N)$。關鍵在於變換必須用導數關係 $T=(\partial U/\partial S)_{V,N}$ 嚟定義新變量，咁先至保證新函數仍然包含全部資訊，而唔係簡單代入消元。

The fundamental relation $S(U,V,N)$ contains all thermodynamic information about a system, but experiments usually control temperature rather than energy, and pressure rather than entropy. The Legendre transform exchanges natural variables from extensive quantities to their conjugate intensive ones without losing information: from $U(S,V,N)$ to $F(T,V,N)$, $H(S,P,N)$ and $G(T,P,N)$. The key is that the new variable must be defined through the derivative relation $T=(\partial U/\partial S)_{V,N}$; only then does the new function retain complete information, unlike naive substitution and elimination.

每個勢嘅全微分直接俾出佢嘅自然變量同共軛量：$dF=-S\,dT-P\,dV+\mu\,dN$ 話明 $F$ 嘅自然變量係 $T,V,N$，而熵同壓力係佢對呢啲變量嘅偏導數。混合偏微分相等再俾出麥克斯韋關係，例如 $(\partial S/\partial V)_T=(\partial P/\partial T)_V$：左邊係難以直接量度嘅熵隨體積變化率，右邊係容易量度嘅壓力隨溫度變化率。麥克斯韋關係嘅價值就係將不可測量翻譯成可測量，係熱力學形式主義最實用嘅部分。

The total differential of each potential directly displays its natural variables and conjugates: $dF=-S\,dT-P\,dV+\mu\,dN$ says the natural variables of $F$ are $T,V,N$, and entropy and pressure are its partial derivatives with respect to them. Equality of mixed partials then gives Maxwell relations, for example $(\partial S/\partial V)_T=(\partial P/\partial T)_V$: the left side is the hard-to-measure rate of entropy change with volume, the right side the easy-to-measure rate of pressure change with temperature. The value of Maxwell relations is translating the unmeasurable into the measurable — the most practical part of the thermodynamic formalism.

穩定性條件嚟自熵嘅凹性（或自由能嘅凸性）：熱容量必須為正、等溫壓縮率必須為正，否則均勻相會自發分裂。呢啲不等式唔係額外假設，而係第二定律對漲落嘅要求——如果 $C_V<0$，系統同熱庫接觸時，失去熱反而升溫，溫差擴大，漲落失控放大。負熱容量只可能喺微正則描述嘅有限或長程相互作用系統入面出現，嗰度冇熱庫去放大漲落，呢個正係前面系綜非等價爭議嘅具體例子。

Stability conditions come from concavity of entropy, or convexity of free energy: heat capacity and isothermal compressibility must be positive, otherwise a uniform phase spontaneously splits. These inequalities are not extra assumptions but the second law applied to fluctuations — if $C_V<0$, a system in contact with a bath would warm up by losing heat, the temperature difference would grow, and fluctuations would amplify without bound. Negative heat capacity can occur only in microcanonically described finite or long-range-interacting systems, where no bath amplifies fluctuations; this is exactly a concrete instance of the ensemble inequivalence dispute above.

$$dG = -S\,dT + V\,dP + \mu\,dN, \qquad \left(\frac{\partial S}{\partial P}\right)_T = -\left(\frac{\partial V}{\partial T}\right)_P, \qquad C_P - C_V = -T\,\frac{(\partial P/\partial T)_V^2}{(\partial P/\partial V)_T} \ge 0$$

```mermaid
flowchart LR
    U[U of S V N] -->|勒讓德對 S| F[F of T V N]
    U -->|勒讓德對 V| H[H of S P N]
    F -->|勒讓德對 V| G[G of T P N]
    H -->|勒讓德對 S| G
    F -->|再對 N| GP[巨勢 of T V mu]
    G -->|化學平衡判據| EQ[mu 相等]
```

## Deep Dive 3：系綜理論同配分函數

微正則系綜嘅出發點係等概率假設：孤立系統嘅每個可達微觀狀態概率相等。呢個假設唔可以由力學嚴格證明，佢嘅地位類似幾何學嘅公理，靠預測嘅成功嚟辯護。由多重度 $\Omega(U,V,N)$ 定義熵之後，溫度、壓力、化學勢全部係熵嘅偏導數，兩個系統接觸時總熵最大嘅條件自動俾出溫度相等、壓力相等、化學勢相等——熱力學平衡條件就係咁由計數推導出嚟嘅，唔需要額外假設。

The microcanonical ensemble starts from the equal-probability assumption: every accessible microstate of an isolated system is equally probable. This assumption cannot be proved rigorously from mechanics; its status resembles a geometric axiom, justified by predictive success. Once entropy is defined from the multiplicity $\Omega(U,V,N)$, temperature, pressure and chemical potential are all partial derivatives of entropy, and maximising total entropy for two systems in contact automatically yields equality of temperature, pressure and chemical potential. Thermodynamic equilibrium conditions are thus derived from counting, with no extra postulate needed.

正則系綜嘅玻爾茲曼因子可以由微正則計數推導：細系統同大熱庫接觸，總能量固定，細系統處於能量 $E$ 嘅狀態嘅概率正比於熱庫喺剩餘能量下嘅多重度；將熱庫熵對能量展開到一階，就得到 $e^{-E/k_BT}$。呢個推導講明玻爾茲曼因子唔係新假設，而係「熱庫夠大、溫度近乎不變」呢個條件嘅後果；展開嘅二階項就係有限熱庫修正，亦係漲落嘅來源。配分函數 $Z$ 歸一化呢個分佈，而 $F=-k_BT\ln Z$ 將統計計數同熱力學勢接通。

The Boltzmann factor of the canonical ensemble can be derived from microcanonical counting: for a small system in contact with a large bath at fixed total energy, the probability of the system having energy $E$ is proportional to the bath's multiplicity at the remaining energy; expanding the bath entropy to first order gives $e^{-E/k_BT}$. This derivation shows the Boltzmann factor is not a new assumption but a consequence of the bath being large enough that its temperature barely changes; the second-order term of the expansion is the finite-bath correction and the source of fluctuations. The partition function $Z$ normalises this distribution, and $F=-k_BT\ln Z$ connects statistical counting to thermodynamic potentials.

巨正則系綜再容許粒子交換，概率正比於 $e^{-(E-\mu N)/k_BT}$。佢嘅威力喺於量子氣體：每個單粒子能級可以獨立處理，費米子同玻色子嘅平均佔據數公式就係巨配分函數對單個能級求和嘅直接結果。化學勢喺呢度扮演「粒子庫嘅價格」角色：$\mu$ 越高，系統越傾向吸納粒子。化學反應平衡、吸附、半導體摻雜同玻色–愛因斯坦凝聚，全部可以用呢套語言統一處理。

The grand canonical ensemble further allows particle exchange, with probability proportional to $e^{-(E-\mu N)/k_BT}$. Its power shows in quantum gases: each single-particle level can be treated independently, and the mean occupation formulas for fermions and bosons are the direct result of summing the grand partition function for one level. Chemical potential plays the role of the particle reservoir's price: the higher $\mu$, the more the system tends to absorb particles. Chemical reaction equilibrium, adsorption, semiconductor doping and Bose–Einstein condensation can all be treated in this unified language.

$$\langle n \rangle_{\text{FD}} = \frac{1}{e^{(E-\mu)/k_BT}+1}, \qquad \langle n \rangle_{\text{BE}} = \frac{1}{e^{(E-\mu)/k_BT}-1}, \qquad \langle n \rangle_{\text{MB}} \approx e^{-(E-\mu)/k_BT}$$

```mermaid
flowchart TD
    A[微觀狀態計數 Omega] --> B[熵 S 等於 kB ln Omega]
    B --> C[溫度壓力化學勢係熵嘅導數]
    A --> D[同熱庫接觸 展開熱庫熵]
    D --> E[玻爾茲曼因子同配分函數 Z]
    E --> F[F 等於負 kBT ln Z]
    E --> G[平均能量同熱容量係 ln Z 導數]
    F --> H[全部熱力學量]
    G --> H
```

## Deep Dive 4：理想氣體、量子氣體同輻射

理想氣體係統計力學嘅試金石：單原子理想氣體嘅配分函數可以解析計算，俾出狀態方程 $PV=Nk_BT$、內能 $U=\tfrac32 Nk_BT$ 同沙克爾–特特羅德熵公式。沙克爾–特特羅德公式嘅歷史重要性在於佢包含 $N!$ 修正——吉布斯佯謬指出，如果唔除以粒子置換嘅重複計數，混合兩份相同氣體都會預測熵增加，違反廣延性。量子力學入面全同粒子不可分辨，$N!$ 唔係修補，而係正確計數嘅必然結果。

The ideal gas is the testing ground of statistical mechanics: the partition function of a monatomic ideal gas is computable analytically, giving the equation of state $PV=Nk_BT$, internal energy $U=\tfrac32 Nk_BT$, and the Sackur–Tetrode entropy formula. The historical importance of Sackur–Tetrode lies in its $N!$ correction: the Gibbs paradox shows that without dividing out permutations of identical particles, mixing two samples of the same gas would predict an entropy increase, violating extensivity. In quantum mechanics identical particles are indistinguishable, so $N!$ is not a patch but the necessary result of correct counting.

$$S = Nk_B\left[\ln\left(\frac{V}{N}\left(\frac{4\pi m U}{3Nh^2}\right)^{3/2}\right) + \frac{5}{2}\right]$$

量子氣體喺低溫或高密度時偏離經典行為。費米氣體即使喺絕對零度都有巨大壓力，因為泡利不相容原理迫使電子填滿到費米能量，呢個簡併壓力支撐住白矮星同金屬嘅不可壓縮性。玻色氣體則相反，粒子傾向擠入同一狀態，低溫下發生玻色–愛因斯坦凝聚，宏觀比例嘅粒子佔據基態。兩種行為嘅根源都係佔據數公式入面嗰個正負號，係量子統計最深刻嘅後果之一。

Quantum gases depart from classical behaviour at low temperature or high density. A Fermi gas exerts large pressure even at absolute zero, because the Pauli exclusion principle forces electrons to fill states up to the Fermi energy; this degeneracy pressure supports white dwarfs and the incompressibility of metals. A Bose gas does the opposite: particles crowd into the same state, and at low temperature Bose–Einstein condensation puts a macroscopic fraction into the ground state. Both behaviours trace back to the sign in the occupation formula, among the most profound consequences of quantum statistics.

黑體輻射係光子氣體嘅熱力學：光子數唔守恆，所以化學勢為零，配分函數俾出普朗克分佈、斯特藩–玻爾茲曼定律同輻射壓 $P=u/3$。普朗克喺1900年為咗擬合黑體譜而引入能量量子化，係量子力學嘅誕生點；由統計力學角度睇，紫外災難嘅解決在於高頻模式嘅平均能量唔再係 $k_BT$，而係被玻爾茲曼因子壓抑。聲子氣體（固體晶格振動）用同一套數學，俾出德拜 $T^3$ 熱容量定律，解釋低溫下固體熱容量點解趨向零。

Blackbody radiation is the thermodynamics of a photon gas: photon number is not conserved, so the chemical potential vanishes, and the partition function yields the Planck distribution, the Stefan–Boltzmann law and radiation pressure $P=u/3$. Planck introduced energy quantisation in 1900 to fit the blackbody spectrum, the birth point of quantum mechanics; statistically, the ultraviolet catastrophe is resolved because high-frequency modes no longer carry mean energy $k_BT$ but are suppressed by the Boltzmann factor. The phonon gas of lattice vibrations uses the same mathematics, giving the Debye $T^3$ heat-capacity law and explaining why solid heat capacities vanish at low temperature.

$$u(T) = aT^4, \qquad P = \frac{u}{3}, \qquad s = \frac{4}{3}aT^3, \qquad C_V^{\text{Debye}} \propto T^3 \quad (T \ll \Theta_D)$$

## Deep Dive 5：相變、臨界現象同重整化群

一級相變有潛熱同體積跳躍，兩相喺共存線上吉布斯自由能相等，克拉珀龍方程 $dP/dT=L/(T\Delta V)$ 描述共存線斜率。連續相變冇潛熱，但熱容量、磁化率等響應函數發散，關聯長度趨向無窮，系統喺所有尺度上都有漲落——臨界乳光就係密度漲落大到可以散射可見光嘅現象。埃倫費斯特分類用自由能導數嘅不連續階數區分相變，現代分類則用序參量行為同臨界指數。

First-order transitions have latent heat and volume jumps; the two phases have equal Gibbs free energy along the coexistence line, whose slope is given by the Clapeyron equation $dP/dT=L/(T\Delta V)$. Continuous transitions have no latent heat, but response functions such as heat capacity and susceptibility diverge, the correlation length grows without bound, and fluctuations exist at all scales — critical opalescence is density fluctuations grown large enough to scatter visible light. Ehrenfest's classification used the order of the discontinuous free-energy derivative; the modern classification uses order-parameter behaviour and critical exponents.

伊辛模型係理解相變嘅最簡模型：格點自旋只有上下兩態，相鄰自旋傾向同向。昂薩格喺1944年精確解出二維伊辛模型，證明短程相互作用足以產生相變，推翻咗「相變需要長程力」嘅舊觀念。平均場理論俾出定性正確但定量錯誤嘅臨界指數，因為佢忽略漲落；臨界點附近漲落恰恰係主角，呢個就係平均場失效嘅原因，亦係重整化群要解決嘅問題。

The Ising model is the simplest model for understanding transitions: lattice spins have only up and down states, and neighbours prefer to align. Onsager solved the two-dimensional Ising model exactly in 1944, proving short-range interactions suffice to produce a phase transition and overturning the old belief that transitions need long-range forces. Mean-field theory gives qualitatively correct but quantitatively wrong critical exponents because it neglects fluctuations; near the critical point fluctuations are precisely the main actor, which is why mean-field fails and what the renormalisation group was built to fix.

重整化群嘅核心思想係尺度變換：將短距離自由度逐步積分走，觀察有效耦合常數點樣隨尺度流動。臨界點對應不動點，普適類由空間維度、序參量對稱性同相互作用程決定，唔依賴物質細節——呢個就係點解液氣臨界點同伊辛磁體有相同指數。威爾遜喺1971年嘅工作將呢個思想變成可計算嘅理論，係二十世紀理論物理最重要嘅成就之一，亦深刻影響咗粒子物理同凝聚態嘅方法論。

The core idea of the renormalisation group is scale transformation: integrate out short-distance degrees of freedom step by step and watch how effective couplings flow with scale. Critical points correspond to fixed points, and universality classes are determined by spatial dimension, order-parameter symmetry and interaction range, not material details — which is why the liquid–gas critical point and the Ising magnet share exponents. Wilson's work in 1971 turned this idea into a computable theory, one of the most important achievements of twentieth-century theoretical physics, deeply influencing methodology in both particle and condensed-matter physics.

```mermaid
graph TD
    A[微觀哈密頓量] --> B[粗粒化 積分短程自由度]
    B --> C[重標度 恢復原尺度]
    C --> D{耦合常數流向邊?}
    D -->|流向高溫不動點| E[無序相]
    D -->|流向低溫不動點| F[有序相]
    D -->|停喺臨界不動點| G[普適臨界指數]
    C --> B
```

範德華方程係平均場思想喺氣體嘅體現：吸引力修正壓力、粒子體積修正可用體積，俾出液氣共存同臨界點嘅定性圖像，麥克斯韋等面積法則再修正出正確嘅共存壓力。佢嘅臨界指數係平均場值，定量上唔啱，但佢示範咗點樣由微觀修正出發、用熱力學穩定性篩選物理解。呢種「模型加穩定性判據」嘅工作方式，係成個領域嘅典型方法。

The van der Waals equation embodies mean-field thinking for gases: attraction corrects the pressure, particle volume corrects the available volume, yielding a qualitative picture of liquid–gas coexistence and the critical point, with Maxwell's equal-area construction fixing the correct coexistence pressure. Its critical exponents take mean-field values and are quantitatively wrong, but it demonstrates how to start from microscopic corrections and use thermodynamic stability to select the physical solution. This workflow of model plus stability criterion is typical of the whole field.

## 詳解 Solutions with Worked Calculations

### 詳解 1：卡諾熱機效率同熱量分配

一部可逆熱機喺高溫熱庫 $T_H=600\,\text{K}$ 同低溫熱庫 $T_C=300\,\text{K}$ 之間運作，每循環由高溫庫吸熱 $Q_H=1000\,\text{J}$。卡諾效率 $\eta=1-T_C/T_H=1-300/600=0.50$，即係五成。淨功 $W=\eta Q_H=500\,\text{J}$，放俾低溫庫嘅熱 $Q_C=Q_H-W=500\,\text{J}$。檢查熵平衡：高溫庫熵變 $-1000/600=-1.67\,\text{J/K}$，低溫庫熵變 $+500/300=+1.67\,\text{J/K}$，總和為零，符合可逆循環嘅要求；如果有人聲稱同一條件下效率有六成，總熵就會減少，違反第二定律。

A reversible engine operates between a hot reservoir at $T_H=600\,\text{K}$ and a cold reservoir at $T_C=300\,\text{K}$, absorbing $Q_H=1000\,\text{J}$ per cycle from the hot reservoir. The Carnot efficiency is $\eta=1-T_C/T_H=1-300/600=0.50$, fifty percent. Net work is $W=\eta Q_H=500\,\text{J}$, and heat rejected to the cold reservoir is $Q_C=Q_H-W=500\,\text{J}$. Checking entropy balance: the hot reservoir changes by $-1000/600=-1.67\,\text{J/K}$, the cold by $+500/300=+1.67\,\text{J/K}$, totalling zero as a reversible cycle requires; a claimed sixty percent efficiency under the same conditions would decrease total entropy and violate the second law.

### 詳解 2：等溫膨脹嘅功同熵變

一摩爾理想氣體喺 $T=300\,\text{K}$ 等溫可逆膨脹，體積變成兩倍。理想氣體內能只依賴溫度，所以 $\Delta U=0$，吸熱等於對外做功：$W=\int P\,dV=NRT\ln(V_2/V_1)=1\times8.314\times300\times\ln2\approx1729\,\text{J}$。熵變 $\Delta S=Q_{\text{rev}}/T=1729/300\approx5.76\,\text{J/K}$，亦等於 $R\ln2$。如果膨脹係自由膨脹（真空膨脹、唔做功、唔吸熱），始末狀態相同，熵變仍然係 $5.76\,\text{J/K}$，但環境熵變為零，總熵增加，顯示過程不可逆——熵係狀態函數，熱同功唔係。

One mole of ideal gas expands isothermally and reversibly at $T=300\,\text{K}$ to twice its volume. Ideal-gas internal energy depends only on temperature, so $\Delta U=0$ and heat absorbed equals work done: $W=\int P\,dV=NRT\ln(V_2/V_1)=1\times8.314\times300\times\ln2\approx1729\,\text{J}$. The entropy change is $\Delta S=Q_{\text{rev}}/T=1729/300\approx5.76\,\text{J/K}$, equal to $R\ln2$. If instead the expansion is free expansion into vacuum, doing no work and absorbing no heat, the endpoints are the same so the entropy change is still $5.76\,\text{J/K}$, but the surroundings' entropy is unchanged and total entropy rises, showing irreversibility: entropy is a state function, heat and work are not.

### 詳解 3：絕熱膨脹嘅溫度變化

呢度用雙原子氣體 $\gamma=1.4$ 做例子：由 $T_1=300\,\text{K}$ 絕熱可逆膨脹到兩倍體積。絕熱條件 $TV^{\gamma-1}=\text{常數}$ 俾出 $T_2=T_1(V_1/V_2)^{\gamma-1}=300\times(1/2)^{0.4}\approx300\times0.758\approx227\,\text{K}$，降溫約 $73\,\text{K}$。物理圖像係氣體用內能做功、冇熱補充，所以分子平均動能下降。呢個效應係柴油引擎壓縮點火（逆過程）同大氣絕熱直減率嘅基礎；乾空氣上升每公里約降溫 $9.8\,\text{K}$，正係絕熱膨脹嘅結果。

Take a diatomic gas with $\gamma=1.4$ expanding adiabatically and reversibly from $T_1=300\,\text{K}$ to twice its volume. The adiabatic condition $TV^{\gamma-1}=\text{constant}$ gives $T_2=T_1(V_1/V_2)^{\gamma-1}=300\times(1/2)^{0.4}\approx300\times0.758\approx227\,\text{K}$, a drop of about $73\,\text{K}$. Physically the gas does work from its internal energy with no heat replenishment, so mean molecular kinetic energy falls. This effect underlies compression ignition in diesel engines (the reverse process) and the atmospheric adiabatic lapse rate; dry air rising cools by about $9.8\,\text{K}$ per kilometre, exactly adiabatic expansion at work.

### 詳解 4：兩能級自旋系統嘅磁化

$N$ 個互不作用嘅磁矩 $\mu$ 喺磁場 $B$ 中，每個自旋能量係 $\mp\mu B$。單自旋配分函數 $Z_1=e^{\beta\mu B}+e^{-\beta\mu B}=2\cosh(\beta\mu B)$，平均磁矩 $\langle m\rangle=\mu\tanh(\beta\mu B)$，總磁化 $M=N\mu\tanh(\mu B/k_BT)$。當 $\mu B/k_BT=0.5$，$\tanh(0.5)\approx0.462$，即磁化達到飽和值嘅 $46\%$；高溫極限 $\tanh x\approx x$ 俾出居里定律 $M\approx N\mu^2B/k_BT$，磁化率反比於溫度。呢個最簡模型示範咗配分函數點樣由微觀能級生成宏觀響應。

For $N$ non-interacting magnetic moments $\mu$ in a field $B$, each spin has energy $\mp\mu B$. The single-spin partition function is $Z_1=e^{\beta\mu B}+e^{-\beta\mu B}=2\cosh(\beta\mu B)$, the mean moment is $\langle m\rangle=\mu\tanh(\beta\mu B)$, and total magnetisation is $M=N\mu\tanh(\mu B/k_BT)$. When $\mu B/k_BT=0.5$, $\tanh(0.5)\approx0.462$, so magnetisation reaches $46\%$ of saturation; the high-temperature limit $\tanh x\approx x$ gives Curie's law $M\approx N\mu^2B/k_BT$, susceptibility inversely proportional to temperature. This simplest model shows how the partition function generates macroscopic response from microscopic levels.

$$\langle E \rangle = -N\mu B \tanh(\beta\mu B), \qquad C = Nk_B(\beta\mu B)^2\,\text{sech}^2(\beta\mu B)$$

### 詳解 5：混合熵同吉布斯自由能

一摩爾氦氣同一摩爾氖氣，各自喺相同溫度壓力下佔據體積 $V$，抽走隔板後每種氣體膨脹到 $2V$。每種氣體熵變 $R\ln2$，總混合熵 $\Delta S=2R\ln2\approx11.5\,\text{J/K}$。喺 $T=300\,\text{K}$ 定溫定壓下，吉布斯自由能變化 $\Delta G=-T\Delta S\approx-300\times11.5\approx-3458\,\text{J}$，負值表示混合自發，理論上可以提取最多 $3.46\,\text{kJ}$ 嘅有用功（例如用半透膜活塞）。如果兩邊係同一種氣體，正確計數下混合熵為零，呢個就係吉布斯佯謬嘅解。

One mole of helium and one mole of neon each occupy volume $V$ at the same temperature and pressure; removing the partition lets each expand to $2V$. Each gas gains entropy $R\ln2$, so total mixing entropy is $\Delta S=2R\ln2\approx11.5\,\text{J/K}$. At $T=300\,\text{K}$ and constant pressure, the Gibbs free energy change is $\Delta G=-T\Delta S\approx-300\times11.5\approx-3458\,\text{J}$; the negative sign means mixing is spontaneous and up to $3.46\,\text{kJ}$ of useful work could in principle be extracted, for example with semipermeable-membrane pistons. If both sides held the same gas, correct counting gives zero mixing entropy — the resolution of the Gibbs paradox.

```mermaid
xychart-beta
    title "等溫膨脹功隨體積比 W in J"
    x-axis "V2 over V1" [1.5, 2, 3, 4]
    y-axis "W (J)" 0 --> 3500
    line [1011, 1729, 2740, 3458]
```

### 詳解 6：分子速率均方根估算

氮氣分子摩爾質量 $M=0.028\,\text{kg/mol}$，喺 $T=300\,\text{K}$ 嘅均方根速率 $v_{\text{rms}}=\sqrt{3RT/M}=\sqrt{3\times8.314\times300/0.028}\approx\sqrt{267200}\approx517\,\text{m/s}$，比音速快大約一半。呢個估算嚟自能均分：每個平動方向 $\tfrac12 k_BT$，三個方向合共 $\tfrac32 k_BT=\tfrac12 m\langle v^2\rangle$。麥克斯韋速率分佈嘅最概然速率同平均速率都係同一數量級，分別乘上 $\sqrt{2/3}$ 同 $\sqrt{8/(3\pi)}$ 嘅因子；逃逸速度比較就解釋咗點解地球留得住氮氣但留唔住氫氣。

Nitrogen molecules have molar mass $M=0.028\,\text{kg/mol}$, so at $T=300\,\text{K}$ the root-mean-square speed is $v_{\text{rms}}=\sqrt{3RT/M}=\sqrt{3\times8.314\times300/0.028}\approx\sqrt{267200}\approx517\,\text{m/s}$, about half again the speed of sound. The estimate comes from equipartition: $\tfrac12 k_BT$ per translational direction, three directions giving $\tfrac32 k_BT=\tfrac12 m\langle v^2\rangle$. The most probable and mean speeds of the Maxwell distribution are the same order, scaled by $\sqrt{2/3}$ and $\sqrt{8/(3\pi)}$ respectively; comparison with escape velocity explains why Earth retains nitrogen but not hydrogen.

### 詳解 7：克拉珀龍方程估算水嘅沸點壓力敏感度

水喺 $100^\circ\text{C}$ 嘅汽化潛熱約 $L=40.7\,\text{kJ/mol}$，蒸汽近似理想氣體，摩爾體積 $\Delta V\approx RT/P=8.314\times373/101325\approx0.0306\,\text{m}^3/\text{mol}$（液體體積可忽略）。克拉珀龍方程俾出 $dP/dT=L/(T\Delta V)=40700/(373\times0.0306)\approx3565\,\text{Pa/K}$，即壓力每升高約 $3.6\,\text{kPa}$，沸點升高 $1\,\text{K}$。反過嚟，高山上壓力低約 $30\,\text{kPa}$，沸點下降約 $8\,\text{K}$，同實際觀察吻合；壓力煲就係利用呢個關係升高沸點嚟加速烹調。

Water's latent heat of vaporisation at $100^\circ\text{C}$ is about $L=40.7\,\text{kJ/mol}$, and treating steam as ideal gas its molar volume is $\Delta V\approx RT/P=8.314\times373/101325\approx0.0306\,\text{m}^3/\text{mol}$, neglecting liquid volume. The Clapeyron equation gives $dP/dT=L/(T\Delta V)=40700/(373\times0.0306)\approx3565\,\text{Pa/K}$: each $3.6\,\text{kPa}$ pressure rise raises the boiling point by $1\,\text{K}$. Conversely, mountain pressure lower by about $30\,\text{kPa}$ lowers boiling by roughly $8\,\text{K}$, matching observation; pressure cookers exploit exactly this relation to raise the boiling point and speed cooking.

### 詳解 8：範德華臨界溫度計算

二氧化碳嘅範德華常數約 $a=0.364\,\text{Pa·m}^6/\text{mol}^2$、$b=4.27\times10^{-5}\,\text{m}^3/\text{mol}$。臨界點條件 $(\partial P/\partial V)_T=0$ 同 $(\partial^2P/\partial V^2)_T=0$ 俾出 $T_c=8a/(27Rb)$。代入：$T_c=8\times0.364/(27\times8.314\times4.27\times10^{-5})=2.912/0.00958\approx304\,\text{K}$，同實驗值 $304.1\,\text{K}$ 非常接近。呢個吻合部分係因為 $a$、$b$ 本身由臨界數據擬合；範德華方程真正嘅預測係對應狀態定律——用約化變量 $T/T_c$、$P/P_c$、$V/V_c$ 表示時，所有氣體服從同一方程。

Carbon dioxide has van der Waals constants about $a=0.364\,\text{Pa·m}^6/\text{mol}^2$ and $b=4.27\times10^{-5}\,\text{m}^3/\text{mol}$. The critical-point conditions $(\partial P/\partial V)_T=0$ and $(\partial^2P/\partial V^2)_T=0$ give $T_c=8a/(27Rb)$. Substituting: $T_c=8\times0.364/(27\times8.314\times4.27\times10^{-5})=2.912/0.00958\approx304\,\text{K}$, very close to the experimental $304.1\,\text{K}$. The agreement is partly because $a$ and $b$ were themselves fitted to critical data; the genuine prediction of the van der Waals equation is the law of corresponding states — in reduced variables $T/T_c$, $P/P_c$, $V/V_c$, all gases obey one equation.

### 詳解 9：能量漲落嘅相對大小

正則系綜入面能量方差 $\langle(\Delta E)^2\rangle=k_BT^2C_V$。單原子理想氣體 $C_V=\tfrac32 Nk_B$、$U=\tfrac32 Nk_BT$，相對漲落 $\sqrt{\langle(\Delta E)^2\rangle}/U=\sqrt{2/(3N)}$。當 $N=10^{23}$，呢個值約 $2.6\times10^{-12}$，完全不可測，熱力學量表現為確定值；當 $N=100$（奈米粒子量級），相對漲落約 $0.082$，即百分之八，能量本身必須用分佈描述。呢個計算量化咗心智模型四嘅主張：宏觀定律嘅硬度來自大數，細系統需要隨機熱力學。

In the canonical ensemble the energy variance is $\langle(\Delta E)^2\rangle=k_BT^2C_V$. For a monatomic ideal gas $C_V=\tfrac32 Nk_B$ and $U=\tfrac32 Nk_BT$, so the relative fluctuation is $\sqrt{\langle(\Delta E)^2\rangle}/U=\sqrt{2/(3N)}$. When $N=10^{23}$ this is about $2.6\times10^{-12}$, utterly unmeasurable, and thermodynamic quantities behave as definite values; when $N=100$, nanoparticle scale, the relative fluctuation is about $0.082$, eight percent, and energy itself must be described by a distribution. This calculation quantifies the fourth mental model: macroscopic laws owe their hardness to large numbers, and small systems need stochastic thermodynamics.

### 詳解 10：光子氣體同費米佔據數

太陽表面溫度約 $5800\,\text{K}$，輻射能量密度 $u=aT^4$，其中 $a=7.566\times10^{-16}\,\text{J·m}^{-3}\text{K}^{-4}$，所以 $u=7.566\times10^{-16}\times5800^4\approx0.86\,\text{J/m}^3$，輻射壓 $P=u/3\approx0.29\,\text{Pa}$。同一溫度下，費米能級以上 $k_BT$ 處嘅能級佔據數 $f=1/(e^{1}+1)\approx0.269$，費米能級以下 $k_BT$ 處 $f=1/(e^{-1}+1)\approx0.731$，兩者之和為一，反映費米面附近約 $k_BT$ 寬嘅熱展寬。金屬入面只有費米面附近嘅電子參與熱激發，呢個就係電子熱容量比經典預測細兩個數量級嘅原因。

The Sun's surface temperature is about $5800\,\text{K}$, so radiation energy density $u=aT^4$ with $a=7.566\times10^{-16}\,\text{J·m}^{-3}\text{K}^{-4}$ gives $u=7.566\times10^{-16}\times5800^4\approx0.86\,\text{J/m}^3$ and radiation pressure $P=u/3\approx0.29\,\text{Pa}$. At any temperature, a level $k_BT$ above the Fermi level has occupation $f=1/(e^{1}+1)\approx0.269$, while a level $k_BT$ below has $f=1/(e^{-1}+1)\approx0.731$; the two sum to one, reflecting thermal broadening of width about $k_BT$ around the Fermi surface. Only electrons near the Fermi surface in a metal join thermal excitation, which is why electronic heat capacity is two orders of magnitude below the classical prediction.

## 總結與自學路線 Summary and Study Route

呢一科嘅主線可以濃縮成一句：由微觀計數出發，經系綜同配分函數，得到熱力學勢，再由勢嘅極值同導數讀出平衡條件、響應函數同相變行為。考試同研究入面嘅大部分問題，都係呢條主線嘅變奏：先確定約束同系綜，再寫配分函數或者勢函數，最後檢查極限行為（高溫、低溫、大 $N$、臨界點附近）係咪合理。養成檢查極限嘅習慣，比多背十條公式更有價值，因為極限檢查可以即場捉到符號錯誤同約束搞錯。

The main thread of this subject compresses into one sentence: start from microscopic counting, pass through ensembles and the partition function to thermodynamic potentials, then read off equilibrium conditions, response functions and phase behaviour from extrema and derivatives of the potentials. Most examination and research problems are variations on this thread: first fix constraints and ensemble, then write the partition function or potential, finally check limiting behaviour — high temperature, low temperature, large $N$, near critical points — for sanity. The habit of checking limits is worth more than memorising ten extra formulas, because limit checks catch sign errors and constraint mix-ups on the spot.

建議嘅自學次序係：先用施羅德嘅教材建立直觀同計數手感，再用卡倫嘅形式主義整理勢函數同穩定性，最後用帕特里亞或黃克孫嘅統計力學處理量子氣體同相變。每章至少親手推導一次配分函數到熱力學量嘅全過程，並用數值估算驗證數量級；可以配合 Python 做伊辛模型蒙特卡洛模擬，親眼睇住磁化曲線喺臨界溫度附近點樣變陡，將抽象嘅臨界指數變成可視經驗。

A recommended self-study order is: build intuition and counting fluency with Schroeder's text first, organise potentials and stability with Callen's formalism next, then treat quantum gases and phase transitions with Pathria or Huang. For each chapter, derive the full path from partition function to thermodynamic quantities by hand at least once and verify orders of magnitude numerically; pair this with a Python Monte Carlo simulation of the Ising model, watching the magnetisation curve steepen near the critical temperature, turning abstract critical exponents into visual experience.

```mermaid
journey
    title 自學路線 Study Route
    section 直觀建立
      計數同熵: 5: 學習者
      理想氣體推導: 4: 學習者
    section 形式主義
      熱力學勢同麥克斯韋關係: 3: 學習者
      系綜理論: 4: 學習者
    section 進階主題
      量子氣體: 3: 學習者
      相變同重整化群: 2: 學習者
```

## 常見誤解 Common Misconceptions

誤解一係將熱同內能混為一談：熱係過程量，描述能量點樣傳遞；內能係狀態函數，描述系統現時有幾多能量。話「物體含有幾多熱」喺熱力學上係冇意義嘅，正如話銀行戶口「含有幾多存款動作」一樣。分清狀態量同過程量，係成科嘅第一道門檻，好多符號錯誤都源於呢度。

The first misconception confuses heat with internal energy: heat is a process quantity describing how energy is transferred, while internal energy is a state function describing how much energy the system currently has. Saying an object "contains" a certain amount of heat is thermodynamically meaningless, like saying a bank account contains a certain amount of depositing. Distinguishing state quantities from process quantities is the first threshold of the subject, and many sign errors originate here.

誤解二係以為熵增表示「一切變得混亂、冇結構」。實際上熵增同局部有序結構嘅形成完全相容：晶體生長、生命代謝、恆星形成都係局部熵減少、靠向環境輸出更多熵嚟維持嘅過程。判斷第二定律有冇被違反，永遠要計系統加環境嘅總熵，淨睇系統本身係唔夠嘅。

The second misconception is that entropy increase means everything becomes disordered and structureless. In fact entropy increase is fully compatible with local ordered structure: crystal growth, biological metabolism and star formation are all processes of local entropy decrease sustained by exporting more entropy to the surroundings. Judging whether the second law is violated always requires the total entropy of system plus surroundings; the system alone is never enough.

誤解三係以為溫度量度嘅係「總熱能」。溫度係強度量，唔隨系統大小改變；一杯熱水同一桶熱水溫度可以相同，但內能相差好遠。溫度決定熱流方向同平衡條件，能量決定可以做幾多功，兩者角色唔同。負溫度同絕對零度嘅討論進一步顯示，溫度嘅本質係熵對能量嘅導數，唔係能量本身嘅多少。

The third misconception is that temperature measures total thermal energy. Temperature is intensive and does not scale with system size; a cup and a bucket of hot water can share a temperature while differing greatly in internal energy. Temperature decides heat-flow direction and equilibrium conditions, while energy decides how much work can be done — different roles. Discussion of negative temperature and absolute zero further shows that temperature is essentially the derivative of entropy with respect to energy, not the amount of energy itself.

誤解四係以為統計力學嘅概率意味住「唔精確」或者「只係估計」。實際上大數定律令宏觀預測精確到遠超任何實驗精度，概率喺呢度唔係知識不足嘅遮羞布，而係大量自由度系統嘅正確描述語言。漲落嘅大小本身都係可以精確預測同量度嘅，例如布朗運動同電路嘅約翰遜噪聲，都係漲落定量理論嘅成功例子。

The fourth misconception is that probability in statistical mechanics means imprecision or mere estimation. In fact the law of large numbers makes macroscopic predictions precise far beyond experimental accuracy; probability here is not a cover for ignorance but the correct descriptive language for systems with many degrees of freedom. Even fluctuation sizes are precisely predictable and measurable — Brownian motion and Johnson noise in circuits are successful quantitative examples of fluctuation theory.

誤解五係將相變理解為物質「突然改變性質」嘅神秘事件。統計力學嘅圖像係：微觀相互作用一直冇變，變嘅係自由能景觀入面邊個極小值佔主導；溫度改變令熵項同能量項嘅權衡翻轉，序參量於是跳躍或者連續咁改變。理解呢個權衡，就可以預測壓力、磁場或者摻雜點樣移動相界，而唔需要逐個物質死記相圖。

The fifth misconception treats phase transitions as mysterious events where matter suddenly changes nature. The statistical picture is that microscopic interactions never change; what changes is which minimum of the free-energy landscape dominates. Temperature shifts the balance between entropy and energy terms, so the order parameter jumps or changes continuously. Understanding this balance lets one predict how pressure, magnetic field or doping moves phase boundaries, instead of memorising phase diagrams substance by substance.


## References 參考文獻

- Carnot (1824), Sadi Carnot. *Réflexions sur la puissance motrice du feu*. Paris: Bachelier. 熱機效率上限嘅原始文獻。
- Clausius (1865), Rudolf Clausius. Über verschiedene für die Anwendung bequeme Formen der Hauptgleichungen der mechanischen Wärmetheorie. *Annalen der Physik*, 201(7), 353–400. 熵概念嘅引入。
- Boltzmann (1877), Ludwig Boltzmann. Über die Beziehung zwischen dem zweiten Hauptsatze der mechanischen Wärmetheorie und der Wahrscheinlichkeitsrechnung. *Wiener Berichte*, 76, 373–435. 熵與概率嘅關係。
- Gibbs (1902), Josiah Willard Gibbs. *Elementary Principles in Statistical Mechanics*. New York: Scribner's. 系綜理論嘅奠基著作。
- Onsager (1944), Lars Onsager. Crystal statistics. I. A two-dimensional model with an order-disorder transition. *Physical Review*, 65(3–4), 117–149. 二維伊辛模型精確解。
- Kadanoff (1966), Leo P. Kadanoff. Scaling laws for Ising models near $T_c$. *Physics*, 2(6), 263–272. 標度律與粗粒化思想。
- Wilson (1971), Kenneth G. Wilson. Renormalization group and critical phenomena. I. Renormalization group and the Kadanoff scaling picture. *Physical Review B*, 4(9), 3174–3183. 重整化群理論。
- Callen (1985), Herbert B. Callen. *Thermodynamics and an Introduction to Thermostatistics* (2nd ed.). New York: Wiley. 熱力學勢形式主義嘅經典教材。
- Huang (1987), Kerson Huang. *Statistical Mechanics* (2nd ed.). New York: Wiley. 統計力學標準教材。
- Schroeder (2000), Daniel V. Schroeder. *An Introduction to Thermal Physics*. San Francisco: Addison-Wesley. 以計數建立直觀嘅入門教材。
- Pathria (2011) and Beale (2011), R. K. Pathria and Paul D. Beale. *Statistical Mechanics* (3rd ed.). Oxford: Academic Press. 進階統計力學參考書。
- Landau (1980) and Lifshitz (1980), L. D. Landau and E. M. Lifshitz. *Statistical Physics, Part 1* (3rd ed.). Oxford: Pergamon Press. 相變與漲落理論嘅權威處理。
