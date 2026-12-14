# PHYS 5260 — Advanced Quantum Mechanics 高等量子力學

> **HKUST PHYS_5260_Advanced_Quantum_Mechanics | advanced, requires full undergrad physics + math maturity**
> **Bilingual 深度自學檔案 · 中英對照**
> 本課程承接本科量子力學的薛定諤方程、角動量與微擾論，進一步處理散射理論、多體系統、相對論性量子力學與量子場論的入口，並要求學生能獨立選擇近似方法、估計誤差量級、把形式推導連回可量度的截面、能譜與躍遷率。

> This course builds on the Schrödinger equation, angular momentum and perturbation theory from undergraduate quantum mechanics, and goes further to treat scattering theory, many-body systems, relativistic quantum mechanics and the entrance to quantum field theory, while requiring students to be able to choose approximation methods independently, estimate the order of magnitude of errors, and connect formal derivations back to measurable cross sections, energy spectra and transition rates.

---

## 一、核心心智模型 Core Mental Models

### 模型 1：態向量與希爾伯特空間 — State vectors live in Hilbert space
量子態不是粒子在空間中的一條軌道，而是希爾伯特空間中的一個向量；可觀測量是厄米算符，量度結果是其本徵值，出現概率由玻恩規則給出。Dirac 1930 在《量子力學原理》中把這套語言系統化，括號記號至今仍是高等量子力學的通用語法。理解這一點後，波函數只是態在位置表象下的分量，換到動量表象或能量表象只是換基底，物理內容不變；簡併、完備性與投影算符因此成為日常工具，而不是考試技巧。

A quantum state is not a trajectory of a particle in space, but a vector in Hilbert space; observables are Hermitian operators, measurement outcomes are their eigenvalues, and the probabilities with which they occur are given by the Born rule. Dirac (1930), in *The Principles of Quantum Mechanics*, systematised this language, and bra-ket notation remains the universal grammar of advanced quantum mechanics to this day. Once this is understood, the wavefunction is only the component of the state in the position representation; changing to the momentum representation or the energy representation is merely a change of basis, and the physical content is unchanged; degeneracy, completeness and projection operators therefore become everyday tools rather than examination tricks.

$$|\psi\rangle=\sum_n c_n|n\rangle,\qquad P(n)=|c_n|^2,\qquad \sum_n|n\rangle\langle n|=\mathbb{1}$$

實作上，每次解題先問三件事：態屬於哪個空間、算符的本徵譜是離散還是連續、歸一化用的是狄拉克 delta 還是克羅內克 delta。散射態屬於連續譜，束縛態屬於離散譜，兩者在同一個完備性關係中共存，這正是後面 Lippmann–Schwinger 方程能同時描述束縛與散射的原因。

In practice, whenever solving a problem, first ask three things: which space the state belongs to, whether the spectrum of the operator is discrete or continuous, and whether the normalisation uses a Dirac delta or a Kronecker delta. Scattering states belong to the continuous spectrum and bound states to the discrete spectrum, and the two coexist in the same completeness relation; this is precisely why the Lippmann–Schwinger equation below can describe bound states and scattering at the same time.

### 模型 2：對稱性決定守恆量與選擇定則 — Symmetry dictates conservation and selection rules
Noether 1918 證明連續對稱性對應守恆量；在量子力學中，對易關係把這句話變成可計算的判據：若算符與哈密頓量對易，其期望值不隨時間改變，且可與能量同時對角化。旋轉對稱給出角動量守恆與分波展開，宇稱對稱給出電偶極躍遷的宇稱改變規則，時間反演對稱限制散射振幅的相位。Wigner 1931 把群論引入原子光譜，說明許多「巧合」的簡併其實是對稱性的必然結果。

Noether (1918) proved that continuous symmetries correspond to conserved quantities; in quantum mechanics, commutation relations turn that statement into a calculable criterion: if an operator commutes with the Hamiltonian, its expectation value does not change with time, and it can be diagonalised simultaneously with the energy. Rotational symmetry gives conservation of angular momentum and the partial-wave expansion, parity symmetry gives the rule that parity changes in electric-dipole transitions, and time-reversal symmetry constrains the phase of the scattering amplitude. Wigner (1931) introduced group theory into atomic spectroscopy, showing that many "coincidental" degeneracies are in fact necessary consequences of symmetry.

$$[\hat H,\hat A]=0\;\Longrightarrow\;\frac{d\langle\hat A\rangle}{dt}=0,\qquad [\hat J_i,\hat J_j]=i\hbar\epsilon_{ijk}\hat J_k$$

做題時先找對稱性，往往能把三維問題降為一維徑向方程，把無窮維矩陣截斷為有限子空間。氫原子能級只依賴主量子數 n 而不依賴 l，是庫侖勢特有的 SO(4) 隱藏對稱性；一旦加入自旋-軌道耦合或外磁場，對稱性破缺，簡併隨即解除，能級分裂的圖樣反過來告訴我們破缺的來源。

When solving problems, look for symmetry first; this can often reduce a three-dimensional problem to a one-dimensional radial equation and truncate an infinite-dimensional matrix to a finite subspace. The fact that hydrogen energy levels depend only on the principal quantum number n and not on l is the SO(4) hidden symmetry peculiar to the Coulomb potential; once spin-orbit coupling or an external magnetic field is added, the symmetry is broken, the degeneracy is immediately lifted, and the pattern of level splitting in turn tells us the source of the breaking.

### 模型 3：近似方法是物理判斷，不是數學投降 — Approximation is physical judgement
高等量子力學的大部分真實問題沒有解析解，專家的核心技能是按能量尺度分層：哪個相互作用主導、哪個是微擾、哪個可以先平均掉。微擾論適用於小耦合且非簡併或已正確處理簡併的情形；變分法給出基態能量上界，適合強關聯但波函數形式可猜的系統；WKB 近似適用於勢變化緩慢、作用量遠大於 ħ 的半經典區。Feynman 1948 的路徑積分則提供另一種組織近似的方式：把振幅寫成所有路徑的求和，鞍點近似自然回復經典軌道。

Most real problems in advanced quantum mechanics have no analytic solution, and the expert's core skill is to stratify by energy scale: which interaction dominates, which is a perturbation, and which can be averaged away first. Perturbation theory applies when the coupling is small and the levels are non-degenerate, or degeneracy has been handled correctly; the variational method gives an upper bound on the ground-state energy and suits strongly correlated systems whose wavefunction form can be guessed; the WKB approximation applies in the semiclassical regime where the potential varies slowly and the action is much larger than ħ. The path integral of Feynman (1948), in turn, provides another way of organising approximations: write the amplitude as a sum over all paths, and the saddle-point approximation naturally recovers the classical trajectory.

$$E_n^{(1)}=\langle n^{(0)}|\hat V|n^{(0)}\rangle,\qquad E_0\le\frac{\langle\psi_{\text{trial}}|\hat H|\psi_{\text{trial}}\rangle}{\langle\psi_{\text{trial}}|\psi_{\text{trial}}\rangle}$$

判斷近似是否可信，要看下一階修正相對大小、是否出現小分母（近簡併能級）、以及結果是否違反守恆律或么正性。氦原子基態用有效核電荷變分法得到約 −74.8 eV，實驗值約 −79.0 eV，差距正好量度電子關聯的份量；這種「誤差有物理意義」的讀法，是高等課程與本科習題的最大分別。

To judge whether an approximation is trustworthy, look at the relative size of the next-order correction, whether small denominators appear (near-degenerate levels), and whether the result violates conservation laws or unitarity. Using the variational method with an effective nuclear charge, the helium ground state comes out at about −74.8 eV, while the experimental value is about −79.0 eV, and the gap precisely measures the share due to electron correlation; this way of reading things, in which "the error has physical meaning", is the biggest difference between an advanced course and undergraduate exercises.

