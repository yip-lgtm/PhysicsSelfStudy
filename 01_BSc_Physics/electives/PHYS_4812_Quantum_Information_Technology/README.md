# PHYS 4812 — Quantum Information Technology 量子資訊科技

> **HKUST PHYS_4812_Quantum_Information_Technology | BSc elective, advanced undergrad physics + math 本科選修，進階物理與數學**
> **Bilingual deep self-study file · 中英對照深度自學檔案**

---

## 導論：資訊是物理的 Introduction: Information Is Physical

蘭道爾指出抹除一比特資訊至少耗散與溫度成正比的熱量，資訊處理受熱力學定律約束。

Landauer (1961) pointed out that erasing one bit of information dissipates at least an amount of heat proportional to the temperature, so information processing is constrained by the laws of thermodynamics.

量子資訊把這個洞見推進一步：資訊的載體服從量子力學，疊加、糾纏與不可複製改變了計算與通訊的規則。

Quantum information takes this insight one step further: the carriers of information obey quantum mechanics, and superposition, entanglement, and no-cloning change the rules of computation and communication.

費曼注意到模擬量子系統的古典成本隨粒子數指數增長，提議用量子系統本身來模擬量子系統。

Feynman (1982) noted that the classical cost of simulating a quantum system grows exponentially with the number of particles, and proposed using quantum systems themselves to simulate quantum systems.

秀爾的因數分解演算法顯示量子電腦能多項式時間分解大整數，直接威脅現行公鑰密碼。

Shor (1994) gave a factoring algorithm showing that a quantum computer can factor large integers in polynomial time, directly threatening current public-key cryptography.

格羅弗的搜尋演算法給出平方加速，雖不指數，卻適用於廣泛的非結構搜尋問題。

Grover (1996) gave a search algorithm with a quadratic speedup; although it is not exponential, it applies to a wide range of unstructured search problems.

貝內特與布拉薩德把量子不可複製用於密碼，竊聽必然留下可偵測的擾動。

Bennett (1984) and Brassard (1984) applied quantum no-cloning to cryptography: eavesdropping necessarily leaves a detectable disturbance.

本課程原檔案的三大關鍵詞是硬體、密碼學與感測，本檔案圍繞這三軸展開完整論述。

The three keywords of this course's original file are hardware, cryptography, and sensing, and this file develops a complete discussion around these three axes.

量子科技已從理論走向工程：超導、離子阱、光子、中性原子與矽自旋平台競逐可擴展的量子位元。

Quantum technology has moved from theory to engineering: superconducting, ion-trap, photonic, neutral-atom, and silicon-spin platforms are competing to build scalable qubits.

同時量子感測在重力、磁場、時間與慣性測量上逼近甚至超越古典極限。

At the same time, quantum sensing is approaching or even surpassing classical limits in measurements of gravity, magnetic fields, time, and inertia.

理解本領域需要線性代數、機率、量子力學與資訊論的共同語言，缺一不可。

Understanding this field requires the shared language of linear algebra, probability, quantum mechanics, and information theory; none of them can be dispensed with.

專家的核心判斷不是「量子是否神奇」，而是「在哪個問題、哪種噪聲、哪個規模下量子優勢真實存在」。

The expert's core judgement is not “is quantum magical?” but “for which problem, under what noise, and at what scale does a quantum advantage really exist?”

以下五個心智模型、三個分歧與十道問題，構成進入這個判斷的完整地圖。

The five mental models, three disagreements, and ten questions below form a complete map for entering into that judgement.

## 問題一：五個核心心智模型 Core Mental Models

### 核心心智模型 1：量子位元與布洛赫球 Qubits and the Bloch Sphere

古典比特非零即一，量子位元是兩個基態的複數疊加，振幅平方給測量機率。

A classical bit is either zero or one, whereas a qubit is a complex superposition of two basis states, with the squared amplitudes giving the measurement probabilities.

布洛赫球把純態畫成單位球面上的點，北極與南極是基態，赤道是等權疊加，相位是經度。

The Bloch sphere represents a pure state as a point on the unit sphere: the north and south poles are the basis states, the equator consists of equal-weight superpositions, and the phase is the longitude.

單量子位元閘是球面旋轉，雙量子位元閘如受控非閘產生糾纏，是通用量子計算的最小集合。

Single-qubit gates are rotations of the sphere, and two-qubit gates such as the controlled-NOT gate create entanglement; together they form a minimal set for universal quantum computation.

混合態在球內部，半徑縮短表示退相干與資訊遺失到環境。

Mixed states lie inside the sphere, and a shortened radius indicates decoherence and the loss of information to the environment.

密度矩陣統一描述純態、混合態與子系統約化，是噪聲分析的基本工具。

The density matrix describes pure states, mixed states, and subsystem reduction in a unified way, and is the basic tool for noise analysis.

測量塌縮與玻恩規則在此具體化：測量方向選定一條軸，結果機率由投影長度平方決定。

Measurement collapse and the Born rule become concrete here: the measurement direction selects an axis, and the outcome probabilities are determined by the squared lengths of the projections.

### 核心心智模型 2：糾纏是資源 Entanglement as a Resource

糾纏態不能寫成子系統態的乘積，測量結果的關聯超越任何局域隱變量理論。

An entangled state cannot be written as a product of subsystem states, and the correlations between measurement outcomes exceed those allowed by any local hidden-variable theory.

貝爾不等式把哲學爭論變成可測數字，實驗違反確認了量子關聯的非局域性。

Bell (1964) turned a philosophical dispute into measurable numbers through the Bell inequalities, and experimental violations have confirmed the nonlocality of quantum correlations.

阿斯佩等人的實驗封閉了主要漏洞，糾纏從悖論變成可工程化的資源。

The experiments of Aspect (1982) and others closed the major loopholes, and entanglement changed from a paradox into a resource that can be engineered.

糾纏交換與量子中繼器讓遠距離糾纏分發成為量子網路的基礎設施。

Entanglement swapping and quantum repeaters make long-distance entanglement distribution the infrastructure of quantum networks.

隱形傳態用糾纏加兩比特古典通訊傳送未知量子態，本身不傳超光速資訊。

Teleportation uses entanglement plus two bits of classical communication to transmit an unknown quantum state, and does not itself transmit information faster than light.

貝內特等人提出的傳態協議是糾纏作為資源的最清晰示範。

The teleportation protocol proposed by Bennett (1993) and others is the clearest demonstration of entanglement as a resource.

資源論的觀點量化糾纏的產生、消耗與轉換率，如同熱力學量化功與熱。

The resource-theory viewpoint quantifies the creation, consumption, and conversion rates of entanglement, just as thermodynamics quantifies work and heat.

### 核心心智模型 3：不可複製與不可刪除 No-Cloning and No-Deleting

未知量子態不能被完美複製，證明只用線性性：複製基態的機器必然把疊加態變成糾纏而非副本。

An unknown quantum state cannot be perfectly cloned, and the proof uses only linearity: a machine that copies the basis states necessarily turns a superposition state into an entangled state rather than a copy.

伍特斯與祖雷克獨立證明了不可複製定理，它同時是量子密碼安全性的物理根基。

Wootters (1982) and Zurek (1982) independently proved the no-cloning theorem, which is also the physical foundation of the security of quantum cryptography.

竊聽者不能複製光子慢慢研究，任何測量都擾動態，合法雙方以錯誤率偵測竊聽。

An eavesdropper cannot copy a photon and study it at leisure; any measurement disturbs the state, and the two legitimate parties detect eavesdropping through the error rate.

不可複製也限制了量子糾錯：不能複製備份，只能把資訊非局域編碼進糾纏態。

No-cloning also constrains quantum error correction: information cannot be copied as a backup, and can only be encoded nonlocally into an entangled state.

近似複製與機率複製有明確的保真度上限，是資訊論的定量結果而非工程不足。

