# PHYS 3071 — Stellar Astrophysics 恆星天體物理

> HKUST PHYS 3071：恆星結構、演化、大氣與緻密殘骸。Stellar structure, evolution, atmospheres and compact remnants.
> 一句話主線：恆星是自引力束縛的熱核反應爐，其一生由「引力壓縮、壓力抵抗、核能補給、輻射／對流搬運」四者的平衡與失衡寫成。

HKUST PHYS 3071: stellar structure, evolution, atmospheres and compact remnants. One-line thread: a star is a self-gravitatingly bound thermonuclear reactor whose life is written by the balance and imbalance among the four of gravitational compression, pressure resistance, nuclear-energy supply, and radiative/convective transport.

---

## 0. 雙語概念表 Bilingual Concept Table

| English | 中文 | Meaning 意義 |
|---|---|---|
| Hydrostatic equilibrium | 流體靜力平衡 | 壓力梯度恰抵引力，恆星不塌縮亦不膨脹 |
| Equation of state | 物態方程 | 壓力如何依賴密度、溫度與成分 |
| Opacity | 不透明度 | 物質阻礙輻射傳輸的程度，符號 \(\kappa\) |
| Radiative gradient | 輻射溫度梯度 | 若能量全靠輻射搬運所需的溫度梯度 |
| Adiabatic gradient | 絕熱溫度梯度 | 氣團絕熱升降時的溫度梯度 |
| Schwarzschild criterion | 史瓦西判據 | 輻射梯度大於絕熱梯度則對流不穩定 |
| Mixing length theory | 混合長度理論 | 以單一長度參數近似對流的參數化模型 |
| Main sequence | 主序 | 核心氫燃燒階段，約佔恆星壽命九成 |
| Hertzsprung–Russell diagram | 赫羅圖 | 光度對有效溫度的圖，恆星演化地圖 |
| Effective temperature | 有效溫度 | 由總輻射通量定義的黑體溫度 \(T_{\rm eff}\) |
| Metallicity | 金屬豐度 | 氫氦以外元素質量分數，天文學稱之為「金屬」 |
| Proton–proton chain | 質子—質子鏈 | 低溫恆星核心氫燃燒的主要路徑 |
| CNO cycle | 碳氮氧循環 | 高溫核心以 C、N、O 為催化劑的氫燃燒 |
| Kelvin–Helmholtz time | 開爾文—亥姆霍茲時標 | 恆星靠輻射自身引力能的熱時標 |
| Hayashi track | 林忠四郎軌跡 | 完全對流原恆星在赫羅圖上的近垂直軌跡 |
| Chandrasekhar limit | 錢德拉塞卡極限 | 白矮星電子簡併壓可支撐的最大質量 |
| Electron degeneracy | 電子簡併 | 泡利不相容原理產生的量子壓力 |
| Eddington luminosity | 愛丁頓光度 | 輻射壓與引力平衡的光度上限 |
| Mass loss | 質量損失 | 星風或爆發帶走恆星物質 |
| Compact remnant | 緻密殘骸 | 白矮星、中子星或黑洞 |
| Asteroseismology | 星震學 | 以恆星振盪頻率探測內部結構 |
| Homology relations | 同系關係 | 同物理、同成分恆星之間的標度律 |

---

## 1. 五個核心心智模型 Five Core Mental Models

### 模型一：流體靜力平衡決定形狀與中心條件 Hydrostatic equilibrium
恆星近球形不是巧合：自引力把物質拉向中心，壓力梯度向外推，兩者在每層平衡。由此一式可估中心壓力量級，並理解為何質量越大、核心越熱。Chandrasekhar（1939）的經典著作把恆星結構建立為嚴格的數學物理問題。

That stars are nearly spherical is no coincidence: self-gravity pulls matter toward the centre while the pressure gradient pushes outward, and the two balance in every layer. From this one equation one can estimate the order of magnitude of the central pressure, and understand why the greater the mass, the hotter the core. Chandrasekhar's (1939) classic work established stellar structure as a rigorous problem in mathematical physics.

$$\frac{dP}{dr}=-\frac{G M(r)\rho(r)}{r^2}$$

### 模型二：能量搬運方式決定內部結構 Energy transport shapes structure
核心產生的能量須穿過包層。光子在輻射區以隨機行走擴散；在對流區，熱氣團上升、冷氣團下沉。當輻射所需溫度梯度陡於絕熱梯度，氣團上升後仍比周圍熱而繼續上升，對流開始（Schwarzschild 判據）。太陽外層對流、核心輻射；大質量恆星則核心對流、外層輻射，恰好相反。

