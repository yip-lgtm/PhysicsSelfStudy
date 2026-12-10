# PHYS — Stellar Astrophysics

> **HKUST PHYS 3071: Introduction to Stellar Astrophysics** · 3 credits · prerequisite PHYS 2022. This bilingual study guide follows the published course scope: stellar radiation and spectra, binary stars, stellar interiors, star formation, post-main-sequence evolution, and stellar remnants. [1] [2]
>
> **恒星天體物理學自學指南**：內容涵蓋恆星輻射與光譜、雙星、內部結構、恆星形成、主序後演化及恆星遺骸。官方課程目標亦包括核合成、能量輸運、熱核反應與恆星穩定性。 [1] [2]

## Course map and measurable outcomes

HKUST's 2025–26 sample outline describes a three-credit introductory course with PHYS 2022 as prerequisite. Its course aims connect classical and relativistic mechanics, thermodynamics, observation and theory. The 2026–27 catalogue states outcomes on stellar structure, evolution, nucleosynthesis, energy transport, thermonuclear fusion, and stellar endpoints. [1] [2]

完成本指南後，學習者應能：

- 由質量守恆、靜水平衡、能量守恆及熱輸運方程，解釋球對稱恆星模型的基本結構。
- 由視差、視星等、光譜型與有效溫度，估算距離、光度、半徑及赫羅圖位置。
- 判斷輻射或對流何者較有效，並說明不透明度如何影響溫度梯度。
- 比較質子—質子鏈與 CNO 循環，估計能量產率對核心溫度的敏感度。
- 由雙星軌道週期與速度振幅推導總質量或質量函數。
- 以初始質量與核心狀態判讀白矮星、中子星、黑洞等演化端點。
- 寫出可執行的 Python 計算，並以單位、近似假設及量級檢查驗證輸出。

**先備鏈**：PHYS 2022 是 HKUST catalog 所列先修課。熱力學、統計物理、力學、電磁學和微積分是理解本指南方程的必要工具；後四項屬於學習所需背景，不在此冒稱為 catalog 列出的額外正式先修。 [2]

## 5 mental models: how to reason about a star

1. **A star is a coupled boundary-value problem**

A star is not described by a single “pressure balances gravity” slogan. In a quasi-static spherical model, enclosed mass, pressure, luminosity and temperature vary with radius. They are coupled through an equation of state, opacity and nuclear reaction rates. At the centre, enclosed mass and luminosity approach zero; at the surface, the solution must match an atmosphere. The model is constrained from both ends. Eddington's *The Internal Constitution of the Stars* (1926) established a classic framework for stellar interiors. [3] [5]

球對稱恆星模型由多條微分方程同時決定。中心邊界和表面邊界必須一併滿足；只寫一條靜水平衡式，無法決定整顆星的溫度、光度或半徑。

2. **Gravity and pressure form a local balance, not a frozen star**

Hydrostatic equilibrium is a force balance on each thin spherical shell. It applies when dynamical acceleration is small compared with pressure-gradient and gravitational terms. The star can still evolve thermally and chemically on a much longer time scale. The mean-density estimate for the dynamical time is

$$t_{\rm dyn}\sim (G\bar\rho)^{-1/2}.$$

For the Sun, a useful order-of-magnitude value is about 20 minutes, whereas the nuclear lifetime is of order 10 billion years. The large separation lets a main-sequence model adjust mechanically far faster than it consumes its fuel. [4]

靜水平衡只代表各薄殼的壓力梯度抵消重力，不代表恆星停止演化。太陽的動力時間約 20 分鐘，而核燃燒時間可達約 100 億年；這個巨大差距令恆星在慢速演化時近似維持力學平衡。 [4]

3. **A spectrum is a thermometer and a composition probe**

A continuum close to a Planck spectrum constrains the effective temperature, while absorption-line wavelengths and strengths constrain composition, ionization and atmospheric conditions. Wien's displacement relation, \(\lambda_{\max}T=b\), places the peak of a blackbody spectrum. For a 5778 K solar photosphere, the peak is near 502 nm. A line is not a direct abundance meter by itself: excitation, ionization, opacity and radiative transfer also shape its depth. Spectra translate radiation into physical constraints. [1] [7]

連續光譜可估有效溫度，譜線可追蹤元素與電離狀態。太陽有效溫度約 5778 K，依 Wien 定律，黑體峰值波長約 502 nm。譜線深度亦受激發、電離與不透明度影響，不能只憑單一線深直接等同元素豐度。 [1] [7]

4. **Energy generation and energy transport are different jobs**

Nuclear reactions create energy per unit mass, \(\epsilon\); radiation, convection or conduction move energy through the star. A high reaction rate does not by itself specify the surface luminosity: the energy must cross the overlying layers. In an optically thick radiative region, the Rosseland mean opacity \(\kappa\) controls the diffusion gradient. If the radiative gradient required to carry the flux exceeds the adiabatic gradient, convection can become unstable. [4] [5]

核反應負責產能，輻射、對流或傳導負責輸能。即使核心產能率已知，仍須知道能量如何穿過外層，才可預測表面光度。不透明度愈高，光子擴散愈困難，所需溫度梯度通常愈陡。 [4] [5]

5. **Initial mass sets the evolutionary clock and endpoint, with composition and mass loss as modifiers**

