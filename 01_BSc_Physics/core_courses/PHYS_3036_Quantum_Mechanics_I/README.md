# PHYS 3036 Quantum Mechanics I 量子力學 I

## 課程定位 / Course Overview

量子力學是描述微觀世界的基礎理論，它改變了我們對狀態、量度與因果的理解方式。
Quantum mechanics is the fundamental theory describing the microscopic world, and it has changed the way we understand state, measurement, and causality.

古典物理認為粒子同時有確定位置與確定動量，軌道完全決定未來；量子物理則認為狀態是概率幅的疊加。
Classical physics holds that a particle simultaneously has a definite position and a definite momentum and that its trajectory completely determines the future; quantum physics, by contrast, holds that the state is a superposition of probability amplitudes.

本課程從薛定諤方程出發，學習一維勢阱、諧振子、氫原子、角動量與自旋等可精確求解的系統。
This course starts from the Schrödinger equation and studies exactly solvable systems such as one-dimensional potential wells, the harmonic oscillator, the hydrogen atom, angular momentum, and spin.

同時要掌握抽象形式主義，包括希爾伯特空間、算子、對易關係與不確定性原理，因為這是通往進階課程的語言。
At the same time, one must master the abstract formalism, including Hilbert space, operators, commutation relations, and the uncertainty principle, because this is the language that leads to advanced courses.

近似方法同樣重要，因為絕大多數真實系統沒有解析解，微擾論與變分法是日常研究工具。
Approximation methods are equally important, because the vast majority of real systems have no analytical solution, and perturbation theory and the variational method are everyday research tools.

學習時請時刻區分三層次：數學方程、物理預測與詮釋爭論，三者不要混為一談。
When studying, always distinguish three levels: mathematical equations, physical predictions, and interpretive debates, and do not confuse the three with one another.

本檔案以中英對照整理概念、推導與計算，配合 Griffiths 教材逐章自學效果最佳。
This file organises concepts, derivations, and calculations in Chinese-English parallel form, and it is most effective for self-study chapter by chapter alongside the Griffiths textbook.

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
The complete state of a system is described by a normalised vector; the overall phase has no physical meaning, while the relative phase determines interference.

疊加原理說兩個允許狀態的線性組合也是允許狀態，這是干涉與糾纏的根源。
The superposition principle says that a linear combination of two allowed states is also an allowed state, and this is the origin of interference and entanglement.

Dirac (1930) 的右矢記號把這種抽象結構寫得簡潔，並統一了不同表象。
Dirac's (1930) ket notation writes this abstract structure concisely and unifies the different representations.

遇到問題先問：狀態空間是甚麼，基底選哪一組，係數代表甚麼概率幅。
When encountering a problem, first ask: what is the state space, which basis is chosen, and what probability amplitudes do the coefficients represent?

### 2. 可觀測量是厄米算子 / Observables Are Hermitian Operators

每個可量度物理量對應一個厄米算子，本徵值是可能量度結果且必為實數。
Each measurable physical quantity corresponds to a Hermitian operator; the eigenvalues are the possible measurement outcomes and must be real numbers.

本徵態彼此正交，任意狀態可按本徵態展開，展開係數模平方是各結果概率。
Eigenstates are mutually orthogonal, an arbitrary state can be expanded in eigenstates, and the squared moduli of the expansion coefficients are the probabilities of the respective outcomes.

Born (1926) 提出概率詮釋，把波函數模平方連接到實驗計數頻率。
Born (1926) proposed the probability interpretation, connecting the squared modulus of the wavefunction to experimental counting frequencies.

這條規則使量子力學成為統計理論，單次結果不可預測但分佈精確可算。
This rule makes quantum mechanics a statistical theory: a single outcome is unpredictable, but the distribution can be calculated precisely.

### 3. 對易關係決定不確定性 / Commutation Determines Uncertainty

位置與動量算子不對易，因此不存在同時有確定位置與動量的狀態。
The position and momentum operators do not commute, so there is no state that simultaneously has a definite position and a definite momentum.

Heisenberg (1925) 從矩陣力學出發，後來不確定性關係成為量子力學的標誌。
Heisenberg (1925) started from matrix mechanics, and later the uncertainty relation became a hallmark of quantum mechanics.

不確定性不是儀器不夠精密，而是狀態本身的性質，傅里葉變換的寬度關係是其數學核心。
Uncertainty is not a matter of instruments not being precise enough, but a property of the state itself, and the width relation of the Fourier transform is its mathematical core.

零點能、原子穩定性與穿隧效應都可以從這個模型得到直觀理解。
Zero-point energy, atomic stability, and the tunnelling effect can all be understood intuitively from this model.

### 4. 時間演化是幺正的 / Time Evolution Is Unitary

孤立系統的狀態按薛定諤方程演化，總概率守恆，演化算子是幺正的。
The state of an isolated system evolves according to the Schrödinger equation, total probability is conserved, and the evolution operator is unitary.

Schrödinger (1926) 寫下波動力學方程，定態是能量本徵態，時間依賴只是相位因子。
Schrödinger (1926) wrote down the wave-mechanics equation; stationary states are energy eigenstates, and their time dependence is only a phase factor.

能量本徵值離散還是連續，取決於勢是束縛型還是散射型，以及邊界條件如何。
Whether the energy eigenvalues are discrete or continuous depends on whether the potential is of bound or scattering type, and on what the boundary conditions are.

