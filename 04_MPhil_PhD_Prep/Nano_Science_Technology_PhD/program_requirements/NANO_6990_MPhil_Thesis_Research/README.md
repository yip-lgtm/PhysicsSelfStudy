# NANO — MPhil Thesis Research (Nano)

> **HKUST NANO 6990 MPhil Thesis Research | advanced, requires full undergraduate physics and mathematics maturity**
> **Bilingual 深度自學檔案 · 中英對照**

本檔案討論納米科學哲學碩士論文研究如何由一個模糊興趣，逐步收窄成可檢驗、可完成、可辯護的問題。重點不在於背誦某間大學的行政規例，因為學分、修業年限、委員會組成與提交格式必須以學生入學年度的正式文件為準；本檔案提供的是跨實驗室都成立的研究方法：選題、文獻綜述、實驗設計、表徵鏈、數據治理、論文結構、里程碑管理與口試準備。讀者應把所有時間表視為規劃示例，而非官方承諾，並在每個學期與導師確認實際要求。

This file explains how MPhil thesis research in nanoscience moves from a vague interest to a question that is testable, completable, and defensible. Its focus is not memorising one university's administrative regulations, because credits, residency, committee composition, and submission format must follow the official documents for a student's intake year. Instead it develops methods that hold across laboratories: topic selection, literature synthesis, experimental design, characterisation chains, data governance, thesis structure, milestone management, and viva preparation. Every timetable here is a planning illustration, not an official promise, and actual requirements should be confirmed with the supervisor each term.

納米尺度研究的核心困難，是同一樣品同時受表面、界面、缺陷、尺寸分布與環境歷史影響。宏觀材料常可把成分當作主要變量，但在十納米量級，表面原子比例急升，配體、氧化層、吸附水與基底都可能主導量測訊號。因此論文的說服力很少來自單一張漂亮圖像，而來自一條互相扣連的證據鏈：合成條件被記錄，結構被多種方法交叉確認，性質被對照組約束，機制被定量模型檢驗，失敗批次也被誠實交代。理解這一點，是由本科實驗過渡到研究者的分水嶺。

The central difficulty at the nanoscale is that one sample is simultaneously governed by surfaces, interfaces, defects, size distributions, and environmental history. In bulk materials composition is often the main variable, but near ten nanometres the fraction of surface atoms rises sharply, and ligands, oxide shells, adsorbed water, and the substrate can dominate a measured signal. A thesis therefore rarely persuades through one beautiful image. It persuades through a linked chain of evidence: synthesis conditions recorded, structure cross-checked by several methods, properties constrained by controls, mechanisms tested by quantitative models, and failed batches reported honestly. Grasping this is the watershed between undergraduate laboratory work and becoming a researcher.

## 雙語關鍵概念表 Bilingual Key Concepts Table

| English term | 中文術語 | Working definition | 操作定義與論文用途 |
|---|---|---|---|
| Research question | 研究問題 | A falsifiable question with defined variables | 可被數據推翻、變量明確的問題 |
| Hypothesis | 假設 | A proposed mechanism predicting an observable trend | 預測可觀測趨勢的機制主張 |
| Literature gap | 文獻缺口 | What prior work has not established | 前人尚未確立、值得填補之處 |
| Novelty | 新穎性 | A defensible difference from the closest prior work | 與最接近文獻可辯護的差異 |
| Feasibility | 可行性 | Whether time, tools, and skills can deliver an answer | 時間、儀器與技能能否交付答案 |
| Independent variable | 自變量 | The factor deliberately changed | 研究者主動改變的因素 |
| Dependent variable | 因變量 | The measured response | 被量測的反應量 |
| Control sample | 對照樣品 | A reference isolating one factor | 隔離單一因素的參照 |
| Confounder | 混雜因素 | A hidden factor mimicking the claimed effect | 模仿所宣稱效應的隱藏因素 |
| Reproducibility | 可重現性 | Independent repetition gives consistent results | 獨立重複得到一致結果 |
| Repeatability | 可重複性 | Same operator and setup give consistent results | 同一操作者與裝置結果一致 |
| Batch variation | 批次差異 | Differences between separate syntheses | 不同合成批次之間的差異 |
| Characterisation chain | 表徵鏈 | Linked methods constraining structure and property | 互相約束結構與性質的方法組合 |
| Ensemble average | 系綜平均 | Signal averaged over many particles | 大量粒子平均後的訊號 |
| Single-particle measurement | 單粒子量測 | Signal from one object at a time | 逐個物體量測的訊號 |
| Size distribution | 尺寸分布 | Spread of particle dimensions, not only the mean | 粒子尺寸的分散，不只平均值 |
| Surface functionalisation | 表面功能化 | Attaching chemical groups to a surface | 在表面接上化學官能團 |
| Ligand exchange | 配體交換 | Replacing surface ligands with others | 以其他配體取代表面配體 |
| Defect density | 缺陷密度 | Number of defects per area or volume | 單位面積或體積的缺陷數 |
| Detection limit | 檢測限 | Smallest signal distinguishable from noise | 能與噪聲區分的最小訊號 |
| Error propagation | 誤差傳播 | How input uncertainties combine in a result | 輸入不確定度如何合成到結果 |
| Negative result | 陰性結果 | A well-designed test that finds no effect | 設計良好但未發現效應的檢驗 |
| Ablation study | 消融研究 | Removing one component to test its contribution | 移除一個組分以檢驗其貢獻 |
| Preregistration of analysis | 分析預先登記 | Fixing analysis choices before seeing outcomes | 看結果前先固定分析選擇 |
| Raw data | 原始數據 | Unprocessed instrument output with metadata | 未處理的儀器輸出連同元數據 |
| Metadata | 元數據 | Conditions, settings, and provenance of data | 數據的條件、設定與來源記錄 |
| Thesis claim | 論文主張 | The sentence the evidence must support | 證據必須支撐的核心句子 |
| Viva voce | 論文口試 | Oral defence before examiners | 在考官面前口頭答辯 |
| Milestone | 里程碑 | A dated, checkable deliverable | 有日期、可核查的交付物 |
| Risk register | 風險登記表 | Listed risks with mitigations and triggers | 列明風險、緩解與觸發條件 |

## 五個核心心智模型 Five Core Mental Models

### 心智模型一：問題先於儀器 Mental Model 1 — Question Before Instrument

第一個心智模型是問題先於儀器。初學者常因實驗室有一台新顯微鏡或一條熱門合成路線，便反過來尋找可以套用的題目；成熟研究者則先寫出一句可被推翻的主張，再問需要甚麼證據、甚麼對照與甚麼精度。儀器決定可達到的解析度與誤差，卻不應決定問題的價值。若主張是「殼層厚度增加會抑制電荷轉移」，便自然需要厚度系列、無殼對照、表面化學確認與動力學量測，而不是隨意收集圖像。問題寫得越具體，實驗清單越短，論文也越容易判斷何時完成。

The first mental model is question before instrument. Beginners often start from a new microscope or a fashionable synthesis route and then search for a topic to fit it; mature researchers first write a claim that could be falsified, then ask what evidence, controls, and precision it requires. Instruments set attainable resolution and error, but they should not set the value of the question. If the claim is that increasing shell thickness suppresses charge transfer, a thickness series, a shell-free control, surface-chemistry confirmation, and kinetic measurements follow naturally, rather than random image collection. The more specific the claim, the shorter the experiment list, and the easier it is to judge when the thesis is finished.

