# PHYS 3037 — Honors Quantum Mechanics I 榮譽量子力學（一）

> HKUST BSc Physics elective · Phase 1 BSc Elective · 進階形式化處理 · Bilingual 深度自學檔案 · 中英對照
> 前置 Prerequisite：PHYS 3036 或等同的初等量子力學、線性代數、複變函數與微分方程。

## 導論 Introduction

榮譽量子力學在數學基礎上重建這門學科：希爾伯特空間、自伴算符、密度矩陣、張量積、路徑積分與對稱群。von Neumann (1932) 給出嚴格形式化，Dirac (1930) 的 bra-ket 符號使之可計算，Bell (1964) 證明糾纏有可實驗檢驗的非古典後果，而 Aspect (1982) 等人的實驗確認了這種後果。形式化的回報，是精確分辨甚麼是假設、甚麼是推論、古典直覺在哪裏失效。

Honors quantum mechanics rebuilds the subject on its mathematical foundations: Hilbert spaces, self-adjoint operators, density matrices, tensor products, path integrals, and symmetry groups. Von Neumann (1932) supplied the rigorous formulation, the bra-ket notation of Dirac (1930) made it calculable, Bell (1964) showed that entanglement has experimentally testable non-classical consequences, and the experiments of Aspect (1982) and collaborators confirmed those consequences. The payoff of formalism is precision about what is assumed, what is derived, and where classical intuition fails.

本檔案五個深入主題——希爾伯特空間、密度矩陣、糾纏、路徑積分、對稱性——構成現代量子物理的通用語言，量子資訊、凝聚態物理與量子場論都建立在其上。學習方法以推導為主：每條定理親手證明一次，每個抽象概念配一個二能級系統的具體計算，因為量子比特是檢驗理解的最小實驗室，也是把抽象線性代數變成物理判斷的最快途徑。

The five deep themes of this file — Hilbert space, density matrices, entanglement, path integrals, and symmetry — form the common language of modern quantum physics, on which quantum information, condensed matter physics, and quantum field theory are all built. The study method is derivation first: prove each theorem by hand once, and pair every abstract concept with a concrete two-level calculation, because the qubit is the smallest laboratory for testing understanding and the fastest route from abstract linear algebra to physical judgement.

初等課程通常先給薛定諤方程，再把其他表述當作補充；榮譽課程的次序恰好相反，先問態空間是甚麼、可觀測量是甚麼、複合系統如何組成，然後才發現薛定諤、海森堡與路徑積分只是同一結構的不同座標。這種倒置起初令人不適，卻能解釋為何自旋、糾纏與退相干不是附加現象，而是形式結構的必然結果。

An elementary course usually begins with the Schrödinger equation and treats other formulations as supplements; an honors course reverses the order, asking first what the state space is, what an observable is, and how composite systems are assembled, and only then discovering that the Schrödinger, Heisenberg, and path-integral pictures are different coordinates on one structure. The inversion feels uncomfortable at first, yet it explains why spin, entanglement, and decoherence are not add-on phenomena but necessary consequences of the formal structure.

## 雙語關鍵概念表 Bilingual Key Concepts Table

| English | 中文 | Meaning / 意義 |
|---|---|---|
| Hilbert space | 希爾伯特空間 | 完備的複內積空間，態向量所在之處 |
| State vector | 態向量 | 單位範數向量，差一個整體相位等價 |
| Bra-ket notation | 狄拉克符號 | $\langle\phi\|\psi\rangle$ 表示內積的緊湊寫法 |
| Observable | 可觀測量 | 自伴算符，實本徵值為可能測量結果 |
| Self-adjoint operator | 自伴算符 | 定義域與伴隨定義域相同的對稱算符 |
| Spectral theorem | 譜定理 | 自伴算符可由本徵投影分解 |
| Born rule | 玻恩規則 | 結果概率等於振幅模平方 |
| Commutator | 對易子 | $[A,B]=AB-BA$，量度不可同時確定 |
| Uncertainty relation | 不確定性關係 | 兩可觀測量標準差乘積的下界 |
| Density matrix | 密度矩陣 | 描述純態與混合態的半正定算符 $\rho$ |
| Pure state | 純態 | $\mathrm{Tr}\rho^2=1$，可寫成單一態向量 |
| Mixed state | 混合態 | 統計混合，$\mathrm{Tr}\rho^2<1$ |
| Bloch sphere | 布洛赫球 | 量子比特態的幾何表示，半徑不超過一 |
| Purity | 純度 | $\mathrm{Tr}\rho^2$，量度態有多接近純態 |
| von Neumann entropy | 馮諾依曼熵 | $S=-\mathrm{Tr}(\rho\log\rho)$ |
| Tensor product | 張量積 | 複合系統態空間，維度相乘 |
| Entanglement | 糾纏 | 不可寫成乘積態的複合系統純態 |
| Schmidt decomposition | 施密特分解 | 兩體純態的典範對角分解 |
| Partial trace | 部分跡 | 對子系統求跡得到約化密度矩陣 |
| Reduced density matrix | 約化密度矩陣 | 給出子系統全部局域預測的算符 |
| Decoherence | 退相干 | 與環境糾纏使相干項衰減 |
| Pointer basis | 指針基底 | 在環境監測下穩定的基底 |
| Bell inequality | 貝爾不等式 | 局域實在論對關聯的上限 |
| CHSH inequality | CHSH 不等式 | 四個關聯函數組合的局域上限為二 |
| Contextuality | 情境性 | 結果不能獨立於測量情境預先賦值 |
| Path integral | 路徑積分 | 對所有歷史的振幅 $e^{iS/\hbar}$ 求和 |
| Propagator | 傳播子 | 態隨時間演化的核函數 |
| Stationary phase | 駐相近似 | 相位變化緩慢處主導積分 |
| Unitary representation | 么正表示 | 對稱群在希爾伯特空間上的作用 |
| Spinor | 旋量 | 旋轉 $4\pi$ 才完全復原的態 |
| Casimir operator | 卡西米爾算符 | 與所有生成元對易的不變量 |
| Selection rule | 選擇定則 | 對稱性禁止或允許的躍遷規則 |

## 五個核心心智模型 Five Core Mental Models

### 心智模型一：態是向量，測量是投影 States Are Vectors, Measurement Is Projection

系統的全部資訊編碼在希爾伯特空間的單位向量之中，整體相位不具物理意義；可觀測量是自伴算符，測量結果只能是其本徵值，概率由玻恩規則給出。疊加不是「不知道處於哪個本徵態」，而是振幅先相加再平方，交叉項產生干涉，這是量子概率與經典概率的根本分別，也是雙縫實驗一切奇異性的來源。

All information about a system is encoded in a unit vector in Hilbert space, with the overall phase carrying no physical meaning; an observable is a self-adjoint operator, measurement outcomes can only be its eigenvalues, and probabilities are given by the Born rule. Superposition is not ignorance about which eigenstate the system occupies: amplitudes add first and are squared afterwards, and the cross terms produce interference, which is the fundamental difference between quantum and classical probability and the source of every strangeness in the double-slit experiment.

把測量想成投影有助於計算，卻要小心：投影假設是公設的一部分，不是么正演化的推論。榮譽課程要求分清三層——態空間的幾何、演化的么正性、測量的概率規則——因為許多詮釋爭論正是把三層混為一談。先分清層次，再討論哲學，順序不可倒置。

Picturing measurement as projection helps calculation, but care is needed: the projection postulate is part of the axioms, not a consequence of unitary evolution. An honors course insists on separating three layers — the geometry of the state space, the unitarity of evolution, and the probability rule for measurement — because many interpretational disputes arise precisely from conflating them. Separate the layers first and discuss philosophy second; the order must not be reversed.

### 心智模型二：密度矩陣統一純態與混合態 Density Matrices Unify Pure and Mixed States

密度矩陣 $\rho$ 同時編碼量子疊加與統計無知：對角元是某基底下的概率，非對角元是相干性。子系統的態一般是混合的，即使整體是純態，這正是糾纏的數學表述；退相干則是非對角元在環境作用下衰減。只用態向量描述世界，會在第一次遇到子系統或熱態時失效，密度矩陣因此不是選修技巧而是必需語言。

The density matrix $\rho$ encodes quantum superposition and statistical ignorance at once: diagonal elements are probabilities in a chosen basis and off-diagonal elements are coherences. A subsystem is generally in a mixed state even when the whole is pure, which is exactly the mathematical expression of entanglement, while decoherence is the decay of off-diagonal elements under environmental interaction. Describing the world with state vectors alone fails at the first encounter with a subsystem or a thermal state, so the density matrix is necessary language rather than an optional technique.

判斷一個混合態的來源要問：它是製備程序的統計混合，還是糾纏整體的約化態？兩者在局域預測上可以完全相同，在全域關聯上卻截然不同。這個分別提醒我們，密度矩陣給出的是可得預測的完備清單，而不是對「真實製備歷史」的唯一敘述。

To judge the origin of a mixed state, ask whether it is a statistical mixture from a preparation procedure or the reduced state of an entangled whole. The two can agree completely on local predictions while differing sharply in global correlations. This distinction reminds us that a density matrix gives a complete list of available predictions, not a unique story about the real preparation history.

### 心智模型三：糾纏是資源 Entanglement Is a Resource

