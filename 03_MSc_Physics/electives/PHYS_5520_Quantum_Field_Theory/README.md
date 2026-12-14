# PHYS 5520 — Quantum Field Theory 量子場論
> **HKUST PHYS_5520_Quantum_Field_Theory | MSc elective, requires full undergrad physics + math maturity 研究生選修，需要完整本科物理與數學成熟度**
> **Bilingual deep self-study file · 中英對照深度自學檔案**

---

## 導論：為什麼需要量子場論 Introduction: Why Quantum Field Theory?

量子力學處理固定粒子數的系統，但相對論允許能量轉化為質量，粒子可以產生與湮滅。
Quantum mechanics deals with systems with a fixed number of particles, but relativity allows energy to be converted into mass, so particles can be created and annihilated.
當碰撞能量超過兩倍電子靜止能量約一點零二兆電子伏特時，光子在原子核附近可以產生電子與正電子對。
When the collision energy exceeds twice the electron rest energy, about 1.02 MeV, a photon near an atomic nucleus can create an electron–positron pair.
單粒子薛丁格方程無法描述這種過程，因為它預設粒子永遠存在，波函數的粒子數不變。
The single-particle Schrödinger equation cannot describe such a process, because it presupposes that the particle always exists and that the particle number of the wavefunction does not change.
量子場論的回答是把場提升為基本實體，粒子只是場的量子激發，正如聲子是晶格振動的量子。
Quantum field theory's answer is to promote the field to the fundamental entity; particles are merely the quantum excitations of the field, just as phonons are the quanta of lattice vibrations.
這個轉變同時解決了因果性問題：類空分隔的觀測量必須對易，否則超光速訊號會破壞相對論。
This shift simultaneously resolves the causality problem: observables at spacelike separation must commute, otherwise superluminal signalling would break relativity.
狄拉克在嘗試把量子力學與狹義相對論結合時預言了反物質，後來安德森在宇宙射線中發現正電子，證實了這個圖像。
While trying to combine quantum mechanics with special relativity, Dirac 1928 predicted antimatter; later, Anderson 1932 discovered the positron in cosmic rays, confirming this picture.
場論因此不是量子力學的裝飾，而是唯一同時滿足量子疊加、相對論協變與粒子數可變的框架。
Field theory is therefore not a decoration on quantum mechanics, but the only framework that simultaneously satisfies quantum superposition, relativistic covariance, and variable particle number.
標準模型就是一個量子場論：電磁、弱、強三種相互作用都由規範場傳遞，物質由費米子場描述。
The Standard Model is precisely a quantum field theory: the electromagnetic, weak, and strong interactions are all mediated by gauge fields, and matter is described by fermion fields.
它預言的磁矩、散射截面與衰變率與實驗吻合到驚人的精度，是人類最成功的物理理論之一。
The magnetic moments, scattering cross sections, and decay rates it predicts agree with experiment to astonishing precision, making it one of the most successful physical theories humanity has produced.
但場論也帶來無窮大、重整化、真空結構等深刻問題，至今仍在推動數學與物理的前沿。
Yet field theory also brings profound problems such as infinities, renormalisation, and the structure of the vacuum, which continue to drive the frontiers of mathematics and physics to this day.
本檔案保留原課程的核心關鍵詞：路徑積分、重整化、對稱性，並把它們展開成可自學的完整論述。
This file retains the original course's core keywords — path integral, renormalisation, and symmetry — and expands them into a complete account suitable for self-study.
先修要求包括電動力學、量子力學、統計力學、群論與複變函數；缺少任何一項都會在推導中卡住。
The prerequisites include electrodynamics, quantum mechanics, statistical mechanics, group theory, and complex analysis; lacking any one of them will cause one to get stuck in the derivations.
閱讀策略是先掌握自由場的量子化，再進入相互作用、費曼圖與重整化，最後看規範理論與有效場論。
The reading strategy is to first master the quantisation of free fields, then move on to interactions, Feynman diagrams, and renormalisation, and finally look at gauge theory and effective field theory.

## 問題一：五個核心心智模型 Core Mental Models

### 核心心智模型 1：場是本體，粒子是激發 Fields Are Fundamental, Particles Are Excitations
經典場如電磁場在每一個時空點都有數值；量子化後場算符在每點作用，產生或湮滅一個量子。
A classical field, such as the electromagnetic field, has a value at every spacetime point; after quantisation, the field operator acts at each point, creating or annihilating one quantum.
真空不是虛無，而是場的基態，仍然有零點漲落與虛粒子對的短暫出現。
The vacuum is not nothingness, but the ground state of the field, still possessing zero-point fluctuations and the brief appearance of virtual particle pairs.
卡西米爾效應測量到兩塊金屬板間因真空漲落受限而產生的吸引力，是真空不空的直接證據。
The Casimir effect measures the attractive force between two metal plates arising because vacuum fluctuations are restricted, and is direct evidence that the vacuum is not empty.
把粒子想成場的漣漪，就能理解為什麼同種粒子完全全同：它們是同一個場的同種激發。
Thinking of particles as ripples of a field makes it possible to understand why particles of the same kind are completely identical: they are excitations of the same kind of one and the same field.
電子之所以處處相同，不是巧合，而是因為全宇宙只有一個電子場。
Electrons are the same everywhere not by coincidence, but because there is only one electron field in the whole universe.
這個模型也解釋了自旋統計定理：整數自旋場必須對易、半整數自旋場必須反對易，否則因果性或能量下界被破壞。
This model also explains the spin–statistics theorem: integer-spin fields must commute and half-integer-spin fields must anticommute, otherwise causality or the lower bound on energy would be destroyed.
泡利不相容原理因此不是外加規則，而是費米子場反對易關係的直接後果。
The Pauli exclusion principle is therefore not an externally imposed rule, but a direct consequence of the anticommutation relations of fermion fields.

