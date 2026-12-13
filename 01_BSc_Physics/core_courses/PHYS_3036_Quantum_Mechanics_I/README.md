# PHYS 3036 Quantum Mechanics I 量子力學 I

## 課程定位 / Course Overview

量子力學是描述微觀世界的基礎理論，它改變了我們對狀態、量度與因果的理解方式。
Quantum mechanics is the fundamental theory of the microscopic world.

古典物理認為粒子同時有確定位置與確定動量，軌道完全決定未來；量子物理則認為狀態是概率幅的疊加。
Classical physics assigns definite position and momentum, while quantum physics assigns amplitudes to possibilities.

本課程從薛定諤方程出發，學習一維勢阱、諧振子、氫原子、角動量與自旋等可精確求解的系統。
The course builds from the Schrödinger equation to wells, oscillators, hydrogen, angular momentum, and spin.

同時要掌握抽象形式主義，包括希爾伯特空間、算子、對易關係與不確定性原理，因為這是通往進階課程的語言。
The abstract formalism of Hilbert space and operators is the language of all later courses.

近似方法同樣重要，因為絕大多數真實系統沒有解析解，微擾論與變分法是日常研究工具。
Approximation methods matter because most real systems have no exact solution.

學習時請時刻區分三層次：數學方程、物理預測與詮釋爭論，三者不要混為一談。
Keep three layers separate: equations, predictions, and interpretations.

本檔案以中英對照整理概念、推導與計算，配合 Griffiths 教材逐章自學效果最佳。
These bilingual notes pair best with a standard undergraduate textbook.

## 關鍵概念雙語對照表 / Key Concepts Bilingual Glossary

| English | 中文 | Symbol | Meaning 意義 |
|---|---|---|---|
| Wavefunction | 波函數 | psi | Probability amplitude 概率幅 |
| Hilbert space | 希爾伯特空間 | H space | Space of state vectors 態向量空間 |
| Observable | 可觀測量 | A | Hermitian operator 厄米算子 |
| Eigenvalue | 本徵值 | lambda | Possible measurement outcome 可能量度結果 |
| Eigenstate | 本徵態 | ket a | State with definite value 有確定值的態 |
| Born rule | 玻恩規則 | probability | Amplitude squared gives probability 幅模平方給概率 |
| Commutator | 對易子 | bracket | Measure of incompatibility 不相容程度的量度 |
| Uncertainty principle | 不確定性原理 | delta x delta p | Limit on joint sharpness 同時銳利程度的限制 |
| Tunneling | 穿隧效應 | T | Penetration through barrier 穿越勢壘 |
| Zero-point energy | 零點能 | E ground | Lowest allowed energy 最低允許能量 |
| Angular momentum | 角動量 | L | Rotational quantity 轉動量 |
| Spin | 自旋 | S | Intrinsic angular momentum 內稟角動量 |
| Pauli matrices | 包立矩陣 | sigma | Spin one-half operators 自旋二分之一算子 |
| Perturbation theory | 微擾論 | H prime | Correction for small change 小改變的修正 |
| Variational principle | 變分原理 | trial state | Upper bound on ground energy 基態能量上界 |
| WKB approximation | WKB 近似 | semiclassical | Slowly varying potential 緩變勢近似 |
| Degeneracy | 簡併 | degeneracy | Same energy many states 同能量多個態 |
| Selection rule | 選擇定則 | delta l | Allowed transitions 允許躍遷 |
| Probability current | 概率流 | j | Flow of probability 概率流動 |
| Ehrenfest theorem | 埃倫費斯特定理 | expectation | Quantum averages follow classical form 量子平均服從古典形式 |

## 五個核心心智模型 / Five Core Mental Models

### 1. 狀態是希爾伯特空間向量 / State Is a Hilbert Space Vector

系統的完整狀態由一個歸一化向量描述，整體相位沒有物理意義，相對相位則決定干涉。
A normalized vector describes the state, with relative phases controlling interference.

疊加原理說兩個允許狀態的線性組合也是允許狀態，這是干涉與糾纏的根源。
Superposition of allowed states is allowed, giving interference and entanglement.

Dirac (1930) 的右矢記號把這種抽象結構寫得簡潔，並統一了不同表象。
Dirac notation unifies position, momentum, and energy representations.

遇到問題先問：狀態空間是甚麼，基底選哪一組，係數代表甚麼概率幅。
First ask what the state space and basis are, and what the coefficients mean.

### 2. 可觀測量是厄米算子 / Observables Are Hermitian Operators

每個可量度物理量對應一個厄米算子，本徵值是可能量度結果且必為實數。
Each observable is a Hermitian operator whose eigenvalues are possible outcomes.

