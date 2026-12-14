# MSPY 5230 — Computational Simulation Tools 計算模擬工具

> HKUST MSPY 5230 · Scientific Computing Concentration · 進階研究生自學檔案

本課的主題不是學習某一個軟件的按鈕位置，而是理解計算模擬作為第三種科學方法的完整邏輯：把物理定律寫成可計算的數學模型，把連續的時空與物質離散化，在有限的計算資源下求解，再用守恆律、收斂測試與實驗數據驗證結果。分子動力學、蒙特卡洛、密度泛函理論與有限元方法表面上屬於不同領域，骨子裏卻共享同一套問題意識——近似在哪裏引入、誤差如何傳播、結果在甚麼意義下可信。

The subject of this course is not the button layout of any single software package, but the complete logic of computational simulation as a third mode of science: writing physical laws as computable mathematical models, discretising continuous space, time and matter, solving under finite computational resources, and validating the result against conservation laws, convergence tests and experimental data. Molecular dynamics, Monte Carlo, density functional theory and the finite element method appear to belong to different fields, yet underneath they share one set of questions — where is the approximation introduced, how does the error propagate, and in what sense is the result trustworthy?

學完本課後，你應該能夠為一個給定的物理或材料問題選擇合適的模擬方法，估算它所需的系統規模、時間步長與計算成本，設計收斂與驗證測試，並以可重現的方式組織輸入檔、腳本與版本紀錄。這些能力比熟記任何一個程式的關鍵字更持久，因為程式會更新換代，而誤差分析與模型判斷的思維不會過時。

After this course you should be able to choose an appropriate simulation method for a given problem in physics or materials, estimate the system size, time step and computational cost it requires, design convergence and validation tests, and organise input files, scripts and version records reproducibly. These abilities outlast memorising any program's keywords, because programs are replaced while the thinking behind error analysis and model judgement does not go out of date.

## 雙語關鍵概念表 Bilingual Key Concepts Table

| English | 中文 | Meaning / 意義 |
|---|---|---|
| Molecular dynamics (MD) | 分子動力學 | 以牛頓方程積分原子軌跡 / Integrating atomic trajectories with Newton's equations |
| Force field / potential | 力場／勢函數 | 描述原子間相互作用的解析函數 / Analytic function for interatomic interactions |
| Lennard-Jones potential | Lennard-Jones 勢 | 12-6 冪次的範德華勢模型 / 12-6 power model of van der Waals interaction |
| Periodic boundary conditions | 週期性邊界條件 | 以無限重複的盒子消除表面效應 / Infinite replication of the cell to remove surface effects |
| Thermostat | 恆溫器 | 維持目標溫度的演算法 / Algorithm maintaining a target temperature |
| Barostat | 恆壓器 | 維持目標壓力的演算法 / Algorithm maintaining a target pressure |
| Ensemble (NVE, NVT, NPT) | 系綜 | 固定守恆量的統計集合 / Statistical collection with fixed conserved quantities |
| Verlet integration | Verlet 積分 | 時間可逆的二階積分格式 / Time-reversible second-order integration scheme |
| Monte Carlo (MC) | 蒙特卡洛方法 | 以隨機抽樣估計積分或系綜平均 / Estimating integrals or ensemble averages by random sampling |
| Metropolis algorithm | Metropolis 演算法 | 按 Boltzmann 權重接受或拒絕試探步 / Accepting trial moves with Boltzmann weighting |
| Detailed balance | 細緻平衡 | 轉移率滿足平衡分佈的條件 / Condition that transition rates respect the equilibrium distribution |
| Importance sampling | 重要性抽樣 | 在貢獻大的區域加密抽樣 / Sampling more densely where contributions are large |
| Density functional theory (DFT) | 密度泛函理論 | 以電子密度為基本變量的量子理論 / Quantum theory using electron density as the basic variable |
| Kohn-Sham equations | Kohn-Sham 方程 | 將交互作用電子映射到等效無交互系統 / Mapping interacting electrons to an effective non-interacting system |
| Exchange-correlation functional | 交換關聯泛函 | DFT 中唯一未知的近似部分 / The one unknown, approximated part of DFT |
| Pseudopotential | 贗勢 | 以平滑等效勢取代芯電子 / Smooth effective potential replacing core electrons |
| Plane-wave cutoff | 平面波截斷能 | 基組完備程度的控制參數 / Parameter controlling basis-set completeness |
| Brillouin zone sampling | 布里淵區取樣 | k 點網格的密度 / Density of the k-point mesh |
| Self-consistent field (SCF) | 自洽場 | 迭代至輸入與輸出密度一致 / Iterating until input and output densities agree |
| Finite element method (FEM) | 有限元方法 | 以分片多項式求解偏微分方程 / Solving PDEs with piecewise polynomials |
| Weak form | 弱形式 | 將微分方程改寫為積分形式 / Rewriting a differential equation in integral form |
| Mesh refinement | 網格加密 | 縮小單元以降低離散誤差 / Shrinking elements to reduce discretisation error |
| Convergence test | 收斂測試 | 檢查結果對數值參數的敏感度 / Checking sensitivity of results to numerical parameters |
| Verification | 驗證（程式正確性） | 確認方程被正確求解 / Confirming the equations are solved correctly |
| Validation | 確認（模型適用性） | 確認方程能描述現實 / Confirming the equations describe reality |
| Uncertainty quantification | 不確定性量化 | 系統評估輸入與模型誤差的影響 / Systematically assessing input and model error effects |
| High-performance computing (HPC) | 高效能計算 | 叢集與平行計算的實踐 / Practice of clusters and parallel computing |
| MPI / domain decomposition | MPI／區域分解 | 將空間切分給多個處理器 / Splitting space among many processors |
| GPU acceleration | GPU 加速 | 以圖形處理器並行大量簡單運算 / Parallelising many simple operations on graphics processors |
| Scaling (strong/weak) | 擴展性（強／弱） | 加處理器時速度或問題規模的增長 / Growth of speed or problem size with processor count |
| Version control (Git) | 版本控制 | 追蹤程式與輸入檔的歷史 / Tracking history of code and input files |
| Reproducibility | 可重現性 | 他人能重跑並得到相同結果 / Others can rerun and obtain the same result |
| Workflow automation | 工作流程自動化 | 以腳本串連前處理、計算與分析 / Scripting pre-processing, computation and analysis together |
| Radial distribution function | 徑向分佈函數 | 描述液體或非晶結構的 g(r) / g(r) describing liquid or amorphous structure |
| Mean squared displacement | 均方位移 | 由其斜率提取擴散係數 / Slope yields the diffusion coefficient |
| Free energy | 自由能 | 決定相平衡與反應方向的量 / Quantity governing phase equilibrium and reaction direction |
| Coarse-graining | 粗粒化 | 合併自由度以達更大尺度 / Merging degrees of freedom to reach larger scales |
| Multiscale modelling | 多尺度建模 | 連接不同長度與時間尺度的方法 / Methods linking different length and time scales |
| Machine-learned potential | 機器學習勢 | 以 ML 擬合量子力學能量與力 / ML fitting of quantum-mechanical energies and forces |

## 五個核心心智模型 Five Core Mental Models

