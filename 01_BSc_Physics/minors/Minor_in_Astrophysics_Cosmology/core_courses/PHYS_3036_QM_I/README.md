# PHYS — Quantum Mechanics I (cross-listed)

> **HKUST PHYS 3036 | BSc quantum mechanics | Astrophysics and Cosmology minor**
> **中英雙語深度自學檔案：波函數、算子、一維勢能、角動量、氫原子與全同粒子**

## Course identity and scope 課程定位與範圍

HKUST lists PHYS 3036 as Quantum Mechanics I. The 2025–26 Spring course description covers basic properties of the Schrödinger equation; bound and scattering states in simple one-dimensional potentials; Hilbert-space and Dirac-bracket formulations; the three-dimensional equation; angular momentum; hydrogen wavefunctions; identical particles; spin and statistics; and multi-electron atoms and the periodic table. The listed coordinator is Ho Bun Chan. [1]

本檔位於天體物理與宇宙學副修的交叉列課程路徑。量子力學在此路徑直接支援原子能級、光譜線與原子結構的理解。以下內容依官方課程範圍建立，不把天體演化或宇宙學當成 PHYS 3036 的課堂主題。

MIT 8.04 可作為本科範圍的交叉參照。其 Spring 2016 綱要由波函數詮釋、薛丁格方程、Hermitian 算子和內積，延伸至一維勢能、諧振子、散射、角動量和氫原子。綱要列出的先修課是振動與波動。 [2]

### Verifiable learning outcomes 可核對的學習成果

1. Normalize a one-dimensional wavefunction and calculate interval probabilities using the Born rule. 正規化一維波函數，並以 Born 規則計算區間機率。
2. Solve the infinite square well and harmonic oscillator; distinguish bound-state spectra from scattering continua. 求解無限深方阱與諧振子，區分束縛態譜與散射連續譜。
3. Apply boundary matching to finite steps and barriers, then calculate reflection, transmission and tunnelling estimates. 對有限階梯與位壘套用邊界匹配，計算反射、透射與穿隧估算。
4. Use bras, kets, inner products and Hermitian operators to calculate expectation values and measurement probabilities. 用左矢、右矢、內積及 Hermitian 算子計算期望值和量度機率。
5. Derive allowed angular-momentum quantum numbers and identify hydrogenic states and transition energies. 推導角動量量子數，辨認類氫原子態及躍遷能量。
6. Explain how exchange symmetry constrains identical-particle states and how electron spin enters multi-electron atoms. 說明交換對稱如何限制全同粒子態，以及電子自旋如何進入多電子原子。

**Prerequisite chain / 先修脈絡.** The cited HKUST description states course topics, not prerequisites. Students need calculus, complex numbers, ordinary differential equations, linear algebra and classical waves to work through the mathematics. MIT 8.04 explicitly expects prior vibrations-and-waves study. [1] [2]

## 問題 1：五個核心心智模型  Five mental models

### M1. A quantum state is an amplitude-bearing vector

A pure state is a normalized vector $|\psi\rangle$ in a complex Hilbert space. In position representation, $\psi(x,t)=\langle x|\psi(t)\rangle$ is an amplitude, while $|\psi(x,t)|^2dx$ is the probability in an interval $dx$. The normalization condition is $\int_{-\infty}^{\infty}|\psi|^2dx=1$. Probabilities are not amplitudes: amplitudes for coherent alternatives add before the modulus is squared. Max Born proposed the probability interpretation in 1926. [3]

純態係複數 Hilbert 空間中的已正規化向量。位置波函數是振幅，不是粒子的經典軌跡。相干的兩條路徑先相加振幅，再取模平方，所以會出現干涉項。Born 於 1926 年提出波函數的機率詮釋。

**Scale check.** A constant normalized state in a box of length $L=1.00\,\mathrm{nm}$ has $|\psi|^2=1/L$. A segment of length $0.10\,\mathrm{nm}$ then has probability $0.10$. In one dimension $\psi$ has units $\mathrm{m}^{-1/2}$.

### M2. Boundary conditions select energies

For an infinite well on $0<x<L$, the stationary Schrödinger equation and $\psi(0)=\psi(L)=0$ admit only standing waves:

$$
\psi_n(x)=\sqrt{\frac{2}{L}}\sin\!\left(\frac{n\pi x}{L}\right),\qquad E_n=\frac{n^2\pi^2\hbar^2}{2mL^2},\quad n=1,2,\ldots .
$$

For an electron and $L=1.00\,\mathrm{nm}$, $E_1=0.376\,\mathrm{eV}$ and $E_2=1.50\,\mathrm{eV}$. The $n^2$ dependence follows from $k_n=n\pi/L$ and $E=\hbar^2k^2/(2m)$. Schrödinger's wave mechanics appeared in 1926. [4]

