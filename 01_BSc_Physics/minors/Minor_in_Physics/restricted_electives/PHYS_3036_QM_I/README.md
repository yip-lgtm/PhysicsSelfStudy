# PHYS — Quantum Mechanics I (cross-listed) 量子力學一（跨列課程）

> HKUST PHYS 3036 · Quantum Mechanics I · 量子力學一

本課程是跨列的量子力學入門課程，專為已修畢古典力學、電磁學與微積分、線性代數及微分方程的學生而設；它不把量子力學當作一堆奇異口號，而是當作一套可計算、可檢驗的預測框架。我們從波函數與薛丁格方程出發，經過一維勢阱、勢壘穿隧、諧振子與氫原子，最後抵達角動量與自旋的初步圖像。跨列的意義在於：物理系學生強調推導與對稱性，化學與材料背景的學生則更關心能級、光譜與鍵結，但兩者共享同一套數學核心——希爾伯特空間中的態向量、厄米算符與本徵值問題。掌握這套語言之後，你便能理解為何原子是穩定的、為何光譜是離散的、以及為何量度本身會改變系統的描述。

This cross-listed course in Quantum Mechanics I is designed for students who have completed classical mechanics, electromagnetism, calculus, linear algebra, and differential equations; it treats quantum mechanics not as a collection of strange slogans but as a computable, testable predictive framework. We begin with the wavefunction and the Schrödinger equation, pass through one-dimensional wells, barrier tunnelling, the harmonic oscillator, and the hydrogen atom, and arrive finally at an introductory picture of angular momentum and spin. The cross-listing matters because physics students emphasise derivation and symmetry while students from chemistry and materials backgrounds care more about energy levels, spectra, and bonding, yet both groups share the same mathematical core: state vectors in Hilbert space, Hermitian operators, and eigenvalue problems. Once this language is mastered, you can understand why atoms are stable, why spectra are discrete, and why measurement itself changes the description of a system.

學習本課程最常見的陷阱，是把古典直覺逐字搬進微觀世界：電子並非沿著一條隱藏軌道繞核運行，波函數也不是水波那種物質振動。正確的態度是先接受公設，再用它們做計算，最後才追問詮釋問題。公設包括：態由歸一化波函數描述；可觀測量對應厄米算符；量度結果是算符的本徵值，出現概率由玻恩規則給出；未被量度時態按薛丁格方程演化。這些陳述看似抽象，卻能定量預測穿隧電流、振子能級間距與氫光譜波長，精度遠超日常經驗的想像。

The most common trap in this course is to carry classical intuition word for word into the microscopic world: an electron does not travel along a hidden orbit around the nucleus, and the wavefunction is not a material vibration like a water wave. The correct attitude is to accept the postulates first, compute with them, and only then ask interpretational questions. The postulates are that a state is described by a normalised wavefunction; that observables correspond to Hermitian operators; that measurement outcomes are eigenvalues of the operator with probabilities given by the Born rule; and that, when unmeasured, the state evolves by the Schrödinger equation. These statements look abstract, yet they quantitatively predict tunnelling currents, oscillator level spacings, and hydrogen spectral wavelengths with an accuracy far beyond everyday experience.

## 雙語關鍵概念表 Bilingual Key Concepts

| 中文概念 | English concept | 符號 Symbol | 物理意義 Meaning |
|---|---|---|---|
| 波函數 | wavefunction | $\Psi(x,t)$ | 概率幅，模平方給出概率密度 |
| 概率密度 | probability density | $\lvert\Psi\rvert^2$ | 單位長度或體積內找到粒子的概率 |
| 歸一化 | normalisation | $\int\lvert\Psi\rvert^2dx=1$ | 總概率必須等於一 |
| 薛丁格方程 | Schrödinger equation | $i\hbar\partial_t\Psi=\hat H\Psi$ | 態的時間演化規律 |
| 哈密頓算符 | Hamiltonian operator | $\hat H$ | 總能量算符，動能加勢能 |
| 定態 | stationary state | $\psi_n(x)e^{-iE_nt/\hbar}$ | 能量確定、概率密度不隨時間變 |
| 本徵值 | eigenvalue | $E_n$ | 量度可能得到的數值 |
| 本徵函數 | eigenfunction | $\psi_n$ | 算符作用後只乘常數的函數 |
| 厄米算符 | Hermitian operator | $\hat A^\dagger=\hat A$ | 本徵值為實數，對應可觀測量 |
| 期望值 | expectation value | $\langle A\rangle$ | 多次量度結果的平均 |
| 不確定性原理 | uncertainty principle | $\Delta x\Delta p\ge\hbar/2$ | 共軛量不能同時任意精確 |
| 對易子 | commutator | $[\hat x,\hat p]=i\hbar$ | 量化不相容性的代數表達 |
| 無限深勢阱 | infinite square well | $V=0,\ 0<x<a$ | 邊界條件導致能級量子化 |
| 有限勢阱 | finite square well | $V_0$ | 束縛態數目有限，波函數滲入禁區 |
| 穿隧 | tunnelling | $T\sim e^{-2\kappa L}$ | 粒子穿越古典禁區的非零概率 |
| 反射係數 | reflection coefficient | $R$ | 入射概率流被反射的比例 |
| 透射係數 | transmission coefficient | $T$ | 入射概率流穿過勢壘的比例 |
| 概率流 | probability current | $j$ | 概率守恆的局域表達 |
| 諧振子 | harmonic oscillator | $\tfrac12 m\omega^2x^2$ | 小振動的普適模型，能級等距 |
| 升降算符 | ladder operators | $\hat a,\ \hat a^\dagger$ | 代數求解振子能譜的工具 |
| 零點能 | zero-point energy | $\tfrac12\hbar\omega$ | 基態仍保留的最低能量 |
| 氫原子 | hydrogen atom | $-e^2/(4\pi\varepsilon_0 r)$ | 庫侖勢中的束縛態問題 |
| 主量子數 | principal quantum number | $n$ | 決定氫原子能量 $E_n=-13.6\,\mathrm{eV}/n^2$ |
| 軌道角動量 | orbital angular momentum | $\hat{\mathbf L}$ | 來自空間運動的角動量 |
| 磁量子數 | magnetic quantum number | $m_\ell$ | 角動量 $z$ 分量的量子數 |
| 球諧函數 | spherical harmonics | $Y_\ell^{m}$ | 角向本徵函數 |
| 自旋 | spin | $\hat{\mathbf S}$ | 內稟角動量，無古典對應 |
| 泡利矩陣 | Pauli matrices | $\sigma_x,\sigma_y,\sigma_z$ | 自旋二分之一的算符表示 |
| 疊加原理 | superposition principle | $c_1\psi_1+c_2\psi_2$ | 態的線性組合仍是合法態 |
| 玻恩規則 | Born rule | $P_n=\lvert c_n\rvert^2$ | 本徵態展開係數模平方即概率 |

上表並非要死記硬背的詞彙清單，而是整門課程的地圖：每一行都對應一個之後會推導的結果或一個會在習題中反覆使用的工具。建議讀者在每個章節結束後回到此表，用自己的話重述每個概念的定義、單位與一個具體例子；若做不到，說明理解仍停留在符號層面。特別注意「本徵值」與「期望值」的區別：前者是單次量度可能出現的結果，後者是系綜平均，兩者只在本徵態中重合。這種區分正是量子力學與古典統計力學的分水嶺。

The table above is not a vocabulary list to memorise by rote but a map of the whole course: each row corresponds to a result derived later or a tool used repeatedly in problems. Readers are advised to return to this table after each section and restate, in their own words, the definition, units, and a concrete example for every concept; inability to do so signals that understanding is still at the level of symbols. Note especially the distinction between an eigenvalue and an expectation value: the former is a possible outcome of a single measurement, the latter an ensemble average, and they coincide only in an eigenstate. This distinction is precisely the watershed between quantum mechanics and classical statistical mechanics.

## 五個心智模型 Five Mental Models

### 心智模型一：態是概率幅，不是軌跡 Mental Model 1: The State Is a Probability Amplitude, Not a Trajectory

第一個心智模型要求我們放棄軌跡概念，改以概率幅思考。古典粒子在任一時刻有確定的位置與動量，量子粒子則由波函數 $\Psi(x,t)$ 完整描述，$\lvert\Psi\rvert^2$ 給出位置量度的概率密度。幅可以相加並互相干涉，概率卻不能出現負值；雙縫實驗中條紋的出現與消失，正是幅疊加而非概率疊加的證據。把「電子在哪裡」改問成「量度時以多大概率出現在哪裡」，是進入量子思維的第一步。

The first mental model asks us to abandon the concept of a trajectory and think instead in terms of probability amplitudes. A classical particle has a definite position and momentum at each instant, whereas a quantum particle is completely described by the wavefunction $\Psi(x,t)$, with $\lvert\Psi\rvert^2$ giving the probability density for position measurement. Amplitudes can add and interfere, while probabilities cannot be negative; the appearance and disappearance of fringes in the double-slit experiment is evidence for addition of amplitudes, not of probabilities. Replacing the question "where is the electron" with "with what probability will it be found where, when measured" is the first step into quantum thinking.

### 心智模型二：邊界條件產生量子化 Mental Model 2: Boundary Conditions Produce Quantisation

