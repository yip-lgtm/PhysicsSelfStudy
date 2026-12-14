# Folder Overview — MSc Scientific Computing Concentration（科學計算專修概覽）

科學計算專修（Scientific Computing Concentration）是物理學碩士課程中一條以計算為核心的學習路徑，它訓練學生把物理定律、數學模型與現代計算工具結合，用模擬、數值方法與機器學習去回答單靠解析推導難以處理的問題。本頁是整個資料夾的導覽：它說明專修的定位、必修課程的組成、相關選修資料夾的位置、建議的修讀次序，以及畢業後常見的發展方向，幫助自學者在進入個別課程之前先建立全局圖像。

The Scientific Computing Concentration is a computation-centred pathway within a master's programme in physics. It trains students to combine physical laws, mathematical models, and modern computing tools, using simulation, numerical methods, and machine learning to answer questions that analytic derivation alone cannot handle. This page is the guide to the whole folder: it explains the positioning of the concentration, the composition of its required courses, where the related elective folders sit, a suggested order of study, and common directions after graduation, so that self-learners can build a global picture before entering individual courses.

本資料夾隸屬於 PhysicsSelfStudy 自學路徑，該路徑以本科、碩士到博士的進階結構組織教材。專修並非獨立學位，而是碩士階段在物理主修之內的一種聚焦方式：學生仍然需要物理學的基礎訓練，但把較多學分與專題精力投放在計算工具、高效能運算、數值方法與科學中的人工智能應用之上。理解這一點很重要，因為它決定了選課時應如何平衡物理深度與計算廣度。

This folder belongs to the PhysicsSelfStudy self-study pathway, which organises material in a progression from bachelor's through master's to doctoral level. A concentration is not a standalone degree; it is a way of focusing within the physics major at master's level. Students still need foundational training in physics, but they invest more credits and project effort in computational tools, high-performance computing, numerical methods, and applications of artificial intelligence in science. Understanding this matters, because it determines how to balance physical depth against computational breadth when choosing courses.

原資料夾說明指出，本專修聚焦於四個互相扣連的範疇：計算工具與高效能運算（HPC）、物理中的數值方法、科學中的人工智能與機器學習應用，以及大規模模擬。這四者不是四條平行線，而是一條工作鏈：數值方法把連續的物理方程轉化為離散的計算問題，計算工具與 HPC 決定這些問題能否在合理時間內求解，模擬產生數據與預測，機器學習則在數據中尋找模式、加速求解或補足模型缺失的部分。

The original folder description states that this concentration focuses on four interlocking areas: computational tools and high-performance computing (HPC), numerical methods in physics, applications of artificial intelligence and machine learning in science, and large-scale simulation. These are not four parallel tracks but one working chain: numerical methods turn continuous physical equations into discrete computational problems, tools and HPC determine whether those problems can be solved in reasonable time, simulation produces data and predictions, and machine learning finds patterns in data, accelerates solvers, or fills gaps in models.

需要先說明資料的邊界：本頁保留原說明所列的課程編號、學分與職業方向，並按資料夾中實際存在的子目錄補上相關課程的位置；但課程要求、學分計算與畢業條件屬於院校正式規章，會隨學年更新，自學者或正式學生都應以院校最新課程目錄與學系公布為準。本頁的角色是學習導覽與概念地圖，而不是行政規章的替代品，任何涉及選課資格或畢業審核的決定都不應只憑本頁作出。

The boundary of this material should be stated first. This page preserves the course codes, credits, and career directions listed in the original description, and adds the positions of related courses according to the subdirectories that actually exist in the folder. However, course requirements, credit counting, and graduation conditions are formal institutional regulations that change by academic year, and both self-learners and enrolled students should rely on the institution's latest catalogue and departmental announcements. This page is a study guide and concept map, not a substitute for administrative regulations, and no decision about enrolment eligibility or graduation audit should rest on this page alone.

## 課程結構 Course Structure

根據原說明，本專修的必修部分共九學分，由三門各三學分的課程組成：MSPY 5230 計算與模擬工具、MSPY 5240 科學中的計算方法，以及 MSPY 5250 人工智能在科學中的應用。三門課的次序本身就講述了一個故事：先掌握工具與模擬環境，再深入數值方法的原理與誤差分析，最後把機器學習方法帶入科學問題，理解它與傳統模擬的互補與張力。

According to the original description, the required part of this concentration totals nine credits, made up of three courses of three credits each: MSPY 5230 Computational and Simulation Tools, MSPY 5240 Computational Methods in Science, and MSPY 5250 Applications of Artificial Intelligence in Science. The order of the three courses itself tells a story: first master tools and the simulation environment, then go deep into the principles and error analysis of numerical methods, and finally bring machine learning methods into scientific problems, understanding their complementarity and tension with traditional simulation.

| Code | Title | Credits | 在專修中的角色 Role in the concentration |
|------|-------|---------|------------------------------------------|
| MSPY 5230 | Computational and Simulation Tools | 3 | 工具鏈、程式實踐與模擬工作流 Tools, programming practice, simulation workflow |
| MSPY 5240 | Computational Methods in Science | 3 | 數值方法、誤差與穩定性 Numerical methods, error, and stability |
| MSPY 5250 | Applications of Artificial Intelligence in Science | 3 | 機器學習在科學問題中的應用 ML applied to scientific problems |
| **Total** | **Required courses** | **9** | 三門必修課 Three required courses |

除了三門必修課之外，資料夾中還存在三個相關子目錄，分別對應機器學習與物理、貝葉斯數據分析，以及一個以 PHYS 5120 編號命名的課程資料夾。前兩者與專修主題直接相關：機器學習課程深化 MSPY 5250 的方法基礎，貝葉斯分析則補上不確定性量化與統計推斷這一環；至於 PHYS 5120，本頁只記錄其資料夾存在，具體課程名稱與定位應查閱該子目錄及正式目錄，不在此臆測。

Besides the three required courses, the folder contains three related subdirectories, corresponding respectively to machine learning and physics, Bayesian data analysis, and a course folder named by the code PHYS 5120. The first two relate directly to the concentration's themes: the machine learning course deepens the methodological foundation of MSPY 5250, while Bayesian analysis supplies the missing piece of uncertainty quantification and statistical inference. As for PHYS 5120, this page only records that the folder exists; its exact course title and positioning should be checked in that subdirectory and the official catalogue, and will not be guessed here.

| Folder | 主題 Theme | 與專修的關係 Relation to the concentration |
|--------|-----------|--------------------------------------------|
| MSPY_5230_Computational_Simulation_Tools | 計算與模擬工具 | 必修 Required |
| MSPY_5240_Computational_Methods_Science | 科學計算方法 | 必修 Required |
| MSPY_5250_AI_in_Science | 人工智能在科學中的應用 | 必修 Required |
| MSPY_5310_Machine_Learning_Physics | 機器學習與物理 | 相關深化 Related deepening |
| MSPY_5510_Bayesian_Data_Analysis | 貝葉斯數據分析 | 相關深化 Related deepening |
| PHYS_5120 | 見子目錄 See subdirectory | 相關資料夾 Related folder |

把六個資料夾放在一起看，可以看出專修的知識版圖有三層：底層是工具與程式能力，中層是數值方法與統計推斷，上層是面向具體科學問題的模擬與人工智能應用。缺少底層，上層的方法只能停留在紙上談兵；缺少中層，工具用得再熟練也無法判斷結果是否可信；缺少上層，方法便失去與真實物理問題的聯繫。修讀次序的設計，正是為了讓三層逐層疊起。

Viewing the six folders together reveals three layers in the concentration's knowledge landscape. The bottom layer is tools and programming ability, the middle layer is numerical methods and statistical inference, and the top layer is simulation and artificial intelligence applied to concrete scientific problems. Without the bottom layer, upper methods remain armchair theory; without the middle layer, however fluent the tool use, one cannot judge whether results are trustworthy; without the top layer, methods lose contact with real physical problems. The study sequence is designed so that the three layers stack up one by one.

```mermaid
flowchart TD
    A["物理基礎 Physics foundations"] --> B["MSPY 5230 工具與模擬 Tools and simulation"]
    B --> C["MSPY 5240 數值方法 Numerical methods"]
    C --> D["MSPY 5250 AI 在科學中的應用 AI in science"]
    C --> E["MSPY 5510 貝葉斯分析 Bayesian analysis"]
    D --> F["MSPY 5310 機器學習與物理 ML and physics"]
    E --> G["專題與研究 Project and research"]
    F --> G
    D --> G
```

## 雙語關鍵概念表 Bilingual Key Concepts

下表彙集本專修反覆出現的核心概念，每行給出中文名稱、英文名稱與一句定義。自學者在閱讀個別課程時若遇到陌生術語，可先回到此表定位概念所屬的層次，再決定需要補讀哪一門課的哪一部分；表中的定義力求精確但簡短，完整的推導與例子應在各課程檔案中尋找。

The table below collects the core concepts that recur throughout this concentration, with a Chinese name, an English name, and a one-sentence definition in each row. When self-learners meet an unfamiliar term in an individual course, they can return to this table to locate which layer the concept belongs to, then decide which part of which course to read. The definitions aim to be precise but brief; full derivations and examples belong in the individual course files.