糾纏不可由局域操作加經典通訊創造，卻可以被消耗來完成隱形傳態、超密編碼與某些計算任務。Schmidt 係數的譜量化糾纏量，糾纏熵是其標準量度。把糾纏看作資源而非怪象，是現代量子資訊的視角轉換：問題由「它為何如此詭異」變成「它能做甚麼、消耗多少、如何蒸餾與保護」。

Entanglement cannot be created by local operations and classical communication, yet it can be consumed to perform teleportation, superdense coding, and certain computational tasks. The spectrum of Schmidt coefficients quantifies how much entanglement is present, with entanglement entropy as its standard measure. Viewing entanglement as a resource rather than a curiosity is the modern quantum-information shift of perspective: the question changes from why it is so strange to what it can do, how much is consumed, and how it can be distilled and protected.

資源觀點也給出嚴格的記帳規則：局域么正不改變 Schmidt 譜，測量加通訊只能平均地減少糾纏。這些單調性定理使「糾纏量」像能量一樣可以比較與守恆討論，而不是模糊的形容詞。榮譽課程的張量積與部分跡，正是這套記帳的數學基礎。

The resource viewpoint also yields strict accounting rules: local unitaries do not change the Schmidt spectrum, and measurement with communication can only decrease entanglement on average. Such monotonicity theorems let entanglement be compared and discussed almost like energy, rather than serving as a vague adjective. The tensor products and partial traces of this course are precisely the mathematical basis of that accounting.

### 心智模型四：振幅對歷史求和 Amplitudes Sum over Histories

Feynman (1948) 的路徑積分把傳播子寫成對所有路徑的 $e^{iS/\hbar}$ 求和。經典軌道是相位駐定的路徑，鄰近路徑相位相近而相長，其餘路徑快速振盪而相消，最小作用量原理因此成為量子干涉的極限情形。這個表述自然推廣到量子場論與統計力學，是三種表述中擴展性最強的一種。

The path integral of Feynman (1948) writes the propagator as a sum of $e^{iS/\hbar}$ over all paths. The classical trajectory is where the phase is stationary, so neighbouring paths add constructively while distant paths oscillate rapidly and cancel, and the principle of least action emerges as a limiting case of quantum interference. This formulation generalises naturally to quantum field theory and statistical mechanics, making it the most extensible of the three pictures.

歷史求和的圖像也要小心使用：路徑積分不是說粒子真的同時走遍所有路徑，而是振幅的計算規則。把計算規則誤讀成本體論敘述，是許多科普誤解的源頭；但作為計算工具，它在微擾、半經典與拓撲問題上無可替代。

The sum-over-histories picture also needs careful handling: the path integral does not say that a particle literally travels all paths at once, but gives a rule for computing amplitudes. Misreading a calculational rule as an ontological story is the source of much popular confusion; as a computational tool, however, it is irreplaceable for perturbative, semiclassical, and topological problems.

### 心智模型五：對稱性組織物理 Symmetry Organises Physics

Wigner (1931) 定理保證保持躍遷概率的對稱變換由么正或反么正算符表示；守恆量、選擇定則與粒子分類都來自群表示論。旋轉群的雙覆蓋 SU(2) 解釋自旋二分之一，SU(3) 味對稱性曾組織強子譜。問「這系統的對稱群是甚麼」，往往先於問動力學細節，因為對稱性先決定哪些態可以存在、哪些躍遷被禁止。

The theorem of Wigner (1931) guarantees that symmetry transformations preserving transition probabilities are represented by unitary or anti-unitary operators; conservation laws, selection rules, and particle classification all follow from group representation theory. The double cover SU(2) of the rotation group explains spin one-half, and SU(3) flavour symmetry once organised the hadron spectrum. Asking what symmetry group a system has often comes before asking about dynamical details, because symmetry first decides which states can exist and which transitions are forbidden.

對稱性思維的紀律在於先找不變量與不可約表示，再寫哈密頓量。若哈密頓量尊重某對稱性，其本徵態必可按該群的表示標記，簡併往往是表示維度的影子。許多看似意外的簡併與禁戒，追根究柢都是未被認出的對稱性在說話。

The discipline of symmetry thinking is to find invariants and irreducible representations before writing the Hamiltonian. If a Hamiltonian respects a symmetry, its eigenstates can be labelled by representations of that group, and degeneracies are often shadows of representation dimensions. Many apparently accidental degeneracies and forbidden processes turn out, on inspection, to be an unrecognised symmetry speaking.

## 核心方程 Key Equations

$$i\hbar\frac{\partial}{\partial t}|\psi(t)\rangle=\hat{H}|\psi(t)\rangle,\qquad P(a_n)=|\langle a_n|\psi\rangle|^2$$

$$\Delta A\,\Delta B\ge\frac{1}{2}\left|\langle[\hat{A},\hat{B}]\rangle\right|\qquad(\text{Robertson, 1929})$$

$$\rho=\sum_i p_i|\psi_i\rangle\langle\psi_i|,\qquad \langle\hat{A}\rangle=\mathrm{Tr}(\rho\hat{A}),\qquad S=-k_B\mathrm{Tr}(\rho\ln\rho)$$

$$|\psi\rangle_{AB}=\sum_k\sqrt{\lambda_k}\,|u_k\rangle\otimes|v_k\rangle,\qquad S_A=-\sum_k\lambda_k\ln\lambda_k$$

$$K(x_f,t_f;x_i,t_i)=\int\mathcal{D}x\;\exp\!\left(\frac{i}{\hbar}S[x]\right),\qquad S[x]=\int_{t_i}^{t_f}L\,dt$$

$$|S_{\mathrm{CHSH}}|\le 2\ \text{(local hidden variables)},\qquad |S_{\mathrm{QM}}|_{\max}=2\sqrt{2}\approx2.828$$

驗算一個貫穿全課的例子：Bell 態 $|\Phi^+\rangle=(|00\rangle+|11\rangle)/\sqrt2$ 的 Schmidt 係數平方為 $\lambda_1=\lambda_2=1/2$，糾纏熵 $S_A=-2\times\frac12\ln\frac12=\ln2\approx0.693$，即一個比特，達到單量子比特子系統的上限。約化密度矩陣 $\rho_A=I/2$，純度 $\mathrm{Tr}\rho_A^2=1/2$，確認子系統完全混合；CHSH 值最高 $2\sqrt2\approx2.828>2$，違反局域隱變量上限，Aspect (1982) 等人的實驗結果與量子預測一致。

Check one example that runs through the whole course: the Bell state $|\Phi^+\rangle=(|00\rangle+|11\rangle)/\sqrt2$ has squared Schmidt coefficients $\lambda_1=\lambda_2=1/2$, so its entanglement entropy is $S_A=-2\times\frac12\ln\frac12=\ln2\approx0.693$, namely one bit, reaching the maximum for a single-qubit subsystem. The reduced density matrix is $\rho_A=I/2$ with purity $\mathrm{Tr}\rho_A^2=1/2$, confirming that the subsystem is completely mixed, while the CHSH value reaches $2\sqrt2\approx2.828>2$, violating the local hidden-variable bound, and the experimental results of Aspect (1982) and collaborators agree with the quantum prediction.

方程組的讀法值得注意：第一行是演化與概率，第二行是幾何給出的不確定性，第三行是統計描述，第四行是複合系統，第五式是另一種演化語言，第六式是實驗可檢驗的非古典性。六式並列，正是榮譽課程的地圖：每一式都是一個深入主題的入口，彼此之間的等價與張力就是課程內容本身。

The reading of this equation set deserves attention: the first line gives evolution and probability, the second gives uncertainty from geometry, the third gives the statistical description, the fourth treats composite systems, the fifth is an alternative language for evolution, and the sixth is experimentally testable non-classicality. Placed side by side, the six lines are the map of the honors course: each is an entrance to a deep theme, and the equivalences and tensions among them are the content of the course itself.

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：波函數是實在還是知識？ Fundamental Disagreement 1: Is the Wavefunction Real or Epistemic?

實在派的最強論點來自 Pusey, Barrett 與 Rudolph (2012) 的 PBR 定理：在製備獨立性等合理假設下，波函數純屬知識狀態的模型會預測到量子力學禁止的結果，因此不同波函數必須對應不同的物理實在。干涉效應亦顯示振幅有可量度的物理後果，把它僅僅看成信念，難以解釋為何信念的相位能移動條紋。

The strongest argument for the realist side comes from the PBR theorem of Pusey, Barrett, and Rudolph (2012): under reasonable assumptions such as preparation independence, models in which the wavefunction is merely a state of knowledge predict outcomes that quantum mechanics forbids, so distinct wavefunctions must correspond to distinct physical realities. Interference effects also show that amplitudes have measurable physical consequences, and treating them as mere beliefs makes it hard to explain why the phase of a belief can move fringes.

知識派的最強論點是量子貝氏主義的立場：概率本來就是主體對經驗的信念，測量是經驗更新而非物理塌縮，於是塌縮機制與多世界膨脹兩個難題同時消失。PBR 定理依賴的假設並非邏輯必然，知識派可以拒絕製備獨立性，代價是接受某種全域關聯；分歧因此收窄但未封死，裁決更多靠理論美德而非單一實驗。

The strongest argument for the epistemic side is the quantum Bayesian position: probabilities are an agent's beliefs about experience, measurement is updating on experience rather than a physical collapse, and both the collapse mechanism and many-worlds proliferation disappear at once. The assumptions behind the PBR theorem are not logical necessities, and epistemic views can reject preparation independence at the price of accepting some global correlation; the disagreement is therefore narrowed but not closed, and adjudication rests more on theoretical virtues than on a single experiment.

