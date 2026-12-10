# PHYS — Mathematical Methods (cross-listed)

> **HKUST PHYS 2124 — Mathematical Methods in Physics I** · Astrophysics & Cosmology minor cross-listing
> **Bilingual 深度自學檔案 · 中英對照**

PHYS 2124 develops mathematical tools used in classical mechanics, electromagnetism, quantum mechanics, and statistical mechanics. HKUST lists complex numbers, vector analysis, Fourier series and transforms, ordinary differential equations (ODEs), and series solutions. The course page specifies about 13 weeks, 3 lecture hours and 1 tutorial hour per week, MATH 2023 and MATH 2121 as prerequisites, and MATH 2352 as an exclusion. The 2025–26 Spring research-portal record names Man Fung Cheung as instructor. [1] [2]

This document keeps the minor's cross-listed course identity and focuses on verified PHYS 2124 topics. Orbital, stellar-signal, and field examples connect those tools to astrophysics; they are teaching applications, not claims about assessed syllabus details.

## Learning outcomes and study route

After study, a learner should be able to manipulate complex amplitudes, calculate basic vector derivatives and fluxes, obtain Fourier coefficients for periodic data, solve constant-coefficient linear ODEs, and derive a local power-series recurrence. Each outcome is checkable in the worked problems below. These tasks operationalize the official course scope. [1]

The official prerequisite names are MATH 2023 and MATH 2121. The PHYS 2124 course page does not expand those course titles. This guide assumes familiarity with differentiation, integration, algebra, and introductory vectors. [1]

A recurring astronomical example is a periodic light curve. Complex numbers encode phase, Fourier analysis separates periodic components, and ODEs describe an oscillator or orbit. Vector calculus supplies local and integral descriptions of fields. Series methods approximate solutions near a chosen point.

## 問題 1：五個核心心智模型 / Five mental models

1. **Complex numbers encode phase.** Write $x(t)=\Re(	ilde{x}e^{i\omega t})$. Differentiation becomes multiplication by $i\omega$. Euler’s *Introductio* (1748) presents the exponential relation between circular functions. For $f=2\,\mathrm{Hz}$, $\omega=2\pi f=4\pi\,\mathrm{rad\,s^{-1}}$. The physical displacement remains real. [3]

   **複數表示相位。** $x(t)=\Re(	ilde{x}e^{i\omega t})$ 把振幅和相位編入複數相量。微分等同乘上 $i\omega$。當 $f=2\,\mathrm{Hz}$，角頻率為 $4\pi\,\mathrm{rad\,s^{-1}}$；可量度的位移仍是實數。Euler 於 1748 年出版相關分析著作。 [3]

2. **Differential operators express local balance.** The divergence theorem connects $
abla\cdot\mathbf F$ in a volume to flux across its boundary. In a source-free spherical shell with radial field, $r^2F_r$ is constant, so $F_r\propto r^{-2}$. The $r^2$ follows from spherical area. [4]

   **微分算子表達局部平衡。** 散度定理把體積內的 $
abla\cdot\mathbf F$ 與邊界通量連起來。若球殼內無源且場為徑向，$r^2F_r$ 為常數，因此 $F_r\propto r^{-2}$。這個平方因子源自球面面積。 [4]

3. **Fourier modes are coordinates for periodic structure.** A periodic function decomposes into harmonics. Linear, translation-invariant operations act simply on each mode. Fourier’s 1822 heat theory made sinusoidal modes central to diffusion analysis. A signal with $T=10\,\mathrm{s}$ has $f_0=0.1\,\mathrm{Hz}$ and $\omega_0pprox0.628\,\mathrm{rad\,s^{-1}}$. [5]

   **Fourier 模態是週期結構的座標。** 週期函數可拆成諧波。線性且平移不變的運算可逐個處理模態。Fourier 在 1822 年的熱理論以正弦模態研究擴散。若 $T=10\,\mathrm{s}$，基頻為 $0.1\,\mathrm{Hz}$。 [5]

