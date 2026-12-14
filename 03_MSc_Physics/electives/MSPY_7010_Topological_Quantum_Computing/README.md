# MSPY 7010 — Topological Quantum Computing 拓撲量子計算

> **MSc Physics Elective | HKUST MSPY 7010**
> Topological phases, Majorana fermions, fault-tolerant quantum computation, non-Abelian anyons
> 拓撲相、馬約拉納費米子、容錯量子計算與非阿貝爾任意子
> **Bilingual deep-study file · 中英對照深度自學檔案**

拓撲量子計算的承諾很誘人：如果量子資訊不是存在某個脆弱的局部自由度，而是存在系統的整體拓撲性質中，局部噪聲便「讀不到」它，也就破壞不了它。Kitaev (2003)把任意子編織形式化為容錯計算；Nayak、Simon、Stern、Freedman 與 Das Sarma (2008)寫下綱領性綜述；此後二十年，理論成熟而實驗艱難——馬約拉納零模的證據反覆被提出、被質疑、被撤回。本課要同時學會理論之美與證據標準之嚴。

The promise of topological quantum computing is enticing: if quantum information is stored not in some fragile local degree of freedom but in the global topological properties of the system, local noise cannot “read” it and therefore cannot destroy it. Kitaev (2003) formalised anyon braiding as fault-tolerant computation; Nayak, Simon, Stern, Freedman and Das Sarma (2008) wrote the programmatic review; over the following twenty years the theory matured while experiment proved hard — evidence for Majorana zero modes has repeatedly been proposed, questioned and retracted. This course teaches both the beauty of the theory and the strictness of the evidence standard.

---

## Bilingual Concept Table 雙語概念表

| English | 中文 | Meaning 意義 |
|---|---|---|
| Topological phase | 拓撲相 | Phase classified by global invariant 以整體不變量分類的相 |
| Chern number | 陳數 | Integer topological invariant 整數拓撲不變量 |
| Anyon | 任意子 | 2D quasiparticle, fractional statistics 二維準粒子，分數統計 |
| Abelian anyon | 阿貝爾任意子 | Braiding gives a phase 編織只給相位 |
| Non-Abelian anyon | 非阿貝爾任意子 | Braiding acts as matrix 編織以矩陣作用 |
| Fusion rules | 融合規則 | Allowed outcomes when anyons merge 任意子合併的可能結果 |
| Braiding | 編織 | Exchanging anyons in spacetime 時空中交換任意子 |
| Majorana zero mode | 馬約拉納零模 | Zero-energy self-conjugate bound state 零能自共軛束縛態 |
| Topological degeneracy | 拓撲簡併 | Ground-state degeneracy, locally indistinguishable 基態簡併，局部不可分辨 |
| Kitaev chain | Kitaev 鏈 | 1D p-wave superconductor model 一維 p 波超導模型 |
| p+ip superconductor | p+ip 超導體 | Chiral topological superconductor 手性拓撲超導體 |
| Fractional quantum Hall | 分數量子霍爾 | $\nu=5/2$ etc., anyon host 分數量子霍爾態 |
| Ising anyon | Ising 任意子 | $\sigma$ anyon, Majorana-related 與馬約拉納相關 |
| Fibonacci anyon | Fibonacci 任意子 | Universal by braiding alone 僅編織即通用 |
| Measurement-only TQC | 僅測量拓撲計算 | Replace braiding by measurements 以測量取代編織 |
| Topological order | 拓撲序 | Wen's concept beyond symmetry breaking 超越對稱破缺的序（文小剛） |
| Bulk-boundary correspondence | 體-邊對應 | Bulk invariant dictates edge modes 體不變量決定邊緣模 |
| Quasiparticle poisoning | 準粒子中毒 | Stray quasiparticle flips parity 雜散準粒子翻轉宇稱 |
| TQFT | 拓撲量子場論 | Mathematical framework 數學框架 |

---

## 1. Five Core Mental Models 五個核心心智模型

### Model 1 — Topology protects quantum information 拓撲保護量子資訊
資訊存於基態簡併流形，局部算符無法分辨簡併態，錯誤需跨越能隙或繞系統一周。保護是「指數級」而非絕對：有限尺寸下簡併分裂 $\sim e^{-L/\xi}$。
Information is stored in the ground-state degeneracy manifold; local operators cannot distinguish the degenerate states, and an error must cross the energy gap or wind around the whole system. The protection is “exponential” rather than absolute: at finite size the degeneracy splits as $\sim e^{-L/\xi}$.

$$\Delta E \sim e^{-L/\xi} \tag{1}$$
驗算 check: $L=5\xi \Rightarrow e^{-5}\approx0.0067$，即分裂壓到原尺度約 $0.7\%$ ✓。

Check: $L=5\xi \Rightarrow e^{-5}\approx0.0067$, i.e. the splitting is suppressed to about $0.7\%$ of the original scale ✓.