### 核心心智模型 2：對稱性決定動力學 Symmetry Dictates Dynamics
諾特定理把連續對稱性與守恆律一一對應：時間平移給能量守恆，空間平移給動量守恆，旋轉給角動量守恆。
Noether 1918: the theorem puts continuous symmetries and conservation laws in one-to-one correspondence — time translation gives conservation of energy, space translation gives conservation of momentum, and rotation gives conservation of angular momentum.
規範對稱性更進一步：要求場在每點可獨立做相位變換，就被迫引入電磁場與其耦合形式。
Gauge symmetry goes one step further: requiring that the field can undergo an independent phase transformation at each point forces one to introduce the electromagnetic field and the form of its coupling.
楊振寧與米爾斯把這個想法推廣到非阿貝爾群，奠定了強弱相互作用的理論基礎。
Yang 1954 and Mills 1954 generalised this idea to non-Abelian groups, laying the theoretical foundation for the strong and weak interactions.
所以寫拉格朗日量時，第一步不是猜方程，而是列出對稱性，讓對稱性篩選允許的項。
So when writing down a Lagrangian, the first step is not to guess the equations, but to list the symmetries and let the symmetries screen the allowed terms.
對稱性破缺同樣重要：希格斯機制讓規範玻色子獲得質量，同時保留理論的可重整性。
Symmetry breaking is equally important: the Higgs mechanism lets gauge bosons acquire mass while preserving the renormalisability of the theory.
溫伯格與薩拉姆用自發破缺統一了電磁與弱相互作用，預言了中性流與 W、Z 玻色子。
Weinberg 1967 and Salam 1968 used spontaneous breaking to unify the electromagnetic and weak interactions, predicting neutral currents and the W and Z bosons.
專家看一個新模型，先問它的對稱群是什麼、如何破缺、低能下留下什麼。
When experts look at a new model, they first ask what its symmetry group is, how it breaks, and what remains at low energy.

### 核心心智模型 3：路徑積分——對所有歷史求和 Path Integral: Sum over Histories
費曼的路徑積分把躍遷振幅寫成對所有可能路徑的加權求和，權重是作用量的指數。
Feynman 1948: the path integral writes the transition amplitude as a weighted sum over all possible paths, where the weight is the exponential of the action.
古典路徑是相位相長干涉的主導貢獻；離它太遠的路徑相位快速振盪而互相抵消。
The classical path is the dominant contribution from constructive interference of phase; paths too far from it have rapidly oscillating phases and cancel one another out.
推廣到場論，就是對所有場構型求和，生成泛函一次編碼全部關聯函數。
Generalised to field theory, this means summing over all field configurations, with the generating functional encoding all correlation functions at once.
路徑積分讓規範固定、鬼場、反常、有限溫度場論都變得自然，因為它們都是構型空間的幾何問題。
The path integral makes gauge fixing, ghost fields, anomalies, and finite-temperature field theory all become natural, because they are all geometric problems in configuration space.
它與正則量子化等價，但擅長的問題不同：正則法擅長譜與守恆量，路徑積分擅長散射與有效作用量。
It is equivalent to canonical quantisation, but the problems they excel at differ: the canonical method excels at spectra and conserved quantities, while the path integral excels at scattering and the effective action.
理解兩種語言的翻譯，是從「會算」進階到「懂場論」的分水嶺。
Understanding the translation between the two languages is the watershed in advancing from merely being able to calculate to genuinely understanding field theory.

### 核心心智模型 4：尺度分離與重整化群 Scale Separation and the Renormalisation Group
物理在不同尺度有不同有效描述：原子物理不需要夸克，流體力學不需要分子細節。
Physics has different effective descriptions at different scales: atomic physics does not need quarks, and fluid mechanics does not need molecular details.
重整化群描述耦合常數如何隨探測尺度流動，把「無窮大」重新詮釋為尺度之間的關係。
The renormalisation group describes how coupling constants flow with the probing scale, reinterpreting 'infinities' as relations between scales.
威爾遜把這個思想系統化，解釋了臨界現象的普適性：不同材料共享相同臨界指數。
Wilson 1971 systematised this idea and explained the universality of critical phenomena: different materials share the same critical exponents.
漸近自由是強相互作用的標誌：夸克在短距離近乎自由，在長距離被禁閉。
Asymptotic freedom is the hallmark of the strong interaction: quarks are nearly free at short distances and confined at long distances.
格羅斯、波利策與威爾切克各自獨立算出量子色動力學的貝塔函數為負，獲得諾貝爾獎。
Gross 1973, Politzer 1973, and Wilczek 1973 each independently calculated that the beta function of quantum chromodynamics is negative, and received the Nobel Prize.
有效場論的態度是誠實的：不假裝理論在所有尺度成立，而是明說截斷與誤差的冪次。
The attitude of effective field theory is honest: it does not pretend that the theory holds at all scales, but states explicitly the cutoff and the powers of the error.
費米的弱相互作用理論就是有效場論的典範，在 W 玻色子質量以下運作良好。
Fermi 1934: the theory of the weak interaction is the classic exemplar of an effective field theory, working well below the mass of the W boson.

