# MSPY 6710 — Neutrino Physics 中微子物理

> 中微子質量、混合、振盪、實驗與超越標準模型｜中英對照深度自學檔案
> MSc Physics Elective｜HKUST MSPY 6710｜Neutrino masses, mixing, oscillations, experiments and physics beyond the Standard Model｜a bilingual in-depth self-study file

中微子是標準模型中最安靜的粒子，卻給出最明確的超越標準模型證據：振盪證明質量非零與味混合存在。Neutrinos are weakly interacting messengers from the Sun, supernovae, reactors, accelerators and the early universe; their tiny masses connect particle physics, nuclear physics, astrophysics and cosmology.

Neutrinos are the quietest particles in the Standard Model, yet they provide the clearest evidence for physics beyond the Standard Model: oscillations prove that their masses are non-zero and that flavour mixing exists. Neutrinos are weakly interacting messengers from the Sun, supernovae, reactors, accelerators and the early universe; their tiny masses connect particle physics, nuclear physics, astrophysics and cosmology.

本課的推理主線是：產生時由帶電輕子定義味本徵態，傳播時由質量本徵態累積相位，探測時再投影回味。所有振盪實驗都是在不同 $L/E$、物質密度與本底條件下，測量同一組 PMNS 參數的不同組合。

The line of reasoning in this course is: at production the flavour eigenstate is defined by the charged lepton, during propagation the mass eigenstates accumulate phases, and at detection the state is projected back onto flavour. All oscillation experiments measure different combinations of the same set of PMNS parameters under different $L/E$, matter-density and background conditions.

## 雙語關鍵概念 Bilingual Key Concepts

| 中文概念 | English | Note |
|---|---|---|
| 味本徵態 | flavour eigenstate | Defined by the charged lepton at production and detection. |
| 質量本徵態 | mass eigenstate | Propagates with a definite mass and accumulates phase. |
| 混合角 | mixing angle | Sets the amplitude of flavour oscillation. |
| 物質效應 | matter effect | Electron density modifies the effective mixing, as in the MSW effect. |
| 蹺蹺板機制 | see-saw mechanism | A heavy scale suppresses the light neutrino mass. |
| 惰性中微子 | sterile neutrino | The proposed fourth species tested by short-baseline anomalies and $N_{\rm eff}$. |
| 無中微子雙 $\beta$ 衰變 | neutrinoless double beta decay | Tests lepton-number violation and the Majorana nature. |
| 平均自由程 | mean free path | Set by the cross section and the nucleon number density. |

---

## 核心心智模型

### 核心心智模型 1：弱作用孤行者 The weak-only interactor

中微子只參與弱作用與引力，不參與電磁與強作用，因此它與物質的作用機率極低。這使中微子能帶出太陽核心、超新星核心與地球內部資訊，也使探測需要千噸至萬噸靶質量。理解「弱」到甚麼程度，必須把截面、靶核子密度與平均自由程三個數字連起來算，不能只背一個孤立的量級。

Neutrinos participate only in the weak interaction and gravity, not in the electromagnetic or strong interactions, so their probability of interacting with matter is extremely low. This allows neutrinos to carry out information from the Sun's core, a supernova core and Earth's interior, and also means detection requires target masses of thousands to tens of thousands of tonnes. To understand how "weak" this is, one must calculate together the three numbers — cross section, target nucleon density and mean free path — rather than memorising a single isolated order of magnitude.

**帶電流截面的正確標度（修正版）**：在 GeV 能區，深非彈性散射（deep inelastic scattering, DIS）逐漸主導，每核子帶電流截面近似隨能量**線性**增長，而不是平方增長：

**The correct scaling of the charged-current cross section (corrected version)**: in the GeV energy region, deep inelastic scattering (DIS) gradually dominates, and the charged-current cross section per nucleon grows approximately **linearly** with energy, rather than quadratically:

$$\frac{\sigma_{\nu N}^{CC}}{N}\approx0.67\times10^{-38}\ {\rm cm^2}\times\left(\frac{E}{\rm GeV}\right),\qquad \frac{\sigma_{\bar\nu N}^{CC}}{N}\approx0.34\times10^{-38}\ {\rm cm^2}\times\left(\frac{E}{\rm GeV}\right)$$

即 $\sigma/E\approx0.67\times10^{-38}\ {\rm cm^2\,GeV^{-1}}$（中微子）與約一半的 $0.34\times10^{-38}\ {\rm cm^2\,GeV^{-1}}$（反中微子），此為 Particle Data Group (2024) 彙編的等標量靶（isoscalar target）量級。反中微子截面較小，源於螺旋度與夸克／反夸克分佈的差異：中微子主要打價夸克，反中微子打價夸克時末態輕子螺旋度不利，微分截面多出 $(1-y)^2$ 壓制因子，積分後約小一倍。

That is, $\sigma/E\approx0.67\times10^{-38}\ {\rm cm^2\,GeV^{-1}}$ (neutrinos) and about half as much, $0.34\times10^{-38}\ {\rm cm^2\,GeV^{-1}}$ (antineutrinos), the order of magnitude for an isoscalar target compiled by the Particle Data Group (2024). The antineutrino cross section is smaller because of helicity and the difference between quark and antiquark distributions: neutrinos mainly strike valence quarks, whereas when antineutrinos strike valence quarks the final-state lepton helicity is unfavourable, the differential cross section acquires an extra $(1-y)^2$ suppression factor, and after integration it is about a factor of two smaller.

適用能區必須講清楚，否則公式會被誤用。第一，約 $0.5$–$2$ GeV 是準彈性散射（quasi-elastic, QE）與共振產生（resonance production）區，截面由核子形狀因子與 $\Delta$ 共振主導，$\sigma/N$ 在 $10^{-38}\ {\rm cm^2}$ 量級趨於平台，線性式只是量級近似。第二，約 $5$–$100$ GeV 是 DIS 區，線性標度成立得最好，因為質心能量平方 $\hat s\approx2M_NE$ 隨 $E$ 線性增長，而點狀弱作用截面正比於 $G_F^2\hat s$。第三，TeV 以上 $W$ 傳播子效應使增長放緩，截面轉為約 $E^{0.3}$ 的緩慢上升，地球對 PeV 中微子開始變得不透明，這正是 IceCube 以地球吸收測量高能截面的原理。第四，MeV 能區完全是另一回事：反應爐反中微子的逆 $\beta$ 衰變截面約 $10^{-43}$–$10^{-42}\ {\rm cm^2}$（每自由質子，依能量而定），太陽中微子彈性散射更小，不能把 GeV 線性式外推到 MeV 而不加說明。原文把標度寫成 $(E/{\rm GeV})^2$ 是錯誤的：平方標度會在 $10$ GeV 高估十倍、在 $0.1$ GeV 低估十倍，量級推算全盤失真。

The applicable energy ranges must be stated clearly, otherwise the formula will be misused. First, about $0.5$–$2$ GeV is the quasi-elastic (QE) and resonance production region; the cross section is dominated by nucleon form factors and the $\Delta$ resonance, $\sigma/N$ tends to plateau at the $10^{-38}\ {\rm cm^2}$ level, and the linear formula is only an order-of-magnitude approximation. Second, about $5$–$100$ GeV is the DIS region, where the linear scaling holds best, because the squared centre-of-mass energy $\hat s\approx2M_NE$ grows linearly with $E$, while the pointlike weak-interaction cross section is proportional to $G_F^2\hat s$. Third, above the TeV scale the $W$-propagator effect slows the growth, the cross section turns into a slow rise of roughly $E^{0.3}$, and Earth begins to become opaque to PeV neutrinos; this is precisely the principle by which IceCube uses Earth absorption to measure the high-energy cross section. Fourth, the MeV region is an entirely different matter: the inverse $\beta$-decay cross section for reactor antineutrinos is about $10^{-43}$–$10^{-42}\ {\rm cm^2}$ (per free proton, depending on energy), solar-neutrino elastic scattering is smaller still, and the GeV linear formula must not be extrapolated to MeV energies without explanation. The original text wrote the scaling as $(E/{\rm GeV})^2$, which is wrong: quadratic scaling overestimates by a factor of ten at $10$ GeV and underestimates by a factor of ten at $0.1$ GeV, distorting order-of-magnitude estimates across the board.

**平均自由程重算**：平均自由程 $\lambda=1/(n_N\sigma)$，其中 $n_N$ 是核子數密度。核子質量約 $1$ 原子質量單位，故 $n_N\approx\rho N_A/(1\ {\rm g\,mol^{-1}})$：水（$\rho=1.0\ {\rm g\,cm^{-3}}$）約 $6.0\times10^{23}\ {\rm cm^{-3}}$，岩石（$\rho\approx2.7\ {\rm g\,cm^{-3}}$）約 $1.6\times10^{24}\ {\rm cm^{-3}}$，鐵（$\rho\approx7.9\ {\rm g\,cm^{-3}}$）約 $4.7\times10^{24}\ {\rm cm^{-3}}$。代入上式得：

**Recalculating the mean free path**: the mean free path is $\lambda=1/(n_N\sigma)$, where $n_N$ is the nucleon number density. A nucleon has a mass of about $1$ atomic mass unit, so $n_N\approx\rho N_A/(1\ {\rm g\,mol^{-1}})$: water ($\rho=1.0\ {\rm g\,cm^{-3}}$) has about $6.0\times10^{23}\ {\rm cm^{-3}}$, rock ($\rho\approx2.7\ {\rm g\,cm^{-3}}$) about $1.6\times10^{24}\ {\rm cm^{-3}}$, and iron ($\rho\approx7.9\ {\rm g\,cm^{-3}}$) about $4.7\times10^{24}\ {\rm cm^{-3}}$. Substituting into the formula above gives:

| 能量 Energy | $\sigma_{\nu N}^{CC}/N$ (cm²) | $\lambda$ 水 Water (m) | $\lambda$ 岩石 Rock (m) | $\lambda$ 鐵 Iron (m) |
|---|---|---|---|---|
| $1$ GeV | $0.67\times10^{-38}$ | $2.5\times10^{12}$ | $9.2\times10^{11}$ | $3.1\times10^{11}$ |
| $10$ GeV | $0.67\times10^{-37}$ | $2.5\times10^{11}$ | $9.2\times10^{10}$ | $3.1\times10^{10}$ |
| $100$ GeV | $0.67\times10^{-36}$ | $2.5\times10^{10}$ | $9.2\times10^{9}$ | $3.1\times10^{9}$ |

反中微子的 $\lambda$ 約為表中兩倍。換句話說，$1$ GeV 中微子在水中的平均自由程約 $2.5\times10^{12}$ m，約等於 $17$ 個天文單位；舊稿「$10^{15}$ m 量級」的說法把 MeV 與 GeV 能區混在一起，對 GeV 中微子高估約四百倍、接近三個數量級，必須廢棄。即使取地球平均密度約 $5.5\ {\rm g\,cm^{-3}}$，$1$ GeV 中微子穿越地球直徑 $1.27\times10^{7}$ m 的光學深度也只有約 $3\times10^{-5}$，所以「穿越地球幾乎不散射」在 GeV 以下完全成立；但到 $100$ TeV 以上光學深度接近一，地球吸收不可忽略，能量依賴本身成為測量工具。

