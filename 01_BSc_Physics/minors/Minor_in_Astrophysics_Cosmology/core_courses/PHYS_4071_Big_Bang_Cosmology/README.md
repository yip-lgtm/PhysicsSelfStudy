# PHYS — Big Bang Cosmology and Inflation

> **PHYS 4071 · advanced undergraduate cosmology**
> **Prerequisites:** PHYS 2022 and PHYS 2124, MATH 2351, or MATH 2352.
> **課程定位：** 以廣義相對論、熱力學及粒子物理研究宇宙的膨脹、熱史、觀測證據與早期暴脹。

HKUST lists the Robertson–Walker metric, Friedmann equation, spacetime evolution, thermal history, Big-Bang nucleosynthesis (BBN), the cosmic microwave background (CMB), dark matter, dark energy, and inflation as PHYS 4071 topics. Its 2024–25 outline emphasizes tensors, natural units, homogeneity and isotropy, cosmological thermodynamics, CMB measurement, and dark-matter searches.[1] This guide follows that scope and uses Planck 2018 results as a quantitative reference, not as a claim that the course has a single exclusive parameter set.[2]

## 問題 1：5 個核心心智模型
**Question 1: What five mental models organize modern cosmology?**

1. **Symmetry turns gravity into a tractable expansion problem.** Homogeneity and isotropy reduce the Einstein equations to evolution equations for a scale factor, rather than a general spacetime metric. For a spatially flat universe, the first Friedmann equation is $H^2=(8\pi G/3)\rho+\Lambda c^2/3$. Here $H=\dot a/a$ and $\rho$ is mass-equivalent density. Robertson and Walker established the symmetric metric in 1935 and 1936; Friedmann found dynamical solutions in 1922.[3] A symmetry assumption is a model choice, not a statement that every location in the real universe is identical.

2. **Expansion couples geometry to the equation of state.** Local energy conservation gives $\dot\rho+3H(\rho+p/c^2)=0$. Thus nonrelativistic matter dilutes as $a^{-3}$, radiation as $a^{-4}$, and a cosmological constant remains constant. The extra radiation factor comes from photon redshift. Friedmann dynamics therefore link the composition of the universe to its age, distances, and changing expansion rate.

3. **Thermal history is an ordered sequence of physical thresholds.** As the universe expands and cools, particle species become nonrelativistic, annihilate, or decouple. Entropy conservation in a comoving volume implies $g_{*s}(T)T^3a^3=\text{constant}$ when the plasma remains in equilibrium. Measured light-element abundances test BBN during the first minutes; the CMB tests the plasma near recombination, roughly 380,000 years after the hot early phase.[4] These probes test different epochs and different parts of the model.

4. **The CMB is a statistical map of initial conditions filtered by later physics.** Temperature and polarization angular spectra encode acoustic oscillations, diffusion damping, gravitational lensing, and reionization. Planck 2018 reports $n_s=0.965\pm0.004$ for the scalar spectral index and, under base-$\Lambda$CDM assumptions, $H_0=67.4\pm0.5\ \mathrm{km\,s^{-1}\,Mpc^{-1}}$.[2] Parameters are inferred by comparing a forward model of the sky with calibrated maps and foreground models.

5. **Inflation is a testable dynamical hypothesis, not a direct photograph of the beginning.** Accelerated expansion requires $\ddot a>0$, or equivalently $\rho+3p/c^2<0$ in a flat universe without separately written $\Lambda$. A slowly rolling scalar field can produce this stress and stretch quantum fluctuations to cosmological scales. The observed nearly scale-invariant scalar spectrum is compatible with simple slow-roll predictions. Planck plus BK15 gives $r_{0.002}<0.056$ at 95% confidence, constraining models rather than proving a unique inflaton.[5]

## 問題 2：3 個真正的理論分歧
**Question 2: Where do cosmologists disagree, and what is the strongest case on each side?**

1. **Is inflation the best explanation of the primordial conditions?** Guth (1981) showed how a brief accelerated phase could address the horizon, flatness, and unwanted-relic problems of the hot Big Bang.[6] Supporters point to its causal mechanism and the observed near scale-invariance of primordial scalar fluctuations. Critics emphasize that the inflaton and its potential are not identified, many potentials can fit current data, and a definitive primordial tensor signal has not been established. The measured spectrum supports a class of predictions, not every inflation model.

