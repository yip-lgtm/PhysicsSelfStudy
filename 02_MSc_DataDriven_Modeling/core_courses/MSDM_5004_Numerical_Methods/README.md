# MSDM 5004 — Numerical Methods for Data-Driven Physics

> **MSc Data-Driven Modeling Core · HKUST · 3 credits**
> **數值方法與科學建模｜中英雙語深度自學**
>
> HKUST officially lists this course as **Numerical Methods and Modeling in Science**. Its stated scope includes error, speed and stability; numerical integration, differentiation, interpolation and extrapolation; least-squares fitting; linear systems; optimization; ODEs and PDEs; Fourier and spectral applications; random processes; Monte Carlo simulation; and simulated annealing. This guide uses the repository’s physics-oriented title while keeping the official course scope visible; its extended PDE and inverse-problem examples are learning connections, not claims about any particular term’s syllabus. [1]

## Course map and measurable outcomes｜課程地圖與可驗證成果

Numerical analysis is not a bag of formulas. It is the disciplined construction of a computable approximation whose error, stability, cost, and physical meaning can be explained. A useful study loop is: define the mathematical model, identify scales and invariants, choose a representation, analyze errors and stability, implement, verify against a known solution, then report uncertainty.

By the end of this self-study module, learners should be able to estimate numerical error sources; derive difference and quadrature formulas; solve and diagnose linear systems; fit data by least squares; integrate ODEs; discretize PDEs and analyze stability; use Fourier representations appropriately; estimate expectations by Monte Carlo; compare optimizers; and produce reproducible computational reports.

**Suggested prerequisites.** Single- and multivariable calculus, linear algebra, ODEs, introductory probability, and basic Python/NumPy. The official course description does not state a detailed prerequisite list on the cited page; these are practical study prerequisites, not an admission requirement. [1]

## 問題 1｜Five mental models (5MM)

### MM1 — Approximation is an error budget, not a synonym for accuracy

A computed answer combines model, discretization, roundoff, iterative-solver, and sampling errors. A conservative accounting is $E_{total}\lesssim E_{model}+E_{disc}+E_{round}+E_{solve}+E_{sample}$; these contributions may interact. For the forward difference $D_hf=[f(x+h)-f(x)]/h$, Taylor expansion gives $O(h)$ truncation error. Floating-point cancellation can contribute roughly $O(\epsilon_{mach}/h)$. Thus $E(h)\approx C_1h+C_2\epsilon_{mach}/h$ has a nonzero optimal step: making $h$ arbitrarily small is not a cure. NIST groups error measures, linear algebra, interpolation, differentiation, quadrature, and ODE methods in its numerical-methods chapter. [2]

**重點：** refinement costs something and eventually reveals another error source. Plot error against step size rather than reporting one convenient answer.

### MM2 — Stability asks whether perturbations grow under the algorithm

Consistency asks whether a discrete formula approximates the equation as the mesh is refined. Stability asks whether perturbations remain controlled. Convergence asks whether the computed solution approaches the intended solution. For suitable linear well-posed initial-value problems, the Lax equivalence theorem connects consistency and stability with convergence; it is not a blanket theorem for every nonlinear computation. MIT 18.336 treats these ideas with finite differences, volumes, elements, and spectral methods. [3]

For positive-speed advection $u_t+a u_x=0$, standard explicit upwind differencing requires $0\leq\nu=a\Delta t/\Delta x\leq1$. This is specific to the stated scheme and problem, not a universal CFL rule.

**重點：** a plausible plot may be unstable; a stable method may still be inaccurate through numerical diffusion or a coarse grid.

### MM3 — Conditioning belongs to the problem; stability belongs to the method

For $Ax=b$, a large condition number $\kappa(A)$ means small data perturbations can cause large changes in the exact solution. An unstable algorithm can add avoidable error, but backward stability cannot cure an ill-conditioned problem. A standard normwise sensitivity estimate is approximately $\|\delta x\|/\|x\|\leq\kappa(A)\|\delta b\|/\|b\|$ for sufficiently small perturbations.

