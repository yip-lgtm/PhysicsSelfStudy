# MSPY 5120 — Contemporary Physics

> **HKUST MSc Physics · 3 credits · Contemporary research across physics**
> **中英雙語自學指南 / Bilingual self-study guide**

HKUST describes MSPY 5120 as a survey of recent advances in surface science; quantum and two-dimensional materials; soft matter; biophysics; lasers; computational physics; particle physics; and cosmology. The intended outcomes include explaining selected core principles, connecting physics with materials science, engineering, computing and life science, communicating findings, and recognizing technological impact.[1] This guide follows those stated boundaries. It is a study map, not a claim that every topic appears in every year's lecture sequence.

## How to study this course

The course is broad by design. For each topic, identify the physical system, choose an observable, connect it to a model, and state how an experiment or computation could falsify that model. Keep a short bilingual research note: one claim, one equation or figure, one cited source, and one limitation.

Recommended prerequisites are undergraduate quantum mechanics, electromagnetism, thermodynamics/statistical mechanics, and basic numerical methods. Students should be able to manipulate vectors and complex amplitudes, interpret probability distributions, and write short Python programs. The course catalogue lists the outcomes; the prerequisite list here is a practical preparation recommendation rather than an official admission rule.[1]

## 問題 1 — 5 mental models: connect microscopic mechanisms to measurable behavior

### MM1 — Symmetry and dimensionality constrain what can happen

A symmetry is a transformation that leaves the physical description invariant. Its breaking can create an order parameter; its preservation can protect degeneracies or boundary modes. For graphene, the two carbon sublattices form a honeycomb lattice. Near a Dirac point, a low-energy model is

$$H=\hbar v_F(\sigma_x k_x+\sigma_y k_y), \qquad E_\pm(k)=\pm\hbar v_F|k|.$$

Here $v_F$ is about $10^6\ \mathrm{m\,s^{-1}}$ in clean graphene. The linear dispersion gives charge carriers a Dirac-like description, while the two-dimensional lattice makes edges, substrates, and screening unusually important. Novoselov's 2010 Nobel lecture describes graphene as a 2D atomic crystal and discusses its massless-Dirac-carrier behavior.[2] Symmetry arguments predict allowed terms; spectroscopy and transport decide which terms actually occur.

### MM2 — Collective behavior can emerge from simple interactions

Many-body systems cannot generally be understood by adding isolated-particle answers. A useful starting model for interacting electrons is the Hubbard Hamiltonian,

$$H=-t\sum_{\langle i,j\rangle,\sigma}(c^\dagger_{i\sigma}c_{j\sigma}+\mathrm{h.c.})+U\sum_i n_{i\uparrow}n_{i\downarrow}.$$

The hopping energy $t$ favors delocalization; the on-site repulsion $U$ penalizes double occupancy. When $U/t$ is large near one particle per site, insulating and magnetic behavior may emerge even when a one-electron band picture predicts a metal. The model is a controlled simplification, not a full material prediction. Anderson's 1973 resonating-valence-bond proposal and later correlated-material work make this tension a central research question.[3]

### MM3 — Interfaces turn surface structure into a boundary-value problem

At a surface, translation symmetry is broken along the surface normal. A bulk material therefore terminates in a boundary with its own reconstruction, adsorbates, defects, and electronic states. The work function is

$$\Phi=E_{\mathrm{vac}}-E_F,$$

where $E_{\mathrm{vac}}$ is the vacuum energy reference and $E_F$ is the Fermi level. A change in termination or adsorbed species can shift the surface dipole and hence alter $\Phi$. Surface-sensitive photoemission, scanning probes, and diffraction each sample different observables. A surface result is not automatically a bulk result; preparation and contamination must be reported.

### MM4 — Disorder, fluctuations, and noise carry physical information

A measured signal is a sample of a distribution, not an exact underlying value. In a thermal system the fluctuation-dissipation theorem relates equilibrium fluctuations to response. For a coordinate $x$ coupled to a harmonic potential with stiffness $k$, equipartition gives

$$\langle x^2\rangle=\frac{k_B T}{k}.$$

