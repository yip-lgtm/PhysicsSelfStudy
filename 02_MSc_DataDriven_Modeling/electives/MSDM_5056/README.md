# MSDM 5056 Network Science 網絡科學

> HKUST MSDM_5056 | intermediate, requires prior physics + calculus
> Bilingual 深度自學檔案 · 中英對照：Graph theory 圖論、Centrality 中心性、Dynamics 網絡動力學
> 物理學生視角：網絡是把「相互作用的結構」本身當作研究對象——節點如粒子，邊如耦合，集體行為由拓撲與動力學共同決定。

## 核心心智模型 Core Mental Models（5）

### 1. Structure constrains dynamics 結構約束動力學
English: Topology — degree distribution, clustering, path lengths, community structure — bounds what dynamics (spreading, synchronization, cascading failure) can do, before any node-level detail is specified.
中文：拓撲——度分布、聚類、路徑長度、社群結構——在指定任何節點細節之前，就已限定動力學（傳播、同步、級聯失效）能做什麼。
同樣的傳播率，在規則格子上緩慢擴散，在無標度網絡上卻因樞紐節點（hub）而幾乎無閾值爆發：差別不在病原體，在結構。
物理類比：晶格結構決定聲子譜與輸運；網絡拓撲決定拉普拉斯譜，譜決定擴散、同步與隨機遊走的速率。
分析順序：先量測結構統計量，再選動力學模型；跳過結構直接擬合動力學，參數必然吸收拓撲效應而不可遷移。

### 2. Degree heterogeneity is the rule 度異質性是常態
English: Real networks are rarely Poisson-random; heavy-tailed degree distributions mean hubs dominate connectivity, robustness and spreading, and averages mislead.
中文：真實網絡很少是泊松隨機的；重尾度分布意味樞紐主導連通性、魯棒性與傳播，平均值會誤導。
無標度（scale-free）分布 $P(k)\sim k^{-\gamma}$ 沒有特徵尺度：最大度隨系統規模增長，$\langle k^2\rangle$ 可能發散。
後果一：隨機刪節點幾乎不傷連通（多半刪到低度節點），定向攻擊樞紐卻迅速碎裂網絡——魯棒而脆弱（robust yet fragile）。
後果二：傳播閾值由 $\langle k\rangle/\langle k^2\rangle$ 控制，異質性越強閾值越低。
量測紀律：報告度分布形狀與尾部指數，不要只報平均度。

### 3. Small world: local clustering + short paths 小世界：局部聚類加短路徑
English: Watts–Strogatz rewiring shows a tiny fraction of long-range shortcuts collapses average path length while preserving local clustering — the small-world property.
中文：Watts–Strogatz 重連模型顯示，極小比例的長程捷徑即可使平均路徑長度崩塌，同時保留局部聚類——這就是小世界性質。
社交網絡「六度分隔」的機制：朋友圈高度重疊（聚類），但少數跨圈連結把任意兩人拉近。
路徑長度隨 $N$ 對數增長 $L\sim\log N$ 是隨機圖的標誌；格子則是冪律 $L\sim N^{1/d}$。
設計含義：要加速全網傳播／共識，加少量長程邊比加密局部邊有效得多；要阻斷傳播，剪捷徑與橋邊最划算。

### 4. Centrality is plural 中心性是多元的
English: Degree, betweenness, closeness, eigenvector/PageRank centrality measure different notions of importance — activity, brokerage, reach, and prestige-by-association — and disagree exactly where structure is interesting.
中文：度、中介、接近、特徵向量／PageRank 中心性量測不同的重要性概念——活躍度、仲介位置、可達性、由關聯而來的聲望——它們在結構最有趣之處恰恰不一致。
度高但被困在稠密社群內的節點，傳播影響力不及度中等但橋接兩個社群的節點。
選中心性即選問題：找超級傳播者、找瓶頸、找資訊源、找權威，答案各不相同。
物理類比：不同中心性如不同系綜的序參量；用錯序參量，相變也看不見。