Core energy must cross the envelope. Photons random-walk through radiative zones; in convective zones hot parcels rise and cool ones sink. When the radiative gradient exceeds the adiabatic gradient, a rising parcel stays hotter than its surroundings and keeps rising — the Schwarzschild criterion. The Sun's outer layers convect and its core radiates; massive stars instead have convective cores and radiative outer layers, exactly the opposite.

### 模型三：核燃燒是恆星的恆溫器 Nuclear burning as thermostat
質子—質子鏈在太陽型核心主導，碳氮氧循環因溫度敏感度高而在較熱核心主導。核心收縮升溫使反應加速、壓力上升使核心膨脹降溫，形成負反饋，恆星因此穩定燃燒數十億年。恆溫器失效之時——燃料耗盡或簡併使壓力與溫度脫鉤——便是演化劇變之時。

The proton–proton chain dominates Sun-like cores; the CNO cycle, with its steep temperature sensitivity, dominates hotter cores. Contraction heats the core, reactions accelerate, pressure expands and cools it: negative feedback lets stars burn steadily for billions of years. When fuel ends or degeneracy decouples pressure from temperature, the thermostat fails and evolution turns dramatic.

$$4p\rightarrow {}^{4}{\rm He}+2e^{+}+2\nu_e,\qquad Q\approx26.7\ {\rm MeV}$$

上式總能量含正電子湮滅；中微子帶走約 0.6 MeV（pp 鏈平均），其餘以光子形式慢慢擴散到表面。

The total energy in the equation above includes positron annihilation; neutrinos carry away about 0.6 MeV (the pp-chain average), and the remainder slowly diffuses to the surface in the form of photons.

### 模型四：三個時標分開物理 Timescale separation
動力學時標（自由落體）以分鐘至小時計，熱時標（開爾文—亥姆霍茲）以千萬年計，核時標以十億年計。時標分離使恆星大部分時間處於準靜態平衡，演化是緩慢穿越一系列平衡態；超新星等事件則是平衡崩潰、動力學時標接管的時刻。

The dynamical (free-fall) timescale is minutes to hours, the thermal Kelvin–Helmholtz timescale tens of millions of years, the nuclear timescale billions of years. Separation lets stars spend most of life in quasi-static equilibrium, evolving through a sequence of balanced states; supernovae mark equilibrium collapse, when the dynamical timescale takes over.

### 模型五：赫羅圖是演化地圖，質量是命運 Mass is destiny
光度對有效溫度作圖，主序帶、紅巨星支、白矮星冷卻序列各據一方。初始質量決定核心溫度、燃燒路徑、壽命與最終殘骸；金屬豐度與自轉、雙星作用是重要修正。讀赫羅圖即讀一群恆星的年齡與歷史（Hertzsprung, 1911；Russell, 1914）。

Plotting luminosity against effective temperature separates the main sequence, red-giant branch and white-dwarf cooling sequence. Initial mass sets core temperature, burning path, lifetime and remnant; metallicity, rotation and binarity are important corrections. Reading an H–R diagram is reading a population of stars' age and history (Hertzsprung (1911); Russell (1914)).

---

## 2. 三個根本分歧 Three Fundamental Tensions

### 分歧一：球對稱標準模型 vs 自轉恆星
**標準模型最強論點：** 球對稱使結構方程成為常微分方程組，可精確求解並大量擬合星團；對慢自轉恆星，自轉效應確實次要。**自轉模型最強論點：** 大質量恆星與 Be 星自轉接近臨界，子午環流與剪切混合把新鮮燃料帶入核心、把核產物帶到表面，主序壽命與表面豐度可改變一至三成，球對稱模型系統性偏差。**現況：** 現代演化碼多以一維加入自轉混合參數化，二維／三維模型用於校準；分歧已由「要不要」轉為「如何參數化」。

**Standard case:** spherical symmetry reduces structure to ordinary differential equations, solvable precisely and fitted to clusters in bulk; for slow rotators rotation is genuinely secondary. **Rotating case:** massive and Be stars spin near critical; meridional circulation and shear mixing feed fresh fuel to cores and carry products to surfaces, changing main-sequence lifetimes and surface abundances by ten to thirty percent, so spherically symmetric models are systematically biased. **Status:** modern codes add rotation mixing in one dimension, calibrated by two- and three-dimensional models; the question is now how to parameterise, not whether.

