# PHYS 4812 — Quantum Information Technology 量子資訊科技
> **HKUST PHYS_4812_Quantum_Information_Technology | BSc elective, advanced undergrad physics + math 本科選修，進階物理與數學**
> **Bilingual deep self-study file · 中英對照深度自學檔案**

---

## 導論：資訊是物理的 Introduction: Information Is Physical

蘭道爾指出抹除一比特資訊至少耗散與溫度成正比的熱量，資訊處理受熱力學定律約束。
Landauer 1961 showed erasing one bit dissipates heat proportional to temperature; information processing obeys thermodynamics.
量子資訊把這個洞見推進一步：資訊的載體服從量子力學，疊加、糾纏與不可複製改變了計算與通訊的規則。
Quantum information goes further: carriers obey quantum mechanics, and superposition, entanglement, and no-cloning rewrite computation and communication.
費曼注意到模擬量子系統的古典成本隨粒子數指數增長，提議用量子系統本身來模擬量子系統。
Feynman 1982 noted classical simulation cost grows exponentially with particle number and proposed quantum systems simulating quantum systems.
秀爾的因數分解演算法顯示量子電腦能多項式時間分解大整數，直接威脅現行公鑰密碼。
Shor 1994 gave polynomial-time factoring, directly threatening current public-key cryptography.
格羅弗的搜尋演算法給出平方加速，雖不指數，卻適用於廣泛的非結構搜尋問題。
Grover 1996 gave quadratic speedup for unstructured search, broadly applicable if not exponential.
貝內特與布拉薩德把量子不可複製用於密碼，竊聽必然留下可偵測的擾動。
Bennett 1984 and Brassard 1984 turned no-cloning into cryptography: eavesdropping necessarily leaves detectable disturbance.
本課程原檔案的三大關鍵詞是硬體、密碼學與感測，本檔案圍繞這三軸展開完整論述。
The original keywords are hardware, cryptography, and sensing; this file develops all three axes fully.
量子科技已從理論走向工程：超導、離子阱、光子、中性原子與矽自旋平台競逐可擴展的量子位元。
Quantum technology is now engineering: superconducting, ion-trap, photonic, neutral-atom, and silicon-spin platforms compete for scalable qubits.
同時量子感測在重力、磁場、時間與慣性測量上逼近甚至超越古典極限。
Meanwhile quantum sensing approaches or beats classical limits in gravity, magnetometry, timing, and inertial measurement.
理解本領域需要線性代數、機率、量子力學與資訊論的共同語言，缺一不可。
The field needs linear algebra, probability, quantum mechanics, and information theory as a shared language.
專家的核心判斷不是「量子是否神奇」，而是「在哪個問題、哪種噪聲、哪個規模下量子優勢真實存在」。
Expert judgement asks not whether quantum is magical but where, under what noise and scale, quantum advantage is real.
以下五個心智模型、三個分歧與十道問題，構成進入這個判斷的完整地圖。
The five models, three disagreements, and ten questions below map that judgement completely.

## 問題一：五個核心心智模型 Core Mental Models

### 核心心智模型 1：量子位元與布洛赫球 Qubits and the Bloch Sphere
古典比特非零即一，量子位元是兩個基態的複數疊加，振幅平方給測量機率。
A classical bit is zero or one; a qubit is a complex superposition of two basis states, squared amplitudes giving probabilities.
布洛赫球把純態畫成單位球面上的點，北極與南極是基態，赤道是等權疊加，相位是經度。
The Bloch sphere draws pure states as points: poles are basis states, equator equal superpositions, phase is longitude.
單量子位元閘是球面旋轉，雙量子位元閘如受控非閘產生糾纏，是通用量子計算的最小集合。
Single-qubit gates are sphere rotations; two-qubit gates such as controlled-NOT create entanglement and complete universal computation.
混合態在球內部，半徑縮短表示退相干與資訊遺失到環境。
Mixed states lie inside the sphere; shrinking radius means decoherence and information leaking to the environment.
密度矩陣統一描述純態、混合態與子系統約化，是噪聲分析的基本工具。
The density matrix unifies pure states, mixtures, and subsystem reduction — the basic tool for noise analysis.
測量塌縮與玻恩規則在此具體化：測量方向選定一條軸，結果機率由投影長度平方決定。
Measurement collapse and the Born rule concretise here: choosing an axis, outcome probabilities are squared projections.

