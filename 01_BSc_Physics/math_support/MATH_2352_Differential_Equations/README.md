# MATH 2352 — Differential Equations 微分方程（進階）

> HKUST MATH 2352 · Sequel to MATH 2351 · Series solutions, special functions, Laplace transforms, systems, stability, Sturm–Liouville theory and boundary value problems

本章是微分方程的進階續篇。初階課程通常處理一階方程、常係數二階線性方程與簡單的初值問題，重點在於求得顯式公式；本章則把問題推進到變係數、奇異點、特殊函數、方程組與邊界值問題，重點轉為理解解的結構：解空間有多大、奇異點如何限制解的形狀、邊界條件如何挑選出離散的本徵值，以及同一套數學如何同時描述弦振動、熱傳導與量子諧振子。學完本章，讀者應能判斷一個方程屬於哪一類、應該用哪種工具、以及答案在物理上是否合理。

This chapter is the advanced sequel in differential equations. An introductory course usually treats first-order equations, second-order linear equations with constant coefficients, and simple initial value problems, with the emphasis on explicit formulas. Here the questions move on to variable coefficients, singular points, special functions, systems, and boundary value problems, and the emphasis shifts to the structure of solutions: how large the solution space is, how singularities constrain the shape of solutions, how boundary conditions select discrete eigenvalues, and how one body of mathematics describes a vibrating string, heat conduction, and the quantum harmonic oscillator at once. After this chapter, the reader should be able to classify an equation, choose the right tool, and judge whether an answer is physically reasonable.

貫穿全章的主線是線性。線性方程的解可以疊加，齊次解構成向量空間，非齊次解是特解加上齊次空間，於是微分算子與矩陣成為同一種對象：它們都有核、像、本徵值與本徵函數。非線性方程則失去疊加原理，必須改用相平面、線性化與李雅普諾夫函數來理解長期行為。把這兩條線對照著學，才能看清哪些結論來自線性代數、哪些必須訴諸動力系統的幾何直覺，兩者在物理應用中又如何互相補足。

The thread running through the whole chapter is linearity. Solutions of a linear equation can be superposed: homogeneous solutions form a vector space, and the general inhomogeneous solution is one particular solution plus that space, so a differential operator and a matrix become the same kind of object, each with a kernel, a range, eigenvalues, and eigenfunctions. Nonlinear equations lose superposition and must be understood through phase planes, linearisation, and Lyapunov functions to capture long-term behaviour. Studying the two lines side by side shows which conclusions come from linear algebra, which need the geometric intuition of dynamical systems, and how the two complement each other in physical applications.

閱讀方法上，建議每遇到一個新方法就問三個問題：它把什麼困難轉換成了什麼較容易的問題、轉換付出了什麼代價、以及失效的條件是什麼。級數解把求函數換成求係數的遞推，代價是收斂半徑受最近奇異點限制；拉普拉斯變換把微分換成乘法，代價是只適合半無窮時間與因果輸入；分離變數把偏微分方程換成常微分方程本徵值問題，代價是幾何必須可分離。這種「轉換—代價—失效」的眼光，是進階課程與初階公式背誦之間最關鍵的差別。

As a reading strategy, ask three questions of every new method: what difficulty does it convert into what easier problem, what price does the conversion exact, and under what conditions does it fail? Series solutions trade finding a function for finding recurrence relations among coefficients, at the price of a radius of convergence limited by the nearest singularity. The Laplace transform trades differentiation for multiplication, at the price of suiting only semi-infinite time and causal inputs. Separation of variables trades a partial differential equation for an ordinary differential eigenvalue problem, at the price of requiring separable geometry. This "conversion, price, failure" viewpoint is the sharpest difference between an advanced course and introductory formula memorisation.

## 雙語關鍵概念表 Bilingual Key Concepts

| English | 中文 | Meaning | 意義 |
|---|---|---|---|
| Ordinary point | 常點 | Coefficients analytic there | 係數在該點解析，可用泰勒級數 |
| Singular point | 奇異點 | Leading coefficient vanishes | 首項係數為零，解可能非解析 |
| Regular singular point | 正則奇異點 | Mild singularity, Frobenius applies | 奇異性溫和，適用弗羅貝尼烏斯法 |
| Irregular singular point | 非正則奇異點 | Severe singularity, asymptotics needed | 奇異性強，需漸近方法 |
| Indicial equation | 指標方程 | Quadratic fixing leading exponent | 決定首項指數的二次方程 |
| Frobenius series | 弗羅貝尼烏斯級數 | $x^r$ times a power series | $x^r$ 乘冪級數形式的解 |
| Radius of convergence | 收斂半徑 | Distance to nearest singularity | 到最近奇異點的距離 |
| Bessel function | 貝塞爾函數 | Cylindrical-wave radial solution | 圓柱波的徑向解 |
| Legendre polynomial | 勒讓德多項式 | Spherical angular solution | 球面角向解 |
| Generating function | 生成函數 | One function encoding all orders | 一個函數編碼所有階數 |
| Laplace transform | 拉普拉斯變換 | Integral transform to $s$-domain | 積分變換至 $s$ 域 |
| Transfer function | 傳遞函數 | Output over input in $s$-domain | $s$ 域中輸出與輸入之比 |
| Convolution | 卷積 | Integral of product of shifted functions | 平移函數乘積的積分 |
| Pole | 極點 | Singularity of transformed solution | 變換後解的奇異點 |
| Fundamental matrix | 基本矩陣 | Matrix of independent solutions | 獨立解組成的矩陣 |
| Eigenvalue | 本徵值 | Scalar in $A\mathbf{v}=\lambda\mathbf{v}$ | $A\mathbf{v}=\lambda\mathbf{v}$ 中的標量 |
| Phase plane | 相平面 | Trajectories in state space | 狀態空間中的軌跡圖 |
| Equilibrium point | 平衡點 | State with zero derivative | 導數為零的狀態 |
| Node / saddle / spiral | 結點／鞍點／螺線點 | Types of linear equilibrium | 線性平衡點的類型 |
| Limit cycle | 極限環 | Isolated closed trajectory | 孤立的閉合軌跡 |
| Lyapunov stability | 李雅普諾夫穩定性 | Staying near equilibrium forever | 永遠停留在平衡點附近 |
| Sturm–Liouville problem | 施圖姆—劉維爾問題 | Eigenvalue problem with weight | 帶權函數的本徵值問題 |
| Weight function | 權函數 | Defines orthogonality inner product | 定義正交內積 |
| Eigenfunction expansion | 本徵函數展開 | Series in orthogonal eigenfunctions | 以正交本徵函數展開 |
| Boundary value problem | 邊界值問題 | Conditions at both ends | 兩端都給條件的問題 |
| Separation of variables | 分離變數法 | Product ansatz splitting PDE | 乘積假設拆解偏微分方程 |
| Fourier series | 傅立葉級數 | Expansion in sines and cosines | 以正弦與餘弦展開 |
| Green's function | 格林函數 | Response to a point source | 對點源的響應 |
| Wronskian | 朗斯基行列式 | Tests linear independence | 檢驗線性獨立性 |
| Resonance | 共振 | Forcing at a natural frequency | 以固有頻率驅動 |

## 五個核心心智模型 Five Core Mental Models

### 心智模型 1：奇異點決定解的形狀

在變係數方程中，係數的解析性就是解的解析性。於常點附近，兩個線性獨立解都是解析函數，泰勒級數逐項可解；於正則奇異點，解至多帶一個冪次因子 $x^r$ 與可能的對數項，指標方程的兩根之差決定對數是否出現；於非正則奇異點，解可以有本性奇異性，級數往往發散，只能用漸近展開。因此拿到方程先分類奇異點，等於先知道了答案的「物種」，之後的計算只是把係數填進去，這正是弗羅貝尼烏斯理論最深刻的啟示。

In a variable-coefficient equation, the analyticity of the coefficients controls the analyticity of the solutions. Near an ordinary point both independent solutions are analytic and Taylor series work term by term. Near a regular singular point a solution carries at most a power factor $x^r$ and possibly a logarithm, with the difference of the indicial roots deciding whether the logarithm appears. Near an irregular singular point solutions may have essential singularities, series typically diverge, and only asymptotic expansions survive. Classifying the singular points first therefore tells you the "species" of the answer before any computation; filling in coefficients comes afterwards. This is the deepest lesson of Frobenius theory.

### 心智模型 2：變換把微分換成代數

拉普拉斯變換與傅立葉級數共享同一個想法：選一組基底，使微分算子在該基底下變成乘法。指數函數是平移不變算子的本徵函數，所以常係數方程在 $s$ 域變成代數方程，初值自動編碼進去，卷積變成乘積。代價是變換只看見半無窮時間軸與指數階函數，且逆變換要靠部分分式與留數。理解這一點，就能預判拉普拉斯法何時無敵（分段輸入、衝擊、延遲）與何時笨拙（變係數、邊界值問題）。

