# PHYS 3031 — Mathematical Methods II

> **HKUST PHYS 3031: Mathematical Methods in Physics II · 3 credits** [1]
>
> **課程重點 | Course focus:** analytic and numerical methods; series and Taylor expansions; complex analysis; Gamma and Beta functions; introduction to partial differential equations. [1]
>
> **雙語深度自學 | Bilingual deep study**

## Course scope and outcomes | 課程範圍與成果

The HKUST 2025–26 catalog lists PHYS 3031 as a 3-credit course. Its prerequisites are multivariable calculus, linear algebra, and either MATH 2352 or PHYS 2124. Listed outcomes include judging convergence, applying complex-variable methods such as the Cauchy integral formula and residue theorem, and solving second-order ODEs by series methods, including Legendre and Bessel equations. [1]

HKUST Physics lists differential equations, Fourier series, Laplace transforms, matrices, and vectors among the course content. Its course page describes a 13-week teaching pattern with three lecture hours and one tutorial hour per week. [2]

本課程把數學工具連到物理問題。學習者須判斷解析結構，再選級數、複變積分、特殊函數或 PDE 方法。推導時要列出假設、單位和邊界條件。

本教材將 Green 函數、邊界值問題和基本數值檢查作為 PDE 延伸練習。它不把群表示論或變分法列作 HKUST 課程保證範圍，也不以這些主題取代官方列出的學習成果。

### Observable learning outcomes | 可檢核的學習成果

After study, a learner should be able to:

1. Test a power series using ratio, root, comparison, or alternating-series criteria and state what the test establishes.
2. Compute a Taylor or Laurent expansion and identify its convergence region from nearby singularities.
3. Evaluate a suitable real integral using a contour while checking poles, orientation, branch choices, and arc contributions.
4. Use Gamma and Beta identities to simplify integrals and factorial-like expressions.
5. Derive a coefficient recurrence for a second-order ODE and recognize Legendre or Bessel equations.
6. Separate variables in a basic heat, wave, or Laplace problem and apply initial or boundary data.
7. Check analytic and numerical results using units, limiting cases, residuals, and refinement.

完成後，學習者應能說明級數在哪裡收斂、奇點如何限制展開，以及邊界條件如何選出特徵模態。計算結果須配合適用條件和誤差檢查。

## 問題 1：五個核心心智模型 | Five mental models

### MM1 — A series is a local model with a radius

A Taylor series represents an analytic function inside the disk reaching its nearest singularity. For $f(z)=1/(1-z)$, $\sum_{n=0}^{\infty}z^n$ has radius $R=1$, because the pole at $z=1$ is one unit from the origin. At $z=0.5$, the partial sum through $n=N$ is $2(1-2^{-(N+1)})$, with error $2^{-N}$. Taylor's 1715 account made systematic expansions a practical tool. [3]

Taylor 級數是以展開點為中心的局部表示。最近奇點限制收斂半徑；函數在某段實軸上平滑，不代表該級數可跨越複平面奇點。近似結果應列出截斷階數和餘項估計。

### MM2 — Complex differentiability constrains function values

For a function analytic on and inside a positive simple contour $C$, Cauchy's formula states $f(a)=\frac{1}{2\pi i}\oint_C\frac{f(z)}{z-a}\,dz$. The contour integral therefore recovers an interior value. For $f(z)=e^z$ and a circle centered at zero, the formula yields $f(0)=1$. Cauchy's nineteenth-century analysis established the integral structure used in complex methods. [4]

複可微帶來 Cauchy 積分公式，並約束解析函數的導數和級數係數。使用公式前，先確認函數在曲線及其內部解析；若區域內另有極點，假設便不成立。

### MM3 — Residues are the coefficients that survive contour integration

If a positively oriented contour encloses isolated poles and avoids singularities, $\oint_Cf(z)\,dz=2\pi i\sum_k\operatorname{Res}(f,z_k)$. For $f(z)=1/(z^2+1)$ around a contour enclosing $i$ but not $-i$, the residue at $i$ is $1/(2i)$ and the integral is $\pi$. Pole location and contour orientation determine the sign and value.