### 根本分歧二：塌縮、多世界還是退相干？ Fundamental Disagreement 2: Collapse, Many Worlds, or Decoherence?

塌縮派的最強論點是它直接給出單一結果：GRW 一類客觀塌縮模型修改薛定諤方程，加入隨機局域化項，宏觀疊加迅速塌縮而微觀干涉幾乎不受影響，而且模型原則上可被實驗檢驗與否證。代價是新參數、能量不嚴格守恆的疑慮，以及與相對論協變性的困難，這些代價真實而不可輕描淡寫。

The strongest argument for objective collapse is that it delivers a single outcome directly: GRW-type models modify the Schrödinger equation with stochastic localisation terms, so macroscopic superpositions collapse rapidly while microscopic interference is barely affected, and the models are in principle experimentally testable and falsifiable. The costs are new parameters, worries about exact energy conservation, and difficulty with relativistic covariance, and those costs are real rather than cosmetic.

多世界派的最強論點來自 Everett (1957) 的相對態表述：只保留么正演化，不加任何新公設，分支由退相干自然定義，形式上最節儉。退相干研究如 Zurek (2003) 則指出，環境糾纏解釋了經典表象與指針基底，卻不單獨選出單一結果，必須配合詮釋。共識部分是退相干物理本身，分歧部分是本體論敘述，兩者不可混為一談。

The strongest argument for many worlds comes from the relative-state formulation of Everett (1957): keep only unitary evolution, add no new postulate, let branches be defined naturally by decoherence, and the formalism is maximally economical. Decoherence research such as that of Zurek (2003) points out that environmental entanglement explains the classical appearance and the pointer basis but does not by itself select a single outcome, so an interpretation must still be supplied. The consensus part is decoherence physics itself; the disputed part is the ontological story, and the two must not be conflated.

### 根本分歧三：哪種表述最根本？ Fundamental Disagreement 3: Which Formulation Is Most Fundamental?

薛定諤表述的最強論點是它把動力學寫成微分方程，束縛態譜、微擾論與數值求解都有成熟工具，波函數的空間圖像亦最直觀。海森堡表述的最強論點是它把時間依賴放進算符，守恆量與對易代數一目了然，角動量與自旋的代數推導在其中最自然。兩者由么正變換聯繫，預測完全相同，爭論的是哪種語言更接近「真實圖像」。

The strongest argument for the Schrödinger picture is that it writes dynamics as a differential equation, with mature tools for bound-state spectra, perturbation theory, and numerical solution, and the most intuitive spatial picture of the wavefunction. The strongest argument for the Heisenberg picture is that it puts time dependence into the operators, making conserved quantities and commutator algebra transparent, and algebraic derivations for angular momentum and spin are most natural there. The two are related by a unitary transformation and give identical predictions; the dispute is over which language lies closer to the true picture.

路徑積分派的最強論點是擴展性：Feynman (1948) 的歷史求和自然推廣到量子場論、統計力學的配分函數與瞬子等非微擾效應，經典極限亦由駐相一目了然。反方則指出路徑積分的測度 $\mathcal{D}x$ 缺乏嚴格數學定義，收斂性依賴解析延拓。務實的裁決是以形式主義定對錯、以圖像找方向，三種表述是工具箱的不同層，而非互相排斥的真理宣稱。

The strongest argument for the path integral is extensibility: the sum over histories of Feynman (1948) generalises naturally to quantum field theory, to partition functions in statistical mechanics, and to non-perturbative effects such as instantons, while the classical limit is transparent from stationary phase. Critics reply that the measure $\mathcal{D}x$ lacks a rigorous mathematical definition and that convergence relies on analytic continuation. The pragmatic verdict is to let formalism decide correctness and pictures suggest directions; the three formulations are different layers of one toolbox rather than mutually exclusive truth claims.

## 十個深度問題 Ten Deep Questions

1. $L^2$ 空間的完備性為何對量子力學不可或缺，不完備會失去甚麼？ Why is completeness of $L^2$ indispensable for quantum mechanics, and what would be lost without it?
2. Bloch 球上純態在球面、混合態在球內，純度與熵如何由半徑讀出？ On the Bloch sphere pure states lie on the surface and mixed states inside; how are purity and entropy read off from the radius?
3. CNOT 門如何由乘積態製造糾纏，作用於 $|+\rangle|0\rangle$ 的結果是甚麼？ How does a CNOT gate create entanglement from a product state, and what does it do to $|+\rangle|0\rangle$?
4. Bell 不等式推導中局域性與實在性假設各用在哪一步？ In deriving a Bell inequality, exactly where are the locality and realism assumptions used?
5. 部分跡為何是唯一能給出正確子系統預測的約化方法？ Why is the partial trace the unique reduction method giving correct subsystem predictions?
6. 路徑積分如何推出薛定諤方程，短時傳播子的關鍵近似是甚麼？ How does the path integral yield the Schrödinger equation, and what is the key short-time propagator approximation?
7. SU(2) 為何雙覆蓋 SO(3)，旋量需 $4\pi$ 旋轉的實驗證據是甚麼？ Why does SU(2) double-cover SO(3), and what is the experimental evidence that spinors need a $4\pi$ rotation?
8. 糾纏熵為何對兩體純態的兩邊必然相等？ Why must entanglement entropy be equal on the two sides of a bipartite pure state?
9. 連續對稱性如何給出守恆量，量子版 Noether 論證的步驟是甚麼？ How does a continuous symmetry yield a conserved quantity, and what are the steps of the quantum Noether argument?
10. 情境性與非局域性有何分別，Kochen–Specker 定理排除了甚麼？ How do contextuality and nonlocality differ, and what exactly does the Kochen–Specker theorem rule out?

這十題不是背誦清單，而是全課的檢查點：每題都要求把定義、推導與物理意義三者連起來。答題時先寫出相關算符或態，再做計算，最後用一句話說清結果排除了甚麼古典圖像；若第三步說不出來，通常代表前兩步只是符號操作而未真正理解。

These ten questions are not a memorisation list but checkpoints for the whole course: each requires connecting definition, derivation, and physical meaning. When answering, write down the relevant operator or state first, then compute, and finally state in one sentence which classical picture the result rules out; if that third step cannot be stated, the first two were usually symbol manipulation without genuine understanding.

## Deep Dive 1：希爾伯特空間與算符 Hilbert Space and Operators

希爾伯特空間是完備內積空間：每個 Cauchy 序列都收斂於空間之內的極限，保證近似態序列的極限仍是合法態。位置本徵態不在 $L^2(\mathbb{R}^3)$ 之中，而是廣義函數，嚴格處理需要裝備希爾伯特空間；Dirac 符號的便利掩蓋了這層微妙，榮譽課程要明確指出它，否則學生會把 $\langle x|x'\rangle=\delta(x-x')$ 當成普通內積而陷入量綱與範數的混亂。

A Hilbert space is a complete inner-product space: every Cauchy sequence converges to a limit inside the space, guaranteeing that the limit of a sequence of approximate states is still a legitimate state. Position eigenstates do not lie in $L^2(\mathbb{R}^3)$ but are generalised functions, and rigorous treatment requires a rigged Hilbert space; the convenience of Dirac notation hides this subtlety, and an honors course should state it explicitly, otherwise students treat $\langle x|x'\rangle=\delta(x-x')$ as an ordinary inner product and fall into confusion about dimensions and norms.

$$|\psi\rangle=\int d^3r\,\psi(\vec r)\,|\vec r\rangle,\qquad \langle\psi|\phi\rangle=\int d^3r\,\psi^*(\vec r)\phi(\vec r),\qquad \|\psi\|^2=\int d^3r\,|\psi(\vec r)|^2=1$$

可觀測量必須是自伴算符而不僅是對稱算符，譜定理才保證實譜與完備的本徵投影分解。無界算符如位置與動量的定義域問題是數學物理的真實內容：$[\hat x,\hat p]=i\hbar$ 只在適當定義域上成立，有限維矩陣永遠無法滿足它，因為有限維對易子的跡為零而 $i\hbar I$ 的跡非零。這個簡單論證說明無限維不是技術選擇，而是正則對易關係的邏輯要求。

An observable must be self-adjoint and not merely symmetric, so that the spectral theorem guarantees a real spectrum and a complete decomposition into eigenprojectors. Domain questions for unbounded operators such as position and momentum are real mathematical physics: $[\hat x,\hat p]=i\hbar$ holds only on a suitable domain, and no finite-dimensional matrices can satisfy it, because a finite-dimensional commutator has zero trace while $i\hbar I$ has nonzero trace. This simple argument shows that infinite dimension is not a technical choice but a logical requirement of the canonical commutation relation.

$$\hat A=\int a\,dE_A(a),\qquad [\hat x_i,\hat p_j]=i\hbar\delta_{ij},\qquad [\hat L_i,\hat L_j]=i\hbar\epsilon_{ijk}\hat L_k$$

不確定性關係的 Robertson 形式由 Cauchy–Schwarz 不等式推出，對任意兩可觀測量成立，海森堡位置—動量關係只是特例。驗算諧振子基態：$\Delta x=\sqrt{\hbar/2m\omega}$、$\Delta p=\sqrt{\hbar m\omega/2}$，乘積恰為 $\hbar/2$，飽和下限，說明基態是最小不確定態。不確定性不是測量儀器的笨拙，而是態幾何的性質，在測量之前已經成立。