本徵態彼此正交，任意狀態可按本徵態展開，展開係數模平方是各結果概率。
Eigenstates are orthogonal and expansion coefficients give probabilities.

Born (1926) 提出概率詮釋，把波函數模平方連接到實驗計數頻率。
The Born rule connects amplitude squared to observed frequencies.

這條規則使量子力學成為統計理論，單次結果不可預測但分佈精確可算。
Single outcomes are unpredictable while distributions are precisely calculable.

### 3. 對易關係決定不確定性 / Commutation Determines Uncertainty

位置與動量算子不對易，因此不存在同時有確定位置與動量的狀態。
Position and momentum do not commute, so no state has both sharp.

Heisenberg (1925) 從矩陣力學出發，後來不確定性關係成為量子力學的標誌。
Matrix mechanics and uncertainty became hallmarks of the theory.

不確定性不是儀器不夠精密，而是狀態本身的性質，傅里葉變換的寬度關係是其數學核心。
Uncertainty is a property of the state, rooted in Fourier width relations.

零點能、原子穩定性與穿隧效應都可以從這個模型得到直觀理解。
Zero-point energy and atomic stability follow intuitively from this model.

### 4. 時間演化是幺正的 / Time Evolution Is Unitary

孤立系統的狀態按薛定諤方程演化，總概率守恆，演化算子是幺正的。
Isolated evolution conserves total probability and is unitary.

Schrödinger (1926) 寫下波動力學方程，定態是能量本徵態，時間依賴只是相位因子。
Stationary states evolve only by a phase factor in time.

能量本徵值離散還是連續，取決於勢是束縛型還是散射型，以及邊界條件如何。
Bound potentials give discrete spectra and scattering gives continuous spectra.

對稱性與守恆律相連：哈密頓量與某算子對易，該物理量的期望值不隨時間改變。
Symmetry implies conservation through commutation with the Hamiltonian.

### 5. 全同粒子有對稱性要求 / Identical Particles Obey Symmetry Rules

玻色子總波函數對粒子交換對稱，費米子總波函數對交換反對稱。
Bosons have symmetric total wavefunctions and fermions antisymmetric ones.

Pauli (1925) 的不相容原理是費米子反對稱性的直接後果，決定了元素週期表結構。
The exclusion principle shapes the periodic table and chemistry.

自旋與統計的聯繫在相對論量子場論中被證明，整數自旋是玻色子，半整數自旋是費米子。
Spin and statistics are linked by relativistic quantum field theory.

這個模型提醒我們，量子力學中粒子沒有古典身份標籤，交換不是新狀態。
Identical particles carry no classical labels, so exchange is not a new state.

## 三個根本分歧 / Three Fundamental Disagreements

### 分歧一：哥本哈根詮釋與多世界詮釋 / Copenhagen versus Many-Worlds

哥本哈根派的最強論點是量度結果單一確定，波函數塌縮是實用且與實驗完全一致的規則。
The Copenhagen view gives one definite outcome and matches all experiments operationally.

Bohr (1928) 強調互補性，認為古典概念是描述實驗裝置不可缺少的語言。
Complementarity held that classical concepts are needed to describe apparatus.

多世界派的最強論點是只需幺正演化一條規則，不必引入塌縮這個額外假設。
Many-worlds needs only unitary evolution and no extra collapse postulate.

Everett (1957) 提出相對態詮釋，所有結果都在分支中實現，概率的意義成為主要難題。
Branching realizes all outcomes, but the meaning of probability becomes difficult.

裁決是兩者在可檢驗預測上目前等價，選擇取決於對簡潔性與概率基礎的哲學偏好。
The verdict is empirical equivalence so far, with choice driven by philosophical preference.

考試與研究計算使用哪種詮釋都不影響答案，重要的是正確使用玻恩規則。
Calculations are unaffected by interpretation choice if the Born rule is used correctly.

### 分歧二：隱變量與非定域性 / Hidden Variables and Nonlocality

隱變量派的最強論點是希望恢復確定性與定域實在，讓粒子時刻有確定性質。
Hidden variables aim to restore determinism and local reality.

Bohm (1952) 的導波理論給出明確軌道，證明確定性詮釋在邏輯上可能，但必須是非定域的。
Pilot-wave theory shows determinism is possible only with nonlocality.

Bell (1964) 證明任何定域隱變量理論都滿足某組不等式，而量子力學預言違反它。
Bell inequalities separate local hidden variables from quantum predictions.

實驗結果站在量子力學一邊，定域實在論被排除，非定域關聯是真實的。
Experiments favour quantum mechanics and exclude local realism.