### 心智模型一：模擬是受控的近似鏈，而非真理的影印

每一次模擬都是一條近似鏈：先選物理模型（例如經典力場或 Kohn-Sham 泛函），再離散化（時間步長、網格、基組），再迭代求解（自洽循環、線性求解器），最後統計平均（有限的軌跡長度與樣本數）。專家的第一反應永遠是問這條鏈上每一環的誤差有多大、是否彼此抵消或放大，而不是問程式有沒有跑完。跑完只代表演算法終止，不代表答案正確；把「程式無報錯」等同於「物理正確」是新手最常見的誤判。

Every simulation is a chain of approximations: first the physical model (a classical force field or a Kohn-Sham functional), then discretisation (time step, mesh, basis set), then iterative solution (self-consistent cycles, linear solvers), and finally statistical averaging (finite trajectory length and sample count). An expert's first reflex is always to ask how large the error at each link is and whether the errors cancel or amplify, not whether the program finished. Finishing only means the algorithm terminated, not that the answer is correct; equating "no error message" with "correct physics" is the commonest beginner's misjudgement.

### 心智模型二：尺度決定方法，方法決定可問的問題

電子結構在埃與飛秒尺度，分子動力學在納米與納秒至微秒尺度，有限元在微米至米與秒以上尺度。每跨一個尺度，我們就必須放棄一些自由度並引入新的有效參數，因此方法選擇本質上是尺度選擇：問錯尺度的問題，再精確的計算也答非所問。反過來說，同一材料在不同尺度有不同的「正確」描述——晶格常數屬於 DFT，熔化動力學屬於 MD，器件熱應力屬於 FEM，三者並不互相取代。

Electronic structure lives at ångström and femtosecond scales, molecular dynamics at nanometres and nanoseconds to microseconds, and finite elements at micrometres to metres and seconds or longer. Each step up in scale forces us to surrender degrees of freedom and introduce new effective parameters, so choosing a method is fundamentally choosing a scale: ask a question at the wrong scale and even an exact calculation answers the wrong thing. Conversely, the same material has different "correct" descriptions at different scales — lattice constants belong to DFT, melting kinetics to MD, device thermal stress to FEM — and none replaces the others.

### 心智模型三：守恆律與對稱性是免費的驗證器

能量、動量、粒子數與對稱性給出不依賴實驗的內部檢查：NVE 分子動力學的總能量應近乎守恆，晶體的能帶應尊重點群對稱，蒙特卡洛的接受率應與細緻平衡一致。當這些檢查失敗，錯誤必在數值或設定之中，無需等到與實驗對比才發現。專家會把守恆量畫成時間序列並盯著漂移看，因為漂移的方向與速率往往直接指出病因——步長太大、截斷太短，或恆溫器參數不當。

Conservation laws and symmetries provide internal checks that need no experiment: total energy in NVE molecular dynamics should be nearly conserved, crystal bands should respect point-group symmetry, and Monte Carlo acceptance should be consistent with detailed balance. When these checks fail, the error certainly lies in the numerics or the setup, and need not wait for comparison with experiment to be found. Experts plot conserved quantities as time series and watch the drift, because its direction and rate often point straight at the cause — too large a time step, too short a cutoff, or badly chosen thermostat parameters.

### 心智模型四：統計誤差與系統誤差必須分開記帳

隨機抽樣帶來的統計誤差隨樣本數的平方根下降，跑得越久越小；模型與離散化帶來的系統誤差卻不會因跑得久而消失，只會被更精確地量度出來。把兩者混為一談會產生「誤差棒很小所以答案很準」的錯覺——實際上你可能只是把一個錯誤的模型算得非常精確。報告結果時應分別陳述統計不確定性與系統不確定性，並說明後者由哪些收斂測試界定。

Statistical error from random sampling falls as the square root of the sample count and shrinks the longer you run; systematic error from the model and discretisation does not vanish with longer runs, it is merely measured more precisely. Confusing the two creates the illusion that "small error bars mean an accurate answer" — in fact you may only have computed a wrong model very precisely. Results should report statistical and systematic uncertainty separately, stating which convergence tests bound the latter.

### 心智模型五：可重現性是科學結論的一部分

一個無法重跑的模擬結果在科學上等同於傳聞。輸入檔、程式版本、隨機種子、編譯選項與分析腳本共同定義了結論，缺一不可；因此版本控制與工作流程自動化不是軟件工程的裝飾，而是實驗紀錄本在計算科學中的對應物。專家會假設六個月後的自己是陌生人，把每個參數的選擇理由寫進紀錄，讓未來的自己能重建當時的判斷。

A simulation result that cannot be rerun is, scientifically, hearsay. Input files, program version, random seed, compilation options and analysis scripts jointly define the conclusion, and none can be missing; version control and workflow automation are therefore not software-engineering decoration but the computational counterpart of the laboratory notebook. Experts assume that their future self in six months is a stranger, and write down the reason for every parameter choice so that future self can reconstruct the judgement made at the time.

```mermaid
flowchart TD
    A[物理問題 Physics question] --> B{尺度 Scale}
    B -->|埃/飛秒| C[DFT 電子結構]
    B -->|納米/納秒| D[MD 分子動力學]
    B -->|平衡分佈| E[MC 蒙特卡洛]
    B -->|連續介質| F[FEM 有限元]
    C --> G[收斂與驗證 Convergence and validation]
    D --> G
    E --> G
    F --> G
    G --> H[可重現報告 Reproducible report]
```


## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：物理保真度優先，還是吞吐量優先？

保真度派的最強論證是：模擬的價值在於回答實驗難以觸及的問題，若模型本身系統性地偏離現實，高吞吐量只是更快地產生錯誤結論，而且錯誤會被下游的篩選與決策放大。他們指出交換關聯泛函的選擇可以改變能隙的定性結論，力場的電荷分配可以翻轉吸附能的排序，因此寧可少算而算準，也不要多算而算錯。這一派要求每個結論都附帶系統誤差的界定，否則不算完成。

The strongest argument of the fidelity camp is that simulation earns its value by answering questions experiments cannot reach; if the model itself deviates systematically from reality, high throughput merely produces wrong conclusions faster, and the errors are amplified by downstream screening and decisions. They point out that the choice of exchange-correlation functional can change qualitative conclusions about band gaps, and a force field's charge assignment can reverse the ranking of adsorption energies, so it is better to compute less and correctly than more and wrongly. This camp demands that every conclusion carry a bound on its systematic error, or it does not count as finished.

吞吐量派的最強論證是：材料與分子的搜尋空間大得驚人，單點的高精度計算對發現問題幾乎沒有幫助，而中等精度的批量計算配合統計校正，能在相同預算下覆蓋多幾個數量級的候選者，漏掉正確答案的機率反而更低。他們強調誤差若在同類系統間系統性一致，排序仍然可靠，篩選本來就只需要相對次序而非絕對數值。兩派的真正分歧不在精度本身，而在結論的用途：用於篩選還是用於定案。