### 5. Dynamics on networks: thresholds and phases 網絡動力學：閾值與相變
English: Epidemic spreading, synchronization and cascading failures on networks exhibit phase transitions controlled by spectral quantities of the adjacency/Laplacian matrix and by degree moments.
中文：網絡上的傳播、同步與級聯失效呈現相變，臨界條件由鄰接／拉普拉斯矩陣的譜量與度矩控制。
SIS 傳播閾值 $\lambda_c=1/\Lambda_{\max}$（鄰接矩陣最大特徵值）；Kuramoto 同步閾值由耦合強度與頻率分布寬度之比決定。
閾值的存在意味干預可以「跨過臨界點」而非線性改善：把有效傳播率壓到閾值下，疫情自熄；壓不下，邊際努力收效甚微。
有限尺寸效應：真實網絡有限，閾值被抹平，臨界漲落大——預測應給區間而非點值。

## 根本分歧 Fundamental Disagreements（3）

### 分歧一：普適類（無標度普適性）vs 機制多樣性
普適派最強論點：Barabási 1999 的優先連接（preferential attachment）以單一機制解釋眾多網絡的冪律度分布，網絡科學因此有如統計物理的普適類。
多樣派最強論點：嚴格統計檢驗（Clauset 2009；Broido 2019）顯示多數「無標度」宣稱經不起似然比檢驗；對數正態、截斷冪律常同等擬合，機制遠比優先連接多樣（老化、適應度、幾何約束）。
裁決方式：逐網絡做分布擬合檢驗而非目測雙對數直線；冪律是假設，不是預設。

### 分歧二：靜態拓撲分析 vs 時變／多層網絡
靜態派：聚合時間窗內的邊成靜態圖，工具成熟、結論穩健，許多問題（社群、中心性）不需時間解析度。
時變派：邊的先後順序改變可達性與傳播路徑——靜態聚合會創造時間上不可能的路徑，高估傳播速度；多層網絡（同一批人多種關係）中層間耦合決定級聯。
裁決方式：看動力學時間尺度與邊變化時間尺度之比；同量級時必須用時變模型。

### 分歧三：結構決定論 vs 節點能動性
結構派：位置決定命運——結構洞、中心性預測資訊與權力，個體屬性次要（Burt 1992 的結構洞理論）。
能動派：節點會策略性改邊、形成聯盟、對干預作出反應；把網絡當外生結構會在政策介入時失效（Lucas 批判的網絡版）。
裁決方式：看研究問題是預測還是干預；干預問題必須建模節點反應，否則效應估計系統性偏誤。

## 深度理解問題 Deep Understanding Questions（10）

1. 為什麼無標度網絡對隨機失效魯棒、對定向攻擊脆弱？用滲透（percolation）語言解釋。
2. 聚類係數與平均路徑長度如何共同定義小世界？與同規模隨機圖比較的歸一化為何必要？
3. 中介中心性與度中心性何時給出相反排名？舉一個橋節點的例子並說明傳播含義。
4. PageRank 的阻尼因子 $d$ 對應隨機遊走的什麼行為？$d\to1$ 與 $d\to0$ 的極限排名是什麼？
5. SIS 模型在無標度網絡上為何閾值趨於零？有限尺寸如何修正這個結論？
6. 社群檢測的模塊度（modularity）分辨率極限是什麼？為何小社群會被合併？
7. 優先連接如何生成冪律？「富者愈富」線性核與次線性／超線性核的結果差異？
8. Kuramoto 同步的臨界耦合由什麼決定？樞紐節點如何改變同步路徑（爆炸性同步）？
9. 級聯失效中，負載重分配為何使「加邊」有時降低魯棒性（Braess 悖論的網絡版）？
10. 給定真實網絡數據，如何檢驗度分布是否為冪律？為何雙對數圖目測不可靠？

## Deep Dive 1：Graph Theory Foundations 圖論基礎

| English | 中文 | Role 角色 | Limitation 限制 |
|---|---|---|---|
| Adjacency matrix 鄰接矩陣 | $A_{ij}$ 連邊編碼 | 譜分析入口 | 大網絡稀疏需專門算法 |
| Degree 度 | 節點連邊數 | 最基本統計量 | 忽略鄰居質量 |
| Clustering 聚類係數 | 三角形密度 | 局部凝聚量測 | 對二分圖不適用 |
| Path length 路徑長度 | 最短路距離 | 全局可達性 | 忽略多路徑冗餘 |
| Laplacian 拉普拉斯矩陣 | $L=D-A$ | 擴散與同步譜 | 僅無向圖最乾淨 |

