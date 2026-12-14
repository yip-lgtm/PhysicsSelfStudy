# PHYS — Honors QM I（榮譽量子力學 I，cross-listed 副修限制選修）

本檔案係畀已有完整本科物理同數學成熟度嘅讀者：唔再重複入門量子力學嘅波函數直覺，而係由希爾伯特空間、算符代數、對稱性同角動量出發，嚴格重建量子理論，再進入微擾入門同糾纏。跨列版本嘅定位係「形式主義優先」：每條物理結論都要講得出佢依賴邊個公設、邊個定義域、邊個近似，唔可以只背公式外形。

This file is for readers who already have full undergraduate physics and mathematical maturity: instead of repeating introductory wave-function intuition, it rebuilds quantum theory rigorously from Hilbert space, operator algebra, symmetry and angular momentum, then moves to an introduction to perturbation theory and to entanglement. The cross-listed version is formalism-first: every physical conclusion must state which postulate, which domain and which approximation it depends on, rather than merely recalling the shape of a formula.

榮譽課程同普通課程嘅分別唔係題目更難咁簡單，而係要求證明意識。譬如「可觀測量係厄米算符」呢句說話，喺有限維入面幾乎係定義，喺無限維入面卻牽涉對稱算符同自伴算符嘅分別、定義域係咪稠密、譜定理點樣保證測量結果係實數。忽略呢啲細節，喺處理位置、動量同哈密頓量嗰陣就會得出形式上正確、數學上無意義嘅推導。

The difference between an honours course and a standard course is not simply harder problems but a demand for proof awareness. The statement that observables are Hermitian operators, for example, is almost a definition in finite dimensions, whereas in infinite dimensions it involves the distinction between symmetric and self-adjoint operators, whether the domain is dense, and how the spectral theorem guarantees real measurement outcomes. Ignoring those details produces formally correct but mathematically meaningless derivations when handling position, momentum and the Hamiltonian.

學習次序建議如下：先掌握態、內積、基底同密度算符，再學算符、對易關係同不確定性，之後用角動量作為對稱性嘅完整範例，跟住先至用微擾論處理無解析解嘅哈密頓量，最後用糾纏檢驗自己係咪真係明白複合系統。呢個次序有意將「計數技巧」放喺「概念結構」之後，因為榮譽程度嘅考試通常獎勵結構理解多過代入速度。

The recommended order of study is as follows: first master states, inner products, bases and density operators, then operators, commutation relations and uncertainty, then use angular momentum as the complete example of symmetry, only then use perturbation theory for Hamiltonians without analytic solutions, and finally use entanglement to test whether composite systems are truly understood. This order deliberately places calculational technique after conceptual structure, because honours-level examinations usually reward structural understanding more than substitution speed.

## 雙語關鍵概念表 Bilingual Key Concepts

| English | 中文 | Precise meaning | 精確意義 |
|---|---|---|---|
| Hilbert space | 希爾伯特空間 | Complete inner-product space of states | 態嘅完備內積空間 |
| Ket / bra | 右矢／左矢 | Vector and its dual functional | 向量同其對偶泛函 |
| Inner product | 內積 | Amplitude overlap, conjugate-linear in first slot | 振幅重疊，第一槽共軛線性 |
| Norm / normalisation | 範數／歸一化 | Total probability fixed to one | 總概率固定為一 |
| Complete basis | 完備基底 | Resolution of identity | 單位算符分解 |
| Orthonormality | 正交歸一性 | Kronecker or Dirac delta condition | 克羅內克或狄拉克 δ 條件 |
| Linear operator | 線性算符 | Map respecting superposition | 保持疊加嘅映射 |
| Hermitian / self-adjoint | 厄米／自伴 | Real spectrum, spectral decomposition | 實譜，可作譜分解 |
| Eigenvalue problem | 本徵值問題 | Allowed outcomes and eigenstates | 容許結果同本徵態 |
| Commutator | 對易子 | Obstruction to simultaneous sharp values | 同時取確定值嘅障礙 |
| Unitary evolution | 么正演化 | Norm-preserving time translation | 保範數嘅時間平移 |
| Hamiltonian | 哈密頓量 | Generator of time evolution, energy observable | 時間演化生成元，能量可觀測量 |
| Born rule | 玻恩定則 | Probability as squared modulus of amplitude | 概率等於振幅模平方 |
| Projection postulate | 投影公設 | Ideal measurement update rule | 理想測量更新規則 |
| Density operator | 密度算符 | Pure and mixed states in one object | 純態同混合態嘅統一物件 |
| Expectation value | 期望值 | Ensemble mean of outcomes | 結果嘅系綜平均 |
| Variance / uncertainty | 方差／不確定度 | Spread of outcome distribution | 結果分佈嘅寬度 |
| Symmetry generator | 對稱生成元 | Hermitian generator of unitary symmetry | 么正對稱嘅厄米生成元 |
| Angular momentum | 角動量 | Generator of rotations, SU(2) algebra | 轉動生成元，SU(2) 代數 |
| Ladder operator | 升降算符 | Raises or lowers magnetic quantum number | 升高或降低磁量子數 |
| Clebsch–Gordan coefficient | 克萊布希—戈登係數 | Coupling of two angular momenta | 兩個角動量耦合係數 |
| Perturbation theory | 微擾論 | Systematic expansion in small coupling | 以小耦合作系統展開 |
| Degeneracy | 簡併 | Several states sharing one eigenvalue | 多個態共享同一本徵值 |
| Variational principle | 變分原理 | Upper bound on ground-state energy | 基態能量上界 |
| Tensor product | 張量積 | Hilbert space of composite system | 複合系統希爾伯特空間 |
| Entanglement | 糾纏 | Non-separable composite pure state | 不可分離嘅複合純態 |
| Reduced density operator | 約化密度算符 | Partial trace over one subsystem | 對子系統作偏跡 |
| Bell inequality | 貝爾不等式 | Bound obeyed by local hidden variables | 局域隱變量遵守嘅界 |
| Decoherence | 退相干 | Suppression of interference by environment | 環境抑制干涉 |
| Selection rule | 選擇定則 | Matrix element forced to vanish by symmetry | 對稱性迫使矩陣元為零 |

上表唔係詞彙表咁簡單，而係成科嘅地圖：左邊兩欄畀名稱，中間畀操作定義，右邊提醒你每概念喺邊度會出錯。溫習嗰陣應該遮住右邊，自己講出精確意義同一個反例；講唔出反例，通常代表只記得名詞，仲未掌握概念嘅邊界。

The table above is not merely a vocabulary list but a map of the whole subject: the left columns give names, the middle gives operational definitions, and the right reminds you where each concept can go wrong. When revising, cover the right-hand side and state the precise meaning and one counterexample yourself; if no counterexample comes to mind, you usually remember only the noun and have not yet grasped the boundary of the concept.

## 五個核心心智模型 Five Core Mental Models

### 心智模型一：態係射線，唔係箭頭本身 Mental Model 1

物理態由希爾伯特空間入面嘅一條射線代表：整體相位唔同、範數唔同嘅向量描述同一物理態，真正有意義嘅係相對相位同振幅比。呢個模型解釋點解全域相位永遠測唔到，而干涉實驗對相對相位極敏感；亦解釋點解歸一化唔係物理假設，而係揀代表元嘅約定。初學者最常見錯誤係將波函數某點嘅複數值當成可測量，忘記只有振幅模平方同相位差進入概率。

A physical state is represented by a ray in Hilbert space: vectors differing by an overall phase or norm describe the same physical state, and what matters is relative phase and amplitude ratios. This model explains why a global phase can never be measured while interference experiments are exquisitely sensitive to relative phase, and why normalisation is a choice of representative rather than a physical assumption. The commonest beginner error is treating the complex value of a wave function at a point as measurable, forgetting that only squared moduli and phase differences enter probabilities.

射線觀點仲帶出一個深層後果：疊加唔係「同時係兩樣嘢」嘅含糊講法，而係向量加法嘅精確陳述，基底一換，成分就跟住變，但射線本身不變。講「電子同時行兩條縫」如果唔指明基底同測量安排，就係無內容嘅口號；指明之後，佢只係位置基底成分非零嘅簡寫。