The $\lambda$ for antineutrinos is about twice the values in the table. In other words, the mean free path of a $1$ GeV neutrino in water is about $2.5\times10^{12}$ m, roughly $17$ astronomical units; the old draft's claim of "the $10^{15}$ m level" mixed together the MeV and GeV energy regions, overestimating the value for GeV neutrinos by about a factor of four hundred, nearly three orders of magnitude, and must be discarded. Even taking Earth's mean density as about $5.5\ {\rm g\,cm^{-3}}$, the optical depth for a $1$ GeV neutrino crossing Earth's diameter of $1.27\times10^{7}$ m is only about $3\times10^{-5}$, so "crossing Earth with almost no scattering" holds completely below the GeV scale; but above $100$ TeV the optical depth approaches one, Earth absorption cannot be ignored, and the energy dependence itself becomes a measurement tool.

MeV 能區要分開算。以反應爐 $\bar\nu_e$（$E\approx4$ MeV）逆 $\beta$ 衰變為例，每自由質子截面約 $6.9\times10^{-43}\ {\rm cm^2}$；水中自由質子（氫核）只佔核子數的 $2/18$，折合每核子有效截面約 $7.6\times10^{-44}\ {\rm cm^2}$，故 $\lambda\approx1/(6.0\times10^{23}\times7.6\times10^{-44})\approx2.2\times10^{17}$ m，比 GeV 情形長五個數量級。這解釋了為何反應爐實驗要用噸級閃爍體、太陽實驗要用千噸靶材：不是通量太小，而是單一中微子作用的機率太小。中文理解：中微子天文學的困難不是訊號不存在，而是每單位靶質量的作用機率極低，本底控制與事例重建決定成敗；截面隨能量線性增長，也意味著高能實驗可以靠體積取勝、低能實驗必須靠純度與閾值取勝，兩種設計哲學由此分岔。

The MeV region must be calculated separately. Taking reactor $\bar\nu_e$ ($E\approx4$ MeV) inverse $\beta$ decay as an example, the cross section per free proton is about $6.9\times10^{-43}\ {\rm cm^2}$; free protons (hydrogen nuclei) in water account for only $2/18$ of the nucleon number, so the effective cross section per nucleon is about $7.6\times10^{-44}\ {\rm cm^2}$, giving $\lambda\approx1/(6.0\times10^{23}\times7.6\times10^{-44})\approx2.2\times10^{17}$ m, five orders of magnitude longer than in the GeV case. This explains why reactor experiments use tonne-scale scintillator and solar experiments use kilotonne targets: it is not that the flux is too small, but that the interaction probability of a single neutrino is too small. In short: the difficulty of neutrino astronomy is not that the signal does not exist, but that the interaction probability per unit target mass is extremely low, so background control and event reconstruction decide success or failure; and because the cross section grows linearly with energy, high-energy experiments can win through volume while low-energy experiments must win through purity and threshold — the two design philosophies diverge from this point.

### 核心心智模型 2：質量—混合—振盪三角 Mass, mixing and oscillation

味態是質量態的疊加，Pontecorvo (1957) 與 Maki (1962) 等人的思想發展為 PMNS 矩陣：

A flavour state is a superposition of mass states; the ideas of Pontecorvo (1957), Maki (1962) and others developed into the PMNS matrix:

$$|\nu_\alpha\rangle=\sum_{j=1}^{3}U_{\alpha j}|\nu_j\rangle,\qquad \alpha=e,\mu,\tau$$

三個混合角 $\theta_{12},\theta_{23},\theta_{13}$、一個 Dirac CP 相位 $\delta$，以及若為 Majorana 粒子時的兩個 Majorana 相位，構成完整參數集。與夸克 CKM 小角度不同，中微子混合角大：$\theta_{12}\approx33.4^\circ$、$\theta_{23}\approx42^\circ$–$49^\circ$、$\theta_{13}\approx8.6^\circ$。大混合本身是味理論必須解釋的圖案。

Three mixing angles $\theta_{12},\theta_{23},\theta_{13}$, one Dirac CP phase $\delta$, and, if neutrinos are Majorana particles, two Majorana phases make up the complete parameter set. Unlike the small angles of quark CKM mixing, the neutrino mixing angles are large: $\theta_{12}\approx33.4^\circ$, $\theta_{23}\approx42^\circ$–$49^\circ$ and $\theta_{13}\approx8.6^\circ$. The large mixing itself is a pattern that flavour theory must explain.

### 核心心智模型 3：振盪波長決定基線 Oscillation wavelength sets baselines

兩味近似下存活機率為：

In the two-flavour approximation, the survival probability is:

$$P(\nu_\alpha\to\nu_\alpha)=1-\sin^22\theta\,\sin^2\left(\frac{\Delta m^2L}{4E}\right)$$

相位約 $1.27\,\Delta m^2[{\rm eV^2}]L[{\rm km}]/E[{\rm GeV}]$。太陽尺度 $\Delta m_{21}^2\sim7.5\times10^{-5}\ {\rm eV^2}$ 需百公里級 MeV 基線，大氣尺度 $\Delta m_{31}^2\sim2.5\times10^{-3}\ {\rm eV^2}$ 需千公里級 GeV 基線，反應爐測 $\theta_{13}$ 用約 $1$–$2$ km。實驗設計先算 $L/E$，再談探測器。

The phase is about $1.27\,\Delta m^2[{\rm eV^2}]L[{\rm km}]/E[{\rm GeV}]$. The solar scale $\Delta m_{21}^2\sim7.5\times10^{-5}\ {\rm eV^2}$ requires a hundred-kilometre-scale baseline at MeV energies, the atmospheric scale $\Delta m_{31}^2\sim2.5\times10^{-3}\ {\rm eV^2}$ requires a thousand-kilometre-scale baseline at GeV energies, and reactor measurements of $\theta_{13}$ use about $1$–$2$ km. In experimental design, calculate $L/E$ first, and only then discuss the detector.

### 核心心智模型 4：蹺蹺板階梯 The see-saw ladder

Type-I see-saw 由 Minkowski (1977)、Yanagida (1979)、Gell-Mann (1979) 等人提出：加入重右手中微子，輕質量被重尺度壓低。

The Type-I see-saw was proposed by Minkowski (1977), Yanagida (1979), Gell-Mann (1979) and others: adding heavy right-handed neutrinos suppresses the light mass by the heavy scale.

$$m_\nu\approx\frac{m_D^2}{M_R}$$

若 $m_D\sim100$ GeV、$M_R\sim10^{15}$ GeV，則 $m_\nu\sim10^{-2}$ eV，接近觀測尺度。中文要點：中微子輕不是因為 Yukawa 必須極小，而是因為分母有大統一尺度；輕與重在同一公式中互相解釋。Type-II、III、逆 see-saw 與線性 see-saw 則把重部門放在不同表示中，預言不同的對撞機與味破壞信號。

If $m_D\sim100$ GeV and $M_R\sim10^{15}$ GeV, then $m_\nu\sim10^{-2}$ eV, close to the observed scale. The key point is this: neutrinos are light not because the Yukawa coupling must be extremely small, but because the denominator contains a grand-unification scale; light and heavy explain each other within the same formula. Type-II, Type-III, inverse see-saw and linear see-saw instead place the heavy sector in different representations, predicting different collider and flavour-violation signals.

### 核心心智模型 5：Majorana 身份問題 Dirac or Majorana

若中微子是自身反粒子，Majorana (1937) 的圖像成立，輕子數被破壞兩單位，無中微子雙 $\beta$ 衰變成為關鍵檢驗：

If the neutrino is its own antiparticle, the picture of Majorana (1937) holds, lepton number is violated by two units, and neutrinoless double $\beta$ decay becomes the key test:

$$(A,Z)\to(A,Z+2)+2e^-,\qquad [T_{1/2}^{0\nu}]^{-1}=G^{0\nu}|M^{0\nu}|^2\frac{|m_{\beta\beta}|^2}{m_e^2}$$

有效質量 $m_{\beta\beta}=|\sum_jU_{ej}^2m_j|$ 含 Majorana 相位干涉。現有限制依核矩陣元約在 $36$–$165$ meV 區間討論。觀測到 $0\nu\beta\beta$ 將同時證明輕子數破壞與 Majorana 性質；未觀測則可能只是質量太小或相位相消。

The effective mass $m_{\beta\beta}=|\sum_jU_{ej}^2m_j|$ contains interference from the Majorana phases. Current limits are discussed in the range of about $36$–$165$ meV depending on the nuclear matrix elements. Observing $0\nu\beta\beta$ would simultaneously prove lepton-number violation and the Majorana nature of neutrinos; not observing it may simply mean the mass is too small or the phases cancel.

```mermaid
flowchart LR
    A[產生 Production] --> B[味態 Flavour state]
    B --> C[質量態傳播 Propagation]
    C --> D[相位差 Phase difference]
    D --> E[物質效應 Matter effect]
    E --> F[探測 Detection]
    F --> G[味投影 Flavour projection]
    G --> H[振盪機率 Probability]
```

---

## 根本分歧

### 根本分歧 1：質量排序 Normal versus inverted ordering

正常排序 $m_1<m_2<m_3$，反轉排序 $m_3<m_1<m_2$。振盪主要測量質量平方差，對最輕質量與排序符號的敏感度來自物質效應與三味干涉。長基線加速器、大氣中微子與中程反應爐實驗以不同系統誤差逼近此問題。

In the normal ordering $m_1<m_2<m_3$, and in the inverted ordering $m_3<m_1<m_2$. Oscillations mainly measure mass-squared differences; sensitivity to the lightest mass and to the sign of the ordering comes from matter effects and three-flavour interference. Long-baseline accelerator, atmospheric-neutrino and medium-baseline reactor experiments approach this question with different systematic errors.

排序影響 $0\nu\beta\beta$ 的最低預期：反轉排序給 $m_{\beta\beta}$ 約大於 $18$ meV 的下限，正常排序可因相位相消而遠小於此。宇宙學 $\sum m_\nu<0.12$ eV 的限制亦對反轉排序最低總質量約 $0.1$ eV 形成壓力。排序不是標籤之爭，而是決定下一代實驗靈敏度目標的物理量。

The ordering affects the minimum expectation for $0\nu\beta\beta$: the inverted ordering gives a lower bound of roughly more than $18$ meV for $m_{\beta\beta}$, whereas in the normal ordering phase cancellation can make it far smaller than this. The cosmological limit $\sum m_\nu<0.12$ eV also puts pressure on the inverted ordering's minimum total mass of about $0.1$ eV. The ordering is not a dispute over labels, but a physical quantity that determines the sensitivity targets of next-generation experiments.

### 根本分歧 2：Dirac 還是 Majorana 本質 Nature of neutrino mass

Dirac 圖像保留輕子數，需要極小 Yukawa $y_\nu\sim10^{-12}$；Majorana 圖像破壞輕子數，自然連接 see-saw 與輕子生成。兩者在相對論振盪中幾乎不可區分，差異只在輕子數破壞過程、$0\nu\beta\beta$ 與某些稀有衰變中顯現。

The Dirac picture conserves lepton number and requires a tiny Yukawa coupling $y_\nu\sim10^{-12}$; the Majorana picture violates lepton number and connects naturally to the see-saw mechanism and leptogenesis. The two are almost indistinguishable in relativistic oscillations, and the difference shows up only in lepton-number-violating processes, $0\nu\beta\beta$ and certain rare decays.

