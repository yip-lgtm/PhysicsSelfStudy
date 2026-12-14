# PHYS 1111 — General Physics I (Mechanics)

> Phase 1 BSc Foundation | Classical mechanics, calculus-based | 雙語深度自學檔案

## 課程定位與學習方法

本課程以微積分語言重建日常尺度的力學：先描述運動，再追問運動改變的原因，繼而用能量、動量與角動量等守恆量繞過逐瞬間的受力細節，最後把同一套思想延伸到轉動、萬有引力、振盪與流體。學習目標不是背誦公式清單，而是能在陌生情境中選定系統、坐標與近似，寫出可檢驗的方程，估算數量級，並判斷答案是否符合物理直覺與極限情況。

This course rebuilds mechanics at everyday scales in the language of calculus: first describe motion, then ask why motion changes, then use conserved quantities such as energy, momentum and angular momentum to bypass moment-by-moment force details, and finally extend the same ideas to rotation, gravitation, oscillations and fluids. The goal is not to memorise a list of formulae, but to choose a system, coordinates and approximations in an unfamiliar situation, write testable equations, estimate orders of magnitude, and check whether an answer matches physical intuition and limiting cases.

力學的適用範圍需要一開始就講清楚。當速度遠低於光速、物體尺度遠大於原子尺度、引力場不太強時，牛頓力學極為準確；接近光速要用狹義相對論，原子尺度要用量子力學，強引力要用廣義相對論。知道邊界並不削弱牛頓力學，反而使我們明白每個模型都是有條件的近似，工程與天文計算至今仍大量依賴它，正因為它在適用範圍內簡單、透明且可微分。

The domain of mechanics must be stated at the outset. When speeds are far below the speed of light, sizes far above atomic scales, and gravitational fields not too strong, Newtonian mechanics is extremely accurate; near light speed one needs special relativity, at atomic scales quantum mechanics, and in strong gravity general relativity. Knowing the boundary does not weaken Newtonian mechanics; it clarifies that every model is a conditional approximation, and engineering and astronomy still rely on it heavily because within its domain it is simple, transparent and differentiable.

本檔案保留原稿的正確主線——運動學、牛頓定律、功與能量、動量與碰撞、轉動與振盪——並補上原稿提及卻未展開的萬有引力與流體基礎，同時移除與力學主線無關的量子與電磁公式，避免初學者把不同理論層次混為一談。每節先給中文論述，緊接完整英文翻譯；方程、表格與圖表不重複翻譯，但正文會解釋其意義與使用條件。

This file preserves the correct main line of the source draft — kinematics, Newton's laws, work and energy, momentum and collisions, rotation and oscillation — and adds the gravitation and fluid basics that the draft mentioned but did not develop, while removing quantum and electromagnetic formulae unrelated to the mechanics core so that beginners do not conflate different theoretical levels. Each section gives the Chinese discussion first, immediately followed by a full English translation; equations, tables and diagrams are not translated twice, but the body text explains their meaning and conditions of use.

## 雙語關鍵概念表 Bilingual Key Concepts

| 中文概念 | English concept | 定義或方程 Definition / equation | 使用提醒 Caution |
|---|---|---|---|
| 位移 | displacement | $\Delta \vec r=\vec r_f-\vec r_i$ | 向量，不等於路程 |
| 速度 | velocity | $\vec v=d\vec r/dt$ | 方向與大小同等重要 |
| 加速度 | acceleration | $\vec a=d\vec v/dt$ | 轉彎亦是加速 |
| 拋體運動 | projectile motion | $a_x=0,\ a_y=-g$（忽略空氣阻力） | 水平與鉛直獨立 |
| 相對運動 | relative motion | $\vec v_{A/C}=\vec v_{A/B}+\vec v_{B/C}$ | 須標明參考系 |
| 慣性參考系 | inertial frame | 牛頓第一定律成立的參考系 | 地面只是近似慣性系 |
| 力 | force | 推、拉或場的相互作用 | 不是物體「擁有」的性質 |
| 牛頓第二定律 | Newton's second law | $\sum\vec F=m\vec a$ | 左邊是合外力 |
| 牛頓第三定律 | Newton's third law | $\vec F_{AB}=-\vec F_{BA}$ | 作用與反作用在不同物體 |
| 重量 | weight | $W=mg$ | 隨地點改變，質量不隨之改變 |
| 正向力 | normal force | 垂直於接觸面的約束力 | 不必然等於 $mg$ |
| 靜摩擦 | static friction | $f_s\le\mu_s N$ | 大小由需要決定，上限才固定 |
| 動摩擦 | kinetic friction | $f_k\approx\mu_k N$ | 方向反對相對滑動 |
| 張力 | tension | 繩沿其方向的拉力 | 理想輕繩兩端張力相同 |
| 向心加速度 | centripetal acceleration | $a_c=v^2/r$，指向圓心 | 不是額外一種力 |
| 功 | work | $W=\int\vec F\cdot d\vec r$ | 只有沿位移分量做功 |
| 動能 | kinetic energy | $K=\tfrac12 mv^2$ | 標量，永不為負 |
| 勢能 | potential energy | $U_g=mgy,\ U_s=\tfrac12 kx^2$ | 零點可任意選，差值才有意義 |
| 保守力 | conservative force | 做功與路徑無關 | 摩擦力是非保守力 |
| 功率 | power | $P=dW/dt=\vec F\cdot\vec v$ | 能量傳遞的速率 |
| 動量 | momentum | $\vec p=m\vec v$ | 向量，守恆須看外力衝量 |
| 衝量 | impulse | $\vec J=\int\vec F\,dt=\Delta\vec p$ | 碰撞中常用 |
| 質心 | centre of mass | $\vec R_{CM}=\sum m_i\vec r_i/M$ | 系統如質點般受合外力 |
| 恢復係數 | coefficient of restitution | $e=$ 分離速率／接近速率 | $e=1$ 彈性，$e=0$ 完全非彈性 |
| 角速度 | angular velocity | $\omega=d\theta/dt$ | 弧度是無量綱單位 |
| 力矩 | torque | $\vec\tau=\vec r\times\vec F$ | 力臂決定轉動效果 |
| 轉動慣量 | moment of inertia | $I=\int r^2\,dm$ | 依轉軸而定 |
| 角動量 | angular momentum | $\vec L=\vec r\times\vec p$；剛體 $L=I\omega$ | 合外力矩為零時守恆 |
| 滾動不滑動 | rolling without slipping | $v_{CM}=R\omega$ | 接觸點瞬時速度為零 |
| 萬有引力 | universal gravitation | $F=Gm_1m_2/r^2$ | 平方反比，沿連心線 |
| 簡諧運動 | simple harmonic motion | $\ddot x+\omega^2x=0$ | 回復力正比於位移 |
| 阻尼與共振 | damping and resonance | 驅動頻率近固有頻率時振幅大 | 阻尼限制共振峰值 |
| 壓力 | pressure | $p=F/A$ | 流體中各向同性（靜止時） |
| 連續性方程 | continuity equation | $A_1v_1=A_2v_2$（不可壓縮） | 質量守恆的結果 |
| 伯努利方程 | Bernoulli equation | $p+\tfrac12\rho v^2+\rho gy=$ 常數 | 沿流線、定常、無黏性近似 |
| 浮力 | buoyant force | $F_B=\rho_{fluid}Vg$ | 等於排開流體重量 |

## 核心方程總覽

下表式方程不是要孤立背誦，而是要連同條件一起記：等加速度公式只適用於加速度恒定；機械能守恆只在非保守力不做功時成立；動量守恆要求合外力衝量可忽略；角動量守恆要求合外力矩為零。把條件寫在公式旁邊，是避免在考試與真實問題中誤用模型的關鍵習慣，也是本課程反覆訓練的判斷力。

The equations below should not be memorised in isolation but together with their conditions: constant-acceleration formulae apply only when acceleration is constant; mechanical energy is conserved only when non-conservative forces do no work; momentum conservation requires negligible net external impulse; angular momentum conservation requires zero net external torque. Writing the condition beside the formula is the key habit that prevents misuse of models in examinations and real problems, and it is the judgement this course trains repeatedly.

$$\vec v=\frac{d\vec r}{dt},\qquad \vec a=\frac{d\vec v}{dt}=\frac{d^2\vec r}{dt^2}$$

$$\sum\vec F=m\vec a=\frac{d\vec p}{dt},\qquad W=\int\vec F\cdot d\vec r=\Delta K$$

$$K_i+U_i+W_{nc}=K_f+U_f,\qquad \sum\vec\tau_{ext}=\frac{d\vec L}{dt}$$

$$F_g=\frac{Gm_1m_2}{r^2},\qquad T_{SHM}=2\pi\sqrt{\frac{m}{k}},\qquad p+\frac12\rho v^2+\rho gy=\text{constant along a streamline}$$

```mermaid
mindmap
  root((Mechanics 力學))
    Kinematics 運動學
      Position velocity acceleration
      Projectile and circular motion
    Dynamics 動力學
      Newton laws
      Friction tension normal force
    Conservation 守恆
      Energy
      Momentum
      Angular momentum
    Extended bodies 延伸體
      Rotation and rolling
      Gravitation and orbits
      Oscillations
      Fluids
```


## 五個核心心智模型 Five Mental Models