At $T=300\ \mathrm{K}$ and $k=0.01\ \mathrm{N\,m^{-1}}$, this predicts an RMS displacement near $0.64\ \mathrm{nm}$. The estimate assumes classical equilibrium and a harmonic mode. Einstein's 1905 analysis of Brownian motion made molecular-scale fluctuations quantitatively testable.[8] Boltzmann's 1877 statistical treatment connected microscopic states with thermodynamic probability.[9] In soft matter and biophysics, such fluctuations are often the signal rather than experimental nuisance. De Gennes' 1991 Nobel lecture links concepts from liquid crystals and polymers to broad classes of soft matter.[4]

### MM5 — Models become knowledge through a measurement or computation loop

A scientific model maps controllable inputs to predicted observables. The loop is: define the system, derive a prediction, measure or calculate it, compare residuals, then revise assumptions. Density-functional theory (DFT) illustrates the computational version. Hohenberg and Kohn proved that the ground-state density determines the external potential, up to a constant, for the stated ground-state setting.[5] Kohn and Sham introduced practical self-consistent equations using auxiliary orbitals and an exchange-correlation functional.[6]

$$\left[-\frac{\hbar^2}{2m_e}\nabla^2+V_{\mathrm{eff}}[n](\mathbf r)\right]\psi_i=\epsilon_i\psi_i,\qquad n(\mathbf r)=\sum_i f_i|\psi_i(\mathbf r)|^2.$$

DFT is a framework, not an automatic accuracy guarantee. Exchange-correlation approximations, finite cells, basis sets, and convergence thresholds are part of the result and must be tested.

## 問題 2 — 3 divergent views: current questions with competing explanations

### DG1 — What is the right low-energy description of correlated materials?

**Position A — quasiparticles and controlled corrections.** Landau Fermi-liquid theory organizes low-energy excitations as long-lived quasiparticles. Its success in ordinary metals supports perturbative descriptions around a Fermi surface.

**Position B — strong-correlation or fractionalized descriptions.** Anderson's 1973 RVB proposal emphasizes spin-singlet correlations and motivates states that do not reduce to weakly interacting electron quasiparticles.[3] Fractionalization and competing orders may matter in selected regimes.

**Core tension.** Which observables, temperature ranges, and materials require a non-Fermi-liquid description? A phase diagram alone does not select a microscopic theory; spectroscopy, transport, and controlled calculations must discriminate.

### DG2 — How should an electronic-structure calculation trade accuracy for cost?

**Position A — use semilocal DFT for efficient trends.** Local-density and generalized-gradient approximations are affordable for large cells and often useful for structures and relative trends.

**Position B — use higher-level corrections when the observable demands them.** Hybrid functionals, many-body perturbation theory, or quantum chemistry may improve selected gaps and excitations at greater cost.

**Core tension.** There is no method that is uniformly best for every observable. Kohn and Sham's 1965 paper formulated self-consistent equations with exchange and correlation, while practical exchange-correlation functionals remain approximations.[6] A defensible calculation tests convergence and benchmarks the property of interest.

### DG3 — Is a particle-physics discovery a new particle or a statistical fluctuation?

**Position A — a narrow excess may signal new physics.** A reproducible excess with a predicted signature can motivate a particle interpretation.

**Position B — detector effects and look-elsewhere trials can imitate a signal.** Background modelling, calibration, and the number of searched hypotheses affect the evidential strength.

**Core tension.** Discovery requires both statistical significance and independent consistency checks. The Particle Data Group reviews experimental constraints and Standard Model parameters; a candidate must fit more than one attractive plot.[7]

## 問題 3 — 10 deep questions with worked answers

### 1. Q1 — Why does graphene have a linear low-energy dispersion, and what should an experiment observe?

**問題 / Question.** Starting from the honeycomb lattice, explain why the band energy becomes approximately linear near a Dirac point. Give one measurable consequence and one limitation.

**解答 / Answer.** The honeycomb lattice has two carbon sublattices per unit cell. Nearest-neighbor tight binding produces two bands that touch at inequivalent corners of the Brillouin zone. Expanding the band Hamiltonian around a touching point gives a two-component Hamiltonian linear in wavevector, $H=\hbar v_F\boldsymbol{\sigma}\cdot\mathbf{k}$. Its eigenvalues are $E_\pm=\pm\hbar v_F|\mathbf{k}|$.

