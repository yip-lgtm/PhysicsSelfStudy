# PHYS 1101 — Introductory Physics 入門物理學

> Phase 1 BSc Foundation | HKUST PHYS 1101 | Conceptual physics for all students
> Bilingual 深度自學檔案 · 中英對照 · 1:1 全譯

## 課程定位 Course Orientation

入門物理學唔係一堆互不相干嘅公式，而係一套用嚟描述自然嘅語言：先界定系統同可測量嘅量，再寫低量與量之間嘅關係，最後用實驗檢查預測係咪成立。由拋體、鐘擺、電路到光同原子，表面題材差好遠，底層反覆出現嘅卻係守恆、場、波、對稱同尺度呢幾個主題。學好呢科嘅關鍵，係每見到一條方程都問三件事：符號代表乜、適用條件係乜、單位同極限情況合唔合理。

Introductory physics is not a pile of disconnected formulas but a language for describing nature: first define the system and its measurable quantities, then write relations among those quantities, and finally test the predictions against experiment. Projectiles, pendulums, circuits, light and atoms look very different on the surface, yet conservation, fields, waves, symmetry and scale recur underneath. The key to learning the subject is to ask three things of every equation: what the symbols mean, under what conditions it applies, and whether its units and limiting cases make sense.

呢份檔案保留原課程嘅主線：力學、能量、波動、電磁學基礎、熱學同現代物理一瞥，同時補上原稿欠缺嘅解題方法同完整計算。讀者唔需要預先識微積分先可以跟到大部分內容；涉及導數嘅地方會同時用「變化率」嘅直觀講法解釋。所有數字例子都標明假設，方便讀者改動參數再驗算，而唔係死記答案。

This file keeps the original course spine — mechanics, energy, waves, basic electromagnetism, thermodynamics and a glimpse of modern physics — while adding the problem-solving method and complete calculations the draft lacked. Readers do not need calculus in advance for most of the material; wherever a derivative appears it is also explained intuitively as a rate of change. Every numerical example states its assumptions, so readers can change the parameters and re-check the arithmetic instead of memorising answers.

物理學嘅進步往往嚟自「舊理論喺某個範圍失效」嘅時刻。Newton (1687) 嘅力學喺日常速度同尺度極之準確，但去到接近光速就要用 Einstein (1905) 嘅相對論，去到原子尺度就要用量子力學。理解邊界唔係貶低舊理論，反而係知道幾時可以放心用佢、幾時必須換工具，呢種判斷力正係科學素養嘅核心。

Progress in physics often comes at the moment an old theory fails in some regime. The mechanics of Newton (1687) is extremely accurate at everyday speeds and scales, but near the speed of light one needs the relativity of Einstein (1905), and at atomic scales one needs quantum mechanics. Knowing the boundary does not diminish the older theory; it tells you when you may use it with confidence and when you must change tools, and that judgement is the core of scientific literacy.

## 雙語關鍵概念表 Bilingual Key Concepts

| 中文概念 | English | 符號 Symbol | 單位 Unit | 一句定義 Definition |
|---|---|---|---|---|
| 位移 | displacement | $\vec x$ | m | 位置嘅向量改變 |
| 速度 | velocity | $\vec v$ | m/s | 位移隨時間嘅變化率 |
| 加速度 | acceleration | $\vec a$ | m/s² | 速度隨時間嘅變化率 |
| 力 | force | $\vec F$ | N | 令動量改變嘅作用 |
| 質量 | mass | $m$ | kg | 慣性同引力耦合嘅量度 |
| 動量 | momentum | $\vec p=m\vec v$ | kg·m/s | 質量乘速度 |
| 衝量 | impulse | $\vec J$ | N·s | 力對時間嘅累積 |
| 功 | work | $W$ | J | 力沿位移方向做嘅能量轉移 |
| 動能 | kinetic energy | $K=\tfrac12mv^2$ | J | 運動所帶嘅能量 |
| 勢能 | potential energy | $U$ | J | 由位置或構型儲存嘅能量 |
| 功率 | power | $P$ | W | 能量轉移嘅速率 |
| 力矩 | torque | $\vec\tau$ | N·m | 令角動量改變嘅作用 |
| 角動量 | angular momentum | $\vec L$ | kg·m²/s | 轉動狀態嘅量度 |
| 簡諧運動 | simple harmonic motion | SHM | — | 回復力正比於位移嘅振盪 |
| 頻率 | frequency | $f$ | Hz | 每秒完成嘅周期數 |
| 波長 | wavelength | $\lambda$ | m | 一個完整波形嘅長度 |
| 疊加 | superposition | — | — | 線性系統中波幅直接相加 |
| 干涉 | interference | — | — | 波疊加產生加強或相消 |
| 電荷 | electric charge | $q$ | C | 電磁作用嘅源 |
| 電場 | electric field | $\vec E$ | N/C | 單位正電荷受嘅力 |
| 電勢 | electric potential | $V$ | V | 單位電荷嘅電勢能 |
| 電流 | current | $I$ | A | 單位時間流過嘅電荷 |
| 電阻 | resistance | $R$ | Ω | 電壓與電流之比 |
| 磁場 | magnetic field | $\vec B$ | T | 對運動電荷施力嘅場 |
| 磁通量 | magnetic flux | $\Phi_B$ | Wb | 穿過面積嘅磁場總量 |
| 溫度 | temperature | $T$ | K | 微觀平均動能相關嘅狀態量 |
| 熱 | heat | $Q$ | J | 因溫差而轉移嘅能量 |
| 熵 | entropy | $S$ | J/K | 微觀狀態數目嘅量度 |
| 光子 | photon | $\gamma$ | — | 電磁輻射嘅量子 |
| 波函數 | wavefunction | $\psi$ | — | 概率幅，模平方畀出概率密度 |

## 解題方法 Problem-Solving Method

好嘅物理解題唔係由搵公式開始，而係由畫圖開始。先畫系統、座標軸、已知量同未知量，再列出守恆量或適用定律，最後先代數字。呢個次序睇落慢，實際上最快，因為大部分錯誤都唔係計數錯，而係用錯模型：例如將有摩擦嘅斜面當成光滑、將碰撞當成能量守恆、或者忘記電流方向同磁力方向嘅關係。

Good physics problem solving does not start by hunting for a formula; it starts by drawing a picture. Sketch the system, the axes, the knowns and the unknowns, list the conserved quantities or applicable laws, and only then substitute numbers. This order looks slow but is actually fastest, because most errors are not arithmetic slips but wrong models: treating a rough incline as smooth, assuming energy conservation in a collision, or forgetting how current direction relates to magnetic force.

單位檢查係最平價嘅驗算工具。方程兩邊單位必須一致，答案嘅數量級亦要合理：人步行速度約每秒一米幾，地球表面重力加速度約 $9.8\ \mathrm{m/s^2}$，可見光波長約幾百納米。如果計出月球軌道速度係每秒十萬米，或者一粒光子能量係幾焦耳，唔使等老師改卷，自己已經知道出事。養成估算數量級嘅習慣，係由「識做題」進步到「識物理」嘅分水嶺。

Unit checking is the cheapest verification tool available. Both sides of an equation must share units, and the order of magnitude of an answer must be sane: walking speed is about a metre per second, surface gravity is about $9.8\ \mathrm{m/s^2}$, and visible wavelengths are a few hundred nanometres. If a lunar orbital speed comes out at a hundred kilometres per second, or a single photon carries several joules, you know something is wrong without waiting for a marker. Building the habit of estimating orders of magnitude is the watershed between doing exercises and understanding physics.

```mermaid
flowchart TD
    A[Read and sketch 讀題畫圖] --> B[Define system 界定系統]
    B --> C[Choose model 揀模型]
    C --> D[Write laws symbolically 先寫符號式]
    D --> E[Substitute numbers 代入數字]
    E --> F{Units and limits OK? 單位極限合理?}
    F -->|No| C
    F -->|Yes| G[Interpret result 解釋結果]
```

上面嘅流程圖強調一個成日被忽略嘅步驟：符號式先行。先用符號推導到最後，先至代數字，好處係可以睇清答案點樣隨參數變化，例如周期正比於 $\sqrt{m/k}$ 呢種比例關係，代咗數字之後就完全睇唔到。比例思維喺實驗設計同工程估算入面比單一數字答案有用得多，因為佢話畀你聽邊個參數最值得量準、邊個改少少都無所謂。