### 心智模型一：先選系統，再談力

第一個心智模型是「系統邊界先行」：在寫任何方程之前，先決定研究哪個物體或哪一組物體，哪些相互作用跨越邊界成為外力，哪些只是系統內部的作用與反作用。自由體圖的價值正在於此——它迫使我們逐一列出重力、正向力、摩擦、張力與外加推力，並標明方向，而不是憑直覺猜加速度。許多錯誤並非代數錯誤，而是把內力當外力、漏掉約束力，或把作用與反作用畫在同一物體上互相抵消。

The first mental model is "system boundary first": before writing any equation, decide which object or group of objects is under study, which interactions cross the boundary as external forces, and which are merely internal action–reaction pairs. This is the value of the free-body diagram — it forces us to list gravity, normal force, friction, tension and applied pushes one by one with directions, rather than guessing acceleration by intuition. Many errors are not algebraic but come from treating internal forces as external, omitting constraint forces, or drawing action and reaction on the same body so that they cancel.

選系統還決定守恆律是否可用：若把碰撞的兩輛車看成一個系統，碰撞內力再大也不改變總動量（忽略地面摩擦衝量時）；若只看一輛車，動量當然改變。系統選得巧，方程就短；選得笨，方程就長而易錯。因此解題的第一句話應是「取……為系統」，第二句才是方程，這是力學寫作與工程分析共同的紀律。

Choosing the system also decides whether a conservation law is available: if two colliding cars are taken as one system, however large the internal collision forces, total momentum is unchanged when ground-friction impulse is neglected; if only one car is considered, its momentum obviously changes. A clever system choice makes equations short; a clumsy one makes them long and error-prone. Hence the first sentence of a solution should be "take … as the system" and only the second should be an equation — a discipline shared by mechanics writing and engineering analysis.

### 心智模型二：加速度是合力的影子

第二個心智模型把加速度看成合外力的影子：$\sum\vec F=m\vec a$ 不是「力等於質量乘加速度」的口號，而是說加速度的方向與大小完全由合外力決定，質量則量度改變運動狀態的難易。物體可以高速運動卻不受合力（勻速直線），也可以瞬時靜止卻有加速度（拋體最高點仍受重力）；速度告訴我們「正在去哪裡」，加速度告訴我們「速度正在如何改變」，兩者不可混淆。

The second mental model treats acceleration as the shadow of net force: $\sum\vec F=m\vec a$ is not the slogan "force equals mass times acceleration" but the statement that the direction and magnitude of acceleration are entirely determined by net external force, while mass measures resistance to change of motion. A body can move fast with no net force (uniform straight motion) or be instantaneously at rest yet accelerating (a projectile at its peak still feels gravity); velocity tells us "where it is heading", acceleration tells us "how velocity is changing", and the two must not be confused.

這個模型也解釋了約束力的被動性質：桌面提供的正向力、繩提供的張力、地面提供的靜摩擦，通常不是預先給定的數值，而是「需要多少就提供多少」，直到材料或摩擦上限被突破。把約束力當成未知量、把運動條件（如不滑動、不離地、沿斜面運動）當成方程，正是處理斜面、滑輪與圓周運動的統一方法。

This model also explains the passive nature of constraint forces: the normal force from a table, tension from a rope and static friction from the ground are usually not preset values but "as much as needed", until material or friction limits are exceeded. Treating constraint forces as unknowns and motion conditions — no slipping, no lifting off, motion along an incline — as equations is the unified method for inclines, pulleys and circular motion.

### 心智模型三：守恆量是繞過細節的橋

第三個心智模型是守恆量作為橋樑：當我們只關心初態與末態、不關心過程中每一瞬間的力時，能量、動量與角動量可以跨過複雜的中間過程。滑梯的末速不必積分每一段正向力，用能量即可；碰撞後的速度不必知道碰撞力隨時間如何變化，用動量即可；花式滑冰者收臂加速旋轉不必追蹤肌肉細節，用角動量即可。守恆律的力量來自對稱性與條件判斷，而非計算技巧。

The third mental model is conserved quantities as bridges: when we care only about initial and final states and not about the force at every instant in between, energy, momentum and angular momentum can cross a complicated intermediate process. The final speed on a slide needs no integration of normal force segment by segment — energy suffices; post-collision velocity needs no knowledge of how collision force varies with time — momentum suffices; a figure skater spinning faster by pulling in the arms needs no tracking of muscle details — angular momentum suffices. The power of conservation laws comes from symmetry and judgement of conditions, not from calculational tricks.

但橋有承載條件：機械能守恆怕摩擦做功，動量守恆怕外力衝量，角動量守恆怕外力矩。使用前先檢查條件、使用後用極限情況驗算（例如質量比趨向零或無窮時結果是否合理），是把守恆律用得可靠而非碰運氣的方法。進階課程會顯示，能量、動量、角動量守恆分別對應時間平移、空間平移與旋轉對稱性，這是諾特定理的要旨。

But bridges have load conditions: mechanical energy conservation is threatened by friction work, momentum conservation by external impulse, and angular momentum conservation by external torque. Checking conditions before use and verifying with limiting cases afterwards — for example whether the result is sensible as a mass ratio tends to zero or infinity — is how conservation laws are used reliably rather than by luck. Advanced courses show that conservation of energy, momentum and angular momentum correspond respectively to time-translation, space-translation and rotational symmetry, the essence of Noether's theorem.

### 心智模型四：轉動是平移的對偶

第四個心智模型把轉動看成平移的對偶：角度對應位移、角速度對應速度、角加速度對應加速度、力矩對應力、轉動慣量對應質量、角動量對應動量。對偶不是比喻而是結構相同的方程組，因此平移的直覺可以遷移：力矩大則角加速度大，轉動慣量大則難以改變轉速，合外力矩為零則角動量守恆。差別在於轉動慣量依軸與質量分佈而定，同一物體繞不同軸的「轉動質量」可以相差很大。

The fourth mental model treats rotation as the dual of translation: angle corresponds to displacement, angular velocity to velocity, angular acceleration to acceleration, torque to force, moment of inertia to mass, and angular momentum to momentum. The duality is not a metaphor but structurally identical equations, so translational intuition transfers: larger torque gives larger angular acceleration, larger moment of inertia makes spin harder to change, and zero net external torque conserves angular momentum. The difference is that moment of inertia depends on the axis and mass distribution, so the "rotational mass" of the same body about different axes can differ greatly.

對偶模型最容易出錯之處是把向心力當成新增的力。實際上向心加速度只是加速度的徑向分量，必須由真實的力——重力、張力、摩擦或正向力——來提供；自由體圖上若同時畫張力與向心力，就是重複計算。同理，切向加速度由切向合力提供，兩分量各自服從牛頓第二定律。

The most common error with the duality model is treating centripetal force as an additional force. In fact centripetal acceleration is merely the radial component of acceleration and must be supplied by real forces — gravity, tension, friction or normal force; drawing both tension and centripetal force on a free-body diagram is double counting. Likewise tangential acceleration is supplied by the tangential net force, each component obeying Newton's second law separately.

### 心智模型五：振盪是平衡附近的普適語言

第五個心智模型是：任何穩定平衡附近的小擾動，幾乎都會表現為簡諧振盪。原因是勢能在極小值附近可近似為拋物線，回復力近似正比於位移，方程化為 $\ddot x+\omega^2x=0$。彈簧、單擺小角度、分子振動、電路與橋樑的微振動，表面上毫無關係，數學上卻是同一個方程；學會一個，就獲得閱讀許多系統的鑰匙。

The fifth mental model is that small disturbances near any stable equilibrium almost always behave as simple harmonic oscillation. The reason is that potential energy near a minimum can be approximated by a parabola, the restoring force is approximately proportional to displacement, and the equation becomes $\ddot x+\omega^2x=0$. Springs, small-angle pendulums, molecular vibrations, circuits and small bridge vibrations look unrelated but are mathematically the same equation; learning one gives a key to reading many systems.

這個模型同時提醒我們注意近似的失效：擺角變大時周期變長，彈簧拉伸過度時不再服從胡克定律，阻尼與驅動加入後振幅與相位變得關鍵，共振更可能造成結構損壞。理解「線性近似何時足夠、何時必須放棄」，是從本科力學走向非線性動力學與工程設計的門檻。

This model also warns us about failure of the approximation: as pendulum angle grows the period lengthens, an overstretched spring no longer obeys Hooke's law, and once damping and driving enter, amplitude and phase become crucial, with resonance potentially damaging structures. Understanding when the linear approximation suffices and when it must be abandoned is the threshold from undergraduate mechanics to nonlinear dynamics and engineering design.

```mermaid
flowchart TD
    A[Choose system 選系統] --> B[Free-body diagram 自由體圖]
    B --> C{Which bridge? 用哪條橋}
    C -->|Forces known| D[Newton second law]
    C -->|Initial and final states| E[Energy or momentum]
    C -->|Rotation about axis| F[Torque and angular momentum]
    D --> G[Check limits and units 驗算]
    E --> G
    F --> G
```


## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：牛頓的力，還是拉格朗日的能量？

