# PHYS 2090X — Directed Studies I 專題研究（一）

> HKUST BSc Physics elective · 在導師指導下進行的獨立研究 · Bilingual 深度自學檔案 · 中英對照

## 導論 Introduction

專題研究是由解已知答案的習題，過渡到生產無人知曉答案的知識。核心技能包括：選一個可行且值得做的問題、在收集數據前先做文獻綜述、設計一個事先理解其失效模式的方法、保持他人可重現的記錄、誠實溝通結果包括負結果。Stokes（1997）把理想稱為巴斯德象限：同時由基礎理解與實際用途驅動的研究。

Directed studies is the transition from solving problems with known answers to producing knowledge whose answer nobody yet knows. The core skills include choosing a question that is feasible and worthwhile, reviewing the literature before collecting data, designing a method whose failure modes are understood in advance, keeping records that another person could reproduce, and communicating results honestly, including negative results. Stokes (1997) called the ideal Pasteur's quadrant: research driven simultaneously by fundamental understanding and practical use.

本檔案把一學期的專題拆成可管理的里程碑：問題定義、文獻綜述、方法設計、執行與記錄、分析、寫作與匯報。每個階段都有交付物與檢查標準，避免學期末才發現方向錯誤。研究管理的本質是風險管理：最貴的錯誤是做了三個月才發現問題已被解決、方法不可行或數據不可用；所有程序設計都是為了讓這些錯誤盡早暴露。

This file breaks a one-semester project into manageable milestones: question definition, literature review, method design, execution and record-keeping, analysis, and writing and presentation. Each stage has deliverables and checking criteria, avoiding discovering only at the end of the semester that the direction was wrong. The essence of research management is risk management: the most expensive error is working for three months only to discover that the problem has already been solved, the method is infeasible, or the data are unusable; all procedural design exists to expose these errors as early as possible.

## 雙語概念表 Bilingual Concept Table

| English | 中文 | Meaning / 意義 |
|---|---|---|
| Research question | 研究問題 | 可檢驗、可回答的明確提問 |
| Literature review | 文獻綜述 | 系統整理前人工作與知識缺口 |
| Hypothesis | 假設 | 可被數據推翻的預測陳述 |
| Milestone | 里程碑 | 有交付物與日期的階段目標 |
| Reproducibility | 可重複性 | 相同數據與方法得相同結果 |
| Replication | 重現驗證 | 新數據重做得一致結論 |
| Negative result | 負結果 | 未發現預期效應的結果 |
| Pre-registration | 預先登記 | 收集數據前公開分析計劃 |
| Version control | 版本控制 | 追蹤檔案變更歷史，如 Git |
| Advisor | 導師 | 指導研究的教師 |
| FINER criteria | FINER 準則 | 可行、有趣、新穎、合倫理、相關 |
| Effect size | 效應量 | 現象大小的標準化量度 |
| Statistical power | 統計功效 | 真有效應時檢出的概率 |
| Data management plan | 數據管理計劃 | 數據儲存、備份與分享安排 |
| Research integrity | 研究誠信 | 誠實記錄與報告的規範 |

## 問題 1：5 個核心心智模型 Five Core Mental Models

### 模型一：研究即反問題 Research as inverse problem

正問題是由理論預測觀測，反問題是由觀測推斷世界。研究設計就是安排觀測，使推斷盡可能唯一：控制變量、排除混淆、預先想好甚麼結果會推翻假設。設計時問「甚麼數據會令我改變想法」，答不出來的研究不值得做。

A forward problem predicts observations from theory, whereas an inverse problem infers the world from observations. Research design is arranging observations so that the inference is as unique as possible: controlling variables, excluding confounders, and thinking in advance about what result would overturn the hypothesis. When designing, ask "What data would make me change my mind?"; research that cannot answer that is not worth doing.

### 模型二：巴斯德象限 Pasteur's quadrant

Stokes（1997）以「追求基礎理解」與「追求實際用途」兩軸劃分研究：玻爾象限純基礎、愛迪生象限純應用、巴斯德象限兩者兼備。專題選題時定位自己所在象限，有助於向導師與評審說明價值，也避免既不深也不用的中間地帶。

