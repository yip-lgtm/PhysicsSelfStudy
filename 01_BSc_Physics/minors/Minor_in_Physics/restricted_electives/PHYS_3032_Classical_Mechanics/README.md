# PHYS 3032 — Classical Mechanics 經典力學（Minor in Physics Restricted Elective）

## 課程定位 Course Orientation

經典力學研究宏觀物體在力作用下如何運動，但這門課的真正目標並非背誦更多公式，而是學習如何選擇最能揭示結構的描述方式。同一個擺、行星或旋轉剛體，可以用牛頓向量方程、拉格朗日純量函數、哈密頓相空間流，或對稱與守恆律來理解；每種語言都使某類問題變得透明，同時遮蔽另一類細節。修讀者應已具備微積分、線性代數與基礎力學，因為推導會頻繁使用偏微分、特徵值與微分方程的定性分析。

Classical mechanics studies how macroscopic bodies move under forces, but the real aim of this course is not to memorise more formulas; it is to learn how to choose the description that best reveals structure. The same pendulum, planet, or rotating rigid body can be understood through Newtonian vector equations, a Lagrangian scalar function, Hamiltonian flow in phase space, or symmetry and conservation laws, and each language makes one class of questions transparent while hiding another. Students should already know calculus, linear algebra, and elementary mechanics, because derivations repeatedly use partial derivatives, eigenvalues, and qualitative analysis of differential equations.

這門課由三條主線交織而成。第一條是變分原理：自然界的軌道使作用量取駐值，由此得到拉格朗日與哈密頓方程，並自然處理約束。第二條是可積系統：中心力、開普勒問題與小振盪之所以可解，是因為守恆量足夠多，能把運動分解為獨立部分。第三條是不可積與混沌：當自由度增加或非線性增強，確定性方程仍可產生對初條件極敏感的行為，預測必須改用相空間幾何與統計語言。

Three threads run through the course. The first is the variational principle: physical trajectories make the action stationary, yielding the Lagrangian and Hamiltonian equations and handling constraints naturally. The second is integrable systems: central forces, the Kepler problem, and small oscillations are solvable because enough conserved quantities exist to separate the motion into independent parts. The third is non-integrability and chaos: as degrees of freedom or nonlinearity grow, deterministic equations can still produce extreme sensitivity to initial conditions, so prediction must switch to phase-space geometry and statistical language.

學習方法上，每條公式都應追問四件事：它假設了甚麼約束、哪些量被守恆、在甚麼極限下失效、以及能否用量綱或特殊情況驗證。例如單擺小角度週期與質量無關，是一個可立即檢驗的預言；但振幅增大時週期變長，顯示線性化只是局部近似。把推導、數值模擬與物理直覺互相對照，是避免把數學技巧誤當物理理解的關鍵。

For every formula, ask four questions: what constraints it assumes, which quantities are conserved, in what limit it fails, and whether dimensions or special cases can check it. The mass-independence of a pendulum's small-angle period, for instance, is an immediately testable prediction, yet the period lengthens at large amplitude, showing that linearisation is only a local approximation. Checking derivations against numerical simulation and physical intuition is the key to not mistaking mathematical technique for physical understanding.

## 雙語關鍵概念表 Bilingual Key Concepts Table

| English | 中文 | Meaning / 意義 |
|---|---|---|
| Generalised coordinate | 廣義座標 | Independent variable specifying configuration / 指定組態的獨立變量 |
| Degree of freedom | 自由度 | Number of independent coordinates / 獨立座標的數目 |
| Holonomic constraint | 完整約束 | Constraint expressible as f(q,t)=0 / 可寫成 f(q,t)=0 的約束 |
| Non-holonomic constraint | 非完整約束 | Velocity constraint not integrable to position form / 不能積分為位置形式的速率約束 |
| Virtual displacement | 虛位移 | Imagined displacement consistent with constraints at fixed time / 固定時間下符合約束的假想位移 |
| d'Alembert's principle | 達朗貝爾原理 | Virtual work of effective forces vanishes / 有效力的虛功為零 |
| Lagrangian | 拉格朗日量 | L = T − V for standard systems / 標準系統中 L = T − V |
| Action | 作用量 | Time integral of the Lagrangian / 拉格朗日量對時間的積分 |
| Hamilton's principle | 哈密頓原理 | Action is stationary for the physical path / 物理路徑使作用量取駐值 |
| Euler–Lagrange equation | 歐拉–拉格朗日方程 | Equation of motion from stationarity / 由駐值條件得到的運動方程 |
| Cyclic coordinate | 循環座標 | Coordinate absent from L; its momentum is conserved / 不出現在 L 中的座標，其動量守恆 |
| Canonical momentum | 正則動量 | p = ∂L/∂q̇ / p = ∂L/∂q̇ |
| Hamiltonian | 哈密頓量 | H = Σpq̇ − L via Legendre transform / 經勒讓德變換 H = Σpq̇ − L |
| Phase space | 相空間 | Space of all (q,p) states / 所有 (q,p) 狀態的空間 |
| Poisson bracket | 泊松括號 | Algebraic measure of how observables evolve / 量度可觀測量如何演化的代數工具 |
| Canonical transformation | 正則變換 | Change of variables preserving Hamilton's equations / 保持哈密頓方程形式的變量變換 |
| Generating function | 生成函數 | Function producing a canonical transformation / 產生正則變換的函數 |
| Hamilton–Jacobi equation | 哈密頓–雅可比方程 | PDE whose solution generates the motion / 其解生成運動的偏微分方程 |
| Noether's theorem | 諾特定理 | Continuous symmetry implies a conservation law / 連續對稱蘊含守恆律 |
| Central force | 中心力 | Force directed along the line to a fixed centre / 沿指向固定中心連線的力 |
| Effective potential | 有效勢 | Potential plus centrifugal barrier / 勢能加離心勢壘 |
| Kepler's laws | 開普勒定律 | Elliptical orbits, equal areas, period law / 橢圓軌道、等面積、週期定律 |
| Scattering angle | 散射角 | Deflection of a particle by a force centre / 粒子被力心偏折的角度 |
| Rutherford scattering | 盧瑟福散射 | Coulomb scattering with cot(θ/2) dependence / 呈 cot(θ/2) 關係的庫侖散射 |
| Moment of inertia | 轉動慣量 | Resistance to angular acceleration / 對角加速度的抵抗 |
| Inertia tensor | 慣量張量 | Matrix relating angular momentum to angular velocity / 連繫角動量與角速度的矩陣 |
| Principal axes | 主軸 | Axes diagonalising the inertia tensor / 使慣量張量對角化的軸 |
| Euler angles | 歐拉角 | Three angles specifying rigid-body orientation / 指定剛體取向的三個角 |
| Euler equations | 歐拉方程 | Torque-free rigid-body equations in body frame / 本體系中無力矩剛體方程 |
| Precession | 進動 | Slow rotation of a spinning body's axis / 旋轉體軸的緩慢轉動 |
| Normal mode | 簡正模式 | Collective oscillation at a single frequency / 以單一頻率振盪的集體模式 |
| Normal coordinates | 簡正座標 | Coordinates decoupling coupled oscillators / 使耦合振子解耦的座標 |
| Damping ratio | 阻尼比 | Damping relative to critical damping / 阻尼相對臨界阻尼的比例 |
| Resonance | 共振 | Large response when driving matches natural frequency / 驅動頻率匹配固有頻率時的大響應 |
| Quality factor | 品質因數 | Sharpness of resonance, energy stored over loss / 共振尖銳度，儲能與損耗之比 |
| Adiabatic invariant | 絕熱不變量 | Quantity nearly conserved under slow change / 緩慢變化下近似守恆的量 |
| KAM theorem | KAM 定理 | Most invariant tori survive small perturbation / 小擾動下多數不變環面存留 |
| Lyapunov exponent | 李雅普諾夫指數 | Rate of exponential separation of nearby trajectories / 鄰近軌道指數分離的速率 |
| Poincaré section | 龐加萊截面 | Lower-dimensional slice of phase-space flow / 相空間流的低維切片 |
| Symplectic integrator | 辛積分器 | Numerical scheme preserving phase-space structure / 保持相空間結構的數值方法 |