方阱量子化來自邊界條件，而非任意把能量切格。井長減半令能量升四倍，因為 $E\propto L^{-2}$。量子點可用這種尺度關係作初步理解，但真實材料有有限勢壘、有效質量及三維幾何。

### M3. Operators encode outcomes and their statistics

An observable is represented by a self-adjoint operator $\hat A$. If $\hat A|a_n\rangle=a_n|a_n\rangle$, its eigenvalues are possible ideal outcomes. For $|\psi\rangle=\sum_n c_n|a_n\rangle$, outcome $a_n$ occurs with probability $|c_n|^2$, and $\langle A\rangle=\langle\psi|\hat A|\psi\rangle=\sum_n a_n|c_n|^2$. Dirac's 1930 textbook made bra-ket notation a systematic language for states and transformations. [5]

算子的譜列出理想量度結果，態向量則決定其機率。若兩個算子不對易，一般不能同時為同一態指定它們的確定值。期望值是大量同樣制備之量度的平均，不一定是一次量度可得的值。

### M4. Unitary evolution preserves probability but changes relative phase

For a time-independent Hamiltonian, $|\psi(t)\rangle=U(t)|\psi(0)\rangle$ with $U(t)=e^{-i\hat Ht/\hbar}$. Since $U^\dagger U=I$, normalization is preserved. Relative phases of energy components evolve as $e^{-iE_nt/\hbar}$ and can change interference. NIST gives the exact SI value $\hbar=1.054571817\ldots\times10^{-34}\,\mathrm{J\,s}$. [6]

時間演化保留總機率，但不代表機率密度必定不變。不同能量成分累積不同相位，令位置分布可以改變。單一能量本徵態只累積整體相位，機率密度維持不變。

### M5. Symmetry and exchange organize allowed states

A central potential has rotational symmetry, so $[H,L^2]=[H,L_z]=0$. Simultaneous eigenstates have $L^2=l(l+1)\hbar^2$ and $L_z=m\hbar$, with $m=-l,\ldots,l$. Exchange symmetry separately requires identical boson states to be symmetric and identical fermion states antisymmetric. Heisenberg's 1926 work developed exchange-based quantum mechanics. [7]

中心勢的旋轉對稱令角動量成為有效分類量子數。交換對稱則限制多粒子態。電子是自旋 $1/2$ 費米子，反對稱性與 Pauli 不相容原理共同限制多電子原子佔據方式。

## 問題 2：三個根本分歧  Three documented disagreements

### DG1. What does the wavefunction represent?

**Position A — Copenhagen-style operational reading.** Bohr's 1928 complementarity account ties physical description to experimental arrangements and classical measurement records. Standard measurement rules assign outcomes using Born probabilities.

**Position B — Everett relative-state account.** Everett's 1957 proposal retains universal unitary evolution and represents measurement as correlations between observer and system. It avoids a fundamental collapse postulate; explaining observed single outcomes and probability requires further interpretation.

**Core tension.** These accounts use the same ordinary quantum predictions in standard settings but assign different ontological roles to the state and measurement. Copenhagen is not one unanimously fixed ontology; historical views differ. [8] [9]

**中文對照。** 哥本哈根式操作論重視實驗安排和可報告結果。Everett 相對態方案保留普適波函數的幺正演化，將量度描述為觀察者與系統的關聯。分歧在波函數及單一結果的地位，不是兩套已有不同常規預測的實驗定律。

### DG2. Are quantum probabilities fundamental or guided by hidden variables?

**Position A — standard quantum formalism.** Born probabilities predict outcome frequencies. The formalism does not assign simultaneous sharp values to all noncommuting observables, and interference and Bell-type correlations support its predictions.

**Position B — de Broglie–Bohm pilot-wave theory.** de Broglie proposed pilot waves in 1927; Bohm developed the theory in 1952. Particles have definite positions guided by the wavefunction. The theory is deterministic and explicitly nonlocal; in quantum equilibrium it reproduces standard nonrelativistic predictions.

**Core tension.** This is a dispute about ontology and probability. Bell's 1964 theorem rules out local hidden-variable accounts reproducing all quantum correlations; it does not rule out every hidden-variable theory. [10] [11]

**中文對照。** 標準形式以 Born 機率預測頻率。導波理論保留粒子位置和決定性演化，但具有非局域性。Bell 定理限制的是局域隱變量，不可誤述為所有隱變量理論都被否證。

### DG3. Is the Born rule a postulate or something to explain?

**Position A — Born rule as measurement postulate.** Born's 1926 rule $P(a_n)=|c_n|^2$ is the standard operational prescription. It yields normalized, experimentally testable outcome probabilities. [3]

