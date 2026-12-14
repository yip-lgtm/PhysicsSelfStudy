# MPhil Qualifying Exam Practice — Physics (Enriched Deep Study Edition)

> 研究生資格考試練習：經典力學、電磁學、量子力學與統計力學的問題策略、限時練習與完整詳解。
> Qualifying-exam practice: problem strategies, timed practice, and worked solutions in classical mechanics, electromagnetism, quantum mechanics, and statistical mechanics.

本章不陳述任何大學的官方考試規則、及格線、時長或允許攜帶的資料，因為這些規定因院校與年份而異，必須以考生所屬院校當年發布的文件為準；本章只提供可遷移的物理內容與作答訓練方法，並把每道練習都當作「在有限時間內把推理寫清楚」的訓練。
This chapter states no university's official examination rules, pass marks, durations, or permitted materials, because such regulations vary by institution and year and must be taken from the candidate's own institution for that year; it provides only transferable physics content and answer-writing training, treating every exercise as practice in making reasoning clear under a time limit.

資格考試型題目與日常習題的差別，不在於公式更冷僻，而在於它同時考查三件事：能否迅速辨認物理結構，能否在不查書的情況下重建關鍵推導，以及能否在答案不完整時仍留下可評分的推理骨架；因此本章的每一節都按「辨認—建模—計算—檢查」四步組織。
What distinguishes qualifying-exam-style problems from ordinary homework is not more obscure formulae, but that they test three things at once: rapid recognition of physical structure, reconstruction of key derivations without a book, and leaving a markable skeleton of reasoning even when the final answer is incomplete; every section here is therefore organised as recognise, model, compute, and check.

## 雙語關鍵概念表 Bilingual Key Concepts Table

| 中文概念 | English concept | 核心關係 Core relation | 考場用途 Exam use |
|---|---|---|---|
| 作用量 | action | $S=\int L\,dt$ | 由變分得運動方程 |
| 拉格朗日量 | Lagrangian | $L=T-V$（常見情形） | 選廣義坐標 |
| 哈密頓量 | Hamiltonian | $H=\sum p_i\dot q_i-L$ | 正則方程與守恆 |
| 共軛動量 | conjugate momentum | $p_i=\partial L/\partial\dot q_i$ | 辨認循環坐標 |
| 循環坐標 | cyclic coordinate | $\partial L/\partial q_i=0$ | 對應動量守恆 |
| 諾特定理 | Noether's theorem | 連續對稱性 $\to$ 守恆流 | 先找對稱性 |
| 有效勢 | effective potential | $V_{\rm eff}=V+\ell^2/2mr^2$ | 圓軌道與穩定性 |
| 離心勢壘 | centrifugal barrier | $\ell^2/2mr^2$ | 判斷能否到達原點 |
| 小振盪 | small oscillations | $\det(K-\omega^2M)=0$ | 簡正模頻率 |
| 簡正模 | normal mode | 本徵向量 | 耦合振子 |
| 泊松括號 | Poisson bracket | $\{q_i,p_j\}=\delta_{ij}$ | 正則變換判據 |
| 高斯定律 | Gauss's law | $\oint\mathbf E\cdot d\mathbf a=Q_{\rm enc}/\varepsilon_0$ | 高對稱電場 |
| 安培定律 | Ampère's law | $\oint\mathbf B\cdot d\mathbf l=\mu_0 I_{\rm enc}$ | 高對稱磁場 |
| 法拉第定律 | Faraday's law | $\mathcal E=-d\Phi_B/dt$ | 感應電動勢 |
| 位移電流 | displacement current | $\varepsilon_0\partial\mathbf E/\partial t$ | 電磁波的來源 |
| 坡印廷矢量 | Poynting vector | $\mathbf S=\mathbf E\times\mathbf H$ | 能流方向與大小 |
| 規範變換 | gauge transformation | $\mathbf A\to\mathbf A+\nabla\chi$ | 選方便的勢 |
| 邊界條件 | boundary conditions | $E_\parallel$、$D_\perp$ 跳變 | 界面問題 |
| 多極展開 | multipole expansion | 單極、偶極、四極 | 遠場近似 |
| 格林函數 | Green's function | $\nabla^2G=-\delta$（約定依文） | 點源疊加 |
| 波函數 | wavefunction | $\int|\psi|^2dx=1$ | 機率詮釋 |
| 算符 | operator | $\hat p=-i\hbar\partial_x$ | 本徵值問題 |
| 對易關係 | commutator | $[\hat x,\hat p]=i\hbar$ | 不確定性 |
| 本徵態 | eigenstate | $\hat A|a\rangle=a|a\rangle$ | 測量結果 |
| 疊加原理 | superposition | $|\psi\rangle=\sum c_n|n\rangle$ | 機率幅相加 |
| 隧穿 | tunnelling | $T\sim e^{-2\gamma a}$ | 勢壘穿透 |
| 微擾論 | perturbation theory | $E_n^{(1)}=\langle n|H'|n\rangle$ | 弱耦合修正 |
| 變分法 | variational method | $E_0\le\langle\psi|H|\psi\rangle$ | 基態能量上界 |
| 散射截面 | scattering cross-section | $d\sigma/d\Omega=|f(\theta)|^2$ | 散射振幅 |
| 自旋 | spin | $S^2=s(s+1)\hbar^2$ | 角動量代數 |
| 配分函數 | partition function | $Z=\sum e^{-\beta E_i}$ | 熱力學量生成函數 |
| 自由能 | Helmholtz free energy | $F=-k_BT\ln Z$ | 正則系綜 |
| 化學勢 | chemical potential | $\mu=(\partial F/\partial N)_{T,V}$ | 粒子交換 |
| 熵 | entropy | $S=k_B\ln\Omega$ | 微觀狀態計數 |
| 系綜 | ensemble | 微正則、正則、巨正則 | 按約束選系綜 |
| 漲落 | fluctuation | $\langle(\Delta E)^2\rangle=k_BT^2C_V$ | 二階導數 |
| 費米—狄拉克分布 | Fermi–Dirac distribution | $1/(e^{\beta(\epsilon-\mu)}+1)$ | 費米子佔據 |
| 玻色—愛因斯坦分布 | Bose–Einstein distribution | $1/(e^{\beta(\epsilon-\mu)}-1)$ | 玻色子佔據 |
| 德拜模型 | Debye model | $C_V\propto T^3$（低溫） | 固體熱容 |
| 相變 | phase transition | 自由能非解析性 | 序參量分析 |
| 限時練習 | timed practice | 先骨架後細節 | 分配作答時間 |
| 錯誤日誌 | error log | 分類記錄失分原因 | 針對性重練 |
| 量綱檢查 | dimensional check | 兩邊量綱一致 | 快速排錯 |
| 極限檢查 | limiting-case check | $\hbar\to0$、$T\to0$ 等 | 驗證答案合理性 |

## 如何使用本章 How to Use This Chapter

最有效的用法不是從頭讀到尾，而是先在限時條件下嘗試一道題，寫下自己能寫的全部步驟，然後才對照詳解，並把差距歸入四類之一：沒有辨認出結構、模型設定錯誤、計算失誤，或檢查缺失；這種歸類比單純記錄「做錯了」有用得多，因為四類錯誤需要四種不同的補救練習。
The most effective use is not to read from start to finish, but to attempt a problem under a time limit, write everything you can, and only then compare with the worked solution, classifying the gap as one of four kinds: failure to recognise the structure, a wrong model setup, a computational slip, or a missing check; this classification is far more useful than recording merely that you were wrong, because the four kinds of error need four different remedies.

閱讀詳解時要特別留意每一步的「觸發條件」：例如看到循環坐標就寫守恆量，看到高對稱性就用積分形式的麥克斯韋方程，看到弱微擾就先檢查簡併，看到熱庫就選正則系綜；資格考試的速度主要來自觸發條件與標準動作之間的自動連接，而不是來自計算本身更快。
When reading solutions, attend especially to the trigger for each step: a cyclic coordinate prompts a conserved quantity, high symmetry prompts the integral form of Maxwell's equations, a weak perturbation prompts a check for degeneracy, and a heat reservoir prompts the canonical ensemble; speed in a qualifying exam comes mainly from automatic links between triggers and standard moves, not from faster arithmetic.

```mermaid
flowchart TD
    A[讀題 Read] --> B{辨認結構 Recognise}
    B -->|對稱性 Symmetry| C[守恆量 Conserved quantity]
    B -->|邊界或界面 Boundary| D[邊界條件 Conditions]
    B -->|弱耦合 Weak coupling| E[微擾或變分 Perturbation]
    B -->|熱庫或粒子庫 Reservoir| F[選系綜 Ensemble]
    C --> G[寫骨架 Skeleton]
    D --> G
    E --> G
    F --> G
    G --> H[計算 Compute]
    H --> I[量綱與極限檢查 Check]
    I -->|不合理 Implausible| B
    I -->|合理 Plausible| J[結論 Conclusion]
```

上圖的關鍵在於檢查失敗時回到辨認階段，而不是在原計算上反覆修補，因為量綱錯誤或極限行為錯誤通常意味著模型本身選錯了，繼續算下去只會把錯誤算得更精確。
The key point of the diagram is that a failed check sends you back to recognition rather than to patching the same calculation, because a dimensional error or wrong limiting behaviour usually means the model itself was wrong, and continuing only computes the error more precisely.

## 四個領域的題型地圖 A Map of Problem Types in Four Areas

經典力學題通常圍繞廣義坐標的選擇、守恆量、有效勢、小振盪與正則變換展開，題面往往給出一個看似複雜的約束系統，真正的突破口是選對坐標使約束自動滿足；若坐標選得不好，方程數目與耦合程度都會膨脹，限時條件下幾乎無法完成。
Classical mechanics problems usually revolve around choice of generalised coordinates, conserved quantities, effective potentials, small oscillations, and canonical transformations, and the stem often presents an apparently complicated constrained system whose real breakthrough is choosing coordinates that satisfy the constraints automatically; with a poor choice, the number and coupling of equations balloon beyond what timed conditions allow.

電磁學題的分野在於對稱性是否足夠：對稱性足夠時用高斯或安培定律的積分形式幾行解決，對稱性不足時則要轉向勢、邊界條件、多極展開或格林函數；考生最常見的失分是對不具備所需對稱性的場強行套用積分定律。
Electromagnetism problems divide according to whether symmetry suffices: with enough symmetry, the integral forms of Gauss's or Ampère's law finish in a few lines, while without it one turns to potentials, boundary conditions, multipole expansions, or Green's functions; the commonest loss of marks is forcing an integral law onto a field lacking the required symmetry.