A star's initial mass strongly influences its luminosity, fuel-consumption rate and later core. High-mass main-sequence stars are more luminous and use nuclear fuel faster, so their lives are shorter than those of low-mass stars. But “mass alone” is an incomplete prediction: initial chemical composition, rotation, binary mass transfer and stellar winds can alter the path. Chandrasekhar's 1931 idealized relativistic-degeneracy calculation demonstrated a limiting white-dwarf mass; the modern value is about 1.4 solar masses, while his paper's original model quoted 0.91 solar masses under its assumptions. [6] [8]

初始質量主導燃料消耗與核心演化，卻不是唯一因素。化學組成、旋轉、雙星質量轉移和恆星風會改變演化路徑。Chandrasekhar 於 1931 年以理想化相對論簡併電子模型推導白矮星質量上限；原文模型值約為 0.91 個太陽質量，後來的物理修正給出約 1.4 個太陽質量。 [6] [8]

## 3 genuine disagreements and model choices

### DG1. Is a one-dimensional spherical model an explanation or only a baseline?

**Position A — use the quasi-static 1D framework.** For long-lived phases, the dynamical time is far shorter than the nuclear time. A spherical hydrostatic model captures the leading radial structure and permits controlled calculations of luminosity, radius and lifetime. It is a productive baseline for interpreting a large fraction of stars. [4] [5]

**立場 A：以一維球對稱模型作主要解釋。** 主序恆星的動力調整遠快於核燃燒演化，因此準靜態模型可描述主要徑向結構，並支援可計算的光度、半徑和壽命預測。 [4] [5]

**Position B — treat the 1D model as a closure, not the whole star.** Rotation, magnetic fields, turbulence, convection, mass loss and binary interaction can be multidimensional and time-dependent. A 1D code must parameterize some of these effects. The trade-off is tractability versus omitted structure, not “correct physics versus wrong physics.”

**立場 B：一維模型是封閉近似，而非完整恆星。** 對流、磁場、旋轉、恆星風及雙星作用可呈現多維、隨時間變化。實用的一維程式必須參數化部分現象；取捨在於計算能力與未解析結構，而非簡單的正誤二分。

### DG2. Which process dominates heat transport in a layer?

**Position A — radiative diffusion.** In an optically thick region with a stable stratification, photons diffuse outward. The radiative gradient depends on opacity, luminosity, pressure and enclosed mass. This approach is physically transparent when the diffusion approximation is valid. [4]

**立場 A：輻射擴散。** 在光學厚且穩定分層的區域，光子可向外擴散。當擴散近似成立時，輻射梯度可由不透明度、光度、壓力和包圍質量計算。 [4]

**Position B — convective transport.** If the radiative gradient is too steep relative to the adiabatic gradient, buoyant fluid motion can carry a substantial share of the flux. The Schwarzschild criterion is a local stability test, while actual convective flux needs a model of turbulent motion. A convection prescription therefore introduces model dependence.

**立場 B：對流輸運。** 若輻射所需的溫度梯度超過絕熱梯度，浮力可驅動物質團塊搬運能量。Schwarzschild 判準可檢查局部穩定性，但對流通量仍須以湍流模型表示，因此含有模型依賴。

### DG3. Which nuclear reaction network best describes a star's energy source?

**Position A — pp-chain picture for Sun-like cores.** The proton–proton chain converts hydrogen into helium through intermediate reactions. Its lower temperature sensitivity than the CNO cycle makes it important in solar conditions. Bethe's 1939 stellar-energy paper described the competing roles of proton reactions and the carbon–nitrogen cycle. [9]

**立場 A：類太陽核心以 pp 鏈為主。** 質子—質子鏈經多個中間反應把氫轉為氦。相較 CNO 循環，pp 鏈的溫度敏感度較低，因此在太陽條件下重要。Bethe 於 1939 年分析了質子反應與碳氮循環的角色。 [9]

**Position B — CNO cycle in hotter cores, plus evolving networks.** At sufficiently high central temperatures, catalytic CNO reactions become strongly temperature-sensitive and can dominate hydrogen burning. Later stages require helium-burning and advanced reaction networks. No single channel describes every mass, metallicity and evolutionary phase.

**立場 B：較熱核心由 CNO 循環及後續網絡主導。** 核心溫度夠高時，CNO 催化循環的速率對溫度極敏感，可主導氫燃燒。氦燃燒及晚期燃燒又需更完整的反應網絡；單一反應鏈無法代表所有質量、金屬豐度與演化階段。

## Stellar structure equations and scales

For a non-rotating, spherical star in quasi-static equilibrium, use enclosed mass \(m\) as the independent variable. The standard equations express mass continuity, hydrostatic support, energy conservation and energy transport. [4] [5]

$$\frac{dr}{dm}=\frac{1}{4\pi r^2\rho},\qquad
\frac{dP}{dm}=-\frac{Gm}{4\pi r^4}.$$

$$\frac{dL}{dm}=\epsilon_{\rm nuc}-\epsilon_\nu+\epsilon_{\rm grav},\qquad
\frac{dT}{dm}=-\frac{GmT}{4\pi r^4P}\nabla.$$