### 分歧二：混合長度理論 vs 三維對流模擬
**MLT 最強論點：** Böhm-Vitense（1958）的混合長度理論以單一參數 \(\alpha=\ell/H_P\) 描述對流，計算便宜，能擬合太陽半徑與星團等時線，是演化碼的實用骨幹。**三維模擬最強論點：** 對流是湍流，MLT 無法預測 \(\alpha\) 本身，亦處理不了過沖、湍流壓力與表面顆粒結構；三維輻射流體模擬能由第一原理給出這些量。**現況：** 三維模擬用來校準 \(\alpha\) 隨 \(T_{\rm eff}\)、\(\log g\)、金屬豐度的變化，MLT 繼續承擔全演化計算。

**MLT case:** Böhm-Vitense's (1958) mixing-length theory describes convection with one parameter \(\alpha=\ell/H_P\), cheaply fitting the solar radius and cluster isochrones — the practical backbone of evolution codes. **3D case:** convection is turbulence; MLT cannot predict \(\alpha\), overshoot, turbulent pressure or granulation, while 3D radiation-hydrodynamic simulations derive them from first principles. **Status:** 3D simulations are used to calibrate how \(\alpha\) varies with \(T_{\rm eff}\), \(\log g\) and metallicity, while MLT continues to carry the full evolution calculations.

### 分歧三：穩態星風 vs 爆發性質量損失
**穩態星風最強論點：** Castor、Abbott 與 Klein（1975）的譜線驅動風理論成功解釋大質量恆星紫外譜線與質量損失率的量級。**爆發論點：** 亮藍變星（LBV）大爆發與紅超巨星塵埃驅動風可在短時間拋出數個太陽質量，穩態公式低估其演化影響。**現況：** 兩者並存；爭議在各質量、金屬豐度區間的相對權重，及其對超新星前身星與黑洞質量分布的影響。

**Steady-wind case:** the line-driven wind theory of Castor, Abbott and Klein (1975) successfully explains the ultraviolet spectral lines of massive stars and the order of magnitude of their mass-loss rates. **Eruptive case:** great outbursts of luminous blue variables (LBVs) and the dust-driven winds of red supergiants can eject several solar masses in a short time, and steady-state formulae underestimate their evolutionary impact. **Status:** both operate; debate concerns their relative weight by mass and metallicity, and effects on supernova progenitors and black-hole masses.

---

## 3. 十條深度問題 Ten Deep Questions

1. 為何恆星質量約在 \(0.08\) 至逾 \(100\,M_\odot\) 之間？上下限各由甚麼物理決定？
   Why are stellar masses roughly between \(0.08\) and over \(100\,M_\odot\)? What physics determines the lower and upper limits, respectively?
2. 由同系關係推導主序壽命 \(t\propto M^{-2.5}\) 的近似標度。
   Derive from the homology relations the approximate main-sequence lifetime scaling \(t\propto M^{-2.5}\).
3. 為何林忠四郎軌跡在赫羅圖上近乎垂直？
   Why is the Hayashi track nearly vertical on the Hertzsprung–Russell diagram?
4. 太陽光度為何能在十億年尺度保持相對穩定？恆溫器機制是甚麼？
   Why can the Sun's luminosity remain relatively stable on a billion-year timescale? What is the thermostat mechanism?
5. 由 \(L=4\pi R^2\sigma T_{\rm eff}^4\) 與同系關係說明質量—光度關係。
   Explain the mass–luminosity relation from \(L=4\pi R^2\sigma T_{\rm eff}^4\) and the homology relations.
6. 史瓦西判據 \(\nabla_{\rm rad}>\nabla_{\rm ad}\) 的物理圖像為何？
   What is the physical picture behind the Schwarzschild criterion \(\nabla_{\rm rad}>\nabla_{\rm ad}\)?
7. 核能產生率 \(\epsilon\propto\rho X^2 T^n\) 中指數 \(n\) 為何 pp 鏈約 4、CNO 約 16–20？
   In the nuclear energy generation rate \(\epsilon\propto\rho X^2 T^n\), why is the exponent \(n\) about 4 for the pp chain and about 16–20 for CNO?
8. 白矮星、中子星、黑洞的分野由甚麼決定？錢德拉塞卡極限如何得出？
   What determines the division among white dwarfs, neutron stars and black holes? How is the Chandrasekhar limit obtained?