量子力學題要求先判斷用哪一種表象與哪一種近似：束縛態問題先看勢的形狀與邊界條件，微擾問題先查簡併，散射問題先寫漸近形式，含時問題先分清三種繪景中哪個量在演化；把這四個判斷寫在草稿紙頂端，往往比立即代入公式更省時間。
Quantum mechanics problems require first deciding which representation and which approximation to use: bound states begin with the shape of the potential and its boundary conditions, perturbation problems with a check for degeneracy, scattering with asymptotic forms, and time-dependent problems with which quantity evolves in each picture; writing these four judgements at the top of the scratch page often saves more time than substituting into formulae at once.

統計力學題的核心決策是選系綜與數狀態：先問系統與外界交換什麼（能量、體積、粒子），再決定用微正則、正則還是巨正則，然後才寫配分函數；許多看似困難的題目在選對系綜後只剩下對 $\ln Z$ 求導的機械步驟。
The core decision in statistical mechanics is choosing the ensemble and counting states: first ask what the system exchanges with its surroundings — energy, volume, particles — then choose microcanonical, canonical, or grand canonical, and only then write the partition function; many apparently hard problems reduce, after the right choice, to mechanically differentiating $\ln Z$.

```mermaid
mindmap
  root((資格考試 Qualifying))
    力學 Mechanics
      廣義坐標 Coordinates
      守恆量 Conservation
      小振盪 Oscillations
    電磁學 Electromagnetism
      對稱性 Symmetry
      邊界條件 Boundaries
      電磁波 Waves
    量子力學 Quantum
      本徵問題 Eigenproblems
      微擾 Perturbation
      散射 Scattering
    統計力學 Statistical
      系綜 Ensembles
      配分函數 Partition
      分布 Distributions
```

這張地圖的用途是考前自檢：對每個分支，考生應能不看書寫出其標誌方程、一個標準例題的骨架，以及一個常見陷阱；寫不出來的分支就是下一輪限時練習的優先目標，而不是再通讀一遍教材的理由。
The map serves as a pre-exam self-check: for each branch, you should be able to write from memory its signature equation, the skeleton of one standard example, and one common trap; a branch you cannot do this for is the priority target of the next timed session, not a reason to reread a textbook cover to cover.

## 五個心智模型 Five Mental Models

### 心智模型一：對稱性與守恆量互為表裡 Mental Model 1: Symmetry and Conservation Are Two Faces of One Fact

諾特定理指出，作用量的每一個連續對稱性都對應一個守恆量：時間平移不變給出能量守恆，空間平移不變給出動量守恆，轉動不變給出角動量守恆（Noether 1918）；在考場上這條定理的實用形式是反過來讀的——先在題面中找不變性，再立刻寫下守恆量，用它消去一個自由度。
Noether's theorem states that every continuous symmetry of the action corresponds to a conserved quantity: time-translation invariance gives energy conservation, space-translation invariance momentum conservation, and rotational invariance angular-momentum conservation (Noether 1918); its practical exam form is read backwards — find the invariance in the stem, immediately write the conserved quantity, and use it to eliminate a degree of freedom.

具體操作上，若拉格朗日量不顯含某個廣義坐標 $q_i$，該坐標稱為循環坐標，其共軛動量 $p_i=\partial L/\partial\dot q_i$ 守恆；若拉格朗日量不顯含時間，則哈密頓量（在常見條件下即總能量）守恆，這兩個判據應在寫任何運動方程之前先檢查。
Operationally, if the Lagrangian does not explicitly contain a generalised coordinate $q_i$, that coordinate is cyclic and its conjugate momentum $p_i=\partial L/\partial\dot q_i$ is conserved; if the Lagrangian does not explicitly contain time, the Hamiltonian — under common conditions the total energy — is conserved, and both criteria should be checked before writing any equation of motion.

$$p_i=\frac{\partial L}{\partial \dot q_i},\qquad \frac{\partial L}{\partial q_i}=0\ \Longrightarrow\ \dot p_i=0,\qquad \frac{\partial L}{\partial t}=0\ \Longrightarrow\ \frac{dH}{dt}=0$$

這個模型也會警告考生何時守恆量不存在：外加含時驅動破壞能量守恆，固定外勢破壞動量守恆，非中心力破壞角動量守恆；寫下「不守恆的原因」與寫下守恆量同樣能得分，因為它顯示考生理解守恆的條件而非背誦結論。
The model also warns when a conserved quantity does not exist: an explicitly time-dependent drive breaks energy conservation, a fixed external potential breaks momentum conservation, and a non-central force breaks angular-momentum conservation; stating why something is not conserved earns marks just as stating a conservation law does, because it shows understanding of conditions rather than recitation of conclusions.

### 心智模型二：變分原理是方程的生成器 Mental Model 2: The Variational Principle Generates Equations

從哈密頓原理 $\delta S=0$ 出發，歐拉—拉格朗日方程、哈密頓正則方程乃至場論中的運動方程都可系統地導出，因此忘記某條方程時，正確的恢復策略是寫下作用量或拉格朗日量再變分，而不是試圖回憶方程的最終形式（Goldstein 2002）。
Starting from Hamilton's principle $\delta S=0$, the Euler–Lagrange equations, Hamilton's canonical equations, and even field-theoretic equations of motion can be derived systematically, so when an equation is forgotten the correct recovery strategy is to write the action or Lagrangian and vary it, rather than trying to recall the equation's final form (Goldstein 2002).

$$\delta S=\delta\int_{t_1}^{t_2}L(q,\dot q,t)\,dt=0\ \Longrightarrow\ \frac{d}{dt}\frac{\partial L}{\partial\dot q_i}-\frac{\partial L}{\partial q_i}=0$$

變分思想在量子力學中以另一種面貌出現：基態能量是能量期望值的最小值，任意試探波函數給出的期望值都是基態能量的上界；同一個「極值」觀念在經典力學給出真實軌道，在量子力學給出能量估計，認出這種跨領域重複能大幅減少記憶負擔。
The variational idea reappears in quantum mechanics in another guise: the ground-state energy is the minimum of the energy expectation value, and any trial wavefunction gives an upper bound on it; the same notion of an extremum yields the true trajectory in classical mechanics and an energy estimate in quantum mechanics, and recognising such cross-area repetition greatly reduces memory load.

### 心智模型三：系綜是約束的語言 Mental Model 3: Ensembles Are the Language of Constraints

統計力學的三種系綜不是三套互相競爭的理論，而是同一系統在三種不同宏觀約束下的描述：孤立系統用微正則系綜，與熱庫接觸用正則系綜，同時與粒子庫接觸用巨正則系綜（Gibbs 1902）；選錯系綜的典型症狀是漲落公式差一個因子或化學勢無處安放。
The three ensembles of statistical mechanics are not three competing theories but descriptions of one system under three different macroscopic constraints: an isolated system uses the microcanonical ensemble, contact with a heat reservoir the canonical ensemble, and simultaneous contact with a particle reservoir the grand canonical ensemble (Gibbs 1902); the typical symptom of a wrong choice is a fluctuation formula off by a factor or a chemical potential with nowhere to go.

在熱力學極限下三種系綜給出的平均值一致，因為相對漲落按 $1/\sqrt{N}$ 縮小；但漲落本身、有限系統與相變附近的行為依賴系綜選擇，題目若問漲落或有限尺寸效應，考生必須先聲明所用系綜及其理由。
In the thermodynamic limit the three ensembles agree on mean values because relative fluctuations shrink as $1/\sqrt{N}$; but fluctuations themselves, finite systems, and behaviour near phase transitions depend on the ensemble, so a question about fluctuations or finite-size effects requires stating the ensemble and the reason for it first.

$$\frac{\sqrt{\langle(E-\langle E\rangle)^2\rangle}}{\langle E\rangle}\sim\frac{1}{\sqrt{N}}\xrightarrow[N\to\infty]{}0$$

### 心智模型四：表象選擇決定計算難度 Mental Model 4: Choice of Representation Sets the Difficulty

量子力學的薛定諤繪景、海森堡繪景與相互作用繪景在數學上等價，但計算難度差異巨大：含時微擾適合相互作用繪景，守恆量與對稱性論證適合海森堡繪景，定態問題適合薛定諤繪景（Dirac 1930；Sakurai 1994）。
The Schrödinger, Heisenberg, and interaction pictures of quantum mechanics are mathematically equivalent but differ enormously in computational difficulty: time-dependent perturbation suits the interaction picture, conserved quantities and symmetry arguments the Heisenberg picture, and stationary problems the Schrödinger picture (Dirac 1930; Sakurai 1994).

同樣的原則適用於電磁學的勢的選擇與力學的坐標選擇：規範、坐標與表象都是描述的自由，物理結果與之無關，但到達結果的路程長短與之密切相關；考場上花一分鐘選表象，往往省下十分鐘代數。
The same principle applies to choice of potentials in electromagnetism and coordinates in mechanics: gauge, coordinates, and representation are freedoms of description on which physical results do not depend, but on which the length of the path to the result depends closely; a minute spent choosing a representation in the exam often saves ten minutes of algebra.

```mermaid
sequenceDiagram
    participant Q as 題目 Problem
    participant S as 考生 Candidate
    participant R as 表象 Representation
    Q->>S: 給出系統與所問量 System and quantity asked
    S->>R: 判斷對稱性與約束 Judge symmetry and constraints
    R-->>S: 選定坐標/規範/繪景/系綜 Choice made
    S->>S: 寫骨架方程 Skeleton equations
    S->>Q: 計算並檢查 Compute and check
```

### 心智模型五：量綱與極限是免費的驗算 Mental Model 5: Dimensions and Limits Are Free Verification

每一個物理答案都必須量綱正確，並在適當極限下回到已知結果：$\hbar\to0$ 回到經典力學，$c\to\infty$ 回到非相對論力學，$T\to0$ 時熱容趨於零，高溫時回到能量均分；這兩項檢查各需不到一分鐘，卻能攔截大多數代數與模型錯誤。
Every physical answer must be dimensionally correct and must return to known results in appropriate limits: $\hbar\to0$ recovers classical mechanics, $c\to\infty$ non-relativistic mechanics, heat capacity vanishes as $T\to0$, and equipartition returns at high temperature; each check takes under a minute yet intercepts most algebraic and modelling errors.

