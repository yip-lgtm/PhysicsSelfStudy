# MSPY 6210 — Quantum Field Theory II（量子場論 II）

> MSc Physics Elective | HKUST MSPY 6210
> 重整化、重整化群、非阿貝爾規範理論、量子色動力學、希格斯機制與反常
> Renormalization, renormalization group, non-Abelian gauge theories, QCD, Higgs mechanism, anomalies
> Bilingual 深度自學檔案 · 中英對照

## 本課定位 Course Orientation

QFT I 建立自由場、相互作用圖像與費曼圖；QFT II 回答更尖銳的問題：
圈圖發散之後，理論還剩下甚麼可預測內容？

QFT I builds free fields, the interaction picture, and Feynman diagrams;
QFT II asks a sharper question: after loop diagrams diverge, what
predictive content does the theory still retain?

答案不是把無窮大「藏起來」，而是承認耦合與質量本來就依賴觀測尺度。

The answer is not to hide infinities away, but to acknowledge that
couplings and masses inherently depend on the scale of observation,
as quantities defined by measurement conditions.

本課主線有四條：重整化與重整化群、非阿貝爾規範對稱、
QCD 的漸近自由與禁閉、自發對稱破缺與反常。

Four threads run through the course: renormalization and the RG,
non-Abelian gauge symmetry, asymptotic freedom and confinement in QCD,
and spontaneous symmetry breaking with anomalies.

歷史座標：Yang & Mills 1954 提出非阿貝爾規範理論；
't Hooft 1971 證明自發破缺規範理論可重整；
Gross & Wilczek 1973 與 Politzer 1973 發現漸近自由；
Wilson 1975 以格點規範理論處理強耦合。

Historical anchors: Yang & Mills 1954 proposed non-Abelian gauge theory;
't Hooft 1971 proved that a spontaneously broken gauge theory is
renormalizable; Gross & Wilczek 1973 and Politzer 1973 discovered
asymptotic freedom; Wilson 1975 used lattice gauge theory to treat
strong coupling.

Adler 1969 與 Bell & Jackiw 1969 指出軸向流反常；
Englert & Brout 1964、Higgs 1964 給出質量生成機制。

Adler 1969 and Bell & Jackiw 1969 pointed out the axial-current anomaly;
Englert & Brout 1964 and Higgs 1964 gave the mass-generation mechanism.

## Bilingual Key Concepts 雙語關鍵概念

| 中文術語 | English | 說明/Note |
|---|---|---|
| 重整化 | Renormalization | Couplings and masses depend on the scale of observation |
| 重整化群 | Renormalization group | How parameters change when the scale changes |
| 非阿貝爾規範理論 | Non-Abelian gauge theory | Gluons carry colour and interact directly with each other |
| 量子色動力學 | Quantum chromodynamics (QCD) | SU(3) colour gauge theory with eight gluons |
| 漸近自由 | Asymptotic freedom | The coupling shrinks at high energy |
| 禁閉 | Confinement | No free colour charge; hadrons are colour singlets |
| 希格斯機制 | Higgs mechanism | Mass generation without breaking gauge invariance |
| 反常 | Anomaly | A classical symmetry fails quantumly; gauge anomalies must cancel |

---

## 一、核心心智模型 Core Mental Models

### 模型 1：尺度決定有效描述 Scale Defines the Effective Description

重整化群不是計算技巧，而是「換一把尺，參數如何跟著換」的定律。

The renormalization group is not a computational trick; it is the law
for how the parameters change along when you change the ruler.

在尺度 $\mu$ 量到的耦合 $g(\mu)$ 只在該尺度附近最有用；
離開太遠，大對數 $\ln(Q^2/\mu^2)$ 會破壞微擾展開。

A coupling $g(\mu)$ measured at the scale $\mu$ is most useful only near
that scale; far away, large logarithms
$\ln(Q^2/\mu^2)$ spoil perturbation theory, and the RG resums them.

### 模型 2：發散是短距離無知的記帳 Divergences Bookkeep Short-Distance Ignorance

圈圖紫外發散表示低能理論不知道短距離物理；
重整化把這份無知濃縮進少數可測參數。

UV divergences record ignorance of short-distance physics;
renormalization compresses that ignorance into a few measured parameters.

若一個理論需要無窮多個獨立反項，它在該尺度便失去預測力，
但仍可作為有效場論在截斷以下使用。

