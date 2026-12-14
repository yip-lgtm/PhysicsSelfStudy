# PHYS 4291 Capstone Research 畢業專題研究
> **HKUST PHYS_4291_Capstone_Research | advanced, requires full undergrad physics + math maturity**
> **Bilingual 深度自學檔案 · 中英對照**

## 課程定位 Course Positioning

Capstone Research 不是再上一門講授課，而是把本科四年學到的力學、電磁學、量子力學、統計物理、實驗方法與數值計算，壓縮成一個完整的研究循環：提出問題、查文獻、建立模型、設計方法、取得數據、分析不確定度、寫成論文（thesis），並在口頭報告中接受質詢。原文保留的三個關鍵詞是 original research（原創研究）、thesis（論文）與 publication（發表），三者正好構成這門課的骨架：沒有原創性，專題只是習題重做；沒有論文，研究過程無法被檢驗；沒有發表意識，結果就無法進入學術共同體的對話。

Capstone Research is not taking yet another lecture course; rather, it compresses the mechanics, electromagnetism, quantum mechanics, statistical physics, experimental methods and numerical computation learned over four years of undergraduate study into one complete research cycle: posing a question, searching the literature, building a model, designing a method, obtaining data, analysing uncertainty, writing it up as a thesis, and facing questioning in an oral presentation. The three key words retained from the original text are original research, thesis and publication, and the three happen to form the skeleton of this course: without originality, the project is merely redoing exercises; without a thesis, the research process cannot be examined; and without an awareness of publication, the results cannot enter the dialogue of the academic community.

The capstone is where coursework ends and research begins. A lecture course rewards reproducing known results under time pressure; a capstone rewards framing a question whose answer is not known in advance, then defending every choice — why this model, why this instrument, why this statistical test — in front of a supervisor and examiners. That shift, from answer-getting to question-owning, is the real learning outcome, and it is why the course presupposes full undergraduate physics and mathematical maturity rather than teaching new content.

評分通常不只看結果是否「漂亮」，而看問題是否清楚、方法是否可重現、誤差分析是否誠實、結論是否不超出證據。一個得到零結果（null result）但設計嚴謹、誤差棒可信的專題，往往比一個宣稱發現新效應卻無法排除系統誤差的專題更值得高分。這一點與 Popper 1959 的可證偽性（falsifiability）一脈相承：科學主張的價值不在於它被證實了多少次，而在於它冒了多大的被推翻風險並且倖存下來。

Grading usually looks not only at whether the result is “beautiful”, but at whether the question is clear, the method is reproducible, the error analysis is honest, and the conclusions do not go beyond the evidence. A project that obtains a null result but has a rigorous design and credible error bars often deserves higher marks than a project that claims to have discovered a new effect yet cannot rule out systematic error. This is in line with the falsifiability of Popper 1959: the value of a scientific claim lies not in how many times it has been confirmed, but in how great a risk of being overturned it took and nevertheless survived.

In practice the year divides into four phases: scoping and literature review, method development and pilot measurements, production data-taking or computation, and writing plus defence. Students who treat writing as a final-week task almost always discover that their figures lack error bars, their logbook lacks calibration records, and their argument has a hole exactly where the examiner will press. Writing early — a living document updated weekly — is the single most reliable predictor of a calm final month.

## 問題 1：5 個核心心智模型 Core Mental Models

### 核心心智模型 1：問題先於方法 Question Before Method

專家拿到題目時先問「什麼觀測結果會改變我對這個系統的看法」，而不是先問「我會用哪台儀器」。方法是由問題的判別力（discriminating power）決定的：若兩個競爭模型預測的差異只有百分之一，而儀器系統誤差是百分之五，再精美的數據也無法裁決。反過來，先把競爭假設寫成可量化的預測，再倒推所需的精度、樣本數與控制變量，專題的每一週工作都有明確目的。

When experts receive a topic, they first ask “what observation would change my view of this system”, rather than first asking “which instrument will I use”. The method is determined by the discriminating power of the question: if the predictions of two rival models differ by only one percent, while the systematic error of the instrument is five percent, then however beautiful the data, they cannot adjudicate. Conversely, if the rival hypotheses are first written as quantifiable predictions and the required precision, sample size and control variables are then worked out backwards from them, every week of the project has a clear purpose.

Experts define the decision the measurement must make before touching apparatus. If model A predicts a resonance at 2.40 GHz and model B at 2.45 GHz, the required frequency resolution, sweep step, and calibration accuracy follow immediately. Method-first projects drift: they collect data because the instrument is available, then search for a question the data can answer, which invites post-hoc storytelling.

### 核心心智模型 2：不確定度是結果的一部分 Uncertainty Is Part of the Result

沒有誤差棒的數字不是測量結果，只是讀數。專家區分隨機誤差（random error，重複測量可平均）與系統誤差（systematic error，平均不消失，必須靠校準、對照組或改變實驗條件來界定）。報告結果時要同時給出中心值、標準不確定度、覆蓋因子與主要誤差來源的預算表（uncertainty budget），讓讀者能判斷結論對哪一項假設最敏感。

A number without error bars is not a measurement result, only a reading. Experts distinguish random error (which repeated measurement can average away) from systematic error (which averaging does not remove, and which must be bounded by calibration, a control group, or changing the experimental conditions). When reporting a result, the central value, the standard uncertainty, the coverage factor and a budget table of the main error sources (an uncertainty budget) should be given together, so that readers can judge which assumption the conclusion is most sensitive to.

A result quoted as 9.81 without an uncertainty is a slogan, not science. The professional habit is an uncertainty budget: list every contribution — sensor calibration, temperature drift, alignment, digitisation, model assumptions — estimate each in the same units, combine in quadrature where independent, and identify the dominant term. Improvement effort then goes to the dominant term, not to whichever part is easiest to polish.

### 核心心智模型 3：模型是可檢驗的簡化 Models Are Testable Simplifications

物理模型從來不是現實的複製品，而是刻意丟掉次要效應後保留主導機制的簡化。專家的工作是說清丟掉了什麼、為什麼可以丟、以及在什麼參數範圍內丟棄會失效。例如把擺當作簡諧振子時忽略空氣阻力與擺幅修正，適用條件是小角度且品質因子高；超出範圍，模型不是「錯了」，而是到了它的邊界。Kuhn 1962 提醒我們，常態科學（normal science）大部分時間正是在既有範式內把這種邊界測繪清楚。

A physical model is never a replica of reality, but a simplification that deliberately discards secondary effects and retains the dominant mechanism. The expert’s job is to state clearly what has been discarded, why it may be discarded, and in what parameter range the discarding will fail. For example, when a pendulum is treated as a simple harmonic oscillator, air resistance and the amplitude correction are ignored, and the applicable conditions are small angles and a high quality factor; beyond that range, the model is not “wrong”, but has reached its boundary. Kuhn 1962 reminds us that normal science spends most of its time precisely mapping such boundaries clearly within an existing paradigm.

