# PHYS 1112 — General Physics I (Calculus-based, Honors)

## 課程定位與學習方法

榮譽微積分力學與代數式入門課程的差別，不在於多背幾條公式，而在於把運動視為隨時間演化的函數：位置對時間微分得速度，速度再微分得加速度，力則決定加速度如何改變。當力隨位置、速度或時間變化時，問題自然成為微分方程，解題就是在給定初條件下求出整條軌跡，並檢查能量、動量與角動量等守恆量是否與方程一致。

Honors calculus-based mechanics differs from an algebra-based introduction not by adding more formulas to memorise, but by treating motion as a function evolving in time: differentiating position gives velocity, differentiating velocity gives acceleration, and force determines how acceleration changes. When force depends on position, velocity, or time, the problem naturally becomes a differential equation, and solving it means finding the whole trajectory from given initial conditions while checking whether conserved quantities such as energy, momentum, and angular momentum agree with the equation.

本課程的主線可以濃縮為一句話：先選座標與系統，再寫出受力或勢能，然後用微積分把局部規律累積成全域結果。積分不只是求面積，它可以把變力沿路徑累積成功、把衝量累積成動量變化、把質量分布累積成質心與轉動慣量；微分則把守恆律還原為每一瞬間都成立的局部關係，兩者互為逆運算正是力學計算的骨架。

The main thread of this course can be compressed into one sentence: first choose coordinates and a system, then write down the forces or the potential energy, and finally use calculus to accumulate a local law into a global result. Integration is not merely finding areas; it accumulates a variable force along a path into work, an impulse into a change of momentum, and a mass distribution into a centre of mass and a moment of inertia, while differentiation reduces a conservation law to a local relation holding at every instant, and the inverse relationship between the two operations is the skeleton of mechanics calculations.

學習時應養成三個檢查習慣。第一是量綱檢查，每一項的單位必須相同，積分中的微元也帶單位；第二是極限檢查，把參數推向零、無窮大或特殊角度，看結果是否回到熟悉的簡單情形；第三是守恆檢查，若外力做功為零而機械能卻改變，推導中必有錯誤。這些檢查比多做十道同型題更能暴露概念漏洞。

Three checking habits should be cultivated while learning. The first is dimensional checking, in which every term must share the same units and the differential element inside an integral also carries units; the second is limiting-case checking, pushing a parameter toward zero, infinity, or a special angle to see whether the result returns to a familiar simple case; the third is conservation checking, since if external forces do no work yet mechanical energy changes, the derivation must contain an error. These checks expose conceptual gaps far better than doing ten more problems of the same type.

## 雙語關鍵概念表 Bilingual Key Concepts

| 中文概念 | English concept | 定義或公式 | 典型用途 |
|---|---|---|---|
| 位置向量 | position vector | $\vec r(t)$ | 描述質點在三維空間的位置 |
| 速度 | velocity | $\vec v=d\vec r/dt$ | 位置的瞬時變化率 |
| 加速度 | acceleration | $\vec a=d\vec v/dt$ | 速度的瞬時變化率 |
| 切向加速度 | tangential acceleration | $a_t=dv/dt$ | 速率大小的改變 |
| 法向加速度 | normal acceleration | $a_n=v^2/\rho$ | 方向改變與曲率 |
| 牛頓第二定律 | Newton's second law | $\vec F_{\rm net}=m\vec a$ | 由合力求運動 |
| 變力 | variable force | $\vec F(\vec r,\vec v,t)$ | 彈簧、阻力、引力 |
| 線積分 | line integral | $\int_C \vec F\cdot d\vec r$ | 沿路徑計算功 |
| 功 | work | $W=\int \vec F\cdot d\vec r$ | 能量傳遞的量度 |
| 動能 | kinetic energy | $K=\tfrac12 mv^2$ | 運動狀態的能量 |
| 勢能 | potential energy | $\vec F=-\nabla U$ | 保守力的儲能 |
| 保守力 | conservative force | $\oint\vec F\cdot d\vec r=0$ | 功與路徑無關 |
| 衝量 | impulse | $\vec J=\int\vec F\,dt$ | 動量變化 |
| 線動量 | linear momentum | $\vec p=m\vec v$ | 碰撞與系統運動 |
| 質心 | centre of mass | $\vec R=\sum m_i\vec r_i/M$ | 系統整體運動 |
| 角速度 | angular velocity | $\vec\omega$ | 轉動快慢與軸向 |
| 角加速度 | angular acceleration | $\vec\alpha=d\vec\omega/dt$ | 角速度變化率 |
| 力矩 | torque | $\vec\tau=\vec r\times\vec F$ | 改變角動量 |
| 角動量 | angular momentum | $\vec L=\vec r\times\vec p$ | 中心力下守恆 |
| 轉動慣量 | moment of inertia | $I=\int r_\perp^2\,dm$ | 轉動的慣性 |
| 慣量張量 | inertia tensor | $I_{ij}=\int\rho(\delta_{ij}r^2-x_ix_j)dV$ | 三維剛體轉動 |
| 平行軸定理 | parallel-axis theorem | $I=I_{\rm cm}+Md^2$ | 換軸計算慣量 |
| 有效勢 | effective potential | $U_{\rm eff}=U+L^2/(2\mu r^2)$ | 化約中心力問題 |
| 約化質量 | reduced mass | $\mu=m_1m_2/(m_1+m_2)$ | 二體化為一體 |
| 簡諧運動 | simple harmonic motion | $\ddot x+\omega_0^2x=0$ | 線性回復力振盪 |
| 阻尼比 | damping ratio | $\zeta=c/(2\sqrt{km})$ | 振盪衰減分類 |
| 共振 | resonance | 驅動頻率接近固有頻率 | 振幅放大 |
| 萬有引力 | gravitation | $F=Gm_1m_2/r^2$ | 軌道與潮汐 |
| 逃逸速度 | escape speed | $v_{\rm esc}=\sqrt{2GM/R}$ | 脫離引力束縛 |
| 拉格朗日量 | Lagrangian | $L=T-U$ | 變分表述的入口 |

## 向量、座標與運動學

向量不是三個互不相干的數字，而是一個有大小與方向的幾何量，座標分量只是它在選定基底下的投影。點積提取平行分量並給出功與投影，叉積提取垂直分量並給出力矩與角動量；當基底本身隨時間轉動時，例如極座標的徑向與橫向單位向量，微分必須同時處理分量變化與基底轉動，這正是圓周運動出現向心項的來源。

A vector is not three unrelated numbers but a geometric quantity with magnitude and direction, whose components are merely its projections onto a chosen basis. The dot product extracts the parallel component and yields work and projections, while the cross product extracts the perpendicular component and yields torque and angular momentum; when the basis itself rotates with time, as the radial and transverse unit vectors in polar coordinates do, differentiation must handle both changing components and the rotating basis, which is exactly where the centripetal term in circular motion comes from.

在極座標中，位置寫成 $\vec r=r\hat r$，而 $\dot{\hat r}=\dot\theta\hat\theta$、$\dot{\hat\theta}=-\dot\theta\hat r$。逐項微分兩次便得到徑向加速度 $a_r=\ddot r-r\dot\theta^2$ 與橫向加速度 $a_\theta=r\ddot\theta+2\dot r\dot\theta$。其中 $-r\dot\theta^2$ 不是額外添加的假想力，而是方向不斷改變的幾何後果；$2\dot r\dot\theta$ 則在旋轉參考系中對應科里奧利效應的來源。