The strongest argument of the throughput camp is that the search space of materials and molecules is enormous, so single high-accuracy calculations barely help discovery, whereas medium-accuracy batch calculations with statistical correction cover orders of magnitude more candidates on the same budget and are less likely to miss the right answer. They stress that if errors are systematic across similar systems, rankings remain reliable, and screening only ever needs relative order, not absolute values. The real disagreement is not about accuracy itself but about the purpose of the conclusion: screening, or settling a question.

### 根本分歧二：經典力場與機器學習勢，誰代表未來？

經典力場派的最強論證是可解釋性與可遷移性：鍵伸縮、鍵角彎曲與非鍵作用的分解對應清晰的物理圖像，參數有明確意義，失效時知道是哪一項出錯，而且經過數十年驗證的力場在生物分子等領域累積了龐大的可信度。他們警告機器學習勢在本質上是高維插值，訓練分佈之外的構型可能給出任意錯誤的力而不自知，這種「不知道自己不知道」在生產環境中尤其危險。

The strongest argument of the classical force-field camp is interpretability and transferability: the decomposition into bond stretching, angle bending and non-bonded terms corresponds to a clear physical picture, parameters carry definite meaning, failures can be traced to a specific term, and force fields validated over decades have accumulated enormous credibility in areas such as biomolecules. They warn that machine-learned potentials are essentially high-dimensional interpolation, and configurations outside the training distribution can yield arbitrarily wrong forces without any warning — a "not knowing that it does not know" that is especially dangerous in production.

機器學習勢派的最強論證是精度與通用性的結合：以量子力學數據訓練的勢能在接近 DFT 的精度下進行大規模 MD，第一次讓反應、相變與缺陷動力學在真實尺度上變得可算，而這正是經典力場因固定鍵拓撲而根本做不到的。他們回應說主動學習與不確定性估計可以偵測分佈外構型並自動補充訓練數據，失效模式是可管理的工程問題而非原理障礙。這場分歧的裁決將取決於不確定性量化工具的成熟速度。

The strongest argument of the machine-learned potential camp is the combination of accuracy and generality: potentials trained on quantum-mechanical data run large-scale MD at near-DFT accuracy, making reactions, phase transitions and defect dynamics computable at realistic scales for the first time — precisely what classical force fields fundamentally cannot do because of their fixed bond topology. They reply that active learning and uncertainty estimation can detect out-of-distribution configurations and automatically add training data, so the failure mode is a manageable engineering problem rather than a barrier of principle. The verdict in this dispute will hinge on how fast uncertainty-quantification tools mature.

### 根本分歧三：專用程式還是通用框架？

專用程式派的最強論證是深度優化與社群驗證：像 LAMMPS、GROMACS、VASP、Quantum ESPRESSO 這類程式經過多年打磨，數值核心、平行策略與預設參數都針對其領域調校，龐大的用戶社群意味著常見陷阱已被發現並記錄。他們認為自己用通用框架重寫求解器，多半是在重新發明輪子並引入新的錯誤，省下的靈活性遠抵不上失去的可靠性。

The strongest argument of the specialised-code camp is deep optimisation and community validation: programs such as LAMMPS, GROMACS, VASP and Quantum ESPRESSO have been honed for years, with numerical kernels, parallel strategies and default parameters tuned to their domain, and a large user community means common pitfalls have already been found and documented. They argue that rewriting solvers in a general framework mostly reinvents the wheel while introducing new errors, and the flexibility gained rarely compensates for the reliability lost.

通用框架派的最強論證是組合性與透明度：以 Python 生態（如 ASE、pymatgen）串連不同程式、以自動微分框架自訂模型，讓研究者能快速試驗新想法、檢查中間量、並把整個流程寫成可測試的程式碼，而不是在黑箱之間手動搬運檔案。他們指出許多前沿問題本來就跨越多種方法，專用程式的邊界正是最容易出錯與最難自動化的地方。實務上的共識逐漸形成：核心求解用專用程式，流程編排用通用框架。

The strongest argument of the general-framework camp is composability and transparency: connecting different programs through the Python ecosystem (such as ASE and pymatgen) and customising models with automatic-differentiation frameworks lets researchers test new ideas quickly, inspect intermediate quantities, and write the whole pipeline as testable code instead of manually ferrying files between black boxes. They note that many frontier problems inherently span several methods, and the boundaries between specialised codes are exactly where errors creep in and automation is hardest. A practical consensus is emerging: specialised codes for core solvers, general frameworks for workflow orchestration.

```mermaid
flowchart LR
    A[保真度 Fidelity] -->|少而準| B[定案型結論 Settling conclusions]
    C[吞吐量 Throughput] -->|多而快| D[篩選型結論 Screening conclusions]
    B --> E{用途 Purpose}
    D --> E
    E --> F[選擇精度層級 Choose accuracy level]
```

## 十個深度問題 Ten Deep Questions

1. 為什麼 NVE 分子動力學的能量漂移是診斷時間步長與截斷半徑的利器，而 NVT 模擬中同樣的錯誤卻可能被恆溫器掩蓋？請設計一個能揭露此掩蓋效應的測試。
2. 蒙特卡洛的統計誤差以 $1/\sqrt{N}$ 下降，但自關聯時間會使有效樣本數遠小於總步數；如何從軌跡本身估計自關聯時間，並據此報告誠實的誤差棒？
3. Kohn-Sham DFT 在原理上是精確的，實踐中卻是近似的；請精確指出近似藏在哪一項，並解釋為何能隙的系統性低估不完全是數值收斂問題。
4. 平面波截斷能與 k 點密度同時影響總能收斂，但兩者的誤差性質不同；如何設計二維收斂測試，避免把一者的誤差誤認為另一者已收斂？
5. 有限元的 h 加密與 p 加密在光滑解與奇異解（如裂紋尖端）上的收斂行為有何不同？這如何影響網格策略的選擇？
6. 週期性邊界條件消除了表面，卻引入了人為的長程關聯；哪些物理量對盒子尺寸最敏感，應該如何做有限尺寸外推？
7. 自由能是模擬中最難算準的量之一，因為它涉及整個構型空間的積分；傘形抽樣、熱力學積分與 Bennett 接受率法各自如何繞過直接抽樣的困難？
8. 強擴展性與弱擴展性分別量度甚麼？為何分子動力學在數千核心後擴展效率必然下降，通訊與計算的比例如何決定上限？
9. 驗證（verification）與確認（validation）的區別是甚麼？請各舉一個「程式正確但模型錯誤」與「模型正確但程式錯誤」的具體例子。
10. 若一篇論文的模擬結果無法重現，可能的原因有哪些層次——數據、參數、版本、隨機種子、分析腳本？如何以工作流程設計逐層封堵？

```mermaid
sequenceDiagram
    participant U as 研究者 Researcher
    participant W as 工作流程 Workflow
    participant C as 叢集 Cluster
    participant A as 分析 Analysis
    U->>W: 提交參數與版本 Submit parameters and version
    W->>C: 排程計算 Schedule jobs
    C-->>W: 原始輸出 Raw outputs
    W->>A: 自動分析與收斂檢查 Analysis and convergence checks
    A-->>U: 圖表與誤差報告 Figures and error report
```


## Deep Dive 1：分子動力學——從牛頓方程到系綜平均