| 中文概念 | English concept | 定義 Definition |
|----------|-----------------|-----------------|
| 科學計算 | Scientific computing | 用計算方法求解科學與工程中的數學模型 Solving mathematical models in science and engineering by computation |
| 數值方法 | Numerical method | 以有限步算術運算近似連續問題的算法 Algorithms approximating continuous problems with finitely many arithmetic steps |
| 離散化 | Discretisation | 把連續變量換成網格或基底上的有限自由度 Replacing continuous variables by finite degrees of freedom on a grid or basis |
| 截斷誤差 | Truncation error | 離散化近似本身引入的誤差 Error introduced by the discretisation approximation itself |
| 舍入誤差 | Round-off error | 有限精度浮點運算累積的誤差 Error accumulated from finite-precision floating-point arithmetic |
| 收斂階 | Order of convergence | 誤差隨步長縮小而下降的速率 Rate at which error falls as step size shrinks |
| 穩定性 | Stability | 擾動在計算過程中不被無界放大的性質 Property that perturbations are not amplified without bound during computation |
| 條件數 | Condition number | 問題對輸入擾動敏感程度的度量 Measure of a problem's sensitivity to input perturbations |
| 高效能運算 | High-performance computing | 以並行與專用硬件加速大規模計算 Accelerating large computations with parallelism and specialised hardware |
| 並行加速比 | Parallel speedup | 並行執行時間相對串行執行時間的縮短倍數 Factor by which parallel execution shortens serial execution time |
| 分子動力學 | Molecular dynamics | 數值積分原子運動方程以模擬材料與流體 Numerically integrating atomic equations of motion to simulate materials and fluids |
| 蒙特卡洛方法 | Monte Carlo method | 以隨機抽樣估計積分或期望值 Estimating integrals or expectations by random sampling |
| 馬爾可夫鏈蒙特卡洛 | Markov chain Monte Carlo | 構造馬爾可夫鏈以抽樣複雜分佈 Constructing a Markov chain to sample from a complex distribution |
| 貝葉斯推斷 | Bayesian inference | 以先驗與似然更新參數的後驗分佈 Updating a posterior distribution for parameters from prior and likelihood |
| 先驗與後驗 | Prior and posterior | 看數據前與看數據後的參數信念分佈 Belief distributions for parameters before and after seeing data |
| 不確定性量化 | Uncertainty quantification | 系統評估預測中各來源不確定性的學科 Systematic assessment of uncertainty sources in predictions |
| 密度泛函理論 | Density functional theory | 以電子密度為基本變量的量子多體方法 Quantum many-body method using electron density as the basic variable |
| 代理模型 | Surrogate model | 以廉價模型近似昂貴模擬的映射 Cheap model approximating an expensive simulation mapping |
| 物理信息神經網絡 | Physics-informed neural network | 把微分方程殘差寫入損失函數的神經網絡 Neural network with differential-equation residuals in its loss |
| 監督學習 | Supervised learning | 由標籤數據學習輸入到輸出的映射 Learning an input-output mapping from labelled data |
| 過擬合 | Overfitting | 模型記住噪聲而損害泛化能力的現象 Model memorising noise at the expense of generalisation |
| 驗證與確認 | Verification and validation | 確認方程解對了與確認解的是正確方程 Checking that equations are solved right and that the right equations are solved |
| 可重現性 | Reproducibility | 他人能以相同數據與代碼得到相同結果 Others obtaining the same results from the same data and code |
| 版本控制 | Version control | 追蹤代碼與文件變更歷史的系統 System tracking the change history of code and files |
| 能量材料 | Energy materials | 用於電池、催化與能源轉換的功能材料 Functional materials for batteries, catalysis, and energy conversion |
| 基準測試 | Benchmarking | 以標準問題比較方法精度與成本 Comparing method accuracy and cost on standard problems |
| 計算複雜度 | Computational complexity | 資源需求隨問題規模增長的規律 How resource needs grow with problem size |
| 數據同化 | Data assimilation | 把觀測數據融入模型狀態估計的過程 Incorporating observational data into model state estimation |

概念表的作用不只是查詞，更是提醒學生每個術語背後都連著一組判斷：談收斂階時要同時談誤差常數，談加速比時要同時談並行效率與通訊成本，談後驗分佈時要同時談先驗的合理性與抽樣診斷。科學計算的專業能力，很大程度上就是在這些成對出現的概念之間作出有依據的取捨，而不是孤立地背誦定義。

The concept table is not merely a glossary; it reminds students that every term is tied to a set of judgements. Discussing order of convergence requires also discussing the error constant; discussing speedup requires parallel efficiency and communication cost; discussing a posterior distribution requires the reasonableness of the prior and sampling diagnostics. Professional competence in scientific computing largely consists of making justified trade-offs among such paired concepts, rather than memorising definitions in isolation.

## 五個核心心智模型 Five Core Mental Models

心智模型是專家在面對新問題時自動調用的思考框架。以下五個心智模型貫穿本專修的全部課程：它們分別處理近似、誤差、規模、推斷與工作流。學生若能在每個專題開始前先用這五個框架自問一遍，選方法、定參數與解讀結果時便不容易迷失方向。

Mental models are the thinking frameworks experts invoke automatically when facing new problems. The five mental models below run through every course in this concentration, dealing respectively with approximation, error, scale, inference, and workflow. If students interrogate themselves with these five frameworks before each project, they are far less likely to lose direction when choosing methods, setting parameters, and interpreting results.

### 心智模型一：一切計算皆近似 Mental Model 1: All Computation Is Approximation

第一個心智模型是：計算機給出的從來不是物理現實本身，而是一串近似的結果。物理模型先把現實簡化為方程，離散化再把方程簡化為有限自由度，浮點運算最後把實數簡化為有限精度表示。每一層近似都有其適用範圍與代價，專業判斷就是清楚知道自己在哪一層付出了什麼，並確認總代價小於問題所容許的容差。

The first mental model is this: a computer never delivers physical reality itself, but the result of a chain of approximations. The physical model first simplifies reality into equations, discretisation then simplifies equations into finite degrees of freedom, and floating-point arithmetic finally simplifies real numbers into finite-precision representations. Each layer of approximation has its domain of validity and its price, and professional judgement means knowing clearly what was paid at each layer and confirming that the total price is below the tolerance the problem allows.

這個模型直接改變提問方式。面對一個模擬結果，初學者問「答案是多少」，受過訓練的人問「在什麼網格、什麼時間步、什麼邊界條件與什麼模型假設之下，答案是多少；改變其中任何一項，答案移動多少」。後一種提問把結果從一個孤立數字變成一個帶條件的陳述，這正是科學計算與普通編程最根本的區別之一。

This model directly changes how questions are asked. Facing a simulation result, a beginner asks "what is the answer", while a trained person asks "under what grid, what time step, what boundary conditions, and what model assumptions is this the answer, and how far does it move when any of these changes". The second kind of question turns a result from an isolated number into a conditional statement, which is one of the most fundamental differences between scientific computing and ordinary programming.

### 心智模型二：誤差預算 Mental Model 2: The Error Budget

第二個心智模型把總誤差看成一份預算：模型誤差、離散化誤差、迭代求解誤差、統計抽樣誤差與舍入誤差各佔一格，總和必須小於目標精度。預算觀念的價值在於指出瓶頸所在——若模型誤差已經佔據九成預算，再加密網格也無濟於事；若抽樣誤差主導，延長模擬時間比改進算法更有效。沒有預算觀念的優化，往往在最不重要的環節上花最多的力氣。

The second mental model treats total error as a budget: model error, discretisation error, iterative solver error, statistical sampling error, and round-off error each occupy a line item, and their sum must stay below the target accuracy. The value of the budget view is that it locates the bottleneck. If model error already consumes ninety percent of the budget, refining the grid further is pointless; if sampling error dominates, running the simulation longer beats improving the algorithm. Optimisation without a budget view usually spends the most effort on the least important link.

誤差預算也解釋了為什麼收斂研究是模擬工作的基本功：系統地改變步長或網格並觀察結果的變化，是把離散化誤差從未知變成可估計量的唯一可靠途徑。Richardson 外推等技巧更進一步利用誤差的漸近結構來提高精度，但其前提同樣是先確認計算已進入漸近區間，否則外推只會放大噪聲。

The error budget also explains why convergence studies are a basic skill of simulation work: systematically varying step size or grid and observing how results change is the only reliable way to turn discretisation error from an unknown into an estimable quantity. Techniques such as Richardson extrapolation go further, exploiting the asymptotic structure of error to raise accuracy, but their precondition is likewise confirming that the computation has entered the asymptotic regime; otherwise extrapolation merely amplifies noise.

### 心智模型三：規模決定方法 Mental Model 3: Scale Decides the Method

第三個心智模型強調規模：問題的自由度數目、時間跨度與數據量，決定了哪些方法可行、哪些只是理論上正確。直接求解稠密線性系統的成本隨規模三次方增長，粒子模擬的力計算若不作截斷或樹狀近似便隨粒子數平方增長；這些增長律不是實現細節，而是選擇算法之前就必須面對的硬約束。

The third mental model emphasises scale: the number of degrees of freedom, the time span, and the data volume of a problem decide which methods are feasible and which are merely correct in theory. Directly solving a dense linear system costs cubically in problem size, and force computation in particle simulation grows quadratically in particle number without cutoffs or tree approximations. These growth laws are not implementation details but hard constraints that must be faced before choosing an algorithm.

規模觀念也連接高效能運算：並行化不是把同一份工作簡單切開，通訊、負載平衡與記憶體帶寬都會侵蝕加速比。當問題規模小到通訊成本主導時，增加處理器反而變慢；當規模大到單機記憶體放不下時，分佈式設計從優化選項變成入場門票。判斷自己處於哪個區間，是 HPC 實踐的核心技能。

The scale view also connects to high-performance computing: parallelisation is not simply slicing the same work into pieces, because communication, load balance, and memory bandwidth all erode speedup. When a problem is so small that communication dominates, adding processors makes it slower; when it is so large that single-machine memory cannot hold it, distributed design changes from an optimisation option into an entry ticket. Judging which regime one is in is a core HPC skill.

### 心智模型四：推斷而非斷言 Mental Model 4: Inference, Not Assertion

第四個心智模型來自貝葉斯分析與不確定性量化：科學計算的產出不應是一個斬釘截鐵的數字，而應是一個帶不確定性的推斷。參數有先驗分佈，數據通過似然更新信念，預測因此自然帶有可信區間。這個框架迫使研究者把「我假設了什麼」寫在明處，也讓決策者能按風險而非按點估計行事。

