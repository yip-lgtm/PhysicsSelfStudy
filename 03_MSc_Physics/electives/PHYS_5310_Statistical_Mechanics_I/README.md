# PHYS 5310 — Statistical Mechanics I 統計力學（一）

> HKUST MSc Physics elective · Advanced graduate level · Bilingual 深度自學檔案 · 中英對照
> 前置知識 Prerequisites：古典力學、量子力學、熱力學、概率論、多元微積分與線性代數。

## 導論 Introduction

Statistical mechanics explains macroscopic thermodynamics from microscopic laws plus probability. It does not merely average mechanics: it identifies entropy with missing information about microstates, temperature with the rate at which entropy grows with energy, and phase transitions with non-analytic behaviour emerging only in the thermodynamic limit. Boltzmann (1877) connected entropy to the logarithm of the number of microstates; Gibbs (1902) systematised ensembles; Einstein (1905, 1907) used fluctuations and quantised oscillators to test atomism and explain heat capacities.

統計力學用微觀定律加概率，解釋宏觀熱力學。它不只是把力學平均一次，而是把熵理解為對微觀狀態的未知資訊，把溫度理解為熵隨能量增加的速率，並把相變理解為只在熱力學極限才出現的非解析行為。Boltzmann（1877）把熵與微觀狀態數的對數連結；Gibbs（1902）系統化系綜方法；Einstein（1905、1907）以漲落與量子振子檢驗原子論，並解釋熱容量。

Statistical mechanics explains macroscopic thermodynamics from microscopic laws plus probability. Entropy is missing information about microstates, temperature is the rate at which entropy grows with energy, and phase transitions are non-analytic behaviour emerging only in the thermodynamic limit. Boltzmann (1877) linked entropy to the logarithm of the microstate count, Gibbs (1902) systematised ensembles, and Einstein (1905, 1907) used fluctuations and quantised oscillators to test atomism and explain heat capacities.

本檔案的學習目標是：能由配分函數出發推導熱力學量，能判斷何時用微正則、正則或巨正則系綜，能處理理想氣體、量子氣體、磁性模型與臨界現象，並能指出近似失效的位置。學習時每推導一條公式，都要同時回答三件事：變量中哪些是外加控制量、哪些是漲落量、極限 $N\to\infty$ 在哪一步進入。

The goals are to derive thermodynamics from partition functions, choose correctly among microcanonical, canonical and grand canonical ensembles, handle ideal and quantum gases, magnetic models and critical phenomena, and identify where approximations fail. For every derivation ask which variables are controlled, which fluctuate, and where the limit $N\to\infty$ enters.

## 雙語概念表 Bilingual Concept Table

| English | 中文 | Meaning / 意義 |
|---|---|---|
| Microstate | 微觀狀態 | 系統全部自由度的完整指定 |
| Macrostate | 宏觀狀態 | 由 $E,V,N$ 等少數宏觀量指定 |
| Ensemble | 系綜 | 符合宏觀約束的微觀狀態集合及其概率 |
| Partition function | 配分函數 | 對狀態加權求和，生成全部熱力學量 |
| Entropy | 熵 | $S=k_B\ln\Omega$，量度微觀多重性 |
| Chemical potential | 化學勢 | 增加一個粒子所需的自由能代價 |
| Thermodynamic limit | 熱力學極限 | $N,V\to\infty$ 而密度固定 |
| Order parameter | 序參量 | 區分有序與無序相的宏觀量 |
| Correlation length | 關聯長度 | 漲落相關性的空間尺度 $\xi$ |
| Fluctuation | 漲落 | 宏觀量圍繞平均值的偏離 |
| Fugacity | 逸度 | $z=e^{\mu/k_BT}$，控制粒子數 |
| Density of states | 態密度 | 單位能量間隔內的狀態數 $g(E)$ |
| Free energy | 自由能 | 固定控制變量下可作功的能量部分 |
| Critical exponent | 臨界指數 | 臨界點附近冪律的指數 |
| Renormalisation group | 重整化群 | 逐級粗粒化並追蹤耦合常數流動 |

## 問題 1：5 個核心心智模型 Five Core Mental Models

### 模型一：計數即物理 Counting is physics

專家首先問「有多少個微觀狀態符合宏觀約束」，而不是追蹤單一軌跡。熵是計數的對數，對數把乘法式的狀態數變成可加的廣延量。兩系統合併時 $\Omega_{12}=\Omega_1\Omega_2$，取對數即得 $S_{12}=S_1+S_2$。這一步解釋了為何熵必須是對數形式，而非任意單調函數。