牛頓表述的最強論證是直觀與局部性：力是可測量的推拉，自由體圖把因果關係畫在眼前，工程師設計橋樑、煞車與機械時需要知道每個接觸面的力，牛頓語言直接給出這些量。對初學者而言，「合力造成加速度」也最容易與日常經驗連接，並能處理摩擦等非保守力而不必先建立勢能概念。

The strongest argument for the Newtonian formulation is intuitiveness and locality: forces are measurable pushes and pulls, the free-body diagram puts causality before the eyes, and engineers designing bridges, brakes and machines need the force at each contact surface, which Newtonian language gives directly. For beginners, "net force causes acceleration" also connects most easily with everyday experience and handles non-conservative forces such as friction without first building the concept of potential energy.

拉格朗日表述的最強論證是整體性與約束處理：只需寫出動能減勢能的拉格朗日量，選廣義坐標自動滿足約束，不必逐一求正向力與張力；系統越複雜、約束越多，優勢越大，而且它自然通向哈密頓力學、量子力學與場論。兩者在本課程範圍內預測相同，分歧不在對錯，而在「什麼是最基本的說明單位」——力，還是作用量與能量結構；成熟的物理學者兩種語言都流利，並按問題選工具。

The strongest argument for the Lagrangian formulation is globality and constraint handling: write the Lagrangian as kinetic minus potential energy, choose generalised coordinates that automatically satisfy constraints, and there is no need to solve for each normal force and tension; the more complex the system and constraints, the greater the advantage, and it leads naturally to Hamiltonian mechanics, quantum mechanics and field theory. Within this course the two predict identically; the disagreement is not about correctness but about what the fundamental explanatory unit is — force, or action and energy structure; mature physicists are fluent in both languages and choose tools by problem.

### 根本分歧二：慣性力是真力，還是坐標假象？

主張慣性力「真實」的最強論證來自感受與工程實用：加速車廂中乘客被壓向椅背，旋轉木馬上的人感到向外甩，離心機確實能分離血液成分；在非慣性系中引入慣性力後，牛頓第二定律的形式得以保留，計算簡便，工程師每天這樣設計旋轉機械。若一個量能預測形變與壓力，稱它「不存在」似乎只是哲學潔癖。

The strongest argument that inertial forces are "real" comes from sensation and engineering utility: passengers in an accelerating carriage are pressed into their seats, riders on a carousel feel flung outward, and a centrifuge genuinely separates blood components; introducing inertial forces in a non-inertial frame preserves the form of Newton's second law, simplifies calculation, and engineers design rotating machinery this way daily. If a quantity predicts deformation and pressure, calling it "non-existent" seems like philosophical pedantry.

主張慣性力是假象的最強論證是它沒有施力物體、沒有反作用力，且只要換到慣性系便完全消失；真正的力來自相互作用，慣性力來自觀察者自身的加速。廣義相對論更進一步指出，引力與慣性力在局部不可區分，這使分歧升級：牛頓框架中「真力／假力」的界線，在愛因斯坦框架中被幾何取代。本課程的實用立場是：先在慣性系理解，再把非慣性系當作有意識的計算工具，並永遠標明所用參考系。

The strongest argument that inertial forces are fictitious is that they have no agent body, no reaction force, and vanish entirely on changing to an inertial frame; real forces come from interactions, inertial forces from the observer's own acceleration. General relativity goes further, noting that gravity and inertial forces are locally indistinguishable, which escalates the disagreement: the "real versus fictitious" boundary in Newton's framework is replaced by geometry in Einstein's. The practical stance of this course is to understand first in inertial frames, then use non-inertial frames as a conscious calculational tool, always stating the frame in use.

### 根本分歧三：力學決定論，還是混沌不可預測？

決定論的最強論證是方程本身：給定初始位置與速度，牛頓方程原則上唯一決定未來，行星軌道與日食預測的驚人成功正是明證。拉普拉斯的智者若知道宇宙每一粒子的狀態，便能算出過去與未來；在此圖景中，隨機性只是無知，概率只是計算捷徑，力學是完全可預測的科學典範。

The strongest argument for determinism is the equations themselves: given initial positions and velocities, Newton's equations in principle uniquely determine the future, and the astonishing success of planetary orbits and eclipse prediction is the evidence. Laplace's intelligence, knowing the state of every particle in the universe, could compute past and future; in this picture randomness is merely ignorance, probability merely a calculational shortcut, and mechanics is the paradigm of a fully predictable science.

混沌一方最強的論證是：決定論不等於可預測性。三體問題、雙擺與天氣系統對初始條件極端敏感，誤差指數放大，有限精度的測量在有限時間後便失去預測力，儘管方程完全確定。龐加萊在十九世紀末已揭示三體問題的複雜性，洛倫茲的蝴蝶效應則使它成為氣象學常識。兩說其實相容：世界可以是決定的，卻對有限觀察者不可長期預測；分歧的真正教訓是區分「定律確定」與「知識可行」。

The strongest argument on the chaos side is that determinism does not equal predictability. The three-body problem, double pendulum and weather systems are extremely sensitive to initial conditions, errors amplify exponentially, and finite-precision measurement loses predictive power after finite time, even though the equations are fully deterministic. Poincaré revealed the complexity of the three-body problem in the late nineteenth century, and Lorenz's butterfly effect made it common knowledge in meteorology. The two views are in fact compatible: the world may be deterministic yet not long-term predictable for finite observers; the real lesson of the disagreement is to distinguish "laws are definite" from "knowledge is feasible".

```mermaid
sequenceDiagram
    participant N as Newtonian view
    participant L as Lagrangian view
    participant S as Student
    S->>N: Draw free-body diagram
    N-->>S: Forces and acceleration
    S->>L: Write T minus U
    L-->>S: Equations without constraint forces
    S->>S: Same prediction, choose by problem
```

## 十個深度問題 Ten Deep Questions

1. **拋體射程**：為何忽略空氣阻力時射程 $R=v_0^2\sin2\theta/g$，且 $45^\circ$ 最大？有阻力時最佳角度為何小於 $45^\circ$？ **Projectile range**: why is $R=v_0^2\sin2\theta/g$ with maximum at $45^\circ$ without air resistance, and why is the optimal angle smaller with drag?
2. **靜摩擦不等式**：為何 $f_s\le\mu_s N$ 而非等式？靜摩擦方向如何判斷？ **Static friction inequality**: why $f_s\le\mu_s N$ rather than an equality, and how is its direction determined?
3. **質心系**：為何質心參考系能簡化兩體問題？約化質量從何而來？ **Centre-of-mass frame**: why does it simplify two-body problems, and where does reduced mass come from?
4. **轉動慣量**：由 $I=\int r^2dm$ 推導均勻圓盤與細棒的 $I$，並解釋平行軸定理。 **Moment of inertia**: derive $I$ for a uniform disc and rod from $I=\int r^2dm$ and explain the parallel-axis theorem.
5. **單擺周期**：為何小角度時 $T=2\pi\sqrt{L/g}$ 與質量、振幅無關？大角度時如何修正？ **Pendulum period**: why is $T=2\pi\sqrt{L/g}$ independent of mass and amplitude at small angles, and how is it corrected at large angles?
6. **波速**：弦上波速 $v=\sqrt{T/\mu}$ 與聲速 $v=\sqrt{B/\rho}$ 有何共同結構？ **Wave speed**: what common structure do string wave speed $v=\sqrt{T/\mu}$ and sound speed $v=\sqrt{B/\rho}$ share?
7. **圓周運動**：汽車轉彎、衛星繞行、電子在磁場中偏轉，三者的向心加速度分別由什麼力提供？ **Circular motion**: for a turning car, an orbiting satellite and an electron deflecting in a magnetic field, what force supplies centripetal acceleration in each case?
8. **功與路徑**：為何重力做功只看高度差，摩擦做功卻看路徑長度？ **Work and path**: why does gravity work depend only on height difference while friction work depends on path length?
9. **角動量**：為何行星近日點速率最大？開普勒第二定律與角動量守恆如何等價？ **Angular momentum**: why is a planet fastest at perihelion, and how is Kepler's second law equivalent to angular momentum conservation?
10. **流體**：為何水管變窄處流速增大、壓力減小？伯努利方程的條件若被違反會出現什麼錯誤結論？ **Fluids**: why does flow speed up and pressure drop where a pipe narrows, and what false conclusions follow if Bernoulli conditions are violated?

上述十問不是背誦清單，而是自我診斷工具：每問都要求同時給出方程、條件與直覺解釋。若只能寫公式而說不出條件，或只能講直覺而推不出數量關係，都表示理解尚未閉合。建議學習者先合上檔案口頭回答，再對照後文的深入探討與詳解，記錄自己在哪一步卡住——卡住的位置通常正是概念邊界所在。

The ten questions above are not a memorisation list but a self-diagnostic tool: each demands an equation, its conditions and an intuitive explanation together. If one can write the formula but not state conditions, or give intuition but not derive the quantitative relation, understanding is not yet closed. Learners should first answer aloud with the file closed, then compare with the deep dives and worked solutions below, noting where they got stuck — the sticking point is usually exactly where a conceptual boundary lies.


## Deep Dive 1：運動學——用微積分描述變化