第二個模型是：量子化往往不是外加的規則，而是邊界條件的數學後果。無限深勢阱中波函數必須在兩壁為零，於是只有半波長的整數倍能容納進阱寬，能量隨之離散；氫原子中波函數必須在無窮遠衰減且在原點有限，於是主量子數只能取正整數。理解這一點後，許多看似神秘的整數便不再神秘，它們與琴弦駐波的諧波編號屬於同一類現象，只是方程與幾何不同。

The second model is that quantisation is often not an imposed rule but a mathematical consequence of boundary conditions. In an infinite square well the wavefunction must vanish at both walls, so only an integer number of half-wavelengths fits into the width and the energy becomes discrete; in hydrogen the wavefunction must decay at infinity and stay finite at the origin, so the principal quantum number can only be a positive integer. Once this is understood, many apparently mysterious integers cease to be mysterious: they belong to the same class of phenomena as the harmonic numbers of a vibrating string, differing only in equation and geometry.

### 心智模型三：算符與對易關係編碼可量度性 Mental Model 3: Operators and Commutators Encode Measurability

第三個模型把物理量看成算符，把「能否同時精確量度」看成對易問題。若兩個厄米算符對易，它們擁有共同本徵態，可以同時取確定值；若不對易，如 $[\hat x,\hat p]=i\hbar$，則不確定性關係隨之而來。這套代數語言看似抽象，卻極為經濟：角動量各分量之間的對易關係，幾乎單獨決定了角動量量子數的全部可能取值，無需解任何微分方程。

The third model views physical quantities as operators and the question of simultaneous precise measurability as a question of commutation. If two Hermitian operators commute, they possess common eigenstates and can take definite values together; if they do not commute, as with $[\hat x,\hat p]=i\hbar$, an uncertainty relation follows. This algebraic language looks abstract but is extremely economical: the commutation relations among the components of angular momentum almost single-handedly determine all possible values of the angular momentum quantum numbers, without solving any differential equation.

### 心智模型四：對稱性決定守恆量與簡併 Mental Model 4: Symmetry Determines Conservation Laws and Degeneracy

第四個模型是對稱性思維：若哈密頓量在某變換下不變，相應的生成元便守恆，且能級可能出現簡併。球對稱的氫原子哈密頓量與角動量對易，於是角量子數是好量子數；庫侖勢額外的隱藏對稱性更解釋了能量只依賴主量子數這一超出一般中心勢的簡併。面對新問題時，先問「系統有什麼對稱性」，往往比直接寫方程更快找到好量子數與選擇定則。

The fourth model is symmetry thinking: if the Hamiltonian is invariant under a transformation, the corresponding generator is conserved and energy levels may become degenerate. The spherically symmetric hydrogen Hamiltonian commutes with angular momentum, so the angular quantum numbers are good quantum numbers; the extra hidden symmetry of the Coulomb potential further explains why the energy depends only on the principal quantum number, a degeneracy beyond that of a general central potential. Faced with a new problem, asking first "what symmetries does the system have" often finds the good quantum numbers and selection rules faster than writing down equations directly.

### 心智模型五：近似與極限檢查是專業習慣 Mental Model 5: Approximation and Limit Checks Are Professional Habits

第五個模型是方法論的：精確可解模型只有少數，專業物理學家靠的是受控近似與極限檢查。有限勢阱在深度趨於無窮時必須回到無限深勢阱，穿隧概率在勢壘極寬時必須趨於零，振子在高量子數時必須接近古典行為。每次得到公式後檢查量綱、極限與特殊情形，能攔截絕大多數代數錯誤。這種習慣在跨列課程中尤其重要，因為化學與材料問題幾乎總需要近似。

The fifth model is methodological: exactly solvable models are few, and professional physicists rely on controlled approximation and limit checks. A finite well must reduce to the infinite well as its depth tends to infinity, the tunnelling probability must tend to zero for a very wide barrier, and the oscillator at high quantum numbers must approach classical behaviour. Checking dimensions, limits, and special cases after obtaining any formula intercepts the great majority of algebraic errors. This habit matters especially in a cross-listed course, because problems in chemistry and materials almost always require approximation.

```mermaid
flowchart TD
    A[Postulates 公設] --> B[Wavefunction 波函數]
    B --> C[Operators 算符]
    C --> D{Eigenvalue problem 本徵值問題}
    D --> E[Bound states 束縛態]
    D --> F[Scattering states 散射態]
    E --> G[Wells and oscillator 勢阱與振子]
    E --> H[Hydrogen 氫原子]
    F --> I[Tunnelling 穿隧]
    G --> J[Angular momentum and spin 角動量與自旋]
    H --> J
```

## 三個根本分歧 Three Fundamental Disagreements

### 分歧一：波函數是實在的，還是僅是知識的編碼？ Disagreement 1: Is the Wavefunction Real, or Only Encoded Knowledge?

主張波函數實在的一方認為，干涉、糾纏與穿隧都顯示概率幅具有物理效力：它能被勢壘衰減、能在雙縫中相消、能攜帶相位信息，因此把它僅看成主觀知識難以解釋它為何如此精確地支配實驗結果。支持此立場者常指出，若波函數只是知識，兩個觀察者對同一系統的不同知識狀態便應給出不同預測，但實際上只要製備程序相同，預測便一致，這暗示波函數至少部分地對應客觀狀態。

Those who hold that the wavefunction is real argue that interference, entanglement, and tunnelling all show probability amplitudes to have physical efficacy: an amplitude can be attenuated by a barrier, can cancel at a double slit, and can carry phase information, so treating it as mere subjective knowledge struggles to explain why it governs experimental outcomes so precisely. Supporters of this position often point out that if the wavefunction were only knowledge, two observers with different knowledge of the same system should make different predictions, whereas in fact identical preparation procedures yield identical predictions, suggesting that the wavefunction corresponds at least partly to an objective state.

主張波函數僅是知識編碼的一方則反駁：波函數活在高維組態空間而非三維物理空間，糾纏系統的波函數無法分解為各部分在空間中的場，這與「實在的物理場」圖像格格不入。他們認為波函數是觀察者對未來量度結果的概率指派，量度時的「塌縮」不過是知識更新，如同得知擲骰結果後更新概率，並不需要超光速的物理過程。此立場避免了塌縮的動力學難題，代價是必須解釋概率指派的客觀約束從何而來。

Those who hold that the wavefunction merely encodes knowledge reply that it lives in a high-dimensional configuration space rather than three-dimensional physical space, and that the wavefunction of an entangled system cannot be decomposed into fields of its parts in space, which sits badly with the picture of a real physical field. They regard the wavefunction as an observer's assignment of probabilities to future measurement outcomes, so that "collapse" upon measurement is only an update of knowledge, like updating probabilities after learning the result of a dice throw, requiring no superluminal physical process. This position avoids the dynamical problem of collapse, at the price of having to explain where the objective constraints on probability assignments come from.

### 分歧二：量度塌縮是真實過程，還是有效描述？ Disagreement 2: Is Measurement Collapse a Real Process or an Effective Description?

認為塌縮是真實物理過程的一方指出，薛丁格方程是線性的，永遠不會把疊加態演化成單一結果；若沒有額外的非線性或隨機過程，量度儀器只會與被測系統糾纏，產生宏觀疊加，與我們每次只看到一個結果的經驗衝突。因此他們主張需要修改動力學，例如引入自發定域化機制，並預言這類修正原則上可被精密實驗檢驗。

Those who regard collapse as a real physical process point out that the Schrödinger equation is linear and can never evolve a superposition into a single outcome; without an additional nonlinear or stochastic process, a measuring apparatus would merely become entangled with the measured system, producing a macroscopic superposition in conflict with our experience of always seeing one result. They therefore argue that the dynamics must be modified, for example by introducing a spontaneous localisation mechanism, and they predict that such modifications are in principle testable by precision experiments.

認為塌縮只是有效描述的一方則援引退相干理論：系統與環境的糾纏使干涉項在極短時間內實際上消失，於是對一切實際目的而言，結果看起來像塌縮，無需修改薛丁格方程。他們強調，迄今沒有任何實驗要求修改標準動力學，引入新機制會增加參數卻無證據支持。雙方最強論點的交鋒點在於：退相干解釋了為何看不到干涉，卻未單獨選出哪一個結果實際發生，這正是批評者緊咬不放之處。

Those who regard collapse as only an effective description invoke decoherence theory: entanglement between system and environment makes interference terms vanish in practice within an extremely short time, so for all practical purposes the outcome looks like collapse, with no need to modify the Schrödinger equation. They emphasise that no experiment to date requires modifying the standard dynamics, and that introducing a new mechanism adds parameters without evidential support. The crux of the clash between the strongest arguments is that decoherence explains why interference is not seen but does not by itself select which outcome actually occurs, and this is exactly the point critics press.

### 分歧三：應以波動力學、矩陣力學還是路徑積分為教學起點？ Disagreement 3: Wave Mechanics, Matrix Mechanics, or Path Integrals as the Teaching Starting Point?