### 核心心智模型 5：微擾是工具，不是真理 Perturbation Is a Tool, Not the Truth
費曼圖是微擾級數的圖像化記帳法，每張圖對應一個積分，階數越高貢獻通常越小。
Feynman diagrams are a pictorial bookkeeping method for a perturbation series; each diagram corresponds to an integral, and higher orders usually contribute less.
但級數往往是漸近級數，項數太多反而發散；最優截斷誤差由非微擾效應決定。
But the series is often an asymptotic series, and too many terms instead make it diverge; the error at optimal truncation is determined by nonperturbative effects.
強耦合、禁閉、相變、孤子都提醒我們：微擾看不見的物理同樣真實。
Strong coupling, confinement, phase transitions, and solitons all remind us that physics invisible to perturbation theory is equally real.
格點場論把時空離散化，用蒙特卡洛數值計算非微擾量，是目前夸克質量與強子譜的主要來源。
Lattice field theory discretises spacetime and uses Monte Carlo numerical computation for nonperturbative quantities, and is currently the main source of quark masses and the hadron spectrum.
專家的判斷力在於知道何時微擾可信、何時必須換方法、何時誤差估計在自欺。
Expert judgement lies in knowing when perturbation theory is trustworthy, when one must switch methods, and when an error estimate is self-deception.
測量塌縮與玻恩規則在場論中仍在：散射截面最終是機率，實驗以事例計數檢驗理論。
Measurement collapse and the Born rule are still present in field theory: scattering cross sections are ultimately probabilities, and experiments test the theory by counting events.
守恆定律、近似方法、數學語言與實驗檢驗——原檔案的五個通用模型，在場論中具體化為以上五點。
Conservation laws, approximation methods, mathematical language, and experimental testing — the five generic models of the original file — are made concrete in field theory as the five points above.

## 問題二：三個根本分歧 Fundamental Disagreements

### 根本分歧 1：場論是基本理論，還是有效描述？ Fundamental or Effective?
還原論者認為標準模型是更深理論的低能極限，弦論或量子引力會在普朗克尺度接手。
Reductionists hold that the Standard Model is the low-energy limit of a deeper theory, and that string theory or quantum gravity will take over at the Planck scale.
有效論者反駁：所有場論本質上都是有效的，追問「最終理論」可能誤解了科學的尺度結構。
Effectivists reply: all field theories are in essence effective, and pressing the question of a 'final theory' may misunderstand the scale structure of science.
最強論據在重整化群：不可重整項被高尺度壓抑，低能物理對紫外細節不敏感，這正是有效性的數學內容。
The strongest argument lies in the renormalisation group: nonrenormalisable terms are suppressed by the high scale, and low-energy physics is insensitive to ultraviolet details — this is precisely the mathematical content of effectiveness.
但希格斯質量對紫外尺度敏感的層級問題，又暗示新物理不應太遠，兩派各有數據支撐。
But the hierarchy problem, in which the Higgs mass is sensitive to the ultraviolet scale, in turn suggests that new physics should not be too far away, so both camps have data supporting them.
大型強子對撞機未發現超對稱粒子，使天平暫時傾向「自然性不是可靠嚮導」的一方。
The Large Hadron Collider has not discovered supersymmetric particles, tilting the balance for the time being toward the side holding that 'naturalness is not a reliable guide'.

### 根本分歧 2：真空能量與宇宙常數 Vacuum Energy and the Cosmological Constant
場論估計的真空能量密度比觀測到的宇宙常數大約一百二十個數量級，是物理學最嚴重的定量矛盾。
The vacuum energy density estimated by field theory is about 120 orders of magnitude larger than the observed cosmological constant, the most serious quantitative contradiction in physics.
一派認為某種對稱性如超對稱應精確抵消真空能量，我們只是還沒找到機制。
One camp holds that some symmetry, such as supersymmetry, should cancel the vacuum energy exactly, and that we simply have not yet found the mechanism.
另一派接受人擇原理：多重宇宙中只有真空能量夠小的區域能形成星系與觀察者。
Another camp accepts the anthropic principle: in a multiverse, only regions where the vacuum energy is small enough can form galaxies and observers.
溫伯格早在觀測加速膨脹之前就用人擇論證估計了宇宙常數的量級，這是人擇派最強的歷史論據。
Weinberg 1987 used an anthropic argument to estimate the order of magnitude of the cosmological constant well before the accelerated expansion was observed; this is the anthropic camp's strongest historical argument.
反對者指出人擇解釋放棄了可檢驗預言，違背了場論一貫的預測精神。
Opponents point out that the anthropic explanation abandons testable predictions, violating the predictive spirit that field theory has consistently upheld.
這個分歧牽動量子引力、弦景觀與科學方法論，短期內不會有實驗裁決。
This disagreement touches quantum gravity, the string landscape, and the methodology of science, and will not be adjudicated by experiment in the short term.

### 根本分歧 3：量子測量與詮釋 Measurement and Interpretation
哥本哈根詮釋把波函數塌縮當作測量的基本事實，場論計算只給機率，不問單一事例為何發生。
The Copenhagen interpretation treats wavefunction collapse as a basic fact of measurement; field-theory calculations give only probabilities and do not ask why a single event occurred.
多世界詮釋否認塌縮，認為退相干使各分支互不干涉，機率來自自我定位的不確定性。
The many-worlds interpretation denies collapse, holding that decoherence makes the branches not interfere with one another, and that probability comes from self-locating uncertainty.
退相干理論由祖雷克等人發展，解釋了為什麼宏觀疊加看不見，卻沒有單獨解決結果的唯一性。
Decoherence theory, developed by Zurek 1981 and others, explains why macroscopic superpositions are not seen, yet does not by itself resolve the uniqueness of the outcome.
貝爾不等式的實驗違反排除了局域隱變量，愛因斯坦與玻爾的爭論有了實驗結論，但詮釋之爭仍在。
The experimental violation of the Bell 1964 inequalities excluded local hidden variables, and the debate between Einstein and Bohr gained an experimental conclusion, but the dispute over interpretation remains.
對場論實踐者而言，三派給出相同的截面預言，分歧在於本體論而非計算。
For practitioners of field theory, the three camps give identical cross-section predictions; the disagreement lies in ontology rather than computation.
但它影響量子宇宙學與量子引力的表述，因為那裡沒有外在觀察者可供塌縮。
But it affects the formulation of quantum cosmology and quantum gravity, because there is no external observer there to provide collapse.

## 問題三：深度理解十問 Ten Questions Distinguishing Deep Understanding