留數就是 Laurent 展開的 $(z-z_k)^{-1}$ 係數。閉路積分只取被包圍奇點的留數和。先畫出閉路與極點，可減少漏算或多算。

### MM4 — Boundary conditions select special functions

The angular equation $(1-x^2)y''-2xy'+\ell(\ell+1)y=0$ comes from separating Laplace's equation in spherical coordinates, with $x=\cos\theta$. Regularity on $-1\le x\le1$ selects integer $\ell$ and Legendre polynomials. For $\ell=2$, $P_2(x)=(3x^2-1)/2$. Legendre's 1785 work on attraction and Bessel's 1824 study of vibrating membranes are historical sources for these function families. [5] [6]

特殊函數來自特定微分方程。幾何和邊界條件選出可接受的解。先推導方程、再檢查端點行為，才能看出函數階數與物理模態的關係。

### MM5 — Numerical answers need error checks

For $u_t=\alpha u_{xx}$ with length $L=0.10\,\mathrm{m}$ and diffusivity $\alpha=1.0\times10^{-5}\,\mathrm{m^2/s}$, the diffusion time scale is $L^2/\alpha=1000\,\mathrm{s}$. The one-dimensional explicit FTCS method requires $r=\alpha\Delta t/\Delta x^2\le1/2$. With $\Delta x=0.01\,\mathrm{m}$, $\Delta t\le5\,\mathrm{s}$. Fourier's 1822 heat work linked modes with differential equations; computation still needs stability and convergence tests. [7] [8]

數值結果不能只看圖像。先估時間尺度，再檢查穩定條件，最後加密網格並比較結果。若答案隨網格改變，應先檢查離散格式、邊界實作或時間步長。

## 問題 2：三個有根據的取捨 | Three productive disagreements

### DG1 — Taylor or Laurent near a singularity?

**Taylor position:** At an analytic point, ordinary powers provide a direct local approximation with a disk of convergence. Taylor's 1715 account established a systematic expansion method. **Laurent position:** Near an isolated singularity, negative powers preserve pole order and residue information. Cauchy's complex framework supports that extension. The local analytic structure decides: Taylor cannot describe a pole at its center; Laurent series describes an annulus around it.

**Taylor 立場：** 展開點解析時，普通冪級數直接且能以最近奇點界定收斂圓。**Laurent 立場：** 孤立奇點附近，負次方保存極點和留數。選擇取決於局部解析結構。

### DG2 — Real-variable integration or complex contours?

**Real-variable position:** Substitution, symmetry, and comparison expose domain and convergence assumptions. **Contour position:** Cauchy's theorem and residues reduce some real integrals to local contributions when a suitable contour closes and its arc contribution vanishes. Every contour argument must check poles, branch cuts, orientation, and the large-arc limit. The complex method is not a shortcut if these conditions are omitted.

**實變立場：** 直接積分較易追蹤區間與收斂。**複變立場：** 合適閉路可把積分化成留數和。使用複變法必須證明弧段項消失，並交代支切和路徑方向。

### DG3 — Series solution or numerical computation?

**Series position:** A recurrence exposes parameter dependence and gives an analytic benchmark. Frobenius's 1873 method extends series reasoning to regular singular points. **Numerical position:** A truncated or slowly convergent series may be inefficient over a large domain, while a stable solver can produce a controlled value. Compare error, cost, domain, and verification against limits or residuals rather than treating exact and approximate as labels of quality.

**級數立場：** 遞迴能顯示參數依賴並提供基準。Frobenius 在 1873 年發展正則奇點級數法。**數值立場：** 大範圍問題可用受控誤差的計算。比較準則是誤差、成本、定義域和可驗證性。

## 問題 3：十個深度問題與詳解 | Ten probing questions

### Q1. How does the ratio test find a power-series radius?

For $\sum a_n(z-z_0)^n$, if $L=\lim|a_{n+1}/a_n|$ exists, the successive term ratio tends to $L|z-z_0|$. The series converges when this is below one, so $R=1/L$. For the geometric series $a_n=1$, $R=1$. At $|z-z_0|=R$, the ratio test gives no verdict; each boundary point needs a separate test.

相鄰項比值極限給出半徑，但邊界需另測。幾何級數半徑為一；不能把「在圓內收斂」延伸成「在閉圓盤都收斂」。

