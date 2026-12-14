# MSPY 6910 — Quantum Information 量子資訊

> **MSc Physics Elective | HKUST MSPY 6910**
> 量子計算、資訊理論、糾纏、演算法與量子糾錯
> Quantum computation, information theory, entanglement, algorithms, error correction
> **Bilingual deep-study file · 中英對照深度自學檔案**

量子資訊不是把經典資訊加上「量子」二字作裝飾。它研究的是：當資訊的載體服從量子力學——疊加、糾纏、不可克隆、測量擾動——資訊的儲存、傳輸、處理與保護，規則如何根本改變。Landauer（1961）指出資訊處理有熱力學代價；Bennett 與 Brassard（1984）把不可克隆變成密碼學資源；Shor（1994）證明量子電腦可多項式時間分解整數；Preskill（2018）提出 NISQ 一詞描述當前含噪中型量子裝置。這四個節點，串起本課主線。

Quantum information is not classical information with the word 'quantum' added as decoration. It studies how the rules for storing, transmitting, processing and protecting information change fundamentally when the carrier of information obeys quantum mechanics — superposition, entanglement, no-cloning and measurement disturbance. Landauer (1961) pointed out that information processing has a thermodynamic cost; Bennett and Brassard (1984) turned no-cloning into a cryptographic resource; Shor (1994) proved that a quantum computer can factor integers in polynomial time; and Preskill (2018) introduced the term NISQ to describe today's noisy intermediate-scale quantum devices. These four milestones thread together the main line of this course.

---

## Bilingual Concept Table 雙語概念表

| English | 中文 | Meaning 意義 |
|---|---|---|
| Qubit | 量子比特 | Two-level quantum system, state $\alpha|0\rangle+\beta|1\rangle$ 兩能級量子系統 |
| Superposition | 疊加 | Coherent linear combination, not mere ignorance 相干線性組合，非無知 |
| Entanglement | 糾纏 | Non-separable correlations beyond local realism 不可分離的非定域關聯 |
| Density matrix | 密度矩陣 | $\rho$ describing pure and mixed states 描述純態與混合態 |
| Unitary gate | 酉門 | Reversible, norm-preserving evolution 可逆、保範數演化 |
| Measurement | 測量 | Born-rule outcome, state update 玻恩規則結果與態更新 |
| Decoherence | 退相干 | Environment-induced loss of phase 環境引致相位喪失 |
| No-cloning | 不可克隆 | Unknown quantum state cannot be copied 未知量子態不可複製 |
| Teleportation | 量子隱形傳態 | Entanglement + 2 classical bits transfer state 糾纏加兩經典比特傳態 |
| Quantum error correction | 量子糾錯 | Encode logical qubit redundantly 邏輯比特冗餘編碼 |
| Stabilizer | 穩定子 | Pauli operators fixing code space 固定碼空間的 Pauli 算符 |
| Surface code | 表面碼 | 2D topological stabilizer code 二維拓撲穩定子碼 |
| Fault tolerance | 容錯 | Computation despite faulty components 元件有錯仍可計算 |
| Quantum supremacy / advantage | 量子優越性 | Task beyond practical classical simulation 超越經典實際模擬的任務 |
| NISQ | 含噪中型量子 | Noisy intermediate-scale quantum 含噪中型量子裝置 |
| QKD / BB84 | 量子密鑰分發 | Security from measurement disturbance 由測量擾動保證安全 |
| Von Neumann entropy | 馮諾伊曼熵 | $S(\rho)=-\mathrm{Tr}\rho\log\rho$ 量子熵 |
| Fidelity | 保真度 | Closeness of two quantum states 兩量子態接近程度 |

---

## 1. Five Core Mental Models 五個核心心智模型

### Model 1 — Quantum information is physical 量子資訊是物理的
資訊必須由物理系統承載，物理定律即資訊定律。經典比特可任意複製、讀取而不擾動；量子比特不行。Landauer 原則：抹除一比特至少耗散 $k_BT\ln2$ 熱量，資訊與熱力學相連。
Information must be carried by a physical system, and the laws of physics are the laws of information. A classical bit can be copied arbitrarily and read without disturbance; a qubit cannot. Landauer's principle: erasing one bit dissipates at least $k_BT\ln2$ of heat, linking information to thermodynamics.

$$|\psi\rangle=\alpha|0\rangle+\beta|1\rangle,\qquad |\alpha|^2+|\beta|^2=1 \tag{1}$$

驗算 check: $\alpha=\beta=1/\sqrt2$ gives $1/2+1/2=1$. ✓

Check: $\alpha=\beta=1/\sqrt2$ gives $1/2+1/2=1$. ✓

### Model 2 — Entanglement is a resource 糾纏是一種資源
糾纏不是哲學奇觀，而是可量化、可消耗的資源：一個 Bell 對加兩經典比特可傳送一個未知量子態（teleportation）；反之亦然，dense coding 用一個糾纏對加一量子比特傳兩經典比特。
$$|\Phi^+\rangle=\frac{|00\rangle+|11\rangle}{\sqrt2} \tag{2}$$
Entanglement is not a philosophical spectacle but a quantifiable, consumable resource: one Bell pair plus two classical bits can transmit one unknown quantum state (teleportation); conversely, dense coding uses one entangled pair plus one qubit to transmit two classical bits.

### Model 3 — Amplitude, not probability, is what interferes 干涉的是振幅
量子演算法的核心不是「同時試所有答案」，而是安排振幅相長／相消干涉，使正確答案振幅放大、錯誤答案抵消。Grover 與 Shor 都是干涉工程。
The core of a quantum algorithm is not 'trying all answers at once', but arranging constructive and destructive interference of amplitudes so that the amplitude of the correct answer is amplified and those of wrong answers cancel. Both Grover and Shor are interference engineering.

