# PHYS 2022 — Modern Physics 現代物理

> Phase 1 BSc Foundation | HKUST PHYS 2022 | Relativity, quantum, atomic, nuclear

現代物理不是把古典物理推翻後另起爐灶，而是劃清古典概念的適用邊界：當速度接近光速、作用量接近普朗克常數、或能量足以改變粒子種類時，時間、軌道與確定性這些日常直覺必須重新定義。本科把狹義相對論、量子起源、薛丁格方程、原子物理與核及粒子物理放在同一條主線上，讓學生看到同一組守恆律如何跨越不同尺度仍然成立。
Modern physics does not discard classical physics and start again; it identifies the boundaries within which classical concepts apply. When speeds approach the speed of light, actions approach Planck's constant, or energies become large enough to change particle species, everyday intuitions about time, trajectories, and certainty must be redefined. This course places special relativity, the origins of quantum theory, the Schrödinger equation, atomic physics, and nuclear and particle physics on a single thread, showing how the same conservation laws survive across very different scales.

學習本課最有效的次序，是先掌握每個模型回答甚麼問題、依賴甚麼假設、在哪個極限退回古典結果，然後才背公式。相對論處理慣性系之間的變換，量子力學處理測量結果的機率分佈，原子與核物理則把這些框架應用到束縛態與衰變。只記結論而不檢查極限與單位，往往會在新情境中把公式用錯。
The most effective order for learning this subject is to ask what question each model answers, what assumptions it depends on, and in which limit it returns to the classical result, before memorising formulae. Relativity deals with transformations between inertial frames, quantum mechanics with probability distributions for measurement outcomes, and atomic and nuclear physics apply those frameworks to bound states and decays. Memorising conclusions without checking limits and units is a reliable way to misuse a formula in a new situation.

## 雙語關鍵概念表 Bilingual Key Concepts

| 中文概念 | English concept | 核心關係 Core relation | 物理意義 Physical meaning |
|---|---|---|---|
| 光速不變 | Invariance of light speed | $c=2.998\times10^8\ \mathrm{m\,s^{-1}}$ | 所有慣性系量得同一真空光速 |
| 勞侖茲因子 | Lorentz factor | $\gamma=1/\sqrt{1-v^2/c^2}$ | 時間膨脹與能量放大的共同因子 |
| 時間膨脹 | Time dilation | $\Delta t=\gamma\Delta\tau$ | 運動時鐘在實驗室系走得較慢 |
| 長度收縮 | Length contraction | $L=L_0/\gamma$ | 沿運動方向的同時測量長度縮短 |
| 同時性的相對性 | Relativity of simultaneity | $\Delta t'=-\gamma v\Delta x/c^2$ | 空間分離事件的先後依參考系而定 |
| 四維動量 | Four-momentum | $p^\mu=(E/c,\mathbf p)$ | 能量與動量合併為洛倫茲向量 |
| 質能關係 | Mass-energy relation | $E^2=p^2c^2+m^2c^4$ | 靜質量是能量的一種形式 |
| 黑體輻射 | Blackbody radiation | $B_\nu(T)$ 普朗克定律 | 能量量子化解決紫外災難 |
| 光子 | Photon | $E=h\nu=pc$ | 電磁場的量子，零靜質量 |
| 功函數 | Work function | $K_{\max}=h\nu-\phi$ | 電子逃出金屬表面所需最少能量 |
| 康普頓散射 | Compton scattering | $\Delta\lambda=\lambda_C(1-\cos\theta)$ | 光子與電子作相對論性彈性碰撞 |
| 玻爾模型 | Bohr model | $E_n=-13.6\,\mathrm{eV}/n^2$ | 角動量量子化給出氫原子能級 |
| 德布羅意波長 | de Broglie wavelength | $\lambda=h/p$ | 物質粒子亦呈波動性 |
| 波函數 | Wavefunction | $|\psi|^2$ 為機率密度 | 複振幅的模平方給出機率 |
| 不確定性原理 | Uncertainty principle | $\Delta x\Delta p\ge\hbar/2$ | 共軛量不能同時任意精確 |
| 薛丁格方程 | Schrödinger equation | $i\hbar\partial_t\psi=\hat H\psi$ | 非相對論量子態的時間演化 |
| 量子隧穿 | Quantum tunnelling | $T\sim e^{-2\kappa L}$ | 波函數在經典禁區指數衰減而非歸零 |
| 零點能 | Zero-point energy | $E_0=\hbar\omega/2$ | 諧振子基態仍有不可消除的能量 |
| 精細結構 | Fine structure | 自旋—軌道耦合 | 相對論修正分裂氫原子能級 |
| 受激輻射 | Stimulated emission | 愛因斯坦 $B$ 係數 | 雷射放大的微觀機制 |
| 結合能 | Binding energy | $B=[Zm_p+Nm_n-M]c^2$ | 核子束縛後質量虧損對應的能量 |
| 放射性衰變 | Radioactive decay | $N=N_0e^{-\lambda t}$ | 單核隨機、整體呈指數律 |
| 核裂變與聚變 | Fission and fusion | 每核子結合能曲線 | 向鐵附近移動釋放能量 |
| 標準模型 | Standard Model | 夸克、輕子、規範玻色子 | 描述強、弱、電磁相互作用 |

上表的作用不是供背誦，而是建立翻譯詞彙與量綱檢查的起點：例如 $\gamma$ 無量綱、$\hbar$ 的單位是焦耳秒、結合能必須除以核子數才可跨核比較。閱讀英文教材時若能即時把術語對回中文概念與公式，理解速度會明顯提高。
The purpose of the table is not memorisation but a starting point for vocabulary and dimensional checks: $\gamma$ is dimensionless, $\hbar$ has units of joule-seconds, and binding energy must be divided by nucleon number before different nuclei can be compared. Reading English textbooks becomes much faster when each term can be mapped immediately to a Chinese concept and a formula.

## 五個核心心智模型 Five Core Mental Models

### 心智模型 1：時空幾何取代絕對時間

愛因斯坦（Einstein, 1905）提出兩個公設：物理定律在所有慣性系形式相同，真空光速與光源及觀察者運動無關。由此推出的不是「時間變慢了」這類口號，而是事件間隔的幾何結構：不同觀察者對時間與空間的切分不同，但時空間隔保持不變。把問題畫在時空圖上，先標事件、再問哪個時鐘量度固有時間，通常比套公式更不易出錯。
Einstein (1905) proposed two postulates: the laws of physics take the same form in all inertial frames, and the vacuum speed of light is independent of the motion of source and observer. What follows is not the slogan that "time slows down" but a geometric structure for intervals between events: observers slice spacetime into time and space differently, while the spacetime interval remains invariant. Drawing events on a spacetime diagram and asking which clock measures proper time is usually more reliable than substituting into formulae blindly.

$$
c^2\Delta\tau^2=c^2\Delta t^2-\Delta x^2-\Delta y^2-\Delta z^2,\qquad \gamma=\frac{1}{\sqrt{1-\beta^2}},\ \beta=\frac{v}{c}
$$

固有時間 $\Delta\tau$ 是沿世界線隨身時鐘讀到的時間；實驗室測得的 $\Delta t$ 較長，正是因為它把兩個不同地點的同步時鐘讀數相減。理解這一點後，雙生子佯謬便不再神秘：兩條世界線連接同一對事件，但固有時間長度可以不同，轉向的一方世界線較短。
Proper time $\Delta\tau$ is what a clock carried along a worldline reads; the laboratory $\Delta t$ is longer because it subtracts readings of synchronised clocks at two different places. Once this is understood, the twin paradox stops being mysterious: two worldlines can join the same pair of events yet have different proper-time lengths, with the traveller who turns around having the shorter one.