量綱分析還能主動生成答案的骨架：例如已知單擺週期只依賴擺長 $l$ 與重力加速度 $g$，量綱唯一決定 $T\propto\sqrt{l/g}$，剩下的只是無量綱係數；當題目要求「估計數量級」時，量綱分析加一個合理假設往往就是完整的預期解法。
Dimensional analysis can also actively generate the skeleton of an answer: if a pendulum period depends only on length $l$ and gravity $g$, dimensions uniquely fix $T\propto\sqrt{l/g}$, leaving only a dimensionless coefficient; when a problem asks for an order-of-magnitude estimate, dimensional analysis plus one reasonable assumption is often the complete intended solution.

考生應把檢查寫進答卷而不是只在草稿紙上做，因為閱卷者能為正確的檢查步驟給分，且寫下的極限行為常常提示下一步該往哪裡算；檢查因此既是驗算工具，也是得分與導航工具。
Checks should be written into the answer rather than done only on scratch paper, because examiners can award marks for correct checking steps and a written limiting behaviour often hints where the calculation should go next; checking is thus simultaneously a verification tool, a source of marks, and a navigation aid.

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：拉格朗日形式與哈密頓形式何者更根本 Fundamental Disagreement 1: Lagrangian or Hamiltonian — Which Is More Fundamental?

支持拉格朗日形式優先的最強論證是：作用量原理以最少的假設生成運動方程，約束處理自然，且路徑積分量子化直接建立在拉格朗日量之上，場論的標準寫法也以拉格朗日密度為起點（Feynman 1948；Goldstein 2002）；從這個角度看，哈密頓形式只是勒讓德變換後的派生結構。
The strongest argument for Lagrangian primacy is that the action principle generates the equations of motion from minimal assumptions, handles constraints naturally, and path-integral quantisation is built directly on the Lagrangian, as is the standard formulation of field theory through a Lagrangian density (Feynman 1948; Goldstein 2002); from this viewpoint the Hamiltonian form is a derived structure obtained by Legendre transformation.

支持哈密頓形式優先的最強論證是：相空間具有辛幾何結構，正則變換構成群，劉維爾定理與統計力學的相空間圖像都建立其上，量子力學的算符代數也與泊松括號結構平行對應（Arnold 1989）；從這個角度看，拉格朗日形式只是相空間動力學在位形空間上的投影。
The strongest argument for Hamiltonian primacy is that phase space carries symplectic geometry, canonical transformations form a group, Liouville's theorem and the phase-space picture of statistical mechanics rest on it, and the operator algebra of quantum mechanics parallels the Poisson-bracket structure (Arnold 1989); from this viewpoint the Lagrangian form is merely the projection of phase-space dynamics onto configuration space.

對考生的實際結論是兩者都要能熟練切換：題目要求由約束系統導出運動方程時用拉格朗日形式，要求正則變換、作用量—角變量或與量子力學對照時用哈密頓形式；分歧的價值在於提醒考生，形式選擇應由問題結構決定，而非個人偏好。
The practical conclusion for candidates is fluency in switching between both: use the Lagrangian form when deriving equations of motion for a constrained system, and the Hamiltonian form for canonical transformations, action–angle variables, or comparison with quantum mechanics; the value of the disagreement is its reminder that the choice of formalism should be dictated by problem structure, not personal preference.

### 根本分歧二：玻爾茲曼熵與吉布斯熵何者更根本 Fundamental Disagreement 2: Boltzmann Entropy or Gibbs Entropy — Which Is More Fundamental?

支持玻爾茲曼熵 $S=k_B\ln\Omega$ 優先的最強論證是：它把熵直接連接到微觀狀態的多重性，第二定律由此獲得清晰的統計解釋——系統演向微觀狀態數更多的宏觀狀態，且孤立系統的平衡條件可由計數直接導出（Boltzmann 1877；Pathria 2011）。
The strongest argument for the primacy of Boltzmann entropy $S=k_B\ln\Omega$ is that it ties entropy directly to the multiplicity of microstates, giving the second law a clear statistical reading — systems evolve towards macrostates with more microstates — and equilibrium conditions for isolated systems follow directly from counting (Boltzmann 1877; Pathria 2011).

支持吉布斯熵 $S=-k_B\sum_i p_i\ln p_i$ 優先的最強論證是：它適用於非平衡、開放與量子系統，量子情形下即馮·諾伊曼熵 $-k_B\mathrm{Tr}(\rho\ln\rho)$，且在固定平均能量下最大化吉布斯熵可導出正則分布，使分布本身成為推論而非假設（Gibbs 1902；Jaynes 1957）。
The strongest argument for the primacy of Gibbs entropy $S=-k_B\sum_i p_i\ln p_i$ is that it applies to non-equilibrium, open, and quantum systems — becoming the von Neumann entropy $-k_B\mathrm{Tr}(\rho\ln\rho)$ in the quantum case — and maximising it at fixed mean energy derives the canonical distribution, making the distribution an inference rather than an assumption (Gibbs 1902; Jaynes 1957).

兩者在孤立系統平衡態、熱力學極限下給出一致結果，分歧主要出現在有限系統、非平衡過程與詮釋層面；考題若要求「導出正則系綜」，用最大熵路線最嚴密，若要求「解釋熵增」，用多重性圖像最直觀，考生應按題面措辭選擇並聲明所用定義。
The two agree for isolated systems in equilibrium in the thermodynamic limit, and diverge mainly for finite systems, non-equilibrium processes, and interpretation; if a question asks to derive the canonical ensemble, the maximum-entropy route is most rigorous, while explaining entropy increase is most intuitive through multiplicity, so candidates should choose according to the wording and state the definition used.

### 根本分歧三：波函數是實在還是知識 Fundamental Disagreement 3: Is the Wavefunction Reality or Knowledge?

支持實在論的最強論證是：波函數的相位與振幅產生可測量的干涉效應，糾纏態的關聯違反貝爾不等式而排除了局域隱變量圖像，且在退相干理論中波函數與環境的糾纏定量預言了經典行為的出現（Bell 1964；Zurek 1981）；把波函數僅看作知識，似乎難以解釋它為何具有如此豐富的動力學後果。
The strongest realist argument is that the phase and amplitude of the wavefunction produce measurable interference, entangled correlations violate Bell inequalities and exclude local hidden-variable pictures, and in decoherence theory entanglement of the wavefunction with an environment quantitatively predicts the emergence of classical behaviour (Bell 1964; Zurek 1981); treating the wavefunction as mere knowledge seems hard to reconcile with such rich dynamical consequences.

支持知識論或操作論的最強論證是：波函數隨測量結果的更新方式類似機率分布的貝葉斯更新，不同觀察者可合理地賦予同一系統不同波函數，且量子力學的可檢驗內容最終只是測量結果的機率（Fuchs 2010）；從這個角度看，要求波函數是「真實場」是超出了實驗所能裁決的額外本體論承諾。
The strongest epistemic or operational argument is that the wavefunction updates upon measurement much as a probability distribution updates by Bayes' rule, different observers may reasonably assign different wavefunctions to the same system, and the testable content of quantum mechanics is ultimately only probabilities of measurement outcomes (Fuchs 2010); from this viewpoint, demanding that the wavefunction be a real field is an ontological commitment beyond what experiment can adjudicate.

對資格考試而言，這場分歧的實際意義是劃清邊界：計算題只要求正確使用機率幅、算符與測量公設，詮釋立場不影響任何可評分的推導；但理解分歧能防止考生把「塌縮」當作動力學過程去計算，或把混合態誤寫成疊加態這類概念錯誤。
For a qualifying exam, the practical significance of this disagreement is boundary-drawing: computational problems require only correct use of amplitudes, operators, and measurement postulates, and interpretive stance affects no markable derivation; yet understanding the dispute prevents conceptual errors such as computing collapse as a dynamical process or mistaking a mixed state for a superposition.

```mermaid
stateDiagram-v2
    [*] --> 辨認 Recognise
    辨認 Recognise --> 建模 Model: 結構清楚 clear
    辨認 Recognise --> 辨認 Recognise: 重讀題面 reread
    建模 Model --> 計算 Compute
    計算 Compute --> 檢查 Check
    檢查 Check --> 建模 Model: 極限不符 limit fails
    檢查 Check --> 完成 Done: 量綱與極限通過 pass
    完成 Done --> [*]
```

上圖把作答過程畫成狀態機，強調檢查失敗時應回到建模而非計算，因為資格考試中大多數致命錯誤發生在模型層——坐標、系綜、表象或邊界條件選錯——而非算術層。
The diagram draws answering as a state machine, emphasising that a failed check should return to modelling rather than computation, because most fatal qualifying-exam errors occur at the model level — wrong coordinates, ensemble, representation, or boundary conditions — not at the arithmetic level.

## 十個深度問題 Ten Deep Questions

以下十個深度問題按領域交錯排列，每題先給出問題本身，再指出它考查的判斷點；建議考生先限時口頭或書面作答骨架，再閱讀後文對應的詳解與專題。
The following ten deep questions interleave the four areas; each states the problem and then the judgement it tests, and candidates should first produce a timed outline answer before reading the corresponding worked solutions and deep dives later in the chapter.

### 深度問題一 Deep Question 1

為何中心力問題總能化為一維有效勢問題，角動量守恆在其中扮演什麼角色，圓軌道的穩定性如何由有效勢的二階導數判定？
Why can a central-force problem always be reduced to a one-dimensional effective-potential problem, what role does angular-momentum conservation play, and how does the second derivative of the effective potential decide the stability of a circular orbit?

本題考查的是「守恆量消元」的標準動作：先由循環坐標得角動量守恆，再把角向動能併入有效勢，最後把圓軌道條件與穩定性分別對應到有效勢的一階與二階導數。
This question tests the standard move of elimination by a conserved quantity: obtain angular-momentum conservation from the cyclic coordinate, absorb the angular kinetic energy into the effective potential, and match circular-orbit conditions and stability to its first and second derivatives respectively.

### 深度問題二 Deep Question 2

小振盪問題中質量矩陣與剛度矩陣分別來自哪裡，簡正模頻率為何由廣義本徵值問題給出，零頻模的物理意義是什麼？
In small-oscillation problems, where do the mass and stiffness matrices come from, why are normal-mode frequencies given by a generalised eigenvalue problem, and what is the physical meaning of a zero-frequency mode?