Stokes (1997) divided research using the two axes of "pursuing fundamental understanding" and "pursuing practical use": Bohr's quadrant is purely basic, Edison's quadrant is purely applied, and Pasteur's quadrant combines both. When choosing a project topic, locating the quadrant you are in helps you explain its value to your advisor and examiners, and also avoids the middle ground that is neither deep nor useful.

### 模型三：可重複性是認識論問題 Reproducibility as epistemology

Open Science Collaboration（2015）重做一百項心理學研究，只有約三成六得到顯著的相同方向結果。這不是某學科的醜聞，而是提醒：低功效、多重分析與發表偏差會系統性污染文獻。物理專題的對策是預先登記分析計劃、公開數據與程式碼、報告全部嘗試而非只報告成功者。

The Open Science Collaboration (2015) repeated one hundred psychology studies, and only about thirty-six percent obtained a significant result in the same direction. This is not a scandal of one discipline, but a reminder: low power, multiple analyses, and publication bias systematically contaminate the literature. The countermeasures for a physics project are to pre-register the analysis plan, make the data and code public, and report all attempts rather than only the successful ones.

### 模型四：貝氏更新 Bayesian updating

研究進展是信念的序貫更新：先驗乘似然得後驗，後驗成為下一輪先驗。把「我有多相信這個解釋」量化，能避免兩個極端——一次失敗就放棄正確方向，或無視證據死守錯誤假設。寫研究日誌時記錄每次更新的理由，期末寫作便有完整推理鏈。

Research progress is the sequential updating of belief: the prior multiplied by the likelihood gives the posterior, and the posterior becomes the prior for the next round. Quantifying "how much do I believe this explanation" avoids two extremes: abandoning the correct direction after a single failure, or ignoring the evidence and stubbornly holding on to a wrong hypothesis. When writing the research log, record the reason for each update, and the end-of-term writing will then have a complete chain of reasoning.

### 模型五：引文網絡即知識圖譜 Citation network as knowledge graph

文獻不是清單而是圖：節點是論文，邊是引用。奠基節點被廣泛引用、前沿節點引用最新工作、橋樑節點連結兩個子領域。讀文獻時繪製這張圖，能看見知識缺口的位置——缺口正是專題問題的來源。

Literature is not a list but a graph: the nodes are papers and the edges are citations. Foundation nodes are widely cited, frontier nodes cite the newest work, and bridge nodes connect two subfields. When reading the literature, drawing this graph lets you see where the knowledge gaps are, and those gaps are precisely the source of project questions.

## 形式化模型 Formal Models

貝氏更新（勝算形式）：

Bayesian updating (odds form):

$$\frac{P(H\mid D)}{P(\neg H\mid D)}=\frac{P(H)}{P(\neg H)}\times\frac{P(D\mid H)}{P(D\mid\neg H)}$$

驗算：先驗概率 $0.1$（勝算 $1/9\approx0.111$），實驗似然比為 $9$，後驗勝算 $=1$，即後驗概率 $0.5$。再做一次相同強度且獨立的實驗，勝算變 $9$，概率 $0.9$。這顯示獨立重現的證據累積速度，也顯示單次實驗很少足以定案。

Check: the prior probability is $0.1$ (odds $1/9\approx0.111$), the experimental likelihood ratio is $9$, and the posterior odds are $=1$, that is, a posterior probability of $0.5$. Doing another experiment of the same strength and independent of the first makes the odds $9$ and the probability $0.9$. This shows the speed at which evidence from independent replication accumulates, and also shows that a single experiment is rarely enough to settle the matter.

統計功效的樣本量公式（兩組比較、效應量 $d$、顯著水準 $\alpha$、功效 $1-\beta$）：

Sample-size formula for statistical power (two-group comparison, effect size $d$, significance level $\alpha$, power $1-\beta$):

$$n\approx\frac{2\left(z_{1-\alpha/2}+z_{1-\beta}\right)^2}{d^2}$$

驗算：$\alpha=0.05$ 時 $z=1.96$，功效 $0.8$ 時 $z=0.84$，和為 $2.80$，平方 $7.84$。效應量 $d=0.5$ 時每組 $n\approx2\times7.84/0.25\approx62.7$，即每組約 63 個樣本。效應量減半至 $0.25$，樣本量變四倍約 251，這是專題可行性評估最常用的算術。

