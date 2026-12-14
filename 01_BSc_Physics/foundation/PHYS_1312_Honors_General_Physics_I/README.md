# PHYS 1312 — Honors General Physics I

## 課程定位與學習路線 Course Orientation

榮譽普通物理一並不是把高中力學公式再背一次，而是第一次用微積分、向量與守恆律的語言，嚴格地重建運動學與動力學。學生要學會先選座標與系統邊界，再寫出微分方程，檢查量綱與極限，最後才代入數字；這種次序看似緩慢，卻能避免把摩擦、約束力或參考系效應漏掉。課程主線由一維與三維運動、牛頓定律、功與能、動量與角動量，延伸到轉動、萬有引力、振盪與狹義相對論初探，並在適當處引入拉格朗日與哈密頓觀點作為進階橋樑。

Honors General Physics I is not a second memorisation of secondary-school mechanics formulas. It is a first rigorous rebuilding of kinematics and dynamics in the language of calculus, vectors, and conservation laws. Students learn to choose coordinates and a system boundary first, write the differential equation, check dimensions and limits, and only then insert numbers. That order looks slow, yet it prevents friction, constraint forces, or frame effects from being silently omitted. The course runs from one- and three-dimensional motion, Newton's laws, work and energy, and linear and angular momentum to rotation, gravitation, oscillations, and a glimpse of special relativity, with Lagrangian and Hamiltonian viewpoints introduced as advanced bridges where they genuinely help.

與普通班相比，榮譽班的差別主要不在題目數字更大，而在推導要求更高：同一條拋體軌跡，要能由加速度積分得到，也要能解釋為何水平與鉛直運動可分離；同一條能量守恆，要能說明它來自功的定義與保守力性質，而不是一句口號。課堂會反覆追問假設何時失效，例如空氣阻力不可忽略、繩子不再繃緊、轉動慣量隨質量分布改變，或速度接近光速時牛頓動量必須修正。能主動說出模型邊界，往往比多算一位小數更能顯示理解深度。

Compared with a regular section, the honours difference is not mainly larger numbers. It is a higher standard of derivation. The same projectile trajectory should be obtained by integrating acceleration and explained through the separability of horizontal and vertical motion. The same energy conservation should be traced to the definition of work and the property of conservative forces, not recited as a slogan. The course repeatedly asks when assumptions fail: when air drag matters, when a string goes slack, when a moment of inertia changes with mass distribution, or when speeds approach light speed and Newtonian momentum must be corrected. Stating a model's boundary often shows deeper understanding than one more decimal place.

自學時建議每章做三件事：先用一句話寫出物理圖像，再獨立推導核心公式，最後用一個極限或特殊情況驗算。圖像幫助選方法，推導暴露隱藏假設，驗算則攔截符號與量綱錯誤。若只看例題解答，眼睛會產生熟悉感，手卻沒有形成可遷移的技能；若只刷題而不回顧原理，遇到新情境便只能猜公式。榮譽課程真正訓練的，是在陌生但可分解的問題面前保持秩序：畫圖、列未知量、寫守恆或方程、求解、檢查。

For self-study, do three things in every chapter: state the physical picture in one sentence, derive the core formula independently, and test it against a limit or special case. The picture helps choose a method, the derivation exposes hidden assumptions, and the check catches sign and dimensional errors. Reading solutions alone creates visual familiarity without transferable skill, while drilling problems without reviewing principles leaves only formula guessing in new situations. What an honours course really trains is order in front of an unfamiliar but decomposable problem: draw, list unknowns, write a conservation law or equation, solve, and check.

## 雙語關鍵概念表 Bilingual Key Concepts

| 中文概念 | English concept | 符號 Symbol | 核心關係 Core relation | 常見誤解 Common pitfall |
|---|---|---|---|---|
| 位置向量 | position vector | $\mathbf{r}$ | $\mathbf{v}=d\mathbf{r}/dt$ | 把路程當位移大小 |
| 速度 | velocity | $\mathbf{v}$ | $\mathbf{a}=d\mathbf{v}/dt$ | 速率不變便以為加速度為零 |
| 加速度 | acceleration | $\mathbf{a}$ | $\mathbf{F}_{net}=m\mathbf{a}$ | 只看速度方向 |
| 慣性參考系 | inertial frame | $S$ | 牛頓第一定律成立 | 把加速車廂當慣性系 |
| 自由體圖 | free-body diagram | FBD | 只畫外力 | 把 $m\mathbf{a}$ 畫成力 |
| 靜摩擦 | static friction | $f_s$ | $f_s\le\mu_s N$ | 永遠等於 $\mu_s N$ |
| 動摩擦 | kinetic friction | $f_k$ | $f_k=\mu_k N$ | 方向總與速度相反而非相對滑動 |
| 向心加速度 | centripetal acceleration | $a_c$ | $v^2/r$ 向圓心 | 誤稱向心力為新種類的力 |
| 功 | work | $W$ | $\int\mathbf{F}\cdot d\mathbf{r}$ | 力大便以為功必大 |
| 動能 | kinetic energy | $K$ | $\tfrac12 mv^2$ | 忘記參考系相依性 |
| 勢能 | potential energy | $U$ | $F_x=-dU/dx$ | 把零點當絕對物理量 |
| 保守力 | conservative force | $\mathbf{F}_c$ | 閉合路徑功為零 | 以為所有力都保守 |
| 功率 | power | $P$ | $\mathbf{F}\cdot\mathbf{v}$ | 混淆平均與瞬時功率 |
| 線動量 | linear momentum | $\mathbf{p}$ | $m\mathbf{v}$ | 碰撞中忘記外衝量條件 |
| 衝量 | impulse | $\mathbf{J}$ | $\int\mathbf{F}\,dt=\Delta\mathbf{p}$ | 只看峰值力 |
| 質心 | centre of mass | $\mathbf{R}_{cm}$ | $\sum m_i\mathbf{r}_i/M$ | 以為質心必在物體內 |
| 轉動慣量 | moment of inertia | $I$ | $\sum m_i r_i^2$ | 忽略轉軸位置 |
| 力矩 | torque | $\boldsymbol{\tau}$ | $\mathbf{r}\times\mathbf{F}$ | 只算力大小不算力臂 |
| 角動量 | angular momentum | $\mathbf{L}$ | $\mathbf{r}\times\mathbf{p}$ | 忘記選參考點 |
| 純滾動 | rolling without slipping | $v_{cm}$ | $v_{cm}=R\omega$ | 以為接觸點速度為 $v_{cm}$ |
| 簡諧運動 | simple harmonic motion | SHM | $\ddot x+\omega_0^2x=0$ | 把所有週期運動當簡諧 |
| 萬有引力 | gravitation | $F_g$ | $Gm_1m_2/r^2$ | 把 $g$ 當普適常數 |
| 逃逸速度 | escape speed | $v_{esc}$ | $\sqrt{2GM/R}$ | 以為需要持續推力 |
| 勞侖茲因子 | Lorentz factor | $\gamma$ | $1/\sqrt{1-v^2/c^2}$ | 在低速也誇大效應 |
| 拉格朗日量 | Lagrangian | $L$ | $T-V$ | 以為永遠等於總能量 |
| 哈密頓量 | Hamiltonian | $H$ | $T+V$（常見情形） | 無條件等同能量 |
| 相空間 | phase space | $(q,p)$ | 一點代表完整狀態 | 只用位置描述狀態 |
| 有效勢 | effective potential | $U_{eff}$ | $U+L^2/(2mr^2)$ | 忘記離心勢壘 |

```mermaid
mindmap
  root((PHYS 1312 Honors Mechanics))
    Kinematics
      Vectors and calculus
      Projectile and circular motion
      Relative motion
    Dynamics
      Newton laws
      Friction and constraints
      Non-inertial frames
    Conservation
      Work and energy
      Momentum and collisions
      Angular momentum
    Rotation
      Torque and inertia
      Rolling
      Gyroscopic motion
    Gravitation
      Kepler orbits
      Effective potential
    Relativity glimpse
      Lorentz factor
      Relativistic momentum
```

## 五個核心心智模型 Five Core Mental Models

### 心智模型一：微分方程而非公式清單

第一個心智模型是把運動看成微分方程的解，而不是公式清單的配對。位置的一階導數是速度，二階導數是加速度；牛頓第二定律把加速度與合外力連結，因此給定初始位置與初始速度，原則上便決定後續軌跡。等加速公式只是加速度為常數時的積分結果，拋體、圓周運動與簡諧運動也各有其方程結構。先辨認方程類型，再選積分、守恆或數值方法，學生便不會在加速度隨位置或速度改變時，仍機械地套用 $v^2=v_0^2+2a\Delta x$。

The first mental model treats motion as the solution of a differential equation rather than a match from a formula list. The first derivative of position is velocity and the second is acceleration; Newton's second law links acceleration to net external force, so initial position and velocity in principle determine the later trajectory. Constant-acceleration formulas are merely integrals for constant acceleration, while projectile, circular, and harmonic motion each have their own equation structure. Identifying the equation type before choosing integration, conservation, or numerical methods prevents mechanically applying $v^2=v_0^2+2a\Delta x$ when acceleration depends on position or velocity.

$$ \mathbf{F}_{net}=\frac{d\mathbf{p}}{dt}=m\frac{d^2\mathbf{r}}{dt^2}\quad\text{(constant mass)} $$

這個模型也提醒我們，初始條件與邊界條件同等重要。同一顆球以相同初速拋出，若拋射角不同，射程與最高點便不同；同一彈簧振子若初始位移相同但初速方向相反，相位也不同。榮譽題常故意只給圖像或定性描述，要求先判斷哪個量守恆、哪個量隨時間線性變化。把「已知、未知、方程數」寫清楚，是避免多加假設的第一道防線，也是日後學常微分方程與計算物理的共同基礎。