### Model 2 — Anyons are exotic quasiparticles 任意子是奇異準粒子
三維中粒子交換兩次等價不交換，統計只有玻色／費米；二維中交換路徑有拓撲區別，任意子相位 $e^{i\theta}$ 任意，$\theta=\pi/m$ 等分數統計由此而來。Wilczek (1982)命名 anyon。
In three dimensions, exchanging particles twice is equivalent to not exchanging them, so statistics are only bosonic or fermionic; in two dimensions, exchange paths are topologically distinct, the anyon phase $e^{i\theta}$ is arbitrary, and fractional statistics such as $\theta=\pi/m$ arise from this. Wilczek (1982) named the anyon.

### Model 3 — Fault tolerance from physics, not only engineering 容錯來自物理，非只工程
傳統糾錯靠冗餘與主動測量；拓撲方案把保護內建於哈密頓量。代價是：需要先造出並控制拓撲相本身。

Traditional error correction relies on redundancy and active measurement; the topological scheme builds protection into the Hamiltonian itself. The price is that one must first create and control the topological phase itself.

### Model 4 — Majorana zero modes are building blocks 馬約拉納零模是構建模塊
$$\gamma=\gamma^\dagger,\qquad \{\gamma_i,\gamma_j\}=2\delta_{ij} \tag{2}$$
兩個馬約拉納組成一個普通費米子 $c=(\gamma_1+i\gamma_2)/2$；資訊存在非定域宇稱 $i\gamma_1\gamma_2$ 中，單點噪聲讀不到。
Two Majoranas form one ordinary fermion $c=(\gamma_1+i\gamma_2)/2$; the information is stored in the non-local parity $i\gamma_1\gamma_2$, which single-point noise cannot read.

### Model 5 — Non-Abelian braiding is computation 非阿貝爾編織即計算
交換非阿貝爾任意子，融合空間態被酉矩陣旋轉；編織序列即量子門。Fibonacci 任意子僅編織通用；Ising 任意子（馬約拉納）編織只給 Clifford 門，需補充非拓撲的 $\pi/8$ 門或魔術態蒸餾。
On exchanging non-Abelian anyons, the fusion-space state is rotated by a unitary matrix; a braiding sequence is a quantum gate. Fibonacci anyons are universal by braiding alone; Ising anyons (Majoranas) give only Clifford gates by braiding and need a supplementary non-topological $\pi/8$ gate or magic-state distillation.

```mermaid
mindmap
  root((Topological QC 拓撲量子計算))
    Phases 拓撲相
      Chern insulator 陳絕緣體
      FQH 分數量子霍爾
      p+ip superconductor
    Anyons 任意子
      Abelian 阿貝爾
      Ising
      Fibonacci
    Majorana 馬約拉納
      Kitaev chain
      Nanowire 納米線
    Computation 計算
      Braiding 編織
      Measurement-only 僅測量
```

---

## 2. Three Fundamental Disagreements 三個根本分歧

### Disagreement 1 — Have Majorana zero modes been observed? 馬約拉納零模被觀測到了嗎？
- **Strongest pro：** 半導體-超導納米線（Mourik et al. (2012) 起）反覆見零偏壓電導峰，接近 $2e^2/h$ 量子化平台 Zhang et al. (2018)，與馬約拉納預言相符；磁場、柵壓依賴亦大致符合。
  Semiconductor–superconductor nanowires (from Mourik et al. (2012) onwards) repeatedly show a zero-bias conductance peak, approaching the quantised plateau at $2e^2/h$, Zhang et al. (2018), consistent with the Majorana prediction; the magnetic-field and gate-voltage dependences also broadly agree.
- **Strongest con：** 零偏壓峰也可由平庸 Andreev 束縛態、無序、Kondo 效應產生；多篇高調論文被撤回或數據處理受質疑。單一電導峰不是證明，需非定域性、宇稱壽命、編織統計多重證據。
  A zero-bias peak can also be produced by trivial Andreev bound states, disorder or the Kondo effect; several high-profile papers have been retracted or had their data processing questioned. A single conductance peak is not a proof; multiple lines of evidence — non-locality, parity lifetime and braiding statistics — are required.
- **Synthesis：** 社群共識轉向「多證據標準」：量子化電導 + 能隙重開 + 非定域關聯 + 宇稱讀出。截至本課寫作，編織演示仍是未竟目標。
  The community consensus is shifting to a “multi-evidence standard”: quantised conductance + gap reopening + non-local correlations + parity readout. As of the writing of this course, a braiding demonstration remains an unfinished goal.

### Disagreement 2 — Which platform: $\nu=5/2$ FQH vs semiconductor-superconductor? 哪個平台？
- **FQH side：** $\nu=5/2$ 態 Willett et al. (1987)被認為 Moore–Read 非阿貝爾序，干涉實驗 Willett et al. (2010)支持非阿貝爾統計；但溫度極低、操控任意子困難。
  The $\nu=5/2$ state, Willett et al. (1987), is believed to be Moore–Read non-Abelian order, and interferometry experiments, Willett et al. (2010), support non-Abelian statistics; but the temperature is extremely low and manipulating the anyons is difficult.