對稱性與守恆律相連：哈密頓量與某算子對易，該物理量的期望值不隨時間改變。
Symmetry is connected with conservation laws: if the Hamiltonian commutes with a certain operator, the expectation value of that physical quantity does not change with time.

### 5. 全同粒子有對稱性要求 / Identical Particles Obey Symmetry Rules

玻色子總波函數對粒子交換對稱，費米子總波函數對交換反對稱。
The total wavefunction of bosons is symmetric under particle exchange, and the total wavefunction of fermions is antisymmetric under exchange.

Pauli (1925) 的不相容原理是費米子反對稱性的直接後果，決定了元素週期表結構。
Pauli's (1925) exclusion principle is a direct consequence of fermionic antisymmetry and determines the structure of the periodic table of the elements.

自旋與統計的聯繫在相對論量子場論中被證明，整數自旋是玻色子，半整數自旋是費米子。
The connection between spin and statistics is proved in relativistic quantum field theory: integer spin means bosons, and half-integer spin means fermions.

這個模型提醒我們，量子力學中粒子沒有古典身份標籤，交換不是新狀態。
This model reminds us that in quantum mechanics particles have no classical identity labels, and exchange is not a new state.

## 三個根本分歧 / Three Fundamental Disagreements

### 分歧一：哥本哈根詮釋與多世界詮釋 / Copenhagen versus Many-Worlds

哥本哈根派的最強論點是量度結果單一確定，波函數塌縮是實用且與實驗完全一致的規則。
The strongest argument of the Copenhagen school is that the measurement outcome is single and definite, and that wavefunction collapse is a practical rule completely consistent with experiment.

Bohr (1928) 強調互補性，認為古典概念是描述實驗裝置不可缺少的語言。
Bohr (1928) emphasised complementarity, holding that classical concepts are the indispensable language for describing experimental apparatus.

多世界派的最強論點是只需幺正演化一條規則，不必引入塌縮這個額外假設。
The strongest argument of the many-worlds school is that only one rule, unitary evolution, is needed, without introducing the additional assumption of collapse.

Everett (1957) 提出相對態詮釋，所有結果都在分支中實現，概率的意義成為主要難題。
Everett (1957) proposed the relative-state interpretation, in which all outcomes are realised in branches, and the meaning of probability becomes the main difficulty.

裁決是兩者在可檢驗預測上目前等價，選擇取決於對簡潔性與概率基礎的哲學偏好。
The verdict is that the two are currently equivalent in testable predictions, and the choice depends on philosophical preferences about simplicity and the foundations of probability.

考試與研究計算使用哪種詮釋都不影響答案，重要的是正確使用玻恩規則。
Whichever interpretation is used in examinations and research calculations does not affect the answer; what matters is using the Born rule correctly.

### 分歧二：隱變量與非定域性 / Hidden Variables and Nonlocality

隱變量派的最強論點是希望恢復確定性與定域實在，讓粒子時刻有確定性質。
The strongest argument of the hidden-variables school is the hope of restoring determinism and local reality, so that particles have definite properties at all times.

Bohm (1952) 的導波理論給出明確軌道，證明確定性詮釋在邏輯上可能，但必須是非定域的。
Bohm's (1952) pilot-wave theory gives definite trajectories and proves that a deterministic interpretation is logically possible, but it must be nonlocal.

Bell (1964) 證明任何定域隱變量理論都滿足某組不等式，而量子力學預言違反它。
Bell (1964) proved that any local hidden-variable theory satisfies a certain set of inequalities, whereas quantum mechanics predicts that they are violated.

實驗結果站在量子力學一邊，定域實在論被排除，非定域關聯是真實的。
Experimental results stand on the side of quantum mechanics: local realism is excluded, and nonlocal correlations are real.

裁決是隱變量若存在也必須是非定域的，糾纏關聯不能用古典共同原因解釋。
The verdict is that if hidden variables exist they must also be nonlocal, and entangled correlations cannot be explained by a classical common cause.

### 分歧三：先學波動力學還是先學場論 / Wave Mechanics First versus Field Theory First

波動力學優先派的最強論點是數學門檻低，氫原子與勢阱問題能迅速建立物理直覺。
The strongest argument of the wave-mechanics-first school is that the mathematical threshold is low, and hydrogen-atom and potential-well problems can quickly build physical intuition.

場論優先派的最強論點是粒子數可變、相對論一致性與全同粒子在場論中自然得多。
The strongest argument of the field-theory-first school is that variable particle number, relativistic consistency, and identical particles are much more natural in field theory.

Dirac (1928) 的相對論方程預言反粒子，顯示單粒子圖像遲早必須讓位於場圖像。
Dirac's (1928) relativistic equation predicted antiparticles, showing that the single-particle picture must sooner or later give way to the field picture.

裁決是教學上先波動力學後場論更有效，但概念上應知道場才是更基本的描述。
The verdict is that pedagogically wave mechanics first and field theory afterwards is more effective, but conceptually one should know that the field is the more fundamental description.

本課程採取前者，同時在自旋與全同粒子處指出單粒子圖像的邊界。
This course adopts the former, while at the same time pointing out, in the parts on spin and identical particles, the boundaries of the single-particle picture.

## 十條深度理解問題 / Ten Deep Understanding Questions

1. 波函數為何必須連續、單值且平方可積？每個條件分別排除哪種非物理情形？
Why must the wavefunction be continuous, single-valued, and square-integrable? Which unphysical situation does each condition respectively exclude?

