# PHYS 1007 — Quantum Information for Everyone 量子資訊入門

量子資訊研究如何用量子力學的規律儲存、傳送與處理資訊。它不是把普通電腦「加速到無限」，也不是神秘的心靈感應，而是一套有嚴格數學、明確限制與可驗證實驗的物理理論。本課面向一般讀者，先建立量子位元、疊加、糾纏與測量的直覺，再介紹量子閘、演算法、密碼學與糾錯，最後分辨已證實的成果、合理的工程前景與誇大的宣傳。

Quantum information studies how the laws of quantum mechanics can store, transmit, and process information. It is neither an ordinary computer made infinitely fast nor mysterious telepathy; it is a physical theory with strict mathematics, explicit limits, and testable experiments. This course first builds intuition for qubits, superposition, entanglement, and measurement, then introduces gates, algorithms, cryptography, and error correction, and finally separates established results, plausible engineering prospects, and exaggerated publicity.

學習量子資訊最容易犯的錯誤，是把「同時是 0 和 1」理解成一台機器同時試完所有答案。真正的關鍵是振幅可以帶有正負號與相位，錯誤路徑的振幅能互相抵消，正確路徑的振幅能互相加強，這種干涉才是許多量子演算法的核心。沒有精心設計的干涉，單靠疊加並不會自動帶來有用速度。

The most common mistake in learning quantum information is to interpret “both 0 and 1 at once” as a machine trying every answer simultaneously. The real key is that amplitudes can carry signs and phases, so amplitudes for wrong paths can cancel while those for useful paths reinforce; this interference lies at the heart of many quantum algorithms. Without carefully designed interference, superposition alone does not automatically produce useful speed.

本課只要求基本代數與機率，不要求先修完整的量子力學。讀者需要接受三個新習慣：第一，狀態用向量描述；第二，測量結果通常是機率性的；第三，兩個系統合併時，整體狀態未必能拆成各自獨立的狀態。只要掌握這三點，後面的閘、演算法與密碼協議便不再是口號，而能逐步計算。

This course requires only basic algebra and probability, not a prior full course in quantum mechanics. Readers need three new habits: first, states are described by vectors; second, measurement outcomes are usually probabilistic; third, when two systems are combined, the joint state need not split into independent states for each part. With those three ideas, the gates, algorithms, and cryptographic protocols that follow become things one can calculate step by step rather than slogans.

我們也會持續追問成本。量子電腦需要極低溫、精密控制、校準、讀出電子學與大量糾錯資源；量子通訊需要光源、探測器與可信的設備模型。只報量子位元數目而不報錯誤率、連通性、閘時間與可重複性，就像只報汽車引擎轉速而不報車輪是否著地，數字再大也未必代表能完成旅程。

We will also keep asking about cost. A quantum computer needs extreme cooling, precise control, calibration, readout electronics, and substantial error-correction resources; quantum communication needs light sources, detectors, and trustworthy device models. Reporting only the number of qubits without error rates, connectivity, gate times, and reproducibility is like reporting only an engine's revolutions without saying whether the wheels touch the road: a large number need not mean the journey can be completed.

## 雙語關鍵概念表 Bilingual Key Concepts

| 中文概念 | English concept | 一句定義 One-line definition |
|---|---|---|
| 量子位元 | Qubit | 具有兩個基本狀態的量子系統 A quantum system with two basis states |
| 經典位元 | Classical bit | 只能取 0 或 1 的資訊單位 An information unit taking only 0 or 1 |
| 疊加 | Superposition | 基本狀態以複數振幅線性組合 A linear combination of basis states with complex amplitudes |
| 振幅 | Amplitude | 其模平方給出測量機率的複數 A complex number whose squared modulus gives a probability |
| 相位 | Phase | 振幅在複平面上的角度 The angle of an amplitude in the complex plane |
| 測量 | Measurement | 取得結果並改變後續狀態描述 Obtaining an outcome and updating the state description |
| 玻恩規則 | Born rule | 機率等於振幅模平方 Probability equals squared amplitude modulus |
| 布洛赫球 | Bloch sphere | 單量子位元純態的幾何表示 Geometric picture of a single-qubit pure state |
| 糾纏 | Entanglement | 整體狀態不能拆成各部分獨立狀態 A joint state that cannot split into independent part states |
| 貝爾態 | Bell state | 兩個量子位元的最大糾纏態之一 A maximally entangled two-qubit state |
| 量子閘 | Quantum gate | 可逆的么正狀態變換 A reversible unitary transformation of state |
| 么正性 | Unitarity | 保持總機率與內積的性質 Preservation of total probability and inner products |
| 阿達馬閘 | Hadamard gate | 在計算基與疊加基之間轉換 Converts between computational and superposition bases |
| 受控非閘 | CNOT gate | 控制位為 1 時翻轉目標位 Flips the target when the control is 1 |
| 不可克隆 | No-cloning | 未知量子態不能被完美複製 An unknown quantum state cannot be copied perfectly |
| 退相干 | Decoherence | 與環境作用使相位關係流失 Loss of phase relations through environmental interaction |
| 量子演算法 | Quantum algorithm | 利用干涉安排振幅的計算程序 A procedure that arranges amplitudes through interference |
| 量子傅立葉變換 | Quantum Fourier transform | 提取週期結構的么正變換 A unitary transform that exposes periodic structure |
| 量子金鑰分發 | Quantum key distribution | 用量子訊號建立共享秘密金鑰 Using quantum signals to establish a shared secret key |
| 量子糾錯 | Quantum error correction | 把邏輯資訊編碼到多個物理系統 Encoding logical information across many physical systems |
| 邏輯量子位元 | Logical qubit | 由編碼保護的資訊單位 An information unit protected by an encoding |
| 表面碼 | Surface code | 二維晶格上的拓撲糾錯碼 A topological code on a two-dimensional lattice |
| 容錯閾值 | Fault-tolerance threshold | 低於它時糾錯可任意壓低錯誤 Below it, correction can suppress errors arbitrarily |
| 量子優勢 | Quantum advantage | 對某任務勝過最佳已知經典方法 Outperforming the best known classical method on a task |
| 雜訊中型量子 | NISQ | 尚無完整糾錯的中等規模裝置 Medium-scale devices without full error correction |

這張表不是要背誦的詞彙清單，而是全課的地圖。左欄的每個詞都會在後文以例子與計算重新出現；若讀到演算法時感到迷失，通常是因為忘了振幅、相位或測量其中一項。把術語連回操作定義——狀態如何寫、閘如何變、測量得到甚麼——比背誦宣傳式比喻可靠得多。

This table is not a vocabulary list to memorise but a map of the whole course. Every term on the left returns later with examples and calculations; confusion about an algorithm usually means one of amplitude, phase, or measurement has been forgotten. Tying each term back to an operational definition—how the state is written, how a gate transforms it, and what measurement yields—is far more reliable than memorising promotional metaphors.

## 五個心智模型 Five Mental Models

### 心智模型一：狀態是箭頭，測量是投影 Mental Model 1: State as Arrow, Measurement as Projection

把單個量子位元想像成一個可指向許多方向的箭頭，是有用的第一步。計算基的兩個方向記作 $|0\rangle$ 與 $|1\rangle$，一般純態寫成兩者的線性組合；係數不是機率本身，而是振幅。測量時，我們只得到其中一個標籤，得到它的機率由對應振幅的模平方決定，因此箭頭的方向同時編碼了機率與相位關係。

Imagining a single qubit as an arrow that can point in many directions is a useful first step. The two computational-basis directions are written $|0\rangle$ and $|1\rangle$, and a general pure state is a linear combination of them; the coefficients are amplitudes, not probabilities themselves. Measurement returns only one label, with probability given by the squared modulus of the corresponding amplitude, so the arrow's direction encodes both probabilities and phase relations.

$$|\psi\rangle = \alpha|0\rangle + \beta|1\rangle, \qquad |\alpha|^2 + |\beta|^2 = 1$$