分子動力學的核心假設是原子核可以當作經典粒子，電子效應被摺疊進一個勢能面 $U(\mathbf{r}_1,\dots,\mathbf{r}_N)$。給定勢能，力是其負梯度，運動由牛頓第二定律決定；Alder 與 Wainwright (1959) 以硬球模型首次展示了這條路線的可行性，Verlet (1967) 提出的積分格式至今仍是主流，因為它時間可逆且長期能量行為良好。MD 的全部藝術在於勢能面的品質與積分的穩定性，方程本身反而是最簡單的部分。

The core assumption of molecular dynamics is that nuclei can be treated as classical particles, with electronic effects folded into a potential energy surface $U(\mathbf{r}_1,\dots,\mathbf{r}_N)$. Given the potential, forces are its negative gradient and motion follows Newton's second law; Alder and Wainwright (1959) first demonstrated the feasibility of this route with a hard-sphere model, and the integration scheme proposed by Verlet (1967) remains standard because it is time-reversible with good long-term energy behaviour. The whole art of MD lies in the quality of the potential surface and the stability of the integration; the equations themselves are the simplest part.

$$m_i \frac{d^2 \mathbf{r}_i}{dt^2} = -\nabla_i U(\mathbf{r}_1,\dots,\mathbf{r}_N), \qquad \mathbf{r}(t+\Delta t) = 2\mathbf{r}(t) - \mathbf{r}(t-\Delta t) + \mathbf{a}(t)\Delta t^2 + \mathcal{O}(\Delta t^4)$$

典型的經典力場把勢能分解為鍵伸縮、鍵角彎曲、二面角扭轉與非鍵作用（Lennard-Jones 加庫侖項）。這種分解使參數可以逐項擬合與遷移，但也埋下了根本限制：鍵的拓撲在模擬開始前就已固定，化學反應與鍵斷裂無法自然發生，需要反應力場或機器學習勢來補救。理解這一點，就理解了為何 MD 結果的可信度上限由力場決定，而不是由軌跡長度決定。

A typical classical force field decomposes the potential into bond stretching, angle bending, dihedral torsion and non-bonded terms (Lennard-Jones plus Coulomb). This decomposition lets parameters be fitted and transferred term by term, but it also embeds a fundamental limitation: bond topology is fixed before the simulation starts, so chemical reactions and bond breaking cannot occur naturally and need reactive force fields or machine-learned potentials as remedies. Understanding this is understanding why the credibility ceiling of an MD result is set by the force field, not by the trajectory length.

$$U_{\mathrm{LJ}}(r) = 4\varepsilon\left[\left(\frac{\sigma}{r}\right)^{12} - \left(\frac{\sigma}{r}\right)^{6}\right]$$

實際模擬還需要系綜控制：NVE 保持粒子數、體積與能量，NVT 加入恆溫器保持溫度，NPT 再加入恆壓器保持壓力。恆溫器的選擇會影響動力學本身——強耦合的恆溫器能快速穩定溫度，卻會扭曲擴散係數等輸運性質；因此量度動力學量時應選弱耦合方法或先平衡後切換到 NVE 生產運行。這是「方便的設定」與「正確的物理」之間典型的取捨，必須在方法部分明文交代。

Practical simulations also need ensemble control: NVE fixes particle number, volume and energy, NVT adds a thermostat to fix temperature, and NPT adds a barostat to fix pressure. The choice of thermostat affects the dynamics itself — a strongly coupled thermostat stabilises temperature quickly but distorts transport properties such as diffusion coefficients — so dynamical quantities should use weak coupling, or equilibrate first and then switch to NVE for production. This is a typical trade-off between convenient setup and correct physics, and it must be stated explicitly in the methods.

```mermaid
flowchart TD
    A[初始構型 Initial configuration] --> B[能量最小化 Minimisation]
    B --> C[NVT 平衡 Equilibration]
    C --> D[NPT 平衡密度 Density equilibration]
    D --> E[生產運行 Production run]
    E --> F[軌跡分析 Trajectory analysis]
    F --> G{守恆檢查 Conservation check}
    G -->|漂移過大| H[減小步長 Reduce time step]
    H --> C
    G -->|通過| I[報告結果 Report]
```

## Deep Dive 2：蒙特卡洛方法——以隨機性換取高維積分

蒙特卡洛方法的洞見是：高維積分不必用網格硬算，可以用抽樣估計，而且誤差以 $1/\sqrt{N}$ 下降，與維度無關。Metropolis 等人 (1953) 把這一洞見變成統計力學的工具：構造一條馬可夫鏈，使其平衡分佈正比於 Boltzmann 權重 $\exp(-E/k_{\mathrm{B}}T)$，鏈上樣本的平均即系綜平均。細緻平衡條件保證了鏈的平衡分佈正確，是整個方法的理論支柱。

The insight of Monte Carlo is that high-dimensional integrals need not be computed on a grid; they can be estimated by sampling, with error falling as $1/\sqrt{N}$ independently of dimension. Metropolis and collaborators (1953) turned this insight into a tool for statistical mechanics: construct a Markov chain whose equilibrium distribution is proportional to the Boltzmann weight $\exp(-E/k_{\mathrm{B}}T)$, and averages over the chain are ensemble averages. The detailed-balance condition guarantees the chain's equilibrium distribution is correct and is the theoretical pillar of the whole method.

$$P_{\mathrm{acc}} = \min\left(1,\; e^{-\Delta E / k_{\mathrm{B}} T}\right), \qquad \langle A \rangle \approx \frac{1}{N}\sum_{i=1}^{N} A(\mathbf{x}_i), \qquad \sigma_{\langle A \rangle} \approx \frac{\sigma_A}{\sqrt{N_{\mathrm{eff}}}}$$

與 MD 相比，MC 不產生真實動力學，步數沒有物理時間意義；它的優勢在於可以設計非物理的試探步來跨越能壘，例如粒子插入與刪除（巨正則系綜）、構型偏倚生長、以及平行回火。代價是自由能這類量仍然難算，因為重要構型在 Boltzmann 分佈中可能極為稀有，需要傘形抽樣等增強抽樣技巧。選 MC 還是 MD，取決於你問的是平衡性質還是動力學過程。

Compared with MD, MC produces no real dynamics and its steps carry no physical time; its advantage is that unphysical trial moves can be designed to cross energy barriers, such as particle insertion and deletion (the grand canonical ensemble), configurational-bias growth, and parallel tempering. The cost is that quantities like free energy remain hard, because important configurations may be extremely rare under the Boltzmann distribution and need enhanced-sampling techniques such as umbrella sampling. Choosing MC or MD depends on whether you are asking about equilibrium properties or dynamical processes.

```mermaid
stateDiagram-v2
    [*] --> 試探步 TrialMove
    試探步 --> 計算能量差 ComputeDeltaE
    計算能量差 --> 接受 Accept: ΔE ≤ 0 或隨機數 < exp(-ΔE/kT)
    計算能量差 --> 拒絕 Reject: 其他情況 otherwise
    接受 --> 記錄樣本 RecordSample
    拒絕 --> 記錄樣本
    記錄樣本 --> 試探步
```

## Deep Dive 3：密度泛函理論——電子密度的量子力學