The group velocity is $v_g=\hbar^{-1}\nabla_k E=\pm v_F\hat{\mathbf{k}}$, so its magnitude is approximately constant near the cone. Angle-resolved photoemission can map the dispersion; transport can probe mobility and carrier density. The linear approximation is local in energy and momentum. Substrates, disorder, interactions, and finite-size edges can change the observed spectrum. Novoselov's 2010 lecture reviews the experimental and conceptual context.[2]

### 2. Q2 — How does a surface adsorbate alter a material's measured work function?

**問題 / Question.** Use the definition of work function to explain why a molecular layer can change electron emission without changing the bulk composition.

**解答 / Answer.** The work function is $\Phi=E_{\mathrm{vac}}-E_F$. An adsorbate can transfer charge or orient a molecular dipole at the surface. This changes the electrostatic potential step between the solid and vacuum, shifting $E_{\mathrm{vac}}$ relative to the bulk Fermi level. The bulk composition can remain unchanged while the measured surface work function moves.

A Kelvin-probe measurement estimates contact potential difference, while photoelectron spectroscopy can locate electronic levels. To separate a chemical effect from contamination, compare a clean prepared surface with controlled coverage and report temperature, pressure, and calibration. A simple dipole-sheet estimate is $\Delta V\approx n_s\mu_\perp/\epsilon_0$, where $n_s$ is dipole density and $\mu_\perp$ is the perpendicular dipole moment. The sign depends on dipole orientation. The estimate neglects depolarization and chemical bonding.

### 3. Q3 — When does the Hubbard model favor localization over itinerancy?

**問題 / Question.** Explain the roles of $t$ and $U$. What qualitative change is expected near half filling as $U/t$ becomes large?

**解答 / Answer.** The hopping term $t$ lowers kinetic energy when electrons spread across sites. The interaction $U$ raises the energy when two electrons occupy one site. At half filling and small $U/t$, a band can conduct. At large $U/t$, double occupancy is costly, charge motion is suppressed, and a Mott insulating state can form.

Virtual hopping still couples neighboring spins. In the strong-coupling limit its scale is approximately $J=4t^2/U$. This can favor antiferromagnetic order on a bipartite lattice. The Hubbard model does not include all orbital, lattice, and long-range Coulomb details of a real compound. A material-specific conclusion needs additional modelling and evidence. Compare resistivity, magnetic susceptibility, and spectral weight rather than inferring a Mott state from one measurement alone.

### 4. Q4 — Why can a molecular motor move directionally in a noisy thermal environment?

**問題 / Question.** Explain how biochemical energy and a nonequilibrium cycle can produce directed motion despite Brownian fluctuations.

**解答 / Answer.** At thermal equilibrium, detailed balance forbids sustained net motion around a closed cycle. A motor consumes chemical free energy, often through ATP hydrolysis, and drives transitions among internal states. If the transition rates are asymmetric along a spatially periodic energy landscape, the cycle can bias steps in one direction.

A minimal kinetic model assigns forward and backward rates $k_+$ and $k_-$. The mean step velocity is $v=d(k_+-k_-)$ for step length $d$, in a simple one-step description. At equilibrium, the net cycle affinity is zero and $k_+=k_-$. Under chemical driving, the chemical potential difference supplies work, bounded by the free-energy drop per cycle. Single-molecule tracking measures step distributions and dwell times. Load, ATP concentration, and temperature can expose whether the proposed kinetic scheme is adequate.

### 5. Q5 — What does equipartition predict for a thermally fluctuating soft-matter mode?

**問題 / Question.** A bead is trapped with stiffness $k=0.01\ \mathrm{N\,m^{-1}}$ at $T=300\ \mathrm K$. Estimate its one-dimensional RMS displacement and identify assumptions.

**解答 / Answer.** The harmonic energy is $U(x)=kx^2/2$. Classical equipartition assigns mean energy $k_BT/2$ to this quadratic degree of freedom, so $k\langle x^2\rangle/2=k_BT/2$. Therefore $x_{\mathrm{rms}}=\sqrt{k_BT/k}$.

Using $k_B=1.380649\times10^{-23}\ \mathrm{J\,K^{-1}}$, $k_BT=4.14\times10^{-21}\ \mathrm J$. Dividing by $0.01\ \mathrm{N\,m^{-1}}$ gives $4.14\times10^{-19}\ \mathrm{m^2}$, and the square root is $6.43\times10^{-10}\ \mathrm m$, or $0.643\ \mathrm{nm}$. This assumes a harmonic potential, equilibrium, and classical statistics. Calibration and hydrodynamic coupling matter when comparing with a measured trajectory.