- **Nanowire side：** 柵極可調、可擴展、與半導體製程相容；但無序與平庸態模仿信號，材料質量是瓶頸。
  Gate-tunable, scalable and compatible with semiconductor fabrication; but disorder and trivial states mimic the signals, and material quality is the bottleneck.
- **Synthesis：** FQH 物理較乾淨，納米線工程較可擴展；爭議本質是「乾淨但難控」對「可控但骯髒」。
  The FQH physics is cleaner and the nanowire engineering more scalable; the dispute is essentially “clean but hard to control” versus “controllable but dirty”.

### Disagreement 3 — Topological vs conventional surface-code QEC 拓撲對傳統表面碼
- **Topological side：** 內建保護可降低糾錯開銷，邏輯錯誤率隨尺寸指數壓低，無需每步主動 syndrome 測量（理想情形）。
  Built-in protection can reduce the error-correction overhead, the logical error rate is exponentially suppressed with size, and no active syndrome measurement is needed at every step (in the ideal case).
- **Surface-code side：** 表面碼已在超導平台演示邏輯比特隨碼距改善（Google, 2023–2024）；拓撲硬件尚無邏輯比特。現實開銷比較必須用已演示數字，非理想投影。
  The surface code has already demonstrated a logical qubit improving with code distance on a superconducting platform (Google, 2023–2024); topological hardware still has no logical qubit. A realistic overhead comparison must use demonstrated numbers, not ideal projections.
- **Synthesis：** 兩者可融合：馬約拉納比特仍可用表面碼式測量糾錯（measurement-based topological codes）。融合路線或許最現實。
  The two can be fused: Majorana qubits can still use surface-code-style measurement-based error correction (measurement-based topological codes). The hybrid route may be the most realistic.

```mermaid
flowchart TD
    A[Zero-bias peak 零偏壓峰] --> B{Quantised 2e2/h? 量子化}
    B -->|No 否| C[Trivial explanation likely 平庸解釋]
    B -->|Yes 是| D{Gap reopening? 能隙重開}
    D -->|No 否| C
    D -->|Yes 是| E{Non-local correlation? 非定域關聯}
    E -->|Yes 是| F[Strong Majorana evidence 強證據]
    E -->|No 否| G[Inconclusive 未定論]
```

---

## 3. Ten Deep Questions 十條深度問題

1. 編織矩陣 $R$ 如何由交換路徑的拓撲決定？
   1. How is the braiding matrix $R$ determined by the topology of the exchange path?
2. 為何 $2n$ 個馬約拉納給 $2^{n-1}$ 維固定宇稱空間（原文 $2^n$ 說法需修正）？
   2. Why do $2n$ Majoranas give a $2^{n-1}$-dimensional fixed-parity space (the original $2^n$ statement needs correction)?
3. $\gamma=\gamma^\dagger$ 為何意味粒子即反粒子？
   3. Why does $\gamma=\gamma^\dagger$ mean the particle is its own antiparticle?
4. Kitaev 鏈在 $\mu=0$ 極限如何顯出端點零模？
   4. How does the Kitaev chain in the $\mu=0$ limit reveal end zero modes?
5. p+ip 超導體渦旋芯為何束縛馬約拉納模？
   5. Why does the vortex core of a p+ip superconductor bind a Majorana mode?
6. Fibonacci 任意子為何僅編織通用？
   6. Why are Fibonacci anyons universal by braiding alone?
7. Ising 編織為何只給 Clifford 門？
   7. Why does Ising braiding give only Clifford gates?
8. TQFT／模張量範疇如何編碼融合與編織？
   8. How do TQFT / modular tensor categories encode fusion and braiding?
9. $\nu=12/5$ Read–Rezayi 態為何預言 Fibonacci 任意子？
   9. Why does the $\nu=12/5$ Read–Rezayi state predict Fibonacci anyons?
10. 拓撲保護的「閾值」與表面碼閾值有何不同？
   10. How does the “threshold” of topological protection differ from the surface-code threshold?

---

## 4. Five Deep Dives 五個深入探討

### Deep Dive 1 — Topological phases and Chern insulators 拓撲相與陳絕緣體
二維能帶的 Berry 曲率積分給陳數：

The integral of the Berry curvature of a two-dimensional band gives the Chern number:
$$C=\frac{1}{2\pi}\int_{BZ}\Omega(\mathbf k)\,d^2k\in\mathbb Z,\qquad \sigma_{xy}=C\frac{e^2}{h} \tag{3}$$
整數量子霍爾von Klitzing (1980)是首例；Haldane (1988)無磁場陳絕緣體；拓撲絕緣體Kane & Mele (2005)把不變量推廣到時間反演對稱。體-邊對應：$C\neq0$ 必有手性邊緣模，背散射被拓撲禁止。
The integer quantum Hall effect von Klitzing (1980) was the first example; Haldane (1988) proposed a Chern insulator without a magnetic field; topological insulators Kane & Mele (2005) generalised the invariant to time-reversal symmetry. Bulk–boundary correspondence: $C\neq0$ necessarily implies chiral edge modes, and backscattering is topologically forbidden.

