# 數據驅動建模碩士 — 演算法與物件導向程式設計
# MSDM — Algorithms and OOP

> 香港科技大學 MSDM_5051 | 中級，需物理與微積分基礎
> HKUST MSDM_5051 | intermediate, requires prior physics and calculus
> Bilingual study file · 中英對照深度自學檔案

本課回答兩個問題：點樣設計快而正確的演算法（algorithms），
以及點樣把程式組織成可維護的物件系統（object-oriented programming）。
對數據驅動建模而言，模型再好，跑唔郁或改唔郁都係零。

This course answers two questions: how to design algorithms that are
fast and correct, and how to organise code into maintainable object
systems. For data-driven modelling, a brilliant model that cannot run
or cannot be changed is worth nothing.

---

## 核心心智模型 Core Mental Models

### 模型 1：複雜度係資源合約 Complexity is a resource contract

- 演算法唔止要正確，仲要喺時間同記憶體預算內完成。
  An algorithm must not only be correct; it must also finish within its time and memory
  budgets.
- Big-O 描述輸入規模 $n$ 增長時成本的增長率，忽略常數。
  Big-O describes how cost grows as the input size $n$ grows, ignoring constant factors.
- Knuth 1968《The Art of Computer Programming》奠定演算法分析學科。
  Knuth 1968, *The Art of Computer Programming*, founded the discipline of algorithm
  analysis.
- $O(n \log n)$ 同 $O(n^2)$ 喺 $n=10^6$ 時差六個數量級。
  $O(n \log n)$ and $O(n^2)$ differ by six orders of magnitude when $n=10^6$.
- 中文要點：先估增長率，再談微優化。
- English point: first estimate the growth rate, and only then talk about micro-optimisation.
- 失敗模式：細數據測試全過，上線大數據即超時。
  Failure mode: it passes every test on small data, then times out as soon as large data
  arrives in production.

### 模型 2：數據結構決定操作成本 Data structures set operation costs

- 選結構即選邊啲操作平、邊啲貴：查、插、刪、遍歷。
  Choosing a structure means choosing which operations are cheap and which are
  expensive: searching, inserting, deleting, and traversing.
- 陣列隨機存取 $O(1)$，中間插入 $O(n)$；鏈表相反。
  An array gives $O(1)$ random access but $O(n)$ insertion in the middle; a linked list
  is the opposite.
- 雜湊表平均查詢 $O(1)$，有序樹查詢 $O(\log n)$ 但支援範圍查詢。
  A hash table gives average $O(1)$ lookup; an ordered tree gives $O(\log n)$ lookup but
  supports range queries.
- Cormen 1990 等人《Introduction to Algorithms》係標準參考。
  Cormen 1990 and co-authors, *Introduction to Algorithms*, is the standard reference.
- 中文要點：無最快結構，只有同工作負載匹配的結構。
- English point: there is no fastest structure, only a structure matched to the workload.
- 設計問題永遠係：邊個操作最頻繁？
  The design question is always: which operation is the most frequent?

### 模型 3：分治與遞迴 Divide, conquer, recur

- 把大問題切成同構小問題，遞迴求解再合併。
  Cut a large problem into smaller problems of the same form, solve them recursively,
  and then combine the results.
- 合併排序、快速排序、二分搜尋、FFT 都係分治。
  Merge sort, quicksort, binary search, and the FFT are all divide and conquer.
- 遞迴式 $T(n)$ 量化成本，主定理直接給出增長率。
  The recurrence $T(n)$ quantifies the cost, and the master theorem gives the growth
  rate directly.
- 正確性靠歸納法：基底成立、歸納步保持。
  Correctness rests on induction: the base case holds, and the inductive step preserves
  it.
- 中文要點：分治的威力來自每層總工作量受控。
- English point: the power of divide and conquer comes from the total work at each level being kept under control.
- 失敗模式：子問題重疊卻重複計算，應改用動態規劃。
  Failure mode: the subproblems overlap yet are recomputed repeatedly; switch to dynamic
  programming instead.

### 模型 4：封裝與抽象 Encapsulation and abstraction

- OOP 把數據同操作數據的方法綁成物件，隱藏內部表示。
  OOP binds data together with the methods that operate on that data into objects,
  hiding the internal representation.
- 封裝（encapsulation）令你改內部實現而不破壞外部使用者。
  Encapsulation lets you change the internal implementation without breaking external
  users.
- 抽象（abstraction）只暴露介面：做咩，而非點做。
  Abstraction exposes only the interface: what it does, not how it does it.
- Liskov 1994 的抽象數據類型理論係現代 OOP 的理論根基。
  Liskov 1994's theory of abstract data types is the theoretical foundation of modern
  OOP.
- 中文要點：介面係承諾，實現係私事。
- English point: the interface is the promise; the implementation is a private matter.
- 建模例子：Solver 物件暴露 solve()，隱藏迭代細節。
  Modelling example: a Solver object exposes solve() and hides the iteration details.

### 模型 5：多型與可替換性 Polymorphism and substitutability

- 多型（polymorphism）：同一介面，多種實現，運行時選擇。
  Polymorphism: one interface, many implementations, chosen at run time.
- 繼承（inheritance）共享行為；組合（composition）組裝行為。
  Inheritance shares behaviour; composition assembles behaviour.
- Liskov 1994 替換原則：子類必須能代替父類而不破壞正確性。
  The Liskov 1994 substitution principle: a subclass must be able to replace its
  superclass without breaking correctness.
- Gamma 1994《Design Patterns》把常見物件結構命名成模式。
  Gamma 1994, *Design Patterns*, named common object structures as patterns.
- 中文要點：優先組合，繼承只用於真「係一種」關係。
- English point: prefer composition, and use inheritance only for a genuine "is a" relationship.
- 失敗模式：深繼承樹改一處崩全樹。
  Failure mode: in a deep inheritance tree, changing one place breaks the whole tree.

---

## 形式模型 Formal Models

Big-O 定義 Big-O definition：

$$f(n) = O(g(n)) \iff \exists c>0,\, n_0:\ f(n) \le c\,g(n)\ \forall n \ge n_0$$

即增長率被 $g$ 的常數倍封頂。$\Theta$ 係上下界同時成立。

That is, the growth rate is capped by a constant multiple of $g$. $\Theta$ means the
upper and lower bounds hold at the same time.

主定理 Master theorem（分治遞迴 $T(n)=aT(n/b)+O(n^d)$）：

$$T(n) = \begin{cases} O(n^d) & d > \log_b a \\ O(n^d \log n) & d = \log_b a \\ O(n^{\log_b a}) & d < \log_b a \end{cases}$$

合併排序 $a=2,b=2,d=1$，屬第二種，得 $O(n \log n)$。

Merge sort has $a=2,b=2,d=1$, which is the second case, giving $O(n \log n)$.

雜湊表負載因子 Hash load factor：

$$\alpha = \frac{n}{m}$$

$n$ 元素、$m$ 桶；$\alpha$ 接近 1 時碰撞劇增，要擴容 rehash。
平均查詢成本約 $O(1+\alpha)$，控制 $\alpha$ 即控制速度。