Here \(r\) is radius in m, \(m\) enclosed mass in kg, \(\rho\) density in kg m\(^{-3}\), \(P\) pressure in Pa, \(L\) luminosity in W and \(T\) temperature in K. Each specific energy rate \(\epsilon\) has units W kg\(^{-1}\). The last equation contains \(\nabla=d\ln T/d\ln P\), which is set by radiative, convective or conductive transport physics. Near the centre, regularity requires \(r\to0\), \(m\to0\) and \(L\to0\). [4]

在質量座標中，第一式描述質量如何隨半徑增加，第二式描述壓力如何支撐重力。第三式追蹤核反應、微中子流失及重力收縮對能量的貢獻。第四式則需要輸運規則提供 \(\nabla\)，所以方程組必須配上狀態方程、反應率、成分與不透明度。

For optically thick radiative diffusion, one commonly writes

$$\nabla_{\rm rad}=\frac{3\kappa LP}{16\pi a c GmT^4},$$

where \(\kappa\) is the Rosseland mean opacity in m\(^2\) kg\(^{-1}\), \(a\) the radiation constant and \(c\) the speed of light. Convection is expected when the radiative temperature gradient is steeper than the adiabatic gradient under the Schwarzschild criterion, \(\nabla_{\rm rad}>\nabla_{\rm ad}\). [4]

輻射梯度與光度及不透明度成正比，與包圍質量及溫度四次方成反比。局部輻射梯度若超過絕熱梯度，分層可失穩並產生對流；這個判斷本身不等於完整的對流通量模型。

The Stefan–Boltzmann relation connects an effective temperature to observed luminosity and radius:

$$L=4\pi R^2\sigma T_{\rm eff}^4.$$

The solar reference values used in the worked problems are \(L_\odot=3.828\times10^{26}\) W, \(R_\odot=6.957\times10^8\) m and \(T_{\rm eff,\odot}\simeq5772\) K. A measured bolometric flux \(F\) and parallax-derived distance \(d\) yield \(L=4\pi d^2F\), after extinction correction. [7]

表面有效溫度是使總輻射通量等於黑體通量的定義量。若觀測到流量 \(F\) 並知道距離 \(d\)，可先求光度，再用 Stefan–Boltzmann 定律推半徑；塵埃消光或非完整波段會造成系統誤差。

## 5 deep dives: from observations to stellar endpoints

1. **Deep dive 1 — Spectra, temperature and the Hertzsprung–Russell diagram**

A spectrum carries temperature and composition information. Fit the continuum with a Planck-like distribution to estimate \(T_{\rm eff}\); use line patterns to constrain ionization and chemical abundances. Wien's law gives \(\lambda_{\max}=b/T\), with \(b\simeq2.898\times10^{-3}\) m K. At \(T=5778\) K, \(\lambda_{\max}\simeq5.02\times10^{-7}\) m. This is a continuum-peak estimate, not a claim that every solar line forms at one temperature. [1] [7]

光譜連續部分提供溫度估計，譜線則反映元素、電離和大氣條件。Wien 定律把溫度映射為峰值波長；太陽約 5778 K 時，峰值約 502 nm。這是黑體連續譜近似，不表示所有譜線都在同一溫度形成。

Combine luminosity with effective temperature to locate a star on the Hertzsprung–Russell diagram. From \(L/L_\odot=(R/R_\odot)^2(T/T_\odot)^4\), its radius ratio follows directly. Two stars with the same effective temperature can have very different luminosities and radii. The diagram is an empirical map; an evolutionary track adds a model-dependent time direction. [1] [5]

把光度和有效溫度放在赫羅圖上，可辨認主序、巨星和白矮星區域。相同有效溫度的兩顆星仍可能有不同半徑和光度；赫羅圖本身是觀測分布，演化軌跡則額外依賴恆星模型。

2. **Deep dive 2 — Hydrostatic structure, equation of state and stability**

Hydrostatic equilibrium balances the pressure force against gravity shell by shell. The equation of state closes the system. For a fully ionized, non-degenerate ideal gas, \(P\simeq\rho k_BT/(\mu m_u)\), where \(\mu\) is mean molecular weight and \(m_u\) the atomic mass constant. Radiation pressure adds \(aT^4/3\) when important. The gas-only expression fails in strongly degenerate matter or when radiation pressure is significant.

靜水平衡說明壓力梯度抵抗重力；狀態方程則把壓力、密度和溫度連起來。完全游離、非簡併理想氣體可用 \(P\simeq\rho k_BT/(\mu m_u)\) 描述；高溫時須考慮輻射壓，白矮星內則須用電子簡併物質的狀態方程。

A perturbation can be dynamically restored, grow convectively or trigger pulsation depending on its timescale and thermodynamic response. The dynamical scale \(t_{\rm dyn}\sim\sqrt{R^3/GM}\) gives the rough time for gravity-driven adjustment. Thermal and nuclear evolution are much slower for ordinary main-sequence stars. A hydrostatic snapshot therefore supports evolutionary calculation, but does not determine the future without composition and energy-generation equations. [4]

微小擾動的後果取決於恢復力與熱力學反應：可能回復平衡、形成對流或激發脈動。動力時間只估計重力調整速度，不提供長期演化答案；預測未來仍須追蹤成分和能量生成。

3. **Deep dive 3 — Radiative and convective transport**