### Q2. Why does a complex singularity constrain a real Taylor expansion?

For $f(z)=1/(1+z^2)$ expanded at zero, poles are at $z=\pm i$, each distance one away. Thus the radius is one although $f(x)$ is finite for all real $x$. Its series is $1-x^2+x^4-\cdots$. At $x=2$, terms do not approach zero and the series diverges, even though the rational function has a finite value there.

最近複奇點決定收斂半徑，而不是實軸是否有極點。$x=2$ 的級數項不趨零，因此發散；原函數在該點仍有定義。

### Q3. When may Cauchy's integral formula be used?

For a positive simple closed contour $C$, $f$ must be analytic on and inside $C$. Then $f(a)=(2\pi i)^{-1}\oint_C f(z)/(z-a)\,dz$. Differentiation gives $f^{(n)}(a)=n!(2\pi i)^{-1}\oint_C f(z)/(z-a)^{n+1}\,dz$. Another pole of $f$ inside violates the analyticity condition. List singularities before applying the formula.

公式要求曲線及內部解析。$a$ 是核中特別處理的點；函數另有極點落在內部時不能直接套用。先列奇點再選曲線。

### Q4. How do residues evaluate a real integral?

Close $\int_{-\infty}^{\infty}dx/(x^2+1)$ with a large upper semicircle. The enclosed pole is $i$, with residue $1/(2i)$. The contour integral is $2\pi i/(2i)=\pi$. On the arc, the integrand is order $R^{-2}$ and arc length is $\pi R$, so its contribution tends to zero. The real integral equals $\pi$.

上半圓只包住 $i$。弧長為 $\pi R$，被積函數為 $R^{-2}$ 量級，故弧項趨零。若弧項不消失，需改選路徑或另外估計。

### Q5. What does the Beta–Gamma identity compute?

For $\Re x,\Re y>0$, $B(x,y)=\int_0^1t^{x-1}(1-t)^{y-1}dt=\Gamma(x)\Gamma(y)/\Gamma(x+y)$. For positive integers, $\Gamma(n)=(n-1)!$, so $B(2,3)=1!2!/4!=1/12$. The real-part conditions guarantee endpoint convergence. Euler's eighteenth-century work established the Gamma and Beta integral framework. [9]

Beta 積分把端點冪次轉成 Gamma 比值。正整數參數時 Gamma 化為階乘。條件 $\Re x,\Re y>0$ 確保兩端可積。

### Q6. How does a power-series substitution produce a recurrence?

For $y''+y=0$, set $y=\sum a_nx^n$. Matching $x^n$ gives $(n+2)(n+1)a_{n+2}+a_n=0$, or $a_{n+2}=-a_n/[(n+2)(n+1)]$. Even coefficients generate the cosine series; odd coefficients generate the sine series. The initial data determine $a_0$ and $a_1$, so the recurrence alone describes a family of solutions.

代入級數並逐項比較，得二階遞迴。偶數項與奇數項分別形成 cosine 和 sine。初值設定兩個自由係數。

### Q7. Why do Legendre polynomials appear in spherical problems?

Separation of Laplace's equation yields $(1-x^2)y''-2xy'+\ell(\ell+1)y=0$, where $x=\cos\theta$. Regularity at both poles selects polynomial solutions for integer $\ell$. Examples are $P_1(x)=x$ and $P_2(x)=(3x^2-1)/2$. The boundary data determine the coefficients of each angular mode. Legendre's 1785 work is an early source for this family. [5]

球座標分離後，角向解服從 Legendre 方程。兩極正則性選出整數階多項式；邊界資料決定各模態振幅。

### Q8. What distinguishes ordinary and regular-singular ODE points?

For $y''+p(x)y'+q(x)y=0$, an ordinary point has analytic $p$ and $q$, so a Taylor ansatz gives a local recurrence. A regular singular point allows restricted poles in coefficients; Frobenius tries $y=(x-x_0)^r\sum a_n(x-x_0)^n$. The indicial equation determines $r$. Repeated roots or integer-separated roots may introduce logarithmic terms.