4. **An ODE plus data predicts a trajectory.** For $m\ddot{x}+b\dot{x}+kx=0$, the equation constrains motion while initial values select a solution. Newton’s 1687 mechanics links forces to motion. Units expose mistakes: $b/m$ has units $\mathrm{s^{-1}}$ and $k/m$ has units $\mathrm{s^{-2}}$. [6]

   **ODE 加上初值便選出軌跡。** 方程限制運動形式，初始位置和速度選定其中一條解。Newton 於 1687 年出版運動定律。量綱檢查可發現錯誤：$b/m$ 的單位是 $\mathrm{s^{-1}}$，$k/m$ 是 $\mathrm{s^{-2}}$。 [6]

5. **A series solution is local until convergence is established.** Substitute $y=\sum a_n(x-x_0)^n$ and match powers to derive a recurrence. Taylor’s 1715 treatise is a historical source for series methods. A nearby singularity may restrict the convergence radius, so a local expansion cannot automatically be trusted everywhere. [7] [9]

   **級數解在確認收斂前只代表局部解。** 代入 $y=\sum a_n(x-x_0)^n$ 並比較各次方可得遞迴式。Taylor 於 1715 年的著作記錄了級數方法。附近奇點可能限制收斂半徑，所以局部展開不能自動延伸至全域。 [7] [9]

## 問題 2：三個方法選擇 / Three methodological choices

These are practical choices rather than alleged scientific disputes.

1. **Analytic solution or numerical integration?** Analytic expressions expose scaling and limits. Numerical methods handle variable coefficients and complicated forcing. Runge and Kutta’s 1895 work contributed practical step methods; NIST DLMF documents modern ODE numerical approaches. Choose according to the question, then compare against a limit or exact case. [8]

   **解析解還是數值積分？** 解析式容易顯示尺度和極限；數值法可處理變係數與複雜外力。Runge 和 Kutta 於 1895 年發展步進方法，NIST DLMF 整理現代 ODE 數值法。依問題選擇，並用極限或精確例子交叉檢驗。 [8]

2. **Real Fourier coefficients or complex amplitudes?** Sines and cosines keep real-valued measurements explicit. Complex coefficients make phase shifts and derivatives compact. They are equivalent when conjugate symmetry is respected. [5]

   **實數 Fourier 係數還是複數振幅？** 正弦、餘弦形式直接呈現實訊號；複數係數則簡化相位平移和微分。只要符合共軛對稱，兩種表示等價。 [5]

3. **Local series or global numerical solution?** Series show local behavior and can initialize integration near a boundary. Special functions package known global solutions. Numerical integration follows specific coefficients over a finite range. Compare in an overlap region. [8] [9]

   **局部級數還是全域數值解？** 級數揭示局部行為，也可用來設定邊界附近的初值。特殊函數整理已知全域解；數值積分則沿指定係數計算。應在重疊區比較結果。 [8] [9]

## 問題 3：十個深度問題及解答 / Ten probing questions with answers

### 1. How does a complex amplitude simplify a sinusoid?
For $x=A\cos(\omega t+\phi)$, Euler’s formula gives $x=\Re(Ae^{i\phi}e^{i\omega t})$. Differentiating multiplies the amplitude by $i\omega$. At $f=2\,\mathrm{Hz}$, $\omega=4\pi\,\mathrm{rad\,s^{-1}}$. The measured value is obtained by taking the real part. A single fixed amplitude is not enough for a transient whose frequency changes with time.

若 $x=A\cos(\omega t+\phi)$，Euler 公式令其成為 $\Re(Ae^{i\phi}e^{i\omega t})$。微分只需乘上 $i\omega$。$f=2\,\mathrm{Hz}$ 時，$\omega=4\pi\,\mathrm{rad\,s^{-1}}$。取實部才是量測值；頻率隨時間改變的暫態不能只用單一固定相量描述。

### 2. Why is a gradient normal to a level surface?
On a level surface $f(\mathbf r)=c$, every tangent displacement has $df=
abla f\cdot d\mathbf r=0$. The gradient is therefore perpendicular to all tangent directions. For $\Phi=-GM/r$, $
abla\Phi=(GM/r^2)\hat{\mathbf r}$, while acceleration $-
abla\Phi$ points inward. This sign distinction prevents confusing increasing potential with force direction.

