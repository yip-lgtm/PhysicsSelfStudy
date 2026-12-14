# PHYS 3060 — Physics Internship 物理實習

> HKUST PHYS 3060（原文標示：業界／實驗室工作經驗、不少於 160 小時、P/F 評級；正式時數、評核比例與先修要求以當學期課程大綱為準）。
> 本檔案不是求職雞湯，而是一套可量度、可覆盤的實習作業系統：選崗、入職、交付、溝通、失敗處理、交接與職業資本累積。
> This file treats an internship as applied physics under constraints: scarce time, incomplete information, real stakeholders, and evidence that must survive other people's scrutiny.

HKUST PHYS 3060 (source states: industry/laboratory work experience, at least 160 hours, pass/fail; formal hours, assessment weights and prerequisites follow the term syllabus). This file is a measurable, reviewable operating system for an internship: choosing a role, onboarding, delivering, communicating, handling failure, handing over and accumulating career capital.

---

## 0. 雙語概念表 Bilingual Concept Table

| English | 中文 | Operational meaning 操作定義 |
|---|---|---|
| Constraint | 約束 | 時間、預算、儀器、安全、法規或人力上限；方案必須在界內成立 |
| Stakeholder | 持份者 | 會使用、批准、付費或承擔後果的人，不只是直屬上司 |
| Deliverable | 交付物 | 有接收者、格式、期限與驗收標準的產出 |
| Baseline | 基線 | 改善前可重複量度的狀態；無基線就無「提升」 |
| Acceptance criterion | 驗收準則 | 事先寫明何謂完成，例如誤差、速度、穩定性門檻 |
| Uncertainty budget | 不確定度預算 | 逐項列出誤差來源、大小與合成方法 |
| Reproducibility | 可重現性 | 另一人用同一數據、程式與參數得到同一結果 |
| Version control | 版本控制 | 追蹤檔案變更、作者與理由，可回溯與合併 |
| Code review | 程式碼審查 | 同儕在合併前檢查正確性、可讀性與風險 |
| Onboarding | 入職融入 | 取得權限、理解系統、建立聯絡網與首個小交付 |
| Mentorship | 指導 | 有經驗者提供回饋、脈絡與職業判斷，不等於代做 |
| Weak tie | 弱連結 | 不常聯絡但跨圈子的人，常帶來新資訊（Granovetter, 1973） |
| Career capital | 職業資本 | 可攜帶的技能、證據、聲譽與人際連結總和 |
| Handover | 交接 | 使接手者能在無原作者在場時繼續運作 |
| Post-mortem | 事後檢討 | 不追責地重建事件、根因與防再發措施 |
| Scope creep | 範圍蔓延 | 未經重新估時與批准而不斷加入需求 |
| Opportunity cost | 機會成本 | 選擇一崗位而放棄的最佳替代方案價值 |
| Expected value | 期望值 | 各結果價值乘概率後求和，用於比較不確定選項 |
| Signal vs noise | 訊號與噪聲 | 可行動資訊相對隨機波動的比例 |
| Portfolio evidence | 作品證據 | 報告、圖表、程式、演示等可核查成果，而非自述形容詞 |

---

## 1. 五個核心心智模型 Five Core Mental Models

### 模型一：實習是在真實約束下做物理 Physics under real constraints
課堂題目通常給齊數據並隱含唯一答案；實習則要自己界定問題。物理學家帶入的不是公式庫，而是建模紀律：先畫系統邊界、列守恆量與量級、估計主導項、再決定量度甚麼。例如感測器漂移問題，先分開溫度、供電、機械應力與老化四條路徑，用受控改變逐一排除，遠勝盲目換零件。約束不是創意的敵人，而是使方案可交付的邊界條件。
*In industry, elegance is subordinate to a solution that is safe, testable, affordable and on time.*

Classroom problems supply complete data and imply a unique answer; an internship requires defining the problem. A physicist brings modelling discipline, not a formula library: draw the system boundary, list conserved quantities and orders of magnitude, estimate dominant terms, then decide what to measure. For sensor drift, separate temperature, power, mechanical stress and ageing, eliminating each by controlled changes rather than blindly swapping parts. Constraints are boundary conditions that make solutions deliverable. In industry, elegance is subordinate to a solution that is safe, testable, affordable and on time.