1. 為什麼相對論加量子力學必然要求粒子數可變，而不是可選的推廣？ Why do relativity plus quantum mechanics necessarily require variable particle number, rather than it being an optional generalisation?
2. 路徑積分中相位抵消如何產生古典極限，作用量遠大於普朗克常數時發生什麼？ How does phase cancellation in the path integral produce the classical limit, and what happens when the action is far larger than Planck's constant?
3. 重整化是把無窮大藏起來，還是尺度物理的真實內容？請用電荷屏蔽說明。 Is renormalisation hiding infinities away, or is it the real content of scale physics? Please explain using charge screening.
4. 為什麼規範對稱性不是真實對稱性，而是描述冗餘？鬼場從何而來？ Why is gauge symmetry not a real symmetry but a descriptive redundancy? Where do ghost fields come from?
5. 自旋統計定理的證明用了哪些假設，違反它會破壞什麼？ What assumptions does the proof of the spin–statistics theorem use, and what would violating it destroy?
6. 漸近自由與禁閉如何從同一個貝塔函數讀出？ How are asymptotic freedom and confinement both read off from one and the same beta function?
7. 反常為什麼既是量子效應的勝利，又是理論一致性的威脅？ Why is an anomaly both a triumph of quantum effects and a threat to the consistency of a theory?
8. 給定散射數據，如何從截面反推耦合常數與新粒子質量？ Given scattering data, how does one infer coupling constants and new-particle masses back from cross sections?
9. 對稱性自發破缺與顯式破缺在譜上有何可觀測差別？ What observable difference in the spectrum separates spontaneous symmetry breaking from explicit breaking?
10. 場論如何連接凝聚態、宇宙學與粒子物理？舉一個跨領域的同一數學結構。 How does field theory connect condensed matter, cosmology, and particle physics? Give one mathematical structure shared across domains.

## Deep Dive 1：自由場量子化 Free-Field Quantisation

### 中英對照概念表 Bilingual Concept Table
| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Klein–Gordon field | 克萊因–戈登場 | Relativistic scalar field | 相對論性純量場，描述自旋零粒子 |
| Creation operator | 產生算符 | Adds one quantum | 增加一個粒子量子，改變粒子數 |
| Fock space | 福克空間 | All particle numbers | 所有粒子數態的直和空間 |
| Propagator | 傳播子 | Amplitude to travel | 粒子由一點到另一點的振幅 |
| Normal ordering | 正規排序 | Subtract vacuum energy | 扣除真空能量的排序約定 |

自由純量場的拉格朗日密度是動能減勢能，歐拉–拉格朗日方程給出克萊因–戈登方程。
The Lagrangian density of a free scalar field is kinetic energy minus potential energy, and the Euler–Lagrange equation gives the Klein–Gordon equation.
把場展開為平面波模式，每個模式就是一個諧振子，量子化即把振幅換成產生與湮滅算符。
Expanding the field into plane-wave modes, each mode is a harmonic oscillator, and quantisation amounts to replacing the amplitudes with creation and annihilation operators.
狄拉克場描述自旋二分之一，方程對時間與空間都是一階，負能解重新詮釋為反粒子。
The Dirac field describes spin one-half; its equation is first order in both time and space, and the negative-energy solutions are reinterpreted as antiparticles.
電磁場量子化需要處理規範自由度，庫侖規範只量子化橫向光子，協變規範則引入非物理極化。
Quantising the electromagnetic field requires handling the gauge degrees of freedom: Coulomb gauge quantises only the transverse photons, whereas covariant gauges introduce unphysical polarisations.
費曼傳播子是格林函數，帶有因果的極點處方，決定虛粒子如何傳遞相互作用。
The Feynman propagator is a Green function carrying a causal pole prescription, and it determines how virtual particles mediate interactions.

$$(\Box + m^2)\phi(x)=0,\qquad \Box=\partial_\mu\partial^\mu$$

$$[\phi(\mathbf{x},t),\pi(\mathbf{y},t)]=i\hbar\,\delta^3(\mathbf{x}-\mathbf{y})$$

```mermaid
graph TD
    A[Classical field 古典場] --> B[Mode expansion 模式展開]
    B --> C[Each mode oscillator 每模式諧振子]
    C --> D[Creation annihilation operators 產生湮滅算符]
    D --> E[Fock space 福克空間]
    E --> F[Particles as quanta 粒子即量子]
```

## Deep Dive 2：路徑積分與費曼圖 Path Integral and Feynman Diagrams

### 中英對照概念表 Bilingual Concept Table
| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Generating functional | 生成泛函 | All correlations at once | 一次生成全部關聯函數 |
| Vertex | 頂點 | Interaction point | 相互作用發生的時空點 |
| Loop diagram | 圈圖 | Virtual particle loop | 虛粒子閉合迴路的量子修正 |
| Wick contraction | 維克收縮 | Pair fields into propagators | 把場配對成傳播子 |
| Cross section | 散射截面 | Event probability measure | 事例機率的有效面積量度 |

生成泛函對源求導就得到關聯函數，相互作用以微擾級數展開，每一項畫成費曼圖。
Differentiating the generating functional with respect to the source yields the correlation functions; the interaction is expanded as a perturbation series, and each term is drawn as a Feynman diagram.
樹圖是經典層次的交換，圈圖是量子漲落修正，圈數越多通常壓抑越強。
Tree diagrams are exchange at the classical level, and loop diagrams are quantum-fluctuation corrections; the more loops there are, the stronger the suppression usually is.
費曼規則把圖翻譯成動量積分：外線、傳播子、頂點因子、對稱因子、動量守恆增量函數。
The Feynman rules translate a diagram into a momentum integral: external lines, propagators, vertex factors, symmetry factors, and the momentum-conservation delta function.
散射矩陣經 LSZ 約化從關聯函數提取，截面由矩陣元平方與相空間決定。
The scattering matrix is extracted from correlation functions via LSZ reduction, and the cross section is determined by the squared matrix element together with phase space.
電子反常磁矩的計算包含上萬張圖，結果與實驗吻合到十億分之一量級，是場論的招牌驗證。
The calculation of the electron anomalous magnetic moment involves tens of thousands of diagrams, and the result agrees with experiment at the level of parts in a billion; it is field theory's signature verification.