運動學回答「如何動」而不問「為何動」。位置向量 $\vec r(t)$ 是基本量，速度與加速度是其一階、二階導數；反過來，給定加速度，積分兩次並代入初始條件便重建運動。等加速度公式 $v=v_0+at$、$x=x_0+v_0t+\tfrac12at^2$、$v^2=v_0^2+2a\Delta x$ 只是積分的特例，記住推導比記住公式更可靠，因為推導同時提醒我們「$a$ 恒定」這一前提。

Kinematics answers "how it moves" without asking "why". The position vector $\vec r(t)$ is fundamental, velocity and acceleration its first and second derivatives; conversely, given acceleration, integrating twice and inserting initial conditions reconstructs the motion. The constant-acceleration formulae $v=v_0+at$, $x=x_0+v_0t+\tfrac12at^2$ and $v^2=v_0^2+2a\Delta x$ are merely special cases of integration, and remembering the derivation is more reliable than remembering formulae because the derivation also reminds us of the premise that $a$ is constant.

二維運動的關鍵是分量獨立：拋體在忽略空氣阻力時水平方向勻速、鉛直方向自由落體，兩方向只共享時間。伽利略在《兩種新科學的對話》（1638）中以斜面實驗與幾何推理建立這一分解思想，是現代力學的起點。圓周運動則需另一種分解：加速度分為指向圓心的徑向分量 $v^2/r$（改變方向）與切向分量 $dv/dt$（改變速率），勻速圓周運動速率不變卻仍有加速度，正因方向不斷改變。

The key to two-dimensional motion is independence of components: a projectile neglecting air resistance moves uniformly horizontally and in free fall vertically, the two directions sharing only time. Galileo established this decomposition in *Dialogues Concerning Two New Sciences* (1638) through inclined-plane experiments and geometric reasoning, the starting point of modern mechanics. Circular motion needs a different decomposition: acceleration splits into a radial component $v^2/r$ toward the centre (changing direction) and a tangential component $dv/dt$ (changing speed); uniform circular motion has constant speed yet still accelerates, precisely because direction keeps changing.

相對運動提醒我們速度永遠是相對的：$\vec v_{A/C}=\vec v_{A/B}+\vec v_{B/C}$ 在牛頓力學中簡單相加，雨滴在行駛車窗上的斜跡、河流中渡船的航向都由此理解。相對論會修正這一相加規則，但在日常速度下修正量微乎其微。運動學的工程應用遍及車輛動力學、機器人軌跡規劃與體育分析，其共同點是先把軌跡描述準確，動力學才有立足點。

Relative motion reminds us that velocity is always relative: $\vec v_{A/C}=\vec v_{A/B}+\vec v_{B/C}$ adds simply in Newtonian mechanics, and both rain streaks on a moving car window and a ferry's heading in a river are understood this way. Relativity revises this addition rule, but at everyday speeds the correction is negligible. Engineering applications of kinematics span vehicle dynamics, robot trajectory planning and sports analysis, all sharing the point that trajectories must be described accurately before dynamics has a foothold.

$$\Delta x=v_0t+\frac12at^2,\qquad a_r=-\frac{v^2}{r},\qquad a_t=\frac{dv}{dt}$$

```mermaid
graph LR
    R[Position r of t] -->|derivative| V[Velocity v]
    V -->|derivative| A[Acceleration a]
    A -->|integrate| V2[Velocity plus constant]
    V2 -->|integrate| R2[Position plus constant]
    R2 --> IC[Initial conditions fix constants]
```

## Deep Dive 2：牛頓定律與摩擦——約束力的藝術

牛頓三定律在《自然哲學的數學原理》（1687）中以幾何語言提出，現代形式 $\sum\vec F=d\vec p/dt$ 則顯示第二定律的深層含義：力是動量的變化率。第一定律不是第二定律在合力為零時的廢話，而是定義了慣性參考系——只有在這類參考系中，第二定律才以簡單形式成立。第三定律保證內力成對抵消，是總動量守恆的根源，也解釋火箭為何能在真空中推進：火箭推氣體，氣體推火箭。

Newton's three laws were presented in geometric language in the *Principia* (1687), while the modern form $\sum\vec F=d\vec p/dt$ reveals the deeper meaning of the second law: force is the rate of change of momentum. The first law is not a redundant case of the second with zero net force but defines inertial frames — only in such frames does the second law hold in simple form. The third law ensures internal forces cancel in pairs, is the root of total momentum conservation, and explains why rockets propel in vacuum: the rocket pushes gas, the gas pushes the rocket.

摩擦是最常見也最易誤解的約束力。靜摩擦大小可變、方向反對「相對滑動趨勢」，上限為 $\mu_sN$；動摩擦近似恒定為 $\mu_kN$，方向反對相對滑動，且通常 $\mu_k<\mu_s$，這解釋了推重箱先難後易。走路靠靜摩擦向前、汽車驅動輪靠靜摩擦推進，說明摩擦不總是阻礙運動，它阻礙的是相對滑動。微觀上摩擦源於接觸面粗糙與分子黏附，經驗係數 $\mu$ 是材料配對的性質而非普適常數，須由實驗測定。

Friction is the most common and most misunderstood constraint force. Static friction varies in magnitude, opposes the *tendency* of relative slipping, and is capped at $\mu_sN$; kinetic friction is approximately constant at $\mu_kN$, opposes relative slipping, and usually $\mu_k<\mu_s$, which explains why pushing a heavy crate is hardest at first. Walking relies on static friction forward and a car's driving wheels are propelled by static friction, showing friction does not always hinder motion — it hinders relative slipping. Microscopically friction arises from surface roughness and molecular adhesion, and the empirical coefficient $\mu$ is a property of a material pair, not a universal constant, to be measured experimentally.

斜面、滑輪與阿特伍德機是訓練約束思維的經典場景：選沿斜面與垂直斜面的坐標，約束條件（不離面、繩長恒定）給出加速度之間的關係，未知約束力與加速度聯立求解。空氣阻力則引入速度依賴的力，低速近似正比於 $v$、高速近似正比於 $v^2$，使拋體軌跡不再對稱、終端速度出現——雨滴不致加速到致命速度，正是阻力與重力平衡的結果。

Inclines, pulleys and the Atwood machine are classic arenas for constraint thinking: choose coordinates along and perpendicular to the incline, constraint conditions (staying on the surface, constant rope length) relate the accelerations, and unknown constraint forces are solved simultaneously with acceleration. Air resistance introduces velocity-dependent force, approximately proportional to $v$ at low speed and $v^2$ at high speed, making projectile trajectories asymmetric and producing terminal velocity — raindrops do not accelerate to lethal speeds precisely because drag balances gravity.

$$f_s\le\mu_s N,\qquad f_k\approx\mu_k N,\qquad \tan\theta_c=\mu_s\ \text{(angle of repose)}$$

## Deep Dive 3：功、能量、動量——兩種守恆，兩種眼光

功是力沿位移的累積，$W=\int\vec F\cdot d\vec r$，點積意味著垂直於位移的力不做功：勻速圓周運動的向心力、水平搬運重物時的上托力（理想化）都不做功。功能定理 $W_{net}=\Delta K$ 由牛頓第二定律積分而來，是標量方程，適合求速率而不問方向；保守力可定義勢能，於是機械能 $E=K+U$ 在只有保守力做功時守恆，摩擦等非保守力做功則改變機械能，差額轉為內能（熱）。

Work is the accumulation of force along displacement, $W=\int\vec F\cdot d\vec r$, and the dot product means forces perpendicular to displacement do no work: centripetal force in uniform circular motion and the upward lift when carrying a load horizontally (idealised) both do none. The work–energy theorem $W_{net}=\Delta K$ comes from integrating Newton's second law, is a scalar equation suited to finding speed without direction; conservative forces admit potential energy, so mechanical energy $E=K+U$ is conserved when only conservative forces work, while friction and other non-conservative work changes mechanical energy, the difference becoming internal energy (heat).

動量則是向量守恆：碰撞時間短、外力衝量可忽略時總動量守恆，無論碰撞多複雜。彈性碰撞同時守恆動能，非彈性碰撞動能減少，完全非彈性（黏合）動能損失最大。能量與動量眼光互補：能量問「速率與高度如何交換」，動量問「方向與質量如何分配」；許多問題需兩者聯立，例如彈道擺先用動量求黏合後速度，再用能量求擺高，順序不可顛倒，因為黏合過程機械能不守恆。

Momentum is vector conservation: when collision time is short and external impulse negligible, total momentum is conserved however complicated the collision. Elastic collisions also conserve kinetic energy, inelastic ones lose kinetic energy, and perfectly inelastic (sticking) collisions lose the most. Energy and momentum viewpoints complement each other: energy asks how speed and height trade off, momentum asks how direction and mass are apportioned; many problems need both together, such as the ballistic pendulum, where momentum first gives the post-sticking speed and energy then gives swing height — the order cannot be reversed because mechanical energy is not conserved during sticking.

質心運動是連接兩者的樞紐：$\vec R_{CM}$ 的運動只由合外力決定，彷彿全部質量集中於一點；系統總動能可分解為質心動能加相對質心動能。煙花在空中爆炸後碎片質心仍沿原拋物線運動（忽略阻力），就是這一分解的生動演示，也是分析碰撞、爆炸與天體兩體問題的標準起點。