The fourth mental model comes from Bayesian analysis and uncertainty quantification: the output of scientific computing should not be a categorical number but an inference carrying uncertainty. Parameters have prior distributions, data update beliefs through the likelihood, and predictions therefore naturally come with credible intervals. This framework forces researchers to write "what I assumed" in plain sight, and lets decision-makers act on risk rather than on point estimates.

推斷觀念同樣適用於機器學習模型：一個在訓練集上表現優異的代理模型，若沒有在分佈外數據上的誤差評估，便只是一個未經審核的斷言。把驗證集設計、交叉驗證與不確定性估計視為建模的一部分而非事後補綴，是這個心智模型對人工智能應用的直接要求。

The inference view applies equally to machine learning models: a surrogate model that performs excellently on its training set, without error assessment on out-of-distribution data, is merely an unaudited assertion. Treating validation-set design, cross-validation, and uncertainty estimation as part of modelling rather than afterthoughts is this mental model's direct demand on artificial intelligence applications.

### 心智模型五：工作流即產品 Mental Model 5: The Workflow Is the Product

第五個心智模型把可重現的工作流視為與結果同等重要的產品。版本控制、自動化測試、參數記錄、隨機種子管理與環境封裝，決定了三個月後的自己或合作者能否重現今天的圖表。研究軟件工程的興起正說明，科學界越來越把這類實踐視為研究質量的一部分，而不是可有可無的衛生習慣。

The fifth mental model treats a reproducible workflow as a product equal in importance to the results. Version control, automated testing, parameter logging, random-seed management, and environment packaging decide whether one's future self, three months later, or a collaborator can reproduce today's figure. The rise of research software engineering shows that the scientific community increasingly regards such practices as part of research quality, not optional hygiene.

這個模型對職業發展也有直接含義：無論是研究實驗室、工業界的 HPC 團隊還是量化金融，僱主看重的都不只是「會寫某種語言」，而是能交付可維護、可驗證、可擴展的計算系統。專修課程中的專題若按工作流標準完成，本身就是求職時最有說服力的作品集材料。

This model also has direct implications for careers. Whether in research laboratories, industrial HPC teams, or quantitative finance, employers value not merely "knowing a language" but the ability to deliver maintainable, verifiable, and scalable computational systems. Concentration projects completed to workflow standards become, in themselves, the most persuasive portfolio material when applying for jobs.

```mermaid
mindmap
  root((科學計算 Scientific Computing))
    近似 Approximation
      物理模型 Physical model
      離散化 Discretisation
      浮點精度 Floating point
    誤差預算 Error budget
      截斷誤差 Truncation
      抽樣誤差 Sampling
      舍入誤差 Round-off
    規模 Scale
      複雜度 Complexity
      並行 Parallelism
      記憶體 Memory
    推斷 Inference
      先驗 Prior
      後驗 Posterior
      不確定性 Uncertainty
    工作流 Workflow
      版本控制 Version control
      測試 Testing
      可重現性 Reproducibility
```

五個心智模型合起來構成一張檢查清單：近似是否清楚、誤差預算是否分配、規模是否可行、推斷是否帶不確定性、工作流是否可重現。任何一個環節答不上來，結果的可信度就打折扣。後文的三個根本分歧、十個深度問題與五個深度探討，都是這張清單在不同情境下的展開。

Together the five mental models form a checklist: is the approximation clear, is the error budget allocated, is the scale feasible, does the inference carry uncertainty, and is the workflow reproducible? If any item cannot be answered, the credibility of the result is discounted. The three fundamental disagreements, ten deep questions, and five deep dives that follow are all unfoldings of this checklist in different situations.

## 三個根本分歧 Three Fundamental Disagreements

專修領域內存在若干長期爭論，它們不是術語之爭，而是關於證據標準與方法優先次序的真分歧。以下三個根本分歧各陳述雙方最強的論證；學生應理解雙方各自在什麼條件下成立，而不是急於選邊，因為成熟的實踐往往是按問題性質在兩端之間移動。

Several long-running debates exist within this field. They are not disputes about terminology but genuine disagreements about standards of evidence and methodological priorities. The three fundamental disagreements below each state the strongest argument on both sides. Students should understand the conditions under which each side holds, rather than rushing to pick a camp, because mature practice usually moves between the two ends according to the nature of the problem.

### 根本分歧一：物理模型優先還是數據驅動優先 Disagreement 1: Physics-First versus Data-Driven

主張物理模型優先的一方認為，科學理解的核心是可解釋的機制：方程編碼了守恆律、對稱性與因果結構，因此在數據稀少或需要外推到未見區間時，物理模型仍然可靠。數據驅動方法在訓練分佈之外行為不可預測，把它當作黑箱替代物理定律，等於放棄了科學最寶貴的泛化能力；歷史上多次「擬合優異、預測失敗」的案例正源於此。

The physics-first side argues that the core of scientific understanding is interpretable mechanism: equations encode conservation laws, symmetries, and causal structure, so physical models remain reliable when data are scarce or extrapolation to unseen regimes is required. Data-driven methods behave unpredictably outside their training distribution, and using them as black-box replacements for physical laws abandons science's most valuable generalisation ability; many historical cases of "excellent fit, failed prediction" arose exactly this way.

主張數據驅動優先的一方反駁說，許多真實系統的方程要麼未知、要麼複雜到無法直接求解，例如湍流封閉、材料性質與生物分子相互作用。此時堅持純物理模型等於堅持一個已知錯誤的簡化，而機器學習能從高保真模擬或實驗數據中學到有效規律，在插值區間內以低得多的成本給出更準的預測；拒絕使用它不是嚴謹，而是浪費證據。

The data-driven side replies that for many real systems the equations are either unknown or too complex to solve directly, as with turbulence closure, material properties, and biomolecular interactions. Insisting on a pure physical model then means insisting on a known-wrong simplification, whereas machine learning can learn effective regularities from high-fidelity simulation or experimental data and deliver more accurate predictions at far lower cost within the interpolation regime. Refusing to use it is not rigour but a waste of evidence.

兩方的最強論證其實指向同一結論：混合方法——把物理約束寫入學習架構或損失函數，同時讓數據修正模型缺失的部分——通常優於任何一端。分歧的真正價值在於迫使實踐者明言：我的方法在什麼區間內可信，區間之外靠什麼保證。答不出這句話的方法，無論屬於哪一派都不應被信任。

The strongest arguments of both sides actually point to the same conclusion: hybrid methods, which write physical constraints into the learning architecture or loss function while letting data correct the model's missing parts, usually outperform either extreme. The real value of the disagreement is that it forces practitioners to state plainly in what regime their method is trustworthy, and what guarantees apply outside that regime. A method that cannot answer that sentence deserves no trust, whichever camp it belongs to.

### 根本分歧二：高保真模擬還是快速代理模型 Disagreement 2: High-Fidelity Simulation versus Fast Surrogates

高保真一方主張，科學結論應建立在盡可能接近第一性原理的計算之上：加密網格、減小時間步、使用更精確的電子結構方法，每一步都讓結果更接近物理真實。代理模型再快，也只是對某個既有模型的近似，它的誤差疊加在原模型誤差之上，且在參數空間邊緣往往悄無聲息地失效；用速度換取不可見的風險，在安全攸關的應用中不可接受。

The high-fidelity side holds that scientific conclusions should rest on computation as close to first principles as possible: refining grids, shrinking time steps, and using more accurate electronic-structure methods each move results closer to physical truth. However fast a surrogate model is, it only approximates some existing model, its error stacks on top of the original model error, and it often fails silently at the edges of parameter space. Trading speed for invisible risk is unacceptable in safety-critical applications.

代理模型一方則指出，許多決策問題本質上需要成千上萬次評估：參數掃描、不確定性傳播、優化與即時控制都等不起每次數小時的高保真計算。在這些情境下，「不用代理模型」並不意味著「用高保真」，而是意味著「不做分析、憑直覺決策」。一個誤差被量化、適用域被標明的代理模型，遠勝於沒有量化依據的猜測。

The surrogate side points out that many decision problems inherently need tens of thousands of evaluations: parameter sweeps, uncertainty propagation, optimisation, and real-time control cannot wait hours for each high-fidelity computation. In these situations, "not using a surrogate" does not mean "using high fidelity"; it means "doing no analysis and deciding by intuition". A surrogate whose error is quantified and whose domain of applicability is marked is far better than a guess with no quantitative basis.

實踐中的裁決通常是多保真度策略：以大量低保真或代理評估探索參數空間，再以少量高保真計算校準與驗證關鍵區域。爭論雙方若被迫給出誤差預算與決策時限，往往會發現彼此的方案只是預算分配不同，而非原則對立；這正是誤差預算心智模型的用武之地。

The practical resolution is usually a multi-fidelity strategy: explore parameter space with many low-fidelity or surrogate evaluations, then calibrate and verify key regions with a small number of high-fidelity computations. When both sides are forced to state an error budget and a decision deadline, they often discover that their proposals differ only in budget allocation, not in principle. This is exactly where the error-budget mental model earns its keep.

### 根本分歧三：通用工具還是專用代碼 Disagreement 3: General Tools versus Bespoke Code

通用工具一方認為，成熟的科學計算生態——數值庫、模擬框架、機器學習平台——凝聚了成千上萬人的測試與優化，自行重寫只會引入錯誤並浪費研究時間。標準工具還帶來可比性：用同一套庫得到的结果更容易被同行複核，招聘與合作時技能也可遷移。把精力花在科學問題本身，而不是重新發明線性代數求解器，是理性的分工。

The general-tools side argues that the mature scientific computing ecosystem of numerical libraries, simulation frameworks, and machine learning platforms embodies testing and optimisation by tens of thousands of people, and rewriting it oneself only introduces errors and wastes research time. Standard tools also bring comparability: results obtained with the same libraries are easier for peers to check, and skills transfer across jobs and collaborations. Spending effort on the scientific problem itself, rather than reinventing linear algebra solvers, is rational division of labour.