The Robertson form of the uncertainty relation follows from the Cauchy–Schwarz inequality and holds for any two observables, with the Heisenberg position-momentum relation as a special case. Check the harmonic-oscillator ground state: $\Delta x=\sqrt{\hbar/2m\omega}$ and $\Delta p=\sqrt{\hbar m\omega/2}$, whose product is exactly $\hbar/2$, saturating the bound and showing that the ground state is a minimum-uncertainty state. Uncertainty is not clumsiness of measuring apparatus but a property of state geometry, already true before any measurement.

么正演化保持內積與總概率，反么正算符描述時間反演這類含複共軛的變換。Wigner (1931) 定理說保持躍遷概率的變換必為么正或反么正，這是對稱性進入量子力學的大門：它把「物理等價」翻譯成希爾伯特空間的幾何，後面所有群表示論都由此展開。

Unitary evolution preserves inner products and total probability, while anti-unitary operators describe transformations involving complex conjugation such as time reversal. The theorem of Wigner (1931) says that any transformation preserving transition probabilities is unitary or anti-unitary, and this is the gateway through which symmetry enters quantum mechanics: it translates physical equivalence into Hilbert-space geometry, and all the group representation theory that follows unfolds from it.

## Deep Dive 2：密度矩陣與退相干 Density Matrix and Decoherence

密度矩陣 $\rho$ 半正定、跡為一、厄米；純度 $\mathrm{Tr}\rho^2$ 在純態為一，在 $d$ 維完全混合態為 $1/d$。Bloch 表示 $\rho=(I+\vec r\cdot\vec\sigma)/2$ 中 $|\vec r|=1$ 為純態、$|\vec r|<1$ 為混合態，純度等於 $(1+|\vec r|^2)/2$；驗算 $|\vec r|=0$ 時純度為 $1/2$，與 $\rho=I/2$ 的直接計算一致。Bloch 球因此不只是圖像，而是把純度、熵與期望值全部編碼在一個三維向量的幾何。

The density matrix $\rho$ is positive semidefinite, has unit trace, and is Hermitian; its purity $\mathrm{Tr}\rho^2$ equals one for a pure state and $1/d$ for the completely mixed state in $d$ dimensions. In the Bloch representation $\rho=(I+\vec r\cdot\vec\sigma)/2$, $|\vec r|=1$ gives a pure state and $|\vec r|<1$ a mixed state, with purity $(1+|\vec r|^2)/2$; checking $|\vec r|=0$ gives purity $1/2$, agreeing with direct computation for $\rho=I/2$. The Bloch sphere is therefore not just a picture but a geometry encoding purity, entropy, and expectation values in a single three-dimensional vector.

$$\rho=\frac{1}{2}\left(I+\vec r\cdot\vec\sigma\right),\qquad \mathrm{Tr}\rho^2=\frac{1+|\vec r|^2}{2},\qquad S(\rho)=-\mathrm{Tr}(\rho\log_2\rho)$$

約化密度矩陣由部分跡得到，$\rho_A=\mathrm{Tr}_B\rho_{AB}$，它給出子系統 A 的全部局域預測，且是唯一能做到這一點的算符。退相干模型中系統與環境糾纏後，非對角元乘上環境態的重疊因子而衰減；當環境態近乎正交時，相干項實際消失，指針基底即在環境監測下保持穩定的基底。宏觀物體的退相干時間極短，這解釋了日常世界為何不見疊加。

The reduced density matrix is obtained by partial trace, $\rho_A=\mathrm{Tr}_B\rho_{AB}$, gives all local predictions for subsystem A, and is the unique operator that does so. In decoherence models, after system and environment become entangled, off-diagonal elements are multiplied by overlap factors of environment states and decay; when those environment states are nearly orthogonal the coherence terms effectively vanish, and the pointer basis is the basis that remains stable under environmental monitoring. Decoherence times for macroscopic objects are extremely short, which explains why superpositions are not seen in everyday life.

$$\rho_S(t)=\mathrm{Tr}_E\left[U(t)\,\rho_{SE}(0)\,U^\dagger(t)\right],\qquad \rho_{01}(t)=\rho_{01}(0)\,\langle E_1(t)|E_0(t)\rangle$$

退相干的界限必須說清：它解釋干涉為何消失、經典基底為何被選出，卻不選出單一結果，測量問題的殘餘核心仍在。von Neumann 熵 $S=-k_B\mathrm{Tr}(\rho\ln\rho)$ 連結量子資訊與熱力學，在整體么正演化下不變，約化熵卻可以增加，糾纏的生成正是子系統熵的來源。熵的這種「整體不變、局部增加」是量子力學與熱力學相遇的第一個深刻訊號。

The limits of decoherence must be stated clearly: it explains why interference disappears and why a classical basis is selected, but it does not select a single outcome, and the residual core of the measurement problem remains. The von Neumann entropy $S=-k_B\mathrm{Tr}(\rho\ln\rho)$ connects quantum information with thermodynamics; it is invariant under overall unitary evolution, yet reduced entropy can increase, with entanglement generation as the source of subsystem entropy. This pattern of global invariance with local increase is the first deep signal where quantum mechanics meets thermodynamics.

## Deep Dive 3：張量積與糾纏 Tensor Products and Entanglement

複合系統的希爾伯特空間是張量積，維度相乘：兩量子比特是四維，$n$ 量子比特是 $2^n$ 維，這正是經典模擬量子系統困難的根源。乘積態只是特例，一般態不可分解即為糾纏。Schmidt 分解把兩體純態寫成配對正交基底的對角形式，Schmidt 數大於一即糾纏，係數譜決定全部糾纏量度，包括糾纏熵與各子系統的約化譜。

The Hilbert space of a composite system is a tensor product and dimensions multiply: two qubits span four dimensions and $n$ qubits span $2^n$ dimensions, which is the root of the difficulty of classical simulation of quantum systems. Product states are only a special case, and a general state that cannot be factorised is entangled. The Schmidt decomposition writes a bipartite pure state in diagonal form over paired orthonormal bases; Schmidt rank greater than one means entanglement, and the coefficient spectrum determines every entanglement measure, including entanglement entropy and the reduced spectra of both subsystems.

$$|\Phi^\pm\rangle=\frac{|00\rangle\pm|11\rangle}{\sqrt2},\qquad |\Psi^\pm\rangle=\frac{|01\rangle\pm|10\rangle}{\sqrt2},\qquad \dim(\mathcal{H}_A\otimes\mathcal{H}_B)=d_Ad_B$$

Bell 態是最大糾纏基底，CHSH 不等式把局域隱變量的上限設為二，量子力學達到 $2\sqrt2$，即 Tsirelson 界。Aspect (1982) 與合作者以時變分析器處理局域性漏洞的主要部分，測得的違反與量子預測一致；二零一五年多個團隊的無漏洞實驗同時關閉探測與局域漏洞，結論穩固：自然不服從局域實在論，糾纏關聯不是預先寫好的指令表。

The Bell states form a maximally entangled basis, and the CHSH inequality sets the local hidden-variable bound at two while quantum mechanics reaches $2\sqrt2$, the Tsirelson bound. Aspect (1982) and collaborators used time-varying analysers to address the main part of the locality loophole and measured violations agreeing with quantum predictions; the loophole-free experiments by several teams in 2015 closed detection and locality loopholes simultaneously, and the conclusion is firm: nature does not obey local realism, and entangled correlations are not a pre-written instruction table.

糾纏的應用展示資源觀點的威力：隱形傳態消耗一對 Bell 態加兩比特經典通訊，傳送一個未知量子態；超密編碼以傳送一個量子比特傳達兩比特經典資訊。兩者都不違反相對論，因為經典通訊不可或缺，糾纏本身不能傳訊。記住這條界線，就不會把量子通訊誤讀成超光速通訊。

Applications of entanglement display the power of the resource viewpoint: teleportation consumes one Bell pair plus two classical bits to transfer an unknown quantum state, and superdense coding conveys two classical bits by sending one qubit. Neither violates relativity, because classical communication is indispensable and entanglement alone cannot signal. Remembering this boundary prevents quantum communication from being misread as faster-than-light communication.

## Deep Dive 4：路徑積分 Path Integral Formulation

傳播子滿足複合律：在中間時刻對全部位置積分，先到中間點再到終點的振幅相加等於直接振幅。把時間切成 $N$ 片、每片用短時近似傳播子、再取極限，便得到路徑積分。自由粒子可精確求解，一維傳播子為 $K=\sqrt{m/(2\pi i\hbar t)}\exp[im(x_f-x_i)^2/2\hbar t]$，諧振子傳播子亦有閉式；驗算量綱可知 $m/\hbar t$ 的量綱為長度平方分之一，開方為長度分之一，符合一維傳播子的量綱。

The propagator obeys a composition law: integrating over all positions at an intermediate time, amplitudes for going first to the intermediate point and then to the endpoint add up to the direct amplitude. Slicing time into $N$ pieces, using a short-time approximate propagator on each slice, and taking the limit yields the path integral. The free particle is exactly solvable, with one-dimensional propagator $K=\sqrt{m/(2\pi i\hbar t)}\exp[im(x_f-x_i)^2/2\hbar t]$, and the harmonic oscillator propagator also has a closed form; checking dimensions, $m/\hbar t$ has dimensions of inverse length squared, whose square root is inverse length, as a one-dimensional propagator requires.

