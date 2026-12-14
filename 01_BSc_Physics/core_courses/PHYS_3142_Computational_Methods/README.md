# PHYS 3142 Computational Methods 計算方法

> Phase 1 BSc Core | HKUST PHYS 3142 | Numerical Analysis and Scientific Computing
> 數值分析、模擬與科學計算 | Bilingual Study Notes 中英對照自學教材

計算方法研究如何把連續的物理與數學問題，變成電腦能執行且誤差可控的離散問題。
核心不是背公式，而是同時管理三件事：精度、穩定性與計算成本。
精度問答案離真值多遠，穩定性問小擾動會否被放大，成本問時間與記憶體是否可承受。
一個方法可以在紙上收斂很快，卻因不穩定在實際步長下完全爆炸；
也可以非常穩定，卻因每步太貴而無法完成三維模擬。
因此選方法前先看問題結構：是否剛性、是否稀疏、是否光滑、維度多高、容差多嚴。
本教材以誤差分析為主線，串連線性代數、微分方程、求根、積分與快速傅里葉變換。
所有程式碼只作文字示範，重點在理解演算法邏輯與檢查輸出是否合理。

Computational methods study how to turn continuous problems in physics and mathematics into discrete problems that a computer can execute and whose error can be controlled. The core is not memorizing formulas, but managing three things at the same time: accuracy, stability, and computational cost. Accuracy asks how far the answer is from the true value, stability asks whether small perturbations will be amplified, and cost asks whether the time and memory required are bearable. A method can converge very quickly on paper yet explode completely at a practical step size because it is unstable; it can also be very stable yet be unable to complete a three-dimensional simulation because each step is too expensive. Therefore, before choosing a method, first examine the structure of the problem: whether it is stiff, whether it is sparse, whether it is smooth, how high its dimension is, and how strict the tolerance is. These study notes use error analysis as the main thread, connecting linear algebra, differential equations, root finding, integration, and the fast Fourier transform. All code is only a textual demonstration; the emphasis is on understanding the logic of the algorithms and checking whether the output is reasonable.

## 關鍵概念雙語對照表 / Key Concepts Bilingual Glossary

| 中文 | English | 定義要點 |
|---|---|---|
| 離散化 | Discretization | 把連續問題換成有限自由度 |
| 截斷誤差 | Truncation error | 用近似公式取代精確運算的誤差 |
| 捨入誤差 | Round-off error | 有限位數浮點運算造成的誤差 |
| 收斂階 | Order of convergence | 誤差隨步長縮小的冪次 |
| 穩定性 | Stability | 擾動不被演算法放大的性質 |
| 剛性 | Stiffness | 時間尺度相差懸殊的方程性質 |
| 條件數 | Condition number | 輸入擾動被放大的上限量度 |
| 稀疏矩陣 | Sparse matrix | 大部分元素為零的矩陣 |
| 預條件子 | Preconditioner | 改善迭代收斂的近似逆運算 |
| 蒙地卡羅 | Monte Carlo | 用隨機抽樣估計積分或期望 |
| 變異數縮減 | Variance reduction | 降低隨機估計不確定度的方法 |
| 譜方法 | Spectral method | 用全域基函數展開求解 |
| 有限差分 | Finite difference | 用格點差商近似導數 |
| 有限元 | Finite element | 用分片基函數與弱形式求解 |
| 庫朗條件 | CFL condition | 顯式格式步長與格距的限制 |
| 理查森外推 | Richardson extrapolation | 組合兩種步長結果消去主誤差 |
| 克雷洛夫子空間 | Krylov subspace | 矩陣冪次作用於向量的張成空間 |
| 自適應步長 | Adaptive step size | 按局部誤差自動調整步長 |

## 核心心智模型 / Core Mental Models

### 1. 離散化 Discretization

連續函數有無限自由度，電腦只能存有限個數，必須先離散化。
有限差分在格點上近似導數，有限元用分片多項式，譜方法用全域傅里葉或切比雪夫基。
離散化不是把原問題「弄粗糙」，而是建立一個可分析的新問題，
並證明格距趨向零時離散解趨向連續解，這叫一致性加穩定性推出收斂性。
Courant, Friedrichs and Lewy (1928) 的條件提醒我們：數值依賴域必須包含物理依賴域。
選格距時要解析最小重要尺度，例如邊界層、波長或激波厚度，否則再高階也無用。

A continuous function has infinitely many degrees of freedom, while a computer can store only finitely many numbers, so discretization must come first. Finite differences approximate derivatives on grid points, finite elements use piecewise polynomials, and spectral methods use global Fourier or Chebyshev bases. Discretization is not a matter of making the original problem 'crude'; it is a matter of constructing a new problem that can be analyzed, and proving that as the grid spacing tends to zero the discrete solution tends to the continuous solution: this is consistency plus stability implying convergence. The condition of Courant, Friedrichs and Lewy (1928) reminds us that the numerical domain of dependence must contain the physical domain of dependence. When choosing the grid spacing, the smallest important scale must be resolved, for example a boundary layer, a wavelength, or a shock thickness; otherwise even a higher-order method is useless.

### 2. 誤差分析 Error Analysis

總誤差來自截斷、捨入、迭代未收斂與模型本身，必須分開估計。
截斷誤差隨步長減小而下降，捨入誤差卻隨運算次數增加而累積，
所以步長不是越小越好，存在最佳步長使總誤差最小。
Taylor 展開是分析截斷誤差的通用工具，先寫出主誤差項的階數與係數。
報告結果時要給有效數字與容差，寫出十五位小數不代表十五位都正確。
條件數大的問題，即使演算法穩定，輸入的微小誤差也會放大成大輸出誤差。

The total error comes from truncation, round-off, unconverged iteration, and the model itself, and these must be estimated separately. Truncation error decreases as the step size is reduced, whereas round-off error accumulates as the number of operations increases, so a smaller step size is not always better: there is an optimal step size that minimizes the total error. Taylor expansion is the general tool for analyzing truncation error; first write down the order and coefficient of the leading error term. When reporting results, give the significant figures and the tolerance; writing fifteen decimal places does not mean that all fifteen are correct. For a problem with a large condition number, even if the algorithm is stable, a tiny error in the input will be amplified into a large error in the output.

### 3. 線性代數是骨幹 Linear Algebra as Backbone