箭頭比喻也有邊界。布洛赫球只完整表示單個量子位元的純態；多個量子位元的糾纏態不能畫成每人一支獨立箭頭，混合態也不在球面上。好的心智模型要同時知道它在哪裡失效，否則比喻會從扶手變成陷阱，讓人誤以為每個量子位元永遠有自己私人的狀態。

The arrow metaphor also has limits. The Bloch sphere completely represents pure states of one qubit only; an entangled state of several qubits cannot be drawn as one independent arrow per qubit, and mixed states do not lie on the sphere's surface. A good mental model must state where it fails, or the metaphor turns from a handrail into a trap that suggests every qubit always possesses its own private state.

測量不是被動地讀取預先寫好的答案。在最基本的描述中，測量前我們能預測各結果的機率，測量後則用實際得到的結果更新狀態；重複測量同一可觀測量會得到相同結果。至於這是否代表物理上的「塌縮」、知識更新或分支，屬於詮釋問題，實驗首先約束的是機率預測本身。

Measurement is not passively reading a pre-written answer. In the basic description, before measurement we predict probabilities for outcomes, and afterwards we update the state using the outcome obtained; repeating the same measurement gives the same result. Whether this represents physical collapse, an update of knowledge, or branching is an interpretive question, whereas experiments first constrain the probability predictions themselves.

### 心智模型二：干涉是計算的引擎 Mental Model 2: Interference as the Engine of Computation

量子計算像安排一場精密的合唱，而不是把所有候選答案塞進盒子搖晃。每條計算路徑帶有振幅，閘會旋轉、翻轉與耦合這些振幅；最後測量前，設計者希望錯誤答案的振幅彼此抵消、正確答案的振幅同相疊加。若只是製造均勻疊加便立刻測量，結果不過是隨機抽樣，沒有任何優勢。

Quantum computation resembles arranging a precise choir rather than stuffing all candidate answers into a box and shaking it. Each computational path carries an amplitude, gates rotate, flip, and couple those amplitudes, and before the final measurement the designer wants amplitudes for wrong answers to cancel while those for the right answer add in phase. Creating a uniform superposition and measuring immediately gives only random sampling and no advantage at all.

相位是干涉的控制旋鈕。兩個狀態即使給出相同的 0 與 1 機率，只要相對相位不同，經過阿達馬閘後便可得到完全不同的結果。這解釋了為何只看機率分布不足以描述量子態，也解釋了為何相位噪聲如此致命：它悄悄改寫了本應抵消或加強的關係。

Phase is the control knob for interference. Two states can give identical probabilities for 0 and 1 yet produce completely different results after a Hadamard gate if their relative phase differs. This explains why a probability distribution alone cannot describe a quantum state, and why phase noise is so damaging: it quietly rewrites the relations that were supposed to cancel or reinforce.

因此評估任何「量子加速」宣稱時，應先問問題結構如何被轉成干涉圖樣。質因數分解有週期結構可供量子傅立葉變換利用，搜尋問題有可標記目標的預言機，分子模擬有哈密頓量可供演化；若說不出結構在哪裡，宣稱多半只是把「量子」當作形容詞。

When evaluating any claim of quantum speedup, therefore, first ask how the problem's structure is converted into an interference pattern. Factoring has periodic structure for the quantum Fourier transform to exploit, search has an oracle that marks the target, and molecular simulation has a Hamiltonian to evolve under; if nobody can say where the structure is, the claim is probably using “quantum” as a decorative adjective.

### 心智模型三：糾纏是整體大於部分 Mental Model 3: Entanglement as Whole Beyond Parts

糾纏態的要點不是「兩個粒子心靈相通」，而是整體有確定關係、部分卻沒有獨立的純態。以貝爾態為例，單獨看任何一邊，測量結果都是隨機的；把兩邊結果放在一起比較，卻出現比任何局域隱變量模型所能允許更強的關聯。資訊存在於關係之中，而不是分別藏在兩張預先寫好的紙條裡。

The point of an entangled state is not that two particles communicate telepathically, but that the whole has definite relations while the parts have no independent pure states. In a Bell state, either side alone gives random outcomes, yet comparing the two sides reveals correlations stronger than any local hidden-variable model allows. The information resides in the relation, not separately on two pre-written slips of paper.

$$|\Phi^+\rangle = \frac{|00\rangle + |11\rangle}{\sqrt{2}}$$

糾纏不能用來傳送可用訊息，因為任何一邊的局域統計都不受另一邊選擇測量基的影響。關聯只有在雙方經經典通道交換結果後才顯現，而經典通道受光速限制。這條界線同時保護相對論，也提醒我們：量子通訊協議通常仍需要經典通訊配合，量子部分提供的是安全檢查或資源，而非瞬間傳話。

Entanglement cannot send a usable message, because neither side's local statistics depend on the other side's choice of measurement basis. The correlation appears only after the parties compare results through a classical channel, which is limited by light speed. This boundary protects relativity and also reminds us that quantum communication protocols usually still need classical communication; the quantum part supplies a security check or a resource, not instantaneous conversation.

糾纏也是資源而非裝飾。隱形傳態消耗一對糾纏粒子與兩位元經典訊息來傳送一個未知量子態；量子糾錯把邏輯資訊攤在多個物理系統的關係中；某些演算法的狀態在計算中途高度糾纏。問一台裝置「能製造多少可用的糾纏、維持多久、錯誤多少」，比只問它有多少量子位元更接近工程真相。

Entanglement is also a resource rather than decoration. Teleportation consumes an entangled pair plus two classical bits to transfer an unknown quantum state; quantum error correction spreads logical information across relations among many physical systems; and some algorithms pass through highly entangled intermediate states. Asking how much usable entanglement a device can make, for how long, and with what error comes closer to engineering truth than asking only how many qubits it has.

### 心智模型四：不可克隆與資訊的物理性 Mental Model 4: No-Cloning and Physical Information

經典檔案可以任意複製，副本與原檔完全相同；未知量子態卻不能被完美克隆。這不是技術未成熟，而是線性量子力學的定理：若機器能複製兩個不同的基本態，線性便迫使它對疊加態給出錯誤結果。已知狀態當然可以重新製備，未知狀態則不能先偷看再照抄，因為測量會擾動它。

A classical file can be copied arbitrarily, with each copy identical to the original; an unknown quantum state cannot be cloned perfectly. This is not immature technology but a theorem of linear quantum mechanics: if a machine copies two distinct basis states, linearity forces it to give the wrong result on their superposition. A known state can of course be prepared again, but an unknown state cannot be peeked at and copied, because measurement disturbs it.

不可克隆是量子密碼學的支柱之一。竊聽者若攔截量子訊號並試圖複製或測量，必然在某些基上引入可偵測的擾動；合法雙方抽查一部分結果，便能估計錯誤率並決定是否放棄金鑰。安全不是來自「量子很神秘」，而是來自可量化的擾動、錯誤率門檻與嚴格的協議分析。

No-cloning is one pillar of quantum cryptography. An eavesdropper who intercepts a quantum signal and tries to copy or measure it necessarily introduces detectable disturbance in some basis; the legitimate parties sacrifice a sample of results to estimate the error rate and decide whether to discard the key. Security comes not from quantum mystery but from quantifiable disturbance, error-rate thresholds, and rigorous protocol analysis.

同一原理也帶來工程麻煩。我們不能像經典除錯那樣複製中途狀態來檢查，也不能把量子資料做普通備份；糾錯必須在不讀出邏輯資訊的前提下提取錯誤徵兆。量子資訊因此迫使設計者重新思考備份、監測與容錯，許多經典直覺在這裡要逐項重新審查。

The same principle creates engineering trouble. We cannot copy an intermediate state for debugging as in classical computing, nor make ordinary backups of quantum data; error correction must extract error syndromes without reading out the logical information. Quantum information thus forces designers to rethink backup, monitoring, and fault tolerance, with many classical intuitions needing item-by-item re-examination.

### 心智模型五：噪聲、退相干與糾錯的競賽 Mental Model 5: The Race Among Noise, Decoherence, and Correction