This model also reminds us that initial and boundary conditions matter as much as the law itself. The same ball launched at the same speed but a different angle has a different range and peak; the same spring oscillator with equal initial displacement but opposite initial velocity has a different phase. Honours problems often give only a picture or qualitative description and ask which quantity is conserved and which changes linearly. Writing down knowns, unknowns, and the number of equations is the first defence against invented assumptions and a shared foundation for later differential equations and computational physics.

### 心智模型二：系統、邊界與守恆

第二個模型是先劃定系統，再談守恆。動量守恆不是「碰撞就一定守恆」，而是合外衝量可忽略時，系統總動量近似不變；機械能守恆也不是「有高度和速度就守恆」，而是只有保守力做功，或非保守功為零時才成立。把地球納入系統，重力成為內力並可用重力勢能描述；只看小球，重力便是外力做功。兩種說法都正確，前提是帳目不能重複計算，邊界一旦選定便要貫徹到底。

The second model is to draw the system boundary before invoking conservation. Momentum conservation does not mean every collision conserves momentum; it means total momentum is approximately unchanged when net external impulse is negligible. Mechanical energy conservation does not follow merely from having height and speed; it requires only conservative work, or zero non-conservative work. Include Earth in the system and gravity becomes internal, described by gravitational potential energy; consider the ball alone and gravity is an external force doing work. Both accounts are correct provided the bookkeeping is not double-counted and the chosen boundary is kept consistently.

$$ \Delta K+\Delta U=W_{nc},\qquad \Delta\mathbf{p}=\int\mathbf{F}_{ext}\,dt $$

守恆律的深層來源是對稱性，這是諾特的洞見：時間平移對稱對應能量守恆，空間平移對應動量守恆，轉動對稱對應角動量守恆。初學階段不必完整證明諾特定理，但應理解守恆不是巧合，而是物理定律在變換下不變的結果。這種看法能解釋為何孤立系統的質心勻速運動，也能預示在粒子物理與場論中，守恆律會以更抽象的形式繼續出現。對稱性思維，是榮譽課程最值得帶走的禮物之一。

The deeper source of conservation laws is symmetry, Noether's insight: time-translation symmetry corresponds to energy conservation, space-translation symmetry to momentum conservation, and rotational symmetry to angular momentum conservation. Beginners need not prove Noether's theorem in full, but should understand that conservation is not coincidence; it follows from laws being unchanged under transformations. This view explains why an isolated system's centre of mass moves uniformly and foreshadows more abstract conservation laws in particle physics and field theory. Symmetry thinking is one of the most valuable gifts an honours course can give.

### 心智模型三：向量、分解與約束

第三個模型是向量分解與約束的配合。力、速度、加速度、動量與角動量都是向量，選軸時應讓約束最簡單：斜面問題沿斜面與垂直斜面分解，圓周運動用徑向與切向，拋體用水平與鉛直。分解不是把一個力「拆成兩個真實的力」，而是同一向量在不同基底的投影；自由體圖上仍只畫真實相互作用。約束則給出額外方程，例如繩長固定、純滾動 $v_{cm}=R\omega$、或兩物體加速度大小相等，缺少它方程數便不足。

The third model pairs vector decomposition with constraints. Force, velocity, acceleration, momentum, and angular momentum are vectors, and axes should make constraints simplest: along and normal to an incline, radial and tangential for circular motion, horizontal and vertical for projectiles. Decomposition does not split one force into two real forces; it projects the same vector onto a basis, while the free-body diagram still shows only real interactions. Constraints supply extra equations, such as fixed string length, rolling without slipping $v_{cm}=R\omega$, or equal acceleration magnitudes for linked bodies. Without them, there are too few equations.

```mermaid
flowchart TD
    A[Draw system and boundary] --> B[List real external forces]
    B --> C{Choose axes}
    C --> D[Incline: parallel and normal]
    C --> E[Circular: radial and tangential]
    C --> F[Projectile: horizontal and vertical]
    D --> G[Write component equations]
    E --> G
    F --> G
    G --> H[Add constraint equations]
    H --> I[Solve and check limits]
```

約束力如正向力與張力通常未知，卻由約束條件決定其大小，這正是它們與重力、彈簧力等給定力律不同之處。正向力不是永遠等於 $mg$，在加速電梯、斜面或豎直圓周運動中都會改變；張力也不是永遠等於重物重量。把未知約束力當變量、用方程解出，而不是憑記憶填值，是榮譽力學與高中套公式之間最實際的分水嶺。檢查約束力是否為正，還能判斷接觸是否維持、繩子是否鬆弛。

Constraint forces such as normal force and tension are usually unknown and are determined by the constraint itself, unlike given force laws such as gravity or a spring. Normal force is not always $mg$; it changes in an accelerating lift, on an incline, and in vertical circular motion. Tension is not always the hanging weight either. Treating unknown constraint forces as variables to be solved for, rather than values filled from memory, is the most practical dividing line between honours mechanics and formula substitution. Checking whether a constraint force stays positive also tells whether contact persists or a string goes slack.

### 心智模型四：轉動是線性力學的對偶

第四個模型把轉動看成線性力學的對偶：位移對應角位移，速度對應角速度，質量對應轉動慣量，力對應力矩，動量對應角動量，動能 $\tfrac12mv^2$ 對應 $\tfrac12I\omega^2$。對偶幫助記憶，卻不能掩蓋差異：轉動慣量依賴轉軸與質量分布，角速度與角動量在一般剛體中未必平行，力矩與角加速度的關係也要在主軸或固定軸情形下才最簡單。先用對偶猜結構，再用定義核對，是穩健的學習策略。

The fourth model sees rotation as the dual of linear mechanics: displacement corresponds to angular displacement, velocity to angular velocity, mass to moment of inertia, force to torque, momentum to angular momentum, and kinetic energy $\tfrac12mv^2$ to $\tfrac12I\omega^2$. The duality aids memory but must not hide differences. Moment of inertia depends on axis and mass distribution, angular velocity and angular momentum need not be parallel for a general rigid body, and torque versus angular acceleration is simplest about principal or fixed axes. Guessing structure from duality and then verifying from definitions is a robust learning strategy.

$$ \boldsymbol{\tau}_{net}=\frac{d\mathbf{L}}{dt},\qquad L=I\omega\ \text{(fixed principal axis)} $$

平行軸定理 $I=I_{cm}+Md^2$ 顯示，轉軸離質心越遠，轉動越「沉重」，這不只是公式，而是質量離軸距離平方的直接後果。純滾動則把平移與轉動鎖在一起：接觸點瞬時速度為零，靜摩擦可以提供力矩卻不做功（在理想模型中），能量在平移動能與轉動動能之間分配。圓柱與圓球從同一斜面滾下，誰先到底取決於 $I/(MR^2)$，這類比較題最能檢驗是否真正理解質量分布。

The parallel-axis theorem $I=I_{cm}+Md^2$ shows that moving the axis away from the centre of mass makes rotation more sluggish, not as a mere formula but as a direct consequence of squared distances from the axis. Rolling without slipping locks translation to rotation: the contact point is instantaneously at rest, static friction can supply torque while doing no work in the ideal model, and energy is shared between translational and rotational kinetic energy. Whether a cylinder or a sphere reaches the bottom of an incline first depends on $I/(MR^2)$, and such comparisons test genuine understanding of mass distribution.

### 心智模型五：能量景觀與相空間

第五個模型是能量景觀與相空間。把勢能 $U(x)$ 畫成地形，力是負斜率，平衡點在斜率為零處，穩定與否看曲率：谷底穩定、山頂不穩定、平坦處需看高階項。把狀態畫在 $(x,v)$ 或 $(q,p)$ 相平面上，振盪成為閉合軌跡，阻尼使軌跡螺旋內收，驅動與非線性則可能產生混沌。這種幾何看法把「解方程」提升為「看流形」，是從普通物理通往分析力學、統計力學與動力系統的橋。

The fifth model is the energy landscape and phase space. Plot potential energy $U(x)$ as terrain: force is minus the slope, equilibria sit where slope vanishes, and stability follows curvature, with valleys stable, peaks unstable, and flat points needing higher-order terms. Plot state in the $(x,v)$ or $(q,p)$ phase plane and oscillation becomes a closed trajectory, damping spirals it inward, and driving with nonlinearity can produce chaos. This geometric view lifts solving equations into seeing flows, bridging general physics to analytical mechanics, statistical mechanics, and dynamical systems.

```mermaid
stateDiagram-v2
    [*] --> Equilibrium
    Equilibrium --> StableOscillation: small displacement, valley
    Equilibrium --> Runaway: small displacement, peak
    StableOscillation --> DampedSpiral: add damping
    DampedSpiral --> Equilibrium: energy dissipated
    StableOscillation --> DrivenResponse: add periodic force
    DrivenResponse --> Resonance: drive near natural frequency
    Resonance --> DampedSpiral: damping limits amplitude
```

相空間還有一個深刻性質：哈密頓系統的相體積守恆，即劉維爾定理。直觀上，狀態點像不可壓縮流體一樣流動，局部可以拉長變細，總體積不變。這解釋了為何保守系統不能把所有軌跡吸到一個點，也為統計力學的系綜概念鋪路。初學者只要記住，位置與動量合起來才構成完整狀態；只知道位置，就像只知道鐘擺在哪裡卻不知道它往哪邊擺，無法預測下一步。

Phase space has a further deep property: Hamiltonian flow conserves phase volume, Liouville's theorem. Intuitively, state points flow like an incompressible fluid, locally stretching and thinning while total volume stays fixed. This explains why a conservative system cannot attract all trajectories to one point and prepares the ensemble idea of statistical mechanics. Beginners should retain that position and momentum together form the complete state. Knowing position alone is like knowing where a pendulum is but not which way it is moving; the next step cannot be predicted.


## 三個根本分歧 Three Fundamental Disagreements