大量物理問題最後都化成線性方程組、特徵值問題或最小二乘問題。
直接法如高斯消去與 LU 分解可靠但成本隨維度三次方增長，
迭代法如共軛梯度利用稀疏性，每步成本近乎與非零元素數成正比。
Gauss (1809) 的最小二乘與消去思想至今仍是數值線性代數基礎。
Hestenes and Stiefel (1952) 提出共軛梯度法，Saad and Schultz (1986) 提出 GMRES。
選求解器先看矩陣性質：對稱正定、稀疏程度、條件數與是否需要多次求解。

A large number of physics problems ultimately reduce to systems of linear equations, eigenvalue problems, or least-squares problems. Direct methods such as Gaussian elimination and LU factorization are reliable, but their cost grows as the cube of the dimension; iterative methods such as conjugate gradient exploit sparsity, and the cost of each step is almost proportional to the number of nonzero entries. The least-squares and elimination ideas of Gauss (1809) are still the foundation of numerical linear algebra today. Hestenes and Stiefel (1952) proposed the conjugate gradient method, and Saad and Schultz (1986) proposed GMRES. When choosing a solver, first look at the properties of the matrix: whether it is symmetric positive definite, its degree of sparsity, its condition number, and whether multiple solves are needed.

### 4. 微分方程積分器與穩定性 ODE and PDE Integrators

顯式方法每步便宜但步長受穩定性限制，隱式方法每步要解方程卻可取大步長。
Euler (1768) 的顯式格式最簡單，也最容易暴露穩定性問題，是理解全課的起點。
Runge (1895) 與 Kutta (1901) 的四階方法在精度與成本間取得經典平衡。
剛性問題的時間尺度相差幾個數量級，顯式方法被最快尺度綁住，
即使快變量早已衰減也要用小步長，隱式方法因此成為化學動力學與電路模擬主力。
偏微分方程還要同時滿足空間與時間離散的穩定條件，擴散與對流限制形式不同。

Explicit methods are cheap at each step but their step size is limited by stability; implicit methods must solve an equation at each step but can take large step sizes. The explicit scheme of Euler (1768) is the simplest and also the one that most easily exposes stability problems; it is the starting point for understanding the whole course. The fourth-order method of Runge (1895) and Kutta (1901) achieves a classic balance between accuracy and cost. In a stiff problem the time scales differ by several orders of magnitude, and an explicit method is held hostage by the fastest scale: even after the fast variable has long since decayed, a small step size must still be used, so implicit methods have become the mainstay of chemical kinetics and circuit simulation. Partial differential equations must also satisfy the stability conditions of both spatial and temporal discretization at the same time, and the forms of the diffusion and convection restrictions are different.

### 5. 蒙地卡羅抽樣 Monte Carlo Sampling

蒙地卡羅把積分看成期望值，用隨機樣本平均估計，誤差隨樣本數平方根下降。
Ulam (1946) 與 Metropolis (1949) 在早期電腦上發展此法，用於中子輸運等問題。
它的收斂率與維度無關，在高維積分中擊敗張量積求積的維度災難。
代價是精度提高十倍需要一百倍樣本，所以低維光滑積分不該用蒙地卡羅。
重要性抽樣、控制變量與分層抽樣等變異數縮減技術，能大幅改善效率。
報告蒙地卡羅結果必須附標準誤，單一數字沒有不確定度是沒有意義的。

Monte Carlo regards an integral as an expected value and estimates it by averaging random samples; the error decreases as the square root of the number of samples. Ulam (1946) and Metropolis (1949) developed this method on early computers, for problems such as neutron transport. Its convergence rate is independent of dimension, so in high-dimensional integration it defeats the curse of dimensionality of tensor-product quadrature. The price is that improving the accuracy by a factor of ten requires one hundred times as many samples, so Monte Carlo should not be used for low-dimensional smooth integrals. Variance-reduction techniques such as importance sampling, control variates, and stratified sampling can greatly improve the efficiency. A Monte Carlo result must be reported with its standard error; a single number without an uncertainty is meaningless.

```mermaid
mindmap
  root((Computation))
    Discretize
      Finite difference
      Finite element
      Spectral
    Solve
      Direct
      Iterative
      Preconditioner
    Integrate
      Explicit
      Implicit
      Adaptive
    Sample
      Monte Carlo
      Variance reduction
```

## 根本分歧 / Fundamental Disagreements

### 分歧一：解析解與數值解 Analytical versus Numerical

甲方最強論點：解析解給出參數依賴與物理洞察，一個公式看清標度律與極限行為，
例如擴散長度隨時間平方根增長，不需跑模擬也能預測趨勢。
乙方最強論點：真實幾何、非線性與多物理耦合大多沒有閉式解，
數值方法能處理任意形狀與材料，並給出可量化的誤差估計。
裁決：兩者互補而非對立；先用解析解與標度分析定數量級與驗證基準，
再用數值方法處理複雜情形，並以網格收斂研究證明結果可信。
沒有驗證的模擬只是彩色圖片，有解析基準對照的模擬才是科學證據。

The strongest argument for side A: an analytical solution gives the parameter dependence and physical insight, and one formula makes the scaling laws and limiting behaviour clear; for example, a diffusion length grows as the square root of time, so the trend can be predicted without running a simulation. The strongest argument for side B: realistic geometry, nonlinearity, and multiphysics coupling mostly have no closed-form solution, whereas numerical methods can handle arbitrary shapes and materials and give a quantifiable error estimate. Verdict: the two are complementary rather than opposed; first use analytical solutions and scaling analysis to establish orders of magnitude and validation benchmarks, then use numerical methods to handle the complex cases, and prove with a grid-convergence study that the result is trustworthy. A simulation without validation is only a coloured picture; a simulation checked against an analytical benchmark is scientific evidence.

### 分歧二：高階譜方法與低階有限差分 High Order versus Low Order

甲方最強論點：光滑問題用譜方法誤差指數下降，少數自由度達到極高精度，
Trefethen (2000) 系統展示了切比雪夫譜方法在流體與波動問題的威力。
乙方最強論點：激波、間斷與複雜幾何下高階方法產生振盪，
低階有限體積配合限制器更穩健，工程計算流體力學因此以二階格式為主。
裁決：光滑性決定選擇；解光滑且幾何規則用高階，解有間斷或幾何複雜用低階穩健格式，
現代高階間斷伽遼金方法則試圖在兩者之間取得平衡。
Godunov (1959) 定理指出線性單調格式最高一階，提醒高階必須付出非線性代價。