The flowchart stresses a step that is often skipped: symbols first. Deriving symbolically to the end before inserting numbers reveals how the answer scales with parameters — for instance that a period is proportional to $\sqrt{m/k}$ — a relationship that vanishes once numbers are plugged in. Scaling reasoning is far more useful in experimental design and engineering estimation than a single numerical answer, because it tells you which parameter is worth measuring precisely and which barely matters.

## 五個核心心智模型 Five Core Mental Models

### 心智模型一：力改變運動，唔係維持運動

Newton 第一運動定律話，唔受淨力嘅物體會保持靜止或等速直線運動。呢句說話推翻咗日常直覺，因為日常世界充滿摩擦，推車唔推就會停，好似運動需要力去維持咁。真相係摩擦正正就係嗰個令車停低嘅力；抽走摩擦，物體唔需要任何力都可以永遠郁落去。慣性唔係一種力，而係物體抗拒速度改變嘅性質，質量就係佢嘅量度。

Newton's first law says an object under no net force stays at rest or moves in a straight line at constant speed. This overturns everyday intuition, because the everyday world is full of friction: stop pushing a cart and it stops, as if motion needed force to sustain it. In truth friction is exactly the force that stops the cart; remove friction and an object moves forever with no force at all. Inertia is not a force but the property of resisting changes in velocity, and mass is its measure.

第二定律將呢個想法量化：淨力等於質量乘加速度，或者更根本咁講，淨力等於動量嘅變化率。寫成向量式好重要，因為力嘅方向決定加速度嘅方向，唔係速度嘅方向；圓周運動入面速度大小不變但方向不停變，所以仍然有指向圓心嘅加速度。好多初學者嘅錯誤，都源於將「郁得快」同「加速緊」混為一談。

The second law quantifies the idea: net force equals mass times acceleration, or more fundamentally, net force equals the rate of change of momentum. Writing it as a vector equation matters, because force direction sets acceleration direction, not velocity direction; in circular motion the speed is constant while the direction changes continually, so there is still acceleration toward the centre. Many beginner errors come from confusing moving fast with accelerating.

$$
\sum \vec F = m\vec a = \frac{d\vec p}{dt}
$$

第三定律話作用力同反作用力大小相等、方向相反，但作用喺兩個唔同物體身上，所以唔會互相抵消。火箭向後噴氣、氣體向前推火箭；人行路時腳向後推地面、地面向前推人。邊個加速得勁，取決於質量比，唔係邊個「出力大啲」，因為一對作用反作用嘅大小永遠一樣。

The third law says action and reaction are equal in magnitude and opposite in direction, but they act on two different bodies, so they never cancel each other. A rocket pushes gas backward and the gas pushes the rocket forward; a walker pushes the ground backward and the ground pushes the walker forward. Who accelerates more depends on the mass ratio, not on who pushes harder, because an action–reaction pair always has equal magnitudes.

### 心智模型二：守恆量係會計學，能量唔會消失只會轉帳

能量守恆可以理解為一本嚴格嘅帳簿：動能、勢能、熱能、化學能、輻射能之間可以互相轉換，但總數不變。原稿寫嘅 $K+U+Q+W=\text{const}$ 要小心理解，熱同功係能量轉移嘅方式，唔係系統「擁有」嘅能量形式；系統擁有嘅係內能。分清「狀態量」同「過程量」，係熱力學唔混亂嘅第一步。

Energy conservation works like a strict ledger: kinetic, potential, thermal, chemical and radiant energy convert into one another, but the total never changes. The draft's shorthand $K+U+Q+W=\text{const}$ needs care, because heat and work are modes of energy transfer, not forms of energy a system possesses; what a system possesses is internal energy. Distinguishing state quantities from process quantities is the first step to not getting confused in thermodynamics.

$$
\Delta K + \Delta U + \Delta E_{\mathrm{th}} = W_{\mathrm{ext}} + Q_{\mathrm{in}}
$$

守恆律嘅威力在於佢唔理過程細節。一個滑梯有幾彎、摩擦有幾複雜，只要知起點高度同摩擦做咗幾多功，就知終點速度，唔使逐點解微分方程。動量守恆同角動量守恆都係同樣道理：碰撞入面內力幾複雜都好，總動量只受外力影響。識得揀守恆律而唔係硬解運動方程，係力學由繁入簡嘅竅門。

The power of a conservation law is that it ignores the details of the process. However curved a slide is and however complicated its friction, knowing the starting height and the work done by friction fixes the final speed, with no need to solve differential equations point by point. Momentum and angular momentum conservation work the same way: however complex the internal forces in a collision, total momentum responds only to external forces. Choosing a conservation law instead of grinding through equations of motion is the trick that makes mechanics simple.

守恆律背後仲有更深嘅結構：Noether 定理話，每一個連續對稱性都對應一條守恆律。時間平移對稱畀出能量守恆，空間平移對稱畀出動量守恆，旋轉對稱畀出角動量守恆。呢個觀點將看似獨立嘅定律統一成一條原則，亦解釋咗點解守恆律喺量子力學同相對論入面依然成立，雖然形式要改寫。

Behind conservation laws lies a deeper structure: Noether's theorem says every continuous symmetry corresponds to a conservation law. Time-translation symmetry gives energy conservation, space-translation symmetry gives momentum conservation, and rotational symmetry gives angular momentum conservation. This view unifies apparently separate laws into one principle and explains why conservation survives in quantum mechanics and relativity, even though its form must be rewritten.

### 心智模型三：波攜帶能量同資訊，疊加係佢嘅簽名

波係擾動嘅傳播，介質本身唔使跟住走：水面嘅波向前行，水分子只係喺原地附近打圈。波速、頻率同波長由 $v=f\lambda$ 連繫，呢條關係適用於聲波、水波、繩波以至電磁波，差別只在於邊個量由介質決定、邊個由波源決定。聲速由空氣嘅彈性同密度決定，頻率由聲源決定，波長就被兩者夾出嚟。

A wave is the propagation of a disturbance; the medium itself need not travel with it. A water wave moves forward while water molecules merely circle near their home positions. Wave speed, frequency and wavelength are linked by $v=f\lambda$, a relation that holds for sound, water waves, waves on strings and electromagnetic waves alike; what differs is which quantity the medium fixes and which the source fixes. The speed of sound is set by air's elasticity and density, the frequency by the source, and the wavelength is then forced by the two.

$$
v = f\lambda, \qquad \omega = 2\pi f, \qquad k = \frac{2\pi}{\lambda}
$$

疊加原理話，線性系統入面兩列波相遇時，總擾動係各自擾動嘅代數和，過咗之後各自繼續行，好似無事發生。干涉同繞射都係疊加嘅後果：雙縫實驗嘅明暗條紋，係無數路徑嘅波幅相加或相消嘅結果。呢個模型後來成為量子力學嘅核心，因為電子同光子嘅概率幅都係用同樣方式疊加。

The superposition principle says that when two waves meet in a linear system, the total disturbance is the algebraic sum of the individual disturbances, and afterwards each continues as if nothing happened. Interference and diffraction are both consequences of superposition: the bright and dark fringes of the double-slit experiment result from amplitudes from countless paths adding or cancelling. This model later became the heart of quantum mechanics, because probability amplitudes for electrons and photons add in exactly the same way.

共振係波同振盪系統相遇時嘅放大效應：驅動頻率接近系統固有頻率時，振幅可以大到驚人。盪鞦韆、樂器共鳴、收音機選台、橋樑被風吹到倒塌，背後都係同一機制。工程上共振既可以利用嚟放大訊號，亦必須避開嚟防止結構損壞，關鍵係知固有頻率喺邊同阻尼有幾大。

Resonance is the amplification that occurs when a wave or periodic drive meets an oscillating system near its natural frequency, where amplitudes can grow surprisingly large. Pumping a swing, the resonance of musical instruments, tuning a radio, and a bridge shaken apart by wind all share this mechanism. In engineering, resonance can be exploited to amplify signals or must be avoided to protect structures; the key is knowing where the natural frequency sits and how large the damping is.

### 心智模型四：場係真實嘅物理實體，電同磁係同一回事

Maxwell (1865) 將電同磁統一成電磁場，並預言電磁波以光速傳播，從而指出光本身就係電磁波。場嘅概念解決咗「超距作用」嘅困惑：電荷唔係隔空直接推另一個電荷，而係先改變周圍嘅場，另一個電荷再感受本地嘅場。場帶有能量同動量，可以獨立存在，電磁波就係場自己傳播嘅證據。

