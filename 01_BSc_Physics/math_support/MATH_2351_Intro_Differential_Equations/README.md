# MATH — Intro to Differential Equations（微分方程入門）

> HKUST MATH 2351 | Physics support: ordinary differential equations for physics students
> 物理支援課程：為物理學生而設的常微分方程

微分方程是描述「變化率如何依賴當前狀態」的語言。牛頓第二定律說加速度由力決定，放射性衰變說衰變率正比於剩餘原子數，RC 電路說電容電壓的變化率由電源與電阻決定；這些看似不同的物理問題，骨架都是同一個數學問題：給定導數的規則與初始狀態，求出整個時間歷程。本章從一階方程出發，走到二階常係數線性方程、拉普拉斯變換與平面系統，並時刻把抽象方法對回阻尼振子、電路、冷卻與衰變等可測量的物理系統。

A differential equation is the language for stating how a rate of change depends on the present state. Newton's second law says acceleration is fixed by force, radioactive decay says the decay rate is proportional to the number of atoms remaining, and an RC circuit says the rate of change of capacitor voltage is set by the source and the resistor. These apparently different physical problems share one mathematical skeleton: given a rule for the derivative and an initial state, recover the whole time history. This chapter moves from first-order equations to second-order linear equations with constant coefficients, the Laplace transform and planar systems, constantly tying abstract methods back to measurable systems such as damped oscillators, circuits, cooling and decay.

學習微分方程最容易犯的錯誤，是把每種方程當成孤立的公式背誦。真正有效的做法是先分類：方程是幾階？是否線性？係數是否為常數？右邊是否為零？分類決定了可用的工具，也決定了解的結構——例如線性方程的解可以疊加，非線性方程一般不可以。物理學生尤其要養成這個習慣，因為同一個振子在小振幅時是線性的，在大振幅時卻會因彈簧非線性而改變週期，模型選擇本身就是物理判斷。

The commonest mistake in learning differential equations is memorising each type as an isolated formula. The effective approach is to classify first: what is the order, is it linear, are the coefficients constant, and is the right-hand side zero? Classification determines both the available tools and the structure of solutions — solutions of a linear equation can be superposed, whereas those of a nonlinear equation generally cannot. Physics students especially need this habit, because the same oscillator is linear at small amplitude yet changes its period at large amplitude when the spring becomes nonlinear; choosing the model is itself a physical judgement.

## 雙語關鍵概念表 Bilingual Key Concepts

| English | 中文 | Meaning / 意義 |
|---|---|---|
| Ordinary differential equation (ODE) | 常微分方程 | Equation relating a function of one variable to its derivatives |
| Order | 階數 | Highest derivative appearing in the equation |
| Initial value problem | 初值問題 | Equation plus the value of the solution at a starting point |
| Separable equation | 可分離變量方程 | Form $y'=g(x)h(y)$ solvable by separating variables |
| Integrating factor | 積分因子 | Multiplier $\mu(x)$ turning a linear equation into an exact derivative |
| Exact equation | 恰當方程 | Form $M\,dx+N\,dy=0$ with $\partial M/\partial y=\partial N/\partial x$ |
| Homogeneous equation | 齊次方程 | Right-hand side zero, or $y'=F(y/x)$ in the first-order sense |
| Particular solution | 特解 | One specific solution, often forced by a source term |
| Complementary function | 齊次通解／餘函數 | General solution of the associated homogeneous equation |
| Characteristic equation | 特徵方程 | Polynomial whose roots give exponential solution rates |
| Undetermined coefficients | 待定係數法 | Guessing a particular solution of the same form as the forcing |
| Variation of parameters | 參數變異法 | Promoting constants in the homogeneous solution to functions |
| Wronskian | 朗斯基行列式 | Determinant testing linear independence of solutions |
| Laplace transform | 拉普拉斯變換 | Integral transform turning differentiation into multiplication |
| Convolution | 卷積 | Integral combining an impulse response with a forcing history |
| Transfer function | 傳遞函數 | Ratio of output to input transform, $H(s)=Y(s)/F(s)$ |
| Equilibrium point | 平衡點 | State where all derivatives vanish |
| Phase plane | 相平面 | Plane of state variables, e.g. position versus velocity |
| Stability | 穩定性 | Whether nearby solutions stay near or move away |
| Eigenvalue | 特徵值 | Growth or decay rate of a mode of a linear system |
| Damping ratio | 阻尼比 | Dimensionless measure $\zeta$ of damping versus critical damping |
| Natural frequency | 固有頻率 | Frequency $\omega_0=\sqrt{k/m}$ of the undamped oscillator |
| Resonance | 共振 | Large response when forcing frequency matches a natural mode |
| Time constant | 時間常數 | Characteristic decay time, e.g. $\tau=RC$ or $1/\lambda$ |
| Existence and uniqueness | 存在性與唯一性 | Conditions guaranteeing exactly one solution through a point |
| Lipschitz condition | 李普希茨條件 | Bound on how fast $f$ changes with $y$, ensuring uniqueness |
| Direction field | 方向場 | Plot of slopes $y'=f(x,y)$ showing solution flow |
| Superposition principle | 疊加原理 | Sum of solutions of a linear homogeneous equation is a solution |

## 核心心智模型 Core Mental Models

### 心智模型 1：方程是「變化率的規則」，解是整段歷史

微分方程本身不直接給出位置或電壓，它只規定在每一個狀態下變化率是多少；解則是把這些局部規則積分起來得到的整段歷史。方向場把這一點畫得很清楚：在平面每一點畫一小段斜率為 $f(x,y)$ 的線段，解曲線就像順著水流走的軌跡。理解這一點後，初值的作用也變得自然——規則決定流向，初值決定你從哪一條軌跡出發。

A differential equation does not directly give a position or a voltage; it only prescribes the rate of change at each state, and a solution is the whole history obtained by integrating those local rules. A direction field makes this vivid: at each point of the plane one draws a short segment of slope $f(x,y)$, and a solution curve is a trajectory that follows the flow. Once this is understood, the role of an initial value is natural — the rule fixes the flow, and the initial value selects which trajectory you start on.

### 心智模型 2：線性意味著疊加，非線性意味著互動

線性方程 $L[y]=f$ 的核心禮物是疊加原理：齊次解可以任意線性組合，兩個不同外力的響應可以相加。這正是傅里葉分析、格林函數與電路疊加定理背後的共同骨架。非線性方程則沒有這種禮物，兩個解之和一般不再是解，系統會出現諧波、混沌與多重平衡點等新現象。判斷方程是否線性，等於判斷世界在這個模型裡是否「可分解」。

The central gift of a linear equation $L[y]=f$ is superposition: homogeneous solutions combine freely, and responses to different forcings add. This is the shared skeleton behind Fourier analysis, Green's functions and circuit superposition theorems. A nonlinear equation offers no such gift; the sum of two solutions is generally not a solution, and the system can display harmonics, chaos and multiple equilibria. Deciding whether an equation is linear is therefore deciding whether the world, in this model, can be decomposed into independent parts.

### 心智模型 3：指數函數是常係數世界的「本徵模式」

對常係數線性算子而言，$e^{rt}$ 是最自然的試探解，因為求導只是乘上常數 $r$，方程於是塌縮成一條代數方程——特徵方程。每個根 $r$ 對應一個模式：實部決定增長或衰減，虛部決定振盪頻率。這個想法一路延伸到線性系統的特徵值、電路的自然響應與量子力學的本徵態；換句話說，求解微分方程常常就是找出系統的自然模式再把它們組合起來。