Hohenberg 與 Kohn (1964) 證明基態電子密度唯一決定外勢與一切基態性質，Kohn 與 Sham (1965) 隨即給出實用方案：把交互作用電子映射到一個在等效勢中運動的無交互系統，未知的多體效應全部收進交換關聯泛函 $E_{\mathrm{xc}}[n]$。DFT 因此在原理上精確、在實踐中近似，近似的品質完全由 $E_{\mathrm{xc}}$ 的形式決定——從局域密度近似到廣義梯度近似再到雜化泛函，是一條以計算成本換精度的階梯。

Hohenberg and Kohn (1964) proved that the ground-state electron density uniquely determines the external potential and all ground-state properties, and Kohn and Sham (1965) immediately gave a practical scheme: map the interacting electrons onto a non-interacting system moving in an effective potential, with all unknown many-body effects collected into the exchange-correlation functional $E_{\mathrm{xc}}[n]$. DFT is therefore exact in principle and approximate in practice, with quality governed entirely by the form of $E_{\mathrm{xc}}$ — from the local density approximation through generalised gradient approximations to hybrid functionals, a ladder trading computational cost for accuracy.

$$\left[-\frac{\hbar^2}{2m}\nabla^2 + V_{\mathrm{ext}}(\mathbf{r}) + V_{\mathrm{H}}(\mathbf{r}) + V_{\mathrm{xc}}(\mathbf{r})\right]\psi_i(\mathbf{r}) = \varepsilon_i \psi_i(\mathbf{r}), \qquad n(\mathbf{r}) = \sum_i |\psi_i(\mathbf{r})|^2$$

平面波基組配合贗勢是週期性固體計算的主流組合：截斷能控制基組完備性，k 點網格控制布里淵區積分的精度，自洽循環迭代至密度收斂。三者任何一者不足，總能與力都會帶有系統誤差，而且誤差在結構優化中會被放大。成熟的 DFT 工作者有一套固定儀式：先做截斷能與 k 點的二維收斂測試，選定參數後才開始生產計算，並在論文中報告收斂標準。

Plane-wave basis sets with pseudopotentials are the mainstream combination for periodic solids: the cutoff energy controls basis completeness, the k-point mesh controls Brillouin-zone integration accuracy, and the self-consistent cycle iterates until the density converges. If any of the three is insufficient, total energies and forces carry systematic error, and the error is amplified during structure optimisation. Seasoned DFT practitioners follow a fixed ritual: first a two-dimensional convergence test over cutoff and k-points, then production calculations with the chosen parameters, and the convergence criteria reported in the paper.

```mermaid
flowchart TD
    A[初始密度 Initial density] --> B[構造 Kohn-Sham 勢 Build KS potential]
    B --> C[求解本徵方程 Solve eigenproblem]
    C --> D[新密度 New density]
    D --> E{收斂 Converged?}
    E -->|否 No| F[密度混合 Mixing]
    F --> B
    E -->|是 Yes| G[能量與力 Energy and forces]
```


## Deep Dive 4：有限元方法——連續介質的離散化

有限元方法處理的是另一類問題：偏微分方程在複雜幾何上的求解，例如器件的熱傳導、結構的應力分佈、電磁場的傳播。它的核心步驟是把微分方程改寫為弱形式（積分形式），把區域切成小單元，在每個單元上以低階多項式近似解，再組裝成大型稀疏線性系統求解。Courant (1943) 的早期工作與後來的工程實踐使 FEM 成為連續介質模擬的通用語言。

The finite element method addresses a different class of problem: solving partial differential equations on complex geometries, such as heat conduction in devices, stress distribution in structures, and electromagnetic propagation. Its core steps are rewriting the differential equation in weak (integral) form, dividing the domain into small elements, approximating the solution by low-order polynomials on each element, and assembling a large sparse linear system to solve. Courant's (1943) early work and later engineering practice made FEM the common language of continuum simulation.

$$\int_\Omega \nabla u \cdot \nabla v \, d\Omega = \int_\Omega f v \, d\Omega \quad \forall v, \qquad \mathbf{K}\mathbf{u} = \mathbf{f}$$

FEM 的誤差主要來自網格解析度與單元階數：光滑解的誤差隨網格尺寸以可預測的冪次下降，但幾何奇異點（如尖角、裂紋尖端）附近收斂會變慢，需要局部加密或自適應網格。與粒子方法不同，FEM 的「材料」由本構關係描述——彈性模量、熱導率等參數來自實驗或下層尺度的模擬，這正是多尺度建模的接口：DFT 給出彈性常數，FEM 把它放大到器件尺度。

FEM error comes mainly from mesh resolution and element order: for smooth solutions the error falls with mesh size at a predictable power, but near geometric singularities such as sharp corners or crack tips convergence slows and needs local refinement or adaptive meshing. Unlike particle methods, FEM describes "material" through constitutive relations — elastic moduli, thermal conductivities and similar parameters come from experiment or from lower-scale simulation, which is exactly the interface of multiscale modelling: DFT supplies elastic constants, and FEM scales them up to the device.

```mermaid
flowchart LR
    A[幾何模型 Geometry] --> B[網格劃分 Meshing]
    B --> C[組裝剛度矩陣 Assemble stiffness matrix]
    C --> D[施加邊界條件 Boundary conditions]
    D --> E[求解線性系統 Solve linear system]
    E --> F[後處理 Post-processing]
    F --> G{網格收斂 Mesh converged?}
    G -->|否 No| B
    G -->|是 Yes| H[報告 Report]
```

## Deep Dive 5：驗證、工作流程與 HPC——讓結果站得住

驗證與確認是兩個不同層次的把關：verification 問「方程解對了嗎」，手段包括與解析解對比、網格與步長收斂、守恆量監測；validation 問「方程對嗎」，手段是與實驗數據在不確定性範圍內對比。Oberkampf 與 Roy (2010) 系統整理了這套框架，強調兩者缺一不可——解對了錯誤的方程與解錯了正確的方程，同樣得不到可信結論。

Verification and validation are two distinct levels of quality control: verification asks "are the equations solved right?", using comparison with analytic solutions, mesh and time-step convergence, and monitoring of conserved quantities; validation asks "are these the right equations?", using comparison with experimental data within uncertainties. Oberkampf and Roy (2010) systematised this framework, emphasising that neither suffices alone — solving the wrong equations correctly and solving the right equations incorrectly both fail to yield trustworthy conclusions.

在執行層面，HPC 的基本功包括：理解佇列系統與作業排程、估算記憶體與牆鐘時間、以區域分解理解 MPI 平行、以吞吐量思維理解 GPU、以及用強／弱擴展測試判斷加核心是否划算。Amdahl 定律給出串行部分對加速比的硬上限，提醒我們先量度再優化。工作流程方面，Git 管理程式與輸入檔、腳本自動化前後處理、容器或環境檔鎖定軟件版本，三者合起來使結果可重現、可審計、可交接。

At the execution level, HPC fundamentals include understanding queue systems and job scheduling, estimating memory and wall-clock time, understanding MPI parallelism through domain decomposition, GPU computing through throughput thinking, and judging whether more cores are worthwhile through strong and weak scaling tests. Amdahl's law gives a hard ceiling on speedup from the serial fraction, reminding us to measure before optimising. For workflow, Git manages code and inputs, scripts automate pre- and post-processing, and containers or environment files pin software versions; together they make results reproducible, auditable and hand-over-able.