$$Z[J]=\int \mathcal{D}\phi\;\exp\!\left(\frac{i}{\hbar}S[\phi]+i\int J\phi\,d^4x\right)$$

$$d\sigma=\frac{1}{\text{flux}}\,|\mathcal{M}|^2\,d\Phi_n$$

```mermaid
graph TD
    A[Action 作用量] --> B[Path integral 路徑積分]
    B --> C[Generating functional 生成泛函]
    C --> D[Wick contractions 維克收縮]
    D --> E[Feynman diagrams 費曼圖]
    E --> F[Amplitude and cross section 振幅與截面]
```

## Deep Dive 3：重整化與重整化群 Renormalisation and Its Group

### 中英對照概念表 Bilingual Concept Table
| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Ultraviolet divergence | 紫外發散 | High-momentum infinity | 高動量積分的無窮大 |
| Counterterm | 對消項 | Cancels divergence | 抵消發散的拉格朗日修正項 |
| Beta function | 貝塔函數 | Coupling flow with scale | 耦合隨尺度的流動率 |
| Anomalous dimension | 反常維度 | Quantum scaling correction | 量子效應修正的標度維度 |
| Fixed point | 不動點 | Scale-invariant coupling | 尺度不變的耦合值 |

圈積分在高動量發散，早期被視為理論失敗；朝永振一郎、施溫格與費曼證明無窮大可吸收進質量與電荷的定義。
Loop integrals diverge at high momentum and were regarded early on as a failure of the theory; Tomonaga 1946, Schwinger 1948, and Feynman 1949 proved that the infinities can be absorbed into the definitions of mass and charge.
物理量如截面在重整化後有限且可預言，裸參數不可觀測，只依賴截斷的選擇。
Physical quantities such as cross sections are finite and predictive after renormalisation, while bare parameters are unobservable and depend only on the choice of cutoff.
卡蘭與西曼齊克方程把尺度依賴寫成微分方程，貝塔函數的符號決定耦合在紫外或紅外變強。
The Callan 1970 and Symanzik 1970 equations write the scale dependence as differential equations, and the sign of the beta function determines whether a coupling grows stronger in the ultraviolet or the infrared.
量子電動力學的電荷被真空極化屏蔽，探測越近看到的電荷越大，蘭姆位移就是其可測後果。
The charge in quantum electrodynamics is screened by vacuum polarisation: the closer one probes, the larger the charge one sees, and the Lamb shift is its measurable consequence.
蘭姆與雷瑟福測到氫原子能級的微小分裂，狄拉克理論無法解釋，直接催生了重整化量子電動力學。
Lamb 1947 and Retherford 1947 measured a tiny splitting of hydrogen energy levels that Dirac theory could not explain, directly giving rise to renormalised quantum electrodynamics.
現代觀點把重整化看作尺度分離的系統理論，不可重整理論也可用作有效場論。
The modern viewpoint regards renormalisation as the systematic theory of scale separation, and even nonrenormalisable theories can be used as effective field theories.

$$\mu\frac{dg}{d\mu}=\beta(g)=-\frac{b_0}{(4\pi)^2}g^3+\cdots$$

$$e^2(Q^2)=\frac{e^2}{1-\frac{e^2}{6\pi^2}\ln(Q^2/m_e^2)}$$

```mermaid
graph TD
    A[Loop divergence 圈圖發散] --> B[Regularisation 正規化]
    B --> C[Counterterms 對消項]
    C --> D[Finite predictions 有限預言]
    D --> E[Running coupling 流動耦合]
    E --> F{Fixed point 不動點}
    F --> G[Scale invariance 尺度不變]
```

## Deep Dive 4：規範理論與標準模型 Gauge Theory and the Standard Model

### 中英對照概念表 Bilingual Concept Table
| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Gauge boson | 規範玻色子 | Force carrier | 傳遞相互作用的玻色子 |
| Spontaneous breaking | 自發破缺 | Vacuum hides symmetry | 真空隱藏對稱性 |
| Goldstone boson | 戈德斯通玻色子 | Massless broken-symmetry mode | 破缺對稱性的無質量模式 |
| Anomaly cancellation | 反常抵消 | Consistency condition | 理論一致性的必要條件 |
| Confinement | 禁閉 | Quarks never isolated | 夸克永不單獨出現 |

非阿貝爾規範場自帶電荷，會自我相互作用，這是漸近自由與膠子動力學的根源。
Non-Abelian gauge fields carry charge themselves and self-interact, and this is the root of asymptotic freedom and gluon dynamics.
希格斯場的墨西哥帽勢使真空選一個方向，三個戈德斯通模式被 W 與 Z 玻色子吃掉成為縱向極化。
The Mexican-hat potential of the Higgs field makes the vacuum choose one direction, and three Goldstone modes are eaten by the W and Z bosons to become longitudinal polarisations.
希格斯玻色子在二零一二年於大型強子對撞機發現，質量約一百二十五吉電子伏特，補完標準模型。
The Higgs boson was discovered in 2012 at the Large Hadron Collider, with a mass of about 125 GeV, completing the Standard Model.
手徵反常使軸向量流不守恆，解釋了中性派介子衰變為兩個光子的速率。
The chiral anomaly makes the axial-vector current not conserved, and explains the rate at which the neutral pion decays into two photons.
阿德勒、貝爾與傑基夫算出反常係數；標準模型中各費米子的反常恰好抵消，否則規範不變性崩潰。
Adler 1969, Bell 1969, and Jackiw 1969 calculated the anomaly coefficient; in the Standard Model the anomalies of the various fermions cancel exactly, otherwise gauge invariance would collapse.
夸克禁閉尚無解析證明，格點計算與弦圖像顯示色通量管能量隨距離線性增長。
Quark confinement still has no analytic proof; lattice calculations and the string picture show that the energy of the colour flux tube grows linearly with distance.