### 模型二：知識以「可遷移的結構」複利 Transferable structure compounds
力學、電磁學、統計物理與數據分析的價值，在於同一數學結構重現於不同領域：指數衰減同時描述 RC 電路、放射性與學習曲線；傅立葉分析同時處理光譜、振動與通訊。實習的任務是辨認結構而非背誦場景。當你能說「這是一個帶噪聲的反問題，需要正則化」，你已把物理訓練遷移到工程、金融或數據崗位。

Mechanics, electromagnetism, statistical physics and data analysis matter because the same structures recur: exponential decay describes RC circuits, radioactivity and learning curves; Fourier analysis handles spectra, vibration and communications. The task is recognising structure, not memorising settings. Saying 'this is a noisy inverse problem needing regularisation' transfers physics training into engineering, finance or data roles.

### 模型三：溝通是降低接收者的解碼成本 Communication reduces decoding cost
學術寫作證明「我懂」；職業寫作使忙碌讀者「能決策」。因此結論先行、圖表自帶結論、方法放附錄、每個數字附單位與不確定度。Zelazny（2010）強調圖表應服務一個明確訊息。這不是簡化真理，而是按讀者的時間與背景分配細節層次：主管讀一頁摘要，工程師讀方法，審核者讀原始記錄。

Academic writing proves 'I understand'; professional writing lets a busy reader decide. Hence conclusions first, self-explanatory figures, methods in appendices, numbers with units and uncertainty. Zelazny (2010) stresses charts should serve one clear message. Detail is allocated by reader time and background: managers read the summary, engineers the methods, auditors the raw records.

### 模型四：弱連結擴大搜尋半徑 Weak ties widen the search radius
Granovetter（1973）的經典研究指出，找工作資訊常經由弱連結而非密友傳播，因為弱連結連接不同資訊圈。實習期間每週與一位非直屬團隊的人談十五分鐘，問對方在解甚麼問題、用甚麼工具、甚麼技能稀缺，累積的是地圖而非名片。禮貌、具體、事後致謝並分享有用連結，才使連結可持續。

Granovetter (1973) showed job information often travels through weak ties, which connect different information circles. Each week, talk fifteen minutes with someone outside your team: their problem, tools and scarce skills. You accumulate a map, not business cards; politeness, specificity, thanks and sharing useful links sustain ties.

### 模型五：文件是未來的自己與團隊的介面 Documentation is an interface
實驗筆記、程式庫與決策紀錄同時服務三個目的：重現、交接、證明貢獻。好的紀錄寫下「為何選 A 不選 B、當時證據、已知限制」，而不只寫結果。六個月後無法重現的漂亮圖表，在職業上近乎不存在；能被他人接手的工作，才會被組織視為可靠。

Notebooks, repositories and decision records serve reproduction, handover and proof of contribution. Record why A beat B, the evidence then, and known limitations, not only results. An irreproducible figure barely exists professionally; work others can take over counts as reliable.

---

## 2. 三個根本分歧 Three Fundamental Tensions

### 分歧一：初創公司 vs 大型機構 Start-up vs large organisation
**初創最強論點：** 團隊小、決策快，實習生可接觸完整產品鏈，責任與能見度高，學習斜率陡；若公司成長，早期貢獻易被看見。**大型機構最強論點：** 流程、導師、儀器與培訓成熟，實習生學到的是可規模化的品質系統，且品牌與校友網絡具信號價值。**裁決方法：** 不要用公司大小代替盡職調查。問清直屬導師是誰、首月交付物、是否有程式審查或實驗安全訓練、實習生過去做過甚麼。若初創無導師且工作全是雜務，其「廣度」只是混亂；若大機構把實習生鎖在單一重複工序，其「制度」只是緩慢。

**Start-up case:** small teams, fast decisions, whole product chain, high responsibility and visibility, steep learning. **Large-organisation case:** mature processes, mentors, instruments and training teach scalable quality; brand and alumni networks carry signal. **Decision:** do due diligence instead of judging by size — direct mentor, first deliverable, code review or safety training, what past interns did. A mentorless start-up of odd jobs is chaos, not breadth; a large firm locking interns into repetitive tasks is slowness, not system.

