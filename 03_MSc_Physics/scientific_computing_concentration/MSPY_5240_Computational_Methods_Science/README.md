# MSPY 5240 — Computational Methods in Science 科學計算方法

## 課程定位 Course Orientation

本課程討論如何把連續的物理與數學問題，轉化為有限、可執行、可驗證的計算程序。核心不是背誦軟件指令，而是理解離散化引入的截斷誤差、浮點運算造成的捨入誤差、演算法的穩定性與收斂速度，以及計算成本隨問題規模增長的方式。求根、線性方程、插值、數值積分、常微分與偏微分方程、快速傅里葉變換和蒙特卡洛方法，看似分散，其實都圍繞同一問題：如何在有限精度與有限時間內，得到誤差可控制的近似解。

This course examines how continuous problems in physics and mathematics are converted into finite, executable, and verifiable computational procedures. Its centre is not memorising software commands, but understanding truncation error from discretisation, round-off error from floating-point arithmetic, algorithmic stability and convergence rates, and the growth of computational cost with problem size. Root finding, linear equations, interpolation, numerical integration, ordinary and partial differential equations, the fast Fourier transform, and Monte Carlo methods may look separate, yet they all address the same question: how to obtain an approximation with controlled error using finite precision and finite time.

原有教材提到的偏微分方程求解器、蒙特卡洛、高性能計算、守恆律、對稱性與誤差分析，在本章會被放回正確的數值分析框架。守恆與對稱不只是物理口號，它們可指導離散格式的設計，例如守恆型差分、辛積分器與譜方法；實驗或觀測則提供驗證，但數值解首先必須通過收斂性、殘差與守恆量等內部檢查，否則與數據吻合也可能只是誤差互相抵消。

Topics mentioned in the original material—partial differential equation solvers, Monte Carlo, high-performance computing, conservation laws, symmetry, and error analysis—are placed here in their proper numerical-analysis framework. Conservation and symmetry are not merely physical slogans; they can guide discretisation design, as in conservative differences, symplectic integrators, and spectral methods. Experiments and observations provide validation, but a numerical solution must first pass internal checks of convergence, residuals, and conserved quantities, because agreement with data could otherwise result from cancelling errors.

## 雙語關鍵概念表 Bilingual Key Concepts Table

| English | 中文 | Meaning | 意義 |
|---|---|---|---|
| truncation error | 截斷誤差 | error from replacing a limit by finite steps | 以有限步取代極限造成的誤差 |
| round-off error | 捨入誤差 | error from finite floating-point representation | 有限浮點表示造成的誤差 |
| machine epsilon | 機器精度 | spacing of floating numbers near one | 一附近浮點數的間距 |
| condition number | 條件數 | sensitivity of output to input perturbation | 輸出對輸入擾動的敏感度 |
| stability | 穩定性 | errors do not grow unacceptably | 誤差不被不可接受地放大 |
| convergence order | 收斂階 | error scaling as step size decreases | 誤差隨步長縮小的冪次 |
| bisection | 二分法 | bracket halving for a sign change | 利用符號變化反覆 halving 區間 |
| Newton iteration | 牛頓迭代 | tangent-line root update | 以切線更新根的近似 |
| secant method | 割線法 | derivative-free two-point update | 不用導數的兩點更新 |
| Gaussian elimination | 高斯消元 | triangular reduction of linear systems | 把線性系統化為三角形式 |
| LU factorisation | LU 分解 | product of lower and upper triangular matrices | 下三角與上三角矩陣乘積 |
| pivoting | 主元選取 | row or column exchanges for stability | 交換行列以改善穩定性 |
| iterative solver | 迭代求解器 | successive approximation to a solution | 逐步逼近解的方法 |
| conjugate gradient | 共軛梯度法 | Krylov method for symmetric positive definite systems | 對稱正定系統的 Krylov 方法 |
| interpolation | 插值 | polynomial or spline through data points | 以多項式或樣條穿過數據點 |
| spline | 樣條 | piecewise polynomial with smoothness conditions | 帶光滑條件的分段多項式 |
| Runge phenomenon | 龍格現象 | oscillation of high-degree equispaced interpolation | 等距高次插值的振盪 |
| quadrature | 數值求積 | weighted sum approximating an integral | 以加權和近似積分 |
| Simpson rule | 辛普森法則 | quadratic-panel integration rule | 以二次曲線面板積分 |
| adaptive quadrature | 自適應求積 | refine where local error is large | 在局部誤差大處加密 |
| Euler method | 歐拉法 | first-order explicit ODE step | 一階顯式常微分步進 |
| Runge–Kutta method | 龍格—庫塔法 | multi-stage ODE integration | 多階段常微分積分 |
| stiffness | 剛性 | widely separated decay time scales | 衰減時間尺度相差懸殊 |
| finite difference | 有限差分 | derivatives from grid values | 由格點值近似導數 |
| finite element | 有限元 | weak form on local basis functions | 局部基函數上的弱形式 |
| spectral method | 譜方法 | global smooth basis expansion | 全域光滑基底展開 |
| CFL condition | CFL 條件 | time step limited by wave crossing a cell | 時間步受波穿越格點限制 |
| discrete Fourier transform | 離散傅里葉變換 | frequency components of sampled data | 採樣數據的頻率分量 |
| aliasing | 混疊 | high frequencies masquerading as low ones | 高頻偽裝成低頻 |
| Monte Carlo | 蒙特卡洛 | estimation by random sampling | 以隨機抽樣估計量 |
| residual | 殘差 | how well an approximate solution satisfies equations | 近似解滿足方程的程度 |
| Richardson extrapolation | 理查森外推 | cancel leading error using two resolutions | 用兩種解析度消去主誤差 |

## 五個核心心智模型 Five Core Mental Models

### 心智模型一：離散化是受控近似 Mental Model 1: Discretisation Is Controlled Approximation

把導數換成差商、把積分換成加權和、把函數換成格點值，必然丟失資訊。專家不會只問「答案是多少」，而會同時問步長減半時答案如何改變、主誤差項是甚麼階、以及目標量需要多高精度。若誤差約為 $Ch^p$，把 $h$ 減半可使誤差約縮小 $2^p$ 倍，但計算量通常增加，且捨入誤差可能在步長過小時反過來主導。

Replacing derivatives by difference quotients, integrals by weighted sums, and functions by grid values necessarily discards information. An expert does not ask only, “What is the answer?” but also how it changes when the step is halved, what order the leading error term has, and how much accuracy the target quantity requires. If the error is approximately $Ch^p$, halving $h$ reduces it by about $2^p$, but the work usually rises, and round-off can instead dominate when the step becomes too small.