The Laplace transform and Fourier series share one idea: choose a basis in which the differential operator becomes multiplication. Exponentials are eigenfunctions of translation-invariant operators, so a constant-coefficient equation becomes algebraic in the $s$-domain, initial values are encoded automatically, and convolution becomes a product. The price is that the transform sees only the semi-infinite time axis and functions of exponential order, and inversion relies on partial fractions and residues. Seeing this lets you predict when Laplace methods are unbeatable (piecewise inputs, impulses, delays) and when they are clumsy (variable coefficients, boundary value problems).

### 心智模型 3：系統即幾何，軌跡即答案

把二階方程寫成一階系統 $\mathbf{x}'=A\mathbf{x}$ 後，解不再只是一條公式，而是一族在相平面中流動的軌跡。本徵值的符號與虛實決定平衡點是結點、鞍點、中心還是螺線點；特徵向量給出趨近與逃離的方向。非線性系統在平衡點附近由雅可比矩陣線性化主導（雙曲情形），遠離平衡點則可能出現極限環等全局結構。這種幾何眼光解釋了為什麼許多物理問題只需要定性結論：穩定與否、振盪與否、是否被吸引到某個週期，往往比顯式解更重要。

Writing a second-order equation as a first-order system $\mathbf{x}'=A\mathbf{x}$ turns solutions from mere formulas into a family of trajectories flowing in the phase plane. The signs and imaginary parts of the eigenvalues decide whether an equilibrium is a node, saddle, centre, or spiral, and the eigenvectors give the directions of approach and escape. A nonlinear system near an equilibrium is governed by its Jacobian linearisation in the hyperbolic case, while far away global structures such as limit cycles can appear. This geometric viewpoint explains why many physical questions need only qualitative conclusions: whether the system is stable, whether it oscillates, and whether it is attracted to a cycle often matter more than an explicit formula.

### 心智模型 4：邊界條件把連續譜切成離散本徵值

初值問題的解由初始數據連續地決定，邊界值問題卻常常只在離散的參數值下有非平凡解。弦的兩端固定，允許的波長被量化，頻率成整數倍；球面上的角向方程要求解在兩極正則，於是角量子數只能取整數。施圖姆—劉維爾理論把這件事一般化：自伴算子加邊界條件給出實本徵值、正交本徵函數與完備展開，於是任意初值都能分解成模態之和。量子力學的能級離散化，本質上正是同一個數學現象。

Solutions of an initial value problem depend continuously on the initial data, but a boundary value problem often admits nontrivial solutions only at discrete parameter values. A string fixed at both ends has quantised wavelengths and frequencies in integer multiples; the angular equation on a sphere requires regularity at both poles, forcing the angular quantum number to be an integer. Sturm–Liouville theory generalises this: a self-adjoint operator with boundary conditions yields real eigenvalues, orthogonal eigenfunctions, and complete expansions, so arbitrary initial data decompose into modes. The discreteness of quantum energy levels is, at heart, exactly the same mathematical phenomenon.

### 心智模型 5：特殊函數是「被命名的解」

貝塞爾函數、勒讓德多項式、埃爾米特多項式並非憑空發明的符號，而是物理幾何強迫我們反覆遇見的同一批方程的解：圓柱對稱給貝塞爾方程，球對稱給勒讓德方程，諧振子給埃爾米特方程。給它們命名、列表遞推關係與正交性，等於把無窮多次級數計算壓縮成可查的工具箱。專家的做法不是每次重推，而是辨認方程的標準形、查漸近行為與零點分布，再把邊界條件翻譯成對階數與係數的選擇。

Bessel functions, Legendre polynomials, and Hermite polynomials are not symbols invented from nowhere; they are solutions of the same equations that physical geometry forces us to meet repeatedly. Cylindrical symmetry gives Bessel's equation, spherical symmetry gives Legendre's equation, and the harmonic oscillator gives Hermite's equation. Naming them and tabulating their recurrences and orthogonality compresses infinitely many series computations into a lookup toolbox. The expert move is not to re-derive each time, but to recognise the standard form, recall asymptotics and zeros, and translate boundary conditions into choices of order and coefficients.


## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧 1：解析解優先，還是數值與定性分析優先？

解析派的最強論點是：閉式解或級數解揭示參數依賴的全部結構，本徵值如何隨邊界移動、共振峰多寬、奇異點附近如何發散，都能從公式讀出，而且解析結果可以驗證任何數值程式。貝塞爾函數的零點表、勒讓德多項式的遞推，正是這種可重用知識的典範。沒有解析骨架，數值結果只是一堆無法外推的數字，換一個參數就要全部重算，也難以判斷誤差來自物理還是來自離散化。

The strongest argument of the analytic camp is that closed-form or series solutions reveal the full parameter dependence: how eigenvalues move with the boundary, how wide a resonance peak is, and how solutions diverge near a singularity can all be read off the formula, and analytic results can validate any numerical code. Tables of Bessel zeros and Legendre recurrences exemplify such reusable knowledge. Without an analytic skeleton, numerical output is a pile of numbers that cannot be extrapolated; change one parameter and everything must be recomputed, and it is hard to tell whether an error comes from physics or from discretisation.

數值與定性派的最強論點是：真實物理方程多半非線性、變係數且幾何不規則，解析解根本不存在，堅持求公式等於放棄問題。相平面分析能證明極限環存在而不必求出它，數值積分能處理任意輸入與複雜邊界，現代計算更使參數掃描變得廉價。他們認為理解應該以「能預測行為」為準：穩定性、吸引域與分岔圖比一條寫不完的級數更接近工程與實驗真正需要的答案。

The strongest argument of the numerical and qualitative camp is that real physical equations are mostly nonlinear, with variable coefficients and irregular geometry, so analytic solutions simply do not exist, and insisting on formulas means abandoning the problem. Phase-plane analysis can prove a limit cycle exists without finding it, numerical integration handles arbitrary inputs and complex boundaries, and modern computing makes parameter sweeps cheap. They argue that understanding should mean being able to predict behaviour: stability, basins of attraction, and bifurcation diagrams come closer to what engineering and experiment actually need than an endless series.

### 根本分歧 2：線性化是否足以理解非線性系統？

線性化派的最強論點來自哈特曼—格羅布曼定理：雙曲平衡點附近，非線性流與其線性化拓撲共軛，因此結點、鞍點、螺線點的分類是嚴格的而非近似的直覺。工程控制幾乎全部建立在此之上，增益裕度、極點配置與頻率響應都是線性理論的語言，而且在工作點附近的小訊號分析確實精確預測了放大器與飛行器的行為。離開線性化，我們連「穩定」一詞都難以量化。

The strongest argument of the linearisation camp comes from the Hartman–Grobman theorem: near a hyperbolic equilibrium the nonlinear flow is topologically conjugate to its linearisation, so the node–saddle–spiral classification is rigorous rather than approximate intuition. Almost all of control engineering rests on this, with gain margins, pole placement, and frequency response all speaking the language of linear theory, and small-signal analysis around an operating point genuinely predicts amplifiers and aircraft. Without linearisation we could barely even quantify the word "stable".

全局動力學派的最強論點是：線性化在中心、極限環、混沌與大擾動面前系統性失效，而這些恰是自然界最有趣的現象。范德波爾振盪器的自激振盪、洛倫茲系統的敏感依賴、生物種群的週期爆發，都無法從任何單一平衡點的雅可比矩陣讀出。他們主張相空間的全局幾何——吸引子、分隔線、分岔——才是非線性世界的正確本體，線性化只是其中一張局部地圖，把地圖當領土是範疇錯誤。

The strongest argument of the global-dynamics camp is that linearisation fails systematically for centres, limit cycles, chaos, and large perturbations, which are precisely nature's most interesting phenomena. The self-sustained oscillation of the van der Pol oscillator, the sensitive dependence of the Lorenz system, and periodic outbreaks in populations cannot be read off any single Jacobian. They argue that the global geometry of phase space — attractors, separatrices, bifurcations — is the correct ontology for the nonlinear world, and linearisation is only one local map; mistaking the map for the territory is a category error.

### 根本分歧 3：特殊函數應背誦工具箱，還是每次從級數重建？

工具箱派的最強論點是效率與可靠性：貝塞爾函數的遞推、勒讓德多項式的生成函數、誤差函數的漸近式經過兩個世紀檢驗，查表或呼叫函式庫遠比現場重推級數少出錯，物理學家應該把腦力留給建模與邊界條件。他們指出，正如沒人每次重推三角函數的加法公式，特殊函數的成熟正意味著它已成為語言的一部分，流利使用即是理解的表現，而非理解的替代品。