Here $n$ is the number of elements and $m$ the number of buckets; as $\alpha$ approaches
1, collisions surge and the table must be enlarged and rehashed. The average lookup cost
is about $O(1+\alpha)$, so controlling $\alpha$ is controlling speed.

Dijkstra 鬆弛操作 Relaxation step（Dijkstra 1959）：

$$d[v] \leftarrow \min\big(d[v],\ d[u] + w(u,v)\big)$$

反覆取未定節點中 $d$ 最小者定案，非負邊權下保證最優。

Repeatedly take the unsettled node with the smallest $d$ and finalise it; with non-
negative edge weights this guarantees optimality.

動態規劃遞迴 Dynamic programming recurrence（背包問題）：

$$F(i,c) = \max\big(F(i-1,c),\ F(i-1,c-w_i) + v_i\big)$$

子問題重疊時存表，避免指數重算，時間換空間。

When subproblems overlap, store the results in a table to avoid exponential
recomputation, trading space for time.

攤銷分析 Amortised cost（動態陣列擴容）：

$$\hat{c} = \frac{1}{n}\sum_{i=1}^{n} c_i = O(1)$$

偶爾 $O(n)$ 複製攤到每次插入，平均仍係常數。

The occasional $O(n)$ copy is spread over every insertion, so the average is still
constant.

---

## 根本分歧 Fundamental Tensions

### 分歧 1：時間 vs 空間 Time versus space

- 存表加速（memoisation）用記憶體換時間。
  Storing results to speed things up (memoisation) trades memory for time.
- 支持存表：記憶體平，CPU 時間貴，互動應用要低延遲。
  In favour of storing: memory is cheap, CPU time is expensive, and interactive
  applications need low latency.
- 支持省空間：大數據、嵌入式、GPU 顯存都受限。
  In favour of saving space: big data, embedded systems, and GPU memory are all
  constrained.
- 判準：先量度瓶頸，唔好憑感覺取捨。
  Criterion: measure the bottleneck first; do not trade off by feel.
- 中文要點：時間空間係可互換的預算，匯率由硬件決定。
- English point: time and space are exchangeable budgets, and the exchange rate is set by the hardware.
- 例：預計算距離矩陣 $O(n^2)$ 空間換 $O(1)$ 查詢。
  Example: precomputing a distance matrix spends $O(n^2)$ space to buy $O(1)$ queries.

### 分歧 2：繼承 vs 組合 Inheritance versus composition

- 繼承共享代碼但耦合強，父類改動波及所有子類。
  Inheritance shares code but couples strongly: a change to the superclass reaches every
  subclass.
- 組合把行為拆成零件組裝，靈活但樣板代碼多。
  Composition splits behaviour into parts and assembles them; it is flexible but
  involves more boilerplate code.
- Gamma 1994 多數模式本質係用組合模擬繼承的彈性。
  Most Gamma 1994 patterns are essentially ways of using composition to simulate the
  flexibility of inheritance.
- 支持繼承：真分類階層，如 Shape 下的 Circle、Square。
  In favour of inheritance: a genuine classification hierarchy, such as Circle and
  Square under Shape.
- 支持組合：行為多維變化，如模型配不同求解器同輸出器。
  In favour of composition: behaviour that varies along several dimensions, such as a
  model paired with different solvers and output writers.
- 中文要點：問「係一種」定「有一個」，答案決定手法。
- English point: ask whether it is "is a" or "has a"; the answer decides the technique.

### 分歧 3：正確性證明 vs 經驗測試 Proof versus testing

- 證明保證所有輸入正確，但成本高、只證規格內的事。
  A proof guarantees correctness for all inputs, but it is costly and proves only what
  is inside the specification.
- 測試快而具體，但只能證「呢啲輸入無錯」。
  Testing is fast and concrete, but it can only show that these particular inputs have
  no error.
- Turing 1936 證明停機問題不可判定，自動驗證有根本上限。
  Turing 1936 proved the halting problem undecidable, so automated verification has a
  fundamental limit.
- Hoare 1969 的邏輯框架令程式正確性可形式推理。
  Hoare 1969's logical framework made program correctness amenable to formal reasoning.
- 實務折衷：核心演算法證明加性質測試，外圍代碼單元測試。
  The practical compromise: proof plus property testing for core algorithms, and unit
  tests for the surrounding code.
- 中文要點：測試搵 bug，證明排除一整類 bug。
- English point: tests find bugs, while proofs exclude a whole class of bugs.

---

## 深度理解 10 問 Ten Deep-Understanding Questions

1. 為何 $O(n \log n)$ 係比較排序的下界？邊啲排序能突破、代價係咩？
   Why is $O(n \log n)$ the lower bound for comparison sorting? Which sorts can break
   through it, and at what cost?
2. 雜湊表平均 $O(1)$ 但最壞 $O(n)$，攻擊者如何利用？如何防禦？
   A hash table is $O(1)$ on average but $O(n)$ in the worst case; how can an attacker
   exploit this, and how do you defend against it?
3. 快速排序為何實務快過合併排序，儘管最壞情況更差？
   Why is quicksort faster than merge sort in practice, even though its worst case is
   worse?
4. Dijkstra 1959 演算法為何喺負邊權下失效？Bellman-Ford 如何補救？
   Why does Dijkstra 1959's algorithm fail with negative edge weights? How does Bellman-
   Ford remedy this?
5. 動態規劃同貪心演算法的分界係咩？邊種問題結構支持貪心？
   Where is the boundary between dynamic programming and greedy algorithms? What problem
   structure supports a greedy approach?
6. 封裝點樣降低大型建模程式的修改成本？舉一個介面不變的例子。
   How does encapsulation reduce the cost of modifying a large modelling program? Give
   an example where the interface stays unchanged.
7. Liskov 替換原則被違反時會出現邊種隱蔽 bug？
   What kind of hidden bug appears when the Liskov substitution principle is violated?
8. 遞迴深度過大會點？尾遞迴同顯式棧如何解決？
   What happens when recursion depth becomes too large? How do tail recursion and an
   explicit stack solve this?
9. 圖的鄰接矩陣 vs 鄰接表，邊種密度下邊種勝出？
   For a graph's adjacency matrix versus adjacency list, at what density does each one
   win?
10. 如何為一個數據管線設計物件模型，令求解器可插拔替換？
   How would you design an object model for a data pipeline so that the solver can be
   plugged in and replaced?

---

## Deep Dive 1：複雜度與排序 Complexity and Sorting

排序演算法對照 Sorting comparison：

| Algorithm 演算法 | Average 平均 | Worst 最壞 | Space 空間 | Stable 穩定 |
|---|---|---|---|---|
| Bubble 冒泡 | $O(n^2)$ | $O(n^2)$ | $O(1)$ | 是 |
| Merge 合併 | $O(n \log n)$ | $O(n \log n)$ | $O(n)$ | 是 |
| Quick 快速 | $O(n \log n)$ | $O(n^2)$ | $O(\log n)$ | 否 |
| Heap 堆 | $O(n \log n)$ | $O(n \log n)$ | $O(1)$ | 否 |
| Counting 計數 | $O(n+k)$ | $O(n+k)$ | $O(k)$ | 是 |

