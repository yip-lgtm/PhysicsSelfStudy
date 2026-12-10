# MSDM 5005 — Innovation in Practice
> **HKUST MSc Data-Driven Modeling | 2-1-0:3 credits**
> **Bilingual deep-study guide | 中英雙語深度自學檔案**

MSDM 5005 turns an industry question into an evidence-based data-science proposal. HKUST states that three topics are selected each term; industry specialists introduce the relevant landscape and issues; student groups investigate useful data and propose innovative solutions based on real data. The course connects mathematical theory with real contexts and gives hands-on data-science experience. Published outcomes include explaining data science as a platform for social impact and business decisions, identifying current themes, conducting data workshops, applying analytics and code, and applying web scraping, web robots, and other AI automation tools. [1] [2]

The course is not a generic startup or physics commercialization class. Its core work is to identify a decision that matters, establish what evidence can support it, analyze real or explicitly simulated data, test the proposal against user and operational constraints, and communicate a responsible next step. The current term’s topic brief and instructor’s requirements take precedence because the catalog says that topics are selected each term. [1]

## What students should be able to demonstrate

A student can explain a specific social or business decision that data science could inform. The student can identify a contemporary data-science theme and connect it to a concrete use case. The student can carry out a workshop with industry data or a permitted simulated situation. The student can apply an analytical model and code to a real problem. The student can use or evaluate scraping, web robots, or AI automation in a manner that respects the task’s data and operational constraints. These are observable interpretations of the published course outcomes, not a claim about an unpublished grading rubric. [1]

The official listing describes the course as 2-1-0:3 credits. It does not name a permanent industry topic, instructor, prescribed software stack, or fixed project dataset. Teams should confirm current term details with the course staff and partner before making claims about project scope or data access. [1]

### 問題 1：Five course-specific mental models

**M1 — Begin with the decision, not the algorithm.** Define who may act, what action can change, and which outcome matters before selecting a model. A churn model with AUC 0.91 has no operational value if nobody can intervene. Let $a(x)$ represent an action chosen from observed features $x$. Evaluate expected outcomes under the action and a comparator policy, not only classification accuracy. This links modeling to HKUST’s stated business-decision and social-impact outcomes. [1] [7]

**M2 — Data fitness is about the question and the population.** More rows do not fix a biased sampling frame, a mislabeled target, a future-leaking feature, or a mismatch between training and deployment populations. When $P_{train}(X,Y)\ne P_{deploy}(X,Y)$, random-split performance may not describe field performance. Wirth and Hipp’s CRISP-DM model makes business understanding and data understanding linked stages and describes data-mining work as iterative. [3]

**M3 — Innovation must join desirability, feasibility, and viability.** Brown (2008) describes design thinking as a way to apply design to products, services, processes, and strategy. For a proposed bus-delay alert, a visually appealing mock-up is not enough: riders must find it useful, a reliable feed must exist, and an operator must be able to act on it. Prototype the riskiest assumption before polishing the solution. [4]

**M4 — A model threshold expresses a decision and its costs.** If false-positive action costs $C_{FP}$, a missed positive costs $C_{FN}$, correct outcomes have zero cost, and capacity is unlimited, act when $p>C_{FP}/(C_{FP}+C_{FN})$, where $p=P(Y=1\mid X)$. A clinic, bank, and public agency can rationally choose different thresholds because their error costs differ. Publish the threshold and assumptions with the metric. [7]

**M5 — Adoption and feedback are part of the innovation.** Rogers (2003) discusses perceived relative advantage, compatibility, complexity, trialability, and observability as attributes relevant to adoption. March (1991) distinguishes exploration of new possibilities from exploitation of established capabilities. A pilot should test both whether the idea works and whether the organization can use it. Monitor consequences after rollout and revise or stop when evidence changes. [5] [6]

### 問題 2：Three fundamental disagreements

**DG1 — Prediction-first versus decision-first evaluation.** A prediction-first team may select the largest AUC or lowest RMSE. A decision-first team asks how an action based on the output changes outcomes, costs, and error distribution. Prediction metrics are useful for describing ranking or fit; they do not by themselves establish business or social value. The unresolved tension is whether model quality can stand in for policy value. It cannot when the action and its consequences have not been evaluated. [7]

**DG2 — Proprietary data versus open access and public benefit.** Exclusive data may support investment and protect a competitive position. Sharing data or methods may improve scrutiny, reuse, and social benefit. Bayh-Dole concerns rights in federally funded inventions, not a general rule that grants ownership of datasets. Kenney and Patton (2009) criticize the conventional university invention-ownership model and discuss inventor-owned and open approaches. A decision must consider rights, privacy, consent, safety, incentives, and who benefits. [8] [9]

**DG3 — Planned causation versus effectual experimentation.** Causation begins with a specified effect and selects means to reach it. Sarasvathy (2001) defines effectuation as beginning with available means and selecting among possible effects, with affordable loss and stakeholder commitments relevant under uncertainty. A stable organization may plan toward a forecast; a new project with unknown users may learn through a low-cost experiment. Teams can use effectuation to discover a problem and causation to scale a tested service. [10]

### 問題 3：Ten probing questions with answers

#### Q1. Why define the decision before selecting a model?