Every model carries a domain of validity. Stating that domain — temperature range, field strength, dilute limit, linear regime — is not a confession of weakness but the precise content of the claim. Examiners probe exactly there: what happens at twice the amplitude, ten times the pressure, or near the phase transition where your approximation must break?

### 核心心智模型 4：可重現性是證據的門檻 Reproducibility Is the Evidentiary Threshold

別人用你的論文、數據與程式碼能否重現你的圖，是結果可信度的最低門檻。這要求原始數據不可覆寫、分析程式有版本控制、隨機種子有記錄、儀器設定與校準日期寫進實驗日誌。Ioannidis 2005 警告，在低功效、小樣本、多重比較的領域，多數宣稱的發現其實是假陽性；Nosek 2015 主持的大型重現計劃亦顯示心理學效應重現率遠低於預期。物理專題規模雖小，紀律相同：預先登記分析計劃（pre-registration）能防止看著數據改假設。

Whether other people can reproduce your figures using your thesis, data and code is the minimum threshold for the credibility of a result. This requires that raw data are not overwritten, analysis code is under version control, random seeds are recorded, and instrument settings and calibration dates are written into the laboratory log. Ioannidis 2005 warns that in fields with low power, small samples and multiple comparisons, most claimed discoveries are in fact false positives; the large-scale reproducibility project led by Nosek 2015 likewise showed that the replication rate of psychological effects was far lower than expected. A physics capstone is small in scale, but the discipline is the same: pre-registering the analysis plan can prevent changing the hypothesis after looking at the data.

Reproducibility is not bureaucratic overhead; it is what separates evidence from anecdote. Keep raw data read-only, script every transformation from raw to figure, record software versions and random seeds, and log instrument settings with dates. If a figure cannot be regenerated by one command, it is not yet a result.

### 核心心智模型 5：寫作即思考 Writing Is Thinking

論文不是研究完成後的包裝，而是研究本身的一部分。寫引言時被迫回答「為什麼這個問題重要、已有工作缺什麼」；寫方法時被迫承認哪些參數沒有記錄；寫討論時被迫區分數據支持的結論與自己的猜測。Ginsparg 2011 回顧 arXiv 的發展時指出，預印本把傳播速度與同行評審解耦，讓寫作與反饋的循環大幅縮短；對專題生而言，每兩週交一版草稿給導師，效果遠勝期末交一版「完美」稿。

A thesis is not packaging applied after the research is complete, but part of the research itself. Writing the introduction forces one to answer “why is this question important, and what is missing from existing work”; writing the methods forces one to admit which parameters were not recorded; writing the discussion forces one to distinguish conclusions supported by the data from one’s own speculation. When Ginsparg 2011 reviewed the development of arXiv, he pointed out that preprints decouple the speed of dissemination from peer review, greatly shortening the cycle of writing and feedback; for a capstone student, submitting a draft to the supervisor every two weeks is far more effective than submitting one “perfect” draft at the end of term.

Writing exposes gaps that thinking in the head conceals. Draft the introduction and methods before data-taking ends; the questions you cannot yet answer become your experimental checklist. A thesis is an argument with figures as evidence, not a diary of everything you did in chronological order.

## 關鍵方程 Key Equations

不確定度傳播（獨立變量）是每個專題都要用到的第一條方程：

Uncertainty propagation (for independent variables) is the first equation that every capstone project must use:

$$ \sigma_f^2 = \sum_i \left(\frac{\partial f}{\partial x_i}\right)^2 \sigma_{x_i}^2 \quad \text{(uncertainty propagation)} $$

擬合優度用約化卡方判斷，自由度 $\nu$ 等於數據點數減去擬合參數數：

Goodness of fit is judged using the reduced chi-square, where the number of degrees of freedom $\nu$ equals the number of data points minus the number of fitted parameters:

$$ \chi^2_\nu = \frac{1}{\nu}\sum_{i=1}^{N}\frac{(y_i - f(x_i))^2}{\sigma_i^2} \quad \text{(reduced chi-square)} $$

訊噪比隨平均次數的平方根改善，這決定了要重複測量多少次：

The signal-to-noise ratio improves as the square root of the number of averages, and this determines how many times a measurement must be repeated:

$$ \mathrm{SNR}_N = \sqrt{N}\,\mathrm{SNR}_1 \quad \text{(signal averaging)} $$

檢定力（power）分析把效應大小、顯著水準與樣本數連起來，避免做完才發現實驗根本分辨不了預期效應：

Power analysis links effect size, significance level and sample size together, avoiding the discovery, only after finishing, that the experiment fundamentally cannot distinguish the expected effect:

$$ n \approx \frac{2\left(z_{1-\alpha/2}+z_{1-\beta}\right)^2\sigma^2}{\Delta^2} \quad \text{(sample size per group)} $$

原文提到的 h 指數由 Hirsch 2005 提出，定義為發表清單中至少有 h 篇論文各被引用至少 h 次的最大 h：

The h-index mentioned in the original text was proposed by Hirsch 2005, and is defined as the largest h such that, in the publication list, at least h papers have each been cited at least h times:

$$ h = \max_i \{i : N_i \geq i\} \quad \text{(Hirsch 2005)} $$

貝氏因子比較兩個模型對數據的整體解釋力，避免只報告 p 值造成的誤讀：

The Bayes factor compares the overall explanatory power of two models for the data, avoiding the misreading caused by reporting only a p-value:

$$ B_{10} = \frac{p(D \mid M_1)}{p(D \mid M_0)} \quad \text{(Bayes factor)} $$

常數方面原文列出普朗克常數與光速，專題中引用常數應使用 CODATA 值並註明不確定度：$h = 6.626 \times 10^{-34}\,\text{J·s}$，$\hbar = h/2\pi = 1.054 \times 10^{-34}\,\text{J·s}$，$c = 2.998 \times 10^8\,\text{m/s}$。自 2019 年 SI 重新定義後，$h$、$e$、$k_B$ 與 $N_A$ 為定義常數，數值精確無不確定度，這本身就是計量學從實物基準走向自然常數基準的範例，值得在論文中正確引用而非沿用舊教科書的誤差數字。

As for constants, the original text lists the Planck constant and the speed of light, and constants cited in a capstone should use CODATA values with their uncertainties stated: $h = 6.626 \times 10^{-34}\,\text{J·s}$, $\hbar = h/2\pi = 1.054 \times 10^{-34}\,\text{J·s}$, $c = 2.998 \times 10^8\,\text{m/s}$. Since the 2019 redefinition of the SI, $h$, $e$, $k_B$ and $N_A$ are defining constants whose values are exact with no uncertainty, and this is itself an example of metrology moving from artefact-based standards to natural-constant-based standards, which is worth citing correctly in a thesis rather than following the error figures in old textbooks.

## 問題 2：3 個根本分歧 Fundamental Disagreements