In least squares, forming $A^TA$ squares the 2-norm condition number when $A$ has full column rank. QR or SVD avoids this needless worsening.

**重點：** ask separately whether the data/model is sensitive and whether the algorithm adds avoidable damage.

### MM4 — Structure is computational information

Discretized models often yield sparse, symmetric, positive-definite, or banded matrices. Preserving structure can matter more than choosing a fashionable solver. Dense Gaussian elimination costs on the order of $n^3$ operations and $n^2$ storage; sparse iterative methods may be cheaper but need residual monitoring and preconditioning.

A diffusion equation’s flux balance couples neighboring cells. Fourier modes diagonalize constant-coefficient periodic operators. MIT 18.336 covers sparse systems, multigrid, Krylov methods, and Fourier/spectral methods. [3]

**重點：** derive the operator and boundary conditions before choosing data structures or solvers.

### MM5 — Verification, validation, and uncertainty answer different questions

Verification asks whether equations were implemented and solved correctly. Validation asks whether the model represents the real system adequately. UQ asks how uncertain inputs, data, and modeling choices affect predictions. A tiny algebraic residual verifies one property of one solve; it does not validate physics.

For independent samples, the Monte Carlo standard error of a sample mean is $s_Y/\sqrt{N}$. Doubling precision this way requires roughly four times as many samples. An interval is conditional on stated assumptions, not proof that those assumptions are right.

**重點：** report the tested property, evidence, unresolved uncertainty, and limits of interpretation.

## 問題 2｜Three genuine method tensions (3DG)

### DG1 — Local finite differences/volumes versus global spectral approximation

**Position A — local methods.** Finite differences, finite volumes, and finite elements use local stencils or basis functions. Finite volumes express balance over control volumes and suit conservation laws, shocks, interfaces, and nonuniform meshes. Finite elements provide a variational framework and geometric flexibility. Neither is automatically conservative or accurate without an appropriate formulation.

**Position B — spectral methods.** Fourier or orthogonal-polynomial expansions can converge very rapidly for sufficiently smooth solutions. Nonsmoothness, shocks, or awkward geometry erode the advantage. Trefethen and MIT 18.336 treat spectral approximation as an important method family, not a universal replacement. [3] [4]

**Tension / 分歧核心：** global smoothness and regular geometry versus local conservation, adaptivity, and flexibility. Choose based on regularity, domain, boundary conditions, and conserved quantities.

### DG2 — Explicit versus implicit time stepping

**Position A — explicit.** Updates are simple, parallel-friendly, and often cheap per step, but stability may restrict the step. For 1D heat diffusion with diffusivity $D$ and centered differences, forward Euler requires $r=D\Delta t/\Delta x^2\leq1/2$.

**Position B — implicit.** Backward Euler for the same linear diffusion problem is unconditionally stable in the standard von Neumann sense but requires a linear solve every step. Unconditional stability does not mean large steps accurately resolve transients or are cheap.

**Tension / 分歧核心：** many inexpensive restricted steps or fewer expensive solves. Accuracy, stiffness, parallel architecture, and conditioning decide. [3]

### DG3 — Deterministic local optimization versus stochastic/global search

**Position A.** Gradient, Newton, and quasi-Newton methods exploit derivatives and may converge rapidly near a well-behaved optimum. Convex structure can support global guarantees; in nonconvex problems initialization and stationary points matter.

**Position B.** Randomized search and simulated annealing explore beyond a local neighborhood and can handle rugged objectives or unavailable derivatives, trading reproducibility and evaluation efficiency for exploration. A finite run does not prove a global optimum.

**Tension / 分歧核心：** exploit local geometry or explore broadly. Compare under equal evaluation budgets, constraints, initialization, and repeated seeds. HKUST lists optimization and simulated annealing among the topics. [1]

## 問題 3｜Ten probing questions with worked answers (10Q)

### Q1. Why can a smaller finite-difference step worsen a derivative?