專用代碼一方反駁說，通用工具的抽象往往掩蓋了對物理至關重要的細節：邊界條件的實現方式、守恆性的保持、特定幾何的網格生成，都可能在黑箱中被默默做錯。當研究問題處於方法前沿時，現成工具根本不存在，不寫專用代碼就沒有研究；而且親手實現過核心算法的人，調試與判斷結果的能力遠勝只會調用接口的人。

The bespoke-code side replies that the abstractions of general tools often hide details crucial to the physics: how boundary conditions are implemented, whether conservation is preserved, and mesh generation for specific geometries can all be silently wrong inside a black box. When a research problem sits at the methodological frontier, ready-made tools simply do not exist, and without writing bespoke code there is no research. Moreover, someone who has implemented a core algorithm by hand far surpasses a mere interface caller in debugging and judging results.

合理的立場是分層：底層用經過驗證的庫，中層用可配置的框架，頂層為問題特有的部分寫專用代碼，並為專用部分配備與已知解析解或基準問題的對照測試。分歧的教訓是，選擇工具時要問的不是「哪個更先進」，而是「哪一層的錯誤我最不能容忍、又最有能力親自驗證」。

The reasonable position is layered: use validated libraries at the bottom, configurable frameworks in the middle, and write bespoke code for the problem-specific parts at the top, equipping the bespoke parts with tests against known analytic solutions or benchmark problems. The lesson of the disagreement is that when choosing tools, the question is not "which is more advanced" but "which layer's errors can I least tolerate, and which am I best able to verify personally".

```mermaid
flowchart LR
    A["問題特性 Problem character"] --> B{"數據充足且需快速評估?<br/>Data rich, fast evaluation needed?"}
    B -->|是 Yes| C["代理模型 + 誤差量化<br/>Surrogate with quantified error"]
    B -->|否 No| D{"方程已知且可求解?<br/>Equations known and solvable?"}
    D -->|是 Yes| E["高保真模擬 High-fidelity simulation"]
    D -->|否 No| F["混合方法 Hybrid approach"]
    C --> G["驗證與不確定性評估<br/>Validation and uncertainty"]
    E --> G
    F --> G
```

## 十個深度問題 Ten Deep Questions

以下十個深度問題按學習進程排列，從選課與定位開始，經方法選擇與誤差控制，到研究倫理與職業規劃。每題先給出問題本身與思考要點，文末的十道詳解再逐一展開；建議讀者在進入個別課程前先瀏覽全部問題，並在完成每門課後回來重答，比較自己答案的變化。

The ten deep questions below are ordered by learning progression, from course selection and positioning, through method choice and error control, to research ethics and career planning. Each question first states the problem and points for thought, and the ten detailed solutions at the end expand them one by one. Readers are advised to skim all the questions before entering individual courses, and to re-answer them after each course, comparing how their answers change.

### 深度問題 1：專修與主修的邊界在哪裡 Deep Question 1: Where Is the Boundary Between Concentration and Major?

若專修只佔九學分必修，它憑什麼構成一個可辨識的專長，而不是三門互不相干的選修課？思考要點包括課程之間的先修關係、專題是否把三門課的技能整合起來，以及僱主或博士招生委員會實際用什麼證據判斷申請人的計算能力。

If the concentration comprises only nine required credits, what makes it a recognisable specialisation rather than three unrelated electives? Points to consider include prerequisite relations among the courses, whether a project integrates the skills of all three, and what evidence employers or doctoral admissions committees actually use to judge an applicant's computational ability.

### 深度問題 2：如何判斷模擬結果可信 Deep Question 2: How to Judge Whether a Simulation Result Is Trustworthy?

面對一張漂亮的模擬圖表，哪些檢查能區分真實物理與數值假象？思考要點包括收斂研究、守恆量監測、與解析極限或實驗數據的對照，以及參數敏感度分析；還要分辨驗證（方程解對了）與確認（解的是正確方程）兩個不同層次。

Facing a beautiful simulation figure, which checks distinguish real physics from numerical artefacts? Points to consider include convergence studies, monitoring conserved quantities, comparison with analytic limits or experimental data, and parameter sensitivity analysis. One must also distinguish verification, solving the equations right, from validation, solving the right equations.

### 深度問題 3：數值方法的選擇由什麼決定 Deep Question 3: What Determines the Choice of Numerical Method?

同一個微分方程可以用有限差分、有限元、譜方法或粒子方法求解，選擇的依據是什麼？思考要點包括幾何複雜度、解的光滑性、守恆性要求、剛性程度與可用的計算資源，並注意「最高階」的方法未必在給定預算下最準確。

The same differential equation can be solved by finite differences, finite elements, spectral methods, or particle methods; what should govern the choice? Points to consider include geometric complexity, smoothness of the solution, conservation requirements, stiffness, and available computational resources, noting that the highest-order method is not necessarily the most accurate under a given budget.

### 深度問題 4：機器學習何時真正優於傳統模擬 Deep Question 4: When Does Machine Learning Genuinely Beat Traditional Simulation?

在什麼條件下，訓練一個機器學習模型的總成本（數據生成、訓練、驗證）低於直接模擬的總成本，而且精度不打折？思考要點包括評估次數、參數空間維度、數據的邊際成本，以及模型在分佈外失效的風險由誰承擔。

Under what conditions is the total cost of training a machine learning model, including data generation, training, and validation, lower than the total cost of direct simulation without sacrificing accuracy? Points to consider include the number of evaluations, the dimensionality of parameter space, the marginal cost of data, and who bears the risk of out-of-distribution failure.

### 深度問題 5：先驗的選擇如何影響貝葉斯結論 Deep Question 5: How Does Prior Choice Affect Bayesian Conclusions?

貝葉斯推斷常被批評為主觀，批評在什麼程度上成立？思考要點包括先驗在數據充足與稀少時的相對影響、弱信息先驗的設計原則、先驗敏感度分析的報告方式，以及頻率學派置信區間與可信區間在解釋上的差異。

Bayesian inference is often criticised as subjective; to what extent does the criticism hold? Points to consider include the relative influence of the prior when data are abundant versus scarce, design principles for weakly informative priors, how to report prior sensitivity analysis, and the interpretive difference between frequentist confidence intervals and credible intervals.

### 深度問題 6：並行化到什麼程度才值得 Deep Question 6: How Far Is Parallelisation Worth Taking?

加速比曲線在什麼點之後不再值得投入工程時間？思考要點包括 Amdahl 定律對串行部分的懲罰、通訊與計算的比例、問題規模與處理器數目的匹配，以及把時間花在改進算法而非擴大硬件的機會成本。

Beyond what point on the speedup curve is further engineering time no longer worthwhile? Points to consider include Amdahl's law penalising the serial fraction, the ratio of communication to computation, matching problem size to processor count, and the opportunity cost of improving the algorithm instead of enlarging the hardware.

### 深度問題 7：能量材料模擬的證據鏈如何建立 Deep Question 7: How Is the Evidence Chain Built in Energy-Materials Simulation?

從密度泛函理論計算到電池性能預測，中間隔著多少層近似與尺度跨越？思考要點包括交換關聯泛函的誤差、從原子尺度到介觀尺度的粗粒化、與實驗表徵的對照方式，以及哪些預測足以支持材料篩選決策、哪些只能作定性參考。

Between a density functional theory calculation and a prediction of battery performance, how many layers of approximation and scale-bridging intervene? Points to consider include exchange-correlation functional error, coarse-graining from atomic to mesoscopic scales, how to compare with experimental characterisation, and which predictions suffice to support materials-screening decisions versus serving only as qualitative guidance.

### 深度問題 8：可重現性危機對計算科學意味著什麼 Deep Question 8: What Does the Reproducibility Crisis Mean for Computational Science?

當已發表結果無法由他人重現時，問題通常出在哪一環？思考要點包括未記錄的參數、隨機種子、軟件版本漂移、數據處理腳本缺失，以及期刊與資助機構正在推動的代碼與數據共享規範對日常工作習慣的要求。

When published results cannot be reproduced by others, where does the problem usually lie? Points to consider include unrecorded parameters, random seeds, software version drift, missing data-processing scripts, and what the code-and-data sharing norms promoted by journals and funders demand of daily work habits.

### 深度問題 9：修讀次序應如何安排 Deep Question 9: How Should the Study Sequence Be Arranged?

三門必修與兩門相關深化課的先後次序，會如何影響學習效率與專題質量？思考要點包括工具課作為入門的理由、數值方法與貝葉斯分析的互補時機、機器學習課程對線性代數與概率基礎的要求，以及專題應在哪個階段啟動才不至於淪為拼湊。

How does the ordering of the three required courses and the two related deepening courses affect learning efficiency and project quality? Points to consider include why the tools course works as an entry point, when numerical methods and Bayesian analysis complement each other, the linear algebra and probability prerequisites of machine learning, and at what stage a project should start so it does not degenerate into patchwork.

### 深度問題 10：專修如何轉化為職業資本 Deep Question 10: How Does the Concentration Convert into Career Capital?

原說明列出的六條職業路徑——計算物理學家、HPC 工程師、數據科學家、科學機器學習工程師、研究軟件工程師與博士深造——各自看重什麼證據？思考要點包括作品集的構成、開源貢獻的信號作用、領域知識與通用技能的配比，以及如何用專題成果同時服務多條路徑而不分散精力。

The six career paths listed in the original description — computational physicist, HPC engineer, data scientist, machine learning engineer for science, research software engineer, and doctoral study — each value what evidence? Points to consider include portfolio composition, the signalling role of open-source contributions, the ratio of domain knowledge to general skills, and how project outcomes can serve several paths at once without dispersing effort.

## 五個深度探討 Five Deep Dives

以下五個深度探討各選一個專修的核心場景，展示方法、誤差與決策如何交織：大規模模擬、數值方法的誤差結構、機器學習與物理的結合、貝葉斯分析的工作流，以及能量材料的計算篩選。每個探討都包含一個形式模型或流程圖，模型中的數值僅作說明之用（illustrative），不代表任何特定系統的測量結果。