For a linear operator with constant coefficients, $e^{rt}$ is the natural trial solution because differentiation merely multiplies by the constant $r$, so the equation collapses to an algebraic one — the characteristic equation. Each root $r$ corresponds to a mode: its real part governs growth or decay and its imaginary part the oscillation frequency. The idea extends to eigenvalues of linear systems, natural responses of circuits and eigenstates in quantum mechanics; solving a differential equation is very often finding the system's natural modes and combining them.

### 心智模型 4：齊次解是系統的性格，特解是外力的印記

非齊次方程的通解永遠是「齊次通解加一個特解」。齊次部分描述系統在沒有外力時如何自發演化——振子如何衰減、電容如何放電；特解描述外力長期強加的行為——穩態溫度、受迫振盪的振幅。暫態與穩態的分工由此而來：初值決定的暫態隨時間消退，外力決定的穩態則留下來。工程師讀一個解時，先問哪一部分會消失、哪一部分會留下。

The general solution of a non-homogeneous equation is always the complementary function plus one particular solution. The homogeneous part describes how the system evolves on its own without forcing — how an oscillator decays or a capacitor discharges — while the particular solution describes the behaviour the forcing imposes in the long run, such as a steady temperature or a forced oscillation amplitude. This is the origin of the transient–steady-state split: the part fixed by initial conditions fades with time, and the part fixed by the forcing remains. An engineer reading a solution first asks which part will disappear and which will stay.

### 心智模型 5：變換是換一個坐標系讓問題變簡單

積分因子、代換 $v=y/x$、把二階方程降階、拉普拉斯變換，表面上技巧各異，精神卻相同：換一個表示法，使困難的運算變成容易的運算。拉普拉斯變換把求導變成乘法，把卷積變成乘積，於是微分方程變成代數方程；相平面則把二階方程變成一階系統，讓穩定性可以用幾何語言討論。高手與新手的分別，往往在於能否看出該換哪個坐標系。

Integrating factors, the substitution $v=y/x$, reduction of order and the Laplace transform look like unrelated tricks, but their spirit is identical: change the representation so that a hard operation becomes an easy one. The Laplace transform turns differentiation into multiplication and convolution into a product, so a differential equation becomes an algebraic equation; the phase plane turns a second-order equation into a first-order system so stability can be discussed geometrically. The difference between an expert and a beginner is often knowing which change of coordinates to make.

```mermaid
flowchart TD
    A["Given an ODE"] --> B{"What is the order?"}
    B -->|"First order"| C{"Separable or linear?"}
    B -->|"Second order"| D{"Constant coefficients?"}
    C -->|"Separable"| E["Separate and integrate"]
    C -->|"Linear"| F["Integrating factor"]
    C -->|"Exact"| G["Find potential function"]
    D -->|"Yes"| H["Characteristic equation"]
    D -->|"No"| I["Reduction of order or series"]
    H --> J["Add particular solution"]
    E --> K["Apply initial condition"]
    F --> K
    G --> K
    J --> K
```

上圖是本章的分類決策圖。拿到方程先不要急著計算，先沿著決策樹走一遍：階數、線性與否、係數型態，幾乎就決定了方法。考試與研究中多數「卡住」其實是分類錯誤，例如對非線性方程套用疊加，或對變係數方程硬猜指數解。

The diagram above is this chapter's classification decision tree. On meeting an equation, do not rush to compute; walk the tree first — order, linearity and coefficient type almost determine the method. Most moments of being stuck, in examinations and in research, are really misclassifications, such as applying superposition to a nonlinear equation or forcing an exponential guess onto an equation with variable coefficients.


## 根本分歧 Fundamental Disagreements

### 根本分歧 1：解析解優先，還是數值模擬優先？

解析派的最強論點是：閉合形式解把參數依賴關係完全暴露出來，例如阻尼振子的振幅公式直接告訴你共振峰如何隨阻尼移動，這種洞察是跑一百次數值模擬也難以自動得到的；而且解析解可以驗證數值方法的正確性。數值派的最強論點是：真實系統幾乎都是非線性、變係數、多自由度的，解析解根本不存在，堅持解析等於放棄問題；現代計算機可以在毫秒內積分上萬條軌跡，配合誤差控制已足夠可靠。成熟的實踐是兩者並用：用解析解理解結構與極限情況，用數值方法探索真實參數區間，並用前者校驗後者。

The strongest argument of the analytic camp is that a closed-form solution exposes parameter dependence completely: the amplitude formula for a damped oscillator shows directly how the resonance peak moves with damping, insight that a hundred numerical runs will not automatically yield, and analytic solutions also validate numerical methods. The strongest argument of the numerical camp is that real systems are almost always nonlinear, variable-coefficient and many-degree-of-freedom, so analytic solutions simply do not exist and insisting on them means abandoning the problem; modern computers integrate tens of thousands of trajectories in milliseconds with reliable error control. Mature practice uses both: analytic solutions for structure and limiting cases, numerics for realistic parameter ranges, with the former checking the latter.

### 根本分歧 2：線性化是合理近似，還是掩蓋本質？

線性化派的最強論點是：任何光滑非線性系統在平衡點附近都近似線性，特徵值決定局部穩定性，這套理論給出了控制工程與電路分析的全部工具，而且小振幅振子、弱信號放大器等大量實際系統確實工作在線性區。非線性派的最強論點是：許多最重要的現象本質上就是非線性的——極限環、混沌、分岔、孤子——線性模型永遠預測不到它們，過度依賴線性化會讓人對系統的全局行為產生錯誤信心，例如把不穩定平衡點附近的逃逸誤判為小擾動。分歧的實質是「局部知識是否足夠」：做控制器時通常足夠，理解氣候或心臟節律時遠遠不夠。

The strongest argument for linearisation is that any smooth nonlinear system is approximately linear near an equilibrium, with eigenvalues deciding local stability; this theory supplies all the tools of control engineering and circuit analysis, and many real systems — small-amplitude oscillators, weak-signal amplifiers — genuinely operate in the linear regime. The strongest argument of the nonlinear camp is that many of the most important phenomena are essentially nonlinear — limit cycles, chaos, bifurcations, solitons — and a linear model can never predict them; over-reliance on linearisation breeds false confidence about global behaviour, for instance mistaking escape from an unstable equilibrium for a small perturbation. The dispute is really about whether local knowledge suffices: usually yes for designing a controller, nowhere near enough for understanding climate or cardiac rhythm.

### 根本分歧 3：確定性方程能否描述隨機世界？

確定性派的最強論點是：牛頓力學與電路方程的成功證明，只要初值與參數測得夠準，未來就被方程鎖定；所謂隨機性只是我們無知大量微觀自由度的表現，統計力學正是把這種無知系統化。隨機派的最強論點是：布朗運動、熱噪聲、量子測量都顯示，漲落本身就是物理的一部分，把噪聲項寫進方程（隨機微分方程）能預測確定性模型給不出的量，例如擴散係數與逃逸速率；而且混沌系統對初值的指數敏感性使「測得夠準」在實踐上不可能。兩派在工程上已趨融合：確定性骨架加隨機擾動，是現代建模的標準姿態。

The strongest argument of the deterministic camp is that the success of Newtonian mechanics and circuit equations shows the future is locked in by the equation once initial values and parameters are measured accurately enough; apparent randomness is merely ignorance of many microscopic degrees of freedom, and statistical mechanics systematises exactly that ignorance. The strongest argument of the stochastic camp is that Brownian motion, thermal noise and quantum measurement all show fluctuation is itself part of the physics, and writing a noise term into the equation — a stochastic differential equation — predicts quantities no deterministic model can give, such as diffusion coefficients and escape rates; moreover, exponential sensitivity to initial conditions in chaotic systems makes "accurate enough" impossible in practice. In engineering the camps have largely merged: a deterministic skeleton plus stochastic perturbation is the standard modern modelling posture.

## 深度問題 Deep Questions