Approximate cloning and probabilistic cloning have definite fidelity limits; these are quantitative results of information theory, not engineering shortcomings.

### 核心心智模型 4：噪聲、退相干與糾錯 Noise, Decoherence, and Correction

量子態與環境糾纏後相位資訊流失，稱為退相干，是量子硬體的頭號敵人。

After a quantum state becomes entangled with the environment, phase information is lost; this is called decoherence, and it is the number-one enemy of quantum hardware.

舒爾證明量子糾錯可能：把一個邏輯量子位元編碼進多個物理量子位元，測量錯誤症候而不測量數據本身。

Shor (1995) proved that quantum error correction is possible: encode one logical qubit into many physical qubits, and measure the error syndrome without measuring the data itself.

表面碼把量子位元排成二維格點，只需近鄰相互作用，容錯閾值約百分之一，成為主流路線。

The surface code arranges qubits on a two-dimensional lattice, requires only nearest-neighbour interactions, and has a fault-tolerance threshold of about one percent, so it has become the mainstream route.

基塔耶夫提出拓撲量子計算與表面碼的思想，資訊存於全域拓撲而非局域自由度。

Kitaev (1997) proposed the ideas of topological quantum computation and the surface code, in which information is stored in global topology rather than in local degrees of freedom.

容錯定理保證：物理錯誤率低於閾值時，邏輯錯誤可任意壓低，代價是多項式資源開銷。

The fault-tolerance theorem guarantees that when the physical error rate is below the threshold, the logical error can be suppressed arbitrarily, at the cost of polynomial resource overhead.

阿哈羅諾夫與本奧爾給出了容錯計算的嚴格證明框架。

Aharonov (1997) and Ben-Or (1997) provided the rigorous proof framework for fault-tolerant computation.

因此量子計算的瓶頸是錯誤率與開銷的權衡，而不是原理可行性。

The bottleneck of quantum computation is therefore the trade-off between error rate and overhead, rather than feasibility in principle.

### 核心心智模型 5：複雜度與優勢的誠實核算 Honest Accounting of Complexity and Advantage

量子優勢必須與最佳古典演算法比較，並計入態製備、糾錯、讀出與古典前後處理的全部成本。

A quantum advantage must be compared against the best classical algorithm, and must count the full costs of state preparation, error correction, readout, and classical pre- and post-processing.

秀爾演算法的指數加速建立在週期尋找與量子傅立葉變換上，對密碼學的威脅是結構性的。

The exponential speedup of Shor's algorithm rests on period finding and the quantum Fourier transform, and its threat to cryptography is structural.

變分量子演算法在噪聲硬體上用古典最佳化迴圈，但其優勢證明仍不完整，貧瘠高原問題限制可訓練性。

Variational quantum algorithms use a classical optimisation loop on noisy hardware, but proofs of their advantage remain incomplete, and the barren-plateau problem limits trainability.

量子模擬是優勢最可信的近期應用，因為目標系統本身就是量子的，映射自然。

Quantum simulation is the most credible near-term application of quantum advantage, because the target system is itself quantum and the mapping is natural.

感測的優勢以標準量子極限與海森堡極限量化，糾纏把誤差標度從根號改善為線性。

The advantage in sensing is quantified by the standard quantum limit and the Heisenberg limit, and entanglement improves the error scaling from square-root to linear.

守恆、近似、數學與實驗——原檔案的通用模型在此化為資源核算與誤差預算。

Conservation, approximation, mathematics, and experiment — the general models of the original file become resource accounting and error budgets here.

## 問題二：三個根本分歧 Fundamental Disagreements

### 根本分歧 1：哪種硬體平台勝出？ Which Hardware Platform Wins?

超導派強調微波控制成熟、閘速快、與半導體製程相容，谷歌與 IBM 的路線圖以表面碼擴展為核心。

The superconducting camp emphasises mature microwave control, fast gates, and compatibility with semiconductor fabrication processes, and the roadmaps of Google and IBM centre on scaling with the surface code.

離子阱派強調量子位元全同、相干時間長、閘保真度最高，代價是閘速慢與擴展工程複雜。

The ion-trap camp emphasises that the qubits are identical, coherence times are long, and gate fidelity is the highest, at the cost of slow gates and complex scaling engineering.

光子派強調室溫運作與天然的通訊介面，但光子間相互作用弱，確定性雙量子位元閘困難。

The photonic camp emphasises room-temperature operation and a natural communication interface, but interactions between photons are weak, making deterministic two-qubit gates difficult.

中性原子派以光鑷陣列快速擴展到數百量子位元，里德堡相互作用提供糾纏，讀出與糾錯仍在追趕。

The neutral-atom camp uses optical-tweezer arrays to scale rapidly to hundreds of qubits, with Rydberg interactions providing entanglement, while readout and error correction are still catching up.

最強論點不在單一指標，而在系統層級：錯誤率、連通性、速度、成本與可製造性的乘積。

The strongest argument lies not in any single metric but at the system level: the product of error rate, connectivity, speed, cost, and manufacturability.

歷史教訓是古典計算的勝者靠生態系而非單一器件物理，量子平台可能同樣如此。

The historical lesson is that the winner in classical computing won through its ecosystem rather than single-device physics, and quantum platforms may be the same.

### 根本分歧 2：量子密碼對後量子密碼 Quantum versus Post-Quantum Cryptography

量子金鑰分發的安全性來自物理定律，竊聽可偵測，且對未來計算能力免疫。

The security of quantum key distribution comes from the laws of physics: eavesdropping can be detected, and it is immune to future computing power.

後量子密碼用古典數學難題抵抗量子攻擊，可在現有網路上以軟體部署，成本低得多。

Post-quantum cryptography uses hard classical mathematical problems to resist quantum attacks, can be deployed in software on existing networks, and costs far less.

量子派指出數學難題可能被新演算法攻破，物理定律不會；古典派反駁量子金鑰分發仍需認證通道與可信設備。

The quantum camp points out that a mathematical problem may be broken by a new algorithm whereas the laws of physics will not be; the classical camp replies that quantum key distribution still needs an authenticated channel and trusted devices.

實際攻擊多針對設備漏洞如探測器致盲，而非協議本身，設備無關協議因此被提出。

Real attacks mostly target device vulnerabilities such as detector blinding rather than the protocol itself, which is why device-independent protocols have been proposed.

多數政府與標準機構的路線是先遷移後量子密碼，量子通訊作專用高安全鏈路的補充。

The route taken by most governments and standards bodies is to migrate to post-quantum cryptography first, with quantum communication as a supplement for dedicated high-security links.

分歧的本質是信任放在哪裡：數學假設、物理設備，還是兩者的分層組合。

The essence of the disagreement is where trust is placed: in mathematical assumptions, in physical devices, or in a layered combination of the two.

### 根本分歧 3：近期噪聲裝置有無實用價值？ Value of Near-Term Noisy Devices

樂觀派認為噪聲中型量子裝置可在化學、材料與最佳化上先行探索，即使沒有完整糾錯。

Optimists argue that noisy intermediate-scale quantum devices can take the lead in exploring chemistry, materials, and optimisation, even without complete error correction.

懷疑派指出錯誤累積使電路深度受限，變分演算法的古典競爭者不斷進步，優勢窗口正在縮小。

Sceptics point out that error accumulation limits circuit depth, classical competitors to variational algorithms keep improving, and the window for advantage is shrinking.

量子霸權實驗在取樣問題上展示了古典不可模擬性，但取樣本身尚無實用價值。

Quantum-supremacy experiments demonstrated classical non-simulability on sampling problems, but sampling itself does not yet have practical value.

阿魯特等人報告的超導處理器取樣實驗是這場辯論的標誌事件。

The superconducting-processor sampling experiment reported by Arute (2019) and others is the landmark event in this debate.

