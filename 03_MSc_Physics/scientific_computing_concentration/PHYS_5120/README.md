# PHYS 5120 — Computational Energy Materials 計算能源材料

> HKUST PHYS_5120 | Advanced MSc physics, scientific computing concentration

計算能源材料研究如何用量子力學、統計力學與數據方法，在真正合成之前預測電池、太陽能電池、催化劑、燃料電池、熱電材料與儲氫材料的性質。它不是把實驗室搬進電腦那麼簡單，而是建立一條可審查的推理鏈：從原子種類與晶體結構出發，計算電子密度與總能量，再推導電壓、帶隙、吸附自由能、離子遷移勢壘與穩定性，最後把誤差與不確定性一併交給實驗者。若只報告一個漂亮數字而隱藏泛函、贗勢、k 點、超胞尺寸與參考態，結果即使精確到小數後四位也沒有科學價值。

Computational energy materials research uses quantum mechanics, statistical mechanics, and data methods to predict the properties of batteries, solar cells, catalysts, fuel cells, thermoelectrics, and hydrogen-storage materials before synthesis. It is not simply moving a laboratory into a computer; it builds an auditable chain of reasoning from atomic species and crystal structure to electron density and total energy, then to voltage, band gap, adsorption free energy, ion-migration barriers, and stability, finally handing experimentalists the errors and uncertainties as well. A beautiful number reported without its functional, pseudopotential, k-point mesh, supercell size, and reference states has no scientific value, however many decimal places it carries.

本課程的核心問題是「哪一種材料值得做、為什麼值得做、以及計算在甚麼條件下會誤導我們」。密度泛函理論（DFT）提供基態能量與力的主力引擎；分子動力學與聲子計算把有限溫度與無序帶回來；多體微擾與激子理論修正光吸收；高通量篩選把單一材料計算擴展成數以萬計的候選庫；機器學習勢函數則嘗試以接近 DFT 的精度換取大得多的時間與長度尺度。五者缺一，結論就容易在某個尺度上崩塌。

The central question of this course is which material is worth making, why it is worth making, and under what conditions computation will mislead us. Density functional theory (DFT) is the main engine for ground-state energies and forces; molecular dynamics and phonon calculations restore finite temperature and disorder; many-body perturbation and exciton theory correct optical absorption; high-throughput screening scales single-material calculations to libraries of tens of thousands of candidates; and machine-learning potentials try to trade near-DFT accuracy for far larger time and length scales. Remove any one of the five and conclusions tend to collapse at some scale.

## 雙語關鍵概念表 Bilingual Key Concepts

| English | 中文 | Meaning in energy materials | 在能源材料中的意義 |
|---|---|---|---|
| Density functional theory (DFT) | 密度泛函理論 | Ground-state energy from electron density | 由電子密度求基態能量 |
| Kohn–Sham equations | Kohn–Sham 方程 | Auxiliary non-interacting orbitals | 輔助的無相互作用軌道 |
| Exchange–correlation functional | 交換關聯泛函 | Approximate many-body energy term | 近似多體能量的泛函 |
| Pseudopotential / PAW | 贗勢／投影綴加波 | Replace core electrons efficiently | 高效處理芯電子 |
| Plane-wave cutoff | 平面波截斷能 | Basis completeness control | 控制基組完備性 |
| Brillouin zone sampling | 布里淵區取樣 | k-point integration accuracy | k 點積分精度 |
| Formation energy | 形成能 | Energy vs elemental references | 相對元素參考態的能量 |
| Convex hull | 凸包 | Thermodynamic stability construction | 熱力學穩定性判據 |
| Energy above hull | 高於凸包能量 | Metastability measure | 亞穩程度量度 |
| Band gap | 帶隙 | Minimum electronic excitation | 最低電子激發能量 |
| Density of states | 態密度 | States per energy interval | 每能量區間的態數 |
| Fermi level | 費米能級 | Electron chemical potential at 0 K | 0 K 電子化學勢 |
| Defect formation energy | 缺陷形成能 | Cost of vacancy/interstitial/dopant | 空位、間隙或摻雜成本 |
| Charge transition level | 電荷躍遷能級 | Fermi level where charge state changes | 電荷態改變的費米能級 |
| Nudged elastic band (NEB) | 微動彈性帶 | Minimum-energy path and barrier | 最小能量路徑與勢壘 |
| Migration barrier | 遷移勢壘 | Activation energy for ion hopping | 離子跳躍活化能 |
| Adsorption free energy | 吸附自由能 | Intermediate binding strength | 中間體結合強度 |
| Computational hydrogen electrode | 計算氫電極 | Electrochemical free-energy reference | 電化學自由能參考 |
| Overpotential | 過電勢 | Extra voltage beyond equilibrium | 超出平衡的額外電壓 |
| Volcano plot | 火山圖 | Activity vs binding descriptor | 活性對結合描述符 |
| Sabatier principle | Sabatier 原理 | Optimal intermediate binding | 中間體結合要適中 |
| Shockley–Queisser limit | Shockley–Queisser 極限 | Detailed-balance solar efficiency cap | 細緻平衡太陽效率上限 |
| Absorption coefficient | 吸收係數 | Light attenuation per length | 單位長度光衰減 |
| Exciton binding energy | 激子束縛能 | Electron–hole pair binding | 電子電洞對束縛 |
| Phonon spectrum | 聲子譜 | Lattice vibrations and stability | 晶格振動與穩定性 |
| Ab initio molecular dynamics | 第一性原理分子動力學 | DFT forces drive atomic motion | DFT 力驅動原子運動 |
| Machine-learning potential | 機器學習勢函數 | Learned energy/force surrogate | 學習得到的能量力代理模型 |
| Active learning | 主動學習 | Query most informative structures | 挑選最有資訊的結構 |
| High-throughput screening | 高通量篩選 | Funnel over large candidate sets | 大候選集漏斗篩選 |
| Uncertainty quantification | 不確定性量化 | Error bars on predictions | 預測的誤差範圍 |
| Polaron | 極化子 | Carrier self-trapped by lattice distortion | 載子被晶格畸變自陷 |
| Solid electrolyte interphase | 固態電解質界面膜 | Battery passivation layer | 電池鈍化層 |
| Dendrite | 枝晶 | Metal filament causing short circuit | 造成短路的金屬絲 |
| Theoretical capacity | 理論容量 | Charge per mass from stoichiometry | 由化學計量得的單位質量電荷 |
| Open-circuit voltage | 開路電壓 | Equilibrium cell voltage | 電池平衡電壓 |

## 五個核心心智模型 Five Core Mental Models

### 心智模型 1：能量地景決定一切熱力學命運

第一個心智模型是把材料看成能量地景上的一個點：成分、結構、磁序、缺陷濃度與表面終端共同定義座標，總能量（有限溫度時是自由能）定義高度。穩定相是地景的低谷，亞穩相是被勢壘保護的局部低谷，分解則是沿著成分方向滑向凸包的過程。電池電壓、相變驅動力、溶解傾向與合成難度，本質上都是地景上兩點的高度差或斜率。學會先問「相對於甚麼參考態、沿哪條反應路徑」，就避免了大半的錯誤結論。

The first mental model treats a material as a point on an energy landscape: composition, structure, magnetic order, defect concentration, and surface termination define the coordinates, while total energy — free energy at finite temperature — defines the height. Stable phases are valleys, metastable phases are local minima protected by barriers, and decomposition is sliding toward the convex hull along composition directions. Battery voltage, phase-transformation driving force, dissolution tendency, and synthesis difficulty are all height differences or slopes on this landscape. Asking first "relative to what reference state, along which reaction path" prevents most wrong conclusions.

### 心智模型 2：電子密度是橋，泛函是橋的弱點

第二個心智模型來自 Hohenberg 與 Kohn (1964) 的定理：基態電子密度原則上決定一切基態性質；Kohn 與 Sham (1965) 把問題改寫成一組輔助軌道方程，把未知部分全部塞進交換關聯泛函。於是 DFT 的威力與弱點同源：我們用一個近似泛函換取可計算性。LDA 與 GGA 對結構與能量差往往可靠，卻系統性低估帶隙、過度離域局域電子、弱處理色散力。理解每一種誤差的物理來源，比記住哪個泛函「最好」重要得多。