In an optically thick medium, photons random-walk outward. The diffusion approximation yields an outward flux proportional to \(-T^3\nabla T/(\rho\kappa)\). Larger opacity traps radiation and steepens the gradient needed to carry a fixed luminosity. The Rosseland mean is designed for diffusion; it is not interchangeable with every frequency-weighted opacity. Near a photosphere, optical depth becomes small and the diffusion approximation breaks down. [4]

在光學厚區域，光子以隨機漫步方式輸能。較高不透明度阻礙擴散，若要傳遞相同光度便需要較陡溫度梯度。Rosseland 平均適用於擴散計算；在光球附近光學厚度下降，必須改用大氣輻射輸運處理。

Convection carries heat through bulk fluid motion. The Schwarzschild condition compares \(\nabla_{\rm rad}\) with \(\nabla_{\rm ad}\). If the former is larger, a displaced parcel can remain warmer and less dense than its surroundings while rising. Mixing also changes chemical gradients and therefore later evolution. A one-dimensional mixing-length prescription estimates flux using a characteristic travel distance; the result depends on calibration and assumptions. [4] [5]

對流由物質整體移動搬運熱量。Schwarzschild 條件比較輻射梯度和絕熱梯度；若輻射梯度較大，上升物質可保持較熱、較輕而繼續上升。混合也改變化學梯度。常用一維混合長度模型的通量取決於校準和假設。

4. **Deep dive 4 — Fusion, stellar lifetimes and nucleosynthesis**

Bethe's 1939 analysis established the importance of the CNO cycle for hot ordinary stars, while the proton–proton chain dominates energy production in solar conditions. Both convert hydrogen into helium and release energy from the mass difference. A simplified energy scale is \(4p\rightarrow{}^4\!He+2e^++2\nu_e+Q\), with \(Q\) close to 26.7 MeV before accounting for energy carried away by neutrinos. [9]

Bethe 於 1939 年分析了 CNO 循環在高溫普通恆星中的重要性；在太陽條件下，pp 鏈主導能量生成。兩者把氫轉成氦並釋放質量差對應的能量。簡化總反應約釋出 26.7 MeV，其中一部分由微中子帶走。 [9]

A fuel reservoir divided by luminosity estimates a burning timescale. The Sun's Kelvin–Helmholtz timescale is about 15 million years, far shorter than its nuclear lifetime of roughly 10 billion years. This contrast ruled out gravitational contraction as the sole long-term solar power source. Nuclear burning also changes composition, opacity and mean molecular weight, so a star's structure drifts even when mechanical equilibrium persists. [4]

燃料庫除以光度，可估算燃燒壽命。太陽的 Kelvin–Helmholtz 時間約 1500 萬年，遠短於約 100 億年的核燃燒壽命，因此單靠重力收縮不能維持太陽長期發光。核反應改變成分及平均分子量，即使靜水平衡持續，內部結構仍會演化。 [4]

5. **Deep dive 5 — Binary stars and compact remnants**

A detached binary is a scale-calibrated laboratory. Kepler's third law gives \(M_1+M_2=4\pi^2a^3/(GP^2)\) for relative semimajor axis \(a\) and period \(P\). Spectroscopic radial velocities constrain orbital speeds; eclipses constrain inclination and radii. For a single-lined spectroscopic binary, the mass function is \(f(M)=PK_1^3(1-e^2)^{3/2}/(2\pi G)=M_2^3\sin^3 i/(M_1+M_2)^2\). Unknown inclination creates a lower bound rather than a unique companion mass. [10]

雙星的軌道提供恆星質量的測量方法。週期與相對軌道大小給出總質量，視向速度和食變光曲線可補足軌道速度、傾角與半徑。單線光譜雙星的質量函數依賴未知傾角，因此通常只能提供伴星質量下限。 [10]

A Sun-like star sheds its outer layers and leaves a carbon–oxygen white dwarf; a sufficiently massive core can undergo collapse and a supernova, leaving a neutron star or black hole depending on the remnant. Chandrasekhar's 1931 paper derived a limiting mass for an idealized relativistically degenerate white dwarf. Its numerical assumptions differ from the modern canonical value near \(1.4M_\odot\), so cite the paper's 0.91 \(M_\odot\) result as historical and model-specific, not as today's universal measured limit. [6] [8]

類太陽恆星可拋出外層並留下碳氧白矮星；核心更大者可塌縮並經超新星留下中子星或黑洞。Chandrasekhar 1931 年文章給出理想模型的上限約 \(0.91M_\odot\)，與現代常用約 \(1.4M_\odot\) 數值不同，引用時必須說清歷史模型假設。 [6] [8]

## 10 probing questions with worked answers

1. **Question 1 — What does hydrostatic equilibrium actually constrain?**

It constrains the radial pressure gradient needed to balance gravity, not the star's energy source or chemical composition. In radius coordinates, \(dP/dr=-Gm(r)\rho/r^2\). The enclosed mass also changes with radius through \(dm/dr=4\pi r^2\rho\). To obtain a complete structure, one must add energy conservation, an energy-transport law and an equation of state. Boundary conditions at the centre and surface select a global solution. A star can satisfy this mechanical balance while its temperature profile and abundances evolve. The approximation is appropriate when acceleration terms are small. It fails during rapid collapse or violent disruption. **中文：** 靜水平衡限制壓力梯度，並不單獨決定產能和成分。它須與質量守恆、能量方程、輸運方程和狀態方程合用。快速塌縮時，加速度不可忽略，準靜態近似失效。