Maxwell (1865) unified electricity and magnetism into the electromagnetic field and predicted electromagnetic waves travelling at the speed of light, thereby identifying light itself as an electromagnetic wave. The field concept resolves the puzzle of action at a distance: a charge does not push another charge directly across empty space; it first alters the field around it, and the other charge responds to the local field. Fields carry energy and momentum and can exist independently, and electromagnetic waves are proof that the field propagates on its own.

$$
\nabla\cdot\vec E = \frac{\rho}{\varepsilon_0}, \qquad
\nabla\times\vec B - \mu_0\varepsilon_0\frac{\partial \vec E}{\partial t} = \mu_0 \vec J
$$

喺入門層次，唔使識向量微積分都可以掌握場嘅直覺：電場線由正電荷出發、入負電荷，線越密場越強；磁場線永遠閉合，因為自然界未發現磁單極。移動電荷受磁力 $\vec F=q\vec v\times\vec B$，方向永遠垂直於速度，所以磁力唔做功、只改變方向，呢一點解釋咗點解磁場可以彎曲粒子束但唔可以加速佢。

At introductory level one can grasp field intuition without vector calculus: electric field lines start on positive charges and end on negative ones, and denser lines mean a stronger field; magnetic field lines always close on themselves because no magnetic monopole has ever been found. A moving charge feels the magnetic force $\vec F=q\vec v\times\vec B$, always perpendicular to its velocity, so the magnetic force does no work and only changes direction, which is why magnetic fields can bend particle beams but cannot speed them up.

電磁感應係發電機同變壓器嘅基礎：穿過線圈嘅磁通量改變，就會感生電動勢。Faraday 定律入面嘅負號代表感生電流會反抗磁通量嘅改變，呢個反抗正正保證能量守恆，否則我哋就可以無中生有攞到電能。由水力發電到無線充電，全部都係呢條定律嘅應用，差別只係磁通量點樣變。

Electromagnetic induction underlies generators and transformers: when the magnetic flux through a coil changes, an electromotive force is induced. The minus sign in Faraday's law says the induced current opposes the change in flux, and that opposition is exactly what guarantees energy conservation; otherwise we could extract electrical energy from nothing. From hydroelectric power to wireless charging, everything is an application of this law, differing only in how the flux is made to change.

### 心智模型五：微觀世界係量子化同概率性嘅

Planck (1900) 為咗解釋黑體輻射，提出能量以 $E=hf$ 嘅一份份交換；Einstein (1905) 更進一步，話光本身就係一份份嘅光子，並用呢個想法解釋光電效應。Bohr (1913) 將量子化用喺原子軌道，成功預測氫光譜。呢段歷史顯示，量子概念唔係哲學偏好，而係被實驗數據逼出嚟嘅結論。

To explain blackbody radiation, Planck (1900) proposed that energy is exchanged in packets of $E=hf$; Einstein (1905) went further, saying light itself consists of packets called photons, and used the idea to explain the photoelectric effect. Bohr (1913) applied quantisation to atomic orbits and successfully predicted the hydrogen spectrum. This history shows that the quantum concept was not a philosophical preference but a conclusion forced by experimental data.

$$
E = hf = \frac{hc}{\lambda}, \qquad \lambda_{\mathrm{dB}} = \frac{h}{p}
$$

量子力學嘅概率性同擲骰子唔同：波函數嘅演化本身係確定性嘅，概率出現喺測量結果嗰度，而且概率幅可以干涉，呢點同經典概率完全唔同。Heisenberg (1927) 嘅不確定性原理話，位置同動量唔可以同時任意精確，呢個唔係儀器唔夠好，而係波嘅數學性質：一個局域化嘅波包必然由好多波長疊加而成。

Quantum probability differs from dice rolling: the wavefunction evolves deterministically, probability enters at measurement outcomes, and probability amplitudes can interfere, which classical probabilities never do. The uncertainty principle of Heisenberg (1927) says position and momentum cannot both be arbitrarily sharp; this is not instrument inadequacy but a mathematical property of waves, since a localised wave packet must be built from many wavelengths.

Pauli (1925) 嘅不相容原理話，兩個全同費米子唔可以佔據同一個量子態。呢條看似抽象嘅規則，解釋咗點解電子要逐層填入原子軌道、點解有元素周期表、點解固體有硬度、甚至點解白矮星唔會被自身重力壓扁。入門物理嘅魅力，就係一條微觀規則可以一路解釋到天文尺度嘅現象。

The exclusion principle of Pauli (1925) says two identical fermions cannot occupy the same quantum state. This seemingly abstract rule explains why electrons fill atomic orbitals shell by shell, why the periodic table exists, why solids are hard, and even why white dwarf stars are not crushed by their own gravity. The charm of introductory physics is that one microscopic rule can explain phenomena all the way up to astronomical scales.

```mermaid
mindmap
  root((Intro Physics 入門物理))
    Classical 經典
      Mechanics 力學
      Thermodynamics 熱學
      Electromagnetism 電磁學
      Optics 光學
    Modern 現代
      Relativity 相對論
      Quantum 量子
      Atomic 原子
      Nuclear 核物理
    Applications 應用
      Engineering 工程
      Technology 科技
      Medicine 醫學
```

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：經典定量子，界線喺邊度？

支持經典圖像嘅最強論證係：宏觀物體嘅行為完全符合 Newton 力學，橋樑、飛機、行星軌道嘅預測準確到令人放心，而且經典量有明確數值、軌跡可以連續追蹤。退相干理論仲指出，宏觀系統同環境不停糾纏，量子疊加極快被「洗走」，所以經典行為係量子力學喺大尺度嘅自然極限，唔需要額外假設。

The strongest argument for the classical picture is that macroscopic objects obey Newtonian mechanics beautifully: predictions for bridges, aircraft and planetary orbits are reassuringly accurate, and classical quantities have definite values with continuously trackable trajectories. Decoherence theory adds that macroscopic systems are constantly entangled with their environment, so quantum superpositions are washed out extremely fast; classical behaviour is thus the natural large-scale limit of quantum mechanics, needing no extra assumption.

支持量子圖像嘅最強論證係：經典物理喺原子尺度徹底失敗，佢預言原子會輻射能量而塌縮、黑體輻射會喺紫外發散、光電效應唔應該有截止頻率，全部同實驗矛盾。量子力學唔單止修補呢啲失敗，仲預測咗隧穿、糾纏、激光呢啲經典世界完全想像唔到嘅現象，而且預測精度係所有科學理論之中最高嘅一類。

The strongest argument for the quantum picture is that classical physics fails completely at atomic scales: it predicts atoms should radiate and collapse, blackbody radiation should diverge in the ultraviolet, and the photoelectric effect should have no threshold frequency, all contradicting experiment. Quantum mechanics not only repairs these failures but predicts tunnelling, entanglement and lasers — phenomena unimaginable classically — with a precision among the highest of any scientific theory.

今日嘅共識唔係二揀一，而係「對應原理」：量子理論喺大量子數、宏觀尺度必須還原到經典結果。分歧真正未解決嘅部分，係測量問題——波函數幾時、點樣由疊加變成單一結果，哥本哈根、多世界、退相干等詮釋至今未有實驗可以完全裁決。承認未解，本身就係科學誠實嘅一部分。

Today's consensus is not either-or but the correspondence principle: quantum theory must reduce to classical results at large quantum numbers and macroscopic scales. The genuinely unresolved part of the disagreement is the measurement problem — when and how the wavefunction passes from superposition to a single outcome — where Copenhagen, many-worlds and decoherence interpretations still lack a decisive experiment. Admitting what is unresolved is itself part of scientific honesty.

### 根本分歧二：Newton 嘅絕對時空定 Einstein 嘅相對時空？

支持 Newton 絕對時空嘅最強論證係日常經驗同工程實用性：所有人嘅時鐘睇落行得一樣快，長度唔會因為郁動而改變，GPS 以外嘅絕大部分工程用絕對時空完全夠準。佢嘅數學亦簡單得多，三維空間加一維時間，唔需要四維時空幾何。一個理論如果喺佢嘅適用範圍內既簡單又準確，就有資格繼續用。

The strongest argument for Newton's absolute space and time is everyday experience and engineering practicality: everyone's clocks appear to tick alike, lengths do not change with motion, and outside GPS almost all engineering is accurate enough with absolute spacetime. Its mathematics is also far simpler — three dimensions of space plus one of time, with no four-dimensional geometry. A theory that is both simple and accurate within its domain deserves to keep being used.