$$\mathcal{L}=-\frac{1}{4}F^a_{\mu\nu}F^{a\mu\nu}+\bar\psi(i\gamma^\mu D_\mu-m)\psi$$

$$V(\phi)=-\mu^2|\phi|^2+\lambda|\phi|^4,\qquad v=\sqrt{\mu^2/\lambda}\approx246\ \text{GeV}$$

```mermaid
graph TD
    A[Gauge symmetry 規範對稱] --> B[Gauge bosons 規範玻色子]
    B --> C[Self interaction 自我相互作用]
    A --> D[Higgs field 希格斯場]
    D --> E[Spontaneous breaking 自發破缺]
    E --> F[Massive W Z 有質量玻色子]
    E --> G[Fermion masses 費米子質量]
```

## Deep Dive 5：非微擾方法與前沿 Nonperturbative Methods and Frontiers

### 中英對照概念表 Bilingual Concept Table
| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Lattice gauge theory | 格點規範理論 | Discretised spacetime | 離散時空上的數值場論 |
| Soliton | 孤子 | Topological lump | 拓撲穩定的局域解 |
| Instanton | 瞬子 | Tunnelling configuration | 歐氏時空的隧穿構型 |
| Duality | 對偶性 | Two descriptions, one physics | 兩種描述同一物理 |
| Conformal field theory | 共形場論 | Scale-invariant theory | 尺度不變的場論 |

格點場論把路徑積分變成有限維積分，重要性抽樣讓強子質量可從第一原理算出。
Lattice field theory turns the path integral into a finite-dimensional integral, and importance sampling allows hadron masses to be calculated from first principles.
瞬子是歐氏作用量的有限作用量解，描述真空之間的隧穿，解決了軸子與強 CP 問題的表述。
Instantons are finite-action solutions of the Euclidean action, describing tunnelling between vacua, and they resolve the formulation of the axion and strong CP problems.
馬爾達西納提出的 AdS/CFT 對偶把引力理論等同於邊界共形場論，成為強耦合計算的新工具。
The AdS/CFT duality proposed by Maldacena 1998 equates a theory of gravity with a boundary conformal field theory, becoming a new tool for strong-coupling calculations.
共形場論在臨界點與弦世界面出現，維度與算符乘積展開完全決定關聯函數。
Conformal field theory appears at critical points and on the string worldsheet, where dimensions and the operator product expansion completely determine the correlation functions.
量子場論同時是凝聚態的語言：超導、量子霍爾、拓撲相都用有效場論與陳–西蒙斯項描述。
Quantum field theory is at the same time the language of condensed matter: superconductivity, the quantum Hall effect, and topological phases are all described using effective field theory and Chern–Simons terms.
未解問題包括楊–米爾斯質量間隙、量子引力的場論表述、暗物質的場論模型與中微子質量起源。
Unsolved problems include the Yang–Mills mass gap, a field-theoretic formulation of quantum gravity, field-theory models of dark matter, and the origin of neutrino mass.
場論的統一性在於：同一套數學同時描述對撞機、早期宇宙與實驗室材料。
The unity of field theory lies in this: one and the same set of mathematics simultaneously describes colliders, the early universe, and laboratory materials.

$$S_E=\int d^4x_E\left[\frac{1}{2}(\partial\phi)^2+V(\phi)\right],\qquad Z=\int\mathcal{D}\phi\,e^{-S_E/\hbar}$$

$$\langle\phi(x)\phi(0)\rangle\sim\frac{1}{|x|^{2\Delta}}\quad\text{(conformal scaling 共形標度)}$$

```mermaid
graph TD
    A[Strong coupling 強耦合] --> B[Lattice 格點計算]
    A --> C[Duality 對偶]
    A --> D[Instantons 瞬子]
    B --> E[Hadron spectrum 強子譜]
    C --> F[Gravity dual 引力對偶]
    D --> G[Tunnelling 隧穿]
```

## 詳解 1：粒子數為何必須可變 Solution 1
不確定性原理允許在短時間內借用能量，當借用能量超過一對粒子的靜止能量，虛對變成實對只需要外場補足動量。
The uncertainty principle permits borrowing energy for a short time; when the borrowed energy exceeds the rest energy of a pair of particles, a virtual pair needs only an external field to make up the momentum in order to become a real pair.
相對論的質能關係保證能量可以轉質量，量子疊加保證各種粒子數的態同時存在於振幅中。
The relativistic mass–energy relation guarantees that energy can be converted into mass, and quantum superposition guarantees that states of various particle numbers exist simultaneously in the amplitude.
因此固定粒子數的波函數在原理上不完備，福克空間是最小的自洽擴充。
Therefore a wavefunction with a fixed particle number is incomplete in principle, and Fock space is the smallest self-consistent extension.
工程含義是對撞機設計必須計算多粒子末態的相空間，探測器要能重建噴注與缺失能量。
The engineering implication is that collider design must calculate the phase space of multiparticle final states, and detectors must be able to reconstruct jets and missing energy.

## 詳解 2：路徑積分的古典極限 Solution 2
作用量遠大於普朗克常數時，相位隨路徑變化極快，只有駐定作用量附近的路徑相長干涉。
When the action is far larger than Planck's constant, the phase varies extremely rapidly with the path, and only paths near the stationary action interfere constructively.
駐定條件正是歐拉–拉格朗日方程，所以古典力學是路徑積分的鞍點近似。
The stationarity condition is precisely the Euler–Lagrange equation, so classical mechanics is the saddle-point approximation to the path integral.
量子修正按普朗克常數的冪次展開，圈圖展開與半古典展開由此統一。
Quantum corrections expand in powers of Planck's constant, and the loop expansion and the semiclassical expansion are thereby unified.
這也解釋了為什麼宏觀物體不顯示干涉：其作用量與普朗克常數之比天文數字般大。
This also explains why macroscopic objects do not display interference: the ratio of their action to Planck's constant is astronomically large.