共識正在形成：糾錯是終局，近期價值在於學習噪聲、驗證組件與培養演算法，而非宣稱商業優勢。

A consensus is forming: error correction is the endgame, and the near-term value lies in learning about noise, validating components, and developing algorithms, rather than in claiming a commercial advantage.

## 問題三：深度理解十問 Ten Questions Distinguishing Deep Understanding

1. 為什麼疊加本身不給計算優勢，干涉與糾纏各自扮演什麼角色？

   Why does superposition by itself not give a computational advantage, and what roles do interference and entanglement each play?

2. 不可複製定理的證明如何只用線性性？它禁止與允許什麼？

   How does the proof of the no-cloning theorem use only linearity? What does it forbid, and what does it allow?

3. 量子糾錯如何繞過不可複製與測量塌縮兩道障礙？

   How does quantum error correction circumvent the two obstacles of no-cloning and measurement collapse?

4. 貝爾違反為什麼不允許超光速通訊？

   Why does Bell violation not permit faster-than-light communication?

5. 秀爾演算法的量子部分與古典部分如何分工？

   How is the work divided between the quantum part and the classical part of Shor's algorithm?

6. 退相干時間、閘時間與閘保真度如何共同決定可用電路深度？

   How do decoherence time, gate time, and gate fidelity jointly determine the usable circuit depth?

7. 量子感測的海森堡極限在有噪聲時還剩多少？

   How much of the Heisenberg-limit advantage in quantum sensing remains when there is noise?

8. 給定錯誤率與目標邏輯錯誤，表面碼需要多少物理量子位元？

   Given an error rate and a target logical error, how many physical qubits does the surface code need?

9. 量子金鑰分發的安全證明假設了什麼，設備漏洞如何繞過？

   What does the security proof of quantum key distribution assume, and how do device vulnerabilities circumvent it?

10. 量子資訊如何連接熱力學、黑洞物理與凝聚態？舉一個共同概念。

   How does quantum information connect thermodynamics, black-hole physics, and condensed matter? Give one concept common to them.

## Deep Dive 1：硬體平台 Hardware Platforms

### 中英對照概念表 Bilingual Concept Table

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Transmon | 傳輸子量子位元 | Superconducting artificial atom | 超導人造原子，能級非諧性可控 |
| Ion trap | 離子阱 | Laser-cooled trapped ions | 雷射冷卻的囚禁離子 |
| Rydberg atom | 里德堡原子 | Highly excited atom | 高激發態原子，強相互作用 |
| Coherence time | 相干時間 | Phase memory duration | 相位記憶保持的時間 |
| Gate fidelity | 閘保真度 | Operation accuracy | 量子閘操作的準確度 |

超導量子位元是約瑟夫森結構成的人造原子，在毫開爾文稀釋製冷機中以微波脈衝控制。

Superconducting qubits are artificial atoms made of Josephson junctions, controlled by microwave pulses in a millikelvin dilution refrigerator.

離子阱用電場囚禁離子，雷射冷卻與光學躍遷提供長相干與高保真，離子本身完全全同。

An ion trap confines ions with electric fields; laser cooling and optical transitions provide long coherence and high fidelity, and the ions themselves are completely identical.

中性原子以光鑷排列，里德堡激發的阻塞效應產生糾纏，陣列可重構是其擴展優勢。

Neutral atoms are arranged with optical tweezers, and the blockade effect of Rydberg excitation creates entanglement; the reconfigurability of the array is its scaling advantage.

光子量子位元以路徑、偏振或時間編碼，適合通訊與網路，計算多採量測型或融合型架構。

Photonic qubits are encoded in path, polarisation, or time, and are suited to communication and networking; computation mostly uses measurement-based or fusion-based architectures.

矽自旋量子位元與半導體製程最相容，單電子自旋相干長，但控制與讀出的工程難度高。

Silicon spin qubits are the most compatible with semiconductor fabrication processes, and single-electron spins have long coherence, but control and readout present high engineering difficulty.

平台比較必須看系統指標：物理錯誤率、閘速、連通圖、串擾、校準穩定性與每邏輯量子位元成本。

Platform comparisons must look at system metrics: physical error rate, gate speed, connectivity graph, crosstalk, calibration stability, and cost per logical qubit.

$$|\psi\rangle=\alpha|0\rangle+\beta|1\rangle,\qquad |\alpha|^2+|\beta|^2=1$$

$$F=\langle\psi_{\text{ideal}}|\rho_{\text{actual}}|\psi_{\text{ideal}}\rangle$$

```mermaid
graph TD
    A[Qubit platforms 量子位元平台] --> B[Superconducting 超導]
    A --> C[Ion trap 離子阱]
    A --> D[Neutral atom 中性原子]
    A --> E[Photonic 光子]
    A --> F[Silicon spin 矽自旋]
    B --> G[Surface code 表面碼]
    C --> G
    D --> G
```

## Deep Dive 2：演算法與複雜度 Algorithms and Complexity

### 中英對照概念表 Bilingual Concept Table

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Quantum Fourier transform | 量子傅立葉變換 | Period extraction | 提取週期性的核心子程序 |
| Amplitude amplification | 振幅放大 | Boost good outcomes | 放大正確答案的振幅 |
| Hamiltonian simulation | 哈密頓模擬 | Simulate quantum dynamics | 模擬量子系統演化 |
| Variational algorithm | 變分演算法 | Hybrid optimisation loop | 量子古典混合最佳化 |
| Query complexity | 查詢複雜度 | Oracle calls needed | 所需預言機查詢次數 |

秀爾演算法把因數分解化為週期尋找，量子傅立葉變換以指數加速提取週期，古典後處理完成分解。

Shor's algorithm reduces factoring to period finding; the quantum Fourier transform extracts the period with an exponential speedup, and classical post-processing completes the factorisation.

格羅弗演算法以振幅放大搜尋非結構資料，查詢次數由線性降為平方根，且已被證明最優。

Grover's algorithm searches unstructured data by amplitude amplification, reducing the number of queries from linear to square-root, and it has been proved optimal.

哈密頓模擬是費曼原始動機的直接實現，化學能級與材料性質是最可信的殺手應用。

Hamiltonian simulation is the direct realisation of Feynman's original motivation, and chemical energy levels and material properties are its most credible killer application.

量子相位估計精確讀出本徵值，是化學模擬與秀爾演算法的共同子程序，需要容錯硬體。

Quantum phase estimation reads out eigenvalues precisely; it is a shared subroutine of chemical simulation and Shor's algorithm, and it requires fault-tolerant hardware.

變分本徵求解器在噪聲裝置上以參數化電路逼近基態，測量成本與貧瘠高原是主要限制。

Variational eigensolvers use parametrised circuits on noisy devices to approximate the ground state, and measurement cost and barren plateaus are the main limitations.

演算法評估要計入輸入載入成本：把古典大數據載入量子態的成本可能吃掉全部加速。

Algorithm evaluation must count the cost of loading the input: the cost of loading large classical data into a quantum state may consume the entire speedup.

$$N=pq,\qquad r=\text{period of }a^x\bmod N$$

$$\text{Grover queries}\sim\frac{\pi}{4}\sqrt{N},\qquad \text{classical}\sim N/2$$

```mermaid
graph TD
    A[Problem 問題] --> B{Structure 結構}
    B --> C[Period finding 週期尋找]
    B --> D[Search 搜尋]
    B --> E[Simulation 模擬]
    C --> F[Exponential speedup 指數加速]
    D --> G[Quadratic speedup 平方加速]
    E --> H[Native advantage 天然優勢]
```

## Deep Dive 3：量子密碼與通訊 Quantum Cryptography and Communication