### 根本分歧 1：探索式 vs 驗證式研究 Exploratory vs Confirmatory

驗證式陣營主張先寫下假設、分析計劃與停止規則，再看數據，理由是人類極擅長在噪聲中看見圖案，事後挑選（cherry-picking）會把假陽性包裝成發現。探索式陣營反駁：真正的原創往往來自意外——弗萊明看見培養皿污染、彭齊亞斯與威爾遜追蹤天線噪聲——若把研究鎖死在預登記假設內，就會系統性地錯過新現象。最強的綜合立場是把兩者分工：探索階段自由試錯但不宣稱證據，驗證階段用新數據或留出集（hold-out set）檢驗探索期產生的假設，論文中明確標示每項結論屬於哪一類。

The confirmatory camp advocates writing down the hypothesis, the analysis plan and the stopping rules first, and only then looking at the data, on the grounds that humans are extremely good at seeing patterns in noise, and that cherry-picking afterwards packages false positives as discoveries. The exploratory camp rebuts this: true originality often comes from accidents — Fleming seeing a contaminated culture dish, Penzias and Wilson tracking down antenna noise — and if research is locked inside a pre-registered hypothesis, new phenomena will be systematically missed. The strongest synthesis is to divide the labour between the two: in the exploratory phase, trial and error is free but no evidence is claimed; in the confirmatory phase, new data or a hold-out set is used to test the hypotheses generated during exploration, and the thesis clearly labels which category each conclusion belongs to.

The confirmatory camp fears self-deception; the exploratory camp fears blindness. Mature practice separates the phases and labels claims accordingly: hypothesis-generating results are reported as such, and hypothesis-testing claims require data that played no role in generating the hypothesis. A capstone thesis that mixes the two without labelling will be pressed hard in the viva.

### 根本分歧 2：p 值 vs 貝氏推斷 Frequentist vs Bayesian Inference

頻率學派以 p 值與信賴區間為核心，優點是錯誤率有長期保證、程序客觀；缺點是 p 值常被誤讀為「假設為真的機率」，且在多重比較下膨脹。貝氏學派直接計算後驗機率，能把先驗知識納入，結論更貼近研究者真正想問的問題；代價是先驗選擇帶主觀性，計算也較重。Eysenbach 2006 討論開放取用與引用優勢時亦提醒，指標的呈現方式會改變行為——同樣地，報告哪種統計量會改變讀者對證據強度的判斷。專題層面的務實做法是同時報告效應大小、信賴區間與原始數據圖，讓結論不依賴單一數字。

The frequentist school takes p-values and confidence intervals as its core; its advantages are that error rates have long-term guarantees and the procedures are objective, while its disadvantages are that a p-value is often misread as “the probability that the hypothesis is true”, and that it inflates under multiple comparisons. The Bayesian school directly calculates posterior probabilities and can incorporate prior knowledge, so its conclusions come closer to the question the researcher really wants to ask; the cost is that the choice of prior carries subjectivity, and the computation is heavier. When Eysenbach 2006 discussed open access and the citation advantage, he also reminded us that the way metrics are presented changes behaviour — likewise, which statistic is reported changes the reader’s judgement of the strength of the evidence. The pragmatic approach at capstone level is to report the effect size, the confidence interval and a plot of the raw data together, so that the conclusion does not depend on a single number.

Neither framework rescues a badly designed experiment. Report effect sizes with intervals, show the data points rather than only bar charts, and state what difference would have been physically meaningful before looking at significance. Statistical significance without physical significance is a common capstone trap.

### 根本分歧 3：發表指標 vs 研究品質 Metrics vs Quality

Hirsch 2005 的 h 指數、期刊影響因子與引用數提供了可比較的量化指標，管理者喜歡它們的可排序性；批評者指出指標一旦成為目標就會被操縱（Goodhart 定律），誘發切香腸式發表（salami slicing）、引用圈與追逐熱門題目。Lariviere 2013 的研究顯示期刊影響因子與單篇論文被引的相關性遠弱於一般假設；Wager 2009 與 Harnad 2008 則分別從出版倫理與開放取用角度主張，評價應回到論文內容本身。對專題生而言，教訓是把指標當作資訊而非目標：選題應以問題價值與可行性為準，而不是以「容易發表」為準。

The h-index of Hirsch 2005, journal impact factors and citation counts provide comparable quantitative metrics, and managers like their sortability; critics point out that once a metric becomes a target it will be manipulated (Goodhart’s law), inducing salami slicing, citation circles and chasing fashionable topics. The research of Lariviere 2013 shows that the correlation between a journal’s impact factor and the citations of an individual paper is far weaker than is generally assumed; Wager 2009 and Harnad 2008, respectively from the perspectives of publication ethics and open access, argue that evaluation should return to the content of the paper itself. For a capstone student, the lesson is to treat metrics as information rather than as targets: topic selection should be based on the value and feasibility of the question, not on what is “easy to publish”.

Metrics describe attention, not truth. A capstone is assessed on the quality of its question, method, and argument — none of which a citation count can measure. Learning to read a paper critically, rather than by its journal brand, is a core capstone skill that transfers to every later research role.

## 問題 3：深度理解 10 問 Ten Questions for Deep Understanding

1. 你的專題問題若答案是否定的（null result），這個結果排除了什麼參數空間？為什麼這仍然是貢獻？If your result is null, what parameter space does it exclude, and why is that still a contribution?
2. 競爭模型之間最小的可分辨差異是多少？你的系統誤差預算中哪一項最接近這個門檻？What is the smallest discriminating difference between rival models, and which systematic error comes closest to it?
3. 你的分析流程中，哪些步驟若換一個人重做會得到不同結果？如何把這些步驟自動化或記錄下來？Which steps in your analysis workflow would give a different result if another person redid them? How do you automate those steps or record them?
4. 若把樣本數加倍，隨機誤差與系統誤差各如何變化？哪一個先成為瓶頸？If you double the sample, how do random and systematic errors scale, and which bottlenecks first?
5. 你的模型忽略了哪三個效應？逐一估計它們的量級，證明忽略是合理的。Which three effects does your model neglect, and what order-of-magnitude estimate justifies each neglect?
6. 什麼觀測會讓你放棄目前的解釋？這個判準是在看數據之前還是之後訂下的？What observation would make you abandon your interpretation, and was that criterion set before seeing the data?
7. 論文引言中引用的每篇文獻，你能否用一句話說出它與你的問題的關係？Can you state in one sentence how each cited paper bears on your question?
8. 你的主要圖（key figure）若拿掉標題與說明，讀者能否自行讀出結論與不確定度？Does your key figure communicate its conclusion and uncertainty without its caption?
9. 若導師要求你把專題縮短一半時間，你會砍掉哪部分、保留哪部分？理由是什麼？If the project were halved in time, what would you cut and what would you protect, and why?
10. 你的結論外推到實驗條件之外時，最先失效的假設是哪一個？When extrapolating beyond your measured conditions, which assumption fails first?