- Hoare 1962 發明快速排序：選樞軸、分割、遞迴兩邊。
  Hoare 1962 invented quicksort: choose a pivot, partition, and recurse on both sides.
- 比較排序下界 $\Omega(n \log n)$ 來自決策樹葉節點計數 $n!$。
  The comparison-sorting lower bound $\Omega(n \log n)$ comes from counting the $n!$
  leaves of the decision tree.
- 計數排序突破下界，因為它唔靠比較，靠鍵值範圍 $k$。
  Counting sort breaks through the lower bound because it does not rely on comparisons;
  it relies on the key range $k$.
- 穩定性重要場景：先按次鍵排序、再按主鍵排序的多鍵排序。
  A scenario where stability matters: multi-key sorting, sorting first by the secondary
  key and then by the primary key.
- 實務：標準庫多用 introsort 或 Timsort 混合策略。
  In practice, standard libraries mostly use hybrid strategies such as introsort or
  Timsort.

```mermaid
graph TD
    A[Input array 輸入陣列] --> B{Size small 細?}
    B -->|Yes 是| C[Insertion sort 插入排序]
    B -->|No 否| D[Pick pivot 選樞軸]
    D --> E[Partition 分割]
    E --> F[Recurse left 遞迴左]
    E --> G[Recurse right 遞迴右]
    F --> H[Sorted 已排序]
    G --> H
    C --> H
```

---

## Deep Dive 2：數據結構 Data Structures in Practice

核心結構 Core structures：

- 陣列 array：連續記憶體，快取友好，隨機存取 $O(1)$。
  Array: contiguous memory, cache-friendly, with $O(1)$ random access.
- 鏈表 linked list：插入刪除 $O(1)$（已知位置），存取 $O(n)$。
  Linked list: $O(1)$ insertion and deletion (when the position is known), and $O(n)$
  access.
- 棧 stack／佇列 queue：LIFO／FIFO，遍歷與排程的基本件。
  Stack / queue: LIFO / FIFO, the basic components for traversal and scheduling.
- 雜湊表 hash table：鍵值映射，平均 $O(1)$，無序。
  Hash table: key-value mapping, average $O(1)$, unordered.
- 平衡樹 balanced tree：$O(\log n)$ 全操作，有序，支援範圍查詢。
  Balanced tree: $O(\log n)$ for all operations, ordered, and supports range queries.
- 堆 heap：取極值 $O(1)$，插入刪除 $O(\log n)$，優先佇列實現。
  Heap: $O(1)$ to obtain the extreme value, $O(\log n)$ insertion and deletion; the
  implementation of a priority queue.
- 圖 graph：鄰接表省空間，鄰接矩陣查邊 $O(1)$。
  Graph: an adjacency list saves space, while an adjacency matrix checks for an edge in
  $O(1)$.

選型流程 Selection flow：

```mermaid
graph TD
    A[Workload 工作負載] --> B{Need order 需要順序?}
    B -->|Yes 是| C[Balanced tree 平衡樹]
    B -->|No 否| D{Key lookup 鍵查詢為主?}
    D -->|Yes 是| E[Hash table 雜湊表]
    D -->|No 否| F{Priority order 優先次序?}
    F -->|Yes 是| G[Heap 堆]
    F -->|No 否| H[Array or list 陣列或鏈表]
```

- 建模例子：時間序列用陣列，參數字典用雜湊表，
  事件排程用堆，網絡模型用圖。

Modelling example: use an array for a time series, a hash table for a parameter
dictionary, a heap for event scheduling, and a graph for a network model.
- 量度先行：用 profiler 確認熱點，唔好估。
  Measure first: use a profiler to confirm where the hot spots are; do not guess.

---

## Deep Dive 3：圖演算法 Graph Algorithms

- BFS 廣度優先：佇列實現，無權圖最短路徑，$O(V+E)$。
  BFS, breadth-first search: implemented with a queue; shortest paths in an unweighted
  graph, $O(V+E)$.
- DFS 深度優先：棧或遞迴，拓撲排序、連通分量。
  DFS, depth-first search: a stack or recursion; topological sorting and connected
  components.
- Dijkstra 1959：非負權最短路，堆優化 $O((V+E)\log V)$。
  Dijkstra 1959: shortest paths with non-negative weights; with a heap, $O((V+E)\log
  V)$.
- Bellman-Ford：容忍負邊，偵測負環，$O(VE)$。
  Bellman-Ford: tolerates negative edges, detects negative cycles, $O(VE)$.
- Kruskal／Prim：最小生成樹，貪心加並查集或堆。
  Kruskal / Prim: minimum spanning trees, using greedy choice together with union-find
  or a heap.
- 並查集 union-find：近乎 $O(1)$ 攤銷，路徑壓縮加按秩合併。
  Union-find: nearly $O(1)$ amortised, using path compression together with union by
  rank.
- 應用：交通網絡、電網、分子結構、依賴解析都係圖問題。
  Applications: transport networks, power grids, molecular structures, and dependency
  resolution are all graph problems.

```mermaid
graph LR
    A[Source 起點] -->|2| B[Node B 節點]
    A -->|5| C[Node C 節點]
    B -->|1| C
    B -->|4| D[Target 終點]
    C -->|1| D
```

上圖最短路 A→B→C→D 總成本 4，直達邊反而更貴。
鬆弛操作逐步收緊距離估計，直至定案。

In the graph above, the shortest path A to B to C to D has total cost 4, and the direct
edge is actually more expensive. The relaxation operation progressively tightens the
distance estimates until they are finalised.

```mermaid
graph TD
    A[Init distances 初始化距離] --> B[Pick min unsettled 取最小未定]
    B --> C[Relax neighbours 鬆弛鄰居]
    C --> D{All settled 全部定案?}
    D -->|No 否| B
    D -->|Yes 是| E[Shortest paths 最短路徑]
```

---

## Deep Dive 4：OOP 設計與 SOLID Object-Oriented Design

SOLID 原則 SOLID principles：

- S 單一責任：一個類只因一個理由而改。
  S, single responsibility: a class should change for only one reason.
- O 開閉原則：對擴展開放，對修改封閉。
  O, open-closed principle: open for extension, closed for modification.
- L 里氏替換：子類可代替父類（Liskov 1994）。
  L, Liskov substitution: a subclass can replace its superclass (Liskov 1994).
- I 介面隔離：細介面好過大而全的介面。
  I, interface segregation: small interfaces are better than one large, all-encompassing
  interface.
- D 依賴倒置：依賴抽象，唔依賴具體實現。
  D, dependency inversion: depend on abstractions, not on concrete implementations.

建模系統例子 Modelling system example：

- Model 抽象類定義 predict()，子類有 LinearModel、TreeModel。
  The abstract class Model defines predict(), and its subclasses include LinearModel and
  TreeModel.
- Solver 介面定義 solve()，實現可換梯度下降或牛頓法。
  The Solver interface defines solve(), and its implementation can be swapped between
  gradient descent and Newton's method.
- DataSource 介面隔離檔案、數據庫、串流三種來源。
  The DataSource interface isolates three kinds of source: files, databases, and
  streams.
- 組合方式：Pipeline 物件持有 DataSource、Model、Solver 各一。
  Composition: a Pipeline object holds one DataSource, one Model, and one Solver.