### 6. Q6 — What does a DFT total-energy calculation actually minimize?

**問題 / Question.** State the Hohenberg–Kohn variational idea and explain why Kohn–Sham orbitals do not make DFT an exact orbital theory in routine use.

**解答 / Answer.** For a fixed external potential, the ground-state energy is obtained by minimizing an energy functional over admissible electron densities. The exact functional contains kinetic, electron–electron, and external-potential contributions. The 1964 Hohenberg–Kohn result establishes the density as the basic variable for the nondegenerate ground-state setting.[5]

Kohn–Sham theory maps the interacting problem to auxiliary noninteracting orbitals that reproduce the density. The unknown exchange-correlation contribution is approximated in practical calculations. The orbitals are computational devices within the construction; many orbital eigenvalues are not exact electron addition or removal energies. A reliable workflow checks cutoff or basis convergence, k-point sampling, cell size, and the sensitivity of the conclusion to the functional.[6]

### 7. Q7 — How does a laser reach population inversion, and what sets its threshold?

**問題 / Question.** Use a simple two-level rate argument to distinguish absorption from gain. Why do practical lasers commonly use more than two levels?

**解答 / Answer.** Let lower and upper state populations be $N_1$ and $N_2$. Stimulated absorption is proportional to $N_1$; stimulated emission is proportional to $N_2$. Net optical gain requires an inversion in the relevant transition, approximately $N_2/g_2>N_1/g_1$, where $g_i$ are degeneracies.

A two-level system driven only by resonant radiation tends toward equal populations and cannot maintain inversion in steady state. Three- or four-level schemes pump into a higher state and use fast relaxation to accumulate population in a metastable laser level. Lasing begins when round-trip gain compensates cavity loss. For a uniform medium of length $L$, a simplified threshold condition is $R_1R_2\exp[2(g-\alpha)L]\ge1$, with mirror reflectivities $R_i$, gain coefficient $g$, and internal loss $\alpha$. Actual threshold also depends on mode overlap and saturation.

### 8. Q8 — How should a Monte Carlo estimate be validated?

**問題 / Question.** Estimate $\pi$ by drawing points uniformly in the unit square and counting those in the quarter circle. Give the estimator, uncertainty, and a reproducible Python implementation.

**解答 / Answer.** A point $(x,y)$ lies in the quarter circle when $x^2+y^2\le1$. The indicator $I_i$ is Bernoulli with probability $p=\pi/4$. For $N$ independent points, $\hat\pi=4\bar I$ and its standard error is approximately $4\sqrt{\hat p(1-\hat p)/N}$.

The statistical error decreases as $N^{-1/2}$, so multiplying sample count by $100$ reduces the error by about $10$. A reproducible seed makes debugging possible, but a single seed is not evidence of convergence. Repeat independent runs and compare the observed spread with the estimated standard error.

```python
import numpy as np
rng = np.random.default_rng(5120)
n = 1_000_000
xy = rng.random((n, 2))
inside = np.sum(np.sum(xy * xy, axis=1) <= 1.0)
p_hat = inside / n
pi_hat = 4.0 * p_hat
se = 4.0 * np.sqrt(p_hat * (1.0 - p_hat) / n)
print(f"pi={pi_hat:.6f}, estimated standard error={se:.6f}")
```

### 9. Q9 — Why does a particle-physics excess need a look-elsewhere correction?

**問題 / Question.** Explain why searching many possible masses makes a local fluctuation less surprising globally. Distinguish local from global significance.

**解答 / Answer.** A local p-value answers how often background alone would produce an excess at one prespecified location. If an analysis scans many masses or event selections, one may find a large fluctuation somewhere by chance. The global p-value accounts for the search procedure and is therefore at least as large as the local p-value in the usual scan setting.

The trials are often correlated, so simply multiplying by the number of bins is not generally exact. Pseudoexperiments that reproduce the full search can estimate the global tail probability. A discovery claim also needs calibrated detectors, validated background models, robust selection choices, and independent confirmation. Particle Data Group reviews summarize the wider evidence base and accepted parameter measurements.[7]

### 10. Q10 — How do observations constrain the expansion history of the universe?