9. Ia 型超新星為何可作標準化燭光？Phillips 關係說甚麼？
   Why can Type Ia supernovae serve as standardisable candles? What does the Phillips relation say?
10. 如何由恆星光譜定出 \(T_{\rm eff}\)、\(\log g\) 與 [Fe/H]？
    How are \(T_{\rm eff}\), \(\log g\) and [Fe/H] determined from a stellar spectrum?

---

## 4. 五個 Deep Dive

### Deep Dive 1：四條結構方程 The four structure equations
球對稱、準靜態恆星由四條一階常微分方程描述（Kippenhahn、Weigert 與 Weiss, 2012）：

A spherically symmetric, quasi-static star is described by four first-order ordinary differential equations (Kippenhahn, Weigert & Weiss (2012)):

$$\frac{dM}{dr}=4\pi r^2\rho,\qquad \frac{dP}{dr}=-\frac{GM\rho}{r^2}$$

$$\frac{dL}{dr}=4\pi r^2\rho\epsilon,\qquad \frac{dT}{dr}=-\frac{3\kappa\rho L}{64\pi\sigma r^2 T^3}\quad(\text{輻射區})$$

注意溫度梯度式分母含 Stefan–Boltzmann 常數 \(\sigma\)（由輻射常數 \(a=4\sigma/c\) 換算）；原文漏寫 \(\sigma\)，本版已修正。對流區改用絕熱梯度 \(dT/dr=\nabla_{\rm ad}(T/P)dP/dr\)。邊界條件：中心 \(M=L=0\)，表面 \(P\approx0\)、\(T=T_{\rm eff}\)。再加物態方程 \(P(\rho,T,\text{成分})\)、不透明度 \(\kappa(\rho,T,\text{成分})\) 與核能率 \(\epsilon\)，系統封閉，數值積分即得恆星模型。

Note that the denominator of the temperature-gradient equation contains the Stefan–Boltzmann constant \(\sigma\) (converted from the radiation constant \(a=4\sigma/c\)); the source omitted \(\sigma\), and this version has corrected that. In convective zones the adiabatic gradient \(dT/dr=\nabla_{\rm ad}(T/P)dP/dr\) is used instead. Boundary conditions: at the centre \(M=L=0\), and at the surface \(P\approx0\) and \(T=T_{\rm eff}\). Adding further the equation of state \(P(\rho,T,\text{composition})\), the opacity \(\kappa(\rho,T,\text{composition})\) and the nuclear energy generation rate \(\epsilon\), the system is closed, and numerical integration then gives a stellar model.

```mermaid
flowchart TD
    A[質量守恆 dM/dr] --> E[恆星模型]
    B[流體靜力平衡 dP/dr] --> E
    C[能量產生 dL/dr] --> E
    D[能量搬運 dT/dr] --> E
    F[物態方程與不透明度] --> E
    E --> G[與觀測比較: L, Teff, 半徑, 振盪頻率]
```

### Deep Dive 2：太陽的量級估算 Order-of-magnitude Sun
中心壓力估計 \(P_c\sim GM^2/R^4\)：代入 \(M_\odot=1.99\times10^{30}\) kg、\(R_\odot=6.96\times10^8\) m，得 \(P_c\sim1.1\times10^{16}\) Pa，與詳細模型約 \(2.5\times10^{16}\) Pa 同量級。動力學時標 \(\sqrt{R^3/GM}\approx1.6\times10^3\) s，約 27 分鐘。開爾文—亥姆霍茲時標 \(GM^2/(RL)\approx1.0\times10^{15}\) s，約三千萬年——遠短於地球年齡，故太陽不能只靠引力收縮供能，歷史上正是此矛盾推動核能源的發現。核時標：約一成氫可燃、質能轉換效率 0.7%，\(t_{\rm nuc}\sim0.007\times0.1M_\odot c^2/L_\odot\approx1.0\times10^{10}\) 年。