The ray viewpoint has a further deep consequence: superposition is not a vague claim of being two things at once but a precise statement of vector addition; change the basis and the components change while the ray itself does not. Saying that an electron goes through both slits at once is an empty slogan unless the basis and measurement arrangement are specified; once specified, it is shorthand for non-vanishing components in the position basis.

### 心智模型二：可觀測量係譜，測量係投影 Mental Model 2

每個可觀測量對應一個自伴算符，佢嘅譜就係可能結果集合，譜投影就畀出每個結果嘅概率同測量後態。呢個模型將「量到咩」同「量完變成咩」綁埋一齊，亦解釋點解唔對易嘅量唔可以有共同本徵基底。von Neumann (1932) 將呢套語言系統化，令量子力學由一堆計算規則變成一套公理化理論。

Each observable corresponds to a self-adjoint operator whose spectrum is the set of possible outcomes, while its spectral projections give the probability of each outcome and the post-measurement state. This model binds what is measured to what the state becomes, and explains why non-commuting quantities cannot share an eigenbasis. von Neumann (1932) systematised this language, turning quantum mechanics from a bundle of calculational rules into an axiomatic theory.

要小心嘅係，投影公設描述嘅係理想、強、可重複嘅測量；弱測量、連續監測同廣義測量需要 POVM 等推廣。榮譽程度要求你識分「理論核心」同「理想化模型」：唔好將投影當成所有實驗室程序嘅字面描述，亦唔好因為佢理想化就否定佢喺理想極限嘅正確性。

Care is needed because the projection postulate describes ideal, strong, repeatable measurement; weak measurement, continuous monitoring and generalised measurement require extensions such as POVMs. Honours level requires distinguishing the theoretical core from an idealised model: do not treat projection as a literal description of every laboratory procedure, and do not reject its correctness in the ideal limit merely because it is idealised.

### 心智模型三：對稱性生成守恆律同量子數 Mental Model 3

連續對稱性由厄米生成元實現：平移生成動量、轉動生成角動量、時間平移生成能量；生成元同哈密頓量對易，嗰個量就守恆，佢嘅本徵值就成為標籤態嘅量子數。呢個模型將守恆律由經驗規則提升為結構定理，亦解釋點解選擇定則唔使逐個積分計，睇對稱性就知邊啲矩陣元必為零。

Continuous symmetries are implemented by Hermitian generators: translations generate momentum, rotations generate angular momentum, and time translation generates energy; when a generator commutes with the Hamiltonian, that quantity is conserved and its eigenvalues label states as quantum numbers. This model promotes conservation laws from empirical rules to structural theorems, and explains why selection rules need not be computed integral by integral, since symmetry already forces certain matrix elements to vanish.

角動量係呢個模型嘅試金石：只用對易代數，唔使解微分方程，就可以推出 j 係整數或半整數、m 嘅取值範圍同升降算符作用。邊啲結論嚟自代數、邊啲嚟自軌道角動量嘅具體實現，必須分清楚，否則會誤以為半整數自旋可以由球諧函數得到。

Angular momentum is the touchstone of this model: using only the commutation algebra, without solving differential equations, one derives that j is integer or half-integer, the allowed range of m, and the action of ladder operators. Which conclusions come from algebra and which from the concrete realisation of orbital angular momentum must be kept apart, otherwise one mistakenly expects half-integer spin to emerge from spherical harmonics.

### 心智模型四：近似係受控嘅展開，唔係猜測 Mental Model 4

真實哈密頓量好少有解析解，微擾論、變分法同數值對角化就係受控近似嘅三條路：每條都要講明小參數係咩、誤差階數係咩、邊度會失效。微擾論嘅力量唔喺一階修正條公式，而喺佢畀出系統性改進同誤差估計嘅框架；離開小參數，展開級數可以發散，形式上計到高階反而更差。

Real Hamiltonians rarely admit analytic solutions, and perturbation theory, variational methods and numerical diagonalisation are three routes to controlled approximation: each must state its small parameter, its error order and where it fails. The power of perturbation theory lies not in the first-order correction formula but in the framework for systematic improvement and error estimation; without a small parameter the series can diverge, and computing formally to higher order can make matters worse.

變分原理提供互補嘅心智圖像：任何試探態嘅能量期望值都係基態能量上界，所以揀得越好嘅試探函數，界就越緊。呢個不等式方向好重要，考試同研究入面將上界講成下界係嚴重錯誤，因為佢會令你對近似質素作出完全相反嘅判斷。

The variational principle provides a complementary mental picture: the energy expectation value in any trial state is an upper bound on the ground-state energy, so a better trial function gives a tighter bound. The direction of this inequality matters greatly; calling an upper bound a lower bound in an examination or in research is a serious error because it reverses your judgement of approximation quality.

### 心智模型五：複合系統大過部分之和 Mental Model 5

兩個系統嘅聯合希爾伯特空間係張量積，維度相乘而唔係相加，於是存在唔可以寫成乘積嘅糾纏態。呢個模型係量子理論最非古典嘅地方：整體可以處於純態，而每個部分單獨睇卻係混合態，信息儲存喺關聯入面而唔喺個別部分。Schrödinger (1935) 創造糾纏一詞，正係要指出呢個特徵係量子力學嘅核心而唔係邊緣現象。

The joint Hilbert space of two systems is a tensor product whose dimension multiplies rather than adds, so there exist entangled states that cannot be written as products. This model is the most non-classical part of quantum theory: the whole can be in a pure state while each part separately is in a mixed state, with information stored in correlations rather than in the individual parts. Schrödinger (1935) coined the term entanglement precisely to identify this feature as central to quantum mechanics rather than a marginal phenomenon.

糾纏唔等於超光速通訊：約化密度算符保證局域統計唔受遠處測量選擇影響，違反嘅係局域實在論嘅聯合假設，而唔係相對論因果。將呢兩句分開，先至算真正明白貝爾定理；混為一談，就會喺「量子非局域」同「訊號傳播」之間不斷滑動。

Entanglement is not superluminal communication: the reduced density operator guarantees that local statistics are unaffected by distant measurement choices, and what is violated is the joint assumption of local realism, not relativistic causality. Separating those two statements is what it means to understand Bell's theorem; conflating them slides endlessly between quantum nonlocality and signal propagation.

```mermaid
flowchart TD
    A[Hilbert space state ray] --> B[Operators and spectra]
    B --> C[Symmetry generators]
    C --> D[Angular momentum algebra]
    B --> E[Perturbation and variational bounds]
    A --> F[Tensor product]
    F --> G[Entanglement and reduced states]
    D --> H[Selection rules]
    E --> H
```

上圖顯示五個心智模型唔係並列清單，而係一條依賴鏈：無態嘅射線觀點就無算符譜，無譜就無對稱量子數，無張量積就無糾纏。溫習嗰陣如果某章卡住，應該沿圖向上追溯邊個前置概念未穩，而唔係重複刷同類題目。

The diagram shows that the five mental models are not a parallel list but a dependency chain: without the ray view of states there is no operator spectrum, without spectra there are no symmetry quantum numbers, and without the tensor product there is no entanglement. When a chapter blocks you during revision, trace upward along the diagram to find which prerequisite concept is unstable rather than repeatedly drilling similar problems.

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：波函數係實在定係知識？ Fundamental Disagreement 1

主張波函數實在嘅一方最強論證係：干涉、糾纏同貝爾違例顯示態向量帶有唔可以還原為局域無知嘅結構；如果波函數只係知識，兩個觀察者對同一系統嘅不同指派點解永遠唔會畀出矛盾預測，需要額外公設去約束。PBR 定理一類結果進一步限制「不同量子態只係知識重疊」嘅模型，令純知識詮釋嘅空間收窄。

The strongest argument for wave-function realism is that interference, entanglement and Bell violations show the state vector carries structure irreducible to local ignorance; if the wave function were mere knowledge, extra postulates would be needed to explain why different observers' assignments for the same system never yield contradictory predictions. Results of the PBR type further constrain models in which distinct quantum states merely overlap in knowledge, narrowing the space for a purely epistemic interpretation.