等位面上 $f(\mathbf r)=c$，沿任意切向位移都有 $df=
abla f\cdot d\mathbf r=0$，所以梯度垂直等位面。若 $\Phi=-GM/r$，則 $
abla\Phi=(GM/r^2)\hat{\mathbf r}$，加速度 $-
abla\Phi$ 指向內。符號區別能避免把勢能上升方向誤當成受力方向。

### 3. Under what assumptions does radial flux scale as inverse square?
For $\mathbf F=F_r(r)\hat{\mathbf r}$, $
abla\cdot\mathbf F=r^{-2}d(r^2F_r)/dr$. In a source-free region this vanishes, giving $r^2F_r=C$. Thus $F_r=C/r^2$ and the sphere flux $4\pi r^2F_r$ is constant. The reasoning requires spherical symmetry and no source in the shell considered.

對 $\mathbf F=F_r(r)\hat{\mathbf r}$，散度為 $r^{-2}d(r^2F_r)/dr$。無源區令它為零，得到 $r^2F_r=C$。故 $F_r=C/r^2$，球面通量 $4\pi r^2F_r$ 不變。推導依賴球對稱，以及所考慮球殼內沒有源。

### 4. How can harmonics help interpret a light curve?
A period $T$ defines $f_0=1/T$ and harmonics $nf_0$. For $T=10\,\mathrm{s}$, the second harmonic is $0.2\,\mathrm{Hz}$. A strong harmonic can arise from a non-sinusoidal waveform, repeated features, or another component. A spectrum identifies periodic structure; physical interpretation needs an independent model.

週期 $T$ 定義基頻 $f_0=1/T$ 及諧波 $nf_0$。$T=10\,\mathrm{s}$ 時二次諧波為 $0.2\,\mathrm{Hz}$。強諧波可能來自非正弦波形、每週期重複特徵或其他成分。頻譜顯示週期結構，物理解釋仍要模型支持。

### 5. Why do real signals have conjugate-symmetric spectra?
With $F(\omega)=\int f(t)e^{-i\omega t}dt$, a real $f$ obeys $F(-\omega)=F(\omega)^*$. Positive and negative frequencies combine to reconstruct a real signal. A substantial violation can indicate data or convention errors. It does not imply zero phase.

採用 $F(\omega)=\int f(t)e^{-i\omega t}dt$ 時，實函數符合 $F(-\omega)=F(\omega)^*$。正負頻率配對還原實訊號。明顯違反此式可能是資料或慣例錯誤，但不表示相位必為零。

### 6. What do initial conditions contribute to an ODE?
For $\ddot{x}+2\gamma\dot{x}+\omega_0^2x=0$, the characteristic roots determine decay and oscillation. Initial position and velocity determine the coefficients of the two independent solutions. If $\gamma=0.2\,\mathrm{s^{-1}}$ and $\omega_0=1\,\mathrm{s^{-1}}$, the damped frequency is $\sqrt{0.96}pprox0.980\,\mathrm{s^{-1}}$. Every term has acceleration units.

對 $\ddot{x}+2\gamma\dot{x}+\omega_0^2x=0$，特徵根決定衰減和振盪，初始位置與速度決定兩個獨立解的係數。若 $\gamma=0.2\,\mathrm{s^{-1}}$、$\omega_0=1\,\mathrm{s^{-1}}$，阻尼頻率約 $0.980\,\mathrm{s^{-1}}$。每一項都具加速度單位。

### 7. How do boundaries select heat-equation modes?
For a fixed-end rod, eigenfunctions are $\sin(n\pi x/L)$. The heat equation $u_t=lpha u_{xx}$ gives time factor $e^{-lpha(n\pi/L)^2t}$. With $L=1\,\mathrm m$, $lpha=10^{-5}\,\mathrm{m^2s^{-1}}$, the first-mode time constant is about $1.01	imes10^4\,\mathrm s$. Initial temperature determines modal amplitudes.

兩端固定的棒，其本徵函數是 $\sin(n\pi x/L)$。熱方程給出時間因子 $e^{-lpha(n\pi/L)^2t}$。$L=1\,\mathrm m$、$lpha=10^{-5}\,\mathrm{m^2s^{-1}}$ 時，第一模態時間常數約 $1.01	imes10^4\,\mathrm s$。初始溫度分布決定各模態振幅。