```mermaid
flowchart TD
    A[Git 版本庫 Repository] --> B[輸入檔與腳本 Inputs and scripts]
    B --> C[叢集排程 Cluster scheduling]
    C --> D[平行計算 Parallel computation]
    D --> E[原始數據 Raw data]
    E --> F[分析腳本 Analysis scripts]
    F --> G[圖表與結論 Figures and conclusions]
    G --> A
```

以下偽代碼展示一個最小但完整的工作流程骨架：參數集中管理、每步檢查守恆量、結果連同版本資訊一起存檔。它不依賴任何特定程式，重點在結構而非語法。

The pseudocode below shows a minimal but complete workflow skeleton: parameters managed centrally, conservation checked at each step, and results archived together with version information. It depends on no specific program; the point is the structure, not the syntax.

```text
params = load("params.yaml")          # all parameters in one place
assert git_working_tree_is_clean()    # record exact code version
for cutoff in [300, 400, 500, 600]:   # convergence sweep first
    result = run_simulation(params, cutoff=cutoff)
    log(cutoff, result.energy, result.forces)
choose smallest cutoff with |dE| < tolerance
production = run_simulation(params, cutoff=chosen, seed=params.seed)
check_conservation(production)        # energy drift, symmetry
archive(inputs, code_version, seed, production)
```


## 詳解 1：MD 時間步長的選擇與能量漂移診斷

問題：模擬含氫原子的有機分子，C–H 鍵伸縮振動週期約為 10 fs。時間步長應取多大？若 NVE 運行中總能量每納秒漂移 0.5%，應如何診斷？

Problem: simulating an organic molecule containing hydrogen, where the C–H bond-stretching period is about 10 fs. How large should the time step be? If total energy drifts by 0.5% per nanosecond in an NVE run, how should this be diagnosed?

解答：積分格式必須解析最快的運動，一般要求步長不超過最快振動週期的十分之一，即 $\Delta t \lesssim 1$ fs；這正是含氫體系 MD 普遍採用 1 fs 步長的原因。採用 SHAKE 等約束算法固定 C–H 鍵長後，最快運動變慢，步長可放寬至 2 fs，代價是犧牲該振動模式的物理。能量漂移 0.5%/ns 遠超可接受範圍（良好設定下應近乎機器精度量級的緩慢漂移），診斷順序是：先把步長減半看漂移是否按預期下降，再檢查截斷半徑與鄰居列表更新頻率，最後檢查力場參數是否有不連續的切換函數。

Solution: the integrator must resolve the fastest motion, generally requiring a step no larger than one tenth of the fastest vibrational period, i.e. $\Delta t \lesssim 1$ fs; this is exactly why MD of hydrogen-containing systems commonly uses a 1 fs step. With constraint algorithms such as SHAKE fixing C–H bond lengths, the fastest motion slows and the step can relax to 2 fs, at the cost of sacrificing that vibrational mode's physics. Energy drift of 0.5%/ns is far beyond acceptable (a good setup drifts only very slowly), and the diagnostic order is: first halve the step and see whether drift falls as expected, then check cutoff radius and neighbour-list update frequency, and finally check whether the force field has discontinuous switching functions.

## 詳解 2：Monte Carlo 誤差與有效樣本數

問題：MC 運行 $10^6$ 步，量測量標準差 $\sigma_A = 2.0$，自關聯時間 $\tau = 50$ 步。平均值的統計誤差是多少？若忽略自關聯會低估多少倍？

Problem: an MC run of $10^6$ steps measures a quantity with standard deviation $\sigma_A = 2.0$ and autocorrelation time $\tau = 50$ steps. What is the statistical error of the mean, and by what factor is it underestimated if autocorrelation is ignored?

解答：有效獨立樣本數 $N_{\mathrm{eff}} \approx N/(2\tau) = 10^6/100 = 10^4$，故誤差 $\sigma_{\langle A\rangle} = \sigma_A/\sqrt{N_{\mathrm{eff}}} = 2.0/100 = 0.02$。若天真地用總步數，誤差會算成 $2.0/1000 = 0.002$，低估了十倍。這說明報告 MC 或 MD 平均值時必須同時報告自關聯時間或分塊平均的結果，否則誤差棒只是裝飾；延長運行十倍只把誤差降至約三分之一，這是 $1/\sqrt{N}$ 規律的殘酷之處。

Solution: the effective number of independent samples is $N_{\mathrm{eff}} \approx N/(2\tau) = 10^6/100 = 10^4$, so the error is $\sigma_{\langle A\rangle} = \sigma_A/\sqrt{N_{\mathrm{eff}}} = 2.0/100 = 0.02$. Naively using the total step count gives $2.0/1000 = 0.002$, an underestimate by a factor of ten. This shows that reporting MC or MD averages must include the autocorrelation time or block-averaging results, otherwise error bars are decoration; running ten times longer only reduces the error to about one third, which is the cruelty of the $1/\sqrt{N}$ law.

## 詳解 3：DFT 收斂測試的設計

問題：計算矽的晶格常數，要求總能收斂至 1 meV/atom 以內。如何設計截斷能與 k 點的收斂測試？

Problem: computing the lattice constant of silicon with total energy converged to within 1 meV/atom. How should convergence tests over cutoff energy and k-points be designed?

解答：做法是二維掃描而非逐一調整：固定一組較密的 k 點網格，掃描截斷能（如 300–700 eV），找到總能變化小於 1 meV/atom 的最小截斷；再固定該截斷，掃描 k 點密度（如 $4^3$ 至 $12^3$），同樣找最小可用網格；最後在選定參數附近做一次交叉驗證，確認兩者誤差不互相掩蓋。還要注意晶格常數由能量對體積的極小值決定，力的收斂通常比能量更嚴苛，應以應力或力的收斂為準來定參數，並在論文中寫明標準。

Solution: the approach is a two-dimensional scan rather than one-at-a-time tuning: fix a fairly dense k-point mesh and scan cutoff energy (say 300–700 eV) to find the smallest cutoff where total energy changes by less than 1 meV/atom; then fix that cutoff and scan k-point density (say $4^3$ to $12^3$) for the smallest usable mesh; finally cross-check near the chosen parameters to confirm the two errors do not mask each other. Note also that the lattice constant comes from the energy minimum versus volume and forces usually converge more strictly than energies, so parameters should be set by stress or force convergence, with the criteria stated in the paper.

## 詳解 4：擴散係數由均方位移提取

問題：MD 軌跡中粒子在 1 ns 內均方位移達到 $6\ \mathrm{nm}^2$，且 MSD 對時間呈線性。估計擴散係數，並說明提取時要注意甚麼。

Problem: in an MD trajectory the mean squared displacement reaches $6\ \mathrm{nm}^2$ in 1 ns and grows linearly with time. Estimate the diffusion coefficient and state what to watch for when extracting it.