主張知識詮釋嘅一方最強論證係：態指派明顯依賴觀察者掌握嘅信息同所選實驗安排，測量後嘅「塌縮」更似貝葉斯更新而唔似物理過程，而且將波函數當成高維構型空間入面嘅實在場，會帶來本體論膨脹同相對論協變嘅困難。呢派提醒我哋：預測成功唔自動證明數學物件字面存在。

The strongest argument for the epistemic interpretation is that state assignment plainly depends on the observer's information and chosen experimental arrangement, post-measurement collapse resembles Bayesian updating more than a physical process, and treating the wave function as a real field in high-dimensional configuration space brings ontological inflation and difficulties with relativistic covariance. This side reminds us that predictive success does not automatically prove the literal existence of a mathematical object.

榮譽程度嘅處理方法唔係揀邊站隊，而係分清邊啲結論唔依賴詮釋：概率、譜、對易關係同貝爾界都係操作性嘅；邊啲講法係詮釋附加嘅，例如「塌縮係真實物理事件」。考試答案應該先畀操作結論，再標明詮釋層次，唔好將哲學立場扮成推導結果。

The honours-level approach is not to pick a team but to separate conclusions independent of interpretation, such as probabilities, spectra, commutation relations and Bell bounds, which are operational, from interpretive additions such as collapse as a real physical event. Examination answers should give the operational conclusion first and then mark the interpretive level, rather than dressing a philosophical stance as a derived result.

### 根本分歧二：測量問題需唔需要新物理？ Fundamental Disagreement 2

主張需要新物理嘅一方最強論證係：么正演化係線性同確定嘅，測量結果卻係單一同隨機嘅，兩者之間無連續過渡；退相干只解釋干涉點解消失，唔解釋點解只出現一個結果。客觀塌縮模型因此提出可檢驗嘅修正，令分歧由哲學變成實驗問題，呢點係佢哋最有力嘅地方。

The strongest argument that new physics is needed is that unitary evolution is linear and deterministic while measurement outcomes are single and random, with no continuous transition between them; decoherence explains why interference disappears but not why only one outcome occurs. Objective collapse models therefore propose testable modifications, turning the disagreement from philosophy into experiment, which is their most powerful feature.

主張唔需要新物理嘅一方最強論證係：多世界詮釋保留么正演化而將單一結果理解為分支相對性，哥本哈根式講法則將測量視為理論嘅原始概念；兩者都無引入未證實嘅動力學，而且至今所有實驗同標準量子力學一致。佢哋反問：喺無實驗偏差之前，修改一條極成功嘅理論，理據係咪只係哲學不安？

The strongest argument that no new physics is needed is that the many-worlds interpretation keeps unitary evolution and treats single outcomes as branch-relative, while Copenhagen-style accounts treat measurement as a primitive concept of the theory; neither introduces unconfirmed dynamics, and every experiment so far agrees with standard quantum mechanics. They ask in return whether, absent experimental deviation, modifying an extremely successful theory is motivated only by philosophical discomfort.

呢個根本分歧教訓係：退相干、塌縮同詮釋係三件唔同嘅事。退相干係標準理論內嘅動力學過程，塌縮可以係公設、有效描述或新物理，詮釋係對形式主義嘅理解框架。將三者混為一談，會寫出「環境令波函數塌縮所以測量問題解決」呢類錯誤句子。

The lesson of this fundamental disagreement is that decoherence, collapse and interpretation are three different things. Decoherence is a dynamical process inside standard theory, collapse may be a postulate, an effective description or new physics, and interpretation is a framework for understanding the formalism. Conflating the three produces erroneous sentences claiming that the environment collapses the wave function and thereby solves the measurement problem.

### 根本分歧三：形式主義優先定係物理圖像優先？ Fundamental Disagreement 3

形式主義優先一方最強論證係：希爾伯特空間公設一次過處理自旋、軌道、光子同多體系統，唔依賴任何特定圖像，證明咗嘅定理可以跨系統搬運；Dirac (1930) 嘅符號法正係靠呢種抽象統一咗波動力學同矩陣力學。圖像先行好易將古典直覺偷運入嚟，例如將自旋想像成小球自轉。

The strongest argument for formalism first is that Hilbert-space postulates handle spin, orbital motion, photons and many-body systems at once without depending on any particular picture, and proven theorems transfer across systems; the notation of Dirac (1930) unified wave mechanics and matrix mechanics through exactly this abstraction. Picture-first thinking easily smuggles in classical intuition, such as imagining spin as a tiny rotating ball.

物理圖像優先一方最強論證係：無圖像嘅形式操作好易變成符號遊戲，學生會計升降算符卻唔知點解角動量守恆同轉動不變性有關，亦唔識判斷近似喺物理上合唔合理。Feynman 式教學強調數量級、極限情況同實驗圖像，認為理解嘅標誌係可以喺多種表象之間翻譯，而唔係只識一種。

The strongest argument for physical picture first is that formal manipulation without pictures easily becomes a symbol game: students compute with ladder operators yet do not know why angular momentum conservation relates to rotational invariance, nor how to judge whether an approximation is physically reasonable. Feynman-style teaching stresses orders of magnitude, limiting cases and experimental pictures, holding that understanding means translating between representations rather than mastering only one.

本檔案嘅立場係兩者都要，但次序有別：先用形式主義定邊界，再用圖像填意義，最後用極限情況同數量級檢查。每條重要公式都應該經得起三重檢驗——量綱正確、極限合理、特殊情況同已知結果吻合——缺一重都唔算完成推導。

The position of this file is that both are needed but in a definite order: use formalism to set boundaries, pictures to fill in meaning, and limiting cases with orders of magnitude to check. Every important formula should pass three tests, correct dimensions, sensible limits, and agreement with known results in special cases; missing any one means the derivation is unfinished.

```mermaid
sequenceDiagram
    participant S as System 系統
    participant A as Apparatus 儀器
    participant E as Environment 環境
    S->>A: Unitary coupling 么正耦合
    A->>E: Entanglement spreads 糾纏擴散
    E-->>A: Interference suppressed 干涉受抑
    A-->>S: Single outcome recorded 記錄單一結果
```

上面時序圖將測量拆成耦合、糾纏擴散、干涉受抑同結果記錄四步，提醒讀者退相干只覆蓋中間兩步。任何聲稱解決測量問題嘅講法，都要指明佢處理緊邊一步，否則只係將困難搬去另一個詞彙後面。

The sequence diagram above splits measurement into coupling, entanglement spreading, interference suppression and outcome recording, reminding readers that decoherence covers only the middle two steps. Any claim to solve the measurement problem must specify which step it addresses, otherwise it merely moves the difficulty behind another word.

## 十個深度問題 Ten Deep Questions

以下十條深度問題設計嚟區分死背同理解：每條都要求你喺唔同表象、極限或反例之間移動。答唔出唔代表要重讀全章，而係指出邊個心智模型未穩，應該返去嗰節重做推導。

The ten deep questions below are designed to distinguish memorisation from understanding: each requires moving between representations, limits or counterexamples. Being unable to answer does not mean rereading the whole chapter; it identifies which mental model is unstable and which section's derivation should be redone.

1. 點解整體相位不可測，但相對相位可以？如果將兩個態各乘唔同相位再疊加，概率點變？
2. 對稱算符同自伴算符喺無限維有咩分別？舉一個形式厄米但定義域出問題嘅例子。
3. 點解唔對易嘅可觀測量唔可以有完備共同本徵基底？簡併情況有咩微妙之處？
4. 只用角動量對易代數，點樣推出 j 半整數容許、但軌道角動量只容許整數？
5. 微擾論一階能量修正點解只用未擾態，波函數修正卻要成個譜？簡併時點解失效？
6. 變分上界點解唔可以反過嚟用嚟證明近似好差？試探函數揀得差會發生咩事？
7. 純態同混合態點樣用密度算符區分？點解約化態混合唔代表整體混合？
8. 貝爾違例排除嘅係邊組假設嘅合取？點解唔等於可以超光速傳訊？
9. 退相干解釋咗咩、無解釋咩？用測量時序圖逐步講。
10. 選擇定則點樣由對稱性推出而唔使計積分？舉一個角動量耦合例子。