### Model 4 — Decoherence is the enemy, error correction is the answer 退相干是敵人，糾錯是答案
$T_1$ 能量弛豫、$T_2$ 相位退相干限制電路深度。糾錯把邏輯資訊非定域地編碼，使局部錯誤可被偵測（syndrome）而不測量邏輯資訊本身。
$T_1$ energy relaxation and $T_2$ phase decoherence limit circuit depth. Error correction encodes logical information non-locally, so that local errors can be detected (via the syndrome) without measuring the logical information itself.

### Model 5 — Speedup is structured, not universal 加速有結構，非萬能
指數加速：Shor 分解、量子模擬；二次加速：Grover 搜尋；許多問題無已知加速。問「量子電腦快多少」之前，先問問題結構。
Exponential speedup: Shor factoring and quantum simulation; quadratic speedup: Grover search; many problems have no known speedup. Before asking 'how much faster is a quantum computer?', first ask about the structure of the problem.

```mermaid
mindmap
  root((Quantum Information 量子資訊))
    Qubit 量子比特
      Superposition 疊加
      Bloch sphere 布洛赫球
    Entanglement 糾纏
      Bell states
      Teleportation 隱形傳態
    Algorithms 演算法
      Shor
      Grover
    Error correction 糾錯
      Stabilizer 穩定子
      Surface code 表面碼
    Cryptography 密碼學
      BB84
      No-cloning 不可克隆
```

---

## 2. Three Fundamental Disagreements 三個根本分歧

### Disagreement 1 — Has quantum advantage been achieved, and does it matter? 量子優越性達成了嗎？重要嗎？
- **Strongest pro 最強支持論點：** 在53量子比特上做隨機電路取樣，經典模擬成本極高；後續光子實驗亦宣稱取樣優勢。即使任務無用，它證明可編程量子系統進入經典不可模擬區。

  Arute et al. (2019, Google) performed random circuit sampling on 53 qubits, at extremely high classical simulation cost; subsequent photonic experiments have also claimed sampling advantage. Even if the task is useless, it proves that programmable quantum systems have entered a regime that classical machines cannot simulate.

- **Strongest con 最強反對論點：** 經典模擬演算法（張量網絡等）不斷進步，縮小差距；取樣任務無實際用途，且噪聲使輸出分佈偏離理想。優勢若只存在於無用任務，對計算科學意義有限。

  Classical simulation algorithms (tensor networks and the like) keep improving and narrowing the gap; the sampling task has no practical use, and noise makes the output distribution deviate from the ideal. If the advantage exists only for useless tasks, its significance for computer science is limited.

- **Synthesis 綜合：** 區分「取樣優勢」「有用優勢」「容錯優勢」。第一已大致成立，第二未定，第三仍遠。

  Distinguish 'sampling advantage', 'useful advantage' and 'fault-tolerant advantage'. The first is by now broadly established, the second is undecided, and the third is still far away.

### Disagreement 2 — Which hardware platform wins? 哪種硬件平台勝出？
- **Superconducting 超導：** 門快（ns級）、半導體製程相容、可擴展；但相干時間短（$\mu$s–ms）、需極低溫、最近鄰連接。

  Fast gates (ns scale), compatibility with semiconductor fabrication, and scalability; but short coherence times ($\mu$s–ms), a need for extremely low temperatures, and nearest-neighbour connectivity.

- **Trapped ion 離子阱：** 相干長、全連接、保真度高；但門慢（$\mu$s–ms）、擴展需光子互連或離子穿梭。

  Long coherence, all-to-all connectivity and high fidelity; but slow gates ($\mu$s–ms), and scaling requires photonic interconnects or ion shuttling.

- **Others 其他：** 中性原子、光子、矽自旋各有取捨。最強論點不在單一指標，而在系統級：邏輯比特成本 = 物理比特數 × 錯誤率 × 速度 × 控制開銷。

  Neutral atoms, photons and silicon spins each involve trade-offs. The strongest argument lies not in any single metric but at system level: logical-qubit cost = number of physical qubits × error rate × speed × control overhead.

### Disagreement 3 — NISQ heuristics vs fault tolerance first? 先做 NISQ 啟發式還是容錯？
- **NISQ side：** Preskill (2018) 後，VQE、QAOA 等變分演算法在現有裝置探索化學與優化；不等待完美糾錯，先學噪聲下能做什麼。

  After Preskill (2018), variational algorithms such as VQE and QAOA explore chemistry and optimisation on existing devices; rather than waiting for perfect error correction, first learn what can be done under noise.

- **Fault-tolerance side：** 變分演算法面臨 barren plateau、噪聲使期望值偏向經典可模擬；真正指數加速（Shor、相位估計）需邏輯比特。資源應投向糾錯與低錯誤率。

  Variational algorithms face barren plateaus, and noise pushes expectation values towards what is classically simulable; genuine exponential speedups (Shor, phase estimation) require logical qubits. Resources should be invested in error correction and low error rates.

- **Synthesis：** 兩者非互斥：NISQ 是實驗台，容錯是目的地；爭議在資源分配比例。

  The two are not mutually exclusive: NISQ is the testbed and fault tolerance is the destination; the dispute is over the proportion of resources allocated to each.

```mermaid
flowchart TD
    A[Problem structure 問題結構] --> B{Exponential structure? 指數結構}
    B -->|Factoring / simulation 分解/模擬| C[Shor / phase estimation]
    B -->|Unstructured search 無結構搜尋| D[Grover quadratic 二次加速]
    B -->|No known structure 無已知結構| E[Classical may win 經典或勝]
    C --> F[Needs fault tolerance 需容錯]
    D --> F
```