2. 無限深方阱能量為何正比於量子數平方而非一次方？這與駐波條件有何關係？
Why is the energy of the infinitely deep square well proportional to the square of the quantum number rather than to the first power? What relation does this have to the standing-wave condition?

3. 諧振子基態能量為何不能為零？請用不確定性原理估算並與精確值比較。
Why can the ground-state energy of the harmonic oscillator not be zero? Please estimate it using the uncertainty principle and compare it with the exact value.

4. 埃倫費斯特定理如何顯示量子期望值服從古典方程，古典極限還需要甚麼條件？
How does the Ehrenfest theorem show that quantum expectation values obey classical equations, and what further conditions does the classical limit require?

5. 氫原子基態能量十三點六電子伏特如何由電子質量、電荷與介電常數組合而成？
How is the hydrogen-atom ground-state energy of thirteen point six electronvolts composed from the electron mass, charge, and permittivity?

6. 角動量磁量子數為何必須是整數？請從波函數單值性論證而非背誦結論。
Why must the magnetic quantum number of angular momentum be an integer? Please argue from the single-valuedness of the wavefunction rather than reciting the conclusion.

7. 自旋二分之一粒子轉動三百六十度為何波函數變號，轉動七百二十度才回復？
Why does the wavefunction of a spin-one-half particle change sign when rotated through three hundred and sixty degrees, and recover only when rotated through seven hundred and twenty degrees?

8. 穿隧概率為何對勢壘寬度指數敏感？掃描穿隧顯微鏡如何利用這一點？
Why is the tunnelling probability exponentially sensitive to the barrier width? How does the scanning tunnelling microscope make use of this?

9. 簡併微擾論為何必須先在簡併子空間對角化，否則公式在哪裏發散？
Why must degenerate perturbation theory first diagonalise within the degenerate subspace, and otherwise where does the formula diverge?

10. 兩個費米子為何不能處於同一單粒子態？請用反對稱化波函數直接證明。
Why can two fermions not be in the same single-particle state? Please prove it directly using the antisymmetrised wavefunction.

## Deep Dive 1 公設與薛定諤方程 / Postulates and the Schrödinger Equation

量子力學公設可以濃縮為五句：狀態是向量，可觀測量是厄米算子，量度概率由玻恩規則給出，量度後狀態投影，孤立演化由薛定諤方程支配。
The postulates of quantum mechanics can be condensed into five sentences: the state is a vector, observables are Hermitian operators, measurement probabilities are given by the Born rule, after measurement the state is projected, and isolated evolution is governed by the Schrödinger equation.

$$
i \hbar \frac{\partial}{\partial t} |\psi(t)\rangle = \hat{H} |\psi(t)\rangle
$$

符號說明：i 是虛數單位，hbar 是約化普朗克常數，H 帽是哈密頓算子，右矢是狀態向量。
Symbol explanation: i is the imaginary unit, hbar is the reduced Planck constant, H-hat is the Hamiltonian operator, and the ket is the state vector.

定態分離變量後得到能量本徵方程，這是求束縛態能級的核心方程。
After separation of variables for stationary states one obtains the energy eigenvalue equation, which is the core equation for finding bound-state energy levels.

$$
\hat{H} \psi = E \psi, \qquad \hat{H} = -\frac{\hbar^2}{2m} \nabla^2 + V(\mathbf{r})
$$

符號說明：第一項是動能算子，第二項是勢能，E 是能量本徵值，單位為焦耳。
Symbol explanation: the first term is the kinetic-energy operator, the second term is the potential energy, and E is the energy eigenvalue, in units of joules.

概率密度是波函數模平方，概率流描述概率如何從一處流到另一處，兩者滿足連續性方程。
The probability density is the squared modulus of the wavefunction, the probability current describes how probability flows from one place to another, and the two satisfy the continuity equation.

$$
\rho = |\psi|^2, \qquad \mathbf{j} = \frac{\hbar}{m} \mathrm{Im}(\psi^* \nabla \psi), \qquad \frac{\partial \rho}{\partial t} + \nabla \cdot \mathbf{j} = 0
$$

符號說明：rho 是概率密度，j 是概率流密度，星號表示複共軛，Im 表示取虛部。
Symbol explanation: rho is the probability density, j is the probability current density, the asterisk denotes complex conjugation, and Im denotes taking the imaginary part.

Planck (1900) 提出能量量子化假設解釋黑體輻射，開啟了量子時代。
Planck (1900) proposed the energy-quantisation hypothesis to explain blackbody radiation, opening the quantum era.

Einstein (1905) 用光量子解釋光電效應，顯示量子化不只是物質的性質。
Einstein (1905) used light quanta to explain the photoelectric effect, showing that quantisation is not only a property of matter.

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
The figure above shows the main problem-solving flow: first judge the type of spectrum, then find the eigenstates, and finally calculate probabilities and compare them with experiment.

表象選擇是計算技巧而非物理選擇，位置表象適合勢能問題，動量表象適合自由粒子問題。
The choice of representation is a computational technique rather than a physical choice: the position representation suits potential-energy problems, and the momentum representation suits free-particle problems.

## Deep Dive 2 一維勢問題 / One-Dimensional Potentials

一維問題是訓練邊界條件技巧的最佳場地：無限阱、有限阱、階梯、勢壘與諧振子各有代表性。
One-dimensional problems are the best arena for training boundary-condition techniques: the infinite well, finite well, step, barrier, and harmonic oscillator are each representative.