這是少數「哲學問題可由實驗裁決」的例子：粒子是否等於自身反粒子，答案藏在核衰變半衰期是否有限。核矩陣元不確定度使解釋需要多同位素交叉驗證，避免把核理論誤差誤讀為粒子物理。

This is one of the few examples of a "philosophical question that experiment can decide": whether the particle equals its own antiparticle, the answer is hidden in whether the nuclear-decay half-life is finite. Uncertainties in nuclear matrix elements mean the interpretation needs cross-checks across multiple isotopes, to avoid misreading nuclear-theory errors as particle physics.

### 根本分歧 3：惰性中微子是真實粒子還是假象 Sterile neutrinos

LSND 與 MiniBooNE 的 $\nu_e$ 出現過剩、鎵異常與反應爐反中微子約百分之幾虧缺，曾指向 $\Delta m^2\sim1\ {\rm eV^2}$ 的惰性中微子。原文記錄 MiniBooNE 過剩達高顯著度、反應爐異常經通量重算後減弱至約 $3$–$4\%$、BEST 鎵結果維持虧缺。

The $\nu_e$ appearance excesses at LSND and MiniBooNE, the gallium anomaly and the percent-level deficit of reactor antineutrinos once pointed to a sterile neutrino with $\Delta m^2\sim1\ {\rm eV^2}$. The original text records that the MiniBooNE excess reaches high significance, that the reactor anomaly weakened to about $3$–$4\%$ after the flux was recalculated, and that the BEST gallium result maintains the deficit.

但 MicroBooNE 未見相應 $\nu_e$ 過剩，宇宙學 $N_{\rm eff}=2.99\pm0.17$ 與標準 $3.046$ 一致，排除完全熱化的第四種。可能出路包括實驗系統誤差、非標準宇宙學、自相互作用惰性中微子，或異常本身來自不同原因。分歧的核心是短基線數據內部不一致，而非單一實驗對理論。

But MicroBooNE sees no corresponding $\nu_e$ excess, and the cosmological $N_{\rm eff}=2.99\pm0.17$ is consistent with the standard $3.046$, excluding a fully thermalised fourth species. Possible ways out include experimental systematic errors, non-standard cosmology, self-interacting sterile neutrinos, or the anomalies arising from different causes. The core of the disagreement is the internal inconsistency of the short-baseline data, not a single experiment versus theory.

| 分歧 Disagreement | 支持證據 For | 反對或限制 Against |
|---|---|---|
| 反轉排序 Inverted | 部分全球擬合偏好 | 宇宙學總質量壓力 |
| Majorana | see-saw 自然性 | $0\nu\beta\beta$ 未觀測 |
| 惰性中微子 Sterile | LSND、MiniBooNE、鎵異常 | MicroBooNE、$N_{\rm eff}$、消失道限制 |

```mermaid
graph TD
    A[根本分歧 Disagreements] --> B[質量排序 Ordering]
    A --> C[Dirac 對 Majorana]
    A --> D[惰性中微子 Sterile]
    B --> B1[長基線物質效應]
    B --> B2[反應爐譜形]
    C --> C1[零中微子雙貝塔]
    D --> D1[短基線異常]
    D --> D2[宇宙學 Neff]
```

---

## 深度理解：10 問

1. 為何標準模型中微子只有左手態？宇稱破壞與手徵投影如何進入拉格朗日量？
   Why do Standard Model neutrinos have only left-handed states? How do parity violation and the chiral projection enter the Lagrangian?
2. 為何標準模型中微子無質量？Dirac 與 Majorana 質量項各缺甚麼成分？
   Why are Standard Model neutrinos massless? What ingredient is missing from each of the Dirac and Majorana mass terms?
3. 中微子混合角為何遠大於夸克混合角？味對稱與無政府圖像如何分辨？
   Why are the neutrino mixing angles far larger than the quark mixing angles? How can flavour-symmetry and anarchy pictures be distinguished?
4. 如何由味態疊加推導真空振盪機率與 $1.27$ 相位因子？
   How is the vacuum oscillation probability, and the $1.27$ phase factor, derived from the superposition of flavour states?
5. MSW 效應如何修改太陽與地球物質中的振盪？共振條件是甚麼？
   How does the MSW effect modify oscillations in solar and terrestrial matter? What is the resonance condition?
6. SNO 如何以 CC、NC、ES 三通道解決太陽中微子問題？
   How did SNO use the CC, NC and ES channels to solve the solar neutrino problem?
7. 大氣中微子異常的上下不對稱與 $L/E$ 依賴如何證明振盪？
   How do the up-down asymmetry and the $L/E$ dependence of the atmospheric neutrino anomaly prove oscillations?
8. 大亞灣如何測量 $\theta_{13}$？為何此發現開啟 CP 破壞搜尋？
   How did Daya Bay measure $\theta_{13}$? Why did this discovery open up the search for CP violation?
9. $0\nu\beta\beta$ 半衰期公式中相空間、核矩陣元與 $m_{\beta\beta}$ 各扮演甚麼角色？
   In the $0\nu\beta\beta$ half-life formula, what roles do the phase space, the nuclear matrix element and $m_{\beta\beta}$ each play?
10. 宇宙學如何以 $N_{\rm eff}$、自由流與總質量限制中微子？與 KATRIN 有何不同？
   How does cosmology constrain neutrinos through $N_{\rm eff}$, free streaming and the total mass? How does this differ from KATRIN?

---

## Deep Dive 1：發現與探測 Discovery and detection

故事始於 $\beta$ 衰變連續譜。Pauli (1930) 提出中性弱作用粒子保存能量與角動量，Fermi (1934) 建立四費米子理論。Reines (1956) 與 Cowan (1956) 以反應爐反中微子的逆 $\beta$ 衰變 $\bar\nu_e+p\to e^++n$ 首次探測，正電子湮滅與中子俘獲的延遲符合成為簽名。

The story begins with the continuous $\beta$-decay spectrum. Pauli (1930) proposed a neutral, weakly interacting particle to conserve energy and angular momentum, and Fermi (1934) built the four-fermion theory. Reines (1956) and Cowan (1956) first detected reactor antineutrinos through inverse $\beta$ decay, $\bar\nu_e+p\to e^++n$, with the delayed coincidence between positron annihilation and neutron capture as the signature.

探測技術依能量與通道分工：水切倫科夫探測器如 Super-Kamiokande 擅長方向重建與 $\nu_e/\nu_\mu$ 分類；液體閃爍體擅長低閾值與反應爐反中微子；液氬時間投影室提供精細徑跡與 $\nu_e$ 鑑別；冰與水中的切倫科夫陣列如 IceCube 把探測器擴展到立方公里，開啟高能中微子天文學。

Detection technologies divide the work by energy and channel: water Cherenkov detectors such as Super-Kamiokande excel at direction reconstruction and $\nu_e/\nu_\mu$ classification; liquid scintillator excels at low thresholds and reactor antineutrinos; liquid-argon time projection chambers provide fine-grained tracks and $\nu_e$ identification; and Cherenkov arrays in ice and water such as IceCube extend the detector to a cubic kilometre, opening up high-energy neutrino astronomy.

歷史節點包括 Lederman (1962) 等人發現 $\nu_\mu$、Davis (1968) 太陽中微子虧缺、SN1987A 中微子爆發、Fukuda (1998) 大氣振盪、Ahmad (2002) SNO 太陽味轉換、An (2012) 大亞灣 $\theta_{13}$。每一節點都不是孤立發現，而是基線、靶材與本底控制同時成熟的結果。

Historical milestones include the discovery of $\nu_\mu$ by Lederman (1962) and collaborators, the solar-neutrino deficit of Davis (1968), the SN1987A neutrino burst, atmospheric oscillations by Fukuda (1998), solar flavour conversion by Ahmad (2002) with SNO, and Daya Bay's $\theta_{13}$ result by An (2012). Each milestone was not an isolated discovery, but the result of baselines, target materials and background control maturing at the same time.

```mermaid
timeline
    title 中微子發現史 Discovery timeline
    1930 Pauli 假說 : 保存能量動量
    1956 Reines 與 Cowan : 首次探測
    1962 Lederman 等人 : 緲中微子
    1998 Super-Kamiokande : 大氣振盪
    2002 SNO : 太陽味轉換
    2012 Daya Bay : theta13 非零
```

## Deep Dive 2：質量與 see-saw Mass and see-saw

標準模型只有左手中微子雙重態，無右手單態可寫 Dirac 質量；Majorana 質量又破壞輕子數。因此非零質量是超越標準模型的最乾淨證據之一。電弱對稱破缺後帶電費米子質量 $m_f=y_fv/\sqrt2$，$v=246$ GeV；若中微子走 Dirac 路線，$y_\nu$ 需比電子 Yukawa 再小約六個量級。

The Standard Model has only left-handed neutrino doublets and no right-handed singlets with which to write a Dirac mass; a Majorana mass would in turn violate lepton number. Non-zero mass is therefore one of the cleanest pieces of evidence for physics beyond the Standard Model. After electroweak symmetry breaking, charged-fermion masses are $m_f=y_fv/\sqrt2$ with $v=246$ GeV; if neutrinos take the Dirac route, $y_\nu$ must be about six orders of magnitude smaller again than the electron Yukawa coupling.

Type-I see-saw 的質量矩陣在 $(\nu_L,\nu_R^c)$ 基底為 $\begin{pmatrix}0&m_D\\m_D&M_R\end{pmatrix}$，本徵值約 $M_R$ 與 $-m_D^2/M_R$。重態若在 TeV 尺度且混合夠大，可在對撞機產生並給出同號雙輕子等輕子數破壞信號；若在 $10^{15}$ GeV，則只能以低能效應間接推斷。

The Type-I see-saw mass matrix in the $(\nu_L,\nu_R^c)$ basis is $\begin{pmatrix}0&m_D\\m_D&M_R\end{pmatrix}$, with eigenvalues of about $M_R$ and $-m_D^2/M_R$. If the heavy state lies at the TeV scale with sufficiently large mixing, it can be produced at colliders and give lepton-number-violating signals such as same-sign dileptons; if it lies at $10^{15}$ GeV, it can only be inferred indirectly through low-energy effects.

輕子生成把 see-saw 與宇宙重子不對稱相連：重中微子 CP 破壞衰變產生輕子不對稱，sphaleron 再部分轉為重子不對稱。此圖像優美但參數難以直接測量，是理論動機而非已證事實。現象學上要分清「可解釋」與「已證明」。

Leptogenesis connects the see-saw mechanism with the cosmic baryon asymmetry: CP-violating decays of heavy neutrinos generate a lepton asymmetry, and sphalerons then convert part of it into a baryon asymmetry. The picture is elegant but its parameters are hard to measure directly; it is a theoretical motivation rather than an established fact. In phenomenology, "can explain" and "has been proved" must be kept apart.

## Deep Dive 3：三味振盪與物質效應 Three-flavour oscillations

完整機率含 CP 奇項：

The complete probability contains a CP-odd term:

$$P(\nu_\alpha\to\nu_\beta)=\delta_{\alpha\beta}-4\sum_{i>j}{\rm Re}(U_{\alpha i}U_{\beta i}^*U_{\alpha j}^*U_{\beta j})\sin^2\frac{\Delta m_{ij}^2L}{4E}+2\sum_{i>j}{\rm Im}(\cdots)\sin\frac{\Delta m_{ij}^2L}{2E}$$