普通點的係數解析，可用 Taylor 形式。正則奇點則試 Frobenius 形式並先解指標方程。重根或整數差根可能需要對數項。

### Q9. How do boundary conditions quantize heat-equation modes?

For $u_t=\alpha u_{xx}$ on $0<x<L$ with zero endpoint values, separation gives $X''+k^2X=0$ and $T'+\alpha k^2T=0$. The endpoints require $k_n=n\pi/L$. Thus $u_n=\sin(n\pi x/L)e^{-\alpha(n\pi/L)^2t}$. Higher modes decay faster because their rate grows as $n^2$.

固定端點只允許離散波數。高階空間模態的衰減率按 $n^2$ 增長，因此先消退。初始分布決定 Fourier 模態權重。

### Q10. How can a numerical solution be checked without an exact solution?

Substitute the mesh solution into the governing equation and compute a residual. Refine space and time steps while respecting stability, then compare values at fixed points. Check dimensions and a limiting case, such as a constant steady state. For a smooth solution and second-order spatial method, halving $h$ should reduce leading spatial error by about four if temporal error is controlled. Stability and convergence are different properties. [8]

可計算殘差，並在穩定條件下加密網格。二階空間法若解光滑、時間誤差受控，步長減半通常令主要空間誤差縮至約四分之一。穩定不等於收斂。

## 五個雙語深度研習 | Five deep dives

### Deep Dive 1 — Convergence gives an error domain

For $\sum a_n(z-z_0)^n$, absolute convergence holds inside radius $R$, divergence occurs outside, and boundary points need separate tests. For $\sum x^n$, $R=1$ and the sum is $1/(1-x)$ for $|x|<1$. At both $x=1$ and $x=-1$, the terms fail to tend to zero, so the endpoint series diverge.

收斂半徑劃出內外區域，邊界仍要逐點檢查。幾何級數在 $|x|<1$ 等於 $1/(1-x)$，但不能把此等式延伸到端點。

For $|x|<1$, the tail after $n=N$ is $|R_N|=|x|^{N+1}/|1-x|$. At $x=1/2$ and $N=9$, this is $1/1024\approx9.77\times10^{-4}$. The formula is exact for the geometric series; other series need their own remainder bound.

餘項界須符合特定級數。幾何級數的尾項有精確公式，不能不加證明地套用到其他函數展開。

### Deep Dive 2 — Laurent coefficients identify residues

An isolated singularity $z_0$ has a Laurent expansion on an annulus. Its residue is the coefficient of $(z-z_0)^{-1}$. For $f(z)=1/[z(z-1)]$, partial fractions give $-1/z+1/(z-1)$, so the residue at zero is $-1$. A small positive loop enclosing zero integrates to $-2\pi i$.

孤立奇點附近的 Laurent 展開包含負次方。留數是 $-1$ 次方係數。小閉路只包住原點時積分為 $-2\pi i$；若也包住另一個極點，留數和便改變。

Pole order and residue are not the same. A double pole may have nonzero residue, or its residue may vanish. For a pole of order $m$, the derivative formula applies to $(z-z_0)^mf(z)$ after $m-1$ derivatives. Check the order before using it.

極點階數與留數不同。二階極點可有非零留數，也可為零。先判階數，再使用導數公式並核對係數。

### Deep Dive 3 — Gamma and Beta functions extend factorial integrals

For $\Re z>0$, $\Gamma(z)=\int_0^\infty t^{z-1}e^{-t}dt$. Integration by parts gives $\Gamma(z+1)=z\Gamma(z)$ and $\Gamma(n+1)=n!$. The Gaussian integral gives $\Gamma(1/2)=\sqrt\pi$. These identities reduce many power-exponential integrals to standard values. [9]

Gamma 函數延伸階乘，分部積分給出遞迴，Gaussian 積分則固定半整數值。仍須檢查零點與無窮遠的收斂條件。

The Beta identity maps endpoint powers to Gamma ratios. With $B(1/2,1/2)$, it gives $\Gamma(1/2)^2/\Gamma(1)=\pi$. Substitution $x=\sin^2\theta$ often converts trigonometric integrals to this form. An integrand may diverge at an endpoint while its improper integral remains finite.