The second mental model comes from the theorem of Hohenberg and Kohn (1964): the ground-state electron density in principle determines all ground-state properties. Kohn and Sham (1965) recast the problem as auxiliary orbital equations, pushing everything unknown into the exchange–correlation functional. DFT's power and weakness thus share one origin: we trade an approximate functional for computability. LDA and GGA are often reliable for structures and energy differences, yet systematically underestimate band gaps, over-delocalize localized electrons, and treat dispersion poorly. Understanding the physical source of each error matters far more than memorizing which functional is "best."

$$E[n]=T_s[n]+\int v_{\mathrm{ext}}(\mathbf r)n(\mathbf r)\,d\mathbf r+E_{\mathrm H}[n]+E_{\mathrm{xc}}[n]$$

$$\left[-\frac{\hbar^2}{2m}\nabla^2+v_{\mathrm{ext}}(\mathbf r)+v_{\mathrm H}(\mathbf r)+v_{\mathrm{xc}}(\mathbf r)\right]\psi_i(\mathbf r)=\varepsilon_i\psi_i(\mathbf r)$$

### 心智模型 3：描述符壓縮物理，但也會壓掉物理

第三個心智模型是描述符思維：用少數可計算量——吸附自由能、d 帶中心、帶隙、形成能、遷移勢壘——去排序成千上萬種材料。描述符之所以有效，是因為化學趨勢常由一兩個主導機制控制，例如催化中的 Sabatier 原理。描述符之所以危險，也是同一原因：當機制改變、表面重構、溶劑或電場介入時，單一數字會把本質不同的材料壓成同一名次。好的篩選設計會同時保留描述符與它的失效條件。

The third mental model is descriptor thinking: rank tens of thousands of materials by a few computable quantities — adsorption free energy, d-band centre, band gap, formation energy, migration barrier. Descriptors work because chemical trends are often controlled by one or two dominant mechanisms, such as the Sabatier principle in catalysis. They are dangerous for the same reason: when the mechanism changes, or surfaces reconstruct, or solvent and electric fields intervene, a single number compresses fundamentally different materials into one ranking. Good screening design keeps both the descriptor and its failure conditions in view.

### 心智模型 4：尺度之間必須交接，不能跳躍

第四個心智模型是尺度交接：電子尺度的 DFT 給出能量與力，原子尺度的分子動力學與動力學蒙特卡洛給出擴散與形貌，介觀尺度的相場模型給出枝晶與裂紋，器件尺度的連續模型給出電流電壓曲線。每一層都把下層的輸出壓縮成參數，也把下層的誤差放大或平均。直接用一個 DFT 勢壘宣稱電池壽命，或用器件效率反推單一原子機制，都是跳過交接的錯誤。專業判斷表現在知道哪一層的近似主導總誤差。

The fourth mental model is scale hand-off: electronic-scale DFT gives energies and forces; atomistic molecular dynamics and kinetic Monte Carlo give diffusion and morphology; mesoscale phase-field models give dendrites and cracks; device-scale continuum models give current–voltage curves. Each layer compresses the output of the layer below into parameters and either amplifies or averages its errors. Claiming battery lifetime directly from one DFT barrier, or inferring a single atomic mechanism from device efficiency, skips the hand-off. Professional judgement means knowing which layer's approximation dominates the total error.

### 心智模型 5：預測必須帶誤差棒，否則只是意見

第五個心智模型是把每個計算結果看成帶誤差棒的測量。數值收斂誤差可以壓到毫電子伏特，泛函誤差卻常達十分之一電子伏特量級，模型誤差——忽略溶劑、無序、界面、有限溫度——甚至更大。當兩個候選材料的描述符相差小於誤差棒時，正確結論不是選第一名，而是承認並列並設計能區分它們的下一步計算或實驗。這種誠實不是保守，而是讓篩選真正能加速發現的條件。

The fifth mental model treats every computed result as a measurement with error bars. Numerical convergence error can be squeezed to millielectronvolts, but functional error is often of order a tenth of an electronvolt, and model error — neglecting solvent, disorder, interfaces, finite temperature — can be larger still. When two candidates differ by less than the error bar, the correct conclusion is not to pick the winner but to declare a tie and design the next calculation or experiment that can separate them. This honesty is not conservatism; it is what allows screening to genuinely accelerate discovery.

```mermaid
flowchart TD
    A[Crystal structure and composition] --> B[DFT total energy and forces]
    B --> C[Stability: convex hull]
    B --> D[Electronic structure: gap and bands]
    B --> E[Barriers: NEB and phonons]
    C --> F[Descriptor ranking with error bars]
    D --> F
    E --> F
    F --> G{Within uncertainty?}
    G -->|No| H[Prioritize synthesis]
    G -->|Yes| I[Higher-level theory or experiment]
    I --> F
```


## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧 1：高通量篩選是發現引擎，還是偏差放大器？

支持高通量篩選的一方最強論證是規模與系統性：Jain 等人 (2013) 建立的 Materials Project 與 Curtarolo 等人 (2012) 的 AFLOW 把數十萬種化合物的能量、結構與性質放在同一計算協議下，使「先算後做」成為可能；許多電池正極與太陽能吸收材料正是先在數據庫中被標記、後在實驗室被驗證。統一協議還讓誤差可比較、可校正，這是零散文獻數據做不到的。沒有這種規模，材料搜索空間的組合爆炸根本無法應對。

The strongest argument for high-throughput screening is scale with system: the Materials Project of Jain (2013) and AFLOW of Curtarolo (2012) place energies, structures, and properties of hundreds of thousands of compounds under one computational protocol, making "compute first, synthesize second" practical; many battery cathodes and solar absorbers were flagged in databases before laboratory verification. A uniform protocol also makes errors comparable and correctable, which scattered literature data cannot offer. Without this scale, the combinatorial explosion of materials space is simply unmanageable.

反對的一方最強論證是偏差的系統性：數據庫主要包含有序、化學計量、零溫基態結構，而真實能源材料充滿無序、非化學計量、界面與亞穩相；篩選條件本身——例如只保留凸包上化合物——會系統性排除可合成的亞穩材料，而許多實用材料恰恰是亞穩的。更隱蔽的是，篩選漏斗每一層的假陰性不可見：被錯誤泛函淘汰的材料永遠不會出現在驗證名單上，於是成功率被高估。規模放大了正確趨勢，也同樣放大了協議的盲點。

The strongest opposing argument is systematic bias: databases mostly contain ordered, stoichiometric, zero-temperature ground-state structures, whereas real energy materials are full of disorder, non-stoichiometry, interfaces, and metastable phases; screening criteria themselves — such as keeping only on-hull compounds — systematically exclude synthesizable metastable materials, yet many practical materials are exactly metastable. More insidiously, false negatives at each funnel layer are invisible: materials wrongly eliminated by a functional never reach the validation list, so success rates are overestimated. Scale amplifies correct trends and protocol blind spots alike.

### 根本分歧 2：機器學習勢函數會取代 DFT 動力學，還是永遠只是插值器？

支持取代的一方最強論證是速度與尺度的數量級躍升：Behler 與 Parrinello (2007) 的神經網絡勢、Bartók 等人 (2010) 的高斯近似勢，以及 Batzner 等人 (2022) 的等變網絡 NequIP，證明只要訓練集覆蓋相關構型空間，機器學習勢就能以接近 DFT 的力精度運行大幾個數量級的體系與時間，使電解質界面、枝晶生長與非晶相變第一次可直接模擬。主動學習還能自動發現訓練集的空洞並補算，形成自我修正的閉環。