虛部項在中微子與反中微子間變號，是 $\delta$ CP 破壞的來源；但物質效應也會造成中微子—反中微子不對稱，長基線實驗必須同時擬合排序、$\theta_{23}$ 象限與 $\delta$。

The imaginary-part term changes sign between neutrinos and antineutrinos and is the source of $\delta$ CP violation; but matter effects also produce a neutrino-antineutrino asymmetry, so long-baseline experiments must fit the ordering, the $\theta_{23}$ octant and $\delta$ simultaneously.

物質中 $\nu_e$ 感受帶電流勢 $V_{CC}=\sqrt2G_Fn_e$，Wolfenstein (1978)、Mikheyev (1985) 與 Smirnov (1985) 的 MSW 效應使有效混合角在共振密度達最大值。太陽高能 $^8$B 中微子在太陽內絕熱轉換，低能 pp 中微子近真空振盪，能量依賴的存活機率正是 MSW 的指紋。

In matter, $\nu_e$ feels the charged-current potential $V_{CC}=\sqrt2G_Fn_e$, and the MSW effect of Wolfenstein (1978), Mikheyev (1985) and Smirnov (1985) makes the effective mixing angle maximal at the resonance density. High-energy solar $^8$B neutrinos convert adiabatically inside the Sun, while low-energy pp neutrinos undergo near-vacuum oscillations; the energy-dependent survival probability is precisely the fingerprint of the MSW effect.

$\nu_\mu\to\nu_e$ 出現道同時含大氣主項、太陽干涉項與物質修正，是 DUNE 與 Hyper-Kamiokande 測量 CP 與排序的主戰場。設計基線與能量，就是在相位圖上選取簡併最弱的位置。

The $\nu_\mu\to\nu_e$ appearance channel contains at once the leading atmospheric term, the solar interference term and matter corrections, and is the main battleground on which DUNE and Hyper-Kamiokande measure CP violation and the ordering. Designing the baseline and energy means choosing the position on the phase diagram where the degeneracies are weakest.

```mermaid
flowchart TD
    A[真空振盪 Vacuum] --> B[加入電子密度 Matter]
    B --> C{達到共振 Resonance?}
    C -->|是 Yes| D[有效混合最大]
    C -->|否 No| E[近真空行為]
    D --> F[絕熱味轉換 Adiabatic conversion]
    E --> G[太陽低能中微子]
    F --> H[太陽高能中微子]
```

## Deep Dive 4：反應爐與加速器實驗 Reactor and accelerator experiments

反應爐以裂變產物 $\beta$ 衰變產生 $\bar\nu_e$，以逆 $\beta$ 衰變探測，近遠探測器抵消通量不確定度。大亞灣測得 $\sin^22\theta_{13}\approx0.092$，建立 $\theta_{13}\ne0$；RENO 與 Double Chooz 獨立確認。$\theta_{13}$ 非零使 $\nu_\mu\to\nu_e$ 出現機率夠大，CP 搜尋成為現實。

Reactors produce $\bar\nu_e$ through the $\beta$ decays of fission products and detect them through inverse $\beta$ decay, with near and far detectors cancelling the flux uncertainty. Daya Bay measured $\sin^22\theta_{13}\approx0.092$, establishing $\theta_{13}\ne0$; RENO and Double Chooz confirmed it independently. Non-zero $\theta_{13}$ makes the $\nu_\mu\to\nu_e$ appearance probability large enough for CP searches to become realistic.

加速器長基線實驗以離軸束流窄化能譜，近探測器約束通量與截面，遠探測器測量出現與消失。T2K、NOvA 已給出 $\delta$ 與排序的初步偏好，DUNE 以 $1300$ km 基線與液氬探測器強化物質效應，Hyper-Kamiokande 以巨大水切倫科夫體積累積統計。

Accelerator long-baseline experiments narrow the energy spectrum with off-axis beams; near detectors constrain the flux and cross sections, and far detectors measure appearance and disappearance. T2K and NOvA have already given preliminary preferences for $\delta$ and the ordering; DUNE strengthens the matter effect with a $1300$ km baseline and a liquid-argon detector, and Hyper-Kamiokande accumulates statistics with an enormous water Cherenkov volume.

截面不確定度是長基線精度的隱形主角：核效應、共振產生與末態相互作用會扭曲重建能量。近探測器、不同靶核與電子散射數據共同約束模型；中微子振盪物理因此與核物理緊密相連。

Cross-section uncertainty is the hidden protagonist of long-baseline precision: nuclear effects, resonance production and final-state interactions distort the reconstructed energy. Near detectors, different target nuclei and electron-scattering data jointly constrain the models; neutrino oscillation physics is therefore tightly connected with nuclear physics.

| 實驗類型 Type | 主要參數 Parameters | 關鍵系統誤差 Systematics |
|---|---|---|
| 反應爐 Reactor | $\theta_{13}$、排序譜形 | 通量、能標 |
| 長基線 Accelerator | $\delta$、排序、$\theta_{23}$ | 截面、通量 |
| 大氣 Atmospheric | $\theta_{23}$、$\Delta m_{31}^2$ | 大氣通量、截面 |
| 太陽 Solar | $\theta_{12}$、$\Delta m_{21}^2$ | 太陽模型、MSW |

## Deep Dive 5：未解問題與未來 Open questions and future

未解清單包括質量排序、$\theta_{23}$ 象限、$\delta$ CP 相位、絕對質量尺度、Dirac 或 Majorana、惰性中微子、以及中微子在宇宙學中的總質量。KATRIN 以氚 $\beta$ 衰變端點測量運動學質量，限制在亞 eV；宇宙學給 $\sum m_\nu<0.12$ eV；$0\nu\beta\beta$ 測量 $m_{\beta\beta}$。三者測量不同組合，合併時不可混為一談。

The list of open questions includes the mass ordering, the $\theta_{23}$ octant, the $\delta$ CP phase, the absolute mass scale, Dirac or Majorana nature, sterile neutrinos, and the total neutrino mass in cosmology. KATRIN measures the kinematic mass from the tritium $\beta$-decay endpoint, with limits in the sub-eV range; cosmology gives $\sum m_\nu<0.12$ eV; and $0\nu\beta\beta$ measures $m_{\beta\beta}$. The three measure different combinations and must not be conflated when combined.

超新星中微子是下一前沿：銀河系超新星爆發將在數秒內給出上萬事例，編碼核心坍縮、味轉換與可能的非標準相互作用。瀰散超新星中微子背景、地球中微子與太陽 CNO 中微子，則把中微子變成恆星與地球內部的探針。

Supernova neutrinos are the next frontier: a Galactic supernova explosion will deliver tens of thousands of events within a few seconds, encoding core collapse, flavour conversion and possible non-standard interactions. The diffuse supernova neutrino background, geoneutrinos and solar CNO neutrinos in turn turn neutrinos into probes of the interiors of stars and of Earth.

未來十年是精度與發現並行的十年：DUNE、Hyper-Kamiokande、JUNO、下一代 $0\nu\beta\beta$ 與宇宙學巡天將互相校驗。若結果互相矛盾，矛盾本身可能指向非標準相互作用或新粒子；中微子物理的歷史正是異常推動理論重寫的歷史。

The coming decade is one in which precision and discovery proceed in parallel: DUNE, Hyper-Kamiokande, JUNO, next-generation $0\nu\beta\beta$ experiments and cosmological surveys will cross-check one another. If the results contradict one another, the contradiction itself may point to non-standard interactions or new particles; the history of neutrino physics is precisely a history of anomalies driving theory to be rewritten.

```mermaid
graph LR
    A[未來問題 Future] --> B[排序與 CP]
    A --> C[絕對質量]
    A --> D[Majorana 性質]
    A --> E[惰性中微子]
    B --> F[DUNE 與 Hyper-K]
    C --> G[KATRIN 與宇宙學]
    D --> H[零中微子雙貝塔]
    E --> I[短基線實驗]
```

---

## 詳解 1：左手耦合

弱帶電流只耦合左手手徵態，投影算符 $P_L=(1-\gamma^5)/2$。Wu (1957) 的宇稱破壞實驗與 Lee (1956)、Yang (1956) 的理論指出弱作用最大破壞宇稱。無質量極限下手徵等於螺旋度，中微子左螺旋、反中微子右螺旋；質量非零時翻轉機率約 $(m_\nu/2E)^2$，可忽略。

The weak charged current couples only to left-handed chiral states, with projection operator $P_L=(1-\gamma^5)/2$. The parity-violation experiment of Wu (1957) and the theory of Lee (1956) and Yang (1956) showed that the weak interaction violates parity maximally. In the massless limit chirality equals helicity: neutrinos are left-helical and antineutrinos right-helical; when the mass is non-zero, the flip probability is about $(m_\nu/2E)^2$ and can be neglected.

## 詳解 2：標準模型無質量

Dirac 項 $m_D\bar\nu_L\nu_R$ 需要不存在的 $\nu_R$；Majorana 項 $\nu_L^TC^{-1}\nu_L$ 破壞輕子數兩單位，標準模型偶然對稱性不允許。希格斯 Yukawa 因此無從寫起。振盪證明質量後，必須擴充場內容或引入高維算符，如 Weinberg 算符。

The Dirac term $m_D\bar\nu_L\nu_R$ requires a $\nu_R$ that does not exist; the Majorana term $\nu_L^TC^{-1}\nu_L$ violates lepton number by two units, which the accidental symmetries of the Standard Model do not allow. There is therefore no way to write a Higgs Yukawa coupling. Once oscillations proved the mass non-zero, the field content had to be extended or higher-dimensional operators introduced, such as the Weinberg operator.

## 詳解 3：大混合角

CKM 角約 $13^\circ,2.4^\circ,0.2^\circ$，PMNS 角約 $33^\circ,45^\circ,8.6^\circ$。解釋包括夸克—輕子互補、$A_4$ 等味對稱、紋理零點、模形式與無政府隨機混合。$\theta_{13}$ 非零且 $\theta_{23}$ 未必精確最大，已排除最簡單的雙最大混合圖像。

The CKM angles are about $13^\circ,2.4^\circ,0.2^\circ$, while the PMNS angles are about $33^\circ,45^\circ,8.6^\circ$. Explanations include quark-lepton complementarity, flavour symmetries such as $A_4$, texture zeros, modular forms and anarchical random mixing. Non-zero $\theta_{13}$, together with $\theta_{23}$ not necessarily being exactly maximal, has already excluded the simplest bi-maximal mixing picture.

## 詳解 4：真空振盪推導

味態以 $U$ 展開為質量態，各質量態以 $E_j\simeq E+m_j^2/2E$ 傳播，相位差 $\Delta m^2L/4E$ 決定干涉。兩味存活機率 $1-\sin^22\theta\sin^2(\Delta m^2L/4E)$；振幅由混合角、頻率由 $\Delta m^2/E$ 決定。無質量差或無混合，皆無振盪。

A flavour state is expanded through $U$ into mass states; each mass state propagates with $E_j\simeq E+m_j^2/2E$, and the phase difference $\Delta m^2L/4E$ determines the interference. The two-flavour survival probability is $1-\sin^22\theta\sin^2(\Delta m^2L/4E)$; the amplitude is set by the mixing angle and the frequency by $\Delta m^2/E$. With no mass difference or no mixing, there are no oscillations.

## 詳解 5：MSW 效應