Centre-of-mass motion is the hinge connecting the two: $\vec R_{CM}$ moves under net external force alone, as if all mass were concentrated at one point; total kinetic energy decomposes into centre-of-mass kinetic energy plus kinetic energy relative to the centre of mass. Firework fragments whose centre of mass continues along the original parabola after explosion (neglecting drag) vividly demonstrate this decomposition, the standard starting point for analysing collisions, explosions and two-body celestial problems.

$$W_{nc}=\Delta(K+U),\qquad \vec P=M\vec V_{CM},\qquad K=\frac12 MV_{CM}^2+K_{rel}$$

```mermaid
stateDiagram-v2
    [*] --> BeforeCollision
    BeforeCollision --> DuringCollision: internal forces large
    DuringCollision --> AfterCollision: momentum conserved
    AfterCollision --> Elastic: kinetic energy conserved
    AfterCollision --> Inelastic: kinetic energy reduced
    Inelastic --> Sticking: maximum loss
```


## Deep Dive 4：轉動與萬有引力——從陀螺到行星

剛體轉動的方程 $\sum\tau=I\alpha$ 與平移對偶，但轉動慣量 $I=\int r^2dm$ 強調質量離軸越遠越難轉動：同質量同半徑的圓環比圓盤 $I$ 大，飛輪把質量集中在輪緣以儲存更多轉動動能 $\tfrac12I\omega^2$。平行軸定理 $I=I_{CM}+Md^2$ 與垂直軸定理（平面薄板）是計算工具；滾動不滑動條件 $v_{CM}=R\omega$ 把平移與轉動耦合，實心球比空心球滾下斜面更快，正因其 $I$ 較小、較少能量分給轉動。

Rigid-body rotation $\sum\tau=I\alpha$ is dual to translation, but moment of inertia $I=\int r^2dm$ stresses that mass farther from the axis is harder to rotate: a hoop has larger $I$ than a disc of same mass and radius, and flywheels concentrate mass at the rim to store more rotational kinetic energy $\tfrac12I\omega^2$. The parallel-axis theorem $I=I_{CM}+Md^2$ and perpendicular-axis theorem (planar laminae) are calculational tools; rolling without slipping $v_{CM}=R\omega$ couples translation and rotation, and a solid sphere rolls down an incline faster than a hollow one precisely because its smaller $I$ diverts less energy into rotation.

角動量 $\vec L=\vec r\times\vec p$ 的守恆解釋了行星運動與陀螺進動。開普勒（1609）由第谷的觀測歸納出行星橢圓軌道與等面積定律，牛頓則證明平方反比引力必然給出圓錐曲線軌道，等面積定律正是角動量守恆的幾何表述。陀螺的進動看似反直覺：力矩改變角動量方向而非大小，於是軸緩慢畫圓；自行車穩定、地球自轉軸進動都與此相關，但細節需完整的剛體動力學，不可過度簡化。

Conservation of angular momentum $\vec L=\vec r\times\vec p$ explains planetary motion and gyroscope precession. Kepler (1609) induced elliptical planetary orbits and the equal-area law from Tycho's observations, while Newton proved inverse-square gravity necessarily yields conic-section orbits, the equal-area law being the geometric statement of angular momentum conservation. Gyroscope precession seems counterintuitive: torque changes the direction, not magnitude, of angular momentum, so the axis slowly traces a circle; bicycle stability and precession of Earth's axis are related, though details need full rigid-body dynamics and must not be oversimplified.

萬有引力 $F=Gm_1m_2/r^2$ 把蘋果與月球統一：月球繞地球的向心加速度恰是地面重力加速度按距離平方衰減的結果，這是牛頓綜合的標誌。引力勢能 $U=-Gm_1m_2/r$（無窮遠為零）給出逃逸速度 $v_{esc}=\sqrt{2GM/R}$，地球表面約 $11.2\ \text{km/s}$；圓軌道速度 $\sqrt{GM/r}$ 與開普勒第三定律 $T^2\propto r^3$ 則是衛星工程的日常工具。注意 $g$ 只是地球表面附近的近似，高度增加時 $g$ 減小，太空站中的「失重」是持續自由落體而非無引力。

Universal gravitation $F=Gm_1m_2/r^2$ unifies apple and Moon: the Moon's centripetal acceleration about Earth is exactly surface gravity diminished by distance squared, the hallmark of Newton's synthesis. Gravitational potential energy $U=-Gm_1m_2/r$ (zero at infinity) yields escape speed $v_{esc}=\sqrt{2GM/R}$, about $11.2\ \text{km/s}$ at Earth's surface; circular-orbit speed $\sqrt{GM/r}$ and Kepler's third law $T^2\propto r^3$ are daily tools of satellite engineering. Note $g$ is only a near-surface approximation, decreasing with altitude, and "weightlessness" aboard a space station is continuous free fall, not absence of gravity.

$$I_{disc}=\frac12MR^2,\qquad I_{hoop}=MR^2,\qquad v_{orbit}=\sqrt{\frac{GM}{r}},\qquad T^2=\frac{4\pi^2}{GM}r^3$$

## Deep Dive 5：振盪與流體基礎——周期與流動

簡諧運動方程 $\ddot x+\omega^2x=0$ 的解是正弦函數，$\omega=\sqrt{k/m}$（彈簧）或 $\sqrt{g/L}$（單擺小角度），周期與振幅無關這一等時性使擺鐘成為精密計時工具，惠更斯（1673）對擺的研究正是現代計時學的里程碑。能量在動能與勢能間來回轉換，總能 $E=\tfrac12kA^2$；相位決定初始狀態，振幅決定能量，頻率由系統本身決定——這三者的分工是理解一切振盪的框架。

The solution of the simple harmonic equation $\ddot x+\omega^2x=0$ is sinusoidal, with $\omega=\sqrt{k/m}$ (spring) or $\sqrt{g/L}$ (small-angle pendulum), and the amplitude-independence of period — isochronism — made the pendulum clock a precision timekeeper, Huygens' (1673) pendulum research being a milestone of modern horology. Energy converts back and forth between kinetic and potential, total $E=\tfrac12kA^2$; phase fixes initial state, amplitude fixes energy, and frequency is set by the system itself — this division of roles frames all oscillation.

真實振盪有阻尼：能量逐漸耗散，振幅指數衰減；外加周期驅動時出現共振，驅動頻率接近固有頻率時振幅劇增，阻尼越小峰值越高。共振既可利用（收音機選台、核磁共振）也可致災（橋樑與建築的風振），工程設計須讓結構固有頻率避開常見驅動頻率，或加入阻尼器。波是振盪在空間中的傳播，弦上波速 $\sqrt{T/\mu}$ 顯示波速由介質性質決定、頻率由波源決定、波長隨之調整。

Real oscillations have damping: energy gradually dissipates and amplitude decays exponentially; periodic driving produces resonance, amplitude surging when driving frequency approaches natural frequency, with smaller damping giving higher peaks. Resonance can be exploited (radio tuning, magnetic resonance imaging) or cause disaster (wind vibration of bridges and buildings), so engineering design must keep structural natural frequencies away from common driving frequencies or add dampers. Waves are oscillations propagating in space; string wave speed $\sqrt{T/\mu}$ shows wave speed is set by the medium, frequency by the source, and wavelength adjusts accordingly.

流體基礎從壓力開始：靜止流體中壓力隨深度增加，$p=p_0+\rho gh$，帕斯卡原理使液壓機以小力舉重物；阿基米德浮力等於排開流體重量，決定船隻吃水與氣球升力。流動時，連續性方程 $A_1v_1=A_2v_2$ 表達不可壓縮流體的質量守恆，伯努利方程則是沿流線的能量守恆，解釋噴霧器、機翼升力的部分機制與水管狹窄處壓力下降；但伯努利方程要求定常、不可壓縮、無黏性，超出條件（如湍流、黏性主導的細管流動）必須改用更完整的流體力學，伯努利（1738）的《流體動力學》是這門學科的奠基著作。

Fluid basics begin with pressure: in a static fluid pressure grows with depth, $p=p_0+\rho gh$, and Pascal's principle lets hydraulic machines lift heavy loads with small force; Archimedean buoyancy equals the weight of displaced fluid, governing ship draught and balloon lift. In flow, the continuity equation $A_1v_1=A_2v_2$ expresses mass conservation for incompressible fluid, and Bernoulli's equation is energy conservation along a streamline, explaining atomisers, part of wing lift, and pressure drop in pipe constrictions; but Bernoulli requires steady, incompressible, inviscid flow, and beyond those conditions — turbulence, viscosity-dominated narrow-tube flow — fuller fluid mechanics is needed, Bernoulli's (1738) *Hydrodynamica* being the founding work of the discipline.

$$x(t)=A\cos(\omega t+\phi),\qquad p=p_0+\rho gh,\qquad F_B=\rho_{fluid}Vg$$

```mermaid
graph TD
    A[Oscillation 振盪] --> B[Spring omega sqrt k over m]
    A --> C[Pendulum omega sqrt g over L]
    B --> D[Energy exchanges K and U]
    C --> D
    D --> E[Damping decays amplitude]
    D --> F[Driving near resonance grows]
    F --> G[Design: avoid or damp]
```

```mermaid
flowchart LR
    A[Wide pipe: large A, slow v, high p] --> B[Narrow pipe: small A, fast v, low p]
    B --> C[Wide again: slow v, pressure recovers]
    C --> D[Continuity plus Bernoulli]
```