## Deep Dive 1：選題與文獻回顧 Scoping and Literature Review

選題的藝術在於找到「重要性 × 可行性」的交集。重要性來自文獻缺口：已有工作在某個參數範圍沒有測量、兩個模型的預測尚未被裁決、或某個教科書效應從未在你的系統上驗證。可行性來自資源盤點：儀器可用時數、樣品製備週期、計算資源、你自己的技能缺口。把候選題目寫成一頁紙的提案（proposal），包含問題、競爭假設、預期訊號量級、主要風險與備案，是與導師討論的最高效方式；口頭描述的題目往往在寫下來時才暴露模糊之處。

The art of choosing a topic lies in finding the intersection of “importance × feasibility”. Importance comes from a literature gap: existing work has made no measurement in some parameter range, the predictions of two models have not yet been adjudicated, or a textbook effect has never been verified on your system. Feasibility comes from an inventory of resources: the available hours of instruments, the sample-preparation cycle, computing resources, and your own skill gaps. Writing candidate topics into a one-page proposal, including the question, the rival hypotheses, the expected order of magnitude of the signal, the main risks and a backup plan, is the most efficient way to discuss them with a supervisor; topics described orally often expose their vagueness only when they are written down.

文獻回顧不是摘要集錦，而是地圖繪製：這個領域的共識是什麼、爭議在哪、量測技術的精度前沿在哪、你的專題站在地圖的哪個座標。閱讀策略分三層：先讀綜述（review）建立全景，再讀關鍵原始論文的圖與方法，最後追蹤引用這些論文的後續工作看爭議如何演變。做筆記時記錄每篇的系統、方法、主要結果、誤差量級與局限，日後寫引言時這張表就是骨架。切忌只讀摘要就引用——考官問「那篇的樣品溫度範圍是多少」時答不出來，會直接損害可信度。

A literature review is not a collection of summaries, but map-making: what the consensus of the field is, where the controversies lie, where the precision frontier of measurement techniques lies, and at which coordinates on the map your capstone stands. The reading strategy has three layers: first read reviews to build a panorama, then read the figures and methods of key original papers, and finally track the subsequent work citing those papers to see how the controversies have evolved. When taking notes, record each paper’s system, method, main result, order of magnitude of error and limitations; when the introduction is written later, this table will be its skeleton. Never cite a paper after reading only its abstract — being unable to answer when an examiner asks “what was the sample temperature range of that paper” directly damages credibility.

| English | 中英對照 | Practical meaning | 實務意義 |
|---|---|---|---|
| Research question | 研究問題 | A falsifiable, quantified claim | 可證偽且可量化的主張 |
| Literature gap | 文獻缺口 | What is unknown or untested | 未知或未檢驗之處 |
| Pilot study | 先導試驗 | Small run to test feasibility | 小規模驗證可行性 |
| Risk register | 風險登記表 | Failure modes with mitigations | 失效模式與對策清單 |

訊號量級估計是選題階段的守門員。用費米估計（Fermi estimation）把預期效應算到數量級，再與儀器噪聲底比較；若訊噪比先天小於一且無法靠平均改善，題目在物理上就不可行，早放棄比晚放棄便宜得多。

Estimating the order of magnitude of the signal is the gatekeeper at the topic-selection stage. Use Fermi estimation to calculate the expected effect to order of magnitude, then compare it with the instrument noise floor; if the signal-to-noise ratio is inherently less than one and cannot be improved by averaging, the topic is physically infeasible, and abandoning it early is far cheaper than abandoning it late.

$$ \mathrm{SNR} = \frac{\text{expected signal}}{\text{noise in measurement bandwidth}} \gtrsim 3 \quad \text{(feasibility gate)} $$

```mermaid
graph TD
    A[候選題目 Candidate topics] --> B[文獻地圖 Literature map]
    B --> C{缺口存在? Gap exists?}
    C -->|否 No| A
    C -->|是 Yes| D[量級估計 Order-of-magnitude estimate]
    D --> E{訊噪比足夠? SNR adequate?}
    E -->|否 No| A
    E -->|是 Yes| F[一頁提案 One-page proposal]
    F --> G[導師討論 Supervisor discussion]
```

## Deep Dive 2：實驗與計算設計 Experimental and Computational Design

設計的核心是控制變量與對照。改變一個參數時，其餘條件要嘛固定、要嘛隨機化、要嘛記錄下來事後校正。溫度漂移、電源紋波、機械振動這類環境因素常以與訊號相同的時間尺度變化，製造假效應；交錯測量（interleaving）——在條件 A 與 B 之間快速來回切換而非先做完所有 A 再做 B——能把慢漂移轉化為共同模式噪聲而大幅抵消。盲法（blinding）在物理專題中同樣適用：分析者在擬合完成前不知道樣品標籤，可避免無意識地調整篩選條件迎合預期。

The core of design is control variables and controls. When one parameter is changed, the remaining conditions must either be fixed, randomised, or recorded and corrected for afterwards. Environmental factors such as temperature drift, power-supply ripple and mechanical vibration often vary on the same timescale as the signal and create false effects; interleaving — rapidly switching back and forth between conditions A and B, rather than completing all of A first and then B — can convert slow drift into common-mode noise and largely cancel it. Blinding likewise applies in a physics capstone: if the analyst does not know the sample labels before the fitting is complete, unconsciously adjusting the selection criteria to suit expectations can be avoided.

計算型專題的設計紀律對應地是收斂性檢驗：網格加密一倍、時間步減半、邊界擴大，結果變化多少？數值誤差要像實驗誤差一樣進入預算表。蒙地卡羅模擬要報告統計誤差隨樣本數的縮放，並用解析已知的極限情形驗證程式——例如在弱耦合或高溫極限與理論值對照。沒有驗證的模擬只是動畫。

The corresponding design discipline for a computational capstone is convergence testing: if the grid is refined by a factor of two, the time step is halved, and the boundary is enlarged, how much does the result change? Numerical error must enter the budget table just like experimental error. A Monte Carlo simulation must report how its statistical error scales with sample size, and must verify the program against analytically known limiting cases — for example, comparing it with the theoretical value in the weak-coupling or high-temperature limit. A simulation without verification is merely an animation.

| English | 中英對照 | Practical meaning | 實務意義 |
|---|---|---|---|
| Control variable | 控制變量 | Held fixed or randomised | 固定或隨機化 |
| Interleaving | 交錯測量 | Alternating conditions to cancel drift | 來回切換抵消漂移 |
| Convergence test | 收斂檢驗 | Refining grid until stable | 加密網格至結果穩定 |
| Benchmark limit | 基準極限 | Analytically known case | 解析已知情形驗證程式 |