### 分歧一：牛頓、拉格朗日與哈密頓——哪種表述最根本？

牛頓表述的最強論證是物理圖像直接：力是相互作用，加速度是效果，自由體圖把每一項來源攤在桌面上，工程與入門教學都受益於這種因果透明度。遇到摩擦、推力、接觸力這類非保守或依賴速度的力，牛頓方程幾乎總能逐項寫出，不必先尋找勢能或廣義座標。支持者會說，抽象表述再優雅，若學生說不出哪個物體施了哪個力，理解仍是空心的；力學教育應先建立力的本體論，再談變分原理。

The strongest case for the Newtonian formulation is direct physical imagery: force is interaction, acceleration is effect, and the free-body diagram lays every source on the table. Engineering and introductory teaching benefit from this causal transparency. For friction, thrust, and contact forces that are non-conservative or velocity-dependent, Newtonian equations can almost always be written term by term without first finding a potential or generalised coordinates. Supporters argue that however elegant an abstract formulation is, understanding remains hollow if a student cannot say which body exerts which force; mechanics education should establish the ontology of force before variational principles.

拉格朗日與哈密頓表述的最強論證是約束與對稱性的處理能力。選廣義座標後，理想約束力自動消失，方程數降到自由度數目；作用量原理把動力學寫成變分問題，對稱性與守恆律的聯繫由諾特定理系統化。哈密頓形式更把狀態寫成相空間幾何，通向統計力學、量子力學的對易關係與辛幾何。支持者會反駁，力的圖像在場論與相對論中本就退居次位，能量與對稱性才是跨領域的通用語言，榮譽課程應及早讓學生瞥見這層結構。

The strongest case for Lagrangian and Hamiltonian formulations is their handling of constraints and symmetry. With generalised coordinates, ideal constraint forces disappear automatically and the number of equations falls to the number of degrees of freedom. The action principle writes dynamics as a variational problem, and Noether's theorem systematises the symmetry-conservation link. Hamiltonian form further expresses state as phase-space geometry, leading to statistical mechanics, quantum commutators, and symplectic geometry. Supporters reply that the force picture already recedes in field theory and relativity, while energy and symmetry are the cross-domain language an honours course should reveal early.

務實的結論不是選邊站，而是按問題選工具：求約束力本身時用牛頓法，求運動方程且約束複雜時用拉格朗日法，研究長期行為、穩定性或統計性質時用哈密頓與相空間。三者對同一物理系統給出等價預測（在適用範圍內），分歧在於何者最能揭示結構、何者最易出錯。考試中若題目問張力大小，只寫拉格朗日量而不回求約束力，便是答非所問；若題目問雙擺小振盪模式，逐力分解則自找苦吃。工具意識本身就是榮譽水準的一部分。

The practical conclusion is not to pick a camp but to match tool to question: Newtonian methods when the constraint force itself is asked for, Lagrangian methods when constraints are complex and equations of motion are wanted, Hamiltonian and phase-space methods for long-term behaviour, stability, or statistical properties. All three give equivalent predictions for the same system within their domains; the disagreement concerns which reveals structure best and which invites error. If an exam asks for tension, writing only a Lagrangian without recovering the constraint force misses the question. If it asks for double-pendulum normal modes, force-by-force decomposition is self-inflicted pain. Tool awareness is itself part of honours-level competence.

### 分歧二：決定論與混沌——方程決定一切嗎？

決定論一方的最強論證來自微分方程的唯一性：在力律光滑、初始條件精確給定的理想模型中，解唯一存在，未來被現在完全決定。拋體、行星軌道與彈簧振子的成功預測，都是這幅圖像的證據。支持者強調，混沌系統如雙擺與受驅杜芬振子，方程仍然是決定論的，不可預測性來自初始條件的有限精度被指數放大，而不是自然界在方程層面擲骰子。把混沌誤讀為隨機，是概念上的混淆。

The determinist side's strongest argument comes from uniqueness for differential equations: in an ideal model with smooth force laws and exactly specified initial conditions, the solution exists uniquely and the future is fully determined by the present. Successful predictions for projectiles, planetary orbits, and spring oscillators support this picture. Supporters stress that chaotic systems such as the double pendulum and driven Duffing oscillator still obey deterministic equations; unpredictability comes from finite precision in initial conditions being amplified exponentially, not from nature rolling dice at the level of equations. Reading chaos as randomness is a conceptual confusion.

混沌一方的最強論證是實務預測的有限視界：李雅普諾夫指數為正時，誤差約以 $e^{\lambda t}$ 增長，量測精度提高十倍只換來有限的額外預測時間。天氣、湍流與多體引力系統因此需要系綜與概率語言，即使底層方程決定論。支持者指出，科學的預測能力應以有限精度、有限計算與模型誤差為前提來評價；在這個意義上，決定論是數學性質，可預測性是物理與資訊性質，兩者不可混為一談。

The chaos side's strongest argument is the finite horizon of practical prediction: with a positive Lyapunov exponent, errors grow roughly as $e^{\lambda t}$, and tenfold better measurement buys only a limited extension of forecast time. Weather, turbulence, and many-body gravitational systems therefore need ensemble and probabilistic language even though the underlying equations are deterministic. Supporters note that scientific predictability must be judged under finite precision, finite computation, and model error. In that sense determinism is a mathematical property while predictability is a physical and informational one, and the two must not be conflated.

對榮譽學生而言，這場分歧的教訓是區分三層問題：方程是否決定論、解是否穩定、預測是否可行。線性系統的小擾動保持小，混沌系統的小擾動指數放大，兩者的差別不在定律的確定性而在動力學的敏感性。數值模擬時步長、捨入誤差與模型簡化都會注入擾動，長期軌跡應以統計特徵而非逐點位置來驗證。理解這一點，便不會因模擬與實驗在長時間後分岔，就誤判為物理定律失效。

For honours students, the lesson is to separate three questions: whether equations are deterministic, whether solutions are stable, and whether prediction is feasible. Small perturbations stay small in stable linear systems and grow exponentially in chaotic ones; the difference lies in dynamical sensitivity, not in the certainty of the laws. In numerical simulation, step size, round-off, and model simplification all inject perturbations, so long-time trajectories should be validated by statistical features rather than point-by-point position. Grasping this prevents mistaking simulation-experiment divergence at long times for a failure of physical law.

### 分歧三：古典與相對論——牛頓力學是錯的嗎？

古典一方的最強論證是對應原理與實用精度：在 $v\ll c$、引力場弱的日常與工程尺度，牛頓力學的預測與更完備理論的差異小到不可量測，橋樑、機械與多數軌道計算都安全地使用它。支持者說，科學理論不是非真即假的標籤，而是有適用域的模型；要求每個斜面問題都用相對論，如同要求用量子電動力學設計門鉸鏈，是尺度感的喪失。榮譽課程先把古典力學學透，才有資格談它的邊界。

The classical side's strongest argument is the correspondence principle and practical accuracy: at everyday and engineering scales with $v\ll c$ and weak gravity, Newtonian predictions differ from more complete theories by immeasurably little, and bridges, machines, and most orbit calculations use it safely. Supporters say scientific theories are not simply true-or-false labels but models with domains of validity. Demanding relativity for every incline problem is like demanding quantum electrodynamics to design a door hinge, a loss of scale sense. An honours course should master classical mechanics before pronouncing on its boundary.

相對論一方的最強論證是概念一致性：光速不變與相對性原理要求同時性的相對性、時間膨脹與長度收縮，動量修正為 $\mathbf{p}=\gamma m\mathbf{v}$，能量包含靜能 $mc^2$。高速粒子、全球定位系統的時鐘修正與粒子加速器都顯示，牛頓圖像在邊界外不是近似不好，而是結構錯誤：絕對時間與超距作用無法與有限的光速傳播共存。支持者強調，榮譽學生若只把相對論當修正因子背誦，便錯過了它對時間與空間概念的重塑。

The relativistic side's strongest argument is conceptual consistency: invariant light speed and the relativity principle require relativity of simultaneity, time dilation, and length contraction, with momentum corrected to $\mathbf{p}=\gamma m\mathbf{v}$ and energy including rest energy $mc^2$. High-speed particles, clock corrections in satellite navigation, and particle accelerators show that beyond its boundary the Newtonian picture is not merely inaccurate but structurally wrong: absolute time and action at a distance cannot coexist with finite light-speed propagation. Supporters stress that treating relativity as a correction factor to memorise misses its reshaping of time and space concepts.

調和的看法是把牛頓力學視為相對論在低速弱場極限下的有效理論，並量化「低速」：$v=0.1c$ 時 $\gamma\approx1.005$，修正約半個百分點；$v=0.01c$ 時修正約萬分之零點五。能算出修正量級、判斷是否值得引入相對論，比表態支持哪一派更重要。課程末尾的一瞥應留下兩個印象：古典守恆律在相對論中以四維形式延續，而同時性等概念必須放棄。這種「延續與斷裂並存」的經驗，是現代物理學習的常態。

The reconciling view treats Newtonian mechanics as the effective theory of relativity in the low-speed, weak-field limit, and quantifies low speed: at $v=0.1c$, $\gamma\approx1.005$, a correction near half a percent; at $v=0.01c$ it is about five parts in a hundred thousand. Estimating correction size and judging whether relativity is worth invoking matters more than declaring allegiance. The end-of-course glimpse should leave two impressions: classical conservation laws continue in four-dimensional form, while concepts such as absolute simultaneity must be abandoned. Continuity and rupture coexisting is the normal experience of learning modern physics.

```mermaid
sequenceDiagram
    participant S as Student
    participant N as Newtonian view
    participant L as Lagrangian view
    participant H as Hamiltonian view
    S->>N: Draw free-body diagram
    N-->>S: Forces and constraint values
    S->>L: Choose generalised coordinates
    L-->>S: Equations without ideal constraints
    S->>H: Legendre transform to q and p
    H-->>S: Phase flow and stability
    S->>S: Compare predictions and limits
```

