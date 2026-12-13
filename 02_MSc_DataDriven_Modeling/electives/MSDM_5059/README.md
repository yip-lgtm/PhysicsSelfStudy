# MSDM 5059 — Operations Research and Optimization 運籌學與最佳化
> **HKUST MSDM_5059 | intermediate, requires prior physics + calculus 中級，需物理與微積分基礎**
> **Bilingual 深度自學檔案 · 中英對照**

運籌學（Operations Research, OR）源於二戰期間英國雷達與護航船隊的資源分配，
戰後由 Dantzig 1947 的單純形法（simplex method）把「在限制下做最好決定」
變成可計算的學科。本課三大支柱正是原文點名的 **LP/IP（線性／整數規劃）、
Heuristics（啟發式演算法）、Stochastic（隨機模型）**：先學確定性最佳化，
再學組合爆炸時如何近似，最後學不確定性下如何決策。
OR asks: given scarce resources and hard constraints, what is the provably
best decision — and when proof is too expensive, how good is good enough?

---

## 一、核心心智模型 Core Mental Models（5 個）

### 模型 1：決策—目標—限制三元組 Decision–Objective–Constraints
任何 OR 問題先拆三件事：決策變數（decision variables，我能控制什麼）、
目標函數（objective，我在乎什麼）、限制式（constraints，什麼不容違反）。
寫不出這三者，問題就還沒定義好；寫得出，模型已完成一半。
物理類比：變分原理中泛函是目標、邊界條件是限制、場函數是決策。
Modelling is translation: a vague managerial wish becomes algebra,
and every modelling error is a translation error, not a solver error.

### 模型 2：凸性使局部即全域 Convexity: Local = Global
目標與可行域皆凸（convex）時，任何局部最優都是全域最優，
梯度為零（或 KKT 條件）即證書。LP、二次規劃、凸規劃因此可多項式求解。
非凸（整數、固定成本、雙線性）則埋藏指數多個局部最優，是困難的根源。
Kuhn 1951 與 Tucker 1951 的 KKT 條件是凸最佳化的「牛頓定律」：
最優點處，目標梯度被限制梯度的非負組合抵消，如力的平衡。

### 模型 3：對偶即價格 Duality Is Pricing
每個限制都有影子價格（shadow price）：放寬一單位資源，目標改善多少。
LP 對偶把「分配資源」與「為資源定價」變成同一問題的兩面，
強對偶定理保證兩者最優值相等。對偶變數就是經濟學的邊際價值、
物理學的 Lagrange 乘子——三者是同一數學物件。
若某資源影子價格為零，它不稀缺；價格最高者是系統瓶頸（bottleneck）。

### 模型 4：鬆弛與界 Relaxation and Bounds
把難問題放寬（整數→連續、刪限制、Lagrange 鬆弛）得易解問題，
其最優值是原問題的界（bound）。分支定界（branch and bound）就是
「鬆弛給界、分支縮小差距、剪枝丟棄不可能的分支」的系統搜尋。
Land 1960 與 Doig 1960 提出此法；現代求解器靠割平面（cutting planes）
把 LP 鬆弛收緊，使界逼近整數最優，差距（gap）即品質證書。

### 模型 5：不確定性要入模 Uncertainty Belongs in the Model
需求、到達、故障皆隨機時，用期望值代入確定性模型（certainty equivalence）
通常次優甚至不可行：平均需求下剛好的產能，一半時間缺貨。
隨機規劃（stochastic programming）、排隊論、庫存理論的共同信念是
先刻畫分布，再最佳化期望成本或風險度量（如 CVaR）。
Jensen 不等式提醒：非線性成本的期望 ≠ 期望的成本，波動本身有代價。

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
- 啟發式派最強論點：車輛路徑、即時排程的問題規模與時限使精確法
  在決策期限前交不出可行解；一個 2% 次優但準時交付的方案，
  勝過明天才證明的最佳方案。Kirkpatrick 1983 模擬退火、
  Holland 1975 遺傳演算法、Glover 1986 禁忌搜尋的價值在「夠好且快」。
- 綜合：實務主流是混合式（matheuristics）——啟發式給初始解，
  MIP 在鄰域內精確改善，界給出差距，三者互補而非對立。

### 分歧 2：確定性模型 + 敏感度 vs 隨機規劃 Deterministic vs Stochastic
- 確定性派：先解平均情境，再用敏感度分析（sensitivity analysis）
  看參數變動範圍；模型透明、易溝通，管理層能理解影子價格。
- 隨機派：Dantzig 1955 已指出，補救決策（recourse）——看到需求後
  再加班、外包、缺貨——的期望成本無法由平均情境推出；
  兩階段隨機規劃把「先承諾、後補救」寫進同一模型，才是真實決策結構。
- 綜合：關鍵在補救是否便宜且快速；補救越貴、提前期越長，
  隨機模型越不可或缺，如電力機組組合與航空收益管理。

### 分歧 3：單一目標 vs 多目標 Single vs Multi-Objective
- 單目標派：成本、利潤可量化，加權求和（weighted sum）即得決策；
  Pareto 前沿最終仍要選一點，不如一開始就定權重。