重複次數由檢定力分析決定，而不是由剩餘時間決定。先用先導數據估計標準差 $\sigma$ 與想分辨的差異 $\Delta$，再算所需樣本數；若算出的次數遠超可行範圍，應改進方法降低 $\sigma$，而不是硬做一個注定無結論的實驗。

The number of repetitions is determined by power analysis, not by the time remaining. First use pilot data to estimate the standard deviation $\sigma$ and the difference $\Delta$ that you want to distinguish, then calculate the required sample size; if the calculated number far exceeds the feasible range, the method should be improved to reduce $\sigma$, rather than forcing through an experiment that is destined to be inconclusive.

$$ \sigma_{\bar{x}} = \frac{\sigma}{\sqrt{N}} \quad \text{(standard error of the mean)} $$

```mermaid
graph TD
    A[競爭假設 Rival hypotheses] --> B[所需精度 Required precision]
    B --> C[誤差預算 Uncertainty budget]
    C --> D[對照與交錯 Controls and interleaving]
    D --> E[先導試驗 Pilot run]
    E --> F{達到精度? Precision met?}
    F -->|否 No| C
    F -->|是 Yes| G[正式數據 Production data]
```

## Deep Dive 3：數據分析與統計推斷 Data Analysis and Inference

分析的第一步永遠是畫圖看原始數據，而不是跑擬合。散點圖、殘差圖、時間序列圖能暴露漂移、離群點與儀器故障模式，這些在彙總統計量中完全看不見。擬合時要報告參數的信賴區間與參數間的相關性——兩個參數高度相關時，單獨報各自的誤差會誤導。殘差若呈現系統性結構（例如彎曲），說明模型缺了某個效應，這比卡方數值本身更有資訊。

The first step of analysis is always to plot and look at the raw data, not to run a fit. Scatter plots, residual plots and time-series plots can expose drift, outliers and instrument failure modes, which are completely invisible in summary statistics. When fitting, the confidence intervals of the parameters and the correlations between parameters must be reported — when two parameters are highly correlated, reporting each of their errors separately is misleading. If the residuals show systematic structure (for example, curvature), this indicates that the model is missing an effect, which is more informative than the chi-square value itself.

離群點處理必須有事前規則：儀器故障有日誌記錄者可剔除，僅因「偏離預期」而剔除則是造假的開端。穩健統計（robust statistics）如中位數與 MAD 能降低離群點影響，但要在論文中說明選用理由。所有篩選條件、擬合範圍與模型選擇都應在分析日誌中留痕，讓考官能追溯每個決定。數據與程式碼的版本控制（git）不是軟體工程師的專利，而是研究者的實驗日誌本。

Outlier handling must have rules set in advance: cases of instrument failure with log records may be excluded, whereas excluding points merely because they “deviate from expectations” is the beginning of fabrication. Robust statistics such as the median and the MAD can reduce the influence of outliers, but the reason for choosing them must be explained in the thesis. All selection criteria, fitting ranges and model choices should leave a trace in the analysis log, so that an examiner can trace every decision. Version control (git) of data and code is not the preserve of software engineers, but the researcher’s laboratory notebook.

| English | 中英對照 | Practical meaning | 實務意義 |
|---|---|---|---|
| Residual plot | 殘差圖 | Data minus model vs variable | 數據減模型對變量作圖 |
| Outlier rule | 離群規則 | Pre-set exclusion criterion | 事前訂定的剔除準則 |
| Effect size | 效應大小 | Magnitude in physical units | 以物理單位表示的量級 |
| Version control | 版本控制 | Tracked history of code and text | 程式與文稿的歷史追蹤 |

模型比較可用資訊準則在擬合優度與參數數目之間取捨，避免用更多參數硬湊數據：

Model comparison can use information criteria to trade off goodness of fit against the number of parameters, avoiding the use of more parameters to force-fit the data:

$$ \mathrm{AIC} = 2k - 2\ln\hat{L} \quad \text{(Akaike information criterion)} $$

```mermaid
graph TD
    A[原始數據 Raw data] --> B[畫圖檢查 Plot and inspect]
    B --> C[事前規則篩選 Pre-set filtering]
    C --> D[擬合與殘差 Fit and residuals]
    D --> E{殘差有結構? Structured residuals?}
    E -->|是 Yes| F[修正模型 Revise model]
    F --> D
    E -->|否 No| G[區間與效應大小 Intervals and effect size]
```

## Deep Dive 4：論文寫作與發表 Thesis Writing and Publication

論文結構是論證結構：引言提出問題與缺口，方法讓人能重現，結果只呈現證據不偷渡解釋，討論才把證據與文獻對話並承認局限，結論回答引言的問題。每一節的長度應與其論證負擔成比例——方法太短是專題論文最常見的扣分項，因為考官無法判斷結果是否可信。圖的設計原則是自足：軸標籤含單位、誤差棒有定義、圖例不依賴正文、顏色對色盲友善且黑白列印可辨。

The structure of a thesis is the structure of an argument: the introduction poses the question and the gap, the methods let others reproduce the work, the results present only the evidence without smuggling in interpretation, the discussion then puts the evidence into dialogue with the literature and admits the limitations, and the conclusion answers the question of the introduction. The length of each section should be proportional to its argumentative burden — methods that are too short are the most common source of lost marks in a capstone thesis, because the examiner cannot judge whether the result is credible. The design principle for figures is self-containedness: axis labels include units, error bars are defined, the legend does not depend on the main text, and the colours are colourblind-friendly and distinguishable in black-and-white printing.

發表倫理涵蓋作者資格（authorship）、數據誠信、引用規範與利益衝突申報。Wager 2009 總結的出版倫理準則強調，作者必須對工作的每個部分負責，不能掛名不能代寫。Harnad 2008 主張的開放取用（open access）與 Ginsparg 2011 描述的 arXiv 預印本文化，共同改變了物理學的傳播方式：專題成果即使未投期刊，也應以可引用的形式存檔，附上數據與程式碼，讓後來的學生能接續。Eysenbach 2006 發現開放取用論文有引用優勢，提醒我們可見度本身是影響力的一部分，但不應為引用數扭曲研究問題。

Publication ethics covers authorship, data integrity, citation norms and the declaration of conflicts of interest. The publication-ethics guidelines summarised by Wager 2009 emphasise that authors must be responsible for every part of the work, and may neither lend their names nor use ghostwriting. The open access advocated by Harnad 2008 and the arXiv preprint culture described by Ginsparg 2011 together changed the way physics is disseminated: even if capstone results are not submitted to a journal, they should be archived in a citable form, together with the data and code, so that later students can build on them. Eysenbach 2006 found that open-access papers have a citation advantage, reminding us that visibility is itself part of influence, but the research question should not be distorted for the sake of citation counts.

| English | 中英對照 | Practical meaning | 實務意義 |
|---|---|---|---|
| Thesis argument | 論文論證 | Question, evidence, conclusion chain | 問題、證據、結論的鏈條 |
| Authorship | 作者資格 | Responsibility for the work | 對工作內容負責 |
| Preprint | 預印本 | Public draft before peer review | 同行評審前的公開草稿 |
| Open access | 開放取用 | Free to read and reuse | 免費閱讀與再利用 |