For $f(x)=\sin x$ at $x=1$, Taylor expansion gives forward-difference error $f''(1)h/2+O(h^2)$, decreasing linearly with $h$. But floating-point arithmetic subtracts near-equal values when $h$ is tiny; cancellation amplifies perturbations roughly as $1/h$.

A first-order error model $E(h)=C_1h+C_2\epsilon/h$ minimizes at $h_*\approx\sqrt{C_2\epsilon/C_1}$, not zero. Centered differencing has $O(h^2)$ truncation but also eventually suffers cancellation. Compare several steps against an analytic or manufactured solution, and do not infer order from roundoff-dominated points.

### Q2. Derive the explicit stability limit for 1D heat diffusion.

For $u_t=D u_{xx}$, forward Euler and centered space give $u_j^{n+1}=u_j^n+r(u_{j+1}^n-2u_j^n+u_{j-1}^n)$, with $r=D\Delta t/\Delta x^2$. Substitute Fourier mode $u_j^n=G^ne^{ij\theta}$ to get $G=1-4r\sin^2(\theta/2)$.

Requiring $|G|\leq1$ for every wave number gives $0\leq r\leq1/2$, hence $\Delta t\leq\Delta x^2/(2D)$. This belongs to this equation, stencil, and time update. Halving $\Delta x$ requires a quarter-sized time step, which makes explicit diffusion expensive.

### Q3. How can a consistent method fail to converge?

Consistency controls the local residual as the grid is refined, but does not control amplification of perturbations over repeated updates. An unstable scheme can amplify truncation and roundoff disturbances even while its formula locally approaches the PDE.

Convergence arguments therefore need stability and a well-posed target, under the theorem’s assumptions. Lax equivalence applies to suitable linear well-posed initial-value problems, not arbitrary nonlinear schemes. Computationally refine space and time, compare with exact/manufactured solutions, and verify theoretical rates. A smooth-looking plot is not a proof.

### Q4. Why is a small residual not enough for a linear system?

For returned $\hat{x}$, residual $r=b-A\hat{x}$ measures backward error: $\hat{x}$ solves a nearby right-hand-side problem. If $A$ is ill-conditioned, a small perturbation can correspond to large forward error.

Report a scaled residual and assess conditioning or sensitivity. For physical fields, also check boundary conditions, conservation, and mesh convergence. A solver success flag concerns the algebraic routine, not the scientific model.

### Q5. Why prefer QR or SVD over normal equations in difficult least squares?

Least squares minimizes $\|Ax-y\|_2$. Normal equations $A^TAx=A^Ty$ square the condition number of $A$ in the 2-norm for full-column-rank $A$. Nearly dependent basis columns may therefore lose accuracy.

QR uses orthogonal transformations without explicitly squaring conditioning; SVD reveals small singular values and rank deficiency. Rescale predictors and inspect residual patterns. A low training residual alone does not establish extrapolation quality or physical adequacy.

### Q6. Distinguish order of accuracy from ODE stability.

For $y'=f(t,y)$, order $p$ means local error is typically $O(\Delta t^{p+1})$ and global error $O(\Delta t^p)$ over fixed intervals under regularity assumptions. Stability describes propagation, particularly for stiff modes.

For $y'=\lambda y$, forward Euler has amplification $R(z)=1+z$, $z=\lambda\Delta t$, and is stable where $|1+z|\leq1$. A stiff problem can violate this even when the desired solution changes slowly. Implicit methods enlarge stability regions but require solves. Select from tolerance and stability, then refine.

### Q7. When is Fourier spectral differentiation effective, and when misleading?

On a periodic interval, differentiation in Fourier space multiplies mode $k$ by $ik$. Analytic periodic functions can have exponentially decaying Fourier coefficients; MIT 18.336 includes spectral and FFT lectures. [3]

A jump or incompatible periodic endpoints slow coefficient decay and create Gibbs oscillation. Nonlinear products can alias high frequencies into low ones. Filtering, dealiasing, domain decomposition, or shock-capturing local schemes may help. Check smoothness and boundary compatibility rather than assuming spectral means exact.

### Q8. What does Monte Carlo standard error measure—and not measure?