### 核心心智模型 2：糾纏是資源 Entanglement as a Resource
糾纏態不能寫成子系統態的乘積，測量結果的關聯超越任何局域隱變量理論。
Entangled states are not products of subsystem states; their correlations exceed any local hidden-variable theory.
貝爾不等式把哲學爭論變成可測數字，實驗違反確認了量子關聯的非局域性。
Bell 1964 turned philosophy into measurable numbers; violations confirm nonlocal quantum correlations.
阿斯佩等人的實驗封閉了主要漏洞，糾纏從悖論變成可工程化的資源。
Aspect 1982 and successors closed major loopholes, turning entanglement from paradox into engineerable resource.
糾纏交換與量子中繼器讓遠距離糾纏分發成為量子網路的基礎設施。
Entanglement swapping and quantum repeaters make long-distance distribution the infrastructure of quantum networks.
隱形傳態用糾纏加兩比特古典通訊傳送未知量子態，本身不傳超光速資訊。
Teleportation uses entanglement plus two classical bits to send an unknown state, transmitting no superluminal information.
貝內特等人提出的傳態協議是糾纏作為資源的最清晰示範。
Bennett 1993 teleportation protocol is the clearest demonstration of entanglement as resource.
資源論的觀點量化糾纏的產生、消耗與轉換率，如同熱力學量化功與熱。
Resource theory quantifies entanglement creation, consumption, and conversion rates, as thermodynamics quantifies work and heat.

### 核心心智模型 3：不可複製與不可刪除 No-Cloning and No-Deleting
未知量子態不能被完美複製，證明只用線性性：複製基態的機器必然把疊加態變成糾纏而非副本。
Unknown quantum states cannot be perfectly cloned; linearity alone proves a machine copying basis states entangles superpositions instead.
伍特斯與祖雷克獨立證明了不可複製定理，它同時是量子密碼安全性的物理根基。
Wootters 1982 and Zurek 1982 proved no-cloning, the physical root of quantum-cryptography security.
竊聽者不能複製光子慢慢研究，任何測量都擾動態，合法雙方以錯誤率偵測竊聽。
An eavesdropper cannot copy photons for later study; any measurement disturbs the state and error rates reveal her.
不可複製也限制了量子糾錯：不能複製備份，只能把資訊非局域編碼進糾纏態。
No-cloning also constrains error correction: no backup copies, only nonlocal encoding into entangled states.
近似複製與機率複製有明確的保真度上限，是資訊論的定量結果而非工程不足。
Approximate and probabilistic cloning have exact fidelity limits — quantitative information theory, not engineering shortfall.

### 核心心智模型 4：噪聲、退相干與糾錯 Noise, Decoherence, and Correction
量子態與環境糾纏後相位資訊流失，稱為退相干，是量子硬體的頭號敵人。
Entanglement with the environment leaks phase information — decoherence, quantum hardware's chief enemy.
舒爾證明量子糾錯可能：把一個邏輯量子位元編碼進多個物理量子位元，測量錯誤症候而不測量數據本身。
Shor 1995 proved quantum correction possible: encode one logical qubit in many physical ones, measure syndromes without measuring data.
表面碼把量子位元排成二維格點，只需近鄰相互作用，容錯閾值約百分之一，成為主流路線。
The surface code arranges qubits on a two-dimensional lattice with nearest-neighbour gates and about one-percent threshold, becoming the mainstream route.
基塔耶夫提出拓撲量子計算與表面碼的思想，資訊存於全域拓撲而非局域自由度。
Kitaev 1997 proposed topological computation and the surface code, storing information globally rather than locally.
容錯定理保證：物理錯誤率低於閾值時，邏輯錯誤可任意壓低，代價是多項式資源開銷。
The threshold theorem guarantees arbitrarily low logical error below threshold, at polynomial resource overhead.
阿哈羅諾夫與本奧爾給出了容錯計算的嚴格證明框架。
Aharonov 1997 and Ben-Or 1997 supplied the rigorous fault-tolerance proof framework.
因此量子計算的瓶頸是錯誤率與開銷的權衡，而不是原理可行性。
The bottleneck is thus error rate versus overhead, not feasibility in principle.

### 核心心智模型 5：複雜度與優勢的誠實核算 Honest Accounting of Complexity and Advantage
量子優勢必須與最佳古典演算法比較，並計入態製備、糾錯、讀出與古典前後處理的全部成本。
Quantum advantage must beat the best classical algorithm counting state preparation, correction, readout, and classical processing.
秀爾演算法的指數加速建立在週期尋找與量子傅立葉變換上，對密碼學的威脅是結構性的。
Shor speedup rests on period finding and the quantum Fourier transform; the cryptographic threat is structural.
變分量子演算法在噪聲硬體上用古典最佳化迴圈，但其優勢證明仍不完整，貧瘠高原問題限制可訓練性。
Variational algorithms use classical optimisation loops on noisy hardware, but advantage proofs are incomplete and barren plateaus limit trainability.
量子模擬是優勢最可信的近期應用，因為目標系統本身就是量子的，映射自然。
Quantum simulation is the most credible near-term advantage, since target systems are themselves quantum.
感測的優勢以標準量子極限與海森堡極限量化，糾纏把誤差標度從根號改善為線性。
Sensing advantage is quantified by standard quantum and Heisenberg limits; entanglement improves error scaling from square-root to linear.
守恆、近似、數學與實驗——原檔案的通用模型在此化為資源核算與誤差預算。
Conservation, approximation, mathematics, and experiment become resource accounting and error budgets here.

## 問題二：三個根本分歧 Fundamental Disagreements