量子態脆弱，不是因為它「害羞」，而是因為它會與環境糾纏。熱漲落、電磁噪聲、材料缺陷與控制誤差都會讓相位漂移或能量流失；當環境原則上能區分系統走了哪條路徑，干涉便被洗掉。退相干時間與閘時間的比值，粗略決定裝置在資訊腐壞前能做多少步操作。

Quantum states are fragile not because they are shy but because they become entangled with their environment. Thermal fluctuations, electromagnetic noise, material defects, and control errors make phases drift or energy leak away; once the environment can in principle distinguish which path the system took, interference is washed out. The ratio of coherence time to gate time roughly determines how many operations a device can perform before its information decays.

糾錯的想法是把一個邏輯量子位元編碼到許多物理量子位元中，反覆測量錯誤徵兆而不測量資料本身，再依徵兆修正。閾值定理說，只要物理錯誤率低於某個門檻，增大編碼便可把邏輯錯誤壓到任意低；但代價是大量額外量子位元、閘與即時解碼，工程規模隨之急劇上升。

Error correction encodes one logical qubit into many physical qubits, repeatedly measures error syndromes without measuring the data itself, and applies corrections based on those syndromes. The threshold theorem says that if physical error rates lie below a certain threshold, enlarging the code can suppress logical errors arbitrarily; the price is many extra qubits, gates, and real-time decoding, so the engineering scale rises sharply.

因此量子計算的發展史是三方競賽：物理學家降低錯誤與串擾，工程師擴大控制與讀出規模，理論家設計更省資源的編碼與演算法。任何只展示單一指標的新聞稿都值得追問其餘兩方，因為可用計算由最弱的一環決定，而不是由最亮眼的數字決定。

The development of quantum computing is therefore a three-way race: physicists reduce errors and crosstalk, engineers scale up control and readout, and theorists design more resource-efficient codes and algorithms. Any press release showcasing a single metric deserves questions about the other two sides, because usable computation is set by the weakest link rather than by the most eye-catching number.

```mermaid
flowchart LR
    A[問題結構 Problem structure] --> B[製備疊加 Prepare superposition]
    B --> C[閘安排振幅 Gates arrange amplitudes]
    C --> D{干涉 Interference}
    D -->|錯誤路徑抵消 Wrong paths cancel| E[低機率 Low probability]
    D -->|正確路徑加強 Right paths reinforce| F[高機率 High probability]
    F --> G[測量 Measurement]
    G --> H[經典後處理 Classical post-processing]
```

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：量子態是真實波還是知識帳本 Fundamental Disagreement 1: Real Wave or Ledger of Knowledge

支持「量子態是客觀物理實在」的一方最強論證來自貝爾實驗與製備情境相關論證：若狀態只是知識，某些看似無害的獨立性假設便會與量子預測衝突。他們認為波函數或其高維推廣描述世界本身，測量塌縮或分支是真實過程，只是我們尚未找到最終的動力學或本體圖像。

The strongest argument for treating the quantum state as objective physical reality comes from Bell experiments and preparation-contextuality arguments: if the state were mere knowledge, certain seemingly harmless independence assumptions would conflict with quantum predictions. On this view the wavefunction, or its higher-dimensional generalisation, describes the world itself, and measurement collapse or branching is a real process whose final dynamics or ontology we have not yet found.

支持「量子態是知識或期望的帳本」的一方最強論證是它隨觀察者資訊更新而改變，且糾纏態活在組態空間而非普通三維空間。他們指出所有實驗直接檢驗的是結果機率，量子貝葉斯等詮釋能用主觀機率與一致性規範重建形式體系，無需假設一股看不見的波在測量瞬間跨越空間塌縮。

The strongest argument for treating the quantum state as a ledger of knowledge or expectations is that it changes when an observer's information changes, and entangled states live in configuration space rather than ordinary three-dimensional space. Supporters note that experiments directly test outcome probabilities, and interpretations such as quantum Bayesianism can reconstruct the formalism from subjective probability and consistency norms without positing an invisible wave collapsing across space at measurement.

這場分歧目前不改變量子位元的工程設計，因為各詮釋在已檢驗範圍內給出相同預測；但它影響研究者如何尋找量子力學與重力的統一，也影響公眾敘事。誠實的說法是：形式體系極成功，測量問題的最終本體解釋仍開放，任何宣稱「科學已證明意識造成塌縮」都超出證據。

This disagreement does not currently change qubit engineering, because the interpretations agree on predictions in tested regimes; but it shapes how researchers seek a union of quantum mechanics with gravity and how the subject is narrated publicly. The honest statement is that the formalism is extraordinarily successful while the final ontological account of measurement remains open, and any claim that science has proved consciousness causes collapse goes beyond the evidence.

### 根本分歧二：量子優勢已到來還是任務挑選的把戲 Fundamental Disagreement 2: Quantum Advantage Arrived or Cherry-Picked Tasks

主張量子優勢已經到來的一方最強證據是隨機電路取樣等實驗：裝置在數分鐘內產生的樣本分布，據估計需要經典超級電腦極長時間才能以同等保真度模擬。他們強調這是物理裝置首次在明確定義的計算任務上越過經典模擬的實際邊界，即使任務本身沒有商業用途，里程碑仍然真實。

The strongest evidence for those claiming quantum advantage has arrived comes from experiments such as random circuit sampling: sample distributions produced by a device in minutes would, by estimate, take classical supercomputers extremely long to simulate at equal fidelity. They stress that a physical device crossed the practical boundary of classical simulation on a precisely defined computational task for the first time, and the milestone is real even if the task has no commercial use.

質疑一方最強論證是經典模擬方法一直在進步，張量網絡等技巧已多次縮小宣稱的差距，而且取樣任務的驗證本身依賴模型假設。他們認為有意義的優勢應包含輸入輸出成本、錯誤率與可重複性，並在人們真正關心的問題上勝過最佳經典演算法，否則「霸權」一詞只是行銷而非科學結論。

The strongest counter-argument is that classical simulation keeps improving, with techniques such as tensor networks repeatedly narrowing claimed gaps, and verification of sampling tasks itself relies on modelling assumptions. Sceptics argue that meaningful advantage must include input and output costs, error rates, and reproducibility, and must beat the best classical algorithm on problems people actually care about; otherwise “supremacy” is marketing rather than a scientific conclusion.

雙方其實同意一件事：優勢不是單一時刻的王冠，而是逐任務、逐成本核算的比較。對一般讀者最實用的態度，是把每次宣稱拆成四問：任務是甚麼、經典對手是誰、總成本如何計算、結果能否獨立驗證。能回答四問的宣稱值得認真看待，迴避四問的宣稱只值得當廣告。

Both sides actually agree on one point: advantage is not a crown won at a single moment but a task-by-task comparison with full cost accounting. The most useful attitude for general readers is to split every claim into four questions: what is the task, who is the classical competitor, how is total cost counted, and can the result be independently verified? Claims answering all four deserve serious attention; claims evading them deserve to be treated as advertising.

### 根本分歧三：先擴大雜訊裝置還是先攻容錯 Fundamental Disagreement 3: Scale Noisy Devices First or Attack Fault Tolerance First

主張先擴大雜訊中型量子裝置的一方最強論證是，化學變分演算法與最佳化啟發法可能在完整糾錯到來前便找到有用答案，而且真實裝置的回饋能加速硬體學習。他們把這條路比作早期航空：先飛起來、收集數據、迭代設計，不必等到噴射客機的可靠性才開始探索天空。

The strongest argument for scaling noisy intermediate-scale devices first is that variational chemistry algorithms and optimisation heuristics might find useful answers before full error correction arrives, and feedback from real devices accelerates hardware learning. Supporters compare this path to early aviation: fly first, gather data, and iterate the design rather than waiting for jet-airliner reliability before exploring the sky.

主張優先攻容錯的一方最強論證是，雜訊會隨電路深度指數累積，許多變分方法面臨梯度消失與經典競爭，且沒有糾錯便難以保證答案品質。他們認為表面碼等路線雖昂貴，卻有閾值定理保證可擴展性；把資源投入降低物理錯誤與即時解碼，才是通往大規模可靠計算的唯一已知道路。