For independent identically distributed $Y_i=g(X_i)$ of finite variance, $\bar{Y}=N^{-1}\sum_iY_i$ has estimated standard error $s_Y/\sqrt{N}$. This measures sampling variability under the assumed sampling model.

It does not include misspecified distributions, biased sampling, numerical bias in $g$, or model error. Correlated samples reduce effective sample size. Report seed, design, sample count, variance and interval method. Variance reduction may help if its assumptions are checked.

### Q9. How can simulated annealing escape a local minimum, and why is success not proof?

Given objective change $\Delta E$, Metropolis annealing accepts uphill moves with probability $\exp(-\Delta E/T)$ and downhill moves; temperature $T$ decreases over time. High temperature permits barrier crossing, while low temperature favors refinement.

Rapid cooling may freeze a poor basin; slow cooling costs many evaluations. The best value from a finite run is a candidate, not a certificate. Use multiple seeds, feasibility checks, fixed budgets, and deterministic baselines. HKUST includes simulated annealing in its course description. [1]

### Q10. Separate model error from discretization error.

Verify discretization against an exact or manufactured solution; refine mesh and step and check expected order. Tighten iterative tolerances so solver error does not mask refinement. This tests implementation and numerical approximation.

Then compare the converged prediction with observations or a higher-fidelity reference, including measurement and input uncertainty. A discrepancy persisting after numerical errors shrink may reflect model, input, or measurement errors; evidence may not distinguish them. Record equations, units, code version, grid sequence, tolerances, residuals, conservation, data provenance, and limits.

## 深入 1｜Error, conditioning, floating point

### English

A common model for one floating-point operation is $fl(a\circ b)=(a\circ b)(1+\delta)$ with $|\delta|$ bounded by machine precision in normal cases. Repeated operations accumulate rounding; cancellation destroys significant digits when nearby numbers are subtracted. Remedies depend on the calculation: rescaling, compensated summation, reformulating a difference, or stable factorization.

Condition number describes sensitivity of the problem; backward stability describes the algorithm. Estimate conditioning, inspect residual/backward error, and compare forward answers with a trusted reference. NIST’s chapter maps arithmetic/error, linear algebra, interpolation, differentiation, quadrature, and ODE topics. [2]

### 中文

浮點數把實數計算映射到有限精度表示。基本運算常以 $fl(a\circ b)=(a\circ b)(1+\delta)$ 描述；串接運算會累積捨入，接近數相減可能因消去效應丟失有效位數。可按問題縮放變數、補償求和、改寫差分或採用穩定分解。

條件數衡量問題對輸入的敏感度；後向穩定性描述輸出能否視為鄰近問題的精確解。實作時分開檢查條件數、殘差／後向誤差及相對可信基準的前向誤差。NIST DLMF 第 3 章涵蓋算術誤差、線性代數、插值、微分、積分與 ODE。[2]

## 深入 2｜Linear algebra and least-squares modeling

### English

A discretized model often produces $Ax=b$. Inspect size, sparsity, symmetry, definiteness, scaling, and boundary constraints before selecting a solver. Dense LU suits modest general systems; Cholesky exploits symmetric positive definiteness; sparse direct and Krylov methods exploit large sparse structure. Iterative methods need scaled-residual criteria and preferably condition/error estimates.

Overdetermined measurements use $\min_x\|Ax-y\|_2^2$. QR is a reliable default; SVD is informative under rank deficiency or near-collinearity. Do not interpret coefficients in poorly scaled correlated bases as independent physical effects. Inspect residuals across regimes.

### 中文

離散模型常形成 $Ax=b$。選解法前看大小、稀疏性、對稱、正定、尺度與邊界條件。小型一般系統可用 LU；對稱正定用 Cholesky；大型稀疏問題可用稀疏直接法或 Krylov 迭代法。迭代法需尺度化殘差準則與條件／誤差估計。

過度決定資料可求 $\min_x\|Ax-y\|_2^2$。QR 是穩健預設；近似降秩時 SVD 可揭示可識別性。基底尺度不佳或高度相關時，不應把係數直接解讀成獨立物理效應；應按狀態檢查殘差。