主張以薛丁格波動力學為起點的一方認為，微分方程對大多數理工學生最熟悉，勢阱與氫原子的圖像直觀，能級量子化可視為駐波條件，學習曲線最平緩。跨列課程尤其如此：化學學生需要軌道圖像，材料學生需要能帶直覺，波函數語言與兩者都銜接自然。先建立計算能力、後討論抽象形式，是這一方最強的教學論據。

Those who favour starting from Schrödinger wave mechanics argue that differential equations are most familiar to most science and engineering students, that wells and hydrogen have intuitive pictures, and that level quantisation can be seen as a standing-wave condition, giving the gentlest learning curve. This holds especially for a cross-listed course: chemistry students need orbital pictures and materials students need band intuition, and wavefunction language connects naturally with both. Building computational ability first and discussing abstract formalism later is this side's strongest pedagogical argument.

主張以矩陣力學或狄拉克符號為起點的一方則反駁，波動力學會固化「粒子是波」的誤解，且處理自旋、糾纏與多粒子系統時笨拙；抽象態向量語言一開始雖陡峭，卻一次到位，之後所有問題都是同一套線性代數。路徑積分的支持者更進一步，認為對所有路徑求和的圖像最能解釋古典極限與干涉的統一來源。雙方分歧不在正確性——三者等價——而在認知成本的分配：先直觀後抽象，還是先抽象後省力。

Those who favour starting from matrix mechanics or Dirac notation reply that wave mechanics entrenches the misconception that the particle is a wave, and becomes clumsy for spin, entanglement, and many-particle systems; the abstract state-vector language is steep at first but arrives in one step, after which every problem is the same linear algebra. Supporters of the path integral go further, holding that summing over all paths best explains the unified origin of the classical limit and interference. The disagreement is not about correctness, since all three are equivalent, but about the allocation of cognitive cost: intuition first and abstraction later, or abstraction first and economy later.

```mermaid
sequenceDiagram
    participant S as System 系統
    participant A as Apparatus 儀器
    participant E as Environment 環境
    S->>A: Interaction 交互作用
    A->>E: Entanglement 糾纏
    E-->>A: Decoherence 退相干
    A-->>S: Single recorded outcome 單一記錄結果
    Note over S,E: Collapse or effective description? 塌縮抑或有效描述
```

## 十個深度問題 Ten Deep Questions

以下十個問題旨在區分真正理解與死記公式；每個問題都要求用推導或反例作答，而非複述定義。建議先獨立思考並寫下答案綱要，再對照後文的深入討論與詳解檢查自己的推理是否完整。若某題只能給出結論而說不出理由，該主題便值得重讀。

The following ten questions are designed to distinguish genuine understanding from memorised formulas; each demands an answer by derivation or counterexample rather than recitation of a definition. It is recommended to think independently first and write an outline answer, then check the completeness of your reasoning against the deep dives and worked solutions later. If a question yields only a conclusion without reasons, that topic deserves rereading.

1. 為何歸一化要求波函數平方可積，而平面波 $e^{ikx}$ 卻被用作散射態的基底？兩者的矛盾如何用波包或箱歸一化化解？
   Why does normalisation require square-integrability, yet the plane wave $e^{ikx}$ is used as a basis for scattering states? How do wave packets or box normalisation resolve the apparent contradiction?

2. 無限深勢阱基態能量不為零，這與不確定性原理有何定量關係？若阱寬加倍，基態能量與動量不確定度各如何變化？
   The ground-state energy of the infinite well is nonzero; what is its quantitative relation to the uncertainty principle? If the width doubles, how do the ground energy and momentum uncertainty each change?

3. 有限勢阱中波函數滲入古典禁區，是否意味粒子在禁區被量度到時違反能量守恆？請區分「總能量本徵值」與「局域動能」的概念。
   The wavefunction in a finite well penetrates the classical forbidden region; does finding the particle there violate energy conservation? Distinguish the total-energy eigenvalue from local kinetic energy.

4. 穿隧概率對勢壘寬度與高度的依賴為何是指數的而非冪次的？這對掃描穿隧顯微鏡的解析度意味著什麼？
   Why is the tunnelling probability exponential rather than power-law in barrier width and height? What does this imply for the resolution of a scanning tunnelling microscope?

5. 諧振子能級等距、基態能量為 $\tfrac12\hbar\omega$，這兩點如何分別由升降算符代數與不確定性原理導出？
   How are the equal spacing of oscillator levels and the ground energy $\tfrac12\hbar\omega$ derived respectively from ladder-operator algebra and from the uncertainty principle?

6. 氫原子能量只依賴 $n$ 而不依賴 $\ell$，這在一般中心勢中並不成立；多出的簡併源於什麼對稱性？微擾如何解除它？
   Hydrogen energies depend only on $n$, not on $\ell$, which fails for a general central potential; what symmetry causes the extra degeneracy, and how does a perturbation lift it?

7. 為何軌道角動量量子數 $\ell$ 只能取整數，而自旋可以取半整數？兩者的推導前提有何不同？
   Why must the orbital angular momentum quantum number $\ell$ be an integer while spin can be half-integer? How do the premises of the two derivations differ?

8. 若態是兩個能量本徵態的等權疊加，量度能量與量度位置的結果分布各如何隨時間變化？何者顯示干涉效應？
   If a state is an equal superposition of two energy eigenstates, how do the outcome distributions for energy and for position each evolve in time? Which one displays interference?

9. 對易子 $[\hat x,\hat p]=i\hbar$ 如何同時蘊含不確定性原理與「不存在位置和動量同時確定的態」？請給出證明綱要。
   How does the commutator $[\hat x,\hat p]=i\hbar$ imply both the uncertainty principle and the non-existence of a state with simultaneously definite position and momentum? Give a proof outline.

10. 在什麼極限下量子預測回到古典力學？請用大量子數、$\hbar\to0$ 與退相干三個角度分別說明，並指出各自的適用範圍。
    In what limit do quantum predictions return to classical mechanics? Explain from the three viewpoints of large quantum numbers, $\hbar\to0$, and decoherence, indicating the range of validity of each.

```mermaid
mindmap
  root((QM I 量子力學一))
    Wavefunction 波函數
      Born rule 玻恩規則
      Superposition 疊加
    Equation 方程
      Stationary states 定態
      Time evolution 時間演化
    Models 模型
      Wells 勢阱
      Oscillator 振子
      Hydrogen 氫原子
    Algebra 代數
      Commutators 對易子
      Spin 自旋
```

## Deep Dive 1：波函數、玻恩規則與薛丁格方程 Deep Dive 1: Wavefunction, Born Rule, and the Schrödinger Equation

一維薛丁格方程是本課程的動力學核心：它是一階時間、二階空間的線性偏微分方程，係數中出現虛數單位 $i$，因此解一般為複數。方程的形式並非由更基本的原理嚴格推出，而是薛丁格基於德布羅意物質波與古典哈密頓量對應關係提出的公設，其正當性來自其後一個世紀的實驗檢驗。理解這一點能避免徒勞地追問「為何方程長這樣」，轉而專注於它預言什麼、以及預言在何處失效——例如它是非相對論的，粒子速度接近光速時必須改用狄拉克方程。

The one-dimensional Schrödinger equation is the dynamical core of this course: it is a linear partial differential equation, first order in time and second order in space, with the imaginary unit $i$ among its coefficients, so its solutions are generally complex. Its form is not rigorously derived from more basic principles but was proposed by Schrödinger as a postulate based on de Broglie matter waves and the correspondence with the classical Hamiltonian; its justification comes from a century of experimental tests since. Understanding this avoids the futile question of why the equation looks as it does, and focuses attention instead on what it predicts and where those predictions fail — for instance, it is non-relativistic, and near light speed the Dirac equation must be used instead.

$$i\hbar\frac{\partial\Psi}{\partial t}=-\frac{\hbar^2}{2m}\frac{\partial^2\Psi}{\partial x^2}+V(x)\Psi=\hat H\Psi$$

玻恩規則賦予波函數經驗內容：$\lvert\Psi(x,t)\rvert^2dx$ 是在 $x$ 附近 $dx$ 區間內找到粒子的概率。由此立刻得到歸一化條件與概率守恆：把薛丁格方程乘以 $\Psi^*$、減去其共軛方程，整理後得到連續性方程 $\partial_t\rho+\partial_x j=0$，其中概率流 $j=(\hbar/m)\,\mathrm{Im}(\Psi^*\partial_x\Psi)$。這條推導值得親手做一遍，因為它同時展示了方程的線性、複數結構與概率詮釋三者如何互相咬合；若概率不守恆，整個詮釋便崩塌。

The Born rule gives the wavefunction its empirical content: $\lvert\Psi(x,t)\rvert^2dx$ is the probability of finding the particle in the interval $dx$ near $x$. Normalisation and probability conservation follow immediately: multiplying the Schrödinger equation by $\Psi^*$, subtracting its complex conjugate, and rearranging yields the continuity equation $\partial_t\rho+\partial_x j=0$, where the probability current is $j=(\hbar/m)\,\mathrm{Im}(\Psi^*\partial_x\Psi)$. This derivation is worth doing by hand once, because it shows how the linearity of the equation, its complex structure, and the probability interpretation interlock; if probability were not conserved, the whole interpretation would collapse.