The strongest argument for replacement is the orders-of-magnitude leap in speed and scale: the neural-network potentials of Behler and Parrinello (2007), the Gaussian approximation potentials of Bartók (2010), and the equivariant NequIP networks of Batzner (2022) show that, given training data covering the relevant configuration space, machine-learning potentials run systems and times orders of magnitude larger at near-DFT force accuracy, making electrolyte interfaces, dendrite growth, and amorphous phase transitions directly simulable for the first time. Active learning can even find holes in the training set and fill them, forming a self-correcting loop.

反對的一方最強論證是外推的不可靠與誤差的沉默：機器學習勢本質上是高維插值器，在訓練分佈之外——新鍵型、極端壓力、罕見反應通道——它不會報錯，只會給出平滑而錯誤的力，模擬還能跑得很「穩定」。能源材料最關鍵的事件恰恰是稀有事件：成核、斷鍵、界面重構。沒有不確定性估計與回退到 DFT 的機制，長模擬只是把短模擬的偏差積分得更久。取代論成立的前提，是把驗證與主動學習的成本算進總賬。

The strongest opposing argument is unreliable extrapolation with silent errors: a machine-learning potential is fundamentally a high-dimensional interpolator, and outside its training distribution — new bond types, extreme pressure, rare reaction channels — it does not raise an error; it returns smooth, wrong forces while the simulation still looks stable. Yet the decisive events in energy materials are precisely rare events: nucleation, bond breaking, interface reconstruction. Without uncertainty estimates and a fallback to DFT, a long simulation merely integrates the bias of a short one for longer. The replacement thesis holds only when validation and active-learning costs are counted in the total.

### 根本分歧 3：應該追求更高階的電子結構理論，還是更真實的結構模型？

支持更高階理論的一方最強論證是定性正確性：半局域 DFT 對帶隙、電荷轉移、局域 d/f 電子的錯誤不是小修正而是定性錯誤，例如把絕緣體算成金屬；GW 近似（Hedin, 1965）與 Bethe–Salpeter 方程能給出準粒子帶隙與激子吸收，雜化泛函與 DFT+U 能恢復局域磁矩與氧化還原能級。當結論取決於能級對齊或光吸收邊時，用便宜泛函算一千個錯誤結構，不如用正確理論算十個。

The strongest argument for higher-level theory is qualitative correctness: semi-local DFT errors for band gaps, charge transfer, and localized d/f electrons are not small corrections but qualitative failures, such as predicting a metal for an insulator; the GW approximation (Hedin, 1965) and the Bethe–Salpeter equation deliver quasiparticle gaps and excitonic absorption, while hybrid functionals and DFT+U restore local moments and redox levels. When conclusions hinge on level alignment or absorption edges, computing ten structures with correct theory beats computing a thousand with a cheap functional.

反對的一方最強論證是「垃圾進、垃圾出」的結構版：真實電極是多晶、含缺陷、被電解液浸潤、處於電位控制之下；對一個理想化小晶胞做 GW，精度再高也回答不了界面電荷轉移或無序導致的帶尾。有限溫度熵、構型無序與溶劑效應對自由能的貢獻常超過泛函改進帶來的差異。資源有限時，先把模型做真實——大超胞、系綜平均、顯式溶劑——再談理論階梯，往往更接近實驗。

The strongest opposing argument is the structural version of garbage in, garbage out: real electrodes are polycrystalline, defective, wetted by electrolyte, and held under potential control; GW on an idealized small cell, however precise, cannot answer questions about interfacial charge transfer or disorder-induced band tails. Finite-temperature entropy, configurational disorder, and solvent effects often contribute more to free energies than functional improvements do. With finite resources, making the model realistic first — large supercells, ensemble averaging, explicit solvent — and climbing the theory ladder second is usually closer to experiment.

```mermaid
flowchart LR
    A[Fixed compute budget] --> B{Where is dominant error?}
    B -->|Functional: gap, localization| C[Hybrid, DFT+U, GW/BSE]
    B -->|Structure: disorder, interface| D[Large supercell, AIMD, ensembles]
    B -->|Sampling: rare events| E[ML potential plus active learning]
    C --> F[Compare against experiment]
    D --> F
    E --> F
    F --> A
```

## 十個深度問題 Ten Deep Questions

1. **為甚麼 Kohn–Sham 本徵值之差一般不等於真實帶隙，甚麼情況下它又恰好可用作趨勢指標？** Why is the Kohn–Sham eigenvalue gap generally not the true band gap, and when can it still serve as a trend indicator?
2. **凸包上能量為零是否保證可合成？高於凸包 50 meV/atom 的材料又該如何判斷？** Does zero energy above hull guarantee synthesizability, and how should a material 50 meV/atom above the hull be judged?
3. **電池電壓計算中，忽略熵與體積功在甚麼溫度與反應類型下會造成不可接受的誤差？** When do neglected entropy and volume work cause unacceptable errors in computed battery voltages?
4. **吸附自由能火山圖的峰值為甚麼常被標度關係鎖死，打破標度關係的物理途徑有哪些？** Why is the volcano-plot peak often locked by scaling relations, and what physical routes break them?
5. **遷移勢壘低是否必然意味著離子電導率高？載子濃度與相關效應如何改變結論？** Does a low migration barrier necessarily imply high ionic conductivity, and how do carrier concentration and correlations change the answer?
6. **缺陷形成能依賴費米能級與化學勢，這如何決定摻雜極限與補償機制？** How do Fermi-level and chemical-potential dependences of defect formation energies determine doping limits and compensation?
7. **Shockley–Queisser 極限的假設在鈣鈦礦、多結與熱載子電池中分別被哪一條放寬？** Which Shockley–Queisser assumptions are relaxed in perovskite, multi-junction, and hot-carrier cells respectively?
8. **機器學習勢的力誤差為 30 meV/Å 時，長時間分子動力學的能量漂移與相變溫度誤差如何估計？** With force errors of 30 meV/Å, how does one estimate energy drift and phase-transition temperature error in long molecular dynamics?
9. **聲子譜出現虛頻是否必然表示材料不存在？有限溫度非諧效應如何挽救它？** Does an imaginary phonon frequency necessarily mean a material cannot exist, and how can finite-temperature anharmonicity rescue it?
10. **篩選漏斗中每一層的假陰性率如何估計，總發現率對最弱一層的敏感度有多高？** How can false-negative rates at each screening layer be estimated, and how sensitive is overall discovery yield to the weakest layer?

這十個問題的共同點是它們都不能靠背誦定義回答，必須把公式、誤差來源與具體材料情境連起來。例如第一題要求區分基態 DFT 的變分對象與激發態性質，第二題要求把熱力學穩定性與合成動力學分開，第八題要求把微觀力誤差傳播到宏觀觀測量。能在新材料上即時完成這種傳播，才算真正理解計算能源材料。

What these ten questions share is that none can be answered by reciting definitions; each requires connecting formulas, error sources, and concrete material situations. The first demands separating the variational object of ground-state DFT from excitation properties, the second separating thermodynamic stability from synthesis kinetics, and the eighth propagating microscopic force errors to macroscopic observables. Performing that propagation on the fly for a new material is the real test of understanding computational energy materials.

```mermaid
mindmap
  root((Energy Materials))
    Batteries
      Voltage and capacity
      Ion migration
      Interfaces and SEI
    Solar
      Band gap and absorption
      Defects and doping
      Excitons
    Catalysis
      Adsorption free energy
      Scaling relations
      Overpotential
    Methods
      DFT and GW
      AIMD and phonons
      ML potentials
      Screening funnels
```


## Deep Dive 1：DFT 實務——收斂、泛函與誤差預算

一次可信的 DFT 計算始於收斂測試而非生產運行：平面波截斷能決定基組完備性，k 點網格決定布里淵區積分精度，超胞尺寸決定缺陷與吸附質的週期像相互作用，力與能量閾值決定幾何優化是否真正到達極小值。經驗法則是把目標性質的容忍誤差先定下來——例如形成能要準到 10 meV/atom、勢壘要準到 50 meV——再逐一加密參數直到變化小於容忍值的一半。Perdew 等人 (1996) 的 PBE 泛函至今仍是能源材料篩選的主力，因為它在成本與能量差精度之間取得了經過大量驗證的平衡；但使用者必須知道它低估帶隙、弱處理範德華力、且對強關聯氧化物需要 +U 或雜化修正。