---

## 3. Ten Deep Questions 十條深度問題

1. 為何 Bloch 球上對蹠點是正交態，而非「相反方向的同一態」？

   Why are antipodal points on the Bloch sphere orthogonal states, rather than 'the same state in the opposite direction'?

2. CHSH 違反如何排除定域隱變量，卻不容許超光速通訊？

   How does a CHSH violation exclude local hidden variables, yet not permit faster-than-light communication?

3. 為何量子門必須是酉的，測量卻不是？

   Why must quantum gates be unitary, while measurement is not?

4. Toffoli 加 Hadamard 為何通用，而 Toffoli 本身只給經典可逆通用性？

   Why are Toffoli plus Hadamard universal, whereas Toffoli alone gives only classical reversible universality?

5. Shor 演算法中，量子傅里葉變換在哪一步產生指數加速？

   In Shor's algorithm, at which step does the quantum Fourier transform produce the exponential speedup?

6. Grover 迭代過多為何反而變差？振幅放大幾何圖像是什麼？

   Why does iterating Grover too many times make things worse instead? What is the geometric picture of amplitude amplification?

7. 三比特翻轉碼如何偵錯而不破壞疊加？

   How does the three-qubit bit-flip code detect errors without destroying superposition?

8. 表面碼為何只需二維最近鄰，卻能任意提高碼距？

   Why does the surface code need only two-dimensional nearest neighbours, yet can increase the code distance arbitrarily?

9. 退極化通道的保真度如何由 $p$ 推導？

   How is the fidelity of the depolarising channel derived from $p$?

10. BB84 安全為何不依賴計算假設，而依賴物理？

   Why does BB84 security not rely on computational assumptions, but on physics?

---

## 4. Five Deep Dives 五個深入探討

### Deep Dive 1 — Qubits, Bloch sphere and gates 量子比特、布洛赫球與門
純態可寫成（整體相位無物理意義）：
$$|\psi\rangle=\cos\frac{\theta}{2}|0\rangle+e^{i\phi}\sin\frac{\theta}{2}|1\rangle \tag{3}$$

A pure state can be written as (the global phase has no physical meaning):

密度矩陣 $\rho=\frac12(I+\vec r\cdot\vec\sigma)$，$|\vec r|=1$ 純態，$|\vec r|<1$ 混合態，$|\vec r|=0$ 最大混合。Pauli 門 $X,Y,Z$ 對應繞軸 $\pi$ 旋轉；Hadamard $H=\frac1{\sqrt2}\begin{pmatrix}1&1\\1&-1\end{pmatrix}$ 把計算基變成疊加基；CNOT 是糾纏門的原型。單比特任意酉門加 CNOT 通用（Barenco et al., 1995）。
The density matrix is $\rho=\frac12(I+\vec r\cdot\vec\sigma)$, with $|\vec r|=1$ for a pure state, $|\vec r|<1$ for a mixed state, and $|\vec r|=0$ for the maximally mixed state. The Pauli gates $X,Y,Z$ correspond to $\pi$ rotations about the axes; the Hadamard $H=\frac1{\sqrt2}\begin{pmatrix}1&1\\1&-1\end{pmatrix}$ turns the computational basis into a superposition basis; CNOT is the prototype of an entangling gate. Arbitrary single-qubit unitary gates plus CNOT are universal (Barenco et al., 1995).

```mermaid
stateDiagram-v2
    [*] --> Zero: |0>
    Zero --> Plus: Hadamard H
    Plus --> Zero: H again
    Plus --> One: measure 測量 50%
    Plus --> ZeroMeasured: measure 測量 50%
    One --> Zero: Pauli X
```

### Deep Dive 2 — Entanglement, Bell inequality and teleportation 糾纏、Bell 不等式與隱形傳態
CHSH 算符 $S=A_1B_1+A_1B_2+A_2B_1-A_2B_2$，定域隱變量 $|S|\le2$，量子最大值 Tsirelson bound：
$$|S|\le2\sqrt2\approx2.828 \tag{4}$$

The CHSH operator is $S=A_1B_1+A_1B_2+A_2B_1-A_2B_2$; local hidden variables give $|S|\le2$, and the quantum maximum is the Tsirelson bound:

驗算：$2\sqrt2=2.828>2$ ✓。違反不傳訊息：單邊邊緣分佈與遠方測量選擇無關。Teleportation 步驟：共享 Bell 對 → Bell 測量 → 傳兩經典比特 → Pauli 修正。無經典通訊則無傳態，故不超光速。
Check: $2\sqrt2=2.828>2$ ✓. The violation transmits no message: the single-side marginal distribution is independent of the distant measurement choice. The teleportation steps are: share a Bell pair → Bell measurement → send two classical bits → Pauli correction. Without classical communication there is no teleportation, so there is no faster-than-light signalling.

```mermaid
sequenceDiagram
    participant A as Alice
    participant B as Bob
    A->>B: Share Bell pair 共享糾纏對 (beforehand)
    A->>A: Bell measurement Bell測量
    A->>B: 2 classical bits 兩經典比特
    B->>B: Pauli correction Pauli修正
    Note over B: State recovered 態已恢復
```

### Deep Dive 3 — Shor and Grover: two kinds of speedup 兩種加速
Shor（1994）：分解歸約為找週期，QFT 在多項式時間提取週期，總複雜度 $O((\log N)^3)$，對比最佳已知經典次指數。Grover（1996）：無結構搜尋 $N$ 項、$M$ 解，最優迭代
$$k\approx\frac{\pi}{4}\sqrt{\frac{N}{M}} \tag{5}$$

