# MSPY 6410 — AdS/CFT Correspondence（AdS/CFT 對應）

> MSc Physics Elective | HKUST MSPY 6410
> 規範–重力對偶、全息原理、糾纏熵、QCD 與凝聚態應用
> Bilingual 深度自學檔案 · 中英對照
> Gauge-gravity duality, holographic principle, entanglement entropy,
> applications to QCD and condensed matter
> Bilingual in-depth self-study file · Chinese-English parallel text

## 本課定位 Course Orientation

AdS/CFT 主張：反德西特時空中的量子引力，
等價於其邊界上低一維的共形場論。
AdS/CFT claims quantum gravity in anti-de Sitter space is equivalent
to a conformal field theory in one fewer dimension on its boundary.

Maldacena 1997 由 D3 膜的兩種描述提出對應；
Gubser & Klebanov & Polyakov 1998 與 Witten 1998 給出字典。
Maldacena 1997 proposed the correspondence from two descriptions
of D3-branes; Gubser & Klebanov & Polyakov 1998 and Witten 1998
supplied the dictionary.

它同時是三樣東西：量子引力的非微擾定義候選、
強耦合場論的計算工具、以及「時空由糾纏湧現」的實驗室。
It is three things at once: a candidate non-perturbative definition
of quantum gravity, a tool for strongly coupled field theory,
and a laboratory for spacetime emerging from entanglement.

Bekenstein 1973 與 Hawking 1975 的黑洞熵、
't Hooft 1993 與 Susskind 1995 的全息原理，是它的前史。
Black-hole entropy by Bekenstein 1973 and Hawking 1975, and the
holographic principle of 't Hooft 1993 and Susskind 1995, are its prehistory.

Ryu & Takayanagi 2006 的糾纏熵公式開啟現代階段：
幾何與量子信息被證明是同一件事的兩面。
The entanglement formula of Ryu & Takayanagi 2006 opened the modern
phase: geometry and quantum information are two faces of one fact.

## Key Concepts

| 中文術語 | English | 說明/Note |
|---|---|---|
| 全息原理 | holographic principle | Black-hole entropy scales with area, not volume; maximum information is set by the boundary. |
| 糾纏熵 | entanglement entropy | For a boundary subregion, it equals the area of a bulk minimal surface divided by 4G_N. |
| 共形場論 | conformal field theory | The boundary theory in one fewer dimension, dual to quantum gravity in anti-de Sitter space. |
| 反德西特時空 | anti-de Sitter space | The bulk spacetime whose boundary carries a conformal structure, not a metric. |
| 強弱對偶 | strong-weak duality | A strongly coupled boundary corresponds to classical gravity in the bulk. |
| 全息字典 | holographic dictionary | The bulk metric maps to the boundary stress tensor, and a gauge field maps to a conserved current. |
| 重整化群 | renormalization group | The bulk radial direction corresponds to boundary energy scale; moving into the bulk integrates out high-energy modes. |
| 全息超導 | holographic superconductor | A charged scalar condenses in a black-hole background, dual to a boundary superconducting order parameter. |

---

## 一、核心心智模型 Core Mental Models

### 模型 1：信息住在邊界 Information Lives on the Boundary

黑洞熵正比於面積而非體積，暗示區域的最大信息量由邊界決定。
Black-hole entropy scales with area, not volume, suggesting a region's
maximum information is set by its boundary:

$$S_{BH}=\frac{k_Bc^3A}{4G\hbar}=\frac{A}{4\ell_P^2}$$

AdS/CFT 把暗示變成等式：體內每個自由度都有邊界對應物，
不多不少。
AdS/CFT turns the hint into an equality: every bulk degree of freedom
has a boundary counterpart, no more, no fewer.

### 模型 2：強弱對偶是計算槓桿 Strong-Weak Duality Is a Lever

邊界理論強耦合時，體內是經典引力；邊界弱耦合時，
體內弦效應重要。困難的問題被翻譯成容易的問題。
When the boundary is strongly coupled, the bulk is classical gravity;
when the boundary is weakly coupled, bulk string effects matter.
Hard problems are translated into easy ones.

代價是字典非局域：體內一點對應邊界上一大片算符組合。
The price is a non-local dictionary: one bulk point corresponds
to a large combination of boundary operators.

### 模型 3：對稱群先行 Symmetry Groups First