Experts first ask how many microstates satisfy the macroscopic constraints rather than tracking one trajectory. Entropy is the logarithm of that count; the logarithm turns multiplicative counting into additive extensive entropy, since merging systems multiplies $\Omega$ and adds $S$. This forces the logarithmic form.

Experts first ask how many microstates satisfy the constraints. The logarithm converts multiplicative counting into additive entropy, which is why $S=k_B\ln\Omega$ is forced rather than chosen for convenience.

### 模型二：系綜是受控的無知 Ensembles encode controlled ignorance

系綜不是真實系統的複製品，而是把「我們控制甚麼、放任甚麼漲落」寫成概率分佈。孤立系統固定 $E$，用微正則系綜；與熱庫接觸固定 $T$，用正則系綜；同時交換粒子固定 $\mu$，用巨正則系綜。選錯系綜，漲落公式必然錯誤，即使平均值偶然相同。

An ensemble is not a copy of the real system but a probability distribution encoding what we control and what fluctuates: fixed $E$ microcanonical, fixed $T$ canonical, fixed $\mu$ grand canonical. The wrong ensemble gives wrong fluctuations even if means agree.

An ensemble encodes what is controlled and what is allowed to fluctuate. Choosing the wrong ensemble gives wrong fluctuations even when means accidentally agree.

### 模型三：配分函數是生成函數 The partition function generates thermodynamics

$Z$ 的對數及其導數給出自由能、內能、熵、熱容量與漲落。專家把問題化約為「算出 $Z$ 或其近似」，其餘皆為微分運算。鞍點法、平均場、微擾展開與蒙特卡洛，本質上都是計算或採樣這個求和的不同策略。

Derivatives of $\ln Z$ give free energy, internal energy, entropy, heat capacity and fluctuations. Experts reduce problems to computing $Z$ or an approximation; saddle-point, mean-field, perturbation and Monte Carlo methods are strategies for that sum.

Derivatives of $\ln Z$ generate free energy, energy, entropy, heat capacity and fluctuations. Saddle-point, mean-field, perturbation and Monte Carlo methods are all strategies for evaluating or sampling that sum.

### 模型四：漲落攜帶資訊 Fluctuations carry information

漲落不是噪聲廢料，而是響應函數的來源：熱容量量度能量漲落，磁化率量度磁化漲落，壓縮率量度粒子數漲落。這組漲落—耗散關係使平衡統計力學能預測系統受擾後的反應，也使 Einstein 能由布朗運動反推原子尺度。

Fluctuations are not waste noise but sources of response: heat capacity measures energy fluctuations, susceptibility magnetisation fluctuations, compressibility number fluctuations. These fluctuation-response relations let equilibrium theory predict reactions to perturbations and let Einstein infer atomic scales from Brownian motion.

Fluctuations are not waste noise. Heat capacity, susceptibility and compressibility are fluctuation variances, linking equilibrium statistics to response.

### 模型五：普適性來自尺度不變性 Universality from scale invariance

臨界點附近關聯長度發散，微觀細節被粗粒化洗掉，只剩下維度、序參量對稱性與作用程決定臨界指數。Kadanoff（1966）的塊自旋圖像與 Wilson（1971）的重整化群把「為何不同系統共享指數」變成可計算的流動方程問題。

Near criticality the correlation length diverges and microscopic detail is washed out by coarse-graining; only dimension, order-parameter symmetry and interaction range fix exponents. Kadanoff's block spins (1966) and Wilson's renormalisation group (1971) made universality computable.

Near criticality the correlation length diverges and microscopic detail is washed out by coarse-graining. Dimension, symmetry and interaction range alone fix the exponents.

## 核心方程 Key Equations

$$S=k_B\ln\Omega(E,V,N),\qquad \frac{1}{T}=\left(\frac{\partial S}{\partial E}\right)_{V,N}$$

$$Z=\sum_i e^{-\beta E_i},\qquad \beta=\frac{1}{k_BT},\qquad F=-k_BT\ln Z$$

$$\langle E\rangle=-\frac{\partial\ln Z}{\partial\beta},\qquad \mathrm{Var}(E)=k_BT^2C_V$$

$$\Xi=\sum_{N,i}e^{-\beta(E_i-\mu N)},\qquad \Phi=-k_BT\ln\Xi=-pV$$