解答：三維 Einstein 關係給出 $\langle |\Delta\mathbf{r}|^2 \rangle = 6Dt$，故 $D = 6\ \mathrm{nm}^2/(6 \times 1\ \mathrm{ns}) = 1\ \mathrm{nm}^2/\mathrm{ns} = 10^{-9}\ \mathrm{m}^2/\mathrm{s}$，與室溫液體中典型小分子的量級一致。提取時要避開短時間的彈道區（MSD 正比於 $t^2$）與長時間統計噪聲大的尾段，取中間線性段擬合；同時要用多個時間原點平均以降低噪聲，並檢查盒子尺寸對 $D$ 的有限尺寸修正。

Solution: the three-dimensional Einstein relation gives $\langle |\Delta\mathbf{r}|^2 \rangle = 6Dt$, so $D = 6\ \mathrm{nm}^2/(6 \times 1\ \mathrm{ns}) = 1\ \mathrm{nm}^2/\mathrm{ns} = 10^{-9}\ \mathrm{m}^2/\mathrm{s}$, consistent with typical small molecules in room-temperature liquids. Extraction should avoid the short-time ballistic regime (MSD proportional to $t^2$) and the noisy long-time tail, fitting the intermediate linear portion; multiple time origins should be averaged to reduce noise, and finite-size corrections to $D$ from the box dimensions should be checked.

## 詳解 5：有限元網格收斂與外推

問題：FEM 計算某結構的最大應力，網格尺寸 $h$、$h/2$、$h/4$ 分別給出 120、132、135 MPa。估計收斂階與外推極限。

Problem: an FEM calculation of maximum stress in a structure gives 120, 132 and 135 MPa for mesh sizes $h$, $h/2$ and $h/4$. Estimate the convergence order and the extrapolated limit.

解答：相鄰差值為 $132-120=12$ 與 $135-132=3$，比值為 4，顯示誤差正比於 $h^2$（二階收斂），因為網格減半使誤差變為四分之一。Richardson 外推給出極限約 $135 + 3/(4-1) = 136$ MPa，即最細網格的結果仍低估約 1 MPa（約 0.7%）。若工程容差為 1%，$h/4$ 網格已足夠；若要 0.1%，則需再加密一級或改用高階單元。這種三點外推是 FEM 報告中應有的標準動作，而非只報單一網格的數字。

Solution: successive differences are $132-120=12$ and $135-132=3$, a ratio of 4, showing error proportional to $h^2$ (second-order convergence), since halving the mesh quarters the error. Richardson extrapolation gives a limit of about $135 + 3/(4-1) = 136$ MPa, so even the finest mesh underestimates by about 1 MPa (roughly 0.7%). If the engineering tolerance is 1%, the $h/4$ mesh suffices; for 0.1%, another refinement level or higher-order elements are needed. This three-point extrapolation should be standard practice in FEM reports, rather than quoting a single mesh's number.


## 詳解 6：Metropolis 接受率的計算

問題：溫度 300 K 時，一個試探步使能量上升 $\Delta E = 0.05$ eV。接受機率是多少？若溫度升至 600 K 又如何？

Problem: at 300 K a trial move raises the energy by $\Delta E = 0.05$ eV. What is the acceptance probability, and what happens at 600 K?

解答：$k_{\mathrm{B}}T$ 在 300 K 約為 0.0259 eV，故 $P_{\mathrm{acc}} = \exp(-0.05/0.0259) = \exp(-1.93) \approx 0.145$，即約 14.5% 的機率接受這個上坡步。600 K 時 $k_{\mathrm{B}}T \approx 0.0517$ eV，接受率升至 $\exp(-0.967) \approx 0.38$。這正是模擬退火與平行回火的原理：高溫下系統容易跨越能壘探索構型空間，低溫下則精細採樣低能區；接受率過低（小於約 10%）或過高（大於約 60%）都表示試探步大小需要調整。

Solution: $k_{\mathrm{B}}T$ at 300 K is about 0.0259 eV, so $P_{\mathrm{acc}} = \exp(-0.05/0.0259) = \exp(-1.93) \approx 0.145$, roughly a 14.5% chance of accepting this uphill move. At 600 K, $k_{\mathrm{B}}T \approx 0.0517$ eV and acceptance rises to $\exp(-0.967) \approx 0.38$. This is the principle behind simulated annealing and parallel tempering: at high temperature the system crosses barriers easily to explore configuration space, while at low temperature it samples low-energy regions finely; acceptance that is too low (below about 10%) or too high (above about 60%) signals that the trial-move size needs adjustment.

## 詳解 7：HPC 擴展性與 Amdahl 定律

問題：一個程式有 5% 的串行部分。用 100 個核心時理論加速比上限是多少？實際量得 12 倍，應如何解讀？

Problem: a program has a 5% serial fraction. What is the theoretical speedup ceiling on 100 cores, and how should a measured speedup of 12 be interpreted?

解答：Amdahl 定律給出加速比 $S = 1/(0.05 + 0.95/100) = 1/0.0595 \approx 16.8$，即使核心數無限大也封頂於 20 倍。實測 12 倍低於上限，差距來自通訊開銷、負載不平衡與記憶體頻寬競爭；擴展效率為 $12/100 = 12\%$，在這個規模已相當浪費。正確的決策不是盲目加核心，而是先剖析串行部分與通訊熱點，或改用弱擴展思維——用更多核心算更大的系統而非同一個系統。

Solution: Amdahl's law gives speedup $S = 1/(0.05 + 0.95/100) = 1/0.0595 \approx 16.8$, capped at 20 even with infinitely many cores. The measured 12 falls short of the ceiling because of communication overhead, load imbalance and memory-bandwidth contention; parallel efficiency is $12/100 = 12\%$, already quite wasteful at this scale. The right decision is not blindly adding cores but profiling the serial fraction and communication hotspots, or switching to weak-scaling thinking — using more cores for a bigger system rather than the same system.

## 詳解 8：週期性盒子的有限尺寸效應

問題：模擬邊長 3 nm 的水盒子，截斷半徑取 1.4 nm。這個設定有甚麼問題？如何檢查有限尺寸效應？

Problem: a water box of side 3 nm is simulated with a cutoff radius of 1.4 nm. What is wrong with this setup, and how are finite-size effects checked?

解答：最小影像約定要求截斷半徑不超過盒子邊長的一半，即 1.5 nm，1.4 nm 雖然勉強合規，但粒子與自身影像的距離僅 3 nm，長程靜電與結構關聯仍會感受到人為週期性，介電常數、擴散係數等量尤其敏感。檢查方法是做一系列盒子尺寸（例如 3、4、5、6 nm），把目標量對 $1/L$ 作圖並外推到無限大；若外推修正大於統計誤差，報告時必須交代。長程靜電應使用 Ewald 類方法而非單純截斷，否則誤差與盒子尺寸糾纏不清。

Solution: the minimum-image convention requires the cutoff not to exceed half the box side, here 1.5 nm; 1.4 nm barely complies, but a particle sits only 3 nm from its own image, so long-range electrostatics and structural correlations still feel the artificial periodicity, with dielectric constants and diffusion coefficients especially sensitive. The check is a series of box sizes (for example 3, 4, 5 and 6 nm), plotting the target quantity against $1/L$ and extrapolating to infinite size; if the extrapolation correction exceeds statistical error it must be reported. Long-range electrostatics should use Ewald-type methods rather than plain truncation, otherwise errors become entangled with box size.

