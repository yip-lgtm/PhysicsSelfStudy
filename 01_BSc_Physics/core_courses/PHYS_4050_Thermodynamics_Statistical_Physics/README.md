# PHYS 4050 — Thermodynamics & Statistical Physics 熱力學與統計物理

> Phase 1 BSc Core | HKUST PHYS 4050 | 3 credits | Classical Thermodynamics, Statistical Mechanics
> 古典熱力學與統計力學 · Bilingual deep-study notes 中英對照深度自學筆記

熱力學話你知乜嘢唔可以發生、乜嘢必須平衡；統計力學數微觀排列，話你知點解。

Thermodynamics tells you what cannot happen and what must balance;
statistical mechanics tells you why, by counting microscopic arrangements.

呢門學科係原子世界同你會遇到嘅每部引擎、雪櫃、恆星、化學反應之間嘅橋。

The subject is the bridge between the atomic world and every engine,
refrigerator, star, and chemical reaction you will ever meet.

歷史錨點包括 Carnot 1824 熱機、Clausius 1865 命名熵、
Boltzmann 1877 連結熵與概率、Gibbs 1876 系綜與勢、
Planck 1900 黑體輻射、Einstein 1907 固體比熱、Debye 1912 改進之、
Onsager 1944 解二維 Ising 模型，以及 Wilson 1971 重整化群。

Historical anchors include Carnot 1824 on heat engines, Clausius 1865
naming entropy, Boltzmann 1877 linking entropy to probability,
Gibbs 1876 on ensembles and potentials, Planck 1900 on black-body
radiation, Einstein 1907 on solid specific heat, Debye 1912 refining it,
Onsager 1944 solving the 2D Ising model, and Wilson 1971 on the
renormalisation group.

---

## 核心心智模型 Core Mental Models

### 核心心智模型 1：能量守恆 Energy Is Conserved

第一定律係冇例外嘅記賬：內能只因吸熱同對外做功而改變（此處用物理符號約定）。

The first law is bookkeeping with no exceptions: internal energy changes
only by heat in and work out (physics sign convention used here).

$$dU = \delta Q - \delta W, \qquad \delta W = P\,dV\ \text{(reversible 可逆)}$$

熱同功係路徑依賴嘅傳遞，唔係內容物；只有 $U$ 係態函數，所以佢哋用 $\delta$ 而唔係 $d$。

Heat and work are path-dependent transfers, not contents; only $U$ is a
state function, which is why $\delta$ replaces $d$ for them.

### 核心心智模型 2：熵不減 Entropy Does Not Decrease

第二定律俾時間方向：孤立系統總熵永不減少，等號只喺可逆時成立。

The second law gives time a direction: total entropy of an isolated
system never decreases, and equality holds only reversibly.

$$dS \geq \frac{\delta Q}{T}$$

每個真實過程都產生熵；工程好大程度上係喺任務容許下盡量少產生熵嘅藝術。

Every real process generates entropy; engineering is largely the art of
generating as little as the task allows.

### 核心心智模型 3：溫度係導數 Temperature Is a Derivative

溫度一般唔係平均動能；佢由固定體積同粒子數下熵對能量嘅響應定義。

Temperature is not average kinetic energy in general; it is defined by
how entropy responds to energy at fixed volume and particle number.

$$\frac{1}{T} = \left(\frac{\partial S}{\partial U}\right)_{V,N}$$

兩個熱接觸系統喺呢個導數相等時平衡，因為嗰時總熵最大。

Two systems in thermal contact equilibrate when this derivative matches,
because total entropy is then maximal.

有界能量系統如反轉自旋可以有負絕對溫度，而且比任何正溫度更熱。

Negative absolute temperatures exist for bounded-energy systems such as
inverted spins, and they are hotter than any positive temperature.

### 核心心智模型 4：熵即計數 Entropy Is Counting

Boltzmann 1877：熵係實現該宏觀態嘅微觀態數目嘅對數。

Boltzmann 1877: entropy is the logarithm of the number of microstates
realising the macrostate.

$$S = k_B \ln \Omega$$

對數令熵可加而微觀態數相乘，亦解釋平衡點解主導：佢擁有幾乎全部微觀態。

The logarithm makes entropy additive while microstate counts multiply,
and explains why equilibrium dominates: it owns almost all the microstates.