無限深方阱中波函數在阱外為零，阱內是駐波，波長被阱寬量子化。
In an infinitely deep square well the wavefunction is zero outside the well and a standing wave inside the well, and the wavelength is quantised by the well width.

$$
E_n = \frac{n^2 \pi^2 \hbar^2}{2 m L^2}, \qquad \psi_n(x) = \sqrt{\frac{2}{L}} \sin\left(\frac{n \pi x}{L}\right)
$$

符號說明：n 是正整數，L 是阱寬，能量正比於 n 平方、反比於質量與阱寬平方。
Symbol explanation: n is a positive integer, L is the well width, and the energy is proportional to n squared and inversely proportional to the mass and the square of the well width.

有限深阱的束縛態在阱外指數衰減但不為零，能級由超越方程決定，束縛態數目有限。
The bound states of a finite-depth well decay exponentially outside the well but are not zero, the energy levels are determined by a transcendental equation, and the number of bound states is finite.

諧振子勢是拋物線，能級等間距，基態是高斯波包，階梯算子方法最優雅。
The harmonic-oscillator potential is a parabola, the energy levels are equally spaced, the ground state is a Gaussian wave packet, and the ladder-operator method is the most elegant.

$$
E_n = \left(n + \frac{1}{2}\right) \hbar \omega, \qquad \hat{a} |n\rangle = \sqrt{n} |n-1\rangle, \qquad \hat{a}^\dagger |n\rangle = \sqrt{n+1} |n+1\rangle
$$

符號說明：omega 是振子角頻率，a 是湮滅算子，a 匕首是產生算子，n 從零開始數。
Symbol explanation: omega is the oscillator angular frequency, a is the annihilation operator, a-dagger is the creation operator, and n is counted starting from zero.

階梯與勢壘問題研究散射，反射係數與透射係數之和等於一，穿隧是能量低於勢壘時仍有透射。
Step and barrier problems study scattering: the sum of the reflection coefficient and the transmission coefficient equals one, and tunnelling is transmission that still occurs when the energy is below the barrier.

$$
T \approx e^{-2 \kappa L}, \qquad \kappa = \frac{\sqrt{2 m (V_0 - E)}}{\hbar}
$$

符號說明：kappa 是勢壘內衰減常數，L 是勢壘寬度，指數依賴是穿隧的標誌。
Symbol explanation: kappa is the decay constant inside the barrier, L is the barrier width, and the exponential dependence is the signature of tunnelling.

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
The figure above shows the tunnelling process in time sequence; inside the barrier there is not a particle trajectory but a decaying probability amplitude.

量子點、量子阱雷射與快閃記憶體都是人造勢阱與穿隧的工程應用。
Quantum dots, quantum-well lasers, and flash memory are all engineering applications of artificial potential wells and tunnelling.

## Deep Dive 3 氫原子與角動量 / Hydrogen Atom and Angular Momentum

氫原子是三維問題的典範，球對稱勢使變量分離為徑向與角度兩部分。
The hydrogen atom is the paradigm of three-dimensional problems: the spherically symmetric potential separates the variables into radial and angular parts.

角度部分給出球諧函數，角量子數決定形狀，磁量子數決定取向。
The angular part gives the spherical harmonics; the orbital quantum number determines the shape, and the magnetic quantum number determines the orientation.

$$
\hat{L}^2 Y_{lm} = l(l+1) \hbar^2 Y_{lm}, \qquad \hat{L}_z Y_{lm} = m \hbar Y_{lm}
$$

符號說明：l 是角量子數，m 是磁量子數，取值在負 l 與正 l 之間的整數。
Symbol explanation: l is the orbital quantum number, m is the magnetic quantum number, and its values are the integers between negative l and positive l.

徑向方程給出能級只依賴主量子數，簡併度隨主量子數平方增長。
The radial equation gives energy levels depending only on the principal quantum number, and the degeneracy grows with the square of the principal quantum number.

$$
E_n = -\frac{m_e e^4}{2 (4\pi \epsilon_0)^2 \hbar^2} \frac{1}{n^2} = -\frac{13.6 \ \text{eV}}{n^2}, \qquad a_0 = \frac{4\pi \epsilon_0 \hbar^2}{m_e e^2}
$$

符號說明：a0 是玻爾半徑約零點五三埃，十三點六電子伏特是電離能。
Symbol explanation: a0 is the Bohr radius, about zero point five three angstroms, and thirteen point six electronvolts is the ionisation energy.

Bohr (1913) 的舊量子論先得到正確能級公式，完整的波動力學後來給出波函數與簡併結構。
Bohr's (1913) old quantum theory first obtained the correct energy-level formula, and complete wave mechanics later gave the wavefunctions and the degeneracy structure.

電偶極躍遷選擇定則要求角量子數改變一，原因是光子攜帶一份角動量。
The electric-dipole transition selection rule requires the orbital quantum number to change by one, because the photon carries one unit of angular momentum.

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
The figure above organises the physical properties controlled by each of the four quantum numbers; in an examination, first distinguish them clearly and then substitute into the formulae.

精細結構來自相對論修正與自旋軌道耦合，蘭姆位移則需要量子電動力學才能解釋。
Fine structure comes from relativistic corrections and spin-orbit coupling, whereas the Lamb shift requires quantum electrodynamics to explain it.

## Deep Dive 4 自旋與形式主義 / Spin and Formalism