當勢能不顯含時間時，分離變量 $\Psi(x,t)=\psi(x)e^{-iEt/\hbar}$ 把偏微分方程化為定態薛丁格方程 $\hat H\psi=E\psi$，即能量本徵值問題。定態的概率密度不隨時間變化，期望值亦然，這正是「定態」名稱的由來。一般態是定態的疊加，展開係數的模平方給出各能量結果的概率，且不隨時間改變；但位置概率密度含有交叉干涉項，會以能級差對應的頻率振盪。這個對比是理解光譜躍遷頻率 $\omega=(E_2-E_1)/\hbar$ 的關鍵。

When the potential has no explicit time dependence, separation of variables $\Psi(x,t)=\psi(x)e^{-iEt/\hbar}$ reduces the partial differential equation to the time-independent Schrödinger equation $\hat H\psi=E\psi$, the energy eigenvalue problem. For a stationary state the probability density does not change in time, and neither do expectation values, which is the origin of the name. A general state is a superposition of stationary states; the squared moduli of the expansion coefficients give the probabilities of the energy outcomes and are time-independent, but the position probability density contains cross interference terms oscillating at frequencies set by level differences. This contrast is the key to understanding spectral transition frequencies $\omega=(E_2-E_1)/\hbar$.

期望值與不確定度把抽象態連接到實驗室數據：$\langle x\rangle=\int\Psi^*x\Psi\,dx$ 是多次相同製備下位置量度的平均，$\Delta x=\sqrt{\langle x^2\rangle-\langle x\rangle^2}$ 是其標準差。注意不確定度是態的性質而非儀器缺陷；即使儀器完美，同一製備的量度結果仍有散布。海森堡不確定性原理 $\Delta x\Delta p\ge\hbar/2$ 正是對這種內稟散布的下限陳述，可由對易子與柯西—施瓦茨不等式一般地證明。

Expectation values and uncertainties connect the abstract state to laboratory data: $\langle x\rangle=\int\Psi^*x\Psi\,dx$ is the average of position measurements over many identical preparations, and $\Delta x=\sqrt{\langle x^2\rangle-\langle x\rangle^2}$ is its standard deviation. Note that uncertainty is a property of the state, not an instrument defect; even with a perfect instrument, measurements on identical preparations still scatter. The Heisenberg uncertainty principle $\Delta x\Delta p\ge\hbar/2$ is precisely a lower-bound statement about this intrinsic scatter, provable in general from the commutator and the Cauchy–Schwarz inequality.

```mermaid
graph LR
    A[Prepare state 製備態] --> B[Expand in eigenstates 本徵態展開]
    B --> C[Born probabilities 玻恩概率]
    C --> D[Measure 量度]
    D --> E[Outcome is eigenvalue 結果為本徵值]
    E --> F[Repeat for statistics 重複取統計]
    F --> G[Expectation and variance 期望與方差]
```

## Deep Dive 2：一維勢阱、勢壘與穿隧 Deep Dive 2: One-Dimensional Wells, Barriers, and Tunnelling

無限深勢阱是最簡單的束縛問題：阱內勢能為零、阱外為無窮，波函數在邊界為零，解為正弦駐波 $\psi_n(x)=\sqrt{2/a}\sin(n\pi x/a)$，能量 $E_n=n^2\pi^2\hbar^2/(2ma^2)$，$n=1,2,\dots$。三個要點值得牢記：基態能量非零且隨阱寬平方反比上升，這解釋了奈米晶體尺寸越小、發光越偏藍的量子限域效應；波函數節點數隨 $n$ 增加；高 $n$ 時概率密度在粗粒化平均下趨於古典的均勻分布，展示對應原理。

The infinite square well is the simplest bound problem: the potential is zero inside and infinite outside, the wavefunction vanishes at the boundaries, the solutions are sine standing waves $\psi_n(x)=\sqrt{2/a}\sin(n\pi x/a)$, and the energies are $E_n=n^2\pi^2\hbar^2/(2ma^2)$ for $n=1,2,\dots$. Three points deserve to be remembered: the ground energy is nonzero and rises as the inverse square of the width, explaining the quantum confinement effect whereby smaller nanocrystals emit bluer light; the number of nodes grows with $n$; and at large $n$ the probability density approaches the classical uniform distribution under coarse-grained averaging, displaying the correspondence principle.

$$E_n=\frac{n^2\pi^2\hbar^2}{2ma^2},\qquad \psi_n(x)=\sqrt{\frac{2}{a}}\sin\frac{n\pi x}{a},\qquad n=1,2,3,\dots$$

有限深勢阱更接近真實：阱外波函數以指數衰減而非突然為零，束縛態數目有限，基態能量低於無限深情形。求解需要匹配邊界處波函數與其導數的連續性，得到超越方程，一般以圖解或數值法解。物理直覺是：波函數「漏」到阱外等效於阱變寬，因此動能與總能量下降。半導體量子阱、核勢阱與分子束縛都屬於這一類模型，參數不同而結構相同。

The finite square well is closer to reality: outside the well the wavefunction decays exponentially rather than vanishing abruptly, the number of bound states is finite, and the ground energy lies below the infinite-well value. Solution requires matching continuity of the wavefunction and its derivative at the boundaries, yielding transcendental equations generally solved graphically or numerically. The physical intuition is that leakage of the wavefunction outside the well effectively widens it, so kinetic and total energies fall. Semiconductor quantum wells, nuclear potential wells, and molecular binding all belong to this class of model, differing in parameters but identical in structure.

勢壘散射展示量子力學最反古典的預測之一：能量低於勢壘高度的粒子仍有非零概率穿過，這就是穿隧。對矩形勢壘，透射係數在厚壘極限下近似 $T\approx e^{-2\kappa L}$，其中 $\kappa=\sqrt{2m(V_0-E)}/\hbar$，$L$ 為壘寬。指數依賴使穿隧對距離極端敏感：掃描穿隧顯微鏡正是利用電流隨針尖—樣品間距的指數變化達到原子級解析度；阿爾法衰變的壽命跨越許多數量級，也由穿隧指數主導。

Barrier scattering displays one of the most anti-classical predictions of quantum mechanics: a particle with energy below the barrier height still has nonzero probability of getting through, which is tunnelling. For a rectangular barrier the transmission coefficient in the thick-barrier limit is approximately $T\approx e^{-2\kappa L}$, where $\kappa=\sqrt{2m(V_0-E)}/\hbar$ and $L$ is the barrier width. The exponential dependence makes tunnelling extremely sensitive to distance: the scanning tunnelling microscope exploits the exponential variation of current with tip–sample separation to achieve atomic resolution, and alpha-decay lifetimes spanning many orders of magnitude are likewise governed by the tunnelling exponent.

能量高於勢壘時古典粒子必然通過，量子粒子卻有部分反射，且在特定能量下出現完全透射的共振。反射與透射係數由概率流之比定義，滿足 $R+T=1$，這是概率守恆的直接後果。學習散射問題時要分清振幅與概率流：透射係數是流之比而非振幅模平方之比，兩側速度不同時必須計入速度因子，這是習題中最常見的失分點。

When the energy exceeds the barrier height a classical particle certainly passes, but a quantum particle is partly reflected, with complete transmission at specific resonant energies. Reflection and transmission coefficients are defined as ratios of probability currents and satisfy $R+T=1$ as a direct consequence of probability conservation. When studying scattering, distinguish amplitudes from probability currents: the transmission coefficient is a ratio of currents, not of squared amplitudes, and when the speeds on the two sides differ the velocity factor must be included — the most common source of lost marks in problems.

```mermaid
flowchart LR
    A[Incident wave 入射波] --> B{Barrier 勢壘}
    B -->|R 反射| C[Reflected wave 反射波]
    B -->|T 穿隧| D[Transmitted wave 透射波]
    C --> E[R + T = 1 概率守恆]
    D --> E
    B --> F[Exponential decay inside 壘內指數衰減]
```

## Deep Dive 3：量子諧振子 Deep Dive 3: The Quantum Harmonic Oscillator

諧振子是量子力學中地位最特殊的模型：任何穩定平衡點附近的勢能都可近似為拋物線，因此分子振動、晶格聲子、電磁場模式與許多集體激發在最低階都化為振子。它的能譜 $E_n=(n+\tfrac12)\hbar\omega$ 等距分布，間距 $\hbar\omega$ 直接給出振動光譜的譜線間隔。基態能量 $\tfrac12\hbar\omega$ 不可消除，這是零點運動的表現：若能量為零，位置與動量將同時確定，違反不確定性原理。

The harmonic oscillator holds a special place in quantum mechanics: the potential near any stable equilibrium can be approximated by a parabola, so molecular vibrations, lattice phonons, electromagnetic field modes, and many collective excitations all reduce to oscillators at lowest order. Its spectrum $E_n=(n+\tfrac12)\hbar\omega$ is equally spaced, with spacing $\hbar\omega$ directly giving the line spacing of vibrational spectra. The ground energy $\tfrac12\hbar\omega$ cannot be removed; it expresses zero-point motion, since zero energy would fix position and momentum simultaneously, violating the uncertainty principle.

$$E_n=\left(n+\frac12\right)\hbar\omega,\qquad \hat H=\hbar\omega\left(\hat a^\dagger\hat a+\frac12\right),\qquad [\hat a,\hat a^\dagger]=1$$

