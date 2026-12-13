# MSPY 5002 — Quantum Materials and Devices 量子材料與器件

> **HKUST MSPY_5002_Quantum_Materials_Devices | advanced, requires full undergrad physics + math maturity**
> **Bilingual 深度自學檔案 · 中英對照**

## 導論 Introduction

量子材料係電子集體行為由量子力學主導嘅材料：拓撲絕緣體、超導體、石墨烯同量子點，性質唔可以由單電子圖像加少少修正得到。Quantum materials are governed by collective quantum behaviour — topological insulators, superconductors, graphene, quantum dots — beyond single-electron pictures with small corrections.

原文定位保留：advanced, requires full undergrad physics + math maturity，需要量子力學、固態物理、統計力學同線性代數。It assumes quantum mechanics, solid-state physics, statistical mechanics and linear algebra.

關鍵詞 Topological、Superconducting、Quantum dots 係三條主線：拓撲不變量保護邊緣態，超導配對產生零電阻同磁通量子化，量子點用空間限域製造人工原子。Topology protects edge states, superconducting pairing gives zero resistance and flux quantisation, quantum dots confine electrons into artificial atoms.

由 Bardeen 1957 嘅 BCS 理論、von Klitzing 1980 嘅量子霍爾效應，到 Geim 2004 嘅石墨烯同 Kane 2005 嘅量子自旋霍爾預言，呢科嘅歷史就係不斷發現新嘅量子序。From Bardeen 1957 BCS and von Klitzing 1980 quantum Hall effect to Geim 2004 graphene and Kane 2005 quantum spin Hall prediction, the field keeps discovering new quantum order.

本檔案嘅讀法：先掌握五個核心心智模型，再睇三個根本分歧點樣影響判斷，然後用十條深度理解問題自測，最後逐個 Deep Dive 深入並對照詳解。How to read: master the five mental models, see how the three fundamental disagreements shape judgement, self-test with ten deep-understanding questions, then work through each Deep Dive against the detailed solutions.

學習目標要可量度：讀完之後，你應該能夠寫出關鍵方程、講明每個符號嘅物理意義、估算數量級、指出模型失效條件，同埋設計一個可以分辨 competing explanations 嘅檢驗。Measurable goals: write the key equations, explain every symbol, estimate orders of magnitude, state failure conditions, and design a test that separates competing explanations.

```mermaid
graph TD
    A[核心心智模型 Mental models] --> B[根本分歧 Disagreements]
    B --> C[深度理解問題 Questions]
    C --> D[Deep Dive 深入]
    D --> E[詳解 Solutions]
    E --> F[應用與研究 Application]
```

## 問題 1：核心心智模型 Core Mental Models

**這個領域所有專家共享的 5 個核心心智模型是什麼？What are the 5 core mental models every expert shares?**

### 模型 1：Band topology protects boundary states 能帶拓撲保護邊界態

體相拓撲不變量（Chern 數、Z2 指數）決定邊界必然有導電態，唔受無序同形狀細節影響。

Bulk invariants (Chern number, Z2 index) force conducting boundary states immune to disorder and shape details.

具體例子 / Worked example: Thouless 1982 把量子霍爾電導同拓撲不變量綁埋，Qi 2011 系統化咗拓撲絕緣體理論。Thouless 1982 tied Hall conductance to topology; Qi 2011 systematised topological insulators.

點用呢個模型檢查自己：先講出佢預測咩、邊個量度可以推翻佢、邊個參數範圍入面佢失效；講唔出三樣，就只係背咗名詞。Self-check: state what it predicts, which measurement could refute it, and where it fails; otherwise you have memorised a label.

### 模型 2：Order parameters and symmetry breaking 序參量與對稱性破缺

超導、磁序、電荷密度波都用序參量描述；相變就係序參量由零變非零，對稱性自發破缺。

Superconductivity, magnetism and charge order are described by order parameters that turn nonzero at phase transitions.

具體例子 / Worked example: Bardeen 1957 BCS 用配對序參量解釋超導能隙同 Meissner 效應。Bardeen 1957 BCS explained the gap and Meissner effect via a pairing order parameter.

點用呢個模型檢查自己：先講出佢預測咩、邊個量度可以推翻佢、邊個參數範圍入面佢失效；講唔出三樣，就只係背咗名詞。Self-check: state what it predicts, which measurement could refute it, and where it fails; otherwise you have memorised a label.

### 模型 3：Quasiparticles and strong correlations 準粒子與強關聯