### 根本分歧 1：哪種硬體平台勝出？ Which Hardware Platform Wins?
超導派強調微波控制成熟、閘速快、與半導體製程相容，谷歌與 IBM 的路線圖以表面碼擴展為核心。
Superconducting advocates stress mature microwave control, fast gates, and semiconductor fabrication, with Google and IBM roadmaps centred on surface codes.
離子阱派強調量子位元全同、相干時間長、閘保真度最高，代價是閘速慢與擴展工程複雜。
Ion-trap advocates stress identical qubits, long coherence, and highest gate fidelity, at the cost of slow gates and scaling complexity.
光子派強調室溫運作與天然的通訊介面，但光子間相互作用弱，確定性雙量子位元閘困難。
Photonic advocates stress room temperature and natural communication, but weak photon interaction makes deterministic two-qubit gates hard.
中性原子派以光鑷陣列快速擴展到數百量子位元，里德堡相互作用提供糾纏，讀出與糾錯仍在追趕。
Neutral atoms scale rapidly to hundreds of qubits via optical tweezers with Rydberg entanglement, while readout and correction catch up.
最強論點不在單一指標，而在系統層級：錯誤率、連通性、速度、成本與可製造性的乘積。
The strongest argument is system-level: the product of error rate, connectivity, speed, cost, and manufacturability.
歷史教訓是古典計算的勝者靠生態系而非單一器件物理，量子平台可能同樣如此。
Classical computing's winner won by ecosystem, not single-device physics; quantum platforms may follow.

### 根本分歧 2：量子密碼對後量子密碼 Quantum versus Post-Quantum Cryptography
量子金鑰分發的安全性來自物理定律，竊聽可偵測，且對未來計算能力免疫。
Quantum key distribution security rests on physical law, detects eavesdropping, and is immune to future computing power.
後量子密碼用古典數學難題抵抗量子攻擊，可在現有網路上以軟體部署，成本低得多。
Post-quantum cryptography uses classical hard problems, deploys in software on existing networks, and costs far less.
量子派指出數學難題可能被新演算法攻破，物理定律不會；古典派反駁量子金鑰分發仍需認證通道與可信設備。
Quantum advocates note math problems may fall to new algorithms while physics will not; classical advocates reply QKD still needs authenticated channels and trusted devices.
實際攻擊多針對設備漏洞如探測器致盲，而非協議本身，設備無關協議因此被提出。
Real attacks target device flaws such as detector blinding, not protocols, motivating device-independent schemes.
多數政府與標準機構的路線是先遷移後量子密碼，量子通訊作專用高安全鏈路的補充。
Most governments migrate to post-quantum cryptography first, with quantum communication as specialised high-security supplement.
分歧的本質是信任放在哪裡：數學假設、物理設備，還是兩者的分層組合。
The essence is where trust sits: mathematical assumptions, physical devices, or a layered combination.

### 根本分歧 3：近期噪聲裝置有無實用價值？ Value of Near-Term Noisy Devices
樂觀派認為噪聲中型量子裝置可在化學、材料與最佳化上先行探索，即使沒有完整糾錯。
Optimists argue noisy intermediate-scale devices can explore chemistry, materials, and optimisation before full correction.
懷疑派指出錯誤累積使電路深度受限，變分演算法的古典競爭者不斷進步，優勢窗口正在縮小。
Sceptics note error accumulation limits depth while classical competitors keep improving, shrinking the advantage window.
量子霸權實驗在取樣問題上展示了古典不可模擬性，但取樣本身尚無實用價值。
Quantum-supremacy sampling showed classical non-simulability, but sampling itself has no practical use yet.
阿魯特等人報告的超導處理器取樣實驗是這場辯論的標誌事件。
Arute 2019 reported the superconducting sampling experiment that became the debate's landmark.
共識正在形成：糾錯是終局，近期價值在於學習噪聲、驗證組件與培養演算法，而非宣稱商業優勢。
Consensus is forming: correction is the endgame; near-term value lies in learning noise, validating components, and developing algorithms.

## 問題三：深度理解十問 Ten Questions Distinguishing Deep Understanding