$$K(x_f,t;x_i,0)=\lim_{N\to\infty}\left(\frac{m}{2\pi i\hbar\epsilon}\right)^{N/2}\int\prod_{k=1}^{N-1}dx_k\;\exp\!\left[\frac{i}{\hbar}\sum_{j=1}^{N}\left(\frac{m(x_j-x_{j-1})^2}{2\epsilon}-\epsilon V(x_j)\right)\right]$$

駐相近似顯示 $\hbar\to0$ 時只有經典路徑附近的貢獻不相消，最小作用量原理由此浮現，量子漲落的修正給出 WKB 展開。路徑積分與統計力學配分函數的對應，把虛時間代換 $t\to-i\tau$ 後的振盪權重變成玻爾茲曼權重，量子漲落與熱漲落被統一在同一公式，是凝聚態與場論之間的橋樑。Feynman 圖則是路徑積分微擾展開的圖像語言。

Stationary phase shows that as $\hbar\to0$ only contributions near the classical path fail to cancel, so the principle of least action emerges and quantum fluctuation corrections give the WKB expansion. The correspondence between the path integral and the statistical-mechanics partition function turns the oscillatory weight into a Boltzmann weight under the imaginary-time substitution $t\to-i\tau$, unifying quantum and thermal fluctuations in one formula and bridging condensed matter with field theory. Feynman diagrams are the pictorial language of the perturbative expansion of the path integral.

計算上路徑積分適合微擾與半經典問題，算符法適合束縛態譜與角動量代數，海森堡表述適合守恆量分析。選表述如同選座標，應依對稱性與問題結構而定，而非個人偏好；榮譽課程的訓練目標，正是能在三種語言之間自由翻譯並知道每種語言的盲點。

Computationally, the path integral suits perturbative and semiclassical problems, operator methods suit bound-state spectra and angular-momentum algebra, and the Heisenberg picture suits analysis of conserved quantities. Choosing a formulation is like choosing coordinates: it should follow the symmetry and structure of the problem rather than personal preference, and the training goal of an honors course is precisely to translate freely among the three languages while knowing the blind spot of each.

## Deep Dive 5：對稱性與群表示 Symmetry and Group Representations

旋轉群 SO(3) 的么正表示按角動量量子數 $j$ 分類，維度為 $2j+1$；SU(2) 是 SO(3) 的雙覆蓋，旋轉 $2\pi$ 在 SU(2) 給出 $-I$，旋轉 $4\pi$ 才復原，中子干涉實驗直接驗證了旋量的符號變化。生成元滿足角動量對易關係，表示論由此推出全部角動量譜，包括半整數自旋的存在，這是純代數推出新物理的典範。

Unitary representations of the rotation group SO(3) are classified by the angular-momentum quantum number $j$ with dimension $2j+1$; SU(2) is the double cover of SO(3), a $2\pi$ rotation gives $-I$ in SU(2) and only $4\pi$ restores the identity, and neutron interferometry has directly verified the sign change of spinors. The generators obey the angular-momentum commutation relations, from which representation theory derives the entire angular-momentum spectrum including the existence of half-integer spin, a paradigm of pure algebra yielding new physics.

$$U(\hat n,\theta)=\exp\!\left(-\frac{i\theta\,\hat n\cdot\vec S}{\hbar}\right)=\cos\frac{\theta}{2}\,I-i\sin\frac{\theta}{2}\,(\hat n\cdot\vec\sigma),\qquad \vec S=\frac{\hbar}{2}\vec\sigma$$

SU(3) 味對稱性曾組織強子八重態並預言 $\Omega^-$ 粒子，是群論預測新粒子的經典案例；其生成元由 Gell-Mann 矩陣給出，基本表示是三維夸克三重態，伴隨表示是八維。連續對稱性與守恆量的量子對應是：若 $[\hat H,\hat Q]=0$，則 $\hat Q$ 的期望值不隨時間改變，且能量本徵態可同時以 $\hat Q$ 的本徵值標記，簡併與選擇定則隨之而來。

SU(3) flavour symmetry once organised the hadron octet and predicted the $\Omega^-$ particle, a classic case of group theory predicting a new particle; its generators are given by the Gell-Mann matrices, the fundamental representation is the three-dimensional quark triplet, and the adjoint representation is eight-dimensional. The quantum correspondence between continuous symmetry and conservation is that if $[\hat H,\hat Q]=0$, the expectation value of $\hat Q$ is constant in time and energy eigenstates can simultaneously be labelled by eigenvalues of $\hat Q$, with degeneracies and selection rules following.

離散對稱性同樣有物理後果：宇稱與時間反演給出選擇定則，而弱作用宇稱不守恆由 Wu (1957) 等人的實驗確立，顯示對稱性是經驗問題而非先驗真理。對稱性思維的成熟標誌，是既用它組織與預測，也隨時準備接受它被實驗打破；被打破的對稱性往往比守恆的對稱性透露更多結構。

Discrete symmetries also carry physical consequences: parity and time reversal give selection rules, while parity violation in the weak interaction, established experimentally by Wu (1957) and collaborators, shows that symmetry is an empirical question rather than an a priori truth. The mature use of symmetry thinking is both to organise and predict with it and to be ready for experiment to break it; a broken symmetry often reveals more structure than a conserved one.

## 圖表 Diagrams

```mermaid
flowchart TD
    A[Hilbert space] --> B[State vector]
    B --> C[Self-adjoint operators]
    C --> D[Measurement outcomes]
    D --> E[Born rule probabilities]
    B --> F[Unitary evolution]
    F --> B
    B --> G[Density matrix]
    G --> H[Pure or mixed]
```

```mermaid
sequenceDiagram
    participant A as Alice
    participant B as Bob
    A->>B: Share a Bell pair
    A->>A: Bell measurement with unknown state
    A->>B: Two classical bits
    B->>B: Conditional unitary correction
    B->>B: Recover the unknown state
```

```mermaid
stateDiagram-v2
    [*] --> Pure
    Pure --> Entangled: CNOT gate
    Entangled --> Mixed: Partial trace
    Pure --> Mixed: Decoherence
    Mixed --> Pure: Cooling and purification
    Entangled --> Pure: Local measurement
```

```mermaid
mindmap
  root((Honors QM I))
    Formalism
      Hilbert space
      Spectral theorem
    Density matrix
      Purity
      Decoherence
    Entanglement
      Schmidt decomposition
      Bell inequality
    Path integral
      Propagator
      Stationary phase
    Symmetry
      SU2 double cover
      Representations
```

```mermaid
pie title Study time allocation
    "Derivations" : 40
    "Problems" : 30
    "Numerical simulation" : 15
    "Reading" : 15
```

```mermaid
gantt
    title Fourteen week study plan
    dateFormat YYYY-MM-DD
    section Foundations
    Hilbert space and operators :a1, 2026-01-05, 21d
    Density matrices :a2, after a1, 21d
    section Advanced
    Entanglement and Bell :a3, after a2, 21d
    Path integrals :a4, after a3, 21d
    Symmetry and representations :a5, after a4, 14d
```

圖表的用途是檢查結構而非裝飾：流程圖對應公設的邏輯次序，時序圖對應隱形傳態的通訊次序，狀態圖對應態類型的轉換，思維導圖對應全課地圖。若一張圖畫不出來或箭頭方向說不清，通常代表對應概念的依賴關係尚未想通，應回到推導而非美化圖表。

The purpose of these diagrams is to check structure rather than to decorate: the flowchart follows the logical order of the postulates, the sequence diagram follows the communication order in teleportation, the state diagram follows transitions between kinds of states, and the mind map gives the map of the whole course. If a diagram cannot be drawn or an arrow direction cannot be justified, the dependency relations of the corresponding concepts are usually not yet understood, and one should return to the derivations rather than polish the picture.

## 十條編號詳解 Numbered Detailed Solutions

### 詳解 1：$L^2$ 完備性與 Riesz–Fischer 定理 Completeness of $L^2$

完備性保證 Cauchy 序列的極限仍是合法態，譜分解、么正演化算符與微擾級數的定義才嚴格；不完備的空間中，近似序列可能「逃逸」到空間之外，物理預測隨之失去定義。Riesz–Fischer 定理斷言 $L^2$ 完備，證明骨架是：取 Cauchy 序列的子序列使其相鄰差的範數可求和，逐點幾乎處處收斂到某函數，再用 Fatou 引理與控制收斂論證極限函數屬於 $L^2$ 且原序列在範數下收斂到它。

Completeness guarantees that the limit of a Cauchy sequence is still a legitimate state, so that spectral decompositions, unitary evolution operators, and perturbation series are rigorously defined; in an incomplete space an approximating sequence could escape outside the space and physical predictions would lose their definition. The Riesz–Fischer theorem asserts that $L^2$ is complete, and the skeleton of the proof is to choose a subsequence whose successive differences have summable norms, obtain pointwise convergence almost everywhere to some function, and then use Fatou's lemma and dominated-convergence arguments to show that the limit function lies in $L^2$ and that the original sequence converges to it in norm.

物理意義在於玻恩規則要求 $\int|\psi|^2d^3r=1$ 為有限範數，完備性確保一連串越來越精確的近似態有極限態承接。平方可積不是數學潔癖：範數無限的「態」無法歸一化，概率詮釋即告崩潰，平面波只能作為廣義函數在裝備希爾伯特空間中謹慎使用。

The physical meaning is that the Born rule requires the finite norm $\int|\psi|^2d^3r=1$, and completeness ensures that a sequence of ever more accurate approximate states has a limit state to receive it. Square integrability is not mathematical pedantry: a state of infinite norm cannot be normalised and the probability interpretation collapses, so plane waves can only be used carefully as generalised functions in a rigged Hilbert space.