物質勢只作用於 $\nu_e$，有效混合 $\sin^22\theta_m=\sin^22\theta/[(\cos2\theta-A)^2+\sin^22\theta]$，其中 $A=2\sqrt2G_Fn_eE/\Delta m^2$。$A=\cos2\theta$ 時共振，$\theta_m=45^\circ$。太陽密度緩變使轉換絕熱，高能太陽中微子存活率約 $1/3$。

The matter potential acts only on $\nu_e$; the effective mixing is $\sin^22\theta_m=\sin^22\theta/[(\cos2\theta-A)^2+\sin^22\theta]$, where $A=2\sqrt2G_Fn_eE/\Delta m^2$. Resonance occurs when $A=\cos2\theta$, giving $\theta_m=45^\circ$. The slowly varying solar density makes the conversion adiabatic, and the survival rate of high-energy solar neutrinos is about $1/3$.

## 詳解 6：SNO 解決太陽問題

SNO 以重水三通道分開味：CC 只測 $\nu_e$，NC 測全部活性味，ES 對 $\nu_e$ 更敏感。結果 $\Phi_{CC}\approx1.76\times10^6$、$\Phi_{NC}\approx5.09\times10^6\ {\rm cm^{-2}s^{-1}}$，總通量符合太陽模型，電子味只佔約 $35\%$。結論是太陽模型正確、中微子在途中轉味。

SNO separated flavours with three channels in heavy water: CC measures only $\nu_e$, NC measures all active flavours, and ES is more sensitive to $\nu_e$. The results were $\Phi_{CC}\approx1.76\times10^6$ and $\Phi_{NC}\approx5.09\times10^6\ {\rm cm^{-2}s^{-1}}$; the total flux agrees with the solar model, while the electron flavour accounts for only about $35\%$. The conclusion is that the solar model is correct and the neutrinos change flavour en route.

## 詳解 7：大氣異常

大氣 $\nu_\mu/\nu_e$ 初始比約 2。Super-Kamiokande 發現上行 $\mu$ 樣事例虧缺、上下不對稱約 $-0.32$ 至 $-0.65$，且虧缺隨 $L/E$ 變化，符合 $\nu_\mu\to\nu_\tau$ 振盪，$\Delta m^2\sim2.5\times10^{-3}\ {\rm eV^2}$、混合近最大。OPERA 後來直接見到 $\nu_\tau$ 出現。

The initial atmospheric $\nu_\mu/\nu_e$ ratio is about 2. Super-Kamiokande found a deficit of upward-going $\mu$-like events, an up-down asymmetry of about $-0.32$ to $-0.65$, and a deficit that varies with $L/E$, consistent with $\nu_\mu\to\nu_\tau$ oscillations with $\Delta m^2\sim2.5\times10^{-3}\ {\rm eV^2}$ and near-maximal mixing. OPERA later directly observed $\nu_\tau$ appearance.

## 詳解 8：大亞灣 $\theta_{13}$

大亞灣近遠探測器比較反應爐 $\bar\nu_e$ 存活率，在 $L\sim1.6$ km 測得 $\sin^22\theta_{13}\approx0.092$，以超過 $5\sigma$ 建立非零。$\theta_{13}$ 是 $\nu_\mu\to\nu_e$ 出現與 CP 干涉項的門檻參數；若為零，長基線 CP 測量將不可能。

Daya Bay's near and far detectors compared the survival rate of reactor $\bar\nu_e$ and, at $L\sim1.6$ km, measured $\sin^22\theta_{13}\approx0.092$, establishing it as non-zero at more than $5\sigma$. $\theta_{13}$ is the threshold parameter for $\nu_\mu\to\nu_e$ appearance and the CP interference term; if it were zero, long-baseline CP measurement would be impossible.

## 詳解 9：$0\nu\beta\beta$ 公式

半衰期倒數由相空間 $G^{0\nu}$、核矩陣元 $|M^{0\nu}|^2$ 與 $|m_{\beta\beta}|^2/m_e^2$ 相乘。$G$ 可精確計算，$M$ 有倍數級理論不確定度，$m_{\beta\beta}$ 含質量、混合與 Majorana 相位。多同位素一致信號才能把核不確定度與粒子物理分開。

The inverse half-life is the product of the phase space $G^{0\nu}$, the nuclear matrix element $|M^{0\nu}|^2$ and $|m_{\beta\beta}|^2/m_e^2$. $G$ can be calculated precisely, $M$ carries a factor-level theoretical uncertainty, and $m_{\beta\beta}$ contains the masses, the mixing and the Majorana phases. Only a consistent signal across multiple isotopes can separate the nuclear uncertainty from the particle physics.

## 詳解 10：宇宙學限制

中微子在 MeV 退耦，$N_{\rm eff}=3.046$；Planck 測量與此一致。質量使中微子晚期非相對論，自由流抑制小尺度功率，$\Omega_\nu h^2=\sum m_\nu/93.14\ {\rm eV}$。Planck 加 BAO 給 $\sum m_\nu<0.12$ eV。KATRIN 測端點運動學，宇宙學測總質量與增長，兩者互補。

Neutrinos decouple at MeV temperatures, with $N_{\rm eff}=3.046$; Planck measurements are consistent with this. Mass makes neutrinos non-relativistic at late times, and free streaming suppresses small-scale power, with $\Omega_\nu h^2=\sum m_\nu/93.14\ {\rm eV}$. Planck plus BAO gives $\sum m_\nu<0.12$ eV. KATRIN measures endpoint kinematics while cosmology measures the total mass and growth; the two are complementary.

---

## 總結與自學路線 Summary and study route

中微子物理的五個心智模型可壓縮為一句話：味在產生與探測時定義，質量在傳播時說話，物質改寫相位，see-saw 解釋輕，$0\nu\beta\beta$ 裁決身份。Flavour is measured, mass propagates, matter refracts.

The five mental models of neutrino physics can be compressed into one sentence: flavour is defined at production and detection, mass speaks during propagation, matter rewrites the phase, the see-saw explains lightness, and $0\nu\beta\beta$ decides the identity. Flavour is measured, mass propagates, matter refracts.

建議閱讀 Particle Data Group (2024) 中微子評論、Bahcall (1969) 的太陽中微子工作、Wolfenstein (1978) 與 Mikheyev (1985) 的物質效應、Ahmad (2002) 的 SNO 結果、An (2012) 的大亞灣發現。練習：計算不同實驗的 $L/E$ 相位、畫 MSW 共振密度隨能量變化、比較正常與反轉排序的 $m_{\beta\beta}$ 區間、估計反應爐探測器事例率。

Recommended reading includes the Particle Data Group (2024) neutrino review, the solar-neutrino work of Bahcall (1969), the matter effects of Wolfenstein (1978) and Mikheyev (1985), the SNO result of Ahmad (2002) and the Daya Bay discovery of An (2012). Exercises: calculate the $L/E$ phase for different experiments, plot how the MSW resonance density varies with energy, compare the $m_{\beta\beta}$ ranges for the normal and inverted orderings, and estimate the event rate of a reactor detector.

保留原文事實時須注意全球擬合數值隨年份更新；教材應標明參數來源。真正的理解不是背誦最佳擬合點，而是知道每個參數由哪類實驗、以何種簡併方向測量。

When preserving the original facts, note that global-fit values are updated year by year; teaching material should state the source of its parameters. Real understanding is not memorising the best-fit point, but knowing which class of experiment measures each parameter, and along which degeneracy direction.

---

## 附錄 A：量級推算工作坊 Order-of-magnitude workshop

以下練習把 $L/E$、截面與事例率連成實驗設計的數字鏈。

The following exercises connect $L/E$, cross sections and event rates into the numerical chain of experimental design.

### A1 相位估算

相位 $\Delta=1.27\,\Delta m^2L/E$，單位取 eV$^2$、km、GeV。
大氣尺度 $\Delta m^2=2.5\times10^{-3}$ eV$^2$、$L=1000$ km、$E=1$ GeV，
得 $\Delta\approx3.2$，接近 $\pi$，振盪效應強。
反應爐 $E=4$ MeV、$L=1.6$ km 時，
以 GeV 換算 $E=0.004$ GeV，得 $\Delta\approx1.27$，
接近第一振盪極大附近，這正是大亞灣基線的設計邏輯。

The phase is $\Delta=1.27\,\Delta m^2L/E$, with units of eV$^2$, km and GeV. For the atmospheric scale $\Delta m^2=2.5\times10^{-3}$ eV$^2$, $L=1000$ km and $E=1$ GeV, one obtains $\Delta\approx3.2$, close to $\pi$, so the oscillation effect is strong. For a reactor with $E=4$ MeV and $L=1.6$ km, converting to $E=0.004$ GeV gives $\Delta\approx1.27$, near the first oscillation maximum; this is exactly the design logic of the Daya Bay baseline.

### A2 太陽中微子通量與事例

地球處太陽中微子總通量約 $6\times10^{10}\ {\rm cm^{-2}s^{-1}}$，
以 pp 中微子為主；$^8$B 通量約 $5\times10^6\ {\rm cm^{-2}s^{-1}}$。
截面雖小，通量巨大，千噸探測器仍可累積可觀事例。
本底放射性與宇宙線產物決定低能太陽中微子的實際閾值。

The total solar-neutrino flux at Earth is about $6\times10^{10}\ {\rm cm^{-2}s^{-1}}$, dominated by pp neutrinos; the $^8$B flux is about $5\times10^6\ {\rm cm^{-2}s^{-1}}$. Although the cross sections are small, the flux is enormous, so a kilotonne detector can still accumulate a substantial number of events. Background radioactivity and cosmic-ray products determine the practical threshold for low-energy solar neutrinos.

### A3 反應爐事例率

1 GW 熱功率反應爐每秒產生約 $10^{20}$ 個反中微子量級。
在公里距離，通量經 $1/(4\pi L^2)$ 稀釋，
噸級閃爍體每日可記錄數十至數百逆 $\beta$ 衰變事例，
依功率、距離與效率而定。近遠探測器比值抵消大部分通量不確定度，
是 $\theta_{13}$ 精密測量的關鍵設計。

A reactor with 1 GW of thermal power produces of the order of $10^{20}$ antineutrinos per second. At kilometre distances the flux is diluted by $1/(4\pi L^2)$, and a tonne-scale scintillator can record tens to hundreds of inverse $\beta$-decay events per day, depending on power, distance and efficiency. The near-to-far detector ratio cancels most of the flux uncertainty and is the key design feature of precision $\theta_{13}$ measurement.

### A4 MSW 共振密度

共振條件 $2\sqrt2G_Fn_eE=\Delta m^2\cos2\theta$。
對太陽尺度與 MeV 能量，共振電子密度落在太陽內部可達範圍；
能量越高，共振密度越低，轉換位置越靠外。
此能量依賴使 $^8$B 與 pp 中微子存活率不同，
成為 MSW 而非單純通量錯誤的證據。

The resonance condition is $2\sqrt2G_Fn_eE=\Delta m^2\cos2\theta$. For the solar scale and MeV energies, the resonant electron density lies within the range attainable inside the Sun; the higher the energy, the lower the resonance density and the further out the conversion takes place. This energy dependence makes the survival rates of $^8$B and pp neutrinos differ, and is evidence for the MSW effect rather than a simple flux error.

### A5 絕對質量組合比較