弱相互作用時電子著衫變準粒子；強關聯時成個圖像崩潰，出現 Mott 絕緣、奇異金屬等新相。

Weak interactions dress electrons into quasiparticles; strong correlations collapse that picture into Mott insulators and strange metals.

具體例子 / Worked example: Anderson 1972 「多即不同」指出集體層次有自己嘅定律。Anderson 1972 argued more is different: collective levels have their own laws.

點用呢個模型檢查自己：先講出佢預測咩、邊個量度可以推翻佢、邊個參數範圍入面佢失效；講唔出三樣，就只係背咗名詞。Self-check: state what it predicts, which measurement could refute it, and where it fails; otherwise you have memorised a label.

### 模型 4：Confinement quantises spectra 限域量子化能譜

把電子困喺納米尺度，能級變離散，量子點好似人工原子，能隙由尺寸調控。

Confining electrons to nanometres discretises levels; quantum dots act as artificial atoms with size-tuned gaps.

具體例子 / Worked example: Ekimov 1981 同 Brus 1984 建立量子限域概念，Bawendi 1993 做到高品質膠體量子點合成。Ekimov 1981 and Brus 1984 founded confinement; Bawendi 1993 achieved high-quality colloidal dots.

點用呢個模型檢查自己：先講出佢預測咩、邊個量度可以推翻佢、邊個參數範圍入面佢失效；講唔出三樣，就只係背咗名詞。Self-check: state what it predicts, which measurement could refute it, and where it fails; otherwise you have memorised a label.

### 模型 5：Coherence versus decoherence and disorder 相干與退相干、無序

量子器件嘅性能由相干時間、無序散射同熱漲落三者競賽決定，唔係淨係材料本身。

Device performance is a race among coherence time, disorder scattering and thermal fluctuations, not material alone.

具體例子 / Worked example: 量度導致塌縮（Born 規則）喺器件層面變成讀出保真度同量子非破壞量度嘅設計問題。Measurement collapse becomes readout fidelity and quantum non-demolition design at device level.

點用呢個模型檢查自己：先講出佢預測咩、邊個量度可以推翻佢、邊個參數範圍入面佢失效；講唔出三樣，就只係背咗名詞。Self-check: state what it predicts, which measurement could refute it, and where it fails; otherwise you have memorised a label.

## 問題 2：根本分歧 Fundamental Disagreements

**專家在哪 3 個地方存在根本分歧？各方最強論點是什麼？Where do experts fundamentally disagree, and what is each side's strongest argument?**

### 分歧 1：Topological or trivial? 拓撲定平庸邊緣態

- **甲方最強論點 Side A:** 拓撲派：量子化電導平台加非局域量度證明受保護邊緣態。Quantised plateaus plus non-local measurements prove protected edge states.

- **乙方最強論點 Side B:** 懷疑派：無序、接觸效應同平庸邊緣積累都可以扮出近量子化訊號，Majorana 證據多次翻車就係教訓。Disorder and contacts can mimic near-quantised signals; retracted Majorana claims are the warning.

- **點裁決 Adjudication:** 裁決要多重證據：量子化精度、溫度磁場依賴、非局域訊號同理論預測一齊對上。Demand converging evidence: quantisation precision, field and temperature dependence, non-local signals.

讀分歧時唔好急住站隊，要問：雙方用緊邊個定義、邊批數據、邊個精度範圍；好多爭論其實係定義同適用範圍唔同。Do not pick a side quickly; ask which definitions, data sets and precision ranges each side uses — many disputes are about scope, not facts.

### 分歧 2：High-Tc mechanism 高溫超導機制

- **甲方最強論點 Side A:** 自旋漲落派：銅氧化物嘅 d 波配對由反鐵磁漲落介導。Spin fluctuations mediate d-wave pairing in cuprates.

- **乙方最強論點 Side B:** 其他派別主張電聲耦合、條紋序或複合機制，至今冇共識理論。Phonon, stripe-order and composite mechanisms still compete without consensus.

- **點裁決 Adjudication:** Bednorz 1986 發現銅氧化物高溫超導近四十年，機制未解係凝聚態最大開放問題之一。Since Bednorz 1986, the mechanism remains a central open problem.

讀分歧時唔好急住站隊，要問：雙方用緊邊個定義、邊批數據、邊個精度範圍；好多爭論其實係定義同適用範圍唔同。Do not pick a side quickly; ask which definitions, data sets and precision ranges each side uses — many disputes are about scope, not facts.

### 分歧 3：Quantum advantage timeline 量子器件實用化時間表

