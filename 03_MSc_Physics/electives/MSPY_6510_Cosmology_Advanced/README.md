# MSPY 6510 — Advanced Cosmology 高等宇宙學

> MSc Physics Elective｜HKUST MSPY 6510｜Early universe, inflation, CMB, dark matter, dark energy, structure formation
> 早期宇宙、暴脹、宇宙微波背景、暗物質、暗能量與結構形成｜中英對照深度自學檔案

MSc Physics Elective | HKUST MSPY 6510 | Early universe, inflation, CMB, dark matter, dark energy, structure formation. The early universe, inflation, the cosmic microwave background, dark matter, dark energy and structure formation | a Chinese-English in-depth self-study file.

本課的主線不是背誦 $\Lambda$CDM 參數，而是學會一條可檢驗的推理鏈：對稱性決定度規，度規與能動量決定膨脹史，膨脹史決定熱歷史與擾動增長，擾動再留下 CMB、各向異性、重子聲學振盪與星系分佈等化石證據。The discipline is therefore both geometric and statistical: one universe, many correlated observables, and a small parameter set that must survive all of them simultaneously.

The main thread of this course is not memorising $\Lambda$CDM parameters, but learning a testable chain of reasoning: symmetry determines the metric, the metric and the energy-momentum determine the expansion history, the expansion history determines the thermal history and the growth of perturbations, and the perturbations in turn leave fossil evidence such as the CMB, anisotropies, baryon acoustic oscillations and the distribution of galaxies. The discipline is therefore both geometric and statistical: one universe, many correlated observables, and a small parameter set that must survive all of them simultaneously.

學習時要分清三層語言。第一層是背景宇宙學 background cosmology，只談尺度因子 $a(t)$ 與平均密度；第二層是線性擾動 linear perturbations，談 $\delta=\delta\rho/\rho$ 如何增長或振盪；第三層是非線性結構與觀測系統誤差，談暈模型、偏差與巡天選擇效應。混淆三層，是理解 $H_0$ 與 $S_8$ 張力時最常見的錯誤。

When studying, distinguish three layers of language. The first layer is background cosmology, which discusses only the scale factor $a(t)$ and the mean density; the second layer is linear perturbations, which discusses how $\delta=\delta\rho/\rho$ grows or oscillates; the third layer is non-linear structure and observational systematic errors, which discusses the halo model, bias and survey selection effects. Confusing the three layers is the most common error when understanding the $H_0$ and $S_8$ tensions.

---

## 核心心智模型

### 核心心智模型 1：對稱性先於動力學 Symmetry before dynamics

均勻與各向同性不是方便假設，而是把宇宙在最大尺度上壓縮成一個自由度 $a(t)$ 的物理陳述。Friedmann 1922 與 Robertson 1935、Walker 1936 的 FRW 度規寫成：

Homogeneity and isotropy are not convenient assumptions, but a physical statement that compresses the universe on the largest scales into a single degree of freedom, $a(t)$. The FRW metric of Friedmann 1922 and Robertson 1935 and Walker 1936 is written as:

$$ds^2=-dt^2+a(t)^2\left[\frac{dr^2}{1-kr^2}+r^2(d\theta^2+\sin^2\theta\,d\phi^2)\right]$$

其中 $k=0,\pm1$ 分別代表平坦、閉合與開放空間。中文理解：星系不是在靜止舞台上向外飛，而是共動坐標近似不變、物理距離被 $a(t)$ 拉長。Hubble 1929 的紅移—距離關係因此是度規膨脹的低紅移近似，而非普通多普勒效應的全部故事。

Here $k=0,\pm1$ represent flat, closed and open space respectively. In Chinese terms: galaxies are not flying outwards on a static stage; rather, their comoving coordinates remain approximately unchanged and physical distances are stretched by $a(t)$. Hubble's 1929 redshift-distance relation is therefore the low-redshift approximation to metric expansion, not the whole story of an ordinary Doppler effect.

這個模型的可證偽點很清楚：若大尺度各向同性嚴重破壞，CMB 溫度圖、星系計數與距離—紅移關係會在不同方向給出互相矛盾的膨脹率。現有數據支持 FRW 作為背景，但不證明它在暴脹前或奇點附近仍成立。

The falsifiable point of this model is very clear: if large-scale isotropy were severely broken, the CMB temperature map, galaxy counts and the distance-redshift relation would give mutually contradictory expansion rates in different directions. Existing data support FRW as the background, but do not prove that it still holds before inflation or near the singularity.

### 核心心智模型 2：膨脹史由狀態方程記帳 Expansion as bookkeeping

每種成分以 $w=p/\rho$ 標籤。輻射 $w=1/3$、冷物質 $w\simeq0$、宇宙常數 $w=-1$。能量守恆給出 $\rho\propto a^{-3(1+w)}$，所以輻射稀釋最快，物質其次，$\Lambda$ 不稀釋。宇宙史的先後次序，本質上是不同稀釋率的競賽。

Each component is labelled by $w=p/\rho$. Radiation has $w=1/3$, cold matter has $w\simeq0$, and the cosmological constant has $w=-1$. Energy conservation gives $\rho\propto a^{-3(1+w)}$, so radiation dilutes fastest, matter next, and $\Lambda$ does not dilute. The sequence of cosmic history is essentially a competition between different dilution rates.

$$H^2=\frac{8\pi G}{3}\rho-\frac{k}{a^2}+\frac{\Lambda}{3},\qquad \dot\rho+3H(\rho+p)=0$$

第一式是約束方程，第二式是熱力學記帳；兩者加上狀態方程便決定 $a(t)$。輻射主導時 $a\propto t^{1/2}$，物質主導時 $a\propto t^{2/3}$，$\Lambda$ 主導時趨向 $a\propto e^{Ht}$。學生應能由 $w$ 反推時代，而非只記結論。

The first equation is a constraint equation and the second is thermodynamic bookkeeping; together with the equation of state they determine $a(t)$. During radiation domination $a\propto t^{1/2}$, during matter domination $a\propto t^{2/3}$, and during $\Lambda$ domination it tends towards $a\propto e^{Ht}$. Students should be able to infer the era from $w$, rather than merely remembering the conclusion.

### 核心心智模型 3：暴脹把量子漲落拉成經典種子 Inflation stretches quantum seeds

Guth 1981 提出暴脹，Starobinsky 1980 與 Linde 1982 發展慢滾圖像。近似指數膨脹使共動哈伯半徑 $(aH)^{-1}$ 縮小，原本在因果接觸內的小區域被拉到整個可觀測宇宙，從而處理視界、平坦與磁單極子問題。所需 e-fold 數典型為 $N\sim50$–$60$，但精確值依再加熱歷史而定。

Guth proposed inflation in 1981, and Starobinsky in 1980 and Linde in 1982 developed the slow-roll picture. Approximately exponential expansion makes the comoving Hubble radius $(aH)^{-1}$ shrink, so a small region originally in causal contact is stretched to the entire observable universe, thereby addressing the horizon, flatness and magnetic monopole problems. The number of e-folds required is typically $N\sim50$–$60$, but the precise value depends on the reheating history.

更重要的是，暴脹場的量子漲落被拉出哈伯半徑後近似凍結，成為近尺度不變的曲率擾動。今日星系與 CMB 熱斑因此可追溯到極早期真空漲落；這是宇宙學最驚人的尺度跨越：微觀量子不確定性變成百萬秒差距結構的種子。