The strongest argument for side A: for smooth problems, the error of a spectral method decreases exponentially, and a few degrees of freedom achieve extremely high accuracy; Trefethen (2000) systematically demonstrated the power of Chebyshev spectral methods in fluid and wave problems. The strongest argument for side B: with shocks, discontinuities, and complex geometry, high-order methods produce oscillations, while low-order finite volumes combined with limiters are more robust, so engineering computational fluid dynamics is dominated by second-order schemes. Verdict: smoothness decides the choice; use high order when the solution is smooth and the geometry is regular, and use robust low-order schemes when the solution has discontinuities or the geometry is complex, while modern high-order discontinuous Galerkin methods try to strike a balance between the two. The theorem of Godunov (1959) states that a linear monotone scheme is at most first order, reminding us that high order must pay a nonlinear price.

### 分歧三：確定性與隨機方法 Deterministic versus Stochastic

甲方最強論點：確定性求積與迭代在低維光滑問題收斂極快，
牛頓法二次收斂、高斯求積對多項式精確，結果可重現且誤差可界定。
乙方最強論點：高維積分、複雜分布抽樣與不確定度傳播中，
隨機方法不受維度災難限制，馬可夫鏈蒙地卡羅能探索高維後驗分布。
裁決：維度與光滑性是分界；低維用確定性，高維用隨機，
中間地帶可用準蒙地卡羅低差異序列，收斂率接近樣本數倒數。
隨機結果必須報告種子、樣本數與標準誤，確保可重現與可審查。

The strongest argument for side A: deterministic quadrature and iteration converge extremely quickly for low-dimensional smooth problems; Newton's method converges quadratically, Gaussian quadrature is exact for polynomials, and the results are reproducible with errors that can be bounded. The strongest argument for side B: in high-dimensional integration, sampling from complex distributions, and uncertainty propagation, stochastic methods are not limited by the curse of dimensionality, and Markov chain Monte Carlo can explore high-dimensional posterior distributions. Verdict: dimension and smoothness are the dividing line; use deterministic methods in low dimensions and stochastic methods in high dimensions, while in the intermediate region quasi-Monte Carlo low-discrepancy sequences can be used, with a convergence rate close to the reciprocal of the number of samples. Stochastic results must report the seed, the number of samples, and the standard error, to ensure reproducibility and auditability.

```mermaid
flowchart TD
  A[Problem structure] --> B{Dimension}
  B -->|Low| C[Deterministic]
  B -->|High| D[Monte Carlo]
  A --> E{Smoothness}
  E -->|Smooth| F[Spectral]
  E -->|Shocks| G[Finite volume]
  A --> H{Stiff}
  H -->|Yes| I[Implicit]
  H -->|No| J[Explicit]
```

## 深度理解問題 / Deep Understanding Questions

1. 為何顯式歐拉法對剛性方程不穩定，隱式歐拉法卻無條件穩定？
   Why is the explicit Euler method unstable for stiff equations, while the implicit Euler method is unconditionally stable?
2. 函數的泰勒截斷誤差如何隨階數與步長變化，最佳步長如何估計？
   How does the Taylor truncation error of a function vary with order and step size, and how is the optimal step size estimated?
3. 為何高斯消去成本是維度三次方，共軛梯度對稀疏問題卻近乎線性？
   Why is the cost of Gaussian elimination cubic in the dimension, while conjugate gradient is almost linear for sparse problems?
4. 擴散方程顯式格式的穩定條件如何用傅里葉方法導出？
   How is the stability condition for the explicit scheme for the diffusion equation derived by the Fourier method?
5. 蒙地卡羅誤差為何與維度無關，卻仍需要變異數縮減？
   Why is the Monte Carlo error independent of dimension, yet variance reduction is still needed?
6. 牛頓法為何在根附近二次收斂，遠離根時又可能發散？
   Why does Newton's method converge quadratically near a root, yet may diverge far from the root?
7. 理查森外推如何消去主誤差項，使用前提是甚麼？
   How does Richardson extrapolation cancel the leading error term, and what are the prerequisites for using it?
8. 對流方程高階線性格式為何產生振盪，限制器如何解決？
   Why do high-order linear schemes for the convection equation produce oscillations, and how do limiters solve this?
9. 克雷洛夫子空間方法如何只用矩陣向量乘積求解大型系統？
   How do Krylov subspace methods solve large systems using only matrix-vector products?
10. 剛性系統的特徵值分布如何決定步長，雅可比矩陣有何角色？
   How does the eigenvalue distribution of a stiff system determine the step size, and what role does the Jacobian matrix play?

## 核心方程 / Core Equations

泰勒展開給出截斷誤差的階數與係數：

Taylor expansion gives the order and coefficient of the truncation error:

$$f(x+h) = f(x) + h f'(x) + \frac{h^2}{2} f''(x) + O(h^3)$$

符號解釋：步長與函數同量綱關係由導數單位決定，餘項階數表示主誤差。
中心差分消去二階項，因此導數近似達二階精度。

Explanation of the symbols: the dimensional relationship between the step size and the function is determined by the units of the derivative, and the order of the remainder term indicates the leading error. The central difference cancels the second-order term, so the derivative approximation attains second-order accuracy.

顯式歐拉法用當前斜率推進一步：

The explicit Euler method advances one step using the current slope:

$$y_{n+1} = y_n + h f(t_n, y_n)$$

符號解釋：步長單位為時間，函數值單位為狀態量除時間，乘積為狀態量。
局部截斷誤差二階，全域誤差一階，這是初學者最常混淆之處。

Explanation of the symbols: the step size has units of time, the function value has units of the state quantity divided by time, and their product is the state quantity. The local truncation error is second order and the global error is first order; this is the point beginners most often confuse.

四階龍格—庫塔法每步評估四次斜率再加權平均：

The fourth-order Runge-Kutta method evaluates the slope four times at each step and then takes a weighted average:

$$y_{n+1} = y_n + \frac{h}{6}(k_1 + 2k_2 + 2k_3 + k_4)$$

符號解釋：四個斜率單位相同，權重和為六，除六得平均斜率。
全域誤差四階，步長減半誤差約降為十六分之一。

Explanation of the symbols: the four slopes have the same units, the weights sum to six, and dividing by six gives the average slope. The global error is fourth order, and halving the step size reduces the error to about one sixteenth.

隱式歐拉法用新時刻斜率推進，需要解方程：