1. Why is a global phase unmeasurable while a relative phase is measurable, and how do probabilities change if two states are multiplied by different phases before superposition?
2. What distinguishes symmetric from self-adjoint operators in infinite dimensions, and what is an example that is formally Hermitian but has a domain problem?
3. Why can non-commuting observables not possess a complete common eigenbasis, and what subtlety arises under degeneracy?
4. Using only the angular momentum commutation algebra, how does one derive that half-integer j is allowed while orbital angular momentum allows only integers?
5. Why does the first-order energy correction in perturbation theory need only the unperturbed state while the wave-function correction needs the whole spectrum, and why does degeneracy break the method?
6. Why can the variational upper bound not be reversed to prove an approximation is poor, and what happens with a badly chosen trial function?
7. How are pure and mixed states distinguished with the density operator, and why does a mixed reduced state not imply a mixed whole?
8. Which conjunction of assumptions does a Bell violation exclude, and why is it not equivalent to superluminal signalling?
9. What does decoherence explain and what does it not explain, stated step by step with the measurement sequence?
10. How are selection rules derived from symmetry without evaluating integrals, illustrated by an angular momentum coupling example?

```mermaid
mindmap
  root((Honors QM I))
    Formalism 形式主義
      Hilbert space
      Operators
      Density operator
    Symmetry 對稱性
      Generators
      Angular momentum
      Selection rules
    Approximation 近似
      Perturbation
      Variational
    Composite 複合系統
      Tensor product
      Entanglement
      Bell bounds
```

心智圖嘅用途係自測覆蓋範圍：遮住任何一枝，你應該講得出嗰枝嘅定義、主定理同一個計算例子。三者缺一，嗰枝就係未完成，唔好用「大概識」掩蓋。

The mind map serves as a coverage self-test: cover any branch and you should be able to state its definition, main theorem and one calculational example. If any of the three is missing, that branch is unfinished and should not be covered over with a claim of roughly knowing it.

## Deep Dive 1：希爾伯特空間、基底同密度算符

態向量住喺複希爾伯特空間，內積對第二槽線性、第一槽共軛線性，範數由內積誘導。完備性保證柯西序列有極限，呢點喺無限維唔係技術裝飾：傅里葉展開、波包演化同譜分解都要靠極限存在。有限維直覺可以借用，但每借一次都要問定義域同收斂係咪仍然成立。

State vectors live in a complex Hilbert space whose inner product is linear in the second slot and conjugate-linear in the first, with the norm induced by the inner product. Completeness guarantees limits of Cauchy sequences, which in infinite dimensions is not technical decoration: Fourier expansions, wave-packet evolution and spectral decompositions all rely on limits existing. Finite-dimensional intuition may be borrowed, but each borrowing must ask whether domain and convergence still hold.

$$|\psi\rangle = \sum_n c_n |n\rangle, \qquad c_n = \langle n|\psi\rangle, \qquad \sum_n |n\rangle\langle n| = \hat{1}$$

上式係單位分解：任何態都可以喺完備正交歸一基底展開，係數係內積，概率係係數模平方。連續譜情況求和變積分、克羅內克 δ 變狄拉克 δ，位置本徵態唔可歸一化，要用波包或 rigged Hilbert space 處理。將連續本徵態當普通向量用，係形式推導最常見嘅隱藏錯誤。

The equation above is the resolution of identity: any state expands in a complete orthonormal basis, coefficients are inner products, and probabilities are squared moduli of coefficients. For continuous spectra sums become integrals and Kronecker deltas become Dirac deltas; position eigenstates are not normalisable and require wave packets or a rigged Hilbert space. Treating continuous eigenstates as ordinary vectors is the commonest hidden error in formal derivations.

密度算符將純態同混合態統一：純態密度算符係投影、跡平方等於一；混合態係概率加權投影和、跡平方小於一。期望值用跡公式計，唔依賴基底揀擇。呢個物件唔係「唔知邊個純態」嘅方便寫法咁簡單，因為同一密度算符可以由唔同系綜分解得到，局域測量分唔出邊個分解係「真」嘅。

The density operator unifies pure and mixed states: a pure-state density operator is a projector with squared trace equal to one, while a mixed state is a probability-weighted sum of projectors with squared trace below one. Expectation values use the trace formula independent of basis choice. This object is not merely convenient notation for ignorance of which pure state obtains, because the same density operator admits different ensemble decompositions that local measurements cannot distinguish.

$$\hat{\rho} = \sum_i p_i |\psi_i\rangle\langle\psi_i|, \qquad \langle \hat{A}\rangle = \mathrm{Tr}(\hat{\rho}\hat{A}), \qquad \mathrm{Tr}(\hat{\rho}^2) \le 1$$

跡平方判據畀出純度嘅定量量度，亦係後面判斷糾纏約化態嘅工具。要注意純度唔係熵：馮諾依曼熵用本徵值對數，兩者單調相關但數值唔同，寫答案嗰陣唔可以互換名稱。

The squared-trace criterion gives a quantitative measure of purity and later serves to diagnose entangled reduced states. Purity is not entropy: von Neumann entropy uses logarithms of eigenvalues; the two are monotonically related but numerically different, and their names must not be interchanged in answers.

```mermaid
stateDiagram-v2
    [*] --> PureState: projector, Tr rho^2 = 1
    PureState --> MixedState: ensemble averaging 系綜平均
    PureState --> EntangledWhole: tensor product 張量積
    EntangledWhole --> MixedReduced: partial trace 偏跡
    MixedState --> PureState: ideal measurement projection 投影
    MixedReduced --> [*]: local description only 局域描述
```

狀態圖強調兩條通往混合嘅路完全唔同：一條係經典無知嘅系綜平均，另一條係糾纏整體嘅偏跡。前者原則上可以靠額外信息消除，後者唔可以，因為信息根本唔喺局域部分入面。

The state diagram stresses that two routes to mixedness are entirely different: classical ignorance through ensemble averaging, and partial trace of an entangled whole. The former can in principle be removed by extra information; the latter cannot, because the information is not contained in the local part at all.

## Deep Dive 2：算符、對易關係同不確定性

可觀測量用自伴算符表示，譜定理保證實本徵值同完備譜分解。有限維入面厄米矩陣自動對角化；無限維入面要檢查定義域，因為位置同動量都係無界算符，唔可以喺成個希爾伯特空間定義。呢個分別唔係數學家嘅潔癖：邊界條件唔同，同一微分表達式可以對應唔同自伴擴張同唔同物理。

Observables are represented by self-adjoint operators, and the spectral theorem guarantees real eigenvalues and a complete spectral decomposition. In finite dimensions Hermitian matrices diagonalise automatically; in infinite dimensions domains must be checked because position and momentum are unbounded and cannot be defined on the whole Hilbert space. This distinction is not mathematical fastidiousness: different boundary conditions make the same differential expression correspond to different self-adjoint extensions and different physics.

$$[\hat{x}, \hat{p}] = i\hbar, \qquad \Delta A \, \Delta B \ge \frac{1}{2}\left|\langle[\hat{A},\hat{B}]\rangle\right|$$

正則對易關係係量子化嘅核心，羅伯遜不確定關係由柯西—施瓦茨不等式推出，係態嘅性質而唔係儀器擾動嘅講法。海森堡原始擾動圖像有教學價值，但現代理解係：就算測量完美無擾動，態本身都唔可以同時係唔對易量嘅本徵態。不確定性唔係技術限制，而係代數結構。

The canonical commutation relation is the core of quantisation, and the Robertson uncertainty relation follows from the Cauchy–Schwarz inequality as a property of the state rather than a story about instrumental disturbance. Heisenberg's original disturbance picture has pedagogical value, but the modern understanding is that even with perfect non-disturbing measurement, a state cannot simultaneously be an eigenstate of non-commuting quantities. Uncertainty is algebraic structure, not a technological limitation.

時間演化由薛定諤方程畀出，哈密頓量自伴保證演化么正、概率守恆。繪景之間嘅選擇——薛定諤、海森堡、相互作用——係表象選擇，唔改變預測；識得喺繪景之間翻譯，係榮譽程度嘅基本功，尤其微擾論同含時問題經常要換繪景先好計。