引用格式的一致性是專業度的訊號：期刊名縮寫、年份、卷頁或 DOI 齊全，文內引用與文獻表一一對應。管理文獻用 Zotero 或 BibTeX 而非手打，能避免九成格式錯誤。

Consistency of citation format is a signal of professionalism: journal-name abbreviations, year, volume and pages or DOI are all complete, and in-text citations and the reference list correspond one to one. Managing the literature with Zotero or BibTeX rather than typing it by hand can avoid ninety percent of format errors.

$$ \text{Impact} \neq \text{quality}; \quad \text{citations measure attention, not truth} $$

```mermaid
graph TD
    A[研究問題 Question] --> B[引言 Introduction]
    B --> C[方法 Methods]
    C --> D[結果 Results]
    D --> E[討論 Discussion]
    E --> F[結論 Conclusion]
    F --> G{回答了問題? Question answered?}
    G -->|否 No| B
    G -->|是 Yes| H[存檔與分享 Archive and share]
```

## Deep Dive 5：口頭答辯與研究生涯 Defence and Research Career

答辯（viva / defence）考的不是記憶，而是所有權：你能否解釋每個選擇、承認每個局限、並在被指出錯誤時冷靜修正而非防衛。準備方式是預演最尖銳的問題清單——為什麼用這個模型、誤差棒怎麼來的、若重做會改什麼、你的結果與文獻矛盾時你信哪邊。回答不知道的問題時，誠實說不知道並提出查證方法，遠勝於即興編造。考官通常在尋找「這個人能否獨立做研究」的證據，而誠實面對邊界正是核心證據。

The viva / defence tests not memory, but ownership: whether you can explain every choice, admit every limitation, and, when an error is pointed out, correct it calmly rather than becoming defensive. The way to prepare is to rehearse a list of the sharpest questions — why this model is used, how the error bars were obtained, what you would change if you did it again, and which side you believe when your result contradicts the literature. When answering a question you do not know, honestly saying that you do not know and proposing a way to verify it is far better than improvising a fabrication. Examiners are usually looking for evidence of “can this person do research independently”, and honestly facing the boundaries is exactly the core evidence.

專題的產出除了分數，還包括可遷移的技能組合：文獻檢索、儀器或程式能力、統計推斷、技術寫作、簡報與時間管理。這些技能在申請研究院、工業界研發職位時都是具體證據，前提是你能用一頁紙說清問題、方法、結果與你的個人貢獻。把專題的數據、程式碼與論文整理成公開的作品集（portfolio），是把一年工作轉化為長期資產的最後一步。Merton 1973 描述的科學規範——普遍主義、公有性、無私利性與有組織的懷疑——在專題尺度上就是：讓證據說話、分享方法、承認局限、歡迎質疑。

Besides the grade, the output of a capstone includes a transferable set of skills: literature searching, instrument or programming ability, statistical inference, technical writing, presentation and time management. These skills are all concrete evidence when applying to graduate school or to industry research-and-development positions, provided that you can state clearly on one page the question, the method, the results and your personal contribution. Organising the capstone’s data, code and thesis into a public portfolio is the final step in converting a year’s work into a long-term asset. The norms of science described by Merton 1973 — universalism, communality, disinterestedness and organised scepticism — amount, at capstone scale, to this: let the evidence speak, share the methods, admit the limitations, and welcome questioning.

| English | 中英對照 | Practical meaning | 實務意義 |
|---|---|---|---|
| Viva defence | 口頭答辯 | Oral examination of the thesis | 論文的口頭考試 |
| Ownership | 所有權感 | Ability to justify every choice | 能為每個選擇辯護 |
| Portfolio | 作品集 | Archived thesis, data, code | 存檔的論文、數據與程式 |
| Transferable skills | 可遷移技能 | Skills beyond the topic | 超越題目本身的技能 |

時間管理的量化原則是把寫作與答辯準備當作正式工作包排進甘特圖，而不是塞進剩餘時間：

The quantitative principle of time management is to schedule writing and defence preparation as formal work packages in a Gantt chart, rather than squeezing them into the remaining time:

$$ T_{\text{total}} = T_{\text{scope}} + T_{\text{pilot}} + T_{\text{data}} + T_{\text{analysis}} + T_{\text{writing}} + T_{\text{buffer}} $$

```mermaid
graph TD
    A[論文完成 Thesis complete] --> B[尖銳問題清單 Hard questions list]
    B --> C[預演答辯 Mock viva]
    C --> D[修正弱點 Fix weaknesses]
    D --> E[正式答辯 Defence]
    E --> F[作品集存檔 Portfolio archive]
    F --> G[下一步 Next step: MSc, PhD, industry]
```

## 詳解與自測 Worked Solutions

### 詳解 1：零結果的價值 Value of a Null Result

零結果排除了效應大於某個上限的可能性，這個上限就是貢獻。例如搜尋某種新耦合，測得耦合常數小於 $10^{-6}$（95% 信賴水準），後續理論模型必須與此相容，實驗設計也知道要把靈敏度推到哪裡才有機會。寫法上要報告上限的計算方法、靈敏度曲線與主要背景來源，而不是只寫「沒有觀察到效應」。考官對零結果專題的評價取決於靈敏度是否可信：誤差預算越完整，上限越有說服力。歷史上邁克生—莫雷實驗的零結果排除了以太漂移的預期量級，成為相對論的關鍵背景證據，說明「什麼都沒測到」在精度足夠時是強有力的物理陳述。

A null result excludes the possibility that the effect is larger than some upper limit, and that upper limit is the contribution. For example, in searching for a new coupling, if the coupling constant is measured to be less than $10^{-6}$ (at the 95% confidence level), subsequent theoretical models must be compatible with this, and experimental design also knows to what point the sensitivity must be pushed for there to be a chance. In writing it up, the method for calculating the upper limit, the sensitivity curve and the main background sources should be reported, rather than merely writing “no effect was observed”. An examiner’s evaluation of a null-result capstone depends on whether the sensitivity is credible: the more complete the uncertainty budget, the more persuasive the upper limit. Historically, the null result of the Michelson–Morley experiment excluded the expected magnitude of aether drift and became key background evidence for relativity, showing that “measuring nothing”, when the precision is sufficient, is a powerful physical statement.

A null result is an upper limit, and an upper limit with a credible sensitivity budget constrains every later model. Report the limit, its confidence level, and the background that sets it.

### 詳解 2：分辨差異與系統誤差 Discriminating Difference vs Systematics