裁決是隱變量若存在也必須是非定域的，糾纏關聯不能用古典共同原因解釋。
Any hidden variables must be nonlocal, and entanglement has no classical common-cause explanation.

### 分歧三：先學波動力學還是先學場論 / Wave Mechanics First versus Field Theory First

波動力學優先派的最強論點是數學門檻低，氫原子與勢阱問題能迅速建立物理直覺。
Wave mechanics first has low mathematical barriers and builds intuition quickly.

場論優先派的最強論點是粒子數可變、相對論一致性與全同粒子在場論中自然得多。
Field theory handles particle creation, relativity, and identical particles naturally.

Dirac (1928) 的相對論方程預言反粒子，顯示單粒子圖像遲早必須讓位於場圖像。
The relativistic equation predicted antiparticles and pointed beyond single particles.

裁決是教學上先波動力學後場論更有效，但概念上應知道場才是更基本的描述。
Pedagogy favours wave mechanics first, while fields are conceptually more fundamental.

本課程採取前者，同時在自旋與全同粒子處指出單粒子圖像的邊界。
This course follows that order while flagging its limits.

## 十條深度理解問題 / Ten Deep Understanding Questions

1. 波函數為何必須連續、單值且平方可積？每個條件分別排除哪種非物理情形？
Why must the wavefunction be continuous, single-valued, and square-integrable?

2. 無限深方阱能量為何正比於量子數平方而非一次方？這與駐波條件有何關係？
Why does infinite-well energy scale with the square of the quantum number?

3. 諧振子基態能量為何不能為零？請用不確定性原理估算並與精確值比較。
Why can the oscillator ground energy not vanish, and how does uncertainty estimate it?

4. 埃倫費斯特定理如何顯示量子期望值服從古典方程，古典極限還需要甚麼條件？
How does the Ehrenfest theorem recover classical equations for expectation values?

5. 氫原子基態能量十三點六電子伏特如何由電子質量、電荷與介電常數組合而成？
How do electron mass, charge, and permittivity combine into the hydrogen ground energy?

6. 角動量磁量子數為何必須是整數？請從波函數單值性論證而非背誦結論。
Why must the magnetic quantum number be an integer, from single-valuedness?

7. 自旋二分之一粒子轉動三百六十度為何波函數變號，轉動七百二十度才回復？
Why does a spin-half state change sign under a full rotation?

8. 穿隧概率為何對勢壘寬度指數敏感？掃描穿隧顯微鏡如何利用這一點？
Why is tunneling exponentially sensitive to barrier width in microscopy?

9. 簡併微擾論為何必須先在簡併子空間對角化，否則公式在哪裏發散？
Why must degenerate perturbation theory diagonalize within the subspace first?

10. 兩個費米子為何不能處於同一單粒子態？請用反對稱化波函數直接證明。
Why can two fermions not occupy the same single-particle state?

## Deep Dive 1 公設與薛定諤方程 / Postulates and the Schrödinger Equation

量子力學公設可以濃縮為五句：狀態是向量，可觀測量是厄米算子，量度概率由玻恩規則給出，量度後狀態投影，孤立演化由薛定諤方程支配。
The postulates fit in five statements about states, observables, probability, projection, and evolution.

$$
i \hbar \frac{\partial}{\partial t} |\psi(t)\rangle = \hat{H} |\psi(t)\rangle
$$

符號說明：i 是虛數單位，hbar 是約化普朗克常數，H 帽是哈密頓算子，右矢是狀態向量。
Here hbar is the reduced Planck constant and the Hamiltonian generates time evolution.

定態分離變量後得到能量本徵方程，這是求束縛態能級的核心方程。
Separation of variables gives the time-independent eigenvalue equation.

$$
\hat{H} \psi = E \psi, \qquad \hat{H} = -\frac{\hbar^2}{2m} \nabla^2 + V(\mathbf{r})
$$

符號說明：第一項是動能算子，第二項是勢能，E 是能量本徵值，單位為焦耳。
The kinetic term is a Laplacian and the potential term is multiplicative.

概率密度是波函數模平方，概率流描述概率如何從一處流到另一處，兩者滿足連續性方程。
Probability density and current obey a continuity equation expressing conservation.

$$
\rho = |\psi|^2, \qquad \mathbf{j} = \frac{\hbar}{m} \mathrm{Im}(\psi^* \nabla \psi), \qquad \frac{\partial \rho}{\partial t} + \nabla \cdot \mathbf{j} = 0
$$

符號說明：rho 是概率密度，j 是概率流密度，星號表示複共軛，Im 表示取虛部。
The current is built from the imaginary part of a wavefunction gradient product.