In polar coordinates the position is written as $\vec r=r\hat r$, with $\dot{\hat r}=\dot\theta\hat\theta$ and $\dot{\hat\theta}=-\dot\theta\hat r$. Differentiating term by term twice gives the radial acceleration $a_r=\ddot r-r\dot\theta^2$ and the transverse acceleration $a_\theta=r\ddot\theta+2\dot r\dot\theta$. The term $-r\dot\theta^2$ is not an extra fictitious force added by hand but the geometric consequence of a continually changing direction, while $2\dot r\dot\theta$ corresponds, in a rotating frame, to the origin of the Coriolis effect.

$$ \vec v=\dot r\,\hat r+r\dot\theta\,\hat\theta,\qquad \vec a=(\ddot r-r\dot\theta^2)\hat r+(r\ddot\theta+2\dot r\dot\theta)\hat\theta $$

選擇座標的原則是讓對稱性替你做工。中心力問題用極座標，因為力只有徑向分量；斜面問題把軸沿斜面，因為正向力與一個座標軸重合；拋體問題用直角座標，因為重力分量恆定。座標選得好，方程會自動解耦；選得差，同一物理問題會變成一團耦合的三角函數，這不是物理變難，而是描述變笨。

The principle for choosing coordinates is to let symmetry do the work for you. Central-force problems use polar coordinates because the force has only a radial component; incline problems align an axis with the slope because the normal force coincides with a coordinate direction; projectile problems use Cartesian coordinates because the components of gravity are constant. With well-chosen coordinates the equations decouple automatically, whereas with poorly chosen ones the same physical problem becomes a tangle of coupled trigonometric functions, not because the physics grew harder but because the description grew clumsier.

```mermaid
flowchart TD
    A[Identify symmetry and constraints] --> B{Force direction}
    B -->|Fixed direction| C[Cartesian axes]
    B -->|Toward a centre| D[Polar or spherical]
    B -->|Along a surface| E[Natural coordinates]
    C --> F[Write components]
    D --> F
    E --> F
    F --> G[Check decoupling and limits]
```

## 變力、功與能量積分

當力隨位置變化時，$W=Fd$ 只在力恆定且與位移共線時成立，一般情形必須把路徑切成無窮小段，每段上力近似恆定，再取極限得到線積分。這個定義自動處理力的方向：只有沿位移方向的分量做功，垂直分量如圓周運動的向心力不改變速率，只改變方向，這解釋了為何衛星在圓軌道上動能恆定而速度向量卻時刻改變。

When force varies with position, $W=Fd$ holds only if the force is constant and collinear with the displacement; in general the path must be cut into infinitesimal pieces on which the force is nearly constant, and taking the limit gives a line integral. This definition handles direction automatically: only the component along the displacement does work, while a perpendicular component such as the centripetal force in circular motion changes direction without changing speed, which explains why a satellite in a circular orbit keeps constant kinetic energy even though its velocity vector changes at every moment.

$$ W=\int_C \vec F\cdot d\vec r=\int_{t_1}^{t_2}\vec F\cdot\vec v\,dt,\qquad P=\frac{dW}{dt}=\vec F\cdot\vec v $$

功—能定理不是新定律，而是牛頓第二定律沿路徑積分的結果：把 $m\,d\vec v/dt$ 與 $d\vec r$ 點乘並積分，右邊恰好成為動能的變化。因此它在任何力下都成立，包括摩擦力與阻力；勢能則只對保守力有定義，因為只有當功與路徑無關時，才能把某個位置的能量賦予單一數值，否則同一點會因來路不同而有不同勢能，概念便自相矛盾。

The work–energy theorem is not a new law but the result of integrating Newton's second law along a path: dotting $m\,d\vec v/dt$ with $d\vec r$ and integrating turns the right-hand side into exactly the change in kinetic energy. It therefore holds for any force, including friction and drag; potential energy, by contrast, is defined only for conservative forces, because only when work is path-independent can a single energy value be assigned to a position, otherwise the same point would carry different potential energies depending on the route taken and the concept would contradict itself.

保守力的判據有三種等價表述：沿任意閉合路徑功為零、功與路徑無關、以及力是某個標量勢的負梯度。在單連通區域內還可寫成旋度為零 $\nabla\times\vec F=0$。重力與理想彈簧力滿足判據，動摩擦力不滿足，因為它總與運動方向相反，繞一圈回到原點仍消耗能量，這份耗散最終變成熱，提醒我們機械能只是總能量帳本中的一欄。

The criterion for a conservative force has three equivalent formulations: the work around any closed path vanishes, the work is path-independent, and the force is the negative gradient of a scalar potential. In a simply connected region it can also be written as zero curl, $\nabla\times\vec F=0$. Gravity and the ideal spring force satisfy the criterion, while kinetic friction does not, because it always opposes the motion and still consumes energy after a full loop back to the start; that dissipation ends up as heat, reminding us that mechanical energy is only one column in the total energy ledger.

```mermaid
sequenceDiagram
    participant Force
    participant Path
    participant Energy
    Force->>Path: component along dr
    Path->>Energy: integrate F dot dr
    Energy-->>Force: change in kinetic energy
    Note over Energy: conservative part stored as U
```

## 五個核心心智模型

### 心智模型一：微分方程即運動的生成規則

把牛頓定律看成生成規則而非代數公式，是榮譽課程的第一個轉變。給定力函數與初位置、初速度，二階微分方程在適當條件下唯一決定未來軌跡；解析解告訴我們參數如何影響行為，例如振盪頻率只由 $k/m$ 決定而與振幅無關，這類洞察是逐點數值表給不出的。反過來說，當方程非線性到無法解析求解時，數值積分不是失敗，而是同一生成規則的另一種執行方式。

Viewing Newton's law as a generating rule rather than an algebraic formula is the first shift in an honors course. Given a force function together with initial position and velocity, a second-order differential equation under suitable conditions uniquely determines the future trajectory; an analytic solution reveals how parameters shape behaviour, for instance that the oscillation frequency depends only on $k/m$ and not on amplitude, an insight no table of pointwise numbers can supply. Conversely, when an equation is too nonlinear for analytic solution, numerical integration is not a failure but another way of executing the same generating rule.

$$ m\ddot{\vec r}=\vec F(\vec r,\dot{\vec r},t),\qquad \vec r(0)=\vec r_0,\quad \dot{\vec r}(0)=\vec v_0 $$

### 心智模型二：守恆量是對稱性的帳本

能量、動量與角動量守恆並非三條孤立口訣，而是分別對應時間平移、空間平移與旋轉對稱性的帳本，這一點由諾特 (1918) 的定理精確表述。解題時先問哪個對稱性未被外力破壞，往往比直接列方程更快：中心力破壞平移對稱卻保留旋轉對稱，於是角動量守恆而動量不守恆；碰撞中內力衝量遠大於外力衝量時，動量近似守恆而機械能可以大幅損失。

Conservation of energy, momentum, and angular momentum are not three isolated slogans but ledgers corresponding respectively to time-translation, space-translation, and rotational symmetry, a correspondence stated precisely by Noether (1918). Asking first which symmetry external forces leave unbroken is often faster than writing equations directly: a central force breaks translational symmetry but preserves rotational symmetry, so angular momentum is conserved while momentum is not, and in a collision where internal impulses dwarf external ones, momentum is approximately conserved while mechanical energy may be lost in large amounts.

### 心智模型三：積分把局部累積成全域

許多力學量本質上是累積：功是力沿路徑的累積，衝量是力隨時間的累積，質心是質量分布的一階矩，轉動慣量是質量乘距離平方的累積。掌握這一模型後，面對新量時先問三件事——被積函數是什麼、微元如何選、積分域的邊界在哪裡——便能自己構造公式，而不必等待課本給出，例如細棒、圓盤與球殼的慣量都只是同一積分換了對稱性。