## 十道編號詳解 Ten Worked Solutions

### 詳解 1：拋體射程與最高點

一球以初速 $v_0=20\ \text{m/s}$、仰角 $45^\circ$ 拋出，忽略空氣阻力，取 $g=9.8\ \text{m/s}^2$。分量 $v_{0x}=v_{0y}=20\cos45^\circ\approx14.1\ \text{m/s}$。飛行時間由鉛直位移為零決定：$t=2v_{0y}/g\approx2.89\ \text{s}$；射程 $R=v_{0x}t\approx40.8\ \text{m}$，與公式 $R=v_0^2\sin90^\circ/g=400/9.8\approx40.8\ \text{m}$ 一致。最高點高度 $H=v_{0y}^2/(2g)\approx10.2\ \text{m}$，該處鉛直速度為零但加速度仍為 $g$ 向下，水平速度保持 $14.1\ \text{m/s}$，所以速率不為零。驗算極限：仰角趨向 $0^\circ$ 或 $90^\circ$ 時 $\sin2\theta$ 趨向零，射程趨向零，符合直覺。

A ball is launched at $v_0=20\ \text{m/s}$ at $45^\circ$, neglecting air resistance, with $g=9.8\ \text{m/s}^2$. Components are $v_{0x}=v_{0y}=20\cos45^\circ\approx14.1\ \text{m/s}$. Flight time follows from zero vertical displacement: $t=2v_{0y}/g\approx2.89\ \text{s}$; range $R=v_{0x}t\approx40.8\ \text{m}$, agreeing with $R=v_0^2\sin90^\circ/g=400/9.8\approx40.8\ \text{m}$. Maximum height $H=v_{0y}^2/(2g)\approx10.2\ \text{m}$, where vertical velocity is zero but acceleration remains $g$ downward and horizontal velocity stays $14.1\ \text{m/s}$, so speed is not zero. Limit check: as angle tends to $0^\circ$ or $90^\circ$, $\sin2\theta$ tends to zero and range vanishes, matching intuition.

### 詳解 2：斜面摩擦與臨界角

質量 $5\ \text{kg}$ 木塊置於 $30^\circ$ 斜面，$\mu_s=0.40$、$\mu_k=0.30$。重力沿斜面分量 $mg\sin30^\circ=24.5\ \text{N}$，正向力 $N=mg\cos30^\circ\approx42.4\ \text{N}$，最大靜摩擦 $\mu_sN\approx17.0\ \text{N}$，小於下滑分量，故木塊滑動。滑動時動摩擦 $f_k=\mu_kN\approx12.7\ \text{N}$ 沿斜面向上，合力 $24.5-12.7=11.8\ \text{N}$，加速度 $a=11.8/5\approx2.36\ \text{m/s}^2$ 沿斜面向下。若斜角減至臨界角 $\theta_c=\arctan\mu_s\approx21.8^\circ$，木塊恰好不滑，這也是量度靜摩擦係數的實驗方法。

A $5\ \text{kg}$ block rests on a $30^\circ$ incline with $\mu_s=0.40$ and $\mu_k=0.30$. The downslope gravity component is $mg\sin30^\circ=24.5\ \text{N}$, normal force $N=mg\cos30^\circ\approx42.4\ \text{N}$, and maximum static friction $\mu_sN\approx17.0\ \text{N}$, less than the downslope component, so the block slides. While sliding, kinetic friction $f_k=\mu_kN\approx12.7\ \text{N}$ acts upslope, net force is $24.5-12.7=11.8\ \text{N}$, and acceleration is $a=11.8/5\approx2.36\ \text{m/s}^2$ downslope. If the angle is reduced to the critical angle $\theta_c=\arctan\mu_s\approx21.8^\circ$, the block just fails to slip, which is also an experimental method for measuring the static friction coefficient.

### 詳解 3：阿特伍德機

兩質量 $m_1=3\ \text{kg}$、$m_2=5\ \text{kg}$ 以輕繩跨過無摩擦滑輪相連。取 $m_2$ 向下為正，方程為 $m_2g-T=m_2a$ 與 $T-m_1g=m_1a$，相加消去張力得 $a=(m_2-m_1)g/(m_1+m_2)=(2/8)\times9.8=2.45\ \text{m/s}^2$。張力 $T=m_1(g+a)=3\times12.25\approx36.8\ \text{N}$，介於兩重量 $29.4\ \text{N}$ 與 $49\ \text{N}$ 之間，合理。由靜止釋放 $2\ \text{s}$ 後速率 $v=at=4.9\ \text{m/s}$，位移 $\tfrac12at^2=4.9\ \text{m}$；用能量驗算：重力勢能淨減 $(5-3)\times9.8\times4.9\approx96\ \text{J}$，動能 $\tfrac12(8)(4.9)^2\approx96\ \text{J}$，一致。

Masses $m_1=3\ \text{kg}$ and $m_2=5\ \text{kg}$ are connected by a light rope over a frictionless pulley. Taking $m_2$ downward as positive, the equations are $m_2g-T=m_2a$ and $T-m_1g=m_1a$; adding eliminates tension, giving $a=(m_2-m_1)g/(m_1+m_2)=(2/8)\times9.8=2.45\ \text{m/s}^2$. Tension $T=m_1(g+a)=3\times12.25\approx36.8\ \text{N}$ lies between the two weights $29.4\ \text{N}$ and $49\ \text{N}$, as expected. Released from rest, after $2\ \text{s}$ the speed is $v=at=4.9\ \text{m/s}$ and displacement $\tfrac12at^2=4.9\ \text{m}$; energy check: net potential loss $(5-3)\times9.8\times4.9\approx96\ \text{J}$ equals kinetic energy $\tfrac12(8)(4.9)^2\approx96\ \text{J}$, consistent.

### 詳解 4：彈簧功與能量轉換

彈簧常數 $k=200\ \text{N/m}$，質量 $0.50\ \text{kg}$ 物塊在水平無摩擦面上把彈簧壓縮 $0.10\ \text{m}$ 後釋放。彈性勢能 $U=\tfrac12kx^2=\tfrac12(200)(0.01)=1.0\ \text{J}$，全部轉為動能時 $\tfrac12mv^2=1.0$，得最大速率 $v=\sqrt{2/0.5}=2.0\ \text{m/s}$，出現在平衡位置。振盪角頻率 $\omega=\sqrt{k/m}=\sqrt{400}=20\ \text{rad/s}$，周期 $T=2\pi/\omega\approx0.314\ \text{s}$，最大加速度 $a_{max}=\omega^2A=400\times0.10=40\ \text{m/s}^2$。若面有摩擦，振幅逐漸衰減，機械能轉為內能，周期近似不變（小阻尼時）。

A spring of constant $k=200\ \text{N/m}$ is compressed $0.10\ \text{m}$ by a $0.50\ \text{kg}$ block on a horizontal frictionless surface and released. Elastic potential energy $U=\tfrac12kx^2=\tfrac12(200)(0.01)=1.0\ \text{J}$; when fully converted to kinetic energy, $\tfrac12mv^2=1.0$ gives maximum speed $v=\sqrt{2/0.5}=2.0\ \text{m/s}$ at the equilibrium position. Angular frequency $\omega=\sqrt{k/m}=\sqrt{400}=20\ \text{rad/s}$, period $T=2\pi/\omega\approx0.314\ \text{s}$, and maximum acceleration $a_{max}=\omega^2A=400\times0.10=40\ \text{m/s}^2$. With surface friction the amplitude gradually decays, mechanical energy becomes internal energy, and the period is approximately unchanged for small damping.

### 詳解 5：彈性與完全非彈性碰撞

質量 $2\ \text{kg}$ 小車以 $3\ \text{m/s}$ 撞向靜止的 $1\ \text{kg}$ 小車。若完全非彈性（黏合），動量守恆 $2\times3=3v$，得 $v=2\ \text{m/s}$；初動能 $9\ \text{J}$，末動能 $\tfrac12(3)(4)=6\ \text{J}$，損失 $3\ \text{J}$ 轉為形變與熱。若彈性碰撞，聯立動量與動能守恆得 $v_1'=(m_1-m_2)v_1/(m_1+m_2)=1\ \text{m/s}$，$v_2'=2m_1v_1/(m_1+m_2)=4\ \text{m/s}$；驗算動量 $2\times1+1\times4=6$，動能 $\tfrac12(2)(1)+\tfrac12(1)(16)=9\ \text{J}$，均守恆。對比顯示動量守恆是共同底線，動能是否守恆取決於碰撞性質。

A $2\ \text{kg}$ cart at $3\ \text{m/s}$ strikes a stationary $1\ \text{kg}$ cart. If perfectly inelastic (sticking), momentum conservation $2\times3=3v$ gives $v=2\ \text{m/s}$; initial kinetic energy is $9\ \text{J}$, final $\tfrac12(3)(4)=6\ \text{J}$, and $3\ \text{J}$ is lost to deformation and heat. If elastic, solving momentum and kinetic energy conservation together gives $v_1'=(m_1-m_2)v_1/(m_1+m_2)=1\ \text{m/s}$ and $v_2'=2m_1v_1/(m_1+m_2)=4\ \text{m/s}$; check momentum $2\times1+1\times4=6$ and kinetic energy $\tfrac12(2)(1)+\tfrac12(1)(16)=9\ \text{J}$, both conserved. The contrast shows momentum conservation is the common baseline, while kinetic energy conservation depends on collision type.