### 心智模型二：證據鏈而非單點證據 Mental Model 2 — Chains, Not Single Points

第二個心智模型是證據鏈而非單點證據。透射電子顯微鏡能顯示形貌，卻不能單獨證明表面化學；X 射線光電子能譜能辨識元素與鍵結狀態，卻對取樣深度與污染敏感；光致發光增強可能源於鈍化，也可能源於濃度差異。每種方法都有盲點，論文設計的藝術在於讓方法的盲點互不重疊，使替代解釋逐一被排除。寫作時應為每個主張列出支撐方法、已知限制與仍未排除的解釋，這種坦白反而增強可信度。

The second mental model is chains of evidence, not single points. Transmission electron microscopy shows morphology but cannot alone prove surface chemistry; X-ray photoelectron spectroscopy identifies elements and bonding states but is sensitive to sampling depth and contamination; enhanced photoluminescence may reflect passivation or merely a concentration difference. Every method has a blind spot, and the art of thesis design is arranging methods so their blind spots do not overlap, eliminating alternative explanations one by one. For each claim, list the supporting methods, their known limits, and explanations not yet excluded; such candour strengthens rather than weakens credibility.

### 心智模型三：分布與批次是物理量 Mental Model 3 — Distributions and Batches Are Physical

第三個心智模型是把分布與批次視為真正的物理量，而不是報告平均值時的附註。兩個樣品可以有相同平均粒徑，卻因分布寬度不同而呈現截然不同的光譜展寬、催化活性或自組裝行為；同一配方在不同日期合成，也可能因前驅體老化、濕度或攪拌幾何而漂移。因此論文應報告樣本數、分布形狀、批次數與批間方差，並在統計模型中區分技術重複與獨立批次。只量測同一個樣品三次，不等於證明合成可重現。

The third mental model treats distributions and batches as genuine physical quantities, not footnotes to a mean. Two samples can share a mean particle size yet differ sharply in spectral broadening, catalytic activity, or self-assembly because their distribution widths differ; one recipe repeated on different days can drift with precursor ageing, humidity, or stirring geometry. A thesis should therefore report sample counts, distribution shape, number of batches, and between-batch variance, and should distinguish technical repeats from independent batches in its statistics. Measuring one sample three times does not prove that a synthesis is reproducible.

### 心智模型四：表面就是體相 Mental Model 4 — The Surface Is the Bulk

第四個心智模型是「表面就是體相」。當粒子半徑縮小，表面原子比例約隨半徑倒數增長，配體、缺陷與界面偶極不再是修飾，而是決定能級排列、溶解度、穩定性與反應性的主角。這提醒研究者：清洗步驟、儲存時間、溶劑極性與量測環境都屬於樣品定義的一部分，必須寫入方法並加以控制。許多文獻矛盾並非誰對誰錯，而是各組實際量測了表面狀態不同的「同名」材料。把表面狀態當作變量而非背景，往往正是論文新穎性的來源。

The fourth mental model is that the surface is the bulk. As particle radius shrinks, the surface-atom fraction grows roughly as the inverse radius, so ligands, defects, and interface dipoles stop being decoration and become the main actors setting energy-level alignment, solubility, stability, and reactivity. Washing steps, storage time, solvent polarity, and measurement environment are therefore part of the sample definition and must be written into methods and controlled. Many literature contradictions are not about who is right; different groups measured nominally identical materials in different surface states. Treating surface state as a variable rather than background is often exactly where thesis novelty lies.

### 心智模型五：可完成性是學術品質 Mental Model 5 — Completability Is Scholarly Quality

第五個心智模型是把可完成性視為學術品質的一部分。一個宏大但在修業期內無法收尾的題目，不如一個範圍收窄、證據完整、結論清楚的題目；前者留下半成品圖表，後者能被考官檢驗、被後人引用、被自己在口試中辯護。可完成性不等于保守：它要求預先定義最低可交付成果、進階目標與止損條件，並在關鍵路徑受阻時及時轉向。導師最珍惜的學生，往往不是永不失敗的人，而是能及早用數據判斷路線生死的人。

The fifth mental model treats completability as part of scholarly quality. A grand topic that cannot be closed within the candidature is worth less than a narrower topic with complete evidence and a clear conclusion; the former leaves half-finished figures, while the latter can be examined, cited, and defended in the viva. Completability is not conservatism: it requires defining in advance a minimum deliverable, stretch goals, and stop-loss conditions, and pivoting promptly when the critical path is blocked. Supervisors most value not students who never fail, but students who can judge early, from data, whether a route lives or dies.

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：機制理解優先，還是性能指標優先？ Fundamental Disagreement 1 — Mechanism First or Performance First?

主張機制優先的一方認為，納米材料文獻充斥無法比較的「破紀錄」性能，唯有弄清速率決定步驟、活性位點與降解路徑，知識才能累積並遷移到新體系；沒有機制的性能數字，換一個實驗室、換一批原料便可能消失。主張性能優先的一方反駁：應用場景本來就以指標競爭，電池、感測器與催化劑的價值由能量密度、檢測限與穩定性決定，要求每個應用論文先解決全部機制，會拖慢迭代並懲罰工程創新。對碩士論文而言，務實折衷是選一個性能問題，但設計至少一個能區分兩種機制的判別實驗，使結論不只停留在排行榜。

Those who put mechanism first argue that nanomaterials literature is crowded with incomparable record performance, and only by identifying rate-determining steps, active sites, and degradation pathways can knowledge accumulate and transfer to new systems; performance numbers without mechanism may vanish in another laboratory or with another reagent batch. Those who put performance first reply that applications genuinely compete on metrics: batteries, sensors, and catalysts are valued by energy density, detection limit, and stability, and demanding full mechanism before any application paper slows iteration and penalises engineering innovation. For an MPhil thesis, the pragmatic compromise is to choose a performance problem but design at least one discriminating experiment that separates two mechanisms, so the conclusion goes beyond a leaderboard.

### 根本分歧二：系綜平均足夠，還是必須單粒子量測？ Fundamental Disagreement 2 — Ensemble Averages or Single-Particle Measurements?

支持系綜量測的一方指出，實際器件使用的是大量粒子，平均行為正是工程上相關的量，而且系綜方法訊噪比高、統計穩健、成本低。支持單粒子量測的一方則認為，平均會掩蓋關鍵異質性：少數高活性粒子可能主導催化，少數缺陷粒子可能主導失效，只看平均便會把結構與性質錯誤配對。兩方最強論點其實指向同一結論：先用系綜方法建立可重現的宏觀趨勢，再用單粒子或空間分辨方法檢驗趨勢是否由子群體驅動。論文若只做其一，應明確承認推論邊界。

Supporters of ensemble measurement note that real devices use vast numbers of particles, so average behaviour is the engineering-relevant quantity, and ensemble methods offer high signal-to-noise ratio, robust statistics, and low cost. Supporters of single-particle measurement argue that averages hide decisive heterogeneity: a minority of highly active particles may dominate catalysis, and a minority of defective particles may dominate failure, so averages can mispair structure with property. The strongest forms of both arguments point to one conclusion: establish a reproducible macroscopic trend with ensemble methods, then test with single-particle or spatially resolved methods whether a subpopulation drives it. A thesis doing only one should state its inferential boundary explicitly.