本題考查考生能否把動能與勢能的二次型展開與線性代數對接，並理解零頻模對應整體平移或轉動這類不改變勢能的自由運動，而非計算錯誤。
This question tests whether candidates can connect quadratic expansions of kinetic and potential energy to linear algebra, and understand that a zero-frequency mode corresponds to free motion such as overall translation or rotation that does not change the potential, rather than to a computational error.

### 深度問題三 Deep Question 3

在什麼條件下可以用高斯定律的積分形式求電場，為何均勻帶電立方體不能用同樣方法，而帶電球殼可以？
Under what conditions can the integral form of Gauss's law determine an electric field, and why does the method work for a charged spherical shell but not for a uniformly charged cube?

本題考查對稱性判據的精確表述：需要的不只是電荷分布對稱，而是能選出使電場在面上大小恆定且方向與面元關係簡單的高斯面。
This question tests precise statement of the symmetry criterion: what is needed is not merely a symmetric charge distribution, but a Gaussian surface on which the field magnitude is constant and its direction bears a simple relation to the surface element.

### 深度問題四 Deep Question 4

位移電流項如何使麥克斯韋方程自洽並預言電磁波，其波速為何由真空常數決定？
How does the displacement-current term make Maxwell's equations self-consistent and predict electromagnetic waves, and why is the wave speed fixed by the vacuum constants?

本題考查兩條線索的匯合：電荷守恆要求安培定律修正，而修正後的方程組在無源區化為波動方程，波速 $1/\sqrt{\mu_0\varepsilon_0}$ 與光速的數值一致是光的電磁本性的證據（Maxwell 1865）。
This question tests the convergence of two threads: charge conservation forces the correction to Ampère's law, and the corrected equations reduce in source-free regions to a wave equation whose speed $1/\sqrt{\mu_0\varepsilon_0}$ matches the speed of light, evidencing the electromagnetic nature of light (Maxwell 1865).

### 深度問題五 Deep Question 5

規範自由為何不改變可觀測量，庫侖規範與洛倫茲規範各適合哪類問題，靜電場與輻射場的處理有何不同？
Why does gauge freedom not change observables, which problems suit the Coulomb and Lorenz gauges respectively, and how do treatments of static and radiation fields differ?

本題考查考生是否理解勢的冗餘性：電場與磁場在規範變換下不變，規範選擇只是計算便利，選錯規範不會使答案錯誤，但會使計算在限時條件下不可完成。
This question tests understanding of the redundancy of potentials: electric and magnetic fields are invariant under gauge transformations, gauge choice is computational convenience, and a poor choice does not make an answer wrong but can make it unfinishable under time pressure.

### 深度問題六 Deep Question 6

簡併微擾論為何必須先在簡併子空間內對角化微擾，直接套用非簡併公式會出現什麼病態？
Why must degenerate perturbation theory first diagonalise the perturbation within the degenerate subspace, and what pathology appears if the non-degenerate formulae are applied directly?

本題考查分母為零的診斷：非簡併公式含能量差分母，簡併時發散，正確做法是先找使微擾在子空間內對角化的「好」零階態，再逐階修正。
This question tests diagnosis of a vanishing denominator: non-degenerate formulae contain energy-difference denominators that diverge at degeneracy, and the correct procedure is first to find good zeroth-order states that diagonalise the perturbation within the subspace, then correct order by order.

### 深度問題七 Deep Question 7

隧穿機率為何對勢壘寬度與高度呈指數敏感，這種敏感性如何同時解釋放射性衰變壽命的巨大跨度與掃描隧穿顯微鏡的分辨能力？
Why is tunnelling probability exponentially sensitive to barrier width and height, and how does that sensitivity explain both the enormous span of radioactive-decay lifetimes and the resolving power of the scanning tunnelling microscope?

本題考查 WKB 指數 $\exp(-2\int\kappa\,dx)$ 的物理讀法：指數中的積分對參數的微小變化被指數放大，於是同一機制在核物理與表面物理中產生數量級懸殊的現象。
This question tests physical reading of the WKB exponent $\exp(-2\int\kappa\,dx)$: small parameter changes inside the exponent are amplified exponentially, so one mechanism produces phenomena differing by many orders of magnitude in nuclear and surface physics.

### 深度問題八 Deep Question 8

自旋二分之一系統的密度矩陣為何可用布洛赫矢量完整描述，純態與混合態在布洛赫球上的區別是什麼？
Why can the density matrix of a spin-one-half system be described completely by a Bloch vector, and how do pure and mixed states differ on the Bloch sphere?

本題考查參數計數：二階厄米矩陣有四個實參數，跡為一去掉一個，剩下三個正好是布洛赫矢量的分量，球面對應純態、球內對應混合態。
This question tests parameter counting: a two-by-two Hermitian matrix has four real parameters, unit trace removes one, and the remaining three are exactly the Bloch-vector components, with the sphere's surface for pure states and its interior for mixed states.

### 深度問題九 Deep Question 9

為何正則系綜中能量漲落由熱容決定，這個關係如何把微觀漲落與宏觀響應函數連接起來？
Why are energy fluctuations in the canonical ensemble determined by the heat capacity, and how does this relation connect microscopic fluctuations to a macroscopic response function?

本題考查對 $\ln Z$ 求二階導數的雙重身份：它既是能量方差，又經溫度導數變成熱容，漲落—響應關係由此成為統計力學最深刻的普適結論之一。
This question tests the double identity of the second derivative of $\ln Z$: it is both the energy variance and, through a temperature derivative, the heat capacity, making the fluctuation–response relation one of the deepest universal conclusions of statistical mechanics.

### 深度問題十 Deep Question 10

費米氣體在零溫時為何仍有壓強，費米能如何由粒子數密度決定，這與經典理想氣體的圖像有何根本不同？
Why does a Fermi gas exert pressure even at zero temperature, how is the Fermi energy determined by particle-number density, and how does this differ fundamentally from the classical ideal-gas picture?

本題考查泡利不相容原理的宏觀後果：零溫時費米子填滿費米海至費米能，動能不為零，故壓強不為零，這是白矮星抗衡引力坍縮的物理基礎。
This question tests the macroscopic consequence of the Pauli exclusion principle: at zero temperature fermions fill the Fermi sea up to the Fermi energy with nonzero kinetic energy and hence nonzero pressure, the physical basis on which white dwarfs resist gravitational collapse.

## 五個深度專題 Five Deep Dives

### Deep Dive 一：限時作答的策略結構 Deep Dive 1: The Strategic Structure of Timed Answering

限時作答的第一原則是先寫骨架後填細節：開頭用兩三行寫明系統、所用原理與守恆量，中段寫關鍵方程，最後才做代數化簡；這樣即使時間耗盡，答卷上也留有從原理到方程的完整鏈條，閱卷者可以按步驟給分。
The first principle of timed answering is skeleton before detail: open with two or three lines naming the system, the principle used, and conserved quantities, write the key equations in the middle, and leave algebraic simplification for last; then even if time runs out, the script retains a complete chain from principle to equations that an examiner can mark step by step.

時間分配應按分值而非題目順序：先快速瀏覽全卷，標記每題的預估難度與分值，先做有把握且分值高的題目，遇到卡住超過預定時間的題目立即跳過並留下骨架；這種紀律的本質是把時間當作需要優化的資源，而不是按順序消耗的流水。
Time allocation should follow marks rather than question order: scan the whole paper first, tag each question with estimated difficulty and marks, do confident high-mark questions first, and skip immediately — leaving a skeleton — any question that stalls beyond its allotted time; the essence of this discipline is treating time as a resource to be optimised rather than a stream consumed in order.

```mermaid
gantt
    title 限時練習節奏 Timed practice rhythm
    dateFormat mm
    axisFormat %M
    section 單題 One problem
    讀題與辨認 Read and recognise :a1, 00, 3m
    寫骨架 Skeleton :a2, after a1, 5m
    計算 Compute :a3, after a2, 12m
    檢查 Check :a4, after a3, 3m
    section 復盤 Review
    對照詳解 Compare :b1, after a4, 7m
    記錄錯誤 Log errors :b2, after b1, 3m
```

復盤環節不可省略且應與作答分開計時：對照詳解時只記錄差距的類別與觸發條件，不抄寫完整解法，因為抄寫製造熟悉感卻不訓練辨認；錯誤日誌積累數週後會顯示個人化的失分模式，例如總在邊界條件或簡併檢查上失分，這正是下一輪練習的靶心。
The review stage must not be omitted and should be timed separately from answering: when comparing with the solution, record only the category of the gap and its trigger, without copying the full solution, because copying manufactures familiarity without training recognition; after several weeks the error log reveals a personal pattern of lost marks — always at boundary conditions, say, or degeneracy checks — which is exactly the target of the next practice round.

### Deep Dive 二：經典力學的標準動作庫 Deep Dive 2: The Standard-Move Library of Classical Mechanics

經典力學的標準動作可以歸納為四個：選廣義坐標使約束自動滿足，寫動能與勢能得拉格朗日量，檢查循環坐標與能量守恆，最後對平衡點附近的問題做小振盪展開；絕大多數力學考題都是這四個動作的不同組合（Goldstein 2002；Landau 1976）。
The standard moves of classical mechanics reduce to four: choose generalised coordinates so constraints are satisfied automatically, write kinetic and potential energies to obtain the Lagrangian, check cyclic coordinates and energy conservation, and finally expand about equilibrium for small oscillations; most mechanics exam questions are different combinations of these four moves (Goldstein 2002; Landau 1976).

小振盪的矩陣形式值得單獨記憶：動能二次型給出質量矩陣 $M$，勢能二次型給出剛度矩陣 $K$，簡正模頻率由 $\det(K-\omega^2M)=0$ 決定，簡正模形狀由對應本徵向量給出；寫下這一行方程往往就是該題一半的分數所在。
The matrix form of small oscillations deserves separate memorisation: the kinetic quadratic form gives the mass matrix $M$, the potential quadratic form the stiffness matrix $K$, normal-mode frequencies follow from $\det(K-\omega^2M)=0$, and mode shapes from the corresponding eigenvectors; writing that one equation is often worth half the marks of such a question.

$$T=\tfrac12\dot{\boldsymbol\eta}^{\mathsf T}M\dot{\boldsymbol\eta},\qquad V=V_0+\tfrac12\boldsymbol\eta^{\mathsf T}K\boldsymbol\eta,\qquad \det(K-\omega^2M)=0$$