### 分歧二：學術實驗室 vs 業界研發 Research lab vs industry R&D
**學術最強論點：** 問題開放、容許長期探索，成果可發表並通往研究生學位，訓練的是提出新問題的能力。**業界最強論點：** 問題由用戶與成本定義，反饋週期短，訓練的是在不完整資訊下交付與取捨，成果直接轉化為產品。**裁決方法：** 看你下一個瓶頸。若缺研究經歷與推薦信，實驗室較佳；若缺產品意識、協作與就業證據，業界較佳。兩者都可能做嚴謹物理，差別在成功判準：新知識 vs 被採用的解決方案。

**Academic case:** open problems, long exploration, publishable results, path to postgraduate study; trains posing new questions. **Industry case:** user- and cost-defined problems, short feedback, delivering under incomplete information; results become products. **Decision:** find your next bottleneck — lacking research experience and references favours the lab; lacking product sense, collaboration and employment evidence favours industry. Both can be rigorous; success means new knowledge versus adopted solutions.

### 分歧三：技術崗 vs 可遷移技能崗 Technical vs transferable-skill role
**技術崗最強論點：** 直接累積領域深度與可核查作品，轉全職與進修的路徑清晰。**非技術崗最強論點：** 產品、諮詢、營運崗訓練問題拆解、持份者管理與商業判斷，物理背景的量化優勢在此更稀缺。**裁決方法：** 檢查崗位是否仍要求量化建模與證據判斷。若工作只剩排程與傳話，物理資本會折舊；若能把模型帶入決策，則是擴張而非離開物理。

**Technical case:** domain depth and verifiable work, clear paths onward. **Non-technical case:** product, consulting and operations train decomposition, stakeholder management and business judgement, where quantitative skill is scarcer. **Decision:** check whether the role still demands modelling and evidence-based judgement. Pure scheduling depreciates physics capital; models entering decisions expand it.

---

## 3. 十條深度問題 Ten Deep Questions

1. 如何把 160 小時實習拆成融入、訓練、貢獻、交接四階段，並為每階段定驗收證據？
2. 為何轉全職的關鍵常是可靠性與溝通而非單一技術絕活？如何量度？
3. 實習是雙向試用：僱主與實習生各應觀察哪些紅旗？
4. 實驗失敗或項目延誤時，如何向上匯報而不隱瞞、不推諉？
5. 為何業界強制程式審查與結對工作，而學術實驗室常可選？
6. 若評核含中期報告、期末報告、口頭匯報與主管評分，如何分配努力？
7. 如何設計一份主管能讀懂、工程師能重現的實習報告？
8. 如何計算總薪酬而非只看時薪，並處理期權的不確定性？
9. 博士後轉業界與博士直接轉業界，各自的資產與風險是甚麼？
10. 如何把實習經歷翻譯成履歷與 LinkedIn 敘事而不誇大？

---

## 4. 五個 Deep Dive

### Deep Dive 1：選崗是決策問題，不是排名問題 Choosing as decision theory
先列硬約束：地點、時間、安全、簽證、薪酬下限、是否計學分。再列可權衡準則：導師質素、技術深度、交付機會、網絡、轉正可能、生活成本。用加權評分把直覺外顯化，但權重必須在看結果前定下，否則只是為偏好找理由。香港與大灣區常見物理相關場景包括半導體與精密儀器、光電、數據科學、量化金融、氣象與環境監測、醫療物理與科研機構；重點不在名單，而在崗位實際工作內容。
申請材料採「證據句」格式：動詞＋對象＋方法＋量度結果。例如「以 Python 擬合光譜峰位，將波長校準殘差由 0.8 nm 降至 0.2 nm」勝過「熟悉數據分析」。面試時反問導師、首個項目、成功判準與實習生權限，答案質素本身就是組織質素的樣本。