### 根本分歧三：追求新材料，還是深耕已知材料的新問題？ Fundamental Disagreement 3 — New Materials or New Questions on Known Materials?

追求新材料的一方認為，成分與結構空間巨大，新相、新形貌與新界面可能開啟全新的性質組合，停留在已知材料容易陷入邊際改良。深耕已知材料的一方反駁：許多「新材料」論文只是換了元素組合，卻沒有回答更深的問題；反之，對成熟體系提出精確問題——例如界面缺陷如何控制穩定性——能產出可遷移的設計規則。評判標準不應是材料新舊，而是問題是否產生可被他人使用的知識：新材料若揭示新機制便值得，已知材料若只是重複優化便不足。選題時應寫下「他人讀完後能多做甚麼」，答案含糊者宜再收窄。

Those pursuing new materials argue that composition and structure space is vast, and new phases, morphologies, and interfaces may unlock entirely new property combinations, whereas staying with known materials risks marginal improvement. Those deepening known materials reply that many new-material papers merely permute elements without answering a deeper question; conversely, a precise question on a mature system, such as how interface defects control stability, can yield transferable design rules. The criterion should not be material novelty but whether the question produces knowledge others can use: a new material revealing a new mechanism is worthwhile, while a known material merely re-optimised is not. When choosing a topic, write down what others will be able to do after reading it; if the answer is vague, narrow further.

## 十個深度問題 Ten Deep Questions

1. **深度問題一：你的主張若錯誤，世界會呈現甚麼不同？** Deep Question 1: If your claim were wrong, what would the world look like instead?
2. **深度問題二：哪一個對照組缺失時，整篇論文的推論會崩塌？** Deep Question 2: Which missing control would collapse the whole inference?
3. **深度問題三：平均值背後的分布形狀，是否改變了你的機制解釋？** Deep Question 3: Does the distribution behind the mean change your mechanistic explanation?
4. **深度問題四：表面狀態在合成、儲存與量測之間是否保持一致，證據何在？** Deep Question 4: Is the surface state consistent across synthesis, storage, and measurement, and what is the evidence?
5. **深度問題五：你的效應量相對於批間方差與儀器漂移有多大？** Deep Question 5: How large is your effect relative to between-batch variance and instrument drift?
6. **深度問題六：哪個替代機制能產生完全相同的數據，你如何區分？** Deep Question 6: Which alternative mechanism produces identical data, and how do you separate them?
7. **深度問題七：表徵方法各自的取樣深度與選擇偏差如何影響結論？** Deep Question 7: How do sampling depth and selection bias of each characterisation method affect the conclusion?
8. **深度問題八：若只能保留三張圖，你的論文故事是否仍然成立？** Deep Question 8: If only three figures could remain, would the thesis story still hold?
9. **深度問題九：陰性結果出現時，你事先約定的轉向或止損條件是甚麼？** Deep Question 9: When a negative result appears, what pivot or stop-loss condition did you agree in advance?
10. **深度問題十：你的設計規則遷移到另一種材料時，預測會在哪裏失效？** Deep Question 10: When your design rule transfers to another material, where do you predict it will fail?

這十個問題的用途，是在開題、中期與寫作三個節點反覆自測，而非在口試前一晚才第一次面對。開題時答不出第一與第二題，代表問題尚未成形；中期答不出第五與第六題，代表數據雖多但推論脆弱；寫作時答不出第八題，代表章節只是實驗日誌的堆疊。把答案寫成短段落並註明日期，幾個月後重讀，便能看見自己的判斷如何被證據修正，這正是研究訓練最珍貴的痕跡。

These ten questions are for repeated self-testing at proposal, mid-candidature, and writing stages, not for first encounter the night before the viva. Unable to answer questions one and two at proposal stage means the problem is not yet formed; unable to answer five and six midway means data are plentiful but inference is fragile; unable to answer eight while writing means chapters are a stacked laboratory diary. Write dated short answers and reread them months later to see how evidence revised your judgement; that trace is the most valuable product of research training.

## 定量規劃模型 Quantitative Planning Models

以下模型用於規劃與檢查，均為說明性工具，參數必須由自己的預實驗或文獻量測代入，不可把示例數字當作任何材料的真實性質。第一個模型估計球形粒子的表面原子比例，說明為何半徑減半時表面化學的重要性倍增。第二個模型是誤差傳播，提醒研究者最不精確的輸入往往主導最終不確定度。第三個模型把效應量、方差與所需批次數連起來，避免用技術重複冒充獨立證據。

The models below are planning and checking tools, all illustrative; parameters must come from your own pilot experiments or measured literature values, and example numbers must never be treated as real properties of any material. The first estimates the surface-atom fraction of a spherical particle, showing why surface chemistry doubles in importance when radius halves. The second is error propagation, reminding researchers that the least precise input usually dominates final uncertainty. The third links effect size, variance, and required batch numbers, preventing technical repeats from masquerading as independent evidence.

$$f_{\mathrm{surf}} \approx 1-\left(1-\frac{\delta}{R}\right)^{3}\approx \frac{3\delta}{R}\quad (\delta\ll R,\ \text{illustrative})$$

$$\sigma_{y}^{2}\approx\sum_{i}\left(\frac{\partial f}{\partial x_{i}}\right)^{2}\sigma_{x_{i}}^{2}\quad (\text{illustrative, independent inputs})$$

$$n_{\mathrm{batch}}\approx \frac{2\left(z_{1-\alpha/2}+z_{1-\beta}\right)^{2}\sigma_{\mathrm{batch}}^{2}}{\Delta^{2}}\quad (\text{illustrative power estimate})$$

表徵分析亦有經典定量關係。布拉格定律把繞射角與晶面間距連起來，謝樂公式由峰寬估計相干晶粒尺寸，兩者都必須配合儀器展寬校正與適用條件說明。把公式寫進論文時，應同時交代波長、峰形擬合方法、校正標準與誤差來源；只給出一個晶粒尺寸數字而無不確定度，是考官最容易追問的弱點。定量不等于精確，誠實的誤差棒比多一位小數更能顯示成熟。

Characterisation also has classical quantitative relations. Bragg's law links diffraction angle to lattice-plane spacing, and the Scherrer equation estimates coherent crystallite size from peak width; both require instrumental-broadening correction and stated conditions of validity. When these formulae appear in a thesis, wavelength, peak-fitting method, calibration standard, and error sources should accompany them; a crystallite size without uncertainty is the weakness examiners probe first. Quantitative does not mean precise, and an honest error bar shows more maturity than an extra decimal place.

$$n\lambda = 2d\sin\theta \quad (\text{Bragg relation})$$

$$D = \frac{K\lambda}{\beta\cos\theta}\quad (\text{Scherrer estimate; }\beta\text{ after instrumental correction})$$