### 心智模型 2：量子是交換能量的單位，波是機率振幅

普朗克（Planck, 1900）為擬合黑體譜引入能量量子 $E=h\nu$，愛因斯坦把量子化從物質振子推廣到輻射本身，解釋光電效應的閾值頻率與瞬時發射。德布羅意（de Broglie, 1924）反過來把波長 $\lambda=h/p$ 賦予物質粒子，戴維森與革末的電子繞射實驗隨後證實電子確實干涉。波粒二象性不是粒子「有時是波、有時是粒」，而是傳播由振幅疊加描述、探測以離散事件發生。
Planck (1900) introduced energy quanta $E=h\nu$ to fit the blackbody spectrum, and Einstein extended quantisation from material oscillators to radiation itself, explaining the threshold frequency and prompt emission in the photoelectric effect. De Broglie (1924) in turn assigned a wavelength $\lambda=h/p$ to material particles, and electron diffraction experiments by Davisson and Germer soon confirmed that electrons interfere. Wave-particle duality does not mean a particle is sometimes a wave and sometimes a particle; propagation is described by superposed amplitudes, while detection occurs as discrete events.

$$
E=h\nu=\hbar\omega,\qquad p=\frac{h}{\lambda}=\hbar k,\qquad \lambda_C=\frac{h}{m_ec}=2.426\times10^{-12}\ \mathrm{m}
$$

康普頓（Compton, 1923）的散射實驗把光子動量測得清清楚楚：X 射線波長移位只依散射角而定，與入射波長無關，正如光子與近自由電子作彈性碰撞。這是量子假說由「能量記帳技巧」變成「光子是真實粒子」的關鍵證據。
Compton's (1923) scattering experiment measured photon momentum directly: the X-ray wavelength shift depends only on scattering angle, not on incident wavelength, exactly as expected for an elastic collision between a photon and a nearly free electron. This was key evidence that the quantum hypothesis had become the statement that photons are real particles, not merely an energy bookkeeping device.

### 心智模型 3：束縛態即駐波，能級即邊界條件的篩選

玻爾（Bohr, 1913）假設電子只能佔據角動量為 $\hbar$ 整數倍的軌道，躍遷時輻射光子，從而算出氫光譜的里德伯公式。現代圖像保留了「離散能級」而捨棄「確定軌道」：束縛波函數必須在無窮遠衰減並滿足邊界條件，只有特定能量容許非平凡解，如同琴弦只有特定駐波模式。無限深勢阱、諧振子與氫原子三個可解模型，展示了能級間距如何隨勢能形狀而變。
Bohr (1913) assumed electrons occupy only orbits whose angular momentum is an integer multiple of $\hbar$, radiating photons when they jump between them, and thereby derived the Rydberg formula for hydrogen. The modern picture keeps discrete levels but abandons definite orbits: a bound wavefunction must decay at infinity and satisfy boundary conditions, and only particular energies admit non-trivial solutions, just as a string admits only particular standing-wave modes. The infinite well, harmonic oscillator, and hydrogen atom show how level spacing depends on the shape of the potential.

$$
E_n=-\frac{13.6\ \mathrm{eV}}{n^2}\ (\text{hydrogen}),\qquad E_n=\frac{n^2\pi^2\hbar^2}{2mL^2}\ (\text{infinite well}),\qquad E_n=\left(n+\tfrac12\right)\hbar\omega\ (\text{oscillator})
$$

三式對照極具啟發：庫侖勢能級向上擠密並收斂到電離限，勢阱能級間距隨 $n$ 增大，諧振子則等距。光譜學家由譜線間距反推勢能形狀，原理正在於此；分子振動譜近似等距、電子譜向高能擠密，都是同一邏輯。
Comparing the three formulae is instructive: Coulomb levels crowd together towards the ionisation limit, well levels spread further apart as $n$ grows, and oscillator levels are equally spaced. Spectroscopists infer the shape of a potential from line spacings by exactly this logic; nearly equal molecular vibrational spacings and crowding electronic levels are instances of the same principle.

### 心智模型 4：不確定性是傅里葉性質，不是儀器粗糙

海森堡（Heisenberg, 1927）的不確定性關係常被誤解為「測量擾動了粒子」。更深的來源是波包的傅里葉結構：空間上愈局域的波包，需要愈寬的波數分佈來合成，於是動量分佈必然愈寬。即使不做任何測量，一個製備好的量子態本身就同時帶有位置與動量的統計散佈，$\Delta x$ 與 $\Delta p$ 是標準差而非誤差棒。
Heisenberg's (1927) uncertainty relation is often misread as "measurement disturbs the particle". Its deeper origin is the Fourier structure of wave packets: a packet localised in space requires a broad spread of wave numbers to synthesise, so its momentum distribution must be broad. Even without any measurement, a prepared quantum state carries statistical spreads in position and momentum; $\Delta x$ and $\Delta p$ are standard deviations, not error bars.

$$
\Delta x\,\Delta p\ge\frac{\hbar}{2},\qquad \Delta E\,\Delta t\ge\frac{\hbar}{2}\ \text{(lifetime--linewidth form)}
$$

這條關係直接給出零點能：把粒子壓進勢阱寬度 $L$，動量散佈至少約 $\hbar/L$，動能不可能為零。它也解釋激發態譜線的自然寬度——壽命愈短，能量愈不確定。把不確定性當作估算工具，往往能在一分鐘內得到數量級正確的答案。
The relation immediately yields zero-point energy: confining a particle to a well of width $L$ forces a momentum spread of order $\hbar/L$, so kinetic energy cannot vanish. It also explains the natural width of spectral lines from excited states: shorter lifetime means less definite energy. Used as an estimation tool, uncertainty often gives the correct order of magnitude within a minute.

### 心智模型 5：對稱性決定守恆律，尺度決定有效理論

諾特（Noether, 1918）證明每個連續對稱性對應一條守恆律：時間平移給出能量守恆，空間平移給出動量守恆，轉動給出角動量守恆。現代物理的進展很大程度是發現新的對稱性——規範對稱性給出電磁、弱與強相互作用的結構。同時，每個理論都有適用尺度：薛丁格方程是非相對論有效理論，狄拉克方程加入相對論與自旋，量子場論再允許粒子產生與湮滅。
Noether (1918) proved that every continuous symmetry corresponds to a conservation law: time translation gives energy conservation, space translation momentum, and rotation angular momentum. Much of modern physics is the discovery of new symmetries, with gauge symmetry structuring the electromagnetic, weak, and strong interactions. At the same time every theory has a domain of validity: the Schrödinger equation is a non-relativistic effective theory, the Dirac equation adds relativity and spin, and quantum field theory further allows particle creation and annihilation.

$$
i\hbar\frac{\partial\psi}{\partial t}=\hat H\psi,\qquad \hat H=-\frac{\hbar^2}{2m}\nabla^2+V(\mathbf r)
$$

判斷用哪個理論，先比較特徵能量與靜質量 $mc^2$、特徵作用量與 $\hbar$、速度與 $c$。化學鍵能約電子伏特，遠小於電子靜質量 511 keV，故薛丁格方程足夠；核反應以 MeV 計，必須計入質量虧損；粒子對撞以 GeV 計，則非量子場論不可。
To choose a theory, compare characteristic energy with rest mass $mc^2$, characteristic action with $\hbar$, and speed with $c$. Chemical bond energies of order electron-volts are far below the electron rest mass of 511 keV, so the Schrödinger equation suffices; nuclear reactions involve MeV and require mass defects; particle collisions at GeV demand quantum field theory.