自旋是內稟角動量，沒有古典對應物，自旋二分之一系統的狀態空間是二維的。
Spin is intrinsic angular momentum with no classical counterpart, and the state space of a spin-one-half system is two-dimensional.

包立矩陣是自旋算子的矩陣表示，本徵值為正負一，乘以 hbar 的一半得到自旋投影。
The Pauli matrices are the matrix representation of the spin operators; their eigenvalues are plus and minus one, and multiplying by half of hbar gives the spin projection.

$$
\hat{S}_i = \frac{\hbar}{2} \sigma_i, \qquad [\hat{S}_x, \hat{S}_y] = i \hbar \hat{S}_z
$$

符號說明：下標 i 代表三個空間方向，對易關係與軌道角動量完全相同。
Symbol explanation: the subscript i represents the three spatial directions, and the commutation relations are exactly the same as those of orbital angular momentum.

磁場中自旋能級分裂為兩條，拉莫爾進動頻率由磁矩與磁場決定，是核磁共振的基礎。
In a magnetic field the spin energy levels split into two, and the Larmor precession frequency is determined by the magnetic moment and the magnetic field, which is the basis of nuclear magnetic resonance.

一般不確定性關係由對易子期望值給出，位置動量情形只是特例。
The general uncertainty relation is given by the expectation value of the commutator, and the position-momentum case is only a special case.

$$
\Delta A \Delta B \geq \frac{1}{2} |\langle [\hat{A}, \hat{B}] \rangle|, \qquad [\hat{x}, \hat{p}] = i \hbar
$$

符號說明：Delta 表示標準差，右邊是對易子期望值模的一半。
Symbol explanation: Delta denotes the standard deviation, and the right-hand side is half the modulus of the expectation value of the commutator.

埃倫費斯特定理連接量子與古典，期望值的時間導數由對易子決定。
The Ehrenfest theorem connects quantum and classical physics: the time derivative of an expectation value is determined by a commutator.

$$
\frac{d}{dt} \langle \hat{A} \rangle = \frac{i}{\hbar} \langle [\hat{H}, \hat{A}] \rangle + \left\langle \frac{\partial \hat{A}}{\partial t} \right\rangle
$$

符號說明：尖括號是期望值，若算子與哈密頓量對易且無顯含時間，期望值守恆。
Symbol explanation: the angle brackets denote the expectation value; if an operator commutes with the Hamiltonian and has no explicit time dependence, its expectation value is conserved.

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
The figure above shows the transformation of a spin state under an applied pulse, and the single-qubit gate of quantum computing is exactly this kind of controlled rotation.

密度矩陣描述混合態與退相干，是從純態形式主義走向開放系統的橋樑。
The density matrix describes mixed states and decoherence, and is the bridge from the pure-state formalism to open systems.

## Deep Dive 5 近似方法 / Approximation Methods

微擾論處理哈密頓量可分成已知部分加小修正的情形，逐階計算能量與波函數修正。
Perturbation theory treats the case in which the Hamiltonian can be divided into a known part plus a small correction, calculating the energy and wavefunction corrections order by order.

$$
E_n^{(1)} = \langle n^{(0)} | \hat{H}' | n^{(0)} \rangle, \qquad E_n^{(2)} = \sum_{m \neq n} \frac{|\langle m^{(0)} | \hat{H}' | n^{(0)} \rangle|^2}{E_n^{(0)} - E_m^{(0)}}
$$

符號說明：上標括號數字是階數，H 撇是微擾，能量分母小則修正大，簡併時需特別處理。
Symbol explanation: the bracketed number in the superscript is the order, H-prime is the perturbation, a small energy denominator makes the correction large, and the degenerate case needs special treatment.

變分法用試探波函數給出基態能量上界，試探函數越接近真基態，上界越緊。
The variational method uses a trial wavefunction to give an upper bound on the ground-state energy; the closer the trial function is to the true ground state, the tighter the upper bound.

$$
E_0 \leq \frac{\langle \tilde{\psi} | \hat{H} | \tilde{\psi} \rangle}{\langle \tilde{\psi} | \tilde{\psi} \rangle}
$$

符號說明：波浪號表示試探態，調節參數使右邊最小，得到最佳估計。
Symbol explanation: the tilde denotes the trial state; adjust the parameters to minimise the right-hand side to obtain the best estimate.

WKB 近似適用於勢變化緩慢的情形，穿隧指數由勢壘下作用量積分決定。
The WKB approximation applies when the potential varies slowly, and the tunnelling exponent is determined by the action integral under the barrier.

含時微擾論給出躍遷速率，費米黃金規則是光譜線強度與衰變率的計算基礎。
Time-dependent perturbation theory gives transition rates, and Fermi's golden rule is the basis for calculating spectral-line intensities and decay rates.

$$
\Gamma_{i \to f} = \frac{2\pi}{\hbar} |\langle f | \hat{H}' | i \rangle|^2 \rho(E_f)
$$

符號說明：Gamma 是躍遷速率，rho 是末態態密度，矩陣元決定耦合強弱。
Symbol explanation: Gamma is the transition rate, rho is the density of final states, and the matrix element determines the strength of the coupling.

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
The figure above shows the relations between approximation methods and exact and numerical solutions; in practice they are often cross-checked against one another.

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
The timeline in the figure above shows that the theory changed from a hypothesis into a complete framework in a short span of just over twenty years, while the interpretive debates continue to this day.