The strongest argument for prioritising fault tolerance is that noise accumulates exponentially with circuit depth, many variational methods face vanishing gradients and classical competition, and without correction answer quality is hard to guarantee. Supporters argue that routes such as the surface code are expensive but backed by the threshold theorem's guarantee of scalability, and investing in lower physical errors and real-time decoding is the only known road to large reliable computation.

現實發展是兩條路並行且互相借力：糾錯實驗本身需要中型裝置，雜訊裝置的校準技術也服務於邏輯量子位元。分歧真正影響的是投資比例與宣傳誠實度——把探索性裝置說成即將取代經典電腦，與把容錯說成遙不可及而放棄，都是對證據的扭曲。

In reality the two paths proceed in parallel and lend each other strength: error-correction experiments themselves need medium-scale devices, and calibration techniques from noisy devices serve logical qubits too. The disagreement really affects investment proportions and honesty in publicity—presenting exploratory devices as about to replace classical computers, or dismissing fault tolerance as hopeless, both distort the evidence.

```mermaid
stateDiagram-v2
    [*] --> 製備 Prepared
    製備 Prepared --> 疊加 Superposition: Hadamard
    疊加 Superposition --> 糾纏 Entangled: CNOT
    糾纏 Entangled --> 演化 Evolved: gates
    演化 Evolved --> 測量 Measured: Born rule
    測量 Measured --> 經典結果 Classical outcome
    經典結果 Classical outcome --> [*]
```

## 十個深度問題 Ten Deep Questions

1. 為甚麼疊加本身不帶來速度，干涉才是關鍵？
   Why does superposition alone give no speedup, and why is interference the key?
2. 糾纏關聯為何強於局域隱變量模型，卻仍不能傳送訊息？
   Why are entangled correlations stronger than local hidden-variable models yet unable to send messages?
3. 相對相位在哪些實驗中可被觀測，又如何被噪聲破壞？
   In which experiments is relative phase observable, and how does noise destroy it?
4. 量子閘為何必須是么正的，這對演算法設計有何限制？
   Why must quantum gates be unitary, and how does that constrain algorithm design?
5. Shor 演算法把分解問題轉成了甚麼週期問題？
   Into what period-finding problem does Shor's algorithm convert factoring?
6. Grover 搜尋的二次加速在甚麼成本模型下才成立？
   Under what cost model does Grover search's quadratic speedup hold?
7. 量子金鑰分發的安全證明依賴哪些設備與協議假設？
   Which device and protocol assumptions do quantum key distribution security proofs rely on?
8. 表面碼為何需要許多物理量子位元才能保護一個邏輯量子位元？
   Why does the surface code need many physical qubits to protect one logical qubit?
9. 不同硬體平台在相干時間、閘速度與連通性上如何取捨？
   How do hardware platforms trade off coherence time, gate speed, and connectivity?
10. 如何分辨真正的量子優勢宣稱與挑選任務的行銷？
    How can one distinguish a genuine quantum-advantage claim from cherry-picked marketing?

這十題不是考試題，而是閱讀任何量子新聞時的檢查清單。能用自己的話回答前四題，代表已掌握形式體系的骨架；能回答中間四題，代表理解演算法與協議如何把骨架變成應用；能回答最後兩題，則具備評估產業宣稱的判斷力。後面的深入探討與詳解正是逐題拆解的工具。

These ten questions are not an exam but a checklist for reading any quantum news. Answering the first four in one's own words means grasping the skeleton of the formalism; answering the middle four means understanding how algorithms and protocols turn that skeleton into applications; answering the last two means having the judgement to evaluate industry claims. The deep dives and worked solutions that follow are tools for taking them apart one by one.

## 深入探討一 Deep Dive 1: 量子位元與量子閘 Qubits and Gates

單量子位元閘是布洛赫球上的旋轉：Pauli X 相當於經典非閘，Z 改變相對相位，Hadamard 把計算基轉到疊加基。這些閘都可逆，因為么正變換保持向量長度與內積；經典的與閘、或閘會丟失輸入資訊，不能直接搬進量子電路，必須改寫成保留額外位元的可逆形式。

Single-qubit gates are rotations on the Bloch sphere: Pauli X acts like a classical NOT, Z changes relative phase, and Hadamard converts the computational basis to a superposition basis. All these gates are reversible because unitary transformations preserve vector length and inner products; classical AND and OR gates discard input information and cannot be moved directly into a quantum circuit, but must be rewritten in reversible forms that keep extra bits.

$$H = \frac{1}{\sqrt{2}}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}, \qquad H|0\rangle = \frac{|0\rangle + |1\rangle}{\sqrt{2}}$$

雙量子位元閘提供糾纏能力，受控非閘是最常見的例子：控制位為 1 時翻轉目標位，控制位處於疊加時便產生糾纏。{Hadamard、T 閘、受控非閘} 這類集合是通用的，意思是任意么正變換都能被足夠長的序列任意逼近；通用不代表便宜，逼近精度與電路深度之間有真實成本。

Two-qubit gates provide entangling power, with CNOT the most common example: it flips the target when the control is 1, and produces entanglement when the control is in superposition. Sets such as {Hadamard, T, CNOT} are universal, meaning any unitary can be approximated arbitrarily well by a sufficiently long sequence; universal does not mean cheap, because approximation accuracy and circuit depth carry real costs.

真實裝置上的閘不是抽象矩陣，而是微波脈衝、雷射脈衝或電壓波形。校準漂移、串擾與頻率碰撞都會使實際操作偏離理想矩陣，因此工程師報告閘保真度時必須說明測量方法與同時操作條件。只在孤立單閘上測得的高保真度，未必能在擁擠的大電路中維持。

On real devices a gate is not an abstract matrix but a microwave pulse, laser pulse, or voltage waveform. Calibration drift, crosstalk, and frequency collisions make the actual operation deviate from the ideal matrix, so engineers reporting gate fidelity must state the measurement method and simultaneous-operation conditions. High fidelity measured on an isolated single gate need not survive in a crowded large circuit.

```mermaid
sequenceDiagram
    participant C as 控制位 Control
    participant T as 目標位 Target
    C->>C: Hadamard 製備疊加
    C->>T: CNOT 耦合
    Note over C,T: 結果為貝爾態 Bell state
    C->>C: 測量 Measure
    T->>T: 測量 Measure
    Note over C,T: 結果相同但各自隨機 Same outcome, each random
```

## 深入探討二 Deep Dive 2: 糾纏與貝爾不等式 Entanglement and Bell Inequalities

貝爾不等式把一個哲學問題變成可測量的數字：若世界由局域隱變量描述、測量選擇與隱變量獨立，則某種關聯組合的絕對值不能超過 2。量子力學對糾纏態預測最高可達 $2\sqrt{2}$，數十年實驗在封堵漏洞後支持量子預測。這不證明「一切相連」，只排除一類明確的局域實在模型。

Bell inequalities turn a philosophical question into a measurable number: if the world were described by local hidden variables independent of measurement choices, a certain combination of correlations could not exceed 2 in absolute value. Quantum mechanics predicts up to $2\sqrt{2}$ for entangled states, and decades of loophole-closing experiments support the quantum prediction. This does not prove that everything is connected; it rules out one precise class of local-realist models.

$$|S| = |E(a,b) - E(a,b') + E(a',b) + E(a',b')| \leq 2 \quad \text{classical}, \qquad |S|_{\max}^{\text{QM}} = 2\sqrt{2}$$

糾纏的種類不止貝爾態。三粒子 GHZ 態的關聯對粒子遺失非常脆弱，W 態則在失去一個粒子後仍保留部分糾纏；這種差異在網路設計中有實際後果。選擇哪種糾纏資源，取決於遺失率、測量方式與協議容錯需求，而不是哪個名字聽起來更厲害。

Entanglement comes in more kinds than Bell states. Correlations in the three-particle GHZ state are very fragile to particle loss, whereas the W state retains some entanglement after losing one particle; this difference has practical consequences in network design. Which entangled resource to choose depends on loss rates, measurement methods, and protocol fault-tolerance needs, not on which name sounds more impressive.