### 模型 4：散射把微觀相互作用翻譯成截面 — Scattering translates interaction into cross section
實驗上我們很少直接「看見」勢能，而是量度入射粒子被偏轉的角度分佈與總反應率；散射理論的任務是建立勢、相移與微分截面之間的字典。Born 近似適用於高能弱勢，分波法適用於低能短程勢，共振則對應 S 矩陣在複能量平面上的極點。Fermi 1934 用微擾躍遷率處理 β 衰變，同一套黃金規則後來成為中子散射、光吸收與粒子衰變的共同語言。

In experiments we rarely "see" a potential directly; instead we measure the angular distribution with which incident particles are deflected and the total reaction rate; the task of scattering theory is to establish the dictionary between the potential, the phase shifts and the differential cross section. The Born approximation applies to high-energy weak potentials, the partial-wave method to low-energy short-range potentials, and a resonance corresponds to a pole of the S-matrix in the complex energy plane. Fermi (1934) used perturbative transition rates to treat β decay, and the same golden rule later became the common language of neutron scattering, light absorption and particle decay.

$$\frac{d\sigma}{d\Omega}=|f(\theta)|^2,\qquad f(\theta)=\frac{1}{2ik}\sum_{l=0}^{\infty}(2l+1)\left(e^{2i\delta_l}-1\right)P_l(\cos\theta)$$

光學定理把前向散射振幅的虛部與總截面相連，是么正性（概率守恆）在散射語言中的直接後果；若近似計算違反光學定理，通常表示截斷不一致，而非新物理。中子-質子散射長度、原子碰撞的 Ramsauer–Townsend 極小值、以及核反應共振峰，都是相移隨能量變化的可見簽名。

The optical theorem connects the imaginary part of the forward scattering amplitude with the total cross section, and is the direct consequence of unitarity (conservation of probability) in the language of scattering; if an approximate calculation violates the optical theorem, it usually indicates an inconsistent truncation rather than new physics. Neutron-proton scattering lengths, the Ramsauer–Townsend minimum in atomic collisions, and resonance peaks in nuclear reactions are all visible signatures of how phase shifts vary with energy.

### 模型 5：多體與場的觀點 — From particles to fields and many-body states
當粒子數目可變、相對論效應不可忽略，或系統有大量全同粒子時，單粒子波函數語言開始失效，需要二次量子化：產生與湮滅算符作用在 Fock 空間上，對稱化自動內建。Dirac 1928 的相對論性電子方程預言反粒子，Dyson 1949 證明費曼圖與重整化微擾論等價，標誌量子場論成熟。凝聚態中的聲子、磁振子與超導庫珀對，都是「場的激發」而非基本粒子的例子，說明場的觀點不只屬於高能物理。

When the number of particles can change, relativistic effects cannot be ignored, or the system contains a large number of identical particles, the single-particle wavefunction language begins to fail, and second quantisation is needed: creation and annihilation operators act on Fock space, with symmetrisation built in automatically. The relativistic electron equation of Dirac (1928) predicted antiparticles, and Dyson (1949) proved that Feynman diagrams are equivalent to renormalised perturbation theory, marking the maturity of quantum field theory. Phonons, magnons and superconducting Cooper pairs in condensed matter are all examples of "excitations of a field" rather than fundamental particles, showing that the field viewpoint does not belong only to high-energy physics.

$$[\hat a_i,\hat a_j^\dagger]=\delta_{ij},\qquad \{\hat c_i,\hat c_j^\dagger\}=\delta_{ij},\qquad \hat H=\sum_{ij}t_{ij}\hat c_i^\dagger\hat c_j+\frac12\sum_{ijkl}V_{ijkl}\hat c_i^\dagger\hat c_j^\dagger\hat c_l\hat c_k$$

玻色子對易、費米子反對易的差別，直接決定超流與金屬、玻色-愛因斯坦凝聚與費米海的宏觀行為；平均場近似（如 Hartree–Fock）把多體問題化為自洽單粒子問題，代價是忽略關聯，之後再以組態相互作用或量子蒙特卡洛補回。

The difference between bosons commuting and fermions anticommuting directly determines the macroscopic behaviour of superfluids versus metals, and of Bose–Einstein condensation versus the Fermi sea; mean-field approximations (such as Hartree–Fock) reduce the many-body problem to a self-consistent single-particle problem, at the cost of neglecting correlation, which is afterwards restored by configuration interaction or quantum Monte Carlo.

---

## 二、根本分歧 Fundamental Disagreements

### 分歧 1：波函數是實在，還是知識的編碼？ — Is the wavefunction real or epistemic?
哥本哈根詮釋把波函數視為預測量度結果的工具，塌縮是更新知識而非物理過程；多世界詮釋（Everett 1957）堅持么正演化永不中斷，塌縮只是分支之間的相對狀態；玻姆力學（Bohm 1952）則加入隱變量軌道，恢復確定性但付出非局域性代價。三者在所有已做實驗上給出相同預測，分歧在於本體論與「量度問題」是否需要額外公設。

The Copenhagen interpretation regards the wavefunction as a tool for predicting measurement outcomes, and collapse as an updating of knowledge rather than a physical process; the many-worlds interpretation (Everett (1957)) insists that unitary evolution never stops, and that collapse is only the relative state between branches; Bohmian mechanics (Bohm (1952)), in turn, adds hidden-variable trajectories, restoring determinism at the price of nonlocality. The three give identical predictions for all experiments performed so far, and the disagreement lies in ontology and in whether the "measurement problem" requires an extra postulate.

最強的哥本哈根論點是操作主義的節制：理論只應談可量度量。最強的多世界論點是簡潔性：只保留薛定諤方程，不加塌縮規則。最強的玻姆論點是它給出明確的粒子位置圖像，並在非相對論區與標準預測一致。退相干理論（Zurek 1981）解釋了為何宏觀疊加難以觀察，卻沒有單獨解決結果唯一性問題，這正是分歧延續至今的原因。

The strongest Copenhagen argument is operationalist restraint: a theory should speak only about measurable quantities. The strongest many-worlds argument is simplicity: keep only the Schrödinger equation, with no added collapse rule. The strongest Bohmian argument is that it gives a definite picture of particle positions, and agrees with the standard predictions in the nonrelativistic regime. Decoherence theory (Zurek (1981)) explains why macroscopic superpositions are hard to observe, yet does not by itself solve the problem of the uniqueness of outcomes, and this is precisely why the disagreement continues to this day.

### 分歧 2：非局域性與實在論的取捨 — Nonlocality versus realism
Einstein 1935 與 Podolsky、Rosen 提出 EPR 論證，質疑量子力學完備性；Bell 1964 把爭論變成可檢驗的不等式；Aspect 1982 的光子糾纏實驗違反貝爾不等式，排除局域隱變量理論。剩下的選擇是接受非局域關聯、放棄反事實確定性，或引入超決定論等更激進假設。主流共識是量子關聯不能用於超光速傳訊，因為約化密度矩陣不依賴遠方量度選擇，糾纏的「影響」只在比較兩邊結果時顯現。

Einstein (1935), together with Podolsky and Rosen, proposed the EPR argument, questioning the completeness of quantum mechanics; Bell (1964) turned the dispute into a testable inequality; and the entangled-photon experiments of Aspect (1982) violated Bell inequalities, excluding local hidden-variable theories. The remaining options are to accept nonlocal correlations, to abandon counterfactual definiteness, or to introduce more radical assumptions such as superdeterminism. The mainstream consensus is that quantum correlations cannot be used for faster-than-light signalling, because the reduced density matrix does not depend on the distant measurement choice, and the "influence" of entanglement appears only when the results on the two sides are compared.

