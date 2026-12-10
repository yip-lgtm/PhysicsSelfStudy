# PHYS 2124 — Mathematical Methods I

> **Mathematical Methods in Physics I | 物理數學方法（一）**
> HKUST 3-credit course; prerequisite: MATH 2023 and MATH 2121 or MATH 2131. The course equips students with tools used in mechanics, electromagnetism, quantum physics, and statistical physics. Its published topics include complex numbers, vector analysis, Fourier series and transforms, ordinary differential equations, and series solutions. [1] [2]

## Course scope and study outcomes | 課程範圍與學習成果

HKUST's published course outline also names review of power series, Laplace transforms, and a simple partial differential equation. Its intended outcomes include computing elementary Fourier series, modeling a physical system with first- or second-order ODEs, visualizing direction fields, and using Fourier, Laplace, and series methods. [1]

本筆記以官方課程範圍為界。線性代數、複變函數積分與一般向量微積分的細節只在支援課程主題時出現，不把它們冒稱為本課逐項要求。研習目標是能由物理假設建立方程，選擇合適解法，檢查初始／邊界條件，並用量綱、極限和數值結果驗算。

**可核對的學習成果 / Verifiable outcomes**

1. 將一個一階 RC 放電或二階阻尼振子寫成 ODE，解出常數並說明特徵時間或阻尼型態。
2. 對指定週期函數計算 Fourier 係數，並解釋端點收斂與係數衰減。
3. 對可分離的初值問題使用 Laplace transform，保留初值項並反變換。
4. 以冪級數遞迴求解簡單 ODE，辨認普通點與可能的奇異點。
5. 將簡單熱方程以分離變數化成空間特徵值問題與時間 ODE。
6. 以複數模長、相位及 Euler 公式表達振盪量，並避免混淆振幅和功率。

## Five mental models | 五個核心心智模型

### MM1 — A differential equation is a physical balance law

A differential equation encodes a local rule for change, such as conservation of charge or Newton's second law. For a capacitor discharging through a resistor, Kirchhoff's law gives $RC\,dV/dt+V=0$. With $R=1.0\,\mathrm{k\Omega}$ and $C=100\,\mathrm{\mu F}$, the time constant is $RC=0.10\,\mathrm{s}$, so $V(t)=V_0e^{-t/0.10\,\mathrm{s}}$. Euler's 1748 treatment of exponential functions is part of the historical language behind this solution, while the physical model follows circuit balance rather than a memorized formula.

微分方程不是一個需要背誦的符號，而是把局部物理定律寫成變化率關係。先說清楚狀態量、正方向及平衡定律，再寫方程。電容放電的指數衰減來自電荷流出速度與電壓成正比；時間常數的單位必須是秒。

### MM2 — Boundary and initial conditions select a solution

A second-order ODE usually admits a two-parameter family of solutions. Initial conditions determine the two constants for an initial-value problem; boundary conditions select an allowed shape for a boundary-value problem. For a string fixed at $x=0,L$, the conditions $X(0)=X(L)=0$ restrict a sinusoidal mode to $k_n=n\pi/L$. Fourier's 1822 work on heat conduction established a central precedent for representing spatial temperature profiles by trigonometric modes.

同一條方程可以有一整族解。初值指定某時刻的位置和速度；邊界值指定區域邊緣的行為。解出通解後，必須代回條件求常數或允許的特徵值。漏掉條件就未完成物理解。

### MM3 — Transform methods change the representation, not the physics

The Fourier transform represents a signal by spatial or temporal frequencies. Under suitable decay and regularity conditions, differentiation becomes multiplication: $\mathcal F\{f'\}(\omega)=i\omega\hat f(\omega)$ for the convention $\hat f=\int f(t)e^{-i\omega t}\,dt$. Laplace transformation instead uses $s$ and carries initial data explicitly: $\mathcal L\{y'\}=sY-y(0)$. Joseph Fourier's 1822 analysis and Laplace's 1812 work on probability are historical landmarks for these distinct tools.

轉換不是令問題「消失」，而是換到較容易處理的表示。Fourier 適合週期結構、頻譜和線性平移不變算子；Laplace 對因果初值問題有優勢，因為初始值直接出現在代數式。選擇前先看問題的區間、邊界條件和輸入形式。

### MM4 — Complex numbers package amplitude and phase