List hard constraints first: location, time, safety, visa, pay floor, credit. Then trade-off criteria: mentor quality, technical depth, delivery chances, network, conversion, living cost. Fix weights before scoring, or scoring merely rationalises preference. Hong Kong and Greater Bay Area settings include semiconductors, precision instruments, optoelectronics, data science, quantitative finance, weather and environmental monitoring, medical physics and research institutes; actual work matters, not names. Use evidence sentences — verb, object, method, measured result: 'Fitted spectral peaks in Python, cutting calibration residuals from 0.8 nm to 0.2 nm' beats 'familiar with data analysis'. Ask interviewers about mentor, first project, success criteria and permissions; answer quality samples organisational quality.

$$S_j=\sum_{i=1}^{n} w_i x_{ij},\qquad \sum_i w_i=1,\quad 0\le x_{ij}\le 10$$

上式為崗位 \(j\) 的加權分數；\(w_i\) 是準則權重，\(x_{ij}\) 是該崗在準則 \(i\) 的評分。分數只用於暴露取捨，不能代替實地查證。

This is the weighted score of role \(j\), with criterion weights \(w_i\) and scores \(x_{ij}\). Scores expose trade-offs; they cannot replace field verification.

```mermaid
flowchart TD
    A[列硬約束] --> B[列準則與權重]
    B --> C[蒐集崗位證據]
    C --> D{通過硬約束?}
    D -- 否 --> E[淘汰]
    D -- 是 --> F[加權評分]
    F --> G[面試反問驗證]
    G --> H[選擇並記錄理由]
```

### Deep Dive 2：首兩週建立地圖 The first two weeks
融入期目標不是立刻產出，而是降低未知：組織圖、數據流、儀器清單、安全規則、術語表、關鍵聯絡人。每日寫三行紀錄：今天學到甚麼、卡在哪、明天問誰。主動索取一個小而完整的任務，例如重現一張舊圖、修一個文件錯誤、跑通測試流程；小交付建立信任，也暴露系統真實狀態。
學習曲線可用指數模型近似，提醒自己初期慢是正常，但若四週後仍無導師回饋或權限未開通，便是組織問題而非個人問題，應及早提出。

Onboarding reduces unknowns rather than producing immediately: org chart, data flows, instruments, safety rules, glossary, key contacts. Log daily what you learned, where you are stuck, whom to ask. Take a small complete task — reproduce a figure, fix documentation, run tests — to build trust and reveal the real system. Early slowness on a learning curve is normal; four weeks without mentor feedback or access is an organisational problem to raise early.

$$P(t)=P_{\max}\left(1-e^{-t/\tau}\right)$$

若 \(\tau=4\) 週，第 8 週達 \(1-e^{-2}=86.5\%\)，第 12 週達 \(95.0\%\)。此模型是規劃工具而非生理定律；任務難度改變時 \(\tau\) 也改變。

With \(\tau=4\) weeks, week 8 reaches \(1-e^{-2}=86.5\%\) and week 12 \(95.0\%\). A planning tool, not physiology; \(\tau\) changes with task difficulty.

```mermaid
gantt
    title 實習四階段 Internship phases
    dateFormat YYYY-MM-DD
    section 融入
    權限與地圖 :a1, 2027-01-04, 14d
    section 訓練
    工具與小交付 :a2, after a1, 28d
    section 貢獻
    主項目 :a3, after a2, 56d
    section 交接
    文件與演示 :a4, after a3, 14d
```

### Deep Dive 3：把物理方法帶進項目 Carrying physics method into projects
每個項目先寫一頁「問題卡」：背景、目標量、基線、約束、假設、量度方法、風險、驗收準則。做量級估計再做精密計算；做不確定度預算再宣稱改善；保留原始數據唯讀副本，分析程式納入版本控制。遇到異常先查儀器與數據管線，再談新物理——這是實驗物理最可遷移的紀律。
向上匯報採四段式：結論、證據、影響、需要決策甚麼。壞消息更要早報，並附已排除的假設與下一步選項。主管真正害怕的不是失敗，而是最後一刻才知道失敗。

Write a one-page problem card per project: background, target, baseline, constraints, assumptions, measurement, risks, acceptance criteria. Estimate magnitudes before precise calculation; budget uncertainty before claiming improvement; keep raw data read-only and code version-controlled. Check instruments and pipelines before invoking new physics. Report upward as conclusion, evidence, impact, decision needed; bad news travels early with excluded hypotheses and options. Managers fear last-minute surprises, not failure.