Planck (1900) 提出能量量子化假設解釋黑體輻射，開啟了量子時代。
Energy quantization for blackbody radiation opened the quantum era.

Einstein (1905) 用光量子解釋光電效應，顯示量子化不只是物質的性質。
The photon explanation of the photoelectric effect extended quantization to light.

```mermaid
flowchart TD
  A[Quantum problem] --> B{Bound or scattering}
  B -->|Bound| C[Discrete energies]
  B -->|Scattering| D[Continuous energies]
  C --> E[Normalize wavefunction]
  D --> E
  E --> F[Compute probabilities]
  F --> G[Compare with experiment]
```

上圖顯示解題主流程：先判斷譜的類型，再求本徵態，最後計算概率並與實驗比較。
The flow separates bound and scattering problems before computing probabilities.

表象選擇是計算技巧而非物理選擇，位置表象適合勢能問題，動量表象適合自由粒子問題。
Representation choice is computational convenience, not physical content.

## Deep Dive 2 一維勢問題 / One-Dimensional Potentials

一維問題是訓練邊界條件技巧的最佳場地：無限阱、有限阱、階梯、勢壘與諧振子各有代表性。
One-dimensional problems train boundary-condition skills with wells, steps, and barriers.

無限深方阱中波函數在阱外為零，阱內是駐波，波長被阱寬量子化。
In an infinite well the wavefunction is a standing wave fitted to the width.

$$
E_n = \frac{n^2 \pi^2 \hbar^2}{2 m L^2}, \qquad \psi_n(x) = \sqrt{\frac{2}{L}} \sin\left(\frac{n \pi x}{L}\right)
$$

符號說明：n 是正整數，L 是阱寬，能量正比於 n 平方、反比於質量與阱寬平方。
Energy grows with quantum number squared and falls with mass and width squared.

有限深阱的束縛態在阱外指數衰減但不為零，能級由超越方程決定，束縛態數目有限。
Finite wells have finitely many bound states with exponential tails outside.

諧振子勢是拋物線，能級等間距，基態是高斯波包，階梯算子方法最優雅。
The harmonic oscillator has equally spaced levels and a Gaussian ground state.

$$
E_n = \left(n + \frac{1}{2}\right) \hbar \omega, \qquad \hat{a} |n\rangle = \sqrt{n} |n-1\rangle, \qquad \hat{a}^\dagger |n\rangle = \sqrt{n+1} |n+1\rangle
$$

符號說明：omega 是振子角頻率，a 是湮滅算子，a 匕首是產生算子，n 從零開始數。
Ladder operators raise and lower the level index by one.

階梯與勢壘問題研究散射，反射係數與透射係數之和等於一，穿隧是能量低於勢壘時仍有透射。
Step and barrier problems give reflection, transmission, and tunneling.

$$
T \approx e^{-2 \kappa L}, \qquad \kappa = \frac{\sqrt{2 m (V_0 - E)}}{\hbar}
$$

符號說明：kappa 是勢壘內衰減常數，L 是勢壘寬度，指數依賴是穿隧的標誌。
The decay constant inside the barrier controls exponential suppression.

```mermaid
sequenceDiagram
  participant Incident
  participant Barrier
  participant Transmitted
  Incident->>Barrier: Wave arrives with energy below barrier
  Barrier->>Barrier: Amplitude decays exponentially
  Barrier->>Transmitted: Small amplitude emerges
  Barrier->>Incident: Most amplitude reflects
```

上圖以時序顯示穿隧過程，勢壘內不是粒子軌道而是衰減的概率幅。
Inside the barrier there is a decaying amplitude, not a classical trajectory.

量子點、量子阱雷射與快閃記憶體都是人造勢阱與穿隧的工程應用。
Quantum dots, well lasers, and flash memory engineer wells and tunneling.

## Deep Dive 3 氫原子與角動量 / Hydrogen Atom and Angular Momentum

氫原子是三維問題的典範，球對稱勢使變量分離為徑向與角度兩部分。
Spherical symmetry separates the hydrogen problem into radial and angular parts.

角度部分給出球諧函數，角量子數決定形狀，磁量子數決定取向。
Angular solutions are spherical harmonics labelled by orbital and magnetic numbers.

$$
\hat{L}^2 Y_{lm} = l(l+1) \hbar^2 Y_{lm}, \qquad \hat{L}_z Y_{lm} = m \hbar Y_{lm}
$$

符號說明：l 是角量子數，m 是磁量子數，取值在負 l 與正 l 之間的整數。
The magnetic number ranges over integers between minus l and plus l.