For $z=x+iy=re^{i\theta}$, multiplication adds phases and multiplies magnitudes. A sinusoid $A\cos(\omega t+\phi)$ is the real part of $Ae^{i(\omega t+\phi)}$. The identity $e^{i\theta}=\cos\theta+i\sin\theta$ (Euler, 1748) turns differentiation of a sinusoid into multiplication by $i\omega$. The measurable displacement remains real; the complex notation is a compact calculation device.

複數振幅把振幅和相位放在同一個量內。最後的可觀測量要取實部或按所用慣例還原，不可把複振幅直接當成實位移。相位差能決定干涉是相長還是相消。

### MM5 — Approximation has a domain of validity

Power series solve an ODE locally by matching coefficients. If $y=\sum_{n=0}^{\infty}a_nx^n$, derivatives shift powers and the ODE creates a recurrence. The radius of convergence is constrained by the nearest singularity of the analytic continuation, not by how many terms look smooth on a plot. Frobenius's 1873 method extends the trial form near a regular singular point to $y=x^r\sum_{n=0}^{\infty}a_nx^n$.

級數法先產生局部表示。遞迴關係決定係數，收斂半徑則限制可用範圍。截斷級數是近似解，應比較殘差或與數值積分對照，不可只憑曲線看起來平滑就宣稱全域正確。

## Three productive disagreements | 三個有根據的取捨

### DG1 — Fourier series or Fourier transform?

**Series view:** For a periodic function on a finite interval, Fourier series respect the boundary periodicity and produce discrete harmonics. Fourier's 1822 heat theory made this representation useful for diffusion problems. **Transform view:** On an unbounded domain or for a non-periodic signal, a Fourier integral uses a continuous frequency variable and avoids artificial periodic repetition. The choice is determined by domain and boundary conditions, not by a universal ranking.

**級數派：** 有限週期區間上的解用離散諧波自然符合週期邊界。**變換派：** 無限區間的脈衝或局域訊號通常以連續頻譜表達較直接。關鍵分歧是問題的定義域和邊界，而不是哪一種工具比較高級。

### DG2 — Closed-form solution or numerical integration?

**Analytical position:** A closed form exposes parameters, limiting behavior, stability, and exact dependence on initial data. Euler's 1768 work on numerical methods belongs to a longer tradition of computation, but analytic derivation remains valuable when available. **Numerical position:** Many realistic coefficients, forcing terms, and coupled models do not yield elementary formulas; a convergent numerical method can answer the actual initial-value problem. The sound workflow uses an analytic limiting case to test the numerical method, then reports step-size and error control.

**解析立場：** 解析解能顯示參數如何控制尺度和穩定性。**數值立場：** 變係數或複雜外力未必有簡單閉式解，數值方法可處理指定初值。兩者的張力在可解性與透明度；理想做法是先用解析特例驗證數值程式，再交代步長及誤差。

### DG3 — Power-series local solution or global transform method?

**Local-series position:** A coefficient recurrence is effective near a point where the ODE coefficients are analytic, and it can reveal local behavior even when no elementary solution exists. Cauchy developed foundational complex analysis in the nineteenth century; Frobenius's 1873 method treats regular singular points. **Transform position:** Fourier or Laplace methods can encode global boundary or initial data and exploit linearity. A transform may require integrability or growth assumptions and a series may converge only locally. The equation's singularities, domain, and data decide the method.

**局部級數立場：** 在解析係數附近，遞迴可逐項建立局部解，奇異點附近則需考慮 Frobenius 形式。**整體轉換立場：** Fourier 或 Laplace 方法能利用線性與全域資料。級數有收斂範圍，轉換有存在條件；應按方程與資料選方法。

## Ten probing questions | 十個深度問題

### Q1. Why is the time constant of an RC discharge $RC$?

Starting with $I=-C\,dV/dt$ and $V=IR$, eliminate current to obtain $RC\,dV/dt+V=0$. Separation gives $dV/V=-dt/(RC)$, hence $V=V_0e^{-t/(RC)}$. The exponent must be dimensionless, so $RC$ has units of time. At $t=RC$, the voltage is $e^{-1}V_0\approx0.368V_0$. This check ties algebra, dimensions, and observable behavior together.

先用電流方向定義電荷流出，再由電容關係和歐姆定律消去電流，得一階方程。積分後指數的分母必須有時間單位。經過一個時間常數，電壓降至初值約 $36.8\%$；若算成增長，通常是符號或方向設定錯誤。