$$E(h)\approx C_{\mathrm{tr}}h^p+\frac{C_{\mathrm{ro}}\varepsilon}{h^q}$$

上式提醒我們，總誤差常呈 U 形：左邊步長太大時截斷誤差大，右邊步長太小時差分中的相消與捨入被放大。最優步長不是越小越好，而是令兩類誤差平衡；這也是為何雙精度下的一階前向差分，最佳步長常在 $\sqrt{\varepsilon}\approx1.5\times10^{-8}$ 附近，而中央差分常在 $\varepsilon^{1/3}$ 附近。

The expression above shows why total error is often U-shaped: truncation dominates for large steps, whereas cancellation and round-off are amplified in differences for very small steps. The optimal step is not the smallest possible one, but the one balancing the two error sources; this is why a first-order forward difference in double precision often works best near $\sqrt{\varepsilon}\approx1.5\times10^{-8}$, while a central difference often prefers a step near $\varepsilon^{1/3}$.

### 心智模型二：條件、穩定與收斂是三件事 Mental Model 2: Conditioning, Stability, and Convergence Are Distinct

問題本身的條件數描述輸入小擾動會造成多大輸出變化；演算法穩定性描述計算過程是否額外放大誤差；收斂性則描述離散解在步長趨零時是否趨向真解。病態問題即使使用完美演算法也敏感，穩定演算法也不能挽救錯誤模型，而形式上收斂的格式若時間步違反穩定限制，實際計算仍會爆發。

The condition number of a problem describes how much a small input perturbation changes the output; algorithmic stability describes whether the computation additionally amplifies errors; convergence describes whether the discrete solution approaches the true solution as the step tends to zero. An ill-conditioned problem remains sensitive even with a perfect algorithm, a stable algorithm cannot rescue a wrong model, and a formally convergent scheme can still blow up in practice if its time step violates a stability restriction.

### 心智模型三：結構應被保留 Mental Model 3: Preserve Structure

守恆律、對稱性、正定性、稀疏性與週期性不是裝飾，而是可利用的結構。守恆型格式保證離散總量只經邊界改變，辛積分器長期保持哈密頓系統的幾何性質，共軛梯度利用對稱正定性，快速傅里葉變換利用週期與對稱把複雜度降至 $O(N\log N)$。忽略結構往往同時損失精度、速度與物理可信度。

Conservation laws, symmetry, positive definiteness, sparsity, and periodicity are not decoration; they are usable structure. Conservative schemes ensure that a discrete total changes only through boundaries, symplectic integrators preserve the geometry of Hamiltonian systems over long times, conjugate gradients exploit symmetric positive definiteness, and the fast Fourier transform uses periodicity and symmetry to reduce complexity to $O(N\log N)$. Ignoring structure often sacrifices accuracy, speed, and physical credibility at once.

### 心智模型四：局部誤差與全域誤差不同 Mental Model 4: Local and Global Errors Differ

一步的截斷誤差是局部的，經過許多步累積、傳播甚至放大後，才形成最終的全域誤差。歐拉法每步局部截斷誤差為 $O(h^2)$，但固定區間上約有 $1/h$ 步，所以全域誤差通常為 $O(h)$。理解這一點，才能正確解讀方法階數，並知道自適應步長控制的是估計局部誤差，而非直接保證最終量。

The truncation error in one step is local; only after accumulation, propagation, and possible amplification over many steps does it become the final global error. Euler's method has local truncation error $O(h^2)$ per step, but a fixed interval contains about $1/h$ steps, so its global error is usually $O(h)$. Understanding this distinction is essential for interpreting method order and for recognising that adaptive step control regulates an estimated local error, not directly the final quantity.

### 心智模型五：驗證先於相信 Mental Model 5: Verification Before Belief

可信計算需要多層檢查：用已知解析解測試、用不同步長做收斂研究、監測殘差與守恆量、改變演算法交叉核對，並檢查極限情形。與實驗比較屬於確認模型是否描述現實；驗證則先問程式是否正確求解了所寫的方程。兩者混淆，會把程式錯誤誤認成新物理，或把模型缺陷用調參掩蓋。

Trustworthy computation requires layered checks: test against known analytical solutions, perform convergence studies at different step sizes, monitor residuals and conserved quantities, cross-check with a different algorithm, and examine limiting cases. Comparison with experiment validates whether the model describes reality; verification first asks whether the program correctly solves the equations as written. Confusing the two can turn a coding error into apparent new physics, or hide a model defect behind parameter tuning.

```mermaid
flowchart TD
    A[Physical model 物理模型] --> B[Discretisation 離散化]
    B --> C[Algorithm 演算法]
    C --> D[Solution 近似解]
    D --> E{Checks 檢查}
    E -->|residual 殘差| C
    E -->|refinement 加密| B
    E -->|conservation 守恆| A
    E -->|pass 通過| F[Interpretation 詮釋]
```

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：直接法對迭代法 Fundamental Disagreement 1: Direct versus Iterative Solvers

支持直接法的最強論點是可預測性：對中小型稠密系統，帶主元的 LU 分解能在有限步內給出小殘差解，並可重用分解處理多個右端項；當矩陣病態或需要可靠誤差診斷時，這種確定性尤其有價值。反對者指出，三維偏微分方程離散後矩陣巨大且稀疏，直接分解會產生大量填充，記憶體與時間成本可能遠超迭代法。

The strongest argument for direct methods is predictability: for small and medium dense systems, LU factorisation with pivoting gives a small-residual solution in finitely many steps, and the factorisation can be reused for many right-hand sides; this determinism is especially valuable for ill-conditioned matrices or reliable error diagnosis. Opponents note that matrices from three-dimensional partial differential equations are huge and sparse, and direct factorisation creates extensive fill-in, so memory and time costs can far exceed those of iterative methods.

支持迭代法的最強論點是可擴展性：共軛梯度、GMRES 與多重網格法只需矩陣—向量乘積，能利用稀疏性與預條件子，在容差足夠時提前停止。反對者則強調收斂依賴譜分佈與預條件品質，壞情況下可能停滯，且停止準則若只看殘差，未必保證解誤差小。實務共識不是選邊站，而是按規模、稀疏結構、條件與多右端需求選擇。

The strongest argument for iterative methods is scalability: conjugate gradients, GMRES, and multigrid need only matrix–vector products, exploit sparsity and preconditioners, and can stop early once tolerance is met. Opponents emphasise that convergence depends on the spectrum and preconditioner quality, may stagnate in bad cases, and a residual-based stopping rule need not guarantee small solution error. Practical consensus is not tribal; the choice follows size, sparsity, conditioning, and the number of right-hand sides.