- 換求解器只換零件，唔使改 Pipeline 代碼，係開閉原則示範。
  Changing the solver means changing only that part, with no need to modify the Pipeline
  code; this demonstrates the open-closed principle.
- Gamma 1994 的 Strategy 模式正係此結構的命名。
  Gamma 1994's Strategy pattern is exactly the name for this structure.

```mermaid
classDiagram
    class Pipeline {
        +run()
    }
    class DataSource {
        +load()
    }
    class Model {
        +predict()
    }
    class Solver {
        +solve()
    }
    Pipeline --> DataSource
    Pipeline --> Model
    Pipeline --> Solver
    Model <|-- LinearModel
    Model <|-- TreeModel
```

---

## Deep Dive 5：動態規劃與貪心 Dynamic Programming and Greedy

- 動態規劃條件：最優子結構加子問題重疊。
  The conditions for dynamic programming: optimal substructure together with overlapping
  subproblems.
- 步驟：定義狀態、寫遞迴、定基底、選填表順序、重建答案。
  Steps: define the state, write the recurrence, set the base cases, choose the order in
  which to fill the table, and reconstruct the answer.
- 經典題：背包、編輯距離、最長公共子序列、矩陣鏈乘。
  Classic problems: knapsack, edit distance, longest common subsequence, and matrix-
  chain multiplication.
- 貪心條件：局部最優選擇能組成全局最優，需證明交換論證。
  The condition for greedy: a locally optimal choice must be able to form part of a
  globally optimal solution, and this needs a proof by an exchange argument.
- 經典貪心：活動選擇、Huffman 編碼、最小生成樹。
  Classic greedy problems: activity selection, Huffman coding, and minimum spanning
  trees.
- 反例警惕：硬幣找零貪心喺某些面額組合下失效。
  A warning counterexample: greedy coin change fails for certain combinations of
  denominations.
- 記憶化遞迴 top-down 易寫，填表 bottom-up 省棧空間。
  Memoised recursion, top-down, is easy to write; filling a table, bottom-up, saves
  stack space.

```mermaid
graph TD
    A[Problem 問題] --> B{Optimal substructure 最優子結構?}
    B -->|No 否| C[Other methods 其他方法]
    B -->|Yes 是| D{Greedy choice safe 貪心安全?}
    D -->|Yes 是| E[Greedy 貪心]
    D -->|No 否| F{Overlapping subproblems 子問題重疊?}
    F -->|Yes 是| G[Dynamic programming 動態規劃]
    F -->|No 否| H[Divide and conquer 分治]
```

狀態轉移示例 State transition（編輯距離）：

$$D(i,j) = \min\begin{cases} D(i-1,j)+1 \\ D(i,j-1)+1 \\ D(i-1,j-1)+\mathbb{1}[a_i \ne b_j] \end{cases}$$

刪除、插入、替換三選一，填滿 $O(mn)$ 表格即得最小編輯距離。

Choose one of deletion, insertion, and substitution; filling the whole $O(mn)$ table
gives the minimum edit distance.

---

## 詳解 1：排序下界 Sorting Lower Bound

- 比較排序的每次比較得一個 bit，決策樹深度至少 $\log_2(n!)$。
  Each comparison in comparison sorting yields one bit, so the decision tree has depth
  at least $\log_2(n!)$.
- Stirling 近似給 $\log_2(n!) = \Theta(n \log n)$。
  Stirling's approximation gives $\log_2(n!) = \Theta(n \log n)$.
- 故任何比較排序最壞情況 $\Omega(n \log n)$，合併排序達界最優。
  Hence every comparison sort is $\Omega(n \log n)$ in the worst case, and merge sort,
  which meets the bound, is optimal.
- 突破方法：唔靠比較，如計數排序利用鍵值範圍。
  The way to break through is not to rely on comparisons, as counting sort does by
  exploiting the key range.
- 代價：額外空間同鍵值必須係有界整數。
  The cost is extra space, and the keys must be bounded integers.
- 中文要點：下界證明告訴你邊度唔使再努力。
- English point: a lower-bound proof tells you where there is no need to keep trying.

## 詳解 2：雜湊攻擊 Hash Flooding

- 攻擊者構造大量同桶鍵，令查詢退化 $O(n)$，服務癱瘓。
  An attacker constructs many keys that fall into the same bucket, degrading lookup to
  $O(n)$ and paralysing the service.
- 防禦一：隨機化雜湊種子，攻擊者無法預知桶位置。
  Defence one: randomise the hash seed, so the attacker cannot predict bucket positions.
- 防禦二：桶內改用平衡樹，最壞 $O(\log n)$。
  Defence two: use a balanced tree inside each bucket, giving a worst case of $O(\log
  n)$.
- 防禦三：監控負載因子同鏈長，異常即擴容換函數。
  Defence three: monitor the load factor and chain lengths, and on detecting an anomaly
  enlarge the table and change the function.
- 中文要點：平均情況分析要問「邊個控制輸入」。
- English point: in average-case analysis, ask "who controls the input?".
- 歷史教訓：多個語言標準庫曾因此被迫改預設雜湊。
  Historical lesson: the standard libraries of several languages were forced by this to
  change their default hashing.

## 詳解 3：快速排序實務優勢 Quicksort in Practice

- 原地分割，快取局部性好，常數因子細。
  It partitions in place, has good cache locality, and has a small constant factor.
- 合併排序要 $O(n)$ 額外空間，複製成本高。
  Merge sort needs $O(n)$ extra space, and its copying cost is high.
- 隨機樞軸令最壞情況概率極低，期望 $O(n \log n)$。
  A random pivot makes the worst case extremely improbable, with expected cost $O(n \log
  n)$.
- Introsort 監控遞迴深度，過深切換堆排序保底。
  Introsort monitors recursion depth and switches to heap sort as a safeguard when it
  becomes too deep.
- 細子陣列切插入排序，避開遞迴開銷。
  Small subarrays switch to insertion sort, avoiding recursion overhead.
- 中文要點：漸近分析之外，常數同快取決定實務勝負。
- English point: beyond asymptotic analysis, constants and cache decide who wins in practice.

## 詳解 4：Dijkstra 與負邊 Negative Edges

- Dijkstra 定案步驟假設：已取最小距離唔會再被改進。
  Dijkstra's finalisation step assumes that the smallest distance already taken will not
  be improved further.
- 負邊可令已定案節點經負邊變得更短，假設崩塌。
  A negative edge can make an already-finalised node shorter by way of that edge, and
  the assumption collapses.
- Bellman-Ford 反覆鬆弛全部邊 $V-1$ 輪，容忍負邊。
  Bellman-Ford repeatedly relaxes all edges for $V-1$ rounds and tolerates negative
  edges.
- 第 $V$ 輪仍可鬆弛即存在負環，最短路無定義。
  If relaxation is still possible in round $V$, a negative cycle exists and shortest
  paths are undefined.
- 邊權全非負時 Dijkstra 快得多，選型睇數據性質。
  When all edge weights are non-negative, Dijkstra is much faster; the choice depends on
  the nature of the data.
- 中文要點：演算法前提條件係合約一部分，唔係註腳。
- English point: an algorithm's preconditions are part of the contract, not a footnote.