## 詳解 9：驗證與確認的分辨

問題：某團隊的 FEM 程式通過了所有解析解對比測試，但預測的器件溫度與實驗差 30 K。這是驗證失敗還是確認失敗？下一步做甚麼？

Problem: a team's FEM code passes every comparison against analytic solutions, yet its predicted device temperature differs from experiment by 30 K. Is this a verification or a validation failure, and what comes next?

解答：程式正確求解了方程，這是驗證通過；方程未能描述現實，這是確認失敗。下一步不是加密網格（那只會更精確地解錯方程），而是審查模型假設：熱導率是否用了錯誤溫度下的數值、邊界條件是否忽略了輻射與對流、界面熱阻是否被漏掉、幾何是否簡化過度。逐項做敏感度分析，找出哪個假設能解釋 30 K 的差距，再以獨立實驗或下層尺度模擬修正該參數。這道題的教訓是：收斂測試只能保證數值正確，永遠不能保證物理正確。

Solution: the code solves the equations correctly, so verification passes; the equations fail to describe reality, so validation fails. The next step is not mesh refinement, which only solves the wrong equations more precisely, but auditing model assumptions: whether thermal conductivity was taken at the wrong temperature, whether boundary conditions ignored radiation and convection, whether interfacial thermal resistance was omitted, and whether geometry was over-simplified. Sensitivity analysis on each assumption identifies which one can explain the 30 K gap, and that parameter is then corrected using independent experiment or lower-scale simulation. The lesson is that convergence tests guarantee numerical correctness, never physical correctness.

## 詳解 10：設計一個可重現的模擬項目

問題：為一個為期三個月的材料篩選項目設計工作流程，確保任何成員都能重現任何一個結果。

Problem: design a workflow for a three-month materials-screening project ensuring any member can reproduce any result.

解答：骨架有五層。第一，程式與輸入檔全部進 Git，每次計算紀錄對應的 commit 雜湊值。第二，參數集中在單一設定檔，禁止在腳本中散落硬編碼數字。第三，環境以容器或鎖定版本的環境檔固定，程式版本寫入每個輸出檔的檔頭。第四，分析腳本與原始數據分開存放，圖表由腳本一鍵再生，永不手動改圖。第五，每個結論對應一個可執行的重現指令，並在項目結束前由另一位成員隨機抽查重跑。隨機種子必須記錄但也要意識到：不同核心數下平行歸約順序不同，浮點結果可能有微小差異，可重現的標準應是統計結論一致而非逐位元相同。

Solution: the skeleton has five layers. First, all code and inputs go into Git, with the commit hash recorded for every calculation. Second, parameters live in a single configuration file, with no hard-coded numbers scattered through scripts. Third, the environment is pinned by a container or locked environment file, and program versions are written into every output file's header. Fourth, analysis scripts are stored separately from raw data, and figures are regenerated by script at one command, never edited by hand. Fifth, every conclusion maps to an executable reproduction command, spot-checked by another member rerunning it before the project ends. Random seeds must be recorded, with the awareness that parallel reduction order varies with core count and floating-point results may differ slightly, so the reproducibility standard is consistent statistical conclusions rather than bit-for-bit identity.

## 總結與自學路線 Summary and Study Route

本課的知識地圖可以壓縮成一句話：選對尺度的方法，量化每一環近似的誤差，用守恆律與收斂測試驗證程式，用實驗確認模型，並以版本控制保存一切。MD、MC、DFT 與 FEM 不是四門孤立的技術，而是同一套科學方法在不同尺度上的化身；掌握它們之間的接口——DFT 訓練機器學習勢、MD 提供 FEM 的本構參數、MC 與 MD 互相校驗平衡性質——才是研究生階段真正的競爭力所在。

The knowledge map of this course compresses into one sentence: choose the method for the right scale, quantify the error at every link of approximation, verify the code with conservation laws and convergence tests, validate the model against experiment, and preserve everything under version control. MD, MC, DFT and FEM are not four isolated techniques but embodiments of one scientific method at different scales; mastering their interfaces — DFT training machine-learned potentials, MD supplying FEM constitutive parameters, MC and MD cross-checking equilibrium properties — is where real graduate-level competitiveness lies.

自學路線建議分三段：先以 Frenkel 與 Smit (2002) 的教材建立 MD 與 MC 的統計力學根基，並親手寫一個 Lennard-Jones 流體的小程式體會積分與抽樣；再以 Martin (2004) 入門電子結構，理解 DFT 的假設與收斂儀式；最後把一個小型項目完整走完——從問題定義、收斂測試、生產計算到可重現報告——因為模擬的專業判斷只能在完整項目中形成，無法從閱讀中獲得。

A suggested study route has three stages: first build the statistical-mechanics foundations of MD and MC from Frenkel and Smit (2002), writing a small Lennard-Jones fluid program by hand to feel integration and sampling directly; then enter electronic structure through Martin (2004), absorbing DFT's assumptions and convergence rituals; finally carry one small project through completely — problem definition, convergence tests, production runs and a reproducible report — because professional judgement in simulation forms only inside complete projects and cannot be gained from reading alone.

```mermaid
mindmap
  root((模擬工具 Simulation Tools))
    MD 分子動力學
      力場 Force fields
      系綜 Ensembles
    MC 蒙特卡洛
      細緻平衡 Detailed balance
      增強抽樣 Enhanced sampling
    DFT 密度泛函
      泛函 Functionals
      收斂 Convergence
    FEM 有限元
      弱形式 Weak form
      網格 Mesh
    實踐 Practice
      驗證 Validation
      HPC 與 Git
```

## References

- Alder, B. J., & Wainwright, T. E. (1959). Studies in molecular dynamics. I. General method. *Journal of Chemical Physics*, 31(2), 459–466.
- Courant, R. (1943). Variational methods for the solution of problems of equilibrium and vibrations. *Bulletin of the American Mathematical Society*, 49(1), 1–23.
- Frenkel, D., & Smit, B. (2002). *Understanding Molecular Simulation: From Algorithms to Applications* (2nd ed.). Academic Press.
- Hohenberg, P., & Kohn, W. (1964). Inhomogeneous electron gas. *Physical Review*, 136(3B), B864–B871.
- Kohn, W., & Sham, L. J. (1965). Self-consistent equations including exchange and correlation effects. *Physical Review*, 140(4A), A1133–A1138.
- Martin, R. M. (2004). *Electronic Structure: Basic Theory and Practical Methods*. Cambridge University Press.
- Metropolis, N., Rosenbluth, A. W., Rosenbluth, M. N., Teller, A. H., & Teller, E. (1953). Equation of state calculations by fast computing machines. *Journal of Chemical Physics*, 21(6), 1087–1092.
- Oberkampf, W. L., & Roy, C. J. (2010). *Verification and Validation in Scientific Computing*. Cambridge University Press.
- Verlet, L. (1967). Computer "experiments" on classical fluids. I. Thermodynamical properties of Lennard-Jones molecules. *Physical Review*, 159(1), 98–103.