More importantly, quantum fluctuations of the inflaton field, after being stretched outside the Hubble radius, approximately freeze and become nearly scale-invariant curvature perturbations. Today's galaxies and CMB hot spots can therefore be traced back to vacuum fluctuations in the very early universe; this is cosmology's most astonishing leap of scale: microscopic quantum uncertainty becomes the seed of structures millions of parsecs across.

### 核心心智模型 4：CMB 是聲學物理的化石 CMB as acoustic fossil

重組前，光子與重子耦合為光子—重子流體；引力把流體拉入勢阱，輻射壓把它推出，於是形成聲學振盪。約 $z\simeq1100$、$T\simeq3000$ K 時電子與質子複合，光子退耦，振盪相位被印在溫度各向異性 $\Delta T/T\sim10^{-5}$ 上。

Before recombination, photons and baryons were coupled into a photon-baryon fluid; gravity pulled the fluid into potential wells and radiation pressure pushed it out, thus forming acoustic oscillations. At about $z\simeq1100$ and $T\simeq3000$ K, electrons and protons combined, photons decoupled, and the oscillation phase was imprinted on the temperature anisotropy $\Delta T/T\sim10^{-5}$.

峰的位置測量聲視界與角直徑距離，峰高比例測量重子與冷暗物質密度，阻尼尾測量擴散尺度與 $n_s$，低 $\ell$ 平台保留 Sachs-Wolfe 效應。Planck 2020 的六參數擬合不是「看圖猜數」，而是玻爾茲曼方程把每個參數的指紋分開。

The positions of the peaks measure the sound horizon and the angular-diameter distance, the ratios of the peak heights measure the baryon and cold dark matter densities, the damping tail measures the diffusion scale and $n_s$, and the low-$\ell$ plateau retains the Sachs-Wolfe effect. Planck 2020's six-parameter fit is not 'guessing numbers from a picture', but the Boltzmann equations separating the fingerprint of each parameter.

### 核心心智模型 5：暗部門以引力效應被認識 The dark sector is known gravitationally

暗物質證據來自星系旋轉曲線、星系團動力學、引力透鏡、子彈星系團中質量與重子分離，以及 CMB 要求 $\Omega_{\rm DM}\approx0.27$。暗能量證據來自 Ia 型超新星距離、BAO、CMB 與結構增長共同要求晚期加速，$\Omega_\Lambda\approx0.69$、$w\approx-1$。

Evidence for dark matter comes from galaxy rotation curves, galaxy-cluster dynamics, gravitational lensing, the separation of mass and baryons in the Bullet Cluster, and the CMB requirement $\Omega_{\rm DM}\approx0.27$. Evidence for dark energy comes from Type Ia supernova distances, BAO, the CMB and structure growth jointly requiring late-time acceleration, with $\Omega_\Lambda\approx0.69$ and $w\approx-1$.

心智模型要保留謙遜：我們對暗部門的「成分表」很精確，對其微觀身份卻幾乎無知。$\Lambda$CDM 是極成功的有效理論，不等於終極理論；張力可能來自系統誤差，也可能是新物理入口。

The mental model should retain humility: our 'ingredient list' for the dark sector is very precise, but we are almost entirely ignorant of its microscopic identity. $\Lambda$CDM is an extremely successful effective theory, which does not make it the ultimate theory; the tensions may come from systematic errors, or they may be an entrance to new physics.

```mermaid
flowchart LR
    A[對稱性 Symmetry] --> B[FRW 度規 Metric]
    B --> C[膨脹史 Expansion history]
    C --> D[熱歷史 Thermal history]
    D --> E[擾動 Perturbations]
    E --> F[CMB 與 BAO]
    E --> G[星系與透鏡 LSS]
    F --> H[參數推斷 Inference]
    G --> H
    H --> I{一致? Consistent?}
    I -->|否 No| J[系統誤差或新物理]
    I -->|是 Yes| K[LambdaCDM 有效模型]
```

---

## 根本分歧

### 根本分歧 1：單場慢滾是否足夠 Single-field slow-roll versus alternatives

單場慢滾以一個勢 $V(\phi)$ 預測 $n_s$ 與張量標量比 $r$，並滿足一致性關係 $r=-8n_t$。Starobinsky $R^2$ 與 Higgs 暴脹預測 $r\approx0.003$；簡單 $\phi^2$ 混沌暴脹給 $r\approx0.13$，已被 $r<0.06$ 的限制強烈壓制。觀測 $n_s=0.965\pm0.004$ 支持慢滾偏離精確尺度不變。

Single-field slow-roll uses one potential $V(\phi)$ to predict $n_s$ and the tensor-to-scalar ratio $r$, and satisfies the consistency relation $r=-8n_t$. Starobinsky $R^2$ and Higgs inflation predict $r\approx0.003$; simple $\phi^2$ chaotic inflation gives $r\approx0.13$, which has already been strongly suppressed by the limit $r<0.06$. The observed $n_s=0.965\pm0.004$ supports slow-roll's departure from exact scale invariance.

多場、混合、自然暴脹與軸子單值模型可產生譜特徵、非高斯性或等曲率擾動，自由度更高、預測更弱。分歧核心不是「暴脹有沒有發生」的一句口號，而是數據能否選出微觀機制。原初 B 模、非高斯性 $f_{\rm NL}$ 與譜跑動將是裁決工具。

Multi-field, hybrid, natural inflation and axion monodromy models can produce spectral features, non-Gaussianity or isocurvature perturbations, with more degrees of freedom and weaker predictions. The core of the disagreement is not the slogan 'did inflation happen or not', but whether the data can select the microscopic mechanism. Primordial B modes, non-Gaussianity $f_{\rm NL}$ and spectral running will be the adjudicating tools.

| 路線 Approach | 典型預測 Prediction | 主要風險 Risk |
|---|---|---|
| 單場慢滾 Single-field | 平滑譜、$r=16\epsilon$ | 勢的起源未明 |
| 多場 Multi-field | 特徵、等曲率、非高斯 | 參數過多 |
| 替代早期宇宙 Alternatives | 不同 $n_s,r$ 關係 | 難同時解視界與擾動 |

### 根本分歧 2：暗物質是粒子、場，還是引力修正 Dark matter identity

WIMP 熱凍結給出「奇蹟」：弱尺度湮滅截面 $\langle\sigma v\rangle\approx3\times10^{-26}\ {\rm cm^3\,s^{-1}}$ 自然留下 $\Omega_\chi h^2\approx0.12$。但 LHC 未見超對稱粒子，直接探測如 XENON、LUX、PandaX 把自旋無關截面壓到約 $10^{-46}$–$10^{-47}\ {\rm cm^2}$ 量級，簡單 WIMP 空間被擠壓。

Thermal WIMP freeze-out gives a 'miracle': a weak-scale annihilation cross section $\langle\sigma v\rangle\approx3\times10^{-26}\ {\rm cm^3\,s^{-1}}$ naturally leaves $\Omega_\chi h^2\approx0.12$. But the LHC has not seen supersymmetric particles, and direct detection experiments such as XENON, LUX and PandaX have pushed the spin-independent cross section down to the order of about $10^{-46}$–$10^{-47}\ {\rm cm^2}$, squeezing the space for simple WIMPs.

軸子質量可低至 $10^{-6}$ eV 量級，以失準機制產生冷暗物質；keV 惰性中微子屬溫暗物質，會抑制小尺度結構；原初黑洞在 $10^{-16}$–$10^{2}M_\odot$ 的部分窗口仍受微透鏡與吸積限制；模糊暗物質 $m\sim10^{-22}$ eV 則在星系尺度呈現波動行為。修正引力要在星系、星系團、CMB 與透鏡四個尺度同時成功，難度遠高於解釋單條旋轉曲線。