```mermaid
mindmap
  root((Modern Physics))
    Relativity
      Lorentz transform
      Four-momentum
      Mass-energy
    Quantum origins
      Blackbody
      Photoelectric
      Compton
      Bohr atom
    Wave mechanics
      Schrodinger equation
      Uncertainty
      Tunnelling
    Atomic
      Hydrogen spectra
      Spin and Pauli
      Lasers
    Nuclear and particle
      Binding energy
      Decay laws
      Standard Model
```

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧 1：波函數是實在，還是知識的編碼？

哥本哈根詮釋一方最強的論證是操作性與簡潔性：波函數完整預測一切測量統計，貝爾不等式的違反又排除了局域隱變量，繼續追問「測量前電子在哪」可能問了一個自然界不回答的問題。玻爾強調實驗裝置與現象不可分割，互補性不是含糊其辭，而是承認位置與動量屬於互斥的實驗安排。
The strongest argument for the Copenhagen interpretation is operational completeness and economy: the wavefunction predicts all measurement statistics, violation of Bell inequalities excludes local hidden variables, and asking where the electron was before measurement may pose a question nature does not answer. Bohr stressed that phenomenon and apparatus are inseparable; complementarity is not vagueness but the recognition that position and momentum belong to mutually exclusive experimental arrangements.

多世界詮釋一方最強的論證是動力學的統一：若薛丁格演化永遠線性、從不坍縮，測量只是系統與觀察者糾纏，分支各自包含一個確定的記錄，無需額外的坍縮公設或觀察者特權。埃弗雷特（Everett, 1957）的相對態方案把「機率從何而來」轉化為分支權重問題，雖然玻恩規則的推導至今仍有爭議，但它避免了兩套演化定律並存的不一致。
The strongest argument for the many-worlds interpretation is dynamical unity: if Schrödinger evolution is always linear and never collapses, measurement is merely entanglement between system and observer, each branch containing a definite record, with no extra collapse postulate or privileged observer. Everett's (1957) relative-state proposal turns the origin of probability into a question about branch weights; although derivation of the Born rule remains contested, it avoids the inconsistency of two coexisting evolution laws.

兩派對實驗預測一致，分歧在於何謂滿意的解釋：是要求理論只談可觀測量，還是要求本體論圖像連續一致。退相干理論說明宏觀疊加為何迅速變得不可觀測，卻不自動選出單一結果，因此「退相干已解決測量問題」是過強的宣稱，學生應分辨它解決了哪一部分。
Both camps agree on experimental predictions; they differ on what counts as a satisfactory explanation, whether theory should speak only of observables or provide a continuous ontological picture. Decoherence explains why macroscopic superpositions rapidly become unobservable, but does not by itself select a single outcome, so claiming that decoherence has solved the measurement problem overstates the case, and students should identify exactly which part it solves.

### 根本分歧 2：隱變量與實在論——玻姆力學對 $\psi$-認識論觀點

玻姆力學一方最強的論證是它提供了一個與量子預測完全一致、卻有確定粒子軌跡的理論，證明「量子力學必然非實在」並不成立。玻姆（Bohm, 1952）的導引方程讓粒子位置永遠確定，波函數扮演導引場；代價是非局域性——多粒子導引速度即時依賴全體構型，這與貝爾定理要求的非局域性一致，而非額外缺陷。
The strongest argument for Bohmian mechanics is that it supplies a theory agreeing with all quantum predictions while retaining definite particle trajectories, proving that quantum mechanics need not be anti-realist. Bohm's (1952) guidance equation keeps particle positions always definite, with the wavefunction acting as a guiding field; the price is nonlocality, since many-particle guidance velocities depend instantaneously on the whole configuration, which matches the nonlocality Bell's theorem requires rather than being an extra defect.

$\psi$-認識論一方最強的論證來自 PBR 定理等結果：在若干合理假設下，不同波函數不能只是同一實在狀態的不同知識，否則會預測到量子力學禁止的結果。換言之，波函數至少部分是「實在的」（$\psi$-ontic），把它純粹看作主觀信念難以維持。支持者因此認為，應接受量子態是物理的，而非回到古典式的隱藏軌跡。
The strongest argument on the $\psi$-epistemic side comes from results such as the PBR theorem: under reasonable assumptions, distinct wavefunctions cannot merely be different knowledge of the same underlying reality, or they would predict outcomes quantum mechanics forbids. In other words the wavefunction is at least partly ontic, and treating it as purely subjective belief is hard to sustain. Supporters conclude that the quantum state should be accepted as physical rather than replaced by classical-style hidden trajectories.

這場分歧的教學價值在於顯示貝爾（Bell, 1964）定理的精確含義：被排除的是「局域」與「實在」的合取，而非單獨任何一項。放棄局域性可保留軌跡，放棄實在論可保留局域性敘事，兩條路都有代價，實驗本身不替我們選哲學。
The pedagogical value of this disagreement is that it displays the precise meaning of Bell's (1964) theorem: what is excluded is the conjunction of locality and realism, not either alone. Abandon locality and trajectories survive; abandon realism and a local narrative survives; both routes carry costs, and experiment alone does not choose our philosophy for us.

### 根本分歧 3：自然界根本上是決定論的，還是隨機的？

決定論一方最強的論證是薛丁格演化本身完全決定：給定初始波函數，未來波函數唯一確定，隨機性只出現在測量公設。玻姆力學與多世界都展示了決定論的底層動力學可以重現表觀隨機，因此「量子力學證明宇宙擲骰子」是把詮釋當成定理。愛因斯坦反對的正是不可約的隨機性，而非量子預測本身。
The strongest argument for determinism is that Schrödinger evolution itself is fully deterministic: given the initial wavefunction, the future wavefunction is uniquely fixed, and randomness enters only through the measurement postulate. Both Bohmian mechanics and many-worlds show that deterministic underlying dynamics can reproduce apparent randomness, so claiming quantum mechanics proves the universe throws dice mistakes an interpretation for a theorem. Einstein objected to irreducible randomness, not to quantum predictions themselves.

隨機性一方最強的論證是貝爾實驗與無訊號條件的結合：任何決定論模型若要重現關聯，必須是非局域的或放棄測量獨立性，這些代價使「不可約隨機」成為較經濟的本體論。放射性衰變的指數律在極高精度下成立，單核衰變時刻無任何已知前兆，支持把機率視為自然的基本成分而非無知的標誌。
The strongest argument for fundamental randomness combines Bell experiments with no-signalling: any deterministic model reproducing the correlations must be nonlocal or abandon measurement independence, costs that make irreducible chance the more economical ontology. The exponential decay law holds to high precision with no known precursor for individual nuclear decays, supporting probability as a basic ingredient of nature rather than a mark of ignorance.

對本科學習而言，務實結論是分清三層：演化方程決定論、測量結果機率性、詮釋層面未定。考試與實驗設計只需要前兩層；把第三層說成已定論，無論倒向哪邊，都是學術上的不誠實。
For undergraduate purposes the practical conclusion separates three layers: deterministic evolution equations, probabilistic measurement outcomes, and an unsettled interpretive layer. Examinations and experimental design need only the first two; presenting the third as settled, in either direction, is academically dishonest.

```mermaid
flowchart TD
    A[Quantum predictions] --> B{Bell inequalities violated}
    B --> C[Exclude local hidden variables]
    C --> D[Keep realism: Bohmian nonlocal guidance]
    C --> E[Keep unitary evolution: many-worlds branches]
    C --> F[Operational view: Copenhagen complementarity]
    D --> G[Same statistics]
    E --> G
    F --> G
```

## 十個深度問題 Ten Deep Questions