### Q2. What do the complex roots of a damped oscillator tell us?

For $m\ddot x+c\dot x+kx=0$, assume $x=e^{rt}$ and obtain $mr^2+cr+k=0$. If $c^2<4mk$, then $r=-c/(2m)\pm i\sqrt{4mk-c^2}/(2m)$. The real part controls exponential decay and the imaginary part controls oscillation. For $m=1\,\mathrm{kg}$, $c=2\,\mathrm{kg/s}$, $k=5\,\mathrm{N/m}$, $r=-1\pm2i\,\mathrm{s^{-1}}$. The motion is underdamped; its damped angular frequency is $2\,\mathrm{rad/s}$.

特徵根的實部描述振幅包絡，虛部描述振盪角頻率。檢查係數量綱後才比較數值。上例的指數包絡為 $e^{-t}$，角頻率為 $2\,\mathrm{rad/s}$，所以它會振盪並逐漸衰減。

### Q3. Why do Fourier coefficients depend on endpoint behavior?

A Fourier series represents a periodic extension of the function. If endpoint values disagree, the periodic extension has a jump even when the original formula is smooth inside the interval. At a jump, the series converges to the midpoint of the one-sided limits under the standard Dirichlet conditions. For a piecewise smooth function, coefficients typically decay faster when the function and its derivatives join smoothly. Gibbs oscillations near a jump shrink in width but retain a nonzero limiting overshoot.

Fourier 級數實際描述函數的週期延拓。若兩端不相接，延拓會有跳躍；在跳躍處，級數收斂到左右極限的平均值。端點不連續也會使高頻係數衰減較慢，並在跳躍附近出現 Gibbs 現象。

### Q4. What is the difference between Fourier and Laplace transforms of a derivative?

For a Fourier transform on the whole real line, integration by parts gives $\hat{f'}=i\omega\hat f$ if boundary terms vanish under the chosen convention. For a one-sided Laplace transform, $\mathcal L\{f'\}=sF(s)-f(0^+)$. The extra initial-value term is why Laplace transformation is convenient for causal initial-value problems. If the boundary term does not vanish or the function grows too quickly, the assumed transform identity may fail.

全軸 Fourier 變換的分部積分邊界項在適當衰減條件下消失。單邊 Laplace 變換則保留 $f(0^+)$，因此可把初始條件直接放進代數方程。公式的前提是積分存在且邊界項處理正確。

### Q5. When can a power-series solution be trusted beyond its first few terms?

Substituting $y=\sum a_nx^n$ into an ODE is valid only inside a convergence interval. For analytic coefficients around $x_0$, the nearest singularity in the complex plane limits the Taylor radius. A truncated polynomial has a residual when substituted into the differential equation; small residual over the intended interval is a useful diagnostic, not a proof of global convergence. Compare with a numerical solution and vary truncation order to test stability.

將級數代回方程會得到係數遞迴，但收斂半徑受最近奇點限制。有限項多項式通常不會精確滿足原方程；可計算殘差，並改變截斷階數與數值解比較。局部近似不能無條件外推至整條實軸。

### Q6. Why does separation of variables produce eigenvalues?

For $u_t=\alpha u_{xx}$ on $0<x<L$, set $u=X(x)T(t)$. Division by $\alpha XT$ gives $T'/\alpha T=X''/X=-\lambda$. Fixed-temperature endpoints require $X(0)=X(L)=0$, which admits nonzero solutions only for $\lambda_n=(n\pi/L)^2$. The boundary conditions quantize the spatial modes; the time factor is $T_n=e^{-\alpha\lambda_nt}$. This is a boundary-value eigenproblem followed by time evolution.

分離後，左右兩邊各依不同變數，必須等於常數。空間邊界條件只允許特定波數，因此得到離散特徵值。每個空間模態再以不同速率衰減；高波數模態衰減更快。

### Q7. How do you distinguish an algebra error from an incorrect model?

Check dimensions first: every term added in an equation must share units. Then check a limiting case, such as zero damping or zero forcing. Verify initial conditions and signs against the stated coordinate convention. Finally, compare a numerical trajectory with the predicted qualitative behavior. If dimensions and algebra pass but the result contradicts the experiment, revisit assumptions such as linear response, constant parameters, or neglected external forces.