2. **Is late-time acceleration a cosmological constant or evolving dark energy?** In $\Lambda$CDM, vacuum energy has constant density and equation-of-state parameter $w=-1$. A dynamical field such as quintessence permits $w(a)$ to evolve. The constant-$\Lambda$ model is economical and fits CMB, BAO, and supernova data well; dynamical models offer ways to alter expansion history but add degrees of freedom and have not been required by the cited Planck analysis.[2] This is a model-selection issue, not a dispute about whether measured distance-redshift relations show acceleration.

3. **How should the Hubble-constant difference be interpreted?** Planck's $H_0$ is inferred within a specified early-universe model, whereas distance-ladder results are calibrated locally. The Planck collaboration reported a $3.6\sigma$ difference from the local measurements considered in its 2018 analysis.[2] One view treats it as evidence for new physics before recombination, such as additional radiation or early dark energy. Another emphasizes calibration, selection effects, and the need for independent cross-checks. Either explanation must fit the CMB peak structure, BAO, supernovae, and local distance indicators together.

## 問題 3：10 個深度問題
**Question 3: Ten questions that test reasoning rather than recall**

1. **Why does homogeneity and isotropy lead to one scale factor?** Explain which spatial transformations preserve the metric and why this does not imply that galaxies remain fixed in physical distance.
2. **How do the two Friedmann equations follow from the Einstein equations and stress-energy conservation?** Identify the assumptions and show why the acceleration equation is not independent once conservation is imposed.
3. **Why does radiation density scale as $a^{-4}$ while matter scales as $a^{-3}$?** Separate number dilution from energy redshift.
4. **What does the angular scale of the first CMB acoustic peak constrain?** Relate the sound horizon at last scattering to angular-diameter distance and explain geometric degeneracy.
5. **How can BBN constrain the baryon density and relativistic particle content?** Trace the neutron-proton ratio, freeze-out, and deuterium bottleneck to predicted abundances.
6. **What observation distinguishes dark matter from a modified expansion history?** Compare gravitational evidence across galaxies, lensing, clusters, and the CMB with direct non-gravitational searches.
7. **Which conditions make a canonical scalar field drive inflation?** Derive $\rho_\phi+3p_\phi/c^2<0$ and state the slow-roll approximations.
8. **How do quantum fluctuations during inflation become classical statistical perturbations?** Describe horizon exit, squeezing, and the transfer of curvature perturbations without claiming a measured microscopic inflaton.
9. **What can a tensor-to-scalar limit establish?** Interpret $r$ as a primordial-spectrum ratio and explain why a non-detection constrains energy scales only within model assumptions.
10. **How would you test whether a proposed cosmological parameter shift is real?** Design a joint likelihood check that includes foregrounds, calibration, covariance, and independent probes.

## 深入 1：由對稱性到 Friedmann 動力學
**Deep Dive 1: From symmetry to Friedmann dynamics**

A homogeneous and isotropic spatial slice has constant curvature $k$ and one dimensionless scale factor $a(t)$. In spherical comoving coordinates, the Robertson–Walker line element is $ds^2=-c^2dt^2+a^2(t)[dr^2/(1-kr^2)+r^2d\Omega^2]$. The coordinates $r,\theta,\phi$ label comoving positions; proper distances at fixed cosmic time grow with $a(t)$. We conventionally set $a_0=1$, so redshift satisfies $1+z=a_0/a$ for freely propagating photons. This derivation assumes the cosmological principle on sufficiently large scales. It does not erase local structure.

廣義相對論將物質能量與時空幾何相連。對完美流體及 Robertson–Walker 對稱性，Einstein 方程化成 Friedmann 方程；第一式約束瞬時膨脹率，第二式描述其加速或減速。引入密度參數時，曲率可寫成 $\Omega_k=-kc^2/(a_0^2H_0^2)$。這種寫法讓觀測者用 $H_0$、物質密度、輻射密度和曲率組合，預測距離與宇宙年齡。要留意 $k$ 的慣例取值與尺度因子正規化；不同教材可能把曲率半徑吸收到 $r$ 或 $a$ 中。[3]