The implicit Euler method advances using the slope at the new time, so an equation must be solved:

$$y_{n+1} = y_n + h f(t_{n+1}, y_{n+1})$$

符號解釋：未知量出現在等號兩邊，非線性時要用牛頓迭代求解。
它是一階精度但對衰減問題無條件穩定，適合剛性系統。

Explanation of the symbols: the unknown appears on both sides of the equation, and in the nonlinear case Newton's iteration must be used to solve it. It is first-order accurate but unconditionally stable for decay problems, making it suitable for stiff systems.

牛頓法用切線零點迭代逼近根：

Newton's method iterates toward a root using the zero of the tangent line:

$$x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)}$$

符號解釋：函數值除導數得自變量單位，量綱一致。
根附近誤差平方縮小，導數接近零時步長爆炸，需保護措施。

Explanation of the symbols: dividing the function value by the derivative gives the units of the independent variable, so the dimensions are consistent. Near the root the error shrinks as its square; when the derivative approaches zero the step explodes, so safeguards are needed.

擴散方程顯式格式的穩定條件限制時間步長：

The stability condition for the explicit scheme for the diffusion equation restricts the time step:

$$r = \frac{D \Delta t}{\Delta x^2} \le \frac{1}{2}$$

符號解釋：擴散係數單位長度平方除時間，比值無量綱。
格距減半時時間步長要變成四分之一，成本急升。

Explanation of the symbols: the diffusion coefficient has units of length squared divided by time, and the ratio is dimensionless. When the grid spacing is halved, the time step must become one quarter as large, and the cost rises sharply.

蒙地卡羅估計的標準誤隨樣本數平方根下降：

The standard error of a Monte Carlo estimate decreases as the square root of the number of samples:

$$\sigma_{\bar{f}} = \frac{\sigma_f}{\sqrt{N}}$$

符號解釋：樣本標準差除樣本數平方根，單位與被估計量相同。
精度提高十倍需一百倍樣本，這是隨機方法的根本代價。

Explanation of the symbols: the sample standard deviation is divided by the square root of the number of samples, and the units are the same as those of the quantity being estimated. Improving the accuracy by a factor of ten requires one hundred times as many samples; this is the fundamental price of stochastic methods.

理查森外推組合兩種步長結果消去主誤差：

Richardson extrapolation combines results at two step sizes to cancel the leading error:

$$A_{\text{ext}} = \frac{2^p A_{h/2} - A_h}{2^p - 1}$$

符號解釋：階數由方法決定，Richardson (1911) 提出此外推思想。
前提是誤差展開主項佔主導，步長太粗時外推反而更差。

Explanation of the symbols: the order is determined by the method, and Richardson (1911) proposed this extrapolation idea. The prerequisite is that the leading term of the error expansion dominates; when the step size is too coarse, extrapolation is instead worse.

條件數界定線性系統的誤差放大上限：

The condition number bounds the maximum error amplification of a linear system:

$$\kappa(A) = \|A\| \, \|A^{-1}\|$$

符號解釋：範數乘積無量綱，對稱正定時等於最大最小特徵值比。
條件數越大，迭代收斂越慢，捨入誤差放大越嚴重。

Explanation of the symbols: the product of the norms is dimensionless, and in the symmetric positive definite case it equals the ratio of the largest to the smallest eigenvalue. The larger the condition number, the slower the iterative convergence and the more severe the amplification of round-off error.

快速傅里葉變換把離散傅里葉變換成本大幅降低：

The fast Fourier transform greatly reduces the cost of the discrete Fourier transform:

$$T_{\text{FFT}} = O(N \log N), \quad T_{\text{DFT}} = O(N^2)$$

符號解釋：點數越大差距越驚人，Cooley and Tukey (1965) 的分治是關鍵。
譜方法與訊號處理的實用性，很大程度建立在此加速之上。

Explanation of the symbols: the larger the number of points, the more astonishing the gap; the divide-and-conquer of Cooley and Tukey (1965) is the key. The practicality of spectral methods and signal processing rests to a large extent on this acceleration.

```python
# Explicit Euler step, text demonstration only
def euler_step(y, t, h, f):
    return y + h * f(t, y)
```

## Deep Dive 1：常微分方程與剛性 ODEs and Stiffness

常微分方程初值問題的數值解，核心矛盾是精度與穩定性。
顯式方法把已知斜率外推，步長太大時誤差被放大，解指數爆炸。
穩定性分析用測試方程，斜率正比於狀態本身且比例為負，
要求放大因子絕對值小於一，由此得到步長上限。
剛性系統同時有快慢尺度，快分量衰減後解變化緩慢，
但顯式方法仍被快尺度限制步長，計算量浪費在已消失的瞬態上。
隱式方法與後向微分公式容許大步長，每步用牛頓迭代解非線性方程，
雅可比矩陣的分解成本是主要開銷，可重複使用數步攤薄。
自適應步長用嵌入式誤差估計控制局部容差，解變化快處自動縮步。
守恆系統如軌道力學要用辛積分器，長期能量誤差有界不漂移。
選積分器先問：是否剛性、精度要求、是否守恆、函數評估成本多高。

For the numerical solution of an initial-value problem for an ordinary differential equation, the central tension is between accuracy and stability. An explicit method extrapolates the known slope, and when the step size is too large the error is amplified and the solution explodes exponentially. Stability analysis uses a test equation in which the slope is proportional to the state itself with a negative coefficient, and requires the absolute value of the amplification factor to be less than one, from which an upper bound on the step size is obtained. A stiff system has fast and slow scales at the same time; after the fast component has decayed the solution changes slowly, but an explicit method is still restricted in step size by the fast scale, and the computation is wasted on a transient that has already disappeared. Implicit methods and backward differentiation formulas allow large step sizes, solving a nonlinear equation by Newton's iteration at each step; the cost of factorizing the Jacobian matrix is the main expense, and it can be reused for several steps to spread the cost. Adaptive step size uses an embedded error estimate to control the local tolerance, automatically reducing the step where the solution changes quickly. Conservative systems such as orbital mechanics require symplectic integrators, for which the long-term energy error is bounded and does not drift. When choosing an integrator, first ask: is it stiff, what accuracy is required, is it conservative, and how expensive is a function evaluation?