## 詳解 3：重整化不是藏無窮大 Solution 3
電荷屏蔽是可測物理：電子周圍的虛正負電子對極化，使遠處看到的有效電荷較小。
Charge screening is measurable physics: the virtual electron–positron pairs around an electron polarise, making the effective charge seen from far away smaller.
重整化把「在某尺度測到的電荷」定為參數，再預言其他尺度的電荷，預言可被散射實驗檢驗。
Renormalisation defines 'the charge measured at a certain scale' as the parameter, and then predicts the charge at other scales; the prediction can be tested by scattering experiments.
無窮大只是把截斷推到無限的數學假象；有限截斷下理論完全有限，截斷依賴被對消項吸收。
Infinities are merely the mathematical artefact of pushing the cutoff to infinity; at a finite cutoff the theory is completely finite, and the cutoff dependence is absorbed by counterterms.
所以重整化是尺度物理的記帳系統，而不是掩蓋失敗的技巧。
Renormalisation is therefore the bookkeeping system of scale physics, rather than a trick for covering up failure.

## 詳解 4：規範冗餘與鬼場 Solution 4
規範變換改變場的描述卻不改變物理態，如同換座標不改變幾何；它標記的是冗餘而非對稱。
A gauge transformation changes the description of the field without changing the physical state, just as changing coordinates does not change the geometry; what it marks is redundancy rather than symmetry.
路徑積分對所有構型求和時，同一物理態被重複計算無限多次，必須固定規範去除冗餘體積。
When the path integral sums over all configurations, the same physical state is counted repeatedly infinitely many times, so one must fix the gauge to remove the redundant volume.
法捷耶夫與波波夫引入的鬼場是反對易的純量場，專門抵消非物理極化的貢獻。
The ghost fields introduced by Faddeev 1967 and Popov 1967 are anticommuting scalar fields, specialised to cancel the contributions of unphysical polarisations.
鬼場不對應真實粒子，只出現在圈圖內部，這正是冗餘的數學影子。
Ghost fields correspond to no real particle and appear only inside loop diagrams; this is precisely the mathematical shadow of redundancy.

## 詳解 5：自旋統計定理 Solution 5
證明假設洛倫茲不變性、因果性、能量有下界與真空唯一，結論是整數自旋對易、半整數反對易。
The proof assumes Lorentz invariance, causality, a lower bound on energy, and a unique vacuum, and concludes that integer spin commutes while half-integer spin anticommutes.
若電子服從玻色統計，原子沒有殼層結構，化學與固體物理全部崩潰，物質無法穩定。
If electrons obeyed Bose statistics, atoms would have no shell structure, chemistry and solid-state physics would collapse entirely, and matter could not be stable.
若光子服從費米統計，激光與玻色–愛因斯坦凝聚不可能，黑體輻射公式也改變。
If photons obeyed Fermi statistics, lasers and Bose–Einstein condensation would be impossible, and the blackbody radiation formula would also change.
定理顯示統計不是約定，而是相對論與量子力學結合的強制結果。
The theorem shows that statistics is not a convention, but a forced consequence of combining relativity with quantum mechanics.

## 詳解 6：漸近自由與禁閉 Solution 6
量子色動力學的貝塔函數為負，耦合隨能量升高而減小，短距離夸克近乎自由，深度非彈性散射證實了這點。
The beta function of quantum chromodynamics is negative, so the coupling decreases as the energy rises and quarks at short distances are nearly free; deep inelastic scattering has confirmed this point.
同一流動反過來讀：低能耦合變大，微擾失效，色通量管形成，拉開夸克的能量足以產生新夸克對。
Reading the same flow in reverse: at low energy the coupling grows large, perturbation theory fails, a colour flux tube forms, and the energy needed to pull quarks apart is enough to create a new quark pair.
噴注現象是兩者的合影：硬散射產生自由夸克，隨後強子化成一束強子。
The jet phenomenon is a combined photograph of the two: hard scattering produces a free quark, which then hadronises into a bundle of hadrons.
格羅斯、波利策、威爾切克的計算因此同時解釋了短距離自由與長距離禁閉的趨勢。
The calculation by Gross 1973, Politzer 1973, and Wilczek 1973 therefore simultaneously explains short-distance freedom and the trend toward long-distance confinement.

## 詳解 7：反常的雙面性 Solution 7
經典對稱性在量子化後被測度或圈圖破壞，稱為反常；軸反常正確預言了派介子衰變率。
A classical symmetry broken after quantisation by the measure or by loop diagrams is called an anomaly; the axial anomaly correctly predicts the pion decay rate.
但規範反常若不抵消，理論失去么正性與可重整性，成為不一致的理論。
But if a gauge anomaly does not cancel, the theory loses unitarity and renormalisability and becomes an inconsistent theory.
標準模型中夸克與輕子的反常逐代抵消，這是電荷量子化與代結構的深刻線索。
In the Standard Model the anomalies of quarks and leptons cancel generation by generation, which is a profound clue to charge quantisation and the generation structure.
反常匹配還能約束強耦合相的低能譜，是非微擾推理的少數精確工具。
Anomaly matching can also constrain the low-energy spectrum of a strongly coupled phase, and is one of the few exact tools of nonperturbative reasoning.