**問題 / Question.** Explain the roles of the scale factor, redshift, and Friedmann equation. Why are cosmological parameters inferred jointly rather than one at a time?

**解答 / Answer.** The scale factor $a(t)$ describes the relative expansion of spatial distances. Cosmological redshift obeys $1+z=a(t_0)/a(t_{\mathrm{emit}})$ when $a(t_0)$ is normalized to one. In a homogeneous and isotropic model, the expansion rate satisfies

$$H^2=\left(\frac{\dot a}{a}\right)^2=\frac{8\pi G}{3}\rho-\frac{kc^2}{a^2}+\frac{\Lambda c^2}{3}.$$

Different observations constrain different combinations of matter density, curvature, expansion rate, and initial conditions. For example, a distance measurement depends on integrating the expansion history. Parameters therefore covary; a change in one can be partly compensated by another. Joint fits compare a common model with multiple probes and their calibration uncertainties. The Standard Cosmological Model is a framework tested against data, not a substitute for specifying the likelihood and assumptions.

## 5 deep dives: from principle to a research question

### Deep Dive 1 — Two-dimensional and quantum materials

**English.** In a 2D crystal, confinement changes the density of states and screening, while edges and substrates can modify the bands. Graphene's low-energy Dirac cones make a compact entry point, but the wider family includes semiconducting dichalcogenides, moiré superlattices, and topological phases. A useful study compares symmetry, band structure, interaction strength, and a directly measured observable. Novoselov's Nobel lecture describes the isolation and unusual electronic properties of graphene.[2]

**中文。** 二維晶體的幾何限制會改變態密度與屏蔽；邊界和基板亦會改動能帶。石墨烯的低能 Dirac 錐是入門模型，但二維材料還包括半導體硫族化物、莫爾超晶格及拓撲相。比較對稱性、能帶、交互作用強度和可量度的物理量，才能把模型連到實驗。Novoselov 的諾貝爾講座整理了石墨烯的製備與電子特性。[2]

A short computational exercise is to diagonalize a nearest-neighbor honeycomb tight-binding Hamiltonian across the Brillouin zone. Plot $E_n(\mathbf{k})$, locate band touching, and then add a sublattice mass term $m\sigma_z$. The gap becomes $2|m|$ in the simple Dirac approximation. Explain which symmetry the mass term breaks and what additional measurements would be needed to identify a real material's phase.

### Deep Dive 2 — Soft matter and biophysics

**English.** Soft materials have energy scales comparable to thermal energy at ordinary temperatures. Their large, slow fluctuations make continuum mechanics, statistical mechanics, and chemistry overlap. A polymer chain with $N$ freely jointed segments of length $b$ has a typical end-to-end distance $R\sim bN^{1/2}$ in the ideal-chain limit. Excluded volume and solvent quality alter the exponent. De Gennes' 1991 Nobel lecture reflects the cross-disciplinary reach of liquid-crystal and polymer concepts.[4]

**中文。** 軟物質的能量尺度常與室溫熱能相近，因此會出現大幅且緩慢的熱漲落。連續介質力學、統計物理和化學在此交會。理想自由接合鏈由 $N$ 段、每段長度 $b$ 組成時，端到端距離尺度為 $R\sim bN^{1/2}$；排斥體積和溶劑品質會改變指數。de Gennes 於 1991 年的諾貝爾講座展示液晶與聚合物概念的跨領域影響。[4]

In a cell-membrane or protein problem, first state what is coarse-grained and what is measured. A fluorescence trajectory may report a position distribution, not a direct molecular force. Estimate diffusion from $\langle r^2(t)\rangle=2dDt$ for isotropic free diffusion in $d$ dimensions, then test whether confinement or active motion violates the linear-in-time assumption.

### Deep Dive 3 — Surface science and spectroscopy

**English.** Surface science asks how atomic arrangement and chemistry at an interface control adsorption, catalysis, emission, and thin-film growth. No single probe measures all of these. LEED or X-ray diffraction probes periodic order; XPS reports elemental and chemical-state information; STM maps local electronic structure under its tunnelling conditions. Combining probes helps distinguish a changed geometry from a changed electronic state.

**中文。** 表面科學研究界面原子排列與化學如何控制吸附、催化、電子逸出及薄膜成長。沒有單一儀器能同時量度這些性質。低能電子繞射或 X 光繞射量度週期結構；XPS 提供元素與化學態資訊；STM 則在特定隧穿條件下映射局部電子結構。多種量測互補，才能分辨幾何改變與電子態改變。