- **甲方最強論點 Side A:** 樂觀派：超導量子比特同量子點器件快速進步，糾錯門檻已被跨過部分里程碑。Superconducting qubits and dot devices advance fast, passing error-correction milestones.

- **乙方最強論點 Side B:** 謹慎派：退相干、製造良率同控制電子學規模化仍然係硬瓶頸，材料一致性未解決。Decoherence, yield and control scaling remain hard bottlenecks.

- **點裁決 Adjudication:** 分開睇：量子感測同量子點顯示已商業化，容錯量子計算仲係長跑。Quantum sensing and dot displays are commercial; fault-tolerant computing is a long race.

讀分歧時唔好急住站隊，要問：雙方用緊邊個定義、邊批數據、邊個精度範圍；好多爭論其實係定義同適用範圍唔同。Do not pick a side quickly; ask which definitions, data sets and precision ranges each side uses — many disputes are about scope, not facts.

## 問題 3：深度理解問題 Deep-Understanding Questions

**生成 10 個能區分深度理解與死背知識的問題。Ten questions that distinguish deep understanding from memorisation.**

1. 拓撲不變量點保護邊緣態，點解無序打唔死佢？How do topological invariants protect edge states against disorder?

2. BCS 配對點產生能隙、零電阻同 Meissner 效應？How does BCS pairing produce the gap, zero resistance and Meissner effect?

3. 量子霍爾電導點解精確量子化到 e²/h 嘅整數倍？Why is Hall conductance exactly quantised in units of e²/h?

4. 量子點能隙點隨尺寸變化，點估算？How does quantum dot gap scale with size, and how do you estimate it?

5. 石墨烯 Dirac 點附近電子點解似無質量相對論粒子？Why do graphene electrons near Dirac points act massless and relativistic?

6. Josephson 結點解可以做量子比特同超靈敏磁感測？Why do Josephson junctions make qubits and ultrasensitive magnetometers?

7. 強關聯點令能帶理論失效，Mott 絕緣係咩？How do strong correlations break band theory, and what is a Mott insulator?

8. 點分辨真正拓撲邊緣態同平庸邊緣訊號？How do you distinguish genuine topological edge states from trivial ones?

9. 退相干時間點量度，點同器件設計取捨？How is coherence time measured and traded off in device design?

10. 設計一個量子材料器件實驗，點證明性能來自量子效應而非經典效應？Design a device test proving performance comes from quantum rather than classical effects.

答題要求：每題先畀結論，再畀推導或數量級估計，最後講失效條件同一個可檢驗後果；淨係寫定義唔合格。Answer format: conclusion first, then derivation or estimate, then failure conditions and one testable consequence; definitions alone do not pass.

## Deep Dive 1 — Topological insulators and Chern numbers 拓撲絕緣體與 Chern 數

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Chern number | Chern 數 | Integer topological invariant | 整數拓撲不變量 |
| Edge state | 邊緣態 | Chiral conducting channel | 手性導電通道 |
| Z2 index | Z2 指數 | Time-reversal topology | 時間反演拓撲 |
| Bulk-boundary | 體邊對應 | Bulk invariant, edge modes | 體不變量定邊模式 |

### 關鍵方程 Key equation

$$\sigma_{xy}=C\frac{e^2}{h},\qquad C=\frac{1}{2\pi}\int_{BZ}\Omega(\mathbf{k})\,d^2k$$

讀方程嘅方法：逐個符號講單位同物理角色，再睇極限情況（參數去零、去無窮、溫度高低）方程點變，最後問邊一項喺實際系統入面最大。Read equations symbol by symbol with units, check limits, then ask which term dominates in a real system.

Chern 數係 Berry 曲率喺布里淵區嘅積分，整數性保證霍爾電導精確量子化。The Chern number integrates Berry curvature over the Brillouin zone; its integrality quantises Hall conductance.

Haldane 1988 預言冇外磁場都可以有量子霍爾效應，靠嘅係能帶拓撲本身。Haldane 1988 predicted quantum Hall effect without external field, from band topology alone.

Kane 2005 同 Bernevig 2006 預言量子自旋霍爾效應，HgTe 量子阱隨後實驗證實。Kane 2005 and Bernevig 2006 predicted quantum spin Hall effect, confirmed in HgTe wells.

Hasan 2010 回顧確立三維拓撲絕緣體 Bi2Se3 等材料嘅表面 Dirac 態。Hasan 2010 review established surface Dirac states in Bi2Se3-class materials.