Shor (1994): factoring is reduced to period-finding, the QFT extracts the period in polynomial time, and the total complexity is $O((\log N)^3)$, compared with the best known classical sub-exponential algorithms. Grover (1996): for unstructured search over $N$ items with $M$ solutions, the optimal number of iterations is

驗算：$N=10^6,M=1$，$k\approx0.785\times1000=785$ 次，對比經典平均 $5\times10^5$ 次 ✓。Grover 已證最優（Bennett et al., 1997 下界），不能再快。
Check: for $N=10^6,M=1$, $k\approx0.785\times1000=785$ iterations, compared with a classical average of $5\times10^5$ ✓. Grover has been proved optimal (Bennett et al., 1997 lower bound) and cannot be made faster.

```mermaid
gantt
    title Algorithm milestones 演算法里程碑
    dateFormat YYYY
    section Theory 理論
    BB84 QKD :1984, 1y
    Shor factoring :1994, 1y
    Grover search :1996, 1y
    section Hardware 硬件
    NISQ named :2018, 1y
    Random circuit sampling :2019, 1y
```

### Deep Dive 4 — Quantum error correction and surface code 量子糾錯與表面碼
Shor（1995）九比特碼、Steane（1996）七比特碼證明：連續錯誤可由離散 syndrome 糾正，因為測量把錯誤投影到 Pauli 基。表面碼（Kitaev, 2003；Fowler et al., 2012）：數據比特在二維格點，$X$/$Z$ 穩定子測量給 syndrome，碼距 $d$ 可糾 $\lfloor(d-1)/2\rfloor$ 錯，物理比特約 $2d^2$ 量級（連輔助比特）。閾值約 $1\%$ 量級（依噪聲模型）。

Shor's (1995) nine-qubit code and Steane's (1996) seven-qubit code proved that continuous errors can be corrected by a discrete syndrome, because measurement projects the error onto the Pauli basis. In the surface code (Kitaev, 2003; Fowler et al., 2012), data qubits sit on a two-dimensional lattice, $X$/$Z$ stabilizer measurements give the syndrome, a code distance $d$ can correct $\lfloor(d-1)/2\rfloor$ errors, and the number of physical qubits is of order $2d^2$ (including ancilla qubits). The threshold is of order $1\%$ (depending on the noise model).

驗算：$d=5$ 可糾 2 錯，數據加輔助約 $2\times25-1=49$ 比特 ✓（量級正確，精確數依佈局）。
Check: $d=5$ can correct 2 errors, and data plus ancilla qubits number about $2\times25-1=49$ qubits ✓ (correct in order of magnitude; the exact number depends on the layout).

```mermaid
classDiagram
    class LogicalQubit 邏輯比特 {
        +distance d 碼距
        +corrects floor((d-1)/2)
    }
    class DataQubit 數據比特
    class AncillaQubit 輔助比特
    class Stabilizer 穩定子 {
        +X-type
        +Z-type
        +syndrome 症狀
    }
    LogicalQubit *-- DataQubit
    LogicalQubit *-- AncillaQubit
    Stabilizer --> AncillaQubit : measured via 經輔助測量
```

### Deep Dive 5 — Noise, channels and QKD 噪聲、通道與量子密鑰分發
退極化通道 $\mathcal E(\rho)=(1-p)\rho+pI/2$。對純態輸入，保真度
$$F=\langle\psi|\mathcal E(|\psi\rangle\langle\psi|)|\psi\rangle=(1-p)+p/2=1-p/2 \tag{6}$$

The depolarising channel is $\mathcal E(\rho)=(1-p)\rho+pI/2$. For a pure-state input, the fidelity is

驗算：$p=0.1\Rightarrow F=0.95$ ✓；$p=1\Rightarrow F=0.5$（最大混合與純態重疊）✓。

Check: $p=0.1\Rightarrow F=0.95$ ✓; $p=1\Rightarrow F=0.5$ (the overlap of the maximally mixed state with a pure state) ✓.

BB84（Bennett & Brassard, 1984）：Alice 隨機選 $Z$/$X$ 基發送，Bob 隨機選基測量，公開比對基、犧牲樣本估誤碼率；Eve 攔截重發引入約 $25\%$ 誤碼（在比對基的比特中），可被偵測。安全源於不可克隆與測量擾動，不源於計算困難。
BB84 (Bennett & Brassard, 1984): Alice randomly chooses the $Z$/$X$ basis to send, Bob randomly chooses a basis to measure, they publicly compare bases and sacrifice a sample to estimate the error rate; intercept-and-resend by Eve introduces about $25\%$ errors (among the basis-matched bits), which can be detected. The security comes from no-cloning and measurement disturbance, not from computational difficulty.

```mermaid
pie title Where speedup is known 已知加速分布（示意）
    "Exponential 指數" : 25
    "Quadratic 二次" : 35
    "None known 未知/無" : 40
```

---

## 5. Ten Numbered Solutions 十條編號詳解

1. **Bloch 對蹠正交：** $\theta\to\pi-\theta,\phi\to\phi+\pi$ 給出內積 $\cos\frac\theta2\sin\frac\theta2-e^{i\pi}\sin\frac\theta2\cos\frac\theta2$ 型相消，結果為零。球面幾何的對蹠，對應 Hilbert 空間正交。

   **Bloch antipodal orthogonality:** $\theta\to\pi-\theta,\phi\to\phi+\pi$ gives cancellation of the form $\cos\frac\theta2\sin\frac\theta2-e^{i\pi}\sin\frac\theta2\cos\frac\theta2$ in the inner product, and the result is zero. Antipodes in spherical geometry correspond to orthogonality in Hilbert space.