## 核心方程速覽 Core Equations at a Glance

以下方程是全課的骨架，後文會逐一推導並討論適用範圍。讀者應留意拉格朗日形式以組態空間為舞台、哈密頓形式以相空間為舞台，而兩者在正則變換下保持的辛結構，正是連接古典力學、統計力學與量子力學的橋樑。

The equations below form the skeleton of the course and will each be derived with their domain of validity. Note that the Lagrangian form lives on configuration space while the Hamiltonian form lives on phase space, and the symplectic structure preserved under canonical transformations is precisely the bridge connecting classical mechanics to statistical and quantum mechanics.

$$S[q]=\int_{t_1}^{t_2} L(q,\dot q,t)\,dt,\qquad \delta S=0$$

$$\frac{d}{dt}\frac{\partial L}{\partial \dot q_i}-\frac{\partial L}{\partial q_i}=Q_i$$

$$\dot q_i=\frac{\partial H}{\partial p_i},\qquad \dot p_i=-\frac{\partial H}{\partial q_i},\qquad H=\sum_i p_i\dot q_i-L$$

$$\frac{df}{dt}=\{f,H\}+\frac{\partial f}{\partial t},\qquad \{f,g\}=\sum_i\left(\frac{\partial f}{\partial q_i}\frac{\partial g}{\partial p_i}-\frac{\partial f}{\partial p_i}\frac{\partial g}{\partial q_i}\right)$$

```mermaid
flowchart TD
    A[Newton: F = ma with constraints] --> B[d'Alembert virtual work]
    B --> C[Lagrangian L = T - V]
    C --> D[Hamiltonian H(q,p)]
    D --> E[Phase-space flow and Poisson brackets]
    D --> F[Hamilton-Jacobi PDE]
    C --> G[Noether: symmetry to conservation]
    E --> H[Chaos, KAM, symplectic integration]
```

## 五個核心心智模型 Five Core Mental Models

### 心智模型一：約束先於力 Mental Model 1: Constraints Before Forces

專家解題時先數自由度與約束，而不是先畫受力圖。珠子穿在旋轉的鐵線上、雙擺、滾動的圓盤，困難往往不在牛頓定律本身，而在約束力未知且方向隨運動改變。選對廣義座標能把完整約束自動吸收進座標定義，使約束力根本不出現；這是拉格朗日方法最實際的威力。反之，若約束是非完整的，例如無滑滾動，座標數目多於自由度，必須保留拉格朗日乘子或改用準座標小心處理。

Experts count degrees of freedom and constraints before drawing force diagrams. For a bead on a rotating wire, a double pendulum, or a rolling disc, the difficulty is rarely Newton's law itself but the unknown constraint forces whose directions change with the motion. Well-chosen generalised coordinates absorb holonomic constraints into the coordinate definitions so constraint forces never appear; this is the most practical power of the Lagrangian method. If the constraint is non-holonomic, as in rolling without slipping, coordinates outnumber degrees of freedom and one must keep Lagrange multipliers or handle quasi-coordinates with care.

這個模型也提醒我們區分「理想約束」與真實接觸。理想約束力不做虛功，這是達朗貝爾原理的假設；但真實鉸鏈有摩擦、鐵線會形變、滾動有阻力，模型誤差正藏在這些被理想化的地方。當實驗與理論不符時，先檢查約束假設，往往比懷疑基本定律更有效率。

This model also distinguishes ideal constraints from real contact. Ideal constraint forces do no virtual work, which is the assumption behind d'Alembert's principle, but real hinges have friction, wires deform, and rolling meets resistance, so modelling error hides exactly in these idealisations. When experiment disagrees with theory, checking the constraint assumptions is usually more productive than doubting the basic laws.

### 心智模型二：對稱即守恆 Mental Model 2: Symmetry Is Conservation

諾特定理把守恆律從經驗巧合提升為結構必然：時間平移對稱給出能量守恆，空間平移給出動量守恆，旋轉對稱給出角動量守恆。專家看到循環座標便立即知道對應正則動量守恆，並用它降維——中心力問題由二維降為一維有效勢問題，正是角動量守恆的成果。守恆量越多，系統越接近可積；尋找隱藏對稱，例如開普勒問題的拉普拉斯–龍格–楞次向量，是高階技巧。

Noether's theorem elevates conservation laws from empirical coincidences to structural necessities: time-translation symmetry gives energy conservation, space translation gives momentum, and rotational symmetry gives angular momentum. Experts see a cyclic coordinate and immediately know the conjugate momentum is conserved, then use it to reduce dimension — the central-force problem collapses to a one-dimensional effective potential precisely because angular momentum is conserved. More conserved quantities mean nearer integrability, and hunting hidden symmetries, such as the Laplace–Runge–Lenz vector in the Kepler problem, is an advanced skill.

但對稱必須是作用量的對稱，且要留意顯含時間的拉格朗日量會破壞能量守恆、非慣性系中的慣性力會偽裝成勢。專家會問：這個守恆量是精確的、近似的（如絕熱不變量），還是只在某個截斷階數成立？把守恆律的成立條件說清楚，與寫出守恆量本身同樣重要。

The symmetry must be a symmetry of the action, however, and an explicitly time-dependent Lagrangian breaks energy conservation while inertial forces in non-inertial frames masquerade as potentials. Experts ask whether a conserved quantity is exact, approximate like an adiabatic invariant, or valid only to some truncation order. Stating the conditions under which a conservation law holds matters as much as writing the quantity down.

### 心智模型三：相空間是真正的舞台 Mental Model 3: Phase Space Is the Real Stage

哈密頓觀點把狀態定義為位置與動量的整體，相空間中的一點代表系統的完整瞬時狀態，演化則是不可壓縮流體般的流動。劉維爾定理說相空間體積守恆，這既解釋了統計力學中系綜的演化，也限制了數值積分器的選擇：普通龍格–庫塔法會讓能量長期漂移，辛積分器則保持辛形式，誤差有界。定點、極限環、不變環面與混沌海，都是相空間幾何的語言。

The Hamiltonian viewpoint defines the state as position and momentum together: a point in phase space is the complete instantaneous state, and evolution is a flow like an incompressible fluid. Liouville's theorem says phase-space volume is conserved, which both explains ensemble evolution in statistical mechanics and constrains numerical integrators — ordinary Runge–Kutta lets energy drift secularly, while symplectic integrators preserve the symplectic form and keep errors bounded. Fixed points, limit cycles, invariant tori, and chaotic seas are all vocabulary of phase-space geometry.

用相圖思考能繞過求解析解的執念。單擺的相圖一眼顯示小振盪的閉合橢圓、分隔線與旋轉運動的區別；雙阱勢的相圖顯示勢壘如何分隔不同運動類型。專家先畫相圖判讀定性行為，再決定是否需要定量解，這種次序在非線性系統中尤其重要，因為解析解多數根本不存在。

Thinking with phase portraits bypasses the obsession with analytic solutions. A pendulum phase portrait shows at a glance the closed ellipses of small oscillation, the separatrix, and rotating motion, while a double-well portrait shows how a barrier separates motion types. Experts sketch the portrait to read qualitative behaviour before deciding whether a quantitative solution is needed, an ordering that matters most for nonlinear systems where analytic solutions usually do not exist.

### 心智模型四：線性化與簡正模式 Mental Model 4: Linearisation and Normal Modes

任何穩定平衡附近的小運動都近似為耦合諧振子，而耦合振子的集體行為可分解為簡正模式：每個模式以單一頻率振盪，所有座標同相或反相。這個模型從分子振動光譜、晶格聲子到橋樑與建築的振動分析無處不在。數學上它是廣義特徵值問題，動能與勢能的二次型同時對角化；物理上它告訴我們能量會在座標之間拍頻交換，但每個模式的能量獨立守恆。