### 根本分歧二：高階精度對穩健低階 Fundamental Disagreement 2: High Order versus Robust Low Order

支持高階方法的最強論點是效率：對光滑解，譜方法與高階 Runge–Kutta 能以較少自由度達到極高精度，長期波傳播的相位誤差也較小。反對者指出，衝擊波、邊界層與不連續係數會破壞光滑假設，高階多項式可能產生 Gibbs 振盪，格式設計與穩定限制亦更複雜。

The strongest argument for high-order methods is efficiency: for smooth solutions, spectral methods and high-order Runge–Kutta schemes reach very high accuracy with fewer degrees of freedom and smaller phase error in long-time wave propagation. Opponents point out that shocks, boundary layers, and discontinuous coefficients violate smoothness assumptions, high-degree polynomials can produce Gibbs oscillations, and scheme design and stability restrictions become more complex.

支持低階穩健方法的最強論點是單調性與守恆：迎風格式、限制器與有限體積法可在粗網格上保持正值、不產生非物理振盪，並清楚處理通量。反對者認為低階方法的數值擴散會抹平尖峰與渦旋，為達同等精度需極細網格。成熟做法常是混合的：光滑區高階、間斷附近降階或加限制器。

The strongest argument for robust low-order methods is monotonicity and conservation: upwind schemes, limiters, and finite-volume methods preserve positivity on coarse grids, avoid nonphysical oscillations, and handle fluxes clearly. Opponents argue that numerical diffusion in low-order methods smears peaks and vortices, requiring extremely fine grids for equal accuracy. Mature practice is often hybrid: high order in smooth regions, order reduction or limiting near discontinuities.

### 根本分歧三：確定性求積對蒙特卡洛 Fundamental Disagreement 3: Deterministic Quadrature versus Monte Carlo

支持確定性方法的論點是，在低維光滑問題中，Gauss 求積與自適應 Simpson 能以很少函數評估達到近機器精度，且誤差估計可靠。反對者指出，維度升高時張量積網格點數指數增長，奇異或不連續被積函數也會令高階公式失效，此即維度災難。

The argument for deterministic methods is that, for low-dimensional smooth problems, Gauss quadrature and adaptive Simpson reach near machine precision with few function evaluations and reliable error estimates. Opponents note that tensor-product grids grow exponentially with dimension, and singular or discontinuous integrands can defeat high-order rules—the curse of dimensionality.

支持蒙特卡洛的最強論點是其誤差約以 $N^{-1/2}$ 下降，形式上不依賴維度，且天然適合複雜幾何與並行抽樣。反對者強調 $N^{-1/2}$ 很慢，要多一位小數約需百倍樣本，且方差可能巨大或無窮，隨機誤差也使重現與除錯更困難。方差縮減、重要性抽樣與準蒙特卡洛正是兩派之間的橋樑。

The strongest argument for Monte Carlo is that its error decreases roughly as $N^{-1/2}$, formally independent of dimension, and it naturally suits complex geometry and parallel sampling. Opponents stress that $N^{-1/2}$ is slow—one extra decimal digit needs about one hundred times more samples—and variance may be huge or infinite, while randomness complicates reproducibility and debugging. Variance reduction, importance sampling, and quasi-Monte Carlo form the bridge between the camps.

```mermaid
mindmap
  root((Solver choice 求解選擇))
    Direct 直接法
      Predictable 可預測
      Fill-in 填充
    Iterative 迭代法
      Sparse 稀疏
      Preconditioner 預條件
    High order 高階
      Smooth 光滑
      Oscillation 振盪
    Monte Carlo 蒙特卡洛
      High dimension 高維
      Slow convergence 慢收斂
```

## 十個深度問題 Ten Deep Questions

1. 為甚麼步長不斷減小，最終反而使數值導數更差？請區分截斷與捨入。
   Why does continually reducing the step eventually make a numerical derivative worse? Distinguish truncation from round-off.
2. 殘差很小為甚麼不保證解誤差很小？條件數如何介入？
   Why does a small residual not guarantee a small solution error? How does the condition number enter?
3. 牛頓法二次收斂需要哪些條件，初值太遠時會發生甚麼？
   What conditions give Newton iteration quadratic convergence, and what happens from a poor starting value?
4. 為甚麼等距高次插值可能發散，而分段三次樣條較穩定？
   Why can high-degree equispaced interpolation diverge while piecewise cubic splines are more stable?
5. Simpson 法則用二次多項式，為甚麼對三次多項式仍精確？
   Why is Simpson's rule, based on quadratics, still exact for cubic polynomials?
6. 顯式歐拉法解衰減方程時，步長如何同時影響精度與穩定性？
   For explicit Euler applied to decay, how does step size affect both accuracy and stability?
7. 剛性問題為甚麼常需要隱式方法，即使解本身變化緩慢？
   Why do stiff problems often need implicit methods even when the solution itself varies slowly?
8. 熱方程顯式格式的 $r\le 1/2$ 限制從何而來，與波方程 CFL 有何不同？
   Where does the $r\le 1/2$ restriction for explicit heat-equation schemes come from, and how does it differ from the wave-equation CFL condition?
9. 採樣率不足時，FFT 峰值為甚麼會出現在錯誤頻率？
   When sampling is too slow, why can an FFT peak appear at the wrong frequency?
10. 蒙特卡洛誤差不依賴維度這句話，隱藏了甚麼關於方差的假設？
    What assumption about variance is hidden in the claim that Monte Carlo error is dimension-independent?

## Deep Dive 1：求根與線性方程 Deep Dive 1: Root Finding and Linear Systems

二分法要求連續函數在區間兩端異號，每步把不確定區間減半，因此保證性強但只是一階線性收斂。牛頓法利用切線，在單根附近且導數不為零、初值夠近時二次收斂，但可能跳出定義域、循環或被小導數放大。割線法以差商代替導數，收斂階約 $1.618$，每步只需一次新函數評估；實務上常把括區間保護與快速迭代結合，例如 Brent 方法。

Bisection requires a continuous function with opposite signs at the interval ends and halves the uncertainty interval each step, so it is highly reliable but only linearly convergent. Newton's method uses tangent lines and converges quadratically near a simple root when the derivative is nonzero and the start is close enough, but it can leave the domain, cycle, or be amplified by a small derivative. The secant method replaces the derivative by a difference quotient, has convergence order about $1.618$, and needs one new function evaluation per step; in practice, bracketing safeguards are often combined with fast iteration, as in Brent's method.