常見誤解要主動排除：把近似當定律、把相關當因果、把單一樣本結果當普遍結論，都係呢個領域最常見嘅跌倒位。Actively exclude common traps: treating approximations as laws, correlation as causation, and single-sample results as universal.

實務檢查清單：參數有冇單位、數量級合唔合理、對照組係咩、誤差邊項最大、結論對假設敏唔敏感。Practical checklist: units, order of magnitude, controls, largest error term, sensitivity to assumptions.

```mermaid
graph TD
    A[體相拓撲 Bulk topology]-->B[Chern或Z2不變量 Invariant]
    B-->C[邊界態 Edge states]
    C-->D[量子化電導 Quantised conductance]
    D-->E[抗無序 Disorder-robust]
```

## Deep Dive 2 — Superconductivity, BCS and Josephson 超導、BCS 與 Josephson 效應

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Cooper pair | 庫珀對 | Bound electron pair | 束縛電子對 |
| Energy gap | 能隙 | 2Δ excitation cost | 激發代價 |
| Flux quantum | 磁通量子 | h/2e quantisation | 磁通量子化 |
| Josephson junction | Josephson 結 | Phase-coherent tunnelling | 相位相干隧穿 |

### 關鍵方程 Key equation

$$2\Delta(0)=3.53\,k_BT_c,\qquad I=I_c\sin\phi,\qquad \Phi_0=\frac{h}{2e}$$

讀方程嘅方法：逐個符號講單位同物理角色，再睇極限情況（參數去零、去無窮、溫度高低）方程點變，最後問邊一項喺實際系統入面最大。Read equations symbol by symbol with units, check limits, then ask which term dominates in a real system.

BCS 理論：聲子介導吸引令費米面附近電子形成庫珀對，凝聚成宏觀量子態。BCS: phonon-mediated attraction pairs electrons near the Fermi surface into a macroscopic quantum state.

能隙 Δ 保護超導態：拆對要畀 2Δ 能量，所以低溫電阻嚴格為零。The gap protects the state; breaking a pair costs 2Δ, so resistance vanishes at low temperature.

Josephson 1962 預言超導結嘅無電壓電流同交流效應，係超導量子干涉儀 SQUID 嘅基礎。Josephson 1962 predicted zero-voltage current and AC effect, basis of SQUIDs.

超導量子比特用 Josephson 結嘅非線性製造不等距能級，抽出兩能級做 qubit。Superconducting qubits exploit junction nonlinearity for anharmonic levels.

常見誤解要主動排除：把近似當定律、把相關當因果、把單一樣本結果當普遍結論，都係呢個領域最常見嘅跌倒位。Actively exclude common traps: treating approximations as laws, correlation as causation, and single-sample results as universal.

實務檢查清單：參數有冇單位、數量級合唔合理、對照組係咩、誤差邊項最大、結論對假設敏唔敏感。Practical checklist: units, order of magnitude, controls, largest error term, sensitivity to assumptions.

```mermaid
graph TD
    A[電子配對 Pairing]-->B[能隙打開 Gap]
    B-->C[零電阻 Zero resistance]
    B-->D[Meissner效應]
    C-->E[Josephson器件 Devices]
    D-->E
```

## Deep Dive 3 — Graphene and two-dimensional materials 石墨烯與二維材料

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Dirac point | Dirac 點 | Linear dispersion | 線性色散 |
| Valley | 谷自由度 | K and K' pockets | 兩個能谷 |
| Mobility | 遷移率 | Scattering-limited | 散射限制 |
| Moiré | 莫爾超晶格 | Twist-angle bands | 扭角能帶 |

### 關鍵方程 Key equation

$$E=\pm\hbar v_F|\mathbf{k}|,\qquad v_F\approx10^6\ \mathrm{m/s}$$

讀方程嘅方法：逐個符號講單位同物理角色，再睇極限情況（參數去零、去無窮、溫度高低）方程點變，最後問邊一項喺實際系統入面最大。Read equations symbol by symbol with units, check limits, then ask which term dominates in a real system.

Geim 2004 同 Novoselov 2004 用膠紙剝離出單層石墨烯，電子色散線性似光子。Geim 2004 and Novoselov 2004 isolated monolayer graphene with linear, photon-like dispersion.

費米速度約光速三百分之一，量子霍爾序列出現半整數位移。Fermi velocity is about c/300, and the quantum Hall sequence shows a half-integer shift.