1. 為什麼疊加本身不給計算優勢，干涉與糾纏各自扮演什麼角色？ Why is superposition alone insufficient; what do interference and entanglement each do?
2. 不可複製定理的證明如何只用線性性？它禁止與允許什麼？ How does linearity prove no-cloning, and what exactly does it forbid and allow?
3. 量子糾錯如何繞過不可複製與測量塌縮兩道障礙？ How does correction circumvent both no-cloning and measurement collapse?
4. 貝爾違反為什麼不允許超光速通訊？ Why does Bell violation not permit faster-than-light communication?
5. 秀爾演算法的量子部分與古典部分如何分工？ How do quantum and classical parts divide labour in Shor's algorithm?
6. 退相干時間、閘時間與閘保真度如何共同決定可用電路深度？ How do coherence, gate time, and fidelity jointly bound circuit depth?
7. 量子感測的海森堡極限在有噪聲時還剩多少？ How much Heisenberg-limit advantage survives noise in sensing?
8. 給定錯誤率與目標邏輯錯誤，表面碼需要多少物理量子位元？ Given error rates, how many physical qubits does a surface code need?
9. 量子金鑰分發的安全證明假設了什麼，設備漏洞如何繞過？ What does QKD security assume, and how do device flaws bypass it?
10. 量子資訊如何連接熱力學、黑洞物理與凝聚態？舉一個共同概念。 How does quantum information connect thermodynamics, black holes, and condensed matter?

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
Superconducting qubits are Josephson-junction artificial atoms controlled by microwave pulses in millikelvin dilution refrigerators.
離子阱用電場囚禁離子，雷射冷卻與光學躍遷提供長相干與高保真，離子本身完全全同。
Ion traps confine ions electrically; laser cooling and optical transitions give long coherence, and ions are perfectly identical.
中性原子以光鑷排列，里德堡激發的阻塞效應產生糾纏，陣列可重構是其擴展優勢。
Neutral atoms in optical tweezers entangle via Rydberg blockade; reconfigurable arrays aid scaling.
光子量子位元以路徑、偏振或時間編碼，適合通訊與網路，計算多採量測型或融合型架構。
Photonic qubits encode in path, polarisation, or time, suiting communication; computation uses measurement-based or fusion architectures.
矽自旋量子位元與半導體製程最相容，單電子自旋相干長，但控制與讀出的工程難度高。
Silicon spin qubits best match semiconductor fabrication with long coherence, but control and readout engineering is hard.
平台比較必須看系統指標：物理錯誤率、閘速、連通圖、串擾、校準穩定性與每邏輯量子位元成本。
Compare systems, not devices: error rate, gate speed, connectivity, crosstalk, calibration stability, cost per logical qubit.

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
Shor reduces factoring to period finding; the quantum Fourier transform extracts periods exponentially faster, classical post-processing finishes.
格羅弗演算法以振幅放大搜尋非結構資料，查詢次數由線性降為平方根，且已被證明最優。
Grover search uses amplitude amplification, cutting queries from linear to square-root, provably optimal.
哈密頓模擬是費曼原始動機的直接實現，化學能級與材料性質是最可信的殺手應用。
Hamiltonian simulation realises Feynman's original motive; chemistry energies and materials are the most credible killer application.
量子相位估計精確讀出本徵值，是化學模擬與秀爾演算法的共同子程序，需要容錯硬體。
Quantum phase estimation reads eigenvalues precisely, serving chemistry and factoring, and needs fault-tolerant hardware.
變分本徵求解器在噪聲裝置上以參數化電路逼近基態，測量成本與貧瘠高原是主要限制。
Variational eigensolvers approximate ground states on noisy devices; measurement cost and barren plateaus are main limits.
演算法評估要計入輸入載入成本：把古典大數據載入量子態的成本可能吃掉全部加速。
Count input loading: loading large classical data into quantum states can consume all speedup.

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
BB84 sends photons in random bases; matching-basis bits are kept, and excess error aborts the key.
竊聽者不知基底，測量必然在部分比特引入錯誤，這是可偵測性的來源。
The eavesdropper, ignorant of bases, inevitably introduces errors — the source of detectability.
糾纏型協議以貝爾違反認證安全，設備無關版本連設備內部都不可信仍可證明安全。
Entanglement-based schemes certify security by Bell violation; device-independent versions trust not even the devices.
光纖損耗隨距離指數增長，量子訊號不能放大，量子中繼器以糾纏交換與糾錯分段延伸距離。
Fibre loss grows exponentially and quantum signals cannot be amplified; repeaters extend distance by swapping and correction.
衛星量子通訊利用太空低損耗通道，已演示千公里級金鑰分發與糾纏分發。
Satellite quantum communication exploits low-loss space channels, demonstrating thousand-kilometre key and entanglement distribution.
後量子密碼與量子通訊並行發展，混合金鑰交換是過渡期的務實方案。
Post-quantum cryptography proceeds in parallel; hybrid key exchange is the pragmatic transition.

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
Independent particles reduce error as square-root of number; entangled states reach linear scaling, the Heisenberg limit.
氮空位中心是鑽石中的自旋缺陷，可在室溫感測磁場、電場、溫度與應力，生物成像已在應用。
NV centres are diamond spin defects sensing magnetic and electric fields, temperature, and strain at room temperature, already used in bioimaging.
原子鐘以原子躍遷頻率定義秒，光晶格鐘的精度已達十的負十八次方量級，重新定義大地測量。
Atomic clocks define the second by transitions; optical lattice clocks reach parts in ten to the eighteenth, redefining geodesy.
引力波探測器使用壓縮光降低量子噪聲，探測距離因此顯著提升。
Gravitational-wave detectors use squeezed light to cut quantum noise, markedly extending detection range.
冷原子干涉儀測量重力與加速度，可用於地下結構探測與慣性導航。
Cold-atom interferometers measure gravity and acceleration for subsurface survey and inertial navigation.
噪聲會侵蝕糾纏優勢，實用感測器要在糾纏深度與退相干之間最佳化，而非追求極限標度。
Noise erodes entanglement advantage; practical sensors optimise entanglement depth against decoherence rather than chase limit scaling.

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
The surface code encodes logical information topologically in a two-dimensional lattice; syndromes detect local errors for decoders to fix.
谷歌的實驗顯示碼距增大時邏輯錯誤下降，跨過盈虧平衡點是容錯路線的里程碑。
Google experiments showed logical error falling with code distance, crossing break-even — a fault-tolerance milestone.
邏輯量子位元的開銷仍高：一個邏輯量子位元可能需要上千物理量子位元，演算法規模因此受限。
Overhead remains high: one logical qubit may need a thousand physical ones, limiting algorithm scale.
量子網路以糾纏為連線資源，節點間分發糾纏後可做分散式計算、傳感與密碼。
Quantum networks distribute entanglement as the link resource, enabling distributed computing, sensing, and cryptography.
黑洞資訊悖論用量子糾錯語言重述，時空本身可能由糾纏編碼，這是理論前沿的深水區。
The black-hole information paradox, restated in correction language, suggests spacetime itself may be entanglement-encoded.
量子資訊與凝聚態的匯流產生拓撲量子計算、量子模擬器與新的物相分類。
Convergence with condensed matter yields topological computation, quantum simulators, and new phase classification.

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