Many mechanical quantities are fundamentally accumulations: work accumulates force along a path, impulse accumulates force over time, the centre of mass is the first moment of a mass distribution, and the moment of inertia accumulates mass times squared distance. Once this model is grasped, facing a new quantity means asking three things first — what is the integrand, how is the element chosen, and where are the boundaries of the domain — so that formulas can be constructed rather than awaited from a textbook; the inertias of a rod, a disc, and a spherical shell are all the same integral with different symmetry.

$$ I=\int r_\perp^2\,dm,\qquad \vec R_{\rm cm}=\frac{1}{M}\int \vec r\,dm,\qquad \vec J=\int_{t_1}^{t_2}\vec F\,dt $$

### 心智模型四：有效勢把高維問題壓成一維圖像

中心力問題看似二維，卻因角動量守恆而可化約為徑向的一維運動：離心項 $L^2/(2\mu r^2)$ 像一堵隨距離變化的牆，與真實勢疊加成有效勢。讀圖便能判斷束縛或散射、轉折點位置與圓軌道穩定性，不必先解出 $r(t)$。這種「先看能量地形，再談軌跡細節」的思維，後來在量子力學的勢阱與化學反應的反應座標中反覆出現。

A central-force problem looks two-dimensional, yet angular-momentum conservation reduces it to one-dimensional radial motion: the centrifugal term $L^2/(2\mu r^2)$ acts like a wall that changes with distance and adds to the real potential to form an effective potential. Reading the graph then reveals bound versus scattering behaviour, turning-point locations, and circular-orbit stability without first solving for $r(t)$. This habit of examining the energy landscape before trajectory details recurs later in quantum potential wells and in reaction coordinates in chemistry.

### 心智模型五：剛體是受約束的質點系

剛體不是新物種，而是質點間距離固定的質點系；把牛頓定律對所有質點求和，內力成對抵消，得到質心運動方程，再對質心取力矩便得到轉動方程。平動與轉動因此可以分開處理：質心像一個受合外力的質點，繞質心的轉動則由合外力矩與慣量決定。滾動、碰撞與陀螺問題的全部技巧，都是在這兩條方程上加上約束條件。

A rigid body is not a new species of object but a particle system whose inter-particle distances are fixed; summing Newton's law over all particles cancels internal forces in pairs and yields the centre-of-mass equation, while taking torques about the centre of mass yields the rotational equation. Translation and rotation can therefore be handled separately: the centre of mass moves like a particle under the net external force, and rotation about it is governed by the net external torque and the inertia. All the technique in rolling, collisions, and gyroscope problems consists of adding constraint conditions to these two equations.

$$ M\ddot{\vec R}_{\rm cm}=\vec F_{\rm ext},\qquad \left(\frac{d\vec L}{dt}\right)_{\rm cm}=\vec\tau_{\rm ext,cm} $$

```mermaid
mindmap
  root((Honors mechanics))
    Differential equations
      Initial conditions
      Analytic solutions
      Numerical integration
    Conservation laws
      Energy
      Momentum
      Angular momentum
    Accumulation
      Work integral
      Impulse
      Inertia integral
    Effective potential
      Centrifugal barrier
      Turning points
    Rigid body
      Centre of mass
      Torque and inertia
```

## 動量、質心與碰撞

質心運動定理的威力在於它對內力完全免疫：爆炸、碰撞、肌肉收縮都不能改變系統質心的軌跡，除非有外力介入。跳水運動員在空中收腿翻滾，質心仍沿拋物線運動；火箭靠噴出氣體獲得推力，本質上是火箭加氣體這一擴大系統的質心運動與動量分配。選系統邊界時把相互作用的雙方都納入，往往能讓複雜內力自動消失。

The power of the centre-of-mass theorem is its complete immunity to internal forces: explosions, collisions, and muscle contractions cannot alter the trajectory of a system's centre of mass unless an external force intervenes. A diver tucking and somersaulting in mid-air still has a centre of mass following a parabola, and a rocket gaining thrust by expelling gas is fundamentally the centre-of-mass motion and momentum sharing of the enlarged rocket-plus-gas system. Drawing the system boundary to include both parties of an interaction often makes complicated internal forces vanish automatically.

碰撞分析要分清兩個時間尺度。碰撞持續時間極短時，重力等有限外力的衝量可忽略，總動量守恆；但機械能是否守恆取決於形變能否完全回復，彈性碰撞兩者皆守恆，完全非彈性碰撞則在動量守恆下損失最多動能。恢復係數把這條光譜量化為分離速率與接近速率之比，介於零與一之間，實際材料的值還隨撞擊速度變化，並非普適常數。

Collision analysis requires separating two time scales. When the collision duration is extremely short, the impulse of finite external forces such as gravity is negligible and total momentum is conserved; whether mechanical energy is conserved depends on whether deformation fully recovers, with elastic collisions conserving both and perfectly inelastic collisions losing the maximum kinetic energy consistent with momentum conservation. The coefficient of restitution quantifies this spectrum as the ratio of separation speed to approach speed, lying between zero and one, and its value for real materials varies with impact speed rather than being a universal constant.

變質量系統如火箭需要小心：直接對火箭寫 $F=dp/dt$ 會因質量流失而出錯，正確做法是對「火箭加已噴氣體」的固定質點集合寫動量守恆，再取微分。由此得到的齊奧爾科夫斯基方程表明速度增量只依賴排氣速度與質量比的對數，這解釋了為何多級火箭如此重要——拋棄空燃料箱等於提高有效質量比，而對數關係使任何單級設計都面臨嚴苛上限。

Variable-mass systems such as rockets need care: writing $F=dp/dt$ directly for the rocket errs because mass is being lost, and the correct approach is to write momentum conservation for the fixed particle set consisting of rocket plus already-expelled gas, then differentiate. The resulting Tsiolkovsky equation shows that the velocity increment depends only on exhaust speed and the logarithm of the mass ratio, which explains why multistage rockets matter so much — discarding empty tanks raises the effective mass ratio, while the logarithmic relation imposes a harsh ceiling on any single-stage design.

$$ \Delta v=v_e\ln\frac{m_0}{m_f},\qquad e=\frac{\text{separation speed}}{\text{approach speed}} $$

```mermaid
stateDiagram-v2
    [*] --> FreeFlight
    FreeFlight --> Contact: surfaces meet
    Contact --> Compression: deformation grows
    Compression --> Restitution: elastic recovery
    Restitution --> FreeFlight: separation
    Compression --> Sticking: perfectly inelastic
    Sticking --> [*]
```

## 三個根本分歧

### 根本分歧一：解析解與數值解誰更「懂」物理

解析派的最強論證是：閉式解揭示參數依賴與標度律，例如單擺小角度週期與質量無關、克卜勒第三定律的冪次關係，這些結構在數值表裡隱而不顯，而且解析解對所有初條件一次成立。數值派的最強反駁是：真實系統幾乎從不滿足解析所需的理想化——阻力隨速度平方變化、質量分布不均勻、多體相互作用——堅持解析等於只研究玩具模型，而辛積分器等數值方法能保持守恆結構並處理任意複雜度。成熟的立場是把兩者當互補工具：解析解提供理解與驗證基準，數值解提供現實適用範圍，兩者互相校驗時最可靠。