A model estimates a target. A decision-maker uses an output to choose an action. These are not the same. A retailer may predict next-month churn accurately but lack an intervention that changes customer outcomes. A discount can retain some customers while subsidizing customers who would have stayed anyway. The project must specify the action, eligible population, and comparator policy. It should estimate incremental outcomes or expected utility rather than count correct labels alone. The decision threshold should reflect error costs and capacity. A dashboard can expose a weak decision without improving it. Before comparing algorithms, write one sentence stating who acts, when, and what outcome should change. **中文：**模型估計結果，決策者選擇行動，兩者不能混為一談。零售商即使準確預測流失，若沒有能改變結果的介入，仍未創造直接價值。折扣可能挽留部分客戶，也可能補貼原本就會留下的人。專案須說清行動、對象和比較政策，並估計增量結果或預期效用。門檻要考慮錯誤成本和容量。選模型前，先寫清誰在何時採取甚麼行動，以及希望改變哪個結果。 [1] [7]

#### Q2. How can a team distinguish a real pattern from data leakage?

For every feature, record when it becomes available relative to the prediction time. A field entered after the outcome is known leaks future information. Split by time or entity when that matches deployment; a random split may place repeated records from the same person in both sets. Inspect label construction and missingness because either can encode the outcome. Fit preprocessing on training folds only. Compare with a simple baseline and test performance across time, location, and relevant groups. CRISP-DM expects teams to revisit data understanding and preparation when modeling reveals problems. **中文：**逐欄記錄特徵相對預測時間的可取得時點。結果已知後才輸入的欄位會洩漏未來。依部署情境按時間或個體切分；同一人的重複紀錄若分散在訓練與測試集，隨機切分會高估表現。檢查標籤定義和缺失值是否暗示結果。前處理只在訓練折擬合。與簡單基準比較，並測試不同時間、地點及群體的穩定性。 [3]

#### Q3. When is web scraping an appropriate data-collection method?

Scraping is appropriate only when the source is accessible for the intended use, collection respects applicable terms and law, and the fields answer a defined question. Record the URL, retrieval time, fields, sampling rule, and transformations. Avoid unnecessary personal data and establish a lawful basis and safeguards before collection. A robots.txt file communicates crawler preferences but does not settle every legal issue. Rate limits reduce server load but do not grant permission. Plan for duplicate records, missing pages, layout changes, and attribution. Prefer an API or released dataset when it gives clearer provenance and stable access. The course outcome includes scraping and automation; it does not endorse indiscriminate collection. **中文：**只有來源可供指定用途使用、收集符合適用條款與法律，而且欄位能回答明確問題時，爬取才合適。記錄網址、時間、欄位、抽樣規則和轉換步驟。收集前確認個人資料的適當依據和保護措施。robots.txt 表達爬蟲偏好，卻不能解決所有法律問題；限速能減少負載，卻不是授權。還要處理重複、缺頁、版面變更和來源標註。 [1] [11]

#### Q4. What evidence makes a prototype an innovation rather than a technical demo?

A technical demo shows a component running under chosen conditions. An innovation proposal needs evidence of a consequential user problem, a plausible improvement, and a feasible delivery route. Interviews reveal workflows but do not alone prove demand. A clickable interface can test comprehension but not sustained use. A field pilot tests workflow fit but may be too small to estimate rare outcomes. Name the assumption each experiment tests and set a decision rule before observing results. Brown (2008) places human needs within innovation work; HKUST’s real-data requirement makes context and evidence central. **中文：**技術展示只證明元件在指定條件下能運作。創新提案還須證明用戶問題重要、方案可能改善結果，而且交付路徑可行。訪談能揭示流程，但不能單獨證明需求。點擊原型能測試理解，不能證明持續使用。現場試點可測流程適配，卻可能不足以估計罕見結果。每次實驗要列出待測假設，並在看結果前訂出判定規則。 [1] [4]

#### Q5. How should a group select metrics when stakeholders disagree?

Translate each stakeholder’s goal into an observable outcome and identify the project mandate’s priority. A hospital may value timely triage, patients may value privacy and fairness, and administrators may value staff capacity. A composite score can hide trade-offs. Report a primary outcome, a harm or safety constraint, subgroup errors, and resource use. If a weighted utility is needed, disclose weights and test sensitivity to plausible alternatives. The threshold equation in M4 is only a starting point; capacity constraints, unequal costs, and poor calibration alter the decision. Involve stakeholders before selecting the final model. **中文：**把各方目標轉成可觀察結果，並確認專案授權下的優先順序。醫院關注分流速度，病人關注私隱與公平，管理者關注人手。綜合分數可能掩蓋取捨。報告主要結果、安全限制、群體誤差和資源用量。如需加權效用，公開權重並測試合理變動的影響。門檻公式只是起點；容量、成本差異和校準問題都會改變決策。 [7]

#### Q6. How does the three-topic industry format change preparation?