Check: when $\alpha=0.05$, $z=1.96$; when the power is $0.8$, $z=0.84$; the sum is $2.80$ and its square is $7.84$. With an effect size of $d=0.5$, each group has $n\approx2\times7.84/0.25\approx62.7$, that is, about 63 samples per group. If the effect size is halved to $0.25$, the sample size quadruples to about 251; this is the arithmetic most commonly used in assessing project feasibility.

FINER 評分量表（每項 0–2 分，總分 10）：

FINER scoring rubric (each item 0-2 points, total score 10):

$$\text{FINER}=F_{\text{feasible}}+I_{\text{interesting}}+N_{\text{novel}}+E_{\text{ethical}}+R_{\text{relevant}}$$

里程碑完成率與進度偏差：

Milestone completion rate and schedule deviation:

$$\text{Progress}=\frac{\text{已完成里程碑權重}}{\text{總權重}},\qquad \text{偏差}=\text{實際進度}-\text{計劃進度}$$

資訊準則比較模型（Akaike, 1974）：

Information criterion for comparing models, Akaike (1974):

$$\mathrm{AIC}=2k-2\ln\hat{L}$$

其中 $k$ 為參數數目、$\hat{L}$ 為最大似然；AIC 較小者較佳，懲罰過度擬合。

Here $k$ is the number of parameters and $\hat{L}$ is the maximum likelihood; a smaller AIC is better, penalising overfitting.

## 問題 2：3 個根本分歧 Three Fundamental Disagreements

### 分歧一：理論、實驗、計算何者優先？ Theory, experiment, or computation first?

- **理論派最強論點**：沒有理論框架，數據只是數字；預測先行才能設計有判別力的實驗，歷史上電磁波與反物質都是理論先行。
- **實驗派最強論點**：自然是最終裁判，超導、宇宙加速膨脹等重大發現都來自觀測意外；理論可以在錯誤方向上精緻化多年。
- **計算派最強論點**：模擬是第三條路，能探索實驗不可及的參數區、檢驗理論的全部後果，氣候與材料科學已證明其不可替代。
- **裁決方向**：成熟專題三者循環：理論給預測、計算給可行性、實驗給裁決，次序依問題而定。

- **Strongest argument of the theory camp**: without a theoretical framework, data are merely numbers; putting prediction first is what makes it possible to design discriminating experiments, and historically both electromagnetic waves and antimatter were cases of theory coming first.
- **Strongest argument of the experiment camp**: nature is the final judge, and major discoveries such as superconductivity and the accelerated expansion of the universe all came from observational surprises; theory can be refined for years in a wrong direction.
- **Strongest argument of the computation camp**: simulation is a third path, able to explore parameter regions inaccessible to experiment and to test all the consequences of a theory, and climate science and materials science have already proved it irreplaceable.
- **Direction of adjudication**: a mature project cycles through all three: theory gives predictions, computation gives feasibility, and experiment gives the verdict, with the order depending on the question.

### 分歧二：個人天才還是團隊科學？ Individual genius versus team science

- **個人派**：突破性想法常來自個人深度思考，團隊共識會磨平原創性；愛因斯坦 1905 年的論文是個人工作的典範。
- **團隊派**：現代儀器與數據規模超出個人能力，LIGO 與大型強子對撞機的發現依賴數千人協作；團隊也提供內部批判，減少錯誤。
- **裁決方向**：專題階段個人負責完整推理鏈，但主動尋求團隊式批判——同儕討論、導師會議、公開匯報。

- **Individual camp**: breakthrough ideas often come from an individual's deep thinking, and team consensus flattens originality; Einstein's 1905 papers are the exemplar of individual work.
- **Team camp**: the scale of modern instruments and data exceeds individual capacity, and the discoveries of LIGO and the Large Hadron Collider rely on the collaboration of thousands of people; a team also provides internal criticism, reducing errors.
- **Direction of adjudication**: at the project stage, the individual is responsible for the complete chain of reasoning, but should actively seek team-style criticism: peer discussion, advisor meetings, and public presentations.

### 分歧三：好奇心驅動還是任務驅動？ Curiosity-driven versus mission-driven