### Deep Dive 2 — Kitaev chain 馬約拉納的最小模型
$$H=-\mu\sum_j c_j^\dagger c_j-t\sum_j(c_j^\dagger c_{j+1}+\mathrm{h.c.})+\Delta\sum_j(c_jc_{j+1}+\mathrm{h.c.}) \tag{4}$$
Kitaev (2001)當 $|\mu|<2t$ 為拓撲相，端點各一零模；$\mu=0,t=\Delta$ 甜蜜點上，哈密頓量只耦合相鄰馬約拉納，兩端 $\gamma$ 完全解耦——非定域編碼的教科書圖像。相變點 $|\mu|=2t$ 能隙關閉。
Kitaev (2001): when $|\mu|<2t$ the chain is in the topological phase, with one zero mode at each end; at the sweet spot $\mu=0$, $t=\Delta$, the Hamiltonian couples only neighbouring Majoranas and the two end $\gamma$ modes are completely decoupled — the textbook picture of non-local encoding. At the transition point $|\mu|=2t$ the gap closes.

```mermaid
stateDiagram-v2
    [*] --> Trivial: |mu| > 2t 平庸相
    Trivial --> Topological: tune mu 調參數
    Topological --> Trivial: gap closes 能隙關閉
    Topological --> ZeroModes: end modes 端點零模
    ZeroModes --> ParityQubit: non-local parity 非定域宇稱
```

### Deep Dive 3 — Fusion, braiding and universality 融合、編織與通用性
Ising 融合：$\sigma\times\sigma=1+\psi$；Fibonacci：$\tau\times\tau=1+\tau$。融合空間維數增長率由量子維數決定，Fibonacci 為黃金比 $\phi=(1+\sqrt5)/2\approx1.618$（驗算 ✓）。編織矩陣在融合基中非對角，生成稠密酉群（Fibonacci）或 Clifford 群（Ising）。

Ising fusion: $\sigma\times\sigma=1+\psi$; Fibonacci: $\tau\times\tau=1+\tau$. The growth rate of the fusion-space dimension is set by the quantum dimension, which for Fibonacci anyons is the golden ratio $\phi=(1+\sqrt5)/2\approx1.618$ (check ✓). Braiding matrices are non-diagonal in the fusion basis and generate a dense unitary group (Fibonacci) or the Clifford group (Ising).
$$\tau\times\tau=1+\tau,\qquad d_\tau=\phi\approx1.618 \tag{5}$$

```mermaid
sequenceDiagram
    participant A as Anyon A
    participant B as Anyon B
    participant C as Anyon C
    A->>B: exchange 交換 (braid 1)
    B->>C: exchange 交換 (braid 2)
    Note over A,C: Order matters 次序重要: non-Abelian
    C->>A: fusion measurement 融合測量
```

### Deep Dive 4 — Platforms and evidence standards 平台與證據標準
納米線方案Lutchyn et al. (2010)；Oreg et al. (2010)：強自旋軌道耦合半導體 + s 波超導近鄰效應 + Zeeman 場，有效 p 波。判據清單：零偏壓峰量子化 $2e^2/h$、能隙關閉重開、兩端關聯、宇稱壽命、庫侖島宇稱效應。任何單一判據不足。FQH $\nu=5/2$ 干涉與 $\nu=12/5$Read–Rezayi (1999)提供對照路線。
The nanowire scheme Lutchyn et al. (2010)；Oreg et al. (2010): a semiconductor with strong spin–orbit coupling + s-wave superconductor proximity effect + Zeeman field gives effective p-wave pairing. The criteria checklist: zero-bias-peak quantisation at $2e^2/h$, gap closing and reopening, end-to-end correlation, parity lifetime, and the Coulomb-island parity effect. No single criterion is sufficient. FQH $\nu=5/2$ interferometry and $\nu=12/5$ Read–Rezayi (1999) provide a contrasting route.

```mermaid
gantt
    title Milestones 里程碑
    dateFormat YYYY
    section Theory 理論
    Wilczek anyons :1982, 1y
    Kitaev chain :2001, 1y
    Kitaev anyon QC :2003, 1y
    section Experiment 實驗
    Nanowire zero-bias peak :2012, 1y
    Quantised conductance claim :2018, 1y
```