哈密頓形式的標準動作則是勒讓德變換與正則變換判據：變換保持泊松括號 $\{Q_i,P_j\}=\delta_{ij}$ 即為正則變換，生成函數方法與直接驗證括號方法應至少熟練其一；與量子力學對照時，泊松括號對應對易子除以 $i\hbar$ 這一對應關係常是題目的落點。
The standard Hamiltonian moves are the Legendre transformation and the canonical-transformation criterion: a transformation preserving Poisson brackets $\{Q_i,P_j\}=\delta_{ij}$ is canonical, and at least one of the generating-function method or direct bracket verification should be fluent; in comparisons with quantum mechanics, the correspondence of Poisson brackets to commutators divided by $i\hbar$ is often the point of the question.

### Deep Dive 三：電磁學的對稱性與邊界 Deep Dive 3: Symmetry and Boundaries in Electromagnetism

電磁學解題的第一判斷永遠是對稱性等級：球對稱、柱對稱與平面對稱分別允許用高斯或安培定律直接求場，軸對稱但非無限長的系統通常需要勢的展開，完全無對稱性的系統則依賴疊加、多極展開或數值方法，考題一般只涉及前兩類（Jackson 1998；Griffiths 2017）。
The first judgement in electromagnetism is always the level of symmetry: spherical, cylindrical, and planar symmetry allow direct field determination by Gauss's or Ampère's law, axisymmetric but finite systems usually need expansion of the potential, and fully asymmetric systems rely on superposition, multipole expansion, or numerical methods, with exam questions generally covering only the first two classes (Jackson 1998; Griffiths 2017).

邊界條件是第二判斷：界面兩側電場切向分量連續（靜電情形），電位移法向分量的跳變等於自由面電荷密度，磁場的對應條件由面電流決定；把這組條件與拉普拉斯方程的通解拼接，是鏡像法與分離變量法共同的骨架。
Boundary conditions are the second judgement: the tangential electric field is continuous across an interface in electrostatics, the jump in normal electric displacement equals the free surface charge density, and the magnetic counterparts are set by surface current; joining these conditions to the general solution of Laplace's equation is the common skeleton of the method of images and separation of variables.

$$\hat{\mathbf n}\times(\mathbf E_2-\mathbf E_1)=0,\qquad \hat{\mathbf n}\cdot(\mathbf D_2-\mathbf D_1)=\sigma_f,\qquad \hat{\mathbf n}\times(\mathbf H_2-\mathbf H_1)=\mathbf K_f$$

電磁波部分的核心是色散關係與偏振：真空中 $\omega=ck$ 且電場、磁場與傳播方向兩兩垂直，介質中則要區分相速度與群速度，導體中還要計入趨膚深度；考生應能由麥克斯韋方程組現場導出波動方程，而不是只背誦結論。
The core of electromagnetic waves is dispersion and polarisation: in vacuum $\omega=ck$ with electric field, magnetic field, and propagation direction mutually perpendicular, while in media phase and group velocities must be distinguished and in conductors the skin depth included; candidates should be able to derive the wave equation from Maxwell's equations on the spot rather than reciting the conclusion.

### Deep Dive 四：量子力學的近似方法地圖 Deep Dive 4: A Map of Approximation Methods in Quantum Mechanics

量子近似方法的選擇由問題結構決定：微擾小且能級非簡併用非簡併微擾論，簡併子空間先對角化，基態能量估計用變分法，半經典勢壘與束縛態用 WKB 近似，含時弱驅動用費米黃金定則；選錯方法的症狀通常是公式發散或結果違反已知界限（Sakurai 1994；Griffiths 2018）。
Choice among quantum approximation methods is dictated by problem structure: small non-degenerate perturbations use non-degenerate perturbation theory, degenerate subspaces are diagonalised first, ground-state estimates use the variational method, semiclassical barriers and bound states use WKB, and weak time-dependent driving uses Fermi's golden rule; the symptom of a wrong choice is usually a diverging formula or a result violating a known bound (Sakurai 1994; Griffiths 2018).

$$E_n^{(1)}=\langle n^{(0)}|H'|n^{(0)}\rangle,\qquad E_n^{(2)}=\sum_{m\ne n}\frac{|\langle m^{(0)}|H'|n^{(0)}\rangle|^2}{E_n^{(0)}-E_m^{(0)}},\qquad E_0\le\frac{\langle\psi|H|\psi\rangle}{\langle\psi|\psi\rangle}$$

角動量代數是另一條主線：對易關係 $[J_i,J_j]=i\hbar\epsilon_{ijk}J_k$ 單獨決定本徵值譜 $j(j+1)\hbar^2$ 與 $m\hbar$，升降算符給出態之間的連接，克萊布施—高登係數處理角動量耦合；這套代數方法不依賴具體勢函數，是考題中性價比最高的部分之一。
Angular-momentum algebra is another main thread: the commutation relations $[J_i,J_j]=i\hbar\epsilon_{ijk}J_k$ alone fix the eigenvalue spectrum $j(j+1)\hbar^2$ and $m\hbar$, ladder operators connect the states, and Clebsch–Gordan coefficients handle coupling of angular momenta; this algebraic machinery depends on no specific potential and is among the highest-value parts of an exam syllabus.

```mermaid
flowchart LR
    A[量子問題 Quantum problem] --> B{微擾小? Small perturbation}
    B -->|是且非簡併 Yes, non-degenerate| C[微擾論 Perturbation]
    B -->|簡併 Degenerate| D[先對角化 Diagonalise first]
    B -->|否 No| E{求基態? Ground state}
    E -->|是 Yes| F[變分法 Variational]
    E -->|勢壘 Barrier| G[WKB 近似 WKB]
    E -->|含時驅動 Driven| H[黃金定則 Golden rule]
```

### Deep Dive 五：統計力學的配分函數流水線 Deep Dive 5: The Partition-Function Pipeline of Statistical Mechanics

統計力學的標準流水線是：數清單粒子或系統的能級，寫配分函數，由 $\ln Z$ 求自由能，再對自由能求導得到熵、壓強、化學勢與熱容；流水線的每一步都有對應的檢查，例如高溫極限應回到能量均分，低溫極限應符合熱力學第三定律（Pathria 2011；Landau 1980）。
The standard pipeline of statistical mechanics is: enumerate the energy levels of a single particle or the system, write the partition function, obtain the free energy from $\ln Z$, then differentiate the free energy for entropy, pressure, chemical potential, and heat capacity; each step has a corresponding check, such as recovering equipartition at high temperature and consistency with the third law at low temperature (Pathria 2011; Landau 1980).

$$F=-k_BT\ln Z,\qquad S=-\left(\frac{\partial F}{\partial T}\right)_{V,N},\qquad P=-\left(\frac{\partial F}{\partial V}\right)_{T,N},\qquad \mu=\left(\frac{\partial F}{\partial N}\right)_{T,V}$$

量子氣體是流水線的進階版本：費米—狄拉克與玻色—愛因斯坦分布決定佔據數，態密度把求和化為積分，化學勢由粒子數約束反解；費米氣體的低溫展開與玻色氣體的凝聚條件是兩種統計各自的標誌性結果，考生應能寫出其出發點與物理圖像。
Quantum gases are the advanced version of the pipeline: Fermi–Dirac and Bose–Einstein distributions fix occupation numbers, the density of states turns sums into integrals, and the chemical potential is solved from the particle-number constraint; the low-temperature expansion of the Fermi gas and the condensation condition of the Bose gas are the signature results of the two statistics, and candidates should be able to write their starting points and physical pictures.

相變與臨界現象則提醒考生流水線的邊界：有限系統的配分函數是解析函數，非解析性只在熱力學極限出現，朗道自由能展開給出平均場臨界指數，而重整化群解釋了指數的普適性（Landau 1937；Wilson 1971）；在考卷上寫清「極限次序」往往是區分理解與背誦的關鍵一句。
Phase transitions and critical phenomena mark the boundary of the pipeline: the partition function of a finite system is analytic, non-analyticity appears only in the thermodynamic limit, the Landau free-energy expansion gives mean-field critical exponents, and the renormalisation group explains their universality (Landau 1937; Wilson 1971); stating the order of limits clearly on the script is often the key sentence distinguishing understanding from recitation.

## 十道詳解 Ten Worked Solutions

### 詳解 1：中心力與有效勢 Solution 1: Central Force and Effective Potential

題目：質量 $m$ 的粒子在中心勢 $V(r)$ 中運動，導出有效勢、圓軌道條件與穩定性判據，並用於克卜勒勢 $V=-k/r$（$k>0$）。
Problem: A particle of mass $m$ moves in a central potential $V(r)$; derive the effective potential, the circular-orbit condition, and the stability criterion, and apply them to the Kepler potential $V=-k/r$ with $k>0$.

極坐標下拉格朗日量為 $L=\tfrac12m(\dot r^2+r^2\dot\theta^2)-V(r)$，坐標 $\theta$ 不出現於 $L$，故為循環坐標，角動量 $\ell=mr^2\dot\theta$ 守恆；能量守恆式中消去 $\dot\theta=\ell/mr^2$，即得一維形式。
In polar coordinates the Lagrangian is $L=\tfrac12m(\dot r^2+r^2\dot\theta^2)-V(r)$; the coordinate $\theta$ does not appear in $L$, so it is cyclic and angular momentum $\ell=mr^2\dot\theta$ is conserved, and eliminating $\dot\theta=\ell/mr^2$ from the energy gives the one-dimensional form.

$$E=\tfrac12m\dot r^2+V_{\rm eff}(r),\qquad V_{\rm eff}(r)=V(r)+\frac{\ell^2}{2mr^2}$$

圓軌道要求 $r$ 恆定，即 $V_{\rm eff}'(r_0)=0$，給出 $\ell^2/mr_0^3=V'(r_0)$；穩定性要求 $V_{\rm eff}''(r_0)>0$，即 $V''(r_0)+3\ell^2/mr_0^4>0$，用圓軌道條件消去 $\ell$ 後化為 $V''(r_0)+3V'(r_0)/r_0>0$。
A circular orbit requires constant $r$, that is $V_{\rm eff}'(r_0)=0$, giving $\ell^2/mr_0^3=V'(r_0)$; stability requires $V_{\rm eff}''(r_0)>0$, that is $V''(r_0)+3\ell^2/mr_0^4>0$, which becomes $V''(r_0)+3V'(r_0)/r_0>0$ after eliminating $\ell$ with the circular-orbit condition.