Small motion near any stable equilibrium is approximately a set of coupled harmonic oscillators, whose collective behaviour decomposes into normal modes: each mode oscillates at a single frequency with all coordinates in phase or antiphase. This model appears everywhere from molecular vibrational spectra and lattice phonons to vibration analysis of bridges and buildings. Mathematically it is a generalised eigenvalue problem in which the kinetic and potential quadratic forms are simultaneously diagonalised; physically it says energy beats back and forth between coordinates while each mode's energy is separately conserved.

模型的邊界同樣清晰：振幅大到非線性項不可忽略時，模式之間開始耦合，頻率依賴振幅，甚至出現混沌。專家使用線性化時會估計非線性修正的大小，並知道共振附近小驅動力也能造成大響應，線性模型預言的無限振幅在現實中被阻尼與非線性截斷。

The model's boundary is equally clear: when amplitudes grow until nonlinear terms matter, modes couple, frequencies depend on amplitude, and chaos can appear. Experts estimate the size of nonlinear corrections when linearising, and know that near resonance a small driving force produces a large response, with the linear model's infinite amplitude cut off in reality by damping and nonlinearity.

### 心智模型五：可積性是例外，混沌是常態 Mental Model 5: Integrability Is the Exception, Chaos the Rule

教科書偏愛可解問題，容易造成錯覺以為自然界多數系統可積。事實上三體問題沒有一般解析解，雙擺在能量足夠時混沌，連太陽系的行星軌道在億年尺度上也呈混沌。確定性不等於可預測：正李雅普諾夫指數意味誤差指數放大，預測時限由初始精度與指數共同決定。專家因此區分短期軌道預測、長期統計預測與結構穩定性三種不同問題。

Textbooks favour solvable problems, creating the illusion that most natural systems are integrable. In fact the three-body problem has no general analytic solution, the double pendulum is chaotic at sufficient energy, and even planetary orbits are chaotic on hundred-million-year scales. Determinism is not predictability: a positive Lyapunov exponent means errors grow exponentially, and the prediction horizon is set jointly by initial precision and that exponent. Experts therefore separate short-term trajectory prediction, long-term statistical prediction, and structural stability as three different questions.

KAM 定理給出平衡圖像：小擾動下多數不變環面只是變形而非摧毀，混沌先出現在共振附近的薄層，隨擾動增強而擴大。這解釋了為何行星系統既非完美鐘錶、又能在數十億年保持大致穩定。理解這幅圖像，是從「解方程」進階到「理解動力系統」的門檻。

The KAM theorem gives the balanced picture: under small perturbation most invariant tori merely deform rather than being destroyed, chaos first appears in thin layers near resonances, and these layers widen as perturbation grows. This explains why the planetary system is neither a perfect clock nor quickly unstable, but stays broadly stable for billions of years. Understanding this picture is the threshold from solving equations to understanding dynamical systems.

```mermaid
stateDiagram-v2
    [*] --> StableEquilibrium
    StableEquilibrium --> SmallOscillation: linearise
    SmallOscillation --> NormalModes: diagonalise
    NormalModes --> NonlinearCoupling: amplitude grows
    NonlinearCoupling --> KAMTori: weak perturbation
    NonlinearCoupling --> Chaos: strong perturbation
    KAMTori --> Chaos: resonances overlap
```

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：作用量駐值是自然定律還是數學等價改寫？ Fundamental Disagreement 1: Is Stationary Action a Law of Nature or a Mathematical Rewrite?

支持「自然定律」的一方指出，作用量原理以單一純量函數統一力學、電磁學、廣義相對論與量子場論，費曼路徑積分更顯示古典軌道是量子振幅相長干涉的結果，駐值原理因此有超越力學的本體地位。他們強調，對稱與守恆的聯繫經由作用量最為自然，基本理論幾乎無一例外以拉格朗日量寫成，這不像巧合。

The "law of nature" side notes that the action principle unifies mechanics, electromagnetism, general relativity, and quantum field theory through a single scalar function, and Feynman's path integral shows the classical trajectory emerging from constructive interference of quantum amplitudes, giving stationarity an ontological status beyond mechanics. They stress that the symmetry–conservation link is most natural through the action, and that fundamental theories are almost without exception written as Lagrangians, which hardly looks coincidental.

反方最強論點是等價性與多重性：同一運動方程可由無窮多個拉格朗日量產生，相差全微分項甚至更奇異的變換；而且駐值多數是鞍點而非最小值，「自然界最省力」的目的論敘事在物理上誤導。摩擦等耗散系統還需要額外結構才能納入變分框架，顯示原理的適用範圍並非無條件。他們主張作用量是極成功的組織工具，但把工具實體化是哲學跳躍。

The strongest opposing argument is equivalence and multiplicity: the same equations of motion arise from infinitely many Lagrangians differing by total derivatives or stranger transformations, and stationarity is usually a saddle point rather than a minimum, so the teleological story that nature is economical is physically misleading. Dissipative systems such as friction need extra structure to fit the variational frame at all, showing the principle's reach is conditional. They argue the action is a supremely successful organising tool, but reifying the tool is a philosophical leap.

### 根本分歧二：混沌使決定論失效，還是只限制了我們的知識？ Fundamental Disagreement 2: Does Chaos Defeat Determinism or Only Limit Our Knowledge?

一派認為拉普拉斯妖在原則上仍成立：方程確定性地由初條件決定未來，混沌只是有限精度測量與計算的實務限制，隨著感測與算力進步，預測時限可不斷延長。他們引用天氣預報技巧數十年來的穩步提升為證，認為把混沌讀成形而上學結論是範疇錯誤。

One camp holds that Laplace's demon survives in principle: the equations deterministically fix the future from initial conditions, chaos is merely a practical limit of finite measurement and computation, and prediction horizons keep extending as sensing and computing improve. They cite decades of steady gains in weather forecast skill, arguing that reading chaos as a metaphysical conclusion is a category error.

另一派的最強論點是精度成本的指數爆炸：要把預測時限延長一倍，所需初條件精度要平方級提升，很快撞上量子不確定性與熱噪聲的物理下限，於是「原則上可預測」在任何物理上可實現的意義上都是空話。他們補充，粗粒化與統計描述不是退而求其次，而是混沌系統真正可檢驗的預言形式，如氣候統計而非單日天氣。

The other camp's strongest argument is the exponential cost of precision: doubling the prediction horizon demands squaring the initial precision, which soon hits physical floors set by quantum uncertainty and thermal noise, making "predictable in principle" empty in any physically realisable sense. They add that coarse-grained statistical description is not a fallback but the genuinely testable form of prediction for chaotic systems, as with climate statistics rather than a single day's weather.

### 根本分歧三：古典力學是量子力學的極限，還是獨立自洽的理論？ Fundamental Disagreement 3: Is Classical Mechanics a Limit of Quantum Mechanics or an Independent Theory?

極限派指出，哈密頓–雅可比方程在 ħ→0 時由薛丁格方程以 WKB 近似得到，泊松括號對應對易子，古典相空間是量子態在相干態下期望值的舞台。他們認為古典力學的真理完全寄生於量子力學，保留它只是計算便利，如同保留牛頓引力作為廣義相對論的弱場近似。

The limit camp notes that the Hamilton–Jacobi equation follows from the Schrödinger equation by WKB approximation as ħ→0, Poisson brackets correspond to commutators, and classical phase space is the stage for expectation values of coherent states. They hold that classical mechanics' truth is wholly parasitic on quantum mechanics, retained only for computational convenience, like Newtonian gravity as the weak-field approximation to general relativity.

獨立派的最強論點來自混沌與退相干的張力：古典混沌的指數敏感性在量子系統中被干涉截斷，埃倫費斯特時間之後量子波包不再跟隨古典軌道，兩套理論的對應在混沌系統中以對數方式失效，顯示極限並不一致。他們主張古典力學有自身的概念結構——辛幾何、遍歷性、KAM 理論——這些在量子對應中或消失或變形，不能僅視為近似殘餘。

The independence camp's strongest argument comes from the tension between chaos and decoherence: exponential sensitivity in classical chaos is cut off by interference in quantum systems, and after the Ehrenfest time a quantum wave packet no longer follows the classical trajectory, so the correspondence fails logarithmically for chaotic systems and the limit is non-uniform. They argue classical mechanics has its own conceptual structure — symplectic geometry, ergodicity, KAM theory — which disappears or deforms in the quantum correspondence and cannot be dismissed as approximation residue.