$AdS_5$ 的等距群 $SO(4,2)$ 正是四維共形群；
對應的骨架是對稱群的同構，動力學隨後填上。
The isometry group $SO(4,2)$ of $AdS_5$ is exactly the 4D conformal
group; the skeleton of the correspondence is this isomorphism,
with dynamics filled in afterwards.

$\mathcal{N}=4$ 超 Yang–Mills 的超共形群 $PSU(2,2|4)$
與 $AdS_5\times S^5$ 的超等距群完全一致。
The superconformal group $PSU(2,2|4)$ of $\mathcal{N}=4$ SYM matches
the super-isometry group of $AdS_5\times S^5$ exactly.

### 模型 4：徑向方向是能標 The Radial Direction Is Energy Scale

體內徑向座標 $z$ 對應邊界重整化群尺度：
近邊界 $z\to0$ 是紫外，深處 $z$ 大是紅外。
The bulk radial coordinate $z$ corresponds to the boundary
renormalization-group scale: near the boundary, $z\to0$, is the
ultraviolet, and deep inside, where $z$ is large, is the infrared.

「走進體內」就是「積分掉高能模式」——Wilson 重整化群
獲得了幾何實現。
Moving into the bulk is integrating out high-energy modes:
the Wilsonian RG acquires a geometric realization.

### 模型 5：糾纏塑造幾何 Entanglement Shapes Geometry

邊界子區域的糾纏熵等於體內極小曲面面積；
改變糾纏就改變幾何連通性，如蟲洞的開閉。
Boundary subregion entanglement entropy equals a bulk minimal-surface
area; changing entanglement changes geometric connectivity,
as in a wormhole opening or closing.

Van Raamsdonk 2010 的論證：若邊界兩半糾纏歸零，
體內時空撕裂成兩塊——連通性即糾纏。
Van Raamsdonk 2010 argued that if entanglement between two boundary
halves vanishes, the bulk tears in two: connectivity is entanglement.

---

## 二、根本分歧 Fundamental Divergences

### 分歧 1：定義還是猜想 Definition or Conjecture

一種立場：AdS/CFT 是量子引力的定義，邊界 CFT 存在且完備，
體內引力由此定義，不需獨立證明。
One stance: AdS/CFT is the definition of quantum gravity; the boundary
CFT exists and is complete, bulk gravity is thereby defined through it,
and no independent proof is needed.

另一立場：它是猜想的等價，應在兩邊都可計算的區域逐項驗證——
BPS 譜、相關函數、可積性、局域化結果至今全部吻合。
The other stance: it is a conjectured equivalence to be tested
wherever both sides are computable — BPS spectra, correlators,
integrability and localization results all agree so far.

分歧影響方法論：前者允許由邊界「推導」體內新物理，
後者要求每個體內主張都有邊界證據。
The difference is methodological: the first licenses deriving new bulk
physics from the boundary; the second demands boundary evidence
for every bulk claim.

### 分歧 2：自上而下 vs 自下而上 Top-Down vs Bottom-Up

自上而下模型來自弦論緊化，字典精確但離現實系統遠：
$\mathcal{N}=4$ SYM 有超對稱、共形、伴隨表示物質。
Top-down models come from string compactification with an exact
dictionary but sit far from real systems: $\mathcal{N}=4$ SYM has
supersymmetry, conformality, and adjoint matter.

自下而上模型（硬牆、軟牆、全息超導）直接寫五維作用量
擬合 QCD 或凝聚態現象，參數靠擬合，一致性靠檢查。
Bottom-up models (hard wall, soft wall, holographic superconductors)
write a 5D action fitted to QCD or condensed-matter phenomena;
parameters are fitted and consistency is checked, not derived.

爭論焦點：自下而上結果中哪些是普適的（$\eta/s$ 量級），
哪些是模型假象（精確的 $T_c$ 係數）？
Which bottom-up results are universal (the order of $\eta/s$) and
which are model artefacts (exact $T_c$ coefficients)?

### 分歧 3：我們的宇宙不是 AdS Our Universe Is Not AdS

觀測宇宙是加速膨脹的近 de Sitter 時空，$\Lambda>0$；
AdS 的 $\Lambda<0$ 與類時邊界在現實中不存在。
The observed universe is accelerating, near de Sitter with
$\Lambda>0$; AdS has $\Lambda<0$ and a timelike boundary
that does not exist in reality.