### 中英對照概念表 Bilingual Concept Table

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| BB84 protocol | BB84 協議 | Prepare-and-measure QKD | 製備測量型金鑰分發 |
| Entanglement-based QKD | 糾纏型金鑰分發 | Bell-test security | 以貝爾檢驗保證安全 |
| Quantum repeater | 量子中繼器 | Extend entanglement distance | 延長糾纏分發距離 |
| Privacy amplification | 隱私放大 | Compress away leaked info | 壓縮去除洩漏資訊 |
| Device-independent | 設備無關 | Security from Bell violation | 安全來自貝爾違反本身 |

BB84 協議隨機選基底發送光子，雙方比對基底保留一致的比特，錯誤率超標即放棄金鑰。

The BB84 protocol sends photons in randomly chosen bases; the two parties compare bases and keep the bits where they agree, and abandon the key if the error rate exceeds the threshold.

竊聽者不知基底，測量必然在部分比特引入錯誤，這是可偵測性的來源。

The eavesdropper does not know the bases, so measurement necessarily introduces errors into some of the bits; this is the source of detectability.

糾纏型協議以貝爾違反認證安全，設備無關版本連設備內部都不可信仍可證明安全。

Entanglement-based protocols certify security through Bell violation, and device-independent versions can still prove security even when the insides of the devices are untrusted.

光纖損耗隨距離指數增長，量子訊號不能放大，量子中繼器以糾纏交換與糾錯分段延伸距離。

Fibre loss grows exponentially with distance and quantum signals cannot be amplified, so quantum repeaters extend the distance in segments through entanglement swapping and error correction.

衛星量子通訊利用太空低損耗通道，已演示千公里級金鑰分發與糾纏分發。

Satellite quantum communication uses the low-loss channel of space, and key distribution and entanglement distribution over thousand-kilometre scales have already been demonstrated.

後量子密碼與量子通訊並行發展，混合金鑰交換是過渡期的務實方案。

Post-quantum cryptography and quantum communication are developing in parallel, and hybrid key exchange is the pragmatic scheme for the transition period.

$$QBER=\frac{\text{errors}}{\text{total bits}},\qquad \text{abort if }QBER\gtrsim 11\%\ \text{(BB84)}$$

$$|\Phi^+\rangle=\frac{|00\rangle+|11\rangle}{\sqrt{2}}$$

```mermaid
graph TD
    A[Alice sends photons 發送光子] --> B[Random bases 隨機基底]
    B --> C[Bob measures 測量]
    C --> D[Compare bases 比對基底]
    D --> E{Error rate 錯誤率}
    E -->|Low 低| F[Privacy amplification 隱私放大]
    E -->|High 高| G[Abort 放棄]
    F --> H[Secret key 密鑰]
```

## Deep Dive 4：量子感測 Quantum Sensing

### 中英對照概念表 Bilingual Concept Table

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Standard quantum limit | 標準量子極限 | Independent-particle scaling | 獨立粒子的誤差標度 |
| Heisenberg limit | 海森堡極限 | Entangled scaling | 糾纏態的誤差標度 |
| NV centre | 氮空位中心 | Diamond spin sensor | 鑽石自旋感測器 |
| Atomic clock | 原子鐘 | Frequency standard | 頻率標準與時間基準 |
| Squeezed state | 壓縮態 | Reduced noise quadrature | 降低某一正交分量噪聲 |

獨立粒子的測量誤差隨粒子數平方根下降，糾纏態可達線性下降，即海森堡極限。

The measurement error of independent particles decreases as the square root of the particle number, while entangled states can achieve a linear decrease, namely the Heisenberg limit.

氮空位中心是鑽石中的自旋缺陷，可在室溫感測磁場、電場、溫度與應力，生物成像已在應用。

NV centres are spin defects in diamond that can sense magnetic fields, electric fields, temperature, and strain at room temperature, and they are already used in biological imaging.

原子鐘以原子躍遷頻率定義秒，光晶格鐘的精度已達十的負十八次方量級，重新定義大地測量。

Atomic clocks define the second through atomic transition frequencies; the precision of optical lattice clocks has reached the $10^{-18}$ level, redefining geodesy.

引力波探測器使用壓縮光降低量子噪聲，探測距離因此顯著提升。

Gravitational-wave detectors use squeezed light to reduce quantum noise, so their detection distance is significantly increased.

冷原子干涉儀測量重力與加速度，可用於地下結構探測與慣性導航。

Cold-atom interferometers measure gravity and acceleration, and can be used for probing subsurface structure and for inertial navigation.

噪聲會侵蝕糾纏優勢，實用感測器要在糾纏深度與退相干之間最佳化，而非追求極限標度。

Noise erodes the entanglement advantage, so practical sensors must optimise between entanglement depth and decoherence rather than pursue the limiting scaling.

$$\Delta\phi_{\text{SQL}}\sim\frac{1}{\sqrt{N}},\qquad \Delta\phi_{\text{HL}}\sim\frac{1}{N}$$

$$\Delta x\,\Delta p\ge\frac{\hbar}{2}$$

```mermaid
graph TD
    A[Quantum sensor 量子感測器] --> B[Entanglement 糾纏]
    A --> C[Squeezing 壓縮]
    B --> D[Heisenberg scaling 海森堡標度]
    C --> E[Lower noise 降低噪聲]
    D --> F[Precision measurement 精密測量]
    E --> F
    F --> G[Clocks gravity magnetometry 時鐘重力磁測]
```

## Deep Dive 5：糾錯、網路與前沿 Correction, Networks, and Frontiers

### 中英對照概念表 Bilingual Concept Table

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Surface code | 表面碼 | Two-dimensional topological code | 二維拓撲糾錯碼 |
| Logical qubit | 邏輯量子位元 | Error-corrected qubit | 糾錯後的量子位元 |
| Syndrome | 錯誤症候 | Error signature measurement | 錯誤特徵的測量結果 |
| Quantum network | 量子網路 | Entanglement distribution web | 糾纏分發的網路 |
| Quantum internet | 量子互聯網 | Networked quantum devices | 量子裝置互聯的網路 |

表面碼把邏輯資訊編碼進二維格點的拓撲性質，局域錯誤以症候測量偵測並由解碼器修正。

The surface code encodes logical information into the topological properties of a two-dimensional lattice; local errors are detected by syndrome measurements and corrected by a decoder.

谷歌的實驗顯示碼距增大時邏輯錯誤下降，跨過盈虧平衡點是容錯路線的里程碑。

Google's experiments showed that the logical error decreases as the code distance increases, and crossing the break-even point is a milestone for the fault-tolerant route.

邏輯量子位元的開銷仍高：一個邏輯量子位元可能需要上千物理量子位元，演算法規模因此受限。

The overhead of logical qubits is still high: one logical qubit may require more than a thousand physical qubits, so the scale of algorithms is limited accordingly.

量子網路以糾纏為連線資源，節點間分發糾纏後可做分散式計算、傳感與密碼。

A quantum network uses entanglement as its connection resource; after entanglement is distributed between nodes, distributed computation, sensing, and cryptography can be performed.

黑洞資訊悖論用量子糾錯語言重述，時空本身可能由糾纏編碼，這是理論前沿的深水區。

The black-hole information paradox, restated in the language of quantum error correction, suggests that spacetime itself may be encoded by entanglement; this is the deep-water region of the theoretical frontier.

量子資訊與凝聚態的匯流產生拓撲量子計算、量子模擬器與新的物相分類。

The convergence of quantum information and condensed matter produces topological quantum computation, quantum simulators, and new classifications of phases of matter.

$$p_L\sim\left(\frac{p}{p_{\text{th}}}\right)^{(d+1)/2},\qquad p_{\text{th}}\approx1\%$$

$$S(\rho)=-\text{Tr}(\rho\log\rho)$$

