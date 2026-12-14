# PHYS 3053 — Honors Electricity & Magnetism I 榮譽電磁學一

> **Phase 1 BSc Elective | HKUST PHYS 3053 | Rigorous E&M: Boundary Value Problems, Multipole Expansion, Dielectrics, Magnetism**
> **第一階段理學士選修｜香港科技大學 PHYS 3053｜嚴謹電磁學：邊界值問題、多極展開、電介質與磁性**
> **Bilingual Deep Self-Study File · 中英對照深度自學檔案**

本課程不是把基礎電磁學公式再背一次，而是訓練學生在有導體、電介質與磁性材料的真實幾何中，嚴謹地求解場、判斷近似是否成立，並把力、能量與動量放在同一套守恆律下理解。
This course is not a second memorisation pass over elementary electromagnetism; it trains students to solve fields rigorously in realistic geometries containing conductors, dielectrics and magnetic materials, to judge when an approximation is valid, and to treat force, energy and momentum within one conservation framework.

學習主線由靜電邊界值問題開始，經多極展開與材料響應，走到 Maxwell 應力張量，最後以相對論場張量收束，顯示電場與磁場本來就是同一物理對象的不同分量。
The through-line begins with electrostatic boundary value problems, passes through multipole expansions and material response, reaches the Maxwell stress tensor, and closes with the relativistic field tensor, showing that electric and magnetic fields are components of one physical object.

先修工具包括向量微積分、常微分方程、Legendre 多項式與球諧函數；若這些工具不熟，課程的困難往往不是物理概念，而是把邊界條件正確翻譯成數學條件的能力不足。
Prerequisite tools include vector calculus, ordinary differential equations, Legendre polynomials and spherical harmonics; when they are shaky, the difficulty is usually not the physics idea but the ability to translate boundary conditions into correct mathematical conditions.

主要參考為 Griffiths (2017)《Introduction to Electrodynamics》第三至四章及第八章，以及 Jackson (1999)《Classical Electrodynamics》第一至四章與第十一章，前者重物理圖像，後者重數學嚴謹度。
The main references are Griffiths (2017), *Introduction to Electrodynamics*, Chapters 3–4 and 8, and Jackson (1999), *Classical Electrodynamics*, Chapters 1–4 and 11; the former emphasises physical pictures, the latter mathematical rigour.

## 核心心智模型 Core Mental Models

### 模型一：唯一性定理是邊界值問題的地基 Model 1: Uniqueness theorems ground boundary value problems

只要區域內滿足 Poisson 或 Laplace 方程，邊界上電勢或其法向導數被完整指定，解便唯一；因此鏡像法、猜測法與分離變量法只要滿足方程和全部邊界條件，就必然是正確答案。
Once Poisson's or Laplace's equation holds inside a region and either the potential or its normal derivative is fully specified on the boundary, the solution is unique; hence the method of images, an educated guess, or separation of variables must be correct if it satisfies the equation and every boundary condition.

這條定理把「我找到一個看似合理的解」升級為「這就是唯一物理解」，也是數值有限元方法收斂性的理論背景，Green (1828) 年的勢論工作正是其源頭之一。
The theorem upgrades "I found a plausible solution" to "this is the unique physical solution", and it underlies convergence of finite-element numerics; the potential theory of Green (1828) is one of its origins.

$$
\nabla^2 V=-\frac{\rho}{\epsilon_0},\qquad V|_S=f\ \text{or}\ \left.\frac{\partial V}{\partial n}\right|_S=g
$$

解題時先問三件事：區域在哪裡、源在哪裡、邊界條件是 Dirichlet 還是 Neumann；三者未定之前，急於展開級數通常只會製造係數災難。
Before solving, ask three questions: where is the region, where are the sources, and are the boundary conditions Dirichlet or Neumann; expanding a series before settling these usually creates a coefficient disaster.

### 模型二：多極展開是遠場的冪級數 Model 2: Multipole expansion is a far-field power series

當觀察距離遠大於源的尺度，複雜電荷分佈可按 $1/r$ 的冪次逐階簡化：總電荷給出單極項，電荷重心偏移給出偶極項，形狀的非球對稱給出四極項。
When the observation distance greatly exceeds the source size, a complicated charge distribution simplifies order by order in powers of $1/r$: total charge gives the monopole, displacement of the charge centroid gives the dipole, and non-spherical shape gives the quadrupole.

Legendre (1782) 年引入的多項式 $P_l(\cos\theta)$ 正是這種展開的角向基底，每一階的衰減速度與角向圖樣都不同，因此遠場測量可以反推源的矩。
The polynomials $P_l(\cos\theta)$ introduced by Legendre (1782) form the angular basis of this expansion; each order decays at a different rate with a different angular pattern, so far-field measurements can be inverted to infer source moments.

$$
\frac{1}{|\mathbf{r}-\mathbf{r}'|}=\sum_{l=0}^{\infty}\frac{r'^l}{r^{l+1}}P_l(\cos\gamma),\qquad r>r'
$$

關鍵判斷是截斷誤差：若源尺度為 $a$、距離為 $r$，下一階相對大小約為 $a/r$，當 $a/r$ 不夠小時，保留再多低階項也救不了近場的細節。
The key judgement is truncation error: for source size $a$ and distance $r$, the next order is relatively of size $a/r$, and when $a/r$ is not small, no number of low orders can recover near-field detail.

### 模型三：D 與 H 是宏觀材料的場 Model 3: D and H are the macroscopic material fields

微觀電場在原子尺度劇烈起伏，宏觀理論把束縛電荷與束縛電流的平均效應分別收進極化 $\mathbf{P}$ 與磁化 $\mathbf{M}$，再定義 $\mathbf{D}$ 與 $\mathbf{H}$，使方程只顯含自由源。
The microscopic electric field fluctuates violently on atomic scales; macroscopic theory folds the averaged effect of bound charge and bound current into polarisation $\mathbf{P}$ and magnetisation $\mathbf{M}$, then defines $\mathbf{D}$ and $\mathbf{H}$ so the equations display only free sources.

$$
\mathbf{D}=\epsilon_0\mathbf{E}+\mathbf{P},\qquad \mathbf{H}=\frac{\mathbf{B}}{\mu_0}-\mathbf{M},\qquad \nabla\cdot\mathbf{D}=\rho_f,\qquad \nabla\times\mathbf{H}=\mathbf{J}_f+\frac{\partial\mathbf{D}}{\partial t}
$$

但 $\mathbf{D}$ 與 $\mathbf{H}$ 不是「更真實」的場：真正作用在電荷上的是 $\mathbf{E}$ 與 $\mathbf{B}$，$\mathbf{D}$、$\mathbf{H}$ 的價值在於記帳方式讓邊界條件與材料本構關係變得可處理。
Yet $\mathbf{D}$ and $\mathbf{H}$ are not "more real" fields: $\mathbf{E}$ and $\mathbf{B}$ act on charges, while the value of $\mathbf{D}$ and $\mathbf{H}$ is bookkeeping that makes boundary conditions and constitutive relations tractable.

線性各向同性介質中 $\mathbf{D}=\epsilon\mathbf{E}$、$\mathbf{B}=\mu\mathbf{H}$ 只是近似本構關係，色散、非線性與遲滯都會使它失效，必須回到頻率域或歷史依賴的描述。
In a linear isotropic medium $\mathbf{D}=\epsilon\mathbf{E}$ and $\mathbf{B}=\mu\mathbf{H}$ are only approximate constitutive relations; dispersion, nonlinearity and hysteresis all break them and force a frequency-domain or history-dependent description.

### 模型四：Maxwell 應力張量封裝全部電磁力 Model 4: The Maxwell stress tensor encodes all electromagnetic forces

與其逐點計算物體內部複雜的 $\rho\mathbf{E}+\mathbf{J}\times\mathbf{B}$，不如在物體外選一個方便的封閉面，把場的動量流積分起來，總力便由表面積分給出。
Instead of integrating the complicated $\rho\mathbf{E}+\mathbf{J}\times\mathbf{B}$ point by point inside a body, choose a convenient closed surface outside it and integrate the field momentum flux; the total force follows from a surface integral.

Maxwell (1865) 年建立的場論圖像在這裡最具體：場不只是傳遞力的媒介，它本身攜帶能量、動量與應力，Poynting 向量與應力張量分別是能量流與動量流。
The field picture established by Maxwell (1865) is most concrete here: the field is not merely a mediator of force but itself carries energy, momentum and stress, with the Poynting vector and stress tensor as energy flux and momentum flux respectively.

$$
T_{ij}=\epsilon_0\!\left(E_iE_j-\tfrac12\delta_{ij}E^2\right)+\frac{1}{\mu_0}\!\left(B_iB_j-\tfrac12\delta_{ij}B^2\right),\qquad F_i=\oint_S T_{ij}n_j\,dS
$$

這也是 COMSOL 與 ANSYS Maxwell 等數值軟體計算電致動器、馬達力矩與膠體受力的標準後處理方法，因為它避開了材料內部奇異的場分佈。
It is also the standard post-processing method in numerical software such as COMSOL and ANSYS Maxwell for actuators, motor torque and colloidal forces, because it avoids singular field distributions inside materials.

### 模型五：相對論電磁學統一電與磁 Model 5: Relativistic electromagnetism unifies E and B

電場與磁場的劃分依賴觀察者的運動狀態：純電場在運動參考系中會出現磁場分量，純磁場亦然；不變的對象是反對稱場張量 $F^{\mu\nu}$。
The split into electric and magnetic fields depends on the observer's motion: a pure electric field acquires a magnetic component in a moving frame and vice versa; the invariant object is the antisymmetric field tensor $F^{\mu\nu}$.

Lorentz (1904) 年的變換與 Einstein (1905) 年的相對論顯示 Maxwell 方程本來就是協變的，電磁學不需要被「修正」去適應相對論，反而是它先預示了時空結構。
The transformation of Lorentz (1904) and the relativity of Einstein (1905) show that Maxwell's equations were covariant all along; electromagnetism did not need fixing to fit relativity, it anticipated the structure of spacetime.

$$
\partial_\mu F^{\mu\nu}=\mu_0 J^\nu,\qquad \partial_{[\alpha}F_{\beta\gamma]}=0
$$

兩個 Lorentz 不變量 $\mathbf{E}\cdot\mathbf{B}$ 與 $E^2-c^2B^2$ 決定一個場能否被變換成純電或純磁，這是判斷場性質時最快的工具。
The two Lorentz invariants $\mathbf{E}\cdot\mathbf{B}$ and $E^2-c^2B^2$ decide whether a field can be transformed to purely electric or purely magnetic form, the fastest tool for classifying a field.

## 根本分歧 Fundamental Divergences

### 分歧一：微觀場還是宏觀場 Divergence 1: Microscopic versus macroscopic fields

微觀觀點認為真空 Maxwell 方程在一切尺度成立，材料只是大量電荷與電流的集合；宏觀觀點則認為連續介質平均後的 $\mathbf{D}$、$\mathbf{H}$ 才是工程上可用的變量。
The microscopic view holds that vacuum Maxwell equations hold at every scale and materials are merely collections of charges and currents; the macroscopic view holds that continuum-averaged $\mathbf{D}$ and $\mathbf{H}$ are the usable engineering variables.

分歧的實質是平均尺度的選擇：當波長或器件尺度接近原子間距、或材料有強空間色散時，宏觀本構關係崩潰，必須回到微觀或非局域描述。
The substance of the disagreement is the averaging scale: when wavelength or device size approaches atomic spacing, or the material has strong spatial dispersion, macroscopic constitutive relations collapse and a microscopic or nonlocal description is required.

介面邊界條件正是兩種觀點的交界：$\mathbf{D}$ 的法向跳變只由自由面電荷決定，$\mathbf{E}$ 的切向連續則來自 Faraday 定律的積分形式，兩者不可混用。
Interface boundary conditions are where the two views meet: the normal jump of $\mathbf{D}$ is fixed by free surface charge alone, while tangential continuity of $\mathbf{E}$ comes from the integral form of Faraday's law, and the two must not be conflated.