拉普拉斯與擴散方程：

$$L=D-A,\qquad \frac{d\mathbf{x}}{dt}=-L\mathbf{x},\qquad \lambda_2(L)>0\iff\text{graph connected}$$

中文解讀：$\lambda_2$（代數連通度，Fiedler 1973）越大，擴散混合越快、網絡越難切割；$\lambda_2=0$ 當且僅當圖不連通。
Euler 1736 的哥尼斯堡七橋是圖論起點；Erdős 1959 的隨機圖理論給出連通閾值 $\langle k\rangle=1$ 的巨連通分量相變。
表示選擇：鄰接表存稀疏大圖，矩陣形式做譜計算；邊權、方向、多重邊的建模決定先於一切算法。

```mermaid
graph TD
    A[原始關係數據] --> B{邊的定義}
    B -->|無向/有向| C[鄰接矩陣 A]
    B -->|加權| D[權重矩陣 W]
    C --> E[度分布與聚類]
    D --> E
    E --> F[譜分析 L 與 A]
    F --> G[動力學預測]
```

## Deep Dive 2：Network Models 網絡生成模型

| English | 中文 | Role 角色 | Limitation 限制 |
|---|---|---|---|
| Erdős–Rényi 隨機圖 | 獨立連邊 | 解析基線 | 度分布泊松，不真實 |
| Watts–Strogatz 小世界 | 重連格子 | 聚類＋短路徑 | 度分布仍窄 |
| Barabási–Albert 無標度 | 優先連接 | 冪律與樞紐 | 無聚類、無社群 |
| Configuration model 配置模型 | 給定度序列隨機配對 | 零模型檢驗 | 可能多重邊 |
| SBM 隨機塊模型 | 社群生成 | 社群檢測基準 | 塊內同質假設 |

優先連接與冪律指數：

$$\Pi(k_i)=\frac{k_i}{\sum_j k_j},\qquad P(k)\sim k^{-3}\ \text{(BA model)}$$

中文解讀：新節點以正比於現有度的概率連邊，「富者愈富」自組織出 $\gamma=3$ 的冪律；適應度與老化可調指數。
Watts 1998 與 Barabási 1999 兩篇論文奠定現代網絡科學：前者解釋小世界，後者解釋樞紐。
零模型紀律：任何「結構顯著」宣稱都要與保持度序列的配置模型比較，否則可能只是度分布的平凡後果。

```mermaid
graph LR
    A[觀測網絡] --> B[量測 統計量]
    B --> C{哪個模型複現?}
    C -->|聚類+短路徑| D[Watts-Strogatz]
    C -->|重尾度分布| E[優先連接]
    C -->|社群結構| F[SBM]
    D --> G[零模型檢驗]
    E --> G
    F --> G
```

## Deep Dive 3：Centrality and Communities 中心性與社群

| English | 中文 | Role 角色 | Limitation 限制 |
|---|---|---|---|
| Betweenness 中介中心性 | 最短路仲介 | 瓶頸識別 | 計算 $O(NM)$ |
| Eigenvector 特徵向量中心性 | 關聯聲望 | 權威排序 | 不連通圖退化 |
| PageRank 頁面排名 | 阻尼隨機遊走 | 有向圖主力 | 主題漂移 |
| Modularity 模塊度 | 社群品質函數 | 社群劃分目標 | 分辨率極限 |
| Louvain 算法 | 貪心模塊度優化 | 大規模社群 | 隨機性、退化最優 |

PageRank 與模塊度方程（Brin 1998；Newman 2006）：

$$\mathrm{PR}(i)=\frac{1-d}{N}+d\sum_{j\to i}\frac{\mathrm{PR}(j)}{k_j^{\mathrm{out}}},\qquad Q=\frac{1}{2m}\sum_{ij}\left[A_{ij}-\frac{k_ik_j}{2m}\right]\delta(c_i,c_j)$$