**Position B — derive or reinterpret probability.** Everettian decision-theoretic arguments and envariance approaches seek to motivate the same rule from added assumptions. Objective-collapse models instead modify the dynamics and can predict departures in some regimes. These are distinct research programs, not a single rival theory.

**Core tension.** The rule is mathematically precise; the conceptual issue is why squared amplitudes govern experienced frequencies. Any derivation must state its assumptions, and any modified dynamics must specify testable consequences.

**中文對照。** Born 規則提供清晰可用的機率公式。不同詮釋嘗試說明公式的地位，客觀塌縮則可能修改動力學。比較時須分清數學處方、推導前提及可測的新效應。

## 問題 3：十個深度問題與解答  Ten questions with worked reasoning

### Q1. Why normalize a wavefunction?

**Answer / 解答.** The squared modulus is a probability density, so its integral over all space must equal one. For a non-normalized function $\phi$, set $\psi=\phi/\sqrt{\int|\phi|^2dx}$. Then $P(a<x<b)=\int_a^b|\psi|^2dx$. For the well ground state, $\int_0^L\sin^2(\pi x/L)dx=L/2$, which gives the normalization factor $\sqrt{2/L}$. The factor has the units needed to make $|\psi|^2$ a probability per length. Normalization gives a distribution, not a predetermined outcome. Born introduced the probability interpretation in 1926. [3]

**中文推理。** 正規化令全空間總機率為一。指定區間機率由 $|\psi|^2$ 積分求得，不能把振幅本身當機率。

### Q2. Why does the infinite well have $E_n\propto n^2/L^2$?

**Answer / 解答.** Inside the well, $-\hbar^2\psi''/(2m)=E\psi$. Sinusoidal solutions have $k=\sqrt{2mE}/\hbar$. The walls require $kL=n\pi$, so $E_n=\hbar^2n^2\pi^2/(2mL^2)$. Doubling $n$ quadruples energy; doubling $L$ reduces it by four. An electron in a $1.00\,\mathrm{nm}$ well has $E_1\approx0.376\,\mathrm{eV}$. Finite wells differ because the wavefunction penetrates beyond the walls. [2]

**中文推理。** 邊界迫使井內容納整數半波長。波數正比於 $n/L$，動能正比波數平方，故得 $n^2/L^2$。

### Q3. What changes when a state contains two energy eigenstates?

**Answer / 解答.** Start with $|\psi(0)\rangle=(|E_1\rangle+|E_2\rangle)/\sqrt2$. Evolution gives phases $e^{-iE_1t/\hbar}$ and $e^{-iE_2t/\hbar}$. Their relative phase changes at angular frequency $(E_2-E_1)/\hbar$. Energy probabilities remain one half because the Hamiltonian commutes with itself. An observable with off-diagonal matrix elements can still have an oscillating expectation. A single energy eigenstate gains only a global phase. This separates global phase from physically relevant relative phase.

**中文推理。** 能量機率不變，但相對相位持續演化。含非對角矩陣元素的觀測量可振盪；單一本徵態的整體相位不影響機率。

### Q4. What is the physical meaning of the uncertainty bound?

**Answer / 解答.** Robertson's relation is $\Delta A\Delta B\geq\frac12|\langle[A,B]\rangle|$. Since $[x,p]=i\hbar$, position and momentum satisfy $\Delta x\Delta p\geq\hbar/2$. The spreads refer to repeated measurements on identically prepared states. They are not merely errors caused by clumsy apparatus. A Gaussian can reach equality. If $\Delta x=1.00\,\mathrm{nm}$, then the lower momentum spread is $5.27\times10^{-26}\,\mathrm{kg\,m\,s^{-1}}$. The bound is a property of the state space and commutator.

**中文推理。** 這是同一制備態的測量分布寬度限制，不只是量測干擾。數值由 $\hbar/(2\Delta x)$ 得出。

### Q5. Why are hydrogen bound energies negative and proportional to $-1/n^2$?

**Answer / 解答.** Define zero energy for separated particles at infinite distance. A bound Coulomb state then has negative energy. Solving the Coulomb Schrödinger equation gives $E_n\approx-13.6\,\mathrm{eV}/n^2$ for ordinary hydrogen. The ground state requires $13.6\,\mathrm{eV}$ to ionize. The simple nonrelativistic Coulomb model depends only on $n$; fine structure, Lamb shift, hyperfine splitting and reduced-mass effects refine it. The official course includes hydrogen wavefunctions, linking central potentials to atomic spectra. [1] [2]

**中文推理。** 無限遠的自由粒子定為零能，束縛態低於零。基態需吸收約 13.6 eV 才電離；精細結構等效應超出簡單模型。