糾纏蒸餾與交換是量子網路的工具：蒸餾用多對噪聲糾纏換取較少但較純的糾纏，交換把兩段短距離糾纏接成長距離糾纏。兩者都消耗資源且成功率有限，因此「量子互聯網」不是把光纖換個名字，而是需要中繼器、記憶體與協議棧的長期工程。

Entanglement distillation and swapping are tools for quantum networks: distillation trades many noisy pairs for fewer purer ones, and swapping joins two short-distance entangled links into a longer one. Both consume resources and succeed only probabilistically, so a quantum internet is not fibre optics with a new name but a long-term engineering programme needing repeaters, memories, and a protocol stack.

## 深入探討三 Deep Dive 3: 量子演算法 Quantum Algorithms

Shor 演算法的洞見是把質因數分解化約為尋找週期：選一個與待分解數互質的底，函數 $a^x \bmod N$ 的週期能揭露因數。量子傅立葉變換讓不同 $x$ 的振幅在週期相關的頻率上相長干涉，於是測量給出週期的線索。加速來自問題結構與干涉的配合，而不是同時試完所有因數。

The insight of Shor's algorithm is reducing factoring to period finding: choose a base coprime to the number to be factored, and the period of $a^x \bmod N$ reveals factors. The quantum Fourier transform makes amplitudes for different $x$ interfere constructively at period-related frequencies, so measurement yields clues to the period. The speedup comes from problem structure cooperating with interference, not from trying all factors at once.

Grover 演算法處理無結構搜尋：預言機標記目標、擴散操作放大其振幅，重複約 $\sqrt{N}$ 次後測量大機率得到目標。這是二次加速而非指數加速，且預言機的建造成本、資料載入成本都必須計入。把資料庫載入量子態若需要線性時間，整體優勢可能消失，這是許多應用宣稱最容易藏成本的地方。

Grover's algorithm handles unstructured search: an oracle marks the target, a diffusion operation amplifies its amplitude, and after about $\sqrt{N}$ repetitions measurement yields the target with high probability. This is a quadratic rather than exponential speedup, and oracle construction plus data-loading costs must be counted. If loading a database into a quantum state takes linear time, the overall advantage may vanish, which is where many application claims most easily hide costs.

變分量子本徵求解器把化學問題拆成量子裝置製備試探態、經典電腦最佳化參數的混合迴路。它的吸引力是電路較淺，風險是最佳化景觀可能平坦、測量次數龐大，且經典方法也在進步。評估化學模擬宣稱時，要問分子大小、精度目標、測量預算與最佳經典對手，四者缺一不可。

The variational quantum eigensolver splits a chemistry problem into a hybrid loop where the quantum device prepares trial states and a classical computer optimises parameters. Its attraction is shallower circuits; its risks are flat optimisation landscapes, enormous measurement counts, and improving classical methods. Evaluating a chemistry-simulation claim requires asking about molecule size, accuracy target, measurement budget, and the best classical competitor—all four, without exception.

```mermaid
graph TD
    A[量子演算法 Quantum algorithms] --> B[週期結構 Period structure]
    A --> C[搜尋放大 Search amplification]
    A --> D[哈密頓模擬 Hamiltonian simulation]
    A --> E[變分混合 Variational hybrid]
    B --> F[Shor 分解 Factoring]
    C --> G[Grover 二次加速 Quadratic speedup]
    D --> H[化學與材料 Chemistry and materials]
    E --> I[VQE 與 QAOA]
    F --> J[威脅 RSA Threatens RSA]
    G --> K[對稱金鑰需加長 Longer symmetric keys]
```

## 深入探討四 Deep Dive 4: 密碼學與量子金鑰分發 Cryptography and Quantum Key Distribution

量子計算對密碼學的威脅分兩類。Shor 演算法威脅 RSA 與橢圓曲線等公開金鑰系統，因為它們的安全性建立在分解或離散對數的困難上；Grover 演算法只把對稱金鑰的搜尋成本開平方根，加長金鑰即可補償。後量子密碼學則在經典電腦上使用抗量子攻擊的數學問題，是目前遷移的主力路線。

The quantum threat to cryptography falls into two classes. Shor's algorithm threatens public-key systems such as RSA and elliptic curves, whose security rests on the difficulty of factoring or discrete logarithms; Grover's algorithm only square-roots the search cost for symmetric keys, which longer keys can compensate. Post-quantum cryptography instead uses mathematical problems resistant to quantum attack on classical computers and is currently the main migration route.

BB84 協議讓雙方隨機選基傳送與測量單光子，事後公開比對基的選擇、保留一致的部分，再抽查錯誤率。竊聽者不知道正確的基，攔截測量會在約四分之一的保留位上引入錯誤，錯誤率過高時雙方放棄金鑰。安全性來自不可克隆與測量擾動，但實作漏洞——如探測器被強光控制——曾在真實系統中被演示，設備模型與證明同等重要。

The BB84 protocol has the parties send and measure single photons in randomly chosen bases, then publicly compare basis choices, keep the matching portion, and sample the error rate. An eavesdropper who does not know the right basis introduces errors in about a quarter of the kept bits by intercepting and measuring, and the parties discard the key if the error rate is too high. Security comes from no-cloning and measurement disturbance, but implementation loopholes—such as detectors controlled by bright light—have been demonstrated in real systems, so the device model matters as much as the proof.

因此「量子密碼不可破解」是錯誤的簡化。正確說法是：在明確的物理與設備假設下，協議的安全性可被證明，且竊聽會留下統計痕跡；假設被違反時，保證隨之失效。這與經典密碼學依賴計算困難假設不同，但同樣要求誠實列出假設，而不是把「量子」當作免檢標籤。

“Quantum cryptography is unbreakable” is therefore a false simplification. The correct statement is that under explicit physical and device assumptions, protocol security can be proved and eavesdropping leaves statistical traces; when assumptions are violated, the guarantee fails with them. This differs from classical cryptography's reliance on computational hardness assumptions, but equally demands honestly listing assumptions rather than treating “quantum” as an exemption label.

```mermaid
flowchart TD
    A[Alice 隨機選基 Random basis] --> B[傳送單光子 Send photon]
    B --> C[Bob 隨機選基測量 Measure in random basis]
    C --> D[公開比對基 Compare bases publicly]
    D --> E{基一致 Bases match?}
    E -->|否 No| F[丟棄 Discard]
    E -->|是 Yes| G[保留並抽查錯誤 Keep and sample errors]
    G --> H{錯誤率夠低 Low error?}
    H -->|是 Yes| I[糾錯與隱私放大 Error correction and privacy amplification]
    H -->|否 No| J[放棄金鑰 Abort key]
    I --> K[共享秘密金鑰 Shared secret key]
```

## 深入探討五 Deep Dive 5: 糾錯、硬體與炒作分辨 Error Correction, Hardware, and Hype

表面碼把邏輯資訊編碼在二維晶格的關係中，反覆測量相鄰量子位元的校驗子來定位錯誤。它的吸引力是只需近鄰耦合且閾值相對寬容，代價是每個邏輯量子位元需要許多物理量子位元，比例取決於物理錯誤率與目標邏輯錯誤率。「一千個物理換一個邏輯」是特定假設下的數量級估計，不是自然常數。

The surface code encodes logical information in relations across a two-dimensional lattice and repeatedly measures neighbouring-qubit checks to locate errors. Its attraction is needing only nearest-neighbour coupling with a relatively forgiving threshold; its cost is many physical qubits per logical qubit, with the ratio depending on physical error rates and the target logical error rate. “A thousand physical per logical” is an order-of-magnitude estimate under specific assumptions, not a constant of nature.

硬體平台各有取捨。超導量子位元閘快、可微影製造，但需極低溫且相干較短；離子阱相干長、保真度高，但閘較慢且擴展控制複雜；光子在室溫傳播快，卻難以確定性地互相作用；中性原子陣列規模大，控制與讀出仍在成熟中。沒有平台在所有指標上勝出，比較時必須同時看錯誤率、速度、連通性與製造良率。