先檢查等號兩邊和每個加項的量綱，再代入零阻尼、零外力等極限。核對初始條件及座標正方向，最後以數值軌跡檢查趨勢。若代數無誤而實驗不符，就應檢查模型假設，而非任意改答案。

### Q8. Why is the complex exponential useful for sinusoidal forcing?

Differentiation acts diagonally on $e^{i\omega t}$: each derivative multiplies by $i\omega$. Thus a linear constant-coefficient ODE becomes an algebraic equation for a complex amplitude. Taking the real part at the end recovers a cosine response, including amplitude and phase shift. At resonance in an undamped oscillator the denominator can vanish, signaling that a bounded steady-state ansatz is inadequate; the time-domain solution then grows with time.

複指數是微分算子的特徵函數，讓線性常係數方程化成複數代數式。最後取實部得到物理解，複振幅同時記錄相位延遲。若共振使穩態分母為零，代表穩態假設失效，須回到時域求解。

### Q9. What information is lost when a Fourier series is truncated?

Truncating at harmonic $N$ removes all variations represented by higher frequencies. For smooth periodic functions, coefficients often decay rapidly, so the approximation can converge efficiently. A discontinuity leaves slowly decaying coefficients and creates oscillatory artifacts near the jump. The mean-square error is related to the omitted coefficient power by Parseval's identity, with normalization depending on the Fourier convention.

截斷會移除高於最高保留諧波的細節。光滑函數通常較快收斂，跳躍函數則需要更多模態，且跳點附近有振盪。Parseval 等式把平方平均誤差與未保留係數的能量聯繫起來。

### Q10. How does a direction field help before solving an ODE?

For $y'=f(t,y)$, each point $(t,y)$ is assigned a short segment with slope $f(t,y)$. The plot reveals equilibrium solutions where $f=0$, possible growth or decay regions, and whether nearby trajectories approach one another. It is a qualitative check rather than a substitute for existence, uniqueness, or an exact solution. A numerical solver can overlay trajectories; step-size refinement tests whether the plotted behavior is numerical artifact.

方向場在平面每一點顯示解曲線的局部斜率。它可先看出平衡解和增減區域，也能檢查數值解是否合理。但方向場本身不證明存在唯一性；數值圖亦須用步長收斂作檢查。

## Five deep dives | 五個中英雙語深度研習

### Deep Dive I — Complex phasors and the meaning of phase

Write $z=Ae^{i\phi}$ and multiply by $e^{i\omega t}$. The measurable signal is $x(t)=\Re[z e^{i\omega t}]=A\cos(\omega t+\phi)$. For two equal-amplitude waves with phase difference $\Delta\phi$, their sum has amplitude $2A|\cos(\Delta\phi/2)|$. At $\Delta\phi=\pi$, the sum cancels exactly. This explains why phase is physical in interference although the intermediate phasor is complex.

設複振幅為 $z=Ae^{i\phi}$，乘上時間相位後取實部，便得到實際振盪量。兩個相同振幅的波若相差 $\pi$，振幅完全抵消；若相位相同，合振幅加倍。複數的虛部不是額外可測量方向，而是保存相位資訊的表示法。

### Deep Dive II — Fourier coefficients, orthogonality, and heat flow

On $[-L,L]$, expand a sufficiently regular periodic function using $1,\cos(n\pi x/L),\sin(n\pi x/L)$. Orthogonality means the integral of two distinct modes over a full period vanishes. Multiplying by one basis function and integrating isolates its coefficient. For the heat equation $u_t=\alpha u_{xx}$, each sine mode has decay $e^{-\alpha(n\pi/L)^2t}$, so short-wavelength structure decays faster. Fourier's 1822 work connected such expansions with heat conduction.

在完整週期上，不同正弦／餘弦模態互相正交。將函數乘上一個基底再積分，其他模態消失，留下該模態的係數。熱方程中衰減率正比於波數平方，因此尖銳的短尺度結構先被抹平。此處 Fourier 模態是方程的空間本徵函數。

### Deep Dive III — The Laplace transform as an initial-condition ledger

For $y''+3y'+2y=0$, $y(0)=1$, $y'(0)=0$, transformation gives $(s^2Y-s)+3(sY-1)+2Y=0$. Hence $Y=(s+3)/[(s+1)(s+2)] = 2/(s+1)-1/(s+2)$. Inversion yields $y=2e^{-t}-e^{-2t}$. The terms $-s y(0)$ and $-y'(0)$ are not nuisances; they are precisely where the initial state enters the transformed equation.