The strongest argument of the toolbox camp is efficiency and reliability: Bessel recurrences, Legendre generating functions, and error-function asymptotics have been tested for two centuries, and consulting tables or library functions is far less error-prone than re-deriving series on the spot, so physicists should save their effort for modelling and boundary conditions. Just as nobody re-derives the sine addition formula each time, they note, the maturity of special functions means they have become part of the language; fluent use is a form of understanding, not a substitute for it.

重建派的最強論點是：只會查表的人無法判斷級數在哪裡收斂、對數項何時出現、或階數非整數時第二解為何奇異，於是在新幾何或新邊界條件面前束手無策。弗羅貝尼烏斯方法本身才是可遷移的技能，特殊函數只是它在標準方程上的產物；親手推過一次貝塞爾級數的人，面對艾里方程或馬蒂厄方程時知道從哪裡下手。他們認為工具箱應該是推導的終點而非起點，否則知識脆弱且不可遷移。

The strongest argument of the reconstruction camp is that someone who only looks things up cannot judge where a series converges, when a logarithm appears, or why the second solution is singular for non-integer order, and is helpless before a new geometry or new boundary conditions. The Frobenius method itself is the transferable skill; special functions are merely its output on standard equations. Someone who has derived the Bessel series by hand knows where to start on Airy's or Mathieu's equation. The toolbox, they argue, should be the endpoint of derivation rather than its starting point, otherwise knowledge is fragile and non-transferable.

## 十個深度問題 Ten Deep Questions

1. 深度問題：為什麼級數解的收斂半徑由複平面上最近的奇異點決定，即使實軸上看不見該奇異點？
   Deep question: Why is the radius of convergence set by the nearest singularity in the complex plane, even when that singularity is invisible on the real axis?
2. 深度問題：指標方程兩根相差整數時，對數項為什麼「可能」而非「必然」出現？
   Deep question: When the indicial roots differ by an integer, why does a logarithm only possibly, not necessarily, appear?
3. 深度問題：貝塞爾方程在原點的第二解為何發散，而這在圓柱波物理中意味著什麼？
   Deep question: Why does the second solution of Bessel's equation diverge at the origin, and what does that mean for cylindrical waves?
4. 深度問題：拉普拉斯變換為何天然編碼初值與因果性，卻不適合邊界值問題？
   Deep question: Why does the Laplace transform naturally encode initial values and causality, yet suit boundary value problems poorly?
5. 深度問題：傳遞函數的極點位置如何同時決定穩定性、衰減率與振盪頻率？
   Deep question: How do the pole locations of a transfer function simultaneously determine stability, decay rate, and oscillation frequency?
6. 深度問題：矩陣不可對角化時，廣義特徵向量為何帶來 $t e^{\lambda t}$ 項？
   Deep question: When a matrix is not diagonalisable, why do generalised eigenvectors produce terms like $t e^{\lambda t}$?
7. 深度問題：中心與螺線點在線性化下難以區分時，非線性項如何裁決長期行為？
   Deep question: When linearisation cannot distinguish a centre from a spiral, how do nonlinear terms decide the long-term behaviour?
8. 深度問題：施圖姆—劉維爾本徵函數為何必正交，且本徵值必為實數？
   Deep question: Why must Sturm–Liouville eigenfunctions be orthogonal and their eigenvalues real?
9. 深度問題：分離變數得到的模態展開中，傅立葉係數為何是投影而非擬合？
   Deep question: In a modal expansion from separation of variables, why are Fourier coefficients projections rather than fits?
10. 深度問題：量子諧振子的能級等間距，如何從埃爾米特方程的終止條件讀出？
    Deep question: How does the equal spacing of quantum harmonic oscillator levels follow from the termination condition of Hermite's equation?


## Deep Dive 1：級數解與弗羅貝尼烏斯方法

考慮標準形 $y''+p(x)y'+q(x)y=0$。若 $x_0$ 是常點，即 $p,q$ 在 $x_0$ 解析，則存在兩個解析解，泰勒係數由遞推逐個決定，收斂半徑至少到最近奇異點的距離。若 $x_0$ 是正則奇異點，即 $(x-x_0)p$ 與 $(x-x_0)^2q$ 解析，則弗羅貝尼烏斯定理保證至少一個形如 $(x-x_0)^r\sum a_n(x-x_0)^n$ 的解，指標方程由最低次冪的係數給出。方法的第一步永遠是分類，第二步才是代入級數比較係數，順序不可顛倒。

Consider the standard form $y''+p(x)y'+q(x)y=0$. If $x_0$ is an ordinary point, meaning $p$ and $q$ are analytic there, two analytic solutions exist, their Taylor coefficients are fixed recursively, and the radius of convergence reaches at least to the nearest singularity. If $x_0$ is a regular singular point, meaning $(x-x_0)p$ and $(x-x_0)^2q$ are analytic, Frobenius's theorem guarantees at least one solution of the form $(x-x_0)^r\sum a_n(x-x_0)^n$, with the indicial equation coming from the lowest power. The first step is always classification and only the second is substituting the series and matching coefficients; the order must not be reversed.

$$r(r-1)+p_0 r+q_0=0,\qquad p_0=\lim_{x\to x_0}(x-x_0)p(x),\quad q_0=\lim_{x\to x_0}(x-x_0)^2q(x)$$

指標根 $r_1,r_2$ 的關係決定第二解的形狀：兩根之差非整數時，兩個弗羅貝尼烏斯級數直接給出基底；兩根相等時，第二解必含對數；兩根相差正整數時，對數可能出現也可能不出現，取決於遞推在臨界步是否相容。貝塞爾方程在階數為整數時是相容性失敗的著名例子，而某些方程（如某些超幾何參數）則幸運地避開對數。把這三種情形記成決策樹，比背誦任何單一公式都更耐用。

The relation between the indicial roots $r_1,r_2$ determines the shape of the second solution. If their difference is not an integer, two Frobenius series directly give a basis. If the roots are equal, the second solution must contain a logarithm. If they differ by a positive integer, a logarithm may or may not appear, depending on whether the recurrence is compatible at the critical step. Bessel's equation of integer order is the famous case where compatibility fails, while some equations, such as certain hypergeometric parameters, luckily avoid the logarithm. Remembering these three cases as a decision tree is more durable than memorising any single formula.

```mermaid
flowchart TD
    A["Classify the point x0"] --> B{"p and q analytic?"}
    B -->|"Yes: ordinary"| C["Taylor series, two analytic solutions"]
    B -->|"No"| D{"xp and x squared q analytic?"}
    D -->|"Yes: regular singular"| E["Frobenius series, indicial roots"]
    D -->|"No: irregular singular"| F["Asymptotic expansion, Stokes phenomenon"]
    E --> G{"Root difference integer?"}
    G -->|"No"| H["Two Frobenius solutions"]
    G -->|"Yes or equal"| I["Check logarithm term"]
```

收斂半徑的複分析根源值得強調：冪級數在複平面上是圓盤，邊界由最近奇異點卡住。方程 $y''+y=0$ 的解處處解析，級數處處收斂；而 $(1+x^2)y''+2xy'=0$ 在實軸上毫無異狀，解 $\arctan x$ 的級數卻只在 $|x|<1$ 收斂，因為奇異點藏在 $x=\pm i$。這解釋了為何實變數課程必須借用複數的眼光，也提醒數值計算者：級數在收斂圓外不是「不準」，而是根本發散，必須換展開中心或改用其他方法。

The complex-analytic root of the radius of convergence deserves emphasis: a power series lives on a disc in the complex plane whose boundary is blocked by the nearest singularity. Solutions of $y''+y=0$ are entire and their series converge everywhere, whereas $(1+x^2)y''+2xy'=0$ looks perfectly tame on the real axis, yet the series for $\arctan x$ converges only for $|x|<1$ because the singularities hide at $x=\pm i$. This explains why a real-variable course must borrow complex eyes, and warns numerical practitioners that outside the disc a series is not merely inaccurate but divergent; one must move the centre or change method.

## Deep Dive 2：特殊函數——貝塞爾與勒讓德

貝塞爾方程 $x^2y''+xy'+(x^2-\nu^2)y=0$ 來自圓柱坐標中拉普拉斯算子的徑向部分，出現在鼓膜振動、光纖模式與熱傳導的圓柱問題中。原點是正則奇異點，指標根為 $\pm\nu$；第一類貝塞爾函數 $J_\nu$ 在原點正則，第二類 $Y_\nu$ 發散，因此包含軸線的物理問題必須捨棄 $Y_\nu$，而環域問題兩者都要。大 $x$ 時 $J_\nu$ 像衰減的餘弦波，振幅按 $x^{-1/2}$ 下降，這正是圓柱波能量守恆的幾何擴散。