二維材料家族擴展到 TMD 半導體、hBN 絕緣體，范德華堆疊製造人工異質結。TMD semiconductors and hBN insulators enable van der Waals heterostructures.

Cao 2018 魔角扭曲雙層石墨烯出現平帶超導，扭角成為新設計自由度。Cao 2018 magic-angle twisted bilayer graphene showed flat-band superconductivity.

常見誤解要主動排除：把近似當定律、把相關當因果、把單一樣本結果當普遍結論，都係呢個領域最常見嘅跌倒位。Actively exclude common traps: treating approximations as laws, correlation as causation, and single-sample results as universal.

實務檢查清單：參數有冇單位、數量級合唔合理、對照組係咩、誤差邊項最大、結論對假設敏唔敏感。Practical checklist: units, order of magnitude, controls, largest error term, sensitivity to assumptions.

```mermaid
graph TD
    A[單層材料 Monolayer]-->B[Dirac色散 Dispersion]
    B-->C[高遷移率 Mobility]
    A-->D[范德華堆疊 Stacking]
    D-->E[莫爾平帶 Flat bands]
```

## Deep Dive 4 — Quantum dots and confinement 量子點與限域

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Quantum confinement | 量子限域 | Size-tuned gap | 尺寸調能隙 |
| Exciton | 激子 | Bound electron-hole | 束縛電子電洞 |
| Charging energy | 充電能 | Coulomb blockade | 庫侖阻塞 |
| Single-photon source | 單光子源 | Antibunching emission | 反聚束發射 |

### 關鍵方程 Key equation

$$E(R)\approx E_g+\frac{\hbar^2\pi^2}{2R^2}\left(\frac{1}{m_e^*}+\frac{1}{m_h^*}\right)-\frac{1.8e^2}{4\pi\epsilon R}$$

讀方程嘅方法：逐個符號講單位同物理角色，再睇極限情況（參數去零、去無窮、溫度高低）方程點變，最後問邊一項喺實際系統入面最大。Read equations symbol by symbol with units, check limits, then ask which term dominates in a real system.

Brus 方程畀出量子點能隙：體相能隙加限域動能減激子庫侖吸引。The Brus equation adds confinement kinetic energy and subtracts exciton Coulomb attraction.

半徑細過激子 Bohr 半徑時限域強，發光顏色由尺寸連續調控，係 QLED 顯示基礎。Below the exciton Bohr radius, emission colour tunes continuously with size, basis of QLED displays.

電學量子點用閘極定義，充電能大過熱能時出現庫侖阻塞同單電子隧穿。Gate-defined dots show Coulomb blockade when charging energy exceeds thermal energy.

自旋量子比特喺矽量子點入面有長相干時間，係固態量子計算路線之一。Silicon dot spin qubits offer long coherence for solid-state quantum computing.

常見誤解要主動排除：把近似當定律、把相關當因果、把單一樣本結果當普遍結論，都係呢個領域最常見嘅跌倒位。Actively exclude common traps: treating approximations as laws, correlation as causation, and single-sample results as universal.

實務檢查清單：參數有冇單位、數量級合唔合理、對照組係咩、誤差邊項最大、結論對假設敏唔敏感。Practical checklist: units, order of magnitude, controls, largest error term, sensitivity to assumptions.

```mermaid
graph TD
    A[納米晶體 Nanocrystal]-->B[限域能級 Confined levels]
    B-->C[尺寸調色 Colour tuning]
    B-->D[單電子效應 Single electron]
    C-->E[顯示與感測 Displays]
    D-->F[自旋量子比特 Spin qubit]
```

## Deep Dive 5 — Quantum devices: qubits, sensors, integration 量子器件與集成

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Qubit | 量子比特 | Two-level quantum system | 兩能級量子系統 |
| Coherence time | 相干時間 | T1 and T2 limits | 弛豫與退相干 |
| Readout | 讀出 | Fidelity and speed | 保真度與速度 |
| Error correction | 糾錯 | Threshold theorem | 閾值定理 |

### 關鍵方程 Key equation

$$|\psi\rangle=\alpha|0\rangle+\beta|1\rangle,\qquad F=\left|\langle\psi_{ideal}|\psi_{actual}\rangle\right|^2$$

讀方程嘅方法：逐個符號講單位同物理角色，再睇極限情況（參數去零、去無窮、溫度高低）方程點變，最後問邊一項喺實際系統入面最大。Read equations symbol by symbol with units, check limits, then ask which term dominates in a real system.