The strongest argument of the analytic camp is that a closed-form solution reveals parameter dependence and scaling laws, such as the small-angle pendulum period being independent of mass or the power-law relation in Kepler's third law, structures that remain hidden in a numerical table, and that an analytic solution holds for all initial conditions at once. The strongest rebuttal of the numerical camp is that real systems almost never satisfy the idealisations analytic methods require — drag quadratic in speed, non-uniform mass distribution, many-body interactions — so insisting on analytic solutions means studying only toy models, whereas numerical methods such as symplectic integrators preserve conservation structure and handle arbitrary complexity. The mature position treats the two as complementary tools: analytic solutions supply understanding and verification benchmarks, numerical solutions supply realistic reach, and the pair is most trustworthy when each checks the other.

### 根本分歧二：力與能量誰是更基本的概念

力派的最強論證是因果性與局部性：力在每一瞬間決定加速度，能處理摩擦、約束與接觸等沒有勢能的情形，而且感測器直接量測的正是力。能量派的最強反駁是普適性與簡潔：能量是標量，不必分解分量，能跨越力學、熱學與電磁學統一記帳，拉格朗日與哈密頓表述更顯示整個力學可由一個標量函數生成。歷史上兩條路線並未分出勝負，而是分工：需要軌跡細節與約束力時用牛頓表述，需要守恆、穩定性與推廣到場論時用能量表述，榮譽課程的價值正在於能在兩者間自由翻譯。

The strongest argument of the force camp is causality and locality: force determines acceleration at every instant, handles friction, constraints, and contact where no potential energy exists, and is exactly what sensors measure directly. The strongest rebuttal of the energy camp is universality and economy: energy is a scalar requiring no component decomposition, keeps unified accounts across mechanics, thermodynamics, and electromagnetism, and the Lagrangian and Hamiltonian formulations show that all of mechanics can be generated from a single scalar function. Historically the two routes never produced a winner but a division of labour: the Newtonian formulation serves when trajectory detail and constraint forces are needed, the energy formulation when conservation, stability, and extension to field theory are needed, and the value of an honors course lies precisely in translating freely between them.

### 根本分歧三：決定論與混沌如何共存

決定論派的最強論證是方程本身：給定精確初條件，牛頓方程的解唯一，拉普拉斯式的全知者原則上能預言一切，三體問題的數值軌跡也確實可重現。混沌派的最強反駁是實作層面：初條件永遠只有有限精度，而正李雅普諾夫指數使誤差指數放大，預測時限因此有物理上限，這不是計算能力不足，而是資訊在系統中被真實地放大與混合。兩者並不矛盾——決定論是方程的性質，不可預測性是有限精度觀察者的性質；理解這一點，才能明白為何天氣預報有期限而行星軌道表卻能用上千年，差別在誤差放大率而非定律本身。

The strongest argument of the determinist camp is the equations themselves: given exact initial conditions, the solution of Newton's equations is unique, a Laplacean omniscient observer could in principle predict everything, and numerical three-body trajectories are indeed reproducible. The strongest rebuttal of the chaos camp is practical: initial conditions are only ever known to finite precision, and a positive Lyapunov exponent amplifies errors exponentially, so the prediction horizon has a physical ceiling — not a shortfall of computing power but information genuinely being amplified and mixed within the system. The two views do not contradict each other, since determinism is a property of the equations while unpredictability is a property of a finite-precision observer; grasping this explains why weather forecasts have an expiry date while planetary ephemerides serve for millennia, the difference lying in error amplification rates rather than in the laws themselves.

```mermaid
flowchart LR
    A[Exact initial state] --> B[Unique trajectory]
    C[Finite precision] --> D[Error ball]
    D --> E{Positive Lyapunov exponent}
    E -->|Yes| F[Exponential divergence]
    E -->|No| G[Bounded uncertainty]
    F --> H[Finite prediction horizon]
```

## 十個深度問題

1. **深度問題一**：線性阻力 $F=-bv$ 與二次阻力 $F=-cv|v|$ 分別給出怎樣的終端速度與趨近方式，為何小雨滴與跳傘者適用不同模型？
2. **深度問題二**：單擺大角度方程 $\ddot\theta+(g/L)\sin\theta=0$ 為何沒有初等函數解，橢圓積分在其中扮演什麼角色？
3. **深度問題三**：由作用量極值 $\delta S=0$ 如何推出歐拉—拉格朗日方程，端點固定條件在哪一步被使用？
4. **深度問題四**：為何圓周運動用極座標、拋體用直角座標，座標選擇如何影響方程耦合程度？
5. **深度問題五**：三體問題為何一般不可積，混沌與能量、角動量守恆如何同時成立？
6. **深度問題六**：質心分離如何把二體問題化約為一體，約化質量在氫原子與雙星系統中各有何意義？
7. **深度問題七**：由 $U(r)=-GMm/r$ 構造有效勢後，如何從圖形讀出圓軌道、束縛態與散射態的條件？
8. **深度問題八**：慣量張量為何有六個獨立分量，主軸存在性背後的數學定理是什麼？
9. **深度問題九**：旋轉機械的臨界轉速如何由共振條件決定，陀螺效應又如何移動臨界點？
10. **深度問題十**：維里定理 $2\langle T\rangle=-\langle U\rangle$ 對引力束縛系統成立的條件是什麼，違反它意味著什麼？

上述問題的共同點是都不能靠套公式回答，而要求把方程、守恆量與極限行為連起來思考。建議的自學方法是先合上課本用十分鐘寫出推導骨架，再對照詳解補上缺失步驟，最後改變一個參數或條件自問結果如何變化；能預測變化方向，才算真正掌握模型而非記住答案。

What these questions share is that none can be answered by plugging into a formula; each requires connecting equations, conserved quantities, and limiting behaviour. A recommended self-study method is to close the textbook and write the skeleton of a derivation in ten minutes, then compare with the worked solutions to fill missing steps, and finally change one parameter or condition and ask how the result shifts; being able to predict the direction of change is the mark of genuinely mastering a model rather than memorising an answer.

## 角動量與剛體轉動

角動量 $\vec L=\vec r\times\vec p$ 的變化率等於力矩，這條定理與牛頓第二定律平行，但參考點的選擇至關重要：對固定點或質心成立的形式最簡單，對任意加速點則需額外修正項。中心力下力矩為零，角動量守恆，軌道因此被限制在一個平面內，且面積速率恆定——這正是克卜勒第二定律的本質，它比橢圓軌道形狀更基本，因為任何中心力都滿足它。

The rate of change of angular momentum $\vec L=\vec r\times\vec p$ equals torque, a theorem parallel to Newton's second law, but the choice of reference point is crucial: the form is simplest about a fixed point or the centre of mass, while an arbitrary accelerating point requires extra correction terms. Under a central force the torque vanishes and angular momentum is conserved, confining the orbit to a plane with constant areal velocity — this is the essence of Kepler's second law, more fundamental than the elliptical orbit shape because every central force satisfies it.

$$ \frac{d\vec L}{dt}=\vec\tau,\qquad \frac{dA}{dt}=\frac{L}{2m}=\text{constant for central forces} $$

剛體繞固定軸轉動時，動能寫成 $\tfrac12 I\omega^2$，角動量寫成 $I\omega$，形式與平動的 $\tfrac12 mv^2$ 與 $mv$ 對應，但三維一般轉動中 $\vec L$ 與 $\vec\omega$ 不必平行，因為慣量是張量而非標量。自由剛體繞中間主軸的轉動不穩定，翻轉現象可由歐拉方程與守恆的能量、角動量共同解釋，這是張量本質最直觀的演示。

For a rigid body rotating about a fixed axis, kinetic energy takes the form $\tfrac12 I\omega^2$ and angular momentum $I\omega$, mirroring the translational $\tfrac12 mv^2$ and $mv$, but in general three-dimensional rotation $\vec L$ and $\vec\omega$ need not be parallel because inertia is a tensor rather than a scalar. Free rotation about the intermediate principal axis is unstable, and the resulting flipping can be explained jointly by Euler's equations and the conserved energy and angular momentum, the most intuitive demonstration of the tensor nature of inertia.