Beta 函數把端點冪次積分改寫為 Gamma 比值。三角代換常產生此類積分。端點函數無界不代表積分必定發散。

### Deep Dive 4 — Separation of variables is an eigenvalue problem

Set $u(x,t)=X(x)T(t)$ in $u_t=\alpha u_{xx}$. Dividing by $\alpha XT$ separates the space and time terms into a constant. Homogeneous boundaries produce a spatial eigenvalue problem; the time ODE gives each mode's decay. MIT OCW's 18.303 course covers diffusion, Laplace/Poisson, wave equations, separation, Fourier methods, eigenvalues, and Green functions. [7]

分離變數把 PDE 變成空間與時間 ODE。邊界條件選特徵函數，時間方程給出各模態演化。線性允許疊加，但初值仍須展開為正確係數。

For $L=0.10\,\mathrm{m}$ and $\alpha=10^{-5}\,\mathrm{m^2/s}$, the first-mode decay time is $L^2/(\alpha\pi^2)\approx101\,\mathrm{s}$. The scale $L^2/\alpha=1000\,\mathrm{s}$ estimates the order of magnitude before solving the eigenproblem.

長度平方除以擴散率先給時間量級。邊界模態再帶入 $\pi^2$ 等常數因子。差異過大時應檢查單位及邊界設定。

### Deep Dive 5 — Green functions are point-source responses

For a linear operator $L$, a Green kernel satisfies $L G(x,\xi)=\delta(x-\xi)$ and specified boundary conditions. For $-d^2/dx^2$ on $[0,L]$ with zero endpoint values, $G=x(L-\xi)/L$ if $x\le\xi$, and $G=\xi(L-x)/L$ if $x\ge\xi$. It is continuous at $x=\xi$, with a derivative jump set by the delta source.

Green 函數是指定邊界下的點源響應。它在源點連續，而導數跳躍由 delta 函數和算子符號決定。邊界條件不可省略。

For $-u''=f$, superposition gives $u(x)=\int_0^LG(x,\xi)f(\xi)d\xi$. Verify the operator sign, endpoint values, and derivative jump. Substitute the result back into the equation when possible.

積分疊加所有點源響應。確認符號、端點和導數跳躍彼此一致，再將解回代驗算。

## 十個 worked solutions | Ten worked solutions

每題先列方法和結果，再附標準 Python 檢算。程式只驗算數值，不取代數學假設。

### SL1 — Geometric-series approximation

At $x=0.2$, sum terms $n=0$ through $5$ for $1/(1-x)$. The partial sum is $1.24992$; the exact value is $1.25$, so error is $0.00008$. The tail formula $x^6/(1-x)$ gives the same result.

有限和與尾項公式互相核對，可在計算前估計截斷誤差。

```python
x, N = 0.2, 5
partial = sum(x**n for n in range(N + 1))
exact = 1 / (1 - x)
print(partial, exact, abs(exact - partial), x**(N + 1) / (1 - x))
```

### SL2 — Ratio radius and boundary check

For $\sum_{n=1}^{\infty}z^n/n$, the coefficient ratio tends to one, so $R=1$. At $z=1$ the harmonic series diverges; at $z=-1$ the alternating harmonic series converges conditionally. The boundary needs separate tests.

```python
import math
N = 100000
harmonic = sum(1.0/n for n in range(1, N+1))
alt = sum((-1.0)**(n+1)/n for n in range(1, N+1))
print(harmonic, alt, math.log(2))
```

部分和顯示兩端行為不同。數值截斷不是證明；理論上分別使用發散判別與交錯級數判別。

### SL3 — Taylor expansion of an exponential

At $x=0.1$, the Taylor terms through $n=4$ give $1.1051708333$, while $e^{0.1}\approx1.1051709181$. Taylor's theorem bounds the error by $e^{0.1}(0.1)^5/5!<9.3\times10^{-8}$.

```python
import math
x = 0.1
approx = sum(x**n / math.factorial(n) for n in range(5))
exact = math.exp(x)
bound = math.exp(x) * x**5 / math.factorial(5)
print(approx, exact, abs(exact-approx), bound)
```

餘項上界使用第五階導數在區間上的最大值，故需明確限定 $x$ 的區間。