$$x_{n+1}=x_n-\frac{f(x_n)}{f'(x_n)},\qquad e_{n+1}\approx \frac{f''(x_*)}{2f'(x_*)}e_n^2$$

線性系統 $Ax=b$ 的核心不是求逆矩陣，而是分解。帶部分主元的 LU 分解把消元過程保存下來，之後每個新右端只需前代與回代；Cholesky 分解適用於對稱正定矩陣，成本約為一般 LU 的一半。顯式形成 $A^{-1}$ 通常更慢、更不穩定，也破壞稀疏性，因此專業軟件幾乎總是「分解後求解」，而非「求逆後相乘」。

The core of solving $Ax=b$ is factorisation, not matrix inversion. LU factorisation with partial pivoting stores the elimination process, after which each new right-hand side needs only forward and back substitution; Cholesky factorisation applies to symmetric positive definite matrices at about half the cost of general LU. Explicitly forming $A^{-1}$ is usually slower, less stable, and destroys sparsity, so professional software almost always factorises and solves rather than inverts and multiplies.

$$\kappa(A)=\|A\|\,\|A^{-1}\|,\qquad \frac{\|\delta x\|}{\|x\|}\lesssim \kappa(A)\frac{\|\delta b\|}{\|b\|}$$

條件數把「問題敏感」量化：若 $\kappa(A)\approx10^{12}$，雙精度約十六位十進制數字中，可能只剩約四位可信。迭代精化、預條件與縮放可以改善演算法表現，卻不能消除數據本身的不確定性。報告解時應同時報告殘差、條件估計與所用範數，否則單一小殘差會給人虛假安全感。

The condition number quantifies problem sensitivity: if $\kappa(A)\approx10^{12}$, only about four of double precision's roughly sixteen decimal digits may remain trustworthy. Iterative refinement, preconditioning, and scaling can improve algorithmic performance but cannot remove uncertainty in the data itself. A reported solution should include the residual, a condition estimate, and the norm used; otherwise a single small residual gives false security.

```mermaid
flowchart LR
    A[Root problem 求根] --> B{Bracket? 有括區間?}
    B -->|yes 是| C[Brent / bisection]
    B -->|no 否| D{Derivative? 有導數?}
    D -->|yes 是| E[Newton 牛頓]
    D -->|no 否| F[Secant 割線]
    C --> G[Check residual 檢查殘差]
    E --> G
    F --> G
```

## Deep Dive 2：插值與數值積分 Deep Dive 2: Interpolation and Numerical Integration

插值的危險在於「穿過所有點」不等於「在點之間正確」。等距節點的高次多項式在區間邊緣劇烈振盪，即 Runge 現象；Chebyshev 節點把點向端點加密，可大幅抑制振盪。分段線性插值穩健但導數不連續，三次樣條以二階導數連續換取光滑外觀，適合繪圖與求導，但對帶噪聲數據應改用平滑或最小二乘，而非強迫穿過每點。

The danger of interpolation is that passing through every point does not imply correctness between points. High-degree polynomials on equispaced nodes oscillate violently near interval ends—the Runge phenomenon—whereas Chebyshev nodes cluster points toward the ends and greatly suppress oscillation. Piecewise linear interpolation is robust but has discontinuous derivatives; cubic splines trade second-derivative continuity for smoothness and suit plotting and differentiation, while noisy data call for smoothing or least squares rather than forcing a curve through every point.

數值積分把積分寫成節點值加權和，權重由要求公式對某次多項式精確而決定。梯形法則二階、Simpson 四階、Gauss 求積以最優節點在 $n$ 點達到 $2n-1$ 次精確。週期光滑函數是例外中的驚喜：梯形法則可呈譜精度，因為端點誤差項互相抵消。奇異點附近則應變換變量、分割區間或使用自適應策略，而非盲目增加等距點。

Numerical integration writes an integral as a weighted sum of nodal values, with weights determined by requiring exactness for polynomials up to some degree. The trapezoidal rule is second order, Simpson fourth order, and Gauss quadrature uses optimal nodes so $n$ points are exact through degree $2n-1$. Smooth periodic functions are a delightful exception: the trapezoidal rule can achieve spectral accuracy because endpoint error terms cancel. Near singularities, one should transform variables, split the interval, or adapt, rather than blindly adding equispaced points.

$$\int_a^b f(x)\,dx\approx \frac{h}{3}\left[f_0+4f_1+2f_2+\cdots+4f_{n-1}+f_n\right]$$

自適應求積比較整段與兩半段估計，以差值估計局部誤差，只在需要處加密。這種「把工作花在困難處」的思想貫穿自適應網格、自適應步長與多重網格法。誤差估計本身也可能被尖峰欺騙：若函數在採樣點之間藏有窄峰，任何只看採樣值的演算法都可能完全錯過。

Adaptive quadrature compares estimates on a whole interval and its two halves, uses their difference to estimate local error, and refines only where needed. This principle of spending work where difficulty lies runs through adaptive meshes, adaptive time stepping, and multigrid. Error estimates themselves can be fooled by spikes: if a function hides a narrow peak between sample points, any algorithm seeing only sampled values may miss it entirely.

```mermaid
sequenceDiagram
    participant U as User 使用者
    participant Q as Quadrature 求積
    participant F as Function 函數
    U->>Q: interval and tolerance 區間與容差
    Q->>F: sample coarse nodes 粗節點採樣
    Q->>F: sample refined nodes 細節點採樣
    Q->>Q: compare estimates 比較估計
    alt error too large 誤差過大
        Q->>Q: split interval 分割區間
    else acceptable 可接受
        Q-->>U: value and error 值與誤差
    end
```

## Deep Dive 3：常微分方程與剛性 Deep Dive 3: Ordinary Differential Equations and Stiffness

常微分方程 $y'=f(t,y)$ 的單步法在每步用斜率估計推進。歐拉法簡單但一階且穩定域小；經典四階 Runge–Kutta 每步四次評估、全域四階，是非剛性問題的可靠基準；嵌入式 Runge–Kutta 對同時給出兩個階數的估計，以差值控制步長。步長控制需設絕對與相對容差，因為接近零的量與大尺度量不能用同一絕對標準衡量。

Single-step methods for $y'=f(t,y)$ advance using slope estimates at each step. Euler's method is simple but first order with a small stability region; classical fourth-order Runge–Kutta uses four evaluations per step and is a reliable baseline for non-stiff problems; embedded Runge–Kutta pairs give estimates of two orders whose difference controls step size. Step control needs both absolute and relative tolerances, because quantities near zero and large-scale quantities cannot be judged by one absolute standard.