$$\langle n_\varepsilon\rangle=\frac{1}{e^{\beta(\varepsilon-\mu)}\mp1}\quad(\text{upper sign: bosons; lower: fermions})$$

驗算例子：單粒子兩能級系統，能級 $0,\epsilon$。$Z=1+e^{-\beta\epsilon}$，$\langle E\rangle=\epsilon/(e^{\beta\epsilon}+1)$。當 $\beta\epsilon=\ln 3$ 時 $e^{\beta\epsilon}=3$，$\langle E\rangle=\epsilon/4$；$T\to0$ 時 $\langle E\rangle\to0$，$T\to\infty$ 時 $\langle E\rangle\to\epsilon/2$，與等概率極限一致。熱容量 $C=k_B(\beta\epsilon)^2e^{\beta\epsilon}/(1+e^{\beta\epsilon})^2$ 在 $\beta\epsilon\approx2.40$ 達峰，即 Schottky 異常；代入 $\beta\epsilon=\ln3\approx1.099$ 得 $C/k_B=1.207\times3/16\approx0.226$，數值合理且小於峰值約 $0.439$。

Check: a two-level system with levels $0,\epsilon$ has $Z=1+e^{-\beta\epsilon}$ and $\langle E\rangle=\epsilon/(e^{\beta\epsilon}+1)$. At $\beta\epsilon=\ln3$, $\langle E\rangle=\epsilon/4$; the limits $T\to0$ and $T\to\infty$ give $0$ and $\epsilon/2$. The heat capacity peaks near $\beta\epsilon\approx2.40$ (Schottky anomaly); at $\ln3$ it is $C/k_B\approx0.226$, below the peak $\approx0.439$.

## 問題 2：3 個根本分歧 Three Fundamental Disagreements

### 分歧一：熵是客觀計數還是主觀資訊？ Is entropy objective counting or subjective information?

- **客觀計數派最強論點**：Boltzmann 熵由相空間體積定義，與觀察者無關；第二定律的統計表述、漲落定理與實驗量得的熱容量都給出同一 $S$，若熵純屬主觀，不同觀察者應量得不同熱量，事實並非如此。
- **資訊派最強論點**：Gibbs 熵與 Shannon 熵形式相同，粗粒化選擇決定熵值；Maxwell 妖與 Landauer 原理顯示資訊本身有熱力學代價，熵增反映的是描述層級而非微觀動力學（微觀方程可逆）。
- **裁決方向**：兩派在可操作預測上一致，分歧在於本體論。現代共識是熵相對於宏觀變量集合是客觀的，但宏觀變量的選取含約定成分。

- **Objective counting, strongest case**: Boltzmann entropy from phase-space volume is observer-independent, and the statistical second law, fluctuation theorems and measured heat capacities all give the same $S$; purely subjective entropy would imply different observers measure different heats.
- **Information view, strongest case**: Gibbs and Shannon entropies share a form, coarse-graining choices set the value, and Maxwell's demon with Landauer's principle shows information has thermodynamic cost while microscopic dynamics is reversible.
- **Direction**: predictions agree; entropy is objective relative to chosen macroscopic variables, whose choice contains convention.

### 分歧二：平均場足夠還是漲落不可或缺？ Mean field versus fluctuations

- **平均場派最強論點**：Weiss（1907）與 Bragg–Williams 理論以單一自洽方程預測居里溫度與相圖拓撲，計算便宜且在高維、長程作用下定量正確；工程應用多數只需此精度。
- **漲落派最強論點**：平均場給出錯誤臨界指數（$\beta=1/2$ 對三維 Ising 的約 $0.326$），在一維 Ising 甚至錯誤預測有限溫相變；Ginzburg 判據量化了平均場失效的溫區，臨界區必須用重整化群。
- **裁決方向**：先用 Ginzburg 判據估計漲落區寬度，再決定工具；這是專家與初學者的分水嶺。

- **Mean field, strongest case**: Weiss (1907) and Bragg-Williams theory predict Curie temperatures and phase-diagram topology from one self-consistent equation, cheaply and accurately in high dimensions or long-range systems.
- **Fluctuations, strongest case**: mean field gives wrong exponents ($\beta=1/2$ versus about $0.326$ for 3D Ising) and falsely predicts a finite-temperature transition in 1D; the Ginzburg criterion quantifies its failure region.
- **Direction**: estimate the fluctuation region first, then choose the tool.

### 分歧三：不可逆性來自何處？ Where does irreversibility come from?