## 詳解 5：貪心 vs 動態規劃 Greedy versus DP

- 貪心每步定案，唔回頭；動態規劃保留所有子問題答案。
  Greedy finalises each step and never looks back; dynamic programming keeps the answers
  to all subproblems.
- 貪心正確需要貪心選擇性質加最優子結構，須證明。
  Greedy correctness requires the greedy-choice property together with optimal
  substructure, and this must be proved.
- 活動選擇貪心成立：最早結束者永遠安全。
  Greedy activity selection holds: the activity that finishes earliest is always safe.
- 背包問題貪心失效：性價比最高未必組成最優組合。
  Greedy fails on the knapsack problem: the best value-for-weight item need not form
  part of the optimal combination.
- 判準：能寫交換論證先用貪心，否則用動態規劃。
  Criterion: use greedy only when you can write an exchange argument; otherwise use
  dynamic programming.
- 中文要點：貪心係證明題，唔係直覺題。
- English point: greedy is a matter of proof, not of intuition.

## 詳解 6：封裝的價值 Value of Encapsulation

- 例子：溫度模型內部由攝氏改開爾文，介面不變則使用者無感。
  Example: a temperature model changes internally from Celsius to kelvin, and if the
  interface is unchanged, users notice nothing.
- 封裝把改動影響範圍鎖喺類內部，降低回歸風險。
  Encapsulation confines the impact of a change inside the class, reducing regression
  risk.
- 前提：介面唔洩露內部表示，如唔好直接返回內部列表引用。
  The precondition is that the interface does not leak the internal representation, for
  example by returning a reference to an internal list directly.
- 防禦性複製或不可變物件可堵洩露。
  Defensive copying or immutable objects can block such leakage.
- 中文要點：封裝買的是未來改動的自由。
- English point: what encapsulation buys is freedom to make future changes.
- 測試亦受益：可替換假物件隔離測試。
  Testing also benefits: fake objects can be substituted to test in isolation.

## 詳解 7：里氏替換違反 LSP Violations

- 經典反例：Square 繼承 Rectangle，改寬同時改高。
  The classic counterexample: Square inherits from Rectangle, and changing its width
  also changes its height.
- 使用者按 Rectangle 契約預期改寬唔影響高，結果被破壞。
  A user who expects, under the Rectangle contract, that changing the width does not
  affect the height finds that expectation broken.
- 症狀：子類加強前置條件、削弱後置條件、拋新異常。
  Symptoms: the subclass strengthens preconditions, weakens postconditions, or throws
  new exceptions.
- 修法：改用組合，或抽共同抽象 Shape 而非互相繼承。
  The fix is to use composition instead, or to extract a common abstraction, Shape,
  rather than having one inherit from the other.
- 中文要點：數學上「係」唔等於行為上可替換。
- English point: being an "is a" mathematically is not the same as being substitutable behaviourally.

## 詳解 8：遞迴深度 Recursion Depth

- 每層遞迴佔棧幀，深度十萬級通常爆棧。
  Each level of recursion occupies a stack frame, and a depth on the order of a hundred
  thousand usually overflows the stack.
- 尾遞迴可被部分語言優化成循環，Python 唔做此優化。
  Tail recursion can be optimised into a loop by some languages; Python does not perform
  this optimisation.
- 通用修法：改顯式棧加循環，或改迭代填表。
  The general fix is to switch to an explicit stack with a loop, or to iterative table
  filling.
- 分治遞迴深度 $\log n$ 安全；鏈式遞迴深度 $n$ 危險。
  Divide-and-conquer recursion of depth $\log n$ is safe; chain-like recursion of depth
  $n$ is dangerous.
- 中文要點：先估深度，再決定遞迴定迭代。
- English point: estimate the depth first, and only then decide between recursion and iteration.

## 詳解 9：圖表示法 Graph Representation

- 鄰接矩陣空間 $O(V^2)$，查邊 $O(1)$，適合稠密圖。
  An adjacency matrix uses $O(V^2)$ space and checks for an edge in $O(1)$; it suits
  dense graphs.
- 鄰接表空間 $O(V+E)$，遍歷鄰居快，適合稀疏圖。
  An adjacency list uses $O(V+E)$ space and traverses neighbours quickly; it suits
  sparse graphs.
- 真實網絡多稀疏：社交圖邊數遠少於 $V^2$。
  Real networks are mostly sparse: in a social graph, the number of edges is far smaller
  than $V^2$.
- 矩陣另有優勢：可用線性代數同 GPU 加速。
  A matrix has a further advantage: it can use linear algebra and GPU acceleration.
- 中文要點：密度決定表示法，唔係習慣。
- English point: density decides the representation, not habit.
- 建模時先統計 $E/V$ 比值再選。
  When modelling, first compute the $E/V$ ratio and only then choose.

## 詳解 10：可插拔管線設計 Pluggable Pipeline

- 定義三介面：DataSource、Model、Solver，各只暴露必要方法。
  Define three interfaces, DataSource, Model, and Solver, each exposing only the
  necessary methods.
- Pipeline 以組合持有三者，構造時注入具體實現。
  Pipeline holds all three by composition, and the concrete implementations are injected
  at construction time.
- 測試時注入假數據源同假求解器，隔離驗證流程。
  In testing, inject a fake data source and a fake solver to verify the flow in
  isolation.
- 新增模型只需寫新子類，唔改 Pipeline，符合開閉原則。
  Adding a new model requires only writing a new subclass, with no change to Pipeline,
  in line with the open-closed principle.
- 配置檔決定組裝，實驗可重現、可比較。
  A configuration file decides the assembly, so experiments are reproducible and
  comparable.
- 中文要點：介面邊界劃喺變化點上。
- English point: draw interface boundaries along the points where change happens.
- 此即 Gamma 1994 Strategy 與依賴注入的結合。
  This is precisely the combination of Gamma 1994's Strategy pattern with dependency
  injection.

---

## 實作推演 Worked Practice：推導、數字與重構案例

### 主定理三例 Master theorem, three cases

主定理把分治遞迴 $T(n)=aT(n/b)+O(n^d)$ 的解分成三種情形：
若 $\log_b a > d$，葉子主導，解為 $\Theta(n^{\log_b a})$；
若相等，每層工作量相同，解為 $\Theta(n^d \log n)$；
若 $\log_b a < d$，根節點主導，解為 $\Theta(n^d)$。
三個經典例子各佔一格。合併排序 $a=2,b=2,d=1$，
$\log_2 2 = 1 = d$，屬第二格，得 $\Theta(n \log n)$，
直覺是每層合併總量為 $n$、共 $\log n$ 層。
二分搜尋 $a=1,b=2,d=0$，$\log_2 1 = 0 = d$，
得 $\Theta(\log n)$。Strassen 1969 的矩陣乘法
$a=7,b=2,d=2$，$\log_2 7 \approx 2.807 > 2$，
屬第一格，得 $\Theta(n^{2.807})$，首次打破樸素乘法的
$\Theta(n^3)$。注意主定理給的是漸近增長率，
常數因子在實務上可以完全翻盤：Strassen 的常數大、
數值穩定性較差，矩陣不夠大時樸素乘法反而更快。
這正是「漸近最優不等於實務最快」的標準教材案例，
也是為什麼高效能函式庫會按輸入規模切換演算法。