中文解讀：PageRank 是隨機遊走者的穩態訪問概率，阻尼項保證遍歷性；模塊度比較社群內邊數與配置零模型的期望，$Q$ 高表示劃分抓住真結構。
Freeman 1977 系統化中心性概念；Bonacich 1987 的特徵向量中心性是 PageRank 的思想前身。
社群檢測的根本困難：目標函數多峰、退化解眾多；報告社群應附穩定性分析（多次運行一致性），而非單一劃分。

```mermaid
graph TD
    A[問題類型] --> B{要找什麼}
    B -->|瓶頸| C[中介中心性]
    B -->|權威| D[PageRank]
    B -->|傳播源| E[度/特徵向量]
    B -->|群體結構| F[Louvain 社群]
    C --> G[與零模型對照]
    D --> G
    E --> G
    F --> G
```

## Deep Dive 4：Dynamics on Networks 網絡動力學

| English | 中文 | Role 角色 | Limitation 限制 |
|---|---|---|---|
| SIS/SIR 傳播模型 | 感染動力學 | 疫情與資訊擴散 | 均勻混合假設需修正 |
| Kuramoto 同步 | 耦合振子 | 電網/神經同步 | 相位約化假設 |
| Cascading failure 級聯失效 | 負載重分配 | 基礎設施魯棒性 | 負載模型爭議 |
| Opinion dynamics 意見動力學 | Deffuant/Voter | 共識與極化 | 行為真實性 |
| Random walk 隨機遊走 | 擴散過程 | 搜尋與排序基礎 | 混合時間依拓撲 |

SIS 閾值與 Kuramoto 方程（Pastor-Satorras 2001；Kuramoto 1975）：

$$\lambda_c=\frac{\langle k\rangle}{\langle k^2\rangle}\approx\frac{1}{\Lambda_{\max}},\qquad \dot{\theta}_i=\omega_i+\frac{K}{N}\sum_j A_{ij}\sin(\theta_j-\theta_i)$$

中文解讀：傳播閾值隨度異質性下降；同步在耦合 $K$ 超過由頻率分布寬度決定的臨界值後自發出現，序參量 $r$ 如磁化強度般增長。
異質平均場（HMF）按度分組寫方程，是解析處理無標度傳播的主力近似；淬火平均場（QMF）用鄰接譜更精確但更難解。
干預設計：免疫樞紐（目標免疫）以極小覆蓋壓低 $\Lambda_{\max}$；熟人免疫（acquaintance immunization）不需全局知識即可近似命中樞紐。

```mermaid
graph TD
    A[拓撲 + 動力學參數] --> B{與閾值比較}
    B -->|低於閾值| C[傳播自熄/不同步]
    B -->|高於閾值| D[爆發/同步/級聯]
    D --> E[干預 免疫樞紐/剪邊]
    E --> F{跨回閾值下?}
    F -->|是| C
    F -->|否| G[加大干預或改策略]
```

## Deep Dive 5：Applications and Frontiers 應用與前沿

| English | 中文 | Role 角色 | Limitation 限制 |
|---|---|---|---|
| Epidemic control 疫情防控 | 接觸網絡干預 | 目標免疫設計 | 數據隱私 |
| Power grid 電網 | 級聯與同步 | 魯棒性規劃 | 物理約束複雜 |
| GNN 圖神經網絡 | 消息傳遞學習 | 節點/圖預測 | 過平滑、過擠壓 |
| Multilayer 多層網絡 | 層間耦合 | 複合系統 | 理論工具未成熟 |
| Temporal network 時變網絡 | 邊的時間序 | 真實傳播路徑 | 數據需求高 |

圖神經網絡的消息傳遞方程（Kipf 2017 的 GCN 形式）：

$$H^{(l+1)}=\sigma\!\left(\tilde{D}^{-1/2}\tilde{A}\tilde{D}^{-1/2}H^{(l)}W^{(l)}\right)$$

中文解讀：每層把鄰居特徵歸一化聚合再變換，$l$ 層後節點感受野為 $l$ 跳鄰居；層數過多導致過平滑（所有節點表示趨同），正是拉普拉斯擴散的長時間極限。
網絡科學與機器學習在此匯合：GNN 的表達力由 Weisfeiler–Lehman 圖同構檢驗刻畫，結構先驗與學習的邊界清晰可述。
前沿：高階網絡（超圖、單純複形）捕捉群體交互；因果網絡推斷從觀測數據恢復邊的方向與效應；網絡控制（Liu 2011）問最少驅動節點。