- **粗粒化派**：微觀動力學可逆，熵增來自丟棄細粒度資訊；Loschmidt 逆轉論證顯示 H 定理依賴分子混沌假設而非純力學。
- **初始條件派**：宇宙低熵過去假設（past hypothesis）把箭頭推給邊界條件，統計力學本身對時間對稱，熵增是條件概率陳述。
- **裁決方向**：兩派都承認在給定低熵初態與粗粒化描述下，第二定律以壓倒性概率成立；爭議在於解釋的終點放在哪裏。

- **Coarse-graining**: microscopic dynamics is reversible and entropy grows because fine-grained information is discarded; Loschmidt's reversal shows the H-theorem needs molecular chaos, not mechanics alone.
- **Initial conditions**: a low-entropy past hypothesis assigns the arrow to boundary conditions; statistical mechanics itself is time-symmetric.
- **Direction**: both agree that given a low-entropy start and coarse-grained description, the second law holds with overwhelming probability.

## 問題 3：10 個深度理解問題 Ten Probing Questions

1. 為何熵必須是 $\ln\Omega$ 而非 $\Omega$ 本身？可加性如何強制對數？
2. 微正則與正則系綜在熱力學極限等價，為何有限系統或長程作用系統不等價？
3. 負溫度系統如何定義？為何它比正無窮溫度更「熱」？
4. Gibbs 佯謬中 $1/N!$ 修正從何而來？它如何修復熵的廣延性？
5. 為何一維短程 Ising 模型沒有有限溫相變，而二維有？Peierls 論證的關鍵一步是甚麼？
6. 漲落公式 $\mathrm{Var}(E)=k_BT^2C_V$ 如何同時給出漲落的相對大小 $\sim1/\sqrt{N}$？
7. Bose–Einstein 凝聚為何在均勻二維氣體有限溫下不發生，卻在諧振阱中發生？
8. 化學勢在費米氣體零溫時等於費米能，這與金屬熱容量線性項有何關係？
9. 臨界指數之間為何有標度關係？它們減少了多少獨立指數？
10. 蒙特卡洛採樣中詳細平衡條件為何保證收斂到 Boltzmann 分佈？

1. Why must entropy be $\ln\Omega$ rather than $\Omega$, and how does additivity force the logarithm?
2. Why are microcanonical and canonical ensembles equivalent in the thermodynamic limit but not for finite or long-range systems?
3. How are negative temperatures defined, and why are they hotter than positive infinity?
4. Where does the $1/N!$ Gibbs correction come from, and how does it restore extensivity?
5. Why has the 1D short-range Ising model no finite-temperature transition while 2D does, and what is the key Peierls step?
6. How does $\mathrm{Var}(E)=k_BT^2C_V$ imply relative fluctuations of order $1/\sqrt{N}$?
7. Why does Bose-Einstein condensation not occur in a uniform 2D gas at finite temperature but does in a harmonic trap?
8. Why does the Fermi-gas chemical potential at zero temperature equal the Fermi energy, and how does this relate to the linear electronic heat capacity?
9. Why do scaling relations hold among critical exponents, and how many independent exponents remain?
10. Why does detailed balance guarantee Monte Carlo convergence to the Boltzmann distribution?

## 深入 1：系綜與配分函數 Ensembles and Partition Functions

微正則系綜把概率均分給能量殼層內的狀態，這是等概率假設，是整個理論唯一的統計輸入。正則系綜可由「小系統加巨大熱庫」的微正則計數推出：熱庫熵展開 $S_R(E_{tot}-E_i)\approx S_R(E_{tot})-E_i/T$，指數化即得 Boltzmann 因子 $e^{-\beta E_i}$。這條推導值得親手寫一次，因為它顯示溫度是熱庫的性質，Boltzmann 因子是計數的結果而非公設。

The microcanonical ensemble weights energy-shell states equally: the equal-probability assumption is the theory's only statistical input. The canonical ensemble follows from a small system plus huge reservoir by expanding reservoir entropy, giving the Boltzmann factor $e^{-\beta E_i}$; temperature is a reservoir property and the exponential is a counting result, not a postulate.

The canonical Boltzmann factor follows from expanding the reservoir entropy; temperature is a property of the reservoir, and the exponential weight is a counting result, not a postulate.

巨正則系綜同理同時展開能量與粒子數，得到逸度加權。量子情形下配分函數對單粒子態的佔據求和，玻色子允許任意佔據、費米子只許 0 或 1，於是得到 Bose–Einstein 與 Fermi–Dirac 分佈；經典極限 $\langle n\rangle\ll1$ 時兩者都退化為 Maxwell–Boltzmann 分佈，判據是熱波長遠小於粒子間距。