Time evolution is given by the Schrödinger equation, and self-adjointness of the Hamiltonian guarantees unitary evolution and probability conservation. The choice among Schrödinger, Heisenberg and interaction pictures is representational and does not change predictions; translating between pictures is honours-level basic craft, especially since perturbation theory and time-dependent problems often become tractable only after changing picture.

$$i\hbar \frac{d}{dt}|\psi(t)\rangle = \hat{H}|\psi(t)\rangle, \qquad \hat{U}(t) = e^{-i\hat{H}t/\hbar}, \qquad \hat{U}^\dagger \hat{U} = \hat{1}$$

指數入面嘅算符要理解為譜分解後逐本徵值取指數，或者冪級數喺適當定義域收斂。將算符指數當普通數咁拆，例如無條件寫 exp(A+B)=exp(A)exp(B)，喺唔對易情況下係錯誤嘅，要用貝克—坎貝爾—豪斯多夫公式修正。

An operator in an exponent must be understood through spectral decomposition eigenvalue by eigenvalue, or through a power series converging on a suitable domain. Splitting operator exponentials as if they were numbers, for instance writing exp(A+B) as exp(A)exp(B) unconditionally, is wrong when the operators do not commute and requires the Baker–Campbell–Hausdorff correction.

```mermaid
flowchart LR
    A[Choose observable 揀可觀測量] --> B{Self-adjoint? 自伴?}
    B -->|Yes| C[Spectral decomposition 譜分解]
    B -->|No| D[Fix domain or extension 修定義域]
    D --> B
    C --> E[Born probabilities 玻恩概率]
    C --> F[Post-measurement state 測後態]
    E --> G[Check uncertainty bound 檢不確定界]
    F --> G
```

流程圖將「寫低一個算符」同「得到物理預測」之間嘅檢查步驟顯式化。考試推導卡住嗰陣，逐格問自己做到邊步，通常可以定位係定義域、譜定理定概率詮釋出問題。

The flowchart makes explicit the checking steps between writing down an operator and obtaining physical predictions. When an examination derivation stalls, asking which box has been reached usually locates whether the problem lies in domain, spectral theorem or probability interpretation.

## Deep Dive 3：角動量代數、耦合同選擇定則

角動量分量滿足循環對易關係，呢套代數係轉動群 SU(2) 嘅李代數。由代數出發定義總角動量平方同升降算符，證明升降作用每次改變 m 一單位，而範數非負迫使階梯喺上下兩端終止，於是 j 只能係整數或半整數。成個推導唔需要微分方程，顯示對稱性本身已經決定量子數結構。

Angular momentum components satisfy cyclic commutation relations forming the Lie algebra of the rotation group SU(2). Defining total angular momentum squared and ladder operators from the algebra, one proves that ladder action changes m by one unit while non-negativity of norms forces the ladder to terminate at both ends, so j can only be integer or half-integer. The whole derivation needs no differential equation, showing that symmetry alone determines the quantum-number structure.

$$[\hat{J}_i, \hat{J}_j] = i\hbar \epsilon_{ijk}\hat{J}_k, \qquad \hat{J}^2|j,m\rangle = \hbar^2 j(j+1)|j,m\rangle, \qquad \hat{J}_z|j,m\rangle = \hbar m|j,m\rangle$$

$$\hat{J}_{\pm}|j,m\rangle = \hbar\sqrt{j(j+1)-m(m\pm1)}\,|j,m\pm1\rangle$$

升降係數入面嘅根號嚟自範數計算，符號約定要全程一致，否則耦合係數會差符號。軌道角動量係呢套代數嘅一個實現，波函數單值性再將 j 限制為整數；自旋係另一個實現，容許半整數。分清「代數容許」同「實現容許」，係呢章最重要嘅概念分界。

The square root in the ladder coefficient comes from a norm calculation, and phase conventions must stay consistent throughout or coupling coefficients acquire sign errors. Orbital angular momentum is one realisation of this algebra, with single-valuedness of the wave function further restricting j to integers; spin is another realisation allowing half-integers. Separating what the algebra allows from what a realisation allows is the most important conceptual boundary in this chapter.

兩個角動量耦合嗰陣，未耦合基底同耦合基底之間由克萊布希—戈登係數變換，總 j 嘅範圍由三角不等式畀出。耦合唔係記表練習：佢表達嘅係轉動對稱性下不可約表示嘅直和分解，同一結構出現喺原子光譜、核物理同粒子衰變。識得用最高權態同降算符自己推出係數，先算掌握。

When two angular momenta couple, Clebsch–Gordan coefficients transform between uncoupled and coupled bases, with the range of total j given by the triangle inequality. Coupling is not table memorisation: it expresses the decomposition of tensor products into irreducible representations under rotational symmetry, the same structure appearing in atomic spectra, nuclear physics and particle decay. Deriving coefficients oneself from the highest-weight state and lowering operators is the mark of mastery.

```mermaid
graph TD
    A[j1 and j2 uncoupled 未耦合] --> B{Triangle rule 三角規則}
    B --> C[J = j1+j2]
    B --> D[Intermediate J values 中間值]
    B --> E[J = |j1-j2|]
    C --> F[Clebsch-Gordan transform 變換]
    D --> F
    E --> F
    F --> G[Selection rules 選擇定則]
```

選擇定則係對稱性最實用嘅後果：矩陣元非零要求初末態同算符嘅不可約表示包含單位表示，否則積分必為零。電偶極躍遷 Δl=±1 等規則唔使逐次積分，由角動量耦合同宇稱就可以讀出，呢個係榮譽考試期望嘅推理速度。

Selection rules are the most practical consequence of symmetry: a matrix element can be non-zero only when initial state, final state and operator representations contain the identity representation, otherwise the integral must vanish. Rules such as Δl=±1 for electric dipole transitions need not be integrated each time but read off from angular momentum coupling and parity, which is the reasoning speed honours examinations expect.

## Deep Dive 4：微擾入門、簡併同變分界

微擾論將哈密頓量拆成可解部分加小擾動，逐階展開能量同態。一階能量修正係擾動喺未擾態嘅期望值，一階態修正係其他本徵態嘅疊加，係數分母係能量差。分母結構解釋晒成個方法嘅成敗：能級接近嗰陣修正爆大，展開失效，必須改用簡併微擾論先喺簡併子空間對角化。

Perturbation theory splits the Hamiltonian into a solvable part plus a small perturbation and expands energies and states order by order. The first-order energy correction is the expectation value of the perturbation in the unperturbed state, while the first-order state correction superposes other eigenstates with energy differences in denominators. The denominator structure explains the method's success and failure: near-degenerate levels make corrections blow up and the expansion fail, requiring degenerate perturbation theory that diagonalises within the degenerate subspace first.

$$E_n^{(1)} = \langle n^{(0)}|\hat{V}|n^{(0)}\rangle, \qquad |n^{(1)}\rangle = \sum_{m\ne n} \frac{\langle m^{(0)}|\hat{V}|n^{(0)}\rangle}{E_n^{(0)}-E_m^{(0)}}|m^{(0)}\rangle$$

用之前要檢查三件事：擾動矩陣元係咪真係細過能級間距、簡併有無處理、修正階數同所需精度配唔配。斯塔克效應、塞曼效應同精細結構都係呢套方法嘅經典應用，但每個應用嘅小參數都唔同，唔可以將一個問題嘅合理性搬去另一個問題。

Before use, check three things: whether perturbation matrix elements are truly small against level spacings, whether degeneracy has been handled, and whether the order computed matches the precision required. The Stark effect, Zeeman effect and fine structure are classic applications, but each has a different small parameter, and justification cannot be transferred from one problem to another.

變分法同微擾論互補：佢唔需要小參數，只需要聰明嘅試探態，代價係只畀基態能量上界同近似波函數，唔畀系統誤差階數。氦原子基態估計係標準範例，有效核電荷參數化屏蔽效應。兩種方法一齊用嗰陣，要講明邊個結果係界、邊個係展開近似，唔好混淆證據等級。