```mermaid
sequenceDiagram
  participant Solver
  participant Function
  participant ErrorCheck
  Solver->>Function: Evaluate slope
  Function-->>Solver: Slope value
  Solver->>ErrorCheck: Estimate local error
  ErrorCheck-->>Solver: Accept or reject step
```

## Deep Dive 2：線性求解器 Linear Solvers

直接法做矩陣分解後回代，稠密矩陣成本三次方，適合中小規模與多次右端項。
稀疏直接法利用填入控制排序，在二維問題仍很有效，三維則記憶體吃緊。
迭代法只用矩陣向量乘積，適合大型稀疏系統，記憶體與非零元素成正比。
共軛梯度適用對稱正定矩陣，收斂速度由條件數平方根決定，
預條件子把特徵值聚集起來，是實務上最關鍵的加速手段。
非對稱系統用 GMRES 或雙共軛梯度，收斂行為更難預測。
多重網格法在不同尺度上消除誤差分量，理想情況下成本與未知數成正比，
是橢圓型偏微分方程最快的求解器之一。
奇異值分解最貴但最穩健，用於最小二乘、主成分分析與低秩近似。
報告求解結果要附殘差範數與條件數估計，只說「已收斂」不夠。

A direct method factorizes the matrix and then back-substitutes; for a dense matrix the cost is cubic, and it suits small to medium sizes and multiple right-hand sides. Sparse direct methods use ordering to control fill-in and are still very effective for two-dimensional problems, but memory becomes tight in three dimensions. Iterative methods use only matrix-vector products and suit large sparse systems, with memory proportional to the number of nonzero entries. Conjugate gradient applies to symmetric positive definite matrices, and its convergence speed is determined by the square root of the condition number; a preconditioner clusters the eigenvalues together and is in practice the most crucial means of acceleration. Nonsymmetric systems use GMRES or biconjugate gradient, whose convergence behaviour is harder to predict. Multigrid methods eliminate error components on different scales and, in the ideal case, cost in proportion to the number of unknowns; they are among the fastest solvers for elliptic partial differential equations. The singular value decomposition is the most expensive but the most robust, and is used for least squares, principal component analysis, and low-rank approximation. When reporting a solution, attach the residual norm and an estimate of the condition number; merely saying 'it has converged' is not enough.

```mermaid
graph LR
  A[Matrix] --> B{Symmetric positive}
  B -->|Yes| C[Conjugate gradient]
  B -->|No| D[GMRES]
  C --> E[Preconditioner]
  D --> E
  E --> F[Solution]
```

## Deep Dive 3：蒙地卡羅與抽樣 Monte Carlo and Sampling

蒙地卡羅估計積分時，樣本平均是無偏估計，標準誤由樣本變異數給出。
重要性抽樣把樣本集中在被積函數大的區域，用權重修正偏差，
選對提議分布可把變異數降低幾個數量級，選錯則比均勻抽樣更差。
馬可夫鏈蒙地卡羅構造以目標分布為平穩分布的鏈，
Metropolis (1949) 的接受拒絕規則是其核心，燃燒期與自相關要仔細處理。
準蒙地卡羅用低差異序列代替偽隨機數，光滑被積函數收斂更快。
金融期權、輻射輸運與統計力學是蒙地卡羅的經典戰場。
隨機方法的可重現性靠固定種子，平行計算時各執行緒要用獨立隨機流。
永遠畫出估計值隨樣本數的收斂圖，並檢查標準誤是否按平方根律下降。

When Monte Carlo estimates an integral, the sample mean is an unbiased estimate, and the standard error is given by the sample variance. Importance sampling concentrates the samples in the region where the integrand is large and corrects the bias with weights; choosing the right proposal distribution can reduce the variance by several orders of magnitude, while choosing the wrong one is worse than uniform sampling. Markov chain Monte Carlo constructs a chain whose stationary distribution is the target distribution; the accept-reject rule of Metropolis (1949) is its core, and the burn-in period and autocorrelation must be handled carefully. Quasi-Monte Carlo replaces pseudorandom numbers with a low-discrepancy sequence, and converges faster for smooth integrands. Financial options, radiation transport, and statistical mechanics are the classic battlegrounds of Monte Carlo. The reproducibility of stochastic methods relies on a fixed seed, and in parallel computing each thread must use an independent random stream. Always plot the convergence of the estimate against the number of samples, and check whether the standard error decreases according to the square-root law.

```python
# Monte Carlo mean and standard error, text only
def mc_estimate(samples):
    n = len(samples)
    mean = sum(samples) / n
    var = sum((x - mean) ** 2 for x in samples) / (n - 1)
    return mean, (var / n) ** 0.5
```

```mermaid
stateDiagram-v2
  [*] --> Sample
  Sample --> Evaluate
  Evaluate --> Accumulate
  Accumulate --> Sample
  Accumulate --> Estimate
  Estimate --> [*]
```

## Deep Dive 4：求根與最佳化 Root Finding and Optimization

二分法慢但保證收斂，前提是函數連續且兩端異號，每步區間減半。
牛頓法快但依賴初值與導數，根附近二次收斂，遠處可能跳到錯誤區域。
割線法用差商代替導數，收斂階約一點六一八，不需解析導數。
實務求解器混合策略：先用二分或阻尼保證安全，再用牛頓加速。
最佳化中梯度下降沿最陡方向走，病態問題呈之字形緩慢收斂。
牛頓法用海森矩陣縮放方向，二次收斂但每步成本高。
擬牛頓法如 BFGS 逐步近似海森逆矩陣，是中規模最佳化的主力。
約束問題用拉格朗日乘子或內點法，把約束轉成方程組或障壁項。
檢查最佳解要看梯度範數與約束違反量，不能只看目標函數值下降。

Bisection is slow but guaranteed to converge, provided the function is continuous and has opposite signs at the two ends; each step halves the interval. Newton's method is fast but depends on the initial value and the derivative; it converges quadratically near the root, but far away it may jump to the wrong region. The secant method replaces the derivative with a difference quotient, has a convergence order of about 1.618, and needs no analytical derivative. Practical solvers use a hybrid strategy: first use bisection or damping to guarantee safety, then use Newton to accelerate. In optimization, gradient descent moves along the steepest direction, and ill-conditioned problems converge slowly in a zigzag. Newton's method uses the Hessian matrix to scale the direction; it converges quadratically but each step is expensive. Quasi-Newton methods such as BFGS progressively approximate the inverse Hessian and are the mainstay of medium-scale optimization. Constrained problems use Lagrange multipliers or interior-point methods, turning the constraints into a system of equations or barrier terms. To check an optimum, look at the gradient norm and the amount of constraint violation; one cannot look only at the decrease in the objective function value.