The grand canonical ensemble expands in energy and particle number, giving fugacity weights. Quantum mechanically, summing occupations yields Bose-Einstein and Fermi-Dirac distributions; both reduce to Maxwell-Boltzmann when mean occupation is far below one, i.e. thermal wavelength far below particle spacing.

實作要點：寫程式算 $Z$ 時先減去最低能量再取指數，避免溢出；求導數時用解析式而非數值微分，減少誤差。檢查答案的三個極限是 $T\to0$、$T\to\infty$ 與經典極限，三者都對，答案通常可靠。

In code, subtract the lowest energy before exponentiating to avoid overflow, and differentiate analytically rather than numerically. Check the $T\to0$, $T\to\infty$ and classical limits; passing all three usually means the answer is right.

## 深入 2：理想氣體與量子氣體 Ideal and Quantum Gases

經典理想氣體的配分函數給出 Sackur–Tetrode 熵，含 $1/N!$ 後熵為廣延量，化學勢 $\mu=k_BT\ln(n\lambda^3)$，其中熱波長 $\lambda=h/\sqrt{2\pi mk_BT}$。當 $n\lambda^3\sim1$ 時量子效應不可忽略，這是簡併判據。

The classical ideal gas gives Sackur-Tetrode entropy, extensive after $1/N!$, with $\mu=k_BT\ln(n\lambda^3)$ and thermal wavelength $\lambda=h/\sqrt{2\pi mk_BT}$. Quantum effects matter when $n\lambda^3\sim1$, the degeneracy criterion.

費米氣體在零溫填滿費米海，費米能 $E_F=\hbar^2(3\pi^2n)^{2/3}/2m$。銅的電子密度約 $8.5\times10^{28}\,\mathrm{m^{-3}}$，代入得 $E_F\approx7.0\,\mathrm{eV}$，對應費米溫度約 $8.1\times10^4\,\mathrm{K}$，遠高於室溫，故金屬電子氣高度簡併，只有費米面附近約 $k_BT/E_F$ 比例的電子參與熱激發，電子熱容量因此小且正比於 $T$。驗算：$k_BT$ 在 300 K 為 $0.0259\,\mathrm{eV}$，比例約 $0.37\%$，與實驗電子熱容量遠小於經典預測一致。

A Fermi gas fills the Fermi sea to $E_F=\hbar^2(3\pi^2n)^{2/3}/2m$. Copper's electron density near $8.5\times10^{28}\,\mathrm{m^{-3}}$ gives $E_F\approx7.0$ eV and Fermi temperature about $8.1\times10^4$ K, so only a fraction $\sim k_BT/E_F\approx0.37\%$ of electrons at 300 K are thermally active, explaining the small linear electronic heat capacity.

玻色氣體在臨界溫度以下出現宏觀佔據基態，即 Bose–Einstein 凝聚，Cornell 與 Wieman 團隊於 1995 年在銣原子氣體中實現。凝聚分數 $N_0/N=1-(T/T_c)^{3/2}$（均勻三維氣體）；$T=T_c/2$ 時 $N_0/N=1-0.354=0.646$，即約六成半原子在基態。

Below a critical temperature bosons macroscopically occupy the ground state: Bose-Einstein condensation, realised in rubidium by Cornell, Wieman and collaborators in 1995. The condensate fraction $1-(T/T_c)^{3/2}$ is about $0.646$ at $T=T_c/2$ for a uniform 3D gas.

## 深入 3：相變與臨界現象 Phase Transitions and Critical Phenomena

相變的數學核心是自由能在熱力學極限下失去解析性。有限系統的 $Z$ 是有限個解析函數之和，永遠解析；只有 $N\to\infty$ 時奇點才可能出現。這解釋了為何模擬小系統看不到真正尖銳的相變，必須做有限尺寸標度外推。

The mathematical core of phase transitions is loss of analyticity of free energy in the thermodynamic limit. Finite systems have analytic $Z$; singularities appear only as $N\to\infty$, so simulations need finite-size scaling extrapolation.

二維 Ising 模型由 Onsager（1944）精確求解，臨界溫度滿足 $\sinh(2J/k_BT_c)=1$，即 $k_BT_c/J=2/\ln(1+\sqrt2)\approx2.269$。驗算：$\ln(2.414)\approx0.881$，$2/0.881\approx2.269$，正確。平均場給出 $k_BT_c/J=4$（配位數），高估近一倍，量化了漲落壓低有序化溫度的效應。