The variational method complements perturbation theory: it needs no small parameter, only a clever trial state, at the cost of giving just an upper bound on ground-state energy and an approximate wave function without systematic error orders. The helium ground state is the standard example, with an effective nuclear charge parametrising screening. When both methods are used together, state which result is a bound and which is an expansion approximation, without confusing levels of evidence.

$$E_0 \le \frac{\langle\psi_{\mathrm{trial}}|\hat{H}|\psi_{\mathrm{trial}}\rangle}{\langle\psi_{\mathrm{trial}}|\psi_{\mathrm{trial}}\rangle}$$

```mermaid
flowchart TD
    A[Unsolvable Hamiltonian 無解析解] --> B{Small parameter? 有小參數?}
    B -->|Yes| C{Degenerate? 簡併?}
    C -->|No| D[Non-degenerate perturbation 非簡併微擾]
    C -->|Yes| E[Diagonalise subspace first 先對角化子空間]
    B -->|No| F[Variational trial state 變分試探態]
    F --> G[Upper bound only 只有上界]
    D --> H[Check correction size 檢修正大小]
    E --> H
    H -->|Too large| F
```

決策圖嘅重點係失效路徑：微擾修正太大唔係計錯，而係方法唔適用嘅訊號，應該轉方法或者重新拆分哈密頓量。榮譽答案會主動報告呢個檢查，而唔係交出一個明知唔可信嘅數字。

The point of the decision diagram is the failure path: an oversized perturbative correction is not a calculational mistake but a signal that the method does not apply, so one should change method or re-split the Hamiltonian. An honours answer reports this check proactively rather than handing in a number known to be untrustworthy.

## Deep Dive 5：糾纏、貝爾不等式同退相干

複合系統態空間係張量積，乘積態只係其中一小部分。單態係最乾淨嘅例子：總自旋零、每個粒子單獨睇完全無極化、但聯合測量關聯最強。約化密度算符由偏跡得到，佢嘅混合程度量度糾纏，局域期望值全部由佢決定，呢點保證無訊號傳播。

The state space of a composite system is a tensor product of which product states form only a small part. The singlet is the cleanest example: total spin zero, each particle separately completely unpolarised, yet joint measurement correlations maximal. The reduced density operator comes from partial trace; its mixedness measures entanglement and it determines all local expectation values, which guarantees no signalling.

$$|\Psi^-\rangle = \frac{1}{\sqrt{2}}\left(|\uparrow\downarrow\rangle - |\downarrow\uparrow\rangle\right), \qquad \hat{\rho}_A = \mathrm{Tr}_B\left(|\Psi^-\rangle\langle\Psi^-|\right) = \frac{\hat{1}}{2}$$

Einstein、Podolsky 同 Rosen (1935) 用糾纏論證量子力學唔完備，Bell (1964) 將爭論變成可檢驗不等式：局域隱變量理論嘅關聯有上界，量子力學預測可以超過。實驗違例排除嘅係局域性、實在性同測量獨立性嘅合取，唔係單獨任何一項，呢個邏輯結構必須講準確。

Einstein, Podolsky and Rosen (1935) used entanglement to argue that quantum mechanics is incomplete, and Bell (1964) turned the dispute into a testable inequality: local hidden-variable theories bound correlations while quantum mechanics can exceed the bound. Experimental violation excludes the conjunction of locality, realism and measurement independence, not any single item alone, and this logical structure must be stated accurately.

退相干解釋宏觀疊加點解唔見干涉：環境自由度同系統糾纏之後，約化態嘅非對角元受抑，優選基底由相互作用哈密頓量決定。佢唔解釋單一結果點揀出嚟，所以係測量問題嘅一部分而唔係全部答案。將退相干講成「環境測量咗所以塌縮」係過度簡化，要避免。

Decoherence explains why macroscopic superpositions show no interference: after environmental degrees of freedom entangle with the system, off-diagonal elements of the reduced state are suppressed, with the preferred basis set by the interaction Hamiltonian. It does not explain how a single outcome is selected, so it is part of the measurement problem rather than the whole answer. Describing decoherence as the environment measuring and therefore collapsing the state is an oversimplification to avoid.

```mermaid
graph LR
    A[EPR argument 1935] --> B[Bell inequality 1964]
    B --> C[CHSH form CHSH 形式]
    C --> D[Loophole-free tests 無漏洞實驗]
    D --> E[Local realism excluded 排除局域實在論]
    E --> F[No signalling preserved 保持無訊號]
    A --> G[Entanglement as resource 糾纏作為資源]
    G --> H[Teleportation and cryptography 隱形傳態同密碼學]
```

歷史鏈顯示糾纏由哲學疑難變成資源：同一結構既限制局域實在論，又支撐量子隱形傳態同密碼學。榮譽課程要求兩邊都識——基礎詮釋同資訊應用唔係兩個科目，而係同一形式主義嘅兩面。

The historical chain shows entanglement turning from philosophical puzzle into resource: the same structure both constrains local realism and supports quantum teleportation and cryptography. An honours course requires both sides, since foundational interpretation and information applications are two faces of one formalism, not two subjects.

## 十個編號詳解 Ten Numbered Solutions

### 詳解 1：相對相位點樣改變概率

設態係兩個正交歸一態嘅等幅疊加，相對相位為 φ，測量喺對稱基底嘅概率由干涉項決定。整體相位乘上成個態嗰陣，內積模平方唔變；相對相位改變嗰陣，干涉項 cos φ 令概率喺零同一之間擺動。呢個計算係射線心智模型嘅直接驗證。

Let the state be an equal superposition of two orthonormal states with relative phase φ, so measurement probabilities in the symmetric basis are governed by the interference term. Multiplying the whole state by a global phase leaves squared inner products unchanged, while changing the relative phase makes the interference term cos φ swing probabilities between zero and one. This calculation directly verifies the ray mental model.

$$|\psi\rangle = \frac{|0\rangle + e^{i\varphi}|1\rangle}{\sqrt{2}}, \qquad P(+) = \left|\frac{1+e^{i\varphi}}{2}\right|^2 = \frac{1+\cos\varphi}{2}$$

當 φ=0 概率為一，φ=π 概率為零，φ=π/2 概率為二分之一。注意概率公式入面無整體相位嘅位置，呢個唔係近似而係玻恩定則嘅代數後果。任何聲稱測到整體相位嘅實驗，實際上量到嘅一定係同參考態嘅相對相位。

At φ=0 the probability is one, at φ=π it is zero, and at φ=π/2 it is one half. There is no place for a global phase in the probability formula, which is an algebraic consequence of the Born rule rather than an approximation. Any experiment claiming to measure a global phase is in fact measuring a relative phase against a reference state.

### 詳解 2：密度算符純度判別

比較純疊加態同等權混合態：兩者喺計算基底嘅對角概率一樣，都係各二分之一，但非對角元唔同。純態密度矩陣有相干項，跡平方等於一；混合態無相干項，跡平方等於二分之一。喺共軛基底測量可以分辨兩者，證明對角概率唔足以描述量子態。

Compare a pure superposition with an equal-weight mixture: both give diagonal probabilities of one half each in the computational basis, but their off-diagonal elements differ. The pure-state density matrix has coherence terms and squared trace one; the mixture has no coherence terms and squared trace one half. Measurement in a conjugate basis distinguishes them, proving diagonal probabilities do not suffice to describe a quantum state.

$$\hat{\rho}_{\mathrm{pure}} = \frac{1}{2}\begin{pmatrix}1&1\\1&1\end{pmatrix}, \qquad \hat{\rho}_{\mathrm{mix}} = \frac{1}{2}\begin{pmatrix}1&0\\0&1\end{pmatrix}, \qquad \mathrm{Tr}\hat{\rho}_{\mathrm{pure}}^2 = 1, \;\; \mathrm{Tr}\hat{\rho}_{\mathrm{mix}}^2 = \frac{1}{2}$$

呢個例子亦顯示「概率各半」有兩種完全唔同嘅物理來源：相干疊加同經典無知。混淆兩者會令干涉預測完全錯誤，係量子資訊同量子光學入面最基本嘅分辨能力。