以下十題把前文的模型落實為可覆核的數值：每題給公式、代入與物理判讀，學者年份均為原始文獻年份。The ten solutions below turn the models into checkable numbers, with original-publication years cited throughout.

### 詳解 1：單量子位元的機率與布洛赫球位置 Qubit probabilities on the Bloch sphere
**題目 Problem.** 態 $|\psi\rangle=\frac{\sqrt3}{2}|0\rangle+\frac12|1\rangle$ 在 $Z$ 與 $X$ 基底的測量機率與期望值為何？布洛赫球極角是多少？Find measurement probabilities and expectation values in the $Z$ and $X$ bases, and the Bloch polar angle.

**解 Solution.** 玻恩規則給 $P(0)=|\sqrt3/2|^2=3/4$、$P(1)=|1/2|^2=1/4$，故 $\langle Z\rangle=P(0)-P(1)=1/2$。寫成布洛赫形式 $|\psi\rangle=\cos(\theta/2)|0\rangle+e^{i\phi}\sin(\theta/2)|1\rangle$，由 $\cos(\theta/2)=\sqrt3/2$ 得 $\theta/2=30^\circ$、$\theta=60^\circ$、$\phi=0$，即態在 $x$–$z$ 平面內偏向北極。$X$ 期望值 $\langle X\rangle=2\,\mathrm{Re}(\alpha^*\beta)=2(\sqrt3/2)(1/2)=\sqrt3/2\simeq0.866$，對應 $P(+)= (1+\langle X\rangle)/2\simeq0.933$。判讀：同一態在 $Z$ 基底有四分之一機率翻轉，在 $X$ 基底卻高度確定——測量結果的不確定性取決於測量軸與布洛赫向量夾角，這正是互補性的幾何表述。The state sits at polar angle $60^\circ$; it is fairly uncertain in $Z$ yet $93\%$ predictable in $X$, showing complementarity as geometry.

### 詳解 2：由哈達瑪加受控非閘製備貝爾態，及 CHSH 違反 Preparing a Bell state and the CHSH violation
**題目 Problem.** 寫出由 $|00\rangle$ 製備 $|\Phi^+\rangle$ 的電路步驟，求單方約化態與其熵，並給出 CHSH 量的量子最大值。Prepare $|\Phi^+\rangle$ from $|00\rangle$, find the reduced state and its entropy, and state the quantum CHSH maximum.

**解 Solution.** 先對第一量子位元施哈達瑪閘：$|00\rangle\to\frac{|0\rangle+|1\rangle}{\sqrt2}|0\rangle=\frac{|00\rangle+|10\rangle}{\sqrt2}$；再以第一為控制、第二為目標施受控非閘（CNOT），$|10\rangle\to|11\rangle$，得
$$|\Phi^+\rangle=\frac{|00\rangle+|11\rangle}{\sqrt2}.$$
對第二量子位元取偏跡，約化密度矩陣 $\rho_1=\mathrm{Tr}_2|\Phi^+\rangle\langle\Phi^+|=\frac12(|0\rangle\langle0|+|1\rangle\langle1|)=I/2$，是完全混合態，馮諾依曼熵 $S(\rho_1)=-\mathrm{Tr}(\rho_1\log_2\rho_1)=1$ 比特：整體純態、局部最大混合，正是糾纏的定量簽名。Bell 1964 的不等式經 Clauser、Horne、Shimony 與 Holt 1969 化為 CHSH 形式，局域隱變量要求 $|S|\le2$，而 $|\Phi^+\rangle$ 在最佳測量角下給 $|S|=2\sqrt2\simeq2.83$，Aspect 1982 等實驗證實違反。判讀：違反不允許超光速通訊，因為單方統計恆為 $I/2$，與對方測量選擇無關；關聯只在雙方比對結果時顯現。Hadamard plus CNOT makes $|\Phi^+\rangle$; each half alone is maximally mixed with one bit of entropy, yet joint correlations reach $2\sqrt2$, beyond any local hidden-variable bound.