以下問題按「相對論—量子起源—波動力學—應用」排列，每題都要求寫出假設、推導與極限檢查，而非只報數字。建議先獨立作答，再對照後面的詳解，特別留意自己在哪一步偷用了古典直覺。
The questions below run from relativity through quantum origins and wave mechanics to applications, and each demands stated assumptions, derivation, and limit checks rather than a bare number. Attempt them independently before reading the solutions, noting especially where you smuggled in classical intuition.

1. 大氣層頂產生的 $\mu$ 子靜止壽命僅 $2.2\ \mu\mathrm{s}$，卻大量到達地面；用時間膨脹與長度收縮兩種觀點定量解釋，並指出兩者為何不矛盾。
2. 光電效應中光強加倍而頻率不變時，截止電壓與光電流各如何變化？為何古典波動理論無法同時解釋閾值與瞬時性？
3. 推導康普頓移位公式，說明為何移位與入射波長無關，並估算可見光的相對移位以解釋為何日常看不到此效應。
4. 玻爾模型對氫精確、對氦基態能量誤差明顯，原因何在？電子—電子排斥與屏蔽如何修正有效核電荷？
5. 由 $E_n=-13.6/n^2$ eV 推導萊曼系波長，計算萊曼 $\alpha$ 與系限，並說明巴耳末系為何出現在可見光區。
6. 為何波函數必須平方可積且歸一化？平面波 $e^{ikx}$ 不滿足此條件時，物理學家如何處理散射態？
7. 對高斯波包 $\psi\propto e^{-x^2/a^2}$ 計算 $\Delta x$ 與 $\Delta p$，驗證它飽和不確定性下限，並解釋參數 $a$ 的意義。
8. 無限深勢阱能級為何正比於 $n^2$ 而非 $n$？若勢阱寬度加倍，基態能量與躍遷波長如何改變？
9. 由不確定性原理估算諧振子零點能，並與精確值 $\hbar\omega/2$ 比較，說明為何基態動能與勢能各佔一半。
10. 量子隧穿電流為何對勢壘寬度指數敏感？掃描隧穿顯微鏡如何利用此敏感性達到原子級解析度，又受哪些噪聲限制？

```mermaid
timeline
    title Modern physics milestones
    1900 : Planck quanta for blackbody
    1905 : Einstein relativity and photon
    1913 : Bohr hydrogen atom
    1923 : Compton scattering
    1924 : de Broglie matter waves
    1926 : Schrodinger wave equation
    1927 : Uncertainty and Dirac equation
    1932 : Neutron discovered
    1964 : Bell theorem and quark model
```

## Deep Dive 1：狹義相對論——變換、能量與應用

勞侖茲變換是本課第一組必須熟練的方程：沿 $x$ 方向以速度 $v$ 運動的參考系中，事件座標按 $\gamma$ 混合時間與空間。低速極限 $\beta\ll1$ 時 $\gamma\approx1+\beta^2/2$，變換退回伽利略變換，古典力學是相對論的近似而非對手。速度合成公式保證任何有質量物體不能加速到 $c$，因為 $\gamma$ 在 $v\to c$ 時發散，所需動能趨向無窮。
The Lorentz transformation is the first set of equations to master: in a frame moving at speed $v$ along $x$, event coordinates mix time and space through $\gamma$. In the low-speed limit $\beta\ll1$, $\gamma\approx1+\beta^2/2$ and the transformation reduces to the Galilean one, so classical mechanics is an approximation to relativity, not its rival. Velocity addition guarantees no massive object reaches $c$, because $\gamma$ diverges as $v\to c$ and the required kinetic energy grows without bound.

$$
x'=\gamma(x-vt),\qquad t'=\gamma\left(t-\frac{vx}{c^2}\right),\qquad u'_x=\frac{u_x-v}{1-u_xv/c^2}
$$

能量—動量關係 $E^2=p^2c^2+m^2c^4$ 統一了光子（$m=0$，$E=pc$）與慢速粒子（展開得 $E\approx mc^2+p^2/2m$）。粒子物理用不變質量由衰變產物的能量動量反推母粒子，$J/\psi$ 與希格斯玻色子的發現都依賴此法。全球定位系統衛星時鐘同時受狹義相對論（運動變慢）與廣義相對論（高空重力勢使時鐘變快）影響，淨修正約每日數十微秒，不修正定位誤差將以公里計累積。
The energy-momentum relation $E^2=p^2c^2+m^2c^4$ unifies photons ($m=0$, $E=pc$) and slow particles (expanding to $E\approx mc^2+p^2/2m$). Particle physics uses invariant mass to reconstruct parent particles from decay products, the method behind discoveries from the $J/\psi$ to the Higgs boson. GPS satellite clocks are affected both by special relativity, moving clocks running slow, and general relativity, higher gravitational potential making them run fast, a net correction of tens of microseconds per day without which positioning errors would accumulate at kilometre scale.

```mermaid
sequenceDiagram
    participant Lab
    participant Muon
    Lab->>Muon: Created at 10 km altitude
    Note over Lab: Lab frame: lifetime dilated by gamma
    Note over Muon: Muon frame: atmosphere contracted
    Muon->>Lab: Reaches ground detector
    Lab->>Lab: Both frames agree on the event
```

## Deep Dive 2：量子起源——黑體、光子、物質波

黑體輻射的古典瑞利—金斯定律在短波長發散，普朗克假設振子能量以 $h\nu$ 為單位交換後得到與實驗完美吻合的譜形。值得強調的是，普朗克本人起初視量子為計算技巧；是愛因斯坦在光電效應中主張輻射本身量子化，密立根（Millikan, 1916）精密測量截止電壓對頻率的斜率，證實斜率正是 $h/e$，才使光子圖像站穩。
The classical Rayleigh-Jeans law for blackbody radiation diverges at short wavelengths, while Planck's assumption that oscillators exchange energy in units of $h\nu$ yields a spectrum matching experiment. Planck himself initially treated the quantum as a calculational device; Einstein argued radiation itself is quantised in the photoelectric effect, and Millikan's (1916) precision measurement of stopping potential against frequency, with slope exactly $h/e$, put the photon picture on firm ground.

$$
B_\nu(T)=\frac{2h\nu^3}{c^2}\frac{1}{e^{h\nu/k_BT}-1},\qquad \lambda_{\max}T=2.898\times10^{-3}\ \mathrm{m\,K}
$$

維恩位移定律讓天文學家由恆星顏色估表面溫度，斯特藩—玻爾茲曼定律由總輻射估光度；宇宙微波背景 2.725 K 的黑體譜是宇宙學最精確的測量之一。物質波方面，電子顯微鏡利用高壓加速電子使德布羅意波長遠小於可見光，解析度因而突破光學極限，但像差與樣品損傷成為新的瓶頸，提醒我們波長只是解析度的必要條件。
Wien's displacement law lets astronomers estimate stellar surface temperature from colour, and the Stefan-Boltzmann law estimates luminosity from total radiation; the 2.725 K blackbody spectrum of the cosmic microwave background is among the most precise measurements in cosmology. For matter waves, electron microscopes accelerate electrons so their de Broglie wavelength is far below visible light, breaking the optical resolution limit, though aberrations and sample damage become new bottlenecks, a reminder that wavelength is only a necessary condition for resolution.

## Deep Dive 3：薛丁格方程——勢阱、諧振子與隧穿