- **好奇心派**：基礎研究的事後價值不可預測，雷射與核磁共振都源於純好奇探索；以短期用途篩選會扼殺突破。
- **任務派**：資源有限，氣候與健康等迫切問題需要定向研究；巴斯德象限顯示用途導向同樣能產生基礎知識。
- **裁決方向**：專題選題用 FINER 平衡兩者，向評審說明時同時陳述知識缺口與潛在用途。

- **Curiosity camp**: the ex post value of basic research is unpredictable, and both lasers and magnetic resonance imaging originated in purely curiosity-driven exploration; screening by short-term use would kill breakthroughs.
- **Mission camp**: resources are limited, and urgent problems such as climate and health need directed research; Pasteur's quadrant shows that a use orientation can likewise produce basic knowledge.
- **Direction of adjudication**: use FINER to balance the two when choosing a project topic, and when explaining it to examiners, state both the knowledge gap and the potential use at the same time.

## 問題 3：10 個深度理解問題 Ten Probing Questions

1. 如何設計六個月研究計劃並訂立可量度的里程碑？
2. 為何文獻綜述必須在收集數據之前完成？
3. 兩篇論文結論衝突時，如何系統地裁決？
4. 為何研究問題的質量決定專題成敗？
5. 實驗失敗後如何區分執行錯誤與假設錯誤？
6. 時間管理為何是完成專題的最強預測因子？
7. 選導師為何不只看研究題目？
8. 如何區分真實發現與 p 值操弄？
9. 程式碼與數據備份為何屬於研究誠信？
10. 負結果如何寫成有價值的報告？

1. How do you design a six-month research plan and set measurable milestones?
2. Why must the literature review be completed before data collection?
3. When the conclusions of two papers conflict, how do you adjudicate systematically?
4. Why does the quality of the research question determine the success or failure of the project?
5. After an experiment fails, how do you distinguish an execution error from a hypothesis error?
6. Why is time management the strongest predictor of completing the project?
7. Why should choosing an advisor not look only at the research topic?
8. How do you distinguish a genuine discovery from p-value manipulation?
9. Why do code and data backups belong to research integrity?
10. How do you write a negative result into a valuable report?

## 深入 1：研究問題設計 Research Question Design

好問題的特徵：明確（變量與關係寫清）、可檢驗（有數據能推翻）、可行（資源與時間內完成）、有缺口（文獻未答）。用 FINER 量表評分，總分低於六分應改題而非硬做。把大問題拆成子問題，每個子問題對應一個里程碑與交付物；拆不下去的問題通常尚未想清。

The characteristics of a good question are: explicit (the variables and relationships are written clearly), testable (there are data that could overturn it), feasible (it can be completed within the resources and time available), and having a gap (the literature has not answered it). Score it with the FINER rubric; if the total score is below six points, you should change the topic rather than force it through. Split a large question into sub-questions, each corresponding to a milestone and a deliverable; a question that cannot be split down has usually not yet been thought through clearly.

寫問題陳述用一頁紙：背景三句、缺口一句、問題一句、方法三句、預期貢獻一句、風險與備案兩句。導師在五分鐘內讀完並指出最大風險，這頁紙就是專題的合約。範例：以機器學習分類恆星光譜，缺口是低信噪比下的分類準確率，問題是某架構能否在信噪比低於十時保持九成準確率，方法用公開光譜數據加合成噪聲，風險是數據量不足，備案是數據增強。

Write the question statement on one page: three sentences of background, one sentence for the gap, one sentence for the question, three sentences for the method, one sentence for the expected contribution, and two sentences for risks and the fallback. The advisor reads it within five minutes and points out the largest risk; this page is the project's contract. Example: using machine learning to classify stellar spectra, the gap is classification accuracy under a low signal-to-noise ratio, the question is whether a certain architecture can maintain ninety percent accuracy when the signal-to-noise ratio is below ten, the method uses public spectral data plus synthetic noise, the risk is insufficient data volume, and the fallback is data augmentation.

問題演化是正常的，但每次改題要記錄理由與日期，避免期末無法解釋方向變化。改題成本隨時間上升，第三週前改題便宜，第十週改題昂貴，這是里程碑前置的理由。