## 十個深度問題 Ten Deep Questions

以下十題不是計算操練，而是要求把定義、推導與物理判斷連起來的深度問題；每題先給出思考入口，完整計算留待後文詳解對應練習。閱讀時請先遮住提示自答兩分鐘，再對照關鍵一步，這種主動回憶比順讀答案更能形成長期記憶。問題涵蓋拉格朗日與哈密頓形式、相體積、簡正模、伯特蘭定理、剛體進動、泊松括號、中心力軌道、作用量—角變量與非線性振盪，正好勾勒榮譽力學的進階地圖。

The ten questions below are not computational drills. They require connecting definitions, derivations, and physical judgement; each gives an entry point, with full calculations in the worked solutions later. Cover the hint, answer alone for two minutes, then compare the key step. Such active recall builds longer-lasting memory than reading answers smoothly. The questions cover Lagrangian and Hamiltonian forms, phase volume, normal modes, Bertrand's theorem, rigid-body precession, Poisson brackets, central-force orbits, action-angle variables, and nonlinear oscillation, together sketching the advanced map of honours mechanics.

1. 給定 $L=T-V$，如何經勒讓德變換得到哈密頓方程？關鍵是定義共軛動量 $p=\partial L/\partial\dot q$ 並證明全微分關係。
2. 為何哈密頓流保持相體積不變？關鍵是計算相空間速度場的散度並用哈密頓方程相消。
3. 雙擺小角度近似下如何得到兩個簡正模？關鍵是線性化後解廣義特徵值問題並辨認同相與反相模式。
4. 伯特蘭定理為何只允許 $1/r$ 與 $r^2$ 勢使所有束縛軌道閉合？關鍵是近圓軌道頻率比必須為有理數且與能量無關。
5. 對稱陀螺無力矩時為何自由進動？關鍵是角動量在空間固定而角速度繞對稱軸轉動。
6. 轉動拉格朗日量 $L=\tfrac12\boldsymbol{\omega}\cdot\mathbf{I}\cdot\boldsymbol{\omega}-V$ 如何給出歐拉方程？關鍵是在主軸系寫分量並處理轉動參考系導數。
7. 泊松括號為何構成李代數？關鍵是反對稱性、雙線性與雅可比恆等式。
8. 勢 $V(r)=-k/r$ 與 $V(r)=-k/r^2$ 的軌道有何本質差別？關鍵是有效勢形狀與落入中心條件。
9. 作用量—角變量為何適合週期運動？關鍵是作用量守恆而角變量勻速增長。
10. 受驅杜芬振子的振幅響應為何出現多值與遲滯？關鍵是非線性頻移使共振曲線彎曲折疊。

1. Given $L=T-V$, how does the Legendre transform yield Hamilton's equations? The key is defining conjugate momentum $p=\partial L/\partial\dot q$ and proving the total-differential relation.
2. Why does Hamiltonian flow preserve phase volume? The key is computing the divergence of the phase-space velocity field and cancelling terms with Hamilton's equations.
3. How do two normal modes arise for the small-angle double pendulum? The key is linearising, solving the generalised eigenvalue problem, and identifying in-phase and out-of-phase modes.
4. Why does Bertrand's theorem allow only $1/r$ and $r^2$ potentials to close all bound orbits? The key is that the near-circular frequency ratio must be rational and energy-independent.
5. Why does a torque-free symmetric top precess freely? The key is angular momentum fixed in space while angular velocity rotates about the symmetry axis.
6. How does the rotational Lagrangian $L=\tfrac12\boldsymbol{\omega}\cdot\mathbf{I}\cdot\boldsymbol{\omega}-V$ yield Euler's equations? The key is writing components in principal axes and handling rotating-frame derivatives.
7. Why do Poisson brackets form a Lie algebra? The key is antisymmetry, bilinearity, and the Jacobi identity.
8. How do orbits differ essentially between $V(r)=-k/r$ and $V(r)=-k/r^2$? The key is effective-potential shape and the fall-to-centre condition.
9. Why are action-angle variables suited to periodic motion? The key is conserved action with an angle growing uniformly.
10. Why does the driven Duffing oscillator show multivalued response and hysteresis? The key is nonlinear frequency shift bending and folding the resonance curve.


## Deep Dive 1：拉格朗日力學與約束 Lagrangian Mechanics and Constraints

拉格朗日力學的起點是廣義座標：用最少而獨立的變量描述系統位形，例如單擺只用角度 $\theta$，雙擺用兩個角度，沿曲面滑動的質點可用曲面參數。動能與勢能寫成這些座標及其導數的函數，拉格朗日量 $L=T-V$ 代入歐拉—拉格朗日方程，便得到運動方程。理想約束力因與允許位移垂直而不做功，自動不出現；這不是把力「藏起來」，而是只問系統實際能走的方向上的動力學。

Lagrangian mechanics begins with generalised coordinates: the fewest independent variables describing configuration, such as one angle $\theta$ for a simple pendulum, two angles for a double pendulum, or surface parameters for a particle sliding on a surface. Kinetic and potential energy become functions of these coordinates and their derivatives, and inserting $L=T-V$ into the Euler-Lagrange equations gives the equations of motion. Ideal constraint forces do no work because they are perpendicular to allowed displacements, so they never appear. This is not hiding forces; it asks only about dynamics along directions the system can actually move.

$$ \frac{d}{dt}\frac{\partial L}{\partial\dot q_i}-\frac{\partial L}{\partial q_i}=0,\qquad L=T-V $$

以長度 $\ell$ 的單擺為例，$T=\tfrac12m\ell^2\dot\theta^2$，取最低點為勢能零點 $V=mg\ell(1-\cos\theta)$，方程化為 $\ddot\theta+(g/\ell)\sin\theta=0$。小角度時 $\sin\theta\approx\theta$，得到簡諧運動與週期 $2\pi\sqrt{\ell/g}$；大角度時週期變長，必須用橢圓積分或數值方法。同一個方程同時包含線性近似與非線性真相，這正是榮譽課程反覆示範的模式：先寫精確方程，再明確標示近似在哪一步進入。

For a pendulum of length $\ell$, $T=\tfrac12m\ell^2\dot\theta^2$ and, with zero potential at the bottom, $V=mg\ell(1-\cos\theta)$, giving $\ddot\theta+(g/\ell)\sin\theta=0$. At small angles $\sin\theta\approx\theta$, yielding simple harmonic motion with period $2\pi\sqrt{\ell/g}$; at large angles the period lengthens and elliptic integrals or numerical methods are needed. One equation contains both the linear approximation and the nonlinear truth, the pattern honours courses demonstrate repeatedly: write the exact equation first, then mark explicitly where approximation enters.

循環座標是拉格朗日法最漂亮的收穫之一：若 $L$ 不顯含某座標 $q_i$，其共軛動量 $p_i=\partial L/\partial\dot q_i$ 守恆。中心力問題中角度座標循環，給出角動量守恆；自由粒子位置座標循環，給出動量守恆。這把守恆律從「觀察到的巧合」變成「對稱性的直接讀出」。工程上，機器人動力學、軌道控制與最優控制都用廣義座標與拉格朗日或哈密頓形式，因為多連桿系統的約束用逐力分解處理極為繁瑣。

Cyclic coordinates are among the Lagrangian method's prettiest rewards: if $L$ does not explicitly contain a coordinate $q_i$, its conjugate momentum $p_i=\partial L/\partial\dot q_i$ is conserved. In central-force problems the angle is cyclic, giving angular momentum conservation; for a free particle position is cyclic, giving momentum conservation. Conservation laws become direct readouts of symmetry rather than observed coincidences. In engineering, robot dynamics, orbit control, and optimal control use generalised coordinates with Lagrangian or Hamiltonian forms because multi-link constraints are extremely tedious under force-by-force decomposition.

使用拉格朗日法時仍要警惕三類錯誤。第一，動能必須在慣性系中寫出，漏掉約束運動帶來的交叉項是常見失誤，例如支點水平振動的單擺。第二，勢能零點可任意選，但符號與高度方向必須一致。第三，非保守力如摩擦需要廣義力項或耗散函數，不能硬塞進 $V$。算完後用牛頓法抽查一個特殊位置的加速度，或檢查能量是否在無摩擦時守恆，是便宜而有效的驗證習慣。

Three error types still threaten Lagrangian work. First, kinetic energy must be written in an inertial frame; omitting cross terms from moving constraints, as in a pendulum with horizontally oscillating pivot, is common. Second, the potential zero is arbitrary but signs and height direction must be consistent. Third, non-conservative forces such as friction need generalised-force terms or a dissipation function and cannot be forced into $V$. Checking acceleration at one special position by Newtonian reasoning, or verifying energy conservation without friction, is a cheap and effective validation habit.

## Deep Dive 2：哈密頓形式、相空間與劉維爾定理 Hamiltonian Form, Phase Space, and Liouville

哈密頓形式經勒讓德變換把變量由 $(q,\dot q)$ 換成 $(q,p)$，其中 $p=\partial L/\partial\dot q$，$H=p\dot q-L$。在常見的動能二次型、勢能只依賴位置的情形，$H=T+V$ 等於總機械能；但這不是定義，含時約束或電磁場中 $H$ 與能量可不同。哈密頓方程把一個二階方程拆成兩個一階方程 $\dot q=\partial H/\partial p$、$\dot p=-\partial H/\partial q$，形式對稱而優美，也讓相空間流的幾何一目了然。

Hamiltonian form uses the Legendre transform to change variables from $(q,\dot q)$ to $(q,p)$, where $p=\partial L/\partial\dot q$ and $H=p\dot q-L$. In the common case of quadratic kinetic energy and position-only potential, $H=T+V$ equals total mechanical energy, but that is not the definition; with time-dependent constraints or electromagnetic fields, $H$ and energy can differ. Hamilton's equations split one second-order equation into two first-order ones, $\dot q=\partial H/\partial p$ and $\dot p=-\partial H/\partial q$, a symmetric and beautiful form that makes phase-space flow geometry transparent.