A theory needing infinitely many independent counterterms loses
predictivity at that scale, yet remains a valid effective theory below
its cutoff.

### 模型 3：規範對稱是冗餘，不是普通對稱 Gauge Symmetry Is Redundancy

局域規範變換不產生新物理態；它表示同一物理組態有多種描述。

A local gauge transformation creates no new physical state; it says
one physical configuration admits many descriptions.

因此量子化必須固定規範、引入鬼場，
並用 Slavnov–Taylor 恆等式保證物理振幅與規範選擇無關。

Quantization therefore fixes a gauge, introduces ghosts, and uses
Slavnov–Taylor identities to keep physical amplitudes gauge-independent.

### 模型 4：非阿貝爾荷會自我作用 Non-Abelian Charge Self-Interacts

膠子本身帶色荷，所以膠子之間直接相互作用；
這是 QCD 與 QED 最根本的動力學差別。

Gluons carry colour, so gluons interact directly with each other;
this is the deepest dynamical difference between QCD and QED.

膠子圈的反屏蔽壓過夸克圈的屏蔽，耦合在高能變小，
即漸近自由；低能耦合變大，通向禁閉。

Gluon antiscreening beats quark screening, so the coupling shrinks
at high energy, which is asymptotic freedom; at low energy the coupling
grows large, leading toward confinement.

### 模型 5：對稱破缺與反常劃定邊界 Breaking and Anomalies Set the Boundaries

真空可以比拉氏量對稱性低：希格斯場真空期望值破缺電弱對稱，
卻不破壞拉氏量的規範不變性。

The vacuum can be less symmetric than the Lagrangian: the Higgs vev
breaks electroweak symmetry while the Lagrangian stays gauge invariant.

反常則相反：經典對稱在量子層面無法維持；
若被破壞的是規範對稱，理論不一致，必須靠費米子內容抵消。

Anomalies are the opposite: a classical symmetry fails quantumly;
if what is broken is a gauge symmetry, the theory is inconsistent and
the anomaly must be cancelled by the fermion content.

---

## 二、根本分歧 Fundamental Divergences

### 分歧 1：Wilson 圖像 vs 傳統減除 Wilsonian Flow vs Subtraction

Wilson 圖像逐步積分掉高動量模式，作用量在函數空間流動，
「可重整」只是流向低能時少數相關方向存活。

The Wilsonian picture integrates out high-momentum modes step by step;
the action flows in function space, and renormalizability is merely the
survival of a few relevant directions as the flow proceeds to low energy.

傳統微擾重整化用維度正則化與最小減除把極點吸收進參數，
計算高效，但容易讓人誤以為無窮大是物理問題本身。

Conventional perturbative renormalization uses dimensional regularization
and minimal subtraction to absorb the poles into the parameters; it is
computationally efficient, but easily leads one to mistake the infinities
for the physical problem itself.

兩者給出相同可觀測量；分歧在解釋：前者說每個尺度都有有效理論，
後者強調少數參數足以定義微擾級數。

Both give the same observables; they differ in interpretation —
an effective theory at every scale versus a few parameters defining
the perturbative series.

### 分歧 2：微擾 vs 非微擾 Perturbative vs Non-perturbative

微擾法在 $\alpha_s$ 小時精確到百分之一以下，
但對禁閉、質量間隙、$\eta'$ 質量等現象原則上無能為力。

Perturbation theory is accurate to better than one percent when
$\alpha_s$ is small, but in principle it can do nothing about phenomena
such as confinement, the mass gap, and the $\eta'$ mass.

格點 QCD、瞬子、對偶與泛函方法處理強耦合，
代價是數值誤差、解析控制較弱或適用範圍受限。

Lattice QCD, instantons, duality and functional methods handle
strong coupling, at the price of numerical errors, weaker analytic
control, or a restricted range of applicability.

實務上兩者互補：格點定 $\alpha_s$ 與夸克質量，
微擾法把這些輸入推進到對撞機尺度。

In practice they complement each other: the lattice fixes
$\alpha_s$ and quark masses; perturbation theory evolves them
to collider scales.

### 分歧 3：連續正則化 vs 格點正則化 Continuum vs Lattice Regularization