The five deep dives below each select a core scenario of the concentration and show how method, error, and decision intertwine: large-scale simulation, the error structure of numerical methods, the union of machine learning with physics, the Bayesian analysis workflow, and computational screening of energy materials. Each dive contains a formal model or flowchart; numerical values in the models are illustrative only and do not represent measurements of any specific system.

### 深度探討一：大規模模擬的解剖 Deep Dive 1: Anatomy of a Large-Scale Simulation

大規模模擬的典型代表是分子動力學：給定原子間相互作用勢，數值積分牛頓方程，追蹤成千上萬乃至數百萬原子的軌跡，再由軌跡統計出擴散係數、熱導率等宏觀性質。Verlet (1967) 提出的積分格式因其時間可逆與良好的能量守恆性，至今仍是這類模擬的骨幹；時間步必須小到能分辨最快的振動，否則能量漂移會悄悄污染所有統計量。

A typical representative of large-scale simulation is molecular dynamics: given interatomic potentials, one numerically integrates Newton's equations, tracks the trajectories of tens of thousands to millions of atoms, and statistically extracts macroscopic properties such as diffusion coefficients and thermal conductivity. The integration scheme proposed by Verlet (1967), with its time reversibility and good energy conservation, remains the backbone of such simulations; the time step must be small enough to resolve the fastest vibrations, or energy drift will quietly contaminate every statistic.

下式給出速度 Verlet 格式的示意形式（illustrative formal model），其中位置、速度與加速度的更新次序保證了二階精度與辛結構。理解這條公式的重點不在記憶，而在看出誤差的來源：截斷誤差隨時間步平方下降，但總步數隨模擬時長線性增長，舍入與混沌放大則限制了單條軌跡可被信任的時間長度，因此結論必須建立在系綜統計而非單條軌跡之上。

The equation below gives the velocity Verlet scheme in illustrative form, where the update order of position, velocity, and acceleration guarantees second-order accuracy and symplectic structure. The point of understanding this formula is not memorisation but seeing the sources of error: truncation error falls with the square of the time step, yet the total number of steps grows linearly with simulated duration, while round-off and chaotic amplification limit how long a single trajectory can be trusted. Conclusions must therefore rest on ensemble statistics, not on one trajectory.

$$ \mathbf{x}(t+\Delta t) = \mathbf{x}(t) + \mathbf{v}(t)\Delta t + \tfrac{1}{2}\mathbf{a}(t)\Delta t^2, \qquad \mathbf{v}(t+\Delta t) = \mathbf{v}(t) + \tfrac{1}{2}\left[\mathbf{a}(t) + \mathbf{a}(t+\Delta t)\right]\Delta t \quad \text{(illustrative)} $$

模擬規模擴大時，力計算成為瓶頸：短程勢可用鄰居列表把成本壓到近線性，長程靜電作用則需要粒子網格 Ewald 等快速方法。並行實現還要處理空間分解與跨邊界通訊，這正是 HPC 工程師的日常。對學生而言，親手寫一個小型分子動力學程序並量測其能量漂移與擴展性，比閱讀十篇綜述更能建立對規模與誤差的直覺。

As simulation size grows, force computation becomes the bottleneck: neighbour lists reduce short-range potentials to near-linear cost, while long-range electrostatics need fast methods such as particle-mesh Ewald. Parallel implementations must also handle spatial decomposition and cross-boundary communication, which is the daily work of HPC engineers. For students, writing a small molecular dynamics program by hand and measuring its energy drift and scaling builds intuition for scale and error better than reading ten review articles.

```mermaid
sequenceDiagram
    participant U as 研究者 Researcher
    participant S as 模擬程序 Simulation code
    participant H as HPC 集群 Cluster
    participant A as 分析 Analysis
    U->>S: 設定勢函數與初始構型 Set potential and initial configuration
    S->>H: 提交並行任務 Submit parallel job
    H-->>S: 回傳軌跡 Return trajectories
    S->>A: 統計宏觀性質 Compute macroscopic properties
    A-->>U: 誤差棒與收斂報告 Error bars and convergence report
    U->>S: 調整時間步或規模 Adjust step or size
```

### 深度探討二：數值方法的誤差結構 Deep Dive 2: The Error Structure of Numerical Methods

數值方法的核心藝術是管理兩種方向相反的誤差：步長減小時截斷誤差下降，但運算次數增加使舍入誤差上升，總誤差因此呈 U 形，存在一個最優步長。下式以示意形式（illustrative）寫出總誤差作為截斷項與舍入項之和，其中階數與常數由方法與問題共同決定；這個簡單模型解釋了為什麼「步長越小越準」是錯誤的直覺。

The core art of numerical methods is managing two errors that pull in opposite directions: as step size shrinks, truncation error falls, but the growing number of operations raises round-off error, so total error is U-shaped with an optimal step size. The equation below writes total error, in illustrative form, as the sum of a truncation term and a round-off term, where order and constants are determined jointly by method and problem. This simple model explains why "smaller step, more accurate" is a false intuition.

$$ E(h) \approx C_1 h^{p} + C_2 \frac{\varepsilon}{h}, \qquad h^{*} \sim \left(\frac{C_2 \varepsilon}{p C_1}\right)^{\frac{1}{p+1}} \quad \text{(illustrative)} $$

穩定性是誤差結構的另一面：顯式格式對擴散方程有嚴格的時間步上限，超過上限擾動便指數放大，結果迅速變成無意義的振盪。隱式格式放寬了穩定性約束，卻要付出每步求解線性系統的成本。選擇格式因此是誤差、穩定性與成本三者的聯合優化，LeVeque (2002) 與 Trefethen (2000) 的著作系統展示了這種分析如何貫穿有限差分與譜方法。

Stability is the other face of error structure: explicit schemes for the diffusion equation have a strict time-step ceiling, beyond which perturbations amplify exponentially and results quickly become meaningless oscillation. Implicit schemes relax the stability constraint but pay the cost of solving a linear system at each step. Choosing a scheme is therefore a joint optimisation of error, stability, and cost, and the books by LeVeque (2002) and Trefethen (2000) show systematically how this analysis runs through finite-difference and spectral methods.

條件數則提醒我們，有些困難屬於問題本身而非算法：若輸入的微小擾動必然導致輸出的巨大變化，再穩定的算法也救不回精度，只能通過重構問題、提高數據質量或接受不確定性來應對。區分「算法不好」與「問題病態」，是數值分析訓練給學生最持久的判斷力之一。

The condition number reminds us that some difficulties belong to the problem itself, not the algorithm: if tiny input perturbations necessarily cause huge output changes, no stable algorithm can recover accuracy, and one can only reformulate the problem, improve data quality, or accept the uncertainty. Distinguishing "bad algorithm" from "ill-conditioned problem" is among the most durable judgements numerical analysis training gives students.

### 深度探討三：機器學習與物理的結合 Deep Dive 3: Uniting Machine Learning with Physics

機器學習進入科學計算有三條主要路線：以學習到的勢函數或本構關係替代昂貴的子模型、以代理模型替代整個模擬、以物理信息神經網絡直接求解微分方程。Raissi (2019) 提出的物理信息神經網絡把方程殘差與邊界條件寫入損失函數，使網絡在擬合數據的同時受物理定律約束，是第三條路線的代表作。

Machine learning enters scientific computing by three main routes: replacing expensive sub-models with learned potentials or constitutive relations, replacing whole simulations with surrogate models, and solving differential equations directly with physics-informed neural networks. The physics-informed neural network proposed by Raissi (2019), which writes equation residuals and boundary conditions into the loss function so the network is constrained by physical law while fitting data, represents the third route.

下式以示意形式（illustrative）寫出這類損失函數的結構：數據項衡量與觀測的差距，物理項衡量方程殘差，權重決定兩者的相對信任。權重選擇本身就是一個建模決定，權重過大網絡可能忽略數據，過小則退化為普通擬合；報告結果時必須同時報告權重與敏感度，否則結論無法複核。

The equation below writes the structure of such a loss function in illustrative form: the data term measures discrepancy from observations, the physics term measures equation residuals, and weights set their relative trust. Weight choice is itself a modelling decision; too large and the network may ignore data, too small and it degenerates into ordinary fitting. Reporting results requires reporting weights and sensitivity together, or the conclusions cannot be checked.

$$ \mathcal{L}(\theta) = w_{\text{data}} \sum_i \left| u_\theta(\mathbf{x}_i) - u_i^{\text{obs}} \right|^2 + w_{\text{phys}} \sum_j \left| \mathcal{N}[u_\theta](\mathbf{x}_j) \right|^2 \quad \text{(illustrative)} $$

學習型勢函數在材料與化學模擬中影響深遠：以密度泛函理論數據訓練的勢，能以接近經驗勢的速度給出接近第一性原理的精度，使大規模模擬的尺度大幅擴展。但訓練集的覆蓋範圍決定了勢的可靠域，模擬中出現訓練未見的局部環境時，誤差可能無聲放大；主動學習——偵測不確定構型、補算高保真數據、再訓練——正是為此設計的閉環。

Learned potentials have had deep impact in materials and chemistry simulation: a potential trained on density functional theory data can deliver near-first-principles accuracy at near-empirical speed, greatly expanding the reach of large-scale simulation. Yet training-set coverage determines the potential's reliable domain, and when simulation visits local environments unseen in training, error can amplify silently. Active learning — detecting uncertain configurations, computing high-fidelity data for them, and retraining — is the closed loop designed for exactly this.

結構生物學提供了數據驅動方法改變學科的著名例證：Jumper (2021) 及其團隊的 AlphaFold 以深度學習預測蛋白質結構，精度達到可與實驗方法互補的水平。這類成功同時提醒人們，其背後是數十年積累的結構數據庫與物理化學知識；把成功簡單歸因於「更大的模型」，會誤判其他領域複製此路徑的條件。