深度問題 1：為什麼一階線性方程的積分因子恰好是 $e^{\int P(x)\,dx}$，它在物理上對應什麼量？

Deep Question 1: Why is the integrating factor of a first-order linear equation exactly $e^{\int P(x)\,dx}$, and what physical quantity does it correspond to?

深度問題 2：如果特徵方程有重根，為什麼第二個獨立解必須乘上 $t$，這與臨界阻尼的物理圖像有何關係？

Deep Question 2: If the characteristic equation has a repeated root, why must the second independent solution carry a factor $t$, and how does this relate to the physical picture of critical damping?

深度問題 3：疊加原理在哪一步用到了線性？請舉一個非線性方程的反例，說明兩個解之和為何不再是解。

Deep Question 3: At exactly which step does superposition use linearity? Give a nonlinear counterexample showing why the sum of two solutions need not be a solution.

深度問題 4：存在唯一性定理的條件被違反時會發生什麼事？以 $y'=\sqrt{|y|}$、$y(0)=0$ 為例說明多解的來源。

Deep Question 4: What happens when the hypotheses of the existence–uniqueness theorem fail? Use $y'=\sqrt{|y|}$ with $y(0)=0$ to explain where multiple solutions come from.

深度問題 5：待定係數法在什麼情況下會失敗，為什麼參數變異法原則上永遠有效但計算較繁？

Deep Question 5: When does the method of undetermined coefficients fail, and why does variation of parameters work in principle always yet cost more computation?

深度問題 6：拉普拉斯變換把初值「內建」進代數方程，這與先求通解再代入初值的古典路線有何本質差別？

Deep Question 6: The Laplace transform builds initial values into the algebraic equation; how does this differ in essence from the classical route of finding the general solution first and substituting afterwards?

深度問題 7：相平面中的軌跡為什麼不能相交？這個幾何事實如何由唯一性定理保證，又如何幫助判斷穩定性？

Deep Question 7: Why can trajectories in the phase plane never cross? How does uniqueness guarantee this geometric fact, and how does it help judge stability?

深度問題 8：共振時振幅公式的分母趨近於零，物理系統為什麼不會真的振幅無限大？哪些被忽略的效應會介入？

Deep Question 8: At resonance the denominator of the amplitude formula approaches zero, so why does a physical system never reach infinite amplitude, and which neglected effects intervene?

深度問題 9：時間常數 $\tau=RC$ 與半衰期 $t_{1/2}=\ln 2/\lambda$ 描述同一類衰減，為什麼不同領域偏好不同定義？

Deep Question 9: The time constant $\tau=RC$ and the half-life $t_{1/2}=\ln 2/\lambda$ describe the same kind of decay; why do different fields prefer different definitions?

深度問題 10：把二階方程寫成一階系統後，特徵值與特徵方程的根是什麼關係？這個等價性對高階方程與耦合振子意味著什麼？

Deep Question 10: After writing a second-order equation as a first-order system, how do the eigenvalues relate to the roots of the characteristic equation, and what does this equivalence mean for higher-order equations and coupled oscillators?

```mermaid
stateDiagram-v2
    [*] --> Underdamped
    Underdamped --> CriticallyDamped : damping increases
    CriticallyDamped --> Overdamped : damping increases further
    Overdamped --> CriticallyDamped : damping decreases
    CriticallyDamped --> Underdamped : damping decreases further
    Underdamped : Oscillates with decaying amplitude
    CriticallyDamped : Fastest return without oscillation
    Overdamped : Slow creep back to equilibrium
```

上圖用狀態圖呈現阻尼比 $\zeta$ 變化時振子行為的三分法。欠阻尼時系統振盪衰減，臨界阻尼時以最快速度不振盪地回到平衡，過阻尼時則緩慢爬回。汽車避震器、門弓器與儀表指針的設計，本質上都是在這三種狀態之間選一個合適的工作點。

The state diagram above shows the three regimes of an oscillator as the damping ratio $\zeta$ varies. Underdamped motion oscillates with decaying amplitude, critical damping returns to equilibrium fastest without oscillation, and overdamped motion creeps back slowly. Designing car shock absorbers, door closers and instrument pointers is essentially choosing a suitable working point among these three states.


## Deep Dive 1：一階方程——可分離、線性與恰當

一階方程 $y'=f(x,y)$ 是所有微分方程的原型：它說斜率場已經給定，任務是找出一條處處與斜率場相切的曲線。可分離方程 $y'=g(x)h(y)$ 的解法是把 $y$ 的部分與 $x$ 的部分分到等號兩邊再積分，背後其實是鏈式法則的逆運算。放射性衰變 $dN/dt=-\lambda N$、牛頓冷卻 $dT/dt=-k(T-T_a)$、人口指數增長，都是可分離方程的直接化身，解一律是指數函數加上平衡值。

A first-order equation $y'=f(x,y)$ is the prototype of all differential equations: the slope field is given, and the task is to find a curve everywhere tangent to it. A separable equation $y'=g(x)h(y)$ is solved by moving the $y$-part and the $x$-part to opposite sides and integrating, which is really the chain rule run in reverse. Radioactive decay $dN/dt=-\lambda N$, Newton's cooling $dT/dt=-k(T-T_a)$ and exponential population growth are all direct instances of separable equations, and their solutions are invariably an exponential plus an equilibrium value.

$$ \frac{dy}{dx}=g(x)h(y)\quad\Longrightarrow\quad \int\frac{dy}{h(y)}=\int g(x)\,dx+C $$

線性一階方程 $y'+P(x)y=Q(x)$ 不能直接分離，但乘上積分因子 $\mu(x)=e^{\int P(x)dx}$ 後，左邊恰好變成乘積 $\mu y$ 的導數，方程隨即積分得解。這個技巧的物理直覺是「折現」：$\mu$ 記錄了系統從過去到現在的累積衰減或放大，把過去的外力 $Q$ 按其存活比例加權求和。RC 電路中電容電壓的解正是這種加權歷史的寫照，後文詳解會完整演示。

A linear first-order equation $y'+P(x)y=Q(x)$ cannot be separated directly, but after multiplying by the integrating factor $\mu(x)=e^{\int P(x)dx}$ the left-hand side becomes exactly the derivative of the product $\mu y$, and the equation integrates at once. The physical intuition is discounting: $\mu$ records the accumulated decay or amplification from past to present, and the solution is a weighted sum of past forcing $Q$, each contribution weighted by how much of it survives. The capacitor voltage in an RC circuit is precisely such a weighted history, as a worked solution below demonstrates in full.

$$ \mu(x)=e^{\int P(x)\,dx},\qquad y(x)=\frac{1}{\mu(x)}\left(\int \mu(x)Q(x)\,dx+C\right) $$

恰當方程 $M(x,y)\,dx+N(x,y)\,dy=0$ 的想法來自多變量微積分：如果存在勢函數 $\psi(x,y)$ 使 $\psi_x=M$、$\psi_y=N$，那麼解就是等高線 $\psi(x,y)=C$。恰當的判準 $\partial M/\partial y=\partial N/\partial x$ 正是混合偏導數相等。這與物理中保守力場存在勢能、做功與路徑無關是同一個數學事實；若方程不恰當，有時乘上適當的積分因子可以把它變恰當，這與熱力學中用 $1/T$ 把熱量微分變成熵的恰當微分如出一轍。

The idea of an exact equation $M(x,y)\,dx+N(x,y)\,dy=0$ comes from multivariable calculus: if a potential function $\psi(x,y)$ exists with $\psi_x=M$ and $\psi_y=N$, then solutions are the level curves $\psi(x,y)=C$. The exactness test $\partial M/\partial y=\partial N/\partial x$ is exactly equality of mixed partial derivatives. This is the same mathematical fact as a conservative force field possessing a potential energy with path-independent work; and when an equation is not exact, a suitable integrating factor sometimes makes it exact, just as $1/T$ turns the heat differential into the exact differential of entropy in thermodynamics.