Question evolution is normal, but every change of topic should have its reason and date recorded, to avoid being unable at the end of the term to explain the change of direction. The cost of changing topic rises with time: changing topic before the third week is cheap, and changing topic in the tenth week is expensive; this is the reason for front-loading the milestones.

## 深入 2：文獻綜述方法 Literature Review Methodology

綜述步驟：定義檢索詞與數據庫、篩選標題摘要、精讀核心論文、繪製引文圖、寫缺口陳述。精讀用 BACK 法：背景、假設、主張、關鍵圖表。綜述的產出不是論文摘要堆疊，而是按主題組織的論證：已知甚麼、爭議甚麼、缺甚麼、你的專題補哪一塊。

Review steps: define the search terms and databases, screen titles and abstracts, read the core papers closely, draw the citation graph, and write the gap statement. Close reading uses the BACK method: background, assumptions, claims, and key figures and tables. The output of a review is not a stack of paper summaries, but an argument organised by theme: what is known, what is disputed, what is missing, and which piece your project fills.

未知之未知（unknown unknowns）靠引文圖的邊緣發現：與核心簇弱連結的論文常帶來跨領域方法。每週固定兩小時追蹤新文獻，用引用提醒而非漫無目的瀏覽。記錄檢索策略本身——數據庫、關鍵詞、日期、納入排除標準——使綜述可重現，這是系統性綜述與隨意閱讀的分界。

Unknown unknowns are discovered through the edges of the citation graph: papers weakly linked to the core cluster often bring in cross-disciplinary methods. Set aside a fixed two hours each week to track new literature, using citation alerts rather than aimless browsing. Record the search strategy itself, namely the databases, keywords, dates, and inclusion and exclusion criteria, so that the review is reproducible; this is the dividing line between a systematic review and casual reading.

衝突文獻的裁決：比較樣本、方法、功效與分析選擇，多數衝突源於方法差異而非誰造假。寫綜述時並列呈現衝突並提出你的專題如何判別，這正是問題價值的證明。

Adjudicating conflicting literature: compare the samples, methods, power, and analysis choices; most conflicts originate in method differences rather than in someone fabricating results. When writing the review, present the conflicts side by side and propose how your project will discriminate between them; this is precisely the proof of the question's value.

## 深入 3：研究方法與可重現性 Methodology and Reproducibility

方法設計先寫失效模式清單：儀器漂移、樣本污染、程式錯誤、分析自由度。每項失效模式配一個對策：校準程序、對照組、單元測試、預先登記。對照與盲法是物理實驗的傳統強項，計算專題則靠隨機種子固定、環境版本鎖定與數據校驗和。

Method design begins by writing a list of failure modes: instrument drift, sample contamination, program errors, and analysis degrees of freedom. Each failure mode is paired with a countermeasure: calibration procedures, control groups, unit tests, and pre-registration. Controls and blinding are the traditional strengths of physics experiments, whereas computational projects rely on fixing random seeds, locking environment versions, and data checksums.

版本控制工作流：程式碼與寫作入 Git，每日提交、里程碑打標籤；數據與程式碼分開存放，大檔案用專門儲存並記錄校驗和；期末把倉庫歸檔並取得持久識別符，使報告中的每個數字都能追溯到確切的程式版本。研究日誌記錄每日進度、決策與理由，是期末寫作與誠信審查的依據。

Version-control workflow: code and writing go into Git, with daily commits and tags at milestones; data and code are stored separately, and large files use dedicated storage with checksums recorded; at the end of the term, archive the repository and obtain a persistent identifier, so that every number in the report can be traced back to the exact program version. The research log records daily progress, decisions, and reasons, and is the basis for end-of-term writing and integrity review.

可重現性檢查清單：原始數據唯讀保存、處理步驟全自動化、隨機種子記錄、軟件版本記錄、圖表由程式生成而非手改。做到這五項，他人重現你的結果只需一條指令。

Reproducibility checklist: raw data are stored read-only, processing steps are fully automated, random seeds are recorded, software versions are recorded, and figures are generated by program rather than edited by hand. If these five items are achieved, others need only one command to reproduce your result.

## 深入 4：科研溝通 Communication Pipeline