代數解法是本課程的方法論高潮。定義升降算符 $\hat a$ 與 $\hat a^\dagger$ 後，哈密頓量寫成 $\hbar\omega(\hat a^\dagger\hat a+\tfrac12)$，對易關係 $[\hat a,\hat a^\dagger]=1$ 蘊含：$\hat a^\dagger$ 把能量提高 $\hbar\omega$，$\hat a$ 把能量降低 $\hbar\omega$，而降低過程必須終止於被 $\hat a$ 湮滅的基態，否則能量將無下界。於是整個能譜由一個微分方程——基態條件 $\hat a\psi_0=0$，其解為高斯函數——加上代數階梯生成。這種「代數先行」的思路在角動量與場量子化中會反覆出現。

The algebraic solution is a methodological high point of this course. Defining ladder operators $\hat a$ and $\hat a^\dagger$, the Hamiltonian becomes $\hbar\omega(\hat a^\dagger\hat a+\tfrac12)$, and the commutator $[\hat a,\hat a^\dagger]=1$ implies that $\hat a^\dagger$ raises the energy by $\hbar\omega$ while $\hat a$ lowers it by $\hbar\omega$, and that lowering must terminate at a ground state annihilated by $\hat a$, otherwise the energy would be unbounded below. The entire spectrum is thus generated from a single differential equation — the ground-state condition $\hat a\psi_0=0$, whose solution is a Gaussian — plus the algebraic ladder. This algebra-first strategy recurs in angular momentum and in field quantisation.

振子波函數是高斯包絡乘以厄米多項式，節點數等於 $n$，且在古典轉折點外仍有指數尾巴，意味粒子有一定概率出現在古典禁區。基態概率密度在中心最大，與古典振子在轉折點停留最久、概率密度在兩端最大的圖像恰好相反；隨 $n$ 增大，量子分布的包絡逐漸貼近古典分布。這個對比是對應原理最生動的教材例子，值得把 $n=0$、$n=10$ 與古典曲線畫在同一張圖上比較。

Oscillator wavefunctions are a Gaussian envelope times a Hermite polynomial, with node count equal to $n$, and they retain exponential tails beyond the classical turning points, meaning the particle has some probability of being found in the classically forbidden region. The ground-state probability density peaks at the centre, exactly opposite to the classical oscillator, which lingers longest at the turning points and has peak density at the ends; as $n$ grows, the envelope of the quantum distribution gradually approaches the classical one. This contrast is the most vivid textbook example of the correspondence principle, worth plotting for $n=0$, $n=10$, and the classical curve on a single graph.

```mermaid
graph TD
    A[Ground state 基態 n=0] -->|a dagger 升算符| B[n=1]
    B -->|a dagger 升算符| C[n=2]
    C -->|a dagger 升算符| D[n=3]
    D -->|a 降算符| C
    C -->|a 降算符| B
    B -->|a 降算符| A
    A --> E[Zero point energy 零點能]
```

## Deep Dive 4：氫原子 Deep Dive 4: The Hydrogen Atom

氫原子是量子力學的試金石：一個電子在質子的庫侖勢中運動，兩體問題先化為質心運動與相對運動，相對運動的薛丁格方程在球坐標中分離為徑向與角向兩部分。角向部分給出球諧函數 $Y_\ell^{m_\ell}$ 與角動量量子數，徑向部分給出能量量子化 $E_n=-13.6\,\mathrm{eV}/n^2$。這一結果一舉解釋了巴耳末系等光譜規律與原子的穩定性，是量子力學早期最決定性的勝利。

The hydrogen atom is the touchstone of quantum mechanics: an electron moves in the Coulomb potential of a proton, the two-body problem first reduces to centre-of-mass and relative motion, and the Schrödinger equation for the relative motion separates in spherical coordinates into radial and angular parts. The angular part yields spherical harmonics $Y_\ell^{m_\ell}$ and angular momentum quantum numbers, while the radial part yields the energy quantisation $E_n=-13.6\,\mathrm{eV}/n^2$. This result explained at a stroke spectral regularities such as the Balmer series and the stability of the atom, and was the most decisive early victory of quantum mechanics.

$$E_n=-\frac{13.6\ \mathrm{eV}}{n^2},\qquad a_0=\frac{4\pi\varepsilon_0\hbar^2}{m_e e^2}\approx0.529\ \text{Å},\qquad \psi_{100}=\frac{1}{\sqrt{\pi a_0^3}}e^{-r/a_0}$$

量子數的取值規則必須熟練：主量子數 $n=1,2,\dots$；軌道量子數 $\ell=0,1,\dots,n-1$；磁量子數 $m_\ell=-\ell,\dots,+\ell$。給定 $n$，不計自旋的簡併度為 $n^2$。徑向概率密度 $P(r)=r^2\lvert R(r)\rvert^2$ 與 $\lvert\psi\rvert^2$ 不同：基態 $\lvert\psi\rvert^2$ 在核處最大，但 $P(r)$ 在玻爾半徑 $a_0$ 處最大，因為球殼體積隨 $r^2$ 增長。混淆這兩者是氫原子習題的經典錯誤。

The rules for quantum numbers must be mastered: the principal quantum number $n=1,2,\dots$; the orbital quantum number $\ell=0,1,\dots,n-1$; and the magnetic quantum number $m_\ell=-\ell,\dots,+\ell$. For given $n$ the degeneracy, ignoring spin, is $n^2$. The radial probability density $P(r)=r^2\lvert R(r)\rvert^2$ differs from $\lvert\psi\rvert^2$: for the ground state $\lvert\psi\rvert^2$ is maximal at the nucleus, but $P(r)$ peaks at the Bohr radius $a_0$, because the spherical shell volume grows as $r^2$. Confusing these two is the classic error in hydrogen problems.

氫原子的圖像也劃定了本課程的邊界：精細結構、自旋—軌道耦合與蘭姆位移需要相對論修正與量子電動力學，不在本課程範圍，但知道它們的存在能防止把 $E_n$ 公式誤當作終極真理。對跨列的化學學生而言，$\ell$ 與 $m_\ell$ 決定的軌道形狀——$s$ 軌道的球對稱、$p$ 軌道的啞鈴形——正是化學鍵方向性的來源；物理的角動量代數與化學的軌道圖像在此合流。

The hydrogen picture also marks the boundary of this course: fine structure, spin–orbit coupling, and the Lamb shift require relativistic corrections and quantum electrodynamics and lie outside its scope, but knowing of their existence prevents mistaking the $E_n$ formula for ultimate truth. For cross-listed chemistry students, the orbital shapes determined by $\ell$ and $m_\ell$ — the spherical symmetry of $s$ orbitals and the dumbbell shape of $p$ orbitals — are precisely the source of the directionality of chemical bonds; the physicist's angular momentum algebra and the chemist's orbital picture converge here.

```mermaid
graph TD
    A[n=1] --> B[1s]
    C[n=2] --> D[2s]
    C --> E[2p]
    F[n=3] --> G[3s]
    F --> H[3p]
    F --> I[3d]
    B --> J[Ground -13.6 eV 基態]
    D --> K[-3.4 eV]
    E --> K
    G --> L[-1.51 eV]
    H --> L
    I --> L
```

## Deep Dive 5：角動量與自旋入門 Deep Dive 5: Introduction to Angular Momentum and Spin

角動量代數是對易關係威力的最佳展示。由 $[\hat L_x,\hat L_y]=i\hbar\hat L_z$ 及其循環置換出發，定義升降算符 $\hat L_\pm=\hat L_x\pm i\hat L_y$，可以證明 $\hat{\mathbf L}^2$ 的本徵值為 $\ell(\ell+1)\hbar^2$、$\hat L_z$ 的本徵值為 $m\hbar$，且 $|m|\le\ell$。注意總角動量大小是 $\sqrt{\ell(\ell+1)}\hbar$ 而非 $\ell\hbar$：即使 $m=\ell$ 取最大值，角動量矢量也永遠不能完全對齊 $z$ 軸，這是量子不確定性的幾何表現，常以「錐面模型」圖示。

Angular momentum algebra is the best demonstration of the power of commutation relations. Starting from $[\hat L_x,\hat L_y]=i\hbar\hat L_z$ and its cyclic permutations, and defining ladder operators $\hat L_\pm=\hat L_x\pm i\hat L_y$, one proves that $\hat{\mathbf L}^2$ has eigenvalues $\ell(\ell+1)\hbar^2$ and $\hat L_z$ has eigenvalues $m\hbar$ with $|m|\le\ell$. Note that the magnitude of total angular momentum is $\sqrt{\ell(\ell+1)}\hbar$, not $\ell\hbar$: even at maximal $m=\ell$ the angular momentum vector can never align fully with the $z$ axis, a geometric expression of quantum uncertainty often drawn as the cone model.

$$\hat{\mathbf L}^2 Y_\ell^{m}=\ell(\ell+1)\hbar^2 Y_\ell^{m},\qquad \hat L_z Y_\ell^{m}=m\hbar Y_\ell^{m},\qquad \hat L_\pm Y_\ell^{m}=\hbar\sqrt{\ell(\ell+1)-m(m\pm1)}\,Y_\ell^{m\pm1}$$