先算競爭模型預測差 $\Delta$，再逐項列系統誤差並與 $\Delta$ 比較。最接近 $\Delta$ 的那一項決定成敗，應優先用校準、對照或改變條件的方法壓低它。例如測量重力加速度分辨兩個地點的差異時，計時精度容易達標，空氣浮力與擺長熱膨脹反而是瓶頸。若系統誤差總和超過 $\Delta$，誠實的結論是本設計無法裁決，應改設計而非硬下結論；把這個判斷寫進論文討論，顯示的是成熟而非失敗。

First calculate the prediction difference $\Delta$ between the rival models, then list the systematic errors item by item and compare each with $\Delta$. The item closest to $\Delta$ determines success or failure, and calibration, controls or changing the conditions should be used as a priority to suppress it. For example, when measuring the acceleration due to gravity to distinguish the difference between two locations, timing precision easily meets the target, whereas air buoyancy and the thermal expansion of the pendulum length are instead the bottlenecks. If the total systematic error exceeds $\Delta$, the honest conclusion is that this design cannot adjudicate, and the design should be changed rather than a conclusion forced; writing this judgement into the thesis discussion shows maturity, not failure.

Compare every systematic term against the model difference you must resolve. The largest term owns your schedule; if the total exceeds the difference, redesign rather than over-claim.

### 詳解 3：讓分析可重現 Making Analysis Reproducible

把從原始數據到每張圖的步驟寫成腳本，參數集中在設定檔，隨機種子固定，軟體版本記錄在 README。手動在試算表中刪點、改值是最常見的不可重現來源，應改為腳本中的明確規則並附理由。完成後做一次「乾淨重跑」測試：在新資料夾只用原始數據與腳本重建全部圖表，成功才算可重現。這套紀律在日後團隊研究中直接對應數據管理計劃（data management plan）的要求。

Write the steps from the raw data to every figure as scripts, with parameters centralised in a configuration file, the random seed fixed, and software versions recorded in the README. Manually deleting points and changing values in a spreadsheet is the most common source of irreproducibility, and should be replaced by explicit rules in the script, with reasons given. After completion, perform a “clean rerun” test: in a new folder, using only the raw data and the scripts, rebuild all the figures and tables; only success counts as reproducible. In later team research, this discipline corresponds directly to the requirements of a data management plan.

One command should rebuild every figure from raw data. Manual spreadsheet edits are where reproducibility goes to die; encode every exclusion as a stated rule in code.

### 詳解 4：樣本數與誤差瓶頸 Sample Size and Error Bottleneck

隨機誤差隨 $1/\sqrt{N}$ 下降，系統誤差不隨 $N$ 下降。樣本加倍只讓隨機部分變為原來的 $1/\sqrt{2} \approx 0.71$。當隨機誤差已降到系統誤差的三分之一以下，繼續加樣本幾乎不改善總誤差，資源應轉投校準與對照實驗。先畫出總誤差對 $N$ 的曲線再決定測量次數，能避免在錯誤的方向上勤奮。這也是檢定力分析的實務面：先知道瓶頸在哪，再分配時間。

Random error falls as $1/\sqrt{N}$, while systematic error does not fall with $N$. Doubling the sample makes only the random part become $1/\sqrt{2} \approx 0.71$ of its original value. When the random error has already fallen below one third of the systematic error, continuing to add samples barely improves the total error, and resources should be transferred to calibration and control experiments. Plotting the curve of total error against $N$ first and only then deciding the number of measurements can avoid diligence in the wrong direction. This is also the practical side of power analysis: first know where the bottleneck is, then allocate the time.

Random error falls as $1/\sqrt{N}$; systematic error does not. Once random error is well below the systematic floor, more data buys almost nothing — calibrate instead.

### 詳解 5：忽略效應的量級論證 Justifying Neglected Effects

逐一估計被忽略效應的量級並與保留項比較，寫成表格。例如忽略空氣阻力時，用阻力公式估計其造成的加速度修正佔重力加速度的比例；忽略熱膨脹時，用膨脹係數乘溫差估計長度相對變化。比例小於目標精度的十分之一才可安全忽略；介於十分之一與一之間要納入誤差預算；大於一則必須建模。考官喜歡看到數字而非形容詞——「很小」不是論證，「$3\times10^{-5}$，低於目標精度 $10^{-3}$ 三十倍」才是。

Estimate the order of magnitude of each neglected effect, compare it with the retained terms, and write the comparison as a table. For example, when neglecting air resistance, use the drag formula to estimate the acceleration correction it causes as a proportion of the acceleration due to gravity; when neglecting thermal expansion, use the expansion coefficient multiplied by the temperature difference to estimate the relative change in length. Only if the ratio is less than one tenth of the target precision may the effect be safely ignored; if it lies between one tenth and one, it must be included in the uncertainty budget; if it is greater than one, it must be modelled. Examiners like to see numbers rather than adjectives — “very small” is not an argument, whereas “$3\times10^{-5}$, thirty times below the target precision of $10^{-3}$” is.

Replace the word negligible with a number. Estimate each neglected effect, compare it with your target precision, and tabulate the ratios.

### 詳解 6：放棄判準與事前登記 Abandonment Criteria and Pre-registration

在看數據前寫下什麼結果會推翻你的解釋，例如「若效應在對照組同樣出現，則歸因於儀器假象」。事前判準防止事後移動球門（moving the goalposts），是 Popper 1959 可證偽性在專題尺度的落實。探索階段可以自由，但驗證宣稱必須對照事前判準；論文中把判準原文附上並逐條核對，是最有力的誠信展示。若數據迫使你修改判準，說明理由並把修改後的結論降格為探索性，留待新數據驗證。

Before looking at the data, write down what result would overturn your interpretation, for example “if the effect appears equally in the control group, it is attributed to an instrument artefact”. Criteria set in advance prevent moving the goalposts afterwards, and are the implementation of the falsifiability of Popper 1959 at capstone scale. The exploratory phase may be free, but confirmatory claims must be checked against the criteria set in advance; attaching the original wording of the criteria in the thesis and checking them item by item is the most powerful display of integrity. If the data force you to modify the criteria, explain the reason and downgrade the modified conclusion to exploratory, to await verification by new data.

Write down, before looking, what result would make you abandon the interpretation. Checking claims against pre-set criteria is falsifiability at capstone scale.

### 詳解 7：引用與問題的關係 Citations Tied to the Question

每篇引用都應能用一句話回答「它為我的問題提供了什麼」：背景共識、方法先例、競爭結果或參數數值。答不出來的引用多半是裝飾，應刪除。反之，關鍵的方法來源與最接近的競爭工作必須引用，即使其結論與你不同。文獻表是論證的一部分，不是閱讀量證明；考官抽查引用時，答得出來源與局限，比引用數量更重要。Lariviere 2013 對指標的批評同樣適用於學生論文：數量不等於品質。

Every citation should be able to answer in one sentence “what it provides for my question”: background consensus, a method precedent, a rival result, or a parameter value. Citations that cannot be answered for are mostly decoration and should be deleted. Conversely, key method sources and the closest rival work must be cited, even if their conclusions differ from yours. The reference list is part of the argument, not proof of the volume of reading; when an examiner spot-checks citations, being able to answer for their sources and limitations matters more than the number of citations. The criticism of metrics by Lariviere 2013 applies equally to a student thesis: quantity does not equal quality.