### Deep Dive 5 — Measurement-only and hybrid schemes 僅測量與混合方案
Bonderson、Freedman、Nayak (2008)與後續工作：以成對宇稱測量序列模擬編織，免物理移動任意子，適合納米線網絡。魔術態蒸餾補 Ising 非通用性。與表面碼融合的「拓撲比特 + 主動糾錯」把指數保護與工程糾錯疊加，開銷估算最務實。
Bonderson, Freedman and Nayak (2008) and subsequent work: sequences of pairwise parity measurements simulate braiding, avoiding physically moving the anyons, which suits nanowire networks. Magic-state distillation supplements the non-universality of Ising anyons. The “topological qubit + active error correction” fused with the surface code stacks exponential protection on top of engineering error correction, giving the most pragmatic overhead estimates.

```mermaid
classDiagram
    class AnyonSystem 任意子系統 {
        +fusion rules 融合規則
        +braiding matrices 編織矩陣
    }
    class IsingAnyon {
        +sigma x sigma = 1 + psi
        +Clifford only 僅Clifford
    }
    class FibonacciAnyon {
        +tau x tau = 1 + tau
        +universal 通用
    }
    AnyonSystem <|-- IsingAnyon
    AnyonSystem <|-- FibonacciAnyon
```

```mermaid
pie title Evidence checklist weight 證據權重（示意）
    "Quantised conductance 量子化電導" : 25
    "Gap reopening 能隙重開" : 25
    "Non-local correlation 非定域關聯" : 30
    "Parity lifetime 宇稱壽命" : 20
```

---

## 5. Ten Numbered Solutions 十條編號詳解

1. **編織矩陣：** 交換路徑在構形空間屬辮群（braid group）非對稱群；$R$ 矩陣與 $F$ 矩陣（融合基變換）共同決定編織表示，滿足 Yang–Baxter 與六邊形方程。
   Braiding matrix: exchange paths in configuration space belong to the braid group, not the symmetric group; the $R$ matrix together with the $F$ matrix (fusion-basis change) determines the braiding representation, satisfying the Yang–Baxter and hexagon equations.
2. **簡併計數（修正原文）：** $2n$ 個馬約拉納 = $n$ 個費米子，總維數 $2^n$；固定總宇稱後 $2^{n-1}$。原文「$n$ 粒子 $2^n$ 簡併」不精確，必須註明宇稱約束。Correct counting needs the parity constraint.
   Degeneracy counting (correcting the original): $2n$ Majoranas = $n$ fermions, of total dimension $2^n$; after fixing the total parity, $2^{n-1}$. The original “$n$ particles, $2^n$ degeneracy” is imprecise; the parity constraint must be stated.
3. **自共軛：** $\gamma=\gamma^\dagger$ 表示產生算符等於湮滅算符，激發即自身反粒子，電荷不確定、能量為零（粒子-空穴對稱釘住）。
   Self-conjugacy: $\gamma=\gamma^\dagger$ means the creation operator equals the annihilation operator, the excitation is its own antiparticle, its charge is indefinite and its energy is zero (pinned by particle–hole symmetry).
4. **Kitaev 鏈零模：** 改寫 $c_j=(\gamma_{2j-1}+i\gamma_{2j})/2$，甜蜜點哈密頓量耦合 $\gamma_{2j}$ 與 $\gamma_{2j+1}$，剩 $\gamma_1,\gamma_{2N}$ 解耦，即端點零模。
   Kitaev-chain zero modes: rewriting $c_j=(\gamma_{2j-1}+i\gamma_{2j})/2$, the sweet-spot Hamiltonian couples $\gamma_{2j}$ with $\gamma_{2j+1}$, leaving $\gamma_1,\gamma_{2N}$ decoupled, i.e. the end zero modes.
5. **p+ip 渦旋：** 奇宇稱配對 + 粒子-空穴對稱，渦旋芯束縛零模Read & Green (2000)；渦旋即 Ising 任意子，編織渦旋即編織任意子。
   p+ip vortex: odd-parity pairing + particle–hole symmetry means the vortex core binds a zero mode Read & Green (2000); the vortex is an Ising anyon, and braiding vortices is braiding anyons.
6. **Fibonacci 通用：** 編織生成元在融合空間稠密（Freedman et al.），Solovay–Kitaev 保證高效近似任意門；量子維數 $\phi>1$ 是關鍵。
   Fibonacci universality: the braiding generators are dense in the fusion space (Freedman et al.), and Solovay–Kitaev guarantees efficient approximation of arbitrary gates; quantum dimension $\phi>1$ is the key.
7. **Ising 非通用：** 編織門屬 Clifford 群，經典可高效模擬（Gottesman–Knill）；需 $\pi/8$ 相位門或魔術態補足。原文特徵值表述簡化過度，應以融合基 $R$ 矩陣為準。
   Ising non-universality: the braiding gates belong to the Clifford group and are efficiently classically simulable (Gottesman–Knill); a $\pi/8$ phase gate or magic states are needed to supplement them. The original eigenvalue statement is oversimplified; the fusion-basis $R$ matrices are the proper standard.