對克卜勒勢 $V' = k/r^2$，圓軌道條件給出 $\ell^2=mkr_0$，角速度 $\omega=\ell/mr_0^2$ 滿足 $\omega^2=k/mr_0^3$，即克卜勒第三定律 $T^2=4\pi^2mr_0^3/k$；穩定性判據給出 $-2k/r_0^3+3k/r_0^3=k/r_0^3>0$，故圓軌道穩定，小徑向振盪頻率 $\kappa$ 滿足 $\kappa^2=V_{\rm eff}''(r_0)/m=\omega^2$，徑向與角向頻率相等正是軌道閉合的根源。
For the Kepler potential $V'=k/r^2$, the circular-orbit condition gives $\ell^2=mkr_0$ and the angular speed $\omega=\ell/mr_0^2$ satisfies $\omega^2=k/mr_0^3$, which is Kepler's third law $T^2=4\pi^2mr_0^3/k$; the stability criterion gives $-2k/r_0^3+3k/r_0^3=k/r_0^3>0$, so the orbit is stable, and the small radial-oscillation frequency obeys $\kappa^2=V_{\rm eff}''(r_0)/m=\omega^2$, the equality of radial and angular frequencies being the root of orbit closure.

檢查：$\ell\to0$ 時有效勢回到 $V(r)$，粒子沿直線落向中心，符合預期；$r\to0$ 且 $\ell\ne0$ 時離心勢壘發散，粒子不能到達原點，量綱上 $\ell^2/mr^2$ 為能量，全部自洽。
Check: as $\ell\to0$ the effective potential returns to $V(r)$ and the particle falls straight to the centre, as expected; as $r\to0$ with $\ell\ne0$ the centrifugal barrier diverges and the particle cannot reach the origin, while dimensionally $\ell^2/mr^2$ is an energy, so everything is consistent.

### 詳解 2：耦合振子的簡正模 Solution 2: Normal Modes of Coupled Oscillators

題目：兩個相同質量 $m$ 由彈簧連接，兩端各以彈簧固定於牆，彈簧常數均為 $k$，求簡正模頻率與模形狀。
Problem: Two equal masses $m$ are connected by a spring and each is attached to a wall by a spring, all spring constants being $k$; find the normal-mode frequencies and mode shapes.

設位移為 $x_1,x_2$，動能 $T=\tfrac12m(\dot x_1^2+\dot x_2^2)$，勢能 $V=\tfrac12k[x_1^2+(x_2-x_1)^2+x_2^2]$，故質量矩陣 $M=mI$，剛度矩陣 $K=k\begin{pmatrix}2&-1\\-1&2\end{pmatrix}$，簡正模由 $\det(K-\omega^2M)=0$ 決定。
With displacements $x_1,x_2$, the kinetic energy is $T=\tfrac12m(\dot x_1^2+\dot x_2^2)$ and the potential energy $V=\tfrac12k[x_1^2+(x_2-x_1)^2+x_2^2]$, so the mass matrix is $M=mI$ and the stiffness matrix $K=k\begin{pmatrix}2&-1\\-1&2\end{pmatrix}$, with normal modes fixed by $\det(K-\omega^2M)=0$.

$$(2k-m\omega^2)^2-k^2=0\ \Longrightarrow\ m\omega^2=k\ \text{or}\ 3k\ \Longrightarrow\ \omega_1=\sqrt{\frac{k}{m}},\quad \omega_2=\sqrt{\frac{3k}{m}}$$

低頻模對應本徵向量 $(1,1)$，兩質量同相運動，中間彈簧不伸縮，故頻率等於單振子頻率 $\sqrt{k/m}$；高頻模對應 $(1,-1)$，兩質量反相運動，中間彈簧伸縮加倍，有效剛度增大，頻率升為 $\sqrt{3k/m}$。
The low-frequency mode has eigenvector $(1,1)$, the masses moving in phase with the middle spring unstretched, so its frequency equals the single-oscillator value $\sqrt{k/m}$; the high-frequency mode has eigenvector $(1,-1)$, the masses moving in antiphase with doubled stretching of the middle spring and increased effective stiffness, raising the frequency to $\sqrt{3k/m}$.

檢查：若中間彈簧常數趨於零，兩模頻率應都回到 $\sqrt{k/m}$；把中間常數記為 $k'$ 重算得 $\omega^2=k/m$ 與 $(k+2k')/m$，極限正確，說明矩陣寫法無誤。
Check: if the middle spring constant tends to zero, both mode frequencies should return to $\sqrt{k/m}$; repeating the calculation with middle constant $k'$ gives $\omega^2=k/m$ and $(k+2k')/m$, whose limit is correct, confirming the matrix setup.

### 詳解 3：帶電球殼與導體球 Solution 3: Charged Shell and Conducting Sphere

題目：半徑 $R$ 的薄球殼帶總電荷 $Q$ 均勻分布，求殼內外電場與電勢；再說明導體球情形有何不同。
Problem: A thin spherical shell of radius $R$ carries total charge $Q$ uniformly; find the electric field and potential inside and outside, and state how a conducting sphere differs.

球對稱性保證電場沿徑向且大小只依賴 $r$，取同心球面為高斯面，$\oint\mathbf E\cdot d\mathbf a=4\pi r^2E(r)=Q_{\rm enc}/\varepsilon_0$；殼外 $Q_{\rm enc}=Q$，殼內 $Q_{\rm enc}=0$。
Spherical symmetry guarantees a radial field whose magnitude depends only on $r$; taking a concentric sphere as Gaussian surface gives $\oint\mathbf E\cdot d\mathbf a=4\pi r^2E(r)=Q_{\rm enc}/\varepsilon_0$, with $Q_{\rm enc}=Q$ outside the shell and $Q_{\rm enc}=0$ inside.

$$E(r)=\frac{Q}{4\pi\varepsilon_0r^2}\ (r>R),\qquad E(r)=0\ (r<R),\qquad \phi(r)=\frac{Q}{4\pi\varepsilon_0r}\ (r\ge R),\qquad \phi(r)=\frac{Q}{4\pi\varepsilon_0R}\ (r\le R)$$

電勢由 $E=-d\phi/dr$ 積分並取無窮遠為零點得到，殼內電場為零故電勢恆等於殼面值；導體球的電荷全部位於表面，殼外結果相同，導體內部電場為零、電勢恆定，差別只在電荷分布的物理原因——導體中自由電荷移動至表面使內部場強抵消。
The potential follows by integrating $E=-d\phi/dr$ with zero at infinity, and since the interior field vanishes the interior potential equals the surface value; for a conducting sphere all charge resides on the surface, the exterior result is identical, the interior field vanishes and the potential is constant, the only difference being the physical reason for the distribution — free charges in a conductor move to the surface until the interior field cancels.

檢查：$r=R$ 處電場跳變 $Q/4\pi\varepsilon_0R^2=\sigma/\varepsilon_0$，與面電荷邊界條件一致；$Q\to0$ 時全部量歸零，量綱上 $Q/\varepsilon_0r^2$ 為電場量綱。
Check: at $r=R$ the field jumps by $Q/4\pi\varepsilon_0R^2=\sigma/\varepsilon_0$, matching the surface-charge boundary condition; as $Q\to0$ everything vanishes, and $Q/\varepsilon_0r^2$ has the dimensions of electric field.

### 詳解 4：電磁波的導出 Solution 4: Deriving Electromagnetic Waves

題目：由真空麥克斯韋方程組導出電場的波動方程，求平面波的色散關係與電磁場振幅比。
Problem: Derive the wave equation for the electric field from Maxwell's equations in vacuum, and find the dispersion relation and field-amplitude ratio for a plane wave.

真空無源區方程為 $\nabla\cdot\mathbf E=0$、$\nabla\cdot\mathbf B=0$、$\nabla\times\mathbf E=-\partial\mathbf B/\partial t$、$\nabla\times\mathbf B=\mu_0\varepsilon_0\partial\mathbf E/\partial t$；對法拉第定律取旋度並代入安培—麥克斯韋定律，左邊用恆等式 $\nabla\times(\nabla\times\mathbf E)=\nabla(\nabla\cdot\mathbf E)-\nabla^2\mathbf E=-\nabla^2\mathbf E$。
In source-free vacuum the equations are $\nabla\cdot\mathbf E=0$, $\nabla\cdot\mathbf B=0$, $\nabla\times\mathbf E=-\partial\mathbf B/\partial t$, and $\nabla\times\mathbf B=\mu_0\varepsilon_0\partial\mathbf E/\partial t$; taking the curl of Faraday's law and substituting the Ampère–Maxwell law, the left side becomes $\nabla\times(\nabla\times\mathbf E)=\nabla(\nabla\cdot\mathbf E)-\nabla^2\mathbf E=-\nabla^2\mathbf E$ by the vector identity.

$$\nabla^2\mathbf E-\mu_0\varepsilon_0\frac{\partial^2\mathbf E}{\partial t^2}=0,\qquad c=\frac{1}{\sqrt{\mu_0\varepsilon_0}}\approx3.00\times10^8\ \mathrm{m\,s^{-1}}$$

代入平面波 $\mathbf E=\mathbf E_0e^{i(\mathbf k\cdot\mathbf r-\omega t)}$ 得 $-k^2+\mu_0\varepsilon_0\omega^2=0$，即色散關係 $\omega=ck$；散度條件給出 $\mathbf k\cdot\mathbf E_0=0$，法拉第定律給出 $\mathbf B_0=\hat{\mathbf k}\times\mathbf E_0/c$，故 $E_0=cB_0$ 且三者互相垂直。
Substituting a plane wave $\mathbf E=\mathbf E_0e^{i(\mathbf k\cdot\mathbf r-\omega t)}$ gives $-k^2+\mu_0\varepsilon_0\omega^2=0$, the dispersion relation $\omega=ck$; the divergence condition gives $\mathbf k\cdot\mathbf E_0=0$ and Faraday's law gives $\mathbf B_0=\hat{\mathbf k}\times\mathbf E_0/c$, so $E_0=cB_0$ with all three vectors mutually perpendicular.

檢查：$\mu_0\varepsilon_0$ 的量綱為時間平方除以長度平方，其倒數平方根為速度；坡印廷矢量 $\mathbf S=\mathbf E\times\mathbf B/\mu_0$ 沿 $\hat{\mathbf k}$ 方向，能流與傳播方向一致。
Check: $\mu_0\varepsilon_0$ has dimensions of time squared over length squared, so its reciprocal square root is a speed; the Poynting vector $\mathbf S=\mathbf E\times\mathbf B/\mu_0$ points along $\hat{\mathbf k}$, so energy flow matches the propagation direction.