### 8. What does a power-series recurrence reveal?
For $y''+y=0$, set $y=\sum a_nx^n$. Matching powers gives $a_{n+2}=-a_n/[(n+2)(n+1)]$. With $a_0=1,a_1=0$, the result is $1-x^2/2!+x^4/4!-\cdots=\cos x$. For variable coefficients, singularities may limit convergence.

對 $y''+y=0$ 設 $y=\sum a_nx^n$，比較次方得 $a_{n+2}=-a_n/[(n+2)(n+1)]$。取 $a_0=1,a_1=0$，便得 $1-x^2/2!+x^4/4!-\cdots=\cos x$。變係數問題的奇點可能限制收斂。

### 9. Why can Taylor series fail at a singular point?
A Taylor expansion assumes analytic behavior at its center. If normalized ODE coefficients have poles there, use a Frobenius form $y=(x-x_0)^s\sum a_n(x-x_0)^n$ and solve the indicial equation. Radial equations often contain $1/r$ terms at the origin. Boundary regularity selects the physically acceptable branch.

Taylor 展開假設展開中心附近解析。若標準化方程的係數在該處有極點，應用 Frobenius 形式並先解指標方程。徑向方程在原點常含 $1/r$ 項；邊界正則性決定物理可接受分支。

### 10. How should numerical results be validated?
For $\dot{x}=-kx$, forward Euler gives $x_{n+1}=x_n(1-k\Delta t)$. With $k=0.5\,\mathrm{s^{-1}}$, $\Delta t=0.1\,\mathrm s$, ten steps give $0.95^{10}pprox0.599$, compared with exact $e^{-0.5}pprox0.607$. Reduce the step and check convergence, dimensions, and the limit $x	o0$.

對 $\dot{x}=-kx$，前向 Euler 法為 $x_{n+1}=x_n(1-k\Delta t)$。若 $k=0.5\,\mathrm{s^{-1}}$、步長 $0.1\,\mathrm s$，十步後得 $0.599$，精確值為 $e^{-0.5}pprox0.607$。縮小步長並檢查收斂、量綱和 $x	o0$ 極限。

## 深入 1：Complex numbers and phase / 複數與相位

Complex form $z=re^{i	heta}$ separates magnitude and phase. In physics it is a compact representation of a real observable, not an additional measured dimension. Multiplication by $e^{i\phi}$ rotates phase; differentiation of $e^{i\omega t}$ multiplies by $i\omega$. Euler (1748) is associated with the standard exponential relation. [3]

複數形式 $z=re^{i	heta}$ 把振幅和相位分開。在物理中，它是實際可觀測量的精簡表示，並非多出一個量測維度。乘上 $e^{i\phi}$ 代表相位旋轉；對 $e^{i\omega t}$ 微分等同乘上 $i\omega$。Euler（1748）與指數形式的標準關係相關。 [3]

For $x=3\cos(4\pi t+\pi/6)\,\mathrm m$, the amplitude is $3\,\mathrm m$ and phase is $\pi/6$. At $t=0$, $x=3\sqrt3/2pprox2.60\,\mathrm m$ and $v=-6\pi\,\mathrm{m\,s^{-1}}$. Direct differentiation agrees with phasor multiplication. Taking the real part recovers the physical signal.

若 $x=3\cos(4\pi t+\pi/6)\,\mathrm m$，振幅為 $3\,\mathrm m$，相位為 $\pi/6$。$t=0$ 時位移約 $2.60\,\mathrm m$，速度為 $-6\pi\,\mathrm{m\,s^{-1}}$。直接微分與相量運算一致；取實部便還原物理訊號。

## 深入 2：Vector calculus and spherical symmetry / 向量分析與球對稱

Gradient maps scalar to vector, divergence maps vector to scalar, and curl measures local circulation. Integral theorems relate these local derivatives to flux and circulation on boundaries. This link is useful for gravitational fields and radiation. [4]

梯度把純量變成向量，散度把向量變成純量，旋度描述局部環流。積分定理把局部微分與邊界通量、環流連結，適用於引力場和輻射。 [4]

For a radial field $F_r(r)$, $\Phi=4\pi r^2F_r$. In a source-free shell, the flux is constant and field magnitude falls as $r^{-2}$. A source inside changes the constant; a nonspherical source invalidates radial symmetry. The geometric area factor must remain in the derivation.