Onsager (1944) solved the 2D Ising model exactly: $\sinh(2J/k_BT_c)=1$, so $k_BT_c/J=2/\ln(1+\sqrt2)\approx2.269$. Mean field gives $4$, overestimating by nearly a factor of two and quantifying how fluctuations suppress ordering.

臨界指數滿足標度關係如 $\alpha+2\beta+\gamma=2$（Rushbrooke）與 $\gamma=\beta(\delta-1)$（Widom），源於自由能的齊次函數假設。實驗上液—氣臨界點與三維 Ising 同屬一普適類，是普適性最有力的證據。

Critical exponents obey scaling relations such as Rushbrooke $\alpha+2\beta+\gamma=2$ and Widom $\gamma=\beta(\delta-1)$, from homogeneity of free energy. Liquid-gas critical points sharing the 3D Ising universality class is the strongest evidence for universality.

## 深入 4：重整化群與粗粒化 Renormalisation Group

重整化群的步驟是：積分掉短波長自由度、重標長度使截止恢復、追蹤耦合常數的流動。不動點對應臨界行為，不動點附近的線性化本徵值給出臨界指數。Wilson（1971）以此解決了臨界現象的定量計算，獲 1982 年諾貝爾物理學獎。

Renormalisation integrates out short wavelengths, rescales lengths, and tracks coupling flow. Fixed points are critical behaviour; linearised eigenvalues there give exponents. Wilson (1971) made critical phenomena quantitatively computable and received the 1982 Nobel Prize.

實空間重整化以一維 Ising 為例可手算：抽掉隔一個自旋並求和，得到新耦合 $K'=\tfrac12\ln\cosh 2K$。有限 $K$ 時 $K'<K$，流向 $K=0$ 的高溫不動點，證明一維無有限溫相變。驗算 $K=0.5$：$\cosh1\approx1.543$，$\ln1.543\approx0.434$，$K'\approx0.217<0.5$，確實流向無序。

Real-space renormalisation of the 1D Ising chain, decimating alternate spins, gives $K'=\tfrac12\ln\cosh2K<K$ for finite $K$, flowing to the high-temperature fixed point and proving no finite-temperature transition. At $K=0.5$, $K'\approx0.217$.

epsilon 展開把維度寫成 $d=4-\epsilon$，在上臨界維度附近微擾計算指數，再外推至 $\epsilon=1$；它與實驗及蒙特卡洛結果吻合，是理論物理最成功的系統近似之一。

The epsilon expansion writes $d=4-\epsilon$, computes exponents perturbatively near the upper critical dimension, and extrapolates to $\epsilon=1$, agreeing with experiment and Monte Carlo.

## 深入 5：計算方法與漲落定理 Computation and Fluctuation Theorems

蒙特卡洛 Metropolis 算法（Metropolis 等，1953）以接受概率 $\min(1,e^{-\beta\Delta E})$ 滿足詳細平衡，採樣 Boltzmann 分佈而無需計算 $Z$。臨界點附近關聯時間發散（臨界慢化），需 Wolff 集團算法等改進。分子動力學則積分牛頓方程，適合動力學量；兩者互補。

Metropolis Monte Carlo (1953) accepts moves with probability $\min(1,e^{-\beta\Delta E})$, satisfying detailed balance and sampling Boltzmann weights without computing $Z$. Critical slowing down near criticality motivates cluster algorithms; molecular dynamics complements it for dynamical quantities.

非平衡方面，Jarzynski 等式（1997）把非平衡功的指數平均與平衡自由能差連結：$\langle e^{-\beta W}\rangle=e^{-\beta\Delta F}$。它允許由快速拉伸單分子實驗重建自由能，Crooks 漲落定理（1999）給出正逆過程功分佈的比值。這些結果把第二定律從不等式精煉為等式加漲落結構，是現代統計力學的代表進展。

The Jarzynski equality (1997), $\langle e^{-\beta W}\rangle=e^{-\beta\Delta F}$, links nonequilibrium work to equilibrium free-energy differences and enables single-molecule reconstruction; Crooks' theorem (1999) gives forward-reverse work distribution ratios.

選擇方法的判據：需要平衡平均且模型離散，用蒙特卡洛；需要輸運係數與時間關聯，用分子動力學或 Langevin 方程；需要自由能差，用熱力學積分或 Jarzynski 型方法並檢查功分佈重疊。