Structural biology offers a famous example of data-driven methods transforming a discipline: AlphaFold, by Jumper (2021) and collaborators, predicts protein structures with deep learning at accuracy complementing experimental methods. Such success also reminds us that behind it lie decades of accumulated structure databases and physicochemical knowledge; attributing the success simply to "bigger models" misjudges the conditions for replicating this path in other fields.

### 深度探討四：貝葉斯分析的工作流 Deep Dive 4: The Bayesian Analysis Workflow

貝葉斯分析把參數推斷寫成一條清晰的公式：後驗正比於似然乘先驗。下式為示意形式（illustrative），分母的證據項在模型比較時才成為主角。公式雖簡單，實踐的難點在於後驗通常沒有解析形式，必須靠抽樣近似；Metropolis (1953) 與 Hastings (1970) 的工作奠定了馬爾可夫鏈蒙特卡洛的基礎，使這類推斷在計算上成為可能。

Bayesian analysis writes parameter inference as one clear formula: the posterior is proportional to likelihood times prior. The equation below is illustrative in form; the evidence term in the denominator becomes the protagonist only in model comparison. The formula is simple, but the practical difficulty is that posteriors usually have no analytic form and must be approximated by sampling. The work of Metropolis (1953) and Hastings (1970) laid the foundation of Markov chain Monte Carlo, making such inference computationally possible.

$$ p(\theta \mid y) = \frac{p(y \mid \theta)\, p(\theta)}{p(y)} \propto p(y \mid \theta)\, p(\theta) \quad \text{(illustrative)} $$

現代貝葉斯工作流遠不止運行抽樣器：先以先驗預測檢查確認先驗蘊含的數據範圍合理，再擬合模型，繼而以收斂診斷檢查多條鏈是否一致，最後以後驗預測檢查確認模型能重現數據的關鍵特徵。Gelman (2013) 等人的著作把這套流程系統化，其精神是把每一步假設都變成可檢查的預測，而不是把模型當作不可質疑的黑箱。

The modern Bayesian workflow is far more than running a sampler: first prior predictive checks confirm that the prior implies a reasonable range of data, then the model is fitted, then convergence diagnostics check whether multiple chains agree, and finally posterior predictive checks confirm the model can reproduce key features of the data. The book by Gelman (2013) and co-authors systematises this process; its spirit is to turn every assumption into a checkable prediction rather than treating the model as an unquestionable black box.

在科學計算中，貝葉斯方法最有價值的場景是參數校準與不確定性傳播：把模擬器參數的後驗分佈向前傳播，得到預測的分佈而非單點，決策者因而能看到風險的全貌。當模擬器本身昂貴時，可先以代理模型近似似然計算，再以少量高保真運行修正，這又回到多保真度策略，顯示專修各門課的方法最終在真實問題中匯合。

In scientific computing, the most valuable Bayesian scenarios are parameter calibration and uncertainty propagation: propagating the posterior distribution of simulator parameters forward yields a distribution of predictions rather than a single point, so decision-makers see the full landscape of risk. When the simulator itself is expensive, a surrogate can first approximate likelihood computation, corrected by a few high-fidelity runs — returning again to multi-fidelity strategy, and showing how the methods of the concentration's courses ultimately converge on real problems.

```mermaid
stateDiagram-v2
    [*] --> 先驗檢查 PriorCheck
    先驗檢查 PriorCheck --> 模型擬合 ModelFit: 先驗合理 Prior reasonable
    先驗檢查 PriorCheck --> 先驗檢查 PriorCheck: 修訂先驗 Revise prior
    模型擬合 ModelFit --> 收斂診斷 Diagnostics
    收斂診斷 Diagnostics --> 模型擬合 ModelFit: 鏈未混合 Chains not mixed
    收斂診斷 Diagnostics --> 後驗檢查 PosteriorCheck: 診斷通過 Diagnostics pass
    後驗檢查 PosteriorCheck --> [*]: 報告推斷 Report inference
    後驗檢查 PosteriorCheck --> 模型擬合 ModelFit: 模型失配 Model misfit
```

### 深度探討五：能量材料的計算篩選 Deep Dive 5: Computational Screening of Energy Materials

能量材料——電池電極、電催化劑、儲氫材料——是科學計算最具社會影響力的應用場之一。典型篩選流程以密度泛函理論計算候選材料的形成能、電壓或吸附能等描述符，Hohenberg (1964) 與 Kohn 的工作為密度泛函理論奠基，Car (1985) 與 Parrinello 則把電子結構與分子動力學結合，開啟了第一性原理模擬的時代。

Energy materials — battery electrodes, electrocatalysts, hydrogen-storage materials — are among the most socially impactful application fields of scientific computing. A typical screening workflow uses density functional theory to compute descriptors such as formation energy, voltage, or adsorption energy for candidate materials. The work of Hohenberg (1964) and Kohn laid the foundation of density functional theory, while Car (1985) and Parrinello united electronic structure with molecular dynamics, opening the era of first-principles simulation.

下式以示意形式（illustrative）寫出篩選決策的簡化模型：候選材料的綜合評分是多個描述符的加權組合，權重反映應用場景的優先次序。這個模型提醒我們，篩選結論對權重與描述符誤差同樣敏感；只報告排名而不報告權重與不確定性，等於把價值判斷偽裝成計算結果。

The equation below writes a simplified screening-decision model in illustrative form: a candidate material's composite score is a weighted combination of descriptors, with weights reflecting the priorities of the application scenario. This model reminds us that screening conclusions are equally sensitive to weights and descriptor errors; reporting only a ranking without weights and uncertainty disguises a value judgement as a computational result.

$$ S = \sum_k w_k \, d_k, \qquad \sum_k w_k = 1, \quad w_k \ge 0 \quad \text{(illustrative)} $$

計算篩選的正確定位是縮小實驗搜索空間，而非替代實驗：計算負責把成千上萬候選壓縮到值得合成與表徵的少數，實驗負責裁決真實性能與穩定性。兩者之間的反饋——實驗失敗案例回流修正描述符與模型——決定了整個流程的長期價值。這也是為什麼材料信息學團隊通常由計算與實驗人員共同組成，而非單方主導。

The correct positioning of computational screening is to shrink the experimental search space, not replace experiment: computation compresses tens of thousands of candidates to the few worth synthesising and characterising, and experiment adjudicates real performance and stability. The feedback between them — experimental failures flowing back to correct descriptors and models — determines the long-term value of the whole process. This is why materials-informatics teams are usually composed of both computational and experimental staff, rather than led by one side.

對專修學生而言，能量材料是一個理想的綜合專題題材：它同時用到電子結構計算、分子動力學、機器學習勢函數、貝葉斯不確定性與高通量工作流管理，幾乎把六個資料夾的技能全部調動起來。選題時應控制範圍，例如只篩選一類電極材料的一個描述符，並預先寫明驗證方式，避免專題膨脹到無法完成。

For concentration students, energy materials are an ideal integrative project topic: they simultaneously use electronic-structure calculation, molecular dynamics, machine-learned potentials, Bayesian uncertainty, and high-throughput workflow management, mobilising skills from nearly all six folders. Scope should be controlled when choosing a topic — for example screening one descriptor for one class of electrode materials, with the validation method written down in advance — to avoid the project swelling beyond completion.

```mermaid
gantt
    title 專修修讀與專題節奏 Concentration study and project rhythm
    dateFormat  YYYY-MM-DD
    section 必修 Required
    MSPY 5230 工具 Tools           :a1, 2027-01-01, 90d
    MSPY 5240 數值方法 Methods      :a2, after a1, 90d
    MSPY 5250 AI 應用 AI in science :a3, after a2, 90d
    section 深化 Deepening
    MSPY 5510 貝葉斯 Bayesian       :b1, after a2, 90d
    MSPY 5310 機器學習 ML           :b2, after a3, 90d
    section 專題 Project
    綜合專題 Capstone project       :c1, after b1, 120d
```

## 修讀次序與先修準備 Sequencing and Prerequisites

建議的修讀次序是先工具、後方法、再應用：MSPY 5230 建立編程、版本控制與模擬工作流的底盤，MSPY 5240 在此底盤上講授數值方法的原理與誤差分析，MSPY 5250 隨後把機器學習帶入科學問題。貝葉斯分析適合在數值方法之後或與之並行，因為抽樣算法本身就是數值方法的一種；機器學習與物理的深化課則適合放在人工智能應用課之後，用更系統的理論回看應用經驗。

The recommended sequence is tools first, methods second, applications third: MSPY 5230 builds the base of programming, version control, and simulation workflow; MSPY 5240 teaches numerical-method principles and error analysis on that base; MSPY 5250 then brings machine learning into scientific problems. Bayesian analysis fits after or alongside numerical methods, because sampling algorithms are themselves numerical methods; the machine-learning-and-physics deepening course fits after the AI-applications course, revisiting application experience with more systematic theory.

先修準備方面，線性代數、微積分、常微分方程與概率統計是四根支柱，缺任何一根都會在專修中途顯形：不懂特徵值便不懂穩定性與主成分分析，不懂條件概率便不懂貝葉斯更新，不懂泰勒展開便不懂截斷誤差的階數。自學者應在開始前以小測驗自查，並把補強安排在對應課程之前，而不是等到跟不上時才回頭。

For prerequisite preparation, linear algebra, calculus, ordinary differential equations, and probability and statistics are the four pillars, and missing any one will surface midway through the concentration: without eigenvalues one cannot understand stability or principal component analysis, without conditional probability one cannot understand Bayesian updating, and without Taylor expansion one cannot understand truncation-error order. Self-learners should self-test before starting and schedule reinforcement before the corresponding course, not after falling behind.

編程基礎的要求是能獨立寫出結構清晰、附測試的小程序，並熟悉至少一種科學計算語言的生態。語言本身不是目的，數值庫、繪圖、數據處理與並行工具的熟練度才是；專修的工具課正是為把「會寫程式」提升為「會做計算科學」而設，學生應把課堂練習當作工作流訓練而非作業應付。