維度正則化保留規範與洛倫茲不變性，適合微擾計算，
但破壞手徵對稱的樸素處理，$\gamma_5$ 需額外方案。

Dimensional regularization preserves gauge and Lorentz invariance
and suits perturbative calculations, but it breaks the naive treatment
of chiral symmetry, and $\gamma_5$ requires an additional scheme.

格點截斷是物理的紫外截斷，可非微擾定義理論，
卻破壞連續旋轉與手徵對稱，並引入 $O(a)$ 離散誤差。

The lattice is a physical UV cutoff defining the theory
non-perturbatively, but breaks continuous rotation and chiral
symmetry, with $O(a)$ discretization errors.

選擇正則化就是選擇「先犧牲哪個對稱、之後如何恢復」。

Choosing a regulator means choosing which symmetry to sacrifice
first and how to restore it later.

---

## 三、深度理解 Deep Understanding：10 問

1. 用費曼參數計算一圈積分 $\int d^4k/(2\pi)^4[(k^2-m^2)((k+p)^2-m^2)]^{-1}$，
   分離 $1/\epsilon$ 極點與有限對數。
   Using Feynman parameters, evaluate the one-loop integral
   $\int d^4k/(2\pi)^4[(k^2-m^2)((k+p)^2-m^2)]^{-1}$, separating the
   $1/\epsilon$ pole from the finite logarithm.
2. 為何維度正則化保留規範不變性，而硬動量截斷不行？
   Why does dimensional regularization preserve gauge invariance
   while a hard momentum cutoff does not?
3. Callan–Symanzik 方程如何從「物理量不依賴任意尺度 $\mu$」導出？
   How does the Callan–Symanzik equation follow from independence
   of physics from the arbitrary scale $\mu$?
4. 由 $\beta(g)=-(g^3/16\pi^2)(11-2n_f/3)$ 解釋漸近自由與味數上限。
   From $\beta(g)=-(g^3/16\pi^2)(11-2n_f/3)$, explain asymptotic freedom
   and the upper bound on the number of flavours.
5. 為何 QCD 禁閉而 QED 不禁閉？哪些證據是證明、哪些是圖像？
   Why does QCD confine while QED does not, and what is proof
   versus picture?
6. 由協變導數對易子導出非阿貝爾場強 $F_{\mu\nu}^a$。
   Derive the non-Abelian field strength $F_{\mu\nu}^a$ from the
   commutator of covariant derivatives.
7. Slavnov–Taylor 恆等式如何保證重整化後規範不變性？
   How do Slavnov–Taylor identities protect gauge invariance
   after renormalization?
8. 為何電弱破缺用標量二重態而非三重態？數自由度並算 $\rho$ 參數。
   Why does electroweak breaking use a scalar doublet rather than a
   triplet? Count the degrees of freedom and compute the $\rho$ parameter.
9. 三角圖如何給出 $\partial_\mu j_5^\mu\propto\mathrm{Tr}\,F\tilde F$，
   為何規範反常必須抵消而全域反常可以存在？
   How does the triangle diagram give
   $\partial_\mu j_5^\mu\propto\mathrm{Tr}\,F\tilde F$, and why must
   gauge anomalies cancel while global anomalies may remain?
10. 瞬子如何破缺 $U(1)_A$ 並解釋 $\eta'$ 質量與強 CP 問題？
    How do instantons break $U(1)_A$, explain the $\eta'$ mass,
    and pose the strong CP problem?

---

## 四、Deep Dive 1：一圈重整化 One-Loop Renormalization

費曼參數把兩個傳播子合併成一個平方分母：

Feynman parameters merge two propagators into one squared denominator:

$$\frac{1}{AB}=\int_0^1 dx\,\frac{1}{[xA+(1-x)B]^2}$$

平移動量後積分只依賴 $\Delta=m^2-x(1-x)p^2$：

After shifting the loop momentum, only $\Delta=m^2-x(1-x)p^2$ remains:

$$I=\int_0^1 dx\int\frac{d^dk}{(2\pi)^d}\frac{1}{(k^2-\Delta)^2}
=\frac{i}{16\pi^2}\left[\frac{2}{\epsilon}-\gamma_E+\ln 4\pi
-\ln\frac{\Delta}{\mu^2}\right]+O(\epsilon)$$

其中 $d=4-\epsilon$；極點係數與外動量無關，
所以一個局域反項足以吸收它——這正是可重整性的微觀原因。