### 核心心智模型 5：配分函數即一切 The Partition Function Is Everything

Gibbs 1876：一旦知正則配分函數，所有熱力學量都可由微分得到。

Gibbs 1876: once the canonical partition function is known, every
thermodynamic quantity follows by differentiation.

$$Z = \sum_i e^{-\beta E_i}, \qquad \beta = \frac{1}{k_B T},
\qquad F = -k_B T \ln Z$$

所以計算 $Z$ 就係成場遊戲；對佢嘅近似就係呢門學科嘅歷史。

Computing $Z$ is therefore the whole game; approximations to it are the
history of the subject.

---

## 根本分歧 Fundamental Disagreements

### 根本分歧 1：唯象對統計 Phenomenological versus Statistical

Clausius 1865 同 Kelvin 將熱力學建成關於宏觀量嘅定律，唔依賴原子假設都成立。

Clausius 1865 and Kelvin built thermodynamics as laws about macroscopic
quantities, true regardless of atomic hypotheses.

Boltzmann 1877 同 Gibbs 1876 由微觀態計數推導同一啲定律，代價係概率假設。

Boltzmann 1877 and Gibbs 1876 derived the same laws from microstate
counting, at the price of probabilistic assumptions.

唯象派最強論點：呢啲定律捱過微觀物理每一次革命，由原子到量子場。

Strongest phenomenological argument: the laws survived every revolution
in microscopic physics, from atoms to quantum fields.

統計派最強論點：只有計數解釋到漲落、比熱，同第二定律點解係統計性而非絕對。

Strongest statistical argument: only counting explains fluctuations,
specific heats, and why the second law is statistical rather than absolute.

### 根本分歧 2：平衡對非平衡 Equilibrium versus Non-Equilibrium

平衡熱力學假設 $T$、$P$、$\mu$ 有定義且狀態不隨時間變；生命世界大部分三樣都違反。

Equilibrium thermodynamics assumes well-defined $T$, $P$, $\mu$ and
time-independent states; most of the living world violates all three.

非平衡理論研究梯度驅動嘅通量：近平衡有 Onsager 互易，遠離平衡冇普遍熵最大原理。

Non-equilibrium theory studies fluxes driven by gradients, with Onsager
reciprocity near equilibrium and no general entropy-maximum principle far from it.

分歧在於範圍：熱力學係終點嘅理論，定係同時係旅程嘅理論？

The disagreement is about scope: is thermodynamics a theory of endpoints,
or also of the journey?

### 根本分歧 3：三種統計 Three Statistics

Maxwell–Boltzmann 統計視粒子可分辨，喺稀薄古典極限 $n\lambda^3\ll1$ 成立。

Maxwell–Boltzmann statistics treats particles as distinguishable and
holds in the dilute classical limit $n\lambda^3 \ll 1$.

Bose–Einstein 統計管整數自旋玻色子，佢哋擠入共享態；
Fermi–Dirac 管半整數費米子，佢哋互相排斥。

Bose–Einstein statistics governs integer-spin bosons, which bunch into
shared states; Fermi–Dirac governs half-integer fermions, which exclude.

分野係波函數對稱性，係本學科最深嘅分類：一邊激光同凝聚體，另一邊金屬同白矮星。

The divide is wavefunction symmetry, the deepest classification in the
subject: lasers and condensates on one side, metals and white dwarfs on the other.

---

## 深度理解 Deep Understanding: Ten Questions

1. 點解 $dS\geq\delta Q/T$ 係不等式，幾時取等號？
   Why is $dS \geq \delta Q/T$ an inequality, and when does equality hold?
2. 點解 Carnot 效率 $1-T_c/T_h$ 係所有熱機嘅上界？
   Why is Carnot efficiency $1-T_c/T_h$ an upper bound on every heat engine?
3. $S=k_B\ln\Omega$ 點樣解決 Gibbs 混合悖論？
   How does $S=k_B\ln\Omega$ resolve the Gibbs mixing paradox?
4. 點解 $\ln Z$ 生成所有熱力學勢？
   Why does $\ln Z$ generate all thermodynamic potentials?
5. 點解 Maxwell–Boltzmann 速度分佈喺古典世界普適？
   Why is the Maxwell–Boltzmann velocity distribution universal classically?
6. 第二定律點樣同時間反演不變嘅微觀定律共存？
   How does the second law coexist with time-reversal-invariant microscopic laws?