The programming requirement is the ability to independently write small, clearly structured, tested programs, and familiarity with at least one scientific computing language ecosystem. The language itself is not the goal; fluency with numerical libraries, plotting, data handling, and parallel tools is. The concentration's tools course exists precisely to elevate "can write programs" into "can do computational science", and students should treat its exercises as workflow training rather than homework to be discharged.

## 職業路徑 Career Paths

原說明列出六條職業路徑：研究實驗室的計算物理學家、國家實驗室與工業界的 HPC 工程師、量化金融與科技業的數據科學家、藥物發現與材料領域的科學機器學習工程師、研究軟件工程師，以及攻讀計算物理或科學機器學習博士。六條路徑共享同一套核心技能——建模、數值方法、編程與不確定性意識——差異在於領域知識的配比與成果的交付形式。

The original description lists six career paths: computational physicist in research laboratories, HPC engineer in national laboratories and industry, data scientist in quantitative finance and technology, machine learning engineer for science in drug discovery and materials, research software engineer, and doctoral study in computational physics or machine learning for science. The six paths share one core skill set — modelling, numerical methods, programming, and uncertainty awareness — differing in the ratio of domain knowledge and in how results are delivered.

把專修轉化為職業資本的關鍵是證據而非證書：一個可重現的專題倉庫、一份寫清誤差預算的技術報告、一次對開源項目的實質貢獻，都比成績單上的課程名稱更能說服僱主與招生委員會。學生應從第一門課起就以作品集標準保存自己的工作，包括失敗的嘗試與修正記錄，因為那正是判斷力成長的證據。

The key to converting the concentration into career capital is evidence, not certificates: a reproducible project repository, a technical report with a clear error budget, and a substantive contribution to an open-source project all persuade employers and admissions committees more than course names on a transcript. Students should preserve their work to portfolio standards from the first course onward, including failed attempts and records of correction, because that is precisely the evidence of growing judgement.

還要提醒的是，職業路徑的選擇不必在入學時鎖定。專修的設計允許學生在完成必修後，依專題經驗與市場反饋再決定深化方向：偏愛方法與硬件者走向 HPC，偏愛統計與決策者走向數據科學，偏愛領域問題者走向計算物理或材料與藥物方向。保持選項開放的同時，用專題逐一試探，是風險最低的規劃方式。

It should also be noted that career choice need not be locked in at enrolment. The concentration's design lets students decide their deepening direction after the required courses, based on project experience and market feedback: those who love methods and hardware head toward HPC, those who love statistics and decisions toward data science, and those who love domain problems toward computational physics or materials and drug discovery. Keeping options open while probing each with projects is the lowest-risk way to plan.

## 常見陷阱 Common Pitfalls

第一個陷阱是把工具熟練誤認為理解：能調用求解器不代表知道它在什麼條件下失效。解藥是每學一種方法就親手實現其最小版本，並用已知解析解的測試問題驗證；親手寫過的算法，其假設與邊界才會真正進入記憶。

The first pitfall is mistaking tool fluency for understanding: being able to call a solver does not mean knowing the conditions under which it fails. The antidote is to implement a minimal version of each method by hand and verify it on test problems with known analytic solutions; only algorithms written by hand lodge their assumptions and boundaries in memory.

第二個陷阱是追逐規模而忽略問題：更大的網格、更多的粒子、更深的網絡，若不對應更小的誤差預算或更清晰的科學問題，只是更昂貴的噪聲。每次擴大規模前先寫下預期改善的指標與驗證方式，擴大後對照檢查，是避免此陷阱的簡單紀律。

The second pitfall is chasing scale while neglecting the problem: larger grids, more particles, and deeper networks, if they do not correspond to a smaller error budget or a clearer scientific question, are merely more expensive noise. Writing down the expected improvement metric and verification method before each scale-up, then checking against it afterwards, is a simple discipline that avoids this trap.

第三個陷阱是把機器學習的驗證做成形式：隨機劃分訓練與測試集在時間序列或空間相關數據上會嚴重高估泛化能力，因為相鄰樣本洩漏了信息。按時間、按材料家族或按實驗批次劃分，才是對真實部署情境的誠實模擬；這類細節正是科學機器學習與一般機器學習的分野。

The third pitfall is treating machine learning validation as a formality: random train-test splits on time-series or spatially correlated data badly overestimate generalisation, because neighbouring samples leak information. Splitting by time, by material family, or by experimental batch is the honest simulation of real deployment conditions; such details are exactly where machine learning for science parts company with generic machine learning.

第四個陷阱是忽視計算成本的環境與預算含義：大規模訓練與模擬消耗真金白銀與能源，報告結果時同時報告計算成本，是對同行與資助者的基本禮貌，也迫使研究者思考同等預算下是否有更聰明的方法。效率本身就是科學計算的美德之一，而非工程師的私事。

The fourth pitfall is ignoring the environmental and budgetary meaning of computational cost: large-scale training and simulation consume real money and energy, and reporting computational cost alongside results is basic courtesy to peers and funders. It also forces researchers to ask whether a smarter method exists under the same budget. Efficiency is itself one of the virtues of scientific computing, not a private concern of engineers.

## 十道詳解 Ten Detailed Solutions

以下詳解逐一回應前文的十個深度問題，給出可操作的判斷框架而非唯一答案。每道詳解的結論都附帶適用條件；讀者應把條件與自己的背景對照，再決定是否採納，這正是推斷而非斷言的心智模型在學習規劃上的應用。

The solutions below respond one by one to the ten deep questions above, offering workable judgement frameworks rather than unique answers. Each conclusion carries its conditions of applicability; readers should check those conditions against their own background before adopting a conclusion. This is the inference-not-assertion mental model applied to study planning itself.

### 詳解 1：專修的辨識度來自整合 Solution 1: Recognisability Comes from Integration

九學分之所以能構成專長，是因為三門必修形成遞進鏈條而非平行清單：工具課的產出是數值方法課的實驗平台，數值方法課的誤差觀念是人工智能應用課的審核標準。辨識度的最終證據是綜合專題——一個同時用到模擬、數值分析與機器學習、且附完整誤差預算的作品，能向任何審查者證明這九學分已被整合為能力。

Nine credits can constitute a specialisation because the three required courses form a progressive chain rather than a parallel list: the tools course's output is the experimental platform for numerical methods, and the error concepts of numerical methods are the auditing standard for the AI applications course. The final evidence of recognisability is an integrative project — a work using simulation, numerical analysis, and machine learning together, with a complete error budget — which proves to any reviewer that the nine credits have been integrated into ability.

### 詳解 2：可信度檢查清單 Solution 2: A Credibility Checklist

判斷模擬可信度可按四步進行：先做收斂研究，確認結果在加密網格或減小步長時趨於穩定；再監測守恆量與對稱性，確認數值格式沒有悄悄破壞物理；然後與解析極限、基準問題或實驗數據對照，完成確認層次的檢查；最後做敏感度分析，報告結論對關鍵參數與假設的依賴。四步缺一，結論的可信等級就應相應下調並明言。

Judging simulation credibility proceeds in four steps. First, a convergence study confirms results stabilise as grids refine or steps shrink. Second, monitoring conserved quantities and symmetries confirms the numerical scheme is not quietly breaking the physics. Third, comparison with analytic limits, benchmark problems, or experimental data completes validation-level checking. Fourth, sensitivity analysis reports how conclusions depend on key parameters and assumptions. If any step is missing, the credibility grade of the conclusion should be lowered accordingly and stated openly.

### 詳解 3：方法選擇的決策序 Solution 3: A Decision Order for Method Choice

選擇數值方法時先看問題結構：幾何複雜且需要局部加密者傾向有限元，規則區域且解光滑者可用譜方法追求高精度，守恆律主導的流動問題需要守恆型格式，剛性系統需要隱式或指數積分。結構確定後再在精度、穩定性與成本之間按誤差預算取捨；最後檢查實現成熟度——有經過驗證的庫可用時，自行實現的風險必須有明確理由才值得承擔。

When choosing a numerical method, look first at problem structure: complex geometry needing local refinement favours finite elements, regular domains with smooth solutions allow spectral methods to pursue high accuracy, conservation-law-dominated flow needs conservative schemes, and stiff systems need implicit or exponential integrators. Once structure is settled, trade off accuracy, stability, and cost according to the error budget. Finally check implementation maturity: when a validated library exists, the risk of implementing from scratch needs explicit justification.

### 詳解 4：機器學習的盈虧平衡 Solution 4: The Break-Even Point of Machine Learning

機器學習替代模擬的盈虧平衡點由評估次數決定：訓練數據的生成成本是一次性投資，每次代理評估省下的時間是回報，評估次數乘以單次節省超過投資加上驗證成本時才划算。此外還要計入分佈外風險的保險費——定期以高保真計算抽查代理預測的成本。若問題只需評估數十次，直接模擬幾乎總是更誠實也更便宜的選擇。

The break-even point for replacing simulation with machine learning is set by the number of evaluations: generating training data is a one-time investment, the time saved per surrogate evaluation is the return, and the exchange pays only when evaluations multiplied by per-evaluation saving exceeds investment plus validation cost. One must also count the insurance premium for out-of-distribution risk, namely periodically spot-checking surrogate predictions with high-fidelity computation. If a problem needs only dozens of evaluations, direct simulation is almost always the more honest and cheaper choice.

### 詳解 5：先驗主觀性的限度 Solution 5: The Limits of Prior Subjectivity

先驗的影響隨數據量增長而衰減，這是貝葉斯框架的自我修正機制；主觀性主要在數據稀少時顯形，而那恰恰是任何方法都必須引入假設的情境，區別只在於貝葉斯把假設寫明、可檢查。實務上應使用弱信息先驗排除物理上荒謬的參數值，報告先驗敏感度分析，並以先驗預測檢查確認先驗蘊含的數據範圍合理；做到這三點，主觀性批評便失去大部分力量。