支持 Einstein 相對時空嘅最強論證係實驗：Michelson–Morley 實驗測唔到以太風，粒子加速器入面高速粒子嘅壽命被時間膨脹拉長，GPS 衛星時鐘每日要修正相對論效應先至定位準確。光速不變唔係約定，而係 Maxwell 方程同實驗共同逼出嚟嘅結論；接受佢，就必須接受同時性係相對嘅、時空係一個整體。

The strongest argument for Einstein's relative spacetime is experimental: the Michelson–Morley experiment found no ether wind, fast particles in accelerators live longer through time dilation, and GPS satellite clocks need daily relativistic corrections to position accurately. The constancy of light speed is not a convention but a conclusion forced jointly by Maxwell's equations and experiment; accepting it means accepting that simultaneity is relative and spacetime is a single whole.

廣義相對論再行前一步，話重力唔係力而係時空彎曲，呢個圖像預測咗水星近日點進動、光線彎曲、重力波，全部被證實。但喺弱重力、低速度嘅極限，佢還原到 Newton 引力，所以兩者唔係敵人，而係適用範圍唔同嘅地圖。揀邊張地圖，取決於你要嘅精度同你身處嘅環境。

General relativity goes one step further, treating gravity not as a force but as curved spacetime, a picture that predicted Mercury's perihelion precession, light bending and gravitational waves, all confirmed. Yet in the weak-gravity, low-speed limit it reduces to Newtonian gravity, so the two are not enemies but maps with different domains. Which map to choose depends on the precision you need and the environment you are in.

### 根本分歧三：決定論定概率，世界係咪寫好晒劇本？

支持決定論嘅最強論證嚟自 Laplace 嘅思想實驗：如果知道宇宙每一粒粒子嘅位置同動量，又知道所有定律，原則上就可以計算過去同未來。經典力學嘅方程確實係決定性嘅，畀定初始條件，軌跡唯一；行星運動幾千年嘅預測成功，顯示呢種決定論喺宏觀世界非常可靠。混沌系統嘅不可預測，只係初始條件量唔準嘅實際限制，唔係定律本身隨機。

The strongest argument for determinism comes from Laplace's thought experiment: knowing every particle's position and momentum plus all the laws, one could in principle compute past and future. Classical equations are indeed deterministic — given initial conditions, the trajectory is unique — and millennia of successful planetary prediction show this determinism is highly reliable macroscopically. The unpredictability of chaotic systems is only the practical limit of imprecise initial conditions, not randomness in the laws themselves.

支持根本概率性嘅最強論證嚟自量子實驗：放射性衰變嘅個別時刻原則上不可預測，雙縫實驗嘅單個落點不可預測，Bell 不等式實驗排除咗一大類「隱變量」決定論解釋。Heisenberg 不確定性唔係量度技術問題，而係自然本身唔畀粒子同時擁有精確位置同動量。如果微觀定律本身係概率性嘅，宏觀決定論就只係統計平均嘅表象。

The strongest argument for fundamental probability comes from quantum experiments: individual radioactive decay times are unpredictable in principle, single landing spots in the double-slit experiment are unpredictable, and Bell-inequality experiments exclude a large class of hidden-variable deterministic explanations. Heisenberg uncertainty is not a measurement-technology problem; nature itself does not grant particles simultaneously precise position and momentum. If microscopic laws are intrinsically probabilistic, macroscopic determinism is only the appearance of statistical averaging.

呢場分歧嘅現況係：實用層面兩邊都贏，宏觀工程用決定論、微觀技術用概率論，各自喺自己地盤無敵。哲學層面未有定論，因為多世界詮釋保留咗波函數演化嘅決定論，而哥本哈根詮釋接受測量嘅根本隨機。對初學者最重要嘅，係分清三種「唔確定」：量唔準、混沌敏感、量子概率，三者成因完全唔同。

The current state of this disagreement is that both sides win practically: macroscopic engineering uses determinism, microscopic technology uses probability, and each is unbeatable on its own turf. Philosophically it remains open, because many-worlds preserves deterministic wavefunction evolution while Copenhagen accepts fundamental randomness at measurement. For beginners the crucial skill is distinguishing three kinds of uncertainty — measurement imprecision, chaotic sensitivity, and quantum probability — whose causes are entirely different.

```mermaid
graph LR
    A[Classical 經典] -->|low speed 低速| B[Newton]
    A -->|small scale 微觀| C[Quantum 量子]
    B -->|near light speed 近光速| D[Relativity 相對論]
    C -->|relativistic quantum| E[Quantum field theory 量子場論]
    D --> E
```

## 十個深度問題 Ten Deep Questions

1. 為什麼月球繞地球運行而唔跌落地面？ / Why does the Moon orbit the Earth instead of falling to the ground?
2. 為什麼太空入面傳唔到聲音，但可以傳無線電？ / Why can sound not travel in space while radio can?
3. 簡諧振子嘅周期點樣由 $m\ddot x=-kx$ 推導出嚟？ / How is the simple harmonic period derived from $m\ddot x=-kx$?
4. 為什麼光速係速度上限，唔係技術限制？ / Why is the speed of light a limit of nature rather than of technology?
5. 地球磁場點樣由地核嘅液態鐵對流產生？ / How does convection of liquid iron in the core generate Earth's magnetic field?
6. 黑體輻射功率點解正比於 $T^4$？ / Why is blackbody radiated power proportional to $T^4$?
7. 量子隧穿點解令掃描隧穿顯微鏡可以睇到原子？ / Why does quantum tunnelling let a scanning tunnelling microscope image atoms?
8. 光纖訊號點解比銅線衰減低咁多？ / Why do fibre-optic signals attenuate so much less than signals in copper?
9. 兩個電子點解唔可以佔據同一個量子態？ / Why can two electrons not occupy the same quantum state?
10. 雪櫃嘅性能係數大過一，點解唔違反能量守恆？ / Why does a refrigerator coefficient of performance above one not violate energy conservation?

上面十題唔係背誦題，而係診斷題：每一題都針對一個常見誤解。月球其實不停「跌向」地球，只係橫向速度令佢不停錯過地面；雪櫃 COP 大過一，係因為佢搬運熱量而唔係製造冷量。答唔出某一題，通常代表嗰個心智模型未建立好，應該返去重讀對應章節，而唔係死記答案句子。

The ten questions above are diagnostic, not recitation: each targets a common misconception. The Moon is in fact continually falling toward Earth, but its sideways velocity makes it continually miss the ground; a refrigerator COP above one is possible because it moves heat rather than manufacturing cold. Being unable to answer one usually means that mental model is not yet built, and the remedy is re-reading the relevant section rather than memorising an answer sentence.

```mermaid
sequenceDiagram
    participant S as Student 學生
    participant Q as Question 問題
    participant M as Model 模型
    S->>Q: Predict first 先預測
    Q->>M: Test against law 用定律檢驗
    M-->>S: Revise intuition 修訂直覺
    S->>Q: New case 新情境再試
```

## 五個深度探討 Five Deep Dives

### Deep Dive 1：力學 Mechanics

力學嘅完整工具箱包括運動學、動力學、能量法、動量法同轉動。運動學只描述點樣郁，唔問點解；動力學用力解釋加速度；能量法同動量法就繞過過程細節，直接連繫初末狀態。熟練嘅解題者會先判斷邊種方法最省力：知距離唔知時間就用能量，知時間唔知距離就用衝量，碰撞就用動量，呢種選擇本身就係物理判斷。

The complete mechanics toolbox includes kinematics, dynamics, energy methods, momentum methods and rotation. Kinematics only describes how things move without asking why; dynamics explains acceleration through force; energy and momentum methods bypass process details and connect initial and final states directly. A skilled problem solver first judges which method costs least effort: energy when distance is known but not time, impulse when time is known but not distance, momentum for collisions — and that choice is itself physical judgement.

轉動係力學最容易被低估嘅部分。力矩、轉動慣量、角動量分別對應力、質量、動量，方程形式幾乎一樣，但轉動慣量取決於質量分佈，同一質量做成實心球同空心球，滾落斜面嘅速度就唔同。花式滑冰選手收埋手臂轉得快啲，係角動量守恆；陀螺唔跌，係角動量方向抗拒改變。呢啲現象用平移直覺完全解釋唔到，必須用向量角動量。

Rotation is the most underestimated part of mechanics. Torque, moment of inertia and angular momentum correspond to force, mass and momentum, with nearly identical equation forms, but moment of inertia depends on mass distribution: the same mass as a solid sphere and as a hollow sphere rolls down an incline at different speeds. A figure skater spins faster by pulling in her arms through angular momentum conservation; a gyroscope resists falling because angular momentum direction resists change. Translational intuition cannot explain these phenomena; vector angular momentum is required.