Central pressure estimate \(P_c\sim GM^2/R^4\): substituting \(M_\odot=1.99\times10^{30}\) kg and \(R_\odot=6.96\times10^8\) m gives \(P_c\sim1.1\times10^{16}\) Pa, the same order of magnitude as the roughly \(2.5\times10^{16}\) Pa of detailed models. The dynamical timescale \(\sqrt{R^3/GM}\approx1.6\times10^3\) s is about 27 minutes. The Kelvin–Helmholtz timescale \(GM^2/(RL)\approx1.0\times10^{15}\) s is about thirty million years — far shorter than the age of the Earth, so the Sun cannot be powered by gravitational contraction alone, and historically it was precisely this contradiction that drove the discovery of the nuclear energy source. Nuclear timescale: about a tenth of the hydrogen is burnable and the mass–energy conversion efficiency is 0.7%, so \(t_{\rm nuc}\sim0.007\times0.1M_\odot c^2/L_\odot\approx1.0\times10^{10}\) years.

```mermaid
timeline
    title 太陽型恆星一生
    原恆星收縮 : 林忠四郎軌跡下降
    主序 : 核心氫燃燒約100億年
    紅巨星 : 殼層燃燒與包層膨脹
    氦閃與水平支 : 核心氦燃燒
    漸近巨星支 : 雙殼層燃燒與脈動
    行星狀星雲與白矮星 : 冷卻數十億年
```

### Deep Dive 3：對流與包層 Convection and envelopes
輻射梯度 \(\nabla_{\rm rad}=3\kappa LP/(16\pi a c G M T^4)\)（\(a\) 為輻射常數）與絕熱梯度比較：理想單原子氣體 \(\nabla_{\rm ad}=0.4\)，電離區因能量用於電離而降至約 0.1，故氫、氦電離區易對流。太陽對流包層底約在 \(0.71R_\odot\)，星震學可精確定位。對流同時搬運能量、混合成分、產生磁場（發電機效應）與表面顆粒組織，是恆星物理最活躍的前沿之一。

The radiative gradient \(\nabla_{\rm rad}=3\kappa LP/(16\pi a c G M T^4)\) (where \(a\) is the radiation constant) is compared with the adiabatic gradient: for an ideal monatomic gas \(\nabla_{\rm ad}=0.4\), while in ionisation zones it falls to about 0.1 because energy is used for ionisation, so the hydrogen and helium ionisation zones convect readily. The base of the Sun's convective envelope is at about \(0.71R_\odot\), which asteroseismology can locate precisely. Convection simultaneously transports energy, mixes composition, generates magnetic fields (the dynamo effect) and surface granulation, and is one of the most active frontiers in stellar physics.

```mermaid
sequenceDiagram
    participant C as 核心 Core
    participant R as 輻射區 Radiative zone
    participant V as 對流區 Convective zone
    participant S as 表面 Surface
    C->>R: 核能以伽馬光子釋放
    R->>V: 光子隨機行走擴散
    V->>S: 熱氣團上升搬運
    S->>S: 以 Teff 輻射至太空
```

### Deep Dive 4：演化終點與緻密殘骸 Endpoints and remnants
低中質量恆星拋出包層，留下碳氧白矮星，靠電子簡併壓支撐；質量上限即錢德拉塞卡極限，對 \(\mu_e=2\) 成分約 \(1.44\,M_\odot\)（原文寫 1.46 為舊近似，本版修正）。大質量恆星核心坍縮成中子星，靠中子簡併與核力支撐，上限約 \(2\)–\(3\,M_\odot\)（依物態方程而定）；再重則形成黑洞。Ia 型超新星多源於白矮星吸積或併合達臨界質量後碳爆燃，Phillips（1993）關係把峰值光度與光變曲線衰減率聯繫，使其成為宇宙學距離指標。

Low- and intermediate-mass stars eject their envelopes and leave carbon–oxygen white dwarfs, supported by electron degeneracy pressure; the mass upper limit is the Chandrasekhar limit, about \(1.44\,M_\odot\) for a composition with \(\mu_e=2\) (the 1.46 written in the source is an older approximation, corrected in this version). The cores of massive stars collapse into neutron stars, supported by neutron degeneracy and nuclear forces, with an upper limit of about \(2\)–\(3\,M_\odot\) (depending on the equation of state); heavier still, they form black holes. Type Ia supernovae mostly arise from a white dwarf that, after reaching a critical mass by accretion or merger, undergoes carbon deflagration, and the Phillips (1993) relation links peak luminosity with the light-curve decline rate, making them cosmological distance indicators.

$$M_{\rm Ch}\approx1.44\left(\frac{2}{\mu_e}\right)^2 M_\odot,\qquad L_{\rm Edd}=\frac{4\pi G M m_p c}{\sigma_T}$$