```mermaid
sequenceDiagram
    participant I as 實習生 Intern
    participant M as 導師 Mentor
    participant T as 團隊 Team
    I->>M: 問題卡與基線
    M->>I: 修正約束與驗收準則
    I->>T: 中期證據與風險
    T->>I: 回饋與新需求
    I->>M: 結果、不確定度、限制
    M->>T: 採納或迭代決策
```

### Deep Dive 4：薪酬、轉正與職業資本 Pay, conversion and capital
總薪酬包括基本薪金、獎金、醫療與退休福利、假期、培訓預算及期權。期權必須以概率加權且扣除行使成本與稀釋，不能用公司估值乘持股比例當現金。實習選擇的回報也不只薪酬：可攜帶技能、作品證據、推薦人與網絡常在三年尺度上更重要。
轉正評估本質是貝葉斯更新：主管以先驗印象為起點，逐週用交付可靠性、溝通清晰度與協作行為更新。一次驚艷演示的權重，低於八週穩定交付的累積證據。

Total compensation includes salary, bonus, medical and retirement benefits, leave, training and equity. Probability-weight equity net of exercise cost and dilution; valuation times share is not cash. Portable skills, portfolio evidence, referees and networks often outweigh pay over three years. Conversion is Bayesian updating on weekly reliability, communication and collaboration; eight steady weeks outweigh one dazzling presentation.

$$P(H\mid E)=\frac{P(E\mid H)P(H)}{P(E\mid H)P(H)+P(E\mid \neg H)P(\neg H)}$$

例：先驗轉正概率 \(P(H)=0.30\)，穩定交付證據在「適合」時出現概率 0.80、在「不適合」時 0.25，則後驗為 \(0.24/(0.24+0.175)=57.8\%\)。數字是示範，重點是證據要可觀察且重複。

Example: prior \(P(H)=0.30\), steady-delivery evidence probability 0.80 if suitable, 0.25 if not; posterior \(0.24/(0.24+0.175)=57.8\%\). Illustrative numbers; evidence must be observable and repeated.

```mermaid
pie title 實習回報組成（示意，非市場統計）
    "可攜帶技能" : 35
    "作品證據" : 25
    "網絡與推薦" : 20
    "薪酬" : 20
```

### Deep Dive 5：交接與敘事 Handover and narrative
交接包應含：README（目的、如何運行、輸入輸出）、數據字典、參數與版本、已知限制、故障排查、未完成事項與聯絡人。驗收方法是讓接手者在你不在場時跑通一次。期末報告結構：摘要、問題與基線、方法、結果與不確定度、限制、建議、附錄（推導與原始紀錄索引）。
履歷敘事用同一證據鏈：情境—行動—結果—反思。只寫自己確實做過的部分，團隊成果標明個人貢獻邊界；誠實的邊界反而提高可信度。

Handover package: README, data dictionary, parameters and versions, limitations, troubleshooting, unfinished items, contacts. Acceptance means the successor runs it without you. Final report: summary, problem and baseline, method, results with uncertainty, limitations, recommendations, appendix. Résumés use situation–action–result–reflection, claiming only your part; honest boundaries raise credibility.

```mermaid
mindmap
  root((實習成果))
    技能
      建模
      量度
      程式
    證據
      報告
      圖表
      程式庫
    連結
      導師
      同儕
      弱連結
    敘事
      問題
      行動
      結果
      反思
```

---

## 5. 十條編號詳解 Numbered Solutions

### 詳解 1：160 小時如何分配？
建議融入 16 小時、訓練與小交付 32 小時、主項目 96 小時、交接與報告 16 小時，合計 160 小時。融入期短而密，因為權限與地圖決定後續速度；主項目佔六成，保證有完整證據鏈；交接預留一成，避免最後一週才寫文件。若實習更長，按比例擴大主項目而非融入期。每階段以證據驗收：融入看聯絡人與系統圖，訓練看小交付，主項目看基線對照結果，交接看他人跑通。