## 十個深度問題 Ten Deep Questions

1. 為何拉格朗日量取 T−V 而非 T+V，符號若反轉會得到甚麼運動？

Why is the Lagrangian T−V rather than T+V, and what motion would the reversed sign produce?

2. 循環座標的守恆動量與牛頓意義的動量有何不同？舉出兩者不相等的例子。

How does a cyclic coordinate's conserved momentum differ from Newtonian momentum? Give an example where they differ.

3. 有效勢中的離心勢壘是真實的力嗎？它在不同參考系中如何呈現？

Is the centrifugal barrier in the effective potential a real force, and how does it appear in different frames?

4. 開普勒軌道為何閉合，而一般中心力軌道多數不閉合？這與隱藏對稱有何關係？

Why are Kepler orbits closed while most central-force orbits are not, and how does this relate to hidden symmetry?

5. 無力矩剛體繞中間主軸的旋轉為何不穩定？這與網球拍定理有何聯繫？

Why is torque-free rotation about the intermediate principal axis unstable, and how does this connect to the tennis racket theorem?

6. 簡正模式的頻率為何與激發方式無關，而各模式的振幅卻取決於初條件？

Why are normal-mode frequencies independent of how the system is excited, while mode amplitudes depend on initial conditions?

7. 共振時線性模型預言無限振幅，現實中由哪三種機制截斷？各自在何時主導？

Linear theory predicts infinite amplitude at resonance; which three mechanisms cut this off in reality, and when does each dominate?

8. 劉維爾定理說相空間體積守恆，混沌系統的吸引子又如何形成？兩者矛盾嗎？

Liouville's theorem conserves phase-space volume, yet chaotic systems form attractors; are these in contradiction?

9. 辛積分器為何能在能量不精確守恆的情況下，長期軌道反而比高階龍格–庫塔更可信？

Why can a symplectic integrator give more trustworthy long-term orbits than high-order Runge–Kutta despite not conserving energy exactly?

10. 絕熱不變量在參數緩慢變化時近似守恆，這與量子力學的絕熱定理有何深層聯繫？

Adiabatic invariants are nearly conserved under slow parameter change; what is the deep connection to the quantum adiabatic theorem?

```mermaid
graph LR
    Q1[Q1 sign of L] --> V[Variational structure]
    Q2[Q2 cyclic momentum] --> S[Symmetry]
    Q3[Q3 centrifugal barrier] --> R[Rotating frames]
    Q4[Q4 closed orbits] --> S
    Q5[Q5 intermediate axis] --> G[Rigid-body geometry]
    Q6[Q6 normal modes] --> L[Linearisation]
    Q7[Q7 resonance cutoff] --> L
    Q8[Q8 Liouville vs attractor] --> P[Phase space]
    Q9[Q9 symplectic integration] --> P
    Q10[Q10 adiabatic invariant] --> S
```

## Deep Dive 1：拉格朗日力學與變分原理 Lagrangian Mechanics and the Variational Principle

拉格朗日方法的起點是達朗貝爾原理：理想約束力不做虛功，於是牛頓方程投影到符合約束的虛位移方向後，約束力消失。把笛卡兒座標換成廣義座標，動能成為廣義速度的二次型，整理後即得歐拉–拉格朗日方程。哈密頓原理給出等價的整體表述：真實路徑使作用量在固定端點的變分下取駐值。兩條推導路線——微分形式與積分形式——在完整約束下等價，但積分形式更容易推廣到場論與相對論。

The Lagrangian method starts from d'Alembert's principle: ideal constraint forces do no virtual work, so projecting Newton's equations onto constraint-consistent virtual displacements eliminates them. Changing from Cartesian to generalised coordinates makes the kinetic energy a quadratic form in generalised velocities, and rearranging yields the Euler–Lagrange equations. Hamilton's principle gives the equivalent global statement: the true path makes the action stationary under fixed-endpoint variations. The differential and integral routes are equivalent for holonomic constraints, but the integral form generalises far more readily to field theory and relativity.

非保守力以廣義力 Q_i 進入方程右邊，瑞利耗散函數可處理正比於速度的摩擦，拉格朗日乘子則同時解出約束力大小——這在工程上重要，因為鉸鏈與軌道的受力決定材料強度需求。顯含時間的約束如旋轉鐵線上的珠子，動能出現線性與常數項，能量不再守恆但雅可比積分可能守恆，專家會逐項檢查 T 的齊次分解。

Non-conservative forces enter as generalised forces Q_i on the right-hand side, a Rayleigh dissipation function handles velocity-proportional friction, and Lagrange multipliers recover constraint force magnitudes — important in engineering because hinge and track loads set material strength requirements. Explicitly time-dependent constraints, like a bead on a rotating wire, add linear and constant terms to the kinetic energy; energy is no longer conserved though a Jacobi integral may be, and experts check the homogeneous decomposition of T term by term.

$$T=T_2+T_1+T_0,\qquad h=\sum_i \dot q_i\frac{\partial L}{\partial \dot q_i}-L=T_2-T_0+V$$

上式中 h 是雅可比積分，當 L 不顯含時間時守恆；只有約束不隨時間變化（T_1=T_0=0）時它才等於總能量 E=T+V。混淆 h 與 E 是常見錯誤，旋轉約束問題正是檢驗理解的試金石。

Here h is the Jacobi integral, conserved when L has no explicit time dependence; it equals total energy E=T+V only when constraints are time-independent so T_1=T_0=0. Confusing h with E is a common error, and rotating-constraint problems are the litmus test of understanding.

```mermaid
sequenceDiagram
    participant N as Newton equations
    participant D as d'Alembert projection
    participant L as Lagrangian L(q,qdot,t)
    participant E as Euler-Lagrange equations
    N->>D: project onto virtual displacements
    D->>L: choose generalised coordinates
    L->>E: vary the action, delta S = 0
    E-->>N: check against force balance
```

## Deep Dive 2：哈密頓力學、相空間與正則變換 Hamiltonian Mechanics, Phase Space, and Canonical Transformations

勒讓德變換把自變量由速度換成正則動量，得到哈密頓量 H(q,p,t) 與一對一階方程。階數降低不是免費的：變量數目加倍，但結構變得對稱，q 與 p 地位對等，這正是辛幾何的入口。泊松括號把「可觀測量如何演化」寫成代數運算，守恆條件 {f,H}=0 與循環座標的判據統一；量子力學把泊松括號換成對易子除以 iħ，古典結構的影子清晰可見。

The Legendre transform trades velocity for canonical momentum, giving the Hamiltonian H(q,p,t) and a pair of first-order equations. The order reduction is not free: variables double, but the structure becomes symmetric with q and p on equal footing, which is the doorway to symplectic geometry. Poisson brackets express how observables evolve as an algebraic operation, unifying the conservation condition {f,H}=0 with the cyclic-coordinate criterion; quantum mechanics replaces the bracket by the commutator over iħ, and the classical structure's shadow is clearly visible.

正則變換是保持哈密頓方程形式的座標變換，由生成函數產生，其威力在於尋找使新哈密頓量與某座標無關的變換，從而積分運動。哈密頓–雅可比方程把這推到極致：求主函數 S(q,α,t) 滿足偏微分方程，新座標全部循環，運動平凡。開普勒問題與諧振子可由此完整求解；但一般系統的哈密頓–雅可比方程與原問題一樣難，它的價值在理論結構與半古典近似，而非萬能演算法。

Canonical transformations preserve the form of Hamilton's equations and are generated by generating functions; their power lies in finding variables in which the new Hamiltonian ignores some coordinate, thereby integrating the motion. The Hamilton–Jacobi equation pushes this to the limit: find a principal function S(q,α,t) satisfying a partial differential equation so all new coordinates are cyclic and motion is trivial. The Kepler problem and harmonic oscillator yield completely this way, but for general systems the Hamilton–Jacobi equation is as hard as the original problem — its value is theoretical structure and semiclassical approximation, not a universal algorithm.

