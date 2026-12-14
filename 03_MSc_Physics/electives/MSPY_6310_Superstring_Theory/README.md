# MSPY 6310 — Superstring Theory（超弦理論）

> MSc Physics Elective | HKUST MSPY 6310
> Bosonic and superstring theory, worldsheet CFT, D-branes, dualities,
> compactifications, M-theory
> 玻色弦與超弦、世界面共形場論、D 膜、對偶、緊化與 M 理論
> Bilingual 深度自學檔案 · 中英對照

## 本課定位 Course Orientation

點粒子量子引力在微擾上不可重整：每個圈圖需要新的反項。

Perturbative quantum gravity with point particles is non-renormalizable:
every loop demands new counterterms.

弦論把基本物件換成一維延展的弦，相互作用在世界面上平滑展開，
紫外行為被弦長度 $\ell_s=\sqrt{\alpha'}$ 軟化。

String theory replaces points with one-dimensional strings;
interactions spread smoothly over the worldsheet and the string
length $\ell_s=\sqrt{\alpha'}$ softens the ultraviolet.

歷史座標：Veneziano 1968 的振幅開啟弦論；
Nambu 1970 與 Goto 1971 寫下弦作用量；
Schwarz & Scherk 1974 認出無質量自旋 2 態是引力子；
Green & Schwarz 1984 證明反常抵消，引發第一次超弦革命。

Historical coordinates: Veneziano's 1968 amplitude opened string theory;
Nambu 1970 and Goto 1971 wrote the string action;
Schwarz & Scherk 1974 identified the massless spin-2 state as the graviton;
Green & Schwarz 1984 proved anomaly cancellation, sparking the first
superstring revolution.

Polchinski 1995 提出 D 膜，Witten 1995 提出 M 理論統一圖像，
Maldacena 1997 的 AdS/CFT 則是下一課主題。

Polchinski 1995 introduced D-branes, Witten 1995 proposed the
M-theory unification, and Maldacena 1997 gave AdS/CFT,
the subject of the next course.

---

## 一、核心心智模型 Core Mental Models

### 模型 1：粒子是弦的振動模式 Particles Are String Vibrations

一根弦只有張力 $T=1/(2\pi\alpha')$ 一個參數，
不同振動模式呈現為不同粒子：光子、膠子、引力子同源。

A string has only one parameter, its tension $T=1/(2\pi\alpha')$;
its different vibrational modes appear as different particles:
the photon, gluon and graviton share a common origin.

閉弦無質量譜必然含自旋 2 對稱張量——引力不是外加的，
而是一致性的副產品。

The closed-string massless spectrum necessarily contains a spin-2
symmetric tensor: gravity is not added, it is a by-product of consistency.

### 模型 2：世界面是二維共形場論 The Worldsheet Is a 2D CFT

弦掃過的二維曲面承載場 $X^\mu(\tau,\sigma)$；
經典共形不變性在量子層面必須保持，否則理論不一致。

The string sweeps a 2D surface carrying fields $X^\mu(\tau,\sigma)$;
classical conformal invariance must survive quantization;
otherwise the theory is inconsistent.

共形反常由中心荷 $c$ 量度；物質加鬼場總 $c=0$
是臨界維度 $D=26$（玻色）與 $D=10$（超弦）的來源。

The conformal anomaly is measured by central charge $c$;
matter plus ghosts must give $c=0$, forcing $D=26$ (bosonic)
and $D=10$ (superstring).

### 模型 3：約束先於譜 Constraints Precede the Spectrum

Virasoro 約束 $L_n|\psi\rangle=0$ 剔除負範數態；
物理譜是約束的核，不是所有振子態的集合。

Virasoro constraints $L_n|\psi\rangle=0$ remove negative-norm states;
the physical spectrum is the kernel of the constraints,
not all oscillator states.

同樣邏輯貫穿 BRST 上同調：物理態是 BRST 閉合模去 BRST 精確。

The same logic runs through BRST cohomology: physical states are
BRST-closed modulo BRST-exact.

### 模型 4：超對稱修復真空 Supersymmetry Repairs the Vacuum

玻色弦基態是快子 $M^2=-1/\alpha'$，表示真空不穩定；
世界面超對稱加 GSO 投影移除快子並給出時空超對稱。

The bosonic ground state is a tachyon, $M^2=-1/\alpha'$, signalling
an unstable vacuum; worldsheet supersymmetry plus the GSO projection
removes it and yields spacetime supersymmetry.

Gliozzi & Scherk & Olive 1977 的投影不是任意刪態，
而是模不變性與時空費米子存在共同要求的。

The projection of Gliozzi & Scherk & Olive 1977 is not arbitrary
state deletion; modular invariance and spacetime fermions require it.

### 模型 5：對偶表示同一物理的不同座標 Dualities Are Coordinate Changes

T 對偶、S 對偶與 M 理論表明五種超弦理論不是五個理論，
而是同一理論在不同參數區域的微擾展開。

T-duality, S-duality and M-theory show the five superstring theories
are not five separate theories, but perturbative expansions of one
theory in different parameter regions.

「哪個是真理論」是錯誤問題；正確問題是「哪個展開在此區域收斂」。

"Which is the true theory" is the wrong question; the right one is
which expansion converges in this regime.

---

## 二、根本分歧 Fundamental Divergences

### 分歧 1：真空選擇與景觀 Vacuum Selection and the Landscape

緊化方式與通量選擇產生估計達 $10^{500}$ 個亞穩真空，
每個給出不同的低能物理，預測力受到質疑。

Compactifications and flux choices yield an estimated $10^{500}$
metastable vacua with different low-energy physics,
challenging predictivity.

Kachru & Kallosh & Linde & Trivedi 2003 的 KKLT 構造顯示
de Sitter 真空可以（有爭議地）穩定存在；
Swampland 綱領反過來主張多數看似一致的有效理論其實不一致。

The KKLT construction of Kachru & Kallosh & Linde & Trivedi 2003
shows that de Sitter vacua can exist stably (controversially);
the Swampland programme argues most seemingly consistent effective
theories are actually inconsistent with quantum gravity.

分歧核心：景觀是理論的預言、人擇選擇的舞台，
還是我們尚未找到選擇原理的證據？

At the core of the disagreement: is the landscape a prediction of
the theory, a stage for anthropic selection, or evidence that we
have not yet found a selection principle?

### 分歧 2：時空基本還是湧現 Fundamental or Emergent Spacetime

微擾弦論以背景時空為起點，背景無關的完整表述仍缺席；
AdS/CFT 與糾纏幾何暗示時空由量子糾纏湧現。

Perturbative string theory starts from a background spacetime;
a fully background-independent formulation is still missing,
while AdS/CFT and entanglement geometry suggest spacetime emerges
from quantum entanglement.

ER=EPR 猜想（Maldacena & Susskind 2013）把蟲洞與糾纏等同，
但從猜想到可計算的湧現機制仍有距離。

The ER=EPR conjecture of Maldacena & Susskind 2013 identifies
wormholes with entanglement, yet a calculable emergence mechanism
remains distant.

### 分歧 3：可檢驗性 Testability

弦尺度若接近普朗克尺度 $M_s\sim10^{18}$ GeV，
直接產生弦激發態超出任何對撞機。

If the string scale is near the Planck scale, $M_s\sim10^{18}$ GeV,
direct production
of string excitations is beyond any collider.

間接檢驗靠低能遺跡：超對稱伙伴、額外維度、軸子、
宇宙弦、原初引力波譜的修正——至今皆無確認信號。

Indirect tests rely on low-energy relics: superpartners, extra
dimensions, axions, cosmic strings, and corrections to the
primordial gravitational-wave spectrum —
none confirmed so far.

批評者認為缺乏可證偽預言；支持者指出黑洞熵微觀計數
與 AdS/CFT 是理論內部的非平凡一致性檢驗。

Critics cite missing falsifiable predictions; supporters point to
black-hole entropy counting and AdS/CFT as non-trivial internal
consistency checks.

兩種標準——實驗與數學一致——尚未匯合。

The two standards, experimental and mathematical, have not yet met.

---

## 三、深度理解 Deep Understanding：10 問

1. 由 Nambu–Goto 作用量導出 Polyakov 作用量，說明輔助度規的方程。
   Derive the Polyakov action from the Nambu–Goto action, and
   explain the equation for the auxiliary metric.
2. 用中心荷論證玻色弦 $D=26$、超弦 $D=10$。
   Argue $D=26$ and $D=10$ from central-charge cancellation.
3. 快子為何表示真空不穩定而非超光速粒子？
   Why does the tachyon signal vacuum instability, not a superluminal particle?
4. 由 $T_{zz}$ 導出 Virasoro 生成元與物理態條件。
   Derive Virasoro generators from $T_{zz}$ and the physical-state conditions.
5. GSO 投影如何移除快子並產生時空超對稱？
   How does the GSO projection remove the tachyon and yield
   spacetime supersymmetry?
6. 光錐量子化導出閉弦質量公式與能級匹配。
   Derive the closed-string mass formula and level matching in light-cone gauge.
7. D 膜為何是動力學物件而非固定邊界條件？
   Why are D-branes dynamical objects, not fixed boundary conditions?
8. T 對偶如何交換動量與纏繞模式並聯繫 IIA/IIB？
   How does T-duality exchange momentum and winding and relate IIA/IIB?
9. Calabi–Yau 緊化如何保留四維 $\mathcal{N}=1$ 超對稱？
   How does Calabi–Yau compactification preserve four-dimensional
   $\mathcal{N}=1$ supersymmetry?
10. M 理論如何統一五種超弦理論？$R_{11}$ 的物理意義是甚麼？
    How does M-theory unify the five superstring theories, and what
    is the physical meaning of $R_{11}$?

---

## 四、Deep Dive 1：經典弦與 Polyakov 作用量 Classical String

Nambu–Goto 作用量正比於世界面面積：

The Nambu–Goto action is proportional to worldsheet area:

$$S_{NG}=-T\int d\tau d\sigma\sqrt{-\det h_{ab}},\qquad
h_{ab}=\partial_aX^\mu\partial_bX_\mu,\quad T=\frac{1}{2\pi\alpha'}$$

引入獨立世界面度規 $\gamma_{ab}$ 得 Polyakov 作用量：

Introducing an independent worldsheet metric $\gamma_{ab}$
gives the Polyakov action:

$$S_P=-\frac{T}{2}\int d\tau d\sigma\sqrt{-\gamma}\,
\gamma^{ab}\partial_aX^\mu\partial_bX_\mu$$

對 $\gamma_{ab}$ 變分給出 $\gamma_{ab}\propto h_{ab}$，
代回即得 Nambu–Goto；好處是作用量對 $X^\mu$ 為二次型。

Varying $\gamma_{ab}$ gives $\gamma_{ab}\propto h_{ab}$ and recovers
Nambu–Goto; the gain is an action quadratic in $X^\mu$.

共形規範 $\gamma_{ab}=\eta_{ab}$ 下運動方程是二維波動方程，
約束 $T_{ab}=0$ 保留為 Virasoro 條件。

In conformal gauge $\gamma_{ab}=\eta_{ab}$ the equation of motion is
the 2D wave equation, while $T_{ab}=0$ survives as Virasoro constraints.

開弦邊界條件分 Neumann（自由端）與 Dirichlet（端點固定在 D 膜）；
閉弦要求 $X^\mu(\tau,\sigma+2\pi)=X^\mu(\tau,\sigma)$。

Open-string boundary conditions divide into Neumann (free ends) and
Dirichlet (ends fixed on a D-brane); closed strings require
$X^\mu(\tau,\sigma+2\pi)=X^\mu(\tau,\sigma)$.

## 五、Deep Dive 2：量子化、臨界維度與譜 Quantization and Spectrum

振子代數與 Virasoro 生成元：

Oscillator algebra and Virasoro generators:

$$[\alpha_n^\mu,\alpha_m^\nu]=n\eta^{\mu\nu}\delta_{n+m,0},\qquad
L_n=\frac12\sum_m:\alpha_{n-m}\cdot\alpha_m:$$

$$[L_n,L_m]=(n-m)L_{n+m}+\frac{c}{12}n(n^2-1)\delta_{n+m,0}$$

玻色弦物質中心荷 $c=D$，重參數化鬼場 $c=-26$，
總和為零要求 $D=26$；超弦物質 $c=3D/2$、超鬼場 $c=-15$，
要求 $D=10$。這不是選擇，是共形反常抵消的算術。

Bosonic matter has central charge $c=D$ and reparametrization ghosts
have $c=-26$, so a vanishing total requires $D=26$; superstring
matter has $c=3D/2$ and superghosts have $c=-15$, requiring $D=10$. This is arithmetic of anomaly cancellation, not a choice.

閉玻色弦質量公式與能級匹配：

Closed bosonic mass formula and level matching:

$$M^2=\frac{4}{\alpha'}(N-1)=\frac{4}{\alpha'}(\tilde N-1),
\qquad N=\tilde N$$

$N=\tilde N=0$ 是快子；$N=\tilde N=1$ 給無質量張量，
分解為引力子 $g_{\mu\nu}$、反對稱場 $B_{\mu\nu}$ 與脹子 $\Phi$。

$N=\tilde N=0$ is the tachyon; $N=\tilde N=1$ gives the massless
tensor decomposing into graviton, $B_{\mu\nu}$, and dilaton $\Phi$.

開弦 $M^2=(N-1)/\alpha'$：$N=1$ 是無質量向量，
多根弦加 Chan–Paton 因子給出非阿貝爾規範玻色子。

Open strings obey $M^2=(N-1)/\alpha'$; $N=1$ is a massless vector,
and multiple strings together with Chan–Paton factors give
non-Abelian gauge bosons.

## 六、Deep Dive 3：超弦與 GSO 投影 Superstrings and GSO

RNS 形式在世界面加入費米子 $\psi^\mu$：

The RNS formalism adds worldsheet fermions $\psi^\mu$:

$$S=-\frac{1}{4\pi\alpha'}\int d^2\sigma\left[
\partial_aX^\mu\partial^aX_\mu
+i\bar\psi^\mu\rho^a\partial_a\psi_\mu\right]$$

Ramond 扇區 $\psi$ 週期邊界、整數模、有零模；
Neveu–Schwarz 扇區反週期、半整數模。

The Ramond sector has periodic $\psi$, integer modes and zero modes;
the Neveu–Schwarz sector is antiperiodic with half-integer modes.

GSO 投影保留 $(-1)^F=+1$ 的態：

The GSO projection keeps $(-1)^F=+1$ states:

$$P_{GSO}=\frac12\left(1+(-1)^F\right)$$

NS 基態（快子）被移除，NS 第一個激發態是無質量向量；
R 基態是時空旋量。左右兩邊組合給出五種理論：

The NS tachyon is removed, the first NS excitation is a massless
vector, and the R ground state is a spacetime spinor. Combining
left and right movers gives the five theories: Type I, IIA, IIB,
heterotic $E_8\times E_8$, heterotic $SO(32)$.

IIB 無質量譜：NS–NS 扇區給 $g_{\mu\nu},B_{\mu\nu},\Phi$；
R–R 扇區給 $C_{(0)},C_{(2)},C_{(4)}$；混合扇區給兩個引力微子。

The IIB massless spectrum: NS–NS gives $g_{\mu\nu},B_{\mu\nu},\Phi$;
R–R gives $C_{(0)},C_{(2)},C_{(4)}$; mixed sectors give two gravitini.

低能極限正是十維超引力——弦論與超引力在此互相驗證。

The low-energy limit is 10D supergravity, where string theory and
supergravity cross-check each other.

Green & Schwarz 1984 的反常抵消只允許 $SO(32)$ 與
$E_8\times E_8$ 規範群，這是弦論最著名的「選擇」結果。

Anomaly cancellation by Green & Schwarz 1984 allows only $SO(32)$
and $E_8\times E_8$ gauge groups — string theory's most famous
selection result.

## 七、Deep Dive 4：D 膜與 T 對偶 D-Branes and T-Duality

D$p$ 膜是開弦端點可停留的 $(p+1)$ 維超曲面；
Polchinski 1995 證明它帶 R–R 荷、張力有限、是動力學物件。

A D$p$-brane is a $(p+1)$-dimensional hypersurface where open strings
end; Polchinski 1995 showed it carries R–R charge, finite tension,
and is dynamical:

$$T_p=\frac{1}{(2\pi)^p g_s\,\alpha'^{(p+1)/2}}$$

單張 D 膜的世界體有 $U(1)$ 規範場與橫向位置標量；
$N$ 張重合 D 膜給 $U(N)$ 規範理論，非阿貝爾結構來自弦端點標籤。

One D-brane hosts a $U(1)$ gauge field and transverse scalars;
$N$ coincident branes give $U(N)$ gauge theory, the non-Abelian
structure coming from string endpoint labels.

圓上緊化時質量譜含動量與纏繞兩項：

Compactifying on a circle, the mass spectrum contains momentum
and winding terms:

$$M^2=\frac{n^2}{R^2}+\frac{w^2R^2}{\alpha'^2}
+\frac{2}{\alpha'}(N+\tilde N-2)$$

$R\leftrightarrow\alpha'/R$ 同時交換 $n\leftrightarrow w$，
譜不變：小半徑與大半徑是同一物理，IIA 與 IIB 互換。

Under $R\leftrightarrow\alpha'/R$ with $n\leftrightarrow w$ the
spectrum is invariant: small and large radius are the same physics,
and IIA exchanges with IIB.

幾何在弦尺度以下失去通常意義。

Geometry below the string scale loses its usual meaning.

D 膜計數還給出黑洞熵微觀推導：Strominger & Vafa 1996
數 D 膜束縛態，精確重現 Bekenstein–Hawking 面積律。

D-brane counting also derives black-hole entropy microscopically:
Strominger & Vafa 1996 counted bound states and reproduced the
Bekenstein–Hawking area law exactly.

## 八、Deep Dive 5：緊化、模穩定與 M 理論 Compactification and M-Theory

十維到四維：時空取 $M^4\times K^6$，$K^6$ 為 Calabi–Yau 流形，
$SU(3)$ 和樂群保留四維 $\mathcal{N}=1$ 超對稱。

From ten to four dimensions: $M^4\times K^6$ with Calabi–Yau $K^6$;
$SU(3)$ holonomy preserves 4D $\mathcal{N}=1$ supersymmetry.

模（moduli）是內部幾何的無質量變形：Kähler 模 $h^{1,1}$ 個、
複結構模 $h^{2,1}$ 個；未穩定模會給出未觀測的第五力。

Moduli are massless deformations of internal geometry,
$h^{1,1}$ Kähler moduli and $h^{2,1}$ complex-structure moduli;
unstabilized moduli
would mediate unobserved fifth forces.

通量給模勢能，KKLT 再加非微擾效應與反 D3 膜抬升真空能：

Fluxes generate a moduli potential; KKLT adds non-perturbative
effects and anti-D3 branes to uplift the vacuum energy:

$$W=\int_{K^6}\Omega\wedge G_3,\qquad
V\sim\frac{1}{\mathrm{Re}(T)^3}\left|\int\Omega\wedge G\right|^2$$

M 理論是十一維理論，低能極限為十一維超引力；
緊化在半徑 $R_{11}=g_s\ell_s$ 的圓上得 IIA，
緊化在線段 $S^1/\mathbb{Z}_2$ 上得雜化 $E_8\times E_8$。

M-theory is eleven-dimensional with 11D supergravity as its low-energy
limit; on a circle of radius $R_{11}=g_s\ell_s$ it gives IIA,
on the interval $S^1/\mathbb{Z}_2$ the heterotic $E_8\times E_8$ theory.

強耦合極限 $g_s\to\infty$ 使第十一維長大——
耦合常數原來是幾何尺寸，這是對偶圖像最深刻的一課。

At strong coupling $g_s\to\infty$ the eleventh dimension grows:
a coupling constant was secretly a geometric size, the deepest
lesson of the duality picture.

---

## 九、詳解 Solutions

### 詳解 1：Polyakov 作用量

對 $\gamma_{ab}$ 變分得應力張量為零條件

$\gamma_{ab}\propto\partial_aX\cdot\partial_bX=h_{ab}$，

代回 Polyakov 作用量，$\sqrt{-\gamma}\gamma^{ab}h_{ab}$
化為 $2\sqrt{-\det h}$，即 Nambu–Goto。

Varying $\gamma_{ab}$ sets the stress tensor to zero,
$\gamma_{ab}\propto\partial_aX\cdot\partial_bX=h_{ab}$;
substituting back into the Polyakov action turns
$\sqrt{-\gamma}\gamma^{ab}h_{ab}$ into $2\sqrt{-\det h}$,
recovering Nambu–Goto.

輔助度規不傳播自由度，只換取二次型作用量。

The auxiliary metric propagates nothing; it buys a quadratic action.

### 詳解 2：臨界維度 Critical Dimension

玻色弦：$D$ 個自由玻色子 $c=D$，$bc$ 鬼系統 $c=-26$，
共形反常抵消要求 $D=26$。

Bosonic: $D$ free bosons give $c=D$, the $bc$ ghosts $c=-26$,
so cancellation forces $D=26$.

超弦每維玻色加費米子 $c=3/2$，
超鬼系統 $c=-15$，故 $3D/2=15$、$D=10$。

Superstring: boson plus fermion per dimension gives $c=3/2$,
the superghost system has $c=-15$, so $3D/2=15$ and $D=10$.

非臨界弦可用 Liouville 場補中心荷，
但那是另一類理論。

Non-critical strings compensate with a Liouville field,
but that is a different class of theory.

### 詳解 3：快子 Tachyon

$M^2<0$ 表示勢能在該點曲率為負：場停在勢能極大值，
微擾會滾落，而非粒子超光速傳播。

$M^2<0$ means negative potential curvature: the field sits at a
maximum, and a perturbation will roll down; this does not mean a
particle propagates faster than light.

玻色弦真空因此不穩定；超弦 GSO 投影移除快子，
開弦快子凝聚則描述 D 膜衰變（Sen 猜想）。

The bosonic vacuum is unstable; GSO removes the tachyon in
superstrings, while open-string tachyon condensation describes
D-brane decay (Sen's conjectures).

### 詳解 4：Virasoro 約束 Virasoro Constraints

$T_{zz}=-(1/\alpha'):\partial X^\mu\partial X_\mu:$ 的 Laurent 模
即 $L_n$；共形規範固定的殘餘約束要求
$L_n|\psi\rangle=0\ (n>0)$ 與 $(L_0-a)|\psi\rangle=0$。

The Laurent modes of $T_{zz}=-(1/\alpha'):\partial X^\mu\partial X_\mu:$
are the $L_n$; the residual constraints after
conformal gauge fixing demand $L_n|\psi\rangle=0$ for $n>0$ and
$(L_0-a)|\psi\rangle=0$, with $a=1$ bosonic, $a=1/2$ NS, $a=0$ R.

這些約束剔除類時振子的負範數態，保證么正性。

They remove negative-norm timelike oscillator states, ensuring unitarity.

### 詳解 5：GSO 投影

NS 扇區基態 $(-1)^F=-1$ 被投影移除，快子消失；
第一激發態 $\psi_{-1/2}^\mu|0\rangle$ 保留，是無質量向量。

The NS ground state has $(-1)^F=-1$ and is projected out;
$\psi_{-1/2}^\mu|0\rangle$ survives as a massless vector.

R 扇區投影選定手徵性，左右組合決定 IIA（相反手徵）
或 IIB（相同手徵）；譜中玻色子與費米子配對，時空超對稱湧現。

The R-sector projection selects chirality, and the left–right
combination determines IIA (opposite chirality) or IIB (the same
chirality); bosons and fermions in the spectrum pair up, and
spacetime supersymmetry emerges.

### 詳解 6：質量公式 Mass Formula

光錐規範只剩橫向振子，$L_0$ 約束解出 $p^-$，
由 $M^2=-p^2$ 得閉弦 $M^2=(4/\alpha')(N-1)$（玻色）；
$\sigma$ 平移不變性要求 $N=\tilde N$，即能級匹配。

In light-cone gauge only transverse oscillators remain; the $L_0$
constraint solves for $p^-$, and $M^2=-p^2$ gives the closed-string
formula $M^2=(4/\alpha')(N-1)$ (bosonic), while
$\sigma$-translation invariance imposes level matching
$N=\tilde N$.

超弦截距改變：NS 扇區 $a=1/2$ 經 GSO 後基態無質量。

In superstrings the intercept changes: the NS sector has $a=1/2$,
and after the GSO projection the ground state is massless.

### 詳解 7：D 膜動力學 D-Brane Dynamics

D 膜位置是開弦無質量標量的期望值，會漲落、會相互作用；
它帶 R–R 荷並有有限張力 $T_p\propto1/g_s$，
是孤子型物件而非外加邊界。

D-brane positions are expectation values of open-string scalars;
they fluctuate and interact, carry R–R charge and tension
$T_p\propto1/g_s$ — solitonic objects, not imposed boundaries.

弱耦合時重、強耦合時輕，正是 S 對偶需要的行為。

Heavy at weak coupling and light at strong coupling is exactly
what S-duality needs.

### 詳解 8：T 對偶 T-Duality

質量公式中 $n^2/R^2$ 與 $w^2R^2/\alpha'^2$ 在
$R\leftrightarrow\alpha'/R$、$n\leftrightarrow w$ 下互換，
相互作用亦對應，故兩種半徑物理等價。

The momentum and winding terms in the mass formula exchange under
$R\leftrightarrow\alpha'/R$, $n\leftrightarrow w$, and interactions
match, so the two radii are physically equivalent.

一個方向 T 對偶翻轉一側 R 扇區手徵性，IIA 與 IIB 互換，
D$p$ 膜變 D$(p\pm1)$ 膜。

T-duality along one direction flips one R-sector chirality,
exchanging IIA and IIB and mapping D$p$ to D$(p\pm1)$ branes.

### 詳解 9：Calabi–Yau 緊化 Compactification

十維旋量在 $K^6$ 上分解；$SU(3)$ 和樂群使一個旋量協變常數，
四維留下 $\mathcal{N}=1$ 超對稱（四個超荷）。

The 10D spinor decomposes on $K^6$; $SU(3)$ holonomy admits one
covariantly constant spinor, leaving four-dimensional
$\mathcal{N}=1$ supersymmetry (four supercharges).

Euler 數 $\chi=2(h^{1,1}-h^{2,1})$ 決定淨手徵代數，
把拓撲直接連到粒子物理的可觀測量。

The Euler number $\chi=2(h^{1,1}-h^{2,1})$ fixes the net number of
chiral generations, tying topology to observable particle physics.

### 詳解 10：M 理論統一 M-Theory Unification

IIA 強耦合時 D0 膜束縛態譜呈現 Kaluza–Klein 塔，
間距 $1/(g_s\ell_s)$，暗示第十一維半徑 $R_{11}=g_s\ell_s$。

At strong IIA coupling, D0-brane bound states form a Kaluza–Klein
tower with spacing $1/(g_s\ell_s)$, revealing an eleventh dimension
of radius $R_{11}=g_s\ell_s$.

緊化在線段上、兩端各放 $E_8$ 規範場，
得雜化理論；其餘理論由 T、S 對偶連接。

On an interval with $E_8$ gauge fields at each end one gets the
heterotic theory; T- and S-duality connect the rest.

M 理論無微擾定義，其完整表述仍是開放問題。

M-theory has no perturbative definition; its complete formulation
remains open.

---

## 十、圖解 Diagrams

```mermaid
mindmap
  root((Superstring 超弦))
    Foundations 基礎
      Worldsheet CFT
      Critical dimension 臨界維度
    Spectrum 譜
      Tachyon 快子
      Graviton 引力子
      GSO projection
    Objects 物件
      D-branes D膜
      NS5 brane
    Dualities 對偶
      T-duality
      S-duality
      M-theory
    Phenomenology 現象學
      Calabi-Yau
      Landscape 景觀
```

```mermaid
graph TD
    A[Level 0 基態] --> B[Bosonic tachyon 玻色快子]
    A --> C[GSO projection 投影]
    C --> D[Massless graviton 無質量引力子]
    D --> E[10D supergravity 超引力]
    B --> F[Unstable vacuum 不穩定真空]
    E --> G[Gauge fields 規範場]
    E --> H[Gravitini 引力微子]
```

```mermaid
graph LR
    A[D-brane D膜] --> B[Open strings end 弦端點]
    B --> C[Gauge field 規範場]
    B --> D[Position scalars 位置標量]
    C --> E[U N gauge theory]
    A --> F[RR charge 荷]
    F --> G[Couples to C p+1 form]
```

```mermaid
graph TD
    A[Radius R 半徑] --> B[T-duality T對偶]
    B --> C[Radius alpha prime over R]
    A --> D[Momentum n over R 動量]
    A --> E[Winding wR over alpha prime 纏繞]
    D -.->|exchange 交換| E
    C --> F[IIA IIB exchange 互換]
```

```mermaid
graph TD
    A[M-theory 11D] --> B[Circle 圓緊化]
    A --> C[Interval 線段緊化]
    B --> D[Type IIA]
    C --> E[Heterotic E8 x E8]
    D -.->|T-duality| F[Type IIB]
    F -.->|S-duality| G[Type I]
    G -.->|S-duality| H[Heterotic SO32]
```

---

## 十一、深度總結 Deep Insights

1. 引力是弦一致性的必然產物，不是外加假設。
   Gravity is a necessary product of string consistency, not an input.
2. 臨界維度與規範群由反常抵消選定，顯示理論的剛性。
   Critical dimension and gauge groups are selected by anomaly
   cancellation, showing the theory's rigidity.
3. 對偶把五種理論統一為一個理論的不同展開區域。
   Dualities unify five theories as expansion regimes of one theory.
4. D 膜使非微擾物理可計算，黑洞熵計數是標誌性成果。
   D-branes make non-perturbative physics calculable;
   black-hole entropy counting is the landmark result.
5. 景觀與可檢驗性仍是未解問題，誠實面對比宣稱勝利重要。
   The landscape and testability remain open problems; facing them
   honestly matters more than claiming victory.

## 自學建議 Study Guide

- 必讀 Essential: Polchinski 1998, Vol. 1–2；
  Tong 2009 講義（免費，入門最佳）。

  Essential reading: Polchinski 1998, Vols. 1–2; Tong's 2009 lecture
  notes (free, and the best introduction).

- 進階 Advanced: Becker & Becker & Schwarz 2007；
  Green & Schwarz & Witten 1987。

  Advanced reading: Becker & Becker & Schwarz 2007;
  Green & Schwarz & Witten 1987.

- 練習 Practice: 計算四快子樹圖振幅並看 Veneziano 函數極點；
  推導 IIB 無質量譜；數一個 Calabi–Yau 例子的模數目。

  Practice: calculate the four-tachyon tree-level amplitude and
  examine the poles of the Veneziano function; derive the IIB
  massless spectrum; count the number of moduli in a Calabi–Yau
  example.

- 工具 Tools: SageMath 做代數幾何入門；
  Mathematica 做振子代數與模形式練習。

  Tools: use SageMath for an introduction to algebraic geometry;
  use Mathematica for exercises in oscillator algebra and modular
  forms.

## Bilingual Key Concepts 雙語關鍵概念表

| 中文術語 | English | 說明/Note |
|---|---|---|
| 世界面 | worldsheet | the 2D surface swept by the string |
| 臨界維度 | critical dimension | $D=26$ bosonic, $D=10$ superstring |
| 快子 | tachyon | $M^2<0$, signalling an unstable vacuum |
| 引力子 | graviton | the massless spin-2 state |
| D 膜 | D-brane | hypersurface where open strings end |
| 對偶 | duality | same physics in different parameter regions |
| 緊化 | compactification | ten to four dimensions on a Calabi–Yau manifold |
| 景觀 | landscape | an estimated $10^{500}$ metastable vacua |

## References 參考文獻

> 學者年份索引 Scholar index: Veneziano (1968); Nambu (1970); Goto (1971);
> Schwarz & Scherk (1974); Gliozzi & Scherk & Olive (1977);
> Green & Schwarz (1984); Polchinski (1995); Witten (1995);
> Strominger & Vafa (1996); Maldacena (1997)。