### 詳解 6：滾動下斜面與轉動慣量

實心球、實心圓柱與空心球由靜止從高度 $h=1.0\ \text{m}$ 斜面滾下不滑動。用能量：$mgh=\tfrac12mv^2+\tfrac12I\omega^2$，且 $\omega=v/R$。寫 $I=\beta mR^2$，得 $v=\sqrt{2gh/(1+\beta)}$。實心球 $\beta=2/5$，$v=\sqrt{19.6/1.4}\approx3.74\ \text{m/s}$；實心圓柱 $\beta=1/2$，$v\approx3.62\ \text{m/s}$；空心球 $\beta=2/3$，$v\approx3.43\ \text{m/s}$；無摩擦滑動 $\beta=0$，$v=4.43\ \text{m/s}$ 最快。結果與質量、半徑無關，只取決於質量分佈，這是可用實驗直接驗證的預測；靜摩擦在此做功為零（接觸點瞬時靜止），卻提供力矩使球轉動。

A solid sphere, solid cylinder and hollow sphere roll without slipping from rest down an incline of height $h=1.0\ \text{m}$. Energy gives $mgh=\tfrac12mv^2+\tfrac12I\omega^2$ with $\omega=v/R$. Writing $I=\beta mR^2$ yields $v=\sqrt{2gh/(1+\beta)}$. Solid sphere $\beta=2/5$: $v=\sqrt{19.6/1.4}\approx3.74\ \text{m/s}$; solid cylinder $\beta=1/2$: $v\approx3.62\ \text{m/s}$; hollow sphere $\beta=2/3$: $v\approx3.43\ \text{m/s}$; frictionless sliding $\beta=0$: $v=4.43\ \text{m/s}$, fastest. The result is independent of mass and radius, depending only on mass distribution — a directly testable prediction; static friction does no work here (the contact point is instantaneously at rest) yet provides the torque that spins the ball.

### 詳解 7：圓軌道衛星與逃逸速度

衛星在距地心 $r=6.77\times10^6\ \text{m}$（約 $400\ \text{km}$ 高度）作圓軌道，地球質量 $M=5.97\times10^{24}\ \text{kg}$，$G=6.674\times10^{-11}$（SI）。引力提供向心力：$GMm/r^2=mv^2/r$，得 $v=\sqrt{GM/r}=\sqrt{3.98\times10^{14}/6.77\times10^6}\approx7.67\times10^3\ \text{m/s}$。周期 $T=2\pi r/v\approx5.55\times10^3\ \text{s}$，約 $92$ 分鐘，與國際太空站實際周期相符。該高度逃逸速度為 $\sqrt2\,v\approx10.8\ \text{km/s}$；地面逃逸速度以 $R=6.37\times10^6\ \text{m}$ 計約 $11.2\ \text{km/s}$。衛星內失重並非無引力，而是衛星與乘員一起自由落體。

A satellite in circular orbit at $r=6.77\times10^6\ \text{m}$ from Earth's centre (about $400\ \text{km}$ altitude), with Earth mass $M=5.97\times10^{24}\ \text{kg}$ and $G=6.674\times10^{-11}$ in SI units. Gravity supplies centripetal force: $GMm/r^2=mv^2/r$, so $v=\sqrt{GM/r}=\sqrt{3.98\times10^{14}/6.77\times10^6}\approx7.67\times10^3\ \text{m/s}$. Period $T=2\pi r/v\approx5.55\times10^3\ \text{s}$, about $92$ minutes, matching the International Space Station's actual period. Escape speed at that altitude is $\sqrt2\,v\approx10.8\ \text{km/s}$; at the surface, with $R=6.37\times10^6\ \text{m}$, about $11.2\ \text{km/s}$. Weightlessness inside is not absence of gravity but satellite and crew in free fall together.

### 詳解 8：單擺周期與重力測量

單擺長 $L=1.00\ \text{m}$，小角度擺動，周期 $T=2\pi\sqrt{L/g}=2\pi\sqrt{1/9.8}\approx2.01\ \text{s}$。反過來，量得周期可測 $g$：若 $T=2.00\ \text{s}$，則 $g=4\pi^2L/T^2=9.87\ \text{m/s}^2$。誤差分析顯示 $g$ 對 $T$ 的相對誤差放大兩倍（$g\propto T^{-2}$），故應量度多個周期取平均。擺角增至 $30^\circ$ 時周期約增加 $1.7\%$（由橢圓積分修正），精密測量須控制小角度或作修正；擺錘質量不影響周期（忽略空氣阻力與繩質量），這與自由落體加速度與質量無關同源。

A simple pendulum of length $L=1.00\ \text{m}$ swinging at small angle has period $T=2\pi\sqrt{L/g}=2\pi\sqrt{1/9.8}\approx2.01\ \text{s}$. Conversely, measuring period determines $g$: if $T=2.00\ \text{s}$, then $g=4\pi^2L/T^2=9.87\ \text{m/s}^2$. Error analysis shows relative error in $T$ is doubled in $g$ (since $g\propto T^{-2}$), so many periods should be timed and averaged. At $30^\circ$ amplitude the period increases by about $1.7\%$ (elliptic-integral correction), so precision measurement must keep angles small or correct for them; bob mass does not affect period (neglecting air resistance and string mass), the same root as mass-independence of free-fall acceleration.

### 詳解 9：連續性、伯努利與浮力

水管由截面積 $A_1=4.0\times10^{-4}\ \text{m}^2$ 收窄至 $A_2=1.0\times10^{-4}\ \text{m}^2$，寬處流速 $v_1=1.0\ \text{m/s}$。連續性 $A_1v_1=A_2v_2$ 得 $v_2=4.0\ \text{m/s}$。水平管伯努利方程 $p_1+\tfrac12\rho v_1^2=p_2+\tfrac12\rho v_2^2$，水密度 $1000\ \text{kg/m}^3$，得壓差 $p_1-p_2=\tfrac12(1000)(16-1)=7500\ \text{Pa}$，窄處壓力較低。另例：體積 $0.020\ \text{m}^3$ 木塊浮於水面，密度 $600\ \text{kg/m}^3$，浮力等於重量時浸入比例為 $600/1000=60\%$，浸入體積 $0.012\ \text{m}^3$，浮力 $1000\times0.012\times9.8\approx118\ \text{N}$，與重量 $600\times0.020\times9.8\approx118\ \text{N}$ 相等。

A water pipe narrows from cross-section $A_1=4.0\times10^{-4}\ \text{m}^2$ to $A_2=1.0\times10^{-4}\ \text{m}^2$, with speed $v_1=1.0\ \text{m/s}$ in the wide part. Continuity $A_1v_1=A_2v_2$ gives $v_2=4.0\ \text{m/s}$. Bernoulli for a horizontal pipe, $p_1+\tfrac12\rho v_1^2=p_2+\tfrac12\rho v_2^2$ with water density $1000\ \text{kg/m}^3$, gives pressure difference $p_1-p_2=\tfrac12(1000)(16-1)=7500\ \text{Pa}$, lower in the narrow part. Second example: a $0.020\ \text{m}^3$ wooden block of density $600\ \text{kg/m}^3$ floats with submerged fraction $600/1000=60\%$, submerged volume $0.012\ \text{m}^3$, buoyant force $1000\times0.012\times9.8\approx118\ \text{N}$, equal to its weight $600\times0.020\times9.8\approx118\ \text{N}$.

### 詳解 10：角動量守恆與力矩平衡

花式滑冰者繞鉛直軸旋轉，收臂使轉動慣量由 $I_1=4.0\ \text{kg·m}^2$ 減至 $I_2=1.6\ \text{kg·m}^2$，初角速度 $\omega_1=2.0\ \text{rad/s}$。忽略冰面摩擦力矩，角動量守恆 $I_1\omega_1=I_2\omega_2$，得 $\omega_2=5.0\ \text{rad/s}$。轉動動能由 $\tfrac12(4)(4)=8\ \text{J}$ 增至 $\tfrac12(1.6)(25)=20\ \text{J}$，增加的能量來自肌肉做功，說明角動量守恆不蘊含動能守恆。靜力平衡對照例：長 $2\ \text{m}$ 均勻樑重 $100\ \text{N}$，支點在一端，另一端以繩鉛直上拉，力矩平衡 $T(2)=100(1)$ 得 $T=50\ \text{N}$，支點反力亦為 $50\ \text{N}$。

A figure skater spinning about a vertical axis pulls in the arms, reducing moment of inertia from $I_1=4.0\ \text{kg·m}^2$ to $I_2=1.6\ \text{kg·m}^2$, with initial angular velocity $\omega_1=2.0\ \text{rad/s}$. Neglecting ice friction torque, angular momentum conservation $I_1\omega_1=I_2\omega_2$ gives $\omega_2=5.0\ \text{rad/s}$. Rotational kinetic energy rises from $\tfrac12(4)(4)=8\ \text{J}$ to $\tfrac12(1.6)(25)=20\ \text{J}$, the extra energy coming from muscle work, showing angular momentum conservation does not imply kinetic energy conservation. Static-equilibrium contrast: a uniform $2\ \text{m}$ beam weighing $100\ \text{N}$, pivoted at one end and held by a vertical rope at the other, torque balance $T(2)=100(1)$ gives $T=50\ \text{N}$, with pivot reaction also $50\ \text{N}$.