The master theorem divides the solution of the divide-and-conquer recurrence
$T(n)=aT(n/b)+O(n^d)$ into three cases: if $\log_b a > d$, the leaves dominate and the
solution is $\Theta(n^{\log_b a})$; if they are equal, every level does the same amount
of work and the solution is $\Theta(n^d \log n)$; if $\log_b a < d$, the root node
dominates and the solution is $\Theta(n^d)$. Three classic examples occupy one case
each. Merge sort has $a=2,b=2,d=1$, so $\log_2 2 = 1 = d$; it belongs to the second case
and gives $\Theta(n \log n)$, the intuition being that the merging at each level totals
$n$ and there are $\log n$ levels. Binary search has $a=1,b=2,d=0$, so $\log_2 1 = 0 =
d$, giving $\Theta(\log n)$. Strassen 1969's matrix multiplication has $a=7,b=2,d=2$, so
$\log_2 7 \approx 2.807 > 2$; it belongs to the first case and gives
$\Theta(n^{2.807})$, breaking through the naive multiplication bound of $\Theta(n^3)$
for the first time. Note that the master theorem gives an asymptotic growth rate, and
constant factors can completely reverse the outcome in practice: Strassen's constants
are large and its numerical stability is poorer, so when the matrix is not large enough,
naive multiplication is actually faster. This is precisely the standard textbook case of
"asymptotically optimal does not mean fastest in practice", and it is also why high-
performance libraries switch algorithms according to the input size.

### 攤銷分析：動態陣列的完整推導 Amortised analysis

動態陣列（dynamic array，如 Python 的 list、Java 的
ArrayList）尾端插入看似偶爾要 $O(n)$ 搬移，
但攤銷成本是 $O(1)$。推導如下：容量倍增策略下，
插入 $n$ 個元素觸發的搬移量依次為 $1,2,4,\dots$，
總和小于 $2n$，因為等比級數 $1+2+\cdots+n/2 < n$，
再加上 $n$ 次寫入本身，總工作量小于 $3n$，
平均每次插入 $O(1)$。勢函數法（potential method）
給出更乾淨的證明：定義勢 $\Phi = 2\cdot\text{size} - \text{capacity}$，
每次普通插入實際成本一、勢增加二，攤銷成本三；
觸發擴容的插入實際成本約 $n$，但勢由約 $n$ 跌回零，
攤銷成本仍為常數。Tarjan 1985 系統化了攤銷分析，
它與平均情況分析的分別在於：攤銷是對最壞操作序列
的保證，不依賴輸入分布假設，所以工程上更可靠。
反例同樣重要：若擴容策略改為每次只加固定格數，
搬移總量變成 $\Theta(n^2)$，攤銷即告崩潰——
倍增的「倍」字正是全部關鍵。

A dynamic array (such as Python's list or Java's ArrayList) seems occasionally to
require $O(n)$ moving on insertion at the end, but its amortised cost is $O(1)$. The
derivation is as follows: under a capacity-doubling strategy, inserting $n$ elements
triggers moves of $1,2,4,\dots$ in succession, whose sum is less than $2n$, because the
geometric series $1+2+\cdots+n/2 < n$; adding the $n$ writes themselves, the total work
is less than $3n$, so the average per insertion is $O(1)$. The potential method gives a
cleaner proof: define the potential $\Phi = 2\cdot\text{size} - \text{capacity}$; each
ordinary insertion has actual cost one and raises the potential by two, for an amortised
cost of three, while an insertion that triggers enlargement has actual cost about $n$
but the potential falls from about $n$ back to zero, so the amortised cost is still
constant. Tarjan 1985 systematised amortised analysis, and its difference from average-
case analysis is that amortised analysis is a guarantee over the worst sequence of
operations and does not depend on assumptions about the input distribution, which makes
it more reliable in engineering. The counterexample matters just as much: if the
enlargement strategy instead adds only a fixed number of slots each time, the total
moving becomes $\Theta(n^2)$ and the amortised bound collapses at once; the "doubling"
in doubling is the whole key.

$$1 + 2 + 4 + \cdots + \frac{n}{2} = n - 1 = O(n) \quad\Rightarrow\quad \text{amortised insert} = O(1)$$

### 雜湊負載因子的數字 Hash load factor in numbers

雜湊表平均 $O(1)$ 的前提是負載因子 $\alpha = n/m$
（元素數除以桶數）受控。線性探測（linear probing）下，
成功搜尋的期望探測次數約為 $\frac{1}{2}\left(1+\frac{1}{1-\alpha}\right)$，
失敗搜尋約為 $\frac{1}{2}\left(1+\frac{1}{(1-\alpha)^2}\right)$。
代入數字感受非線性：$\alpha=0.5$ 時成功約一點五次、
失敗約二點五次；$\alpha=0.7$ 時成功約二點二次、
失敗約六點一次；$\alpha=0.9$ 時成功五點五次、
失敗高達五十點五次。結論是雜湊表在 $\alpha$ 超過
零點七後性能懸崖式下跌，所以主流實現把擴容門檻
設在零點七五上下。對建模管線的含義很實際：
用字典做特徵查找或去重時，預先估計元素數並預留容量，
可以避免反覆擴容與探測退化。Knuth 1973 對雜湊的
分析至今仍是這組公式的來源。

The premise behind a hash table's average $O(1)$ behaviour is that the load factor
$\alpha = n/m$ (the number of elements divided by the number of buckets) is kept under
control. Under linear probing, the expected number of probes for a successful search is
about $\frac{1}{2}\left(1+\frac{1}{1-\alpha}\right)$, and for an unsuccessful search
about $\frac{1}{2}\left(1+\frac{1}{(1-\alpha)^2}\right)$. Substituting numbers gives a
feel for the nonlinearity: at $\alpha=0.5$, a successful search takes about one and a
half probes and an unsuccessful one about two and a half; at $\alpha=0.7$, about two
point two and about six point one respectively; at $\alpha=0.9$, five point five and as
many as fifty point five. The conclusion is that hash-table performance falls off a
cliff once $\alpha$ exceeds zero point seven, so mainstream implementations set the
enlargement threshold at around zero point seven five. The implication for a modelling
pipeline is very practical: when using a dictionary for feature lookup or deduplication,
estimating the number of elements in advance and reserving capacity can avoid repeated
enlargement and probing degradation. Knuth 1973's analysis of hashing remains the source
of this set of formulas to this day.

| 負載因子 $\alpha$ | 成功探測 Successful | 失敗探測 Unsuccessful | 解讀 Reading |
|---|---|---|---|
| 0.5 | 1.5 | 2.5 | 舒適區 |
| 0.7 | 2.2 | 6.1 | 接近擴容門檻 |
| 0.9 | 5.5 | 50.5 | 性能懸崖 |

### 排序成本對照 Sorting costs at scale