### Q6. Why is orbital magnetic quantum number $m$ an integer?

**Answer / 解答.** In spherical coordinates, $L_z=-i\hbar\partial_\phi$. The eigenvalue equation gives $\Phi(\phi)=Ce^{im\phi}$. A scalar orbital wavefunction must be single-valued under $\phi\to\phi+2\pi$, which requires $e^{2\pi im}=1$. Thus $m$ is an integer. For fixed $l$, ladder operations allow $m=-l,-l+1,\ldots,l$. Spin states transform differently from scalar orbital wavefunctions, so this argument should not be copied uncritically to spinors.

**中文推理。** 軌道角向函數旋轉一整圈須回到同一值，因此 $m$ 為整數。自旋的旋轉性質另由 spinor 描述。

### Q7. How does exchange symmetry constrain two-electron states?

**Answer / 解答.** Identical electrons are fermions, so exchanging their labels changes the total state by a minus sign. The total state is the product of spatial and spin parts. Two electrons in the same spatial orbital have a symmetric spatial factor, so their spin factor must be antisymmetric. The antisymmetric spin singlet is $(|\uparrow\downarrow\rangle-|\downarrow\uparrow\rangle)/\sqrt2$. A symmetric triplet cannot accompany that same symmetric spatial state. This is the state-level basis of Pauli exclusion; real atomic energy ordering also depends on interactions.

**中文推理。** 同一軌域的空間部分對稱，所以自旋部分必須反對稱，令完整電子態符合費米子交換規則。

### Q8. How does barrier transmission depend on width?

**Answer / 解答.** For $V_0>E$, the wavefunction in a rectangular barrier has a decaying factor $e^{-\kappa x}$ where $\kappa=\sqrt{2m(V_0-E)}/\hbar$. If $\kappa a\gg1$, the transmission scales approximately as $e^{-2\kappa a}$. The exponent is dimensionless because $\kappa$ has units of inverse length. Increasing barrier width by $\Delta a$ changes the leading factor by $e^{-2\kappa\Delta a}$. This sensitivity supports the operation of scanning tunnelling microscopes. Boundary matching determines the prefactor and exact transmission. [2]

**中文推理。** 振幅在禁阻區指數衰減，穿隧機率約為其平方。厚位壘公式給出尺度，不是任何能量下的精確透射率。

### Q9. Why diagonalize perturbation in a degenerate subspace?

**Answer / 解答.** Non-degenerate first-order corrections contain denominators $E_n^{(0)}-E_m^{(0)}$. Within a degenerate subspace this difference is zero. That signals that the original basis is not selected by the perturbation. Construct $W_{ij}=\langle i|H'|j\rangle$ in that subspace, then diagonalize $W$. Its eigenvalues are the first-order energy shifts; eigenvectors identify the combinations selected by the perturbation. The linear Stark effect in hydrogen's degenerate $n=2$ manifold is a standard example.

**中文推理。** 零分母表示非簡併公式不能直接使用。先對角化簡併子空間中的微擾矩陣，再讀出能移和新本徵態。

### Q10. How can hydrogen lines support astrophysics, and what else is needed?

**Answer / 解答.** A transition obeys $|\Delta E|=h\nu=hc/\lambda$. Hydrogen's $2\to1$ line releases about $10.2\,\mathrm{eV}$ and has rest wavelength $121.6\,\mathrm{nm}$. Astronomers compare measured features with laboratory wavelengths and account for redshift. A line alone does not determine total abundance or temperature: populations, ionization, radiative transfer and instrument response affect intensity. The course supplies atomic transition physics that later astrophysics uses as input; it is not itself a full stellar-atmosphere analysis.

**中文推理。** 原子能階差提供靜止譜線波長。要推斷天體狀況，還要處理紅移、激發與電離平衡及輻射傳輸。

## 深入 1：Born 機率、干涉與機率流  Probability and current

For a one-dimensional state, $\rho=|\psi|^2$ is probability density with units $\mathrm{m^{-1}}$. The interval probability is $P(a,b)=\int_a^b\rho dx$. For coherent alternatives $\psi=\psi_1+\psi_2$,

$$
|\psi_1+\psi_2|^2=|\psi_1|^2+|\psi_2|^2+2\operatorname{Re}(\psi_1^*\psi_2).
$$

交叉項造成干涉。若替代路徑失去相干，應使用混合態描述，不能把混合機率當作仍有固定相位的單一振幅。Born 1926 年的機率詮釋把振幅與可觀測頻率連接起來。 [3]

The Schrödinger equation implies $\partial_t|\psi|^2+\partial_xj=0$, where

$$
j=\frac{\hbar}{m}\operatorname{Im}\!\left(\psi^*\frac{\partial\psi}{\partial x}\right).
$$