Every reference must earn its place with a one-sentence role: background, method precedent, rival result, or parameter value. Decorative citations weaken a thesis.

### 詳解 8：自足的主要圖 The Self-contained Key Figure

主要圖應讓讀者在三十秒內讀出：橫軸是什麼、縱軸是什麼、數據點與誤差棒、模型曲線、結論方向。做法包括軸標籤含單位、圖例標明每條曲線、誤差棒定義寫在圖注、關鍵數值直接標在圖上。避免雙縱軸、截斷縱軸誇大效應、以及只畫平均值柱狀圖隱藏數據分佈。圖注寫結論句而非僅描述內容，例如「效應隨溫度上升並在 300 K 飽和」比「效應對溫度圖」有用得多。

The key figure should let a reader read off, within thirty seconds: what the horizontal axis is, what the vertical axis is, the data points and error bars, the model curve, and the direction of the conclusion. The methods include axis labels with units, a legend identifying every curve, the definition of the error bars written in the caption, and key values marked directly on the figure. Avoid dual vertical axes, truncating the vertical axis to exaggerate an effect, and plotting only a bar chart of means that hides the distribution of the data. The caption should state a concluding sentence rather than merely describing the content; for example, “the effect rises with temperature and saturates at 300 K” is far more useful than “a plot of the effect against temperature”.

A key figure should state its conclusion visually: labelled axes with units, defined error bars, visible data points, and a caption that asserts rather than merely describes.

### 詳解 9：時間減半的取捨 Halving the Project

保留能回答核心問題的最小完整鏈條：一個參數範圍、一種方法、一張主要圖、完整誤差分析。砍掉的是擴展性工作——額外參數掃描、第二種方法對照、應用延伸——但保留對照組與校準，因為它們決定可信度。這個取捨練習的本質是辨認專題的最小可行版本（minimum viable project），也是風險管理：先完成最小版本並寫成草稿，再逐步擴展，任何中斷都不會留下半成品。許多專題失敗不是因為題目太難，而是因為順序錯誤，先做擴展後做核心。

Retain the smallest complete chain that can answer the core question: one parameter range, one method, one key figure, and a complete error analysis. What is cut is expansion work — extra parameter scans, a comparison with a second method, and application extensions — but the control group and calibration are retained, because they determine credibility. The essence of this trade-off exercise is identifying the minimum viable project, and it is also risk management: first complete the minimum version and write it as a draft, then expand step by step, so that any interruption will not leave a half-finished product. Many capstones fail not because the topic is too hard, but because the sequence is wrong, doing the expansion before the core.

Protect the smallest complete chain that answers the question, including controls and calibration. Cut extensions, never credibility. Finish the minimum viable project first.

### 詳解 10：外推的失效點 Where Extrapolation Fails

外推失效通常來自模型假設的邊界：線性響應在強場下飽和、稀薄近似在高密度失效、阿倫尼烏斯關係在相變附近斷裂。指出最先失效的假設並估計其失效的參數值，結論的適用範圍就清楚了。論文討論應明確寫出「本結論適用於……範圍，超出此範圍需重新驗證」，這句話保護你不被考官用極端情形擊倒，也顯示你理解模型的邊界——正是核心心智模型三的落實。

Failure of extrapolation usually comes from the boundaries of the model assumptions: a linear response saturates in a strong field, the dilute approximation fails at high density, and the Arrhenius relation breaks near a phase transition. Point out the assumption that fails first and estimate the parameter value at which it fails, and the range of applicability of the conclusion becomes clear. The thesis discussion should state explicitly “this conclusion applies within the range of …, and beyond this range it needs to be re-verified”; this sentence protects you from being knocked down by an examiner using extreme cases, and also shows that you understand the boundaries of the model — which is precisely the implementation of core mental model three.

State the domain of validity and name the first assumption that fails outside it. A bounded claim is a strong claim; an unbounded one is an invitation.

## 參考文獻 References

| Scholar | Year | Contribution to this course |
|---|---|---|
| Popper 1959 | 1959 | Falsifiability as the criterion of scientific claims |
| Kuhn 1962 | 1962 | Paradigms and normal science |
| Merton 1973 | 1973 | Norms of science: universalism, communality, disinterestedness, organised scepticism |
| Ioannidis 2005 | 2005 | Why most published research findings may be false |
| Hirsch 2005 | 2005 | The h-index for quantifying research output |
| Eysenbach 2006 | 2006 | Open access and citation advantage |
| Harnad 2008 | 2008 | Open access self-archiving advocacy |
| Wager 2009 | 2009 | Publication ethics guidelines |
| Ginsparg 2011 | 2011 | arXiv and the transformation of scholarly communication |
| Lariviere 2013 | 2013 | Journal impact factor versus article-level citations |
| Nosek 2015 | 2015 | Large-scale reproducibility project |

## 深度總結 Deep Insights Summary

1. **問題先於方法** — 先定義要裁決的競爭假設，再倒推精度與設計。Question before method — first define the rival hypotheses to be adjudicated, then work backwards to the required precision and the design.
2. **不確定度即結果** — 誤差預算與主要瓶頸必須與中心值同時報告。Uncertainty is the result — the uncertainty budget and the main bottleneck must be reported together with the central value.
3. **可重現是門檻** — 原始數據、腳本與日誌讓別人能重建你的每一張圖。Reproducibility is the threshold — the raw data, scripts and logs let other people rebuild every one of your figures.
4. **寫作即思考** — 草稿越早，漏洞暴露越早，期末越從容。Writing is thinking — the earlier the draft, the earlier the gaps are exposed, and the calmer the end of term.
5. **誠實面對邊界** — 零結果、局限與失效範圍寫清楚，是成熟研究的標誌。Face the boundaries honestly — stating null results, limitations and the range over which things fail clearly is the mark of mature research.

**自學建議 Study advice**：每週固定與導師會面並帶一頁進度與問題清單；實驗日誌當天寫完；分析腳本用 git 管理；論文草稿從第一個月就開始累積；答辯前做一次完整預演。工具方面熟悉 Python（NumPy、SciPy、Matplotlib）、文獻管理（Zotero/BibTeX）與版本控制（git），三者是專題的基礎設施，越早熟練越省時間。

**Study advice**: meet your supervisor at a fixed time every week and bring a one-page summary of progress and a list of questions; finish the laboratory log on the same day; manage the analysis scripts with git; accumulate the thesis draft from the first month; and do one complete rehearsal before the defence. As for tools, be familiar with Python (NumPy, SciPy, Matplotlib), literature management (Zotero/BibTeX) and version control (git); the three are the infrastructure of the capstone, and the earlier you become proficient, the more time you save.