$$ \dot q=\frac{\partial H}{\partial p},\qquad \dot p=-\frac{\partial H}{\partial q},\qquad H=p\dot q-L $$

劉維爾定理說相體積守恆，證明只需計算散度：$\partial\dot q/\partial q+\partial\dot p/\partial p=\partial^2H/\partial q\partial p-\partial^2H/\partial p\partial q=0$。因此哈密頓流不可壓縮，軌跡不能交叉（唯一性），也不能被吸到一點。這個結果是統計力學的基石：微正則系綜在等能面上均勻分布的假設，正因相體積守恆而自洽；加速器物理中束流發射度的守恆（理想情形）也是同一原理。

Liouville's theorem states that phase volume is conserved, and the proof is a divergence calculation: $\partial\dot q/\partial q+\partial\dot p/\partial p=\partial^2H/\partial q\partial p-\partial^2H/\partial p\partial q=0$. Hamiltonian flow is therefore incompressible, trajectories cannot cross by uniqueness, and none can be attracted to a point. This result underpins statistical mechanics: the microcanonical ensemble's uniform distribution on an energy surface is self-consistent precisely because phase volume is conserved. Ideal beam emittance conservation in accelerator physics is the same principle.

泊松括號 $\{A,B\}=\partial A/\partial q\,\partial B/\partial p-\partial A/\partial p\,\partial B/\partial q$ 把任意觀測量的時間演化寫成 $\dot A=\{A,H\}+\partial A/\partial t$，並滿足反對稱性與雅可比恆等式，構成李代數。量子力學中括號被對易子取代，$\{q,p\}=1$ 對應 $[\hat q,\hat p]=i\hbar$，這是古典到量子最著名的橋之一。榮譽學生不必在此深入，但應認出：代數結構先於具體軌跡，守恆量就是與 $H$ 泊松括號為零的量。

The Poisson bracket $\{A,B\}=\partial A/\partial q\,\partial B/\partial p-\partial A/\partial p\,\partial B/\partial q$ writes any observable's evolution as $\dot A=\{A,H\}+\partial A/\partial t$ and satisfies antisymmetry and the Jacobi identity, forming a Lie algebra. In quantum mechanics brackets are replaced by commutators, with $\{q,p\}=1$ corresponding to $[\hat q,\hat p]=i\hbar$, one of the most famous classical-to-quantum bridges. Honours students need not go deep here, but should recognise that algebraic structure precedes individual trajectories and that conserved quantities are exactly those whose Poisson bracket with $H$ vanishes.

```mermaid
flowchart LR
    A[Lagrangian L of q and qdot] --> B[Conjugate momentum p]
    B --> C[Legendre transform]
    C --> D[Hamiltonian H of q and p]
    D --> E[Hamilton equations]
    E --> F[Phase space flow]
    F --> G[Liouville volume conservation]
    F --> H[Poisson brackets]
    H --> I[Bridge to quantum commutators]
```

## Deep Dive 3：中心力、有效勢與克卜勒軌道 Central Forces, Effective Potential, and Kepler Orbits

中心力問題的化簡分三步：兩體問題化為約化質量 $\mu=m_1m_2/(m_1+m_2)$ 的單體問題；角動量守恆使運動限制在平面內；徑向運動等效於一維勢 $U_{eff}(r)=U(r)+L^2/(2\mu r^2)$ 中的運動，其中第二項是離心勢壘。於是軌道形狀的討論變成讀一張勢能圖：總能量水平線與有效勢的交點是轉折點，谷底是圓軌道，能量高於漸近值則為非束縛軌道。這套方法同時適用於行星、衛星與古典原子模型。

Central-force reduction proceeds in three steps: the two-body problem becomes a one-body problem with reduced mass $\mu=m_1m_2/(m_1+m_2)$; angular momentum conservation confines motion to a plane; and radial motion is equivalent to one-dimensional motion in $U_{eff}(r)=U(r)+L^2/(2\mu r^2)$, whose second term is the centrifugal barrier. Orbit discussion becomes reading a potential diagram: intersections of the total-energy line with the effective potential are turning points, the valley bottom is a circular orbit, and energy above the asymptote means an unbound orbit. The same method serves planets, satellites, and classical atomic models.

$$ U_{eff}(r)=-\frac{GM\mu}{r}+\frac{L^2}{2\mu r^2},\qquad E=\frac12\mu\dot r^2+U_{eff}(r) $$

克卜勒問題即 $U=-k/r$ 的特例，軌道是圓錐曲線：$E<0$ 橢圓、$E=0$ 拋物線、$E>0$ 雙曲線，離心率 $e=\sqrt{1+2EL^2/(\mu k^2)}$。克卜勒三定律由此獲得動力學解釋：面積定律是角動量守恆，週期定律 $T^2\propto a^3$ 來自橢圓幾何與能量關係，橢圓定律則是反平方律的指紋。原稿把 $V=-k/r^2$ 的答案誤寫為圓錐曲線，必須糾正：$-k/r^2$ 勢更陡，離心勢壘可被壓倒，粒子可能螺旋落入中心，軌道一般不閉合。

The Kepler problem is the case $U=-k/r$, with conic-section orbits: ellipse for $E<0$, parabola for $E=0$, hyperbola for $E>0$, and eccentricity $e=\sqrt{1+2EL^2/(\mu k^2)}$. Kepler's three laws gain dynamical explanations: the area law is angular momentum conservation, the period law $T^2\propto a^3$ follows from ellipse geometry and energy relations, and the ellipse law is the fingerprint of the inverse-square law. The source draft misstated $V=-k/r^2$ orbits as conics and must be corrected: the $-k/r^2$ potential is steeper, can overwhelm the centrifugal barrier, and may send particles spiralling into the centre, with orbits generally unclosed.

伯特蘭定理進一步指出，在所有中心勢中，只有克卜勒勢 $-k/r$ 與諧振子勢 $\tfrac12kr^2$ 能使所有束縛軌道閉合。證明思路是分析近圓軌道：徑向小振盪頻率與角頻率之比必須是有理數，否則軌道進動成玫瑰形不閉合；再要求此比與能量、角動量無關，便只剩兩個勢。這解釋了為何行星軌道近乎閉合橢圓是反平方律的強證據，也為何微小擾動（如其他行星、廣義相對論修正）會造成可量測的進動，水星近日點進動正是歷史名例。

Bertrand's theorem adds that among all central potentials, only the Kepler potential $-k/r$ and the harmonic potential $\tfrac12kr^2$ close all bound orbits. The proof idea analyses near-circular orbits: the ratio of radial small-oscillation frequency to angular frequency must be rational or the orbit precesses into an unclosed rosette, and requiring this ratio to be independent of energy and angular momentum leaves only two potentials. This explains why nearly closed planetary ellipses are strong evidence for the inverse-square law and why small perturbations, from other planets or general-relativistic corrections, cause measurable precession, Mercury's perihelion being the historic example.

```mermaid
graph TD
    A[Central potential U of r] --> B[Add centrifugal term]
    B --> C[Effective potential curve]
    C --> D{Total energy level}
    D -->|At valley minimum| E[Circular orbit]
    D -->|Below asymptote| F[Bound orbit between turning points]
    D -->|Above asymptote| G[Unbound scattering orbit]
    F --> H{Kepler or harmonic?}
    H -->|Yes| I[Closed orbit by Bertrand]
    H -->|No| J[Precessing rosette]
```


## Deep Dive 4：剛體、慣量張量與歐拉方程 Rigid Bodies, Inertia Tensor, and Euler Equations

剛體轉動的完整描述需要慣量張量 $\mathbf{I}$，因為角動量 $\mathbf{L}=\mathbf{I}\cdot\boldsymbol{\omega}$ 一般不與角速度平行。選主軸座標系可使張量化為對角形式 $(I_1,I_2,I_3)$，這是對稱矩陣可對角化的物理應用。對稱陀螺 $I_1=I_2\ne I_3$ 是最重要的特例，地球、衛星與陀螺儀都近似此模型。原稿把轉動拉格朗日量寫成純量 $\tfrac12I\omega^2$ 只適用固定主軸情形，一般情形必須用張量二次型 $\tfrac12\boldsymbol{\omega}\cdot\mathbf{I}\cdot\boldsymbol{\omega}$。

Complete rigid-body rotation needs the inertia tensor $\mathbf{I}$, because angular momentum $\mathbf{L}=\mathbf{I}\cdot\boldsymbol{\omega}$ is generally not parallel to angular velocity. Principal-axis coordinates diagonalise the tensor to $(I_1,I_2,I_3)$, a physical application of symmetric-matrix diagonalisation. The symmetric top $I_1=I_2\ne I_3$ is the most important special case, approximated by Earth, satellites, and gyroscopes. The source draft's scalar $\tfrac12I\omega^2$ holds only for a fixed principal axis; the general case requires the tensor quadratic form $\tfrac12\boldsymbol{\omega}\cdot\mathbf{I}\cdot\boldsymbol{\omega}$.

$$ I_1\dot\omega_1-(I_2-I_3)\omega_2\omega_3=\tau_1\quad\text{and cyclic permutations} $$

歐拉方程是在隨體轉動的主軸系中寫 $\boldsymbol{\tau}=d\mathbf{L}/dt$ 的結果，非線性耦合項 $(I_2-I_3)\omega_2\omega_3$ 來自參考系本身的轉動。無力矩對稱陀螺中，$\mathbf{L}$ 在空間固定，$\boldsymbol{\omega}$ 繞對稱軸以自由進動頻率轉動，地球的錢德勒擺動即相關現象。非對稱剛體繞中間主軸的轉動不穩定，拋起的書本或網球拍會翻轉，這是賈尼別科夫效應的日常版本；繞最大或最小慣量軸則穩定。穩定性結論可由能量與角動量守恆的幾何交線讀出，不必逐時積分。