The official format selects three topics per term and invites industry specialists to introduce the landscape and related issues. A public benchmark alone may not represent the real workflow. Before a workshop, map decision steps, stakeholders, existing process, candidate data, and restrictions. Ask which action could change if evidence improves. Afterwards, confirm data definitions with the source owner and record gaps. Identifying contemporary themes means connecting a theme to a practical question and evidence plan, not repeating buzzwords. Teams sharing a topic may still study distinct user groups and decisions. **中文：**官方每學期選三個議題，並邀業界專家介紹背景與問題。公開基準資料未必代表真實流程。工作坊前，整理決策步驟、持份者、現行做法、候選資料和限制；與專家確認哪些行動會因新證據而改變。會後向資料持有人核實欄位定義並記下缺口。辨識當代主題，是把主題連到實務問題和證據計畫，而非重複流行詞。 [1]

#### Q7. When is simulation an acceptable substitute for industry data?

Simulation can test code, inspect a mathematical mechanism, or explore a scenario when access is restricted. It cannot support claims about real customer behavior unless data-generating assumptions are justified with external evidence. Label simulated records and document the generator. Separate software verification from empirical validation: recovering a known synthetic signal does not show that the signal exists in a real population. If a workshop uses a simulated situation, state which conclusions depend on it. Seek aggregate, de-identified, or public data where those can answer the question lawfully. Do not present synthetic precision as observed impact. **中文：**模擬可用來測試程式、檢視數學機制或探索資料受限時的情境。除非生成假設有外部證據支持，否則不能據此聲稱真實客戶行為。標示合成紀錄並記錄生成方式。程式驗證不同於實證驗證；還原已知合成訊號不代表真實人群也有該訊號。課堂若使用模擬情境，要說明哪些結論依賴該假設。 [1] [3]

#### Q8. Why does correlation not establish intervention effect?

Predictive association describes co-variation in observed data. It does not establish that changing one variable changes the outcome. Customers who receive more support may churn more because support is triggered by warning signs. A randomized experiment can estimate an average treatment effect when assignment and outcome measurement are controlled. A quasi-experiment requires explicit assumptions and diagnostics. Draw a causal diagram and list plausible confounders before recommending a policy. Prediction can help target an experiment, but it is not proof that the intervention works. **中文：**預測關聯只描述觀察資料中變數共同變化，不能證明改變一項因素會改變結果。獲得較多客服的客戶可能更常流失，因客服是風險訊號觸發的。隨機試驗在分派和結果量度妥善時可估計平均處置效果；準實驗則要列明假設和診斷。建議政策前先畫因果圖並列出混雜因素。預測可協助選試驗對象，但不是介入有效的證明。 [3] [7]

#### Q9. How should a team decide whether AI automation is safe to deploy?

Describe the task, affected people, system boundary, and failure consequences. Test routine and foreseeable edge cases. Provide human review for high-impact or hard-to-reverse actions. Log versions, outputs, and overrides under suitable access controls. Monitor drift, failures, and complaints after launch. Set a rollback trigger in advance. Scraping and AI automation are course outcomes, but their use requires data governance and accountable oversight. Compare error harm and time saved in the same operational setting. A prototype that saves minutes but creates unreviewed high-impact errors may have negative value. **中文：**界定任務、受影響人士、系統邊界及錯誤後果。測試常見及可預見例外；高影響或難撤回的行動要有人工覆核。按適當權限記錄版本、輸出和覆寫。上線後監察漂移、故障及投訴，預先設定回退條件。爬取和 AI 自動化屬課程成果，仍須資料治理和明確問責。要在同一操作情境比較錯誤傷害與節省時間。 [1] [11]

#### Q10. What makes a proposal credible to industry and data-science reviewers?

Show a traceable chain from decision to data, analysis, and action. Name stakeholders and outcomes. Explain data provenance, population, and limitations. Compare a baseline with the proposed method and report uncertainty. Where relevant, check subgroup behavior. Translate output into a workflow with an owner, pilot, and monitoring plan. Separate findings from assumptions and recommendations. State which evidence would cause the team to change or stop the proposal. Industry reviewers can assess workflow fit; data-science reviewers can assess whether design and evaluation support the claims. **中文：**呈現由決策、資料、分析到行動的可追蹤鏈條。指出持份者和結果，解釋資料來源、族群與限制。把基準和新方法比較並報告不確定性，適用時檢查群體表現。將輸出轉成有負責人、試點和監察計畫的流程。分清發現、假設和建議，並說明甚麼證據會令團隊修改或停止提案。 [1] [3]

### 深入 1：From industry prompt to a measurable decision

**English.** An industry prompt may say “improve customer experience” or “use AI to reduce waste.” Convert it into a decision brief. Identify the decision-maker, affected group, existing action, outcome, time horizon, and constraints. State the counterfactual: what happens under current practice? This stops the team from treating a descriptive dashboard as an intervention. A short decision brief should be challengeable by the specialist who owns the workflow.

A working formulation is: “For [population], should [owner] take [action] at [time] to improve [measurable outcome] relative to [current practice], subject to [safety, legal, cost, or capacity constraints]?” This is a hypothesis, not a promise. The team can revise it after discovery, but should record what changed and why. This ties the course’s real industry topics to a testable question. [1]

**中文。**業界題目可能只說「改善客戶體驗」或「以 AI 減少浪費」。小組要改寫成決策簡報，列出決策者、受影響群體、現行行動、結果、時間範圍和限制。再說明反事實：維持現行做法會怎樣？如此可避免把描述性儀表板當成介入。熟悉流程的專家應能直接挑戰這段簡報。