Split 160 hours as 16 onboarding, 32 training and small deliveries, 96 main project, 16 handover and report. Onboarding is dense because access and maps set later speed; the project takes sixty percent for a complete evidence chain; handover reserves ten percent. Scale the project for longer internships. Verify by evidence: contacts and map, small delivery, baseline-compared results, independent run-through.

### 詳解 2：為何可靠性勝過絕活？
團隊產出受介面成本支配：遲交、失聯、結果不可重現會阻塞他人。技術絕活提高上限，可靠性提高期望值。量度方法：準時交付率、回覆延遲、缺陷率、文件完整度、會議前是否預讀。實習生應主動同步進度與風險，使主管無需追問；可預測性本身就是專業信號。

Interface costs govern team output: lateness, silence and irreproducibility block others. Brilliance raises the ceiling, reliability the expected value. Track on-time rate, response latency, defects, documentation completeness, pre-reading. Synchronise progress and risks proactively; predictability is a professional signal.

### 詳解 3：雙向試用的紅旗
僱主看：是否提問前先查資料、接受回饋是否防禦、承諾是否兌現。實習生看：導師是否缺席、任務是否長期無脈絡雜務、安全訓練是否敷衍、加班是否常態且無補償、實習生是否被要求做正式員工的無償替代。單一事件不是定論，重複模式才是。發現紅旗先記錄事實、與課程統籌溝通，再決定去留。

Employers watch source-checking before asking, response to feedback, kept promises. Interns watch absent mentors, context-free odd jobs, perfunctory safety training, normalised unpaid overtime, substitution for staff. Patterns, not single incidents, decide. Record facts, consult the course coordinator, then choose.

### 詳解 4：失敗如何匯報？
用「事實—影響—已排除—選項—請求」五段。例：量度值偏離基線三倍標準差；交付延後一週；已排除供電與校準；選項 A 重做需三日、選項 B 縮小範圍；請求主管選 B 並通知持份者。不要把推測寫成根因，不要等到完全查清才出聲。物理訓練的價值正在於區分觀測、推論與猜想。

Report facts, impact, excluded causes, options, request. Example: three-sigma deviation from baseline, one-week slip, power and calibration excluded, redo in three days or narrow scope, manager to choose and notify stakeholders. Never present speculation as root cause or wait for full clarity. Distinguishing observation, inference and guesswork is the physicist's value.

### 詳解 5：為何強制程式審查？
業界程式要被多人長期維護，錯誤成本由用戶與公司承擔；審查同時傳播知識、統一風格、發現邊界情況。學術程式常由單人短期使用，速度優先，但代價是重現危機。實習生應把審查意見當免費訓練：每條意見問「這是正確性、可讀性還是慣例」，並把重複意見寫成個人檢查清單。

Industry code is long-lived and multi-author; error costs fall on users and the company. Review spreads knowledge, unifies style, catches edge cases. Academic code is often single-author and short-lived, trading reproduction for speed. Treat comments as free training: classify correctness, readability or convention, and checklist recurring points.

### 詳解 6：評核努力如何分配？
原文列出的示範比例為中期報告 15%、期末報告 25%、口頭匯報 20%、主管評分 40%（須以正式大綱核實）。若某生四項得分 80、85、90、88，加權總分為 \(0.15(80)+0.25(85)+0.20(90)+0.40(88)=86.45\)。啟示：主管評分權重最高且由日常行為累積，不能期末衝刺；報告與匯報共 60%，文件紀律直接換分。努力應前置到每週紀錄，而非最後一週補寫。

Source weights: midterm 15%, final report 25%, presentation 20%, supervisor 40% (verify officially). Scores 80, 85, 90, 88 give \(0.15(80)+0.25(85)+0.20(90)+0.40(88)=86.45\). Supervisor marks accumulate daily and cannot be crammed; reports plus presentation are 60%, so documentation discipline converts to marks. Front-load weekly records.

### 詳解 7：報告如何兼顧深度與可讀？
採洋蔥結構：第一頁摘要給決策者，含結論、關鍵圖、建議；正文給工程同儕，含方法、基線、不確定度；附錄給審核者，含推導、參數表、原始數據索引。每張圖標題寫結論句，軸標籤含單位，圖注寫樣本量與誤差定義。讀者能在任何一層停下並帶走正確訊息。