```mermaid
pie title Solver choice examples
  "Direct" : 30
  "Iterative" : 40
  "Monte Carlo" : 15
  "Spectral" : 15
```

## Deep Dive 5：偏微分方程與譜方法 PDEs and Spectral Methods

偏微分方程按類型分橢圓、拋物與雙曲，數值方法性質截然不同。
橢圓型如泊松方程是邊值問題，化成大型稀疏線性系統求解。
拋物型如熱方程是擴散過程，顯式格式步長受格距平方限制，
隱式格式如克蘭克—尼科爾森二階精度且無條件穩定。
雙曲型如波方程與對流方程，資訊沿特徵線傳播，
庫朗條件要求數值依賴域覆蓋物理依賴域，否則不穩定。
有限元適合複雜幾何與自然邊界條件，有限體積保證局部守恆。
譜方法對光滑周期問題精度極高，配合快速傅里葉變換每步成本低，
但非光滑解會出現吉布斯振盪，需要濾波或分域處理。
網格收斂研究是驗證模擬的標準動作：加密一倍看關鍵量變化是否在容差內。

Partial differential equations are classified as elliptic, parabolic, and hyperbolic, and the character of their numerical methods is completely different. Elliptic equations such as the Poisson equation are boundary-value problems and reduce to solving a large sparse linear system. Parabolic equations such as the heat equation describe diffusion processes, and the step size of an explicit scheme is restricted by the square of the grid spacing, while an implicit scheme such as Crank-Nicolson is second-order accurate and unconditionally stable. In hyperbolic equations such as the wave equation and the convection equation, information propagates along characteristics, and the Courant condition requires the numerical domain of dependence to cover the physical domain of dependence, otherwise the scheme is unstable. Finite elements suit complex geometry and natural boundary conditions, and finite volumes guarantee local conservation. Spectral methods are extremely accurate for smooth periodic problems, and combined with the fast Fourier transform each step is cheap, but a nonsmooth solution produces Gibbs oscillations and needs filtering or domain decomposition. A grid-convergence study is the standard move for validating a simulation: refine by a factor of two and see whether the change in the key quantity is within tolerance.

```mermaid
gantt
  title Numerical milestones
  dateFormat YYYY
  section Methods
  Euler method :1768, 1y
  Runge Kutta :1901, 1y
  section Computing
  Monte Carlo :1949, 1y
  Fast Fourier :1965, 1y
```

```mermaid
classDiagram
  class Problem
  class Discretization
  class Solver
  Problem --> Discretization
  Discretization --> Solver
```

## 詳解 / Solutions

### 詳解 1：顯式歐拉穩定步長

步驟一，測試方程斜率等於負一千乘狀態，放大因子等於一減一千倍步長。
步驟二，穩定要求放大因子絕對值小於一，步長小於零點零零二。
取步長零點零零一，放大因子零，一步衰減完畢，穩定但精度粗糙。
取步長零點零一，放大因子負九，誤差每步放大九倍，迅速爆炸。
單位檢查：比例係數單位每秒，乘步長秒得無量綱放大因子。
極限檢查：步長趨向零放大因子趨向一，與連續衰減一致。
誤差提醒：穩定不等於準確，步長還要解析解的變化尺度。

Step one: in the test equation the slope equals negative one thousand (1000) times the state, and the amplification factor equals one minus one thousand times the step size. Step two: stability requires the absolute value of the amplification factor to be less than one, so the step size must be less than 0.002. Taking a step size of 0.001, the amplification factor is zero and the decay is completed in one step; this is stable but the accuracy is crude. Taking a step size of 0.01, the amplification factor is negative nine (-9), the error is amplified ninefold at each step, and it explodes rapidly. Unit check: the proportionality coefficient has units of per second, and multiplying by the step size in seconds gives the dimensionless amplification factor. Limit check: as the step size tends to zero, the amplification factor tends to one, consistent with continuous decay. Error reminder: stability is not the same as accuracy; the step size must also resolve the scale on which the solution changes.

### 詳解 2：中心差分最佳步長

步驟一，中心差分截斷誤差正比步長平方，係數含三階導數。
步驟二，捨入誤差約機器精度除步長，步長越小反而越大。
步驟三，兩誤差相等時總誤差最小，最佳步長約機器精度的三分之一次方。
雙精度機器精度約二乘十的負十六次方，最佳步長約六乘十的負六次方。
此時導數誤差約十的負十一次方量級，遠好於前向差分。
單位檢查：步長與自變量同單位，誤差與導數同單位。
極限檢查：步長過大截斷主導，過小捨入主導，中間有最小值。

Step one: the truncation error of the central difference is proportional to the square of the step size, with a coefficient containing the third derivative. Step two: the round-off error is approximately the machine precision divided by the step size, so the smaller the step size, the larger it becomes. Step three: the total error is smallest when the two errors are equal, and the optimal step size is approximately the cube root (one-third power) of the machine precision. For double precision the machine precision is about two times ten to the negative sixteenth power (2 x 10^-16), and the optimal step size is about six times ten to the negative sixth power (6 x 10^-6). The derivative error is then of the order of ten to the negative eleventh power (10^-11), far better than the forward difference. Unit check: the step size has the same units as the independent variable, and the error has the same units as the derivative. Limit check: when the step size is too large truncation dominates, when it is too small round-off dominates, and there is a minimum in between.

### 詳解 3：共軛梯度迭代次數

步驟一，收斂率由條件數平方根決定，誤差每步約乘縮減因子。
條件數一萬時平方根一百，縮減因子約零點九八。
步驟二，要把誤差降到十的負六次方，需約七百次迭代量級。
步驟三，用預條件子把有效條件數降到一百，迭代次數降至約七十。
單位檢查：條件數與迭代次數皆無量綱。
極限檢查：條件數為一即單位矩陣，一步收斂，與理論一致。
誤差來源：特徵值聚集時實際收斂快於上界估計，上界是保守的。