## 深入 3｜ODE/PDE time stepping and stability

### English

For $u_t=D u_{xx}$, 1D forward Euler with centered differences requires $r=D\Delta t/\Delta x^2\leq1/2$. In $d$ dimensions with an equal-spacing standard stencil, the corresponding bound is approximately $r\leq1/(2d)$. Backward Euler removes this linear diffusion stability restriction but solves a system each step. Crank–Nicolson is second-order in time for smooth solutions but can oscillate on unresolved sharp transients.

For advection, CFL uses wave speed and spacing; systems use the largest relevant characteristic speed. CFL compliance does not establish accuracy. Refine time and space independently and monitor continuum invariants.

### 中文

對 $u_t=D u_{xx}$，一維前向 Euler 與中央差分需 $r=D\Delta t/\Delta x^2\leq1/2$；等距 $d$ 維標準格式的典型界約為 $r\leq1/(2d)$。後向 Euler 移除線性擴散的穩定步長限制但每步須解系統；Crank–Nicolson 對平滑解時間二階，未解析急變仍可能振盪。

對流的 CFL 使用波速與網格距離；方程組須看最大相關特徵速度。滿足 CFL 不代表精度充分。時間與空間分開細化，並監控連續模型的不變量。

## 深入 4｜Fourier and spectral methods

### English

For periodic samples, the discrete Fourier transform expands data in modes; differentiation multiplies mode $k$ by $ik$. FFT costs $O(N\log N)$. Analytic periodic functions often have exponentially decaying truncation error, contingent on regularity and compatible endpoints. Nonlinear products can alias unresolved frequencies into low modes; filtering or dealiasing costs computation or bandwidth. Jumps ring under global Fourier approximation, where local shock-capturing methods may be preferable. [3] [4]

### 中文

週期資料可用離散 Fourier 模態展開；頻域微分將第 $k$ 模態乘以 $ik$，FFT 約需 $O(N\log N)$。解析且端點相容的函數可有快速衰減的截斷誤差。非線性乘積會把未解析高頻混疊至低頻；濾波或去混疊增加成本或限制頻寬。跳躍會引起振鈴，局部震波捕捉法可能更合適。[3] [4]

## 深入 5｜Monte Carlo, optimization, scientific uncertainty

### English

For independent samples of finite variance, Monte Carlo standard error decreases as $N^{-1/2}$; simple parallelism and broad applicability compensate for slow convergence. Variance reduction can help when assumptions hold. Correlated Markov-chain draws require diagnostics and effective sample size.

Optimization searches for low objectives; UQ studies distributions and parameter uncertainty. A local optimizer’s convergence does not prove inverse-problem identifiability. Bayesian posterior requires likelihood and prior. Physics-informed neural networks combine observations with differential-equation residuals, but do not remove conditioning, optimization, or validation challenges (Raissi, Perdikaris & Karniadakis 2019). [5]

### 中文

獨立且變異有限時，Monte Carlo 標準誤按 $N^{-1/2}$ 下降；雖慢但易平行化、適用面廣。假設成立時可用變異縮減；Markov chain 相關樣本須診斷並估計有效樣本數。

最佳化尋找低目標值；UQ 研究分布與參數不確定性。局部最佳化收斂不代表反問題可識別；Bayesian 後驗需似然與先驗。物理資訊神經網路結合觀測與微分方程殘差，但不會消除病態、最佳化或驗證困難（Raissi、Perdikaris 與 Karniadakis，2019）。[5]

## 問題 4｜Ten executable worked computational solutions (10SL)

Each independent Python 3 example uses the standard library. Run separately. Demonstrations are not substitutes for convergence or physical validation.

### Solution 1 — Forward and centered derivatives

```python
import math
x = 1.0
truth = math.cos(x)
for h in (1e-1, 1e-2, 1e-3, 1e-4, 1e-5):
    f = (math.sin(x+h)-math.sin(x))/h
    c = (math.sin(x+h)-math.sin(x-h))/(2*h)
    print(h, abs(f-truth), abs(c-truth))
```