滾動而不滑動的條件 $v_{\rm cm}=R\omega$ 是約束而非定律，它把平動與轉動鎖在一起，使靜摩擦力可以做功分配卻不耗散機械能——接觸點瞬時靜止，摩擦力作用點無位移。理解這一點能化解常見困惑：摩擦力在此是能量在平動與轉動之間重新分配的媒介，而非能量損失的來源；一旦打滑，動摩擦才開始耗散。

The rolling-without-slipping condition $v_{\rm cm}=R\omega$ is a constraint rather than a law, locking translation and rotation together so that static friction can redistribute energy without dissipating mechanical energy, since the contact point is instantaneously at rest and the friction force acts through no displacement. Understanding this resolves a common confusion: friction here mediates the redistribution of energy between translation and rotation rather than causing its loss, and only once slipping begins does kinetic friction start to dissipate.

```mermaid
graph TD
    A[Rigid body] --> B[Centre-of-mass translation]
    A --> C[Rotation about centre of mass]
    B --> D[M a_cm equals external force]
    C --> E[Torque equals dL/dt]
    D --> F[Constraint: rolling or fixed axis]
    E --> F
    F --> G[Solve coupled equations]
```

## 萬有引力與軌道

牛頓引力定律 $F=Gm_1m_2/r^2$ 的平方反比形式不是任意選擇：它使均勻球殼對外部的作用等效於質心處的質點，也使束縛軌道成為不進動的閉合橢圓。貝特朗定理指出，只有平方反比力與胡克力能讓所有束縛軌道閉合；其他冪次的中心力會產生進動的玫瑰形軌跡，水星近日點的額外進動正是廣義相對論修正平方反比律的可觀測後果。

The inverse-square form of Newton's gravitation law $F=Gm_1m_2/r^2$ is no arbitrary choice: it makes a uniform spherical shell act externally like a point mass at its centre, and it makes bound orbits closed ellipses without precession. Bertrand's theorem states that only the inverse-square force and Hooke's force make all bound orbits closed; central forces of other powers produce precessing rosette trajectories, and the extra precession of Mercury's perihelion is precisely the observable consequence of general relativity correcting the inverse-square law.

$$ U(r)=-\frac{Gm_1m_2}{r},\qquad E=\frac12\mu\dot r^2+\frac{L^2}{2\mu r^2}-\frac{Gm_1m_2}{r} $$

軌道能量符號決定命運：$E<0$ 為束縛橢圓，$E=0$ 為拋物線逃逸，$E>0$ 為雙曲線散射。圓軌道速度 $v=\sqrt{GM/r}$ 與逃逸速度 $\sqrt{2GM/r}$ 只差 $\sqrt2$ 倍，這個簡潔關係源於動能與勢能大小之比；地球表面逃逸速度約每秒十一點二公里，而低軌道速度約每秒七點九公里，兩者都可由同一公式估算並互相校驗。

The sign of orbital energy decides fate: $E<0$ gives a bound ellipse, $E=0$ parabolic escape, and $E>0$ hyperbolic scattering. Circular-orbit speed $v=\sqrt{GM/r}$ and escape speed $\sqrt{2GM/r}$ differ only by a factor of $\sqrt2$, a clean relation rooted in the ratio of kinetic to potential energy magnitudes; escape speed at Earth's surface is about eleven point two kilometres per second while low-orbit speed is about seven point nine kilometres per second, and both follow from the same formula and cross-check each other.

潮汐力是引力梯度而非引力本身：月球對地球近端與遠端的拉力差把海洋拉成兩個隆起，因此每天有兩次漲潮。用微分語言說，潮汐加速度正比於 $GM R/d^3$，距離的三次方使月球雖質量遠小於太陽，潮汐效應卻更大，這是「對小量求導數」改變物理結論的經典例子。

Tidal force is the gradient of gravity rather than gravity itself: the difference between the Moon's pull on Earth's near and far sides stretches the oceans into two bulges, giving two high tides per day. In differential language the tidal acceleration scales as $GMR/d^3$, and the inverse cube of distance makes the Moon's tidal effect larger than the Sun's despite its far smaller mass — a classic example of differentiating a small quantity changing the physical conclusion.

## 振盪、阻尼與共振

線性回復力 $F=-kx$ 給出的簡諧運動是物理學中最重要的模型，因為任何穩定平衡點附近的勢能都可展開為二次項，微小振盪因此普遍近似簡諧。分子振動、電路振盪、晶格聲子與小角度單擺共享同一方程，差別只在參數的物理意義；掌握這一個方程，等於握住通往波動、量子諧振子與訊號處理的鑰匙。

The simple harmonic motion produced by a linear restoring force $F=-kx$ is the most important model in physics, because the potential energy near any stable equilibrium expands to a quadratic term, making small oscillations universally approximately harmonic. Molecular vibrations, circuit oscillations, lattice phonons, and the small-angle pendulum share the same equation, differing only in the physical meaning of the parameters; mastering this one equation is holding a key to waves, the quantum harmonic oscillator, and signal processing.

$$ m\ddot x+c\dot x+kx=F_0\cos\omega t,\qquad \omega_0=\sqrt{\frac{k}{m}},\qquad \zeta=\frac{c}{2\sqrt{km}} $$

加入阻尼後，系統依阻尼比分為欠阻尼、臨界阻尼與過阻尼：汽車避震與儀器指針設計追求接近臨界，以最快回到平衡而不振盪。加入周期驅動力後，穩態振幅在驅動頻率接近固有頻率時放大，品質因數 $Q$ 同時量度共振峰的尖銳程度與每周期能量損失比例；橋樑、建築與旋轉機械的設計核心，就是讓驅動頻率避開固有頻率或提高阻尼。

With damping added, the system divides by damping ratio into underdamped, critically damped, and overdamped regimes: car suspensions and instrument needles aim near critical damping to return to equilibrium fastest without oscillating. With a periodic driving force added, the steady-state amplitude grows as the drive frequency approaches the natural frequency, and the quality factor $Q$ measures both the sharpness of the resonance peak and the fractional energy loss per cycle; the core of bridge, building, and rotating-machinery design is keeping drive frequencies away from natural frequencies or raising the damping.

非線性使振盪豐富起來：單擺週期隨振幅增大，大振幅時波形不再是正弦；范德波爾振盪器能自發維持極限環，解釋心跳與電子振盪器的自持節奏。線性模型給出骨架，非線性修正決定真實系統偏離骨架的方式，榮譽課程要求能判斷何時線性近似足夠、何時必須面對非線性。

Nonlinearity enriches oscillation: the pendulum period grows with amplitude and the waveform ceases to be sinusoidal at large amplitude, while the van der Pol oscillator sustains a limit cycle spontaneously, explaining self-maintained rhythms from heartbeats to electronic oscillators. The linear model supplies the skeleton and nonlinear corrections determine how real systems depart from it, and an honors course requires judging when the linear approximation suffices and when nonlinearity must be faced.

```mermaid
xychart-beta
    title "Resonance amplitude versus drive frequency"
    x-axis "omega / omega0" [0.2, 0.5, 0.8, 1.0, 1.2, 1.5, 2.0]
    y-axis "Relative amplitude" 0 --> 5
    line [1.0, 1.3, 2.4, 4.8, 2.2, 1.1, 0.4]
```

## 五個 Deep Dives

### Deep Dive 1：微分方程的分類與解法地圖

