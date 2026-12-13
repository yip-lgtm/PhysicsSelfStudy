# MSDM — Algorithms and OOP
# 數據驅動建模碩士 — 演算法與物件導向程式設計

> HKUST MSDM_5051 | intermediate, requires prior physics and calculus
> 香港科技大學 MSDM_5051 | 中級，需物理與微積分基礎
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
- Big-O 描述輸入規模 $n$ 增長時成本的增長率，忽略常數。
- Knuth 1968《The Art of Computer Programming》奠定演算法分析學科。
- $O(n \log n)$ 同 $O(n^2)$ 喺 $n=10^6$ 時差六個數量級。
- 中文要點：先估增長率，再談微優化。
- English point: estimate the growth rate before micro-optimising.
- 失敗模式：細數據測試全過，上線大數據即超時。

### 模型 2：數據結構決定操作成本 Data structures set operation costs

- 選結構即選邊啲操作平、邊啲貴：查、插、刪、遍歷。
- 陣列隨機存取 $O(1)$，中間插入 $O(n)$；鏈表相反。
- 雜湊表平均查詢 $O(1)$，有序樹查詢 $O(\log n)$ 但支援範圍查詢。
- Cormen 1990 等人《Introduction to Algorithms》係標準參考。
- 中文要點：無最快結構，只有同工作負載匹配的結構。
- English point: no structure is fastest; only matched to a workload.
- 設計問題永遠係：邊個操作最頻繁？

### 模型 3：分治與遞迴 Divide, conquer, recur

- 把大問題切成同構小問題，遞迴求解再合併。
- 合併排序、快速排序、二分搜尋、FFT 都係分治。
- 遞迴式 $T(n)$ 量化成本，主定理直接給出增長率。
- 正確性靠歸納法：基底成立、歸納步保持。
- 中文要點：分治的威力來自每層總工作量受控。
- English point: divide and conquer wins when each level stays cheap.
- 失敗模式：子問題重疊卻重複計算，應改用動態規劃。

### 模型 4：封裝與抽象 Encapsulation and abstraction

- OOP 把數據同操作數據的方法綁成物件，隱藏內部表示。
- 封裝（encapsulation）令你改內部實現而不破壞外部使用者。
- 抽象（abstraction）只暴露介面：做咩，而非點做。
- Liskov 1994 的抽象數據類型理論係現代 OOP 的理論根基。
- 中文要點：介面係承諾，實現係私事。
- English point: the interface is the promise; implementation is private.
- 建模例子：Solver 物件暴露 solve()，隱藏迭代細節。

### 模型 5：多型與可替換性 Polymorphism and substitutability

- 多型（polymorphism）：同一介面，多種實現，運行時選擇。
- 繼承（inheritance）共享行為；組合（composition）組裝行為。
- Liskov 1994 替換原則：子類必須能代替父類而不破壞正確性。
- Gamma 1994《Design Patterns》把常見物件結構命名成模式。
- 中文要點：優先組合，繼承只用於真「係一種」關係。
- English point: favour composition; inherit only for true is-a relations.
- 失敗模式：深繼承樹改一處崩全樹。

---

## 形式模型 Formal Models

Big-O 定義 Big-O definition：

$$f(n) = O(g(n)) \iff \exists c>0,\, n_0:\ f(n) \le c\,g(n)\ \forall n \ge n_0$$

即增長率被 $g$ 的常數倍封頂。$\Theta$ 係上下界同時成立。

主定理 Master theorem（分治遞迴 $T(n)=aT(n/b)+O(n^d)$）：

$$T(n) = \begin{cases} O(n^d) & d > \log_b a \\ O(n^d \log n) & d = \log_b a \\ O(n^{\log_b a}) & d < \log_b a \end{cases}$$

合併排序 $a=2,b=2,d=1$，屬第二種，得 $O(n \log n)$。

雜湊表負載因子 Hash load factor：

$$\alpha = \frac{n}{m}$$

$n$ 元素、$m$ 桶；$\alpha$ 接近 1 時碰撞劇增，要擴容 rehash。
平均查詢成本約 $O(1+\alpha)$，控制 $\alpha$ 即控制速度。

Dijkstra 鬆弛操作 Relaxation step（Dijkstra 1959）：

$$d[v] \leftarrow \min\big(d[v],\ d[u] + w(u,v)\big)$$

反覆取未定節點中 $d$ 最小者定案，非負邊權下保證最優。