Hardware platforms each trade off differently. Superconducting qubits have fast gates and lithographic fabrication but need extreme cooling and have shorter coherence; ion traps offer long coherence and high fidelity but slower gates and complex scaling of control; photons travel fast at room temperature yet interact only with difficulty deterministically; neutral-atom arrays reach large sizes while control and readout mature. No platform wins on every metric, and comparisons must weigh error rate, speed, connectivity, and fabrication yield together.

分辨炒作的實用方法是追問分母。宣稱「量子位元數翻倍」要問錯誤率是否維持；宣稱「速度提升百倍」要問經典基準是否最佳、輸入輸出是否計入；宣稱「已破解加密」要問分解的是幾位元的數、用了多少資源、是否用了針對小數字的捷徑。科學進展通常以受控比較呈現，炒作則以形容詞呈現。

A practical way to detect hype is to ask for the denominator. A claim that qubit counts doubled should prompt questions about whether error rates held; a claim of hundredfold speed should prompt questions about whether the classical baseline was optimal and input-output counted; a claim of broken encryption should prompt questions about how many bits were factored, with what resources, and whether small-number shortcuts were used. Scientific progress is usually presented through controlled comparisons, hype through adjectives.

```mermaid
mindmap
  root((量子資訊 Quantum Information))
    狀態 States
      疊加 Superposition
      相位 Phase
      糾纏 Entanglement
    操作 Operations
      單閘 Single gates
      雙閘 Two-qubit gates
      測量 Measurement
    應用 Applications
      演算法 Algorithms
      金鑰分發 Key distribution
      模擬 Simulation
    工程 Engineering
      退相干 Decoherence
      糾錯 Error correction
      硬體 Hardware
    判斷 Judgement
      成本核算 Cost accounting
      經典基準 Classical baseline
      可驗證性 Verifiability
```

## 詳解與計算 Worked Solutions and Calculations

### 詳解 1：疊加的機率計算 Solution 1: Probabilities in Superposition

設狀態為 $|\psi\rangle = \frac{\sqrt{3}}{2}|0\rangle + \frac{1}{2}|1\rangle$。玻恩規則給出測得 0 的機率為 $|\sqrt{3}/2|^2 = 3/4$，測得 1 的機率為 $|1/2|^2 = 1/4$，兩者相加為 1，符合歸一化。注意振幅 $\sqrt{3}/2 \approx 0.866$ 本身不是機率；把振幅直接當機率是初學者最常見的計算錯誤。

Let the state be $|\psi\rangle = \frac{\sqrt{3}}{2}|0\rangle + \frac{1}{2}|1\rangle$. The Born rule gives probability $|\sqrt{3}/2|^2 = 3/4$ for outcome 0 and $|1/2|^2 = 1/4$ for outcome 1, summing to 1 as normalisation requires. Note that the amplitude $\sqrt{3}/2 \approx 0.866$ is not itself a probability; treating amplitudes directly as probabilities is the most common beginner's calculation error.

若重複製備並測量 400 次，期望約 300 次得到 0、100 次得到 1，實際次數會有統計漲落，標準差約為 $\sqrt{400 \times 0.75 \times 0.25} \approx 8.7$ 次。單次結果不能驗證機率，量子力學的預測本質上是對大量重複實驗的統計陳述，這一點在評估小樣本宣稱時尤其重要。

If the state is prepared and measured 400 times, we expect about 300 zeros and 100 ones, with statistical fluctuations whose standard deviation is about $\sqrt{400 \times 0.75 \times 0.25} \approx 8.7$ counts. A single outcome cannot verify a probability; quantum predictions are inherently statistical statements about many repetitions, which matters especially when evaluating small-sample claims.

### 詳解 2：相位與干涉 Solution 2: Phase and Interference

比較 $|+\rangle = (|0\rangle + |1\rangle)/\sqrt{2}$ 與 $|-\rangle = (|0\rangle - |1\rangle)/\sqrt{2}$。兩者在計算基測量下都給出 0 與 1 各半的機率，看似相同；但對兩者施加 Hadamard 閘，前者回到 $|0\rangle$、後者變成 $|1\rangle$，測量結果完全確定且相反。相對相位的正負號因此是可觀測的物理資訊，不是記帳習慣。

Compare $|+\rangle = (|0\rangle + |1\rangle)/\sqrt{2}$ with $|-\rangle = (|0\rangle - |1\rangle)/\sqrt{2}$. Both give fifty-fifty outcomes in the computational basis and look identical, yet applying a Hadamard gate returns the first to $|0\rangle$ and turns the second into $|1\rangle$, giving certain and opposite measurement results. The sign of the relative phase is thus observable physical information, not a bookkeeping convention.

$$H|+\rangle = |0\rangle, \qquad H|-\rangle = |1\rangle$$

這個小計算是所有干涉演算法的縮影：先把相位差編碼進狀態，再用基變換把相位差轉成機率差。退相干之所以致命，正是因為它隨機化相對相位，使本應完全抵消的路徑只剩部分抵消，確定性結果退化成噪聲。

This small calculation is every interference algorithm in miniature: first encode a phase difference into the state, then use a basis change to convert phase difference into probability difference. Decoherence is damaging precisely because it randomises relative phase, so paths that should cancel completely cancel only partially and certain outcomes degrade into noise.

### 詳解 3：貝爾態的關聯與不可傳訊 Solution 3: Bell Correlations and No Signalling

貝爾態 $|\Phi^+\rangle = (|00\rangle + |11\rangle)/\sqrt{2}$ 在計算基測量下，兩邊同為 0 的機率是 $1/2$、同為 1 的機率是 $1/2$、結果不同的機率是 0。單看任何一邊，0 與 1 各半；關聯只在比較兩邊時出現。這正是「整體有秩序、部分隨機」的具體數字版本。

Measuring the Bell state $|\Phi^+\rangle = (|00\rangle + |11\rangle)/\sqrt{2}$ in the computational basis, both sides give 0 with probability $1/2$, both give 1 with probability $1/2$, and differing outcomes have probability 0. Either side alone is fifty-fifty; the correlation appears only when the sides are compared. This is the concrete numerical version of order in the whole with randomness in the parts.

若 Alice 改測量基，她的局域統計仍是各半，Bob 的局域統計也不變，因此 Bob 無法從自己的結果推斷 Alice 的選擇。CHSH 組合在最佳角度下達到 $2\sqrt{2} \approx 2.828$，超過經典上限 2；超出的部分證明關聯不能由局域隱變量解釋，但局域統計不變又保證它不能傳訊，兩件事同時成立。

If Alice changes her measurement basis, her local statistics remain fifty-fifty and Bob's local statistics are unchanged, so Bob cannot infer Alice's choice from his own results. The CHSH combination reaches $2\sqrt{2} \approx 2.828$ at optimal angles, exceeding the classical bound of 2; the excess proves the correlations admit no local hidden-variable explanation, while unchanged local statistics guarantee no signalling, and both facts hold simultaneously.

### 詳解 4：用 CNOT 製造糾纏 Solution 4: Creating Entanglement with CNOT

從 $|00\rangle$ 出發，先對第一個量子位元施加 Hadamard，得到 $(|0\rangle + |1\rangle)|0\rangle/\sqrt{2} = (|00\rangle + |10\rangle)/\sqrt{2}$。再以第一個為控制、第二個為目標施加 CNOT，$|10\rangle$ 變成 $|11\rangle$，結果正是貝爾態 $(|00\rangle + |11\rangle)/\sqrt{2}$。兩個閘便把乘積態變成最大糾纏態，這是量子電路最基本的糾纏製備程序。

Starting from $|00\rangle$, apply Hadamard to the first qubit to obtain $(|0\rangle + |1\rangle)|0\rangle/\sqrt{2} = (|00\rangle + |10\rangle)/\sqrt{2}$. Then apply CNOT with the first qubit as control and the second as target, turning $|10\rangle$ into $|11\rangle$ and producing exactly the Bell state $(|00\rangle + |11\rangle)/\sqrt{2}$. Two gates convert a product state into a maximally entangled state, the most basic entanglement-preparation procedure in quantum circuits.