可用句式為：「對於[群體]，[負責人]是否應在[時間]採取[行動]，以相對於[現行做法]改善[可量度結果]，並符合[安全、法律、成本或容量限制]？」這是待測假設，不是成效承諾。探索後可以修訂，但要留下變更原因。 [1]

### 深入 2：CRISP-DM as iterative project control

**English.** Wirth and Hipp (2000) describe CRISP-DM through six linked phases: business understanding, data understanding, data preparation, modeling, evaluation, and deployment. The sequence is an idealized guide, and the authors note that teams often backtrack. A model may reveal an invalid label, an unobserved population, or a mismatch between a goal and available data. Record decision gates instead of assuming each phase happens once.

Agree on objectives and success criteria during business understanding. Inspect provenance, coverage, quality, and patterns during data understanding. Document cleaning, feature construction, and exclusions during preparation. Compare candidate techniques with a baseline in modeling. At evaluation, test whether the work meets the decision objective and whether risks were missed. For deployment, specify who receives the result, who acts, and how monitoring feeds the next cycle. [3]

**中文。**Wirth 與 Hipp（2000）將 CRISP-DM 分為商業理解、資料理解、資料準備、建模、評估和部署六階段。這是理想化流程，作者指出團隊常需回溯。模型可能揭露標籤無效、目標族群缺失，或目標與資料不符。應記錄決策關卡，而非假設每階段只做一次。

商業理解訂目標和成功標準；資料理解檢查來源、涵蓋、品質和模式；資料準備記錄清理、特徵和排除；建模比較候選方法與基準；評估確認是否支援決策並查漏風險；部署說明使用者、行動負責人，以及監察如何帶回下一輪。 [3]

### 深入 3：From model metrics to expected value

**English.** A confusion matrix has counts $TP, FP, TN, FN$. Sensitivity is $TP/(TP+FN)$; specificity is $TN/(TN+FP)$; precision is $TP/(TP+FP)$. Sensitivity asks what fraction of actual positives are detected. Precision asks what fraction of alerts are true positives. Neither measures whether an action creates value. Include prevalence, capacity, and outcome costs.

For a simplified decision, let $C_{FP}$ be the cost of acting when an event will not occur, and $C_{FN}$ the cost of failing to act when it will. If correct decisions cost zero and there is no capacity limit, the threshold is $p^*=C_{FP}/(C_{FP}+C_{FN})$. If an intervention costs $C_A$, produces benefit $B$, and changes outcome probability by $\Delta p$, a simple net value is $NV=\Delta pB-C_A$. These formulas rely on assumptions. Add implementation, maintenance, privacy, and opportunity costs when material. [7]

**中文。**混淆矩陣包含 TP、FP、TN、FN。敏感度為 $TP/(TP+FN)$，特異度為 $TN/(TN+FP)$，精確率為 $TP/(TP+FP)$。敏感度問實際陽性中有多少被找出；精確率問警報中有多少為真陽性。兩者都不代表行動有價值。分析還要納入基率、容量和結果成本。

簡化決策中，$C_{FP}$ 是錯誤介入成本，$C_{FN}$ 是漏掉事件成本。若正確決策成本為零且無容量限制，門檻為 $p^*=C_{FP}/(C_{FP}+C_{FN})$。若介入成本為 $C_A$、效益為 $B$、結果機率改變 $\Delta p$，簡化淨值是 $NV=\Delta pB-C_A$。這些式子依賴假設；有需要時納入執行、維護、私隱和機會成本。 [7]

### 深入 4：Data provenance, scraping, and responsible use

**English.** A provenance record identifies source, lawful access route, retrieval time, observation unit, field definitions, sampling frame, transformations, and known gaps. For scraped data, record the request pattern and rate, minimize fields, and check applicable terms and law. For personal data, purpose limitation, minimization, retention, access controls, and security belong before collection. OECD privacy guidelines cover collection limitation, data quality, purpose specification, use limitation, safeguards, openness, individual participation, and accountability. [11]

Data quality shapes the question. A public directory can omit informal businesses; a review site can overrepresent extreme opinions; a one-time scrape may miss seasonal conditions. Maintain a data dictionary and reproducible extraction steps. Assess re-identification risk before calling data de-identified; removing names alone may not suffice. If access, safety, or representativeness is unresolved, use another source or narrow the claim.

**中文。**來源紀錄列明來源、合法存取途徑、擷取時間、觀察單位、欄位定義、抽樣框、轉換歷程和缺口。爬取資料要記錄請求方式與頻率、減少欄位，並核對條款和法律。個人資料的目的限制、最少收集、保存期、存取控制和安全措施須在收集前處理。OECD 私隱指引涵蓋收集限制、資料品質、目的說明、使用限制、安全、透明、個人參與和問責。 [11]

資料品質會改變問題本身。公開名錄可能漏掉非正式商戶；評論網站可能過度代表極端意見；單次爬取也可能漏掉季節變化。維護資料字典和可重現流程。去識別化前評估重識別風險，單刪姓名未必足夠。無法確認存取、安全或代表性時，改用其他來源或收窄論點。

### 深入 5：Adoption, experimentation, and learning loops