Prior influence decays as data grow, which is the Bayesian framework's self-correcting mechanism. Subjectivity surfaces mainly when data are scarce, exactly the situation where every method must introduce assumptions; the difference is that Bayes writes assumptions explicitly and checkably. In practice one should use weakly informative priors to exclude physically absurd parameter values, report prior sensitivity analysis, and confirm via prior predictive checks that the prior implies a reasonable data range. With these three done, the subjectivity criticism loses most of its force.

### 詳解 6：並行化的停止規則 Solution 6: A Stopping Rule for Parallelisation

Amdahl (1967) 定律給出硬上限：串行部分佔比決定加速比的天花板，串行佔一成時無論多少處理器都快不過十倍。實務停止規則是量測並行效率，當效率跌破約一半且問題規模無法同步擴大時，繼續加處理器的邊際回報通常低於改進算法或減少串行部分。Gustafson (1988) 的觀點則提醒，若能隨處理器數目擴大問題規模，擴展性評估應以弱擴展為準，兩種視角按應用情境選用。

Amdahl (1967) gives a hard ceiling: the serial fraction determines the speedup cap, and with ten percent serial work no number of processors beats tenfold speedup. A practical stopping rule is to measure parallel efficiency; when it falls below roughly one half and problem size cannot grow in step, the marginal return of more processors is usually below that of improving the algorithm or shrinking the serial part. The viewpoint of Gustafson (1988) adds that if problem size can grow with processor count, scalability should be judged by weak scaling; the two perspectives are chosen according to the application scenario.

### 詳解 7：能量材料的證據鏈 Solution 7: The Evidence Chain for Energy Materials

證據鏈的每一環都要標明誤差來源：交換關聯泛函決定電子結構層的系統誤差，粗粒化決定尺度跨越的損失，描述符與性能的相關性決定篩選的有效性，合成與表徵決定實驗裁決的可靠性。足以支持篩選決策的預測，通常是相對排序而非絕對數值——同一方法對同族材料的系統誤差部分抵消，排序因此比絕對值穩健。報告時區分這兩類主張，是材料計算文獻的基本素養。

Every link of the evidence chain must label its error source: the exchange-correlation functional sets systematic error at the electronic-structure layer, coarse-graining sets the loss in scale-bridging, descriptor-performance correlation sets screening validity, and synthesis and characterisation set the reliability of experimental adjudication. Predictions sufficient to support screening decisions are usually relative rankings rather than absolute values, because systematic errors of one method partly cancel within a material family, making rankings more robust than absolute numbers. Distinguishing these two kinds of claim when reporting is basic literacy in materials-computation literature.

### 詳解 8：可重現性的日常紀律 Solution 8: Daily Discipline for Reproducibility

不可重現的根源多半平凡：參數改了沒記錄、隨機種子沒固定、軟件升級改變了預設值、數據清洗步驟只存在於某人的筆記本。對策同樣平凡但需要紀律：一切參數進配置文件並納入版本控制，隨機種子顯式設定，環境以鎖定檔案封裝，圖表由腳本一鍵重生。把這套紀律從第一門課的練習開始執行，成本近乎為零；等到論文投稿前才補，成本往往高到放棄。

The roots of irreproducibility are mostly mundane: parameters changed without record, random seeds left unfixed, software upgrades altering defaults, data-cleaning steps existing only in someone's notebook. The countermeasures are equally mundane but require discipline: all parameters go into configuration files under version control, random seeds are set explicitly, environments are packaged with lock files, and figures regenerate by script in one step. Practising this discipline from the first course's exercises costs almost nothing; retrofitting it before submission often costs so much that people give up.

### 詳解 9：次序安排的原則 Solution 9: Principles of Sequencing

次序安排遵循依賴原則：工具先行因為後續課程的練習都以它為平台，數值方法居中因為它提供審核一切計算結果的標準，人工智能應用殿後因為它需要前兩者的產出作為數據與對照。貝葉斯分析與數值方法並行或緊隨其後，機器學習深化課在應用課之後以理論回照經驗。綜合專題應在必修完成後啟動，啟動前先寫一頁計劃，列明問題、方法、誤差預算與驗證方式。

Sequencing follows the dependency principle: tools first because later courses' exercises use it as their platform, numerical methods in the middle because they supply the standard for auditing all computational results, and AI applications last because they need the outputs of the first two as data and comparison. Bayesian analysis runs parallel to or just after numerical methods, and the machine-learning deepening course follows the applications course so theory can reflect on experience. The integrative project should start after the required courses, preceded by a one-page plan stating the problem, methods, error budget, and validation approach.

### 詳解 10：用證據規劃職業 Solution 10: Planning a Career with Evidence

六條路徑的證據需求可歸納為三類：學術路徑看研究問題的原創性與方法深度，工業界路徑看系統交付能力與規模經驗，研究軟件路徑看代碼質量與社群貢獻。一個設計良好的綜合專題可同時產出三類證據：科學問題提供原創性，可重現倉庫提供交付能力，公開的技術報告提供溝通能力。學生應按目標路徑調整專題的呈現重點，而不是為每條路徑重做一個專題。

The evidence requirements of the six paths fall into three classes: academic paths look at originality of research questions and methodological depth, industry paths at system delivery ability and scale experience, and research-software paths at code quality and community contribution. A well-designed integrative project produces all three kinds of evidence at once: the scientific question supplies originality, the reproducible repository supplies delivery ability, and a public technical report supplies communication ability. Students should adjust the presentation emphasis of the project to the target path, rather than redoing a project for each path.

## 結語：五點深度洞見 Closing: Five Deep Insights

第一，科學計算的本質是受控的近似：它的專業性不在於消除誤差，而在於知道誤差在哪裡、有多大、以及是否小於決策所需的容差。把這句話內化，學生便跨過了從編程者到計算科學家的門檻。

First, the essence of scientific computing is controlled approximation: its professionalism lies not in eliminating error but in knowing where the error is, how large it is, and whether it is smaller than the tolerance a decision requires. Internalising this sentence is crossing the threshold from programmer to computational scientist.

第二，方法之間不存在絕對的勝負，只有與問題結構、數據條件和預算約束的匹配。物理模型、代理模型、貝葉斯推斷與高保真模擬各有其成立區間，成熟實踐的標誌是明言區間並在區間外保持警惕。

Second, there is no absolute winner among methods, only matching to problem structure, data conditions, and budget constraints. Physical models, surrogate models, Bayesian inference, and high-fidelity simulation each have regimes where they hold; the mark of mature practice is stating the regime plainly and staying alert outside it.

第三，規模是方法選擇的硬約束而非實現細節：複雜度增長律、並行效率與記憶體上限，在寫第一行代碼之前就已排除了一大批方案。先算規模賬，再選算法，是避免專題中途推倒重來的最便宜保險。

Third, scale is a hard constraint on method choice, not an implementation detail: complexity growth laws, parallel efficiency, and memory ceilings exclude a large batch of options before the first line of code is written. Doing the scale arithmetic before choosing the algorithm is the cheapest insurance against restarting a project midway.

第四，不確定性不是結果的缺陷，而是結果的一部分：帶可信區間的推斷比斬釘截鐵的點估計更誠實，也更有用，因為它讓決策能按風險定價。專修把貝葉斯分析與不確定性量化放在核心位置，正是為了培養這種誠實。

Fourth, uncertainty is not a defect of a result but part of the result: an inference with credible intervals is more honest and more useful than a categorical point estimate, because it lets decisions be priced by risk. The concentration places Bayesian analysis and uncertainty quantification at its core precisely to cultivate this honesty.

第五，工作流即產品：可重現、可驗證、可維護的計算過程，與結果本身同等重要，並且是職業市場上最可遷移的資本。從第一門課起以作品集標準工作，畢業時手上便不只是成績單，而是一套經得起審查的證據。

Fifth, the workflow is the product: a reproducible, verifiable, maintainable computational process matters as much as the result itself, and is the most transferable capital on the job market. Working to portfolio standards from the first course means graduating with not just a transcript but a body of evidence that withstands scrutiny.

本頁作為資料夾導覽到此結束。讀者下一步應進入 MSPY 5230 的子目錄開始工具訓練，同時把本頁的五個心智模型與檢查清單放在手邊，在每門課結束時回來重答十個深度問題，記錄答案的變化——那份變化記錄本身，就是專修學習最真實的成績單。

This folder guide ends here. The reader's next step is to enter the MSPY 5230 subdirectory and begin tools training, keeping this page's five mental models and checklist at hand, and returning after each course to re-answer the ten deep questions and record how the answers change. That record of change is itself the truest transcript of concentration learning.

## References

- Amdahl (1967). Validity of the single processor approach to achieving large scale computing capabilities. AFIPS Conference Proceedings.
- Car (1985). Unified approach for molecular dynamics and density-functional theory. Physical Review Letters. With Parrinello.
- Gelman (2013). Bayesian Data Analysis. Chapman and Hall/CRC. With Carlin, Stern, Dunson, Vehtari, and Rubin.
- Gustafson (1988). Reevaluating Amdahl's law. Communications of the ACM.
- Hastings (1970). Monte Carlo sampling methods using Markov chains and their applications. Biometrika.
- Hohenberg (1964). Inhomogeneous electron gas. Physical Review. With Kohn.
- Jumper (2021). Highly accurate protein structure prediction with AlphaFold. Nature. With collaborators.
- LeVeque (2002). Finite Volume Methods for Hyperbolic Problems. Cambridge University Press.
- Metropolis (1953). Equation of state calculations by fast computing machines. The Journal of Chemical Physics. With Rosenbluth, Rosenbluth, Teller, and Teller.
- Press (2007). Numerical Recipes: The Art of Scientific Computing. Cambridge University Press. With Teukolsky, Vetterling, and Flannery.
- Raissi (2019). Physics-informed neural networks: A deep learning framework for solving forward and inverse problems involving nonlinear partial differential equations. Journal of Computational Physics. With Perdikaris and Karniadakis.
- Trefethen (2000). Spectral Methods in MATLAB. SIAM.
- Verlet (1967). Computer "experiments" on classical fluids. I. Thermodynamical properties of Lennard-Jones molecules. Physical Review.