```mermaid
pie title Energy budget in perfectly inelastic collision example
    "Final kinetic energy 6 J" : 6
    "Lost to deformation and heat 3 J" : 3
```

## 自學路線與常見陷阱

建議的自學順序是先運動學與牛頓定律，熟練自由體圖後再進入能量與動量，然後轉動、引力、振盪與流體；每章先推導再做題，題目先估算數量級再精確計算，最後檢查單位、方向與極限。經典教材如 Young 與 Freedman 的《University Physics》、Halliday、Resnick 與 Walker 的《Fundamentals of Physics》提供大量分級習題，Kleppner 與 Kolenkow 的《An Introduction to Mechanics》則以較高數學要求深化概念，Taylor 的《Classical Mechanics》適合作為拉格朗日與哈密頓表述的橋樑。

The recommended self-study order is kinematics and Newton's laws first, energy and momentum after free-body diagrams are fluent, then rotation, gravitation, oscillations and fluids; in each chapter derive before doing problems, estimate orders of magnitude before precise calculation, and finally check units, directions and limits. Classic textbooks such as Young and Freedman's *University Physics* and Halliday, Resnick and Walker's *Fundamentals of Physics* provide many graded exercises, Kleppner and Kolenkow's *An Introduction to Mechanics* deepens concepts with higher mathematical demand, and Taylor's *Classical Mechanics* serves as a bridge to Lagrangian and Hamiltonian formulations.

最常見的陷阱包括：把速度與加速度方向混為一談；把正向力永遠當作 $mg$；把靜摩擦永遠當作 $\mu_sN$；在碰撞黏合過程誤用機械能守恆；把向心力畫成額外力；忘記轉動慣量依軸而定；把失重理解為無引力；以及在黏性或湍流情況下濫用伯努利方程。把這張陷阱清單貼在書桌前，每道題完成後逐項自查，錯誤率會明顯下降，因為力學錯誤多半是概念邊界錯誤而非算術錯誤。

The most common traps include: confusing velocity and acceleration directions; always taking normal force as $mg$; always taking static friction as $\mu_sN$; misusing mechanical energy conservation during sticking collisions; drawing centripetal force as an extra force; forgetting moment of inertia depends on axis; interpreting weightlessness as no gravity; and abusing Bernoulli's equation under viscous or turbulent conditions. Posting this trap list at one's desk and checking each item after every problem markedly reduces errors, because mechanics mistakes are mostly conceptual-boundary errors, not arithmetic ones.

力學的最終收穫是一種可遷移的思維方式：選系統、列相互作用、找守恆量、檢查近似與極限。這套方式在電磁學、熱力學、量子力學以至工程設計與數據分析中反覆出現，只是守恆量與方程換了面孔。把本課程學透，後續物理便不再是一堆孤立公式，而是一座結構清晰、可以攀登的建築。

The ultimate gain from mechanics is a transferable way of thinking: choose the system, list interactions, find conserved quantities, check approximations and limits. This pattern recurs in electromagnetism, thermodynamics, quantum mechanics and even engineering design and data analysis, with conserved quantities and equations merely changing appearance. Mastering this course makes later physics no longer a pile of isolated formulae but a clearly structured building one can climb.

## 量綱分析與數量級估算

量綱分析是力學中最便宜的驗算工具：方程兩邊量綱必須一致，$\sqrt{gL}$ 具有速度量綱而 $\sqrt{g/L}$ 具有頻率量綱，單擺周期公式 $T=2\pi\sqrt{L/g}$ 的形式其實可由量綱分析猜出，只差無量綱常數 $2\pi$。同理，弦上波速只能由張力與線密度的組合 $\sqrt{T/\mu}$ 給出。養成先查量綱、再查數字的習慣，能在代入數字之前就攔截大量公式誤記。

Dimensional analysis is the cheapest checking tool in mechanics: both sides of an equation must share dimensions, $\sqrt{gL}$ has dimensions of speed while $\sqrt{g/L}$ has dimensions of frequency, and the pendulum period form $T=2\pi\sqrt{L/g}$ can actually be guessed by dimensional analysis up to the dimensionless constant $2\pi$. Likewise string wave speed can only come from the combination $\sqrt{T/\mu}$ of tension and linear density. The habit of checking dimensions before numbers intercepts many misremembered formulae before substitution even begins.

數量級估算則訓練物理判斷：人步行約 $1\ \text{m/s}$，汽車高速約 $30\ \text{m/s}$，聲速約 $340\ \text{m/s}$，低軌衛星約 $7.7\ \text{km/s}$；重力加速度 $9.8\ \text{m/s}^2$ 意味著自由落體一秒後速率約 $10\ \text{m/s}$、落下約 $5\ \text{m}$。答案若與這些基準差幾個數量級，多半是單位換算或公式條件出錯，應停下來追查而非繼續計算。估算不是精確計算的替代品，而是它的護欄。

Order-of-magnitude estimation trains physical judgement: walking is about $1\ \text{m/s}$, highway driving about $30\ \text{m/s}$, sound about $340\ \text{m/s}$, and low-orbit satellites about $7.7\ \text{km/s}$; gravitational acceleration $9.8\ \text{m/s}^2$ means free fall reaches about $10\ \text{m/s}$ after one second and drops about $5\ \text{m}$. If an answer differs from such benchmarks by several orders of magnitude, unit conversion or formula conditions are probably wrong, and one should stop and investigate rather than calculate on. Estimation is not a substitute for precise calculation but its guardrail.

| 量 Quantity | SI 單位 Unit | 量綱 Dimension | 典型數值 Typical value |
|---|---|---|---|
| 力 Force | newton, N | $MLT^{-2}$ | 體重約 $700\ \text{N}$ |
| 能量 Energy | joule, J | $ML^2T^{-2}$ | 抬升 $1\ \text{kg}$ 一米約 $10\ \text{J}$ |
| 功率 Power | watt, W | $ML^2T^{-3}$ | 人持續輸出約 $100\ \text{W}$ |
| 動量 Momentum | $\text{kg·m/s}$ | $MLT^{-1}$ | 步行者約 $70\ \text{kg·m/s}$ |
| 力矩 Torque | $\text{N·m}$ | $ML^2T^{-2}$ | 扳手 $0.2\ \text{m}$、手力 $50\ \text{N}$ 得 $10\ \text{N·m}$ |
| 角動量 Angular momentum | $\text{kg·m}^2/\text{s}$ | $ML^2T^{-1}$ | 旋轉滑冰者例中 $8\ \text{kg·m}^2/\text{s}$ |
| 壓力 Pressure | pascal, Pa | $ML^{-1}T^{-2}$ | 大氣壓約 $1.01\times10^5\ \text{Pa}$ |
| 頻率 Frequency | hertz, Hz | $T^{-1}$ | 秒擺約 $0.5\ \text{Hz}$ |

解題流程可固定為五步：第一，畫圖並選系統；第二，列已知量與未知量並統一單位；第三，選原理（牛頓定律、能量、動量或角動量）並寫出條件；第四，符號求解後才代入數字；第五，檢查單位、方向、數量級與極限情況。符號求解的好處是錯誤容易定位，且結果的參數依賴一目了然，例如射程正比於 $v_0^2$ 告訴我們初速加倍射程變四倍，這種洞察在純數字計算中容易被淹沒。

Problem solving can follow a fixed five-step routine: first, draw a diagram and choose the system; second, list knowns and unknowns and unify units; third, choose the principle — Newton's laws, energy, momentum or angular momentum — and state its conditions; fourth, solve symbolically before substituting numbers; fifth, check units, directions, orders of magnitude and limiting cases. Symbolic solution makes errors easy to locate and parameter dependence transparent; for example range proportional to $v_0^2$ tells us doubling launch speed quadruples range, an insight easily buried in purely numerical calculation.

## References

Key scholars cited in the text include Galileo (1638), Kepler (1609), Newton (1687), Huygens (1673), Bernoulli (1738) and Lagrange (1788); full citations follow.

- Galileo, G. (1638). *Dialogues Concerning Two New Sciences*. Leiden: Elsevier.
- Newton, I. (1687). *Philosophiae Naturalis Principia Mathematica*. London: Royal Society.
- Kepler, J. (1609). *Astronomia Nova*. Heidelberg: Voegelin.
- Bernoulli, D. (1738). *Hydrodynamica*. Strasbourg: Dulsecker.
- Lagrange, J.-L. (1788). *Mécanique Analytique*. Paris: Desaint.
- Huygens, C. (1673). *Horologium Oscillatorium*. Paris: Muguet.
- Kleppner, D., & Kolenkow, R. (2014). *An Introduction to Mechanics* (2nd ed.). Cambridge University Press.
- Taylor, J. R. (2005). *Classical Mechanics*. University Science Books.
- Young, H. D., & Freedman, R. A. (2020). *University Physics with Modern Physics* (15th ed.). Pearson.
- Halliday, D., Resnick, R., & Walker, J. (2014). *Fundamentals of Physics* (10th ed.). Wiley.