**English.** Rogers (2003) discusses perceived relative advantage, compatibility, complexity, trialability, and observability as adoption attributes. They are useful pilot questions, not a deterministic checklist. Does the service improve on current practice? Does it fit work routines? Is it easy to learn and safe to try? Are outcomes visible? March (1991) shows why exploration and exploitation compete for attention: prototype-only work may never enter operations, while optimizing only the current process can miss alternatives.

Sarasvathy (2001) describes effectual reasoning for uncertain opportunities: start from available means, consider affordable loss, and build commitments with partners instead of relying only on forecasts. Use this to choose a bounded pilot while retaining an evidence threshold for expansion. Before a pilot, define an outcome, guardrails, sample and time window, owner, stopping rule, and next decision. Afterwards report what changed and which assumptions remain unsupported. [5] [6] [10]

**中文。**Rogers（2003）討論相對優勢、相容性、複雜度、可試用性和可觀察性等採用特徵。它們是試點提問，不是必然預測清單。方案是否優於現行做法？是否符合工作習慣？是否易學、可安全試用？成果是否可見？March（1991）說明探索與利用會競爭注意力：只做原型可能無法落地，只優化現行流程又可能錯失替代方案。

Sarasvathy（2001）描述面對不確定機會的效果導向推理：從現有手段出發、考慮可承受損失，並與夥伴建立承諾，不只依賴預測。以此選擇有界試點，同時保留擴大所需的證據門檻。試點前訂結果、護欄、樣本與時間、負責人、停止規則和下一項決策；之後報告假設改變及尚未獲支持之處。 [5] [6] [10]

### 問題 4：Ten worked solutions

#### Solution 1 — Define a decision and success criteria

1. Name the service owner and queue.
2. Select the primary outcome and guardrails.
3. Compare with the current rota before changing operations.

A campus service team asks for “AI to reduce queues.” Specify owner, queue, population, intervention, and comparison. Example: “For walk-in students arriving 10:00–14:00, should the service desk use a data-informed staffing alert to reduce median wait relative to the current rota while keeping 90th-percentile wait and unresolved cases within agreed limits?” Confirm that arrival and service timestamps exist and can be used. Primary measure: median wait. Guardrails: tail wait and resolution quality. Baseline: current staffing policy. Set a practical improvement target before analysis, not after seeing results. **中文：**界定負責人、排隊類型、族群、介入和比較。例：「對上午十時至下午二時到訪學生，是否採用資料驅動排班提示，以降低中位等候時間，同時維持第九十百分位等候及未解決個案在可接受範圍？」確認時間戳可用且合規。主要指標為中位等候，護欄為長尾等候及解決品質，基準為現行排班。先訂改善標準，不能看結果才定。

#### Solution 2 — Turn a business question into a data task

1. Define the menu action and comparison period.
2. Compute contribution from cost, sales, and waste.
3. Investigate stockouts and feedback before removal.

A dining operator asks which menu items to discontinue. Sales alone omit margin, waste, stockouts, nutrition, and satisfaction. Define the action as retain, redesign, or remove. Collect item units, price, variable ingredient cost, waste cost, date, location, and permitted feedback. A simple contribution measure is $CM_i=(P_i-C_i)Q_i-W_i$, where $P_i$ is price, $C_i$ variable cost, $Q_i$ units sold, and $W_i$ waste cost for item $i$. Compare like locations and time windows. Investigate stockouts because observed sales are limited by availability. **中文：**銷量未含毛利、浪費、缺貨、營養和滿意度。先將行動定義為保留、改良或下架，再收集銷量、售價、食材變動成本、浪費成本、日期、地點和合規回饋。貢獻值可寫作 $CM_i=(P_i-C_i)Q_i-W_i$。比較相近地點和時段，並查缺貨，因可見銷量受供應限制。

#### Solution 3 — Compute and interpret classification metrics

1. Construct the confusion matrix from held-out cases.
2. Calculate each metric using its own denominator.
3. Compare error costs with a baseline policy.

Given $TP=36, FP=24, TN=126, FN=14$, there are 50 positives and 150 negatives. Sensitivity is $36/50=0.72$. Specificity is $126/150=0.84$. Precision is $36/60=0.60$. Accuracy is $162/200=0.81$. Prevalence is $50/200=0.25$. The model catches 72% of positives, while 40% of alerts are false positives. Accuracy conceals that trade-off. Compare a baseline and estimate the relative cost of 24 false alerts and 14 misses before choosing the model. **中文：**陽性 50、陰性 150。敏感度 36/50=0.72，特異度 126/150=0.84，精確率 36/60=0.60，準確率 162/200=0.81，基率 0.25。模型找出 72% 陽性，但警報中 40% 是誤報。準確率掩蓋了取捨。選模型前比較基準，並估計誤報和漏報成本。

#### Solution 4 — Set a threshold from costs

1. State the false-positive and false-negative costs.
2. Compute the threshold under stated assumptions.
3. Apply capacity and harm constraints before acting.

False-positive intervention costs 20 utility units; a missed event costs 80. With correct decisions costing zero and unlimited capacity, $p^*=20/(20+80)=0.20$. Act above 0.20 under those assumptions. This does not prove calibration or treatment effect. If only 50 cases can be handled daily, rank by expected value subject to capacity. Include harm caused by intervention if material. **中文：**誤報介入成本 20，漏報成本 80，正確結果成本視為零且無容量限制，門檻為 $20/(20+80)=0.20$。按此假設，機率高於 0.20 才行動。這不證明校準或介入效果。若每日最多處理 50 宗，須在容量限制下按預期價值排序，並納入介入傷害。