為何結果不能寫成兩個單量子位元狀態的乘積？假設它等於 $(a|0\rangle + b|1\rangle)(c|0\rangle + d|1\rangle)$，展開後 $|01\rangle$ 與 $|10\rangle$ 的係數 $ad$ 與 $bc$ 必須為零，但 $|00\rangle$ 與 $|11\rangle$ 的係數 $ac$ 與 $bd$ 又必須非零，兩者矛盾。這個代數矛盾就是糾纏的定義在起作用，不需要任何神秘語言。

Why can the result not be written as a product of two single-qubit states? If it equalled $(a|0\rangle + b|1\rangle)(c|0\rangle + d|1\rangle)$, expanding would force the coefficients $ad$ and $bc$ of $|01\rangle$ and $|10\rangle$ to vanish while $ac$ and $bd$ for $|00\rangle$ and $|11\rangle$ must be nonzero, which is contradictory. This algebraic contradiction is the definition of entanglement at work, requiring no mysterious language.

### 詳解 5：Grover 搜尋的迭代次數 Solution 5: Grover Iteration Count

設搜尋空間有 $N = 16$ 個項目、其中 1 個是目標。初始均勻疊加中目標振幅為 $1/\sqrt{16} = 1/4$，對應角度 $\theta = \arcsin(1/4) \approx 0.253$ 弧度。每輪 Grover 迭代把角度推進 $2\theta$，最佳輪數約為 $\pi/(4\theta) - 1/2 \approx 2.6$，取 3 輪。經典隨機搜尋平均需試約 8 次，量子方法用 3 次預言機呼叫便達到高成功率。

Suppose the search space has $N = 16$ items with one target. In the initial uniform superposition the target amplitude is $1/\sqrt{16} = 1/4$, corresponding to angle $\theta = \arcsin(1/4) \approx 0.253$ radians. Each Grover iteration advances the angle by $2\theta$, so the optimal count is about $\pi/(4\theta) - 1/2 \approx 2.6$, rounded to 3 iterations. Classical random search needs about 8 trials on average, while the quantum method reaches high success probability with 3 oracle calls.

三輪後的成功機率為 $\sin^2(7\theta) = \sin^2(1.77) \approx 0.96$。若貪心多做幾輪，角度越過 $\pi/2$ 後成功機率反而下降，這叫過度旋轉；Grover 演算法因此需要事先知道目標數量的估計。二次加速的含義是呼叫次數約 $\sqrt{N}$ 而非 $N$，但每次呼叫的實際成本仍要誠實計算。

After three iterations the success probability is $\sin^2(7\theta) = \sin^2(1.77) \approx 0.96$. Greedily adding more iterations pushes the angle past $\pi/2$ and the success probability falls, an effect called over-rotation, so Grover's algorithm needs an estimate of the number of targets in advance. Quadratic speedup means the call count scales as $\sqrt{N}$ rather than $N$, but the real cost of each call must still be counted honestly.

```mermaid
timeline
    title 量子資訊里程碑 Milestones
    1982 : 不可克隆 No-cloning
    1984 : BB84 協議 BB84 protocol
    1993 : 隱形傳態 Teleportation
    1994 : Shor 演算法 Shor algorithm
    1996 : Grover 搜尋 Grover search
    2019 : 隨機電路取樣 Random circuit sampling
    2024 : 糾錯持續進展 Error-correction progress
```

### 詳解 6：Shor 演算法分解 15 Solution 6: Factoring 15 with Shor's Algorithm

要分解 $N = 15$，選底數 $a = 7$，計算 $7^x \bmod 15$：$x = 1, 2, 3, 4$ 時依序得到 7、4、13、1，之後重複，週期 $r = 4$。因為 $r$ 是偶數且 $7^{r/2} = 49 \equiv 4 \pmod{15}$ 不等於 $-1$，計算 $\gcd(7^2 - 1, 15) = \gcd(48, 15) = 3$ 與 $\gcd(7^2 + 1, 15) = \gcd(50, 15) = 5$，得到因數 3 與 5。

To factor $N = 15$, choose base $a = 7$ and compute $7^x \bmod 15$: for $x = 1, 2, 3, 4$ the values are 7, 4, 13, 1, after which they repeat, so the period is $r = 4$. Since $r$ is even and $7^{r/2} = 49 \equiv 4 \pmod{15}$ is not $-1$, computing $\gcd(7^2 - 1, 15) = \gcd(48, 15) = 3$ and $\gcd(7^2 + 1, 15) = \gcd(50, 15) = 5$ yields the factors 3 and 5.

量子部分負責在 $N$ 很大時有效率地找週期：製備 $x$ 的疊加、計算 $a^x \bmod N$ 到第二暫存器、用量子傅立葉變換把週期轉成可測量的頻率峰。經典最佳分解方法的成本隨位數超多項式增長，Shor 方法則是多項式；這正是它威脅 RSA 的原因，也是為何需要大規模容錯裝置才能對真實金鑰構成威脅。

The quantum part finds the period efficiently when $N$ is large: prepare a superposition over $x$, compute $a^x \bmod N$ into a second register, and use the quantum Fourier transform to convert the period into measurable frequency peaks. The best classical factoring methods cost superpolynomially in the number of bits while Shor's method is polynomial; this is exactly why it threatens RSA and why a large fault-tolerant device would be needed to threaten real keys.

### 詳解 7：BB84 的竊聽錯誤率 Solution 7: Eavesdropping Error Rate in BB84

假設 Eve 攔截每個光子、隨機選基測量再重發。她的基有一半機會與 Alice 相同，此時不引入錯誤；另一半機會選錯基，重發的狀態在 Alice 與 Bob 的正確基下給出隨機結果，其中一半出錯。總錯誤率因此是 $\frac{1}{2} \times \frac{1}{2} = \frac{1}{4}$，即保留位中約 25% 出錯，遠高於正常裝置的低錯誤率，雙方抽查便能發現。

Suppose Eve intercepts every photon, measures in a random basis, and resends. Her basis matches Alice's half the time, introducing no error; half the time she chooses wrongly, and the resent state gives random results in Alice and Bob's correct basis, half of them wrong. The total error rate is therefore $\frac{1}{2} \times \frac{1}{2} = \frac{1}{4}$, about 25% of kept bits, far above a normal device's low error rate, so sampling reveals her.

篩選效率也可計算：Alice 與 Bob 各隨機選兩基之一，基一致的機率是 $1/2$，所以傳送 2000 個光子平均保留約 1000 個原始位，再扣除抽查與糾錯消耗後才是可用金鑰。協議設計的藝術在於平衡金鑰率與安全邊際，而不是把每個光子都變成金鑰。

Sifting efficiency is also calculable: Alice and Bob each choose randomly between two bases, matching with probability $1/2$, so sending 2000 photons keeps about 1000 raw bits on average, from which sampling and error-correction costs are subtracted before usable key remains. Protocol design is the art of balancing key rate against security margin, not turning every photon into key.

### 詳解 8：相干時間與電路深度 Solution 8: Coherence Time and Circuit Depth

設相干時間 $T_2 = 100\,\mu\text{s}$、每閘需時 $100\,\text{ns}$，粗略可執行的閘數上限是 $100\,\mu\text{s} / 100\,\text{ns} = 1000$ 閘。這只是數量級估計：不同閘時間不同，閒置量子位元也在退相干，讀出與重置同樣耗時。離子阱的 $T_2$ 可長得多但閘慢，超導裝置閘快但 $T_2$ 較短，比值才是公平比較的起點。

With coherence time $T_2 = 100\,\mu\text{s}$ and gate time $100\,\text{ns}$, the rough upper limit on gates is $100\,\mu\text{s} / 100\,\text{ns} = 1000$ gates. This is only an order-of-magnitude estimate: gates take different times, idle qubits also decohere, and readout plus reset consume time too. Ion traps can have much longer $T_2$ but slower gates, while superconducting devices have fast gates and shorter $T_2$, so the ratio is the fair starting point for comparison.