振盪同流體將力學推向更廣嘅應用。簡諧運動係所有穩定平衡附近小振盪嘅通用模型，由鐘擺、分子振動到電路振盪都係同一條方程。流體力學入面，連續性方程講質量守恆，Bernoulli 方程講能量守恆，兩者解釋咗機翼升力嘅一部分同水管變窄時流速加快嘅現象。識得喺新情境認出舊方程，係物理學遷移能力嘅表現。

Oscillations and fluids extend mechanics to wider applications. Simple harmonic motion is the universal model for small oscillations near any stable equilibrium, from pendulums and molecular vibrations to circuit oscillations, all obeying the same equation. In fluid mechanics the continuity equation expresses mass conservation and Bernoulli's equation expresses energy conservation; together they explain part of wing lift and why flow speeds up where a pipe narrows. Recognising old equations in new settings is the hallmark of transferable physical understanding.

$$
\tau = I\alpha, \qquad L = I\omega, \qquad P + \tfrac12\rho v^2 + \rho g h = \text{const}
$$

### Deep Dive 2：熱力學 Thermodynamics

熱力學研究大量粒子嘅集體行為，溫度、壓力、內能都係統計概念，單個分子無「溫度」可言。第一定律係能量守恆嘅熱學版本：內能改變等於吸熱加外界做功。第二定律就引入方向性：熱自發由高溫流向低溫，孤立系統熵永不減少。第一定律話乜嘢唔可能，第二定律話乜嘢唔會自發發生，兩者缺一不可。

Thermodynamics studies the collective behaviour of many particles; temperature, pressure and internal energy are statistical concepts, and a single molecule has no temperature. The first law is energy conservation in thermal form: change in internal energy equals heat absorbed plus work done on the system. The second law adds direction: heat flows spontaneously from hot to cold, and the entropy of an isolated system never decreases. The first law says what is impossible, the second says what will not happen spontaneously, and both are indispensable.

$$
\Delta U = Q + W, \qquad \Delta S \ge \frac{Q_{\mathrm{rev}}}{T}
$$

熱機效率有上限，Carnot 效率 $1-T_c/T_h$ 只取決於兩個熱源溫度，同工質同設計無關，呢個係第二定律最實際嘅後果。雪櫃同熱泵係熱機嘅逆運行，用功將熱由冷處搬去熱處，性能係數可以大過一，因為搬運嘅熱量唔係由功「變」出嚟嘅。理解呢一點，就唔會再將 COP 大過一誤會成永動機。

Heat-engine efficiency has a ceiling: the Carnot efficiency $1-T_c/T_h$ depends only on the two reservoir temperatures, not on the working substance or design, and this is the most practical consequence of the second law. Refrigerators and heat pumps run engines in reverse, using work to move heat from cold to hot, and their coefficient of performance can exceed one because the moved heat is not converted from the work. Understanding this prevents mistaking a COP above one for a perpetual-motion machine.

熵嘅微觀解釋將熱力學同概率連起嚟：宏觀狀態對應嘅微觀狀態越多，熵越大，系統自發走向熵大狀態，只係因為嗰啲狀態數量上佔絕對多數。Boltzmann 嘅 $S=k\ln\Omega$ 刻喺佢嘅墓碑上，係物理學最深刻嘅方程之一。時間箭頭、生命維持低熵要靠進食同排熱，全部都同呢條方程有關。

The microscopic interpretation of entropy connects thermodynamics with probability: the more microscopic states correspond to a macroscopic state, the larger its entropy, and systems move spontaneously toward high-entropy states simply because those states are overwhelmingly more numerous. Boltzmann's $S=k\ln\Omega$, carved on his tombstone, is among the deepest equations in physics. The arrow of time, and the fact that life maintains low entropy only by eating and expelling heat, both trace back to this equation.

### Deep Dive 3：電磁學 Electromagnetism

電磁學由 Coulomb 定律開始：電荷之間嘅力同距離平方成反比，形式同萬有引力一樣，但強好多而且有正負。Gauss 定律將電場同包圍電荷連起嚟，喺對稱情境可以極快求出場。電勢係能量觀點，電壓就係單位電荷嘅能量差，電路分析入面用電壓往往比用力方便得多，因為能量係標量，唔使處理方向。

Electromagnetism begins with Coulomb's law: the force between charges falls with the inverse square of distance, the same form as gravitation but far stronger and with both signs. Gauss's law connects the electric field to enclosed charge and yields fields very quickly in symmetric situations. Electric potential is the energy viewpoint — voltage is energy difference per unit charge — and circuit analysis usually prefers voltage to force because energy is a scalar and needs no direction handling.

電路嘅兩條 Kirchhoff 定律分別係電荷守恆同能量守恆：節點電流總和為零，迴路電壓總和為零。電阻串聯相加、並聯倒數相加，都可以由呢兩條定律推導，唔使死記。電容器儲存電場能量、電感儲存磁場能量，兩者同電阻組合就產生充放電時間常數同振盪，係所有電子學嘅基礎。

Kirchhoff's two circuit laws are charge conservation and energy conservation respectively: currents at a node sum to zero, voltages around a loop sum to zero. Series resistances adding directly and parallel resistances adding reciprocally both follow from these laws and need not be memorised. Capacitors store electric-field energy and inductors store magnetic-field energy; combined with resistors they produce charging time constants and oscillations, the foundation of all electronics.

磁學嘅核心係運動電荷同電流產生磁場，磁場再對運動電荷施力。Ampère 定律同 Faraday 定律合埋 Maxwell 嘅位移電流修正，就完整描述電磁場點樣互相生成並以光速傳播。電磁波譜由無線電到伽馬射線，全部係同一種波，只係頻率唔同；可見光只係其中極窄嘅一小段，人類嘅眼睛恰好演化到對嗰段敏感。

The core of magnetism is that moving charges and currents produce magnetic fields, which in turn exert forces on moving charges. Ampère's law and Faraday's law, completed by Maxwell's displacement-current correction, fully describe how electric and magnetic fields generate each other and propagate at light speed. The electromagnetic spectrum from radio to gamma rays is all one kind of wave differing only in frequency; visible light is a very narrow slice of it, and human eyes happen to have evolved sensitivity to that slice.

```mermaid
graph LR
    A[Radio 無線電] --> B[Microwave 微波]
    B --> C[Infrared 紅外]
    C --> D[Visible 可見光]
    D --> E[Ultraviolet 紫外]
    E --> F[X-ray X射線]
    F --> G[Gamma 伽馬]
```

### Deep Dive 4：波動與光學 Waves and Optics

幾何光學將光當直線，用反射定律同 Snell 折射定律處理鏡同透鏡，喺波長遠細過器具尺寸時非常準確。全反射係光纖嘅原理：光喺高折射率纖芯入面以大角度入射，完全反射返入去，沿住纖維傳播，損耗極低。近視眼鏡、相機鏡頭、望遠鏡，全部係幾何光學嘅設計問題，核心係控制光線匯聚嘅位置。

Geometrical optics treats light as straight rays, handling mirrors and lenses with the reflection law and Snell's law of refraction, and is very accurate when the wavelength is far smaller than the apparatus. Total internal reflection is the principle of optical fibre: light inside the high-index core striking at a large angle reflects completely back inside and propagates along the fibre with extremely low loss. Spectacles, camera lenses and telescopes are all geometrical-optics design problems whose core is controlling where rays converge.

波動光學處理波長尺度嘅現象：干涉、繞射、偏振。雙縫條紋間距 $\Delta y=\lambda L/d$ 將微觀波長放大成肉眼可量嘅距離，係量度波長嘅精密方法。薄膜干涉解釋肥皂泡同油膜嘅彩色，繞射極限決定顯微鏡同望遠鏡嘅分辨能力上限。偏振就揭示光係橫波，電場方向有意義，呢點同聲波係縱波形成對比。

Wave optics handles wavelength-scale phenomena: interference, diffraction and polarisation. Double-slit fringe spacing $\Delta y=\lambda L/d$ magnifies a microscopic wavelength into an eye-measurable distance and is a precise way to measure wavelength. Thin-film interference explains the colours of soap bubbles and oil films, and the diffraction limit sets the resolving-power ceiling of microscopes and telescopes. Polarisation reveals that light is a transverse wave whose electric-field direction matters, in contrast to sound as a longitudinal wave.