### 詳解 5：無限深勢阱與微擾 Solution 5: Infinite Well and Perturbation

題目：寬度 $a$ 的一維無限深勢阱（$0<x<a$）基態能量與波函數為何？加入小微擾 $H'=\lambda x$ 後基態能量一階修正是多少？
Problem: What are the ground-state energy and wavefunction of a one-dimensional infinite well of width $a$ on $0<x<a$, and what is the first-order correction to the ground-state energy from a small perturbation $H'=\lambda x$?

阱內薛定諤方程 $-\hbar^2\psi''/2m=E\psi$ 的通解為正弦與餘弦組合，邊界條件 $\psi(0)=\psi(a)=0$ 要求 $ka=n\pi$，歸一化後 $\psi_n=\sqrt{2/a}\sin(n\pi x/a)$，能量 $E_n=n^2\pi^2\hbar^2/2ma^2$，基態取 $n=1$。
Inside the well the Schrödinger equation $-\hbar^2\psi''/2m=E\psi$ has sine–cosine general solutions, the boundary conditions $\psi(0)=\psi(a)=0$ require $ka=n\pi$, and normalisation gives $\psi_n=\sqrt{2/a}\sin(n\pi x/a)$ with energies $E_n=n^2\pi^2\hbar^2/2ma^2$, the ground state being $n=1$.

$$E_1=\frac{\pi^2\hbar^2}{2ma^2},\qquad E_1^{(1)}=\langle1|\lambda x|1\rangle=\lambda\frac{2}{a}\int_0^a x\sin^2\frac{\pi x}{a}\,dx=\frac{\lambda a}{2}$$

積分結果 $\langle x\rangle=a/2$ 可由對稱性直接預見：基態機率密度關於阱中心對稱，平均位置必在中心；這正是考場上先用對稱性再算積分的範例，微擾的線性項等效於把勢阱傾斜，一階能量移動等於微擾在未擾動分布下的平均。
The result $\langle x\rangle=a/2$ is predictable directly from symmetry, since the ground-state probability density is symmetric about the well centre and the mean position must lie there; this exemplifies using symmetry before integrating in the exam, the linear perturbation effectively tilting the well with a first-order shift equal to its average over the unperturbed distribution.

檢查：$\lambda\to0$ 時修正消失；$a$ 增大時基態能量按 $1/a^2$ 下降，符合不確定性原理 $\Delta x\sim a$、$\Delta p\sim\hbar/a$ 的估計；$\lambda a$ 量綱為能量，正確。
Check: the correction vanishes as $\lambda\to0$; the ground-state energy falls as $1/a^2$ with growing $a$, matching the uncertainty estimate $\Delta x\sim a$ and $\Delta p\sim\hbar/a$; and $\lambda a$ has dimensions of energy, as required.

### 詳解 6：諧振子的變分估計 Solution 6: Variational Estimate for the Harmonic Oscillator

題目：用高斯試探波函數 $\psi(x)\propto e^{-\alpha x^2/2}$ 以變分法估計一維諧振子基態能量，並與精確值比較。
Problem: Use a Gaussian trial wavefunction $\psi(x)\propto e^{-\alpha x^2/2}$ to estimate the ground-state energy of the one-dimensional harmonic oscillator variationally, and compare with the exact value.

歸一化高斯函數的期望值為 $\langle x^2\rangle=1/2\alpha$、$\langle p^2\rangle=\alpha\hbar^2/2$，故能量期望 $E(\alpha)=\alpha\hbar^2/4m+m\omega^2/4\alpha$；對 $\alpha$ 求極小，$dE/d\alpha=\hbar^2/4m-m\omega^2/4\alpha^2=0$ 給出 $\alpha=m\omega/\hbar$。
For a normalised Gaussian the expectations are $\langle x^2\rangle=1/2\alpha$ and $\langle p^2\rangle=\alpha\hbar^2/2$, so the energy expectation is $E(\alpha)=\alpha\hbar^2/4m+m\omega^2/4\alpha$; minimising over $\alpha$, the condition $dE/d\alpha=\hbar^2/4m-m\omega^2/4\alpha^2=0$ gives $\alpha=m\omega/\hbar$.

$$E_{\min}=\frac{\hbar\omega}{4}+\frac{\hbar\omega}{4}=\frac12\hbar\omega$$

結果恰等於精確基態能量，因為高斯函數正是諧振子基態的函數形式，變分法在此取到等號；一般情形試探函數形式不精確，結果嚴格高於真值，考生應聲明變分結果是上界而非近似等式。
The result equals the exact ground-state energy because a Gaussian is precisely the functional form of the oscillator ground state, so the variational bound is saturated; in general the trial form is inexact and the result lies strictly above the true value, and candidates should state that a variational result is an upper bound, not an approximate equality.

檢查：$\alpha$ 量綱為長度平方的倒數，$m\omega/\hbar$ 的量綱相同；動能與勢能期望各佔一半，符合諧振子的位力定理，內部自洽。
Check: $\alpha$ has dimensions of inverse length squared, as does $m\omega/\hbar$; kinetic and potential expectations contribute equally, matching the virial theorem for the oscillator, so the result is internally consistent.

### 詳解 7：矩形勢壘隧穿 Solution 7: Tunnelling Through a Rectangular Barrier

題目：能量 $E$ 的粒子入射高度 $V_0>E$、寬度 $a$ 的矩形勢壘，估計透射機率並說明其參數依賴。
Problem: A particle of energy $E$ is incident on a rectangular barrier of height $V_0>E$ and width $a$; estimate the transmission probability and state its parameter dependence.

壘內波函數按 $e^{-\kappa x}$ 衰減，其中 $\kappa=\sqrt{2m(V_0-E)}/\hbar$，穿過寬度 $a$ 後振幅衰減約 $e^{-\kappa a}$，機率約為其平方；精確匹配邊界條件給出 prefactor，但指數因子主導數量級，WKB 形式把指數寫成積分以適用於變高度勢壘。
Inside the barrier the wavefunction decays as $e^{-\kappa x}$ with $\kappa=\sqrt{2m(V_0-E)}/\hbar$, so after width $a$ the amplitude is reduced by about $e^{-\kappa a}$ and the probability by its square; exact matching of boundary conditions supplies a prefactor, but the exponential dominates the order of magnitude, and the WKB form writes the exponent as an integral to handle barriers of varying height.

$$T\approx\exp(-2\kappa a)=\exp\left(-\frac{2a}{\hbar}\sqrt{2m(V_0-E)}\right),\qquad T_{\rm WKB}\approx\exp\left(-\frac{2}{\hbar}\int\sqrt{2m(V(x)-E)}\,dx\right)$$

數值感：電子面對 $V_0-E=1\ \mathrm{eV}$ 的勢壘，$\kappa\approx5.1\ \mathrm{nm^{-1}}$，寬度每增加 $0.1\ \mathrm{nm}$，透射機率約乘上 $e^{-1.02}\approx0.36$；這種陡峭依賴使隧穿電流對距離極敏感，是掃描隧穿顯微鏡能分辨原子尺度起伏的原因。
For scale, an electron facing a barrier with $V_0-E=1\ \mathrm{eV}$ has $\kappa\approx5.1\ \mathrm{nm^{-1}}$, so each additional $0.1\ \mathrm{nm}$ of width multiplies the transmission by about $e^{-1.02}\approx0.36$; this steep dependence makes tunnelling current extremely distance-sensitive, which is why the scanning tunnelling microscope resolves atomic-scale corrugation.

檢查：$a\to0$ 或 $E\to V_0$ 時 $T\to1$ 的趨勢正確；$E>V_0$ 時公式失效，應改用壘上反射的振盪解，考生須先聲明適用條件 $E<V_0$。
Check: the trends $T\to1$ as $a\to0$ or $E\to V_0$ are correct; for $E>V_0$ the formula fails and oscillatory above-barrier solutions apply instead, so candidates must state the condition $E<V_0$ first.

### 詳解 8：二能級系統的配分函數 Solution 8: Partition Function of a Two-Level System

題目：$N$ 個可分辨、互不作用的二能級系統，能級為 $0$ 與 $\varepsilon$，與溫度 $T$ 的熱庫接觸，求平均能量與熱容並討論高低溫極限。
Problem: $N$ distinguishable non-interacting two-level systems with levels $0$ and $\varepsilon$ are in contact with a reservoir at temperature $T$; find the mean energy and heat capacity and discuss the high- and low-temperature limits.

單個系統配分函數 $z=1+e^{-\beta\varepsilon}$，總配分函數 $Z=z^N$，平均能量 $U=-N\partial\ln z/\partial\beta$，計算得下式；熱容由 $C=\partial U/\partial T$ 得到，其峰值即肖特基反常。
The single-system partition function is $z=1+e^{-\beta\varepsilon}$ and the total is $Z=z^N$, with mean energy $U=-N\partial\ln z/\partial\beta$ giving the expression below; the heat capacity follows from $C=\partial U/\partial T$, and its peak is the Schottky anomaly.

$$U=\frac{N\varepsilon}{e^{\beta\varepsilon}+1},\qquad C=Nk_B(\beta\varepsilon)^2\frac{e^{\beta\varepsilon}}{(e^{\beta\varepsilon}+1)^2}$$

低溫 $\beta\varepsilon\gg1$ 時 $U\approx N\varepsilon e^{-\beta\varepsilon}$、熱容指數壓低，符合能隙系統的凍結圖像；高溫 $\beta\varepsilon\ll1$ 時 $U\to N\varepsilon/2$，兩能級等佔據，熱容按 $Nk_B(\beta\varepsilon)^2/4$ 趨於零，與連續自由度的能量均分形成鮮明對照。
At low temperature, $\beta\varepsilon\gg1$, one has $U\approx N\varepsilon e^{-\beta\varepsilon}$ with exponentially suppressed heat capacity, matching freeze-out in a gapped system; at high temperature, $\beta\varepsilon\ll1$, $U\to N\varepsilon/2$ with equal occupation of both levels and heat capacity vanishing as $Nk_B(\beta\varepsilon)^2/4$, in sharp contrast to equipartition for continuous degrees of freedom.