### 詳解 3：不可複製定理的內積證明 No-cloning from inner products
**題目 Problem.** 證明不存在能複製任意未知量子態的么正操作，並以 $|0\rangle$ 與 $|+\rangle$ 為例顯示矛盾。Prove no unitary clones arbitrary unknown states, illustrating with $|0\rangle$ and $|+\rangle$.

**解 Solution.** 設複製機作用為 $U|\psi\rangle|0\rangle=|\psi\rangle|\psi\rangle$ 對所有 $|\psi\rangle$ 成立。對兩個態 $|\psi\rangle,|\phi\rangle$，么正性保持內積，左邊內積為 $\langle\phi|\psi\rangle$（空白態內積為 1），右邊為 $\langle\phi|\psi\rangle^2$，故須 $\langle\phi|\psi\rangle=\langle\phi|\psi\rangle^2$，即內積只能是 0 或 1——但任意兩態一般既不正交也不相同，矛盾。此為 Wootters 與 Zurek 1982、Dieks 1982 的論證。具體例：$|\langle0|+\rangle|=1/\sqrt2\simeq0.707$，其平方為 $0.5\neq0.707$，故複製 $|0\rangle$ 與 $|+\rangle$ 的同一機器不可能存在。判讀：定理禁止的是「完美複製任意未知態」；複製已知正交集（如古典比特）完全合法，近似複製有保真度上限（$1\to2$ 通用複製最佳保真度 $5/6$），這正是量子密碼中竊聽者無法「先複製、後慢慢測量」的物理根源。Unitarity forces overlaps to equal their squares, possible only for orthogonal or identical states; known orthogonal sets may still be copied, which is why classical bits clone freely.

### 詳解 4：隱形傳態的資源核算 Teleportation resource accounting
**題目 Problem.** 隱形傳態傳送一個未知量子位元消耗與傳輸什麼？四種測量結果的機率與修正操作為何？What does teleportation consume and transmit, and what are the outcome probabilities and corrections?

**解 Solution.** Bennett、Brassard、Crépeau、Jozsa、Peres 與 Wootters 1993 的協議消耗一對預先分發的貝爾態（1 ebit）並傳送 2 個古典比特。Alice 對未知態與貝爾對的一半做貝爾基底測量，四種結果各以機率 $1/4$ 出現（與未知態的振幅無關，這是協議不洩漏資訊的關鍵）；她把 2 比特結果經古典通道送給 Bob，Bob 依結果施修正：$00\to I$、$01\to X$、$10\to Z$、$11\to XZ$（順序視約定），其手中的粒子即變成原未知態。核算要點：沒有量子通道傳輸了未知態本身，糾纏是預先分發的資源，古典比特以光速為限，故無超光速通訊；Alice 的原態在測量中被摧毀，與不可複製一致。對偶地，超密編碼（Bennett 與 Wiesner 1992）用 1 ebit 加傳送 1 個量子位元傳 2 比特古典資訊，兩協議共同劃定糾纏輔助通訊的交換率。Teleportation spends one ebit plus two classical bits; four equiprobable outcomes dictate Pauli corrections, and the original is destroyed, respecting no-cloning and relativity.

### 詳解 5：格羅弗搜尋的查詢次數 Grover query count
**題目 Problem.** 在 $N=2^{20}$ 項非結構資料中搜尋唯一目標，格羅弗演算法需多少次查詢？與古典平均比較。How many queries does Grover search need for $N=2^{20}$, versus the classical average?

**解 Solution.** Grover 1996 的振幅放大每次迭代把態向量在「目標—非目標」平面旋轉約 $2\theta$，其中 $\sin\theta=1/\sqrt N$。最佳迭代數 $k\simeq\frac{\pi}{4}\sqrt N$。代入 $N=2^{20}=1{,}048{,}576$，$\sqrt N=1024$，得
$$k\simeq\frac{\pi}{4}\times1024\simeq804\ \text{次查詢},$$
成功機率 $\sin^2\big((2k+1)\theta\big)$ 接近 1。古典隨機搜尋平均需 $N/2\simeq524{,}288$ 次，量子加速約 650 倍；Bennett、Bernstein、Brassard 與 Vazirani 1997 證明 $\Omega(\sqrt N)$ 為下限，即格羅弗最優，平方加速是黑箱搜尋的極限而非工程不足。判讀：迭代過多會「轉過頭」使成功機率下降，須預知 $N$ 與目標數（或用量子計數估計）；且每次查詢的預言機電路成本、糾錯開銷都要計入，實務優勢取決於預言機是否便宜。About 804 queries replace a classical average near 524,000 — a quadratic, provably optimal black-box speedup, provided the oracle itself is cheap.