聲波同水波提醒我哋，波需要介質定唔需要，取決於波嘅性質：機械波需要介質，所以太空無聲；電磁波係場嘅振盪，真空都可以傳播。聲速喺空氣約每秒三百四十三米，喺水中快四倍幾，喺鋼入面更快，因為介質越硬擾動傳得越快。Doppler 效應將波源運動轉成頻率改變，救護車聲調變化、天文學嘅紅移、醫學超聲波測血流都係同一原理。

Sound and water waves remind us that whether a wave needs a medium depends on its nature: mechanical waves need one, hence no sound in space, while electromagnetic waves are oscillations of a field and propagate through vacuum. Sound travels at about 343 metres per second in air, over four times faster in water, and faster still in steel, because stiffer media transmit disturbances faster. The Doppler effect converts source motion into frequency change; the changing pitch of an ambulance, astronomical redshift, and medical ultrasound blood-flow measurement are all the same principle.

```mermaid
stateDiagram-v2
    [*] --> Incident: ray arrives 光線到達
    Incident --> Reflected: reflection 反射
    Incident --> Refracted: refraction 折射
    Incident --> Absorbed: absorption 吸收
    Refracted --> Transmitted: exits medium 穿出介質
    Reflected --> [*]
    Transmitted --> [*]
    Absorbed --> [*]
```

### Deep Dive 5：現代物理 Modern Physics

相對論改變咗時間同空間嘅概念：運動時鐘行得慢、運動尺縮短、質量同能量等價 $E=mc^2$。呢啲效應喺日常速度細到量唔到，但喺粒子加速器、GPS、核反應入面就係主角。光速上限唔係工程限制，而係時空結構本身嘅性質：加速一個有質量物體接近光速所需能量趨向無限，所以永遠到唔到。

Relativity changed the concepts of time and space: moving clocks run slow, moving rulers contract, and mass and energy are equivalent through $E=mc^2$. These effects are unmeasurably small at everyday speeds but take centre stage in particle accelerators, GPS and nuclear reactions. The light-speed limit is not an engineering constraint but a property of spacetime structure itself: the energy needed to accelerate a massive object toward light speed grows without bound, so it can never arrive.

原子物理將量子概念變成具體圖像：電子佔據離散能級，躍遷時吸收或發射特定頻率嘅光子，形成元素獨有嘅光譜指紋。激光係受激輻射嘅放大，半導體係能帶理論嘅應用，晶體管同太陽能電池都建基於此。現代電子同能源科技，骨子裏全部係應用量子力學，唔識量子就唔明點解呢啲器件work。

Atomic physics turns quantum concepts into concrete pictures: electrons occupy discrete energy levels and absorb or emit photons of specific frequencies when jumping between them, forming each element's unique spectral fingerprint. Lasers amplify stimulated emission, and semiconductors apply band theory, underlying transistors and solar cells alike. Modern electronics and energy technology are, at bottom, applied quantum mechanics; without quantum theory one cannot understand why these devices work.

核物理同粒子物理將尺度再推細：原子核由質子中子組成，結合能解釋核裂變同核聚變點解釋放巨大能量，太陽就係靠聚變發光。標準模型用夸克同輕子加四種基本作用描述已知物質，重力係唯一未被量子化嘅作用。入門課唔要求掌握呢啲理論嘅數學，但要知佢哋存在、知邊啲問題未解，先至唔會將物理學誤會成已經完成嘅學科。

Nuclear and particle physics push the scale smaller still: nuclei consist of protons and neutrons, and binding energy explains why fission and fusion release enormous energy, with the Sun shining by fusion. The Standard Model describes known matter with quarks, leptons and four fundamental interactions, gravity being the only one not yet quantised. An introductory course does not demand the mathematics of these theories, but students should know they exist and which questions remain open, lest they mistake physics for a finished subject.

```mermaid
graph TD
    A[Planck 1900] --> B[Blackbody 黑體]
    C[Einstein 1905] --> D[Photon 光子]
    E[Rutherford 1911] --> F[Nucleus 原子核]
    G[Bohr 1913] --> H[Quantised atom 量子原子]
    I[Heisenberg 1927] --> J[Uncertainty 不確定性]
    K[Schrödinger 1926] --> L[Wave equation 波方程]
    B --> M[Modern physics 現代物理]
    D --> M
    F --> M
    H --> M
    J --> M
    L --> M
```

## 十題詳解 Ten Worked Solutions

### 詳解 1：月球軌道速度

月球唔跌落地面，唔係因為無重力，而係因為佢橫向速度夠快，重力提供嘅向心加速度啱啱令軌跡彎成圓。將萬有引力等於向心力需求，就可以解出軌道速度；代入地球質量同地月距離，得到約每秒一公里，同觀測一致。國際太空站同所有衛星都係同一原理，只係半徑細啲、速度快啲。

The Moon does not fall to the ground not because gravity is absent, but because its sideways speed is fast enough that the centripetal acceleration gravity provides bends its path exactly into a circle. Setting gravitation equal to the centripetal requirement gives the orbital speed; inserting Earth's mass and the Earth–Moon distance yields about one kilometre per second, matching observation. The International Space Station and all satellites use the same principle, with smaller radius and higher speed.

$$
\frac{GMm}{r^2}=\frac{mv^2}{r}\;\Rightarrow\;v=\sqrt{\frac{GM}{r}}=\sqrt{\frac{6.674\times10^{-11}\times5.97\times10^{24}}{3.844\times10^{8}}}\approx1.02\times10^{3}\ \mathrm{m/s}
$$

用呢個速度計周期，$T=2\pi r/v\approx2.37\times10^{6}$ 秒，即約二十七點四日，同月球繞地球一周嘅恆星月吻合。呢個計算嘅美妙之處，係完全唔需要知月球質量，因為佢喺方程兩邊約走咗；軌道速度只由中心天體質量同半徑決定，呢點對所有衛星都成立。

With this speed the period is $T=2\pi r/v\approx2.37\times10^{6}$ seconds, about 27.4 days, matching the sidereal month. The beauty of the calculation is that the Moon's mass is never needed because it cancels from both sides; orbital speed depends only on the central body's mass and the radius, a fact true for every satellite.

### 詳解 2：太空無聲與聲波波長

聲音係介質壓力嘅縱波振盪，無介質就無嘢可以振盪，所以真空傳唔到聲；無線電係電磁波，係場嘅振盪，真空反而係佢傳播最快嘅環境。太空人喺艙外要靠無線電通訊，爆炸場面喺真空入面應該係寂靜嘅，電影加聲效只係藝術加工。

Sound is a longitudinal pressure oscillation of a medium; with no medium there is nothing to oscillate, so vacuum cannot carry sound. Radio is an electromagnetic wave, an oscillation of fields, and vacuum is actually where it travels fastest. Astronauts outside a spacecraft must communicate by radio, and an explosion in vacuum should be silent; film sound effects are artistic licence.

$$
\lambda=\frac{v}{f}=\frac{343\ \mathrm{m/s}}{440\ \mathrm{Hz}}\approx0.78\ \mathrm{m}
$$

上面計嘅係標準音 A 喺空氣中嘅波長，約七十八厘米，同樂器尺寸同數量級，呢個唔係巧合：樂器共鳴腔嘅大小正正要同目標波長匹配。頻率加倍，波長減半，所以高音樂器普遍細過低音樂器，由短笛到低音大提琴嘅尺寸梯度就係波長梯度。

The calculation gives the wavelength of concert A in air, about 78 centimetres, the same order as instrument sizes, and that is no coincidence: a resonating cavity must match its target wavelength. Doubling frequency halves wavelength, so high-pitched instruments are generally smaller than low-pitched ones; the size gradient from piccolo to double bass is a wavelength gradient.

### 詳解 3：簡諧振子周期推導

質量 $m$ 連住彈簧常數 $k$ 嘅彈簧，回復力 $F=-kx$，運動方程係 $m\ddot x=-kx$。試解 $x=A\cos(\omega t)$，求兩次導數得 $\ddot x=-\omega^2x$，代入方程要求 $\omega^2=k/m$。周期 $T=2\pi/\omega$，於是得到經典結果，而且振幅唔出現喺答案入面，呢個係簡諧運動等時性嘅來源。

A mass $m$ on a spring of constant $k$ feels the restoring force $F=-kx$, giving the equation of motion $m\ddot x=-kx$. Trying the solution $x=A\cos(\omega t)$ and differentiating twice gives $\ddot x=-\omega^2x$; substituting requires $\omega^2=k/m$. With period $T=2\pi/\omega$ the classic result follows, and amplitude does not appear in the answer, which is the source of isochronism in simple harmonic motion.