徑向方程給出能級只依賴主量子數，簡併度隨主量子數平方增長。
Radial solutions give energies depending only on the principal quantum number.

$$
E_n = -\frac{m_e e^4}{2 (4\pi \epsilon_0)^2 \hbar^2} \frac{1}{n^2} = -\frac{13.6 \ \text{eV}}{n^2}, \qquad a_0 = \frac{4\pi \epsilon_0 \hbar^2}{m_e e^2}
$$

符號說明：a0 是玻爾半徑約零點五三埃，十三點六電子伏特是電離能。
The Bohr radius sets atomic size and the ground energy sets ionization cost.

Bohr (1913) 的舊量子論先得到正確能級公式，完整的波動力學後來給出波函數與簡併結構。
The old quantum theory found the energies before wave mechanics supplied wavefunctions.

電偶極躍遷選擇定則要求角量子數改變一，原因是光子攜帶一份角動量。
Dipole selection rules follow because the photon carries angular momentum.

```mermaid
mindmap
  Hydrogen atom
    Principal number
      Energy level
      Size scale
    Orbital number
      Shape of orbital
      Parity
    Magnetic number
      Orientation
      Zeeman splitting
    Spin
      Two projections
      Fine structure
```

上圖整理四個量子數各自控制的物理性質，考試時先分清它們再代入公式。
Each quantum number controls a distinct physical property.

精細結構來自相對論修正與自旋軌道耦合，蘭姆位移則需要量子電動力學才能解釋。
Fine structure and the Lamb shift mark where corrections beyond this course begin.

## Deep Dive 4 自旋與形式主義 / Spin and Formalism

自旋是內稟角動量，沒有古典對應物，自旋二分之一系統的狀態空間是二維的。
Spin is intrinsic angular momentum and spin-half states live in two dimensions.

包立矩陣是自旋算子的矩陣表示，本徵值為正負一，乘以 hbar 的一半得到自旋投影。
Pauli matrices represent spin operators with eigenvalues plus and minus one.

$$
\hat{S}_i = \frac{\hbar}{2} \sigma_i, \qquad [\hat{S}_x, \hat{S}_y] = i \hbar \hat{S}_z
$$

符號說明：下標 i 代表三個空間方向，對易關係與軌道角動量完全相同。
Spin obeys the same commutation algebra as orbital angular momentum.

磁場中自旋能級分裂為兩條，拉莫爾進動頻率由磁矩與磁場決定，是核磁共振的基礎。
Magnetic fields split spin levels and drive Larmor precession, the basis of magnetic resonance.

一般不確定性關係由對易子期望值給出，位置動量情形只是特例。
The general uncertainty relation follows from the commutator expectation value.

$$
\Delta A \Delta B \geq \frac{1}{2} |\langle [\hat{A}, \hat{B}] \rangle|, \qquad [\hat{x}, \hat{p}] = i \hbar
$$

符號說明：Delta 表示標準差，右邊是對易子期望值模的一半。
Standard deviations are bounded below by half the commutator magnitude.

埃倫費斯特定理連接量子與古典，期望值的時間導數由對易子決定。
The Ehrenfest theorem connects quantum expectation values to classical equations.

$$
\frac{d}{dt} \langle \hat{A} \rangle = \frac{i}{\hbar} \langle [\hat{H}, \hat{A}] \rangle + \left\langle \frac{\partial \hat{A}}{\partial t} \right\rangle
$$

符號說明：尖括號是期望值，若算子與哈密頓量對易且無顯含時間，期望值守恆。
Commutation with the Hamiltonian implies conservation of the expectation value.

```mermaid
stateDiagram-v2
  [*] --> SpinUp
  SpinUp --> Superposition: rotate field
  Superposition --> SpinDown: pi pulse
  SpinDown --> Superposition: rotate field
  Superposition --> SpinUp: pi pulse
  SpinUp --> [*]
```

上圖顯示自旋態在外加脈衝下的轉換，量子計算的單量子比特門正是這種受控轉動。
Controlled spin rotation is the single-qubit gate of quantum computing.

密度矩陣描述混合態與退相干，是從純態形式主義走向開放系統的橋樑。
Density matrices describe mixed states and decoherence in open systems.

## Deep Dive 5 近似方法 / Approximation Methods

微擾論處理哈密頓量可分成已知部分加小修正的情形，逐階計算能量與波函數修正。
Perturbation theory treats a small correction to a solved Hamiltonian order by order.

$$
E_n^{(1)} = \langle n^{(0)} | \hat{H}' | n^{(0)} \rangle, \qquad E_n^{(2)} = \sum_{m \neq n} \frac{|\langle m^{(0)} | \hat{H}' | n^{(0)} \rangle|^2}{E_n^{(0)} - E_m^{(0)}}
$$