$$y_{n+1}=y_n+\frac{h}{6}(k_1+2k_2+2k_3+k_4)$$

剛性來自快速衰減模態與慢速關注模態並存：顯式方法被迫用極小步長只為保持穩定，即使快模態早已消失。隱式歐拉、梯形法則與 BDF 方法每步需解非線性或線性方程，卻允許大步長。梯形法則二階且 A-穩定，但對極剛模態不衰減，可能保留振盪；L-穩定方法則把無窮剛模態壓至零。

Stiffness arises when rapidly decaying modes coexist with slow modes of interest: explicit methods are forced into tiny steps merely for stability, even after fast modes have vanished. Implicit Euler, the trapezoidal rule, and BDF methods must solve nonlinear or linear equations each step but permit large steps. The trapezoidal rule is second order and A-stable yet does not damp infinitely stiff modes and can retain oscillations; L-stable methods drive such modes to zero.

哈密頓系統提醒我們，精度不只是局部誤差。辛積分器如蛙跳法雖只二階，卻長期保持近似能量與相空間結構；高階非辛方法短期更準，長期可能系統性漂移。選擇方法時要問目標是短時軌跡、長期統計、守恆量還是定性相圖，不同目標的最優方法不同。

Hamiltonian systems remind us that accuracy is not only local error. Symplectic integrators such as leapfrog are only second order yet preserve approximate energy and phase-space structure over long times; high-order non-symplectic methods can be more accurate short term while drifting systematically long term. Method choice should ask whether the goal is a short trajectory, long-time statistics, conserved quantities, or a qualitative phase portrait, because the optimum differs by goal.

```mermaid
stateDiagram-v2
    [*] --> Estimate: slope estimates 斜率估計
    Estimate --> Accept: error within tolerance 誤差合格
    Estimate --> Reject: error too large 誤差過大
    Reject --> Estimate: smaller step 縮小步長
    Accept --> Estimate: next step 下一步
    Accept --> [*]: final time 終點
```

## Deep Dive 4：偏微分方程離散 Deep Dive 4: Discretising Partial Differential Equations

偏微分方程先按類型理解：橢圓型如 Poisson 方程描述平衡，拋物型如熱方程描述擴散，雙曲型如波與對流方程描述傳播。類型決定邊界條件、穩定限制與合適格式。有限差分在規則網格上簡單直接，有限元擅長複雜幾何與弱解，有限體積天然守恆，譜方法對光滑週期問題極準但幾何彈性低。

Partial differential equations should first be understood by type: elliptic equations such as Poisson describe equilibrium, parabolic equations such as heat describe diffusion, and hyperbolic equations such as wave and advection describe propagation. Type determines boundary conditions, stability restrictions, and suitable schemes. Finite differences are simple on regular grids, finite elements excel at complex geometry and weak solutions, finite volumes are naturally conservative, and spectral methods are extremely accurate for smooth periodic problems but geometrically inflexible.

$$u_t=\alpha u_{xx},\qquad r=\frac{\alpha\Delta t}{\Delta x^2}\le\frac12\ \text{(explicit FTCS)}$$

顯式熱方程格式的限制來自 von Neumann 穩定分析：最高頻模態每步乘上 $1-4r$，要求其絕對值不超過一，便得到 $r\le1/2$。這意味網格減半時時間步須變為四分之一，成本迅速上升；隱式格式如 Crank–Nicolson 無條件穩定且二階，但每步解三對角系統。無條件穩定不等於任意大步都準確，初始間斷仍會被抹平或振盪。

The explicit heat-scheme restriction comes from von Neumann stability analysis: the highest-frequency mode is multiplied by $1-4r$ each step, and requiring its magnitude not to exceed one gives $r\le1/2$. Halving the grid therefore quarters the time step, so cost rises rapidly; implicit schemes such as Crank–Nicolson are unconditionally stable and second order but solve a tridiagonal system each step. Unconditional stability does not mean any large step is accurate, and initial discontinuities can still be smeared or oscillate.

對流問題的核心困難是方向性：迎風格式按流向取差分，穩定但引入數值擴散；中央差分形式精度高，卻可能在對流主導時產生節點振盪。衝擊捕捉格式以限制器在光滑區保持高階、在間斷附近自動降階。判斷格式好壞不能只看形式階數，還要看守恆、單調性、邊界處理與網格收斂圖。

The central difficulty in advection is directionality: upwind schemes difference according to flow direction and are stable but introduce numerical diffusion; central differences have higher formal accuracy yet can produce nodal oscillations when advection dominates. Shock-capturing schemes use limiters to retain high order in smooth regions and reduce order automatically near discontinuities. Judging a scheme requires more than formal order: conservation, monotonicity, boundary treatment, and grid-convergence plots all matter.

```mermaid
flowchart TD
    A[PDE type 方程類型] --> B{Elliptic 橢圓}
    A --> C{Parabolic 拋物}
    A --> D{Hyperbolic 雙曲}
    B --> B1[Poisson solver 泊松求解]
    C --> C1[Implicit diffusion 隱式擴散]
    D --> D1[Upwind and CFL 迎風與 CFL]
    B1 --> E[Grid convergence 網格收斂]
    C1 --> E
    D1 --> E
```

## Deep Dive 5：FFT、蒙特卡洛與高性能計算 Deep Dive 5: FFT, Monte Carlo, and High-Performance Computing

離散傅里葉變換把 $N$ 個採樣值轉為 $N$ 個頻率係數，直接計算需 $O(N^2)$，快速傅里葉變換利用對稱與遞迴分解降至 $O(N\log N)$，改變了訊號處理、譜方法與卷積的規模上限。採樣定理要求採樣率超過最高頻率兩倍，否則高頻混疊成低頻；有限長窗口造成譜洩漏，窗函數以主瓣變寬換取旁瓣抑制。

The discrete Fourier transform converts $N$ samples into $N$ frequency coefficients; direct evaluation costs $O(N^2)$, while the fast Fourier transform uses symmetry and recursive decomposition to reach $O(N\log N)$, transforming the feasible scale of signal processing, spectral methods, and convolution. The sampling theorem requires a sampling rate above twice the highest frequency, otherwise high frequencies alias into low ones; finite windows cause spectral leakage, and window functions trade a wider main lobe for suppressed sidelobes.

$$X_k=\sum_{n=0}^{N-1}x_n e^{-2\pi i kn/N},\qquad k=0,\ldots,N-1$$