For $\psi=Ae^{i(kx-\omega t)}$, current is $j=(\hbar k/m)|A|^2$. Since $p=\hbar k$, this is velocity times probability density. Probability in a region changes only through flux across its boundary.

**Derivation / 推導.** Multiply the time-dependent equation by $\psi^*$, subtract the complex-conjugate equation multiplied by $\psi$, and rewrite the second-derivative difference as a spatial derivative. For a real potential, potential terms cancel. The remainder is the continuity equation. This is a conservation law for probability, not a claim that the particle is a classical fluid parcel.

## 深入 2：束縛態、散射態與邊界匹配  Bound and scattering states

An infinite well forces the wavefunction to vanish at its walls. A finite well permits nonzero evanescent tails outside. At a finite step without a delta singularity, both $\psi$ and $d\psi/dx$ are continuous. Matching these conditions yields transcendental bound-state equations. When energy exceeds the asymptotic potential, scattering states have incident, reflected and transmitted components.

無限深阱和有限深阱不能混用邊界條件。有限勢能處波函數與一階導數連續；無限高牆則直接施加節點條件。束縛態可正規化，散射態常採用連續譜正規化。

For a real, static one-dimensional potential with one incident channel, flux conservation gives $R+T=1$. In a barrier of height excess $1.0\,\mathrm{eV}$, an electron has $\kappa\approx5.1\,\mathrm{nm^{-1}}$. At width $a=0.50\,\mathrm{nm}$, the thick-barrier factor $e^{-2\kappa a}\approx0.006$. Interface matching supplies the prefactor, so this is a scale estimate.

```mermaid
graph TD
    Pot[Potential V x in joules] --> Compare{Compare E with V}
    Compare -->|Below well edge| Bound[Bound state; normalize over space]
    Compare -->|Above asymptote| Scatter[Scattering state; incident and outgoing waves]
    Bound --> Walls{Boundary condition}
    Walls -->|Infinite wall| Nodes[Psi equals zero at wall]
    Walls -->|Finite step| Match[Match psi and derivative]
    Match --> Discrete[Discrete allowed energies]
    Scatter --> Currents[Calculate probability currents]
    Currents --> Conservation[R plus T equals one]
    Discrete --> Box[Infinite well E scales as n squared over L squared]
```

## 深入 3：Hilbert 空間、測量與時間演化  State-space formalism

A ket $|\psi\rangle$ is a vector; its bra $\langle\psi|$ is its dual. The inner product $\langle\phi|\psi\rangle$ is a complex amplitude. A complete orthonormal basis obeys $\sum_n|n\rangle\langle n|=I$. Thus $c_n=\langle n|\psi\rangle$ and $\sum_n|c_n|^2=1$.

左矢與右矢提供不依賴座標基底的表示。完備關係允許態展開至任意完備正交基底；換基底改變分量，不改變物理態。

A self-adjoint operator has real spectral values. The expectation is $\langle A\rangle=\langle\psi|A|\psi\rangle$, while the variance is $\Delta A^2=\langle(A-\langle A\rangle)^2\rangle$. The Robertson bound is $\Delta A\Delta B\geq\frac12|\langle[A,B]\rangle|$. For position and momentum, $[x,p]=i\hbar$ and $\Delta x\Delta p\geq\hbar/2$.

For a time-independent Hamiltonian, $U(t)=e^{-iHt/\hbar}$. In its energy basis, $|\psi(t)\rangle=\sum_nc_ne^{-iE_nt/\hbar}|E_n\rangle$. Energy probabilities remain constant, while relative phases evolve at $(E_n-E_m)/\hbar$.

```mermaid
sequenceDiagram
    participant Prep as State preparation
    participant Sys as Quantum system
    participant Evol as Unitary evolution
    participant Apparatus as Measurement apparatus
    participant Record as Outcome record
    Prep->>Sys: prepare normalized ket psi
    Sys->>Evol: specify Hamiltonian H in joules
    Evol->>Sys: apply U of t equals exp minus iHt over hbar
    Sys->>Apparatus: couple observable A
    Apparatus->>Record: record a_n with probability modulus c_n squared
```

此流程圖區分態制備、模型中的幺正演化和記錄測量結果。詮釋對測量更新的實在地位有分歧，但標準理論的結果機率計算相同。

## 深入 4：角動量、氫原子與天體光譜  Angular momentum and hydrogen

Orbital angular momentum obeys $[L_x,L_y]=i\hbar L_z$ and cyclic permutations. Also $[L^2,L_z]=0$, so states can be labelled by $l,m$. Their eigenvalues are $L^2=l(l+1)\hbar^2$ and $L_z=m\hbar$. Spherical harmonics $Y_{lm}(\theta,\phi)$ describe angular dependence.