A trustworthy DFT calculation begins with convergence tests, not production runs: the plane-wave cutoff sets basis completeness, the k-point mesh sets Brillouin-zone integration accuracy, supercell size sets periodic-image interactions for defects and adsorbates, and force and energy thresholds decide whether geometry optimization truly reached a minimum. The practical rule is to fix the target tolerance first — say 10 meV/atom for formation energies, 50 meV for barriers — then refine each parameter until changes fall below half the tolerance. The PBE functional of Perdew (1996) remains the workhorse of energy-materials screening because its cost-versus-accuracy balance for energy differences is extensively validated; but users must know it underestimates gaps, treats van der Waals forces weakly, and needs +U or hybrid corrections for strongly correlated oxides.

贗勢與 PAW 數據集的選擇同樣是物理選擇而非技術細節：把半芯態納入價電子會提高成本，卻改善高壓、短鍵與磁性體系的精度；不同數據集的參考能量不可直接相減，跨協議比較形成能是常見的低級錯誤。磁序也要顯式探索——鐵磁、反鐵磁與非磁解的能量差可達每原子數百毫電子伏特，漏掉正確磁基態會讓後續所有性質失真。自旋軌道耦合對含鉛、鉍、碘的材料（如鈣鈦礦）會顯著改變帶邊分裂，篩選時忽略它可能錯排候選名次。

Pseudopotential and PAW dataset choices are likewise physics choices, not technical details: including semi-core states as valence costs more but improves accuracy under pressure, for short bonds, and in magnetic systems; reference energies from different datasets cannot be subtracted directly, and comparing formation energies across protocols is a common elementary error. Magnetic order must be explored explicitly — ferromagnetic, antiferromagnetic, and non-magnetic solutions can differ by hundreds of meV per atom, and missing the correct magnetic ground state distorts every subsequent property. Spin–orbit coupling significantly splits band edges in lead-, bismuth-, and iodine-bearing materials such as perovskites, and ignoring it in screening can misrank candidates.

$$E_{\mathrm{form}}=E(\mathrm{A}_x\mathrm{B}_y)-x\mu_{\mathrm A}-y\mu_{\mathrm B}$$

誤差預算的正確做法是把三類誤差分開報告：數值誤差（收斂）、泛函誤差（與實驗或高階理論的系統偏差）、模型誤差（結構理想化）。三者中只有第一類能靠加計算資源消除；第二類靠校正方案與基準集，第三類靠更真實的模型。把總能量印到小數後六位並不能減少後兩類誤差，反而製造虛假精確感。成熟的計算報告會寫明：「PBE 形成能 -0.42 eV/atom，數值收斂 ±0.01，泛函系統誤差約 ±0.1，忽略振動熵。」

Correct error budgeting reports three error classes separately: numerical error from convergence, functional error as systematic deviation from experiment or higher theory, and model error from structural idealization. Only the first yields to more computer time; the second needs correction schemes and benchmarks, the third more realistic models. Printing total energies to six decimals reduces neither of the latter two and manufactures false precision. A mature computational report reads: "PBE formation energy -0.42 eV/atom, numerical convergence ±0.01, functional systematic error about ±0.1, vibrational entropy neglected."

```mermaid
flowchart TD
    A[Choose structure and magnetic order] --> B[Converge cutoff and k-points]
    B --> C[Relax geometry to force threshold]
    C --> D{Property type}
    D -->|Energy difference| E[PBE plus corrections]
    D -->|Band gap and optics| F[Hybrid or GW/BSE]
    D -->|Strong correlation| G[DFT+U or DMFT check]
    E --> H[Report with error budget]
    F --> H
    G --> H
```

## Deep Dive 2：電池材料——電壓、容量、擴散與界面

鋰離子電池正極的平均電壓可以由兩個成分的總能量差直接估計：把鋰從陰極取出所需的能量除以轉移電荷，就是開路電壓的一級近似，這正是 Aydinol 等人 (1997) 以第一性原理預測正極電壓的經典思路。這個估計忽略熵與體積功，在室溫下通常誤差在零點幾伏特以內，足以排序候選材料；但要預測電壓曲線的平台與階梯，必須考慮中間成分的有序相與兩相反應，凸包構造在此給出完整的電壓階梯。陰離子氧化還原、氧釋放與電壓滯後則提醒我們，熱力學電壓與實際充放電曲線之間隔著動力學與結構重排。

The average voltage of a lithium-ion cathode can be estimated directly from total-energy differences between two compositions: the energy to remove lithium from the cathode divided by transferred charge gives a first approximation to open-circuit voltage, the classic first-principles idea of Aydinol (1997). Neglecting entropy and volume work typically leaves errors within a few tenths of a volt at room temperature, enough to rank candidates; but predicting plateaus and steps in voltage curves requires ordered intermediate phases and two-phase reactions, where the convex-hull construction yields the full voltage staircase. Anion redox, oxygen release, and voltage hysteresis remind us that kinetics and structural rearrangement stand between thermodynamic voltage and real charge–discharge curves.

$$V\approx -\frac{E(\mathrm{Li}_{x_2}\mathrm{Host})-E(\mathrm{Li}_{x_1}\mathrm{Host})-(x_2-x_1)E(\mathrm{Li})}{(x_2-x_1)e}$$

離子擴散由遷移勢壘與載子濃度共同決定：NEB 方法給出最小能量路徑上的鞍點能量，跳躍率服從 Arrhenius 律，擴散係數再乘上跳躍距離平方與幾何因子。固態電解質的篩選因此同時看勢壘與鋰亞晶格的無序程度——許多超離子導體的秘密不是單一低勢壘，而是平坦的能量地景與大量部分佔據的位點。界面是電池計算最難也最重要的部分：電極與電解質接觸時的電荷轉移、分解反應與固態電解質界面膜的形成，決定了壽命與安全性，卻需要大尺度、有限溫度、電位控制的模型，恰是機器學習勢與主動學習最有價值的戰場。

Ion diffusion is set jointly by migration barriers and carrier concentration: the NEB method gives the saddle-point energy along the minimum-energy path, hop rates follow an Arrhenius law, and the diffusion coefficient multiplies in hop distance squared and geometric factors. Solid-electrolyte screening therefore examines both barriers and lithium-sublattice disorder — the secret of many superionic conductors is not one low barrier but a flat energy landscape with many partially occupied sites. Interfaces are the hardest and most important part of battery computation: charge transfer, decomposition, and solid-electrolyte-interphase formation at electrode–electrolyte contacts govern lifetime and safety, yet demand large-scale, finite-temperature, potential-controlled models — exactly where machine-learning potentials with active learning earn their keep.

```mermaid
sequenceDiagram
    participant S as Structure
    participant D as DFT
    participant N as NEB
    participant M as ML potential MD
    participant E as Experiment
    S->>D: Relax lithiated and delithiated phases
    D->>D: Voltage from energy difference
    D->>N: Migration path and barrier
    N->>M: Train and validate potential
    M->>M: Interface dynamics at 300 K
    M->>E: Predicted voltage, D, decomposition
    E->>D: Measured curves for correction
```

## Deep Dive 3：太陽能材料——帶隙、吸收、缺陷與效率極限

太陽能吸收材料的計算篩選圍繞四個量：帶隙是否落在可見光範圍、吸收係數是否夠強使薄膜能吸足陽光、缺陷是否形成深能級複合中心、以及材料本身是否穩定且元素不稀缺。Shockley 與 Queisser (1961) 的細緻平衡分析給出單結電池的效率上限，其物理是光子通量與輻射複合之間的平衡；帶隙太小浪費電壓，太大浪費光子通量，最優值在 1.3 eV 附近。計算的任務不是挑戰這個極限，而是找出能逼近它的真實材料，並預測非輻射複合會把效率拉低多少。