2. **CHSH 與不傳訊：** 違反排除「定域 + 實在」合取；邊緣概率 $P(a|x,y)=P(a|x)$ 與 $y$ 無關，故不能傳訊。糾纏是關聯資源，不是通訊通道。

   **CHSH and no-signalling:** The violation excludes the conjunction 'local + real'; the marginal probability $P(a|x,y)=P(a|x)$ is independent of $y$, so no message can be sent. Entanglement is a correlation resource, not a communication channel.

3. **酉門 vs 測量：** 封閉系統 Schrödinger 演化保範數、可逆，故酉；測量是與儀器／環境糾纏後讀出，條件態更新非酉且不可逆。開放系統用 CPTP 通道描述。

   **Unitary gates vs measurement:** Schrödinger evolution of a closed system preserves the norm and is reversible, hence unitary; measurement is readout after entangling with an apparatus/environment, and the conditional state update is non-unitary and irreversible. Open systems are described by CPTP channels.

4. **Toffoli 通用性：** Toffoli（CCNOT）可模擬 NAND，故經典可逆通用；加 Hadamard 引入疊加與干涉，得量子通用（近似任意酉門，Solovay–Kitaev 保證效率）。

   **Toffoli universality:** Toffoli (CCNOT) can simulate NAND, so it is classically reversibly universal; adding Hadamard introduces superposition and interference, giving quantum universality (approximating arbitrary unitary gates, with Solovay–Kitaev guaranteeing efficiency).

5. **Shor 加速點：** 經典找週期貴；量子疊加同時計算 $a^x\bmod N$，QFT 把週期編碼為測量峰值。加速來自 QFT 干涉，非平行試錯。

   **Where Shor speeds up:** Classical period-finding is expensive; quantum superposition computes $a^x\bmod N$ simultaneously, and the QFT encodes the period as peaks in the measurement outcomes. The speedup comes from QFT interference, not parallel trial and error.

6. **Grover 過迭代：** 態在二維子空間以固定角旋轉，越過目標軸後成功概率下降。$k$ 公式即旋轉到目標所需步數，驗算見 Deep Dive 3。

   **Grover over-iteration:** The state rotates by a fixed angle in a two-dimensional subspace, and after passing the target axis the success probability decreases. The $k$ formula is exactly the number of steps needed to rotate to the target; see the check in Deep Dive 3.

7. **三比特翻轉碼：** $|0\rangle\to|000\rangle,|1\rangle\to|111\rangle$，測 $Z_1Z_2,Z_2Z_3$ 宇稱得 syndrome，不測邏輯值，疊加 $\alpha|000\rangle+\beta|111\rangle$ 保持。只糾比特翻轉，相位錯需 Hadamard 基版本；合併即 Shor 碼思想。

   **Three-qubit bit-flip code:** $|0\rangle\to|000\rangle,|1\rangle\to|111\rangle$; measuring the parities $Z_1Z_2,Z_2Z_3$ gives the syndrome without measuring the logical value, and the superposition $\alpha|000\rangle+\beta|111\rangle$ is preserved. It corrects only bit flips; phase errors need the Hadamard-basis version, and combining the two is the idea of the Shor code.

8. **表面碼二維性：** 穩定子只涉及相鄰比特，符合平面硬件；增大格點即增大 $d$，邏輯錯誤率在閾值下指數下降 $p_L\sim(p/p_{th})^{(d+1)/2}$ 量級。

   **Two-dimensionality of the surface code:** The stabilizers involve only neighbouring qubits, matching planar hardware; enlarging the lattice enlarges $d$, and below threshold the logical error rate falls exponentially, of order $p_L\sim(p/p_{th})^{(d+1)/2}$.

9. **退極化保真度：** 推導見式 (6)，$F=1-p/2$。注意不同文獻 $p$ 定義可差常數因子，引用時必須說明通道定義。

   **Depolarising fidelity:** See the derivation in equation (6), $F=1-p/2$. Note that definitions of $p$ in different literature can differ by constant factors, so the channel definition must always be stated when citing it.

10. **BB84 無條件安全：** 在理想器件與認證經典通道假設下，安全證明（Shor & Preskill, 2000）歸約到糾錯碼；現實漏洞多在器件（探測器致盲等），故出現 device-independent QKD。

   **BB84 unconditional security:** Under the assumptions of ideal devices and an authenticated classical channel, the security proof (Shor & Preskill, 2000) reduces to error-correcting codes; real-world loopholes are mostly in the devices (detector blinding and the like), hence device-independent QKD.

---

## 6. Scholars and References 學者與參考文獻

- Landauer, R. (1961). Irreversibility and heat generation in the computing process. *IBM J. Res. Dev.* 5, 183.
- Bennett, C. H. & Brassard, G. (1984). Quantum cryptography: public key distribution and coin tossing. *Proc. IEEE Int. Conf. Computers, Systems and Signal Processing*, 175.
- Shor, P. W. (1994). Algorithms for quantum computation. *Proc. 35th FOCS*, 124; (1995) Scheme for reducing decoherence. *Phys. Rev. A* 52, R2493.
- Grover, L. K. (1996). A fast quantum mechanical algorithm for database search. *Proc. 28th STOC*, 212.
- Steane, A. M. (1996). Error correcting codes in quantum theory. *Phys. Rev. Lett.* 77, 793.
- Nielsen, M. A. & Chuang, I. L. (2000). *Quantum Computation and Quantum Information*. Cambridge University Press.
- Kitaev, A. Yu. (2003). Fault-tolerant quantum computation by anyons. *Annals of Physics* 303, 2.
- Fowler, A. G. et al. (2012). Surface codes: Towards practical large-scale quantum computation. *Phys. Rev. A* 86, 032324.
- Preskill, J. (2018). Quantum computing in the NISQ era and beyond. *Quantum* 2, 79.
- Arute, F. et al. (2019). Quantum supremacy using a programmable superconducting processor. *Nature* 574, 505.