### SL4 — Residue of a simple pole

For a positive circle enclosing $i$ but not $-i$, $1/(z^2+1)$ has residue $1/(2i)$ at $i$. Its contour integral is $\pi$.

```python
import cmath
residue = 1.0 / (2j)
print(residue, 2 * cmath.pi * 1j * residue)
```

因子分解決定留數；改變曲線方向會改變積分符號。

### SL5 — Beta integral with integer arguments

Expand $t(1-t)^2=t-2t^2+t^3$. Integrating from zero to one gives $1/2-2/3+1/4=1/12$. The Gamma identity gives the same result: $1!2!/4!=1/12$.

```python
import math
N = 100000
h = 1.0 / N
integral = h * sum(((k + 0.5)*h) * (1-(k + 0.5)*h)**2 for k in range(N))
beta = math.gamma(2) * math.gamma(3) / math.gamma(5)
print(integral, beta)
```

中點法逐步逼近解析值，誤差會隨網格加密而減少。

### SL6 — Series solution of $y''+y=0$

With $y(0)=1$ and $y'(0)=0$, the recurrence leaves only even coefficients, yielding $1-x^2/2!+x^4/4!-\cdots=\cos x$. At $x=0.5$, terms through $x^8$ give $0.8776041667$.

```python
import math
x = 0.5
series = sum((-1.0)**k*x**(2*k)/math.factorial(2*k) for k in range(5))
print(series, math.cos(x))
```

初值令 $a_0=1,a_1=0$。將遞迴回代至微分方程，可逐項驗證。

### SL7 — Verify a Legendre polynomial

For $P_2(x)=(3x^2-1)/2$, derivatives are $3x$ and $3$. Substitution into $(1-x^2)P_2''-2xP_2'+6P_2$ cancels all terms. Values include $P_2(1)=1$ and $P_2(0)=-1/2$.

```python
def p2(x):
    return (3*x*x - 1) / 2
print([(x, p2(x)) for x in (-1.0, 0.0, 1.0)])
```

代數回代驗證方程，抽樣點則檢查程式公式。

### SL8 — First heat-equation mode

For $L=0.10\,\mathrm{m}$ and $\alpha=10^{-5}\,\mathrm{m^2/s}$, its decay time is $L^2/(\alpha\pi^2)\approx101.3\,\mathrm{s}$. The diffusion scale is $1000\,\mathrm{s}$.

```python
import math
L, alpha = 0.10, 1.0e-5
print(L**2/alpha, L**2/(alpha*math.pi**2))
```

先做量綱分析，再計算邊界模態常數因子。

### SL9 — Dirichlet Green kernel

For $-u''=f$ on $[0,L]$, use $G=x(L-\xi)/L$ if $x\le\xi$ and $G=\xi(L-x)/L$ otherwise. At $L=2,x=0.5,\xi=1$, $G=0.25$; at the source $x=\xi=1$, $G=0.5$. The derivative jump is $-1$.

```python
def green(x, xi, L):
    return x*(L-xi)/L if x <= xi else xi*(L-x)/L
print(green(0.5, 1.0, 2.0), green(1.0, 1.0, 2.0))
```

兩段在源點連續，導數跳躍則產生 delta 源。

### SL10 — FTCS stability check

The explicit heat scheme uses $r=\alpha\Delta t/\Delta x^2$ and requires $r\le1/2$. For $\alpha=10^{-5}\,\mathrm{m^2/s}$ and $\Delta x=0.01\,\mathrm{m}$, the maximum step is $5\,\mathrm{s}$. A $4\,\mathrm{s}$ step gives $r=0.4$; a $6\,\mathrm{s}$ step gives $0.6$.

```python
alpha, dx = 1.0e-5, 0.01
for dt in (4.0, 6.0):
    r = alpha*dt/dx**2
    print(dt, r, r <= 0.5)
```

符合穩定界只是必要條件，仍須加密網格檢查收斂。

## 五個課程專屬 Mermaid 圖 | Five course-specific diagrams

### Diagram 1 — ODE series workflow