Step one: the convergence rate is determined by the square root of the condition number, and at each step the error is multiplied by approximately the reduction factor. When the condition number is ten thousand (10000), its square root is one hundred (100) and the reduction factor is about 0.98. Step two: to reduce the error to ten to the negative sixth power (10^-6) requires on the order of seven hundred (700) iterations. Step three: using a preconditioner to reduce the effective condition number to one hundred (100) reduces the number of iterations to about seventy (70). Unit check: both the condition number and the number of iterations are dimensionless. Limit check: a condition number of one means the identity matrix, which converges in one step, consistent with theory. Source of error: when the eigenvalues are clustered, actual convergence is faster than the upper-bound estimate; the upper bound is conservative.

### 詳解 4：擴散格式穩定條件

步驟一，設傅里葉模式代入顯式擴散格式，求放大因子。
步驟二，最危險模式波數最高，放大因子等於一減四倍比值。
步驟三，穩定要求比值不大於二分之一，即時間步長受格距平方限制。
例：擴散係數零點零一，格距零點零一，時間步長上限零點零零五。
單位檢查：擴散係數長度平方除時間，比值無量綱。
極限檢查：格距減半步長變四分之一，總成本約八倍。
誤差提醒：三維時限制更嚴，比值上限變六分之一。

Step one: assume a Fourier mode and substitute it into the explicit diffusion scheme to find the amplification factor. Step two: the most dangerous mode has the highest wavenumber, and its amplification factor equals one minus four times the ratio. Step three: stability requires the ratio to be no greater than one half (1/2), that is, the time step is restricted by the square of the grid spacing. Example: with a diffusion coefficient of 0.01 and a grid spacing of 0.01, the upper limit on the time step is 0.005. Unit check: the diffusion coefficient has units of length squared divided by time, and the ratio is dimensionless. Limit check: halving the grid spacing makes the step size one quarter as large, and the total cost is about eight times as great. Error reminder: in three dimensions the restriction is stricter, and the upper limit on the ratio becomes one sixth (1/6).

### 詳解 5：蒙地卡羅樣本數

步驟一，標準誤等於樣本標準差除樣本數平方根。
設標準差二，要求標準誤零點零一。
步驟二，樣本數等於標準差除目標誤差再平方，即二百平方等於四萬。
步驟三，若用重要性抽樣把標準差降到零點五，樣本只需二千五百。
單位檢查：標準差與估計量同單位，樣本數無量綱。
極限檢查：樣本趨向無限標準誤趨向零，符合大數定律。
誤差提醒：標準誤是統計不確定度，偏差來自抽樣分布錯誤時不會消失。

Step one: the standard error equals the sample standard deviation divided by the square root of the number of samples. Suppose the standard deviation is two (2) and a standard error of 0.01 is required. Step two: the number of samples equals the standard deviation divided by the target error, squared, that is, two hundred squared (200^2) equals forty thousand (40000). Step three: if importance sampling reduces the standard deviation to 0.5, only two thousand five hundred (2500) samples are needed. Unit check: the standard deviation has the same units as the quantity being estimated, and the number of samples is dimensionless. Limit check: as the number of samples tends to infinity, the standard error tends to zero, in accordance with the law of large numbers. Error reminder: the standard error is statistical uncertainty; bias arising from an incorrect sampling distribution does not disappear.

### 詳解 6：牛頓法二次收斂

步驟一，求二的平方根，函數為自變量平方減二，導數二倍自變量。
初值一點五，迭代得一點四一六七，再迭代得一點四一四二一六。
步驟二，誤差由零點零八六降到零點零零二五，再降到約二乘十的負六次方。
步驟三，誤差近似平方縮小，正是二次收斂的標誌。
單位檢查：本例無量綱，一般情形函數除導數得自變量單位。
極限檢查：初值取零導數為零，方法失效，需要保護與備用策略。
誤差來源：多重根時收斂降為線性，需修正公式或加速。

Step one: to find the square root of two (2), the function is the square of the independent variable minus two, and the derivative is twice the independent variable. With an initial value of 1.5, iteration gives 1.4167, and iterating again gives 1.414216. Step two: the error falls from 0.086 to 0.0025, and then to about two times ten to the negative sixth power (2 x 10^-6). Step three: the error shrinks approximately as its square, which is precisely the signature of quadratic convergence. Unit check: this example is dimensionless; in general, dividing the function by the derivative gives the units of the independent variable. Limit check: with an initial value of zero the derivative is zero and the method fails, so safeguards and a fallback strategy are needed. Source of error: at a multiple root the convergence drops to linear, and a corrected formula or acceleration is needed.

### 詳解 7：理查森外推

步驟一，梯形法二階精度，步長一與零點五的結果分別為十點二與十點零五。
步驟二，真值展開主誤差正比步長平方，外推消去主項。
計算：四倍細步結果減粗步結果再除三，得十點零零。
步驟三，外推結果比兩者都準，前提是已進入漸近區間。
單位檢查：外推是線性組合，單位與原結果相同。
極限檢查：步長趨向零外推值趨向真值，一致。
誤差提醒：函數不光滑時誤差展開不成立，外推可能放大誤差。

Step one: the trapezoidal rule is second-order accurate, and the results with step sizes of one (1) and 0.5 are 10.2 and 10.05 respectively. Step two: in the expansion of the true value the leading error is proportional to the square of the step size, and extrapolation cancels the leading term. Calculation: four times the fine-step result minus the coarse-step result, divided by three, gives 10.00. Step three: the extrapolated result is more accurate than both, provided the asymptotic regime has been reached. Unit check: extrapolation is a linear combination, so its units are the same as those of the original results. Limit check: as the step size tends to zero, the extrapolated value tends to the true value, consistently. Error reminder: when the function is not smooth, the error expansion does not hold, and extrapolation may amplify the error.

### 詳解 8：梯形與辛普森求積

步驟一，梯形法全域誤差二階，辛普森法四階，前提函數夠光滑。
步驟二，區間數加倍，梯形誤差降為四分之一，辛普森降為十六分之一。
步驟三，週期函數用梯形法反而指數收斂，是重要例外。
單位檢查：積分單位為函數值乘自變量單位。
極限檢查：函數為常數兩法皆精確；三次多項式辛普森精確。
誤差來源：端點奇異性使高階方法失效，需變換變量或自適應求積。

Step one: the global error of the trapezoidal rule is second order and that of Simpson's rule is fourth order, provided the function is sufficiently smooth. Step two: doubling the number of intervals reduces the trapezoidal error to one quarter and the Simpson error to one sixteenth. Step three: for a periodic function the trapezoidal rule instead converges exponentially, which is an important exception. Unit check: the units of an integral are the function value multiplied by the units of the independent variable. Limit check: for a constant function both rules are exact; for a cubic polynomial Simpson's rule is exact. Source of error: an endpoint singularity makes high-order methods fail, so a change of variable or adaptive quadrature is needed.