## 7. Study Checklist 學習清單
能手寫 Bloch 參數化、Bell 態、Hadamard 與 CNOT 作用；能算 CHSH 上界與 Grover 迭代數；能解釋 syndrome 為何不破壞疊加；能區分取樣優勢與有用優勢；能說明 BB84 誤碼偵測原理。做到這五項，本課骨架已立。
Be able to write down by hand the Bloch parametrisation, the Bell states, and the actions of Hadamard and CNOT; to compute the CHSH bound and the number of Grover iterations; to explain why the syndrome does not destroy superposition; to distinguish sampling advantage from useful advantage; and to explain the principle of BB84 error detection. Achieve these five and the skeleton of this course is in place.

---

## 8. Worked Examples 例題詳解

### Example A — Teleportation bookkeeping 隱形傳態記賬
Alice 持有未知態 $|\psi\rangle$ 與 Bell 對一半，Bob 持另一半。Bell 測量四種結果各 $1/4$ 概率（與 $|\psi\rangle$ 無關——這正是不能傳訊的原因），每種結果對應 Bob 態為 $I,X,Z,XZ$ 作用於 $|\psi\rangle$ 之一。兩經典比特告知結果，Bob 修正。資源賬：1 ebit + 2 cbits $\ge$ 1 qubit 傳輸。反向 dense coding：1 ebit + 1 qubit $\ge$ 2 cbits。兩式合看，糾纏是可換算資源，但換算率不對稱，細節見 Nielsen & Chuang 第12章。
Alice holds the unknown state $|\psi\rangle$ and one half of a Bell pair, and Bob holds the other half. The four Bell measurement outcomes each have probability $1/4$ (independent of $|\psi\rangle$ — which is exactly why no message can be sent), and each outcome corresponds to Bob's state being one of $I,X,Z,XZ$ applied to $|\psi\rangle$. Two classical bits communicate the outcome and Bob corrects it. The resource account: 1 ebit + 2 cbits $\ge$ transmission of 1 qubit. In the reverse direction, dense coding: 1 ebit + 1 qubit $\ge$ 2 cbits. Taken together, the two relations show that entanglement is a convertible resource, but the conversion rates are asymmetric; see Chapter 12 of Nielsen & Chuang for details.

### Example B — Surface-code resource estimate 表面碼資源估算
設物理錯誤率 $p=10^{-3}$，閾值 $p_{th}\approx10^{-2}$，目標邏輯錯誤率 $10^{-12}$。用標度 $p_L\sim0.1\,(p/p_{th})^{(d+1)/2}$（量級式，係數依模型）：$p/p_{th}=0.1$，需 $(d+1)/2\approx11$，即 $d\approx21$，物理比特約 $2d^2\approx882$ 每邏輯比特。驗算：$0.1\times0.1^{11}=10^{-12}$ ✓。這解釋「百萬物理比特」說法來源：千個邏輯比特乘每邏輯近千物理比特。
Suppose the physical error rate is $p=10^{-3}$, the threshold is $p_{th}\approx10^{-2}$, and the target logical error rate is $10^{-12}$. Using the scaling $p_L\sim0.1\,(p/p_{th})^{(d+1)/2}$ (an order-of-magnitude relation whose coefficient depends on the model): $p/p_{th}=0.1$, so $(d+1)/2\approx11$ is needed, i.e. $d\approx21$, and the physical qubits number about $2d^2\approx882$ per logical qubit. Check: $0.1\times0.1^{11}=10^{-12}$ ✓. This explains the origin of the 'million physical qubits' claim: a thousand logical qubits times nearly a thousand physical qubits per logical qubit.

### Example C — Entropy and entanglement 熵與糾纏
Bell 態約化密度矩陣 $\rho_A=I/2$，von Neumann 熵 $S=-\mathrm{Tr}\rho\log_2\rho=1$ bit，最大糾纏。乘積態 $S=0$。
$$S(\rho)=-\mathrm{Tr}\,\rho\log_2\rho \tag{7}$$

The reduced density matrix of a Bell state is $\rho_A=I/2$, and its von Neumann entropy is $S=-\mathrm{Tr}\rho\log_2\rho=1$ bit, maximal entanglement. For a product state, $S=0$.

驗算：$\rho=I/2$，特徵值 $1/2,1/2$，$S=-2\times\frac12\log_2\frac12=1$ ✓。純二分態的約化熵即糾纏熵；混合態則混入經典不確定性，不可直接解讀。

Check: for $\rho=I/2$, the eigenvalues are $1/2,1/2$, so $S=-2\times\frac12\log_2\frac12=1$ ✓. The reduced entropy of a pure bipartite state is the entanglement entropy; for a mixed state it also mixes in classical uncertainty and cannot be interpreted directly.