dS/CFT 嘗試把對應推廣到 de Sitter，但邊界在類空無窮遠、
對偶理論可能非么正，至今無共識表述。
dS/CFT tries to extend the correspondence, but the boundary lies at
spacelike infinity and the dual may be non-unitary;
no consensus formulation exists.

因此 AdS/CFT 是量子引力的可控實驗室，
不是已完成的宇宙學理論——這條界線必須誠實標明。
AdS/CFT is thus a controlled laboratory for quantum gravity,
not a finished theory of cosmology, and that boundary must be stated.

---

## 三、深度理解 Deep Understanding：10 問

1. 由 Poincaré 度規導出共形邊界，解釋 $\Omega=z/L$ 的角色。
   Derive the conformal boundary from the Poincaré metric;
   explain $\Omega=z/L$.
2. 為何 AdS 不現實卻有用？類時邊界帶來甚麼邊界條件問題？
   Why is AdS unrealistic yet useful, and what boundary-condition
   issues does its timelike boundary raise?
3. $\mathcal{N}=4$ SYM 為何精確共形？證據鏈是甚麼？
   Why is $\mathcal{N}=4$ SYM exactly conformal, and what is the evidence?
4. 大 $N$ 極限如何壓制非平面圖？'t Hooft 耦合的角色？
   How does large $N$ suppress non-planar diagrams?
   What is the 't Hooft coupling's role?
5. 為何強耦合邊界對應經典體內引力？
   Why does a strongly coupled boundary correspond to classical bulk gravity?
6. Wilson 圈的全息計算如何給出禁閉面積律？
   How does the holographic Wilson loop yield the confinement area law?
7. Ryu–Takayanagi 公式如何由黑洞熵推廣到任意子區域？
   How does the RT formula generalize black-hole entropy to subregions?
8. $\eta/s\ge1/4\pi$ 的推導與適用範圍是甚麼？
   How is $\eta/s\ge1/4\pi$ derived, and where does it apply?
9. 全息超導模型的 $T_c$ 如何計算？與 BCS 有何異同？
   How is $T_c$ computed in holographic superconductors,
   and how does it differ from BCS?
10. AdS/CMT 為何能描述奇異金屬？哪些預言是定性的？
    Why can AdS/CMT describe strange metals, and which predictions
    are only qualitative?

---

## 四、Deep Dive 1：AdS 幾何與邊界 AdS Geometry and Boundary

Poincaré 座標下 $AdS_{d+1}$ 度規：
The $AdS_{d+1}$ metric in Poincaré coordinates:

$$ds^2=\frac{L^2}{z^2}\left(dz^2+\eta_{\mu\nu}dx^\mu dx^\nu\right),
\qquad z\in(0,\infty)$$

$z\to0$ 時度規整體發散，但乘共形因子 $\Omega^2=z^2/L^2$ 後
得到有限的邊界度規 $\eta_{\mu\nu}$：邊界是共形結構而非度規本身。
As $z\to0$ the metric diverges overall, but rescaling by
$\Omega^2=z^2/L^2$ yields the finite boundary metric $\eta_{\mu\nu}$:
the boundary carries a conformal structure, not a metric.

曲率恆定為負：$R_{\mu\nu}=-(d/L^2)g_{\mu\nu}$，
宇宙常數 $\Lambda=-d(d-1)/(2L^2)$（$AdS_{d+1}$ 約定下）。
Curvature is constant and negative, $R_{\mu\nu}=-(d/L^2)g_{\mu\nu}$,
with $\Lambda=-d(d-1)/(2L^2)$ in $AdS_{d+1}$ conventions.

光線可在有限座標時間到達邊界再返回，
故 AdS 演化需要邊界條件——這正是對偶 CFT 提供的數據。
Light reaches the boundary and returns in finite coordinate time,
so AdS evolution needs boundary conditions — exactly the data
the dual CFT supplies.

全局座標覆蓋整個時空，邊界是 $\mathbb{R}\times S^{d-1}$；
BTZ 黑洞是三維情形，$T=r_+/(2\pi L^2)$、$S=\pi r_+/(2G_3)$。
Global coordinates cover the whole space with boundary
$\mathbb{R}\times S^{d-1}$; the BTZ black hole is the 3D case with
$T=r_+/(2\pi L^2)$ and $S=\pi r_+/(2G_3)$.