Laplace 變換的一階、二階導數公式都會帶入初值。本例分母因式分解後作部分分式，反變換得兩個衰減模態。代回可驗證 $y(0)=1$、$y'(0)=0$。若漏掉初值項，所得解不會描述指定的初始狀態。

### Deep Dive IV — Power-series recurrence and singularity

For $y''+y=0$, let $y=\sum_{n=0}^{\infty}a_nx^n$. Matching powers gives $(n+2)(n+1)a_{n+2}+a_n=0$, or $a_{n+2}=-a_n/[(n+2)(n+1)]$. Even coefficients generate $a_0\cos x$ and odd coefficients generate $a_1\sin x$. The series converge for every finite $x$, consistent with the entire analytic solutions. This example shows how the recurrence encodes the familiar solution rather than merely approximating it.

把冪級數逐項代入簡諧方程，偶數與奇數係數各自形成遞迴鏈。初始係數 $a_0,a_1$ 決定全部係數，分別重建餘弦與正弦。這條方程的係數處處解析，解亦為全純函數；其他方程的收斂半徑則可能受奇點限制。

### Deep Dive V — Heat equation separation and physical scales

For a rod of length $L$ with fixed ends and initial profile $f(x)$, the separated modes are $\sin(n\pi x/L)$. Their decay times are $\tau_n=L^2/(\alpha n^2\pi^2)$. Since thermal diffusivity $\alpha$ has units $\mathrm{m^2/s}$, $L^2/\alpha$ has units of seconds. Doubling the rod length multiplies each mode's decay time by four. The scale estimate is useful before any coefficient integral is evaluated.

固定端點令空間解成為正弦模態，初始溫度分布決定各模態權重。基本熱時間尺度為 $L^2/\alpha$；長度加倍，時間尺度增為四倍。這是擴散問題的重要量綱檢查，並說明同一材料中大型物體較慢達到熱平衡。

## Ten worked solutions | 十個完整解題示範

### Solution 1 — First-order linear decay

1. Identify the unknown as y(t) and record y(0)=1.
2. Choose the integrating factor for the linear equation.
3. Multiply every term by that factor.
4. Integrate the resulting product derivative.
5. Use the initial value to determine C.
6. Check the long-time equilibrium and substitute the solution.

Solve $y'+2y=6$, $y(0)=1$. The integrating factor is $\mu=e^{2t}$. Then $(e^{2t}y)'=6e^{2t}$, so $e^{2t}y=3e^{2t}+C$. The initial condition gives $C=-2$. Therefore $y=3-2e^{-2t}$. At $t=0$, $y=1$; as $t\to\infty$, $y\to3$, the forced equilibrium.

積分因子把左側整理成乘積微分。代入初值決定常數，解從 $1$ 漸近到平衡值 $3$。把答案微分並代回原方程，可直接驗算。

### Solution 2 — Separable nonlinear equation

1. Separate y and t only where y is nonzero.
2. Integrate both sides to obtain the logarithm.
3. Exponentiate and absorb the sign into the constant.
4. Apply y(0)=y0 to fix the amplitude.
5. Check the units of k and t.
6. Classify growth or decay from the sign of k.

Solve $dy/dt=ky$, $y(0)=y_0$. Separate variables: $dy/y=k\,dt$. Integration gives $\ln|y|=kt+C$. Exponentiation gives $y=Ae^{kt}$; the initial condition sets $A=y_0$. If $k<0$, the state decays with time constant $-1/k$; if $k>0$, it grows exponentially. The exponent $kt$ is dimensionless.

分離變數後積分，再用初值固定振幅。$k$ 的單位是 $\mathrm{s^{-1}}$，所以 $kt$ 無量綱。正負號決定增長或衰減，不可只記住指數形式。

### Solution 3 — Damped oscillator

1. Form the characteristic polynomial from the constant coefficients.
2. Solve for the conjugate complex roots.
3. Write the real damped-sinusoid general solution.
4. Apply the displacement condition to find A.
5. Differentiate before applying the velocity condition.
6. Substitute both data into the final expression.