徑向場的通量是 $\Phi=4\pi r^2F_r$。無源球殼內通量不變，場強隨 $r^{-2}$ 下降。內含源會改變通量常數；非球對稱源則不符合純徑向假設。推導中不可漏掉幾何面積因子。

## 深入 3：Fourier analysis and observations / Fourier 分析與觀測

Fourier series represent periodic signals as harmonics; a Fourier transform handles non-periodic signals under suitable conditions. The heat equation is a classic example: each sine mode decays at a rate proportional to the square of its wave number. Fourier’s 1822 work developed the heat-theory context. [5]

Fourier 級數把週期訊號寫成諧波；在適當條件下，Fourier 變換可處理非週期訊號。熱方程是經典例子：正弦模態的衰減率與波數平方成正比。Fourier 於 1822 年發展熱理論。 [5]

Sampling also limits interpretation. A cadence $\Delta t=0.01\,\mathrm s$ gives $f_s=100\,\mathrm{Hz}$ and Nyquist frequency $50\,\mathrm{Hz}$. Above this, frequencies can alias. A finite observation duration broadens spectral features, so a peak width is not automatically an intrinsic source property.

取樣限制解讀。間隔 $0.01\,\mathrm s$ 對應 $100\,\mathrm{Hz}$ 取樣率和 $50\,\mathrm{Hz}$ Nyquist 頻率。超出此值會混疊。觀測時長有限也會擴闊譜峰，因此峰寬不一定是天體本身的性質。

## 深入 4：ODEs and physical initial data / ODE 與物理初值

An ODE relates an unknown function to derivatives in one independent variable. For mechanics that variable is often time. A second-order equation generally requires initial position and velocity. Dimensional consistency checks that the model’s terms can be combined. Newton’s 1687 laws offer a classical path from force to motion. [6]

ODE 把未知函數與單一自變數的導數連結。力學中的自變數通常是時間。二階方程一般需要初始位置和速度。量綱一致性檢查可確認方程各項能否相加。Newton 於 1687 年的運動定律示範由力推導運動。 [6]

For $m\ddot{x}+b\dot{x}+kx=F_0\cos\omega t$, natural frequency is $\sqrt{k/m}$ and damping ratio is $b/(2\sqrt{mk})$. If $m=1\,\mathrm{kg}$, $k=4\,\mathrm{N\,m^{-1}}$, then $\omega_0=2\,\mathrm{s^{-1}}$. With $b=1\,\mathrm{kg\,s^{-1}}$, the damping ratio is $0.25$ and free response is underdamped.

對受迫振子，自然頻率是 $\sqrt{k/m}$，阻尼比是 $b/(2\sqrt{mk})$。若 $m=1\,\mathrm{kg}$、$k=4\,\mathrm{N\,m^{-1}}$，則 $\omega_0=2\,\mathrm{s^{-1}}$。若 $b=1\,\mathrm{kg\,s^{-1}}$，阻尼比為 $0.25$，自由響應屬欠阻尼。

## 深入 5：Series solutions and singularities / 級數解與奇點

A Taylor recurrence solves locally around an ordinary point. The nearest singularity in the complex plane can set the convergence radius. Frobenius adds an exponent to address regular singular points. NIST DLMF covers ODE power-series methods, Sturm–Liouville eigenvalue problems, and Runge–Kutta computation. [8] [9]

Taylor 遞迴式在普通點附近求局部解。複平面最近奇點可能決定收斂半徑。Frobenius 形式加入指數以處理正則奇點。NIST DLMF 涵蓋 ODE 冪級數、Sturm–Liouville 本徵值問題和 Runge–Kutta 計算。 [8] [9]

Choose a series for local scaling or boundary initialization, a known special function for a standard global equation, and numerical integration for specific coefficients. Compare methods where their valid ranges overlap. Check endpoint regularity separately from behavior at infinity; they are distinct physical constraints.

局部尺度或邊界初值可用級數；標準全域方程可用已知特殊函數；特定係數則可數值積分。在有效範圍重疊處比較方法。端點正則性與無窮遠行為是不同物理限制，須分開檢查。

## 十個 worked solutions：手算與可執行 Python

The calculations below use only Python’s standard library. Each code cell can run independently.