$$\frac{\partial S}{\partial t}+H\left(q,\frac{\partial S}{\partial q},t\right)=0,\qquad p_i=\frac{\partial S}{\partial q_i},\quad \beta_i=\frac{\partial S}{\partial \alpha_i}$$

作用量–角變量是正則變換的成熟形態：對週期運動，作用量 J=(1/2π)∮p dq 在緩慢改變參數時近似守恆，角變量以頻率 ω=∂H/∂J 均勻增長。舊量子論用 J=nħ 量子化，現代天體力學用它分析共振與長期穩定性，同一工具跨越三個時代。

Action–angle variables are the mature form of canonical transformation: for periodic motion the action J=(1/2π)∮p dq is nearly conserved under slow parameter change, while the angle grows uniformly at frequency ω=∂H/∂J. The old quantum theory quantised J=nħ, and modern celestial mechanics uses the same variables to analyse resonances and long-term stability — one tool spanning three eras.

```mermaid
mindmap
  root((Hamiltonian structure))
    Phase space
      Liouville volume conservation
      Fixed points and separatrices
    Poisson algebra
      Conservation condition
      Quantum commutator limit
    Canonical transformations
      Generating functions
      Action-angle variables
    Hamilton-Jacobi
      Principal function
      WKB connection
```

## Deep Dive 3：中心力、開普勒問題與散射 Central Forces, the Kepler Problem, and Scattering

中心力問題是守恆律降維的典範：角動量守恆使運動限制在平面，面積速率恆定即開普勒第二定律；用角動量消去角座標後，徑向運動等價於一維粒子在有效勢中運動，離心項 l²/(2mr²) 形成勢壘。軌道形狀由比奈方程直接給出，逆平方力得到圓錐曲線，束縛態為橢圓，週期定律 T²∝a³ 隨之而來。約化質量把二體問題化為一體，是全課反覆使用的化簡手法。

The central-force problem is the exemplar of reduction by conservation laws: angular momentum conservation confines motion to a plane, constant areal velocity is Kepler's second law, and eliminating the angular coordinate with angular momentum makes radial motion equivalent to a one-dimensional particle in an effective potential, with the centrifugal term l²/(2mr²) forming a barrier. Orbit shape follows directly from the Binet equation; the inverse-square force gives conic sections, bound states are ellipses, and the period law T²∝a³ follows. Reduced mass converting two bodies to one is a simplification reused throughout the course.

伯特蘭定理劃出邊界：只有逆平方與胡克定律使所有束縛軌道閉合，其他中心力產生進動的玫瑰形軌道。水星近日點進動在扣除行星擾動後仍有每世紀約 43 角秒的殘差，正是牛頓理論失效、廣義相對論登場的歷史證據。散射問題則把同一套有效勢用於非束縛軌道，盧瑟福公式預言大角度散射的稀有事件，蓋革–馬斯登實驗由此推翻湯姆森原子模型。

Bertrand's theorem marks the boundary: only the inverse-square and Hooke laws make all bound orbits closed, while other central forces produce precessing rosette orbits. Mercury's perihelion precession retains a residual of about 43 arcseconds per century after planetary perturbations are subtracted, the historical evidence where Newtonian theory fails and general relativity enters. Scattering applies the same effective potential to unbound orbits; the Rutherford formula predicts rare large-angle events, and the Geiger–Marsden experiment thereby overturned Thomson's atomic model.

$$V_{\mathrm{eff}}(r)=V(r)+\frac{l^2}{2mr^2},\qquad \frac{d^2u}{d\theta^2}+u=-\frac{m}{l^2u^2}F\!\left(\frac{1}{u}\right),\quad u=\frac{1}{r}$$

$$\left(\frac{d\sigma}{d\Omega}\right)_{\mathrm{Rutherford}}=\left(\frac{kq_1q_2}{4E\sin^2(\theta/2)}\right)^2$$

維里定理為束縛系統提供時間平均的能量分配：逆平方勢中 2⟨T⟩=−⟨V⟩，諧振子中 ⟨T⟩=⟨V⟩。它不需解軌道即可由觀測速度估計星系團質量，是天文物理中暗物質證據的古典根源之一，顯示中心力理論的觸角遠超行星運動。

The virial theorem gives time-averaged energy partition for bound systems: 2⟨T⟩=−⟨V⟩ for inverse-square potentials and ⟨T⟩=⟨V⟩ for the harmonic oscillator. It estimates galaxy-cluster masses from observed velocities without solving orbits, one classical root of the dark-matter evidence in astrophysics, showing how far central-force theory reaches beyond planetary motion.

## Deep Dive 4：剛體運動與歐拉方程 Rigid-Body Motion and Euler's Equations

剛體的組態由質心位置與取向決定，取向需要三個歐拉角，其運動學方程在 θ=0 處奇異——這是座標奇異性而非物理奇異性，太空飛行器的姿態控制因此改用四元數。轉動動能寫成角速度的二次型，慣量張量對角化給出主軸與主轉動慣量；角動量一般不平行於角速度，這一事實是進動、章動與中間軸不穩定性的共同根源。

A rigid body's configuration is fixed by centre-of-mass position and orientation; orientation needs three Euler angles whose kinematic equations are singular at θ=0 — a coordinate singularity, not a physical one, which is why spacecraft attitude control uses quaternions instead. Rotational kinetic energy is a quadratic form in angular velocity, diagonalising the inertia tensor gives principal axes and moments, and angular momentum is generally not parallel to angular velocity, the common root of precession, nutation, and intermediate-axis instability.

無力矩運動在角動量球面與能量橢球面的交線上進行，幾何圖像直接預言穩定性：繞最大與最小慣量軸的旋轉穩定，繞中間軸不穩定，網球拍與太空站的翻轉影片是同一現象。重力場中的對稱陀螺則由有效勢分析進動與章動，快速陀螺的進動速率近似 Mgr/(I₃ω₃)，自轉越快進動越慢——反直覺卻可由角動量向量被力矩側向推動理解。

Torque-free motion runs along the intersection of the angular-momentum sphere with the energy ellipsoid, and the geometry directly predicts stability: rotation about the largest and smallest inertia axes is stable, about the intermediate axis unstable, with tennis-racket flips and space-station videos showing the same phenomenon. A symmetric top in gravity is analysed by effective potential for precession and nutation; a fast top precesses at approximately Mgr/(I₃ω₃), spinning faster precessing slower — counterintuitive, yet clear once torque is seen pushing the angular-momentum vector sideways.

$$I_1\dot\omega_1-(I_2-I_3)\omega_2\omega_3=N_1,\quad I_2\dot\omega_2-(I_3-I_1)\omega_3\omega_1=N_2,\quad I_3\dot\omega_3-(I_1-I_2)\omega_1\omega_2=N_3$$

```mermaid
flowchart LR
    A[Inertia tensor] --> B{Diagonalise}
    B --> C[Principal axes I1 I2 I3]
    C --> D[Angular momentum L = I omega]
    D --> E{L parallel to omega?}
    E -->|yes, principal axis| F[Steady rotation]
    E -->|no| G[Precession and nutation]
    G --> H[Intermediate axis: unstable flip]
```

## Deep Dive 5：小振盪、共振與混沌 Small Oscillations, Resonance, and Chaos

小振盪理論把任意穩定平衡線性化，廣義特徵值問題 (K−ω²M)a=0 給出簡正頻率與模式形狀。雙耦合擺的同相與反相模式、晶格的聲學與光學支、分子振動的對稱與反對稱伸縮，都是同一數學。加入阻尼與週期驅動後，響應由傳遞函數描述，共振峰寬由品質因數 Q 決定；工程上避開共振與利用共振（感測器、樂器、核磁共振）是同一枚硬幣的兩面。

Small-oscillation theory linearises about any stable equilibrium, and the generalised eigenvalue problem (K−ω²M)a=0 gives normal frequencies and mode shapes. In-phase and antiphase modes of coupled pendulums, acoustic and optical branches of a lattice, and symmetric and antisymmetric molecular stretches are the same mathematics. Adding damping and periodic driving, response is described by a transfer function whose resonance width is set by the quality factor Q; avoiding resonance in engineering and exploiting it in sensors, instruments, and magnetic resonance are two sides of one coin.