This example also shows that fifty-fifty probabilities have two entirely different physical origins: coherent superposition and classical ignorance. Confusing them makes interference predictions completely wrong, and distinguishing them is the most basic competence in quantum information and quantum optics.

### 詳解 3：不確定關係飽和態

高斯波包飽和位置—動量不確定關係，位置寬度 σ 愈細，動量寬度 ħ/(2σ) 愈大，乘積固定喺下界。計算要用傅里葉變換或者升降算符代數，兩條路都顯示下界嚟自對易關係而唔係測量擾動。飽和態嘅存在證明個界係緊嘅，唔可以再改進。

A Gaussian wave packet saturates the position–momentum uncertainty relation: the smaller the position width σ, the larger the momentum width ħ/(2σ), with the product fixed at the lower bound. The calculation uses Fourier transformation or ladder-operator algebra, and both routes show the bound comes from the commutation relation rather than measurement disturbance. Existence of a saturating state proves the bound is tight and cannot be improved.

$$\psi(x) = (2\pi\sigma^2)^{-1/4} e^{-x^2/(4\sigma^2)}, \qquad \Delta x = \sigma, \qquad \Delta p = \frac{\hbar}{2\sigma}, \qquad \Delta x\,\Delta p = \frac{\hbar}{2}$$

代入數量級：σ=0.1 nm 嗰陣 Δp 約 5.3×10⁻²⁵ kg·m/s，對電子嚟講動能尺度約 0.95 eV，同原子結合能同量級。呢個估計解釋點解電子唔會塌入原子核：局域化嘅動能代價隨寬度收縮而上升，同庫侖吸引平衡出原子大小。

Inserting orders of magnitude, σ=0.1 nm gives Δp about 5.3×10⁻²⁵ kg·m/s, an electron kinetic-energy scale near 0.95 eV, comparable to atomic binding energies. This estimate explains why electrons do not collapse into nuclei: the kinetic cost of localisation rises as width shrinks and balances Coulomb attraction at atomic size.

### 詳解 4：角動量階梯終止推導

由升降算符範數非負出發，m 有上界同下界，兩端相差整數步，於是 2j 係整數。推導關鍵係 J₋J₊ 同 J₊J₋ 用 J²、Jz 表達，再代入本徵值。成個論證無用任何微分方程，純粹係代數加正定性，係對稱性決定量子數嘅典範。

Starting from non-negativity of ladder-operator norms, m has upper and lower bounds differing by an integer number of steps, so 2j is an integer. The key is expressing J₋J₊ and J₊J₋ through J² and Jz and substituting eigenvalues. The argument uses no differential equation at all, purely algebra plus positivity, and is the paradigm of symmetry determining quantum numbers.

$$\|\hat{J}_+|j,m\rangle\|^2 = \hbar^2\left[j(j+1)-m(m+1)\right] \ge 0, \qquad \|\hat{J}_-|j,m\rangle\|^2 = \hbar^2\left[j(j+1)-m(m-1)\right] \ge 0$$

上界 m=j、下界 m=−j，步數 2j 必須係整數，所以 j 為整數或半整數。軌道實現再加單值性條件排除半整數，自旋實現無呢個條件所以容許二分之一。答案要分開寫代數結論同實現條件，先至完整。

The upper bound is m=j and the lower m=−j, and the number of steps 2j must be an integer, so j is integer or half-integer. The orbital realisation adds single-valuedness excluding half-integers, while the spin realisation has no such condition and allows one half. A complete answer separates the algebraic conclusion from realisation conditions.

### 詳解 5：兩個自旋二分之一耦合

兩個自旋二分之一耦合出三重態 j=1 同單態 j=0。由最高權態 |↑↑⟩ 出發用總降算符，得到三重態中間成員；同佢正交嘅組合就係單態。符號約定要跟克萊布希—戈登標準，否則單態符號會反轉，雖然物理關聯唔變，但同其他公式對照嗰陣會出錯。

Two spin-one-half particles couple into a triplet with j=1 and a singlet with j=0. Starting from the highest-weight state |↑↑⟩ and applying the total lowering operator gives the middle triplet member; the orthogonal combination is the singlet. Phase conventions must follow the Clebsch–Gordan standard or the singlet sign flips; physical correlations are unchanged, but comparison with other formulas then goes wrong.

$$|1,0\rangle = \frac{|\uparrow\downarrow\rangle + |\downarrow\uparrow\rangle}{\sqrt{2}}, \qquad |0,0\rangle = \frac{|\uparrow\downarrow\rangle - |\downarrow\uparrow\rangle}{\sqrt{2}}$$

三重態喺交換下對稱、單態反對稱，呢點同全同粒子統計直接相連：費米子總波函數反對稱，空間部分對稱嗰陣自旋必須係單態。耦合計算因此唔係孤立技巧，而係連接角動量、對稱性同統計嘅橋。

The triplet is symmetric under exchange and the singlet antisymmetric, directly connecting to identical-particle statistics: the total fermion wave function is antisymmetric, so symmetric spatial parts require a spin singlet. Coupling calculations are therefore not isolated technique but a bridge joining angular momentum, symmetry and statistics.

### 詳解 6：一階微擾能量修正估計

無限深勢阱加小線性擾動嗰陣，基態一階修正係擾動期望值，對稱性令奇函數部分積分為零，只剩常數偏移。計算之前先用對稱性篩走零項，係榮譽程度嘅習慣：唔好盲目積分。修正大小要同能級間距比較，先判斷展開可唔可信。

For an infinite well with a small linear perturbation, the ground-state first-order correction is the perturbation expectation value, and symmetry makes the odd part integrate to zero, leaving only a constant shift. Screening out zero terms by symmetry before calculating is an honours-level habit: do not integrate blindly. The correction size must be compared with level spacing before judging whether the expansion is trustworthy.

$$E_1^{(1)} = \int_0^L |\psi_1(x)|^2 \epsilon\left(x-\frac{L}{2}\right)dx = 0, \qquad E_1^{(0)} = \frac{\pi^2\hbar^2}{2mL^2}$$

一階修正為零唔代表無效應，二階修正經其他能級混合畀出負移位。呢個例子教訓係：微擾階數要睇對稱性，奇擾動對定宇稱態嘅一階對角元必為零，效應推遲到二階出現。

A vanishing first-order correction does not mean no effect; the second-order correction through mixing with other levels gives a negative shift. The lesson is that perturbative order depends on symmetry: an odd perturbation has zero first-order diagonal element for definite-parity states, and the effect is deferred to second order.

### 詳解 7：簡併微擾點解要先對角化

簡併子空間入面非簡併公式分母為零，正確做法係喺子空間內對角化擾動矩陣，本徵值就係一階修正、本徵向量就係正確零階組合。氫原子斯塔克效應 n=2 簡併子空間係經典例子，擾動混合 2s 同 2p，畀出線性移位。唔先對角化就套公式，得到嘅唔係近似而係無意義。

Inside a degenerate subspace the non-degenerate formula has zero denominators; the correct procedure diagonalises the perturbation matrix within the subspace, whose eigenvalues are first-order corrections and eigenvectors the correct zeroth-order combinations. The hydrogen Stark effect in the n=2 degenerate subspace is the classic example, where the perturbation mixes 2s and 2p to give linear shifts. Applying the formula without diagonalising first yields not an approximation but nonsense.

$$\det\left(V_{ab} - E^{(1)}\delta_{ab}\right) = 0, \qquad a,b \in \text{degenerate subspace}$$

物理圖像係：簡併態之間混合唔需要能量代價，所以任意小擾動都造成有限混合，正確基底由擾動本身揀出。呢點解釋點解簡併微擾嘅零階態唔可以任意揀，而非簡併情況可以。

The physical picture is that mixing within degenerate states costs no energy, so an arbitrarily small perturbation causes finite mixing and the correct basis is selected by the perturbation itself. This explains why zeroth-order states cannot be chosen arbitrarily in the degenerate case while they can in the non-degenerate case.

### 詳解 8：變分法估計基態能量