Here $d=4-\epsilon$; the pole coefficient is independent of external
momentum, so one local counterterm absorbs it — the microscopic
reason renormalizability works.

$\phi^4$ 理論一圈：波函數重整 $Z_\phi=1+O(\lambda^2)$，
耦合重整的極點來自三個通道的泡圖。

In $\phi^4$ theory at one loop, the wave-function renormalization is
$Z_\phi=1+O(\lambda^2)$, while the pole in the coupling renormalization
comes from the bubble diagrams in the three channels:

$$Z_\lambda=1+\frac{3\lambda}{16\pi^2}\frac{1}{\epsilon}+O(\lambda^2),
\qquad \beta(\lambda)=\frac{3\lambda^2}{16\pi^2}+O(\lambda^3)$$

注意原文常見的 $\lambda^2$ 寫法混淆了 $Z$ 與 $\beta$ 的階數：
$Z_\lambda-1$ 是 $O(\lambda)$，$\beta$ 才是 $O(\lambda^2)$。

Note that the $\lambda^2$ form commonly seen in the original text confuses
the orders of $Z$ and $\beta$: in fact
$Z_\lambda-1$ is $O(\lambda)$ and $\beta$ is $O(\lambda^2)$.

重整條件把參數釘在測量上，例如在類空點 $p^2=-\mu^2$ 定義耦合；
不同方案（MS、$\overline{\mathrm{MS}}$、on-shell）只差有限重定義。

Renormalization conditions pin the parameters to measurements, for
example by defining the coupling at the spacelike point $p^2=-\mu^2$;
different schemes (MS, $\overline{\mathrm{MS}}$, on-shell) differ only
by finite redefinitions, and observables agree order by order.

## 五、Deep Dive 2：重整化群與跑動耦合 RG and Running Couplings

裸量不依賴 $\mu$，重整量必須補償，得到 Callan–Symanzik 方程：

Bare quantities are $\mu$-independent, so renormalized ones must
compensate, giving the Callan–Symanzik equation:

$$\left[\mu\frac{\partial}{\partial\mu}
+\beta(g)\frac{\partial}{\partial g}
+n\gamma_\phi(g)\right]\Gamma^{(n)}=0$$

QED 的 $\beta(e)=e^3/(12\pi^2)>0$：電荷被真空極化屏蔽，
短距離看電荷變大，形式上出現 Landau 極點。

In QED, $\beta(e)=e^3/(12\pi^2)>0$: vacuum polarization screens
charge, which grows at short distance toward a formal Landau pole.

QCD 相反，膠子反屏蔽主導：

In QCD, gluon antiscreening dominates instead:

$$\beta(g)=-\frac{g^3}{16\pi^2}\left(11-\frac{2n_f}{3}\right)+O(g^5),
\qquad \alpha_s(\mu)=\frac{4\pi}{\beta_0\ln(\mu^2/\Lambda_{\mathrm{QCD}}^2)}$$

$n_f<33/2$ 時 $\beta<0$；現實 $n_f\le6$，故高能 $\alpha_s$ 小。
$\alpha_s(M_Z)\approx0.118$，$\alpha_s(1\,\mathrm{GeV})\sim0.5$，微擾法在低能失效。

For $n_f<33/2$, $\beta<0$; in reality $n_f\le6$, so $\alpha_s$ is small
at high energy: $\alpha_s(M_Z)\approx0.118$, while
$\alpha_s(1\,\mathrm{GeV})\sim0.5$, and perturbation theory breaks
down at low energy.

$\Lambda_{\mathrm{QCD}}\sim200$ MeV 是「維度嬗變」的產物：
無量綱耦合換來一個物理質量尺度，質子質量主要由此而來。

$\Lambda_{\mathrm{QCD}}\sim200$ MeV comes from dimensional
transmutation: a dimensionless coupling trades for a physical scale,
which sets most of the proton mass.

## 六、Deep Dive 3：非阿貝爾規範理論 Non-Abelian Gauge Theory

Yang–Mills 拉氏量與協變導數：

The Yang–Mills Lagrangian and covariant derivative:

$$\mathcal{L}=-\frac14 F_{\mu\nu}^aF^{\mu\nu a}
+\bar\psi(i\gamma^\mu D_\mu-m)\psi,\qquad
D_\mu=\partial_\mu-igA_\mu^aT^a$$