自旋是角動量代數允許、但軌道圖像無法提供的自由度：電子自旋量子數 $s=\tfrac12$，$\hat S_z$ 只有 $\pm\hbar/2$ 兩個本徵值，態用二分量旋量表示，算符用泡利矩陣表示。斯特恩—格拉赫實驗中銀原子束分裂為兩束而非連續分布，是自旋量子化的直接證據。必須強調：自旋不是電子繞自身軸的古典自轉，那種圖像會給出超光速的表面速度；自旋是內稟角動量，只能以代數與量度結果來定義。

Spin is a degree of freedom allowed by angular momentum algebra but not provided by the orbital picture: the electron has spin quantum number $s=\tfrac12$, $\hat S_z$ has only the two eigenvalues $\pm\hbar/2$, states are represented by two-component spinors, and operators by the Pauli matrices. The splitting of a silver atom beam into two beams rather than a continuous distribution in the Stern–Gerlach experiment is direct evidence of spin quantisation. It must be stressed that spin is not classical rotation of the electron about its own axis, a picture that would imply superluminal surface speeds; spin is intrinsic angular momentum, definable only through its algebra and measurement outcomes.

自旋的引入使氫原子每個空間態可容納兩個電子，配合泡利不相容原理，便得到元素週期表的殼層結構：$n=1$ 殼層容納兩個電子，$n=2$ 殼層容納八個，依此類推。雖然多電子原子的定量處理需要近似方法，但殼層填充的定性圖像已足以解釋化學週期性。這正是跨列課程的價值所在：同一套角動量代數，在物理系通向光譜與磁場效應，在化學系通向週期表與成鍵。

Introducing spin lets each spatial state of hydrogen accommodate two electrons, and together with the Pauli exclusion principle this yields the shell structure of the periodic table: the $n=1$ shell holds two electrons, the $n=2$ shell holds eight, and so on. Although quantitative treatment of many-electron atoms requires approximation methods, the qualitative shell-filling picture already suffices to explain chemical periodicity. This is precisely the value of the cross-listed course: the same angular momentum algebra leads, in physics, to spectra and magnetic-field effects, and in chemistry, to the periodic table and bonding.

```mermaid
stateDiagram-v2
    [*] --> SpinUp: Sz = +hbar/2
    [*] --> SpinDown: Sz = -hbar/2
    SpinUp --> SpinDown: Measure Sx then Sz
    SpinDown --> SpinUp: Measure Sx then Sz
    SpinUp --> SpinUp: Measure Sz again
    SpinDown --> SpinDown: Measure Sz again
```

## 詳解 Worked Solutions

### 詳解 1：高斯波包的歸一化與不確定度 Solution 1: Normalisation and Uncertainty of a Gaussian Packet

設波函數 $\psi(x)=(2\pi\sigma^2)^{-1/4}\exp(-x^2/(4\sigma^2))$，先驗證歸一化：$\lvert\psi\rvert^2$ 是方差為 $\sigma^2$ 的高斯分布，積分等於一。位置期望值因被積函數為奇函數而為零，$\langle x^2\rangle=\sigma^2$，故 $\Delta x=\sigma$。動量期望值同樣為零，$\langle p^2\rangle=\hbar^2/(4\sigma^2)$ 可由求導積分或傅里葉變換得到，故 $\Delta p=\hbar/(2\sigma)$，乘積 $\Delta x\Delta p=\hbar/2$ 恰好飽和不確定性下限。高斯波包因此是最小不確定態，這解釋了它在量子光學與冷原子物理中的核心地位。

Let the wavefunction be $\psi(x)=(2\pi\sigma^2)^{-1/4}\exp(-x^2/(4\sigma^2))$. First verify normalisation: $\lvert\psi\rvert^2$ is a Gaussian distribution of variance $\sigma^2$, integrating to one. The position expectation vanishes because the integrand is odd, and $\langle x^2\rangle=\sigma^2$, so $\Delta x=\sigma$. The momentum expectation likewise vanishes, and $\langle p^2\rangle=\hbar^2/(4\sigma^2)$ follows by differentiation under the integral or by Fourier transform, so $\Delta p=\hbar/(2\sigma)$ and the product $\Delta x\Delta p=\hbar/2$ exactly saturates the uncertainty bound. The Gaussian packet is therefore a minimum-uncertainty state, which explains its central role in quantum optics and cold-atom physics.

- 計算：取 $\sigma=1\,\mathrm{nm}=10^{-9}\,\mathrm{m}$，則 $\Delta p=\hbar/(2\sigma)\approx5.3\times10^{-26}\,\mathrm{kg\,m/s}$。
- Calculation: for $\sigma=1\,\mathrm{nm}$, $\Delta p\approx5.3\times10^{-26}\,\mathrm{kg\,m/s}$, giving $\Delta v=\Delta p/m_e\approx5.8\times10^{4}\,\mathrm{m/s}$ for an electron.

### 詳解 2：無限深勢阱中電子的能級 Solution 2: Electron Levels in an Infinite Well

電子被困在寬 $a=1\,\mathrm{nm}$ 的無限深勢阱中，基態能量 $E_1=\pi^2\hbar^2/(2m_ea^2)$。代入數值：分子 $\pi^2(1.055\times10^{-34})^2\approx1.10\times10^{-67}$，分母 $2(9.11\times10^{-31})(10^{-9})^2\approx1.82\times10^{-48}$，比值約 $6.0\times10^{-20}\,\mathrm{J}$，即約 $0.38\,\mathrm{eV}$。第一激發態能量為 $4E_1\approx1.5\,\mathrm{eV}$，躍遷光子能量 $3E_1\approx1.13\,\mathrm{eV}$，對應近紅外波長約 $1100\,\mathrm{nm}$。阱寬縮小至 $0.5\,\mathrm{nm}$ 時能量增至四倍，躍遷移入可見光區，這正是量子點顏色可調的原理。

An electron is confined in an infinite well of width $a=1\,\mathrm{nm}$, with ground energy $E_1=\pi^2\hbar^2/(2m_ea^2)$. Substituting numbers, the numerator $\pi^2(1.055\times10^{-34})^2\approx1.10\times10^{-67}$ and denominator $2(9.11\times10^{-31})(10^{-9})^2\approx1.82\times10^{-48}$ give about $6.0\times10^{-20}\,\mathrm{J}$, or roughly $0.38\,\mathrm{eV}$. The first excited state lies at $4E_1\approx1.5\,\mathrm{eV}$, so the transition photon has energy $3E_1\approx1.13\,\mathrm{eV}$, corresponding to near-infrared wavelength near $1100\,\mathrm{nm}$. Halving the width to $0.5\,\mathrm{nm}$ quadruples the energies and moves the transition into the visible, which is the principle behind colour-tunable quantum dots.

- 檢查：$E_n\propto n^2/a^2$，量綱為能量，$a\to\infty$ 時能級趨於連續，符合自由粒子極限。
- Check: $E_n\propto n^2/a^2$ has dimensions of energy and the levels merge into a continuum as $a\to\infty$, matching the free-particle limit.

### 詳解 3：勢阱基態中特定區間的概率 Solution 3: Probability in a Subinterval of the Well Ground State

求無限深勢阱基態粒子出現在中央一半區間 $a/4<x<3a/4$ 的概率。積分 $P=\int_{a/4}^{3a/4}(2/a)\sin^2(\pi x/a)\,dx$，用恆等式 $\sin^2\theta=(1-\cos2\theta)/2$ 化簡，得 $P=\tfrac12+1/\pi\approx0.82$。古典粒子在阱內均勻分布，同一區間概率只有 $0.50$；量子基態集中於中央，概率顯著更高。第一激發態在中央有節點，同一區間概率降至 $\tfrac12-1/\pi\approx0.18$，節點結構對概率分布的影響一目了然。

Find the probability that a particle in the ground state of an infinite well lies in the central half $a/4<x<3a/4$. The integral $P=\int_{a/4}^{3a/4}(2/a)\sin^2(\pi x/a)\,dx$, simplified with $\sin^2\theta=(1-\cos2\theta)/2$, gives $P=\tfrac12+1/\pi\approx0.82$. A classical particle is uniformly distributed in the well, giving only $0.50$ for the same interval; the quantum ground state concentrates at the centre, giving a markedly higher probability. The first excited state has a node at the centre, and the same interval probability falls to $\tfrac12-1/\pi\approx0.18$, making the effect of nodal structure on the distribution immediately visible.

- 要點：概率是 $\lvert\psi\rvert^2$ 的積分而非 $\psi$ 的積分，節點處概率密度為零。
- Point: probability is the integral of $\lvert\psi\rvert^2$, not of $\psi$, and the density vanishes at nodes.

### 詳解 4：矩形勢壘的穿隧估算 Solution 4: Estimating Tunnelling Through a Rectangular Barrier

電子能量 $E=1\,\mathrm{eV}$，勢壘高度 $V_0=2\,\mathrm{eV}$、寬度 $L=0.5\,\mathrm{nm}$。衰減常數 $\kappa=\sqrt{2m_e(V_0-E)}/\hbar$，其中 $V_0-E=1\,\mathrm{eV}=1.60\times10^{-19}\,\mathrm{J}$，代入得 $\kappa\approx5.1\times10^{9}\,\mathrm{m^{-1}}$。透射係數 $T\approx e^{-2\kappa L}=e^{-5.1}\approx6\times10^{-3}$，即約千分之六的入射電子穿過。壘寬增加到 $1\,\mathrm{nm}$ 時指數加倍，$T$ 降至約 $4\times10^{-5}$；這種對距離的極端敏感正是穿隧顯微鏡能分辨原子台階的原因。