存在唯一性定理為這一切提供地基：若 $f$ 與 $\partial f/\partial y$ 在初值點附近連續，則初值問題恰有一個局部解。物理上這保證了「給定現在，未來被決定」不是口號而是定理；條件被違反時，例如 $y'=\sqrt{|y|}$ 在原點，解可以先停留任意久再離開，唯一性崩潰。這提醒建模者：方程寫得出來，不代表預測是唯一的。

The existence–uniqueness theorem provides the foundation for all of this: if $f$ and $\partial f/\partial y$ are continuous near the initial point, the initial value problem has exactly one local solution. Physically this guarantees that "the present determines the future" is a theorem rather than a slogan; when the hypotheses fail, as for $y'=\sqrt{|y|}$ at the origin, a solution may wait arbitrarily long before leaving, and uniqueness collapses. This warns the modeller that writing down an equation does not by itself make its prediction unique.

```mermaid
sequenceDiagram
    participant S as Student
    participant E as Equation
    participant M as Method
    S->>E: Inspect the form of f
    E-->>S: Separable, linear or exact
    S->>M: Choose the matching method
    M-->>S: General solution with constant C
    S->>E: Substitute the initial condition
    E-->>S: Particular solution fixed
```

上圖把一階方程的求解流程畫成時序圖：先辨認形式，再選方法，得到含常數的通解，最後用初值定常數。順序不可顛倒——在分類之前動手積分，是初學者最常見的浪費時間方式。

The sequence diagram above lays out the solution workflow for first-order equations: identify the form, choose the method, obtain the general solution with its constant, and finally fix the constant from the initial condition. The order cannot be reversed — starting to integrate before classifying is the commonest way beginners waste time.

## Deep Dive 2：二階常係數線性方程與特徵方程

二階常係數齊次方程 $ay''+by'+cy=0$ 是振動物理的心臟。代入試探解 $y=e^{rt}$，導數變成乘法，方程化為特徵方程 $ar^2+br+c=0$。判別式 $b^2-4ac$ 的正負決定三種命運：兩相異實根給出兩個衰減（或增長）指數的組合；重根給出 $(C_1+C_2t)e^{rt}$；共軛複根 $\alpha\pm i\beta$ 給出 $e^{\alpha t}(C_1\cos\beta t+C_2\sin\beta t)$，即振幅被指數包絡調制的振盪。

The second-order homogeneous equation with constant coefficients, $ay''+by'+cy=0$, is the heart of vibration physics. Substituting the trial solution $y=e^{rt}$ turns derivatives into multiplication and reduces the equation to the characteristic equation $ar^2+br+c=0$. The sign of the discriminant $b^2-4ac$ decides among three fates: two distinct real roots give a combination of two decaying or growing exponentials; a repeated root gives $(C_1+C_2t)e^{rt}$; and conjugate complex roots $\alpha\pm i\beta$ give $e^{\alpha t}(C_1\cos\beta t+C_2\sin\beta t)$, an oscillation whose amplitude is modulated by an exponential envelope.

$$ ay''+by'+cy=0,\qquad ar^2+br+c=0,\qquad r=\frac{-b\pm\sqrt{b^2-4ac}}{2a} $$

把方程除以質量寫成標準形 $x''+2\zeta\omega_0 x'+\omega_0^2 x=0$ 後，物理意義一目了然：$\omega_0=\sqrt{k/m}$ 是無阻尼固有頻率，$\zeta$ 是阻尼比。$\zeta<1$ 欠阻尼，系統以略低於 $\omega_0$ 的阻尼頻率 $\omega_d=\omega_0\sqrt{1-\zeta^2}$ 振盪衰減；$\zeta=1$ 臨界阻尼，回歸最快且不振盪；$\zeta>1$ 過阻尼，緩慢爬回。朗斯基行列式 $W=y_1y_2'-y_1'y_2$ 則用來檢驗兩個解是否線性獨立——若 $W\neq0$，它們就構成通解的基底。

Dividing by the mass to reach the standard form $x''+2\zeta\omega_0 x'+\omega_0^2 x=0$ makes the physics transparent: $\omega_0=\sqrt{k/m}$ is the undamped natural frequency and $\zeta$ is the damping ratio. For $\zeta<1$ the system is underdamped and oscillates at the slightly reduced damped frequency $\omega_d=\omega_0\sqrt{1-\zeta^2}$ while decaying; $\zeta=1$ is critical damping, the fastest non-oscillatory return; $\zeta>1$ is overdamped creep. The Wronskian $W=y_1y_2'-y_1'y_2$ tests whether two solutions are linearly independent — if $W\neq0$ they form a basis for the general solution.

非齊次方程 $ay''+by'+cy=f(t)$ 的特解有兩條路線。待定係數法適用於 $f$ 是多項式、指數、正弦餘弦或其乘積的情況：猜一個同型態的特解，代入比較係數；若猜測與齊次解重疊，乘上 $t$ 直到不重疊為止——共振正是這種重疊的物理表現，振幅隨 $t$ 線性增長。參數變異法則普遍適用：把齊次解中的常數換成函數 $u_1(t),u_2(t)$，用朗斯基行列式解出它們的導數再積分，代價是計算較繁，但對任意連續的 $f$ 都有效。

There are two routes to a particular solution of $ay''+by'+cy=f(t)$. Undetermined coefficients applies when $f$ is a polynomial, exponential, sine, cosine or products of these: guess a solution of the same form and match coefficients; if the guess overlaps the homogeneous solution, multiply by $t$ until it no longer does — resonance is exactly the physical face of this overlap, with amplitude growing linearly in $t$. Variation of parameters is universal: promote the constants in the homogeneous solution to functions $u_1(t),u_2(t)$, solve for their derivatives using the Wronskian and integrate; the price is heavier computation, but it works for any continuous $f$.

```mermaid
graph LR
    A["Discriminant b squared minus 4ac"] --> B{"Sign of discriminant"}
    B -->|"Positive"| C["Two real roots: overdamped"]
    B -->|"Zero"| D["Repeated root: critically damped"]
    B -->|"Negative"| E["Complex roots: underdamped oscillation"]
    C --> F["Sum of two exponentials"]
    D --> G["Polynomial times exponential"]
    E --> H["Decaying cosine and sine"]
```

上圖把判別式符號與三種阻尼狀態對應起來。做題時先算判別式，就能預知解的形狀，再動手求常數；做實驗時量到振盪與否，也能反推系統處於哪個區間。

The graph above maps the sign of the discriminant onto the three damping regimes. When solving problems, computing the discriminant first lets you predict the shape of the solution before finding constants; in the laboratory, observing whether oscillation occurs tells you which regime the system occupies.


## Deep Dive 3：拉普拉斯變換——把微分變成代數