The axion mass can be as low as the order of $10^{-6}$ eV, producing cold dark matter through the misalignment mechanism; keV sterile neutrinos are warm dark matter and would suppress small-scale structure; primordial black holes in part of the $10^{-16}$–$10^{2}M_\odot$ window are still constrained by microlensing and accretion; fuzzy dark matter with $m\sim10^{-22}$ eV shows wave-like behaviour on galaxy scales. Modified gravity must succeed simultaneously on the four scales of galaxies, galaxy clusters, the CMB and lensing, which is far harder than explaining a single rotation curve.

### 根本分歧 3：$\Lambda$、動力學暗能量與張力 Lambda versus dynamics and tensions

宇宙常數只有一個數，卻擬合絕大多數數據；問題是其能量密度 $\rho_\Lambda\approx10^{-47}\ {\rm GeV^4}$ 遠小於量子場論朴素估計，且與物質密度今日同量級的巧合未解。精質 quintessence 給 $w>-1$，幻影 phantom 給 $w<-1$ 並帶來未來奇點與不穩定性，quintom 讓 $w$ 穿越 $-1$ 但需精細調節。

The cosmological constant is only one number, yet it fits the vast majority of the data; the problem is that its energy density $\rho_\Lambda\approx10^{-47}\ {\rm GeV^4}$ is far smaller than the naive quantum-field-theory estimate, and the coincidence that it is of the same order as the matter density today is unresolved. Quintessence gives $w>-1$, phantom gives $w<-1$ and brings a future singularity and instabilities, and quintom lets $w$ cross $-1$ but requires fine tuning.

$H_0$ 張力把分歧量化：SH0ES 本地距離階梯約 $73.2\pm1.3$ km s$^{-1}$ Mpc$^{-1}$，Planck CMB 推斷 $67.4\pm0.5$，差異約 $5\sigma$。$S_8$ 方面 Planck 的 $\sigma_8\approx0.81$ 高於 KiDS 等弱透鏡約 $0.76$，約 $3\sigma$。早期暗能量可提高 CMB 推斷的 $H_0$，卻可能惡化 $S_8$；這說明「解一個張力」必須接受全數據集審判。

The $H_0$ tension quantifies the disagreement: the SH0ES local distance ladder gives about $73.2\pm1.3$ km s$^{-1}$ Mpc$^{-1}$, while the Planck CMB inference gives $67.4\pm0.5$, a difference of about $5\sigma$. For $S_8$, Planck's $\sigma_8\approx0.81$ is higher than weak-lensing values of about $0.76$ from KiDS and others, at about $3\sigma$. Early dark energy can raise the CMB-inferred $H_0$ but may worsen $S_8$; this shows that 'solving one tension' must face judgement by the full data set.

```mermaid
graph TD
    A[根本分歧 Disagreements] --> B[暴脹機制 Inflation]
    A --> C[暗物質身份 Dark matter]
    A --> D[暗能量本質 Dark energy]
    B --> B1[n_s 與 r]
    B --> B2[非高斯性 fNL]
    C --> C1[WIMP 與軸子]
    C --> C2[原初黑洞與溫暗物質]
    D --> D1[w 等於 -1?]
    D --> D2[H0 與 S8 張力]
```

---

## 深度理解：10 問

1. 如何由愛因斯坦方程與 FRW 度規導出 Friedmann 方程，並解釋曲率項的符號？
   How is the Friedmann equation derived from the Einstein equation and the FRW metric, and how is the sign of the curvature term explained?
2. 平坦問題為何要求早期 $|\Omega-1|$ 極小？暴脹如何逆轉其增長？
   Why does the flatness problem require $|\Omega-1|$ to be extremely small at early times? How does inflation reverse its growth?
3. 視界問題的定量版本是甚麼？共動哈伯半徑在暴脹與輻射時代如何變化？
   What is the quantitative version of the horizon problem? How does the comoving Hubble radius change during inflation and during the radiation era?
4. 慢滾參數 $\epsilon,\eta$ 如何決定 $n_s$、$r$ 與暴脹能量尺度？
   How do the slow-roll parameters $\epsilon,\eta$ determine $n_s$, $r$ and the inflationary energy scale?
5. CMB 聲學峰的位置與高度分別測量哪些參數？Sachs-Wolfe 平台為何在低 $\ell$？
   Which parameters do the positions and heights of the CMB acoustic peaks measure respectively? Why is the Sachs-Wolfe plateau at low $\ell$?
6. $\Lambda$CDM 六參數為何足以擬合 CMB、BAO 與超新星？簡併方向在哪裏？
   Why are the six $\Lambda$CDM parameters sufficient to fit the CMB, BAO and supernovae? Where are the degeneracy directions?
7. 中微子退耦為何給出 $T_\nu=(4/11)^{1/3}T_\gamma$ 與 $N_{\rm eff}\approx3.046$？
   Why does neutrino decoupling give $T_\nu=(4/11)^{1/3}T_\gamma$ and $N_{\rm eff}\approx3.046$?
8. BAO 如何成為標準尺？它測量的是 $H(z)$、角直徑距離，還是兩者？
   How does BAO become a standard ruler? Does it measure $H(z)$, the angular-diameter distance, or both?
9. $H_0$ 張力可能來自早期宇宙、晚期宇宙，還是距離階梯系統誤差？如何分辨？
   Could the $H_0$ tension come from the early universe, the late universe, or systematic errors in the distance ladder? How can these be distinguished?
10. 若未來測得 $r=0.01$，對暴脹勢、能量尺度與量子引力有甚麼含義？
   If $r=0.01$ is measured in the future, what would that imply for the inflationary potential, the energy scale and quantum gravity?

---

## Deep Dive 1：宇宙學基礎 Cosmological foundations

FRW 度規的共動距離、光度距離與角直徑距離不可混用。紅移由 $1+z=a_0/a_e$ 定義；光子能量紅移與到達率時間膨脹各貢獻一個 $(1+z)^{-1}$，故光度距離含 $(1+z)$ 因子。角直徑距離在高紅移可非單調，這是膨脹宇宙幾何的直接後果。

The comoving distance, luminosity distance and angular-diameter distance in the FRW metric must not be used interchangeably. Redshift is defined by $1+z=a_0/a_e$; photon-energy redshift and arrival-rate time dilation each contribute one factor of $(1+z)^{-1}$, so the luminosity distance contains a $(1+z)$ factor. The angular-diameter distance can be non-monotonic at high redshift, which is a direct consequence of the geometry of an expanding universe.

臨界密度 $\rho_c=3H^2/(8\pi G)\approx10^{-29}\ {\rm g\,cm^{-3}}$ 只是今日哈伯率定義的標尺。$\Omega_i=\rho_i/\rho_c$ 的總和與曲率相連：$\Omega_{\rm tot}-1=k/(aH)^2$。Planck 給出空間近乎平坦，$|\Omega_k|$ 在千分之幾量級；這不證明 $k$ 精確為零，只限制曲率半徑遠大於哈伯尺度。

The critical density $\rho_c=3H^2/(8\pi G)\approx10^{-29}\ {\rm g\,cm^{-3}}$ is only a scale defined by today's Hubble rate. The sum of $\Omega_i=\rho_i/\rho_c$ is connected with curvature: $\Omega_{\rm tot}-1=k/(aH)^2$. Planck gives space that is nearly flat, with $|\Omega_k|$ at the level of a few parts in a thousand; this does not prove that $k$ is exactly zero, it only restricts the curvature radius to be far larger than the Hubble scale.