量子比特要同時滿足 DiVincenzo 判準：可擴展、初始化、長相干、通用門組、量度。Qubits must meet DiVincenzo criteria: scalability, initialisation, coherence, universal gates, measurement.

材料缺陷（兩能級系統、準粒子中毒）係超導 qubit 相干嘅主要敵人。Material defects and quasiparticle poisoning limit superconducting qubit coherence.

量子感測（SQUID、NV 中心、原子鐘）已經商業化，唔使等容錯計算。Quantum sensors — SQUIDs, NV centres, atomic clocks — are already commercial.

集成挑戰係控制線數量、低溫電子學同製造一致性，唔單止物理。Integration bottlenecks are wiring, cryogenic electronics and fabrication consistency.

常見誤解要主動排除：把近似當定律、把相關當因果、把單一樣本結果當普遍結論，都係呢個領域最常見嘅跌倒位。Actively exclude common traps: treating approximations as laws, correlation as causation, and single-sample results as universal.

實務檢查清單：參數有冇單位、數量級合唔合理、對照組係咩、誤差邊項最大、結論對假設敏唔敏感。Practical checklist: units, order of magnitude, controls, largest error term, sensitivity to assumptions.

```mermaid
graph TD
    A[量子材料 Material]-->B[量子比特 Qubit]
    B-->C{相干夠長? Coherent?}
    C-->|係 Yes|D[量子門 Gates]
    C-->|否 No|E[材料改進 Materials]
    E-->B
    D-->F[糾錯 Error correction]
```

## 詳解 Detailed Solutions

### 詳解 1：拓撲保護

**題目 Question:** 拓撲不變量點保護邊緣態，點解無序打唔死佢？How do topological invariants protect edge states against disorder?

體相不變量唔可以連續改變，邊界要連接兩個唔同拓撲相，必然出現無能隙邊緣態。Bulk invariants cannot change continuously, so boundaries between distinct phases must host gapless edge states.

無序只能散射但唔可以打開能隙或令手性通道背散射，因為冇反向通道。Disorder cannot backscatter a chiral channel with no reverse path.

保護有條件：時間反演或能隙被破壞時保護失效。Protection fails if the protecting symmetry or bulk gap is destroyed.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 2：BCS 機制

**題目 Question:** BCS 配對點產生能隙、零電阻同 Meissner 效應？How does BCS pairing produce the gap, zero resistance and Meissner effect?

費米面附近電子經聲子交換形成淨吸引，配對成庫珀對並凝聚。Phonon exchange gives net attraction near the Fermi surface, forming Cooper pairs that condense.

拆對需要 2Δ 能量，低溫冇足夠熱激發，電流無耗散。Breaking pairs costs 2Δ, unavailable thermally at low temperature, so current flows without dissipation.

Meissner 效應來自超流剛度：磁場被屏蔽電流 expel，穿透深度 λ 決定尺度。Meissner screening follows superfluid stiffness with penetration depth λ.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 3：霍爾量子化

**題目 Question:** 量子霍爾電導點解精確量子化到 e²/h 嘅整數倍？Why is Hall conductance exactly quantised in units of e²/h?

Landau 能級填滿時，霍爾電導等於 Chern 數乘 e²/h，整數性來自拓撲。Filled Landau levels give Hall conductance as Chern number times e²/h.

無序反而幫忙：局域態唔導電，平台變寬，量子化更精確。Disorder helps by localising states and widening plateaus.

von Klitzing 1980 嘅發現後來成為電阻標準，精度達十億分之一。The von Klitzing 1980 effect became a resistance standard at parts-per-billion accuracy.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 4：量子點能隙估算

**題目 Question:** 量子點能隙點隨尺寸變化，點估算？How does quantum dot gap scale with size, and how do you estimate it?

用 Brus 方程：限域項正比 1/R²，半徑減半限域能變四倍。Use the Brus equation: confinement scales as 1/R², halving radius quadruples it.

例：CdSe 點半徑由 5 nm 減到 2.5 nm，發光由紅移向藍綠。CdSe dots shrinking from 5 to 2.5 nm shift emission from red toward blue-green.

有效質量近似喺極細尺寸失效，要用緊束縛或第一原理修正。Effective-mass approximation fails at very small sizes; use tight-binding corrections.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 5：石墨烯 Dirac 電子

**題目 Question:** 石墨烯 Dirac 點附近電子點解似無質量相對論粒子？Why do graphene electrons near Dirac points act massless and relativistic?

蜂巢晶格兩個子晶格令能帶喺 K 點線性相交，低能哈密頓量同 Dirac 方程同形。Two sublattices make bands cross linearly at K, giving a Dirac-form Hamiltonian.