拉普拉斯變換 $\mathcal{L}\{f\}(s)=\int_0^\infty e^{-st}f(t)\,dt$ 的魔力在於導數的變換公式：$\mathcal{L}\{y'\}=sY(s)-y(0)$，$\mathcal{L}\{y''\}=s^2Y(s)-sy(0)-y'(0)$。於是常係數線性方程連同初值一起變成關於 $Y(s)$ 的代數方程，解出 $Y(s)$ 後用部分分式分解，再逐項逆變換回時間域。階躍函數、脈衝與分段外力在古典方法中令人頭痛，在拉普拉斯語言中卻只是 $1/s$、$1$ 與平移定理，這正是控制工程與電路分析離不開它的原因。

The magic of the Laplace transform $\mathcal{L}\{f\}(s)=\int_0^\infty e^{-st}f(t)\,dt$ lies in the derivative formulas $\mathcal{L}\{y'\}=sY(s)-y(0)$ and $\mathcal{L}\{y''\}=s^2Y(s)-sy(0)-y'(0)$. A linear equation with constant coefficients, together with its initial values, thereby becomes an algebraic equation for $Y(s)$; solving for $Y(s)$, splitting into partial fractions and inverting term by term returns the time-domain solution. Step functions, impulses and piecewise forcing are painful classically but become merely $1/s$, $1$ and the shift theorem in Laplace language, which is why control engineering and circuit analysis cannot do without it.

$$ \mathcal{L}\{y''+ay'+by\}=\left(s^2+as+b\right)Y(s)-sy(0)-y'(0)-ay(0) $$

傳遞函數 $H(s)=Y(s)/F(s)$ 把系統的性格濃縮成一個有理函數：它的極點就是特徵方程的根，決定自然模式的衰減與振盪；它的零點決定外力如何耦合進各模式。卷積定理則說，任意外力的響應等於脈衝響應與外力的卷積——系統的全部記憶都藏在脈衝響應裡。這與格林函數思想完全一致，只是換上了工程師的語言。

The transfer function $H(s)=Y(s)/F(s)$ condenses the character of a system into one rational function: its poles are the roots of the characteristic equation and govern decay and oscillation of the natural modes, while its zeros govern how forcing couples into each mode. The convolution theorem adds that the response to any forcing is the convolution of the impulse response with that forcing — the system's entire memory is stored in its impulse response. This is exactly the Green's function idea, expressed in the language of engineers.

```mermaid
flowchart LR
    A["ODE with initial values"] --> B["Apply Laplace transform"]
    B --> C["Algebraic equation for Y of s"]
    C --> D["Solve and split partial fractions"]
    D --> E["Inverse transform term by term"]
    E --> F["Solution y of t"]
```

上圖是拉普拉斯方法的標準流水線。注意初值在第一步就被吸收進去，所以最後得到的直接是滿足初值的特解，不必再解聯立方程求常數；代價是必須熟練部分分式與變換表。

The flowchart above is the standard Laplace pipeline. Note that initial values are absorbed at the first step, so the final result is directly the solution satisfying them, with no simultaneous equations for constants; the price is fluency with partial fractions and the transform table.

## Deep Dive 4：系統與相平面——幾何看動力學

把二階方程 $x''=f(x,x')$ 改寫成一階系統 $x'=v$、$v'=f(x,v)$ 後，狀態成為相平面上的一個點，演化成為一條軌跡。平衡點是兩條零斜線（nullcline）的交點；線性化後雅可比矩陣的特徵值決定平衡點類型：兩負實根是穩定節點，兩正實根是不穩定節點，一正一負是鞍點，共軛複根是螺線（穩定或不穩定視實部符號），純虛根是中心，對應守恆系統的閉合軌道。

Rewriting a second-order equation $x''=f(x,x')$ as the first-order system $x'=v$, $v'=f(x,v)$ turns the state into a point in the phase plane and its evolution into a trajectory. Equilibria are intersections of the two nullclines; after linearisation, the eigenvalues of the Jacobian decide the type: two negative real eigenvalues give a stable node, two positive an unstable node, opposite signs a saddle, conjugate complex eigenvalues a spiral whose stability follows the sign of the real part, and purely imaginary eigenvalues a centre with closed orbits for a conservative system.

$$ \mathbf{x}'=A\mathbf{x},\qquad \det(A-\lambda I)=0,\qquad \mathbf{x}(t)=c_1e^{\lambda_1 t}\mathbf{v}_1+c_2e^{\lambda_2 t}\mathbf{v}_2 $$

相平面方法的力量在於，即使方程非線性、無解析解，幾何圖像仍能回答關鍵問題：軌跡會被吸到哪裡、會不會振盪、能量如何增減。單擺的相圖就是經典例子：小角度區是近似橢圓的閉合曲線，大能量區軌跡越過頂點連續旋轉，兩者之間由分界線（separatrix）隔開。唯一性保證軌跡不相交，於是相平面被軌跡整齊地劃分，這是定性理論的出發點，也是龐加萊留給動力系統的遺產。

The power of the phase plane is that even when an equation is nonlinear with no analytic solution, the geometric picture still answers the key questions: where trajectories are attracted, whether oscillation occurs, and how energy grows or decays. The pendulum phase portrait is the classic example: near the bottom, orbits are nearly elliptical closed curves; at high energy, trajectories pass over the top in continuous rotation; a separatrix divides the two regions. Uniqueness guarantees trajectories never cross, so the plane is neatly partitioned by them — the starting point of qualitative theory and Poincaré's legacy to dynamical systems.

```mermaid
graph TD
    A["Eigenvalues of Jacobian"] --> B{"Real or complex"}
    B -->|"Both real negative"| C["Stable node"]
    B -->|"Both real positive"| D["Unstable node"]
    B -->|"Opposite signs"| E["Saddle point"]
    B -->|"Complex, negative real part"| F["Stable spiral"]
    B -->|"Purely imaginary"| G["Centre with closed orbits"]
```

上圖把雅可比特徵值與平衡點類型對照起來。實作時先求平衡點，再線性化，再讀特徵值，三步就能畫出平衡點附近的定性圖像；全局圖像則需要零斜線與能量論證補充。

The graph above matches Jacobian eigenvalues to equilibrium types. In practice one finds the equilibrium, linearises, and reads off the eigenvalues — three steps that yield the local qualitative picture; the global picture needs nullclines and energy arguments as supplements.

## Deep Dive 5：物理應用——振子、電路、冷卻與衰變

阻尼受迫振子 $mx''+cx'+kx=F_0\cos\omega t$ 是本章的集大成者：齊次解給暫態，特解給穩態振幅 $A(\omega)=F_0/\sqrt{(k-m\omega^2)^2+(c\omega)^2}$。當 $\omega$ 接近固有頻率 $\omega_0$ 且阻尼很小時，振幅出現尖銳共振峰，相位則由同相轉為反相。橋梁、樂器、核磁共振與收音機選台，骨架都是這一條公式；差別只在於 $m$、$c$、$k$ 的物理身份。

The damped driven oscillator $mx''+cx'+kx=F_0\cos\omega t$ is the capstone of this chapter: the homogeneous solution gives the transient and the particular solution gives the steady amplitude $A(\omega)=F_0/\sqrt{(k-m\omega^2)^2+(c\omega)^2}$. When $\omega$ approaches the natural frequency $\omega_0$ with light damping, the amplitude shows a sharp resonance peak and the phase swings from in-phase to anti-phase. Bridges, musical instruments, magnetic resonance imaging and radio tuning all share this formula as their skeleton; only the physical identities of $m$, $c$ and $k$ differ.

$$ A(\omega)=\frac{F_0}{\sqrt{(k-m\omega^2)^2+(c\omega)^2}},\qquad \tan\phi=\frac{c\omega}{k-m\omega^2} $$

RC 電路 $RC\,V'+V=V_s(t)$ 與 RL 電路是一階線性方程的電學化身，時間常數 $\tau=RC$ 決定充放電的快慢；RLC 串聯電路 $Lq''+Rq'+q/C=V_s(t)$ 則與機械振子逐項對應：電感對應質量、電阻對應阻尼、電容倒數對應彈簧常數、電荷對應位移。這個類比不是巧合，而是同一個二階線性算子在兩個物理領域的投影，學會一次，兩處通用。

The RC circuit $RC\,V'+V=V_s(t)$ and the RL circuit are the electrical incarnations of first-order linear equations, with time constant $\tau=RC$ setting the charging speed; the series RLC circuit $Lq''+Rq'+q/C=V_s(t)$ corresponds term by term to the mechanical oscillator: inductance to mass, resistance to damping, reciprocal capacitance to spring constant, and charge to displacement. The analogy is no coincidence but the same second-order linear operator projected into two physical domains — learn it once and it serves in both places.

牛頓冷卻定律 $dT/dt=-k(T-T_a)$ 與放射性衰變 $dN/dt=-\lambda N$ 則展示一階模型的普遍性：任何「變化率正比於與平衡的偏差」的過程都給出指數趨近，半衰期與時間常數只是同一衰減的兩種刻度。法醫用冷卻模型估計死亡時間，考古學用碳-14 衰變斷代，藥理學用一階消除模型設計給藥間隔——方程相同，參數的測量方法不同。這正是微分方程作為跨學科語言的價值。

Newton's law of cooling $dT/dt=-k(T-T_a)$ and radioactive decay $dN/dt=-\lambda N$ display the universality of first-order models: any process whose rate is proportional to its deviation from equilibrium approaches exponentially, with half-life and time constant merely two scales for the same decay. Forensic science estimates time of death from cooling, archaeology dates artefacts by carbon-14 decay, and pharmacology designs dosing intervals from first-order elimination — the equation is the same and only the measurement of parameters differs. This is exactly the value of differential equations as a cross-disciplinary language.

```mermaid
mindmap
  root((ODE applications))
    Mechanics
      Damped oscillator
      Resonance
      Pendulum phase plane
    Circuits
      RC charging
      RLC resonance
      Transfer function
    Thermal and decay
      Newton cooling
      Radioactive decay
      Drug elimination
    Systems
      Stability
      Eigenvalues
      Coupled oscillators
```

上圖以心智圖彙總本章的應用版圖。注意每個分支用的都是同幾種方法：分類、特徵方程、疊加與變換；應用之間的遷移能力，正是這門課要訓練的核心技能。

The mindmap above summarises this chapter's application landscape. Note that every branch uses the same few methods — classification, characteristic equations, superposition and transforms; the ability to transfer between applications is precisely the core skill this course trains.


## 詳細例題 Worked Solutions

### 詳解 1：可分離方程與放射性衰變

問題：某放射性樣本的原子數滿足 $dN/dt=-\lambda N$，$\lambda=0.1\ \text{yr}^{-1}$，初始 $N(0)=1000$。求 $N(t)$ 與半衰期，並求 $t=10$ 年時的原子數。

Problem: A radioactive sample obeys $dN/dt=-\lambda N$ with $\lambda=0.1\ \text{yr}^{-1}$ and $N(0)=1000$. Find $N(t)$, the half-life, and the number remaining after $10$ years.

分離變量得 $dN/N=-\lambda\,dt$，兩邊積分得 $\ln N=-\lambda t+C$，指數化得 $N=Ae^{-\lambda t}$。代入初值得 $A=1000$，故 $N(t)=1000e^{-0.1t}$。半衰期由 $e^{-\lambda t_{1/2}}=1/2$ 解出 $t_{1/2}=\ln2/\lambda\approx6.93$ 年，與初始量無關，這正是半衰期適合作為材料常數的原因。十年後 $N(10)=1000e^{-1}\approx368$，約剩三成七。

Separating variables gives $dN/N=-\lambda\,dt$; integrating both sides yields $\ln N=-\lambda t+C$, and exponentiating gives $N=Ae^{-\lambda t}$. The initial condition fixes $A=1000$, so $N(t)=1000e^{-0.1t}$. The half-life follows from $e^{-\lambda t_{1/2}}=1/2$, giving $t_{1/2}=\ln2/\lambda\approx6.93$ years, independent of the initial amount, which is exactly why half-life serves as a material constant. After ten years, $N(10)=1000e^{-1}\approx368$, about thirty-seven percent remaining.

$$ N(t)=1000e^{-0.1t},\qquad t_{1/2}=\frac{\ln 2}{0.1}\approx 6.93\ \text{yr},\qquad N(10)\approx 368 $$

### 詳解 2：牛頓冷卻定律

問題：一杯咖啡初始溫度 $90^\circ\text{C}$，室溫 $20^\circ\text{C}$，冷卻常數 $k=0.05\ \text{min}^{-1}$。求溫度隨時間的函數，以及降至 $40^\circ\text{C}$ 所需時間。

Problem: A cup of coffee starts at $90^\circ\text{C}$ in a room at $20^\circ\text{C}$ with cooling constant $k=0.05\ \text{min}^{-1}$. Find the temperature as a function of time and the time needed to reach $40^\circ\text{C}$.

方程為 $dT/dt=-k(T-20)$。令 $u=T-20$ 則 $du/dt=-ku$，解為 $u=u(0)e^{-kt}=70e^{-0.05t}$，故 $T(t)=20+70e^{-0.05t}$。令 $T=40$ 得 $e^{-0.05t}=20/70=2/7$，取對數得 $t=(1/0.05)\ln(7/2)\approx20\times1.253\approx25.1$ 分鐘。注意溫度永遠不會低於室溫，指數項只會漸近趨零，這與熱力學第二定律的直覺一致。

The equation is $dT/dt=-k(T-20)$. Setting $u=T-20$ gives $du/dt=-ku$ with solution $u=u(0)e^{-kt}=70e^{-0.05t}$, hence $T(t)=20+70e^{-0.05t}$. Setting $T=40$ gives $e^{-0.05t}=20/70=2/7$, and taking logarithms yields $t=(1/0.05)\ln(7/2)\approx20\times1.253\approx25.1$ minutes. Note the temperature never falls below room temperature; the exponential only approaches zero asymptotically, matching the intuition of the second law of thermodynamics.

$$ T(t)=20+70e^{-0.05t},\qquad t_{40}=\frac{\ln(7/2)}{0.05}\approx 25.1\ \text{min} $$

### 詳解 3：積分因子解一階線性方程

問題：求解初值問題 $y'+2y=e^{-t}$，$y(0)=1$，並指出暫態與穩態部分。

Problem: Solve the initial value problem $y'+2y=e^{-t}$ with $y(0)=1$, and identify the transient and steady parts.

這裡 $P(t)=2$，積分因子 $\mu=e^{\int2dt}=e^{2t}$。兩邊乘 $\mu$ 得 $(e^{2t}y)'=e^{2t}e^{-t}=e^{t}$，積分得 $e^{2t}y=e^{t}+C$，即 $y=e^{-t}+Ce^{-2t}$。代入 $y(0)=1$ 得 $1=1+C$，故 $C=0$，解為 $y=e^{-t}$。有趣的是初值恰好消去了齊次暫態 $Ce^{-2t}$，只剩下由外力驅動的特解；一般初值下暫態會以時間常數 $1/2$ 衰減消失。

Here $P(t)=2$, so the integrating factor is $\mu=e^{\int2dt}=e^{2t}$. Multiplying through gives $(e^{2t}y)'=e^{2t}e^{-t}=e^{t}$; integrating yields $e^{2t}y=e^{t}+C$, that is $y=e^{-t}+Ce^{-2t}$. The condition $y(0)=1$ gives $1=1+C$, so $C=0$ and the solution is $y=e^{-t}$. Amusingly, this initial value exactly cancels the homogeneous transient $Ce^{-2t}$, leaving only the forced particular solution; for a general initial value the transient decays with time constant $1/2$.

$$ \mu=e^{2t},\qquad y=e^{-t}+Ce^{-2t},\qquad y(0)=1\ \Longrightarrow\ y=e^{-t} $$

### 詳解 4：恰當方程

問題：求解 $(2xy+3)\,dx+(x^2+4y)\,dy=0$。

Problem: Solve $(2xy+3)\,dx+(x^2+4y)\,dy=0$.

先驗恰當性：$M=2xy+3$，$\partial M/\partial y=2x$；$N=x^2+4y$，$\partial N/\partial x=2x$，兩者相等，方程恰當。求勢函數 $\psi$ 使 $\psi_x=2xy+3$，對 $x$ 積分得 $\psi=x^2y+3x+h(y)$。再對 $y$ 求導：$\psi_y=x^2+h'(y)$，與 $N=x^2+4y$ 比較得 $h'(y)=4y$，故 $h(y)=2y^2$。通解為等高線 $x^2y+3x+2y^2=C$，這是隱函數形式的解，在物理上對應守恆量取常數值。

First check exactness: with $M=2xy+3$ we have $\partial M/\partial y=2x$, and with $N=x^2+4y$ we have $\partial N/\partial x=2x$; they agree, so the equation is exact. Seek a potential $\psi$ with $\psi_x=2xy+3$; integrating with respect to $x$ gives $\psi=x^2y+3x+h(y)$. Differentiating with respect to $y$ gives $\psi_y=x^2+h'(y)$, and comparison with $N=x^2+4y$ yields $h'(y)=4y$, so $h(y)=2y^2$. The general solution is the level curve $x^2y+3x+2y^2=C$, an implicit solution corresponding physically to a conserved quantity taking a constant value.

$$ \psi(x,y)=x^2y+3x+2y^2=C $$

### 詳解 5：欠阻尼振子

問題：求解 $x''+2x'+5x=0$，$x(0)=1$，$x'(0)=0$，並寫出阻尼頻率與包絡。

Problem: Solve $x''+2x'+5x=0$ with $x(0)=1$ and $x'(0)=0$, and state the damped frequency and envelope.

特徵方程 $r^2+2r+5=0$ 的根為 $r=-1\pm2i$，故通解 $x=e^{-t}(C_1\cos2t+C_2\sin2t)$。由 $x(0)=C_1=1$；求導得 $x'(0)=-C_1+2C_2=0$，故 $C_2=1/2$。解為 $x(t)=e^{-t}(\cos2t+\tfrac12\sin2t)$。阻尼頻率為 $2\ \text{rad/s}$，振幅包絡為 $\pm(\sqrt5/2)e^{-t}$，時間常數 $1$ 秒；與無阻尼固有頻率 $\sqrt5\approx2.24$ 相比，阻尼使振盪略為變慢。

The characteristic equation $r^2+2r+5=0$ has roots $r=-1\pm2i$, so the general solution is $x=e^{-t}(C_1\cos2t+C_2\sin2t)$. From $x(0)=C_1=1$ and, differentiating, $x'(0)=-C_1+2C_2=0$, we get $C_2=1/2$. The solution is $x(t)=e^{-t}(\cos2t+\tfrac12\sin2t)$. The damped frequency is $2\ \text{rad/s}$, the amplitude envelope is $\pm(\sqrt5/2)e^{-t}$ with time constant $1$ second; compared with the undamped natural frequency $\sqrt5\approx2.24$, damping makes the oscillation slightly slower.

$$ x(t)=e^{-t}\left(\cos 2t+\frac{1}{2}\sin 2t\right),\qquad \omega_d=2\ \text{rad/s} $$


### 詳解 6：臨界阻尼與重根

問題：求解 $x''+4x'+4x=0$，$x(0)=1$，$x'(0)=-1$，說明為何需要 $te^{-2t}$ 項。

Problem: Solve $x''+4x'+4x=0$ with $x(0)=1$ and $x'(0)=-1$, explaining why a $te^{-2t}$ term is needed.

特徵方程 $r^2+4r+4=(r+2)^2=0$ 有重根 $r=-2$，只給出一個指數解 $e^{-2t}$，不足以滿足兩個初值。用降階法或取極限可得第二個獨立解 $te^{-2t}$，通解為 $x=(C_1+C_2t)e^{-2t}$。由 $x(0)=C_1=1$，$x'(0)=C_2-2C_1=-1$ 得 $C_2=1$，故 $x=(1+t)e^{-2t}$。此解不振盪、單調衰減，是臨界阻尼的標誌；$t$ 因子正是重根時「兩個模式合併」的數學痕跡。

The characteristic equation $r^2+4r+4=(r+2)^2=0$ has the repeated root $r=-2$, giving only one exponential solution $e^{-2t}$, which cannot meet two initial conditions. Reduction of order, or a limiting argument, supplies the second independent solution $te^{-2t}$, so the general solution is $x=(C_1+C_2t)e^{-2t}$. From $x(0)=C_1=1$ and $x'(0)=C_2-2C_1=-1$ we obtain $C_2=1$, hence $x=(1+t)e^{-2t}$. The solution decays monotonically without oscillation, the signature of critical damping; the factor $t$ is the mathematical trace of two modes merging at a repeated root.

$$ x(t)=(1+t)e^{-2t} $$

### 詳解 7：待定係數法與共振

問題：求 $x''+x=\cos t$ 的一個特解（無阻尼共振），並解釋振幅增長的物理意義。

Problem: Find a particular solution of $x''+x=\cos t$ (undamped resonance) and explain the physical meaning of the growing amplitude.

齊次解為 $C_1\cos t+C_2\sin t$，外力 $\cos t$ 與齊次解重疊，直接猜 $A\cos t$ 會被算子消滅，必須乘上 $t$，猜 $x_p=t(A\cos t+B\sin t)$。代入計算得 $x_p''+x_p=-2A\sin t+2B\cos t$，與 $\cos t$ 比較得 $A=0$、$B=1/2$，故 $x_p=\tfrac12 t\sin t$。振幅隨時間線性增長，因為外力每週期都與速度同相地做正功，能量不斷累積；真實系統中阻尼或非線性最終會限制振幅，這正是深度問題 8 的核心。

The homogeneous solution is $C_1\cos t+C_2\sin t$, and the forcing $\cos t$ overlaps it, so a direct guess $A\cos t$ is annihilated by the operator; one must multiply by $t$ and guess $x_p=t(A\cos t+B\sin t)$. Substitution gives $x_p''+x_p=-2A\sin t+2B\cos t$, and matching with $\cos t$ yields $A=0$ and $B=1/2$, so $x_p=\tfrac12 t\sin t$. The amplitude grows linearly in time because the forcing does positive work in phase with the velocity every cycle, accumulating energy; in a real system damping or nonlinearity eventually limits the amplitude, which is the heart of Deep Question 8.

$$ x_p(t)=\frac{1}{2}t\sin t $$

### 詳解 8：參數變異法

問題：用參數變異法求 $y''+y=\tan t$ 的一個特解，說明為何待定係數法在此不適用。

Problem: Use variation of parameters to find a particular solution of $y''+y=\tan t$, explaining why undetermined coefficients does not apply here.

$\tan t$ 不是多項式、指數或正弦餘弦的有限組合，待定係數法無從猜起。齊次解 $y_1=\cos t$、$y_2=\sin t$ 的朗斯基行列式 $W=1$。設 $y_p=u_1\cos t+u_2\sin t$，公式給出 $u_1'=-\sin t\tan t$、$u_2'=\cos t\tan t=\sin t$。積分得 $u_2=-\cos t$，而 $u_1=\int-\sin^2t/\cos t\,dt=\int(\cos t-\sec t)\,dt=\sin t-\ln|\sec t+\tan t|$。於是 $y_p=-\cos t\ln|\sec t+\tan t|$（化簡後），對數項正是參數變異法能處理「難猜」外力的證明。

Since $\tan t$ is not a finite combination of polynomials, exponentials, sines and cosines, undetermined coefficients has nothing to guess. The homogeneous solutions $y_1=\cos t$ and $y_2=\sin t$ have Wronskian $W=1$. Writing $y_p=u_1\cos t+u_2\sin t$, the formulas give $u_1'=-\sin t\tan t$ and $u_2'=\cos t\tan t=\sin t$. Integrating, $u_2=-\cos t$ and $u_1=\int-\sin^2t/\cos t\,dt=\int(\cos t-\sec t)\,dt=\sin t-\ln|\sec t+\tan t|$. Hence, after simplification, $y_p=-\cos t\ln|\sec t+\tan t|$; the logarithmic term is proof that variation of parameters handles forcing terms that cannot be guessed.

$$ y_p(t)=-\cos t\,\ln\left|\sec t+\tan t\right| $$

### 詳解 9：拉普拉斯變換解 RC 電路階躍響應

問題：RC 電路滿足 $RC\,V'+V=V_0$（$t>0$ 的階躍電源），$V(0)=0$。用拉普拉斯變換求 $V(t)$。

Problem: An RC circuit obeys $RC\,V'+V=V_0$ for a step source at $t>0$, with $V(0)=0$. Use the Laplace transform to find $V(t)$.

對方程取拉普拉斯變換：$RC(s\mathcal{V}(s)-0)+\mathcal{V}(s)=V_0/s$，故 $\mathcal{V}(s)=V_0/[s(RCs+1)]$。部分分式分解得 $\mathcal{V}(s)=V_0[1/s-1/(s+1/(RC))]$，逐項逆變換得 $V(t)=V_0(1-e^{-t/(RC)})$。電壓以時間常數 $\tau=RC$ 指數趨近電源電壓，$t=\tau$ 時達到約 $63\%$，$t=3\tau$ 時約 $95\%$；這組百分比是電子工程師的日常常識。

Transforming the equation gives $RC(s\mathcal{V}(s)-0)+\mathcal{V}(s)=V_0/s$, so $\mathcal{V}(s)=V_0/[s(RCs+1)]$. Partial fractions give $\mathcal{V}(s)=V_0[1/s-1/(s+1/(RC))]$, and inverting term by term yields $V(t)=V_0(1-e^{-t/(RC)})$. The voltage approaches the source voltage exponentially with time constant $\tau=RC$, reaching about $63\%$ at $t=\tau$ and about $95\%$ at $t=3\tau$; these percentages are everyday knowledge for electronics engineers.

$$ V(t)=V_0\left(1-e^{-t/(RC)}\right),\qquad \tau=RC $$

### 詳解 10：線性系統、特徵值與穩定性

問題：系統 $x'=-x+2y$、$y'=2x-y$ 的平衡點在原點。求特徵值，判斷穩定性，並寫出通解。

Problem: The system $x'=-x+2y$, $y'=2x-y$ has an equilibrium at the origin. Find the eigenvalues, judge stability, and write the general solution.

係數矩陣 $A=\begin{pmatrix}-1&2\\2&-1\end{pmatrix}$ 的特徵方程為 $\det(A-\lambda I)=(-1-\lambda)^2-4=\lambda^2+2\lambda-3=0$，根為 $\lambda=1$ 與 $\lambda=-3$。一正一負，原點是鞍點：沿特徵向量 $(1,1)$ 方向（$\lambda=1$）軌跡指數遠離，沿 $(1,-1)$ 方向（$\lambda=-3$）軌跡指數趨近。通解為 $\begin{pmatrix}x\\y\end{pmatrix}=c_1e^{t}\begin{pmatrix}1\\1\end{pmatrix}+c_2e^{-3t}\begin{pmatrix}1\\-1\end{pmatrix}$。鞍點的物理圖像如山鞍：一個方向是谷底，垂直方向是山脊，平衡存在但不穩定。

The coefficient matrix $A=\begin{pmatrix}-1&2\\2&-1\end{pmatrix}$ has characteristic equation $\det(A-\lambda I)=(-1-\lambda)^2-4=\lambda^2+2\lambda-3=0$ with roots $\lambda=1$ and $\lambda=-3$. With one positive and one negative eigenvalue the origin is a saddle point: along the eigenvector $(1,1)$ for $\lambda=1$ trajectories move away exponentially, while along $(1,-1)$ for $\lambda=-3$ they approach exponentially. The general solution is $\begin{pmatrix}x\\y\end{pmatrix}=c_1e^{t}\begin{pmatrix}1\\1\end{pmatrix}+c_2e^{-3t}\begin{pmatrix}1\\-1\end{pmatrix}$. The physical image is a mountain saddle: a valley floor in one direction and a ridge in the perpendicular direction — equilibrium exists but is unstable.

$$ \lambda_1=1,\quad \lambda_2=-3,\qquad \begin{pmatrix}x(t)\\y(t)\end{pmatrix}=c_1e^{t}\begin{pmatrix}1\\1\end{pmatrix}+c_2e^{-3t}\begin{pmatrix}1\\-1\end{pmatrix} $$

## 總結與自學路線 Summary and Study Route

回顧本章的主線：一階方程教我們分離、積分因子與恰當性；二階常係數方程教我們特徵方程與三種阻尼；待定係數與參數變異處理外力；拉普拉斯變換把微分變成代數；相平面與特徵值把動力學變成幾何。這五條線索在物理中反覆交匯——振子、電路、冷卻、衰變、耦合系統——認出骨架，就能遷移方法。自學時建議每學一種方法就親手重做對應的詳解，並用方向場或相圖檢查解的定性行為是否合理。

Reviewing the chapter's main thread: first-order equations teach separation, integrating factors and exactness; second-order equations with constant coefficients teach the characteristic equation and the three damping regimes; undetermined coefficients and variation of parameters handle forcing; the Laplace transform turns differentiation into algebra; and the phase plane with eigenvalues turns dynamics into geometry. These five threads meet repeatedly in physics — oscillators, circuits, cooling, decay and coupled systems — and recognising the skeleton lets methods transfer. When studying, redo the corresponding worked solution by hand for each method and check the qualitative behaviour of your answer against a direction field or phase portrait.

下一步的自然延伸包括傅里葉級數與偏微分方程（熱傳導與波動方程）、冪級數解法（貝塞爾與勒讓德方程，球坐標物理的必需品），以及數值方法（歐拉法、龍格–庫塔法與誤差分析）。這些主題都建立在本章的分類與模式思維之上；地基打穩，後面的大廈才站得住。

Natural next steps include Fourier series and partial differential equations (the heat and wave equations), power series methods (Bessel and Legendre equations, indispensable for physics in spherical coordinates), and numerical methods (Euler and Runge–Kutta methods with error analysis). All of these build on this chapter's classification and mode thinking; with the foundation firm, the later edifice can stand.

## References

- Boyce et al. (2022). Boyce, W. E., DiPrima, R. C., & Meade, D. B. *Elementary Differential Equations and Boundary Value Problems* (12th ed.). Wiley.
- Edwards et al. (2015). Edwards, C. H., Penney, D. E., & Calvis, D. T. *Differential Equations and Boundary Value Problems: Computing and Modeling* (5th ed.). Pearson.
- Zill (2018). Zill, D. G. *A First Course in Differential Equations with Modeling Applications* (11th ed.). Cengage.
- Blanchard et al. (2012). Blanchard, P., Devaney, R. L., & Hall, G. R. *Differential Equations* (4th ed.). Brooks/Cole.
- Strogatz (2015). Strogatz, S. H. *Nonlinear Dynamics and Chaos* (2nd ed.). Westview Press.
- Kreyszig (2011). Kreyszig, E. *Advanced Engineering Mathematics* (10th ed.). Wiley.
- Picard (1890). Picard, É. Mémoire sur la théorie des équations aux dérivées partielles et la méthode des approximations successives. *Journal de Mathématiques Pures et Appliquées*.
- Laplace (1812). Laplace, P.-S. *Théorie analytique des probabilités*. Courcier.