A useful check is the matter-only, flat, zero-$\Lambda$ limit. Then $H^2\propto a^{-3}$, so $\dot a/a\propto a^{-3/2}$ and integration gives $a\propto t^{2/3}$. For radiation domination, $H^2\propto a^{-4}$ and $a\propto t^{1/2}$. These power laws are asymptotic idealizations; transitions occur when the dominant energy density changes.

## 深入 2：宇宙學熱史與原初核合成
**Deep Dive 2: Thermal history and Big-Bang nucleosynthesis**

In an expanding equilibrium plasma, the temperature falls approximately as $T\propto a^{-1}$ while the effective relativistic degrees of freedom remain fixed. When a species annihilates, its entropy heats species still coupled to it. The entropy density is $s=(2\pi^2/45)g_{*s}T^3$ in natural units $k_B=\hbar=c=1$. Conservation of entropy in a comoving volume, $sa^3=\text{constant}$, is a reliable approximation for adiabatic expansion. It is not valid across an entropy-producing event without accounting for that production.

早期宇宙的弱作用令中子與質子互相轉換；膨脹冷卻令反應率低於膨脹率後，比例逐漸凍結。稍後氘核可以存活，核合成快速製造氦-4，亦留下氘和少量鋰。預測受重子光子比、有效中微子數及核反應率影響。觀測氘與氦丰度可與 CMB 推得的重子密度互相比較。Planck 2018 指出標準 BBN 的氦及氘豐度預測與觀測相符。[2] 這是跨時期的一致性檢驗，並不表示所有核反應截面或早期新物理都已無誤差。

For a radiation-dominated flat universe, $H=1/(2t)$ in the idealized solution and $H^2=(8\pi G/3)\rho$. In natural units, the energy density is $\rho=(\pi^2/30)g_*T^4$. These relations show why a change in relativistic species alters the expansion rate and thus neutron freeze-out. When quoting temperatures, distinguish energy units such as MeV from kelvin; $1\ \mathrm{MeV}/k_B\simeq1.16\times10^{10}\ \mathrm K$.

## 深入 3：CMB、聲學峰與參數推論
**Deep Dive 3: CMB acoustic peaks and parameter inference**

Before recombination, photons and baryons formed a tightly coupled plasma. Gravity compressed overdense regions while photon pressure resisted compression, producing acoustic oscillations. The characteristic comoving sound horizon at photon decoupling is $r_s(z_*)=\int_{z_*}^{\infty}c_s(z)\,dz/H(z)$. Its angular size is approximately $\theta_*=r_s(z_*)/D_A^{\rm com}(z_*)$, where the denominator is the comoving angular-diameter distance. The observed peak spacing constrains this ratio very precisely. Distinct combinations of curvature, dark energy, and $H_0$ can preserve a similar angular scale, so additional data break the geometric degeneracy.

CMB 溫度與偏振圖包含儀器雜訊、銀河前景、點源及透鏡效應。分析者由頻率圖分離前景，再以功率譜與協方差建立似然，將物理模型映射至觀測量。Planck 2018 的 base-$\Lambda$CDM 聯合分析給出 $\Omega_c h^2=0.120\pm0.001$、$\Omega_bh^2=0.0224\pm0.0001$ 和 $n_s=0.965\pm0.004$；其推導出的 $H_0$ 是模型依賴的。[2] 數值須連同資料組合及信賴區間讀取，不能把條件式估計當成直接量測。

The acoustic scale is a compressed summary, not a substitute for the full temperature, polarization, lensing, and large-scale-structure likelihoods. A reproducible analysis records the mask, beam, calibration, foreground parameterization, covariance, and data release. This is the practical meaning of treating cosmological inference as a forward model rather than reading one number from a plot.

## 深入 4：暗物質與暗能量如何進入模型
**Deep Dive 4: Dark matter and dark energy in the expansion model**