Euler's equations result from writing $\boldsymbol{\tau}=d\mathbf{L}/dt$ in the body-fixed principal frame, where nonlinear coupling terms such as $(I_2-I_3)\omega_2\omega_3$ come from the frame's own rotation. For a torque-free symmetric top, $\mathbf{L}$ is fixed in space while $\boldsymbol{\omega}$ rotates about the symmetry axis at the free-precession frequency, related to Earth's Chandler wobble. Rotation of an asymmetric body about its intermediate principal axis is unstable, so a tossed book or tennis racket flips, the everyday version of the Dzhanibekov effect; rotation about the largest or smallest inertia axis is stable. These stability conclusions can be read from the geometry of intersecting energy and angular-momentum surfaces without time integration.

陀螺進動的定性圖像是角動量向量的轉向：重力力矩垂直於 $\mathbf{L}$，主要改變其方向而非大小，於是自旋軸繞鉛直方向畫圓。進動角速度近似 $\Omega\approx Mgr/(I_3\omega_3)$，自旋越快進動越慢，這與直覺相反卻由 $d\mathbf{L}/dt=\boldsymbol{\tau}$ 直接給出。航海陀螺羅盤、衛星姿態控制與自行車穩定性都用到同一原理，但自行車的穩定還涉及轉向幾何，不能簡化為單一陀螺效應，這是科普敘事常犯的過度簡化。

The qualitative picture of gyroscopic precession is the turning of the angular-momentum vector: gravitational torque is perpendicular to $\mathbf{L}$ and mainly changes its direction, not magnitude, so the spin axis circles about the vertical. Precession rate is approximately $\Omega\approx Mgr/(I_3\omega_3)$; faster spin means slower precession, counterintuitive yet direct from $d\mathbf{L}/dt=\boldsymbol{\tau}$. Marine gyrocompasses, satellite attitude control, and bicycle stability all involve this principle, though bicycle stability also involves steering geometry and cannot be reduced to a single gyroscopic effect, an oversimplification common in popular accounts.

## Deep Dive 5：小振盪、簡正模與非線性 Small Oscillations, Normal Modes, and Nonlinearity

小振盪理論把任意穩定平衡附近的運動線性化：勢能在平衡點展開到二階，運動方程成為耦合線性系統，解是簡正模的疊加。每個簡正模有自己的頻率與振型，所有座標以同一頻率、同相或反相地振盪。數學上是廣義特徵值問題 $\mathbf{K}\mathbf{a}=\omega^2\mathbf{M}\mathbf{a}$，其中 $\mathbf{M}$ 與 $\mathbf{K}$ 分別是質量與勁度矩陣。分子振動光譜、橋樑模態分析與有限元振動計算，用的都是同一套線性代數骨架，只是自由度數目不同。

Small-oscillation theory linearises motion near any stable equilibrium: potential energy is expanded to second order and equations become a coupled linear system whose solution superposes normal modes. Each mode has its own frequency and shape, with all coordinates oscillating at one frequency, in phase or antiphase. Mathematically this is the generalised eigenvalue problem $\mathbf{K}\mathbf{a}=\omega^2\mathbf{M}\mathbf{a}$ for mass and stiffness matrices $\mathbf{M}$ and $\mathbf{K}$. Molecular vibrational spectra, bridge modal analysis, and finite-element vibration calculations share this linear-algebra skeleton, differing only in number of degrees of freedom.

雙擺小角度情形有兩個模式：同相模中兩擺如一根長擺一起搖，頻率較低；反相模中兩擺反向折疊，頻率較高。等質量等長時頻率為 $\omega^2=(2\pm\sqrt2)g/\ell$。一般初始條件是兩模疊加，出現拍頻式的能量交換；大角度時線性化失效，雙擺成為混沌的經典示範。從簡正模到混沌的過渡，正好展示線性近似的適用域如何隨振幅增大而崩解，這是榮譽課程應讓學生親眼在模擬中看到的現象。

The small-angle double pendulum has two modes: an in-phase mode where both bobs swing together like one long pendulum at lower frequency, and an out-of-phase mode where they fold against each other at higher frequency. For equal masses and lengths, $\omega^2=(2\pm\sqrt2)g/\ell$. General initial conditions superpose both modes, producing beat-like energy exchange; at large angles linearisation fails and the double pendulum becomes the classic chaos demonstration. The transition from normal modes to chaos shows exactly how the linear approximation's domain collapses with amplitude, a phenomenon honours students should watch in simulation.

受驅阻尼振子把共振、品質因子與相位關係一併呈現：驅動頻率接近固有頻率時振幅最大，阻尼越小峰越尖，$Q$ 值越高。杜芬振子加入三次非線性項 $\beta x^3$ 後，共振曲線彎曲，同一驅動頻率可有兩個穩定振幅，掃頻方向不同便出現遲滯跳躍。微機電系統、非線性光學與結構振動都受此影響。線性共振的「振幅無限大」只是無阻尼理想化，任何真實系統都由阻尼或非線性限制振幅，答題時必須指出這一點。

The driven damped oscillator displays resonance, quality factor, and phase relations together: amplitude peaks when drive frequency nears the natural frequency, and smaller damping gives a sharper peak and higher $Q$. Adding the cubic nonlinearity $\beta x^3$ of the Duffing oscillator bends the resonance curve so one drive frequency can have two stable amplitudes, with hysteresis jumps depending on sweep direction. Microelectromechanical systems, nonlinear optics, and structural vibration are all affected. Infinite amplitude at linear resonance is only the undamped idealisation; every real system is limited by damping or nonlinearity, a point answers must state.

```mermaid
pie title Energy sharing in rolling and oscillation examples
    "Translational kinetic" : 50
    "Rotational kinetic" : 25
    "Potential exchange" : 25
```

作用量—角變量為週期運動提供最經濟的描述：作用量 $J=\oint p\,dq$ 在緩慢改變參數時近似守恆（絕熱不變量），共軛角變量勻速增長。單擺長度緩慢縮短時振幅如何變化、磁瓶中帶電粒子的磁矩守恆，都可用絕熱不變量處理。舊量子論的玻爾—索末菲量子化把 $J$ 量子化為 $nh$ 的整數倍，雖已被現代量子力學取代，卻顯示古典作用量概念如何孕育量子條件，歷史與概念價值兼備。

Action-angle variables give the most economical description of periodic motion: action $J=\oint p\,dq$ is approximately conserved under slow parameter changes as an adiabatic invariant, while the conjugate angle grows uniformly. How pendulum amplitude changes as its length slowly shortens, and magnetic-moment conservation for charged particles in a magnetic bottle, both yield to adiabatic invariants. Old quantum theory's Bohr-Sommerfeld quantisation set $J$ to integer multiples of $nh$; superseded by modern quantum mechanics, it still shows how the classical action concept incubated quantum conditions, with both historical and conceptual value.

## 狹義相對論一瞥與課程收束 A Glimpse of Relativity and Course Synthesis

課程末尾的相對論一瞥只要求三件事：理解光速不變的實驗與概念地位、會用 $\gamma$ 因子計算時間膨脹與相對論動量、知道牛頓力學是低速極限。運動時鐘變慢 $\Delta t=\gamma\Delta\tau$，運動長度收縮 $L=L_0/\gamma$，動量 $\mathbf{p}=\gamma m\mathbf{v}$，總能量 $E=\gamma mc^2$，且 $E^2=(pc)^2+(mc^2)^2$。原稿列出的普朗克常數與高斯定律屬於電磁學與量子課程，在此移除以免混淆主線；正確的常數也要放在正確的課程脈絡中。

The closing relativity glimpse requires only three things: understanding the experimental and conceptual status of invariant light speed, using the $\gamma$ factor for time dilation and relativistic momentum, and knowing Newtonian mechanics as the low-speed limit. Moving clocks run slow, $\Delta t=\gamma\Delta\tau$; moving lengths contract, $L=L_0/\gamma$; momentum is $\mathbf{p}=\gamma m\mathbf{v}$; total energy is $E=\gamma mc^2$ with $E^2=(pc)^2+(mc^2)^2$. The source draft's Planck constant and Gauss's law belong to electromagnetism and quantum courses and are removed here to avoid confusing the main line; correct constants still need correct curricular context.

$$ E^2=(pc)^2+(mc^2)^2,\qquad \gamma=\frac{1}{\sqrt{1-v^2/c^2}} $$

回望全課，一條紅線貫穿始終：選系統與座標，寫方程或守恆律，解出並檢查極限。運動學訓練微積分語言，牛頓定律訓練受力分析，功與能、動量與角動量訓練守恆帳目，轉動與引力訓練對偶與有效勢，振盪訓練線性化與模式，相對論一瞥訓練模型邊界意識。後續課程無論是電磁學、量子力學還是統計力學，都會以新語言重演這條紅線；榮譽普通物理一的真正產出，是這套可遷移的工作習慣。

Looking back, one thread runs through the course: choose system and coordinates, write equations or conservation laws, solve, and check limits. Kinematics trains calculus language, Newton's laws train force analysis, work-energy and momentum train conservation bookkeeping, rotation and gravitation train duality and effective potentials, oscillations train linearisation and modes, and the relativity glimpse trains awareness of model boundaries. Later courses in electromagnetism, quantum mechanics, or statistical mechanics replay this thread in new languages. The true product of Honors General Physics I is this transferable working habit.

```mermaid
flowchart TD
    A[Kinematics with calculus] --> B[Newton dynamics]
    B --> C[Work energy and momentum]
    C --> D[Rotation and angular momentum]
    D --> E[Gravitation and orbits]
    E --> F[Oscillations and normal modes]
    F --> G[Relativity glimpse]
    C --> H[Lagrangian and Hamiltonian bridge]
    H --> I[Phase space and symmetry]
    I --> G
```