定態薛丁格方程是本徵值問題：給定勢能 $V(x)$ 與邊界條件，求容許的能量與波函數。無限深勢阱的解是正弦駐波，能級正比於 $n^2$；有限勢阱的波函數在壁外指數衰減，能級數目有限；諧振子能級等距，是分子振動與量子光學的基石。三個模型共同展示「邊界條件篩選能量」這一核心思想，數值方法（打靶法、有限差分）則把同一思想推廣到任意勢能。
The time-independent Schrödinger equation is an eigenvalue problem: given potential $V(x)$ and boundary conditions, find allowed energies and wavefunctions. The infinite well gives sine standing waves with levels proportional to $n^2$; finite wells have exponentially decaying tails and finitely many bound states; the harmonic oscillator has equally spaced levels and underpins molecular vibration and quantum optics. Together they display the core idea that boundary conditions select energies, while numerical methods such as shooting and finite differences extend the same idea to arbitrary potentials.

$$
-\frac{\hbar^2}{2m}\frac{d^2\psi}{dx^2}+V(x)\psi=E\psi,\qquad \kappa=\frac{\sqrt{2m(V_0-E)}}{\hbar},\qquad T\approx e^{-2\kappa L}
$$

隧穿是波函數在經典禁區不歸零的直接後果，透射率對勢壘寬度 $L$ 與高度指數敏感。$\alpha$ 衰變、場發射、掃描隧穿顯微鏡與半導體隧道二極體都由同一公式支配，只是參數尺度不同；伽莫夫（Gamow, 1928）用隧穿解釋 $\alpha$ 衰變壽命跨越二十個數量級，是量子力學早期最漂亮的勝利之一。
Tunnelling follows directly from the wavefunction not vanishing in the classically forbidden region, with transmission exponentially sensitive to barrier width $L$ and height. Alpha decay, field emission, the scanning tunnelling microscope, and semiconductor tunnel diodes are all governed by the same formula at different parameter scales; Gamow's (1928) tunnelling explanation of alpha-decay lifetimes spanning twenty orders of magnitude was one of quantum mechanics' prettiest early victories.

```mermaid
flowchart LR
    A[Choose potential V] --> B[Solve eigenvalue problem]
    B --> C{Bound or scattering}
    C -->|Bound| D[Discrete energies, normalisable psi]
    C -->|Scattering| E[Continuous energies, flux ratios]
    D --> F[Expectation values and spectra]
    E --> F
    F --> G[Compare with experiment]
```

## Deep Dive 4：原子物理——氫、氦、多電子與雷射

氫原子的完整解給出量子數 $n,l,m_l$ 與自旋 $m_s$，能級主要由 $n$ 決定，精細結構與蘭姆位移是相對論與量子電動力學的修正。選擇定則 $\Delta l=\pm1$ 決定哪些躍遷以電偶極輻射進行，譜線強弱由此而來。氦原子起，電子—電子排斥使解析解消失，微擾論、變分法與自洽場方法成為工具，屏蔽概念解釋了週期表的大勢：外層電子感受的有效核電荷小於 $Z$。
The full hydrogen solution yields quantum numbers $n,l,m_l$ and spin $m_s$, with energy set mainly by $n$ and fine structure and the Lamb shift arising as relativistic and quantum-electrodynamic corrections. Selection rules $\Delta l=\pm1$ determine which transitions proceed by electric-dipole radiation and hence line strengths. From helium onward, electron-electron repulsion removes analytic solutions, and perturbation theory, variational methods, and self-consistent fields take over; screening explains the broad pattern of the periodic table, outer electrons feeling an effective nuclear charge below $Z$.

泡利不相容原理要求多電子波函數反對稱，電子逐層填入殼層，化學的週期性由此而生；洪德規則與交換作用則決定同殼層的自旋排列與磁性。雷射是受激輻射的工程化：粒子數反轉使受激發射壓過吸收，諧振腔選出模式，輸出相干光。原子鐘把躍遷頻率當作時間標準，銫-133 超精細躍遷定義了秒，現代光學原子鐘精度已達 $10^{-18}$ 量級。
The Pauli exclusion principle requires antisymmetric many-electron wavefunctions, electrons fill shells in order, and chemical periodicity follows; Hund's rules and exchange interaction govern spin arrangements and magnetism within a shell. Lasers engineer stimulated emission: population inversion makes stimulated emission dominate absorption and a resonator selects modes, producing coherent light. Atomic clocks use transition frequencies as time standards, the caesium-133 hyperfine transition defining the second, while modern optical clocks reach precisions around $10^{-18}$.

```mermaid
graph TD
    A[Hydrogen levels] --> B[Lyman series to n=1 ultraviolet]
    A --> C[Balmer series to n=2 visible]
    A --> D[Paschen series to n=3 infrared]
    B --> E[Lyman alpha 121.6 nm]
    C --> F[H alpha 656.3 nm red]
    C --> G[H beta 486.1 nm blue-green]
```

## Deep Dive 5：核與粒子物理——結合能、衰變與標準模型

原子核由質子與中子組成，強核力在飛米尺度克服質子間庫侖排斥。每核子結合能在鐵-56 附近達到約 8.8 MeV 的峰值：輕核聚變與重核裂變都朝峰值移動而釋放能量，恆星燃燒與核電站是同一曲線的兩端。液滴模型把核比作帶電液滴，解釋裂變勢壘與結合能的系統趨勢；殼模型則解釋幻數核的額外穩定性，兩模型互補而非互斥。
Nuclei consist of protons and neutrons, with the strong force overcoming proton Coulomb repulsion at femtometre scales. Binding energy per nucleon peaks near iron-56 at about 8.8 MeV: fusion of light nuclei and fission of heavy ones both move towards the peak and release energy, stellar burning and nuclear power stations being two ends of one curve. The liquid-drop model treats the nucleus as a charged droplet, explaining fission barriers and binding systematics; the shell model explains extra stability at magic numbers, and the two models complement rather than contradict each other.

$$
B=\left[Zm_p+Nm_n-M(Z,N)\right]c^2,\qquad N(t)=N_0e^{-\lambda t},\qquad t_{1/2}=\frac{\ln2}{\lambda}
$$

衰變模式由守恆律與能量學決定：$\alpha$ 衰變靠隧穿、$\beta$ 衰變由弱相互作用改變核子種類、$\gamma$ 衰變是核激發態退激。粒子物理的標準模型把物質歸結為夸克與輕子，相互作用由規範玻色子傳遞，希格斯場賦予基本粒子質量；它預測精確卻不含重力與暗物質，是「成功但未完」的理論典範。
Decay modes are set by conservation laws and energetics: alpha decay proceeds by tunnelling, beta decay changes nucleon type through the weak interaction, and gamma decay de-excites nuclear states. The Standard Model reduces matter to quarks and leptons, interactions to gauge bosons, and mass generation to the Higgs field; it is predictively precise yet contains neither gravity nor dark matter, a paradigm of a theory that is successful but incomplete.

```mermaid
stateDiagram-v2
    [*] --> Stable
    Stable --> BetaMinus: neutron rich
    Stable --> BetaPlus: proton rich
    Stable --> Alpha: very heavy
    BetaMinus --> Stable: Z increases by 1
    BetaPlus --> Stable: Z decreases by 1
    Alpha --> Stable: A decreases by 4
```

綜合五個 Deep Dive，可見現代物理的方法論是統一的：寫下對稱性與守恆律、求解本徵值或變換、把預測與光譜或計數率對照。尺度從飛米到天文單位，工具卻是同一套——這正是本科作為基礎課的價值。
Across the five deep dives the methodology is unified: state symmetries and conservation laws, solve eigenvalue or transformation problems, and confront predictions with spectra or count rates. Scales run from femtometres to astronomical units while the toolkit stays the same, which is exactly the value of this course as a foundation.

## 十道詳解 Ten Worked Solutions

### 詳解 1：$\mu$ 子壽命與時間膨脹