Bessel's equation $x^2y''+xy'+(x^2-\nu^2)y=0$ comes from the radial part of the Laplacian in cylindrical coordinates and appears in drum vibrations, optical-fibre modes, and cylindrical heat problems. The origin is a regular singular point with indicial roots $\pm\nu$; the Bessel function of the first kind $J_\nu$ is regular at the origin while $Y_\nu$ of the second kind diverges, so physical problems containing the axis must discard $Y_\nu$, whereas annular problems need both. For large $x$, $J_\nu$ resembles a decaying cosine with amplitude falling like $x^{-1/2}$, exactly the geometric spreading required by energy conservation for cylindrical waves.

$$J_\nu(x)=\sum_{k=0}^{\infty}\frac{(-1)^k}{k!\,\Gamma(k+\nu+1)}\left(\frac{x}{2}\right)^{2k+\nu},\qquad J_{\nu-1}(x)+J_{\nu+1}(x)=\frac{2\nu}{x}J_\nu(x)$$

勒讓德方程 $(1-x^2)y''-2xy'+\ell(\ell+1)y=0$ 來自球坐標的角向部分，$x=\cos\theta$，奇異點在兩極 $x=\pm1$。要求解在兩極同時正則，迫使參數 $\ell$ 取非負整數且級數終止為多項式 $P_\ell(x)$；非整數 $\ell$ 的解必在某一極發散。這是邊界（正則性）條件量化參數的原型，球諧函數、電多極展開與量子角動量都建立在此之上。生成函數 $(1-2xt+t^2)^{-1/2}=\sum P_\ell(x)t^\ell$ 則把全部多項式打包成一個可微分的對象，遞推與正交性都可由它推出。

Legendre's equation $(1-x^2)y''-2xy'+\ell(\ell+1)y=0$ comes from the angular part in spherical coordinates with $x=\cos\theta$, singular at the poles $x=\pm1$. Requiring regularity at both poles forces $\ell$ to be a non-negative integer and the series to terminate as the polynomial $P_\ell(x)$; for non-integer $\ell$ the solution necessarily diverges at one pole. This is the prototype of a regularity condition quantising a parameter, underlying spherical harmonics, electric multipole expansions, and quantum angular momentum. The generating function $(1-2xt+t^2)^{-1/2}=\sum P_\ell(x)t^\ell$ packages all the polynomials into one differentiable object from which recurrences and orthogonality both follow.

```mermaid
mindmap
  root((Special functions))
    Cylindrical symmetry
      Bessel J and Y
      Modified Bessel I and K
      Hankel functions
    Spherical symmetry
      Legendre polynomials
      Spherical harmonics
      Associated Legendre
    Oscillator and diffusion
      Hermite polynomials
      Error function
      Airy functions
```

使用特殊函數的專家流程是辨認而非重推：先把方程化為標準形，讀出階數與參數，再查三件事——原點與無窮遠的漸近行為、零點位置、以及正交關係。鼓膜的固有頻率由 $J_m$ 的零點決定，球外電勢由 $r^\ell$ 與 $r^{-\ell-1}$ 兩支徑向解拼湊，邊界條件決定係數。把「方程—幾何—邊界」三者對齊，特殊函數就從符號表變成物理推理的工具。

The expert workflow with special functions is recognition rather than re-derivation: reduce the equation to standard form, read off the order and parameters, then recall three things — asymptotics at the origin and at infinity, the location of zeros, and orthogonality relations. The natural frequencies of a drumhead are set by zeros of $J_m$; the potential outside a sphere is assembled from the radial branches $r^\ell$ and $r^{-\ell-1}$ with coefficients fixed by boundary conditions. Aligning equation, geometry, and boundary turns special functions from a table of symbols into tools of physical reasoning.


## Deep Dive 3：拉普拉斯變換深入

拉普拉斯變換 $\mathcal{L}\{f\}(s)=\int_0^\infty e^{-st}f(t)\,dt$ 把微分變成乘以 $s$ 並扣除初值，把卷積變成乘積，把延遲變成乘以 $e^{-as}$，把分段函數用單位階梯函數統一編碼。於是常係數初值問題變成代數方程，解的極點就是系統的固有模式：極點實部決定衰減或增長，虛部決定振盪頻率，重極點帶來 $t$ 的冪次因子。逆變換靠部分分式分解，本質上是把有理函數拆回指數與正弦的疊加。

The Laplace transform $\mathcal{L}\{f\}(s)=\int_0^\infty e^{-st}f(t)\,dt$ turns differentiation into multiplication by $s$ minus initial values, convolution into a product, delay into multiplication by $e^{-as}$, and piecewise functions into a unified encoding via the unit step. A constant-coefficient initial value problem thus becomes an algebraic equation whose poles are the system's natural modes: real parts set decay or growth, imaginary parts set oscillation frequency, and repeated poles bring polynomial factors in $t$. Inversion by partial fractions is, in essence, splitting a rational function back into a superposition of exponentials and sinusoids.

$$\mathcal{L}\{y''\}=s^2Y(s)-sy(0)-y'(0),\qquad \mathcal{L}\{f*g\}=F(s)G(s),\qquad \mathcal{L}\{u_a(t)f(t-a)\}=e^{-as}F(s)$$

傳遞函數 $H(s)=Y(s)/U(s)$ 是控制與電路分析的核心：它在零初值下把輸入映射到輸出，極點是系統極點，零點影響各模式的權重。單位衝擊響應是 $H$ 的逆變換，任意輸入的響應是衝擊響應與輸入的卷積，這正是線性時不變系統的全部內容。終值定理 $\lim_{t\to\infty}y(t)=\lim_{s\to0}sY(s)$（在極點條件滿足時）讓人不用逆變換就讀出穩態，是工程檢查的利器，但誤用於不穩定系統會給出荒謬結論，必須先檢查極點位置。

The transfer function $H(s)=Y(s)/U(s)$ is central to control and circuit analysis: with zero initial conditions it maps input to output, its poles are the system poles, and its zeros weight the modes. The unit impulse response is the inverse transform of $H$, and the response to any input is the convolution of impulse response with input — the entire content of linear time-invariant systems. The final value theorem, $\lim_{t\to\infty}y(t)=\lim_{s\to0}sY(s)$ when pole conditions hold, reads off the steady state without inversion and is a handy engineering check, but applying it to an unstable system gives nonsense, so pole locations must be checked first.

```mermaid
sequenceDiagram
    participant Input as Input u of t
    participant Laplace as Laplace domain
    participant Algebra as Algebra in s
    participant Output as Output y of t
    Input->>Laplace: Transform with initial values
    Laplace->>Algebra: Solve rational equation
    Algebra->>Algebra: Partial fractions and poles
    Algebra->>Output: Inverse transform term by term
    Output-->>Input: Check steady state and causality
```

拉普拉斯法的邊界同樣重要：它要求函數為指數階且只處理 $t\ge0$，變係數方程在 $s$ 域變成微分方程反而更難，邊界值問題的兩端條件無法自然編碼。狄拉克 $\delta$ 函數在此框架中是單位衝擊的理想化，其變換為 $1$，於是格林函數與衝擊響應成為同一概念。專家判斷在於：輸入分段、帶延遲或衝擊、且係數為常數時首選拉普拉斯；幾何邊界主導時改用本徵函數展開。

The limits of the Laplace method matter equally: it requires functions of exponential order, handles only $t\ge0$, turns variable-coefficient equations into differential equations in $s$ that are harder still, and cannot naturally encode two-ended boundary conditions. The Dirac delta appears here as the idealised unit impulse with transform $1$, making Green's function and impulse response the same concept. Expert judgement is this: prefer Laplace for piecewise, delayed, or impulsive inputs with constant coefficients; switch to eigenfunction expansions when geometric boundaries dominate.

## Deep Dive 4：方程組、本徵值與穩定性／相平面

線性系統 $\mathbf{x}'=A\mathbf{x}$ 的解由矩陣指數 $e^{At}$ 給出，本徵分解把它拆成模式 $e^{\lambda t}\mathbf{v}$ 的疊加。實矩陣的複本徵值成共軛對，給出衰減或增長的螺線；純虛本徵值給出中心與守恆的振盪；鞍點有一個正一個負實本徵值，穩定流形與不穩定流形把相平面切成不同命運的區域。不可對角化時廣義特徵向量補上 $te^{\lambda t}$ 項，這正是重根在系統語言中的面貌，也解釋了臨界阻尼與共振的代數根源。