加速方程揭示壓力也產生引力：

The acceleration equation reveals that pressure also produces gravity:

$$\frac{\ddot a}{a}=-\frac{4\pi G}{3}(\rho+3p)+\frac{\Lambda}{3}$$

所以負壓不是反引力魔法，而是廣義相對論中能動量張量的必然結果。當 $w<-1/3$ 且該成分主導，膨脹加速。中文要點：宇宙學常數可寫成幾何項 $\Lambda g_{\mu\nu}$，也可寫成 $w=-1$ 流體；兩者在背景層面等價，微觀解釋完全不同。

So negative pressure is not anti-gravity magic, but an inevitable result of the energy-momentum tensor in general relativity. When $w<-1/3$ and that component dominates, the expansion accelerates. The key point in Chinese: the cosmological constant can be written as a geometric term $\Lambda g_{\mu\nu}$, or as a $w=-1$ fluid; the two are equivalent at the background level, but their microscopic interpretations are completely different.

熱歷史由溫度—時間關係串連。輻射時代 $H\sim T^2/M_{\rm Pl}$，弱作用退耦在 MeV、核合成在約 $0.1$ MeV、重組在 $0.3$ eV。每一事件都留下豐度或譜形證據，宇宙學因此是可由實驗室核物理校準的歷史科學。

The thermal history is linked together by the temperature-time relation. In the radiation era $H\sim T^2/M_{\rm Pl}$, weak-interaction decoupling occurs at MeV, nucleosynthesis at about $0.1$ MeV, and recombination at $0.3$ eV. Each event leaves evidence in abundances or spectral shapes, so cosmology is a historical science that can be calibrated by laboratory nuclear physics.

```mermaid
timeline
    title 宇宙史 Cosmic history
    暴脹 Inflation : 指數膨脹與擾動種子
    再加熱 Reheating : 暴脹能量轉為輻射
    核合成 BBN : 輕元素豐度
    重組 Recombination : CMB 釋放 z 約 1100
    再電離 Reionization : 首批恆星與類星體
    暗能量主導 Lambda era : 晚期加速
```

## Deep Dive 2：暴脹 Inflation

慢滾條件要求勢平坦且曲率小：

The slow-roll conditions require the potential to be flat and its curvature to be small:

$$\epsilon=\frac{M_{\rm Pl}^2}{2}\left(\frac{V'}{V}\right)^2\ll1,\qquad \eta=M_{\rm Pl}^2\frac{V''}{V},\quad |\eta|\ll1$$

e-fold 數 $N=\int Hdt\simeq\int V/(M_{\rm Pl}^2V')\,d\phi$。$N$ 不是普適常數：再加熱溫度與狀態方程改變可觀測模式離開哈伯半徑的時間，故同一模型在不同再加熱假設下預測的 $n_s,r$ 會沿軌跡移動。

The number of e-folds is $N=\int Hdt\simeq\int V/(M_{\rm Pl}^2V')\,d\phi$. $N$ is not a universal constant: the reheating temperature and equation of state change the time at which observable modes leave the Hubble radius, so the $n_s,r$ predicted by the same model under different reheating assumptions move along a trajectory.

標量與張量功率譜為：

The scalar and tensor power spectra are:

$$\mathcal P_{\mathcal R}=\frac{H^2}{8\pi^2M_{\rm Pl}^2\epsilon},\qquad \mathcal P_t=\frac{2H^2}{\pi^2M_{\rm Pl}^2},\qquad r=16\epsilon$$

觀測振幅 $A_s\approx2.1\times10^{-9}$ 把 $H^2/\epsilon$ 固定；$r$ 再把 $H$ 本身固定。$V^{1/4}\sim(r/0.01)^{1/4}\times10^{16}$ GeV 說明原初引力波探測實際上在測量大統一尺度的膨脹率。Lyth 界限進一步把 $r$ 與場位移 $\Delta\phi$ 連起，觸及有效場論的量子引力修正問題。

The observed amplitude $A_s\approx2.1\times10^{-9}$ fixes $H^2/\epsilon$; $r$ then fixes $H$ itself. $V^{1/4}\sim(r/0.01)^{1/4}\times10^{16}$ GeV shows that detecting primordial gravitational waves is in fact measuring the expansion rate at the grand-unification scale. The Lyth bound further connects $r$ with the field displacement $\Delta\phi$, touching on the problem of quantum-gravity corrections in effective field theory.

暴脹結束後再加熱把真空能轉成粒子浴；若耦合太弱，宇宙會太冷而無法核合成，若產生過多重粒子或拓撲缺陷，又會破壞豐度。暴脹理論的完整性因此包括退出與再加熱，而非只有指數膨脹一段。

After inflation ends, reheating converts vacuum energy into a bath of particles; if the coupling is too weak, the universe will be too cold for nucleosynthesis, and if too many heavy particles or topological defects are produced, the abundances will be spoiled. The completeness of inflationary theory therefore includes exit and reheating, not only the segment of exponential expansion.

## Deep Dive 3：CMB 物理 CMB physics

溫度各向異性展開為球諧係數 $a_{\ell m}$，角功率譜 $C_\ell=\langle|a_{\ell m}|^2\rangle$。第一聲學峰在 $\ell\sim220$，對應聲視界 $r_s\approx145$ Mpc 投影到最後散射面。峰間距主要測量幾何，奇偶峰高比測量重子負載，第三峰高度對冷暗物質密度敏感。

Temperature anisotropy is expanded in spherical-harmonic coefficients $a_{\ell m}$, with angular power spectrum $C_\ell=\langle|a_{\ell m}|^2\rangle$. The first acoustic peak is at $\ell\sim220$, corresponding to the sound horizon $r_s\approx145$ Mpc projected onto the last-scattering surface. The peak spacing mainly measures geometry, the odd-even peak-height ratio measures baryon loading, and the height of the third peak is sensitive to the cold dark matter density.

Sachs-Wolfe 效應可寫成 $\Delta T/T\simeq\Phi/3$ 加上積分項；光子爬出勢阱損失能量，但產生它的時鐘變慢部分抵消，淨因子是 $1/3$ 而非 $1$。晚期 $\Lambda$ 使勢阱衰減，產生積分 Sachs-Wolfe 效應，聯繫 CMB 與大尺度結構交叉相關。

The Sachs-Wolfe effect can be written as $\Delta T/T\simeq\Phi/3$ plus an integrated term; photons climbing out of a potential well lose energy, but the slowing of the clock that produced them partly cancels this, so the net factor is $1/3$ rather than $1$. At late times $\Lambda$ makes potential wells decay, producing the integrated Sachs-Wolfe effect, which connects the CMB with cross-correlations with large-scale structure.

Silk 阻尼來自光子在重組前隨機行走抹平小尺度擾動，給出 $\ell>1000$ 的指數下降。偏振 E 模由四極各向異性散射產生，B 模則可來自原初引力波或透鏡把 E 模扭曲；分離兩者需要去透鏡 delensing。CMB 科學的前沿已從溫度峰轉向偏振、透鏡重建與前景分離。

Silk damping comes from photons random-walking before recombination and smoothing out small-scale perturbations, giving an exponential fall at $\ell>1000$. Polarisation E modes are produced by scattering of quadrupole anisotropy, while B modes can come from primordial gravitational waves or from lensing twisting E modes; separating the two requires delensing. The frontier of CMB science has already moved from temperature peaks to polarisation, lensing reconstruction and foreground separation.

| Planck 2020 參數 Parameter | 數值 Value | 物理意義 Meaning |
|---|---:|---|
| $H_0$ | $67.4\pm0.5$ km s$^{-1}$ Mpc$^{-1}$ | 今日膨脹率推斷 |
| $\Omega_b h^2$ | $0.0224\pm0.0001$ | 重子密度 |
| $\Omega_c h^2$ | $0.120\pm0.001$ | 冷暗物質密度 |
| $n_s$ | $0.965\pm0.004$ | 原初譜傾斜 |
| $\tau$ | $0.054\pm0.007$ | 再電離光深 |
| $10^9A_s$ | $2.10\pm0.03$ | 擾動振幅 |

```mermaid
flowchart TD
    A[原初擾動 Primordial] --> B[光子重子流體 Photon-baryon fluid]
    B --> C[聲學振盪 Acoustic oscillations]
    C --> D[重組 Recombination]
    D --> E[溫度峰 Temperature peaks]
    D --> F[E 模偏振 Polarization]
    E --> G[幾何與密度 Geometry and densities]
    F --> H[再電離與引力波 Reionization and tensors]
```

## Deep Dive 4：暗物質 Dark matter

旋轉曲線平坦意味 $v^2=GM(<r)/r$ 近似常數，故 $M(<r)\propto r$，遠超可見盤的質量分佈。星系團的 X 射線溫度、星系速度彌散與透鏡質量給出一致的質量—光度比。子彈星系團中，透鏡質量峰與發出 X 射線的熱氣體分離，強烈反駁「質量只是未見重子」的簡單圖像。

A flat rotation curve means $v^2=GM(<r)/r$ is approximately constant, so $M(<r)\propto r$, far exceeding the mass distribution of the visible disc. Galaxy-cluster X-ray temperatures, galaxy velocity dispersions and lensing masses give a consistent mass-to-light ratio. In the Bullet Cluster, the lensing mass peak is separated from the hot gas emitting X-rays, strongly refuting the simple picture that 'the mass is just unseen baryons'.

熱 WIMP 的遺跡密度由玻爾茲曼方程決定：膨脹率追上湮滅率 $n\langle\sigma v\rangle$ 時凍結。公式 $\Omega_\chi h^2\approx3\times10^{-27}/\langle\sigma v\rangle$（單位 ${\rm cm^3\,s^{-1}}$）顯示截面越大、遺跡越少。直接探測測量的是核反衝截面，與湮滅截面相關但不相同，模型依賴性不可忽略。

The relic density of a thermal WIMP is determined by the Boltzmann equation: freeze-out occurs when the expansion rate catches up with the annihilation rate $n\langle\sigma v\rangle$. The formula $\Omega_\chi h^2\approx3\times10^{-27}/\langle\sigma v\rangle$ (in units of ${\rm cm^3\,s^{-1}}$) shows that the larger the cross section, the smaller the relic abundance. Direct detection measures the nuclear-recoil cross section, which is related to but not the same as the annihilation cross section, and the model dependence cannot be ignored.

小尺度結構是冷、溫、模糊暗物質的戰場。冷暗物質預測大量子暈與尖銳中心密度；觀測的矮星系計數、核心—尖點與太大大問題可能由重子反饋解釋，也可能指向自相互作用或波動暗物質。判別需要同時模擬重子物理，否則會把天體物理誤認為粒子物理。

Small-scale structure is the battlefield of cold, warm and fuzzy dark matter. Cold dark matter predicts large numbers of subhaloes and sharp central densities; the observed dwarf-galaxy counts, the core-cusp problem and the too-big-to-fail problem may be explained by baryonic feedback, or may point to self-interacting or wave-like dark matter. Discriminating between these requires simulating baryonic physics at the same time, otherwise astrophysics will be mistaken for particle physics.

```mermaid
graph LR
    A[暗物質證據 Evidence] --> B[旋轉曲線 Rotation]
    A --> C[星系團與透鏡 Clusters and lensing]
    A --> D[CMB 峰高 CMB peaks]
    A --> E[結構增長 Growth]
    B --> F[非重子 Non-baryonic]
    C --> F
    D --> F
    E --> F
    F --> G[WIMP / 軸子 / PBH / 其他]
```

## Deep Dive 5：暗能量、BAO 與張力 Dark energy, BAO and tensions

BAO 是聲視界在星系相關函數留下的峰，尺度約 $150$ Mpc。橫向 BAO 測量角直徑距離，徑向 BAO 測量 $H(z)$；兩者結合打破 $\Omega_m$ 與 $w$ 的簡併。超新星給相對光度距離，CMB 給高紅移錨點，BAO 在中間紅移把膨脹史縫合。

BAO is the peak left by the sound horizon in the galaxy correlation function, with a scale of about $150$ Mpc. Transverse BAO measures the angular-diameter distance and radial BAO measures $H(z)$; combining the two breaks the degeneracy between $\Omega_m$ and $w$. Supernovae give relative luminosity distances, the CMB gives a high-redshift anchor, and BAO stitches together the expansion history at intermediate redshifts.

增長率 $f=d\ln\delta/d\ln a\approx\Omega_m(z)^{0.55}$ 把背景與擾動分開。修正引力可保持相同 $H(z)$ 卻改變增長；紅移空間畸變與弱透鏡因此是檢驗廣義相對論的宇宙學實驗室。$S_8=\sigma_8\sqrt{\Omega_m/0.3}$ 正是為壓縮透鏡簡併而設計的組合。

The growth rate $f=d\ln\delta/d\ln a\approx\Omega_m(z)^{0.55}$ separates the background from the perturbations. Modified gravity can keep the same $H(z)$ yet change the growth; redshift-space distortions and weak lensing are therefore a cosmological laboratory for testing general relativity. $S_8=\sigma_8\sqrt{\Omega_m/0.3}$ is precisely a combination designed to compress the lensing degeneracy.

$H_0$ 張力的可能解分三類：本地距離階梯系統誤差、晚期新物理改變低紅移距離、早期新物理縮小聲視界。第三類最受關注，因為 CMB 測量的是 $\theta_s=r_s/D_A$；若早期暗能量令 $r_s$ 變小，推斷的 $H_0$ 便上升。代價是可能改變物質密度與增長，必須面對 BAO 與透鏡數據。

Possible solutions to the $H_0$ tension fall into three classes: systematic errors in the local distance ladder, late-time new physics changing low-redshift distances, and early-time new physics shrinking the sound horizon. The third class receives the most attention, because the CMB measures $\theta_s=r_s/D_A$; if early dark energy makes $r_s$ smaller, the inferred $H_0$ rises. The cost is that it may change the matter density and growth, and it must face the BAO and lensing data.

科學態度上，$5\sigma$ 不是自動宣佈新物理；它表示在既定誤差模型下不一致。宇宙學的成熟，正在於把系統誤差、盲分析與跨探針一致性當作物理本身的一部分。

As a matter of scientific attitude, $5\sigma$ is not an automatic announcement of new physics; it means inconsistency under the assumed error model. The maturity of cosmology lies precisely in treating systematic errors, blind analysis and cross-probe consistency as part of the physics itself.

```mermaid
flowchart LR
    A[CMB 聲視界 Sound horizon] --> D[距離階梯 Distance ladder]
    B[BAO 標準尺 Standard ruler] --> D
    C[超新星 Supernovae] --> D
    D --> E[H0 推斷 Inference]
    E --> F{本地與早期一致?}
    F -->|否| G[早期暗能量或系統誤差]
    F -->|是| H[LambdaCDM 通過檢驗]
```

---

## 詳解 1：Friedmann 方程推導

把 FRW 度規代入愛因斯坦方程 $G_{\mu\nu}=8\pi GT_{\mu\nu}$，完美流體 $T^\mu{}_\nu={\rm diag}(-\rho,p,p,p)$。時間—時間分量給 $H^2=(8\pi G/3)\rho-k/a^2$；空間分量給加速方程。曲率項像有效能量密度 $\rho_k\propto a^{-2}$，正曲率 $k=+1$ 減少膨脹率，負曲率增加。中文檢查：量綱上 $H^2$ 與 $G\rho$ 同為時間$^{-2}$，$k/a^2$ 亦然（取 $c=1$）。

Substituting the FRW metric into the Einstein equation $G_{\mu\nu}=8\pi GT_{\mu\nu}$, with a perfect fluid $T^\mu{}_\nu={\rm diag}(-\rho,p,p,p)$, the time-time component gives $H^2=(8\pi G/3)\rho-k/a^2$ and the spatial components give the acceleration equation. The curvature term behaves like an effective energy density $\rho_k\propto a^{-2}$; positive curvature $k=+1$ reduces the expansion rate and negative curvature increases it. A check in Chinese: dimensionally, $H^2$ and $G\rho$ are both time$^{-2}$, and so is $k/a^2$ (taking $c=1$).

## 詳解 2：平坦問題

由 $\Omega-1=k/(aH)^2$，物質時代 $aH\propto a^{-1/2}$，故 $|\Omega-1|\propto a$ 增長；輻射時代增長更快。今日 $|\Omega-1|$ 至多千分之幾，倒推到普朗克時期需約 $10^{-60}$ 量級的初始精細調節。暴脹時 $H$ 近常數、$a$ 指數增長，$|\Omega-1|\propto e^{-2N}$ 被壓低，平坦成為吸引子而非巧合。

From $\Omega-1=k/(aH)^2$, in the matter era $aH\propto a^{-1/2}$, so $|\Omega-1|\propto a$ grows; in the radiation era it grows even faster. Today $|\Omega-1|$ is at most a few parts in a thousand, and extrapolating back to the Planck era requires initial fine tuning at about the $10^{-60}$ level. During inflation $H$ is nearly constant and $a$ grows exponentially, so $|\Omega-1|\propto e^{-2N}$ is suppressed and flatness becomes an attractor rather than a coincidence.

## 詳解 3：視界問題

標準熱大爆炸中，最後散射面上相隔大角度的區域在重組時並無因果接觸，溫度卻相同至 $10^{-5}$。暴脹使共動哈伯半徑 $(aH)^{-1}$ 縮小：今日可觀測宇宙來自暴脹前一個已熱平衡的小斑塊。暴脹後 $(aH)^{-1}$ 重新增長，模式依序重入哈伯半徑。關鍵量不是物理哈伯半徑 $H^{-1}$，而是共動版本。

In the standard hot Big Bang, regions on the last-scattering surface separated by large angles were not in causal contact at recombination, yet their temperatures agree to $10^{-5}$. Inflation makes the comoving Hubble radius $(aH)^{-1}$ shrink: today's observable universe comes from a small patch that was already in thermal equilibrium before inflation. After inflation $(aH)^{-1}$ grows again, and modes re-enter the Hubble radius in sequence. The key quantity is not the physical Hubble radius $H^{-1}$, but its comoving version.

## 詳解 4：慢滾譜

曲率擾動在哈伯穿越時 $\mathcal P_{\mathcal R}=H^2/(8\pi^2M_{\rm Pl}^2\epsilon)$。對 $\ln k$ 微分並用 $d\ln k\simeq Hdt$，得原文採用的 $n_s-1=6\epsilon-2\eta$ 約定形式（符號依 $\eta$ 定義，須在計算前聲明）。$n_s=0.965$ 表示大尺度功率略高。$r=16\epsilon$ 把張量振幅與慢滾速度直接相連。

At Hubble crossing the curvature perturbation is $\mathcal P_{\mathcal R}=H^2/(8\pi^2M_{\rm Pl}^2\epsilon)$. Differentiating with respect to $\ln k$ and using $d\ln k\simeq Hdt$ gives the form $n_s-1=6\epsilon-2\eta$ in the convention adopted in the original text (the sign depends on the definition of $\eta$ and must be declared before calculating). $n_s=0.965$ means the power on large scales is slightly higher. $r=16\epsilon$ directly connects the tensor amplitude with the slow-roll speed.

## 詳解 5：CMB 峰與 Sachs-Wolfe

低 $\ell$ 由原初勢的 Sachs-Wolfe 效應主導，形成平台；中 $\ell$ 的峰是重組瞬間聲學振盪的相位快照；高 $\ell$ 被 Silk 擴散阻尼。第一峰 $\ell\sim220$ 給出聲視界角尺度，峰高奇偶差給重子密度，整體振幅與 $\tau$ 簡併。偏振可打破簡併，因為再電離在低 $\ell$ E 模留下凸起。

Low $\ell$ is dominated by the Sachs-Wolfe effect of the primordial potential, forming a plateau; the peaks at intermediate $\ell$ are a phase snapshot of the acoustic oscillations at the instant of recombination; high $\ell$ is damped by Silk diffusion. The first peak at $\ell\sim220$ gives the angular scale of the sound horizon, the odd-even peak-height difference gives the baryon density, and the overall amplitude is degenerate with $\tau$. Polarisation can break the degeneracy, because reionisation leaves a bump in the low-$\ell$ E modes.

## 詳解 6：六參數 $\Lambda$CDM

六參數 $\Omega_bh^2,\Omega_ch^2,\theta_s,\tau,n_s,A_s$ 分別控制重子、暗物質、幾何、再電離、原初傾斜與振幅。CMB 固定多數組合，BAO 與超新星固定晚期幾何，透鏡固定增長；$\chi^2/{\rm dof}\approx1$ 表示在誤差內成功。簡併仍存在，例如 $A_s$ 與 $\tau$、$\Omega_m$ 與 $H_0$，故需多探針聯合。

The six parameters $\Omega_bh^2,\Omega_ch^2,\theta_s,\tau,n_s,A_s$ control baryons, dark matter, geometry, reionisation, the primordial tilt and the amplitude respectively. The CMB fixes most combinations, BAO and supernovae fix the late-time geometry, and lensing fixes the growth; $\chi^2/{\rm dof}\approx1$ means success within the errors. Degeneracies still exist, for example between $A_s$ and $\tau$ and between $\Omega_m$ and $H_0$, so joint multi-probe analysis is needed.

## 詳解 7：中微子溫度

中微子在 $T\sim$ MeV 退耦，之後電子—正電子湮滅只加熱光子。熵守恆給光子溫度提升 $(11/4)^{1/3}$，故 $T_\nu=(4/11)^{1/3}T_\gamma\approx1.95$ K。非瞬時退耦與 QED 修正使 $N_{\rm eff}=3.046$ 而非整數 3；CMB 與 BBN 對此的測量檢驗早期宇宙粒子內容。

Neutrinos decouple at $T\sim$ MeV, after which electron-positron annihilation heats only the photons. Entropy conservation raises the photon temperature by $(11/4)^{1/3}$, so $T_\nu=(4/11)^{1/3}T_\gamma\approx1.95$ K. Non-instantaneous decoupling and QED corrections make $N_{\rm eff}=3.046$ rather than the integer 3; CMB and BBN measurements of this test the particle content of the early universe.

## 詳解 8：BAO 標準尺

重組時聲波走過的共動距離 $r_s\approx150$ Mpc 被凍結在物質分佈中，星系對分離在此尺度有過剩。橫向角尺度給 $D_A(z)$，徑向紅移間隔給 $H(z)$。BAO 的威力在於尺度可由早期物理校準、位置可由晚期巡天測量，連接兩個時代。

The comoving distance travelled by sound waves by recombination, $r_s\approx150$ Mpc, is frozen into the matter distribution, and galaxy-pair separations show an excess at this scale. The transverse angular scale gives $D_A(z)$ and the radial redshift interval gives $H(z)$. The power of BAO is that its scale can be calibrated by early-universe physics and its position measured by late-time surveys, connecting the two eras.

## 詳解 9：$H_0$ 張力

本地階梯由造父變星、TRGB 等校準 Ia 超新星，得約 $73$；CMB 由聲視界角尺度與 $\Lambda$CDM 外推得 $67.4$。分辨方法包括獨立距離指標、引力波標準汽笛、強透鏡時間延遲，以及檢查早期解是否破壞 BAO 與增長。若多條獨立本地路線一致而早期路線自洽，張力更像新物理。

The local ladder uses Cepheid variables, the TRGB and other calibrators for Type Ia supernovae, giving about $73$; the CMB, through the angular scale of the sound horizon and $\Lambda$CDM extrapolation, gives $67.4$. Ways to distinguish the possibilities include independent distance indicators, gravitational-wave standard sirens, strong-lensing time delays, and checking whether an early-time solution spoils BAO and growth. If several independent local routes agree while the early-time route is self-consistent, the tension looks more like new physics.

## 詳解 10：張量標量比

$r=\mathcal P_t/\mathcal P_{\mathcal R}=16\epsilon$，現有限制 $r<0.06$。若測得 $r=0.01$，暴脹能量尺度約 $10^{16}$ GeV，場位移達普朗克量級，單場模型面臨 Lyth 界限與量子引力修正問題；同時原初 B 模將成為暴脹量子引力波的直接證據。未測得則壓低大場模型， favor 高原勢如 Starobinsky 模型。

$r=\mathcal P_t/\mathcal P_{\mathcal R}=16\epsilon$, with the current limit $r<0.06$. If $r=0.01$ were measured, the inflationary energy scale would be about $10^{16}$ GeV and the field displacement would reach the Planck order, so single-field models would face the Lyth bound and quantum-gravity correction problems; at the same time, primordial B modes would become direct evidence for inflationary quantum gravitational waves. A non-detection would instead suppress large-field models and favour plateau potentials such as the Starobinsky model.

---

## 總結與自學路線 Summary and study route

五個心智模型合起來是一句話：對稱性給舞台，狀態方程給歷史，暴脹給種子，CMB 與 BAO 給化石，暗部門給未解問題。Five models, one chain of inference. 進階學習應親手用 CLASS 或 CAMB 改變六參數，觀察 $C_\ell$ 與物質功率譜如何移動，再用公開似然做一次 MCMC；只讀結論而不摸參數簡併，無法真正理解精度宇宙學。

The five mental models together form one sentence: symmetry gives the stage, the equation of state gives the history, inflation gives the seeds, the CMB and BAO give the fossils, and the dark sector gives the unsolved problems. Five models, one chain of inference. For advanced study, one should personally use CLASS or CAMB to change the six parameters, observe how $C_\ell$ and the matter power spectrum move, and then run an MCMC with a public likelihood; reading only the conclusions without touching the parameter degeneracies cannot truly give an understanding of precision cosmology.

## References 參考文獻

建議閱讀：Baumann (2022)《Cosmology》、Dodelson and Schmidt (2020)《Modern Cosmology》、Weinberg (2008)《Cosmology》；原始文獻可追 Friedmann (1922)、Guth (1981)、Starobinsky (1980)、Planck (2020)。工具練習：計算不同 $w$ 的 $a(t)$、畫 $|\Omega-1|$ 演化、由 $r_s$ 估計第一峰 $\ell$、比較 $H_0$ 兩條路線的誤差預算。

Recommended reading: Baumann (2022), Cosmology; Dodelson and Schmidt (2020), Modern Cosmology; Weinberg (2008), Cosmology; for the original literature one can trace Friedmann (1922), Guth (1981), Starobinsky (1980) and Planck (2020). Tool exercises: calculate $a(t)$ for different values of $w$, plot the evolution of $|\Omega-1|$, estimate the first-peak $\ell$ from $r_s$, and compare the error budgets of the two routes to $H_0$.

最後提醒：宇宙學參數會隨數據更新，教材中的數值應標明來源與年份。保留原文事實的同時，把每個數字理解為「在某模型與數據集下的推斷」，正是高等宇宙學與科普敘事的分界。

A final reminder: cosmological parameters will be updated as the data improve, and the values in teaching materials should state their source and year. While preserving the facts of the original text, understanding each number as 'an inference under a certain model and data set' is precisely the dividing line between advanced cosmology and popular-science narrative.

---

## 附錄 A：量級推算工作坊 Order-of-magnitude workshop

以下練習把抽象參數變成可檢查的數字，建議逐項手算並寫明單位與假設。

The following exercises turn abstract parameters into checkable numbers; it is recommended to calculate each one by hand and to state the units and assumptions clearly.

### A1 哈伯時間與哈伯距離

取 $H_0=67.4$ km s$^{-1}$ Mpc$^{-1}$，哈伯時間 $H_0^{-1}$ 約 $14.5$ Gyr，
哈伯距離 $c/H_0$ 約 $4.45$ Gpc。宇宙年齡約 $13.8$ Gyr，小於哈伯時間，
因為物質時代膨脹減速、晚期才加速，積分 $\int da/(aH)$ 不等於 $H_0^{-1}$。
中文檢查：年齡是整段膨脹史的積分，不是今日速率的簡單倒數。

Taking $H_0=67.4$ km s$^{-1}$ Mpc$^{-1}$, the Hubble time $H_0^{-1}$ is about $14.5$ Gyr and the Hubble distance $c/H_0$ is about $4.45$ Gpc. The age of the universe is about $13.8$ Gyr, less than the Hubble time, because expansion decelerated in the matter era and only accelerated at late times, so the integral $\int da/(aH)$ is not equal to $H_0^{-1}$. A check in Chinese: the age is the integral over the whole expansion history, not the simple reciprocal of today's rate.

### A2 聲視界與第一峰

聲視界 $r_s\approx145$ Mpc，最後散射面共動距離約 $14$ Gpc，
角尺度 $\theta_s\approx r_s/D_C\approx0.0104$ rad，
對應 $\ell\approx\pi/\theta_s\approx300$ 量級；
精確峰位 $\ell\sim220$ 需計入驅動效應與投影因子。
此估算說明峰位主要由幾何決定，而非由原初譜形狀決定。

The sound horizon is $r_s\approx145$ Mpc and the comoving distance to the last-scattering surface is about $14$ Gpc, so the angular scale is $\theta_s\approx r_s/D_C\approx0.0104$ rad, corresponding to $\ell\approx\pi/\theta_s\approx300$ in order of magnitude; the precise peak position $\ell\sim220$ requires including driving effects and projection factors. This estimate shows that the peak position is mainly determined by geometry, not by the shape of the primordial spectrum.

### A3 暴脹能量尺度

由 $r<0.06$ 與 $V^{1/4}\sim(r/0.01)^{1/4}\times10^{16}$ GeV，
得 $V^{1/4}\lesssim1.6\times10^{16}$ GeV。
若未來上限推進到 $r<0.001$，能量尺度上限降至約 $5.6\times10^{15}$ GeV，
大場模型將受更強壓制。注意此關係假設單場慢滾與標準再加熱。

From $r<0.06$ and $V^{1/4}\sim(r/0.01)^{1/4}\times10^{16}$ GeV, one obtains $V^{1/4}\lesssim1.6\times10^{16}$ GeV. If a future limit is pushed to $r<0.001$, the upper limit on the energy scale falls to about $5.6\times10^{15}$ GeV, and large-field models will be more strongly suppressed. Note that this relation assumes single-field slow-roll and standard reheating.

### A4 暗物質凍結估算

取 $\langle\sigma v\rangle=3\times10^{-26}\ {\rm cm^3\,s^{-1}}$，
遺跡公式給 $\Omega_\chi h^2\approx0.1$，與觀測 $0.12$ 同量級。
若截面大十倍，遺跡密度小十倍；若粒子質量改變而耦合固定，
截面與凍結溫度同時改變，不能只改一個參數。
這正是 WIMP 奇蹟既吸引人又需要完整模型計算的原因。

Taking $\langle\sigma v\rangle=3\times10^{-26}\ {\rm cm^3\,s^{-1}}$, the relic formula gives $\Omega_\chi h^2\approx0.1$, of the same order as the observed $0.12$. If the cross section were ten times larger, the relic density would be ten times smaller; if the particle mass changes while the coupling is held fixed, the cross section and the freeze-out temperature change together, so one cannot change only one parameter. This is precisely why the WIMP miracle is both attractive and in need of a complete model calculation.

### A5 中微子遺跡密度

$\Omega_\nu h^2=\sum m_\nu/93.14\ {\rm eV}$。
若 $\sum m_\nu=0.06$ eV（正常排序最低量級），
$\Omega_\nu h^2\approx6.4\times10^{-4}$，遠小於冷暗物質 $0.12$。
中微子因此不是主要暗物質，但其自由流仍可在小尺度留下可測抑制。

$\Omega_\nu h^2=\sum m_\nu/93.14\ {\rm eV}$. If $\sum m_\nu=0.06$ eV (the minimum order for normal ordering), then $\Omega_\nu h^2\approx6.4\times10^{-4}$, far smaller than the cold dark matter value of $0.12$. Neutrinos are therefore not the main dark matter, but their free streaming can still leave a measurable suppression on small scales.

## 附錄 B：常見誤解與修正 Common pitfalls

- 誤解：紅移只是退行速度。修正：宇宙學紅移由尺度因子比定義，
  高紅移時退行速度語言失效。
  Misconception: redshift is just a recession velocity. Correction: cosmological redshift is defined by the ratio of scale factors, and the language of recession velocity breaks down at high redshift.
- 誤解：宇宙有中心與邊緣。修正：FRW 模型無特殊中心，
  可觀測宇宙以觀測者為中心只是光錐定義。
  Misconception: the universe has a centre and an edge. Correction: the FRW model has no special centre; the observable universe being centred on the observer is only a definition from the light cone.
- 誤解：暗能量是排斥力。修正：負壓在廣義相對論中經 $\rho+3p$ 產生加速，
  不需要新力。
  Misconception: dark energy is a repulsive force. Correction: negative pressure produces acceleration in general relativity through $\rho+3p$; no new force is needed.
- 誤解：CMB 溫度斑是星系照片。修正：它是重組時光子—重子流體的聲學快照，
  與今日結構經增長與投影相連。
  Misconception: CMB temperature spots are photographs of galaxies. Correction: they are an acoustic snapshot of the photon-baryon fluid at recombination, connected to today's structure through growth and projection.
- 誤解：$\Omega$ 總和精確等於一已被證明。修正：數據只限制曲率很小，
  精確平坦是暴脹預測與模型假設。
  Misconception: it has been proved that the sum of $\Omega$ is exactly equal to one. Correction: the data only restrict the curvature to be very small; exact flatness is an inflationary prediction and a model assumption.
- 誤解：$H_0$ 張力等於 $\Lambda$CDM 已被推翻。修正：張力指出不一致，
  來源可能是系統誤差、早期或晚期新物理，需跨探針裁決。
  Misconception: the $H_0$ tension means $\Lambda$CDM has been overturned. Correction: a tension points to an inconsistency whose source may be systematic errors or early- or late-time new physics, and cross-probe adjudication is needed.

## 附錄 C：自學檢查表 Study checklist

1. 能否由 $w$ 寫出 $\rho(a)$ 與 $a(t)$，並指出主導時代？
   Can you write down $\rho(a)$ and $a(t)$ from $w$ and identify the dominant era?
2. 能否解釋共動哈伯半徑在暴脹、輻射、物質與 $\Lambda$ 時代的增減？
   Can you explain how the comoving Hubble radius increases or decreases in the inflationary, radiation, matter and $\Lambda$ eras?
3. 能否由 $n_s$ 與 $r$ 反推 $\epsilon$ 與 $\eta$ 的量級？
   Can you infer the orders of magnitude of $\epsilon$ and $\eta$ from $n_s$ and $r$?
4. 能否說出 CMB 五個峰特徵各自測量的參數？
   Can you state which parameter each of the five CMB peak features measures?
5. 能否比較 WIMP、軸子、原初黑洞的產生機制與探測方法？
   Can you compare the production mechanisms and detection methods for WIMPs, axions and primordial black holes?
6. 能否以 $r_s$ 說明 BAO 如何同時測量距離與 $H(z)$？
   Can you use $r_s$ to explain how BAO measures both distance and $H(z)$?
7. 能否寫出 $H_0$ 張力的三類解及其代價？
   Can you write down the three classes of solutions to the $H_0$ tension and their costs?
8. 能否用 CLASS 或 CAMB 改變一個參數並預測 $C_\ell$ 的移動方向？
   Can you use CLASS or CAMB to change one parameter and predict the direction in which $C_\ell$ moves?

完成以上八項後，再進入玻爾茲曼層級方程與似然分析，
便能把本課的心智模型轉化為可操作的研究技能。

After completing the eight items above, proceeding to the Boltzmann hierarchy equations and likelihood analysis will turn this course's mental models into operational research skills.

## 雙語關鍵概念表 Bilingual Key Concepts

| 中文 | English | Note |
|---|---|---|
| 尺度因子 | scale factor | Background cosmology discusses only the scale factor and the mean density. |
| 線性擾動 | linear perturbations | The density contrast grows or oscillates. |
| 暴脹 | inflation | Approximately exponential expansion stretches a small region originally in causal contact to the entire observable universe. |
| 宇宙微波背景 | cosmic microwave background | The acoustic oscillation phase was imprinted on the temperature anisotropy at recombination. |
| 聲視界 | sound horizon | The positions of the peaks measure the sound horizon and the angular-diameter distance. |
| 重子聲學振盪 | baryon acoustic oscillations | Transverse BAO measures the angular-diameter distance and radial BAO measures the expansion rate. |
| 暗物質 | dark matter | Evidence comes from galaxy rotation curves, gravitational lensing and the CMB. |
| 暗能量 | dark energy | Type Ia supernova distances, BAO, the CMB and structure growth jointly require late-time acceleration. |