振盪給 $\sqrt{\Delta m_{21}^2}\approx8.6$ meV 與
$\sqrt{|\Delta m_{31}^2|}\approx50$ meV 兩個尺度。
正常排序最低總質量約 $60$ meV，反轉排序約 $100$ meV。
宇宙學上限 $120$ meV 因此已逼近反轉排序最低值；
KATRIN 端點測量與 $0\nu\beta\beta$ 的 $m_{\beta\beta}$ 則測量不同加權組合，
三者不可直接互換。

Oscillations give the two scales $\sqrt{\Delta m_{21}^2}\approx8.6$ meV and $\sqrt{|\Delta m_{31}^2|}\approx50$ meV. The minimum total mass is about $60$ meV in the normal ordering and about $100$ meV in the inverted ordering. The cosmological upper limit of $120$ meV therefore already approaches the inverted ordering's minimum value; KATRIN's endpoint measurement and the $m_{\beta\beta}$ of $0\nu\beta\beta$ in turn measure differently weighted combinations, and the three cannot be interchanged directly.

## 附錄 B：常見誤解與修正 Common pitfalls

- 誤解：中微子在途中「變成」另一粒子。修正：味態是質量態疊加，
  相位差改變投影機率，傳播的是質量本徵態。
  Misconception: a neutrino "turns into" another particle en route. Correction: a flavour state is a superposition of mass states, the phase difference changes the projection probability, and what propagates is the mass eigenstate.
- 誤解：振盪測量絕對質量。修正：振盪主要測量質量平方差，
  絕對尺度需端點、宇宙學或 $0\nu\beta\beta$。
  Misconception: oscillations measure the absolute mass. Correction: oscillations mainly measure mass-squared differences; the absolute scale requires endpoint, cosmological or $0\nu\beta\beta$ measurements.
- 誤解：太陽中微子虧缺表示太陽模型錯誤。修正：SNO 的 NC 通道證明
  總通量符合模型，虧缺來自味轉換。
  Misconception: the solar-neutrino deficit means the solar model is wrong. Correction: SNO's NC channel proved that the total flux agrees with the model and that the deficit comes from flavour conversion.
- 誤解：未見 $0\nu\beta\beta$ 證明 Dirac 本質。修正：半衰期可能太長，
  或 $m_{\beta\beta}$ 因相位相消而小。
  Misconception: not seeing $0\nu\beta\beta$ proves the Dirac nature. Correction: the half-life may be too long, or $m_{\beta\beta}$ may be small because of phase cancellation.
- 誤解：惰性中微子異常已被單一實驗定案。修正：出現與消失道、
  宇宙學限制之間存在張力，需短基線組合裁決。
  Misconception: the sterile-neutrino anomalies have been settled by a single experiment. Correction: there is tension between the appearance and disappearance channels and the cosmological limits, and a short-baseline combination is needed to decide.
- 誤解：CP 相位可由單一出現率讀出。修正：排序、$\theta_{23}$ 象限與
  物質效應簡併，必須中微子與反中微子聯合擬合。
  Misconception: the CP phase can be read off from a single appearance rate. Correction: the ordering, the $\theta_{23}$ octant and matter effects are degenerate, so neutrinos and antineutrinos must be fitted jointly.

## 附錄 C：自學檢查表 Study checklist

1. 能否由 $L/E$ 判斷實驗對哪個 $\Delta m^2$ 敏感？
   Can you judge from $L/E$ which $\Delta m^2$ an experiment is sensitive to?
2. 能否寫出 PMNS 參數並指出每個參數的主測實驗？
   Can you write out the PMNS parameters and identify the main experiment measuring each one?
3. 能否推導兩味振盪機率並推廣到三味 CP 奇項？
   Can you derive the two-flavour oscillation probability and generalise it to the three-flavour CP-odd term?
4. 能否解釋 MSW 共振與絕熱轉換的條件？
   Can you explain the conditions for MSW resonance and adiabatic conversion?
5. 能否以 SNO 三通道數字論證太陽味轉換？
   Can you use SNO's three-channel numbers to argue for solar flavour conversion?
6. 能否比較反應爐、加速器、大氣與太陽實驗的系統誤差？
   Can you compare the systematic errors of reactor, accelerator, atmospheric and solar experiments?
7. 能否區分 $\sum m_\nu$、$m_\beta$ 與 $m_{\beta\beta}$？
   Can you distinguish $\sum m_\nu$, $m_\beta$ and $m_{\beta\beta}$?
8. 能否說明惰性中微子證據與宇宙學限制的張力所在？
   Can you explain where the tension lies between the sterile-neutrino evidence and the cosmological limits?

完成以上八項後，再以全球擬合圖檢查參數相關性，
便能把振盪公式轉化為實驗設計與新物理判別能力。

After completing the eight items above, checking the parameter correlations against global-fit plots will turn the oscillation formulae into an ability for experimental design and for discriminating new physics.

## 附錄 D：原文重要內容恢復 — 參數、實驗與數字表 Restored reference tables

以下各節把原文（736 行）中被壓縮刪去、但對自學不可或缺的參數表、實驗清單與推導細節恢復回來，並以中英對照重新組織。凡原文有誤之處（截面平方標度、大氣振盪波長），一律以修正版為準並註明。

The following sections restore the parameter tables, experiment lists and derivation details that were compressed out of the original text (736 lines) but are indispensable for self-study, reorganised bilingually. Wherever the original was in error (the quadratic cross-section scaling, the atmospheric oscillation wavelength), the corrected version prevails and is noted as such.

### D1 PMNS 參數化與全球擬合值 PMNS parametrisation

PMNS 矩陣可寫成三個轉動與相位矩陣的乘積：$U_{\rm PMNS}=R_{23}(\theta_{23})\,U_{13}(\theta_{13},\delta)\,R_{12}(\theta_{12})$ 再乘 Majorana 相位對角矩陣 ${\rm diag}(1,e^{i\alpha_{21}/2},e^{i\alpha_{31}/2})$。九個矩陣元由三個混合角、一個 Dirac CP 相位 $\delta$、兩個 Majorana 相位決定，其餘相位可吸收進帶電輕子場的重新定義。振盪實驗只能測量三個角、兩個質量平方差與 $\delta$，Majorana 相位只出現在輕子數破壞過程中，這是參數可測性的基本分工。

The PMNS matrix can be written as a product of three rotations and phase matrices: $U_{\rm PMNS}=R_{23}(\theta_{23})\,U_{13}(\theta_{13},\delta)\,R_{12}(\theta_{12})$, multiplied by the Majorana-phase diagonal matrix ${\rm diag}(1,e^{i\alpha_{21}/2},e^{i\alpha_{31}/2})$. The nine matrix elements are determined by three mixing angles, one Dirac CP phase $\delta$ and two Majorana phases; the remaining phases can be absorbed into redefinitions of the charged-lepton fields. Oscillation experiments can measure only the three angles, the two mass-squared differences and $\delta$, while the Majorana phases appear only in lepton-number-violating processes; this is the basic division of labour in parameter measurability.

NuFIT 6.0 全球擬合（Esteban (2024)）給出的代表值為：$\theta_{12}\approx33.4^\circ$、$\theta_{13}\approx8.6^\circ$、$\theta_{23}\approx42^\circ$–$49^\circ$（象限未定）、$\Delta m_{21}^2\approx7.5\times10^{-5}\ {\rm eV^2}$、$|\Delta m_{31}^2|\approx2.5\times10^{-3}\ {\rm eV^2}$。正常排序在全球擬合中以 $\Delta\chi^2\approx1.5$–$3$ 弱偏好領先反轉排序，遠未達發現標準；NOvA 與 T2K 對排序與 $\delta$ 的初步偏好方向並不一致，這正是長基線實驗必須聯合擬合的原因。引用任何最佳擬合點時都應標明擬合版本與年份，因為中心值會隨新數據移動，而物理結論的穩健性取決於似然曲面的形狀而非單一點。

Representative values from the NuFIT 6.0 global fit (Esteban (2024)) are: $\theta_{12}\approx33.4^\circ$, $\theta_{13}\approx8.6^\circ$, $\theta_{23}\approx42^\circ$–$49^\circ$ (octant undetermined), $\Delta m_{21}^2\approx7.5\times10^{-5}\ {\rm eV^2}$ and $|\Delta m_{31}^2|\approx2.5\times10^{-3}\ {\rm eV^2}$. The normal ordering leads the inverted ordering weakly in global fits, by $\Delta\chi^2\approx1.5$–$3$, far from the discovery standard; the preliminary preferences of NOvA and T2K for the ordering and $\delta$ do not point in consistent directions, which is exactly why long-baseline experiments must be fitted jointly. Whenever a best-fit point is quoted, the fit version and year should be stated, because central values move as new data arrive, and the robustness of a physical conclusion depends on the shape of the likelihood surface rather than on a single point.

### D2 振盪波長的正確數字 Oscillation length

振盪波長 $\lambda_{\rm osc}=4\pi E/\Delta m^2\approx2.48\ {\rm km}\times E[{\rm GeV}]/\Delta m^2[{\rm eV^2}]$。代入太陽尺度：$E=1$ MeV、$\Delta m_{21}^2=7.5\times10^{-5}\ {\rm eV^2}$，得 $\lambda_{\rm osc}\approx33$ km；代入大氣尺度：$E=1$ GeV、$\Delta m_{31}^2=2.5\times10^{-3}\ {\rm eV^2}$，得 $\lambda_{\rm osc}\approx990$ km，約一千公里（原文誤寫為約一公里，差三個數量級，特此修正）。第一振盪極大出現在 $L=\lambda_{\rm osc}/2$ 附近。由此讀實驗設計：KamLAND 以約 $180$ km 平均基線測太陽尺度，Super-Kamiokande 以地球直徑量級的路徑測大氣尺度，大亞灣以 $1$–$2$ km 測 $\theta_{13}$，JUNO 以 $53$ km 同時感受兩個尺度的干涉細紋。每個基線都不是任意選的，而是 $L/E$ 相位圖上的一個刻度。

The oscillation wavelength is $\lambda_{\rm osc}=4\pi E/\Delta m^2\approx2.48\ {\rm km}\times E[{\rm GeV}]/\Delta m^2[{\rm eV^2}]$. Substituting the solar scale, $E=1$ MeV and $\Delta m_{21}^2=7.5\times10^{-5}\ {\rm eV^2}$, gives $\lambda_{\rm osc}\approx33$ km; substituting the atmospheric scale, $E=1$ GeV and $\Delta m_{31}^2=2.5\times10^{-3}\ {\rm eV^2}$, gives $\lambda_{\rm osc}\approx990$ km, about a thousand kilometres (the original erroneously wrote about one kilometre, three orders of magnitude off; this is corrected here). The first oscillation maximum appears near $L=\lambda_{\rm osc}/2$. Experimental design can be read off from this: KamLAND measures the solar scale with a mean baseline of about $180$ km, Super-Kamiokande measures the atmospheric scale with paths of the order of Earth's diameter, Daya Bay measures $\theta_{13}$ at $1$–$2$ km, and JUNO at $53$ km is simultaneously sensitive to the interference fringes of both scales. No baseline is chosen arbitrarily; each is a tick mark on the $L/E$ phase diagram.

### D3 $0\nu\beta\beta$ 實驗現況表 Experimental status