7. 推導量子諧振子平均能量並解釋零點能。
   Derive the quantum harmonic oscillator mean energy and explain zero-point energy.
8. 點解費米氣體低溫 $C_V\propto T$ 而唔係常數？
   Why is Fermi-gas $C_V\propto T$ at low temperature, not constant?
9. 相變點分類，點解 Ehrenfest 方案唔完整？
   How are phase transitions classified, and why is the Ehrenfest scheme incomplete?
10. 點解一維 Ising 模型冇有限溫相變而二維有？
   Why does the 1D Ising model lack a finite-temperature transition while 2D has one?

---

## Deep Dive 1: First and Second Laws 第一定律與第二定律

| Law 定律 | Statement 陳述 | Mathematics 數學 | Use 用途 |
|---|---|---|---|
| Zeroth 第零 | Thermal equilibrium is transitive 熱平衡可傳遞 | $T_A=T_B=T_C$ | Thermometry 測溫 |
| First 第一 | Energy conserved 能量守恆 | $dU=\delta Q-\delta W$ | Engine analysis 引擎分析 |
| Second 第二 | Entropy non-decrease 熵不減 | $dS\geq\delta Q/T$ | Efficiency limits 效率極限 |
| Third 第三 | Absolute zero unattainable 絕對零度不可達 | $S\to k_B\ln g_0$ as $T\to0$ | Low-temperature limits 低溫極限 |

Carnot 循環——等溫膨脹、絕熱膨脹、等溫壓縮、絕熱壓縮，全部可逆——定效率天花板。

The Carnot cycle — isothermal expansion, adiabatic expansion, isothermal
compression, adiabatic compression, all reversible — sets the efficiency ceiling.

$$\eta_{\text{Carnot}} = 1 - \frac{T_c}{T_h}, \qquad
\mathrm{COP}_{\text{fridge}} = \frac{T_c}{T_h-T_c}$$

Carnot 1824 喺能量守恆都未成形之前已經搵到呢個界，只靠熱跌過溫差嘅推理。

Carnot 1824 found the bound before energy conservation was even formulated,
reasoning only about heat falling through a temperature difference.

```mermaid
graph TD
    A["Thermo problem 熱力學問題"] --> B{"Equilibrium states? 平衡態?"}
    B -->|Yes 是| C["Use equations of state 用狀態方程"]
    B -->|Cycle 循環| D["Apply first and second laws 用第一、第二定律"]
    B -->|Non-equilibrium 非平衡| E["Entropy generation and fluxes 熵產生與通量"]
    C --> F{"Process type 過程類型"}
    F -->|Isothermal 等溫| G["dU zero, Q equals W"]
    F -->|Adiabatic 絕熱| H["Q zero, dU equals minus W"]
    F -->|Isobaric 等壓| I["Q equals dH"]
    F -->|Isochoric 等容| J["Q equals dU"]
    D --> K["Identify reservoirs 識別熱源"]
    K --> L["Compare with Carnot bound 同 Carnot 界比較"]
```

真實循環——Otto、Diesel、Rankine——靠減少不可逆性接近個界：
摩擦、自由膨脹、有限溫差傳熱。

Real cycles — Otto, Diesel, Rankine — approach the bound by reducing
irreversibility: friction, unrestrained expansion, heat transfer across
finite temperature gaps.

## Deep Dive 2: Thermodynamic Potentials 熱力學勢

| Potential 勢 | Definition 定義 | Natural variables 自然變量 | Minimised at fixed 固定時最小化 |
|---|---|---|---|
| Internal energy 內能 $U$ | — | $S,V,N$ | $S,V$ |
| Enthalpy 焓 $H$ | $U+PV$ | $S,P,N$ | $S,P$ |
| Helmholtz free energy $F$ | $U-TS$ | $T,V,N$ | $T,V$ |
| Gibbs free energy $G$ | $U-TS+PV$ | $T,P,N$ | $T,P$ |
| Grand potential 巨勢 $\Omega_G$ | $U-TS-\mu N$ | $T,V,\mu$ | $T,V,\mu$ |

每個勢都係 Legendre 變換，將變量換成其共軛量，令平衡原理配合實驗室約束。

Each potential is a Legendre transform trading a variable for its
conjugate, so the equilibrium principle matches the laboratory constraint.