$$
\gamma=\frac{1}{\sqrt{1-0.998^2}}\approx15.8,\qquad \Delta t=\gamma\tau_0\approx15.8\times2.2\ \mu\mathrm{s}\approx34.8\ \mu\mathrm{s}
$$

設 $\mu$ 子在 10 km 高空以 $0.998c$ 產生。地面系中其平均壽命膨脹至約 $34.8\ \mu\mathrm{s}$，可飛行 $c\Delta t\approx10.4$ km，與產生高度相若，故相當比例能到達地面；若無相對論，衰變長度只有 $c\tau_0\approx660$ m，到達率將小得不可測。注意這是平均壽命的統計論證，個別 $\mu$ 子仍按指數律衰變。
Suppose muons are created 10 km up travelling at $0.998c$. In the ground frame their mean lifetime dilates to about $34.8\ \mu\mathrm{s}$, letting them travel $c\Delta t\approx10.4$ km, comparable to the production height, so a substantial fraction reach the ground; without relativity the decay length would be only $c\tau_0\approx660$ m and the arrival rate immeasurably small. Note this is a statistical argument using the mean lifetime; individual muons still decay exponentially.

在 $\mu$ 子自身參考系中壽命仍是 $2.2\ \mu\mathrm{s}$，但大氣層厚度收縮為 $10\ \mathrm{km}/15.8\approx633$ m，以近光速掠過只需約 $2.1\ \mu\mathrm{s}$，同樣得出能到達地面的結論。兩種敘事描述同一組事件，地面探測器響不響是絕對事實，不依參考系而變，這正是相對論自洽性的核心。
In the muon's own frame its lifetime remains $2.2\ \mu\mathrm{s}$, but the atmosphere contracts to $10\ \mathrm{km}/15.8\approx633$ m and sweeps past in about $2.1\ \mu\mathrm{s}$, again allowing arrival at the ground. The two narratives describe the same events, and whether the ground detector clicks is an absolute fact independent of frame, which is the heart of relativistic consistency.

### 詳解 2：光電效應的閾值與光強

$$
K_{\max}=h\nu-\phi=eV_0,\qquad \nu_0=\frac{\phi}{h}
$$

頻率固定而光強加倍，意味每秒到達的光子數加倍、每個光子能量不變，故光電流約加倍而截止電壓 $V_0$ 不變。頻率低於閾值 $\nu_0$ 時，無論光強多大都無電子逸出，因為單個光子能量不足以支付功函數，多光子同時吸收的機率在普通光強下可忽略。
Doubling intensity at fixed frequency doubles the photon arrival rate while each photon's energy stays fixed, so photocurrent roughly doubles while stopping potential $V_0$ is unchanged. Below threshold frequency $\nu_0$ no electrons emerge however intense the light, because a single photon cannot pay the work function and simultaneous multi-photon absorption is negligible at ordinary intensities.

古典波動理論預測能量隨光強與照射時間累積，應無銳利閾值且弱光下有可測延遲；實驗卻見瞬時發射與頻率閾值。舉例：功函數 $2.3$ eV 的金屬受 $4.0$ eV 光子照射，$K_{\max}=1.7$ eV，截止電壓 $1.7$ V，與光強無關。太陽能電池的開路電壓上限同樣受帶隙而非光強直接決定，道理相通。
Classical wave theory predicts energy accumulating with intensity and exposure time, implying no sharp threshold and a measurable delay at low intensity; experiment instead shows prompt emission and a frequency threshold. For example, a metal with work function $2.3$ eV illuminated by $4.0$ eV photons gives $K_{\max}=1.7$ eV and stopping potential $1.7$ V, independent of intensity. The open-circuit voltage limit of a solar cell is likewise set by band gap rather than directly by intensity, by related reasoning.

### 詳解 3：康普頓移位推導

$$
\Delta\lambda=\frac{h}{m_ec}(1-\cos\theta),\qquad \lambda_C=2.426\ \mathrm{pm}
$$

把入射光子（能量 $hc/\lambda$、動量 $h/\lambda$）與靜止自由電子作相對論性彈性碰撞，聯立能量守恆與動量守恆的兩個分量，消去電子反衝角與動量，即得移位公式。移位只含電子康普頓波長與散射角，不含入射波長，因為光子動量與能量之比恒為 $1/c$，碰撞幾何決定了能量轉移的比例結構。
Treating the incident photon, with energy $hc/\lambda$ and momentum $h/\lambda$, in a relativistic elastic collision with a stationary free electron, and eliminating the electron recoil angle and momentum from energy and momentum conservation, yields the shift formula. The shift contains only the electron Compton wavelength and scattering angle, not the incident wavelength, because the photon momentum-to-energy ratio is always $1/c$ and collision geometry fixes the structure of energy transfer.

$\theta=90^\circ$ 時 $\Delta\lambda=2.426$ pm；對 $500$ nm 可見光相對移位僅約 $4.9\times10^{-6}$，且電子束縛能不可忽略，故日常光學看不到此效應。對波長約 $70$ pm 的 X 射線，相對移位達百分之幾，康普頓正是用 X 射線散射測出它，並同時觀察到未移位峰來自與整個原子碰撞的光子。
At $\theta=90^\circ$, $\Delta\lambda=2.426$ pm; for $500$ nm visible light the fractional shift is only about $4.9\times10^{-6}$ and electron binding cannot be ignored, so everyday optics never sees the effect. For X-rays near $70$ pm wavelength the fractional shift reaches a few percent, which is how Compton measured it, also observing an unshifted peak from photons scattering off whole atoms.

### 詳解 4：玻爾模型為何在氦失效

$$
E_{\text{naive}}=-2\times13.6\times Z^2=-108.8\ \mathrm{eV}\ (Z=2),\qquad E_{\text{exp}}\approx-79.0\ \mathrm{eV}
$$

氦有兩個電子，彼此排斥使每個電子感受到的有效核電荷小於 2，且兩電子運動相關、不能各佔獨立圓軌道。若粗暴地把兩個電子當作互不理會的類氫電子，基態能量得 $-108.8$ eV，遠低於實驗值約 $-79.0$ eV，誤差正來自忽略的電子—電子排斥正能量。
Helium has two electrons whose mutual repulsion makes the effective nuclear charge felt by each less than 2, and their motions are correlated rather than independent circular orbits. Treating them crudely as non-interacting hydrogenic electrons gives a ground-state energy of $-108.8$ eV, far below the experimental $-79.0$ eV, the error being exactly the neglected positive electron-electron repulsion.

變分法以有效電荷 $Z_{\mathrm{eff}}$ 為參數試探波函數，最優值得 $Z_{\mathrm{eff}}=27/16\approx1.69$，能量約 $-77.5$ eV，已接近實驗，顯示屏蔽圖像抓住了主要物理。更精確的計算需計入電子相關，現代量子化學正是沿此路發展；玻爾模型的失敗因此不是小誤差，而是多體問題需要全新方法的信號。
A variational trial wavefunction with effective charge $Z_{\mathrm{eff}}$ as parameter optimises at $Z_{\mathrm{eff}}=27/16\approx1.69$, giving about $-77.5$ eV, already close to experiment and showing the screening picture captures the main physics. Greater accuracy requires electron correlation, the path modern quantum chemistry followed; the Bohr model's failure is thus not a small error but a signal that many-body problems need new methods.

### 詳解 5：萊曼系與巴耳末系波長

$$
\frac{1}{\lambda}=R_\infty\left(\frac{1}{n_f^2}-\frac{1}{n_i^2}\right),\qquad E_\gamma=13.6\left(\frac{1}{n_f^2}-\frac{1}{n_i^2}\right)\mathrm{eV}
$$