工程與資訊領域把這一分歧轉化為資源：糾纏是量子密鑰分發與量子計算的燃料，貝爾違背程度量化了非經典關聯的強度。對高等量子力學學生而言，重點不是站隊，而是能寫出單態、計算關聯函數 E(a,b)=−a·b，並證明它最大違反 CHSH 不等式至 2√2。

Engineering and information science turn this disagreement into a resource: entanglement is the fuel of quantum key distribution and quantum computing, and the degree of Bell violation quantifies the strength of nonclassical correlations. For a student of advanced quantum mechanics, the point is not to take sides, but to be able to write down the singlet state, compute the correlation function E(a,b)=−a·b, and prove that it maximally violates the CHSH inequality up to 2√2.

### 分歧 3：還原論的邊界在哪裡？ — Where does reductionism stop?
一派認為給定微觀哈密頓量，原則上所有宏觀現象都可推導，困難只是計算量；另一派指出相變、拓撲序與湧現準粒子顯示宏觀層次有自己的有效理論與普適類，微觀細節被重整化群洗掉。Anderson 1972 以「多者異也」批評天真還原論，Wilson 1971 的重整化群則給出兩派之間的橋樑：尺度變換下不變的量才是普適物理。

One camp holds that, given the microscopic Hamiltonian, in principle all macroscopic phenomena can be derived, and the difficulty is only computational; the other camp points out that phase transitions, topological order and emergent quasiparticles show that the macroscopic level has its own effective theories and universality classes, with microscopic details washed away by the renormalisation group. Anderson (1972), with "more is different", criticised naive reductionism, while the renormalisation group of Wilson (1971) provides the bridge between the two camps: the quantities invariant under change of scale are the universal physics.

這場分歧直接影響研究策略：做材料模擬時，是追求第一性原理精度，還是建立可遷移的有效模型？做量子計算時，是把錯誤率壓到容錯閾值以下，還是利用噪聲做變分演算法？高等量子力學訓練的判斷力，正是在這兩個極端之間按問題尺度選擇描述層次。

This disagreement directly affects research strategy: in materials simulation, should one pursue first-principles accuracy, or build a transferable effective model? In quantum computing, should one push error rates below the fault-tolerance threshold, or use noise to run variational algorithms? The judgement trained by advanced quantum mechanics is precisely choosing the level of description between these two extremes according to the scale of the problem.

---

## 三、深度理解十問 Ten Questions That Distinguish Understanding from Memorisation

1. 為什麼散射振幅 f(θ) 的量綱是長度，而微分截面量綱是面積？若入射通量定義改變，截面為何不變？

   Why does the scattering amplitude f(θ) have the dimensions of length, while the differential cross section has the dimensions of area? If the definition of the incident flux is changed, why does the cross section remain unchanged?

2. 分波相移 δ_l 在共振能量附近如何變化？它與 S 矩陣極點、共振寬度 Γ 及壽命 τ 之間有什麼定量關係？

   How does the partial-wave phase shift δ_l vary near a resonance energy? What quantitative relations hold between it and the S-matrix pole, the resonance width Γ and the lifetime τ?

3. Born 近似在什麼能量與勢強條件下失效？用 Yukawa 勢估算判據，並解釋低能時為何必須用分波法。

   Under what conditions of energy and potential strength does the Born approximation break down? Estimate the criterion using a Yukawa potential, and explain why the partial-wave method must be used at low energy.

4. 簡併微擾論中若選錯零階基底會發生什麼事？以氫原子 n=2 在外電場中的斯塔克效應為例說明。

   What happens in degenerate perturbation theory if the wrong zeroth-order basis is chosen? Explain using the Stark effect for hydrogen with n=2 in an external electric field as the example.

5. 費米黃金規則中的 delta 函數來自哪一步極限？有限量度時間如何把能量守恆「放寬」？

   From which limiting step does the delta function in Fermi's golden rule come? How does a finite measurement time "broaden" energy conservation?

6. 為什麼全同費米子的波函數必須反對稱？這如何從二次量子化的反對易關係自動得出，而非額外公設？

   Why must the wavefunction of identical fermions be antisymmetric? How does this follow automatically from the anticommutation relations of second quantisation, rather than being an extra postulate?

7. 密度矩陣與純態波函數的差別是什麼？退相干如何把疊加態的非對角元壓小，卻不改變布居數？

   What is the difference between a density matrix and a pure-state wavefunction? How does decoherence make the off-diagonal elements of a superposition small without changing the populations?

8. 狄拉克方程的負能解為何不能簡單丟棄？空穴圖像與場論的反粒子圖像在預測上有何異同？

   Why can the negative-energy solutions of the Dirac equation not simply be discarded? What are the similarities and differences in prediction between the hole picture and the antiparticle picture of field theory?

9. WKB 連接公式在經典轉折點附近為何需要 Airy 函數？隧穿指數如何依賴勢壘面積而非僅僅高度？

   Why does the WKB connection formula need Airy functions near a classical turning point? How does the tunnelling exponent depend on the area of the barrier rather than merely on its height?

10. 給定一組散射實驗數據（角度分佈與總截面），你如何反推勢的力程與強度，並評估模型不確定度？

   Given a set of scattering experimental data (the angular distribution and the total cross section), how would you infer the range and strength of the potential, and assess the model uncertainty?



---

## Deep Dive 1：散射理論基礎 — Foundations of Scattering Theory

散射問題的標準設定是：一束能量確定、方向確定的粒子射向局域勢，遠處探測器記錄各角度的粒子數。數學上我們求解定態薛定諤方程並施加「入射平面波加出射球面波」的邊界條件，漸近波函數中球面波的係數就是散射振幅。這一設定把不可直接觀測的勢，轉化為可量度的角度分佈；反過來，由數據反推勢是逆散射問題，通常不唯一，必須加入模型假設與誤差分析。

The standard setup of a scattering problem is this: a beam of particles of definite energy and definite direction is fired at a localised potential, and detectors far away record the number of particles at each angle. Mathematically, we solve the stationary Schrödinger equation and impose the boundary condition of "an incident plane wave plus an outgoing spherical wave"; the coefficient of the spherical wave in the asymptotic wavefunction is the scattering amplitude. This setup converts a potential that cannot be observed directly into a measurable angular distribution; conversely, inferring the potential from the data is the inverse scattering problem, which is usually non-unique and must incorporate model assumptions and error analysis.

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Scattering amplitude | 散射振幅 | Outgoing-wave coefficient | 出射球面波係數，模平方給微分截面 |
| Phase shift | 相移 | Phase change of partial wave | 分波相對自由粒子的相位改變 |
| Optical theorem | 光學定理 | Unitarity constraint | 前向振幅虛部決定總截面 |
| Resonance | 共振 | S-matrix pole near real axis | 相移快速通過 π/2，截面出現峰 |

Lippmann–Schwinger 方程把微分方程改寫為積分方程，格林函數自動編碼出射邊界條件，迭代展開即 Born 級數；T 矩陣則把散射的全部信息打包，束縛態對應 T 矩陣極點，散射與束縛因此統一在同一解析結構中。

The Lippmann–Schwinger equation rewrites the differential equation as an integral equation, with the Green function automatically encoding the outgoing boundary condition, and iterative expansion gives the Born series; the T-matrix, in turn, packages all the information about scattering, with bound states corresponding to poles of the T-matrix, so that scattering and bound states are unified within the same analytic structure.