Computational screening of solar absorbers revolves around four quantities: whether the band gap lies in the visible range, whether the absorption coefficient is strong enough for a thin film to harvest sunlight, whether defects form deep-level recombination centres, and whether the material is stable with non-scarce elements. The detailed-balance analysis of Shockley and Queisser (1961) caps single-junction efficiency through the balance between photon flux and radiative recombination; too small a gap wastes voltage, too large wastes photon flux, and the optimum sits near 1.3 eV. Computation does not challenge this limit; it finds real materials that approach it and predicts how far non-radiative recombination pulls efficiency below it.

$$J_{\mathrm{sc}}=q\int_{E_g}^{\infty}\Phi_{\mathrm{sun}}(E)\,dE,\qquad \lambda_g(\mathrm{nm})\approx\frac{1240}{E_g(\mathrm{eV})}$$

缺陷物理是太陽能材料成敗的隱形主宰：淺能級缺陷只影響摻雜，深能級缺陷則是 Shockley–Read–Hall 複合的通道，能把開路電壓壓低數百毫伏。缺陷形成能隨費米能級與元素化學勢變化，因此同一材料在富陽離子與富陰離子生長條件下缺陷譜完全不同，計算必須給出生長條件相圖而非單一數字。鈣鈦礦的「缺陷容忍」——主要缺陷多為淺能級——正是計算先給出解釋、實驗再驗證的範例；但離子遷移與相分離提醒我們，電子性質優良不等於器件穩定。

Defect physics is the invisible ruler of solar-material success: shallow defects merely affect doping, while deep-level defects open Shockley–Read–Hall recombination channels that can suppress open-circuit voltage by hundreds of millivolts. Defect formation energies vary with Fermi level and elemental chemical potentials, so the same material grown cation-rich versus anion-rich has entirely different defect spectra; computation must deliver a growth-condition phase diagram, not a single number. The defect tolerance of perovskites — dominant defects being mostly shallow — is a case where computation explained first and experiment confirmed; yet ion migration and phase segregation warn that good electronic properties do not guarantee device stability.

$$E_f[D^q]=E_{\mathrm{tot}}[D^q]-E_{\mathrm{tot}}[\mathrm{host}]-\sum_i n_i\mu_i+q(E_F+E_{\mathrm{VBM}})+E_{\mathrm{corr}}$$

```mermaid
flowchart TD
    A[Candidate absorber] --> B{Gap 1.0 to 1.8 eV?}
    B -->|No| X[Reject or tandem top cell]
    B -->|Yes| C{Strong absorption?}
    C -->|No| X
    C -->|Yes| D[Defect formation energies]
    D --> E{Deep levels with low formation energy?}
    E -->|Yes| F[Flag recombination risk]
    E -->|No| G[Stability and element screen]
    F --> G
    G --> H[Device modelling]
```


## Deep Dive 4：電催化——吸附自由能、標度關係與過電勢

電催化的計算框架建立在計算氫電極之上：Nørskov 等人 (2004) 把質子加電子對的自由能等同於半個氫分子自由能減去電子電荷乘電極電勢，於是每個基元步驟的自由能變化都能由 DFT 總能量加上零點能、熵與電勢修正得到。析氫、析氧、氧還原與二氧化碳還原反應因此被畫成自由能階梯圖，最上坡的一步決定理論過電勢。這個框架的威力在於把複雜的電化學界面壓縮成可計算的熱力學；它的局限也正在於此——溶劑結構、電場、覆蓋度與動力學勢壘都被近似或忽略，結論必須以趨勢而非絕對值來讀。

The computational framework of electrocatalysis rests on the computational hydrogen electrode: Nørskov (2004) equated the free energy of a proton–electron pair to half a hydrogen molecule minus electron charge times electrode potential, so each elementary step's free-energy change follows from DFT total energies plus zero-point, entropy, and potential corrections. Hydrogen evolution, oxygen evolution, oxygen reduction, and carbon dioxide reduction are then drawn as free-energy staircases whose most uphill step sets the theoretical overpotential. The framework's power is compressing a complex electrochemical interface into computable thermodynamics; its limitation is the same compression — solvent structure, electric fields, coverage, and kinetic barriers are approximated or ignored, so conclusions must be read as trends, not absolutes.

$$\Delta G(U)=\Delta E_{\mathrm{DFT}}+\Delta E_{\mathrm{ZPE}}-T\Delta S-eU+k_{\mathrm B}T\ln 10\cdot \mathrm{pH}$$

標度關係是催化計算最深刻也最令人沮喪的發現：不同吸附中間體的結合能彼此線性相關，因為它們都透過相似的鍵與表面結合，於是優化一步必然惡化另一步，火山圖峰值被鎖在有限活性。打破標度關係需要改變結合方式本身——雙功能位點、限域環境、界面效應、動態重構表面——這正是當前催化劑設計的前沿。計算在此的角色從「排序已知材料」升級為「指出哪種物理機制能繞過熱力學鎖」，價值也隨之放大。

Scaling relations are catalysis computation's deepest and most frustrating discovery: binding energies of different adsorbed intermediates correlate linearly because they bind to the surface through similar bonds, so optimizing one step necessarily worsens another and the volcano peak is locked at finite activity. Breaking scaling requires changing the binding mode itself — bifunctional sites, confined environments, interface effects, dynamically reconstructing surfaces — which is the current frontier of catalyst design. Computation's role upgrades here from ranking known materials to identifying which physical mechanism can circumvent the thermodynamic lock, and its value grows accordingly.

```mermaid
flowchart LR
    A[Weak binding] --> B[Adsorption uphill]
    B --> C[Volcano left slope]
    D[Strong binding] --> E[Desorption uphill]
    E --> F[Volcano right slope]
    C --> G[Optimum near zero delta G]
    F --> G
    G --> H[Scaling relations lock peak]
    H --> I[Break scaling: dual sites, interfaces]
```

## Deep Dive 5：高通量篩選與機器學習——漏斗、代理模型與閉環發現

高通量篩選的設計原則是漏斗：先用最便宜的判據淘汰大多數候選——成分是否含毒性或稀缺元素、形成能是否離譜、帶隙是否落在範圍外——再對倖存者做昂貴計算，如聲子、缺陷、NEB 與 GW。每一層的成本與淘汰率決定總預算；設計不良的漏斗要麼在第一層誤殺好材料，要麼把昂貴計算浪費在注定失敗的候選上。機器學習代理模型插入漏斗中間層，用已算數據預測未算材料的性質並給出不確定性，讓下一批 DFT 計算花在資訊量最大的候選上，這就是主動學習閉環。

High-throughput screening is designed as a funnel: the cheapest criteria eliminate most candidates first — toxic or scarce elements, absurd formation energies, gaps outside range — and expensive calculations such as phonons, defects, NEB, and GW are reserved for survivors. Each layer's cost and rejection rate set the total budget; a badly designed funnel either kills good materials at layer one or wastes expensive calculations on doomed candidates. Machine-learning surrogates slot into the funnel's middle layers, predicting properties of uncomputed materials with uncertainties so the next DFT batch targets the most informative candidates: the active-learning loop.

$$D=D_0\exp\!\left(-\frac{E_a}{k_{\mathrm B}T}\right),\qquad \sigma=\frac{n q^2 D}{k_{\mathrm B}T}$$

閉環發現把計算與實驗接成一個系統：模型提議、機器人或實驗者合成與表徵、結果回流訓練集、模型更新。這個閉環的瓶頸通常不在算法，而在數據的標準化——合成條件、失敗記錄與表徵協議若不記錄，模型學到的只是倖存者偏差。失敗數據尤其珍貴：知道甚麼做不出來、甚麼不穩定，與知道甚麼成功同等重要。能源材料的發現速度最終取決於整個閉環的誠實程度，而非單一環節的聰明程度。

Closed-loop discovery wires computation and experiment into one system: the model proposes, robots or experimentalists synthesize and characterize, results flow back into training data, and the model updates. The bottleneck is usually not the algorithm but data standardization — unrecorded synthesis conditions, failure records, and characterization protocols teach the model only survivorship bias. Failure data are especially precious: knowing what cannot be made and what is unstable matters as much as knowing what succeeded. The discovery speed of energy materials ultimately depends on the honesty of the whole loop, not the cleverness of any single link.