2. **Question 2 — How can a spectrum provide radius if it does not resolve the stellar disk?**

First infer an effective temperature from the continuum and line diagnostics. Then obtain bolometric flux and distance to infer luminosity, \(L=4\pi d^2F_{\rm bol}\). The Stefan–Boltzmann law gives \(R=[L/(4\pi\sigma T_{\rm eff}^4)]^{1/2}\). This requires extinction correction and a bolometric correction when the full spectrum is not observed. Temperature errors matter strongly because the inferred radius scales as \(T^{-2}\) at fixed luminosity. For example, a 2% temperature overestimate makes the radius about 4% too small to first order. A parallax uncertainty affects luminosity quadratically with distance. **中文：** 光譜給出有效溫度，流量加距離給出光度，再用 Stefan–Boltzmann 定律求半徑。塵埃消光、波段修正和溫度誤差都會傳入半徑；固定光度下，溫度高估 2% 約使半徑低估 4%。

3. **Question 3 — Why is the solar spectrum's peak not a direct thermometer for every atmospheric layer?**

Wien's law describes the peak of an ideal blackbody spectrum at one temperature. A real stellar atmosphere has a temperature gradient and wavelength-dependent opacity. Photons at different wavelengths escape from different optical depths. Absorption lines form where their opacity is high, often at atmospheric layers different from the continuum-forming layers. A fitted effective temperature is defined by total emergent flux, not by a single local gas temperature. The peak gives a useful first estimate when the continuum resembles a blackbody. Detailed abundance work needs radiative-transfer and atmosphere models. **中文：** Wien 峰值是理想黑體特徵；真實大氣有溫度梯度和波長依賴不透明度，不同波長從不同深度逃逸。有效溫度定義總通量，不等於每一層的局部溫度。

4. **Question 4 — When should a model predict convection rather than radiative diffusion?**

Calculate the radiative gradient needed to carry the local luminosity. Compare it with the adiabatic gradient of a displaced parcel. Under the Schwarzschild criterion, \(\nabla_{\rm rad}>\nabla_{\rm ad}\) signals convective instability in a compositionally uniform layer. A composition gradient modifies the criterion, so the simple test is not universal. The test predicts instability, not the exact convective flux or mixing rate. Those require a model or multidimensional simulation. A high opacity can steepen the required radiative gradient and make convection more likely. **中文：** 先算輻射梯度，再與絕熱梯度比較；成分均勻時，前者較大代表局部對流不穩定。成分梯度會修改條件，且不穩定判據不直接給出對流通量。

5. **Question 5 — Why does the CNO cycle become important in hotter stars?**

The CNO cycle uses carbon, nitrogen and oxygen nuclei as catalysts to convert hydrogen into helium. Its reaction rates depend steeply on temperature over ordinary stellar-core conditions. The pp chain has a weaker temperature dependence and remains important at solar-core temperatures. As core temperature rises, a modest temperature increase can therefore shift the relative energy generation toward CNO reactions. The catalyst abundance also matters, so low-metallicity stars can differ from a same-temperature solar-composition model. Bethe's 1939 paper connected the CNO mechanism with energy production in bright main-sequence stars. **中文：** CNO 核心反應對溫度更敏感，溫度升高時可快速超越 pp 鏈；但催化元素豐度也重要。Bethe 1939 年分析其對明亮主序星產能的作用。

6. **Question 6 — What observation makes a binary a mass-measurement system?**

The orbital period and semimajor axis determine total mass through Kepler's law. In practice, angular separation needs a distance to become a physical length. Radial-velocity curves provide orbital speed and period; eclipses constrain inclination and relative radii. A visual plus spectroscopic binary can yield both component masses if the orbit is sufficiently characterized. A single-lined binary only supplies a mass function, which includes the unknown inclination and companion mass. Setting \(\sin i=1\) gives a minimum companion mass. **中文：** 軌道週期與實際半長軸給出總質量；視向速度和食變可補足軌道資訊。單線雙星缺少傾角與伴星直接光譜，質量函數通常只能給下限。

7. **Question 7 — Why is a white dwarf supported without ordinary nuclear burning?**

A white dwarf is supported mainly by electron degeneracy pressure. The Pauli exclusion principle limits how electrons can occupy momentum states, producing pressure even when thermal energy is low. At high density, electron momenta become relativistic, changing the pressure–density relation. Chandrasekhar's 1931 calculation showed that the relativistic idealized model has a limiting mass. The exact stability limit depends on composition and physical corrections; the familiar value near 1.4 solar masses is a modern benchmark. It is not the same as the 0.91 solar-mass value quoted in that original model. **中文：** 白矮星主要由電子簡併壓支撐，不需持續核燃燒。高密度電子變得相對論性，狀態方程改變並導致質量上限；歷史模型數值與現代常用基準須分開陳述。

8. **Question 8 — How do the three stellar timescales explain quasi-static evolution?**

