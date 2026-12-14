# MSPY 5004 — Topological 2D Materials 拓撲二維材料

> **HKUST MSPY 5004 | advanced, requires full undergrad physics + math maturity**
> **先修要求：完整本科物理與數學成熟度——量子力學、固體物理、線性代數、群論入門**
> **Bilingual 深度自學檔案 · 中英對照**
> **Prerequisites: complete undergraduate physics and mathematical maturity — quantum mechanics, solid-state physics, linear algebra, and an introduction to group theory**
> **Bilingual in-depth self-study file · Chinese-English parallel text**

---

## 導論：點解「二維」同「拓撲」要放埋一齊講？
## Introduction: Why "2D" and "Topology" Belong Together

二維材料（two-dimensional materials）指厚度只有一個至數個原子層、
電子運動被限制喺平面內嘅材料：石墨烯（graphene）、過渡金屬硫族化物
（transition metal dichalcogenides, TMDs，例如 MoS₂、WSe₂）、
六方氮化硼（hBN）、磷烯（phosphorene）等。
Novoselov 2004 同 Geim 2004 用膠紙剝離（mechanical exfoliation）
得到單層石墨烯，證明「二維晶體喺有限溫度唔可以存在」嘅舊論證
（源自 Mermin 1968 對長波漲落嘅分析）喺有基底支撐、有限尺寸時可以繞過。