### Solution 1 — Evaluate a sinusoid
Given $x(t)=3\cos(4\pi t+\pi/6)\,\mathrm m$, find position and velocity at zero. Differentiation gives $v=-12\pi\sin(4\pi t+\pi/6)$. Hence $x(0)=2.598\,\mathrm m$ and $v(0)=-18.850\,\mathrm{m\,s^{-1}}$. Negative velocity means the position is decreasing at that instant.

```python
import math
print(3*math.cos(math.pi/6), -12*math.pi*math.sin(math.pi/6))
```

### Solution 2 — Inverse-square field
If $F_r(2\,\mathrm m)=5\,\mathrm{N\,m^{-2}}$ in a source-free spherical region, $F_r(4)=5(2/4)^2=1.25\,\mathrm{N\,m^{-2}}$. Both spherical fluxes equal $80\pi\,\mathrm N$. The result assumes radial symmetry and no enclosed shell source.

```python
import math
f2=5*(2/4)**2
print(f2, 4*math.pi*4**2*f2)
```

### Solution 3 — Identify a harmonic
For $T=10\,\mathrm s$, $f_0=1/T=0.1\,\mathrm{Hz}$ and second harmonic is $0.2\,\mathrm{Hz}$. Angular frequency is $2\pi f_0pprox0.628\,\mathrm{rad\,s^{-1}}$. Do not confuse hertz and radians per second.

```python
import math
T=10.0
print(1/T, 2/T, 2*math.pi/T)
```

### Solution 4 — Damped roots
For $x''+0.4x'+x=0$, $\gamma=0.2\,\mathrm{s^{-1}}$, $\omega_0=1\,\mathrm{s^{-1}}$. Roots are $-0.2\pm i\sqrt{0.96}$, so the motion oscillates with a decaying envelope.

```python
import math
import cmath
print((-0.4+cmath.sqrt(0.4**2-4))/2, (-0.4-cmath.sqrt(0.4**2-4))/2)
```

### Solution 5 — Heat-mode decay
For fixed endpoints, $	au=L^2/(lpha\pi^2)$. With $L=1\,\mathrm m$, $lpha=10^{-5}\,\mathrm{m^2s^{-1}}$, the first-mode time is about $1.01	imes10^4\,\mathrm s$. The second mode decays four times faster.

```python
import math
print(1/(1e-5*math.pi**2))
```

### Solution 6 — Series coefficients
For $y''+y=0$, recurrence $a_{n+2}=-a_n/[(n+1)(n+2)]$. With $a_0=1,a_1=0$, coefficients through $x^6$ give the cosine polynomial. At $x=0.5$, the error is bounded by the next alternating term.

```python
import math
x=0.5
print(1-x**2/math.factorial(2)+x**4/math.factorial(4)-x**6/math.factorial(6), math.cos(x))
```

### Solution 7 — Forward Euler decay
For $x'=-0.5x$ and step $0.1\,\mathrm s$, ten Euler steps yield $0.95^{10}pprox0.599$. Exact value at one second is $e^{-0.5}pprox0.607$. Refine the step to verify convergence.

```python
import math
x=1.0
for _ in range(10): x += 0.1*(-0.5*x)
print(x, math.exp(-0.5))
```

### Solution 8 — Numerical derivative of complex exponential
The derivative of $e^{i\omega t}$ at zero is $i\omega$. A centered difference gives $i\sin(\omega h)/h$, which tends to $i\omega$ as $h$ shrinks.

```python
import math
import cmath
h=1e-5; w=2.0
print((cmath.exp(1j*w*h)-cmath.exp(-1j*w*h))/(2*h), 1j*w)
```

### Solution 9 — Estimate a Fourier coefficient
For $N$ uniform samples over one period, $a_1=(2/N)\sum f_j\cos(2\pi j/N)$. A unit-amplitude cosine returns coefficient 1. Full-cycle sampling maintains orthogonality.

```python
import math
N=100
ys=[math.cos(2*math.pi*j/N) for j in range(N)]
a1=2/N*sum(ys[j]*math.cos(2*math.pi*j/N) for j in range(N))
print(a1)
```