Cold dark matter is modeled as a pressureless component on large scales. It clusters gravitationally and contributes to the matter density in the Friedmann equation. Evidence is indirect and comes from distinct systems: galaxy rotation, gravitational lensing, cluster dynamics, and structure growth. Laboratory searches test possible particle interactions but a null result in one detector does not remove gravitational evidence. The physical identity of dark matter remains unknown.

暗能量描述晚期加速所需的有效成分。在標準模型中，宇宙常數的壓力為 $p_\Lambda=-\rho_\Lambda c^2$，密度不隨尺度因子稀釋。對一般成分，若 $w=p/(\rho c^2)$ 為常數，守恆方程給出 $\rho\propto a^{-3(1+w)}$。超新星距離、BAO 標尺及 CMB 幾何互相約束膨脹史。Planck 與 BAO、超新星的組合在其研究範圍內與 $w_0=-1.03\pm0.03$ 相容。[2] 這個結果限制簡單的常數 $w$ 模型，並沒有辨認暗能量的微觀機制。

A useful reasoning habit is to separate background expansion from perturbation growth. Two models may have similar $H(z)$ yet predict different growth of structure or lensing. Hence the test uses more than a Hubble diagram. Current tensions motivate joint tests, but adding a new component must improve the full multi-probe fit without spoiling early-universe observables.

## 深入 5：暴脹、量子起源與觀測限制
**Deep Dive 5: Inflation, quantum origin, and observational limits**

For a canonical scalar field in a spatially flat universe, $\rho_\phi=\dot\phi^2/(2c^2)+V(\phi)$ and $p_\phi=\dot\phi^2/(2c^2)-V(\phi)$ when $\phi$ is normalized so that $V$ is an energy density. Potential domination makes $\rho_\phi+3p_\phi/c^2<0$, giving accelerated expansion. In slow roll, kinetic energy is small and $3H\dot\phi\simeq-V'(\phi)$ in natural-unit conventions. The model predicts scalar and tensor primordial perturbations whose spectra depend on the potential and gravitational theory.[7]

暴脹令原本微觀的量子模態被拉伸到哈勃尺度以上。其曲率擾動後來成為 CMB 各向異性和大尺度結構的初始條件。標量譜的振幅與傾斜可由 CMB 約束；張量模態可能留下 B 模偏振訊號。Planck 2018 的 $n_s=0.9649\pm0.0042$ 及 Planck+BK15 的 $r_{0.002}<0.056$（95% CL）偏好部分凹勢慢滾模型，但結論依賴單場 Einstein 重力框架。[5] 單一上限不會選出唯一勢能，也不會直接測得暴脹場。

Inflation addresses causal contact and curvature dilution under specific assumptions about the pre-inflationary state and reheating. The duration, reheating temperature, field content, and potential remain model-dependent. A sound interpretation distinguishes three levels: the hot Big Bang thermal history is strongly supported by several independent observations; accelerated expansion in the early universe is an explanatory framework with successful predictions; the microscopic cause of inflation is not yet identified.[5][7]

## 自測 1：由度規得到尺度因子觀測關係
**Self-test and solution 1: Derive redshift from the metric**

**問題 / Question.** For radial light in a flat Robertson–Walker metric, derive $1+z=a_0/a_e$ and explain why comoving galaxies can have growing proper separation without locally moving through space faster than light.

**解答 / Solution.** Set $ds^2=0$ and $d\Omega=0$, giving $c\,dt/a(t)=dr$ for an outward radial ray. Successive wave crests travel the same comoving interval, so $\int_{t_e}^{t_0}c\,dt/a(t)$ is equal for both crests. For a short period, this yields $\Delta t_0/a_0=\Delta t_e/a_e$. Since frequency is inverse period, $\nu_0/\nu_e=a_e/a_0$. Thus $1+z=\lambda_0/\lambda_e=a_0/a_e$. A comoving galaxy has fixed coordinate $r$, while proper distance $D=a(t)r$ changes because the metric evolves. This recession is the change of large-scale distance, not a local material object overtaking a nearby light beam.

```python
# Calculate redshift for a photon emitted at a_e = 0.25 when a_0 = 1.
a_e, a_0 = 0.25, 1.0
z = a_0 / a_e - 1
print(f"z = {z:.1f}")
```