```mermaid
flowchart TD
    A[模糊興趣 Vague interest] --> B[文獻地圖 Literature map]
    B --> C{可證偽主張? Falsifiable claim?}
    C -->|否 No| B
    C -->|是 Yes| D[判別實驗 Discriminating experiment]
    D --> E[對照與批次 Controls and batches]
    E --> F{效應大於批間方差? Effect exceeds batch variance?}
    F -->|否 No| G[轉向或止損 Pivot or stop-loss]
    F -->|是 Yes| H[機制檢驗 Mechanism test]
    H --> I[論文主張 Thesis claim]
```

## Deep Dive 1：選題與文獻綜述 Topic Selection and Literature Synthesis

選題的第一步不是搜尋「最新」論文，而是建立文獻地圖：把領域分成合成、結構、性質、機制與應用五層，逐層記錄共識、矛盾與未量測的量。閱讀時為每篇關鍵論文寫四行筆記——主張、證據、限制、與自己問題的關係——遠勝收藏一百個未讀的 PDF。特別要追蹤矛盾：兩組報告相反趨勢時，差異往往藏在表面處理、濃度定義、量測幾何或數據歸一化方式之中，而這些隱藏變量正是可設計的論文問題。文獻綜述章節的任務不是按年份羅列，而是把讀者一步步帶到「因此必須做這個實驗」的結論。

The first step in topic selection is not searching for the newest papers but building a literature map: divide the field into synthesis, structure, property, mechanism, and application layers, recording consensus, contradictions, and unmeasured quantities in each. Four lines per key paper — claim, evidence, limitation, relation to your question — beat a hundred unread PDFs. Track contradictions especially: when two groups report opposite trends, the difference usually hides in surface treatment, concentration definition, measurement geometry, or data normalisation, and those hidden variables are designable thesis questions. The literature chapter should not list papers by year; it should walk the reader step by step to the conclusion that this experiment must be done.

評估候選題目時可用四個判準打分：重要性、新穎性、可行性與可辯護性。重要性問「若成功，誰的決策會改變」；新穎性問「與最接近的一篇文獻相比，差異能否用一句話說清」；可行性問「關鍵儀器、原料與技能是否已在手邊或有明確取得路徑」；可辯護性問「陰性結果是否仍然構成完整故事」。四項中任何一項接近零，總分都不應靠其他項補救。把評分表與導師討論並存檔，日後轉向時便有依據，而非憑情緒推翻先前判斷。

Candidate topics can be scored on four criteria: importance, novelty, feasibility, and defensibility. Importance asks whose decision changes if you succeed; novelty asks whether the difference from the closest paper fits in one sentence; feasibility asks whether key instruments, materials, and skills are in hand or on a clear acquisition path; defensibility asks whether a negative result still forms a complete story. If any criterion is near zero, others should not compensate. Discuss the scoring sheet with your supervisor and archive it, so later pivots rest on reasons rather than mood.

```mermaid
mindmap
  root((文獻地圖 Literature map))
    合成 Synthesis
      前驅體 Precursors
      表面處理 Surface treatment
    結構 Structure
      尺寸分布 Size distribution
      缺陷 Defects
    性質 Property
      光學 Optical
      電化學 Electrochemical
    機制 Mechanism
      速率決定步驟 Rate step
      降解路徑 Degradation
    應用 Application
      器件條件 Device conditions
      穩定性 Stability
```

## Deep Dive 2：實驗設計與對照 Experimental Design and Controls

好的實驗設計在動手前就決定了結論的上限。基本原則是每次只改變一個自變量，或用因子設計有系統地同時改變多個變量並估計交互作用；隨意「調參數看效果」只會產生無法歸因的圖表。對照組應包括無處理對照、溶劑或載體對照、已知陽性對照，以及在機制主張中至關重要的消融對照。隨機化量測次序、盲化圖像分析、預先寫下排除標準，都是防止自我欺騙的便宜工具。設計表應在實驗前完成：每一行是一個樣品，每一列是一個變量或量測，空格代表尚未想清楚。

Good experimental design sets the ceiling of conclusions before hands touch samples. The basic principle is changing one independent variable at a time, or using factorial designs to vary several systematically and estimate interactions; casually tuning parameters until something works produces unattributable figures. Controls should include untreated, solvent or carrier, known positive, and — crucial for mechanism claims — ablation controls. Randomising measurement order, blinding image analysis, and writing exclusion criteria in advance are cheap defences against self-deception. Complete the design table before experiments: each row a sample, each column a variable or measurement, and every blank cell an unresolved thought.

預實驗的角色常被低估。它不應追求漂亮結果，而應回答三個規劃問題：訊號量級多大、批間方差多大、哪一步最容易失敗。用預實驗估計效應量與方差，再代入前述批次數模型，便能判斷正式實驗需要多少獨立批次；若所需批次超出時間預算，應及早縮小問題或改進量測精度，而不是硬著頭皮收集注定不顯著的數據。把預實驗數據標明為探索性並與驗證性數據分開，也能避免「先看結果再定假設」的循環推論。

Pilot experiments are underrated. They should not chase beautiful results but answer three planning questions: how large is the signal, how large is between-batch variance, and which step fails most easily. Using pilot estimates of effect size and variance in the batch-number model shows how many independent batches the main experiment needs; if that exceeds the time budget, narrow the question or improve measurement precision early, rather than collecting data doomed to insignificance. Labelling pilot data as exploratory and separating it from confirmatory data also avoids the circularity of choosing hypotheses after seeing outcomes.

```mermaid
sequenceDiagram
    participant S as 學生 Student
    participant D as 設計表 Design table
    participant L as 實驗室 Lab
    participant A as 分析 Analysis
    S->>D: 寫下主張與對照 Claim and controls
    D->>L: 預實驗 Pilot batches
    L-->>A: 原始數據連元數據 Raw data with metadata
    A-->>S: 效應量與批間方差 Effect and batch variance
    S->>D: 修訂批次數 Revise batch number
    D->>L: 正式實驗 Confirmatory runs
```

## Deep Dive 3：表徵鏈的組裝 Assembling the Characterisation Chain

組裝表徵鏈時，先列出主張需要的四類證據：成分與相、形貌與尺寸分布、表面與界面狀態、功能性質與穩定性。每一類至少用一種主要方法，並想清楚該方法的取樣範圍：電子顯微鏡看的是少數粒子，繞射與光譜看的是系綜平均，表面能譜只看最外數納米。把不同取樣範圍的結果直接比較而不加說明，是常見的推論跳躍。理想鏈條中，合成批次編號貫穿所有量測，使結構數據與性質數據能逐批配對，而不是把不同批次的「最佳圖」拼成一個不存在的樣品。

When assembling a characterisation chain, first list four evidence classes the claim needs: composition and phase, morphology and size distribution, surface and interface state, and functional property with stability. Use at least one primary method per class and be clear about sampling scope: electron microscopy sees few particles, diffraction and spectroscopy see ensemble averages, and surface spectroscopy sees only the outermost nanometres. Comparing results across sampling scopes without comment is a common inferential leap. In an ideal chain, batch identifiers run through every measurement so structure and property data pair batch by batch, instead of best figures from different batches being stitched into a sample that never existed.