軌道角動量三個分量不能同時確定，但 $L^2$ 和 $L_z$ 可以同時對角化。氫原子分離解是徑向函數和球諧函數的乘積，並由 $n,l,m$ 標記。

For a hydrogenic ion with nuclear charge $+Ze$, the infinite-nuclear-mass nonrelativistic levels are $E_n\approx-13.6Z^2\,\mathrm{eV}/n^2$. Real hydrogen uses the electron–proton reduced mass and has further corrections. Photon transitions satisfy $|\Delta E|=h\nu=hc/\lambda$. The hydrogen $2\to1$ transition releases $10.2\,\mathrm{eV}$ and has vacuum wavelength about $121.6\,\mathrm{nm}$.

天文光譜儀量度強度對波長的分布。譜線辨識依靠實驗室躍遷波長；線強度的解讀還須考慮能階佔據、電離、輻射傳輸與儀器響應。宇宙紅移遵守 $1+z=\lambda_{obs}/\lambda_{rest}$，但紅移不是 PHYS 3036 量子形式主題。

```mermaid
stateDiagram-v2
    [*] --> n1s: ground state E = minus 13.6 eV
    n1s --> n2p: absorb 10.2 eV; allowed dipole transition
    n2p --> n1s: emit 10.2 eV; wavelength 121.6 nm
    n2p --> n3s: absorb 1.89 eV; delta l equals minus 1
    n3s --> n2p: emit photon; delta l equals minus 1
```

This depicts selected electric-dipole transitions, not every decay channel. Selection rules follow from angular momentum and parity of the transition operator.

## 深入 5：自旋、交換對稱與多電子原子  Spin and identical particles

An electron has $s=1/2$ and spin projections $m_s=\pm1/2$. Spin is intrinsic angular momentum, not a literal spinning charged sphere. Orbital angular momentum comes from spatial dependence; spin is an internal degree of freedom. Atomic angular momentum analysis combines both.

電子自旋與軌道角動量來源不同。兩者可耦合，但不應把自旋簡化為經典小球旋轉。

Identical boson states are symmetric under exchange; identical fermion states are antisymmetric. If two fermions occupied the same complete one-particle state, antisymmetrization would produce zero. This is the state-level content behind Pauli exclusion. For electrons, spatial and spin exchange symmetries combine to make the total state antisymmetric.

氫原子只有一個電子，Coulomb 方程可精確求解。多電子原子增加電子間排斥，需用中心場和近似方法。Pauli 原理限制軌域佔據；屏蔽和相互作用亦影響能量排序，因此不能把氫原子的 $1/n^2$ 譜直接套給所有電子。

```mermaid
classDiagram
    class IdenticalParticleState {
      +exchangeLabels()
      +spatialPart
      +spinPart
    }
    class Boson {
      +integerSpin
      +symmetricTotalState
    }
    class Fermion {
      +halfIntegerSpin
      +antisymmetricTotalState
    }
    class Electron {
      +spin = 1/2
      +charge = minus e
      +PauliConstraint
    }
    class AtomicOrbital {
      +n
      +l
      +m
      +spatialWavefunction
    }
    IdenticalParticleState <|-- Boson
    IdenticalParticleState <|-- Fermion
    Fermion <|-- Electron
    Electron --> AtomicOrbital : occupies with spin state
```

## 自測 1：正規化第一激發方阱態

**Question.** For $0<x<L$, let $\psi_2=A\sin(2\pi x/L)$. Find $A$ and the probability for $0<x<L/4$.

**Solution / 解答.** Normalization uses $|A|^2\int_0^L\sin^2(2\pi x/L)dx=1$. The integral equals $L/2$, so $A=\sqrt{2/L}$. The requested probability is $\frac2L\int_0^{L/4}\sin^2(2\pi x/L)dx=1/4$. The node at $L/2$ divides equal probability between the two halves. The calculation illustrates that probabilities are integrals of $|\psi|^2$.

中文檢核：先求正規化常數，再積分機率密度。波函數在中點有節點，不能假設密度均勻。

## 自測 2：計算兩結果量度的分布與期望值

**Question.** $|\psi\rangle=\sqrt{3/5}|a_1\rangle+\sqrt{2/5}|a_2\rangle$, with eigenvalues 1 and 4. Find probabilities and mean.

**Solution / 解答.** Born probabilities are $3/5$ and $2/5$, summing to one. The expectation is $(3/5)(1)+(2/5)(4)=11/5$. The expectation need not equal either possible outcome. The variance is $(3/5)(1-11/5)^2+(2/5)(4-11/5)^2=1.8$. This explicitly distinguishes outcome distribution from its mean.

中文檢核：期望值是多次量度平均，不一定是某次可量度本徵值。