動態規劃遞迴 Dynamic programming recurrence（背包問題）：

$$F(i,c) = \max\big(F(i-1,c),\ F(i-1,c-w_i) + v_i\big)$$

子問題重疊時存表，避免指數重算，時間換空間。

攤銷分析 Amortised cost（動態陣列擴容）：

$$\hat{c} = \frac{1}{n}\sum_{i=1}^{n} c_i = O(1)$$

偶爾 $O(n)$ 複製攤到每次插入，平均仍係常數。

---

## 根本分歧 Fundamental Tensions

### 分歧 1：時間 vs 空間 Time versus space

- 存表加速（memoisation）用記憶體換時間。
- 支持存表：記憶體平，CPU 時間貴，互動應用要低延遲。
- 支持省空間：大數據、嵌入式、GPU 顯存都受限。
- 判準：先量度瓶頸，唔好憑感覺取捨。
- 中文要點：時間空間係可互換的預算，匯率由硬件決定。
- English point: time and space are exchangeable budgets.
- 例：預計算距離矩陣 $O(n^2)$ 空間換 $O(1)$ 查詢。

### 分歧 2：繼承 vs 組合 Inheritance versus composition

- 繼承共享代碼但耦合強，父類改動波及所有子類。
- 組合把行為拆成零件組裝，靈活但樣板代碼多。
- Gamma 1994 多數模式本質係用組合模擬繼承的彈性。
- 支持繼承：真分類階層，如 Shape 下的 Circle、Square。
- 支持組合：行為多維變化，如模型配不同求解器同輸出器。
- 中文要點：問「係一種」定「有一個」，答案決定手法。
- English point: is-a suggests inheritance; has-a suggests composition.

### 分歧 3：正確性證明 vs 經驗測試 Proof versus testing

- 證明保證所有輸入正確，但成本高、只證規格內的事。
- 測試快而具體，但只能證「呢啲輸入無錯」。
- Turing 1936 證明停機問題不可判定，自動驗證有根本上限。
- Hoare 1969 的邏輯框架令程式正確性可形式推理。
- 實務折衷：核心演算法證明加性質測試，外圍代碼單元測試。
- 中文要點：測試搵 bug，證明排除一整類 bug。
- English point: tests find bugs; proofs exclude whole classes of them.

---

## 深度理解 10 問 Ten Deep-Understanding Questions

1. 為何 $O(n \log n)$ 係比較排序的下界？邊啲排序能突破、代價係咩？
2. 雜湊表平均 $O(1)$ 但最壞 $O(n)$，攻擊者如何利用？如何防禦？
3. 快速排序為何實務快過合併排序，儘管最壞情況更差？
4. Dijkstra 1959 演算法為何喺負邊權下失效？Bellman-Ford 如何補救？
5. 動態規劃同貪心演算法的分界係咩？邊種問題結構支持貪心？
6. 封裝點樣降低大型建模程式的修改成本？舉一個介面不變的例子。
7. Liskov 替換原則被違反時會出現邊種隱蔽 bug？
8. 遞迴深度過大會點？尾遞迴同顯式棧如何解決？
9. 圖的鄰接矩陣 vs 鄰接表，邊種密度下邊種勝出？
10. 如何為一個數據管線設計物件模型，令求解器可插拔替換？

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
- 比較排序下界 $\Omega(n \log n)$ 來自決策樹葉節點計數 $n!$。
- 計數排序突破下界，因為它唔靠比較，靠鍵值範圍 $k$。
- 穩定性重要場景：先按次鍵排序、再按主鍵排序的多鍵排序。
- 實務：標準庫多用 introsort 或 Timsort 混合策略。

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
- 鏈表 linked list：插入刪除 $O(1)$（已知位置），存取 $O(n)$。
- 棧 stack／佇列 queue：LIFO／FIFO，遍歷與排程的基本件。
- 雜湊表 hash table：鍵值映射，平均 $O(1)$，無序。
- 平衡樹 balanced tree：$O(\log n)$ 全操作，有序，支援範圍查詢。
- 堆 heap：取極值 $O(1)$，插入刪除 $O(\log n)$，優先佇列實現。
- 圖 graph：鄰接表省空間，鄰接矩陣查邊 $O(1)$。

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
- 量度先行：用 profiler 確認熱點，唔好估。

---

## Deep Dive 3：圖演算法 Graph Algorithms