圖像分析尤其需要紀律。量測粒徑時應報告計數粒子數、取樣視野數、閾值或分割方法，以及是否盲化；只挑一張「代表性」圖像而不給分布，幾乎無法辯護。光譜擬合應報告峰形、背景模型、約束條件與殘差，並檢驗替代擬合是否同樣成立。原始數據、處理腳本與版本應一併保存，使任何圖表都能由原始檔重現。這種可重現性不只是道德要求，也是口試時最有力的防禦：考官質疑任何數字時，你能當場追溯其來源。

Image analysis especially demands discipline. Particle sizing should report counted particles, sampled fields, thresholding or segmentation method, and whether analysis was blinded; one representative image without a distribution is nearly indefensible. Spectral fitting should report peak shape, background model, constraints, and residuals, and test whether alternative fits work equally well. Raw data, processing scripts, and versions should be stored together so every figure can be regenerated from source files. Such reproducibility is not only an ethical duty but the strongest viva defence: when examiners challenge any number, you can trace its provenance on the spot.

```mermaid
flowchart LR
    A[合成批次 Batch ID] --> B[成分與相 Composition and phase]
    A --> C[形貌與分布 Morphology and distribution]
    A --> D[表面狀態 Surface state]
    B --> E[逐批配對 Batch-wise pairing]
    C --> E
    D --> E
    E --> F[性質與穩定性 Property and stability]
    F --> G{替代解釋排除? Alternatives excluded?}
    G -->|否 No| H[補判別量測 Add discriminating test]
    G -->|是 Yes| I[主張成立 Claim supported]
```

## Deep Dive 4：論文結構與寫作 Thesis Structure and Writing

論文結構應服務於一條論證主線，而非實驗的時間順序。常見骨架是：引言提出問題與主張，文獻綜述建立缺口，方法使工作可重現，結果章節逐一兌現主張所需的證據，討論把結果放回文獻並承認限制，結論用一頁回答「我們現在多知道了甚麼」。結果與討論合併或分開皆可，關鍵是每節開頭先給結論句，再給證據，最後給解釋與限制；考官快速閱讀時應能只看每節首句便把握全篇。圖表標題應自成一體，寫明樣品、條件、樣本數與誤差定義。

Thesis structure should serve one argumentative thread, not the chronological order of experiments. A common skeleton: introduction poses the problem and claim, literature review establishes the gap, methods make the work reproducible, results chapters deliver the evidence the claim requires, discussion returns results to the literature and admits limits, and the conclusion answers in one page what we now know that we did not. Results and discussion may merge or separate; the key is opening each section with its conclusion sentence, then evidence, then interpretation and limits, so a fast-reading examiner grasps the whole from section openings. Figure captions should stand alone, stating sample, conditions, sample count, and error definition.

寫作應與實驗平行進行，而不是留到最後數月。方法章節在做實驗當週寫最準確，文獻筆記在閱讀時便寫成段落，結果圖在數據產生後一週內配上草稿標題與結論句。這種平行寫作有兩個好處：暴露證據缺口的時機還來得及補實驗；以及避免期末同時面對寫作、補數據與行政手續的三重壓力。版本管理同樣重要：每個里程碑保存一份帶日期的完整草稿，修改意見逐條回應並記錄處理方式，使導師的每輪閱讀都有明確進展。

Writing should run parallel to experiments, not wait for the final months. Methods are most accurate when written the week of the experiment, literature notes become paragraphs while reading, and result figures gain draft captions and conclusion sentences within a week of data appearing. Parallel writing exposes evidence gaps while supplementary experiments are still possible, and avoids the triple pressure of writing, extra data, and administration at the end. Version management matters equally: archive a dated complete draft at each milestone, respond to comments item by item, and record how each was handled, so every supervisor reading shows clear progress.

```mermaid
stateDiagram-v2
    [*] --> 開題 Proposal
    開題 --> 預實驗 Pilot
    預實驗 --> 正式數據 Confirmatory data
    正式數據 --> 章節草稿 Chapter drafts
    章節草稿 --> 導師修訂 Supervisor revision
    導師修訂 --> 章節草稿: 補證據 More evidence
    導師修訂 --> 完整草稿 Full draft
    完整草稿 --> 口試準備 Viva preparation
    口試準備 --> [*]
```

## Deep Dive 5：里程碑、風險與口試 Milestones, Risk, and the Viva

里程碑管理的要訣是把「做研究」拆成有日期、有交付物、有驗收標準的小步。以下甘特圖是說明性示例，實際節奏須按修業規定與導師安排調整；重點在於每個階段都留有緩衝，且寫作與行政手續被視為正式任務而非空檔填補。風險登記表應列出儀器排隊、原料供應、合成不穩定、量測訊號太弱與個人時間衝突等風險，並為每項寫明觸發訊號與備案。每月花半小時更新風險表，遠勝危機發生時才臨時應變。

The essence of milestone management is splitting research into dated steps with deliverables and acceptance criteria. The Gantt chart below is an illustrative example; actual pacing must follow candidature rules and supervisor arrangements. What matters is buffer in every phase and treating writing and administration as real tasks, not gap fillers. A risk register should list instrument queues, material supply, unstable synthesis, weak signals, and personal time conflicts, each with a trigger signal and a fallback. Half an hour monthly updating the register beats improvising when a crisis lands.

```mermaid
gantt
    title 說明性里程碑 Illustrative milestones
    dateFormat  YYYY-MM-DD
    section 基礎 Foundations
    文獻地圖與開題 Literature and proposal :a1, 2027-01-01, 60d
    預實驗 Pilot experiments :a2, after a1, 60d
    section 證據 Evidence
    正式批次 Confirmatory batches :b1, after a2, 120d
    表徵鏈補完 Characterisation chain :b2, after b1, 60d
    section 寫作 Writing
    章節草稿 Chapter drafts :c1, after a2, 180d
    完整修訂 Full revision :c2, after b2, 60d
    口試準備 Viva preparation :c3, after c2, 30d
```

口試準備的核心，是能用三種長度講述自己的工作：三十秒的一句主張、三分鐘的問題與結論、十五分鐘的證據鏈與限制。考官的問題多數圍繞四件事：為何這個問題重要、為何相信數據、替代解釋如何排除、結論的邊界在哪裏。準備時應重讀自己論文的每一張圖，逐圖寫下「這張圖證明甚麼、不證明甚麼」；對答不出的地方，誠實承認並提出後續實驗，通常比含糊其詞更受尊重。口試不是背誦表演，而是同行之間檢驗判斷力的對話。

Viva preparation centres on telling your work at three lengths: a thirty-second claim, a three-minute problem and conclusion, and a fifteen-minute evidence chain with limits. Examiner questions mostly orbit four matters: why the problem matters, why the data should be believed, how alternative explanations were excluded, and where the conclusion's boundary lies. Prepare by rereading every figure and writing what it proves and does not prove; where you cannot answer, admitting it and proposing a follow-up experiment earns more respect than vagueness. The viva is not a recitation performance but a conversation among peers testing judgement.

研究倫理與安全是里程碑的一部分，而非附錄。納米材料涉及粉塵暴露、溶劑與廢液處置、雷射與高壓設備等風險，任何新合成路線都應先完成風險評估並確認廢棄物流程；數據方面，刪除異常值、選擇性報告批次或修飾圖像都必須有預先訂立且可公開辯護的理由。把安全評估、原始數據存檔與分析腳本納入每個里程碑的驗收清單，既保護自己與同僚，也使論文在被質疑時站得住腳。誠實記錄失敗批次，往往是後來理解機制的關鍵線索。