### Example D — No-cloning proof 不可克隆證明
假設克隆機 $U|\psi\rangle|0\rangle=|\psi\rangle|\psi\rangle$ 對所有 $|\psi\rangle$ 成立。取 $|\psi\rangle,|\phi\rangle$ 內積：左邊 $\langle\phi|\psi\rangle$，右邊 $\langle\phi|\psi\rangle^2$，故 $\langle\phi|\psi\rangle\in\{0,1\}$，與任意疊加矛盾。克隆只能克隆正交集（如計算基），這正是經典複製的量子對應。Wootters & Zurek（1982）與 Dieks（1982）獨立提出。
Suppose a cloning machine $U|\psi\rangle|0\rangle=|\psi\rangle|\psi\rangle$ holds for all $|\psi\rangle$. Taking the inner product for $|\psi\rangle,|\phi\rangle$: the left side gives $\langle\phi|\psi\rangle$ and the right side $\langle\phi|\psi\rangle^2$, so $\langle\phi|\psi\rangle\in\{0,1\}$, contradicting arbitrary superposition. Cloning can clone only an orthogonal set (such as the computational basis), which is exactly the quantum counterpart of classical copying. Wootters & Zurek (1982) and Dieks (1982) proposed this independently.

## 9. Common Pitfalls 常見誤區

1. **「量子電腦同時試所有答案」**——錯。測量只給一個結果；加速來自動干涉設計，無結構問題無指數加速。

   "A quantum computer tries all answers at once" — wrong. Measurement gives only one outcome; the speedup comes from interference design, and unstructured problems have no exponential speedup.

2. **「糾纏可超光速傳訊」**——錯。邊緣分佈不變，必須有經典通道。

   "Entanglement can signal faster than light" — wrong. The marginal distributions are unchanged, and a classical channel is required.

3. **「退相干等於測量崩塌」**——近似但不等同：退相干解釋干涉消失，測量問題（單一結果）仍是詮釋議題。

   "Decoherence equals measurement collapse" — approximate but not identical: decoherence explains the disappearance of interference, while the measurement problem (a single outcome) remains an interpretational issue.

4. **「99% 保真度就夠」**——視電路深度與糾錯方案；無糾錯時 $0.99^{1000}\approx4\times10^{-5}$，千門電路幾乎必錯。驗算：$\ln$ 近似 $1000\ln0.99\approx-10.05$，$e^{-10}\approx4.5\times10^{-5}$ ✓。

   \"99% fidelity is enough\" — it depends on circuit depth and the error-correction scheme; without error correction, $0.99^{1000}\approx4\times10^{-5}$, so a thousand-gate circuit almost certainly errs. Check: the $\ln$ approximation gives $1000\ln0.99\approx-10.05$, and $e^{-10}\approx4.5\times10^{-5}$ ✓.

5. **「QKD 絕對安全」**——證明有假設（器件模型、認證通道）；現實漏洞在實現。

   "QKD is absolutely secure" — the proof has assumptions (device model, authenticated channel); real-world loopholes lie in the implementation.

6. **混淆 $T_1,T_2,T_2^*$**——$T_1$ 能量弛豫，$T_2$ 回波相干，$T_2^*$ 自由感應衰減（含非均勻展寬），$T_2^*\le T_2\le2T_1$。

   Confusing $T_1,T_2,T_2^*$ — $T_1$ is energy relaxation, $T_2$ is echo coherence, and $T_2^*$ is free-induction decay (including inhomogeneous broadening), with $T_2^*\le T_2\le2T_1$.

## 10. Historical Timeline 歷史脈絡

1935 Einstein–Podolsky–Rosen 提出 EPR 悖論；1964 Bell 不等式把哲學變實驗；1982 Feynman 提出量子模擬、不可克隆定理；1984 BB84；1993 teleportation 方案（Bennett et al.）；1994 Shor；1995–96 糾錯碼；1996 Grover；2003 Kitaev 任意子容錯；2018 NISQ 命名；2019 隨機電路取樣優勢宣稱；2023–24 表面碼邏輯比特隨碼距改善的演示。每一步都是「物理限制變資源」的翻轉：不可克隆 $\to$ 密碼學，糾纏 $\to$ 傳態與計算，噪聲 $\to$ 糾錯理論。
1935: Einstein–Podolsky–Rosen proposed the EPR paradox; 1964: the Bell inequality turned philosophy into experiment; 1982: Feynman proposed quantum simulation, and the no-cloning theorem; 1984: BB84; 1993: the teleportation scheme (Bennett et al.); 1994: Shor; 1995–96: error-correcting codes; 1996: Grover; 2003: Kitaev's anyon fault tolerance; 2018: NISQ was named; 2019: the random-circuit-sampling advantage claim; 2023–24: demonstrations of surface-code logical qubits improving with code distance. Every step is a reversal in which 'a physical limitation becomes a resource': no-cloning $\to$ cryptography, entanglement $\to$ teleportation and computation, noise $\to$ error-correction theory.

## 11. Exam-Style Practice 考試式練習（附要點）

1. 計算 $H|+\rangle$ 與 $H|-\rangle$。要點：$H$ 自逆，$H|+\rangle=|0\rangle$。

   Compute $H|+\rangle$ and $H|-\rangle$. Key point: $H$ is self-inverse, and $H|+\rangle=|0\rangle$.

2. 證明 CNOT 把 $|+\rangle|0\rangle$ 變 Bell 態。要點：線性作用逐項。

   Prove that CNOT turns $|+\rangle|0\rangle$ into a Bell state. Key point: apply it linearly, term by term.

3. $N=10^4$ 搜尋，Grover 迭代數？$\frac\pi4\sqrt{10^4}\approx79$ 次。

   Searching with $N=10^4$, how many Grover iterations? $\frac\pi4\sqrt{10^4}\approx79$ iterations.

4. 退極化 $p=0.2$ 保真度？$F=1-0.1=0.9$。

   For depolarising with $p=0.2$, what is the fidelity? $F=1-0.1=0.9$.