$$|\psi^{(+)}\rangle=|\phi\rangle+\frac{1}{E-\hat H_0+i0^+}\hat V|\psi^{(+)}\rangle,\qquad \sigma_{\text{tot}}=\frac{4\pi}{k}\,\mathrm{Im}\,f(0)$$

低能時只有 s 波重要，散射由散射長度 a 一個參數概括，冷原子物理正是靠磁場調諧 Feshbach 共振來改變 a，進而控制玻色-愛因斯坦凝聚的相互作用；高能時許多分波參與，Born 近似與 eikonal 近似更有效。選方法的判據是 kR（波數乘力程）與勢強相對動能的大小，這種量級判斷比背公式重要得多。

At low energy only the s-wave matters, and scattering is summarised by the single parameter of the scattering length a; cold-atom physics relies precisely on tuning Feshbach resonances with a magnetic field to change a, and thereby control the interactions of a Bose–Einstein condensate; at high energy many partial waves participate, and the Born approximation and the eikonal approximation are more effective. The criterion for choosing a method is kR (the wavenumber times the range) and the size of the potential strength relative to the kinetic energy; this kind of order-of-magnitude judgement is far more important than memorising formulae.

```mermaid
graph TD
    A[入射束 Incident beam] --> B{能量尺度 kR}
    B -->|kR << 1| C[分波法 s波主導 Partial waves]
    B -->|kR >> 1 弱勢| D[Born 近似 Born approximation]
    C --> E[相移 δl Phase shifts]
    D --> F[振幅 f(θ) Amplitude]
    E --> F
    F --> G[微分截面 dσ/dΩ]
    G --> H[與探測器數據比較 Compare data]
```

## Deep Dive 2：微擾論、變分法與含時躍遷 — Perturbation, Variational Methods and Transitions

微擾論的數學核心是把哈密頓量拆成可解部分與小修正，逐階求能量與態；真正的物理判斷在於拆法：把自旋-軌道耦合當微擾還是併入零階，取決於它與庫侖能級間距的相對大小。簡併情形必須先在簡併子空間對角化微擾，否則分母為零、級數崩潰；近簡併時則要用準簡併微擾或直接數值對角化有效哈密頓量。

The mathematical core of perturbation theory is to split the Hamiltonian into a solvable part and a small correction, and to find the energies and states order by order; the real physical judgement lies in how the split is made: whether spin-orbit coupling is treated as a perturbation or incorporated into the zeroth order depends on its size relative to the Coulomb level spacings. In degenerate cases the perturbation must first be diagonalised within the degenerate subspace, otherwise the denominators vanish and the series collapses; in near-degenerate cases one should use quasi-degenerate perturbation theory or diagonalise the effective Hamiltonian numerically directly.

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Perturbation | 微擾 | Small added interaction | 相對能級間距小的修正項 |
| Variational bound | 變分上界 | Upper bound on E0 | 試探波函數給基態能量上限 |
| Golden rule | 黃金規則 | Transition rate formula | 躍遷率正比於矩陣元平方與末態密度 |
| Selection rule | 選擇定則 | Forbidden transitions | 對稱性令矩陣元為零 |

含時微擾論在相互作用表象中給出躍遷振幅，長時間極限下躍遷率服從費米黃金規則；它同時解釋原子自發輻射（需量子化電磁場）、中子 β 衰變與半導體光吸收。要注意黃金規則預設末態是連續譜且耦合弱；若末態離散且耦合強，系統做拉比振盪而非不可逆衰變，兩種圖像的邊界由耦合與能級間距之比決定。

Time-dependent perturbation theory, in the interaction picture, gives the transition amplitude, and in the long-time limit the transition rate obeys Fermi's golden rule; it simultaneously explains spontaneous emission by atoms (which requires quantising the electromagnetic field), neutron β decay and optical absorption in semiconductors. Note that the golden rule presupposes that the final states form a continuum and the coupling is weak; if the final states are discrete and the coupling is strong, the system undergoes Rabi oscillations rather than irreversible decay, and the boundary between the two pictures is determined by the ratio of the coupling to the level spacing.

$$\Gamma_{i\to f}=\frac{2\pi}{\hbar}\left|\langle f|\hat V|i\rangle\right|^2\rho(E_f),\qquad \Omega_R=\frac{|\langle e|\hat V|g\rangle|}{\hbar}$$

變分法與微擾論互補：前者不要求耦合小，但要求試探波函數抓住主要物理，如氦原子的屏蔽電荷、氫分子離子的成鍵軌道、超導的 BCS 試探態。現代計算把兩者結合：先以變分或平均場得到參考態，再以微擾或耦合簇方法系統地加入關聯，並用外推估計基組完備極限的誤差。

The variational method and perturbation theory complement each other: the former does not require the coupling to be small, but requires the trial wavefunction to capture the main physics, as with the screened charge in the helium atom, the bonding orbital of the hydrogen molecular ion, and the BCS trial state of superconductivity. Modern computation combines the two: first obtain a reference state by a variational or mean-field method, then add correlation systematically by perturbation theory or coupled-cluster methods, and use extrapolation to estimate the error in the complete-basis-set limit.

```mermaid
graph TD
    A[哈密頓量 Hamiltonian] --> B{耦合強弱 Coupling}
    B -->|弱耦合| C[微擾論 Perturbation]
    B -->|強耦合可猜波函數| D[變分法 Variational]
    B -->|含時外場| E[黃金規則 Golden rule]
    C --> F[能級修正 Level shifts]
    D --> G[基態上界 Energy bound]
    E --> H[躍遷率與壽命 Rates and lifetimes]
    F --> I[光譜預測 Spectra]
    G --> I
    H --> I
```

## Deep Dive 3：角動量、自旋與全同粒子 — Angular Momentum, Spin and Identical Particles

角動量代數是高等量子力學的骨架：對易關係單獨決定本徵值譜 j(j+1)ħ² 與 m 的取值範圍，不需要解微分方程。耦合兩個角動量用 Clebsch–Gordan 係數，耦合三個以上用 6j 符號重耦；Wigner–Eckart 定理把張量算符矩陣元分解為幾何因子與約化矩陣元，使許多躍遷強度之比無需知道波函數細節即可預測。

Angular-momentum algebra is the skeleton of advanced quantum mechanics: the commutation relations alone determine the eigenvalue spectrum j(j+1)ħ² and the range of values of m, with no need to solve differential equations. Two angular momenta are coupled with Clebsch–Gordan coefficients, and three or more are recoupled with 6j symbols; the Wigner–Eckart theorem decomposes the matrix elements of a tensor operator into a geometrical factor and a reduced matrix element, so that the ratios of many transition strengths can be predicted without knowing the details of the wavefunction.

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Spin | 自旋 | Intrinsic angular momentum | 電子固有角動量，s=1/2 |
| Clebsch–Gordan | CG 係數 | Coupling coefficients | 耦合基與非耦合基的變換 |
| Exchange symmetry | 交換對稱性 | Boson/fermion statistics | 對稱或反對稱決定統計 |
| Pauli principle | 泡利原理 | No two fermions alike | 反對稱性的直接後果 |

自旋不是小球自轉：Stern 1922 與 Gerlach 的實驗顯示磁矩量子化，Pauli 1925 提出不相容原理，Uhlenbeck 與 Goudsmit 同年提出自旋假說；狄拉克方程後來自然給出 s=1/2 與 g≈2。自旋-軌道耦合使氫原子精細結構分裂約 10⁻⁵ eV 量級，蘭姆位移則需量子電動力學才能解釋，顯示每一層修正對應一層更深的理論。