A reproducible surface experiment reports preparation, base pressure, temperature, dose, and elapsed time before measurement. For a photoemission spectrum, energy referencing and charging must be checked. A useful project is to calculate a slab with increasing vacuum thickness and layer count, then show that the surface energy or work function has converged within a declared tolerance.

### Deep Dive 4 — Computation as a physical instrument

**English.** A simulation is an experiment on a model. Its predictions inherit the model's assumptions and numerical errors. In Kohn–Sham DFT, self-consistent density determines an effective potential, orbitals update the density, and iteration continues until a convergence criterion is met.[5][6] A total energy with many decimal places is not automatically accurate.

**中文。** 模擬是在模型上做實驗；預測同時承受模型假設和數值誤差。Kohn–Sham DFT 由電子密度建立有效勢，再用軌域更新密度，反覆迭代至收斂條件成立。[5][6] 總能量的小數位很多，不代表物理精度很高。

Separate three checks. **Numerical convergence** varies basis cutoff, k-points, and cell size. **Model sensitivity** varies exchange-correlation functional or physical assumptions. **Validation** compares an appropriate observable with independent experimental data or a higher-level calculation. Record code version, input settings, units, and convergence criterion so another learner can reproduce the result.

### Deep Dive 5 — Particle physics and cosmology

**English.** Particle physics connects symmetries and fields to scattering observables. Cosmology connects gravitational dynamics to large-scale observations. Both infer hidden structure from finite, noisy measurements. A credible claim states the null model, the observable, its uncertainty, and how nuisance parameters were handled. The Particle Data Group's review series provides a maintained reference for particle measurements and conventions.[7]

**中文。** 粒子物理把對稱性與場連到散射觀測量；宇宙學則把引力動力學連到大尺度觀測。兩者都要從有限且含噪的資料推斷不可直接見到的結構。可信的主張須交代零假設、觀測量、不確定度及如何處理干擾參數。Particle Data Group 的年度綜述整理粒子測量和慣例。[7]

For a collider search, draw the chain from collision to trigger, reconstructed object, selection, background estimate, and statistical test. For a cosmological fit, draw the chain from physical parameters to predicted spectra or distances and then to the likelihood. These diagrams make hidden assumptions inspectable and help explain why one anomaly rarely settles a field-wide question.

## 10 worked solutions and computational exercises

1. **Solution 1 — Estimate graphene's Dirac energy at a given wavevector.**

Take $v_F=1.0\times10^6\ \mathrm{m\,s^{-1}}$ and $k=1.0\times10^8\ \mathrm{m^{-1}}$. From $E=\hbar v_Fk$, the energy is $1.055\times10^{-20}\ \mathrm J$. Dividing by $1.602\times10^{-19}\ \mathrm{J/eV}$ gives about $0.0658\ \mathrm{eV}$. The result is a linear-cone estimate, valid only near a Dirac point and absent strong perturbations. Check units: $\mathrm{J\,s}\cdot\mathrm{m\,s^{-1}}\cdot\mathrm{m^{-1}}=\mathrm J$.

2. **Solution 2 — Compute the thermal wavelength scale.**

For an electron at $T=300\ \mathrm K$, the thermal de Broglie wavelength convention $\lambda=h/\sqrt{2\pi m_ek_BT}$ gives approximately $4.3\ \mathrm{nm}$. This is a scale for quantum degeneracy, not a literal electron orbit. Compare it with mean particle spacing before using a classical gas approximation. Since $\lambda$ varies as $T^{-1/2}$, doubling temperature reduces it by $1/\sqrt2$. Distinguish this convention from $h/\sqrt{2mE}$ used for a specified kinetic energy.

3. **Solution 3 — Estimate a harmonic thermal fluctuation.**

For a bead with stiffness $k=0.02\ \mathrm{N\,m^{-1}}$ at $T=298\ \mathrm K$, use $x_{\rm rms}=\sqrt{k_BT/k}$. The numerator is $4.11\times10^{-21}\ \mathrm J$. Dividing by stiffness gives $2.06\times10^{-19}\ \mathrm{m^2}$. Thus $x_{\rm rms}\approx4.54\times10^{-10}\ \mathrm m$. Report about $0.45\ \mathrm{nm}$, not a spurious number of precise digits. The model assumes a single classical harmonic mode at equilibrium.