- BFS 廣度優先：佇列實現，無權圖最短路徑，$O(V+E)$。
- DFS 深度優先：棧或遞迴，拓撲排序、連通分量。
- Dijkstra 1959：非負權最短路，堆優化 $O((V+E)\log V)$。
- Bellman-Ford：容忍負邊，偵測負環，$O(VE)$。
- Kruskal／Prim：最小生成樹，貪心加並查集或堆。
- 並查集 union-find：近乎 $O(1)$ 攤銷，路徑壓縮加按秩合併。
- 應用：交通網絡、電網、分子結構、依賴解析都係圖問題。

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
- O 開閉原則：對擴展開放，對修改封閉。
- L 里氏替換：子類可代替父類（Liskov 1994）。
- I 介面隔離：細介面好過大而全的介面。
- D 依賴倒置：依賴抽象，唔依賴具體實現。

建模系統例子 Modelling system example：

- Model 抽象類定義 predict()，子類有 LinearModel、TreeModel。
- Solver 介面定義 solve()，實現可換梯度下降或牛頓法。
- DataSource 介面隔離檔案、數據庫、串流三種來源。
- 組合方式：Pipeline 物件持有 DataSource、Model、Solver 各一。
- 換求解器只換零件，唔使改 Pipeline 代碼，係開閉原則示範。
- Gamma 1994 的 Strategy 模式正係此結構的命名。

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
- 步驟：定義狀態、寫遞迴、定基底、選填表順序、重建答案。
- 經典題：背包、編輯距離、最長公共子序列、矩陣鏈乘。
- 貪心條件：局部最優選擇能組成全局最優，需證明交換論證。
- 經典貪心：活動選擇、Huffman 編碼、最小生成樹。
- 反例警惕：硬幣找零貪心喺某些面額組合下失效。
- 記憶化遞迴 top-down 易寫，填表 bottom-up 省棧空間。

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

---

## 詳解 1：排序下界 Sorting Lower Bound

- 比較排序的每次比較得一個 bit，決策樹深度至少 $\log_2(n!)$。
- Stirling 近似給 $\log_2(n!) = \Theta(n \log n)$。
- 故任何比較排序最壞情況 $\Omega(n \log n)$，合併排序達界最優。
- 突破方法：唔靠比較，如計數排序利用鍵值範圍。
- 代價：額外空間同鍵值必須係有界整數。
- 中文要點：下界證明告訴你邊度唔使再努力。
- English point: a lower bound tells you where to stop optimising.

## 詳解 2：雜湊攻擊 Hash Flooding

- 攻擊者構造大量同桶鍵，令查詢退化 $O(n)$，服務癱瘓。
- 防禦一：隨機化雜湊種子，攻擊者無法預知桶位置。
- 防禦二：桶內改用平衡樹，最壞 $O(\log n)$。
- 防禦三：監控負載因子同鏈長，異常即擴容換函數。
- 中文要點：平均情況分析要問「邊個控制輸入」。
- English point: average-case claims must ask who controls the input.
- 歷史教訓：多個語言標準庫曾因此被迫改預設雜湊。

## 詳解 3：快速排序實務優勢 Quicksort in Practice

- 原地分割，快取局部性好，常數因子細。
- 合併排序要 $O(n)$ 額外空間，複製成本高。
- 隨機樞軸令最壞情況概率極低，期望 $O(n \log n)$。
- Introsort 監控遞迴深度，過深切換堆排序保底。
- 細子陣列切插入排序，避開遞迴開銷。
- 中文要點：漸近分析之外，常數同快取決定實務勝負。
- English point: constants and cache decide real-world winners.

## 詳解 4：Dijkstra 與負邊 Negative Edges

- Dijkstra 定案步驟假設：已取最小距離唔會再被改進。
- 負邊可令已定案節點經負邊變得更短，假設崩塌。
- Bellman-Ford 反覆鬆弛全部邊 $V-1$ 輪，容忍負邊。
- 第 $V$ 輪仍可鬆弛即存在負環，最短路無定義。
- 邊權全非負時 Dijkstra 快得多，選型睇數據性質。
- 中文要點：演算法前提條件係合約一部分，唔係註腳。
- English point: preconditions are part of the contract, not footnotes.

## 詳解 5：貪心 vs 動態規劃 Greedy versus DP