### 詳解 9：最小二乘與奇異值分解

步驟一，超定系統無精確解，求殘差範數最小的近似解。
步驟二，正規方程條件數平方放大，數值上不如 QR 或奇異值分解穩健。
步驟三，奇異值分解把小奇異值截斷，同時正則化病態問題。
例：最小奇異值十的負八次方，截斷後解範數大幅下降而殘差幾乎不變。
單位檢查：殘差與右端項同單位，奇異值單位由矩陣元素決定。
極限檢查：矩陣滿秩且條件良好時三法結果一致。
誤差提醒：正則化參數要用交叉驗證或 L 曲線選，不能憑感覺。

Step one: an overdetermined system has no exact solution, so find the approximate solution that minimizes the norm of the residual. Step two: the normal equations square the condition number and amplify it, so numerically they are less robust than QR or the singular value decomposition. Step three: the singular value decomposition truncates the small singular values, regularizing the ill-conditioned problem at the same time. Example: when the smallest singular value is ten to the negative eighth power (10^-8), after truncation the norm of the solution falls greatly while the residual is almost unchanged. Unit check: the residual has the same units as the right-hand side, and the units of the singular values are determined by the entries of the matrix. Limit check: when the matrix has full rank and is well conditioned, the results of the three methods agree. Error reminder: the regularization parameter must be chosen by cross-validation or an L-curve, not by feel.

### 詳解 10：隱式歐拉解剛性方程

步驟一，方程斜率負一千乘狀態，隱式格式未知量在兩邊。
步驟二，整理得新狀態等於舊狀態除一加一千倍步長。
取步長零點一，分母一百零一，新狀態約舊狀態百分之一，穩定衰減。
步驟三，步長再大放大因子仍小於一，無條件穩定得證。
單位檢查：分母無量綱，狀態單位不變。
極限檢查：步長趨向無限新狀態趨向零，與真解長時間行為一致。
誤差提醒：一階精度使大步長結果雖穩定但不準，瞬態解析需小步長。

Step one: the slope of the equation is negative one thousand (-1000) times the state, and in the implicit scheme the unknown appears on both sides. Step two: rearranging, the new state equals the old state divided by one plus one thousand times the step size. Taking a step size of 0.1, the denominator is one hundred and one (101), and the new state is about one percent (1%) of the old state, a stable decay. Step three: however large the step size, the amplification factor remains less than one, which proves unconditional stability. Unit check: the denominator is dimensionless, and the units of the state are unchanged. Limit check: as the step size tends to infinity, the new state tends to zero, consistent with the long-time behaviour of the true solution. Error reminder: first-order accuracy means that with a large step size the result is stable but inaccurate; resolving the transient requires a small step size.

## 實作與驗證提示 / Implementation and Verification Notes

寫求解器先寫測試：已知解析解的問題、守恆量檢查與網格收斂研究。
浮點比較用相對容差，不要直接判斷兩浮點數相等。
記錄隨機種子、容差、步長與迭代次數，結果才可重現。
先做一維小問題驗證，再放大到二維三維，錯誤定位成本低得多。
效能分析先量測再優化，瓶頸通常在矩陣運算與記憶體存取。
版本控制保存參數檔與輸出摘要，模擬結果要能追溯到程式版本。

When writing a solver, write the tests first: problems with known analytical solutions, checks of conserved quantities, and grid-convergence studies. Compare floating-point numbers using a relative tolerance; do not directly test whether two floating-point numbers are equal. Record the random seed, the tolerance, the step size, and the number of iterations, so that the result is reproducible. First validate on a small one-dimensional problem, then scale up to two and three dimensions; the cost of locating errors is much lower that way. For performance analysis, measure first and optimize afterwards; the bottleneck is usually in matrix operations and memory access. Use version control to save the parameter files and output summaries, so that simulation results can be traced back to the version of the code.

```python
# Newton iteration with safeguard, text only
def newton(f, df, x, tol=1e-12):
    for _ in range(50):
        step = f(x) / df(x)
        x = x - step
        if abs(step) < tol:
            return x
    return x
```

## 一頁總結 / One-Page Summary

計算方法的核心是誤差管理：離散化、截斷、捨入與迭代誤差都要量化。
顯式方法便宜但受穩定性限制，隱式方法昂貴但適合剛性問題。
線性代數是骨幹，稀疏迭代加預條件子處理大型系統。
蒙地卡羅以平方根收斂換取維度無關性，高維問題不可替代。
高階方法對光滑解極有效，間斷問題需要穩健低階格式與限制器。
快速傅里葉變換使譜方法與訊號處理實用化，成本由平方降到線性對數。
驗證靠解析基準、守恆檢查與網格收斂，沒有驗證的結果不可信。
選方法看結構：剛性、稀疏性、光滑性、維度與容差，順序不可顛倒。

The core of computational methods is error management: discretization, truncation, round-off, and iteration errors must all be quantified. Explicit methods are cheap but limited by stability, while implicit methods are expensive but suited to stiff problems. Linear algebra is the backbone, and sparse iteration with a preconditioner handles large systems. Monte Carlo trades square-root convergence for independence from dimension, and is irreplaceable for high-dimensional problems. High-order methods are extremely effective for smooth solutions, while discontinuous problems need robust low-order schemes and limiters. The fast Fourier transform makes spectral methods and signal processing practical, reducing the cost from quadratic to linearithmic (linear times logarithmic). Validation relies on analytical benchmarks, conservation checks, and grid convergence; a result without validation cannot be trusted. Choose a method by structure: stiffness, sparsity, smoothness, dimension, and tolerance, and the order must not be reversed.

## 延伸閱讀 / Further Reading

- Trefethen and Bau, Numerical Linear Algebra — 線性代數數值方法的經典入門。
- Press et al., Numerical Recipes — 演算法實作與實務經驗的百科。
- LeVeque, Finite Difference Methods — 偏微分方程差分格式與穩定性。
- Hairer and Wanner, Solving Ordinary Differential Equations — 剛性方程的權威專著。
- Trefethen, Spectral Methods in MATLAB — 譜方法的實作導向教材。
- MIT OpenCourseWare 18.330 Introduction to Numerical Analysis — 公開課程材料。