力學方程大多是二階常微分方程，分類決定解法：常係數線性方程用特徵根，變係數或非線性方程則靠守恆量降階或數值積分。阻尼振盪的特徵根判別式直接給出三種阻尼 regime，這不是數學巧合，而是系統行為的完整分類。把新問題先歸入已知類別，再選工具，是避免盲目試算的關鍵習慣。

Most mechanics equations are second-order ordinary differential equations, and classification determines method: constant-coefficient linear equations yield to characteristic roots, while variable-coefficient or nonlinear ones rely on conserved quantities to reduce order or on numerical integration. The discriminant of the damped oscillator's characteristic roots directly gives the three damping regimes, which is no mathematical coincidence but a complete classification of system behaviour. Sorting a new problem into a known class before choosing tools is the key habit that avoids blind trial computation.

工程上同一方程出現在車輛懸吊、隔振台與地震反應譜中，參數意義改變而數學不變。能跨領域辨認同一方程，正是微積分力學訓練遷移能力的證明，也是榮譽課程與公式記憶型課程的分水嶺。

In engineering the same equation appears in vehicle suspensions, vibration-isolation tables, and seismic response spectra, with changed parameter meanings but unchanged mathematics. Recognising the same equation across domains is exactly the transferable skill that calculus-based mechanics trains, and the watershed between an honors course and a formula-memorisation course.

### Deep Dive 2：變分原理與拉格朗日表述

作用量 $S=\int L\,dt$ 取極值給出運動方程，這一表述把力學從「力推物體」改寫為「路徑在所有可能路徑中取駐值」。約束處理因此變得優雅：選廣義座標自動滿足約束，不必逐一求約束力，單擺、雙擺與機器人手臂都受益。拉格朗日 (1788) 的框架後來成為場論與量子力學路徑積分的共同語言。

Requiring the action $S=\int L\,dt$ to be stationary yields the equations of motion, rewriting mechanics from forces pushing objects to paths taking stationary values among all possible paths. Constraint handling becomes elegant as a result: choosing generalised coordinates satisfies constraints automatically without solving for each constraint force, benefiting the pendulum, double pendulum, and robot arms alike. The framework of Lagrange (1788) later became the common language of field theory and the quantum path integral.

$$ \frac{d}{dt}\frac{\partial L}{\partial \dot q}-\frac{\partial L}{\partial q}=0,\qquad L=T-U $$

需要注意駐值不必然是最小值，長時間軌跡的作用量可以是鞍點；「最小作用量」是歷史名稱而非嚴格陳述。這個細節提醒我們，物理口號必須回到數學定義檢驗，否則會在焦點與共軛點等情形得出錯誤結論。

Stationary need not mean minimal, and the action of a long-duration trajectory can be a saddle point; least action is a historical name rather than a rigorous statement. This detail reminds us that physical slogans must be checked against mathematical definitions, otherwise wrong conclusions follow in situations involving focal and conjugate points.

### Deep Dive 3：三維剛體與歐拉方程

三維剛體轉動由歐拉方程描述，角速度分量透過慣量差互相耦合，這解釋了自由翻轉、陀螺進動與章動。主軸座標使慣量張量對角化，是分析的起點；對稱陀螺的進動速率可由力矩與角動量幾何直接估計，地球自轉軸約二萬六千年的歲差正是日月力矩作用於赤道隆起的結果。

Three-dimensional rigid-body rotation is described by Euler's equations, in which angular-velocity components couple through inertia differences, explaining free flipping, gyroscopic precession, and nutation. Principal-axis coordinates diagonalise the inertia tensor and are the starting point of analysis; the precession rate of a symmetric top can be estimated directly from torque and angular-momentum geometry, and the roughly twenty-six-thousand-year precession of Earth's axis is precisely the result of lunar and solar torques acting on the equatorial bulge.

衛星姿態控制、自行車穩定性與手機陀螺儀都建立在這套理論上。設計者關心的不是單一時刻的角速度，而是角動量向量在慣性系與本體系中的相對運動，兩種視角的轉換正是歐拉方程的內容。

Satellite attitude control, bicycle stability, and phone gyroscopes all rest on this theory. Designers care not about angular velocity at a single instant but about the relative motion of the angular-momentum vector in inertial and body frames, and converting between those two viewpoints is exactly the content of Euler's equations.

### Deep Dive 4：中心力、散射與克卜勒問題

中心力問題是可積系統的典範：能量與角動量兩個守恆量把運動完全決定，軌道形狀由比奈方程直接給出。散射問題把同一框架反過來用，由偏轉角反推力律，盧瑟福由 $\alpha$ 粒子大角度散射推斷原子核存在，正是這一邏輯的歷史高峰。行星軌道與粒子散射共享數學，尺度相差二十個數量級。

The central-force problem is the exemplar of an integrable system: the two conserved quantities, energy and angular momentum, determine the motion completely, and the orbit shape follows directly from the Binet equation. Scattering problems run the same framework in reverse, inferring the force law from deflection angles, and Rutherford's deduction of the atomic nucleus from large-angle alpha-particle scattering is the historical peak of this logic. Planetary orbits and particle scattering share mathematics across twenty orders of magnitude in scale.

$$ \frac{d^2u}{d\theta^2}+u=-\frac{\mu F(1/u)}{L^2u^2},\qquad u=\frac1r $$

### Deep Dive 5：數值積分與辛方法

數值方法各有代價：歐拉法簡單但能量漂移嚴重，四階龍格—庫塔法精度高卻長期不保能量，韋爾萊與蛙跳等辛積分器每步精度較低，卻能讓能量誤差有界振盪而非單調漂移，適合行星軌道與分子動力學的長時間模擬。選擇積分器時要問的不只是局部誤差，而是守恆結構是否被尊重，這是計算物理的核心判斷。

Numerical methods each carry a cost: Euler's method is simple but drifts badly in energy, fourth-order Runge–Kutta is accurate yet fails to preserve energy over long runs, and symplectic integrators such as Verlet and leapfrog have lower per-step accuracy but keep energy error bounded and oscillating rather than drifting monotonically, suiting long simulations of planetary orbits and molecular dynamics. Choosing an integrator means asking not only about local error but whether conservation structure is respected, which is the core judgement of computational physics.

步長選擇同樣是物理判斷：步長必須解析最快時間尺度，否則振盪會被數值假象取代。自適應步長在近心點自動加密、在遠處放寬，把計算資源花在動力學最劇烈的地方，這與解析方法「讓對稱性做工」是同一智慧的計算版本。

Step-size choice is equally a physical judgement: the step must resolve the fastest time scale or oscillations are replaced by numerical artefacts. Adaptive stepping automatically refines near periapsis and relaxes far away, spending computation where the dynamics is most violent, which is the computational version of the analytic wisdom of letting symmetry do the work.

```mermaid
timeline
    title Mechanics milestones
    1687 : Newton Principia
    1788 : Lagrange analytical mechanics
    1835 : Hamilton formulation
    1918 : Noether theorem
    1963 : Lorenz chaos sensitivity
```

## 十道編號詳解

### 詳解 1：線性阻力與終端速度

質量 $m$ 的物體受重力與線性阻力 $-bv$，取向下為正得 $m\dot v=mg-bv$。分離變量積分，初速為零時解為 $v(t)=v_t(1-e^{-bt/m})$，其中終端速度 $v_t=mg/b$，時間常數 $\tau=m/b$ 決定趨近快慢；例如 $m=0.10\,\mathrm{kg}$、$b=0.05\,\mathrm{kg/s}$ 時 $v_t=19.6\,\mathrm{m/s}$、$\tau=2.0\,\mathrm{s}$，三個時間常數後速度達終端值的約百分之九十五。指數趨近而非有限時間到達，是線性微分方程的典型簽名。