8. **TQFT 框架：** 模張量範疇：物件=任意子類型，態射=融合空間，$F$/$R$ 符號編碼結合與編織；Chern–Simons 理論是其場論實現。
   TQFT framework: a modular tensor category — objects = anyon types, morphisms = fusion spaces, and the $F$/$R$ symbols encode associativity and braiding; Chern–Simons theory is its field-theory realisation.
9. **Read–Rezayi：** $\nu=12/5$ 為 $\nu=2+2/5$，$2/5$ 部分預言 $k=3$ Read–Rezayi 序，準空穴為 Fibonacci 任意子；實驗證據仍在累積，未定論。
   Read–Rezayi: $\nu=12/5$ is $\nu=2+2/5$, and the $2/5$ part is predicted to be $k=3$ Read–Rezayi order whose quasiholes are Fibonacci anyons; the experimental evidence is still accumulating and the matter is not settled.
10. **閾值概念：** 拓撲保護無單一「1% 閾值」；邏輯錯誤由 $e^{-L/\xi}$、熱激發 $e^{-\Delta/k_BT}$、準粒子中毒率共同決定。原文「~1%」混同表面碼閾值，須分開。Do not conflate surface-code threshold with topological protection.
   Threshold concept: topological protection has no single “1% threshold”; logical errors are determined jointly by $e^{-L/\xi}$, thermal excitation $e^{-\Delta/k_BT}$ and the quasiparticle-poisoning rate. The original “~1%” conflates this with the surface-code threshold and the two must be separated.

---

## 6. Scholars and References 學者與參考文獻

- von Klitzing, K. et al. (1980). New method for high-accuracy determination of the fine-structure constant. *Phys. Rev. Lett.* 45, 494.
- Wilczek, F. (1982). Quantum mechanics of fractional-spin particles. *Phys. Rev. Lett.* 49, 957.
- Haldane, F. D. M. (1988). Model for a quantum Hall effect without Landau levels. *Phys. Rev. Lett.* 61, 2015.
- Read, N. & Rezayi, E. (1999). Beyond paired quantum Hall states. *Phys. Rev. B* 59, 8084.
- Kitaev, A. Yu. (2001). Unpaired Majorana fermions in quantum wires. *Physics-Uspekhi* 44, 131; (2003) Fault-tolerant quantum computation by anyons. *Annals of Physics* 303, 2.
- Kane, C. L. & Mele, E. J. (2005). Quantum spin Hall effect in graphene. *Phys. Rev. Lett.* 95, 226801.
- Nayak, C. et al. (2008). Non-Abelian anyons and topological quantum computation. *Rev. Mod. Phys.* 80, 1083.
- Lutchyn, R. M. et al. (2010). Majorana fermions and a topological phase transition in semiconductor-superconductor heterostructures. *Phys. Rev. Lett.* 105, 077001.
- Mourik, V. et al. (2012). Signatures of Majorana fermions in hybrid superconductor-semiconductor nanowire devices. *Science* 336, 1003.
- Wen, X.-G. (2004). *Quantum Field Theory of Many-Body Systems*. Oxford University Press.

## 7. Study Checklist 學習清單
能寫 Kitaev 鏈哈密頓量並找甜蜜點；能正確數簡併（含宇稱）；能區分 Ising 與 Fibonacci 通用性；能列馬約拉納證據清單並批評單峰宣稱；能解釋 $e^{-L/\xi}$ 保護的有限尺寸極限。

Be able to write the Kitaev-chain Hamiltonian and find the sweet spot; be able to count the degeneracy correctly (including parity); be able to distinguish Ising from Fibonacci universality; be able to list the Majorana evidence checklist and criticise single-peak claims; be able to explain the finite-size limit of $e^{-L/\xi}$ protection.

---

## 8. Worked Examples 例題詳解（中英對照）

拓撲保護的核心量化是有限尺寸分裂。兩端馬約拉納零模相距 $L$，相干長度 $\xi$，簡併分裂約 $e^{-L/\xi}$。當 $L=3\xi$，分裂約 $e^{-3}\approx0.050$，即原能隙尺度的百分之五，保護並不強；當 $L=8\xi$，分裂約 $e^{-8}\approx0.00034$，保護才真正有力。這說明「拓撲保護」不是魔法標籤，而是需要足夠長的器件、足夠大的能隙與足夠低的溫度共同成立的指數壓低。任何宣稱拓撲比特的實驗，都應報告 $L/\xi$ 與能隙大小，否則保護程度無從判斷。

The core quantification of topological protection is finite-size splitting. For end Majorana modes separated by $L$ with coherence length $\xi$, the degeneracy splitting scales as $e^{-L/\xi}$. At $L=3\xi$ the splitting is $e^{-3}\approx0.050$, five percent of the gap scale, which is weak protection; at $L=8\xi$ it is $e^{-8}\approx0.00034$, where protection becomes genuinely strong. Topological protection is therefore not a magic label but exponential suppression requiring a long enough device, a large enough gap and low enough temperature together. Any claim of a topological qubit should report $L/\xi$ and the gap size, otherwise the degree of protection cannot be judged.