選擇近似方法的原則是看小參數是甚麼：耦合弱用微擾，基態用變分，勢緩變用半古典。
The principle for choosing an approximation method is to look at what the small parameter is: use perturbation theory when the coupling is weak, the variational method for the ground state, and the semiclassical method when the potential varies slowly.

## 詳解 / Solutions

### 1. 無限阱基態與第一激發態能量

第一步取電子在寬度一納米的阱中，質量為電子質量。
Step one: take an electron in a well of width one nanometre, with mass equal to the electron mass.

第二步代入能量公式，基態量子數取一。
Step two: substitute into the energy formula, taking the ground-state quantum number to be one.

$$
E_1 = \frac{\pi^2 \hbar^2}{2 m_e L^2} \approx 0.38 \ \text{eV}
$$

符號說明：結果約零點三八電子伏特，與室溫熱能約零點零二六電子伏特相比大得多。
Symbol explanation: the result is about zero point three eight electronvolts, which is much larger than the room-temperature thermal energy of about zero point zero two six electronvolts.

第三步第一激發態量子數取二，能量為基態四倍，躍遷能量約一點一四電子伏特。
Step three: for the first excited state the quantum number is two, the energy is four times the ground-state energy, and the transition energy is about one point one four electronvolts.

單位檢查：hbar 平方除以質量與長度平方，量綱為能量。
Unit check: hbar squared divided by mass and length squared has the dimensions of energy.

極限情況：阱寬趨近無窮時能級間距趨近零，回到自由粒子連續譜。
Limiting case: when the well width approaches infinity, the energy-level spacing approaches zero, returning to the free-particle continuum.

### 2. 諧振子零點能的不確定性估算

第一步設位置不確定度為寬度參數，動量不確定度約 hbar 除以兩倍寬度。
Step one: let the position uncertainty be the width parameter, so the momentum uncertainty is about hbar divided by twice the width.

第二步總能量估計為動能項加勢能項，兩項分別正比於寬度負平方與寬度平方。
Step two: estimate the total energy as the kinetic-energy term plus the potential-energy term, the two terms being respectively proportional to the inverse square of the width and the square of the width.

第三步對寬度求極小，得到最佳寬度與最低能量約 hbar 乘 omega 的一半量級。
Step three: minimise with respect to the width to obtain the optimal width and a lowest energy of about the order of half of hbar times omega.

精確解給出恰好二分之一 hbar omega，估算的數量級與係數都接近，顯示不確定性論證可靠。
The exact solution gives exactly one-half hbar omega; both the order of magnitude and the coefficient of the estimate are close, showing that the uncertainty argument is reliable.

單位檢查：hbar 乘角頻率量綱為能量，正確。
Unit check: hbar times angular frequency has the dimensions of energy, which is correct.

極限情況：頻率趨近零時零點能趨近零，振子退化為自由粒子。
Limiting case: when the frequency approaches zero, the zero-point energy approaches zero and the oscillator degenerates into a free particle.

### 3. 高斯波包的不確定性驗證

第一步寫下歸一化高斯波函數，寬度參數決定位置分佈標準差。
Step one: write down the normalised Gaussian wavefunction, whose width parameter determines the standard deviation of the position distribution.

第二步計算位置方差，得到位置不確定度等於寬度參數除以根號二。
Step two: calculate the position variance to obtain that the position uncertainty equals the width parameter divided by the square root of two.

第三步傅里葉變換仍是高斯，動量不確定度等於 hbar 除以根號二倍寬度。
Step three: the Fourier transform is still a Gaussian, and the momentum uncertainty equals hbar divided by the square root of two times the width.

第四步兩者乘積恰好等於 hbar 的一半，飽和不確定性下界。
Step four: the product of the two is exactly equal to half of hbar, saturating the lower bound of the uncertainty relation.

單位檢查：位置不確定度單位米，動量單位千克米每秒，乘積單位焦耳秒。
Unit check: the position uncertainty is in metres, the momentum is in kilogram metres per second, and the product is in joule-seconds.

極限情況：寬度趨近零時動量不確定度發散，定域化需要無窮能量。
Limiting case: when the width approaches zero, the momentum uncertainty diverges, and localisation requires infinite energy.

### 4. 氫原子躍遷波長計算

第一步取初態主量子數二、末態主量子數一，能量差為十三點六乘四分之三電子伏特。
Step one: take the initial-state principal quantum number to be two and the final-state principal quantum number to be one; the energy difference is thirteen point six times three-quarters of an electronvolt.

第二步用光子能量等於普朗克常數乘頻率、波長等於光速除以頻率換算。
Step two: convert using the photon energy equalling Planck's constant times the frequency and the wavelength equalling the speed of light divided by the frequency.

$$
\lambda = \frac{hc}{\Delta E} \approx \frac{1240 \ \text{eV nm}}{10.2 \ \text{eV}} \approx 122 \ \text{nm}
$$

符號說明：結果約一百二十二納米，屬紫外波段，是萊曼阿爾法線。
Symbol explanation: the result is about one hundred and twenty-two nanometres, in the ultraviolet band, and is the Lyman-alpha line.

第三步檢查選擇定則：角量子數由一變零，改變一，電偶極躍遷允許。
Step three: check the selection rule: the orbital quantum number changes from one to zero, a change of one, so the electric-dipole transition is allowed.

單位檢查：電子伏特納米除以電子伏特得納米，正確。
Unit check: electronvolt-nanometres divided by electronvolts gives nanometres, which is correct.