$$dG = -S\,dT + V\,dP + \mu\,dN
\;\Rightarrow\;
-\left(\frac{\partial S}{\partial P}\right)_T
= \left(\frac{\partial V}{\partial T}\right)_P$$

呢類 Maxwell 關係將不可量嘅熵導數轉成可量嘅膨脹係數。

Maxwell relations like this convert unmeasurable entropy derivatives into
measurable expansion coefficients.

```mermaid
graph TD
    A["Laboratory constraint 實驗約束"] --> B{"What is held fixed? 固定乜?"}
    B -->|T and V| C["Minimise F 最小化 F"]
    B -->|T and P| D["Minimise G 最小化 G"]
    B -->|S and V| E["Minimise U 最小化 U"]
    B -->|S and P| F["Minimise H 最小化 H"]
    B -->|T, V, mu| G["Minimise grand potential 最小化巨勢"]
    C --> H["Phase coexistence: equal F 相共存 F 相等"]
    D --> I["Chemical equilibrium: equal mu 化學平衡 mu 相等"]
    I --> J["Clausius-Clapeyron slope 克拉珀龍斜率"]
    I --> K["Mass action law 質量作用定律"]
```

應用：化學平衡 $\Delta G=-RT\ln K_{\text{eq}}$ 同電池電壓 $\Delta G=-nFE$，
係同一個 $G$ 喺做嘢。

Applications: $\Delta G=-RT\ln K_{\text{eq}}$ for chemical equilibrium and
$\Delta G=-nFE$ for battery voltage are the same $G$ at work.

## Deep Dive 3: Statistical Foundations 統計基礎

微觀態指定每個粒子；宏觀態只指定 $E,V,N$ 或 $T,V,N$；系綜係微觀態上嘅概率分佈。

A microstate specifies every particle; a macrostate specifies only
$E,V,N$ or $T,V,N$; an ensemble is a probability distribution over microstates.

| Ensemble 系綜 | Fixed 固定 | Potential 勢 | Setting 場景 |
|---|---|---|---|
| Microcanonical 微正則 | $E,V,N$ | $S=k_B\ln\Omega$ | Isolated 孤立 |
| Canonical 正則 | $T,V,N$ | $F=-k_BT\ln Z$ | Heat bath 熱浴 |
| Grand canonical 巨正則 | $T,V,\mu$ | $\Omega_G=-k_BT\ln\mathcal{Z}$ | Particle bath 粒子浴 |
| Isothermal–isobaric 等溫等壓 | $T,P,N$ | $G$ | Atmosphere 大氣壓 |

由 $Z$ 得矩：平均能量係對數導數，漲落係下一個導數。

From $Z$, moments follow: mean energy is a logarithmic derivative,
fluctuations are the next derivative.

$$\langle E\rangle = -\frac{\partial \ln Z}{\partial\beta}, \qquad
C_V = k_B\beta^2\frac{\partial^2\ln Z}{\partial\beta^2}
= \frac{\langle E^2\rangle-\langle E\rangle^2}{k_BT^2}$$

最後等式係漲落–響應關係嘅縮影：熱容就係能量漲落嘅量度。

The last equality is the fluctuation–response relation in miniature:
heat capacity measures energy fluctuations.

```mermaid
graph TD
    A["Choose ensemble 揀系綜"] --> B{"What is fixed? 固定乜?"}
    B -->|E, V, N| C["Microcanonical: count Omega 微正則數 Omega"]
    B -->|T, V, N| D["Canonical: sum Boltzmann factors 正則求和"]
    B -->|T, V, mu| E["Grand canonical 巨正則"]
    B -->|T, P, N| F["Isothermal-isobaric 等溫等壓"]
    C --> G["Maximise S 最大化 S"]
    D --> H["Minimise F 最小化 F"]
    E --> I["Minimise grand potential 最小化巨勢"]
    F --> J["Minimise G 最小化 G"]
    H --> K["Ideal gas, Einstein solid 理想氣體、Einstein 固體"]
```

理想氣體 $Z=(V/\lambda^3)^N/N!$，熱波長 $\lambda=h/\sqrt{2\pi m k_BT}$，
回復 $PV=Nk_BT$ 同 Sackur–Tetrode 熵。