融合空間維數的增長同樣可以量化。$n$ 個 Fibonacci 任意子 $\tau$ 的融合空間維數按 Fibonacci 數列增長，漸近每加一個任意子乘以黃金比 $\phi\approx1.618$。這意味量子資訊容量隨任意子數指數增長，與普通量子比特每加一個維數翻倍同類，只是底數由二變成 $\phi$。Ising 任意子則每兩個 $\sigma$ 給一個量子比特，維數增長底數為 $\sqrt2$ 每任意子。理解量子維數，就理解為何非阿貝爾任意子能編碼量子資訊，而阿貝爾任意子只能給相位。

Fusion-space dimension growth can likewise be quantified. For $n$ Fibonacci anyons $\tau$, the fusion-space dimension grows as the Fibonacci numbers, asymptotically multiplying by the golden ratio $\phi\approx1.618$ per added anyon. Quantum information capacity therefore grows exponentially with anyon number, just as ordinary qubits double the dimension per added qubit, only with base $\phi$ instead of two. Ising anyons give one qubit per two $\sigma$ anyons, a growth base of $\sqrt2$ per anyon. Understanding quantum dimension explains why non-Abelian anyons can encode quantum information while Abelian anyons give only phases.

編織的非對易性是計算能力的來源。交換任意子一與二，再交換二與三，與相反次序給出不同酉變換，因為辮群是非阿貝爾群。這與普通粒子交換只給正負號形成鮮明對比。實驗上編織可以由物理移動任意子、或由一系列宇稱測量模擬；兩條路線的錯誤來源不同：移動怕路徑噪聲與準粒子中毒，測量怕測量保真度與反作用。選擇路線本質上是選擇你最能控制的錯誤。

The non-commutativity of braiding is the source of computational power. Exchanging anyons one and two then two and three gives a different unitary from the reverse order, because the braid group is non-Abelian. This contrasts sharply with ordinary particle exchange giving only a sign. Experimentally, braiding can be done by physically moving anyons or simulated by sequences of parity measurements; the error sources differ: movement fears path noise and quasiparticle poisoning, measurement fears measurement fidelity and back-action. Choosing a route is essentially choosing which errors you control best.

## 9. Common Pitfalls 常見誤區（中英對照）

第一個誤區是把零偏壓電導峰等同馬約拉納零模。平庸 Andreev 束縛態、無序誘導態與 Kondo 效應都能產生類似峰。正確態度是要求多重證據：量子化電導、能隙關閉重開、兩端非定域關聯、宇稱壽命與磁場依賴同時成立。單一峰只是入場券，不是證明。

The first pitfall is equating a zero-bias conductance peak with a Majorana zero mode. Trivial Andreev bound states, disorder-induced states and the Kondo effect can all produce similar peaks. The correct stance demands multiple evidence: quantised conductance, gap closing and reopening, non-local end-to-end correlation, parity lifetime and magnetic-field dependence together. A single peak is an entry ticket, not a proof.

第二個誤區是認為拓撲保護免除一切糾錯。有限溫度激發、準粒子中毒、控制錯誤與測量錯誤仍然存在，實際器件仍需主動糾錯或至少錯誤偵測。拓撲保護降低的是局部噪聲造成的邏輯錯誤率，不取消系統工程。把拓撲與表面碼對立是假二分，混合方案正是主流務實路線。

The second pitfall is believing topological protection removes all error correction. Thermal excitation, quasiparticle poisoning, control errors and measurement errors remain, and real devices still need active correction or at least error detection. Topological protection lowers the logical error rate from local noise; it does not abolish systems engineering. Opposing topology to surface codes is a false dichotomy, and hybrid schemes are the pragmatic mainstream.

第三個誤區是混淆拓撲絕緣體與拓撲超導體。拓撲絕緣體邊緣態是普通電子態，受時間反演對稱保護；拓撲超導體邊緣或渦旋束縛馬約拉納零模，屬非阿貝爾範疇。兩者共享拓撲不變量語言，物理後果卻完全不同，考試與論文中必須分清。

The third pitfall is confusing topological insulators with topological superconductors. Topological-insulator edge states are ordinary electron states protected by time-reversal symmetry; topological superconductors bind Majorana zero modes at edges or vortices, in the non-Abelian category. They share the language of topological invariants but have completely different physical consequences, and must be distinguished in examinations and papers.

## 10. Historical Timeline 歷史脈絡（中英對照）

歷史主線如下：1980年整數量子霍爾效應發現拓撲不變量進入凝聚態物理；1982年 Wilczek 命名任意子；1988年 Haldane 提出無磁場陳絕緣體；1999年 Read 與 Rezayi 預言非阿貝爾分數量子霍爾態；2001年 Kitaev 提出馬約拉納鏈；2003年 Kitaev 形式化任意子容錯計算；2005年 Kane 與 Mele 提出量子自旋霍爾效應；2010年半導體納米線方案提出；2012年起零偏壓峰實驗浪潮；此後證據標準不斷提高，編織演示仍是未竟目標。每一步都把數學拓撲更深地嵌入物理器件。

