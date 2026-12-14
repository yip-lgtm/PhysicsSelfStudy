# MSDM 5059 — Operations Research and Optimization 運籌學與最佳化
> **HKUST MSDM_5059 | intermediate, requires prior physics + calculus 中級，需物理與微積分基礎**
> **Bilingual 深度自學檔案 · 中英對照**

運籌學（Operations Research, OR）源於二戰期間英國雷達與護航船隊的資源分配，
戰後由 Dantzig 1947 的單純形法（simplex method）把「在限制下做最好決定」
變成可計算的學科。本課三大支柱正是原文點名的 **LP/IP（線性／整數規劃）、
Heuristics（啟發式演算法）、Stochastic（隨機模型）**：先學確定性最佳化，
再學組合爆炸時如何近似，最後學不確定性下如何決策。

Operations Research (OR) originated in the allocation of resources for British radar and convoy
fleets during the Second World War; after the war, Dantzig's simplex method of 1947 turned 'making
the best decision under constraints' into a computable discipline. The three pillars of this course
are exactly those named in the original text: LP/IP (linear/integer programming), Heuristics
(heuristic algorithms), and Stochastic (stochastic models): first learn deterministic optimization,
then learn how to approximate when combinations explode, and finally learn how to decide under
uncertainty. OR asks: given scarce resources and hard constraints, what is the provably best
decision — and when proof is too expensive, how good is good enough?

---

## 一、核心心智模型 Core Mental Models（5 個）

### 模型 1：決策—目標—限制三元組 Decision–Objective–Constraints
任何 OR 問題先拆三件事：決策變數（decision variables，我能控制什麼）、
目標函數（objective，我在乎什麼）、限制式（constraints，什麼不容違反）。
寫不出這三者，問題就還沒定義好；寫得出，模型已完成一半。
物理類比：變分原理中泛函是目標、邊界條件是限制、場函數是決策。

For any OR problem, first separate three things: the decision variables (what I can control), the
objective function (what I care about), and the constraints (what must not be violated). If these
three cannot be written down, the problem is not yet well defined; if they can, the model is already
half complete. The physics analogy is: in the variational principle, the functional is the
objective, the boundary conditions are the constraints, and the field function is the decision.
Modelling is translation: a vague managerial wish becomes algebra, and every modelling error is a
translation error, not a solver error.

### 模型 2：凸性使局部即全域 Convexity: Local = Global
目標與可行域皆凸（convex）時，任何局部最優都是全域最優，
梯度為零（或 KKT 條件）即證書。LP、二次規劃、凸規劃因此可多項式求解。
非凸（整數、固定成本、雙線性）則埋藏指數多個局部最優，是困難的根源。
Kuhn 1951 與 Tucker 1951 的 KKT 條件是凸最佳化的「牛頓定律」：
最優點處，目標梯度被限制梯度的非負組合抵消，如力的平衡。

When both the objective and the feasible region are convex, every local optimum is a global optimum,
and a zero gradient (or the KKT conditions) is a certificate. LP, quadratic programming, and convex
programming can therefore be solved in polynomial time. Nonconvexity (integers, fixed costs,
bilinear terms) instead hides exponentially many local optima and is the root of difficulty. The KKT
conditions of Kuhn 1951 and Tucker 1951 are the 'Newton's laws' of convex optimization: at the
optimum, the objective gradient is cancelled by a nonnegative combination of the constraint
gradients, like a balance of forces.

### 模型 3：對偶即價格 Duality Is Pricing
每個限制都有影子價格（shadow price）：放寬一單位資源，目標改善多少。
LP 對偶把「分配資源」與「為資源定價」變成同一問題的兩面，
強對偶定理保證兩者最優值相等。對偶變數就是經濟學的邊際價值、
物理學的 Lagrange 乘子——三者是同一數學物件。
若某資源影子價格為零，它不稀缺；價格最高者是系統瓶頸（bottleneck）。

Every constraint has a shadow price: by how much the objective improves when one unit of resource is
relaxed. LP duality turns 'allocating resources' and 'pricing resources' into two sides of the same
problem, and the strong duality theorem guarantees that their optimal values are equal. Dual
variables are exactly the marginal values of economics and the Lagrange multipliers of physics — the
three are the same mathematical object. If a resource's shadow price is zero, it is not scarce; the
one with the highest price is the system bottleneck.

### 模型 4：鬆弛與界 Relaxation and Bounds
把難問題放寬（整數→連續、刪限制、Lagrange 鬆弛）得易解問題，
其最優值是原問題的界（bound）。分支定界（branch and bound）就是
「鬆弛給界、分支縮小差距、剪枝丟棄不可能的分支」的系統搜尋。
Land 1960 與 Doig 1960 提出此法；現代求解器靠割平面（cutting planes）
把 LP 鬆弛收緊，使界逼近整數最優，差距（gap）即品質證書。

Relaxing a hard problem (integer to continuous, deleting constraints, Lagrange relaxation) yields an
easy problem whose optimal value is a bound for the original problem. Branch and bound is the
systematic search of 'relaxation gives the bound, branching shrinks the gap, and pruning discards
impossible branches'. Land 1960 and Doig 1960 proposed this method; modern solvers use cutting
planes to tighten the LP relaxation so that the bound approaches the integer optimum, and the gap is
the quality certificate.

### 模型 5：不確定性要入模 Uncertainty Belongs in the Model
需求、到達、故障皆隨機時，用期望值代入確定性模型（certainty equivalence）
通常次優甚至不可行：平均需求下剛好的產能，一半時間缺貨。
隨機規劃（stochastic programming）、排隊論、庫存理論的共同信念是
先刻畫分布，再最佳化期望成本或風險度量（如 CVaR）。
Jensen 不等式提醒：非線性成本的期望 ≠ 期望的成本，波動本身有代價。

When demand, arrivals, and failures are all random, substituting expected values into a
deterministic model (certainty equivalence) is usually suboptimal or even infeasible: capacity that
is just right under average demand stocks out half the time. The shared belief of stochastic
programming, queueing theory, and inventory theory is to first characterize the distribution, then
optimize expected cost or a risk measure (such as CVaR). Jensen's inequality is the reminder: the
expectation of a nonlinear cost is not equal to the cost of the expectation, and variability itself
has a price.