電子有效質量為零，速度固定 v_F，出現 Klein 隧穿等相對論效應。Electrons are effectively massless at fixed v_F, showing Klein tunnelling.

能隙缺失係器件弱點，開關比低，要用雙層或奈米帶開隙。Missing gap hurts switching; bilayers or nanoribbons open one.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 6：Josephson 應用

**題目 Question:** Josephson 結點解可以做量子比特同超靈敏磁感測？Why do Josephson junctions make qubits and ultrasensitive magnetometers?

兩超導體弱耦合時相位差驅動無電壓電流 I = I_c sin φ。Weakly coupled superconductors carry zero-voltage current set by phase difference.

SQUID 用磁通量子化加 Josephson 干涉，磁場靈敏度達飛特斯拉級。SQUIDs reach femtotesla sensitivity via flux quantisation and interference.

Qubit 用結非線性製造非諧能級，微波脈衝操控最低兩級。Qubits use junction anharmonicity and microwave control of the lowest two levels.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 7：強關聯與 Mott 絕緣

**題目 Question:** 強關聯點令能帶理論失效，Mott 絕緣係咩？How do strong correlations break band theory, and what is a Mott insulator?

能帶理論預測半填滿必金屬，但電子排斥 U 大過帶寬 W 時電子局域化成絕緣體。Band theory predicts metal at half filling, but repulsion U exceeding bandwidth localises electrons.

Mott 1949 指出關聯可以令材料絕緣，係銅氧化物母體嘅本質。Mott 1949 identified correlation-driven insulation, parent state of cuprates.

摻雜 Mott 絕緣體產生高溫超導、奇異金屬等豐富相圖。Doping Mott insulators yields high-Tc superconductivity and strange metals.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 8：分辨拓撲訊號

**題目 Question:** 點分辨真正拓撲邊緣態同平庸邊緣訊號？How do you distinguish genuine topological edge states from trivial ones?

要求量子化精度、非局域量度、溫度磁場依賴三者同時符合拓撲預測。Require quantisation precision, non-local signals and field-temperature dependence together.

對照樣本（平庸相）應該冇訊號，排除接觸同無序假象。Trivial-phase controls must show no signal, excluding contact artefacts.

歷史教訓：單一近量子化平台唔夠，要獨立重現。Lesson: one near-quantised plateau is insufficient without independent replication.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 9：相干時間

**題目 Question:** 退相干時間點量度，點同器件設計取捨？How is coherence time measured and traded off in device design?

T1 量能量弛豫，T2 量相位退相干，用 Ramsey 同回波序列分別量度。T1 measures relaxation, T2 dephasing, via Ramsey and echo sequences.

門操作要遠快過相干時間，比例決定可執行電路深度。Gate speed versus coherence sets achievable circuit depth.

材料改進（低損耗介電、封裝）同動態解耦脈衝都可以延長 T2。Low-loss materials, packaging and dynamical decoupling extend T2.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

### 詳解 10：證明量子效應

**題目 Question:** 設計一個量子材料器件實驗，點證明性能來自量子效應而非經典效應？Design a device test proving performance comes from quantum rather than classical effects.

設計對照：關閉量子通道（磁場、溫度、閘壓）時性能應該消失或變經典值。Controls that close the quantum channel should remove the advantage.

量度量子特有標誌：量子化平台、反聚束、干涉條紋，而唔係淨係效率高。Measure quantum signatures — plateaus, antibunching, interference — not just efficiency.

報告誤差同重現性，畀獨立團隊可以驗證。Report uncertainties and reproducibility for independent verification.

自查：你嘅答案有冇數量級、有冇講失效條件、有冇一個可以被量度推翻嘅預測？三樣齊先算深度理解。Self-check: does your answer carry an order of magnitude, a failure condition, and a refutable prediction?

## 術語表 Glossary