符號說明：上標括號數字是階數，H 撇是微擾，能量分母小則修正大，簡併時需特別處理。
Small energy denominators make corrections large and signal degeneracy problems.

變分法用試探波函數給出基態能量上界，試探函數越接近真基態，上界越緊。
The variational method bounds the ground energy from above with a trial state.

$$
E_0 \leq \frac{\langle \tilde{\psi} | \hat{H} | \tilde{\psi} \rangle}{\langle \tilde{\psi} | \tilde{\psi} \rangle}
$$

符號說明：波浪號表示試探態，調節參數使右邊最小，得到最佳估計。
Minimizing over trial parameters gives the best estimate.

WKB 近似適用於勢變化緩慢的情形，穿隧指數由勢壘下作用量積分決定。
The semiclassical approximation integrates the decay constant under the barrier.

含時微擾論給出躍遷速率，費米黃金規則是光譜線強度與衰變率的計算基礎。
Time-dependent perturbation theory gives transition rates through the golden rule.

$$
\Gamma_{i \to f} = \frac{2\pi}{\hbar} |\langle f | \hat{H}' | i \rangle|^2 \rho(E_f)
$$

符號說明：Gamma 是躍遷速率，rho 是末態態密度，矩陣元決定耦合強弱。
The rate depends on coupling matrix element and final density of states.

```mermaid
classDiagram
  class ExactSolution
  class Perturbation
  class Variational
  class Semiclassical
  class Numerical
  ExactSolution --> Perturbation : small change
  ExactSolution --> Variational : ground state bound
  Perturbation --> Numerical : check accuracy
  Semiclassical --> Numerical : check accuracy
```

上圖顯示近似方法與精確解、數值解之間的關係，實務上常交叉驗證。
Methods are cross-checked against exact and numerical results in practice.

```mermaid
timeline
  title Key milestones
  1900 : Energy quanta proposed
  1913 : Atomic model with orbits
  1925 : Matrix mechanics and exclusion
  1926 : Wave mechanics and probability
  1928 : Relativistic electron equation
  1964 : Bell inequalities derived
```

上圖時間線顯示理論在短短二十多年內從假設變成完整框架，詮釋爭論則延續至今。
The framework formed within decades while interpretation debates continue.

選擇近似方法的原則是看小參數是甚麼：耦合弱用微擾，基態用變分，勢緩變用半古典。
Choose the method by identifying the small parameter of the problem.

## 詳解 / Solutions

### 1. 無限阱基態與第一激發態能量

第一步取電子在寬度一納米的阱中，質量為電子質量。
Take an electron in a one-nanometre infinite well.

第二步代入能量公式，基態量子數取一。
Insert quantum number one into the energy formula.

$$
E_1 = \frac{\pi^2 \hbar^2}{2 m_e L^2} \approx 0.38 \ \text{eV}
$$

符號說明：結果約零點三八電子伏特，與室溫熱能約零點零二六電子伏特相比大得多。
The level spacing far exceeds room-temperature thermal energy.

第三步第一激發態量子數取二，能量為基態四倍，躍遷能量約一點一四電子伏特。
The first excited state has four times the ground energy.

單位檢查：hbar 平方除以質量與長度平方，量綱為能量。
The combination has units of energy.

極限情況：阱寬趨近無窮時能級間距趨近零，回到自由粒子連續譜。
A very wide well recovers the free-particle continuum.

### 2. 諧振子零點能的不確定性估算

第一步設位置不確定度為寬度參數，動量不確定度約 hbar 除以兩倍寬度。
Estimate momentum uncertainty from position width by the uncertainty relation.

第二步總能量估計為動能項加勢能項，兩項分別正比於寬度負平方與寬度平方。
Write total energy as kinetic plus potential estimates.

第三步對寬度求極小，得到最佳寬度與最低能量約 hbar 乘 omega 的一半量級。
Minimizing over width gives the zero-point scale.

精確解給出恰好二分之一 hbar omega，估算的數量級與係數都接近，顯示不確定性論證可靠。
The estimate matches the exact ground energy scale.

單位檢查：hbar 乘角頻率量綱為能量，正確。
Planck constant times angular frequency is energy.

極限情況：頻率趨近零時零點能趨近零，振子退化為自由粒子。
Zero frequency recovers a free particle.

### 3. 高斯波包的不確定性驗證

第一步寫下歸一化高斯波函數，寬度參數決定位置分佈標準差。
Write the normalized Gaussian with width parameter.

第二步計算位置方差，得到位置不確定度等於寬度參數除以根號二。
Compute the position variance from the Gaussian integral.