Research ethics and safety belong inside milestones, not in an appendix. Nanomaterials involve dust exposure, solvents and waste disposal, lasers, and high-pressure equipment; every new synthesis route needs a risk assessment and confirmed waste pathway first. On data, deleting outliers, selectively reporting batches, or adjusting images requires pre-established, publicly defensible reasons. Putting safety assessment, raw-data archiving, and analysis scripts into every milestone checklist protects you and colleagues and lets the thesis withstand scrutiny. Honestly recorded failed batches are often the key clue to understanding mechanism later.

## 十個問題的詳解 Detailed Solutions to the Ten Questions

### 詳解 1：主張錯誤時世界會如何不同

把主張寫成「若機制甲成立，改變變量 X 應使 Y 朝某方向移動；若機制乙成立，Y 應不動或反向」，實驗便有了判別力。許多開題報告只寫「研究 X 對 Y 的影響」，這種寫法任何結果都能事後圓說，因而無法被推翻，也無法累積知識。練習方法是為每個主張寫出對立預測表，並標明量測精度是否足以區分兩種預測；精度不足時，先改進量測或放大變量範圍，而不是急於收集數據。

Write the claim as: if mechanism A holds, changing variable X moves Y one way; if mechanism B holds, Y stays or moves oppositely. The experiment then has discriminating power. Many proposals only promise to study the effect of X on Y, a phrasing any outcome can rationalise afterwards, so nothing can be falsified and knowledge cannot accumulate. Practise by tabulating rival predictions for each claim and checking whether measurement precision can separate them; if not, improve the measurement or widen the variable range before collecting data.

### 詳解 2：不可缺失的對照組

判斷對照是否不可缺失，可用「移除測試」：拿走該對照後，是否仍有一個平凡解釋能完全說明結果？例如宣稱功能化提升活性，若沒有未功能化但經相同清洗流程的對照，提升可能只是清洗移除了抑制劑。對照的價值不在數量多，而在逐一封堵平凡解釋。設計時列出三個最無聊但最可能的替代原因——濃度差異、溫度漂移、表面污染——並確保每個都有對應對照或量測。

Judge a control by a removal test: without it, could a mundane explanation fully account for the result? Claiming functionalisation raises activity, for instance, requires an unfunctionalised control put through identical washing, or the gain may merely reflect inhibitor removal. Controls matter not by count but by blocking mundane explanations one by one. List the three dullest yet likeliest alternative causes — concentration differences, temperature drift, surface contamination — and ensure each has a matching control or measurement.

### 詳解 3：分布形狀與機制

平均粒徑相同而分布不同，可能意味著成核與生長的平衡完全不同：窄分布暗示爆發成核後均勻生長，寬分布或雙峰則暗示二次成核或聚集。若性質由大粒子主導，平均值會低估其貢獻；若失效由少數缺陷粒子觸發，平均值更會掩蓋風險。因此報告分布時應給出直方圖、中位數、四分位距與尾部行為，並討論分布形狀對機制的含義。只報平均加標準差，等於丟棄一半資訊。

Equal mean sizes with different distributions can imply entirely different nucleation and growth balances: narrow distributions suggest burst nucleation with uniform growth, while broad or bimodal ones suggest secondary nucleation or aggregation. If large particles dominate a property, the mean underestimates their contribution; if a few defective particles trigger failure, the mean hides the risk. Report histograms, median, interquartile range, and tail behaviour, and discuss what distribution shape implies for mechanism. Mean plus standard deviation alone discards half the information.

### 詳解 4：表面狀態的一致性

表面狀態一致性需要證據而非假設。可行做法包括：在合成後、儲存後與量測前各取一份樣品做表面敏感量測；記錄儲存氛圍、時間與光照；並在性質測試後回收樣品複查形貌與成分。若表面隨時間氧化或配體脫落，應把「樣品年齡」列為變量並固定量測窗口。論文方法章節寫明這些細節，看似繁瑣，卻是讓他人能重現工作的關鍵，也是口試中展示成熟度的機會。

Surface-state consistency needs evidence, not assumption. Practical steps include surface-sensitive measurement after synthesis, after storage, and before property testing; recording storage atmosphere, duration, and light exposure; and recovering samples after testing to recheck morphology and composition. If surfaces oxidise or ligands desorb over time, treat sample age as a variable and fix the measurement window. Detailing this in methods looks tedious but is key to reproducibility and a chance to show maturity in the viva.

### 詳解 5：效應量對比批間方差

統計顯著不等於物理重要。應同時報告效應量、批間標準差與儀器重複性，並問：效應是否大到在換一批樣品、換一位操作者後仍然存在？若效應只在單一批次內顯著，它可能只是該批次的偶然特性。圖表中把每個獨立批次畫成一個點、技術重複畫成較小符號，能讓讀者一眼分辨證據層級。這種呈現方式也迫使作者自己正視：真正的樣本量是批次數，不是量測次數。

Statistical significance is not physical importance. Report effect size, between-batch standard deviation, and instrument repeatability together, and ask whether the effect survives a new batch and a new operator. An effect significant only within one batch may be that batch's accident. Plotting each independent batch as one point and technical repeats as smaller symbols lets readers see the evidence hierarchy at a glance. It also forces authors to face the truth: the real sample size is the number of batches, not measurements.

### 詳解 6：區分等效的替代機制

當兩種機制預測相同趨勢時，需要尋找它們預測分歧的第二個觀測量：例如溫度依賴、濃度階數、同位素效應、時間解析動力學或空間分布。設計判別實驗前，先把兩種機制各自的全部預測列成表，找出差異最大且量測最容易的一項。若一時找不到判別方法，論文應把結論降格為「與機制甲一致，但未排除機制乙」，這種精確措辭在口試中遠勝過度宣稱。科學進步常來自承認等效性後設計出巧妙的區分實驗。

When two mechanisms predict the same trend, find a second observable where their predictions diverge: temperature dependence, concentration order, isotope effects, time-resolved kinetics, or spatial distribution. Before designing the discriminating experiment, tabulate every prediction of both mechanisms and pick the largest, easiest-to-measure difference. If no discriminator exists yet, downgrade the conclusion to consistent with mechanism A but not excluding B; such precise wording beats overclaiming in the viva. Scientific progress often begins by admitting equivalence, then designing a clever separation experiment.

### 詳解 7：取樣深度與選擇偏差

每種表徵方法都在「看」樣品的不同部分：穿透式量測看全體，表面量測看外層，顯微鏡看被選中的視野，單粒子方法看能被偵測到的子群體。偏差常來自樣品製備：乾燥造成的聚集、基底選擇性吸附、或只挑清晰視野拍照。應對方法是報告製備流程、隨機取樣規則與被排除數據的比例，並在可能時用原位或液相方法交叉驗證。討論章節主動交代這些偏差，顯示作者理解自己證據的邊界。