Onion structure: summary page for decision-makers, main text for peers, appendix for auditors. Figure titles state conclusions, axes carry units, captions give sample size and error definition. Readers may stop at any layer with a correct message.

### 詳解 8：總薪酬如何計算？
假設年薪 HK$300,000、獎金為薪金 10% 即 30,000、福利每月 2,500 即年 30,000、培訓預算 10,000，現金等值合計 370,000，未計期權。若期權名義價值 200,000、兌現與公司成功聯合概率估計 20%、行使成本 30,000，期望淨值約 \(0.2\times200{,}000-30{,}000=10{,}000\)，且流動性低。比較 offer 時把確定現金與或然期權分開列示。

Salary HK$300,000, bonus 10% = 30,000, benefits 2,500 monthly = 30,000 yearly, training 10,000: cash-equivalent 370,000 before equity. Equity nominally 200,000 at 20% joint success probability minus 30,000 exercise cost has expected net value about \(0.2\times200{,}000-30{,}000=10{,}000\), illiquid. List certain cash and contingent equity separately.

### 詳解 9：博士後與博士直接轉業界
博士後累積研究深度、發表與學術網絡，但若目標是業界，額外年份的機會成本與技能窄化要計入；博士直接轉業界較早累積產品與協作經驗，但可能缺獨立研究證據。關鍵問題是目標崗位真正篩選甚麼：研究崗看發表與專題深度，產品崗看交付與跨功能協作。不要用學位階段代替崗位分析。

Postdocs deepen research, publications and networks, but extra years cost opportunity and breadth if industry is the goal; direct entry builds product and collaboration experience earlier with less independent-research evidence. Ask what the target role screens for: publications and depth, or delivery and cross-functional work. Degree stage is no substitute for role analysis.

### 詳解 10：履歷敘事如何寫？
每段經歷寫三至四個證據句：問題規模、個人行動、量度結果、工具。例：「為光譜校準建立 Python 擬合管線，處理 1,200 條光譜，殘差中位數由 0.8 nm 降至 0.2 nm，文件與測試供團隊沿用。」LinkedIn 摘要再補一句方向：「物理背景，專注量度系統與數據管線。」避免「精通」「卓越」等無證據形容詞。

Three or four evidence sentences per experience: scale, personal action, measured result, tools. Example: 'Built a Python spectral-calibration pipeline over 1,200 spectra, cutting median residuals from 0.8 nm to 0.2 nm; documentation and tests adopted by the team.' Add a direction line on LinkedIn. Avoid evidence-free adjectives.

---

## 6. 自我檢查清單與狀態圖 Checklist

```mermaid
stateDiagram-v2
    [*] --> 選崗
    選崗 --> 融入: 接受 offer
    融入 --> 貢獻: 首個小交付
    貢獻 --> 貢獻: 每週同步與迭代
    貢獻 --> 交接: 主項目完成
    交接 --> 覆盤: 他人跑通
    覆盤 --> [*]
```

- [ ] 問題卡、基線與驗收準則已寫下
- [ ] 原始數據唯讀備份，分析有版本控制
- [ ] 每週一次進度同步，風險早報
- [ ] 與至少四位非直屬同事深談並致謝
- [ ] 交接包經他人實測跑通
- [ ] 履歷證據句與報告數字一致

---

## References 參考文獻

- Granovetter, M. S. (1973). The strength of weak ties. *American Journal of Sociology*, 78(6), 1360–1380.
- Kuhn, T. S. (1962). *The Structure of Scientific Revolutions*. University of Chicago Press.
- Schön, D. A. (1983). *The Reflective Practitioner*. Basic Books.
- Tufte, E. R. (1983). *The Visual Display of Quantitative Information*. Graphics Press.
- Zelazny, G. (2010). *Say It With Charts* (4th ed.). McGraw-Hill.

> 註：原文引用的若干市場統計（如轉正率、薪金溢價）未能核實來源，本版已刪除，不以未核實數字支持結論；所有金額與概率例子均為標明假設的示範計算。


Note: unverifiable market statistics in the source (conversion rates, salary premiums) were removed. All money and probability examples state their assumptions.