## 自測 3：估計 $0.50\,\mathrm{nm}$ 電子方阱基態

**Question.** Use the infinite-well result for a $1.00\,\mathrm{nm}$ box to estimate the shorter box.

**Solution / 解答.** The $1.00\,\mathrm{nm}$ value is approximately $0.376\,\mathrm{eV}$. Since $E_1\propto L^{-2}$, halving length multiplies energy by four. The estimate is $1.50\,\mathrm{eV}$. It assumes an electron with free mass and infinitely high walls. A semiconductor device needs effective mass, finite barriers and three-dimensional geometry.

中文檢核：長度減半，能量增四倍。這是理想化尺度估算，不是器件精算。

## 自測 4：能量本徵態的機率密度會隨時間變嗎？

**Solution / 解答.** For $\psi_n(x,t)=\phi_n(x)e^{-iE_nt/\hbar}$, the exponential has unit modulus. Thus $|\psi_n|^2=|\phi_n|^2$ at every time. The ket changes by a phase, but probabilities do not. A superposition of different energies has evolving relative phases and can show time-dependent density. The distinction is global phase versus relative phase.

中文檢核：單一本徵態只有整體相位。疊加態的相對相位可改變干涉圖樣。

## 自測 5：列出 $l=2$ 的 $m$ 與 $L_z$

**Solution / 解答.** The allowed projections are $m=-2,-1,0,1,2$. Hence $L_z=m\hbar$. The squared magnitude is $L^2=l(l+1)\hbar^2=6\hbar^2$. Magnitude and one component are different observables. There are five projections for this fixed $l$.

中文檢核：$L^2=6\hbar^2$，$L_z$ 有五個值；不可把兩者混為一談。

## 自測 6：矩形位壘穿隧尺度

**Question.** Electron, $V_0-E=1.0\,\mathrm{eV}$ and $a=0.50\,\mathrm{nm}$: estimate the thick-barrier exponential.

**Solution / 解答.** $\kappa=\sqrt{2m_e(V_0-E)}/\hbar\approx5.1\,\mathrm{nm^{-1}}$. Therefore $2\kappa a\approx5.1$, and $e^{-2\kappa a}\approx0.006$. This factor is not the exact transmission coefficient; matching at both interfaces gives a prefactor. It explains strong sensitivity of tunnelling current to gap width.

中文檢核：厚位壘指數項給出尺度。完整透射率需匹配邊界。

## 自測 7：位置不確定度給出的動量下界

**Question.** Let $\Delta x=2.0\times10^{-10}\,\mathrm{m}$. Find the lower bound on $\Delta p$.

**Solution / 解答.** The bound is $\Delta p\geq\hbar/(2\Delta x)$. With $\hbar=1.054571817\times10^{-34}\,\mathrm{J\,s}$, it gives $2.64\times10^{-25}\,\mathrm{kg\,m\,s^{-1}}$. Units work because $\mathrm{J\,s}=\mathrm{kg\,m^2\,s^{-1}}$. This is a minimum, not a prediction of the actual spread. [6]

中文檢核：不確定關係提供下界，實際態可以有更大乘積。

## 自測 8：氫原子 Lyman-$\alpha$ 光子

**Solution / 解答.** $E_1=-13.6\,\mathrm{eV}$ and $E_2=-3.40\,\mathrm{eV}$. Emission energy is $10.2\,\mathrm{eV}$. Since $hc\approx1239.84\,\mathrm{eV\,nm}$, wavelength is $121.6\,\mathrm{nm}$. This is ultraviolet. An astronomical observation can be redshifted, so compare rest and observed wavelengths separately.

中文檢核：光子能量等於能階差的正值；天文波長須與靜止波長比較。

## 自測 9：同一空間軌域的兩個電子

**Solution / 解答.** The total state of two electrons must be antisymmetric under exchange. The same spatial orbital gives a symmetric spatial factor. Thus the spin factor must be antisymmetric, namely the singlet $(|\uparrow\downarrow\rangle-|\downarrow\uparrow\rangle)/\sqrt2$. A symmetric triplet cannot pair with that spatial state. This is a direct use of exchange symmetry.

中文檢核：空間部分對稱，自旋部分須反對稱，總態才符合費米子交換規則。

## 自測 10：簡併微擾為何先對角化？

**Solution / 解答.** The non-degenerate correction contains denominators $E_n^{(0)}-E_m^{(0)}$. Within an exactly degenerate subspace these are zero. The original basis is not selected by the perturbation. Construct the matrix $W_{ij}=\langle i|H'|j\rangle$ in that subspace and diagonalize it. Eigenvalues give first-order shifts; eigenvectors give the correct combinations. Hydrogen's $n=2$ Stark effect illustrates the method.