## 十道編號詳解 Ten Numbered Worked Solutions

### 詳解 1：拋體運動的分解與射程

一球以初速 $20\ \text{m/s}$、仰角 $30^\circ$ 從地面拋出，忽略空氣阻力，取 $g=9.8\ \text{m/s}^2$。水平分速 $v_x=20\cos30^\circ=17.3\ \text{m/s}$ 保持不變，鉛直分速 $v_{y0}=20\sin30^\circ=10\ \text{m/s}$ 以 $-g$ 減速。飛行時間由 $y=0$ 得 $t=2v_{y0}/g=2.04\ \text{s}$，射程 $R=v_xt=35.3\ \text{m}$，最高點 $h=v_{y0}^2/(2g)=5.10\ \text{m}$。檢查極限：角度趨零射程趨零，$45^\circ$ 時射程公式 $v_0^2\sin2\theta/g$ 給出最大值，量綱為 $(\text{m/s})^2/(\text{m/s}^2)=\text{m}$，三項檢查均通過。

A ball is launched from the ground at $20\ \text{m/s}$ and $30^\circ$ above horizontal, neglecting air drag with $g=9.8\ \text{m/s}^2$. Horizontal speed $v_x=20\cos30^\circ=17.3\ \text{m/s}$ stays constant, while vertical speed $v_{y0}=20\sin30^\circ=10\ \text{m/s}$ decelerates at $-g$. Flight time from $y=0$ is $t=2v_{y0}/g=2.04\ \text{s}$, range is $R=v_xt=35.3\ \text{m}$, and peak height is $h=v_{y0}^2/(2g)=5.10\ \text{m}$. Limit checks pass: range vanishes as angle tends to zero, the formula $v_0^2\sin2\theta/g$ peaks at $45^\circ$, and dimensions give $(\text{m/s})^2/(\text{m/s}^2)=\text{m}$.

### 詳解 2：斜面摩擦與加速度

質量 $2.0\ \text{kg}$ 的木塊在 $30^\circ$ 斜面上滑動，動摩擦係數 $\mu_k=0.20$。垂直斜面方向無加速度，正向力 $N=mg\cos30^\circ=17.0\ \text{N}$；沿斜面方向 $mg\sin30^\circ-\mu_kN=ma$，即 $9.8-3.4=2a$，得 $a=3.2\ \text{m/s}^2$ 沿斜面向下。若靜摩擦係數 $\mu_s=0.40$，最大靜摩擦 $\mu_sN=6.8\ \text{N}$ 小於重力分量 $9.8\ \text{N}$，木塊無法靜止，與滑動假設自洽。注意正向力不等於 $mg=19.6\ \text{N}$，這是斜面題最常見的錯誤來源。

A $2.0\ \text{kg}$ block slides on a $30^\circ$ incline with kinetic friction coefficient $\mu_k=0.20$. There is no acceleration normal to the surface, so normal force is $N=mg\cos30^\circ=17.0\ \text{N}$. Along the incline, $mg\sin30^\circ-\mu_kN=ma$, that is $9.8-3.4=2a$, giving $a=3.2\ \text{m/s}^2$ down the slope. If static coefficient $\mu_s=0.40$, maximum static friction $\mu_sN=6.8\ \text{N}$ is below the gravity component $9.8\ \text{N}$, so the block cannot rest, consistent with sliding. Note that normal force is not $mg=19.6\ \text{N}$, the commonest incline error.

### 詳解 3：功、彈簧勢能與速率

質量 $0.50\ \text{kg}$ 的物體以 $4.0\ \text{m/s}$ 撞向勁度係數 $k=200\ \text{N/m}$ 的水平彈簧，地面光滑。初始動能 $\tfrac12(0.50)(4.0)^2=4.0\ \text{J}$ 全部轉為彈簧勢能 $\tfrac12kx_{max}^2$，得 $x_{max}=\sqrt{2(4.0)/200}=0.20\ \text{m}$。壓縮一半即 $x=0.10\ \text{m}$ 時勢能為 $1.0\ \text{J}$，剩餘動能 $3.0\ \text{J}$，速率 $v=\sqrt{2(3.0)/0.50}=3.46\ \text{m/s}$。若地面有摩擦，機械能減少量等於摩擦功，必須先算 $W_{nc}$ 才能用能量方程，這正是系統帳目的實際操作。

A $0.50\ \text{kg}$ object moving at $4.0\ \text{m/s}$ strikes a horizontal spring of stiffness $k=200\ \text{N/m}$ on a smooth surface. Initial kinetic energy $\tfrac12(0.50)(4.0)^2=4.0\ \text{J}$ converts entirely to spring potential $\tfrac12kx_{max}^2$, giving $x_{max}=\sqrt{2(4.0)/200}=0.20\ \text{m}$. At half compression, $x=0.10\ \text{m}$, potential energy is $1.0\ \text{J}$, remaining kinetic energy is $3.0\ \text{J}$, and speed is $v=\sqrt{2(3.0)/0.50}=3.46\ \text{m/s}$. With ground friction, mechanical energy loss equals friction work, so $W_{nc}$ must be computed before using the energy equation, the practical operation of system bookkeeping.

### 詳解 4：完全非彈性碰撞與能量損失

質量 $3.0\ \text{kg}$ 的小車以 $4.0\ \text{m/s}$ 撞上靜止的 $1.0\ \text{kg}$ 小車並黏在一起，軌道光滑。動量守恆給出 $(3.0)(4.0)=(4.0)V$，共同速度 $V=3.0\ \text{m/s}$。碰前動能 $24\ \text{J}$，碰後 $\tfrac12(4.0)(3.0)^2=18\ \text{J}$，損失 $6.0\ \text{J}$ 轉為形變、熱與聲。動量守恆而動能不守恆並不矛盾，因為內力做功而合外衝量為零；若誤用動能守恆會得到錯誤速度，這是碰撞題的經典陷阱。

A $3.0\ \text{kg}$ cart moving at $4.0\ \text{m/s}$ hits a stationary $1.0\ \text{kg}$ cart and sticks, on a smooth track. Momentum conservation gives $(3.0)(4.0)=(4.0)V$, so common speed is $V=3.0\ \text{m/s}$. Kinetic energy falls from $24\ \text{J}$ before to $\tfrac12(4.0)(3.0)^2=18\ \text{J}$ after, losing $6.0\ \text{J}$ to deformation, heat, and sound. Momentum conservation with kinetic-energy loss is no contradiction, because internal forces do work while net external impulse vanishes. Wrongly imposing kinetic-energy conservation gives a false speed, the classic collision trap.

### 詳解 5：純滾動圓柱的加速度

實心圓柱質量 $M$、半徑 $R$，轉動慣量 $I=\tfrac12MR^2$，從傾角 $30^\circ$ 斜面純滾動而下。方程為 $Mg\sin\theta-f=Ma_{cm}$、力矩 $fR=I\alpha$、約束 $a_{cm}=R\alpha$。聯立得 $a_{cm}=g\sin\theta/(1+I/(MR^2))=(9.8)(0.5)/1.5=3.27\ \text{m/s}^2$，靜摩擦 $f=\tfrac13Mg\sin\theta$ 沿斜面向上。實心球 $I=\tfrac25MR^2$ 的加速度為 $g\sin\theta/1.4=3.50\ \text{m/s}^2$，比圓柱快，因為質量更集中於軸心附近，能量分配給轉動的比例較小。

A solid cylinder of mass $M$ and radius $R$, with moment of inertia $I=\tfrac12MR^2$, rolls without slipping down a $30^\circ$ incline. Equations are $Mg\sin\theta-f=Ma_{cm}$, torque $fR=I\alpha$, and constraint $a_{cm}=R\alpha$. Solving gives $a_{cm}=g\sin\theta/(1+I/(MR^2))=(9.8)(0.5)/1.5=3.27\ \text{m/s}^2$, with static friction $f=\tfrac13Mg\sin\theta$ up the slope. A solid sphere with $I=\tfrac25MR^2$ accelerates at $g\sin\theta/1.4=3.50\ \text{m/s}^2$, faster than the cylinder because its mass sits closer to the axis and a smaller energy share goes to rotation.

### 詳解 6：角動量守恆與轉速變化

花式滑冰者初始轉動慣量 $3.0\ \text{kg·m}^2$、角速度 $2.0\ \text{rad/s}$，收臂後轉動慣量降至 $1.0\ \text{kg·m}^2$，冰面力矩可忽略。角動量 $L=I\omega=6.0\ \text{kg·m}^2/\text{s}$ 守恆，新角速度 $\omega'=L/I'=6.0\ \text{rad/s}$。轉動動能由 $\tfrac12(3.0)(2.0)^2=6.0\ \text{J}$ 增至 $\tfrac12(1.0)(6.0)^2=18\ \text{J}$，多出的能量來自肌肉做功。角動量守恆不蘊含動能守恆，內力做功可以改變能量，這與碰撞題的教訓互為鏡像。

A figure skater begins with moment of inertia $3.0\ \text{kg·m}^2$ and angular speed $2.0\ \text{rad/s}$, then pulls in her arms, reducing inertia to $1.0\ \text{kg·m}^2$, with negligible ice torque. Angular momentum $L=I\omega=6.0\ \text{kg·m}^2/\text{s}$ is conserved, so new angular speed is $\omega'=L/I'=6.0\ \text{rad/s}$. Rotational kinetic energy rises from $\tfrac12(3.0)(2.0)^2=6.0\ \text{J}$ to $\tfrac12(1.0)(6.0)^2=18\ \text{J}$, the extra energy supplied by muscular work. Angular momentum conservation does not imply kinetic-energy conservation; internal work can change energy, mirroring the collision lesson.

### 詳解 7：圓軌道速度與週期