For the ideal gas, $Z=(V/\lambda^3)^N/N!$ with thermal wavelength
$\lambda=h/\sqrt{2\pi m k_BT}$ recovers $PV=Nk_BT$ and the Sackur–Tetrode entropy.

## Deep Dive 4: Quantum Statistics 量子統計

| Distribution 分佈 | Mean occupation 平均佔據 | Particles 粒子 | Examples 例子 |
|---|---|---|---|
| Maxwell–Boltzmann | $e^{-\beta(\epsilon-\mu)}$ | Distinguishable / dilute 可分辨／稀薄 | Hot gas 熱氣體 |
| Bose–Einstein | $1/(e^{\beta(\epsilon-\mu)}-1)$ | Bosons 玻色子 | Photons, phonons, He-4 光子、聲子、氦-4 |
| Fermi–Dirac | $1/(e^{\beta(\epsilon-\mu)}+1)$ | Fermions 費米子 | Electrons, neutrons 電子、中子 |

兩種量子分佈都嚟自單態巨正則求和：費米子容許 $n=0,1$；玻色子容許 $n=0,1,2,\dots$

Both quantum distributions come from the grand-canonical sum over one
state: fermions allow $n=0,1$; bosons allow $n=0,1,2,\dots$

$$\langle n\rangle_{\text{FD}} = \frac{1}{e^{\beta(\epsilon-\mu)}+1},
\qquad
\langle n\rangle_{\text{BE}} = \frac{1}{e^{\beta(\epsilon-\mu)}-1}$$

Planck 1900 經驗地搵到光子情況；Bose 同 Einstein 提供解釋佢嘅統計。

Planck 1900 found the photon case empirically; Bose and Einstein supplied
the statistics that explained it.

```mermaid
graph TD
    A["Identical particles 全同粒子"] --> B{"Spin  自旋"}
    B -->|Integer 整數| C["Bose-Einstein 玻色-愛因斯坦"]
    B -->|Half-integer 半整數| D["Fermi-Dirac 費米-狄拉克"]
    B -->|Dilute limit 稀薄極限| E["Maxwell-Boltzmann"]
    C --> F{"Temperature 溫度"}
    F -->|Low 低| G["Condensation 凝聚"]
    F -->|Photon gas 光子氣體| H["Black-body law 黑體定律"]
    D --> I{"Temperature 溫度"}
    I -->|Zero 零溫| J["Fermi sea 費米海"]
    I -->|Low 低溫| K["Smearing near Fermi energy 費米能附近塗抹"]
    J --> L["Metals and white dwarfs 金屬與白矮星"]
    G --> M["Superfluids and BEC 超流與玻色凝聚"]
```

$T=0$ 時費米子填滿費米能 $\epsilon_F=\hbar^2(3\pi^2n)^{2/3}/(2m)$ 以下每態，
喺完全冇熱運動下產生簡併壓。

At $T=0$ fermions fill every state below the Fermi energy
$\epsilon_F=\hbar^2(3\pi^2n)^{2/3}/(2m)$, generating degeneracy pressure
with no thermal motion at all.

## Deep Dive 5: Phase Transitions and Critical Phenomena 相變與臨界現象

一階相變有潛熱、密度或熵不連續；連續相變有發散響應函數同相關長度。

First-order transitions have latent heat and discontinuous density or
entropy; continuous transitions have diverging response functions and
correlation length.

Ehrenfest 方案以 $G$ 邊階導數跳變分類，但真實臨界點顯示冪律奇異性，
唔止跳變——現代語言係臨界指數同普適性。

The Ehrenfest scheme classified by which derivative of $G$ jumps, but
real critical points show power-law singularities, not mere jumps —
the modern language is critical exponents and universality.

$$\frac{dP}{dT} = \frac{L}{T\,\Delta V}
\qquad\text{(Clausius–Clapeyron, first-order 一階)}$$

臨界點附近，約化溫度 $t=(T-T_c)/T_c$：
$\xi\sim|t|^{-\nu}$、$C\sim|t|^{-\alpha}$、$M\sim|t|^{\beta}$、$\chi\sim|t|^{-\gamma}$。

Near a critical point, with reduced temperature $t=(T-T_c)/T_c$:
$\xi\sim|t|^{-\nu}$, $C\sim|t|^{-\alpha}$, $M\sim|t|^{\beta}$,
$\chi\sim|t|^{-\gamma}$.