Spin is not a little ball rotating: the experiment of Stern (1922) and Gerlach showed that magnetic moments are quantised, Pauli (1925) proposed the exclusion principle, and Uhlenbeck and Goudsmit proposed the spin hypothesis in the same year; the Dirac equation later gives s=1/2 and g≈2 naturally. Spin-orbit coupling splits the fine structure of hydrogen at the level of about 10⁻⁵ eV, while the Lamb shift requires quantum electrodynamics to explain it, showing that each layer of correction corresponds to a deeper layer of theory.

$$\hat{\mathbf J}^2|j,m\rangle=\hbar^2j(j+1)|j,m\rangle,\qquad \hat H_{SO}=\frac{1}{2m^2c^2}\frac{1}{r}\frac{dV}{dr}\,\hat{\mathbf L}\cdot\hat{\mathbf S}$$

全同粒子的對稱化要求決定了元素週期表、金屬的費米海、超流氦的玻色凝聚與白矮星的簡併壓；交換相互作用甚至能在沒有磁性力的情況下產生鐵磁序，說明「統計」本身是一種有效相互作用。做多電子原子計算時，Slater 行列式自動保證反對稱性，Hartree–Fock 方程則是變分原理在單行列式試探態上的結果。

The symmetrisation requirement for identical particles determines the periodic table of the elements, the Fermi sea of metals, the Bose condensation of superfluid helium and the degeneracy pressure of white dwarfs; exchange interaction can even produce ferromagnetic order in the absence of magnetic forces, showing that "statistics" itself is an effective interaction. In calculations on many-electron atoms, a Slater determinant automatically guarantees antisymmetry, and the Hartree–Fock equations are the result of applying the variational principle to a single-determinant trial state.

```mermaid
graph TD
    A[角動量代數 Algebra] --> B[本徵值 j,m Spectrum]
    B --> C[耦合 CG 係數 Coupling]
    A --> D[自旋 Spin 1/2]
    D --> E[自旋-軌道耦合 Spin-orbit]
    E --> F[精細結構 Fine structure]
    A --> G[全同粒子 Identical particles]
    G --> H[玻色子對稱 Bosons]
    G --> I[費米子反對稱 Fermions]
    H --> J[凝聚 Condensation]
    I --> K[費米海與泡利原理 Fermi sea]
```

## Deep Dive 4：相對論性量子力學與量子場論入口 — Relativistic Quantum Mechanics and the Road to QFT

克萊因-戈登方程描述自旋 0 粒子卻給出負概率密度問題，狄拉克方程以一階形式與 4×4 矩陣解決概率問題，卻帶來負能解；兩者的共同教訓是相對論與量子力學結合必然要求粒子數可變，即場論。反粒子、真空漲落、蘭姆位移與電子反常磁矩 g−2 都是場論的定量勝利，其中 g−2 是物理學中理論與實驗吻合最精確的量之一。

The Klein–Gordon equation describes spin-0 particles yet gives rise to the problem of negative probability density, while the Dirac equation, in first-order form with 4×4 matrices, solves the probability problem but brings negative-energy solutions; the common lesson of the two is that combining relativity with quantum mechanics necessarily requires a variable particle number, that is, field theory. Antiparticles, vacuum fluctuations, the Lamb shift and the electron anomalous magnetic moment g−2 are all quantitative victories of field theory, of which g−2 is one of the quantities where theory and experiment agree most precisely in all of physics.

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Dirac equation | 狄拉克方程 | Relativistic electron | 一階方程，自旋自動出現 |
| Antiparticle | 反粒子 | Opposite charge partner | 正電子等反物質粒子 |
| Renormalisation | 重整化 | Absorbing divergences | 把無窮大吸收進物理參數 |
| Feynman diagram | 費曼圖 | Perturbative picture | 每一圖對應一項振幅貢獻 |

$$ (i\gamma^\mu\partial_\mu-m)\psi=0,\qquad \{\gamma^\mu,\gamma^\nu\}=2\eta^{\mu\nu},\qquad a_e=\frac{g-2}{2}\approx\frac{\alpha}{2\pi}+\cdots $$

重整化曾被視為權宜之計，Wilson 1971 的重整化群觀點把它提升為尺度物理的普遍原理：有效理論只在某能量尺度以下有效，高能細節被壓縮為少數耦合常數。高等量子力學課程通常止步於狄拉克方程與微擾場論的入口，但學生應理解標準模型、凝聚態有效場論與宇宙學擾動都共用這套語言，差別只在對稱性與自由度。

Renormalisation was once regarded as an expedient, but the renormalisation-group viewpoint of Wilson (1971) elevated it into a universal principle of scale physics: an effective theory is valid only below some energy scale, and high-energy details are compressed into a small number of coupling constants. An advanced quantum mechanics course usually stops at the Dirac equation and the entrance to perturbative field theory, but students should understand that the Standard Model, condensed-matter effective field theories and cosmological perturbations all share this language, differing only in their symmetries and degrees of freedom.

```mermaid
graph TD
    A[薛定諤方程 Schrödinger] --> B{相對論修正 Relativity}
    B --> C[克萊因-戈登 Klein-Gordon]
    B --> D[狄拉克方程 Dirac]
    D --> E[負能解 Negative energy]
    E --> F[反粒子 Antiparticles]
    F --> G[量子場論 QFT]
    G --> H[費曼圖 Feynman diagrams]
    H --> I[重整化 Renormalisation]
    I --> J[g-2 與蘭姆位移 Precision tests]
```

## Deep Dive 5：量子資訊、退相干與開放系統 — Quantum Information, Decoherence and Open Systems

把量子態當作資訊載體，是近四十年高等量子力學最活躍的延伸：糾纏、貝爾不等式、量子密鑰分發與容錯量子計算都建立在密度矩陣與量子通道的語言上。開放系統理論用主方程描述系統與環境耦合，退相干時間決定量子優勢能維持多久；超導量子位元、離子阱與光子平台的工程競爭，本質上是與退相干賽跑。

Treating quantum states as carriers of information is the most active extension of advanced quantum mechanics over the past forty years: entanglement, Bell inequalities, quantum key distribution and fault-tolerant quantum computing are all built on the language of density matrices and quantum channels. Open-system theory uses master equations to describe the coupling of a system to its environment, and the decoherence time determines how long a quantum advantage can be maintained; the engineering competition among superconducting-qubit, ion-trap and photonic platforms is, in essence, a race against decoherence.

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Density matrix | 密度矩陣 | Mixed-state description | 同時描述純態與混合態 |
| Entanglement | 糾纏 | Nonseparable correlation | 非經典關聯資源 |
| Decoherence | 退相干 | Loss of phase coherence | 環境帶走相位信息 |
| Quantum channel | 量子通道 | Noisy evolution map | 完全正定保跡映射 |

$$\hat\rho=\sum_i p_i|\psi_i\rangle\langle\psi_i|,\qquad \frac{d\hat\rho}{dt}=-\frac{i}{\hbar}[\hat H,\hat\rho]+\sum_k\left(\hat L_k\hat\rho\hat L_k^\dagger-\frac12\{\hat L_k^\dagger\hat L_k,\hat\rho\}\right)$$

Lindblad 主方程保證演化完全正定，是開放系統的標準形式；von Neumann 熵量度糾纏與混合程度，糾纏熵的面積律則連接凝聚態與黑洞物理。對學生而言，能計算兩量子位元單態的約化密度矩陣、證明其為最大混合態，並解釋為何糾纏不能傳訊，是檢驗是否真正理解非局域性的試金石。

The Lindblad master equation guarantees that the evolution is completely positive, and is the standard form for open systems; von Neumann entropy measures the degree of entanglement and mixing, and the area law for entanglement entropy connects condensed matter with black-hole physics. For a student, being able to compute the reduced density matrix of a two-qubit singlet state, prove that it is maximally mixed, and explain why entanglement cannot be used to send signals, is the touchstone of whether nonlocality has truly been understood.