## 詳解 8：從數據反推參數 Solution 8
截面隨能量掃描出現共振峰，峰位給新粒子質量，峰寬給壽命與耦合，角分布給自旋。
Scanning the cross section with energy reveals resonance peaks: the peak position gives the new particle's mass, the peak width gives its lifetime and coupling, and the angular distribution gives its spin.
全域擬合把所有實驗的截面、不對稱性與衰變率同時對參數求最佳值，並給出不確定度橢球。
A global fit simultaneously finds the parameter values that best match the cross sections, asymmetries, and decay rates of all experiments, and gives the uncertainty ellipsoid.
理論誤差來自截斷的微擾階數與部分子分布函數，必須與實驗誤差分開報告。
Theoretical errors come from the truncated perturbative order and from parton distribution functions, and must be reported separately from experimental errors.
這是場論與實驗的日常介面：拉格朗日參數進，事例計數出，中間全是可檢驗的計算鏈。
This is the everyday interface between field theory and experiment: Lagrangian parameters go in, event counts come out, and in between is an entirely testable chain of calculation.

## 詳解 9：自發與顯式破缺 Solution 9
顯式破缺在拉格朗日量中加入破缺項，譜中沒有必然的無質量粒子。
Explicit breaking adds breaking terms to the Lagrangian, and there is no necessarily massless particle in the spectrum.
自發破缺保持拉格朗日對稱，真空選方向，連續對稱性必然產生戈德斯通無質量玻色子。
Spontaneous breaking keeps the Lagrangian symmetric while the vacuum chooses a direction, and a continuous symmetry necessarily produces massless Goldstone bosons.
戈德斯通定理在規範理論中被希格斯機制改寫：無質量模式成為有質量規範玻色子的縱向分量。
Goldstone's theorem is rewritten in gauge theory by the Higgs mechanism: the massless modes become the longitudinal components of massive gauge bosons.
手徵對稱自發破缺給出輕派介子，派介子質量小正是近似戈德斯通玻色子的證據。
Spontaneous breaking of chiral symmetry gives light pions, and the smallness of the pion mass is precisely the evidence that they are approximate Goldstone bosons.

## 詳解 10：跨領域的同一結構 Solution 10
伊辛模型臨界點、量子色動力學手徵相變與希格斯機制共用同一套重整化群與有效勢語言。
The critical point of the Ising model, the chiral phase transition of quantum chromodynamics, and the Higgs mechanism share one and the same language of the renormalisation group and the effective potential.
超導體的邁斯納效應是電磁規範場獲得質量的凝聚態版本，與希格斯機制數學同構。
The Meissner effect in a superconductor is the condensed-matter version of the electromagnetic gauge field acquiring mass, mathematically isomorphic to the Higgs mechanism.
早期宇宙的暴脹用純量場勢能驅動，與粒子物理的希格斯勢是同一類模型。
Inflation in the early universe is driven by the potential energy of a scalar field, which is the same class of model as the Higgs potential in particle physics.
場論的價值正在這種遷移能力：一個領域的解法常是另一個領域的突破口。
The value of field theory lies precisely in this transferability: a solution in one domain is often the breakthrough point in another.

## 深度總結 Deep Insights Summary
1. **場是本體** — 粒子是激發，真空有結構，粒子數可變是相對論與量子的必然。
   **Fields are fundamental** — particles are excitations, the vacuum has structure, and variable particle number is a necessity of relativity and quantum theory.
2. **對稱性先行** — 先列對稱群與破缺方式，拉格朗日量與譜隨之而定。
   **Symmetry first** — list the symmetry group and the manner of breaking first, and the Lagrangian and the spectrum are then determined accordingly.
3. **尺度思維** — 重整化群把無窮大變成耦合流動，有效場論誠實標明適用範圍。
   **Scale thinking** — the renormalisation group turns infinities into the flow of couplings, and effective field theory honestly marks out its range of applicability.
4. **方法多元** — 微擾、格點、對偶、有效場論各有領地，判斷力在於選對工具。
   **Many methods** — perturbation theory, the lattice, duality, and effective field theory each have their territory, and judgement lies in choosing the right tool.
5. **開放前沿** — 質量間隙、真空能量、量子引力與暗物質仍等待下一代理論與實驗。
   **Open frontier** — the mass gap, vacuum energy, quantum gravity, and dark matter still await the next generation of theory and experiment.

## 參考文獻 References
| Citation | Year | Contribution 貢獻 |
|---|---|---|
| Dirac 1928 | 1928 | 相對論性電子方程與反物質預言 Relativistic electron equation |
| Feynman 1948 | 1948 | 路徑積分與圖像化微擾 Path integral and diagrams |
| Yang 1954 | 1954 | 非阿貝爾規範理論 Non-Abelian gauge theory |
| Weinberg 1967 | 1967 | 電弱統一模型 Electroweak unification |
| Wilson 1971 | 1971 | 重整化群與臨界現象 Renormalisation group |
| Gross 1973 | 1973 | 漸近自由 Asymptotic freedom |
| Maldacena 1998 | 1998 | AdS/CFT 對偶 AdS/CFT duality |
| Peskin 1995 | 1995 | 標準教科書 An Introduction to Quantum Field Theory |
| Schwartz 2014 | 2014 | 現代場論教材 Quantum Field Theory and the Standard Model |

**自學建議 Study plan**
- 必讀：Peskin 與 Schwartz 二選一精讀，Srednicki 作習題補充。
  Essential reading: choose one of Peskin and Schwartz for intensive reading, with Srednicki as a supplement of exercises.
- 配對：每章至少手算一張樹圖與一張圈圖，檢查量綱與極限。
  Pairing: for each chapter, calculate by hand at least one tree diagram and one loop diagram, checking dimensions and limits.
- 工具：Python 符號計算驗證跡與積分，格點概念可用公開程式碼體驗。
  Tools: use Python symbolic computation to verify traces and integrals, and experience lattice concepts with publicly available code.
- 產出：選一個過程如電子正電子湮滅，完整寫出振幅、截面與實驗比較。
  Output: choose one process, such as electron–positron annihilation, and write out in full the amplitude, the cross section, and the comparison with experiment.