### Solution 10 — Check Kepler-period dimensions
$T=2\pi\sqrt{a^3/(GM)}$. Since $[G]=\mathrm{m^3kg^{-1}s^{-2}}$, $[M]=\mathrm{kg}$, and $[a]=\mathrm m$, the radicand has units $\mathrm{s^2}$. For $a=1\,\mathrm{AU}$ and solar mass, the result is about one year. [6]

```python
import math
G=6.67430e-11; M=1.98847e30; a=1.495978707e11
T=2*math.pi*math.sqrt(a**3/(G*M))
print(T, T/(365.25*24*3600))
```

## Course-specific Mermaid diagrams

### 1. Signal analysis workflow
```mermaid
graph TD
    A[Flux samples in W m-2] --> B[Check cadence and mean]
    B --> C{Uniform sampling?}
    C -->|Yes| D[Fourier coefficients]
    C -->|No| E[Sampling-aware spectral method]
    D --> F[Check Nyquist frequency]
    E --> G[Check aliases]
    F --> H[Compare periodicity with source model]
    G --> H
```

### 2. Damped oscillator regimes
```mermaid
stateDiagram-v2
    [*] --> InitialData
    InitialData --> Underdamped: gamma < omega0
    InitialData --> Critical: gamma = omega0
    InitialData --> Overdamped: gamma > omega0
    Underdamped --> DecayingOscillation: exp(-gamma t)
    Critical --> NonOscillatoryReturn
    Overdamped --> NonOscillatoryReturn
    DecayingOscillation --> [*]
    NonOscillatoryReturn --> [*]
```

### 3. Select an ODE method
```mermaid
flowchart TD
    A[Write ODE and units] --> B{Constant coefficients?}
    B -->|Yes| C[Characteristic roots]
    B -->|No| D{Known analytic form?}
    D -->|Yes| E[Series or special function]
    D -->|No| F[Numerical integration]
    C --> G[Apply initial and boundary data]
    E --> G
    F --> H[Refine step and test convergence]
    G --> I[Check physical limits]
    H --> I
```

### 4. Mathematical entities in PHYS 2124
```mermaid
classDiagram
    class ScalarField {
      potential Phi [J kg-1]
      temperature T [K]
    }
    class VectorField {
      gravity g [m s-2]
      flux F [W m-2]
    }
    class PeriodicSignal {
      period T [s]
      FourierAmplitude An
    }
    class ODE {
      order n
      initialData
      boundaryData
    }
    ScalarField --> VectorField : gradient
    VectorField --> ScalarField : divergence
    PeriodicSignal --> ODE : harmonic ansatz
    ODE --> PeriodicSignal : periodic solution
```

### 5. From observation to model comparison
```mermaid
sequenceDiagram
    participant D as Detector
    participant S as Sampling record
    participant F as Fourier analysis
    participant P as Physical model
    D->>S: Record flux and time
    S->>F: Provide cadence and window
    F->>F: Estimate peaks and uncertainty
    F->>P: Supply period and harmonics
    P->>P: Compare orbital or rotation model
    P-->>S: Request longer baseline if aliases overlap
    S-->>D: Plan cadence and exposure
```

## References

[1]: https://physics.hkust.edu.hk/phys-2124-mathematical-methods-physics-1 "HKUST PHYS 2124 Mathematical Methods in Physics I course page"
[2]: https://researchportal.hkust.edu.hk/en/courses/2025-26-spring-phys2124-mathematical-methods-in-physics-i/ "HKUST Research Portal PHYS 2124 2025–26 Spring record"
[3]: https://www.britannica.com/science/complex-number "Complex numbers and Euler formula overview"
[4]: https://farside.ph.utexas.edu/teaching/336L/Fluid/node16.html "Vector calculus and divergence theorem lecture notes"
[5]: https://ocw.mit.edu/courses/18-03-differential-equations-spring-2010/ "MIT OpenCourseWare Differential Equations"
[6]: https://www.britannica.com/science/Principia-Mathematical "Newton Principia publication history"
[7]: https://www.britannica.com/science/Taylor-series "Taylor series historical and mathematical overview"
[8]: https://dlmf.nist.gov/3.7 "NIST DLMF Ordinary Differential Equations"
[9]: https://dlmf.nist.gov/1.13 "NIST DLMF Differential Equations"