- 多目標派：成本、服務水準、碳排、公平性不可通約，權重是價值判斷
  而非技術參數；先呈現 Pareto 前沿（無一目標可改善而不犧牲另一者），
  讓決策者看見取捨曲線的形狀，再選點，才誠實。
- 綜合： epsilon-限制法（ε-constraint）把次要目標轉為限制，
  既保留單目標求解效率，又能描繪前沿，是工程實務的折衷。

---

## 三、深度理解 10 問 Ten Questions for Deep Understanding

1. 為何 LP 最優解（若存在）必在可行多面體的頂點？這與單純形法沿邊移動有何關係？
2. 影子價格為零的限制刪掉會不會改變最優解？退化（degeneracy）時影子價格為何不唯一？
3. 整數規劃的 LP 鬆弛界可以多差？舉一個 integrality gap 很大的例子並解釋成因。
4. 模擬退火的溫度排程為何要慢冷卻？它與統計力學 Boltzmann 分布的類比精確到哪一步？
5. EOQ 公式中總成本對 Q 的敏感度為何很低（平方根結構）？這對實務訂購有何啟示？
6. M/M/1 佇列中利用率 ρ→1 時等待時間如何爆炸？為何「產能用滿」是服務系統的災難？
7. 報童問題（newsvendor）的臨界分位數如何由缺貨與滯銷成本比決定？與服務水準有何別？
8. 動態規劃的維度詛咒（curse of dimensionality）具體詛咒在哪？近似動態規劃如何繞過？
9. 兩階段隨機規劃中，隨機解價值（VSS）與完全資訊期望價值（EVPI）分別量度什麼？
10. 一個模型在歷史數據上最優、部署後卻失敗，OR 角度有哪些系統性原因（目標錯置、數據漂移、博弈反應）？

---

## 四、Deep Dive 1：線性規劃與對偶 Linear Programming and Duality

Kantorovich 1939 在蘇聯生產計劃中已寫出 LP，Dantzig 1947 為美空軍
提出單純形法。LP 的幾何是核心：可行域是凸多面體，線性目標的等高面
平行移動，最後接觸點必為頂點（基本可行解）。單純形法沿頂點間的邊
走向改善方向，實務極快，儘管最壞情況指數（Klee–Minty 立方體）；
Khachiyan 1979 橢球法與 Karmarkar 1984 內點法給出多項式保證，
內點法沿可行域內部中央路徑（central path）逼近最優，大規模 LP 的主力。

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
EN: A linear objective over a polytope attains its optimum at a vertex;
the simplex method walks vertex to vertex along improving edges.

## 十、詳解 2：影子價格與退化
互補鬆弛：限制未用滿（鬆弛>0）則其對偶變數為零，刪之不影響最優；
限制用滿也可能價格為零（退化：多於 n 個限制在同一頂點相交，
對偶最優不唯一，影子價格成為一個區間）。實務含義：求解器報告的
單一價格在退化時是區間一端，放寬與收緊的邊際價值可能不同，
做產能投資決策前應查價格區間而非點估計。
EN: Under degeneracy dual optima form a set; report price ranges,
not a single shadow price, before investing in capacity.

## 十一、詳解 3：整數間隙可以多大
集合覆蓋（set cover）或固定成本網路中，LP 可把 y 取 1/k 分攤固定成本，
界遠低於整數最優，gap 可隨規模無界增長。成因是鬆弛允許「部分開設」
享受全部規模經濟。對策是更強的建模（disaggregated constraints、
flow-cover cuts）把鬆弛收緊——建模品質往往比求解器參數更重要。
EN: Weak formulations let fractional variables dodge fixed costs;
strengthening the formulation beats tuning the solver.

## 十二、詳解 4：退火冷卻與 Boltzmann 類比
固定溫度 T 時，Metropolis 接受規則的馬可夫鏈穩態分布正比於
exp(−E/T)，T→0 時集中於全域最優；但達到穩態所需時間隨 T 降低
指數增長，慢冷卻（對數排程）有收斂保證卻慢得不可用，
實務用幾何冷卻 α≈0.95–0.99 並多次重啟。類比精確在穩態分布，
不精確在有限時間行為——這正是啟發式的本質：放棄保證換速度。
EN: The Boltzmann analogy is exact for the stationary distribution,
not for finite-time behaviour; practice trades guarantees for speed.

## 十三、詳解 5：EOQ 的平方根穩健性
總成本 C(Q)=KD/Q + hQ/2，在 Q* 處兩項相等；Q 偏離 20%，
成本只升約 1.7%（因 C/C* = (r+1/r)/2，r=1.2 時為 1.017）。
故 EOQ 應取整到包裝單位、配合供應商 MOQ 幾乎不損失；
反之參數 K、h 估錯一倍，Q* 只錯 √2 倍。平方根結構是
「粗估參數、精確執行」可行的數學理由。
EN: EOQ cost is flat near the optimum; rounding to pack sizes
costs almost nothing, so rough parameters suffice.