### 詳解 2：Bloch 球純度與熵 Bloch Sphere Purity and Entropy

由 $\rho=(I+\vec r\cdot\vec\sigma)/2$ 平方，利用 $\sigma_i\sigma_j=\delta_{ij}I+i\epsilon_{ijk}\sigma_k$ 以及反對稱項在 $r_ir_j$ 收縮下消失，得到 $\rho^2=[(1+|\vec r|^2)I+2\vec r\cdot\vec\sigma]/4$。取跡並用 $\mathrm{Tr}\,I=2$、$\mathrm{Tr}\,\sigma_i=0$，得純度 $\mathrm{Tr}\rho^2=(1+|\vec r|^2)/2$。球面 $|\vec r|=1$ 純度為一，球心純度為二分之一，與 $I/2$ 的直接計算一致。

Squaring $\rho=(I+\vec r\cdot\vec\sigma)/2$ and using $\sigma_i\sigma_j=\delta_{ij}I+i\epsilon_{ijk}\sigma_k$, with the antisymmetric term vanishing under contraction with $r_ir_j$, gives $\rho^2=[(1+|\vec r|^2)I+2\vec r\cdot\vec\sigma]/4$. Taking the trace with $\mathrm{Tr}\,I=2$ and $\mathrm{Tr}\,\sigma_i=0$ yields the purity $\mathrm{Tr}\rho^2=(1+|\vec r|^2)/2$. On the surface $|\vec r|=1$ the purity is one, and at the centre it is one half, agreeing with direct computation for $I/2$.

本徵值為 $(1\pm|\vec r|)/2$，故熵 $S=-[(1+|\vec r|)/2]\log_2[(1+|\vec r|)/2]-[(1-|\vec r|)/2]\log_2[(1-|\vec r|)/2]$，只依賴半徑而不依賴方向。驗算 $|\vec r|=1$ 時熵為零、$|\vec r|=0$ 時熵為一比特，半徑因此同時量度純度、熵與態的「量子性」程度，方向則給出自旋極化軸。

The eigenvalues are $(1\pm|\vec r|)/2$, so the entropy is $S=-[(1+|\vec r|)/2]\log_2[(1+|\vec r|)/2]-[(1-|\vec r|)/2]\log_2[(1-|\vec r|)/2]$, depending only on the radius and not on the direction. Checking the limits, the entropy is zero at $|\vec r|=1$ and one bit at $|\vec r|=0$, so the radius simultaneously measures purity, entropy, and how quantum the state is, while the direction gives the spin polarisation axis.

### 詳解 3：CNOT 製造糾纏 CNOT Creates Entanglement

CNOT 以第一量子比特為控制、第二為目標：$|00\rangle\to|00\rangle$、$|01\rangle\to|01\rangle$、$|10\rangle\to|11\rangle$、$|11\rangle\to|10\rangle$，在計算基底的矩陣是把最後兩個基底向量互換的置換矩陣。輸入乘積態 $|+\rangle|0\rangle=(|00\rangle+|10\rangle)/\sqrt2$，CNOT 後得到 $(|00\rangle+|11\rangle)/\sqrt2$，即 Bell 態 $|\Phi^+\rangle$。

The CNOT gate uses the first qubit as control and the second as target: $|00\rangle\to|00\rangle$, $|01\rangle\to|01\rangle$, $|10\rangle\to|11\rangle$, and $|11\rangle\to|10\rangle$, so in the computational basis its matrix is the permutation matrix swapping the last two basis vectors. Feeding in the product state $|+\rangle|0\rangle=(|00\rangle+|10\rangle)/\sqrt2$ gives $(|00\rangle+|11\rangle)/\sqrt2$ after the gate, namely the Bell state $|\Phi^+\rangle$.

$$U_{\mathrm{CNOT}}=\begin{pmatrix}1&0&0&0\\0&1&0&0\\0&0&0&1\\0&0&1&0\end{pmatrix},\qquad U_{\mathrm{CNOT}}|+\rangle|0\rangle=\frac{|00\rangle+|11\rangle}{\sqrt2}$$

輸出態的 Schmidt 數為二，係數平方各為二分之一，故為最大糾纏，證明 CNOT 是糾纏門。關鍵在控制量子比特先處於疊加態：若控制是 $|0\rangle$ 或 $|1\rangle$，輸出仍是乘積態。糾纏的製造需要疊加加條件作用，這正是量子電路的兩個基本原料。

The output state has Schmidt rank two with squared coefficients of one half each, so it is maximally entangled, proving that CNOT is an entangling gate. The key is that the control qubit starts in superposition: if the control were $|0\rangle$ or $|1\rangle$ the output would remain a product state. Creating entanglement requires superposition plus conditional action, which are exactly the two basic ingredients of quantum circuits.

### 詳解 4：CHSH 不等式與量子違反 The CHSH Inequality and Its Quantum Violation