### 詳解 6：秀爾演算法的複雜度與 RSA-2048 資源量級 Shor complexity and RSA-2048 scale
**題目 Problem.** 比較 $n$ 比特整數因數分解的古典與量子複雜度，並估算分解 RSA-2048 的資源量級。Compare classical and quantum factoring complexity and estimate RSA-2048 resources.

**解 Solution.** 最佳古典演算法（通用數域篩法）複雜度為次指數 $\exp\big(O(n^{1/3}(\log n)^{2/3})\big)$；Shor 1994 的演算法把分解化為模冪週期尋找，量子傅立葉變換提取週期，總閘數多項式 $O(n^3)$ 量級（視乘法電路而定），邏輯量子位元約 $2n$ 量級。對 $n=2048$，$n^3\simeq8.6\times10^9$ 個邏輯閘量級、數千邏輯量子位元；計入表面碼糾錯後，Gidney 與 Ekerå 2021 估計以物理錯誤率約 $10^{-3}$ 的硬體分解 RSA-2048 需約二千萬個物理量子位元、運行時間約八小時。判讀：威脅是結構性的（多項式對次指數），但時間表取決於容錯硬體規模，這正是後量子密碼遷移「先遷移、後等硬體」的邏輯——今日截獲的密文可能在未來被解密（harvest now, decrypt later）。Shor gives polynomial $O(n^3)$ factoring against classical sub-exponential cost; RSA-2048 would need on the order of twenty million noisy physical qubits in published estimates.

### 詳解 7：表面碼距離與物理量子位元開銷 Surface-code distance and overhead
**題目 Problem.** 物理錯誤率 $p=10^{-3}$、閾值 $p_{\mathrm{th}}\simeq10^{-2}$ 時，碼距 $d$ 如何決定邏輯錯誤率？達到 $p_L\sim10^{-10}$ 需多少物理量子位元？With $p=10^{-3}$ and threshold $10^{-2}$, how does distance set logical error, and what overhead reaches $p_L\sim10^{-10}$?

**解 Solution.** Kitaev 1997 的表面碼（Fowler、Mariantoni、Martinis 與 Cleland 2012 系統化）邏輯錯誤率標度約
$$p_L\sim\left(\frac{p}{p_{\mathrm{th}}}\right)^{(d+1)/2}=\left(10^{-1}\right)^{(d+1)/2}.$$
$d=13$ 時指數為 7，$p_L\sim10^{-7}$ 每糾錯週期；$d=19$ 時指數為 10，$p_L\sim10^{-10}$。每個邏輯量子位元約需 $2d^2$ 個物理量子位元（數據加輔助），$d=19$ 即約 $2\times361=722$ 個。判讀：關鍵在比值 $p/p_{\mathrm{th}}=0.1$——物理錯誤率每改善十倍，所需碼距大幅縮小；反之若 $p$ 逼近閾值，開銷爆炸。Aharonov 與 Ben-Or 1997 的容錯定理保證閾值以下開銷多項式，但「多項式」在工程上仍是每個邏輯量子位元數百至上千物理量子位元，這解釋了詳解 6 的二千萬量級。At one-tenth of threshold, distance 19 reaches $p_L\sim10^{-10}$ with roughly 722 physical qubits per logical qubit; the ratio $p/p_{\mathrm{th}}$ controls everything.

### 詳解 8：BB84 的竊聽錯誤率與安全門檻 BB84 eavesdropping error and security threshold
**題目 Problem.** 截取—重送攻擊在 BB84 中引入多少量子比特錯誤率？安全密鑰率公式給出的中止門檻為何？What error rate does intercept–resend introduce in BB84, and where does the key rate vanish?

**解 Solution.** Bennett 與 Brassard 1984 的 BB84 中，竊聽者 Eve 不知 Alice 的基底，隨機選基底測量：一半機率選錯；選錯時重送態在 Bob 的正確基底下有一半機率給錯誤結果。故引入的量子比特錯誤率 $\mathrm{QBER}=\frac12\times\frac12=25\%$，遠高於正常噪聲，雙方比對抽樣比特即可偵測。Shor 與 Preskill 2000 的安全證明給出漸近密鑰率（每篩選比特）$r\simeq1-2h(\mathrm{QBER})$，其中 $h$ 為二元熵。$\mathrm{QBER}=5\%$ 時 $h(0.05)\simeq0.286$，$r\simeq0.43$；$h$ 在 $\mathrm{QBER}\simeq11\%$ 時達 $0.5$，$r\to0$，即中止門檻約 11%。判讀：25% 是最笨攻擊的簽名，聰明攻擊（弱測量、糾纏探針）在錯誤率與資訊量之間權衡，安全證明涵蓋所有量子力學允許的攻擊；實務漏洞多在設備（如探測器致盲），故設備無關協議以貝爾違反本身認證安全。Intercept–resend causes 25% error; the Shor–Preskill rate $1-2h(Q)$ vanishes near $Q\approx11\%$, the abort threshold.