Centered differencing has second-order truncation for smooth functions; cancellation eventually dominates.

### Solution 2 — Composite trapezoid refinement

```python
import math
def trap(n):
    h=1/n
    return h*(0.5*(1+math.exp(-1))+sum(math.exp(-((i*h)**2)) for i in range(1,n)))
for n in (20,40,80,160): print(n, f"{trap(n):.12f}")
```

For smooth integrands, the error ratio approaches four when halving spacing in the asymptotic second-order regime.

### Solution 3 — Gaussian elimination with partial pivoting

```python
A=[[3.,2.,-1.],[2.,-2.,4.],[-1.,.5,-1.]]; b=[1.,-2.,0.]; n=len(b)
M=[row[:]+[v] for row,v in zip(A,b)]
for k in range(n):
    p=max(range(k,n),key=lambda i:abs(M[i][k])); M[k],M[p]=M[p],M[k]
    if abs(M[k][k])<1e-14: raise ValueError("singular pivot")
    for i in range(k+1,n):
        q=M[i][k]/M[k][k]
        for j in range(k,n+1): M[i][j]-=q*M[k][j]
x=[0.]*n
for i in range(n-1,-1,-1): x[i]=(M[i][n]-sum(M[i][j]*x[j] for j in range(i+1,n)))/M[i][i]
r=[sum(A[i][j]*x[j] for j in range(n))-b[i] for i in range(n)]
print(x, "residual infinity norm", max(map(abs,r)))
```

Pivoting reduces avoidable small pivots; interpret residual with conditioning.

### Solution 4 — Least-squares line fit

```python
x=[0.,1.,2.,3.,4.]; y=[1.1,2.9,5.2,6.8,9.1]
xb=sum(x)/len(x); yb=sum(y)/len(y)
m=sum((a-xb)*(b-yb) for a,b in zip(x,y))/sum((a-xb)**2 for a in x)
c=yb-m*xb; r=[b-(c+m*a) for a,b in zip(x,y)]
print("intercept",c,"slope",m,"SSE",sum(v*v for v in r),"residuals",r)
```

This summarizes observations; it does not establish causal linearity or justify extrapolation.

### Solution 5 — Euler and RK4 on $y'=-y$

```python
import math
def solve(h, rk4):
    y=1.; n=round(1/h)
    for _ in range(n):
        if not rk4: y-=h*y
        else:
            f=lambda z:-z
            k1=f(y); k2=f(y+h*k1/2); k3=f(y+h*k2/2); k4=f(y+h*k3)
            y+=h*(k1+2*k2+2*k3+k4)/6
    return y
for h in (.2,.1,.05): print(h,abs(solve(h,False)-math.exp(-1)),abs(solve(h,True)-math.exp(-1)))
```

This smooth non-stiff problem illustrates orders, not stiff stability behavior.

### Solution 6 — Explicit heat-equation stability illustration

```python
import math
N=64; u0=[math.sin(2*math.pi*j/N) for j in range(N)]
def run(r):
    u=u0[:]
    for _ in range(20): u=[u[j]+r*(u[(j+1)%N]-2*u[j]+u[(j-1)%N]) for j in range(N)]
    return max(map(abs,u))
for r in (.4,.6): print(r,run(r))
```

The 1D bound is $r\leq1/2$; a short run illustrates but does not replace Fourier analysis.

### Solution 7 — Direct DFT spectral derivative

```python
import cmath, math
N=16; x=[2*math.pi*j/N for j in range(N)]; u=[math.sin(3*z) for z in x]
c=[sum(u[j]*cmath.exp(-2j*math.pi*k*j/N) for j in range(N))/N for k in range(N)]
kval=[k if k<=N//2 else k-N for k in range(N)]
d=[sum(1j*kval[k]*c[k]*cmath.exp(2j*math.pi*k*j/N) for k in range(N)).real for j in range(N)]
print(max(abs(d[j]-3*math.cos(3*x[j])) for j in range(N)))
```