溝通管線：研究日誌（每日）→ 導師會議（每週或雙週）→ 中期匯報 → 期末報告與演講 → 公開歸檔。每級溝通的聽眾與深度不同，但核心敘事一致：問題、方法、證據、意義、限制。導師會議前寄一頁進度摘要，會議時間用於決策而非匯報流水帳。

Communication pipeline: research log (daily), then advisor meetings (weekly or biweekly), then the midterm presentation, then the final report and talk, then public archiving. The audience and depth of each level of communication differ, but the core narrative is consistent: question, method, evidence, significance, and limitations. Send a one-page progress summary before an advisor meeting, so that meeting time is used for decisions rather than reciting a running account.

寫作結構：標題陳述結論、摘要含問題方法結果意義、引言建立缺口、方法可重現、結果只陳述不詮釋、討論詮釋並承認限制、結論回答開頭的問題。圖表標題寫結論句，誤差棒必須定義。負結果的寫法：報告功效與效應量上限，把「沒發現」轉化為「效應若存在必小於某值」的定量陳述，這是有價值的知識。

Writing structure: the title states the conclusion, the abstract contains the question, method, results, and significance, the introduction establishes the gap, the methods are reproducible, the results only state without interpreting, the discussion interprets and acknowledges limitations, and the conclusion answers the opening question. Figure and table titles are written as conclusion sentences, and error bars must be defined. The way to write a negative result is to report the power and the upper bound on the effect size, converting "did not find it" into the quantitative statement "if the effect exists, it must be smaller than a certain value"; this is valuable knowledge.

學術誠信：引用他人想法、數據與程式碼必須致謝；不捏造、不篡改、不選擇性隱藏；合作貢獻如實申報。誠信違規的代價是整個研究生涯，任何短期收益都不值得。

Academic integrity: citing other people's ideas, data, and code must be acknowledged; do not fabricate, do not falsify, and do not selectively hide; declare collaborative contributions truthfully. The cost of an integrity violation is an entire research career, and no short-term gain is worth it.

## 深入 5：時間管理與專題週期 Time Management and Project Lifecycle

六個月計劃範例：第一月文獻與問題定義，第二月方法設計與試點，第三至四月執行與數據收集，第五月分析，第六月寫作與匯報。每階段留兩成緩衝應付意外；試點階段的目的是盡早暴露方法問題，試點失敗是成功的前置投資。

Six-month plan example: the first month is literature and question definition, the second month is method design and a pilot, the third to fourth months are execution and data collection, the fifth month is analysis, and the sixth month is writing and presentation. Leave a twenty percent buffer in each stage to cope with surprises; the purpose of the pilot stage is to expose method problems early, and a pilot failure is an upfront investment in success.

每週節奏：週一訂本週交付物、每日研究日誌、週五檢討進度偏差並調整下週計劃。進度偏差連續兩週為負，就要縮減範圍而非加班硬撐——範圍可談判，質量不可。導師選擇看指導風格與回饋速度多於題目熱度：回饋慢的導師使專題在錯誤方向上走得更遠。

Weekly rhythm: on Monday set this week's deliverables, keep a daily research log, and on Friday review the progress deviation and adjust next week's plan. If the progress deviation is negative for two consecutive weeks, reduce the scope rather than forcing through with overtime: scope is negotiable, quality is not. Choosing an advisor should look at supervision style and feedback speed more than topic heat: an advisor with slow feedback makes the project go further in the wrong direction.

期末檢討：對照最初的一頁問題陳述，逐項核對交付；記錄學到的技能與下次改進；歸檔數據、程式碼與報告。專題的真正產出除了結果，還有可遷移的研究能力證據。

Final review: against the original one-page question statement, check delivery item by item; record the skills learned and improvements for next time; and archive the data, code, and report. The project's real output, besides the results, is also transferable evidence of research ability.

## 圖表 Diagrams

```mermaid
flowchart TD
    A[選題 Question] --> B[文獻綜述 Review]
    B --> C[方法設計 Design]
    C --> D[試點 Pilot]
    D --> E{可行?}
    E -->|否| C
    E -->|是| F[執行 Execute]
    F --> G[分析 Analyse]
    G --> H[寫作與匯報 Write up]
```