### 分歧二：近場多極還是遠場多極 Divergence 2: Near-field versus far-field multipoles

遠場中最低非零階主導，截斷是安全的；近場中高階項可以主導，輻射問題裡 $kr<1$ 的區域甚至有不輻射的倏逝分量儲存反應性能量。
In the far field the lowest non-vanishing order dominates and truncation is safe; in the near field higher orders can dominate, and for radiation problems the region $kr<1$ even stores reactive energy in non-radiating evanescent components.

爭論常出現在天線與奈米光學：用遠場圖樣推斷源結構是病態反問題，不同源分佈可以給出幾乎相同的遠場，近場掃描才提供額外資訊。
The dispute surfaces in antennas and nanophotonics: inferring source structure from a far-field pattern is an ill-posed inverse problem, since different sources can give nearly identical far fields, and near-field scanning supplies the extra information.

實務判準是同時檢查 $a/r$ 與 $kr$：前者控制靜態多極收斂，後者控制遲滯效應是否可忽略，兩者都小才可放心使用低階近似。
The practical criterion checks both $a/r$ and $kr$: the former controls static multipole convergence, the latter whether retardation is negligible, and only when both are small is a low-order approximation safe.

### 分歧三：靜態、準靜態還是全波 Divergence 3: Static, quasi-static, or full-wave

靜態近似令時間導數為零，Coulomb 定律精確成立但沒有電磁波；準靜態近似保留感應或位移電流其一，適用於 $\omega\ll c/L$ 的電路與低頻器件。
The static approximation sets time derivatives to zero, making Coulomb's law exact but excluding electromagnetic waves; the quasi-static approximation keeps either induction or displacement current and suits circuits and low-frequency devices with $\omega\ll c/L$.

分歧點在於誤差預算：同一器件在低頻是集總電路，在高頻卻是傳輸線或諧振腔，選錯模型不是小誤差，而是定性錯誤，例如漏掉諧振峰。
The disagreement is about error budget: the same device is a lumped circuit at low frequency but a transmission line or resonant cavity at high frequency, and choosing the wrong model is a qualitative error, such as missing a resonance peak, not a small correction.

判準可寫成器件尺度 $L$ 與波長 $\lambda$ 之比：$L/\lambda\lesssim0.01$ 用集總模型，$L/\lambda\sim0.1$ 要考慮分佈效應，接近一時必須全波求解。
The criterion is device size $L$ over wavelength $\lambda$: use a lumped model for $L/\lambda\lesssim0.01$, include distributed effects near $L/\lambda\sim0.1$, and solve the full wave problem as the ratio approaches one.

## 深度理解十問 Ten Questions for Deep Understanding

以下十問用來區分真正理解與背誦公式，每問都要求推導、物理解釋與極限檢查三者齊備，缺一即未過關。
The following ten questions separate genuine understanding from formula memorisation; each demands derivation, physical interpretation and a limit check, and missing any one means the answer is incomplete.

1. 給定球諧函數 $Y_{lm}(\theta,\phi)$，完整推導 Laplace 方程的通解並證明角向函數的正交性，說明徑向 $r^l$ 與 $r^{-(l+1)}$ 兩支分別在何處被邊界條件淘汰。
   Given spherical harmonics $Y_{lm}(\theta,\phi)$, derive the general solution of Laplace's equation, prove orthogonality of the angular functions, and state where boundary conditions eliminate the $r^l$ and $r^{-(l+1)}$ radial branches.

2. 證明唯一性定理：區域內 $\nabla^2V=0$，邊界上指定 $V$ 或 $\partial V/\partial n$，解唯一；並解釋 Neumann 問題為何還需要相容條件 $\int_S g\,dS=0$。
   Prove the uniqueness theorem for $\nabla^2V=0$ with $V$ or $\partial V/\partial n$ specified on the boundary, and explain why the Neumann problem also needs the compatibility condition $\int_S g\,dS=0$.