$$[D_\mu,D_\nu]=-igF_{\mu\nu}^aT^a,\qquad
F_{\mu\nu}^a=\partial_\mu A_\nu^a-\partial_\nu A_\mu^a
+gf^{abc}A_\mu^bA_\nu^c$$

最後一項使膠子有三膠子與四膠子自相互作用頂點，
QED 光子沒有對應項，因為光子不帶電。

The last term gives the gluons three-gluon and four-gluon
self-interaction vertices; the QED photon has no corresponding term,
because the photon carries no charge.

規範固定引入鬼場 $c^a,\bar c^a$；BRST 對稱把規範不變性
編碼成冪零變換，Slavnov–Taylor 恆等式是其 Ward 恆等式。

Gauge fixing introduces ghosts $c^a,\bar c^a$; BRST symmetry encodes
gauge invariance in a nilpotent transformation, and Slavnov–Taylor
identities are its Ward identities, constraining every counterterm.

't Hooft 1971 的關鍵結果：即使規範對稱自發破缺，
只要反項保持 BRST 結構，理論仍可重整且么正。

The key result of 't Hooft 1971: even with spontaneous breaking,
counterterms respecting BRST keep the theory renormalizable and unitary.

## 七、Deep Dive 4：QCD、禁閉與深度非彈性散射 QCD and Confinement

QCD 是 $SU(3)$ 色規範理論，八個膠子、六味夸克：

QCD is an $SU(3)$ colour gauge theory with eight gluons and six flavours:

$$\mathcal{L}_{\mathrm{QCD}}=\sum_f\bar q_f(i\gamma^\mu D_\mu-m_f)q_f
-\frac14 G_{\mu\nu}^aG^{\mu\nu a}$$

禁閉的經驗事實：從未觀測到自由色荷，強子都是色單態，
夸克–反夸克勢在中距離近似線性 $V(r)\approx\sigma r$，
弦張力 $\sigma\approx(440\,\mathrm{MeV})^2$。

The empirical facts of confinement: free colour charge has never been
observed, hadrons are all colour singlets, and the quark-antiquark
potential is approximately linear at intermediate distances,
$V(r)\approx\sigma r$, with string tension
$\sigma\approx(440\,\mathrm{MeV})^2$, until string breaking creates pairs.

誠實的界線：四維 Yang–Mills 質量間隙與禁閉尚無數學證明，
格點模擬與 Wilson 圈面積律提供強力數值證據。

The honest boundary: the four-dimensional Yang–Mills mass gap and
confinement still have no mathematical proof; lattice simulations and
the Wilson-loop area law provide strong numerical evidence.

深度非彈性散射中，結構函數 $F_2(x,Q^2)$ 的標度違反
直接量度夸克與膠子分布的 DGLAP 演化，是漸近自由的實驗指紋。

In deep inelastic scattering, scaling violations of $F_2(x,Q^2)$
directly measure the DGLAP evolution of the quark and gluon
distributions — an experimental
fingerprint of asymptotic freedom.

## 八、Deep Dive 5：希格斯機制與反常 Higgs Mechanism and Anomalies

複標量二重態的勢與真空期望值：

The complex doublet potential and its vacuum expectation value:

$$V=-\mu^2\Phi^\dagger\Phi+\lambda(\Phi^\dagger\Phi)^2,\qquad
\langle\Phi\rangle=\frac{1}{\sqrt2}\begin{pmatrix}0\\v\end{pmatrix},
\quad v\approx246\ \mathrm{GeV}$$

二重態有四個實自由度：三個被 $W^\pm,Z$ 吃掉成為縱向極化，
剩下一個物理希格斯玻色子 $m_H=\sqrt{2\lambda}\,v\approx125$ GeV。

The doublet has four real degrees of freedom: three are eaten by $W^\pm,Z$
as longitudinal modes, leaving one physical Higgs,
$m_H=\sqrt{2\lambda}\,v\approx125$ GeV.