太陽質量恆星的愛丁頓光度約 \(1.3\times10^{31}\) W，約 \(3.3\times10^4L_\odot\)，遠高於太陽實際光度，故輻射壓對太陽可忽略，對大質量恆星則主導。

The Eddington luminosity of a solar-mass star is about \(1.3\times10^{31}\) W, roughly \(3.3\times10^4L_\odot\), far above the Sun's actual output; radiation pressure is negligible for the Sun but dominant for massive stars.

```mermaid
flowchart LR
    A[初始質量] --> B{約小於8太陽質量?}
    B -- 是 --> C[紅巨星與AGB]
    C --> D[白矮星]
    B -- 否 --> E[核心坍縮超新星]
    E --> F{殘骸質量}
    F -- 較輕 --> G[中子星]
    F -- 較重 --> H[黑洞]
```

### Deep Dive 5：觀測如何約束模型 Observations constrain models
光譜給 \(T_{\rm eff}\)（連續譜與電離平衡）、\(\log g\)（譜線壓力致寬）、[Fe/H]（鐵線強度）；視差給距離與光度；星震學給內部聲速剖面，太陽中微子直接探測核心反應率。模型須同時擬合這些獨立約束，任何一項不符都暴露物理缺失——例如早期太陽中微子虧缺最終由中微子振盪解釋，而非太陽模型錯誤，顯示跨領域約束的力量。

Spectra give \(T_{\rm eff}\) from continuum and ionisation balance, \(\log g\) from pressure broadening, [Fe/H] from iron-line strengths; parallax gives distance and luminosity; asteroseismology probes sound-speed profiles; solar neutrinos measure core reaction rates directly. A model must fit these independent constraints simultaneously, and any one mismatch exposes missing physics — for example, the early solar-neutrino deficit was ultimately explained by neutrino oscillation rather than by an error in the solar model, showing the power of cross-disciplinary constraints.

```mermaid
mindmap
  root((恆星觀測))
    光譜
      有效溫度
      表面重力
      金屬豐度
    測光
      光度
      光變曲線
    星震學
      聲速剖面
      對流區底
    中微子
      核心反應率
    干涉測量
      角直徑
      半徑
```

---

## 5. 十條編號詳解 Numbered Solutions

### 詳解 1：質量上下限
下限約 \(0.08\,M_\odot\)：質量更小者核心溫度達不到穩定氫燃燒所需約 \(4\times10^6\) K，成為褐矮星，只靠收縮與氘燃燒短暫發光。上限無單一硬數字：輻射壓佔比隨質量上升，接近愛丁頓光度時包層不穩定、質量損失劇增，觀測上最重恆星約 \(150\)–\(200\,M_\odot\) 量級，且受形成環境與金屬豐度影響。原文「150」應理解為觀測量級而非定律。

Lower limit about \(0.08\,M_\odot\): for anything less massive, the core temperature cannot reach the roughly \(4\times10^6\) K needed for stable hydrogen burning, and it becomes a brown dwarf, shining only briefly by contraction and deuterium burning. No single hard upper limit exists: radiation pressure grows with mass, envelopes near the Eddington luminosity destabilise and lose mass rapidly; the heaviest observed stars are of order \(150\)–\(200\,M_\odot\), depending on environment and metallicity. The source's 150 is an observed scale, not a law.

### 詳解 2：主序壽命標度
可用燃料約正比於 \(M\)，光度近似 \(L\propto M^{3.5}\)，故 \(t\propto M/L\propto M^{-2.5}\)。以太陽 \(10^{10}\) 年為錨：\(2M_\odot\) 恆星約 \(10^{10}/2^{2.5}\approx1.8\times10^9\) 年；\(10M_\odot\) 約 \(3.2\times10^7\) 年。標度在低質量端因完全對流、燃料比例更高而偏離，須用詳細模型。

Fuel scales as \(M\), luminosity roughly as \(M^{3.5}\), so \(t\propto M^{-2.5}\). Taking the Sun's \(10^{10}\) years as the anchor: a \(2M_\odot\) star lasts about \(10^{10}/2^{2.5}\approx1.8\times10^9\) years, \(10M_\odot\) about \(3.2\times10^7\) years. Fully convective low-mass stars burn a larger fuel fraction and deviate; detailed models are needed there.