衛星在地球表面上方高度等於地球半徑處作圓軌道，取 $R_E=6.37\times10^6\ \text{m}$、$g=9.8\ \text{m/s}^2$，軌道半徑 $r=2R_E$。由 $GMm/r^2=mv^2/r$ 及 $GM=gR_E^2$，得 $v=\sqrt{gR_E/2}=\sqrt{(9.8)(6.37\times10^6)/2}=5.59\times10^3\ \text{m/s}$。週期 $T=2\pi r/v=2\pi(1.274\times10^7)/(5.59\times10^3)=1.43\times10^4\ \text{s}$，約 $4.0$ 小時。逃逸速度為圓軌道速度的 $\sqrt2$ 倍，即 $7.9\ \text{km/s}$，與能量判據 $E=0$ 一致，兩條路線互相驗證。

A satellite circles at altitude equal to Earth's radius, with $R_E=6.37\times10^6\ \text{m}$ and $g=9.8\ \text{m/s}^2$, so orbital radius is $r=2R_E$. From $GMm/r^2=mv^2/r$ and $GM=gR_E^2$, speed is $v=\sqrt{gR_E/2}=\sqrt{(9.8)(6.37\times10^6)/2}=5.59\times10^3\ \text{m/s}$. Period is $T=2\pi r/v=2\pi(1.274\times10^7)/(5.59\times10^3)=1.43\times10^4\ \text{s}$, about $4.0$ hours. Escape speed is $\sqrt2$ times circular speed, $7.9\ \text{km/s}$, agreeing with the energy criterion $E=0$, so two routes verify each other.

### 詳解 8：簡諧振子的頻率與能量

質量 $0.20\ \text{kg}$ 連接 $k=50\ \text{N/m}$ 彈簧作水平簡諧運動，振幅 $A=0.10\ \text{m}$。角頻率 $\omega_0=\sqrt{k/m}=\sqrt{250}=15.8\ \text{rad/s}$，頻率 $f=\omega_0/(2\pi)=2.52\ \text{Hz}$，週期 $0.397\ \text{s}$。最大速率 $v_{max}=A\omega_0=1.58\ \text{m/s}$，總能量 $\tfrac12kA^2=0.25\ \text{J}$，與 $\tfrac12mv_{max}^2=0.25\ \text{J}$ 一致。位移為振幅一半時，勢能佔總能量四分之一，動能佔四分之三，速率為最大值的 $\sqrt3/2$ 倍，這是相位幾何的直接結果。

A $0.20\ \text{kg}$ mass on a $k=50\ \text{N/m}$ spring oscillates horizontally with amplitude $A=0.10\ \text{m}$. Angular frequency is $\omega_0=\sqrt{k/m}=\sqrt{250}=15.8\ \text{rad/s}$, frequency is $f=\omega_0/(2\pi)=2.52\ \text{Hz}$, and period is $0.397\ \text{s}$. Maximum speed is $v_{max}=A\omega_0=1.58\ \text{m/s}$ and total energy is $\tfrac12kA^2=0.25\ \text{J}$, matching $\tfrac12mv_{max}^2=0.25\ \text{J}$. At half amplitude, potential energy is one quarter of the total and kinetic energy three quarters, so speed is $\sqrt3/2$ of maximum, a direct result of phase geometry.

### 詳解 9：由拉格朗日量推導單擺並估算週期

單擺長 $\ell=1.0\ \text{m}$，$L=\tfrac12m\ell^2\dot\theta^2-mg\ell(1-\cos\theta)$。歐拉—拉格朗日方程給出 $m\ell^2\ddot\theta+mg\ell\sin\theta=0$，質量消去，$\ddot\theta+(g/\ell)\sin\theta=0$，顯示週期與擺錘質量無關（理想模型）。小角度週期 $T_0=2\pi\sqrt{1.0/9.8}=2.01\ \text{s}$。振幅 $30^\circ$ 時修正因子約 $1+\theta_0^2/16=1+0.274/16=1.017$，週期約 $2.04\ \text{s}$，比小角度值長約百分之二。能同時給出精確方程、近似條件與修正量級，才是榮譽級答案。

A pendulum of length $\ell=1.0\ \text{m}$ has $L=\tfrac12m\ell^2\dot\theta^2-mg\ell(1-\cos\theta)$. The Euler-Lagrange equation gives $m\ell^2\ddot\theta+mg\ell\sin\theta=0$; mass cancels, leaving $\ddot\theta+(g/\ell)\sin\theta=0$, so period is independent of bob mass in the ideal model. Small-angle period is $T_0=2\pi\sqrt{1.0/9.8}=2.01\ \text{s}$. At $30^\circ$ amplitude the correction factor is about $1+\theta_0^2/16=1+0.274/16=1.017$, giving period near $2.04\ \text{s}$, roughly two percent longer. Supplying the exact equation, approximation condition, and correction size together is the honours-level answer.

### 詳解 10：相對論動量與牛頓極限

電子以 $v=0.80c$ 運動，$\gamma=1/\sqrt{1-0.64}=1/0.60=1.67$。相對論動量 $p=\gamma mv=1.67\times0.80\,mc=1.33\,mc$，比牛頓值 $0.80\,mc$ 大百分之六十七；總能量 $E=\gamma mc^2=1.67\,mc^2$，動能 $0.67\,mc^2$，而牛頓動能 $\tfrac12mv^2=0.32\,mc^2$，低估超過一半。反之 $v=0.01c$ 時 $\gamma\approx1.00005$，牛頓近似誤差約萬分之零點五。同一公式在兩端給出「必須修正」與「放心使用」兩個判斷，量化邊界正是本題的學習目標。

An electron moves at $v=0.80c$, so $\gamma=1/\sqrt{1-0.64}=1/0.60=1.67$. Relativistic momentum is $p=\gamma mv=1.67\times0.80\,mc=1.33\,mc$, sixty-seven percent above the Newtonian $0.80\,mc$. Total energy is $E=\gamma mc^2=1.67\,mc^2$ and kinetic energy $0.67\,mc^2$, while Newtonian kinetic energy $\tfrac12mv^2=0.32\,mc^2$ underestimates by more than half. Conversely at $v=0.01c$, $\gamma\approx1.00005$ and Newtonian error is about five parts in a hundred thousand. One formula yields both must-correct and safe-to-use judgements; quantifying the boundary is this problem's learning goal.

## 學習檢查清單與常見錯誤 Study Checklist and Common Errors

考前檢查應逐項自問：能否不看書推導拋體射程、斜面加速度、純滾動加速度與圓軌道速度？能否解釋動量守恆與動能守恆的條件差別？能否畫出有效勢並讀出轉折點？能否說出簡正模、伯特蘭定理與劉維爾定理的一句話版本？若某項只能背誦結論而不能重建推導，該項就是複習優先級。檢查清單的價值不在打勾的滿足感，而在暴露「以為懂了」的假象。

Pre-exam checking should ask item by item: can I derive projectile range, incline acceleration, rolling acceleration, and circular-orbit speed without the book? Can I explain the differing conditions for momentum and kinetic-energy conservation? Can I sketch an effective potential and read turning points? Can I state one-sentence versions of normal modes, Bertrand's theorem, and Liouville's theorem? Any item that can only be recited, not rebuilt, is a revision priority. A checklist's value lies not in ticking satisfaction but in exposing the illusion of understanding.

最常見的錯誤模式有五類：自由體圖混入 $m\mathbf{a}$ 或漏掉正向力方向；守恆律不查條件便套用；轉動題忘記轉軸位置與平行軸定理；能量題重複計算重力功與勢能；相對論題在低速誇大或高速忽略 $\gamma$。每類錯誤都對應一個心智模型的缺口，訂正時應回到模型層面而非只改數字。把錯題按模型分類整理，一個月後回看，進步軌跡會比分數更能說明問題。

Five error patterns dominate: free-body diagrams including $m\mathbf{a}$ or missing normal-force direction; conservation laws applied without checking conditions; rotation problems forgetting axis location and the parallel-axis theorem; energy problems double-counting gravity work and potential energy; relativity problems exaggerating $\gamma$ at low speed or ignoring it at high speed. Each pattern maps to a gap in a mental model, so correction should return to the model level rather than only fixing numbers. Sorting mistakes by model and reviewing after a month shows progress more honestly than scores.

```mermaid
graph LR
    A[Error in free-body diagram] --> F[Return to vector model]
    B[Conservation without conditions] --> G[Return to system model]
    C[Wrong moment of inertia] --> H[Return to rotation duality]
    D[Double-counted potential] --> G
    E[Gamma misjudged] --> I[Return to model boundary]
    F --> J[Redo derivation]
    G --> J
    H --> J
    I --> J
```

## References

- Newton, Isaac (1687). *Philosophiæ Naturalis Principia Mathematica*. London: Royal Society.
- Lagrange, Joseph-Louis (1788). *Mécanique analytique*. Paris: Desaint.
- Hamilton, William Rowan (1834). On a General Method in Dynamics. *Philosophical Transactions of the Royal Society*, 124, 247–308.
- Noether, Emmy (1918). Invariante Variationsprobleme. *Nachrichten von der Gesellschaft der Wissenschaften zu Göttingen*, 235–257.
- Bertrand, Joseph (1873). Théorème relatif au mouvement d'un point attiré vers un centre fixe. *Comptes rendus hebdomadaires des séances de l'Académie des Sciences*, 77, 849–853.
- Einstein, Albert (1905). Zur Elektrodynamik bewegter Körper. *Annalen der Physik*, 17, 891–921.
- Goldstein, Herbert, Poole, Charles, and Safko, John (2002). *Classical Mechanics* (3rd ed.). Addison-Wesley.
- Taylor, John R. (2005). *Classical Mechanics*. University Science Books.
- Kleppner, Daniel, and Kolenkow, Robert (2014). *An Introduction to Mechanics* (2nd ed.). Cambridge University Press.