```mermaid
flowchart TD
    A[Candidate pool 100000] --> B[Cheap filters: elements, formation energy]
    B --> C[ML surrogate with uncertainty]
    C --> D[DFT on most informative 1000]
    D --> E[Phonons, defects, barriers on 100]
    E --> F[Synthesis and testing on 10]
    F --> G[Results including failures]
    G --> C
```

聲子與有限溫度穩定性是篩選中常被跳過卻致命的一層：零溫凸包上的材料可能在室溫因振動熵而分解，虛頻聲子則表示結構是鞍點而非極小值。反過來，某些高溫相在零溫諧近似下有虛頻，卻被非諧效應在工作溫度穩定下來，固態電解質與鈣鈦礦都有此例。把準諧自由能或分子動力學系綜納入篩選，成本上升，但能避免把合成資源浪費在熱力學上不存在的材料上，也能找回被零溫判據誤殺的高溫相。

Phonon and finite-temperature stability form a screening layer often skipped yet fatal to omit: a material on the zero-temperature hull may decompose at room temperature through vibrational entropy, and imaginary phonons mark a structure as a saddle point rather than a minimum. Conversely, some high-temperature phases show imaginary modes in the zero-temperature harmonic approximation yet are stabilized by anharmonicity at operating temperature, as in solid electrolytes and perovskites. Including quasi-harmonic free energies or molecular-dynamics ensembles raises cost but avoids wasting synthesis resources on thermodynamically nonexistent materials and recovers high-temperature phases wrongly killed by zero-temperature criteria.


## 十道編號詳解 Worked Solutions

### 詳解 1：由總能量估算電池電壓

設某正極主體 Host 的 DFT 總能量為每化學式 -48.2 eV，嵌鋰相 LiHost 為 -53.5 eV，金屬鋰參考能量為每原子 -1.9 eV。反應 Host + Li → LiHost 的能量變化是 -53.5 - (-48.2 - 1.9) = -3.4 eV，即每轉移一個電子釋放 3.4 eV，平均電壓約 3.4 V，與磷酸鐵鋰的平台電壓同量級。此估計忽略熵與體積功；若反應熵使自由能修正達 0.1 eV，電壓便偏移 0.1 V，這正是報告電壓時必須註明近似層級的原因。泛函誤差同樣直接傳播：總能量差錯 0.2 eV，電壓就錯 0.2 V。

Suppose a cathode host has DFT total energy -48.2 eV per formula unit, the lithiated phase LiHost has -53.5 eV, and metallic lithium reference energy is -1.9 eV per atom. The reaction Host + Li → LiHost changes energy by -53.5 - (-48.2 - 1.9) = -3.4 eV, releasing 3.4 eV per transferred electron, so the average voltage is about 3.4 V, the same scale as the lithium iron phosphate plateau. This estimate neglects entropy and volume work; a 0.1 eV free-energy correction shifts voltage by 0.1 V, which is why the approximation level must be stated. Functional error propagates identically: a 0.2 eV error in the energy difference is a 0.2 V voltage error.

$$V=-\Delta E/e=3.4\ \mathrm{V}$$

### 詳解 2：理論比容量

磷酸鐵鋰 LiFePO4 每化學式轉移一個電子，摩爾質量約 157.8 g/mol，理論比容量等於法拉第常數除以 3.6 與摩爾質量之積，即 96485 / (3.6 × 157.8) ≈ 170 mAh/g。這個數字是化學計量上限，實際容量因碳包覆質量、未反應顆粒與電壓窗口限制而更低。計算篩選時把理論容量乘以預測電壓得到能量密度上限，再與實際器件的折減因子分開報告，才能避免把材料上限誤報為器件性能。

Lithium iron phosphate LiFePO4 transfers one electron per formula unit with molar mass about 157.8 g/mol, so theoretical specific capacity equals the Faraday constant divided by 3.6 times molar mass: 96485 / (3.6 × 157.8) ≈ 170 mAh/g. This is a stoichiometric ceiling; practical capacity is lower due to carbon-coating mass, unreacted particles, and voltage-window limits. In screening, multiplying theoretical capacity by predicted voltage gives an energy-density ceiling that must be reported separately from device derating factors, avoiding confusion between material limits and device performance.

$$Q=\frac{nF}{3.6M}\approx 170\ \mathrm{mAh/g}$$

### 詳解 3：遷移勢壘與擴散係數

取跳躍距離 3 Å、嘗試頻率 10^13 s^-1，擴散前因子約為 a^2ν/6 ≈ 1.5×10^-7 m^2/s。勢壘 0.30 eV 時，300 K 下 Boltzmann 因子 exp(-0.30/0.0259) ≈ 9×10^-6，擴散係數約 1.4×10^-12 m^2/s；勢壘升至 0.60 eV，因子再小約十萬倍，擴散幾乎凍結。這個指數敏感度解釋了為甚麼勢壘計算誤差 0.05 eV 就能讓擴散預測差近七倍，也解釋了固態電解質篩選對勢壘精度近乎苛刻的要求。

With hop distance 3 Å and attempt frequency 10^13 s^-1, the diffusion prefactor is about a^2ν/6 ≈ 1.5×10^-7 m^2/s. For a 0.30 eV barrier at 300 K, the Boltzmann factor exp(-0.30/0.0259) ≈ 9×10^-6 gives a diffusion coefficient near 1.4×10^-12 m^2/s; raising the barrier to 0.60 eV shrinks the factor by another hundred-thousandfold and diffusion nearly freezes. This exponential sensitivity explains why a 0.05 eV barrier error changes predicted diffusion almost sevenfold, and why solid-electrolyte screening demands near-exacting barrier accuracy.

$$D\approx \frac{a^2\nu}{6}\exp(-E_a/k_{\mathrm B}T)$$

### 詳解 4：高於凸包能量與亞穩判斷

某候選化合物形成能為 -1.00 eV/atom，而同一成分下競爭相連線（凸包面）給出的能量為 -1.08 eV/atom，於是它高於凸包 0.08 eV/atom，即 80 meV/atom。它在零溫熱力學上不穩定，傾向分解，但 80 meV/atom 仍在許多已合成亞穩材料的範圍內，是否值得嘗試取決於分解勢壘、合成路徑與溫度熵。正確的篩選結論不是簡單淘汰，而是標記為亞穩候選並要求聲子穩定性與可能的合成路線評估。

A candidate compound has formation energy -1.00 eV/atom, while the tie-line of competing phases at the same composition gives -1.08 eV/atom, so it lies 0.08 eV/atom, or 80 meV/atom, above the hull. It is thermodynamically unstable at zero temperature and tends to decompose, yet 80 meV/atom remains within the range of many synthesized metastable materials; whether to attempt it depends on decomposition barriers, synthesis route, and temperature entropy. The correct screening conclusion is not simple rejection but flagging it as a metastable candidate requiring phonon-stability and synthesis-route assessment.

$$E_{\mathrm{above\ hull}}=E_{\mathrm{form}}-E_{\mathrm{hull}}=80\ \mathrm{meV/atom}$$

### 詳解 5：帶隙與吸收邊波長

帶隙 1.55 eV 的吸收材料，吸收邊波長約為 1240/1.55 = 800 nm，覆蓋可見光與近紅外；帶隙 3.2 eV 的材料吸收邊在 388 nm，只吸收紫外，適合作透明導電氧化物而非太陽吸收層。鈣鈦礦太陽電池選用約 1.55 eV 帶隙，正是在電壓與光子通量之間取平衡；疊層電池頂電池則需要約 1.7–1.8 eV 以便與矽底電池分光。計算帶隙若被 PBE 低估 0.5 eV，吸收邊判斷會整段錯位，這是太陽能篩選必須做帶隙校正的直接原因。