An electron of energy $E=1\,\mathrm{eV}$ meets a barrier of height $V_0=2\,\mathrm{eV}$ and width $L=0.5\,\mathrm{nm}$. The decay constant $\kappa=\sqrt{2m_e(V_0-E)}/\hbar$ with $V_0-E=1\,\mathrm{eV}=1.60\times10^{-19}\,\mathrm{J}$ gives $\kappa\approx5.1\times10^{9}\,\mathrm{m^{-1}}$. The transmission coefficient $T\approx e^{-2\kappa L}=e^{-5.1}\approx6\times10^{-3}$, so about six per thousand incident electrons get through. Doubling the width to $1\,\mathrm{nm}$ doubles the exponent and drops $T$ to about $4\times10^{-5}$; this extreme distance sensitivity is why a tunnelling microscope can resolve atomic steps.

- 近似條件：厚壘近似要求 $\kappa L\gg1$；此例 $\kappa L\approx2.6$，估算僅為數量級正確。
- Validity: the thick-barrier approximation requires $\kappa L\gg1$; here $\kappa L\approx2.6$, so the estimate is order-of-magnitude only.

### 詳解 5：階梯勢的反射係數 Solution 5: Reflection Coefficient at a Potential Step

粒子從左入射到勢能階梯：左側 $V=0$、右側 $V=V_0$，且 $E>V_0$。兩側波數 $k_1=\sqrt{2mE}/\hbar$、$k_2=\sqrt{2m(E-V_0)}/\hbar$，匹配波函數與導數得反射振幅 $r=(k_1-k_2)/(k_1+k_2)$，反射係數 $R=\lvert r\rvert^2$。若 $E=2V_0$，則 $k_2=k_1/\sqrt2$，$R=((\sqrt2-1)/(\sqrt2+1))^2\approx0.029$，即約百分之三的概率流被反射，古典圖像卻預言零反射。$E$ 剛高於 $V_0$ 時 $k_2\to0$，$R\to1$，粒子幾乎必然反射，與直覺中「勉強越過」的圖像形成對比。

A particle is incident from the left on a potential step with $V=0$ on the left, $V=V_0$ on the right, and $E>V_0$. The wave numbers are $k_1=\sqrt{2mE}/\hbar$ and $k_2=\sqrt{2m(E-V_0)}/\hbar$; matching the wavefunction and its derivative gives reflection amplitude $r=(k_1-k_2)/(k_1+k_2)$ and reflection coefficient $R=\lvert r\rvert^2$. If $E=2V_0$ then $k_2=k_1/\sqrt2$ and $R=((\sqrt2-1)/(\sqrt2+1))^2\approx0.029$, so about three percent of the probability current is reflected, whereas the classical picture predicts no reflection. As $E$ approaches $V_0$ from above, $k_2\to0$ and $R\to1$, so the particle is almost certainly reflected, contrary to the intuitive picture of barely making it over.

- 透射係數：$T=(k_2/k_1)\lvert t\rvert^2=4k_1k_2/(k_1+k_2)^2$，驗證 $R+T=1$。
- Transmission: $T=(k_2/k_1)\lvert t\rvert^2=4k_1k_2/(k_1+k_2)^2$, verifying $R+T=1$.

### 詳解 6：諧振子的零點能與分子振動 Solution 6: Zero-Point Energy and Molecular Vibration

一氧化碳分子振動頻率約 $\nu=6.4\times10^{13}\,\mathrm{Hz}$，角頻率 $\omega=2\pi\nu\approx4.0\times10^{14}\,\mathrm{rad/s}$。振動能級間距 $\hbar\omega\approx4.2\times10^{-20}\,\mathrm{J}\approx0.26\,\mathrm{eV}$，零點能為其一半，約 $0.13\,\mathrm{eV}$。室溫熱能 $k_BT\approx0.026\,\mathrm{eV}$ 遠小於間距，故室溫下分子幾乎全處於振動基態，這解釋了為何振動自由度對室溫熱容貢獻甚微——古典均分定理在此失效，必須用量子凍結圖像。

The vibrational frequency of carbon monoxide is about $\nu=6.4\times10^{13}\,\mathrm{Hz}$, so $\omega=2\pi\nu\approx4.0\times10^{14}\,\mathrm{rad/s}$. The vibrational level spacing is $\hbar\omega\approx4.2\times10^{-20}\,\mathrm{J}\approx0.26\,\mathrm{eV}$, and the zero-point energy is half of this, about $0.13\,\mathrm{eV}$. Room-temperature thermal energy $k_BT\approx0.026\,\mathrm{eV}$ is far below the spacing, so at room temperature molecules sit almost entirely in the vibrational ground state, explaining why vibrational degrees of freedom contribute so little to room-temperature heat capacity: classical equipartition fails here and the quantum freeze-out picture is required.

- 對照：轉動能級間距小得多，室溫下已充分激發，行為接近古典。
- Contrast: rotational level spacings are much smaller and are well excited at room temperature, behaving nearly classically.

### 詳解 7：升降算符求期望值 Solution 7: Expectation Values via Ladder Operators

用升降算符求振子第 $n$ 態的 $\langle x^2\rangle$ 與 $\langle p^2\rangle$。寫 $x=\sqrt{\hbar/(2m\omega)}(\hat a+\hat a^\dagger)$，平方後含 $\hat a^2$、$\hat a^{\dagger2}$、$\hat a\hat a^\dagger$、$\hat a^\dagger\hat a$ 四項；在本徵態期望值中，前兩項因改變量子數而為零，後兩項用 $\hat a^\dagger\hat a\lvert n\rangle=n\lvert n\rangle$ 與對易關係得 $\langle x^2\rangle=(\hbar/(2m\omega))(2n+1)$。同理 $\langle p^2\rangle=(m\hbar\omega/2)(2n+1)$。於是平均動能與平均勢能各等於總能量一半，量子振子滿足維里定理的均分形式。

Use ladder operators to find $\langle x^2\rangle$ and $\langle p^2\rangle$ in oscillator state $n$. Writing $x=\sqrt{\hbar/(2m\omega)}(\hat a+\hat a^\dagger)$ and squaring gives terms $\hat a^2$, $\hat a^{\dagger2}$, $\hat a\hat a^\dagger$, and $\hat a^\dagger\hat a$; in an eigenstate expectation value the first two vanish because they change the quantum number, while the last two, using $\hat a^\dagger\hat a\lvert n\rangle=n\lvert n\rangle$ and the commutator, give $\langle x^2\rangle=(\hbar/(2m\omega))(2n+1)$. Similarly $\langle p^2\rangle=(m\hbar\omega/2)(2n+1)$. Hence mean kinetic and mean potential energies each equal half the total energy: the quantum oscillator satisfies the equipartition form of the virial theorem.

- 不確定度：$\Delta x\Delta p=(n+\tfrac12)\hbar$，基態取最小值 $\hbar/2$。
- Uncertainty: $\Delta x\Delta p=(n+\tfrac12)\hbar$, minimal at $\hbar/2$ in the ground state.

### 詳解 8：氫原子巴耳末線與電離能 Solution 8: Balmer Lines and Ionisation Energy of Hydrogen

氫原子從 $n=3$ 躍遷到 $n=2$ 發射的光子能量 $\Delta E=13.6(1/4-1/9)\,\mathrm{eV}\approx1.89\,\mathrm{eV}$，波長 $\lambda=hc/\Delta E\approx1240/1.89\approx656\,\mathrm{nm}$，正是巴耳末系的紅色 H-alpha 線。從基態電離需要 $13.6\,\mathrm{eV}$，對應波長約 $91\,\mathrm{nm}$ 的遠紫外光子。萊曼系躍遷至基態、巴耳末系躍遷至 $n=2$、帕邢系躍遷至 $n=3$，三個系列由同一個 $E_n$ 公式統一，這種統一性是量子理論說服力的核心例證。

A hydrogen transition from $n=3$ to $n=2$ emits a photon of energy $\Delta E=13.6(1/4-1/9)\,\mathrm{eV}\approx1.89\,\mathrm{eV}$ and wavelength $\lambda=hc/\Delta E\approx1240/1.89\approx656\,\mathrm{nm}$, exactly the red H-alpha line of the Balmer series. Ionisation from the ground state requires $13.6\,\mathrm{eV}$, corresponding to a far-ultraviolet photon of wavelength about $91\,\mathrm{nm}$. The Lyman series ends on the ground state, the Balmer series on $n=2$, and the Paschen series on $n=3$; all three are unified by the single $E_n$ formula, and this unification is a core exhibit of the persuasive power of quantum theory.

- 計算捷徑：$hc\approx1240\,\mathrm{eV\,nm}$，光譜估算時應熟練使用。
- Shortcut: $hc\approx1240\,\mathrm{eV\,nm}$ should be used fluently in spectral estimates.

### 詳解 9：氫基態的徑向概率與期望半徑 Solution 9: Radial Probability and Mean Radius in the Hydrogen Ground State