### 詳解 3：林忠四郎軌跡
完全對流原恆星的表面溫度由氫電離與不透明度決定，約維持在數千 K 近乎不變；收縮時半徑減小，由 \(L=4\pi R^2\sigma T_{\rm eff}^4\) 光度隨 \(R^2\) 下降，故在赫羅圖上近垂直下落。待核心升溫、輻射區形成，軌跡才轉向主序。

A fully convective protostar's surface temperature is set by hydrogen ionisation and opacity, staying almost unchanged at a few thousand K; as it contracts, \(L=4\pi R^2\sigma T_{\rm eff}^4\) falls as \(R^2\), so the track drops nearly vertically on the H–R diagram. Once the core heats and a radiative zone forms, the track turns toward the main sequence.

### 詳解 4：太陽恆溫器
核心溫度微升使核反應率上升、壓力增加、核心膨脹做功而降溫，反之亦然，負反饋穩定燃燒。光子由核心擴散至表面需約 \(10^5\) 年量級，進一步平滑短期波動。太陽光度在地質時間仍緩慢上升（主序演化），與短期穩定並不矛盾。

A slight core temperature rise accelerates reactions, raises pressure, expands and cools the core, and vice versa — negative feedback stabilises burning. Photons take of order \(10^5\) years to diffuse out, smoothing short fluctuations. Solar luminosity still rises slowly over geological time through main-sequence evolution, consistent with short-term stability.

### 詳解 5：質量—光度關係
同系標度：流體靜力平衡給 \(P_c\propto M^2/R^4\)，理想氣體給 \(T_c\propto M/R\)，輻射擴散給 \(L\propto R^4T_c^4/(\kappa M)\)。取電子散射不透明度近常數，得 \(L\propto M^3\)；取 Kramers 不透明度 \(\kappa\propto\rho T^{-3.5}\)，得更陡的約 \(M^{5.5}\)。觀測主序約 \(L\propto M^{3.5}\) 居其間，反映不透明度隨條件變化。

Homology: hydrostatic balance gives \(P_c\propto M^2/R^4\), ideal gas \(T_c\propto M/R\), radiative diffusion \(L\propto R^4T_c^4/(\kappa M)\). Electron-scattering opacity, nearly constant, yields \(L\propto M^3\); Kramers opacity \(\kappa\propto\rho T^{-3.5}\) yields about \(M^{5.5}\). The observed main sequence near \(M^{3.5}\) lies between, reflecting opacity variation.

### 詳解 6：史瓦西判據圖像
想像一氣團被推升並絕熱膨脹降溫。若環境溫度隨高度下降得比氣團快（輻射梯度陡），氣團仍比新環境熱、密度低，浮力使其繼續上升——對流。若環境梯度平緩，氣團變得比環境冷而沉回——穩定分層。判據本質是浮力穩定性判據。

Push a parcel up; it expands and cools adiabatically. If the environment cools faster with height (steep radiative gradient), the parcel stays hotter and less dense than its new surroundings and buoyancy keeps it rising: convection. If the environmental gradient is shallow, the parcel becomes colder and sinks back: stable stratification. The criterion is buoyancy stability.

### 詳解 7：溫度指數 \(n\)
帶電粒子反應須穿透庫侖勢壘，穿透率對能量極敏感，與麥克斯韋尾端摺積後形成 Gamow 峰。pp 反應電荷低，\(n\approx4\)；CNO 中質子撞碳、氮核電荷高，勢壘陡峭，\(n\approx16\)–\(20\)。故 CNO 能量產生高度集中於核心最熱處，促成對流核心。

Charged-particle reactions must penetrate the Coulomb barrier, and the penetration probability is extremely sensitive to energy; folded with the Maxwellian tail, this forms the Gamow peak. Low-charge pp reactions give \(n\approx4\); protons striking carbon and nitrogen nuclei face steeper barriers, \(n\approx16\)–\(20\). CNO generation therefore concentrates in the hottest core, driving a convective core.

### 詳解 8：殘骸分野
分野由核心質量與物態方程決定：電子簡併壓支撐至 \(1.44\,M_\odot\)；中子簡併加核斥力支撐至約 \(2\)–\(3\,M_\odot\)，確切上限取決於高密度物態方程，是核物理與引力波觀測的共同前沿；超過則無已知壓力可抗衡廣義相對論引力，形成黑洞。

Core mass and equation of state decide: electron degeneracy supports up to \(1.44\,M_\odot\); neutron degeneracy plus nuclear repulsion to about \(2\)–\(3\,M_\odot\), the exact cap depending on the high-density equation of state, a shared frontier of nuclear physics and gravitational-wave observations; beyond that no known pressure resists general-relativistic gravity and a black hole forms.