3. 給定電荷分佈 $\rho(\mathbf{r}')$，推導多極展開並分別解釋單極、偶極、四極項的物理意義，以及原點平移時各矩如何改變。
   For a charge distribution $\rho(\mathbf{r}')$, derive the multipole expansion, interpret the monopole, dipole and quadrupole terms, and state how each moment changes under a shift of origin.

4. 為什麼必須區分 $\mathbf{D}$ 與 $\mathbf{E}$？推導邊界條件 $D_\perp^{\text{above}}-D_\perp^{\text{below}}=\sigma_f$，並指出自由電荷與束縛電荷在推導中各自的角色。
   Why must $\mathbf{D}$ and $\mathbf{E}$ be distinguished? Derive $D_\perp^{\text{above}}-D_\perp^{\text{below}}=\sigma_f$ and identify the separate roles of free and bound charge in the derivation.

5. 均勻外場中的電介質球，內部電場為何是均勻的 $\mathbf{E}_{\text{in}}=\frac{3}{\epsilon_r+2}\mathbf{E}_0$？用束縛面電荷的圖像解釋退極化因子 $1/3$ 的來源。
   Why is the internal field of a dielectric sphere in a uniform external field the uniform $\mathbf{E}_{\text{in}}=\frac{3}{\epsilon_r+2}\mathbf{E}_0$? Explain the depolarisation factor $1/3$ through bound surface charge.

6. 為什麼磁化 $\mathbf{M}$ 引入束縛電流 $\mathbf{J}_b=\nabla\times\mathbf{M}$ 而非磁荷？這與 $\nabla\cdot\mathbf{B}=0$ 以及尚無磁單極的實驗事實有何關係？
   Why does magnetisation $\mathbf{M}$ introduce bound current $\mathbf{J}_b=\nabla\times\mathbf{M}$ rather than magnetic charge, and how does this relate to $\nabla\cdot\mathbf{B}=0$ and the absence of observed magnetic monopoles?

7. 從 Poynting 定理與動量守恆推導 Maxwell 應力張量，證明任意封閉面的力為 $\mathbf{F}=\oint T_{ij}n_j\,dS$，並解釋對角元為何可正可負。
   Derive the Maxwell stress tensor from Poynting's theorem and momentum conservation, prove $\mathbf{F}=\oint T_{ij}n_j\,dS$ for any closed surface, and explain why diagonal components can have either sign.

8. 以 Langevin 函數與 Curie 定律解釋抗磁、順磁與鐵磁的微觀起源，並說明為何抗磁性存在於一切物質而順磁性需要永久磁矩。
   Use the Langevin function and Curie's law to explain the microscopic origins of diamagnetism, paramagnetism and ferromagnetism, and why diamagnetism occurs in all matter while paramagnetism needs permanent moments.

9. 為什麼 $F^{\mu\nu}$ 必須是反對稱張量？推導 Lorentz 變換下 $\mathbf{E}$、$\mathbf{B}$ 的混合規則，並驗證 $\partial_\mu F^{\mu\nu}=\mu_0J^\nu$ 的協變性。
   Why must $F^{\mu\nu}$ be antisymmetric? Derive how $\mathbf{E}$ and $\mathbf{B}$ mix under a Lorentz transformation and verify covariance of $\partial_\mu F^{\mu\nu}=\mu_0J^\nu$.

10. 證明球形電容器電容 $C=4\pi\epsilon_0ab/(b-a)$，討論填充電介質、內外球半徑趨近與外球趨向無窮三種極限各自對應什麼物理器件。
    Prove that a spherical capacitor has $C=4\pi\epsilon_0ab/(b-a)$ and discuss which physical devices correspond to dielectric filling, nearly equal radii, and an outer sphere receding to infinity.

## Deep Dive 1：邊界值問題與分離變量法 Boundary Value Problems and Separation of Variables

唯一性定理的證明只有幾行，卻是整章的邏輯核心：設 $V_1,V_2$ 為同一邊界值問題的兩個解，差 $U=V_1-V_2$ 滿足 Laplace 方程且邊界上 $U=0$ 或 $\partial U/\partial n=0$。
The proof of uniqueness takes only a few lines yet is the logical core of the chapter: if $V_1,V_2$ solve the same boundary value problem, their difference $U=V_1-V_2$ satisfies Laplace's equation with $U=0$ or $\partial U/\partial n=0$ on the boundary.

對 $U$ 使用 Green 第一恆等式，邊界項消失，得到體積分 $\int_V|\nabla U|^2dV=0$，故 $\nabla U=0$、$U$ 為常數，再由邊界條件得 $U=0$，兩解相同。
Applying Green's first identity to $U$, the boundary term vanishes and $\int_V|\nabla U|^2dV=0$, so $\nabla U=0$ and $U$ is constant; the boundary condition then forces $U=0$ and the solutions coincide.

$$
\oint_S U\frac{\partial U}{\partial n}\,dS=\int_V\left(|\nabla U|^2+U\nabla^2U\right)dV=0\ \Longrightarrow\ U\equiv0
$$

Neumann 問題多一個相容條件：由散度定理，邊界法向導數的總積分必須等於區域內總電荷對應的通量，否則根本無解；且解只定到一個任意常數，對應電勢零點的自由。
The Neumann problem carries an extra compatibility condition: by the divergence theorem the total boundary flux must match the enclosed charge or no solution exists, and the solution is fixed only up to a constant, reflecting the freedom of potential zero.

分離變量法的本質是把偏微分方程拆成常微分方程，坐標系必須與邊界形狀匹配：球邊界用球諧函數，圓柱邊界用 Bessel 函數，平面邊界用三角與雙曲函數。
Separation of variables splits a partial differential equation into ordinary ones, and coordinates must match the boundary shape: spherical harmonics for spheres, Bessel functions for cylinders, trigonometric and hyperbolic functions for planes.

球坐標通解中 $r^l$ 支在原點正則、$r^{-(l+1)}$ 支在無窮遠衰減，選支的原則永遠是「解在物理區域內有限」，這是考試與研究中最常被忽略的一步。
In the spherical general solution the $r^l$ branch is regular at the origin and $r^{-(l+1)}$ decays at infinity; the selection principle is always finiteness inside the physical region, the step most often skipped in exams and research alike.

$$
V(r,\theta,\phi)=\sum_{l=0}^{\infty}\sum_{m=-l}^{l}\left[A_{lm}r^l+B_{lm}r^{-(l+1)}\right]Y_{lm}(\theta,\phi)
$$

軸對稱時 $m=0$，球諧函數退化為 Legendre 多項式 $P_l(\cos\theta)$，邊界條件給出的函數用正交性逐階投影求係數，每一階互不干擾。
With axial symmetry $m=0$ and spherical harmonics reduce to Legendre polynomials $P_l(\cos\theta)$; boundary data are projected order by order using orthogonality, each order independent of the others.

$$
V(r,\theta)=\sum_{l=0}^{\infty}\left[A_lr^l+B_lr^{-(l+1)}\right]P_l(\cos\theta),\qquad \int_{-1}^{1}P_l(x)P_{l'}(x)\,dx=\frac{2}{2l+1}\delta_{ll'}
$$

鏡像法是唯一性定理最漂亮的應用：接地導體平面上方距離 $a$ 處的點電荷 $q$，等效於原電荷加平面下方鏡像位置的 $-q$，平面上電勢處處為零，物理區域內的場完全正確。
The method of images is the prettiest application of uniqueness: a charge $q$ at distance $a$ above a grounded conducting plane equals the charge plus an image $-q$ below the plane, giving zero potential on the plane and the exact field in the physical region.

$$
V=\frac{q}{4\pi\epsilon_0}\left[\frac{1}{\sqrt{(x-a)^2+y^2+z^2}}-\frac{1}{\sqrt{(x+a)^2+y^2+z^2}}\right]
$$

但鏡像電荷只在物理區域外等效，平面下方的「場」沒有物理意義；感應面電荷由 $\sigma=-\epsilon_0\partial V/\partial n$ 求得，總感應電荷恰為 $-q$，這是很好的自檢。
The image is equivalent only outside the physical region and its field below the plane is meaningless; induced surface charge follows from $\sigma=-\epsilon_0\partial V/\partial n$ and totals exactly $-q$, a useful self-check.

均勻電場 $E_0\hat{z}$ 中的接地導體球是另一個經典：外場項 $-E_0r\cos\theta$ 加上偶極型修正項，球面 $r=R$ 上電勢為零，遠處回到均勻場。
A grounded conducting sphere in a uniform field $E_0\hat{z}$ is another classic: the applied term $-E_0r\cos\theta$ plus a dipole-like correction makes the potential vanish at $r=R$ and returns to the uniform field far away.

$$
V(r,\theta)=-E_0\left(r-\frac{R^3}{r^2}\right)\cos\theta,\qquad \sigma(\theta)=3\epsilon_0E_0\cos\theta
$$

球面最大場強出現在極點，為外場的三倍，這個「場增強因子 3」直接關係到高壓設備的電暈放電與絕緣設計，尖角處因子更大。
Maximum surface field occurs at the poles at three times the applied field; this field-enhancement factor of 3 bears directly on corona discharge and insulation design in high-voltage equipment, and sharp corners enhance far more.

工程應用包括機殼屏蔽、電容式感測器、微波腔體與靜電除塵，數值上則對應有限元與邊界元方法，解析解常作數值程式的驗證基準。
Engineering applications include enclosure shielding, capacitive sensors, microwave cavities and electrostatic precipitators; numerically these correspond to finite-element and boundary-element methods, with analytic solutions serving as validation benchmarks.

```mermaid
graph TD
    A["Laplace equation ∇²V = 0 拉普拉斯方程"] --> B{"Geometry 幾何形狀"}
    B -->|"Sphere 球"| C["Spherical harmonics 球諧函數"]
    B -->|"Cylinder 圓柱"| D["Bessel functions 貝塞爾函數"]
    B -->|"Plane 平面"| E["Trig and hyperbolic 三角與雙曲"]
    C --> F["Apply boundary conditions 套用邊界條件"]
    D --> F
    E --> F
    F --> G["Unique solution 唯一解"]
    G --> H["Check limits and charge 檢查極限與電荷"]
```

## Deep Dive 2：多極展開 Multipole Expansion

多極展開的出發點是把 $1/|\mathbf{r}-\mathbf{r}'|$ 對小量 $r'/r$ 作 Taylor 展開，角向部分自然整理成 Legendre 多項式，徑向部分給出 $r^{-(l+1)}$ 的衰減階梯。
The expansion starts by Taylor-expanding $1/|\mathbf{r}-\mathbf{r}'|$ in the small quantity $r'/r$; the angular part organises into Legendre polynomials and the radial part gives the decay ladder $r^{-(l+1)}$.

單極項只看總電荷 $Q$，彷彿全部電荷集中於原點；偶極項看電荷重心 $\mathbf{p}=\int\mathbf{r}'\rho\,dV'$，中性分子正是靠偶極矩與外場耦合；四極項看形狀偏離球對稱的程度。
The monopole sees only total charge $Q$ as if concentrated at the origin; the dipole sees the charge centroid $\mathbf{p}=\int\mathbf{r}'\rho\,dV'$, through which neutral molecules couple to external fields; the quadrupole sees departure from spherical shape.

$$
V(\mathbf{r})=\frac{1}{4\pi\epsilon_0}\left[\frac{Q}{r}+\frac{\mathbf{p}\cdot\hat{\mathbf{r}}}{r^2}+\frac{1}{2r^3}\sum_{ij}Q_{ij}\hat r_i\hat r_j+\cdots\right]
$$

四極矩張量 $Q_{ij}=\int(3x_i'x_j'-r'^2\delta_{ij})\rho\,dV'$ 是對稱無跡的，五個獨立分量對應 $l=2$ 的五個球諧函數，這不是巧合而是角動量結構。
The quadrupole tensor $Q_{ij}=\int(3x_i'x_j'-r'^2\delta_{ij})\rho\,dV'$ is symmetric and traceless, its five independent components matching the five $l=2$ harmonics — angular-momentum structure, not coincidence.

原點選擇影響各矩的數值：總電荷不為零時偶極矩隨原點平移而改變，中性系統的偶極矩則與原點無關，因此談分子偶極矩前必須先確認中性。
Origin choice affects moment values: the dipole moment shifts with origin when total charge is nonzero, but for a neutral system it is origin-independent, so neutrality must be confirmed before quoting a molecular dipole moment.

偶極電場的形狀是所有磁偶極與電偶極問題的模板，軸向場強是赤道方向的兩倍且方向相反，近場掃描圖樣正是由此辨認偶極取向。
The dipole field shape templates all electric and magnetic dipole problems; the axial field is twice the equatorial field with opposite direction, and near-field scan patterns identify dipole orientation from exactly this.

$$
\mathbf{E}_{\text{dip}}=\frac{1}{4\pi\epsilon_0r^3}\left[3(\mathbf{p}\cdot\hat{\mathbf{r}})\hat{\mathbf{r}}-\mathbf{p}\right],\qquad U=-\mathbf{p}\cdot\mathbf{E},\qquad \boldsymbol{\tau}=\mathbf{p}\times\mathbf{E}
$$

外場不均勻時偶極還受淨力 $\mathbf{F}=(\mathbf{p}\cdot\nabla)\mathbf{E}$，這是介電泳、光鑷與 Stern–Gerlach 型分離的共同機制：梯度把偶極拉向場強或場弱處，視感應偶極符號而定。
In a non-uniform field a dipole also feels net force $\mathbf{F}=(\mathbf{p}\cdot\nabla)\mathbf{E}$, the shared mechanism of dielectrophoresis, optical tweezers and Stern–Gerlach-type separation: the gradient pulls the dipole toward stronger or weaker field depending on the induced-dipole sign.

輻射多極是同一思想的動態版：電偶極輻射通常最強，選擇定則禁止時磁偶極與電四極輻射接手，原子光譜與核躍遷的壽命差異正源於此階梯。
Radiation multipoles are the dynamical version of the same idea: electric-dipole radiation is usually strongest, and when selection rules forbid it, magnetic-dipole and electric-quadrupole radiation take over, explaining lifetime differences in atomic and nuclear transitions.

工程與科學應用包括天線遠場圖樣、分子光譜的 Raman 選擇定則、核四極共振測量核形狀，以及重力波的四極輻射公式，後者是同一數學在廣義相對論中的回響。
Applications include antenna far-field patterns, Raman selection rules in molecular spectroscopy, nuclear quadrupole resonance measuring nuclear shape, and the quadrupole formula for gravitational waves, the same mathematics echoing in general relativity.

```mermaid
graph TD
    A["Charge distribution ρ(r') 電荷分佈"] --> B["Multipole expansion 多極展開"]
    B --> C["l=0 monopole 單極 V~1/r"]
    B --> D["l=1 dipole 偶極 V~1/r²"]
    B --> E["l=2 quadrupole 四極 V~1/r³"]
    C --> F["Total charge 總電荷"]
    D --> G["Directionality 方向性"]
    E --> H["Non-spherical shape 非球對稱"]
    F --> I["Far field 遠場"]
    G --> I
    H --> I
```

## Deep Dive 3：電介質物理 Dielectric Physics

電介質極化有三種微觀機制，響應時間差了許多數量級：電子極化約 $10^{-15}$ 秒、離子極化約 $10^{-13}$ 秒、取向極化約 $10^{-12}$ 至 $10^{-9}$ 秒，這決定了介電常數隨頻率下降的階梯。
Dielectric polarisation has three microscopic mechanisms with response times spanning many orders: electronic near $10^{-15}$ s, ionic near $10^{-13}$ s, and orientational from $10^{-12}$ to $10^{-9}$ s, producing the staircase by which permittivity falls with frequency.

極化率的典型量級分別約 $10^{-40}$、$10^{-39}$、$10^{-38}\ \mathrm{F\,m^2}$，取向極化最強但最慢且強烈依賴溫度，因為熱擾動與電場取向競爭。
Typical polarisabilities are roughly $10^{-40}$, $10^{-39}$ and $10^{-38}\ \mathrm{F\,m^2}$ respectively; orientational polarisation is strongest but slowest and strongly temperature-dependent because thermal agitation competes with field alignment.

Clausius (1879) 年與 Mossotti (1850) 年的關係把微觀極化率 $\alpha$ 與宏觀介電常數連起來，核心是 Lorentz 局域場修正：分子感受到的場比宏觀平均場多一項 $\mathbf{P}/3\epsilon_0$。
The relation of Clausius (1879) and Mossotti (1850) links microscopic polarisability $\alpha$ to macroscopic permittivity through the Lorentz local-field correction: a molecule feels the macroscopic field plus $\mathbf{P}/3\epsilon_0$.

$$
\frac{\epsilon_r-1}{\epsilon_r+2}=\frac{n\alpha}{3\epsilon_0}
$$

束縛電荷由極化的散度與法向分量給出，$\rho_b=-\nabla\cdot\mathbf{P}$、$\sigma_b=\mathbf{P}\cdot\hat{\mathbf{n}}$，均勻極化的介質內部無束縛體電荷，全部束縛電荷只出現在表面。
Bound charge comes from polarisation divergence and normal component, $\rho_b=-\nabla\cdot\mathbf{P}$ and $\sigma_b=\mathbf{P}\cdot\hat{\mathbf{n}}$; a uniformly polarised medium has no internal bound charge, all of it residing on the surface.

介面邊界條件有兩條，必須成對記憶：$\mathbf{D}$ 法向跳變等於自由面電荷，$\mathbf{E}$ 切向連續；由此可得電場線在介面的折射定律 $\tan\theta_2/\tan\theta_1=\epsilon_2/\epsilon_1$。
Interface conditions come as a pair: the normal jump of $\mathbf{D}$ equals free surface charge and tangential $\mathbf{E}$ is continuous, yielding the field-line refraction law $\tan\theta_2/\tan\theta_1=\epsilon_2/\epsilon_1$.

$$
D_\perp^{\text{above}}-D_\perp^{\text{below}}=\sigma_f,\qquad E_\parallel^{\text{above}}=E_\parallel^{\text{below}}
$$

均勻外場中的電介質球是邊界條件的試金石：假設球內外電勢各含 $l=1$ 項，套用電勢連續與 $\mathbf{D}$ 法向連續，解得球內均勻場與球外偶極修正。
The dielectric sphere in a uniform field is the touchstone of boundary conditions: assuming $l=1$ potentials inside and outside and applying continuity of potential and normal $\mathbf{D}$ gives a uniform internal field and a dipole correction outside.

$$
\mathbf{E}_{\text{in}}=\frac{3}{\epsilon_r+2}\mathbf{E}_0,\qquad V_{\text{in}}=-\frac{3}{\epsilon_r+2}E_0r\cos\theta,\qquad \sigma_b=3\epsilon_0\frac{\epsilon_r-1}{\epsilon_r+2}E_0\cos\theta
$$

極限檢查不可省：$\epsilon_r=1$ 時內場等於外場，如同沒有球；$\epsilon_r\to\infty$ 時內場趨零，回到導體屏蔽，兩端都對才可信中間的公式。
Limit checks are mandatory: at $\epsilon_r=1$ the internal field equals the applied field as if no sphere existed, and as $\epsilon_r\to\infty$ it vanishes, recovering conductor shielding; only when both ends work is the formula trustworthy.

電介質中的能量密度是 $\frac12\mathbf{E}\cdot\mathbf{D}$，因子 $1/2$ 來自充電過程中極化隨場線性建立；非線性或遲滯介質中能量須沿實際路徑積分，遲滯迴線面積即每週期耗散。
Energy density in a dielectric is $\frac12\mathbf{E}\cdot\mathbf{D}$, the factor $1/2$ arising because polarisation builds linearly during charging; for nonlinear or hysteretic media energy must be integrated along the actual path, and hysteresis loop area is the loss per cycle.

$$
U=\frac12\int\mathbf{E}\cdot\mathbf{D}\,dV,\qquad U_{\text{sphere}}=-\frac{4\pi\epsilon_0R^3}{3}\frac{\epsilon_r-1}{\epsilon_r+2}E_0^2
$$

負號表示電介質球被吸向場強較大處，這是介電泳分離細胞與微粒的原理；把 $E_0^2$ 換成梯度便得力，符號判斷是這類題目最常見的失分點。
The negative sign means the sphere is drawn toward stronger field, the principle of dielectrophoretic separation of cells and particles; differentiating with respect to position gives the force, and sign judgement is the commonest source of lost marks.

應用包括電容器設計、微波介質諧振器、光纖與非線性光學；高介電常數材料縮小器件的同時也帶來損耗正切與溫度穩定性的取捨。
Applications include capacitor design, microwave dielectric resonators, optical fibres and nonlinear optics; high-permittivity materials shrink devices while forcing trade-offs in loss tangent and temperature stability.

```mermaid
graph TD
    A["Dielectric 電介質"] --> B{"Polarisation type 極化類型"}
    B --> C["Electronic 電子極化 1e-15 s"]
    B --> D["Ionic 離子極化 1e-13 s"]
    B --> E["Orientational 取向極化 1e-12 to 1e-9 s"]
    C --> F["Optical response 光學響應"]
    D --> G["Infrared response 紅外響應"]
    E --> H["Langevin function 朗之萬函數"]
    F --> I["Clausius-Mossotti relation 關係式"]
    G --> I
    H --> I
    I --> J["Permittivity εr 介電常數"]
```

## Deep Dive 4：磁學、磁性材料與 Maxwell 應力 Magnetism, Magnetic Materials and Maxwell Stress

磁靜學與靜電學最大的不對稱，是至今沒有觀測到磁單極：$\nabla\cdot\mathbf{B}=0$ 在一切已知實驗中成立，所以磁場線沒有起點與終點，磁化也不能寫成磁荷分佈，而必須寫成束縛電流。
The deepest asymmetry between magnetostatics and electrostatics is that no magnetic monopole has ever been observed: $\nabla\cdot\mathbf{B}=0$ holds in every known experiment, so field lines have no beginnings or ends and magnetisation must be written as bound current, not magnetic charge.

材料中每個原子磁矩的平均給出磁化 $\mathbf{M}$（單位體積磁矩，$\mathrm{A\,m^{-1}}$），相鄰原子電流環在材料內部互相抵消，只在 $\mathbf{M}$ 不均勻處與表面留下淨束縛電流。
Averaging atomic moments gives magnetisation $\mathbf{M}$, magnetic moment per unit volume in $\mathrm{A\,m^{-1}}$; neighbouring atomic current loops cancel inside the material, leaving net bound current only where $\mathbf{M}$ is non-uniform and at the surface.

$$
\mathbf{J}_b=\nabla\times\mathbf{M},\qquad \mathbf{K}_b=\mathbf{M}\times\hat{\mathbf{n}},\qquad \mathbf{H}\equiv\frac{\mathbf{B}}{\mu_0}-\mathbf{M}
$$

引入 $\mathbf{H}$ 後，Ampère 定律的積分形式只數自由電流，$\oint\mathbf{H}\cdot d\mathbf{l}=I_{f,\text{enc}}$（靜態），這使繞組電流已知的電磁鐵與變壓器磁路計算變得直接；但真正作用在運動電荷與磁矩上的是 $\mathbf{B}$，不是 $\mathbf{H}$。
With $\mathbf{H}$ defined, the integral form of Ampère's law counts only free current, $\oint\mathbf{H}\cdot d\mathbf{l}=I_{f,\text{enc}}$ statically, which makes electromagnets and transformer magnetic circuits with known winding currents tractable; yet $\mathbf{B}$, not $\mathbf{H}$, acts on moving charges and moments.

介面邊界條件必須成對使用：$\mathbf{B}$ 的法向分量永遠連續（無磁荷），$\mathbf{H}$ 的切向跳變由自由面電流決定，方向由 $\hat{\mathbf{n}}\times(\mathbf{H}_2-\mathbf{H}_1)=\mathbf{K}_f$ 給出，其中 $\hat{\mathbf{n}}$ 由介質一指向介質二。
Interface conditions come as a pair: normal $\mathbf{B}$ is always continuous because there is no magnetic charge, while the tangential jump of $\mathbf{H}$ is fixed by free surface current through $\hat{\mathbf{n}}\times(\mathbf{H}_2-\mathbf{H}_1)=\mathbf{K}_f$, with $\hat{\mathbf{n}}$ pointing from medium 1 into medium 2.

$$
B_\perp^{(2)}-B_\perp^{(1)}=0,\qquad \hat{\mathbf{n}}\times\left(\mathbf{H}_2-\mathbf{H}_1\right)=\mathbf{K}_f
$$

線性材料寫成 $\mathbf{M}=\chi_m\mathbf{H}$、$\mathbf{B}=\mu_0(1+\chi_m)\mathbf{H}=\mu\mathbf{H}$，但這只是小場近似：鐵磁體的 $\mu_r$ 可達數千，卻會飽和、遲滯並依賴歷史，把它當常數是磁路設計最常見的定性錯誤。
Linear materials obey $\mathbf{M}=\chi_m\mathbf{H}$ and $\mathbf{B}=\mu_0(1+\chi_m)\mathbf{H}=\mu\mathbf{H}$, but only as a small-field approximation: a ferromagnet may reach $\mu_r$ of thousands yet saturates, shows hysteresis and depends on history, so treating $\mu_r$ as a constant is the commonest qualitative error in magnetic-circuit design.

均勻外場 $\mathbf{H}_0$ 中的線性磁性球與電介質球完全同構，只是 $\epsilon_r$ 換成 $\mu_r$：球內 $\mathbf{H}$ 均勻而被壓低，$\mathbf{B}$ 卻被增強，兩者方向相同而大小關係由退磁因子 $N=1/3$ 控制。
A linear magnetic sphere in a uniform applied $\mathbf{H}_0$ is exactly analogous to the dielectric sphere with $\epsilon_r$ replaced by $\mu_r$: internal $\mathbf{H}$ is uniform and reduced while $\mathbf{B}$ is enhanced, the relation governed by the demagnetising factor $N=1/3$.

$$
\mathbf{H}_{\text{in}}=\frac{3}{\mu_r+2}\mathbf{H}_0,\qquad \mathbf{B}_{\text{in}}=\frac{3\mu_r}{\mu_r+2}\mathbf{B}_0,\qquad \mathbf{H}_d=-N\mathbf{M}
$$

退磁因子強烈依賴形狀：沿長針方向磁化 $N\approx0$，垂直薄盤磁化 $N\approx1$，所以同一塊鐵做成長棒與薄片，表觀磁化率可以差幾個數量級，量測材料本徵性質時必須先扣除形狀效應。
The demagnetising factor depends strongly on shape: magnetising along a long needle gives $N\approx0$ and normal to a thin disk $N\approx1$, so the same iron as rod or sheet can show apparent susceptibilities differing by orders of magnitude, and intrinsic properties require correcting for shape first.

抗磁性存在於一切物質：外場使電子軌道產生 Larmor 進動（Larmor (1897) 年），感應磁矩反抗外場，磁化率為負且近乎不依賴溫度；超導體的 Meissner 效應（Meissner 與 Ochsenfeld (1933) 年）是極端版本，理想情況下 $\chi_m=-1$、內部 $\mathbf{B}=0$。
Diamagnetism occurs in all matter: the field drives Larmor precession of electron orbits (Larmor (1897)) and the induced moment opposes the field, giving negative, nearly temperature-independent susceptibility; the Meissner effect in superconductors (Meissner and Ochsenfeld (1933)) is the extreme case, ideally $\chi_m=-1$ with $\mathbf{B}=0$ inside.

$$
\chi_m^{\text{dia}}\approx-\frac{\mu_0 n Z e^2\langle r^2\rangle}{6m_e}
$$

順磁性需要永久原子磁矩：無外場時熱擾動使取向隨機，外場使磁矩部分對齊，Langevin (1905) 年的經典理論給出平均磁矩正比於 Langevin 函數 $L(x)=\coth x-1/x$，其中 $x=\mu B/(k_BT)$。
Paramagnetism needs permanent atomic moments: thermal agitation randomises orientations without a field and the field aligns them partially, with the classical theory of Langevin (1905) giving mean moment proportional to the Langevin function $L(x)=\coth x-1/x$ for $x=\mu B/(k_BT)$.

小 $x$ 時 $L(x)\approx x/3$，磁化率服從 Curie (1895) 年的定律 $\chi_m=C/T$：溫度加倍、對齊減半；量子版本把 Langevin 函數換成 Brillouin 函數，但高溫極限相同。
For small $x$, $L(x)\approx x/3$ and susceptibility obeys the law of Curie (1895), $\chi_m=C/T$: doubling temperature halves alignment; the quantum version replaces the Langevin function by the Brillouin function with the same high-temperature limit.

以一個 Bohr 磁子 $\mu_B=9.27\times10^{-24}\ \mathrm{J\,T^{-1}}$ 在 $B=1\ \mathrm{T}$、$T=300\ \mathrm{K}$ 為例，$x=\mu_BB/(k_BT)\approx2.24\times10^{-3}$，平均對齊只有 $L(x)\approx7.46\times10^{-4}$，即不足千分之一，這解釋了室溫順磁效應為何微弱。
For one Bohr magneton $\mu_B=9.27\times10^{-24}\ \mathrm{J\,T^{-1}}$ at $B=1\ \mathrm{T}$ and $T=300\ \mathrm{K}$, $x=\mu_BB/(k_BT)\approx2.24\times10^{-3}$ and mean alignment is only $L(x)\approx7.46\times10^{-4}$, under one part in a thousand, explaining why room-temperature paramagnetism is weak.

鐵磁性來自交換作用使相鄰自旋自發平行，Weiss (1907) 年以分子場唯象描述，Curie 溫度以上服從 Curie–Weiss 定律 $\chi_m=C/(T-\theta)$，鐵的 Curie 溫度約 $1043\ \mathrm{K}$，超過後鐵磁有序消失、只剩順磁響應。
Ferromagnetism comes from exchange interaction aligning neighbouring spins spontaneously, described phenomenologically by the molecular field of Weiss (1907); above the Curie temperature susceptibility follows the Curie–Weiss law $\chi_m=C/(T-\theta)$, and for iron, with Curie temperature near $1043\ \mathrm{K}$, ferromagnetic order vanishes above it leaving only paramagnetic response.

宏觀鐵磁體分成磁疇，疇內已飽和而疇間取向不同，疇壁移動與磁矩轉動給出 $B$–$H$ 遲滯迴線；迴線面積 $\oint H\,dB$ 是每單位體積每週期耗散的能量，變壓器選軟磁材料正是要把這面積壓小，永磁體則要把矯頑力做大。
A macroscopic ferromagnet splits into domains, saturated internally but differently oriented, and domain-wall motion plus moment rotation produce the $B$–$H$ hysteresis loop; loop area $\oint H\,dB$ is energy dissipated per unit volume per cycle, so transformer cores use soft magnets to shrink it while permanent magnets maximise coercivity.

磁場能量密度在線性介質為 $u=\frac12\mathbf{B}\cdot\mathbf{H}=B^2/(2\mu)$，非線性或遲滯材料必須沿實際 $B$–$H$ 路徑積分 $\int\mathbf{H}\cdot d\mathbf{B}$，把 $1/2$ 因子無條件套用到鐵芯是能量計算的典型陷阱。
Magnetic energy density in a linear medium is $u=\frac12\mathbf{B}\cdot\mathbf{H}=B^2/(2\mu)$; nonlinear or hysteretic materials require integrating $\int\mathbf{H}\cdot d\mathbf{B}$ along the actual $B$–$H$ path, and applying the factor $1/2$ unconditionally to an iron core is a classic energy trap.

Maxwell 應力張量把「場攜帶動量」變成可計算的力：對角元沿場方向為張力、垂直場方向為壓力，電場線像拉緊的橡皮筋互相排斥，磁場的等效磁壓 $B^2/(2\mu_0)$ 則是磁約束電漿與磁軸承設計的基本量。
The Maxwell stress tensor turns "the field carries momentum" into computable force: diagonal components are tension along the field and pressure across it, field lines behaving like stretched rubber bands that repel sideways, while magnetic pressure $B^2/(2\mu_0)$ is a basic quantity in magnetically confined plasma and magnetic bearings.

$$
T_{ij}=\epsilon_0\!\left(E_iE_j-\tfrac12\delta_{ij}E^2\right)+\frac{1}{\mu_0}\!\left(B_iB_j-\tfrac12\delta_{ij}B^2\right),\qquad \mathbf{F}=\oint_S\mathbf{T}\cdot d\mathbf{S}-\epsilon_0\mu_0\frac{d}{dt}\int_V\mathbf{S}\,dV
$$

上式第二項是場動量 $\mathbf{g}=\epsilon_0\mathbf{E}\times\mathbf{B}=\mathbf{S}/c^2$ 的變化率，靜態或週期平均時消失；選封閉面時應讓它穿過場簡單的區域（例如對稱面或遠場），這正是應力張量法比體積分 $\int(\rho\mathbf{E}+\mathbf{J}\times\mathbf{B})dV$ 好用的原因。
The second term is the rate of change of field momentum $\mathbf{g}=\epsilon_0\mathbf{E}\times\mathbf{B}=\mathbf{S}/c^2$ and vanishes statically or on cycle average; the closed surface should pass where the field is simple, such as a symmetry plane or the far field, which is exactly why the stress method beats the volume integral $\int(\rho\mathbf{E}+\mathbf{J}\times\mathbf{B})dV$.

輻射壓是應力張量最直接的後果：強度 $S$ 的電磁波正入射完全吸收面，壓力為 $S/c$；完全反射面因動量反向而受 $2S/c$，太陽光在地球附近 $S\approx1361\ \mathrm{W\,m^{-2}}$，反射壓約 $9.08\times10^{-6}\ \mathrm{Pa}$，雖小卻足以推動太陽帆與擾動精密衛星軌道。
Radiation pressure is the most direct consequence: a wave of intensity $S$ at normal incidence exerts $S/c$ on a perfect absorber and $2S/c$ on a perfect reflector because momentum reverses; sunlight near Earth has $S\approx1361\ \mathrm{W\,m^{-2}}$, giving reflector pressure near $9.08\times10^{-6}\ \mathrm{Pa}$, small yet enough to drive solar sails and perturb precision satellite orbits.

```mermaid
graph TD
    A["Magnetisation M 磁化"] --> B["Bound current Jb = curl M 束縛電流"]
    A --> C["H = B/mu0 - M 輔助場"]
    C --> D{"Material response 材料響應"}
    D --> E["Diamagnetic 抗磁 chi negative"]
    D --> F["Paramagnetic 順磁 Curie law"]
    D --> G["Ferromagnetic 鐵磁 hysteresis"]
    E --> H["Boundary conditions 邊界條件"]
    F --> H
    G --> H
    H --> I["Maxwell stress 應力張量"]
    I --> J["Force and radiation pressure 力與輻射壓"]
```


## Deep Dive 5：相對論電磁學 Relativistic Electromagnetism

相對論電磁學的出發點是一個實驗事實：Maxwell 方程預言真空光速 $c=1/\sqrt{\epsilon_0\mu_0}$ 與光源運動無關，Lorentz (1904) 年的變換、Einstein (1905) 年的狹義相對論與 Minkowski (1908) 年的時空幾何共同顯示，電磁學本來就是協變理論。
Relativistic electromagnetism starts from an experimental fact: Maxwell's equations predict a vacuum light speed $c=1/\sqrt{\epsilon_0\mu_0}$ independent of source motion, and the transformation of Lorentz (1904), the special relativity of Einstein (1905) and the spacetime geometry of Minkowski (1908) together show electromagnetism was covariant all along.

四維勢 $A^\mu=(\phi/c,\mathbf{A})$ 與四維電流 $J^\mu=(c\rho,\mathbf{J})$ 把標勢、向量勢、電荷密度與電流密度各自打包成四維向量，電荷守恆 $\partial_\mu J^\mu=0$ 則是連續方程的協變寫法。
The four-potential $A^\mu=(\phi/c,\mathbf{A})$ and four-current $J^\mu=(c\rho,\mathbf{J})$ package scalar and vector potentials and charge and current densities into four-vectors, with charge conservation $\partial_\mu J^\mu=0$ as the covariant continuity equation.

場張量由四維勢的反對稱導數定義，$F^{\mu\nu}=\partial^\mu A^\nu-\partial^\nu A^\mu$，六個獨立分量恰好是 $\mathbf{E}$ 的三個與 $\mathbf{B}$ 的三個；反對稱性不是額外假設，而是規範不變性與 $\nabla\cdot\mathbf{B}=0$ 的共同要求。
The field tensor is the antisymmetric derivative of the four-potential, $F^{\mu\nu}=\partial^\mu A^\nu-\partial^\nu A^\mu$, its six independent components being exactly the three of $\mathbf{E}$ and three of $\mathbf{B}$; antisymmetry is not an extra assumption but a joint requirement of gauge invariance and $\nabla\cdot\mathbf{B}=0$.

$$
F^{\mu\nu}=\begin{pmatrix}0&-E_x/c&-E_y/c&-E_z/c\\ E_x/c&0&-B_z&B_y\\ E_y/c&B_z&0&-B_x\\ E_z/c&-B_y&B_x&0\end{pmatrix},\qquad \partial_\mu F^{\mu\nu}=\mu_0J^\nu,\qquad \partial_{[\alpha}F_{\beta\gamma]}=0
$$

第一條張量方程含 Gauss 定律與 Ampère–Maxwell 定律，第二條含 $\nabla\cdot\mathbf{B}=0$ 與 Faraday 定律；四條 Maxwell 方程被壓縮成兩條，且在 Lorentz 變換下形式不變。
The first tensor equation contains Gauss's law and the Ampère–Maxwell law, the second contains $\nabla\cdot\mathbf{B}=0$ and Faraday's law; four Maxwell equations compress into two whose form is invariant under Lorentz transformations.

設 $S'$ 系沿 $x$ 方向以速度 $v$ 相對 $S$ 系運動，$\gamma=1/\sqrt{1-v^2/c^2}$，平行分量不變、垂直分量混合，這是解相對論場問題時最常用的一組公式，符號方向必須先確認哪個系在動。
If frame $S'$ moves at speed $v$ along $x$ relative to $S$, with $\gamma=1/\sqrt{1-v^2/c^2}$, parallel components are unchanged and perpendicular components mix; this is the most-used formula set in relativistic field problems, and sign conventions require first confirming which frame moves.

$$
\mathbf{E}'_\parallel=\mathbf{E}_\parallel,\quad \mathbf{B}'_\parallel=\mathbf{B}_\parallel,\quad \mathbf{E}'_\perp=\gamma\left(\mathbf{E}+\mathbf{v}\times\mathbf{B}\right)_\perp,\quad \mathbf{B}'_\perp=\gamma\left(\mathbf{B}-\frac{\mathbf{v}\times\mathbf{E}}{c^2}\right)_\perp
$$

兩個 Lorentz 不變量決定場的本性：$\mathbf{E}\cdot\mathbf{B}$ 與 $E^2-c^2B^2$ 在一切慣性系相同；前者為零且後者為正時存在純電場的參考系，後者為負時存在純磁場的參考系，兩者皆零且場非零則是平面波型場。
Two Lorentz invariants fix the character of a field: $\mathbf{E}\cdot\mathbf{B}$ and $E^2-c^2B^2$ are the same in every inertial frame; if the first vanishes and the second is positive a purely electric frame exists, if the second is negative a purely magnetic frame exists, and if both vanish with nonzero field the field is plane-wave-like.

若 $\mathbf{E}\cdot\mathbf{B}\neq0$，任何變換都不能消去其中一個場，最多只能變到 $\mathbf{E}'\parallel\mathbf{B}'$；這是判斷「換個參考系能否簡化」時先算不變量、再動手變換的理由。
If $\mathbf{E}\cdot\mathbf{B}\neq0$ no transformation can eliminate either field, at best reaching $\mathbf{E}'\parallel\mathbf{B}'$; this is why one computes invariants before attempting a transformation to simplify a field.

勻速運動點電荷的場是 Heaviside (1889) 年先預言、相對論自然給出的結果：場線指向電荷的現時位置而非遲滯位置，橫向場增強 $\gamma$ 倍、縱向場壓低 $1/\gamma^2$ 倍，高速時場被壓成垂直於運動方向的薄餅。
The field of a uniformly moving point charge, predicted by Heaviside (1889) and delivered naturally by relativity, points from the present position rather than the retarded one, with transverse field enhanced by $\gamma$ and longitudinal field reduced by $1/\gamma^2$, flattening into a pancake normal to the motion at high speed.

$$
\mathbf{E}=\frac{q}{4\pi\epsilon_0}\frac{(1-\beta^2)\,\hat{\mathbf{R}}}{R^2\left(1-\beta^2\sin^2\theta\right)^{3/2}},\qquad \mathbf{B}=\frac{\mathbf{v}\times\mathbf{E}}{c^2}
$$

上式 $\mathbf{R}$ 由電荷現時位置指向場點，$\theta$ 是 $\mathbf{v}$ 與 $\mathbf{R}$ 的夾角；$\beta\to0$ 時回到 Coulomb 定律，$\mathbf{B}$ 公式則顯示運動電荷的磁場完全由其電場與速度決定，不需要獨立的磁源。
Here $\mathbf{R}$ runs from the charge's present position to the field point and $\theta$ is the angle between $\mathbf{v}$ and $\mathbf{R}$; as $\beta\to0$ Coulomb's law returns, and the $\mathbf{B}$ formula shows a moving charge's magnetic field is fixed entirely by its electric field and velocity, needing no independent magnetic source.

載流導線的磁力可以用相對論重新理解：實驗室系中導線電中性、只有磁力作用於運動試驗電荷；換到電荷靜止系，正負電荷線密度因長度收縮程度不同而不再抵消，淨電荷的電場給出同一個力。
The magnetic force from a current-carrying wire can be re-read relativistically: in the laboratory the wire is neutral and only magnetic force acts on a moving test charge, but in the charge's rest frame positive and negative line densities length-contract differently, no longer cancel, and the net charge's electric field gives the same force.

這個例子說明磁力是電力的相對論修正，量級由 $v^2/c^2$ 控制卻因導線中電荷數目龐大而可觀；它也提醒我們，$\mathbf{E}$ 與 $\mathbf{B}$ 的劃分是觀察者依賴的，$F^{\mu\nu}$ 才是客觀對象。
The example shows magnetic force as a relativistic correction to electric force, scaled by $v^2/c^2$ yet sizable because a wire contains enormous numbers of charges; it also reminds us that the $\mathbf{E}$–$\mathbf{B}$ split is observer-dependent while $F^{\mu\nu}$ is the objective object.

Lorenz (1867) 年的規範條件 $\partial_\mu A^\mu=0$ 使每個四維勢分量服從波動方程 $\Box A^\mu=\mu_0J^\mu$，解是遲滯勢：場點在時刻 $t$ 只感受源在遲滯時刻 $t_r=t-|\mathbf{r}-\mathbf{r}_s(t_r)|/c$ 的狀態，資訊以光速傳播被寫進公式。
The gauge condition of Lorenz (1867), $\partial_\mu A^\mu=0$, makes each four-potential component obey the wave equation $\Box A^\mu=\mu_0J^\mu$, solved by retarded potentials: a field point at time $t$ feels the source only at retarded time $t_r=t-|\mathbf{r}-\mathbf{r}_s(t_r)|/c$, with information travelling at light speed built into the formula.

任意運動點電荷的場由 Liénard (1898) 年與 Wiechert (1900) 年的勢給出，分成隨距離 $1/R^2$ 衰減的速度場與 $1/R$ 衰減的加速度場，後者就是輻射；電荷不加速便不輻射，這是天線與同步輻射光源的共同起點。
Fields of an arbitrarily moving point charge follow from the potentials of Liénard (1898) and Wiechert (1900), splitting into a velocity field falling as $1/R^2$ and an acceleration field falling as $1/R$, the latter being radiation; an unaccelerated charge does not radiate, the shared starting point of antennas and synchrotron light sources.

應用上，相對論場變換是加速器磁鐵設計、電漿物理中 $\mathbf{E}\times\mathbf{B}$ 漂移與理想磁流體條件 $\mathbf{E}+\mathbf{v}\times\mathbf{B}=0$、以及脈衝星磁層建模的日常工具；凡是速度不可忽略或精度要求高處，先算不變量再選參考系。
In applications, relativistic field transformation is a daily tool in accelerator magnet design, plasma $\mathbf{E}\times\mathbf{B}$ drift and the ideal-MHD condition $\mathbf{E}+\mathbf{v}\times\mathbf{B}=0$, and pulsar magnetosphere modelling; wherever speeds are non-negligible or precision matters, compute invariants first and then choose the frame.

```mermaid
graph TD
    A["Field tensor F mu nu 場張量"] --> B["E and B components 電場與磁場分量"]
    A --> C["Maxwell equations 麥克斯韋方程"]
    B --> D{"Invariants 不變量"}
    D --> E["E dot B nonzero 不可消去任一場"]
    D --> F["E squared greater c2 B2 純電場系存在"]
    D --> G["E squared less c2 B2 純磁場系存在"]
    D --> H["Both zero 兩者皆零平面波型"]
    F --> I["Lorentz transform 洛倫茲變換"]
    G --> I
    C --> I
    I --> J["Moving charge fields 運動電荷場"]
```


## 編號詳解與數值解答 Numbered Worked Solutions

以下十題涵蓋鏡像法、多極、電介質、磁性材料、Maxwell 應力與相對論變換，每題給出設定、關鍵公式、數值代入與極限或量級檢查；常數取 $\epsilon_0=8.854\times10^{-12}\ \mathrm{F\,m^{-1}}$、$\mu_0=4\pi\times10^{-7}\ \mathrm{H\,m^{-1}}$、$c=2.998\times10^8\ \mathrm{m\,s^{-1}}$。
The ten problems below cover images, multipoles, dielectrics, magnetic materials, Maxwell stress and relativistic transformation, each giving setup, key formula, numerical substitution and a limit or order-of-magnitude check, with $\epsilon_0=8.854\times10^{-12}\ \mathrm{F\,m^{-1}}$, $\mu_0=4\pi\times10^{-7}\ \mathrm{H\,m^{-1}}$ and $c=2.998\times10^8\ \mathrm{m\,s^{-1}}$.

### 詳解 1：接地平面鏡像法 Solution 1: Image charge at a grounded plane

題目：點電荷 $q=+1.0\ \mu\mathrm{C}$ 位於接地導體平面上方 $a=0.10\ \mathrm{m}$，求電荷受力、系統能量與平面上最大感應面電荷密度。
Problem: a charge $q=+1.0\ \mu\mathrm{C}$ sits $a=0.10\ \mathrm{m}$ above a grounded conducting plane; find the force on it, the system energy, and the maximum induced surface charge density.

解法：在平面下方鏡像位置放 $-q$，平面上電勢處處為零、物理區域滿足 Poisson 方程，由唯一性定理此即正確場；電荷與鏡像相距 $2a$，受力指向平面。
Solution: place $-q$ at the mirror point below the plane; potential vanishes on the plane and Poisson's equation holds in the physical region, so by uniqueness this is the exact field, and the charge is attracted toward its image at distance $2a$.

$$
F=\frac{1}{4\pi\epsilon_0}\frac{q^2}{(2a)^2}=\frac{(8.988\times10^9)(1.0\times10^{-6})^2}{(0.20)^2}\approx0.225\ \mathrm{N}
$$

能量不是兩點電荷相互作用能的全部，因為感應電荷隨 $q$ 移動而重新分佈，正確結果多一個 $1/2$ 因子，$U=-q^2/(16\pi\epsilon_0a)$；漏掉這因子是鏡像法最常見的錯誤。
The energy is not the full two-charge interaction energy, because induced charge redistributes as $q$ moves; the correct result carries an extra factor $1/2$, $U=-q^2/(16\pi\epsilon_0a)$, and omitting it is the commonest image-method error.

$$
U=-\frac{(8.988\times10^9)(1.0\times10^{-6})^2}{4(0.10)}\approx-2.25\times10^{-2}\ \mathrm{J},\qquad \sigma_{\max}=-\frac{q}{2\pi a^2}\approx-1.59\times10^{-5}\ \mathrm{C\,m^{-2}}
$$

檢查：$\sigma$ 在電荷正下方最大、向外按 $(a^2+\rho^2)^{-3/2}$ 衰減，對全平面積分得 $-q$，與感應總電荷應等於 $-q$ 一致；$a\to\infty$ 時力與能量都趨零，合理。
Check: $\sigma$ peaks directly below the charge and falls as $(a^2+\rho^2)^{-3/2}$, integrating over the plane to $-q$ as required, and force and energy vanish as $a\to\infty$, as they should.

### 詳解 2：線性四極子的遠場電勢 Solution 2: Far-field potential of a linear quadrupole

題目：$+q$ 位於 $z=\pm a$、$-2q$ 位於原點，$q=1.0\ \mathrm{nC}$、$a=1.0\ \mathrm{cm}$；求 $r=10\ \mathrm{cm}$ 處軸上（$\theta=0$）與赤道（$\theta=90^\circ$）的四極近似電勢，並與精確值比較。
Problem: charges $+q$ at $z=\pm a$ and $-2q$ at the origin, with $q=1.0\ \mathrm{nC}$ and $a=1.0\ \mathrm{cm}$; find the quadrupole-approximation potential at $r=10\ \mathrm{cm}$ on axis ($\theta=0$) and equator ($\theta=90^\circ$) and compare with exact values.

解法：總電荷為零、偶極矩因對稱亦為零，最低非零階是四極；四極矩 $Q_{zz}=\sum q_i(3z_i^2-r_i^2)=4qa^2$，且 $Q_{xx}=Q_{yy}=-2qa^2$ 使張量無跡。
Solution: total charge vanishes and symmetry kills the dipole, so the quadrupole leads; its moment is $Q_{zz}=\sum q_i(3z_i^2-r_i^2)=4qa^2$ with $Q_{xx}=Q_{yy}=-2qa^2$ keeping the tensor traceless.

$$
V_{\text{quad}}=\frac{1}{4\pi\epsilon_0}\frac{1}{2r^3}\sum_{ij}Q_{ij}\hat r_i\hat r_j,\qquad V(0)=\frac{1}{4\pi\epsilon_0}\frac{2qa^2}{r^3}\approx1.80\ \mathrm{V},\qquad V(90^\circ)=-\frac{1}{4\pi\epsilon_0}\frac{qa^2}{r^3}\approx-0.899\ \mathrm{V}
$$

精確值在軸上為 $\frac{q}{4\pi\epsilon_0}\left(\frac{1}{r-a}+\frac{1}{r+a}-\frac{2}{r}\right)\approx1.82\ \mathrm{V}$，赤道上為 $\frac{q}{4\pi\epsilon_0}\left(\frac{2}{\sqrt{r^2+a^2}}-\frac{2}{r}\right)\approx-0.892\ \mathrm{V}$，近似誤差約百分之一，與下一階相對量級 $(a/r)^2=0.01$ 一致。
Exact values are $\frac{q}{4\pi\epsilon_0}\left(\frac{1}{r-a}+\frac{1}{r+a}-\frac{2}{r}\right)\approx1.82\ \mathrm{V}$ on axis and $\frac{q}{4\pi\epsilon_0}\left(\frac{2}{\sqrt{r^2+a^2}}-\frac{2}{r}\right)\approx-0.892\ \mathrm{V}$ on the equator, so the approximation errs by about one percent, matching the next-order relative size $(a/r)^2=0.01$.

檢查：軸上電勢為正、赤道為負且絕對值為軸上之半，正是 $P_2(\cos\theta)=\frac12(3\cos^2\theta-1)$ 在 $\theta=0$ 與 $90^\circ$ 的比值 $1:-\frac12$，角向圖樣正確。
Check: the potential is positive on axis, negative on the equator at half the magnitude, exactly the ratio $1:-\frac12$ of $P_2(\cos\theta)=\frac12(3\cos^2\theta-1)$ at $\theta=0$ and $90^\circ$, confirming the angular pattern.

### 詳解 3：水分子偶極場與力矩 Solution 3: Dipole field and torque for a water molecule

題目：水分子偶極矩 $p=6.17\times10^{-30}\ \mathrm{C\,m}$（約 $1.85$ Debye），求 $r=1.0\ \mathrm{nm}$ 處軸向與赤道方向的偶極電場，以及在均勻外場 $E=1.0\times10^5\ \mathrm{V\,m^{-1}}$ 中的最大力矩與取向能差。
Problem: a water molecule has dipole moment $p=6.17\times10^{-30}\ \mathrm{C\,m}$ (about $1.85$ Debye); find its dipole field at $r=1.0\ \mathrm{nm}$ axially and equatorially, and its maximum torque and orientation energy scale in a uniform field $E=1.0\times10^5\ \mathrm{V\,m^{-1}}$.

解法：偶極場 $\mathbf{E}=\frac{1}{4\pi\epsilon_0r^3}[3(\mathbf{p}\cdot\hat{\mathbf{r}})\hat{\mathbf{r}}-\mathbf{p}]$，軸向 $\hat{\mathbf{r}}\parallel\mathbf{p}$ 給出兩倍因子，赤道方向給出負號。
Solution: the dipole field $\mathbf{E}=\frac{1}{4\pi\epsilon_0r^3}[3(\mathbf{p}\cdot\hat{\mathbf{r}})\hat{\mathbf{r}}-\mathbf{p}]$ gives a factor of two on axis where $\hat{\mathbf{r}}\parallel\mathbf{p}$ and a minus sign on the equator.

$$
E_{\text{axial}}=\frac{1}{4\pi\epsilon_0}\frac{2p}{r^3}\approx1.11\times10^8\ \mathrm{V\,m^{-1}},\qquad E_{\text{eq}}=-\frac{1}{4\pi\epsilon_0}\frac{p}{r^3}\approx-5.55\times10^7\ \mathrm{V\,m^{-1}}
$$

力矩 $\boldsymbol{\tau}=\mathbf{p}\times\mathbf{E}$ 在垂直時最大，能量 $U=-\mathbf{p}\cdot\mathbf{E}$ 在平行與反平行間相差 $2pE$。
Torque $\boldsymbol{\tau}=\mathbf{p}\times\mathbf{E}$ peaks at right angles, and energy $U=-\mathbf{p}\cdot\mathbf{E}$ differs by $2pE$ between parallel and antiparallel alignment.

$$
\tau_{\max}=pE\approx6.17\times10^{-25}\ \mathrm{N\,m},\qquad \Delta U=2pE\approx1.23\times10^{-24}\ \mathrm{J}
$$

檢查：室溫熱能 $k_BT\approx4.14\times10^{-21}\ \mathrm{J}$ 比 $\Delta U$ 大約三千倍，所以此場強下取向幾乎完全被熱擾動洗掉，與 Deep Dive 4 中 Langevin 小 $x$ 結論一致；分子尺度附近的場卻高達 $10^8\ \mathrm{V\,m^{-1}}$，說明氫鍵等分子間作用為何強。
Check: room-temperature thermal energy $k_BT\approx4.14\times10^{-21}\ \mathrm{J}$ exceeds $\Delta U$ by a factor near three thousand, so alignment is almost entirely washed out at this field, consistent with the small-$x$ Langevin result in Deep Dive 4, while near-molecular fields reach $10^8\ \mathrm{V\,m^{-1}}$, explaining strong intermolecular forces such as hydrogen bonds.

### 詳解 4：電介質球的內場與介電泳力 Solution 4: Internal field and dielectrophoretic force on a dielectric sphere

題目：半徑 $R=1.0\ \mathrm{cm}$、$\epsilon_r=4.0$ 的電介質球置於均勻外場 $E_0=1.0\times10^5\ \mathrm{V\,m^{-1}}$，求球內場、最大束縛面電荷密度與等效偶極矩；若場梯度 $\nabla E_0^2=2.0\times10^{11}\ \mathrm{V^2\,m^{-3}}$，求介電泳力。
Problem: a dielectric sphere of radius $R=1.0\ \mathrm{cm}$ and $\epsilon_r=4.0$ sits in a uniform field $E_0=1.0\times10^5\ \mathrm{V\,m^{-1}}$; find the internal field, maximum bound surface charge density and equivalent dipole moment, plus the dielectrophoretic force for field gradient $\nabla E_0^2=2.0\times10^{11}\ \mathrm{V^2\,m^{-3}}$.

解法：套用 Deep Dive 3 的邊界條件結果，球內場均勻且被退極化壓低，球外場等效於偶極矩 $\mathbf{p}=4\pi\epsilon_0R^3\frac{\epsilon_r-1}{\epsilon_r+2}\mathbf{E}_0$ 的偶極場疊加原外場。
Solution: applying the boundary-condition result of Deep Dive 3, the internal field is uniform and reduced by depolarisation, while the external field is the applied field plus that of a dipole $\mathbf{p}=4\pi\epsilon_0R^3\frac{\epsilon_r-1}{\epsilon_r+2}\mathbf{E}_0$.

$$
E_{\text{in}}=\frac{3}{\epsilon_r+2}E_0=\frac{3}{6}(1.0\times10^5)=5.0\times10^4\ \mathrm{V\,m^{-1}},\qquad \sigma_{b,\max}=3\epsilon_0\frac{\epsilon_r-1}{\epsilon_r+2}E_0\approx1.33\times10^{-6}\ \mathrm{C\,m^{-2}}
$$

$$
p=4\pi\epsilon_0(0.010)^3\cdot\frac{3}{6}\cdot(1.0\times10^5)\approx5.56\times10^{-12}\ \mathrm{C\,m},\qquad \alpha\equiv\frac{p}{E_0}\approx5.56\times10^{-17}\ \mathrm{C\,m^2\,V^{-1}}
$$

感應偶極的有效勢能為 $U_{\text{eff}}=-\frac12\alpha E_0^2$（$1/2$ 因偶極由場本身感應），力沿場強增加方向，$\mathbf{F}=\frac12\alpha\nabla E_0^2$。
The induced dipole has effective potential energy $U_{\text{eff}}=-\frac12\alpha E_0^2$, the $1/2$ arising because the field induces the dipole itself, and force points toward increasing field strength, $\mathbf{F}=\frac12\alpha\nabla E_0^2$.

$$
F=\tfrac12(5.56\times10^{-17})(2.0\times10^{11})\approx5.56\times10^{-6}\ \mathrm{N}
$$

檢查：$\epsilon_r\to1$ 時 $p\to0$、$E_{\text{in}}\to E_0$；$\epsilon_r\to\infty$ 時 $E_{\text{in}}\to0$ 回到導體球，兩極限都正確；力雖只有微牛頓量級，對細胞與微粒的介電泳分離已足夠，因為其重量同樣微小。
Check: as $\epsilon_r\to1$, $p\to0$ and $E_{\text{in}}\to E_0$, and as $\epsilon_r\to\infty$, $E_{\text{in}}\to0$ recovering the conducting sphere, so both limits are correct; the micronewton force suffices for dielectrophoretic separation of cells and particles because their weights are comparably tiny.

### 詳解 5：填充電介質的球形電容器 Solution 5: Spherical capacitor filled with dielectric

題目：內球半徑 $a=2.0\ \mathrm{cm}$、外球內半徑 $b=3.0\ \mathrm{cm}$，間隙填滿 $\epsilon_r=3.0$ 電介質，電壓 $100\ \mathrm{V}$；求電容、自由電荷與儲能。
Problem: a spherical capacitor has inner radius $a=2.0\ \mathrm{cm}$ and outer inner radius $b=3.0\ \mathrm{cm}$, the gap filled with dielectric $\epsilon_r=3.0$ at $100\ \mathrm{V}$; find capacitance, free charge and stored energy.

解法：內球帶自由電荷 $Q$ 時，由 $\mathbf{D}$ 的 Gauss 定律 $D=Q/(4\pi r^2)$，電場 $E=D/(\epsilon_0\epsilon_r)$，積分 $a$ 到 $b$ 得電壓，電容隨之而來。
Solution: with free charge $Q$ on the inner sphere, Gauss's law for $\mathbf{D}$ gives $D=Q/(4\pi r^2)$ and $E=D/(\epsilon_0\epsilon_r)$; integrating from $a$ to $b$ gives the voltage and hence the capacitance.

$$
C=\frac{4\pi\epsilon_0\epsilon_rab}{b-a}=\frac{4\pi(8.854\times10^{-12})(3.0)(0.020)(0.030)}{0.010}\approx2.00\times10^{-11}\ \mathrm{F}=20.0\ \mathrm{pF}
$$

$$
Q=CV\approx2.00\times10^{-9}\ \mathrm{C},\qquad U=\tfrac12CV^2\approx1.00\times10^{-7}\ \mathrm{J}
$$

檢查：$b\to\infty$ 時 $C\to4\pi\epsilon_0\epsilon_ra$，回到孤立球電容（真空中 $a=2.0\ \mathrm{cm}$ 約 $2.22\ \mathrm{pF}$）；$b-a\ll a$ 時 $C\approx\epsilon_0\epsilon_r(4\pi a^2)/(b-a)$，回到平行板公式以球面積代入，兩極限都對。
Check: as $b\to\infty$, $C\to4\pi\epsilon_0\epsilon_ra$, the isolated-sphere capacitance (about $2.22\ \mathrm{pF}$ for $a=2.0\ \mathrm{cm}$ in vacuum), and for $b-a\ll a$, $C\approx\epsilon_0\epsilon_r(4\pi a^2)/(b-a)$, the parallel-plate formula with spherical area, so both limits work.


### 詳解 6：雙層電介質平行板電容器 Solution 6: Two-layer parallel-plate capacitor

題目：面積 $A=100\ \mathrm{cm^2}$ 的平行板電容器，兩層電介質各厚 $1.0\ \mathrm{mm}$，$\epsilon_{r1}=2.0$、$\epsilon_{r2}=6.0$，總電壓 $100\ \mathrm{V}$；求總電容與每層電場。
Problem: a parallel-plate capacitor of area $A=100\ \mathrm{cm^2}$ has two dielectric layers each $1.0\ \mathrm{mm}$ thick with $\epsilon_{r1}=2.0$ and $\epsilon_{r2}=6.0$ under $100\ \mathrm{V}$; find total capacitance and the field in each layer.

解法：介面無自由電荷，$\mathbf{D}$ 法向連續，兩層等效串聯電容；$\mathbf{D}$ 相同而 $\epsilon$ 不同，低介電層承受較高電場，這是絕緣設計中「弱層先擊穿」的根源。
Solution: with no free charge at the interface, normal $\mathbf{D}$ is continuous and the layers act as series capacitors; equal $\mathbf{D}$ with different $\epsilon$ means the low-permittivity layer carries the higher field, the root of "weak layer breaks down first" in insulation design.

$$
C_1=\frac{\epsilon_0\epsilon_{r1}A}{d}\approx177\ \mathrm{pF},\qquad C_2=\frac{\epsilon_0\epsilon_{r2}A}{d}\approx531\ \mathrm{pF},\qquad C=\left(\frac1{C_1}+\frac1{C_2}\right)^{-1}\approx133\ \mathrm{pF}
$$

$$
Q=CV\approx1.33\times10^{-8}\ \mathrm{C},\qquad E_1=\frac{Q}{\epsilon_0\epsilon_{r1}A}=7.50\times10^4\ \mathrm{V\,m^{-1}},\qquad E_2=\frac{Q}{\epsilon_0\epsilon_{r2}A}=2.50\times10^4\ \mathrm{V\,m^{-1}}
$$

檢查：兩層電壓 $E_1d+E_2d=75+25=100\ \mathrm{V}$，與總電壓一致；$E_1/E_2=\epsilon_{r2}/\epsilon_{r1}=3$，符合 $\mathbf{D}$ 連續；若兩層 $\epsilon_r$ 相同，結果退化為單層厚度加倍的電容，正確。
Check: layer voltages sum to $E_1d+E_2d=75+25=100\ \mathrm{V}$ as required, $E_1/E_2=\epsilon_{r2}/\epsilon_{r1}=3$ matches $\mathbf{D}$ continuity, and equal permittivities would reduce the result to a single layer of double thickness, as expected.

### 詳解 7：高磁導率球的屏蔽與增強 Solution 7: Shielding and enhancement by a high-permeability sphere

題目：$\mu_r=1000$ 的線性磁性球置於均勻外場 $H_0=1000\ \mathrm{A\,m^{-1}}$（即 $B_0=\mu_0H_0\approx1.26\ \mathrm{mT}$），求球內 $\mathbf{H}$ 與 $\mathbf{B}$，並說明為何 $\mathbf{H}$ 被壓低而 $\mathbf{B}$ 被增強。
Problem: a linear magnetic sphere with $\mu_r=1000$ sits in a uniform applied field $H_0=1000\ \mathrm{A\,m^{-1}}$ (so $B_0=\mu_0H_0\approx1.26\ \mathrm{mT}$); find internal $\mathbf{H}$ and $\mathbf{B}$ and explain why $\mathbf{H}$ is reduced while $\mathbf{B}$ is enhanced.

解法：直接套用 Deep Dive 4 的磁性球公式，退磁場 $-N\mathbf{M}$（$N=1/3$）抵消大部分外加 $\mathbf{H}$，但 $\mathbf{B}=\mu\mathbf{H}$ 中巨大的 $\mu$ 使磁通密度仍高於外場，磁力線被吸進高磁導材料。
Solution: applying the magnetic-sphere formulas of Deep Dive 4, the demagnetising field $-N\mathbf{M}$ with $N=1/3$ cancels most of the applied $\mathbf{H}$, yet the huge $\mu$ in $\mathbf{B}=\mu\mathbf{H}$ keeps flux density above the applied value as field lines are drawn into the high-permeability material.

$$
H_{\text{in}}=\frac{3}{\mu_r+2}H_0=\frac{3}{1002}(1000)\approx2.99\ \mathrm{A\,m^{-1}},\qquad B_{\text{in}}=\frac{3\mu_r}{\mu_r+2}B_0\approx2.99\,B_0\approx3.76\ \mathrm{mT}
$$

檢查：$\mu_r\to\infty$ 時 $H_{\text{in}}\to0$ 而 $B_{\text{in}}\to3B_0$，增強有上限，這是球形幾何退磁的結果；真實鐵磁體還受飽和限制（鐵約 $2\ \mathrm{T}$），此題 $3.76\ \mathrm{mT}$ 遠低於飽和，線性假設自洽；磁屏蔽外殼利用同一原理把磁通導入殼體、保護內部空腔。
Check: as $\mu_r\to\infty$, $H_{\text{in}}\to0$ while $B_{\text{in}}\to3B_0$, so enhancement is capped by spherical demagnetising geometry; real ferromagnets also saturate (iron near $2\ \mathrm{T}$), and at $3.76\ \mathrm{mT}$ this problem is far below saturation so linearity is self-consistent, while magnetic shielding shells exploit the same principle by shunting flux through the shell to protect the cavity.

### 詳解 8：Maxwell 應力——電容器極板壓力與輻射壓 Solution 8: Maxwell stress — capacitor plate pressure and radiation pressure

題目：（甲）平行板電容器板間電場 $E=1.0\times10^6\ \mathrm{V\,m^{-1}}$，極板面積 $A=100\ \mathrm{cm^2}$，求極板所受吸引力；（乙）強度 $S=1361\ \mathrm{W\,m^{-2}}$ 的陽光正入射完全反射面，求輻射壓。
Problem: (a) a parallel-plate capacitor has inter-plate field $E=1.0\times10^6\ \mathrm{V\,m^{-1}}$ and plate area $A=100\ \mathrm{cm^2}$; find the attractive force on a plate. (b) sunlight of intensity $S=1361\ \mathrm{W\,m^{-2}}$ strikes a perfect reflector at normal incidence; find the radiation pressure.

解法：（甲）在板間取封閉面，應力張量法向分量給出靜電壓 $P=\epsilon_0E^2/2$，恰等於場能量密度 $u=\frac12\epsilon_0E^2$；注意極板只受「另一板」場的作用，用總場計算必須帶 $1/2$，應力法自動給出正確因子。
Solution: (a) taking a closed surface between the plates, the normal stress component gives electrostatic pressure $P=\epsilon_0E^2/2$, equal to field energy density $u=\frac12\epsilon_0E^2$; a plate feels only the other plate's field, so using the total field requires the $1/2$, which the stress method supplies automatically.

$$
P=\frac{\epsilon_0E^2}{2}=\frac{(8.854\times10^{-12})(1.0\times10^{12})}{2}\approx4.43\ \mathrm{Pa},\qquad F=PA\approx4.43(0.010)\approx4.43\times10^{-2}\ \mathrm{N}
$$

（乙）反射使電磁動量反向，壓力為入射動量流的兩倍，$P=2S/c$；完全吸收面則只有一半，$P=S/c$。
(b) reflection reverses electromagnetic momentum, so pressure is twice the incident momentum flux, $P=2S/c$, while a perfect absorber takes only half, $P=S/c$.

$$
P_{\text{refl}}=\frac{2S}{c}=\frac{2(1361)}{2.998\times10^8}\approx9.08\times10^{-6}\ \mathrm{Pa},\qquad P_{\text{abs}}=\frac{S}{c}\approx4.54\times10^{-6}\ \mathrm{Pa}
$$

檢查：（甲）以能量法驗算，固定電荷下 $U=Q^2d/(2\epsilon_0A)$，$F=-dU/dd$ 的大小同為 $\epsilon_0E^2A/2$，兩法一致；（乙）輻射壓雖只有微帕量級，作用在太陽帆的大面積上、長時間累積，仍可提供可觀的 $\Delta v$。
Check: (a) the energy method agrees, since at fixed charge $U=Q^2d/(2\epsilon_0A)$ gives $|F|=|dU/dd|=\epsilon_0E^2A/2$; (b) although radiation pressure is only micropascals, acting over a solar sail's large area for long times it still delivers appreciable $\Delta v$.

### 詳解 9：螺線管磁場、電感與儲能 Solution 9: Solenoid field, inductance and stored energy

題目：長螺線管長 $\ell=0.20\ \mathrm{m}$、半徑 $0.020\ \mathrm{m}$、匝密度 $n=1000\ \mathrm{m^{-1}}$，電流 $I=2.0\ \mathrm{A}$，忽略邊緣效應；求管內磁場、電感與儲能，並用能量密度驗算。
Problem: a long solenoid of length $\ell=0.20\ \mathrm{m}$, radius $0.020\ \mathrm{m}$ and turn density $n=1000\ \mathrm{m^{-1}}$ carries $I=2.0\ \mathrm{A}$; neglecting fringing, find internal field, inductance and stored energy, and verify with energy density.

解法：Ampère 定律給出管內均勻場 $B=\mu_0nI$，磁通匝鏈數給出電感 $L=\mu_0n^2A\ell$，儲能 $U=\frac12LI^2$。
Solution: Ampère's law gives uniform internal field $B=\mu_0nI$, flux linkage gives inductance $L=\mu_0n^2A\ell$, and stored energy is $U=\frac12LI^2$.

$$
B=\mu_0nI=(4\pi\times10^{-7})(1000)(2.0)\approx2.51\times10^{-3}\ \mathrm{T},\qquad L=\mu_0n^2(\pi(0.020)^2)(0.20)\approx3.16\times10^{-4}\ \mathrm{H}
$$

$$
U=\tfrac12LI^2=\tfrac12(3.16\times10^{-4})(2.0)^2\approx6.32\times10^{-4}\ \mathrm{J}
$$

以能量密度驗算：$u=B^2/(2\mu_0)\approx2.51\ \mathrm{J\,m^{-3}}$，管體積 $A\ell=\pi(0.020)^2(0.20)\approx2.51\times10^{-4}\ \mathrm{m^3}$，乘積 $uA\ell\approx6.32\times10^{-4}\ \mathrm{J}$，與 $\frac12LI^2$ 一致。
Verifying by energy density, $u=B^2/(2\mu_0)\approx2.51\ \mathrm{J\,m^{-3}}$ times volume $A\ell=\pi(0.020)^2(0.20)\approx2.51\times10^{-4}\ \mathrm{m^3}$ gives $uA\ell\approx6.32\times10^{-4}\ \mathrm{J}$, matching $\frac12LI^2$.

檢查：若插入 $\mu_r=1000$ 鐵芯且未飽和，$B$、$L$、$U$（固定電流下）各增約千倍，$B$ 達 $2.5\ \mathrm{T}$ 已超過鐵的飽和，線性外推失效，必須改用實際 $B$–$H$ 曲線，這正是 Deep Dive 4 強調的限制。
Check: inserting an unsaturated $\mu_r=1000$ core would multiply $B$, $L$ and $U$ at fixed current by about a thousand, but $B$ would reach $2.5\ \mathrm{T}$, beyond iron saturation, so linear extrapolation fails and the real $B$–$H$ curve is required, exactly the limitation stressed in Deep Dive 4.

### 詳解 10：相對論場變換——純電場在運動系中的磁場 Solution 10: Relativistic transformation — magnetic field of a pure electric field in a moving frame

題目：$S$ 系中只有均勻電場 $\mathbf{E}=1.0\times10^6\,\hat{\mathbf{y}}\ \mathrm{V\,m^{-1}}$、$\mathbf{B}=0$；$S'$ 系以 $v=0.60c$ 沿 $+x$ 方向相對 $S$ 運動，求 $S'$ 系中的 $\mathbf{E}'$ 與 $\mathbf{B}'$，並驗證不變量。
Problem: frame $S$ contains only a uniform electric field $\mathbf{E}=1.0\times10^6\,\hat{\mathbf{y}}\ \mathrm{V\,m^{-1}}$ with $\mathbf{B}=0$; frame $S'$ moves at $v=0.60c$ along $+x$ relative to $S$; find $\mathbf{E}'$ and $\mathbf{B}'$ in $S'$ and verify the invariants.

解法：$\beta=0.60$ 給出 $\gamma=1/\sqrt{1-0.36}=1.25$；電場垂直於運動方向，套用 Deep Dive 5 的垂直分量變換，$\mathbf{E}'_\perp=\gamma(\mathbf{E}+\mathbf{v}\times\mathbf{B})_\perp$、$\mathbf{B}'_\perp=\gamma(\mathbf{B}-\mathbf{v}\times\mathbf{E}/c^2)_\perp$。
Solution: $\beta=0.60$ gives $\gamma=1/\sqrt{1-0.36}=1.25$; the field is perpendicular to the motion, so the perpendicular transformation of Deep Dive 5 applies, $\mathbf{E}'_\perp=\gamma(\mathbf{E}+\mathbf{v}\times\mathbf{B})_\perp$ and $\mathbf{B}'_\perp=\gamma(\mathbf{B}-\mathbf{v}\times\mathbf{E}/c^2)_\perp$.

$$
\mathbf{E}'=\gamma\mathbf{E}=1.25\times10^6\,\hat{\mathbf{y}}\ \mathrm{V\,m^{-1}},\qquad \mathbf{B}'=-\gamma\frac{\mathbf{v}\times\mathbf{E}}{c^2}=-\frac{\gamma\beta E}{c}\,\hat{\mathbf{z}}\approx-2.50\times10^{-3}\,\hat{\mathbf{z}}\ \mathrm{T}
$$

其中 $\mathbf{v}\times\mathbf{E}=vE\,(\hat{\mathbf{x}}\times\hat{\mathbf{y}})=vE\,\hat{\mathbf{z}}$，故 $\mathbf{B}'$ 沿 $-z$ 方向，大小 $\gamma\beta E/c=1.25(0.60)(1.0\times10^6)/(2.998\times10^8)\approx2.50\times10^{-3}\ \mathrm{T}$。
Here $\mathbf{v}\times\mathbf{E}=vE\,(\hat{\mathbf{x}}\times\hat{\mathbf{y}})=vE\,\hat{\mathbf{z}}$, so $\mathbf{B}'$ points along $-z$ with magnitude $\gamma\beta E/c=1.25(0.60)(1.0\times10^6)/(2.998\times10^8)\approx2.50\times10^{-3}\ \mathrm{T}$.

驗證不變量：$S$ 系 $\mathbf{E}\cdot\mathbf{B}=0$、$E^2-c^2B^2=1.0\times10^{12}\ \mathrm{V^2\,m^{-2}}$；$S'$ 系 $\mathbf{E}'\perp\mathbf{B}'$ 故點積仍為零，且 $E'^2-c^2B'^2=(1.25\times10^6)^2-c^2(2.50\times10^{-3})^2\approx1.5625\times10^{12}-0.5625\times10^{12}=1.0\times10^{12}\ \mathrm{V^2\,m^{-2}}$，兩不變量都守恆。
Verifying invariants, in $S$ we have $\mathbf{E}\cdot\mathbf{B}=0$ and $E^2-c^2B^2=1.0\times10^{12}\ \mathrm{V^2\,m^{-2}}$; in $S'$, $\mathbf{E}'\perp\mathbf{B}'$ keeps the dot product zero and $E'^2-c^2B'^2=(1.25\times10^6)^2-c^2(2.50\times10^{-3})^2\approx1.5625\times10^{12}-0.5625\times10^{12}=1.0\times10^{12}\ \mathrm{V^2\,m^{-2}}$, so both invariants are conserved.

檢查：$E^2-c^2B^2>0$ 預言存在純電場系，正是原來的 $S$ 系，自洽；$\beta\to0$ 時 $\mathbf{E}'\to\mathbf{E}$、$\mathbf{B}'\to0$，回到非相對論極限；運動觀察者量到毫特斯拉量級磁場，顯示「純電場」只是參考系的說法。
Check: $E^2-c^2B^2>0$ predicts a purely electric frame exists, namely the original $S$, consistently; as $\beta\to0$, $\mathbf{E}'\to\mathbf{E}$ and $\mathbf{B}'\to0$, recovering the non-relativistic limit, while the moving observer measures a millitesla-scale magnetic field, showing "pure electric field" is only a frame-dependent statement.

## 關鍵概念 Key Concepts

| 中文術語 Chinese term | English term | Note |
|---|---|---|
| 邊界值問題 | Boundary value problem | Region, sources and Dirichlet or Neumann boundary conditions are settled before solving. |
| 唯一性定理 | Uniqueness theorem | A solution satisfying the equation and every boundary condition is the unique physical solution. |
| 多極展開 | Multipole expansion | Monopole, dipole and quadrupole terms simplify a charge distribution order by order in the far field. |
| 電介質 | Dielectric | Electronic, ionic and orientational polarisation respond on different timescales. |
| 極化 | Polarisation | Bound charge is given by the divergence and normal component of polarisation. |
| 磁化 | Magnetisation | Magnetic moment per unit volume; non-uniform magnetisation and surfaces leave net bound current. |
| 束縛電荷 | Bound charge | In a uniformly polarised medium, bound charge resides on the surface. |
| 束縛電流 | Bound current | Magnetisation is written as bound current rather than magnetic charge. |
| 退磁因子 | Demagnetising factor | Shape-dependent; a sphere has a factor of one third. |
| Maxwell 應力張量 | Maxwell stress tensor | A surface integral of field momentum flux gives the total electromagnetic force. |
| 場張量 | Field tensor | Its six independent components are the three components of the electric field and the three of the magnetic field. |
| Lorentz 不變量 | Lorentz invariant | The two invariants decide whether a purely electric or purely magnetic frame exists. |

## References

- Legendre (1782)
- Green (1828)
- Mossotti (1850)
- Maxwell (1865)
- Lorenz (1867)
- Clausius (1879)
- Heaviside (1889)
- Curie (1895)
- Larmor (1897)
- Liénard (1898)
- Wiechert (1900)
- Lorentz (1904)
- Einstein (1905)
- Langevin (1905)
- Weiss (1907)
- Minkowski (1908)
- Meissner and Ochsenfeld (1933)
- Jackson (1999)
- Griffiths (2017)
