# PHYS 4071 — Big Bang Cosmology and Inflation 大爆炸宇宙學與暴脹

> **HKUST PHYS_4071_Big_Bang_Cosmology_Inflation | advanced, requires full undergrad physics + math maturity**
> **Bilingual 深度自學檔案 · 中英對照**
> 本課程以廣義相對論的 FLRW 度規為骨架，追蹤宇宙由熱緻密早期膨脹冷卻至今的歷史：暴脹設定初始條件，核合成產生輕元素，複合釋放宇宙微波背景，結構形成把微小漲落放大為星系。學生須能用弗里德曼方程計算膨脹史，用熱力學估算各時代的溫度與時間，並把 CMB 各向異性、重子聲學振盪與超新星距離等觀測連回宇宙學參數。This course uses the FLRW metric of general relativity to trace the universe from a hot dense beginning through inflation, nucleosynthesis, recombination and structure formation, connecting CMB anisotropies, baryon acoustic oscillations and supernova distances to cosmological parameters.

---

## 一、核心心智模型 Core Mental Models

### 模型 1：宇宙學原理與 FLRW 度規 — The cosmological principle and FLRW geometry
大尺度上宇宙均勻且各向同性，這一假設把時空幾何壓縮為單一尺度因子 a(t) 與空間曲率 k；所有距離隨 a(t) 縮放，紅移 z 由發射與接收時尺度因子之比決定。Friedmann 1922 與 Lemaître 1927 先後得到膨脹解，Hubble 1929 以星系紅移-距離關係給出觀測證據，Penzias 1965 與 Wilson 發現的微波背景則證明宇宙曾處於熱平衡。On large scales the universe is homogeneous and isotropic, reducing geometry to one scale factor a(t) plus curvature. Friedmann 1922 and Lemaître 1927 found expanding solutions, Hubble 1929 supplied the redshift-distance relation, and Penzias 1965 with Wilson found the relic microwave background.

$$ds^2=-c^2dt^2+a(t)^2\left[\frac{dr^2}{1-kr^2}+r^2d\Omega^2\right],\qquad 1+z=\frac{a(t_0)}{a(t_e)}$$

理解紅移不是普通多普勒效應至關重要：光子波長隨空間本身拉伸，能量密度因此按 a⁻⁴ 稀釋（數密度 a⁻³ 加單光子能量 a⁻¹）。共動座標把膨脹「除掉」，使星系近似靜止；物理距離、光度距離與角直徑距離在高紅移處彼此分岔，這正是宇宙學距離階梯必須小心定義的原因。Redshift is stretching of space itself, so radiation density dilutes as a⁻⁴. Comoving coordinates divide out expansion, while luminosity and angular-diameter distances diverge at high redshift and must be defined carefully.

### 模型 2：弗里德曼方程是宇宙的能量預算 — Friedmann equations as cosmic energy budget
把 FLRW 度規代入愛因斯坦場方程，得到膨脹率由總能量密度與曲率決定、加速度由密度加三倍壓強決定兩條方程；物態方程參數 w=p/(ρc²) 區分輻射（1/3）、物質（0）與宇宙學常數（−1）。哪種成分主導，a(t) 就按相應冪律演化，宇宙年齡、視界大小與結構增長率全部由此推出。Inserting FLRW into Einstein's equations gives expansion rate from total density and acceleration from density plus pressure; the equation-of-state parameter w separates radiation, matter and cosmological constant, each imposing its own power-law era.

$$H^2\equiv\left(\frac{\dot a}{a}\right)^2=\frac{8\pi G}{3}\rho-\frac{kc^2}{a^2}+\frac{\Lambda c^2}{3},\qquad \frac{\ddot a}{a}=-\frac{4\pi G}{3}\left(\rho+\frac{3p}{c^2}\right)+\frac{\Lambda c^2}{3}$$

臨界密度 ρ_c=3H²/(8πG) 是平坦宇宙的門檻，密度參數 Ω 之和與 1 的差別量度曲率。現今觀測給出 Ω_m≈0.31、Ω_Λ≈0.69、曲率接近零，哈勃常數 H₀≈67–73 km/s/Mpc 的「哈勃張力」則是早期與晚期量度之間的未解不一致。The critical density defines flatness; today Ω_m ≈ 0.31 and Ω_Λ ≈ 0.69 with near-zero curvature, while the Hubble tension between early- and late-universe H₀ values remains unresolved.

### 模型 3：熱歷史是時間-溫度對照表 — Thermal history as a time-temperature ledger
膨脹即冷卻：輻射溫度 T∝1/a，輻射主導期時間與溫度滿足 t∝T⁻²，於是每個物理過程都有對應的宇宙時刻——電弱相變、夸克-強子相變、中微子退耦、核合成、複合。反應率 Γ 與膨脹率 H 的比較決定某物種是否維持熱平衡，Γ<H 時「凍結」，其殘餘豐度成為化石證據，暗物質熱殘餘與輕元素豐度都用同一邏輯計算。Expansion is cooling, T ∝ 1/a, so every process has a cosmic timestamp. Comparing reaction rate Γ with expansion rate H decides equilibrium versus freeze-out; relic abundances of dark matter and light elements follow the same logic.

$$T\propto\frac{1}{a},\qquad t\approx0.74\,\text{s}\left(\frac{1\,\text{MeV}}{k_BT}\right)^2\left(\frac{10.75}{g_*}\right)^{1/2},\qquad \Gamma\gtrsim H\ \text{equilibrium}$$

這張對照表的威力在於跨尺度一致性：實驗室核反應截面預測的氘、氦-4 與鋰-7 豐度，必須與天文觀測及 CMB 推出的重子密度同時吻合；鋰問題（預測比觀測高約三倍）至今未解，提醒我們熱歷史的細節仍有缺口。Laboratory nuclear cross sections must simultaneously match observed deuterium, helium-4 and lithium-7 plus the CMB baryon density; the lithium discrepancy, a factor of about three, shows the ledger still has gaps.