An absorber with a 1.55 eV gap has absorption-edge wavelength about 1240/1.55 = 800 nm, covering visible and near-infrared light; a 3.2 eV material edges at 388 nm, absorbing only ultraviolet and suiting transparent conductors rather than solar absorbers. Perovskite solar cells use roughly 1.55 eV gaps to balance voltage against photon flux, while tandem top cells need about 1.7–1.8 eV to share the spectrum with silicon bottom cells. If PBE underestimates a gap by 0.5 eV, the absorption-edge judgement shifts wholesale — the direct reason solar screening must correct band gaps.

$$\lambda_g\approx 1240/E_g\ \mathrm{nm}$$

### 詳解 6：吸附自由能與析氫過電勢

某催化劑表面氫吸附自由能 ΔG_H 為 +0.25 eV，表示吸附步驟在平衡電勢下上坡 0.25 eV，理論過電勢至少約 0.25 V；若 ΔG_H 為 -0.25 eV，則脫附步驟成為瓶頸，過電勢同樣約 0.25 V。最優催化劑的 ΔG_H 接近零，這就是火山圖峰值的定量含義。還要注意 pH 修正：在 pH 14 的鹼性電解液中，相對於標準氫電極的電勢移動約 0.059 × 14 ≈ 0.83 V，混淆 RHE 與 SHE 標度會讓過電勢比較完全失真。

A catalyst surface with hydrogen adsorption free energy ΔG_H = +0.25 eV has an adsorption step uphill by 0.25 eV at equilibrium potential, so theoretical overpotential is at least about 0.25 V; if ΔG_H = -0.25 eV, desorption becomes the bottleneck with similar overpotential. The optimal catalyst has ΔG_H near zero, the quantitative meaning of the volcano peak. Note also the pH correction: in pH 14 alkaline electrolyte, potentials shift by about 0.059 × 14 ≈ 0.83 V relative to the standard hydrogen electrode, and confusing RHE and SHE scales completely distorts overpotential comparisons.

$$\eta \gtrsim |\Delta G_{\mathrm H}|/e$$

### 詳解 7：缺陷濃度的溫度依賴

缺陷形成能 1.0 eV 時，1000 K 下平衡缺陷分數約為 exp(-1.0/0.086) ≈ 9×10^-6，即每十萬個位點約一個缺陷；形成能降至 0.5 eV，分數升至約 3×10^-3，相差三百多倍。生長溫度下形成的缺陷在冷卻時可能被凍結下來，決定室溫摻雜與複合行為。這說明缺陷計算必須同時給出形成能與生長條件：同一個材料在高溫富陰離子條件與低溫富陽離子條件下，可以是兩種電子性質完全不同的材料。

With defect formation energy 1.0 eV at 1000 K, the equilibrium defect fraction is about exp(-1.0/0.086) ≈ 9×10^-6, roughly one defect per hundred thousand sites; at 0.5 eV formation energy the fraction rises to about 3×10^-3, over three hundred times larger. Defects formed at growth temperature may freeze in during cooling and govern room-temperature doping and recombination. Defect calculations must therefore report formation energies together with growth conditions: the same material grown hot and anion-rich versus cold and cation-rich can be two electronically different materials.

$$c\approx \exp(-E_f/k_{\mathrm B}T)$$

### 詳解 8：離子電導率估計

用 Nernst–Einstein 關係估計固態電解質電導率：載子濃度取 10^28 m^-3，擴散係數取詳解 3 的 1.4×10^-12 m^2/s，300 K 下 σ = nq^2D/(k_B T) ≈ 0.06 S/m，即約 6×10^-4 S/cm，接近實用固態電解質的下限量級。若勢壘再高 0.1 eV，擴散與電導率同降約五十倍，材料即失去實用性。此估計忽略相關效應與 Haven 比，適合作量級判斷；精確電導率需要分子動力學直接統計均方位移。

Estimate solid-electrolyte conductivity with the Nernst–Einstein relation: carrier concentration 10^28 m^-3 and diffusion coefficient 1.4×10^-12 m^2/s from Solution 3 give, at 300 K, σ = nq^2D/(k_B T) ≈ 0.06 S/m, about 6×10^-4 S/cm, near the lower practical range for solid electrolytes. A barrier 0.1 eV higher cuts diffusion and conductivity roughly fiftyfold and the material loses practicality. This estimate ignores correlation effects and the Haven ratio and suits order-of-magnitude judgement; accurate conductivity requires molecular dynamics statistics of mean-squared displacement.

$$\sigma=\frac{nq^2D}{k_{\mathrm B}T}\approx 6\times10^{-4}\ \mathrm{S/cm}$$

### 詳解 9：篩選漏斗的假陰性複合

假設篩選漏斗有五層，每層正確保留好材料的概率（靈敏度）為 95%，則好材料通過全部五層的概率為 0.95^5 ≈ 77%，即近四分之一的好材料在漏斗中被誤殺。若某一層靈敏度只有 80%——例如用未校正帶隙篩太陽材料——總通過率跌至約 65%，最弱一層主導總發現率。改進漏斗的優先序因此不是把最強一層做得更精，而是找出並修補靈敏度最低的一層，並用已知好材料作回溯測試來量度每一層的靈敏度。

Suppose a screening funnel has five layers, each retaining good materials with 95% sensitivity; a good material then passes all five with probability 0.95^5 ≈ 77%, so nearly a quarter of good materials are wrongly killed in the funnel. If one layer has only 80% sensitivity — for example screening solar materials by uncorrected gaps — overall passage falls to about 65%, and the weakest layer dominates discovery yield. Improving a funnel therefore prioritizes finding and repairing its least sensitive layer, measured by back-testing on known good materials, rather than refining its strongest layer.

$$P_{\mathrm{pass}}=\prod_i s_i$$

### 詳解 10：吸收厚度與薄膜設計

吸收係數 α = 10^5 cm^-1 的材料，光強衰減至 1% 所需厚度為 ln(100)/α ≈ 4.6×10^-5 cm，即約 460 nm，這正是鈣鈦礦薄膜的典型厚度量級。若 α 只有 10^4 cm^-1，同樣吸收需要 4.6 μm，缺陷複合與載子收集難度隨之上升。計算給出的吸收譜因此直接轉化為器件設計參數：帶隙決定能吸收哪些光子，吸收係數決定需要多厚的膜，缺陷能級決定膜厚增加時電壓損失多少，三者必須一起優化。

For a material with absorption coefficient α = 10^5 cm^-1, attenuating light to 1% requires thickness ln(100)/α ≈ 4.6×10^-5 cm, about 460 nm, exactly the typical perovskite film thickness scale. If α is only 10^4 cm^-1, the same absorption needs 4.6 μm, raising defect recombination and carrier-collection difficulty. Computed absorption spectra thus translate directly into device design parameters: the gap decides which photons can be absorbed, the absorption coefficient decides film thickness, and defect levels decide the voltage loss as thickness grows; all three must be optimized together.

$$I=I_0 e^{-\alpha d},\qquad d_{99\%}=\ln(100)/\alpha$$

```mermaid
flowchart TD
    A[Worked estimate] --> B[State inputs and references]
    B --> C[Compute with units]
    C --> D[Propagate dominant error]
    D --> E[Compare with known material]
    E --> F{Order of magnitude sane?}
    F -->|Yes| G[Use for ranking]
    F -->|No| H[Find wrong assumption]
    H --> B
```


## 實務工作流與常見陷阱 Practical Workflow and Pitfalls

一個完整的計算能源材料項目應按固定順序推進：先定義問題與決策標準，再建結構模型，然後收斂測試、生產計算、誤差預算、與實驗或文獻對照，最後歸檔輸入輸出與版本。跳過決策標準是最常見的浪費來源——算完才發現精度不足以區分候選，或性質與器件需求無關。歸檔同樣重要：泛函、贗勢版本、k 點、截斷能與結構文件缺一，結果便不可重現，不可重現的結果在科學上等於不存在。

A complete computational energy-materials project follows a fixed order: define the question and decision criteria, build the structural model, run convergence tests, production calculations, error budgeting, comparison with experiment or literature, and finally archive inputs, outputs, and versions. Skipping decision criteria is the commonest waste — discovering after computing that precision cannot separate candidates, or that the property is irrelevant to device needs. Archiving matters equally: without functional, pseudopotential version, k-points, cutoff, and structure files, results are irreproducible, and irreproducible results scientifically do not exist.