局域隱變量模型假設結果由隱變量 $\lambda$ 與局域設定決定：Alice 的結果 $A(a,\lambda)=\pm1$ 不依賴 Bob 的設定，Bob 的結果 $B(b,\lambda)=\pm1$ 不依賴 Alice 的設定，這一步同時用了實在性與局域性。對每個 $\lambda$，組合 $A(a)[B(b)-B(b')]+A(a')[B(b)+B(b')]$ 中必有一括號為零、另一為 $\pm2$，故絕對值不超過二，對 $\lambda$ 分佈平均後仍有 $|S|\le2$，此即 Clauser, Horne, Shimony 與 Holt (1969) 的 CHSH 不等式。

A local hidden-variable model assumes outcomes are determined by a hidden variable $\lambda$ and the local setting: Alice's outcome $A(a,\lambda)=\pm1$ does not depend on Bob's setting and Bob's outcome $B(b,\lambda)=\pm1$ does not depend on Alice's setting, a step using both realism and locality. For each $\lambda$, in the combination $A(a)[B(b)-B(b')]+A(a')[B(b)+B(b')]$ one bracket must vanish and the other equals $\pm2$, so the absolute value never exceeds two, and averaging over the distribution of $\lambda$ preserves $|S|\le2$, which is the CHSH inequality of Clauser, Horne, Shimony, and Holt (1969).

$$S=E(a,b)-E(a,b')+E(a',b)+E(a',b'),\qquad |S|\le2\ \text{locally},\qquad |S|_{\mathrm{QM}}=2\sqrt2$$

量子力學對單態給出關聯 $E(a,b)=-\cos\theta_{ab}$，選取相差四十五度的設定方向可達 $|S|=2\sqrt2\approx2.828$。Aspect (1982) 等人測得的違反約為 $S=2.70\pm0.05$ 量級，與量子預測一致並排除局域隱變量；後續無漏洞實驗進一步封閉探測與局域漏洞。違反的意義不是「超光速傳訊」，因為單邊邊際分佈不依賴對方設定，不可傳訊性嚴格成立。

Quantum mechanics gives the singlet correlation $E(a,b)=-\cos\theta_{ab}$, and choosing setting directions separated by forty-five degrees reaches $|S|=2\sqrt2\approx2.828$. Aspect (1982) and collaborators measured a violation of order $S=2.70\pm0.05$, agreeing with the quantum prediction and excluding local hidden variables, and later loophole-free experiments further closed the detection and locality loopholes. The meaning of the violation is not faster-than-light signalling, because each side's marginal distribution is independent of the distant setting and no-signalling holds strictly.

### 詳解 5：部分跡與約化態 Partial Trace and Reduced States

對單態 $|\Psi^-\rangle=(|01\rangle-|10\rangle)/\sqrt2$，密度算符展開後對 B 求跡：交叉項含 $\langle0|1\rangle_B=0$ 而消失，剩下 $\rho_A=\frac12|0\rangle\langle0|+\frac12|1\rangle\langle1|=I/2$。同理 $\rho_B=I/2$。最大糾纏態的每個子系統完全混合，局域測量結果完全隨機，全部資訊都在兩邊的關聯之中，這是糾纏最反直覺也最精確的表述。

For the singlet $|\Psi^-\rangle=(|01\rangle-|10\rangle)/\sqrt2$, expanding the density operator and tracing over B makes the cross terms vanish through $\langle0|1\rangle_B=0$, leaving $\rho_A=\frac12|0\rangle\langle0|+\frac12|1\rangle\langle1|=I/2$, and similarly $\rho_B=I/2$. Each subsystem of a maximally entangled state is completely mixed and local measurement outcomes are completely random, with all information residing in the correlations between the sides, which is the most counterintuitive and most precise statement of entanglement.

部分跡的唯一性來自要求：對 A 的全部可觀測量 $\hat O_A$，必須有 $\mathrm{Tr}(\rho_A\hat O_A)=\mathrm{Tr}[\rho_{AB}(\hat O_A\otimes I)]$。滿足此條件的 $\rho_A$ 唯一，即部分跡。這個唯一性論證說明約化不是近似或方便選擇，而是局域預測完備性強加的必然結構。

The uniqueness of the partial trace comes from the requirement that for every observable $\hat O_A$ of A, one must have $\mathrm{Tr}(\rho_A\hat O_A)=\mathrm{Tr}[\rho_{AB}(\hat O_A\otimes I)]$. The operator $\rho_A$ satisfying this condition is unique, and it is the partial trace. This uniqueness argument shows that reduction is not an approximation or a convenient choice but a necessary structure imposed by completeness of local predictions.

### 詳解 6：路徑積分推出薛定諤方程 From Path Integral to Schrödinger Equation

取短時間 $\epsilon$，傳播子近似為自由粒子高斯核乘上勢能相位因子，把 $\psi(x,t+\epsilon)=\int K_\epsilon(x,y)\psi(y,t)dy$ 中的 $\psi(y,t)$ 與勢能項在 $x$ 附近展開到 $\epsilon$ 的一階。位移 $\eta=y-x$ 的高斯矩給出 $\langle\eta\rangle=0$、$\langle\eta^2\rangle=i\hbar\epsilon/m$，二次項因此貢獻動能算符，整理後得到 $i\hbar\partial_t\psi=-(\hbar^2/2m)\partial_x^2\psi+V\psi$，即薛定諤方程。

Take a short time $\epsilon$, approximate the propagator by the free-particle Gaussian kernel times a potential phase factor, and expand $\psi(y,t)$ and the potential term about $x$ to first order in $\epsilon$ inside $\psi(x,t+\epsilon)=\int K_\epsilon(x,y)\psi(y,t)dy$. The Gaussian moments of the displacement $\eta=y-x$ give $\langle\eta\rangle=0$ and $\langle\eta^2\rangle=i\hbar\epsilon/m$, so the quadratic term contributes the kinetic-energy operator, and rearranging yields $i\hbar\partial_t\psi=-(\hbar^2/2m)\partial_x^2\psi+V\psi$, the Schrödinger equation.

自由粒子傳播子可直接驗證：對 $K=\sqrt{m/(2\pi i\hbar t)}\exp[im(x_f-x_i)^2/2\hbar t]$ 求時間與空間導數，兩邊相等，滿足自由薛定諤方程，且 $t\to0$ 時趨於 $\delta(x_f-x_i)$。三維情形指數的冪次改為二分之三。關鍵近似是短時間內勢能可視為常數相位、動能高斯核主導，這正是時間切片定義的內容。

The free-particle propagator can be verified directly: differentiating $K=\sqrt{m/(2\pi i\hbar t)}\exp[im(x_f-x_i)^2/2\hbar t]$ with respect to time and space gives equal sides, so it satisfies the free Schrödinger equation, and it tends to $\delta(x_f-x_i)$ as $t\to0$. In three dimensions the power becomes three halves. The key approximation is that over a short time the potential acts as a constant phase while the kinetic Gaussian kernel dominates, which is exactly the content of the time-slicing definition.

### 詳解 7：SU(2) 雙覆蓋 SO(3) SU(2) Double-Covers SO(3)

繞 $z$ 軸旋轉 $\theta$ 的 SU(2) 算符為 $U(\hat z,\theta)=\exp(-i\theta\sigma_z/2)=\mathrm{diag}(e^{-i\theta/2},e^{i\theta/2})$。代入 $\theta=2\pi$ 得 $-I$，代入 $\theta=4\pi$ 才得 $I$；而 SO(3) 中旋轉 $2\pi$ 已是恆等變換。映射 SU(2)$\to$SO(3) 因此是二對一的，$U$ 與 $-U$ 給出同一空間旋轉，SU(2) 雙覆蓋 SO(3)。

The SU(2) operator for rotation by $\theta$ about the $z$ axis is $U(\hat z,\theta)=\exp(-i\theta\sigma_z/2)=\mathrm{diag}(e^{-i\theta/2},e^{i\theta/2})$. Substituting $\theta=2\pi$ gives $-I$, and only $\theta=4\pi$ gives $I$, whereas in SO(3) a rotation by $2\pi$ is already the identity transformation. The map from SU(2) to SO(3) is therefore two-to-one, with $U$ and $-U$ giving the same spatial rotation, so SU(2) double-covers SO(3).

整體負號本身不可觀測，但相對負號可以：中子干涉實驗讓一束中子自旋旋轉 $2\pi$ 後與未旋轉束干涉，條紋移動證實了旋量的符號變化。拓撲上 SO(3) 的基本群為 $\mathbb{Z}_2$，$2\pi$ 旋轉迴路不可收縮、$4\pi$ 迴路可以，皮帶技巧是同一事實的日常演示。Stern–Gerlach 實驗中 $\langle S_z\rangle=(|\alpha|^2-|\beta|^2)\hbar/2$ 則給出自旋測量的概率結構。

An overall minus sign is not observable by itself, but a relative minus sign is: neutron interferometry rotates the spin of one beam by $2\pi$ and interferes it with an unrotated beam, and the fringe shift confirms the sign change of spinors. Topologically the fundamental group of SO(3) is $\mathbb{Z}_2$, so a $2\pi$ rotation loop cannot be contracted while a $4\pi$ loop can, and the belt trick is an everyday demonstration of the same fact. In a Stern–Gerlach experiment, $\langle S_z\rangle=(|\alpha|^2-|\beta|^2)\hbar/2$ gives the probability structure of spin measurement.

### 詳解 8：糾纏熵與兩邊相等 Entanglement Entropy Is Equal on Both Sides

Bell 態的約化態 $\rho_A=I/2$ 本徵值各為二分之一，熵 $S(\rho_A)=-2\times\frac12\log_2\frac12=1$ 比特，是單量子比特子系統的最大值。對照乘積態 $|00\rangle$ 的約化態為純態 $|0\rangle\langle0|$，熵為零。糾纏熵因此由零到一連續量度兩量子比特的糾纏程度，最大糾纏與最大局域無知是同一件事的兩面。

The reduced state of a Bell state, $\rho_A=I/2$, has eigenvalues of one half each, so its entropy is $S(\rho_A)=-2\times\frac12\log_2\frac12=1$ bit, the maximum for a single-qubit subsystem. By contrast the reduced state of the product state $|00\rangle$ is the pure state $|0\rangle\langle0|$ with zero entropy. Entanglement entropy therefore measures two-qubit entanglement continuously from zero to one, and maximal entanglement and maximal local ignorance are two faces of the same fact.

一般兩體純態由 Schmidt 分解給出兩邊約化態的非零本徵值同為 $\{\lambda_k\}$，熵只依賴本徵值譜，故 $S(\rho_A)=S(\rho_B)$ 必然成立。注意此結論只對整體純態成立；整體混合時兩邊熵可以不同，差異反映經典關聯與整體混合的貢獻，互資訊才是更一般的關聯量度。

For a general bipartite pure state, the Schmidt decomposition shows that the nonzero eigenvalues of both reduced states are the same set $\{\lambda_k\}$, and since entropy depends only on the eigenvalue spectrum, $S(\rho_A)=S(\rho_B)$ must hold. Note that this conclusion holds only when the whole is pure; for a mixed whole the two entropies can differ, with the difference reflecting classical correlations and overall mixedness, and mutual information is the more general measure of correlation.

### 詳解 9：對稱性與守恆量 Symmetry and Conservation Laws

經典 Noether 定理說：拉格朗日量在連續變換下不變，則有對應守恆量，時間平移不變給出能量守恆，空間平移給出動量守恆，旋轉給出角動量守恆。量子版本把變換寫成 $U=e^{-i\theta\hat Q/\hbar}$，若對稱性成立則 $[U,\hat H]=0$，等價於 $[\hat Q,\hat H]=0$，由海森堡方程 $d\langle\hat Q\rangle/dt=(i/\hbar)\langle[\hat H,\hat Q]\rangle=0$，期望值守恆。

The classical Noether theorem says that invariance of the Lagrangian under a continuous transformation yields a corresponding conserved quantity: time-translation invariance gives energy conservation, space translation gives momentum conservation, and rotation gives angular-momentum conservation. The quantum version writes the transformation as $U=e^{-i\theta\hat Q/\hbar}$; symmetry means $[U,\hat H]=0$, equivalently $[\hat Q,\hat H]=0$, and the Heisenberg equation then gives $d\langle\hat Q\rangle/dt=(i/\hbar)\langle[\hat H,\hat Q]\rangle=0$, so the expectation value is conserved.

更強的結論是量子數標記：$[\hat Q,\hat H]=0$ 時可選共同本徵基底，能量本徵態同時帶 $\hat Q$ 的確定值，躍遷選擇定則由此而來。例如中心勢中 $[\hat H,\hat L^2]=[\hat H,\hat L_z]=0$，態以 $(n,l,m)$ 標記。守恆量因此不只是「不變的數」，而是組織整個態空間的標籤系統。

The stronger conclusion is quantum-number labelling: when $[\hat Q,\hat H]=0$ a common eigenbasis can be chosen, energy eigenstates carry definite values of $\hat Q$, and transition selection rules follow. For example, in a central potential $[\hat H,\hat L^2]=[\hat H,\hat L_z]=0$ and states are labelled by $(n,l,m)$. A conserved quantity is therefore not merely a number that does not change, but a labelling system organising the entire state space.

### 詳解 10：情境性與非局域性 Contextuality versus Nonlocality

Bell 非局域性涉及空間分離的兩方與糾纏態，排除的是局域隱變量；Kochen 與 Specker (1967) 的情境性涉及同一系統的一組相容可觀測量，排除的是非情境隱變量，即結果不能預先賦值而與同時測量的其他量無關。兩者都是量子非古典性，機制卻不同：一個關乎空間分離下的關聯，一個關乎測量情境的依賴。

Bell nonlocality involves two spatially separated parties and an entangled state, and it rules out local hidden variables; the contextuality of Kochen and Specker (1967) involves a set of compatible observables on a single system, and it rules out non-contextual hidden variables, meaning outcomes cannot be pre-assigned independently of which other quantities are measured alongside. Both are forms of quantum non-classicality, but the mechanisms differ: one concerns correlations under spatial separation, the other dependence on measurement context.

Peres–Mermin 方陣給出最簡潔的證明：兩量子比特算符排成三乘三陣列，每行與每列內算符互易，行乘積與前兩列乘積皆為 $+I$，最後一列乘積為 $-I$。若每個算符有預定值 $\pm1$ 且與情境無關，九個值的乘積按行算是 $+1$、按列算是 $-1$，矛盾。因此預定值假設不成立，測量結果不能脫離情境而存在。

The Peres–Mermin square gives the cleanest proof: two-qubit operators are arranged in a three-by-three array, operators within each row and column commute, row products and the first two column products all equal $+I$, and the last column product equals $-I$. If every operator had a pre-assigned value $\pm1$ independent of context, the product of all nine values computed by rows would be $+1$ and computed by columns would be $-1$, a contradiction. The pre-assignment assumption therefore fails, and measurement outcomes cannot exist independently of context.

$$\begin{array}{ccc}\sigma_x\otimes I & I\otimes\sigma_x & \sigma_x\otimes\sigma_x\\ I\otimes\sigma_y & \sigma_y\otimes I & \sigma_y\otimes\sigma_y\\ \sigma_x\otimes\sigma_y & \sigma_y\otimes\sigma_x & \sigma_z\otimes\sigma_z\end{array}$$

## 附錄：二能級系統計算練習 Two-Level Calculation Exercises

練習一：態 $|\psi\rangle=\cos\theta|0\rangle+e^{i\phi}\sin\theta|1\rangle$，求得 $\langle\sigma_z\rangle=\cos2\theta$、$\langle\sigma_x\rangle=\sin2\theta\cos\phi$。取 $\theta=\pi/6$、$\phi=0$，則 $\langle\sigma_z\rangle=\cos(\pi/3)=0.5$、$\langle\sigma_x\rangle=\sin(\pi/3)\approx0.866$，Bloch 向量長度 $\sqrt{0.25+0.75}=1$，確認為純態。這個驗算把期望值、Bloch 幾何與純度三者連成一線。

Exercise one: for the state $|\psi\rangle=\cos\theta|0\rangle+e^{i\phi}\sin\theta|1\rangle$, one finds $\langle\sigma_z\rangle=\cos2\theta$ and $\langle\sigma_x\rangle=\sin2\theta\cos\phi$. Taking $\theta=\pi/6$ and $\phi=0$ gives $\langle\sigma_z\rangle=\cos(\pi/3)=0.5$ and $\langle\sigma_x\rangle=\sin(\pi/3)\approx0.866$, with Bloch vector length $\sqrt{0.25+0.75}=1$, confirming a pure state. This check ties expectation values, Bloch geometry, and purity into a single line.

練習二：混合態 $\rho=0.7|0\rangle\langle0|+0.3|1\rangle\langle1|$ 的純度為 $0.49+0.09=0.58$，熵 $S/k_B=-0.7\ln0.7-0.3\ln0.3\approx0.611$。練習三：哈密頓量 $\hat H=(\hbar\omega/2)\sigma_x$ 下初態 $|0\rangle$ 演化為 $\cos(\omega t/2)|0\rangle-i\sin(\omega t/2)|1\rangle$，翻轉概率 $\sin^2(\omega t/2)$，在 $t=\pi/\omega$ 完全翻轉。三題覆蓋期望值、純度熵與么正演化，是自檢形式化掌握程度的最小集。

Exercise two: the mixed state $\rho=0.7|0\rangle\langle0|+0.3|1\rangle\langle1|$ has purity $0.49+0.09=0.58$ and entropy $S/k_B=-0.7\ln0.7-0.3\ln0.3\approx0.611$. Exercise three: under the Hamiltonian $\hat H=(\hbar\omega/2)\sigma_x$, the initial state $|0\rangle$ evolves to $\cos(\omega t/2)|0\rangle-i\sin(\omega t/2)|1\rangle$, with flip probability $\sin^2(\omega t/2)$ and complete flipping at $t=\pi/\omega$. The three exercises cover expectation values, purity and entropy, and unitary evolution, forming a minimal set for self-checking command of the formalism.

數值工具的正確用法是先手算預測、再跑程式驗證：用 QuTiP 模擬 CNOT 與退相干、用 Python 畫 Bloch 球軌跡，把抽象算符變成可視對象。若次序倒置，只看動畫而不先預測，學到的只是軟件操作而非量子力學；手算與模擬互相校對，才是榮譽課程應有的工作習慣。

The correct use of numerical tools is to predict by hand first and verify by program afterwards: simulate CNOT and decoherence with QuTiP and plot Bloch-sphere trajectories with Python, turning abstract operators into visible objects. If the order is reversed and one only watches animations without predicting, what is learned is software operation rather than quantum mechanics; hand calculation and simulation checking each other is the working habit an honors course should build.

## 深度總結 Deep Insights Summary

形式化不是裝飾：自伴性、完備性與定義域決定物理預測是否成立，有限維矩陣無法實現正則對易關係就是最簡潔的證據。密度矩陣把量子相干與統計無知放進同一算符，退相干由此量化，子系統混合而整體純粹的現象也由此獲得精確語言。讀完本檔案應能對任何二能級問題寫出 $\rho$、算出純度與熵、並判斷相干性還剩多少。

Formalism is not decoration: self-adjointness, completeness, and domains decide whether physical predictions hold, and the impossibility of realising the canonical commutation relation with finite matrices is the cleanest evidence. The density matrix places quantum coherence and statistical ignorance in a single operator, decoherence is quantified through it, and the phenomenon of a mixed subsystem within a pure whole gains precise language from it. After this file one should be able, for any two-level problem, to write down $\rho$, compute purity and entropy, and judge how much coherence remains.

糾纏是可量度、可消耗的資源，Bell 違反是實驗事實而非哲學偏好，情境性則顯示非古典性不止一種。路徑積分顯示經典原理是干涉的極限，並統一量子與統計表述；對稱群的表示論分類態與粒子，是組織全部量子物理的骨架。五個主題合起來給出的，是一套能遷移到量子資訊、凝聚態與場論的通用思維工具。

Entanglement is a measurable and consumable resource, Bell violation is experimental fact rather than philosophical preference, and contextuality shows that non-classicality comes in more than one kind. The path integral shows classical principles as limits of interference and unifies quantum with statistical descriptions, while representation theory of symmetry groups classifies states and particles as the skeleton organising all of quantum physics. Together the five themes provide a general thinking toolkit that transfers to quantum information, condensed matter, and field theory.

自學路線建議以 Sakurai 與 Napolitano (2017) 為主線、Cohen-Tannoudji 等人的教材查細節、Peres (1993) 看概念問題；配對課程可接續量子場論與量子資訊。每週至少完成一組完整推導加一組數值驗證，十四週後回頭重答十個深度問題，能不看筆記答出八題以上，才算真正掌握本課的形式語言。

The recommended self-study route uses Sakurai and Napolitano (2017) as the main line, the text of Cohen-Tannoudji and collaborators for details, and Peres (1993) for conceptual questions, with quantum field theory and quantum information as natural follow-on courses. Complete at least one full derivation set and one numerical verification set each week, and after fourteen weeks return to the ten deep questions; answering eight or more without notes is the sign that the formal language of this course has genuinely been mastered.

## References

- Dirac, P. A. M. (1930). *The Principles of Quantum Mechanics*. Oxford University Press.
- Wigner, E. P. (1931). *Gruppentheorie und ihre Anwendung auf die Quantenmechanik der Atomspektren*. Vieweg.
- von Neumann, J. (1932). *Mathematical Foundations of Quantum Mechanics*. Princeton University Press.
- Feynman, R. P. (1948). Space-time approach to non-relativistic quantum mechanics. *Reviews of Modern Physics*, 20, 367–387.
- Wu, C. S., Ambler, E., Hayward, R. W., Hoppes, D. D., & Hudson, R. P. (1957). Experimental test of parity conservation in beta decay. *Physical Review*, 105, 1413–1415.
- Everett, H. (1957). Relative state formulation of quantum mechanics. *Reviews of Modern Physics*, 29, 454–462.
- Bell, J. S. (1964). On the Einstein Podolsky Rosen paradox. *Physics*, 1, 195–200.
- Kochen, S., & Specker, E. P. (1967). The problem of hidden variables in quantum mechanics. *Journal of Mathematics and Mechanics*, 17, 59–87.
- Clauser, J. F., Horne, M. A., Shimony, A., & Holt, R. A. (1969). Proposed experiment to test local hidden-variable theories. *Physical Review Letters*, 23, 880–884.
- Aspect, A., Dalibard, J., & Roger, G. (1982). Experimental test of Bell's inequalities using time-varying analyzers. *Physical Review Letters*, 49, 1804–1807.
- Peres, A. (1993). *Quantum Theory: Concepts and Methods*. Kluwer Academic.
- Zurek, W. H. (2003). Decoherence, einselection, and the quantum origins of the classical. *Reviews of Modern Physics*, 75, 715–775.
- Pusey, M. F., Barrett, J., & Rudolph, T. (2012). On the reality of the quantum state. *Nature Physics*, 8, 475–478.
- Sakurai, J. J., & Napolitano, J. (2017). *Modern Quantum Mechanics* (2nd ed.). Cambridge University Press.