- 貪心每步定案，唔回頭；動態規劃保留所有子問題答案。
- 貪心正確需要貪心選擇性質加最優子結構，須證明。
- 活動選擇貪心成立：最早結束者永遠安全。
- 背包問題貪心失效：性價比最高未必組成最優組合。
- 判準：能寫交換論證先用貪心，否則用動態規劃。
- 中文要點：貪心係證明題，唔係直覺題。
- English point: greedy is a proof obligation, not an intuition.

## 詳解 6：封裝的價值 Value of Encapsulation

- 例子：溫度模型內部由攝氏改開爾文，介面不變則使用者無感。
- 封裝把改動影響範圍鎖喺類內部，降低回歸風險。
- 前提：介面唔洩露內部表示，如唔好直接返回內部列表引用。
- 防禦性複製或不可變物件可堵洩露。
- 中文要點：封裝買的是未來改動的自由。
- English point: encapsulation buys freedom to change later.
- 測試亦受益：可替換假物件隔離測試。

## 詳解 7：里氏替換違反 LSP Violations

- 經典反例：Square 繼承 Rectangle，改寬同時改高。
- 使用者按 Rectangle 契約預期改寬唔影響高，結果被破壞。
- 症狀：子類加強前置條件、削弱後置條件、拋新異常。
- 修法：改用組合，或抽共同抽象 Shape 而非互相繼承。
- 中文要點：數學上「係」唔等於行為上可替換。
- English point: mathematical is-a is not behavioural substitutability.

## 詳解 8：遞迴深度 Recursion Depth

- 每層遞迴佔棧幀，深度十萬級通常爆棧。
- 尾遞迴可被部分語言優化成循環，Python 唔做此優化。
- 通用修法：改顯式棧加循環，或改迭代填表。
- 分治遞迴深度 $\log n$ 安全；鏈式遞迴深度 $n$ 危險。
- 中文要點：先估深度，再決定遞迴定迭代。
- English point: estimate depth before choosing recursion.

## 詳解 9：圖表示法 Graph Representation

- 鄰接矩陣空間 $O(V^2)$，查邊 $O(1)$，適合稠密圖。
- 鄰接表空間 $O(V+E)$，遍歷鄰居快，適合稀疏圖。
- 真實網絡多稀疏：社交圖邊數遠少於 $V^2$。
- 矩陣另有優勢：可用線性代數同 GPU 加速。
- 中文要點：密度決定表示法，唔係習慣。
- English point: density, not habit, should pick the representation.
- 建模時先統計 $E/V$ 比值再選。

## 詳解 10：可插拔管線設計 Pluggable Pipeline

- 定義三介面：DataSource、Model、Solver，各只暴露必要方法。
- Pipeline 以組合持有三者，構造時注入具體實現。
- 測試時注入假數據源同假求解器，隔離驗證流程。
- 新增模型只需寫新子類，唔改 Pipeline，符合開閉原則。
- 配置檔決定組裝，實驗可重現、可比較。
- 中文要點：介面邊界劃喺變化點上。
- English point: draw interface boundaries where change happens.
- 此即 Gamma 1994 Strategy 與依賴注入的結合。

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

### 背包問題的動態規劃表 Knapsack DP table

動態規劃（dynamic programming）處理子問題重疊的情形。
零一背包小例：容量五，三件物品重量與價值分別為
甲（二、三）、乙（三、四）、丙（四、五）。
定義 $F(i,w)$ 為考慮前 $i$ 件、容量 $w$ 時的最大價值，
遞迴式是「不取」與「取」兩者取大：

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
English note: rank plus path compression together give
near-constant amortised time; neither heuristic alone does.


## 深度總結 Deep Insights Summary

1. 複雜度先行：增長率決定可行性，常數決定實務勝負。
   Complexity first: growth decides feasibility, constants decide speed.
2. 結構即取捨：每種數據結構都係操作成本的重新分配。
   Structures redistribute operation costs; none is free.
3. 介面即承諾：封裝同多型令系統可改、可換、可測。
   Interfaces are promises that make systems changeable.
4. 證明與測試互補：一個排類別，一個捉實例。
   Proof and testing complement each other.
5. 建模程式的價值在可維護性：模型會換，管線要留。
   Models change; the pipeline must survive them.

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
- 練習：每星期手寫一個排序、一個圖演算法、一個 DP 題。
- 工具：Python 加 profiler，量度代替猜測。
- 產出：一個可插拔建模管線，附複雜度分析同單元測試。