Shor 1994 的因數分解演算法與 Grover 1996 的搜尋演算法顯示量子疊加加干涉能帶來計算優勢，但優勢依賴問題結構，並非所有問題都加速；量子糾錯碼把邏輯量子位元編碼進多個物理量子位元，門檻定理保證噪聲低於閾值時可任意延長計算。這些結果把詮釋之爭轉化為可工程化的參數：保真度、門錯誤率與相干時間。

The factorisation algorithm of Shor (1994) and the search algorithm of Grover (1996) show that quantum superposition plus interference can bring a computational advantage, but the advantage depends on the structure of the problem, and not every problem is sped up; quantum error-correcting codes encode a logical qubit into many physical qubits, and the threshold theorem guarantees that when the noise is below threshold, a computation can be extended arbitrarily. These results turn the interpretational dispute into engineerable parameters: fidelity, gate error rates and coherence times.

```mermaid
graph TD
    A[量子態 Quantum state] --> B[密度矩陣 Density matrix]
    B --> C{與環境耦合 Coupling}
    C --> D[退相干 Decoherence]
    C --> E[糾纏保持 Entanglement]
    D --> F[Lindblad 主方程 Master equation]
    E --> G[量子計算與通訊 Computing and communication]
    F --> H[相干時間 Coherence time]
    G --> I[糾錯碼 Error correction]
    H --> I
```


---

## 四、詳解與自測 Detailed Solutions

### 詳解 1：散射振幅的量綱與截面定義
漸近波函數寫成平面波加 f(θ)e^{ikr}/r，平面波無量綱且代表單位通量入射，球面波項必須無量綱，因此 f 的量綱是長度；探測器在立體角 dΩ 內量到的粒子數正比於 |f|²dΩ，除以入射通量（單位面積單位時間粒子數）得到面積量綱的微分截面。通量定義若改變，分子分母同比例改變，截面不變，這正是截面作為「有效靶面積」與實驗條件無關的原因。

The asymptotic wavefunction is written as a plane wave plus f(θ)e^{ikr}/r; the plane wave is dimensionless and represents incidence at unit flux, and the spherical-wave term must be dimensionless, so f has the dimensions of length; the number of particles measured by a detector within solid angle dΩ is proportional to |f|²dΩ, and dividing by the incident flux (the number of particles per unit area per unit time) gives a differential cross section with the dimensions of area. If the definition of flux is changed, numerator and denominator change in the same proportion and the cross section is unchanged; this is precisely why the cross section, as an "effective target area", is independent of the experimental conditions.

### 詳解 2：共振、相移與壽命
孤立共振附近相移可寫成背景項加 arctan[Γ/2/(E_r−E)]，能量掃過 E_r 時相移快速增加 π，在 E=E_r 處通過 π/2，截面達峰值且服從 Breit–Wigner 形狀；S 矩陣極點位於 E_r−iΓ/2，虛部給出衰變率 Γ/ħ，壽命 τ=ħ/Γ。核共振寬度可小至 meV 量級對應長壽命複合核，粒子共振如 Δ(1232) 寬度約 117 MeV 對應約 10⁻²³ 秒壽命，同一公式跨越二十個數量級。

Near an isolated resonance the phase shift can be written as a background term plus arctan[Γ/2/(E_r−E)]; as the energy sweeps through E_r the phase shift rapidly increases by π, passing through π/2 at E=E_r, the cross section reaches its peak and follows a Breit–Wigner shape; the S-matrix pole lies at E_r−iΓ/2, its imaginary part giving the decay rate Γ/ħ and the lifetime τ=ħ/Γ. Nuclear resonance widths can be as small as the meV scale, corresponding to long-lived compound nuclei, while a particle resonance such as Δ(1232) has a width of about 117 MeV, corresponding to a lifetime of about 10⁻²³ seconds; the same formula spans twenty orders of magnitude.

### 詳解 3：Born 近似的失效判據
Born 近似要求散射波在勢區內遠小於入射波，對力程 a、深度 V₀ 的勢，判據約為 |V₀|a/(ħv)≪1（高能）或 m|V₀|a²/ħ²≪1（低能）；Yukawa 勢的 Born 振幅給出隨動量轉移下降的角度分佈，適用於高能電子-原子散射。低能時波長遠大於力程，粒子「感受」整個勢，必須用分波法並以散射長度概括，且可能出現束縛態或虛態使截面異常增大，這是 Born 級數無法捕捉的非微擾現象。

The Born approximation requires the scattered wave inside the potential region to be much smaller than the incident wave; for a potential of range a and depth V₀, the criteria are roughly |V₀|a/(ħv)≪1 (high energy) or m|V₀|a²/ħ²≪1 (low energy); the Born amplitude for a Yukawa potential gives an angular distribution that falls with momentum transfer, and applies to high-energy electron-atom scattering. At low energy the wavelength is much larger than the range, the particle "feels" the whole potential, and one must use the partial-wave method and summarise the physics with the scattering length; bound states or virtual states may also appear, making the cross section anomalously large, which is a non-perturbative phenomenon that the Born series cannot capture.

### 詳解 4：簡併微擾與斯塔克效應
氫原子 n=2 能級四重簡併，外電場微擾在任意基底下都有非對角元，若直接套非簡併公式會出現零分母；正確做法是在簡併子空間內對角化微擾，選出 2s 與 2p_z 的對稱/反對稱組合，能量線性分裂 ±3ea₀ℰ，這是線性斯塔克效應。基態 n=1 非簡併且宇稱確定，一階修正為零，只剩二階二次斯塔克效應，對比之下顯示簡併處理的物理後果。

The hydrogen n=2 level is fourfold degenerate, and the external-electric-field perturbation has off-diagonal elements in an arbitrary basis; applying the non-degenerate formulae directly would produce zero denominators; the correct procedure is to diagonalise the perturbation within the degenerate subspace, selecting the symmetric and antisymmetric combinations of 2s and 2p_z, with energies splitting linearly as ±3ea₀ℰ, which is the linear Stark effect. The ground state with n=1 is non-degenerate and has definite parity, so its first-order correction vanishes and only the second-order quadratic Stark effect remains; the contrast shows the physical consequences of how degeneracy is handled.