#### Solution 5 — Find an intervention break-even value

1. Estimate causal incremental completion probability.
2. Multiply the increment by transaction value.
3. Subtract delivery and other material costs.

A reminder costs HKD 8 per recipient. The estimated incremental completion probability is 0.12 and a completed transaction is valued at HKD 100. Expected incremental value is $0.12\times100=\text{HKD }12$; net value before other costs is HKD 4 per recipient. For 1,000 recipients, the illustration totals HKD 4,000. This calculation requires 0.12 to be a causal increment, not a raw conversion rate. Include delivery, support, privacy, and opportunity costs. A randomized holdout can estimate incrementality when ethical and feasible. **中文：**提醒每人港幣 8 元，估計額外完成機率為 0.12，完成交易價值港幣 100 元。增量價值為 12 元，扣成本後每人淨值 4 元；1,000 人示例為 4,000 元。0.12 必須是因果增量而非原始轉換率。納入傳送、支援、私隱和機會成本。若可行且合乎倫理，可用隨機保留組估計增量。

#### Solution 6 — Detect temporal leakage

1. Set the index time for every prediction.
2. Exclude features unavailable at that time.
3. Validate on later observations and investigate drift.

A model predicts whether a case escalates in seven days. `manager_reviewed_at` is populated after escalation routing. It is unavailable at prediction time for some cases and may encode post-outcome workflow. Remove it unless a legitimate pre-decision version exists. Define an index time, reconstruct features available by that time, and validate on later dates. Compare performance with and without the field and inspect missingness. A high score from post-event records is not deployable prediction evidence. **中文：**模型預測個案七日內是否升級，但 `manager_reviewed_at` 在升級分流後才填寫。部分個案在預測時無法取得該欄位，且它可能編碼事後流程。除非有合法的決策前版本，否則移除。訂索引時間、重建當時可用特徵，並以較晚日期驗證。比較有無此欄位的表現和缺失原因。事後紀錄的高分不是可部署證據。

#### Solution 7 — Design a responsible scraper

1. Check source terms and access route first.
2. Collect minimum necessary fields at a low request rate.
3. Validate records, log failures, and retain provenance.

For public government weather warnings, prefer a documented API or feed. Record source, terms, requested fields, retrieval time, and rate. Collect only alert text, affected area, issue time, and expiry time needed for the dashboard. Cache responses and validate parsed records against the page. Log parser failures when markup changes. Do not scrape login-only or personal records. Set retention and access controls for raw responses and attribute the source. Test that expired warnings disappear and parser failures trigger review instead of displaying stale content. **中文：**政府天氣警告若有文件化 API，優先使用。記錄來源、條款、欄位、時間和頻率。只取警告文字、地區、生效和到期時間。快取並核對解析結果；版面改變時記錄錯誤。不可爬取登入或個人資料。為原始回應設定保存與存取控制並標示來源。測試過期警告會移除，解析故障會觸發覆核而不是顯示舊資料。 [11]

#### Solution 8 — Plan a bounded automation pilot

1. Run shadow predictions beside the human workflow.
2. Measure errors and corrections by request type.
3. Pilot low-risk cases with override and rollback.

For an IT request-routing assistant, begin in shadow mode while staff retain the existing process. Compare suggested category with the final human category; measure agreement, correction time, and error types. Then allow an opt-in pilot for low-risk categories. Set a maximum misroute rate, human override, notification, logging, pilot duration, and rollback owner. Exclude security incidents and account recovery until failure modes and escalation paths are tested. The first pilot tests workflow fit; it does not establish long-term productivity impact. **中文：**IT 分流助理先以影子模式運作，員工沿用現行流程。比較建議分類與人工最終分類，量度一致率、修正時間和錯誤類型。再對低風險類別自願試點，訂誤分上限、人工覆寫、通知、記錄、時長及回退負責人。失效模式未測前排除保安事件和帳戶復原。首輪只測流程適配，不能證明長期生產力。

#### Solution 9 — Choose an experiment under uncertainty

1. List current team means and affordable loss.
2. Test one user task with a small prototype.
3. Seek a concrete commitment before scaling effort.

A group has two weeks and no confirmed customer for a visualization product. Rather than invent market-size assumptions, start with available means: data skills, a small sample, and two potential users. Set affordable loss at six hours and no sensitive data. Prototype one task and observe users attempting it. Seek a concrete commitment to test with a realistic dataset, not a compliment. If a stakeholder commits and the task proves useful, use a more planned delivery approach next. This applies Sarasvathy’s (2001) distinction without claiming one logic is always superior. **中文：**兩週內尚無確認客戶時，不要先臆測市場規模。由現有資源開始：資料技能、小樣本和兩位潛在用戶。設定可承受損失為六小時且不使用敏感資料。只做一項任務的原型並觀察操作。爭取用真實資料再測的具體承諾，而非稱讚。若持份者投入且任務有用，下一步可採更有計畫的交付方式。 [10]

#### Solution 10 — Report uncertainty and set a stopping rule