## 十四、詳解 6：利用率爆炸與產能規劃
M/M/1 平均等待 W=1/(μ−λ)，ρ=0.9 時等待是服務時間的 10 倍，
ρ=0.99 時 100 倍。確定性思維「平均到達<平均服務即可」忽略
隨機堆積的非線性：閒置產能無法儲存以補高峰。服務系統
（急診、客服、雲端伺服器）須以平方根 staffing 法則留緩衝，
目標利用率常設 0.8–0.9 而非逼近 1。
EN: Waiting blows up like 1/(1−ρ); idle capacity cannot be banked,
so service systems must staff for variability, not averages.

## 十五、詳解 7：報童臨界分位數
多訂一單位：賣出賺 C_u（避免缺貨損失），賣不出虧 C_o（滯銷）。
邊際期望為零時 F(Q*)=C_u/(C_u+C_o)。注意這是「不缺貨機率」
的最優值，由成本比內生決定，不同於外加的服務水準目標（如 95%）；
若管理層堅持 95% 服務水準，等於隱含宣稱 C_u:C_o = 19:1，
應把這個隱含估值攤開檢視。
EN: The critical fractile is an endogenous service level;
a mandated 95% target implicitly prices stockouts at 19:1.

## 十六、詳解 8：維度詛咒與近似 DP
狀態有 d 個維度、每維 m 個取值，狀態數 m^d，價值函數表存不下、
轉移算不完，這就是詛咒。近似動態規劃以參數化價值函數
V(s)≈θᵀφ(s) 取代表格，用模擬抽樣估計梯度或 TD 誤差更新 θ，
強化學習（Q-learning、actor-critic）正是此路線。
代價是失去最優保證，須以模擬評估策略品質。
EN: State space grows as m^d; ADP replaces tables with function
approximation and simulation, trading guarantees for scale.

## 十七、詳解 9：VSS 與 EVPI
EVPI（完全資訊期望價值）= 知道未來再決策能省多少，是預測投資的上限；
VSS（隨機解價值）= 用隨機模型比用平均值模型省多少，
是「認真建模」的報酬。兩者皆非負且 VSS ≤ EVPI。
若 VSS≈0，確定性模型夠用；若 EVPI 大，應投資預測或柔性（flexibility）。
EN: EVPI caps the value of forecasting; VSS measures the payoff
of modelling uncertainty at all. Compute both before building big.

## 十八、詳解 10：模型部署失敗的 OR 診斷
常見死因：目標錯置（最佳化代理指標而非真目標，Goodhart 定律）、
限制遺漏（未寫入的法規、慣例在現實中綁住手腳）、數據漂移
（需求分布已變，參數過期）、博弈反應（被最佳化的人改變行為，
如司機繞開演算法派單）。對策：上線前做敏感度與壓力測試、
保留人工否決、監控實際 vs 模型預測的偏差並定期重估參數。
EN: Deployment fails via wrong objectives, missing constraints,
drift, and gaming; monitor realised vs predicted and re-estimate.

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
2. **凸性是分水嶺** — Convexity divides easy from hard:
   凸問題有證書，非凸靠界與啟發式管理差距。
3. **對偶是價格系統** — Duality prices scarcity:
   影子價格指出瓶頸與投資方向。
4. **不確定性有成本** — Variability costs money:
   排隊、庫存、隨機規劃量化波動的代價。
5. **差距即誠實** — Report the gap: 給出下界與差距，
   比宣稱「最佳」更專業。

**自學建議 Study plan**
- 必讀：Hillier & Lieberman《Introduction to Operations Research》；
  Bertsimas & Tsitsiklis《Introduction to Linear Optimization》。
- 工具：Python（PuLP / OR-Tools / HiGHS）、NumPy、Matplotlib（原文建議）。
- 練習：用 OR-Tools 解一個設施選址 MIP，報告 LP 界、整數解與 gap；
  再用模擬退火解同一問題的 TSP 版本，比較差距與時間。
- 產出：選一個真實排程或庫存問題，寫出三元組模型、求解、做敏感度分析。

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
EN: The dual optimum equals the primal (21); shadow prices
1.5 and 0.5 price the two capacities and identify the bottleneck.

## 附錄 B：實務陷阱清單 Practical Pitfalls

- **單位不一致**：成本以萬元、產能以小時混寫，影子價格隨之失真；
  建模前先統一單位並在變數命名中標註。
- **big-M 過大**：M 取 10⁹ 使 LP 鬆弛極弱、數值不穩；
  M 應取邏輯上界的最小值，如產能上限本身。
- **忘記不可行診斷**：模型無解時用 IIS（不可約不可行子系統）
  定位衝突限制，而非隨意放寬。
- **只報最優值不報差距**：MIP 提前停止時必須報告 gap，
  否則決策者誤以為已最優。
- **平均值陷阱**：以平均需求做產能規劃，忽略補救成本的非線性；
  至少做三情境（低/中/高）檢查。
- **目標遺漏軟限制**：員工偏好、客戶關係等未入模因素
  會在執行時以「不可行」形式回來，應以罰則項入模。
- **求解器當黑箱**：不看對偶與敏感度，等於放棄 OR 最有價值的
  診斷資訊——瓶頸在哪、放寬值多少錢。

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