把增長率換成具體數字，選擇才有感覺。比較
$n \log_2 n$ 與 $n^2$ 兩種操作量級：$n=10^3$ 時
分別約一萬與一百萬，差一百倍；$n=10^5$ 時約
一百七十萬與一百億，差近六千倍；$n=10^6$ 時約
二千萬與一萬億，差五萬倍。若每秒可做一億次基本操作，
$n=10^6$ 的二次排序要跑約三小時，而 $n \log n$
排序不到一秒。這組數字解釋了為什麼「先選對增長率、
再談常數優化」是鐵律：常數優化頂多贏幾倍，
增長率選錯輸幾個數量級。反過來，小 $n$ 時插入排序
的低常數與快取友善性反而勝出，所以 TimSort
（Peters 2002，為 Python 設計）會在小片段切換到
插入排序，並利用數據中已存在的有序片段。
混合策略而非單一演算法，是現代標準函式庫的常態。

Only when growth rates are turned into concrete numbers does the choice acquire any
feel. Compare the operation counts $n \log_2 n$ and $n^2$: at $n=10^3$ they are about
ten thousand and one million respectively, a factor of one hundred apart; at $n=10^5$,
about one point seven million and ten billion, nearly six thousand times apart; at
$n=10^6$, about twenty million and one trillion, fifty thousand times apart. If a
hundred million basic operations can be done per second, a quadratic sort at $n=10^6$
takes about three hours to run, while an $n \log n$ sort takes less than a second. These
numbers explain why "choose the right growth rate first, then talk about constant-factor
optimisation" is an iron rule: constant-factor optimisation wins at most a few times
over, whereas choosing the wrong growth rate loses by several orders of magnitude.
Conversely, at small $n$ insertion sort's low constants and cache friendliness win
instead, so TimSort (Peters 2002, designed for Python) switches to insertion sort on
small segments and exploits ordered segments already present in the data. A hybrid
strategy rather than a single algorithm is the norm in modern standard libraries.

### Dijkstra 正確性的不變量證明 Invariant proof sketch

Dijkstra 1959 演算法的正確性靠一個迴圈不變量：
每次從優先佇列取出距離最小的未定節點 $u$ 時，
其暫定距離即是最終最短距離。證明用反證法：
假設存在一條更短的路徑到 $u$，該路徑必有第一個
未定節點 $x$，其前段全由已定節點組成，
故 $x$ 的暫定距離不超過該路徑到 $x$ 的長度，
而邊權非負意味著這段長度不超過整條路徑，
即小於 $u$ 的暫定距離，與「$u$ 是佇列最小」矛盾。
這條證明同時暴露了負邊為何致命：邊權為負時，
「前段不超過整條」不再成立，不變量崩潰，
必須改用 Bellman-Ford 1958 的鬆弛迭代，
代價是 $O(VE)$ 而非 $O((V+E)\log V)$。
學證明方法的價值在於：不變量寫得出來，
邊界條件與失效模式就自動浮現。

The correctness of Dijkstra 1959's algorithm rests on a loop invariant: each time the
unsettled node $u$ with the smallest distance is taken from the priority queue, its
tentative distance is already its final shortest distance. The proof is by
contradiction: suppose a shorter path to $u$ existed; that path must have a first
unsettled node $x$, and the part before it consists entirely of settled nodes, so the
tentative distance of $x$ does not exceed the length of that path as far as $x$, and
non-negative edge weights mean that this length does not exceed the whole path, that is,
it is smaller than the tentative distance of $u$, contradicting "$u$ is the smallest in
the queue". This proof also exposes why negative edges are fatal: when edge weights are
negative, "the initial part does not exceed the whole" no longer holds, the invariant
collapses, and one must switch to the relaxation iteration of Bellman-Ford 1958, at a
cost of $O(VE)$ rather than $O((V+E)\log V)$. The value of learning the method of proof
is this: once the invariant can be written down, the boundary conditions and failure
modes surface automatically.

### 背包問題的動態規劃表 Knapsack DP table

動態規劃（dynamic programming）處理子問題重疊的情形。
零一背包小例：容量五，三件物品重量與價值分別為
甲（二、三）、乙（三、四）、丙（四、五）。
定義 $F(i,w)$ 為考慮前 $i$ 件、容量 $w$ 時的最大價值，
遞迴式是「不取」與「取」兩者取大：

Dynamic programming handles situations in which subproblems overlap. A small example of
the zero-one knapsack: capacity five, and three items whose weights and values are
respectively A (two, three), B (three, four), and C (four, five). Define $F(i,w)$ as the
maximum value when the first $i$ items are considered at capacity $w$; the recurrence
takes the larger of "not taking" and "taking" the item:

$$F(i,w) = \max\left(F(i-1,w),\ F(i-1,w-w_i) + v_i\right)$$

逐格填表：只考慮甲時，容量二以上價值為三；
加入乙後，容量五可取甲加乙得七；加入丙後，
取丙加甲需容量六超限，取丙單獨得五，
故最優仍是甲加乙的七。表格規模是物品數乘容量，
屬偽多項式（pseudo-polynomial）：對容量數值多項式、
對輸入位元長度指數。這提醒我們複雜度要問清楚
「對什麼而言多項式」。回溯表格即可重建選了哪些物品，
這是 DP 與純遞迴加記憶化的共同模式：先算最優值，
再沿決策痕跡還原方案。Bellman 1957 提出動態規劃
時正值冷戰，他自述選這個名字是為了避開當時
對「數學研究」的政治審查——術語史本身也是科學史。

Filling the table cell by cell: considering only A, the value is three at capacity two
and above; after adding B, at capacity five one can take A plus B for seven; after
adding C, taking C plus A needs capacity six, which exceeds the limit, and taking C
alone gives five, so the optimum remains the seven from A plus B. The size of the table
is the number of items times the capacity, which is pseudo-polynomial: polynomial in the
numerical value of the capacity, but exponential in the bit length of the input. This
reminds us that for complexity one must ask clearly "polynomial in what?". Tracing back
through the table reconstructs which items were chosen, and this is the common pattern
of dynamic programming and of pure recursion with memoisation alike: first compute the
optimal value, then follow the traces of the decisions to restore the solution. When
Bellman 1957 proposed dynamic programming it was the height of the Cold War, and he
recounted that he chose the name to avoid the political scrutiny of "mathematical
research" at the time; the history of terminology is itself part of the history of
science.

| 容量 Capacity | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| 只甲 A only | 0 | 0 | 3 | 3 | 3 | 3 |
| 甲乙 A,B | 0 | 0 | 3 | 4 | 4 | 7 |
| 甲乙丙 A,B,C | 0 | 0 | 3 | 4 | 5 | 7 |

### 重構案例：上帝類別到策略模式 Refactoring a god class

建模程式最常見的物件導向病灶是「上帝類別」
（god class）：一個 Model 類別同時負責讀數據、
清洗、訓練、評估、畫圖、寫報告，任何改動都要
理解全部。重構的第一步不是套模式，而是按
「改變的理由」切分：數據格式變、演算法變、
報告格式變是三個不同的改變軸，對應三個職責。
切分後用策略模式（strategy pattern）把可替換的
演算法封裝成介面：Solver 介面只有 solve 方法，
GradientDescent 與 NewtonMethod 各自實現，
管線只依賴介面。Gamma 1994《Design Patterns》
把這類結構命名後，團隊溝通成本大幅下降——
說「這裡用策略模式」勝過畫十分鐘圖。
判斷重構是否成功的標準很具體：新增一種求解器
是否只需新增一個類別、零修改既有程式？
這就是開放封閉原則（open-closed principle，
Meyer 1988）的可操作版本。反之，若每加一種
求解器都要改五處 if-else 分支，抽象就還沒到位。