1. Report estimate, interval, and study design.
2. Check guardrails and clustered-data assumptions.
3. Use a predeclared evidence rule to expand or stop.

A pilot estimates a 6% decrease in mean processing time with a 95% confidence interval from a 2% increase to a 13% decrease. The interval includes no effect and slight worsening. Report the estimate, interval, sample, assignment, missingness, and guardrails. Do not call this a proven 6% gain. Check whether analysis accounts for clusters or repeated users. Before expanding, define evidence needed, such as a narrower interval and no increase in errors. A costly irreversible rollout calls for stronger evidence than a low-risk reversible pilot. **中文：**試點估計平均處理時間下降 6%，95% 信賴區間由增加 2% 到下降 13%。區間包含無效果和輕微惡化。報告估計、區間、樣本、分派、缺失和護欄，不要稱作已證實改善 6%。檢查分析是否處理群集或重複用戶。擴大前訂證據標準，例如區間收窄且錯誤未增。高成本且不可逆的推行需要較強證據。

### 問題 5：Five course-specific Mermaid diagrams

#### Diagram 1 — From industry question to intervention

```mermaid
graph TD
    A[Industry topic or stakeholder concern] --> B[Name decision owner and affected group]
    B --> C[Define current action and counterfactual]
    C --> D[Specify outcome and guardrails]
    D --> E{Can evidence change a real decision?}
    E -->|No| F[Refine question or stop]
    E -->|Yes| G[Map data access and constraints]
    G --> H[Design smallest useful test]
```

#### Diagram 2 — Student project learning states

```mermaid
stateDiagram-v2
    [*] --> TopicFraming
    TopicFraming --> DataDiscovery: decision and scope agreed
    DataDiscovery --> Prototype: usable evidence identified
    DataDiscovery --> TopicFraming: data cannot answer question
    Prototype --> Pilot: user task and safeguards tested
    Prototype --> DataDiscovery: evidence gap found
    Pilot --> DeploymentReview: outcome and guardrails pass
    Pilot --> Prototype: revise design
    Pilot --> Stopped: unacceptable harm or no useful signal
    DeploymentReview --> Monitoring: owner accepts operating plan
    Monitoring --> DataDiscovery: drift or new question
```

#### Diagram 3 — Model selection and evaluation

```mermaid
flowchart TD
    A[Decision and outcome specified] --> B{Is prediction needed?}
    B -->|No| C[Use descriptive evidence or workflow redesign]
    B -->|Yes| D[Build transparent baseline]
    D --> E[Check temporal split and leakage]
    E --> F{Does model improve decision utility?}
    F -->|No| G[Keep baseline or revise question]
    F -->|Yes| H[Check calibration, subgroup error, and capacity]
    H --> I{Safety and governance constraints pass?}
    I -->|No| J[Limit use or stop]
    I -->|Yes| K[Run bounded pilot]
```

#### Diagram 4 — Data product components

```mermaid
classDiagram
    class DecisionBrief {
      +stakeholder
      +targetOutcome
      +counterfactual
      +guardrails
    }
    class DataAsset {
      +source
      +observationUnit
      +timeCoverage
      +provenance
      +accessBasis
    }
    class AnalyticalMethod {
      +baseline
      +validationDesign
      +uncertainty
      +subgroupChecks
    }
    class Intervention {
      +actionOwner
      +thresholdOrRule
      +capacity
      +rollbackRule
    }
    class Evaluation {
      +primaryMetric
      +harmMetrics
      +monitoringWindow
      +decisionGate
    }
    DecisionBrief --> DataAsset : needs evidence
    DataAsset --> AnalyticalMethod : supports
    AnalyticalMethod --> Intervention : informs
    Intervention --> Evaluation : tested by
    Evaluation --> DecisionBrief : updates
```

#### Diagram 5 — Industry workshop sequence

```mermaid
sequenceDiagram
    actor Specialist
    participant Team as Student team
    participant Owner as Data owner
    participant Analysis as Analysis workflow
    participant User as Service user
    Specialist->>Team: Explain industrial landscape and issue
    Team->>Specialist: Clarify decision and constraints
    Team->>Owner: Request minimum fields and definitions
    Owner-->>Team: Confirm access basis and data limitations
    Team->>Analysis: Prepare data and log transformations
    Analysis->>Analysis: Compare baseline and validate model
    Analysis-->>Team: Return metrics and uncertainty
    Team->>User: Test prototype task and record feedback
    Team->>Specialist: Present evidence, risk, and pilot decision
    Specialist-->>Team: Challenge assumptions and operational fit
```

### Equations for practical decision analysis

**Expected-cost threshold.** With event probability $p$, false-positive cost $C_{FP}$, false-negative cost $C_{FN}$, and zero cost for correct classification, act when $p>C_{FP}/(C_{FP}+C_{FN})$. This assumes no action-capacity constraint and known costs.

**Incremental intervention value.** For intervention cost $C_A$, outcome benefit $B$, and causal change in outcome probability $\Delta p$, a simple expected net value is $NV=\Delta pB-C_A$. Add operating, maintenance, privacy, and opportunity costs when they matter.

**Classification measures.** Sensitivity is $TP/(TP+FN)$; precision is $TP/(TP+FP)$; specificity is $TN/(TN+FP)$. Report the validation population and decision threshold with these metrics.