Wilson 1971 證明指數只取決於維度、對稱性同相互作用程——磁體同流體共享普適類。

Wilson 1971 showed exponents depend only on dimension, symmetry, and
interaction range — magnets and fluids share universality classes.

```mermaid
graph TD
    A["Phase diagram 相圖"] --> B{"Boundary type 邊界類型"}
    B -->|First-order line 一階線| C["Clausius-Clapeyron applies 適用克拉珀龍"]
    B -->|Critical point 臨界點| D["Scaling laws 標度律"]
    C --> E["Latent heat and coexistence 潛熱與共存"]
    D --> F["Critical exponents 臨界指數"]
    F --> G["Mean field: beta one half 平均場 beta 二分一"]
    F --> H["2D Ising exact: beta one eighth 二維 Ising 精確 beta 八分一"]
    F --> I["3D Ising: beta about 0.326 三維 Ising beta 約 0.326"]
    G --> J["Universality class 普適類"]
    H --> J
    I --> J
    A --> K["Triple point 三相點"]
    A --> L["Supercritical fluid 超臨界流體"]
```

Landau 1937 平均場理論喺四維以上精確、其他地方定性正確；漲落提供修正。

Landau 1937 mean-field theory is exact above four dimensions and
qualitatively right elsewhere; fluctuations supply the corrections.

---

## 詳解 Solutions to the Ten Questions

### 詳解 1：熵不等式與等號條件

系統加環境嘅熵變非負；系統得到 $\delta Q$ 時環境失去 $\delta Q/T$。

Entropy change of the system plus surroundings is non-negative; the
surroundings lose $\delta Q/T$ when the system gains $\delta Q$.

$$dS_{\text{total}} = dS - \frac{\delta Q}{T} \geq 0
\;\Rightarrow\; dS \geq \frac{\delta Q}{T}$$

等號要求可逆路徑：準靜態、冇摩擦、只跨無窮小溫差傳熱。

Equality requires a reversible path: quasi-static, no friction, heat
transfer across infinitesimal temperature differences only.

多出嘅 $dS-\delta Q/T$ 係過程內部產生嘅熵。

The excess $dS-\delta Q/T$ is entropy generated inside the process.

### 詳解 2：Carnot 上界證明

假設有引擎喺同一對熱源之間贏 Carnot 效率。

Suppose an engine beat Carnot efficiency between the same reservoirs.

將佢正向運行產功，用部分功驅動 Carnot 雪櫃逆行，組合就將熱由冷搬去熱
仲有淨功剩——第二類永動機。

Run it forward to produce work, use part of that work to drive a Carnot
refrigerator backwards, and the combination moves heat from cold to hot
with net work left over — a perpetual-motion machine of the second kind.

呢個違反 Kelvin–Planck 陳述，所以冇引擎超過 Carnot。

That violates the Kelvin–Planck statement, so no engine exceeds Carnot.

所以改進意味減少不可逆性，唔係打敗個界。

Improvement therefore means reducing irreversibility, not beating the bound.

### 詳解 3：Gibbs 悖論解決

抽走隔板混合兩份相同氣體宏觀上乜都冇變，但朴素計數俾 $\Delta S=Nk_B\ln2$。

Mixing two identical gases by removing a partition changes nothing
macroscopically, yet naive counting gives $\Delta S=Nk_B\ln2$.

錯誤在於將全同粒子排列數成不同微觀態；將 $\Omega$ 除以 $N!$ 移除假項。

The error is counting permutations of identical particles as distinct
microstates; dividing $\Omega$ by $N!$ removes the spurious term.

$$S = Nk_B\left[\ln\!\left(\frac{V}{N\lambda^3}\right)+\frac{5}{2}\right]
\qquad\text{(Sackur–Tetrode)}$$

對真正不同氣體，混合熵係真實嘅，可以經半透膜提取為功。

For genuinely different gases the mixing entropy is real and extractable
as work through semipermeable membranes.

### 詳解 4：$\ln Z$ 點解生成一切

$F=-k_BT\ln Z$ 係橋：熵、能量、壓力、熱容都係佢對 $T$ 同 $V$ 嘅導數。

$F=-k_BT\ln Z$ is the bridge: entropy, energy, pressure, and heat
capacity are its derivatives with respect to $T$ and $V$.