錯誤累積更嚴苛：若每閘成功率是 99.9%，1000 閘後整體成功率約 $0.999^{1000} \approx 0.37$，不到四成。若要做百萬閘的演算法而不用糾錯，每閘錯誤率需低於約 $10^{-6}$ 量級，這正是糾錯不可或缺的算術理由，而不是工程師的保守偏好。

Error accumulation is stricter: if each gate succeeds with probability 99.9%, after 1000 gates overall success is about $0.999^{1000} \approx 0.37$, under forty percent. Running a million-gate algorithm without error correction would need per-gate error rates around $10^{-6}$ or below, which is the arithmetic reason error correction is indispensable rather than an engineers' conservative preference.

$$P_{\text{success}} \approx (1 - p)^{D} \approx e^{-pD}$$

### 詳解 9：表面碼的資源估計 Solution 9: Surface-Code Resource Estimate

表面碼邏輯錯誤率的常用粗略公式是 $p_L \approx 0.1\,(p/p_{\text{th}})^{(d+1)/2}$，其中 $p$ 是物理錯誤率、$p_{\text{th}} \approx 1\%$ 是閾值、$d$ 是碼距。取 $p = 0.1\%$，即 $p/p_{\text{th}} = 0.1$：碼距 $d = 5$ 時 $p_L \approx 0.1 \times 0.1^3 = 10^{-4}$，物理量子位元約 $2d^2 = 50$ 個。

A common rough formula for surface-code logical error rate is $p_L \approx 0.1\,(p/p_{\text{th}})^{(d+1)/2}$, where $p$ is the physical error rate, $p_{\text{th}} \approx 1\%$ the threshold, and $d$ the code distance. Taking $p = 0.1\%$, so $p/p_{\text{th}} = 0.1$, distance $d = 5$ gives $p_L \approx 0.1 \times 0.1^3 = 10^{-4}$ with about $2d^2 = 50$ physical qubits.

若目標是 $p_L \approx 10^{-7}$，需要 $(d+1)/2 = 6$，即 $d = 11$，物理量子位元約 $2 \times 11^2 = 242$ 個；若物理錯誤率更接近閾值，所需碼距與數量急劇上升，「約一千個換一個」便由此而來。資源估計永遠要連同假設一起報告，單獨的數字沒有意義。

For a target $p_L \approx 10^{-7}$ we need $(d+1)/2 = 6$, that is $d = 11$, using about $2 \times 11^2 = 242$ physical qubits; if the physical error rate lies closer to threshold, the required distance and count rise sharply, which is where “about a thousand per logical qubit” comes from. Resource estimates must always be reported together with their assumptions; a bare number means nothing.

### 詳解 10：狀態空間大小與經典模擬成本 Solution 10: State-Space Size and Classical Simulation Cost

$n$ 個量子位元的一般狀態有 $2^n$ 個振幅。$n = 50$ 時振幅數是 $2^{50} \approx 1.13 \times 10^{15}$；每個複數振幅以 16 位元組儲存，總記憶體約 $1.8 \times 10^{16}$ 位元組，即約 18 PB。這解釋了為何直接狀態向量模擬在約 50 量子位元附近撞牆，也解釋了量子裝置的物理狀態空間之大。

A general state of $n$ qubits has $2^n$ amplitudes. For $n = 50$ the count is $2^{50} \approx 1.13 \times 10^{15}$; storing each complex amplitude in 16 bytes needs about $1.8 \times 10^{16}$ bytes, roughly 18 petabytes. This explains why direct state-vector simulation hits a wall near 50 qubits and how large the physical state space of a quantum device is.

但狀態空間大不等於計算能力大。測量 $n$ 個量子位元只給出 $n$ 位元結果，Holevo 界限定量了可提取資訊的上限；演算法的藝術在於用干涉把有用資訊集中到測量結果中。張量網絡等經典方法對低糾纏電路仍能有效模擬，因此「量子位元數超過 50」本身不證明優勢，必須看糾纏結構與任務。

But a large state space does not equal large computing power. Measuring $n$ qubits yields only $n$ bits of outcome, and the Holevo bound quantifies the limit on extractable information; the art of algorithms is using interference to concentrate useful information into the measurement result. Classical methods such as tensor networks still simulate low-entanglement circuits efficiently, so exceeding 50 qubits alone proves no advantage—the entanglement structure and task must be examined.

```mermaid
quadrantChart
    title 硬體平台定位 Hardware positioning
    x-axis 閘慢 Slow gates --> 閘快 Fast gates
    y-axis 相干短 Short coherence --> 相干長 Long coherence
    quadrant-1 理想 Ideal
    quadrant-2 離子阱 Ion traps
    quadrant-3 光子 Photonic
    quadrant-4 超導 Superconducting
    超導 Superconducting: [0.85, 0.35]
    離子阱 Ion trap: [0.25, 0.9]
    中性原子 Neutral atom: [0.45, 0.7]
    光子 Photonic: [0.7, 0.55]
```

## 總結：炒作與現實 Summary: Hype versus Reality

把全課壓縮成一句話：量子資訊用振幅與干涉處理資訊，用糾纏建立經典世界沒有的關聯，用不可克隆保護通訊，並用糾錯對抗噪聲；它的優勢逐任務成立，成本逐項計算。已證實的是貝爾關聯、量子金鑰分發、糾錯原理與特定取樣任務的優勢；仍在路上的是大規模容錯計算與廣泛商業應用。

Compressing the course into one sentence: quantum information processes information with amplitudes and interference, builds correlations absent from the classical world through entanglement, protects communication through no-cloning, and fights noise with error correction; its advantages hold task by task with costs counted item by item. Established results include Bell correlations, quantum key distribution, error-correction principles, and advantage on specific sampling tasks; large-scale fault-tolerant computation and broad commercial applications remain on the road.

給一般讀者的最後建議是保持雙重態度：對物理本身保持好奇，因為糾纏與干涉是真實而深刻的自然現象；對商業宣稱保持會計師式的冷靜，要求任務、基準、成本與驗證四項齊全。這兩種態度並不矛盾，它們正是科學素養在量子時代的具體形狀。

The final advice for general readers is a double attitude: stay curious about the physics, because entanglement and interference are real and profound features of nature, and stay accountant-calm about commercial claims, demanding task, baseline, cost, and verification in full. These attitudes do not conflict; together they are the concrete shape of scientific literacy in the quantum era.

## References 參考文獻

- Nielsen (2010) and Chuang (2010), *Quantum Computation and Quantum Information*, Cambridge University Press.
- Shor (1994), “Algorithms for quantum computation: discrete logarithms and factoring,” *Proceedings of the 35th Annual Symposium on Foundations of Computer Science*.
- Grover (1996), “A fast quantum mechanical algorithm for database search,” *Proceedings of the 28th Annual ACM Symposium on Theory of Computing*.
- Bennett (1993), Brassard (1993), Crépeau (1993), Jozsa (1993), Peres (1993), and Wootters (1993), “Teleporting an unknown quantum state via dual classical and Einstein-Podolsky-Rosen channels,” *Physical Review Letters* 70, 1895–1899.
- Wootters (1982) and Zurek (1982), “A single quantum cannot be cloned,” *Nature* 299, 802–803.
- Aspect (1982), Dalibard (1982), and Roger (1982), “Experimental test of Bell's inequalities using time-varying analyzers,” *Physical Review Letters* 49, 1804–1807.
- Fowler (2012), Mariantoni (2012), Martinis (2012), and Cleland (2012), “Surface codes: Towards practical large-scale quantum computation,” *Physical Review A* 86, 032324.
- Preskill (2018), “Quantum computing in the NISQ era and beyond,” *Quantum* 2, 79.
- Arute (2019) et al., “Quantum supremacy using a programmable superconducting processor,” *Nature* 574, 505–510.
- Bennett (1984) and Brassard (1984), “Quantum cryptography: Public key distribution and coin tossing,” *Proceedings of IEEE International Conference on Computers, Systems and Signal Processing*.