```mermaid
sequenceDiagram
    participant Student as 學生
    participant Advisor as 導師
    Student->>Advisor: 一頁問題陳述
    Advisor->>Student: 最大風險回饋
    Student->>Advisor: 每週進度摘要
    Advisor->>Student: 方向決策
    Student->>Advisor: 期末報告
```

```mermaid
stateDiagram-v2
    [*] --> 選題
    選題 --> 執行中
    執行中 --> 分析中
    分析中 --> 寫作中
    寫作中 --> 已匯報
    執行中 --> 選題: 改題
    已匯報 --> [*]
```

```mermaid
mindmap
  root((專題研究))
    問題
      FINER 評分
      一頁陳述
    文獻
      引文圖
      缺口陳述
    方法
      失效模式
      可重現性
    溝通
      日誌
      匯報
      歸檔
```

```mermaid
pie title 六個月時間分配 Time allocation
    "文獻與選題" : 17
    "方法與試點" : 17
    "執行" : 33
    "分析" : 16
    "寫作" : 17
```

```mermaid
gantt
    title 六個月專題計劃 Project plan
    dateFormat YYYY-MM-DD
    section 前期
    文獻與問題定義 :a1, 2026-01-05, 28d
    方法設計與試點 :a2, after a1, 28d
    section 中期
    執行與數據收集 :a3, after a2, 56d
    section 後期
    分析 :a4, after a3, 28d
    寫作與匯報 :a5, after a4, 28d
```

## 10 條編號詳解 Numbered Solutions

1. **六個月計劃**：以恆星光譜分類為例，第一月綜述、第二月數據管線與基線模型、第三至四月實驗、第五月誤差分析、第六月寫作，每月一個可展示交付物。
2. **綜述揭示未知**：引文圖邊緣發現跨領域方法論文，改變了原計劃的分析路線，證明綜述先行的價值。
3. **FINER 評分範例**：引力波測量哈勃常數，可行性受事件率限制給一分，其餘各二分，總分九分，值得做但須管理時間風險。
4. **區分好壞數據**：查校準記錄、對照組表現、異常值比例與缺失模式；壞數據的標誌是與儀器狀態相關而非與物理變量相關。
5. **Git 工作流**：每日提交、里程碑標籤、數據校驗和、期末歸檔取持久識別符，報告數字可追溯。
6. **負結果發表**：報告功效與效應上限，說明排除的參數空間，負結果因此成為後人設計的依據。
7. **可重現性清單**：原始數據唯讀、全自動管線、種子與版本記錄、圖表程式生成，五項全過才交付。
8. **導師風格評估**：問回饋頻率、會議形式、對失敗的態度、畢業生去向，風格匹配勝過題目熱度。
9. **衝突文獻的統合分析**：統一效應量、檢查異質性、按方法分組，衝突多源於方法差異而非造假。
10. **研究倫理情境**：發現數據處理錯誤影響結論，立即告知導師、更正記錄、評估是否需通知合作者，誠實是唯一選項。

1. **Six-month plan**: taking stellar spectral classification as the example, the first month is the review, the second month is the data pipeline and baseline model, the third to fourth months are experiments, the fifth month is error analysis, and the sixth month is writing, with one demonstrable deliverable each month.
2. **Review reveals the unknown**: the edge of the citation graph revealed a cross-disciplinary method paper, which changed the analysis route of the original plan, proving the value of doing the review first.
3. **FINER scoring example**: measuring the Hubble constant with gravitational waves, feasibility is limited by the event rate and is given one point, the rest are given two points each, for a total score of nine points; it is worth doing, but the time risk must be managed.
4. **Distinguishing good data from bad data**: check the calibration records, control-group performance, outlier proportion, and missingness patterns; the sign of bad data is that it correlates with instrument state rather than with physical variables.
5. **Git workflow**: daily commits, milestone tags, data checksums, and archiving at the end of the term to obtain a persistent identifier, so that the numbers in the report are traceable.
6. **Publishing a negative result**: report the power and the effect upper bound, and explain the parameter space excluded, so that the negative result becomes a basis for later researchers' designs.
7. **Reproducibility checklist**: raw data read-only, a fully automated pipeline, seeds and versions recorded, and figures generated by program; deliver only when all five items pass.
8. **Advisor style assessment**: ask about feedback frequency, meeting format, attitude toward failure, and graduates' destinations; a style match beats topic heat.
9. **Meta-analysis of conflicting literature**: unify the effect sizes, check heterogeneity, and group by method; conflicts mostly originate in method differences rather than fabrication.
10. **Research ethics scenario**: on discovering that a data-processing error affects the conclusion, immediately inform the advisor, correct the record, and assess whether collaborators need to be notified; honesty is the only option.