```mermaid
graph TD
    A[Physical qubits 物理量子位元] --> B[Surface code 表面碼]
    B --> C[Syndrome decoding 症候解碼]
    C --> D[Logical qubits 邏輯量子位元]
    D --> E[Fault tolerant algorithms 容錯演算法]
    D --> F[Quantum network 量子網路]
    F --> G[Distributed tasks 分散式任務]
```

---

## 問題四：編號詳解 Solutions — 十條量子資訊計算題

以下十題把前文的模型落實為可覆核的數值：每題給公式、代入與物理判讀，學者年份均為原始文獻年份。

The ten problems below turn the models of the preceding text into checkable numbers: each problem gives the formula, the substitution, and the physical interpretation, and the scholar years are all the years of the original publications.

### 詳解 1：單量子位元的機率與布洛赫球位置 Qubit probabilities on the Bloch sphere

**題目 Problem.** 態 $|\psi\rangle=\frac{\sqrt3}{2}|0\rangle+\frac12|1\rangle$ 在 $Z$ 與 $X$ 基底的測量機率與期望值為何？布洛赫球極角是多少？

**Problem.** What are the measurement probabilities and expectation values of the state $|\psi\rangle=\frac{\sqrt3}{2}|0\rangle+\frac12|1\rangle$ in the $Z$ and $X$ bases? What is the polar angle on the Bloch sphere?

**解 Solution.** 玻恩規則給 $P(0)=|\sqrt3/2|^2=3/4$、$P(1)=|1/2|^2=1/4$，故 $\langle Z\rangle=P(0)-P(1)=1/2$。寫成布洛赫形式 $|\psi\rangle=\cos(\theta/2)|0\rangle+e^{i\phi}\sin(\theta/2)|1\rangle$，由 $\cos(\theta/2)=\sqrt3/2$ 得 $\theta/2=30^\circ$、$\theta=60^\circ$、$\phi=0$，即態在 $x$–$z$ 平面內偏向北極。$X$ 期望值 $\langle X\rangle=2\,\mathrm{Re}(\alpha^*\beta)=2(\sqrt3/2)(1/2)=\sqrt3/2\simeq0.866$，對應 $P(+)= (1+\langle X\rangle)/2\simeq0.933$。判讀：同一態在 $Z$ 基底有四分之一機率翻轉，在 $X$ 基底卻高度確定——測量結果的不確定性取決於測量軸與布洛赫向量夾角，這正是互補性的幾何表述。

**Solution.** The Born rule gives $P(0)=|\sqrt3/2|^2=3/4$ and $P(1)=|1/2|^2=1/4$, so $\langle Z\rangle=P(0)-P(1)=1/2$. Writing it in Bloch form $|\psi\rangle=\cos(\theta/2)|0\rangle+e^{i\phi}\sin(\theta/2)|1\rangle$, from $\cos(\theta/2)=\sqrt3/2$ we get $\theta/2=30^\circ$, $\theta=60^\circ$, and $\phi=0$, i.e. the state lies in the $x$–$z$ plane, tilted towards the north pole. The $X$ expectation value is $\langle X\rangle=2\,\mathrm{Re}(\alpha^*\beta)=2(\sqrt3/2)(1/2)=\sqrt3/2\simeq0.866$, corresponding to $P(+)=(1+\langle X\rangle)/2\simeq0.933$. Interpretation: the same state has a one-in-four probability of flipping in the $Z$ basis, yet is highly certain in the $X$ basis — the uncertainty of the measurement outcome depends on the angle between the measurement axis and the Bloch vector, which is exactly the geometric statement of complementarity.

### 詳解 2：由哈達瑪加受控非閘製備貝爾態，及 CHSH 違反 Preparing a Bell state and the CHSH violation

**題目 Problem.** 寫出由 $|00\rangle$ 製備 $|\Phi^+\rangle$ 的電路步驟，求單方約化態與其熵，並給出 CHSH 量的量子最大值。

**Problem.** Write out the circuit steps for preparing $|\Phi^+\rangle$ from $|00\rangle$, find the one-party reduced state and its entropy, and give the quantum maximum of the CHSH quantity.

**解 Solution.** 先對第一量子位元施哈達瑪閘：$|00\rangle\to\frac{|0\rangle+|1\rangle}{\sqrt2}|0\rangle=\frac{|00\rangle+|10\rangle}{\sqrt2}$；再以第一為控制、第二為目標施受控非閘（CNOT），$|10\rangle\to|11\rangle$，得
$$|\Phi^+\rangle=\frac{|00\rangle+|11\rangle}{\sqrt2}.$$
對第二量子位元取偏跡，約化密度矩陣 $\rho_1=\mathrm{Tr}_2|\Phi^+\rangle\langle\Phi^+|=\frac12(|0\rangle\langle0|+|1\rangle\langle1|)=I/2$，是完全混合態，馮諾依曼熵 $S(\rho_1)=-\mathrm{Tr}(\rho_1\log_2\rho_1)=1$ 比特：整體純態、局部最大混合，正是糾纏的定量簽名。Bell 1964 的不等式經 Clauser、Horne、Shimony 與 Holt 1969 化為 CHSH 形式，局域隱變量要求 $|S|\le2$，而 $|\Phi^+\rangle$ 在最佳測量角下給 $|S|=2\sqrt2\simeq2.83$，Aspect 1982 等實驗證實違反。判讀：違反不允許超光速通訊，因為單方統計恆為 $I/2$，與對方測量選擇無關；關聯只在雙方比對結果時顯現。

**Solution.** First apply a Hadamard gate to the first qubit: $|00\rangle\to\frac{|0\rangle+|1\rangle}{\sqrt2}|0\rangle=\frac{|00\rangle+|10\rangle}{\sqrt2}$; then apply a controlled-NOT gate (CNOT) with the first as control and the second as target, so $|10\rangle\to|11\rangle$, giving $$|\Phi^+\rangle=\frac{|00\rangle+|11\rangle}{\sqrt2}.$$ Taking the partial trace over the second qubit, the reduced density matrix is $\rho_1=\mathrm{Tr}_2|\Phi^+\rangle\langle\Phi^+|=\frac12(|0\rangle\langle0|+|1\rangle\langle1|)=I/2$, a completely mixed state, with von Neumann entropy $S(\rho_1)=-\mathrm{Tr}(\rho_1\log_2\rho_1)=1$ bit: the whole is a pure state while each part is maximally mixed, which is precisely the quantitative signature of entanglement. The inequality of Bell (1964) was put into CHSH form by Clauser, Horne, Shimony, and Holt (1969); local hidden variables require $|S|\le2$, whereas $|\Phi^+\rangle$ at the optimal measurement angles gives $|S|=2\sqrt2\simeq2.83$, and experiments such as that of Aspect (1982) confirmed the violation. Interpretation: the violation does not permit faster-than-light communication, because the one-party statistics are always $I/2$, independent of the other party's measurement choice; the correlations appear only when the two parties compare their results.

### 詳解 3：不可複製定理的內積證明 No-cloning from inner products

**題目 Problem.** 證明不存在能複製任意未知量子態的么正操作，並以 $|0\rangle$ 與 $|+\rangle$ 為例顯示矛盾。

**Problem.** Prove that there is no unitary operation that can clone an arbitrary unknown quantum state, and illustrate the contradiction using $|0\rangle$ and $|+\rangle$ as an example.

**解 Solution.** 設複製機作用為 $U|\psi\rangle|0\rangle=|\psi\rangle|\psi\rangle$ 對所有 $|\psi\rangle$ 成立。對兩個態 $|\psi\rangle,|\phi\rangle$，么正性保持內積，左邊內積為 $\langle\phi|\psi\rangle$（空白態內積為 1），右邊為 $\langle\phi|\psi\rangle^2$，故須 $\langle\phi|\psi\rangle=\langle\phi|\psi\rangle^2$，即內積只能是 0 或 1——但任意兩態一般既不正交也不相同，矛盾。此為 Wootters 與 Zurek 1982、Dieks 1982 的論證。具體例：$|\langle0|+\rangle|=1/\sqrt2\simeq0.707$，其平方為 $0.5\neq0.707$，故複製 $|0\rangle$ 與 $|+\rangle$ 的同一機器不可能存在。判讀：定理禁止的是「完美複製任意未知態」；複製已知正交集（如古典比特）完全合法，近似複製有保真度上限（$1\to2$ 通用複製最佳保真度 $5/6$），這正是量子密碼中竊聽者無法「先複製、後慢慢測量」的物理根源。