第三步傅里葉變換仍是高斯，動量不確定度等於 hbar 除以根號二倍寬度。
The Fourier transform is also Gaussian with reciprocal width.

第四步兩者乘積恰好等於 hbar 的一半，飽和不確定性下界。
The product saturates the uncertainty bound exactly.

單位檢查：位置不確定度單位米，動量單位千克米每秒，乘積單位焦耳秒。
The product has units of action.

極限情況：寬度趨近零時動量不確定度發散，定域化需要無窮能量。
Perfect localization would require infinite energy spread.

### 4. 氫原子躍遷波長計算

第一步取初態主量子數二、末態主量子數一，能量差為十三點六乘四分之三電子伏特。
The energy difference between the second and first levels is about ten point two electronvolts.

第二步用光子能量等於普朗克常數乘頻率、波長等於光速除以頻率換算。
Convert energy difference to wavelength through the photon relation.

$$
\lambda = \frac{hc}{\Delta E} \approx \frac{1240 \ \text{eV nm}}{10.2 \ \text{eV}} \approx 122 \ \text{nm}
$$

符號說明：結果約一百二十二納米，屬紫外波段，是萊曼阿爾法線。
The line lies in the ultraviolet and is a key astronomical marker.

第三步檢查選擇定則：角量子數由一變零，改變一，電偶極躍遷允許。
The orbital number changes by one, so the dipole transition is allowed.

單位檢查：電子伏特納米除以電子伏特得納米，正確。
Energy units cancel leaving length.

極限情況：主量子數很大時相鄰能級間距趨近零，躍遷頻率趨近古典軌道頻率，符合對應原理。
Large quantum numbers recover classical orbital frequency.

### 5. 穿隧概率與掃描穿隧顯微鏡

第一步取勢壘高度減電子能量約四電子伏特，計算衰減常數約每埃一點零二。
A four-electronvolt barrier gives a decay constant near one inverse angstrom.

第二步勢壘寬度增加一埃，透射概率乘以指數負二點零四，約降至原來七分之一。
Increasing width by one angstrom cuts transmission by about a factor of seven.

第三步電流正比於透射概率，因此探針高度的微小變化造成電流大幅變化，可測原子級起伏。
Current sensitivity to height enables atomic-resolution imaging.

單位檢查：衰減常數單位每米，乘寬度後無量綱，適合作指數。
The exponent is dimensionless as required.

極限情況：寬度趨近零時透射趨近一，勢壘消失回到自由傳播。
Zero width recovers free propagation.

### 6. 包立矩陣本徵值與本徵向量

第一步寫下三個包立矩陣，確認它們都是厄米矩陣且平方等於單位矩陣。
Write the Pauli matrices and note each squares to the identity.

第二步由平方等於單位矩陣，本徵值平方等於一，本徵值只能是正負一。
Eigenvalues must square to one, so they are plus or minus one.

第三步求解本徵方程得到歸一化本徵向量，不同方向的本徵態是疊加關係。
Solve for normalized eigenvectors in each direction.

第四步驗證跡為零與行列式為負一，與本徵值正負一自洽。
Trace and determinant checks confirm consistency.

單位檢查：包立矩陣無量綱，乘 hbar 的一半後單位為角動量。
Multiplying by half of hbar gives angular momentum units.

極限情況：沿量度方向的本徵態量度結果確定，垂直方向結果各半概率。
Perpendicular measurement gives equal probabilities.

### 7. 變分法估計諧振子基態

第一步選高斯試探函數，寬度為可調參數，歸一化後計算能量期望值。
Choose a Gaussian trial state with adjustable width.

第二步動能期望值正比於寬度負平方，勢能期望值正比於寬度平方。
Kinetic and potential expectations scale oppositely with width.

第三步對參數求極小，得到最佳寬度與能量恰好等於精確基態能量。
Minimization recovers the exact ground energy because the trial form is exact.

這說明試探函數選得好時變分法可以非常精確，選得差時只給粗略上界。
A well-chosen trial function makes the bound tight.

單位檢查：能量期望值兩項單位都是焦耳。
Both expectation terms are energies.

極限情況：參數偏離最佳值時能量上界升高，永遠不低於真基態，符合變分原理。
Any other parameter gives a higher bound, never below the true value.

### 8. 斯塔克效應一階微擾判斷

第一步寫下微擾為電子電荷乘外電場乘位置坐標，方向取電場方向。
The perturbation is charge times field times coordinate along the field.

第二步基態波函數球對稱，位置坐標期望值因奇偶性為零，一階修正為零。
Parity makes the first-order shift vanish for the ground state.