### 詳解 9：量子感測的標準量子極限與海森堡極限 SQL versus Heisenberg limit in sensing
**題目 Problem.** 以 $N=10^4$ 個粒子估計相位，獨立粒子與糾纏態的誤差各是多少？退相干如何改變結論？Estimate phase errors for $N=10^4$ particles, independent versus entangled, and the role of decoherence.

**解 Solution.** 獨立粒子（標準量子極限）相位誤差 $\Delta\phi_{\mathrm{SQL}}\sim1/\sqrt N=1/100=0.01\ \mathrm{rad}$；最大糾纏態（海森堡極限）$\Delta\phi_{\mathrm{HL}}\sim1/N=10^{-4}\ \mathrm{rad}$，改善一百倍。判讀須加噪聲：糾纏越深，退相干越快，若單粒子退相干率為 $\gamma$，$N$ 粒子糾纏態的相干時間約縮短為 $1/(N\gamma)$ 量級；在獨立退相干噪聲下，海森堡標度一般不可維持，最佳策略是部分糾纏（壓縮態或有限糾纏深度）在增益與脆弱性之間取平衡，誤差標度回到 $1/\sqrt N$ 但常數因子改善。實務感測器（氮空位中心、原子鐘、引力波壓縮光）追求的正是這種「常數因子加穩健性」的勝利，而非漸近標度的口號。Entanglement promises a hundredfold gain at $N=10^4$, but decoherence taxes deep entanglement, so practical sensors optimise partial entanglement for robust constant-factor wins.

### 詳解 10：相干時間、閘保真度與可用電路深度 Coherence, fidelity, and usable circuit depth
**題目 Problem.** 量子位元 $T_2=100\ \mu\mathrm{s}$、雙量子位元閘時間 $20\ \mathrm{ns}$、每閘保真度 $99.9\%$，可用電路深度約多少？Given $T_2$, gate time, and fidelity, estimate usable circuit depth.

**解 Solution.** 時間預算：$T_2/(20\ \mathrm{ns})=100\times10^{-6}/20\times10^{-9}=5000$ 個閘時間。保真度預算更嚴苛：$k$ 個閘全對的機率約 $0.999^k$，$k=100$ 時約 $0.90$，$k=1000$ 時約 $0.37$，$k=5000$ 時約 $0.007$。故無糾錯時可用深度約數百個雙量子位元閘量級，保真度而非相干時間先成為瓶頸；這正是噪聲中型量子（NISQ）裝置電路淺、變分演算法受青睞、而深電路演算法（秀爾、相位估計）必須等容錯的原因。判讀方法可遷移：給定任何平台的三個數字（$T_1,T_2$、閘時間、閘保真度），先算時間預算與保真度預算，取較小者即深度上限，再與目標演算法所需深度比較——這是「優勢是否真實」的入門核算。Fidelity, not coherence time, binds first: $0.999^{1000}\approx0.37$, so uncorrected circuits are limited to hundreds of two-qubit gates.

---

## 問題五：十題之間的資源核算一致性 Consistency of the Resource Accounting

十題構成一條核算鏈：詳解 1–2 定義態與糾纏的量化，詳解 3–4 給出不可複製與糾纏交換率，詳解 5–6 比較演算法加速的種類（平方對指數、黑箱對結構），詳解 7 把物理錯誤率換算成開銷，詳解 8–9 把同一套熵與標度語言用於密碼與感測，詳解 10 則提醒所有優勢宣稱都要先過深度預算。學生自檢時應能任選一個平台數字（如 $p=3\times10^{-3}$），重算詳解 7 的碼距與開銷，並說明它如何傳播到詳解 6 的 RSA 資源估計；也能任選 $N$ 重算格羅弗查詢數與感測誤差，指出兩處 $\sqrt N$ 標度同源於振幅與機率的平方關係。The ten solutions form one accounting chain from states and entanglement through algorithms, correction overhead, cryptography, sensing, and depth budgets; tracing how one changed number propagates is the core skill.

常見錯誤有三。其一，把疊加說成「同時試所有答案」：測量只給一個結果，優勢來自干涉把正確答案振幅放大（詳解 5 的旋轉圖像）。其二，把貝爾違反說成超光速通訊：單方統計恆為完全混合（詳解 2）。其三，只報量子位元數不報錯誤率與深度：沒有 $p/p_{\mathrm{th}}$ 與保真度預算，量子位元數不構成能力宣稱（詳解 7、10）。Three common errors are calling superposition parallel trial of all answers, calling Bell violation signalling, and quoting qubit counts without error rates or depth budgets.

**自學覆核清單 Self-check list.** 不看上文獨立重算：$\langle Z\rangle$ 與 $\theta$；$S(\rho_1)$ 與 $2\sqrt2$；$804$ 次格羅弗查詢；$d=19$ 的 $p_L$ 與 $722$ 開銷；$25\%$ 與 $11\%$ 兩個 BB84 數字；$N=10^4$ 的兩種感測誤差；$0.999^{1000}$。每項應能附一句物理判讀。Recompute each headline number unaided, with one sentence of physical interpretation each.