非線性把圖像徹底改變。受驅動阻尼擺、杜芬振子與雙擺在參數空間中出現倍週期分岔級聯、奇異吸引子與對初條件的指數敏感性。龐加萊截面把連續流化為離散映射，KAM 環面、共振島與混沌海在同一張圖上共存。數值上，辛積分器與李雅普諾夫指數計算成為標準工具；概念上，預測從「軌道在哪裡」轉向「不變測度與傳輸速率是多少」。

Nonlinearity transforms the picture entirely. The driven damped pendulum, Duffing oscillator, and double pendulum show period-doubling cascades, strange attractors, and exponential sensitivity in parameter space. Poincaré sections turn continuous flow into discrete maps where KAM tori, resonance islands, and chaotic seas coexist in one picture. Numerically, symplectic integrators and Lyapunov-exponent computation become standard tools; conceptually, prediction shifts from where the trajectory is to what the invariant measure and transport rates are.

$$M\ddot q+Kq=0,\qquad \det(K-\omega^2M)=0,\qquad \lambda=\lim_{t\to\infty}\frac{1}{t}\ln\frac{|\delta x(t)|}{|\delta x(0)|}$$

```mermaid
timeline
    title From integrable to chaotic
    1687 : Newton Principia
    1788 : Lagrange analytical mechanics
    1834 : Hamilton variational formulation
    1890 : Poincare three-body instability
    1918 : Noether symmetry theorem
    1954 : Kolmogorov invariant tori idea
    1963 : Lorenz strange attractor
```

## 十道詳解 Ten Worked Solutions

### 詳解 1：旋轉鐵線上的珠子 Solution 1: Bead on a Rotating Wire

質量 m 的珠子穿在以恆定角速度 Ω 繞鉛直軸旋轉的水平直鐵線上，距軸 r 為廣義座標。動能含徑向與切向兩部分，T=½m(ṙ²+Ω²r²)，無勢能，故 L=½mṙ²+½mΩ²r²。歐拉–拉格朗日方程給出 r̈−Ω²r=0，解為指數增長 r=Ae^{Ωt}+Be^{−Ωt}：珠子被「離心力」甩出，但在本體非慣性系看是慣性效應，在慣性系看則是鐵線正壓力提供切向加速、徑向無力而直線運動的幾何結果。

A bead of mass m slides on a horizontal straight wire rotating about a vertical axis at constant angular speed Ω, with distance r from the axis as generalised coordinate. Kinetic energy has radial and tangential parts, T=½m(ṙ²+Ω²r²), with no potential, so L=½mṙ²+½mΩ²r². The Euler–Lagrange equation gives r̈−Ω²r=0 with exponentially growing solution r=Ae^{Ωt}+Be^{−Ωt}: the bead is flung out by "centrifugal force," which is an inertial effect in the rotating frame but, in the inertial frame, the geometric result of straight-line motion with the wire's normal force supplying tangential acceleration.

取 Ω=2 rad/s、r(0)=0.10 m、ṙ(0)=0，則 r=0.10cosh(2t) m，t=1 s 時 r≈0.376 m。能量 E=½m(ṙ²+Ω²r²) 不守恆，因為馬達維持 Ω 恆定需做功；守恆的是雅可比積分 h=½mṙ²−½mΩ²r²，代入解驗證 h=−0.02m（SI）恆定。這題同時檢驗約束顯含時間時 h 與 E 的區別。

With Ω=2 rad/s, r(0)=0.10 m, and ṙ(0)=0, r=0.10cosh(2t) m, reaching r≈0.376 m at t=1 s. Energy E=½m(ṙ²+Ω²r²) is not conserved because the motor maintaining constant Ω does work; the conserved quantity is the Jacobi integral h=½mṙ²−½mΩ²r², and substituting the solution confirms h=−0.02m in SI units throughout. The problem tests exactly the distinction between h and E for time-dependent constraints.

### 詳解 2：單擺大振幅週期 Solution 2: Large-Amplitude Pendulum Period

長 l 的單擺方程為 θ̈+(g/l)sinθ=0。能量守恆給出 θ̇²=(2g/l)(cosθ−cosθ₀)，週期積分化為第一類完全橢圓積分 T=4√(l/g)K(sin(θ₀/2))。展開得 T≈2π√(l/g)[1+θ₀²/16+11θ₀⁴/3072+…]，小角度結果只是首項。

A pendulum of length l obeys θ̈+(g/l)sinθ=0. Energy conservation gives θ̇²=(2g/l)(cosθ−cosθ₀), and the period integral becomes the complete elliptic integral of the first kind, T=4√(l/g)K(sin(θ₀/2)). Expanding, T≈2π√(l/g)[1+θ₀²/16+11θ₀⁴/3072+…], of which the small-angle result is only the first term.

取 l=1.00 m、g=9.81 m/s²，小角度週期為 2.006 s。振幅 θ₀=60°=1.047 rad 時修正因子約 1+0.0685+0.0043=1.073，週期約 2.15 s，比小角度值長 7%。擺鐘設計者用小振幅並以溫度補償擺長，正是為了把這類修正壓到可校準範圍；振幅趨近 180° 時週期發散，對應分隔線運動。

For l=1.00 m and g=9.81 m/s² the small-angle period is 2.006 s. At amplitude θ₀=60°=1.047 rad the correction factor is about 1+0.0685+0.0043=1.073, giving a period near 2.15 s, seven percent longer. Pendulum-clock designers use small amplitudes and temperature-compensated rods precisely to keep such corrections calibratable, and as amplitude approaches 180° the period diverges, corresponding to separatrix motion.

### 詳解 3：開普勒第三定律數值驗證 Solution 3: Numerical Check of Kepler's Third Law

圓軌道中引力提供向心力，GMm/r²=mv²/r 且 v=2πr/T，得 T²=4π²r³/(GM)。橢圓軌道把 r 換成半長軸 a，結論不變。地球 a=1.496×10¹¹ m、GM☉=1.327×10²⁰ m³/s²，代入 T=2π√(a³/GM)=3.16×10⁷ s≈365 日，與觀測相符，驗證公式與常數自洽。

For a circular orbit gravity supplies centripetal force, GMm/r²=mv²/r with v=2πr/T, giving T²=4π²r³/(GM). For elliptical orbits r is replaced by the semi-major axis a with the same conclusion. With Earth's a=1.496×10¹¹ m and GM☉=1.327×10²⁰ m³/s², T=2π√(a³/GM)=3.16×10⁷ s≈365 days, matching observation and confirming the formula and constants are self-consistent.

反過來用月球繞地球：a=3.84×10⁸ m、T=27.3 日=2.36×10⁶ s，解出 GM⊕=4π²a³/T²≈4.0×10¹⁴ m³/s²，與地面 g=GM/R² 給出的數值一致。這展示同一條定律如何跨越尺度把天文觀測與地面重力連起來，也是牛頓「月球檢驗」的現代版本。

Inversely, using the Moon about Earth with a=3.84×10⁸ m and T=27.3 days=2.36×10⁶ s gives GM⊕=4π²a³/T²≈4.0×10¹⁴ m³/s², consistent with the value from surface gravity g=GM/R². This shows one law linking astronomical observation to terrestrial gravity across scales — the modern version of Newton's Moon test.

### 詳解 4：盧瑟福散射估計 Solution 4: Rutherford Scattering Estimate

α 粒子（電荷 2e）以能量 E 射向金核（電荷 79e），瞄準距離 b 與散射角關係為 b=(k·2e·79e/(2E))cot(θ/2)。取 E=5 MeV=8.0×10⁻¹³ J，k e²=2.307×10⁻²⁸ J·m，係數 k·158e²/(2E)=2.28×10⁻¹⁴ m。θ=90° 時 cot45°=1，b≈2.3×10⁻¹⁴ m，遠小於原子半徑 10⁻¹⁰ m，顯示正電荷集中在極小核內。