**Solution.** Suppose a cloning machine acts as $U|\psi\rangle|0\rangle=|\psi\rangle|\psi\rangle$ for all $|\psi\rangle$. For two states $|\psi\rangle,|\phi\rangle$, unitarity preserves inner products: the inner product on the left-hand side is $\langle\phi|\psi\rangle$ (the blank state's inner product is 1), while on the right-hand side it is $\langle\phi|\psi\rangle^2$, so we must have $\langle\phi|\psi\rangle=\langle\phi|\psi\rangle^2$, i.e. the inner product can only be 0 or 1 — but two arbitrary states are in general neither orthogonal nor identical, a contradiction. This is the argument of Wootters (1982), Zurek (1982), and Dieks (1982). Concrete example: $|\langle0|+\rangle|=1/\sqrt2\simeq0.707$, whose square is $0.5\neq0.707$, so one and the same machine cloning both $|0\rangle$ and $|+\rangle$ cannot exist. Interpretation: what the theorem forbids is “perfectly cloning an arbitrary unknown state”; cloning a known orthogonal set (such as classical bits) is completely legitimate, and approximate cloning has a fidelity limit (the optimal fidelity for universal $1\to2$ cloning is $5/6$), which is exactly the physical origin of why an eavesdropper in quantum cryptography cannot “clone first and measure slowly later”.

### 詳解 4：隱形傳態的資源核算 Teleportation resource accounting

**題目 Problem.** 隱形傳態傳送一個未知量子位元消耗與傳輸什麼？四種測量結果的機率與修正操作為何？

**Problem.** What does teleportation consume and transmit in sending one unknown qubit? What are the probabilities of the four measurement outcomes and the correction operations?

**解 Solution.** Bennett、Brassard、Crépeau、Jozsa、Peres 與 Wootters 1993 的協議消耗一對預先分發的貝爾態（1 ebit）並傳送 2 個古典比特。Alice 對未知態與貝爾對的一半做貝爾基底測量，四種結果各以機率 $1/4$ 出現（與未知態的振幅無關，這是協議不洩漏資訊的關鍵）；她把 2 比特結果經古典通道送給 Bob，Bob 依結果施修正：$00\to I$、$01\to X$、$10\to Z$、$11\to XZ$（順序視約定），其手中的粒子即變成原未知態。核算要點：沒有量子通道傳輸了未知態本身，糾纏是預先分發的資源，古典比特以光速為限，故無超光速通訊；Alice 的原態在測量中被摧毀，與不可複製一致。對偶地，超密編碼（Bennett 與 Wiesner 1992）用 1 ebit 加傳送 1 個量子位元傳 2 比特古典資訊，兩協議共同劃定糾纏輔助通訊的交換率。

**Solution.** The protocol of Bennett, Brassard, Crépeau, Jozsa, Peres, and Wootters (1993) consumes one pair of pre-distributed Bell states (1 ebit) and transmits 2 classical bits. Alice performs a Bell-basis measurement on the unknown state and one half of the Bell pair; the four outcomes each occur with probability $1/4$ (independent of the amplitudes of the unknown state, which is the key to the protocol leaking no information). She sends the 2-bit outcome to Bob through a classical channel, and Bob applies a correction according to the outcome: $00\to I$, $01\to X$, $10\to Z$, $11\to XZ$ (the order depends on convention), whereupon the particle in his hands becomes the original unknown state. Accounting points: no quantum channel transmitted the unknown state itself, entanglement is a pre-distributed resource, and the classical bits are limited by the speed of light, so there is no faster-than-light communication; Alice's original state is destroyed in the measurement, consistent with no-cloning. Dually, superdense coding (Bennett and Wiesner (1992)) uses 1 ebit plus the transmission of 1 qubit to send 2 bits of classical information, and the two protocols together delineate the exchange rates of entanglement-assisted communication.

### 詳解 5：格羅弗搜尋的查詢次數 Grover query count

**題目 Problem.** 在 $N=2^{20}$ 項非結構資料中搜尋唯一目標，格羅弗演算法需多少次查詢？與古典平均比較。

**Problem.** In searching for a unique target in unstructured data with $N=2^{20}$ items, how many queries does Grover's algorithm need? Compare with the classical average.

**解 Solution.** Grover 1996 的振幅放大每次迭代把態向量在「目標—非目標」平面旋轉約 $2\theta$，其中 $\sin\theta=1/\sqrt N$。最佳迭代數 $k\simeq\frac{\pi}{4}\sqrt N$。代入 $N=2^{20}=1{,}048{,}576$，$\sqrt N=1024$，得
$$k\simeq\frac{\pi}{4}\times1024\simeq804\ \text{次查詢},$$
成功機率 $\sin^2\big((2k+1)\theta\big)$ 接近 1。古典隨機搜尋平均需 $N/2\simeq524{,}288$ 次，量子加速約 650 倍；Bennett、Bernstein、Brassard 與 Vazirani 1997 證明 $\Omega(\sqrt N)$ 為下限，即格羅弗最優，平方加速是黑箱搜尋的極限而非工程不足。判讀：迭代過多會「轉過頭」使成功機率下降，須預知 $N$ 與目標數（或用量子計數估計）；且每次查詢的預言機電路成本、糾錯開銷都要計入，實務優勢取決於預言機是否便宜。

**Solution.** The amplitude amplification of Grover (1996) rotates the state vector in the “target–non-target” plane by about $2\theta$ at each iteration, where $\sin\theta=1/\sqrt N$. The optimal number of iterations is $k\simeq\frac{\pi}{4}\sqrt N$. Substituting $N=2^{20}=1{,}048{,}576$, so $\sqrt N=1024$, gives $$k\simeq\frac{\pi}{4}\times1024\simeq804\ \text{queries},$$ and the success probability $\sin^2\big((2k+1)\theta\big)$ is close to 1. Classical random search needs on average $N/2\simeq524{,}288$ queries, so the quantum speedup is about 650-fold; Bennett, Bernstein, Brassard, and Vazirani (1997) proved that $\Omega(\sqrt N)$ is a lower bound, i.e. Grover's algorithm is optimal and the quadratic speedup is the limit of black-box search rather than an engineering shortcoming. Interpretation: too many iterations “rotate past the target” and make the success probability fall, so $N$ and the number of targets must be known in advance (or estimated with quantum counting); moreover, the oracle-circuit cost of each query and the error-correction overhead must both be counted, so the practical advantage depends on whether the oracle is cheap.

### 詳解 6：秀爾演算法的複雜度與 RSA-2048 資源量級 Shor complexity and RSA-2048 scale

**題目 Problem.** 比較 $n$ 比特整數因數分解的古典與量子複雜度，並估算分解 RSA-2048 的資源量級。

**Problem.** Compare the classical and quantum complexity of factoring an $n$-bit integer, and estimate the order of magnitude of the resources for factoring RSA-2048.

**解 Solution.** 最佳古典演算法（通用數域篩法）複雜度為次指數 $\exp\big(O(n^{1/3}(\log n)^{2/3})\big)$；Shor 1994 的演算法把分解化為模冪週期尋找，量子傅立葉變換提取週期，總閘數多項式 $O(n^3)$ 量級（視乘法電路而定），邏輯量子位元約 $2n$ 量級。對 $n=2048$，$n^3\simeq8.6\times10^9$ 個邏輯閘量級、數千邏輯量子位元；計入表面碼糾錯後，Gidney 與 Ekerå 2021 估計以物理錯誤率約 $10^{-3}$ 的硬體分解 RSA-2048 需約二千萬個物理量子位元、運行時間約八小時。判讀：威脅是結構性的（多項式對次指數），但時間表取決於容錯硬體規模，這正是後量子密碼遷移「先遷移、後等硬體」的邏輯——今日截獲的密文可能在未來被解密（harvest now, decrypt later）。

**Solution.** The best classical algorithm (the general number field sieve) has sub-exponential complexity $\exp\big(O(n^{1/3}(\log n)^{2/3})\big)$; the algorithm of Shor (1994) reduces factoring to finding the period of modular exponentiation, the quantum Fourier transform extracts the period, the total gate count is polynomial, of order $O(n^3)$ (depending on the multiplication circuit), and the number of logical qubits is of order $2n$. For $n=2048$, this is of order $n^3\simeq8.6\times10^9$ logical gates and several thousand logical qubits; after counting surface-code error correction, Gidney (2021) and Ekerå (2021) estimated that factoring RSA-2048 with hardware at a physical error rate of about $10^{-3}$ would require about twenty million physical qubits and a runtime of about eight hours. Interpretation: the threat is structural (polynomial versus sub-exponential), but the timetable depends on the scale of fault-tolerant hardware, which is exactly the logic of the post-quantum-cryptography migration, “migrate first, then wait for the hardware” — ciphertext intercepted today may be decrypted in the future (harvest now, decrypt later).

### 詳解 7：表面碼距離與物理量子位元開銷 Surface-code distance and overhead

**題目 Problem.** 物理錯誤率 $p=10^{-3}$、閾值 $p_{\mathrm{th}}\simeq10^{-2}$ 時，碼距 $d$ 如何決定邏輯錯誤率？達到 $p_L\sim10^{-10}$ 需多少物理量子位元？

**Problem.** When the physical error rate is $p=10^{-3}$ and the threshold is $p_{\mathrm{th}}\simeq10^{-2}$, how does the code distance $d$ determine the logical error rate? How many physical qubits are needed to reach $p_L\sim10^{-10}$?

**解 Solution.** Kitaev 1997 的表面碼（Fowler、Mariantoni、Martinis 與 Cleland 2012 系統化）邏輯錯誤率標度約
$$p_L\sim\left(\frac{p}{p_{\mathrm{th}}}\right)^{(d+1)/2}=\left(10^{-1}\right)^{(d+1)/2}.$$
$d=13$ 時指數為 7，$p_L\sim10^{-7}$ 每糾錯週期；$d=19$ 時指數為 10，$p_L\sim10^{-10}$。每個邏輯量子位元約需 $2d^2$ 個物理量子位元（數據加輔助），$d=19$ 即約 $2\times361=722$ 個。判讀：關鍵在比值 $p/p_{\mathrm{th}}=0.1$——物理錯誤率每改善十倍，所需碼距大幅縮小；反之若 $p$ 逼近閾值，開銷爆炸。Aharonov 與 Ben-Or 1997 的容錯定理保證閾值以下開銷多項式，但「多項式」在工程上仍是每個邏輯量子位元數百至上千物理量子位元，這解釋了詳解 6 的二千萬量級。

**Solution.** The logical error rate of the surface code of Kitaev (1997) (systematised by Fowler, Mariantoni, Martinis, and Cleland (2012)) scales approximately as $$p_L\sim\left(\frac{p}{p_{\mathrm{th}}}\right)^{(d+1)/2}=\left(10^{-1}\right)^{(d+1)/2}.$$ For $d=13$ the exponent is 7, so $p_L\sim10^{-7}$ per error-correction cycle; for $d=19$ the exponent is 10, so $p_L\sim10^{-10}$. Each logical qubit requires about $2d^2$ physical qubits (data plus ancilla), so for $d=19$ this is about $2\times361=722$. Interpretation: the key is the ratio $p/p_{\mathrm{th}}=0.1$ — for every tenfold improvement in the physical error rate, the required code distance shrinks greatly; conversely, if $p$ approaches the threshold, the overhead explodes. The fault-tolerance theorem of Aharonov (1997) and Ben-Or (1997) guarantees polynomial overhead below threshold, but “polynomial” in engineering terms is still hundreds to more than a thousand physical qubits per logical qubit, which explains the order of twenty million in Solution 6.

### 詳解 8：BB84 的竊聽錯誤率與安全門檻 BB84 eavesdropping error and security threshold

**題目 Problem.** 截取—重送攻擊在 BB84 中引入多少量子比特錯誤率？安全密鑰率公式給出的中止門檻為何？

**Problem.** How much quantum bit error rate does an intercept–resend attack introduce in BB84? What abort threshold does the secure key-rate formula give?

**解 Solution.** Bennett 與 Brassard 1984 的 BB84 中，竊聽者 Eve 不知 Alice 的基底，隨機選基底測量：一半機率選錯；選錯時重送態在 Bob 的正確基底下有一半機率給錯誤結果。故引入的量子比特錯誤率 $\mathrm{QBER}=\frac12\times\frac12=25\%$，遠高於正常噪聲，雙方比對抽樣比特即可偵測。Shor 與 Preskill 2000 的安全證明給出漸近密鑰率（每篩選比特）$r\simeq1-2h(\mathrm{QBER})$，其中 $h$ 為二元熵。$\mathrm{QBER}=5\%$ 時 $h(0.05)\simeq0.286$，$r\simeq0.43$；$h$ 在 $\mathrm{QBER}\simeq11\%$ 時達 $0.5$，$r\to0$，即中止門檻約 11%。判讀：25% 是最笨攻擊的簽名，聰明攻擊（弱測量、糾纏探針）在錯誤率與資訊量之間權衡，安全證明涵蓋所有量子力學允許的攻擊；實務漏洞多在設備（如探測器致盲），故設備無關協議以貝爾違反本身認證安全。

**Solution.** In the BB84 of Bennett (1984) and Brassard (1984), the eavesdropper Eve does not know Alice's basis and measures in a randomly chosen basis: with probability one half she chooses wrongly, and when she chooses wrongly, the resent state gives a wrong result with probability one half in Bob's correct basis. The quantum bit error rate introduced is therefore $\mathrm{QBER}=\frac12\times\frac12=25\%$, far above normal noise, and the two parties can detect it by comparing sampled bits. The security proof of Shor (2000) and Preskill (2000) gives the asymptotic key rate (per sifted bit) $r\simeq1-2h(\mathrm{QBER})$, where $h$ is the binary entropy. For $\mathrm{QBER}=5\%$, $h(0.05)\simeq0.286$ and $r\simeq0.43$; $h$ reaches $0.5$ at $\mathrm{QBER}\simeq11\%$, where $r\to0$, i.e. the abort threshold is about 11%. Interpretation: 25% is the signature of the clumsiest attack; clever attacks (weak measurement, entangled probes) trade off error rate against information gained, and the security proof covers all attacks allowed by quantum mechanics; practical vulnerabilities are mostly in the devices (such as detector blinding), so device-independent protocols certify security through Bell violation itself.

### 詳解 9：量子感測的標準量子極限與海森堡極限 SQL versus Heisenberg limit in sensing

**題目 Problem.** 以 $N=10^4$ 個粒子估計相位，獨立粒子與糾纏態的誤差各是多少？退相干如何改變結論？

**Problem.** Estimating a phase with $N=10^4$ particles, what are the errors for independent particles and for an entangled state respectively? How does decoherence change the conclusion?

**解 Solution.** 獨立粒子（標準量子極限）相位誤差 $\Delta\phi_{\mathrm{SQL}}\sim1/\sqrt N=1/100=0.01\ \mathrm{rad}$；最大糾纏態（海森堡極限）$\Delta\phi_{\mathrm{HL}}\sim1/N=10^{-4}\ \mathrm{rad}$，改善一百倍。判讀須加噪聲：糾纏越深，退相干越快，若單粒子退相干率為 $\gamma$，$N$ 粒子糾纏態的相干時間約縮短為 $1/(N\gamma)$ 量級；在獨立退相干噪聲下，海森堡標度一般不可維持，最佳策略是部分糾纏（壓縮態或有限糾纏深度）在增益與脆弱性之間取平衡，誤差標度回到 $1/\sqrt N$ 但常數因子改善。實務感測器（氮空位中心、原子鐘、引力波壓縮光）追求的正是這種「常數因子加穩健性」的勝利，而非漸近標度的口號。

**Solution.** For independent particles (the standard quantum limit) the phase error is $\Delta\phi_{\mathrm{SQL}}\sim1/\sqrt N=1/100=0.01\ \mathrm{rad}$; for a maximally entangled state (the Heisenberg limit) it is $\Delta\phi_{\mathrm{HL}}\sim1/N=10^{-4}\ \mathrm{rad}$, a hundredfold improvement. The interpretation must include noise: the deeper the entanglement, the faster the decoherence, and if the single-particle decoherence rate is $\gamma$, the coherence time of an $N$-particle entangled state shortens to the order of $1/(N\gamma)$; under independent decoherence noise, Heisenberg scaling generally cannot be maintained, and the best strategy is partial entanglement (squeezed states or finite entanglement depth), balancing gain against fragility, with the error scaling returning to $1/\sqrt N$ but with an improved constant factor. What practical sensors (NV centres, atomic clocks, gravitational-wave squeezed light) pursue is exactly this victory of “constant factor plus robustness”, rather than a slogan about asymptotic scaling.

### 詳解 10：相干時間、閘保真度與可用電路深度 Coherence, fidelity, and usable circuit depth

**題目 Problem.** 量子位元 $T_2=100\ \mu\mathrm{s}$、雙量子位元閘時間 $20\ \mathrm{ns}$、每閘保真度 $99.9\%$，可用電路深度約多少？

**Problem.** A qubit has $T_2=100\ \mu\mathrm{s}$, a two-qubit gate time of $20\ \mathrm{ns}$, and a per-gate fidelity of $99.9\%$; about what usable circuit depth is there?

**解 Solution.** 時間預算：$T_2/(20\ \mathrm{ns})=100\times10^{-6}/20\times10^{-9}=5000$ 個閘時間。保真度預算更嚴苛：$k$ 個閘全對的機率約 $0.999^k$，$k=100$ 時約 $0.90$，$k=1000$ 時約 $0.37$，$k=5000$ 時約 $0.007$。故無糾錯時可用深度約數百個雙量子位元閘量級，保真度而非相干時間先成為瓶頸；這正是噪聲中型量子（NISQ）裝置電路淺、變分演算法受青睞、而深電路演算法（秀爾、相位估計）必須等容錯的原因。判讀方法可遷移：給定任何平台的三個數字（$T_1,T_2$、閘時間、閘保真度），先算時間預算與保真度預算，取較小者即深度上限，再與目標演算法所需深度比較——這是「優勢是否真實」的入門核算。

**Solution.** Time budget: $T_2/(20\ \mathrm{ns})=100\times10^{-6}/20\times10^{-9}=5000$ gate times. The fidelity budget is stricter: the probability that $k$ gates are all correct is about $0.999^k$, which is about $0.90$ for $k=100$, about $0.37$ for $k=1000$, and about $0.007$ for $k=5000$. So without error correction the usable depth is of the order of a few hundred two-qubit gates, and fidelity, rather than coherence time, becomes the bottleneck first; this is exactly why noisy intermediate-scale quantum (NISQ) devices have shallow circuits, why variational algorithms are favoured, and why deep-circuit algorithms (Shor's algorithm, phase estimation) must wait for fault tolerance. The interpretive method is transferable: given any platform's three numbers ($T_1,T_2$, gate time, gate fidelity), first compute the time budget and the fidelity budget, take the smaller as the depth limit, and then compare it with the depth the target algorithm needs — this is the entry-level accounting for “whether an advantage is real”.

---

## 問題五：十題之間的資源核算一致性 Consistency of the Resource Accounting

十題構成一條核算鏈：詳解 1–2 定義態與糾纏的量化，詳解 3–4 給出不可複製與糾纏交換率，詳解 5–6 比較演算法加速的種類（平方對指數、黑箱對結構），詳解 7 把物理錯誤率換算成開銷，詳解 8–9 把同一套熵與標度語言用於密碼與感測，詳解 10 則提醒所有優勢宣稱都要先過深度預算。學生自檢時應能任選一個平台數字（如 $p=3\times10^{-3}$），重算詳解 7 的碼距與開銷，並說明它如何傳播到詳解 6 的 RSA 資源估計；也能任選 $N$ 重算格羅弗查詢數與感測誤差，指出兩處 $\sqrt N$ 標度同源於振幅與機率的平方關係。

The ten problems form an accounting chain: Solutions 1–2 define the quantification of states and entanglement, Solutions 3–4 give no-cloning and the entanglement exchange rates, Solutions 5–6 compare the kinds of algorithmic speedup (quadratic versus exponential, black-box versus structural), Solution 7 converts physical error rates into overhead, Solutions 8–9 apply the same language of entropy and scaling to cryptography and sensing, and Solution 10 reminds us that every claim of advantage must first pass the depth budget. In self-checking, a student should be able to choose any platform number (such as $p=3\times10^{-3}$), recompute the code distance and overhead of Solution 7, and explain how it propagates into the RSA resource estimate of Solution 6; likewise, choose any $N$, recompute the Grover query count and the sensing errors, and point out that the $\sqrt N$ scaling in both places has the same origin in the squared relationship between amplitudes and probabilities.

常見錯誤有三。其一，把疊加說成「同時試所有答案」：測量只給一個結果，優勢來自干涉把正確答案振幅放大（詳解 5 的旋轉圖像）。其二，把貝爾違反說成超光速通訊：單方統計恆為完全混合（詳解 2）。其三，只報量子位元數不報錯誤率與深度：沒有 $p/p_{\mathrm{th}}$ 與保真度預算，量子位元數不構成能力宣稱（詳解 7、10）。

There are three common errors. First, describing superposition as “trying all answers at the same time”: measurement gives only one outcome, and the advantage comes from interference amplifying the amplitude of the correct answer (the rotation picture of Solution 5). Second, describing Bell violation as faster-than-light communication: the one-party statistics are always completely mixed (Solution 2). Third, reporting only the number of qubits without reporting the error rate and depth: without the $p/p_{\mathrm{th}}$ ratio and the fidelity budget, a qubit count does not constitute a claim of capability (Solutions 7 and 10).

**自學覆核清單 Self-check list.** 不看上文獨立重算：$\langle Z\rangle$ 與 $\theta$；$S(\rho_1)$ 與 $2\sqrt2$；$804$ 次格羅弗查詢；$d=19$ 的 $p_L$ 與 $722$ 開銷；$25\%$ 與 $11\%$ 兩個 BB84 數字；$N=10^4$ 的兩種感測誤差；$0.999^{1000}$。每項應能附一句物理判讀。

**Self-check list.** Recompute independently, without looking at the text above: $\langle Z\rangle$ and $\theta$; $S(\rho_1)$ and $2\sqrt2$; the 804 Grover queries; $p_L$ and the 722 overhead for $d=19$; the two BB84 numbers, $25\%$ and $11\%$; the two sensing errors for $N=10^4$; and $0.999^{1000}$. Each item should be accompanied by one sentence of physical interpretation.