```mermaid
graph LR
    A[真實系統] --> B[網絡建模]
    B --> C{任務}
    C -->|預測| D[GNN 消息傳遞]
    C -->|干預| E[中心性/控制節點]
    C -->|解釋| F[譜與相變分析]
    D --> G[驗證與不確定性]
    E --> G
    F --> G
```

## 詳解 1：魯棒而脆弱的滲透解釋
隨機刪節點等價隨機滲透：無標度網絡的滲透閾值趨於零，刪去絕大多數節點巨連通分量仍存。
定向刪樞紐則直接摧毀 $\langle k^2\rangle$ 與長程連通，閾值大幅上升，網絡迅速碎裂（Albert 2000）。
工程含義：基礎設施防護預算應優先保護樞紐與橋邊，而非平均分配。

## 詳解 2：小世界的歸一化比較
小世界判定：聚類遠高於同規模隨機圖（$C\gg C_{\mathrm{rand}}$），路徑長度與隨機圖同量級（$L\approx L_{\mathrm{rand}}$）。
不歸一化會把「大網絡路徑長」誤判為非小世界；$\sigma=(C/C_{\mathrm{rand}})/(L/L_{\mathrm{rand}})>1$ 是常用指標。
格子聚類高但路徑長，隨機圖路徑短但聚類低，小世界是兩者的混合相。

## 詳解 3：橋節點與中心性分歧
兩個稠密社群僅由單一節點 $v$ 連接：$v$ 度可能只有 2，但所有跨社群最短路經它，中介中心性最高。
傳播含義：免疫 $v$ 即可把疫情困在單一社群；按度排序則會漏掉它。
結論：中心性選擇必須對齊干預目標，結構瓶頸與活躍樞紐是兩類不同的關鍵節點。

## 詳解 4：PageRank 阻尼因子的極限
$d$ 是隨機遊走者沿邊前進的概率，$1-d$ 是隨機跳轉概率；跳轉保證馬爾可夫鏈遍歷、穩態唯一。
$d\to0$：排名趨於均勻，結構信息消失；$d\to1$：遊走被困在匯（sink）與強連通分量，排名由吸收結構主導。
$d=0.85$ 是經驗折衷；主題敏感 PageRank 以非均勻跳轉向量注入主題先驗。

## 詳解 5：無標度傳播閾值與有限尺寸
異質平均場給 $\lambda_c=\langle k\rangle/\langle k^2\rangle$；$\gamma\le3$ 時 $\langle k^2\rangle$ 隨 $N$ 發散，閾值趨零。
有限網絡中最大度有限，$\langle k^2\rangle$ 有限，有效閾值為正但很小，且臨界區漲落大。
實務結論：不要宣稱「無閾值所以防控無用」；壓低樞紐傳播仍可把有效閾值抬回可控區。

## 詳解 6：模塊度分辨率極限
模塊度優化傾向合併邊數小於約 $\sqrt{2m}$ 的社群，即使它們是真實的獨立小團體（Fortunato 2007）。
原因是零模型期望項的全局尺度：大網絡中兩個小社群合併的 $Q$ 增益為正。
對策：多分辨率方法（改變解析度參數）、統計推斷式 SBM、或報告多尺度社群層級。

## 詳解 7：優先連接核的形狀
線性核 $\Pi\propto k$ 給冪律；次線性核 $\Pi\propto k^{\alpha},\alpha<1$ 給拉伸指數分布；超線性核導致凝聚（單一節點吸走有限比例邊）。
實證量測連接核需時間戳數據，靜態快照無法區分機制——這是「冪律成因」爭論的數據根源。
適應度模型（Bianconi 2001）讓低度但高適應度節點後來居上，解釋先行者未必稱王。