### 模型 4：暴脹把初始條件變成動力學結果 — Inflation turns initial conditions into dynamics
暴脹假設早期宇宙經歷近指數膨脹，標量場（暴脹子）沿平坦勢緩慢滾動，負壓驅動加速膨脹。Guth 1981 提出暴脹解決視界與平坦問題，Linde 1982 與 Albrecht 1982 等人發展慢滾模型；暴脹把可觀測宇宙拉自一個因果連通小區，解釋 CMB 溫度均勻，把曲率壓向零，並把量子漲落拉伸為近尺度不變的原初擾動譜。Inflation posits near-exponential early expansion driven by a slowly rolling scalar field. Guth 1981 introduced it for the horizon and flatness problems; Linde 1982 and Albrecht 1982 developed slow-roll models that also stretch quantum fluctuations into a near scale-invariant spectrum.

$$H^2\approx\frac{V(\phi)}{3M_{\text{Pl}}^2},\qquad \epsilon=\frac{M_{\text{Pl}}^2}{2}\left(\frac{V'}{V}\right)^2\ll1,\qquad n_s-1\approx-6\epsilon+2\eta$$

慢滾參數 ε、η 預測譜指數 n_s 與張量-標量比 r，Planck 衛星量得 n_s≈0.965，與慢滾預言一致且排除嚴格尺度不變；原初引力波產生的 B 模偏振尚未確證，r 的上限不斷收緊，成為篩選暴脹勢形狀的主要觀測槓桿。Slow-roll parameters predict n_s and the tensor-to-scalar ratio r; Planck measured n_s ≈ 0.965, while primordial B-mode polarisation remains undetected and r limits keep tightening.

### 模型 5：結構形成是引力放大微小漲落 — Structure formation amplifies tiny fluctuations
CMB 溫度漲落只有約 10⁻⁵，今日星系卻是高度非線性的結構；線性擾動理論顯示物質密度對比在物質主導期隨 a 增長，暗物質先形成勢阱，重子在複合後落入其中。轉移函數編碼輻射壓與自由流動對小尺度的壓制，功率譜 P(k) 的形狀因此同時記錄暴脹初始譜與後續演化。CMB fluctuations are only ~10⁻⁵, yet galaxies are nonlinear; linear theory grows matter contrasts ∝ a during matter domination, dark matter forms potential wells first, and the transfer function encodes small-scale suppression in the power spectrum.

$$\ddot\delta+2H\dot\delta-4\pi G\bar\rho_m\delta=0,\qquad P(k)\propto k^{n_s}T(k)^2$$

重子聲學振盪在星系分佈中留下約 150 Mpc 的特徵尺度，源自複合前光子-重子流體的聲波，成為量度膨脹史的標準尺；弱引力透鏡與星系團計數則從增長率一側約束 Ω_m 與暗能量物態，幾何與增長兩條路線的一致性是 ΛCDM 的核心檢驗。Baryon acoustic oscillations imprint a ~150 Mpc standard ruler; weak lensing and cluster counts constrain growth, and consistency between geometry and growth is the core test of ΛCDM.

---

## 二、根本分歧 Fundamental Disagreements

### 分歧 1：暗能量是宇宙學常數，還是動力學場？ — Cosmological constant or dynamical dark energy?
Riess 1998 與 Perlmutter 1999 的超新星觀測顯示膨脹加速，ΛCDM 以常數 Λ 擬合至今所有數據，但 Λ 的量子場論預期值與觀測相差約 120 個數量級（宇宙學常數問題），且巧合問題追問為何暗能量恰在今日與物質密度相近。動力學場（精質）模型可緩解巧合，卻引入新參數且未獲觀測支持；修正引力則試圖不用暗能量解釋加速，須同時通過太陽系與引力波速度等嚴苛檢驗。Supernova results from Riess 1998 and Perlmutter 1999 revealed acceleration; Λ fits all data but suffers the 120-order-of-magnitude vacuum-energy problem and the coincidence problem. Quintessence and modified gravity alternatives remain unconstrained or tightly limited.

判別路線是精確量度 w(z)：若 w 恆等於 −1，常數圖像勝出；若 w 隨紅移演化或偏離 −1，動力學或修正引力獲得證據。DESI 等巡天以 BAO 量度膨脹史，Euclid 與 Rubin 天文台以透鏡量度增長，兩者組合正把 w 的誤差壓向百分之幾。Measuring w(z) precisely is the discriminator: constant −1 favours Λ, evolution favours dynamics or modified gravity, and DESI, Euclid and Rubin are pushing errors to a few percent.

### 分歧 2：暴脹是正確圖像，還是權宜假設？ — Is inflation right, or a placeholder?
支持者指出暴脹同時解決視界、平坦與磁單極問題，並預言近尺度不變、高斯、絕熱的擾動譜與平坦幾何，全部獲 CMB 證實；批評者指出暴脹勢形狀任意、初始條件仍需假設、永恆暴脹導致多重宇宙與測度問題，使預測變得模糊。彈跳宇宙、弦氣體宇宙學等替代方案試圖不用暴脹產生擾動譜，但各自面對奇點、熵或與觀測擬合的困難。Supporters cite solved horizon, flatness and monopole problems plus confirmed spectral predictions; critics cite arbitrary potentials and multiverse measure problems. Bouncing and string-gas alternatives face their own singularity and fitting difficulties.

可檢驗的判別量包括原初引力波的 r 與譜傾斜、非高斯性參數 f_NL、以及等曲率擾動的比例；單場慢滾預言 f_NL 極小，若未來量到顯著非高斯性，簡單暴脹模型將被排除。Testable discriminators are r, non-Gaussianity f_NL and isocurvature fraction; significant non-Gaussianity would exclude simple single-field slow roll.

### 分歧 3：哈勃張力是新物理，還是系統誤差？ — Hubble tension: new physics or systematics?
CMB 加 ΛCDM 推出的 H₀≈67.4 km/s/Mpc，與造父變星-超新星距離階梯量得的約 73 km/s/Mpc 相差約 5σ。早期暗能量、額外相對論性物種或修正複合物理可縮小聲學視界、抬高早期推論值；晚期路線則質疑距離階梯的校準、塵埃消光或造父變星金屬豐度修正。兩派都主張對方系統誤差被低估，而獨立方法（引力透鏡時間延遲、引力波標準汽笛）正逐步加入仲裁。CMB-inferred H₀ ≈ 67.4 versus distance-ladder ≈ 73 km/s/Mpc is a ~5σ tension. Early dark energy or extra species shrink the sound horizon; ladder critics question calibration. Lensing time delays and gravitational-wave sirens are joining as arbiters.

這場分歧的深層意義是：若張力屬實，標準模型至少一處假設錯誤，可能是暗能量、暗物質或引力本身；若屬系統誤差，則提醒我們跨越宇宙尺度的精密量度何等困難。Either resolution matters: real tension implies new physics, while systematics would underline how hard precision cosmology across cosmic scales is.

---

## 三、深度理解十問 Ten Questions That Distinguish Understanding from Memorisation

1. 為什麼 FLRW 紅移不是多普勒效應？在什麼極限下兩者近似一致，高紅移時預測有何不同？Why is cosmological redshift not a Doppler shift, and where do the two pictures diverge?
2. 輻射、物質與 Λ 主導期 a(t) 的冪律如何由弗里德曼方程與連續性方程推出？Derive a(t) power laws for radiation, matter and Λ eras from Friedmann plus continuity.
3. 視界問題的定量表述是什麼？複合時 CMB 天空兩側相隔多少個因果視界？State the horizon problem quantitatively at recombination.
4. 暴脹如何同時解決平坦與視界問題？需要多少 e-fold，判據如何估算？How does inflation solve flatness and horizon problems, and how many e-folds are needed?
5. CMB 聲學峰的位置與高度分別量度什麼參數？為何第一峰位置給出曲率信息？What do acoustic peak positions and heights measure, and why does the first peak probe curvature?
6. 核合成為何對重子密度敏感？氘豐度如何成為重子密度的「重子計」？Why is nucleosynthesis sensitive to baryon density, and how is deuterium a baryometer?
7. 暗物質為何必須是非重子且冷的？熱暗物質如何被小尺度結構排除？Why must dark matter be non-baryonic and cold?
8. 標準尺（BAO）與標準燭光（超新星）在量度膨脹史上如何互補？How do standard rulers and candles complement each other?
9. 譜指數 n_s 偏離 1 為何是慢滾暴脹的簽名而非缺陷？Why is n_s ≠ 1 a slow-roll signature?
10. 給定一組 H(z) 數據，你如何重建暗能量 w(z) 並評估參數化假設的影響？Given H(z) data, how would you reconstruct w(z) and assess parametrisation bias?


---

## Deep Dive 1：FLRW 幾何與距離量度 — FLRW Geometry and Cosmic Distances

宇宙學距離有多種定義，因為膨脹使歐氏直覺失效：共動距離 χ 由光在膨脹時空中走過的共動路徑給出，物理距離是 aχ，光度距離 d_L=(1+z)χ（平坦情形）決定流量衰減，角直徑距離 d_A=χ/(1+z) 決定視大小，兩者滿足 Etherington 互易關係 d_L=(1+z)²d_A，這是光子數守恆與度規理論的普遍結果，可用觀測檢驗。Cosmic distances split into comoving, luminosity and angular-diameter versions linked by the Etherington relation d_L = (1+z)²d_A, a testable consequence of photon conservation in metric theories.

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Scale factor | 尺度因子 | Cosmic expansion | 所有共動距離的縮放因子 |
| Comoving distance | 共動距離 | Expansion-divided distance | 扣除膨脹後的座標距離 |
| Luminosity distance | 光度距離 | Flux dimming | 決定標準燭光的視亮度 |
| Particle horizon | 粒子視界 | Causal limit | 光自大爆炸以來能走的最遠距離 |

$$\chi=c\int_0^z\frac{dz'}{H(z')},\qquad d_L=(1+z)\chi,\qquad \mu=5\log_{10}\left(\frac{d_L}{10\,\text{pc}}\right)$$

粒子視界決定因果連通範圍，事件視界決定未來永遠看不到的區域；加速膨脹使事件視界有限，遙遠星系的光將永遠無法到達。理解視界是理解視界問題、暴脹動機與暗能量長期後果的共同鑰匙，也是區分「可觀測宇宙」與「整個宇宙」的概念基礎。Particle and event horizons delimit causal contact and future visibility; accelerated expansion makes the event horizon finite, separating the observable universe from the whole.

```mermaid
graph TD
    A[FLRW 度規 Metric] --> B[尺度因子 a(t)]
    B --> C[紅移 z Redshift]
    B --> D[哈勃率 H(z)]
    D --> E[共動距離 χ]
    E --> F[光度距離 dL]
    E --> G[角直徑距離 dA]
    F --> H[超新星標準燭光 Supernovae]
    G --> I[BAO 標準尺 Standard ruler]
```

## Deep Dive 2：早期宇宙熱歷史與核合成 — Thermal History and Nucleosynthesis

宇宙在 1 秒時溫度約 10¹⁰ K，中子與質子經弱相互作用維持平衡；溫度降至約 1 MeV 時弱反應凍結，中子比例固定在約 1/7，隨後中子衰變與核反應競爭，直到約 3 分鐘、溫度約 0.1 MeV 時氘瓶頸打開，輕元素迅速合成為氦-4（質量分數約 25%）、氘、氦-3 與鋰-7。Gamow 1948 等人預言的氦豐度與觀測吻合，是大爆炸模型最早的定量勝利之一。At one second the universe is near 10¹⁰ K; weak freeze-out near 1 MeV fixes the neutron fraction near 1/7, and after the deuterium bottleneck opens near three minutes, light elements form with helium-4 near 25% by mass, as Gamow 1948 anticipated.

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Freeze-out | 凍結 | Reactions stop | 反應率低於膨脹率 |
| Deuterium bottleneck | 氘瓶頸 | Delayed nucleosynthesis | 光子打碎氘延遲合成 |
| Baryon-to-photon ratio | 重子光子比 | η ≈ 6×10⁻¹⁰ | 決定核合成產額的關鍵參數 |
| Recombination | 複合 | Neutral hydrogen forms | z≈1100，CMB 釋放 |

$$Y_p\approx\frac{2(n/p)}{1+(n/p)}\approx0.25,\qquad \eta\equiv\frac{n_b}{n_\gamma}\approx6.1\times10^{-10}$$

中微子在約 1 秒退耦，形成宇宙中微子背景，今日溫度約 1.95 K，尚未直接探測到；其能量密度影響膨脹率，經有效相對論物種數 N_eff 進入 CMB 擬合。複合發生在 z≈1100、溫度約 3000 K，薩哈方程描述電離分數，湯姆孫散射光學深度驟降，光子自由流動至今成為 CMB。Neutrinos decouple near one second leaving a 1.95 K background; recombination at z ≈ 1100 frees photons that form the CMB, with the Saha equation tracking ionisation.

```mermaid
graph TD
    A[熱大爆炸 Hot Big Bang] --> B[夸克-強子相變 QCD transition]
    B --> C[中微子退耦 Neutrino decoupling]
    C --> D[弱凍結 n/p 固定]
    D --> E[核合成 BBN 3分鐘]
    E --> F[物質-輻射相等 Equality]
    F --> G[複合 Recombination z=1100]
    G --> H[CMB 自由流動 Free streaming]
    H --> I[結構形成 Structure]
```

## Deep Dive 3：暴脹動力學與原初擾動 — Inflation Dynamics and Primordial Perturbations

慢滾暴脹把標量場勢能當作近常數真空能，哈勃率近常數，尺度因子近指數增長；場的量子漲落 δφ≈H/2π 在視界穿越時凍結，轉化為曲率擾動 ζ，振幅量度暴脹能量尺度，傾斜 n_s 量度勢的形狀。暴脹結束後場振盪衰變再加熱宇宙，熵產生把暴脹前的遺跡稀釋，標準熱歷史由此開始。Slow-roll inflation treats potential energy as near-constant vacuum energy; quantum fluctuations δφ ≈ H/2π freeze at horizon exit as curvature perturbations whose amplitude sets the inflationary scale and tilt n_s probes the potential shape. Reheating then starts the standard hot history.

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Inflaton | 暴脹子 | Scalar field driving inflation | 驅動加速膨脹的標量場 |
| Slow roll | 慢滾 | Flat potential regime | ε,η≪1 的近指數膨脹 |
| E-fold | e 倍增長 | ln a increment | 膨脹倍數的對數，需求約 50-60 |
| Reheating | 再加熱 | Inflaton decay | 暴脹能量轉化為熱粒子浴 |

$$\mathcal{P}_\zeta=\frac{H^2}{8\pi^2M_{\text{Pl}}^2\epsilon}\approx2.1\times10^{-9},\qquad r=16\epsilon,\qquad N=\int H\,dt\gtrsim50\text{--}60$$

張量擾動即原初引力波，振幅正比於 H²，r 的量度直接給出暴脹能標，上限 r<0.04 對應能標低於約 10¹⁶ GeV；場空間距離的 Lyth 界把 r 與暴脹子移動距離相連，區分大場與小場模型。非高斯性與等曲率模式則檢驗單場假設，使暴脹從哲學圖像變成可逐項證偽的參數空間。Tensor modes measure H directly; r < 0.04 caps the inflationary scale near 10¹⁶ GeV, the Lyth bound links r to field excursion, and non-Gaussianity tests the single-field assumption.

```mermaid
graph TD
    A[暴脹子勢 V(φ)] --> B[慢滾 ε,η]
    B --> C[近指數膨脹 Expansion]
    C --> D[量子漲落 Fluctuations]
    D --> E[視界穿越 Horizon exit]
    E --> F[曲率擾動 ζ]
    F --> G[CMB 各向異性 Anisotropies]
    F --> H[星系功率譜 Power spectrum]
    C --> I[再加熱 Reheating]
    I --> J[熱大爆炸 Hot Big Bang]
```

## Deep Dive 4：CMB 物理與聲學峰 — CMB Physics and Acoustic Peaks

複合前光子與重子耦合為單一流體，在暗物質勢阱中振盪：引力壓縮、輻射壓反彈，形成聲波；複合瞬間凍結的相位決定 CMB 功率譜的峰谷圖樣。峰間距量度聲學視界的角大小，結合已知物理尺度給出曲率與距離；奇偶峰高度比量度重子負載，阻尼尾量度光子擴散與 N_eff，偏振的 E 模與溫度交叉相關證實絕熱擾動圖像。Before recombination photons and baryons oscillate as one fluid in dark-matter wells; frozen phases at recombination make the acoustic peaks. Peak spacing measures curvature and distance, odd-even heights measure baryon loading, and the damping tail probes diffusion and N_eff.

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Acoustic peak | 聲學峰 | Frozen sound waves | 光子-重子流體振盪的化石 |
| Sound horizon | 聲學視界 | Wave travel distance | 複合前聲波走過的距離，約 147 Mpc |
| Silk damping | 絲克阻尼 | Photon diffusion | 小尺度漲落被光子擴散抹平 |
| E/B modes | E/B 模偏振 | Polarisation patterns | B 模可來自原初引力波或透鏡 |

$$C_\ell=\langle|a_{\ell m}|^2\rangle,\qquad \theta_s=\frac{r_s}{d_A(z_*)},\qquad \ell_A\approx\frac{\pi}{\theta_s}\approx300$$

COBE 1992 首次探測到 CMB 各向異性，WMAP 與 Planck 把精度推進到參數的百分之一量級；原初 B 模搜尋需扣除銀河塵埃前景與透鏡 B 模，BICEP/Keck 的上限與未來 LiteBIRD、CMB-S4 的靈敏度將決定 r 能否被探測到 10⁻³ 量級。COBE 1992 first detected anisotropies; WMAP and Planck reached percent-level parameters, and B-mode searches must subtract dust and lensing to reach r ~ 10⁻³.

```mermaid
graph TD
    A[原初擾動 Primordial] --> B[光子-重子振盪 Oscillations]
    B --> C[複合凍結 Freeze at recombination]
    C --> D[溫度功率譜 C_l]
    C --> E[偏振 E/B 模]
    D --> F[峰距 曲率與距離]
    D --> G[峰高 重子與暗物質密度]
    E --> H[原初引力波 r]
    F --> I[宇宙學參數 Parameters]
    G --> I
    H --> I
```

## Deep Dive 5：晚期宇宙、暗能量與結構增長 — Late Universe, Dark Energy and Growth

物質主導期結束後，Λ 在約 50 億年前開始主導，膨脹由減速轉為加速；結構增長同時被壓制，增長率 f=dlnδ/dlna 偏離物質主導期的 1。紅移空間畸變量度 fσ₈，弱透鏡量度物質分佈的投影，星系團豐度對 σ₈ 與 Ω_m 極敏感，三者與 CMB 外推的一致性檢驗暗能量是否只影響幾何還是也改變引力。Λ began dominating about five billion years ago, accelerating expansion and suppressing growth; redshift-space distortions, weak lensing and cluster abundance test whether dark energy affects only geometry or also gravity.

| English | 中文 | Physical meaning | 物理意義 |
|---|---|---|---|
| Dark energy | 暗能量 | Accelerating component | 負壓驅動加速膨脹 |
| Growth rate | 增長率 | f = dlnδ/dlna | 結構增長速度的量度 |
| Weak lensing | 弱透鏡 | Shear of galaxy shapes | 映射暗物質分佈 |
| BAO | 重子聲學振盪 | Standard ruler | 星系分佈中的特徵尺度 |

$$w=\frac{p}{\rho c^2},\qquad f\approx\Omega_m(z)^{0.55},\qquad \sigma_8\approx0.81$$

S₈ 張力（晚期透鏡推出的結構振幅低於 CMB 外推）與哈勃張力並列為 ΛCDM 的兩大裂縫，可能指向中微子質量、暗物質相互作用或系統誤差。學生應能區分幾何探針（距離-紅移關係）與增長探針（擾動演化），並理解兩者不一致正是修正引力的簽名。The S₈ tension joins the Hubble tension as cracks in ΛCDM; distinguishing geometry probes from growth probes is essential because their disagreement would signal modified gravity.

```mermaid
graph TD
    A[物質主導 Matter era] --> B[Λ 主導 Lambda era]
    B --> C[加速膨脹 Acceleration]
    C --> D[幾何探針 Geometry]
    C --> E[增長探針 Growth]
    D --> F[超新星與 BAO 距離]
    E --> G[透鏡與 RSD]
    F --> H{w(z) 重建}
    G --> I{fσ8 檢驗}
    H --> J[ΛCDM 一致性 Consistency]
    I --> J
```


---

## 四、編號詳解 Solutions：十條宇宙學計算題

以下十題把前文的心智模型落實為可覆核的數值。每題先列公式與代入，再給物理判讀；除另有說明外，採用 $H_0=67.4\ \mathrm{km\,s^{-1}\,Mpc^{-1}}$、$\Omega_m\simeq0.315$、$\Omega_\Lambda\simeq0.69$、$T_0=2.725\ \mathrm{K}$，與 Planck Collaboration 2020 的 ΛCDM 擬合量級一致。The ten solutions below turn the models into checkable numbers, using Planck-era parameters throughout.

### 詳解 1：哈勃時間與哈勃距離 — Hubble time and Hubble distance
**題目 Problem.** 由 $H_0$ 估算膨脹的特徵時間與特徵距離，並說明它為何不等於宇宙年齡。Estimate the expansion timescale and length scale from $H_0$, and explain why neither is exactly the age or size of the universe.

**解 Solution.** 先把 $H_0$ 換成國際單位：$1\ \mathrm{Mpc}=3.086\times10^{19}\ \mathrm{km}$，故
$$H_0=\frac{67.4}{3.086\times10^{19}}\ \mathrm{s^{-1}}\simeq2.18\times10^{-18}\ \mathrm{s^{-1}},\qquad t_H\equiv\frac{1}{H_0}\simeq4.58\times10^{17}\ \mathrm{s}\simeq14.5\ \mathrm{Gyr}.$$
哈勃距離為 $d_H=c/H_0\simeq(3.00\times10^5\ \mathrm{km\,s^{-1}})/(67.4\ \mathrm{km\,s^{-1}\,Mpc^{-1}})\simeq4.45\times10^3\ \mathrm{Mpc}$，即約 145 億光年。Hubble 1929 量到的是近鄰星系的線性紅移—距離關係；把直線外推到零得到的 $t_H$ 假設膨脹率恆定。真實宇宙先因物質引力減速、後因 $\Lambda$ 加速，兩效應部分抵消，積分 $t_0=\int_0^1 da/(aH(a))$ 給出約 138 億年，略小於 $t_H$。同理，可觀測宇宙的共動半徑約 46 Glyr，大於 $d_H$，因為光在膨脹空間中傳播時，發射源已被膨脹帶得更遠。The Hubble time assumes constant expansion; integrating the real $H(a)$, with early deceleration and late acceleration partly cancelling, gives an age near 13.8 Gyr, while the particle horizon exceeds $c/H_0$ because space expanded while the light travelled.

### 詳解 2：臨界密度有多「空」 — How empty is the critical density?
**題目 Problem.** 計算今日臨界密度，並以每立方米質子數表達；再估算物質與暗能量各自的等效密度。Compute today's critical density in proton masses per cubic metre, then split it into matter and dark-energy parts.

**解 Solution.** 平坦條件給出
$$\rho_{c,0}=\frac{3H_0^2}{8\pi G}=\frac{3(2.18\times10^{-18}\ \mathrm{s^{-1}})^2}{8\pi(6.674\times10^{-11}\ \mathrm{SI})}\simeq8.5\times10^{-27}\ \mathrm{kg\,m^{-3}}.$$
除以質子質量 $m_p=1.67\times10^{-27}\ \mathrm{kg}$，得 $\rho_{c,0}\simeq5.1\,m_p\ \mathrm{m^{-3}}$：每立方米約五個質子的質量就足以使宇宙空間平坦。物質佔 $\Omega_m\simeq0.315$，即約 $2.7\times10^{-27}\ \mathrm{kg\,m^{-3}}$（其中重子只佔 $\Omega_b\simeq0.049$，其餘為冷暗物質）；暗能量佔 $\Omega_\Lambda\simeq0.69$，等效質量密度約 $5.9\times10^{-27}\ \mathrm{kg\,m^{-3}}$。這組數字解釋了為何宇宙學密度如此反直覺：決定時空幾何的密度，比實驗室最強真空還要稀薄許多個數量級，而我們日常經驗的固體密度（$\sim10^3\ \mathrm{kg\,m^{-3}}$）高出約 29 個數量級。Only about five proton masses per cubic metre make space flat; matter contributes roughly a third and dark energy roughly two-thirds of that extraordinarily dilute budget.

### 詳解 3：CMB 溫度隨紅移的演化 — CMB temperature versus redshift
**題目 Problem.** 求複合時（$z\simeq1100$）與 $z=2$ 時的 CMB 溫度，並計算今日光子能量密度。Find the CMB temperature at recombination and at $z=2$, and today's photon energy density.

**解 Solution.** 光子波長隨尺度因子拉伸，黑體譜保持黑體形狀而溫度按 $T=T_0(1+z)$ 演化，Penzias 與 Wilson 1965 發現的背景正是此冷卻遺跡。複合時
$$T_*=2.725\times1101\ \mathrm{K}\simeq3.0\times10^3\ \mathrm{K},\qquad k_BT_*\simeq(8.617\times10^{-5}\ \mathrm{eV\,K^{-1}})(3000\ \mathrm{K})\simeq0.26\ \mathrm{eV}.$$
注意 $k_BT_*$ 遠低於氫電離能 13.6 eV：因為光子數比重子多約 $10^9$ 倍，黑體譜的高能尾巴仍足以維持電離，直到溫度降至約 3000 K、薩哈平衡才倒向中性氫——這正是「光子過剩延遲複合」的定量核心。在 $z=2$，$T=2.725\times3\simeq8.2\ \mathrm{K}$，此預言已由類星體吸收線與星系團 Sunyaev–Zel'dovich 效應量度證實。今日光子能量密度 $u_\gamma=a_RT_0^4$，其中輻射常數 $a_R=7.57\times10^{-16}\ \mathrm{J\,m^{-3}\,K^{-4}}$，得 $u_\gamma\simeq4.2\times10^{-14}\ \mathrm{J\,m^{-3}}$，等效 $\Omega_\gamma=u_\gamma/(\rho_{c,0}c^2)\simeq5.4\times10^{-5}$。Recombination occurs near 3000 K, far below 13.6 eV in $k_BT$, because photons outnumber baryons by about a billion to one; today photons contribute only $\Omega_\gamma\approx5\times10^{-5}$.

### 詳解 4：物質—輻射相等時刻 — Matter–radiation equality
**題目 Problem.** 估算物質與輻射能量密度相等的紅移與溫度，並說明它對結構形成的意義。Estimate the redshift and temperature of matter–radiation equality and its structural significance.

**解 Solution.** 物質密度按 $a^{-3}$、輻射按 $a^{-4}$ 稀釋，故 $\rho_m/\rho_r\propto a$。今日 $\Omega_m\simeq0.315$，輻射（光子加中微子）$\Omega_r\simeq9\times10^{-5}$，相等時
$$1+z_{\mathrm{eq}}=\frac{\Omega_m}{\Omega_r}\simeq\frac{0.315}{9\times10^{-5}}\simeq3.5\times10^3,\qquad T_{\mathrm{eq}}=T_0(1+z_{\mathrm{eq}})\simeq9.5\times10^3\ \mathrm{K},$$
即 $k_BT_{\mathrm{eq}}\simeq0.82\ \mathrm{eV}$，宇宙年齡約五萬年。此前輻射主導，膨脹太快、引力來不及放大物質漲落，次視界擾動增長被壓制（Mészáros 效應）；此後物質主導，密度對比 $\delta\propto a$ 線性增長。相等時刻的視界尺度因此在物質功率譜上留下轉折：大於該尺度的模式較早進入視界、增長較久，小尺度模式被相對壓制，轉移函數 $T(k)$ 的形狀正是這段歷史的化石。Equality at $z\approx3500$ ends radiation-era suppression of growth and imprints the turnover scale in the matter power spectrum.

### 詳解 5：核合成的時間—溫度與氦豐度 — BBN timing and the helium yield
**題目 Problem.** 用輻射主導期的 $t$–$T$ 關係估算弱凍結與氘瓶頸打開的時刻，並由中子—質子比推出氦-4 質量分數。Use the radiation-era time–temperature relation for weak freeze-out and the deuterium bottleneck, then derive the helium-4 mass fraction.

**解 Solution.** 輻射主導期 $t\simeq0.74\ \mathrm{s}\,(1\ \mathrm{MeV}/k_BT)^2(10.75/g_*)^{1/2}$。在 $k_BT\simeq1\ \mathrm{MeV}$、$g_*=10.75$ 時 $t\simeq0.74\ \mathrm{s}$，弱反應率跌破膨脹率，中子—質子比凍結在約 $n/p\simeq e^{-\Delta mc^2/k_BT}$ 量級（$\Delta mc^2=1.293\ \mathrm{MeV}$），其後中子自由衰變（壽命約 880 s）使比例降至約 $1/7$。在 $k_BT\simeq0.1\ \mathrm{MeV}$、$g_*\simeq3.36$ 時，$t\simeq0.74\times100\times(10.75/3.36)^{1/2}\simeq1.3\times10^2\ \mathrm{s}$，即約兩分鐘，氘不再被光子打碎，核合成爆發——Gamow 1948 團隊的圖像至此定量化。幾乎所有中子最終被鎖進氦-4（每核兩個中子），故質量分數
$$Y_p\simeq\frac{2(n/p)}{1+(n/p)}=\frac{2/7}{8/7}=0.25,$$
與觀測的原初氦豐度吻合。氘殘餘量則對重子光子比 $\eta$ 極敏感，成為「重子計」：$\eta$ 越大，氘越被燒盡。Weak freeze-out near one second fixes $n/p$, neutron decay trims it to about $1/7$, and the deuterium bottleneck opens near two minutes, locking a quarter of baryonic mass into helium-4.

### 詳解 6：暴脹需要多少 e-fold — How many e-folds of inflation?
**題目 Problem.** 說明 60 個 e-fold 對應的膨脹倍數，以及它如何壓制曲率並解決視界問題。Show the expansion factor for 60 e-folds and how it suppresses curvature and solves the horizon problem.

**解 Solution.** e-fold 數定義為 $N=\ln(a_{\mathrm{end}}/a_{\mathrm{start}})=\int H\,dt$。$N=60$ 對應膨脹倍數 $e^{60}\simeq1.1\times10^{26}$：一顆質子大小的因果連通小區被拉伸到遠超今日可觀測宇宙，CMB 天空兩側因此源自同一熱平衡區域，視界問題迎刃而解——這是 Guth 1981 的原始動機，Linde 1982 與 Albrecht、Steinhardt 1982 的慢滾版本使其動力學自洽。曲率方面，$|\Omega-1|\propto(aH)^{-2}$；暴脹期 $H$ 近常數而 $a$ 增長 $e^N$，故 $|\Omega-1|$ 被壓制 $e^{-2N}$ 倍，$N=60$ 時壓制因子約 $e^{-120}\simeq8\times10^{-53}$，足以解釋今日 $|\Omega_k|$ 小於千分之一。所需 $N$ 的精確值取決於再加熱溫度與暴脹能標，典型範圍 50–60；少於約 50 則今日天空會顯示曲率或溫度不均，多出許多則預言幾何平坦到不可量度。Sixty e-folds expand space by $e^{60}\approx10^{26}$, placing the whole CMB sky inside one causal patch and suppressing curvature by $e^{-120}$.

### 詳解 7：慢滾參數如何變成可觀測量 — Slow-roll parameters as observables
**題目 Problem.** 給定 $\epsilon=0.002$、$\eta=-0.01$，預測譜指數 $n_s$ 與張量—標量比 $r$，並與觀測比較。Given $\epsilon=0.002$ and $\eta=-0.01$, predict $n_s$ and $r$ and compare with observation.

**解 Solution.** 單場慢滾的一階公式為 $n_s-1\simeq-6\epsilon+2\eta$ 與 $r=16\epsilon$。代入得
$$n_s-1=-6(0.002)+2(-0.01)=-0.032\ \Rightarrow\ n_s\simeq0.968,\qquad r=16(0.002)=0.032.$$
Planck Collaboration 2020 量得 $n_s=0.965\pm0.004$，與此預測在誤差內一致，且以高顯著性排除嚴格尺度不變（$n_s=1$）；$r$ 的現行上限約 $r<0.04$（BICEP/Keck 與 Planck 聯合約束量級），故 $r=0.032$ 尚未被排除但已逼近邊界，下一代 B 模實驗可裁決。再由振幅 $\mathcal{P}_\zeta\simeq2.1\times10^{-9}=H^2/(8\pi^2M_{\mathrm{Pl}}^2\epsilon)$ 反推，暴脹哈勃率 $H/M_{\mathrm{Pl}}\simeq\sqrt{8\pi^2\epsilon\mathcal{P}_\zeta}\simeq1.8\times10^{-5}$，對應能標 $V^{1/4}$ 約 $10^{16}\ \mathrm{GeV}$ 量級——接近大統一能標，這既是暴脹的吸引力，也是其勢形難以由已知粒子物理導出的原因。The example predicts $n_s\approx0.968$ and $r\approx0.032$, consistent with Planck's $n_s$ and just below current $r$ limits, at an inflationary scale near $10^{16}$ GeV.

### 詳解 8：低紅移光度距離與距離模數 — Luminosity distance at low redshift
**題目 Problem.** 估算 $z=0.1$ 超新星的光度距離與距離模數，並指出加速膨脹的修正方向。Estimate the luminosity distance and distance modulus of a supernova at $z=0.1$, noting the sign of the acceleration correction.

**解 Solution.** 低紅移展開 $d_L\simeq\frac{c}{H_0}\left[z+\frac{1-q_0}{2}z^2+\cdots\right]$，其中減速參數 $q_0=\Omega_m/2-\Omega_\Lambda\simeq0.16-0.69\simeq-0.53$（負值即加速）。$c/H_0\simeq4450\ \mathrm{Mpc}$，代入 $z=0.1$：
$$d_L\simeq4450\times\left[0.1+\frac{1.53}{2}(0.01)\right]\simeq4450\times0.1077\simeq4.8\times10^2\ \mathrm{Mpc},$$
$$\mu=5\log_{10}\left(\frac{d_L}{10\ \mathrm{pc}}\right)=5\log_{10}(4.8\times10^7)\simeq38.4\ \mathrm{mag}.$$
若宇宙只有物質（$q_0=+0.5$），括號內為 $0.1+0.25\times0.01=0.1025$，距離較小、超新星較亮；Riess 1998 與 Perlmutter 1999 發現高紅移超新星比物質模型預測更暗，正是 $q_0<0$ 使 $d_L$ 變大的直接表現。此題也示範標準燭光的邏輯：本徵光度已知，視亮度給 $\mu$，$\mu(z)$ 曲線的形狀反推出 $q_0$ 與暗能量。Acceleration enlarges $d_L$ at fixed $z$, making distant supernovae fainter — the 1998 discovery in miniature.

### 詳解 9：聲學峰的角尺度 — Angular scale of the acoustic peaks
**題目 Problem.** 由聲學視界與到複合面的距離估算 CMB 第一峰的多極矩 $\ell$。Estimate the multipole of the first CMB peak from the sound horizon and the distance to recombination.

**解 Solution.** 複合前聲波在光子—重子流體中走過的共動距離（聲學視界）約 $r_s\simeq147\ \mathrm{Mpc}$；到複合面（$z_*\simeq1100$）的共動距離約 $\chi_*\simeq1.38\times10^4\ \mathrm{Mpc}$。其張角為
$$\theta_s=\frac{r_s}{\chi_*}\simeq\frac{147}{13800}\simeq1.07\times10^{-2}\ \mathrm{rad}\simeq0.61^\circ,\qquad \ell_A\simeq\frac{\pi}{\theta_s}\simeq295.$$
第一聲學峰出現在 $\ell\simeq220$ 而非 295，因為峰位還受驅動相位與投影效應移動，但量級與「約一度」尺度正確——COBE 1992 首次探測各向異性後，度尺度峰結構成為平坦幾何的標誌：若空間曲率顯著，同一物理尺度 $r_s$ 會被透鏡式地放大或縮小，峰位隨之移動。峰高比則量度重子負載與暗物質密度，阻尼尾量度光子擴散與 $N_{\mathrm{eff}}$，整組峰圖樣因此同時鎖定多個參數。The sound horizon subtends about $0.6^\circ$, placing acoustic structure at $\ell$ of a few hundred; curvature would shift that angle, which is why the peak position measures geometry.

### 詳解 10：加速何時開始、暗能量何時主導 — When acceleration and Λ-domination began
**題目 Problem.** 求膨脹由減速轉加速的紅移，以及物質與暗能量密度相等的紅移，區分兩個時刻。Find the redshift where acceleration began and where matter–Λ equality occurred, distinguishing the two epochs.

**解 Solution.** 加速條件為 $\ddot a>0$，即 $\rho_m c^2+3p_\Lambda>0$ 的反面：物質壓強可忽略、$p_\Lambda=-\rho_\Lambda c^2$，故加速始於 $\rho_m=2\rho_\Lambda$。利用 $\rho_m\propto a^{-3}$、$\rho_\Lambda$ 恆定，
$$a_{\mathrm{acc}}=\left(\frac{\Omega_m}{2\Omega_\Lambda}\right)^{1/3}=\left(\frac{0.315}{1.38}\right)^{1/3}\simeq0.61,\qquad z_{\mathrm{acc}}=\frac{1}{a_{\mathrm{acc}}}-1\simeq0.64.$$
物質—暗能量相等（$\rho_m=\rho_\Lambda$）則較晚：$a_{\mathrm{eq},\Lambda}=(\Omega_m/\Omega_\Lambda)^{1/3}\simeq0.77$，$z\simeq0.30$。換言之，加速在暗能量成為最大成分之前就已開始，因為負壓的「引力排斥」效率是普通物質吸引的兩倍；回望時間上，加速始於約六十億年前，暗能量主導約五十億年前。巧合問題正在於此：兩個密度只在宇宙史最近一小段時間內相近，若 $\Lambda$ 是常數，這一「恰好現在」需要解釋；若暗能量是動力學場，則須預測 $w(z)$ 的偏離供 DESI、Euclid 等巡天裁決。Acceleration began at $z\approx0.64$, before Λ-domination at $z\approx0.30$, because negative pressure repels twice as efficiently as matter attracts.

---

## 五、延伸判讀：十題之間的一致性檢查 Consistency Checks Across the Ten Solutions

十題的數字不是孤立的：哈勃時間（詳解 1）與臨界密度（詳解 2）共用同一個 $H_0$，哈勃張力若把 $H_0$ 由 67.4 抬高到 73，$t_H$ 縮短約 8%、$\rho_{c,0}$ 上升約 17%，所有以 $\Omega$ 表達的密度隨之重排。CMB 溫度標度（詳解 3）與相等時刻（詳解 4）共用 $T\propto1+z$，核合成（詳解 5）則把同一標度延伸到 MeV 能標，實驗室截面與天文豐度的吻合是熱歷史最強的跨尺度證據。暴脹的 e-fold（詳解 6）設定了聲學峰（詳解 9）所量度的平坦幾何與近尺度不變譜（詳解 7）；晚期加速（詳解 8、10）則是同一弗里德曼方程在低紅移的另一端。學生自檢的方法是：任改一個參數（如 $\Omega_m$ 或 $H_0$），追蹤它在十題中引起的連鎖變化，並判斷哪個觀測會先察覺——這正是參數擬合與簡併方向的直覺來源。The ten numbers form one web: changing $H_0$ or $\Omega_m$ propagates through every solution, and tracing that propagation is the intuition behind parameter fitting and degeneracies.

常見錯誤有三。其一，把紅移當普通多普勒速度並在 $z>1$ 繼續用 $v=cz$，會得出超光速的假矛盾；正確量是尺度因子之比。其二，混淆共動與物理距離：聲學視界 147 Mpc 是共動尺度，複合時的物理尺度要除以 $1+z_*$。其三，把 $n_s\neq1$ 或 $q_0<0$ 當作模型失敗；兩者恰恰是慢滾與 $\Lambda$ 的定量簽名，判準永遠是「預測值與量度值在誤差內是否一致」，而非「是否等於最簡單的整數」。Three common errors are treating redshift as a Doppler velocity at high $z$, mixing comoving with physical distances, and mistaking $n_s\neq1$ or $q_0<0$ for failures rather than quantitative signatures.

**自學覆核清單 Self-check list.** 不看上文，獨立重算：$t_H$ 與 $\rho_{c,0}$；$T_*$ 與 $Y_p$；$e^{60}$ 與 $e^{-120}$；給定 $\epsilon,\eta$ 的 $n_s,r$；$z=0.1$ 的 $\mu$；$\theta_s$ 與 $\ell_A$；$z_{\mathrm{acc}}$ 與 $z_{\mathrm{eq},\Lambda}$。每項誤差應在兩成以內，且能用一句話說出該數字量度或檢驗了什麼。Recompute each headline number unaided to within twenty percent, stating in one sentence what it measures or tests.