## 深度總結 Deep Insights Summary

1. 專題成敗在選題與設計階段已大半決定，執行只是兌現。
2. 文獻綜述的產出是缺口陳述，不是摘要堆疊。
3. 可重複性靠程序設計：預先登記、版本控制、自動化管線。
4. 負結果定量化後是知識，隱藏負結果才是浪費。
5. 時間管理的核心是早暴露錯誤與及時縮減範圍。

1. The success or failure of a project is largely already decided at the topic-selection and design stages; execution merely cashes it in.
2. The output of a literature review is a gap statement, not a stack of summaries.
3. Reproducibility relies on procedural design: pre-registration, version control, and an automated pipeline.
4. A negative result, once quantified, is knowledge; hiding a negative result is the waste.
5. The core of time management is exposing errors early and cutting scope in time.

## 附錄：每週自檢清單 Weekly Self-Check

每週五用十分鐘回答以下問題並寫入研究日誌：本週交付物完成了嗎？進度偏差是多少？最大的風險是甚麼，有沒有新證據改變貝氏信念？下週的單一最重要交付物是甚麼？需要導師決策的事項列好了嗎？數據與程式碼備份了嗎？這六個問題持續回答六個月，專題就不會失控。研究日誌同時是期末報告的方法與討論章節的素材庫，寫作時直接取用決策記錄，避免憑記憶重構而失真。

Every Friday, use ten minutes to answer the following questions and write them into the research log: Was this week's deliverable completed? How large is the progress deviation? What is the largest risk, and is there any new evidence changing your Bayesian belief? What is next week's single most important deliverable? Have the matters needing an advisor decision been listed? Have the data and code been backed up? Answering these six questions continuously for six months means the project will not go out of control. The research log is also the material library for the methods and discussion chapters of the final report; when writing, take the decision records directly, avoiding reconstructing from memory and thereby distorting them.

導師會議的準備同樣程序化：會議前一天寄出一頁摘要，含本週進展、數據圖一張、遇到的障礙、需要決策的選項與你的建議。會議中記錄決策與理由，會後當天把記錄寄回導師確認。這套習慣使指導關係高效且有據可查，也訓練了職場最重要的溝通技能：帶著方案而非問題去見決策者。

Preparation for advisor meetings is likewise procedural: the day before the meeting, send a one-page summary containing this week's progress, one data figure, the obstacles encountered, the options needing a decision, and your recommendation. During the meeting, record the decisions and reasons, and after the meeting, on the same day, send the record back to the advisor for confirmation. This habit makes the supervision relationship efficient and documented, and also trains the most important workplace communication skill: going to the decision-maker with solutions rather than problems.

## 自學建議與 References

自學建議：選一個小問題完整走完六階段，用 Git 管理全部檔案，期末寫一份含負結果討論的報告；讀 Stokes 的巴斯德象限與 Open Science Collaboration 的重現研究原文。

Study advice: choose a small question and go completely through the six stages, use Git to manage all the files, and at the end of the term write a report containing a discussion of negative results; read Stokes on Pasteur's quadrant and the Open Science Collaboration's replication research in the original.

- Stokes, D. E. (1997). *Pasteur's Quadrant: Basic Science and Technological Innovation*. Brookings Institution Press.
- Akaike, H. (1974). A new look at the statistical model identification. *IEEE Transactions on Automatic Control*, 19(6), 716–723.
- Ioannidis, J. P. A. (2005). Why most published research findings are false. *PLOS Medicine*, 2(8), e124.
- Open Science Collaboration (2015). Estimating the reproducibility of psychological science. *Science*, 349(6251), aac4716.
- Hirsch, J. E. (2005). An index to quantify an individual's scientific research output. *PNAS*, 102(46), 16569–16572.
- Merton, R. K. (1942). A note on science and democracy. *Journal of Legal and Political Sociology*, 1, 115–126.