A body of mass $m$ under gravity and linear drag $-bv$, taking downward as positive, obeys $m\dot v=mg-bv$. Separating variables and integrating with zero initial speed gives $v(t)=v_t(1-e^{-bt/m})$, where the terminal speed is $v_t=mg/b$ and the time constant $\tau=m/b$ sets the approach rate; for example with $m=0.10\,\mathrm{kg}$ and $b=0.05\,\mathrm{kg/s}$, $v_t=19.6\,\mathrm{m/s}$ and $\tau=2.0\,\mathrm{s}$, and after three time constants the speed reaches about ninety-five percent of terminal. Exponential approach rather than arrival in finite time is the typical signature of a linear differential equation.

### 詳解 2：變力做功與彈簧勢能

彈簧力 $F=-kx$ 隨位置變化，把質量由 $x=0$ 拉到 $x=A$，外力做功 $W=\int_0^A kx\,dx=\tfrac12 kA^2$，這正是彈簧勢能的增量。取 $k=200\,\mathrm{N/m}$、$A=0.10\,\mathrm{m}$，得 $W=1.0\,\mathrm{J}$；若改用恆力近似 $F_{\max}A=2.0\,\mathrm{J}$ 會高估一倍，因為力在全程平均只有最大值一半。積分圖形上是三角形面積，這個幾何圖像能快速檢查任何變力做功的數量級。

The spring force $F=-kx$ varies with position, and stretching from $x=0$ to $x=A$ requires external work $W=\int_0^A kx\,dx=\tfrac12 kA^2$, exactly the increase in spring potential energy. With $k=200\,\mathrm{N/m}$ and $A=0.10\,\mathrm{m}$ this gives $W=1.0\,\mathrm{J}$; a constant-force estimate $F_{\max}A=2.0\,\mathrm{J}$ would overestimate by a factor of two because the force averages only half its maximum over the stretch. Graphically the integral is a triangular area, a geometric picture that quickly checks the order of magnitude of any variable-force work calculation.

### 詳解 3：由勢能求力與平衡穩定性

給定一維勢能 $U(x)=ax^2-bx^4$（$a,b>0$），力為 $F=-dU/dx=-2ax+4bx^3$，平衡點在 $x=0$ 與 $x=\pm\sqrt{a/(2b)}$。二階導數 $U''=2a-12bx^2$ 在原點為正，故原點穩定；在另外兩點 $U''=2a-6a=-4a<0$，故不穩定。取 $a=8\,\mathrm{J/m^2}$、$b=2\,\mathrm{J/m^4}$，不穩定平衡在 $x=\pm1.41\,\mathrm{m}$，原點附近小振盪頻率由 $\omega=\sqrt{U''(0)/m}$ 給出，質量一公斤時約每秒四弧度。

Given the one-dimensional potential $U(x)=ax^2-bx^4$ with $a,b>0$, the force is $F=-dU/dx=-2ax+4bx^3$ and equilibria sit at $x=0$ and $x=\pm\sqrt{a/(2b)}$. The second derivative $U''=2a-12bx^2$ is positive at the origin, so the origin is stable, while at the other two points $U''=2a-6a=-4a<0$, so they are unstable. With $a=8\,\mathrm{J/m^2}$ and $b=2\,\mathrm{J/m^4}$ the unstable equilibria lie at $x=\pm1.41\,\mathrm{m}$, and the small-oscillation frequency near the origin is $\omega=\sqrt{U''(0)/m}$, about four radians per second for a one-kilogram mass.

### 詳解 4：衝量與變力碰撞

力隨時間以半正弦脈衝 $F(t)=F_0\sin(\pi t/T)$ 作用 $T=0.020\,\mathrm{s}$，$F_0=500\,\mathrm{N}$。衝量 $J=\int_0^T F\,dt=2F_0T/\pi\approx6.37\,\mathrm{N\,s}$，作用於兩公斤物體使速度改變約 $3.18\,\mathrm{m/s}$。平均力只有峰值的 $2/\pi\approx0.64$ 倍，這說明報告碰撞嚴重程度時，峰值力、平均力與衝量是三個不同量，混用會得出錯誤結論。

A force acts as a half-sine pulse $F(t)=F_0\sin(\pi t/T)$ for $T=0.020\,\mathrm{s}$ with $F_0=500\,\mathrm{N}$. The impulse is $J=\int_0^T F\,dt=2F_0T/\pi\approx6.37\,\mathrm{N\,s}$, changing the velocity of a two-kilogram body by about $3.18\,\mathrm{m/s}$. The average force is only $2/\pi\approx0.64$ of the peak, showing that peak force, average force, and impulse are three distinct quantities in reporting collision severity, and confusing them yields wrong conclusions.

### 詳解 5：圓盤轉動慣量積分

均勻圓盤質量 $M$、半徑 $R$，繞中心垂直軸的慣量用同心圓環微元：半徑 $r$、寬 $dr$ 的環質量 $dm=(2M/R^2)r\,dr$，貢獻 $dI=r^2dm$。積分得 $I=\int_0^R (2M/R^2)r^3dr=\tfrac12 MR^2$。與同質量同半徑的圓環 $I=MR^2$ 相比少一半，因為圓盤質量平均更靠近軸；這個比較檢查能立刻發現積分上下限或微元寫錯的情形。

For a uniform disc of mass $M$ and radius $R$, the inertia about a central perpendicular axis uses concentric ring elements: a ring of radius $r$ and width $dr$ has mass $dm=(2M/R^2)r\,dr$ and contributes $dI=r^2dm$. Integrating gives $I=\int_0^R(2M/R^2)r^3dr=\tfrac12 MR^2$. This is half the value $I=MR^2$ for a hoop of the same mass and radius, because the disc's mass lies on average closer to the axis; such a comparison check immediately exposes wrong integration limits or a miswritten element.

### 詳解 6：滾動下斜面的加速度

實心球沿傾角 $\theta$ 的斜面滾動而不滑動，方程為 $Mg\sin\theta-f=Ma$、$fR=I\alpha$ 與約束 $a=R\alpha$。球的 $I=\tfrac25 MR^2$，聯立得 $a=g\sin\theta/(1+I/MR^2)=\tfrac57 g\sin\theta$；取 $\theta=30^\circ$，$a\approx3.50\,\mathrm{m/s^2}$，小於滑動的 $4.90\,\mathrm{m/s^2}$，因為部分重力勢能轉入轉動動能。空心球慣量較大，加速度更小，伽利略斜面實驗的現代版本正是用這類差異分辨內部質量分布。

A solid sphere rolling without slipping down an incline of angle $\theta$ obeys $Mg\sin\theta-f=Ma$, $fR=I\alpha$, and the constraint $a=R\alpha$. With $I=\tfrac25 MR^2$ for the sphere, combining gives $a=g\sin\theta/(1+I/MR^2)=\tfrac57 g\sin\theta$; at $\theta=30^\circ$, $a\approx3.50\,\mathrm{m/s^2}$, less than the sliding value $4.90\,\mathrm{m/s^2}$ because part of the gravitational potential energy becomes rotational kinetic energy. A hollow sphere has larger inertia and smaller acceleration, and modern versions of Galileo's incline experiment use exactly such differences to distinguish internal mass distributions.

### 詳解 7：角動量守恆與花式滑冰

滑冰者收臂使轉動慣量由 $3.0\,\mathrm{kg\,m^2}$ 減至 $1.0\,\mathrm{kg\,m^2}$，初角速度每秒兩轉。外力矩近似為零，$I\omega$ 守恆，故末角速度增至每秒六轉；轉動動能由 $\tfrac12 I\omega^2$ 計算，增加為原來的三倍，多出的能量來自肌肉收臂做功。這個例子顯示角動量守恆與動能守恆是兩回事，內力做功可以在不改變角動量的同時改變能量。