Solve $x''+2x'+5x=0$, $x(0)=1$, $x'(0)=0$. The characteristic roots are $r=-1\pm2i$. Thus $x=e^{-t}(A\cos2t+B\sin2t)$. From $x(0)=1$, $A=1$. Differentiating and applying $x'(0)=0$ gives $-A+2B=0$, hence $B=1/2$. The final solution is $x=e^{-t}(\cos2t+\tfrac12\sin2t)$.

特徵根給出衰減率 $1$ 與角頻率 $2$。代入位置初值先求 $A$，再對通解微分以套用速度初值。兩個初值各自固定一個常數。

### Solution 4 — Complex number and phase

1. Compute the modulus from the Cartesian components.
2. Use the quadrant to select the correct argument.
3. Write the polar or exponential representation.
4. Multiply by the time-dependent phase factor.
5. Take the real part for the physical signal.
6. Keep amplitude and phase as separate interpretations.

Let $z=3+4i$. Its modulus is $|z|=\sqrt{3^2+4^2}=5$ and its argument is $\phi=\tan^{-1}(4/3)$. Hence $z=5e^{i\phi}$. A real oscillation represented by this phasor is $x(t)=\Re(ze^{i\omega t})=5\cos(\omega t+\phi)$. The amplitude is $5$; the phase is approximately $0.927$ rad.

模長給振幅，辯角給相位。因為 $\tan\phi=4/3$ 且位於第一象限，$\phi\approx0.927\,\mathrm{rad}$。取實部後得到實際訊號。

### Solution 5 — Fourier series of a simple ramp

1. Use odd symmetry to eliminate cosine coefficients.
2. Write the sine-coefficient integral with the chosen convention.
3. Integrate by parts and evaluate the endpoint term.
4. State the resulting coefficient for general n.
5. Assemble the Fourier series on the open interval.
6. Check the midpoint limit at the discontinuous endpoints.

For $f(x)=x$ on $(-\pi,\pi)$ with periodic extension, odd symmetry gives $a_0=a_n=0$. The sine coefficient is $b_n=(1/\pi)\int_{-\pi}^{\pi}x\sin(nx)\,dx=2(-1)^{n+1}/n$. Therefore $x=2\sum_{n=1}^{\infty}(-1)^{n+1}\sin(nx)/n$ for $-\pi<x<\pi$. The $1/n$ decay reflects the jump in the periodic extension at the endpoints.

奇函數只留下正弦項。分部積分可得係數 $2(-1)^{n+1}/n$。週期延拓在端點有跳躍，故係數只按 $1/n$ 衰減；端點處的級數收斂到左右極限平均值 $0$。

### Solution 6 — Laplace transform with initial data

1. Transform the differential equation term by term.
2. Insert y(0) into the derivative transform.
3. Solve the algebraic equation for Y(s).
4. Factor the denominator and split partial fractions.
5. Invert each standard transform.
6. Check the initial value and steady-state limit.

Solve $y'+y=1$, $y(0)=0$. Transformation gives $sY-y(0)+Y=1/s$, so $Y=1/[s(s+1)]$. Partial fractions give $Y=1/s-1/(s+1)$. Inverting yields $y=1-e^{-t}$. This satisfies the initial value and approaches the steady state $1$.

一階導數的變換項是 $sY-y(0)$。初值為零後解出 $Y$，部分分式反變換得到指數響應。代回方程可驗證平衡值與起始值。

### Solution 7 — Power-series solution

1. Assume a power series about x=0.
2. Differentiate the series twice and align powers.
3. Match coefficients of each power of x.
4. Separate the even and odd coefficient chains.
5. Recognize their factorial denominators.
6. Compare the sums with cosine and sine.

For $y''+y=0$, set $y=\sum_{n=0}^{\infty}a_nx^n$. Since $y''=\sum_{n=0}^{\infty}(n+2)(n+1)a_{n+2}x^n$, matching coefficients gives $a_{n+2}=-a_n/[(n+2)(n+1)]$. Thus $a_2=-a_0/2!$, $a_4=a_0/4!$, and $a_3=-a_1/3!$. The even and odd branches sum to $a_0\cos x+a_1\sin x$.

把 $y''$ 的冪次重新編號後與 $y$ 比較係數，得到二階遞迴。偶數項依賴 $a_0$，奇數項依賴 $a_1$，與二階方程需要兩個初始資料一致。

### Solution 8 — Heat equation on a fixed rod