Each characterisation method sees a different part of the sample: transmission methods see the whole, surface methods the outer layer, microscopy selected fields, and single-particle methods the detectable subpopulation. Bias often enters through preparation: drying-induced aggregation, selective substrate adsorption, or photographing only clear fields. Counter it by reporting preparation, random sampling rules, and excluded-data fractions, cross-validating with in situ or liquid-phase methods where possible. Volunteering these biases in the discussion shows the author understands the boundary of the evidence.

### 詳解 8：三張圖的論文故事

三張圖測試是編輯紀律的練習：第一張圖建立問題與樣品可信度，第二張圖呈現核心效應與對照，第三張圖提供機制判別或普適性證據。若三張圖講不清故事，通常不是圖太少，而是主張太多或證據鏈有斷口。把其餘圖表移入附錄並不丟臉；主文保持論證清晰，附錄保存完整記錄，兩者分工正是成熟論文的樣貌。寫作中期做一次三圖測試，往往能省下後期大改的時間。

The three-figure test is an exercise in editorial discipline: figure one establishes the problem and sample credibility, figure two presents the core effect with controls, and figure three gives mechanism discrimination or generality. If three figures cannot tell the story, the problem is usually too many claims or a broken evidence chain, not too few figures. Moving other material to an appendix is no disgrace; a clear main argument with complete archived records is exactly what a mature thesis looks like. Running this test mid-writing often saves major restructuring later.

### 詳解 9：陰性結果與止損條件

陰性結果的價值取決於實驗的判別力：設計良好、精度足夠而未見效應，能排除一類機制並指導後人；設計含糊的陰性結果則甚麼也沒排除。止損條件應在開題時寫明，例如「若三個獨立批次均未重現趨勢，或關鍵訊號低於檢測限兩倍，則轉向備案題目」。預先約定能避免沉沒成本綁架判斷，也讓導師在轉向決策中有共同依據。把陰性結果寫入論文討論，同樣是學術貢獻。

A negative result's value depends on discriminating power: a well-designed, sufficiently precise null excludes a class of mechanisms and guides successors, while a vague null excludes nothing. Stop-loss conditions belong in the proposal, for example pivoting if three independent batches fail to reproduce a trend or a key signal stays below twice the detection limit. Pre-agreement prevents sunk costs from hijacking judgement and gives supervisor and student shared grounds for pivoting. Writing negative results into the discussion is itself a scholarly contribution.

### 詳解 10：設計規則的失效邊界

一條好的設計規則應同時陳述適用範圍與預期失效方式。例如「增加殼層厚度可提升穩定性」可能在殼層開裂、電荷傳輸受阻或界面應力累積時失效；指出失效邊界，規則才從經驗口號變成可檢驗的知識。口試中主動提出邊界條件，顯示作者思考過遷移性而非只守著自己的樣品。未來工作章節也應由此出發：每個建議實驗都對應一個邊界問題，而非泛泛的「進一步研究」。

A good design rule states its scope and expected failure mode together. Increasing shell thickness may improve stability until the shell cracks, charge transport is blocked, or interface stress accumulates; naming the failure boundary turns an empirical slogan into testable knowledge. Volunteering boundary conditions in the viva shows the author has considered transferability beyond their own samples. Future-work sections should start here too: each proposed experiment answers a boundary question, rather than gesturing at further study in general.

## 綜合：由學生到研究者的轉變 Synthesis — From Student to Researcher

回顧全篇，碩士論文研究訓練的本質，是學會在不確定中做可辯護的決策：問題要收窄到可檢驗，證據要組成鏈而非堆成山，分布與批次要當作物理量，表面狀態要當作變量，時間要當作有限資源。這些習慣在畢業後無論走向博士研究、工業界研發或數據工作都同樣適用。論文的最終產品不只是那本裝訂好的文件，而是能獨立判斷「甚麼證據足以支持甚麼主張」的人。帶著這個標準回看自己的草稿，每一章都應能回答：這一章讓哪個主張變得更可信？

Looking back, MPhil thesis training is essentially learning to make defensible decisions under uncertainty: narrowing questions until testable, building evidence into chains rather than piles, treating distributions and batches as physical quantities, surface state as a variable, and time as a finite resource. These habits serve equally in doctoral research, industrial development, or data work after graduation. The final product is not only the bound document but a person who can judge independently what evidence suffices for what claim. Reviewing your draft by that standard, every chapter should answer: which claim does this chapter make more credible?

```mermaid
timeline
    title 研究者成長 Researcher growth
    開題 Proposal : 問題成形 Question formed
    預實驗 Pilot : 方差已知 Variance known
    正式數據 Data : 證據成鏈 Evidence chained
    寫作 Writing : 主張收斂 Claims converge
    口試 Viva : 判斷受檢 Judgement examined
```

提交前的最後檢查應包括四個層面。學術層面：主張、證據與限制是否一致，圖表數字能否追溯到原始數據。格式層面：引用、圖表編號、縮寫表與目錄是否完整且符合當年規定。行政層面：提交期限、表格與委員會安排是否已與相關辦公室確認，而非憑記憶。個人層面：口試講述是否練習過三種長度，常見質疑是否備有圖表支援。四層都通過，才算真正完成；任何一層的疏漏，都可能讓數年的研究在最後一公里打折。

The final pre-submission check spans four layers. Academically: do claims, evidence, and limits agree, and can every figure trace back to raw data? Formally: are citations, figure numbering, abbreviation lists, and contents complete and compliant with current rules? Administratively: have deadlines, forms, and committee arrangements been confirmed with the relevant office rather than recalled from memory? Personally: have you practised the three telling lengths, with figures ready for common challenges? Only when all four layers pass is the work truly finished; a lapse in any one can discount years of research in the final kilometre.

## 附錄：每週節奏與自查清單 Appendix — Weekly Rhythm and Self-Check List

穩定的每週節奏比偶爾的通宵更能保護論文進度。建議把一週分成實驗日、分析日與寫作日，並在週末用半小時更新實驗日誌索引、備份原始數據、寫下下週的三個優先事項。與導師會面前準備一頁紙：本週做了甚麼、數據說甚麼、卡在哪裏、需要甚麼決定；會後把決定與期限記錄下來。這種節奏看似平凡，卻能在數月尺度上累積成可靠的進展，也讓問題在變大之前被看見。

A steady weekly rhythm protects thesis progress better than occasional all-nighters. Divide the week into experiment days, analysis days, and writing days, and spend half an hour at week's end updating the laboratory notebook index, backing up raw data, and writing next week's three priorities. Before supervisor meetings prepare one page: what was done, what the data say, where you are stuck, and what decision is needed; afterwards record decisions and deadlines. This rhythm looks ordinary but compounds into reliable progress over months and surfaces problems before they grow.