Choose Monte Carlo for equilibrium averages in discrete models, molecular dynamics or Langevin equations for transport and time correlations, and thermodynamic integration or Jarzynski methods for free-energy differences, checking work-distribution overlap.

## 圖表 Diagrams

```mermaid
flowchart TD
    A[微觀哈密頓量 Hamiltonian] --> B[計數微觀狀態 Count microstates]
    B --> C[選系綜 Choose ensemble]
    C --> D[配分函數 Partition function]
    D --> E[自由能 Free energy]
    E --> F[熱力學量與漲落 Observables]
    F --> G{與實驗吻合?}
    G -->|否| H[改進近似 Improve approximation]
    H --> D
    G -->|是| I[預測新現象 Predict]
```

```mermaid
sequenceDiagram
    participant S as 系統 System
    participant R as 熱庫 Reservoir
    S->>R: 交換能量 Exchange energy
    R->>S: 固定溫度 Fix temperature
    S->>S: 採樣 Boltzmann 分佈
    S->>R: 平均熱流 Average heat flow
```

```mermaid
stateDiagram-v2
    [*] --> 無序相 Disordered
    無序相 Disordered --> 臨界區 Critical: 冷卻至 Tc
    臨界區 Critical --> 有序相 Ordered: 繼續冷卻
    有序相 Ordered --> 無序相 Disordered: 加熱
    臨界區 Critical --> 無序相 Disordered: 加熱
```

```mermaid
mindmap
  root((統計力學))
    系綜
      微正則
      正則
      巨正則
    量子氣體
      費米氣體
      玻色凝聚
    相變
      Ising 模型
      普適性
      重整化群
    非平衡
      漲落定理
      布朗運動
```

```mermaid
pie title 學習時間分配 Study time allocation
    "推導練習 Derivations" : 35
    "習題 Problems" : 30
    "計算模擬 Simulation" : 20
    "閱讀文獻 Reading" : 15
```

```mermaid
gantt
    title 十四週學習計劃 Study plan
    dateFormat YYYY-MM-DD
    section 基礎
    系綜與配分函數 :a1, 2026-01-05, 21d
    理想與量子氣體 :a2, after a1, 21d
    section 進階
    相變與 Ising :a3, after a2, 28d
    重整化群 :a4, after a3, 14d
    非平衡與計算 :a5, after a4, 14d
```

## 10 條編號詳解 Numbered Solutions

1. **熵的對數形式**：可加性要求 $S(\Omega_1\Omega_2)=S(\Omega_1)+S(\Omega_2)$，連續單調解唯一（差常數倍）為對數，常數由與熱力學溫標一致定為 $k_B$。
2. **系綜等價條件**：相對漲落 $\sim1/\sqrt{N}$ 趨零且熵為凹函數時等價；長程作用使熵非凹，微正則出現負熱容量而正則不可能，兩者不等價。
3. **負溫度**：能譜有上界時 $S(E)$ 先升後降，下降段 $\partial S/\partial E<0$ 即 $T<0$；能量由負溫系統流向正溫系統，故負溫更熱，Purcell 與 Pound（1951）以核自旋實現。
4. **Gibbs 佯謬**：全同粒子交換不產生新微觀狀態，除以 $N!$ 後熵廣延，混合兩種相同氣體熵增為零，不同氣體則有混合熵。
5. **一維 Ising 無相變**：單一疇壁能量代價 $2J$ 有限而熵增益 $k_B\ln N$ 隨系統增大，任意有限溫下自由能增益為負，疇壁增殖破壞長程有序。
6. **漲落相對大小**：$\sqrt{\mathrm{Var}(E)}/\langle E\rangle\sim\sqrt{k_BT^2C_V}/(Nk_BT)\sim1/\sqrt{N}$，宏觀系統漲落可忽略，熱力學成為確定性理論。
7. **二維凝聚**：均勻二維氣體態密度為常數，激發態容量積分在低能發散，有限溫下基態佔據不宏觀；諧振阱態密度正比於 $E$，積分收斂，凝聚可發生。
8. **費米熱容量**：只有費米面附近 $k_BT$ 殼層電子可激發，數目比例 $\sim T/T_F$，每電子能量 $\sim k_BT$，故 $C\propto T$ 且係數小。
9. **標度關係**：自由能奇異部為齊次函數，兩個標度變量決定全部指數，六個常用指數只剩兩個獨立。
10. **詳細平衡**：轉移率滿足 $P_iW_{ij}=P_jW_{ji}$ 時 Boltzmann 分佈為穩態；Metropolis 接受率正是構造來滿足此式，遍歷性保證收斂。