A skater pulling in the arms reduces the moment of inertia from $3.0\,\mathrm{kg\,m^2}$ to $1.0\,\mathrm{kg\,m^2}$ starting at two revolutions per second. With external torque approximately zero, $I\omega$ is conserved, so the final angular speed rises to six revolutions per second; rotational kinetic energy $\tfrac12 I\omega^2$ triples, and the extra energy comes from muscular work in pulling the arms inward. This example shows that angular-momentum conservation and kinetic-energy conservation are separate matters, since internal forces can do work that changes energy without changing angular momentum.

### 詳解 8：有效勢與圓軌道穩定性

引力有效勢 $U_{\rm eff}=L^2/(2\mu r^2)-k/r$（$k=Gm_1m_2$）對 $r$ 求導並令其為零，得圓軌道半徑 $r_0=L^2/(\mu k)$。二階導數在該點為正，圓軌道對徑向擾動穩定，小擾動以徑向振盪回應，其頻率等於軌道頻率，這正是橢圓軌道閉合的原因。若 $L$ 增大一倍，$r_0$ 增至四倍，顯示角動量對軌道尺度的強控制力，衛星變軌設計必須同時管理能量與角動量。

Differentiating the gravitational effective potential $U_{\rm eff}=L^2/(2\mu r^2)-k/r$, with $k=Gm_1m_2$, and setting the derivative to zero gives the circular-orbit radius $r_0=L^2/(\mu k)$. The second derivative there is positive, so the circular orbit is stable against radial perturbations, responding with radial oscillation whose frequency equals the orbital frequency, which is exactly why elliptical orbits close. Doubling $L$ quadruples $r_0$, showing the strong control angular momentum exerts over orbit scale, and satellite manoeuvre design must manage energy and angular momentum together.

### 詳解 9：阻尼振盪與品質因數

質量 $0.50\,\mathrm{kg}$、勁度 $200\,\mathrm{N/m}$ 的振盪器固有角頻率 $\omega_0=\sqrt{200/0.5}=20\,\mathrm{rad/s}$。阻尼係數 $c=0.40\,\mathrm{kg/s}$ 時阻尼比 $\zeta=c/(2\sqrt{km})=0.02$，屬輕阻尼，品質因數 $Q=1/(2\zeta)=25$，振幅衰減時間常數 $2m/c=2.5\,\mathrm{s}$，約八個周期後振幅降至約三分之一。共振驅動時穩態振幅約為靜態位移的 $Q$ 倍，設計隔振系統時必須避開這一放大區。

An oscillator with mass $0.50\,\mathrm{kg}$ and stiffness $200\,\mathrm{N/m}$ has natural angular frequency $\omega_0=\sqrt{200/0.5}=20\,\mathrm{rad/s}$. With damping coefficient $c=0.40\,\mathrm{kg/s}$ the damping ratio is $\zeta=c/(2\sqrt{km})=0.02$, lightly damped, giving quality factor $Q=1/(2\zeta)=25$ and amplitude decay time constant $2m/c=2.5\,\mathrm{s}$, so after about eight cycles the amplitude falls to roughly one third. Under resonant driving the steady amplitude is about $Q$ times the static displacement, an amplification zone that vibration-isolation design must avoid.

### 詳解 10：維里定理與衛星能量

圓軌道衛星滿足 $mv^2/r=GMm/r^2$，故動能 $T=GMm/(2r)$，勢能 $U=-GMm/r$，總能量 $E=-GMm/(2r)$，恰好 $2T=-U$，與維里定理一致。由此得到反直覺結論：衛星受大氣阻力損失能量後，$E$ 更負、$r$ 更小，速度反而增大。理解這條關係能解釋為何低軌道衛星在墜落前加速，也顯示能量帳本比直覺更可靠。

A satellite in circular orbit satisfies $mv^2/r=GMm/r^2$, so its kinetic energy is $T=GMm/(2r)$, potential energy $U=-GMm/r$, and total energy $E=-GMm/(2r)$, exactly satisfying $2T=-U$ as the virial theorem requires. A counterintuitive conclusion follows: after atmospheric drag removes energy, $E$ becomes more negative and $r$ smaller, so the speed actually increases. Understanding this relation explains why low-orbit satellites speed up before falling, and shows the energy ledger to be more reliable than intuition.

```mermaid
flowchart TD
    A[Read problem] --> B[Choose system and coordinates]
    B --> C{Which conservation law applies}
    C -->|Energy| D[Work integral and potential]
    C -->|Momentum| E[Impulse and centre of mass]
    C -->|Angular momentum| F[Torque about fixed point or CM]
    D --> G[Solve and check limits]
    E --> G
    F --> G
    G --> H[Units and magnitude sanity check]
```

## 總結與自學路線

把本課程壓縮成一條路線：向量與座標提供語言，牛頓定律與微分方程提供生成規則，功與勢能提供標量帳本，動量與角動量提供對稱性約束，剛體與引力是這些工具的綜合應用，振盪則是通往波動與量子物理的橋。每一章都應能回答三個問題——方程從哪來、哪個量守恆、極限情形是否合理——能回答者便已具備進入分析力學與電動力學的基礎。

Compressing this course into one route: vectors and coordinates supply the language, Newton's laws and differential equations supply the generating rule, work and potential energy supply the scalar ledger, momentum and angular momentum supply symmetry constraints, rigid bodies and gravitation are integrated applications of these tools, and oscillation is the bridge toward waves and quantum physics. For every chapter one should be able to answer three questions — where does the equation come from, which quantity is conserved, and are the limiting cases sensible — and whoever can answer them is ready for analytical mechanics and electrodynamics.

建議的練習節奏是每週完成一組推導型題目與一組數值估算，前者訓練結構、後者訓練數量級感；同時用數值積分重現一個解析結果，例如單擺大角度週期或阻尼共振曲線，親手驗證兩條路線一致。榮譽課程的真正產出不是分數，而是面對陌生系統時能自己寫下方程、預測行為並檢查答案的獨立能力。

A recommended practice rhythm is one set of derivation problems and one set of numerical estimates each week, the former training structure and the latter training order-of-magnitude sense, together with reproducing one analytic result by numerical integration, such as the large-angle pendulum period or a damped resonance curve, to verify personally that the two routes agree. The real output of an honors course is not a grade but the independent ability, faced with an unfamiliar system, to write down its equations, predict its behaviour, and check the answer.

## References

- Newton, Isaac (1687). *Philosophiæ Naturalis Principia Mathematica*. London: Royal Society.
- Lagrange, Joseph-Louis (1788). *Mécanique analytique*. Paris: Desaint.
- Hamilton, William Rowan (1835). On a general method in dynamics. *Philosophical Transactions of the Royal Society of London*, 125, 95–144.
- Noether, Emmy (1918). Invariante Variationsprobleme. *Nachrichten von der Gesellschaft der Wissenschaften zu Göttingen*, 235–257.
- Goldstein, Herbert, Poole, Charles, & Safko, John (2002). *Classical Mechanics* (3rd ed.). Addison-Wesley.
- Taylor, John R. (2005). *Classical Mechanics*. University Science Books.
- Marion, Jerry B., & Thornton, Stephen T. (2004). *Classical Dynamics of Particles and Systems* (5th ed.). Brooks/Cole.
- Kleppner, Daniel, & Kolenkow, Robert (2014). *An Introduction to Mechanics* (2nd ed.). Cambridge University Press.