極限情況：主量子數很大時相鄰能級間距趨近零，躍遷頻率趨近古典軌道頻率，符合對應原理。
Limiting case: when the principal quantum number is very large, the spacing between adjacent energy levels approaches zero and the transition frequency approaches the classical orbital frequency, in accordance with the correspondence principle.

### 5. 穿隧概率與掃描穿隧顯微鏡

第一步取勢壘高度減電子能量約四電子伏特，計算衰減常數約每埃一點零二。
Step one: take the barrier height minus the electron energy to be about four electronvolts, and calculate the decay constant to be about one point zero two per angstrom.

第二步勢壘寬度增加一埃，透射概率乘以指數負二點零四，約降至原來七分之一。
Step two: when the barrier width increases by one angstrom, the transmission probability is multiplied by the exponential of negative two point zero four, falling to about one-seventh of the original.

第三步電流正比於透射概率，因此探針高度的微小變化造成電流大幅變化，可測原子級起伏。
Step three: the current is proportional to the transmission probability, so a tiny change in probe height causes a large change in current, allowing atomic-scale undulations to be measured.

單位檢查：衰減常數單位每米，乘寬度後無量綱，適合作指數。
Unit check: the decay constant is in units of per metre, and after multiplying by the width it is dimensionless, suitable for use as an exponent.

極限情況：寬度趨近零時透射趨近一，勢壘消失回到自由傳播。
Limiting case: when the width approaches zero, the transmission approaches one, the barrier disappears, and free propagation is recovered.

### 6. 包立矩陣本徵值與本徵向量

第一步寫下三個包立矩陣，確認它們都是厄米矩陣且平方等於單位矩陣。
Step one: write down the three Pauli matrices and confirm that they are all Hermitian matrices whose squares equal the identity matrix.

第二步由平方等於單位矩陣，本徵值平方等於一，本徵值只能是正負一。
Step two: since the square equals the identity matrix, the square of an eigenvalue equals one, so the eigenvalues can only be plus or minus one.

第三步求解本徵方程得到歸一化本徵向量，不同方向的本徵態是疊加關係。
Step three: solve the eigenvalue equations to obtain the normalised eigenvectors; eigenstates in different directions are related by superposition.

第四步驗證跡為零與行列式為負一，與本徵值正負一自洽。
Step four: verify that the trace is zero and the determinant is negative one, which is self-consistent with eigenvalues of plus and minus one.

單位檢查：包立矩陣無量綱，乘 hbar 的一半後單位為角動量。
Unit check: the Pauli matrices are dimensionless, and after multiplying by half of hbar the units are those of angular momentum.

極限情況：沿量度方向的本徵態量度結果確定，垂直方向結果各半概率。
Limiting case: for an eigenstate along the measurement direction the measurement outcome is definite, while in a perpendicular direction the outcomes each have probability one-half.

### 7. 變分法估計諧振子基態

第一步選高斯試探函數，寬度為可調參數，歸一化後計算能量期望值。
Step one: choose a Gaussian trial function with the width as an adjustable parameter, and after normalisation calculate the energy expectation value.

第二步動能期望值正比於寬度負平方，勢能期望值正比於寬度平方。
Step two: the kinetic-energy expectation value is proportional to the inverse square of the width, and the potential-energy expectation value is proportional to the square of the width.

第三步對參數求極小，得到最佳寬度與能量恰好等於精確基態能量。
Step three: minimise with respect to the parameter to obtain the optimal width and an energy exactly equal to the exact ground-state energy.

這說明試探函數選得好時變分法可以非常精確，選得差時只給粗略上界。
This shows that when the trial function is well chosen the variational method can be very accurate, and when it is poorly chosen it gives only a rough upper bound.

單位檢查：能量期望值兩項單位都是焦耳。
Unit check: both terms of the energy expectation value are in joules.

極限情況：參數偏離最佳值時能量上界升高，永遠不低於真基態，符合變分原理。
Limiting case: when the parameter deviates from the optimal value, the energy upper bound rises and never falls below the true ground state, in accordance with the variational principle.

### 8. 斯塔克效應一階微擾判斷

第一步寫下微擾為電子電荷乘外電場乘位置坐標，方向取電場方向。
Step one: write the perturbation as the electron charge times the external electric field times the position coordinate, taking the direction along the electric field.

第二步基態波函數球對稱，位置坐標期望值因奇偶性為零，一階修正為零。
Step two: the ground-state wavefunction is spherically symmetric, the expectation value of the position coordinate is zero by parity, and the first-order correction is zero.

第三步結論是基態斯塔克效應是二階的，能移正比於電場平方。
Step three: the conclusion is that the ground-state Stark effect is second order, with the energy shift proportional to the square of the electric field.

第四步激發態有簡併，簡併子空間內矩陣元不為零，出現線性斯塔克效應。
Step four: the excited states are degenerate, the matrix elements within the degenerate subspace are non-zero, and a linear Stark effect appears.

單位檢查：電荷乘電場乘長度量綱為能量，正確。
Unit check: charge times electric field times length has the dimensions of energy, which is correct.

極限情況：電場趨近零時能移趨近零，回到無場能級。
Limiting case: when the electric field approaches zero, the energy shift approaches zero, returning to the field-free energy levels.

### 9. 概率流與平面波

第一步寫下平面波波函數，振幅為常數，相位由波數與位置決定。
Step one: write down the plane-wave wavefunction, whose amplitude is constant and whose phase is determined by the wavenumber and the position.