$$S=-\left(\frac{\partial F}{\partial T}\right)_V, \qquad
P=-\left(\frac{\partial F}{\partial V}\right)_T, \qquad
U=F+TS$$

再用 Legendre 變換按約束需要換變量，得到 $G$、$H$ 或巨勢。

Legendre transforms then trade variables to reach $G$, $H$, or the grand
potential as the constraint demands.

一個 $(T,V,N)$ 嘅純量函數就編碼成個平衡理論。

One scalar function of $(T,V,N)$ thus encodes the full equilibrium theory.

### 詳解 5：Maxwell–Boltzmann 普適性

古典正則系綜入面每個二次動量項都以 Gaussian 形式由 $Z$ 分解出嚟，
同只依賴位置嘅相互作用無關。

In the classical canonical ensemble each quadratic momentum term factors
out of $Z$ as a Gaussian, independent of interactions depending only on positions.

$$f(v)\,dv \propto v^2 e^{-mv^2/(2k_BT)}\,dv$$

所以液體、氣體、等離子體喺給定 $T$ 共享速度分佈；唔同嘅只係位置關聯。

Hence liquids, gases, and plasmas share the speed distribution at given
$T$; only the positional correlations differ.

當 $n\lambda^3\gtrsim1$，量子統計取代佢。

Quantum statistics replaces it when $n\lambda^3\gtrsim1$.

### 詳解 6：第二定律與時間反演

微觀定律容許反轉軌跡，但反轉嘅宏觀行為要求極精細關聯嘅微觀態——Loschmidt 嘅要點。

Microscopic laws admit reversed trajectories, but reversed macroscopic
behaviour requires exquisitely correlated microstates — Loschmidt's point.

熵增加係由低熵過去條件出發壓倒性可能嘅演化，唔係動力學禁令。

Entropy increase is the overwhelmingly probable evolution from a
low-entropy past condition, not a dynamical prohibition.

漲落定理量化細系統入面罕見例外，嗰度熵減少係可觀測、可量度嘅。

Fluctuation theorems quantify the rare exceptions in small systems,
where entropy decrease is observable and measurable.

### 詳解 7：量子諧振子平均能量

能級 $E_n=\hbar\omega(n+\tfrac12)$；對 $Z$ 求幾何級數和再微分得平均能量。

Levels are $E_n=\hbar\omega(n+\tfrac12)$; summing the geometric series
for $Z$ and differentiating gives the mean energy.

$$\langle E\rangle = \frac{\hbar\omega}{2}
+ \frac{\hbar\omega}{e^{\beta\hbar\omega}-1}$$

$\hbar\omega/2$ 零點項喺 $T=0$ 仍然存在，因為束縛禁止位置同動量同時確定。

The $\hbar\omega/2$ zero-point term persists at $T=0$ because confinement
forbids simultaneously sharp position and momentum.

佢對熱容冇貢獻，熱容只睇熱項。

It contributes nothing to heat capacity, which sees only the thermal term.

Einstein 1907 用呢個振子建固體比熱；Debye 1912 將單一頻率換成頻譜，回復 $C_V\propto T^3$。

Einstein 1907 built solid specific heat from this oscillator; Debye 1912
replaced the single frequency with a spectrum, recovering $C_V\propto T^3$.

### 詳解 8：費米氣體比熱點解正比於 $T$

只有費米面附近約 $k_BT$ 內嘅費米子可以吸收熱能；更深嘅態冇空鄰居搬入去。

Only fermions within about $k_BT$ of the Fermi surface can absorb thermal
energy; deeper states have no empty neighbours to move into.

活躍比例約 $T/T_F$，每個得到約 $k_BT$，所以熱能以 $T^2$ 縮放、$C_V$ 以 $T$ 縮放。

The active fraction is of order $T/T_F$, each gaining order $k_BT$,
so thermal energy scales as $T^2$ and $C_V$ as $T$.

$$C_V = \frac{\pi^2}{2}Nk_B\frac{T}{T_F} \qquad (T\ll T_F)$$

古典均分定理就激發每個粒子，俾常數 $C_V$——呢個差距暴露咗金屬入面嘅量子統計。

Classical equipartition instead excites every particle, giving constant
$C_V$ — the discrepancy that exposed quantum statistics in metals.

### 詳解 9：相變分類與 Ehrenfest 嘅不足