Solutions of the linear system $\mathbf{x}'=A\mathbf{x}$ are given by the matrix exponential $e^{At}$, and eigendecomposition splits them into modes $e^{\lambda t}\mathbf{v}$. Complex eigenvalues of a real matrix come in conjugate pairs and give decaying or growing spirals; purely imaginary eigenvalues give a centre with conserved oscillation; a saddle has one positive and one negative real eigenvalue, its stable and unstable manifolds carving the phase plane into regions of different fate. When the matrix is not diagonalisable, generalised eigenvectors supply $te^{\lambda t}$ terms — the systems-language face of a repeated root, and the algebraic root of critical damping and resonance.

$$\mathbf{x}(t)=e^{At}\mathbf{x}(0),\qquad \det(A-\lambda I)=0,\qquad \lambda=\frac{\operatorname{tr}A\pm\sqrt{(\operatorname{tr}A)^2-4\det A}}{2}$$

非線性系統 $\mathbf{x}'=\mathbf{f}(\mathbf{x})$ 的平衡點由 $\mathbf{f}=0$ 決定，雅可比矩陣 $D\mathbf{f}$ 的本徵值在雙曲情形（實部皆非零）完全決定局部圖像；實部為零時線性化失效，必須用李雅普諾夫函數或中心流形分析。李雅普諾夫第二方法尋找能量型的函數 $V$ 使 $\dot V\le0$，不求解就能證明穩定；極限環的存在則可用龐加萊—本迪克松定理在平面中判定。這些工具把「解不出來」變成「仍能證明行為」，是動力系統的核心成就。

Equilibria of a nonlinear system $\mathbf{x}'=\mathbf{f}(\mathbf{x})$ satisfy $\mathbf{f}=0$, and the eigenvalues of the Jacobian $D\mathbf{f}$ completely determine the local picture in the hyperbolic case where no real part vanishes; when a real part is zero, linearisation fails and Lyapunov functions or centre-manifold analysis are needed. Lyapunov's second method seeks an energy-like function $V$ with $\dot V\le0$, proving stability without solving; existence of limit cycles in the plane can be settled by the Poincaré–Bendixson theorem. These tools turn "cannot solve" into "can still prove the behaviour", the central achievement of dynamical systems.

```mermaid
stateDiagram-v2
    [*] --> Classify: Compute trace and determinant
    Classify --> Node: Real eigenvalues same sign
    Classify --> Saddle: Real eigenvalues opposite signs
    Classify --> Spiral: Complex with nonzero real part
    Classify --> Centre: Purely imaginary pair
    Node --> Stable: Both negative
    Spiral --> Stable: Real part negative
    Saddle --> Unstable: One positive direction
    Centre --> NonlinearCheck: Linearisation inconclusive
```

物理例子把抽象分類落地：無阻尼單擺的平衡點下方是中心、上方是鞍點，分隔線對應恰好翻到頂端的能量；有阻尼時中心變成螺線匯，全部軌跡最終垂下。范德波爾方程的平衡點不穩定，但非線性阻尼在大幅時耗能，於是軌跡被吸到唯一的極限環，形成自激振盪——電子振盪器與心跳節律的共同模型。讀相圖時要問：平衡點有幾個、各自類型如何、分隔線在哪、吸引子是什麼，這四問答完，系統的命運基本清楚。

Physical examples ground the abstract classification. The undamped pendulum has a centre at the bottom and a saddle at the top, the separatrix being the energy that just reaches the top; with damping the centre becomes a spiral sink and all trajectories eventually hang down. The van der Pol equation has an unstable equilibrium, but its nonlinear damping dissipates energy at large amplitude, so trajectories are attracted to a unique limit cycle, forming a self-sustained oscillation — the shared model of electronic oscillators and heartbeat rhythms. Reading a phase portrait means asking how many equilibria there are, of what types, where the separatrices lie, and what the attractor is; answer those four and the system's fate is essentially clear.


## Deep Dive 5：施圖姆—劉維爾、傅立葉級數與邊界值問題