檢查：$U$ 介於 $0$ 與 $N\varepsilon$ 之間且隨 $T$ 單調增，$C\ge0$ 處處成立；熵在高溫趨於 $Nk_B\ln2$，正好對應每系統兩個等機率狀態，計數自洽。
Check: $U$ lies between $0$ and $N\varepsilon$ and increases monotonically with $T$, with $C\ge0$ everywhere; the entropy tends to $Nk_B\ln2$ at high temperature, exactly two equally likely states per system, so the counting is consistent.

### 詳解 9：理想氣體的配分函數與壓強 Solution 9: Partition Function and Pressure of an Ideal Gas

題目：由單粒子配分函數導出經典理想氣體的自由能與狀態方程，並指出吉布斯因子 $1/N!$ 的作用。
Problem: Derive the free energy and equation of state of a classical ideal gas from the single-particle partition function, and state the role of the Gibbs factor $1/N!$.

單粒子配分函數（不計內部自由度）為 $z=V/\lambda_T^3$，其中熱波長 $\lambda_T=h/\sqrt{2\pi mk_BT}$；$N$ 個不可分辨粒子 $Z=z^N/N!$，用斯特林公式得自由能，再由 $P=-(\partial F/\partial V)_{T,N}$ 得狀態方程。
The single-particle partition function, ignoring internal degrees of freedom, is $z=V/\lambda_T^3$ with thermal wavelength $\lambda_T=h/\sqrt{2\pi mk_BT}$; for $N$ indistinguishable particles $Z=z^N/N!$, Stirling's formula gives the free energy, and $P=-(\partial F/\partial V)_{T,N}$ gives the equation of state.

$$F=-Nk_BT\left[\ln\frac{V}{N\lambda_T^3}+1\right],\qquad P=\frac{Nk_BT}{V},\qquad U=\frac32Nk_BT$$

$1/N!$ 修正不可分辨粒子的重複計數，缺少它時熵不具廣延性，混合相同氣體也會出現虛假的熵增，即吉布斯佯謬；平均能量由 $U=-\partial\ln Z/\partial\beta$ 得 $\tfrac32Nk_BT$，與能量均分一致。
The factor $1/N!$ corrects overcounting of indistinguishable particles; without it the entropy is not extensive and mixing identical gases shows a spurious entropy increase, the Gibbs paradox; the mean energy from $U=-\partial\ln Z/\partial\beta$ is $\tfrac32Nk_BT$, consistent with equipartition.

檢查：$F$ 對 $N,V$ 同比例縮放時按 $N$ 縮放，廣延性成立；$\lambda_T$ 隨溫度升高而減小，$z$ 增大，熵隨溫度上升，方向正確。
Check: $F$ scales with $N$ when $N$ and $V$ are scaled together, so extensivity holds; $\lambda_T$ decreases as temperature rises, $z$ grows, and entropy increases with temperature, all in the correct direction.

### 詳解 10：費米能與零溫壓強 Solution 10: Fermi Energy and Zero-Temperature Pressure

題目：三維自由電子氣在零溫時的費米能如何由電子數密度 $n=N/V$ 決定？估計零溫壓強與平均電子能量的關係。
Problem: How is the Fermi energy of a three-dimensional free electron gas at zero temperature determined by the electron number density $n=N/V$, and what is the relation between zero-temperature pressure and mean electron energy?

零溫時電子填滿動量空間中半徑 $p_F$ 的球，每個動量態容納兩個自旋電子，計數得 $N=2\cdot V\cdot(4\pi p_F^3/3)/h^3$，解出 $p_F=\hbar(3\pi^2n)^{1/3}$，費米能 $\varepsilon_F=p_F^2/2m$。
At zero temperature electrons fill a sphere of radius $p_F$ in momentum space, each momentum state holding two spin states, and counting gives $N=2\cdot V\cdot(4\pi p_F^3/3)/h^3$, hence $p_F=\hbar(3\pi^2n)^{1/3}$ and Fermi energy $\varepsilon_F=p_F^2/2m$.

$$\varepsilon_F=\frac{\hbar^2}{2m}(3\pi^2n)^{2/3},\qquad U=\frac35N\varepsilon_F,\qquad P=\frac23\frac{U}{V}=\frac25n\varepsilon_F$$

總能量由對費米海積分得 $U=\tfrac35N\varepsilon_F$，即平均電子能量為費米能的五分之三；壓強由 $P=-(\partial U/\partial V)_N$ 且 $\varepsilon_F\propto V^{-2/3}$ 得 $P=\tfrac23U/V$，零溫不為零，來源是泡利原理迫使電子佔據高動量態而非熱運動。
Integrating over the Fermi sea gives total energy $U=\tfrac35N\varepsilon_F$, a mean electron energy of three-fifths of the Fermi energy; pressure from $P=-(\partial U/\partial V)_N$ with $\varepsilon_F\propto V^{-2/3}$ gives $P=\tfrac23U/V$, nonzero at zero temperature because the Pauli principle forces electrons into high-momentum states rather than because of thermal motion.

檢查：$n\to0$ 時費米能與壓強歸零；量綱上 $\hbar^2n^{2/3}/m$ 為能量；金屬中 $n\sim10^{29}\ \mathrm{m^{-3}}$ 給出 $\varepsilon_F$ 為數電子伏特量級，與已知金屬費米能一致。
Check: Fermi energy and pressure vanish as $n\to0$; $\hbar^2n^{2/3}/m$ has dimensions of energy; and a metallic density $n\sim10^{29}\ \mathrm{m^{-3}}$ gives $\varepsilon_F$ of order a few electronvolts, consistent with known metallic Fermi energies.

## 限時練習計劃與錯誤日誌 Timed Practice Plan and Error Log

一個可持續的練習節奏是每週完成若干次單題限時訓練與一次多題模擬：單題訓練針對錯誤日誌中最高頻的類別，多題模擬訓練時間分配與跳題紀律；兩者之後都必須復盤，否則練習只會固化既有習慣，包括錯誤習慣。
A sustainable rhythm combines several single-problem timed sessions each week with one multi-problem mock: single sessions target the most frequent category in the error log, the mock trains time allocation and skipping discipline, and both must be followed by review, without which practice merely entrenches existing habits, including bad ones.

錯誤日誌建議包含五欄：題目領域、失分類別、觸發條件、正確的標準動作、重練日期；填寫時只寫可行動的內容，例如「微擾題未查簡併」而非「量子力學不好」，因為前者能直接轉化為下一次練習的檢查清單，後者不能。
The error log should have five columns: problem area, error category, trigger condition, correct standard move, and date for re-practice; entries should be actionable — "did not check degeneracy in a perturbation problem" rather than "bad at quantum mechanics" — because the former converts directly into a checklist for the next session and the latter does not.

```mermaid
classDiagram
    class 錯誤日誌 ErrorLog {
        +領域 area
        +類別 category
        +觸發條件 trigger
        +標準動作 standardMove
        +重練日期 retryDate
    }
    class 練習 Practice {
        +限時作答 timedAttempt
        +復盤 review
        +針對重練 targetedRetry
    }
    練習 Practice --> 錯誤日誌 ErrorLog : 記錄 records
    錯誤日誌 ErrorLog --> 練習 Practice : 決定靶心 sets target
```

考前最後階段的任務是收縮而非擴張：把每個領域壓縮成一頁標準動作與陷阱清單，反覆默寫標誌方程與檢查步驟，停止學習新題型；資格考試考查的是已掌握內容在壓力下的可靠提取，收縮訓練正對應這一目標。
The final pre-exam stage is contraction, not expansion: compress each area into one page of standard moves and traps, repeatedly reproduce signature equations and checking steps from memory, and stop learning new problem types; a qualifying exam tests reliable retrieval of mastered material under pressure, and contraction training matches exactly that goal.

最後提醒：本章所有練習均為自學訓練材料，不代表任何院校的官方題型、分值或規則，考生應以所屬院校公布的考試大綱與往年試題校準練習範圍，並把本章方法用於那個範圍之內的題目。
A final reminder: all exercises in this chapter are self-study training material and represent no institution's official question types, marks, or regulations; candidates should calibrate the scope of practice against their own institution's published syllabus and past papers, and apply the methods here to problems within that scope.

## References 參考文獻

- Arnold (1989). *Mathematical Methods of Classical Mechanics*, 2nd edition. Springer.
- Bell (1964). On the Einstein Podolsky Rosen paradox. *Physics Physique Fizika*, 1, 195–200.
- Boltzmann (1877). Über die Beziehung zwischen dem zweiten Hauptsatze der mechanischen Wärmetheorie und der Wahrscheinlichkeitsrechnung. *Sitzungsberichte der Akademie der Wissenschaften Wien*, 76, 373–435.
- Dirac (1930). *The Principles of Quantum Mechanics*. Clarendon Press.
- Feynman (1948). Space-time approach to non-relativistic quantum mechanics. *Reviews of Modern Physics*, 20, 367–387.
- Fuchs (2010). QBism, the perimeter of quantum Bayesianism. arXiv:1003.5209.
- Gibbs (1902). *Elementary Principles in Statistical Mechanics*. Yale University Press.
- Goldstein (2002). *Classical Mechanics*, 3rd edition. Addison-Wesley.
- Griffiths (2017). *Introduction to Electrodynamics*, 4th edition. Cambridge University Press.
- Griffiths (2018). *Introduction to Quantum Mechanics*, 3rd edition. Cambridge University Press.
- Jackson (1998). *Classical Electrodynamics*, 3rd edition. Wiley.
- Jaynes (1957). Information theory and statistical mechanics. *Physical Review*, 106, 620–630.
- Landau (1937). On the theory of phase transitions. *Physikalische Zeitschrift der Sowjetunion*, 11, 26–47.
- Landau (1976). *Mechanics*, 3rd edition. Butterworth-Heinemann.
- Landau (1980). *Statistical Physics, Part 1*, 3rd edition. Butterworth-Heinemann.
- Maxwell (1865). A dynamical theory of the electromagnetic field. *Philosophical Transactions of the Royal Society*, 155, 459–512.
- Noether (1918). Invariante Variationsprobleme. *Nachrichten von der Gesellschaft der Wissenschaften zu Göttingen*, 235–257.
- Pathria (2011). *Statistical Mechanics*, 3rd edition. Academic Press.
- Sakurai (1994). *Modern Quantum Mechanics*, revised edition. Addison-Wesley.
- Wilson (1971). Renormalization group and critical phenomena. *Physical Review B*, 4, 3174–3183.
- Zurek (1981). Pointer basis of quantum apparatus. *Physical Review D*, 24, 1516–1525.