蒙特卡洛把積分或期望寫成隨機樣本平均，誤差標準差約 $\sigma/\sqrt{N}$。其力量在高維與複雜幾何，弱點在慢收斂與方差控制。重要性抽樣把樣本集中到貢獻大處，對偶變量與控制變量利用相關性消減方差，馬爾可夫鏈蒙特卡洛則從難以直接抽樣的分佈生成相關樣本，此時有效樣本數遠小於名義步數。

Monte Carlo writes an integral or expectation as an average of random samples, with error standard deviation about $\sigma/\sqrt{N}$. Its strength lies in high dimensions and complex geometry; its weakness is slow convergence and variance control. Importance sampling concentrates samples where contributions are large, antithetic and control variates use correlation to reduce variance, and Markov chain Monte Carlo generates correlated samples from distributions that are hard to sample directly, so the effective sample size can be far below the nominal step count.

高性能計算不只是買更快的機器。快取局部性決定資料重用，向量化要求連續記憶體與無分支內迴圈，並行化受 Amdahl 定律限制：串行比例決定加速上限。浮點加法不滿足結合律，並行歸約改變求和次序便改變捨入結果，因此可重現性需要固定歸約順序或接受容差內差異。先剖析瓶頸、再優化，是避免把錯誤演算法加速十倍的紀律。

High-performance computing is not merely buying a faster machine. Cache locality determines data reuse, vectorisation needs contiguous memory and branch-free inner loops, and parallel speed-up is bounded by Amdahl's law: the serial fraction caps acceleration. Floating-point addition is not associative, so parallel reduction order changes rounding; reproducibility therefore needs a fixed reduction order or acceptance of differences within tolerance. Profiling before optimising is the discipline that avoids making the wrong algorithm ten times faster.

```mermaid
graph LR
    A[Samples 採樣] --> B[FFT 快速傅里葉]
    B --> C[Spectrum 頻譜]
    A --> D[Monte Carlo 蒙特卡洛]
    D --> E[Estimate and uncertainty 估計與不確定度]
    C --> F[Decision 決策]
    E --> F
```

誤差分析最終要落到決策：若工程或物理結論在容差、網格與演算法改變下保持不變，結論才穩健。敏感性分析指出哪些參數主導不確定性，不確定性量化把輸入分佈傳播到輸出。把單一數字改為「值加誤差棒加假設」，是科學計算成熟度的標誌。

Error analysis must finally serve decisions: a physical or engineering conclusion is robust only if it survives changes in tolerance, grid, and algorithm. Sensitivity analysis identifies which parameters dominate uncertainty, and uncertainty quantification propagates input distributions to outputs. Replacing a single number by a value with error bars and stated assumptions is a mark of maturity in scientific computing.

```mermaid
journey
    title Computation workflow 計算流程
    section Model 模型
      Define equations 定義方程: 5: Scientist
      Set tolerance 設定容差: 4: Scientist
    section Solve 求解
      Discretise 離散化: 4: Computer
      Iterate 迭代: 3: Computer
    section Verify 驗證
      Refine grid 加密網格: 5: Scientist
      Report uncertainty 報告不確定度: 5: Scientist
```

## 十道詳解 Ten Worked Solutions

### 詳解 1：牛頓法求平方根 Solution 1: Newton Iteration for a Square Root

求 $\sqrt2$ 即解 $f(x)=x^2-2=0$，牛頓更新為 $x_{n+1}=(x_n+2/x_n)/2$。取 $x_0=1.5$，得 $x_1=(1.5+1.333333)/2=1.416667$，再得 $x_2=(1.416667+1.411765)/2=1.414216$，與真值 $1.414214$ 相差約 $2\times10^{-6}$。誤差由約 $8.6\times10^{-2}$ 到 $2.5\times10^{-3}$ 再到 $2\times10^{-6}$，呈現近似平方縮小，這正是二次收斂的可見簽名；停止準則應同時看步長變化與殘差 $x^2-2$。

Finding $\sqrt2$ means solving $f(x)=x^2-2=0$, with Newton update $x_{n+1}=(x_n+2/x_n)/2$. From $x_0=1.5$, we get $x_1=(1.5+1.333333)/2=1.416667$ and then $x_2=(1.416667+1.411765)/2=1.414216$, about $2\times10^{-6}$ from the true value $1.414214$. The error falls from about $8.6\times10^{-2}$ to $2.5\times10^{-3}$ to $2\times10^{-6}$, approximately squaring each time—the visible signature of quadratic convergence; stopping criteria should examine both step change and residual $x^2-2$.

### 詳解 2：二分法需要多少步 Solution 2: How Many Bisection Steps?

初始區間寬度為 $1$，每步減半，$n$ 步後寬度為 $2^{-n}$。要求寬度小於 $10^{-6}$，需 $2^n>10^6$，即 $n>\log_2(10^6)\approx19.93$，故需 $20$ 步，此時寬度 $2^{-20}\approx9.54\times10^{-7}$。二分法慢但保證可預測；若函數評估昂貴，二十次評估的成本要在選方法前計入，而不能只比較漸近階數。

With initial interval width $1$ halved each step, the width after $n$ steps is $2^{-n}$. Requiring width below $10^{-6}$ needs $2^n>10^6$, that is $n>\log_2(10^6)\approx19.93$, so $20$ steps suffice, giving width $2^{-20}\approx9.54\times10^{-7}$. Bisection is slow but predictably guaranteed; if function evaluations are expensive, the cost of twenty evaluations must be counted before choosing a method, rather than comparing asymptotic orders alone.

### 詳解 3：高斯消元解線性系統 Solution 3: Gaussian Elimination

解 $2x+y=5$ 與 $x+3y=10$。第二式減去第一式的一半，得 $(3-0.5)y=10-2.5$，即 $2.5y=7.5$，所以 $y=3$；回代得 $2x=5-3=2$，故 $x=1$。檢查：$2+3=5$ 且 $1+9=10$，殘差為零。大系統中同一思想以 LU 分解保存消元乘子，主元選取避免用極小主元作除數而放大捨入誤差。

Solve $2x+y=5$ and $x+3y=10$. Subtracting half the first equation from the second gives $(3-0.5)y=10-2.5$, that is $2.5y=7.5$, so $y=3$; back substitution gives $2x=5-3=2$, hence $x=1$. Checking, $2+3=5$ and $1+9=10$, so the residual is zero. In large systems the same idea is stored as LU factorisation, and pivoting avoids dividing by a tiny pivot that would amplify round-off error.

### 詳解 4：條件數放大誤差 Solution 4: Condition Number and Error Amplification