$$
T=2\pi\sqrt{\frac{m}{k}}=2\pi\sqrt{\frac{0.50}{200}}=2\pi(0.050)\approx0.314\ \mathrm{s},\qquad f\approx3.18\ \mathrm{Hz}
$$

數字例子入面質量半公斤、彈簧每米二百牛頓，周期約零點三一秒。留意比例：質量變四倍，周期只變兩倍；彈簧硬四倍，周期減半。鐘擺周期 $2\pi\sqrt{L/g}$ 係同一結構，質量甚至完全唔出現，所以伽利略觀察到鐘擺等時性，後來先有擺鐘嘅發明。

In the numerical example, a half-kilogram mass on a 200 newton-per-metre spring has a period of about 0.314 seconds. Note the scaling: quadrupling mass only doubles the period, while quadrupling stiffness halves it. The pendulum period $2\pi\sqrt{L/g}$ has the same structure with mass absent entirely, which is why Galileo's observation of pendulum isochronism later led to the pendulum clock.

### 詳解 4：拋體射程與最高點

拋體運動可以分解成水平等速同垂直自由落體兩個獨立運動，呢個分解係 Newton 方程分量獨立性嘅直接後果。初速每秒二十米、仰角三十度，水平分量約每秒十七點三米，垂直分量每秒十米。飛行時間由垂直運動決定，射程就係水平速度乘飛行時間。

Projectile motion decomposes into horizontal uniform motion and vertical free fall, two independent motions, a direct consequence of the independence of components in Newton's equations. With initial speed 20 metres per second at 30 degrees, the horizontal component is about 17.3 metres per second and the vertical component 10 metres per second. Flight time is set by the vertical motion, and range is horizontal speed times flight time.

$$
R=\frac{v_0^2\sin2\theta}{g}=\frac{400\times\sin60^\circ}{9.8}\approx35.3\ \mathrm{m},\qquad
H=\frac{(v_0\sin\theta)^2}{2g}=\frac{100}{19.6}\approx5.10\ \mathrm{m}
$$

四十五度射程最遠只喺無空氣阻力、落點同起點同高時成立；有阻力時最佳角度細過四十五度，呢個係標槍同高爾夫球運動員要面對嘅現實。公式嘅適用條件同公式本身同等重要，考試同工程都係咁，寫低假設先至係完整答案。

Maximum range at 45 degrees holds only without air resistance and with landing at launch height; with drag the optimal angle is smaller, a reality javelin throwers and golfers face. A formula's conditions of validity matter as much as the formula itself, in examinations and engineering alike, and stating assumptions is part of a complete answer.

### 詳解 5：能量法與摩擦功

兩公斤物體由五米高滑落，無摩擦時重力勢能全部變動能，速度約每秒九點九米，同質量無關。如果摩擦做咗負二十焦耳功，動能就少二十焦耳，速度降到約每秒八點八米。能量法嘅好處係唔使知斜面形狀同摩擦力點樣隨位置變，只需要總功。

A two-kilogram object sliding down from five metres converts all gravitational potential energy into kinetic energy without friction, reaching about 9.9 metres per second regardless of mass. If friction does minus twenty joules of work, kinetic energy is twenty joules less and the speed drops to about 8.8 metres per second. The advantage of the energy method is needing neither the slope shape nor how friction varies with position, only the total work.

$$
mgh+W_f=\tfrac12mv^2\;\Rightarrow\;98-20=78=\tfrac12(2)v^2\;\Rightarrow\;v=\sqrt{78}\approx8.83\ \mathrm{m/s}
$$

留意摩擦功變成熱能，總能量無消失，只係由機械能轉帳去熱能帳戶。過山車設計就係不斷做呢種帳目：最高點儲勢能，之後動能勢能互換，摩擦同空氣阻力慢慢扣數，所以第二個山丘永遠矮過第一個，唔係設計失誤而係能量守恆嘅要求。

Note that friction work becomes thermal energy; total energy does not vanish but transfers from the mechanical account to the thermal account. Roller-coaster design is continuous bookkeeping of this kind: potential energy stored at the first peak, kinetic and potential exchanging thereafter, friction and drag slowly deducting, so the second hill is always lower than the first — not a design flaw but a requirement of energy conservation.

### 詳解 6：碰撞動量守恆

一公斤小車以每秒四米撞向靜止嘅三公斤小車並黏埋一齊，動量守恆畀出共同速度每秒一米。碰撞前動能八焦耳，碰撞後只有二焦耳，唔見咗嘅六焦耳變成變形、熱同聲。完全非彈性碰撞動量守恆但動能唔守恆，呢個對比係初學者最常混淆嘅地方。

A one-kilogram cart moving at four metres per second strikes a stationary three-kilogram cart and sticks; momentum conservation gives a common speed of one metre per second. Kinetic energy falls from eight joules before to two joules after, the missing six joules becoming deformation, heat and sound. Perfectly inelastic collisions conserve momentum but not kinetic energy, a contrast beginners most often confuse.

$$
m_1v_1=(m_1+m_2)v'\;\Rightarrow\;v'=\frac{1\times4}{4}=1.0\ \mathrm{m/s},\qquad
K_i=8\ \mathrm{J},\;K_f=2\ \mathrm{J}
$$

汽車安全設計正正利用呢個原理：潰縮區延長碰撞時間、將動能轉成變形能，減少乘客承受嘅衝量率。安全帶同氣囊唔係令動量改變消失，而係將同樣嘅動量改變攤長到更長時間，令平均力下降。物理學喺呢度直接連到救命嘅工程決策。

Car safety design exploits exactly this principle: crumple zones extend collision time and convert kinetic energy into deformation energy, reducing the rate of impulse on passengers. Seatbelts and airbags do not make the momentum change disappear; they spread the same momentum change over a longer time so the average force falls. Here physics connects directly to life-saving engineering decisions.

### 詳解 7：串聯電路與功率

十二伏電源接四歐姆同八歐姆串聯電阻，總電阻十二歐姆，電流一安培。兩個電阻分壓分別係四伏同八伏，功率分別係四瓦同八瓦，總和十二瓦等於電源輸出。串聯分壓正比於電阻，呢個係電壓分配器嘅原理，感測器讀數電路日日都用。

A twelve-volt supply across four-ohm and eight-ohm resistors in series sees twelve ohms total and drives one ampere. The resistors drop four volts and eight volts respectively, dissipating four watts and eight watts, totalling twelve watts equal to the supply output. Series voltage divides in proportion to resistance, the principle of the voltage divider used daily in sensor readout circuits.

$$
I=\frac{V}{R_1+R_2}=\frac{12}{12}=1.0\ \mathrm{A},\qquad P_1=I^2R_1=4\ \mathrm{W},\qquad P_2=I^2R_2=8\ \mathrm{W}
$$

如果兩個電阻改為並聯，電壓相同、電流分配，總電阻變成約二點六七歐姆，總功率升到五十四瓦。串聯定並聯唔係背誦題，而係由 Kirchhoff 定律即場推導；識推導嘅人唔怕記錯，因為每一步都有守恆律把關。

If the two resistors are reconnected in parallel, voltage is shared and current divides; total resistance becomes about 2.67 ohms and total power rises to 54 watts. Series versus parallel is not a memorisation item but a live derivation from Kirchhoff's laws; those who can derive need not fear misremembering, because a conservation law guards every step.

### 詳解 8：黑體輻射與 Stefan–Boltzmann 定律

Stefan (1879) 由實驗發現，黑體輻射功率正比於絕對溫度四次方，後來 Planck 嘅量子理論由第一原理推導出同一結果。室溫三百開爾文嘅表面，每平方米輻射約四百五十九瓦；但佢同時吸收環境輻射，淨輻射要睇溫差。呢個四次方關係令輻射喺高溫時急劇變重要，爐膛同恆星表面都由輻射主導。

Stefan (1879) found experimentally that blackbody radiated power is proportional to the fourth power of absolute temperature, a result Planck's quantum theory later derived from first principles. A surface at room temperature, 300 kelvin, radiates about 459 watts per square metre, but it simultaneously absorbs environmental radiation, so net radiation depends on the temperature difference. The fourth-power law makes radiation grow dramatically important at high temperature, dominating furnaces and stellar surfaces.