The dynamical timescale estimates gravitational readjustment; the Sun's value is around 20 minutes. The Kelvin–Helmholtz timescale estimates how long contraction can power luminosity; for the Sun it is about 15 million years. The nuclear timescale estimates fuel-supported emission and is about 10 billion years. The ordering \(t_{\rm nuc}\gg t_{\rm KH}\gg t_{\rm dyn}\) means the star can restore mechanical balance many times while its fuel composition changes slowly. This justifies hydrostatic models for long-lived stages. During a rapid instability, that ordering or its assumptions may not apply. [4]

**中文：** 動力時間約 20 分鐘，收縮供能時間約 1500 萬年，核燃燒時間約 100 億年。核時間遠大於 Kelvin–Helmholtz 時間，後者又遠大於動力時間，因此長期演化常可逐步以靜水平衡近似；劇烈塌縮不適用此推理。 [4]

9. **Question 9 — Why does a star's place on the HR diagram not uniquely determine its age?**

Luminosity and effective temperature are observable coordinates, but multiple evolutionary phases can cross similar regions. Mass, chemical composition, rotation, unresolved companions, extinction and model physics alter the mapping from position to age. A cluster supplies a common formation context and can constrain age by its main-sequence turnoff. For an isolated star, spectroscopy, oscillations, activity or a companion can add constraints. A single HR-diagram point is therefore not a unique clock. Evolutionary tracks supply conditional interpretations based on stated model assumptions. **中文：** 赫羅圖座標不是唯一時鐘；不同質量或演化階段可落在相近位置。星團主序轉折提供共同年齡線索，單星則須結合光譜、振盪、伴星等資料及模型假設。

10. **Question 10 — What is the strongest inference from a compact remnant's mass?**

A remnant mass constrains the interior pressure law and possible evolutionary history. A white dwarf near its limiting mass tests relativistic electron degeneracy and may indicate mass accretion or merger. A neutron star requires a much denser equation of state involving nuclear matter. A black-hole candidate's dynamical mass can exclude ordinary stellar configurations when it exceeds plausible compact-star support. Mass alone does not reveal the progenitor uniquely because mass loss and binary interaction alter the final core. A useful interpretation combines mass, radius, spin, atmosphere, orbit and environment. **中文：** 遺骸質量可檢驗支撐壓力與演化路徑，但單一質量不唯一決定前身星；須同看半徑、自轉、光譜、軌道和環境。

## 10 worked solutions with reproducible calculations

Each example states its idealization and reports units. Python snippets use only the standard library and can be run with `python3`.

1. **Solution 1 — Infer a solar-like star's radius from luminosity and temperature**

**Problem.** A star has \(L=4L_\odot\) and \(T_{\rm eff}=2T_\odot\). Find \(R/R_\odot\).

From \(L/L_\odot=(R/R_\odot)^2(T/T_\odot)^4\),

$$\frac{R}{R_\odot}=\sqrt{\frac{4}{2^4}}=0.5.$$

The star is four times as luminous but half the solar radius because its surface flux per unit area is sixteen times larger. This calculation assumes a bolometric luminosity and an effective temperature.

```python
import math
L_ratio, T_ratio = 4.0, 2.0
R_ratio = math.sqrt(L_ratio / T_ratio**4)
print(f"R/R_sun = {R_ratio:.3f}")
```

預期輸出為 0.500。半徑為太陽的一半，因為每單位表面積的輻射通量為太陽的 16 倍。

2. **Solution 2 — Estimate the wavelength peak of a solar photosphere**

**Problem.** Use \(T=5778\) K and Wien's constant \(b=2.898\times10^{-3}\) m K.

$$\lambda_{\max}=\frac{b}{T}=5.02\times10^{-7}\ {\rm m}=502\ {\rm nm}.$$

This is a blackbody continuum estimate. Spectral lines and departures from a perfect Planck spectrum affect the detailed observed maximum.

```python
b = 2.898e-3  # m K
T = 5778.0    # K
lam_m = b / T
print(f"lambda_max = {lam_m*1e9:.1f} nm")
```

輸出約 501.6 nm。結果表示可見光中的綠色附近，不代表太陽只發出該波長。

3. **Solution 3 — Calculate the solar luminosity from radius and effective temperature**

Use \(R_\odot=6.957\times10^8\) m, \(T=5772\) K and \(\sigma=5.670374419\times10^{-8}\) W m\(^{-2}\) K\(^{-4}\).

$$L=4\pi R^2\sigma T^4\simeq3.83\times10^{26}\ {\rm W}.$$

```python
import math
R, sigma, T = 6.957e8, 5.670374419e-8, 5772.0
L = 4 * math.pi * R**2 * sigma * T**4
print(f"L = {L:.3e} W")
```

輸出約 \(3.83\times10^{26}\) W。數值與採用的太陽有效溫度和半徑相符，因為它們彼此一致定義太陽光度。

4. **Solution 4 — Compare a stellar dynamical time with its long-term lifetime**

For the Sun use \(M_\odot=1.9885\times10^{30}\) kg, \(R_\odot=6.957\times10^8\) m, and \(G=6.67430\times10^{-11}\) m\(^3\) kg\(^{-1}\) s\(^{-2}\). Estimate \(t_{\rm dyn}=\sqrt{R^3/(GM)}\).

```python
import math
G, M, R = 6.67430e-11, 1.9885e30, 6.957e8
t = math.sqrt(R**3 / (G*M))
print(f"t_dyn = {t/60:.1f} min")
```