### 核心方程速覽 Key Equations

$$ \min_x \; c^\top x \quad \text{s.t.} \quad Ax \ge b,\; x \ge 0 \qquad \text{(LP standard form 線性規劃標準式)} $$

$$ \max_y \; b^\top y \quad \text{s.t.} \quad A^\top y \le c,\; y \ge 0 \qquad \text{(LP dual 對偶問題)} $$

$$ \nabla f(x^\*) + \sum_i \lambda_i \nabla g_i(x^\*) = 0,\quad \lambda_i \ge 0,\quad \lambda_i g_i(x^\*) = 0 \qquad \text{(KKT, Kuhn 1951)} $$

$$ V_t(s) = \max_a \left\{ r(s,a) + \gamma \sum_{s'} P(s'|s,a)\, V_{t+1}(s') \right\} \qquad \text{(Bellman 1957 動態規劃)} $$

$$ Q^\* = \sqrt{\frac{2KD}{h}} \qquad \text{(EOQ 經濟訂購量：訂購成本 } K\text{、需求率 } D\text{、持有成本 } h\text{)} $$

$$ L = \frac{\lambda}{\mu-\lambda}, \qquad \rho = \frac{\lambda}{\mu} < 1 \qquad \text{(M/M/1 排隊平均人數，Little 定律 } L=\lambda W\text{)} $$

---

## 二、根本分歧 Fundamental Disagreements（3 個）

### 分歧 1：精確求解 vs 啟發式 Exact vs Heuristic
- 精確派最強論點：沒有最優性證書（optimality gap），就不知道方案
  離最好差 0.1% 還是 30%；現代 MIP 求解器（割平面＋預處理）
  已能解百萬變數的排程與供應鏈問題，Karmarkar 1984 內點法後
  LP 更是毫秒級。能證明，就不該猜。
  The exact camp's strongest argument: without an optimality certificate (optimality gap), one does
  not know whether a plan is 0.1% or 30% away from the best; modern MIP solvers (cutting planes plus
  preprocessing) can already solve scheduling and supply-chain problems with millions of variables,
  and after Karmarkar's 1984 interior-point method LP is at millisecond scale. If it can be proved,
  one should not guess.
- 啟發式派最強論點：車輛路徑、即時排程的問題規模與時限使精確法
  在決策期限前交不出可行解；一個 2% 次優但準時交付的方案，
  勝過明天才證明的最佳方案。Kirkpatrick 1983 模擬退火、
  Holland 1975 遺傳演算法、Glover 1986 禁忌搜尋的價值在「夠好且快」。
  The heuristic camp's strongest argument: the problem scale and time limits of vehicle routing and
  real-time scheduling mean exact methods cannot deliver a feasible solution before the decision
  deadline; a plan that is 2% suboptimal but delivered on time beats the optimal plan proved only
  tomorrow. The value of Kirkpatrick 1983 simulated annealing, Holland 1975 genetic algorithms, and
  Glover 1986 tabu search lies in being 'good enough and fast'.
- 綜合：實務主流是混合式（matheuristics）——啟發式給初始解，
  MIP 在鄰域內精確改善，界給出差距，三者互補而非對立。
  Synthesis: the mainstream in practice is hybrid (matheuristics) — heuristics give the initial
  solution, MIP improves it exactly within a neighbourhood, and bounds give the gap; the three
  complement rather than oppose one another.

### 分歧 2：確定性模型 + 敏感度 vs 隨機規劃 Deterministic vs Stochastic
- 確定性派：先解平均情境，再用敏感度分析（sensitivity analysis）
  看參數變動範圍；模型透明、易溝通，管理層能理解影子價格。
  The deterministic camp: first solve the average scenario, then use sensitivity analysis to see the
  range of parameter variation; the model is transparent and easy to communicate, and management can
  understand the shadow prices.
- 隨機派：Dantzig 1955 已指出，補救決策（recourse）——看到需求後
  再加班、外包、缺貨——的期望成本無法由平均情境推出；
  兩階段隨機規劃把「先承諾、後補救」寫進同一模型，才是真實決策結構。
  The stochastic camp: Dantzig 1955 already pointed out that the expected cost of recourse decisions —
  after seeing demand, working overtime, outsourcing, or stocking out — cannot be derived from the
  average scenario; two-stage stochastic programming writes 'first commit, then take recourse' into a
  single model, which is the real decision structure.
- 綜合：關鍵在補救是否便宜且快速；補救越貴、提前期越長，
  隨機模型越不可或缺，如電力機組組合與航空收益管理。
  Synthesis: the key is whether recourse is cheap and fast; the more expensive the recourse and the
  longer the lead time, the more indispensable the stochastic model, as in power unit commitment and
  airline revenue management.

### 分歧 3：單一目標 vs 多目標 Single vs Multi-Objective
- 單目標派：成本、利潤可量化，加權求和（weighted sum）即得決策；
  Pareto 前沿最終仍要選一點，不如一開始就定權重。
  The single-objective camp: cost and profit can be quantified, and a weighted sum yields the
  decision; a point on the Pareto frontier must still be chosen in the end, so it is better to fix the
  weights from the start.
- 多目標派：成本、服務水準、碳排、公平性不可通約，權重是價值判斷
  而非技術參數；先呈現 Pareto 前沿（無一目標可改善而不犧牲另一者），
  讓決策者看見取捨曲線的形狀，再選點，才誠實。
  The multi-objective camp: cost, service level, carbon emissions, and fairness are incommensurable,
  and weights are value judgements rather than technical parameters; first presenting the Pareto
  frontier (where no objective can be improved without sacrificing another), letting the decision-
  maker see the shape of the trade-off curve, and only then choosing a point, is the honest approach.
- 綜合： epsilon-限制法（ε-constraint）把次要目標轉為限制，
  既保留單目標求解效率，又能描繪前沿，是工程實務的折衷。
  Synthesis: the epsilon-constraint method turns secondary objectives into constraints, retaining
  single-objective solving efficiency while still tracing the frontier, and is the engineering-
  practice compromise.

---

## 三、深度理解 10 問 Ten Questions for Deep Understanding

1. 為何 LP 最優解（若存在）必在可行多面體的頂點？這與單純形法沿邊移動有何關係？
   Why must an LP optimal solution (if one exists) lie at a vertex of the feasible polyhedron? How is
   this related to the simplex method moving along edges?
2. 影子價格為零的限制刪掉會不會改變最優解？退化（degeneracy）時影子價格為何不唯一？
   Would deleting a constraint whose shadow price is zero change the optimal solution? Why is the
   shadow price not unique under degeneracy?
3. 整數規劃的 LP 鬆弛界可以多差？舉一個 integrality gap 很大的例子並解釋成因。
   How bad can the LP relaxation bound of integer programming be? Give an example with a very large
   integrality gap and explain its cause.
4. 模擬退火的溫度排程為何要慢冷卻？它與統計力學 Boltzmann 分布的類比精確到哪一步？
   Why must the temperature schedule of simulated annealing cool slowly? How far exactly does its
   analogy with the Boltzmann distribution of statistical mechanics hold?
5. EOQ 公式中總成本對 Q 的敏感度為何很低（平方根結構）？這對實務訂購有何啟示？
   Why is the sensitivity of total cost to Q in the EOQ formula so low (the square-root structure)?
   What does this imply for practical ordering?
6. M/M/1 佇列中利用率 ρ→1 時等待時間如何爆炸？為何「產能用滿」是服務系統的災難？
   In an M/M/1 queue, how does waiting time explode as utilization rho tends to 1? Why is 'using
   capacity to the full' a disaster for a service system?
7. 報童問題（newsvendor）的臨界分位數如何由缺貨與滯銷成本比決定？與服務水準有何別？
   How is the critical fractile of the newsvendor problem determined by the ratio of stockout to
   overstock costs? How does it differ from a service level?
8. 動態規劃的維度詛咒（curse of dimensionality）具體詛咒在哪？近似動態規劃如何繞過？
   Where exactly does the curse of dimensionality of dynamic programming curse? How does approximate
   dynamic programming circumvent it?
9. 兩階段隨機規劃中，隨機解價值（VSS）與完全資訊期望價值（EVPI）分別量度什麼？
   In two-stage stochastic programming, what do the value of the stochastic solution (VSS) and the
   expected value of perfect information (EVPI) each measure?
10. 一個模型在歷史數據上最優、部署後卻失敗，OR 角度有哪些系統性原因（目標錯置、數據漂移、博弈反應）？
   A model is optimal on historical data yet fails after deployment: from an OR viewpoint, what are the
   systematic causes (objective misalignment, data drift, gaming responses)?

---

## 四、Deep Dive 1：線性規劃與對偶 Linear Programming and Duality

Kantorovich 1939 在蘇聯生產計劃中已寫出 LP，Dantzig 1947 為美空軍
提出單純形法。LP 的幾何是核心：可行域是凸多面體，線性目標的等高面
平行移動，最後接觸點必為頂點（基本可行解）。單純形法沿頂點間的邊
走向改善方向，實務極快，儘管最壞情況指數（Klee–Minty 立方體）；
Khachiyan 1979 橢球法與 Karmarkar 1984 內點法給出多項式保證，
內點法沿可行域內部中央路徑（central path）逼近最優，大規模 LP 的主力。

Kantorovich 1939 had already written down LP in Soviet production planning, and Dantzig 1947
proposed the simplex method for the US Air Force. The geometry of LP is the core: the feasible
region is a convex polyhedron, the level sets of the linear objective move in parallel, and the last
point of contact must be a vertex (a basic feasible solution). The simplex method moves along edges
between vertices in the improving direction and is extremely fast in practice, despite exponential
worst cases (the Klee-Minty cube); Khachiyan's 1979 ellipsoid method and Karmarkar's 1984 interior-
point method give polynomial guarantees, and the interior-point method approaches the optimum along
the central path inside the feasible region, making it the mainstay for large-scale LP.

| English | 中英對照 | Meaning | 意義 |
|---|---|---|---|
| Basic feasible solution | 基本可行解 | Vertex of polyhedron | 多面體頂點，最優候選 |
| Slack variable | 鬆弛變數 | Unused resource | 未用完的資源量 |
| Shadow price | 影子價格 | Marginal value of constraint | 放寬限制的邊際價值 |
| Reduced cost | 檢驗數 | Cost of forcing variable in | 強迫變數入基的代價 |
| Degeneracy | 退化 | More tight constraints than needed | 頂點處限制過多，價格不唯一 |

$$ c^\top x^\* = b^\top y^\*, \qquad x^\*_j\,(c - A^\top y^\*)_j = 0 \quad \forall j \qquad \text{(strong duality + complementary slackness 強對偶與互補鬆弛)} $$

互補鬆弛的經濟讀法：某產品若生產（x_j>0），其資源成本恰等售價
（零超額利潤）；某資源若有剩餘，其影子價格為零。敏感度分析給出
目標係數與右端項的容許範圍（allowable range），範圍內最優基不變。

The economic reading of complementary slackness: if a product is produced (x_j>0), its resource cost
exactly equals its selling price (zero excess profit); if a resource has a surplus, its shadow price
is zero. Sensitivity analysis gives the allowable range for objective coefficients and right-hand-
side terms, within which the optimal basis does not change.

```mermaid
graph TD
    A[現實問題 Real problem] --> B[定義變數/目標/限制 Model]
    B --> C{凸且連續? Convex continuous}
    C -->|是 Yes| D[單純形/內點法 Simplex or interior point]
    C -->|否 No| E[整數/非線性方法 IP or NLP]
    D --> F[對偶價格與敏感度 Dual prices]
    F --> G[決策與瓶頸分析 Decision]
```

## 五、Deep Dive 2：整數規劃與分支定界 Integer Programming

「建不建廠、派不派車」是 0-1 決策，LP 的小數解（如建 0.4 座廠）無意義。
整數規劃（IP/MIP）是 NP-hard：背包、TSP、排程皆然。但現代求解器
（Gurobi、CPLEX、開源 HiGHS）靠三件武器實用化：強的 LP 鬆弛
（割平面如 Gomory 1958 分數割、clique cuts）、分支定界搜尋樹、
啟發式找可行解。建模技巧決定成敗：big-M 要盡量小、對稱性要打破、
固定成本用 0-1 變數配連結限制（x ≤ M·y）。

'Whether to build a plant, whether to dispatch a vehicle' are 0-1 decisions, and a fractional LP
solution (such as building 0.4 of a plant) is meaningless. Integer programming (IP/MIP) is NP-hard:
knapsack, TSP, and scheduling all are. But modern solvers (Gurobi, CPLEX, and the open-source HiGHS)
make it practical with three weapons: a strong LP relaxation (cutting planes such as Gomory's 1958
fractional cuts and clique cuts), the branch-and-bound search tree, and heuristics for finding
feasible solutions. Modelling technique decides success or failure: big-M should be as small as
possible, symmetry should be broken, and fixed costs should use a 0-1 variable with a linking
constraint (x <= M*y).

| English | 中英對照 | Meaning | 意義 |
|---|---|---|---|
| Branch and bound | 分支定界 | Split + bound + prune | 分支、給界、剪枝 |
| Cutting plane | 割平面 | Valid inequality tightening LP | 收緊鬆弛的有效不等式 |
| Integrality gap | 整數間隙 | LP bound vs IP optimum | 鬆弛界與真最優的差距 |
| Big-M | 大 M 法 | Linking binary and continuous | 連結二元與連續變數 |
| Facility location | 設施選址 | Open depots + assign demand | 開倉與分配需求的經典 MIP |

$$ \min \sum_j f_j y_j + \sum_{i,j} c_{ij} x_{ij} \;\; \text{s.t.} \;\; \sum_j x_{ij}=1,\; x_{ij} \le y_j,\; y_j\in\{0,1\} \qquad \text{(facility location 設施選址)} $$

```mermaid
graph TD
    A[MIP 模型] --> B[LP 鬆弛求解 Relaxation]
    B --> C{整數可行? Integral}
    C -->|是| D[更新最佳解 Incumbent]
    C -->|否| E[加割平面 Cutting planes]
    E --> F[分支 x=0 / x=1 Branch]
    F --> B
    D --> G[差距小於門檻則停 Gap check]
```

## 六、Deep Dive 3：啟發式與元啟發式 Heuristics and Metaheuristics

組合爆炸且時限緊迫時，啟發式以結構換速度：貪婪建構（最近鄰 TSP）、
局部搜尋（2-opt 交換）、再以元啟發式逃離局部最優——模擬退火接受
變差解的機率 exp(−Δ/T)（Kirkpatrick 1983 借自金屬退火）、
禁忌搜尋用記憶禁走回頭路（Glover 1986）、遺傳演算法用族群與交叉
（Holland 1975）、蟻群用費洛蒙正回饋（Dorigo 1992）。
評價啟發式要報三件事：與下界的差距、運行時間、多次隨機種子的變異。

When combinations explode and time limits are tight, heuristics trade structure for speed: greedy
construction (nearest-neighbour TSP), local search (2-opt swaps), and then metaheuristics to escape
local optima — simulated annealing accepts a worse solution with probability exp(-Delta/T)
(Kirkpatrick 1983, borrowed from metal annealing), tabu search uses memory to forbid going back
(Glover 1986), genetic algorithms use populations and crossover (Holland 1975), and ant colonies use
pheromone positive feedback (Dorigo 1992). Evaluating a heuristic requires reporting three things:
the gap to a lower bound, the running time, and the variation across multiple random seeds.

| English | 中英對照 | Meaning | 意義 |
|---|---|---|---|
| Local optimum | 局部最優 | No improving neighbour | 鄰域內無更好解 |
| Neighbourhood | 鄰域結構 | Moves allowed per step | 每步允許的移動集合 |
| Simulated annealing | 模擬退火 | Accept worse with prob. exp(-Δ/T) | 以機率接受變差解 |
| Tabu list | 禁忌表 | Short-term memory of moves | 近期移動的短期記憶 |
| Large neighbourhood search | 大鄰域搜尋 | Destroy and repair | 破壞再修復，排程主力 |

$$ P(\text{accept worse}) = e^{-\Delta / T}, \qquad T_{k+1} = \alpha T_k,\; 0<\alpha<1 \qquad \text{(annealing schedule 退火排程)} $$

```mermaid
graph TD
    A[初始解 Initial solution] --> B[鄰域移動 Neighbour move]
    B --> C{改善? Improving}
    C -->|是| D[接受 Accept]
    C -->|否| E{退火/禁忌規則? SA or tabu}
    E -->|接受| D
    E -->|拒絕| B
    D --> F{時限或停滯? Stop}
    F -->|否| B
    F -->|是| G[輸出最佳解 Best found]
```

## 七、Deep Dive 4：隨機模型——排隊、庫存、隨機規劃 Stochastic Models

排隊論：到達與服務的隨機性使平均等待遠大於「平均的等待」，
Kingman 公式顯示等待 ∝ ρ/(1−ρ) 再乘變異係數——波動與高利用率
相乘放大。庫存論：EOQ 平衡訂購與持有；報童問題在單期面對隨機需求，
最優訂量是需求分布的臨界分位數。隨機規劃：第一階段先承諾
（如產能、機組啟停），情境實現後第二階段補救，目標是
第一階段成本 + 期望補救成本；情境樹的規模是主要計算瓶頸，
需情境削減（scenario reduction）與分解法（Benders 1962 分解）。

Queueing theory: the randomness of arrivals and service makes mean waiting far larger than the
'waiting of the average', and Kingman's formula shows waiting proportional to rho/(1-rho) multiplied
by coefficients of variation — variability and high utilization amplify each other multiplicatively.
Inventory theory: EOQ balances ordering and holding; the newsvendor problem faces random demand in a
single period, and the optimal order quantity is the critical fractile of the demand distribution.
Stochastic programming: in the first stage one commits first (such as capacity or unit on/off
decisions), after the scenario is realized the second stage takes recourse, and the objective is
first-stage cost plus expected recourse cost; the size of the scenario tree is the main
computational bottleneck, requiring scenario reduction and decomposition methods (Benders 1962
decomposition).

| English | 中英對照 | Meaning | 意義 |
|---|---|---|---|
| Utilization ρ | 利用率 | λ/μ, must be < 1 | 到達率比服務率，須小於 1 |
| Critical fractile | 臨界分位數 | Cu/(Cu+Co) | 缺貨成本佔總邊際成本比 |
| Recourse | 補救決策 | Second-stage corrective action | 情境實現後的修正行動 |
| CVaR | 條件風險價值 | Mean of worst α tail | 最差尾部的平均損失 |
| Safety stock | 安全庫存 | Buffer against variability | 對抗波動的緩衝存量 |

$$ F(Q^\*) = \frac{C_u}{C_u + C_o} \qquad \text{(newsvendor critical fractile 報童臨界分位數)} $$

$$ \min_x \; c^\top x + \mathbb{E}_\xi[\,Q(x,\xi)\,] \qquad \text{(two-stage stochastic program 兩階段隨機規劃)} $$

```mermaid
graph TD
    A[不確定來源 Uncertainty] --> B{結構 Structure}
    B -->|到達/服務| C[排隊模型 Queueing]
    B -->|需求波動| D[庫存模型 Inventory]
    B -->|先承諾後補救| E[隨機規劃 Stochastic prog.]
    C --> F[服務水準與產能決策]
    D --> F
    E --> F
```

## 八、Deep Dive 5：動態規劃、網路流與現代前沿 DP, Networks, Frontiers

Bellman 1957 最優性原理：最優策略的後段對後段子問題亦最優，
由此得遞迴方程；最短路、背包、庫存、馬可夫決策過程（MDP）皆其化身，
強化學習的價值迭代正是隨機版 DP。網路流（最大流—最小割，
Ford 1956 與 Fulkerson 1956）把運輸、指派、匹配化為多項式問題，
是 LP 結構（全么模性，total unimodularity）使整數自動成立的典範。
前沿：線上最佳化（online optimization，無未來資訊的競爭比分析）、
決策聚焦學習（decision-focused learning，預測為決策服務）、
以及與 ML 結合的「預測—最佳化」管線誤差傳播。

Bellman's 1957 optimality principle: the tail of an optimal policy is also optimal for the tail
subproblem, from which the recursion equation follows; shortest paths, knapsack, inventory, and
Markov decision processes (MDPs) are all its incarnations, and value iteration in reinforcement
learning is exactly the stochastic version of DP. Network flows (max-flow min-cut, Ford 1956 and
Fulkerson 1956) turn transportation, assignment, and matching into polynomial problems, and are the
exemplar of LP structure (total unimodularity) making integrality hold automatically. Frontiers:
online optimization (competitive-ratio analysis without future information), decision-focused
learning (prediction in the service of decisions), and the error propagation of 'predict-then-
optimize' pipelines combined with ML.

| English | 中英對照 | Meaning | 意義 |
|---|---|---|---|
| Optimality principle | 最優性原理 | Sub-policy of optimal is optimal | 最優策略的子策略亦最優 |
| Max-flow min-cut | 最大流最小割 | Flow value = cut capacity | 流量等於最小割容量 |
| Total unimodularity | 全么模性 | LP vertices automatically integral | LP 頂點自動為整數 |
| Competitive ratio | 競爭比 | Online vs offline optimum | 線上演算法相對離線最優 |
| MDP | 馬可夫決策過程 | States, actions, rewards | 狀態、行動、獎勵的框架 |

$$ \max \sum_{j} f_{sj} \quad \text{s.t.} \quad \sum_i f_{ij} = \sum_k f_{jk}\;\forall j \ne s,t,\;\; 0 \le f_{ij} \le u_{ij} \qquad \text{(max flow 最大流)} $$

```mermaid
graph TD
    A[序貫決策 Sequential decision] --> B{狀態空間大小 State space}
    B -->|小 Small| C[精確 DP Exact DP]
    B -->|大 Large| D[近似 DP / 強化學習 ADP or RL]
    A --> E[網路結構 Network structure]
    E --> F[流/匹配多項式演算法 Flow algorithms]
    C --> G[策略 Policy]
    D --> G
    F --> G
```

---

## 九、詳解 1：為何 LP 最優在頂點
目標等高面是超平面，沿改善方向平行移動，直到與多面體最後相接。
若接觸集含兩個不同點，整段線段皆最優，其端點延伸至頂點仍最優；
若接觸於面內部，沿面移動不改變目標，直到碰到邊界即頂點。
故存在頂點最優解。單純形法因此只需在頂點間沿邊移動，
每步進基一個變數、離基一個變數，目標單調改善（退化時持平）。

The level sets of the objective form hyperplanes, moving in parallel in the improving direction
until they last touch the polyhedron. If the contact set contains two distinct points, the whole
segment is optimal, and extending its endpoints to a vertex remains optimal; if contact is in the
interior of a face, moving along the face does not change the objective until the boundary, that is,
a vertex, is reached. Hence a vertex optimal solution exists. The simplex method therefore needs
only to move along edges between vertices, at each step bringing one variable into the basis and
removing one variable from the basis, with the objective improving monotonically (staying level
under degeneracy). A linear objective over a polytope attains its optimum at a vertex; the simplex
method walks vertex to vertex along improving edges.

## 十、詳解 2：影子價格與退化
互補鬆弛：限制未用滿（鬆弛>0）則其對偶變數為零，刪之不影響最優；
限制用滿也可能價格為零（退化：多於 n 個限制在同一頂點相交，
對偶最優不唯一，影子價格成為一個區間）。實務含義：求解器報告的
單一價格在退化時是區間一端，放寬與收緊的邊際價值可能不同，
做產能投資決策前應查價格區間而非點估計。

Complementary slackness: if a constraint is not used up (slack > 0), its dual variable is zero, and
deleting it does not affect the optimum; a constraint that is used up may still have price zero
(degeneracy: more than n constraints intersect at the same vertex, the dual optimum is not unique,
and the shadow price becomes an interval). The practical meaning is: the single price reported by a
solver under degeneracy is one end of an interval, and the marginal values of relaxing and
tightening may differ, so before making a capacity investment decision one should check the price
interval rather than a point estimate. Under degeneracy dual optima form a set; report price ranges,
not a single shadow price, before investing in capacity.

## 十一、詳解 3：整數間隙可以多大
集合覆蓋（set cover）或固定成本網路中，LP 可把 y 取 1/k 分攤固定成本，
界遠低於整數最優，gap 可隨規模無界增長。成因是鬆弛允許「部分開設」
享受全部規模經濟。對策是更強的建模（disaggregated constraints、
flow-cover cuts）把鬆弛收緊——建模品質往往比求解器參數更重要。

In set cover or fixed-cost networks, LP can take y as 1/k to spread the fixed cost, so the bound is
far below the integer optimum and the gap can grow without bound as the scale increases. The cause
is that the relaxation allows 'partial opening' to enjoy all the economies of scale. The remedy is
stronger modelling (disaggregated constraints, flow-cover cuts) to tighten the relaxation —
modelling quality is often more important than solver parameters. Weak formulations let fractional
variables dodge fixed costs; strengthening the formulation beats tuning the solver.

## 十二、詳解 4：退火冷卻與 Boltzmann 類比
固定溫度 T 時，Metropolis 接受規則的馬可夫鏈穩態分布正比於
exp(−E/T)，T→0 時集中於全域最優；但達到穩態所需時間隨 T 降低
指數增長，慢冷卻（對數排程）有收斂保證卻慢得不可用，
實務用幾何冷卻 α≈0.95–0.99 並多次重啟。類比精確在穩態分布，
不精確在有限時間行為——這正是啟發式的本質：放棄保證換速度。

At fixed temperature T, the stationary distribution of the Markov chain under the Metropolis
acceptance rule is proportional to exp(-E/T), concentrating on the global optimum as T tends to 0;
but the time needed to reach stationarity grows exponentially as T decreases, and slow cooling (a
logarithmic schedule) has a convergence guarantee yet is too slow to use, so in practice geometric
cooling with alpha approximately 0.95-0.99 and multiple restarts are used. The analogy is exact for
the stationary distribution and inexact for finite-time behaviour — and this is precisely the
essence of heuristics: giving up guarantees in exchange for speed. The Boltzmann analogy is exact
for the stationary distribution, not for finite-time behaviour; practice trades guarantees for
speed.

## 十三、詳解 5：EOQ 的平方根穩健性
總成本 C(Q)=KD/Q + hQ/2，在 Q* 處兩項相等；Q 偏離 20%，
成本只升約 1.7%（因 C/C* = (r+1/r)/2，r=1.2 時為 1.017）。
故 EOQ 應取整到包裝單位、配合供應商 MOQ 幾乎不損失；
反之參數 K、h 估錯一倍，Q* 只錯 √2 倍。平方根結構是
「粗估參數、精確執行」可行的數學理由。

Total cost C(Q)=KD/Q + hQ/2, and at Q* the two terms are equal; if Q deviates by 20%, cost rises by
only about 1.7% (because C/C* = (r+1/r)/2, which is 1.017 when r=1.2). Hence the EOQ should be
rounded to packaging units and matched to a supplier MOQ with almost no loss; conversely, if the
parameters K and h are misestimated by a factor of two, Q* is wrong by only a factor of the square
root of 2. The square-root structure is the mathematical reason why 'roughly estimating parameters
and executing precisely' is feasible. EOQ cost is flat near the optimum; rounding to pack sizes
costs almost nothing, so rough parameters suffice.

## 十四、詳解 6：利用率爆炸與產能規劃
M/M/1 平均等待 W=1/(μ−λ)，ρ=0.9 時等待是服務時間的 10 倍，
ρ=0.99 時 100 倍。確定性思維「平均到達<平均服務即可」忽略
隨機堆積的非線性：閒置產能無法儲存以補高峰。服務系統
（急診、客服、雲端伺服器）須以平方根 staffing 法則留緩衝，
目標利用率常設 0.8–0.9 而非逼近 1。

The M/M/1 mean waiting time is W=1/(mu-lambda); at rho=0.9 the wait is 10 times the service time,
and at rho=0.99 it is 100 times. The deterministic thinking that 'average arrivals below average
service is enough' ignores the nonlinearity of random accumulation: idle capacity cannot be stored
to cover peaks. Service systems (emergency departments, customer service, cloud servers) must leave
a buffer by the square-root staffing rule, with target utilization often set at 0.8-0.9 rather than
approaching 1. Waiting blows up like 1/(1-rho); idle capacity cannot be banked, so service systems
must staff for variability, not averages.

## 十五、詳解 7：報童臨界分位數
多訂一單位：賣出賺 C_u（避免缺貨損失），賣不出虧 C_o（滯銷）。
邊際期望為零時 F(Q*)=C_u/(C_u+C_o)。注意這是「不缺貨機率」
的最優值，由成本比內生決定，不同於外加的服務水準目標（如 95%）；
若管理層堅持 95% 服務水準，等於隱含宣稱 C_u:C_o = 19:1，
應把這個隱含估值攤開檢視。

Ordering one more unit: if it sells, it earns C_u (avoiding the stockout loss); if it does not sell,
it loses C_o (overstock). When the marginal expectation is zero, F(Q*)=C_u/(C_u+C_o). Note that this
is the optimal value of the 'probability of not stocking out', determined endogenously by the cost
ratio, and different from an externally imposed service-level target (such as 95%); if management
insists on a 95% service level, that implicitly declares C_u:C_o = 19:1, and this implicit valuation
should be laid open for examination. The critical fractile is an endogenous service level; a
mandated 95% target implicitly prices stockouts at 19:1.

## 十六、詳解 8：維度詛咒與近似 DP
狀態有 d 個維度、每維 m 個取值，狀態數 m^d，價值函數表存不下、
轉移算不完，這就是詛咒。近似動態規劃以參數化價值函數
V(s)≈θᵀφ(s) 取代表格，用模擬抽樣估計梯度或 TD 誤差更新 θ，
強化學習（Q-learning、actor-critic）正是此路線。
代價是失去最優保證，須以模擬評估策略品質。

If the state has d dimensions with m values in each dimension, the number of states is m^d, the
value-function table cannot be stored and the transitions cannot all be computed — this is the
curse. Approximate dynamic programming replaces the table with a parameterized value function V(s)
approximately theta-transpose phi(s), using simulation sampling to estimate gradients or TD errors
to update theta; reinforcement learning (Q-learning, actor-critic) is exactly this route. The price
is losing the optimality guarantee, so policy quality must be assessed by simulation. State space
grows as m^d; ADP replaces tables with function approximation and simulation, trading guarantees for
scale.

## 十七、詳解 9：VSS 與 EVPI
EVPI（完全資訊期望價值）= 知道未來再決策能省多少，是預測投資的上限；
VSS（隨機解價值）= 用隨機模型比用平均值模型省多少，
是「認真建模」的報酬。兩者皆非負且 VSS ≤ EVPI。
若 VSS≈0，確定性模型夠用；若 EVPI 大，應投資預測或柔性（flexibility）。

EVPI (expected value of perfect information) is how much can be saved by knowing the future before
deciding, and is the upper limit on investment in forecasting; VSS (value of the stochastic
solution) is how much is saved by using a stochastic model rather than a mean-value model, and is
the reward for 'modelling seriously'. Both are nonnegative and VSS is at most EVPI. If VSS is
approximately 0, a deterministic model suffices; if EVPI is large, one should invest in forecasting
or flexibility. EVPI caps the value of forecasting; VSS measures the payoff of modelling uncertainty
at all. Compute both before building big.

## 十八、詳解 10：模型部署失敗的 OR 診斷
常見死因：目標錯置（最佳化代理指標而非真目標，Goodhart 定律）、
限制遺漏（未寫入的法規、慣例在現實中綁住手腳）、數據漂移
（需求分布已變，參數過期）、博弈反應（被最佳化的人改變行為，
如司機繞開演算法派單）。對策：上線前做敏感度與壓力測試、
保留人工否決、監控實際 vs 模型預測的偏差並定期重估參數。

Common causes of death: objective misalignment (optimizing a proxy indicator rather than the true
objective, Goodhart's law), omitted constraints (regulations and conventions not written in that
bind in reality), data drift (the demand distribution has changed and the parameters are stale), and
gaming responses (the people being optimized change their behaviour, such as drivers avoiding
algorithmic dispatch). The remedies: before going live, perform sensitivity and stress tests, retain
a human veto, monitor the deviation between actual outcomes and model predictions, and periodically
re-estimate the parameters. Deployment fails via wrong objectives, missing constraints, drift, and
gaming; monitor realised vs predicted and re-estimate.

---

## 參考文獻 References

| Scholar 學者 | Year 年份 | Contribution 貢獻 |
|---|---|---|
| Kantorovich 1939 | 1939 | LP formulation for production planning 生產計劃的 LP 表述 |
| Dantzig 1947 | 1947 | Simplex method 單純形法 |
| Kuhn 1951 | 1951 | KKT optimality conditions 最優性條件 |
| Bellman 1957 | 1957 | Dynamic programming 動態規劃 |
| Land 1960 | 1960 | Branch and bound 分支定界（with Doig） |
| Benders 1962 | 1962 | Benders decomposition 分解法 |
| Holland 1975 | 1975 | Genetic algorithms 遺傳演算法 |
| Kirkpatrick 1983 | 1983 | Simulated annealing 模擬退火 |
| Karmarkar 1984 | 1984 | Interior-point method 內點法 |
| Glover 1986 | 1986 | Tabu search 禁忌搜尋 |

## 深度總結 Deep Insights Summary

1. **建模先於求解** — Modelling before solving: 變數、目標、限制寫對，
   求解器只是執行；寫錯，再快的演算法也精確地解錯問題。
   Modelling before solving: get the variables, objective, and constraints right, and the solver is
   merely executing; get them wrong, and however fast the algorithm, it precisely solves the wrong
   problem.
2. **凸性是分水嶺** — Convexity divides easy from hard:
   凸問題有證書，非凸靠界與啟發式管理差距。
   Convexity divides easy from hard: convex problems have certificates, while nonconvex ones rely on
   bounds and heuristics to manage the gap.
3. **對偶是價格系統** — Duality prices scarcity:
   影子價格指出瓶頸與投資方向。
   Duality prices scarcity: shadow prices point to the bottleneck and the direction of investment.
4. **不確定性有成本** — Variability costs money:
   排隊、庫存、隨機規劃量化波動的代價。
   Variability costs money: queueing, inventory, and stochastic programming quantify the price of
   variability.
5. **差距即誠實** — Report the gap: 給出下界與差距，
   比宣稱「最佳」更專業。
   Report the gap: giving a lower bound and a gap is more professional than claiming to be 'optimal'.

**自學建議 Study plan**
- 必讀：Hillier & Lieberman《Introduction to Operations Research》；
  Bertsimas & Tsitsiklis《Introduction to Linear Optimization》。
  Essential reading: Hillier & Lieberman, Introduction to Operations Research; Bertsimas & Tsitsiklis,
  Introduction to Linear Optimization.
- 工具：Python（PuLP / OR-Tools / HiGHS）、NumPy、Matplotlib（原文建議）。
  Tools: Python (PuLP / OR-Tools / HiGHS), NumPy, Matplotlib (as recommended in the original text).
- 練習：用 OR-Tools 解一個設施選址 MIP，報告 LP 界、整數解與 gap；
  再用模擬退火解同一問題的 TSP 版本，比較差距與時間。
  Exercise: use OR-Tools to solve a facility-location MIP and report the LP bound, the integer
  solution, and the gap; then use simulated annealing to solve the TSP version of the same problem and
  compare the gap and the time.
- 產出：選一個真實排程或庫存問題，寫出三元組模型、求解、做敏感度分析。
  Output: choose a real scheduling or inventory problem, write out the three-part model, solve it, and
  perform sensitivity analysis.

---

## 附錄 A：數值算例 Worked Example——產品組合與影子價格

工廠生產甲、乙兩產品，利潤分別 3、5（萬元/單位），
受兩道工序產能限制：工序一 1·x₁+2·x₂ ≤ 8，工序二 3·x₁+2·x₂ ≤ 12，
x₁,x₂ ≥ 0。頂點逐一評估：(0,0) 利潤 0；(4,0) 利潤 12；
(0,4) 利潤 20；兩限制交點解 1x₁+2x₂=8、3x₁+2x₂=12 得 x₁=2、x₂=3，
利潤 3×2+5×3=21 為最優。對偶：min 8y₁+12y₂，
s.t. y₁+3y₂ ≥ 3、2y₁+2y₂ ≥ 5、y ≥ 0；由互補鬆弛
（x₁,x₂>0 故兩對偶限制取等號）解得 y₂=0.5、y₁=1.5，
對偶目標 8×1.5+12×0.5=21，與原問題相等，驗證強對偶。
經濟讀法：工序一產能每增一單位，利潤增 1.5 萬元，
是瓶頸所在；若外包工序一的單價低於 1.5，外包划算。
敏感度：利潤係數在一定範圍內變動時最優頂點不變，
但影子價格隨係數線性變——投資決策應同時看兩者。

A factory produces two products, A and B, with profits of 3 and 5 respectively (in ten-thousand yuan
per unit), subject to two process capacity constraints: process one 1*x1+2*x2 <= 8, process two
3*x1+2*x2 <= 12, x1,x2 >= 0. Evaluating the vertices one by one: (0,0) gives profit 0; (4,0) gives
profit 12; (0,4) gives profit 20; solving the intersection of the two constraints, 1x1+2x2=8 and
3x1+2x2=12, gives x1=2 and x2=3, with profit 3*2+5*3=21, which is optimal. The dual is: minimize
8y1+12y2, subject to y1+3y2 >= 3, 2y1+2y2 >= 5, y >= 0; by complementary slackness (x1,x2>0, so both
dual constraints hold with equality) one obtains y2=0.5 and y1=1.5, and the dual objective
8*1.5+12*0.5=21 equals the primal, verifying strong duality. The economic reading: each additional
unit of process-one capacity increases profit by 15,000 yuan, and it is where the bottleneck lies;
if the unit price of outsourcing process one is below 1.5, outsourcing is worthwhile. Sensitivity:
when the profit coefficients vary within a certain range the optimal vertex does not change, but the
shadow prices change linearly with the coefficients — investment decisions should look at both
together. The dual optimum equals the primal (21); shadow prices 1.5 and 0.5 price the two
capacities and identify the bottleneck.

## 附錄 B：實務陷阱清單 Practical Pitfalls

- **單位不一致**：成本以萬元、產能以小時混寫，影子價格隨之失真；
  建模前先統一單位並在變數命名中標註。
  Inconsistent units: writing costs in ten-thousand yuan and capacity in hours in a mixed way distorts
  the shadow prices accordingly; unify the units before modelling and annotate them in the variable
  names.
- **big-M 過大**：M 取 10⁹ 使 LP 鬆弛極弱、數值不穩；
  M 應取邏輯上界的最小值，如產能上限本身。
  big-M too large: taking M as 10^9 makes the LP relaxation extremely weak and numerically unstable; M
  should take the smallest logical upper bound, such as the capacity limit itself.
- **忘記不可行診斷**：模型無解時用 IIS（不可約不可行子系統）
  定位衝突限制，而非隨意放寬。
  Forgetting infeasibility diagnosis: when a model has no solution, use an IIS (irreducible infeasible
  subsystem) to locate the conflicting constraints rather than relaxing arbitrarily.
- **只報最優值不報差距**：MIP 提前停止時必須報告 gap，
  否則決策者誤以為已最優。
  Reporting only the optimal value and not the gap: when a MIP stops early, the gap must be reported,
  otherwise the decision-maker mistakenly believes it is already optimal.
- **平均值陷阱**：以平均需求做產能規劃，忽略補救成本的非線性；
  至少做三情境（低/中/高）檢查。
  The average-value trap: planning capacity from average demand ignores the nonlinearity of recourse
  costs; check at least three scenarios (low/medium/high).
- **目標遺漏軟限制**：員工偏好、客戶關係等未入模因素
  會在執行時以「不可行」形式回來，應以罰則項入模。
  Omitting soft constraints from the objective: factors not in the model, such as employee preferences
  and customer relationships, will return at execution time in the form of 'infeasibility', and should
  be brought into the model as penalty terms.
- **求解器當黑箱**：不看對偶與敏感度，等於放棄 OR 最有價值的
  診斷資訊——瓶頸在哪、放寬值多少錢。
  Treating the solver as a black box: not looking at duality and sensitivity amounts to giving up OR's
  most valuable diagnostic information — where the bottleneck is, and how much relaxing it is worth.

## 附錄 C：術語對照 Glossary

| English | 中文 | 一句話定義 |
|---|---|---|
| Feasible region | 可行域 | 滿足全部限制的解集合 |
| Objective function | 目標函數 | 要最佳化的量化指標 |
| Constraint | 限制式 | 不容違反的條件 |
| Optimality gap | 最優性差距 | 現有解與下界的相對距離 |
| Sensitivity analysis | 敏感度分析 | 參數變動下結論的穩健性 |
| Scenario | 情境 | 不確定參數的一組實現值 |
| Recourse | 補救 | 看到情境後的修正決策 |
| Bottleneck | 瓶頸 | 影子價格最高的稀缺資源 |