| 實驗 Experiment | 同位素 Isotope | $T_{1/2}^{0\nu}$ 下限 (yr) | $m_{\beta\beta}$ 上限 (meV) | 年份 Year |
|---|---|---|---|---|
| GERDA Final | $^{76}$Ge | $>1.8\times10^{26}$ | $<79$–$180$ | 2020 |
| KamLAND-Zen 800 | $^{136}$Xe | $>2.3\times10^{26}$ | $<36$–$156$ | 2022 |
| CUORE | $^{130}$Te | $>2.2\times10^{25}$ | $<75$–$220$ | 2022 |
| EXO-200 | $^{136}$Xe | $>3.5\times10^{25}$ | $<93$–$286$ | 2019 |

表中 $m_{\beta\beta}$ 區間的寬度主要來自核矩陣元的理論不確定度（約兩至三倍），不是實驗誤差。Schechter 與 Valle (1982) 的黑箱定理指出：只要觀測到 $0\nu\beta\beta$，無論微觀機制是輕中微子交換還是其他輕子數破壞算符，中微子必然獲得 Majorana 質量項；但半衰期與 $m_{\beta\beta}$ 的換算依賴機制假設，所以多同位素一致性是把發現宣稱做實的必要條件。下一代 LEGEND-1000、nEXO、CUPID 目標靈敏度約 $10$–$20$ meV，覆蓋反轉排序的最低預期區間；若排序為正常且相位相消，則需要噸級以上、背景近乎為零的更雄心實驗。

The width of the $m_{\beta\beta}$ ranges in the table comes mainly from the theoretical uncertainty in the nuclear matrix elements (about a factor of two to three), not from experimental error. The black-box theorem of Schechter and Valle (1982) states that once $0\nu\beta\beta$ is observed, whatever the microscopic mechanism — light-neutrino exchange or another lepton-number-violating operator — the neutrino necessarily acquires a Majorana mass term; but converting the half-life into $m_{\beta\beta}$ depends on the assumed mechanism, so consistency across multiple isotopes is a necessary condition for making a discovery claim solid. The target sensitivity of the next generation — LEGEND-1000, nEXO and CUPID — is about $10$–$20$ meV, covering the inverted ordering's minimum expected range; if the ordering is normal and the phases cancel, still more ambitious experiments, at the tonne scale and above with near-zero background, will be needed.

### D4 惰性中微子證據目錄 Sterile evidence catalogue

短基線異常的完整目錄如下，逐項標明狀態，避免只挑支持自己立場的一項。LSND（Athanassopoulos (1995)）以 $L\sim30$ m、$E\sim30$ MeV 觀測 $\bar\nu_\mu\to\bar\nu_e$ 出現過剩，原始顯著度約 $3.8\sigma$，指向 $\Delta m^2\sim0.2$–$10\ {\rm eV^2}$。MiniBooNE（Aguilar-Arevalo (2021)）更新後過剩達 $14.6\sigma$，但低能過剩的能量形狀與簡單兩味振盪並不完全吻合。鎵異常源自 GALLEX 與 SAGE 以 $^{51}$Cr、$^{37}$Ar 放射源校準時約百分之六至十的虧缺，BEST (2022) 以 $^{51}$Cr 源確認虧缺約 $5\sigma$。反應爐反中微子異常（Mention (2011)）原為約百分之六虧缺，經通量模型重算（Huber (2011)、Hayes (2014)）後減弱至百分之三至四，且能譜形狀另有約 $5$ MeV 的凸起未解。反證方面，MicroBooNE (2022) 未見相應 $\nu_e$ 過剩，PROSPECT、STEREO、SoLid 等反應爐短基線實驗結果互不一致，宇宙學 $N_{\rm eff}=2.99\pm0.17$ 排除完全熱化的第四種中微子。結論是異常之間彼此張力，而非單一異常對標準圖像；SBN 計劃（SBND、MicroBooNE、ICARUS）與 JSNS² 的價值正在於以同一束流、多個基線同時檢驗出現與消失道。

The complete catalogue of short-baseline anomalies is as follows, with the status of each item marked, to avoid picking only the item that supports one's own position. LSND (Athanassopoulos (1995)) observed a $\bar\nu_\mu\to\bar\nu_e$ appearance excess at $L\sim30$ m and $E\sim30$ MeV, with an original significance of about $3.8\sigma$, pointing to $\Delta m^2\sim0.2$–$10\ {\rm eV^2}$. After its update, the MiniBooNE (Aguilar-Arevalo (2021)) excess reaches $14.6\sigma$, but the energy shape of the low-energy excess does not match simple two-flavour oscillations completely. The gallium anomaly comes from a deficit of about six to ten percent in the calibrations of GALLEX and SAGE with $^{51}$Cr and $^{37}$Ar radioactive sources, and BEST (2022) confirmed the deficit at about $5\sigma$ with a $^{51}$Cr source. The reactor antineutrino anomaly (Mention (2011)) was originally a deficit of about six percent; after recalculations of the flux model (Huber (2011), Hayes (2014)) it weakened to three to four percent, and the spectral shape additionally has an unresolved bump at about $5$ MeV. On the counter-evidence side, MicroBooNE (2022) sees no corresponding $\nu_e$ excess, the reactor short-baseline experiments PROSPECT, STEREO and SoLid give mutually inconsistent results, and the cosmological $N_{\rm eff}=2.99\pm0.17$ excludes a fully thermalised fourth neutrino species. The conclusion is that the anomalies are in tension with one another, rather than a single anomaly standing against the standard picture; the value of the SBN programme (SBND, MicroBooNE, ICARUS) and JSNS² lies precisely in testing the appearance and disappearance channels simultaneously with the same beam and multiple baselines.

### D5 發現時間線 Discovery timeline

| 年份 Year | 事件 Event | 人物或實驗 Who |
|---|---|---|
| 1930 | 提出中性弱作用粒子假說 | Pauli 1930 |
| 1934 | 四費米子 $\beta$ 衰變理論 | Fermi 1934 |
| 1956 | 首次探測反電子中微子 | Reines 1956、Cowan 1956 |
| 1962 | 發現緲中微子 $\nu_\mu$ | Lederman 1962 |
| 1968 | 太陽中微子虧缺 | Davis 1968 |
| 1987 | SN1987A 中微子爆發 | Kamiokande、IMB |
| 1998 | 大氣中微子振盪 | Fukuda 1998 |
| 2000 | 直接探測 $\nu_\tau$ | DONUT |
| 2002 | SNO 證明太陽味轉換 | Ahmad 2002 |
| 2010 | $\nu_\tau$ 出現 | OPERA |
| 2012 | $\theta_{13}\ne0$ | An 2012（大亞灣） |
| 2017 | 相干彈性散射 CEvNS | Akimov 2017（COHERENT） |

這條時間線的教學意義在於節奏：假說到首次探測用了二十六年，太陽問題從提出到解決用了三十多年，每一步都等探測技術（大質量靶、低背景、延遲符合、重水）成熟。中微子物理的進展速度由儀器決定，這與對撞機物理由能量決定形成對照。

The pedagogical meaning of this timeline lies in its rhythm: hypothesis to first detection took twenty-six years, and the solar problem took more than thirty years from being posed to being solved; every step waited for detection technology (large-mass targets, low background, delayed coincidence, heavy water) to mature. The pace of progress in neutrino physics is set by instruments, in contrast to collider physics, where it is set by energy.

## 附錄 E：理論細節補遺 Theoretical supplements

### E1 Weinberg 算符與維度五物理 The Weinberg operator

在不引入新場的情況下，標準模型有效場論中最低維度的新算符是 Weinberg (1979) 提出的維度五算符 $\mathcal L_5=(c_{ij}/\Lambda)(\bar L_i\tilde H)(\tilde H^T L_j^c)+{\rm h.c.}$。電弱對稱破缺後它給出 Majorana 質量 $m_\nu\sim c v^2/(2\Lambda)$；取 $m_\nu\sim0.05$ eV、$c\sim1$，得 $\Lambda\sim10^{15}$ GeV，與大統一尺度巧合。所有 see-saw 變體本質上都是這個算符的不同紫外完成：Type-I 以重費米子單態交換、Type-II 以標量三重態、Type-III 以費米子三重態實現同一低能結構。把問題表述為「哪種紫外完成」而非「質量從何而來」，是現象學討論保持可證偽性的關鍵，因為三種完成預言不同的對撞機信號與味破壞圖案。

Without introducing new fields, the lowest-dimension new operator in Standard Model effective field theory is the dimension-five operator proposed by Weinberg (1979), $\mathcal L_5=(c_{ij}/\Lambda)(\bar L_i\tilde H)(\tilde H^T L_j^c)+{\rm h.c.}$ After electroweak symmetry breaking it gives a Majorana mass $m_\nu\sim c v^2/(2\Lambda)$; taking $m_\nu\sim0.05$ eV and $c\sim1$ gives $\Lambda\sim10^{15}$ GeV, coinciding with the grand-unification scale. All see-saw variants are in essence different ultraviolet completions of this operator: Type-I realises the same low-energy structure through exchange of a heavy fermion singlet, Type-II through a scalar triplet, and Type-III through a fermion triplet. Framing the question as "which ultraviolet completion" rather than "where does the mass come from" is the key to keeping phenomenological discussion falsifiable, because the three completions predict different collider signals and flavour-violation patterns.

### E2 See-saw 變體對照 Variants compared

Type-II（Magg (1980)、Lazarides (1981)）加入 $SU(2)_L$ 標量三重態 $\Delta_L$，其雙荷電分量 $\Delta^{++}$ 可在對撞機產生並衰變為同號雙輕子，分支比直接映射中微子質量矩陣元，是少數能把質量矩陣逐元讀出的模型。Type-III（Foot (1989)）加入費米子三重態 $\Sigma_R$，可在 LHC 以電弱產生。逆 see-saw（Mohapatra (1986)）引入近似守恆的輕子數，輕質量正比於小的輕子數破壞參數 $\mu$，重態可在 TeV 尺度且混合較大，利於對撞機與帶電輕子味破壞搜尋。線性 see-saw 則以小的 Dirac 型破壞項達成同樣效果。共同教訓是：重尺度不必是 $10^{15}$ GeV，只要壓制機制中另有小參數，TeV 尺度的 see-saw 完全可行，這也是 LHC 與未來對撞機持續搜尋重中微子的動機。

Type-II (Magg (1980), Lazarides (1981)) adds an $SU(2)_L$ scalar triplet $\Delta_L$, whose doubly charged component $\Delta^{++}$ can be produced at colliders and decay into same-sign dileptons, with branching ratios that map directly onto the neutrino mass-matrix elements; it is one of the few models that can read out the mass matrix element by element. Type-III (Foot (1989)) adds a fermion triplet $\Sigma_R$, which can be produced electroweakly at the LHC. The inverse see-saw (Mohapatra (1986)) introduces approximately conserved lepton number, with the light mass proportional to a small lepton-number-violating parameter $\mu$; the heavy states can lie at the TeV scale with larger mixing, favouring collider and charged-lepton flavour-violation searches. The linear see-saw achieves the same effect with a small Dirac-type breaking term. The common lesson is that the heavy scale need not be $10^{15}$ GeV: as long as the suppression mechanism contains another small parameter, a TeV-scale see-saw is entirely feasible, which is also the motivation for the LHC and future colliders to keep searching for heavy neutrinos.

### E3 絕熱性與 Parke 公式 Adiabaticity