用高斯試探函數估計一維諧振子基態，調寬度參數令期望值最小，得到嘅上界高過真值定等於真值，視乎試探函數族包唔包含真基態。指數族唔包含高斯真解，所以界會嚴格高過 ħω/2；高斯族包含真解，所以界取等號。呢個對照顯示變分質素完全由試探族決定。

Estimating the one-dimensional harmonic oscillator ground state with a Gaussian trial function and minimising over its width parameter gives an upper bound above or equal to the true value depending on whether the trial family contains the true ground state. An exponential family excludes the Gaussian exact solution, so its bound would lie strictly above ħω/2; the Gaussian family contains it, so equality holds. The contrast shows variational quality is entirely determined by the trial family.

$$E(\alpha) = \frac{\hbar^2\alpha^2}{2m} + \frac{m\omega^2}{8\alpha^2}, \qquad \frac{dE}{d\alpha}=0 \;\Rightarrow\; E_{\min} = \frac{\hbar\omega}{2}$$

上式其實係高斯試探嘅結果，取等號正因為試探族命中真解。寫答案嗰陣要報告三樣嘢：試探族、最小化參數、上界同已知真值嘅差距；缺咗任何一樣，讀者都無法判斷近似質素。

The expression above is in fact the Gaussian trial result, with equality precisely because the family hits the exact solution. Answers should report three things: the trial family, the minimising parameter, and the gap between the bound and any known exact value; missing any one leaves readers unable to judge approximation quality.

### 詳解 9：單態約化態同無訊號

對單態作偏跡得到最大混合態，二分之一單位矩陣，局域測量任何方向都係各半概率。遠處測量選擇唔改變呢個約化態，所以無訊號可以傳播；但聯合概率違反貝爾界，顯示關聯唔可以由局域隱變量解釋。兩個結論同時成立，係糾纏最微妙之處。

Partially tracing the singlet gives the maximally mixed state, one half of the identity, so local measurement in any direction gives fifty-fifty probabilities. Distant measurement choices do not change this reduced state, so no signal can propagate; yet joint probabilities violate Bell bounds, showing correlations cannot be explained by local hidden variables. Both conclusions holding simultaneously is the subtlest feature of entanglement.

$$\hat{\rho}_A = \frac{\hat{1}}{2}, \qquad P_A(+) = \mathrm{Tr}\left(\hat{\rho}_A \frac{\hat{1}+\mathbf{a}\cdot\hat{\boldsymbol{\sigma}}}{2}\right) = \frac{1}{2}, \qquad S_{\mathrm{CHSH}} = 2\sqrt{2} > 2$$

CHSH 值 2√2 係量子力學容許嘅最大值，稱為齊勒爾松界，高過局域隱變量界 2、低過代數最大值 4。呢個中間位置顯示量子關聯強過古典但受不確定關係約束，唔係任意非局域。

The CHSH value 2√2 is the maximum allowed by quantum mechanics, called the Tsirelson bound, above the local hidden-variable bound of 2 and below the algebraic maximum of 4. This intermediate position shows quantum correlations exceed classical ones but are constrained by uncertainty relations, not arbitrarily nonlocal.

### 詳解 10：選擇定則唔使積分嘅推理

電偶極算符係矢量算符、宇稱奇，矩陣元非零要求末態角動量同初態耦合包含矢量表示，而且宇稱翻轉。由此讀出 Δl=±1、Δm=0,±1，唔使逐個球諧積分。推理鏈係對稱性到表示論再到耦合規則，係榮譽課程期望嘅標準路線。

The electric dipole operator is a vector operator of odd parity, so a non-vanishing matrix element requires the final angular momentum coupled with the initial to contain the vector representation and parity to flip. From this one reads off Δl=±1 and Δm=0,±1 without evaluating spherical-harmonic integrals one by one. The reasoning chain runs from symmetry through representation theory to coupling rules, the standard route honours courses expect.

$$\langle l'm'|\hat{r}_q|lm\rangle \ne 0 \;\Rightarrow\; |l-1| \le l' \le l+1, \quad l'+l \;\text{odd}, \quad m' = m+q$$

三角條件容許 l'=l，但宇稱條件排除佢，最後剩 Δl=±1。呢個兩步篩選係典型榮譽題陷阱：只用角動量耦合會漏宇稱，只用宇稱會漏三角範圍，兩者都要先後用齊。

The triangle condition allows l'=l, but parity excludes it, leaving Δl=±1. This two-step screening is a typical honours trap: angular momentum coupling alone misses parity, parity alone misses the triangle range, and both must be applied in sequence.

```mermaid
journey
    title Honours QM study route 榮譽量子學習路線
    section Formalism 形式主義
      States and density operators: 5: Student
      Operators and uncertainty: 4: Student
    section Symmetry 對稱性
      Angular momentum algebra: 4: Student
      Coupling and selection rules: 3: Student
    section Approximation 近似
      Perturbation checks: 4: Student
      Variational bounds: 5: Student
    section Entanglement 糾纏
      Bell bounds: 3: Student
      Decoherence limits: 3: Student
```

學習路線圖將難度自評放喺每站，提醒讀者耦合、貝爾界同退相干係最易自以為識嘅三站。自評分數低嘅站應該用詳解重做推導，而唔係重讀筆記，因為推導失敗先暴露真正缺口。

The study-route diagram places difficulty self-ratings at each station, warning that coupling, Bell bounds and decoherence are the three stations most easily mistaken for understood. Low-rated stations should be redone through worked derivations rather than rereading notes, because failed derivation exposes the real gap.

## 深度總結 Deep Summary

成科嘅主線可以壓縮成一句：態住喺希爾伯特空間、可觀測量係自伴算符、對稱性畀量子數、近似要有誤差控制、複合系統容許糾纏。五句入面每一句都對應一個心智模型、一個深挖同至少一條詳解，溫習嗰陣沿呢條線逐句驗證自己講唔講得出推導。

The main line of the subject compresses into one sentence: states live in Hilbert space, observables are self-adjoint operators, symmetry gives quantum numbers, approximation needs error control, and composite systems allow entanglement. Each clause corresponds to one mental model, one deep dive and at least one worked solution, and revision should verify clause by clause whether the derivation can be produced.

跨列副修讀者最需要嘅唔係更多題目，而係將形式主義同自己主修領域連接：化學讀者連分子軌道同光譜選擇定則，工程讀者連量子器件同噪聲，數學讀者連譜理論同表示論。連接點揀得準，榮譽量子力學就由考試科目變成研究工具。

Cross-listed minor students need not more problems but connections between formalism and their major field: chemistry students to molecular orbitals and spectroscopic selection rules, engineering students to quantum devices and noise, mathematics students to spectral theory and representation theory. With well-chosen connection points, honours quantum mechanics turns from an examination subject into a research tool.

最後提醒三個高頻錯誤：將整體相位當可測量、將退相干當測量問題全解、將變分上界方向講反。呢三個錯誤都唔係計算失誤而係概念邊界失守，檢查答案嗰陣應該優先排查，先至查代數細節。

Finally, three high-frequency errors deserve warning: treating global phase as measurable, treating decoherence as the full solution to the measurement problem, and reversing the variational bound direction. None is a calculational slip; all are failures of conceptual boundaries, and answer checking should hunt them before algebraic details.

## References

- Bell, J. S. (1964). On the Einstein Podolsky Rosen paradox. *Physics Physique Fizika*, 1(3), 195–200.
- Dirac, P. A. M. (1930). *The Principles of Quantum Mechanics*. Oxford University Press.
- Einstein, A., Podolsky, B., & Rosen, N. (1935). Can quantum-mechanical description of physical reality be considered complete? *Physical Review*, 47(10), 777–780.
- Griffiths, D. J., & Schroeter, D. F. (2018). *Introduction to Quantum Mechanics* (3rd ed.). Cambridge University Press.
- Sakurai, J. J., & Napolitano, J. (2020). *Modern Quantum Mechanics* (3rd ed.). Cambridge University Press.
- Schrödinger, E. (1935). Discussion of probability relations between separated systems. *Mathematical Proceedings of the Cambridge Philosophical Society*, 31(4), 555–563.
- von Neumann, J. (1932). *Mathematische Grundlagen der Quantenmechanik*. Springer.