## 五、Deep Dive 2：$\mathcal{N}=4$ SYM 與大 $N$ N=4 SYM and Large N

理論內容：$SU(N)$ 規範場、四個 Weyl 費米子、六個實標量，
全部在伴隨表示，R 對稱 $SO(6)\cong SU(4)$。
Content: an $SU(N)$ gauge field, four Weyl fermions and six real
scalars, all adjoint, with $SO(6)\cong SU(4)$ R-symmetry:

$$S=\int d^4x\,\mathrm{Tr}\left[-\frac12F_{\mu\nu}F^{\mu\nu}
+\bar\psi i\gamma^\mu D_\mu\psi
-\sum_i|D_\mu\phi_i|^2-V(\phi)\right]$$

超對稱非重整定理保證 $\beta(g)=0$ 至所有階：
耦合是精確邊際的，理論活在共形流形上。
Supersymmetric non-renormalization gives $\beta(g)=0$ to all orders:
the coupling is exactly marginal and the theory lives on a conformal manifold.

大 $N$ 極限固定 't Hooft 耦合 $\lambda=g_{YM}^2N$：
平面圖 $\sim N^2$ 主導，非平面圖被 $1/N^2$ 壓制，
圖的拓撲展開正是弦世界面的虧格展開。
At large $N$ with $\lambda=g_{YM}^2N$ fixed, planar diagrams
$\sim N^2$ dominate and non-planar ones are $1/N^2$ suppressed;
the topological expansion of diagrams is the string genus expansion.

字典參數對應：
The parameter dictionary:

$$\lambda=4\pi g_sN=\frac{L^4}{\alpha'^2},\qquad
g_{YM}^2=4\pi g_s,\qquad \frac{L^4}{\ell_P^4}\sim N^2$$

$N\to\infty$ 使體內引力經典（$G_N\to0$），
$\lambda\to\infty$ 使弦長相對 $L$ 可忽略（超引力近似）。
兩個極限缺一不可。
$N\to\infty$ makes bulk gravity classical ($G_N\to0$);
$\lambda\to\infty$ makes the string length negligible relative to $L$
(the supergravity approximation). Both limits are indispensable;
neither one alone is sufficient.

## 六、Deep Dive 3：全息字典 Holographic Dictionary

GKPW 處方：邊界生成泛函等於體內配分函數，
邊界值 $\phi_0$ 是算符 $\mathcal{O}$ 的源。
The GKPW prescription: the boundary generating functional equals the
bulk partition function, with boundary value $\phi_0$ sourcing
the operator $\mathcal{O}$:

$$Z_{\mathrm{CFT}}[\phi_0]=\left\langle
\exp\int d^dx\,\phi_0\mathcal{O}\right\rangle
=Z_{\mathrm{AdS}}[\phi\to\phi_0\ \text{at}\ z\to0]$$

體內標量質量與邊界算符維度由
The bulk scalar mass and the boundary operator dimension are
related by

$$m^2L^2=\Delta(\Delta-d)$$

聯繫；$m^2$ 可略負（Breitenlohner–Freedman 界限
$m^2L^2\ge-d^2/4$）而不失穩，這是 AdS 特有的穩定機制。
They are connected by this relation; $m^2$ may be slightly negative
(subject to the Breitenlohner–Freedman bound $m^2L^2\ge-d^2/4$)
without becoming unstable, which is a stability mechanism specific
to AdS.

對應表：體內度規 $\leftrightarrow$ 邊界應力張量 $T_{\mu\nu}$；
規範場 $\leftrightarrow$ 守恆流 $J_\mu$；黑洞 $\leftrightarrow$ 熱態；
Wilson 圈 $\leftrightarrow$ 以圈為邊界的極小曲面。
Dictionary: bulk metric $\leftrightarrow$ stress tensor $T_{\mu\nu}$;
gauge field $\leftrightarrow$ conserved current $J_\mu$;
black hole $\leftrightarrow$ thermal state;
Wilson loop $\leftrightarrow$ minimal surface ending on the loop.

HKLL 重構把體內局域算符寫成邊界算符的非局域積分，
積分核由體內–邊界傳播子給出；子區域對偶進一步說
邊界子區域只重構對應的糾纏楔。
HKLL reconstruction writes a bulk local operator as a non-local
boundary integral with a bulk-boundary propagator kernel;
subregion duality restricts a boundary subregion to its entanglement wedge.

## 七、Deep Dive 4：糾纏、輸運與 QCD Entanglement, Transport, QCD

Ryu–Takayanagi 公式：
The Ryu–Takayanagi formula:

$$S_A=\frac{\mathrm{Area}(\gamma_A)}{4G_N^{(d+1)}}$$

$\gamma_A$ 是錨定在 $\partial A$ 的極小（協變情形極值）曲面；
Faulkner & Lewkowycz & Maldacena 2013 用複製技巧證明其量子修正版。
黑洞熵是 $A$ 為全邊界的特例。
$\gamma_A$ is the minimal (in the covariant case, extremal) surface
anchored on $\partial A$; Faulkner & Lewkowycz & Maldacena 2013 used
the replica trick to prove its quantum-corrected version. Black-hole
entropy is the special case in which $A$ is the entire boundary.

剪切黏度由黑洞吸收截面給出，Kovtun & Son & Starinets 2005 得
Shear viscosity follows from black-hole absorption;
Kovtun & Son & Starinets 2005 obtained

$$\frac{\eta}{s}=\frac{1}{4\pi}\approx0.08$$

夸克–膠子電漿實驗值約 $0.1$–$0.2$，量級吻合；
高階曲率修正可略低於此值，故它不是無條件普適界。
The quark-gluon plasma value $\approx0.1$–$0.2$ agrees in order of
magnitude; higher-curvature corrections can go slightly below,
so it is not an unconditional universal bound.

全息 QCD 自下而上模型：硬牆在 $z=z_0$ 截斷給離散譜，
軟牆用脹子背景 $e^{-cz^2}$ 給線性 Regge 軌跡 $m_n^2\propto n$。
這些是擬合成功的唯象模型，
不是 QCD 的推導——區別必須保留。
Bottom-up holographic QCD models: a hard wall truncated at $z=z_0$
gives a discrete spectrum; a soft wall using a dilaton background
$e^{-cz^2}$ gives linear Regge trajectories $m_n^2\propto n$. These
are phenomenological models that fit successfully, not derivations
of QCD — the distinction must be preserved.

Wilson 圈 $\langle W(C)\rangle\sim\exp(-S_{NG}^{\min})$：
禁閉幾何中極小曲面面積正比於夸克間距，得 $V(r)\sim\sigma r$；
共形情形得 Coulomb 型 $V(r)\sim-\sqrt{\lambda}/r$。
For the Wilson loop $\langle W(C)\rangle\sim\exp(-S_{NG}^{\min})$:
confining geometries give area proportional to separation,
$V(r)\sim\sigma r$, while the conformal case gives
$V(r)\sim-\sqrt{\lambda}/r$.

## 八、Deep Dive 5：AdS/CMT 與全息超導 AdS/CMT and Superconductors

全息超導最小模型：五維 Einstein–Maxwell–標量作用量，
帶電標量在黑洞背景中凝聚，對偶於邊界超導序參量。
The minimal holographic superconductor: 5D Einstein–Maxwell-scalar
action where a charged scalar condenses in a black-hole background,
dual to a boundary superconducting order parameter:

$$S=\int d^5x\sqrt{-g}\left[\frac{R-2\Lambda}{2\kappa^2}
-\frac14F_{\mu\nu}F^{\mu\nu}-|D\Psi|^2-m^2|\Psi|^2\right]$$

Hartnoll & Herzog & Horowitz 2008 的結果：臨界溫度
$T_c\approx0.058\sqrt{\rho}$（以電荷密度 $\rho$ 為單位，
探針極限、$\Delta=2$ 算符），相變為二階、平均場指數。
係數依模型而變，不是普適預言；
普適的是機制：強耦合凝聚不需準粒子配對圖像。
The result of Hartnoll & Herzog & Horowitz 2008: the critical
temperature is $T_c\approx0.058\sqrt{\rho}$ (in units of the charge
density $\rho$, in the probe limit, for a $\Delta=2$ operator), and
the phase transition is second order with mean-field exponents. The
coefficient varies with the model and is not a universal prediction;
what is universal is the mechanism: strong-coupling condensation
does not require a quasiparticle-pairing picture.

奇異金屬的線性電阻 $\rho(T)\sim T$、Planckian 耗散
$\tau^{-1}\sim k_BT/\hbar$ 在全息模型中自然出現，
因為黑洞視界提供無準粒子的耗散通道。
Linear resistivity $\rho(T)\sim T$ and Planckian dissipation
$\tau^{-1}\sim k_BT/\hbar$ arise naturally in holographic models
because the horizon provides dissipation without quasiparticles.

誠實界線：AdS/CMT 給出定性機制與普適量級，
尚未給出任何真實材料的定量第一原理預言。
Honest boundary: AdS/CMT gives qualitative mechanisms and universal
orders of magnitude, not yet quantitative first-principles predictions
for any real material.

---

## 九、詳解 Solutions

### 詳解 1：共形邊界 Conformal Boundary

Poincaré 度規在 $z\to0$ 以 $L^2/z^2$ 發散；
定義共形緊化度規 $\tilde g=\Omega^2g$、$\Omega=z/L$，
則 $\tilde g=dz^2+\eta_{\mu\nu}dx^\mu dx^\nu$ 在 $z=0$ 有限，
邊界繼承共形類 $[\eta_{\mu\nu}]$。
The Poincaré metric diverges as $L^2/z^2$ at $z\to0$; with
$\tilde g=\Omega^2g$, $\Omega=z/L$, one gets
$\tilde g=dz^2+\eta_{\mu\nu}dx^\mu dx^\nu$, finite at $z=0$,
and the boundary inherits the conformal class $[\eta_{\mu\nu}]$.
邊界理論只需共形結構，因為 CFT 本來就不依賴度規尺度。
The boundary theory needs only the conformal structure,
since a CFT is insensitive to metric scale.

### 詳解 2：AdS 的用途 Usefulness of AdS

AdS 有類時邊界與精確對稱群，黑洞解與熱力學可控，
是研究量子引力的實驗室；現實宇宙 $\Lambda>0$，
故結果不能直接搬到宇宙學。
AdS has a timelike boundary, exact symmetry, and controlled black-hole
thermodynamics — a laboratory for quantum gravity; the real universe
has $\Lambda>0$, so results do not transfer directly to cosmology.
類時邊界使信息可進出，演化需邊界條件，
對偶 CFT 正好提供這組條件，問題變成特點。
The timelike boundary lets information enter and leave, requiring
boundary conditions that the dual CFT supplies: the problem becomes the feature.

### 詳解 3：精確共形 Exact Conformality

$\mathcal{N}=4$ SYM 的物質內容使一圈 $\beta$ 函數抵消，
超對稱非重整定理把抵消推廣到所有階；
耦合精確邊際，理論是共形流形上的一族 CFT。
The matter content cancels the one-loop beta function and
supersymmetric non-renormalization extends the cancellation to all
orders; the coupling is exactly marginal, giving a conformal manifold.
證據包括 BPS 譜受保護、可積性與局域化精確結果
與體內計算吻合。
Evidence includes protected BPS spectra, integrability, and exact
localization results matching bulk computations.

### 詳解 4：大 $N$ 極限 Large N

雙線記號下每個圖按虧格計數：平面圖 $\sim N^2$，
虧格 $h$ 圖被 $N^{-2h}$ 壓制；固定 $\lambda=g_{YM}^2N$
使平面圖求和有限且非平凡。
In double-line notation diagrams count by genus: planar $\sim N^2$,
genus $h$ suppressed by $N^{-2h}$; fixing $\lambda=g_{YM}^2N$
keeps the planar sum finite and non-trivial.
虧格展開與弦微擾展開逐項對應，是對偶最早的結構證據。
The genus expansion matching string perturbation theory was the
earliest structural evidence for the duality.

### 詳解 5：強弱映射 Strong-Weak Map

$\lambda=L^4/\alpha'^2$：邊界強耦合 $\lambda\gg1$ 意味
$L\gg\ell_s$，體內曲率半徑遠大於弦長，超引力（經典引力）可靠；
$N\gg1$ 再壓制量子引力漲落。
$\lambda=L^4/\alpha'^2$: strong boundary coupling $\lambda\gg1$ means
$L\gg\ell_s$, so bulk curvature is gentle on string scales and
supergravity applies; $N\gg1$ further suppresses quantum gravity fluctuations.
反之邊界弱耦合對應體內強弦效應，兩邊總有一邊可算——
但中間區域兩邊都難，靠可積性等特殊工具。
Conversely, weak boundary coupling corresponds to strong string
effects in the bulk; one of the two sides is always calculable —
but in the intermediate region both sides are difficult, and one
must rely on special tools such as integrability.

### 詳解 6：Wilson 圈面積律 Wilson Loop

$\langle W(C)\rangle\sim\exp(-A_{\min}/2\pi\alpha')$，
$A_{\min}$ 是以 $C$ 為邊界的極小曲面面積。
$\langle W(C)\rangle\sim\exp(-A_{\min}/2\pi\alpha')$ with
$A_{\min}$ the minimal area ending on $C$.
矩形圈（寬 $r$、長 $\mathcal{T}$）給 $V(r)=A_{\min}/(2\pi\alpha'\mathcal{T})$；
禁閉幾何中曲面貼著紅外牆，$A_{\min}\propto r\mathcal{T}$，
得線性勢 $V\sim\sigma r$，即面積律。
For a rectangular loop (of width $r$ and length $\mathcal{T}$),
$V(r)=A_{\min}/(2\pi\alpha'\mathcal{T})$; in confining geometries
the surface hugs the infrared wall,
$A_{\min}\propto r\mathcal{T}$, giving $V\sim\sigma r$ — the area law.

### 詳解 7：RT 公式 RT Formula

黑洞熵是全系統熱熵；RT 把它推廣到子區域糾纏熵：
極小曲面面積除以 $4G_N$。
Black-hole entropy is thermal entropy of the whole system;
RT generalizes it to subregion entanglement: minimal area over $4G_N$.
純態中 $S_A=S_{\bar A}$ 對應同一曲面；混合態與協變情形
用極值曲面（HRT 處方）。
In a pure state, $S_A=S_{\bar A}$ corresponds to one and the same
surface; for mixed states and in covariant settings, extremal
surfaces are used (the HRT prescription).
它把糾纏的強次可加性等量子信息不等式變成幾何事實。
Quantum-information inequalities such as strong subadditivity
become geometric facts.

### 詳解 8：KSS 界限 KSS Bound

剪切黏度由 Kubo 公式給出，體內對偶是引力子吸收截面，
低頻極限等於視界面積；熵密度同樣正比於面積，
比值 $\eta/s=1/4\pi$ 與細節無關。
Shear viscosity via the Kubo formula dualizes to graviton absorption,
whose low-frequency limit is the horizon area; entropy density is
also area-proportional, so $\eta/s=1/4\pi$ independent of details.
適用範圍：兩導數 Einstein 引力對偶的大 $N$ 強耦合理論；
高階曲率修正可略低，故稱「界限」須附條件。
Scope: large-$N$ strong-coupling theories with two-derivative Einstein
duals; higher-curvature corrections can go slightly below,
so calling it a bound requires conditions.

### 詳解 9：全息超導臨界溫度 Critical Temperature

在帶電黑洞背景中解標量線性方程，
尋找正規化模在 $T_c$ 出現的條件（凝聚起點）；
探針極限、$\Delta=2$ 時 $T_c\approx0.058\sqrt{\rho}$。
Solve the linearized scalar equation in a charged black-hole
background and find where a normalizable mode appears;
in the probe limit with $\Delta=2$, $T_c\approx0.058\sqrt{\rho}$.
與 BCS 不同：無費米面、無弱耦合配對，
序參量凝聚是強耦合集體現象，$2\Delta/T_c$ 比值偏大。
係數依模型選擇而變。
Unlike BCS: there is no Fermi surface and no weak-coupling pairing;
order-parameter condensation is a strong-coupling collective
phenomenon, and the $2\Delta/T_c$ ratio is comparatively large.
The coefficient varies with the choice of model.

### 詳解 10：AdS/CMT 的價值 Value of AdS/CMT

強關聯電子系統無準粒子，微擾工具失效；
全息模型以黑洞視界提供耗散與標度行為，
自然給出線性電阻、Planckian 耗散與非費米液體譜。
這些是機制層面的定性成功；
材料專屬的定量預言仍超出目前能力，必須如此標明。
Strongly correlated electron systems have no quasiparticles, and
perturbative tools fail; holographic models use the black-hole
horizon to provide dissipation and scaling behaviour, naturally
giving linear resistivity, Planckian dissipation, and
non-Fermi-liquid spectra. These are qualitative successes at the
level of mechanism; material-specific quantitative predictions still
lie beyond current capability, and this must be stated as such.

---

## 十、圖解 Diagrams

```mermaid
mindmap
  root((AdS CFT))
    Bulk 體內
      AdS geometry 幾何
      Black holes 黑洞
      Strings 弦
    Boundary 邊界
      N=4 SYM
      Conformal symmetry 共形對稱
      Large N 大N
    Dictionary 字典
      GKPW prescription
      Operator map 算符對應
      RT formula 糾纏公式
    Applications 應用
      QGP 電漿
      Superconductors 超導
      Strange metals 奇異金屬
```

```mermaid
graph TD
    A[AdS bulk 體內] --> B[Black hole 黑洞]
    B --> C[Temperature 溫度]
    B --> D[Entropy S = A/4G 熵]
    A --> E[Boundary CFT 邊界]
    E --> F[Thermal state 熱態]
    C --> F
    D --> F
    E -.->|holography 全息| A
```

```mermaid
graph LR
    A[Bulk field 體內場] --> B[Boundary operator 邊界算符]
    A -->|mass 質量| C[Dimension Delta 維度]
    A -->|spin 自旋| D[Spin 自旋]
    B --> E[Correlators 相關函數]
    E --> F[Two-point 兩點]
    E --> G[Three-point 三點]
    F --> H[Power law 冪律]
```

```mermaid
graph TD
    A[Subregion A 子區域] --> B[Entanglement entropy 糾纏熵]
    B --> C[Minimal surface 極小曲面]
    C --> D[Area over 4G 面積]
    D --> B
    B --> E[Geometry from entanglement 糾纏生幾何]
    E --> F[Connectivity 連通性]
```

```mermaid
graph TD
    A[Strong coupling boundary 強耦合邊界] --> B[Classical gravity 經典引力]
    B --> C[eta over s = 1/4pi]
    B --> D[Wilson loop area law 面積律]
    B --> E[Superconductor Tc 超導]
    C --> F[QGP comparison 電漿比較]
    D --> G[Confinement picture 禁閉圖像]
```

---

## 十一、深度總結 Deep Insights

1. 全息原理在 AdS/CFT 中從熵的暗示變成精確對應。
   The holographic principle becomes an exact correspondence in AdS/CFT.
2. 強弱對偶使強耦合問題可算，代價是非局域字典。
   Strong-weak duality makes strong coupling calculable
   at the price of a non-local dictionary.
3. 徑向方向即重整化群尺度，幾何是 Wilson 流的實現。
   The radial direction is RG scale; geometry realizes Wilsonian flow.
4. 糾纏熵等於面積，時空連通性由糾纏維持。
   Entanglement entropy is area; spacetime connectivity is entanglement.
5. 應用給出機制與量級，不是現實系統的第一原理推導。
   Applications give mechanisms and magnitudes,
   not first-principles derivations of real systems.

## 自學建議 Study Guide

- 必讀 Essential: Maldacena 1997 原論文；
  Witten 1998；Ammon & Erdmenger 2015 教科書。
  Essential reading: the original Maldacena 1997 paper;
  Witten 1998; the Ammon & Erdmenger 2015 textbook.
- 進階 Advanced: Hartnoll & Lucas & Sachdev 2018（AdS/CMT）；
  Rangamani & Takayanagi 2017（全息糾纏）。
  Advanced reading: Hartnoll & Lucas & Sachdev 2018 (AdS/CMT);
  Rangamani & Takayanagi 2017 (holographic entanglement).
- 練習 Practice: 用 RT 公式算二維 CFT 區間糾纏熵；
  由 GKPW 算標量兩點函數；重現 $\eta/s$ 推導。
  Practice: use the RT formula to compute the entanglement entropy
  of an interval in a two-dimensional CFT; compute a scalar two-point
  function from GKPW; reproduce the derivation of $\eta/s$.
- 工具 Tools: Mathematica 做黑洞背景常微分方程；
  張量網絡做糾纏幾何的離散類比。
  Tools: use Mathematica for the ordinary differential equations of
  black-hole backgrounds; use tensor networks as a discrete analogue
  of entanglement geometry.

## References 參考文獻

> 學者年份索引 Scholar index: Bekenstein (1973); Hawking (1975);
> 't Hooft (1993); Susskind (1995); Maldacena (1997);
> Gubser & Klebanov & Polyakov (1998); Witten (1998);
> Kovtun & Son & Starinets (2005); Ryu & Takayanagi (2006);
> Hartnoll & Herzog & Horowitz (2008); Van Raamsdonk (2010)。