The output is $z=3.0$. The calculation checks the scale-factor convention; it does not infer either scale factor independently from one observed spectrum.

## 自測 2：從守恆律推導物質稀釋
**Self-test and solution 2: Derive matter-density scaling**

**問題 / Question.** Starting with $\dot\rho+3H\rho=0$ for pressureless matter, show that $\rho_m\propto a^{-3}$ and find the density ratio between $a=0.5$ and today.

**解答 / Solution.** Substitute $H=\dot a/a$ to obtain $\dot\rho/\rho=-3\dot a/a$. Integrating both sides gives $\ln\rho=-3\ln a+C$. Exponentiation gives $\rho=C'a^{-3}$. With $a_0=1$, the density at $a=0.5$ is $0.5^{-3}=8$ times today's density. This factor reflects dilution of conserved particle number in an expanding physical volume. For radiation one adds the energy-redshift factor, so $\rho_r\propto a^{-4}$.

```python
scale_factor = 0.5
ratio = scale_factor ** -3
print(f"rho(a)/rho(today) = {ratio:.0f}")
```

This derivation assumes no matter creation or transfer to another component. If a model includes interacting dark energy, the separate matter continuity equation changes even if total stress-energy is conserved.

## 自測 3：判斷加速膨脹條件
**Self-test and solution 3: Determine when expansion accelerates**

**問題 / Question.** Use $\ddot a/a=-(4\pi G/3)(\rho+3p/c^2)+\Lambda c^2/3$ to state the acceleration condition for a single component with $\Lambda=0$ and constant $w$.

**解答 / Solution.** Insert $p=w\rho c^2$. The bracket becomes $\rho(1+3w)$. For positive density, acceleration requires $1+3w<0$, or $w<-1/3$. Dust has $w=0$ and decelerates; radiation has $w=1/3$ and decelerates more strongly. A cosmological constant has $w=-1$ and accelerates. This is a statement about the component's pressure and density in the specified homogeneous model, not a local force law.

```python
components = {"radiation": 1/3, "matter": 0.0, "Lambda": -1.0}
for name, w in components.items():
    print(name, "accelerates" if w < -1/3 else "does not accelerate")
```

The test is intentionally limited to a constant equation of state and one component. Multiple components require summing their contributions in the acceleration equation.

## 自測 4：比較物質與輻射主導解
**Self-test and solution 4: Compare matter- and radiation-dominated expansion**

**問題 / Question.** Given $\rho\propto a^{-n}$ in a flat universe with no $\Lambda$, derive the power-law index $a(t)\propto t^q$ and evaluate it for matter and radiation.

**解答 / Solution.** Friedmann gives $(\dot a/a)^2\propto a^{-n}$, hence $\dot a\propto a^{1-n/2}$. Separate variables: $a^{n/2-1}da\propto dt$. Integration yields $a^{n/2}\propto t$, or $q=2/n$. Matter has $n=3$, therefore $q=2/3$. Radiation has $n=4$, therefore $q=1/2$. Radiation expansion decelerates more strongly because its pressure contributes to gravity and its energy density redshifts faster.

```python
for label, n in (("matter", 3), ("radiation", 4)):
    q = 2 / n
    print(f"{label}: a(t) proportional to t^{q:.3f}")
```

The answer applies only while one component dominates. Near matter-radiation equality neither pure power law gives the full solution.

## 自測 5：計算臨界密度與單位
**Self-test and solution 5: Estimate the critical density**

**問題 / Question.** For $H_0=67.4\ \mathrm{km\,s^{-1}\,Mpc^{-1}}$, calculate $\rho_{c0}=3H_0^2/(8\pi G)$ in $\mathrm{kg\,m^{-3}}$. Use $1\ \mathrm{Mpc}=3.0857\times10^{22}\ \mathrm m$ and $G=6.6743\times10^{-11}\ \mathrm{m^3\,kg^{-1}\,s^{-2}}$.

**解答 / Solution.** Convert the Hubble constant to SI: $H_0=67.4\times10^3/(3.0857\times10^{22})\ \mathrm{s^{-1}}$. Substitute the result and Newton's constant into the critical-density formula. The result is approximately $8.53\times10^{-27}\ \mathrm{kg\,m^{-3}}$. This is the mass-equivalent density for a spatially flat universe at the present epoch. It is not the density of ordinary baryons alone.