| # | 自查項目 Self-check item | 完成標準 Completion standard |
|---|---|---|
| 1 | 主張句 Claim sentence | 一句話可證偽 One falsifiable sentence |
| 2 | 對立預測 Rival predictions | 已列表 Tabulated |
| 3 | 文獻地圖 Literature map | 五層齊全 Five layers complete |
| 4 | 最接近文獻 Closest prior work | 差異一句話 Difference in one sentence |
| 5 | 設計表 Design table | 無空格 No blank cells |
| 6 | 對照組 Controls | 封堵平凡解釋 Mundane explanations blocked |
| 7 | 預實驗 Pilot | 方差已估計 Variance estimated |
| 8 | 批次數 Batch number | 由效應量推導 Derived from effect size |
| 9 | 隨機化 Randomisation | 量測次序已隨機 Order randomised |
| 10 | 盲化 Blinding | 圖像分析已盲化 Image analysis blinded |
| 11 | 排除標準 Exclusion criteria | 事前寫明 Written in advance |
| 12 | 批次編號 Batch identifiers | 貫穿所有量測 Through all measurements |
| 13 | 分布報告 Distribution reporting | 直方圖與中位數 Histogram and median |
| 14 | 表面狀態 Surface state | 三時點複查 Checked at three time points |
| 15 | 樣品年齡 Sample age | 已記錄或固定 Recorded or fixed |
| 16 | 原始數據 Raw data | 連元數據存檔 Archived with metadata |
| 17 | 分析腳本 Analysis scripts | 可重現圖表 Figures reproducible |
| 18 | 誤差棒 Error bars | 定義已寫明 Definition stated |
| 19 | 擬合報告 Fitting report | 峰形與殘差 Peak shape and residuals |
| 20 | 陰性結果 Negative results | 已記錄並討論 Recorded and discussed |
| 21 | 止損條件 Stop-loss | 開題時已約定 Agreed at proposal |
| 22 | 風險登記 Risk register | 每月更新 Updated monthly |
| 23 | 安全評估 Safety assessment | 新路線先評估 Assessed before new routes |
| 24 | 廢棄物流程 Waste pathway | 已確認 Confirmed |
| 25 | 方法章節 Methods chapter | 與實驗平行寫 Written in parallel |
| 26 | 圖表標題 Captions | 自成一體 Standalone |
| 27 | 三圖測試 Three-figure test | 故事成立 Story holds |
| 28 | 章節首句 Section openings | 結論先行 Conclusion first |
| 29 | 限制討論 Limits discussion | 主動交代 Volunteered |
| 30 | 引用核實 Citation check | 逐條查證 Verified item by item |
| 31 | 版本存檔 Version archive | 里程碑帶日期 Dated at milestones |
| 32 | 意見回應 Comment responses | 逐條記錄 Itemised |
| 33 | 行政確認 Administration | 向辦公室確認 Confirmed with office |
| 34 | 三種講述 Three tellings | 已練習 Practised |
| 35 | 逐圖自問 Figure interrogation | 證明與不證明 Proves and does not prove |
| 36 | 備份 Backup | 異地一份 Off-site copy |
| 37 | 數據字典 Data dictionary | 欄位有定義 Fields defined |
| 38 | 儀器校正 Calibration | 標準已記錄 Standard recorded |
| 39 | 檢測限 Detection limit | 已量測 Measured |
| 40 | 未來工作 Future work | 對應邊界問題 Tied to boundary questions |

清單的用法不是逐項打勾交差，而是在每個里程碑挑出最弱的三項優先修補。若主張句寫不出來，先停實驗回到文獻；若原始數據無法追溯，先停寫作整理存檔；若風險登記表數月未更新，先與導師重新對齊時間表。把清單當作儀表板而非考試卷，研究管理便從焦慮來源變成判斷工具。

Use the list not as box-ticking but by picking the three weakest items at each milestone for priority repair. If the claim sentence will not come, pause experiments and return to literature; if raw data cannot be traced, pause writing and fix the archive; if the risk register is months stale, realign the timetable with your supervisor. Treated as a dashboard rather than an exam paper, research management turns from a source of anxiety into an instrument of judgement.

### 數據治理速記 Data Governance Notes

- 命名規則：日期、批次、方法、版本四要素齊全。Naming: date, batch, method, version all present.
- 原始檔唯讀：處理結果另存新檔。Raw files read-only; processed results saved separately.
- 元數據隨行：條件與設定跟隨數據。Metadata travels with the data.
- 備份三份：本機、實驗室、異地。Three backups: local, laboratory, off-site.
- 腳本版本：每次出圖記錄版本。Script version recorded for every figure.
- 排除記錄：被排除數據留痕。Excluded data leave a trace.
- 單位寫明：圖軸與表格皆標單位。Units stated on axes and tables.
- 誤差定義：標準差或標準誤分清。Error definition: standard deviation versus standard error.
- 樣本量分層：批次與技術重複分開。Sample size layered: batches versus technical repeats.
- 圖像處理：全局調整並申報。Image processing global and declared.
- 引用核實：讀過才引用。Cite only what was read.
- 安全先行：新路線先評估。Safety first: assess new routes before starting.
- 廢液分類：按規定容器收集。Waste sorted into prescribed containers.
- 儀器預約：關鍵量測預留緩衝。Instrument booking with buffer for key measurements.
- 會議記錄：決定與期限當日寫下。Meeting decisions and deadlines recorded same day.
- 草稿存檔：里程碑版本不覆寫。Milestone drafts never overwritten.
- 口試圖包：常見質疑備圖。Viva figure pack ready for common challenges.
- 行政查證：規定以正式文件為準。Regulations verified against official documents.
- 轉向依據：止損條件事前約定。Pivots grounded in pre-agreed stop-loss conditions.
- 失敗日誌：失敗批次誠實記錄。Failed batches recorded honestly.

## References 參考文獻

- Feynman (1960), "There's Plenty of Room at the Bottom", *Engineering and Science* 23(5), 22–36.
- Bragg (1913), "The Diffraction of Short Electromagnetic Waves by a Crystal", *Proceedings of the Cambridge Philosophical Society* 17, 43–57.
- Scherrer (1918), "Bestimmung der Größe und der inneren Struktur von Kolloidteilchen mittels Röntgenstrahlen", *Nachrichten von der Gesellschaft der Wissenschaften zu Göttingen*, 98–100.
- Binnig (1982), with Rohrer, Gerber, and Weibel, "Surface Studies by Scanning Tunneling Microscopy", *Physical Review Letters* 49, 57–61.
- Kroto (1985), with Heath, O'Brien, Curl, and Smalley, "C60: Buckminsterfullerene", *Nature* 318, 162–163.
- Eigler (1990), with Schweizer, "Positioning Single Atoms with a Scanning Tunnelling Microscope", *Nature* 344, 524–526.
- Iijima (1991), "Helical Microtubules of Graphitic Carbon", *Nature* 354, 56–58.
- Novoselov (2004), with Geim and co-authors, "Electric Field Effect in Atomically Thin Carbon Films", *Science* 306, 666–669.
- Whitesides (2005), "Nanoscience, Nanotechnology, and Chemistry", *Small* 1, 172–179.

以上文獻是納米科學的代表性里程碑，用於示範引用格式與歷史脈絡；撰寫自己的論文時，應以實際閱讀並核對過的文獻為準，逐條核實作者、年份、期刊與頁碼，切勿抄錄未查證的條目。行政規定、學分與提交要求不在本檔案範圍之內，必須查閱所屬大學與學系的正式文件。

The references above are representative milestones in nanoscience, included to model citation format and historical context; in your own thesis, cite only literature you have actually read and verified, checking authors, year, journal, and pages item by item, and never copy unverified entries. Administrative regulations, credits, and submission requirements fall outside this file and must be checked in the official documents of your university and department.