1. Separate the product X(x)T(t).
2. Apply zero-temperature endpoint conditions to X.
3. Select the first allowed eigenmode matching the initial shape.
4. Solve the time equation for that eigenvalue.
5. Multiply the spatial and temporal factors.
6. Verify both boundaries and the initial profile.

Solve $u_t=\alpha u_{xx}$ for $0<x<L$, $u(0,t)=u(L,t)=0$, with $u(x,0)=\sin(\pi x/L)$. The initial profile is already the first eigenmode. Separation gives $X=\sin(\pi x/L)$ and $T=e^{-\alpha\pi^2t/L^2}$. Therefore $u=\sin(\pi x/L)e^{-\alpha\pi^2t/L^2}$. Its decay time is $L^2/(\alpha\pi^2)$.

初始條件正好是一個本徵模態，不需疊加其他項。空間形狀不變，振幅按指數衰減。$\alpha t/L^2$ 無量綱，符合方程尺度。

### Solution 9 — Direction field and equilibrium

1. Set the right-hand side to zero to locate equilibria.
2. Determine the sign of the slope between equilibria.
3. Infer the direction of trajectories in each interval.
4. Separate variables for an explicit solution.
5. Use initial data to fix the integration constant.
6. Compare the explicit trajectory with the direction field.

For $y'=y(1-y)$, equilibria satisfy $y(1-y)=0$, so $y=0$ and $y=1$. For $0<y<1$, the slope is positive; for $y<0$ or $y>1$, it is negative. The direction field therefore shows that solutions starting between $0$ and $1$ rise toward $1$. Separation gives $\ln|y/(1-y)|=t+C$, so $y=1/(1+Ae^{-t})$ for initial data in that interval.

先找斜率為零的位置，再按區間判斷增減方向。方向場指出 $0<y<1$ 的軌跡上升並趨近 $1$。分離變數求出的 logistic 解與定性分析一致。

### Solution 10 — Complex exponential response

1. Represent the cosine forcing by a complex exponential.
2. Assume a steady response at the forcing frequency.
3. Replace each second derivative by multiplication by -omega squared.
4. Solve the algebraic amplitude equation away from resonance.
5. Take the real part of the complex response.
6. Treat resonance separately because the steady denominator vanishes.

Consider $x''+\omega_0^2x=F_0\cos\omega t$ away from resonance. Use a complex trial $x=\Re(Ze^{i\omega t})$ and represent forcing as $F_0e^{i\omega t}$. Substitution gives $(\omega_0^2-\omega^2)Z=F_0$, so $Z=F_0/(\omega_0^2-\omega^2)$. The real solution is $x=F_0\cos\omega t/(\omega_0^2-\omega^2)$. At $\omega=\omega_0$, this steady-state formula fails and a secular term is required.

以複指數代入後，二階微分只乘上 $-\omega^2$。遠離共振時可解出穩態振幅；共振時分母為零，不能使用此解，需另求含時間增長項的特解。

## Course-specific diagrams | 課程專屬圖示

### Diagram 1 — From physical balance to an ODE solution

```mermaid
graph TD
    A[Physical system: capacitor R in ohms, C in farads] --> B[Kirchhoff balance: RC dV/dt + V = 0]
    B --> C[Initial condition: V at t = 0 is V0 volts]
    C --> D[Separate variables and integrate]
    D --> E[Voltage V = V0 exp of minus t over RC]
    E --> F[Check time constant RC in seconds]
    F --> G[Compare predicted decay with measured volts]
```

### Diagram 2 — Modal states of the fixed-end heat equation

```mermaid
stateDiagram-v2
    [*] --> InitialProfile: specify u(x,0) in kelvin
    InitialProfile --> Mode1: project onto sin(pi x/L)
    InitialProfile --> HigherModes: project onto sin(n pi x/L)
    Mode1 --> DecayedMode1: exp(-alpha pi^2 t/L^2)
    HigherModes --> DecayedHigherModes: exp(-alpha n^2 pi^2 t/L^2)
    DecayedMode1 --> TemperatureField: sum surviving spatial modes
    DecayedHigherModes --> TemperatureField
    TemperatureField --> [*]: fixed endpoint temperatures
```

### Diagram 3 — Choose a method for an ODE