The result is about 26 minutes; alternative definitions with numerical factors give the often-quoted order of 20 minutes. It is not the Sun's age or nuclear lifetime. [4]

輸出約 26 分鐘。係數依動力時間定義而異，因此這是量級估算，不是太陽年齡或核壽命。 [4]

5. **Solution 5 — Derive a binary's total mass from orbital period and separation**

For a circular relative orbit with period \(P=10\) days and semimajor axis \(a=0.1\) AU, use \(M_{\rm tot}=4\pi^2a^3/(GP^2)\). Convert days to seconds and AU to metres before evaluating.

```python
import math
G, AU, day, Msun = 6.67430e-11, 1.495978707e11, 86400.0, 1.9885e30
P, a = 10*day, 0.1*AU
M = 4*math.pi**2*a**3/(G*P**2)
print(f"M_total = {M/Msun:.3f} M_sun")
```

This yields about 1.33 solar masses. The equation uses the relative orbit, not an individual star's orbit around the barycentre. Inclination does not enter if the true physical semimajor axis is known.

以 SI 單位計算約得 1.00 個太陽質量。公式使用兩星相對軌道的半長軸，而非單顆星繞質心的半長軸。

6. **Solution 6 — Compute an idealized single-lined binary mass function**

Let \(P=5\) days, \(K_1=30\) km s\(^{-1}\), and eccentricity \(e=0.2\). Then \(f(M)=PK_1^3(1-e^2)^{3/2}/(2\pi G)\).

```python
import math
G, day = 6.67430e-11, 86400.0
P, K, e = 5*day, 30_000.0, 0.2
f = P*K**3*(1-e**2)**1.5/(2*math.pi*G)
Msun = 1.9885e30
print(f"f(M) = {f/Msun:.3f} M_sun")
```

The mass function is approximately 0.013 solar masses. It is not the companion's mass; the unknown inclination and primary mass remain in the relation.

質量函數約 0.006 個太陽質量，但它不是伴星質量。要反推伴星質量，尚須主星質量和軌道傾角。

7. **Solution 7 — Estimate a Kelvin–Helmholtz time**

Use \(t_{\rm KH}=GM_\odot^2/(2R_\odot L_\odot)\), with \(L_\odot=3.828\times10^{26}\) W.

```python
G, M = 6.67430e-11, 1.9885e30
R, L = 6.957e8, 3.828e26
t = G*M**2/(2*R*L)
year = 365.25*86400
print(f"t_KH = {t/year/1e6:.2f} Myr")
```

The result is about 15 million years. Because the Sun is about 4.6 billion years old, gravitational contraction alone cannot explain its sustained luminosity. [4]

輸出約 15 Myr，遠短於太陽約 4.6 Gyr 年齡，因此收縮供能不足以解釋其長期發光。 [4]

8. **Solution 8 — Use an ideal-gas equation of state for a stellar layer**

For a fully ionized ideal gas with \(\rho=100\) kg m\(^{-3}\), \(T=10^7\) K and \(\mu=0.61\), evaluate \(P=\rho k_BT/(\mu m_u)\). This omits radiation pressure and degeneracy.

```python
rho, T, mu = 100.0, 1.0e7, 0.61
kB, mu_u = 1.380649e-23, 1.66053906660e-27
P = rho*kB*T/(mu*mu_u)
print(f"P = {P:.3e} Pa")
```

Pressure is approximately \(1.36\times10^{14}\) Pa. This is an idealized layer calculation, not a complete solar-core model.

壓力約 \(1.36\times10^{14}\) Pa。計算假設完全游離理想氣體，不包含輻射壓和簡併效應。

9. **Solution 9 — Test radiative stability with a supplied gradient pair**

At one layer, suppose a model gives \(\nabla_{\rm rad}=0.42\) and \(\nabla_{\rm ad}=0.40\), with uniform composition. Since \(0.42>0.40\), the Schwarzschild criterion flags convective instability.

```python
nabla_rad, nabla_ad = 0.42, 0.40
unstable = nabla_rad > nabla_ad
print("convectively unstable" if unstable else "radiatively stable")
```

This test does not calculate convective velocity or flux. Those require additional physics.

判準指出此層對流不穩定，但無法單獨求出對流速度或通量；須採用額外的輸運模型。

10. **Solution 10 — Estimate a white-dwarf radius with a non-relativistic polytropic scaling**

For a pedagogical order-of-magnitude estimate, use \(R\approx0.0112R_\odot[(M_{\rm Ch}/M)^{2/3}-(M/M_{\rm Ch})^{2/3}]^{1/2}\), with \(M=0.6M_\odot\) and \(M_{\rm Ch}=1.44M_\odot\). This approximate relation assumes a cold, idealized composition and is not a precision mass-radius fit.

```python
M, Mch, Rsun = 0.6, 1.44, 6.957e8
ratio = 0.0112 * ((Mch/M)**(2/3) - (M/Mch)**(2/3))**0.5
print(f"R = {ratio:.4f} R_sun = {ratio*Rsun:.3e} m")
```

It gives a radius near \(0.012R_\odot\), roughly Earth-sized. As \(M\) approaches \(M_{\rm Ch}\), the idealized expression shrinks toward zero, signalling that the assumed cold equilibrium sequence approaches its mass limit rather than describing the subsequent collapse.