設 $A=\operatorname{diag}(1,10^{-6})$，則 $A^{-1}=\operatorname{diag}(1,10^6)$，無窮範數條件數 $\kappa_\infty(A)=1\times10^6$。若右端第二分量有 $10^{-9}$ 的絕對擾動，解第二分量改變 $10^6\times10^{-9}=10^{-3}$。這不是演算法寫錯，而是問題本身把該方向放大一百萬倍；改進方向是重縮放變量、取得更準數據，或承認該分量不可辨識。

Let $A=\operatorname{diag}(1,10^{-6})$, so $A^{-1}=\operatorname{diag}(1,10^6)$ and the infinity-norm condition number is $\kappa_\infty(A)=1\times10^6$. If the second component of the right-hand side is perturbed by $10^{-9}$ in absolute terms, the second solution component changes by $10^6\times10^{-9}=10^{-3}$. This is not a coding mistake; the problem itself amplifies that direction a millionfold. Remedies are rescaling variables, obtaining better data, or admitting that the component is not identifiable.

### 詳解 5：Simpson 法則的誤差 Solution 5: Simpson's Rule Error

以一個 Simpson 面板近似 $\int_0^1x^4dx$，$h=0.5$，估計為 $\frac{0.5}{3}[0+4(0.5)^4+1]=\frac16(1.25)=0.208333$。真值為 $1/5=0.2$，誤差 $0.008333$。Simpson 對三次多項式精確，卻對四次不精確；把區間分成兩個面板，$h=0.25$，四階誤差預期約縮小十六倍，實際估計約 $0.200521$，誤差約 $0.000521$，正好約為原來的十六分之一。

Approximate $\int_0^1x^4dx$ with one Simpson panel, $h=0.5$: the estimate is $\frac{0.5}{3}[0+4(0.5)^4+1]=\frac16(1.25)=0.208333$. The true value is $1/5=0.2$, so the error is $0.008333$. Simpson is exact for cubics but not quartics; using two panels with $h=0.25$, fourth-order error should shrink about sixteenfold, and indeed the estimate is about $0.200521$, with error about $0.000521$, roughly one sixteenth of the original.

### 詳解 6：歐拉法精度與穩定 Solution 6: Euler Accuracy and Stability

解 $y'=-y$、$y(0)=1$，取 $h=0.1$，歐拉每步乘 $1-h=0.9$，十步後 $y_{10}=0.9^{10}\approx0.348678$，真值 $e^{-1}\approx0.367879$，誤差約 $0.0192$。穩定要求 $|1-h|<1$，即 $0<h<2$；若 $h=2.5$，乘子 $-1.5$ 使數值解交替放大，儘管真解單調衰減。精度要求通常比穩定要求更嚴，但剛性問題中穩定限制會先成為瓶頸。

For $y'=-y$ with $y(0)=1$ and $h=0.1$, Euler multiplies by $1-h=0.9$ each step, so after ten steps $y_{10}=0.9^{10}\approx0.348678$, versus the true $e^{-1}\approx0.367879$, an error of about $0.0192$. Stability requires $|1-h|<1$, that is $0<h<2$; with $h=2.5$ the multiplier $-1.5$ makes the numerical solution grow with alternating sign although the true solution decays monotonically. Accuracy is usually the stricter demand, but for stiff problems the stability restriction becomes the bottleneck first.

### 詳解 7：中央差分誤差 Solution 7: Central Difference Error

在 $x=0$ 以 $h=0.1$ 近似 $e^x$ 的導數，中央差分為 $(e^{0.1}-e^{-0.1})/0.2=\sinh(0.1)/0.1\approx1.001667$，真值為 $1$，誤差 $0.001667$。泰勒展開預測主誤差 $h^2f'''(0)/6=0.01/6\approx0.001667$，完全吻合。若 $h$ 減至 $10^{-9}$，截斷誤差微乎其微，但分子是兩個接近一的數相減，雙精度捨入約 $10^{-16}$ 除以 $2h$ 後約 $5\times10^{-8}$，反而更差。

Approximating the derivative of $e^x$ at $x=0$ with $h=0.1$, the central difference is $(e^{0.1}-e^{-0.1})/0.2=\sinh(0.1)/0.1\approx1.001667$, versus the true value $1$, an error of $0.001667$. Taylor expansion predicts leading error $h^2f'''(0)/6=0.01/6\approx0.001667$, in full agreement. If $h$ is reduced to $10^{-9}$, truncation is negligible, but the numerator subtracts two numbers near one, and double-precision round-off around $10^{-16}$ divided by $2h$ gives about $5\times10^{-8}$—worse, not better.

### 詳解 8：熱方程時間步限制 Solution 8: Heat Equation Time-Step Restriction

熱擴散率 $\alpha=0.01$、空間步 $\Delta x=0.1$ 時，顯式 FTCS 要求 $\Delta t\le\Delta x^2/(2\alpha)=0.01/0.02=0.5$ 秒。網格減半至 $\Delta x=0.05$，上限變為 $0.0025/0.02=0.125$ 秒，只有原來的四分之一；一維總工作量約增至八倍，因為格點加倍且步數增至四倍。這解釋了為何擴散問題常偏好隱式格式。

With thermal diffusivity $\alpha=0.01$ and spatial step $\Delta x=0.1$, explicit FTCS requires $\Delta t\le\Delta x^2/(2\alpha)=0.01/0.02=0.5$ seconds. Halving the grid to $\Delta x=0.05$ reduces the limit to $0.0025/0.02=0.125$ seconds, one quarter of the original; total one-dimensional work rises about eightfold because grid points double while step count quadruples. This explains why diffusion problems often favour implicit schemes.

### 詳解 9：FFT 成本與混疊 Solution 9: FFT Cost and Aliasing

$N=1024$ 時，直接 DFT 約需 $N^2=1{,}048{,}576$ 次複數乘法量級，FFT 約 $N\log_2N=1024\times10=10{,}240$，約快一百倍，比例隨 $N$ 增大而更驚人。混疊方面，以 $100$ Hz 採樣 $90$ Hz 正弦波，因超過 Nyquist 頻率 $50$ Hz，它會偽裝成 $|90-100|=10$ Hz；FFT 本身沒有錯，錯在採樣已丟失區分兩者的資訊，事後無法恢復。

For $N=1024$, direct DFT needs on the order of $N^2=1{,}048{,}576$ complex multiplications, while FFT needs about $N\log_2N=1024\times10=10{,}240$, roughly one hundred times less, with the ratio growing dramatically with $N$. For aliasing, sampling a $90$ Hz sine wave at $100$ Hz exceeds the Nyquist frequency of $50$ Hz, so it masquerades as $|90-100|=10$ Hz; the FFT is not at fault—the sampling has already discarded the information distinguishing the two, and it cannot be recovered afterwards.