### 詳解 9：Ia 型超新星標準化
Ia 型爆發的鎳-56 產量決定峰值光度，也決定光變曲線寬度：鎳多則更亮、衰減較慢。Phillips（1993）關係量化此相關，經光變曲線形狀與顏色校正後，Ia 型超新星距離精度達百分之幾，成為發現宇宙加速膨脹的關鍵工具。

Nickel-56 yield sets both peak luminosity and light-curve width: more nickel means brighter and slower-declining. The Phillips (1993) relation quantifies this; after shape and colour correction, Type Ia distances reach few-percent precision and enabled discovery of cosmic acceleration.

### 詳解 10：光譜定參數
\(T_{\rm eff}\) 由連續譜形狀與不同電離態譜線比（Saha 方程）定；\(\log g\) 由譜線翼的壓力致寬（Stark 與范德華致寬）定；[Fe/H] 由鐵線等值寬度與模型大氣比較定。三者耦合，現代做法以模型光譜網格同時擬合整段光譜，並以視差、干涉半徑等獨立量交叉驗證。

\(T_{\rm eff}\) comes from continuum shape and ionisation ratios via the Saha equation; \(\log g\) from the pressure broadening of spectral-line wings (Stark and van der Waals broadening); [Fe/H] from iron-line equivalent widths against model atmospheres. The three couple, so modern work fits whole spectra against model grids and cross-checks with parallax and interferometric radii.

---

## 6. 狀態圖與檢查清單

```mermaid
stateDiagram-v2
    [*] --> 原恆星
    原恆星 --> 主序: 氫燃燒點火
    主序 --> 紅巨星: 核心氫耗盡
    紅巨星 --> 氦燃燒: 氦閃或平穩點火
    氦燃燒 --> AGB: 核心碳氧形成
    AGB --> 白矮星: 包層拋出
    主序 --> 超新星: 大質量核心坍縮
    超新星 --> 中子星
    超新星 --> 黑洞
```

- [ ] 能寫出四條結構方程並解釋每項
  - Can write out the four structure equations and explain each term
- [ ] 能估算太陽中心壓力與三個時標
  - Can estimate the Sun's central pressure and the three timescales
- [ ] 能用史瓦西判據判斷對流區位置
  - Can use the Schwarzschild criterion to judge where the convective zones are
- [ ] 能由質量預測演化終點
  - Can predict the evolutionary endpoint from the mass
- [ ] 能說明光譜如何給出三個大氣參數
  - Can explain how a spectrum gives the three atmospheric parameters

---

## References 參考文獻

- Böhm-Vitense, E. (1958). Über die Wasserstoffkonvektionszone in Sternen. *Zeitschrift für Astrophysik*, 46, 108–143.
- Castor, J. I., Abbott, D. C., & Klein, R. I. (1975). Radiation-driven winds in Of stars. *Astrophysical Journal*, 195, 157–174.
- Chandrasekhar, S. (1939). *An Introduction to the Study of Stellar Structure*. University of Chicago Press.
- Hertzsprung, E. (1911). Über die Verwendung photographischer effektiver Wellenlängen zur Bestimmung von Farbenäquivalenten. *Publikationen des Astrophysikalischen Observatoriums zu Potsdam*, 22, 1–40.
- Kippenhahn, R., Weigert, A., & Weiss, A. (2012). *Stellar Structure and Evolution* (2nd ed.). Springer.
- Phillips, M. M. (1993). The absolute magnitudes of Type Ia supernovae. *Astrophysical Journal*, 413, L105–L108.
- Russell, H. N. (1914). Relations between the spectra and other characteristics of the stars. *Popular Astronomy*, 22, 275–294.
- Salpeter, E. E. (1952). Nuclear reactions in stars. *Annual Review of Nuclear Science*, 2, 41–62.

> 修正紀錄：輻射溫度梯度補回 \(\sigma\)；「Castor-Axelrot」更正為 Castor, Abbott & Klein (1975)；錢德拉塞卡極限更新為約 \(1.44\,M_\odot\)；質量上限改述為觀測量級。


Correction record: restored \(\sigma\) in the radiative gradient; 'Castor-Axelrot' corrected to Castor, Abbott & Klein (1975); Chandrasekhar limit updated to about \(1.44\,M_\odot\); the mass ceiling restated as an observed scale.