萊曼系終態 $n_f=1$：$\alpha$ 線由 $n_i=2$ 跌落，光子能量 $13.6(1-1/4)=10.2$ eV，波長 $1240/10.2\approx121.6$ nm，屬真空紫外；系限 $n_i\to\infty$ 能量 $13.6$ eV，波長約 $91.2$ nm，正是電離閾。注意 121.6 nm 是萊曼 $\alpha$ 而非 H$\alpha$，後者屬巴耳末系，教材圖表常見混淆，應予更正。
The Lyman series ends at $n_f=1$: the alpha line falls from $n_i=2$ with photon energy $13.6(1-1/4)=10.2$ eV and wavelength $1240/10.2\approx121.6$ nm in the vacuum ultraviolet; the series limit at $n_i\to\infty$ has energy $13.6$ eV and wavelength about $91.2$ nm, the ionisation threshold. Note that 121.6 nm is Lyman alpha, not H alpha, which belongs to the Balmer series, a common textbook-diagram confusion worth correcting.

巴耳末系終態 $n_f=2$，H$\alpha$ 由 $n_i=3$ 跌落，能量 $13.6(1/4-1/9)\approx1.89$ eV，波長約 $656$ nm 的紅光，故氫放電管呈粉紅色、天文星雲的 H$\alpha$ 輻射可見。同一公式跨越紫外到紅外，展示能級差如何直接寫進光譜，天文學家亦以萊曼 $\alpha$ 紅移量度遙遠星系距離。
The Balmer series ends at $n_f=2$; H alpha falls from $n_i=3$ with energy $13.6(1/4-1/9)\approx1.89$ eV and wavelength about $656$ nm in the red, which is why hydrogen discharge tubes look pink and nebular H alpha emission is visible. One formula spanning ultraviolet to infrared shows how level differences are written directly into spectra, and astronomers use Lyman alpha redshift to measure distances to remote galaxies.

### 詳解 6：平方可積與歸一化

$$
\int_{-\infty}^{\infty}|\psi(x)|^2\,dx=1,\qquad P(a<x<b)=\int_a^b|\psi|^2dx
$$

玻恩（Born, 1926）的機率詮釋要求 $|\psi|^2$ 是機率密度，粒子必在某處被找到，故全空間積分須為 1；積分發散的函數無法歸一化，不能代表單粒子的物理態。束縛態波函數在無窮遠指數衰減，自動平方可積，這也是能級離散的數學根源之一。
Born's (1926) probability interpretation requires $|\psi|^2$ to be a probability density, and since the particle must be found somewhere, its integral over all space must equal 1; functions with divergent integrals cannot be normalised and do not represent single-particle physical states. Bound-state wavefunctions decay exponentially at infinity and are automatically square-integrable, one mathematical root of discrete energy levels.

平面波 $e^{ikx}$ 模平方恒為 1，積分發散，它代表的是理想化的散射態而非可製備的態。處理方法有三：用波包疊加出局域態、在有限盒中歸一化再取極限、或用狄拉克 $\delta$ 函數歸一化並只談機率流之比。散射截面的計算正是用入射流與散射流之比，避開絕對歸一化。
A plane wave $e^{ikx}$ has unit modulus squared everywhere and a divergent integral; it represents an idealised scattering state, not a preparable one. Three remedies are used: superposing plane waves into localised packets, normalising in a finite box and taking the limit, or Dirac delta-function normalisation while discussing only ratios of probability currents. Scattering cross sections are computed from ratios of scattered to incident flux, sidestepping absolute normalisation.

### 詳解 7：高斯波包的不確定性

$$
\psi(x)=\left(\frac{2}{\pi a^2}\right)^{1/4}e^{-x^2/a^2},\qquad \Delta x=\frac{a}{2},\qquad \Delta p=\frac{\hbar}{a},\qquad \Delta x\Delta p=\frac{\hbar}{2}
$$

先由 $|\psi|^2\propto e^{-2x^2/a^2}$ 計算 $\langle x\rangle=0$ 與 $\langle x^2\rangle=a^2/4$，得 $\Delta x=a/2$。動量表象中傅里葉變換仍是高斯，寬度反比於 $a$，計算 $\langle p^2\rangle=\hbar^2/a^2$ 得 $\Delta p=\hbar/a$。兩者乘積恰為 $\hbar/2$，飽和下限，高斯波包因此稱為最小不確定性態；注意參數定義不同會給出不同的中間表達式，乘積結論不變。
From $|\psi|^2\propto e^{-2x^2/a^2}$ one finds $\langle x\rangle=0$ and $\langle x^2\rangle=a^2/4$, so $\Delta x=a/2$. In momentum space the Fourier transform is again Gaussian with width inversely proportional to $a$, and $\langle p^2\rangle=\hbar^2/a^2$ gives $\Delta p=\hbar/a$. The product is exactly $\hbar/2$, saturating the bound, so Gaussian packets are minimum-uncertainty states; different parameter conventions change intermediate expressions but not the product.

參數 $a$ 控制局域程度：$a$ 愈小，位置愈確定而動量散佈愈大，波包在自由演化中擴散得愈快。量子光學的相干態與壓縮態正是高斯態的工程版本，壓縮態把一個正交分量的噪聲壓到真空水平以下，代價是共軛分量噪聲增大，總乘積仍守下限。
The parameter $a$ controls localisation: smaller $a$ means sharper position, broader momentum, and faster spreading under free evolution. Coherent and squeezed states in quantum optics are engineered Gaussians; squeezed states push one quadrature's noise below the vacuum level at the cost of increased noise in the conjugate quadrature, the total product still respecting the bound.

### 詳解 8：無限深勢阱的 $n^2$ 能級

$$
k_n=\frac{n\pi}{L},\qquad E_n=\frac{\hbar^2k_n^2}{2m}=\frac{n^2\pi^2\hbar^2}{2mL^2},\qquad n=1,2,3,\dots
$$

勢阱內波函數須在兩壁為零，容許波長滿足 $L=n\lambda/2$，故波數 $k_n=n\pi/L$ 隨 $n$ 線性增加；能量正比於 $k^2$，於是正比於 $n^2$。$n=0$ 給出處處為零的平凡解，必須排除，所以基態能量不為零，這是零點能最簡單的例子。能級間距隨 $n$ 增大，與庫侖勢的擠密趨勢恰好相反。
Inside the well the wavefunction must vanish at both walls, so allowed wavelengths satisfy $L=n\lambda/2$ and wave numbers $k_n=n\pi/L$ grow linearly with $n$; energy is proportional to $k^2$, hence to $n^2$. The case $n=0$ gives the trivial everywhere-zero solution and is excluded, so ground-state energy is nonzero, the simplest example of zero-point energy. Level spacing grows with $n$, opposite to the crowding trend of the Coulomb potential.

若寬度 $L$ 加倍，全部能級降為四分之一，躍遷能量同比例減小、波長變為四倍。量子點的發光顏色隨尺寸調節正是此效應：點愈小，能隙愈大，發光愈偏藍。估算電子在 1 nm 阱中的基態能量約 $0.38$ eV，屬可見光量級，說明奈米尺度下量子效應不再是修正而是主導。
If width $L$ doubles, all levels fall to one quarter, transition energies shrink in proportion, and wavelengths quadruple. Size-tunable quantum-dot emission colour is exactly this effect: smaller dots have larger gaps and bluer emission. Estimating the ground-state energy of an electron in a 1 nm well gives about $0.38$ eV, of visible-light order, showing that at nanometre scales quantum effects dominate rather than correct.

### 詳解 9：諧振子零點能估算

$$
E(\Delta x)\approx\frac{\hbar^2}{8m(\Delta x)^2}+\frac12m\omega^2(\Delta x)^2,\qquad E_{\min}=\frac{\hbar\omega}{2}
$$