A smooth periodic single mode is represented exactly up to floating-point error; discontinuities differ.

### Solution 8 — Monte Carlo estimate with fixed seed

```python
import random, math
rng=random.Random(5004); n=100_000; v=[rng.random()**2 for _ in range(n)]
m=sum(v)/n; s2=sum((z-m)**2 for z in v)/(n-1)
print(f"mean={m:.6f}, SE={math.sqrt(s2/n):.6f}, exact={1/3:.6f}")
```

The seed makes the realization reproducible; standard error assumes independent uniform draws.

### Solution 9 — Simulated annealing

```python
import math, random
rng=random.Random(42)
def f(x): return (x*x-1)**2+.08*x
x=2.5; best=x
for i in range(20_000):
    T=.01**(i/19_999); q=max(-3.,min(3.,x+rng.gauss(0,.25))); d=f(q)-f(x)
    if d<0 or rng.random()<math.exp(-d/T): x=q
    if f(x)<f(best): best=x
print(best,f(best))
```

One run only illustrates acceptance; repeat seeds and compare with a dense scan before claiming optimality.

### Solution 10 — Propagate input uncertainty

```python
import random
rng=random.Random(2025); y=sorted(rng.random()**2 for _ in range(50_000))
n=len(y); mean=sum(y)/n
print("mean",mean,"empirical central interval",y[int(.025*n)],y[int(.975*n)])
print("analytic mean",1/3,"analytic quantiles",.025**2,.975**2)
```

This interval reflects the assumed input distribution, not uncertainty about that distribution or model correctness.

## 問題 5｜Five distinct course-specific Mermaid diagrams (5MR)

### Diagram 1 — Model to verified prediction

```mermaid
flowchart TD
    A[Specify model and units] --> B[Boundary and initial data]
    B --> C[Choose FD FV FE or Fourier representation]
    C --> D[Analyze consistency stability conditioning]
    D --> E[Implement and set tolerances]
    E --> F[Verify exact or manufactured solution]
    F --> G{Grid refinement converges?}
    G -->|No| C
    G -->|Yes| H[Validate observations and report uncertainty]
```

### Diagram 2 — Heat equation stability state flow

```mermaid
stateDiagram-v2
    [*] --> DefineGrid: choose dx and diffusivity D
    DefineGrid --> ComputeR: r = D dt / dx^2
    ComputeR --> Stable: 0 <= r <= 1/2
    ComputeR --> Unstable: r > 1/2
    Stable --> UpdateFTCS: centered Laplacian and forward Euler
    UpdateFTCS --> CheckError: refinement and boundaries
    CheckError --> ComputeR: advance time
    Unstable --> ReduceStep: dt <= dx^2 / 2D
    ReduceStep --> ComputeR
```

### Diagram 3 — Linear solver selection

```mermaid
flowchart LR
    A[Assemble Ax=b] --> B{Matrix structure?}
    B -->|Small dense general| C[Pivoted LU]
    B -->|Symmetric positive definite| D[Cholesky]
    B -->|Large sparse| E{Preconditioner?}
    E -->|Available| F[Krylov iteration]
    E -->|Absent| G[Estimate conditioning and build preconditioner]
    G --> F
    C --> H[Scaled residual and forward sensitivity]
    D --> H
    F --> H
```

### Diagram 4 — Numerical method taxonomy

```mermaid
classDiagram
    class ApproximationMethod {
      +domain
      +order
      +stability_region
      +estimate_error()
    }
    class FiniteDifference {
      +local_stencil
      +grid_spacing_m
    }
    class FiniteVolume {
      +cell_flux_balance
      +conserved_quantity
    }
    class FourierSpectral {
      +periodic_modes
      +fft_cost_NlogN
    }
    class TimeIntegrator {
      +step_size_s
      +advance_state()
    }
    class ExplicitEuler {
      +cfl_restriction
    }
    class ImplicitEuler {
      +linear_solve_each_step
    }
    ApproximationMethod <|-- FiniteDifference
    ApproximationMethod <|-- FiniteVolume
    ApproximationMethod <|-- FourierSpectral
    TimeIntegrator <|-- ExplicitEuler
    TimeIntegrator <|-- ImplicitEuler
```