### Python lab — reproduce a baseline and threshold

This standard-library example reproduces Solution 3 and Solution 4. It is an arithmetic demonstration, not a substitute for an evaluation design.

```python
from dataclasses import dataclass

@dataclass
class Counts:
    tp: int
    fp: int
    tn: int
    fn: int

    def metrics(self):
        total = self.tp + self.fp + self.tn + self.fn
        return {
            "sensitivity": self.tp / (self.tp + self.fn),
            "specificity": self.tn / (self.tn + self.fp),
            "precision": self.tp / (self.tp + self.fp),
            "accuracy": (self.tp + self.tn) / total,
            "prevalence": (self.tp + self.fn) / total,
        }

def cost_threshold(false_positive_cost, false_negative_cost):
    if false_positive_cost < 0 or false_negative_cost < 0:
        raise ValueError("Costs must be non-negative")
    denominator = false_positive_cost + false_negative_cost
    if denominator == 0:
        raise ValueError("At least one error cost must be positive")
    return false_positive_cost / denominator

cm = Counts(tp=36, fp=24, tn=126, fn=14)
for name, value in cm.metrics().items():
    print(f"{name}: {value:.2f}")
print(f"threshold: {cost_threshold(20, 80):.2f}")
```

Expected output: sensitivity 0.72, specificity 0.84, precision 0.60, accuracy 0.81, prevalence 0.25, and threshold 0.20. A real project should add uncertainty intervals, calibration, subgroup checks, and a policy comparison.

### What a defensible project presentation contains

A defensible project states a decision and names who can act. It documents data provenance, population, timing, and access basis. It makes analysis reproducible and compares a suitable baseline. It reports uncertainty and meaningful error costs. It proposes an adoption route, bounded pilot, accountable owner, and monitoring or stopping rule. It separates findings from assumptions and recommendations. This study rubric is derived from the official outcomes; the instructor’s current assessment instructions govern grading. [1]

### Organizational learning and absorptive capacity

Cohen and Levinthal (1990) define absorptive capacity as an organization’s ability to recognize the value of external information, assimilate it, and apply it to commercial ends. Their argument connects prior related knowledge with learning and innovation. For a course project, this explains why an industry workshop is not a passive lecture: students need enough domain knowledge to ask useful questions, and the team needs to translate specialist knowledge into data definitions and a testable proposal. The concept does not imply that expertise alone guarantees success. It suggests a mechanism that can be examined through team composition, prior knowledge, and how evidence enters the project. [12]

**中文：**Cohen 與 Levinthal（1990）把吸收能力界定為組織辨認外部資訊價值、吸收資訊並將其應用於商業活動的能力。他們將既有相關知識連到學習與創新。對本課專案而言，業界工作坊不是被動聽講：學生須具備足夠背景才能提出有效問題，團隊也須把專家知識轉為資料定義和可測試提案。這不表示專業知識必然帶來成功，而是指出一個可透過團隊背景、既有知識和證據使用方式檢視的機制。 [12]

### References

[1]: https://prog-crs.hkust.edu.hk/pgcourse/2025-26/MSDM "HKUST Postgraduate Course Catalog 2025-26: MSc Data-Driven Modeling"
[2]: https://researchportal.hkust.edu.hk/en/courses/2021-22-spring-msdm5005-innovation-in-practice/ "HKUST Research Portal: MSDM5005 Innovation in Practice Spring 2021-22"
[3]: http://cs.unibo.it/~danilo.montesi/CBD/Beatriz/10.1.1.198.5133.pdf "Wirth and Hipp 2000: CRISP-DM Towards a Standard Process Model for Data Mining"
[4]: https://hbr.org/2008/06/design-thinking "Tim Brown 2008: Design Thinking"
[5]: https://pubsonline.informs.org/doi/full/10.1287/orsc.2.1.71 "James G. March 1991: Exploration and Exploitation in Organizational Learning"
[6]: https://www.simonandschuster.com/books/Diffusion-of-Innovations-5th-Edition/Everett-M-Rogers/9780743222099 "Everett M. Rogers 2003: Diffusion of Innovations Fifth Edition"
[7]: https://doi.org/10.1016/j.respol.2011.04.006 "Aldridge and Audretsch 2011: The Bayh-Dole Act and Scientist Entrepreneurship"
[8]: https://www.law.cornell.edu/uscode/text/35/202 "United States Code Title 35 Section 202: Disposition of Rights"
[9]: https://brie.berkeley.edu/sites/default/files/wp182.pdf "Kenney and Patton 2009: Reconsidering the Bayh-Dole Act and the Current University Invention Ownership Model"
[10]: https://doi.org/10.5465/amr.2001.4378020 "Saras D. Sarasvathy 2001: Causation and Effectuation"
[11]: https://www.oecd.org/en/publications/oecd-guidelines-on-the-protection-of-privacy-and-transborder-flows-of-personal-data_9789264196391-en.html "OECD Guidelines on the Protection of Privacy and Transborder Flows of Personal Data"
[12]: https://www.jstor.org/stable/2393553 "Cohen and Levinthal 1990: Absorptive Capacity, a New Perspective on Learning and Innovation"