```python
import math
H0 = 67.4e3 / 3.0857e22  # s^-1
G = 6.6743e-11           # m^3 kg^-1 s^-2
rho_c = 3 * H0**2 / (8 * math.pi * G)
print(f"rho_c = {rho_c:.3e} kg m^-3")
```

The dimensional check gives $[H^2/G]=\mathrm{kg\,m^{-3}}$. A common error is to square the numerical value in km/s/Mpc before converting to SI.

## 自測 6：利用角聲學尺度理解幾何簡併
**Self-test and solution 6: Interpret the acoustic angle**

**問題 / Question.** If the comoving sound horizon is $r_s=144\ \mathrm{Mpc}$ and the comoving angular-diameter distance is $D=13{,}900\ \mathrm{Mpc}$, estimate $\theta_*$ in radians and degrees. What does holding $\theta_*$ fixed fail to determine by itself?

**解答 / Solution.** The small-angle relation is $\theta_*=r_s/D$. Numerically this is $144/13900=0.01036$ radians. Multiplying by $180/\pi$ gives about $0.593$ degrees. The ratio constrains a combination of early sound-horizon physics and later distance-redshift geometry. It does not uniquely determine curvature, dark energy, and $H_0$ separately; different parameter combinations can preserve a similar angle.

```python
import math
rs_mpc, distance_mpc = 144.0, 13900.0
theta_rad = rs_mpc / distance_mpc
theta_deg = math.degrees(theta_rad)
print(f"theta* = {theta_rad:.5f} rad = {theta_deg:.3f} deg")
```

This toy calculation ignores projection details and peak physics. Precision parameter inference fits the complete spectra and likelihood, including lensing and polarization.

## 自測 7：檢驗暴脹慢滾參數
**Self-test and solution 7: Check potential slow roll**