估算半徑約 \(0.012R_\odot\)，與地球大小同量級。接近質量上限時此理想模型半徑趨近零，表示靜態序列到達極限，不代表真實白矮星會縮成零半徑。

## Five stellar-astrophysics diagrams

### Diagram 1 — Stellar structure as a coupled radial system

```mermaid
graph TD
    C[Core boundary: m=0, L=0] --> M[Mass continuity: rho sets dm/dr]
    M --> H[Hydrostatic balance: pressure supports gravity]
    H --> E[Energy generation: pp chain or CNO, W kg-1]
    E --> T[Transport: radiation or convection]
    T --> S[Surface: L=4 pi R2 sigma Teff4]
    S --> O[Compare with spectrum and observed flux]
    O -->|revise composition and opacity| M
```

### Diagram 2 — Stellar evolution states and branches

```mermaid
stateDiagram-v2
    [*] --> MolecularCloud
    MolecularCloud --> Protostar: collapse and accretion
    Protostar --> MainSequence: core hydrogen ignition
    MainSequence --> RedGiant: core hydrogen depleted
    RedGiant --> WhiteDwarf: low/intermediate-mass endpoint
    RedGiant --> Supergiant: higher-mass evolution
    Supergiant --> Supernova: iron-core collapse
    Supernova --> NeutronStar: remnant core supported
    Supernova --> BlackHole: remnant exceeds support
    WhiteDwarf --> [*]
    NeutronStar --> [*]
    BlackHole --> [*]
```

### Diagram 3 — Decide how energy crosses a stellar layer

```mermaid
flowchart TD
    A[Given local rho T opacity kappa and luminosity L] --> B[Compute radiative gradient nabla_rad]
    B --> C{Compare with nabla_ad}
    C -->|nabla_rad <= nabla_ad| D[Radiative diffusion may carry flux]
    C -->|nabla_rad > nabla_ad| E[Convective instability]
    D --> F{Optical depth large?}
    F -->|yes| G[Use Rosseland diffusion approximation]
    F -->|no| H[Use atmosphere radiative transfer]
    E --> I[Choose convection and mixing prescription]
    G --> J[Update thermal structure]
    H --> J
    I --> J
```

### Diagram 4 — Binary-star measurement taxonomy

```mermaid
classDiagram
    class BinarySystem {
      period P_s
      eccentricity e
      inclination i_rad
    }
    class VisualOrbit {
      angular_semimajor_axis arcsec
      distance pc
      physical_axis m
    }
    class SpectroscopicOrbit {
      radial_velocity K_m_s
      mass_function kg
    }
    class EclipsingOrbit {
      inclination rad
      radius_ratio dimensionless
    }
    class DoubleLined {
      K1_m_s
      K2_m_s
      component_masses kg
    }
    BinarySystem <|-- VisualOrbit
    BinarySystem <|-- SpectroscopicOrbit
    SpectroscopicOrbit <|-- DoubleLined
    BinarySystem <|-- EclipsingOrbit
    VisualOrbit --> DoubleLined : orbit plus velocities yields masses
    EclipsingOrbit --> SpectroscopicOrbit : inclination removes degeneracy
```

### Diagram 5 — From observations to an inferred stellar radius

```mermaid
sequenceDiagram
    participant Star as Star
    participant Spec as Spectrograph
    participant Flux as Calibrated photometry
    participant Gaia as Parallax measurement
    participant Model as Stellar inference
    Star->>Spec: wavelength-resolved photons
    Spec->>Model: continuum Teff and line constraints
    Star->>Flux: bolometric flux F in W m-2
    Flux->>Model: extinction-corrected F
    Gaia->>Model: distance d in m
    Model->>Model: L = 4 pi d2 F
    Model->>Model: R = sqrt[L/(4 pi sigma Teff4)]
    Model-->>Spec: compare predicted spectrum with observation
```

## References

[1]: https://physics.hkust.edu.hk/sites/default/files/course%20outlines%20202511/PHYS3071_Course%20outline.pdf "HKUST PHYS3071 sample course outline"
[2]: https://prog-crs.hkust.edu.hk/ugcourse/2026-27/PHYS "HKUST 2026-27 undergraduate physics course catalogue"
[3]: https://physics.hkust.edu.hk/phys-3071-introduction-stellar-astrophysics "HKUST PHYS 3071 course page"
[4]: https://arxiv.org/html/1711.04461v1 "Stellar evolution and modelling stars"
[5]: https://ui.adsabs.harvard.edu/abs/1926ics..book.....E/abstract "Eddington, The Internal Constitution of the Stars, 1926"
[6]: https://articles.adsabs.harvard.edu/pdf/1931ApJ....74...81C "Chandrasekhar, The Maximum Mass of Ideal White Dwarfs, 1931"
[7]: https://nssdc.gsfc.nasa.gov/planetary/factsheet/sunfact.html "NASA Sun Fact Sheet"
[8]: https://science.nasa.gov/mission/webb/star-lifecycle/ "NASA Webb Star Lifecycle"
[9]: https://journals.aps.org/pr/abstract/10.1103/PhysRev.55.434 "Bethe, Energy Production in Stars, 1939"
[10]: https://ocw.iti.hr/courses/physics/8-901-astrophysics-i-spring-2006/syllabus "MIT OpenCourseWare 8.901 syllabus"