4. **Solution 4 — Find the diffusion coefficient from a trajectory.**

In two dimensions, free Brownian motion obeys $\langle r^2(t)\rangle=4Dt$. If the mean-square displacement rises by $0.80\ \mu\mathrm m^2$ over $2.0\ \mathrm s$, then $D=0.80/(4\times2.0)=0.10\ \mu\mathrm m^2\,\mathrm s^{-1}=1.0\times10^{-13}\ \mathrm{m^2\,s^{-1}}$. Fit only the linear time window. Localization error adds a short-time offset; confinement bends the curve at long times. State both effects when fitting experimental tracks.

5. **Solution 5 — Derive the Stokes–Einstein scale.**

For a spherical particle of radius $a$ in a Newtonian fluid of viscosity $\eta$, Stokes drag is $\zeta=6\pi\eta a$. The Einstein relation gives $D=k_BT/\zeta$. For $a=100\ \mathrm{nm}$, $\eta=1.0\times10^{-3}\ \mathrm{Pa\,s}$, and $T=300\ \mathrm K$, $D\approx2.2\times10^{-12}\ \mathrm{m^2\,s^{-1}}$. This assumes a no-slip sphere in a continuum fluid far from walls. Nanoconfinement and viscoelasticity can invalidate the estimate.

6. **Solution 6 — Calculate a one-dimensional quantum-well level.**

For an electron in an infinite square well of width $L=1.0\ \mathrm{nm}$, $E_n=n^2h^2/(8m_eL^2)$. The ground state is approximately $0.376\ \mathrm{eV}$, and the second state is four times higher, about $1.50\ \mathrm{eV}$. The spacing is therefore about $1.13\ \mathrm{eV}$. This model assumes infinitely high barriers and no interactions. Finite barriers lower the bound-state energies and allow wavefunction penetration.

7. **Solution 7 — Demonstrate a self-consistent iteration.**

A self-consistent-field loop starts with a trial density, forms an effective potential, solves the eigenproblem, builds a new density, and mixes old and new densities. The following Python fragment demonstrates stable linear mixing for a scalar fixed-point map; it is pedagogical rather than a DFT solver.

```python
x = 0.2
alpha = 0.3
for step in range(1000):
    mapped = 0.5 + 0.4 * x
    new_x = (1.0 - alpha) * x + alpha * mapped
    residual = abs(new_x - x)
    x = new_x
    if residual < 1e-10:
        break
print(f"fixed point={x:.8f}, steps={step + 1}, residual={residual:.2e}")
```

The fixed point is $x=5/6$. Changing the mixing parameter changes convergence speed, not the fixed point when the iteration converges. In electronic-structure work, charge sloshing, occupations, and numerical noise make convergence more involved.

8. **Solution 8 — Quantify Monte Carlo uncertainty.**

For $N$ independent Bernoulli samples with estimated success fraction $\hat p$, the standard error of the fraction is $\sqrt{\hat p(1-\hat p)/N}$. For the quarter-circle estimator $\hat\pi=4\hat p$, multiply this uncertainty by four. With $N=10^6$ and $\hat p\approx0.785$, the standard error is about $0.0016$. A result such as $3.141\pm0.002$ is consistent with this sampling scale. Correlated samples require an effective sample size rather than the raw count.

9. **Solution 9 — Determine whether an optical medium is above threshold.**

For a uniform laser medium of length $L$, round-trip amplification must at least compensate mirror and internal losses. One simplified criterion is $R_1R_2\exp[2(g-\alpha)L]\ge1$. Taking logarithms yields $g\ge\alpha-\ln(R_1R_2)/(2L)$. Lower mirror reflectivity or higher internal loss raises the required gain. This model ignores spatial mode structure and gain saturation, which should be added for a real cavity. It shows why population inversion alone does not guarantee laser oscillation.

10. **Solution 10 — Interpret a cosmological redshift.**

Normalize the present scale factor to $a(t_0)=1$. An object observed at redshift $z=2$ emitted light when $a(t_{\rm emit})=1/(1+z)=1/3$. This statement describes the scale-factor ratio, not a static-space Doppler velocity. To infer a distance, one must specify the expansion history and integrate the appropriate cosmological distance relation. Curvature and matter content affect that integral, so redshift alone is not a unique distance measurement. State the cosmological model whenever converting $z$ to distance.