## 詳解 8：Kuramoto 臨界耦合與爆炸性同步
全耦合時臨界 $K_c=2/(\pi g(0))$，$g$ 為固有頻率分布；超過後序參量連續增長（二階相變）。
在無標度網絡且頻率與度相關時，同步可不連續跳變（爆炸性同步，一階相變），伴隨遲滯——恢復同步比失去同步更難。
電網頻率同步的遲滯意味故障後重同步需要超額裕度。

## 詳解 9：級聯失效與加邊悖論
節點失效後負載轉移鄰居，鄰居超載再失效——正回饋級聯；負載—容量模型中容量裕度決定魯棒性。
加邊改變負載分布，可能把負載引向脆弱節點，反而降低級聯閾值，類似交通 Braess 悖論。
設計原則：冗餘要加在能分流且自身有裕度的位置，並以級聯模擬驗證而非直覺。

## 詳解 10：冪律檢驗的正確程序
正確程序（Clauset 2009）：以最大似然估計指數與下截斷 $k_{\min}$，以 KS 統計量做擬合優度自助檢驗，再與對數正態等替代分布做似然比。
雙對數圖上的直線段可用多種分布近似，目測 $R^2$ 系統性誤導；分箱方式還會製造假直線。
報告標準：給出 $\gamma$、$k_{\min}$、尾部樣本量與替代分布比較，缺一不可。

## 學者與里程碑 Scholars and Milestones

| Scholar 學者 | Year 年份 | Contribution 貢獻 |
|---|---|---|
| Euler 1736 | 1736 | 圖論奠基（七橋問題） |
| Erdős 1959 | 1959 | 隨機圖與巨連通相變 |
| Fiedler 1973 | 1973 | 代數連通度 $\lambda_2$ |
| Kuramoto 1975 | 1975 | 耦合振子同步模型 |
| Freeman 1977 | 1977 | 中心性概念系統化 |
| Burt 1992 | 1992 | 結構洞理論 |
| Watts 1998 | 1998 | 小世界網絡模型 |
| Barabási 1999 | 1999 | 無標度與優先連接 |
| Albert 2000 | 2000 | 網絡魯棒而脆弱 |
| Pastor-Satorras 2001 | 2001 | 無標度網絡傳播閾值 |
| Newman 2006 | 2006 | 模塊度與社群檢測 |
| Clauset 2009 | 2009 | 冪律分布嚴格檢驗 |
| Kipf 2017 | 2017 | 圖卷積網絡 GCN |
| Broido 2019 | 2019 | 無標度宣稱的大規模審查 |

## 工作範例 Worked Examples（量級估算與手算）

### 範例一：隨機圖連通閾值的量級
$N=10^6$ 節點的 Erdős–Rényi 圖，巨連通分量在 $\langle k\rangle=1$ 出現，全連通需 $\langle k\rangle\approx\log N\approx14$。
含義：平均每人 14 條邊足以讓百萬級網絡全連通；真實社交網絡平均度遠高於此，連通性從不是瓶頸，瓶頸在社群間的橋。
手算檢查：邊數 $m=N\langle k\rangle/2=7\times10^6$，稀疏到鄰接矩陣不可稠密存儲，必須用鄰接表。

### 範例二：小世界路徑長度估算
$N=8\times10^9$（全球人口量級），若平均度 $\langle k\rangle=100$，隨機圖近似 $L\approx\log N/\log\langle k\rangle\approx22.8/4.6\approx5$。
這與六度分隔的實證量級一致；聚類使實際路徑略長，捷徑邊使它保持對數級。
敏感性：$\langle k\rangle$ 減半只讓 $L$ 增加約一跳——對數的寬容正是小世界的穩健性來源。

### 範例三：傳播閾值的干預算術
設 $\langle k\rangle=6$、$\langle k^2\rangle=120$（重尾），$\lambda_c=6/120=0.05$；若病原體 $\lambda=0.08$，疫情爆發。
隨機免疫 30% 節點近似把有效 $\lambda$ 壓到 $0.08\times0.7=0.056$，仍在閾值上；目標免疫最高度 5% 節點可使 $\langle k^2\rangle$ 驟降至約 40，$\lambda_c$ 升至 $0.15$，疫情自熄。
教訓：同樣預算，干預位置比干預總量重要一個量級——這是網絡思維的核心紅利。