### 詳解 10：蒙特卡洛估計圓周率 Solution 10: Monte Carlo Estimation of Pi

在單位正方形均勻投點，落入四分之一圓的概率 $p=\pi/4\approx0.785$，估計量 $\hat\pi=4\hat p$。$N=10{,}000$ 時標準差約 $4\sqrt{p(1-p)/N}=4\sqrt{0.785\times0.215/10000}\approx0.0164$，所以結果 $3.14\pm0.03$ 左右並不意外。要把標準差降至 $0.001$，需 $N\approx16p(1-p)/10^{-6}\approx2.7\times10^6$ 點。這示範了蒙特卡洛的誠實與昂貴：不確定度可估計，但精度購買價格高昂。

Throwing uniform points in a unit square, the probability of landing in the quarter circle is $p=\pi/4\approx0.785$, and the estimator is $\hat\pi=4\hat p$. For $N=10{,}000$, the standard deviation is about $4\sqrt{p(1-p)/N}=4\sqrt{0.785\times0.215/10000}\approx0.0164$, so a result around $3.14\pm0.03$ is unsurprising. Reducing the standard deviation to $0.001$ needs $N\approx16p(1-p)/10^{-6}\approx2.7\times10^6$ points. This shows both the honesty and the expense of Monte Carlo: uncertainty is estimable, but accuracy is bought at a high price.

## 驗證清單 Verification Checklist

| Check | 檢查 | Pass criterion | 通過準則 |
|---|---|---|---|
| known solution | 已知解 | matches analytical value | 與解析值吻合 |
| refinement | 網格加密 | observed order near theory | 觀測階接近理論 |
| residual | 殘差 | small in stated norm | 在註明範數下小 |
| conservation | 守恆 | drift explained by boundaries | 漂移可由邊界解釋 |
| symmetry | 對稱 | symmetric output for symmetric input | 對稱輸入得對稱輸出 |
| limits | 極限情形 | reduces to simple case | 化為簡單情形 |
| cross-check | 交叉核對 | second method agrees | 第二方法一致 |
| sensitivity | 敏感性 | conclusion survives tolerance change | 結論經得起容差改變 |

上表不是形式主義，而是把「相信」拆成可逐項失敗的檢查。任何一項失敗都提供定位線索：加密不收斂指向格式或邊界錯誤，守恆漂移指向通量錯誤，對稱破壞指向索引錯誤，容差改變結論則指向病態或混沌敏感。把檢查寫進程式並自動運行，勝過事後憑記憶辯護結果。

The table above is not formalism; it decomposes belief into checks that can fail one by one. Each failure localises the fault: non-convergence under refinement points to scheme or boundary errors, conservation drift to flux errors, broken symmetry to indexing errors, and conclusions that flip with tolerance to ill-conditioning or chaotic sensitivity. Encoding checks in the program and running them automatically beats defending results from memory afterwards.

自學時應以 Python 的 NumPy 與 SciPy 動手重做本章計算，先預測誤差階與穩定限制，再運行驗證預測。每次實驗記錄步長、容差、殘差與運行時間，並畫出誤差對步長的雙對數圖；斜率就是收斂階的實證。能預測、能測量、能解釋偏差，才算真正掌握數值方法，而非只會呼叫函數庫。

For self-study, redo this chapter's calculations in Python with NumPy and SciPy, predicting error order and stability limits before running code to test the prediction. Record step size, tolerance, residual, and run time for each experiment, and plot error against step size on log–log axes; the slope is empirical evidence of convergence order. Predicting, measuring, and explaining discrepancies is genuine mastery of numerical methods, as opposed to merely calling library functions.

## References 參考文獻

- Cooley (1965) and Tukey (1965), “An algorithm for the machine calculation of complex Fourier series,” *Mathematics of Computation*.
- Metropolis (1949) and Ulam (1949), “The Monte Carlo method,” *Journal of the American Statistical Association*.
- Hairer (1993), Nørsett (1993), and Wanner (1993), *Solving Ordinary Differential Equations I*, Springer.
- Trefethen (2000), *Spectral Methods in MATLAB*, SIAM.
- LeVeque (2002), *Finite Volume Methods for Hyperbolic Problems*, Cambridge University Press.
- Press (2007), Teukolsky (2007), Vetterling (2007), and Flannery (2007), *Numerical Recipes*, Cambridge University Press.
- Golub (2013) and Van Loan (2013), *Matrix Computations*, Johns Hopkins University Press.

## 常見陷阱 Common Pitfalls

| Pitfall | 陷阱 | Diagnostic | 診斷 |
|---|---|---|---|
| step too small | 步長過小 | error rises under refinement | 加密後誤差上升 |
| residual only | 只看殘差 | condition number large | 條件數很大 |
| equispaced high degree | 等距高次 | edge oscillations | 邊緣振盪 |
| explicit stiff solver | 顯式解剛性 | step collapses | 步長崩塌 |
| ignored CFL | 忽略 CFL | growing sawtooth mode | 鋸齒模態增長 |
| undersampling | 採樣不足 | false low frequency | 假低頻峰 |
| noisy interpolation | 插值噪聲數據 | wild derivatives | 導數狂野 |
| explicit inverse | 顯式求逆 | slow and unstable | 慢且不穩定 |
| single tolerance | 單一容差 | conclusion flips | 結論翻轉 |
| unreported seed | 未報告隨機種子 | irreproducible result | 結果不可重現 |

這些陷阱的共同點是把單一指標當成真相：小步長、小殘差、多節點、快速度都可能掩蓋結構性錯誤。成熟的計算報告會同時給出方法、步長、容差、誤差估計、驗證檢查與限制，讓讀者能判斷結論在何種條件下成立。這種透明度正是科學計算區別於黑箱輸出的地方。

The common thread in these pitfalls is treating a single indicator as truth: small steps, small residuals, many nodes, or high speed can all hide structural errors. A mature computational report states the method, step size, tolerance, error estimate, verification checks, and limitations together, so readers can judge the conditions under which conclusions hold. This transparency is what distinguishes scientific computing from black-box output.

- 離散化必須附誤差估計。
  Discretisation must carry an error estimate.
- 穩定性先於速度。
  Stability comes before speed.
- 結構保留帶來可信度。
  Preserving structure brings credibility.
- 驗證檢查應自動化。
  Verification checks should be automated.
- 結論須附不確定度。
  Conclusions must carry uncertainty.
- 方法選擇取決於問題類型。
  Method choice depends on problem type.