An alpha particle of charge 2e and energy E scattering from a gold nucleus of charge 79e obeys b=(k·2e·79e/(2E))cot(θ/2) for impact parameter b and scattering angle θ. With E=5 MeV=8.0×10⁻¹³ J and ke²=2.307×10⁻²⁸ J·m, the coefficient k·158e²/(2E)=2.28×10⁻¹⁴ m. At θ=90°, cot45°=1 so b≈2.3×10⁻¹⁴ m, far smaller than the atomic radius 10⁻¹⁰ m, showing positive charge concentrated in a tiny nucleus.

散射至 90° 以上的截面 σ=πb²≈1.6×10⁻²⁷ m²。金箔厚 1 μm、原子數密度約 5.9×10²⁸ m⁻³，面密度 5.9×10²² m⁻²，散射概率約 9.6×10⁻⁵，即約萬分之一，與蓋革–馬斯登「約八千分之一反彈」的量級相符。古典散射公式在此給出正確量級，儘管原子結構的完整解釋需要量子力學。

The cross-section for scattering beyond 90° is σ=πb²≈1.6×10⁻²⁷ m². For gold foil 1 μm thick with number density about 5.9×10²⁸ m⁻³, the areal density is 5.9×10²² m⁻² and the scattering probability about 9.6×10⁻⁵, roughly one in ten thousand, matching the order of Geiger and Marsden's one-in-eight-thousand rebound rate. The classical scattering formula gives the right magnitude here even though the full explanation of atomic structure needs quantum mechanics.

### 詳解 5：雙耦合擺簡正模式 Solution 5: Normal Modes of Coupled Pendulums

兩個相同單擺（長 l、質量 m）以勁度 k 的彈簧在擺錘處耦合，小角度方程為 θ̈₁+(g/l)θ₁+(k/m)(θ₁−θ₂)=0 與對稱的第二式。設模式 θ₁=Acosωt、θ₂=±Acosωt，同相模式彈簧不伸長，ω₊²=g/l；反相模式彈簧伸長加倍，ω₋²=g/l+2k/m。模式形狀由對稱性決定，頻率分裂量度耦合強度。

Two identical pendulums of length l and mass m coupled by a spring of stiffness k at the bobs obey, at small angles, θ̈₁+(g/l)θ₁+(k/m)(θ₁−θ₂)=0 and its symmetric partner. Trying modes θ₁=Acosωt with θ₂=±Acosωt, the in-phase mode never stretches the spring so ω₊²=g/l, while the antiphase mode stretches it doubly so ω₋²=g/l+2k/m. Symmetry fixes the mode shapes and the frequency splitting measures coupling strength.

取 l=1.0 m、k/m=0.50 s⁻²，則 ω₊=3.13 rad/s、ω₋=3.29 rad/s。只拉動一個擺釋放，運動是兩模式疊加，能量以拍頻 (ω₋−ω₊)/2π≈0.025 Hz 在兩擺間交換，約 40 s 完成一次轉移。分子振動與耦合諧振腔中的模式分裂與能量交換，遵循完全相同的數學。

With l=1.0 m and k/m=0.50 s⁻², ω₊=3.13 rad/s and ω₋=3.29 rad/s. Displacing only one pendulum excites both modes, and energy beats between the pendulums at (ω₋−ω₊)/2π≈0.025 Hz, transferring fully in about 40 s. Mode splitting and energy exchange in molecular vibrations and coupled optical cavities follow exactly the same mathematics.

### 詳解 6：受驅動阻尼振子共振 Solution 6: Driven Damped Oscillator Resonance

方程 mẍ+cẋ+kx=F₀cosωt 的穩態振幅為 A(ω)=(F₀/m)/√[(ω₀²−ω²)²+(2ζω₀ω)²]，其中 ω₀=√(k/m)、ζ=c/(2√(km))。取 m=1 kg、k=100 N/m、ζ=0.05、F₀=1 N，則 ω₀=10 rad/s，靜撓度 F₀/k=0.01 m，共振振幅約為靜撓度的 1/(2ζ)=10 倍，即 0.10 m。

The steady-state amplitude for mẍ+cẋ+kx=F₀cosωt is A(ω)=(F₀/m)/√[(ω₀²−ω²)²+(2ζω₀ω)²], with ω₀=√(k/m) and ζ=c/(2√(km)). For m=1 kg, k=100 N/m, ζ=0.05, and F₀=1 N, ω₀=10 rad/s, static deflection F₀/k=0.01 m, and resonant amplitude about 1/(2ζ)=10 times static, namely 0.10 m.

品質因數 Q=1/(2ζ)=10，共振峰半功率寬 Δω≈ω₀/Q=1 rad/s。相位在共振處落後驅動力 90°，速度與力同相，功率輸入最大。橋樑與機械設計把固有頻率避開激勵頻率至少數個 Δω；相反，諧振感測器追求高 Q 以提高頻率分辨，代價是響應時間約 Q/ω₀=1 s 的遲緩。

The quality factor Q=1/(2ζ)=10 and the half-power width Δω≈ω₀/Q=1 rad/s. At resonance displacement lags the drive by 90°, velocity is in phase with force, and power input is maximal. Bridge and machine design keeps natural frequencies several Δω away from excitation, while resonant sensors pursue high Q for frequency resolution at the cost of a slow response time near Q/ω₀=1 s.

### 詳解 7：陀螺進動估計 Solution 7: Gyroscope Precession Estimate

對稱陀螺質量 M=0.50 kg、質心距支點 r=0.05 m、自轉慣量 I₃=1.0×10⁻⁴ kg·m²、自轉 ω₃=200 rad/s。快速陀螺近似進動速率 Ω≈Mgr/(I₃ω₃)=0.50×9.81×0.05/(1.0×10⁻⁴×200)=0.245/0.020≈12 rad/s，週期約 0.52 s。條件 I₃ω₃≫√(I₁Mgr) 是否成立應事後檢查，否則章動不可忽略。

A symmetric top of mass M=0.50 kg with centre of mass r=0.05 m from the pivot, spin inertia I₃=1.0×10⁻⁴ kg·m², and spin ω₃=200 rad/s precesses in the fast-top approximation at Ω≈Mgr/(I₃ω₃)=0.50×9.81×0.05/(1.0×10⁻⁴×200)=0.245/0.020≈12 rad/s, a period near 0.52 s. The condition I₃ω₃≫√(I₁Mgr) should be checked afterwards, otherwise nutation cannot be ignored.

直覺圖像：角動量主要沿自轉軸，力矩 Mgr sinθ 水平且垂直於角動量，只改變其方向不改變大小，軸端因此畫圓。地球的歲差是同一物理：日月引力對赤道隆起的力矩使地軸以約 26,000 年週期進動，速率雖慢，機制與桌面陀螺無異。

The intuitive picture: angular momentum lies mainly along the spin axis, torque Mgr sinθ is horizontal and perpendicular to it, changing only its direction, so the axis tip traces a circle. Earth's axial precession is the same physics — solar and lunar torques on the equatorial bulge drive the axis around with a period near 26,000 years; the rate is slow but the mechanism identical to a desktop top.

### 詳解 8：中間軸不穩定性 Solution 8: Intermediate-Axis Instability

無力矩剛體主慣量 I₁<I₂<I₃，繞中間軸以 ω₂=Ω 旋轉並加小擾動。歐拉方程線性化給出擾動增長率 λ=Ω√[(I₃−I₂)(I₂−I₁)/(I₁I₃)]，為實數即指數不穩定；繞 I₁ 或 I₃ 軸同法得虛數增長率，即穩定振盪。取 I₁=1、I₂=2、I₃=3（任意單位）、Ω=10 rad/s，λ=10√[(1×1)/(1×3)]≈5.8 s⁻¹，擾動 e 倍時間約 0.17 s。