```mermaid
flowchart TD
    A[Write ODE with units and data] --> B{Linear with constant coefficients?}
    B -->|Yes| C{Initial data on t greater than or equal to zero?}
    B -->|No| D{Separable or standard first order form?}
    C -->|Yes| E[Laplace transform keeps initial values]
    C -->|No, periodic forcing or modes| F[Fourier representation]
    D -->|Yes| G[Separate or use integrating factor]
    D -->|No| H[Try local power series or numerical IVP]
    E --> I[Invert and verify initial conditions]
    F --> J[Check interval and boundary conditions]
    G --> K[Substitute into original ODE]
    H --> L[Check convergence or step-size error]
```

### Diagram 4 — ODE solution families and their physical meaning

```mermaid
classDiagram
    class FirstOrderLinear {
      yprime_plus_Py_equals_Q
      integratingFactor()
      output: one initial datum
    }
    class SeparableEquation {
      dy_dt_equals_g_y_h_t
      separateVariables()
      output: implicitOrExplicitCurve
    }
    class ConstantCoefficientSecondOrder {
      characteristicPolynomial()
      rootsSetDecayAndFrequency()
      output: two constants from data
    }
    class PowerSeriesEquation {
      coefficientRecurrence()
      convergenceRadius()
      output: localAnalyticSolution
    }
    FirstOrderLinear <|-- SeparableEquation : special case
    ConstantCoefficientSecondOrder ..> PowerSeriesEquation : same equation may admit both
```

### Diagram 5 — Laplace workflow for a measured initial-value system

```mermaid
sequenceDiagram
    participant P as Physicist
    participant S as System with initial state y0
    participant L as Laplace-domain algebra
    participant V as Verification
    P->>S: Define coefficients, forcing, and y(0)
    S->>L: Transform derivatives and include initial-value terms
    L->>P: Solve algebraic equation for Y(s)
    P->>L: Factor denominator and perform partial fractions
    L->>V: Invert to time-domain y(t)
    V->>S: Check original ODE and initial data
    V-->>P: Accept only if units and residual agree
```

## Historical anchors and attribution | 歷史脈絡

Leonhard Euler's *Introductio in analysin infinitorum* appeared in 1748 and formalized power-series and exponential methods used throughout this course. Joseph Fourier's *Théorie analytique de la chaleur* appeared in 1822 and developed trigonometric expansions for heat conduction. Laplace's *Théorie analytique des probabilités* appeared in 1812; Laplace-transform methods later became a standard tool for linear initial-value problems. Frobenius published his series method for differential equations in 1873. These dates identify historical contributions; the course's current scope is defined by HKUST's own syllabus. [1] [3] [4]

本課的歷史線索有助辨認方法源流，但學習重點是會推導、會使用並知道適用條件。Fourier 級數、Laplace 變換與 Frobenius 級數解處理的是不同型態的資料與區域，不能互相無條件替代。

## Study sequence and self-checks | 建議研習順序與自我檢查

1. Review algebra, derivatives, integrals, complex arithmetic, and the chain rule before starting. These are prerequisites for interpreting the official topic list. [1]
2. Begin with exponential and second-order ODE models. For every model, state the unknown, independent variable, units, sign convention, and data.
3. Study complex numbers and phasors before Fourier analysis. Verify Euler's formula numerically for several angles and distinguish real signal from complex representation.
4. Derive Fourier coefficients by orthogonality rather than copying a table. Check symmetry, periodic extension, endpoint limits, and coefficient decay.
5. Use Laplace transforms on initial-value problems. Keep every initial term visible until the transformed algebra is solved.
6. Derive a power-series recurrence by matching coefficients. State the expansion point and discuss the nearest singularity that may limit convergence.
7. For the simple PDE, separate variables only after writing the boundary and initial conditions. Confirm each mode satisfies the boundary values.
8. Use Python or a calculator to compare a solution with numerical integration. Report units and verify the residual, not just the plot.

**Suggested reference text:** Mary L. Boas, *Mathematical Methods in the Physical Sciences*, 3rd edition. The official syllabus names this text as required reading. [1]

## References

[1]: https://physics.hkust.edu.hk/sites/default/files/course%20outlines%20202511/PHYS2124_syllabus.pdf "HKUST PHYS2124 syllabus"
[2]: https://physics.hkust.edu.hk/phys-2124-mathematical-methods-physics-1 "HKUST PHYS 2124 course page"
[3]: https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/pages/syllabus/ "MIT OpenCourseWare 18.02SC syllabus"
[4]: https://dlmf.nist.gov/ "NIST Digital Library of Mathematical Functions"