$$m_W=\frac{gv}{2},\qquad m_Z=\frac{\sqrt{g^2+g'^2}\,v}{2},
\qquad \rho\equiv\frac{m_W^2}{m_Z^2\cos^2\theta_W}=1$$

$\rho=1$ 是二重態（custodial 對稱）的預言，與實驗吻合；
三重態一般給出 $\rho\ne1$，故被強烈限制。

$\rho=1$ is the doublet prediction from custodial symmetry and matches
experiment; triplets generically give $\rho\ne1$ and are tightly constrained.

費米子質量來自 Yukawa 耦合 $m_f=y_fv/\sqrt2$；
$y_t\sim1$ 而 $y_e\sim3\times10^{-6}$，味階層問題未解。

Fermion masses come from Yukawa couplings, $m_f=y_fv/\sqrt2$;
$y_t\sim1$ versus $y_e\sim3\times10^{-6}$ leaves the flavour hierarchy open.

軸向反常方程：

The axial anomaly equation:

$$\partial_\mu j_5^\mu=\frac{g^2}{16\pi^2}
\mathrm{Tr}\,F_{\mu\nu}\tilde F^{\mu\nu}
+2im\,\bar\psi\gamma_5\psi$$

它解釋 $\pi^0\to\gamma\gamma$ 衰變率，也使 $U(1)_A$ 不是真對稱，
瞬子與 $\theta$ 真空由此進入，$\eta'$ 因而重。

It explains the $\pi^0\to\gamma\gamma$ decay rate and makes $U(1)_A$
not a true symmetry; instantons and the $\theta$ vacuum thereby enter,
and the $\eta'$ is consequently heavy.

---

## 九、詳解 Solutions

### 詳解 1：費曼參數積分 Feynman Parameter Integral

合併分母、平移 $k\to k-xp$、用維度正則化積分，
得極點 $i/(8\pi^2\epsilon)$ 量級項加 $-\ln(\Delta/\mu^2)$ 有限部。

Merge the denominators, shift $k\to k-xp$, and integrate using
dimensional regularization, obtaining a pole term of order
$i/(8\pi^2\epsilon)$ plus the finite part $-\ln(\Delta/\mu^2)$,
as in Deep Dive 1.

極點與 $p$ 無關，故局域反項可吸收；有限對數才是物理跑動的來源。

The pole is $p$-independent so a local counterterm absorbs it;
the finite logarithm drives physical running.

### 詳解 2：維度正則化與規範不變性 Dimensional Regularization

維度正則化把積分解析延拓到 $d$ 維，規範變換代數不變，
Ward 恆等式逐圈保持；硬截斷破壞平移不變性，
圈動量平移產生表面項，光子獲得假質量項 $\propto\Lambda^2A_\mu A^\mu$。

Dimensional regularization analytically continues integrals to $d$
dimensions, the algebra of gauge transformations is unchanged, and the
Ward identities are preserved loop by loop; a hard cutoff breaks
translation invariance, the shift of loop momentum produces a surface
term, and the photon acquires a spurious mass term
$\propto\Lambda^2A_\mu A^\mu$ that must be tuned away.

### 詳解 3：Callan–Symanzik 方程

裸 Green 函數不依賴 $\mu$；寫成重整量乘 $Z$ 因子後對 $\mu$ 微分，
$\beta$ 來自耦合隨 $\mu$ 的補償，$\gamma_\phi$ 來自場的反常維度。

Bare Green functions are $\mu$-independent; expressing them through
renormalized ones and differentiating gives $\beta$ from coupling
compensation and $\gamma_\phi$ from anomalous field dimensions.

方程的內容是：改尺度等於改耦合加改場歸一化，物理不變。

Changing scale equals changing coupling plus field normalization;
physics is unchanged.

### 詳解 4：漸近自由 Asymptotic Freedom

$n_f<33/2$ 時括號為正、$\beta(g)<0$，耦合隨能量上升而減小，
短距離夸克近似自由，微擾 QCD 在對撞機成立。

For $n_f<33/2$ the bracket is positive and $\beta(g)<0$; the coupling
falls with energy, quarks look free at short distance, and perturbative
QCD works at colliders.

$11$ 來自膠子反屏蔽，$2n_f/3$ 來自夸克屏蔽。

The $11$ is gluon antiscreening; $2n_f/3$ is quark screening.

### 詳解 5：禁閉 vs 非禁閉 Confinement

QED 光子不帶電，電場線散開，勢為 Coulomb 型並被屏蔽；
QCD 膠子帶色，色通量管不散開，勢近似線性，拉斷時產生新夸克對，
永遠得不到孤立色荷。

The QED photon carries no charge, so electric field lines spread out,
the potential is of Coulomb type, and it is screened; QCD gluons carry
colour, the colour flux tube does not spread out, the potential is
approximately linear, and when it is pulled apart new quark pairs are
created, so an isolated colour charge can never be obtained.

這是圖像加格點證據，不是解析證明——質量間隙仍是千禧年問題。

This is picture plus lattice evidence, not an analytic proof;
the mass gap remains a Millennium problem.

### 詳解 6：非阿貝爾場強 Field Strength

計算 $[D_\mu,D_\nu]\psi$：二階導數對稱部分抵消，
剩 $\partial A$ 項與 $[A_\mu,A_\nu]$ 項；
用 $[T^b,T^c]=if^{bca}T^a$ 得 $gf^{abc}A_\mu^bA_\nu^c$。

In $[D_\mu,D_\nu]\psi$ symmetric second derivatives cancel,
leaving $\partial A$ terms and $[A_\mu,A_\nu]$; the algebra
$[T^b,T^c]=if^{bca}T^a$ gives $gf^{abc}A_\mu^bA_\nu^c$,
the self-interaction absent in QED.

### 詳解 7：Slavnov–Taylor 恆等式

BRST 變換冪零且是量子作用量的對稱；
其 Ward 恆等式限制反項只能是規範不變算符加 BRST 精確項，
故逐圈重整化不破壞規範結構，物理 S 矩陣與規範參數無關。

The BRST transformation is nilpotent and is a symmetry of the quantum
action; its Ward
identities force counterterms to be gauge-invariant operators plus
BRST-exact pieces, so renormalization preserves gauge structure
and the physical S-matrix is gauge-parameter independent.

### 詳解 8：二重態 vs 三重態 Doublet vs Triplet

二重態四個實分量：三個 Goldstone 被吃，一個希格斯留下，
且 custodial 對稱給 $\rho=1$。

The doublet's four real components give three eaten Goldstones,
one Higgs, and custodial symmetry with $\rho=1$.

三重態真空期望值一般破壞 custodial 對稱、給 $\rho\ne1$，
與精密電弱測量衝突，除非期望值被壓到幾 GeV 以下。

A triplet vacuum expectation value generically breaks custodial
symmetry and gives $\rho\ne1$, in conflict with precision electroweak
measurements, unless the expectation value is suppressed to below
a few GeV.

### 詳解 9：三角圖與反常 Triangle Diagram

軸向頂點三角圖線性發散，動量平移的表面項無法同時保住
向量與軸向 Ward 恆等式；選擇保向量（規範）恆等式，
軸向流便多出 $\mathrm{Tr}\,F\tilde F$ 項。

The triangle diagram with an axial vertex is linearly divergent; the
surface term from shifting the momentum cannot preserve both the vector
and axial Ward identities at once. Choosing to preserve the vector
(gauge) identity makes the axial current acquire the extra
$\mathrm{Tr}\,F\tilde F$ term in
$\partial_\mu j_5^\mu$.

規範反常破壞么正性必須抵消——
標準模型中每代夸克與輕子恰好抵消，這反過來要求三色。

Gauge anomalies break unitarity and must cancel — in the Standard Model
the quarks and leptons of each generation cancel exactly, which in
turn requires three colours.

全域反常只是對稱不存在，
反而給出可測預言如 $\pi^0$ 衰變。

Global anomalies merely remove a symmetry and give predictions
such as the $\pi^0$ decay rate.

### 詳解 10：瞬子與 $U(1)_A$ Instantons

瞬子是歐氏時空的有限作用量規範組態，拓撲荷 $Q=\pm1$，
透過 't Hooft 頂點破壞 $U(1)_A$、產生多費米子相互作用。

Instantons are finite-action Euclidean gauge configurations with
topological charge $Q=\pm1$; the 't Hooft vertex breaks $U(1)_A$
through multi-fermion interactions.

因此 $\eta'$ 不是 Goldstone 玻色子，
質量約 958 MeV；$\theta$ 參數同時帶來強 CP 問題，
中子電偶極矩限制 $|\theta|\lesssim10^{-10}$。

Therefore the $\eta'$ is not a Goldstone boson, with mass about
958 MeV; the $\theta$ parameter at the same time brings the strong CP
problem, and the neutron
electric dipole moment to $|\theta|\lesssim10^{-10}$.

---

## 十、圖解 Diagrams

```mermaid
mindmap
  root((QFT II))
    Renormalization 重整化
      Divergences 發散
      Counterterms 反項
      Schemes 方案
    RG 重整化群
      Beta function
      Running coupling
      Fixed points
    Gauge 規範理論
      Yang-Mills
      QCD
      Slavnov-Taylor
    Higgs 希格斯
      SSB 自發破缺
      Yukawa
    Anomalies 反常
      Triangle 三角圖
      Instantons 瞬子
```

```mermaid
graph TD
    A[UV cutoff Λ 紫外截斷] --> B[Integrate out modes 積分高模]
    B --> C[Effective action 有效作用量]
    C --> D[Beta function β 函數]
    D --> E[Running coupling 跑動耦合]
    E --> F[Observables 可觀測量]
    A -.->|Wilson 1971| C
```

```mermaid
graph LR
    A[Low μ 低能] --> B[Large αs 大耦合]
    B --> C[Confinement 禁閉]
    D[High μ 高能] --> E[Small αs 小耦合]
    E --> F[Asymptotic freedom 漸近自由]
    F --> G[Perturbative QCD 微擾計算]
```

```mermaid
graph TD
    A[SU2 x U1Y] --> B[Higgs vev 真空期望值]
    B --> C[U1 EM 電磁對稱]
    B --> D[W mass gv/2]
    B --> E[Z mass]
    B --> F[Photon massless 光子無質量]
    B --> G[Higgs 125 GeV]
```

```mermaid
graph TD
    A[Triangle diagram 三角圖] --> B[Leptons 輕子]
    A --> C[Quarks 夸克 x3 colours 三色]
    B --> D[Anomaly sum 反常總和]
    C --> D
    D --> E[Cancel 抵消為零]
    E --> F[Gauge invariance 規範不變]
```

---

## 十一、深度總結 Deep Insights

1. 重整化是尺度物理，不是掩蓋無窮大。
   Renormalization is scale physics, not hiding infinities.
2. 漸近自由使強相互作用在高能可計算，禁閉使低能只能看強子。
   Asymptotic freedom makes QCD calculable at high energy;
   confinement restricts low energy to hadrons.
3. 規範冗餘加 BRST 結構，是標準模型一致性的骨架。
   Gauge redundancy with BRST structure is the consistency
   backbone of the Standard Model.
4. 希格斯機制給質量而不破壞規範不變性，代價是味階層未解。
   The Higgs mechanism gives mass without breaking gauge invariance,
   at the price of an unexplained flavour hierarchy.
5. 反常是量子效應劃定的邊界：哪些費米子可以存在，由它決定。
   Anomalies are quantum boundaries deciding which fermions can exist.

## 自學建議 Study Guide

- 必讀 Essential: Peskin & Schroeder 1995, Ch. 10–19；
  Schwartz 2014, Ch. 22–30；Weinberg 1996, Vol. II。
- 進階 Advanced: Srednicki 2007 全書習題；
  Schwartz 2014 的格點與有效場論章節。
  The exercises throughout Srednicki 2007; the lattice and effective
  field theory chapters of Schwartz 2014.
- 練習 Practice: 推導 $\phi^4$ 兩圈 $\beta$ 函數；
  驗證標準模型一代費米子的反常抵消；
  用一圈跑動由 $\alpha_s(M_Z)$ 估 $\Lambda_{\mathrm{QCD}}$。
  Derive the two-loop $\beta$ function in $\phi^4$ theory; verify the
  anomaly cancellation for one generation of Standard Model fermions;
  estimate $\Lambda_{\mathrm{QCD}}$ from $\alpha_s(M_Z)$ using
  one-loop running.
- 工具 Tools: FORM 或 FeynCalc 做圈圖代數；
  格點 QCD 公開組態做強子譜入門。
  Use FORM or FeynCalc for loop-diagram algebra; use public lattice QCD
  configurations as an introduction to the hadron spectrum.

## References 參考文獻

> 學者年份索引 Scholar index: Yang & Mills (1954); Higgs (1964);
> Adler (1969); Bell & Jackiw (1969); 't Hooft (1971);
> Gross & Wilczek (1973); Politzer (1973); Wilson (1975)。