**問題 / Question.** For a canonical scalar with $V(\phi)>0$, explain why $\dot\phi^2/2\ll V$ produces acceleration in natural units. Evaluate $\epsilon_V=(M_{\rm Pl}^2/2)(V'/V)^2$ when $M_{\rm Pl}V'/V=0.1$.

**解答 / Solution.** In natural units, $\rho_\phi=\dot\phi^2/2+V$ and $p_\phi=\dot\phi^2/2-V$. Therefore $\rho_\phi+3p_\phi=2\dot\phi^2-2V$. Potential domination makes this sum negative, so $\ddot a>0$ in the flat Friedmann acceleration equation. With the specified dimensionless slope, $\epsilon_V=0.1^2/2=0.005$. A value below unity is consistent with slow roll in the potential approximation, but it does not establish that the field equations, reheating, or initial conditions are satisfactory.

```python
slope = 0.1  # M_Pl * V_prime / V
epsilon_V = slope**2 / 2
print(f"epsilon_V = {epsilon_V:.4f}; slow-roll potential condition: {epsilon_V < 1}")
```

The reduced Planck mass convention is used in this definition. Other definitions can shift factors of $8\pi$, so always state the convention before comparing values.

## 自測 8：解讀 Planck 暴脹限制
**Self-test and solution 8: Interpret a tensor-to-scalar bound**

**問題 / Question.** Planck 2018 combined with BK15 reports $r_{0.002}<0.056$ at 95% confidence. If a model predicts $r=0.08$ at the same pivot scale, how should it be judged?

**解答 / Solution.** The model prediction lies above the stated upper bound and is therefore disfavored under the data combination and assumptions used for that constraint. The pivot scale matters because the tensor-to-scalar ratio can vary with wavenumber. The confidence limit is not a direct detection and does not mean there is a 95% probability that $r$ is below the limit in every possible model. Planck and BK15 constrain the primordial spectra after foreground and instrumental modeling. A different tensor spectrum or extension to the cosmological model requires a correspondingly different likelihood analysis.[5]

```python
r_limit_95 = 0.056
r_model = 0.08
print("above quoted limit" if r_model > r_limit_95 else "below quoted limit")
```

A bound constrains parameter space. It does not by itself establish the inflationary mechanism or its energy scale without the model relation between $r$ and energy density.

## 自測 9：分辨暗物質的證據與粒子身分
**Self-test and solution 9: Separate evidence from identity**

**問題 / Question.** A detector reports no dark-matter scattering events. Does this refute dark matter? Construct the inference carefully.

**解答 / Solution.** A null result excludes interaction strengths and masses within that experiment's exposure, background model, and detection channel. It does not erase independent gravitational observations such as galaxy dynamics, lensing, cluster mass estimates, or CMB constraints on matter density. Those observations establish a gravitationally important component in the cosmological model but do not uniquely identify its particle. A strong combined conclusion asks whether one candidate explains the gravitational data and remains consistent with laboratory, astrophysical, and cosmological limits. The distinction is between evidence for a component and evidence for a particular microphysical identity.

```python
# Demonstrate that a null result constrains only the tested parameter region.
tested_cross_sections = [1e-44, 1e-46, 1e-48]  # illustrative cm^2
excluded_below = 1e-46
for sigma in tested_cross_sections:
    print(sigma, "excluded" if sigma >= excluded_below else "not tested by this toy limit")
```

The threshold above is illustrative, not a real experiment's published limit. Actual exclusions require the detector's response, local halo model, and statistical treatment.

## 自測 10：設計多探針參數檢查
**Self-test and solution 10: Design a joint cosmological consistency test**

**問題 / Question.** A new model raises inferred $H_0$ relative to base-$\Lambda$CDM. Outline a minimal reproducible test that checks whether it also fits CMB, BAO, and supernova data.

**解答 / Solution.** First define the model parameters and compute the predicted CMB temperature, polarization, and lensing spectra. Then evaluate the published CMB likelihood with its nuisance and foreground parameters. Compute the BAO distance ratios and supernova luminosity distances using the same parameter sample. Combine the likelihoods with documented covariances and priors. Compare posterior predictive residuals, goodness of fit, and a model-complexity criterion against the baseline. Repeat with reasonable foreground and calibration alternatives. A higher $H_0$ is not a success if it degrades peak heights or distance residuals elsewhere.

```python
# Minimal bookkeeping pattern; actual likelihoods require validated cosmology packages.
loglike = {"CMB": -1200.0, "BAO": -15.2, "SN": -42.1}
loglike_joint = sum(loglike.values())
for probe, value in loglike.items():
    print(f"{probe}: logL = {value:.1f}")
print(f"joint logL (independent-probe toy sum) = {loglike_joint:.1f}")
```

These invented values only illustrate bookkeeping; they are not measured likelihoods. Real analyses must use the released data products and account for correlated calibration or shared systematics before summing terms.

## 五個課程專屬圖解
**Five course-specific diagrams**

### 圖 1：宇宙成分如何控制膨脹
**Diagram 1: Components determine expansion history**

```mermaid
graph TD
    R[熱早期宇宙] -->|rho_r proportional to a^-4| RD[輻射主導 a proportional to t^1/2]
    M[物質密度 rho_m proportional to a^-3] --> EQ[物質輻射相等]
    RD --> EQ
    EQ --> MD[物質主導 a proportional to t^2/3]
    L[Lambda density constant] -->|晚期相對重要| ACC[加速膨脹]
    MD --> ACC
```

The power laws apply in idealized domination eras. The graph is a causal map of contributions, not a measured timeline scale.

### 圖 2：光子熱史狀態轉換
**Diagram 2: Photon thermal-history state diagram**

```mermaid
stateDiagram-v2
    [*] --> CoupledPlasma: hot ionized plasma
    CoupledPlasma --> Recombination: temperature falls
    Recombination --> FreeStreamingCMB: photons decouple near z about 1100
    FreeStreamingCMB --> ReionizedUniverse: first luminous sources form
    ReionizedUniverse --> ObservedCMB: small optical-depth rescattering
    note right of FreeStreamingCMB: observed relic spectrum today is about 2.725 K
```

Recombination is a gradual transition, not an instantaneous switch. The state labels simplify a continuous ionization history.[4]

### 圖 3：由角功率譜到參數後驗
**Diagram 3: CMB inference workflow**

```mermaid
flowchart TD
    MAP[Frequency maps: temperature and polarization] --> CAL[Beam, calibration, mask]
    CAL --> FG[Foreground and point-source model]
    FG --> CL[Estimate TT, TE, EE, lensing spectra]
    CL --> LIK[Evaluate likelihood with covariance]
    THEORY[Cosmological parameters] --> BOLTZ[Boltzmann solver prediction]
    BOLTZ --> LIK
    LIK --> POST[Posterior constraints and residual checks]
    POST -->|poor residuals| MODEL[Revisit assumptions or nuisance model]
    MODEL --> THEORY
```

### 圖 4：宇宙成分分類與觀測通道
**Diagram 4: Cosmological components and observational channels**

```mermaid
classDiagram
    class Component {
      +density rho
      +pressure p
      +equationOfState w
    }
    class Radiation {
      +w = 1/3
      +rho scales as a^-4
    }
    class Baryons {
      +w approximately 0
      +tested by BBN and CMB
    }
    class ColdDarkMatter {
      +w approximately 0
      +tested gravitationally
    }
    class CosmologicalConstant {
      +w = -1
      +constant density
    }
    Component <|-- Radiation
    Component <|-- Baryons
    Component <|-- ColdDarkMatter
    Component <|-- CosmologicalConstant
```

### 圖 5：原初擾動由暴脹到 CMB 的推論鏈
**Diagram 5: From inflationary perturbations to CMB constraints**

```mermaid
sequenceDiagram
    participant Q as Quantum modes
    participant I as Inflationary expansion
    participant P as Primordial spectra P_R and P_T
    participant T as Thermal transfer and recombination
    participant O as CMB instrument and sky maps
    participant A as Likelihood analysis
    Q->>I: modes begin inside Hubble radius
    I->>P: horizon exit stretches fluctuations
    P->>T: curvature and tensor initial conditions
    T->>O: acoustic temperature and polarization anisotropy
    O->>A: calibrated spectra with noise and foregrounds
    A-->>P: constrain n_s and upper bound on r
```

The sequence is a model-to-data map. It does not claim that a primordial tensor signal has been detected.

## 深度洞察：五個可遷移結論

1. **Geometry is dynamical.** The scale factor follows from Einstein gravity plus a symmetry assumption and a stress-energy model; it is not a synonym for distance to one galaxy.
2. **Different epochs supply independent checks.** BBN probes the first minutes, while the CMB probes the plasma near recombination. Agreement tests the thermal history over a long interval.[2][4]
3. **Precision values are conditional inferences.** Planck's base-$\Lambda$CDM estimates depend on the assumed model and data combination. A parameter label without those conditions is incomplete.[2]
4. **Dark components are inferred at different levels.** Gravitational observations support dark matter's mass contribution, whereas its particle identity remains open. Acceleration is measured through distances and expansion history, while the nature of dark energy remains open.
5. **Inflation is constrained by spectra, not named by them.** The measured scalar tilt and tensor upper limit restrict model families. They do not select a unique potential or reveal the underlying field.[5]

## References

[1]: https://physics.hkust.edu.hk/phys-4071-big-bang-cosmology-and-inflation "HKUST PHYS 4071 course description"
[2]: https://www.aanda.org/articles/aa/full_html/2020/09/aa33910-18/aa33910-18.html "Planck 2018 results VI Cosmological parameters"
[3]: https://ui.adsabs.harvard.edu/abs/1922ZPhy...10..377F/abstract "Friedmann 1922 On the Curvature of Space"
[4]: https://science.nasa.gov/astrophysics/programs/physics-of-the-cosmos/big-bang-and-the-evolution-of-the-universe/ "NASA Big Bang and the Evolution of the Universe"
[5]: https://arxiv.org/abs/1807.06211 "Planck 2018 results X Constraints on inflation"
[6]: https://doi.org/10.1103/PhysRevD.23.347 "Guth 1981 Inflationary universe A possible solution to the horizon and flatness problems"
[7]: https://arxiv.org/abs/0902.1529 "Kinney 2009 TASI Lectures on Inflation"