### 詳解 5：黃金規則中 delta 函數的來源
含時微擾振幅含因子 ∫₀ᵗe^{i(E_f−E_i)t'/ħ}dt'，躍遷概率正比於 sin²[(E_f−E_i)t/2ħ]/[(E_f−E_i)/2]²，長時間極限下此函數變高變窄，面積正比於 t，極限即 2πħtδ(E_f−E_i)，除以 t 得恆定躍遷率。有限時間 t 對應能量寬度約 ħ/t，這與能量-時間不確定關係一致，也解釋超短脈衝光譜的傅里葉極限寬度。

The time-dependent perturbation amplitude contains the factor ∫₀ᵗe^{i(E_f−E_i)t'/ħ}dt', and the transition probability is proportional to sin²[(E_f−E_i)t/2ħ]/[(E_f−E_i)/2]²; in the long-time limit this function becomes taller and narrower, with area proportional to t, and the limit is 2πħtδ(E_f−E_i); dividing by t gives a constant transition rate. A finite time t corresponds to an energy width of about ħ/t, which is consistent with the energy-time uncertainty relation, and also explains the Fourier-limit width of ultrashort-pulse spectra.

### 詳解 6：反對易關係與泡利原理
二次量子化中費米子產生算符滿足 {c†_i,c†_j}=0，特別是 (c†_i)²=0，表示同一單粒子態不能產生兩次，泡利原理由代數自動保證；交換兩個費米子的符號來自算符重排的負號，與自旋-統計定理相連，後者在相對論場論中由洛倫茲不變性、定域性與能量正定性共同證明。玻色子對易關係則允許同一態巨觀佔據，導向凝聚與雷射的受激輻射。

In second quantisation, fermionic creation operators satisfy {c†_i,c†_j}=0, in particular (c†_i)²=0, meaning that the same single-particle state cannot be created twice, so the Pauli principle is guaranteed automatically by the algebra; the sign change on exchanging two fermions comes from the minus sign in reordering the operators, and is connected with the spin-statistics theorem, which in relativistic field theory is proved jointly from Lorentz invariance, locality and positivity of energy. The bosonic commutation relations, by contrast, allow macroscopic occupation of the same state, leading to condensation and to stimulated emission in lasers.

### 詳解 7：密度矩陣與退相干
純態密度矩陣滿足 ρ²=ρ、Trρ²=1，混合態 Trρ²<1；疊加態 (|0⟩+|1⟩)/√2 的非對角元為 1/2，環境耦合使相位信息洩漏到環境自由度，非對角元以退相干率指數衰減，布居數（對角元）可保持不變，系統在計算基底下變得像經典混合。這解釋了薛定諤貓在現實中迅速變成「死或活」的經典混合，卻不單獨選定哪一個結果。

A pure-state density matrix satisfies ρ²=ρ and Trρ²=1, while a mixed state has Trρ²<1; the off-diagonal elements of the superposition (|0⟩+|1⟩)/√2 are 1/2, and coupling to the environment lets phase information leak into the environmental degrees of freedom, so the off-diagonal elements decay exponentially at the decoherence rate while the populations (the diagonal elements) can remain unchanged, and the system becomes like a classical mixture in the computational basis. This explains why Schrödinger's cat in reality rapidly becomes a classical mixture of "dead or alive", yet does not by itself select which outcome occurs.

### 詳解 8：狄拉克負能解與反粒子
狄拉克方程的負能解若丟棄，會破壞完備性且無法描述局域波包；空穴理論把真空視為填滿的負能海，空穴表現為正電子，Anderson 1932 在宇宙線中發現正電子證實預言。場論圖像更乾淨：負頻模式重新詮釋為反粒子產生算符，真空是最低能態而非無窮海，並自然推廣到玻色子（空穴圖像對玻色子失效）。

If the negative-energy solutions of the Dirac equation were discarded, completeness would be broken and localised wave packets could not be described; hole theory regards the vacuum as a filled sea of negative energy, with a hole behaving as a positron, and Anderson (1932) discovered the positron in cosmic rays, confirming the prediction. The field-theory picture is cleaner: negative-frequency modes are reinterpreted as antiparticle creation operators, the vacuum is the lowest-energy state rather than an infinite sea, and the picture generalises naturally to bosons (whereas the hole picture fails for bosons).

### 詳解 9：WKB 連接公式與隧穿
WKB 近似在轉折點處因經典動量為零而發散，需在轉折點附近線性化勢並用 Airy 函數精確求解，再匹配兩側漸近式，得到相位移動 π/4 的連接公式；由此導出玻爾-索末菲量子化條件與隧穿概率 exp(−2∫κdx/ħ)，指數依賴勢壘下 κ 的積分即「面積」，故 α 衰變壽命對衰變能極端敏感（Geiger–Nuttall 定律），掃描隧穿顯微鏡電流對距離指數敏感亦同理。

The WKB approximation diverges at a turning point because the classical momentum vanishes there; near the turning point one must linearise the potential and solve exactly with Airy functions, then match the asymptotic forms on the two sides, obtaining the connection formulae with a phase shift of π/4; from these follow the Bohr–Sommerfeld quantisation condition and the tunnelling probability exp(−2∫κdx/ħ), whose exponent depends on the integral of κ under the barrier, that is, on its "area", so α-decay lifetimes are extremely sensitive to the decay energy (the Geiger–Nuttall law), and the current of a scanning tunnelling microscope is likewise exponentially sensitive to distance.

### 詳解 10：由散射數據反推勢
實務流程是先以模型勢（如 Woods–Saxon 或 Yukawa 形式）參數化力程與強度，解散射問題預測角度分佈與總截面，再以 χ² 或貝葉斯後驗擬合數據，並檢查參數相關性與模型依賴性；光學定理與分波么正性提供獨立校驗，低能數據主要約束散射長度與有效力程，高能數據約束勢的傅里葉分量。報告結果時必須同時給出統計誤差與模型系統誤差，否則「測得的勢」只是擬合假設的回聲。

The practical procedure is first to parametrise the range and strength with a model potential (such as a Woods–Saxon or Yukawa form), solve the scattering problem to predict the angular distribution and the total cross section, then fit the data with a χ² or a Bayesian posterior, and check parameter correlations and model dependence; the optical theorem and partial-wave unitarity provide independent checks, low-energy data mainly constrain the scattering length and the effective range, and high-energy data constrain the Fourier components of the potential. When reporting results, statistical errors and model systematic errors must be given together, otherwise the "measured potential" is merely an echo of the fitting assumptions.

---

## 五、深度總結 Deep Insights Summary

1. **形式與物理的對應** — 希爾伯特空間、對稱性與近似層級構成高等量子力學的三根支柱；任何計算先定位態空間與對稱性，再選近似，順序不可顛倒。

   **The correspondence between formalism and physics** — Hilbert space, symmetry and the hierarchy of approximations form the three pillars of advanced quantum mechanics; in any calculation, first locate the state space and the symmetry, then choose the approximation, and the order must not be reversed.

2. **散射是微觀世界的量度語言** — 相移、截面與 S 矩陣極點把勢、束縛態與共振壽命連成一體，從冷原子到粒子物理共用同一套字典。

   **Scattering is the measurement language of the microscopic world** — Phase shifts, cross sections and S-matrix poles connect the potential, bound states and resonance lifetimes into a single whole, with the same dictionary shared from cold atoms to particle physics.

3. **多體與場是必然延伸** — 全同粒子對稱性、二次量子化與相對論要求共同指向場論；聲子、庫珀對與光子都是場激發，差別在自由度與對稱性。

   **Many-body physics and fields are the necessary extension** — Identical-particle symmetry, second quantisation and the requirements of relativity jointly point to field theory; phonons, Cooper pairs and photons are all field excitations, differing in their degrees of freedom and symmetries.

4. **詮釋分歧不阻礙工程進展** — 貝爾實驗排除局域隱變量後，糾纏成為可量化的資源，退相干與糾錯把哲學問題轉化為保真度與閾值等工程參數。

   **Interpretational disagreement does not hinder engineering progress** — After Bell experiments excluded local hidden variables, entanglement became a quantifiable resource, and decoherence and error correction turn philosophical problems into engineering parameters such as fidelity and thresholds.

5. **誤差即信息** — 變分上界與實驗值的差距、Born 近似的失效範圍、重整化尺度依賴性，都在告訴我們被忽略的物理有多大；能估計誤差，才算真正掌握近似。

   **Error is information** — The gap between a variational upper bound and the experimental value, the range over which the Born approximation breaks down, and the scale dependence of renormalisation all tell us how large the neglected physics is; only when one can estimate errors has one truly mastered approximation.


**自學建議 Study advice**：精讀 Sakurai 與 Napolitano 的《Modern Quantum Mechanics》散射與全同粒子章節，配合 Griffiths 的入門推導補底；每週完成一組分波或微擾計算並用 Python 數值驗證相移與截面；把氫原子精細結構、氦原子變分與貝爾不等式三個經典計算親手做完，能覆蓋本課程八成核心技巧。

Study advice: read closely the chapters on scattering and identical particles in *Modern Quantum Mechanics* by Sakurai and Napolitano, supplemented by the introductory derivations of Griffiths to shore up the foundations; each week complete a set of partial-wave or perturbation calculations and verify the phase shifts and cross sections numerically with Python; work through the three classic calculations of hydrogen fine structure, the helium variational calculation and Bell inequalities with your own hands, which covers eighty per cent of the core techniques of this course.

**參考學者與年份 References**：Dirac 1928、Dirac 1930、Wigner 1931、Anderson 1932、Fermi 1934、Einstein 1935、Feynman 1948、Dyson 1949、Bohm 1952、Everett 1957、Bell 1964、Wilson 1971、Anderson 1972、Zurek 1981、Aspect 1982、Shor 1994、Grover 1996、Noether 1918、Pauli 1925、Stern 1922。

---

## 六、附錄：量級估算與術語對照 Appendix — Estimates and Glossary

### 常用量級估算 Order-of-magnitude benchmarks
- 氫原子基態能量 13.6 eV，玻爾半徑 a₀≈0.529 Å，精細結構常數 α≈1/137。

  The hydrogen ground-state energy is 13.6 eV, the Bohr radius is a₀≈0.529 Å, and the fine-structure constant is α≈1/137.

- 自旋-軌道分裂約 α²×13.6 eV≈10⁻³ eV 量級，蘭姆位移約 4.4×10⁻⁶ eV（1058 MHz）。

  Spin-orbit splitting is of order α²×13.6 eV≈10⁻³ eV, and the Lamb shift is about 4.4×10⁻⁶ eV (1058 MHz).

- 室溫熱能 kT≈25 meV，決定半導體與化學反應中量子效應是否被熱漲落掩蓋。

  Room-temperature thermal energy kT≈25 meV determines whether quantum effects in semiconductors and chemical reactions are masked by thermal fluctuations.

- 中子熱速度約 2200 m/s，德布羅意波長約 1.8 Å，適合晶體繞射與散射實驗。

  The thermal speed of neutrons is about 2200 m/s and their de Broglie wavelength is about 1.8 Å, suitable for crystal diffraction and scattering experiments.

- 超導能隙約 meV 量級，庫珀對相干長度可達微米，遠大於晶格常數。

  Superconducting gaps are of order meV, and the coherence length of Cooper pairs can reach micrometres, far larger than the lattice constant.

- 量子位元相干時間：超導平台約 100 μs 量級，離子阱可達秒量級，差異反映環境耦合強弱。

  Qubit coherence times are of order 100 μs for superconducting platforms and can reach the order of seconds for ion traps, the difference reflecting the strength of coupling to the environment.

- α 衰變隧穿指數對能量極敏感，能量改變 1 MeV 可使壽命改變多個數量級。

  The α-decay tunnelling exponent is extremely sensitive to energy; a change of 1 MeV in energy can change the lifetime by many orders of magnitude.

- 冷原子散射長度可經 Feshbach 共振調至數千 a₀，進入么正極限的強關聯區。

  The cold-atom scattering length can be tuned via a Feshbach resonance to several thousand a₀, entering the strongly correlated regime of the unitary limit.

- 電子反常磁矩 a_e≈0.001159652，理論與實驗在 10⁻¹² 相對精度上一致。

  The electron anomalous magnetic moment is a_e≈0.001159652, with theory and experiment agreeing to a relative precision of 10⁻¹².

- 貝爾 CHSH 量子最大值 2√2≈2.828，局域實在論上限為 2，實驗值接近量子預測。

  The quantum maximum of the Bell CHSH quantity is 2√2≈2.828, the local-realist bound is 2, and experimental values are close to the quantum prediction.


### 術語對照表 Glossary
| English | 中文 | 一句話定義 |
|---|---|---|
| Hilbert space | 希爾伯特空間 | 量子態所在的完備內積空間 |
| Observable | 可觀測量 | 厄米算符，本徵值為量度結果 |
| Commutator | 對易子 | 量度兩算符不可同時對角化的程度 |
| Degeneracy | 簡併 | 同一能量對應多個獨立態 |
| Partial wave | 分波 | 按角動量 l 分解的散射通道 |
| Phase shift | 相移 | 勢造成的分波相位改變 |
| Cross section | 截面 | 有效靶面積，量度反應概率 |
| Resonance | 共振 | 截面峰與 S 矩陣極點 |
| Perturbation | 微擾 | 可逐階展開的小修正 |
| Variational method | 變分法 | 以試探波函數求能量上界 |
| Selection rule | 選擇定則 | 對稱性禁戒的躍遷 |
| Spin-orbit coupling | 自旋-軌道耦合 | 自旋與軌道角動量的相互作用 |
| Identical particles | 全同粒子 | 不可區分、需對稱化的粒子 |
| Second quantisation | 二次量子化 | 以產生湮滅算符描述多體態 |
| Fock space | 福克空間 | 不同粒子數扇區的直和 |
| Density matrix | 密度矩陣 | 描述純態與混合態的算符 |
| Entanglement | 糾纏 | 不可分離的非經典關聯 |
| Decoherence | 退相干 | 環境導致相位相干喪失 |
| Antiparticle | 反粒子 | 電荷等量子數相反的伙伴 |
| Renormalisation | 重整化 | 吸收發散並定義尺度依賴耦合 |
| Golden rule | 黃金規則 | 躍遷率正比於矩陣元平方 |
| WKB approximation | WKB 近似 | 半經典近似，處理隧穿與量子化 |
| Hartree–Fock | 哈特里-福克 | 自洽平均場多電子方法 |
| Lindblad equation | 林德布拉德方程 | 開放系統主方程標準形式 |
| No-signalling | 不可傳訊 | 糾纏不能傳遞超光速信息 |
| Unitary limit | 么正極限 | 散射長度發散的強相互作用區 |

### 解題檢查清單 Problem-solving checklist
1. 先寫出哈密頓量與邊界條件，標明離散譜與連續譜。

   First write down the Hamiltonian and the boundary conditions, marking the discrete spectrum and the continuous spectrum.

2. 找對稱性：旋轉、宇稱、時間反演、全同粒子交換。

   Look for symmetries: rotation, parity, time reversal, and exchange of identical particles.

3. 比較能量尺度，決定零階問題與微擾的拆法。

   Compare the energy scales, and decide how to split the problem into the zeroth-order part and the perturbation.

4. 檢查簡併：簡併子空間先對角化再展開。

   Check degeneracy: diagonalise within the degenerate subspace first, then expand.

5. 估算下一階修正，確認級數收斂或變分誤差可接受。

   Estimate the next-order correction, and confirm that the series converges or that the variational error is acceptable.

6. 驗證守恆律、么正性與光學定理是否被近似破壞。

   Verify whether conservation laws, unitarity and the optical theorem are broken by the approximation.

7. 把結果翻譯回可量度量：能譜、截面、壽命或躍遷率。

   Translate the result back into measurable quantities: energy spectra, cross sections, lifetimes or transition rates.

8. 報告誤差來源：截斷、基組、模型假設與實驗不確定度。

   Report the sources of error: truncation, basis set, model assumptions and experimental uncertainty.

9. 做量綱檢查與極限檢查，如耦合趨零時回到已知結果。

   Perform dimensional checks and limiting checks, such as recovering known results as the coupling tends to zero.

10. 用數值計算交叉驗證解析近似的適用範圍。

   Cross-check the range of validity of the analytic approximation with a numerical calculation.