### 範例四：PageRank 手算小圖
三節點鏈 $1\to2\to3\to1$，$d=0.85$，由對稱性每節點 $\mathrm{PR}=1/3$。
改為 $1\to2,\ 2\to1,\ 3\to1$：節點 1 匯聚兩條入邊，解線性方程得 $\mathrm{PR}(1)\approx0.49$、$\mathrm{PR}(2)\approx0.29$、$\mathrm{PR}(3)\approx0.22$（含跳轉項）。
檢查：總和為 1；入邊質量（來自高排名者的背書）比入邊數量更重要，這正是特徵向量思想。

### 範例五：模塊度的零模型直覺
兩社群各 50 節點、社群內邊密度 0.2、社群間僅 5 條邊：社群內邊約 $2\times\binom{50}{2}\times0.2=490$，總邊 $m\approx495$。
配置零模型期望跨社群邊比例約一半，實際僅 1%，故 $Q$ 接近 0.49（上限 0.5 對應兩等分社群），劃分顯著。
若社群間邊增至 200 條，$Q$ 驟降，社群邊界在統計上消失——社群是相對零模型的過剩內部連接。

## 總結與自學路線 Summary and Study Route

1. 結構先行：度分布、聚類、路徑、社群、譜——五個統計量決定動力學的可能性邊界。
2. 異質性是主角：樞紐主導傳播、魯棒性與干預設計；平均值思維在重尾世界失效。
3. 中心性多元：先定義問題（瓶頸／權威／傳播源），再選指標，並與零模型對照。
4. 閾值思維：干預目標是跨過臨界點；目標免疫與剪橋邊是最高槓桿動作。
5. 嚴格性紀律：冪律要檢驗、社群要穩定性分析、結構宣稱要零模型——網絡科學的成熟標誌。
6. 自學產出：以 NetworkX 分析一個真實網絡（社交／引文／電網），完整走量測→模型對照→動力學模擬→干預設計四步，並報告不確定性。
7. 工具：Python、NetworkX、igraph、PyTorch Geometric；經典教材 Newman《Networks》與 Barabási《Network Science》。
8. 與物理的橋：滲透↔連通相變、拉普拉斯譜↔擴散與振動模、同步↔耦合振子、重整化↔網絡粗粒化——網絡科學是統計物理向複雜系統的自然延伸。

## 常見誤解與澄清 Common Misconceptions

1. 「雙對數圖是直線就是冪律」——對數正態與截斷分布同樣近似直線；必須做最大似然加擬合優度加替代分布比較的完整檢驗。
2. 「度最高就是最重要」——橋節點度低而中介高；重要性依問題而定，單一中心性排名必然誤導某一類干預。
3. 「社群檢測給出唯一真劃分」——目標函數多峰且有分辨率極限；應報告多尺度與穩定性，而非單一劃分當真理。
4. 「加邊總是提高魯棒性」——負載重分配下加邊可引發級聯（Braess 式悖論）；冗餘位置與容量裕度才是關鍵。
5. 「平均路徑短等於傳播快」——傳播還受聚類（局部陷阱）、邊權與時間序影響；靜態路徑長度只是下限估計。
6. 「網絡圖畫出來就看懂了」——力導向佈局製造視覺假象（看似社群實為佈局算法產物）；一切視覺印象需統計量驗證。

## 數據與建模清單 Modelling Checklist

- 邊的定義先行：方向、權重、時間窗、多重邊處理方式寫入方法節；定義不同結論可反轉。
- 抽樣偏差審查：爬蟲抽樣、API 限流、雪球抽樣都會扭曲度分布；報告抽樣機制並評估其對尾部的影響。
- 零模型對照：聚類、社群、中心性宣稱與配置模型比較，區分度分布的平凡後果與真結構。
- 有限尺寸意識：閾值、指數、路徑長度都隨 $N$ 漂移；跨網絡比較先做規模歸一化。
- 時間解析度匹配：動力學與邊變化同量級時用時變網絡；聚合窗口做敏感性分析。
- 干預外推謹慎：節點會反應、邊會重連；預測模型直接用於政策模擬需行為假設支撐。
- 可重現性：隨機算法（Louvain、布局、抽樣）固定種子並報告多次運行方差。