Ehrenfest 以 $G$ 最低階跳變導數分類：沸騰係一階導數，超導係二階。

Ehrenfest classified transitions by the lowest derivative of $G$ that
jumps: first derivatives for boiling, second for superconductors.

連續相變實際顯示發散冪律響應函數而唔係有限跳變，所以方案誤述自己嘅例子。

Continuous transitions actually show divergent, power-law response
functions rather than finite jumps, so the scheme misdescribes its own examples.

現代用法：一階對連續，連續情況用臨界指數同普適類。

Modern usage: first-order versus continuous, with critical exponents and
universality classes for the continuous case.

```mermaid
graph TD
    A["Transition 相變"] --> B{"Latent heat? 有潛熱?"}
    B -->|Yes 是| C["First-order 一階"]
    B -->|No 否| D["Continuous 連續"]
    C --> E["Coexistence and hysteresis 共存與遲滯"]
    D --> F["Diverging correlation length 相關長度發散"]
    F --> G["Critical exponents 臨界指數"]
    G --> H["Universality class 普適類"]
    E --> I["Clausius-Clapeyron slope 克拉珀龍斜率"]
```

### 詳解 10：一維 Ising 點解冇相變

一維入面單個疇壁成本有限能量 $2J$，但可以放喺約 $N$ 個位置，得到熵 $k_B\ln N$。

In 1D a single domain wall costs finite energy $2J$ but can sit in about
$N$ places, gaining entropy $k_B\ln N$.

$$\Delta F = 2J - k_BT\ln N < 0 \quad\text{for large }N,\ \text{any }T>0$$

所以任何非零溫度疇壁都會增殖並摧毀有序。

Walls therefore proliferate at any nonzero temperature and destroy order.

二維入面疇邊界係迴路，能量隨長度增長，所以有序喺 Onsager 1944 臨界溫度以下存活。

In 2D a domain boundary is a loop whose energy grows with its length,
so order survives below the Onsager 1944 critical temperature.

```mermaid
graph LR
    A["1D chain 一維鏈"] --> B["Domain wall cost 2J 疇壁成本 2J"]
    B --> C["Entropy k ln N 熵 k ln N"]
    C --> D["Walls proliferate 疇壁增殖"]
    D --> E["No finite-T order 冇有限溫有序"]
    F["2D lattice 二維晶格"] --> G["Loop boundary cost grows with length 迴路成本隨長度增長"]
    G --> H["Order below Tc Tc 以下有序"]
    H --> I["Onsager exact solution 精確解"]
```

---

## 總結與自學建議 Summary and Study Route

1. 熵排喺能量之前：守恆約束，熵指方向。
   Entropy outranks energy: conservation constrains, entropy directs.
2. 配分函數係平衡理論嘅母函數。
   The partition function is the mother function of equilibrium theory.
3. $S=k_B\ln\Omega$ 連接微觀宏觀，統計地解釋不可逆性。
   $S=k_B\ln\Omega$ bridges micro and macro and explains irreversibility statistically.
4. 相變係熱力學極限下自由能嘅非解析點。
   Phase transitions are non-analyticities of free energy in the thermodynamic limit.
5. 量子統計係有宏觀後果嘅波函數對稱性。
   Quantum statistics is wavefunction symmetry with macroscopic consequences.

由上述統計預言嘅玻色–愛因斯坦凝聚，1995 年喺約 100 nK 稀薄銣蒸氣實現；
均勻氣體 $T_c$ 以下凝聚比例 $N_0/N=1-(T/T_c)^{3/2}$。

Bose–Einstein condensation, predicted from the statistics above, was
realised in 1995 in dilute rubidium vapour near 100 nK; the condensate
fraction below $T_c$ follows $N_0/N=1-(T/T_c)^{3/2}$ for a uniform gas.

讀 Schroeder《熱物理導論》攞直覺，讀 Pathria 與 Beale《統計力學》攞深度。

Read Schroeder, *An Introduction to Thermal Physics*, for intuition and
Pathria and Beale, *Statistical Mechanics*, for depth.

練習：用 Monte Carlo 模擬二維 Ising 模型，睇磁化喺 $T_c$ 附近崩塌；
配合 MIT OCW 8.333 講座。

Practise by simulating the 2D Ising model with Monte Carlo and watching
magnetisation collapse near $T_c$; pair it with MIT OCW 8.333 lectures.