第三步結論是基態斯塔克效應是二階的，能移正比於電場平方。
The ground-state Stark shift is quadratic in field strength.

第四步激發態有簡併，簡併子空間內矩陣元不為零，出現線性斯塔克效應。
Degenerate excited states show a linear Stark effect instead.

單位檢查：電荷乘電場乘長度量綱為能量，正確。
Charge times field times length is energy.

極限情況：電場趨近零時能移趨近零，回到無場能級。
Zero field recovers unperturbed levels.

### 9. 概率流與平面波

第一步寫下平面波波函數，振幅為常數，相位由波數與位置決定。
Write a plane wave with constant amplitude.

第二步代入概率流公式，虛部運算給出流密度等於速度乘概率密度。
Substitution gives current equal to velocity times density.

$$
j = \frac{\hbar k}{m} |A|^2 = v |A|^2
$$

符號說明：k 是波數，hbar 乘 k 是動量，除以質量是速度，物理意義清楚。
Momentum over mass is velocity, so the current interpretation is transparent.

第三步概率密度均勻分佈，連續性方程兩邊為零，定態條件滿足。
Uniform density satisfies the continuity equation trivially.

單位檢查：概率流單位是每平方米每秒，速度乘每立方米概率密度正好符合。
Units match probability per area per time.

極限情況：波數為零時流為零，靜止粒子不輸送概率。
Zero wavenumber gives zero current.

### 10. 兩費米子反對稱化證明

第一步設兩個費米子單粒子態分別為甲態與乙態，寫下反對稱組合。
Write the antisymmetrized two-particle state from two orbitals.

第二步若甲乙兩態相同，兩項完全抵消，總波函數恆為零。
Identical orbitals make the two terms cancel exactly.

第三步波函數為零意味概率處處為零，該狀態不存在，這就是不相容原理。
A vanishing wavefunction means the state does not exist.

第四步若兩態不同，反對稱組合歸一化後給出交換粒子變號的正確性質。
Distinct orbitals give a properly antisymmetric normalized state.

單位檢查：波函數歸一化要求全空間概率積分等於一，零波函數無法歸一化。
A zero wavefunction cannot be normalized, confirming exclusion.

極限情況：玻色子取對稱組合，相同態不抵消反而增強，對應受激輻射與凝聚現象。
Bosons use the symmetric combination and bunch into the same state.

```mermaid
pie title Measurement outcomes for equal superposition
  "Outcome up" : 50
  "Outcome down" : 50
```

上圖以圓餅圖顯示等幅疊加態的量度概率各半，這是玻恩規則最簡單的例子。
Equal amplitudes give equal outcome probabilities.

## 一頁總結 / One-Page Summary

量子力學用希爾伯特空間向量描述狀態，用厄米算子描述可觀測量，用玻恩規則連接幅與概率。
States are vectors, observables are operators, and amplitudes squared give probabilities.

薛定諤方程支配演化，定態給出能級，邊界條件決定能級離散還是連續。
The Schrödinger equation governs evolution and boundary conditions shape spectra.

一維勢、諧振子與氫原子是三大可解模型，穿隧、零點能與量子數概念都從中建立。
Wells, oscillators, and hydrogen build the core concepts and techniques.

角動量與自旋服從同一對易代數，全同粒子對稱性決定統計與元素週期表。
Angular momentum algebra and particle symmetry underlie atomic structure.

微擾、變分與半古典近似把可解模型推廣到真實系統，是研究工作的日常工具。
Approximation methods extend solvable models to real systems.

詮釋爭論不影響計算預測，但理解分歧有助於分清理論內容與哲學添加。
Interpretation debates do not change predictions but clarify what the theory says.

## 延伸閱讀 / Further Reading

- Griffiths and Schroeter, Introduction to Quantum Mechanics, 第三版，第一至六章與本課程對應最緊密。
Griffiths and Schroeter align closely with this course in the early chapters.

- Shankar, Principles of Quantum Mechanics, 第二版，形式主義與路徑積分講解深入清晰。
Shankar treats formalism and path integrals with depth and clarity.

- Sakurai and Napolitano, Modern Quantum Mechanics, 第三版，適合銜接研究所課程與自旋問題。
Sakurai bridges undergraduate and graduate treatments, especially for spin.

- Feynman, Leighton and Sands, The Feynman Lectures on Physics, 第三卷，以雙縫與振幅思想見長。
The Feynman lectures excel on amplitudes and double-slit reasoning.

- MIT OpenCourseWare 8.04 與 8.05 課程講義和習題，適合配合本檔案做計算練習。
Open courseware problem sets pair well with these notes for practice.