$$
P=\sigma AT^4=5.67\times10^{-8}\times0.010\times300^4\approx4.59\ \mathrm{W}
$$

面積零點零一平方米嘅表面輻射約四點六瓦；如果環境係二百九十開爾文，淨輻射每平方米約五十八瓦，呢個數字解釋點解晴朗夜晚地面冷卻得快、點解保溫瓶要鍍銀減少輻射。紅外測溫槍就係量度呢種輻射反推溫度，疫情期間嘅額溫槍同天文學量恆星溫度用嘅係同一物理。

A surface of 0.010 square metres radiates about 4.59 watts; against a 290-kelvin environment the net radiation is about 58 watts per square metre, explaining why the ground cools quickly on clear nights and why vacuum flasks are silvered to cut radiation. Infrared thermometers measure this radiation to infer temperature; forehead thermometers during the pandemic and astronomers measuring stellar temperatures use the same physics.

### 詳解 9：光電效應與光子能量

波長五百納米嘅綠光光子，能量約二點四八電子伏特。照射逸出功二點零電子伏特嘅金屬，電子最大動能就係零點四八電子伏特。光強增加只會令更多電子逸出，唔會令單個電子動能增加；頻率低過截止值，幾光都無電子，呢個係經典波動理論解釋唔到、光子圖像一語道破嘅現象。

A green photon of wavelength 500 nanometres carries about 2.48 electron-volts. Striking a metal of work function 2.0 electron-volts, it ejects electrons with maximum kinetic energy 0.48 electron-volts. Increasing intensity only ejects more electrons, not faster ones; below the threshold frequency, no electrons emerge however bright the light — a phenomenon classical wave theory cannot explain and the photon picture settles in one stroke.

$$
E=\frac{hc}{\lambda}=\frac{1240\ \mathrm{eV\,nm}}{500\ \mathrm{nm}}=2.48\ \mathrm{eV},\qquad
K_{\max}=hf-\phi=0.48\ \mathrm{eV}
$$

$hc\approx1240$ 電子伏特納米係值得記住嘅換算常數，令光子能量計算變成心算。太陽能電池嘅能隙選擇、光電感測器嘅波長響應、夜視儀嘅材料，全部都係圍繞呢條方程做設計：光子能量要啱啱夠跨過能隙，多出嘅部分多數變熱浪費。

The conversion constant $hc\approx1240$ electron-volt nanometres is worth remembering because it turns photon-energy calculations into mental arithmetic. Solar-cell band-gap choice, photodetector wavelength response and night-vision materials are all designed around this equation: photon energy should just exceed the gap, since the excess mostly wastes as heat.

### 詳解 10：雪櫃性能係數與能量帳目

雪櫃性能係數定義為搬走嘅熱除以輸入功。COP 等於三、輸入功一百瓦，代表每秒由冷藏室搬走三百焦耳熱，連同功嘅一百焦耳，總共四百焦耳排去廚房。COP 大過一唔違反守恆，因為三百焦耳熱本身存在，雪櫃只係搬運工，唔係製造商。

A refrigerator's coefficient of performance is heat removed divided by work input. A COP of three with one hundred watts of input means three hundred joules per second are removed from the cabinet, and together with the hundred joules of work, four hundred joules are rejected into the kitchen. COP above one violates no conservation law, because the three hundred joules of heat already exist; the refrigerator is a mover, not a manufacturer.

$$
\mathrm{COP}=\frac{Q_c}{W}=3\;\Rightarrow\;Q_c=300\ \mathrm{J/s},\qquad Q_h=Q_c+W=400\ \mathrm{J/s}
$$

可逆 Carnot 雪櫃喺冷端二百六十開爾文、熱端三百開爾文時，COP 上限係 $260/(300-260)=6.5$，真實雪櫃做到三已經唔差。熱泵供暖用同一原理將室外熱搬入室內，所以同一度電可以搬到幾倍嘅熱量，係寒冷地區節能供暖嘅首選，背後全部係第二定律嘅帳目。

A reversible Carnot refrigerator between 260 kelvin and 300 kelvin has a COP ceiling of $260/(300-260)=6.5$, so a real refrigerator achieving three is respectable. Heat-pump heating uses the same principle to move outdoor heat indoors, so one unit of electricity moves several units of heat, making it the energy-saving heating choice in cold regions — all of it bookkeeping under the second law.

```mermaid
flowchart LR
    A[Cold cabinet 冷藏室] -->|Qc removed 搬走熱| B[Refrigerator 雪櫃]
    C[Work input 輸入功] --> B
    B -->|Qh rejected 排出熱| D[Kitchen 廚房]
```

## 總結與自學建議 Summary and Study Advice

學完呢科，應該帶走嘅唔係公式表，而係四種眼光：用守恆律睇過程、用場睇相互作用、用波睇資訊傳播、用尺度判斷邊套理論適用。遇到新現象，先問系統係乜、乜嘢守恆、能量點轉帳、數量級幾大，呢四問答到，通常已經理解咗一半。剩低一半，就係落手計同做實驗。

What students should carry away is not a formula sheet but four ways of seeing: processes through conservation laws, interactions through fields, information transfer through waves, and theory choice through scale. Facing a new phenomenon, ask what the system is, what is conserved, how energy is transferred, and what the orders of magnitude are; answering those four questions usually means half the understanding is done. The other half is calculating and experimenting.

自學材料方面，Halliday、Resnick 與 Walker 嘅教材以概念清晰同例題豐富見稱，OpenStax 嘅免費教材適合預算有限嘅讀者，Young 與 Freedman 嘅大學物理則數學要求較高。揀一本跟到底，比同時翻五本更有效；每章做題之前先合埋書講一次核心概念，講唔出就係未明，呢個自我檢測比做多十題更慳時間。

For self-study materials, the text by Halliday, Resnick and Walker is known for clear concepts and rich examples, the free OpenStax texts suit readers on a limited budget, and Young and Freedman's university physics demands more mathematics. Following one book to the end beats flipping through five at once; before doing a chapter's problems, close the book and state its core ideas aloud — if you cannot, you have not understood, and that self-test saves more time than ten extra problems.

物理學最後嘅教訓係謙遜同好奇並存：Newton 力學統治咗二百年，仍然喺原子尺度讓位；量子力學精確到十幾位小數，測量問題仍然未解。入門課嘅終點唔係「學完物理」，而係知道地圖嘅邊界喺邊、邊度寫住未知，並且對走入嗰啲未知保持興趣。呢種態度，比任何一條公式都耐用。

The final lesson of physics is humility and curiosity together: Newtonian mechanics reigned for two centuries yet yields at atomic scales; quantum mechanics is precise to many decimal places yet its measurement problem remains open. The end of an introductory course is not having finished physics, but knowing where the map's edges lie, where it is marked unknown, and staying interested in walking into that unknown. That attitude outlasts any single formula.

## References 參考文獻

- Newton, I. (1687). *Philosophiæ Naturalis Principia Mathematica*. London: Royal Society.
- Stefan, J. (1879). Über die Beziehung zwischen der Wärmestrahlung und der Temperatur. *Sitzungsberichte der Akademie der Wissenschaften in Wien*, 79, 391–428.
- Maxwell, J. C. (1865). A dynamical theory of the electromagnetic field. *Philosophical Transactions of the Royal Society*, 155, 459–512.
- Planck, M. (1900). Zur Theorie des Gesetzes der Energieverteilung im Normalspectrum. *Verhandlungen der Deutschen Physikalischen Gesellschaft*, 2, 237–245.
- Einstein, A. (1905). Über einen die Erzeugung und Verwandlung des Lichtes betreffenden heuristischen Gesichtspunkt. *Annalen der Physik*, 17, 132–148.
- Bohr, N. (1913). On the constitution of atoms and molecules. *Philosophical Magazine*, 26, 1–25.
- Pauli, W. (1925). Über den Zusammenhang des Abschlusses der Elektronengruppen im Atom mit der Komplexstruktur der Spektren. *Zeitschrift für Physik*, 31, 765–783.
- Heisenberg, W. (1927). Über den anschaulichen Inhalt der quantentheoretischen Kinematik und Mechanik. *Zeitschrift für Physik*, 43, 172–198.
- Halliday, D., Resnick, R., & Walker, J. (2014). *Fundamentals of Physics* (10th ed.). Wiley.
- Young, H. D., & Freedman, R. A. (2020). *University Physics with Modern Physics* (15th ed.). Pearson.
- Urone, P. P., & Hinrichs, R. (2022). *College Physics 2e*. OpenStax, Rice University.