5. 碼距 $d=7$ 可糾幾錯？$\lfloor6/2\rfloor=3$ 錯。

   With code distance $d=7$, how many errors can be corrected? $\lfloor6/2\rfloor=3$ errors.

6. BB84 中 Eve 全攔截，誤碼率量級？比對基比特約 $25\%$。

   If Eve intercepts everything in BB84, what is the order of magnitude of the error rate? About $25\%$ among the basis-matched bits.

7. 為何 Shor 威脅 RSA 而 Grover 只令 AES 金鑰長度加倍？指數 vs 二次加速。

   Why does Shor threaten RSA while Grover only doubles the required AES key length? Exponential vs quadratic speedup.

8. 寫出三比特相位翻轉碼。要點：Hadamard 基重複碼，測 $X_1X_2,X_2X_3$。

   Write down the three-qubit phase-flip code. Key point: a repetition code in the Hadamard basis, measuring $X_1X_2,X_2X_3$.

## 12. Further Reading 延伸閱讀

Nielsen & Chuang（2000）全書為主教材；Preskill 講義（Caltech Ph219）糾錯與容錯章節；Wilde（2017）*Quantum Information Theory* 進階；Aaronson 網誌與講義談複雜度與優勢宣稱的判準。閱讀順序：先門與電路，後糾纏度量，再演算法，最後糾錯與容錯——與本檔 Deep Dive 順序一致。

## 13. Extended Glossary and Notation 延伸詞彙與記號

| Symbol 記號 | Meaning 意義 |
|---|---|
| $\rho$ | Density matrix 密度矩陣 |
| $\mathcal E$ | Quantum channel 量子通道（CPTP 映射） |
| $F$ | Fidelity 保真度 |
| $S(\rho)$ | Von Neumann entropy 馮諾伊曼熵 |
| $d$ | Code distance 碼距 |
| $p_{th}$ | Error threshold 錯誤閾值 |
| $T_1,T_2$ | Relaxation / coherence times 弛豫／相干時間 |
| ebit | Entanglement unit 糾纏單位（一個 Bell 對） |

量子通道的 Kraus 表示 $\mathcal E(\rho)=\sum_kE_k\rho E_k^\dagger$，$\sum_kE_k^\dagger E_k=I$ 保跡。振幅阻尼、相位阻尼、退極化是三個基本噪聲模型：分別模擬能量損失、相位隨機化、完全隨機化。理解三者，幾乎所有硬件噪聲都可分解討論。隨機化基準測試（randomized benchmarking, Knill et al., 2008）以隨機 Clifford 序列衰減率估平均門錯誤，是硬件報告的標準語言；讀硬件論文先看 RB 數字與其定義，再看宣稱。
The Kraus representation of a quantum channel is $\mathcal E(\rho)=\sum_kE_k\rho E_k^\dagger$, with $\sum_kE_k^\dagger E_k=I$ preserving the trace. Amplitude damping, phase damping and depolarising are the three basic noise models: they simulate energy loss, phase randomisation and complete randomisation respectively. Understand these three and almost all hardware noise can be decomposed and discussed. Randomized benchmarking (Knill et al., 2008) estimates the average gate error from the decay rate of random Clifford sequences and is the standard language of hardware reports; when reading a hardware paper, look first at the RB numbers and their definitions, and only then at the claims.

容錯閾值定理（Aharonov & Ben-Or, 1997；Kitaev；Knill–Laflamme–Zurek）說：物理錯誤率低於常數閾值時，任意長計算可由多項式開銷模擬，邏輯錯誤率可任意壓低。這是量子計算可擴展性的理論基石——沒有它，量子電腦只是精密實驗；有了它，工程問題取代原理問題。閾值數值依噪聲模型與碼而異，表面碼約 $10^{-2}$ 量級（電路級噪聲），引用時必須連同模型。
The fault-tolerance threshold theorem (Aharonov & Ben-Or, 1997; Kitaev; Knill–Laflamme–Zurek) says that when the physical error rate is below a constant threshold, arbitrarily long computations can be simulated with polynomial overhead, and the logical error rate can be suppressed arbitrarily. This is the theoretical cornerstone of the scalability of quantum computation — without it, a quantum computer is only a precision experiment; with it, an engineering problem replaces a problem of principle. The threshold value varies with the noise model and the code; for the surface code it is of order $10^{-2}$ (circuit-level noise), and the model must always be cited along with it.

最後提醒學習方法：本課公式多，但骨架只有三句——振幅干涉、糾纏資源、糾錯編碼。每學新概念，問它屬哪一句、與另外兩句如何連接。考試與研究都獎勵這種結構化理解，不獎勵孤立背誦。
Finally, a reminder about study method: this course has many formulas, but the skeleton is only three sentences — amplitude interference, entanglement as a resource, and error-correcting encoding. For every new concept you learn, ask which of the three sentences it belongs to and how it connects to the other two. Both examinations and research reward this structured understanding, not isolated memorisation.

補充判讀硬件宣稱的清單：量子比特數、單／雙比特門保真度（RB 定義）、相干時間、連接拓撲、是否演示邏輯比特及其隨碼距標度、數據是否同行評審。六項缺任何一項，宣稱都要打折。這是本課給你的終身工具：不被數字唬住，追問定義與誤差。
A supplementary checklist for judging hardware claims: the number of qubits, single- and two-qubit gate fidelities (by the RB definition), coherence times, connectivity topology, whether logical qubits have been demonstrated and how they scale with code distance, and whether the data are peer-reviewed. If any of these six items is missing, the claim should be discounted. This is the lifelong tool this course gives you: do not be intimidated by numbers; press on definitions and errors.