1. **Logarithmic entropy**: additivity requires $S(\Omega_1\Omega_2)=S(\Omega_1)+S(\Omega_2)$, whose continuous monotone solution is the logarithm up to a constant fixed as $k_B$.
2. **Ensemble equivalence**: holds when relative fluctuations vanish and entropy is concave; long-range systems can have negative microcanonical heat capacity, impossible canonically.
3. **Negative temperature**: bounded spectra make $S(E)$ decrease at high energy; heat flows from negative to positive temperature, realised by Purcell and Pound (1951) in nuclear spins.
4. **Gibbs paradox**: identical-particle exchange creates no new microstate; dividing by $N!$ makes entropy extensive and mixing identical gases entropy-free.
5. **No 1D Ising transition**: one domain wall costs $2J$ but gains entropy $k_B\ln N$, so walls proliferate at any finite temperature.
6. **Relative fluctuations**: $\sqrt{\mathrm{Var}(E)}/\langle E\rangle\sim1/\sqrt{N}$, making macroscopic thermodynamics deterministic.
7. **2D condensation**: constant density of states makes excited-state capacity diverge at low energy in uniform 2D; harmonic traps have density of states proportional to $E$ and allow condensation.
8. **Fermi heat capacity**: only electrons within $k_BT$ of the Fermi surface excite, a fraction $\sim T/T_F$, giving small $C\propto T$.
9. **Scaling relations**: homogeneous singular free energy leaves two independent exponents among the usual six.
10. **Detailed balance**: $P_iW_{ij}=P_jW_{ji}$ makes Boltzmann weights stationary; Metropolis acceptance is built to satisfy it, and ergodicity gives convergence.

## 深度總結 Deep Insights Summary

1. 統計力學的輸入只有微觀定律、等概率假設與熱力學極限，其餘皆為推論。
2. 配分函數是全科的樞紐：會算 $Z$ 或其採樣，就會算全部熱力學。
3. 漲落不是誤差而是響應的來源，量度漲落即量度材料參數。
4. 普適性說明微觀細節在臨界點附近不重要，這是重整化群最深刻的教訓。
5. 漲落定理把第二定律推進到單分子與快速過程尺度，平衡與非平衡的界線正在消融。

1. Inputs are only microscopic laws, equal probability, and the thermodynamic limit.
2. The partition function is the hub: computing or sampling $Z$ yields all thermodynamics.
3. Fluctuations are response, not error; measuring them measures material parameters.
4. Universality shows microscopic detail is irrelevant at criticality, the deepest renormalisation lesson.
5. Fluctuation theorems extend the second law to single molecules and fast processes.

## 自學建議與 References

自學建議：以 Pathria & Beale 為主線做習題，以 Landau & Lifshitz 第五卷查推導細節，用 Python 寫 Metropolis 模擬二維 Ising 並做有限尺寸標度，親手驗證 $T_c$ 與指數 $\beta=1/8$。

- Boltzmann, L. (1877). Über die Beziehung zwischen dem zweiten Hauptsatze der mechanischen Wärmetheorie und der Wahrscheinlichkeitsrechnung. *Wiener Berichte*, 76, 373–435.
- Gibbs, J. W. (1902). *Elementary Principles in Statistical Mechanics*. Yale University Press.
- Einstein, A. (1905). Über die von der molekularkinetischen Theorie der Wärme geforderte Bewegung. *Annalen der Physik*, 17, 549–560.
- Onsager, L. (1944). Crystal statistics. I. A two-dimensional model with an order-disorder transition. *Physical Review*, 65, 117–149.
- Metropolis, N. et al. (1953). Equation of state calculations by fast computing machines. *Journal of Chemical Physics*, 21, 1087–1092.
- Kadanoff, L. P. (1966). Scaling laws for Ising models near $T_c$. *Physics*, 2, 263–272.
- Wilson, K. G. (1971). Renormalization group and critical phenomena. *Physical Review B*, 4, 3174–3183.
- Jarzynski, C. (1997). Nonequilibrium equality for free energy differences. *Physical Review Letters*, 78, 2690–2693.
- Pathria, R. K. & Beale, P. D. (2011). *Statistical Mechanics* (3rd ed.). Academic Press.
- Landau, L. D. & Lifshitz, E. M. (1980). *Statistical Physics, Part 1* (3rd ed.). Pergamon.