氫基態 $\psi_{100}=(\pi a_0^3)^{-1/2}e^{-r/a_0}$，徑向概率密度 $P(r)=4\pi r^2\lvert\psi\rvert^2=(4r^2/a_0^3)e^{-2r/a_0}$。對 $P(r)$ 求導令其為零，得最概然半徑 $r=a_0$，與玻爾模型半徑重合，但含義完全不同：這裡 $a_0$ 只是分布峰值，電子並非在該半徑上運行。期望半徑 $\langle r\rangle=\int_0^\infty rP(r)\,dr=\tfrac32a_0$，大於最概然值，因為分布有長尾。量度到 $r>2a_0$ 的概率積分約為 $0.24$，顯示基態電子有相當概率遠離核。

For the hydrogen ground state $\psi_{100}=(\pi a_0^3)^{-1/2}e^{-r/a_0}$, the radial probability density is $P(r)=4\pi r^2\lvert\psi\rvert^2=(4r^2/a_0^3)e^{-2r/a_0}$. Setting the derivative of $P(r)$ to zero gives the most probable radius $r=a_0$, coinciding with the Bohr model radius but with entirely different meaning: here $a_0$ is merely the peak of a distribution, not a radius at which the electron travels. The mean radius $\langle r\rangle=\int_0^\infty rP(r)\,dr=\tfrac32a_0$ exceeds the most probable value because the distribution has a long tail. The probability of measuring $r>2a_0$ integrates to about $0.24$, showing that the ground-state electron has substantial probability of being far from the nucleus.

- 積分工具：$\int_0^\infty r^n e^{-\alpha r}dr=n!/\alpha^{n+1}$，氫原子計算反覆使用。
- Integral tool: $\int_0^\infty r^n e^{-\alpha r}dr=n!/\alpha^{n+1}$ is used repeatedly in hydrogen calculations.

### 詳解 10：自旋量度與斯特恩—格拉赫序列 Solution 10: Spin Measurement and a Stern–Gerlach Sequence

電子自旋態初為 $\hat S_z$ 本徵態 $\lvert+z\rangle$，先量度 $\hat S_x$：把 $\lvert+z\rangle$ 展開為 $\hat S_x$ 本徵態的等權疊加 $( \lvert+x\rangle+\lvert-x\rangle)/\sqrt2$，故得 $\pm\hbar/2$ 的概率各為二分之一，量度後態塌縮為相應本徵態。隨後再量度 $\hat S_z$，無論中間結果為何，得 $+\hbar/2$ 與 $-\hbar/2$ 的概率又各為二分之一。最初確定的 $S_z$ 信息被中間的 $S_x$ 量度完全抹除，這定量展示了不對易可觀測量的量度互擾，而非儀器粗糙所致。

An electron spin begins in the $\hat S_z$ eigenstate $\lvert+z\rangle$, and $\hat S_x$ is measured first: expanding $\lvert+z\rangle$ as the equal superposition $(\lvert+x\rangle+\lvert-x\rangle)/\sqrt2$ of $\hat S_x$ eigenstates, the outcomes $\pm\hbar/2$ each occur with probability one half, and after measurement the state collapses to the corresponding eigenstate. Measuring $\hat S_z$ again afterwards, the outcomes $+\hbar/2$ and $-\hbar/2$ each occur with probability one half regardless of the intermediate result. The initially definite $S_z$ information is completely erased by the intervening $S_x$ measurement, quantitatively displaying the mutual disturbance of measurements of non-commuting observables, rather than any clumsiness of the apparatus.

- 概率計算：$P=\lvert\langle+x|+z\rangle\rvert^2=\tfrac12$，玻恩規則的矩陣形式。
- Probability: $P=\lvert\langle+x|+z\rangle\rvert^2=\tfrac12$, the matrix form of the Born rule.

```mermaid
pie title Study allocation for QM I 學習時間分配
    "Wells and tunnelling 勢阱穿隧" : 25
    "Oscillator 振子" : 20
    "Hydrogen 氫原子" : 25
    "Angular momentum spin 角動量自旋" : 20
    "Formalism 形式理論" : 10
```

## 深度總結 Deep Summary

回顧全課程，一條主線貫穿始終：態是希爾伯特空間中的向量，動力學由哈密頓量生成，量度結果與概率由本徵值問題與玻恩規則給出。勢阱、振子與氫原子是這條主線的三個具體實現，分別展示邊界條件量子化、代數階梯與球對稱分離變量三種核心技巧。角動量與自旋則顯示，同一套代數既能描述空間運動，也能描述無古典對應的內稟自由度。把這四個模型吃透，後續的微擾理論、散射理論與多粒子系統便只是工具的擴充，而非觀念的革命。

Looking back over the course, one thread runs throughout: the state is a vector in Hilbert space, dynamics is generated by the Hamiltonian, and measurement outcomes with their probabilities are given by the eigenvalue problem and the Born rule. Wells, the oscillator, and hydrogen are three concrete realisations of this thread, exhibiting respectively quantisation by boundary conditions, algebraic ladders, and separation of variables under spherical symmetry. Angular momentum and spin show that the same algebra describes both spatial motion and intrinsic degrees of freedom with no classical counterpart. Master these four models and later perturbation theory, scattering theory, and many-particle systems become extensions of tools rather than revolutions of concepts.

對跨列學生而言，本課程的遷移價值尤其明顯。化學學生將在量子化學中重遇氫原子軌道與自旋，材料學生將在固體物理中重遇勢阱與穿隧，物理學生則將在量子力學二中把形式理論推向微擾與散射。無論去向如何，「先寫哈密頓量、再問對稱性、最後檢查極限」的工作流程都將反覆使用。建議結課時親手重做三個推導：概率守恆、振子代數解、氫原子量子數規則，並各用一頁紙寫清前提與結論。

For cross-listed students the transfer value of this course is especially clear. Chemistry students will meet hydrogen orbitals and spin again in quantum chemistry, materials students will meet wells and tunnelling again in solid-state physics, and physics students will push the formalism toward perturbation and scattering in Quantum Mechanics II. Whatever the destination, the workflow of writing the Hamiltonian first, asking about symmetry second, and checking limits last will be used repeatedly. At the end of the course, redo three derivations by hand — probability conservation, the algebraic oscillator solution, and the hydrogen quantum-number rules — writing the premises and conclusions of each on a single page.

常見誤解清單值得最後重申：波函數不是物質波的位移；不確定性不是儀器誤差；自旋不是自轉；穿隧不是粒子「借能量」越壘；定態中粒子並非靜止，動量分布依然存在。逐一檢視自己是否曾持有這些圖像，並用本課程的計算結果逐一替換，是把知識轉化為理解的最後一步。量子力學的困難不在數學，而在於持續用新圖像取代舊直覺；這正是它值得一門完整課程的原因。

A list of common misconceptions deserves a final restatement: the wavefunction is not the displacement of a material wave; uncertainty is not instrument error; spin is not rotation; tunnelling is not a particle borrowing energy to cross a barrier; and in a stationary state the particle is not at rest, since a momentum distribution persists. Examining whether you have held each of these pictures, and replacing them one by one with the calculational results of this course, is the final step in converting knowledge into understanding. The difficulty of quantum mechanics lies not in its mathematics but in persistently replacing old intuitions with new pictures, which is exactly why it merits a full course.

## 自學建議 Study Guidance

自學時建議以一本主教材為骨幹、另一本為對照：先讀概念闡述，再合上書重做推導，最後做習題並核對量綱與極限。每週至少完成一道需要完整匹配邊界條件的勢阱或勢壘題、一道升降算符題與一道氫原子概率積分題，三類題目覆蓋本課程的主要計算技能。用 Python 繪製波函數與概率密度圖——改變阱寬、勢壘高度與量子數觀察變化——能把抽象公式轉化為可視直覺，成本卻很低。

For self-study, use one main textbook as the backbone and another for cross-checking: read the conceptual exposition first, then close the book and redo the derivation, and finally work problems while checking dimensions and limits. Each week complete at least one well or barrier problem requiring full boundary matching, one ladder-operator problem, and one hydrogen probability integral; these three types cover the main calculational skills of the course. Plotting wavefunctions and probability densities in Python, varying width, barrier height, and quantum numbers to watch the changes, converts abstract formulas into visual intuition at very low cost.

## References

- Born (1926). M. Born, Zur Quantenmechanik der Stoßvorgänge. Zeitschrift für Physik, 37, 863–867.
- Schrödinger (1926). E. Schrödinger, Quantisierung als Eigenwertproblem. Annalen der Physik, 384, 361–376.
- Heisenberg (1927). W. Heisenberg, Über den anschaulichen Inhalt der quantentheoretischen Kinematik und Mechanik. Zeitschrift für Physik, 43, 172–198.
- Dirac (1930). P. A. M. Dirac, The Principles of Quantum Mechanics. Oxford: Clarendon Press.
- Griffiths & Schroeter (2018). D. J. Griffiths and D. F. Schroeter, Introduction to Quantum Mechanics (3rd ed.). Cambridge: Cambridge University Press.
- Shankar (1994). R. Shankar, Principles of Quantum Mechanics (2nd ed.). New York: Plenum Press.