用不確定性估算：取 $\Delta p=\hbar/(2\Delta x)$，動能約 $(\Delta p)^2/2m$，勢能約 $\tfrac12m\omega^2(\Delta x)^2$，總能對 $\Delta x$ 求極小，兩項相等時得 $E_{\min}=\hbar\omega/2$，與精確解一致。物理圖像清晰：壓得太緊動能暴漲，拉得太寬勢能上升，基態是兩者的最佳折衷，絕非靜止在勢阱底部。
Estimate with uncertainty: taking $\Delta p=\hbar/(2\Delta x)$, kinetic energy is about $(\Delta p)^2/2m$ and potential energy about $\tfrac12m\omega^2(\Delta x)^2$; minimising the total over $\Delta x$ makes the two terms equal and yields $E_{\min}=\hbar\omega/2$, matching the exact solution. The physical picture is clear: squeezing too tightly makes kinetic energy explode, spreading too wide raises potential energy, and the ground state is the optimal compromise, never rest at the bottom of the well.

基態中動能與勢能各佔 $\hbar\omega/4$，是維里定理對諧振子的特例。零點運動有可測後果：液氦在常壓下不凝固、分子鍵的同位素效應、以及卡西米爾效應都與零點能有關。注意零點能不可提取做功，因為基態已是最低能態，任何宣稱利用零點能發電的裝置都違反熱力學。
In the ground state kinetic and potential energies each contribute $\hbar\omega/4$, a special case of the virial theorem for the oscillator. Zero-point motion has measurable consequences: liquid helium not freezing at atmospheric pressure, isotope effects in molecular bonds, and the Casimir effect all relate to zero-point energy. It cannot be extracted as work, since the ground state is already the lowest state, and any device claiming to generate power from it violates thermodynamics.

### 詳解 10：隧穿與掃描隧穿顯微鏡

$$
\kappa=\frac{\sqrt{2m\phi}}{\hbar}\approx1.0\ \text{\AA}^{-1}\ (\phi=4\ \mathrm{eV}),\qquad I\propto e^{-2\kappa d}
$$

針尖與樣品間的真空勢壘高度約等於功函數 $\phi$，電子隧穿電流正比於 $e^{-2\kappa d}$。取 $\phi=4$ eV 得 $\kappa\approx1.0\ \text{\AA}^{-1}$，間距增加 1 Å 電流跌至約 $e^{-2}\approx0.14$ 倍；反過來，電流的微小變化能分辨皮米級高度差，這是 STM 原子解析度的來源。回饋迴路保持電流恒定，記錄針尖高度即得表面形貌與電子態密度圖。
The vacuum barrier between tip and sample has height roughly the work function $\phi$, and tunnelling current is proportional to $e^{-2\kappa d}$. With $\phi=4$ eV, $\kappa\approx1.0\ \text{\AA}^{-1}$, so increasing the gap by 1 Å drops current to about $e^{-2}\approx0.14$ of its value; conversely, tiny current changes resolve picometre height differences, the source of STM atomic resolution. A feedback loop holds current constant and records tip height, mapping surface topography and electronic density of states.

實際限制來自振動、熱漂移、針尖形狀與表面污染，實驗室因此需要隔振台與超高真空。賓尼希與羅雷爾（Binnig & Rohrer, 1982）發明 STM 後，表面科學由平均測量進入單原子操縱時代；同一指數敏感性在半導體中則是漏電流的來源，電晶體閘極氧化層薄至奈米時隧穿漏電成為功耗瓶頸。
Practical limits come from vibration, thermal drift, tip shape, and surface contamination, hence isolation tables and ultra-high vacuum. After Binnig and Rohrer (1982) invented the STM, surface science moved from averaged measurements to single-atom manipulation; the same exponential sensitivity is a leakage source in semiconductors, where tunnelling through nanometre gate oxides becomes a power-consumption bottleneck.

```mermaid
graph LR
    A[Tip] -->|tunnelling current| B[Vacuum barrier]
    B --> C[Sample surface atoms]
    C --> D[Feedback loop]
    D -->|adjust height| A
    D --> E[Topography map]
```

## 深度總結 Deep Insights

現代物理的五條主線可以收束為一句話：相對論重寫時空、量子重寫機率、原子與核物理把兩者應用到束縛與衰變、標準模型把相互作用寫成對稱性。學生若能在每個問題先判斷尺度——速度比 $c$、作用量比 $\hbar$、能量比靜質量——選對理論，計算通常只是代數；選錯理論，再精確的計算也救不回來。
The five threads of modern physics compress into one sentence: relativity rewrites spacetime, quantum theory rewrites probability, atomic and nuclear physics apply both to binding and decay, and the Standard Model writes interactions as symmetries. If students first judge scales in every problem, speed against $c$, action against $\hbar$, energy against rest mass, and choose the right theory, the calculation is usually mere algebra; with the wrong theory, no precision rescues the answer.

自學建議是配合 Krane 的《Modern Physics》與 MIT OCW 8.04、8.06 的講義和習題，每章親手推導一次關鍵公式並做數量級估算。特別要養成三個習慣：寫下假設、檢查極限、核對單位與數量級。這三個習慣在研究層面同樣適用，是本科最值得帶走的東西。
For self-study, pair Krane's Modern Physics with MIT OCW 8.04 and 8.06 lectures and problem sets, deriving each key formula by hand once and making order-of-magnitude estimates. Cultivate three habits in particular: state assumptions, check limits, and verify units and magnitudes. Those habits apply equally at research level and are the most valuable things to carry away from this course.

## References 參考文獻

- Planck, M. (1900). Zur Theorie des Gesetzes der Energieverteilung im Normalspectrum. *Verhandlungen der Deutschen Physikalischen Gesellschaft*, 2, 237–245.
- Einstein, A. (1905). Zur Elektrodynamik bewegter Körper. *Annalen der Physik*, 17, 891–921.
- Bohr, N. (1913). On the constitution of atoms and molecules. *Philosophical Magazine*, 26, 1–25.
- Noether, E. (1918). Invariante Variationsprobleme. *Nachrichten von der Gesellschaft der Wissenschaften zu Göttingen*, 235–257.
- Compton, A. H. (1923). A quantum theory of the scattering of X-rays by light elements. *Physical Review*, 21, 483–502.
- de Broglie, L. (1924). Recherches sur la théorie des quanta. Doctoral thesis, University of Paris.
- Born, M. (1926). Zur Quantenmechanik der Stoßvorgänge. *Zeitschrift für Physik*, 37, 863–867.
- Heisenberg, W. (1927). Über den anschaulichen Inhalt der quantentheoretischen Kinematik und Mechanik. *Zeitschrift für Physik*, 43, 172–198.
- Gamow, G. (1928). Zur Quantentheorie des Atomkernes. *Zeitschrift für Physik*, 51, 204–212.
- Bohm, D. (1952). A suggested interpretation of the quantum theory in terms of hidden variables. *Physical Review*, 85, 166–193.
- Everett, H. (1957). Relative state formulation of quantum mechanics. *Reviews of Modern Physics*, 29, 454–462.
- Bell, J. S. (1964). On the Einstein Podolsky Rosen paradox. *Physics Physique Fizika*, 1, 195–200.
- Binnig, G., & Rohrer, H. (1982). Scanning tunneling microscopy. *Helvetica Physica Acta*, 55, 726–735.
- Krane, K. S. (2020). *Modern Physics* (4th ed.). Wiley.
- Griffiths, D. J., & Schroeter, D. F. (2018). *Introduction to Quantum Mechanics* (3rd ed.). Cambridge University Press.