The historical thread runs as follows: the 1980 integer quantum Hall effect brought topological invariants into condensed-matter physics; Wilczek named anyons in 1982; Haldane proposed a field-free Chern insulator in 1988; Read and Rezayi predicted non-Abelian fractional quantum Hall states in 1999; Kitaev proposed the Majorana chain in 2001 and formalised anyon fault-tolerant computation in 2003; Kane and Mele proposed the quantum spin Hall effect in 2005; semiconductor-nanowire proposals came in 2010; zero-bias-peak experiments surged from 2012; evidence standards have risen since, with braiding still undemonstrated. Each step embeds mathematical topology deeper into physical devices.

## 11. Exam-Style Practice 考試式練習（中英對照）

練習一：寫出 Kitaev 鏈拓撲相條件並解釋能隙關閉點。答案要點：$|\mu|<2t$ 為拓撲相，$|\mu|=2t$ 能隙關閉，相變發生，端點零模出現或消失。練習二：四個馬約拉納固定宇稱空間維數多少？答案：總維數 $2^2=4$，固定宇稱後 $2$，即一個量子比特。練習三：為何 Ising 編織不通用？答案：編織門屬 Clifford 群，經典可模擬，需魔術態補足。練習四：$L/\xi$ 由三增至六，分裂壓低多少倍？答案：$e^{-3}\approx0.05$ 倍，即再壓低約二十分之一。

Exercise one: state the Kitaev-chain topological condition and explain the gap-closing point. Key points: $|\mu|<2t$ is topological, the gap closes at $|\mu|=2t$ where the transition occurs and end modes appear or vanish. Exercise two: what is the fixed-parity dimension for four Majoranas? Answer: total dimension $2^2=4$, fixed parity $2$, one qubit. Exercise three: why is Ising braiding not universal? Answer: braiding gates lie in the Clifford group, classically simulable, needing magic states. Exercise four: if $L/\xi$ rises from three to six, by what factor is splitting suppressed? Answer: $e^{-3}\approx0.05$, about twentyfold further suppression.

## 12. Further Reading 延伸閱讀（中英對照）

延伸閱讀建議順序：先讀 Nayak 等人2008年綜述建立全圖，再讀 Kitaev 2003年原文理解形式化，然後讀 Wen 的拓撲序章節補概念根源，最後追蹤納米線實驗的證據爭論以訓練批判判斷。數學背景不足者可先補辮群與範疇論入門，但不必等數學完備才開始物理理解，兩者可並行推進。

Suggested reading order: first the 2008 Nayak et al. review for the full map, then Kitaev 2003 for the formalism, then Wen on topological order for conceptual roots, and finally the nanowire evidence debates to train critical judgement. Those lacking mathematical background can add braid groups and category theory in parallel; complete mathematics is not a prerequisite for beginning the physics.

## 13. Notation and Glossary 記號與詞彙（中英對照）

本課記號約定如下：$\gamma$ 表示馬約拉納算符，$\sigma$ 與 $\tau$ 分別表示 Ising 與 Fibonacci 任意子，$F$ 矩陣描述融合基變換，$R$ 矩陣描述交換編織，$\xi$ 為相干長度，$\Delta$ 為超導能隙。閱讀文獻時先確認作者記號，因為同一符號在不同子領域可指不同對象，例如 $\sigma$ 既可指任意子也可指 Pauli 矩陣，靠上下文與定義區分。建立個人記號表是避免誤讀的簡單習慣。

Notation in this course is as follows: $\gamma$ denotes Majorana operators, $\sigma$ and $\tau$ denote Ising and Fibonacci anyons respectively, $F$-matrices describe fusion-basis changes, $R$-matrices describe exchange braiding, $\xi$ is coherence length and $\Delta$ the superconducting gap. When reading literature, confirm each author's notation first, because the same symbol can denote different objects in different subfields; for example $\sigma$ can mean an anyon or a Pauli matrix, distinguished by context and definition. Keeping a personal notation table is a simple habit against misreading.

最後總結學習路線：先掌握拓撲不變量與體邊對應，再理解任意子融合與編織，然後進入馬約拉納模型與平台證據，最後評估混合容錯方案。每一步都問兩個問題：保護機制是什麼，證據標準是什麼。能同時回答理論與證據，才算真正進入這個領域，而非只記住口號。

Finally, the study route: master topological invariants and bulk-boundary correspondence first, then anyon fusion and braiding, then Majorana models and platform evidence, and finally hybrid fault-tolerance schemes. At each step ask two questions: what is the protection mechanism, and what is the evidence standard? Answering both theory and evidence marks real entry into the field, rather than remembering slogans.