The most common object-oriented pathology in modelling programs is the "god class": a
single Model class simultaneously responsible for reading data, cleaning, training,
evaluation, plotting, and writing reports, so that any change requires understanding
everything. The first step in refactoring is not to apply a pattern, but to split along
"reasons to change": the data format changing, the algorithm changing, and the report
format changing are three different axes of change, corresponding to three
responsibilities. After splitting, the strategy pattern encapsulates the replaceable
algorithm as an interface: the Solver interface has only the solve method,
GradientDescent and NewtonMethod each implement it, and the pipeline depends only on the
interface. After Gamma 1994, *Design Patterns*, gave such structures names, the cost of
team communication fell sharply: saying "use the strategy pattern here" beats drawing a
diagram for ten minutes. The criterion for whether a refactoring has succeeded is very
concrete: does adding a new kind of solver require only adding one class and zero
modification of existing code? This is the operable version of the open-closed principle
(Meyer 1988). Conversely, if adding each kind of solver requires changing five if-else
branches, the abstraction is not yet in place.

```mermaid
flowchart LR
    A[Pipeline 管線] --> B[Solver 介面]
    B --> C[GradientDescent]
    B --> D[NewtonMethod]
    B --> E[MonteCarlo]
    A --> F[DataLoader 介面]
    F --> G[CsvLoader]
    F --> H[ParquetLoader]
```

### 測試與複雜度的互動 Testing meets complexity

正確性證明與經驗測試不是二選一。性質測試
（property-based testing）把不變量寫成可執行檢查：
排序輸出必須是有序的、且是輸入的一個排列；
雜湊表插入後必須查得到、刪除後必須查不到。
隨機生成千百個輸入自動驗證性質，比手寫十個例子
更能抓邊界錯誤。複雜度也要測試：用倍增輸入規模
量測運行時間，擬合增長率，若實測斜率與理論不符，
通常是隱藏的二次行為（例如迴圈內做線性查找）
在作祟。這種「經驗複雜度分析」是建模工程師的
日常武器，因為真實管線的瓶頸往往不在你以為的地方。
Hoare 1969 的程式驗證綱領與今天的性質測試，
相隔半世紀仍在回答同一個問題：如何知道程式是對的。

Correctness proofs and empirical testing are not an either-or choice. Property-based
testing writes invariants as executable checks: sorted output must be in order and must
be a permutation of the input; after insertion into a hash table an item must be
findable, and after deletion it must not be findable. Randomly generating hundreds or
thousands of inputs to verify properties automatically catches boundary errors better
than ten hand-written examples. Complexity must be tested too: measure running time
while doubling the input size and fit the growth rate; if the measured slope does not
match the theory, hidden quadratic behaviour (for example, a linear search inside a
loop) is usually at work. This "empirical complexity analysis" is a daily weapon of the
modelling engineer, because the bottleneck of a real pipeline is often not where you
think it is. Hoare 1969's programme of program verification and today's property-based
testing, half a century apart, are still answering the same question: how do we know a
program is correct?

---


### 並查集與近常數攤銷 Union-find, near-constant amortised

並查集（union-find / disjoint set union）維護動態劃分，
支援合併兩個集合與查詢元素所屬集合。樸素實現
每次查詢沿父指標上溯，最壞 $O(n)$；加上按秩合併
（union by rank）與路徑壓縮（path compression）後，
攤銷成本降至反阿克曼函數 $\alpha(n)$ 量級，
對任何現實輸入都小於五，可視為常數。
Tarjan 1975 的分析是攤銷方法最著名的勝利之一。
實務場景包括 Kruskal 最小生成樹的環檢測、
圖的連通分量追蹤、以及建模管線中實體解析的
去重合併。教學要點是：兩個啟發式單獨用都只有
對數級，合起來才有近常數級，演算法設計的
化學反應往往發生在技巧的組合處，而非單一技巧。

Union-find (disjoint set union) maintains a dynamic partition, supporting merging two
sets and querying which set an element belongs to. A naive implementation follows parent
pointers upward on each query, for a worst case of $O(n)$; after adding union by rank
and path compression, the amortised cost falls to the order of the inverse Ackermann
function $\alpha(n)$, which is smaller than five for any realistic input and can be
regarded as constant. Tarjan 1975's analysis is one of the most famous victories of the
amortised method. Practical scenarios include cycle detection in Kruskal's minimum
spanning tree, tracking the connected components of a graph, and the deduplication
merges of entity resolution in a modelling pipeline. The teaching point is that the two
heuristics used separately each give only a logarithmic bound, and only together do they
give a near-constant bound; the chemical reaction in algorithm design often happens
where techniques are combined, not in any single technique.


## 深度總結 Deep Insights Summary

1. 複雜度先行：增長率決定可行性，常數決定實務勝負。
   Complexity first: the growth rate decides feasibility, and constants decide who wins in practice.
2. 結構即取捨：每種數據結構都係操作成本的重新分配。
   Structure is trade-off: every data structure is a redistribution of operation costs.
3. 介面即承諾：封裝同多型令系統可改、可換、可測。
   The interface is a promise: encapsulation and polymorphism make a system changeable, replaceable, and testable.
4. 證明與測試互補：一個排類別，一個捉實例。
   Proof and testing complement each other: one excludes a whole class, the other catches individual instances.
5. 建模程式的價值在可維護性：模型會換，管線要留。
   The value of a modelling program lies in maintainability: models will be replaced, but the pipeline must remain.

## 參考文獻 References

- Turing 1936, On Computable Numbers, Proceedings of the London Mathematical Society.
- Dijkstra 1959, A note on two problems in connexion with graphs, Numerische Mathematik.
- Hoare 1962, Quicksort, The Computer Journal.
- Knuth 1968, The Art of Computer Programming, Addison-Wesley.
- Hoare 1969, An axiomatic basis for computer programming, Communications of the ACM.
- Cormen 1990, Introduction to Algorithms, MIT Press, with Leiserson and Rivest.
- Liskov 1994, A behavioral notion of subtyping, ACM TOPLAS.
- Gamma 1994, Design Patterns, Addison-Wesley, with Helm, Johnson and Vlissides.

## 自學建議 Study Advice

- 必讀：Cormen 1990 精選章節；Gamma 1994 模式目錄。
  Essential reading: selected chapters of Cormen 1990, and the pattern catalogue of
  Gamma 1994.
- 練習：每星期手寫一個排序、一個圖演算法、一個 DP 題。
  Practice: every week, write by hand one sorting algorithm, one graph algorithm, and
  one dynamic-programming problem.
- 工具：Python 加 profiler，量度代替猜測。
  Tools: Python together with a profiler; measure instead of guessing.
- 產出：一個可插拔建模管線，附複雜度分析同單元測試。
  Output: a pluggable modelling pipeline, together with a complexity analysis and unit
  tests.