## Five course-specific diagrams

### Diagram 1 — From a 2D lattice to a measurable band

```mermaid
graph TD
    L[Honeycomb lattice, two sublattices] --> S[Nearest-neighbour hopping t]
    S --> K[Band touching at K and K prime]
    K --> D[Dirac Hamiltonian, E = plus or minus hbar vF k]
    D --> M[ARPES or transport measurement]
    M --> X[Compare dispersion and carrier density]
```

### Diagram 2 — Surface states and controlled transitions

```mermaid
stateDiagram-v2
    [*] --> CleanSurface
    CleanSurface --> PreparedSurface: anneal and characterize
    PreparedSurface --> AdsorbateCoverage: dose molecules
    AdsorbateCoverage --> WorkFunctionShift: surface dipole changes
    WorkFunctionShift --> Photoemission: measure energy reference
    Photoemission --> PreparedSurface: clean and repeat
```

### Diagram 3 — Reproducible electronic-structure workflow

```mermaid
flowchart LR
    A[Choose crystal structure and question] --> B[Converge basis and k mesh]
    B --> C[Initialize electron density]
    C --> D[Solve Kohn-Sham eigenproblem]
    D --> E[Build and mix updated density]
    E --> F{Density residual below tolerance?}
    F -->|No| D
    F -->|Yes| G[Compute target observable]
    G --> H[Benchmark and report settings]
```

### Diagram 4 — Particle and interaction taxonomy

```mermaid
classDiagram
    class MatterParticle {
      fermion spin_half
      obeys Pauli exclusion
    }
    class Quark {
      color charge
      participates strong interaction
    }
    class Lepton {
      no color charge
      includes electron and neutrino
    }
    class GaugeBoson {
      mediates interactions
      photon gluon W Z
    }
    class HiggsBoson {
      scalar excitation
      couples to mass-generating sector
    }
    MatterParticle <|-- Quark
    MatterParticle <|-- Lepton
    GaugeBoson --> Quark : strong and electroweak
    GaugeBoson --> Lepton : electroweak
    HiggsBoson --> MatterParticle : Yukawa coupling
```

### Diagram 5 — From a cosmological observation to a constrained model

```mermaid
sequenceDiagram
    participant Sky as Sky or source
    participant Detector as Telescope or detector
    participant Pipeline as Calibration pipeline
    participant Model as Physical model
    participant Inference as Parameter inference
    Sky->>Detector: photons, spectra, or events
    Detector->>Pipeline: counts with instrumental response
    Pipeline->>Model: calibrated observable and uncertainty
    Model->>Inference: predicted spectrum or distance
    Inference->>Model: posterior constraints and residuals
    Inference->>Detector: request independent cross-check
```

## References

[1]: https://prog-crs.hkust.edu.hk/pgcourse/2025-26/MSPY "HKUST Postgraduate Course Catalog 2025-26: MSPY"
[2]: https://www.nobelprize.org/uploads/2018/06/novoselov_lecture.pdf "Konstantin Novoselov Nobel Lecture: Graphene, Materials in the Flatland"
[3]: https://doi.org/10.1016/0025-5408%2873%2990112-3 "P. W. Anderson, Resonating Valence Bonds: A New Kind of Insulator"
[4]: https://www.nobelprize.org/prizes/physics/1991/degennes/lecture/ "Pierre-Gilles de Gennes Nobel Lecture"
[5]: https://doi.org/10.1103/PhysRev.136.B864 "P. Hohenberg and W. Kohn, Inhomogeneous Electron Gas"
[6]: https://doi.org/10.1103/PhysRev.140.A1133 "W. Kohn and L. J. Sham, Self-Consistent Equations Including Exchange and Correlation Effects"
[7]: https://pdg.lbl.gov/2024/ "Particle Data Group, Review of Particle Physics 2024"
[8]: https://doi.org/10.1002/andp.19053240206 "A. Einstein, On the Movement of Small Particles Suspended in Stationary Liquids Required by the Molecular-Kinetic Theory of Heat"
[9]: https://doi.org/10.1002/andp.18772490504 "L. Boltzmann, On the Relation between the Second Law of the Mechanical Theory of Heat and Probability Calculations"