### Diagram 5 — Monte Carlo computation sequence

```mermaid
sequenceDiagram
    participant R as Researcher
    participant P as Physics model g(x)
    participant S as Sampler seed and N
    participant E as Error analysis
    R->>S: Specify distribution units and seed
    loop i = 1 to N
        S->>P: Draw input x_i
        P-->>S: Return output y_i = g(x_i)
    end
    S->>E: Send sample mean and variance
    E->>E: Compute SE = s_y / sqrt(N)
    E-->>R: Estimate interval assumptions limitations
```

## Key equations｜統一推導

1. Forward difference: $f'(x)\approx[f(x+h)-f(x)]/h$, truncation $O(h)$.
2. Centered difference: $f'(x)\approx[f(x+h)-f(x-h)]/(2h)$, truncation $O(h^2)$ for smooth $f$.
3. Composite trapezoid: $\int_a^b f dx\approx h[\frac12f_0+\sum_{j=1}^{n-1}f_j+\frac12f_n]$, global error $O(h^2)$ under smoothness assumptions.
4. Heat FTCS: $r=D\Delta t/\Delta x^2\leq1/2$ in the stated 1D setting.
5. Monte Carlo mean: $SE(\bar{Y})\approx s_Y/\sqrt{N}$ for independent finite-variance draws.
6. Least squares: $\hat{x}=\arg\min_x\|Ax-y\|_2^2$.
7. Euler stability: $R(z)=1+z$, stable where $|R(z)|\leq1$.

## Study sequence and project rubric｜學習安排

Study numerical arithmetic and error; interpolation and differentiation; quadrature; linear algebra and least squares; ODE integration; PDE stability and spatial discretization; Fourier/spectral methods; Monte Carlo and optimization; then a reproducible project. This order tracks HKUST’s breadth without claiming to reproduce a term’s teaching schedule. [1]

**Mini-project:** solve 1D diffusion on $0\leq x\leq1$ using a manufactured smooth solution. Implement explicit and implicit time stepping; test $r\leq1/2$; compare error and runtime under separate mesh/time refinement; check boundaries; plot error versus spacing; record software version and parameters. A strong report gives model, units, expected order, stability evidence, solver tolerance, reproducibility instructions, and limitations (for example, constant diffusivity and smooth data do not test shock capturing).

Checklist: code runs in a clean environment; analytic/manufactured result anchors comparison; at least three refinements support the claimed order; time and space errors are separated; uncertainty is not confused with model validation; plots have units; conclusions do not overreach.

## References

[1]: https://msdm.hkust.edu.hk/curriculum "HKUST MSc Data-Driven Modeling curriculum"
[2]: https://dlmf.nist.gov/3 "NIST Digital Library of Mathematical Functions Chapter 3 Numerical Methods"
[3]: https://ocw.mit.edu/courses/18-336-numerical-methods-for-partial-differential-equations-spring-2009/pages/syllabus/ "MIT OpenCourseWare 18.336 Numerical Methods for Partial Differential Equations Syllabus"
[4]: https://epubs.siam.org/doi/book/10.1137/1.9780898719598 "Lloyd N. Trefethen Spectral Methods in MATLAB"
[5]: https://doi.org/10.1016/j.jcp.2018.10.045 "Raissi Perdikaris and Karniadakis Physics-informed neural networks"
[6]: https://ocw.mit.edu/courses/18-336-numerical-methods-for-partial-differential-equations-spring-2009/pages/lecture-notes/ "MIT OpenCourseWare 18.336 Lecture Notes"

Historical signposts: Richardson 1911 (extrapolation); Courant, Friedrichs & Lewy 1928 (difference equations and PDEs); Lax & Richtmyer 1956 (stability and convergence); Raissi, Perdikaris & Karniadakis 2019 (physics-informed neural networks). The cited resources above support the course scope and technical context.