| English | 中文 | Meaning | 意義 |
|---|---|---|---|
| Chern number | Chern 數 | Integer topological invariant | 整數拓撲不變量 |
| Edge state | 邊緣態 | Chiral conducting channel | 手性導電通道 |
| Z2 index | Z2 指數 | Time-reversal topology | 時間反演拓撲 |
| Bulk-boundary | 體邊對應 | Bulk invariant, edge modes | 體不變量定邊模式 |
| Cooper pair | 庫珀對 | Bound electron pair | 束縛電子對 |
| Energy gap | 能隙 | 2Δ excitation cost | 激發代價 |
| Flux quantum | 磁通量子 | h/2e quantisation | 磁通量子化 |
| Josephson junction | Josephson 結 | Phase-coherent tunnelling | 相位相干隧穿 |
| Dirac point | Dirac 點 | Linear dispersion | 線性色散 |
| Valley | 谷自由度 | K and K' pockets | 兩個能谷 |
| Mobility | 遷移率 | Scattering-limited | 散射限制 |
| Moiré | 莫爾超晶格 | Twist-angle bands | 扭角能帶 |
| Quantum confinement | 量子限域 | Size-tuned gap | 尺寸調能隙 |
| Exciton | 激子 | Bound electron-hole | 束縛電子電洞 |
| Charging energy | 充電能 | Coulomb blockade | 庫侖阻塞 |
| Single-photon source | 單光子源 | Antibunching emission | 反聚束發射 |
| Qubit | 量子比特 | Two-level quantum system | 兩能級量子系統 |
| Coherence time | 相干時間 | T1 and T2 limits | 弛豫與退相干 |
| Readout | 讀出 | Fidelity and speed | 保真度與速度 |
| Error correction | 糾錯 | Threshold theorem | 閾值定理 |

術語表嘅用法唔係背誦，而係寫作同答辯時統一用詞；同一個概念喺成份文件入面只用一個中文譯名。Use the glossary for consistent terminology in writing and defence, one Chinese term per concept throughout.

## 關鍵文獻 Key References

| Citation | Contribution 貢獻 |
|---|---|
| Mott 1949 | 關聯絕緣 Correlation insulation |
| Bardeen 1957 | BCS 超導理論 BCS theory |
| Josephson 1962 | Josephson 效應 Josephson effect |
| Anderson 1972 | 多即不同 More is different |
| von Klitzing 1980 | 量子霍爾效應 Quantum Hall effect |
| Ekimov 1981 | 量子點限域 Quantum confinement |
| Thouless 1982 | 拓撲霍爾電導 Topological Hall conductance |
| Brus 1984 | 量子點能隙 Quantum dot gap |
| Bednorz 1986 | 高溫超導 High-Tc superconductivity |
| Haldane 1988 | 無場量子霍爾 Field-free quantum Hall |
| Bawendi 1993 | 膠體量子點 Colloidal dots |
| Geim 2004 | 石墨烯 Graphene |
| Kane 2005 | 量子自旋霍爾 Quantum spin Hall |
| Bernevig 2006 | HgTe 拓撲相 HgTe topological phase |
| Hasan 2010 | 拓撲絕緣體回顧 Topological insulator review |
| Qi 2011 | 拓撲絕緣體理論 Topological insulator theory |
| Cao 2018 | 魔角石墨烯 Magic-angle graphene |

讀文獻嘅次序建議：先讀回顧建立地圖，再讀原始論文睇證據點建立，最後讀批評同重現研究睇結論有幾穩。Read reviews for the map, originals for evidence construction, critiques and replications for robustness.

## 深度總結 Deep Insights Summary

1. 量子材料嘅核心係集體量子序：拓撲、配對、限域各有保護機制。Collective quantum order — topology, pairing, confinement — each carries its own protection.

2. 器件成敗取決於相干、無序同集成，唔單止材料指標。Devices succeed on coherence, disorder and integration, not material metrics alone.

3. 證據標準要高：量子化加對照加獨立重現，先算發現。Hold evidence standards high: quantisation, controls and independent replication.

## 自學計劃 Study Plan

- 第一週：讀核心心智模型同導論，寫低每個模型嘅預測同失效條件。Week 1: mental models, with predictions and failure conditions written out.
- 第二週：逐個 Deep Dive 做方程推導同數量級估計，唔好跳步。Week 2: derivations and estimates for each Deep Dive, no skipped steps.
- 第三週：閉卷答十條深度理解問題，再對照詳解改錯。Week 3: answer the ten questions closed-book, then correct against solutions.
- 第四週：揀一篇關鍵文獻精讀，寫一頁批評：證據強弱、對照、限制。Week 4: critique one key paper on evidence, controls and limitations.
- 工具：Python（NumPy, SciPy, Matplotlib）做數值驗證同繪圖，結果要連同誤差一齊報告。Tools: Python with NumPy, SciPy, Matplotlib for numerical checks, reported with uncertainties.
- 產出：一份可以畀同行重現嘅小報告，包括問題、方法、結果、誤差同限制。Output: a reproducible mini-report with question, method, results, errors and limitations.