施圖姆—劉維爾問題把邊界值本徵問題寫成標準形 $-(py')'+qy=\lambda wy$，配分離邊界條件。理論保證：本徵值為實數且可排成趨向無窮的序列，本徵函數關於權 $w$ 正交，任意平方可積函數可展開成本徵函數級數。傅立葉級數是 $p=1,q=0,w=1$ 的特例，貝塞爾與勒讓德展開是奇異端點的推廣。換言之，三角級數、鼓膜模式與球諧函數是同一套定理在不同幾何下的化身，學會一般形就同時學會了三者。

The Sturm–Liouville problem writes a boundary eigenvalue problem in standard form $-(py')'+qy=\lambda wy$ with separated boundary conditions. The theory guarantees real eigenvalues forming a sequence tending to infinity, eigenfunctions orthogonal with respect to the weight $w$, and expansions of any square-integrable function in eigenfunctions. Fourier series are the special case $p=1,q=0,w=1$, while Bessel and Legendre expansions generalise to singular endpoints. Trigonometric series, drumhead modes, and spherical harmonics are thus one theorem in different geometries; learning the general form learns all three at once.

$$-(py')'+qy=\lambda wy,\qquad \int_a^b w(x)\,\phi_m(x)\phi_n(x)\,dx=0\ \ (m\ne n),\qquad f=\sum_n c_n\phi_n,\quad c_n=\frac{\langle f,\phi_n\rangle_w}{\langle\phi_n,\phi_n\rangle_w}$$

分離變數把偏微分方程化為這類問題：設 $u(x,t)=X(x)T(t)$，波動方程給出空間本徵問題與時間振盪，熱方程給出同一空間問題與時間指數衰減。弦的模態是正弦，頻率成整數倍，音色由傅立葉係數決定；熱棒的高頻模態衰減最快，所以溫度分佈迅速變平滑，這正是熱方程的正則化效應。量子諧振子則是全直線上的奇異施圖姆—劉維爾問題，埃爾米特多項式乘高斯因子構成正交基，能級等間距來自級數終止條件。

Separation of variables reduces partial differential equations to such problems: with $u(x,t)=X(x)T(t)$, the wave equation gives a spatial eigenvalue problem with oscillation in time, while the heat equation gives the same spatial problem with exponential decay in time. String modes are sines with frequencies in integer multiples and timbre set by Fourier coefficients; high-frequency modes of a heat rod decay fastest, so temperature profiles smooth rapidly — the regularising effect of the heat equation. The quantum harmonic oscillator is a singular Sturm–Liouville problem on the whole line, with Hermite polynomials times a Gaussian forming the orthogonal basis and equally spaced levels coming from series termination.

```mermaid
flowchart LR
    PDE["PDE with boundary conditions"] --> SEP["Separate variables"]
    SEP --> SPATIAL["Spatial eigenvalue problem"]
    SEP --> TIME["Time ODE per mode"]
    SPATIAL --> MODES["Eigenvalues and eigenfunctions"]
    MODES --> EXPAND["Expand initial data"]
    TIME --> EXPAND
    EXPAND --> SUM["Sum modal series"]
    SUM --> CHECK["Check boundary and initial data"]
```

邊界值問題與初值問題的差異在此最尖銳：初值問題在適當條件下存在唯一解並連續依賴數據，邊界值問題卻可能無解、多解，或只在共振參數下有解。弗雷德霍姆擇一性說：非齊次問題可解若且唯若右端與齊次伴隨問題的解正交。格林函數把這一切打包成積分核，$u(x)=\int G(x,\xi)f(\xi)d\xi$，物理上是點源響應的疊加。理解擇一性與格林函數，就理解了為什麼共振時小驅動能造成大響應，以及為什麼某些驅動形狀完全激不起某個模態。

The contrast between boundary and initial value problems is sharpest here: initial value problems have unique solutions depending continuously on data under suitable conditions, while boundary value problems may have no solution, many solutions, or solutions only at resonant parameters. The Fredholm alternative says the inhomogeneous problem is solvable if and only if the right-hand side is orthogonal to solutions of the homogeneous adjoint problem. Green's function packages all of this into an integral kernel, $u(x)=\int G(x,\xi)f(\xi)d\xi$, physically the superposition of point-source responses. Understanding the alternative and Green's function means understanding why small forcing at resonance causes large response, and why some forcing shapes cannot excite a mode at all.

## 十道詳解 Ten Worked Solutions

### 詳解 1：常點級數解

求 $y''+xy=0$ 在 $x=0$ 附近的兩個獨立解。原點是常點，設 $y=\sum a_nx^n$，代入得遞推 $(n+2)(n+1)a_{n+2}+a_{n-1}=0$（約定 $a_{-1}=0$），於是係數以三為周期分組：$a_0$ 生成 $1-x^3/6+\cdots$，$a_1$ 生成 $x-x^4/12+\cdots$，而 $a_2=0$。這是艾里方程的近親，收斂半徑無窮，因為係數處處解析。關鍵步驟是先確認常點，再讓遞推自動分離兩個自由參數。

Find two independent solutions of $y''+xy=0$ near $x=0$. The origin is an ordinary point; setting $y=\sum a_nx^n$ and substituting gives the recurrence $(n+2)(n+1)a_{n+2}+a_{n-1}=0$ with $a_{-1}=0$, so coefficients group in threes: $a_0$ generates $1-x^3/6+\cdots$, $a_1$ generates $x-x^4/12+\cdots$, and $a_2=0$. This is a close relative of Airy's equation, with infinite radius of convergence because the coefficients are entire. The key steps are confirming the ordinary point first, then letting the recurrence separate the two free parameters automatically.

$$a_{n+2}=-\frac{a_{n-1}}{(n+2)(n+1)},\qquad y=a_0\left(1-\frac{x^3}{6}+\frac{x^6}{180}-\cdots\right)+a_1\left(x-\frac{x^4}{12}+\cdots\right)$$

### 詳解 2：弗羅貝尼烏斯指標根

分析 $x^2y''+xy'+(x^2-\tfrac14)y=0$ 在原點的解形狀。這是 $\nu=\tfrac12$ 的貝塞爾方程，$p_0=1$、$q_0=-\tfrac14$，指標方程 $r^2-\tfrac14=0$ 給出 $r=\pm\tfrac12$，差為整數 $1$，需檢查對數；實際上 $J_{1/2}$ 與 $J_{-1/2}$ 線性獨立且分別正比於 $\sin x/\sqrt{x}$ 與 $\cos x/\sqrt{x}$，無對數出現。這說明相差整數只是警告，不是判決，必須檢查遞推相容性。

Analyse the solution shapes of $x^2y''+xy'+(x^2-\tfrac14)y=0$ at the origin. This is Bessel's equation with $\nu=\tfrac12$; here $p_0=1$ and $q_0=-\tfrac14$, so the indicial equation $r^2-\tfrac14=0$ gives $r=\pm\tfrac12$, differing by the integer $1$, and a logarithm must be checked. In fact $J_{1/2}$ and $J_{-1/2}$ are independent, proportional to $\sin x/\sqrt{x}$ and $\cos x/\sqrt{x}$ respectively, with no logarithm. Differing by an integer is a warning, not a verdict; recurrence compatibility must be checked.

$$J_{1/2}(x)=\sqrt{\frac{2}{\pi x}}\sin x,\qquad J_{-1/2}(x)=\sqrt{\frac{2}{\pi x}}\cos x$$

### 詳解 3：勒讓德多項式終止

求勒讓德方程 $\ell=2$ 的多項式解。設偶級數 $y=a_0+a_2x^2+a_4x^4+\cdots$，遞推 $a_{n+2}=-\frac{(\ell-n)(\ell+n+1)}{(n+1)(n+2)}a_n$ 在 $n=2$ 時分子為零，級數終止，得 $y=a_0(1-3x^2)$，正規化 $P_2(1)=1$ 給出 $P_2(x)=\tfrac12(3x^2-1)$。奇級數不終止且在 $x=\pm1$ 發散，物理上捨棄。終止條件正是 $\ell$ 必須為整數的機制。

Find the polynomial solution of Legendre's equation for $\ell=2$. With an even series $y=a_0+a_2x^2+a_4x^4+\cdots$, the recurrence $a_{n+2}=-\frac{(\ell-n)(\ell+n+1)}{(n+1)(n+2)}a_n$ has vanishing numerator at $n=2$, so the series terminates as $y=a_0(1-3x^2)$, and normalising by $P_2(1)=1$ gives $P_2(x)=\tfrac12(3x^2-1)$. The odd series does not terminate and diverges at $x=\pm1$, so it is discarded physically. The termination condition is exactly the mechanism forcing $\ell$ to be an integer.

$$P_0=1,\qquad P_1=x,\qquad P_2=\frac{3x^2-1}{2},\qquad \int_{-1}^{1}P_mP_n\,dx=\frac{2}{2n+1}\delta_{mn}$$

### 詳解 4：拉普拉斯解初值問題

解 $y''+3y'+2y=e^{-t}$，$y(0)=0$，$y'(0)=1$。變換得 $(s^2+3s+2)Y=1/(s+1)+1$，即 $Y=(s+2)/[(s+1)^2(s+2)]=1/(s+1)^2$，逆變換 $y=te^{-t}$。注意極點 $-2$ 被零點消去，這是輸入與系統模式相消的例子；若只看分母會誤判含有 $e^{-2t}$ 項。檢查初值：$y(0)=0$，$y'=e^{-t}-te^{-t}$，$y'(0)=1$，正確。

Solve $y''+3y'+2y=e^{-t}$ with $y(0)=0$, $y'(0)=1$. Transforming gives $(s^2+3s+2)Y=1/(s+1)+1$, hence $Y=(s+2)/[(s+1)^2(s+2)]=1/(s+1)^2$ and $y=te^{-t}$ by inversion. Note the pole at $-2$ is cancelled by a zero, an example of input cancelling a system mode; reading only the denominator would wrongly predict an $e^{-2t}$ term. Checking: $y(0)=0$ and $y'=e^{-t}-te^{-t}$ gives $y'(0)=1$, as required.

$$Y(s)=\frac{1}{(s+1)^2}\ \Longrightarrow\ y(t)=te^{-t}$$

### 詳解 5：階梯輸入與延遲

解 $y'+2y=u_3(t)$，$y(0)=0$，其中 $u_3$ 在 $t=3$ 後為 $1$。變換得 $Y=e^{-3s}/[s(s+2)]=\tfrac12e^{-3s}(1/s-1/(s+2))$，逆變換並平移：$y=\tfrac12u_3(t)(1-e^{-2(t-3)})$。物理上系統在 $t<3$ 靜止，之後指數趨向穩態 $\tfrac12$，時間常數 $\tfrac12$。延遲因子 $e^{-3s}$ 與階梯函數的配對是拉普拉斯法處理開關輸入的標準動作。

Solve $y'+2y=u_3(t)$, $y(0)=0$, where $u_3$ equals $1$ after $t=3$. Transforming gives $Y=e^{-3s}/[s(s+2)]=\tfrac12e^{-3s}(1/s-1/(s+2))$, and inverting with the shift yields $y=\tfrac12u_3(t)(1-e^{-2(t-3)})$. Physically the system rests for $t<3$, then approaches the steady state $\tfrac12$ exponentially with time constant $\tfrac12$. Pairing the delay factor $e^{-3s}$ with the step function is the standard Laplace move for switched inputs.

$$y(t)=\frac12\,u_3(t)\left(1-e^{-2(t-3)}\right)$$


### 詳解 6：系統本徵分解

解 $\mathbf{x}'=\begin{pmatrix}1&2\\2&1\end{pmatrix}\mathbf{x}$。特徵多項式 $(1-\lambda)^2-4=0$ 給出 $\lambda=3,-1$，特徵向量分別為 $(1,1)$ 與 $(1,-1)$，通解 $\mathbf{x}=c_1e^{3t}(1,1)+c_2e^{-t}(1,-1)$。原點是鞍點：沿 $(1,-1)$ 方向趨近、沿 $(1,1)$ 方向逃離。一般初值最終被 $e^{3t}$ 模式主導，只有精確落在穩定流形上的初值才趨向原點，這解釋了鞍點附近對初值的極端敏感。

Solve $\mathbf{x}'=\begin{pmatrix}1&2\\2&1\end{pmatrix}\mathbf{x}$. The characteristic polynomial $(1-\lambda)^2-4=0$ gives $\lambda=3,-1$ with eigenvectors $(1,1)$ and $(1,-1)$, so $\mathbf{x}=c_1e^{3t}(1,1)+c_2e^{-t}(1,-1)$. The origin is a saddle: trajectories approach along $(1,-1)$ and escape along $(1,1)$. A generic initial condition is eventually dominated by the $e^{3t}$ mode; only data exactly on the stable manifold tend to the origin, explaining extreme sensitivity near a saddle.

$$\mathbf{x}(t)=c_1e^{3t}\begin{pmatrix}1\\1\end{pmatrix}+c_2e^{-t}\begin{pmatrix}1\\-1\end{pmatrix}$$

### 詳解 7：不可對角化與廣義特徵向量

解 $\mathbf{x}'=\begin{pmatrix}2&1\\0&2\end{pmatrix}\mathbf{x}$。本徵值 $\lambda=2$ 重根，特徵向量只有 $(1,0)$ 方向；解 $(A-2I)\mathbf{w}=(1,0)$ 得廣義特徵向量 $\mathbf{w}=(0,1)$，通解 $\mathbf{x}=c_1e^{2t}(1,0)+c_2e^{2t}[(1,0)t+(0,1)]$。$te^{2t}$ 項是若爾當塊的標誌，對應二階方程重根的 $te^{2t}$。相圖是退化結點，所有軌跡切於特徵向量方向離開原點。

Solve $\mathbf{x}'=\begin{pmatrix}2&1\\0&2\end{pmatrix}\mathbf{x}$. The eigenvalue $\lambda=2$ is repeated with eigenvectors only along $(1,0)$; solving $(A-2I)\mathbf{w}=(1,0)$ gives the generalised eigenvector $\mathbf{w}=(0,1)$, and $\mathbf{x}=c_1e^{2t}(1,0)+c_2e^{2t}[(1,0)t+(0,1)]$. The $te^{2t}$ term is the signature of a Jordan block, matching the repeated-root term of second-order equations. The phase portrait is a degenerate node, all trajectories leaving the origin tangent to the eigenvector direction.

$$e^{At}=e^{2t}\begin{pmatrix}1&t\\0&1\end{pmatrix}$$

### 詳解 8：非線性平衡點分類

分類系統 $x'=x(1-x-y)$，$y'=y(2-x-y)$ 的平衡點。平衡點為 $(0,0)$、$(1,0)$、$(0,2)$，兩條等傾線 $x+y=1$ 與 $x+y=2$ 平行故無共存平衡點。雅可比矩陣在 $(1,0)$ 為 $\begin{pmatrix}-1&-1\\0&1\end{pmatrix}$，本徵值 $-1,1$ 是鞍點；在 $(0,2)$ 為 $\begin{pmatrix}-1&0\\-2&-2\end{pmatrix}$，本徵值 $-1,-2$ 是穩定結點。結論：物種 $y$ 競爭勝出，$x$ 被排除，這是競爭排斥原理的數學骨架。

Classify the equilibria of $x'=x(1-x-y)$, $y'=y(2-x-y)$. The equilibria are $(0,0)$, $(1,0)$, and $(0,2)$; the nullclines $x+y=1$ and $x+y=2$ are parallel, so no coexistence equilibrium exists. The Jacobian at $(1,0)$ is $\begin{pmatrix}-1&-1\\0&1\end{pmatrix}$ with eigenvalues $-1,1$, a saddle; at $(0,2)$ it is $\begin{pmatrix}-1&0\\-2&-2\end{pmatrix}$ with eigenvalues $-1,-2$, a stable node. Hence species $y$ wins the competition and $x$ is excluded — the mathematical skeleton of competitive exclusion.

$$J(x,y)=\begin{pmatrix}1-2x-y&-x\\-y&2-x-2y\end{pmatrix}$$

### 詳解 9：弦振動分離變數

解波動方程 $u_{tt}=c^2u_{xx}$，$0<x<L$，兩端固定，初位移 $f(x)$、初速度零。分離變數給出本徵值 $\lambda_n=(n\pi/L)^2$ 與模態 $\sin(n\pi x/L)$，時間因子 $\cos(n\pi ct/L)$，係數由傅立葉正弦級數投影 $b_n=\frac2L\int_0^Lf\sin(n\pi x/L)dx$ 決定。基頻 $c/(2L)$ 與泛音整數倍正是弦樂音高與音色的來源；撥弦位置決定哪些泛音被抑制，例如在中點撥弦消去偶次泛音。

Solve the wave equation $u_{tt}=c^2u_{xx}$ on $0<x<L$ with fixed ends, initial displacement $f(x)$, and zero initial velocity. Separation gives eigenvalues $\lambda_n=(n\pi/L)^2$, modes $\sin(n\pi x/L)$, time factors $\cos(n\pi ct/L)$, and coefficients from the Fourier sine projection $b_n=\frac2L\int_0^Lf\sin(n\pi x/L)dx$. The fundamental frequency $c/(2L)$ with integer-multiple overtones is the source of pitch and timbre in string instruments; plucking position decides which overtones are suppressed, plucking at the midpoint removing even harmonics.

$$u(x,t)=\sum_{n=1}^{\infty}b_n\sin\frac{n\pi x}{L}\cos\frac{n\pi ct}{L},\qquad b_n=\frac{2}{L}\int_0^L f(x)\sin\frac{n\pi x}{L}\,dx$$

### 詳解 10：熱方程與量子諧振子對照

熱棒 $u_t=\kappa u_{xx}$ 兩端保持零溫、初溫 $f$，解為同一正弦模態乘 $e^{-\kappa(n\pi/L)^2t}$：高頻衰減按 $n^2$ 加速，解瞬間光滑且不可逆，逆時間問題不適定。對照量子諧振子 $-\tfrac{\hbar^2}{2m}\psi''+\tfrac12m\omega^2x^2\psi=E\psi$，代入 $\psi=e^{-\xi^2/2}H(\xi)$ 得埃爾米特方程，級數不終止時 $H$ 增長如 $e^{\xi^2}$ 使 $\psi$ 不可歸一化，故必須終止，給出 $E_n=\hbar\omega(n+\tfrac12)$。兩題共享本徵函數展開，差別在邊界是有限區間還是全直線正則性。

For a heat rod $u_t=\kappa u_{xx}$ with ends held at zero temperature and initial temperature $f$, the solution is the same sine modes times $e^{-\kappa(n\pi/L)^2t}$: high frequencies decay with rate growing like $n^2$, the solution smooths instantly and irreversibly, and the backward problem is ill-posed. Contrast the quantum harmonic oscillator $-\tfrac{\hbar^2}{2m}\psi''+\tfrac12m\omega^2x^2\psi=E\psi$: substituting $\psi=e^{-\xi^2/2}H(\xi)$ gives Hermite's equation, and if the series does not terminate then $H$ grows like $e^{\xi^2}$, making $\psi$ non-normalisable, so termination is forced and $E_n=\hbar\omega(n+\tfrac12)$. Both problems share eigenfunction expansion; they differ in whether the boundary is a finite interval or regularity on the whole line.

$$u(x,t)=\sum_{n=1}^{\infty}b_n\sin\frac{n\pi x}{L}\,e^{-\kappa(n\pi/L)^2t},\qquad E_n=\hbar\omega\left(n+\frac12\right),\ n=0,1,2,\ldots$$

## 總結與自學路線 Summary and Study Route

本章的統一圖像是：線性微分算子加邊界或初值條件，決定解空間、模式與穩定性。級數與弗羅貝尼烏斯方法處理變係數與奇異點，特殊函數是標準幾何的模式庫，拉普拉斯變換把初值問題代數化，方程組與相平面把解看成流，施圖姆—劉維爾理論把邊界值問題變成正交展開。五種工具看似分散，實則都在回答同一個問題：算子的本徵結構是什麼，數據如何分解到模式上，時間演化如何逐模式進行。

The unifying picture of this chapter is that a linear differential operator together with boundary or initial conditions determines the solution space, the modes, and stability. Series and Frobenius methods handle variable coefficients and singularities; special functions are the mode library of standard geometries; the Laplace transform algebraises initial value problems; systems and phase planes view solutions as flows; Sturm–Liouville theory turns boundary value problems into orthogonal expansions. The five tools look scattered but answer one question: what is the operator's eigenstructure, how do the data decompose into modes, and how does time evolution proceed mode by mode?

自學時建議按「分類—方法—物理」三欄做筆記：每道題先寫奇異點或平衡點分類，再寫選用方法及其失效條件，最後寫答案的物理讀法，如哪個模式主導、穩態是多少、是否共振。計算練習之外，親手畫相圖、估計貝塞爾零點、檢查極點位置，這些定性動作往往比多算一道積分更能暴露誤解。當你能對陌生方程先說出解的形狀再動筆計算，本章的目標就達成了。

For self-study, keep notes in three columns — classification, method, physics: for each problem first record the singularity or equilibrium classification, then the chosen method and its failure conditions, and finally the physical reading of the answer, such as which mode dominates, what the steady state is, and whether resonance occurs. Beyond computational drills, sketching phase portraits by hand, estimating Bessel zeros, and checking pole locations expose misunderstandings more effectively than one more integral. When you can state the shape of the solution to an unfamiliar equation before computing, this chapter has done its job.

## 附錄：方法選擇速查 Appendix: Choosing a Method

拿到陌生方程時，先不要計算，先回答四個分類問題：係數是否為常數、條件給在初值還是邊界、方程線性還是非線性、幾何是直角、圓柱還是球對稱。常係數加初值指向拉普拉斯變換或特徵方程；變係數加奇異點指向弗羅貝尼烏斯級數；邊界加幾何對稱指向分離變數與特殊函數；非線性加長期行為指向相平面與李雅普諾夫方法。分類正確，計算通常只是執行；分類錯誤，再熟練的技巧也會在錯誤的框架裡打轉。

Faced with an unfamiliar equation, do not compute first; answer four classification questions: are the coefficients constant, are conditions given as initial values or on a boundary, is the equation linear or nonlinear, and is the geometry Cartesian, cylindrical, or spherical? Constant coefficients with initial values point to Laplace transforms or the characteristic equation; variable coefficients with singularities point to Frobenius series; boundaries with symmetric geometry point to separation of variables and special functions; nonlinearity with long-term behaviour points to phase planes and Lyapunov methods. With correct classification, computation is mere execution; with wrong classification, even fluent technique spins inside the wrong frame.

| Situation | 情境 | First tool | 首選工具 | Watch out | 注意 |
|---|---|---|---|---|
| Constant coefficients, initial data | 常係數、初值 | Laplace transform | 拉普拉斯變換 | Pole cancellation | 極點相消 |
| Piecewise or delayed input | 分段或延遲輸入 | Step functions | 階梯函數 | Shift both factors | 兩因子同時平移 |
| Variable coefficients, singular point | 變係數、奇異點 | Frobenius series | 弗羅貝尼烏斯級數 | Logarithm case | 對數情形 |
| Cylindrical geometry | 圓柱幾何 | Bessel functions | 貝塞爾函數 | Discard singular branch | 捨棄奇異支 |
| Spherical geometry | 球幾何 | Legendre functions | 勒讓德函數 | Regularity at poles | 兩極正則性 |
| Two-ended boundary conditions | 兩端邊界條件 | Eigenfunction expansion | 本徵函數展開 | Fredholm alternative | 弗雷德霍姆擇一性 |
| Nonlinear, long-term fate | 非線性、長期命運 | Phase plane | 相平面 | Non-hyperbolic equilibria | 非雙曲平衡點 |
| Repeated eigenvalue | 重本徵值 | Generalised eigenvectors | 廣義特徵向量 | Polynomial factors | 多項式因子 |
| Point source response | 點源響應 | Green's function | 格林函數 | Jump condition | 跳躍條件 |
| Resonance forcing | 共振驅動 | Undetermined coefficients | 待定係數法 | Multiply by $t$ | 乘以 $t$ 修正 |

```mermaid
flowchart TD
    START["New differential equation"] --> LIN{"Linear?"}
    LIN -->|"No"| PHASE["Phase plane and linearisation"]
    LIN -->|"Yes"| CONST{"Constant coefficients?"}
    CONST -->|"Yes"| IVP{"Initial or boundary data?"}
    IVP -->|"Initial"| LAP["Laplace transform"]
    IVP -->|"Boundary"| EIG["Eigenfunction expansion"]
    CONST -->|"No"| SING{"Singular points?"}
    SING -->|"Regular"| FROB["Frobenius and special functions"]
    SING -->|"None nearby"| TAYLOR["Taylor series solution"]
    PHASE --> STAB["Stability and attractors"]
```

常見錯誤一：把級數解當成處處有效，忘記收斂半徑。級數只在以展開中心為圓心、到最近奇異點為半徑的圓盤內代表解；超出圓盤需要解析延拓或換中心。數值上若部分和開始增長，先檢查是否已走出收斂圓，而不是懷疑計算機。把奇異點位置寫在每道級數題的第一行，是最便宜的保險。

Common pitfall one: treating a series solution as valid everywhere and forgetting the radius of convergence. The series represents the solution only inside the disc centred at the expansion point with radius reaching the nearest singularity; beyond it one needs analytic continuation or a new centre. Numerically, if partial sums start growing, check whether you have left the disc before blaming the computer. Writing the singularity locations on the first line of every series problem is the cheapest insurance available.

常見錯誤二：在邊界值問題中隨意捨棄或保留特殊函數的奇異支。是否捨棄 $Y_\nu$ 或第二類勒讓德函數，取決於定義域是否包含奇異點：實心圓柱捨棄、環域保留；球內捨棄發散支、球外保留衰減支。判斷標準永遠是物理定義域與正則性要求，而不是函數本身「好不好看」。把定義域畫出來，答案通常一目了然。

Common pitfall two: discarding or keeping the singular branch of a special function by habit in boundary value problems. Whether to discard $Y_\nu$ or Legendre functions of the second kind depends on whether the domain contains the singularity: discard for a solid cylinder, keep for an annulus; discard the diverging branch inside a sphere, keep the decaying branch outside. The criterion is always the physical domain and regularity requirement, never whether the function looks nice. Sketch the domain and the answer is usually obvious.

常見錯誤三：線性化後把中心誤判為穩定或不穩定。純虛本徵值只說線性系統既不衰減也不增長，非線性項的符號才決定軌跡是緩慢向內螺進、向外螺出，還是保持閉合。無阻尼單擺的中心由能量守恆保證，范德波爾方程的平衡點則被非線性阻尼推向極限環。遇到中心，必須額外尋找守恆量、李雅普諾夫函數或數值證據，不能停在線性化。

Common pitfall three: declaring a centre stable or unstable after linearisation. Purely imaginary eigenvalues say only that the linear system neither decays nor grows; the sign of the nonlinear terms decides whether trajectories slowly spiral in, spiral out, or stay closed. The centre of the undamped pendulum is guaranteed by energy conservation, while the van der Pol equilibrium is pushed toward a limit cycle by nonlinear damping. Meeting a centre obliges you to seek a conserved quantity, a Lyapunov function, or numerical evidence; linearisation alone cannot finish the job.

常見錯誤四：用終值定理或穩態公式處理不穩定系統。極點在右半平面時，響應指數增長，形式上算出的「穩態」毫無意義；共振時響應線性增長，也不存在穩態。任何穩態結論之前先列極點或本徵值，確認全部實部為負。這一步在控制與電路題中尤其重要，因為設計目標往往正是把極點搬到左半平面。

Common pitfall four: applying the final value theorem or steady-state formulas to unstable systems. With poles in the right half-plane the response grows exponentially and a formally computed "steady state" is meaningless; at resonance the response grows linearly and no steady state exists either. Before any steady-state conclusion, list the poles or eigenvalues and confirm all real parts are negative. This step matters especially in control and circuit problems, where the design goal is often precisely to move poles into the left half-plane.

練習路線建議分四週推進：第一週級數與弗羅貝尼烏斯，每天一題並寫明奇異點分類；第二週拉普拉斯與傳遞函數，專練階梯、延遲與極點判讀；第三週系統與相平面，手畫至少十張相圖並標出分隔線；第四週邊界值問題，完整做弦、熱棒與圓膜各一題，檢查模態係數的投影計算。每週末用本章十個深度問題自測，能口頭回答才算過關。

A four-week practice route is suggested. Week one: series and Frobenius, one problem a day with singularity classification written out. Week two: Laplace transforms and transfer functions, drilling steps, delays, and pole reading. Week three: systems and phase planes, hand-sketching at least ten portraits with separatrices marked. Week four: boundary value problems, completing one each for string, heat rod, and circular membrane, checking the projection computation of modal coefficients. Each weekend, self-test with this chapter's ten deep questions; being able to answer aloud is the pass mark.

## References

- Frobenius (1873), "Über die Integration der linearen Differentialgleichungen durch Reihen", *Journal für die reine und angewandte Mathematik*.
- Bessel (1824), "Untersuchung des Theils der planetarischen Störungen", *Abhandlungen der Königlichen Akademie der Wissenschaften zu Berlin*.
- Fourier (1822), *Théorie analytique de la chaleur*, Firmin Didot.
- Sturm (1836), "Mémoire sur les équations différentielles linéaires du second ordre", *Journal de Mathématiques Pures et Appliquées*.
- Liouville (1837), "Second mémoire sur le développement des fonctions en séries", *Journal de Mathématiques Pures et Appliquées*.
- Poincaré (1881), "Mémoire sur les courbes définies par une équation différentielle", *Journal de Mathématiques Pures et Appliquées*.
- Lyapunov (1892), *The General Problem of the Stability of Motion* (English translation, Taylor & Francis, 1992).
- Coddington (1955) and Levinson (1955), *Theory of Ordinary Differential Equations*, McGraw-Hill.
- Boyce (2017), DiPrima (2017), and Meade (2017), *Elementary Differential Equations and Boundary Value Problems*, 11th edition, Wiley.
- Arfken (2013), Weber (2013), and Harris (2013), *Mathematical Methods for Physicists*, 7th edition, Academic Press.
- Teschl (2012), *Ordinary Differential Equations and Dynamical Systems*, American Mathematical Society.
- Laplace (1812), *Théorie analytique des probabilités*, Courcier.
- Legendre (1782), "Recherches sur la figure des planètes", *Mémoires de Mathématique et de Physique*.