第二步代入概率流公式，虛部運算給出流密度等於速度乘概率密度。
Step two: substitute into the probability-current formula; the imaginary-part calculation gives the current density equal to the velocity times the probability density.

$$
j = \frac{\hbar k}{m} |A|^2 = v |A|^2
$$

符號說明：k 是波數，hbar 乘 k 是動量，除以質量是速度，物理意義清楚。
Symbol explanation: k is the wavenumber, hbar times k is the momentum, and dividing by the mass gives the velocity, so the physical meaning is clear.

第三步概率密度均勻分佈，連續性方程兩邊為零，定態條件滿足。
Step three: the probability density is uniformly distributed, both sides of the continuity equation are zero, and the stationary-state condition is satisfied.

單位檢查：概率流單位是每平方米每秒，速度乘每立方米概率密度正好符合。
Unit check: the probability current is in units of per square metre per second, and velocity times probability density per cubic metre matches exactly.

極限情況：波數為零時流為零，靜止粒子不輸送概率。
Limiting case: when the wavenumber is zero, the current is zero, and a stationary particle transports no probability.

### 10. 兩費米子反對稱化證明

第一步設兩個費米子單粒子態分別為甲態與乙態，寫下反對稱組合。
Step one: let the single-particle states of the two fermions be state A and state B respectively, and write down the antisymmetric combination.

第二步若甲乙兩態相同，兩項完全抵消，總波函數恆為零。
Step two: if states A and B are the same, the two terms cancel completely and the total wavefunction is identically zero.

第三步波函數為零意味概率處處為零，該狀態不存在，這就是不相容原理。
Step three: a wavefunction of zero means the probability is zero everywhere and that state does not exist; this is the exclusion principle.

第四步若兩態不同，反對稱組合歸一化後給出交換粒子變號的正確性質。
Step four: if the two states are different, the antisymmetric combination, after normalisation, gives the correct property of changing sign when the particles are exchanged.

單位檢查：波函數歸一化要求全空間概率積分等於一，零波函數無法歸一化。
Unit check: normalisation of the wavefunction requires the probability integral over all space to equal one, and a zero wavefunction cannot be normalised.

極限情況：玻色子取對稱組合，相同態不抵消反而增強，對應受激輻射與凝聚現象。
Limiting case: bosons take the symmetric combination, so identical states do not cancel but are instead enhanced, corresponding to stimulated emission and condensation phenomena.

```mermaid
pie title Measurement outcomes for equal superposition
  "Outcome up" : 50
  "Outcome down" : 50
```

上圖以圓餅圖顯示等幅疊加態的量度概率各半，這是玻恩規則最簡單的例子。
The figure above shows, in a pie chart, that the measurement probabilities of an equal-amplitude superposition state are half and half; this is the simplest example of the Born rule.

## 一頁總結 / One-Page Summary

量子力學用希爾伯特空間向量描述狀態，用厄米算子描述可觀測量，用玻恩規則連接幅與概率。
Quantum mechanics describes the state with a Hilbert-space vector, describes observables with Hermitian operators, and connects amplitudes with probabilities using the Born rule.

薛定諤方程支配演化，定態給出能級，邊界條件決定能級離散還是連續。
The Schrödinger equation governs evolution, stationary states give the energy levels, and the boundary conditions determine whether the energy levels are discrete or continuous.

一維勢、諧振子與氫原子是三大可解模型，穿隧、零點能與量子數概念都從中建立。
One-dimensional potentials, the harmonic oscillator, and the hydrogen atom are the three major solvable models, and the concepts of tunnelling, zero-point energy, and quantum numbers are all built from them.

角動量與自旋服從同一對易代數，全同粒子對稱性決定統計與元素週期表。
Angular momentum and spin obey the same commutation algebra, and identical-particle symmetry determines statistics and the periodic table of the elements.

微擾、變分與半古典近似把可解模型推廣到真實系統，是研究工作的日常工具。
Perturbation theory, the variational method, and the semiclassical approximation extend solvable models to real systems and are everyday tools of research work.

詮釋爭論不影響計算預測，但理解分歧有助於分清理論內容與哲學添加。
Interpretive debates do not affect calculational predictions, but understanding the disagreements helps to distinguish the content of the theory from philosophical additions.

## 延伸閱讀 / Further Reading

- Griffiths and Schroeter, Introduction to Quantum Mechanics, 第三版，第一至六章與本課程對應最緊密。
Griffiths and Schroeter, Introduction to Quantum Mechanics, third edition; chapters one to six correspond most closely to this course.

- Shankar, Principles of Quantum Mechanics, 第二版，形式主義與路徑積分講解深入清晰。
Shankar, Principles of Quantum Mechanics, second edition; the treatment of formalism and path integrals is in-depth and clear.

- Sakurai and Napolitano, Modern Quantum Mechanics, 第三版，適合銜接研究所課程與自旋問題。
Sakurai and Napolitano, Modern Quantum Mechanics, third edition; suitable for connecting to graduate courses and spin problems.

- Feynman, Leighton and Sands, The Feynman Lectures on Physics, 第三卷，以雙縫與振幅思想見長。
Feynman, Leighton and Sands, The Feynman Lectures on Physics, volume three; distinguished by its thinking on the double slit and amplitudes.

- MIT OpenCourseWare 8.04 與 8.05 課程講義和習題，適合配合本檔案做計算練習。
MIT OpenCourseWare 8.04 and 8.05 course lecture notes and exercises; suitable for doing calculation practice alongside this file.