For a torque-free rigid body with principal moments I₁<I₂<I₃ spinning about the intermediate axis at ω₂=Ω, linearising Euler's equations gives perturbation growth rate λ=Ω√[(I₃−I₂)(I₂−I₁)/(I₁I₃)], real and hence exponentially unstable, while the same calculation about the I₁ or I₃ axes gives imaginary rates, meaning stable oscillation. With I₁=1, I₂=2, I₃=3 in arbitrary units and Ω=10 rad/s, λ=10√[(1×1)/(1×3)]≈5.8 s⁻¹, an e-folding time near 0.17 s.

能量與角動量大小同時守恆，翻轉不是耗散造成的，而是相空間中鞍點附近的軌道幾何。太空飛行器若繞中間軸自轉穩定，內部耗散（如燃料晃動）反而使它轉向最大慣量軸，這是衛星自旋穩定設計的歷史教訓：耗散把系統推向給定角動量下能量最低的狀態。

Energy and angular-momentum magnitude are both conserved, so the flip is not caused by dissipation but by orbit geometry near a saddle point in phase space. If a spacecraft spins about its intermediate axis, internal dissipation such as fuel sloshing drives it toward the maximum-inertia axis — the historical lesson of spin-stabilised satellite design, since dissipation pushes the system to the lowest energy state at fixed angular momentum.

### 詳解 9：混沌預測時限 Solution 9: Chaotic Prediction Horizon

系統最大李雅普諾夫指數 λ=0.9 日⁻¹（與大氣誤差增長同量級），初始誤差 δ₀=10⁻⁶（相對單位），容許誤差 δ=0.1。由 δ(t)=δ₀e^{λt} 解出 t=(1/λ)ln(δ/δ₀)=(1/0.9)ln(10⁵)≈12.8 日。初始精度提高十倍只多買 ln10/0.9≈2.6 日，這是天氣預報約兩週上限的數學根源，與計算機速度無關。

A system with largest Lyapunov exponent λ=0.9 per day, comparable to atmospheric error growth, initial error δ₀=10⁻⁶ in relative units, and tolerable error δ=0.1 gives, from δ(t)=δ₀e^{λt}, a horizon t=(1/λ)ln(δ/δ₀)=(1/0.9)ln(10⁵)≈12.8 days. Improving initial precision tenfold buys only ln10/0.9≈2.6 extra days, the mathematical root of the roughly two-week weather forecast limit, independent of computer speed.

雙擺的 λ 隨能量變化，低能量近可積時 λ≈0，高能量時量級為 √(g/l)。報告混沌結論時必須同時給出參數區間與 λ 的估計方法，只說「系統是混沌的」而不給數值，在科學上幾乎沒有內容。

The double pendulum's λ varies with energy, near zero in the low-energy near-integrable regime and of order √(g/l) at high energy. Reporting a chaos conclusion requires the parameter regime and the method used to estimate λ; saying merely that a system is chaotic, without numbers, has almost no scientific content.

### 詳解 10：絕熱不變量與擺長緩變 Solution 10: Adiabatic Invariant and Slowly Shortened Pendulum

單擺長度緩慢縮短，作用量 J=E/ω（諧振子）近似守恆，ω=√(g/l)。擺長由 1.00 m 縮至 0.25 m，ω 變為兩倍，故能量 E=Jω 變為兩倍，振幅角度由 E≈½mglθ₀² 得 θ₀∝l^{−3/4}，變為 2^{3/2}≈2.83 倍。縮短過程中拉力做功輸入能量，絕熱不變量把功的總量編碼為簡單比例律。

When a pendulum's length is shortened slowly, the action J=E/ω for the harmonic oscillator is nearly conserved with ω=√(g/l). Shortening from 1.00 m to 0.25 m doubles ω, so energy E=Jω doubles, and from E≈½mglθ₀² the angular amplitude scales as θ₀∝l^{−3/4}, growing by 2^{3/2}≈2.83. The pulling force does work during shortening, and the adiabatic invariant encodes the total work as a simple scaling law.

「緩慢」的判準是參數相對變化率遠小於頻率，|l̇/l|≪ω。若突然縮短，結果依賴縮短時刻的相位，J 不守恆。同一原理出現在磁鏡中帶電粒子的磁矩守恆、以及量子絕熱定理，顯示絕熱不變量是跨越古典與量子、力學與電漿物理的統一概念。

Slow means the parameter's relative rate of change is much smaller than the frequency, |l̇/l|≪ω. Sudden shortening gives a phase-dependent result and J is not conserved. The same principle appears in magnetic-moment conservation for charged particles in magnetic mirrors and in the quantum adiabatic theorem, showing the adiabatic invariant unifies classical and quantum, mechanics and plasma physics.

```mermaid
graph TD
    A[Choose coordinates and constraints] --> B{Symmetry present?}
    B -->|yes| C[Conserved momentum, reduce dimension]
    B -->|no| D[Full equations or numerics]
    C --> E{Integrable?}
    E -->|yes| F[Quadrature and orbit shape]
    E -->|nearly| G[KAM tori and resonances]
    E -->|no| H[Lyapunov exponent and statistics]
    D --> H
```

## 總結與自學路線 Summary and Self-Study Route

這門課的收穫應是一套可遷移的判斷力：先數自由度與約束，再找對稱與守恆量，然後決定用拉格朗日、哈密頓、相圖還是數值模擬，最後檢查極限情況與量綱。建議以 Goldstein 等人的教材為主線，配合 Taylor 的清晰推導與 Arnold 的幾何觀點，每章至少親手完成一條完整推導、一個數值模擬與一次量級估計。能把雙擺模擬的龐加萊截面畫出來並解釋環面與混沌海的共存，便標誌著從解題者到動力系統思考者的轉變。

The payoff of this course should be transferable judgement: count degrees of freedom and constraints first, then find symmetries and conserved quantities, then choose among Lagrangian, Hamiltonian, phase-portrait, or numerical approaches, and finally check limiting cases and dimensions. Use Goldstein and coauthors as the main line, with Taylor for clear derivations and Arnold for geometric viewpoint, completing at least one full derivation, one numerical simulation, and one order-of-magnitude estimate per chapter. Drawing a Poincaré section of the double pendulum and explaining the coexistence of tori and chaotic sea marks the transition from problem-solver to dynamical-systems thinker.

評量自己理解的標準不是能否重現公式，而是能否預言公式失效的方式：振幅多大時單擺週期修正達百分之一、擾動多大時 KAM 環面破裂、阻尼多大時共振峰消失。把每個模型連同其失效邊界一起記住，才是專家與熟練計算者之間的真正差距。

The standard for self-assessment is not reproducing formulas but predicting how they fail: at what amplitude the pendulum period correction reaches one percent, how large a perturbation breaks KAM tori, how much damping erases a resonance peak. Remembering each model together with its failure boundary is the real gap between an expert and a fluent calculator.

## References 參考文獻

- Newton (1687), *Philosophiæ Naturalis Principia Mathematica*.
- Lagrange (1788), *Mécanique analytique*.
- Hamilton (1834), On a General Method in Dynamics, *Philosophical Transactions of the Royal Society*.
- Poincaré (1890), Sur le problème des trois corps et les équations de la dynamique, *Acta Mathematica*.
- Noether (1918), Invariante Variationsprobleme, *Nachrichten von der Gesellschaft der Wissenschaften zu Göttingen*.
- Kolmogorov (1954), On conservation of conditionally periodic motions under small perturbations of the Hamiltonian, *Doklady Akademii Nauk SSSR*.
- Lorenz (1963), Deterministic Nonperiodic Flow, *Journal of the Atmospheric Sciences*.
- Abraham (1978) and Marsden, *Foundations of Mechanics*.
- Landau (1976) and Lifshitz, *Mechanics*, Course of Theoretical Physics vol. 1.
- Arnold (1989), *Mathematical Methods of Classical Mechanics*.
- Lichtenberg (1992) and Lieberman, *Regular and Chaotic Dynamics*.
- Goldstein (2002), Poole, and Safko, *Classical Mechanics*, 3rd edition.
- Thornton (2004) and Marion, *Classical Dynamics of Particles and Systems*.
- Taylor (2005), *Classical Mechanics*.
- Strogatz (2015), *Nonlinear Dynamics and Chaos*, 2nd edition.