```mermaid
flowchart TD
    A[Choose expansion point x0] --> B{Coefficients analytic?}
    B -->|Yes| C[Taylor series]
    B -->|Regular singular| D[Frobenius x^r series]
    B -->|Irregular singular| E[Check asymptotic method]
    C --> F[Substitute into ODE]
    D --> F
    F --> G[Match powers and derive recurrence]
    G --> H[Apply initial or boundary data]
    H --> I[Locate nearest singularity]
    I --> J[Check radius and residual]
```

### Diagram 2 — Contour-integral decision

```mermaid
flowchart LR
    A[Real integral] --> B[Extend integrand to f z]
    B --> C[Mark poles and branch cuts]
    C --> D{Contour avoids singularities?}
    D -->|No| E[Redesign path or principal value]
    D -->|Yes| F{Arc term tends to zero?}
    F -->|No| G[Estimate arc or choose contour]
    F -->|Yes| H[Sum enclosed residues]
    H --> I[Use orientation to recover integral]
```

### Diagram 3 — Heat modes and time decay

```mermaid
stateDiagram-v2
    [*] --> InitialProfile
    InitialProfile --> Mode1: project onto sin(pi x/L)
    InitialProfile --> Mode2: project onto sin(2 pi x/L)
    InitialProfile --> HigherModes: Fourier coefficients
    Mode1 --> Decay1: exp(-alpha pi^2 t/L^2)
    Mode2 --> Decay2: exp(-4 alpha pi^2 t/L^2)
    HigherModes --> FastDecay: rate proportional to n squared
    Decay1 --> ZeroBoundary
    Decay2 --> ZeroBoundary
    FastDecay --> ZeroBoundary
```

### Diagram 4 — Selecting a series test

```mermaid
flowchart TD
    A[Given series a_n] --> B{Term limit is zero?}
    B -->|No| X[Diverges]
    B -->|Yes| C{Positive terms or absolute values?}
    C -->|Ratio or root limit| D[Compute L]
    D -->|L below 1| E[Absolute convergence]
    D -->|L above 1| X
    D -->|L equals 1| F[Use another test]
    C -->|Known comparison| G[Compare terms]
    C -->|Alternating decreasing| H[Alternating test]
    C -->|Power-series boundary| I[Test endpoints separately]
```

### Diagram 5 — Green function point-source construction

```mermaid
sequenceDiagram
    participant P as Physics problem
    participant O as Operator L
    participant G as Green kernel G(x,xi)
    participant B as Boundary conditions
    participant U as Field u(x)
    P->>O: Specify L u equals f
    P->>B: Set endpoint data
    O->>G: Solve L G equals delta source
    B->>G: Enforce homogeneous boundary data
    G->>G: Check derivative jump at source
    G->>U: Integrate G times f over domain
    U->>P: Verify equation and boundary values
```

## References

[1]: https://prog-crs.hkust.edu.hk/ugcourse/2025-26/PHYS "HKUST Undergraduate Course Catalog 2025-26: PHYS"
[2]: https://physics.hkust.edu.hk/phys-3031-mathematical-methods-physics-2 "HKUST Physics: PHYS 3031 Mathematical Methods in Physics II"
[3]: https://archive.org/details/methodusincrementorum "Brook Taylor, Methodus Incrementorum Directa et Inversa, 1715"
[4]: https://mathshistory.st-andrews.ac.uk/Biographies/Cauchy/ "MacTutor: Augustin-Louis Cauchy"
[5]: https://mathshistory.st-andrews.ac.uk/Biographies/Legendre/ "MacTutor: Adrien-Marie Legendre"
[6]: https://mathshistory.st-andrews.ac.uk/Biographies/Bessel/ "MacTutor: Friedrich Wilhelm Bessel"
[7]: https://ocw.mit.edu/courses/18-303-linear-partial-differential-equations-fall-2006/ "MIT OpenCourseWare 18.303: Linear Partial Differential Equations"
[8]: https://ocw.mit.edu/courses/18-336-numerical-methods-for-partial-differential-equations-spring-2009/ "MIT OpenCourseWare 18.336: Numerical Methods for Partial Differential Equations"
[9]: https://mathshistory.st-andrews.ac.uk/HistTopics/Gamma_function/ "MacTutor: The Gamma Function"