第一個陷阱是把 Kohn–Sham 帶隙當真實帶隙報告。半局域泛函的帶隙低估可達三至五成，篩選時若不校正，會系統性淘汰寬帶隙好材料或誤選窄帶隙材料。正確做法是報告所用泛函、給出校正方法（雜化、GW 或經驗剪刀修正），並在結論中保留不確定性。與此相關，第二個陷阱是忽略自旋與磁序：含過渡金屬的電極與催化劑若用非磁計算，能量、電壓與吸附能都可能定性錯誤。

The first pitfall is reporting the Kohn–Sham gap as the true gap. Semi-local functionals underestimate gaps by thirty to fifty percent, and uncorrected screening systematically eliminates good wide-gap materials or wrongly selects narrow-gap ones. Report the functional, state the correction method — hybrid, GW, or empirical scissor — and retain uncertainty in conclusions. Relatedly, the second pitfall is ignoring spin and magnetic order: non-magnetic calculations on transition-metal electrodes and catalysts can be qualitatively wrong in energies, voltages, and adsorption energies.

第三個陷阱是超胞太小：缺陷、吸附質與摻雜原子會與自己的週期像相互作用，形成假的能帶色散與能量偏移；帶電缺陷還需要有限尺寸修正。第四個陷阱是只算理想表面：真實催化劑表面會重構、被吸附質覆蓋、在電位下氧化，理想晶面的吸附能排序未必適用於工作狀態。表面 Pourbaix 圖與覆蓋度依賴計算是把模型推向真實的必要步驟，成本上升但結論性質改變。

The third pitfall is undersized supercells: defects, adsorbates, and dopants interact with their own periodic images, creating spurious band dispersion and energy shifts; charged defects additionally need finite-size corrections. The fourth pitfall is computing only ideal surfaces: real catalyst surfaces reconstruct, become covered by adsorbates, and oxidize under potential, so adsorption rankings on ideal facets may not apply at working conditions. Surface Pourbaix diagrams and coverage-dependent calculations are necessary steps toward realism; cost rises, but the character of conclusions changes.

第五個陷阱是把機器學習模型的外推當預測。無論是性質代理模型還是機器學習勢，離開訓練分佈後誤差都不可控；報告時必須給出適用域與不確定性，並對高不確定性候選回退到 DFT 驗證。第六個陷阱是只報告成功案例：篩選研究若不報告淘汰標準、假陰性估計與失敗合成，讀者無法判斷發現率，領域也無法從失敗中學習。誠實報告負結果是計算材料學成熟的標誌。

The fifth pitfall is treating machine-learning extrapolation as prediction. Whether property surrogates or machine-learning potentials, errors outside the training distribution are uncontrolled; reports must state the domain of applicability and uncertainty, falling back to DFT validation for high-uncertainty candidates. The sixth pitfall is reporting only successes: screening studies that omit rejection criteria, false-negative estimates, and failed syntheses leave readers unable to judge discovery rates and the field unable to learn from failure. Honest reporting of negative results marks a mature computational materials science.

```mermaid
flowchart LR
    A[Define decision] --> B[Build model]
    B --> C[Convergence tests]
    C --> D[Production runs]
    D --> E[Error budget]
    E --> F[Validate vs experiment]
    F --> G[Archive inputs and versions]
    G --> A
```

## 深度總結 Deep Summary

計算能源材料的本質，是用可審查的近似換取在合成之前排除錯誤方向的能力。DFT 給出能量地景，凸包與自由能階梯把地景翻譯成穩定性、電壓與過電勢，缺陷與聲子計算補上有限溫度與不完美晶體的真實，GW 與激子理論修正光學性質，高通量漏斗與機器學習把單點計算放大成搜索系統。每一層近似都有明確的失效方式，專業能力就是知道自己正站在哪一層、誤差有多大、下一步用甚麼驗證。

The essence of computational energy materials is trading auditable approximations for the ability to eliminate wrong directions before synthesis. DFT provides the energy landscape; convex hulls and free-energy staircases translate it into stability, voltage, and overpotential; defect and phonon calculations restore finite temperature and imperfect crystals; GW and exciton theory correct optical properties; high-throughput funnels and machine learning scale single calculations into search systems. Every approximation layer has explicit failure modes, and professional competence means knowing which layer one stands on, how large the error is, and what validates the next step.

對自學者而言，最有效的練習不是跑通一個軟件教程，而是對同一材料完成閉環：預測電壓或帶隙，查實驗值，解釋差距來自泛函、結構模型還是溫度效應，再改進計算並重測。做過十次這種閉環，對誤差的直覺便會建立起來；只跑過一百次教程而從不對照實驗的人，得到的只是操作熟練而非科學判斷。本檔案的十道詳解正是為這種閉環訓練設計的起點。

For self-learners, the most effective exercise is not completing a software tutorial but closing the loop on one material: predict a voltage or gap, look up the experimental value, explain whether the discrepancy comes from the functional, the structural model, or temperature effects, then improve the calculation and retest. Ten such loops build error intuition; a hundred tutorials without experimental comparison build only operational fluency, not scientific judgement. The ten worked solutions in this file are designed as a starting point for exactly that loop training.

能源轉型的材料瓶頸——更便宜的電池、更穩定的太陽能電池、不依賴貴金屬的催化劑——不會被單一突破解決，而會被更快的搜索、更誠實的誤差核算與更緊密的計算實驗閉環逐步攻克。計算能源材料因此既是物理學，也是工程方法論：它要求研究者同時是量子力學家、統計學家與實驗設計者。這正是它作為 MSc 科學計算課程核心科目的理由。

The material bottlenecks of the energy transition — cheaper batteries, more stable solar cells, catalysts free of precious metals — will not fall to a single breakthrough but to faster search, honester error accounting, and tighter computation–experiment loops. Computational energy materials is therefore both physics and engineering methodology, demanding that researchers be simultaneously quantum mechanicians, statisticians, and experimental designers. That is exactly why it sits at the core of an MSc scientific-computing curriculum.

## References 參考文獻

- Hohenberg, P. and Kohn, W. (1964). Inhomogeneous electron gas. Physical Review 136, B864–B871.
- Kohn, W. and Sham, L. J. (1965). Self-consistent equations including exchange and correlation effects. Physical Review 140, A1133–A1138.
- Shockley, W. and Queisser, H. J. (1961). Detailed balance limit of efficiency of p–n junction solar cells. Journal of Applied Physics 32, 510–519.
- Hedin, L. (1965). New method for calculating the one-particle Green's function with application to the electron-gas problem. Physical Review 139, A796–A823.
- Perdew, J. P., Burke, K. and Ernzerhof, M. (1996). Generalized gradient approximation made simple. Physical Review Letters 77, 3865–3868.
- Aydinol, M. K., Kohan, A. F., Ceder, G., Cho, K. and Joannopoulos, J. (1997). Ab initio study of lithium intercalation in metal oxides and metal dichalcogenides. Physical Review B 56, 1354–1365.
- Nørskov, J. K. et al. (2004). Origin of the overpotential for oxygen reduction at a fuel-cell cathode. Journal of Physical Chemistry B 108, 17886–17892.
- Behler, J. and Parrinello, M. (2007). Generalized neural-network representation of high-dimensional potential-energy surfaces. Physical Review Letters 98, 146401.
- Bartók, A. P., Payne, M. C., Kondor, R. and Csányi, G. (2010). Gaussian approximation potentials. Physical Review Letters 104, 136403.
- Curtarolo, S. et al. (2012). AFLOW: An automatic framework for high-throughput materials discovery. Computational Materials Science 58, 218–226.
- Jain, A. et al. (2013). Commentary: The Materials Project. APL Materials 1, 011002.
- Batzner, S. et al. (2022). E(3)-equivariant graph neural networks for data-efficient and accurate interatomic potentials. Nature Communications 13, 2453.