中文檢核：零分母代表非簡併公式不適用，先對角化簡併子空間內的微擾矩陣。

## Worked Python example 可執行數值例子

This NumPy program normalizes the first three infinite-well eigenfunctions and calculates their analytic energies. It uses SI units. Install with `python3 -m pip install numpy` if needed.

```python
import numpy as np

hbar = 1.054571817e-34  # J s, exact
m_e = 9.1093837139e-31  # kg, approximate
L = 1.0e-9              # m
x = np.linspace(0.0, L, 20001)

for n in (1, 2, 3):
    psi = np.sqrt(2.0 / L) * np.sin(n * np.pi * x / L)
    norm = np.trapezoid(np.abs(psi) ** 2, x)
    energy = (n * np.pi * hbar) ** 2 / (2.0 * m_e * L**2)
    print(f"n={n}, norm={norm:.8f}, E={energy / 1.602176634e-19:.6f} eV")
```

Expected energies are approximately $0.376$, $1.504$ and $3.384\,\mathrm{eV}$. The numerical norms approach one as the grid is refined. The elementary-charge conversion is exact in the SI.

## 課程解題決策流程  Course problem-solving flow

```mermaid
flowchart TD
    Start[Specify system potential units and observable] --> OneD{Stationary one-dimensional problem}
    OneD -->|Yes| Piecewise{Piecewise constant potential}
    Piecewise -->|Bound state| Bound[Match boundary conditions and normalize]
    Piecewise -->|Scattering| Scatter[Match incident reflected transmitted waves]
    OneD -->|No| Central{Spherically symmetric potential}
    Central -->|Yes| Angular[Separate radial equation and spherical harmonics]
    Angular -->|No| Basis[Choose Hilbert space basis and Hamiltonian]
    Bound --> Exact{Analytic solution available}
    Exact -->|Yes| Solve[Derive spectrum and check units]
    Exact -->|No| Numeric[Refine numerical grid or basis]
    Scatter --> Flux[Check probability current conservation]
    Angular --> Coulomb{Coulomb hydrogenic system}
    Coulomb -->|Yes| Hsolve[Use n l m and radial solution]
    Coulomb -->|No| Approx[Use perturbation or variational method]
    Basis --> Approx
```

A result is incomplete until normalization, dimensions and probability or flux conservation have been checked. Numerical solutions require convergence under grid or basis refinement.

## 5MM quick reference 五個模型速查

1. **State / 態:** add coherent amplitudes before probabilities; $\int|\psi|^2dx=1$ (Born 1926).
2. **Boundary / 邊界:** $k_n=n\pi/L$ gives $E_n\propto n^2/L^2$ (Schrödinger 1926).
3. **Measurement / 量度:** eigenvalues are outcomes; squared coefficients are probabilities (Born 1926; Dirac 1930).
4. **Evolution / 演化:** $U=e^{-iHt/\hbar}$ is unitary and preserves norm (Schrödinger 1926).
5. **Symmetry / 對稱:** rotations classify angular momentum; exchange constrains identical states (Heisenberg 1926).

## References

[1]: https://researchportal.hkust.edu.hk/en/courses/2025-26-spring-phys3036-quantum-mechanics-i/ "HKUST PHYS 3036 Quantum Mechanics I 2025 to 2026 Spring"
[2]: https://ocw.mit.edu/courses/8-04-quantum-physics-i-spring-2016/pages/syllabus/ "MIT OpenCourseWare 8.04 Quantum Physics I syllabus"
[3]: https://doi.org/10.1007/BF01397326 "Max Born Zur Quantenmechanik der Stoßvorgänge"
[4]: https://doi.org/10.1002/andp.19263840404 "Erwin Schrödinger Quantisierung als Eigenwertproblem"
[5]: https://archive.org/details/principlesofquan00dirarich "Paul A M Dirac The Principles of Quantum Mechanics"
[6]: https://physics.nist.gov/cgi-bin/cuu/Value?hbar "NIST CODATA reduced Planck constant"
[7]: https://doi.org/10.1007/BF01328377 "Werner Heisenberg Mehrkörperproblem und Resonanz in der Quantenmechanik"
[8]: https://doi.org/10.1098/rspa.1935.0082 "Niels Bohr Can quantum-mechanical description of physical reality be considered complete"
[9]: https://doi.org/10.1103/RevModPhys.29.454 "Hugh Everett Relative state formulation of quantum mechanics"
[10]: https://doi.org/10.1103/RevModPhys.38.447 "John S Bell On the problem of hidden variables in quantum mechanics"
[11]: https://doi.org/10.1103/PhysRev.85.166 "David Bohm A suggested interpretation of the quantum theory in terms of hidden variables"