MSW 轉換是否完全，取決於密度變化與振盪長度的比值。絕熱參數 $\gamma=\Delta m^2\sin^22\theta/(2E\cos2\theta\,|d\ln n_e/dr|_R)$ 在共振點取值；$\gamma\gg1$ 時中微子沿瞬時質量本徵態絕熱演化，高能太陽 $^8$B 中微子存活率約 $\sin^2\theta_{12}\approx0.3$。Parke (1986) 的跳躍機率公式把非絕熱修正量化，使太陽數據能同時約束 $\Delta m_{21}^2$ 與 $\theta_{12}$。地球物質效應同理：夜間太陽中微子穿越地球再生 $\nu_e$ 的晝夜不對稱，是 MSW 物理在另一個密度剖面上的重演，Super-Kamiokande 與 Borexino 都對此設限。

Whether MSW conversion is complete depends on the ratio of the density variation to the oscillation length. The adiabaticity parameter $\gamma=\Delta m^2\sin^22\theta/(2E\cos2\theta\,|d\ln n_e/dr|_R)$ is evaluated at the resonance point; when $\gamma\gg1$ the neutrino evolves adiabatically along the instantaneous mass eigenstate, and the survival rate of high-energy solar $^8$B neutrinos is about $\sin^2\theta_{12}\approx0.3$. The jump-probability formula of Parke (1986) quantifies the non-adiabatic correction, allowing solar data to constrain $\Delta m_{21}^2$ and $\theta_{12}$ simultaneously. The Earth matter effect works the same way: the day-night asymmetry, in which solar neutrinos regenerate $\nu_e$ while crossing Earth at night, is MSW physics replayed on a different density profile, and both Super-Kamiokande and Borexino set limits on it.

### E4 遺跡中微子與宇宙學數字 Relic neutrinos

宇宙中微子背景溫度約 $1.95$ K，每種味加反中微子的數密度約 $112\ {\rm cm^{-3}}$，在 $T\sim2$ MeV 退耦。質量約 $0.1$ eV 的中微子在紅移 $z\sim100$ 轉為非相對論，其自由流長度約百 Mpc 量級，抑制小尺度結構增長。$\Omega_\nu h^2=\sum m_\nu/(93.14\ {\rm eV})$ 把總質量與宇宙能量密度直接相連，Planck 加重子聲學振盪給 $\sum m_\nu<0.12$ eV。未來 DESI、Euclid、CMB-S4 目標 $\sigma(\sum m_\nu)\sim0.02$ eV，有望首次以宇宙學方法「測量」而非僅限制總質量；但此推斷依賴 $\Lambda$CDM 框架，暗能量模型改變時上限會移動，引用時必須連同模型假設一併交代。KATRIN 的端點測量 $m_\beta^2=\sum_j|U_{ej}|^2m_j^2$ 與宇宙學的 $\sum m_\nu$、$0\nu\beta\beta$ 的 $m_{\beta\beta}$ 是三個不同加權組合，三者合併才能同時定出最輕質量與相位資訊。

The cosmic neutrino background temperature is about $1.95$ K, the number density of each flavour plus its antineutrinos is about $112\ {\rm cm^{-3}}$, and decoupling occurs at $T\sim2$ MeV. A neutrino with a mass of about $0.1$ eV becomes non-relativistic at redshift $z\sim100$, its free-streaming length is of the order of a hundred Mpc, and it suppresses the growth of small-scale structure. $\Omega_\nu h^2=\sum m_\nu/(93.14\ {\rm eV})$ connects the total mass directly with the cosmic energy density, and Planck plus baryon acoustic oscillations give $\sum m_\nu<0.12$ eV. Future DESI, Euclid and CMB-S4 target $\sigma(\sum m_\nu)\sim0.02$ eV and may for the first time "measure", rather than merely limit, the total mass by cosmological means; but this inference depends on the $\Lambda$CDM framework, and when the dark-energy model changes the upper limit moves, so the model assumptions must be stated together with any quoted value. KATRIN's endpoint measurement $m_\beta^2=\sum_j|U_{ej}|^2m_j^2$, cosmology's $\sum m_\nu$ and $0\nu\beta\beta$'s $m_{\beta\beta}$ are three differently weighted combinations; only by combining all three can the lightest mass and the phase information be determined simultaneously.

### E5 輕子生成與重子不對稱 Leptogenesis

Fukugita (1986) 與 Yanagida (1986) 提出：重 Majorana 中微子的 CP 破壞衰變在早期宇宙產生輕子不對稱，電弱 sphaleron 過程再把一部分轉為重子不對稱，解釋觀測到的物質—反物質不對稱。此圖像把中微子質量、CP 相位與宇宙學起源連成一條鏈，優美但難以直接驗證，因為相關 CP 相位屬於重部門而非低能 $\delta$ 本身。教學上應區分三層次：已證事實（振盪、質量非零）、強動機猜想（Majorana 性質、see-saw）、宇宙學外推（輕子生成）。把三層混為一談，是中微子科普最常見的過度宣稱。

Fukugita (1986) and Yanagida (1986) proposed that CP-violating decays of heavy Majorana neutrinos generated a lepton asymmetry in the early universe, and that electroweak sphaleron processes then converted part of it into a baryon asymmetry, explaining the observed matter-antimatter asymmetry. This picture links neutrino mass, CP phases and cosmological origins into a single chain; it is elegant but hard to verify directly, because the relevant CP phases belong to the heavy sector rather than to the low-energy $\delta$ itself. In teaching, three levels should be distinguished: established facts (oscillations, non-zero mass), strongly motivated conjectures (the Majorana nature, the see-saw mechanism), and cosmological extrapolations (leptogenesis). Conflating the three levels is the most common overclaim in popular accounts of neutrinos.

## 附錄 F：實驗設計對照表 Experiment design matrix

| 實驗 Experiment | 基線 Baseline | 能量 Energy | 靶材 Target | 主測量 Main observable |
|---|---|---|---|---|
| 大亞灣 Daya Bay | $1.6$ km | $4$ MeV | Gd 閃爍體 | $\theta_{13}$ |
| JUNO | $53$ km | $4$ MeV | $20$ kt 閃爍體 | 排序、$\Delta m^2$ 精度 |
| KamLAND | $180$ km | $4$ MeV | $1$ kt 閃爍體 | $\Delta m_{21}^2$ |
| T2K | $295$ km | $0.6$ GeV | 水切倫科夫 | $\delta$、出現道 |
| NOvA | $810$ km | $2$ GeV | 閃爍體 | 排序、$\theta_{23}$ |
| DUNE | $1300$ km | $2.5$ GeV | 液氬 TPC | 排序、$\delta$、物質效應 |
| Hyper-K | $295$ km | $0.6$ GeV | $260$ kt 水 | $\delta$、大氣、質子衰變 |
| IceCube | 地球直徑 | TeV–PeV | 立方公里冰 | 高能天文、截面 |

讀表的方法是先看 $L/E$ 再看靶材：同一 $L/E$ 可由低能短基線或高能長基線達成，但截面、本底與物質效應完全不同。反應爐實驗截面小但通量可控、近遠抵消系統誤差；加速器實驗能量高、截面大，但通量與核效應不確定度主導；大氣實驗免費獲得全 $L/E$ 範圍，卻受大氣通量模型限制。實驗組合的互補性，正是全球擬合能同時定出六個參數的原因。把本表與附錄 A 的量級推算對照練習：任選一行，估算相位、事例率與主導系統誤差，便是把本課知識轉化為研究能力的完整演練。

The way to read the table is to look at $L/E$ first and the target material second: the same $L/E$ can be achieved with a low-energy short baseline or a high-energy long baseline, but the cross sections, backgrounds and matter effects are completely different. Reactor experiments have small cross sections but controllable fluxes, with near-far cancellation of systematic errors; accelerator experiments have high energies and large cross sections, but flux and nuclear-effect uncertainties dominate; atmospheric experiments obtain the full $L/E$ range for free, yet are limited by atmospheric-flux models. The complementarity of the experimental combination is precisely why global fits can determine six parameters simultaneously. Practise by comparing this table with the order-of-magnitude estimates of Appendix A: pick any row and estimate the phase, the event rate and the dominant systematic error, and that is a complete exercise in turning this course's knowledge into research ability.

## 附錄 G：術語中英對照 Glossary

- 味本徵態 flavour eigenstate；質量本徵態 mass eigenstate；混合角 mixing angle
- 帶電流 charged current (CC)；中性流 neutral current (NC)；逆 $\beta$ 衰變 inverse beta decay (IBD)
- 深非彈性散射 deep inelastic scattering (DIS)；準彈性散射 quasi-elastic scattering (QE)
- 物質效應 matter effect；共振 resonance；絕熱轉換 adiabatic conversion
- 蹺蹺板機制 see-saw mechanism；輕子數破壞 lepton number violation (LNV)
- 無中微子雙 $\beta$ 衰變 neutrinoless double beta decay ($0\nu\beta\beta$)
- 惰性中微子 sterile neutrino；有效中微子數 effective number of species ($N_{\rm eff}$)
- 平均自由程 mean free path；光學深度 optical depth；基線 baseline
- 全球擬合 global fit；質量排序 mass ordering；象限 octant

掌握術語對照的目的是閱讀英文文獻時不被名詞卡住：中微子領域的原始論文、NuFIT 擬合與 PDG 評論均以英文發表，本檔案的中英並置正是為銜接原文閱讀而設。建議自學順序為先以中文建立圖像，再以英文術語重讀同一節，最後用附錄 C 檢查表自測，確認每個概念都能在兩種語言中準確表述。

The purpose of mastering the bilingual terminology is not to be blocked by vocabulary when reading the English literature: the original papers in the neutrino field, the NuFIT fits and the PDG reviews are all published in English, and the side-by-side Chinese and English in this file is set up precisely to connect with reading the originals. The recommended self-study order is to build the picture in Chinese first, then reread the same section with the English terminology, and finally test yourself with the Appendix C checklist, confirming that every concept can be stated accurately in both languages.

## References

- Pauli (1930): proposed a neutral, weakly interacting particle to conserve energy and angular momentum in $\beta$ decay, as described above.
- Fermi (1934): built the four-fermion theory of $\beta$ decay, as described above.
- Majorana (1937): the picture in which the neutrino is its own antiparticle, as described above.
- Reines (1956) and Cowan (1956): first detection of reactor antineutrinos through inverse $\beta$ decay, as described above.
- Lederman (1962): discovery of the muon neutrino $\nu_\mu$, as described above.
- Davis (1968): the solar-neutrino deficit, as described above.
- Bahcall (1969): solar-neutrino work recommended above.
- Minkowski (1977), Yanagida (1979) and Gell-Mann (1979): the Type-I see-saw proposal, as described above.
- Wolfenstein (1978), Mikheyev (1985) and Smirnov (1985): matter effects and the MSW effect, as described above.
- Weinberg (1979): the dimension-five operator, as described above.
- Schechter (1982) and Valle (1982): the black-box theorem for $0\nu\beta\beta$, as described above.
- Fukugita (1986) and Yanagida (1986): leptogenesis, as described above.
- Fukuda (1998): atmospheric neutrino oscillations with Super-Kamiokande, as described above.
- Ahmad (2002): the SNO result on solar flavour conversion, as described above.
- An (2012): the Daya Bay measurement establishing $\theta_{13}\ne0$, as described above.
- Esteban (2024): the NuFIT 6.0 global-fit values quoted above.
- Particle Data Group (2024): the neutrino review and isoscalar-target cross-section compilation cited above.