Two-dimensional materials refer to materials whose thickness is only one to a few atomic layers and in which electron motion is confined within the plane: graphene, transition metal dichalcogenides (TMDs, for example MoS₂ and WSe₂), hexagonal boron nitride (hBN), phosphorene, and so on. In 2004 Novoselov and Geim obtained monolayer graphene by mechanical exfoliation with adhesive tape, proving that the old argument that “a two-dimensional crystal cannot exist at finite temperature” (originating from Mermin's 1968 analysis of long-wavelength fluctuations) can be circumvented when there is substrate support and finite size.

拓撲（topology）研究嘅係連續變形下不變嘅整數性質。
將兩者結合，核心問題變成：**二維電子能帶嘅波函數喺動量空間入面
有冇一個唔可以靠連續調參消除嘅扭結（twist）？**
如果有，材料體內（bulk）係絕緣體，邊緣（edge）卻必然有受保護嘅導電通道。
呢個就係拓撲絕緣體（topological insulator, TI）同量子霍爾效應嘅共同邏輯。

Topology studies integer properties that are invariant under continuous deformation. Combining the two, the core question becomes: **does the wavefunction of a two-dimensional electronic band have, in momentum space, a twist that cannot be eliminated by continuously tuning parameters?** If it does, the material's bulk is an insulator, yet its edge necessarily has protected conducting channels. This is the common logic of the topological insulator (TI) and the quantum Hall effect.

本課三條主線，正係原文點名嘅三個主題：
1. **Graphene 石墨烯**——無質量 Dirac 費米子、谷（valley）自由度；
2. **TMDs 過渡金屬硫族化物**——直接帶隙、強自旋-軌道耦合、谷選擇光學；
3. **Topological insulators 拓撲絕緣體**——Z₂ 不變量、螺旋邊緣態、體-邊對應。

The three main threads of this course are precisely the three themes named in the original text: 1. **Graphene** — massless Dirac fermions and the valley degree of freedom; 2. **TMDs (transition metal dichalcogenides)** — direct band gap, strong spin-orbit coupling, and valley-selective optics; 3. **Topological insulators** — the Z₂ invariant, helical edge states, and bulk–boundary correspondence.

歷史脈絡要記住四個年份：
- Haldane 1988 提出唔需要外加磁場嘅量子霍爾模型（Haldane model）；
- Kane 2005 同 Mele 2005 提出石墨烯嘅量子自旋霍爾效應同 Z₂ 分類；
- Bernevig 2006 預言 HgTe 量子阱係二維拓撲絕緣體，
  其後實驗證實量子自旋霍爾效應；
- Zhang 2009 預言 Bi₂Se₃ 家族係三維強拓撲絕緣體，
  帶隙約 0.3 eV，室溫可測。
其後 Hasan 2010 同 Qi 2011 嘅綜述將成個領域整理成教科書語言。

For the historical context, remember four years: Haldane in 1988 proposed a quantum Hall model that does not require an externally applied magnetic field (the Haldane model); Kane in 2005 and Mele in 2005 proposed the quantum spin Hall effect of graphene and the Z₂ classification; Bernevig in 2006 predicted that the HgTe quantum well is a two-dimensional topological insulator, after which experiment confirmed the quantum spin Hall effect; Zhang in 2009 predicted that the Bi₂Se₃ family are three-dimensional strong topological insulators, with a band gap of about 0.3 eV, measurable at room temperature. Afterwards, the reviews by Hasan in 2010 and Qi in 2011 organised the whole field into textbook language.

---

## 問題 1：5 個核心心智模型
## Question 1: The 5 Core Mental Models Every Expert Shares

### 核心心智模型 1：能帶唔止有能量，仲有幾何——Berry 曲率
**Band structure has geometry, not just energies — Berry curvature.**

Bloch 波函數 $|u_n(\mathbf{k})\rangle$ 隨 $\mathbf{k}$ 變化嘅方式
由 Berry 聯絡（Berry connection）$\mathbf{A}_n=i\langle u_n|\nabla_{\mathbf{k}}u_n\rangle$
描述，佢嘅旋度係 Berry 曲率（Berry curvature）$\Omega_n$。
專家睇能帶圖時，腦入面同時有兩張圖：$E_n(\mathbf{k})$ 同 $\Omega_n(\mathbf{k})$。
前者決定邊度有態，後者決定霍爾響應同拓撲分類。
Berry 1984 提出幾何相位之後，呢套語言先至入到固體物理。

The way the Bloch wavefunction $|u_n(\mathbf{k})\rangle$ changes with $\mathbf{k}$ is described by the Berry connection $\mathbf{A}_n=i\langle u_n|\nabla_{\mathbf{k}}u_n\rangle$, whose curl is the Berry curvature $\Omega_n$. When experts look at a band diagram, they simultaneously have two pictures in mind: $E_n(\mathbf{k})$ and $\Omega_n(\mathbf{k})$. The former determines where states exist; the latter determines the Hall response and the topological classification. Only after Berry proposed the geometric phase in 1984 did this language enter solid-state physics.

### 核心心智模型 2：拓撲不變量係整數，唔可以連續改變
**Topological invariants are integers; they cannot change continuously.**

Chern 數 $C$ 或者 Z₂ 不變量 $\nu$ 只要體帶隙唔關閉，
點樣加微擾、加無序（disorder）、改參數都唔會變。
要改變佢，必須經過帶隙關閉再重開（band inversion，能帶反轉）。
呢個係「拓撲保護」嘅全部內容：保護唔係嚟自材料乾淨，
而係嚟自整數冇「半個」。

As long as the bulk band gap does not close, the Chern number $C$ or the Z₂ invariant $\nu$ will not change no matter how perturbations are added, disorder is added, or parameters are changed. To change it, one must pass through the band gap closing and then reopening (band inversion). This is the entire content of “topological protection”: the protection does not come from the material being clean, but from the fact that an integer has no “half”.

### 核心心智模型 3：體-邊對應——體嘅拓撲決定邊嘅必然存在
**Bulk–boundary correspondence — the topology of the bulk determines the necessary existence of the edge: bulk topology forces edge states.**

如果兩種材料嘅拓撲不變量唔同，佢哋嘅界面一定要有無帶隙嘅態，
因為不變量喺界面兩邊要由一個整數跳去另一個，
中間必然經過帶隙關閉。真空係平庸絕緣體（$C=0$），
所以拓撲材料嘅邊緣必然導電。專家唔會問「邊緣態存唔存在」，
只會問「有幾多條、咩對稱性保護、點樣測」。

If two materials have different topological invariants, their interface must necessarily have gapless states, because the invariant has to jump from one integer to another across the two sides of the interface, and in between it must necessarily pass through a band-gap closing. Vacuum is a trivial insulator ($C=0$), so the edge of a topological material necessarily conducts. Experts do not ask “do edge states exist?”; they only ask “how many are there, what symmetry protects them, and how are they measured?”

### 核心心智模型 4：對稱性決定分類表——先問有咩對稱，再問係邊類
**Symmetry decides the classification table — first ask what symmetries there are, then ask which class it belongs to.**

時間反演對稱（time-reversal symmetry, TRS）、粒子-空穴對稱、
手徵對稱（chiral symmetry）嘅有無，決定分類係 $\mathbb{Z}$、$\mathbb{Z}_2$ 定平庸。
呢個係「十重分類」（tenfold way）嘅精神：
唔好背材料名單，要背「維度 × 對稱類 → 分類」張表，
再將材料對號入座。打破保護對稱（例如加磁場破壞 TRS），
邊緣態就可以被局域化（localize），保護即時失效。

The presence or absence of time-reversal symmetry (TRS), particle-hole symmetry, and chiral symmetry determines whether the classification is $\mathbb{Z}$, $\mathbb{Z}_2$, or trivial. This is the spirit of the “tenfold way”: do not memorise lists of materials; memorise the table “dimension × symmetry class → classification”, and then slot materials into their places. If the protecting symmetry is broken (for example, adding a magnetic field destroys TRS), the edge states can be localized and the protection immediately fails.

### 核心心智模型 5：低能物理由 Dirac 型有效哈密頓量主宰
**Low-energy physics is governed by Dirac-type effective Hamiltonians.**

石墨烯 K 點附近、TI 表面、TMD 谷附近，哈密頓量都長成
$H=v_F\,\boldsymbol{\sigma}\cdot\mathbf{p}+m\sigma_z$ 嘅樣子：
線性色散、贗自旋（pseudospin）鎖定動量、質量項 $m$ 嘅正負號決定拓撲。
專家嘅反射動作係：見到能帶交叉（band crossing），
即刻寫低能有效模型，睇質量項點樣隨參數變號。
Cao 2018 嘅魔角扭轉雙層石墨烯（magic-angle twisted bilayer graphene）
再加一課：莫爾超晶格（moiré superlattice）可以將能帶壓到近乎平坦，
關聯效應（超導、Mott 絕緣）隨即接管。

Near the K point of graphene, at a TI surface, and near a TMD valley, the Hamiltonian all takes the form $H=v_F\,\boldsymbol{\sigma}\cdot\mathbf{p}+m\sigma_z$: linear dispersion, pseudospin locked to momentum, and the sign of the mass term $m$ determining the topology. The expert's reflex action is: on seeing a band crossing, immediately write down the low-energy effective model and look at how the mass term changes sign with parameters. Cao's 2018 magic-angle twisted bilayer graphene adds another lesson: a moiré superlattice can press bands almost flat, whereupon correlation effects (superconductivity and Mott insulation) immediately take over.

```mermaid
graph TD
    A[2D material 二維材料] --> B[Bloch bands 能帶]
    B --> C[Berry curvature Berry曲率]
    C --> D[Chern or Z2 invariant 不變量]
    D --> E{Nontrivial? 非平庸?}
    E -->|Yes 是| F[Protected edge states 受保護邊緣態]
    E -->|No 否| G[Trivial insulator 平庸絕緣體]
    F --> H[Quantized transport 量子化輸運]
```

---

## 問題 2：3 個根本分歧
## Question 2: Three Fundamental Disagreements Among Experts

### 根本分歧 1：拓撲保護喺真實器件入面夠唔夠「硬淨」？
**Is topological protection robust enough in real devices?**

- **樂觀派最強論點**：HgTe 量子阱同 InAs/GaSb 嘅邊緣電導
  喺短通道接近量子化值 $2e^2/h$；非磁性無序唔引起背散射，
  呢個係理論嘅硬預言而且被證實。拓撲量子計算用嘅 Majorana 模式
  更係將保護推到非阿貝爾統計（non-Abelian statistics）。
- **懷疑派最強論點**：通道一長，邊緣電導就跌穿量子化值——
  電子-電子相互作用、聲子、電荷 puddle、磁性雜質都會造成
  非彈性背散射；三維 TI 嘅體電導（bulk conduction）長期掩蓋表面態，
  好多「拓撲」宣稱其實係體載流子扮嘅。保護只保證態存在，
  唔保證佢唔同環境交換能量。
- **點樣裁決**：量度電導隨長度、溫度、閘壓嘅標度；
  用非局域輸運（nonlocal transport）分辨邊緣定體；
  報告必須同時俾體載流子密度。

- **The optimists' strongest argument**: the edge conductance of HgTe quantum wells and InAs/GaSb in short channels approaches the quantized value $2e^2/h$; non-magnetic disorder does not cause backscattering, which is a hard prediction of the theory and has been confirmed. The Majorana modes used in topological quantum computing push the protection still further, to non-Abelian statistics.
- **The sceptics' strongest argument**: once the channel becomes long, the edge conductance falls below the quantized value — electron-electron interactions, phonons, charge puddles, and magnetic impurities all cause inelastic backscattering; the bulk conduction of three-dimensional TIs has long masked the surface states, and many “topological” claims are actually bulk carriers in disguise. The protection only guarantees that the states exist; it does not guarantee that they do not exchange energy with the environment.
- **How to adjudicate**: measure the scaling of conductance with length, temperature, and gate voltage; use nonlocal transport to distinguish edge from bulk; reports must simultaneously give the bulk carrier density.

### 根本分歧 2：二維材料嘅未來係「單層物理」定「堆疊工程」？
**Is the future monolayer physics or van der Waals stacking engineering?**

- **單層派**：石墨烯嘅 Dirac 物理、單層 MoS₂ 嘅直接帶隙同谷光學，
  都係單層先有嘅性質；理解單層係一切嘅地基。
  Mak 2010 證明單層 MoS₂ 由間接帶隙變直接帶隙，
  光致發光增強幾個數量級，係教科書級例子。
- **堆疊派**：范德華異質結（van der Waals heterostructures）
  可以任意組合材料、扭轉角度、封裝 hBN，
  參數空間遠大於單一材料；Cao 2018 魔角超導證明
  「扭一扭」就造出全新相圖，呢個係材料設計嘅新範式。
- **點樣裁決**：睇可重複性同良率——堆疊器件嘅扭角均勻性、
  界面污染控制到咩程度，先決定佢係實驗室藝術定技術平台。

- **The monolayer camp**: the Dirac physics of graphene and the direct band gap and valley optics of monolayer MoS₂ are all properties that exist only in a monolayer; understanding the monolayer is the foundation of everything. Mak in 2010 proved that monolayer MoS₂ changes from an indirect band gap to a direct band gap, with photoluminescence enhanced by several orders of magnitude, a textbook-level example.
- **The stacking camp**: van der Waals heterostructures can arbitrarily combine materials, twist angles, and hBN encapsulation, and the parameter space is far larger than that of a single material; Cao's 2018 magic-angle superconductivity proved that “giving it a twist” creates an entirely new phase diagram, which is a new paradigm of materials design.
- **How to adjudicate**: look at reproducibility and yield — to what extent the twist-angle uniformity and interface contamination of stacked devices are controlled determines whether it is laboratory art or a technology platform.

### 根本分歧 3：強關聯定單粒子能帶圖景，邊個先係主角？
**Strong correlations or single-particle band picture: who leads?**

- **能帶派**：拓撲分類、Berry 曲率、邊緣態全部建基於
  單粒子（或平均場）能帶；絕大多數 TI 現象用密度泛函理論
  加自旋-軌道耦合就預言到，Zhang 2009 就係典範。
- **關聯派**：平帶（flat band）入面動能被壓扁，
  庫侖相互作用話事，出現 Mott 絕緣、超導、磁性，
  單粒子圖景失效；分數量子霍爾效應更加係
  拓撲序（topological order）唔可以由能帶不變量描述嘅證據。
- **點樣裁決**：比較帶寬 $W$ 同相互作用 $U$ 嘅大小；
  $U/W\ll1$ 用能帶，$U/W\gtrsim1$ 必須用多體方法。

- **The band camp**: topological classification, Berry curvature, and edge states are all built on single-particle (or mean-field) bands; the vast majority of TI phenomena can be predicted by density functional theory plus spin-orbit coupling, and Zhang 2009 is the exemplar.
- **The correlation camp**: in a flat band the kinetic energy is flattened, Coulomb interactions call the shots, and Mott insulation, superconductivity, and magnetism appear, so the single-particle picture fails; the fractional quantum Hall effect is, moreover, evidence that topological order cannot be described by band invariants.
- **How to adjudicate**: compare the sizes of the bandwidth $W$ and the interaction $U$; for $U/W\ll1$ use bands, and for $U/W\gtrsim1$ many-body methods must be used.

```mermaid
graph TD
    A[Disagreements 分歧] --> B[Protection robustness 保護夠硬淨?]
    A --> C[Monolayer vs stacking 單層定堆疊]
    A --> D[Band vs correlation 能帶定關聯]
    B --> E[Length and T scaling 長度溫度標度]
    C --> F[Yield and twist control 良率扭角控制]
    D --> G[Compare U and W 比較U與W]
```

---

## 問題 3：10 個深度理解問題
## Question 3: Ten Questions That Distinguish Deep Understanding from Memorization

1. 石墨烯點解有兩個不等價谷 K 同 K′？谷自由度同自旋有咩異同？
   **Why does graphene have two inequivalent valleys, K and K′? What are the similarities and differences between the valley degree of freedom and spin?**
2. 將石墨烯嘅質量項 $m\sigma_z$ 由正變負，Chern 數點變？點解中間一定要關帶隙？
   **When the mass term $m\sigma_z$ of graphene is changed from positive to negative, how does the Chern number change? Why must the band gap necessarily close in between?**
3. 量子自旋霍爾邊緣態點解唔可以被非磁性雜質背散射？用時間反演論證。
   **Why can quantum spin Hall edge states not be backscattered by non-magnetic impurities? Argue using time reversal.**
4. 單層 MoS₂ 點解係直接帶隙、雙層又變返間接帶隙？邊啲軌道喺作怪？
   **Why is monolayer MoS₂ a direct band gap, while the bilayer becomes an indirect band gap again? Which orbitals are responsible?**
5. 谷選擇圓偏振光吸收嘅選擇定則係點嚟？Berry 曲率喺入面扮演咩角色？
   **Where does the selection rule for valley-selective circularly polarized light absorption come from? What role does Berry curvature play in it?**
6. Bi₂Se₃ 表面 Dirac 錐點解只有一個（奇數）？偶數個會點？
   **Why does the Bi₂Se₃ surface Dirac cone number only one (an odd number)? What would happen with an even number?**
7. Haldane 模型冇外加磁場，點樣打破時間反演而得到 $C=1$？
   **The Haldane model has no externally applied magnetic field; how does it break time-reversal symmetry and obtain $C=1$?**
8. 魔角扭轉雙層石墨烯嘅平帶點嚟？扭角點解要約 1.1°？
   **Where do the flat bands of magic-angle twisted bilayer graphene come from? Why does the twist angle need to be about 1.1°?**
9. 點樣用實驗分辨「拓撲邊緣電導」同「普通體電導」？設計量度方案。
   **How can experiment distinguish “topological edge conduction” from “ordinary bulk conduction”? Design a measurement scheme.**
10. 加磁場之後 Z₂ 拓撲絕緣體嘅邊緣態會點？同量子霍爾邊緣態點接駁？
    **After a magnetic field is applied, what happens to the edge states of a Z₂ topological insulator? How do they connect to quantum Hall edge states?**

---

## Deep Dive 1：石墨烯——無質量 Dirac 費米子與谷物理
## Deep Dive 1: Graphene — Massless Dirac Fermions and Valley Physics

| English | 中文 | Physical meaning 物理意義 |
|---|---|---|
| Honeycomb lattice | 蜂窩晶格 | 兩個子晶格 A、B，三角 Bravais 晶格加基元 |
| Dirac point | Dirac 點 | K、K′ 處價帶導帶線性相交 |
| Pseudospin | 贗自旋 | 子晶格自由度，鎖定動量方向 |
| Valley | 谷 | K / K′ 兩個不等價動量谷 |
| Klein tunneling | Klein 隧穿 | 垂直入射勢壘透射率為 1 |

石墨烯碳原子 $sp^2$ 雜化，面外 $p_z$ 軌道組成 $\pi$ 能帶。
緊束縛（tight-binding）近似下色散為：

The carbon atoms of graphene are $sp^2$ hybridized, and the out-of-plane $p_z$ orbitals form the $\pi$ bands. In the tight-binding approximation, the dispersion is:

$$E(\mathbf{k})=\pm t\sqrt{3+f(\mathbf{k})},\qquad t\approx2.8\ \text{eV}$$

喺 K 點附近展開，得到二維 Dirac 哈密頓量：

Expanding near the K point gives the two-dimensional Dirac Hamiltonian:

$$H_K=\hbar v_F(\sigma_x k_x+\sigma_y k_y),\qquad v_F\approx10^6\ \text{m/s}\approx c/300$$

線性色散帶嚟三個標誌性後果：
（1）態密度正比於 $|E|$，費米能處為零——半金屬（semimetal）；
（2）迴旋質量 $m_c=E_F/v_F^2$ 隨載流子密度變，唔係常數；
（3）Berry 相位為 $\pi$，導致反常整數量子霍爾序列
$\sigma_{xy}=\pm4(n+\tfrac12)e^2/h$，因子 4 嚟自自旋×谷簡併。

Linear dispersion brings three signature consequences: (1) the density of states is proportional to $|E|$ and is zero at the Fermi energy — a semimetal; (2) the cyclotron mass $m_c=E_F/v_F^2$ varies with carrier density and is not a constant; (3) the Berry phase is $\pi$, leading to the anomalous integer quantum Hall sequence $\sigma_{xy}=\pm4(n+\tfrac12)e^2/h$, where the factor 4 comes from the spin × valley degeneracy.

加質量項 $m\sigma_z$（例如子晶格對稱破缺，石墨烯放喺 hBN 上）
打開帶隙 $2|m|$，每個谷貢獻半整數 Chern 數
$C_K=\tfrac12\mathrm{sgn}(m)$、$C_{K'}=-\tfrac12\mathrm{sgn}(m)$，
總 Chern 數為零但谷 Chern 數非零——呢個係谷霍爾效應嘅根源，
亦解釋點解「半整數」必須成對出現先至物理。

Adding a mass term $m\sigma_z$ (for example sublattice symmetry breaking, with graphene placed on hBN) opens a band gap $2|m|$, and each valley contributes a half-integer Chern number $C_K=\tfrac12\mathrm{sgn}(m)$ and $C_{K'}=-\tfrac12\mathrm{sgn}(m)$; the total Chern number is zero but the valley Chern number is nonzero — this is the origin of the valley Hall effect, and it also explains why “half-integers” must appear in pairs to be physical.

**限制與誠實話**：石墨烯冇帶隙，開關比（on/off ratio）太差，
做唔到邏輯電晶體；佢嘅價值喺高遷移率、透明導電、傳感同基礎物理。
原文問「Graphene 嘅 limitations」，答案就係呢句：
零帶隙係佢最迷人亦最致命嘅性質。

**Limitations and honest words**: graphene has no band gap and its on/off ratio is too poor, so it cannot make a logic transistor; its value lies in high mobility, transparent conduction, sensing, and fundamental physics. The original text asks about “the limitations of graphene”, and the answer is this sentence: the zero band gap is its most fascinating and also its most fatal property.

```mermaid
graph TD
    A[Honeycomb lattice 蜂窩晶格] --> B[Two sublattices 兩子晶格]
    B --> C[Dirac points K and K prime]
    C --> D[Linear dispersion 線性色散]
    D --> E[Berry phase pi]
    D --> F[Klein tunneling Klein隧穿]
    C --> G[Valley degree 谷自由度]
    G --> H[Valley Hall 谷霍爾效應]
```

---

## Deep Dive 2：拓撲絕緣體——Z₂ 不變量與螺旋邊緣態
## Deep Dive 2: Topological Insulators — Z2 Invariant and Helical Edge States

| English | 中文 | Physical meaning 物理意義 |
|---|---|---|
| Band inversion | 能帶反轉 | 自旋-軌道耦合令導帶價帶次序顛倒 |
| Z2 invariant | Z₂ 不變量 | $\nu=0$ 平庸，$\nu=1$ 拓撲 |
| Helical edge | 螺旋邊緣態 | 自旋向上向右、向下向左 |
| Spin-momentum locking | 自旋-動量鎖定 | 自旋方向由動量方向決定 |

Kane 2005 同 Mele 2005 嘅模型：石墨烯加自旋-軌道耦合
（spin-orbit coupling, SOC），打開拓撲帶隙。
但碳嘅 SOC 太弱（微電子伏特量級），真正實現要靠重元素：
Bernevig 2006 指出 HgTe 量子阱厚度超過臨界值約 6.3 nm 時
能帶反轉，變成二維 TI，邊緣電導量子化為 $2e^2/h$。

The 2005 model of Kane and Mele: graphene plus spin-orbit coupling (SOC) opens a topological band gap. But the SOC of carbon is too weak (of the order of micro-electronvolts), and real realisation must rely on heavy elements: Bernevig in 2006 pointed out that when the thickness of an HgTe quantum well exceeds a critical value of about 6.3 nm, the bands invert, it becomes a two-dimensional TI, and the edge conductance is quantized as $2e^2/h$.

三維強 TI（Bi₂Se₃、Bi₂Te₃、Sb₂Te₃）表面有單個 Dirac 錐，
哈密頓量 $H=v_F(\sigma_x k_y-\sigma_y k_x)$，
自旋垂直於動量且鎖定——背散射要同時反轉自旋，
非磁性雜質做唔到。呢個就係「保護」嘅微觀圖像。

Three-dimensional strong TIs (Bi₂Se₃, Bi₂Te₃, Sb₂Te₃) have a single Dirac cone on the surface, with Hamiltonian $H=v_F(\sigma_x k_y-\sigma_y k_x)$, and the spin is perpendicular to the momentum and locked to it — backscattering would have to reverse the spin at the same time, which non-magnetic impurities cannot do. This is the microscopic picture of “protection”.

Z₂ 不變量嘅實用計算（有反演對稱時，Fu-Kane 公式）：
睇八個時間反演不變動量點嘅宇稱本徵值乘積：

A practical calculation of the Z₂ invariant (when there is inversion symmetry, the Fu-Kane formula): look at the product of the parity eigenvalues at the eight time-reversal-invariant momentum points:

$$(-1)^{\nu}=\prod_{i=1}^{8}\delta_i,\qquad \delta_i=\prod_{m}\xi_{2m}(\Gamma_i)$$

乘積為 $-1$ 即 $\nu=1$。呢條式令第一性原理計算可以
批量篩選拓撲材料，係領域爆發式增長嘅工具原因之一。

A product of $-1$ means $\nu=1$. This formula allows first-principles calculations to screen topological materials in batches, and is one of the tool-related reasons for the field's explosive growth.

```mermaid
graph TD
    A[Heavy elements 重元素] --> B[Strong SOC 強自旋軌道耦合]
    B --> C[Band inversion 能帶反轉]
    C --> D[Z2 equals 1]
    D --> E[Helical edge 螺旋邊緣]
    E --> F[No backscattering 無背散射]
    F --> G[Conductance 2e2 over h]
    D --> H[Surface Dirac cone 表面Dirac錐]
```

---

## Deep Dive 3：TMDs——直接帶隙、強 SOC 與谷光學
## Deep Dive 3: TMDs — Direct Gap, Strong SOC and Valley Optics

| English | 中文 | Physical meaning 物理意義 |
|---|---|---|
| MX2 monolayer | MX₂ 單層 | M=Mo/W，X=S/Se/Te，三明治結構 |
| Direct band gap | 直接帶隙 | 單層約 1.8 eV（MoS₂） |
| Spin-valley locking | 自旋-谷鎖定 | 谷同自旋一齊被選擇 |
| Exciton | 激子 | 電子-空穴束縛態，束縛能數百 meV |

單層 MoS₂ 帶隙約 1.88 eV 直接帶隙（K 點），
雙層變間接帶隙約 1.29 eV。原因：K 點態嚟自 Mo 的 $d$ 軌道，
層間耦合弱；$\Gamma$ 同 Q 點態有 S 的 $p_z$ 成分，
層間耦合強，隨層數移動。Mak 2010 用光致發光證實呢個轉變。

Monolayer MoS₂ has a direct band gap of about 1.88 eV (at the K point), while the bilayer becomes an indirect band gap of about 1.29 eV. The reason: the K-point states come from the $d$ orbitals of Mo and the interlayer coupling is weak; the $\Gamma$- and Q-point states have S $p_z$ components, the interlayer coupling is strong, and they move with the number of layers. Mak in 2010 used photoluminescence to confirm this transition.

Xiao 2012 系統整理谷物理：K 谷 Berry 曲率為正、K′ 為負，

Xiao in 2012 systematically organised valley physics: the Berry curvature of the K valley is positive and that of the K′ valley is negative,

$$\Omega(\mathbf{k})=\tau\,\frac{2a^2t^2\Delta}{( \Delta^2+4a^2t^2k^2)^{3/2}},\qquad \tau=\pm1\ \text{for K/K}'$$

圓偏振光 $\sigma^+$ 只耦合 K 谷、$\sigma^-$ 只耦合 K′ 谷，
加埋價帶自旋劈裂（MoS₂ 約 150 meV，WSe₂ 約 400 meV），
得到自旋-谷鎖定——光可以寫入谷極化，係谷電子學（valleytronics）嘅基礎。

Circularly polarized light $\sigma^+$ couples only to the K valley and $\sigma^-$ only to the K′ valley; together with the valence-band spin splitting (about 150 meV for MoS₂ and about 400 meV for WSe₂), this gives spin-valley locking — light can write in valley polarization, which is the foundation of valleytronics.

二維激子束縛能高達 0.3–0.5 eV（屏蔽弱），
室溫下激子主導光學響應，呢點同傳統半導體量子阱好唔同，
分析吸收譜時唔可以忽略電子-空穴相互作用。

The binding energy of two-dimensional excitons is as high as 0.3–0.5 eV (screening is weak), and at room temperature excitons dominate the optical response, which is very different from traditional semiconductor quantum wells; when analysing absorption spectra, electron-hole interactions cannot be neglected.

```mermaid
graph TD
    A[MX2 monolayer 單層TMD] --> B[Direct gap 直接帶隙]
    A --> C[Strong SOC 強SOC]
    A --> D[Broken inversion 反演破缺]
    B --> E[Strong photoluminescence 強發光]
    C --> F[Spin splitting 自旋劈裂]
    D --> G[Valley contrast 谷對比]
    F --> H[Spin-valley locking 自旋谷鎖定]
    G --> H
    H --> I[Valleytronics 谷電子學]
```

---

## Deep Dive 4：實驗與計算方法——點樣「證明」拓撲
## Deep Dive 4: Experimental and Computational Methods

**製備**：機械剝離（質素最高、產量最低）、化學氣相沉積 CVD
（大面積、多晶界）、分子束外延 MBE（TI 薄膜主流）。
hBN 封裝（encapsulation）係高遷移率器件嘅標準動作，
隔絕基底無序同吸附物。

**Preparation**: mechanical exfoliation (highest quality, lowest yield), chemical vapour deposition, CVD (large area, many grain boundaries), and molecular beam epitaxy, MBE (the mainstream for TI thin films). hBN encapsulation is the standard move for high-mobility devices, isolating them from substrate disorder and adsorbates.

**量度工具箱**：
- 輸運：霍爾電導量子化、非局域電阻、弱反局域化（weak antilocalization）；
- 譜學：角分辨光電子能譜 ARPES 直接影 Dirac 錐；
  掃描隧道顯微鏡 STM 睇局域態密度同準粒子干涉；
- 光學：光致發光、圓偏振分辨反射、拉曼（層數同應變指紋）。

**Measurement toolbox**:
- Transport: Hall conductance quantization, nonlocal resistance, and weak antilocalization;
- Spectroscopy: angle-resolved photoemission spectroscopy, ARPES, directly images the Dirac cone; the scanning tunnelling microscope, STM, looks at the local density of states and quasiparticle interference;
- Optics: photoluminescence, circular-polarization-resolved reflection, and Raman (fingerprints of layer number and strain).

**計算**：密度泛函理論加 SOC 算能帶反轉同宇稱；
Wannier 函數插值算 Berry 曲率同 Chern 數：

**Computation**: density functional theory plus SOC calculates band inversion and parity; Wannier-function interpolation calculates Berry curvature and the Chern number:

$$C=\frac{1}{2\pi}\int_{\mathrm{BZ}}\Omega_z(\mathbf{k})\,d^2k$$

數值積分要小心規範（gauge）奇異點，實務上用格點鏈路變量
（Fukui-Hatsugai-Suzuki 方法）保證結果係整數。

Numerical integration must be careful about gauge singularities; in practice, lattice link variables (the Fukui-Hatsugai-Suzuki method) are used to guarantee that the result is an integer.

**判據紀律**：宣稱拓撲之前，必須同時報告
體載流子密度、遷移率、通道長度標度、溫度依賴。
只有一條電導曲線接近 $2e^2/h$ 唔夠——普通彈道輸運都可以做到。

**Criteria discipline**: before claiming topology, one must simultaneously report the bulk carrier density, mobility, channel-length scaling, and temperature dependence. A single conductance curve close to $2e^2/h$ is not enough — ordinary ballistic transport can also do that.

```mermaid
graph TD
    A[Sample 樣品] --> B{Preparation 製備}
    B --> C[Exfoliation 剝離]
    B --> D[CVD]
    B --> E[MBE]
    C --> F[hBN encapsulation 封裝]
    D --> F
    E --> F
    F --> G[Transport 輸運]
    F --> H[ARPES and STM 譜學]
    F --> I[Optics 光學]
    G --> J[Claim topology 宣稱拓撲]
    H --> J
    I --> J
```

---

## Deep Dive 5：應用、扭轉電子學與開放問題
## Deep Dive 5: Applications, Twistronics and Open Problems

**應用地圖**（按成熟度排）：
1. 已落地：石墨烯傳感器、透明電極、TMD 光電探測器原型；
2. 中期：拓撲邊緣態低功耗互連、自旋-軌道矩（spin-orbit torque）磁存儲；
3. 長期：Majorana 拓撲量子計算——需要拓撲超導，
   實驗證據仍有爭議，係領域最需要誠實嘅地方。

**Application map** (arranged by maturity): 1. Already landed: graphene sensors, transparent electrodes, and TMD photodetector prototypes; 2. Medium term: low-power interconnects using topological edge states, and spin-orbit torque magnetic storage; 3. Long term: Majorana topological quantum computing — this requires topological superconductivity, the experimental evidence is still controversial, and it is where the field most needs honesty.

**扭轉電子學（twistronics）**：兩層石墨烯扭角 $\theta$，
莫爾週期 $L=a/[2\sin(\theta/2)]$，$\theta\approx1.1^\circ$ 時
$L\approx13$ nm，狄拉克速度被重整化到近乎零，平帶出現。
Cao 2018 觀察到半填充平帶嘅 Mott 樣絕緣同鄰近超導，
開啟「扭角做參數」嘅時代。TMD 扭轉雙層亦出現莫爾激子、
拓撲平帶同分數陳絕緣體候選。

**Twistronics**: two layers of graphene are twisted by an angle $\theta$, the moiré period is $L=a/[2\sin(\theta/2)]$, and when $\theta\approx1.1^\circ$, $L\approx13$ nm, the Dirac velocity is renormalized to almost zero, and flat bands appear. Cao in 2018 observed Mott-like insulation at half-filling of the flat band and neighbouring superconductivity, opening the era of “twist angle as a parameter”. Twisted TMD bilayers also exhibit moiré excitons, topological flat bands, and fractional Chern insulator candidates.

**開放問題**：
- 拓撲超導同 Majorana 零模嘅無爭議證據；
- 平帶超導嘅配對機制（聲子定電子關聯）；
- 二維磁性（CrI₃、Cr₂Ge₂Te₆）同拓撲嘅結合——
  量子反常霍爾效應嘅高溫實現；
- 大面積、高良率製備點樣追上實驗室質素。

**Open problems**:
- Uncontroversial evidence for topological superconductivity and Majorana zero modes;
- The pairing mechanism of flat-band superconductivity (phonons or electron correlations);
- The combination of two-dimensional magnetism (CrI₃, Cr₂Ge₂Te₆) with topology — high-temperature realisation of the quantum anomalous Hall effect;
- How large-area, high-yield preparation can catch up with laboratory quality.

```mermaid
graph TD
    A[Applications 應用] --> B[Sensors 傳感器]
    A --> C[Optoelectronics 光電子]
    A --> D[Spin-orbit torque 自旋軌道矩]
    A --> E[Topological quantum computing 拓撲量子計算]
    F[Twistronics 扭轉電子學] --> G[Moire flat bands 莫爾平帶]
    G --> H[Superconductivity 超導]
    G --> I[Mott insulator Mott絕緣]
    G --> J[Fractional Chern 分數陳絕緣]
```

---

## 詳解 1：兩個谷嘅來源
## Solution 1: Origin of the Two Valleys

蜂窩晶格布里淵區係六邊形，六個角分兩組：
K、K′′、K′′′′ 等價，K′ 等三個角等價，兩組互為時間反演伙伴。
谷唔係額外假設，而係晶格幾何嘅直接後果。
同自旋嘅異同：自旋係內稟角動量、受磁場 Zeeman 耦合；
谷係動量空間標籤、受應變同圓偏振光耦合，
谷間散射需要大動量轉移（約 $4\pi/3a$），所以長波無序下谷壽命長。

The Brillouin zone of the honeycomb lattice is a hexagon, and its six corners fall into two sets: K, K′′, K′′′′ are equivalent, the three corners including K′ are equivalent, and the two sets are time-reversal partners of each other. The valleys are not an extra assumption but a direct consequence of the lattice geometry. Similarities and differences with spin: spin is intrinsic angular momentum and couples to a magnetic field through the Zeeman coupling; valley is a momentum-space label and couples to strain and circularly polarized light, and intervalley scattering requires a large momentum transfer (about $4\pi/3a$), so under long-wavelength disorder the valley lifetime is long.

## 詳解 2：質量變號與 Chern 數
## Solution 2: Mass Sign Flip and Chern Number

單個 Dirac 錐加質量 $m$，Berry 曲率集中喺錐附近，
積分俾出 $C=\tfrac12\mathrm{sgn}(m)$。
$m$ 連續由正變負必須經過 $m=0$，嗰一刻帶隙關閉、曲率發散，
Chern 數先可以跳變。Haldane 模型就係令 K、K′ 兩谷質量同號，
總 $C=\pm1$；普通子晶格質量令兩谷反號，總 $C=0$。
呢個計算係成個拓撲能帶理論嘅最小完整例子，值得親手做一次。

A single Dirac cone with mass $m$ added has Berry curvature concentrated near the cone, and integrating it gives $C=\tfrac12\mathrm{sgn}(m)$. For $m$ to change continuously from positive to negative it must pass through $m=0$; at that moment the band gap closes and the curvature diverges, and only then can the Chern number jump. The Haldane model makes the masses of the two valleys K and K′ have the same sign, giving a total $C=\pm1$; an ordinary sublattice mass makes the two valleys have opposite signs, giving a total $C=0$. This calculation is the smallest complete example of the whole theory of topological bands and is worth doing by hand once.

## 詳解 3：背散射禁戒嘅時間反演論證
## Solution 3: Time-Reversal Argument Against Backscattering

螺旋邊緣上右行態 $|k,\uparrow\rangle$ 嘅時間反演伙伴係左行態
$|-k,\downarrow\rangle$。非磁性雜質勢 $V$ 唔破壞 TRS，
矩陣元 $\langle -k,\downarrow|V|k,\uparrow\rangle$ 喺 TRS 下
等於自己嘅負數，所以必須為零（Kramers 定理嘅邊緣版本）。
磁性雜質破壞 TRS，矩陣元即刻非零——保護嘅條件寫得好清楚：
保護對稱在，保護就在。

On a helical edge, the time-reversal partner of the right-moving state $|k,\uparrow\rangle$ is the left-moving state $|-k,\downarrow\rangle$. A non-magnetic impurity potential $V$ does not break TRS, and the matrix element $\langle -k,\downarrow|V|k,\uparrow\rangle$ under TRS equals its own negative, so it must be zero (the edge version of Kramers' theorem). A magnetic impurity breaks TRS and the matrix element immediately becomes nonzero — the condition for protection is written very clearly: if the protecting symmetry is present, the protection is present.

## 詳解 4：MoS₂ 層數與帶隙性質
## Solution 4: Layer Number and Gap Character in MoS2

K 點導帶同價帶主要係 Mo $d_{z^2}$ 同 $d_{x^2-y^2}\pm id_{xy}$，
被硫層夾喺中間，層間耦合弱，能量隨層數幾乎唔郁。
$\Gamma$ 點價帶有 S $p_z$ 成分，伸出層外，雙層時劈裂上移，
越過 K 點價帶頂，帶隙變間接。判據：睇邊啲軌道「伸出嚟」，
邊啲態就對層數敏感。呢個推理可以遷移到其他層狀材料。

The conduction and valence bands at the K point are mainly Mo $d_{z^2}$ and $d_{x^2-y^2}\pm id_{xy}$, sandwiched in the middle by the sulfur layers, so the interlayer coupling is weak and the energies hardly move with the number of layers. The valence band at the $\Gamma$ point has an S $p_z$ component that sticks out of the layer; in a bilayer it splits and moves up, overtaking the top of the K-point valence band, and the band gap becomes indirect. The criterion: look at which orbitals “stick out”; those states are the ones sensitive to layer number. This reasoning can be transferred to other layered materials.

## 詳解 5：谷選擇定則
## Solution 5: Valley Selection Rules

K 谷價帶到導帶躍遷嘅光學矩陣元帶有角動量 $\pm\hbar$，
同圓偏振光子角動量匹配；K′ 谷符號相反。
微觀上嚟自 Bloch 函數嘅軌道磁矩同 Berry 曲率同號鎖定：
$\Omega_K=-\Omega_{K'}$。所以 $\sigma^+$ 光只激發 K 谷激子，
量度發光圓偏振度就量度到谷極化。
谷間散射同交換作用會令極化衰減，係谷電子學要克服嘅退相干通道。

The optical matrix element for the transition from the valence band to the conduction band in the K valley carries angular momentum $\pm\hbar$, matching the angular momentum of a circularly polarized photon; the sign in the K′ valley is opposite. Microscopically this comes from the orbital magnetic moment of the Bloch functions and the Berry curvature being locked with the same sign: $\Omega_K=-\Omega_{K'}$. Therefore $\sigma^+$ light excites only K-valley excitons, and measuring the circular polarization of the luminescence measures the valley polarization. Intervalley scattering and exchange interaction cause the polarization to decay, which is the decoherence channel valleytronics must overcome.

## 詳解 6：奇數個 Dirac 錐
## Solution 6: Odd Number of Dirac Cones

普通二維金屬表面態（Shockley 態）總係成對出現，
可以靠表面勢推入體帶隙消失。TI 表面 Dirac 錐如果係偶數個，
同樣可以兩兩湮滅；奇數個就剩一個點樣都消唔走，
必須連接價帶同導帶——呢個就係 Z₂ 拓撲喺表面嘅指紋。
ARPES 數錐嘅個數，係判定強 TI 最直接嘅實驗。

Ordinary two-dimensional metal surface states (Shockley states) always appear in pairs and can be pushed by a surface potential into the bulk band gap and disappear. If the TI surface Dirac cones number an even number, they can likewise annihilate in pairs; if they number an odd number, one remains that cannot be eliminated no matter what and must connect the valence band and the conduction band — this is the fingerprint of Z₂ topology on the surface. Counting the number of cones with ARPES is the most direct experiment for determining a strong TI.

## 詳解 7：Haldane 模型點打破 TRS
## Solution 7: How the Haldane Model Breaks TRS

Haldane 1988 喺石墨烯次近鄰跳躍加複數相位 $te^{i\phi}$，
等效於每個六邊形穿過交錯磁通、總磁通為零。
呢個相位喺時間反演下變號，所以 TRS 被打破，
但唔需要淨磁場。兩谷質量同號，$C=1$，邊緣有手徵（chiral）態，
霍爾電導量子化 $e^2/h$。磁性拓撲絕緣體同量子反常霍爾效應
就係呢個模型嘅材料實現路線。

Haldane in 1988 added a complex phase $te^{i\phi}$ to the next-nearest-neighbour hopping of graphene, equivalent to staggered magnetic flux passing through each hexagon with zero total flux. This phase changes sign under time reversal, so TRS is broken, but no net magnetic field is needed. The masses of the two valleys have the same sign, $C=1$, the edge has chiral states, and the Hall conductance is quantized as $e^2/h$. Magnetic topological insulators and the quantum anomalous Hall effect are the materials-realisation route of this model.

## 詳解 8：魔角平帶
## Solution 8: Flat Bands at the Magic Angle

扭轉令兩層 Dirac 錐喺動量空間錯開 $\Delta K=2K\sin(\theta/2)$，
層間耦合 $w\approx110$ meV 同動能尺度 $\hbar v_F\Delta K$ 競爭。
當 $\theta\approx1.1^\circ$，兩者比例去到特定值，
重整化費米速度 $v^*\to0$，能帶壓平，態密度爆升，
庫侖作用 $U$ 相對帶寬變大，關聯相（Mott、超導）出現。
「魔角」唔係魔法，係兩個能量尺度相消嘅條件。

Twisting offsets the Dirac cones of the two layers in momentum space by $\Delta K=2K\sin(\theta/2)$, and the interlayer coupling $w\approx110$ meV competes with the kinetic-energy scale $\hbar v_F\Delta K$. When $\theta\approx1.1^\circ$, the ratio of the two reaches a specific value, the renormalized Fermi velocity $v^*\to0$, the bands are pressed flat, the density of states surges, the Coulomb interaction $U$ becomes large relative to the bandwidth, and correlated phases (Mott and superconductivity) appear. The “magic angle” is not magic; it is the condition for two energy scales to cancel.

## 詳解 9：分辨邊緣與體電導
## Solution 9: Separating Edge from Bulk Conduction

設計四重判據：（1）非局域量度——邊緣輸運俾出大非局域電阻，
體擴散俾出指數衰減；（2）長度標度——邊緣電導弱依賴長度，
體電導正比於寬長比；（3）閘壓掃描——費米能入體帶隙時
邊緣信號最強；（4）磁場響應——破壞 TRS 後螺旋邊緣電導下降。
四樣齊全先好宣稱拓撲邊緣輸運，缺一就要講明。

Design a fourfold criterion: (1) nonlocal measurement — edge transport gives a large nonlocal resistance, while bulk diffusion gives exponential decay; (2) length scaling — edge conductance depends weakly on length, while bulk conductance is proportional to the width-to-length ratio; (3) gate-voltage scan — the edge signal is strongest when the Fermi energy enters the bulk band gap; (4) magnetic-field response — after TRS is broken, the helical edge conductance falls. Only when all four are present should topological edge transport be claimed; if one is missing, that must be stated clearly.

## 詳解 10：磁場下的螺旋邊緣
## Solution 10: Helical Edges in a Magnetic Field

加磁場破壞 TRS，螺旋邊緣打開磁帶隙，背散射解禁，
電導跌離 $2e^2/h$。場再強，體進入量子霍爾區，
邊緣變成手徵態，電導變 $e^2/h$ 整數倍。
中間經過嘅相變正好示範：分類表隨對稱性改變，
$\mathbb{Z}_2$ 世界同 $\mathbb{Z}$（Chern）世界喺磁場軸上接駁。
呢條軸係理解「對稱決定分類」最具體嘅一課。

Applying a magnetic field breaks TRS, the helical edge opens a magnetic band gap, backscattering is unbanned, and the conductance falls away from $2e^2/h$. With a still stronger field, the bulk enters the quantum Hall regime, the edge becomes a chiral state, and the conductance becomes an integer multiple of $e^2/h$. The phase transition passed through in between demonstrates exactly this: the classification table changes with the symmetry, and the $\mathbb{Z}_2$ world and the $\mathbb{Z}$ (Chern) world connect along the magnetic-field axis. This axis is the most concrete lesson in understanding “symmetry decides classification”.

---

## 深度總結 Deep Insights Summary

1. **幾何先於能量** — Berry 曲率同拓撲不變量決定霍爾響應同邊緣態，
   能帶圖只係故事一半。
2. **整數即保護** — 不變量唔可以連續變，所以邊緣態對無序免疫；
   但保護只及存在，唔及耗散。
3. **對稱決定分類** — 先問 TRS 等對稱有無，再查十重分類表。
4. **Dirac 是通用語言** — 石墨烯、TI 表面、TMD 谷都係質量項正負號嘅故事。
5. **堆疊開新維度** — 范德華異質結同扭角將材料設計變成組合工程，
   平帶令關聯物理入場。

1. **Geometry before energy** — Berry curvature and topological invariants determine the Hall response and the edge states; the band diagram is only half the story.
2. **Integer means protection** — the invariant cannot change continuously, so edge states are immune to disorder; but the protection extends only to existence, not to dissipation.
3. **Symmetry decides classification** — first ask whether symmetries such as TRS are present, then consult the tenfold classification table.
4. **Dirac is the universal language** — graphene, TI surfaces, and TMD valleys are all stories of the sign of the mass term.
5. **Stacking opens a new dimension** — van der Waals heterostructures and twist angle turn materials design into combinatorial engineering, and flat bands bring correlation physics onto the stage.

**自學建議 Study plan**
- 必讀：Hasan 2010 同 Qi 2011 綜述；Xiao 2012 谷物理綜述。
- 計算練習：親手積分 Dirac 模型 Berry 曲率得到半整數 Chern 數；
  用緊束縛模型畫石墨烯同 MoS₂ 能帶。
- 工具：Python（NumPy、Matplotlib）、WannierTools 或 Kwant（輸運）。
- 產出：一份 HgTe 量子阱厚度相變嘅數值報告，附邊緣態波函數圖。

**Study plan**
- Essential reading: the reviews by Hasan 2010 and Qi 2011; Xiao's 2012 review of valley physics.
- Computational exercises: integrate the Berry curvature of the Dirac model by hand to obtain the half-integer Chern number; use a tight-binding model to draw the bands of graphene and MoS₂.
- Tools: Python (NumPy, Matplotlib), WannierTools, or Kwant (transport).
- Output: a numerical report on the thickness phase transition of an HgTe quantum well, with a figure of the edge-state wavefunction.

**Key references 關鍵文獻**
- Novoselov 2004, *Science* 306, 666 — 石墨烯剝離與場效應。
- Haldane 1988, *Phys. Rev. Lett.* 61, 2015 — 無磁場量子霍爾模型。
- Kane 2005, *Phys. Rev. Lett.* 95, 226801 — 量子自旋霍爾與 Z₂。
- Bernevig 2006, *Science* 314, 1757 — HgTe 量子阱預言。
- Zhang 2009, *Nature Physics* 5, 438 — Bi₂Se₃ 家族拓撲絕緣體。
- Mak 2010, *Phys. Rev. Lett.* 105, 136805 — 單層 MoS₂ 直接帶隙。
- Xiao 2012, *Rev. Mod. Phys.* 84, 1959 — Berry 曲率與谷物理。
- Cao 2018, *Nature* 556, 43 — 魔角扭轉雙層石墨烯超導。

## 補充：點樣讀一篇拓撲二維材料論文
## Supplement: How to Read a Paper in This Field

讀論文之前先問四條問題，答案通常喺摘要同第一張圖已經出現大半。
第一，材料係乜、厚度幾多層、用咩方法製備、基底係乜，
因為同一個化學式喺唔同製備條件下可以係完全唔同嘅物理系統，
載流子密度同無序程度往往比化學式本身更能決定量度結果。
第二，作者宣稱嘅拓撲性質建基於邊個不變量、邊種對稱性保護，
證據係輸運量子化、譜學 Dirac 錐、定係第一性原理計算，
三種證據嘅強度同失效模式完全唔同，唔可以混為一談。
第三，體電導有冇被獨立量度同扣除，費米能係咪真係落喺體帶隙入面，
通道長度同溫度依賴有冇報告，呢啲係分辨邊緣信號同體信號嘅關鍵細節，
亦係好多早期宣稱後來被推翻嘅位置。
第四，結果可唔可以重複、良率幾多、器件之間差異幾大，
單一「英雄器件」嘅曲線同統計分佈係兩回事。
養成呢個閱讀習慣之後，你會發現領域入面真正可靠嘅進展，
通常都係理論預言、材料製備、輸運同譜學四條線互相咬合嘅工作，
而唔係單一量度衝到某個量子化數值就宣稱完成。
呢個判據亦適用於你自己將來寫報告同做專題：
先講清對稱同不變量，再講材料同製備，
然後俾出邊緣同體嘅分離證據，最後先至講應用前景，
次序唔好倒轉，證據強度要同宣稱強度匹配。

Before reading a paper, first ask four questions; the answers usually already appear in large part in the abstract and the first figure. First, what is the material, how many layers thick is it, by what method was it prepared, and what is the substrate, because the same chemical formula under different preparation conditions can be a completely different physical system, and carrier density and the degree of disorder often determine the measurement results more than the chemical formula itself. Second, on which invariant and which symmetry protection is the author's claimed topological property based, and is the evidence transport quantization, a spectroscopic Dirac cone, or a first-principles calculation; the strength and failure modes of these three kinds of evidence are completely different and cannot be conflated. Third, has the bulk conduction been independently measured and subtracted, does the Fermi energy really fall inside the bulk band gap, and are the channel-length and temperature dependences reported; these are the key details for distinguishing edge signals from bulk signals, and also where many early claims were later overturned. Fourth, can the result be reproduced, what is the yield, and how large are the differences between devices; the curve of a single “hero device” and a statistical distribution are two different things. After developing this reading habit, you will find that the truly reliable progress in the field is usually work in which the four threads of theoretical prediction, materials preparation, transport, and spectroscopy mesh with each other, rather than a single measurement reaching some quantized value and then claiming completion. This criterion also applies to your own future reports and projects: first explain the symmetry and the invariant clearly, then discuss the material and preparation, then give the evidence separating edge and bulk, and only finally discuss application prospects; do not reverse the order, and the strength of the evidence must match the strength of the claim.
